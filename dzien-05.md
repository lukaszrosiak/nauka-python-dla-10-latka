# Dzień 5: Kolory i kształty – tęcza, kwiaty i wypełnienia 🎨

## 📋 Czego się dzisiaj nauczysz?

Dzisiaj dodasz kolorów do swoich rysunków! Dowiesz się:
- Jak zmieniać kolor pisaka: `color()` i `pencolor()`
- Jak wypełniać kształty kolorem: `begin_fill()`, `end_fill()`
- Jak zmieniać grubość linii: `pensize()`
- Jak używać kolorów tła: `bgcolor()`
- Narysujesz tęczę i kolorowy kwiat!

⏱ **Czas:** około 30–40 minut

---

## 📖 Słowniczek dnia

| Po angielsku | Po polsku | Co to znaczy? |
|---|---|---|
| `color("nazwa")` | kolor | Ustawia kolor pisaka i wypełnienia na raz |
| `pencolor("nazwa")` | kolor pisaka | Ustawia tylko kolor krawędzi/linii |
| `fillcolor("nazwa")` | kolor wypełnienia | Ustawia tylko kolor środka figury |
| `begin_fill()` | rozpocznij wypełnianie | Mówi: "od teraz zapamiętuj kształt" |
| `end_fill()` | zakończ wypełnianie | Wypełnia zapamiętany kształt wybranym kolorem |
| `pensize(n)` | grubość pisaka | Im większa liczba, tym grubsza linia |
| `bgcolor("nazwa")` | kolor tła | Zmienia kolor całego ekranu |
| `hideturtle()` | ukryj żółwia | Chowa żółwia, żeby nie zasłaniał rysunku |

## 📝 Lekcja krok po kroku

### Krok 1: Kolory pisaka

```python
from turtle import *

pensize(5)       # grubość linii – im większa liczba, tym grubsza

color("red")     # czerwony
forward(100)

color("blue")    # niebieski
forward(100)

color("green")   # zielony
forward(100)

done()
```

> 🎨 Python zna ponad 100 nazw kolorów po angielsku! Oto kilka:
> `"red"`, `"blue"`, `"green"`, `"yellow"`, `"orange"`, `"purple"`, `"pink"`, `"black"`, `"white"`, `"brown"`, `"cyan"`, `"magenta"`, `"gray"`

---

### Krok 2: Wypełnianie kształtów – kolorowe figury

```python
from turtle import *

# Kolorowe wypełnienie
color("orange")        # kolor krawędzi
begin_fill()           # zacznij wypełniać
for i in range(4):
    forward(100)
    right(90)
end_fill()             # skończ wypełniać – figura jest pomarańczowa!

penup()
forward(150)
pendown()

# Zmieńmy też kolor wypełnienia!
fillcolor("yellow")    # kolor środka
pencolor("red")        # kolor krawędzi
begin_fill()
circle(50)
end_fill()

done()
```

> 🧠 `fillcolor()` ustawia kolor środka, `pencolor()` – kolor krawędzi. `color("nazwa")` ustawia oba naraz.

---

### Krok 3: Kolorowe tło

```python
from turtle import *

bgcolor("lightblue")   # tło na jasnoniebieski – jak niebo!
pensize(3)
color("yellow")

begin_fill()
circle(50)             # żółte słońce na niebieskim niebie
end_fill()

done()
```

---

### Krok 4: Tęcza! 🌈

```python
from turtle import *

speed(0)               # maksymalna prędkość rysowania
bgcolor("skyblue")

kolory = ["red", "orange", "yellow", "green", "blue", "purple"]

# Rysuj tęczę – 6 półokręgów, każdy większy od poprzedniego
for i in range(6):
    color(kolory[i])           # weź i-ty kolor z listy
    pensize(20)                # gruby pasek
    penup()
    goto(0, -i * 20)           # przesuń trochę w dół
    pendown()
    setheading(0)              # skieruj żółwia w prawo
    circle(100 + i * 20, 180)  # pół okręgu (180 stopni)

hideturtle()            # schowaj żółwia, żeby nie zasłaniał
done()
```

---

### Krok 5: Kwiat

```python
from turtle import *

speed(0)
bgcolor("lightgreen")

# Funkcja do rysowania płatka
def platek():
    color("pink")
    begin_fill()
    circle(50, 60)     # łuk
    left(120)
    circle(50, 60)
    left(120)
    end_fill()

# Narysuj 6 płatków
for i in range(6):
    platek()
    left(60)  # obróć o 60 stopni dla następnego płatka

# Środek kwiatka
color("yellow")
goto(0, -15)
begin_fill()
circle(20)
end_fill()

hideturtle()
done()
```

> 🌸 Nie przejmuj się, jeśli nie do końca rozumiesz kod kwiatka – to podgląd tego, co będziesz umiał za kilka dni! Na razie uruchom i podziwiaj.

---

## 🎮 Misja dnia: Kolorowy kwiat lub tęcza

Wybierz **jedną** z dwóch misji:

### Opcja A: Tęcza 🌈
Narysuj tęczę. Spróbuj dodać chmurki (białe koła) i słońce.

### Opcja B: Kolorowy kwiat 🌺
Narysuj kwiatek z kolorowymi płatkami. Użyj co najmniej 3 różnych kolorów i wypełnień.

**W obu przypadkach:**
- Użyj `bgcolor()` do kolorowego tła
- Użyj `begin_fill()` i `end_fill()` do wypełnienia
- Użyj `pensize()` do zmiany grubości linii
- Na końcu użyj `hideturtle()` i `done()`

---

## ✅ Sprawdź, czy umiesz

- [ ] Zmienić kolor pisaka: `color("nazwa_koloru")`
- [ ] Wypełnić figurę kolorem: `begin_fill()` ... `end_fill()`
- [ ] Ustawić kolor tła: `bgcolor("nazwa")`
- [ ] Zmienić grubość linii: `pensize(liczba)`
- [ ] Narysować tęczę lub kolorowy kwiat

---

## 💡 Wskazówka dla rodzica

- Kolory to **czysta frajda** – pozwól dziecku eksperymentować z różnymi kombinacjami
- Kod kwiatka może być trudny do zrozumienia – to OK, niech dziecko go uruchomi, zmienia kolory i obserwuje efekty. Zrozumienie przyjdzie później.
- Jeśli tęcza nie wychodzi idealnie – to normalne! Geometria żółwia wymaga wprawy. Liczy się efekt końcowy i dobra zabawa.
- Warto zapisać rysunek jako obrazek (w Thonny: prawy przycisk na oknie turtle → "Save as image").
