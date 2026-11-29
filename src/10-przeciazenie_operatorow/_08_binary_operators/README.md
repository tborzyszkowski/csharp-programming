# Temat 8: Operatory Binarne

## 🎯 Cel

Operatory na dwóch argumentach: `+`, `-`, `*`, `/`, `%`, `&`, `|`, `^`, `<<`, `>>`

Operatory binarne powinny odpowiadać naturalnej operacji na dwóch wartościach.
`+` i `-` często zwracają wartość tego samego typu, `*` może oznaczać
skalowanie, a `&`, `|` i `^` zwykle pasują do masek bitowych. Jeśli znaczenie
operatora jest domenowe lub wieloznaczne, zwykła metoda może być lepsza.

---

## 📖 Operatory Binarne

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

Dla operatorów przesunięcia drugi operand ma typ `int`. `<<` i `>>` zachowują
semantykę przesunięcia, a `>>>` jest przesunięciem bez znaku. Operator
`checked` może mieć osobną implementację, jeśli typ ma wykrywać przepełnienie
w kontekście `checked`.

---

## 📝 Praktyka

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
