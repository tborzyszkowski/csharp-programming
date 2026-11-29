# Temat 3: I/O Operations 📡

## Wprowadzenie

Asynchroniczna obsługa I/O (Input/Output) obejmuje pliki, sieć i bazy danych.
Podczas oczekiwania na urządzenie lub zdalny serwer operacja może zwolnić
wątek, dzięki czemu aplikacja obsłuży inne żądania. Async nie zmniejsza
koniecznie czasu jednego żądania - poprawia wykorzystanie zasobów i
skalowalność.

---

## 📖 Dlaczego Async dla I/O?

**Synchronicznie (❌ zły):**
```csharp
var data = File.ReadAllText("file.txt");  // BLOKUJE thread!
var response = client.GetStringAsync(url).Result;  // blokuje; na UI może deadlock
```

**Asynchronicznie (✅ dobrze):**
```csharp
var data = await File.ReadAllTextAsync("file.txt");  // Thread wolny!
var response = await client.GetStringAsync(url);     // Czeka bez blokowania
```

---

## 💻 Przykłady

### File I/O

```csharp
public async Task ReadFileAsync()
{
    var content = await File.ReadAllTextAsync("data.txt");
    Console.WriteLine(content);
}

public async Task WriteFileAsync(string data)
{
    await File.WriteAllTextAsync("output.txt", data);
}
```

### HttpClient

```csharp
private readonly HttpClient _client = new();

public async Task<string> FetchDataAsync(string url)
{
    using var response = await _client.GetAsync(url);
    response.EnsureSuccessStatusCode();
    return await response.Content.ReadAsStringAsync();
}
```

`HttpClient` powinien mieć kontrolowany, długi cykl życia (np. `IHttpClientFactory`
albo współdzielona instancja), a nie być tworzony dla każdego żądania.
Przekazuj `CancellationToken`, ustawiaj timeout i sprawdzaj status HTTP;
`GetAsync` nie traktuje odpowiedzi 404/500 jako wyjątku bez
`EnsureSuccessStatusCode`.

### Multiple I/O Operations (Concurrent)

```csharp
public async Task<string[]> FetchMultipleAsync(params string[] urls)
{
    var tasks = urls.Select(url => _client.GetStringAsync(url)).ToList();
    var results = await Task.WhenAll(tasks);
    return results;
}
```

To przykład bez limitu współbieżności. Przy dużej liczbie adresów użyj
`SemaphoreSlim`, bounded Channel albo biblioteki, która ogranicza liczbę
jednoczesnych żądań. `WhenAll` kończy się błędem, gdy operacja się nie uda;
jeśli chcesz częściowe wyniki, zaprojektuj jawny typ wyniku zamiast połykać
wyjątki.

---

## 🎯 Profity

✅ **Nie blokuje thread** - thread może pracować nad innymi zadaniami  
✅ **Lepsze resource utilization** - mniej threadów potrzebnych  
✅ **Lepsza skalabilność** - można obsłużyć więcej równoczesnych operacji  
✅ **Responsywna aplikacja** - UI nie "zamraza się"  

### Pliki i streaming

`ReadAllTextAsync` jest wygodne dla małych/średnich plików, ale ładuje całość
do pamięci. Dla dużych danych użyj `FileStream` i czytaj fragmentami. Podobnie
`ReadAsStreamAsync` pozwala rozpocząć przetwarzanie przed pobraniem całej
odpowiedzi; pamiętaj o `using`/`await using`, aby zwolnić response i stream.

---

## 🔗 Referencje

- [HttpClient Best Practices](https://learn.microsoft.com/en-us/dotnet/fundamentals/networking/http/httpclient)
- [File.ReadAllTextAsync](https://learn.microsoft.com/en-us/dotnet/api/system.io.file.readalltextasync)
