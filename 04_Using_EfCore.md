# Using EF Core — Vollständige Zusammenfassung

## EF Core + MySQL (Code First) — Cheat Sheet

---

## 0. Voraussetzungen

- **.NET SDK** installiert (prüfen mit `dotnet --info`)
- Ein **MySQL-Server**, mit dem man sich verbinden kann

---

## 1. EF CLI Tool installieren (`dotnet-ef`)

Das EF CLI Tool wird für **Migrations-Befehle** benötigt:

```bash
dotnet tool install --global dotnet-ef

# Später updaten wenn nötig:
dotnet tool update --global dotnet-ef
```

**Überprüfen:**
```bash
dotnet ef --version
```

---

## 2. NuGet Packages installieren (EF Core + MySQL)

Empfohlener Provider: **`Pomelo.EntityFrameworkCore.MySql`**

```bash
dotnet add package Microsoft.EntityFrameworkCore
dotnet add package Microsoft.EntityFrameworkCore.Design
dotnet add package Pomelo.EntityFrameworkCore.MySql
```

> **`Microsoft.EntityFrameworkCore.Design`** wird für das **Migrations-Tooling** benötigt.

> Stand 2026-02-27: `Pomelo.EntityFrameworkCore.MySql` Version `9.0.0` benötigt `Microsoft.EntityFrameworkCore` und `Microsoft.EntityFrameworkCore.Design` in Version `9.0.13`.

---

## 3. Einfache Entity + DbContext erstellen (Default Mapping)

### Entity erstellen (`User.cs`):

```csharp
public class User
{
    public int Id { get; set; }              // Standard-PK per Konvention
    public string Name { get; set; } = "";   // Standard String-Mapping
}
```

### DbContext erstellen (`AppDbContext.cs`):

```csharp
using Microsoft.EntityFrameworkCore;
using Microsoft.Extensions.Logging;

public class AppDbContext : DbContext
{
    private const string CONNECTION_STRING =
    "server=localhost;port=3306;database=yourdb;user=youruser;password=yourpassword";

    public DbSet<User> Users { get; set; }; // DbSet für die Entity

    protected override void OnConfiguring(DbContextOptionsBuilder options)
        => options.UseMySql(
                CONNECTION_STRING,
                ServerVersion.AutoDetect(CONNECTION_STRING))
            .LogTo(Console.WriteLine, LogLevel.Information) // SQL loggen
            .EnableSensitiveDataLogging() // Parameter-Werte anzeigen (nur Dev!)
            .EnableDetailedErrors();
}
```

### Default-Konventionen (ohne Attributes/Fluent Mapping):
- **`Id`** oder **`<TypeName>Id`** wird automatisch als **Primary Key** erkannt
- **Tabellenname** entspricht üblicherweise dem **`DbSet`-Namen** (z.B. `Users`)

---

## 4. Erste Migration erstellen

Vom **Projektverzeichnis** (das mit der `.csproj`):

```bash
dotnet ef migrations add InitialCreate
```

Nützliche Flags:
```bash
# Wenn Startup-Projekt und DbContext-Projekt verschieden sind:
dotnet ef migrations add InitialCreate --project ./DataProject --startup-project ./ConsoleProject
```

---

## 5. Migrationen auf die Datenbank anwenden

```bash
dotnet ef database update
```

---

## 6. Nützliche EF CLI Befehle

```bash
dotnet ef dbcontext info                 # Info über den DbContext
dotnet ef dbcontext list                 # Alle DbContexts auflisten
dotnet ef migrations list                # Alle Migrationen auflisten
dotnet ef migrations remove              # Letzte Migration entfernen (wenn nicht applied)
dotnet ef database drop -f               # Datenbank löschen (GEFÄHRLICH!)
```

---

## 7. Context in der App verwenden

```csharp
using var dbContext = new AppDbContext();
List<string> userNames = dbContext
    .Users
    .Select(u => u.Name)
    .ToList();
```

---

## Zusammenfassung: Workflow

| Schritt | Befehl/Aktion |
|---------|--------------|
| 1. EF Tool installieren | `dotnet tool install --global dotnet-ef` |
| 2. Packages installieren | `dotnet add package ...` (3 Packages) |
| 3. Entity-Klasse erstellen | Klasse mit `Id`-Property erstellen |
| 4. DbContext erstellen | Von `DbContext` erben, `DbSet<T>` definieren, `OnConfiguring` überschreiben |
| 5. Migration erstellen | `dotnet ef migrations add <Name>` |
| 6. DB aktualisieren | `dotnet ef database update` |
| 7. Context verwenden | `new AppDbContext()` → LINQ-Abfragen auf `DbSet` |

### Wichtige Konzepte:
- **Code First:** Man schreibt zuerst die C#-Klassen, die Datenbank wird daraus generiert
- **Migrations:** Versionierung des Datenbankschemas als C#-Code
- **DbContext:** Zentrale Klasse für die Kommunikation mit der Datenbank
- **DbSet\<T\>:** Repräsentiert eine Tabelle in der Datenbank
- **Connection String:** Enthält Server, Port, Datenbank, User und Passwort
