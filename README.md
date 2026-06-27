# Analiza EDA mieszkań w Warszawie

Projekt wykonany na zajęcia z zarządzania big data. Zawiera syntetyczny zbiór danych mieszkań w Warszawie oraz notebook z eksploracyjną analizą danych.

## Pliki

- `analiza_mieszkan_warszawa.ipynb` - główny notebook z rozwiązaniem zadania.
- `data/warszawa_mieszkania.csv` - wygenerowany zbiór danych.
- `requirements.txt` - biblioteki potrzebne do uruchomienia notebooka.

## Jak uruchomić

1. Pobierz repozytorium z GitHuba.
2. Zainstaluj biblioteki:

```bash
pip install -r requirements.txt
```

3. Uruchom Jupyter Notebook:

```bash
jupyter notebook
```

4. Otwórz plik `analiza_mieszkan_warszawa.ipynb` i uruchom komórki od góry do dołu.

## Zakres analizy

Notebook obejmuje:

- wczytanie i podgląd danych,
- statystyki opisowe,
- analizę braków danych i duplikatów,
- histogramy, boxploty, wykres punktowy i heatmapę korelacji,
- identyfikację wartości odstających,
- czyszczenie danych,
- końcowe wnioski.
