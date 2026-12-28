---
category: general
date: 2026-12-28
description: Hoe een bereik te kopiëren in Java met Aspose.Cells. Leer geselecteerde
  cellen te exporteren, Excel‑cellen te kopiëren en werkbladgegevens te dupliceren
  tussen werkmappen.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to copy range
- export selected cells
- copy excel cells
- copy range between workbooks
- duplicate worksheet data
language: nl
lastmod: 2026-12-28
og_description: Hoe een bereik te kopiëren in Java met Aspose.Cells. Deze gids laat
  zien hoe u geselecteerde cellen exporteert, Excel‑cellen kopieert en werkbladgegevens
  dupliceert tussen werkboeken.
og_image_alt: Screenshot of Java code that copies a range of cells between Excel workbooks
og_title: Hoe een bereik te kopiëren in Java – volledige Aspose.Cells‑tutorial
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
title: Hoe een bereik te kopiëren in Java met Aspose.Cells – stap‑voor‑stap gids
url: /nl/java/range-management/how-to-copy-range-in-java-using-aspose-cells-step-by-step-gu/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Hoe een bereik te kopiëren in Java met Aspose.Cells – stapsgewijze handleiding

Als je **hoe een bereik te kopiëren** in een Java‑applicatie nodig hebt, biedt deze tutorial een kant‑klaar werkende oplossing. Je ziet hoe je geselecteerde cellen uit één werkmap kunt exporteren, excel‑cellen naar een ander bestand kunt kopiëren, en formules en opmaak ongewijzigd houdt.

Het voorbeeld werkt met Aspose.Cells for Java 23.12, de nieuwste stabiele release. Er zijn geen extra third‑party libraries nodig, en de code draait op elke Java 11+ runtime.

## Vereisten

* Java 11 of nieuwer geïnstalleerd.
* Maven 3.6+ (of een andere build‑tool) om afhankelijkheden te beheren.
* Een IDE zoals IntelliJ IDEA of Eclipse – elke editor die Java‑code kan compileren werkt.

Voeg de Aspose.Cells‑afhankelijkheid toe aan je `pom.xml`:

```xml
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-cells</artifactId>
    <version>23.12</version>
    <classifier>jdk17</classifier> <!-- use jdk11 if you run on Java 11 -->
</dependency>
```

> **Pro tip:** Als je de voorkeur geeft aan Gradle, is de equivalente vermelding `implementation "com.aspose:aspose-cells:23.12"`.

## Hoe een bereik te kopiëren in Java (kernstappen)

Het proces bestaat uit drie logische fasen:

1. Laad de bron‑werkmap.
2. Definieer en kopieer het gewenste bereik.
3. Sla de doel‑werkmap op.

Elke fase is verpakt in een eigen methode zodat je de logica kunt hergebruiken in grotere projecten.

### Stap 1: Laad de bron‑werkmap

```java
import com.aspose.cells.*;

public class RangeCopyDemo {

    private static Workbook loadSource(String path) throws Exception {
        // Loads the source Excel file from the given file system location.
        return new Workbook(path);
    }
}
```

*Waarom dit belangrijk is*: Het laden van de werkmap creëert een in‑memory representatie van alle werkbladen, stijlen en formules. Aspose.Cells parseert het bestand één keer, waardoor volgende bewerkingen snel zijn.

### Stap 2: Definieer het bereik waarvan je geselecteerde cellen wilt exporteren

```java
private static Range getSourceRange(Workbook source, String address) {
    // Access the first worksheet (index 0) – adjust if you need a different sheet.
    Worksheet sheet = source.getWorksheets().get(0);
    // Create a Range object that covers the address you specify.
    return sheet.getCells().createRange(address);
}
```

Je kunt elk A1‑stijl adres doorgeven, bijvoorbeeld `"A1:G20"` of `"B2:D5"`. De methode werkt voor **copy excel cells** die formules, samengevoegde gebieden of draaitabellen bevatten, en behoudt de onderliggende datastructuren.

### Stap 3: Kopieer het bereik naar een nieuwe werkmap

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

De `copyRange`‑methode kopieert **duplicate worksheet data** inclusief celwaarden, formules, opmaak en opmerkingen. Als het bron‑bereik een draaitabel bevat, wordt de pivot‑cache ook overgedragen, waardoor de doel‑werkmap correct kan herberekenen.

### Stap 4: Sla de doel‑werkmap op

```java
private static void saveDestination(Workbook dest, String outPath) throws Exception {
    // Saves the workbook in XLSX format. You can change the format by using a different extension.
    dest.save(outPath);
}
```

### Volledig werkend voorbeeld

Door de onderdelen samen te voegen ontstaat een beknopt programma dat **copy range between workbooks** demonstreert:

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

**Verwachte output**

Het uitvoeren van het programma geeft het volgende weer:

```
Range copied successfully to YOUR_DIRECTORY/copied.xlsx
```

