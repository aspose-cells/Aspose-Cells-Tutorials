---
category: general
date: 2026-12-28
description: Wie man einen Bereich in Java mit Aspose.Cells kopiert. Erfahren Sie,
  wie Sie ausgewählte Zellen exportieren, Excel‑Zellen kopieren und Arbeitsblattdaten
  zwischen Arbeitsmappen duplizieren.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to copy range
- export selected cells
- copy excel cells
- copy range between workbooks
- duplicate worksheet data
language: de
lastmod: 2026-12-28
og_description: Wie man einen Bereich in Java mit Aspose.Cells kopiert. Dieser Leitfaden
  zeigt Ihnen, wie Sie ausgewählte Zellen exportieren, Excel‑Zellen kopieren und Arbeitsblattdaten
  über Arbeitsmappen hinweg duplizieren.
og_image_alt: Screenshot of Java code that copies a range of cells between Excel workbooks
og_title: Wie man einen Bereich in Java kopiert – vollständiges Aspose.Cells‑Tutorial
schemas:
- author: Aspose
  dateModified: '2026-12-28'
  description: How to copy range in Java with Aspose.Cells. Learn to export selected
    cells, copy excel cells, and duplicate worksheet data between workbooks.
  headline: How to copy range in Java using Aspose.Cells – step‑by‑step guide
  type: TechArticle
