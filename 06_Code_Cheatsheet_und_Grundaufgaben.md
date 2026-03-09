# Wichtigste Code-Teile & Grundaufgaben — SEW Test Cheat Sheet

> **Alles, was man unbedingt schreiben/erklären können muss.**

---

# ═══════════════════════════════════════════
# TEIL 1: C# DELEGATES
# ═══════════════════════════════════════════

## 🔑 Eigenen Delegate definieren + verwenden

```csharp
// 1. Delegate-Typ deklarieren
public delegate int MathOp(int x, int y);

// 2. Methode die zur Signatur passt
public static int Add(int a, int b) => a + b;

// 3. Delegate-Variable erstellen und aufrufen
MathOp op = Add;
int result = op(3, 4);  // 7
```

## 🔑 Lambda-Ausdrücke

```csharp
// Kurzform (Expression Body)
MathOp add = (x, y) => x + y;

// Langform (Block Body)
MathOp multiply = (x, y) =>
{
    int result = x * y;
    return result;
};
```

## 🔑 Action (void-Rückgabe)

```csharp
// Ohne Parameter
Action greet = () => Console.WriteLine("Hallo!");

// Mit 1 Parameter
Action<string> print = msg => Console.WriteLine(msg);

// Mit 2 Parametern
Action<int, int> printSum = (a, b) => Console.WriteLine(a + b);

// Aufrufen
greet();           // "Hallo!"
print("Test");     // "Test"
printSum(3, 4);    // "7"
```

## 🔑 Func (mit Rückgabewert — LETZTER Typ = Rückgabetyp)

```csharp
// Keine Parameter → gibt int zurück
Func<int> random = () => new Random().Next(1, 100);

// int Parameter → gibt int zurück
Func<int, int> square = x => x * x;

// Zwei int Parameter → gibt int zurück
Func<int, int, int> add = (a, b) => a + b;

// string Parameter → gibt int zurück
Func<string, int> len = s => s.Length;

// Aufrufen
int n = random();       // z.B. 42
int s = square(5);      // 25
int r = add(3, 4);      // 7
int l = len("hello");   // 5
```

## 🔑 Predicate (gibt immer bool zurück)

```csharp
Predicate<int> isEven = x => x % 2 == 0;
Predicate<string> isEmpty = s => string.IsNullOrEmpty(s);

bool a = isEven(4);      // true
bool b = isEmpty("");     // true
```

## 🔑 Higher-Order Function (Delegate als Parameter)

```csharp
// Methode nimmt eine Funktion als Parameter
public static void ForEach<T>(List<T> list, Action<T> action)
{
    foreach (var item in list)
        action(item);
}

// Aufruf mit Lambda
var zahlen = new List<int> { 1, 2, 3 };
ForEach(zahlen, n => Console.WriteLine(n * n));
// Ausgabe: 1, 4, 9
```

```csharp
// Methode mit Func-Parameter
public static List<T> Filter<T>(List<T> list, Func<T, bool> predicate)
{
    var result = new List<T>();
    foreach (var item in list)
        if (predicate(item))
            result.Add(item);
    return result;
}

var gerade = Filter(zahlen, x => x % 2 == 0);
```

### ✏️ Grundaufgabe Delegates:
> **Schreibe eine Methode `ApplyToAll`, die eine `List<int>` und eine `Func<int, int>` nimmt und eine neue Liste zurückgibt, in der die Funktion auf jedes Element angewendet wurde.**

```csharp
public static List<int> ApplyToAll(List<int> list, Func<int, int> transform)
{
    var result = new List<int>();
    foreach (var item in list)
        result.Add(transform(item));
    return result;
}

// Test:
var numbers = new List<int> { 1, 2, 3, 4 };
var doubled = ApplyToAll(numbers, x => x * 2);      // [2, 4, 6, 8]
var squared = ApplyToAll(numbers, x => x * x);       // [1, 4, 9, 16]
```

---

# ═══════════════════════════════════════════
# TEIL 2: LINQ (bis OrderBy)
# ═══════════════════════════════════════════

## 🔑 Where (Filtern)

```csharp
var numbers = new List<int> { 1, 2, 3, 4, 5, 6, 7, 8 };

// Gerade Zahlen filtern
var even = numbers.Where(n => n % 2 == 0);
// → { 2, 4, 6, 8 }

// Zahlen größer als 5
var big = numbers.Where(n => n > 5);
// → { 6, 7, 8 }

// Kombination
var result = numbers.Where(n => n > 2 && n < 7);
// → { 3, 4, 5, 6 }
```

