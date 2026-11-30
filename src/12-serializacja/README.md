# 12. Serializacja w C# 📦

**Wersja:** 1.0  
**.NET:** 9.0+  
**C#:** 13 (latest)

---

## 📌 Przegląd Modułu

Kompleksowy kurs serializacji danych w C# obejmujący:
- Fundamentalne pojęcia (object graphs, algorytmy drzew rozpinających)
- Historyczne i współczesne podejścia (.NET 1.0 do .NET 9.0)
- Praktyczne implementacje (XML, Binary, JSON, Protocol Buffers)
- Zaawansowane scenariusze (circular references, versioning, security)
- Performance i best practices

### Najważniejszy model mentalny

Serializacja nie jest „zapisem obiektu 1:1”. Jest mapowaniem **grafu obiektów**
na kontrakt danych: format, nazwy pól, typy, wartości domyślne, identyfikatory
referencji i reguły wersjonowania. Deserializacja tworzy nowy graf na podstawie
tego kontraktu - nie przywraca automatycznie wszystkich szczegółów procesu,
stanu runtime, locków, uchwytów plików ani zależności DI.

Przed wyborem formatu odpowiedz:

1. Czy dane mają być czytelne dla człowieka?
2. Czy odbiorcą jest inny język/platforma?
3. Czy potrzebujesz kompatybilności wstecz/naprzód?
4. Czy dane są niezaufane?
5. Czy ważniejszy jest rozmiar, latency, throughput czy łatwość debugowania?

---

## 🎯 10 Tematów Nauki

| # | Temat | Focus | Czas |
|---|-------|-------|------|
| 1️⃣ | **Serialization Concepts** | Object graph, tree traversal, why serialize | 50 min |
| 2️⃣ | **History & Evolution** | .NET 1.0 → 9.0, changing approaches | 40 min |
| 3️⃣ | **XML Serialization** | XmlSerializer, attributes, options | 50 min |
| 4️⃣ | **Binary Serialization** | BinaryFormatter (legacy), events, attributes | 45 min |
| 5️⃣ | **JSON Serialization (Modern)** | System.Text.Json, JsonSerializer, options | 50 min |
| 6️⃣ | **Custom Serialization** | ISerializable, custom implementations | 45 min |
| 7️⃣ | **Circular References** | Deep/shallow copy, graph traversal, cycles | 40 min |
| 8️⃣ | **Advanced Patterns** | Events, versioning, compatibility, streaming | 50 min |
| 9️⃣ | **Protocol Buffers & gRPC** | Modern format, performance, schema | 50 min |
| 🔟 | **Performance & Security** | Benchmarking, security concerns, best practices | 50 min |

**Razem: ~470 minut (~8 godzin nauki)**

| Temat | README |
|---|---|
| 1 | [_01_serialization_concepts](_01_serialization_concepts/README.md) |
| 2 | [_02_serialization_history](_02_serialization_history/README.md) |
| 3 | [_03_xml_serialization](_03_xml_serialization/README.md) |
| 4 | [_04_binary_serialization](_04_binary_serialization/README.md) |
| 5 | [_05_json_serialization](_05_json_serialization/README.md) |
| 6 | [_06_custom_serialization](_06_custom_serialization/README.md) |
| 7 | [_07_circular_references](_07_circular_references/README.md) |
| 8 | [_08_advanced_features](_08_advanced_features/README.md) |
| 9 | [_09_protocol_buffers](_09_protocol_buffers/README.md) |
| 10 | [_10_performance_security](_10_performance_security/README.md) |

### Powiązania z wcześniejszymi modułami

- [Moduł 07](../07-interfejsy_abstrakcje/README.md) dostarcza podstaw klas,
  interfejsów, właściwości i rzutowania.
- [Moduł 08](../08-kolecje_generyczne/README.md) jest potrzebny do rozumienia
  kolekcji, grafów i LINQ używanych w payloadach.
- [Moduł 11](../11-async/README.md) pokazuje asynchroniczne I/O i streaming,
  które są używane przy dużych plikach i komunikacji sieciowej.

### Nawigacja

