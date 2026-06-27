# Analiza rynku mieszkań w Warszawie

Projekt wykonany na zajęcia 3 z eksploracyjnej analizy danych i detekcji outlierów.

## Pliki

- `analiza_mieszkan_warszawa.ipynb` - notebook z pełnym rozwiązaniem zadania.
- `mieszkania_warszawa.csv` - dane wygenerowane skryptem z polecenia.
- `requirements.txt` - biblioteki potrzebne do uruchomienia notebooka.

## Zakres rozwiązania

Notebook zawiera:

- wstępną eksplorację: `shape`, `info`, `describe`, `isnull().sum()`,
- statystyki opisowe dla ceny oraz metrażu,
- histogramy, KDE, boxploty, countplot i heatmapę korelacji,
- analizę zależności ceny od metrażu i dzielnicy,
- detekcję outlierów metodami IQR, Z-score i Modified Z-score,
- wykrycie nielogicznych lat budowy,
- czyszczenie danych, winsoryzację i logarytmizację ceny,
- końcowe wnioski w markdown.

## Jak uruchomić

```bash
pip install -r requirements.txt
jupyter notebook
```

Następnie otwórz `analiza_mieszkan_warszawa.ipynb` i uruchom komórki od góry do dołu.
