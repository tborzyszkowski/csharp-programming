# Ćwiczenia - Zasady deklaracji

## 🟢 Podstawowy: sygnatura

Napisz operator `+` dla typu `Vector` z całkowitymi `X` i `Y`. Dla
`(1, 2) + (3, 4)` wynik powinien wynosić `(4, 6)`. Wskaż typ wyniku,
symbol, operandy i modyfikatory deklaracji.

## 🟡 Średni: niezmienny Money

Zdefiniuj `Money` z kwotą `decimal` i walutą. Dodaj `+` i `-`, zwracając
nowe wartości. Odrzuć działania na różnych walutach; sprawdź, że `10 PLN +
5 PLN` daje `15 PLN` oraz że oryginalne kwoty się nie zmieniły.

## 🔴 Zaawansowany: przepełnienie

Zdefiniuj `SafeInteger` z polem `int` i operatorami dodawania w wariantach
zwykłym i `checked`. Dla `int.MaxValue + 1` porównaj wynik wyrażenia
w kontekście `unchecked` z wyjątkiem w kontekście `checked`. Wyjaśnij,
dlaczego implementacja operatora również musi jawnie kontrolować obliczenie.