| Przejdź do | Link |
|---|---|
| Temat 1 | [_01_serialization_concepts](_01_serialization_concepts/README.md) |
| Temat 2 | [_02_serialization_history](_02_serialization_history/README.md) |
| Temat 3 | [_03_xml_serialization](_03_xml_serialization/README.md) |
| Temat 4 | [_04_binary_serialization](_04_binary_serialization/README.md) |
| Temat 5 | [_05_json_serialization](_05_json_serialization/README.md) |
| Temat 6 | [_06_custom_serialization](_06_custom_serialization/README.md) |
| Temat 7 | [_07_circular_references](_07_circular_references/README.md) |
| Temat 8 | [_08_advanced_features](_08_advanced_features/README.md) |
| Temat 9 | [_09_protocol_buffers](_09_protocol_buffers/README.md) |
| Temat 10 | [_10_performance_security](_10_performance_security/README.md) |
| Poprzedni moduł | [11-async](../11-async/README.md) |

---

## 🗺️ Ścieżka Nauki

```
Temat 1: Core Concepts
    ↓
Temat 2: Historical Context
    ↓
    ┌───────────────────────────────────┐
    ↓                                   ↓
Temat 3: XML          Temat 4: Binary
    │                     │
    └────────┬────────────┘
             ↓
         Temat 5: JSON
             ↓
         Temat 6: Custom
             ↓
    ┌────────┴─────────┐
    ↓                  ↓
Temat 7: Graphs   Temat 8: Advanced
    │                 │
    └────────┬────────┘
             ↓
         Temat 9: Protocol Buffers
             ↓
         Temat 10: Performance & Security
             ↓
    ✓ MASTER Serialization
```

---

## 📚 Wymagania Wstępne

- ✅ [Klasy (01-klasy)](../01-klasy)
- ✅ [Właściwości (03-wlasciwosci)](../03-wlasciwosci)
- ✅ [Interfejsy (07-interfejsy_abstrakcje)](../07-interfejsy_abstrakcje)
- ✅ [Async/Await (11-async)](../11-async) - dla streaming
- ✅ LINQ, LINQ to XML
- ✅ Reflection basics

---

## 🚀 Szybki Start

### 1️⃣ Struktura

```bash
cd src/12-serializacja
```

### 2️⃣ Wybierz Temat

```bash
# Temat 1: Concepts
cd _01_serialization_concepts
cat README.md
dotnet run --project code/Program.csproj
```

### 3️⃣ Czytaj, Uruchamiaj, Praktykuj

- 📖 Przeczytaj README + diagramy
- ▶️ Uruchom `dotnet run`
- 📝 Analizuj kod i output
- 💪 Rozwiąż ćwiczenia

---

## 🔑 Kluczowe Koncepty

### Co To Jest Serializacja?

Proces konwersji **obiektu w pamięci** na **sekwencję bajtów** (stream) do:
- Przechowywania w pliku
- Przesłania przez sieć
- Współdzielenia między procesami

```csharp
// Obiekt w pamięci
var person = new Person { Name = "Alice", Age = 30 };

// Serializacja
byte[] data = Serialize(person);

// Przechowywanie/przesłanie/etc
File.WriteAllBytes("person.dat", data);

// Deserializacja
var restored = Deserialize<Person>(data);
```

W praktyce serializator musi podjąć decyzje dotyczące konstruktorów,
właściwości, pól, wartości `null`, polimorfizmu i referencji. Dwa różne
serializatory mogą otrzymać ten sam obiekt, ale wygenerować niekompatybilne
formaty. Dlatego format zapisany na dysku lub wysłany przez sieć jest
kontraktem, który trzeba wersjonować.

### Object Graph

**Graf obiektów** - struktura pamięci z wszystkimi referencjami:

```
Person
├── string Name
├── int Age
└── Address (reference)
    ├── string Street
    ├── string City
    └── Country (reference)
        ├── string Code
        └── string Name
```

**Algorytm:** implementacja może używać DFS, BFS lub własnego mechanizmu
identyfikatorów referencji. Sam wybór DFS/BFS nie rozwiązuje cykli - potrzebny
jest zbiór odwiedzonych obiektów albo tabela `object -> id`.

---

## 📊 Podsumowanie Formatów

