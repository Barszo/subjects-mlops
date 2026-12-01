# Zajęcia 5. Śledzenie eksperymentów i wybór modelu

## Informacje podstawowe

- **Przedmiot:** Techniki MLOps
- **Czas:** 90 minut
- **Charakter zajęć:** wprowadzenie teoretyczne i ćwiczenie prowadzone
- **Tryb pracy:** indywidualny
- **Wymagania wstępne:** ukończone zajęcia 4, działający potok we własnym projekcie
- **Środowisko:** notebook `gotowe_notebooki/zajecia_05.ipynb`, lokalny serwer śledzenia MLflow na bazie SQLite
- **Rezultat:** seria kontrolowanych eksperymentów, tabela porównawcza i udokumentowany wybór modelu

---

## 1. Cele zajęć

Po zakończeniu zajęć student:

1. zapisuje parametry, metryki, tagi i artefakty każdego przebiegu;
2. wiąże przebieg z wersją kodu, danych i środowiska;
3. stosuje podział na trzy zbiory i wyjaśnia rolę każdego z nich;
4. definiuje kryterium wyboru modelu **przed** rozpoczęciem eksperymentów;
5. rozpoznaje optymistyczne obciążenie wynikające z wyboru modelu na zbiorze testowym;
6. porównuje przebiegi i uzasadnia decyzję na podstawie danych, a nie wrażenia.

## 2. Dlaczego notowanie wyników ręcznie nie działa

Typowy przebieg pracy bez narzędzia: uruchomienie notebooka, zapisanie wyniku w arkuszu, zmiana parametru, kolejne uruchomienie. Po tygodniu nikt nie potrafi odpowiedzieć na pytanie, którym kodem i na jakich danych powstał wynik z wiersza siódmego.

Konkretne braki:

- **brak kontekstu** — arkusz zawiera metrykę, ale nie wersję kodu, danych ani biblioteki;
- **brak artefaktów** — model, który dał najlepszy wynik, został nadpisany;
- **selektywne notowanie** — nieudane przebiegi znikają, więc obraz jest zafałszowany;
- **brak porównywalności** — dwa przebiegi różnią się trzema rzeczami naraz;
- **brak odtwarzalności** — nie da się powtórzyć przebiegu sprzed miesiąca.

Narzędzie do śledzenia eksperymentów rozwiązuje to jednym mechanizmem: **każde uruchomienie zostawia trwały, kompletny ślad**, niezależnie od tego, czy wynik był dobry.

## 3. Co zapisuje przebieg

| Element | Przykład | Po co |
|---|---|---|
| **Parametry** | `C=0.5`, `max_iter=500`, `test_size=0.2` | żeby wiedzieć, co zmieniono |
| **Metryki** | `f1_macro=0.94`, `accuracy=0.95`, `fit_seconds=0.8` | żeby porównać wyniki |
| **Tagi** | `data_version=1.0.0`, `git_commit=a1b2c3`, `author=...` | żeby odtworzyć kontekst |
| **Artefakty** | model, wykres, raport walidacji, plik metryk | żeby nie stracić wyniku |
| **Środowisko** | wersja Pythona i bibliotek | żeby wiedzieć, gdzie to działało |

Szczególne znaczenie ma powiązanie przebiegu z **wersją danych** (suma kontrolna z zajęć 3) i **wersją kodu** (identyfikator commita). Bez tych dwóch tagów nie da się zamknąć łańcucha identyfikowalności, którego wymaga ocena 5,0.

### Logowanie ręczne i automatyczne

Automatyczne logowanie zapisuje parametry i metryki bez pisania kodu. Jest wygodne na start, ale nie zna kontekstu biznesowego — nie zapisze wersji danych ani metryki, którą naprawdę mierzysz. W praktyce łączy się oba podejścia: automatyczne dla szczegółów technicznych, ręczne dla tego, co istotne dla decyzji.

## 4. Trzy zbiory, trzy różne role

| Zbiór | Kiedy używany | Rola |
|---|---|---|
| **treningowy** | wielokrotnie | dopasowanie parametrów modelu |
| **walidacyjny** | wielokrotnie | wybór modelu i hiperparametrów |
| **testowy** | **raz**, na końcu | oszacowanie jakości modelu, który już wybrano |

Zbiór testowy jest zasobem jednorazowym. Każde spojrzenie na niego w celu podjęcia decyzji zamienia go w kolejny zbiór walidacyjny, a jego wynik przestaje być bezstronnym oszacowaniem.

