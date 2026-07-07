# Dzień 25: Pong lub inna gra z piłką 🏓

## 📋 Czego się dzisiaj nauczysz?

Dzisiaj stworzysz **drugą klasyczną grę** – Ponga (albo jej wariant). To gra, w której odbijasz piłkę paletką.

Alternatywnie możesz stworzyć **grę w łapanie obiektów** – rozwinięcie Łapacza z Dnia 14.

Dowiesz się:
- Jak obsługiwać ruch piłki i odbicia
- Jak śledzić wiele obiektów naraz
- Jak tworzyć przeciwnika AI (komputerowego)

⏱ **Czas:** około 30–40 minut

---

## 📖 Słowniczek dnia

| Po angielsku | Po polsku | Co to znaczy? |
|---|---|---|
| `dx` / `dy` (delta x / delta y) | prędkość X / Y | O ile pikseli piłka przesuwa się w każdym kroku w osi X i Y |
| `.shapesize(w, h)` | rozmiar kształtu | Rozciąga kształt – np. `shapesize(5, 1)` to długa, wąska paletka |
| `* -1` (odwrócenie) | zmiana kierunku | Mnożenie prędkości przez -1 odwraca kierunek ruchu |
| AI (sztuczna inteligencja) | komputerowy przeciwnik | Program, który sam podejmuje decyzje (np. śledzi piłkę) |

## 🎮 Wybierz swoją grę:

### Opcja A: Pong (dla 2 graczy lub z komputerem)

### Opcja B: Ulepszony Łapacz (zbieranie spadających obiektów)

---

## Opcja A: Pong 🏓

### Pełny kod:

```python
from turtle import *
import time

# === KONFIGURACJA ===
speed(0)
setup(800, 600)
tracer(0)
bgcolor("black")
title("🏓 PONG")

# === PALETKA LEWA (gracz 1) ===
lewa = Turtle()
lewa.shape("square")
lewa.color("blue")
lewa.shapesize(5, 1)       # 5x wyższy, 1x szerszy
lewa.penup()
lewa.goto(-350, 0)

# === PALETKA PRAWA (komputer) ===
prawa = Turtle()
prawa.shape("square")
prawa.color("red")
prawa.shapesize(5, 1)
prawa.penup()
prawa.goto(350, 0)

# === PIŁKA ===
pilka = Turtle()
pilka.shape("circle")
pilka.color("white")
pilka.penup()
pilka.goto(0, 0)
pilka.dx = 3       # prędkość X (w prawo)
pilka.dy = 3       # prędkość Y (w górę)

# === WYNIK ===
wynik_lewy = 0
wynik_prawy = 0
ekran = Turtle()
ekran.hideturtle()
ekran.color("white")
ekran.penup()
ekran.goto(0, 260)
ekran.write(f"{wynik_lewy}  :  {wynik_prawy}", align="center", font=("Courier", 30, "bold"))

# === LINIA ŚRODKOWA ===
linia = Turtle()
linia.hideturtle()
linia.color("gray")
linia.pensize(2)
linia.penup()
linia.goto(0, -300)
linia.setheading(90)
for i in range(30):
    linia.pendown()
    linia.forward(10)
    linia.penup()
    linia.forward(10)

# === STEROWANIE ===
def lewa_gora():
    y = lewa.ycor()
    if y < 250:
        lewa.sety(y + 20)

def lewa_dol():
    y = lewa.ycor()
    if y > -240:
        lewa.sety(y - 20)

onkey(lewa_gora, "w")
onkey(lewa_dol, "s")
listen()

# === GŁÓWNA PĘTLA ===
while True:
    # Ruch piłki
    pilka.setx(pilka.xcor() + pilka.dx)
    pilka.sety(pilka.ycor() + pilka.dy)
    
    # Odbicie od góry i dołu
    if pilka.ycor() > 290:
        pilka.sety(290)
        pilka.dy = pilka.dy * -1       # odwróć kierunek Y
    
    if pilka.ycor() < -290:
        pilka.sety(-290)
        pilka.dy = pilka.dy * -1
    
    # Piłka wychodzi poza ekran (lewo/prawo) = punkt
    if pilka.xcor() > 390:
        wynik_lewy = wynik_lewy + 1
        pilka.goto(0, 0)
        pilka.dx = pilka.dx * -1
        ekran.clear()
        ekran.write(f"{wynik_lewy}  :  {wynik_prawy}", align="center",
                   font=("Courier", 30, "bold"))
    
    if pilka.xcor() < -390:
        wynik_prawy = wynik_prawy + 1
        pilka.goto(0, 0)
        pilka.dx = pilka.dx * -1
        ekran.clear()
        ekran.write(f"{wynik_lewy}  :  {wynik_prawy}", align="center",
                   font=("Courier", 30, "bold"))
    
    # Kolizja z paletkami
    # Lewa paletka
    if (-360 < pilka.xcor() < -340) and \
       (lewa.ycor() - 60 < pilka.ycor() < lewa.ycor() + 60):
        pilka.setx(-340)
        pilka.dx = pilka.dx * -1
    
    # Prawa paletka
    if (340 < pilka.xcor() < 360) and \
       (prawa.ycor() - 60 < pilka.ycor() < prawa.ycor() + 60):
        pilka.setx(340)
        pilka.dx = pilka.dx * -1
    
    # AI – komputer śledzi piłkę
    if prawa.ycor() < pilka.ycor() and abs(prawa.ycor() - pilka.ycor()) > 20:
        prawa.sety(prawa.ycor() + 3)
    elif prawa.ycor() > pilka.ycor() and abs(prawa.ycor() - pilka.ycor()) > 20:
        prawa.sety(prawa.ycor() - 3)
    
    update()
    time.sleep(0.01)

done()
```

---

## Opcja B: Ulepszony Łapacz 🎯

Rozwiń grę z Dnia 14. Dodaj:

```python
# Power-upy!
# Złota gwiazda – +50 punktów
# Czerwona czaszka – stracisz życie
# Zielony zegar – spowalnia spadanie na 5 sekund

# Poziomy trudności:
# Po 100 punktach – więcej obiektów spada
# Po 200 punktach – szybciej spadają

# Życia:
# Start: 3 życia, nowe życie co 150 punktów
```

---

## 🎮 Misja dnia: Twoja wersja gry

Niezależnie którą opcję wybierzesz:

1. ✅ Uruchom podstawową wersję
2. 🔧 Dodaj **minimum 2 ulepszenia**:
   - Efekty dźwiękowe (na Windows: `import winsound; winsound.Beep(440, 100)`)
   - Efekty wizualne (zmiana koloru przy odbiciu)
   - Menu startowe z instrukcją
   - Różne poziomy trudności

---

## ✅ Sprawdź, czy umiesz

- [ ] Zarządzać ruchem piłki (prędkość X i Y)
- [ ] Odbijać piłkę od ścian i paletek
- [ ] Stworzyć prostego przeciwnika AI
- [ ] Śledzić wynik i wyświetlać go

---

## 💡 Wskazówka dla rodzica

- Ruch piłki w Pongu (`pilka.dx`, `pilka.dy`) to świetna analogia do wektorów – nie trzeba tego nazywać, wystarczy pokazać
- AI w Pongu jest celowo **trochę wolniejsze** od piłki – dzięki temu da się wygrać. To dobra lekcja: przeciwnik nie musi być idealny, żeby gra była fajna.
- Jeśli Pong jest za trudny – Łapacz (Opcja B) jest prostszy i używa znanych już konceptów.
