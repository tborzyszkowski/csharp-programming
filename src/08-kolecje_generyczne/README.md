# MODUŁ 08: Typy Generyczne, Kolekcje i LINQ w C#

## 📚 Wprowadzenie

Moduł prowadzi od **generyków**, które pozwalają pisać kod dla wielu typów bez utraty bezpieczeństwa typów, przez **iterowanie i dobór kolekcji**, aż do **LINQ**, czyli składania operacji na sekwencjach danych.

### Dlaczego generyki i LINQ?

Generyk, np. `List<T>`, opisuje rodzinę typów: `List<int>` przechowuje liczby, a `List<string>` teksty. Kompilator zna typ elementu, dzięki czemu błędne przypisania wykrywa wcześniej, a użytkownik kolekcji nie musi wykonywać ręcznych rzutowań.

LINQ korzysta z abstrakcji sekwencji `IEnumerable<T>`. Operatory takie jak `Where` i `Select` opisują, **co** zrobić z danymi; wiele zapytań wykonuje się dopiero podczas iteracji. Zrozumienie enumeratorów oraz zachowania kolekcji pomaga przewidzieć koszt i moment wykonania zapytania.

## 📖 Struktura Materiałów

| # | Temat | Co poznasz | Wykorzystuje |
|---|---|---|---|
| 1 | [Metody i klasy generyczne](_01_generic_methods_classes/README.md) | Parametry typów, metody i klasy wielokrotnego użytku, wariancja `in`/`out` | Podstawy typów i interfejsów |
| 2 | [Ograniczenia typów generycznych](_02_generic_constraints/README.md) | `where`, `new()`, ograniczenia klasowe i interfejsowe, `default` i nullable | Generyki z tematu 1 |
| 3 | [`IEnumerable<T>` i `IEnumerator<T>`](_03_ienumerable_ienumerator/README.md) | Kontrakt iteracji, `foreach`, enumerator i `yield` | Generyki i interfejsy |
| 4 | [Interfejsy porównania](_04_comparison_interfaces/README.md) | Naturalny porządek, wiele strategii sortowania i równość | Ograniczenia generyczne i `IEnumerable<T>` |
| 5 | [Przegląd kolekcji](_05_collections_overview/README.md) | Dobór struktury danych do operacji i wymagań | Generyki, iteracja, porównywanie |
| 6 | [LINQ – wprowadzenie](_06_linq_introduction/README.md) | Filtrowanie, projekcja, sortowanie, grupowanie i wykonanie odroczone | `IEnumerable<T>` i kolekcje |
| 7 | [LINQ – techniki zaawansowane](_07_linq_advanced/README.md) | Agregacje, spłaszczanie, łączenie, operacje zbiorowe i wydajność | Tematy 3–6 |

### Nawigacja

| Przejdź do | Link |
|---|---|
| Temat 1 | [_01_generic_methods_classes](_01_generic_methods_classes/README.md) |
| Temat 2 | [_02_generic_constraints](_02_generic_constraints/README.md) |
| Temat 3 | [_03_ienumerable_ienumerator](_03_ienumerable_ienumerator/README.md) |
| Temat 4 | [_04_comparison_interfaces](_04_comparison_interfaces/README.md) |
| Temat 5 | [_05_collections_overview](_05_collections_overview/README.md) |
| Temat 6 | [_06_linq_introduction](_06_linq_introduction/README.md) |
| Temat 7 | [_07_linq_advanced](_07_linq_advanced/README.md) |
| Poprzedni moduł | [07-interfejsy_abstrakcje](../07-interfejsy_abstrakcje/README.md) |

### Powiązania z wcześniejszymi modułami

- Tematy 1–3 korzystają z **typów, klas i interfejsów** poznanych w
  [module 07](../07-interfejsy_abstrakcje/README.md).
