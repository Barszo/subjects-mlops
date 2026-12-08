# Zajęcia 7. Pakowanie modelu, rejestr i karta modelu

## Informacje podstawowe

- **Przedmiot:** Techniki MLOps
- **Czas:** 90 minut
- **Charakter zajęć:** wprowadzenie teoretyczne i ćwiczenie prowadzone
- **Tryb pracy:** indywidualny
- **Wymagania wstępne:** ukończone zajęcia 6, śledzenie eksperymentów i testy we własnym projekcie
- **Środowisko:** notebook `gotowe_notebooki/zajecia_07.ipynb`, lokalny rejestr modeli MLflow na bazie SQLite
- **Rezultat:** wersjonowany artefakt modelu z sygnaturą, wpis w rejestrze z aliasem, bramka jakości i karta modelu

---

## 1. Cele zajęć

Po zakończeniu zajęć student:

1. wyjaśnia, z czego składa się model jako artefakt;
2. zapisuje sygnaturę wejścia i wyjścia oraz rozumie, przed czym chroni;
3. ocenia ryzyko formatów serializacji i zna bezpieczniejsze alternatywy;
4. rejestruje wersję modelu i zarządza nią przy pomocy aliasów;
5. implementuje bramkę jakości blokującą promocję gorszego modelu;
6. tworzy kartę modelu i potrafi przejść od wdrożonej wersji do kodu, danych i eksperymentu.

## 2. Model to nie plik z wagami

Plik `model.pkl` sam w sobie jest bezużyteczny. Żeby model dało się uruchomić w innym miejscu i innym czasie, artefakt musi zawierać cztery rzeczy:

| Element | Bez niego | Przykład |
|---|---|---|
| **Wagi / struktura** | nie ma czego uruchomić | wytrenowany estymator |
| **Kod transformacji** | wejście trzeba przygotować „na czuja” | `Pipeline` z `ColumnTransformer` |
| **Zależności** | model nie wczyta się w innym środowisku | lista bibliotek i wersja Pythona |
| **Sygnatura** | nie wiadomo, co podać na wejściu i co przyjdzie na wyjściu | nazwy kolumn, typy, kształt wyjścia |

Dodatkowo artefakt powinien nieść **metadane**: metryki, wersję danych, identyfikator przebiegu i commita. To one zamieniają plik w coś, o czym da się prowadzić sensowną rozmowę.

## 3. Sygnatura modelu

Sygnatura to kontrakt modelu zapisany razem z nim. Deklaruje nazwy i typy kolumn wejściowych oraz typ i kształt wyjścia.

Chroni przed trzema klasami błędów:

- **brakująca kolumna** — model dostaje trzy cechy zamiast czterech;
- **zły typ** — liczba przyszła jako tekst, bo pośrednik zserializował ją przez JSON;
- **zła kolejność** — jeżeli model operuje pozycyjnie, kolejność decyduje o wyniku (zajęcia 4).

Bez sygnatury każdy z tych błędów kończy się **cichą, błędną predykcją**. Z sygnaturą kończy się czytelnym wyjątkiem w momencie wywołania. To jest różnica między incydentem wykrytym w pierwszej minucie a wykrytym po miesiącu.

Do artefaktu warto dołączyć też **przykład wejścia** — kilka rzeczywistych wierszy. Służy jako dokumentacja i jako dane do testu dymnego po wdrożeniu.

## 4. Formaty serializacji modeli i ich ryzyko

Serializacja to zapis stanu obiektu do pliku lub zestawu plików. Nie ma jednego formatu odpowiedniego dla każdego modelu: wybór zależy od tego, **co chcemy później zrobić**.

Weźmy prostą sieć neuronową w Keras: cztery cechy wejściowe, warstwa ukryta z ośmioma neuronami i jeden wynik klasyfikacji. Wytrenujemy ją na sztucznych danych: etykieta wynosi `1`, gdy `x₀ + x₁ − 0,5x₂ > 0`, a w przeciwnym razie `0`. Czwarta cecha jest nieistotna. To przykład dydaktyczny, nie rzeczywisty problem biznesowy.

Przykład wymaga NumPy oraz TensorFlow z Keras 3; TensorFlow nie jest częścią wspólnych zależności notebooków przedmiotu.

```python
import numpy as np
import tensorflow as tf
from tensorflow import keras

keras.utils.set_random_seed(42)
rng = np.random.default_rng(42)
X = rng.normal(size=(512, 4)).astype("float32")
y = (X[:, 0] + X[:, 1] - 0.5 * X[:, 2] > 0).astype("float32")
X_train, X_test = X[:400], X[400:]
y_train, y_test = y[:400], y[400:]

model = keras.Sequential([
    keras.Input(shape=(4,), name="features"),
    keras.layers.Dense(8, activation="relu"),
    keras.layers.Dense(1, activation="sigmoid", name="score"),
])
model.compile(
    optimizer=keras.optimizers.Adam(learning_rate=0.01),
    loss="binary_crossentropy",
    metrics=["accuracy"],
)

EPOCHS = 20
history = model.fit(
    X_train, y_train,
    epochs=EPOCHS,
    batch_size=32,
    validation_split=0.2,
    verbose=0,
)
for epoch in (0, EPOCHS - 1):
    print(
        f"Epoka {epoch + 1}: "
        f"loss={history.history['loss'][epoch]:.3f}, "
        f"val_accuracy={history.history['val_accuracy'][epoch]:.3f}"
    )
test_metrics = model.evaluate(X_test, y_test, verbose=0, return_dict=True)
print(f"Test accuracy: {test_metrics['accuracy']:.3f}")
print(f"Liczba parametrów: {model.count_params()}")
```

**Poglądowy przykład wyniku** — liczby metryk poniżej ilustrują sposób czytania wyjścia, nie są zapisem wykonania tego kodu. Rzeczywiste wartości zależą m.in. od wersji bibliotek i sprzętu, nawet przy ustawionym ziarnie losowości:

```text
Epoka 1: loss=0.600, val_accuracy=0.800
Epoka 20: loss=0.100, val_accuracy=0.975
Test accuracy: 0.964
Liczba parametrów: 49
```

`loss` mierzy błąd na danych treningowych, `val_accuracy` — trafność na wydzielonej części walidacyjnej, a `Test accuracy` — trafność na osobnym zbiorze testowym. `fit()` zmienił liczby przechowywane w wagach i biasach, ale nie zmienił liczby warstw ani ich rozmiarów.

W zależności od celu możemy zapisać tylko liczby nauczone przez sieć, cały model potrzebny do predykcji, dodatkowy stan treningu albo gotowy graf do uruchomienia w środowisku inferencyjnym:

### Co właściwie zapisujemy?