## 🔑 Select (Projizieren / Transformieren)

```csharp
var names = new List<string> { "Anna", "Bob", "Clara" };

// Nur die Länge
var lengths = names.Select(n => n.Length);
// → { 4, 3, 5 }

// In Großbuchstaben
var upper = names.Select(n => n.ToUpper());
// → { "ANNA", "BOB", "CLARA" }

// Anonymes Objekt
var info = names.Select(n => new { Name = n, Len = n.Length });
// → { {Name="Anna", Len=4}, ... }
```

## 🔑 OrderBy / OrderByDescending (Sortieren)

```csharp
var words = new List<string> { "banana", "apple", "cherry" };

// Alphabetisch aufsteigend
var sorted = words.OrderBy(w => w);
// → { "apple", "banana", "cherry" }

// Nach Länge absteigend
var byLength = words.OrderByDescending(w => w.Length);
// → { "banana", "cherry", "apple" }

// Zahlen sortieren
var nums = new List<int> { 5, 1, 9, 3 };
var asc = nums.OrderBy(n => n);           // { 1, 3, 5, 9 }
var desc = nums.OrderByDescending(n => n); // { 9, 5, 3, 1 }
```

## 🔑 Verketten (Chaining)

```csharp
var students = new List<Student>
{
    new Student { Name = "Anna",  Age = 22 },
    new Student { Name = "Bob",   Age = 17 },
    new Student { Name = "Clara", Age = 19 },
    new Student { Name = "Dan",   Age = 16 }
};

// Volljährige, nach Alter sortiert, nur Namen
var result = students
    .Where(s => s.Age >= 18)
    .OrderBy(s => s.Age)
    .Select(s => s.Name)
    .ToList();
// → { "Clara", "Anna" }
```

## 🔑 ToList() — Abfrage ausführen!

```csharp
// WICHTIG: Ohne ToList/foreach wird die Query NICHT ausgeführt!
var query = numbers.Where(n => n > 3); // Noch nicht ausgeführt!
var list = query.ToList();              // JETZT wird ausgeführt
```

## 🔑 Where mit eigenem Delegate

```csharp
Func<Student, bool> isTeenager = s => s.Age >= 13 && s.Age <= 19;

var teens = students.Where(isTeenager).ToList();
```

### ✏️ Grundaufgabe LINQ:
> **Gegeben eine `List<string>` mit Wörtern. Filtere alle Wörter mit mehr als 3 Buchstaben, sortiere sie alphabetisch, und gib sie als Großbuchstaben zurück.**

```csharp
var words = new List<string> { "hi", "hello", "hey", "goodbye", "yo", "world" };

var result = words
    .Where(w => w.Length > 3)
    .OrderBy(w => w)
    .Select(w => w.ToUpper())
    .ToList();
// → { "GOODBYE", "HELLO", "WORLD" }
```

---

# ═══════════════════════════════════════════
# TEIL 3: OBJECT-RELATIONAL IMPEDANCE MISMATCH
# ═══════════════════════════════════════════

## 🔑 Die 8 Mismatch-Typen (auswendig wissen!)

```
1. Strukturell     → Objekte = Graphen, Tabellen = Gitter
2. Identität       → ReferenceEquals vs. Primary Key
3. Beziehungen     → Referenzen/Listen vs. Foreign Keys/Join-Tabellen
4. Vererbung       → Klassenhierarchie vs. Tabellen-Strategien
5. Typen           → CLR-Typen (decimal, bool) vs. SQL-Typen (DECIMAL, BIT)
6. Kapselung       → Objekte haben Verhalten, Tabellen nur Daten
7. Abfragen        → LINQ (komponierbar) vs. SQL (set-basiert)
8. Transaktionen   → Unit of Work vs. einzelne SQL-Statements
```

## 🔑 Vererbungs-Strategien (Code können!)

### Single Table Inheritance (STI / TPH)
```sql
-- EINE Tabelle für alle Typen, Discriminator-Spalte unterscheidet
CREATE TABLE Person (
  Id INT PRIMARY KEY,
  Name NVARCHAR(80) NOT NULL,
  Type NVARCHAR(20) NOT NULL,   -- "Student" oder "Teacher"
  Semester INT NULL,             -- nur für Student
  Subject NVARCHAR(50) NULL      -- nur für Teacher
);
-- ✅ weniger Joins  ❌ viele NULL-Spalten
```

