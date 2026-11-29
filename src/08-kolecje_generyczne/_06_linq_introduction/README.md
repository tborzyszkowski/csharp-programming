# 6. LINQ – Wprowadzenie

## 📌 Cel Tematu

- Historia i motywacja LINQ
- Query Syntax vs Method Syntax
- Podstawowe operatory: `Where`, `Select`, `OrderBy`, `GroupBy`
- Lazy evaluation i `IEnumerable<T>`
- LINQ to Objects

## 🎯 Dlaczego LINQ?

LINQ (Language-Integrated Query) umożliwia:
- ✅ Wyrażanie zapytań w C# (nie SQL)
- ✅ Unified API dla wielu źródeł danych
- ✅ Type-safe queries
- ✅ IntelliSense support

W tym materiale przykłady używają **LINQ to Objects**: operatory działają na
obiektach dostępnych w pamięci, zwykle przez `IEnumerable<T>`. Składnia LINQ
nie sprawia sama z siebie, że zapytanie SQL zostanie wysłane do bazy. Dostawcy
takich jak Entity Framework obsługują zwykle `IQueryable<T>` i tłumaczą
drzewo wyrażeń na zapytanie źródła danych. Rozróżnienie jest ważne przy
wydajności i przy tym, które metody można przetłumaczyć.

Sekwencja `IEnumerable<T>` i jej enumerator są opisane w
[temacie 3](../_03_ienumerable_ienumerator/README.md).

### Bez LINQ (Imperatywnie)

```csharp
var numbers = new[] { 1, 2, 3, 4, 5 };
var evenNumbers = new List<int>();

foreach (var num in numbers)
{
    if (num % 2 == 0)
        evenNumbers.Add(num);
}
```

### Z LINQ (Deklaratywnie)

```csharp
var numbers = new[] { 1, 2, 3, 4, 5 };
var evenNumbers = numbers.Where(n => n % 2 == 0).ToList();
```

---

## 📖 Query Syntax vs Method Syntax

### Query Syntax (SQL-like)

```csharp
var result = from person in people
             where person.Age > 25
             orderby person.Name
             select person;
```

### Method Syntax (Fluent)

```csharp
var result = people
    .Where(p => p.Age > 25)
    .OrderBy(p => p.Name);
```

Składnia zapytaniowa jest składnią języka tłumaczoną przez kompilator na
wywołania operatorów LINQ. Oba przykłady wyrażają tę samą operację. Składnia
metodowa ma pełny zestaw operatorów, dlatego operator taki jak `Count` lub
`Take` zapisuje się metodowo nawet w projekcie używającym query syntax.

---

## 💻 Podstawowe Operatory

### Where - Filtrowanie

```csharp
var adults = people.Where(p => p.Age >= 18);
```

`Where` nie zmienia elementów ani źródłowej kolekcji - tworzy sekwencję
zawierającą elementy spełniające predykat. Wartość zwrotna jest zwykle
odroczona i podczas iteracji przechodzi przez źródło.

### Select - Transformacja

```csharp
var names = people.Select(p => p.Name);
var ages = people.Select(p => p.Age);

// Transformacja do innego typu
var personDtos = people.Select(p => new { p.Name, p.Age });
```

`Select` mapuje każdy element na jedną wartość (projekcja). Jego typ wyniku
może być inny niż typ elementów źródłowych: `IEnumerable<Person>` może stać
się `IEnumerable<string>` albo sekwencją anonimowych obiektów.

### OrderBy - Sortowanie

```csharp
// Rosnąco
var byAge = people.OrderBy(p => p.Age);

// Malejąco
var byAgeDesc = people.OrderByDescending(p => p.Age);

// Wielopoziomowe
var sorted = people
    .OrderBy(p => p.Department)
    .ThenBy(p => p.Name);
```

`OrderBy` i `ThenBy` tworzą uporządkowaną sekwencję; `ThenBy` dodaje
kryterium rozstrzygające remisy, a kolejne `OrderBy` rozpoczyna nowe
sortowanie. Sortowanie musi obejrzeć elementy źródła, więc nie jest operacją
strumieniową tak jak proste `Where` i `Select`.

### GroupBy - Grupowanie

```csharp
var byDepartment = people.GroupBy(p => p.Department);

foreach (var group in byDepartment)
{
    Console.WriteLine($"Department: {group.Key}");
    foreach (var person in group)
        Console.WriteLine($"  {person.Name}");
}

// Z projekcją
var departments = people
    .GroupBy(p => p.Department)
    .Select(g => new { Dept = g.Key, Count = g.Count() });
```

### First/FirstOrDefault/Single

