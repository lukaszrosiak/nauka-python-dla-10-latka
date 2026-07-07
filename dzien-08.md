# Dzień 8: Warunki `if` – komputer podejmuje decyzje! 🤔

## 📋 Czego się dzisiaj nauczysz?

Do tej pory Twój program robił wszystko po kolei, bez zastanowienia. Dzisiaj nauczysz komputer **myśleć**! Dowiesz się:
- Co to jest warunek `if` (jeśli)
- Jak porównywać rzeczy: `==`, `>`, `<`, `!=`
- Jak używać `if` w rysowaniu i grach
- Stworzysz grę "Zgadnij liczbę"!

⏱ **Czas:** około 30–40 minut

---

## 📖 Słowniczek dnia

| Po angielsku | Po polsku | Co to znaczy? |
|---|---|---|
| `if` | jeśli | Sprawdza warunek – jeśli jest prawdziwy, wykonuje kod pod spodem |
| `==` | czy równe | Porównuje dwie rzeczy, np. `wiek == 10` – "czy wiek to 10?" |
| `!=` | czy różne | Sprawdza, czy dwie rzeczy są różne |
| `>` | większe niż | Np. `punkty > 50` – "czy punkty są większe niż 50?" |
| `<` | mniejsze niż | Np. `zycia < 1` – "czy życia są mniejsze niż 1?" |
| `>=` | większe lub równe | Np. `wiek >= 10` |
| `<=` | mniejsze lub równe | Np. `szanse <= 3` |
| warunek (condition) | warunek | Coś co jest prawdą albo fałszem, np. `5 > 3` to prawda |

---

## 📝 Lekcja krok po kroku

### Krok 1: `if` – "jeśli coś jest prawdą, zrób to"

```python
wiek = int(input("Ile masz lat? "))

if wiek >= 10:
    print("Jesteś już duży! Brawo!")

if wiek < 10:
    print("Jesteś jeszcze młodszy – super!")

print("Koniec programu")
```

> 🧠 **Jak to działa:** `if wiek >= 10:` znaczy "jeśli wiek jest większy lub równy 10". Jeśli to prawda – wykonuje się wcięta linijka. Jeśli nie – pomija ją i idzie dalej.

---

### Krok 2: Znaczki porównania – ściągawka

| Znaczek | Znaczenie | Przykład |
|---------|-----------|----------|
| `==`    | czy równe | `wiek == 10` |
| `!=`    | czy różne | `imie != "Kuba"` |
| `>`     | większe niż | `punkty > 50` |
| `<`     | mniejsze niż | `zycia < 3` |
| `>=`    | większe lub równe | `wiek >= 10` |
| `<=`    | mniejsze lub równe | `szanse <= 1` |

> ⚠️ **Bardzo ważne:** `==` to porównanie (czy równe?), a `=` to przypisanie (włóż wartość). Nie pomyl ich!

---

### Krok 3: Rysowanie z warunkiem

```python
from turtle import *

odpowiedz = input("Co narysować? (kwadrat/trojkat/kolo): ")

if odpowiedz == "kwadrat":
    for i in range(4):
        forward(100)
        right(90)

if odpowiedz == "trojkat":
    for i in range(3):
        forward(100)
        left(120)

if odpowiedz == "kolo":
    circle(50)

done()
```

> 🎨 Program sam decyduje, co narysować, w zależności od Twojej odpowiedzi!

---

### Krok 4: Gra "Zgadnij liczbę" (prosta wersja)

```python
# Komputer wybiera liczbę od 1 do 10
tajna_liczba = 7

strzal = int(input("Zgadnij liczbę od 1 do 10: "))

if strzal == tajna_liczba:
    print("🎉 Brawo! Zgadłeś!")

if strzal < tajna_liczba:
    print("📉 Za mało! Tajna liczba to", tajna_liczba)

if strzal > tajna_liczba:
    print("📈 Za dużo! Tajna liczba to", tajna_liczba)
```

---

## 🎮 Misja dnia: Gra "Zgadnij liczbę" z podpowiedziami

Ulepsz grę z Kroku 4:

1. Niech komputer sam losuje liczbę – na razie wpisz ją "na sztywno" (np. `tajna_liczba = 7`)
2. Gracz ma **3 próby** zgadnięcia
3. Po każdej próbie program mówi: "za mało", "za dużo" albo "zgadłeś!"
4. Jeśli gracz zgadnie wcześniej – program się kończy z gratulacjami
5. Jeśli nie zgadnie w 3 próbach – program zdradza tajną liczbę

**Przykład działania:**
```
Zgadnij liczbę od 1 do 10. Próba 1: 5
📉 Za mało! Spróbuj jeszcze raz.
Próba 2: 8
📈 Za dużo! Spróbuj jeszcze raz.
Próba 3: 7
🎉 Brawo! Zgadłeś w 3 próbach!
```

> 💡 **Podpowiedź:** Będziesz potrzebować 3 razy `input()` i `if`. Możesz też użyć zmiennej `proba = 1`, `proba = 2` itd. Pętle poznasz za 2 dni!

---

## ✅ Sprawdź, czy umiesz

- [ ] Użyć `if` do sprawdzenia warunku
- [ ] Porównać liczby: `==`, `>`, `<`, `!=`
- [ ] Porównać tekst: `==`
- [ ] Napisać program, który reaguje różnie na różne odpowiedzi
- [ ] Stworzyć grę "Zgadnij liczbę"

---

## 💡 Wskazówka dla rodzica

- `if` to pierwszy krok do **logiki** w programowaniu. Pokaż dziecku przykłady z życia: "JEŚLI pada deszcz, weź parasol. W PRZECIWNYM RAZIE, nie bierz."
- Dzieci często mylą `=` z `==`. Jeśli program nie działa – to pierwsza rzecz do sprawdzenia.
- Gra w zgadywanie to świetna zabawa – zagrajcie razem, niech dziecko "oszukuje" i wpisuje tajną liczbę, a Ty zgadujesz!
