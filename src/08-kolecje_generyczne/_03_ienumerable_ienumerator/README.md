# 3. IEnumerable i IEnumerator

## 📌 Cel Tematu

- Zrozumienie `IEnumerable<T>` i `IEnumerator<T>`
- Implementacja niestandardowych kolekcji iterowalnych
- Iterator `yield` - upraszczanie implementacji
- Pętla `foreach` pod maską

## 🎯 Dlaczego IEnumerable?

`IEnumerable<T>` stanowi fundament iteracji w C#. Zapewnia kontrakt pobrania
enumeratora, który umożliwia:
- ✅ Jednolity interfejs dla wszystkich kolekcji
- ✅ Pętlę `foreach` dla dowolnych typów
- ✅ LINQ queries
- ✅ Budowanie źródeł i operatorów, które mogą działać z opóźnieniem

Sam interfejs nie gwarantuje wykonania odroczonego: metoda zwracająca
`IEnumerable<T>` może najpierw obliczyć i zapisać wszystkie wyniki. Odroczenie
wynika z implementacji, np. iteratora `yield` albo konkretnego operatora LINQ.

Kolekcja przechowuje lub udostępnia dane; `IEnumerable<T>` obiecuje jedynie,
że można poprosić ją o sekwencję elementów. Nie gwarantuje indeksowania,
modyfikacji, znanej liczby elementów ani tego, że iteracja może być powtarzana
bez skutków ubocznych. Dlatego kod przyjmujący `IEnumerable<T>` jest elastyczny,
ale powinien uważać na wielokrotne przechodzenie po źródle.

LINQ używa tego kontraktu do składania zapytań - zobacz
[temat 6](../_06_linq_introduction/README.md). Podstawy interfejsów oraz
implementacji kontraktu opisuje także [moduł 07](../../07-interfejsy_abstrakcje/_04_interfaces_intro/README.md).

## 📖 Interfejsy Fundamentalne

### IEnumerable<T>

```csharp
public interface IEnumerable<out T>
{
    IEnumerator<T> GetEnumerator();
}
```

`GetEnumerator()` rozpoczyna nową iterację i zwraca obiekt, który ją prowadzi.
`out T` oznacza kowariancję: sekwencję bardziej szczegółowego typu można
odczytywać jako sekwencję typu bazowego. Nie oznacza to możliwości dodawania
elementów do sekwencji.

### IEnumerator<T>

```csharp
public interface IEnumerator<out T> : IDisposable, IEnumerator
{
    T Current { get; }
    bool MoveNext();
}
```

`MoveNext()` przesuwa pozycję na kolejny element i zwraca `false`, gdy sekwencja
się skończy. `Current` zwraca element na bieżącej pozycji; przed pierwszym
`MoveNext()` i po zwróceniu `false` odczyt `Current` nie jest dozwolony.
`Reset()` należy do bazowego, niegenerycznego `IEnumerator`, ale wiele
enumeratorów nie obsługuje cofania i zgłasza `NotSupportedException`.

---

## 🔄 Pętla `foreach` - Jak To Działa?

```csharp
// Pseudokod pętli foreach
foreach (var item in collection)
{
    Console.WriteLine(item);
}

// Tłumaczenie na IEnumerator
using (var enumerator = collection.GetEnumerator())
{
    while (enumerator.MoveNext())
    {
        var item = enumerator.Current;
        Console.WriteLine(item);
    }
}
```

`foreach` odpowiada uproszczonemu schematowi powyżej: pobiera enumerator,
sprawdza `MoveNext`, odczytuje `Current`, a na końcu zwalnia enumerator przez
`Dispose` (także przy wcześniejszym wyjściu lub wyjątku). Kompilator może
optymalizować szczegóły dla tablic i konkretnych kolekcji, ale kontrakt
iterowania pozostaje ten sam.

---

## 💻 Implementacja Ręczna

### Iterator Ręczny

