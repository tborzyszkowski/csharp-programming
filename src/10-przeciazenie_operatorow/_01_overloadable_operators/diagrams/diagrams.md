# Diagramy - Operatory Przeciażalne

```mermaid
graph TB
    OP["Operatory Przeciażalne"]
    
    OP --> JEDN["Jednoargumentowe<br/>+, -, !, ~<br/>++, --<br/>true, false"]
    OP --> BIN["Binarne<br/>+, -, *, /<br/>&, |, ^<br/><<, >>"]
    OP --> REL["Relacyjne<br/>==, !=<br/><, >, <=, >="]
    OP --> KON["Konwersje<br/>explicit<br/>implicit"]
    IND["Indekser this[]<br/>osobny mechanizm"]
    
    style OP fill:#2196f3,color:#fff
    style JEDN fill:#4caf50,color:#fff
    style BIN fill:#ff9800,color:#fff
    style REL fill:#9c27b0,color:#fff
    style KON fill:#f44336,color:#fff
    style IND fill:#00bcd4,color:#fff
```

W C# 13 `+=` korzysta z przeciążonego `+` i przypisania; nie jest osobną
deklaracją operatora. Indekser nie jest operatorem definiowanym przez `operator`.