| Zapis | Co zwykle zawiera | Co konkretnie zapisujemy dla tej sieci i jak | Co jest potrzebne po wczytaniu |
|---|---|---|---|
| **Wagi / parametry** | wyuczone wartości, a czasem także bufory, np. statystyki batch normalization | **Cztery tablice parametrów sieci:** macierz wag `(4, 8)` i bias `(8,)` pierwszej warstwy oraz macierz wag `(8, 1)` i bias `(1,)` drugiej. Łącznie 49 wartości. `model.get_weights()` zwraca je jako tablice NumPy; `model.save_weights("model.weights.h5")` zapisuje stan do HDF5, nie do pickle ani pliku `.npy`. Nie zapisuje architektury ani aktywacji. Uwaga: w Keras 3 zapis skompilowanego modelu może obejmować także zmienne optymalizatora — nazwa „weights” nie gwarantuje, że plik zawiera wyłącznie te cztery tablice. | odtworzenie zgodnej architektury, następnie `load_weights()`; odczyt ewentualnego stanu optymalizatora również wymaga zgodnego, zbudowanego optymalizatora |
| **Model** | parametry oraz, zależnie od formatu, strukturę lub konfigurację | `model.save("model.keras")` tworzy **archiwum ZIP**: konfigurację JSON opisującą warstwy, ich połączenia i aktywacje; stan liczbowy w HDF5; metadane. Dla tego skompilowanego i wytrenowanego modelu zapisuje również konfigurację kompilacji oraz optymalizator Adam i jego stan. To nie kopia kodu źródłowego Pythona. Dane treningowe i obiekt `history` nie są automatycznie dołączane. | `keras.models.load_model("model.keras")`; tutaj standardowe warstwy są znane Keras, ale własne klasy mogą wymagać dodatkowego kodu |
| **Checkpoint treningowy** | stan modelu i dodatkowo np. stan optymalizatora, numer epoki i scheduler | `tf.train.Checkpoint` ze wskazanymi `model`, `optimizer` i `epoch` zapisuje **stan zmiennych**: wagi, stan Adama (m.in. estymaty pierwszego i drugiego momentu gradientów oraz licznik aktualizacji) i jawnie dodaną epokę `20`. Powstają plik indeksu `.index` i pliki danych `.data-*`, a nie opis architektury. Epochę trzeba dodać samemu; sam checkpoint nie odczytuje jej z `history`. | utworzenie zgodnego modelu, optymalizatora i śledzonych zmiennych, następnie `restore()`; do dokładnego wznowienia również stan danych i losowości |
| **Eksport do inferencji** | obliczenia potrzebne do predykcji, zwykle wraz z wagami | `model.export("saved_model")` tworzy **katalog SavedModel**: graf operacji w `saved_model.pb`, wagi w `variables/` oraz opis punktu wejścia `serve`. Graf realizuje mnożenia macierzowe, dodawanie biasów, ReLU i sigmoid dla wejścia `(liczba_próbek, 4)`. To uruchamialny opis predykcji, a nie tylko cztery tablice. Eksport Keras do inferencji nie służy do zachowania optymalizatora ani historii treningu. | TensorFlow lub zgodny system servingowy; w Pythonie `tf.saved_model.load(...)`, następnie wywołanie `serve()` |

**Czy wagi to macierze NumPy?** Podczas działania TensorFlow przechowuje je jako zmienne/tensory. `get_weights()` udostępnia ich wartości jako tablice NumPy, które można obejrzeć lub zapisać niezależnie od Keras:

```python
w_hidden, b_hidden, w_output, b_output = model.get_weights()
print([array.shape for array in model.get_weights()])
# [(4, 8), (8,), (8, 1), (1,)]

np.savez(
    "weights.npz",
    w_hidden=w_hidden,
    b_hidden=b_hidden,
    w_output=w_output,
    b_output=b_output,
)
```

Ten plik `.npz` zawiera tylko cztery nazwane tablice, bez optymalizatora. Nie informuje, że trzeba zastosować ReLU i sigmoid ani jak połączyć warstwy. Aby go użyć, trzeba samodzielnie utworzyć tę samą sieć i przekazać tablice w odpowiedniej kolejności przez `model.set_weights(...)`. `save_weights()` / `load_weights()` to wygodniejszy, standardowy mechanizm Keras, ale jego plik może zawierać więcej stanu niż samo `get_weights()`.

Poniższe polecenia pokazują cztery warianty zapisu **tego samego modelu po powyższym treningu**; nie trzeba stosować wszystkich naraz:

```python
model.save_weights("model.weights.h5")
model.save("model.keras")

checkpoint = tf.train.Checkpoint(
    model=model,
    optimizer=model.optimizer,
    epoch=tf.Variable(EPOCHS, dtype=tf.int64),
)
checkpoint_path = checkpoint.save("checkpoints/ckpt")

model.export("saved_model")
```

Granica między „modelem” a „checkpointem” zależy od biblioteki: `.keras` również zachowuje stan optymalizatora, więc może służyć do kontynuowania treningu. Osobny checkpoint pozwala jawnie wskazać dodatkowe zmienne procesu, np. epokę. Żaden z tych zapisów nie obejmuje automatycznie wszystkiego, co jest potrzebne do dokładnego wznowienia eksperymentu.

„Cały model” nie oznacza automatycznie całego systemu ML. Tokenizer, preprocessing wykonywany poza modelem, słownik etykiet, wersje zależności i sygnatura mogą wymagać osobnego zapisu. Również checkpoint nie gwarantuje identycznego przebiegu treningu bez odtworzenia danych, losowości i środowiska.

### Porównanie najczęstszych formatów

| Format / mechanizm | Typowe biblioteki | Co zapisuje | Najważniejsze ograniczenie |
|---|---|---|---|
| **pickle / joblib / cloudpickle** | Python, scikit-learn | obiekt Pythona, np. wytrenowany pipeline | wczytanie może wykonać dowolny kod; zależność od środowiska |
| **skops** | scikit-learn | obsługiwane obiekty i pipeline'y | typy spoza listy zaufanych trzeba zweryfikować; nie każdy obiekt jest obsługiwany |
| **`.keras` / HDF5 `.h5`** | Keras / TensorFlow | model Keras albo, osobno, same wagi HDF5 | własne komponenty mogą wymagać kodu; `.h5` całego modelu to starszy format |
| **SavedModel** | TensorFlow | katalog z grafem, zmiennymi i sygnaturami do uruchomienia | eksport do inferencji to niekoniecznie model Keras gotowy do dalszego treningu |
| **checkpoint TensorFlow** | TensorFlow | stan wskazanych obiektów, np. modelu i optymalizatora | wymaga odtworzenia zgodnych obiektów; nie jest samodzielnym modelem do wdrożenia |
| **`torch.save` `.pt` / `.pth`** | PyTorch | np. `state_dict`, checkpoint lub cały obiekt | używa mechanizmów pickle; samo rozszerzenie nie określa zawartości |
| **safetensors** | PyTorch, ekosystem Hugging Face | nazwane tensory, np. wagi | nie zapisuje definicji architektury ani dowolnego stanu Pythona |
| **ONNX** | scikit-learn, PyTorch i inne po konwersji | graf inferencji i parametry | konwersja i operatory nie zawsze są wspierane; wyniki trzeba porównać |
| **JSON / UBJSON** | XGBoost | natywny model, m.in. drzewa i funkcję celu | nie zapisuje dowolnego kodu Pythona ani pełnego stanu procesu treningu |
| **natywny format LightGBM / CatBoost** | LightGBM / CatBoost | wytrenowany model danej biblioteki | potrzebny jest zgodny runtime; nie zapisuje zewnętrznego preprocessingu |

