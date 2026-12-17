# Temat 7: Operatory Relacyjne

## 🎯 Cel

Porównania: `==`, `!=`, `<`, `>`, `<=`, `>=`

Własne porównania definiują dwie różne idee:

- **równość** (`==`, `!=`) - czy obie wartości reprezentują ten sam stan;
- **porządek** (`<`, `>`, `<=`, `>=`) - która wartość znajduje się przed drugą
  według wybranego kryterium.

Równość nie musi oznaczać tej samej referencji. Jeśli typ jest używany jako
klucz `Dictionary` albo element `HashSet`, przeciążenie `==` musi być spójne
z `Equals` i `GetHashCode`. Dla rekordów C# generuje już równość wartościową
oraz `==`/`!=`; nie deklaruj tych operatorów ponownie w rekordzie.

---

## 📖 Operatory Relacyjne

Przykład różnicy: dwa osobno utworzone punkty `(1, 2)` mogą być równe
wartościowo, mimo że nie są tym samym obiektem. Z kolei dwa punkty nie
muszą mieć oczywistego porządku: jeden może mieć większą współrzędną `X`,
a drugi `Y`. Operator `<` ma sens dopiero po uzgodnieniu kryterium.

`Equals` opisuje równość używaną m.in. przez kolekcje, a `GetHashCode`
wylicza kod pomagający szybko odnaleźć element. Dwie wartości uznane za
równe **muszą mieć taki sam kod**, choć ten sam kod mogą mieć też wartości
nierówne. Same operatory `==` i `!=` nie zmieniają automatycznie tych metod.

```csharp
public static bool operator ==(T? a, T? b) => /* porównanie */;
public static bool operator !=(T? a, T? b) => !(a == b);
public static bool operator <(T a, T b) => /* porównanie */;
public static bool operator >(T a, T b) => /* porównanie */;
public static bool operator <=(T a, T b) => /* porównanie */;
public static bool operator >=(T a, T b) => /* porównanie */;
```

`==` i `!=` muszą być zadeklarowane razem. Kompilator wymaga również par
`<`/`>` oraz `<=`/`>=`; implementowanie całej czwórki porządku jest zwykle
czytelniejsze i pozwala używać wszystkich form porównania.

---

## 📝 Przykład

Temperatura w jednej skali ma naturalny porządek liczbowy: 10°C jest
mniejsze od 20°C. Rekord przechowuje wartość, a implementacje poniżej
porównują tę samą właściwość `Celsius`.

```csharp
public record Temperature(double Celsius)
{
    public static bool operator <(Temperature a, Temperature b)
        => a.Celsius < b.Celsius;
    
    public static bool operator >(Temperature a, Temperature b)
        => a.Celsius > b.Celsius;
}
```

`Temperature` jako rekord ma już operator `==` oparty na wartości `Celsius`.
Przykład dodaje tylko porządek. Jeśli domena wymaga tolerancji dla wartości
zmiennoprzecinkowych, zdefiniuj ją jawnie; bezpośrednie `==` dla `double`
porównuje reprezentowane wartości, a nie „bliskość” liczb.
Porównanie „różnica nie większa niż tolerancja” nie musi być przechodnie:
`a` może być blisko `b`, a `b` blisko `c`, choć `a` nie jest blisko `c`.
Dlatego taki test bliskości lepiej udostępnić osobną metodą, zamiast używać
go jako ogólnej równości i podstawy kluczy w kolekcjach.

Operator porządku powinien opierać się na jednym, stabilnym kryterium. Jeśli
typ ma wiele sensownych porządków, rozważ `IComparer<T>` albo klucz sortowania
z [modułu 08](../../08-kolecje_generyczne/_04_comparison_interfaces/README.md),
zamiast zmieniać znaczenie `<` zależnie od kontekstu.

---

## ⚠️ Reguła

**Przeciążaj porównania w kompletnych zestawach:**
- `==` i `!=`
- `<` i `>` oraz `<=` i `>=`

## 🧭 Materiały i nawigacja

- [Kod i projekt](./code/Program.csproj) (`dotnet run` w katalogu `code/`)
- [Diagramy](./diagrams/diagrams.md) · [Ćwiczenia](./tasks/EXERCISES.md)
- [Moduł 10](../README.md) · [Temat 6](../_06_unary_true_false/README.md) · [Temat 8](../_08_binary_operators/README.md)
