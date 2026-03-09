# Object-Relational Impedance Mismatch (ORIM) — Vollständige Zusammenfassung

## Lernziele

Nach diesem Thema solltest du erklären können:
- Warum OO-Daten und relationale Datenbank-Daten **nicht perfekt zusammenpassen**
- Die **Haupttypen der Mismatches** (Struktur, Identität, Beziehungen, Vererbung, Typen, Abfragen, Transaktionen)
- Was ein **ORM-Mapper intern tun muss** (Query Translation, Materialization, Change Tracking, Unit of Work)
- **Vor- und Nachteile** eines ORMs

---

## 1. Die große Idee

Objektorientierte Programme und relationale Datenbanken lösen **verschiedene Probleme**:

| OO-Welt | Relationale Welt |
|---------|-----------------|
| Reiche Objekte, Verhalten | Tabellen, Zeilen, Spalten |
| Graphen von Referenzen | Set-basierte Operationen |
| Vererbung, Kapselung | Joins, Normalisierung |

> **Object-Relational Impedance Mismatch:** Die **Reibung**, die entsteht, wenn man einen Objektgraphen in einem relationalen Modell darstellen will.

---

## 2. Beispiel-Domäne: Schule

### OO-Sicht (Klassen und Referenzen):
- `Student` hat `FirstName`, `LastName`, eine `Address`-Referenz und eine `List<Enrollment>`
- `Address` hat `Street`, `City`, `Zip`
- `Course` hat `Title`, `Credits`
- `Enrollment` hat Referenzen auf `Student` und `Course`, plus `EnrolledAt` und `Grade`

### Relationale Sicht (Tabellen und Foreign Keys):
- `STUDENT`-Tabelle (StudentId PK, FirstName, LastName)
- `ADDRESS`-Tabelle (StudentId PK/FK, Street, City, Zip)
- `COURSE`-Tabelle (CourseId PK, Title, Credits)
- `ENROLLMENT`-Tabelle (StudentId PK/FK, CourseId PK/FK, EnrolledAt, Grade)

---

## 3. Die Mismatch-Typen

### 3.1 Struktureller Mismatch: Objekte sind Graphen, Tabellen sind Gitter

**Problem:** In C# ist `Student.Address` eine **Referenz** auf ein `Address`-Objekt. In SQL wird `Address` in einer **eigenen Tabelle** (normalisiert) oder als **Spalten in Student** (denormalisiert) gespeichert.

```csharp
// OO-Code
public sealed class Student
{
    public int Id { get; init; }
    public string FirstName { get; set; } = "";
    public string LastName  { get; set; } = "";
    public Address Address  { get; set; } = new();
}

public sealed class Address
{
    public string Street { get; set; } = "";
    public string City   { get; set; } = "";
    public string Zip    { get; set; } = "";
}
```

```sql
-- Relationales Schema (normalisiert)
CREATE TABLE Student (
  StudentId   INT PRIMARY KEY,
  FirstName   NVARCHAR(50) NOT NULL,
  LastName    NVARCHAR(50) NOT NULL
);

CREATE TABLE Address (
  StudentId   INT PRIMARY KEY,
  Street      NVARCHAR(80) NOT NULL,
  City        NVARCHAR(60) NOT NULL,
  Zip         NVARCHAR(12) NOT NULL,
  CONSTRAINT FK_Address_Student FOREIGN KEY (StudentId) 
    REFERENCES Student(StudentId)
);
```

**Was der Mapper tun muss:**
- Entscheiden, wie Objekte ↔ Zeilen **aufgeteilt/zusammengeführt** werden
- **Joins** durchführen, um den Objektgraphen wiederherzustellen
- **Duplikate vermeiden**, wenn mehrere Zeilen ein Objekt darstellen

---

### 3.2 Identitäts-Mismatch: Objektidentität vs. Primary Keys

| OO | Relational |
|----|-----------|
| Zwei Referenzen → gleiches Objekt (`ReferenceEquals`) | Identität durch Primary Keys |
| Identität im Speicher | Gleichheit basiert auf Werten/Keys |

**Problem:** Bei einem Join kann dieselbe Student-Zeile **mehrfach** erscheinen:

```sql
SELECT s.StudentId, s.FirstName, e.CourseId, e.EnrolledAt
FROM Student s
JOIN Enrollment e ON e.StudentId = s.StudentId
WHERE s.StudentId = 1;
```

| StudentId | FirstName | CourseId | EnrolledAt |
|-----------|-----------|----------|------------|
| 1 | Ada | 10 | 2026-01-10 |
| 1 | Ada | 12 | 2026-01-15 |