Rozszerzenie pliku jest wskazówką, nie gwarancją zawartości ani bezpieczeństwa. HDF5 jest ogólnym kontenerem danych, a nie synonimem modelu Keras; podobnie dwa pliki JSON z różnych bibliotek nie są zamienne.

### Bezpieczeństwo: pickle i alternatywy

`pickle`, a także oparte na nim `joblib` i `cloudpickle`, potrafią odtworzyć obiekty Pythona, ale **wczytanie może wykonać dowolny kod**. Złośliwy artefakt może działać z uprawnieniami procesu, który go ładuje. Dotyczy to również pełnych obiektów zapisanych przez `torch.save`.

- Traktuj podmianę artefaktu jak atak na łańcuch dostaw; samo skanowanie zależności nie sprawdza jego zawartości.
- Pobieraj modele z kontrolowanego źródła, ograniczaj dostęp do magazynu i weryfikuj integralność, np. podpis lub skrót otrzymany z zaufanego kanału. Sam skrót zapisany obok pliku nie potwierdza jego pochodzenia.
- `skops`, `safetensors` oraz grafy ONNX ograniczają ryzyko związane z pickle, ale **żaden format nie jest gwarancją bezpieczeństwa**: możliwe są np. błędy parsera, wyczerpanie zasobów lub złośliwe operacje. Weryfikuj pochodzenie i uruchamiaj niezaufane artefakty w izolacji.
- `torch.load(..., weights_only=True)` ogranicza dozwolone operacje podczas odczytu, ale nie czyni nieznanego pliku bezwarunkowo bezpiecznym. Nie przełączaj na `weights_only=False` tylko po to, żeby obejść błąd dla nieznanego pliku.

Nie chodzi o zakaz `joblib` w projekcie studenckim. Chodzi o świadomy wybór i kontrolę pochodzenia artefaktu.

### Przykłady zapisu i odczytu

Poniższe fragmenty są **niezależnymi przykładami**, a nie jednym programem. `model`, `pipeline`, `booster` i `tokenizer` oznaczają odpowiednie, wcześniej utworzone i wytrenowane obiekty. Przykłady wymagają wskazanych bibliotek; nie wszystkie są zależnościami notebooków przedmiotu.

#### scikit-learn: pickle i joblib

Najczęściej warto zapisać cały `Pipeline`, a nie tylko estymator: wtedy zawiera również obsługiwane transformacje, które były jego częścią.

```python
import pickle
import joblib

# pipeline: wytrenowany sklearn.pipeline.Pipeline
with open("pipeline.pkl", "wb") as file:
    pickle.dump(pipeline, file)
with open("pipeline.pkl", "rb") as file:
    restored_pickle = pickle.load(file)  # tylko z zaufanego źródła

joblib.dump(pipeline, "pipeline.joblib")
restored_joblib = joblib.load("pipeline.joblib")  # tylko z zaufanego źródła
```

`joblib` dobrze obsługuje duże tablice NumPy i oferuje m.in. kompresję i memory mapping; nie usuwa ryzyka pickle. `cloudpickle` potrafi serializować więcej konstrukcji Pythona, np. niektóre funkcje definiowane interaktywnie, ale ma to samo ryzyko i utrudnia przenoszenie między środowiskami. Przy odczycie potrzebne są zgodne biblioteki i dostępne definicje własnych klas. Wczytywanie modeli scikit-learn między różnymi wersjami tej biblioteki nie jest wspierane.

#### scikit-learn: skops

`skops.io` nie używa pickle i domyślnie dopuszcza znane, zaufane typy. Dodatkowe typy wymagają świadomej decyzji odbiorcy:

```python
import skops.io as sio

sio.dump(pipeline, "pipeline.skops")
unknown = sio.get_untrusted_types(file="pipeline.skops")
print("Typy wymagające weryfikacji:", unknown)

# Po niezależnej weryfikacji dodaj tylko niezbędne typy do listy.
# Dla pipeline'u korzystającego wyłącznie z typów domyślnie zaufanych:
approved_types = []
restored = sio.load("pipeline.skops", trusted=approved_types)
```

Jeśli lista `unknown` nie jest pusta, powyższy odczyt może zgłosić błąd. Sprawdź każdy typ i po zatwierdzeniu wpisz jego nazwę do `approved_types`; nie przekazuj automatycznie całej listy `unknown` jako zaufanej. Własny kod nadal musi być dostępny w środowisku odbiorcy.

#### Keras / TensorFlow: cały model, same wagi i eksport

W Keras 3 format `.keras` przechowuje konfigurację modelu, wagi oraz stan optymalizatora, jeśli jest dostępny. Jest dobrym punktem wyjścia, gdy chcemy ponownie pracować z modelem w Keras.

```python
from tensorflow import keras

model.save("model.keras")
restored = keras.models.load_model("model.keras")

# Starszy format całego modelu, przydatny np. dla istniejących integracji:
model.save("model.h5")
restored_legacy = keras.models.load_model("model.h5")
```

Własne warstwy i funkcje mogą wymagać rejestracji lub przekazania przez `custom_objects`; ich kod nie jest magicznie osadzony w pliku. Zwróć uwagę na wersje Keras i TensorFlow oraz pochodzenie modelu.

Gdy potrzebujemy tylko wag:

```python
# build_model() tworzy taką samą architekturę jak wytrenowany model.
model.save_weights("model.weights.h5")
restored = build_model()
restored.load_weights("model.weights.h5")
```

Wagi nie odtwarzają architektury, zewnętrznego preprocessingu ani pełnego stanu treningu. Dla wdrożenia TensorFlow można zamiast tego wyeksportować model do SavedModel:

```python
import tensorflow as tf

model.export("saved_model")  # Keras 3; katalog do inferencji
served = tf.saved_model.load("saved_model")
predictions = served.serve(input_data)
```

SavedModel zawiera graf i zmienne, a eksport Keras udostępnia punkt wejścia `serve`. W Keras 3 `load_model()` nie służy do odczytu tego eksportu jako zwykłego modelu Keras. Eksport może mieć ograniczenia dotyczące operatorów i kształtów wejścia.

#### TensorFlow: checkpoint do wznowienia treningu

```python
import tensorflow as tf

# model i optimizer są obiektami używanymi w treningu.
checkpoint = tf.train.Checkpoint(model=model, optimizer=optimizer)
save_path = checkpoint.save("checkpoints/ckpt")

# W nowym procesie utwórz zgodny model i optymalizator,
# a następnie odtwórz je przez Checkpoint o tych samych nazwach pól.
restored_checkpoint = tf.train.Checkpoint(model=model, optimizer=optimizer)
status = restored_checkpoint.restore(save_path)
```

TensorFlow może odtworzyć część zmiennych dopiero po ich utworzeniu. Zapisz osobno lub jako obiekty śledzone także potrzebne informacje o kroku, danych i losowości; sprawdź status odtwarzania po zbudowaniu modelu i optymalizatora. Checkpoint nie zastępuje eksportu do inferencji.

