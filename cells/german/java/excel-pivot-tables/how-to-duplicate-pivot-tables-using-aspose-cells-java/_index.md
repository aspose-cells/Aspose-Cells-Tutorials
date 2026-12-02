---
category: general
date: 2026-12-02
description: Wie man Pivot-Tabellen in Excel mit Aspose.Cells Java dupliziert. Erfahren
  Sie, wie Sie Zeilen kopieren, Pivot-Tabellen erhalten und die Arbeitsmappe effizient
  speichern.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to duplicate pivot
- how to copy rows
- copy rows excel workbook
- copy rows with pivot
- aspose.cells copy rows
language: de
lastmod: 2026-12-02
og_description: Wie man Pivot-Tabellen mit Aspose.Cells Java dupliziert. Folgen Sie
  dieser Schritt-für-Schritt-Anleitung, um Zeilen zu kopieren, die Pivot‑Tabelle intakt
  zu lassen und die Arbeitsmappe zu speichern.
og_image_alt: Screenshot showing how to duplicate pivot tables by copying rows in
  an Excel workbook
og_title: Pivot-Tabellen in Excel mit Aspose.Cells Java duplizieren
schemas:
- author: Aspose
  dateModified: '2026-12-02'
  description: How to duplicate pivot tables in Excel with Aspose.Cells Java. Learn
    how to copy rows, preserve pivots, and save the workbook efficiently.
  headline: How to duplicate pivot tables using Aspose.Cells Java
  type: TechArticle
- description: How to duplicate pivot tables in Excel with Aspose.Cells Java. Learn
    how to copy rows, preserve pivots, and save the workbook efficiently.
  name: How to duplicate pivot tables using Aspose.Cells Java
  steps:
  - name: Common variations
    text: '| Variation | Code snippet | When to use | |-----------|--------------|-------------|
      | Copy a different range | `worksheet.getCells().copyRows(5, 10, 50);` | When
      the pivot starts at a later row. | | Preserve original formatting only | `CopyOptions
      options = new CopyOptions(); options.setPasteType('
  - name: 1. Multiple pivot tables on the same sheet
    text: 'If the source range includes more than one pivot, `copyRows` duplicates
      **all** pivots in that range. To copy a single pivot, isolate its range first:'
  - name: 2. Large workbooks
    text: Copying thousands of rows can consume memory. Use `Workbook.setMemorySetting(MemorySetting.MEMORY_PREFERENCE)`
      to let Aspose.Cells work in a low‑memory mode.
  - name: 3. Preserving formulas that reference the original pivot
    text: 'Formulas that point to the original pivot remain unchanged. If you need
      them to reference the new pivot, adjust the formulas after copying:'
  - name: 4. When the pivot uses an external data source
    text: The duplicated pivot continues to use the same external connection. Ensure
      the connection is still valid, or recreate it using `PivotTable.setDataSource()`.
  - name: 5. Copying rows without a pivot
    text: If the source range does **not** contain a pivot, `copyRows` behaves like
      a normal row copy. This is useful when you want to **copy rows excel workbook**
      for other purposes, such as moving header rows.
  type: HowTo
- questions:
  - answer: Yes. By default Aspose.Cells copies values, formulas, formats, and merged
      cells. Use `CopyOptions` to change this behavior.
    question: Does `copyRows` also copy cell styles?
  - answer: Not directly with `copyRows`. Instead, copy the range to a `Range` object
      and then use `range.copy(anotherWorksheet.getCells())`.
    question: Can I copy rows to a different worksheet?
  - answer: 'The method overwrites existing rows starting at the destination index.
      Clear the target rows first if you need to preserve them. ## Conclusion You
      now know **how to duplicate pivot** tables in an Excel workbook by using Aspose.Cells
      Java’s `copyRows` method {{< /blocks/products/pf/tutorial-page-sect'
    question: What if the destination row already contains data?
  type: FAQPage
tags:
- Aspose.Cells
- Java
- Excel automation
- Pivot tables
title: Wie man Pivot-Tabellen mit Aspose.Cells Java dupliziert
url: /de/java/excel-pivot-tables/how-to-duplicate-pivot-tables-using-aspose-cells-java/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Wie man Pivot-Tabellen mit Aspose.Cells Java dupliziert

Wenn Sie **Pivot-Tabellen duplizieren** müssen in einer Excel-Arbeitsmappe, zeigt Ihnen dieser Leitfaden eine vollständige, sofort ausführbare Lösung. Durch das Kopieren von Zeilen, die das ursprüngliche Pivot enthalten, erstellt Aspose.Cells automatisch ein dupliziertes Pivot an der neuen Position und bewahrt dabei alle Datenverbindungen und Formatierungen.

Das Kopieren von Zeilen in Excel kann knifflig sein, wenn eine Pivot-Tabelle beteiligt ist, aber Aspose.Cells übernimmt die zugrunde liegende Bereichslogik für Sie. In den nachfolgenden Abschnitten sehen Sie, wie man **Zeilen kopieren**, das Pivot intakt hält und die modifizierte Datei speichert – alles mit einfachem Java-Code.

## Voraussetzungen

- Java 17 (oder neuer) installiert und in Ihrer IDE konfiguriert.
- Aspose.Cells für Java 23.9 oder neuer. Sie können es von der [Aspose-Website](https://purchase.aspose.com/) beziehen.
- Eine Excel-Arbeitsmappe (`input.xlsx`), die mindestens eine Pivot-Tabelle im ersten Arbeitsblatt enthält.
- Grundlegende Kenntnisse der Java-Projektstruktur und der Maven/Gradle-Abhängigkeitsverwaltung.

## Schritt 1: Laden Sie die Arbeitsmappe, die die Pivot-Tabelle enthält

Der erste Vorgang besteht darin, die Quellarbeitsmappe zu öffnen. Aspose.Cells liest die Datei in ein `Workbook`‑Objekt ein und gibt Ihnen Zugriff auf jedes Arbeitsblatt, jede Zelle und jede Pivot‑Tabelle.

```java
import com.aspose.cells.*;

