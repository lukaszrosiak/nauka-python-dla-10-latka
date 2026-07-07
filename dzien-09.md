# Dzień 9: `if-elif-else` i losowość – komputer wybiera! 🎲

## 📋 Czego się dzisiaj nauczysz?

Wczoraj używałeś `if`. Dzisiaj poznasz jego kuzynów:
- `elif` – "w przeciwnym razie, jeśli..."
- `else` – "w przeciwnym razie..."
- Moduł `random` – losowość w programie!
- Stworzysz grę **Kamień-Papier-Nożyce**!

⏱ **Czas:** około 30–40 minut

---

## 📖 Słowniczek dnia

| Po angielsku | Po polsku | Co to znaczy? |
|---|---|---|
| `elif` | w przeciwnym razie, jeśli | Sprawdza kolejny warunek, gdy poprzedni `if` był fałszywy |
| `else` | w przeciwnym razie | Wykonuje się, gdy żaden `if` ani `elif` nie był prawdziwy |
| `import random` | zaimportuj losowość | Włącza moduł do losowania |
| `random.randint(a, b)` | losowa liczba całkowita | Losuje liczbę od a do b (włącznie), np. `randint(1,10)` |
| `random.choice(lista)` | losowy wybór | Wybiera losowy element z listy |
| `random.shuffle(lista)` | przetasuj | Losowo zmienia kolejność elementów listy |

---

## 📝 Lekcja krok po kroku

### Krok 1: `if-elif-else` – drzewo decyzyjne

```python
ocena = int(input("Jaką ocenę dostałeś? (1-6): "))

if ocena == 6:
    print("🌟 Celujący! Jesteś geniuszem!")
elif ocena == 5:
    print("👍 Bardzo dobry! Świetna robota!")
elif ocena == 4:
    print("🙂 Dobry! Może być!")
elif ocena == 3:
    print("😐 Dostateczny. Dasz radę lepiej!")
elif ocena == 2:
    print("😟 Dopuszczający. Trzeba popracować.")
elif ocena == 1:
    print("😢 Niedostateczny. Następnym razem będzie lepiej!")
else:
    print("🤔 Nie znam takiej oceny! Podaj liczbę od 1 do 6.")
```

> 🧠 **Jak to działa:**
> - Sprawdza `if` (pierwszy warunek)
> - Jeśli nie pasuje → sprawdza `elif` (kolejny warunek)
> - Jeśli żaden `elif` nie pasuje → wykonuje `else` (to co na końcu)
> - **Tylko jedna** z tych gałęzi się wykona!

---

### Krok 2: Moduł `random` – losowość!

Python potrafi losować! Na górze pliku dodaj `import random`:

```python
import random

# Losowa liczba od 1 do 10
szczesliwa_liczba = random.randint(1, 10)
print("Twoja szczęśliwa liczba to:", szczesliwa_liczba)

# Losowa liczba od 1 do 100
procent = random.randint(1, 100)
print("Masz", procent, "% szans na wygraną!")

# Losowy wybór z listy
owoce = ["jabłko", "banan", "gruszka", "kiwi"]
losowy_owoc = random.choice(owoce)
print("Dzisiaj zjem:", losowy_owoc)
```

> 🎲 `random.randint(a, b)` – losuje liczbę całkowitą od `a` do `b` (włącznie!)
> `random.choice(lista)` – wybiera losowy element z listy

---

### Krok 3: Losowe rysowanie kształtów

```python
from turtle import *
import random

speed(0)
bgcolor("black")

kolory = ["red", "yellow", "green", "blue", "purple", "orange", "cyan", "pink"]

for i in range(20):
    x = random.randint(-300, 300)   # losowa pozycja X
    y = random.randint(-300, 300)   # losowa pozycja Y
    kolor = random.choice(kolory)   # losowy kolor
    rozmiar = random.randint(10, 80) # losowy rozmiar
    
    penup()
    goto(x, y)
    pendown()
    color(kolor)
    
    # Losowy kształt: kwadrat lub koło
    if random.randint(1, 2) == 1:
        begin_fill()
        for j in range(4):
            forward(rozmiar)
            right(90)
        end_fill()
    else:
        begin_fill()
        circle(rozmiar)
        end_fill()

hideturtle()
done()
```

> 🎨 Za każdym uruchomieniem – inny obrazek!

---

### Krok 4: Gra "Kamień, Papier, Nożyce" ✂️

```python
import random

print("=== KAMIEŃ, PAPIER, NOŻYCE ===")
print("Zasady: kamień > nożyce, nożyce > papier, papier > kamień")

gracz = input("Wybierz: kamień / papier / nożyce: ")
komputer = random.choice(["kamień", "papier", "nożyce"])
print("Komputer wybrał:", komputer)

# Sprawdzamy kto wygrał
if gracz == komputer:
    print("🤝 Remis!")
elif gracz == "kamień" and komputer == "nożyce":
    print("🎉 Wygrałeś! Kamień tępi nożyce.")
elif gracz == "papier" and komputer == "kamień":
    print("🎉 Wygrałeś! Papier owija kamień.")
elif gracz == "nożyce" and komputer == "papier":
    print("🎉 Wygrałeś! Nożyce tną papier.")
elif komputer == "kamień" and gracz == "nożyce":
    print("😢 Przegrałeś. Kamień tępi nożyce.")
elif komputer == "papier" and gracz == "kamień":
    print("😢 Przegrałeś. Papier owija kamień.")
elif komputer == "nożyce" and gracz == "papier":
    print("😢 Przegrałeś. Nożyce tną papier.")
else:
    print("🤔 Nie rozpoznaję Twojego wyboru. Wpisz: kamień, papier lub nożyce.")
```

---

## 🎮 Misja dnia: Ulepszone Kamień-Papier-Nożyce

Ulepsz grę z Kroku 4. Dodaj przynajmniej **dwie** z poniższych rzeczy:

1. 🏆 **Licznik punktów** – gra toczy się do 3 wygranych
2. 🔄 **Pytanie "Gramy jeszcze raz?"** – po każdej rundzie
3. 🦎 **Czwarty wybór:** jaszczurka i Spock (jak w "Big Bang Theory"!)
4. 🎨 **Rysunek wyniku w Turtle** – np. narysuj kamień (szare koło), papier (biały prostokąt) albo nożyce (skrzyżowane linie)

---

## ✅ Sprawdź, czy umiesz

- [ ] Użyć `if-elif-else` do sprawdzania wielu warunków
- [ ] Wylosować liczbę: `random.randint(a, b)`
- [ ] Wylosować element z listy: `random.choice(lista)`
- [ ] Połączyć losowość z rysowaniem w Turtle
- [ ] Napisać grę "Kamień-Papier-Nożyce"

---

## 💡 Wskazówka dla rodzica

- `elif` oszczędza pisania – zamiast 3 osobnych `if`, które się sprawdzają po kolei, mamy jedno drzewko decyzyjne
- Gra w Kamień-Papier-Nożyce to klasyk – zagrajcie kilka rund na żywo przed kodowaniem, żeby dziecko zrozumiało logikę
- Jeśli dziecko chce dodać jaszczurkę i Spocka – zasady są na Wikipedii. To świetne wyzwanie na `elif`!
