# 2. Ograniczenia Typów Generycznych

## 📌 Cel Tematu

- Zrozumienie klauzuli `where` i wszystkich typów ograniczeń
- `new()` - ograniczenie konstruktora
- Ograniczenia bazowe (klasa bazowa, interfejs)
- Wartość domyślna dla typów generycznych
- Spłycanie typów (type erasure)

## 🎯 Dlaczego Ograniczenia?

Bez ograniczeń, kompilator nie wie jakie operacje są dozwolone na typie `T`:

```csharp
// ❌ Błąd - nie wiadomo, czy T ma metodę CompareTo
public T GetMax<T>(T a, T b)
{
    return a.CompareTo(b) > 0 ? a : b;  // BŁĄD KOMPILACJI!
}
```

Z ograniczeniami:

```csharp
// ✅ OK - T musi implementować IComparable<T>
public T GetMax<T>(T a, T b) where T : IComparable<T>
{
    return a.CompareTo(b) > 0 ? a : b;
}
```

Ograniczenie `where` jest częścią kontraktu API: mówi, jakie typy można
podstawić za `T`, a zarazem jakie członki kompilator pozwala wywołać w
implementacji. Dodawaj tylko te ograniczenia, których naprawdę wymaga kod.
Ograniczenia interfejsowe są przykładem użycia kontraktów opisanych w
[module 07](../../07-interfejsy_abstrakcje/_04_interfaces_intro/README.md).

---

## 📖 Typy Ograniczeń

### 1. Ograniczenie Interfejsu

```csharp
public class SortedList<T> where T : IComparable<T>
{
    public void Sort(List<T> items)
    {
        // T gwarantuje CompareTo dla tego samego typu T
        items.Sort((a, b) => a.CompareTo(b));
    }
}
```

`IComparable<T>` oznacza tutaj „T potrafi porównać się z innym T”. To wymóg
inny niż `IComparer<T>`: ograniczenie mówi, jaką operację zapewnia element,
natomiast komparator jest obiektem strategii przekazywanym do sortowania.
Porównanie obu interfejsów opisuje [temat 4](../_04_comparison_interfaces/README.md).

### 2. Ograniczenie Klasy Bazowej

```csharp
public class EntityRepository<T> where T : Entity
{
    public void Save(T entity)
    {
        if (entity.Id == 0)
            throw new InvalidOperationException("Entity must have ID");
        // Możesz używać właściwości z Entity
        Console.WriteLine($"Saving {entity.Name}...");
    }
}

public class Entity
{
    public int Id { get; set; }
    public string Name { get; set; } = "";
}
```

### 3. Ograniczenie Konstruktora `new()`

```csharp
public class Factory<T> where T : new()
{
    public T Create() => new T();  // Musi mieć bezparametrowy konstruktor
}

public class Configuration { } // publiczny konstruktor bez parametrów jest domyślny

var configurationFactory = new Factory<Configuration>();
Configuration configuration = configurationFactory.Create();
```

`new()` wymaga publicznego konstruktora bez parametrów. Nie pozwala wywołać
konstruktora z argumentami ani wybrać implementacji z kontenera DI. Jeśli
obiekt potrzebuje konfiguracji, zwykle lepsza jest jawna fabryka lub funkcja
tworząca niż ograniczenie `new()`.

### 4. Ograniczenie Klasy (Reference Type)

```csharp
public class Repository<T> where T : class
{
    public void Add(T item)
    {
        if (item == null)
            throw new ArgumentNullException(nameof(item));
        // T jest typem referencyjnym
    }
}
```

`class` ogranicza `T` do typów referencyjnych, ale samo nie wyklucza `null`
w każdym kontekście nullable. Przy włączonym nullable reference types zapis
`where T : class` wymaga nie-nullowalnego typu referencyjnego, a
`where T : class?` dopuszcza także nullable reference type. Ograniczenie
`notnull` jest inną możliwością, gdy typ wartościowy też ma być dozwolony.

### 5. Ograniczenie Struktury (Value Type)

```csharp
public class ValueHolder<T> where T : struct
{
    public bool TryGetValue(out T value)
    {
        value = default;
        // T nie może być nullable reference type ani Nullable<T>
        return false;
    }
}
```

