# Temat 4: Wyrażenia Lambda i Metody Anonimowe

## 🎯 Cel Tematu

Nauczysz się pisać kod inline z wyrażeniami lambda i metodami anonimowymi - najnowoczesnymi sposobami pracy z delegacjami.

Lambda nie jest osobnym typem. Jest składnią, z której kompilator tworzy
delegatę albo drzewo wyrażeń zależnie od typu docelowego. Dlatego ta sama
lambda może być użyta jako `Func<int, bool>` lub jako
`Expression<Func<int, bool>>`, ale te wartości mają inne zastosowanie.

---

## 📖 Metody Anonimowe (Starsza Składnia)

### Co To Jest Anonymous Method?

```csharp
public delegate int Calculate(int a, int b);

// Metoda anonimowa
Calculate calc = delegate(int x, int y)
{
    int result = x + y;
    return result;
};

Console.WriteLine(calc(5, 3));  // 8
```

### Kiedy Używać?

- Mały kod inline
- Nie powtarzany w innym miejscu
- Alternatywa do lambdy

Metody anonimowe są starszą składnią, ale nadal pozwalają użyć `return`,
instrukcji i `ref`/`out` zgodnie z kontraktem delegaty. Dla nowego kodu lambda
jest zwykle krótsza; nazwanej metody użyj, gdy logika jest dłuższa, powtarzalna
albo wymaga dokumentacji i testów pod własną nazwą.

---

## ⚡ Wyrażenia Lambda (Nowoczesna Składnia)

### Podstawowa Składnia

```csharp
// Jedno-linijkowa
(parameters) => expression;

// Wielolinijkowa
(parameters) => {
    statements;
    return value;
};

// Bez parametrów
() => value;

// Jeden parametr (nawiasy opcjonalne)
x => x * 2;
(x) => x * 2;  // Identyczne

// Jawne typy parametrów są przydatne, gdy kompilator nie może ich wywnioskować
(int x, int y) => x + y;
```

### Przykłady

```csharp
// Proste transformacje
Func<int, int> square = x => x * x;
Func<string, int> length = s => s.Length;
Func<double, double> negate = x => -x;

// Warunki
Func<int, bool> isEven = n => n % 2 == 0;
Func<string, bool> isEmpty = s => string.IsNullOrWhiteSpace(s);

// Wielolinijkowe
Func<int, int> complexCalc = x => {
    int doubled = x * 2;
    int result = doubled + 10;
    return result;
};

// Bez wartości zwracanej (Action)
Action<string> greet = name => Console.WriteLine($"Hello, {name}!");
```

### Closure - Przechwytywanie Zmiennych

```csharp
int multiplier = 10;

// Lambda "pamięta" multiplier
Func<int, int> multiply = x => x * multiplier;

Console.WriteLine(multiply(5));  // 50

// Zmiana multiplier
multiplier = 20;
Console.WriteLine(multiply(5));  // 100 (używa nowej wartości!)
```

Lambda przechwytuje zmienną, nie kopię jej bieżącej wartości. Zmienna lokalna
zostaje utrzymana tak długo, jak długo korzysta z niej delegata. To wygodne,
ale może powodować nieoczekiwane wyniki przy zmiennych zmienianych w pętli lub
przez wiele wątków:

```csharp
var actions = new List<Action>();
for (int i = 0; i < 3; i++)
{
    int copy = i; // osobna zmienna dla każdej iteracji
    actions.Add(() => Console.WriteLine(copy));
}

foreach (var action in actions)
    action(); // 0, 1, 2
```

Jeśli lambda nie powinna niczego przechwytywać, można użyć `static` lambda:
`Func<int, int> doubleValue = static value => value * 2;`. Kompilator
zasygnalizuje wtedy próbę użycia lokalnej zmiennej spoza parametrów.

---

## 🔗 Lambda w LINQ

### Gdzie (Where)

```csharp
var numbers = new[] { 1, 2, 3, 4, 5 };
var evens = numbers.Where(n => n % 2 == 0);
```

### Select (Transformacja)

```csharp
var names = new[] { "alice", "bob", "charlie" };
var upper = names.Select(n => n.ToUpper());
```

### OrderBy

```csharp
var people = new[] { 
    new { Name = "Bob", Age = 25 },
    new { Name = "Alice", Age = 30 }
};
var sorted = people.OrderBy(p => p.Age);
```

