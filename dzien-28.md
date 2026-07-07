# Dzień 28: Projekt finałowy – dzień 1 💻

## 📋 Plan na dzisiaj

Dzisiaj jest **pierwszy dzień budowania Twojego finałowego projektu**! Wczoraj zaplanowałeś – dzisiaj realizujesz pierwszą połowę.

⏱ **Czas:** około 30–40 minut (lub dłużej jeśli masz wenę!)

---

## 🚀 Zanim zaczniesz

1. **Otwórz kartę projektu** z wczoraj (Dzień 27)
2. **Przeczytaj jeszcze raz**, co zaplanowałeś na dzisiaj
3. **Otwórz Thonny** i stwórz nowy plik: `projekt_finalowy.py`

---

## 📐 Zasady dobrego budowania

### Zasada 1: Małymi krokami
Nie pisz 50 linijek naraz. Napisz 5-10 linijek, **uruchom program**, sprawdź czy działa, popraw błędy. Dopiero potem pisz dalej.

### Zasada 2: Zaczynaj od tego, co działa
Najpierw zrób **najprostszą wersję**, która coś robi. Potem dodawaj bajery.

Przykład dla gry "Farma":
- ✅ Najpierw: koszyk się rusza ← →
- ✅ Potem: jedno jabłko spada
- ✅ Potem: złapanie jabłka = punkt
- ✅ Potem: więcej owoców, różne rodzaje

### Zasada 3: Zapisuj często!
Zapisuj plik (Ctrl+S) co kilka minut. Na wszelki wypadek!

### Zasada 4: Błędy są OK
Jeśli coś nie działa – to normalne! Każdy programista spędza dużo czasu na szukaniu błędów. Sprawdź:
- Czy nie brakuje dwukropka `:`?
- Czy wcięcia (TAB) są poprawne?
- Czy zmienna ma dobrą nazwę?
- Co mówi komunikat błędu w konsoli?

---

## 📋 Lista kontrolna na dzisiaj

Skreślaj po zrobieniu każdego punktu:

### ✅ Faza 1: Szkielet gry
- [ ] Utworzyłem nowy plik `projekt_finalowy.py`
- [ ] Dodałem `from turtle import *` (albo inne importy)
- [ ] Ustawiłem ekran: `setup()`, `bgcolor()`, `title()`
- [ ] Program się uruchamia i widać okno

### ✅ Faza 2: Podstawowe elementy
- [ ] Gracz/postacie są na ekranie
- [ ] Sterowanie działa (klawisze reagują)
- [ ] Podstawowy ruch działa

### ✅ Faza 3: Mechanika gry (minimum)
- [ ] Główna mechanika działa (np. łapanie, unikanie, strzelanie)
- [ ] Jest chociaż jedna interakcja (kolizja, zbieranie, odbijanie)
- [ ] Wynik się zmienia / coś się dzieje po interakcji

### ✅ Bonus (jeśli zostało czasu)
- [ ] Dodatkowy element z listy "Funkcje dodatkowe"

---

## 🆘 Kiedy utkniesz – ściągawka

### "Mój żółw się nie rusza"
```python
# Sprawdź czy masz:
listen()     # musi być, żeby klawisze działały!

# I czy funkcja jest dobrze podłączona:
onkey(moja_funkcja, "Up")   # nazwa bez nawiasów!
```

### "Nic nie widać na ekranie"
```python
# Sprawdź czy:
penup()      # żeby nie rysować linii przy teleportacji
speed(0)     # maksymalna prędkość
update()     # jeśli używasz tracer(0)
```

### "Gra działa za szybko / za wolno"
```python
import time
time.sleep(0.05)   # dodaj na końcu pętli gry (im mniejsza liczba, tym szybciej)
```

### "Program się zawiesza"
```python
# Sprawdź czy w pętli while zmieniasz warunek!
licznik = 0
while licznik < 10:
    print(licznik)
    licznik = licznik + 1   # BEZ TEGO – nieskończona pętla!
```

---

## 🎉 Na koniec dnia

1. **Zapisz swój plik** (Ctrl+S)
2. **Zrób kopię** – skopiuj plik na pulpit jako `projekt_dzien1_backup.py`
3. **Zapisz sobie notatki** na jutro: co już działa, co jeszcze zostało do zrobienia
4. **Pochwal się** rodzicowi – pokaż, co już działa!

---

## 💡 Wskazówka dla rodzica

- Dziś najważniejsze: **dziecko ma działać samodzielnie**. Pomagaj tylko gdy naprawdę utknęło.
- Jeśli dziecko spędza 10 minut na szukaniu błędu – to **dobrze**, uczy się debugowania. Nie podawaj gotowego rozwiązania od razu.
- Zadawaj pytania zamiast dawać odpowiedzi: "Co próbujesz zrobić?", "Co program robi zamiast tego?", "Która linijka może być problemem?"
- **Chwal postęp**, nie tylko efekt końcowy. "Super, już rusza się w lewo!" jest lepsze niż "No, ale jeszcze nie możesz strzelać..."
