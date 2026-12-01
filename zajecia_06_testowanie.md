# Zajęcia 6. Testowanie systemów ML

## Informacje podstawowe

- **Przedmiot:** Techniki MLOps
- **Czas:** 90 minut
- **Charakter zajęć:** wprowadzenie teoretyczne i ćwiczenie prowadzone
- **Tryb pracy:** indywidualny
- **Wymagania wstępne:** ukończone zajęcia 5, potok i eksperymenty we własnym projekcie
- **Środowisko:** notebook `gotowe_notebooki/zajecia_06.ipynb`, `pytest` uruchamiany jedną komendą
- **Rezultat:** zestaw testów wykrywający cztery klasy defektów, uruchamiany jedną komendą

---

## 1. Cele zajęć

Po zakończeniu zajęć student:

1. rozróżnia testy kodu, danych, modelu i kontraktu;
2. pisze testy jednostkowe transformacji cech;
3. definiuje próg jakości modelu jako test, a nie jako komentarz;
4. testuje zachowanie modelu, a nie tylko jego metrykę;
5. rozpoznaje testy kruche i wie, jak je naprawić;
6. utrzymuje czas wykonania zestawu testów w rozsądnych granicach.

## 2. Cztery rzeczy do przetestowania

W zwykłym projekcie testuje się kod. W projekcie ML kod jest tylko jednym z czterech źródeł awarii.

| Warstwa | Co sprawdzamy | Przykład testu |
|---|---|---|
| **Kod** | logika transformacji, obsługa przypadków brzegowych | „`build_features` nie zwraca kolumny z etykietą” |
| **Dane** | schemat, typy, zakresy, niezmienniki | „schemat odrzuca kolumnę tekstową tam, gdzie oczekiwana jest liczba” |
| **Model** | próg jakości, stabilność, zachowanie | „macro F1 na zbiorze kontrolnym nie spada poniżej 0,90” |
| **Kontrakt** | format wejścia i wyjścia usługi | „odpowiedź zawiera pola `prediction` i `model_version`” |

Test kodu przechodzi, a system i tak nie działa — bo zmieniło się źródło danych albo model przestał spełniać wymaganie jakości. Dlatego zestaw testów w projekcie ML musi obejmować wszystkie cztery warstwy.

## 3. Piramida testów w projekcie ML

Od podstawy do wierzchołka:

1. **Testy jednostkowe** — sprawdzają pojedyncze funkcje, trwają zwykle milisekundy i są uruchamiane przy każdej zmianie. Powinno ich być najwięcej. *Przykład: sprawdzenie, czy funkcja uzupełniająca braki w danych poprawnie obsługuje pustą kolumnę.*
2. **Testy danych** — sprawdzają schemat i niezmienniki, często na małej próbce; są szybkie i uruchamiane razem z testami jednostkowymi. *Przykład: sprawdzenie, czy kolumna `wiek` zawiera liczby z dozwolonego zakresu.*
3. **Testy modelu** — sprawdzają jakość i zachowanie modelu, np. po treningu na małej próbce. Są wolniejsze, ale powinny nadal trwać sekundy. *Przykład: sprawdzenie, czy model poprawnie klasyfikuje kilka ustalonych przypadków i osiąga minimalny wynik na małym zbiorze kontrolnym.*
4. **Testy integracyjne potoku** — sprawdzają, czy cały proces działa od początku do końca, zwykle na małych danych. Są najwolniejsze, dlatego uruchamia się je rzadziej. *Przykład: uruchomienie przygotowania danych, treningu i oceny oraz sprawdzenie, czy powstał raport z metrykami.*

Testy są najbardziej użyteczne, gdy uruchamia się je często — na przykład po każdej zmianie kodu. Jeśli cały zestaw trwa bardzo długo, łatwo zacząć pomijać jego uruchamianie, a wtedy błędy są wykrywane później. Dlatego testy modelu i integracyjne powinny korzystać z **małej, reprezentatywnej próbki** danych: ich zadaniem jest szybko sprawdzić, czy kod i proces działają oraz czy model spełnia podstawowe warunki. Nie zastępują one jednak pełnego treningu ani rzetelnej oceny końcowej. Pełny trening na docelowych danych wykonuje się w potoku — osobnym procesie uruchamianym np. po zmianie danych lub według harmonogramu — a jego wynik ocenia się na ustalonym zbiorze kontrolnym.

## 4. Testy progu jakości

