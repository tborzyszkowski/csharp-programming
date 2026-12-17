# Ćwiczenia - Inkrementacja i dekrementacja

## 🟢 Podstawowy: licznik

Zaimplementuj niezmienny `Counter` z `++` i `--`. Dla wartości `5` zapisz
osobno wynik `c++` i `++c`: po obu operacjach `c` ma wartość `7`, a wyniki
to odpowiednio `5` i `7`.

## 🟡 Średni: data

Zdefiniuj typ przechowujący `DateOnly`. Operator `++` ma zwracać kolejny
dzień, a `--` poprzedni. Sprawdź przejście `2024-02-28` → `2024-02-29` →
`2024-03-01` i powrót o jeden dzień. Sprawdź także zachowanie na granicy
zakresu `DateOnly`.

## 🔴 Zaawansowany: współdzielona referencja

Porównaj niezmienny licznik z klasą, której `operator ++` modyfikuje
istniejącą instancję. Dla każdej wykonaj `var old = counter++` i wypisz
wartości oraz `ReferenceEquals(old, counter)`. Wyjaśnij różnicę między
zachowaniem starej referencji a skopiowaniem stanu.
