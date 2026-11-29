# Temat 12: Reactive Extensions (IObservable Patterns)

## 📚 Koncepcja

Reactive Extensions (Rx) to biblioteka .NET do komponowania asynchronicznych i event-driven programów przy użyciu observable sequences i LINQ operators.

**Motto:** "Rx to LINQ dla events" 

Rx nie jest zamiennikiem `Task` dla pojedynczej operacji. `Task<T>` reprezentuje
jedną wartość (albo jeden błąd), a `IObservable<T>` reprezentuje sekwencję
wartości w czasie, zakończoną `OnCompleted` albo `OnError`. Subskrypcja jest
częścią cyklu życia i zwykle zwraca `IDisposable`, który trzeba zwolnić.

```csharp
// Zamiast:
var button = new Button();
button.Click += (sender, e) => { /* handle click */ };

// Możesz:
Observable.FromEvent<EventHandler, EventArgs>(
    h => button.Click += h,
    h => button.Click -= h
)
.Subscribe(e => { /* handle click */ });
```

---

## 🎯 Kluczowe Koncepty

### 1. **IObservable<T> i IObserver<T>**

```csharp
// Producer
public interface IObservable<out T>
{
    IDisposable Subscribe(IObserver<T> observer);
}

// Consumer
public interface IObserver<in T>
{
    void OnNext(T value);
    void OnError(Exception error);
    void OnCompleted();
}
```

### 2. **Push vs Pull**

```csharp
// Pull (Enumerable) - kod pyta o dane
foreach (var item in list)
{
    Console.WriteLine(item);
}

// Push (Observable) - dane przychoddzą do kodu
observable.Subscribe(
    onNext: item => Console.WriteLine(item),
    onError: error => Console.WriteLine($"Error: {error}"),
    onCompleted: () => Console.WriteLine("Done")
);
```

Po `OnError` albo `OnCompleted` strumień jest zakończony i nie powinien
wysyłać kolejnych wartości. `OnError` jest terminalny; obsłuż go operatorem
`Catch`/`Retry` albo callbackiem. Zawsze przechowuj `IDisposable` i wywołaj
`Dispose`, jeśli subskrypcja ma zakończyć się przed końcem źródła.

### 3. **Cold/Hot i moment wykonania**

```csharp
// Enumerable (Lazy) - dane generowane na żądanie
var query = numbers
    .Where(x => x > 5)      // Nie wykonane jeszcze!
    .Select(x => x * 2);    // Nie wykonane jeszcze!

foreach (var item in query) // Teraz wykonane
{
    // Use item
}

// Observable (Push) - po subskrypcji źródło może rozpocząć emisję
var observable = Observable.Range(1, 10)
    .Where(x => x > 5)      // Rejestruje operację
    .Select(x => x * 2);    // Rejestruje operację

using var subscription = observable.Subscribe( // Tutaj rozpoczyna się subskrypcja
    onNext: Console.WriteLine);
```

Wiele observable jest **cold**: każda subskrypcja uruchamia źródło od początku.
`Subject`, zdarzenie UI lub współdzielony timer są zwykle **hot**: wartości
powstają niezależnie od konkretnego subskrybenta, więc spóźniony subskrybent
może je stracić. `Subscribe` nie zawsze oznacza wykonanie synchroniczne -
źródło może publikować z innego wątku lub później.

---

## 🔄 Observable Lifecycle

```
Subscription
    ↓
OnNext (zero lub więcej razy)
    ↓
OnCompleted lub OnError (dokładnie raz)
    ↓
Unsubscribe
```

### Przykład:
```csharp
observable.Subscribe(
    onNext: x => Console.WriteLine($"Value: {x}"),
    onError: e => Console.WriteLine($"Error: {e}"),
    onCompleted: () => Console.WriteLine("Completed")
);
```

---

## 💡 Praktyczne Wzorce

### 1. **Converting Events to Observables**
```csharp
// Button clicks jako observable
var clicks = Observable.FromEvent<EventHandler, EventArgs>(
    h => button.Click += h,
    h => button.Click -= h
);

clicks.Subscribe(_ => Console.WriteLine("Clicked!"));
```

