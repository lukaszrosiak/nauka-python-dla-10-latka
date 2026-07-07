# Dzień 14: Powtórka tygodnia + Mini-gra "Łapacz" 🎯

## 📋 Plan na dzisiaj

Dzisiaj łączymy wszystko z tego tygodnia w jedną grę! Stworzysz **"Łapacza"** – grę, w której żółw łapie spadające z nieba punkty.

Najpierw szybka powtórka, potem budowanie gry!

⏱ **Czas:** około 30–40 minut

---

## 🔄 Przypomnienie: Tydzień 2

| Dzień | Temat | Kluczowa umiejętność |
|-------|-------|---------------------|
| 8 | Warunki `if` | `if`, `==`, `>`, `<` |
| 9 | `elif-else` + `random` | `elif`, `else`, `random.randint()` |
| 10 | Pętla `while` | `while warunek:`, pętle w grach |
| 11 | Funkcje `def` | `def nazwa():`, parametry |
| 12 | Spirale i drzewo | Rekurencja, efekty wizualne |
| 13 | Sterowanie klawiszami | `onkey()`, `listen()`, interaktywność |

---

## 📖 Słowniczek tygodnia – przypomnienie

| Po angielsku | Po polsku | Działanie |
|---|---|---|
| `if` / `elif` / `else` | jeśli / a jeśli / w przeciwnym razie | Podejmowanie decyzji |
| `==` `!=` `>` `<` | porównania | Sprawdzanie warunków |
| `import random` | losowość | `randint()`, `choice()` |
| `while` | dopóki | Pętla z warunkiem |
| `def` / `return` | funkcja / zwróć | Tworzenie własnych komend |
| `onkey()` / `listen()` | klawisze | Sterowanie z klawiatury |
| `global` | globalny | Dostęp do zmiennej spoza funkcji |

---

## 🧪 Szybki test

1. Jak sprawdzić, czy liczba `x` jest większa od 10?
2. Jak wylosować liczbę od 1 do 100?
3. Czym różni się `for` od `while`?
4. Jak stworzyć własną funkcję `przywitaj(imie)`?
5. Jak podłączyć klawisz spacji do funkcji?

---

## 🎮 Misja dnia: Gra "Łapacz" – zbieraj spadające punkty!

Stworzymy grę razem, krok po kroku. Na końcu możesz ją ulepszyć!

### Pełny kod gry:

```python
from turtle import *
import random

# === USTAWIENIA ===
speed(0)
bgcolor("skyblue")
title("ŁAPACZ – zbieraj spadające gwiazdki!")
pensize(1)

# Gracz (koszyk na dole)
gracz = Turtle()
gracz.shape("square")
gracz.shapesize(1, 4)       # szeroki prostokąt
gracz.color("brown")
gracz.penup()
gracz.goto(0, -250)

# Punkty do zbierania
punkty = []
for i in range(3):          # stwórz 3 spadające obiekty
    pkt = Turtle()
    pkt.shape("circle")
    pkt.color("gold")
    pkt.penup()
    pkt.speed(0)
    pkt.goto(random.randint(-280, 280), random.randint(100, 300))
    punkty.append(pkt)

# Wynik
wynik = 0
licznik_wyniku = Turtle()
licznik_wyniku.hideturtle()
licznik_wyniku.penup()
licznik_wyniku.goto(0, 260)
licznik_wyniku.color("white")
licznik_wyniku.write("Wynik: 0", align="center", font=("Arial", 20, "bold"))

# === STEROWANIE ===
def w_lewo():
    x = gracz.xcor()
    if x > -280:
        gracz.setx(x - 40)

def w_prawo():
    x = gracz.xcor()
    if x < 280:
        gracz.setx(x + 40)

# Podłącz klawisze
onkey(w_lewo, "Left")
onkey(w_prawo, "Right")
listen()

# === PĘTLA GRY ===
zycia = 5
while zycia > 0:
    for pkt in punkty:
        # Spadanie
        y = pkt.ycor()
        pkt.sety(y - random.randint(3, 8))
        
        # Sprawdzanie kolizji z graczem
        if pkt.distance(gracz) < 50:
            pkt.goto(random.randint(-280, 280), 300)
            wynik = wynik + 10
            licznik_wyniku.clear()
            licznik_wyniku.write("Wynik: " + str(wynik), 
                                align="center", font=("Arial", 20, "bold"))
        
        # Jeśli punkt spadł na dół
        if pkt.ycor() < -280:
            pkt.goto(random.randint(-280, 280), 300)
            zycia = zycia - 1
            if zycia > 0:
                print("💔 Straciłeś życie! Pozostało:", zycia)

# Koniec gry
licznik_wyniku.goto(0, 0)
licznik_wyniku.color("red")
licznik_wyniku.write("KONIEC GRY!\nWynik: " + str(wynik), 
                    align="center", font=("Arial", 30, "bold"))
print("🏆 Ostateczny wynik:", wynik)

done()
```

---

### Jak działa gra?

1. **Gracz** – brązowy prostokąt na dole ekranu, sterowany strzałkami ← →
2. **Punkty** – złote kółka spadające z góry
3. **Kolizja** – jeśli punkt dotknie gracza: +10 punktów, punkt wraca na górę
4. **Życia** – jeśli punkt spadnie poza ekran: tracisz życie. Po 5 życiach – koniec gry!

---

## 🔥 Ulepszenia gry (wybierz przynajmniej 2)

- 🎨 Zmień kolorystykę, kształty, tło
- 🏃 Zwiększaj prędkość spadania z każdymi 50 punktami
- 💎 Dodaj "diamenty" (niebieskie), które dają +50 punktów
- 💣 Dodaj "bomby" (czerwone), które zabierają życie
- 🎵 Dodaj dźwięk (jeśli używasz Windows – `import winsound`)
- 📊 Zapamiętaj najlepszy wynik i wyświetl go na końcu

---

## 🎉 Podsumowanie tygodnia

Po skończonej grze odpowiedz na pytania:

1. Co było **najfajniejsze** w tym tygodniu?
2. Która gra podobała Ci się **najbardziej**?
3. Co było **najtrudniejsze**?
4. Co chcesz tworzyć w **przyszłym tygodniu**?

---

## 💡 Wskazówka dla rodzica

- Gra "Łapacz" to pierwszy **pełnoprawny projekt growy** – niech dziecko poczuje dumę!
- Jeśli kod wydaje się za długi – przepiszcie go razem, linijka po linijce, z przerwami na testowanie.
- **Nie oczekuj**, że dziecko zrozumie każdą linijkę – na tym etapie chodzi o zobaczenie, jak różne elementy (pętle, warunki, funkcje, eventy) składają się w grę.
- Zachęć do **własnych modyfikacji**: nowe kolory, kształty, szybsze spadanie – to buduje poczucie własności nad kodem.
