# Dzień 6: Proste animacje – żółw w ruchu! 🏃

## 📋 Czego się dzisiaj nauczysz?

Dzisiaj wprawisz żółwia w ruch! Dowiesz się:
- Jak teleportować żółwia: `goto(x, y)` i `setpos(x, y)`
- Jak kontrolować prędkość rysowania: `speed()`
- Jak stworzyć prostą animację
- Jak obracać żółwia w dowolnym kierunku: `setheading()`
- Narysujesz animowaną buźkę i ruchomy obiekt!

⏱ **Czas:** około 30–40 minut

---

## 📖 Słowniczek dnia

| Po angielsku | Po polsku | Co to znaczy? |
|---|---|---|
| `goto(x, y)` | idź do | Teleportuje żółwia na pozycję (x, y) – UWAGA: rysuje linię po drodze! |
| `setpos(x, y)` | ustaw pozycję | To samo co `goto()` – skrót od "set position" |
| `setheading(kąt)` | ustaw kierunek | Ustawia głowę żółwia w konkretnym kierunku: 0=prawo, 90=góra, 180=lewo, 270=dół |
| `speed(n)` | prędkość | 1=najwolniej, 0=najszybciej (natychmiast) |
| `dot(rozmiar, kolor)` | kropka | Rysuje kropkę o podanym rozmiarze i kolorze |
| `clear()` | wyczyść | Czyści ekran, ale żółw zostaje na miejscu |
| `hideturtle()` | ukryj żółwia | Chowa żółwia – przydatne na końcu rysunku |

## 📝 Lekcja krok po kroku

### Krok 1: Teleportacja żółwia – `goto()`

Ekran Turtle'a to jak kartka w kratkę. Punkt `(0, 0)` to środek ekranu. Liczby mogą być dodatnie i ujemne.

```
          ↑ y (góra)
          |
    (-,+) | (+,+)
    ──────┼──────→ x (prawo)
    (-,-) | (+,-)
          |
```

```python
from turtle import *

# Narysuj kropkę na środku
goto(0, 0)        # idź na środek, rysując linię
dot(10, "red")    # narysuj czerwoną kropkę

# Skocz w inne miejsce BEZ rysowania
penup()
goto(200, 100)    # prawy górny róg
dot(10, "blue")

goto(-200, 100)   # lewy górny róg
dot(10, "green")

goto(-200, -100)  # lewy dolny róg
dot(10, "orange")

goto(200, -100)   # prawy dolny róg
dot(10, "purple")

penup()
goto(0, 0)        # wróć na środek

done()
```

---

### Krok 2: `setheading()` – ustawianie kierunku

Żółw ma "kompas" w głowie. Kąty:
- `0` → prawo →
- `90` → góra ↑
- `180` → lewo ←
- `270` → dół ↓

```python
from turtle import *

pensize(3)

setheading(0)      # w prawo
color("red")
forward(100)

goto(0, 0)
setheading(90)     # w górę
color("blue")
forward(100)

goto(0, 0)
setheading(180)    # w lewo
color("green")
forward(100)

goto(0, 0)
setheading(270)    # w dół
color("orange")
forward(100)

done()
```

---

### Krok 3: `speed()` – prędkość żółwia

```python
from turtle import *

speed(1)   # najwolniej (1)
# speed(5)   # średnio
# speed(0)   # najszybciej (natychmiast!)

color("red")
pensize(3)

for i in range(36):      # 36 razy
    forward(100)
    right(170)            # dziwny kąt – fajny efekt!

done()
```

> 🌀 Spróbuj różnych prędkości: `speed(1)`, `speed(10)`, `speed(0)`. Widzisz różnicę?

---

### Krok 4: Prosta animacja – ruszający się obiekt

```python
from turtle import *

speed(0)
bgcolor("black")
color("white")
pensize(3)

# Narysuj kółko, które "chodzi" po ekranie
penup()

for x in range(-200, 200, 10):   # od -200 do 200, skacząc co 10
    goto(x, 0)                   # przesuń w prawo
    dot(20, "yellow")            # narysuj żółtą kropkę

done()
```

> 🎬 Żółw narysował linię kropek! To już prawie animacja!

---

### Krok 5: Animowana buźka 😊

```python
from turtle import *

speed(0)
bgcolor("lightyellow")

def rysuj_buzke():
    # Głowa
    penup()
    goto(0, -100)
    pendown()
    color("black", "yellow")    # krawędź czarna, wypełnienie żółte
    begin_fill()
    circle(100)
    end_fill()

    # Lewe oko
    penup()
    goto(-40, 40)
    pendown()
    color("black", "white")
    begin_fill()
    circle(15)
    end_fill()

    # Prawe oko
    penup()
    goto(40, 40)
    pendown()
    begin_fill()
    circle(15)
    end_fill()

    # Źrenice
    color("black")
    penup()
    goto(-40, 50)
    pendown()
    dot(8)

    penup()
    goto(40, 50)
    pendown()
    dot(8)

    # Uśmiech
    penup()
    goto(-50, 0)
    pendown()
    color("red")
    pensize(4)
    setheading(270)     # w dół
    circle(50, 180)     # pół okręgu = uśmiech!

rysuj_buzke()
hideturtle()
done()
```

---

## 🎮 Misja dnia: Animowana scena

Stwórz krótką animację! Wybierz jeden z poniższych pomysłów:

### Pomysł A: Zachód słońca 🌅
Słońce (żółte koło) powoli zjeżdża z góry ekranu na dół, a tło zmienia się z niebieskiego na pomarańczowe.

### Pomysł B: Rakieta 🚀
Rakieta (trójkąt + prostokąt) startuje z dołu ekranu i leci w górę.

### Pomysł C: Odbijająca się piłka ⚽
Kółko odbija się od krawędzi ekranu. Podpowiedź: użyj pętli i zmieniaj współrzędne!

### Pomysł D: Własny pomysł!

> 💡 **Podpowiedzi do animacji:**
> - Użyj `penup()` przed `goto()` żeby nie rysować linii podczas przemieszczania
> - W pętli zmieniaj `x` lub `y` małymi krokami (np. co 5 pikseli)
> - Możesz użyć `clear()` do wyczyszczenia ekranu przed narysowaniem następnej klatki

---

## ✅ Sprawdź, czy umiesz

- [ ] Przemieścić żółwia w konkretne miejsce: `goto(x, y)`
- [ ] Ustawić kierunek żółwia: `setheading(kąt)`
- [ ] Zmienić prędkość rysowania: `speed()`
- [ ] Stworzyć prostą animację w pętli
- [ ] Ukryć żółwia: `hideturtle()`

---

## 💡 Wskazówka dla rodzica

- Animacje to świetny moment, żeby pokazać **jak działa pętla w praktyce** – każde przejście pętli to jedna "klatka" animacji
- Jeśli dziecko chce zrobić płynniejszą animację, podpowiedz użycie `tracer(0)` i `update()` – ale to już zaawansowane, na później
- Najważniejsze: niech dziecko **bawi się** parametrami – zmienia prędkość, kolory, kierunki
