# MODUŁ 09: Delegaty i zdarzenia w C#

## 📚 Wprowadzenie

Moduł omawia dwa powiązane, ale różne mechanizmy. **Delegata** jest typem
opisującym sygnaturę metody i pozwala przekazać zachowanie jako wartość.
**Zdarzenie** wykorzystuje delegatę do powiadamiania subskrybentów, ale
ogranicza dostęp: tylko jego właściciel może je wywołać, a zewnętrzny kod
może subskrybować lub anulować subskrypcję.

| Potrzeba | Mechanizm | Kto decyduje o wywołaniu? |
|---|---|---|
| Przekazać callback, filtr lub strategię | Delegata, np. `Action<T>` albo `Func<T, TResult>` | Kod przyjmujący delegatę |
| Powiadomić obserwatorów o zdarzeniu | `event` | Publisher, czyli właściciel zdarzenia |
| Wykonać operację i odebrać wynik lub błąd | Zwykła metoda albo `Task` | Kod wywołujący operację |

Delegata jest zarządzanym przez CLR obiektem, a nie surowym wskaźnikiem
funkcji. Może wskazywać metodę statyczną lub instancji, a delegata multicast
może przechowywać wiele metod.

## 📖 Struktura materiałów

| # | Temat | Co poznasz | Wykorzystuje |
|---|---|---|---|
| 1 | [Delegaty: idea i motywacja](_01_delegates_idea_motivation/README.md) | Przekazywanie zachowania, późne wiązanie i bezpieczeństwo typów | Metody, klasy i interfejsy |
| 2 | [Definiowanie delegat](_02_delegates_definition/README.md) | Deklaracja, wywoływanie, multicast i wariancja | Temat 1 |
| 3 | [Predefiniowane delegaty generyczne](_03_predefined_generic_delegates/README.md) | `Action<T>`, `Func<T, TResult>` i `Predicate<T>` | Tematy 1–2, generyki |
| 4 | [Wyrażenia lambda i metody anonimowe](_04_lambda_anonymous/README.md) | Lambdy, domknięcia i funkcje przekazywane jako wartości | Tematy 2–3 |
| 5 | [Zdarzenia: podstawy](_05_events_fundamentals/README.md) | Publisher-subscriber, `EventHandler<TEventArgs>` i cykl życia subskrypcji | Delegaty z tematów 1–2 |
| 6 | [Wzorce pracy ze zdarzeniami](_06_events_patterns/README.md) | Praktyczne wzorce, Event Bus i zarządzanie subskrypcjami | Temat 5 |
| 7 | [Delegata czy zdarzenie?](_07_delegates_vs_events/README.md) | Dobór mechanizmu do odpowiedzialności API | Tematy 1–6 |
| 8 | [Architektura sterowana zdarzeniami](_08_event_driven_architecture/README.md) | Przykład systemu zamówień z synchronicznym, lokalnym Event Bus | Tematy 3–6 |

### Nawigacja

| Przejdź do | Link |
|---|---|
| Temat 1 | [_01_delegates_idea_motivation](_01_delegates_idea_motivation/README.md) |
| Temat 2 | [_02_delegates_definition](_02_delegates_definition/README.md) |
| Temat 3 | [_03_predefined_generic_delegates](_03_predefined_generic_delegates/README.md) |
| Temat 4 | [_04_lambda_anonymous](_04_lambda_anonymous/README.md) |
| Temat 5 | [_05_events_fundamentals](_05_events_fundamentals/README.md) |
| Temat 6 | [_06_events_patterns](_06_events_patterns/README.md) |
| Temat 7 | [_07_delegates_vs_events](_07_delegates_vs_events/README.md) |
| Temat 8 | [_08_event_driven_architecture](_08_event_driven_architecture/README.md) |
| Poprzedni moduł | [08-kolecje_generyczne](../08-kolecje_generyczne/README.md) |
| Następny moduł | [10-przeciazenie_operatorow](../10-przeciazenie_operatorow/README.md) |

## 🔗 Powiązania z wcześniejszymi modułami

- Polimorfizm z [modułu 06](../06-polimorfizm/README.md) i interfejsy z
  [modułu 07](../07-interfejsy_abstrakcje/README.md) pomagają zrozumieć, kiedy
  przekazać pojedyncze zachowanie delegatą, a kiedy wybrać większy kontrakt
  opisany interfejsem.
- Generyki z [modułu 08](../08-kolecje_generyczne/README.md) są podstawą
  `Action<T>` i `Func<T, TResult>`. Delegaty te są szeroko używane w LINQ.
- Zwykłe zdarzenie nie staje się asynchroniczne, gdy handler jest oznaczony
  `async`. Powiązane zagadnienia `Task` i `async`/`await` omawia
  [moduł 11](../11-async/README.md).

## 🎯 Jak korzystać z materiałów

### Dla studentów

1. Przeczytaj README danego tematu.
2. Przejrzyj kod w jego katalogu `code/` i uruchom go poleceniem `dotnet run`.
3. Przeanalizuj diagramy, jeśli temat ma katalog `diagrams/`.
4. Wykonaj ćwiczenia z `tasks/EXERCISES.md`.
5. Eksperymentuj z kodem, zwłaszcza z dodawaniem i usuwaniem handlerów.

### Dla prowadzących

Każdy temat zawiera README, projekt demonstracyjny w `code/` i ćwiczenia.
Diagramy znajdują się w katalogach `diagrams/` tam, gdzie uzupełniają temat.
Przykłady można uruchamiać podczas omawiania materiału.

## 🚀 Wymagania i uruchamianie

- .NET SDK 9.0 lub nowszy
- C# 13 w projektach modułu
- Visual Studio, Visual Studio Code z rozszerzeniem C# lub Rider
- Podstawowa znajomość metod, klas i typów w C#

Każdy temat ma osobny projekt demonstracyjny. Z katalogu głównego repozytorium
uruchom wybrany przykład, np.:

```bash
cd src/09-delegacje_zdarzenia/_01_delegates_idea_motivation/code
dotnet run
```

Zmień ścieżkę na katalog `code` wybranego tematu, aby uruchomić inny przykład.

## 📊 Ścieżka nauki

1. **Tematy 1–4 — przekazywanie zachowania:** od idei delegat przez ich
   deklarację i gotowe typy do składni lambda.
2. **Tematy 5–6 — powiadamianie o zdarzeniach:** podstawy publisher-subscriber
   oraz praktyczne wzorce i cykl życia subskrypcji.
3. **Temat 7 — wybór mechanizmu:** dopasowanie delegaty lub zdarzenia do
   odpowiedzialności API.
4. **Temat 8 — zastosowanie:** synchroniczny Event Bus działający w jednym
   procesie. To przykład dydaktyczny, nie rozproszony broker: nie zapewnia
   trwałości, ponawiania dostarczenia ani komunikacji między procesami.

## 📚 Referencje

- [Delegaty w C# — Microsoft Learn](https://learn.microsoft.com/pl-pl/dotnet/csharp/fundamentals/types/delegates)
- [Zdarzenia w C# — Microsoft Learn](https://learn.microsoft.com/pl-pl/dotnet/csharp/fundamentals/events/)
- [Subskrybowanie i anulowanie subskrypcji zdarzeń — Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/fundamentals/events/how-to-subscribe-to-and-unsubscribe-from-events)
- [Bezpieczeństwo typów i wariancja w delegatach — Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/functional/delegates-type-safety)

---

**Następnie:** przejdź do [modułu 10: Przeciążanie operatorów](../10-przeciazenie_operatorow/README.md).