### Class Table Inheritance (CTI / TPT)
```sql
-- Basistabelle + eine Tabelle PRO Subklasse
CREATE TABLE Person (
  Id INT PRIMARY KEY,
  Name NVARCHAR(80) NOT NULL
);
CREATE TABLE Student (
  Id INT PRIMARY KEY REFERENCES Person(Id),
  Semester INT NOT NULL
);
CREATE TABLE Teacher (
  Id INT PRIMARY KEY REFERENCES Person(Id),
  Subject NVARCHAR(50) NOT NULL
);
-- ✅ normalisiert  ❌ braucht Joins
```

## 🔑 Was ein ORM tun muss (können erklären!)

```
- Klassen ↔ Tabellen mappen
- Abfragen übersetzen (LINQ → SQL)
- Materialization: Zeilen → Objekte (inkl. Identity Map)
- Change Tracking: Änderungen an Objekten erkennen
- Unit of Work: SaveChanges() → INSERT/UPDATE/DELETE in Transaktion
```

### ✏️ Grundaufgabe ORIM:
> **Erkläre den strukturellen Mismatch anhand eines Beispiels mit Student und Address.**

**Musterantwort:** In C# hat ein `Student`-Objekt eine direkte Referenz auf ein `Address`-Objekt (`student.Address`). In der Datenbank gibt es keine Referenzen — stattdessen werden die Daten entweder in einer eigenen `Address`-Tabelle mit Foreign Key auf `Student` gespeichert (normalisiert) oder als zusätzliche Spalten direkt in der `Student`-Tabelle (denormalisiert). Der ORM muss entscheiden wie er die Objekte aufteilt/zusammenführt und Joins durchführen, um den Objektgraphen wiederherzustellen.

---

# ═══════════════════════════════════════════
# TEIL 4: USING EF CORE (Setup-Schritte)
# ═══════════════════════════════════════════

## 🔑 Befehle auswendig können!

```bash
# 1. EF Tool installieren
dotnet tool install --global dotnet-ef

# 2. Packages installieren (alle 3!)
dotnet add package Microsoft.EntityFrameworkCore
dotnet add package Microsoft.EntityFrameworkCore.Design
dotnet add package Pomelo.EntityFrameworkCore.MySql

# 3. Migration erstellen
dotnet ef migrations add InitialCreate

# 4. Datenbank aktualisieren
dotnet ef database update

# Weitere nützliche Befehle:
dotnet ef migrations list       # Alle Migrationen anzeigen
dotnet ef migrations remove     # Letzte Migration entfernen
dotnet ef database drop -f      # DB löschen
```

## 🔑 Minimale Entity

```csharp
public class User
{
    public int Id { get; set; }           // → PK per Konvention
    public string Name { get; set; } = "";
}
```

## 🔑 Minimaler DbContext

```csharp
using Microsoft.EntityFrameworkCore;

public class AppDbContext : DbContext
{
    private const string CONN =
        "server=localhost;port=3306;database=mydb;user=root;password=1234";

    public DbSet<User> Users { get; set; }

    protected override void OnConfiguring(DbContextOptionsBuilder options)
        => options.UseMySql(CONN, ServerVersion.AutoDetect(CONN));
}
```

## 🔑 Context verwenden

```csharp
using var db = new AppDbContext();

// Alle User-Namen abfragen
List<string> names = db.Users.Select(u => u.Name).ToList();

// User hinzufügen
db.Users.Add(new User { Name = "Max" });
db.SaveChanges();
```

### ✏️ Grundaufgabe EF Core:
> **Schreibe eine Entity `Product` mit Id, Name und Price, und einen passenden DbContext.**

```csharp
public class Product
{
    public int Id { get; set; }
    public string Name { get; set; } = "";
    public decimal Price { get; set; }
}

public class ShopContext : DbContext
{
    private const string CONN = "server=localhost;database=shop;user=root;password=1234";

    public DbSet<Product> Products { get; set; }

    protected override void OnConfiguring(DbContextOptionsBuilder options)
        => options.UseMySql(CONN, ServerVersion.AutoDetect(CONN));
}
```

---

# ═══════════════════════════════════════════
# TEIL 5: ENTITY FRAMEWORK (bis Fluent API 3)
# ═══════════════════════════════════════════

## 🔑 Annotations — alle wichtigen auf einen Blick

```csharp
[Table("PRODUCTS")]                                    // Tabellenname
public class Product
{
    [Key]                                               // Primary Key
    [Column("PRODUCT_ID")]                              // Spaltenname
    [DatabaseGenerated(DatabaseGeneratedOption.Identity)]// Auto-Increment
    public int Id { get; set; }

    [Required]                                          // NOT NULL
    [StringLength(100)]                                 // max 100 Zeichen
    [Column("NAME", TypeName = "VARCHAR(100)")]         // Spalte + Typ
    public string Name { get; set; }

    [Required]
    [Column("PRICE", TypeName = "DECIMAL(5,2)")]
    public decimal Price { get; set; }

    [NotMapped]                                         // NICHT in DB
    public DateTime LoadedAt { get; set; }
}
```

