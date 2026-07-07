# Dzień 13: Interaktywny rysownik – sterowanie klawiszami! 🎮

## 📋 Czego się dzisiaj nauczysz?

Dzisiaj stworzysz program, który reaguje **na żywo** na klawisze! Dowiesz się:
- Jak podłączyć klawisze: `onkey()`, `listen()`
- Jak obsłużyć strzałki
- Jak stworzyć interaktywny program do rysowania
- Żółw będzie słuchał Twoich komend w czasie rzeczywistym!

⏱ **Czas:** około 30–40 minut

---

## 📖 Słowniczek dnia

| Po angielsku | Po polsku | Co to znaczy? |
|---|---|---|
| `onkey(funkcja, "klawisz")` | na klawisz | Wywołuje funkcję po naciśnięciu klawisza |
| `onkeypress(funkcja, "klawisz")` | przy wciśnięciu | Reaguje gdy klawisz JEST wciśnięty (do płynnego ruchu) |
| `onkeyrelease(funkcja, "klawisz")` | przy puszczeniu | Reaguje gdy klawisz został puszczony |
| `listen()` | nasłuchuj | Włącza nasłuchiwanie klawiatury |
| `global` | globalny | Mówi: "użyj zmiennej spoza funkcji, nie twórz nowej" |
| `title("tekst")` | tytuł | Ustawia tytuł okna Turtle |

---

## 📝 Lekcja krok po kroku

### Krok 1: Pierwsze sterowanie – jedna funkcja, jeden klawisz

```python
from turtle import *

speed(0)
pensize(3)

def do_przodu():
    forward(20)

# Podłącz klawisz "w" (albo strzałkę w górę)
onkey(do_przodu, "w")      # po naciśnięciu "w" – idź do przodu
onkey(do_przodu, "Up")     # strzałka w górę też działa!
listen()                    # zacznij nasłuchiwać

done()
```

> 🎮 Naciskaj "w" – żółw idzie do przodu! Naciskaj strzałkę w górę – też idzie!

---

### Krok 2: Pełne sterowanie – wszystkie kierunki

```python
from turtle import *

speed(0)
pensize(3)

def w_gore():
    setheading(90)     # skieruj w górę
    forward(20)

def w_dol():
    setheading(270)    # skieruj w dół
    forward(20)

def w_lewo():
    setheading(180)    # skieruj w lewo
    forward(20)

def w_prawo():
    setheading(0)      # skieruj w prawo
    forward(20)

def podnies_pisak():
    penup()

def opusc_pisak():
    pendown()

def zmien_kolor():
    color("red")

def wyczysc():
    clear()

# Podłącz klawisze
onkey(w_gore, "Up")
onkey(w_dol, "Down")
onkey(w_lewo, "Left")
onkey(w_prawo, "Right")
onkey(podnies_pisak, "u")     # "u" jak up (podnieś)
onkey(opusc_pisak, "d")       # "d" jak down (opuść)
onkey(zmien_kolor, "c")       # "c" jak color
onkey(wyczysc, "space")       # spacja – wyczyść ekran

listen()
done()
```

---

### Krok 3: Zmiana grubości pisaka

Dodajmy klawisze `+` i `-` do zmiany grubości:

```python
from turtle import *

speed(0)
aktualna_grubosc = 3
pensize(aktualna_grubosc)

def grubszy():
    global aktualna_grubosc
    aktualna_grubosc = aktualna_grubosc + 1
    pensize(aktualna_grubosc)
    print("Grubość pisaka:", aktualna_grubosc)

def cienszy():
    global aktualna_grubosc
    if aktualna_grubosc > 1:
        aktualna_grubosc = aktualna_grubosc - 1
        pensize(aktualna_grubosc)
        print("Grubość pisaka:", aktualna_grubosc)

# ... (do tego funkcje kierunkowe z Kroku 2)

onkey(grubszy, "plus")        # klawisz "+"
onkey(cienszy, "minus")       # klawisz "-"

listen()
done()
```

