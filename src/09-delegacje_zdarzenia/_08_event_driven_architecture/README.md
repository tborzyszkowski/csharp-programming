# Temat 8: Event-Driven Architecture - Większy Przykład

## 🎯 Cel Tematu

Praktyczny przykład - system zarządzania zamówieniami (e-commerce) używający delegacji i zdarzeń.

Event-driven architecture (EDA) rozdziela producenta komunikatu od kodu,
który na niego reaguje. Producent publikuje fakt, np. `OrderCreatedEvent`, a
nie wywołuje bezpośrednio `EmailNotificationService` czy
`AnalyticsService`. Dzięki temu można dodać kolejnego subskrybenta bez
zmiany `OrderService`.

Ten projekt jest **synchronicznym przykładem in-process**. `Publish` wywołuje
handlery na tym samym wątku i w tej samej operacji. Nie jest to jeszcze
rozproszony broker: nie ma trwałej kolejki, retry, potwierdzeń, partycji ani
gwarancji dostarczenia po restarcie procesu.

---

## 📖 Architektura Projektu

### Komponenty Systemu

```
┌──────────────────────────────────────────────────────────┐
│                    ORDER MANAGEMENT SYSTEM               │
├──────────────────────────────────────────────────────────┤
│                                                          │
│  ┌─────────────┐  ┌──────────┐  ┌───────────────────┐    │
│  │ OrderService│ →│ Events   │ →│  Subscribers      │    │
│  │  (Publisher)│  │(EventBus)│  │  (Analytics,      │    │
│  └─────────────┘  └──────────┘  │   Email, etc)     │    │
│                                 └───────────────────┘    │
│                                                          │
└──────────────────────────────────────────────────────────┘
```

### Event Types

1. **OrderCreated** - Zamówienie utworzone
2. **OrderConfirmed** - Zamówienie potwierdzone
3. **PaymentProcessed** - Płatność przetworzzona
4. **OrderShipped** - Zamówienie wysłane
5. **OrderCancelled** - Zamówienie anulowane

Event opisuje coś, co już się wydarzyło, dlatego zwykle używa czasu
przeszłego (`Created`, `Confirmed`, `Processed`). Różni się od **command**:
komenda prosi konkretny komponent o wykonanie działania i ma jednego właściciela,
a event może mieć wielu odbiorców. Event nie powinien zmuszać subskrybenta do
wywoływania kolejnego komponentu przez bezpośrednią referencję.

### Subscribers

- **EmailNotifier** - wysyła emaile
- **AnalyticsService** - zbiera statystyki
- **InventoryService** - aktualizuje magazyn
- **Logger** - loguje wszystko

---

## 🏗️ Implementacja

### Event Definitions

```csharp
public record OrderCreatedEvent(
    int OrderId,
    string Customer,
    decimal Amount,
    DateTime CreatedAt);
public record HighValueOrderEvent(int OrderId, decimal Amount);
public record OrderConfirmedEvent(int OrderId, DateTime ConfirmedAt);
public record PaymentProcessedEvent(int OrderId, decimal Amount, bool Success);
public record OrderShippedEvent(int OrderId, string TrackingNumber);
public record OrderCancelledEvent(int OrderId, string Reason);
```

Rekordy pozycyjne tworzą małe, niemutowalne kontrakty danych. Event powinien
zawierać dane potrzebne odbiorcom, ale nie powinien przenosić obiektów usług,
delegat ani referencji do infrastruktury. W większym systemie warto dodać
wersjonowanie kontraktu, identyfikator korelacji i czas utworzenia.

### Event Bus (Centralized)

```csharp
public class EventBus
{
    private readonly Dictionary<Type, List<Delegate>> handlers = new();

    public void Subscribe<T>(Action<T> handler)
    {
        ArgumentNullException.ThrowIfNull(handler);
        // Zarejestruj handler dla dokładnego typu T
    }

    public void Publish<T>(T @event)
    {
        // Opublikuj event synchronicznie do zarejestrowanych handlerów
    }
}
```

Przechowywanie `List<Delegate>` jest wygodne dydaktycznie, ale wymaga
pilnowania typów. Bus powinien mieć także sposób odsubskrybowania, np.
`Unsubscribe<T>(Action<T>)` albo `IDisposable Subscribe(...)`. W przeciwnym
razie długowieczny bus będzie utrzymywał subskrybentów i ich stan.

Warto jawnie ustalić semantykę:

- czy obsługiwany jest tylko dokładny typ eventu, czy również typy bazowe;
- czy handlery są wykonywane w kolejności rejestracji;
- co dzieje się po wyjątku jednego handlera;
- czy publikacja może być wykonywana równolegle;
- czy handler może opublikować kolejny event podczas obsługi.

### Services (Publishers)

```csharp
public class OrderService
{
    private readonly EventBus eventBus;

    public OrderService(EventBus eventBus)
        => this.eventBus = eventBus;

    public void CreateOrder(int orderId, string customer, decimal amount)
    {
        eventBus.Publish(new OrderCreatedEvent(
            orderId, customer, amount, DateTime.UtcNow));
    }
}
```

