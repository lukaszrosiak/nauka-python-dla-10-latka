# Dzień 23: Snake – część 1 (ruch węża) 🐍

## 📋 Czego się dzisiaj nauczysz?

Dzisiaj zaczniesz tworzyć **prawdziwą grę** – Snake'a (węża)! To jedna z najsłynniejszych gier w historii. W części 1 zajmiemy się **ruchem węża**.

Dowiesz się:
- Jak stworzyć węża z segmentów (lista żółwi!)
- Jak poruszać wężem – głowa prowadzi, ogon podąża
- Jak sterować kierunkiem

⏱ **Czas:** około 30–40 minut

---

## 📖 Słowniczek dnia

| Po angielsku | Po polsku | Co to znaczy? |
|---|---|---|
| `tracer(0)` + `update()` | ręczne odświeżanie | Trik na płynną animację – rysujesz wszystko, potem pokazujesz naraz |
| `abs(liczba)` | wartość bezwzględna | Zamienia liczbę ujemną na dodatnią, np. `abs(-5)` → `5` |
| `.pos()` | pozycja | Zwraca aktualną pozycję (x, y) żółwia |
| `.shapesize(w, h)` | rozmiar kształtu | Rozciąga kształt żółwia (np. `shapesize(1, 4)` – długi prostokąt) |
| `.goto(x, y)` | idź do | Przesuwa żółwia na pozycję (x, y) |
| `len(ogon)` | długość listy | Ile segmentów ma ogon węża |
| `range(n-1, 0, -1)` | odliczanie wstecz | Przechodzi przez liczby od n-1 do 1, cofając się co 1 |

## 📝 Lekcja krok po kroku

### Krok 1: Pojedynczy segment – ruszający się kwadrat

Zacznijmy od jednego kawałka węża:

```python
from turtle import *
import time

speed(0)
setup(600, 600)
tracer(0)
bgcolor("black")

# Głowa węża
glowa = Turtle()
glowa.shape("square")
glowa.color("green")
glowa.penup()
glowa.speed(0)

# Ruch
kierunek = "prawo"

def w_gore():
    global kierunek
    if kierunek != "dol":     # wąż nie może zawrócić!
        kierunek = "gora"

def w_dol():
    global kierunek
    if kierunek != "gora":
        kierunek = "dol"

def w_lewo():
    global kierunek
    if kierunek != "prawo":
        kierunek = "lewo"

def w_prawo():
    global kierunek
    if kierunek != "lewo":
        kierunek = "prawo"

onkey(w_gore, "Up")
onkey(w_dol, "Down")
onkey(w_lewo, "Left")
onkey(w_prawo, "Right")
listen()

# Pętla gry
while True:
    # Rusz głową w zależności od kierunku
    if kierunek == "prawo":
        glowa.setx(glowa.xcor() + 20)
    elif kierunek == "lewo":
        glowa.setx(glowa.xcor() - 20)
    elif kierunek == "gora":
        glowa.sety(glowa.ycor() + 20)
    elif kierunek == "dol":
        glowa.sety(glowa.ycor() - 20)
    
    # Sprawdź kolizję ze ścianą
    if abs(glowa.xcor()) > 290 or abs(glowa.ycor()) > 290:
        print("💥 Uderzyłeś w ścianę!")
        break
    
    update()
    time.sleep(0.1)

print("Koniec gry!")
done()
```

> 🟩 Głowa węża porusza się! Ważne: nie może zawrócić w przeciwnym kierunku (nie możemy iść "w prawo" i nagle "w lewo" – wąż by wszedł sam w siebie).

---

### Krok 2: Dodajemy ogon – lista segmentów

Teraz dodamy segmenty, które podążają za głową:

```python
from turtle import *
import time

speed(0)
setup(600, 600)
tracer(0)
bgcolor("black")

# Głowa
glowa = Turtle()
glowa.shape("square")
glowa.color("lime")       # jaśniejszy zielony dla głowy
glowa.penup()
glowa.speed(0)

# Lista segmentów ogona
ogon = []

def dodaj_segment():
    """Dodaje nowy segment do ogona"""
    segment = Turtle()
    segment.shape("square")
    segment.color("darkgreen")
    segment.penup()
    segment.speed(0)
    ogon.append(segment)

# Dodaj 3 początkowe segmenty
for i in range(3):
    dodaj_segment()

kierunek = "prawo"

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

# Pętla gry
while True:
    # Zapamiętaj aktualną pozycję głowy (zanim się ruszy)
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
    
    # Rusz ogonem (od końca do początku!)
    for i in range(len(ogon) - 1, 0, -1):      # od ostatniego do drugiego
        poprzednia = ogon[i - 1].pos()
        ogon[i].goto(poprzednia)
    
    # Pierwszy segment idzie tam, gdzie była głowa
    if len(ogon) > 0:
        ogon[0].goto(stara_pozycja)
    
    # Ściana
    if abs(glowa.xcor()) > 290 or abs(glowa.ycor()) > 290:
        print("💥 Koniec!")
        break
    
    update()
    time.sleep(0.1)

done()
```

> 🐍 Ogon podąża za głową! Każdy segment idzie tam, gdzie był poprzedni segment chwilę wcześniej.

---

### Krok 3: Jak to działa? – wyjaśnienie ruchu ogona

Wyobraź sobie pociąg: lokomotywa (głowa) jedzie do przodu, a każdy wagon (segment) wjeżdża na miejsce poprzedniego wagonu.

```
Przed ruchem:  [G] [1] [2] [3]          (G=głowa, 1-3=segmenty)
Po ruchu:               [G] [1] [2] [3]

Głowa rusza do przodu → segment 3 idzie tam gdzie było 2 → 
segment 2 idzie tam gdzie było 1 → segment 1 idzie tam gdzie była głowa
```

Dlatego zapamiętujemy pozycję głowy **przed ruchem** i potem pierwszy segment wchodzi na tę pozycję.

---

## 🎮 Misja dnia: Ruchomy wąż

1. Uruchom kod z Kroku 2 i **zobacz, jak wąż się porusza**
2. Poeksperymentuj z prędkością (`time.sleep()`)
3. Dodaj więcej startowych segmentów (np. 5 zamiast 3)
4. **Dodatkowo:** spraw, żeby segmenty miały różne kolory (pierwszy ciemnozielony, ostatni jasnozielony)

---

## ✅ Sprawdź, czy umiesz

- [ ] Stworzyć węża z segmentów (lista Turtle'ów)
- [ ] Sterować kierunkiem głowy
- [ ] Blokować zawracanie (nie można iść w przeciwnym kierunku)
- [ ] Ruszać ogonem – segmenty podążają za głową
- [ ] Sprawdzać kolizję ze ścianą

---

## 💡 Wskazówka dla rodzica

- Ruch ogona to **najtrudniejszy koncept w Snake'u**. Wytłumacz go jak pociąg albo gąsienicę – każdy segment wchodzi na miejsce poprzedniego.
- Kod z pętlą `for i in range(len(ogon) - 1, 0, -1)` jest zaawansowany. Nie wymagaj pełnego zrozumienia – jutro wrócimy do tego.
- Na dziś wystarczy, że wąż się rusza i ogon podąża. Jutro dodamy jedzenie i rośnięcie!
