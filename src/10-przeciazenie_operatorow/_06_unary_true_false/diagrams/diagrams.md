# Diagramy

```mermaid
graph LR
    OBJ["if (obj)"] --> T{"operator true(obj)"}
    T -->|"true"| YES["Wykonaj gałąź if"]
    T -->|"false"| NO["Pomiń gałąź if"]
    NOT["!obj"] --> CUSTOM["Osobny operator !"]
    
    style T fill:#4caf50,color:#fff
    style NO fill:#f44336,color:#fff
```

`operator false` jest wymaganym partnerem `operator true` i uczestniczy
m.in. w `&&`. Zapis `!obj` wymaga osobnego `operator !`.
