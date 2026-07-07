# Dzień 22: Zaawansowane sterowanie – pełna kontrola nad żółwiem 🎮

## 📋 Czego się dzisiaj nauczysz?

Dzisiaj opanujesz **pełne sterowanie** żółwiem za pomocą klawiszy. To fundament każdej gry zręcznościowej! Dowiesz się:
- Jak płynnie sterować postacią (bez `setheading()`)
- Jak obsłużyć wiele klawiszy naraz
- Jak tworzyć gracza, który płynnie się porusza

⏱ **Czas:** około 30–40 minut

---

## 📖 Słowniczek dnia

| Po angielsku | Po polsku | Co to znaczy? |
|---|---|---|
| `tracer(0)` | wyłącz śledzenie | Wyłącza automatyczne odświeżanie ekranu – będziesz robić to ręcznie |
| `update()` | odśwież | Ręcznie odświeża ekran (używaj z `tracer(0)`) |
| `onkeypress(f, "k")` | przy wciśnięciu klawisza | Reaguje w momencie wciśnięcia klawisza |
| `onkeyrelease(f, "k")` | przy puszczeniu klawisza | Reaguje gdy klawisz zostaje puszczony |
| `xcor()` / `ycor()` | współrzędna X / Y | Zwraca aktualną pozycję żółwia |
| `setx(n)` / `sety(n)` | ustaw X / ustaw Y | Zmienia tylko jedną współrzędną (bez rysowania jeśli penup) |
| `time.sleep(s)` | uśpij / czekaj | Zatrzymuje program na s sekund |
| `while True:` | nieskończona pętla | Pętla gry – działa bez przerwy, aż do `break` lub zamknięcia okna |

## 📝 Lekcja krok po kroku

### Krok 1: Płynne sterowanie strzałkami

Zamiast `setheading()` + `forward()`, będziemy zmieniać współrzędne `x` i `y`:

```python
from turtle import *

speed(0)
setup(600, 500)
title("Sterowanie strzałkami")

gracz = Turtle()
gracz.shape("turtle")
gracz.color("green")
gracz.penup()
gracz.speed(0)

# Zmienne do śledzenia, które klawisze są wciśnięte
krok = 10

def w_gore():
    y = gracz.ycor()
    if y < 230:                    # nie wychodź za górną krawędź
        gracz.sety(y + krok)

def w_dol():
    y = gracz.ycor()
    if y > -230:                   # nie wychodź za dolną krawędź
        gracz.sety(y - krok)

def w_lewo():
    x = gracz.xcor()
    if x > -280:                   # nie wychodź za lewą krawędź
        gracz.setx(x - krok)

def w_prawo():
    x = gracz.xcor()
    if x < 280:                    # nie wychodź za prawą krawędź
        gracz.setx(x + krok)

# Podłącz klawisze
onkey(w_gore, "Up")
onkey(w_dol, "Down")
onkey(w_lewo, "Left")
onkey(w_prawo, "Right")
listen()

done()
```

> 🐢 Żółw porusza się płynnie we wszystkie strony! Ograniczenia `if y < 230` sprawiają, że nie ucieknie poza ekran.

---

### Krok 2: Szybszy ruch – zmiana prędkości

Dodajmy turbo! Klawisz spacji zwiększa prędkość:

```python
gracz = Turtle()
gracz.shape("turtle")
gracz.color("green")
gracz.penup()
gracz.speed(0)

krok = 10

def turbo():
    global krok
    krok = 20       # szybszy ruch

def normalnie():
    global krok
    krok = 10       # normalny ruch

# ... funkcje kierunkowe jak wyżej ...

onkey(turbo, "space")       # przytrzymaj spację = szybciej
onkey(normalnie, "space")   # ale space tylko wciśnięty, nie przytrzymany
listen()
```

> ⚠️ Niestety Turtle nie obsługuje dobrze "przytrzymania" klawisza. Do płynnego ruchu potrzebowalibyśmy pętli gry (`while`).

---

### Krok 3: Pętla gry z płynnym ruchem

To **zaawansowany** sposób na płynny ruch. Użyj go, jeśli czujesz się pewnie:

```python
from turtle import *
import time

speed(0)
setup(600, 500)
tracer(0)              # wyłącza automatyczne odświeżanie – będziemy robić to ręcznie

gracz = Turtle()
gracz.shape("turtle")
gracz.color("green")
gracz.penup()

# Stan klawiszy
klawisze = {"Up": False, "Down": False, "Left": False, "Right": False}

def wcisnij_gore():
    klawisze["Up"] = True
def pusc_gore():
    klawisze["Up"] = False
def wcisnij_dol():
    klawisze["Down"] = True
def pusc_dol():
    klawisze["Down"] = False
def wcisnij_lewo():
    klawisze["Left"] = True
def pusc_lewo():
    klawisze["Left"] = False
def wcisnij_prawo():
    klawisze["Right"] = True
def pusc_prawo():
    klawisze["Right"] = False

# Podłącz klawisze (wciśnięcie i puszczenie)
onkeypress(wcisnij_gore, "Up")
onkeyrelease(pusc_gore, "Up")
onkeypress(wcisnij_dol, "Down")
onkeyrelease(pusc_dol, "Down")
onkeypress(wcisnij_lewo, "Left")
onkeyrelease(pusc_lewo, "Left")
onkeypress(wcisnij_prawo, "Right")
onkeyrelease(pusc_prawo, "Right")
listen()

# Pętla gry
krok = 5
while True:
    if klawisze["Up"]:
        gracz.sety(gracz.ycor() + krok)
    if klawisze["Down"]:
        gracz.sety(gracz.ycor() - krok)
    if klawisze["Left"]:
        gracz.setx(gracz.xcor() - krok)
    if klawisze["Right"]:
        gracz.setx(gracz.xcor() + krok)
    
    update()        # ręcznie odśwież ekran
    time.sleep(0.01)  # mała przerwa – inaczej za szybko!

done()
```

> 🎮 To jest **prawdziwy silnik gry**! Pętla `while True` sprawdza klawisze 100 razy na sekundę i aktualizuje pozycję. Płynny ruch jak w profesjonalnych grach!

---

### Krok 4: Dodanie przeszkód i celów

```python
from turtle import *
import random
import time

speed(0)
setup(600, 500)
tracer(0)

# Gracz
gracz = Turtle()
gracz.shape("turtle")
gracz.color("green")
gracz.penup()

# Cel – złoty punkt do zebrania
cel = Turtle()
cel.shape("circle")
cel.color("gold")
cel.penup()
cel.goto(random.randint(-280, 280), random.randint(-230, 230))

# Wynik
wynik = 0
ekran_wyniku = Turtle()
ekran_wyniku.hideturtle()
ekran_wyniku.penup()
ekran_wyniku.goto(0, 230)
ekran_wyniku.color("white")
ekran_wyniku.write(f"Wynik: {wynik}", align="center", font=("Arial", 16, "bold"))

# Klawisze jak w Kroku 3
klawisze = {"Up": False, "Down": False, "Left": False, "Right": False}
# ... (funkcje klawiszy jak wyżej)

listen()

# Pętla gry
krok = 4
while True:
    # Ruch gracza
    if klawisze["Up"]: gracz.sety(gracz.ycor() + krok)
    if klawisze["Down"]: gracz.sety(gracz.ycor() - krok)
    if klawisze["Left"]: gracz.setx(gracz.xcor() - krok)
    if klawisze["Right"]: gracz.setx(gracz.xcor() + krok)
    
    # Sprawdź czy gracz zebrał cel
    if gracz.distance(cel) < 30:
        wynik = wynik + 10
        cel.goto(random.randint(-280, 280), random.randint(-230, 230))
        ekran_wyniku.clear()
        ekran_wyniku.write(f"Wynik: {wynik}", align="center", font=("Arial", 16, "bold"))
    
    update()
    time.sleep(0.01)

done()
```

---

## 🎮 Misja dnia: Labirynt lub arena

### Opcja A: Labirynt 🧩
- Narysuj labirynt z linii (użyj `forward()`)
- Gracz musi przejść od startu do mety
- Nie może dotykać ścian (sprawdzaj kolizje)
- Na mecie – gratulacje!

### Opcja B: Arena z celami 🎯
- Gracz porusza się płynnie (jak w Kroku 3)
- Na ekranie pojawia się cel (złote kółko)
- Po zebraniu – cel pojawia się w nowym miejscu
- Policz punkty i czas

---

## ✅ Sprawdź, czy umiesz

- [ ] Sterować żółwiem za pomocą `xcor()`/`ycor()` i `setx()`/`sety()`
- [ ] Użyć `onkeypress()` i `onkeyrelease()`
- [ ] Stworzyć pętlę gry z `while True` + `update()`
- [ ] Dodać ograniczenia ekranu (żółw nie ucieka)

---

## 💡 Wskazówka dla rodzica

- Pętla gry `while True` z `update()` i `time.sleep()` to **zaawansowany koncept**. Jeśli jest za trudny – zostańcie przy prostszej wersji z `onkey()`.
- `onkeypress` i `onkeyrelease` to różnica między "klawisz wciśnięty" a "klawisz puszczony". To klucz do płynnego ruchu.
- Ten dzień to fundament gier takich jak Snake czy Pong, które będą w kolejnych dniach!
