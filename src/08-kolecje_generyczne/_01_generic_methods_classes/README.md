# 1. Metody i Klasy Generyczne

## 📌 Cel Tematu

Nauczenie się:
- Co to są generyki i dlaczego są potrzebne
- Jak definiować metody i klasy generyczne
- Komponenty generyczne oraz praktyczne zastosowania
- Wariancja typów (`in`, `out`)
- Nowoczesne cechy C# 9+ (records, pattern matching z generaliami)

## 🎯 Dlaczego Generyki?

Generyk parametryzuje deklarację typem, który zostanie wybrany przez kod
używający tej deklaracji. Dzięki temu jedna implementacja może obsługiwać
różne typy, zachowując informację o typie elementu. To ten sam mechanizm,
który wykorzystują interfejsy generyczne, takie jak `IEnumerable<T>`, opisane
dalej w [temacie 3](../_03_ienumerable_ienumerator/README.md).

Przed generykami często używano `object`, aby przechować wartości różnych typów:

```csharp
// ❌ Bez generyk – niebezpieczne
public class Stack
{
    private readonly List<object> items = new();
    
    public void Push(object item) => items.Add(item);

    public object Pop()
    {
        var index = items.Count - 1;
        var item = items[index];
        items.RemoveAt(index);
        return item;
    }
}

// Użycie
Stack stack = new Stack();
stack.Push(42);
int value = (int)stack.Pop();  // Niebezpieczne rzutowanie!
```

Ten szkic zakłada, że stos nie jest pusty i że element na szczycie ma typ
`int`. Dla pustego stosu lub innego typu potrzebna byłaby dodatkowa obsługa
błędu w runtime.

### Ograniczenia podejścia z `object`
- 🔴 **Rzutowanie i błędy runtime** – niezgodny typ może spowodować `InvalidCastException`
- 🔴 **Utrata informacji o typie** – API nie pokazuje, jakiego typu wartość zwraca
- 🔴 **Boxing/unboxing** – występuje przy konwersji typów wartościowych do/z `object`

Boxing nie zachodzi przy każdym użyciu generyka; implementacja generyczna zwykle
unika go dla typów wartościowych.

Z generaliami:

```csharp
// ✅ Z generaliami – bezpieczne
public class Stack<T>
{
    private T[] items;
    
    public void Push(T item) => /* ... */;
    public T Pop() => /* ... */;
}

// Użycie
Stack<int> intStack = new Stack<int>();
intStack.Push(42);
int value = intStack.Pop();  // Bezpieczne, bez rzutowania!
```

### Korzyści:
- ✅ **Bezpieczeństwo typów** – erros w compile-time
- ✅ **Wydajność** – bez boxing/unboxing
- ✅ **Czytelność** – jasne zamiaru kodu

---

## 📖 Metodzie Generyczne

### Składnia Podstawowa

```csharp
public T GetFirst<T>(IReadOnlyList<T> items)
{
    if (items.Count == 0)
        throw new InvalidOperationException("Kolekcja jest pusta");

    return items[0];
}

// Użycie
int[] numbers = [1, 2, 3];
int first = GetFirst(numbers);  // Kompilator wywnioskuje T = int

string[] names = ["Alice", "Bob"];
string firstName = GetFirst(names);  // T = string
```

`T` jest parametrem typu, a nie konkretnym typem. Przy wywołaniu kompilator
zwykle wywnioskuje go z argumentu; można też podać go jawnie, np.
`GetFirst<string>(names)`. Użycie `IReadOnlyList<T>` zamiast `T[]` pozwala
metodzie przyjąć tablice i listy, które udostępniają odczyt indeksowany.

Jeśli metoda może nie znaleźć elementu, kontrakt powinien to jasno wyrażać:
np. przez `TryGet...` z parametrem `out`, albo przez wynik nullable z
odpowiednim ograniczeniem. Samo `default(T)` nie zawsze oznacza „brak” -
dla `int` jest to `0`, a dla referencji `null`.

### Klasy generyczne z wieloma parametrami typów