| Format | Use Case | Performance | Human Readable | .NET Support |
|--------|----------|-------------|-----------------|----------------|
| **XML** | Config, SOAP, legacy | Slow | ✅ Yes | ✅ Built-in |
| **Binary** | Speed, compact | ✅ Fast | ❌ No | ⚠️ Legacy |
| **JSON** | Web APIs, modern | Good | ✅ Yes | ✅ Modern |
| **Protocol Buffers** | gRPC, performance | ✅ Fastest | ❌ No | ✅ Plugin |
| **MessagePack** | Binary, compact | ✅ Fast | ❌ No | ✅ Package |
| **YAML** | Config, human | Average | ✅ Yes | ⚠️ Package |

Wartości wydajności są zależne od modelu, rozmiaru danych, opcji, runtime'u
i sposobu pomiaru. Nie traktuj tabeli jako rankingu dla każdego przypadku.
Najpierw wybierz format zgodny z kontraktem i bezpieczeństwem, a dopiero potem
zmierz reprezentatywny scenariusz.

---

## 💡 Dlaczego Serializacja Ważna?

✅ **Persistence** - Zapisanie stanu aplikacji  
✅ **Communication** - Przesyłanie danych  
✅ **Caching** - Szybki dostęp  
✅ **Integration** - Współpraca systemów  
✅ **Backup** - Odtworzenie stanu  

---

## ⚠️ Ważne Uwagi

> **Security:** BinaryFormatter jest **deprecated** ze względów bezpieczeństwa (RCE). Używaj JSON lub Protocol Buffers.

> **Versioning:** Zawsze myśl o kompatybilności gdy zmienisz strukturę klasy.

> **Performance:** Różne formaty mają różne charakterystyki. Benchmarkuj!

> **Circular References:** Mogą powodować infinite loops. Wymaga specjalnej obsługi.

> **Validation:** poprawny składniowo JSON/XML nie musi być poprawny domenowo.
> Deserializację traktuj jak wejście z zewnątrz: waliduj zakresy, wymagane pola,
> rozmiar payloadu i uprawnienia.

---

## 📋 Zawartość Każdego Tematu

Każdy temat zawiera:

```
_XX_topic_name/
├── README.md              ← Teoria + diagramy
├── code/
│   ├── Program.cs         ← 3-5 praktycznych przykładów
│   └── Program.csproj     ← .NET 9.0 konfiguracja
├── diagrams/
│   └── diagrams.md        ← Mermaid flowcharts
└── tasks/
    └── EXERCISES.md       ← 3-level exercises
```

---

## 🎓 Dla Których To Jest

- 👨‍💻 **Dla Studentów:** Od konceptów do praktyki
- 🏫 **Dla Wykładowców:** Gotowe slajdy i demo
- 🔧 **Dla Praktyk:** Real-world patterns
- 📚 **Dla Wszystkich:** Best practices

---

## 🔍 Co Nauczysz Się

✅ Jak działają algorytmy serializacji  
✅ Kiedy użyć jaki format  
✅ Implementacja własnych serializerów  
✅ Obsługa złożonych scenariuszy  
✅ Security best practices  
✅ Performance optimization  

---

## 📚 Referencje

- [Microsoft: Serialization in .NET](https://learn.microsoft.com/en-us/dotnet/standard/serialization/)
- [XmlSerializer](https://learn.microsoft.com/en-us/dotnet/api/system.xml.serialization.xmlserializer)
- [System.Text.Json](https://learn.microsoft.com/en-us/dotnet/api/system.text.json)
- [Protocol Buffers](https://developers.google.com/protocol-buffers)
- [MessagePack](https://msgpack.org/)
- [BinaryFormatter (Deprecated)](https://learn.microsoft.com/en-us/dotnet/api/system.runtime.serialization.formatters.binary.binaryformatter)

---

## 🚀 Przyspieszony Kurs (30 min)

```bash
# Szybki przegląd wszystkich formatów
cd _05_json_serialization_modern
dotnet run

# Porównanie wydajności
cd _10_performance_security
dotnet run
```

---

**Autor:** Educational Materials Generator  
**Wersja:** 1.0  
**Ostatnia aktualizacja:** 2024  
**Licencja:** Educational Use

---

🎉 Gotów? Zacznij od [Tematu 1: Serialization Concepts](_01_serialization_concepts/README.md)