### GroupBy

```csharp
var students = new[] {
    new { Name = "Alice", Grade = 'A' },
    new { Name = "Bob", Grade = 'B' },
    new { Name = "Charlie", Grade = 'A' }
};

var grouped = students.GroupBy(s => s.Grade);
foreach (var group in grouped)
{
    Console.WriteLine($"Grade {group.Key}: {group.Count()} students");
}
```

Operatory LINQ przyjmują delegaty i zwykle wykonują lambdy podczas iteracji
wyniku. To łączy ten temat z
[wprowadzeniem do LINQ w module 08](../../08-kolecje_generyczne/_06_linq_introduction/README.md).

### Delegata a drzewo wyrażeń

```csharp
using System.Linq.Expressions;

Func<int, bool> executable = value => value > 10;
Expression<Func<int, bool>> description = value => value > 10;
```

`executable` można wywołać bezpośrednio. `description` przechowuje strukturę
opisującą operację; provider, np. ORM, może ją przeanalizować i przetłumaczyć
na inny język. Drzewo wyrażeń nie oznacza automatycznie szybszego wykonania
oraz nie każda metoda C# daje się przetłumaczyć przez każdy provider.

---

## 🎬 Real-World Patterns

### Pattern: Filter-Map-Reduce

```csharp
var numbers = Enumerable.Range(1, 100);

int result = numbers
    .Where(n => n % 2 == 0)                    // Filter: parzyste
    .Select(n => n * 2)                        // Map: podwój
    .Aggregate(0, (sum, n) => sum + n);        // Reduce: sumuj

Console.WriteLine($"Sum of doubled even numbers: {result}");
```

### Pattern: Event Handler

```csharp
button.Click += (sender, e) =>
{
    MessageBox.Show("Button clicked!");
};

// Równoważnie:
void OnButtonClick(object? sender, EventArgs e)
{
    MessageBox.Show("Button clicked!");
}
button.Click += OnButtonClick;
```

### Pattern: Predicate Chain

```csharp
var isValidUser = (User u) => 
    !string.IsNullOrEmpty(u.Name) &&
    u.Age >= 18 &&
    !u.IsBlocked;
```

### Lambda asynchroniczna

```csharp
Func<int, Task<string>> loadAsync = async id =>
{
    await Task.Delay(10);
    return $"Item {id}";
};

string item = await loadAsync(1);
```

Dla callbacku asynchronicznego preferuj `Func<Task>` lub
`Func<T, Task>`, aby wywołujący mógł oczekiwać zakończenia i obsłużyć wyjątek.
`async void` jest uzasadnione głównie dla handlerów zdarzeń wymaganych przez
sygnaturę `void`; poza tym utrudnia obsługę błędów i testowanie.

---

## 📊 Porównanie: Lambda vs Anonymous vs Named

```csharp
delegate void Notify(string msg);

// 1. Metoda nazwana
public static void LogNotification(string msg)
{
    Console.WriteLine($"[LOG] {msg}");
}
Notify n1 = LogNotification;

// 2. Metoda anonimowa
Notify n2 = delegate(string msg) {
    Console.WriteLine($"[LOG] {msg}");
};

// 3. Lambda (najnowoczesniej)
Notify n3 = msg => Console.WriteLine($"[LOG] {msg}");

// Wszystkie wykonują równoważne zachowanie w tym przykładzie
n1("test");
n2("test");
n3("test");
```

---

## 🔗 Referencje

- [Lambda Expressions - Microsoft Docs](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/lambda-expressions)
- [Anonymous Methods - Microsoft Docs](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/delegates-and-lambdas)

---

## 🔗 Powiązane tematy

- [Predefiniowane delegaty](../_03_predefined_generic_delegates/README.md)
  pokazują praktyczne typy docelowe lambda.
- [Wprowadzenie do LINQ w module 08](../../08-kolecje_generyczne/_06_linq_introduction/README.md)
  pokazuje te lambdy w operatorach `Where`, `Select` i `OrderBy`.
- Handler zdarzenia jest szczególnym miejscem, w którym lambda może mieć
  kontrakt `void`; zasady zdarzeń omawia [temat 5](../_05_events_fundamentals/README.md).

---

## ➡️ Następny Krok

Temat 5: **Zdarzenia - Fundamenty** - praktyczne użycie delegacji