Próg jakości zamienia zdanie „model jest wystarczająco dobry” w warunek, który da się sprawdzić automatycznie:

```text
macro F1 na ustalonym zbiorze kontrolnym >= 0,90
```

Trzy zasady:

- **próg wynika z wymagań**, a nie z aktualnego wyniku modelu — inaczej test jedynie utrwala stan faktyczny;
- **zbiór kontrolny jest ustalony i wersjonowany**, bo test porównujący z ruchomym celem nic nie znaczy;
- **próg jest jawną decyzją** — jego obniżenie musi być widoczne w historii repozytorium.

Ten sam mechanizm posłuży później jako bramka jakości blokująca promocję modelu (zajęcia 7 i 10).

## 5. Testy zachowania modelu

Metryka, np. accuracy, podsumowuje jakość modelu na wielu przykładach. Nie gwarantuje jednak, że model zachowuje się zgodnie z oczekiwaniami w konkretnej sytuacji. **Testy zachowania** sprawdzają takie oczekiwania: podają modelowi przygotowane dane i porównują jego odpowiedź z wymaganym wynikiem lub inną odpowiedzią.

### Testy niezmienniczości

Sprawdzają, czy zmiana, która według wymagań nie powinna mieć znaczenia, pozostawia wynik bez zmian. Na przykład w klasyfikatorze opinii:

| Wejście | Oczekiwana predykcja |
|---|---|
| „Produkt jest świetny” | pozytywna |
| „PRODUKT JEST ŚWIETNY” | również pozytywna |

Test podaje oba teksty **temu samemu modelowi** i porównuje odpowiedzi; nie trenuje dwóch modeli. Ma sens, jeśli dla danego zadania ustalono, że wielkość liter nie powinna wpływać na klasyfikację.

Inny przykład to dodanie kolumny technicznej, np. `numer_wiersza`, do danych wejściowych. Jeśli system ma ją ignorować, predykcja dla tego samego przypadku powinna pozostać taka sama. Test może wykryć sytuację, w której kod przygotowujący dane przypadkowo przekazuje tę kolumnę do modelu. Sprawdzamy wtedy przygotowanie danych **razem z modelem**. Jeżeli jednak kontrakt usługi zabrania dodatkowych kolumn, poprawnym wynikiem może być czytelny błąd zamiast predykcji.

### Testy kierunkowe

Sprawdzają, czy zmiana danych wpływa na wynik w wymaganym kierunku. Załóżmy, że wymaganiem systemu oceny ryzyka kredytowego jest: przy niezmienionych pozostałych danych zwiększenie zaległego zadłużenia nie może zmniejszać przewidywanego ryzyka.

| Zaległe zadłużenie | Przykładowe przewidywane ryzyko |
|---|---|
| 100 zł | 20% |
| 500 zł | 35% |

Test przechodzi, ponieważ ryzyko nie spadło. Gdyby drugi wynik wyniósł 10%, test by zawiódł. Taki kierunek musi wynikać z wymagania dotyczącego zadania — sama korelacja cechy z wynikiem nie gwarantuje, że model będzie się tak zachowywał.

### Testy minimalnej funkcjonalności

Sprawdzają przygotowany zestaw prostych, ważnych przypadków, dla których znamy oczekiwaną odpowiedź. Przykładowo klasyfikator opinii powinien rozpoznać „Uwielbiam ten produkt” jako opinię pozytywną, a „Produkt jest beznadziejny” jako negatywną.

Taki test jest przydatny, gdy chcemy upewnić się, że model radzi sobie z podstawowymi przypadkami. Wysoka metryka na całym zbiorze nie gwarantuje, że poprawnie obsługuje każdy ważny rodzaj danych.

### Kiedy uruchamia się te testy?

To automatyczne testy przygotowane przez zespół, a nie osobne metryki. Można je uruchamiać lokalnie podczas pracy nad kodem, w CI przy pull requeście przed mergem oraz po wytrenowaniu nowego modelu, przed jego wdrożeniem. Jeśli odpowiednio skonfigurujemy CI, nieudany test może zablokować merge. Sam rodzaj testu nie decyduje jednak o tym, kiedy zostanie uruchomiony: szybkie testy można wykonywać przy każdej zmianie, a droższe np. po treningu.

## 6. Testy kruche

