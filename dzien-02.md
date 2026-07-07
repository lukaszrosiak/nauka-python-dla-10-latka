# Dzień 2: Zmienne i operacje – liczby i teksty 🔢

## 📋 Czego się dzisiaj nauczysz?

Dzisiaj pobawisz się zmiennymi! Dowiesz się:
- Jak dodawać, odejmować, mnożyć i dzielić liczby w Pythonie
- Jak łączyć (sklejać) teksty
- Czym różni się liczba od tekstu
- Jak działa `int()` i `str()`

⏱ **Czas:** około 30–40 minut

---

## 🔧 Zanim zaczniesz

Uruchom Thonny i otwórz nowy plik (Ctrl+N lub 📄 Nowy).

---

## 📖 Słowniczek dnia

| Po angielsku | Po polsku | Co to znaczy? |
|---|---|---|
| `+` | plus | Dodawanie liczb LUB sklejanie tekstów |
| `-` | minus | Odejmowanie liczb |
| `*` | gwiazdka / razy | Mnożenie liczb |
| `/` | slash / podzielić | Dzielenie liczb (wynik z kropką, np. 2.5) |
| `int()` | zamień na liczbę | Zamienia tekst na liczbę, np. `int("5")` → `5` |
| `str()` | zamień na tekst | Zamienia liczbę na tekst, np. `str(5)` → `"5"` |
| konkatenacja | sklejanie | Łączenie tekstów znakiem `+`, np. `"Hej" + "!"` → `"Hej!"` |

## 📝 Lekcja krok po kroku

### Krok 1: Matematyka w Pythonie – niczym kalkulator!

Wpisz i uruchom:

```python
print(5 + 3)
print(10 - 4)
print(6 * 7)
print(20 / 4)
```

**Znaczki matematyczne w Pythonie:**
| Znak | Znaczenie | Przykład |
|------|-----------|----------|
| `+`  | dodawanie | `5 + 3 = 8` |
| `-`  | odejmowanie | `10 - 4 = 6` |
| `*`  | mnożenie | `6 * 7 = 42` |
| `/`  | dzielenie | `20 / 4 = 5.0` |

---

### Krok 2: Liczby w zmiennych

```python
moj_wiek = 10
wiek_mamy = 35
roznica = wiek_mamy - moj_wiek
print("Mama jest starsza o", roznica, "lat")

za_5_lat = moj_wiek + 5
print("Za 5 lat będę miał", za_5_lat, "lat")

# Ile to jest połowa wieku mamy?
polowa = wiek_mamy / 2
print("Połowa wieku mamy to", polowa)
```

---

### Krok 3: Sklejanie tekstów (konkatenacja)

Teksty można **sklejać** za pomocą znaku `+`:

```python
czesc1 = "Lubię "
czesc2 = "jeść "
czesc3 = "pizzę!"
zdanie = czesc1 + czesc2 + czesc3
print(zdanie)
```

> ⚠️ **Uwaga:** Nie możesz dodać liczby do tekstu! `"Mam " + 10` – to błąd! Trzeba najpierw zamienić liczbę na tekst: `"Mam " + str(10)`.

---

### Krok 4: Zamiana typów – `int()` i `str()`

```python
# input() ZAWSZE daje tekst!
wiek_tekst = input("Ile masz lat? ")   # to jest TEKST, nie liczba!

# Żeby robić matematykę, zamieniamy na liczbę:
wiek_liczba = int(wiek_tekst)
print("Za rok będziesz miał:", wiek_liczba + 1)

# A tak zamieniamy liczbę na tekst:
punkty = 150
print("Zdobyłeś " + str(punkty) + " punktów!")
```

> 🧠 **Prosta zasada:** `int()` – z tekstu robi liczbę. `str()` – z liczby robi tekst.

---

## 🎮 Misja dnia: Zabawny Kalkulator

Napisz program, który:

1. Pyta o Twoją ulubioną liczbę
2. Pyta o drugą ulubioną liczbę
3. Wypisuje:
   - Ich sumę (dodawanie)
   - Ich iloczyn (mnożenie)
   - "Gdybyś miał tyle lat co suma tych liczb, to za 10 lat miałbyś..." (suma + 10)

**Przykład działania:**
```
Podaj pierwszą ulubioną liczbę: 7
Podaj drugą ulubioną liczbę: 3
Suma: 10
Iloczyn: 21
Gdybyś miał 10 lat, za 10 lat miałbyś 20 lat!
```

---

### 🔥 Wyzwanie dodatkowe (jeśli masz czas i ochotę):

Dodaj do kalkulatora pytanie "Ile kawałków pizzy zjadasz na obiad?" i oblicz:
- Ile pizzy zjesz w ciągu tygodnia
- Ile pizzy zjesz w ciągu roku (365 dni)

---

## ✅ Sprawdź, czy umiesz

- [ ] Dodawać, odejmować, mnożyć i dzielić liczby w Pythonie
- [ ] Sklejać teksty znakiem `+`
- [ ] Użyć `int()` żeby zamienić tekst z `input()` na liczbę
- [ ] Użyć `str()` żeby zamienić liczbę na tekst
- [ ] Napisać program "Zabawny Kalkulator"

---

## 💡 Wskazówka dla rodzica

- Dzieci często mylą `"10"` (tekst) z `10` (liczba). To normalne! Daj im poeksperymentować i **zobaczyć błąd** – błędy to nie porażka, tylko nauka.
- Jeśli dziecko zapyta "dlaczego `/` daje wynik z kropką?", wytłumacz, że to wynik dokładny (np. `5/2 = 2.5`). Do dzielenia bez reszty wrócicie później.
- Zachęć do wymyślania **własnych obliczeń** – np. ile sekund ma doba? (`60 * 60 * 24`)
