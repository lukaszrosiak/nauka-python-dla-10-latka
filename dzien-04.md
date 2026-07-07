# Dzień 4: Pętle `for` – rysuj szybciej i mądrzej! 🔁

## 📋 Czego się dzisiaj nauczysz?

Wczoraj rysowałeś kwadrat, pisząc 4 razy to samo. Dzisiaj poznasz **pętlę `for`** – sprytny sposób, żeby powtarzać rzeczy bez kopiowania kodu!

Dowiesz się:
- Co to jest pętla `for` i jak działa
- Jak używać `range()` do liczenia
- Jak narysować kwadrat, gwiazdę i dom za pomocą pętli

⏱ **Czas:** około 30–40 minut

---

## 📖 Słowniczek dnia

| Po angielsku | Po polsku | Co to znaczy? |
|---|---|---|
| `for` | dla (każdego) | Rozpoczyna pętlę – powtarzanie kodu wiele razy |
| `in` | w | Łączy `for` z `range()`, np. "dla każdej liczby w zakresie" |
| `range(n)` | zakres | Daje liczby od 0 do n-1, np. `range(4)` → 0,1,2,3 |
| `pętla` (loop) | pętla | Fragment kodu, który się powtarza |
| `:` (dwukropek) | dwukropek | Zawsze po `for`, `if`, `while` – oznacza "zaraz będzie blok kodu" |
| `TAB` / wcięcie | wcięcie | Spacja na początku linijki wewnątrz pętli – BARDZO WAŻNE! |

## 📝 Lekcja krok po kroku

### Krok 1: Pętla `for` – powtarzanie na zawołanie

Wyobraź sobie, że mówisz koledze: "Powiedz 'Cześć!' 5 razy". W Pythonie robisz to tak:

```python
for i in range(5):
    print("Cześć!")
```

Uruchom! Co widzisz?

> 🧠 **Jak to działa:**
> - `range(5)` mówi: "zrób to 5 razy" (liczy: 0, 1, 2, 3, 4)
> - `for i in range(5):` – "dla każdego i od 0 do 4, wykonaj to co pod spodem"
> - **UWAGA:** Po dwukropku `:` wciskamy **TAB** (wcięcie) w następnej linijce! To bardzo ważne!

Spróbuj tak:

```python
for numer in range(5):
    print("To jest powtórzenie numer", numer)
```

---

### Krok 2: Kwadrat w 3 linijkach! (zamiast 8)

Pamiętasz wczorajszy kwadrat? Tak wygląda z pętlą:

```python
from turtle import *

for i in range(4):
    forward(100)
    right(90)

done()
```

> 🎉 Z 8 linijek zrobiły się 3 linijki rysowania! Pętla `for` to super-moc!

---

### Krok 3: Różne figury z pętlą

```python
from turtle import *

# Trójkąt (3 boki, kąt 120°)
for i in range(3):
    forward(100)
    left(120)

# Cofnij żółwia kawałek
penup()
backward(200)
pendown()

# Sześciokąt (6 boków, kąt 60°)
for i in range(6):
    forward(60)
    left(60)

done()
```

> 💡 **Zasada kąta:** Żeby narysować figurę o N bokach, obracamy się o `360 / N` stopni.
> - Trójkąt (3 boki): 360 / 3 = 120°
> - Kwadrat (4 boki): 360 / 4 = 90°
> - Sześciokąt (6 boków): 360 / 6 = 60°

---

### Krok 4: Gwiazda!

```python
from turtle import *

for i in range(5):
    forward(150)
    right(144)    # 144° daje pięcioramienną gwiazdę!

done()
```

> 🌟 Pięcioramienna gwiazda w 4 linijkach kodu!

---

## 🎮 Misja dnia: "Mój dom" – pełny rysunek

Używając pętli `for`, narysuj obrazek przedstawiający domek:

1. **Kwadrat** (ściany domu) – za pomocą pętli `for` z 4 powtórzeniami
2. **Trójkąt** (dach) – za pomocą pętli `for` z 3 powtórzeniami
3. **Okno** – mały kwadrat z boku większego
4. **Dodatki:** słońce (koło, użyj `circle(30)`), trawa, płotek

> 💡 **Podpowiedzi:**
> - Użyj `penup()` i `goto(x, y)` do przemieszczania żółwia między częściami rysunku. Środek ekranu to `goto(0, 0)`.
> - `circle(30)` rysuje koło o promieniu 30.

---

## 🔥 Wyzwanie dodatkowe

Czy potrafisz narysować **tyle samo boków, ile wynosi zmienna**? Spróbuj:

```python
liczba_bokow = int(input("Ile boków ma mieć figura? "))
kat = 360 / liczba_bokow

for i in range(liczba_bokow):
    forward(80)
    left(kat)

done()
```

Teraz możesz rysować figury o dowolnej liczbie boków!

---

## ✅ Sprawdź, czy umiesz

- [ ] Użyć pętli `for i in range(ile_razy):`
- [ ] Pamiętać o dwukropku `:` i wcięciu (TAB) pod spodem
- [ ] Narysować kwadrat za pomocą pętli
- [ ] Narysować trójkąt i gwiazdę za pomocą pętli
- [ ] Zrozumieć, że kąt = 360 / liczba_boków

---

## 💡 Wskazówka dla rodzica

- **Wcięcia (TAB) to najczęstszy błąd początkujących.** Jeśli program nie działa, sprawdźcie, czy linijki wewnątrz pętli są wcięte.
- Daj dziecku poeksperymentować z `range(10)`, `range(20)` itp. – niech zobaczy, że zmiana liczby powtórzeń zmienia rysunek.
- Pokaż, że `for i in range(5):` – zmienna `i` przyjmuje wartości 0,1,2,3,4. Można to wykorzystać do zmiany długości boków!