> ⚠️ `global` mówi Pythonowi: "użyj zmiennej, która jest NA ZEWNĄTRZ funkcji". Bez tego Python myśli, że tworzysz nową zmienną wewnątrz funkcji.

---

### Krok 4: Pełny interaktywny rysownik 🎨

```python
from turtle import *

speed(0)
bgcolor("lightgray")
title("MÓJ RYSOWNIK – steruj strzałkami!")
pensize(3)

# Zmienne stanu
grubosc = 3
kolor_index = 0
kolory = ["black", "red", "blue", "green", "orange", "purple", "pink", "brown"]

# === KIERUNKI ===
def w_gore():
    setheading(90)
    forward(20)

def w_dol():
    setheading(270)
    forward(20)

def w_lewo():
    setheading(180)
    forward(20)

def w_prawo():
    setheading(0)
    forward(20)

# === PISAK ===
def pioro_gora():
    penup()

def pioro_dol():
    pendown()

# === KOLOR ===
def nastepny_kolor():
    global kolor_index
    kolor_index = (kolor_index + 1) % len(kolory)
    color(kolory[kolor_index])
    print("🎨 Kolor:", kolory[kolor_index])

# === GRUBOŚĆ ===
def grubszy():
    global grubosc
    grubosc = grubosc + 1
    pensize(grubosc)

def cienszy():
    global grubosc
    if grubosc > 1:
        grubosc = grubosc - 1
        pensize(grubosc)

# === INNE ===
def wyczysc_ekran():
    clear()
    print("🧹 Ekran wyczyszczony!")

def cofnij():
    backward(20)

# === PODŁĄCZENIE KLAWISZY ===
onkey(w_gore, "Up")
onkey(w_dol, "Down")
onkey(w_lewo, "Left")
onkey(w_prawo, "Right")
onkey(pioro_gora, "u")
onkey(pioro_dol, "d")
onkey(nastepny_kolor, "c")
onkey(grubszy, "plus")
onkey(cienszy, "minus")
onkey(wyczysc_ekran, "space")
onkey(cofnij, "BackSpace")

# Instrukcja
print("=" * 40)
print("🎨 TWÓJ INTERAKTYWNY RYSOWNIK 🎨")
print("  Strzałki – rysuj")
print("  U – podnieś pisak")
print("  D – opuść pisak")
print("  C – zmień kolor")
print("  + / – – zmień grubość")
print("  Spacja – wyczyść ekran")
print("  Backspace – cofnij")
print("=" * 40)

listen()
done()
```

---

## 🎮 Misja dnia: Swój własny program interaktywny

Uruchom rysownik z Kroku 4 i dodaj do niego przynajmniej **dwa** nowe ulepszenia:

### Pomysły:

- 🟡 **Stempel** – klawisz "s" stawia kropkę (albo stempel żółwia) w aktualnym miejscu
- 🔲 **Rysowanie kształtu** – klawisz "k" rysuje kwadrat, "t" rysuje trójkąt
- 🌈 **Tęczowy tryb** – klawisz "r" włącza automatyczne zmienianie kolorów co krok
- 📷 **Zapisz rysunek** – funkcja zapisująca ekran do pliku PNG
- 🏠 **Wróć do domu** – klawisz "h" przenosi żółwia na środek ekranu

---

## ✅ Sprawdź, czy umiesz

- [ ] Podłączyć klawisz do funkcji: `onkey(funkcja, "klawisz")`
- [ ] Użyć `listen()` żeby nasłuchiwać
- [ ] Sterować żółwiem za pomocą strzałek
- [ ] Użyć `global` wewnątrz funkcji
- [ ] Stworzyć interaktywny program rysunkowy

---

## 💡 Wskazówka dla rodzica

- To **bardzo satysfakcjonujący dzień** – dziecko tworzy program, który samemu może używać do rysowania!
- `global` to trudny koncept – wystarczy wytłumaczyć: "bez `global` funkcja myśli, że zmienna jest tylko jej; z `global` – wie, że chodzi o zmienną z zewnątrz"
- Niech dziecko **narysuje coś** swoim rysownikiem i pokaże – to buduje dumę z własnego programu.