To najczęstszy błąd metodologiczny w projektach studenckich: dwadzieścia konfiguracji porównanych na zbiorze testowym i wybrana najlepsza. Wynik takiego wyboru jest **zawyżony**, bo najlepszy wynik z dwudziestu prób zawiera składnik szczęścia. Przy małych zbiorach różnica potrafi wynieść kilka punktów procentowych.

Alternatywą przy małych danych jest walidacja krzyżowa na zbiorze treningowo-walidacyjnym, z zachowaniem osobnego zbioru testowego.

## 5. Kryterium wyboru przed eksperymentem

Kryterium wyboru modelu należy zapisać **zanim** zobaczy się wyniki. Inaczej nieuchronnie zostanie dobrane do wyniku, który akurat wyszedł najlepiej.

Dobre kryterium jest jednoznaczne i rozstrzygalne, na przykład:

> Wybieram model o najwyższym macro F1 na zbiorze walidacyjnym. Przy różnicy mniejszej niż 0,01 wybieram model prostszy. Model musi przewidywać pojedynczy rekord poniżej 50 ms i przewyższać model bazowy o co najmniej 0,05 macro F1.

Zwróć uwagę na trzy elementy: **metrykę główną**, **regułę rozstrzygania remisów** i **warunki brzegowe** (koszt, opóźnienie, minimalna przewaga nad baseline).

### Metryki techniczne i biznesowe

Metryka techniczna mierzy model, metryka biznesowa mierzy wartość systemu. Accuracy 0,95 nic nie znaczy, jeżeli klasa krytyczna stanowi 2% danych, a jej pominięcie kosztuje tysiąc razy więcej niż fałszywy alarm. Warto zapisywać obie i decydować na podstawie tej, która odpowiada celowi projektu.

### Jak dobrać metrykę do zadania

Nie ma jednej najlepszej metryki. Wybierz ją na podstawie rodzaju zadania, kosztu błędów i tego, jak system będzie używany. Zapisz metrykę główną przed eksperymentami, a pozostałe traktuj jako uzupełniające — pomagają zrozumieć, dlaczego model uzyskał dany wynik.

#### Regresja

W regresji model podaje liczbę, np. przewidywaną cenę mieszkania. **Błąd** dla jednej prognozy to różnica między przewidywaną a rzeczywistą ceną. Błąd bezwzględny ignoruje kierunek pomyłki: prognoza o 10 000 zł za wysoka i o 10 000 zł za niska to w obu przypadkach błąd 10 000 zł. **Średnia** oznacza: policz błąd dla każdego przykładu, dodaj te błędy i podziel przez liczbę przykładów.

Przykład: dla dwóch mieszkań o cenach 100 i 200 tys. zł model przewiduje odpowiednio 90 i 240 tys. zł. Mija się więc o 10 i 40 tys. zł. MAE wynosi `(10 + 40) / 2 = 25 tys. zł` — tyle przeciętnie model pomylił się na tych przykładach.

