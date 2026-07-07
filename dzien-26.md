# Dzień 26: Punktacja, życia i dźwięki – polerowanie gier 🔊

## 📋 Czego się dzisiaj nauczysz?

Dzisiaj sprawisz, że Twoje gry będą wyglądać i brzmieć **profesjonalnie**! Dowiesz się:
- Jak dodać system żyć i ekran "Game Over"
- Jak tworzyć tablice wyników i rankingi
- Jak dodać efekty dźwiękowe (proste)
- Jak zapisywać najlepszy wynik do pliku

⏱ **Czas:** około 30–40 minut

---

## 📖 Słowniczek dnia

| Po angielsku | Po polsku | Co to znaczy? |
|---|---|---|
| `open("plik.txt", "w")` | otwórz do zapisu | Otwiera plik, żeby coś do niego zapisać (`"w"` = write) |
| `open("plik.txt", "r")` | otwórz do odczytu | Otwiera plik, żeby coś z niego przeczytać (`"r"` = read) |
| `.write(tekst)` | zapisz | Zapisuje tekst do pliku |
| `.read()` | czytaj | Odczytuje zawartość pliku |
| `os.path.exists(nazwa)` | czy plik istnieje | Sprawdza, czy plik już jest na dysku |
| `time.time()` | aktualny czas | Zwraca liczbę sekund od 1 stycznia 1970 – użyj do mierzenia czasu gry |
| `winsound.Beep(f, t)` | dźwięk | (Tylko Windows) Odtwarza dźwięk o częstotliwości f Hz przez t milisekund |
| `print("\a")` | dźwięk systemowy | Odtwarza standardowy dźwięk "bell" (działa na wszystkich systemach) |

## 📝 Lekcja krok po kroku

### Krok 1: System żyć ❤️

```python
zycia = 3

def pokaz_zycia():
    """Rysuje serduszka na górze ekranu"""
    # (załóżmy, że mamy Turtle'a o nazwie 'ekran')
    ekran.clear()
    ekran.goto(-200, 260)
    ekran.write("❤️" * zycia, font=("Arial", 20, "normal"))

# Przy stracie życia:
zycia = zycia - 1
pokaz_zycia()

if zycia == 0:
    gra_dziala = False  # albo break w pętli
```

---

### Krok 2: Ekran Game Over

```python
def ekran_koncowy(wynik, najlepszy_wynik):
    """Wyświetla ładny ekran końca gry"""
    clear()
    bgcolor("black")
    
    penup()
    
    # Napis "GAME OVER"
    goto(0, 80)
    color("red")
    write("GAME OVER", align="center", font=("Courier", 40, "bold"))
    
    # Wynik
    goto(0, 20)
    color("white")
    write(f"Twój wynik: {wynik}", align="center", font=("Arial", 20, "bold"))
    
    # Najlepszy wynik
    goto(0, -30)
    color("gold")
    write(f"Najlepszy wynik: {najlepszy_wynik}", align="center", font=("Arial", 16, "normal"))
    
    # Restart
    goto(0, -100)
    color("gray")
    write("Naciśnij R, aby zagrać ponownie", align="center", font=("Arial", 14, "normal"))
    
    # Gwiazdki w tle
    for i in range(20):
        x = random.randint(-380, 380)
        y = random.randint(-280, 280)
        goto(x, y)
        color(random.choice(["gray", "darkgray", "white"]))
        dot(random.randint(1, 4))
    
    hideturtle()
```

---

### Krok 3: Zapisywanie najlepszego wyniku do pliku 💾

```python
import os

NAZWA_PLIKU = "najlepszy_wynik.txt"

def wczytaj_najlepszy_wynik():
    """Wczytuje najlepszy wynik z pliku (lub zwraca 0)"""
    if os.path.exists(NAZWA_PLIKU):
        with open(NAZWA_PLIKU, "r") as plik:
            return int(plik.read())
    return 0

def zapisz_najlepszy_wynik(wynik):
    """Zapisuje wynik do pliku, jeśli jest lepszy"""
    stary = wczytaj_najlepszy_wynik()
    if wynik > stary:
        with open(NAZWA_PLIKU, "w") as plik:
            plik.write(str(wynik))
        return True   # nowy rekord!
    return False

# Użycie na końcu gry:
wynik_gracza = 150
czy_rekord = zapisz_najlepszy_wynik(wynik_gracza)
if czy_rekord:
    print("🎉 NOWY REKORD!")
```

