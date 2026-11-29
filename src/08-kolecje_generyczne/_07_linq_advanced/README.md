# 7. LINQ – Zaawansowane Techniki

## 📌 Cel Tematu

- Operatory agregujące
- Spłaszczanie i łączenie zbiorów
- Zaawansowane operacje
- Custom LINQ operators
- Performance considerations

Temat zakłada znajomość filtrowania, projekcji i wykonania odroczonego z
[wprowadzenia do LINQ](../_06_linq_introduction/README.md). Operatory
przetwarzają sekwencje `IEnumerable<T>` opisane w
[temacie 3](../_03_ienumerable_ienumerator/README.md); ich wejściem mogą być
zarówno kolekcje, jak i inne zapytania.

## 🎯 Operatory Agregujące

### Count, Sum, Average

```csharp
var numbers = new[] { 1, 2, 3, 4, 5 };

int count = numbers.Count();  // 5
int sum = numbers.Sum();  // 15
double avg = numbers.Average();  // 3.0

var adults = people.Count(p => p.Age >= 18);
```

Operatory agregujące są terminalne: muszą przejść po źródle, aby obliczyć
wynik. `Count()` zwraca `int` (dla bardzo dużych sekwencji dostępne jest
`LongCount()`), `Sum` dla pustej sekwencji liczbowej zwraca zero, natomiast
`Average` dla pustej sekwencji bez wartości zgłasza wyjątek. Jeśli pusty
zbiór jest możliwy, obsłuż go jawnie.

### Min, Max

```csharp
int minAge = people.Min(p => p.Age);
int maxAge = people.Max(p => p.Age);

Person? youngest = people.OrderBy(p => p.Age).FirstOrDefault();
```

### Aggregate

```csharp
int sum = numbers.Aggregate((acc, x) => acc + x);  // 15

// Z wartością początkową
int product = numbers.Aggregate(1, (acc, x) => acc * x);  // 120

// Z transformacją wyniku
string result = words.Aggregate(
    "",
    (acc, w) => acc.Length == 0 ? w : acc + " " + w);
```

`Aggregate` składa wszystkie elementy w jeden wynik. Wariant bez wartości
początkowej zgłasza wyjątek dla pustego źródła; wariant z initial seed działa
także dla pustej sekwencji i zwraca seed. Do prostego `Sum`, `Count` lub
`Average` używaj dedykowanych operatorów - ich intencja jest czytelniejsza.

---

## 🔄 SelectMany - Spłaszczanie

```csharp
var departments = new[]
{
    new { Name = "IT", Members = new[] { "Alice", "Bob" } },
    new { Name = "HR", Members = new[] { "Charlie", "Diana" } }
};

// Spłaszcz do listy wszystkich członków
var allMembers = departments.SelectMany(d => d.Members);
// ["Alice", "Bob", "Charlie", "Diana"]

// Z indeksem i departamentem
var withDept = departments.SelectMany(
    d => d.Members,
    (d, m) => new { Department = d.Name, Member = m }
);
```

`SelectMany` działa jak zagnieżdżona iteracja: dla każdego elementu źródła
wybiera sekwencję, a następnie łączy wszystkie te sekwencje w jedną. Wersja
z drugim selektorem zachowuje jednocześnie informację o elemencie nadrzędnym.
W query syntax podobny efekt daje wiele klauzul `from`.

---

## 🔗 Łączenie Zbiorów

### Join

```csharp
var employees = new List<Employee> { ... };
var departments = new List<Department> { ... };

var joined = employees.Join(
    departments,
    e => e.DepartmentId,  // Klucz z employees
    d => d.Id,            // Klucz z departments
    (e, d) => new { e.Name, d.DeptName }
);
```

`Join` jest złączeniem wewnętrznym: zwraca tylko pary, dla których klucze
z obu źródeł się zgadzają. Równość kluczy jest sprawdzana przy użyciu
domyślnego `IEqualityComparer<TKey>` albo komparatora przekazanego do
przeciążenia.

### GroupJoin

```csharp
var grouped = departments.GroupJoin(
    employees,
    d => d.Id,
    e => e.DepartmentId,
    (d, emps) => new { d.Name, Employees = emps }
);
```

