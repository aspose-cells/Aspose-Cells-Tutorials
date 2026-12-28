---
category: general
date: 2026-12-28
description: Hur man kopierar ett område i Java med Aspose.Cells. Lär dig att exportera
  valda celler, kopiera Excel‑celler och duplicera arbetsbladsdata mellan arbetsböcker.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to copy range
- export selected cells
- copy excel cells
- copy range between workbooks
- duplicate worksheet data
language: sv
lastmod: 2026-12-28
og_description: Hur man kopierar ett område i Java med Aspose.Cells. Denna guide visar
  hur du exporterar valda celler, kopierar Excel-celler och duplicerar kalkylbladsdata
  mellan arbetsböcker.
og_image_alt: Screenshot of Java code that copies a range of cells between Excel workbooks
og_title: Hur man kopierar ett område i Java – komplett Aspose.Cells-handledning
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
title: Hur man kopierar ett område i Java med Aspose.Cells – steg‑för‑steg‑guide
url: /sv/java/range-management/how-to-copy-range-in-java-using-aspose-cells-step-by-step-gu/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Så kopierar du ett område i Java med Aspose.Cells – steg‑för‑steg‑guide

Om du behöver **how to copy range** i en Java‑applikation, så ger den här handledningen en färdig‑att‑köra‑lösning. Du kommer att se hur du exporterar valda celler från en arbetsbok, copy excel cells till en annan fil, och behåller formler och formatering intakta.

Exemplet fungerar med Aspose.Cells för Java 23.12, den senaste stabila versionen. Inga extra tredjepartsbibliotek krävs, och koden körs på alla Java 11+‑miljöer.

## Förutsättningar

* Java 11 eller nyare installerat.
* Maven 3.6+ (eller ett annat byggverktyg) för att hantera beroenden.
* En IDE som IntelliJ IDEA eller Eclipse – vilken editor som helst som kan kompilera Java‑kod fungerar.

Lägg till Aspose.Cells‑beroendet i din `pom.xml`:

```xml
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-cells</artifactId>
    <version>23.12</version>
    <classifier>jdk17</classifier> <!-- use jdk11 if you run on Java 11 -->
</dependency>
```

> **Pro tip:** Om du föredrar Gradle är motsvarande post `implementation "com.aspose:aspose-cells:23.12"`.

## Så kopierar du ett område i Java (grundsteg)

Processen består av tre logiska faser:

1. Ladda källarboken.
2. Definiera och kopiera det önskade området.
3. Spara målarboken.

Varje fas är inbäddad i sin egen metod så att du kan återanvända logiken i större projekt.

### Steg 1: Ladda källarboken

```java
import com.aspose.cells.*;

public class RangeCopyDemo {

    private static Workbook loadSource(String path) throws Exception {
        // Loads the source Excel file from the given file system location.
        return new Workbook(path);
    }
}
```

*Varför detta är viktigt*: Att ladda arbetsboken skapar en in‑memory‑representation av alla kalkylblad, stilar och formler. Aspose.Cells parsar filen en gång, så efterföljande operationer är snabba.

### Steg 2: Definiera området du vill exportera valda celler

```java
private static Range getSourceRange(Workbook source, String address) {
    // Access the first worksheet (index 0) – adjust if you need a different sheet.
    Worksheet sheet = source.getWorksheets().get(0);
    // Create a Range object that covers the address you specify.
    return sheet.getCells().createRange(address);
}
```

Du kan ange vilken A1‑stil‑adress som helst, till exempel `"A1:G20"` eller `"B2:D5"`. Metoden fungerar för **copy excel cells** som innehåller formler, sammanslagna regioner eller pivottabeller, och bevarar de underliggande datastrukturerna.

### Steg 3: Kopiera området till en ny arbetsbok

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

`copyRange`‑metoden kopierar **duplicate worksheet data** inklusive cellvärden, formler, formatering och kommentarer. Om källområdet innehåller en pivottabell överförs även pivot‑cachen, vilket gör att målarboken kan beräkna om korrekt.

### Steg 4: Spara målarboken

```java
private static void saveDestination(Workbook dest, String outPath) throws Exception {
    // Saves the workbook in XLSX format. You can change the format by using a different extension.
    dest.save(outPath);
}
```

### Fullt fungerande exempel

När du sätter ihop delarna får du ett koncist program som demonstrerar **copy range between workbooks**:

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

**Förväntad utskrift**

