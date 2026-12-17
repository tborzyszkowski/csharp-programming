# Ćwiczenia - Operatory relacyjne

## 🟢 Podstawowy: równość wartości

Zdefiniuj niezmienny `Point` z całkowitymi współrzędnymi. Uzupełnij `==`,
`!=`, `IEquatable<Point>`, `Equals` i `GetHashCode`. Dwa osobne punkty
`(1, 2)` mają być równe; sprawdź również `null` i `HashSet<Point>`.

## 🟡 Średni: porządek kwot

Zaimplementuj `Money` dla jednej ustalonej waluty oraz operatory `<`, `>`,
`<=`, `>=`. Sprawdź wszystkie cztery operacje dla kwot `10`, `10` i `20`.
Wyjaśnij, dlaczego porównywanie kwot z różnych walut wymaga dodatkowej reguły.

## 🔴 Zaawansowany: porządek i bliskość

Zaimplementuj typ temperatury z naturalnym porządkiem i `IComparable<T>`.
Posortuj `20`, `-5`, `10` i sprawdź zgodność z operatorami. Osobną metodą
porównaj bliskość temperatur z tolerancją; wyjaśnij, dlaczego taki test nie
powinien automatycznie zastępować `Equals` dla kluczy kolekcji.
