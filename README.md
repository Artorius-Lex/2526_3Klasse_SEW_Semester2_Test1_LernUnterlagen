# SEW 3. Semester – Test 2 Vorbereitung

## Inhalt

| Datei | Beschreibung |
|-------|-------------|
| `01_CSharp_Delegates.md` | Zusammenfassung: Delegates, Lambdas, Action/Func/Predicate |
| `02_LINQ.md` | Zusammenfassung: LINQ-Methoden, Chaining, Deferred Execution |
| `03_Object_Relational_Impedance_Mismatch.md` | Zusammenfassung: 8 Mismatch-Typen, ORM |
| `04_Using_EfCore.md` | Zusammenfassung: EF Core Setup, CLI, DbContext |
| `05_Entity_Framework.md` | Zusammenfassung: Annotations, Fluent API, DbSet |
| `06_Code_Cheatsheet_und_Grundaufgaben.md` | Wichtigste Code-Snippets & Übungsaufgaben |
| `Uebungstest.html` | Interaktiver Übungstest mit Autograding (22 Fragen, 51 Punkte) |

---

## Übungstest starten

### Methode 1: Direkt in VS Code (Simple Browser)

1. **Terminal öffnen** → `Strg + Ö` (oder `Terminal > New Terminal`)
2. **In den Ordner wechseln und Server starten:**
   ```bash
   cd /home/a/Documents/SEW/Tests/3.Semester.T2
   python3 -m http.server 8000
   ```
3. **Simple Browser öffnen:**
   - `Strg + Shift + P` → `Simple Browser: Show` eingeben → Enter
   - URL eingeben: `http://localhost:8000/Uebungstest.html`
4. **Test ausfüllen und auf „Test auswerten" klicken**

### Methode 2: Im normalen Browser

1. **Server starten** (wie oben Schritt 1–2)
2. **Browser öffnen** und zu `http://localhost:8000/Uebungstest.html` navigieren

### Methode 3: Ohne Server (einfachste Variante)

- Einfach die Datei `Uebungstest.html` **doppelt anklicken** im Dateimanager
- Oder im Browser: `Datei > Öffnen` → `Uebungstest.html` auswählen

> **Hinweis:** Methode 3 funktioniert in den meisten Fällen problemlos, da der Test keine externen Ressourcen lädt.

### Server wieder stoppen

Im Terminal `Strg + C` drücken.

---

## Tipps zur Vorbereitung

1. **Zusammenfassungen lesen** (Dateien 01–05)
2. **Code-Cheatsheet durcharbeiten** (Datei 06) – Code abtippen, nicht nur lesen!
3. **Übungstest machen** – Ziel: mindestens 80% beim ersten Versuch
4. **Wiederholen** – Test kann beliebig oft wiederholt werden