#### PyTorch: wagi, cały obiekt i checkpoint

Zalecanym sposobem zapisu wag jest `state_dict`: słownik parametrów i zarejestrowanych buforów.

```python
import torch

torch.save(model.state_dict(), "weights.pth")

# build_model() tworzy tę samą architekturę.
restored = build_model()
state = torch.load("weights.pth", map_location="cpu", weights_only=True)
restored.load_state_dict(state)
restored.eval()  # tryb inferencji, m.in. dla dropout i batch normalization
```

`torch.save(model, "model.pth")` zapisuje cały obiekt Pythona, ale jest silniej związany ze strukturą kodu i wymaga nieograniczonego odczytu pickle (`weights_only=False`). Używaj go tylko dla zaufanych artefaktów; sama definicja klasy musi pozostać dostępna pod właściwą ścieżką.

Przy wznowieniu treningu zapisz więcej niż same wagi:

```python
torch.save({
    "epoch": epoch,
    "model": model.state_dict(),
    "optimizer": optimizer.state_dict(),
}, "checkpoint.pth")

# model i optimizer muszą być wcześniej utworzone.
checkpoint = torch.load("checkpoint.pth", map_location="cpu", weights_only=True)
model.load_state_dict(checkpoint["model"])
optimizer.load_state_dict(checkpoint["optimizer"])
next_epoch = checkpoint["epoch"] + 1
```

Jeśli trening używa schedulera, generatorów losowych lub mechanizmu próbkowania danych, ich stan również trzeba uwzględnić. Checkpoint zawierający dowolne obiekty Pythona może nie dać się wczytać w trybie `weights_only=True`.

#### safetensors i modele Hugging Face

`safetensors` zapisuje tensory bez pickle. W PyTorch można zapisać nimi stan modelu:

```python
from safetensors.torch import save_model, load_model

save_model(model, "model.safetensors")
restored = build_model()  # zgodna architektura
load_model(restored, "model.safetensors")
restored.eval()
```

Funkcje `save_model` i `load_model` obsługują także przypadki współdzielenia tensorów w modelu. Plik nie zawiera kodu architektury ani pełnego stanu treningu.

Dla modelu z biblioteki Transformers wygodniejszy jest zapis katalogu z konfiguracją i wagami; tokenizer zapisujemy osobno:

```python
from transformers import AutoModelForSequenceClassification, AutoTokenizer

model.save_pretrained("hf_model", safe_serialization=True)
tokenizer.save_pretrained("hf_model")

restored = AutoModelForSequenceClassification.from_pretrained("hf_model")
restored_tokenizer = AutoTokenizer.from_pretrained("hf_model")
```

Wybierz klasę `AutoModel...` zgodną z zadaniem. Duże wagi mogą być podzielone na kilka plików. Uważaj na modele wymagające własnego kodu i opcję `trust_remote_code=True`: bezpieczny format wag nie sprawia, że uruchamianie niezweryfikowanego kodu staje się bezpieczne.

#### ONNX: przenośny graf inferencji

ONNX opisuje graf obliczeń, a ONNX Runtime wykonuje predykcję bez odtwarzania obiektu scikit-learn. Konwertery nie obsługują wszystkich modeli i własnych transformacji.

```python
import numpy as np
import onnxruntime as ort
from skl2onnx import to_onnx

# pipeline przyjmuje wyłącznie numeryczne wejście float32 z czterema cechami.
sample = np.zeros((1, 4), dtype=np.float32)
onnx_model = to_onnx(pipeline, sample)
with open("pipeline.onnx", "wb") as file:
    file.write(onnx_model.SerializeToString())

session = ort.InferenceSession("pipeline.onnx", providers=["CPUExecutionProvider"])
input_name = session.get_inputs()[0].name
outputs = session.run(None, {input_name: sample})
```

Potrzebne są `skl2onnx` i `onnxruntime`; modele PyTorch również można eksportować do ONNX za pomocą `torch.onnx.export`. Typy, kształty, operatory i wersja ONNX/opset muszą pasować do runtime'u. Wyjście ONNX może mieć inny układ niż wynik oryginalnego API — porównaj predykcje na reprezentatywnych danych, z uwzględnieniem tolerancji numerycznej. ONNX służy przede wszystkim do inferencji, nie do odtworzenia oryginalnego obiektu treningowego.

#### XGBoost: JSON i UBJSON

XGBoost oferuje własny zapis modelu, niezależny od serializacji obiektu Python:

```python
import xgboost as xgb

# booster: wytrenowany xgb.Booster
booster.save_model("model.json")  # czytelny tekstowo JSON
booster.save_model("model.ubj")   # binarny UBJSON

restored = xgb.Booster()
restored.load_model("model.ubj")
```

`save_model` jest dostępne także w interfejsie `XGBClassifier` / `XGBRegressor`; przy odczycie użyj odpowiedniej klasy. Natywny model zawiera drzewa i informacje potrzebne do predykcji, ale nie zapisuje np. własnych funkcji celu, metryk i callbacków Pythona ani wszystkich parametrów procesu treningu. JSON/UBJSON jest przeznaczony do trwalszego przechowywania modelu niż snapshot obiektu przez pickle; oba formaty mają tę samą strukturę danych, lecz inną reprezentację. Zapisz osobno konfigurację i preprocessing.

#### LightGBM i CatBoost: formaty natywne

```python
import lightgbm as lgb
from catboost import CatBoostClassifier

# lgb_model: wytrenowany lgb.Booster
lgb_model.save_model("lightgbm.txt")
restored_lgb = lgb.Booster(model_file="lightgbm.txt")

# cat_model: wytrenowany CatBoostClassifier
cat_model.save_model("catboost.cbm", format="cbm")
restored_cat = CatBoostClassifier()
restored_cat.load_model("catboost.cbm")
```

W interfejsie `LGBMClassifier` / `LGBMRegressor` dostęp do natywnego boostera uzyskasz przez `model.booster_`. CatBoost oferuje również eksport m.in. do JSON i ONNX, ale dostępność zależy od właściwości modelu; eksport ONNX ma ograniczenia dla cech kategorycznych. Format `.cbm` jest natywnym binarnym formatem CatBoost, a `lightgbm.txt` — natywnym tekstowym formatem LightGBM. Żaden z nich nie zapisuje automatycznie transformacji wykonywanych poza modelem.

### Jak wybrać format w praktyce?

1. **Pipeline scikit-learn w kontrolowanym środowisku:** `joblib` jest wygodny; rozważ `skops`, jeśli zależy Ci na ograniczeniu ryzyka pickle.
2. **Sieć do dalszej pracy w tym samym frameworku:** `.keras` dla Keras albo `state_dict` / `safetensors` wraz z architekturą dla PyTorch. Do wznowienia treningu zapisz dodatkowo checkpoint.
3. **Predykcja w innym środowisku:** rozważ ONNX lub eksport SavedModel dla TensorFlow. Najpierw sprawdź obsługę modelu i zgodność wyników.
4. **Modele drzewiaste:** preferuj natywny zapis XGBoost, LightGBM lub CatBoost; osobno zachowaj zewnętrzny preprocessing i konfigurację.
5. **Niezależnie od formatu:** wersjonuj zależności, kod, dane, sygnaturę i metadane; przetestuj odczyt w docelowym środowisku i porównaj predykcje przed zapisem i po odczycie.

