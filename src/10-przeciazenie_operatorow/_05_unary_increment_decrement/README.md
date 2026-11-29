# Temat 5: Operatory Inkrementacji i Dekrementacji

## 🎯 Cel

Przeciążanie `++` i `--` (pre i post)

---

## 📖 ++/-- Operatory

W C# deklaruje się **jedną** metodę `operator ++` i jedną `operator --`.
Nie ma osobnych metod dla prefixu (`++value`) i postfixu (`value++`).
Kompilator używa tej samej deklaracji, a dla postfixu zachowuje poprzednią
wartość wyniku zgodnie z regułami operatora.

```csharp
// Ta sama deklaracja obsługuje ++value i value++
public static T operator ++(T value)
{
    value.Increment();
    return value;
}

public static T operator --(T value)
{
    value.Decrement();
    return value;
}
```

Operator musi zwrócić typ, dla którego jest zdefiniowany (lub typ z
dozwolonej konwersji). Najczęściej zwraca nową wartość, dzięki czemu prefix i
postfix mają przewidywalną semantykę. W klasie mutowalnej, która zmienia `Value`
i zwraca tę samą referencję, `old` i `current` mogą wskazywać ten sam zmieniony
obiekt - to argument za użyciem typów niemutowalnych lub struktur wartościowych.

---

## 📝 Przykład

```csharp
public class Counter
{
    public int Value { get; set; }

    public static Counter operator ++(Counter c)
    {
        c.Value++;
        return c;
    }

    public static Counter operator --(Counter c)
    {
        c.Value--;
        return c;
    }
}

var c = new Counter { Value = 5 };
++c;  // c.Value = 6
--c;  // c.Value = 5
```

Przykład pokazuje zmianę obiektu, ale nie różnicę prefix/postfix. Różnicę
widać dopiero, gdy wynik operatora zostanie zapisany:

```csharp
var before = c++;
var after = ++c;
```

Dla typów wartościowych `before` zawiera wartość sprzed inkrementacji, a
`after` wartość po niej. Dla klas trzeba dodatkowo sprawdzić, czy operator nie
mutuje wspólnego obiektu.