| Metryka | Co mierzy | Kiedy ją wybrać | Ograniczenia |
|---|---|---|---|
| **MAE** (Mean Absolute Error) | Typową wielkość pomyłki w tych samych jednostkach, co przewidywana wartość. W przykładzie: średnio 25 tys. zł. | Gdy chcesz łatwo powiedzieć, o ile model zwykle się myli, i nie chcesz, by pojedynczy duży błąd zdominował ocenę. | Duża pomyłka wpływa na wynik proporcjonalnie do jej wielkości. |
| **MSE** (Mean Squared Error) | Średnią z kwadratów pomyłek: najpierw każdy błąd mnoży się przez siebie, potem wyniki uśrednia. Błąd 40 waży więc cztery razy tyle, co błąd 20. | Gdy bardzo duże pomyłki mają być szczególnie kosztowne; często służy też jako funkcja celu podczas uczenia. | Wynik ma jednostkę podniesioną do kwadratu (np. zł²), więc trudno go bezpośrednio objaśnić. |
| **RMSE** (Root Mean Squared Error) | MSE po „cofnięciu” kwadratu pierwiastkiem. Jest w jednostkach takich jak MAE, ale mocniej reaguje na duże pomyłki. W przykładzie: około 29,2 tys. zł. | Gdy duże błędy są dużo gorsze niż małe, a wynik nadal ma być podany w zrozumiałych jednostkach. | Pojedyncza bardzo duża pomyłka może mocno podnieść wynik. |
| **R²** (współczynnik determinacji) | Mierzy, o ile model zmniejszył **sumę kwadratów błędów** w porównaniu z prostą prognozą bazową — punktem odniesienia, który nie uczy się zależności między cechami, tylko każdemu przypadkowi przypisuje tę samą średnią cenę. R² = 0,9 oznacza, że suma kwadratów błędów modelu wyniosła 10% sumy błędów tej prognozy — czyli model zmniejszył ją o 90%. | Jako dodatkowa odpowiedź na pytanie, czy model poprawia prognozowanie względem takiego punktu odniesienia. | Nie mówi wprost, o ile złotych model się myli. R² = 0,9 nie oznacza, że prognozy są poprawne w 90% przypadków ani że każda prognoza jest „w 90% trafna”. |
| **MAPE** (Mean Absolute Percentage Error) | Dla każdej prognozy liczy pomyłkę jako część rzeczywistej wartości, zamienia ją na procent, a potem uśrednia procenty. W przykładzie: pomyłki to 10% i 20%, więc MAPE wynosi 15%. | Gdy ważne jest „jak duża jest pomyłka względem tego, co przewidujemy”, np. błąd 10 zł przy cenie 100 zł jest większy procentowo niż przy cenie 10 000 zł. | Przy rzeczywistej wartości 0 nie da się policzyć procentu; wartości bliskie zeru mogą sztucznie zawyżyć wynik. |
| **MedAE** (Median Absolute Error) | Układa bezwzględne pomyłki od najmniejszej do największej i bierze środkową. Przy błędach 10, 20 i 200 tys. zł MedAE to 20 tys. zł, podczas gdy MAE wynosi około 76,7 tys. zł. | Gdy chcesz poznać typową pomyłkę, która nie zmieni się mocno przez jeden nietypowo duży błąd. | Może ukryć rzadkie, ale bardzo kosztowne pomyłki. |

MAE i MAPE odpowiadają na różne pytania: **błąd bezwzględny** podaje wielkość pomyłki w jednostkach (np. złotówkach), a **błąd względny** porównuje tę pomyłkę z rzeczywistą wartością i podaje ją jako część lub procent tej wartości. Dlatego ta sama pomyłka 10 zł to 10% ceny 100 zł, ale tylko 0,1% ceny 10 000 zł. **MAE** mówi „o ile jednostek mylę się przeciętnie?”, a **MAPE** — „o jaki procent rzeczywistej wartości mylę się przeciętnie?”. **R²** mówi natomiast, jak bardzo model zmniejsza kwadraty błędów względem prognozowania średniej. Przykładowo R² = 0,9 oznacza o 90% mniejszą sumę kwadratów błędów niż w tej prognozie bazowej — nie 90% poprawnych prognoz.

W powyższym przykładzie średnia rzeczywistych cen wynosi 150 tys. zł. Prognoza bazowa przypisałaby więc **obu** mieszkaniom cenę 150 tys. zł — bez próby rozróżnienia ich cech. Jej błędy wyniosłyby 50 i 50 tys. zł. Model, który przewidział 90 i 240 tys. zł, jest lepszy od takiego prostego punktu odniesienia, bo jego łączne błędy są mniejsze. R² wyraża właśnie tę poprawę (uwzględniając kwadraty błędów). W praktyce średnią do prostej prognozy wyznacza się na danych treningowych; dane testowe zostawia się do końcowej oceny.

#### Klasyfikacja

W klasyfikacji model przypisuje etykietę, np. „oszustwo” albo „zwykła transakcja”. Żeby pokazać, co znaczą miary, załóżmy, że sprawdzamy 100 transakcji: 10 to oszustwa. Model oznaczył 18 transakcji jako podejrzane: 8 z nich faktycznie było oszustwami, a 10 było fałszywymi alarmami. Przeoczył 2 oszustwa i poprawnie zostawił bez alarmu 80 zwykłych transakcji.

