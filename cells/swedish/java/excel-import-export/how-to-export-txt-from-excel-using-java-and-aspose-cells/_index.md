---
category: general
date: 2026-11-28
description: Hur du exporterar txt från Excel med Aspose.Cells. Lär dig att ange signifikanta
  siffror, behålla signifikanta siffror och spara arbetsboken som txt på några få
  steg.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to export txt
- set significant digits
- keep significant digits
- export excel to txt
- save workbook as txt
language: sv
lastmod: 2026-11-28
og_description: Hur man exporterar txt från Excel med Aspose.Cells. Den här guiden
  visar hur du ställer in signifikanta siffror, behåller signifikanta siffror och
  sparar arbetsboken som txt på ett effektivt sätt.
og_image_alt: Screenshot of Java code that demonstrates how to export txt from Excel
  while preserving significant digits
og_title: Hur man exporterar txt från Excel med Java – fullständig steg‑för‑steg‑guide
schemas:
- author: Aspose
  dateModified: '2026-11-28'
  description: How to export txt from Excel with Aspose.Cells. Learn to set significant
    digits, keep significant digits, and save workbook as txt in a few steps.
  headline: How to export txt from Excel using Java and Aspose.Cells
  type: TechArticle
- description: How to export txt from Excel with Aspose.Cells. Learn to set significant
    digits, keep significant digits, and save workbook as txt in a few steps.
  name: How to export txt from Excel using Java and Aspose.Cells
  steps:
  - name: Expected output
    text: 'After execution, open `output/SigDigits.txt`. You should see:'
  - name: Exporting an entire range
    text: If you need to **export excel to txt** for a specific range rather than
      the whole sheet, set the `setRange` property on `TxtSaveOptions`.
  - name: Using a custom delimiter
    text: 'By default Aspose.Cells separates columns with a tab character. To change
      the delimiter (e.g., to a comma), use:'
  - name: Handling empty cells
    text: 'Empty cells are written as empty strings. If you prefer a placeholder such
      as `NULL`, configure:'
  - name: Large workbooks
    text: 'When dealing with worksheets that contain millions of rows, enable streaming
      to reduce memory consumption:'
  type: HowTo
tags:
- Aspose.Cells
- Java
- TXT export
- Excel automation
title: Hur man exporterar txt från Excel med Java och Aspose.Cells
url: /sv/java/excel-import-export/how-to-export-txt-from-excel-using-java-and-aspose-cells/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Så exporterar du txt från Excel med Java och Aspose.Cells

Om du behöver **exportera txt** från en Excel-arbetsbok, ger den här guiden en komplett lösning. Du kommer att se hur du anger signifikanta siffror, behåller signifikanta siffror och slutligen sparar arbetsboken som txt med bara några få rader Java‑kod.

Att exportera data till rena textfiler är ett vanligt krav för datapipelines, äldre system eller enkel rapportering. Exemplet nedan använder Aspose.Cells för Java‑biblioteket, som erbjuder fin‑granulär kontroll över TXT‑konverteringsprocessen. I slutet av tutorialen har du ett körbart program som skapar en Excel‑fil, formaterar numeriska värden med ett specifikt antal signifikanta siffror och skriver resultatet till en TXT‑fil.

## Förutsättningar

Innan du börjar, se till att du har:

* Java Development Kit 17 (eller senare) installerat.  
* Maven eller Gradle för att hantera beroenden.  
* En aktiv Aspose.Cells för Java‑licens (en gratis provlicens fungerar för utvärdering).  
* Grundläggande kunskap om Java‑syntax och Maven‑projektstruktur.

## Steg 1: Skapa Maven‑projektet

Skapa ett nytt Maven‑projekt eller lägg till Aspose.Cells‑beroendet i ett befintligt projekt.

```xml
<!-- pom.xml snippet -->
<dependencies>
    <dependency>
        <groupId>com.aspose</groupId>
        <artifactId>aspose-cells</artifactId>
        <version>24.10</version> <!-- Use the latest stable version -->
    </dependency>
</dependencies>
```

