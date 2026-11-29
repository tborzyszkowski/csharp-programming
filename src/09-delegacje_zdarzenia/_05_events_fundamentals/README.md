# Temat 5: Zdarzenia - Fundamenty

## 🎯 Cel Tematu

Nauczysz się standardowego wzorca zdarzeń w .NET i jak zdarzenia różnią się od delegacji.

Zdarzenie modeluje komunikat typu „coś się wydarzyło”, a nie polecenie
„wykonaj tę funkcję”. Publisher nie powinien zakładać, ilu subskrybentów
istnieje ani znać ich klas. Subskrybent dobrowolnie rejestruje handler i
powinien odłączyć go, gdy przestaje obserwować publishera.

---

## 📖 Co To Jest Zdarzenie?

**Zdarzenie** to wrapper wokół delegacji, który:
- Pozwala **innym** rejestrować handlery
- Zapobiega **zmianom** listy handlerów z zewnątrz
- Przestrzega .NET standardów EventHandler

Technicznie `event` używa delegaty jako magazynu handlerów, ale ogranicza
operacje dostępne przez referencję zewnętrzną. Kod spoza klasy nie może
wywołać zdarzenia, przypisać mu nowej delegaty ani wyczyścić wszystkich
subskrypcji. Tylko typ deklarujący zdarzenie (lub specjalne accessors) może
je wywołać.

### Podstawowa Składnia

```csharp
// Delegacja - tylko dla przykładu
public delegate void EventOccurred(string message);

// Zdarzenie - klucz "event"
public event EventOccurred? SomethingHappened;

// Wywoływanie
SomethingHappened?.Invoke("Something happened!");

// Rejestracja handlera (z zewnątrz klasy)
obj.SomethingHappened += handler;  // ✅ OK
obj.SomethingHappened -= handler;  // ✅ OK
obj.SomethingHappened = handler;   // ❌ BŁĄD - nie można przypisać!
```

---

## 🏛️ Standardowy .NET Wzorzec Zdarzeń

### EventArgs - Informacje o Zdarzeniu

```csharp
// EventHandler i EventHandler<TEventArgs> są predefiniowane w .NET

// EventArgs zawiera dane o zdarzeniu
public class ClickedEventArgs : EventArgs
{
    public DateTime Timestamp { get; init; }
    public int ClickCount { get; init; }
}

// Zdarzenie
public event EventHandler<ClickedEventArgs>? Clicked;

// Wywoływanie
void RaiseClickEvent(int clickCount)
{
    var args = new ClickedEventArgs
    {
        Timestamp = DateTime.Now,
        ClickCount = clickCount
    };
    
    Clicked?.Invoke(this, args);
}

// Rejestracja handlera
button.Clicked += (sender, e) =>
{
    if (e is ClickedEventArgs args)
        Console.WriteLine($"Clicked {args.ClickCount} times at {args.Timestamp}");
};
```

W standardowym wzorcu event ma nazwę w czasie teraźniejszym lub opisującą
zdarzenie, np. `Clicked`, `DataReceived`, `PropertyChanged`. Metoda, która
je wywołuje, często ma nazwę `OnClicked` i może być `protected virtual`, aby
klasa pochodna mogła zmienić sposób publikowania:

```csharp
protected virtual void OnClicked(ClickedEventArgs e)
    => Clicked?.Invoke(this, e);
```

Własne `EventArgs` powinny przenosić dane zdarzenia, a nie zależności do
subskrybenta. Dla zdarzeń o prostym payloadzie można użyć
`EventHandler<TEventArgs>`; `EventArgs.Empty` oznacza brak dodatkowych danych.

---

## 📝 Publisher-Subscriber Pattern

### Architektura

```
┌─────────────┐
│ Publisher   │  Publikuje zdarzenia
│ (emitent)   │
└─────────────┘
       ↓ event
┌─────────────┐
│   Event     │  Transport
│   Handler   │  informacji
└─────────────┘
       ↓ callback
┌─────────────┐
│ Subscriber  │  Reaguje
│ (obserwator)│
└─────────────┘
```

### Implementacja

```csharp
// Publisher
public class Button
{
    public event EventHandler? OnClick;
    
    public void Click()
    {
        OnClick?.Invoke(this, EventArgs.Empty);
    }
}

// Subscriber
public class Logger
{
    public void HandleButtonClick(object? sender, EventArgs e)
    {
        Console.WriteLine("Button was clicked at " + DateTime.Now);
    }
}

// Użycie
var button = new Button();
var logger = new Logger();

button.OnClick += logger.HandleButtonClick;  // Subscribe
button.Click();  // Publikuje zdarzenie

button.OnClick -= logger.HandleButtonClick;  // Unsubscribe
```

---

## ⚠️ Unsubscribe Trap - Memory Leaks