Running the program prints:

```
Range copied successfully to YOUR_DIRECTORY/copied.xlsx
```

Filen `copied.xlsx` innehåller nu ett kalkylblad med namnet **Copy** med exakt samma data, formatering och formler som fanns i det ursprungliga `"A1:G20"`‑blocket i `source.xlsx`.

## Hantera vanliga variationer och kantfall

### Kopiera sammanslagna celler

Sammanslagna celler är en del av områdesmetadata. `copyRange`‑anropet reproducerar automatiskt sammanslagningsinformationen. Om du senare behöver ta bort sammanslagningarna, anropa `destSheet.getCells().unmerge()` på det relevanta området.

### Bevara villkorsstyrd formatering

Villkorsstyrda formateringsregler som är knutna till källområdet följer med kopieringsoperationen. Ingen extra kod krävs, men var medveten om att regler som refererar till externa områden kan behöva justeras efter kopieringen.

### Arbeta med stora filer

När du kopierar områden från arbetsböcker som är större än 100 MB, överväg att aktivera **memory‑optimized loading**:

```java
LoadOptions opts = new LoadOptions(LoadOptions.XLSX);
opts.setMemorySetting(LoadOptions.MemorySetting.MEMORY_PREFERENCE);
Workbook largeWorkbook = new Workbook("bigfile.xlsx", opts);
```

### Kopiera mellan olika filformat

Aspose.Cells stöder XLS, XLSX, CSV och ODS. Samma kod fungerar; ändra bara filändelserna i `save`‑anropet. För CSV‑utdata, använd `dest.save("out.csv", SaveFormat.CSV);`.

## Vanliga frågor

**Q: Kan jag kopiera ett område som sträcker sig över flera kalkylblad?**  
A: `copyRange` fungerar på ett kalkylblad åt gången. För att kopiera över blad, upprepa processen för varje blad och justera måladressen därefter.

**Q: Vad händer om målarboken redan innehåller data?**  
A: `copyRange`‑metoden skriver över alla befintliga celler i målområdet. Om du behöver bevara befintliga data, välj en måladress som inte överlappar med fyllda celler.

**Q: Behåller detta tillvägagångssätt diagramobjekt som är länkade till de kopierade cellerna?**  
A: Diagram kopieras inte av `copyRange`. För att duplicera diagram måste du kopiera hela kalkylbladet (`sourceWorksheet.copy(destinationWorksheet)`) eller återskapa diagrammet programatiskt.

## Sammanfattning

Du vet nu **how to copy range** i Java med Aspose.Cells, hur du **export selected cells**, hur du **copy excel cells** samtidigt som du bevarar formler och formatering, och hur du **duplicate worksheet data** mellan arbetsböcker. Det kompletta, körbara exemplet kan placeras i vilket Java‑projekt som helst.

## Nästa steg

* Utforska **copy range between workbooks** för hela blad med `sourceWorksheet.copy(destinationWorksheet)`.
* Försök exportera det kopierade området till CSV eller PDF med `SaveFormat.CSV` eller `SaveFormat.PDF`.
* Integrera denna logik i en webbtjänst som tar emot en uppladdad Excel‑fil och returnerar en filtrerad arbetsbok.

Känn dig fri att experimentera med olika områdesadresser, arbetsboksformat och felhanteringsstrategier. Om du stöter på ett scenario som inte täcks här, ger Aspose.Cells API‑referensen detaljerad vägledning för avancerade kopieringsalternativ. Lycka till med kodningen!

## Vad bör du lära dig härnäst?

Följande handledningar täcker närliggande ämnen som bygger på teknikerna som demonstreras i den här guiden. Varje resurs innehåller kompletta fungerande kodexempel med steg‑för‑steg‑förklaringar för att hjälpa dig bemästra ytterligare API‑funktioner och utforska alternativa implementationsmetoder i dina egna projekt.

- [Hur man kopierar celler mellan Excel‑arbetsböcker i Java](/cells/english/java/workbook-operations/how-to-copy-cells-between-excel-workbooks-in-java/)
- [Skapa nytt kalkylblad och kopiera Excel‑område med Aspose.Cells](/cells/english/java/range-management/create-new-worksheet-and-copy-excel-range-with-aspose-cells/)
- [Hur man exporterar Excel‑område som bild i Java med Aspose.Cells](/cells/english/java/images-shapes/how-to-export-excel-range-as-image-in-java-with-aspose-cells/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}