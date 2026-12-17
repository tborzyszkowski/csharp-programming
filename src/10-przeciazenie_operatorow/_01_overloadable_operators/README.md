# Temat 1: Operatory Które Można Przeciążyć w C#

## 🎯 Cel

Poznaj pełny katalog operatorów, które można przeciążać w C#.

Przeciążenie nie zmienia działania operatora dla typów wbudowanych. Definiuje
jedynie dodatkowe znaczenie, gdy co najmniej jeden operand jest typem własnym.
Kompilator wybiera operator na podstawie typów statycznych operandów, a nie
przez wyszukiwanie metody o dowolnej nazwie w runtime.

---

## 📖 Kategorie Operatorów

Operand to wartość, na której działa operator. Jednoargumentowy `-x` ma
jeden operand, a binarny `x - y` ma dwa. Ten sam symbol może oznaczać różne
operacje w zależności od liczby operandów. W poniższych schematach `T` jest
umowną nazwą własnego typu, a nie gotową deklaracją klasy.

### 1️⃣ Operatory Jednoargumentowe (Unary)

Operują na jednej wartości: np. `-x` zmienia znak liczby, a `!warunek`
neguje wartość logiczną. `++` i `--` zwiększają lub zmniejszają wartość;
`true` i `false` określają zachowanie typu w warunkach.

```csharp
public static T operator +(T value)        // +T
public static T operator -(T value)        // -T
public static bool operator !(T value)     // !T (logiczne NOT)
public static T operator ~(T value)        // ~T (bitowe NOT)
public static T operator ++(T value)       // T++
public static T operator --(T value)       // T--
public static bool operator true(T value)  // użycie w if/while
public static bool operator false(T value) // wymagany partner dla true
```

### 2️⃣ Operatory Binarne (Binary)

Łączą dwa operandy. Oprócz działań arytmetycznych obejmują operacje na
bitach (cyfrach `0` i `1` w zapisie binarnym), np. `&` i `|`. Własny typ
może nadawać im znaczenie stosowne do swojej dziedziny.

```csharp
public static T operator +(T a, T b)       // a + b
public static T operator -(T a, T b)       // a - b
public static T operator *(T a, T b)       // a * b
public static T operator /(T a, T b)       // a / b
public static T operator %(T a, T b)       // a % b
public static T operator &(T a, T b)       // a & b (bitowe AND)
public static T operator |(T a, T b)       // a | b (bitowe OR)
public static T operator ^(T a, T b)       // a ^ b (bitowe XOR)
public static T operator <<(T a, int b)    // a << b
public static T operator >>(T a, int b)    // a >> b
public static T operator >>>(T a, int b)   // a >>> b, C# 11+
```

### 3️⃣ Operatory Relacyjne

Porównują wartości: `==` i `!=` dotyczą równości, a pozostałe opisują
porządek. Zwykle zwracają `bool`, choć C# dopuszcza inne typy wyniku.

```csharp
public static bool operator ==(T a, T b)   // a == b
public static bool operator !=(T a, T b)   // a != b
public static bool operator <(T a, T b)    // a < b
public static bool operator >(T a, T b)    // a > b
public static bool operator <=(T a, T b)   // a <= b
public static bool operator >=(T a, T b)   // a >= b
```

### 4️⃣ Operatory Konwersji (Conversion)

Określają sposób otrzymania wartości jednego typu z wartości drugiego.
Konwersja niejawna zachodzi bez dodatkowej składni, a jawna wymaga zapisu
rzutowania, np. `(TargetType)value`.

```csharp
public static explicit operator TargetType(SourceType value)  // jawna konwersja
public static implicit operator TargetType(SourceType value)  // niejawna konwersja
```

### 5️⃣ Operatory Indeksowania i Dostępu

Odczyt `obj[index]` przypomina dostęp do elementu tablicy, ale dla własnego
typu może być zdefiniowany przez indekser. `checked` dotyczy kontroli
przepełnienia, czyli sytuacji, gdy wynik wykracza poza zakres liczbowy.

```csharp
public T this[int index]          // indekser: obj[index]
public T this[string key]         // indekser: obj[key]
public static T operator checked +(T a, T b)  // checked context, C# 11+
```

Indekser nie jest przeciążeniem operatora. Jest właściwością z parametrem,
która może mieć `get` i `set`; pokazujemy go tu tylko ze względu na podobną
składnię nawiasów kwadratowych. Wariant `checked` jest osobną deklaracją
operatora używaną w kontekście `checked`.

---

## 📊 Tabela Wszystkich Przeciążalnych Operatorów

| Kategoria | Operatory | Można Przeciążyć? |
|-----------|-----------|------------------|
| **Arytmetyka** | +, -, *, /, % | ✅ TAK |
| **Jednoargumentowa** | +, -, !, ~ | ✅ TAK |
| **Inkrementacja** | ++, -- | ✅ TAK |
| **Warunkowe logiczne** | &&, \|\| | ❌ NIE bezpośrednio* |
| **Bitowe** | &, \|, ^, <<, >>, >>> | ✅ TAK |
| **Porównanie** | ==, !=, <, >, <=, >= | ✅ TAK |
| **Przypisanie** | =, +=, -=, *=, /=, etc | ❌ NIE** |
| **Konwersja** | explicit, implicit | ✅ TAK |
| **Indeksowanie** | [] | ❌ To indekser, nie operator |
| **Dostęp do metody** | . | ❌ NIE |
| **Wskaźniki** | `->`, unary `*`, unary `&` | ❌ Nie są operatorami użytkownika |

