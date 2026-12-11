# Predykcja właściwości żeliwa ADI

Notebook porównuje modele regresyjne do przewidywania wytrzymałości Rm i udarności Charpy’ego. Obejmuje analizę braków i kontrolę wybranych wartości, imputację medianą, regresję Ridge oraz płytkie drzewo decyzyjne. Zmienna docelowa jest standaryzowana, z opcjonalnym przekształceniem asinh. Modele oceniane są na grupach źródeł za pomocą MAE i RMSE.

## Uruchomienie

Wymagany jest [uv](https://docs.astral.sh/uv/) oraz Python 3.12 lub 3.13. W katalogu projektu uruchom:

```bash
uv sync
uv run jupyter lab
```

Otwórz `zelewo_adi_predykcja.ipynb` i uruchom wszystkie komórki. Plik `dane_adi.csv` powinien znajdować się obok notebooka. Brak podanej temperatury pomiaru udarności oznacza pomiar w temperaturze otoczenia.

Wyniki są wstępną analizą na pomiarach z oryginalnego zbioru; nie zastępują walidacji na nowych danych.
