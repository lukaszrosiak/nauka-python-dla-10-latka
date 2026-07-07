# Dzień 24: Snake – część 2 (jedzenie, rośnięcie i kolizje) 🍎

## 📋 Czego się dzisiaj nauczysz?

Wczoraj stworzyłeś węża, który się rusza. Dzisiaj dokończysz grę! Dodasz:
- **Jedzenie** – jabłko, które pojawia się losowo
- **Rośnięcie** – wąż wydłuża się po zjedzeniu
- **Kolizje z samym sobą** – jeśli głowa dotknie ogona → koniec gry
- **Wynik** – licznik zjedzonych jabłek

⏱ **Czas:** około 30–40 minut

---

## 📖 Słowniczek dnia

| Po angielsku | Po polsku | Co to znaczy? |
|---|---|---|
| `.distance(obiekt)` | odległość | Mierzy odległość między dwoma żółwiami – idealne do sprawdzania kolizji! |
| `random.randint(a, b) * 20` | losowa pozycja na siatce | Losuje współrzędne co 20 pikseli, żeby jedzenie pasowało do węża |
| `gra_dziala = False` | flaga końca gry | Zmienna kontrolująca pętlę gry – gdy False, gra się kończy |
| kolizja (collision) | zderzenie | Gdy dwa obiekty nachodzą na siebie |

## 📝 Lekcja krok po kroku

Zaczynamy od wczorajszego kodu i dodajemy nowe rzeczy!

### Krok 1: Dodajemy jedzenie

```python
from turtle import *
import random
import time

speed(0)
setup(600, 600)
tracer(0)
bgcolor("black")

# === GŁOWA ===
glowa = Turtle()
glowa.shape("square")
glowa.color("lime")
glowa.penup()
glowa.speed(0)
glowa.goto(0, 0)

# === JEDZENIE ===
jedzenie = Turtle()
jedzenie.shape("circle")
jedzenie.color("red")
jedzenie.penup()
jedzenie.speed(0)

# Umieść jedzenie w losowym miejscu (współrzędne co 20, żeby pasowało do siatki)
def losuj_pozycje_jedzenia():
    x = random.randint(-14, 14) * 20     # -280 do 280, co 20
    y = random.randint(-14, 14) * 20
    jedzenie.goto(x, y)

losuj_pozycje_jedzenia()

# ... (reszta kodu z wczoraj: ogon, kierunek, sterowanie)

# W pętli gry, po ruchu:
while True:
    # ... (ruch głowy i ogona jak wczoraj)
    
    # Sprawdź czy głowa dotknęła jedzenia
    if glowa.distance(jedzenie) < 20:
        losuj_pozycje_jedzenia()     # przenieś jedzenie
        dodaj_segment()              # wąż rośnie!
```

---

### Krok 2: Kolizja z samym sobą

Dodajemy sprawdzenie, czy głowa dotknęła ogona:

```python
# W pętli gry, po sprawdzeniu jedzenia:
for segment in ogon:
    if glowa.distance(segment) < 15:
        print("💀 Wąż zjadł sam siebie!")
        # Koniec gry – przerywamy pętlę
        # (potrzebujemy zmiennej gra_dziala)
```

---

### Krok 3: Wynik i ekran końcowy

```python
# Zmienna na wynik
wynik = 0

# Ekran wyniku
ekran_wyniku = Turtle()
ekran_wyniku.hideturtle()
ekran_wyniku.color("white")
ekran_wyniku.penup()
ekran_wyniku.goto(0, 270)
ekran_wyniku.write(f"Wynik: {wynik}", align="center", font=("Courier", 18, "bold"))

# Po zjedzeniu jabłka:
wynik = wynik + 10
ekran_wyniku.clear()
ekran_wyniku.write(f"Wynik: {wynik}", align="center", font=("Courier", 18, "bold"))
```

---

### Pełny kod gry Snake 🐍