## 5. Rejestr modeli

Rejestr jest katalogiem modeli oddzielonym od katalogu eksperymentów. Eksperyment odpowiada na pytanie „co próbowaliśmy”, rejestr — „co jest używane”.

Rejestr dostarcza:

- **nazwę modelu** — stabilny identyfikator dla konsumentów;
- **wersje** — identyfikatory konkretnych artefaktów; artefaktu danej wersji nie należy nadpisywać, choć jej opis i tagi mogą się zmieniać;
- **aliasy** — ruchome wskaźniki na wersję, np. `champion`, `challenger`;
- **tagi i opis** — metadane wersji;
- **historię zmian / audyt** — zależnie od narzędzia i konfiguracji; sam alias nie gwarantuje kompletnego dziennika tego, kto i dlaczego go przesunął.

### Gdzie rejestrować modele?

Rejestr przechowuje **wpisy i metadane**, a magazyn artefaktów — **pliki modelu**. Mogą należeć do tej samej platformy, ale są różnymi elementami systemu. Na przykład w MLflow baza SQLite lub PostgreSQL przechowuje metadane, a katalog lokalny albo S3 — pliki. Samo skopiowanie `model.keras` do S3 nie tworzy jeszcze rejestru.

| Rozwiązanie | Gdzie są wpisy i pliki | Jak rejestrować i kiedy wybrać |
|---|---|---|
| **Lokalny MLflow** | metadane w SQLite, pliki w lokalnym katalogu | API Pythona albo UI; dobry do zajęć i pracy jednej osoby |
| **Wspólny serwer MLflow** | np. PostgreSQL oraz magazyn S3, Azure Blob lub GCS | job treningowy loguje model do serwera, job walidacyjny zarządza wersjami; dobry dla zespołu |
| **Databricks / Unity Catalog** | rejestr i uprawnienia zarządzane przez platformę | API MLflow; model ma nazwę w katalogu i schemacie; przydatny, gdy dane i trening już działają na Databricks |
| **Amazon SageMaker Model Registry** | wersje w grupie model packages, artefakty zwykle w S3 | konsola, SDK lub krok SageMaker Pipelines; zatwierdzenie model package jest odrębne od wdrożenia |
| **Azure Machine Learning** | wersjonowany model asset w workspace lub współdzielonym registry, pliki w magazynie platformy | studio, CLI lub SDK; można rejestrować pliki lokalne albo wynik joba |
| **Vertex AI Model Registry** | zasób modelu i jego wersje, artefakty np. w GCS | konsola, SDK lub pipeline; model następnie wdraża się na endpoint |
| **Git + DVC / magazyn obiektowy** | Git przechowuje manifesty i dokumentację, DVC lub magazyn — duże pliki | lekki wariant dla małego projektu; wersje, promocję, audyt i uprawnienia trzeba zorganizować samodzielnie |
| **Hugging Face Hub** | repozytorium modelu z plikami, kartą i historią commitów | upload przez bibliotekę lub UI; wygodny do publikowania modeli, ale nie zastępuje automatycznie firmowych bramek i procesu wdrożenia |

W rozwiązaniu zespołowym rozdziel uprawnienia: trening może dodawać kandydatów, ale tylko kontrolowany proces promocji powinien zmieniać wskaźnik produkcyjny. Nie wpisuj haseł ani tokenów do notebooka — użyj mechanizmu tożsamości platformy lub sekretów CI.

### Przykład: rejestracja kandydata w MLflow

Poniższe przykłady dla sekcji 5–7 tworzą jeden przepływ dla **pipeline'u scikit-learn z zajęć**, nie dla wcześniejszej sieci Keras. Zakładamy, że mamy wytrenowany `pipeline`, dane `x_train`, wydzielony zbiór walidacyjny `x_valid`, `y_valid` oraz rzeczywiste identyfikatory `git_commit` i `data_sha256`. Zbiór testowy końcowej oceny pozostaje poza wyborem kandydatów.

```python
from pathlib import Path

import mlflow
import mlflow.sklearn
from mlflow import MlflowClient
from mlflow.models import infer_signature
from sklearn.metrics import f1_score

base = Path("artifacts/zajecia_07").resolve()
artifact_dir = base / "mlartifacts"
artifact_dir.mkdir(parents=True, exist_ok=True)
tracking_uri = "sqlite:///" + (base / "mlflow.db").as_posix()
mlflow.set_tracking_uri(tracking_uri)

experiment_name = "zajecia_07_rejestr_przyklad"
if mlflow.get_experiment_by_name(experiment_name) is None:
    mlflow.create_experiment(
        experiment_name, artifact_location=artifact_dir.as_uri()
    )
mlflow.set_experiment(experiment_name)
client = MlflowClient()
model_name = "iris_classifier"

with mlflow.start_run(run_name="training_candidate") as training_run:
    predictions = pipeline.predict(x_valid)
    mlflow.log_metric(
        "f1_macro_val", f1_score(y_valid, predictions, average="macro")
    )
    mlflow.set_tags({"git_commit": git_commit, "data_sha256": data_sha256})
    model_info = mlflow.sklearn.log_model(
        sk_model=pipeline,
        name="model",
        serialization_format="skops",
        signature=infer_signature(x_train, pipeline.predict(x_train)),
        input_example=x_train.head(3),
    )

candidate = mlflow.register_model(model_info.model_uri, model_name)
client.set_model_version_tag(
    model_name, candidate.version, "quality_status", "not_evaluated"
)
client.set_registered_model_alias(model_name, "candidate", candidate.version)
```

Ten przykład używa MLflow 3.x i obsługi `skops` dostępnej w wersji używanej na zajęciach. Dla starszych wersji sprawdź obsługiwane formaty. Rejestracja tworzy wersję i powiązanie z zapisanym modelem; **nie uruchamia serwera predykcji i nie oznacza zatwierdzenia jakości**.

W UI można otworzyć zapisany model, wybrać **Register Model**, a następnie wskazać nową lub istniejącą nazwę. W pipeline'ach preferujemy API: ten sam krok działa automatycznie po każdym treningu.

Dla wspólnego MLflow zamiast lokalnego URI ustaw adres serwera, np. `mlflow.set_tracking_uri("https://mlflow.example.org")`. Bazę i magazyn artefaktów konfiguruje wtedy administrator serwera, a nie każdy notebook. Samo skierowanie klienta do serwera nie rozwiązuje uwierzytelniania ani uprawnień.

Alternatywnie, po skonfigurowaniu Azure CLI, rozszerzenia `ml`, workspace i uwierzytelnienia, lokalny katalog modelu można zarejestrować tak:

```bash
az ml model create --name iris-classifier --version 1 \
  --type custom_model --path ./model_bundle \
  --resource-group ml-project --workspace-name ml-workspace
```

