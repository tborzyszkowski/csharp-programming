# Diagramy

```mermaid
graph LR
    START["x = 5"] --> POST["before = x++"]
    POST --> OLD["before = 5, x = 6"]
    OLD --> PRE["after = ++x"]
    PRE --> NEW["after = 7, x = 7"]
    
    style OLD fill:#4caf50,color:#fff
    style NEW fill:#2196f3,color:#fff
```

Schemat dotyczy `int`. Dla mutowalnej klasy stary wynik może być referencją
do tego samego zmienionego obiektu. Analogiczna różnica dotyczy `--`.