`GroupJoin` zwraca każdy element z zewnętrznego źródła i sekwencję pasujących
elementów z drugiego źródła. Gdy sekwencja wewnętrzna nie ma dopasowań, grupa
jest pusta; dzięki temu `GroupJoin` z `DefaultIfEmpty` może modelować lewe
złączenie.

### Union, Intersect, Except

```csharp
var set1 = new[] { 1, 2, 3 };
var set2 = new[] { 3, 4, 5 };

var union = set1.Union(set2);  // [1, 2, 3, 4, 5]
var intersect = set1.Intersect(set2);  // [3]
var except = set1.Except(set2);  // [1, 2]
```

Operacje zbiorowe eliminują duplikaty w wyniku i używają równości domyślnej
albo przekazanego komparatora. Dla własnych typów sprawdź kontrakt
`Equals`/`GetHashCode` z [tematu 4](../_04_comparison_interfaces/README.md)
oraz [modułu 06](../../06-polimorfizm/_04_object_methods/README.md).

---

## 🎯 Take/Skip Operators

```csharp
var numbers = Enumerable.Range(1, 10);

numbers.Take(5);  // [1, 2, 3, 4, 5]
numbers.Skip(5);  // [6, 7, 8, 9, 10]

numbers.TakeWhile(n => n < 5);  // [1, 2, 3, 4]
numbers.SkipWhile(n => n < 5);  // [5, 6, 7, 8, 9, 10]

// Paginacja
int pageSize = 10;
int pageNumber = 2;
// pageNumber jest numerowany od 1; w produkcji zweryfikuj zakres i overflow.
var page = items.Skip((pageNumber - 1) * pageSize).Take(pageSize);
```

Paginacja ma sens tylko przy stabilnym, deterministycznym porządku, np.
`items.OrderBy(x => x.Id)`. Bez jawnego sortowania kolejność może nie być
gwarantowana przez źródło. `Skip` dla dużej strony nadal może przejść przez
pomijane elementy; przy bazach danych rozważ paginację kluczową (*keyset*).

---

## 🎁 Distinct

```csharp
var numbers = new[] { 1, 2, 2, 3, 3, 3 };
var unique = numbers.Distinct();  // [1, 2, 3]

// Z custom comparer
var people = new List<Person> { ... };
var uniqueByName = people.Distinct(
    EqualityComparer<Person>.Create(
        (p1, p2) => p1.Name == p2.Name,
        p => p.Name.GetHashCode()
    )
);
```

---

## 🆕 Custom LINQ Operators

```csharp
public static class EnumerableExtensions
{
    // Custom "Batch" operator
    public static IEnumerable<IEnumerable<T>> Batch<T>(
        this IEnumerable<T> source, int batchSize)
    {
        ArgumentNullException.ThrowIfNull(source);
        ArgumentOutOfRangeException.ThrowIfNegativeOrZero(batchSize);

        var batch = new List<T>(batchSize);
        foreach (var item in source)
        {
            batch.Add(item);
            if (batch.Count == batchSize)
            {
                yield return batch;
                batch = new List<T>(batchSize);
            }
        }
        if (batch.Count > 0)
            yield return batch;
    }
}

// Użycie
var batches = numbers.Batch(3);
```

Ponieważ metoda zawiera `yield`, ciało iteratora - w tym walidacja argumentów -
wykona się dopiero podczas iteracji. Jeśli walidacja ma nastąpić już przy
wywołaniu `Batch`, wydziel zwykłą metodę zewnętrzną, która sprawdza argumenty
i zwraca lokalną metodę iteratora.

---

## ⚡ Performance Considerations

### Avoid Multiple Enumeration

```csharp
// ⚠️ Każdy terminalny operator przechodzi po query ponownie
var query = collection.Where(x => x > 10);
var count = query.Count();
var sum = query.Sum();
var avg = query.Average();

// ✅ Gdy źródło jest kosztowne i potrzebujesz wielu przebiegów - materialize raz
var materialized = query.ToList();
var count = materialized.Count;
var sum = materialized.Sum();
var avg = materialized.Average();
```