`model_bundle` powinien zawierać przygotowany model i potrzebne pliki towarzyszące. To przykład rejestracji assetu, nie wykonania walidacji ani wdrożenia; nazwy zasobów należy zastąpić własnymi.

### Aliasy zamiast etapów cyklu życia

W MLflow starszy mechanizm sztywnych etapów (`Staging`, `Production`) jest przestarzały; w nowych przepływach używamy **aliasów**, czyli dowolnie nazwanych wskaźników. Pozwalają na własne nazewnictwo procesu i różne role modeli. Inne platformy mogą nadal mieć własne etapy lub statusy zatwierdzenia.

Wzorzec, którego używamy w tym przedmiocie:

```text
candidate   → nowo zarejestrowana wersja, jeszcze nieoceniona
challenger  → wersja porównywana z obecną produkcyjną
champion    → wersja aktualnie używana przez konsumentów
```

Konsument ładuje model **po aliasie**, nie po numerze wersji. Dzięki temu zmiana wersji nie wymaga zmiany w kodzie klienta, a wycofanie sprowadza się do przesunięcia aliasu z powrotem.

Warto doprecyzować: przesunięcie aliasu wpływa na **kolejne odczyty**. Usługa, która wczytała model raz przy starcie, nie wymieni go automatycznie w pamięci. Proces wdrożenia musi ją przeładować lub uruchomić nową instancję; poprzednia wersja pozostaje dostępna do rollbacku. W jobie wdrożeniowym rozwiąż alias do konkretnego numeru i zapisz ten numer w raporcie wdrożenia.

## 6. Bramka jakości

Bramka jakości to warunek, który wersja musi spełnić, żeby dostać alias produkcyjny. Minimalny zestaw reguł:

1. metryka główna nie gorsza niż obecny champion (albo lepsza o zadany margines);
2. metryka nie niższa niż bezwzględny próg akceptacji;
3. komplet wymaganych metadanych: sygnatura, wersja danych, commit, metryki;
4. zielony wynik testów kontraktu.

Bramka ma być **kodem**, a nie ustaleniem. Reguła zapisana w dokumentacji zostanie ominięta w piątek o siedemnastej; reguła zapisana w funkcji, która zgłasza wyjątek, nie zostanie.

### Gdzie umieścić bramkę i kiedy ją uruchamiać?

Nie ma obowiązku tworzenia bramki „w rejestrze”. Najczęściej jest to kod walidacyjny wykonywany przez notebook, CI lub orkiestrator. Rejestr przechowuje wynik i wskazuje wersję, której ten wynik dotyczy.

```text
dane → trening → zapis modelu → rejestracja kandydata
     → walidacja offline + raport + karta modelu
     → testy usługi w staging → zgoda na promocję
     → wdrożenie/canary → monitoring → ewentualny rollback lub retrening
```

Możliwy jest też wariant „najpierw walidacja, potem rejestracja”: nieudany model zostaje tylko artefaktem eksperymentu. Rejestracja wszystkich kandydatów daje pełniejszą historię; rejestracja tylko zaakceptowanych upraszcza katalog. W obu wariantach zapisuj również wyniki odrzuconych prób.

| Moment cyklu MLOps | Przykładowa bramka | Gdzie działa |
|---|---|---|
| **Przed treningiem** | poprawny schemat danych, brak niedozwolonych pól, dopuszczalny udział braków | krok walidacji danych w pipeline |
| **Po treningu, przed promocją** | minimalne F1, brak regresji względem championa, wyniki w podgrupach, sygnatura i metadane | skrypt oceny lub job CI, np. testy `pytest` |
| **Przed wdrożeniem produkcyjnym** | odczyt artefaktu, kontrakt API, testy dymne, opóźnienie i zużycie pamięci w staging | pipeline CD i środowisko staging |
| **Podczas canary / po wdrożeniu** | odsetek błędów i opóźnienie poniżej limitu; jakość predykcji, gdy dostępne są etykiety | analiza canary i monitoring; wynik może wywołać rollback |
| **Po retreningu** | ponowne przejście tych samych bramek; drift nie stanowi sam w sobie zgody na wdrożenie | pipeline ciągłego treningu |

Praktyczne warianty implementacji:

- **Projekt lokalny:** funkcja w notebooku lub module Pythona; wyjątek blokuje następny krok. Nie chroni to przed ręcznym obejściem — potrzebna jest dyscyplina projektu.
- **GitHub Actions / GitLab CI:** osobny job uruchamia testy i ocenę; job promocji zależy od jego sukcesu. Raport jest artefaktem CI i/lub MLflow. Uprawnienia do produkcji ma tylko job promocji.
- **Airflow / Prefect / Dagster / Kubeflow:** osobny krok walidacyjny zgłasza błąd; zależny krok wdrożenia nie jest uruchamiany.
- **Pipeline chmurowy:** krok warunkowy sprawdza raport, np. w SageMaker Pipelines; status zatwierdzenia w rejestrze i ręczna akceptacja mogą być dodatkowymi warunkami.

### Przykład: bramka offline dla konkretnej wersji MLflow

Poniższy krok kontynuuje przykład rejestracji. `validation_data_sha256` jest rzeczywistym skrótem **zbioru walidacyjnego wraz z etykietami**. Kandydat i champion są oceniani na tych samych danych, a nie przez porównanie historycznych metryk z różnych zbiorów.

```python
import math

version_uri = f"models:/{model_name}/{candidate.version}"
candidate_model = mlflow.pyfunc.load_model(version_uri)
candidate_meta = mlflow.models.get_model_info(version_uri)
candidate_run = client.get_run(candidate.run_id)

champion_version = client.get_registered_model(model_name).aliases.get("champion")
champion_f1 = None
if champion_version is not None:
    champion_model = mlflow.pyfunc.load_model(
        f"models:/{model_name}/{champion_version}"
    )
    champion_f1 = float(f1_score(
        y_valid, champion_model.predict(x_valid), average="macro"
    ))

candidate_f1 = float(f1_score(
    y_valid, candidate_model.predict(x_valid), average="macro"
))
failures = []
for tag in ("git_commit", "data_sha256"):
    if not candidate_run.data.tags.get(tag):
        failures.append(f"Brak metadanych: {tag}")
if candidate_meta.signature is None:
    failures.append("Brak sygnatury")
if not math.isfinite(candidate_f1) or candidate_f1 < 0.90:
    failures.append("F1 kandydata jest niepoprawne lub niższe niż 0.90")
if champion_f1 is not None:
    if not math.isfinite(champion_f1) or candidate_f1 < champion_f1:
        failures.append("Niepoprawna metryka championa lub regresja jakości")

with mlflow.start_run(run_name="offline_quality_gate") as validation_run:
    report = {
        "candidate_version": candidate.version,
        "champion_version": champion_version,
        "validation_data_sha256": validation_data_sha256,
        "candidate_f1": candidate_f1,
        "champion_f1": champion_f1,
        "minimum_f1": 0.90,
        "passed": not failures,
        "failures": failures,
    }
    mlflow.log_dict(report, "validation/quality_report.json")
    client.set_model_version_tag(
        model_name, candidate.version,
        "validation_run_id", validation_run.info.run_id,
    )
    client.set_model_version_tag(
        model_name, candidate.version,
        "quality_status", "rejected" if failures else "offline_passed",
    )
    if failures:
        raise ValueError("Bramka odrzuciła model: " + "; ".join(failures))
```

