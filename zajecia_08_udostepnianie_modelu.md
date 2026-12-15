# Zajęcia 8. Udostępnianie modelu: predykcja wsadowa i usługa

## Informacje podstawowe

- **Przedmiot:** Techniki MLOps
- **Czas:** 90 minut
- **Charakter zajęć:** wprowadzenie teoretyczne i ćwiczenie prowadzone
- **Tryb pracy:** indywidualny
- **Wymagania wstępne:** ukończone zajęcia 7, wersjonowany model z sygnaturą we własnym projekcie
- **Środowisko:** notebook `gotowe_notebooki/zajecia_08.ipynb`, usługa uruchamiana lokalnie na `127.0.0.1`
- **Rezultat:** usługa predykcyjna z jawnym kontraktem, jej test, wariant wsadowy i pomiar opóźnienia

---

## 1. Cele zajęć

Po zakończeniu zajęć student:

1. dobiera sposób udostępnienia modelu do charakteru problemu;
2. definiuje jawny, wersjonowany kontrakt wejścia i wyjścia;
3. odróżnia zgodność wsteczną od zmiany łamiącej kontrakt;
4. mierzy opóźnienie w percentylach i rozumie różnicę wobec średniej;
5. projektuje bezpieczne logowanie z identyfikatorem żądania;
6. buduje niezawodne zadanie wsadowe z raportem wykonania.

## 2. Trzy sposoby udostępnienia modelu

| Sposób | Kiedy | Typowe wymagania | Ryzyko |
|---|---|---|---|
| **Wsadowy** | predykcja dla wielu rekordów naraz, wynik potrzebny „na jutro” | harmonogram, idempotencja, raport wykonania | nieaktualne predykcje |
| **Request-response** | predykcja na żądanie użytkownika lub aplikacji | opóźnienie, dostępność, skalowanie | koszt utrzymania usługi |
| **Strumieniowy** | reakcja na zdarzenia w czasie zbliżonym do rzeczywistego | kolejka, przetwarzanie stanowe | najwyższa złożoność operacyjna |

Domyślnym wyborem powinien być **tryb wsadowy**. Jest najtańszy, najprostszy w utrzymaniu i najłatwiejszy do odtworzenia. Usługę online wprowadza się wtedy, gdy istnieje wymaganie, którego tryb wsadowy nie spełnia — na przykład predykcja musi powstać w trakcie interakcji z użytkownikiem.

Pytania rozstrzygające:

- Jak szybko wynik musi być dostępny od momentu pojawienia się danych?
- Czy zbiór obiektów do oceny jest znany z wyprzedzeniem?
- Ile predykcji dziennie i jaki jest ich koszt jednostkowy?
- Co się dzieje, gdy usługa jest niedostępna przez godzinę?

## 3. Kontrakt usługi

### Czym jest API?

**API (interfejs programistyczny)** to sposób, w jaki jedna aplikacja może poprosić drugą o wykonanie zadania. Użytkownik klika przycisk, a aplikacja wysyła żądanie do usługi. API mówi aplikacji, **gdzie wysłać dane, jak je zapisać i jakiej odpowiedzi się spodziewać**. Aplikacja nie musi wiedzieć, jak działa model — to usługa uruchamia go w swoim kodzie.

**Przykład z ćwiczenia:** użytkownik wpisuje cztery wymiary irysa i klika „Rozpoznaj gatunek”. Aplikacja wysyła żądanie HTTP `POST /v1/predict` (`/v1/predict` to ścieżka do operacji przewidywania, czyli endpoint) z danymi w formacie JSON:

```json
{
  "records": [
    {
      "sepal_length_cm": 5.1,
      "sepal_width_cm": 3.5,
      "petal_length_cm": 1.4,
      "petal_width_cm": 0.2
    }
  ]
}
```

Przykładowa odpowiedź `200 OK` zawiera przewidywany gatunek oraz informacje o wersjach i żądaniu:

```json
{
  "contract_version": "v1",
  "model_version": "1.0.0",
  "request_id": "c29b232e-82a1-4ad0-9c88-60948e77f638",
  "predictions": [{"prediction": 0, "label": "setosa"}]
}
```

Aplikacja odczytuje `label` i wyświetla „Przewidywany gatunek: setosa”. Jeśli brakuje wymaganego pomiaru, usługa zwraca `422` z opisem błędu, a model nie jest wywoływany.