*Można przeciążać `&` i `|` oraz `true`/`false`; wtedy kompilator może
zastosować reguły `&&`/`||` dla typu logicznego. Nie deklaruje się osobnego
`operator &&` ani `operator ||`.
**Operatory złożone, takie jak `+=`, korzystają z operatora podstawowego i
przypisania; nie mają osobnej deklaracji użytkownika.

---

## ⚠️ Ograniczenia i Zasady

### ❌ Operatory nieprzeciążalne

```csharp
obj = value;           // Assignment - nie można przeciążać
obj += value;          // Nie ma osobnej deklaracji operatora
obj.Field;             // Member access - nie można przeciążać
obj?.Property;         // Warunkowy dostęp do członka - nie można
obj => expr;           // Lambda - nie można
obj as Type;           // Type cast - nie można
```

### ✅ Wymagania Przeciążania

```csharp
// ✓ Musi być public static
public static T operator +(T a, T b)

// ✓ Przynajmniej jeden parametr musi być typu klasy/struktury
public static Complex operator +(Complex a, int b)  // ✅ OK
public static int operator +(int a, int b)         // ❌ NIE - obie built-in

// ✓ Return type zależy od operatora (porównanie zwykle zwraca bool)
public static bool operator ==(T a, T b)

// ✓ Operator ma stałą liczbę operandów i nie przyjmuje parametrów optional
```

---

## 🔗 Operatory Powiązane (Implied)

Niektóre operatory są powiązane - przeciażenie jednego zmusza do przeciążenia drugiego:

| Operator | Powiązany | Reguła |
|----------|-----------|--------|
| `==` | `!=` | Kompilator wymaga obu |
| `<` | `>` | Kompilator wymaga pary |
| `<=` | `>=` | Kompilator wymaga pary |
| `true` | `false` | Zawsze deklaruj razem |
| `&`/`|` | `true`/`false` | Potrzebne do użycia `&&`/`||` |
| `+` | `-` | Związek semantyczny, nie wymóg kompilatora |

---

## 📝 Praktyczne Przykłady (Preview)

```csharp
public sealed class Money : IEquatable<Money>
{
    public Money(decimal amount) => Amount = amount;
    public decimal Amount { get; }
    
    // Arytmetyka
    public static Money operator +(Money a, Money b)
        => new(a.Amount + b.Amount);
    
    // Równość - zawsze para i spójny hash
    public static bool operator ==(Money? a, Money? b)
        => ReferenceEquals(a, b) ||
           a is not null && b is not null && a.Amount == b.Amount;
    public static bool operator !=(Money? a, Money? b) => !(a == b);
    public bool Equals(Money? other) => other is not null && Amount == other.Amount;
    public override bool Equals(object? obj) => obj is Money other && Equals(other);
    public override int GetHashCode() => Amount.GetHashCode();
    
    // Konwersja
    public static implicit operator Money(decimal amount)
        => new(amount);
}

var m1 = new Money(100);
var m2 = m1 + new Money(50);  // [150]
Money m3 = 99.99m;  // Niejawna konwersja
```

`record` może automatycznie wygenerować równość wartościową i operatory
`==`/`!=`. Nie deklaruj ich ponownie w rekordzie, chyba że świadomie zastępujesz
cały wygenerowany kontrakt.

---

## 💡 Kiedy Przeciążać Operatory?

### ✅ Dobrze Przeciażyć

- Klasy reprezentujące wartości (Complex, Vector, Money)
- Operatory mają intuicyjne matematyczne znaczenie
- Kod staje się bardziej czytelny i naturalny
- Typ ma naturalną reprezentację
- Semantyka jest jasna dla użytkownika

### ❌ Źle Przeciażyć

- Operatory mają nieoczekiwane znaczenie (np. `+` usuwa element)
- Kod staje się trudny do zrozumienia
- Operatory nie mają oczywistego znaczenia dla tego typu
- Przeciażanie operator to zaciemnia logikę biznesu

---

## 🔗 Referencje

- [Operator Overloading - Microsoft Docs](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/operator-overloading)
- [Overloadable Operators - MSDN](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/)
- [C# Operator Precedence](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/)

---

## ➡️ Następny Krok

**Temat 2: Operatory Przeciażane Pośrednio** - Jakie operatory są ze sobą powiązane?

## 🧭 Materiały i nawigacja

- [Kod i projekt](./code/Program.csproj) (`dotnet run` w katalogu `code/`)
- [Diagramy](./diagrams/diagrams.md) · [Ćwiczenia](./tasks/EXERCISES.md)
- [Moduł 10](../README.md) · [Temat 2](../_02_indirect_operators/README.md)
