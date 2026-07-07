# Dzień 18: Przygoda tekstowa – część 1 📖

## 📋 Czego się dzisiaj nauczysz?

Dzisiaj zaczniesz tworzyć **grę przygodową** – historię, w której gracz wybiera, co robić, a historia zmienia się w zależności od wyborów. To jak książka, w której **TY decydujesz**!

Dowiesz się:
- Jak tworzyć rozgałęzione historie za pomocą `if-elif-else`
- Jak projektować wybory i konsekwencje
- Jak śledzić stan gracza (przedmioty, zdrowie)

⏱ **Czas:** około 30–40 minut

---

## 📖 Słowniczek dnia

| Po angielsku | Po polsku | Co to znaczy? |
|---|---|---|
| zagnieżdżone `if` (nested if) | if w if-ie | Warunek wewnątrz innego warunku – do tworzenia rozgałęzionych historii |
| `ekwipunek` (inventory) | ekwipunek / plecak | Lista przedmiotów, które zebrał gracz |
| `.upper()` | wielkie litery | Zamienia tekst na wielkie litery – przydatne przy wyborach A/B/C |
| `f"tekst {zmienna}"` | f-string | Łatwy sposób wstawiania zmiennych do tekstu, np. `f"Witaj {imie}"` |

---

## 📝 Lekcja krok po kroku

### Krok 1: Najprostsza przygoda – jeden wybór

```python
print("=== ZAGINIONY SKARB ===")
print()

print("Budzisz się w ciemnym lesie. Przed Tobą dwie ścieżki.")
print()
print("1. Idziesz w lewo, w stronę strumyka.")
print("2. Idziesz w prawo, w stronę gór.")
print()

wybor = input("Co robisz? (1 lub 2): ")

if wybor == "1":
    print()
    print("Idziesz wzdłuż strumyka. Znajdujesz małą jaskinię!")
    print("W jaskini widzisz błyszczący przedmiot...")
    print("Ale słyszysz też dziwny dźwięk za plecami!")
elif wybor == "2":
    print()
    print("Wspinaczka jest trudna, ale nagroda warta wysiłku!")
    print("Na szczycie znajdujesz starą chatkę.")
    print("Drzwi są uchylone...")
else:
    print()
    print("Nie rozumiem. Stoisz w miejscu i nic się nie dzieje.")
```

> 🎮 Każdy wybór prowadzi do innej historii! Jutro dodamy więcej rozgałęzień.

---

### Krok 2: Więcej wyborów – zagnieżdżone if

```python
print("=== ZAGINIONY SKARB ===")
print()
print("Stoisz przed starą chatką w lesie.")
print("1. Wchodzisz do środka.")
print("2. Zaglądasz przez okno.")
print("3. Obchodzisz chatkę dookoła.")

wybor = input("Co robisz? ")

if wybor == "1":
    print()
    print("W środku jest ciemno i pachnie stęchlizną.")
    print("Widzisz stary stół, a na nim...")
    print("A: Księgę w skórzanej oprawie")
    print("B: Mapę ze śladami krwi")
    print("C: Tajemniczą buteleczkę")
    
    wybor2 = input("Co bierzesz? (A/B/C): ").upper()
    
    if wybor2 == "A":
        print("Księga jest zaczarowana! Litery same się układają...")
    elif wybor2 == "B":
        print("Mapa prowadzi do ukrytej komnaty pod chatką!")
    elif wybor2 == "C":
        print("Wąchasz buteleczkę... i wszystko wiruje...")

elif wybor == "2":
    print()
    print("Przez brudne okno widzisz tylko cienie.")
    print("Ale coś się poruszyło w środku!")
    print("A: Odsuwasz się od okna.")
    print("B: Rozbijasz szybę i wchodzisz!")
    
    wybor2 = input("Co robisz? (A/B): ").upper()
    
    if wybor2 == "A":
        print("Dobrze – to coś w środku wyglądało groźnie...")
    elif wybor2 == "B":
        print("Szkoda tylko, że to była pułapka! Słychać alarm!")

elif wybor == "3":
    print()
    print("Za chatką znajdujesz właz do piwnicy.")
    print("Jest zamknięty na kłódkę.")
    print("A: Szukasz klucza dookoła")
    print("B: Próbujesz wyważyć właz")
    print("C: Wracasz przed chatkę")
    
    wybor2 = input("Co robisz? (A/B/C): ").upper()
    
    if wybor2 == "A":
        print("Znajdujesz klucz pod doniczką! Wchodzisz do piwnicy...")
    elif wybor2 == "B":
        print("Właz jest za mocny. Tylko się zmęczyłeś.")
    elif wybor2 == "C":
        print("Wracasz przed chatkę. Nic się nie zmieniło.")
```