Ponowna enumeracja może ponownie wykonać kosztowne źródło, np. zapytanie do
bazy, albo zwrócić inne dane, jeśli źródło się zmieniło. Materializacja
zużywa pamięć i tworzy migawkę; nie jest automatycznie lepsza. Jeśli potrzebne
są tylko kilka agregatów, często wydajniej i czytelniej policzyć je w jednym
przebiegu. Upewnij się też, że `materialized` nie jest pusta przed `Average()`.

### Expression Trees i LINQ providers

```csharp
Expression<Func<Person, bool>> adultPredicate = p => p.Age >= 18;
```

`Func<Person, bool>` jest wykonywalnym delegatem. `Expression<Func<Person,
bool>>` jest drzewem opisującym operację, które można analizować lub tłumaczyć.
`IQueryable<T>` korzysta z drzew wyrażeń i może przekazać je providerowi
(np. providerowi bazy danych). To, czy konkretny operator da się przetłumaczyć,
zależy od providera; nie jest to mechanizm automatycznego „kompilowania
zapytania LINQ” do szybszego kodu dla każdego `IEnumerable<T>`.

### PLINQ - Parallel LINQ

```csharp
var result = items
    .AsParallel()  // Enable parallel processing
    .Where(x => x > 10)
    .Select(x => x * 2);
```

PLINQ dzieli pracę na wątki i może przyspieszyć kosztowne, niezależne
obliczenia na dużych zbiorach. Narzut planowania może jednak sprawić, że małe
zadania będą wolniejsze niż sekwencyjne LINQ. Kolejność wyniku nie musi
odpowiadać kolejności wejścia; `AsOrdered()` zachowuje porządek kosztem
dodatkowej pracy. Unikaj współdzielonego, mutowalnego stanu i skutków
ubocznych w lambdach równoległych.

---

## 🆕 Nowoczesne Cechy (C# 9+)

### Queries with Records

```csharp
public record Person(string Name, int Age);
public record DepartmentAverage(string Name, double AverageAge);

var results = people
    .Where(p => p.Age >= 18)
    .GroupBy(p => p.Name)
    .Select(g => new DepartmentAverage(g.Key, g.Average(p => p.Age)));
```

### Deconstruction w LINQ

```csharp
var results = people
    .Select((p, index) => (Index: index, p.Name, p.Age))
    .Where(r => r.Index > 0);
```

---

## 📊 Diagramy

```mermaid
graph TD
    A["LINQ Operators"]
    
    A --> B["Filtering"]
    A --> C["Projection"]
    A --> D["Aggregation"]
    A --> E["Set Operations"]
    A --> F["Ordering"]
    
    B --> B1["Where, Distinct"]
    C --> C1["Select, SelectMany"]
    D --> D1["Count, Sum, Average"]
    E --> E1["Union, Intersect, Except"]
    F --> F1["OrderBy, ThenBy, GroupBy"]
```

---

## 💡 Best Practices

1. **Dobieraj operator do kształtu danych** – `SelectMany` spłaszcza, `Join` dopasowuje klucze, a `GroupJoin` zachowuje grupę dopasowań.
2. **Materializuj świadomie** – uwzględnij pamięć, ponowną enumerację i potrzebę migawki.
3. **Waliduj parametry własnych operatorów** – zwłaszcza rozmiary partii i `null`.
4. **Dbaj o semantykę równości** – `Distinct`, `Union`, `Intersect` i `Except` jej wymagają.
5. **Mierz przed równolegleniem** – PLINQ nie daje gwarancji przyspieszenia.
6. **Dbaj o stabilny porządek paginacji** – stronicuj uporządkowane dane.
7. **Nie przenoś nieobsługiwanej logiki do `IQueryable`** – provider musi umieć przetłumaczyć wyrażenia.

---

## 📚 Referencje

- [LINQ Operators](https://learn.microsoft.com/en-us/dotnet/csharp/linq/standard-query-operators/)
- [Expression Trees](https://learn.microsoft.com/en-us/dotnet/csharp/expression-classes)
- [PLINQ](https://learn.microsoft.com/en-us/dotnet/standard/parallel-programming/parallel-linq-plinq)

---

**Koniec modułu** – Gratuluję! Nauczyłeś się typów genericznych, kolekcji i LINQ! 🎓