| Metryka | Co mierzy | Kiedy ją wybrać | Ograniczenia |
|---|---|---|---|
| **Accuracy** (dokładność) | Odsetek wszystkich trafnych odpowiedzi. W przykładzie: `(8 oszustw + 80 zwykłych transakcji) / 100 = 88%`. | Gdy klasy są podobnie częste, a przeoczenie i fałszywy alarm są podobnie kosztowne. | Gdyby model nigdy nie zgłaszał oszustwa, miałby tu 90% accuracy, choć nie wykryłby żadnego. |
| **Precision** (precyzja) | Spośród przypadków oznaczonych alarmem, jaki odsetek naprawdę jest oszustwem? W przykładzie: `8 / 18 ≈ 44%`. Z 18 alarmów tylko 8 jest trafnych. | Gdy nie chcesz marnować czasu na fałszywe alarmy, np. kosztowną ręczną kontrolę. | Nie mówi, ile oszustw model przeoczył. |
| **Recall** (czułość, pełność) | Spośród wszystkich oszustw, jaki odsetek model wykrył? W przykładzie: `8 / 10 = 80%`; pozostałych 20% przeoczył. | Gdy przeoczenie prawdziwego przypadku jest kosztowne. | Nie mówi, ile zwykłych transakcji błędnie oznaczył jako oszustwo. |
| **F1** | Łączy precision i recall w jedną liczbę i spada, jeśli któraś z nich jest niska. W przykładzie wynosi około 57%: recall jest dobry, ale wiele alarmów jest fałszywych. | Gdy chcesz równoważyć liczbę przeoczonych przypadków i fałszywych alarmów. | Nie uwzględnia bezpośrednio kosztu biznesowego błędów ani poprawnie rozpoznanej klasy negatywnej. |
| **Fβ** | Podobnie jak F1 łączy precision i recall, ale pozwala mocniej liczyć jeden z nich. `β > 1` daje większą wagę recall, a `β < 1` — precision. | Gdy np. przeoczenie oszustwa jest ważniejsze niż dodatkowy alarm (`β > 1`). | Trzeba uzasadnić wybór β; sama wartość nie określa kosztów pieniężnych pomyłek. |
| **Specificity** (swoistość) | Spośród zwykłych transakcji, jaki odsetek model poprawnie zostawił bez alarmu? W przykładzie: `80 / 90 ≈ 89%`. | Gdy chcesz wiedzieć, jak często model nie niepokoi alarmem w zwykłych przypadkach. | Wysoka swoistość nie gwarantuje wykrywania oszustw — patrz też na recall. |
| **Balanced accuracy** | Liczy recall osobno dla każdej klasy, a potem bierze ich średnią. Dzięki temu liczna klasa zwykłych transakcji nie zagłusza wyników dla rzadkich oszustw. W przykładzie: średnia z 80% recall oszustw i 89% swoistości to około 84%. | Przy nierównych liczebnościach klas, gdy każda klasa powinna mieć podobne znaczenie. | Traktuje klasy równo, ale nie wie, że konkretny rodzaj pomyłki może kosztować więcej. |
| **ROC-AUC** | Mierzy, jak dobrze model ustawia prawdziwe przypadki pozytywne wyżej niż negatywne, zanim wybierzesz próg alarmu. ROC-AUC = 0,9 można intuicyjnie czytać jako około 90% szans, że losowy pozytywny przypadek dostanie wyższy wynik niż losowy negatywny. | Gdy interesuje cię jakość rankingu wyników dla różnych progów. | Przy bardzo rzadkiej klasie może wyglądać dobrze, mimo że wśród alarmów jest dużo fałszywych wskazań. |
| **PR-AUC** (pole pod krzywą precision–recall) | Podsumowuje, jak zmienia się trafność alarmów (precision), gdy próbujesz wykryć więcej prawdziwych przypadków (recall), dla różnych progów. | Przy rzadkiej klasie pozytywnej, gdy najważniejsze jest wykrywanie jej bez nadmiaru fałszywych alarmów. | Wynik zależy od częstości klasy pozytywnej; porównuj modele na tych samych danych. |
| **Log loss** (cross-entropy) | Ocenia prawdopodobieństwa, nie tylko końcową etykietę. Jeśli oszustwo wystąpiło, prognoza 90% jest lepsza niż 51%; błędna prognoza „jestem pewien na 99%” jest karana mocniej niż pomyłka przy 51%. Niższy wynik jest lepszy. | Gdy dalsza decyzja korzysta z prawdopodobieństwa, np. kieruje do kontroli tylko transakcje powyżej ustalonego ryzyka. | Trzeba mieć prawdopodobieństwa; pojedyncza bardzo pewna i błędna prognoza może mocno pogorszyć wynik. |
| **MCC** (współczynnik korelacji Matthewsa) | Jedną liczbą podsumowuje zgodność przewidywań z prawdą, biorąc pod uwagę trafione oszustwa, trafione zwykłe przypadki i oba rodzaje błędów. Wynik 1 oznacza pełną zgodność, 0 — brak korelacji między przewidywaniami a prawdą, a −1 — całkowite odwrócenie przewidywań. | Przy nierównych klasach, gdy chcesz uwzględnić wszystkie cztery rodzaje wyników. | Mniej intuicyjny niż osobne wartości precision i recall, więc warto raportować je razem. |

