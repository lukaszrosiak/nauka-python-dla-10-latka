# Dzień 11: Funkcje `def` – twórz własne komendy! 🏗️

## 📋 Czego się dzisiaj nauczysz?

Do tej pory używałeś gotowych komend Pythona, takich jak `print()`, `forward()` czy `circle()`. Dzisiaj stworzysz **własne** komendy!

Dowiesz się:
- Co to jest funkcja i jak ją stworzyć: `def nazwa():`
- Jak używać własnych funkcji
- Po co w ogóle są funkcje
- Stworzysz biblioteczkę rysunkową!

⏱ **Czas:** około 30–40 minut

---

## 📖 Słowniczek dnia

| Po angielsku | Po polsku | Co to znaczy? |
|---|---|---|
| `def` | zdefiniuj | Tworzy nową funkcję – Twoją własną komendę |
| `return` | zwróć | Funkcja oddaje wynik z powrotem do miejsca, gdzie była wywołana |
| parametr (parameter) | parametr | Dodatkowa informacja przekazywana do funkcji, np. `def rysuj_kwadrat(bok):` – `bok` to parametr |
| funkcja (function) | funkcja | Kawałek kodu z nazwą, który można wywołać wiele razy |
| wywołanie funkcji | call | Użycie funkcji, np. `rysuj_kwadrat(100)` |

---

## 📝 Lekcja krok po kroku

### Krok 1: Pierwsza własna funkcja

```python
def przywitaj_sie():
    print("====================")
    print("   Cześć! Jestem   ")
    print("  Twoim programem! ")
    print("====================")

# Teraz użyj funkcji (możesz wiele razy!)
przywitaj_sie()
print()                # pusta linia
przywitaj_sie()
```

> 🧠 `def` to skrót od angielskiego **define** (zdefiniuj). Mówisz Pythonowi: "Hej, stworzę nową komendę o nazwie `przywitaj_sie`!"

---

### Krok 2: Funkcja z parametrami (dodatkowe informacje)

Funkcje mogą przyjmować **parametry** – jak dodatkowe instrukcje:

```python
def przywitaj(imie):
    print("Cześć,", imie, "! Miło Cię poznać!")

przywitaj("Kuba")
przywitaj("Zosia")
przywitaj("Mama")
```

Co się stanie? Funkcja `przywitaj()` za każdym razem używa innego imienia!

---

### Krok 3: Funkcja, która coś zwraca – `return`

```python
def dodaj(a, b):
    wynik = a + b
    return wynik      # oddaj wynik z powrotem

def pomnoz(a, b):
    return a * b      # krótszy zapis

# Użycie:
suma = dodaj(5, 3)
print("5 + 3 =", suma)

iloczyn = pomnoz(4, 7)
print("4 * 7 =", iloczyn)

# Można też od razu:
print("10 + 20 =", dodaj(10, 20))
```

> 🧠 `return` pozwala funkcji **oddać** wynik. Możesz go zapisać do zmiennej albo od razu wypisać.

---

### Krok 4: Funkcje w Turtle – biblioteczka rysunkowa!

Stwórzmy zestaw funkcji do rysowania:

```python
from turtle import *

speed(0)

# === BIBLIOTECZKA RYSUNKOWA ===

def narysuj_kwadrat(bok):
    """Rysuje kwadrat o podanym boku"""
    for i in range(4):
        forward(bok)
        right(90)

def narysuj_trojkat(bok):
    """Rysuje trójkąt równoboczny"""
    for i in range(3):
        forward(bok)
        left(120)

def narysuj_kwiat(liczba_platkow, rozmiar):
    """Rysuje kwiat o podanej liczbie płatków"""
    kat = 360 / liczba_platkow
    for i in range(liczba_platkow):
        narysuj_trojkat(rozmiar)
        right(kat)

def narysuj_gwiazde(rozmiar):
    """Rysuje pięcioramienną gwiazdę"""
    color("gold")
    begin_fill()
    for i in range(5):
        forward(rozmiar)
        right(144)
    end_fill()

def skocz_do(x, y):
    """Przesuwa żółwia bez rysowania"""
    penup()
    goto(x, y)
    pendown()

# === TERAZ RYSUJEMY! ===

# Narysuj kwadrat w lewym górnym rogu
skocz_do(-200, 100)
color("red")
narysuj_kwadrat(80)

# Narysuj trójkąt na środku
skocz_do(0, 0)
color("blue")
narysuj_trojkat(100)

# Narysuj kwiat w prawym dolnym rogu
skocz_do(200, -50)
color("purple")
narysuj_kwiat(6, 40)

# Narysuj gwiazdę
skocz_do(-100, -100)
narysuj_gwiazde(60)

hideturtle()
done()
```

> 🎉 W kilkunastu linijkach kodu narysowałeś 4 różne rzeczy! To jest właśnie **moc funkcji** – napisz raz, używaj wiele razy!

---

### Krok 5: Dlaczego funkcje są super?

Wyobraź sobie, że chcesz narysować 10 kwiatów w różnych miejscach:

**Bez funkcji:** musiałbyś skopiować kod 10 razy. 📄📄📄📄📄📄📄📄📄📄

**Z funkcją:** po prostu wywołujesz `narysuj_kwiat(6, 40)` 10 razy, zmieniając tylko pozycję. ✨

Funkcje to **Twoje własne klocki LEGO** – budujesz z nich większe rzeczy!

---

## 🎮 Misja dnia: Twoja biblioteczka rysunkowa

Stwórz własny plik z funkcjami rysunkowymi. Powinien zawierać:

1. 📦 **Co najmniej 4 funkcje** do rysowania różnych kształtów:
   - np. `narysuj_dom()`, `narysuj_drzewo()`, `narysuj_slonce()`, `narysuj_chmure()`

2. 🎨 Każda funkcja powinna:
   - Mieć przynajmniej jeden parametr (np. rozmiar, kolor)
   - Używać `begin_fill()` i `end_fill()`
   - Działać niezależnie – można ją wywołać w dowolnym miejscu

3. 🖼️ Na końcu pliku – "galeria": użyj wszystkich swoich funkcji, żeby narysować krajobraz!

**Przykładowa funkcja:**
```python
def narysuj_dom(x, y, rozmiar):
    """Rysuje dom na pozycji (x, y) o podanym rozmiarze"""
    skocz_do(x, y)
    color("brown")
    begin_fill()
    narysuj_kwadrat(rozmiar)       # ściany
    end_fill()
    # ... dach, okna itd.
```

---

## ✅ Sprawdź, czy umiesz

- [ ] Zdefiniować funkcję: `def nazwa():`
- [ ] Dodać parametry: `def nazwa(param1, param2):`
- [ ] Użyć `return` do zwrócenia wyniku
- [ ] Wywołać własną funkcję wiele razy
- [ ] Stworzyć funkcje rysunkowe w Turtle

---

## 💡 Wskazówka dla rodzica

- Funkcje to **najważniejsza koncepcja w programowaniu**. Warto poświęcić czas na dobre zrozumienie.
- Analogia z klockami LEGO działa świetnie – każda funkcja to klocek, z którego buduje się większe rzeczy.
- Zachęć dziecko do tworzenia funkcji z **mówiącymi nazwami**: `narysuj_slonce()` jest lepsze niż `rys1()`.
- Jeśli dziecko ma trudność, zacznij od przerobienia wczorajszego kodu na funkcje – to pokazuje praktyczną wartość.
