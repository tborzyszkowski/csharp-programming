# Temat 2: Breakfast - Sequential vs Concurrent 🍳

## Wprowadzenie

Klasyczny przykład: przygotowanie śniadania sekwencyjnie vs współbieżnie.
Pokazuje różnicę między czekaniem na każdy krok a rozpoczęciem niezależnych
operacji przed oczekiwaniem na ich zakończenie.

---

## 📖 Scenariusz

**Przygotowanie Śniadania:**
1. Ugotuj jajka (3000ms)
2. Upiecz chleb (2000ms)
3. Zrób kawę (1500ms)
4. Pokrój bekon (1000ms)

### Sekwencyjnie
```
Jajka [====3000ms====]
  └─ Chleb [==2000ms==]
       └─ Kawa [=1500ms=]
            └─ Bekon [1000ms]
            
RAZEM: 7500ms ⏱️
```

### Współbieżnie
```
Jajka [====3000ms====]
Chleb [==2000ms==]
Kawa  [=1500ms=]
Bekon [1000ms]

RAZEM: około 3000ms ⏱️ (najdłuższa operacja)
```

To przyspieszenie wynika z niezależności kroków i z tego, że przykładowe
operacje są I/O-like (`Task.Delay`). Nie oznacza, że cztery fragmenty CPU
wykonują się na jednym wątku jednocześnie. Jeśli przygotowanie chleba wymaga
wyniku jajek, te dwa kroki nadal muszą pozostać sekwencyjne.

---

## 💻 Implementacja

### Sekwencyjnie (❌ Nieefektywnie)

```csharp
public async Task<string> PrepareBreakfastSequentialAsync()
{
    var eggs = await CookEggsAsync(3000);      // czeka 3s
    var bread = await ToastBreadAsync(2000);   // czeka 2s
    var coffee = await BrewCoffeeAsync(1500);  // czeka 1.5s
    var bacon = await CookBaconAsync(1000);    // czeka 1s
    
    return $"Breakfast: {eggs}, {bread}, {coffee}, {bacon}";
    // RAZEM: 7500ms ❌
}
```

### Asynchronicznie (✅ Efektywnie)

```csharp
public async Task<string> PrepareBreakfastConcurrentAsync()
{
    // Rozpocznij wszystkie niezależne operacje przed pierwszym await
    var eggsTask = CookEggsAsync(3000);
    var breadTask = ToastBreadAsync(2000);
    var coffeeTask = BrewCoffeeAsync(1500);
    var baconTask = CookBaconAsync(1000);
    
    // Czekaj na wszystkie i odbierz wyniki w stabilnej kolejności
    var results = await Task.WhenAll(eggsTask, breadTask, coffeeTask, baconTask);
    
    return $"Breakfast: {string.Join(", ", results)}";
    // RAZEM: około 3000ms ✅
}
```

Po `await Task.WhenAll(...)` odczyt `.Result` nie blokuje już w tym przykładzie,
ale zwrócona tablica jest czytelniejsza i nie propaguje błędu przez blokujący
akcesor. Przed `WhenAll` nie używaj `.Result` - wtedy łatwo nieumyślnie
zablokować wątek.

---

## 🎯 Kluczowe Intuicje

**Sekwencyjnie (Sequential):**
- Każdy krok czeka na poprzedni
- Brakuje paralelizmu
- Całkowity czas = suma wszystkich czasów

**Asynchronicznie (Concurrent):**
- Wszystkie kroki uruchamiają się natychmiast
- Mogą robić postęp współbieżnie bez zajmowania osobnego wątku podczas I/O
- Całkowity czas = max(czasy operacji)

`Task.WhenAll` nie ogranicza liczby rozpoczętych operacji. Dla tysięcy
żądań dodaj limit współbieżności (`SemaphoreSlim`, bounded Channel albo
klient z własnym limitem), aby nie przeciążyć sieci, serwera i puli połączeń.

---

## 🔗 Referencje

- [Async/Await Best Practices](https://docs.microsoft.com/en-us/archive/msdn-magazine/2013/march/async-await-best-practices-in-asynchronous-programming)
- [Task.WhenAll](https://learn.microsoft.com/en-us/dotnet/api/system.threading.tasks.task.whenall)
