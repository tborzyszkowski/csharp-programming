# Ćwiczenia - Operatory powiązane

## 🟢 Podstawowy: wymagane pary

Wymień pary wymagane przez kompilator dla `==`, `<`, `<=` i `true`.
Które z par `+`/`-` oraz `++`/`--` są jedynie powiązane znaczeniowo?
Sprawdź błąd kompilatora, deklarując samo `==` w małej klasie.

## 🟡 Średni: porównywanie procentów

Zaimplementuj niezmienny `Percent` z wartością całkowitą od `0` do `100`.
Odrzucaj wartości poza zakresem. Dodaj `==`, `!=`, `<`, `>`, `<=`, `>=`
oraz spójne `Equals` i `GetHashCode`. Sprawdź dwie osobne instancje `40`,
porównanie `40 < 60` i obsługę `null`.

## 🔴 Zaawansowany: krótkie spięcie

Zdefiniuj typ logiczny `Check` z operatorami `true`, `false`, `&` i `|`.
Użyj metody wypisującej komunikat przy tworzeniu prawego operandu. Wykaż,
że dla fałszywego lewego operandu `&&` nie oblicza prawej strony, a dla
prawdziwego - oblicza ją. Powtórz eksperyment dla `||` i wyjaśnij wyniki.
