# Entity Framework — Vollständige Zusammenfassung (bis DbContext - Fluent API (3))

> **ACHTUNG:** Für den Test ist nur der Stoff bis inklusive "DbContext - Fluent API (3)" relevant!

---

## 1. Object Relational Mapping (ORM)

- **Objektorientierte Programmiersprachen** kapseln Daten in Objekten
- **Relationale Datenbanken** basieren auf dem mathematischen Konzept der relationalen Algebra
- Diese konzeptuelle Diskrepanz heißt **Object Relational Impedance Mismatch**

**ORM** = Programmiertechnik, die **zwischen Daten in relationalen Datenbanken** und **Objekten in OO-Sprachen** konvertiert.

**Entity Framework Core** ist eine Implementierung eines ORM für .NET.

---

## 2. Grundlegende Techniken (Basic Techniques)

| OO-Konzept | Relationales Konzept |
|-----------|---------------------|
| **Klassen** | Tabellen |
| **Ein Objekt** | Eine Zeile in einer DB-Tabelle |
| **Properties** | Spalten einer Tabelle |
| **Identität eines Objekts** | Primary Key |
| **Dateneinträge + Foreign Keys** | Objekte + Referenzen |

Beim **Schreiben** in die DB wird die Konvertierung in **umgekehrter Richtung** durchgeführt.

---

## 3. Entity

- Ein **Entity** ist ein Objekt, das in eine Datenbank gespeichert werden kann
- Um ein Objekt als Entity zu verwenden, muss die Klasse im **Database Context** der Anwendung **registriert** werden

---

## 4. Entity - Default Mapping

Wenn keine weiteren Informationen gegeben werden, versucht EF zu **erraten**, wie die Entity gemappt wird:

```csharp
public class Dish {
    public int Id { get; set; }
    public string Name { get; set; }
    public string Description { get; set; }
    public float Price { get; set; }
}
```

Wird zu:

```sql
CREATE TABLE DISH (
    ID INT NOT NULL,
    NAME VARCHAR,
    DESCRIPTION VARCHAR,
    PRICE DECIMAL,
    PRIMARY KEY (ID)
)
```

---

## 5. Entity - Define Mapping

Entity Framework verwendet **2 Techniken** zur Definition des Mappings:

1. **Annotations** (C# Attributes)
2. **Fluent API** (C# Methodenaufrufe)

---

## 6. Annotations (C# Attributes)

### 6.1 `[Table]` — Tabellenname festlegen

```csharp
[Table("DISHES")]
[Comment("Dish Entity")] // optional
public class Dish {
    public int Id { get; set; }
    // ...
}
```

### 6.2 `[Required]` — NOT NULL Constraint

Properties mit `[Required]` bekommen ein **NOT NULL Constraint** in der DB:

```csharp
[Table("DISHES")]
public class Dish {
    public int Id { get; set; }

    [Required]
    public string Name { get; set; }

    [Required]
    public string Description { get; set; }

    [Required]
    public float Price { get; set; }
}
```

### 6.3 `[NotMapped]` — Property NICHT in die DB mappen

```csharp
[Table("DISHES")]
public class Dish {
    public int Id { get; set; }
    // ...
    [NotMapped]
    public DateTime LoadedFromDatabase { get; set; }
}
```

### 6.4 `[Column]` — Spaltenname und Datentyp festlegen

```csharp
[Table("DISHES")]
public class Dish {
    [Column("DISH_ID")]
    public int Id { get; set; }

    [Required]
    [Column("NAME", TypeName="VARCHAR(100)")]
    public string Name { get; set; }

    [Column("DESCRIPTION", TypeName="VARCHAR(255)")]
    public string Description { get; set; }

    [Required]
    [Column("PRICE", TypeName="DECIMAL(5,2)")]
    public float Price { get; set; }
}
```

### 6.5 `[Key]` — Primary Key markieren

Per Default wird eine Property namens `Id` oder `<Klassenname>Id` (z.B. `DishId`) als Primary Key verwendet.

```csharp
[Table("DISHES")]
public class Dish {
    [Column("DISH_ID")]
    [Key]
    [DatabaseGenerated(DatabaseGeneratedOption.Identity)]
    public int Id { get; set; }

    [Required, StringLength(100)]
    [Column("NAME")]
    public string Name { get; set; }

    [Required]
    [Column("PRICE", TypeName="DECIMAL(5,2)")]
    public float Price { get; set; }
}
```

Erzeugt:
```sql
CREATE TABLE DISHES (
    DISH_ID INT NOT NULL AUTO INCREMENT,
    NAME VARCHAR(100) NOT NULL,
    PRICE DECIMAL(5,2) NOT NULL,
    PRIMARY KEY (DISH_ID)
)
```

### Übersicht aller Annotations:

| Annotation | Beschreibung |
|-----------|-------------|
| `[Table("NAME")]` | Tabellenname festlegen |
| `[Column("NAME")]` | Spaltenname festlegen |
| `[Column("NAME", TypeName="...")]` | Spaltenname + SQL-Datentyp |
| `[Key]` | Primary Key |
| `[Required]` | NOT NULL |
| `[NotMapped]` | Nicht in DB mappen |
| `[DatabaseGenerated(...)]` | Auto-Generierung (Identity, Computed, None) |
| `[StringLength(n)]` | Maximale Stringlänge |
| `[Comment("...")]` | Kommentar zur Tabelle/Spalte |

---

## 7. DbContext

Der **DbContext** ist die **zentrale Schnittstelle** zur Kommunikation mit der Datenbank bei Entity Framework.

Die DbContext-Klasse wird verwendet, um den **Object Relational Impedance Mismatch** aufzulösen.

---

## 8. DbContext - Entities registrieren

Klassen, die in die DB gemappt werden sollen, müssen **zuerst registriert** werden.

Das Registrieren geschieht durch eine **Property vom Typ `DbSet<T>`**:

```csharp
public class CookbookContext : DbContext {
    // Klasse als Entity registrieren
    public DbSet<Dish> Dishes { get; set; }

    public CookbookContext(
        DbContextOptions<CookbookContext> options)
        : base(options) {
        // ...
    }
}
```

---

## 9. DbContext - Entities konfigurieren

Der DbContext kann auch verwendet werden, um Entities zu **konfigurieren** (= Mapping definieren).

Entities können **komplett im DbContext** definiert werden, **ohne Annotations** zu verwenden → dies geschieht über die **Fluent API**.

---

## 10. DbContext - Fluent API

### Fluent API (1): Properties konfigurieren

```csharp
public class CookbookContext : DbContext {
    // ...
    protected override void OnModelCreating(
        ModelBuilder builder) {
        builder.Entity<Dish>()
            .ToTable("DISHES")
            .Property(d => d.Name)
            .HasColumnName("TITLE")
            .HasColumnType("VARCHAR(50)")
            .IsRequired();

        builder.Entity<Dish>()
            .Property(d => d.Description)
            // ...
    }
}
```

### Fluent API (2): Primary Key konfigurieren

```csharp
public class CookbookContext : DbContext {
    protected override void OnModelCreating(
        ModelBuilder builder) {
        builder.Entity<Dish>()
            .HasKey(d => d.Id)
            .ValueGeneratedOnAdd();
    }
}
```

### Fluent API (3): Index erstellen

```csharp
public class CookbookContext : DbContext {
    protected override void OnModelCreating(
        ModelBuilder builder) {
        builder.Entity<Dish>()
            .HasIndex(d => d.Name)
            .IsUnique(true);
    }
}
```

### Übersicht Fluent API Methoden:

| Methode | Beschreibung |
|---------|-------------|
| `.ToTable("NAME")` | Tabellenname festlegen |
| `.Property(d => d.Name)` | Property auswählen |
| `.HasColumnName("NAME")` | Spaltenname festlegen |
| `.HasColumnType("VARCHAR(50)")` | SQL-Datentyp festlegen |
| `.IsRequired()` | NOT NULL |
| `.HasKey(d => d.Id)` | Primary Key festlegen |
| `.ValueGeneratedOnAdd()` | Auto-Increment |
| `.HasIndex(d => d.Name)` | Index erstellen |
| `.IsUnique(true)` | Unique-Constraint |

---

## Annotations vs. Fluent API — Vergleich

| Aspekt | Annotations | Fluent API |
|--------|------------|-----------|
| **Wo** | Direkt an der Entity-Klasse | In `OnModelCreating()` im DbContext |
| **Syntax** | `[Attribute]` | Methodenverkettung |
| **Vorteil** | Einfach, direkt sichtbar | Mächtiger, mehr Optionen |
| **Nachteil** | Weniger Optionen | Nicht direkt an der Klasse sichtbar |

### Beispiel-Vergleich:

**Annotations:**
```csharp
[Table("DISHES")]
public class Dish {
    [Key]
    [Column("DISH_ID")]
    [DatabaseGenerated(DatabaseGeneratedOption.Identity)]
    public int Id { get; set; }

    [Required]
    [Column("TITLE", TypeName="VARCHAR(50)")]
    public string Name { get; set; }
}
```

**Fluent API:**
```csharp
protected override void OnModelCreating(ModelBuilder builder) {
    builder.Entity<Dish>()
        .ToTable("DISHES");

    builder.Entity<Dish>()
        .HasKey(d => d.Id)
        .ValueGeneratedOnAdd();

    builder.Entity<Dish>()
        .Property(d => d.Id)
        .HasColumnName("DISH_ID");

    builder.Entity<Dish>()
        .Property(d => d.Name)
        .HasColumnName("TITLE")
        .HasColumnType("VARCHAR(50)")
        .IsRequired();
}
```

---

## Zusammenfassung

| Konzept | Beschreibung |
|---------|-------------|
| **Entity** | Objekt das in die DB gespeichert werden kann |
| **Default Mapping** | EF errät das Mapping (Id → PK, Klassenname → Tabellenname) |
| **Annotations** | C# Attributes für Mapping-Konfiguration (`[Table]`, `[Column]`, `[Key]`, `[Required]`, `[NotMapped]`) |
| **Fluent API** | Methodenaufrufe in `OnModelCreating()` für Mapping-Konfiguration |
| **DbContext** | Zentrale Klasse für DB-Kommunikation |
| **DbSet\<T\>** | Registriert eine Entity-Klasse und repräsentiert die Tabelle |
| **OnModelCreating()** | Methode im DbContext für Fluent API Konfiguration |
