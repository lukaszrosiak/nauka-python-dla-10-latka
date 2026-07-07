# Dzień 15: Listy – przechowuj wiele rzeczy naraz! 📋

## 📋 Czego się dzisiaj nauczysz?

Do tej pory każda zmienna przechowywała tylko **jedną** rzecz. Dzisiaj poznasz **listy** – możesz w nich trzymać wiele rzeczy naraz!

Dowiesz się:
- Co to jest lista i jak ją stworzyć
- Jak wyciągać elementy z listy: `lista[0]`, `lista[1]`...
- Jak dodawać i usuwać elementy: `append()`, `remove()`
- Stworzysz quiz z listy pytań!

⏱ **Czas:** około 30–40 minut

---

## 📖 Słowniczek dnia

| Po angielsku | Po polsku | Co to znaczy? |
|---|---|---|
| `lista` (list) | lista | Uporządkowany zbiór elementów, jak pudełko z przegródkami |
| `lista[0]` | indeks | Wyciąga element z listy – UWAGA: liczymy od 0! |
| `append(element)` | dodaj na koniec | Dokłada nowy element na koniec listy |
| `remove(element)` | usuń | Usuwa pierwsze wystąpienie elementu z listy |
| `insert(pozycja, element)` | wstaw | Wstawia element w konkretne miejsce listy |
| `len(lista)` | długość | Zwraca liczbę elementów w liście |
| `max(lista)` / `min(lista)` | maksimum / minimum | Największy / najmniejszy element |
| `sum(lista)` | suma | Sumuje liczby w liście |
| `random.shuffle(lista)` | przetasuj | Losowo zmienia kolejność elementów |
| `in` | czy zawiera | Sprawdza, czy coś jest na liście, np. `"kot" in zwierzeta` |

---

## 📝 Lekcja krok po kroku

### Krok 1: Pierwsza lista

```python
# Lista – jak pudełko z przegródkami
owoce = ["jabłko", "banan", "gruszka", "kiwi", "pomarańcza"]

print(owoce)               # cała lista
print(owoce[0])            # pierwszy element (liczymy od 0!)
print(owoce[1])            # drugi element
print(owoce[4])            # piąty element
```

> 🧠 **Listy liczą od 0!** Pierwszy element ma numer 0, drugi – 1, trzeci – 2 itd.

```
Lista:   ["jabłko", "banan", "gruszka", "kiwi", "pomarańcza"]
Numer:        0         1         2        3           4
```

---

### Krok 2: Operacje na listach

```python
zwierzeta = ["pies", "kot", "chomik"]
print("Na start:", zwierzeta)

# Dodawanie na koniec
zwierzeta.append("papuga")
print("Po dodaniu:", zwierzeta)

# Dodawanie w konkretne miejsce
zwierzeta.insert(1, "królik")   # na pozycji 1
print("Po wstawieniu:", zwierzeta)

# Usuwanie
zwierzeta.remove("chomik")
print("Po usunięciu:", zwierzeta)

# Sprawdzanie długości
print("Liczba zwierząt:", len(zwierzeta))

# Sprawdzanie czy coś jest na liście
if "kot" in zwierzeta:
    print("Kot jest na liście!")
```

---

### Krok 3: Pętla `for` przez listę

```python
ulubione_gry = ["Minecraft", "Roblox", "Fortnite", "FIFA"]

print("Moje ulubione gry:")
for gra in ulubione_gry:
    print("  ⭐", gra)
```

> Pętla `for` przechodzi przez każdy element listy – to bardzo wygodne!

---

### Krok 4: Lista liczb

```python
oceny = [5, 4, 6, 3, 5, 5, 4]

print("Wszystkie oceny:", oceny)
print("Najlepsza ocena:", max(oceny))
print("Najgorsza ocena:", min(oceny))

# Sumowanie
suma = 0
for ocena in oceny:
    suma = suma + ocena
print("Suma ocen:", suma)
print("Średnia:", suma / len(oceny))

# Python ma też wbudowaną funkcję!
print("Suma (sum):", sum(oceny))
```

---

### Krok 5: Quiz z listą pytań

```python
import random

# Lista pytań – każde to [pytanie, odpowiedź]
pytania = [
    ["Stolica Polski to:", "Warszawa"],
    ["Ile to 7 * 8?", "56"],
    ["Jaki kolor powstanie z niebieskiego i żółtego?", "zielony"],
    ["Ile nóg ma pająk?", "8"],
    ["Największy ocean na Ziemi to:", "Spokojny"]
]

punkty = 0

# Losuj kolejność pytań
random.shuffle(pytania)

for pytanie, odpowiedz in pytania:
    print("\n" + pytanie)
    gracz_odp = input("Twoja odpowiedź: ")
    
    if gracz_odp.lower() == odpowiedz.lower():
        print("✅ Dobrze!")
        punkty = punkty + 1
    else:
        print("❌ Źle. Prawidłowa odpowiedź:", odpowiedz)

print("\n🏆 Twój wynik:", punkty, "/", len(pytania))
```

> `random.shuffle(lista)` losowo przestawia elementy listy. `lower()` zamienia tekst na małe litery – dzięki temu "Warszawa" i "warszawa" są równe.

---

## 🎮 Misja dnia: Twój własny quiz

Stwórz quiz na wybrany temat (zwierzęta, sport, geografia, matematyka, gry komputerowe – cokolwiek lubisz!).

**Wymagania:**
- Minimum 7 pytań
- Pytania i odpowiedzi przechowywane na liście
- Losowa kolejność pytań
- Punktacja na końcu
- Komunikat na koniec: "Geniusz!" (7/7), "Bardzo dobrze!" (5-6/7), "Nieźle" (3-4/7), "Potrenuj jeszcze" (< 3/7)

---

## ✅ Sprawdź, czy umiesz

- [ ] Stworzyć listę: `lista = ["a", "b", "c"]`
- [ ] Wyciągnąć element po indeksie: `lista[0]`
- [ ] Dodać element: `lista.append("d")`
- [ ] Przejść pętlą przez listę: `for element in lista:`
- [ ] Użyć `len(lista)`, `max()`, `min()`, `sum()`
- [ ] Stworzyć quiz z listy pytań

---

## 💡 Wskazówka dla rodzica

- **Indeksowanie od 0** to najczęstsza pułapka. Wytłumacz: „pierwszy element jest na pozycji 0, tak jak parter w windzie"
- Listy są **fundamentem** – każde późniejsze zadanie będzie ich używać
- Quiz to świetna okazja, żeby dziecko uczyło **innych** – niech stworzy quiz o swoim hobby i przetestuje go na Tobie!
- `random.shuffle()` to prosta magia – dzieci to uwielbiają.