public class CopyPivotTableTutorial {
    public static void main(String[] args) throws Exception {
        // Load the workbook that contains the pivot table
        Workbook workbook = new Workbook("YOUR_DIRECTORY/input.xlsx");
```

**Warum das wichtig ist:** Das Laden der Datei erzeugt eine In‑Memory‑Darstellung, sodass nachfolgende Vorgänge wie **Zeilen mit Pivot kopieren** ausgeführt werden, ohne die Originaldatei auf dem Datenträger zu verändern.

## Schritt 2: Greifen Sie auf das Arbeitsblatt zu, in dem das Pivot liegt

Die meisten Arbeitsmappen platzieren das Pivot im ersten Blatt, aber Sie können jedes Blatt nach Index oder Name auswählen. Hier holen wir das erste Arbeitsblatt (`0`‑basierter Index).

```java
        // Access the first worksheet where the pivot table resides
        Worksheet worksheet = workbook.getWorksheets().get(0);
```

**Tipp:** Wenn Sie mehrere Pivots haben, verwenden Sie `worksheet.getPivotTables().get(index)`, um ein bestimmtes vor dem Kopieren von Zeilen auszuwählen.

## Schritt 3: Zeilen 0‑20 nach Zeile 30 kopieren (Pivot duplizieren)

Die Methode `copyRows` kopiert einen gesamten Zeilenblock, einschließlich aller eingebetteten Pivot‑Tabellen. Der untenstehende Aufruf kopiert die Zeilen 0‑20 und fügt das Duplikat ab Zeile 30 ein.

```java
        // Copy rows 0‑20 to start at row 30.
        // This range copy also duplicates the pivot table within the new area.
        worksheet.getCells().copyRows(0, 20, 30);
```

**Wie es funktioniert:**  
- `firstRow` = 0 – der Index der ersten zu kopierenden Zeile (nullbasiert).  
- `totalRows` = 20 – Anzahl der zu kopierenden Zeilen.  
- `newRowIndex` = 30 – die Ziel‑Startzeile.  

Da der Quellbereich ein Pivot enthält, erstellt Aspose.Cells automatisch eine neue Pivot‑Definition im Zielbereich. Dies ist das Kernstück von **Pivot duplizieren**, ohne den Pivot‑Cache manuell neu zu erstellen.

### Häufige Varianten

| Variante | Code‑Snippet | Wann zu verwenden |
|----------|--------------|-------------------|
| Einen anderen Bereich kopieren | `worksheet.getCells().copyRows(5, 10, 50);` | Wenn das Pivot in einer späteren Zeile beginnt. |
| Nur die ursprüngliche Formatierung beibehalten | `CopyOptions options = new CopyOptions(); options.setPasteType(PasteType.ALL); worksheet.getCells().copyRows(0, 20, 30, options);` | Wenn Sie eine feinkörnige Kontrolle darüber benötigen, was kopiert wird. |
| Mehrere Pivots duplizieren | Schleife über `worksheet.getPivotTables()` und Aufruf von `copyRows` für den Bereich jedes Pivots. | Arbeitsmappen mit mehreren Pivot‑Tabellen im selben Blatt. |

## Schritt 4: Speichern Sie die modifizierte Arbeitsmappe

Nach dem Kopiervorgang schreiben Sie die Arbeitsmappe zurück auf die Festplatte. Sie können die Originaldatei überschreiben oder eine neue erstellen.

```java
        // Save the modified workbook with the copied pivot table
        workbook.save("YOUR_DIRECTORY/output.xlsx");
    }
}
```

**Ergebnisprüfung:** Öffnen Sie `output.xlsx` in Excel. Sie sehen die ursprüngliche Pivot‑Tabelle unverändert sowie ein zweites Pivot, das ab Zeile 31 beginnt (da Zeilen nullbasiert sind, ist Zeile 30 die 31. Zeile). Alle Datenfelder, Filter und berechneten Elemente bleiben erhalten.

## Vollständiges, ausführbares Beispiel

Wenn Sie die Teile zusammenfügen, erhalten Sie das komplette Programm, das Sie in eine Java‑Klasse einfügen und sofort ausführen können:

```java
import com.aspose.cells.*;

