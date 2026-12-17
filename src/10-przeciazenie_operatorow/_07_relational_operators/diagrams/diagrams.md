# Diagramy

```mermaid
graph TB
    REL["Relational"]
    EQ["Equality<br/>== !="]
    ORD["Order<br/>< > <= >="]
    
    REL --> EQ
    REL --> ORD
    EQ --> CONTRACT["Equals i GetHashCode<br/>zgodne z równością"]
    ORD --> RULE["Jedno jawne kryterium<br/>np. temperatura"]
    
    style EQ fill:#2196f3,color:#fff
    style ORD fill:#ff9800,color:#fff
```

Równość wartości i porządek odpowiadają na różne pytania. Dwa różne wektory
mogą mieć taką samą długość.
