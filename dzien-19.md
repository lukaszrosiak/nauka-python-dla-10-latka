# Dzień 19: Przygoda tekstowa – część 2 (losowość i walka!) 🎲

## 📋 Czego się dzisiaj nauczysz?

Wczoraj stworzyłeś pierwszą część przygody. Dzisiaj dodasz do niej **losowość** – nieprzewidywalne zdarzenia, walkę z przeciwnikami i tajemnicze skrzynie!

Dowiesz się:
- Jak dodać losowe wydarzenia do historii
- Jak stworzyć prosty system walki
- Jak używać `random.randint()` w grze
- Jak tworzyć losowe znaleziska

⏱ **Czas:** około 30–40 minut

---

## 📖 Słowniczek dnia

| Po angielsku | Po polsku | Co to znaczy? |
|---|---|---|
| `random.randint(a, b)` | losowa liczba | Losuje liczbę całkowitą od a do b |
| `HP` (health points) | punkty życia | Ile życia ma gracz/przeciwnik – gdy spadnie do 0, przegrywa |
| obrażenia (damage) | obrażenia | Ile punktów życia zabiera atak |
| `def` + `return` | funkcja zwracająca | Funkcja może oddać wynik, np. przedmiot znaleziony w skrzyni |
| `None` | nic / brak | Specjalna wartość oznaczająca "brak" – np. gdy skrzynia jest pusta |

---

## 📝 Lekcja krok po kroku

### Krok 1: Losowe wydarzenia

```python
import random

print("Idziesz przez ciemny las...")
print()

# Losowe zdarzenie – 30% szans na spotkanie
szansa = random.randint(1, 10)

if szansa <= 3:
    print("🐺 Nagle z krzaków wyskakuje wilk!")
    print("Co robisz?")
    print("A: Walczysz")
    print("B: Uciekasz")
    # ... obsługa wyboru
else:
    print("🌲 Idziesz spokojnie dalej. Ptaki śpiewają.")
```

> Każde przejście przez las może być inne! Raz spotkasz wilka, raz znajdziesz skarb, raz nic się nie wydarzy.

---

### Krok 2: System walki

```python
import random

zdrowie_gracza = 20
zdrowie_przeciwnika = 15

print("⚔️ WILK (15 HP) atakuje!")
print()

while zdrowie_gracza > 0 and zdrowie_przeciwnika > 0:
    print(f"Twoje HP: {zdrowie_gracza}  |  HP wilka: {zdrowie_przeciwnika}")
    print("1. Atakuj mieczem (obrażenia 3-7)")
    print("2. Silny atak (obrażenia 1-10, ryzyko pudła)")
    print("3. Wypij miksturę (+5 HP)")
    
    akcja = input("Wybierz (1/2/3): ")
    
    if akcja == "1":
        obrazenia = random.randint(3, 7)
        zdrowie_przeciwnika = zdrowie_przeciwnika - obrazenia
        print(f"  Zadajesz {obrazenia} obrażeń!")
    
    elif akcja == "2":
        if random.randint(1, 10) <= 3:    # 30% szans na pudło
            print("  ❌ Pudłujesz!")
        else:
            obrazenia = random.randint(1, 10)
            zdrowie_przeciwnika = zdrowie_przeciwnika - obrazenia
            print(f"  💥 Celny strzał! Zadajesz {obrazenia} obrażeń!")
    
    elif akcja == "3":
        print("  🧪 Wypijasz miksturę! +5 HP")
        zdrowie_gracza = zdrowie_gracza + 5
    
    # Atak przeciwnika
    if zdrowie_przeciwnika > 0:
        atak_wilka = random.randint(2, 6)
        zdrowie_gracza = zdrowie_gracza - atak_wilka
        print(f"  🐺 Wilk atakuje! Tracisz {atak_wilka} HP!")
    
    print()

# Wynik walki
if zdrowie_gracza > 0:
    print("🎉 Pokonałeś wilka!")
else:
    print("💀 Zostałeś pokonany...")
```

---

### Krok 3: Losowe skrzynie i znaleziska

