# Temat 8: Operatory Binarne

## 🎯 Cel

Operatory na dwóch argumentach: `+`, `-`, `*`, `/`, `%`, `&`, `|`, `^`, `<<`, `>>`

Operatory binarne powinny odpowiadać naturalnej operacji na dwóch wartościach.
`+` i `-` często zwracają wartość tego samego typu, `*` może oznaczać
skalowanie, a `&`, `|` i `^` zwykle pasują do masek bitowych. Jeśli znaczenie
operatora jest domenowe lub wieloznaczne, zwykła metoda może być lepsza.

---

## 📖 Operatory Binarne

Operator binarny łączy dwa operandy: w `a + b` są nimi `a` i `b`. Ich typy
nie muszą być jednakowe, podobnie jak typ wyniku: wektor pomnożony przez
liczbę daje wektor, a porównanie dwóch liczb zwykle daje `bool`.

Operacje bitowe pracują na cyfrach binarnych. Dla czterobitowych wartości:

| Operacja | Reguła dla każdego bitu | Przykład |
|---|---|---|
| `&` (AND) | `1`, jeśli oba bity to `1` | `1100 & 1010 = 1000` |
| `\|` (OR) | `1`, jeśli przynajmniej jeden bit to `1` | `1100 \| 1010 = 1110` |
| `^` (XOR) | `1`, jeśli bity są różne | `1100 ^ 1010 = 0110` |

Przesunięcie zmienia pozycje bitów: dla liczb całkowitych `3 << 1` zapisuje
`0011` jako `0110`, czyli daje `6`. Przy przesunięciu w prawo dla typów
wbudowanych `>>` zachowuje bit znaku, a `>>>` wprowadza z lewej zera.
Przepełnienie, szerokość typu i znak wpływają na wynik.

```csharp
// Arytmetyka
public static T operator +(T a, T b) => ...;
public static T operator -(T a, T b) => ...;
public static T operator *(T a, T b) => ...;
public static T operator /(T a, T b) => ...;
public static T operator %(T a, T b) => ...;

// Bitowe
public static T operator &(T a, T b) => ...;
public static T operator |(T a, T b) => ...;
public static T operator ^(T a, T b) => ...;
public static T operator <<(T a, int b) => ...;
public static T operator >>(T a, int b) => ...;
public static T operator >>>(T a, int b) => ...; // C# 11+
```

W przykładzie drugi operand przesunięcia ma typ `int`; od C# 11 operator
użytkownika może zadeklarować także inny typ drugiego operandu. Dla własnego
typu implementacja określa działanie, więc warto zachować i opisać intuicję
przesuwania bitów. Wybrane operatory, np. binarny `+`, mogą mieć osobny
wariant `checked` do wykrywania przepełnienia.

---

## 📝 Praktyka

Wektor `(X, Y)` może opisywać przesunięcie w dwóch kierunkach. Dodawanie
łączy przesunięcia współrzędna po współrzędnej, a mnożenie przez **skalar**
(zwykłą liczbę) zmienia długość wektora: `(1, 2) * 3 = (3, 6)`.

```csharp
public record Vector(double X, double Y)
{
    public static Vector operator +(Vector a, Vector b)
        => new(a.X + b.X, a.Y + b.Y);
    
    public static Vector operator -(Vector a, Vector b)
        => new(a.X - b.X, a.Y - b.Y);
    
    public static Vector operator *(Vector v, double scalar)
        => new(v.X * scalar, v.Y * scalar);
}
```

Przy mnożeniu przez skalar często warto zdefiniować oba kierunki:
`Vector * double` i `double * Vector`, ponieważ użytkownik może oczekiwać
przemienności zapisu. C# nie odwróci automatycznie operandów i nie wywnioskuje
drugiej deklaracji.

Dla dzielenia sprawdź zero i zdecyduj, czy ma pojawić się wyjątek, wartość
specjalna czy zachowanie zgodne z arytmetyką typów wbudowanych. Dla operacji
na `double` uwzględnij `NaN` i nieskończoność; dla typów całkowitych rozważ
przeciążenia `checked`.

Operacje bitowe na klasie `Flags` powinny zachowywać się jak operacje na
maskach: wynik nie powinien gubić bitów bez wyraźnego powodu, a `&`/`|`
powinny mieć zgodne znaczenie z nazwami flag. Jeśli ten sam typ ma być używany
w `&&`/`||`, potrzebne są dodatkowo `true`/`false` - zobacz
[temat 6](../_06_unary_true_false/README.md).

## 🧭 Materiały i nawigacja

- [Kod i projekt](./code/Program.csproj) (`dotnet run` w katalogu `code/`)
- [Diagramy](./diagrams/diagrams.md) · [Ćwiczenia](./tasks/EXERCISES.md)
- [Moduł 10](../README.md) · [Temat 7](../_07_relational_operators/README.md) · [Temat 9](../_09_conversion_operators/README.md)
