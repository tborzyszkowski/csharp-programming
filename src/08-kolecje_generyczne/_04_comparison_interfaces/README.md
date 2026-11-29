# 4. Interfejsy Porównania Obiektów

## 📌 Cel Tematu

- `IComparable<T>` - porównywanie dla sortowania
- `IComparer<T>` - elastyczne strategie porównywania
- `IEquatable<T>` - równość obiektów
- Case studies: sortowanie złożonych obiektów

## 🎯 IComparable<T> vs IComparer<T>

Sortowanie wymaga reguły, która odpowie na pytanie, czy element A jest przed,
po czy na tej samej pozycji co element B. Kontrakt porównania zwraca liczbę
ujemną, zero albo dodatnią - nie należy zakładać, że zwróci dokładnie `-1`,
`0` lub `1`.

### `IComparable<T>` - naturalne porównanie

Typ implementuje `IComparable<T>`, gdy ma jeden sensowny, naturalny porządek.
Przykładowo liczby porządkuje się liczbowo, a pracowników można domyślnie
porządkować po nazwisku:

```csharp
public interface IComparable<in T>
{
    int CompareTo(T? other);
}

// Zwraca:
// < 0: this sortuje się przed other
// = 0: this i other są równoważne w porządku
// > 0: this sortuje się po other
```

Wynik `0` oznacza równoważność według porządku, a niekoniecznie równość
według `Equals`. Na przykład dwa obiekty mogą sortować się obok siebie po
nazwie, ale nadal różnić się identyfikatorem.

**Implementacja:**

```csharp
public class Person : IComparable<Person>
{
    public string Name { get; set; } = "";
    public int Age { get; set; }
    
    public int CompareTo(Person? other)
    {
        if (other is null) return 1;
        return this.Name.CompareTo(other.Name);  // Sortuj po nazwie
    }
}

// Użycie
var people = new List<Person> { ... };
people.Sort();  // Używa CompareTo
```

`CompareTo` powinno zwrócić wynik spójny i uporządkowany. Gdy `other` jest
`null`, przykładowa implementacja traktuje bieżący obiekt jako większy. Dla
typów wartościowych obsługa `null` nie jest potrzebna.

### `IComparer<T>` - elastyczne porównanie

`IComparer<T>` oddziela regułę porządkowania od typu porównywanych obiektów.
Jest przydatny, gdy istnieje kilka sensownych porządków, np. po wieku, nazwie
lub dacie:

```csharp
public interface IComparer<in T>
{
    int Compare(T? x, T? y);
}

// Implementacja
public class PersonAgeComparer : IComparer<Person>
{
    public int Compare(Person? x, Person? y)
    {
        if (ReferenceEquals(x, y)) return 0;
        if (x is null) return -1;
        if (y is null) return 1;
        return x.Age.CompareTo(y.Age);
    }
}

// Użycie
var people = new List<Person> { ... };
people.Sort(new PersonAgeComparer());  // Sortuj po wieku
```

Zwrócenie `0` dla każdej pary, w której jeden element jest `null`, byłoby
błędne: komparator uznałby różne elementy za równe w porządku. Ustal i
konsekwentnie stosuj obsługę `null` albo użyj gotowej klasy
`Comparer<T>.Create(...)`.

---

## 🎯 IEquatable<T> - Równość Obiektów

`IEquatable<T>` opisuje równość dwóch wartości tego samego typu i pozwala
uniknąć rzutowania z `object` w typowych porównaniach. Dla zgodnego zachowania
z kolekcjami należy też nadpisać `Equals(object)` i `GetHashCode()`.
Zagadnienie rozwija [moduł 06, temat o metodach `Object`](../../06-polimorfizm/_04_object_methods/README.md).

```csharp
public interface IEquatable<T>
{
    bool Equals(T? other);
}

public class Product : IEquatable<Product>
{
    public int Id { get; set; }
    public string Name { get; set; } = "";
    
    public bool Equals(Product? other)
    {
        if (other is null) return false;
        return this.Id == other.Id;  // Porównaj po ID
    }
    
    public override bool Equals(object? obj) => Equals(obj as Product);
    
    public override int GetHashCode() => Id.GetHashCode();
}
```

Ważny kontrakt: jeśli `Equals` zwraca `true` dla dwóch obiektów, ich kody
hash muszą być równe. Odwrotność nie musi zachodzić - kolizje są dozwolone.
Nie zmieniaj pól używanych do równości, gdy obiekt jest kluczem w `Dictionary`
lub elementem `HashSet`; zmiana hasha może sprawić, że kolekcja nie odnajdzie
obiektu.