```python
import random

def otworz_skrzynie():
    los = random.randint(1, 10)
    
    if los <= 4:        # 40% szans
        przedmiot = "złota moneta"
        print(f"📦 Znalazłeś: {przedmiot}!")
    elif los <= 7:      # 30% szans
        przedmiot = "mikstura życia"
        print(f"🧪 Znalazłeś: {przedmiot}!")
    elif los <= 9:      # 20% szans
        przedmiot = "zaczarowany miecz"
        print(f"⚔️ Znalazłeś: {przedmiot}!")
    else:               # 10% szans
        print("💨 Skrzynia jest pusta! Nic nie ma.")
        return None
    
    return przedmiot

# Użycie
znalezisko = otworz_skrzynie()
if znalezisko:
    ekwipunek.append(znalezisko)
```

---

### Krok 4: Pełniejsza przygoda z losowością

```python
import random

imie = input("Imię bohatera: ")
zdrowie = 20
ekwipunek = []
potwory_pokonane = 0

print(f"\n=== PRZYGODA {imie.upper()}EGO ===")
print("Twoja misja: przejdź przez las i dotrzyj do zamku.\n")

# === SCENA 1: Las ===
print("🌲 Wchodzisz do gęstego lasu...")
zdarzenie = random.randint(1, 10)

if zdarzenie <= 4:
    print("🐺 Wilk atakuje!")
    # Prosta walka
    hp_wilka = 10
    while zdrowie > 0 and hp_wilka > 0:
        atak = random.randint(3, 8)
        hp_wilka = hp_wilka - atak
        if hp_wilka > 0:
            zdrowie = zdrowie - random.randint(2, 5)
    if zdrowie > 0:
        print("Pokonałeś wilka! +5 złota\n")
        ekwipunek.append("5 złota")
        potwory_pokonane = potwory_pokonane + 1
elif zdarzenie <= 7:
    print("📦 Znajdujesz starą skrzynię!")
    skarb = random.choice(["mikstura (+5 HP)", "stary klucz", "mapa skarbu"])
    ekwipunek.append(skarb)
    print("W środku:", skarb, "\n")
else:
    print("🍄 Znajdujesz magiczne grzyby! +3 HP\n")
    zdrowie = zdrowie + 3

if zdrowie <= 0:
    print("💀 Zginąłeś w lesie... Koniec gry!")
else:
    # === SCENA 2: Rzeka ===
    print("🌊 Docierasz do rzeki. Jak przejdziesz?")
    print("1. Płyniesz wpław")
    print("2. Szukasz mostu")
    print("3. Budujesz tratwę")
    
    wybor = input("> ")
    
    if wybor == "1":
        if random.randint(1, 10) <= 4:
            print("🏊 Silny prąd Cię porywa! Tracisz 5 HP...\n")
            zdrowie = zdrowie - 5
        else:
            print("🏊 Przepłynąłeś bezpiecznie!\n")
    elif wybor == "2":
        print("🌉 Znajdujesz stary most. Przechodzisz powoli...\n")
    elif wybor == "3":
        print("🪵 Budujesz tratwę. To zajmuje chwilę, ale jest bezpiecznie.\n")
    
    # === SCENA 3: Zamek ===
    if zdrowie > 0:
        print("🏰 Docierasz do zamku!")
        print(f"Zdrowie: {zdrowie}  |  Pokonane potwory: {potwory_pokonane}")
        print(f"Ekwipunek: {ekwipunek}")
        print("\n🎉 GRATULACJE! Ukończyłeś przygodę!")
```

---

## 🎮 Misja dnia: Rozbuduj swoją przygodę z wczoraj!

Dodaj do swojej przygody z Dnia 18:

1. 🎲 **Minimum 2 losowe wydarzenia** – niech za każdym razem coś innego się dzieje
2. ⚔️ **Przynajmniej jedną walkę** – z systemem HP i różnymi opcjami ataku
3. 📦 **Losowe znaleziska** – skrzynie, przedmioty, pułapki
4. 🏆 **Podsumowanie** na końcu: ile pokonałeś potworów, jaki masz ekwipunek

---

## ✅ Sprawdź, czy umiesz

- [ ] Użyć `random.randint()` do losowych zdarzeń
- [ ] Stworzyć prosty system walki z HP
- [ ] Dodać losowe znaleziska
- [ ] Łączyć historię, losowość i walkę w jedną grę

---

## 💡 Wskazówka dla rodzica

- System walki może być uproszczony – nie musi mieć wielu opcji. Wystarczy "atakuj" i losowe obrażenia.
- Jeśli dziecko chce dodać **sklep** – to świetny moment! Gracz może wydawać złoto na mikstury.
- Zachęć do testowania: uruchomcie grę kilka razy i zobaczcie, jak losowość zmienia przebieg przygody.
