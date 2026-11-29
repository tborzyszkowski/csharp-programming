# Temat 10: Większy Przykład - Vector3D System

## 🎯 Cel

Kompleksowy system demonstrujący wiele typów przeciążeń operatorów w praktyce.

`Vector3D` jest typem wartości domenowej: wektor można dodawać i odejmować,
skalować, porównywać według długości oraz konwertować do reprezentacji
tablicowej. Operator jest tu skrótem dla operacji, które mają naturalne
znaczenie matematyczne. Nie każda operacja systemu jest operatorem - np.
`Normalized` pozostaje właściwością, bo opisuje obliczaną cechę, a nie działanie
dwóch operandów.

---

## 📖 Projekt: Geometria 3D

System reprezentujący i manipulujący wektorami w 3D:

```csharp
// Operatory binarne: + (dodanie), - (odejmowanie), * (iloczyn)
var v1 = new Vector3D(1, 2, 3);
var v2 = new Vector3D(4, 5, 6);
var sum = v1 + v2;           // [5, 7, 9]
var scaled = v1 * 2.0;       // [2, 4, 6]

// Operatory unarne: - (negacja), ! (czy zero?)
var neg = -v1;               // [-1, -2, -3]
if (!neg) { }                // False, wektor jest zerowy

// Operatory równości: ==, != (po współrzędnych)
bool equal = v1 == v2;       // False
// Operatory porządku mogą porównywać długość
bool shorter = v1 < v2;

// Operatory konwersji: explicit/implicit
Vector3D v = (1.5, 2.5, 3.5);  // Niejawna z tuple
double[] arr = (double[])v;     // Jawna na array
```

---

## 🏗️ Komponenty Systemu

### Vector3D

```csharp
public sealed class Vector3D : IEquatable<Vector3D>
{
    private const double Tolerance = 1e-12;

    public Vector3D(double x, double y, double z)
        => (X, Y, Z) = (x, y, z);

    public double X { get; }
    public double Y { get; }
    public double Z { get; }

    // Unary
    public static Vector3D operator +(Vector3D v) => v;
    public static Vector3D operator -(Vector3D v) => new(-v.X, -v.Y, -v.Z);
    public static bool operator !(Vector3D v) => v.Magnitude <= Tolerance;

    // Binary arithmetic
    public static Vector3D operator +(Vector3D a, Vector3D b) 
        => new(a.X + b.X, a.Y + b.Y, a.Z + b.Z);
    public static Vector3D operator -(Vector3D a, Vector3D b)
        => new(a.X - b.X, a.Y - b.Y, a.Z - b.Z);
    public static Vector3D operator *(Vector3D v, double scalar)
        => new(v.X * scalar, v.Y * scalar, v.Z * scalar);
    public static Vector3D operator *(double scalar, Vector3D v)
        => v * scalar;
    public static Vector3D operator /(Vector3D v, double scalar)
    {
        if (Math.Abs(scalar) <= Tolerance)
            throw new ArgumentException("Cannot divide by zero");
        return new(v.X / scalar, v.Y / scalar, v.Z / scalar);
    }

    // Binary dot product
    public static double operator |(Vector3D a, Vector3D b)
        => a.X * b.X + a.Y * b.Y + a.Z * b.Z;

    // Cross product (binary operator)
    public static Vector3D operator &(Vector3D a, Vector3D b)
        => new(a.Y*b.Z - a.Z*b.Y, a.Z*b.X - a.X*b.Z, a.X*b.Y - a.Y*b.X);

    // Relational
    public static bool operator ==(Vector3D? a, Vector3D? b)
        => ReferenceEquals(a, b) ||
           a is not null && b is not null &&
           Math.Abs(a.X - b.X) <= Tolerance &&
           Math.Abs(a.Y - b.Y) <= Tolerance &&
           Math.Abs(a.Z - b.Z) <= Tolerance;
    public static bool operator !=(Vector3D? a, Vector3D? b) => !(a == b);
    public static bool operator <(Vector3D a, Vector3D b)
        => a.Magnitude < b.Magnitude;
    public static bool operator >(Vector3D a, Vector3D b)
        => a.Magnitude > b.Magnitude;
    public static bool operator <=(Vector3D a, Vector3D b)
        => a.Magnitude <= b.Magnitude;
    public static bool operator >=(Vector3D a, Vector3D b)
        => a.Magnitude >= b.Magnitude;

    public bool Equals(Vector3D? other) => this == other;
    public override bool Equals(object? obj)
        => obj is Vector3D other && this == other;
    public override int GetHashCode() => HashCode.Combine(X, Y, Z);

    // Conversions
    public static implicit operator Vector3D((double x, double y, double z) t)
        => new(t.x, t.y, t.z);
    public static explicit operator double[](Vector3D v)
        => new[] { v.X, v.Y, v.Z };

    public double Magnitude => Math.Sqrt(X*X + Y*Y + Z*Z);
    public Vector3D Normalized
        => Magnitude <= Tolerance ? new(0, 0, 0) : this / Magnitude;
}
```