```csharp
public class ManualList<T> : IEnumerable<T>
{
    private readonly T[] items;
    private int count;
    
    public ManualList()
    {
        items = new T[10];
        count = 0;
    }
    
    public void Add(T item)
    {
        if (count == items.Length)
            throw new InvalidOperationException("Lista jest pełna");

        items[count++] = item;
    }
    
    public IEnumerator<T> GetEnumerator()
    {
        return new ManualListEnumerator(this);
    }
    
    IEnumerator IEnumerable.GetEnumerator() => GetEnumerator();
    
    // Zagnieżdżona klasa Enumeratora
    private class ManualListEnumerator : IEnumerator<T>
    {
        private ManualList<T> list;
        private int index = -1;
        
        public ManualListEnumerator(ManualList<T> list)
        {
            this.list = list;
        }
        
        public T Current
        {
            get
            {
                if (index < 0 || index >= list.count)
                    throw new InvalidOperationException("Enumerator nie wskazuje elementu");
                return list.items[index];
            }
        }
        
        object IEnumerator.Current => Current!;
        
        public bool MoveNext()
        {
            index++;
            return index < list.count;
        }
        
        public void Reset() => index = -1;
        
        public void Dispose() { }
    }
}
```

Ręczne pisanie enumeratora rzadko jest potrzebne - trzeba poprawnie obsłużyć
stan początkowy, koniec sekwencji, `Current` oraz zwalnianie zasobów. Ten
przykład jest dydaktyczny; `List<T>` jest właściwym wyborem dla typowej
modyfikowalnej listy. `ManualList<T>` ma stałą pojemność i zgłasza wyjątek
po zapełnieniu; pokazuje to, że implementacja enumeratora nie zapewnia
automatycznie zachowania pełnej kolekcji.

---

## 🚀 Iterator `yield` - Uproszczona Implementacja

### Yield Return

```csharp
public class YieldList<T> : IEnumerable<T>
{
    private T[] items;
    private int count;
    
    public YieldList()
    {
        items = new T[10];
        count = 0;
    }
    
    public void Add(T item)
    {
        if (count == items.Length)
            Array.Resize(ref items, items.Length * 2);

        items[count++] = item;
    }
    
    public IEnumerator<T> GetEnumerator()
    {
        for (int i = 0; i < count; i++)
        {
            yield return items[i];
        }
    }
    
    IEnumerator IEnumerable.GetEnumerator() => GetEnumerator();
}
```

Kompilator **automatycznie** generuje enumerator, który zapamiętuje swoją
pozycję pomiędzy wywołaniami `MoveNext()`. Wykonanie iteratora jest odroczone:
ciało metody zaczyna działać, gdy klient rozpoczyna iterację, a `yield return`
zwraca pojedynczy element i zatrzymuje wykonanie do następnego kroku.

### Yield Break

```csharp
public IEnumerable<int> GetNumbersUntilZero()
{
    while (true)
    {
        int input = int.Parse(Console.ReadLine() ?? "0");
        if (input == 0)
            yield break;  // Przerwij iterację
        yield return input;
    }
}
```

`yield break` kończy bieżącą sekwencję. Iterator nie może w tej samej metodzie
z blokiem `yield` zwrócić `null` przez `return null`; jeśli metoda zwraca
`IEnumerable<T>`, oznacz brak wyników pustą sekwencją (`yield break`).

---

## 🎯 Praktyczne Przykłady

### 1. Custom Range

```csharp
public class Range : IEnumerable<int>
{
    private int start;
    private int end;
    
    public Range(int start, int end)
    {
        this.start = start;
        this.end = end;
    }
    
    public IEnumerator<int> GetEnumerator()
    {
        for (int i = start; i < end; i++)
        {
            yield return i;
        }
    }
    
    IEnumerator IEnumerable.GetEnumerator() => GetEnumerator();
}

// Użycie
foreach (var i in new Range(1, 5))
{
    Console.WriteLine(i);  // 1, 2, 3, 4
}
```