### 2. **Mouse Movements**
```csharp
var mouseMoves = Observable.FromEvent<MouseEventHandler, MouseEventArgs>(
    h => form.MouseMove += h,
    h => form.MouseMove -= h
);

mouseMoves
    .Throttle(TimeSpan.FromMilliseconds(100))  // debounce: czekaj na pauzę
    .Subscribe(e => Console.WriteLine($"Mouse: {e.X}, {e.Y}"));
```

### 3. **Timer / Polling**
```csharp
Observable.Interval(TimeSpan.FromSeconds(1))
    .Take(10)
    .Subscribe(x => Console.WriteLine($"Tick {x}"));
```

Źródło `Interval` jest nieskończone. Bez `Take`, tokena albo `Dispose`
subskrypcja będzie działać do końca procesu.

### 4. **Subject - Both Producer and Consumer**
```csharp
var subject = new Subject<string>();

// Multiple subscribers
subject.Subscribe(x => Console.WriteLine($"Sub1: {x}"));
subject.Subscribe(x => Console.WriteLine($"Sub2: {x}"));

// Multiple values
subject.OnNext("First");   // Obie subskrypcje dostają
subject.OnNext("Second");  // Obie subskrypcje dostają
subject.OnCompleted();     // Stream zakończony
```

### 5. **ReplaySubject - Replay Past Values**
```csharp
var replay = new ReplaySubject<string>(2);  // Replay 2 ostatnie wartości

replay.OnNext("A");
replay.OnNext("B");
replay.OnNext("C");

replay.Subscribe(x => Console.WriteLine(x));  // Wypisze: B, C
```

---

## 🔀 Operatory LINQ

### Transformacja
```csharp
observable.Select(x => x * 2)               // Map
observable.SelectMany(x => GetMore(x))      // Flat map
observable.Cast<int>()                      // Type cast
```

### Filtrowanie
```csharp
observable.Where(x => x > 5)                // Filter
observable.DistinctUntilChanged()           // Remove duplicates
observable.SkipWhile(x => x < 3)            // Skip until condition
observable.Take(5)                          // Take first 5
```

### Kombinacja
```csharp
Observable.Concat(obs1, obs2)               // Sekwencyjnie
Observable.Merge(obs1, obs2)                // Równocześnie
Observable.CombineLatest(obs1, obs2)        // Najnowsze z każdego
Observable.Zip(obs1, obs2)                  // Pair elements
```

### Temporalne
```csharp
observable.Delay(TimeSpan.FromSeconds(1))   // Opóźnij
observable.Throttle(TimeSpan.FromMilliseconds(500))  // Ogranicz częstotliwość
observable.Buffer(5)                        // Group 5 items
```

W Rx.NET `Throttle` pełni typowo rolę debounce (emituje po okresie ciszy);
dokładne nazwy i zachowanie sprawdź dla używanej wersji pakietu.

### Akumulacja
```csharp
observable.Scan((acc, x) => acc + x)        // Running accumulation
observable.Aggregate((acc, x) => acc + x)   // Final result
```

---

## 🛠️ System.Reactive Package

```bash
dotnet add package System.Reactive
```

### Główne Klasy

```csharp
using System.Reactive;
using System.Reactive.Linq;
using System.Reactive.Subjects;

// Basics
Observable.Create<T>(observer => { ... })
Observable.Return<T>(value)
Observable.Empty<T>()
Observable.Throw<T>(exception)

// Timers
Observable.Interval(timespan)
Observable.Timer(dueTime, period)

// Events
Observable.FromEvent(...)
Observable.FromEventPattern(...)

// Conversion
Observable.ToObservable(enumerable)
```

---

## 📊 Observable vs Enumerable

| Aspekt | Enumerable (LINQ) | Observable (Rx) |
|--------|---------|----------|
| **Pull/Push** | Pull | Push |
| **Moment startu** | Przy enumeracji | Zwykle przy subskrypcji |
| **Usage** | Collections | Events, Streams |
| **Multiple iterations** | Re-evaluates | Push to all subscribers |
| **Error handling** | Try-catch | OnError callback |
| **Completion** | When enumeration ends | OnCompleted callback |
| **Time-based** | Not built-in | Built-in (Delay, Throttle) |

