# Temat 6: Wzorce Pracy ze Zdarzeniami

## 🎯 Cel Tematu

Praktyczne wzorce i best practices pracy z zdarzeniami.

Zwykłe zdarzenie dobrze działa, gdy publisher i subskrybenci są blisko siebie.
Event Bus dodaje pośrednika, który kieruje komunikaty według typu; weak event
zmienia sposób przechowywania subskrybentów; asynchroniczny event definiuje,
jak czekać na zakończenie handlerów. Każdy z tych wzorców rozwiązuje inny
problem i zwiększa złożoność - nie należy stosować ich automatycznie.

---

## 📖 Zaawansowane Wzorce

### Pattern 1: Event Bus / Aggregator

```csharp
public class EventBus
{
    private readonly Dictionary<Type, List<Delegate>> handlers = new();

    public void Subscribe<T>(Action<T> handler)
    {
        ArgumentNullException.ThrowIfNull(handler);
        var eventType = typeof(T);
        if (!handlers.ContainsKey(eventType))
            handlers[eventType] = new();
        
        handlers[eventType].Add(handler);
    }

    public void Publish<T>(T eventData)
    {
        if (handlers.TryGetValue(typeof(T), out var list))
        {
            foreach (var handler in list.Cast<Action<T>>())
                handler(eventData);
        }
    }
}
```

Ten prosty bus obsługuje tylko dokładny typ komunikatu, działa synchronicznie
i nie jest bezpieczny wielowątkowo. Handler wykonuje się w tym samym stosie
wywołań co `Publish`, więc wyjątek może przerwać publikację i dotrzeć do
producenta. W produkcyjnym API warto rozważyć:

- `Unsubscribe` albo token `IDisposable`, aby subskrypcja miała jawny cykl życia;
- snapshot listy handlerów przed iteracją, jeśli subskrybenci mogą zmieniać
  listę podczas publikacji;
- synchronizację albo wymaganie, że rejestracja i publikacja odbywają się na
  jednym wątku;
- politykę błędów: zatrzymać publikację, kontynuować i zebrać wyjątki, czy
  przekazać je do osobnego kanału błędów.

Event Bus nie jest brokerem wiadomości. Sam nie zapewnia kolejki, trwałości,
retry, deduplikacji ani komunikacji między procesami.

### Pattern 2: Weak Events (Zapobieganie Memory Leaks)

```csharp
public class WeakEventManager<TEventArgs> where TEventArgs : EventArgs
{
    private readonly List<WeakReference> handlers = new();

    public void AddHandler(EventHandler handler)
    {
        handlers.Add(new WeakReference(handler));
    }

    public void RaiseEvent(object sender, TEventArgs e)
    {
        handlers.RemoveAll(wr => !wr.IsAlive);
        
        foreach (var wr in handlers)
        {
            if (wr.Target is EventHandler handler)
                handler(sender, e);
        }
    }
}
```

Powyższy kod jest tylko szkicem idei, nie kompletnym menedżerem produkcyjnym.
Sama słaba referencja do obiektu delegaty może spowodować zbyt wczesne
zniknięcie handlera, a dla metody instancji trzeba osobno przechować słabą
referencję do celu i informację o metodzie. Trzeba też obsłużyć metody
statyczne, usuwanie wpisów i wyścigi między garbage collectorem a publikacją.
Weak event ma sens głównie wtedy, gdy publisher ma długie życie i nie można
zagwarantować ręcznego `-=`; zwykłe jawne odsubskrybowanie jest prostsze.

### Pattern 3: Async Events

```csharp
public delegate Task AsyncEventHandler(object? sender, EventArgs e);

public class AsyncEventPublisher
{
    public event AsyncEventHandler? OnEvent;

    public async Task RaiseEventAsync()
    {
        var handlers = OnEvent?.GetInvocationList()
            .Cast<AsyncEventHandler>()
            .ToArray();
        if (handlers is null)
            return;

        var tasks = handlers.Select(h => h(this, EventArgs.Empty));
        await Task.WhenAll(tasks);
    }
}
```

`Task.WhenAll` uruchamia handlery współbieżnie i czeka na wszystkie. Ich
kolejność zakończenia może być inna niż kolejność subskrypcji. Jeśli handler
zgłosi wyjątek, `WhenAll` kończy się błędem; wywołujący musi zdecydować, czy
logować i kontynuować, czy przerwać operację. `AsyncEventHandler` jest własnym
typem z tego przykładu - standardowy `EventHandler<TEventArgs>` zwraca `void`
i nie ma wbudowanego mechanizmu oczekiwania na `Task`.

W wielu API lepsza jest jawna metoda `Task PublishAsync(...)` albo metoda
serwisu zwracająca `Task`, ponieważ wtedy kontrakt błędów, anulowania i
zakończenia jest widoczny dla wywołującego.

---

## 💡 Best Practices

1. **Zawsze sprawdzaj null**: `OnEvent?.Invoke(...)`
2. **Unsubscribe gdy nie potrzeba**: `event -= handler`
3. **Używaj EventArgs**: `new CustomEventArgs { ... }`
4. **Standardowy wzorzec**: `EventHandler<TEventArgs>`
5. **Nie ukrywaj kolejności i błędów** - synchroniczne eventy wykonują handlery
   w wątku publishera.
6. **Zdefiniuj cykl życia subskrypcji** - zwracaj `IDisposable` albo przechowuj
   referencję do handlera, jeśli subskrypcja jest czasowa.
7. **Nie używaj Event Bus jako globalnego magazynu zależności** - przekazuj
   jawne kontrakty przez konstruktor, a bus stosuj dla faktycznych komunikatów.

---

## 🔗 Referencje

- [Event Patterns - Microsoft Docs](https://learn.microsoft.com/en-us/dotnet/fundamentals/events/how-to-raise-base-class-events-in-derived-classes)

---

## 🔗 Powiązane tematy

- [Fundamenty zdarzeń](../_05_events_fundamentals/README.md) wyjaśniają
  `EventHandler<TEventArgs>` i ograniczenie `event`.
- [Delegata czy zdarzenie?](../_07_delegates_vs_events/README.md) pokazuje,
  kiedy te wzorce są zbyt ciężkie dla prostego callbacku.
- Dla `Task`, anulowania i propagacji wyjątków zobacz
  [moduł 11](../../11-async/README.md).

---

## ➡️ Następny Krok

Temat 7: **Delegacje czy Zdarzenia?** - wybór w praktyce
