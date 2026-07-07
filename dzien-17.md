# Dzień 17: Gra w wisielca 🔤

## 📋 Czego się dzisiaj nauczysz?

Dzisiaj wykorzystasz listy, pętle i warunki do stworzenia klasycznej gry **Wisielec**! To pierwsza pełnoprawna gra tekstowa, którą napiszesz samodzielnie.

Dowiesz się:
- Jak śledzić odgadnięte litery
- Jak rysować wisielca krok po kroku
- Jak łączyć listy, pętle while i warunki w jedną grę

⏱ **Czas:** około 30–40 minut

---

## 📖 Słowniczek dnia

| Po angielsku | Po polsku | Co to znaczy? |
|---|---|---|
| `", ".join(lista)` | połącz | Łączy elementy listy w jeden tekst, rozdzielając podanym znakiem |
| `.isalpha()` | czy to litera | Sprawdza, czy tekst składa się tylko z liter (bez cyfr i znaków) |
| `.lower()` | małe litery | Zamienia tekst na małe litery |
| `if litera in slowo:` | czy zawiera | Sprawdza, czy litera występuje w słowie |
| `continue` | kontynuuj | Przeskakuje do następnego obrotu pętli (pomija resztę kodu) |
| `break` | przerwij | Natychmiast kończy pętlę |

---

## 📝 Gra krok po kroku

### Pełny kod gry:

```python
import random

# Lista słów do odgadnięcia
slowa = ["python", "komputer", "programista", "zolw", "czekolada",
         "rower", "biblioteka", "smok", "telefon", "pizza"]

# Wylosuj słowo
tajne_slowo = random.choice(slowa)

# Gra
zycia = 6
odgadniete = []           # lista liter, które gracz już odgadł
bledy = []                # lista błędnych liter

print("=" * 40)
print("        GRA W WISIELCA")
print("=" * 40)
print("Odgadnij", len(tajne_slowo), "literowe słowo!")
print()

while zycia > 0:
    # Pokaż słowo (odgadnięte litery + podkreślenia)
    wyswietlane = ""
    for litera in tajne_slowo:
        if litera in odgadniete:
            wyswietlane = wyswietlane + litera + " "
        else:
            wyswietlane = wyswietlane + "_ "
    
    print(wyswietlane)
    print("Życia:", "❤️" * zycia)
    print("Błędne litery:", ", ".join(bledy) if bledy else "brak")
    print()
    
    # Sprawdź czy wygrana
    czy_wygrana = True
    for litera in tajne_slowo:
        if litera not in odgadniete:
            czy_wygrana = False
    if czy_wygrana:
        print("🎉 BRAWO! Odgadłeś słowo:", tajne_slowo.upper())
        break
    
    # Pobierz literę od gracza
    proba = input("Podaj literę: ").lower()
    
    # Walidacja
    if len(proba) != 1:
        print("⚠️ Podaj JEDNĄ literę!")
        continue
    if proba in odgadniete or proba in bledy:
        print("⚠️ Już próbowałeś tej litery!")
        continue
    if not proba.isalpha():
        print("⚠️ Podaj literę (nie cyfrę ani znak)!")
        continue
    
    # Sprawdź czy trafiona
    if proba in tajne_slowo:
        odgadniete.append(proba)
        print("✅ Dobrze!")
    else:
        bledy.append(proba)
        zycia = zycia - 1
        print("❌ Nie ma takiej litery!")
    
    print()

# Koniec gry
if zycia == 0:
    print("💀 Przegrałeś! Słowo to:", tajne_slowo.upper())
```

---

### Jak działa gra?

1. **Komputer losuje słowo** z listy
2. **Gracz widzi** podkreślenia `_ _ _ _` i liczbę żyć
3. **Gracz zgaduje literę** – jeśli jest w słowie, pojawia się na ekranie
4. **Jeśli spudłuje** – traci życie
5. **Wygrywa** gdy odgadnie całe słowo, **przegrywa** gdy straci wszystkie życia

---

## 🎮 Misja dnia: Ulepszony wisielec

Dodaj do gry przynajmniej **dwa** z poniższych ulepszeń:

### 🎨 Wizualny wisielec (łatwe)
Rysuj wisielca w konsoli po każdej błędnej próbie:
```
   ------
   |    |
   O    |
  /|\   |
  / \   |
        |
---------
```

### 🏷️ Kategorie słów (średnie)
Dodaj kategorie do wyboru przed grą:
```python
kategorie = {
    "zwierzęta": ["kot", "pies", "słoń", "żyrafa"],
    "jedzenie": ["pizza", "lody", "czekolada"],
    "sport": ["piłka", "rower", "basen"]
}
```

### 🏆 System punktowy (średnie)
- Za każde odgadnięte słowo: 10 punktów
- Bonus za szybkie odgadnięcie (< 5 błędów): +5 punktów
- Zapisz najlepszy wynik

### 📚 Wczytywanie słów z pliku (trudne)
Zamiast listy w kodzie, wczytaj słowa z pliku `slowa.txt` (po jednym słowie na linię).

---

## ✅ Sprawdź, czy umiesz

- [ ] Losować element z listy: `random.choice()`
- [ ] Śledzić stan gry za pomocą list
- [ ] Użyć pętli `while` do głównej pętli gry
- [ ] Sprawdzać czy litera jest w słowie: `if litera in slowo`
- [ ] Łączyć elementy listy w tekst: `", ".join(lista)`

---

## 💡 Wskazówka dla rodzica

- Wisielec to **kamień milowy** – pierwsza pełna gra tekstowa. Celebrujcie to!
- Kod jest dłuższy niż zwykle – **przepiszcie go razem**, linijka po linijce, testując po każdej zmianie
- Jeśli to za trudne, uprośćcie: usuńcie walidację (sprawdzanie czy to jedna litera), zostawcie samą logikę gry
- Zagrajcie razem – dziecko jako "komputer" (wybiera słowo), Ty zgadujesz. Potem zamiana.
