# MODUŁ 10: Przeciążanie Operatorów w C#

## 📚 Wprowadzenie

Przeciążenie operatora pozwala nadać istniejącej składni (`+`, `==`, `*`,
`(T)`) znaczenie dla własnego typu. Nie tworzy nowego operatora i nie zmienia
reguł języka: nie można zmienić priorytetu, liczby operandów ani tego, czy
operator jest używany w kontekście warunkowym.

**Operator** to symbol oznaczający operację, np. `+` w `2 + 3`.
Wartości, na których działa, nazywamy **operandami**: tutaj są to `2` i `3`.
Przeciążenie polega na zdefiniowaniu działania znanego operatora dla własnego
typu, np. dodawania dwóch wektorów. Nie należy go mylić z nadpisywaniem
metody odziedziczonej (`override`).

Na przykład przy wektorach opisujących przesunięcie `a + b` może oznaczać
połączenie przesunięć: `(1, 2) + (3, 4)` daje `(4, 6)`. Bez odpowiedniej
definicji kompilator nie wie, co symbol `+` ma oznaczać dla typu `Vector`.
Przeciążenie jest użyteczne, gdy takie znaczenie jest naturalne i przewidywalne;
w przeciwnym razie lepiej wybrać metodę o opisowej nazwie.

Najważniejszy model mentalny:

```csharp
var sum = left + right;
```

`left` i `right` są operandami, a `sum` przechowuje wynik operacji.
Jeśli `left` i `right` są typami własnymi, kompilator wyszukuje pasującą
publiczną metodę `operator +`, zwykle statyczną. Operator jest więc wygodną
składnią dla wywołania metody, ale wybór przeciążenia odbywa się na podstawie
typów znanych w miejscu kompilacji. To różni się od `virtual`/`override`,
gdzie runtime wybiera implementację według rzeczywistego typu obiektu.

### Tematy modułu

| # | Temat | Zakres |
|---|---|---|
| 1 | [Operatory możliwe do przeciążenia](_01_overloadable_operators/README.md) | Katalog, ograniczenia i składnia |
| 2 | [Operatory powiązane](_02_indirect_operators/README.md) | Pary operatorów, `true`/`false`, `&&`/`||` |
| 3 | [Zasady deklaracji](_03_operator_definition_rules/README.md) | Sygnatura, semantyka i bezpieczeństwo API |
| 4 | [Operatory jednoargumentowe](_04_unary_arithmetic/README.md) | `+`, `-`, `!`, `~` |
| 5 | [`++` i `--`](_05_unary_increment_decrement/README.md) | Prefix, postfix i typy mutowalne |
| 6 | [`true` i `false`](_06_unary_true_false/README.md) | Użycie typu w warunku |
| 7 | [Operatory relacyjne](_07_relational_operators/README.md) | Równość i porządek |
| 8 | [Operatory binarne](_08_binary_operators/README.md) | Arytmetyka i operacje bitowe |
| 9 | [Operatory konwersji](_09_conversion_operators/README.md) | `implicit` i `explicit` |
| 10 | [Przykład Vector3D](_10_real_world_example/README.md) | Połączenie wielu operatorów |

Operator nie jest metodą rozszerzającą ani indekserem. Indekser (`value[index]`)
jest osobnym członkiem typu, a konwersje mają osobne reguły bezpieczeństwa.

---

## 🎯 Cel Kursu

Nauczysz się:
- ✅ Jakie operatory można przeciążać w C#
- ✅ Zasady i ograniczenia przeciążania
- ✅ Praktyczne implementacje dla każdego rodzaju operatora
- ✅ Best practices i anti-patterns
- ✅ Real-world przykłady z nowoczesnym C#

### Powiązania z wcześniejszymi modułami

- [Moduł 07](../07-interfejsy_abstrakcje/README.md) dostarcza tła dla klas,
  struktur, interfejsów, rzutowania i `IEquatable<T>`.
- [Moduł 08](../08-kolecje_generyczne/_04_comparison_interfaces/README.md)
  wyjaśnia `IComparable<T>`, `IComparer<T>` i `IEquatable<T>` - kontrakty,
  które często trzeba uzupełnić przy przeciążaniu `==` lub operatorów porządku.