Zakres jest półotwarty: zawiera `start`, ale nie zawiera `end`, podobnie jak
indeksowanie i `Enumerable.Range(start, count)`. Warto ustalić takie granice
jawnie, żeby uniknąć błędów o jeden element.

### 2. Fibonacci Sequence

```csharp
public class Fibonacci : IEnumerable<long>
{
    private int count;
    
    public Fibonacci(int count) => this.count = count;
    
    public IEnumerator<long> GetEnumerator()
    {
        long a = 0, b = 1;
        for (int i = 0; i < count; i++)
        {
            yield return a;
            (a, b) = (b, a + b);  // Tuple deconstruction
        }
    }
    
    IEnumerator IEnumerable.GetEnumerator() => GetEnumerator();
}

// Użycie
foreach (var fib in new Fibonacci(5))
{
    Console.WriteLine(fib);  // 0, 1, 1, 2, 3
}
```

### 3. Reverse Iterator

```csharp
public class ReverseIterator<T> : IEnumerable<T>
{
    private readonly T[] items;
    
    public ReverseIterator(T[] items) => this.items = items;
    
    public IEnumerator<T> GetEnumerator()
    {
        for (int i = items.Length - 1; i >= 0; i--)
        {
            yield return items[i];
        }
    }
    
    IEnumerator IEnumerable.GetEnumerator() => GetEnumerator();
}

// Użycie
var reversed = new ReverseIterator<int>(new[] { 1, 2, 3 });
// Iteruje: 3, 2, 1
```

Klasa przechowuje referencję do tablicy, a nie jej kopię. Jeśli tablica
zostanie zmieniona przed lub podczas iteracji, wyniki mogą odzwierciedlać
zmienione dane. Jeśli potrzebna jest migawka, skopiuj tablicę w konstruktorze.

---

## 🆕 Nowoczesne Cechy (C# 9+)

### Iterator as Method Group

```csharp
public IEnumerable<int> GetNumbers()
{
    yield return 1;
    yield return 2;
    yield return 3;
}

// Można używać jako LINQ source
var doubled = GetNumbers().Select(x => x * 2);
```

### Pusta sekwencja w iteratorze

```csharp
public IEnumerable<string> GetNames(bool includeName)
{
    if (includeName)
        yield return "Alice";
    else
        yield break;  // Pusta sekwencja
}
```

---

## 📊 Diagramy

```mermaid
graph TD
    A["IEnumerable<T>"]
    B["GetEnumerator()"]
    C["IEnumerator<T>"]
    D["Current - aktualna wartość"]
    E["MoveNext() - następny element"]
    F["Reset() - reset"]
    
    A --> B
    B --> C
    C --> D
    C --> E
    C --> F
    
    G["foreach pętla"]
    G -->|"pod maską"| C
```

---

## 💡 Best Practices

1. **Implementując `IEnumerable<T>`, jawnie dodaj wymagany mostek non-generic**
   ```csharp
   IEnumerator IEnumerable.GetEnumerator() => GetEnumerator();
   ```

2. **Używaj `yield` zamiast ręcznej implementacji**
   ```csharp
   // ✅ Proste i czytelne
   public IEnumerator<T> GetEnumerator()
   {
       foreach (var item in items)
           yield return item;
   }
   ```

3. **Dispose w enumeratorze**
   ```csharp
   public void Dispose() 
   {
       // Czyszczenie zasobów
   }
   ```

   Gdy iterator używa `yield`, kompilator generuje obsługę stanu i `Dispose`;
   własną implementację `Dispose` pisz tylko wtedy, gdy rzeczywiście
   implementujesz enumerator ręcznie.
4. **Nie zakładaj, że `IEnumerable<T>` można przejść wielokrotnie** — źródło może
   czytać strumień, wykonywać zapytanie lub mieć skutki uboczne.

---

## 📚 Referencje

- [IEnumerable<T> Documentation](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1)
- [yield keyword](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/yield)

---

**Następnie:** [4. Interfejsy porównania obiektów](../_04_comparison_interfaces/README.md)
