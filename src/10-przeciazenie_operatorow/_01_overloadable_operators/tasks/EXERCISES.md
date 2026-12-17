# Ćwiczenia - Operatory możliwe do przeciążenia

## 🟢 Podstawowy: rozpoznawanie operatorów

Podziel `-x`, `x + y`, `x == y`, `x += y` i `x[index]` według liczby
operandów i rodzaju działania. Które można zadeklarować bezpośrednio jako
`operator`, a które działają inaczej? Wyjaśnij różnicę między `-x` i `x - y`.

## 🟡 Średni: własny typ wartości

Zdefiniuj niezmienny typ `Distance` przechowujący liczbę metrów oraz
operatory `+` i `-`. Sprawdź, że dla `12 m` i `5 m` wynikami są `17 m`
i `7 m`, a operandy pozostają niezmienione. Wyjaśnij, dlaczego samo `+`
nie definiuje `-`.

## 🔴 Zaawansowany: dobór operatora

Rozważ typ zamówienia z pozycjami i statusem. Zaproponuj dwie operacje,
które lepiej wyrazić nazwanymi metodami niż operatorami, i uzasadnij wybór.
Porównaj to z dodawaniem odległości; wskaż, jak nieoczekiwane efekty uboczne
wpływają na czytelność.
