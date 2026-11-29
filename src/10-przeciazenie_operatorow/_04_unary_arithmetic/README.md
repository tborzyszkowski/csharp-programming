# Temat 4: Operatory Jednoargumentowe - Arytmetyka i Logika

## 🎯 Cel

Nauczysz się przeciażać operatory: `+`, `-`, `!`, `~`

Operator jednoargumentowy przyjmuje jeden operand, ale jego wynik nie musi
mieć tego samego typu. `+` i `-` zwykle opisują wartość matematyczną,
`!` zwraca `bool`, a `~` działa na reprezentacji bitowej. Nie mieszaj
`operator !` z `operator true`/`false`: `!` jest osobnym operatorem i musi być
zadeklarowany, jeśli chcesz pisać `!value`.

---

## 📖 Operatory

### Unary Plus `+`

```csharp
public static T operator +(T value)
```

- Zwraca nowy obiekt (zwykle kopia)
- Dla liczb: zwraca tę samą wartość
- Dla wektorów: kopia wektora

„Kopia” nie jest gwarantowana przez język. Dla niemutowalnego typu referencyjnego
`+value` może zwrócić tę samą instancję, bo nie ma czego zmieniać. Operator
powinien przede wszystkim zachować intuicyjną wartość operacji.

```csharp
var v1 = new Vector(1, 2);
var v2 = +v1;  // Kopia v1
```

### Unary Minus `-`

```csharp
public static T operator -(T value)
```

- Zwraca negację wartości
- Zmienia znak
- Dla wektorów: wskazuje przeciwny kierunek

```csharp
var m = new Money(100);
var neg = -m;  // [-100]
```

### Logical NOT `!`

```csharp
public static bool operator !(T value)
```

- Zwraca `true` lub `false`
- Zwykle: testuje warunek, np. „czy wartość jest zerowa”
- Nie tworzy automatycznie konwersji typu do `bool`

```csharp
var z = new Complex(0, 0);
if (!z) Console.WriteLine("Zero!");
```

### Bitwise NOT `~`

```csharp
public static T operator ~(T value)
```

- Bitowa negacja
- Zwraca nową wartość z odwróconymi bitami
- Dla struktur bitowych

Dla liczb całkowitych `~` odwraca każdy bit zgodnie z reprezentacją typu,
dlatego wynik może być ujemny. W typie flag operator powinien jasno opisywać,
czy odwraca wszystkie bity, czy tylko bity należące do maski.

```csharp
var flags = new Flags(0b1100);
var inverted = ~flags;  // 0b0011
```

---

## 📋 Praktyczne Przykłady

```csharp
public record Complex(double Real, double Imaginary)
{
    // Unary +
    public static Complex operator +(Complex c) => c;
    
    // Unary -
    public static Complex operator -(Complex c)
        => new(-c.Real, -c.Imaginary);
    
    // Logical NOT (czy zero?)
    public static bool operator !(Complex c)
        => c.Real == 0 && c.Imaginary == 0;
    
    // Magnitude
    public double Magnitude => Math.Sqrt(Real*Real + Imaginary*Imaginary);
}
```

`!z` ma tu typ `bool`, więc można go wypisać lub użyć w `if`. Natomiast
`if (z)` wymagałoby osobnych operatorów `true` i `false`; samo przeciążenie
`!` tego nie zapewnia.

---

## ➡️ Następny Krok

**Temat 5: Operatory ++/--**
