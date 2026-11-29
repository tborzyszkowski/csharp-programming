# Temat 7: Async LINQ & Channels 📡

`IAsyncEnumerable<T>`, async streams i Channels (producer/consumer).

`IAsyncEnumerable<T>` jest asynchronicznym odpowiednikiem sekwencji pull:
odbiorca prosi o kolejny element przez `MoveNextAsync`. `Channel<T>` jest
zwykle kolejką push/pull między producentem i konsumentem. To różne abstrakcje:
iterator opisuje źródło sekwencji, a kanał przechowuje bufor i koordynuje
niezależnych uczestników.

```csharp
// Async stream (C# 8+)
public async IAsyncEnumerable<int> GetDataAsync()
{
    for (int i = 0; i < 10; i++)
    {
        await Task.Delay(100);
        yield return i;
    }
}

// Usage
await foreach (var item in GetDataAsync())
{
    Console.WriteLine(item);
}
```

`yield return` zwraca jeden element i zawiesza iterator do następnego
`MoveNextAsync`. Wyjątek kończy strumień błędem, a naturalny koniec kończy go
normalnie. Dodaj token anulowania, jeśli konsument może przerwać długie źródło:

```csharp
public async IAsyncEnumerable<int> GetDataAsync(
    [System.Runtime.CompilerServices.EnumeratorCancellation]
    CancellationToken ct = default)
{
    for (var i = 0; i < 10; i++)
    {
        await Task.Delay(100, ct);
        yield return i;
    }
}

await foreach (var item in GetDataAsync(ct).WithCancellation(ct))
{
    Console.WriteLine(item);
}
```

W praktyce użyj `await using`/`await foreach`, a nie materializuj całego
strumienia przez `ToList`, jeśli dane są duże lub pojawiają się stopniowo.

### Channels i backpressure

Kanał nieograniczony (`CreateUnbounded`) może zużyć dużo pamięci, gdy producent
jest szybszy niż konsument. Dla kontroli pamięci wybierz kanał ograniczony:

```csharp
var channel = Channel.CreateBounded<int>(capacity: 100);
await channel.Writer.WriteAsync(item, ct); // może poczekać na miejsce
await foreach (var item in channel.Reader.ReadAllAsync(ct))
{
    await ProcessAsync(item, ct);
}
```

Producent powinien wywołać `TryComplete`/`Complete` w `finally`, a konsument
czyta do końca przez `ReadAllAsync`. W razie błędu producenta przekaż wyjątek
do `TryComplete(exception)`, aby konsument nie czekał bez końca.

### „Async LINQ”

Podstawowe operatory `Enumerable` nie przyjmują asynchronicznego selektora
w taki sposób, aby automatycznie czekać na `Task`. Możesz użyć pętli
`await foreach`, biblioteki `System.Linq.Async` albo jawnie składać taski.
Przy operacji I/O na każdym elemencie zdecyduj, czy ma być sekwencyjna, czy
ograniczona współbieżnie - bezmyślne `Task.WhenAll` dla całego źródła może
przeciążyć usługę.
