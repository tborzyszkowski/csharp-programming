# Refleksja i Atrybuty w C#

## 📚 Wprowadzenie

Moduł kompleksowo omawia **refleksję (reflection)** i **atrybuty (attributes)** – mechanizmy introspekcji i metaprogramowania w C#, pozwalające na dynamiczne odkrywanie i modyfikowanie zachowania programu w czasie działania (runtime).

Od podstaw refleksji, przez tworzenie własnych atrybutów, aż po zaawansowane techniki takie jak Expression Trees i systemy pluginów.

### Najważniejszy model mentalny

- **Refleksja** odczytuje metadane assembly i może wywoływać członków, ale
  zwykle robi to bez gwarancji kompilatora i z dodatkowym kosztem.
- **Atrybut** jest deklaratywną metadanymi. Sam atrybut niczego nie wykonuje;
  dopiero kod, który go odczyta, nadaje mu znaczenie.
- **`dynamic`** opóźnia sprawdzanie wywołania do runtime i może skończyć się
  `RuntimeBinderException`.
- **Expression tree** opisuje kod jako dane, które można analizować lub
  kompilować; nie jest tym samym co zwykły delegat.
- **Source generator** wykonuje pracę podczas kompilacji, a nie podczas
  refleksji w runtime. To często lepsza droga dla AOT, trimmingu i hot pathów.

Refleksja jest szczególnie przydatna na granicach systemu (pluginy, ORM,
serializatory, test runner), ale w kodzie domenowym preferuj jawne interfejsy,
delegaty i typowane API.

---

## 📋 Tematy (10 wykładów)

| # | Temat | Opis |
|---|-------|------|
| 1 | [Refleksja – Wprowadzenie i Historia](_01_reflection_intro/README.md) | System.Reflection, typeof, GetType, workflow refleksji |
| 2 | [Badanie Typów – Type Inspection](_02_type_inspection/README.md) | GetProperties, GetMethods, GetFields, MemberInfo, BindingFlags |
| 3 | [System.Activator](_03_system_activator/README.md) | Dynamiczne tworzenie instancji, CreateInstance, factory patterns |
| 4 | [Własne Atrybuty – Custom Attributes (Część 1)](_04_custom_attributes/README.md) | AttributeUsage, AttributeTargets, walidacja |
| 5 | [Zaawansowane Atrybuty – Custom Attributes (Część 2)](_05_advanced_attributes/README.md) | Hierarchie, kompozycja, warunkowość, złożone wzorce |
| 6 | [Czytanie Atrybutów](_06_reading_attributes/README.md) | GetCustomAttribute(s), sprawdzanie istnienia, ekstrakcja metadanych |
| 7 | [Wbudowane Atrybuty .NET](_07_builtin_attributes/README.md) | [Obsolete], [Serializable], [Conditional], [Flags], DataAnnotations |
| 8 | [Plugin System](_08_plugin_system/README.md) | Assembly.LoadFrom/LoadFile, dynamiczne ładowanie DLL, bezpieczeństwo |
| 9 | [Expression Trees & Dynamic](_09_expression_trees_dynamic/README.md) | Expression\<T\>, słowo kluczowe dynamic, wydajność vs refleksja |
| 10 | [Performance & Best Practices](_10_performance_best_practices/README.md) | Benchmarking, cache'owanie, Source Generators vs refleksja, AOT |

### Nawigacja

| Temat | Link |
|---|---|
| 1 | [_01_reflection_intro](_01_reflection_intro/README.md) |
| 2 | [_02_type_inspection](_02_type_inspection/README.md) |
| 3 | [_03_system_activator](_03_system_activator/README.md) |
| 4 | [_04_custom_attributes](_04_custom_attributes/README.md) |
| 5 | [_05_advanced_attributes](_05_advanced_attributes/README.md) |
| 6 | [_06_reading_attributes](_06_reading_attributes/README.md) |
| 7 | [_07_builtin_attributes](_07_builtin_attributes/README.md) |
| 8 | [_08_plugin_system](_08_plugin_system/README.md) |
| 9 | [_09_expression_trees_dynamic](_09_expression_trees_dynamic/README.md) |
| 10 | [_10_performance_best_practices](_10_performance_best_practices/README.md) |
| Poprzedni moduł | [12-serializacja](../12-serializacja/README.md) |

---

## 🎯 Topologia Nauki

```
Temat 1: Refleksja – Wprowadzenie (fundament)
    ↓
Temat 2: Badanie Typów (odkrywanie struktury)
    ↓
Temat 3: System.Activator (dynamiczne tworzenie)
    ↓
Temat 4: Własne Atrybuty – cz. 1 (podstawy)
    ↓
Temat 5: Zaawansowane Atrybuty – cz. 2
    ↓
Temat 6: Czytanie Atrybutów
    ↓
Temat 7: Wbudowane Atrybuty .NET
    ↓
Temat 8: Plugin System (praktyczne zastosowanie)
    ↓
Temat 9: Expression Trees & Dynamic (zaawansowane)
    ↓
Temat 10: Performance & Best Practices (podsumowanie)
```

---

## 🚀 Wymagania

- .NET SDK 9.0 lub nowszy
- Visual Studio Code (lub Visual Studio Community)
- Znajomość interfejsów i abstrakcji (Moduł 7)

## 📦 Uruchamianie Przykładów

```bash
cd _01_reflection_intro/code
dotnet run
dotnet test
```

Każdy temat zawiera `README.md`, `code/` (Program.cs + testy), `diagrams/` (Mermaid) i `tasks/` (ćwiczenia z rozwiązaniami).

## ⚠️ Granice bezpieczeństwa

Nie traktuj refleksji jako mechanizmu autoryzacji. Atrybut
`[RequiresPermission]` może opisać wymaganie, ale dopiero kod wykonujący
sprawdzenie uprawnień jest zabezpieczeniem. Nie ładuj assembly ani typów na
podstawie dowolnych nazw z żądania użytkownika. Pluginy powinny mieć
whitelistę, stabilny kontrakt i - jeśli pochodzą z zewnątrz - izolację procesu.

## 🔗 Powiązania

- [Moduł 07](../07-interfejsy_abstrakcje/README.md) - interfejsy, DI i kontrakty
  używane w pluginach zamiast `dynamic` w kodzie domenowym.
- [Moduł 08](../08-kolecje_generyczne/README.md) - kolekcje i LINQ używane
  przy filtrowaniu typów, członków i atrybutów.
- [Moduł 12](../12-serializacja/README.md) - refleksja w serializatorach,
  source generation i problemy AOT/trimming.