---

### Krok 3: Śledzenie stanu gracza – ekwipunek

```python
# Stan gracza
imie = input("Jak ma na imię bohater? ")
zdrowie = 10
ekwipunek = []

print(f"\n=== Przygoda {imie}ego ===")
print(f"Zdrowie: {zdrowie}")
print(f"Ekwipunek: {ekwipunek if ekwipunek else 'pusty'}")
print()

print("Znajdujesz plecak. W środku jest:")
print("A: Latarka")
print("B: Kanapka (+2 zdrowia)")
print("C: Kompas")

wybor = input("Co bierzesz? (A/B/C): ").upper()

if wybor == "A":
    ekwipunek.append("latarka")
    print("Dodałeś latarkę do ekwipunku!")
elif wybor == "B":
    ekwipunek.append("kanapka")
    zdrowie = zdrowie + 2
    print("Zjadłeś kanapkę! Zdrowie +2!")
elif wybor == "C":
    ekwipunek.append("kompas")
    print("Dodałeś kompas do ekwipunku!")

print(f"\nAktualny stan:")
print(f"  Zdrowie: {zdrowie}")
print(f"  Ekwipunek: {ekwipunek}")
```

---

## 🎮 Misja dnia: Twoja własna przygoda – akt 1

Zaprojektuj i napisz **pierwszy akt** swojej gry przygodowej:

**Wymagania:**
- Minimum 3 różne sceny (miejsca)
- W każdej scenie minimum 2 wybory
- Gracz ma imię (pyta na początku)
- Gracz ma zdrowie lub punkty, które się zmieniają
- Ekwipunek – przynajmniej jeden przedmiot do zebrania

### Pomysły na historię:

- 🏰 **Zamek czarodzieja** – uciekasz z zamku pełnego pułapek
- 🚀 **Kosmiczna stacja** – awaria! Musisz naprawić statek
- 🏝️ **Bezludna wyspa** – rozbiłeś się, musisz przetrwać
- 🦖 **Park dinozaurów** – dinozaury uciekły z klatek!
- 🕵️ **Tajny agent** – infiltrujesz bazę wroga

> 💡 **Planuj na kartce!** Narysuj mapę swojej historii: miejsca → wybory → konsekwencje. To bardzo pomaga!

---

## ✅ Sprawdź, czy umiesz

- [ ] Użyć zagnieżdżonych `if-elif-else` do tworzenia rozgałęzień
- [ ] Śledzić stan gracza (zdrowie, ekwipunek)
- [ ] Dodawać elementy do listy: `ekwipunek.append()`
- [ ] Projektować historię z wyborami

---

## 💡 Wskazówka dla rodzica

- To **kreatywne zadanie** – pozwól dziecku puścić wodze fantazji! Historia nie musi być "profesjonalna", ma być zabawna.
- Jeśli dziecko blokuje się przy wymyślaniu historii, zaproponuj prosty schemat: **początek → problem → 3 ścieżki → każde zakończenie**.
- Ogranicz zakres – na dziś wystarczą **3 sceny**. Jutro dodacie więcej.
- Rysowanie mapy na kartce pomaga uporządkować myśli – to też dobra zabawa!
