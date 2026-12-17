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

### Czym jest wektor?

Wektor to wielkość mająca długość i kierunek. Można go sobie wyobrazić
jako strzałkę opisującą przesunięcie w przestrzeni. Trzy współrzędne
`(X, Y, Z)` mówią, o ile przesuwamy się wzdłuż każdej z trzech osi.
Wektor `(1, 2, 3)` przesuwa odpowiednio o 1, 2 i 3 jednostki; wektor
zerowy `(0, 0, 0)` nie opisuje przesunięcia.

Operacje z przykładu mają następującą interpretację:

- **dodawanie** łączy przesunięcia: `(1, 2, 3) + (4, 5, 6) = (5, 7, 9)`;
- **negacja** odwraca kierunek: `-(1, 2, 3) = (-1, -2, -3)`;
- **skalowanie** mnoży każdą współrzędną przez liczbę, np. `2 * (1, 2, 3)`
  daje `(2, 4, 6)`;
- **długość** (`Magnitude`) to `√(X² + Y² + Z²)`, np. `(3, 4, 0)` ma
  długość `5`;
- **normalizacja** tworzy wektor długości `1` o tym samym kierunku, dzieląc
  współrzędne przez długość; dla zera taki kierunek nie jest określony.

W przykładzie występują też dwa różne rodzaje mnożenia wektorów:

- **iloczyn skalarny** daje liczbę: `a.X * b.X + a.Y * b.Y + a.Z * b.Z`.
  Pozwala m.in. badać kierunki; wynik zero oznacza prostopadłość, gdy oba
  wektory są niezerowe;
- **iloczyn wektorowy** daje nowy wektor prostopadły do obu wejściowych;
  jego zwrot zależy od kolejności argumentów, więc `a × b = -(b × a)`.

Przykładowo dla `a = (1, 0, 0)` i `b = (0, 1, 0)` iloczyn skalarny
wynosi `0`, a wektorowy to `(0, 0, 1)`. Zapis `|` i `&` wybrano wyłącznie
na potrzeby demonstracji; nie jest to standardowa notacja matematyczna w C#.

Poniższy kod pokazuje, jak korzystać z takiego typu:

```csharp
// Operatory binarne: + (dodanie), - (odejmowanie), * (iloczyn)
var v1 = new Vector3D(1, 2, 3);
var v2 = new Vector3D(4, 5, 6);
var sum = v1 + v2;           // [5, 7, 9]
var scaled = v1 * 2.0;       // [2, 4, 6]

// Operatory unarne: - (negacja), ! (czy zero?)
var neg = -v1;               // [-1, -2, -3]
if (!neg) { }                // False: wektor nie jest zerowy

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

Klasa przechowuje współrzędne tylko do odczytu. Operacje arytmetyczne nie
zmieniają operandów: zwykle tworzą nowy wektor, a `+v` zwraca ten sam
niezmienny obiekt. `IEquatable<T>`,
`Equals` i `GetHashCode` służą porównywaniu w kodzie i kolekcjach; w tym
demonstracyjnym przykładzie ich implementacja ma ograniczenie opisane niżej.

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
        if (Math.Abs(scalar) < double.Epsilon)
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
    public static explicit operator List<double>(Vector3D v)
        => new() { v.X, v.Y, v.Z };

    public double Magnitude => Math.Sqrt(X*X + Y*Y + Z*Z);
    public Vector3D Normalized
        => Magnitude <= Tolerance ? new(0, 0, 0) : this / Magnitude;
}
```

Kod demonstracyjny używa niezmiennej klasy implementującej
`IEquatable<Vector3D>`. Można użyć rekordu, ale rekord automatycznie generuje
`==`/`!=`, więc ponowne zadeklarowanie tych operatorów powoduje konflikt.
Klasa pokazuje elementy kontraktu równości po współrzędnych,
ale **nie zapewnia poprawnego kontraktu równości**:
`==` porównuje z tolerancją, natomiast `GetHashCode` używa dokładnych
współrzędnych. Dwa wektory uznane za równe mogą więc mieć różne kody haszujące,
co łamie wymagania `Dictionary` i `HashSet`. Nie używaj tej implementacji
jako klucza ani jako wzorca produkcyjnego. Ponadto porównanie z tolerancją
nie jest przechodnie: `a` może być blisko `b`, a `b` blisko `c`, choć `a`
nie jest blisko `c`. Zamiast tego równość wartościową można oprzeć na
dokładnych współrzędnych, a przybliżoną bliskość udostępnić osobną metodą.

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
