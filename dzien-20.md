# Dzień 20: Łączenie grafiki i tekstu – ekran powitalny w Turtle 🖼️

## 📋 Czego się dzisiaj nauczysz?

Dzisiaj połączysz dwa światy: **Turtle** (grafikę) i **tekst** (input/print). Stworzysz grę z graficznym menu, gdzie żółw wita gracza i reaguje na wybory!

Dowiesz się:
- Jak rysować tekst w Turtle: `write()`
- Jak łączyć `input()` z oknem Turtle
- Jak tworzyć menu i ekrany w grze
- Jak zmieniać wygląd okna: `title()`, `setup()`

⏱ **Czas:** około 30–40 minut

---

## 📖 Słowniczek dnia

| Po angielsku | Po polsku | Co to znaczy? |
|---|---|---|
| `write("tekst", ...)` | napisz | Pisze tekst bezpośrednio na ekranie Turtle |
| `align="center"` | wyrównanie | Do wyboru: `"left"` (lewo), `"center"` (środek), `"right"` (prawo) |
| `font=("Arial", 20, "bold")` | czcionka | Ustawia krój, rozmiar i styl (`"normal"`, `"bold"`, `"italic"`) |
| `setup(szer, wys)` | rozmiar okna | Ustawia wielkość okna Turtle w pikselach |
| `title("tekst")` | tytuł okna | Ustawia napis na pasku tytułowym okna |
| `textinput("tytuł", "pytanie")` | okienko tekstowe | Pokazuje okienko, w które można wpisać tekst (alternatywa dla `input()`) |

---

## 📝 Lekcja krok po kroku

### Krok 1: Pisanie tekstu w Turtle

```python
from turtle import *

bgcolor("navy")
color("white")

# Napisz tekst
penup()
goto(0, 100)
write("Witaj w mojej grze!", align="center", font=("Arial", 24, "bold"))

goto(0, 50)
write("Naciśnij Enter, aby zacząć...", align="center", font=("Arial", 14, "normal"))

hideturtle()
done()
```

> 🖊️ `write()` pozwala pisać tekst bezpośrednio na ekranie żółwia! Możesz wybrać czcionkę, rozmiar i styl.

**Dostępne czcionki:** `"Arial"`, `"Courier"`, `"Times"`, `"Verdana"`  
**Style:** `"normal"`, `"bold"`, `"italic"`, `"bold italic"`

---

### Krok 2: Kolorowe menu

```python
from turtle import *

speed(0)
setup(600, 500)            # rozmiar okna: 600x500 pikseli
bgcolor("darkblue")
title("Super Gra")

# Tytuł
penup()
goto(0, 150)
color("gold")
write("⭐ SUPER GRA ⭐", align="center", font=("Arial", 28, "bold"))

# Opcje menu
opcje = [
    ("1. Nowa gra", "lightgreen"),
    ("2. Wczytaj grę", "lightblue"),
    ("3. Ustawienia", "orange"),
    ("4. Wyjście", "red")
]

y = 50
for tekst, kolor in opcje:
    goto(0, y)
    color(kolor)
    write(tekst, align="center", font=("Arial", 18, "bold"))
    y = y - 40

# Instrukcja
goto(0, -150)
color("white")
write("Wpisz numer w konsoli poniżej 👇", align="center", font=("Arial", 12, "normal"))

hideturtle()
```

> 🎨 Połączenie `write()` z kolorami i różnymi czcionkami tworzy prawdziwe menu!

---

### Krok 3: Reagowanie na wybór – łączymy Turtle z `input()`

