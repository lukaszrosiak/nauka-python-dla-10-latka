# Dzień 10: Pętla `while` – powtarzaj, dopóki... 🔄

## 📋 Czego się dzisiaj nauczysz?

Znasz już pętlę `for`, która powtarza określoną liczbę razy. Dzisiaj poznasz pętlę `while`, która powtarza **dopóki warunek jest spełniony**!

Dowiesz się:
- Jak działa pętla `while`
- Jaka jest różnica między `for` a `while`
- Jak uniknąć **nieskończonej pętli** (pułapki!)
- Stworzysz grę: żółw uciekający przed granicą ekranu!

⏱ **Czas:** około 30–40 minut

---

## 📖 Słowniczek dnia

| Po angielsku | Po polsku | Co to znaczy? |
|---|---|---|
| `while` | dopóki | Powtarza kod DOPÓKI warunek jest spełniony |
| `while True` | dopóki prawda | Nieskończona pętla – trzeba ją zatrzymać `break` lub STOP w Thonny |
| `import time` | zaimportuj czas | Moduł do operacji na czasie |
| `time.sleep(sekundy)` | uśpij / czekaj | Zatrzymuje program na podaną liczbę sekund |
| `break` | przerwij | Natychmiast kończy pętlę |
| `onkey(funkcja, "klawisz")` | na klawisz | Podłącza klawisz do funkcji |
| `listen()` | nasłuchuj | Włącza nasłuchiwanie klawiszy |
| `shape("nazwa")` | kształt | Zmienia wygląd żółwia, np. `shape("turtle")` |

---

## 📝 Lekcja krok po kroku

### Krok 1: `while` – "dopóki..."

```python
licznik = 1

while licznik <= 5:
    print("Licznik:", licznik)
    licznik = licznik + 1    # zwiększ licznik!

print("Koniec! Licznik doszedł do", licznik)
```

> 🧠 **Jak to działa:** `while licznik <= 5:` znaczy "dopóki licznik jest ≤ 5, wykonuj to pod spodem". Bez zwiększania licznika pętla NIGDY by się nie skończyła!

---

### Krok 2: `while` vs `for` – co wybrać?

```python
# for – gdy wiesz ILE razy powtórzyć
for i in range(5):
    print("Wiem, że to zrobię 5 razy:", i)

# while – gdy NIE wiesz ile razy, tylko DO KIEDY
import random
liczba = 0
proby = 0

while liczba != 6:          # dopóki NIE wylosujemy 6
    liczba = random.randint(1, 6)
    proby = proby + 1
    print("Próba", proby, "– wylosowano:", liczba)

print("🎲 Udało się w", proby, "próbie!")
```

> `while` jest idealne, gdy **nie wiesz z góry**, ile razy trzeba będzie powtórzyć!

---

### Krok 3: ⚠️ Uwaga na nieskończoną pętlę!

**NIGDY nie uruchamiaj tego (to pułapka!):**
```python
# ❌ NIE RÓB TEGO! ❌
licznik = 1
while licznik > 0:
    print("To się nigdy nie skończy!!!")
    # Brakuje licznik = licznik - 1 !
```

> Jeśli przypadkiem utkniesz w nieskończonej pętli – kliknij **STOP** (czerwony przycisk) w Thonny!

---

### Krok 4: Rysowanie z `while` – aż do krawędzi

```python
from turtle import *

speed(5)
pensize(3)

x = 0
while x < 300:        # dopóki nie dojdziemy do prawej krawędzi
    goto(x, 0)
    x = x + 10        # przesuń w prawo

# Teraz wracamy
while x > -300:       # dopóki nie dojdziemy do lewej krawędzi
    goto(x, 0)
    x = x - 10        # przesuń w lewo

done()
```

---

### Krok 5: Gra "Uciekający żółw" 🐢💨

```python
from turtle import *
import random

speed(0)
bgcolor("lightgreen")

# Narysuj granicę boiska
penup()
goto(-250, -200)
pendown()
pensize(3)
color("red")
for i in range(2):
    forward(500)
    left(90)
    forward(400)
    left(90)

# Stwórz żółwia-gracza
penup()
goto(0, 0)
color("blue")
shape("turtle")        # zmień kształt na żółwia!
pensize(1)

# Gra: steruj strzałkami (na razie tylko jedna oś)
print("Gra: użyj klawiszy W (góra) i S (dół)")

def w_gore():
    setheading(90)
    forward(20)

def w_dol():
    setheading(270)
    forward(20)

# Podłącz klawisze
onkey(w_gore, "w")
onkey(w_dol, "s")
listen()               # nasłuchuj klawiszy

# Pętla gry
zycia = 3
while zycia > 0:
    # Losowo przesuń żółwia
    setheading(random.randint(0, 360))
    forward(30)
    
    # Sprawdź, czy nie wyszedł za granicę
    x, y = pos()
    if x < -230 or x > 230 or y < -180 or y > 180:
        zycia = zycia - 1
        print("💥 Uderzyłeś w ścianę! Życia:", zycia)
        goto(0, 0)    # wróć na środek

print("Koniec gry! Twój wynik: przeżyłeś kilka rund.")
done()
```

> ⚠️ Ta gra może być trochę trudna do zrozumienia za pierwszym razem. Nie przejmuj się – będziemy wracać do eventów i sterowania za kilka dni!

---

## 🎮 Misja dnia: Uciekający żółw

Uruchom grę z Kroku 5 i spróbuj ją ulepszyć:

1. 🎯 Dodaj punkty – co rundę gracz dostaje +10 punktów za przeżycie
2. 🏃 Zmień prędkość – im więcej rund, tym szybciej żółw się porusza
3. 🎨 Dodaj przeszkody (kwadraty) na planszy – jeśli żółw w nie wjedzie, traci życie

Alternatywnie (jeśli gra z klawiszami jest za trudna):

**Stwórz licznik odliczający:**
```python
import time

sekundy = 10
while sekundy > 0:
    print("⏰", sekundy, "...")
    time.sleep(1)     # czekaj 1 sekundę
    sekundy = sekundy - 1

print("🚀 START!")
```

---

## ✅ Sprawdź, czy umiesz

- [ ] Użyć pętli `while` z warunkiem
- [ ] Zwiększać zmienną w pętli: `licznik = licznik + 1`
- [ ] Wyjaśnić różnicę między `for` a `while`
- [ ] Zatrzymać nieskończoną pętlę (czerwony STOP)
- [ ] Użyć `while` w rysowaniu Turtle

---

## 💡 Wskazówka dla rodzica

- **Nieskończona pętla zdarza się każdemu.** Przećwiczcie zatrzymywanie programu (czerwony STOP w Thonny), żeby dziecko nie panikowało.
- Gra z klawiszami może być zaawansowana – jeśli jest za trudna, wróćcie do prostszych przykładów z `while`.
- `while` jest często używane w grach – "dopóki gracz ma życia, graj dalej". To intuicyjne!