```mermaid
sequenceDiagram
    actor U as Użytkownik
    participant A as Aplikacja
    box Usługa predykcyjna
        participant API as FastAPI
        participant V as Walidacja (Pydantic)
        participant P as Kod predykcji
        participant M as Wczytany model
        participant L as Log usługi
    end
    U->>A: Wpisuje wymiary i klika „Rozpoznaj gatunek”
    A->>API: POST /v1/predict z pomiarami w JSON
    API->>V: Sprawdź wymagane pola, typy i zakresy
    alt Dane niezgodne z kontraktem
        V-->>API: Szczegóły błędu
        API-->>A: HTTP 422 z opisem błędu
        A-->>U: Wyświetla komunikat o błędnych danych
    else Dane poprawne
        V-->>API: Zweryfikowane dane
        API->>API: Nadaj identyfikator żądania
        API->>P: Przekaż pomiary do predykcji
        P->>P: Dopasuj nazwy i kolejność kolumn do modelu
        P->>M: Oblicz predykcję
        M-->>P: Numer klasy
        P-->>API: Numer klasy i nazwa gatunku
        API->>L: Zapisz ID, wersje i czas, bez wartości pomiarów
        API-->>A: HTTP 200 z wynikiem, wersjami i ID żądania
        A-->>U: Wyświetla „Przewidywany gatunek: setosa”
    end
```

Aplikacja i użytkownik na diagramie są ilustracją. W notebooku to kod w Pythonie wysyła żądanie i odczytuje odpowiedź. Walidacja, kod predykcji i model to części tej samej usługi, a nie osobne serwery.

### Co ustala kontrakt?

**Kontrakt API** to jawna umowa między usługą a aplikacjami, które z niej korzystają. Obejmuje operacje, strukturę i znaczenie danych w żądaniach i odpowiedziach, kody błędów oraz wersję.

Zasady:

- **Nazwy w API są niezależne od nazw kolumn w modelu.** Kolumna `petal length (cm)` nie powinna wyciekać do interfejsu publicznego. Mapowanie należy do warstwy usługi.
- **Walidacja następuje na brzegu.** Żądanie niezgodne z kontraktem jest odrzucane z kodem 422 i czytelnym opisem, zanim dotknie modelu.
- **Odpowiedź niesie kontekst.** Poza predykcją: wersja modelu, wersja kontraktu i identyfikator żądania.
- **Kontrakt jest wersjonowany w ścieżce**, na przykład `/v1/predict`.

### Zgodność wsteczna

**Zgodność wsteczna** oznacza, że po aktualizacji API **aplikacja, która już z niego korzysta, nadal działa poprawnie bez zmiany swojego kodu**. „Wsteczna” dlatego, że to **nowe API** ma nadal obsługiwać **stare aplikacje**.

W osobnym, uproszczonym przykładzie załóżmy, że aplikacja wysyła do `/v1/predict` samą długość płatka: `{"petal_length": 4.7}`, a API odpowiada `{"species": "versicolor", "confidence": 0.92}`. Aplikacja wyświetla nazwę gatunku i pokazuje `0.92` jako `92%`. To, co wysyła i czego oczekuje w odpowiedzi, jest częścią **kontraktu API**, czyli umowy między aplikacją a usługą.

| Co zmieniamy w API? | Co się stanie ze starą aplikacją? |
|---|---|
| Dodajemy **opcjonalne** pole `include_details` do żądania | **Działa.** Aplikacja nie wie o nowym polu, ale nie musi go wysyłać. |
| Dodajemy `model_version` do odpowiedzi | **Zwykle działa.** Aplikacja nadal znajduje swoje pola. Wyjątkiem jest aplikacja, która odrzuca odpowiedzi z nieznanymi polami. |
| Usuwamy `species` z odpowiedzi | **Nie działa poprawnie.** Aplikacja nie ma skąd wziąć nazwy gatunku. |
| Zmieniamy `confidence` z liczby `0.92` na tekst `"0.92"` | **Łamiemy umowę.** Aplikacja oczekuje liczby, a dostaje tekst. |
| Zaostrzamy walidację, np. odrzucamy długości poniżej `5` | **Nie działa dla części danych.** Żądanie z `4.7`, które wcześniej przechodziło, teraz kończy się błędem. |
| Zmieniamy skalę `confidence` z `0–1` na `0–100` | **Aplikacja może nie zgłosić błędu, ale pokaże zły wynik.** Dostanie liczbę `92` i przeliczy ją po staremu, wyświetlając `9200%`. |

Dlatego zmianę łamiącą umowę można wprowadzić pod `/v2/predict`, a `/v1/predict` zostawić na czas migracji. **Można wymienić model pod `/v1` bez zmiany wersji API** — nowy model może zwracać inne przewidywania, byle aplikacja nadal mogła wysyłać te same żądania i poprawnie rozumieć odpowiedzi.

