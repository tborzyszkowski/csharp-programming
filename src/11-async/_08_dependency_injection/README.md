# Temat 8: Dependency Injection + Async

Async initialization w DI kontenerach, `Lazy<Task<T>>`, `IAsyncInitialize`.

Konstruktor C# nie może być `async`, więc obiekt wymagający I/O podczas
tworzenia potrzebuje jawnego protokołu inicjalizacji. Najczęstsze opcje to:

- asynchroniczna fabryka (`CreateAsync`);
- utworzenie obiektu, a potem `InitializeAsync` przed udostępnieniem go innym;
- eager initialization w composition root/hosted service;
- leniwa inicjalizacja przez `Lazy<Task<T>>`, gdy zasób nie zawsze jest potrzebny.

Nie zwracaj z konstruktora częściowo zainicjalnego obiektu, jeśli jego metody
mogą zostać wywołane przed zakończeniem inicjalizacji.

```csharp
// Lazy<Task<T>> pattern
services.AddScoped<Lazy<Task<DataService>>>(sp =>
    new Lazy<Task<DataService>>(async () =>
    {
        var service = new DataService();
        await service.InitializeAsync();
        return service;
    }));
```

`Lazy<Task<T>>` gwarantuje pojedyncze utworzenie taska dla instancji `Lazy`,
ale zapamiętuje również wyjątek inicjalizacji. Kolejne wywołania otrzymają ten
sam faulted task; jeśli inicjalizację można ponowić, potrzebny jest jawny
mechanizm resetu/retry, a nie samo `Lazy`.

Zwróć uwagę na lifetime DI: nie przechowuj zależności `Scoped` w singletonie
bez poprawnej fabryki zakresów. Provider i zasoby asynchroniczne muszą być
zwalniane (`await using`/`IAsyncDisposable`), gdy ich typ tego wymaga.

Przykład inicjalizacji w composition root:

```csharp
await using var provider = services.BuildServiceProvider();
using var scope = provider.CreateScope();
var service = scope.ServiceProvider.GetRequiredService<IDataService>();
```

W prawdziwym hostingu aplikacji inicjalizację całego systemu często umieszcza
się w `IHostedService`/`BackgroundService`, zamiast blokować rejestrację DI
przez `.Result`.
