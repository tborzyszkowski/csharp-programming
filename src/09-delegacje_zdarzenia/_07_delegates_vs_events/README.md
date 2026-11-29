# Temat 7: Delegacje czy Zdarzenia? Wybór i Best Practices

## 🎯 Cel Tematu

Nauczysz się kiedy używać delegacji a kiedy zdarzeń.

Najważniejsze pytanie brzmi: **kto ma prawo uruchomić przekazane zachowanie?**
Przy callbacku delegata jest argumentem operacji i kod przyjmujący delegatę
decyduje, kiedy ją wywoła. Przy zdarzeniu publisher jest właścicielem
momentu publikacji, a subskrybent tylko dołącza lub odłącza handler.

---

## 📊 Porównanie

| Aspekt | Delegacja | Zdarzenie |
|--------|-----------|----------|
| **Bezpieczeństwo** | Brak ochrony przed zmianami | ✅ Ochrona |
| **Reset z poza klasy** | Możliwy (`=`) | ❌ Niemożliwy |
| **Logika biznesowa** | ✅ Callback, Strategy | Nie |
| **Powiadomienia** | Nie | ✅ Observer, Pub-Sub |
| **Standardowy wzorzec** | - | ✅ .NET standard |

Fakt, że delegata może być multicast, nie czyni jej automatycznie zdarzeniem.
`event` jest ograniczeniem dostępu do delegaty: kod zewnętrzny nie może
przypisać nowej wartości ani wywołać wszystkich handlerów.

| Pytanie projektowe | Delegata | Zdarzenie |
|---|---|---|
| Czy wywołujący oczekuje wyniku lub zakończenia? | Dobrze pasuje | Zwykle nie |
| Czy jest jeden odbiorca operacji? | Zwykle tak | Nie jest to główny cel |
| Czy może być wielu niezależnych obserwatorów? | Możliwe, ale bez ochrony | Naturalny przypadek |
| Kto kontroluje publikację? | Kod posiadający delegatę | Tylko publisher |
| Jak odłączyć? | Zastąpić delegatę lub `-=` | `-=`; publisher nadal kontroluje listę |

---

## 📖 Kiedy Używać Delegacji?

### Scenariusz 1: Callback w Asynchronicznych Operacjach

```csharp
// ✅ DELEGACJA
public class FileDownloader
{
    public delegate void DownloadCompleted(string data);
    
    public void Download(string url, DownloadCompleted onComplete)
    {
        ArgumentNullException.ThrowIfNull(onComplete);
        var data = "... pobrane dane ...";
        onComplete(data);
    }
}
```

Jeśli API jest nowe i operacja jest naturalnie asynchroniczna, często lepiej
zwrócić `Task<string>` niż wymagać callbacku. `Task` przenosi wynik, wyjątek
i możliwość anulowania przez `CancellationToken`; callback jest nadal
przydatny w starszych API i prostych, synchronicznych strategiach.

### Scenariusz 2: Strategy Pattern

```csharp
// ✅ DELEGACJA
public void SortData(int[] data, Func<int, int, int> comparer)
{
    Array.Sort(data, (a, b) => comparer(a, b));
}
```

Delegata `comparer` opisuje jedną regułę, a metoda pozostaje niezależna od
konkretnej implementacji. Dla porównywania elementów kolekcji można też użyć
`IComparer<T>`; wybór opisuje [moduł 08](../../08-kolecje_generyczne/_04_comparison_interfaces/README.md).

### Scenariusz 3: Transformacja Danych

```csharp
// ✅ DELEGACJA (LINQ)
var numbers = new[] { 1, 2, 3 };
var doubled = numbers.Select(n => n * 2);  // Func<T, TResult>
```

---

## 📖 Kiedy Używać Zdarzeń?

### Scenariusz 1: Powiadomienia

```csharp
// ✅ ZDARZENIE
public class Button
{
    public event EventHandler? OnClick;
    
    public void Click()
    {
        OnClick?.Invoke(this, EventArgs.Empty);
    }
}
```

### Scenariusz 2: Obserwowanie Zmian

```csharp
// ✅ ZDARZENIE
public class Model
{
    public event EventHandler? OnDataChanged;
    
    private string data = "";
    public string Data
    {
        get => data;
        set
        {
            data = value;
            OnDataChanged?.Invoke(this, EventArgs.Empty);
        }
    }
}
```

W praktycznym kodzie nazwij zdarzenie np. `DataChanged`, a metodę
publikującą `OnDataChanged`. Nie udostępniaj publicznej delegaty, jeśli
subskrybenci nie powinni samodzielnie jej wywoływać lub czyścić.

### Scenariusz 3: Decoupling Komponentów

```csharp
// ✅ ZDARZENIE - UI nie musi znać biznesu
public class Application
{
    public event EventHandler<ApplicationErrorEventArgs>? Error;

    public sealed class ApplicationErrorEventArgs : EventArgs
    {
        public ApplicationErrorEventArgs(Exception exception)
            => Exception = exception;

        public Exception Exception { get; }
    }
    
    public void ProcessData()
    {
        try { /* ... */ }
        catch (Exception exception)
        {
            Error?.Invoke(this, new ApplicationErrorEventArgs(exception));
        }
    }
}
```

Własny typ `ApplicationErrorEventArgs` przenosi dane domenowe. Nie należy
automatycznie łapać każdego wyjątku tylko po to, aby opublikować event -
decyzja o propagacji, logowaniu i statusie operacji powinna należeć do
warstwy, która zna kontrakt błędu.

---

## 💡 Decyzja w Praktyce

**Użyj DELEGACJI gdy:**
- Potrzebujesz callback'a
- Implementujesz Strategy/Command pattern
- Pracujesz z LINQ
- Funkcja bierze funkcję jako parametr

**Użyj ZDARZENIA gdy:**
- Słabo sprzężone komponenty
- Multiple subscribers
- Powiadomienia o zmianach
- Publiczny interfejs klasy
- Standardowy .NET pattern

### Sygnały ostrzegawcze

- Jeśli klient musi znać kolejność, wynik i wyjątki wielu handlerów, zwykłe
  zdarzenie może być zbyt niejawne - rozważ jawną metodę koordynującą.
- Jeśli handler ma wykonać długą pracę, nie ukrywaj jej w `async void` event
  handlerze; rozważ `Task` albo jawny asynchroniczny kontrakt.
- Jeśli publisher jest długo żyjącym obiektem, zaplanuj odsubskrybowanie, aby
  nie utrzymywał krótkotrwałych subskrybentów przy życiu.

Temat 5 pokazuje standardowy wzorzec `EventHandler<TEventArgs>`, temat 6
omawia cykl życia i asynchroniczne handlery, a temat 8 składa te mechanizmy
w synchroniczny event bus.

---

## 🔗 Referencje

- [Events vs Delegates](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/events/)

---

## 🔗 Powiązane tematy

- [Fundamenty zdarzeń](../_05_events_fundamentals/README.md) pokazują
  standardowy wzorzec publisher-subscriber.
- [Wzorce zdarzeń](../_06_events_patterns/README.md) omawiają cykl życia,
  Event Bus i asynchroniczne handlery.
- Przykład większego przepływu znajduje się w
  [temacie 8](../_08_event_driven_architecture/README.md).

---

## ➡️ Następny Krok

Temat 8: **Event-Driven Architecture** - rzeczywisty projekt
