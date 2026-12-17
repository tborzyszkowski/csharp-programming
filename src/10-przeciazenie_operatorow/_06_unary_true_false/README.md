# Temat 6: Operatory true i false - Użycie typu w warunkach

## 🎯 Cel

Nauczysz się określać zachowanie własnego typu w warunkach logicznych.

Ściślej: `operator true` i `operator false` nie są zwykłą konwersją
`T -> bool`. Definiują, jak obiekt zachowuje się w kontekście warunkowym,
np. `if`, `while` i operatorze warunkowym `?:`. Dlatego poniższy zapis nie
wynika z tych operatorów:

```csharp
// bool value = result; // ❌ true/false nie są niejawną konwersją do bool
```

Jeśli potrzebujesz jawnie uzyskać `bool`, udostępnij właściwość lub metodę,
np. `result.IsSuccess` albo `result.HasValue`.

---

## 📖 Operatory true/false

Zwykły warunek `if (warunek)` wymaga odpowiedzi „czy wykonać tę gałąź?”.
Dla własnego typu można zdecydować, co oznacza jego prawdziwość, np. że
wynik operacji reprezentuje sukces. Te operatory zwracają odpowiedź na
takie pytanie, ale nie zamieniają przechowywanego obiektu na `bool`.

```csharp
// Czy wartość jest uznawana za prawdziwą?
public static bool operator true(T value)
    => /* logika zwracająca true/false */;

// Czy wartość jest uznawana za fałszywą?
public static bool operator false(T value)
    => /* logika zwracająca true/false */;
```

Oba operatory są wymagane jako para i muszą zwracać `bool`. `true(value)`
oznacza, że wartość może zostać uznana za prawdziwą, a `false(value)` -
że może zostać uznana za fałszywą. Wartość nie powinna jednocześnie spełniać
obu znaczeń.
Język dopuszcza też, aby oba operatory zwróciły `false`, co może oznaczać
stan nieokreślony. Jeśli taki stan nie ma sensu w danej dziedzinie,
najprościej zdefiniować te operatory jako swoje przeciwieństwa.

### Zastosowanie

Poniżej `Success` to informacja o wyniku operacji. Pierwszy warunek pyta
o nią za pomocą `operator true`; drugi korzysta bezpośrednio z właściwości.

```csharp
var result = new Result { Success = true };

if (result)          // Używa operator true
    Console.WriteLine("OK!");

if (result is { Success: false })
    Console.WriteLine("NOT OK!");
```

---

## 📝 Przykład

```csharp
public class OptionalInt
{
    public int? Value { get; set; }

    public static bool operator true(OptionalInt oi)
        => oi.Value.HasValue;

    public static bool operator false(OptionalInt oi)
        => !oi.Value.HasValue;
}

var opt = new OptionalInt { Value = 42 };
if (opt)  // true
    Console.WriteLine("Has value!");
```

`!` jest osobnym operatorem. Jeśli chcemy pisać `!opt`, trzeba zadeklarować
go niezależnie:

```csharp
public static bool operator !(OptionalInt value)
    => !value.Value.HasValue;
```

---

## 📊 Implikacje dla && i ||

**Krótkie spięcie** oznacza, że nie trzeba obliczać prawej strony, jeśli
lewa wystarcza do ustalenia wyniku: dla `false && ...` drugi operand nie
jest obliczany. Dla własnego typu C# potrzebuje dodatkowych operatorów,
żeby rozstrzygnąć, kiedy przerwać i jak połączyć wartości.

Jeśli zdefiniujesz `true`/`false`, możesz użyć:
- `&&` - wymaga również `operator &` o odpowiednim typie;
- `||` - wymaga również `operator |` o odpowiednim typie.

`a && b` najpierw sprawdza `operator false(a)`. Gdy `a` jest fałszywe,
`b` może nie zostać obliczone; w przeciwnym razie wykonywane jest `a & b`.
Dla `a || b` analogicznie używane są `operator true(a)` i `a | b`. To
mechanizm dla typów logicznych, a nie ogólna metoda definiowania krótkiego
spięcia.

## 🧭 Materiały i nawigacja

- [Kod i projekt](./code/Program.csproj) (`dotnet run` w katalogu `code/`)
- [Diagramy](./diagrams/diagrams.md) · [Ćwiczenia](./tasks/EXERCISES.md)
- [Moduł 10](../README.md) · [Temat 5](../_05_unary_increment_decrement/README.md) · [Temat 7](../_07_relational_operators/README.md)