```csharp
public class Pair<TKey, TValue>
{
    public TKey Key { get; set; }
    public TValue Value { get; set; }
    
    public Pair(TKey key, TValue value)
    {
        Key = key;
        Value = value;
    }
}

// Użycie
var pair = new Pair<string, int>("Alice", 30);
```

### Metoda przekształcająca jeden typ w drugi

```csharp
public static class Converter
{
    public static TOutput Convert<TInput, TOutput>(
        TInput input,
        Func<TInput, TOutput> conversion)
        => conversion(input);
}

// Użycie
int number = Converter.Convert("42", text => int.Parse(text)); // wynik: 42
```

Samo określenie dwóch parametrów typów nie definiuje reguły konwersji.
Przekazana funkcja mówi, jak przekształcić `TInput` w `TOutput`. Przy operacjach
konwersji liczbowej, parsowaniu czy mapowaniu warto korzystać z odpowiedniego
API zamiast zakładać, że dowolny typ można bezpiecznie rzutować na inny.

---

## 🏗️ Klasy Generyczne

### Definicja Prostej Klasy Generycznej

```csharp
public class Repository<T> where T : class
{
    private readonly List<T> items = new();
    
    public void Add(T item) => items.Add(item);
    public void Remove(T item) => items.Remove(item);
    public IReadOnlyList<T> GetAll() => items.AsReadOnly();
    public T? GetByIndex(int index) => index >= 0 && index < items.Count
        ? items[index]
        : null;
}
```

Ograniczenie `where T : class` pozwala zwrócić `null` jako sygnał braku
elementu, ale nie jest potrzebne, jeśli klasa ma obsługiwać także typy
wartościowe. Nazwa `GetByIndex` podkreśla, że ten przykład wyszukuje po
pozycji, a nie po identyfikatorze encji.

### Praktyczny Przykład: Stack<T>

```csharp
public class Stack<T>
{
    private T[] items;
    private int count;
    
    public Stack(int capacity = 10)
    {
        if (capacity <= 0)
            throw new ArgumentOutOfRangeException(nameof(capacity));

        items = new T[capacity];
        count = 0;
    }
    
    public void Push(T item)
    {
        if (count == items.Length)
            Resize();
        items[count++] = item;
    }
    
    public T Pop()
    {
        if (count == 0)
            throw new InvalidOperationException("Stack is empty");
        return items[--count];
    }
    
    public bool IsEmpty => count == 0;
    public int Count => count;
    
    private void Resize()
    {
        T[] newItems = new T[items.Length * 2];
        Array.Copy(items, newItems, count);
        items = newItems;
    }
}

// Użycie
Stack<int> stack = new();
stack.Push(1);
stack.Push(2);
int value = stack.Pop();  // 2
```

---

## 📦 Wariancja Typów

### Kowariantność (`out`)

Kowariantność pozwala użyć sekwencji typu bardziej pochodnego tam, gdzie
oczekiwana jest sekwencja typu bazowego. Jest bezpieczna, bo `IEnumerable<T>`
tylko **zwraca** elementy typu `T` - nie przyjmuje ich do dodania.

```csharp
class Animal { }
class Dog : Animal { }

IEnumerable<Dog> dogs = [new Dog(), new Dog()];
IEnumerable<Animal> animals = dogs; // ✅ IEnumerable<out T>
```

Nie oznacza to, że każdą kolekcję generyczną można przypisać w ten sposób:
`List<Dog>` nie jest `List<Animal>`, ponieważ lista pozwala zarówno odczytywać,
jak i dodawać elementy. Gdyby takie przypisanie było dozwolone, ktoś mógłby
dodać do listy psa obiekt będący tylko `Animal`.

### Kontrawariantność (`in`)

Kontrawariantność pozwala użyć odbiorcy bardziej ogólnego typu tam, gdzie
oczekiwany jest odbiorca typu bardziej szczegółowego. `IComparer<Animal>`
potrafi porównać dwa obiekty `Dog`, bo każdy pies jest zwierzęciem.

```csharp
class Animal { }
class Dog : Animal { }

IComparer<Animal> animalComparer = Comparer<Animal>.Create(
    (_, _) => 0);
IComparer<Dog> dogComparer = animalComparer; // ✅ IComparer<in T>
```