- Ograniczenia `where T : IComparable<T>` i `where T : notnull` rozwijają
  zagadnienie kontraktów interfejsowych: ograniczenie informuje kompilator,
  jakie operacje wolno wykonać na `T`.
- `IComparable<T>`, `IComparer<T>` i `IEquatable<T>` to kolejne przykłady
  interfejsów, podobnie jak kontrakty omawiane w
  [module 07, temacie 4](../07-interfejsy_abstrakcje/_04_interfaces_intro/README.md).
- Dziedziczenie i polimorfizm ułatwiają zrozumienie rzutowań oraz wariancji;
  zobacz [moduł 06](../06-polimorfizm/README.md).

## 🎯 Jak Korzystać z Materiałów

### Dla Wykładowcy
Każdy temat ma własny README i katalog `code/`. Układ zadań i diagramów zależy
od tematu; sprawdź jego README, aby potwierdzić dostępne materiały.

### Dla Studenta
1. Przeczytaj **README.md** danego tematu
2. Przeanalizuj kod w folderze `code/`
3. Uruchom kod: `dotnet run` w odpowiednim katalogu
4. Przejrzyj diagramy, jeśli dany temat ma katalog `diagrams/` lub diagramy w README
5. Wykonaj zadania, jeśli dany temat ma katalog `tasks/`
6. Zwróć uwagę, czy zapytanie LINQ wykonuje się od razu, czy przy iteracji

## 🚀 Wymagania

- .NET SDK 9.0 lub nowszy
- C# 13 w projektach modułu; kolekcje expressions wymagają C# 12+
- Visual Studio Code (lub Visual Studio Community)
- C# rozszerzenie do VS Code
- Podstawowa wiedza o typach, klasach, interfejsach i dziedziczeniu w C#

## 📦 Uruchamianie Przykładów

Każdy temat ma strukturę gotową do uruchomienia z `dotnet`:

```bash
cd _01_generic_methods_classes/code
dotnet run
```

Aby uruchomić testy:

```bash
cd _01_generic_methods_classes/code
dotnet test
```

## 📚 Referencje i Źródła

### Oficjalna Dokumentacja
- [Generics in .NET](https://learn.microsoft.com/en-us/dotnet/standard/generics/)
- [LINQ Documentation](https://learn.microsoft.com/en-us/dotnet/csharp/linq/)
- [C# Language Features](https://learn.microsoft.com/en-us/dotnet/csharp/whats-new)

### Rekomendowane Artykuły
- [Understanding Generic Constraints](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/generics/constraints-on-type-parameters)
- [LINQ Performance Tips](https://devblogs.microsoft.com/dotnet/performance-improvements-in-net-5/)

### Książki
- "C# Player's Guide" – RB Whitaker (generyki i praktyka)
- "LINQ in Action" – Fabrice Marguerie

## 🎓 Ścieżka Nauki i zależności

```
Generyki (1) → ograniczenia (2) → iteracja (3)
                                  ↘ porównywanie (4) → kolekcje (5)
                                      kolekcje + IEnumerable (3, 5)
                                                 ↓
                                            LINQ (6) → LINQ zaawansowane (7)
```

Przepływ danych w LINQ warto rozumieć jako sekwencję kroków:
źródło (`IEnumerable<T>`) → operator(y) transformujące/filtrowania →
ewentualny operator końcowy, który pobiera wyniki. To wyjaśnia, dlaczego samo
zbudowanie zapytania nie zawsze oznacza, że elementy zostały już przetworzone.

## 📝 Historia Wersji

| Wersja | Data | Zmiany |
|--------|------|--------|
| 1.0 | 2026-08-30 | Inicjalna wersja materiałów dydaktycznych |

---

**Autor:** Materiały dydaktyczne dla kursu OOP w C#  
**Ostatnia aktualizacja:** 2026-08-30  
**Kompatybilność:** .NET 9.0 lub nowsze; sprawdź minimalną wersję C# dla omawianej składni