W tym przykładzie model osiąga 88% accuracy, ale precision wynosi tylko 44%: prawie co drugi alarm jest fałszywy. Jednocześnie recall to 80%: wykrywa 8 z 10 oszustw. Te miary nie są sprzeczne — odpowiadają na inne pytania.

W macierzy pomyłek **TP** to poprawnie wykryte oszustwo, **TN** — poprawnie rozpoznana zwykła transakcja, **FP** — fałszywy alarm, a **FN** — przeoczone oszustwo. Macierz pokazuje ich liczby, zanim zostaną sprowadzone do jednej metryki. Przy wielu klasach można liczyć miary dla każdej klasy i uśredniać: **macro** daje każdej klasie równą wagę, **weighted** waży klasy ich liczebnością, a **micro** najpierw sumuje wyniki wszystkich klas.

Próg zamienia prawdopodobieństwo w decyzję. Jeśli alarm włączasz od prawdopodobieństwa 50%, część przypadków trafi do jednej klasy; zmiana progu zmieni liczbę alarmów, a więc także precision i recall. Próg dobierz na walidacji według kosztu fałszywych alarmów i przeoczeń, a następnie oceń go raz na teście.

#### Pozostałe zadania i metryki operacyjne

- **Ranking / wyszukiwanie:** `Precision@k` odpowiada na pytanie „ile z pierwszych *k* wyników jest trafnych?”, `Recall@k` — „ile wszystkich trafnych wyników udało się zmieścić w pierwszych *k*?”, a **NDCG@k** dodatkowo nagradza trafne wyniki umieszczone bliżej początku listy. Używaj ich, gdy użytkownik widzi tylko czołówkę rekomendacji lub wyników.
- **Klasteryzacja bez etykiet:** **silhouette score** dla każdego punktu porównuje, czy jest bliżej własnego klastra niż najbliższego innego klastra. Wynik bliski 1 oznacza dobrze odseparowane grupy, około 0 — nakładające się grupy, a ujemny — że punkt może pasować do innego klastra. Nie dowodzi jednak, że klastry są użyteczne biznesowo.
- **Wydajność systemu:** opóźnienie mówi, ile trwa odpowiedź; **p95** to próg, którego nie przekracza 95% odpowiedzi (pozostałe 5% trwa dłużej). Przepustowość mówi, ile zapytań system obsługuje w jednostce czasu, a koszt predykcji — ile kosztuje ich wykonanie. Model o lepszej jakości może być nieprzydatny, jeśli przekracza wymagania produktu.

#### Drzewko wyboru

```mermaid
flowchart TD
    A["Jaki typ zadania?"] --> B["Regresja — przewidujesz wartość liczbową"]
    A --> C["Klasyfikacja — przewidujesz klasę"]
    A --> D["Klasteryzacja bez etykiet"]
    A --> E["Ranking lub rekomendacje"]
    B --> B1["Duże błędy są szczególnie kosztowne?"]
    B1 -->|Tak| B2["RMSE; raportuj też MAE"]
    B1 -->|Nie| B3["MAE; przy wartościach odstających rozważ MedAE"]
    B2 --> B4["Dodaj R² jako miarę uzupełniającą"]
    B3 --> B4
    B4 --> B5["Błąd względny jest ważniejszy? Użyj MAPE tylko bez zer i wartości bliskich zeru"]
    C --> C1["Klasy są niezrównoważone?"]
    C1 -->|Nie| C2["Podobny koszt błędów: Accuracy"]
    C1 -->|Tak| C3["Rozważ Balanced accuracy, MCC lub metryki per klasa"]
    C2 --> C4["Który błąd jest kosztowniejszy?"]
    C3 --> C4
    C4 -->|Fałszywy alarm| C5["Precision"]
    C4 -->|Przeoczenie| C6["Recall"]
    C4 -->|Oba podobnie ważne| C7["F1; Fβ, gdy jedna strona jest ważniejsza"]
    C --> C8["Potrzebujesz ocenić ranking prawdopodobieństw?"]
    C8 -->|Tak, klasy dość zrównoważone| C9["ROC-AUC"]
    C8 -->|Tak, klasa pozytywna rzadka| C10["PR-AUC"]
    C8 -->|Ważne są wiarygodne prawdopodobieństwa| C11["Log loss"]
    D --> D1["Silhouette score oraz ocena użyteczności klastrów"]
    E --> E1["Jakość pierwszych k wyników: Precision@k, Recall@k lub NDCG@k"]
```