Att lägga till beroendet laddar ner biblioteket och dess transitiva JAR‑filer, så att du kan använda API‑et utan manuell JAR‑hantering.

## Steg 2: Skapa en arbetsbok och skriv ett litet numeriskt värde

Den första kodblocket skapar ett nytt `Workbook`‑objekt, får åtkomst till standardarbetsbladet och placerar ett litet tal i cell **A1**. Detta värde demonstrerar hur alternativet **set significant digits** påverkar utdata.

```java
import com.aspose.cells.*;

public class TxtExportDemo {
    public static void main(String[] args) throws Exception {
        // Create a new workbook and get the first worksheet
        Workbook workbook = new Workbook();
        Worksheet sheet = workbook.getWorksheets().get(0);

        // Put a small numeric value into cell A1
        Cell cell = sheet.getCells().get("A1");
        cell.putValue(0.000123456789);
```

Metoden `putValue` lagrar det råa dubbel‑precision‑talet. Vid detta tillfälle finns arbetsboken fortfarande bara i minnet.

## Steg 3: Konfigurera TXT‑spara‑alternativ för att behålla signifikanta siffror

Aspose.Cells tillhandahåller klassen `TxtSaveOptions`, som låter dig styra hur tal skrivs till en ren textfil. Metoden `setSignificantDigitsCount` instruerar exportören att **keep significant digits** istället för att använda ett fast decimalformat.

```java
        // Configure TXT save options
        TxtSaveOptions txtOptions = new TxtSaveOptions();
        // Retain 5 significant digits when exporting
        txtOptions.setSignificantDigitsCount(5); // keep significant digits
```

Att sätta räknaren till `5` betyder att utdata kommer att innehålla de fem första icke‑noll siffrorna i det ursprungliga värdet, oavsett dess storlek. Detta är kärnan i kravet **export excel to txt** när precision är viktig.

## Steg 4: Spara arbetsboken som txt med de konfigurerade alternativen

Nu anropar du `save`‑metoden, anger den önskade filsökvägen och `TxtSaveOptions`‑instansen. Detta steg slutför **save workbook as txt**‑operationen.

```java
        // Save the workbook as a TXT file
        String outputPath = "output/SigDigits.txt";
        workbook.save(outputPath, txtOptions);
    }
}
```

När programmet körs skapas en fil med namnet `SigDigits.txt` i mappen `output`. Filen innehåller en enda rad:

```
0.00012346
```

Observera att talet avrundas till fem signifikanta siffror (`12346`), vilket matchar konfigurationen från **steg 3**. Om du ändrar `setSignificantDigitsCount` till `3` skulle filen innehålla `0.000123`.

## Fullständigt fungerande exempel

Nedan är den kompletta Java‑källfilen, klar att kompileras och köras. Ingen ytterligare kod behövs.

```java
import com.aspose.cells.*;

public class TxtExportDemo {
    public static void main(String[] args) throws Exception {
        // Step 1: Create a new workbook and access the first worksheet
        Workbook workbook = new Workbook();
        Worksheet sheet = workbook.getWorksheets().get(0);

        // Step 2: Put a small numeric value into cell A1
        Cell cell = sheet.getCells().get("A1");
        cell.putValue(0.000123456789);

        // Step 3: Configure TXT save options to keep a specific number of significant digits
        TxtSaveOptions txtOptions = new TxtSaveOptions();
        txtOptions.setSignificantDigitsCount(5); // retain 5 significant digits

        // Step 4: Save the workbook as a TXT file using the configured options
        workbook.save("output/SigDigits.txt", txtOptions);
    }
}
```

### Förväntad utdata

Efter körning, öppna `output/SigDigits.txt`. Du bör se:

```
0.00012346
```

Filen innehåller det numeriska värdet formaterat med exakt fem signifikanta siffror, vilket visar att funktionen **set significant digits** fungerar som avsett.

## Varför använda signifikanta siffror istället för fasta decimaler?