- [Moduł 09](../09-delegacje_zdarzenia/README.md) pokazuje alternatywę w postaci
  delegat: zamiast `a + b` można przekazać funkcję, ale operator jest lepszy,
  gdy działanie jest naturalną operacją wartości.

---

## 🔧 Wymagania

- **.NET:** 9.0 lub nowsza
- **C#:** 13 (latest features)
- **IDE:** Visual Studio Code, Visual Studio, czy Rider

---

## 📖 Jak Używać Tego Kursu

### Dla Studentów

```bash
# Przejdź do tematu
cd src/10-przeciazenie_operatorow/_01_overloadable_operators

# Przeczytaj temat
cat README.md

# Uruchom przykłady
dotnet run --project code/Program.csproj

# Rozwiąż ćwiczenia
# (zadania w tasks/EXERCISES.md)
```

### Dla Wykładowców

1. Każdy temat ma pełne wyjaśnienia koncepcji
2. Kod może być bezpośrednio pokazywany na wykładzie
3. Diagramy ilustrują kluczowe pojęcia
4. Ćwiczenia mają 3 poziomy trudności
5. Pełny example w Temacie 10

---

## 📊 Ścieżka Nauki

```
Temat 1 (Przegląd)
    ↓
Temat 2 (Relacje między operatorami)
    ↓
Temat 3 (Zasady ogólne)
    ├─────────────────────┐
    ↓                     ↓
Temat 4-6 (Jednoargumentowe)    Temat 7-8 (Binarne)
    ├─────────────────────┤
    ↓
Temat 9 (Konwersje)
    ↓
Temat 10 (Pełny przykład)
    ↓
✓ MASTER Operator Overloading
```

---

## 🌟 Nowoczesne Cechy C#

Kurs wykorzystuje:
- **C# 9:** Records, init-only properties
- **C# 8:** Nullable reference types
- **C# 11:** Required members, raw string literals
- **C# 12:** Collection expressions
- **Latest:** Best practices i patterns

---

## 🏗️ Struktura Modułu

```
src/10-przeciazenie_operatorow/
├── README.md                                    (ten plik)
├── _01_overloadable_operators/
│   ├── README.md
│   ├── code/Program.cs + .csproj
│   ├── diagrams/diagrams.md
│   └── tasks/EXERCISES.md
├── _02_indirect_operators/
├── _03_operator_definition_rules/
├── _04_unary_arithmetic/
├── _05_unary_increment_decrement/
├── _06_unary_true_false/
├── _07_relational_operators/
├── _08_binary_operators/
├── _09_conversion_operators/
└── _10_real_world_example/
```

---

## 📚 Referencje