**Was der Mapper tun muss:**
- Erkennen, dass `StudentId = 1` **derselbe Student** ist
- **Ein** `Student`-Objekt erstellen und **mehrere** Enrollments anhängen
- Oft wird eine **Identity Map** (Cache nach PK) verwendet:

```csharp
// Konzeptuelle Identity Map
var studentCache = new Dictionary<int, Student>();

Student GetOrCreateStudent(int studentId, Func<Student> factory)
{
    if (!studentCache.TryGetValue(studentId, out var s))
    {
        s = factory();
        studentCache[studentId] = s;
    }
    return s;
}
```

---

### 3.3 Beziehungs-Mismatch: Referenzen vs. Foreign Keys + Join-Tabellen

| OO | Relational |
|----|-----------|
| `student.Enrollments.Add(...)` | Foreign Keys nötig |
| Einfache Referenzen | Manchmal Join-Tabelle (m:n) |

**Many-to-Many Beispiel:**
- OO: `Student.Courses` könnte `List<Course>` sein
- Relational: Man braucht `Enrollment(StudentId, CourseId, ...)`

**Was der Mapper tun muss:**
- Beziehungen als Collections/Referenzen im Code darstellen
- Sie auf **Foreign Keys / Join-Tabellen** in SQL abbilden
- Verwandte Daten laden:
  - **Eager** (jetzt joinen)
  - **Lazy** (bei Zugriff laden)
  - **Explicit** (auf Anfrage laden)

---

### 3.4 Vererbungs-Mismatch: Klassenhierarchien vs. Tabellen

OO nutzt Vererbung natürlich. **SQL-Tabellen nicht.**

```csharp
public abstract class Person
{
    public int Id { get; init; }
    public string Name { get; set; } = "";
}

public sealed class Student : Person
{
    public int Semester { get; set; }
}

public sealed class Teacher : Person
{
    public string Subject { get; set; } = "";
}
```

#### Strategie A: Single Table Inheritance (STI)
Eine Tabelle mit einer **Discriminator-Spalte**:

```sql
CREATE TABLE Person (
  PersonId INT PRIMARY KEY,
  Name NVARCHAR(80) NOT NULL,
  Kind NVARCHAR(20) NOT NULL,        -- "Student" oder "Teacher"
  Semester INT NULL,
  Subject NVARCHAR(50) NULL
);
```
✅ Weniger Joins | ❌ Viele nullable Spalten

#### Strategie B: Class Table Inheritance (CTI)
Basistabelle + eine Tabelle **pro Subklasse**:

```sql
CREATE TABLE Person (
  PersonId INT PRIMARY KEY,
  Name NVARCHAR(80) NOT NULL
);

CREATE TABLE Student (
  PersonId INT PRIMARY KEY,
  Semester INT NOT NULL,
  FOREIGN KEY (PersonId) REFERENCES Person(PersonId)
);

CREATE TABLE Teacher (
  PersonId INT PRIMARY KEY,
  Subject NVARCHAR(50) NOT NULL,
  FOREIGN KEY (PersonId) REFERENCES Person(PersonId)
);
```
✅ Normalisiert, starke Constraints | ❌ Queries brauchen Joins

**Was der Mapper tun muss:**
- Entscheiden, welche Strategie das Schema verwendet
- Zeilen auf den **korrekten Laufzeittyp** zurückmappen (`Student` vs `Teacher`)
- Korrekte INSERT/UPDATE für Multi-Tabellen-Fälle generieren

---

### 3.5 Typ-Mismatch: CLR-Typen vs. SQL-Typen

Manche Typen passen gut: `int` ↔ `INT`, `string` ↔ `NVARCHAR`

Manche brauchen Entscheidungen:
- `DateTime` vs `datetime2` / Zeitzonen
- `decimal` Precision/Scale
- `bool` vs `bit`
- Enums als `int` oder `string`
- Collections (z.B. `List<string>`) → keine einzelne Spalte in normalisiertem Schema

**Was der Mapper tun muss:**
- Mapping-Tabelle definieren: CLR-Typ → SQL-Typ
- Manchmal Konvertierungen beim Lesen/Schreiben
- **Nulls** handhaben (`string?`, `int?`) ↔ `NULL`

---

### 3.6 Kapselungs-Mismatch: Verhalten vs. Daten

Objekte haben oft **Verhalten und Invarianten**:
```csharp
public sealed class BankAccount
{
    public int Id { get; init; }
    public decimal Balance { get; private set; }

    public void Deposit(decimal amount)
    {
        if (amount <= 0) 
            throw new ArgumentOutOfRangeException(nameof(amount));
        Balance += amount;
    }
}
```

