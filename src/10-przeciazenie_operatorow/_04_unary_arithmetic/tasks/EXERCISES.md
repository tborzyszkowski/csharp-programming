# Ćwiczenia - Operatory jednoargumentowe

## 🟢 Podstawowy: negacja

Zdefiniuj `Money` z kwotą `decimal` i jednoargumentowym `-`. Sprawdź, że
negacja `12.50` daje `-12.50`, a ponowna negacja przywraca `12.50`.
Oryginalna wartość nie powinna się zmienić.

## 🟡 Średni: test zera

Zdefiniuj wektor z całkowitymi `X` i `Y`. Operator `!` ma zwracać `true`
wyłącznie dla `(0, 0)`. Sprawdź również `(0, 1)` i `(-1, 0)` oraz wyjaśnij,
dlaczego samo `!` nie umożliwia zapisu `if (vector)`.

## 🔴 Zaawansowany: maska bitowa

Zdefiniuj typ przechowujący cztery bity i operator `~`, który odwraca tylko
te bity. Sprawdź `~1100 = 0011` i `~0000 = 1111`. Wyjaśnij, po co potrzebna
jest maska `0b1111` przy użyciu typu `int`.