### Problem

```csharp
// ❌ Memory leak - nigdy się nie wypisuje!
Subscriber sub = new Subscriber();
publisher.OnEvent += sub.Handle;

// Subscriber został usunięty (garbage collected)
sub = null;

// ALE: publisher nadal ma referencję w liście handlerów!
// sub nigdy się nie wyczyści z pamięci
```

### Rozwiązanie

```csharp
// ✅ Prawidłowe - zapisz referencję
Subscriber sub = new Subscriber();
publisher.OnEvent += sub.Handle;

// Później - odpis
publisher.OnEvent -= sub.Handle;
sub = null;  // Teraz może być garbage collected
```

Problem występuje wtedy, gdy publisher żyje dłużej niż subscriber, np. globalny
serwis, timer albo singleton obserwowany przez krótkotrwały komponent UI.
Publisher przechowuje delegatę, a delegata przechowuje obiekt docelowy metody
instancji. Samo ustawienie lokalnej zmiennej na `null` nie wystarczy.

---

## 🎬 Praktyczne Przykłady

### Przykład 1: Form Events

```csharp
public class Form
{
    public event EventHandler? OnLoad;
    public event EventHandler? OnClose;
    
    public void Load()
    {
        Console.WriteLine("Form loading...");
        OnLoad?.Invoke(this, EventArgs.Empty);
    }
    
    public void Close()
    {
        Console.WriteLine("Form closing...");
        OnClose?.Invoke(this, EventArgs.Empty);
    }
}

// Użycie
var form = new Form();
form.OnLoad += (s, e) => Console.WriteLine("  ✓ Form loaded!");
form.OnClose += (s, e) => Console.WriteLine("  ✓ Form closed!");

form.Load();
form.Close();
```

### Przykład 2: Custom EventArgs

```csharp
public class DataReceivedEventArgs : EventArgs
{
    public string Data { get; set; }
    public DateTime ReceivedAt { get; set; }
}

public class NetworkClient
{
    public event EventHandler<DataReceivedEventArgs>? OnDataReceived;
    
    public void SimulateDataReceival(string data)
    {
        var args = new DataReceivedEventArgs
        {
            Data = data,
            ReceivedAt = DateTime.Now
        };
        
        OnDataReceived?.Invoke(this, args);
    }
}

// Użycie
var client = new NetworkClient();
client.OnDataReceived += (s, e) => 
    Console.WriteLine($"Received: {e.Data} at {e.ReceivedAt}");

client.SimulateDataReceival("Hello");
```

Handlery są wywoływane synchronicznie w wątku, który wywołał
`SimulateDataReceival`. Jeśli handler wykona długą pracę, opóźni publishera.
Dla pracy asynchronicznej trzeba jawnie zaprojektować kontrakt
`Func<Task>`/metodę zwracającą `Task`; zwykły `event EventHandler` nie czeka na
`async void` handler i utrudnia obsługę jego wyjątków.

---

## 📊 Zdarzenia vs Delegacje

| Aspekt | Delegacja | Zdarzenie |
|--------|-----------|----------|
| **Przypisanie** | `delegate_var = ...` | `event_var += ...` |
| **Bezpieczeństwo** | Brak ochrony | Ochrona przed zmianami |
| **Użycie** | Callback, transformation | Pub-Sub, notifications |
| **Wielokrotne subscribe** | Multicast | Event += |
| **Reset z poza klasy** | Możliwe | Niemożliwe |

Delegata może być publicznym callbackiem jednokierunkowej operacji, gdzie
wywołujący przekazuje zachowanie i zwykle oczekuje zakończenia lub wyniku.
Zdarzenie jest lepsze dla broadcastu: publisher zachowuje kontrolę nad
wywołaniem, a wielu niezależnych obserwatorów może się podłączyć. Szczegółowe
kryteria wyboru są w [temacie 7](../_07_delegates_vs_events/README.md).

---

## 🔗 Referencje

- [Events - Microsoft Docs](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/events/)
- [EventHandler Pattern](https://learn.microsoft.com/en-us/dotnet/fundamentals/events/how-to-subscribe-to-and-unsubscribe-from-events)

---

## 🔗 Powiązane tematy

- [Definicja delegat](../_02_delegates_definition/README.md) wyjaśnia
  multicast i `Invoke`, które są mechanizmem technicznym pod `event`.
- [Wzorce pracy ze zdarzeniami](../_06_events_patterns/README.md) rozwijają
  odsubskrybowanie, Event Bus i asynchroniczne handlery.
- [Delegata czy zdarzenie?](../_07_delegates_vs_events/README.md) pomaga dobrać
  publiczny kontrakt API.

---

## ➡️ Następny Krok

Temat 6: **Wzorce Pracy ze Zdarzeniami** - praktyka zaawansowana