`struct` obejmuje typy wartościowe, np. `int` i własne `struct`, lecz wyklucza
`Nullable<T>` (np. `int?`). Jeśli potrzebna jest wartość opcjonalna, użyj
`T?` razem z ograniczeniem `where T : struct`, a nie próbuj podać `int?` jako
samego typu `T`.

### 6. Ograniczenie `notnull` (C# 8+)

```csharp
public class NotNullCache<T> where T : notnull
{
    private Dictionary<T, object> cache = new();
    
    public void Add(T key, object value)
    {
        // T nigdy nie może być null
        cache[key] = value;
    }
}
```

`notnull` dopuszcza typy wartościowe i nie-nullowalne typy referencyjne.
W kontekście nullable jest to przede wszystkim ograniczenie sprawdzane przez
kompilator; naruszenie może być ostrzeżeniem, a nie zawsze błędem runtime.
To wymaganie jest przydatne np. dla kluczy `Dictionary<TKey, TValue>`, które
nie mogą być `null`.

### 7. Kombinacja Ograniczeń

```csharp
public class Entity
{
    public int Id { get; set; }
}

public interface ITimestamped
{
    DateTime CreatedAt { get; set; }
}

// T musi dziedziczyć po Entity, implementować ITimestamped i mieć new()
public class AuditedRepository<T> 
    where T : Entity, ITimestamped, new()
{
    public T Create()
    {
        var entity = new T();
        entity.CreatedAt = DateTime.Now;
        return entity;
    }
}
```

---

## 💾 Wartość Domyślna dla Typów Generycznych

### Operator `default`

```csharp
public T GetValueOrDefault<T>(T? value, T? defaultValue)
    where T : class
{
    return value ?? defaultValue;
}

// Dla typów wartościowych użyj Nullable<T>
public T GetValueOrDefault<T>(T? value, T defaultValue)
    where T : struct
{
    return value ?? defaultValue;
}

// Wartość domyślna typu generycznego
public T GetDefault<T>()
{
    return default!;  // ! wycisza ostrzeżenie nullable, nie zmienia wartości runtime
}
```

`default(T)` (lub krótsze `default`) zależy od podstawionego typu: dla `int`
to `0`, dla `bool` `false`, dla typu referencyjnego `null`, a dla struktury
wartość złożona z domyślnych wartości jej pól. Nie traktuj go automatycznie
jako „brak wartości” - zero może być poprawnym wynikiem. `T?` przy
`where T : struct` oznacza `Nullable<T>`; dla typu referencyjnego nullable
jest adnotacją kontraktu i analizą kompilatora.

### Wyrażenie `default` i nullable

```csharp
public static bool TryParseInt(string input, out int value)
{
    if (int.TryParse(input, out value))
        return true;

    value = default;
    return false;
}
```

