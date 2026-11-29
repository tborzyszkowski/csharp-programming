# Temat 4: CPU-Bound Operations ⚙️

## Wprowadzenie

CPU-bound operacje (długo trwające obliczenia) wymagają innego podejścia niż
I/O. Samo `async` nie rozbije obliczeń na części i nie zwolni wątku, który je
wykonuje. `Task.Run` może przenieść synchroniczną funkcję na ThreadPool, gdy
chcesz zwolnić wątek UI albo uruchomić niezależną pracę w aplikacji klienckiej.
Nie należy bezrefleksyjnie opakowywać nim każdej metody serwerowej - ThreadPool
ma ograniczony rozmiar, a przeniesienie pracy nie zmniejsza kosztu CPU.

## Kiedy Użyć Task.Run?

```csharp
// ❌ Sztuczne async nie pomaga CPU-bound
public async Task<int> CalculateAsync(int n)
{
    await Task.Delay(0);  // Nonsense!
    return Fibonacci(n);
}

// ✅ W aplikacji, która musi zwolnić bieżący thread, można użyć Task.Run
public async Task<int> CalculateAsync(int n)
{
    return await Task.Run(() => Fibonacci(n));
}
```

## Blokowanie i deadlock

```csharp
// ❌ Blokuje bieżący thread; na UI/context-bound kodzie może powstać deadlock
var result = GetNumberAsync().Result;  // Blokuje thread!

// ✅ Dobrze
var result = await GetNumberAsync();
```

`Task.Run` nie jest uniwersalnym lekarstwem na deadlock. Najlepszy przepływ
to async all the way: metoda wyżej również zwraca `Task` i używa `await`.
Dla obliczeń równoległych dobierz liczbę zadań do liczby rdzeni i mierz
narzut ThreadPool; trzy identyczne `Task.Run` nie zawsze są szybsze od jednego
obliczenia.

### Anulowanie obliczeń

CPU-bound kod musi sam sprawdzać token, bo runtime nie zatrzyma bezpiecznie
dowolnej funkcji w połowie instrukcji:

```csharp
static long Sum(CancellationToken ct)
{
    long result = 0;
    for (var i = 0; i < 10_000_000; i++)
    {
        ct.ThrowIfCancellationRequested();
        result += i;
    }
    return result;
}

var value = await Task.Run(() => Sum(ct), ct);
```

Przekazanie tokena do `Task.Run` nie zastępuje sprawdzania go w funkcji.