## 🔑 Fluent API — die 3 wichtigsten Patterns

### Fluent API (1): Properties konfigurieren
```csharp
protected override void OnModelCreating(ModelBuilder builder)
{
    builder.Entity<Product>()
        .ToTable("PRODUCTS");

    builder.Entity<Product>()
        .Property(p => p.Name)
        .HasColumnName("NAME")
        .HasColumnType("VARCHAR(100)")
        .IsRequired();
}
```

### Fluent API (2): Primary Key
```csharp
protected override void OnModelCreating(ModelBuilder builder)
{
    builder.Entity<Product>()
        .HasKey(p => p.Id);

    builder.Entity<Product>()
        .Property(p => p.Id)
        .ValueGeneratedOnAdd();  // Auto-Increment
}
```

### Fluent API (3): Index (Unique)
```csharp
protected override void OnModelCreating(ModelBuilder builder)
{
    builder.Entity<Product>()
        .HasIndex(p => p.Name)
        .IsUnique(true);
}
```

## 🔑 DbContext mit DbSet registrieren

```csharp
public class ShopContext : DbContext
{
    // Entities registrieren = DbSet-Property anlegen
    public DbSet<Product> Products { get; set; }
    public DbSet<Category> Categories { get; set; }

    protected override void OnConfiguring(DbContextOptionsBuilder options)
        => options.UseMySql(CONN, ServerVersion.AutoDetect(CONN));

    protected override void OnModelCreating(ModelBuilder builder)
    {
        // Fluent API Konfiguration hier
        builder.Entity<Product>()
            .ToTable("PRODUCTS")
            .HasIndex(p => p.Name)
            .IsUnique(true);
    }
}
```

### ✏️ Grundaufgabe Entity Framework:
> **Schreibe eine Entity `Student` mit Annotations: Tabelle "STUDENTS", Id als Auto-Increment PK, Name als NOT NULL VARCHAR(80), Email als NOT NULL mit Unique Index (Fluent API).**

```csharp
[Table("STUDENTS")]
public class Student
{
    [Key]
    [DatabaseGenerated(DatabaseGeneratedOption.Identity)]
    [Column("STUDENT_ID")]
    public int Id { get; set; }

    [Required]
    [Column("NAME", TypeName = "VARCHAR(80)")]
    public string Name { get; set; } = "";

    [Required]
    [Column("EMAIL", TypeName = "VARCHAR(120)")]
    public string Email { get; set; } = "";
}

public class SchoolContext : DbContext
{
    public DbSet<Student> Students { get; set; }

    protected override void OnModelCreating(ModelBuilder builder)
    {
        builder.Entity<Student>()
            .HasIndex(s => s.Email)
            .IsUnique(true);
    }
}
```

---

# ═══════════════════════════════════════════
# SCHNELLREFERENZ: Was muss ich GARANTIERT können?
# ═══════════════════════════════════════════

```
DELEGATES:
  ☐ delegate-Keyword verwenden
  ☐ Action, Func, Predicate unterscheiden
  ☐ Lambda-Ausdrücke schreiben
  ☐ Higher-Order Function erklären + schreiben

LINQ:
  ☐ Where (filtern)
  ☐ Select (projizieren)
  ☐ OrderBy / OrderByDescending
  ☐ Verketten (Chaining)
  ☐ Deferred Execution erklären
  ☐ ToList() zum Ausführen

ORIM:
  ☐ Definition erklären
  ☐ Mind. 4 Mismatch-Typen nennen + erklären
  ☐ STI vs CTI erklären
  ☐ ORM Vor-/Nachteile nennen

EF CORE SETUP:
  ☐ 3 NuGet Packages kennen
  ☐ dotnet ef Befehle (migrations add, database update)
  ☐ Minimalen DbContext schreiben können

ENTITY FRAMEWORK:
  ☐ Annotations: [Table], [Key], [Column], [Required], [NotMapped]
  ☐ Fluent API: ToTable, Property, HasColumnName, HasColumnType, IsRequired
  ☐ Fluent API: HasKey, ValueGeneratedOnAdd
  ☐ Fluent API: HasIndex, IsUnique
  ☐ DbSet<T> für Entity-Registrierung
  ☐ OnModelCreating überschreiben
```
