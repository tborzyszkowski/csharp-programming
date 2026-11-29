# Temat 10: Modern C# Features 🚀

`ValueTask`, async iterators i top-level `async Main`. Są to narzędzia
uzupełniające `Task`, a nie zamienniki, których należy używać wszędzie.

```csharp
// ValueTask: przydatny, gdy wynik często jest gotowy synchronicznie
public ValueTask<int> GetNumberAsync()
{
    if (_cache.TryGetValue("key", out var value))
        return new ValueTask<int>(value);  // brak Task dla cache hit
    
    return new ValueTask<int>(FetchAsync());
}

// Top-level statements mogą używać await (C# 7.1+)
await RunAsync();
async Task RunAsync() { }
```

### ValueTask - kiedy i dlaczego?

`ValueTask<T>` może uniknąć alokacji, gdy wynik często jest dostępny od razu,
ale ma większy kontrakt i nie powinien być domyślnym typem publicznego API.
Nie przechowuj go długo, nie oczekuj wielokrotnie i nie używaj `.Result`.
Jeśli wynik jest zwykle asynchroniczny, `Task<T>` jest prostszy i lepiej
współpracuje z kompozycją (`WhenAll`, cache tasków, wielokrotne oczekiwanie).

Cache w przykładzie jest używany z jednego wątku. Przy współbieżnym dostępie
zastąp zwykły `Dictionary` odpowiednią synchronizacją lub
`ConcurrentDictionary`, a inicjalizację wartości zabezpiecz przed
podwójnym pobraniem.

### Async iterators

`IAsyncEnumerable<T>` łączy leniwe generowanie z oczekiwaniem na kolejny
element. Konsument może zakończyć iterację wcześniej, ale źródło powinno
obsługiwać anulowanie przez `[EnumeratorCancellation]` i
`WithCancellation`. Nie materializuj strumienia do listy, jeśli jego rozmiar
jest nieograniczony lub dane są drogie.

Top-level `await` upraszcza punkt wejścia, ale nie zmienia semantyki
`Task.Main`: wyjątek w głównym tasku kończy proces, jeśli nie zostanie
obsłużony.