---

### Krok 4: Efekty dźwiękowe 🔊

**Dla Windows:**
```python
import winsound

# Krótki dźwięk (częstotliwość, czas w ms)
winsound.Beep(440, 100)   # dźwięk A4 przez 100ms
winsound.Beep(880, 200)   # wyższy dźwięk

# Przykład: dźwięk przy zdobyciu punktu
def dzwiek_punkt():
    winsound.Beep(660, 80)

# Dźwięk końca gry
def dzwiek_game_over():
    winsound.Beep(220, 300)
    winsound.Beep(165, 300)
    winsound.Beep(130, 500)
```

**Dla wszystkich systemów (przez print):**
```python
# Jeśli winsound nie działa, można użyć print + kod ASCII:
print("\a")   # dźwięk systemowy (bell) – działa na wielu systemach
```

---

### Krok 5: Licznik czasu ⏱️

```python
import time

czas_startu = time.time()

# ... w pętli gry:
aktualny_czas = int(time.time() - czas_startu)
# Wyświetl czas na ekranie
ekran.goto(200, 260)
ekran.write(f"Czas: {aktualny_czas}s", font=("Arial", 14, "normal"))

# Na końcu gry:
calkowity_czas = int(time.time() - czas_startu)
print(f"Twój czas: {calkowity_czas} sekund")
```

---

## 🎮 Misja dnia: Profesjonalne wykończenie

Wybierz **jedną** ze swoich gier (Snake, Pong, Łapacz, albo inną) i dodaj do niej:

### Pakiet podstawowy (zrób wszystkie 3):
- ❤️ **System żyć** (3 życia, wyświetlane na ekranie)
- 🏁 **Ekran Game Over** z wynikiem
- 🔄 **Opcja restartu** (klawisz R)

### Pakiet rozszerzony (zrób minimum 2):
- 💾 **Zapisywanie najlepszego wyniku** do pliku
- ⏱️ **Licznik czasu** (ile sekund trwała gra)
- 🔊 **Efekty dźwiękowe** (punkt, kolizja, game over)
- 🏆 **Ekran "Nowy Rekord!"** z animacją

---

## 📋 Przykładowa lista kontrolna dla twojej gry

Po dzisiejszych ulepszeniach Twoja gra powinna mieć:

- [ ] Ekran startowy / tytułowy
- [ ] Instrukcję sterowania
- [ ] System żyć (widoczny na ekranie)
- [ ] Wyświetlany wynik na bieżąco
- [ ] Ekran Game Over z podsumowaniem
- [ ] Najlepszy wynik zapisany w pliku
- [ ] Opcję restartu
- [ ] (opcjonalnie) Dźwięki

---

## ✅ Sprawdź, czy umiesz

- [ ] Wyświetlić liczbę żyć na ekranie gry
- [ ] Stworzyć ekran końca gry
- [ ] Zapisać wynik do pliku: `open("plik.txt", "w")`
- [ ] Wczytać wynik z pliku: `open("plik.txt", "r")`
- [ ] Użyć `winsound.Beep()` (Windows) lub `print("\a")`
- [ ] Zmierzyć czas gry: `time.time()`

---

## 💡 Wskazówka dla rodzica

- **Dźwięki to ogromna frajda** – nawet proste `Beep()` sprawia, że gra nagle staje się "prawdziwa"
- Zapisywanie do pliku to pierwszy krok do **trwałych danych** – wytłumacz, że dane nie znikają po wyłączeniu programu
- Jeśli `winsound` nie działa (Linux/Mac), użyj `print("\a")` – to systemowy dźwięk "bell". Na Linux można też użyć `os.system("paplay /usr/share/sounds/freedesktop/stereo/complete.oga")` jeśli jest PulseAudio.
