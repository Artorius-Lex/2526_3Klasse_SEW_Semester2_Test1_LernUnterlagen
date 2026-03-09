# C# Delegates — Vollständige Zusammenfassung

## 1. Was ist ein Delegate?

Ein **Delegate** ist eine **typsichere Referenz auf eine Methode**.

Man kann sich einen Delegate wie eine **Variable vorstellen, die eine Methode speichert**. Er speichert:
- **Welche Methode** aufgerufen werden soll
- Und erlaubt es, sie **später indirekt aufzurufen**

### Wichtige Punkte:
- Delegates haben eine **Methodensignatur** (Parametertypen + Rückgabetyp)
- Nur Methoden mit einer **kompatiblen Signatur** können zugewiesen werden
- Delegates erlauben es, **Verhalten (Logik) als Parameter zu übergeben**
- Delegates sind die Grundlage für **Higher-Order Functions** und viele funktionale Muster in C#

---

## 2. Eigene Delegate-Typen definieren

Man kann eigene Delegate-Typen mit dem `delegate`-Schlüsselwort definieren:

```csharp
public delegate int IntOperation(int x, int y);
```

Dies deklariert einen Delegate-Typ namens `IntOperation`, der Methoden mit:
- **zwei `int` Parametern**
- **einem `int` Rückgabewert** repräsentiert

### Kompatible Methoden:

```csharp
public static class MathOperations
{
    public static int Add(int a, int b) => a + b;
    public static int Multiply(int a, int b) => a * b;
}
```

Beide Methoden (`Add` und `Multiply`) haben die **gleiche Signatur** und passen zu `IntOperation`.

### Delegate-Instanz erstellen und verwenden:

```csharp
class Program
{
    static void Main()
    {
        IntOperation op;

        op = MathOperations.Add;
        int sum = op(3, 4);         // ruft Add(3, 4) auf → 7

        op = MathOperations.Multiply;
        int product = op(3, 4);     // ruft Multiply(3, 4) auf → 12
    }
}
```

Man kann auch `Invoke` explizit verwenden:
```csharp
int sum2 = op.Invoke(5, 6);
```
Aber normalerweise ruft man es einfach wie eine Methode auf: `op(5, 6)`.

---

## 3. Delegates als Parameter (Higher-Order Functions)

Eine **Higher-Order Function** ist eine Funktion, die:
- Eine oder mehrere **Funktionen als Parameter** entgegennimmt, ODER
- Eine **Funktion zurückgibt**

In C# werden Delegates dafür verwendet.

### Beispiel:

```csharp
public static int CalculateAndPrint(IntOperation operation, int x, int y)
{
    int result = operation(x, y);
    Console.WriteLine($"Result: {result}");
    return result;
}
```

**Verwendung:**

```csharp
IntOperation addOp = MathOperations.Add;
IntOperation mulOp = MathOperations.Multiply;

CalculateAndPrint(addOp, 10, 5); // Result: 15
CalculateAndPrint(mulOp, 10, 5); // Result: 50
```

`CalculateAndPrint` ist eine Higher-Order Function, weil:
- Sie eine Funktion (`IntOperation`) als Parameter erhält
- Sie diese Funktion intern verwendet

---

## 4. Lambda-Ausdrücke (Lambda Expressions)

Für jede Logik eine eigene benannte Methode zu schreiben, kann **umständlich** werden. Lambda-Ausdrücke sind eine **kürzere Schreibweise für anonyme Funktionen** (Funktionen ohne Namen).

### Allgemeine Form:

```csharp
(parameters) => expression
```

oder mit Block-Body:

```csharp
(parameters) =>
{
    // mehrere Anweisungen
    return result;
}
```

### Beispiele:

```csharp
// Ein Parameter, Expression Body
x => x * x

// Zwei Parameter, Expression Body
(x, y) => x + y

// Mit Typen (optional, wenn Compiler inferieren kann)
(int x, int y) => x + y

// Block Body mit Statements
(int x, int y) =>
{
    int result = x * y;
    Console.WriteLine(result);
    return result;
};
```

Lambdas können Delegate-Variablen zugewiesen oder direkt als Delegate-Argumente übergeben werden.

---

## 5. Lambdas mit eigenen Delegates verwenden

### Lambdas an Delegates zuweisen:

```csharp
IntOperation add = (x, y) => x + y;
IntOperation max = (x, y) => x > y ? x : y;

int result1 = add(3, 4); // 7
int result2 = max(10, 7); // 10
```

### Lambdas als Parameter übergeben:

```csharp
int r1 = CalculateAndPrint((x, y) => x - y, 10, 3);      // Subtraktion
int r2 = CalculateAndPrint((x, y) => x * x + y * y, 3, 4); // x² + y²
```

**Keine extra benannten Methoden nötig** — die Logik wird **inline** geschrieben.

---

## 6. Vordefinierte Delegate-Typen: Action, Func, Predicate

In modernem C# definiert man **selten eigene Delegate-Typen**. Das .NET Framework stellt bereits generische Delegate-Typen bereit:

### 6.1 `Action` — Methoden die `void` zurückgeben

```csharp
Action sayHello = () => Console.WriteLine("Hello!");
Action<string> print = message => Console.WriteLine(message);
Action<int, int> printSum = (a, b) => Console.WriteLine(a + b);
```

