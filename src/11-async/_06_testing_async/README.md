# Temat 6: Testing Async Code 🧪

Pisanie testów dla metod asynchronicznych w xUnit. Ten katalog zawiera
uruchamialną demonstrację asercji, ale sam projekt jest aplikacją konsolową
(nie ma pakietu xUnit ani testów odkrywanych przez `dotnet test`). Poniższe
fragmenty pokazują docelowy kształt prawdziwych testów.

```csharp
[Fact]
public async Task GetData_ReturnsData()
{
    var result = await _service.GetDataAsync();
    Assert.NotNull(result);
}
```

Test zwraca `Task`, więc runner czeka na jego zakończenie i widzi wyjątki.
Nie używaj `async void` w testach - test mógłby zakończyć się zanim operacja
się skończy, a wyjątek trafiłby poza runner.

### Testowanie wyjątku

```csharp
[Fact]
public async Task FailingMethod_ThrowsExpectedException()
{
    var service = new DataService();

    var exception = await Assert.ThrowsAsync<InvalidOperationException>(
        () => service.FailingMethodAsync());

    Assert.Equal("Test error", exception.Message);
}
```

Przekazuj do `ThrowsAsync` funkcję zwracającą task, nie wywołuj taska wcześniej
i nie używaj `Assert.Throws` dla kodu asynchronicznego.

### Czas i anulowanie

Unikaj `Task.Delay(5000)` jako mechanizmu synchronizacji testu. Takie testy są
wolne i niestabilne. Wstrzyknij zegar, scheduler lub zależność wykonującą
opóźnienie:

```csharp
public interface IAsyncDelay
{
    Task DelayAsync(TimeSpan delay, CancellationToken ct);
}
```

W teście użyj fake'a, który kończy się natychmiast albo pozwala ręcznie
zwolnić oczekujący task. Jeśli testujesz timeout, ustaw krótki limit, anuluj
operację i zawsze zwolnij `CancellationTokenSource`.

### Mockowanie zależności

Serwis powinien otrzymać klienta HTTP, repozytorium lub zegar przez konstruktor.
Mock/fake zwraca `Task.FromResult(...)`, `Task.FromException(...)` albo
`Task.FromCanceled(...)`, dzięki czemu test sprawdza reakcję na sukces, błąd
i anulowanie bez sieci ani realnego czasu.
