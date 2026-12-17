# Temat 2: Delegacje - Definicja i Składnia

## 🎯 Cel Tematu

Nauczysz się **HOW** - jak deklarować, instancjować i wywoływać delegacje. Przejdziemy od teorii do praktyki.

### Słowa Kluczowe
- Deklaracja delegacji (`delegate` keyword)
- Instancjowanie delegacji
- Odwoływanie (`Invoke`)
- Multicast (`+=`, `-=`)
- Variance (in, out)

---

## 📖 Deklaracja Delegacji

Deklaracja delegaty nie tworzy jeszcze metody ani nie uruchamia kodu. Tworzy
nowy typ, którego sygnatura jest częścią kontraktu: metoda przypisana później
musi mieć zgodne parametry i typ zwracany. Delegata może wskazywać metodę
statyczną, metodę instancji albo funkcję lambda.

### Składnia Podstawowa

```csharp
// Deklaracja delegacji
public delegate <return-type> <delegate-name>(<parameters>);

// Przykłady
public delegate void NotifyDelegate(string message);           // Bez zwracanej wartości
public delegate int MathDelegate(int a, int b);                // Ze zwracaną wartością
public delegate bool FilterDelegate(string text);              // Zwraca bool
public delegate void AsyncDelegate(string url, int timeout);   // Wiele parametrów
```

### Delegacja w Namespace

```csharp
namespace MyApp
{
    // Delegacja na poziomie namespace - widoczna wszędzie
    public delegate void EventHandler(string message);
    
    public class MyClass
    {
        // Delegacja wewnątrz klasy - tylko tutaj widoczna
        public delegate void InnerDelegate(int value);
    }
}
```

### Accessibility Modifiers

```csharp
public delegate void PublicDelegate(int x);        // Widoczna wszędzie
private delegate void PrivateDelegate(int x);      // Tylko w tej klasie
internal delegate void InternalDelegate(int x);    // Tylko w tym assembly
protected delegate void ProtectedDelegate(int x);  // W klasie i w klasach pochodnych
```

---

## 🔧 Instancjowanie Delegacji

### Metoda 1: Przypisanie Nazwanej Metody

```csharp
public class Calculator
{
    public delegate int MathOp(int a, int b);
    
    // Metoda z odpowiednim podpisem
    public static int Add(int a, int b) => a + b;
    public static int Multiply(int a, int b) => a * b;
    
    public static void Main()
    {
        // Przypisz istniejącą metodę (konwersja grupy metod)
        MathOp op1 = Add;
        MathOp op2 = Multiply;
        
        Console.WriteLine($"5 + 3 = {op1(5, 3)}");      // Output: 8
        Console.WriteLine($"5 * 3 = {op2(5, 3)}");      // Output: 15
    }
}
```

### Metoda 2: Anonimowa Metoda

```csharp
public delegate int MathOp(int a, int b);

MathOp operation = delegate(int x, int y)
{
    Console.WriteLine($"Executing with {x} and {y}");
    return x + y;
};

Console.WriteLine(operation(5, 3));  // Output: Executing with 5 and 3 / 8
```

### Metoda 3: Wyrażenie Lambda

```csharp
public delegate int MathOp(int a, int b);

// Jedno-linijkowa lambda
MathOp add = (x, y) => x + y;

// Wielolinijkowa lambda
MathOp subtract = (x, y) =>
{
    int result = x - y;
    Console.WriteLine($"Subtraction result: {result}");
    return result;
};

Console.WriteLine(add(10, 5));          // 15
Console.WriteLine(subtract(10, 5));     // 5
```

### Porównanie Metod

```csharp
public delegate int Op(int a, int b);

// 1. Metoda nazwana
public static int Named(int x, int y) => x + y;
Op m1 = Named;

// 2. Anonimowa metoda
Op m2 = delegate(int x, int y) { return x + y; };

// 3. Lambda (najnowoczesniej)
Op m3 = (x, y) => x + y;

// Wszystkie dają ten sam wynik dla tego przykładu
Console.WriteLine(m1(5, 3));  // 8
Console.WriteLine(m2(5, 3));  // 8
Console.WriteLine(m3(5, 3));  // 8
```

Metoda nazwana jest najlepsza, gdy zachowanie ma własną nazwę, dokumentację
lub będzie używane w wielu miejscach. Lambda i metoda anonimowa są wygodne dla
krótkiej logiki lokalnej. Wszystkie trzy formy tworzą obiekt zgodny z typem
delegaty, ale mogą różnić się czytelnością i tym, czy tworzą domknięcie.

---

## 📞 Wywoływanie Delegacji