Jeżeli nie ma jeszcze championa, jest to **jawna polityka pierwszego wdrożenia**: stosujemy próg bezwzględny i pozostałe kontrole, pomijamy tylko porównanie z nieistniejącą wersją. Błąd odczytu istniejącego championa przerywa proces — nie jest traktowany jak jego brak.

Ten fragment pokazuje bramkę metryk i metadanych, nie cały zestaw testów. Testy kontraktu powinny dodatkowo sprawdzać np. odrzucenie brakujących kolumn, poprawność typów i kształtu wyjścia oraz odczyt modelu w docelowym środowisku. Sama obecność sygnatury nie dowodzi, że wszystkie te testy przeszły.

Przykładowa kolejność poleceń w CI/CD projektu, który ma własne moduły i testy:

```bash
python -m pytest -q tests/test_model_contract.py
python -m project.evaluate_candidate
python -m project.test_staging
python -m project.promote_candidate
```

Są to przykładowe nazwy modułów, nie gotowe polecenia dla tego repozytorium. Pipeline musi przerywać pracę po niezerowym kodzie wyjścia; nie uruchamiaj promocji bezwarunkowo ani z opcją ignorowania błędów. Moduł promocji powinien sprawdzić dowody walidacji, testów staging i wymaganej akceptacji, a dopiero potem wykonać:

```python
client.set_registered_model_alias(model_name, "champion", candidate.version)
```

W produkcji serializuj promocje lub stosuj blokadę: jeśli champion zmienił się po ocenie, potrzebna jest ponowna weryfikacja względem nowej wersji. Zapisz poprzednią wersję, nową wersję, identyfikator raportu i przyczynę zmiany w dzienniku audytowym. Tag `offline_passed` sam w sobie nie jest zabezpieczeniem — użytkownik z prawem jego edycji może go zmienić.

Progi ustalaj przed oceną. Dla F1 większa wartość jest lepsza; dla błędu lub opóźnienia kierunek porównania jest odwrotny. W rzeczywistych projektach uwzględnij też niepewność pomiaru, minimalną liczebność podgrup i wymagania biznesowe, zamiast podejmować decyzję na podstawie jednej zaokrąglonej liczby.

## 7. Karta modelu

Karta modelu to krótki dokument opisujący, do czego model służy i gdzie przestaje być wiarygodny. Powinna zawierać:

- **przeznaczenie** i zamierzonych użytkowników;
- **dane treningowe** — źródło, wersja, zakres czasowy;
- **wyniki** — metryki globalne oraz w istotnych podgrupach;
- **ograniczenia** — sytuacje, w których model działa źle;
- **zastosowania niezalecane** — do czego modelu używać nie wolno;
- **identyfikowalność** — wersja, przebieg, commit, suma kontrolna danych;
- **osoba odpowiedzialna** i data przeglądu.

Karta nie jest formalnością. To jedyne miejsce, w którym zapisuje się wiedzę o **granicach** modelu — a właśnie ta wiedza znika najszybciej po zakończeniu projektu.

### Gdzie zapisywać kartę modelu?

Karta musi być powiązana z **konkretną wersją**, nie tylko z ruchomym aliasem `champion`. Zmiana aliasu nie może sprawić, że dokumentacja poprzedniego wdrożenia stanie się nieosiągalna.

| Miejsce | Praktyczny zapis | Zalety i ograniczenia |
|---|---|---|
| **Git** | np. `docs/model_cards/iris/v3.md` lub szablon wraz z metadanymi | review przez pull request i historia zmian; nie trzymaj tu dużych wag ani poufnych danych |
| **Artefakty MLflow** | `model_card.md` i `model_card.json` w przebiegu walidacyjnym; URI jako tag wersji | karta jest obok wyników i można ją odnaleźć przez rejestr |
| **Magazyn obiektowy** | np. `s3://ml-artifacts/iris/v3/model_card.md` | wspólne miejsce z modelem; potrzebne uprawnienia, wersjonowanie i ochrona przed nadpisaniem |
| **Hugging Face Hub** | `README.md` w repozytorium modelu, opcjonalnie metadane YAML na początku | Hub wyświetla plik jako kartę; do reprodukcji przypinaj konkretny commit/revision |
| **Narzędzie governance / platforma chmurowa** | np. SageMaker Model Cards powiązane z rejestrem | ułatwia zatwierdzanie i raportowanie; dostępność funkcji zależy od platformy |
| **Wiki / portal dokumentacji** | strona z identyfikatorem wersji i linkami do artefaktów | wygodna dla odbiorców nietechnicznych; sama edytowalna strona „aktualny model” nie wystarcza do odtworzenia historii |

Dobry wzorzec to **wersjonowana karta w artefaktach + link w rejestrze + opcjonalny widok w portalu**. Nie trzeba utrzymywać kilku niezależnych kopii ręcznie — wybierz źródło prawdy.

### Przykład: karta z metadanych i raportu MLflow

Po udanej bramce offline generujemy kartę kandydata. Dane liczbowe i identyfikatory pochodzą z przebiegów, a opis zastosowania i ograniczeń jest zatwierdzanym przez człowieka szablonem. Nie generuj informacji o ryzykach „na podstawie F1”.

```python
from datetime import date

training_data = client.get_run(candidate.run_id).data
validation_run_id = validation_run.info.run_id
card = f"""# Karta modelu: {model_name}, wersja {candidate.version}

## Przeznaczenie
Klasyfikacja gatunku irysa na podstawie czterech pomiarów.
Odbiorcy: uczestnicy zajęć; zastosowanie wyłącznie dydaktyczne.

## Dane i wyniki
- Wersja danych treningowych: {training_data.tags['data_sha256']}
- Wersja danych walidacyjnych: {report['validation_data_sha256']}
- Macro F1 kandydata na walidacji: {report['candidate_f1']:.4f}
- Bramka offline: {'zaliczona' if report['passed'] else 'odrzucona'}
- Wyniki podgrup: nie oceniono; nie potwierdzono jakości w podgrupach.

## Ograniczenia i zastosowania niezalecane
Mały zbiór dydaktyczny nie dowodzi jakości na danych z innych źródeł.
Model nie rozpoznaje automatycznie obserwacji spoza swojej dziedziny.
Nie używać do decyzji dotyczących osób ani bez walidacji nowych danych.

## Identyfikowalność i przegląd
- Wersja modelu: {candidate.version}
- Przebieg treningowy: {candidate.run_id}
- Przebieg walidacyjny: {validation_run_id}
- Commit: {training_data.tags['git_commit']}
- Odpowiedzialność: zespół projektu dydaktycznego
- Data wygenerowania: {date.today().isoformat()}
- Status przeglądu merytorycznego: oczekuje na akceptację
"""

card_dir = base / "reports" / model_name / f"v{candidate.version}"
card_dir.mkdir(parents=True, exist_ok=True)
card_path = card_dir / "model_card.md"
card_path.write_text(card, encoding="utf-8")

with mlflow.start_run(run_id=validation_run_id):
    mlflow.log_artifact(str(card_path), artifact_path="documentation")

card_uri = f"runs:/{validation_run_id}/documentation/model_card.md"
client.set_model_version_tag(model_name, candidate.version, "model_card_uri", card_uri)
client.update_model_version(
    model_name, candidate.version, description=f"Karta modelu: {card_uri}"
)
```