```csharp
var first = numbers.First();  // Zwróć pierwszy, lub throw
var firstOrDefault = numbers.FirstOrDefault();  // Lub default(T)
var firstEven = numbers.First(n => n % 2 == 0);
```

`First` zgłasza wyjątek dla pustego źródła, a wersja z predykatem także wtedy,
gdy nic go nie spełnia. `FirstOrDefault` zwraca `default(T)` w takim przypadku;
dla typu referencyjnego może to być `null`, a dla `int` - `0`, więc nie zawsze
da się odróżnić brak wyniku od prawidłowej wartości. `Single` dodatkowo
sprawdza, czy istnieje dokładnie jeden wynik i zgłasza wyjątek przy zera lub
wielu dopasowaniach.

### Take/Skip - Paginacja

```csharp
var page1 = numbers.Take(10);  // Pierwsze 10
var page2 = numbers.Skip(10).Take(10);  // Następne 10

// Any/All
bool hasEven = numbers.Any(n => n % 2 == 0);
bool allPositive = numbers.All(n => n > 0);
```

`Any` może zakończyć iterację po pierwszym dopasowaniu; `All` po pierwszym
elemencie niespełniającym warunku. `All` zwraca `true` dla pustej sekwencji
(brak kontrprzykładu), co warto uwzględnić w regułach biznesowych.

---

## 🔄 Lazy Evaluation

LINQ queries nie są wykonywane aż do iteracji:

```csharp
IEnumerable<int> query = numbers
    .Where(n => n % 2 == 0)
    .Select(n => n * 2);

// Query nie został wykonany! Jeśli nigdy nie iterujemy, nic się nie dzieje.

foreach (var item in query)  // Tutaj wykonanie następuje
    Console.WriteLine(item);
```

Odroczone zapytanie nie jest migawką danych. Jeśli źródło zmieni się przed
iteracją, zapytanie może zwrócić inne wyniki; ponowna iteracja zwykle ponownie
wykonuje operatory. Operatory terminalne, takie jak `ToList`, `Count`, `First`
i `Sum`, pobierają wyniki i rozpoczynają wykonanie. Niektóre operatory muszą
zbuforować część lub całość źródła - np. `OrderBy` i `GroupBy`.

### Eager Evaluation - ToList(), ToArray()

```csharp
List<int> results = numbers
    .Where(n => n % 2 == 0)
    .ToList();  // Tutaj wykonanie się następuje
```

Materializuj, kiedy potrzebujesz migawki, wielokrotnego dostępu lub indeksu.
Nie używaj `.ToList()` wyłącznie po to, aby uruchomić skutki uboczne w
predykacie - transformacje LINQ powinny być najlepiej czyste i przewidywalne.

---

## 🆕 Nowoczesne Cechy (C# 9+)

### Records z LINQ

```csharp
public record Person(string Name, int Age);

var adults = people
    .Where(p => p.Age >= 18)
    .Select(p => new Person(p.Name, p.Age));
```

### With Expression

```csharp
var updated = people
    .Select(p => p with { Age = p.Age + 1 });
```

---

## 📊 Diagramy

```mermaid
graph TD
    A["LINQ Query"]
    
    A --> B["Query Syntax<br/>(SQL-like)"]
    A --> C["Method Syntax<br/>(Fluent)"]
    
    B --> B1["from ... where ... select"]
    C --> C1[".Where().Select().OrderBy()"]
    
    B1 --> D["Kompilator tłumaczy"]
    C1 --> D
    
    D --> E["Intermediate Language<br/>(IL)"]
    E --> F["Lazy Evaluation"]
    F --> G["Execute when<br/>iterated or ToList()"]
```

---

## 💡 Best Practices

1. **Wybierz składnię dla czytelności** – query syntax bywa wygodna dla zapytań z `join`/`group`; method syntax ma pełny zestaw operatorów.
2. **Rozdziel filtrowanie i projekcję** – krótkie łańcuchy `Where`/`Select` ułatwiają zrozumienie przepływu.
3. **Pamiętaj o wykonaniu odroczonym** – zapytanie może wykonać się przy każdym przejściu.
4. **Materializuj świadomie** – `ToList` tworzy kolekcję w pamięci i wykonuje zapytanie w tym momencie.
5. **Unikaj skutków ubocznych w lambdach LINQ** – użyj pętli, jeśli celem jest wykonanie akcji, a nie transformacja danych.
6. **Przy `IQueryable<T>` sprawdź możliwości dostawcy** – nie każda metoda C# może być przetłumaczona na źródłowy język zapytań.

Wyjaśnienia agregacji, spłaszczania i łączenia sekwencji są w
[temacie 7](../_07_linq_advanced/README.md).

---

**Następnie:** [7. LINQ - Zaawansowane Techniki](../_07_linq_advanced/README.md)