### Metoda 1: Bezpośrednie Wywołanie

```csharp
public delegate void Greeting(string name);

Greeting greet = name => Console.WriteLine($"Hello, {name}!");

// Bezpośrednie wywołanie
greet("Alice");
```

### Metoda 2: Metoda `Invoke()`

```csharp
public delegate void Greeting(string name);

Greeting greet = name => Console.WriteLine($"Hello, {name}!");

// Jawne użycie Invoke
greet.Invoke("Bob");  // Tożsame z greet("Bob")
```

### Metoda 3: Sprawdzenie Null

```csharp
public delegate void Notify(string message);

Notify? notifier = null;  // Nullable delegate

// ❌ Błąd - NullReferenceException
// notifier("Error!");

// ✅ Bezpieczne
notifier?.Invoke("Message");  // Nic się nie stanie jeśli null

// Alternatywa
if (notifier != null)
{
    notifier("Message");
}
```

Delegata może być `null`, jeśli nie przypisano jej żadnej metody. Operator
`?.Invoke(...)` wywołuje ją tylko wtedy, gdy istnieje. W kodzie, który wymaga
callbacku, lepiej odrzucić `null` przez `ArgumentNullException.ThrowIfNull`
niż cicho pominąć operację.

---

## 🔗 Multicast Delegates

### Łączenie Delegacji - Operator `+=`

```csharp
public delegate void Logger(string message);

void ConsoleLog(string msg) => Console.WriteLine($"[CONSOLE] {msg}");
void FileLog(string msg) => Console.WriteLine($"[FILE] {msg}");

Logger loggers = null!;

// Dodaj pierwszy logger
loggers += ConsoleLog;

// Dodaj kolejny logger
loggers += FileLog;

// Teraz zawiera oba loggers
loggers("System started");
// Output:
// [CONSOLE] System started
// [FILE] System started
```

### Usuwanie Delegacji - Operator `-=`

```csharp
public delegate void Logger(string message);

Logger? log = null;
Logger log1 = m => Console.WriteLine($"Log1: {m}");
Logger log2 = m => Console.WriteLine($"Log2: {m}");
Logger log3 = m => Console.WriteLine($"Log3: {m}");
log += log1;
log += log2;
log += log3;

Console.WriteLine("=== All Loggers ===");
log?.Invoke("Event happened");

// Usuń drugiego loggera - użyj tej samej referencji delegaty
log -= log2;

Console.WriteLine("\n=== After Removing Log2 ===");
log?.Invoke("Another event");
```

### Prawidłowy Multicast

```csharp
public delegate void Notify(string msg);

// Zmienne dla referencji
void Handler1(string msg) => Console.WriteLine($"Handler 1: {msg}");
void Handler2(string msg) => Console.WriteLine($"Handler 2: {msg}");
void Handler3(string msg) => Console.WriteLine($"Handler 3: {msg}");

Notify notifier = null!;
notifier += Handler1;
notifier += Handler2;
notifier += Handler3;

notifier("Event 1");
// Handler 1: Event 1
// Handler 2: Event 1
// Handler 3: Event 1

// Usuń drugiego handlera
notifier -= Handler2;

notifier("Event 2");
// Handler 1: Event 2
// Handler 3: Event 2 (Handler 2 missing)
```

### Kolejność Wykonania

```csharp
public delegate int Operation(int a, int b);

Operation ops = null!;

ops += (x, y) => { Console.WriteLine("First"); return x + y; };
ops += (x, y) => { Console.WriteLine("Second"); return x * y; };
ops += (x, y) => { Console.WriteLine("Third"); return x - y; };

int result = ops(5, 3);

// Output:
// First
// Second
// Third
// Result (ostatnia zwrócona wartość): 2 (5 - 3)
```

Delegata multicast przechowuje listę wywołań i uruchamia je sekwencyjnie,
zwykle w kolejności dodania. Dla delegaty zwracającej wynik zachowany zostaje
wynik **ostatniego** handlera - wcześniejsze wyniki są obliczone, ale
nadpisane. Jeśli jeden handler zgłosi wyjątek, standardowe wywołanie przerywa
przechodzenie do kolejnych handlerów. Gdy potrzebujesz niezależnie obsłużyć
błędy lub zebrać wyniki wszystkich operacji, przejdź po
`GetInvocationList()` i zdefiniuj własną politykę.

Multicast nie jest automatycznie potokiem transformacji. Dla kroków typu
`string -> string` użyj listy delegat i przekaż wynik jednego kroku do
następnego:

```csharp
var steps = new List<Func<string, string>>
{
    text => text.Trim(),
    text => text.ToUpperInvariant()
};

var result = steps.Aggregate("  hello  ",
    (current, step) => step(current)); // "HELLO"
```

---

## 🔀 Variance w Delegacjach

### Covariance (Out)

```csharp
public delegate T AnimalFactory<out T>();

public class Animal { }
public class Dog : Animal { }

AnimalFactory<Dog> createDog = () => new Dog();
AnimalFactory<Animal> createAnimal = createDog; // ✅ out T

// Każdy Dog jest Animal, więc fabryka psa może być użyta jako fabryka Animal
```

### Contravariance (In)

```csharp
public delegate void Process<in T>(T value);

public class Animal { }
public class Dog : Animal { }

Process<Animal> processAnimal =
    animal => Console.WriteLine("Processing an animal");
Process<Dog> processDog = processAnimal; // ✅ in T
```

`processAnimal` potrafi obsłużyć każdego `Animal`, więc bezpiecznie obsłuży
również `Dog`. Odwrotne przypisanie nie byłoby bezpieczne: handler znający
wyłącznie `Dog` nie musi umieć obsłużyć dowolnego `Animal`.

Wariancja działa dla zgodnych typów referencyjnych i tylko wtedy, gdy parametry
typu są używane zgodnie z `in`/`out`. To te same reguły, które występują przy
`IEnumerable<out T>` i `IComparer<in T>` w
[module 08](../../08-kolecje_generyczne/_01_generic_methods_classes/README.md).

---

## 🎬 Real-World Patterns

### Pattern: Event Handler

```csharp
public class Button
{
    public event EventHandler? Clicked;
    
    public void Click()
    {
        Clicked?.Invoke(this, EventArgs.Empty);
    }
}
```

`EventHandler` jest już predefiniowaną delegatą w .NET, więc nie trzeba
deklarować jej ponownie. Zwykła deklaracja `event` ukrywa wewnętrzny delegat:
kod spoza `Button` może użyć tylko `+=` i `-=`, natomiast `Button` jako
publisher może wywołać `Clicked`.

### Pattern: Func vs Action

```csharp
// Action i Func są już zdefiniowane w System
Action log = () => Console.WriteLine("Logged");
Action<string> print = message => Console.WriteLine(message);

Func<int, int> square = value => value * value;
Func<int, string> format = value => $"Value: {value}";
```

`Action` opisuje procedurę bez wyniku, `Func` ma wynik określony przez ostatni
parametr typu. `Predicate<T>` jest wyspecjalizowaną delegatą zwracającą
`bool`; `Func<T, bool>` może opisać podobną funkcję, ale konkretne API może
wymagać jednego z tych typów.

---

## 📊 Podsumowanie: Delegacje Step-by-Step

```
1. DEKLARACJA
   public delegate <return-type> <name>(<params>);

2. INSTANCJOWANIE
   - Metoda nazwana: delegate_var = MethodName;
   - Anonimowa: delegate_var = delegate(params) { };
   - Lambda: delegate_var = (params) => expression;

3. ODWOŁYWANIE
   - Bezpośrednie: delegate_var(args);
   - Invoke: delegate_var.Invoke(args);
   - Bezpieczne: delegate_var?.Invoke(args);

4. MULTICAST
   - Dodaj: delegate_var += handler;
   - Usuń: delegate_var -= handler;
   - Wszystkie odpalane sekwencyjnie
```

### Delegata a metoda

Metoda jest członkiem typu i ma implementację. Delegata jest wartością, którą
można przechowywać, przekazywać, łączyć i wywoływać później. Do metody można
przypisać delegatę tylko wtedy, gdy sygnatury są zgodne (z uwzględnieniem
dozwolonej wariancji i konwersji referencji).

---

## 🔗 Referencje

- [Delegates - Microsoft Docs](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/types/delegates)
- [Action, Func, Predicate](https://learn.microsoft.com/en-us/dotnet/api/system.action)
- [Covariance and Contravariance](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/functional/delegates-type-safety)

---

## 🔗 Powiązane tematy

- [Predefiniowane delegaty](../_03_predefined_generic_delegates/README.md)
  pokazują, kiedy zamiast własnego typu użyć `Action`, `Func` lub `Predicate`.
- [Lambda i metody anonimowe](../_04_lambda_anonymous/README.md) rozwijają
  składnię funkcji przekazywanych do delegat.
- Ograniczenie `event` względem publicznej delegaty poznasz w
  [temacie 5](../_05_events_fundamentals/README.md).

---

## ➡️ Następny Krok

Temat 3: **Predefiniowane Delegacje Generyczne** - poznasz `Action<T>` i `Func<T>`