Aber eine Tabelle hat **nur Werte**:
```sql
CREATE TABLE BankAccount (
  AccountId INT PRIMARY KEY,
  Balance DECIMAL(18,2) NOT NULL
);
```

**Was der Mapper tun muss:**
- Objekte **hydratisieren** ohne Invarianten zu brechen
- Private Felder setzen / Reflection nutzen / Factory-Methoden verwenden

---

### 3.7 Abfrage-Mismatch: LINQ ist komponierbar, SQL ist set-basiert

```csharp
IQueryable<Student> students = repo.Students;

var q =
    students
        .Where(s => s.LastName.StartsWith("S"))
        .Select(s => new { s.Id, Full = s.FirstName + " " + s.LastName })
        .OrderBy(x => x.Full)
        .Take(10);
```

**Was der Mapper tun muss:**
- Abfrage als **Expression Tree** erfassen
- Unterstützte Operationen in SQL übersetzen:
  - `Where` → `WHERE`
  - `Select` → `SELECT`
  - `OrderBy` → `ORDER BY`
  - `Take` → `TOP` / `LIMIT`
- Parameter sicher handhaben (SQL Injection vermeiden)
- Zeilen zu Objekten/Projektionen mappen

**Generiertes SQL:**
```sql
SELECT TOP (10)
  s.StudentId AS Id,
  (s.FirstName + N' ' + s.LastName) AS Full
FROM Student s
WHERE s.LastName LIKE N'S%'
ORDER BY Full;
```

> ⚠️ Wenn der Mapper etwas **nicht übersetzen kann**, wird er entweder einen **Fehler werfen** oder es **im Speicher** ausführen (manchmal teuer!).

---

### 3.8 Transaktions- & Concurrency-Mismatch

| DB | OO-App |
|----|--------|
| Jedes Statement ist unabhängig (ohne Transaktion) | "Mehrere Änderungen, dann einmal speichern" |
| | "Entweder alle Änderungen erfolgreich, oder keine" |

**Was der Mapper tun muss:**
- **Änderungen tracken** (Change Tracking)
- SQL-Befehle (INSERT/UPDATE/DELETE) beim Speichern berechnen
- In einer **Transaktion** wrappen (falls nötig)
- **Concurrency** handhaben (Last-Write-Wins oder Optimistic Concurrency mit Versionsspalte)

---

## 4. Was ein ORM ist (konzeptuell)

Ein ORM bietet normalerweise:
- **Mapping** zwischen Klassen und Tabellen (Metadaten)
- **Abfragen** via zusammensetzbaren APIs (oft LINQ-ähnlich)
- **Materialization** (Zeilen → Objekte), inkl. Identität und Beziehungen
- **Change Tracking**
- **Unit of Work** (`SaveChanges()`-Konzept)
- **Transaktionsintegration**
- **Migrations/Schema-Tools** (optionales Feature)

### Vorteile eines ORMs:
- **Produktivität:** Weniger handgeschriebenes SQL für CRUD-Operationen
- **Konsistenz:** Eine Mapping-Schicht für die gesamte Anwendung
- **Komponierbarkeit:** Query-Building mit wiederverwendbaren Teilen (LINQ-Stil)
- **Sicherheit:** Parameter standardmäßig → weniger SQL Injection Risiko
- **Refactoring:** Properties/Klassen umbenennen und Mappings aktualisieren

### Nachteile/Risiken eines ORMs:
- **Versteckte Komplexität:** SQL passiert immer noch — nur nicht sichtbar
- **Performance-Fallen:** Versehentliche große Joins, Client-seitige Auswertung
- **Abstractions-Leaks:** Man muss relationale Konzepte trotzdem verstehen
- **Schema-Kontrolle:** Manche ORMs drängen zu bestimmten Schema-Formen
- **Debugging:** Schwerer nachzuvollziehen "warum dieses SQL?"

---

## 5. Zusammenfassung-Checkliste: Was ein ORM überbrücken muss

| Gap | OO ↔ Relational |
|-----|-----------------|
| **Struktur** | Graphen ↔ Tabellen |
| **Identität** | Objekt-Identität ↔ Primary Keys |
| **Beziehungen** | Referenzen/Collections ↔ Foreign Keys/Join-Tabellen |
| **Vererbung** | Klassenhierarchien ↔ Tabellen-Strategien (STI, CTI) |
| **Typen** | CLR-Typen ↔ SQL-Typen |
| **Abfragen** | Komponierbare Queries ↔ Übersetzbares SQL |
| **Transaktionen** | Unit-of-Work ↔ Transaktionen & Concurrency |

> **Wenn du diese Mismatches verstehst, wird das Lernen eines spezifischen ORMs viel einfacher — du weißt, welches Problem jedes Feature löst.**