`OrderService` zna `EventBus`, ale nie zna subskrybentów. W aplikacji
produkcyjnej taką zależność można wstrzyknąć przez konstruktor, zgodnie z DI
i DIP opisanymi w [module 07](../../07-interfejsy_abstrakcje/_04_interfaces_intro/README.md).
Composition root tworzy bus, serwis i subskrybentów, a następnie rejestruje
połączenia.

### Subscribers

```csharp
public class EmailNotifier
{
    public void OnOrderCreated(OrderCreatedEvent e)
    {
        Console.WriteLine($"Sending email to {e.Customer}...");
    }
}

public class AnalyticsService
{
    public void OnOrderCreated(OrderCreatedEvent e)
    {
        Console.WriteLine($"Recording order: {e.OrderId}");
    }
}
```

Subskrybent powinien być odporny na ponowne dostarczenie tego samego eventu.
W systemach z retry handler może otrzymać `OrderCreatedEvent` więcej niż raz,
więc operacje takie jak zwiększenie licznika, rezerwacja towaru lub wysłanie
maila powinny mieć idempotencję albo deduplikować po identyfikatorze eventu.

---

## 💡 Advantages

1. **Loose Coupling** - komponenty niezależne
2. **Scalability** - łatwo dodać nowych subscriberów
3. **Testability** - łatwo mockować eventy
4. **Flexibility** - łatwo zmienić logikę biznesową

### Koszty i ryzyka

- Przepływ jest mniej widoczny niż bezpośrednie wywołanie metody; trzeba
  śledzić rejestracje i typy eventów.
- Błędy oraz kolejność handlerów stają się częścią kontraktu busa.
- Zbyt globalny event bus może zamienić się w Service Locator i ukryć
  zależności.
- Event publikowany przed zatwierdzeniem stanu może opisywać operację, która
  ostatecznie się nie udała. Przy bazie danych potrzebny jest przemyślany
  moment publikacji, np. po commit albo wzorzec outbox.
- Synchroniczny bus zwiększa czas odpowiedzi producenta, bo czeka na wszystkich
  odbiorców.

Do komunikacji między procesami potrzebny jest broker lub kolejka oraz
mechanizmy trwałości, retry, dead-letter, obserwowalności i wersjonowania.

---

## 🔗 Powiązane tematy

- [Wzorce pracy ze zdarzeniami](../_06_events_patterns/README.md) pokazują
  ograniczenia prostego, synchronicznego Event Bus.
- [Delegata czy zdarzenie?](../_07_delegates_vs_events/README.md) wyjaśnia,
  dlaczego bus jest broadcastem, a nie zwykłym callbackiem.
- DI i composition root z [modułu 07](../../07-interfejsy_abstrakcje/_04_interfaces_intro/README.md)
  pomagają składać publishera, bus i subskrybentów bez ukrywania zależności.

---

## 🔗 Referencje

- [Event-Driven Architecture](https://learn.microsoft.com/en-us/azure/architecture/guide/architecture-styles/event-driven)
- [Pub-Sub Pattern](https://learn.microsoft.com/en-us/azure/service-bus-messaging/service-bus-queues-topics-subscriptions)
- [Async/Await with Events](https://learn.microsoft.com/en-us/dotnet/csharp/asynchronous-programming/)

---

## ✨ Nowoczesne Rozszerzenia

### Reactive Extensions (Rx.NET)
```csharp
// IObservable<T> z Rx.NET - deklaracyjny event stream
IObservable<OrderCreatedEvent> orderStream = ...
orderStream.Where(e => e.Amount > 1000)
           .Select(e => new HighValueOrderEvent(e.OrderId, e.Amount))
           .Subscribe(Console.WriteLine);
```

### Async/Await
```csharp
public delegate Task AsyncOrderHandler(OrderCreatedEvent @event);
public event AsyncOrderHandler? OrderAsync;

OrderCreatedEvent orderCreatedEvent = new(1001, "Alice", 199.99m, DateTime.UtcNow);
var handlers = OrderAsync?.GetInvocationList()
    .Cast<AsyncOrderHandler>()
    .Select(handler => handler(orderCreatedEvent))
    .ToArray();

if (handlers is not null)
    await Task.WhenAll(handlers);
```

Zwykły event nie ma mechanizmu oczekiwania na `Task`. Jeśli potrzebujesz
asynchronicznego eventu, zdefiniuj politykę współbieżności i błędów - `WhenAll`
uruchamia handlery niezależnie i zwraca błąd, gdy któryś z nich się nie
powiedzie. W wielu przypadkach prostsza będzie jawna metoda
`Task PublishAsync(OrderCreatedEvent @event)`.

---

## ➡️ Koniec Modułu!

Ukończyłeś kompleksowy kurs na temat delegacji i zdarzeń w C#!