```python
from turtle import *

speed(0)
setup(600, 500)
bgcolor("black")
title("Kosmiczna Przygoda")

# Menu
penup()
goto(0, 100)
color("cyan")
write("🚀 KOSMICZNA PRZYGODA 🚀", align="center", font=("Arial", 24, "bold"))

goto(0, 0)
color("white")
write("1. Eksploruj planetę", align="center", font=("Arial", 16, "normal"))
goto(0, -40)
write("2. Lecimy na asteroidę!", align="center", font=("Arial", 16, "normal"))
goto(0, -80)
write("3. Powrót na Ziemię", align="center", font=("Arial", 16, "normal"))

hideturtle()

# Pobierz wybór z konsoli (dolna część Thonny)
wybor = input("\nTwój wybór (1/2/3): ")

# Wyczyść ekran i pokaż wynik
clear()
bgcolor("black")
penup()

if wybor == "1":
    goto(0, 50)
    color("green")
    write("🌍 Lądujesz na tajemniczej planecie...", align="center", font=("Arial", 18, "bold"))
    
    # Narysuj planetę
    goto(0, -50)
    color("green")
    begin_fill()
    circle(60)
    end_fill()

elif wybor == "2":
    goto(0, 50)
    color("gray")
    write("☄️ Lecisz w stronę asteroidy!", align="center", font=("Arial", 18, "bold"))
    
    # Narysuj asteroidę
    goto(0, -50)
    color("gray")
    begin_fill()
    for i in range(8):
        forward(50)
        right(135)
        forward(50)
        left(135)
    end_fill()

elif wybor == "3":
    goto(0, 50)
    color("blue")
    write("🌎 Witaj z powrotem na Ziemi!", align="center", font=("Arial", 18, "bold"))
    
    # Narysuj Ziemię
    goto(0, -60)
    color("blue")
    begin_fill()
    circle(60)
    end_fill()
    # Kontynenty (zielone plamy)
    color("green")
    goto(-20, -20)
    begin_fill()
    circle(20)
    end_fill()

hideturtle()
done()
```

---

### Krok 4: Animowany ekran ładowania

```python
from turtle import *
import time

speed(0)
setup(500, 400)
bgcolor("black")

# Tytuł
penup()
goto(0, 80)
color("white")
write("WCZYTYWANIE...", align="center", font=("Courier", 20, "bold"))

# Pasek postępu
goto(-150, 0)
pendown()
color("green")
pensize(20)

for i in range(10):
    forward(30)
    time.sleep(0.3)   # efekt ładowania

# Gotowe!
penup()
goto(0, -80)
color("gold")
write("✅ GOTOWE!", align="center", font=("Arial", 24, "bold"))

hideturtle()
done()
```

---

## 🎮 Misja dnia: Gra z graficznym menu

Stwórz grę, która łączy Turtle i tekst. Wybierz jeden z poniższych pomysłów:

### 🎨 Galeria sztuki
- Menu z 4 opcjami (np. "Kwiaty", "Zwierzęta", "Kosmos", "Abstrakcja")
- Każda opcja rysuje coś innego
- Po narysowaniu pyta "Wrócić do menu? (t/n)"

### 🧠 Quiz z grafiką
- Pytania tekstowe (w konsoli)
- Za każdą poprawną odpowiedź – Turtle rysuje element obrazka
- Na końcu – gotowy rysunek-nagroda

### 🎮 Mini-gra z menu
- Ekran startowy z tytułem i instrukcją
- Po naciśnięciu Enter – odpala się mini-gra (np. zgadnij liczbę, albo łapacz z dnia 14)

---

## ✅ Sprawdź, czy umiesz

- [ ] Pisać tekst w Turtle: `write("tekst", align="center", font=("Arial", 20, "bold"))`
- [ ] Zmienić tytuł okna: `title("nazwa")`
- [ ] Ustawić rozmiar okna: `setup(szerokosc, wysokosc)`
- [ ] Łączyć `input()` z rysowaniem w Turtle
- [ ] Stworzyć menu z wyborem

---

## 💡 Wskazówka dla rodzica

- Łączenie Turtle z `input()` może być **trochę niewygodne** – konsola i okno graficzne to dwa różne miejsca. Pokaż dziecku, żeby wpisywało odpowiedzi w dolnej części Thonny.
- `write()` to potężne narzędzie – pozwala tworzyć naprawdę ładne ekrany tytułowe
- Jeśli dziecko chce iść dalej – podpowiedz o `textinput()` – to okienko dialogowe Turtle, które nie wymaga przełączania się do konsoli:
  ```python
  imie = textinput("Pytanie", "Jak masz na imię?")
  ```