**Nie chcemy tworzyć kruchych testów** — ta sekcja pokazuje, jak je rozpoznać i naprawić. Kruchy test zawodzi z powodu niezwiązanej z wymaganiem drobnej zmiany albo niekontrolowanego czynnika, a nie dlatego, że sprawdzana funkcja rzeczywiście przestała działać poprawnie. Szczególnym przypadkiem jest test, który raz przechodzi, a raz zawodzi przy tym samym kodzie.

Takie wyniki utrudniają pracę: jeśli test w CI często zgłasza fałszywy alarm, zespół może zacząć ignorować także prawdziwe błędy. Poniżej są przykłady, dlaczego tak się dzieje i co można z tym zrobić.

### Losowość w treningu lub podziale danych

Test dzieli dane losowo, trenuje model i sprawdza, czy osiąga wymagany wynik. Przy jednym podziale trafiają do zbioru kontrolnego łatwiejsze przykłady i test przechodzi; przy innym trafiają trudniejsze i test zawodzi, mimo że kod się nie zmienił.

**Jak naprawić:** używać ustalonego, wersjonowanego zbioru kontrolnego oraz ustalić ziarno losowości tam, gdzie test losuje dane lub trenuje model. Ziarno pozwala odtworzyć losowanie; nie gwarantuje jednak identycznych wyników we wszystkich bibliotekach i środowiskach. Jeśli celem jest ocena stabilności modelu dla różnych podziałów, należy sprawdzić ją osobno, zamiast polegać na jednym przypadkowym podziale.

### Dokładne porównywanie liczb

Test sprawdza, czy obliczona metryka jest **dokładnie** równa `0.8`. Obliczenia zmiennoprzecinkowe mogą jednak zwrócić wartość bardzo bliską, np. `0.7999999999999999`, mimo że wynik jest poprawny z punktu widzenia wymagań.

**Jak naprawić:** porównywać wyniki z odpowiednio małą tolerancją, np. sprawdzić, czy różnica od oczekiwanej wartości jest mniejsza niż `0.000001`. Tolerancja powinna wynikać z wymaganej dokładności, a nie ukrywać istotnego błędu.

### Próg ustawiony na granicy aktualnego wyniku

Model osiąga macro F1 równe `0.901`, więc ktoś ustawia próg testu na `0.901`. Po drobnej zmianie wynik spada do `0.900` i test zawodzi, choć wymaganie projektu nadal jest spełnione: macro F1 ma wynosić co najmniej `0.90`.

**Jak naprawić:** ustalić próg na podstawie wymagań projektu, a nie dopasowywać go do bieżącego wyniku. Jeśli wynik naprawdę spadnie poniżej wymaganego `0.90`, test **powinien** zawieść — nie należy wtedy obniżać progu tylko po to, by go zazielenić.

### Zależność od czasu lub kolejności

Test sprawdza, czy przygotowanie danych wybiera rekordy z ostatnich 30 dni. Jeśli korzysta z rzeczywistej daty, ten sam rekord może raz należeć do wybranego okresu, a kolejnego dnia już nie; wynik testu zmieni się mimo braku zmiany kodu.

**Jak naprawić:** przekazać do testowanej funkcji ustaloną datę i przygotować jawne dane testowe. Podobnie, jeśli kolejność rekordów nie jest częścią wymagania, należy porównywać wyniki bez zależności od przypadkowej kolejności.

Gdy test zawiedzie, najpierw sprawdź, czy wykrył rzeczywisty problem. Jeśli przyczyną jest kruchość, popraw dane, warunek lub sposób uruchomienia testu tak, aby nadal sprawdzał ważne wymaganie. Samo ponowne uruchomienie może ukryć problem, ale go nie naprawia.

## 7. Testy własności

Wszystkie omawiane dotąd testy mają wspólną słabość: sprawdzają **przypadki, które przyszły komuś do głowy**. Defekt czeka zwykle tam, gdzie nikt nie pomyślał — przy wartości granicznej, przy jednym rekordzie, przy pustej partii.

Test własności odwraca perspektywę. Zamiast podawać dane, opisujemy **jakie dane są dopuszczalne**, a biblioteka generuje z tego opisu setki przypadków i sama szuka kontrprzykładu. Gdy go znajdzie, upraszcza go do najmniejszej postaci, która wciąż psuje test — dostajemy więc nie tylko informację o błędzie, ale i minimalny przypadek do debugowania.

Dobre własności dla usługi predykcyjnej:

| Własność | Treść |
|---|---|
| **zachowanie długości** | liczba odpowiedzi równa się liczbie żądań |
| **zgodność kontraktu** | każda odpowiedź ma dokładnie wymagane pola i typy |
| **determinizm** | to samo wejście dwa razy daje ten sam wynik |
| **niezależność od kolejności** | permutacja rekordów permutuje odpowiedzi, nic więcej |

