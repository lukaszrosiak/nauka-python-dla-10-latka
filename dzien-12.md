# Dzień 12: Zaawansowane rysunki – spirale i drzewo fraktalne 🌳

## 📋 Czego się dzisiaj nauczysz?

Dzisiaj wykorzystasz wszystko, czego się nauczyłeś, do tworzenia **efektownych, geometrycznych rysunków**. Dowiesz się:
- Jak rysować spirale
- Co to jest rekurencja (funkcja, która woła samą siebie!)
- Jak narysować **drzewo fraktalne** – niesamowity efekt!

⏱ **Czas:** około 30–40 minut

---

## 📖 Słowniczek dnia

| Po angielsku | Po polsku | Co to znaczy? |
|---|---|---|
| `%` (modulo) | reszta z dzielenia | Np. `7 % 3 = 1` (7 podzielone na 3 daje resztę 1) |
| `len(lista)` | długość | Zwraca liczbę elementów w liście |
| rekurencja (recursion) | rekurencja | Funkcja, która woła samą siebie – jak lusterko w lusterku |
| `if n <= 0: return` | warunek stopu | Zatrzymuje rekurencję, żeby nie trwała w nieskończoność |
| `backward(dlugosc)` | do tyłu | Żółw cofa się o podaną odległość |

---

## 📝 Lekcja krok po kroku

### Krok 1: Spirala

```python
from turtle import *

speed(0)
bgcolor("black")
pensize(2)

kolory = ["red", "orange", "yellow", "green", "blue", "purple"]

for i in range(100):
    color(kolory[i % 6])     # zmieniaj kolor co 6 kroków
    forward(i * 3)           # im dalej, tym dłuższy krok
    right(91)                # 91° zamiast 90° – i mamy spiralę!

hideturtle()
done()
```

> 🌀 Magia! Zmieniając kąt z 90° na 91°, zamiast kwadratu dostajesz spiralę!

---

### Krok 2: Wielokolorowa spirala kwadratowa

```python
from turtle import *

speed(0)
bgcolor("black")

kolory = ["red", "gold", "blue", "green", "purple", "orange"]

for i in range(150):
    color(kolory[i % len(kolory)])
    forward(i)
    right(89)              # prawie 90°, ale nie do końca!

hideturtle()
done()
```

> 💡 `i % len(kolory)` – reszta z dzielenia, dzięki temu kolory się zapętlają!

---

### Krok 3: Rekurencja – funkcja woła samą siebie! 🔁

Rekurencja to trochę jak lusterko naprzeciwko lusterka – odbicie w odbiciu w odbiciu...

```python
def odliczanie(n):
    if n <= 0:
        print("START! 🚀")
        return
    print(n, "...")
    odliczanie(n - 1)      # funkcja woła SAMĄ SIEBIE!

odliczanie(5)
```

**Wynik:**
```
5 ...
4 ...
3 ...
2 ...
1 ...
START! 🚀
```

> ⚠️ Rekurencja może być trudna! Na razie wystarczy, że wiesz: funkcja może wołać samą siebie, żeby powtarzać coś w coraz mniejszej skali.

---

### Krok 4: Drzewo fraktalne 🌳

```python
from turtle import *

speed(0)
bgcolor("skyblue")
left(90)             # skieruj żółwia w górę
pensize(2)
color("brown")

def drzewo(dlugosc):
    if dlugosc < 5:              # warunek stopu – rysuj liść
        color("green")
        dot(10)
        color("brown")
        return
    
    pensize(dlugosc / 10)
    forward(dlugosc)
    
    left(30)                     # lewa gałąź
    drzewo(dlugosc * 0.7)        # krótsza gałąź
    
    right(60)                    # prawa gałąź
    drzewo(dlugosc * 0.7)        # krótsza gałąź
    
    left(30)                     # wróć do środka
    backward(dlugosc)            # cofnij się

# Narysuj drzewo!
penup()
goto(0, -200)
pendown()
drzewo(100)

hideturtle()
done()
```

> 🌳 Niesamowite, prawda? 15 linijek kodu tworzy realistyczne drzewo!

---

### Krok 5: Eksperymentuj z drzewem!

Spróbuj zmienić parametry i zobacz, co się stanie:

| Parametr | Co zmienia | Przykłady |
|----------|-----------|-----------|
| `kolor` | Kolor pnia | `"brown"`, `"darkgreen"` |
| `left(30)` | Kąt lewej gałęzi | `15`, `45`, `90` |
| `dlugosc * 0.7` | O ile krótsza następna gałąź | `0.5`, `0.8`, `0.9` |
| `dlugosc < 5` | Kiedy przestać | `10`, `3`, `1` |

---

## 🎮 Misja dnia: Magiczne drzewo

Stwórz własną wersję drzewa fraktalnego z przynajmniej **dwoma** z poniższych ulepszeń:

### Pomysły na ulepszenia:

- 🍂 **Jesienne drzewo** – zmień kolory liści na pomarańczowe, czerwone i żółte
- 🌸 **Kwitnące drzewo** – zamiast liści rysuj małe kółka-kwiatki
- ❄️ **Zimowe drzewo** – białe tło, biały pień, płatki śniegu
- 🌲 **Las** – narysuj 3 drzewa obok siebie
- 🎄 **Choinka** – trójkątne warstwy (bez rekurencji, za pomocą pętli)

### Prostsza alternatywa: Kolorowe spirale

Jeśli rekurencja jest za trudna, stwórz własną galerię spiral:
- Spirala tęczowa
- Spirala z losowymi kolorami
- Dwie spirale nachodzące na siebie

---

## ✅ Sprawdź, czy umiesz

- [ ] Narysować spiralę zmieniając kąt o 1 stopień
- [ ] Użyć `i % n` do zapętlania kolorów
- [ ] Zrozumieć (ogólnie) co to jest rekurencja
- [ ] Uruchomić i zmodyfikować drzewo fraktalne

---

## 💡 Wskazówka dla rodzica

- Rekurencja to zaawansowany koncept – **nie oczekuj pełnego zrozumienia**. Dla 10-latka wystarczy: "funkcja rysuje gałąź, a potem woła siebie samą, żeby narysować mniejsze gałęzie"
- Drzewo fraktalne to efekt **WOW** – koniecznie pokażcie je reszcie rodziny!
- Zachęć dziecko do eksperymentowania z parametrami: "A co będzie, jak zmienimy kąt na 45 stopni?" – nauka przez zabawę.
