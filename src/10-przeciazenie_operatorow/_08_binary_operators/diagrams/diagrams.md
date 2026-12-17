# Diagramy

```mermaid
graph TB
    BIN["Binary"]
    
    ARITH["Arithmetic<br/>+, -, *, /, %"]
    BIT["Bitowe<br/>&, |, ^, <<, >>, >>>"]
    
    BIN --> ARITH
    BIN --> BIT
    
    style ARITH fill:#2196f3,color:#fff
    style BIT fill:#ff9800,color:#fff
```

Przykład: `1100 & 1010 = 1000`, a `1100 | 1010 = 1110`.
