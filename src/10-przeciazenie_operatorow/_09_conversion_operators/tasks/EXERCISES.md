# Ćwiczenia - Operatory konwersji

## 🟢 Podstawowy: niejawne tworzenie

Zdefiniuj `Money` przechowujący `decimal` i niejawną konwersję z `int`.
Sprawdź, że `Money amount = 100` przechowuje kwotę `100`. Wyjaśnij,
dlaczego konwersja w drugą stronę nie powstaje automatycznie.

## 🟡 Średni: kontrola zakresu

Zdefiniuj `Percent` z jawną konwersją z `double`. Akceptuj wyłącznie
skończone wartości od `0` do `100`; odrzuć `-1`, `101` i `NaN`.
Sprawdź granice `0` i `100` oraz udokumentuj wyjątek dla błędnych danych.

## 🔴 Zaawansowany: jednostki temperatury

Zdefiniuj typy `Celsius` i `Fahrenheit` oraz jawne konwersje między nimi.
Sprawdź `0°C = 32°F` i `100°C = 212°F`, a następnie konwersję powrotną
z uwzględnieniem niedokładności `double`. Wyjaśnij, dlaczego jawne jednostki
mogą być czytelniejsze niż konwersja do samego `double`.