Żadna z nich nie mówi, **co** model ma przewidzieć. Wszystkie mówią, jak system ma się zachowywać — i właśnie dlatego nie trzeba ich poprawiać po każdym ponownym treningu.

Kluczowa jest tu **zgodność zakresów z kontraktem danych**, a nie ze zbiorem uczącym. Jeżeli kontrakt dopuszcza wartości od 0,05, a w zbiorze uczącym najmniejsza to 0,1, to przedział między nimi jest obszarem, którego żaden test na prawdziwych danych nigdy nie dotknie. Generator wartości granicznych trafia tam natychmiast.

## 8. Ćwiczenie praktyczne

### Cel

Napisanie zestawu testów dla celowo wadliwego projektu, wykrycie czterech defektów, naprawa kodu i doprowadzenie zestawu do stanu zielonego.

Projekt zawiera cztery ukryte defekty:

1. wyciek etykiety do zbioru cech;
2. zbyt słaby kontrakt danych — przepuszcza błędny typ i kolumnę nadmiarową;
3. model nadmiernie regularyzowany, poniżej progu jakości;
4. niezgodny kontrakt odpowiedzi usługi.

Pracujesz z notebookiem `gotowe_notebooki/zajecia_06.ipynb`. Testy uruchamiasz jedną komendą, dokładnie tak jak zrobi to CI na zajęciach 9.

### Punkty kontrolne

1. **Test kruchy.** Uruchom kilkakrotnie test bez ustalonego ziarna. Ile razy przeszedł i dlaczego taki test szkodzi bardziej, niż pomaga?
2. **Testy zachowania.** Napisz test niezmienniczości i test kierunkowy. Który z nich wykryłby model reagujący na kolumnę techniczną?
3. **Kontrprzykład z generatora.** Wprowadź cichy filtr odrzucający rekordy przy granicy kontraktu. Które testy pozostały zielone, które sczerwieniały i do jakiej postaci `hypothesis` uprosciła kontrprzykład?
4. **Czas wykonania.** Zmierz czas zestawu i wskaż najwolniejszy test. Co zrobisz, gdy zestaw przekroczy dwie minuty?

### Oczekiwana struktura artefaktów

```text
artifacts/
└── zajecia_06/
    └── projekt/
        ├── pytest.ini
        ├── src/{features.py,contract.py,model.py,service.py}
        └── tests/{test_pipeline.py,test_behaviour.py,test_properties.py}
```

## 9. Zadanie projektowe (po zajęciach)

Zbuduj we własnym projekcie zestaw testów obejmujący pięć warstw:

1. **kod** — co najmniej dwa testy jednostkowe transformacji cech, w tym jeden przypadek brzegowy;
2. **dane** — test sprawdzający, że kontrakt odrzuca błędny typ oraz kolumnę nadmiarową;
3. **model** — test progu jakości na ustalonym zbiorze kontrolnym oraz jeden test zachowania (niezmienniczość albo kierunkowość);
4. **kontrakt** — test formatu wyjścia predykcji;
5. **własności** — co najmniej dwa testy oparte na `hypothesis`, z zakresami wynikającymi z **kontraktu danych**, nie ze zbioru uczącego.

Dodatkowo:

- testy muszą uruchamiać się **jedną komendą** i kończyć poniżej dwóch minut;
- każdy test ma czytelny komunikat błędu mówiący, co jest nie tak;
- w `README.md` opisz, przed czym chroni każda grupa testów.

**Kryterium ukończenia:** wprowadzenie do kodu jednego z czterech defektów omawianych na zajęciach powoduje czerwony wynik zestawu.

## 10. Literatura

1. pytest, **dokumentacja**:
   <https://docs.pytest.org/>
2. E. Breck i in., **The ML Test Score: A Rubric for ML Production Readiness**:
   <https://research.google/pubs/pub46555/>
3. M. Ribeiro i in., **Beyond Accuracy: Behavioral Testing of NLP Models with CheckList**:
   <https://aclanthology.org/2020.acl-main.442/>
4. J. Zhang i in., **Machine Learning Testing: Survey of Landscapes and Horizons**:
   <https://arxiv.org/abs/1906.10742>
5. Hypothesis, **testy oparte na własnościach**:
   <https://hypothesis.readthedocs.io/>
