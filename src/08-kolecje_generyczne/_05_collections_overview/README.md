# 5. Przegląd Kolekcji

## 📌 Cel Tematu

- Hierarchia kolekcji w .NET
- Praktyczne zastosowania każdej kolekcji
- Wydajność i wybór właściwej struktury
- Initializers i collection expressions (C# 12)

## 🎯 Hierarchia Kolekcji

Interfejsy kolekcji opisują coraz bogatsze możliwości:

- `IEnumerable<T>`: można przejść po elementach;
- `ICollection<T>`: dodatkowo można odczytać liczbę elementów i zwykle
  dodawać/usuwać elementy;
- `IList<T>`: dodatkowo dostęp przez indeks;
- `IDictionary<TKey, TValue>`: wyszukiwanie wartości po kluczu;
- `ISet<T>`: zbiór unikalnych elementów oraz operacje zbiorowe.

To kontrakty, a nie konkretne struktury danych. `List<T>` i `HashSet<T>`
implementują `ICollection<T>`, ale udzielają innych gwarancji dotyczących
kolejności, duplikatów i kosztu operacji. Temat iterowania po `IEnumerable<T>`
jest opisany w [temacie 3](../_03_ienumerable_ienumerator/README.md).

```
IEnumerable<T>
├── ICollection<T>
│   ├── IList<T> ───────────── List<T>
│   ├── ISet<T> ────────────── HashSet<T>, SortedSet<T>
│   ├── LinkedList<T>
│   └── IDictionary<K,V> ───── Dictionary<K,V>, SortedDictionary<K,V>
└── Queue<T>, Stack<T> (IEnumerable<T>, IReadOnlyCollection<T>)
```

Diagram jest uproszczony. `IDictionary<TKey,TValue>` i `ISet<T>` są
specjalizacjami `ICollection<T>`, a `Dictionary<TKey,TValue>` implementuje
`ICollection<KeyValuePair<TKey,TValue>>` jawnie. `Queue<T>` i `Stack<T>`
udostępniają enumerację i liczbę elementów, ale nie `ICollection<T>` do
bezpośredniego dodawania/usuwania elementów.

---

## 📖 Kolekcje

### 1. List<T> - Dynamiczny Array

```csharp
var list = new List<int> { 1, 2, 3 };
list.Add(4);
list.RemoveAt(0);
list.Insert(0, 0);

// Indeks: O(1); Add na końcu: amortyzowane O(1)
// Insert/Remove w środku: O(n), bo kolejne elementy trzeba przesunąć
```

### 2. Dictionary<K,V> - Tablica Asocjacyjna

```csharp
var dict = new Dictionary<string, int>
{
    ["Alice"] = 25,
    ["Bob"] = 30
};

// Wyszukiwanie po kluczu:
if (dict.TryGetValue("Alice", out int age))
    Console.WriteLine(age);

// Zwykle O(1) dla odczytu/dodania/usunięcia; wymaga poprawnych Equals/GetHashCode
```

Słownik nie jest listą sortowaną po kluczu. Jeśli kolejność kluczy jest
wymagana, wybierz `SortedDictionary<TKey,TValue>` lub jawnie uporządkuj
wyniki. `TryGetValue` pozwala sprawdzić brak klucza bez wyjątku; indeksator
zgłasza `KeyNotFoundException`, gdy klucza nie ma.

### 3. HashSet<T> - Zbiór Unikalnych

```csharp
var set = new HashSet<int> { 1, 2, 3, 2, 1 };  // {1, 2, 3}

// Operacje: Union, Intersect, Except
set.UnionWith(new[] { 3, 4, 5 });  // {1, 2, 3, 4, 5}
```

Unikalność jest określana według `Equals`/`GetHashCode` albo przekazanego
`IEqualityComparer<T>`, a nie zawsze przez porównanie referencji. Dla własnych
typów zasady równości i hashy są ważne; zobacz
[moduł 06, temat o `Equals` i `GetHashCode`](../../06-polimorfizm/_04_object_methods/README.md).

### 4. Queue<T> - FIFO

```csharp
var queue = new Queue<int>();
queue.Enqueue(1);
queue.Enqueue(2);
int first = queue.Dequeue();  // 1
```

### 5. Stack<T> - LIFO

```csharp
var stack = new Stack<int>();
stack.Push(1);
stack.Push(2);
int last = stack.Pop();  // 2
```

### 6. LinkedList<T> - Lista Powiązana

```csharp
var linkedList = new LinkedList<int>();
linkedList.AddLast(1);
linkedList.AddLast(2);
linkedList.AddFirst(0);

// O(1), jeśli masz już właściwy LinkedListNode<T> do wstawienia/usunięcia.
// Wyszukanie elementu po wartości wymaga O(n).
```

### 7. SortedSet<T> - Posortowany Zbiór

```csharp
var sortedSet = new SortedSet<int> { 3, 1, 2 };  // {1, 2, 3}

// Elementy zawsze posortowane
// Wydajność: O(log n) Add/Remove
```

`SortedSet<T>` zachowuje unikalność i kolejność sortowania, dlatego dodawanie,
wyszukiwanie i usuwanie zwykle kosztuje O(log n). `HashSet<T>` nie utrzymuje
porządku, ale typowo szybciej sprawdza obecność. Jeżeli elementy mają wiele
możliwych porządków, porównaj
[`IComparable<T>` i `IComparer<T>`](../_04_comparison_interfaces/README.md).

---

## 🆕 Inicjalizatory kolekcji i collection expressions

```csharp
// Inicjalizator kolekcji - składnia dostępna od dawna
var list = new List<int> { 1, 2, 3 };

// Collection expressions - C# 12
int[] array = [1, 2, 3];
List<int> list2 = [1, 2, 3];

// Spread operator (C# 12)
int[] combined = [..array, 4, 5];
```

Inicjalizator kolekcji (`new List<int> { ... }`) wywołuje `Add` dla kolejnych
elementów. Collection expression (`[...]`) to nowsza składnia z konwersją
opartą o typ docelowy; można nią tworzyć tablice, listy i niektóre interfejsy
kolekcji. Operator `..` w collection expression rozwija kolejne elementy
sekwencji do nowej kolekcji.

---

## 💻 Praktyczne Przykłady

### 1. Szkic struktury dla cache LRU

```csharp
public class LRUCache<TKey, TValue> 
    where TKey : notnull
{
    private readonly Dictionary<TKey, TValue> data = new();
    private readonly LinkedList<TKey> order = new();
    
    public void Add(TKey key, TValue value)
    {
        data[key] = value;
        order.AddLast(key);
    }
}
```

To tylko szkic pokazujący połączenie słownika i listy powiązanej, a nie
kompletny cache LRU. Pełna implementacja musi aktualizować pozycję klucza przy
odczycie, obsłużyć ponowne dodanie istniejącego klucza i usuwać najdawniej
użyty wpis po przekroczeniu pojemności. Bez tego lista `order` może zawierać
duplikaty i nie odzwierciedla rzeczywistej kolejności użycia.

### 2. Unique Elements Counter

```csharp
public class FrequencyCounter<T> where T : notnull
{
    private Dictionary<T, int> frequencies = new();
    
    public void Add(T item)
    {
        if (frequencies.ContainsKey(item))
            frequencies[item]++;
        else
            frequencies[item] = 1;
    }
}
```

### 3. Graf skierowany z listą sąsiedztwa

```csharp
public class Graph<T> where T : notnull
{
    private Dictionary<T, HashSet<T>> adjacencyList = new();
    
    public void AddEdge(T from, T to)
    {
        if (!adjacencyList.ContainsKey(from))
            adjacencyList[from] = new HashSet<T>();
        if (!adjacencyList.ContainsKey(to))
            adjacencyList[to] = new HashSet<T>();
        adjacencyList[from].Add(to);
    }
}
```

Ta reprezentacja opisuje graf skierowany: krawędź `from → to` nie dodaje
automatycznie krawędzi odwrotnej. `Dictionary` znajduje listę sąsiedztwa
wierzchołka, a `HashSet` zapobiega powtórzeniu krawędzi i ułatwia sprawdzenie
istnienia sąsiada.

---

## ⚡ Porównanie Wydajności

Poniższe wartości są typowym kosztem, nie bezwarunkową gwarancją dla każdego
przypadku. Operacje hashujące zakładają dobry rozkład hashy.

| Operacja | `List<T>` | `Dictionary<K,V>` / `HashSet<T>` | `LinkedList<T>` |
|----------|-----------|----------------------------------|-----------------|
| Dostęp po indeksie | O(1) | — | — |
| Dodanie | O(1) amortyzowane na końcu | O(1) przeciętnie | O(1) z węzłem |
| Wyszukanie | O(n) | O(1) przeciętnie po kluczu/elemencie | O(n) |
| Usunięcie | O(n) w środku | O(1) przeciętnie po kluczu/elemencie | O(1) z węzłem |
| Zachowanie kolejności | indeksowa | brak sortowania | kolejność węzłów |

`Queue<T>` i `Stack<T>` zapewniają operacje końcowe FIFO/LIFO z typowym kosztem
O(1) amortyzowanym. Drzewiaste `SortedSet<T>` i `SortedDictionary<TKey,TValue>`
utrzymują sortowanie kosztem typowo O(log n) dla dodania, wyszukania i usunięcia.
Dodanie/usunięcie słownika lub hash setu ma typowo O(1), ale w niekorzystnym
przypadku kolizji hashy może być wolniejsze. Wybieraj strukturę pod wymagane
operacje, a nie według samej nazwy.

---

## 📊 Diagramy

```mermaid
graph TD
    A["Wybór Kolekcji"]
    
    A --> Q1{"Potrzebujesz klucz-wartość?"}
    Q1 -->|TAK| Q2{"Sortowanie?"}
    Q2 -->|TAK| D1["SortedDictionary<K,V>"]
    Q2 -->|NIE| D2["Dictionary<K,V>"]
    
    Q1 -->|NIE| Q3{"Unikalne elementy?"}
    Q3 -->|TAK| Q4{"Sortowanie?"}
    Q4 -->|TAK| D3["SortedSet<T>"]
    Q4 -->|NIE| D4["HashSet<T>"]
    
    Q3 -->|NIE| Q5{"Kolejność?"}
    Q5 -->|FIFO| D5["Queue<T>"]
    Q5 -->|LIFO| D6["Stack<T>"]
    Q5 -->|TAK| D7["List<T>"]
```

---

## 💡 Best Practices

1. **`List<T>`** - domyślny wybór dla uporządkowanej sekwencji z dostępem po indeksie.
2. **`Dictionary<TKey,TValue>`** - szybki typowy lookup po unikalnym kluczu.
3. **`HashSet<T>`** - unikalność i typowy szybki test obecności.
4. **`Queue<T>` / `Stack<T>`** - FIFO i LIFO; nie emuluj ich listą bez powodu.
5. **`LinkedList<T>`** - wybieraj, gdy masz węzły i potrzebujesz tanich zmian w środku; samo wyszukiwanie nadal jest liniowe.
6. **Kolekcje sortowane** - gdy kolejność ma być utrzymywana podczas zmian.
7. Jeśli API ma tylko odczytywać dane, rozważ zwrócenie `IReadOnlyList<T>` lub `IEnumerable<T>` zamiast mutowalnej implementacji.

Zachowanie `HashSet<T>` i `Dictionary<TKey,TValue>` zależy od równości i
hashy elementów/kluczy. Reguły ich implementacji przedstawia
[temat 4](../_04_comparison_interfaces/README.md).

---

**Następnie:** [6. LINQ - Wprowadzenie](../_06_linq_introduction/README.md)