---

## 🔗 Rx Pattern - Hot vs Cold

### Cold Observable
```csharp
// Każdy subscriber dostaje swoje dane
var cold = Observable.Range(1, 3);

cold.Subscribe(x => Console.WriteLine($"Sub1: {x}"));
cold.Subscribe(x => Console.WriteLine($"Sub2: {x}"));

// Output:
// Sub1: 1
// Sub1: 2
// Sub1: 3
// Sub2: 1
// Sub2: 2
// Sub2: 3
```

### Hot Observable
```csharp
// Wszyscy subscriberzy dzielą się danymi
var hot = new Subject<int>();

hot.Subscribe(x => Console.WriteLine($"Sub1: {x}"));
hot.OnNext(1);
hot.Subscribe(x => Console.WriteLine($"Sub2: {x}"));
hot.OnNext(2);

// Output:
// Sub1: 1
// Sub1: 2
// Sub2: 2
```

`Observable.Range` jest cold: oba subskrybenty otrzymują pełną sekwencję.
`Subject` jest hot i ręcznie publikuje wartości. `Subject` jest wygodny jako
mostek, ale może ukrywać zależności i wymaga ochrony przed równoczesnym
`OnNext`; preferuj zwykłe observable, gdy nie potrzebujesz ręcznego publish.

---

## 💪 Praktyczne Aplikacje Rx

### 1. **Auto-complete Search**
```csharp
IObservable<string> textChanges = textBox.TextChanged;

using var searchSubscription = textChanges
    .Throttle(TimeSpan.FromMilliseconds(300))
    .DistinctUntilChanged()
    .Select(query => Observable.FromAsync(ct => SearchAsync(query, ct)))
    .Switch()
    .ObserveOn(mainThread)
    .Subscribe(results => UpdateUI(results));
```

W takim scenariuszu trzeba dodać anulowanie poprzednich wyszukiwań
(`Switch`/`SelectMany` z tokenem), obsługę `OnError`, `ObserveOn` dla UI oraz
`Dispose` subskrypcji przy zamknięciu formularza. Sam `Throttle` nie zatrzyma
żądania, które już wystartowało.

### 2. **Gesture Recognition**
```csharp
touches
    .Buffer(TimeSpan.FromMilliseconds(100))
    .Where(x => x.Count > 3)
    .Select(x => RecognizeGesture(x))
    .Subscribe(gesture => HandleGesture(gesture));
```

### 3. **Reactive Forms**
```csharp
nameField.TextChanged.CombineLatest(
    emailField.TextChanged,
    (name, email) => new { name, email }
)
.Subscribe(x => ValidateForm(x));
```

---

## 📚 Referencje

- [System.Reactive](https://github.com/dotnet/reactive)
- [MSDN: Reactive Extensions](https://learn.microsoft.com/en-us/previous-versions/dotnet/reactive-extensions/hh242985)
- [RxJS Marbles (Visual Guide)](https://rxmarbles.com/)
- [Rx.NET Documentation](https://reactivex.io/)

---

## ✅ Summary

**Reactive Extensions** to potężne narzędzie do:
- Pracy z event streams
- Komponowania asynchronicznych operacji
- Obsługi złożonych scenariuszy UI
- Pracy z real-time data

**Kluczowe różnice od Async/Await:**
- `async/await` → dla pojedynczej operacji asynchronicznej
- `Rx` → dla strumieni (0, 1 lub więcej wartości)

Rx ma własny model błędów, czasu, schedulerów i anulowania przez subskrypcję.
Nie mieszaj bez wyjaśnienia `Task`, eventów i observable; określ, kto jest
właścicielem subskrypcji i na którym schedulerze wykonywane są operatory.

**Następny krok:** Łącz Async/Await z Reactive Extensions dla maksymalnej mocy!
