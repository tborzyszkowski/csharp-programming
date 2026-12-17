# Ćwiczenia - Operatory true i false

## 🟢 Podstawowy: wynik operacji

Zdefiniuj `Result` z właściwością `Success` i parą operatorów `true`/`false`.
W `if` sprawdź wynik udany i nieudany. Wyjaśnij, dlaczego `bool b = result`
nie staje się przez to poprawnym przypisaniem.

## 🟡 Średni: obecność wartości

Zdefiniuj `OptionalInt`, który przechowuje `int?`. Uznaj go za prawdziwy,
gdy zawiera wartość, również gdy jest nią `0`. Sprawdź `42`, `0` i `null`.
Dodaj osobny `operator !` do sprawdzania braku wartości.

## 🔴 Zaawansowany: nieznany stan

Zdefiniuj typ z trzema stanami: prawda, fałsz i nieznany. Dla nieznanego
stanu oba operatory mają zwracać `false`. Przetestuj `if` dla każdego stanu
i wyjaśnij, dlaczego brak wejścia do gałęzi `if` nie dowodzi w tym modelu,
że `operator false` zwrócił `true`.