**Verwendung:**
```csharp
sayHello();                 // "Hello!"
print("Hi there");          // "Hi there"
printSum(3, 4);             // "7"
```

### 6.2 `Func` — Methoden die einen Wert zurückgeben

Der **letzte Typparameter** ist der **Rückgabetyp**.

```csharp
Func<int> getRandomNumber = () => new Random().Next(1, 101);
Func<int, int, int> add = (a, b) => a + b;
Func<string, int> length = s => s.Length;
```

**Verwendung:**
```csharp
int number = getRandomNumber();
int sum = add(3, 5);           // 8
int len = length("hello");     // 5
```

### 6.3 `Predicate<T>` — Methoden die `bool` zurückgeben

```csharp
Predicate<int> isEven = x => x % 2 == 0;
Predicate<string> isNullOrEmpty = s => string.IsNullOrEmpty(s);
```

**Verwendung:**
```csharp
bool result1 = isEven(4);          // true
bool result2 = isNullOrEmpty("");   // true
```

Viele .NET APIs verwenden `Predicate<T>` oder das äquivalente `Func<T, bool>`.

---

## 7. Delegates + Lambdas + LINQ-Style APIs

Viele eingebaute .NET-Methoden verwenden Delegates und werden üblicherweise mit Lambda-Ausdrücken aufgerufen.

### Filtern einer Liste:

```csharp
var numbers = new List<int> { 1, 2, 3, 4, 5, 6 };

// Func<int, bool> wird verwendet
var evens = numbers.Where(x => x % 2 == 0).ToList();
```

### Transformieren einer Liste:

```csharp
var words = new List<string> { "apple", "banana", "cherry" };

// Select nimmt ein Func<TSource, TResult>
var lengths = words.Select(word => word.Length).ToList();
// lengths: { 5, 6, 6 }
```

---

## 8. Praktische Beispiele

### 8.1 Wiederverwendbare "ProcessList" Funktion (Higher-Order Function)

```csharp
public static class ListProcessor
{
    public static void ProcessEach<T>(
        IEnumerable<T> items,
        Action<T> action
    )
    {
        foreach (var item in items)
        {
            action(item);
        }
    }
}

// Verwendung:
var numbers = new List<int> { 1, 2, 3, 4, 5 };
ListProcessor.ProcessEach(numbers, n => Console.WriteLine(n * n));
// Ausgabe: 1, 4, 9, 16, 25
```

### 8.2 Filter-Utility mit `Predicate<T>`

```csharp
public static class FilterUtil
{
    public static List<T> Filter<T>(
        IEnumerable<T> source,
        Predicate<T> predicate
    )
    {
        var result = new List<T>();
        foreach (var item in source)
        {
            if (predicate(item))
                result.Add(item);
        }
        return result;
    }
}

// Verwendung:
var numbers = new List<int> { 1, 2, 3, 4, 5, 6, 7, 8, 9 };
var odds = FilterUtil.Filter(numbers, x => x % 2 == 1);
var greaterThanFive = FilterUtil.Filter(numbers, x => x > 5);
```

### 8.3 Operationen zusammensetzen mit `Func`

```csharp
public static class MathPipeline
{
    public static int ApplyTwice(Func<int, int> func, int value)
    {
        return func(func(value));
    }
}

Func<int, int> doubleIt = x => x * 2;
Func<int, int> square = x => x * x;

int result1 = MathPipeline.ApplyTwice(doubleIt, 5); // 5 -> 10 -> 20
int result2 = MathPipeline.ApplyTwice(square, 2);   // 2 -> 4 -> 16
```

### 8.4 Strategy Pattern mit Delegates (statt Interfaces)

```csharp
public class PriceCalculator
{
    private readonly Func<decimal, decimal> _discountStrategy;

    public PriceCalculator(Func<decimal, decimal> discountStrategy)
    {
        _discountStrategy = discountStrategy;
    }

    public decimal CalculatePrice(decimal basePrice)
    {
        return _discountStrategy(basePrice);
    }
}

// 10% Rabatt
var calculator10 = new PriceCalculator(price => price * 0.9m);

// 20% Rabatt wenn Preis >= 100, sonst kein Rabatt
var calculatorConditional = new PriceCalculator(price =>
{
    if (price >= 100m)
        return price * 0.8m;
    return price;
});

decimal p1 = calculator10.CalculatePrice(50m);        // 45
decimal p2 = calculatorConditional.CalculatePrice(120m); // 96
```

---

## 9. Zusammenfassung

| Konzept | Beschreibung |
|---------|-------------|
| **Delegate** | Typsichere Referenz auf eine Methode |
| **delegate Keyword** | Definiert eigene Delegate-Typen |
| **Action** | Delegate für Methoden die `void` zurückgeben |
| **Func** | Delegate für Methoden die einen Wert zurückgeben (letzter Typparameter = Rückgabetyp) |
| **Predicate\<T\>** | Delegate für Methoden die `bool` zurückgeben |
| **Higher-Order Function** | Methode die Delegates als Parameter nimmt oder zurückgibt |
| **Lambda Expression** | Kompakte anonyme Funktion, passt perfekt zu Delegates |

### Delegates + Lambdas + Action/Func/Predicate ermöglichen:
- Collections **filtern, transformieren und verarbeiten**
- **Flexible und wiederverwendbare** Utilities bauen
- Patterns wie **Strategies** ohne viele zusätzliche Klassen implementieren
