# Temat 4: Operatory Jednoargumentowe - Arytmetyka i Logika

## 🎯 Cel

Nauczysz się przeciażać operatory: `+`, `-`, `!`, `~`

Operator jednoargumentowy przyjmuje jeden operand, ale jego wynik nie musi
mieć tego samego typu. `+` i `-` zwykle opisują wartość matematyczną,
`!` zwykle zwraca `bool`, a `~` często działa na reprezentacji bitowej. Nie mieszaj
`operator !` z `operator true`/`false`: `!` jest osobnym operatorem i musi być
zadeklarowany, jeśli chcesz pisać `!value`.

---

## 📖 Operatory

W zapisie `-x` symbol działa tylko na `x`: nie jest to odejmowanie dwóch
liczb. Znaczenie każdego operatora dla własnego typu zależy od implementacji,
dlatego poniższe opisy przedstawiają typowe, a nie automatyczne zachowanie.

### Unary Plus `+`

Jednoargumentowy plus to zwykle operacja tożsamościowa: nie zmienia wartości.
Nie należy utożsamiać równej wartości z utworzeniem nowego obiektu w pamięci.

```csharp
public static T operator +(T value)
```

- Zwraca nowy obiekt (zwykle kopia)
- Dla liczb: zwraca tę samą wartość
- Dla wektorów: kopia wektora

„Kopia” nie jest gwarantowana przez język. Dla niemutowalnego typu referencyjnego
`+value` może zwrócić tę samą instancję, bo nie ma czego zmieniać. Operator
powinien przede wszystkim zachować intuicyjną wartość operacji.

```csharp
var v1 = new Vector(1, 2);
var v2 = +v1;  // Ta sama wartość; niekoniecznie nowy obiekt
```

### Unary Minus `-`

Negacja daje wartość przeciwną: dla liczby `5` jest to `-5`, a dla wektora
`(1, 2)` jest to `(-1, -2)`. Dodanie wartości i jej przeciwieństwa daje zero.

```csharp
public static T operator -(T value)
```

- Zwraca negację wartości
- Zmienia znak
- Dla wektorów: wskazuje przeciwny kierunek

```csharp
var m = new Money(100);
var neg = -m;  // [-100]
```

### Logical NOT `!`

Logiczne „nie” odwraca prawdę i fałsz. Dla własnego typu można zdefiniować
test o innym, czytelnym znaczeniu, np. „czy liczba zespolona jest zerem”.
Poniższy przykład zwraca `bool`; język nie wymaga tego dla każdego `operator !`.

```csharp
public static bool operator !(T value)
```

- W tym przykładzie zwraca `true` lub `false`
- Zwykle: testuje warunek, np. „czy wartość jest zerowa”
- Nie tworzy automatycznie konwersji typu do `bool`

```csharp
var z = new Complex(0, 0);
if (!z) Console.WriteLine("Zero!");
```

### Bitwise NOT `~`

Bit to cyfra `0` lub `1` w zapisie binarnym. Negacja bitowa zamienia każdą
cyfrę na przeciwną, ale wynik zależy od liczby bitów i ewentualnej maski
użytej przez typ. Przykładowo w masce czterobitowej `1100` zmienia się
w `0011`.

```csharp
public static T operator ~(T value)
```

- Bitowa negacja
- Zwraca nową wartość z odwróconymi bitami
- Dla struktur bitowych

Dla liczb całkowitych `~` odwraca każdy bit zgodnie z reprezentacją typu,
dlatego wynik może być ujemny. W typie flag operator powinien jasno opisywać,
czy odwraca wszystkie bity, czy tylko bity należące do maski.

```csharp
var flags = new Flags(0b1100);
var inverted = ~flags;  // 0b0011, jeśli Flags ogranicza wynik do 4 bitów
```

---

## 📋 Praktyczne Przykłady

```csharp
public record Complex(double Real, double Imaginary)
{
    // Unary +
    public static Complex operator +(Complex c) => c;
    
    // Unary -
    public static Complex operator -(Complex c)
        => new(-c.Real, -c.Imaginary);
    
    // Logical NOT (czy zero?)
    public static bool operator !(Complex c)
        => c.Real == 0 && c.Imaginary == 0;
    
    // Magnitude
    public double Magnitude => Math.Sqrt(Real*Real + Imaginary*Imaginary);
}
```

`!z` ma tu typ `bool`, więc można go wypisać lub użyć w `if`. Natomiast
`if (z)` wymagałoby osobnych operatorów `true` i `false`; samo przeciążenie
`!` tego nie zapewnia.

---

## ➡️ Następny Krok

**Temat 5: Operatory ++/--**

## 🧭 Materiały i nawigacja

- [Kod i projekt](./code/Program.csproj) (`dotnet run` w katalogu `code/`)
- [Diagramy](./diagrams/diagrams.md) · [Ćwiczenia](./tasks/EXERCISES.md)
- [Moduł 10](../README.md) · [Temat 3](../_03_operator_definition_rules/README.md) · [Temat 5](../_05_unary_increment_decrement/README.md)
