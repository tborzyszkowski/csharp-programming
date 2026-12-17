# Temat 5: Operatory Inkrementacji i Dekrementacji

## 🎯 Cel

Przeciążanie `++` i `--` (pre i post)

---

## 📖 ++/-- Operatory

**Inkrementacja** zwiększa wartość, zwykle o jeden; **dekrementacja** ją
zmniejsza. Prefiks umieszcza operator przed zmienną (`++x`), a postfiks za
nią (`x++`). Obie formy aktualizują zmienną, ale wartość całego wyrażenia
jest inna:

```csharp
int x = 5;
int before = x++; // before = 5, x = 6
int after = ++x;  // x = 7, after = 7
```

W pierwszej instrukcji zapamiętywana jest wartość sprzed zmiany, w drugiej
używany jest wynik po zmianie. Analogicznie działają `x--` i `--x`.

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

W tym przykładzie `Counter` jest klasą, a operator zmienia ten sam obiekt.
W rezultacie `before`, `after` i `c` wskazują ten sam licznik, którego
`Value` wynosi `7`. Postfiks zachował starą **referencję**, a nie kopię
obiektu. Gdy operator zwraca nowy, niezmienny obiekt, poprzedni obiekt może
reprezentować wartość sprzed inkrementacji. Dla typów wartościowych kopia
struktury też może zawierać referencje do wspólnych, zmiennych obiektów.

## 🧭 Materiały i nawigacja

- [Kod i projekt](./code/Program.csproj) (`dotnet run` w katalogu `code/`)
- [Diagramy](./diagrams/diagrams.md) · [Ćwiczenia](./tasks/EXERCISES.md)
- [Moduł 10](../README.md) · [Temat 4](../_04_unary_arithmetic/README.md) · [Temat 6](../_06_unary_true_false/README.md)