Teraz karta jest lokalnie w katalogu tej wersji i jako artefakt MLflow, a wpis wersji wskazuje jej URI. Można dodatkowo zapisać dane karty jako JSON do automatycznych kontroli, np. czy podano odpowiedzialność, ograniczenia i wymagane wyniki. To nie zastępuje oceny merytorycznej.

Przykład pokazuje pierwsze wygenerowanie karty. W procesie audytowanym nie nadpisuj zaakceptowanej karty: dodaj rewizję dokumentu, zachowaj poprzednią i zapisz nowy identyfikator przeglądu. Kontrolę niezmienności trzeba zapewnić w magazynie i uprawnieniach, nie samą nazwą pliku.

### Kiedy tworzyć i aktualizować kartę?

1. **Przed treningiem:** opisz cel, dozwolone zastosowania, dane i oczekiwane ryzyka.
2. **Po ocenie modelu:** uzupełnij wyniki, konfigurację i identyfikatory; wygeneruj kartę przypisaną do wersji.
3. **Przed promocją:** człowiek sprawdza ograniczenia i zastosowania; brak wymaganej karty lub akceptacji może blokować promocję.
4. **Po wdrożeniu:** dodaj powiązany raport z monitoringu i informacje o nowych ograniczeniach; zachowaj historię przeglądów.
5. **Po retreningu:** nowa wersja otrzymuje własną kartę. Nie kopiuj bez sprawdzenia wyników i ograniczeń poprzedniej wersji.

W małym projekcie wystarczy Markdown w Git i link do modelu. W zespole zwykle lepsza jest automatycznie generowana część techniczna, review przez pull request lub platformę governance oraz zapis zaakceptowanej rewizji razem z wersją modelu.

## 8. Identyfikowalność

Zamykamy łańcuch rozpoczęty na zajęciach 3 i 5:

```text
alias champion → wersja 4 → przebieg 8f2c… → commit a1b2c3 + dane sha256:9d4e…
```

Wymaganie na ocenę 5,0 brzmi: mając wdrożoną wersję modelu, potrafisz w skończonej liczbie kroków dojść do kodu, konfiguracji, danych i eksperymentu, z których powstała. Jeżeli któreś ogniwo nie jest zapisane automatycznie, łańcuch pęknie przy pierwszym incydencie.

## 9. Ćwiczenie praktyczne

### Cel

Spakowanie modelu wraz z sygnaturą, zarejestrowanie wersji, wdrożenie bramki jakości opartej na aliasach oraz wygenerowanie karty modelu z metadanych przebiegu.

Pracujesz z notebookiem `gotowe_notebooki/zajecia_07.ipynb`. Rejestr działa lokalnie, na bazie SQLite.

### Punkty kontrolne

1. **Sygnatura.** Podaj do modelu dane z brakującą kolumną i z błędnym typem. Jaki komunikat otrzymujesz i w którym momencie?
2. **Bramka jakości.** Zarejestruj model poniżej progu i spróbuj go promować. Co dokładnie zablokowało promocję?
3. **Przeniesienie aliasu.** Przesuń alias `champion` na inną wersję i ponownie wczytaj model po aliasie. Ile zmian trzeba było wprowadzić po stronie konsumenta?

### Oczekiwana struktura artefaktów

```text
artifacts/
└── zajecia_07/
    ├── mlflow.db
    ├── mlartifacts/
    └── reports/
        ├── model_card.md
        └── lineage.json
```

## 10. Zadanie projektowe (po zajęciach)

1. Zapisz model swojego projektu jako artefakt z **sygnaturą** i przykładem wejścia.
2. Zarejestruj wersję modelu pod stabilną nazwą.
3. Wprowadź aliasy `champion` i `challenger`; kod konsumenta ma ładować model wyłącznie po aliasie.
4. Zaimplementuj **bramkę jakości** jako funkcję zgłaszającą wyjątek przy próbie promocji modelu, który nie spełnia reguł.
5. Wygeneruj **kartę modelu** z metadanych przebiegu, a nie ręcznie.
6. Zapisz **lineage**: alias → wersja → przebieg → commit → suma kontrolna danych.
7. Opisz w dokumentacji, jakiego formatu serializacji używasz i jakie ryzyko z tym wiążesz.

**Kryterium ukończenia:** potrafisz w trzech krokach pokazać, z jakiego kodu i jakich danych powstał model wskazywany aliasem `champion`.

## 11. Literatura

1. MLflow, **Model Registry**:
   <https://mlflow.org/docs/latest/model-registry.html>
2. MLflow, **Model signatures and input examples**:
   <https://mlflow.org/docs/latest/models.html#model-signature-and-input-example>
3. skops, **bezpieczna serializacja modeli scikit-learn**:
   <https://skops.readthedocs.io/>
4. M. Mitchell i in., **Model Cards for Model Reporting**:
   <https://arxiv.org/abs/1810.03993>
5. Python, **ostrzeżenie bezpieczeństwa modułu `pickle`**:
   <https://docs.python.org/3/library/pickle.html>
6. scikit-learn, **Model persistence**:
   <https://scikit-learn.org/stable/model_persistence.html>
7. TensorFlow, **Save, serialize, and export models** oraz **Training checkpoints**:
   <https://www.tensorflow.org/guide/keras/serialization_and_saving>,
   <https://www.tensorflow.org/guide/checkpoint>
8. PyTorch, **Saving and Loading Models**:
   <https://docs.pytorch.org/tutorials/beginner/saving_loading_models.html>
9. Hugging Face, **safetensors Torch API**:
   <https://huggingface.co/docs/safetensors/api/torch>
10. XGBoost, **Introduction to Model IO**:
    <https://xgboost.readthedocs.io/en/stable/tutorials/saving_model.html>
11. CatBoost, **save_model**:
    <https://catboost.ai/docs/en/concepts/python-reference_catboostclassifier_save_model>
12. MLflow, **Model Registry Workflows**:
    <https://mlflow.org/docs/latest/ml/model-registry/workflow/>
13. Azure Machine Learning, **Register and work with models**:
    <https://learn.microsoft.com/en-us/azure/machine-learning/how-to-manage-models?view=azureml-api-2>
14. Amazon SageMaker, **Model Registry** oraz **Model Cards**:
    <https://docs.aws.amazon.com/sagemaker/latest/dg/model-registry.html>,
    <https://docs.aws.amazon.com/sagemaker/latest/dg/model-cards.html>
15. Hugging Face Hub, **Model Cards**:
    <https://huggingface.co/docs/hub/model-cards>