Nie można odwrócić tego przypisania: komparator, który zna wyłącznie `Dog`,
niekoniecznie potrafi porównać dowolne `Animal`. Wariancja dotyczy interfejsów
i delegatów, a konwersje wymagają relacji dziedziczenia między typami
referencyjnymi.

### Kiedy wariancja nie zadziała?

```csharp
IEnumerable<string> strings = ["a", "b"];
// IEnumerable<object> objects = strings; // ✅ string jest typem referencyjnym

IEnumerable<int> numbers = [1, 2, 3];
// IEnumerable<object> boxedNumbers = numbers; // ❌ brak wariancji dla value types
```

Wariantowe konwersje nie wykonują konwersji elementów ani boxing każdego
elementu na żądanie. Typy wartościowe (`int`, `double`, struktury) nie korzystają
z kowariancji/kontrawariancji w ten sposób.

---

## 🆕 Nowoczesne Cechy C# 9+

### Records z Typami Generycznymi

```csharp
// C# 9 – records z typami generycznymi
public record Box<T>(T Content);

// Użycie
var intBox = new Box<int>(42);
var stringBox = new Box<string>("Hello");

// Odczyt właściwości pozycyjnej
var content = intBox.Content;
```

Record to typ przeznaczony do przechowywania danych. Dla `Box<T>` kompilator
generuje konstruktor przyjmujący `Content`, właściwość `init` (publiczny odczyt
i ustawienie tylko podczas tworzenia), `ToString`, `GetHashCode` oraz porównanie
równości oparte na wartościach pól. Parametr typu `T` nie zmienia tych reguł:
`Box<int>` i `Box<string>` powstają z jednej deklaracji, ale po zamknięciu typem
są odrębnymi typami, a równość uwzględnia ich typ rzeczywisty.

Równość recordów jest równością wartości, a nie referencji, i działa też dla
typów wartościowych bez rzutowania. Wyrażenie `with` tworzy kopię z podmienionymi
właściwościami, więc nie trzeba pisać ręcznego klonowania:

```csharp
var original = new Box<int>(42);
var copy = original with { Content = 43 };

bool same = original == new Box<int>(42);  // true – ta sama zawartość
bool other = original == copy;             // false – inne wartości
// var wrong = original == new Box<long>(42); // ❌ inny zamknięty typ, brak operatora ==
```

Record może deklarować ograniczenia typu i dodatkowe składowe, np.
`public record Result<T>(bool Success, T? Value) where T : class;`, dzięki czemu
generyczne recordy sprawdzają się jako wyniki operacji, DTO czy opakowania
wartości. Jeżeli `null` ma oznaczać brak danych, ograniczenie `where T : class`
jest konieczne - bez niego `T?` nie gwarantuje nullowalności. Od C# 10 ten sam
zapis działa również dla `record struct`, który nie obsługuje dziedziczenia,
a jego `with` kopiuje dane bez alokacji na stercie.

### Metody asynchroniczne generyczne

```csharp
public async Task<T?> FetchData<T>(HttpClient client, string url)
    where T : class
{
    using var response = await client.GetAsync(url);
    response.EnsureSuccessStatusCode();
    var json = await response.Content.ReadAsStringAsync();
    return JsonSerializer.Deserialize<T>(json);
}
```

`Task<T>` przenosi typ wyniku operacji asynchronicznej; generyczność nie zmienia
zasad `async`/`await`. `HttpClient` jest przekazywany do metody, zamiast tworzyć
nową instancję przy każdym żądaniu.

---

## 🔧 Praktyczne Zastosowania

### 1. Repository Pattern

```csharp
public interface IEntity
{
    int Id { get; }
}

public class GenericRepository<T> where T : class, IEntity
{
    private readonly List<T> _entities = [];

    public T? GetById(int id) => _entities.FirstOrDefault(entity => entity.Id == id);
    public IReadOnlyList<T> GetAll() => _entities.AsReadOnly();
    public void Add(T entity) => _entities.Add(entity);
}

public class User : IEntity
{
    public int Id { get; init; }
    public string Name { get; init; } = "";
}
```

