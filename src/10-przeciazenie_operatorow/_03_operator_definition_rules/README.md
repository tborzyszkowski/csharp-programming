# Temat 3: Metoda Definiująca Operator - Zasady Ogólne

## 🎯 Cel

Nauczysz się pisać poprawne deklaracje operatorów w C#.

Operator jest publicznym elementem API typu. W przeciwieństwie do zwykłej
metody nie ma nazwy wybieranej przez użytkownika, więc jego semantyka powinna
być szczególnie przewidywalna. Jeśli działanie wymaga nazwy opisującej
intencję (`ConvertToInvoice`, `ApplyDiscount`, `Merge`), zwykła metoda będzie
czytelniejsza.

---

## 📖 Składnia i Wymagania

### Podstawowa Struktura

```csharp
public static ReturnType operator SYMBOL(ParameterType operand)
{
    // Implementacja
}
```

### Wymagania

1. **Musi być `public static`**
   ```csharp
   public static Complex operator +(Complex a, Complex b)  // ✅ OK
   private static Complex operator +(Complex a, Complex b) // ❌ BŁĄD
   ```

2. **Przynajmniej jeden parametr musi być typu własnego**
   ```csharp
   public static Complex operator +(Complex a, int b)          // ✅ OK
   public static int operator +(int a, int b)                  // ❌ NIE - oba built-in
   ```

3. **Zwracany typ zależy od operatora**
   ```csharp
   public static Complex operator +(Complex a, Complex b)      // Zwraca Complex
   public static bool operator ==(Money a, Money b)            // Zwraca bool
   ```

   Dla `==`, `!=`, `<`, `>`, `<=`, `>=`, `true`, `false` i `!` wynik musi
   być logiczny (`bool`). Dla operatorów arytmetycznych wynik może być innym
   typem, jeśli takie znaczenie jest jednoznaczne.

4. **Nie może mieć modyfikatorów `readonly`, `sealed`, `virtual`**
   ```csharp
   public virtual static operator +(T a, T b)     // ❌ BŁĄD
   public readonly static operator +(T a, T b)    // ❌ BŁĄD
   ```

5. **Operator ma stałą liczbę operandów** - jednoargumentowy przyjmuje jeden
   parametr, binarny dwa. Parametry operatorów nie są mechanizmem do
   przekazywania `ref`/`in`/`out`; jeśli potrzebujesz takiej semantyki, użyj
   zwykłej metody.

6. **Nie można przeciążać operatora dla samych typów wbudowanych** -
   przynajmniej jeden operand musi być typem, w którym operator jest deklarowany.
   Nie można zmienić znaczenia `int + int` w całym programie.

---

## 📋 Tabela Operatorów - Liczba Parametrów

| Operator | Typ | # Param | Przykład |
|----------|-----|---------|----------|
| `+`, `-`, `!`, `~` | Unary | 1 | `T operator +(T a)` |
| `++`, `--` | Unary | 1 | `T operator ++(T a)` |
| `true`, `false` | Unary | 1 | `bool operator true(T a)` |
| `+`, `-`, `*`, `/` | Binary | 2 | `T operator +(T a, T b)` |
| `==`, `!=`, `<`, `>` | Binary | 2 | `bool operator ==(T a, T b)` |
| `[]` | Indekser | N | `T this[int i]` |

`[]` w tej tabeli nie jest operatorem definiowanym słowem `operator`. To
indekser, czyli właściwość z parametrami. Podobnie `explicit` i `implicit`
mają osobną składnię konwersji.

---

## 💡 Best Practices

### 1. Immutability (Wzorzec Niezmienny)

```csharp
public class Vector
{
    public Vector(double x, double y) => (X, Y) = (x, y);
    public double X { get; set; }
    public double Y { get; set; }

    // ✅ DOBRZE - Zwraca nowy obiekt
    public static Vector operator +(Vector a, Vector b)
        => new(a.X + b.X, a.Y + b.Y);
    
    // ❌ ŹLE - Modyfikuje istniejący obiekt
    public static Vector operator +(Vector a, Vector b)
    {
        a.X += b.X;  // Modyfikacja in-place!
        a.Y += b.Y;
        return a;
    }
}
```

### 2. Dokumentacja Operatorów

```csharp
/// <summary>
/// Dodaje dwa wektory komponentowo.
/// </summary>
/// <param name="a">Pierwszy wektor</param>
/// <param name="b">Drugi wektor</param>
/// <returns>Wektor będący sumą a + b</returns>
public static Vector operator +(Vector a, Vector b)
    => new(a.X + b.X, a.Y + b.Y);
```

### 3. Sprawdzanie Parametrów

```csharp
public static Complex operator /(Complex a, Complex b)
{
    if (b.Real == 0 && b.Imaginary == 0)
        throw new ArgumentException("Nie można dzielić przez 0");
    
    // Implementacja
    return result;
}
```

Waliduj warunki domenowe, ale nie ukrywaj nieoczekiwanych efektów ubocznych.
Operator arytmetyczny powinien zwykle być deterministyczny i nie zmieniać
operandów. Dla `double` warto ustalić zachowanie `NaN`, nieskończoności i
tolerancji zamiast porównywać wartości przez przypadkowo wybraną stałą.

---

## 🔄 Pre i Post Increment/Decrement

```csharp
public class Counter
{
    public int Value { get; set; }

    // Dla ++ i -- istnieje jedna deklaracja; kompilator używa jej
    // zarówno dla ++x, jak i x++.
    public static Counter operator ++(Counter c)
    {
        c.Value++;
        return c;
    }

}
```

W typie mutowalnym metoda może zmienić obiekt i zwrócić tę samą referencję.
Dla typu niemutowalnego operator powinien zwrócić nową wartość. Wtedy
`var old = counter++;` może zachować starą wartość zgodnie z oczekiwaniem;
przy mutowalnej klasie `old` i `counter` mogą wskazywać ten sam zmieniony
obiekt.

---

## 🔗 Konwersje

```csharp
// Jawna konwersja (explicit)
public static explicit operator int(Temperature t)
    => (int)t.Celsius;

// Niejawna konwersja (implicit)
public static implicit operator Temperature(double celsius)
    => new Temperature(celsius);

var t = new Temperature(25);
int c = (int)t;         // Explicit
Temperature t2 = 30.0;  // Implicit
```

Konwersja `implicit` powinna być bezpieczna, nie zaskakiwać i nie rzucać
wyjątku dla prawidłowych wartości źródłowych. Jeśli może utracić precyzję,
mieć niejasny koszt albo odrzucać dane, użyj `explicit` lub nazwanej metody.

Przy operatorach równości pamiętaj o pełnym kontrakcie:
`==`/`!=`, `IEquatable<T>`, `Equals(object?)` i `GetHashCode()` powinny
opisywać tę samą równość. Dla rekordów kompilator generuje już równość
wartościową i nie należy deklarować tych operatorów ponownie.

---

## 🔗 Referencje

- [Operator Overloading Syntax](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/operator-overloading)
- [Guidelines for Overloading](https://learn.microsoft.com/en-us/dotnet/standard/design-guidelines/)

---

## ➡️ Następny Krok

**Temat 4: Operatory Jednoargumentowe** - Praktyka z +, -, !, ~
