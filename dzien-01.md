# Dzień 1: Pierwsze kroki w programowaniu 🚀

## 📋 Czego się dzisiaj nauczysz?

Dzisiaj uruchomisz swój pierwszy program w Pythonie! Dowiesz się:
- Co to jest programowanie i dlaczego jest fajne
- Jak używać edytora Thonny
- Jak komputer może wypisać tekst na ekranie (`print`)
- Jak przechowywać informacje w zmiennych
- Jak zapytać użytkownika o coś (`input`)

⏱ **Czas:** około 30–40 minut

---

## 🔧 Zanim zaczniesz – instalacja (zrób to z rodzicem)

1. Wejdź na stronę: **https://thonny.org**
2. Kliknij duży niebieski przycisk "Download" (pobierz)
3. Zainstaluj program – klikaj "Dalej", "Zgadzam się", "Zainstaluj"
4. Uruchom **Thonny** – zobaczysz białe okno z miejscem do pisania

> **Uwaga:** Jeśli Thonny już jest zainstalowany – pomiń ten krok i po prostu go uruchom!

---

## 📖 Słowniczek dnia

| Po angielsku | Po polsku | Co to znaczy? |
|---|---|---|
| `print` | drukuj / wypisz | Wyświetla tekst na ekranie |
| `input` | wejście / wprowadź | Pyta użytkownika o wpisanie czegoś z klawiatury |
| `zmienna` (variable) | zmienna | Pudełko z etykietą, do którego wkładasz dane (tekst, liczbę) |
| `int` | liczba całkowita | Zamienia tekst na liczbę całkowitą, np. `int("10")` → `10` |
| `str` | tekst (string) | Ciąg znaków, zawsze w cudzysłowach, np. `"Cześć"` |
| `" "` (cudzysłów) | cudzysłów | Oznacza tekst – wszystko między cudzysłowami to tekst |
| `=` | przypisanie | Wkłada wartość do zmiennej, np. `imie = "Janek"` |

## 📝 Lekcja krok po kroku

### Krok 1: Twój pierwszy program – `print()`

Wpisz w oknie Thonny dokładnie to:

```python
print("Cześć, jestem programistą!")
```

Teraz kliknij zielony przycisk ▶ **Uruchom** (albo naciśnij klawisz **F5**).

> 💬 Thonny może zapytać, gdzie zapisać plik. Zapisz go na pulpicie jako `dzien1.py`.

**Co się stało?** Komputer wypisał Twój tekst! Funkcja `print()` mówi komputerowi: "Pokaż to na ekranie".

---

### Krok 2: Zmienne – czyli pudełka na informacje

Wyobraź sobie, że zmienna to **pudełko z etykietą**. Do pudełka możesz włożyć liczbę, tekst albo cokolwiek innego.

Wpisz poniższy kod (pod tym, co już masz):

```python
imie = "Janek"
wiek = 10
print("Mam na imię", imie)
print("Mam", wiek, "lat")
```

Uruchom program ▶.

**Co się stało?**
- `imie = "Janek"` – stworzyłeś zmienną o nazwie `imie` i włożyłeś do niej tekst `"Janek"`
- `wiek = 10` – stworzyłeś zmienną `wiek` i włożyłeś liczbę `10`
- Potem wypisałeś je na ekran

> 🧠 **Zapamiętaj:** tekst zawsze w cudzysłowie `" "`, liczby bez cudzysłowu!

---

### Krok 3: Rozmowa z komputerem – `input()`

Teraz sprawmy, żeby program **zapytał** nas o coś!

Dopisz na końcu:

```python
twoje_imie = input("Jak masz na imię? ")
print("Witaj,", twoje_imie, "!")
```

Uruchom program ▶. Wpisz swoje imię w konsoli (dolna część okna Thonny) i naciśnij Enter.

---

## 🎮 Misja dnia: Program "Przedstaw się"

Napisz program, który:
1. Pyta o Twoje imię
2. Pyta o Twój wiek
3. Pyta o Twoje ulubione zwierzę
4. Wypisuje ładne podsumowanie, np.: *"Cześć! Mam na imię Kuba, mam 10 lat i lubię psy."*
5. **BONUS:** Oblicza i wypisuje, ile będziesz miał lat za 10 lat!

> 💡 **Podpowiedź:** Żeby dodać liczby, użyj `int()` – na przykład: `wiek = int(input("Ile masz lat? "))`. `int()` zamienia tekst na liczbę.

---

## ✅ Sprawdź, czy umiesz

- [ ] Uruchomić program w Thonny (F5 lub ▶)
- [ ] Użyć `print()` do wypisania tekstu
- [ ] Stworzyć zmienną i włożyć do niej tekst lub liczbę
- [ ] Użyć `input()` żeby zapytać użytkownika
- [ ] Napisać program "Przedstaw się"

---

## 💡 Wskazówka dla rodzica

- Pierwszego dnia najważniejsze jest **poczucie sukcesu** – niech dziecko zobaczy, że potrafi "rozkazywać" komputerowi
- Jeśli `int(input(...))` jest za trudne – pomińcie bonus, wrócicie do tego jutro
- Pozwól dziecku **samodzielnie** kliknąć ▶ – to buduje sprawczość
- Zachęć do eksperymentowania: "A co będzie, jak zmienisz tekst w cudzysłowie?"