```python
from turtle import *
import random
import time

# === KONFIGURACJA ===
speed(0)
setup(600, 600)
tracer(0)
bgcolor("black")
title("🐍 SNAKE")

# === GŁOWA ===
glowa = Turtle()
glowa.shape("square")
glowa.color("lime")
glowa.penup()
glowa.speed(0)
glowa.goto(0, 0)

# === JEDZENIE ===
jedzenie = Turtle()
jedzenie.shape("circle")
jedzenie.color("red")
jedzenie.penup()
jedzenie.speed(0)

def losuj_jedzenie():
    x = random.randint(-14, 14) * 20
    y = random.randint(-14, 14) * 20
    jedzenie.goto(x, y)

losuj_jedzenie()

# === OGON ===
ogon = []

def dodaj_segment():
    segment = Turtle()
    segment.shape("square")
    segment.color("darkgreen")
    segment.penup()
    segment.speed(0)
    ogon.append(segment)

# Dodaj 3 startowe segmenty
for i in range(3):
    dodaj_segment()

# === WYNIK ===
wynik = 0
ekran_wyniku = Turtle()
ekran_wyniku.hideturtle()
ekran_wyniku.color("white")
ekran_wyniku.penup()
ekran_wyniku.goto(0, 270)
ekran_wyniku.write(f"Wynik: {wynik}", align="center", font=("Courier", 18, "bold"))

# === STEROWANIE ===
kierunek = "stop"

def w_gore():
    global kierunek
    if kierunek != "dol": kierunek = "gora"

def w_dol():
    global kierunek
    if kierunek != "gora": kierunek = "dol"

def w_lewo():
    global kierunek
    if kierunek != "prawo": kierunek = "lewo"

def w_prawo():
    global kierunek
    if kierunek != "lewo": kierunek = "prawo"

onkey(w_gore, "Up")
onkey(w_dol, "Down")
onkey(w_lewo, "Left")
onkey(w_prawo, "Right")
listen()

# === GŁÓWNA PĘTLA GRY ===
gra_dziala = True
opoznienie = 0.1

while gra_dziala:
    # Zapamiętaj pozycję głowy przed ruchem
    stara_pozycja = glowa.pos()
    
    # Rusz głową
    if kierunek == "prawo":
        glowa.setx(glowa.xcor() + 20)
    elif kierunek == "lewo":
        glowa.setx(glowa.xcor() - 20)
    elif kierunek == "gora":
        glowa.sety(glowa.ycor() + 20)
    elif kierunek == "dol":
        glowa.sety(glowa.ycor() - 20)
    
    # Jeśli gracz jeszcze nie ruszył – nie ruszaj
    if kierunek == "stop":
        update()
        time.sleep(opoznienie)
        continue
    
    # Rusz ogonem
    for i in range(len(ogon) - 1, 0, -1):
        poprzednia = ogon[i - 1].pos()
        ogon[i].goto(poprzednia)
    
    if len(ogon) > 0:
        ogon[0].goto(stara_pozycja)
    
    # === KOLIZJA ZE ŚCIANĄ ===
    if abs(glowa.xcor()) > 290 or abs(glowa.ycor()) > 290:
        gra_dziala = False
    
    # === KOLIZJA Z JEDZENIEM ===
    if glowa.distance(jedzenie) < 20:
        losuj_jedzenie()
        dodaj_segment()
        wynik = wynik + 10
        ekran_wyniku.clear()
        ekran_wyniku.write(f"Wynik: {wynik}", align="center", font=("Courier", 18, "bold"))
    
    # === KOLIZJA Z OGONEM ===
    for segment in ogon:
        if glowa.distance(segment) < 15:
            gra_dziala = False
    
    update()
    time.sleep(opoznienie)

# === KONIEC GRY ===
glowa.goto(0, 0)
glowa.color("red")
ekran_wyniku.clear()
ekran_wyniku.goto(0, 0)
ekran_wyniku.color("red")
ekran_wyniku.write(f"KONIEC GRY!\nWynik: {wynik}",
                  align="center", font=("Courier", 30, "bold"))

done()
```

---

## 🎮 Misja dnia: Dokończ i ulepsz Snake'a

1. ✅ Uruchom pełny kod – zagraj w swojego Snake'a!
2. 🔧 **Ulepszenia (wybierz minimum 2):**
   - 🚀 **Przyspieszanie** – wąż przyspiesza z każdym zjedzonym jabłkiem
   - 🌈 **Kolory** – każdy segment ogona ma inny odcień zielonego
   - 🧱 **Przeszkody** – dodaj nieruchome kwadraty na planszy, w które nie można wjechać
   - 🍎🍏 **Różne jedzenie** – czerwone = +10pkt, złote = +50pkt
   - 🏆 **Najlepszy wynik** – zapisz go i pokaż przy starcie
   - 🔄 **Restart** – po śmierci naciśnij "r" żeby zagrać jeszcze raz

---

## ✅ Sprawdź, czy umiesz

- [ ] Dodać jedzenie, które pojawia się losowo
- [ ] Sprawdzić kolizję głowy z jedzeniem: `distance()`
- [ ] Sprawdzić kolizję głowy z ogonem
- [ ] Zwiększać wynik po zjedzeniu
- [ ] Wyświetlić ekran końcowy z wynikiem

---

## 💡 Wskazówka dla rodzica

- 🎉 **To jest moment przełomowy!** Dziecko właśnie napisało w pełni funkcjonalną, klasyczną grę. Celebrujcie!
- Daj dziecku pograć – niech poczuje dumę z własnej gry. Potem zaproś rodzeństwo/rodziców do zagrania.
- Ulepszenia są opcjonalne – jeśli dziecko jest zmęczone, samo uruchomienie i zagranie to już sukces.
- Jeśli dziecko chce zrozumieć **każdą linijkę** – przejdźcie przez kod razem, ale nie naciskaj.