Ograniczenie `IEntity` daje repozytorium dostęp do `Id`, a `class` pozwala
zwrócić `null`, gdy elementu nie ma. To przykład pokazujący, jak klasa
generyczna reużywa implementację, a ograniczenie typu definiuje wymagany
kontrakt. Zastosowanie ograniczeń jest dokładniej opisane w
[temacie 2](../_02_generic_constraints/README.md).

### 2. Factory Pattern

```csharp
public class Factory<T> where T : class, new()
{
    public T Create() => new T();
    
    public T CreateWithInitialization(Action<T> initialize)
    {
        var instance = new T();
        initialize(instance);
        return instance;
    }
}

// Użycie
var factory = new Factory<Person>();
var person = factory.Create();
```

### 3. Builder Pattern

```csharp
public sealed class Builder<T>
{
    private readonly Func<T> _factory;
    private readonly List<Action<T>> _configuration = [];
    
    public Builder(Func<T> factory) => _factory = factory;

    public Builder<T> Configure(Action<T> action)
    {
        _configuration.Add(action);
        return this;
    }

    public T Build()
    {
        var instance = _factory();
        foreach (var configure in _configuration)
            configure(instance);
        return instance;
    }
}
```

W tym wariancie builder przechowuje fabrykę i kroki konfiguracji, a nie nazwy
właściwości do ustawiania przez refleksję. Przekazanie `Func<T>` pozwala
tworzyć typy wymagające argumentów konstruktora, bez ograniczenia `new()`.

---

## 📊 Diagramy

### Hierarchia Generyk

```mermaid
graph TD
    A["Generyki w C#"]
    B["Metody Generyczne"]
    C["Klasy Generyczne"]
    D["Interfejsy Generyczne"]
    E["Struktury Generyczne"]
    
    A --> B
    A --> C
    A --> D
    A --> E
    
    B --> B1["public T Method<T>(T param)"]
    B --> B2["public void Swap<T>(ref T a, ref T b)"]
    
    C --> C1["public class Stack<T>"]
    C --> C2["public class Dictionary<K,V>"]
    
    D --> D1["public interface IEnumerable<out T>"]
    D --> D2["public interface IComparer<in T>"]
    
    E --> E1["public struct Pair<T,U>"]
```

### Wariancja Typów

```mermaid
graph LR
    subgraph INV["Invariant - List&lt;T&gt;"]
        IP["class Circle : Shape"]
        I1["List&lt;Circle&gt;<br/>circleList<br/>lista Circle"] -. "❌ nie można przypisać" .- I2["List&lt;Shape&gt;<br/>shapeList<br/>lista Shape"]
        IP -. "argument T" .-> I1
        IP -. "argument T" .-> I2
    end

    subgraph COV["Kowariantny - IEnumerable&lt;out T&gt;"]
        KP["class Dog : Animal"]
        K1["IEnumerable&lt;Dog&gt;<br/>dogs<br/>sekwencja Dog"] -->|"✅ przypisanie"| K2["IEnumerable&lt;Animal&gt;<br/>animals<br/>sekwencja Animal"]
        KP -. "argument T" .-> K1
        KP -. "argument T" .-> K2
    end

    subgraph CONTRA["Kontrawariantny - IComparer&lt;in T&gt;"]
        NP["class Car : Vehicle"]
        N1["IComparer&lt;Vehicle&gt;<br/>vehicleComparer<br/>porównuje Vehicle"] -->|"✅ przypisanie"| N2["IComparer&lt;Car&gt;<br/>carComparer<br/>porównuje Car"]
        NP -. "argument T" .-> N1
        NP -. "argument T" .-> N2
    end
```

