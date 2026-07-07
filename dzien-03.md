# Dzień 3: Wprowadzenie do Turtle – zaczynamy rysować! 🐢

## 📋 Czego się dzisiaj nauczysz?

Dzisiaj poznasz **żółwia** – nie prawdziwego, tylko takiego w Pythonie, który rysuje! Moduł `turtle` pozwala rysować kształty na ekranie. Dowiesz się:
- Jak zaimportować moduł Turtle
- Jak poruszać żółwiem: `forward()`, `right()`, `left()`
- Jak podnieść i opuścić pisak: `penup()`, `pendown()`
- Narysujesz kwadrat i trójkąt!

⏱ **Czas:** około 30–40 minut

---

## 🔧 Zanim zaczniesz

Uruchom Thonny i otwórz nowy plik.

---

## 📖 Słowniczek dnia

| Po angielsku | Po polsku | Co to znaczy? |
|---|---|---|
| `from turtle import *` | zaimportuj wszystko z żółwia | Włącza moduł Turtle – dzięki temu możesz rysować |
| `forward(długość)` | do przodu | Żółw idzie do przodu o podaną liczbę pikseli |
| `backward(długość)` | do tyłu | Żółw idzie do tyłu |
| `right(kąt)` | w prawo | Żółw obraca się w prawo o podany kąt (w stopniach) |
| `left(kąt)` | w lewo | Żółw obraca się w lewo o podany kąt |
| `penup()` | podnieś pisak | Żółw przestaje rysować – możesz go przenieść bez zostawiania śladu |
| `pendown()` | opuść pisak | Żółw znowu rysuje |
| `done()` | koniec / gotowe | Mówi Pythonowi: "zostań w oknie, nie zamykaj go" |

## 📝 Lekcja krok po kroku

### Krok 1: Przywołanie żółwia

Wpisz i uruchom:

```python
from turtle import *

forward(100)
```

> 🖼️ Powinno otworzyć się nowe okno, a w nim żółw (mała strzałka), który narysował linię długości 100 pikseli!

Jeśli okno zniknęło od razu, dodaj na końcu:

```python
done()
```

To powie programowi: "zostań otwarty, nie zamykaj się".

---

### Krok 2: Podstawowe komendy żółwia

```python
from turtle import *

forward(100)   # idź do przodu o 100 pikseli
right(90)      # obróć się w prawo o 90 stopni
forward(100)   # znowu do przodu
left(90)       # obróć się w lewo o 90 stopni
forward(100)

done()
```

> 🧠 **Ściągawka komend żółwia:**
> - `forward(długość)` lub `fd(długość)` – idź do przodu
> - `backward(długość)` lub `bk(długość)` – idź do tyłu
> - `right(kąt)` lub `rt(kąt)` – obróć w prawo
> - `left(kąt)` lub `lt(kąt)` – obróć w lewo

---

### Krok 3: Podnoszenie pisaka – `penup()` i `pendown()`

Czasami chcesz, żeby żółw się przemieścił, ale **bez rysowania**. To jak podniesienie długopisu z kartki.

```python
from turtle import *

forward(100)
penup()        # podnieś pisak – teraz nie rysuje!
forward(50)    # żółw idzie, ale nie zostawia śladu
pendown()      # opuść pisak – znowu rysuje
forward(100)

done()
```

---

### Krok 4: Rysujemy kwadrat

```python
from turtle import *

forward(100)
right(90)
forward(100)
right(90)
forward(100)
right(90)
forward(100)

done()
```

> 🏆 Udało się! Narysowałeś kwadrat! Zauważ, że powtarzasz te same dwie linijki 4 razy. Jutro dowiesz się, jak to uprościć!

---

### Krok 5: Rysujemy trójkąt

```python
from turtle import *

# Trójkąt – 3 boki, kąt 120 stopni
forward(100)
left(120)
forward(100)
left(120)
forward(100)

done()
```

> 💡 **Ciekawostka:** Żółw musi obrócić się o 120°, żeby narysować trójkąt równoboczny. Dlaczego? Bo pełne koło ma 360°, a 360° / 3 = 120°.

---

## 🎮 Misja dnia: Domek i drzewo

Narysuj obrazek składający się z:

1. **Kwadratu** – to będzie dom (ściany)
2. **Trójkąta** na górze kwadratu – to dach
3. Opcjonalnie: **kreska** obok – pień drzewa

> 💡 **Podpowiedzi:**
> - Użyj `penup()` i `pendown()` żeby przeskoczyć w odpowiednie miejsce
> - Żeby dach był nad domem, po narysowaniu kwadratu podnieś pisak, obróć żółwia i przejdź do góry
> - Eksperymentuj z kątami i długościami!

---

## ✅ Sprawdź, czy umiesz

- [ ] Zaimportować Turtle: `from turtle import *`
- [ ] Użyć `forward()`, `right()`, `left()`
- [ ] Podnieść i opuścić pisak: `penup()`, `pendown()`
- [ ] Narysować kwadrat
- [ ] Narysować trójkąt
- [ ] Narysować domek z dachem

---

## 💡 Wskazówka dla rodzica

- Turtle to **magia** dla 10-latka – pierwszy raz widzi efekt swojego kodu w postaci grafiki!
- Jeśli dziecko się frustruje kątami – narysujcie kwadrat na kartce i pokażcie, jak żółw "chodzi" po bokach
- Nie przejmuj się, jeśli domek nie jest idealny – na tym etapie liczy się **zabawa i eksperymentowanie**
- Zachęć do zmiany długości boków: "A co będzie, jak zrobisz `forward(200)` zamiast `forward(100)`?"