- description: How to copy range in Java with Aspose.Cells. Learn to export selected
    cells, copy excel cells, and duplicate worksheet data between workbooks.
  name: How to copy range in Java using Aspose.Cells – step‑by‑step guide
  steps:
  - name: Load the source workbook
    text: '```java import com.aspose.cells.*;'
  - name: Define the range you want to export selected cells
    text: '```java private static Range getSourceRange(Workbook source, String address)
      { // Access the first worksheet (index 0) – adjust if you need a different sheet.
      Worksheet sheet = source.getWorksheets().get(0); // Create a Range object that
      covers the address you specify. return sheet.getCells().create'
  - name: Copy the range to a new workbook
    text: '```java private static Workbook copyRangeToNewWorkbook(Range sourceRange)
      throws Exception { // Create an empty workbook that will receive the copied
      data. Workbook dest = new Workbook(); // Add a new worksheet named "Copy". The
      default sheet can be removed if you prefer. Worksheet destSheet = dest.'
  - name: Save the destination workbook
    text: '```java private static void saveDestination(Workbook dest, String outPath)
      throws Exception { // Saves the workbook in XLSX format. You can change the
      format by using a different extension. dest.save(outPath); } ```'
  - name: Full working example
    text: 'Putting the pieces together yields a concise program that demonstrates
      **copy range between workbooks**:'
  - name: Copying merged cells
    text: Merged cells are part of the range metadata. The `copyRange` call automatically
      reproduces the merge information. If you later need to unmerge them, call `destSheet.getCells().unmerge()`
      on the relevant area.
  - name: Preserving conditional formatting
    text: Conditional formatting rules attached to the source range travel with the
      copy operation. No extra code is required, but be aware that rules referencing
      external ranges may need adjustment after the copy.
  - name: Working with large files
    text: 'When copying ranges from workbooks larger than 100 MB, consider enabling
      **memory‑optimized loading**:'
  - name: Copying between different file formats
    text: Aspose.Cells supports XLS, XLSX, CSV, and ODS. The same code works; just
      change the file extensions in the `save` call. For CSV output, use `dest.save("out.csv",
      SaveFormat.CSV);`.
  type: HowTo
- questions:
  - answer: '`copyRange` works on a single worksheet at a time. To copy across sheets,
      repeat the process for each sheet and adjust the destination address accordingly.'
    question: Can I copy a range that spans multiple worksheets?
  - answer: The `copyRange` method overwrites any existing cells in the target area.
      If you need to preserve existing data, choose a destination address that does
      not intersect with populated cells.
    question: What if the destination workbook already contains data?
  - answer: 'Charts are not copied by `copyRange`. To duplicate charts, you must copy
      the entire worksheet (`sourceWorksheet.copy(destinationWorksheet)`) or recreate
      the chart programmatically. ## Recap You now know **how to copy range** in Java
      with Aspose.Cells, how to **export selected cells**, how to **copy '
    question: Does this approach keep chart objects linked to the copied cells?
  type: FAQPage
tags:
- Aspose.Cells
- Java
- Excel automation
title: Wie man einen Bereich in Java mit Aspose.Cells kopiert – Schritt‑für‑Schritt‑Anleitung
url: /de/java/range-management/how-to-copy-range-in-java-using-aspose-cells-step-by-step-gu/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Wie man einen Bereich in Java mit Aspose.Cells kopiert – Schritt‑für‑Schritt‑Anleitung

Wenn Sie **einen Bereich kopieren** in einer Java‑Anwendung benötigen, bietet dieses Tutorial eine sofort einsatzbereite Lösung. Sie sehen, wie Sie ausgewählte Zellen aus einer Arbeitsmappe exportieren, Excel‑Zellen in eine andere Datei kopieren und Formeln sowie Formatierungen unverändert beibehalten.

Das Beispiel funktioniert mit Aspose.Cells für Java 23.12, der neuesten stabilen Version. Es werden keine zusätzlichen Drittanbieter‑Bibliotheken benötigt, und der Code läuft auf jeder Java 11+‑Runtime.

## Voraussetzungen

* Java 11 oder neuer installiert.
* Maven 3.6+ (oder ein anderes Build‑Tool) zur Verwaltung der Abhängigkeiten.
* Eine IDE wie IntelliJ IDEA oder Eclipse – jeder Editor, der Java‑Code kompilieren kann, funktioniert.

Fügen Sie die Aspose.Cells‑Abhängigkeit zu Ihrer `pom.xml` hinzu:

```xml
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-cells</artifactId>
    <version>23.12</version>
    <classifier>jdk17</classifier> <!-- use jdk11 if you run on Java 11 -->
</dependency>
```

> **Pro Tipp:** Wenn Sie Gradle bevorzugen, lautet der entsprechende Eintrag `implementation "com.aspose:aspose-cells:23.12"`.

## Wie man einen Bereich in Java kopiert (Kernschritte)

Der Vorgang besteht aus drei logischen Phasen:

1. Laden Sie die Quellarbeitsmappe.
2. Definieren und kopieren Sie den gewünschten Bereich.
3. Speichern Sie die Zielarbeitsmappe.

Jede Phase ist in einer eigenen Methode gekapselt, sodass Sie die Logik in größeren Projekten wiederverwenden können.

### Schritt 1: Laden der Quellarbeitsmappe

```java
import com.aspose.cells.*;

public class RangeCopyDemo {

    private static Workbook loadSource(String path) throws Exception {
        // Loads the source Excel file from the given file system location.
        return new Workbook(path);
    }
}
```

*Warum das wichtig ist*: Das Laden der Arbeitsmappe erstellt eine In‑Memory‑Darstellung aller Arbeitsblätter, Stile und Formeln. Aspose.Cells analysiert die Datei einmal, sodass nachfolgende Vorgänge schnell sind.

### Schritt 2: Definieren Sie den Bereich, den Sie exportieren möchten (ausgewählte Zellen)

```java
private static Range getSourceRange(Workbook source, String address) {
    // Access the first worksheet (index 0) – adjust if you need a different sheet.
    Worksheet sheet = source.getWorksheets().get(0);
    // Create a Range object that covers the address you specify.
    return sheet.getCells().createRange(address);
}
```

Sie können jede A1‑artige Adresse übergeben, zum Beispiel `"A1:G20"` oder `"B2:D5"`. Die Methode funktioniert für **copy excel cells**, die Formeln, zusammengeführte Bereiche oder Pivot‑Tabellen enthalten, und bewahrt die zugrunde liegenden Datenstrukturen.

### Schritt 3: Kopieren des Bereichs in eine neue Arbeitsmappe

```java
private static Workbook copyRangeToNewWorkbook(Range sourceRange) throws Exception {
    // Create an empty workbook that will receive the copied data.
    Workbook dest = new Workbook();
    // Add a new worksheet named "Copy". The default sheet can be removed if you prefer.
    Worksheet destSheet = dest.getWorksheets().add("Copy");
    // Perform the actual copy. The destination address "A1" marks the top‑left corner.
    destSheet.getCells().copyRange(sourceRange, "A1");
    return dest;
}
```

Die Methode `copyRange` kopiert **duplicate worksheet data**, einschließlich Zellwerte, Formeln, Formatierungen und Kommentare. Wenn der Quellbereich eine Pivot‑Tabelle enthält, wird auch der Pivot‑Cache übertragen, sodass die Zielarbeitsmappe korrekt neu berechnet werden kann.

### Schritt 4: Speichern der Zielarbeitsmappe

```java
private static void saveDestination(Workbook dest, String outPath) throws Exception {
    // Saves the workbook in XLSX format. You can change the format by using a different extension.
    dest.save(outPath);
}
```

### Vollständiges funktionierendes Beispiel

Wenn man die Teile zusammenfügt, entsteht ein kompaktes Programm, das **copy range between workbooks** demonstriert:

```java
import com.aspose.cells.*;

public class RangeCopyDemo {

    public static void main(String[] args) throws Exception {
        // Adjust these paths to match your environment.
        String sourcePath = "YOUR_DIRECTORY/source.xlsx";
        String destinationPath = "YOUR_DIRECTORY/copied.xlsx";

        // 1. Load the source workbook.
        Workbook sourceWorkbook = loadSource(sourcePath);

        // 2. Define the range you want to copy (including any pivot tables).
        Range sourceRange = getSourceRange(sourceWorkbook, "A1:G20");

        // 3. Copy the range into a new workbook.
        Workbook destinationWorkbook = copyRangeToNewWorkbook(sourceRange);

        // 4. Save the result.
        saveDestination(destinationWorkbook, destinationPath);

        System.out.println("Range copied successfully to " + destinationPath);
    }

    private static Workbook loadSource(String path) throws Exception {
        return new Workbook(path);
    }

    private static Range getSourceRange(Workbook source, String address) {
        Worksheet sheet = source.getWorksheets().get(0);
        return sheet.getCells().createRange(address);
    }

    private static Workbook copyRangeToNewWorkbook(Range sourceRange) throws Exception {
        Workbook dest = new Workbook();
        Worksheet destSheet = dest.getWorksheets().add("Copy");
        destSheet.getCells().copyRange(sourceRange, "A1");
        return dest;
    }

    private static void saveDestination(Workbook dest, String outPath) throws Exception {
        dest.save(outPath);
    }
}
```

**Erwartete Ausgabe**

Das Ausführen des Programms gibt aus:

```
Range copied successfully to YOUR_DIRECTORY/copied.xlsx
```

Die Datei `copied.xlsx` enthält nun ein Arbeitsblatt mit dem Namen **Copy**, das die genauen Daten, Formatierungen und Formeln des ursprünglichen `"A1:G20"`‑Blocks aus `source.xlsx` enthält.

## Umgang mit gängigen Variationen und Sonderfällen

### Kopieren zusammengeführter Zellen

Zusammengeführte Zellen sind Teil der Bereichs‑Metadaten. Der Aufruf `copyRange` reproduziert automatisch die Merge‑Informationen. Wenn Sie sie später wieder auflösen müssen, rufen Sie `destSheet.getCells().unmerge()` für den entsprechenden Bereich auf.

### Erhaltung der bedingten Formatierung

Bedingte Formatierungsregeln, die dem Quellbereich zugeordnet sind, werden mit dem Kopiervorgang übertragen. Es ist kein zusätzlicher Code erforderlich, jedoch sollten Sie beachten, dass Regeln, die auf externe Bereiche verweisen, nach dem Kopieren angepasst werden müssen.

### Arbeiten mit großen Dateien

Beim Kopieren von Bereichen aus Arbeitsmappen, die größer als 100 MB sind, sollten Sie **memory‑optimized loading** aktivieren:

```java
LoadOptions opts = new LoadOptions(LoadOptions.XLSX);
opts.setMemorySetting(LoadOptions.MemorySetting.MEMORY_PREFERENCE);
Workbook largeWorkbook = new Workbook("bigfile.xlsx", opts);
```

### Kopieren zwischen verschiedenen Dateiformaten

Aspose.Cells unterstützt XLS, XLSX, CSV und ODS. Der gleiche Code funktioniert; ändern Sie lediglich die Dateierweiterungen im `save`‑Aufruf. Für CSV‑Ausgabe verwenden Sie `dest.save("out.csv", SaveFormat.CSV);`.

## Häufig gestellte Fragen

**Q: Kann ich einen Bereich kopieren, der sich über mehrere Arbeitsblätter erstreckt?**  
A: `copyRange` arbeitet jeweils nur mit einem einzelnen Arbeitsblatt. Um über mehrere Blätter zu kopieren, wiederholen Sie den Vorgang für jedes Blatt und passen die Zieladresse entsprechend an.

**Q: Was ist, wenn die Zielarbeitsmappe bereits Daten enthält?**  
A: Die Methode `copyRange` überschreibt alle vorhandenen Zellen im Zielbereich. Wenn Sie bestehende Daten erhalten möchten, wählen Sie eine Zieladresse, die nicht mit bereits befüllten Zellen überschneidet.

**Q: Behält dieser Ansatz Diagrammobjekte bei, die mit den kopierten Zellen verknüpft sind?**  
A: Diagramme werden von `copyRange` nicht kopiert. Um Diagramme zu duplizieren, müssen Sie das gesamte Arbeitsblatt kopieren (`sourceWorksheet.copy(destinationWorksheet)`) oder das Diagramm programmgesteuert neu erstellen.

## Zusammenfassung

Sie wissen nun, **how to copy range** in Java mit Aspose.Cells, wie man **export selected cells**, wie man **copy excel cells** bei gleichzeitiger Bewahrung von Formeln und Formatierungen durchführt und wie man **duplicate worksheet data** über Arbeitsmappen hinweg dupliziert. Das vollständige, ausführbare Beispiel kann in jedes Java‑Projekt eingefügt werden.

## Nächste Schritte

* Erkunden Sie **copy range between workbooks** für ganze Blätter mithilfe von `sourceWorksheet.copy(destinationWorksheet)`.
* Versuchen Sie, den kopierten Bereich mit `SaveFormat.CSV` oder `SaveFormat.PDF` nach CSV oder PDF zu exportieren.
* Integrieren Sie diese Logik in einen Webservice, der eine hochgeladene Excel‑Datei akzeptiert und eine gefilterte Arbeitsmappe zurückgibt.

Probieren Sie gern verschiedene Bereichsadressen, Arbeitsmappen‑Formate und Fehlerbehandlungs‑Strategien aus. Wenn Sie auf ein Szenario stoßen, das hier nicht behandelt wird, bietet die Aspose.Cells‑API‑Referenz detaillierte Anleitungen für erweiterte Kopieroptionen. Viel Spaß beim Programmieren!

## Was sollten Sie als Nächstes lernen?

Die folgenden Tutorials behandeln eng verwandte Themen, die auf den in diesem Leitfaden gezeigten Techniken aufbauen. Jede Ressource enthält vollständige, funktionierende Code‑Beispiele mit Schritt‑für‑Schritt‑Erklärungen, um Ihnen zu helfen, weitere API‑Funktionen zu meistern und alternative Implementierungsansätze in Ihren eigenen Projekten zu erkunden.

- [Wie man Zellen zwischen Excel‑Arbeitsmappen in Java kopiert](/cells/english/java/workbook-operations/how-to-copy-cells-between-excel-workbooks-in-java/)
- [Neues Arbeitsblatt erstellen und Excel‑Bereich mit Aspose.Cells kopieren](/cells/english/java/range-management/create-new-worksheet-and-copy-excel-range-with-aspose-cells/)
- [Wie man Excel‑Bereich als Bild in Java mit Aspose.Cells exportiert](/cells/english/java/images-shapes/how-to-export-excel-range-as-image-in-java-with-aspose-cells/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}