Każda gałąź używa osobnej pary typów, żeby nie sugerować, że te same nazwy
parametrów typu muszą pojawiać się we wszystkich przykładach. Linie kropkowane
od deklaracji klasy do zamkniętych typów generycznych oznaczają, że klasa jest
argumentem parametru `T` (np. `Circle` w `List<Circle>`); nie oznaczają
dziedziczenia ani implementowania danego interfejsu. Dziedziczenie zachodzi
między klasami w danej gałęzi: `Circle : Shape`, `Dog : Animal` albo
`Car : Vehicle`. Strzałka ciągła oznacza dozwolone przypisanie w stronę, w
którą wskazuje - od typu wartości do typu zmiennej, np.
`IEnumerable<Animal> animals = dogs;`. Kreska przerywana między typami
generycznymi oznacza, że przypisania nie ma w żadną stronę, a nie że typy są
„prawie równe”.

- **Invariant (`List<T>`)** - `List<Circle>` i `List<Shape>` to dwa
  niepowiązane typy, mimo że `Circle` dziedziczy po `Shape`. Lista pozwala
  dodawać elementy, więc konwersja w którąkolwiek stronę złamałaby
  bezpieczeństwo typów. Ani `List<Shape> shapeList = circleList;`, ani
  przypisanie w przeciwną stronę nie jest dozwolone.
- **Kowariantny (`IEnumerable<out T>`)** - przypisanie idzie **zgodnie**
  z dziedziczeniem (`Dog` → `Animal`), bo `T` występuje tylko na wyjściu:
  sekwencję psów można czytać jak sekwencję zwierząt:
  `IEnumerable<Animal> animals = dogs;`.
- **Kontrawariantny (`IComparer<in T>`)** - przypisanie idzie **przeciwnie**
  do dziedziczenia (`Vehicle` → `Car`), bo `T` występuje tylko na wejściu:
  `IComparer<Vehicle>` (`vehicleComparer`) może być użyty jako
  `IComparer<Car>` (`carComparer`), bo komparator przyjmujący dowolne
  `Vehicle` potrafi porównać również `Car`. Zapis przypisania:
  `IComparer<Car> carComparer = vehicleComparer;`.

---

## 💡 Best Practices

1. **Nazewnictwo** – Używaj `T` dla pojedynczego parametru typu; dla wielu wybieraj nazwy opisowe
   ```csharp
   public class Dictionary<TKey, TValue>  // ✅ Czytelne
   public class Pair<T, U>                // ❌ Mniej jasne
   ```

2. **Constraints** – Zawsze dodaj właściwe ograniczenia
   ```csharp
   public T GetMax<T>(T a, T b) where T : IComparable<T>  // ✅
   ```

3. **Nested Generics** – Ostrożnie zagnieżdżaj
   ```csharp
   Dictionary<string, List<Dictionary<int, string>>>  // Czytalne?
   ```

4. **Performance** – Unikaj boxing dla value types
   ```csharp
   // ✅ Bezpieczne dla value types
   T value = default(T);
   ```

5. **Kontrakt wyniku** – Nie używaj `default(T)` jako oznaczenia braku bez przemyślenia; `0` lub `false` mogą być prawidłowymi wartościami.
6. **Ograniczenia tylko wtedy, gdy są potrzebne** – `where` powinno umożliwiać konkretną operację albo wyrażać rzeczywisty wymóg typu; zobacz [temat 2](../_02_generic_constraints/README.md).

Warto też znać różnicę między wariancją (konwersją między zgodnymi typami
generycznymi) a przeciążeniem metod lub rzutowaniem. Podstawowe reguły
dziedziczenia i konwersji typów omawia [moduł 07](../../07-interfejsy_abstrakcje/_06_casting_operators/README.md).

Powiązane: [ograniczenia typów](../_02_generic_constraints/README.md),
[`IEnumerable<T>`](../_03_ienumerable_ienumerator/README.md) i
[kolekcje generyczne](../_05_collections_overview/README.md).

---

## 📚 Referencje

- [Microsoft Docs: Generics](https://learn.microsoft.com/en-us/dotnet/standard/generics/)
- [C# Variance](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/concepts/covariance-contravariance/)
- [.NET Performance Guide](https://github.com/dotnet/performance)

---

**Następnie:** Przejdź do tematu [2. Ograniczenia Typów Generycznych](../_02_generic_constraints/README.md)
