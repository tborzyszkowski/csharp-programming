# Temat 1: Async/Await Fundamentals 🚀

## Wprowadzenie

Programowanie asynchroniczne w C# pozwala reprezentować operacje, podczas
których kod nie musi blokować bieżącego wątku. Największą korzyść daje przy
oczekiwaniu na I/O; nie oznacza, że każda metoda wykona się szybciej ani że
automatycznie powstanie nowy wątek.

---

## 📖 Kluczowe Koncepty

### 1. TAP (Task-based Asynchronous Pattern)

**TAP** to wzorzec asynchroniczny oparty na klasach `Task` i `Task<T>`:

```csharp
// Zwraca Task (bez wyniku)
public async Task DoWorkAsync()
{
    await Task.Delay(1000);
    Console.WriteLine("Praca zakończona!");
}

// Zwraca Task<T> (z wynikiem typu T)
public async Task<int> GetNumberAsync()
{
    await Task.Delay(1000);
    return 42;
}
```

**Zasady TAP:**
- Publiczne metody asynchroniczne zwykle zwracają `Task`, `Task<T>`, a w
  odpowiednich hot pathach `ValueTask`/`ValueTask<T>`.
- Konwencja: suffix `Async` (`GetDataAsync`, `DoWorkAsync`).
- `async` pozwala używać `await`, ale metoda może nie mieć `await`; wtedy
  kompilator ostrzega, że wykonanie jest synchroniczne.
- `async void` stosuj głównie dla handlerów zdarzeń.

---

### 2. Task i Task<T>

**Task** - reprezentuje asynchroniczną operację:

```csharp
// Task - operacja bez wyniku
Task task = DoWorkAsync();
await task;

// Task<T> - operacja z wynikiem
Task<int> taskWithResult = GetNumberAsync();
int result = await taskWithResult;

// Alternatywnie (krócej)
int result = await GetNumberAsync();
```

**Wynik Taska może być:**
- zakończony sukcesem (`RanToCompletion`);
- zakończony wyjątkiem (`Faulted`);
- anulowany (`Canceled`).

`TaskStatus.Created` dotyczy ręcznie utworzonego `new Task(...)` i nie jest
typowym stanem tasków zwracanych przez metody TAP. Nie twórz tasków przez
`new Task` bez wyraźnego powodu - używaj metod, które od razu rozpoczynają
operację albo zwracają już istniejący task.

---

### 3. Async i Await Keywords

**`async`** - Oznacza, że metoda może zawierać `await` i zwraca asynchroniczny
kontrakt:

```csharp
// Bez async - zwykła synchroniczna funkcja
public void DoWork() { }

// Z async - może zawierać await
public async Task DoWorkAsync()
{
    // await jest dozwolony tutaj
    await Task.Delay(1000);
}
```

**`await`** - Rejestruje continuation i oddaje sterowanie, jeśli task nie jest
jeszcze ukończony:

```csharp
// ❌ Blokuje thread (synchronicznie czeka)
int result = GetNumberAsync().Result;
Thread.Sleep(1000);

// ✅ Nie blokuje bieżącego thread (asynchronicznie czeka)
int result = await GetNumberAsync();
```

Jeśli task jest już ukończony, `await` może kontynuować synchronicznie. Jeśli
nie jest, metoda zwraca kontrolę do wywołującego, a kod po `await` wykona się
później. Na UI continuation zwykle wraca do kontekstu UI; w bibliotece można
użyć `ConfigureAwait(false)`, jeśli powrót do tego kontekstu nie jest potrzebny.

---

### 4. Async/Await Flow

```csharp
async Task Example()
{
    Console.WriteLine("1. Start"); // Uruchamia się synchronicznie
    
    var data = await GetDataAsync(); // bieżący thread może zostać zwolniony
    
    Console.WriteLine("2. Data: " + data); // Uruchamia się gdy Task się skończy
}
```

**Co się dzieje:**
1. Kod uruchamia się synchronicznie aż do `await`
2. Na `await`: bieżący thread może zostać zwolniony (może robić inne rzeczy)
3. Gdy Task się skończy: continuation (reszta kodu) wykonuje się

---

### 5. Composition: Task.WhenAll i Task.WhenAny

**Task.WhenAll** - czeka aż WSZYSTKIE taskami się skończą:

```csharp
var task1 = GetDataAsync();
var task2 = GetDataAsync();
var task3 = GetDataAsync();

// Czeka aż wszystkie się skończą
await Task.WhenAll(task1, task2, task3);
```

Wariant generyczny zwraca tablicę wyników:

```csharp
int[] values = await Task.WhenAll(GetNumberAsync(), GetNumberAsync());
```

Jeśli kilka tasków zakończy się błędem, `WhenAll` kończy się błędem, ale
wszystkie taski nadal warto sprawdzić, jeśli potrzebujesz pełnej diagnostyki.
Anulowanie jednego z nich może spowodować status anulowania całego `WhenAll`.

**Task.WhenAny** - czeka aż JEDEN task się skończy:

```csharp
var task1 = DownloadAsync("url1");
var task2 = DownloadAsync("url2");

// Czeka na pierwszy
var firstCompleted = await Task.WhenAny(task1, task2);
```

`WhenAny` zwraca `Task<Task>` - po otrzymaniu zwycięzcy wykonaj
`await firstCompleted`, zamiast czytać `.Result`. Pozostałe taski nie są
automatycznie anulowane.

---

### 6. Exception Handling

```csharp
async Task SafeDoWorkAsync()
{
    try
    {
        await RiskyOperationAsync();
    }
    catch (IOException ex)
    {
        Console.WriteLine($"IO Error: {ex.Message}");
    }
    finally
    {
        Console.WriteLine("Cleanup");
    }
}
```

---

### 7. Fire-and-Forget (UNIKAJ!)

```csharp
// ❌ Fire-and-forget bez właściciela: wyjątek i zakończenie mogą zostać zgubione
_ = DoWorkAsync();

// ✅ Jeśli naprawdę musi być fire-and-forget, jawnie obsłuż wynik i wyjątek
_ = DoWorkAsync().ContinueWith(t =>
{
    if (t.IsFaulted)
        Console.WriteLine($"Error: {t.Exception?.GetBaseException().Message}");
});
```

Lepszym rozwiązaniem jest zwykle przekazanie taska do właściciela cyklu życia
i wykonanie `await`. `ContinueWith` ma złożone reguły filtrów i schedulerów;
nie zastępuje zwykłego `try`/`catch` wokół `await`. W aplikacji hostowanej
fire-and-forget powinien mieć kontrolowany lifetime, np. kolejkę background
workera.

---

## 💻 Praktyczne Przykłady

### Przykład 1: Synchronicznie vs Asynchronicznie

**Synchronicznie (blokuje thread):**
```csharp
Console.WriteLine("Start");
Thread.Sleep(2000);  // Blokuje na 2 sekundy!
Console.WriteLine("After 2s");
```

**Asynchronicznie (nie blokuje bieżącego thread podczas oczekiwania):**
```csharp
Console.WriteLine("Start");
await Task.Delay(2000);  // Bieżący thread może obsługiwać inne zadania
Console.WriteLine("After 2s");
```

### Przykład 2: Task.WhenAll

```csharp
async Task FetchMultipleDataAsync()
{
    var task1 = FetchAsync("data1");
    var task2 = FetchAsync("data2");
    var task3 = FetchAsync("data3");
    
    // Wszystkie 3 rozpoczynają się przed oczekiwaniem
    await Task.WhenAll(task1, task2, task3);
    
    Console.WriteLine("All done!");
}
```

### Przykład 3: ConfigureAwait

```csharp
// W bibliotekach (non-UI code)
await GetDataAsync().ConfigureAwait(false);

// Nie proś o powrót do przechwyconego SynchronizationContext.
// Po await nie dotykaj UI ani danych wymagających tego kontekstu.
```

---

## 🔗 Referencje

- [Async/Await - Microsoft Docs](https://learn.microsoft.com/en-us/dotnet/csharp/asynchronous-programming/)
- [Task-based Asynchronous Pattern](https://learn.microsoft.com/en-us/dotnet/standard/asynchronous-programming-patterns/task-based-asynchronous-pattern-tap)
- [async/await keywords](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/async)
- [Task API](https://learn.microsoft.com/en-us/dotnet/api/system.threading.tasks.task)

---

## 📚 Słownik Pojęć

| Termin | Wyjaśnienie |
|--------|-------------|
| **TAP** | Task-based Asynchronous Pattern |
| **Task** | Reprezentacja asynchronicznej operacji |
| **async** | Keyword: funkcja może zawierać await |
| **await** | Keyword: czeka na Task bez blokowania |
| **Continuation** | Kod po `await` (uruchamia się po skończeniu Task) |
| **Thread Pool** | Pula gotowych threadów dla operacji |
| **Context** | SynchronizationContext (UI, ASP.NET) |
| **ConfigureAwait** | Wybór, czy continuation ma wrócić do przechwyconego contextu |

---

**Następnie:** [Temat 2: Breakfast Example](../_02_breakfast_concurrent)