Parsowanie tekstu do dowolnego `T` nie może być zrobione przez rzutowanie
`int` na `T`: to różne operacje. Dla generycznego parsowania potrzebny jest
kontrakt parsowania, np. `IParsable<T>` (C# 11), albo przekazana funkcja
parsująca.

---

## 🔄 Reprezentacja generyków w .NET (a type erasure)

C#/.NET nie stosuje type erasure w taki sposób jak Java: zamknięty typ
generyczny zachowuje argument typu, który można odczytać przez refleksję.
Nie oznacza to jednak, że CLR generuje osobną kopię kodu dla każdego typu
referencyjnego. Zwykle kod dla typów referencyjnych jest współdzielony, a
typy wartościowe mogą otrzymywać specjalizowane implementacje.

```csharp
// To różne zamknięte typy generyczne, mimo wspólnej definicji List<T>
List<int> ints = new();
List<string> strings = new();
List<Dog> dogs = new();

Console.WriteLine(ints.GetType() == strings.GetType());  // false
Console.WriteLine(ints.GetType().IsGenericType);  // true
Console.WriteLine(ints.GetType().GetGenericArguments()[0]);  // System.Int32
```

W praktyce refleksja widzi `List<int>` i `List<string>` jako osobne zamknięte
typy. Mechanizm implementacji kodu jest szczegółem CLR i nie powinien być
utożsamiany z „osobnym źródłem” lub osobną ręcznie napisaną klasą dla każdego
`T`.

---

## 🧩 Praktyczne Przykłady

### 1. Fabryka z ograniczeniem `new()`

```csharp
public interface IService { }

public class ServiceFactory<T> where T : class, IService, new()
{
    public T Create()
    {
        return new T();
    }
}

public class UserService : IService { }

var factory = new ServiceFactory<UserService>();
var service = factory.Create();
```

To prosta fabryka, a nie pełny kontener DI ani wzorzec Service Locator.
Ograniczenie `new()` oznacza, że fabryka nie potrafi przekazać zależności
konstruktora. W aplikacjach, gdzie usługi mają zależności, jawna fabryka lub
DI przez konstruktor są zwykle właściwsze.

### 2. Walidacja i Serializacja

```csharp
public interface IValidatable
{
    bool IsValid();
}

public class Validator<T> where T : class, IValidatable
{
    public bool Validate(T entity)
    {
        if (entity == null)
            return false;
        return entity.IsValid();
    }
}
```

### 3. Constraint Chaining

```csharp
public abstract class Animal
{
    public string Name { get; set; } = "";
}

public class AnimalCare<T> where T : Animal, new()
{
    public T CreateAnimal(string name)
    {
        return new T { Name = name };
    }
}
```

---

## 🆕 Nowoczesne Cechy (C# 9+)

### Record z Ograniczeniami

```csharp
public record Repository<T>(List<T> Items) 
    where T : class
{
    public int Count => Items.Count;
}
```

### Generyczny członek interfejsu

```csharp
public interface ITransformer<T>
{
    TResult Transform<TResult>(T value) where TResult : class;
}
```

Interfejs i jego implementacja są generyczne względem `T`, a sama metoda ma
dodatkowy parametr typu `TResult`. Ograniczenie na `TResult` pozwala metodzie
zakładać, że wynik jest typem referencyjnym. Nie oznacza to, że metoda jest
wirtualna - generyczność i polimorfizm to niezależne cechy.

---

## 📊 Diagramy Ograniczeń

```mermaid
graph TD
    A["Ograniczenia where T :"]
    
    A --> B1["Interfejs: IComparable<T>"]
    A --> B2["Klasa Bazowa: Entity"]
    A --> B3["new(): new T()"]
    A --> B4["class: typ referencyjny"]
    A --> B5["struct: typ wartościowy"]
    A --> B6["notnull: nigdy null"]
    
    B1 --> C1["T musi implementować interfejs"]
    B2 --> C2["T musi dziedziczyć z klasy"]
    B3 --> C3["T musi mieć bezparametrowy konstruktor"]
    B4 --> C4["T jest typem referencyjnym"]
    B5 --> C5["T jest typem wartościowym"]
    B6 --> C6["T nigdy nie może być null"]
```

---

## 💡 Best Practices

1. **Minimal Constraints** – Używaj dokładnie tylu ograniczeń co trzeba
   ```csharp
   // ✅ OK
   public T GetMax<T>(T a, T b) where T : IComparable<T>
   
   // ❌ Zbyt dużo
   public T GetMax<T>(T a, T b) where T : class, new(), IComparable<T>
   ```

2. **Łączenie Ograniczeń** – Kolejność: klasa, interfejsy, new()
   ```csharp
   // ✅ Poprawna kolejność
   where T : class, IComparable, IEquatable<T>, new()
   ```

3. **Nullable Awareness**
   ```csharp
   // ✅ Lepsze - jawnie obsługujesz null
   public T? GetOrDefault<T>(T? value) where T : class
   ```

`class` w tym przykładzie ogranicza typ do referencji; jeśli brak wartości
ma być reprezentowany przez `null`, uwzględnij konfigurację nullable projektu
i jasno opisz, czy parametr może przyjmować `null`.

---

## 📚 Referencje

- [Docs: Constraints on Type Parameters](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/generics/constraints-on-type-parameters)
- [GitHub: C# Language Proposals](https://github.com/dotnet/csharplang)

---

**Następnie:** [3. IEnumerable i IEnumerator](../_03_ienumerable_ienumerator/README.md)
