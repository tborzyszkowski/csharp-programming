# Ćwiczenia - Vector3D

## 🟢 Podstawowy: operacje na współrzędnych

Użyj przykładowego `Vector3D`, aby dodać `(1, 2, 3)` i `(4, 5, 6)`,
odjąć drugi od pierwszego oraz zanegować pierwszy. Oczekuj odpowiednio
`(5, 7, 9)`, `(-3, -3, -3)` i `(-1, -2, -3)`.

## 🟡 Średni: długość i równość

Sprawdź, że `(3, 4, 0)` ma długość `5`, a jego normalizacja długość bliską
`1`. Dodaj dwie osobne instancje o identycznych współrzędnych do
`HashSet<Vector3D>` i sprawdź, że zbiór zawiera jeden element. Porównaj
wektor różniący się o `1e-13`: wyjaśnij różnicę między dokładną równością
i sprawdzaniem bliskości.

## 🔴 Zaawansowany: iloczyny

Policz iloczyn skalarny i wektorowy `a = (1, 0, 0)` i `b = (0, 1, 0)`.
Oczekuj `a | b = 0`, `a & b = (0, 0, 1)` i `b & a = (0, 0, -1)`.
Wyjaśnij, kiedy czytelniejsze byłyby nazwane metody `Dot` i `Cross`.

### Wyzwanie

Zaprojektuj `Matrix3x3` z mnożeniem macierzy i wektora. Dla macierzy
jednostkowej wynik mnożenia przez dowolny wektor powinien być taki sam jak
wektor wejściowy. Wyjaśnij, dlaczego „dzielenie macierzy” wymagałoby
dodatkowej definicji, zamiast zakładać zwykłe dzielenie elementów.
