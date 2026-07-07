# Dzień 16: Słowniki i operacje na tekście 📖

## 📋 Czego się dzisiaj nauczysz?

Wczoraj poznałeś listy. Dzisiaj poznasz **słowniki** – jeszcze sprytniejszy sposób przechowywania danych. Plus kilka sztuczek z tekstem!

Dowiesz się:
- Co to jest słownik (`dict`) – klucz i wartość
- Jak używać słowników do przechowywania informacji
- Przydatne operacje na tekście: `upper()`, `lower()`, `strip()`, `replace()`
- Stworzysz rozbudowany quiz wiedzy!

⏱ **Czas:** około 30–40 minut

---

## 📖 Słowniczek dnia

| Po angielsku | Po polsku | Co to znaczy? |
|---|---|---|
| `dict` / słownik (dictionary) | słownik | Zbiór par klucz-wartość, jak szufladki z etykietami |
| `slownik["klucz"]` | wartość po kluczu | Pobiera wartość przypisaną do danego klucza |
| `slownik["klucz"] = wartość` | przypisz | Dodaje nową parę klucz-wartość do słownika |
| `.items()` | elementy | Zwraca wszystkie pary klucz-wartość ze słownika |
| `.keys()` | klucze | Zwraca wszystkie klucze słownika |
| `.get(klucz, domyślna)` | pobierz | Pobiera wartość, a jeśli klucza nie ma – zwraca wartość domyślną |
| `.upper()` | wielkie litery | Zamienia tekst na WIELKIE LITERY |
| `.lower()` | małe litery | Zamienia tekst na małe litery |
| `.strip()` | usuń spacje | Usuwa spacje z początku i końca tekstu |
| `.replace(stare, nowe)` | zamień | Zamienia fragment tekstu na inny |
| `.startswith(tekst)` | zaczyna się od | Sprawdza, czy tekst zaczyna się od podanego ciągu |

---

## 📝 Lekcja krok po kroku

### Krok 1: Słownik – zamiast numerów, używasz nazw!

**Lista** (indeksowana numerami):
```python
uczen = ["Kuba", 10, "piłka nożna"]
print(uczen[0])   # "Kuba" – musisz pamiętać, że imię jest pod 0
```

**Słownik** (indeksowany nazwami):
```python
uczen = {
    "imie": "Kuba",
    "wiek": 10,
    "hobby": "piłka nożna"
}

print(uczen["imie"])    # "Kuba" – od razu wiadomo!
print(uczen["wiek"])    # 10
print(uczen["hobby"])   # "piłka nożna"
```

> 🧠 Słownik to jak **szufladki z etykietami**. Zamiast "pierwsza szufladka", mówisz "szufladka z etykietą 'imię'".

---

### Krok 2: Operacje na słownikach

```python
# Tworzenie pustego słownika
zwierze = {}

# Dodawanie elementów
zwierze["nazwa"] = "lew"
zwierze["srodowisko"] = "Afryka"
zwierze["dlugosc_zycia"] = 15
zwierze["czy_drapieznik"] = True

print(zwierze)

# Sprawdzanie czy klucz istnieje
if "nazwa" in zwierze:
    print("Nazwa:", zwierze["nazwa"])

# Pętla przez słownik
print("\nWszystkie informacje:")
for klucz, wartosc in zwierze.items():
    print(" ", klucz, "→", wartosc)

# Pobieranie z domyślną wartością
print(zwierze.get("kolor", "nieznany"))  # "nieznany" – bo nie ma klucza "kolor"
```

---

### Krok 3: Sztuczki z tekstem

```python
tekst = "  Programowanie w Pythonie jest SUPER!  "

print(tekst.upper())       # wszystko DUŻYMI LITERAMI
print(tekst.lower())       # wszystko małymi literami
print(tekst.strip())       # usuwa spacje z początku i końca
print(tekst.replace("SUPER", "FANTASTYCZNE"))  # zamiana słowa
print(len(tekst))          # długość tekstu

# Sprawdzanie
print(tekst.startswith("Pro"))   # czy zaczyna się od...
print("Python" in tekst)         # czy zawiera...
```

---

### Krok 4: Quiz z użyciem słownika

```python
import random

# Słownik pytań: klucz = pytanie, wartość = odpowiedź
quiz_o_zwierzetach = {
    "Ile nóg ma pająk?": "8",
    "Jakie zwierzę jest największe na świecie?": "płetwal błękitny",
    "Który ptak potrafi latać do tyłu?": "koliber",
    "Ile serc ma ośmiornica?": "3",
    "Jak długo śpi leniwiec dziennie?": "około 20 godzin",
    "Które zwierzę ma najdłuższą szyję?": "żyrafa",
    "Czy pingwin to ptak?": "tak"
}

punkty = 0
pytania_lista = list(quiz_o_zwierzetach.keys())
random.shuffle(pytania_lista)

print("=== QUIZ O ZWIERZĘTACH ===\n")

for pytanie in pytania_lista:
    odpowiedz = input(pytanie + " ")
    
    # Porównujemy małymi literami, bez spacji
    if odpowiedz.lower().strip() == quiz_o_zwierzetach[pytanie].lower():
        print("  ✅ Świetnie!")
        punkty = punkty + 1
    else:
        print("  ❌ Prawidłowa odpowiedź:", quiz_o_zwierzetach[pytanie])

print(f"\n🏆 Twój wynik: {punkty} / {len(pytania_lista)}")

# Ocena
procent = punkty / len(pytania_lista) * 100
if procent == 100:
    print("Jesteś mistrzem wiedzy o zwierzętach! 🦁")
elif procent >= 70:
    print("Bardzo dobrze! 🐘")
elif procent >= 50:
    print("Nieźle! 🐒")
else:
    print("Warto poczytać o zwierzętach! 📚")
```

---

## 🎮 Misja dnia: Rozbudowany quiz

Stwórz quiz na wybrany temat. Wykorzystaj **słownik** zamiast listy. Dodaj:

1. 📚 Minimum 8 pytań w słowniku
2. 🎯 Losową kolejność pytań
3. 📊 Procentowy wynik na końcu
4. 🌟 **Dodatkowo:** podpowiedzi! Jeśli gracz nie zna odpowiedzi, może wpisać "?" – wtedy dostaje podpowiedź (pierwsza litera odpowiedzi) ale traci pół punktu.

**Przykład z podpowiedzią:**
```python
if odpowiedz == "?":
    pierwsza_litera = quiz[pytanie][0]
    print("  💡 Podpowiedź: pierwsza litera to", pierwsza_litera)
    odpowiedz = input("  Twoja odpowiedź: ")
```

---

## ✅ Sprawdź, czy umiesz

- [ ] Stworzyć słownik: `slownik = {"klucz": "wartosc"}`
- [ ] Pobrać wartość po kluczu: `slownik["klucz"]`
- [ ] Przejść przez słownik: `for klucz, wartosc in slownik.items():`
- [ ] Użyć `upper()`, `lower()`, `strip()`, `replace()`
- [ ] Stworzyć quiz oparty na słowniku

---

## 💡 Wskazówka dla rodzica

- **Analogia szufladek** działa świetnie: lista = szufladki ponumerowane 0,1,2...; słownik = szufladki z etykietami "imię", "wiek"...
- Operacje na tekście (`strip()`, `lower()`) są praktyczne od razu – pokaż, że dzięki nim "Warszawa" i "  warszawa  " są traktowane tak samo.
- Jeśli dziecko lubi quizy – to świetny dzień na zaangażowanie rodzeństwa/dziadków jako "testerów"!
