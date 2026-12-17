# Temat 6: Wzorce Pracy ze Zdarzeniami

## 🎯 Cel Tematu

Praktyczne wzorce i best practices pracy ze zdarzeniami.

Zwykłe zdarzenie dobrze działa, gdy publisher i subskrybenci są blisko siebie.
Event Bus dodaje pośrednika, który kieruje komunikaty według typu; weak event
zmienia sposób przechowywania subskrybentów; asynchroniczny event definiuje,
jak czekać na zakończenie handlerów. Każdy z tych wzorców rozwiązuje inny
problem i zwiększa złożoność - nie należy stosować ich automatycznie.

---

## 📖 Zaawansowane Wzorce

W tym rozdziale **wzorzec** oznacza powtarzalny sposób organizowania
komunikacji między częściami programu. Nie jest to gotowa klasa ani funkcja
języka, lecz pomysł, który można zaimplementować na wiele sposobów.

W każdym wzorcu występują podobne role:

- **publisher (emitent)** - informuje, że coś się wydarzyło;
- **subscriber (subskrybent)** - chce otrzymać tę informację;
- **handler** - zachowanie uruchamiane po otrzymaniu informacji;
- **komunikat** - dane opisujące zdarzenie, np. „użytkownik się zarejestrował”.

Różnica między wzorcami polega na tym, co dzieje się pomiędzy emitentem
i subskrybentem:

| Wzorzec | Główne pytanie, na które odpowiada |
|---|---|
| Event Bus / Aggregator | Jak rozłączyć emitentów i odbiorców, gdy jest ich wielu? |
| Weak Events | Jak nie przedłużać życia subskrybenta tylko dlatego, że jest zapisany? |
| Async Events | Jak poinformować emitenta, że handlery zakończyły pracę? |

### Wzorzec 1: Event Bus / Aggregator

#### Idea, niezależna od języka

Bez pośrednika emitent musi udostępnić konkretne zdarzenie, a subskrybent musi
znać emitenta:

```text
Emitent A ──zdarzenie──> Subskrybent X
                      └─> Subskrybent Y
```

Przy większej aplikacji takie połączenia tworzą gęstą sieć zależności. **Event
Bus** (magistrala zdarzeń) jest wspólnym kanałem, do którego emitent wysyła
komunikat, a subskrybenci zapisują się na interesujący ich rodzaj komunikatu:

```text
Emitent A ──publikuje komunikat──> Event Bus ──> Subskrybent X
                                             └─> Subskrybent Y
```

Emitent nie musi znać odbiorców, a odbiorcy nie muszą znać emitenta. Znają
jedynie bus oraz format komunikatu. Przykładowo moduł rejestracji publikuje
`UserSignedUp`, a moduły powiadomień, statystyk i audytu mogą niezależnie
zareagować na ten sam komunikat.

Nazwy **Event Bus** i **Event Aggregator** są blisko spokrewnione, ale
podkreślają różne akcenty. Bus skupia się na dostarczeniu komunikatu do
odbiorców, a aggregator na zebraniu wielu źródeł w jednym punkcie. W prostych,
pamięciowych implementacjach, takich jak poniższa, role te często się łączą.

Przepływ wygląda następująco:

1. subskrybent rejestruje handler dla określonego rodzaju komunikatu;
2. emitent publikuje komunikat;
3. bus wyszukuje handlery przypisane do tego rodzaju;
4. bus uruchamia znalezione handlery.

Ten wzorzec pomaga ograniczyć zależności, ale ukrywa przepływ sterowania.
Trudniej od razu zobaczyć, kto reaguje na komunikat, w jakiej kolejności
wykonywane są handlery i kto odpowiada za błędy. Dlatego bus jest dobrym
wyborem dla niezależnych powiadomień, ale nie zastępuje jawnego wywołania
metody, gdy kod musi znać wynik, kolejność albo błąd operacji.

#### Przykładowa implementacja w C#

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

W tym przykładzie:

- `Subscribe<T>` zapisuje handler dla typu komunikatu `T`;
- `Publish<T>` wysyła komunikat do handlerów tego samego typu;
- słownik jest szczegółem implementacji - w innym języku bus może używać
  nazw tematów, identyfikatorów albo innego mechanizmu routingu.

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

### Wzorzec 2: Weak Events (słabe zdarzenia)

#### Idea, niezależna od języka

Zwykła subskrypcja często tworzy silne powiązanie:

```text
Publisher ──silna referencja──> handler ──> Subscriber
```

Jeżeli publisher żyje długo, na przykład przez cały czas działania aplikacji,
może przez przypadek utrzymywać przy życiu krótkotrwałego subskrybenta, np.
zamknięty ekran. Subskrybent nie może zostać zwolniony, mimo że reszta
programu nie ma już do niego dostępu.

**Weak event** przechowuje informację o subskrypcji bez przejmowania własności
subskrybenta:

```text
Publisher ──słaba referencja──> Subscriber
```

„Słaba” oznacza, że sam wpis na liście obserwatorów nie wystarcza, aby
utrzymać obiekt w pamięci. Gdy obiekt zniknie z innych powodów, wpis można
usunąć i przestać wysyłać do niego zdarzenia.

To rozwiązanie ma ważną konsekwencję: subskrybent może zniknąć zanim nadejdzie
zdarzenie. Weak event nie jest więc kolejką ani gwarancją dostarczenia. Używa
się go wtedy, gdy publisher żyje dłużej od obserwatorów, a pominięcie
pojedynczego powiadomienia jest akceptowalne. Jeżeli każde zdarzenie ma być
obsłużone, lepsze jest jawne `unsubscribe` (`-=`) albo osobny mechanizm
kolejkowania.

#### Przykładowa implementacja w C#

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

### Wzorzec 3: Async Events (zdarzenia asynchroniczne)

#### Idea, niezależna od języka

Handler może potrzebować czasu na odczyt pliku, zapytanie sieciowe albo zapis
w bazie. Przy zwykłym, synchronicznym zdarzeniu publisher wywołuje handler
bez wartości oznaczającej „praca jeszcze trwa”. Jeśli handler uruchomi pracę
asynchroniczną i od razu wróci, publisher może uznać operację za zakończoną,
chociaż odbiorcy nadal pracują.

Wzorzec asynchronicznego zdarzenia rozszerza kontrakt handlera o obietnicę
zakończenia (w C# jest nią `Task`):

```text
Publisher publikuje
        ↓
Handlery rozpoczynają pracę
        ↓
Publisher czeka na zakończenie wszystkich (lub ustaloną regułę)
        ↓
Sukces, błąd albo anulowanie jest widoczne dla wywołującego
```

To nie jest „magicznie asynchroniczne `event`”. Trzeba jawnie ustalić, czy
publisher czeka na wszystkie handlery, uruchamia je jeden po drugim, czy
traktuje je jako powiadomienie typu fire-and-forget. Trzeba też zdefiniować
obsługę wyjątków i anulowania. Wzorzec pasuje wtedy, gdy zakończenie reakcji
subskrybentów jest częścią kontraktu operacji. Dla zwykłego powiadomienia,
którego wynik nie interesuje publishera, może być niepotrzebnie złożony.

#### Przykładowa implementacja w C#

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