W praktyce dobierz **jedną metrykę główną** do decyzji, kilka uzupełniających do diagnozy oraz — jeśli dotyczy — limity wydajności i kosztu. Porównuj warianty na tym samym podziale danych i z takim samym sposobem liczenia metryk.

## 6. Porównywalność eksperymentów

Eksperyment jest **kontrolowany**, gdy między dwoma przebiegami zmienia się dokładnie jedna rzecz. Jeżeli zmieniasz jednocześnie model, sposób podziału danych i zestaw cech, wynik nie odpowiada na żadne pytanie.

Warunki porównywalności:

- ten sam podział danych (to samo ziarno);
- ta sama wersja danych;
- ta sama metryka liczona w ten sam sposób;
- zapisana informacja o tym, co zostało zmienione.

Do tego dochodzi **szum losowy**. Różnica 0,003 macro F1 między dwoma modelami na zbiorze 30 obserwacji nie jest różnicą, tylko wahaniem. Warto uruchomić ten sam wariant z kilkoma ziarnami i patrzeć na rozrzut, zamiast traktować pojedynczą liczbę jak wyrocznię.

## 7. Ćwiczenie praktyczne

### Cel

Wykonanie serii kontrolowanych eksperymentów z pełnym zapisem kontekstu, zbudowanie tabeli porównawczej i wybór modelu według kryterium zdefiniowanego wcześniej.

Pracujesz z notebookiem `gotowe_notebooki/zajecia_05.ipynb`. Serwer śledzenia działa lokalnie, na bazie SQLite w katalogu artefaktów — nie wymaga konta ani połączenia z usługą zewnętrzną.

Interfejs graficzny możesz uruchomić poleceniem:

```bash
mlflow ui --backend-store-uri sqlite:///artifacts/zajecia_05/mlflow.db
```

### Punkty kontrolne

1. **Wybór na zbiorze testowym.** Porównaj model wybrany według zbioru walidacyjnego z modelem wybranym według testowego. O ile różni się deklarowana jakość od rzeczywistej?
2. **Powtarzalność przebiegu.** Uruchom tę samą konfigurację dwa razy, a następnie raz bez ustalonego ziarna. Jak duży jest rozrzut i co to oznacza dla porównywania modeli?
3. **Autologowanie.** Włącz automatyczne logowanie i sprawdź, ile parametrów zostało zapisanych bez twojego udziału. Czego wśród nich brakuje?

### Oczekiwana struktura artefaktów

```text
artifacts/
└── zajecia_05/
    ├── mlflow.db
    ├── mlartifacts/
    └── reports/
        ├── comparison.csv
        └── selection.md
```

## 8. Zadanie projektowe (po zajęciach)

1. Podłącz śledzenie eksperymentów do własnego potoku — każde uruchomienie treningu ma zostawiać ślad.
2. Zapisz w każdym przebiegu tagi: wersję danych (suma kontrolna z zajęć 3), identyfikator commita i wersje kluczowych bibliotek.
3. Wprowadź podział na trzy zbiory albo walidację krzyżową z osobnym zbiorem testowym.
4. Zapisz kryterium wyboru modelu w dokumentacji **przed** wykonaniem eksperymentów.
5. Wykonaj co najmniej trzy kontrolowane eksperymenty, w tym model bazowy.
6. Wygeneruj tabelę porównawczą i dołącz ją do repozytorium.
7. Napisz krótkie uzasadnienie wyboru odwołujące się do kryterium, a nie do wrażenia.

**Kryterium ukończenia:** dla wybranego modelu potrafisz wskazać przebieg, parametry, wersję danych i commit, z którego powstał.

## 9. Literatura

1. MLflow, **Tracking**:
   <https://mlflow.org/docs/latest/tracking.html>
2. MLflow, **Models — signatures i input examples**:
   <https://mlflow.org/docs/latest/models.html>
3. scikit-learn, **Cross-validation**:
   <https://scikit-learn.org/stable/modules/cross_validation.html>
4. C. Huyen, **Designing Machine Learning Systems**, rozdział o ewaluacji offline.
5. G. Varoquaux, **Cross-validation failure: small sample sizes lead to large error bars**:
   <https://doi.org/10.1016/j.neuroimage.2017.06.061>