* **Dataintegritet** – Vissa vetenskapliga eller finansiella dataset kräver samma relativa precision över många storleksordningar. Fasta decimaler kan antingen trunkera viktig information eller lägga till onödiga nollor.  
* **Kompatibilitet** – Äldre system som konsumerar ren text förväntar sig ofta tal i vetenskaplig notation eller med en specifik precision. Genom att kontrollera signifikanta siffror kan du möta dessa förväntningar utan efterbearbetning.  
* **Läsbarhet** – När data presenteras för slutanvändare förbättrar färre men meningsfulla siffror tydligheten.

## Vanliga variationer och kantfall

### Exportera ett helt område

Om du behöver **export excel to txt** för ett specifikt område snarare än hela bladet, sätt egenskapen `setRange` på `TxtSaveOptions`.

```java
txtOptions.setRange("A1:B10"); // only export cells A1 through B10
```

### Använda en anpassad avgränsare

Som standard separerar Aspose.Cells kolumner med ett tab‑tecken. För att ändra avgränsaren (t.ex. till ett kommatecken), använd:

```java
txtOptions.setSeparator(',');
```

### Hantera tomma celler

Tomma celler skrivs som tomma strängar. Om du föredrar en platshållare som `NULL`, konfigurera:

```java
txtOptions.setEmptyCellString("NULL");
```

### Stora arbetsböcker

När du arbetar med arbetsblad som innehåller miljontals rader, aktivera streaming för att minska minnesförbrukningen:

```java
txtOptions.setEnableMemoryOptimization(true);
```

## Pro‑tips

* **Återanvänd samma `TxtSaveOptions`**‑objekt för flera sparningar om formateringsreglerna förblir oförändrade. Detta undviker upprepad objektskapning.  
* **Validera utdata** genom att läsa den genererade TXT‑filen med en `BufferedReader` och kontrollera antalet siffror. Automatiserade tester hjälper till att garantera att inställningen **keep significant digits** aldrig degraderas.  
* **Licensplacering** – Placera din Aspose.Cells‑licensfil (`Aspose.Total.lic`) i klassvägens rot. Anropa `License license = new License(); license.setLicense("Aspose.Total.lic");` innan du skapar arbetsboken för att undvika evaluerings‑vattenmärken.

## Slutsats

Du vet nu **hur du exporterar txt** från en Excel‑arbetsbok med Java och Aspose.Cells, hur du **sätter signifikanta siffror**, hur du **behåller signifikanta siffror** i den exporterade filen, och hur du **sparar arbetsboken som txt** med full kontroll över utdataformatet. Detta tillvägagångssätt fungerar för enkla cell‑exempel såväl som stora dataset, och ger dig flexibiliteten att anpassa exportprocessen till en mängd olika downstream‑system.

Utforska sedan relaterade ämnen som **export excel to csv**, **convert Excel to JSON with Aspose.Cells**, eller **apply custom number formats before export**. Alla dessa bygger på samma API‑yta och kan ytterligare effektivisera dina data‑utbytesarbetsflöden.

Känn dig fri att experimentera med olika sifferräkningar, avgränsare och områdesval för att matcha exakt de krav ditt projekt har. Lycka till med kodandet!


## Vad bör du lära dig härnäst?


Följande handledningar täcker närliggande ämnen som bygger på teknikerna som demonstreras i den här guiden. Varje resurs innehåller kompletta fungerande kodexempel med steg‑för‑steg‑förklaringar för att hjälpa dig bemästra ytterligare API‑funktioner och utforska alternativa implementationsmetoder i dina egna projekt.

- [Save Excel as txt – Complete C# Guide to Export Numbers with Significant Digits](/cells/english/net/converting-excel-files-to-other-formats/save-excel-as-txt-complete-c-guide-to-export-numbers-with-si/)
- [How to export Excel to TXT with limited significant digits using Java](/cells/english/java/excel-import-export/how-to-export-excel-to-txt-with-limited-significant-digits-u/)
- [Set Custom Cell Separator – Export Excel Table to TXT](/cells/english/java/excel-import-export/set-custom-cell-separator-export-excel-table-to-txt/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}