public class CopyPivotTableTutorial {
    public static void main(String[] args) throws Exception {
        // 1️⃣ Load the workbook that contains the pivot table
        Workbook workbook = new Workbook("YOUR_DIRECTORY/input.xlsx");

        // 2️⃣ Access the first worksheet where the pivot table resides
        Worksheet worksheet = workbook.getWorksheets().get(0);

        // 3️⃣ Copy rows 0‑20 to start at row 30.
        //    This duplicates the pivot table together with its data.
        worksheet.getCells().copyRows(0, 20, 30);

        // 4️⃣ Save the modified workbook with the copied pivot table
        workbook.save("YOUR_DIRECTORY/output.xlsx");
    }
}
```

**Erwartete Ausgabe:**  
- `output.xlsx` enthält das ursprüngliche Pivot an seiner ursprünglichen Position.  
- Ein zweites Pivot erscheint ab Zeile 31 und spiegelt das ursprüngliche Layout sowie die Datenquelle wider.

Sie können das duplizierte Pivot nun für vergleichende Analysen, Berichte über unterschiedliche Zeiträume oder einfach als Sicherungskopie verwenden.

## Randfälle und bewährte Tipps

### 1. Mehrere Pivot‑Tabellen im selben Blatt
Wenn der Quellbereich mehr als ein Pivot enthält, dupliziert `copyRows` **alle** Pivots in diesem Bereich. Um ein einzelnes Pivot zu kopieren, isolieren Sie zuerst dessen Bereich:

```java
int pivotStart = worksheet.getPivotTables().get(0).getRow();
int pivotRows = worksheet.getPivotTables().get(0).getRowCount();
worksheet.getCells().copyRows(pivotStart, pivotRows, newRow);
```

### 2. Große Arbeitsmappen
Das Kopieren von Tausenden von Zeilen kann viel Speicher verbrauchen. Verwenden Sie `Workbook.setMemorySetting(MemorySetting.MEMORY_PREFERENCE)`, um Aspose.Cells im Low‑Memory‑Modus arbeiten zu lassen.

### 3. Formeln erhalten, die auf das ursprüngliche Pivot verweisen
Formeln, die auf das ursprüngliche Pivot verweisen, bleiben unverändert. Wenn Sie sie auf das neue Pivot verweisen lassen möchten, passen Sie die Formeln nach dem Kopieren an:

```java
worksheet.getCells().replace("\\$A\\$1", "$A$31", new ReplaceOptions(ReplaceOptions.REGEX));
```

### 4. Wenn das Pivot eine externe Datenquelle verwendet
Das duplizierte Pivot verwendet weiterhin dieselbe externe Verbindung. Stellen Sie sicher, dass die Verbindung noch gültig ist, oder erstellen Sie sie mit `PivotTable.setDataSource()` neu.

### 5. Zeilen ohne Pivot kopieren
Wenn der Quellbereich **kein** Pivot enthält, verhält sich `copyRows` wie ein normales Zeilen‑Kopieren. Das ist nützlich, wenn Sie **Zeilen einer Excel‑Arbeitsmappe kopieren** möchten für andere Zwecke, z. B. das Verschieben von Kopfzeilen.

## Häufig gestellte Fragen

**F: Kopiert `copyRows` auch Zellstile?**  
A: Ja. Standardmäßig kopiert Aspose.Cells Werte, Formeln, Formate und zusammengeführte Zellen. Verwenden Sie `CopyOptions`, um dieses Verhalten zu ändern.

**F: Kann ich Zeilen in ein anderes Arbeitsblatt kopieren?**  
A: Nicht direkt mit `copyRows`. Stattdessen kopieren Sie den Bereich in ein `Range`‑Objekt und verwenden dann `range.copy(anotherWorksheet.getCells())`.

**F: Was passiert, wenn die Zielzeile bereits Daten enthält?**  
A: Die Methode überschreibt vorhandene Zeilen ab dem Ziel‑Index. Löschen Sie die Zielzeilen zuerst, wenn Sie diese erhalten möchten.

## Fazit

Sie wissen jetzt, **wie man Pivot‑Tabellen** in einer Excel‑Arbeitsmappe dupliziert, indem Sie die `copyRows`‑Methode von Aspose.Cells Java verwenden.

## Was sollten Sie als Nächstes lernen?

Die folgenden Tutorials behandeln eng verwandte Themen, die auf den in diesem Leitfaden gezeigten Techniken aufbauen. Jede Ressource enthält vollständige, funktionierende Code‑Beispiele mit Schritt‑für‑Schritt‑Erklärungen, um Ihnen zu helfen, weitere API‑Funktionen zu meistern und alternative Implementierungsansätze in Ihren eigenen Projekten zu erkunden.

- [How to copy pivot table in Java with Aspose.Cells – step‑by‑step guide](/cells/english/java/excel-pivot-tables/how-to-copy-pivot-table-in-java-with-aspose-cells-step-by-st/)
- [How to copy pivot tables between Excel workbooks in Java](/cells/english/java/excel-pivot-tables/how-to-copy-pivot-tables-between-excel-workbooks-in-java/)
- [How to Create Pivot Tables in Excel Using Aspose.Cells for Java&#58; A Comprehensive Guide](/cells/english/java/data-analysis/create-pivot-tables-excel-aspose-cells-java/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}