Kod demonstracyjny używa niezmiennej klasy implementującej
`IEquatable<Vector3D>`. Można użyć rekordu, ale rekord automatycznie generuje
`==`/`!=`, więc ponowne zadeklarowanie tych operatorów powoduje konflikt.
Klasa z własnymi operatorami pokazuje pełny kontrakt równości po
współrzędnych oraz spójny `GetHashCode`.

Porównania długości są inną relacją niż równość współrzędnych: dwa wektory
mogą mieć tę samą długość, ale różne kierunki. Taki wybór trzeba opisać w API,
bo użytkownik może oczekiwać, że `a < b` odpowiada temu samemu porządkowi,
który wykorzystuje sortowanie.

### Tolerancja dla `double`

Wartości zmiennoprzecinkowe nie zawsze dają się reprezentować dokładnie.
Przykład używa stałej tolerancji `1e-12` przy równości i teście wektora
zerowego. W prawdziwej bibliotece tolerancja powinna być dobrana do skali
problemu; dla bardzo małych i bardzo dużych wartości często potrzebna jest
tolerancja względna, a nie jedna stała absolutna.

### Co demonstruje każdy operator?

| Zapis | Znaczenie w `Vector3D` | Wynik |
|---|---|---|
| `+v`, `-v` | identyczność/negacja wektora | `Vector3D` |
| `a + b`, `a - b` | operacje komponentowe | `Vector3D` |
| `v * scalar`, `scalar * v` | skalowanie | `Vector3D` |
| `v / scalar` | skalowanie odwrotne; zero jest błędem | `Vector3D` |
| `a \| b` | iloczyn skalarny | `double` |
| `a & b` | iloczyn wektorowy | `Vector3D` |
| `a == b`, `a != b` | równość współrzędnych z tolerancją | `bool` |
| `a < b`, `a > b`, `<=`, `>=` | porównanie długości | `bool` |
| `(x, y, z) -> Vector3D` | bezpieczna konwersja krotki | `implicit` |
| `Vector3D -> double[]/List<double>` | zmiana reprezentacji | `explicit` |

`|` i `&` są tu świadomie użyte jako skróty dla iloczynów, ale nie są
uniwersalnym nazewnictwem dla algebry wektorów. W innym API nazwane metody
`Dot` i `Cross` mogą być czytelniejsze.

---

## 💡 Zastosowania

1. **Grafika komputerowa** - pozycje, kierunki wektorów
2. **Fizyka** - siły, prędkości, przyspieszenia
3. **Algebra liniowa** - operacje na wektorach
4. **Gry video** - geometria świata

W kodzie produkcyjnym warto dodatkowo rozważyć walidację skończonych
współrzędnych (`NaN`/`Infinity`), politykę przepełnienia oraz typ dla jednostek
(np. metry zamiast bezimiennego `double`). Operator `/` jawnie odrzuca dzielenie
przez zero, a `Normalized` zwraca wektor zerowy dla długości w granicy
tolerancji.

---

## 🔗 Referencje

- [Vector Mathematics](https://en.wikipedia.org/wiki/Vector_(mathematics_and_physics))
- [Dot Product](https://en.wikipedia.org/wiki/Dot_product)
- [Cross Product](https://en.wikipedia.org/wiki/Cross_product)

---

## ➡️ Koniec Kursu!

Ukończyłeś pełny kurs na temat przeciażania operatorów w C#! 🎉