### FastAPI: z czego składa się usługa w Pythonie?

**FastAPI** to framework Pythona do budowania API działających przez HTTP. Łączy adres i metodę żądania z funkcją w Pythonie, sprawdza dane wejściowe przy pomocy Pydantic i odsyła wynik jako JSON. FastAPI nie przewiduje gatunku irysa — robi to model wywołany przez kod ćwiczenia.

**Obiekt aplikacji i trasy.** `app = FastAPI(...)` tworzy aplikację, a dekorator `@app.get("/health")` mówi: „gdy nadejdzie `GET /health`, uruchom funkcję `health`”.

```python
from fastapi import FastAPI

app = FastAPI(title="Iris service", version="v1")

@app.get("/health")
def health() -> dict:
    return {"status": "alive", "contract_version": "v1"}
```

**Schematy danych (Pydantic).** `PredictRequest` opisuje to, co klient wysyła, a `PredictResponse` — to, co dostaje. To modele *danych*, nie modele ML. Na przykład ujemna długość płatka zostanie odrzucona kodem `422`, zanim ruszy predykcja.

```python
from pydantic import BaseModel, Field

class IrisRecord(BaseModel):
    sepal_length_cm: float = Field(ge=0, le=20)
    sepal_width_cm: float = Field(ge=0, le=20)
    petal_length_cm: float = Field(ge=0, le=20)
    petal_width_cm: float = Field(ge=0, le=20)

class PredictRequest(BaseModel):
    records: list[IrisRecord] = Field(min_length=1, max_length=100)

class Prediction(BaseModel):
    prediction: int
    label: str

class PredictResponse(BaseModel):
    contract_version: str
    model_version: str
    request_id: str
    predictions: list[Prediction]
```

**Funkcja obsługująca żądanie.** FastAPI zamienia odebrany JSON na `PredictRequest`, a następnie wywołuje `predict`. Funkcja `score` wywołuje wczytany model, a `response_model` określa schemat, według którego FastAPI sprawdza i przygotowuje odpowiedź JSON. Poniżej skrót kodu z notebooka, bez wczytywania modelu i logowania:

```python
from uuid import uuid4

from scoring import score

@app.post("/v1/predict", response_model=PredictResponse)
def predict(request: PredictRequest) -> dict:
    return {
        "contract_version": "v1",
        "model_version": MODEL_VERSION,
        "request_id": str(uuid4()),
        "predictions": score(MODEL, [item.model_dump() for item in request.records]),
    }
```

**Serwer i dokumentacja.** W ćwiczeniu aplikację uruchamia **Uvicorn**, czyli serwer nasłuchujący na wybranym porcie. Zapis `uvicorn app:app` oznacza „wczytaj obiekt `app` z pliku `app.py`”. Po uruchomieniu usługi otwórz `BASE_URL + "/docs"` w przeglądarce: FastAPI generuje tam dokumentację, w której możesz wypróbować `POST /v1/predict`.

## 4. Opóźnienie, przepustowość i koszt

Średnie opóźnienie jest metryką mylącą. Jeżeli 95% żądań trwa 20 ms, a 5% trwa sekundę, średnia wynosi około 70 ms i nie opisuje doświadczenia nikogo.

Mierzymy **percentyle**: p50 (mediana), p95 i p99. To p99 decyduje o tym, ilu użytkowników uzna usługę za wolną.

Praktyczne obserwacje:

- **Predykcja zbiorcza jest wielokrotnie tańsza na rekord** niż seria pojedynczych żądań — narzut sieci i serializacji jest stały.
- **Pierwsze żądanie po starcie jest wolne** (wczytanie modelu, inicjalizacja bibliotek). Dlatego istnieje osobny stan „gotowy do ruchu”.
- **Koszt liczymy na tysiąc predykcji**, nie na godzinę pracy usługi. Dopiero wtedy da się porównać wariant wsadowy z online.

## 5. Obsługa błędów i stan usługi

Rozróżniamy dwa różne pytania:

- **liveness** (`/health`) — czy proces żyje; negatywna odpowiedź oznacza restart;
- **readiness** (`/ready`) — czy usługa może przyjmować ruch; model może być jeszcze wczytywany.

Mieszanie tych dwóch stanów jest częstym błędem: usługa, która nie zdążyła wczytać modelu, dostaje ruch i zwraca błędy, albo jest bez końca restartowana.

Kody odpowiedzi:

| Sytuacja | Kod |
|---|---|
| poprawne żądanie | 200 |
| żądanie niezgodne z kontraktem | 422 |
| zbyt wiele rekordów w jednym żądaniu | 422 |
| model niegotowy | 503 |
| błąd wewnętrzny | 500, bez szczegółów w treści odpowiedzi |

## 6. Bezpieczne logowanie

Log usługi predykcyjnej jest jednocześnie najcenniejszym źródłem obserwowalności (zajęcia 11) i najczęstszym miejscem wycieku danych.

Zasady:

- każde żądanie ma **identyfikator** przekazywany do odpowiedzi i zapisywany w logu;
- logujemy **metadane**, nie treść: liczbę rekordów, czas przetwarzania, wersję modelu, kod odpowiedzi;
- wartości cech logujemy wyłącznie w postaci zagregowanej albo na próbce, świadomie i z ustaloną retencją;
- log jest strukturalny (JSON), bo ma być czytany przez maszynę.

## 7. Niezawodne zadanie wsadowe

Zadanie wsadowe też jest sposobem udostępnienia modelu i podlega tym samym wymaganiom co usługa:

- **idempotencja** — powtórne uruchomienie dla tego samego wejścia daje ten sam wynik i nie duplikuje danych;
- **raport wykonania** — liczba rekordów, liczba odrzuconych, czas, wersja modelu, wersja danych;
- **obsługa rekordów niepoprawnych** — odrzucamy pojedyncze rekordy i raportujemy, zamiast przerywać całość;
- **ten sam kod scoringowy** co w usłudze — inaczej wracamy do problemu z zajęć 4.

## 8. Ćwiczenie praktyczne

### Cel

Zbudowanie usługi predykcyjnej z jawnym kontraktem, testu kontraktu, wariantu wsadowego oraz pomiaru opóźnienia.

Pracujesz z notebookiem `gotowe_notebooki/zajecia_08.ipynb`. Usługa uruchamiana jest lokalnie jako osobny proces i zatrzymywana na końcu notebooka.

### Punkty kontrolne

1. **Żądanie niezgodne z kontraktem.** Wyślij żądanie z brakującym polem, błędnym typem i wartością spoza zakresu. Jaki kod i jaki opis błędu otrzymujesz?
2. **Złamanie kontraktu odpowiedzi.** Usuń pole z odpowiedzi usługi. Który test to wykrył i co zobaczyłby konsument, gdyby testu nie było?
3. **Opóźnienie.** Porównaj p50, p95 i p99 dla żądań pojedynczych i zbiorczych. Ile razy tańszy jest rekord w żądaniu zbiorczym?

### Oczekiwana struktura artefaktów

```text
artifacts/
└── zajecia_08/
    ├── models/model.joblib
    ├── src/{app.py,scoring.py,batch.py}
    └── reports/
        ├── latency.json
        ├── batch_report.json
        └── predictions.csv
```

## 9. Zadanie projektowe (po zajęciach)

1. Udostępnij swój model jako usługę HTTP **albo** jako niezawodne zadanie wsadowe — wybór uzasadnij charakterem problemu.
2. Zdefiniuj jawny, wersjonowany kontrakt wejścia i wyjścia; nazwy w API mają być niezależne od nazw kolumn modelu.
3. Napisz **test kontraktu** uruchamiany razem z resztą zestawu z zajęć 6.
4. Dodaj sprawdzenie stanu (`/health` i `/ready` albo ich odpowiednik w zadaniu wsadowym).
5. Wprowadź logowanie strukturalne z identyfikatorem żądania, bez danych wrażliwych.
6. Zmierz opóźnienie w percentylach albo czas przetworzenia paczki i zapisz wynik jako artefakt.
7. Opisz w dokumentacji, co się stanie przy niedostępności usługi przez godzinę.

**Kryterium ukończenia:** inna osoba potrafi wywołać twój model, znając wyłącznie opis kontraktu, bez czytania kodu.

## 10. Literatura

1. FastAPI, **dokumentacja**:
   <https://fastapi.tiangolo.com/>
2. Pydantic, **walidacja modeli danych**:
   <https://docs.pydantic.dev/>
3. Google SRE Book, **Monitoring Distributed Systems** — percentyle i SLI:
   <https://sre.google/sre-book/monitoring-distributed-systems/>
4. Microsoft, **API versioning and backward compatibility guidance**:
   <https://learn.microsoft.com/azure/architecture/best-practices/api-design>
5. MLflow, **Deploy models — batch i online**:
   <https://mlflow.org/docs/latest/deployment/>
