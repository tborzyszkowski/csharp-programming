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

Operator porządku powinien opierać się na jednym, stabilnym kryterium. Jeśli
typ ma wiele sensownych porządków, rozważ `IComparer<T>` albo klucz sortowania
z [modułu 08](../../08-kolecje_generyczne/_04_comparison_interfaces/README.md),
zamiast zmieniać znaczenie `<` zależnie od kontekstu.

---

## ⚠️ Reguła

**Przeciążaj porównania w kompletnych zestawach:**
- `==` i `!=`
- `<` i `>` oraz `<=` i `>=`
