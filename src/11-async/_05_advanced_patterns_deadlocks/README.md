# Temat 5: Advanced Patterns & Deadlocks ⚠️

## Kluczowe Tematy

### CancellationToken
```csharp
public async Task<string> FetchDataAsync(CancellationToken ct)
{
    for (var i = 0; i < 10; i++)
    {
        ct.ThrowIfCancellationRequested();
        await Task.Delay(1000, ct);
    }

    return "Data";
}
```

Token jest sygnałem współpracy, a nie siłowym przerwaniem wątku. Metoda
sprawdza go jawnie albo przekazuje do API, które go obsługuje. Po anulowaniu
zwykle propaguj `OperationCanceledException`; warstwa najwyżej położona może
potraktować ją jako normalne zakończenie. Nie łap wyjątku w pętli i nie
kontynuuj pracy po anulowaniu.

`CancellationTokenSource` należy zwalniać (`using`), a `CancelAfter` jest
wygodnym sposobem ustawienia terminu:

```csharp
using var cts = new CancellationTokenSource(TimeSpan.FromSeconds(2));
await FetchDataAsync(cts.Token);
```

### Deadlock: .Result na UI Thread
```csharp
// ❌ Blokuje UI thread; jeśli await chce wrócić do UI contextu, powstaje deadlock
var result = GetDataAsync().Result;

// ✅ Dobrze
var result = await GetDataAsync();
```

### ConfigureAwait(false)
```csharp
// W library code (non-UI):
await GetDataAsync().ConfigureAwait(false);

// Nie przechwytuj SynchronizationContext w kodzie bibliotecznym
```

Deadlock nie występuje przy każdym `.Result`. Występuje wtedy, gdy blokowany
wątek posiada `SynchronizationContext`/scheduler, a continuation po `await`
czeka na powrót właśnie do niego. W aplikacji konsolowej często nie ma takiego
kontekstu, ale `.Result` nadal blokuje i może wyczerpać ThreadPool.
Najbezpieczniejsza zasada to nie blokować na taskach i propagować `async` do
granicy aplikacji.

`ConfigureAwait(false)` nie „przyspiesza każdego await”. Mówi, że continuation
nie musi wrócić do przechwyconego kontekstu. W bibliotece po takim `await` nie
wolno zakładać dostępu do UI; w kodzie aplikacji wybór zależy od potrzeb
frameworka.

### Timeout bez ręcznego `WhenAny`

W .NET 6+ można wyrazić timeout przez `WaitAsync`:

```csharp
async Task RunAsync(CancellationToken ct)
    => await SlowOperationAsync(ct).WaitAsync(TimeSpan.FromSeconds(2), ct);
```

W praktyce rozdziel token pracy od tokena timeoutu i pamiętaj, że timeout
przerywa oczekiwanie, ale nie zatrzyma operacji, która ignoruje token. Jeśli
operacja ma zostać zatrzymana, musi obsługiwać przekazany token.

---

## Pełna Dokumentacja

[Więcej szczegółów w README.md](README.md)