### Microsoft Documentation
- [Operator Overloading in C#](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/operator-overloading)
- [Operator Precedence](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/)
- [User-defined conversion operators](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/user-defined-conversion-operators)

### Najlepsze Praktyki
- [C# Operator Overloading Guidelines](https://learn.microsoft.com/en-us/dotnet/fundamentals/coding-style/coding-conventions)
- [API Design Guidelines](https://learn.microsoft.com/en-us/dotnet/standard/design-guidelines/operator-overloads)

---

## 🚀 Szybki Start

Przejdź do Tematu 1:
```bash
cd _01_overloadable_operators
dotnet run --project code/Program.csproj
```

---

## 💡 Kluczowe Koncepty (Preview)

### Przeciążanie Operatorów

Liczbę zespoloną można przedstawić jako parę: część rzeczywistą i urojoną.
Dodając dwie takie liczby, dodajemy osobno obie części. Poniższy przykład
używa też `!` jako testu zera: jest to decyzja autora typu, a nie automatyczna
reguła C#.

```csharp
public record Complex(double Real, double Imaginary)
{
    // Przeciążenie operatora +
    public static Complex operator +(Complex a, Complex b)
        => new(a.Real + b.Real, a.Imaginary + b.Imaginary);
    
    // Przeciążenie operatora !
    public static bool operator !(Complex c)
        => c.Real == 0 && c.Imaginary == 0;
}

// Użycie
var z1 = new Complex(1, 2);
var z2 = new Complex(3, 4);
var sum = z1 + z2;  // [4, 6]
if (!z1) Console.WriteLine("Zero!");
```

---

## 📝 Notatki Implementacyjne

### Ograniczenia

- ❌ Nie można przeciążać przypisania `=`, dostępu do członka `.`, `?.`, `??`,
  `??=`, `=>` ani operatora `as`.
- ❌ Nie można bezpośrednio zadeklarować `&&` i `||`; mogą korzystać z
  przeciążonych `&`/`|` oraz `true`/`false`, jeśli typ spełnia reguły języka.
- ❌ Nie można zmieniać precedencji, łączności ani liczby operandów.
- ✅ `+=`, `-=`, `*=`, `/=` i podobne używają odpowiedniego operatora
  binarnego, a następnie przypisania; nie deklaruje się ich osobno.
- ✅ Operatory użytkownika są deklarowane jako `public static` i co najmniej
  jeden operand musi być typem, w którym operator jest deklarowany.
- ✅ Indekser i operator konwersji są osobnymi mechanizmami, mimo podobnej
  składni `[]` i `(T)`.

### Best Practices

1. Przeciążaj wymagane pary (`==`/`!=`, `<`/`>`, `<=`/`>=`,
   `true`/`false`).
2. Implementuj `IEquatable<T>`, `Equals(object?)` i `GetHashCode()` zgodnie
   z `==`; wyjątkiem są typy, np. rekordy, które już generują równość.
3. Dla typów wartości preferuj niezmienność i zwracanie nowego obiektu.
4. Respektuj matematyczne/semantyczne znaczenie operatorów.
5. Nie używaj `implicit`, jeśli konwersja może zaskoczyć, zgubić dane albo
   rzucać wyjątek.
6. Dokumentuj jednostki, tolerancję porównania, zakresy i zachowanie `null`.

---

## ✅ Kontrola Jakości

- [x] Wszystkie 10 tematów zawiera kompletne materiały
- [x] Kod kompiluje się z .NET 9.0+
- [x] Diagramy są w formacie Mermaid
- [x] Ćwiczenia na 3 poziomach (🟢 Basic, 🟡 Intermediate, 🔴 Advanced)
- [x] Referencje do Microsoft Docs
- [x] Nowoczesne C# best practices

---

## 🎓 Licencja i Autorstwo

Materiały edukacyjne  
Wersja: 1.0  
.NET 9.0  
C# 13

---

## 🔗 Przewodnik do Kolejnych Tematów

Po ukończeniu tego kursu, możesz przejść do:
- Interfejsy (src/07-interfejsy_abstrakcje)
- Generyki i kolekcje (src/08-kolecje_generyczne)
- Delegaty i zdarzenia (src/09-delegacje_zdarzenia)
- Async/Await (src/11-async)

## 🧭 Nawigacja

| Przejdź do | Link |
|---|---|
| Temat 1 | [_01_overloadable_operators](_01_overloadable_operators/README.md) |
| Temat 2 | [_02_indirect_operators](_02_indirect_operators/README.md) |
| Temat 3 | [_03_operator_definition_rules](_03_operator_definition_rules/README.md) |
| Temat 4 | [_04_unary_arithmetic](_04_unary_arithmetic/README.md) |
| Temat 5 | [_05_unary_increment_decrement](_05_unary_increment_decrement/README.md) |
| Temat 6 | [_06_unary_true_false](_06_unary_true_false/README.md) |
| Temat 7 | [_07_relational_operators](_07_relational_operators/README.md) |
| Temat 8 | [_08_binary_operators](_08_binary_operators/README.md) |
| Temat 9 | [_09_conversion_operators](_09_conversion_operators/README.md) |
| Temat 10 | [_10_real_world_example](_10_real_world_example/README.md) |
| Poprzedni moduł | [09-delegacje_zdarzenia](../09-delegacje_zdarzenia/README.md) |
| Następny moduł | [11-async](../11-async/README.md) |

---

**Zaloguj się w Github Copilot i przejdź do Tematu 1! 🚀**
