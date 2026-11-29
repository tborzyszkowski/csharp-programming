# Temat 9: Operatory Konwersji (Casting Operators)

## 🎯 Cel

Nauczysz się definiować jawne i niejawne konwersje typów.

Operator konwersji tworzy przejście między typem źródłowym i docelowym. Nie
zmienia istniejącego obiektu w miejscu - zwraca wartość nowego typu. Konwersja
może być wywołana przez kompilator niejawnie albo wymagać jawnego zapisu
`(TargetType)value`.

---

## 📖 Konwersje

### Jawna Konwersja (Explicit)

```csharp
public static explicit operator TargetType(SourceType source)
{
    // Konwersja
    return target;
}
```

Użycie:
```csharp
Temperature t = new Temperature(25);
int celsius = (int)t;  // Jawna konwersja
```

`explicit` sygnalizuje, że konwersja może wymagać decyzji użytkownika: może
tracić precyzję, odrzucać zakres, rzucać wyjątek albo wykonywać kosztowną
pracę. Kod wywołujący musi zaznaczyć tę decyzję rzutowaniem.

### Niejawna Konwersja (Implicit)

```csharp
public static implicit operator TargetType(SourceType source)
{
    // Konwersja
    return target;
}
```

Użycie:
```csharp
Temperature t = 25.0;  // Niejawna konwersja
```

`implicit` może być użyta bez rzutowania w przypisaniu, argumentach metodach
i wyrażeniach. Powinna być zawsze bezpieczna, przewidywalna i bezstratna dla
każdej wartości źródłowej. Jeśli konwersja może rzucać wyjątek albo zaskakiwać,
użyj `explicit` lub nazwanej metody, np. `Percent.TryCreate`.

---

## ⚠️ Wytyczne

- **Implicit:** powinna być bezpieczna, przewidywalna i bezstratna
- **Explicit:** może być niebezpieczna, tracić dane lub wymagać walidacji

```csharp
public class Percent
{
    private Percent(double value) => Value = value;
    public double Value { get; }

    // Jawna - wartość spoza zakresu może zostać odrzucona
    public static explicit operator Percent(double d)
    {
        if (d is < 0 or > 100)
            throw new ArgumentOutOfRangeException(nameof(d));
        return new Percent(d);
    }

    // Niejawna - oceń zakres i precyzję kierunku konwersji
    public static implicit operator double(Percent p)
        => p.Value;
}

Percent p = (Percent)150.0;  // Explicit
double d = p;                 // Implicit
```

---

## 📋 Praktyczne Przypadki

```csharp
// Konwersja Temperature
public record Temperature(double Celsius)
{
    // Niejawna z double
    public static implicit operator Temperature(double celsius)
        => new(celsius);
    
    // Jawna na int (zaokrąglenie)
    public static explicit operator int(Temperature t)
        => (int)Math.Round(t.Celsius);
    
    // Jawna na Fahrenheit (double)
    public static explicit operator double(Temperature t)
        => (t.Celsius * 9/5) + 32;
}
```

Warto rozróżnić konwersję typu od rzutowania referencji opisanego w
[module 07](../../07-interfejsy_abstrakcje/_06_casting_operators/README.md).
User-defined conversion wykonuje kod operatora; rzutowanie między klasą bazową,
pochodną i interfejsem jedynie zmienia typ referencji albo sprawdza typ
obiektu.

Unikaj łańcuchów wielu własnych konwersji. Kompilator ma ograniczone reguły
łączenia konwersji i może nie znaleźć ścieżki, którą człowiek uznałby za
oczywistą. Gdy potrzebna jest kontrola błędu, `TryParse`/`TryCreate` często
czytelniej komunikuje wynik niż wyjątek z operatora.

---

## 📖 Referencje

- [User-defined conversion operators](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/user-defined-conversion-operators)