---

## 💻 Praktyczne Przykłady

### 1. Sortowanie Pracowników

```csharp
public class Employee : IComparable<Employee>
{
    public string Name { get; set; } = "";
    public decimal Salary { get; set; }
    
    public int CompareTo(Employee? other)
    {
        if (other is null) return 1;
        return this.Name.CompareTo(other.Name);
    }
}

var employees = new List<Employee>
{
    new Employee { Name = "Charlie", Salary = 50000 },
    new Employee { Name = "Alice", Salary = 60000 },
    new Employee { Name = "Bob", Salary = 55000 }
};

// Sortuj domyślnie (po nazwie)
employees.Sort();

// Sortuj po pensji
employees.Sort(new SalaryComparer());

public class SalaryComparer : IComparer<Employee>
{
    public int Compare(Employee? x, Employee? y)
    {
        if (ReferenceEquals(x, y)) return 0;
        if (x is null) return -1;
        if (y is null) return 1;
        return x.Salary.CompareTo(y.Salary);
    }
}
```

### 2. Comparison Delegate

```csharp
var people = new List<Person> { ... };

// Sortuj po wieku (bez tworzenia klasy Comparera)
people.Sort((x, y) => x.Age.CompareTo(y.Age));

// Sortuj malejąco
people.Sort((x, y) => y.Age.CompareTo(x.Age));
```

W praktyce LINQ daje też czytelny wariant bez zmiany listy:
`people.OrderBy(p => p.Age)` tworzy uporządkowaną sekwencję, a
`OrderByDescending` odwraca kierunek. Operator `OrderBy` i wykonanie odroczone
zostaną omówione w [temacie 6](../_06_linq_introduction/README.md). W odróżnieniu
od `List<T>.Sort`, LINQ `OrderBy` gwarantuje zachowanie kolejności elementów
o równym kluczu sortowania (*stable sort*); oba podejścia różnią się też tym,
że `Sort` modyfikuje listę, a `OrderBy` zwraca nową uporządkowaną sekwencję.

### 3. Generic Comparer Helper

```csharp
public static class Comparers
{
    public static IComparer<T> Create<T, TKey>(Func<T, TKey> keySelector)
        where TKey : notnull, IComparable<TKey>
    {
        return new GenericComparer<T, TKey>(keySelector);
    }
    
    private class GenericComparer<T, TKey> : IComparer<T>
        where TKey : notnull, IComparable<TKey>
    {
        private Func<T, TKey> keySelector;
        
        public GenericComparer(Func<T, TKey> keySelector)
        {
            this.keySelector = keySelector;
        }
        
        public int Compare(T? x, T? y)
        {
            if (x is null) return y is null ? 0 : -1;
            if (y is null) return 1;
            return keySelector(x).CompareTo(keySelector(y));
        }
    }
}

// Użycie
people.Sort(Comparers.Create<Person, int>(p => p.Age));
```

---

## 📊 Diagramy

```mermaid
graph TD
    A["Porównanie Obiektów"]
    
    A --> B["IComparable<T>"]
    A --> C["IComparer<T>"]
    A --> D["IEquatable<T>"]
    
    B --> B1["CompareTo(T other)"]
    B1 --> B2["< 0, 0, > 0"]
    B1 --> B3["Naturalne porównanie"]
    
    C --> C1["Compare(T x, T y)"]
    C1 --> C2["< 0, 0, > 0"]
    C1 --> C3["Elastyczne porównanie"]
    
    D --> D1["Equals(T other)"]
    D1 --> D2["bool"]
    D1 --> D3["Równość obiektów"]
```

---

## 💡 Best Practices

1. **Implementuj IEquatable<T>** - dla efektywnego porównania
2. **GetHashCode() i Equals()** - muszą być spójne
3. **Używaj IComparer<T>** - dla wielu strategii sortowania
4. **Lambdy** - dla prostych porównań
5. **Dobierz jedno naturalne kryterium** dla `IComparable<T>`; pozostałe
   warianty przekaż jako `IComparer<T>` albo klucz sortowania LINQ.
6. **Unikaj komparatora nieprzechodniego** - jeśli A < B i B < C, porządek
   powinien też uznawać A < C.

`IComparable<T>` implementuje typ definiujący własny naturalny porządek,
`IComparer<T>` reprezentuje wybraną strategię sortowania, a `IEquatable<T>`
opisuje równość. To odrębne kontrakty - sortowanie nie zastępuje testu
równości używanego przez `HashSet<T>`.

---

**Następnie:** [5. Przegląd kolekcji](../_05_collections_overview/README.md)