Het bestand `copied.xlsx` bevat nu een werkblad met de naam **Copy** met exact dezelfde gegevens, opmaak en formules die aanwezig waren in het oorspronkelijke `"A1:G20"`‑blok van `source.xlsx`.

## Omgaan met veelvoorkomende variaties en randgevallen

### Samengevoegde cellen kopiëren

Samengevoegde cellen maken deel uit van de metadata van het bereik. De `copyRange`‑aanroep reproduceert automatisch de samenvoeg‑informatie. Als je ze later wilt loskoppelen, roep je `destSheet.getCells().unmerge()` aan op het betreffende gebied.

### Voorwaardelijke opmaak behouden

Voorwaardelijke opmaakregels die aan het bron‑bereik zijn gekoppeld, worden meegenomen bij de kopieer‑bewerking. Er is geen extra code nodig, maar houd er rekening mee dat regels die naar externe bereiken verwijzen, mogelijk moeten worden aangepast na het kopiëren.

### Werken met grote bestanden

Bij het kopiëren van bereiken uit werkmappen groter dan 100 MB, overweeg dan het inschakelen van **memory‑optimized loading**:

```java
LoadOptions opts = new LoadOptions(LoadOptions.XLSX);
opts.setMemorySetting(LoadOptions.MemorySetting.MEMORY_PREFERENCE);
Workbook largeWorkbook = new Workbook("bigfile.xlsx", opts);
```

### Kopiëren tussen verschillende bestandsformaten

Aspose.Cells ondersteunt XLS, XLSX, CSV en ODS. dezelfde code werkt; wijzig gewoon de bestandsextensies in de `save`‑aanroep. Voor CSV‑output gebruik je `dest.save("out.csv", SaveFormat.CSV);`.

## Veelgestelde vragen

**Q: Kan ik een bereik kopiëren dat zich over meerdere werkbladen uitstrekt?**  
A: `copyRange` werkt per keer op één werkblad. Om over meerdere bladen te kopiëren, herhaal je het proces voor elk blad en pas je het doeladres dienovereenkomstig aan.

**Q: Wat als de doel‑werkmap al gegevens bevat?**  
A: De `copyRange`‑methode overschrijft alle bestaande cellen in het doelgebied. Als je bestaande gegevens wilt behouden, kies dan een doeladres dat niet overlapt met reeds gevulde cellen.

**Q: Houdt deze aanpak grafiekobjecten gekoppeld aan de gekopieerde cellen?**  
A: Grafieken worden niet gekopieerd door `copyRange`. Om grafieken te dupliceren, moet je het volledige werkblad kopiëren (`sourceWorksheet.copy(destinationWorksheet)`) of de grafiek programmatisch opnieuw maken.

## Samenvatting

Je weet nu **how to copy range** in Java met Aspose.Cells, hoe je **export selected cells** kunt uitvoeren, hoe je **copy excel cells** kunt doen terwijl je formules en opmaak behoudt, en hoe je **duplicate worksheet data** over werkmappen heen kunt dupliceren. Het volledige, uitvoerbare voorbeeld kan in elk Java‑project worden geplaatst.

## Volgende stappen

* Verken **copy range between workbooks** voor volledige bladen met `sourceWorksheet.copy(destinationWorksheet)`.
* Probeer het gekopieerde bereik te exporteren naar CSV of PDF met `SaveFormat.CSV` of `SaveFormat.PDF`.
* Integreer deze logica in een webservice die een geüpload Excel‑bestand accepteert en een gefilterde werkmap teruggeeft.

Voel je vrij om te experimenteren met verschillende bereik‑adressen, werkmapformaten en foutafhandelingsstrategieën. Als je een scenario tegenkomt dat hier niet wordt behandeld, biedt de Aspose.Cells API‑referentie gedetailleerde richtlijnen voor geavanceerde kopieeropties. Veel plezier met coderen!

## Wat moet je hierna leren?

De volgende tutorials behandelen nauw verwante onderwerpen die voortbouwen op de technieken die in deze gids worden getoond. Elke bron bevat volledige werkende code‑voorbeelden met stapsgewijze uitleg om je te helpen extra API‑functies onder de knie te krijgen en alternatieve implementatie‑benaderingen in je eigen projecten te verkennen.

- [Hoe cellen te kopiëren tussen Excel‑werkboeken in Java](/cells/english/java/workbook-operations/how-to-copy-cells-between-excel-workbooks-in-java/)
- [Nieuw werkblad maken en Excel‑bereik kopiëren met Aspose.Cells](/cells/english/java/range-management/create-new-worksheet-and-copy-excel-range-with-aspose-cells/)
- [Hoe Excel‑bereik als afbeelding te exporteren in Java met Aspose.Cells](/cells/english/java/images-shapes/how-to-export-excel-range-as-image-in-java-with-aspose-cells/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}