# LINQ — Vollständige Zusammenfassung (bis OrderBy (2))

> **ACHTUNG:** Für den Test ist nur der Stoff bis inklusive "Linq - OrderBy (2)" relevant!

## 1. Was ist LINQ?

**LINQ** = **L**anguage **In**tegrated **Q**uery

LINQ erlaubt das **Abfragen von Daten** in verschiedenen Formaten mit einem **einheitlichen Abfragemodell**.

Daten können in folgenden Formen vorliegen:
- **Relationale Daten** (SQL)
- **In-Memory Daten** als Objektgraphen (Listen, Arrays, etc.)
- **XML-Dokumente**
- ...

LINQ verwendet ein **deklaratives Programmierparadigma**: Man definiert **WAS man will**, nicht **WIE man es bekommt**.

---

## 2. Die 3 Schritte einer LINQ-Abfrage

1. **Datenquelle definieren** (Data Source)
2. **Abfrage erstellen** (Create a Query)
3. **Abfrage ausführen** (Execute the Query)

---

## 3. Datenquellen (Data Source)

LINQ baut stark auf den Interfaces `IEnumerable<T>` und `IQueryable<T>` auf.

- Wenn eine Datenquelle eines dieser Interfaces implementiert → LINQ kann verwendet werden
- Wenn nicht → Daten müssen erst in den Speicher geladen werden (z.B. in eine `List`, `Array`, etc.)

```csharp
// Schritt 1 - Datenquelle definieren
List<Product> products = new List<Product> {
    new Product("Coke", categoryId: 0),
    new Product("Tea", categoryId: 0),
    new Product("Apple", categoryId: 1)
};
```

---

## 4. Abfrage erstellen — Zwei Schreibweisen

LINQ bietet **2 verschiedene Wege** eine Abfrage zu schreiben:

### 4.1 Query Expressions (SQL-ähnliche Syntax)

```csharp
var query =
    from product in products
    join category in categories on
        product.CategoryId equals category.Id
    select new {
        CategoryName = category.CategoryName,
        Name = product.Name
    };
```

### 4.2 Method Syntax (Methodenaufrufe + Lambdas)

```csharp
var query = products
    .Join(
        categories,
        p => p.CategoryId,
        c => c.Id,
        (p, c) => new
        {
            CategoryName = c.CategoryName,
            Name = p.Name
        });
```

> **Beide Schreibweisen sind gleichwertig!** Der Compiler wandelt Query Expressions intern in Method Syntax um.

---

## 5. Abfrage ausführen (Execute the Query)

Je nach Datenquelle bedeutet "Ausführen" verschiedene Dinge:
- **In-Memory Daten** (z.B. `List<Product>`) → C#-Methoden erstellen das Ergebnis
- **Datenbank** (via `IQueryable`) → SQL-Query wird generiert und auf der DB ausgeführt (= **LINQ to SQL**)

### Ausführung:

```csharp
// Ausführung mit einer Schleife
foreach (var product in query) {
    Console.WriteLine($"{product.Name} {product.CategoryName}");
}

// Ausführung mit ToList
var result = query.ToList();
```

---

## 6. Deferred Execution / Lazy Evaluation (Verzögerte Ausführung)

> **WICHTIG:** Beim Definieren einer LINQ-Abfrage wird **KEINE** Operation auf der Datenquelle ausgelöst!

Wir spezifizieren nur, **was passieren soll**, sobald wir die Abfrage tatsächlich **ausführen**.

Erst durch:
- **Enumerieren** (z.B. `foreach`)
- **`ToList()` / `ToArray()`**
- oder ähnliche Methoden

werden die Operationen **tatsächlich durchgeführt**.

---

## 7. Selection und Projection

| Operation | LINQ-Methode | Bedeutung |
|-----------|-------------|-----------|
| **Selection** (Auswahl) | `Where` | Welche Elemente sollen ins Ergebnis? |
| **Projection** (Projektion) | `Select` | Wie sollen die Elemente dargestellt werden? |

---

## 8. LINQ Select (Projection)

Mit `Select` **projiziert** man Daten in eine andere Form.

```csharp
IQueryable<Customer> customers = db.GetTable<Customers>();

var namePhoneQuery =
    customers
    .Where(cust => cust.City == "London")
    .Select(cust => new
        {
            Name = cust.Name,
            Phone = cust.Phone
        });

foreach (var item in namePhoneQuery) {
    Console.WriteLine($"{item.Name}: {item.Phone}");
}
```

### Anonyme Klassen bei der Projektion:
Man kann **anonyme Klassen** (`new { ... }`) verwenden, um nur bestimmte Eigenschaften zu projizieren.

---

## 9. LINQ Where (Selection / Filtern)

Mit `Where` **filtert** man die Daten.

```csharp
IList<Student> studentList = new List<Student>() {
    new Student { StudentId = 1, StudentName = "John", Age = 13 },
    new Student { StudentId = 2, StudentName = "Detlef", Age = 21 }
};

// Alle Studenten deren Name mindestens 5 Zeichen hat
var result = studentList
             .Where(s => s.StudentName.Length >= 5);

// Alle Studenten zwischen 13 und 19 Jahren
var result = studentList
             .Where(s => s.Age <= 19 && s.Age >= 13);
```

### Where mit Delegate:

Man kann den Filter auch als eigene Variable (Delegate) definieren:

```csharp
Func<Student, bool> isTeenager =
    (Student s) => s.Age <= 19 && s.Age >= 13;

// Alle Studenten zwischen 13 und 19 Jahren
var result = studentList
             .Where(isTeenager);
```

---

## 10. LINQ OrderBy (Sortieren)

Mit `OrderBy` sortiert man die Elemente der Abfrage.

### Aufsteigend (Standard):

```csharp
string[] words = [
    "the", "quick", "brown", "fox", "jumps"
];

IEnumerable<string> query = words
    .OrderBy(word => word.Length);
```

### Absteigend:

```csharp
string[] words = [
    "the", "quick", "brown", "fox", "jumps"
];

IEnumerable<string> query = words
    .OrderByDescending(word => word.Length);
```

> Wenn nicht anders angegeben, wird **aufsteigend** (ascending) sortiert.

---

## Zusammenfassung der testRelevanten LINQ-Methoden

| Methode | Beschreibung | Beispiel |
|---------|-------------|---------|
| **Where** | Filtert Elemente (Selection) | `.Where(x => x.Age > 18)` |
| **Select** | Projiziert in andere Form (Projection) | `.Select(x => new { x.Name })` |
| **OrderBy** | Aufsteigend sortieren | `.OrderBy(x => x.Name)` |
| **OrderByDescending** | Absteigend sortieren | `.OrderByDescending(x => x.Age)` |
| **ToList()** | Abfrage ausführen, Ergebnis als `List<T>` | `.ToList()` |

---

## Wichtige Konzepte zum Merken

1. **LINQ = Einheitliches Abfragemodell** für verschiedene Datenquellen
2. **Zwei Schreibweisen:** Query Expression & Method Syntax
3. **Deferred Execution:** Abfrage wird erst bei Enumerierung ausgeführt!
4. **Where = Selection** (filtern), **Select = Projection** (transformieren)
5. **OrderBy / OrderByDescending** zum Sortieren
6. **Lambdas** werden intensiv mit LINQ verwendet (Verbindung zu Delegates!)
7. **IEnumerable<T>** und **IQueryable<T>** sind die Basis-Interfaces für LINQ
