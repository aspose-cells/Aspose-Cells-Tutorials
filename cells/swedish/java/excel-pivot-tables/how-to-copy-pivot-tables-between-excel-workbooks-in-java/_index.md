---
category: general
date: 2027-01-01
description: Hur man kopierar pivottabeller i Java med Aspose.Cells. Lär dig att duplicera
  pivottabeller, definiera pivottabellens område och kopiera område mellan arbetsböcker.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to copy pivot
- duplicate pivot table
- duplicate excel pivot
- define pivot table range
- copy range between workbooks
language: sv
lastmod: 2027-01-01
og_description: Hur man kopierar pivottabeller i Java med Aspose.Cells. Denna guide
  visar hur du duplicerar pivottabeller, definierar pivottabellens område och kopierar
  område mellan arbetsböcker.
og_image_alt: Screenshot showing how to copy pivot tables between Excel workbooks
  in Java
og_title: Hur man kopierar pivottabeller mellan Excel‑arbetsböcker i Java
schemas:
- author: Aspose
  dateModified: '2027-01-01'
  description: How to copy pivot tables in Java using Aspose.Cells. Learn to duplicate
    pivot tables, define pivot table range, and copy range between workbooks.
  headline: How to copy pivot tables between Excel workbooks in Java
  type: TechArticle
- description: How to copy pivot tables in Java using Aspose.Cells. Learn to duplicate
    pivot tables, define pivot table range, and copy range between workbooks.
  name: How to copy pivot tables between Excel workbooks in Java
  steps:
  - name: '**Loads** the source file (`source.xlsx`).'
    text: '**Loads** the source file (`source.xlsx`).'
  - name: '**Defines** the exact area that holds the pivot (`A1:G20`).'
    text: '**Defines** the exact area that holds the pivot (`A1:G20`).'
  - name: '**Creates** a brand‑new workbook to avoid cache collisions.'
    text: '**Creates** a brand‑new workbook to avoid cache collisions.'
  - name: '**Copies** the range from source to destination, preserving the pivot definition.'
    text: '**Copies** the range from source to destination, preserving the pivot definition.'
  - name: '**Saves** the result as `dest.xlsx`.'
    text: '**Saves** the result as `dest.xlsx`.'
  type: HowTo
tags:
- Java
- Aspose.Cells
- Excel automation
- Pivot tables
title: Hur man kopierar pivottabeller mellan Excel‑arbetsböcker i Java
url: /sv/java/excel-pivot-tables/how-to-copy-pivot-tables-between-excel-workbooks-in-java/
---

# Så kopierar du pivottabeller mellan Excel‑arbetsböcker i Java

Om du behöver **how to copy pivot** tabeller från en arbetsbok till en annan, ger den här guiden en komplett, färdig‑att‑köra lösning. Oavsett om du bygger en rapporteringsmotor eller automatiserar datakonsolidering, kommer du att se exakt hur du duplicerar en pivottabell utan att förlora dess definition eller formatering.

Att kopiera en pivottabell är mer än att flytta råa celler; du måste bevara pivot‑cachen och det underliggande området. I stegen nedan kommer vi att **duplicate pivot table** objekt, **define pivot table range**, och **copy range between workbooks** med hjälp av Aspose.Cells for Java‑biblioteket.

## Vad du behöver

- Java 17 eller nyare (koden kompileras även med JDK 8+)
- Aspose.Cells for Java (version 23.10 eller senare) – lägg till Maven‑beroendet som visas i det första kodblocket
- Två Excel‑filer: en källarbetsbok som innehåller pivottabellen och en tom destinationsarbetsbok (handledningen skapar destinationen automatiskt)

## Steg 1: Lägg till Aspose.Cells i ditt projekt

```xml
<!-- pom.xml -->
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-cells</artifactId>
    <version>23.10</version>
</dependency>
```

Att lägga till beroendet gör klasserna `Workbook`, `Worksheet` och `Range` tillgängliga. När bygget är klart kan du börja skriva Java‑kod som **how to copy pivot** data.

## Steg 2: Läs in källarbetsboken och lokalisera pivottabellens område

```java
import com.aspose.cells.*;

public class PivotCopyDemo {
    public static void main(String[] args) throws Exception {

        // Load the source workbook that already contains a pivot table
        Workbook sourceWorkbook = new Workbook("YOUR_DIRECTORY/source.xlsx");

        // Get the first worksheet (adjust the index if your pivot lives elsewhere)
        Worksheet sourceWorksheet = sourceWorkbook.getWorksheets().get(0);

        // Define the range that encloses the entire pivot table.
        // This is the essential part of "define pivot table range".
        Range pivotRange = sourceWorksheet.getCells().createRange("A1:G20");

        // -------------------------------------------------------------
        // From here we will duplicate the pivot table into a new workbook.
        // -------------------------------------------------------------
```

**Why we define the range**: Aspose.Cells behandlar en pivottabell som en grupperad uppsättning celler. Genom att explicit skapa ett `Range` som täcker pivoten garanterar vi att cachen och fältinställningarna följer med data. Att hoppa över detta steg resulterar ofta i en enkel kopia av värden, vilket undergräver syftet med **duplicate excel pivot**‑operationer.

## Steg 3: Skapa destinationsarbetsboken

```java
        // Create an empty workbook that will receive the copied pivot
        Workbook destinationWorkbook = new Workbook();
        Worksheet destinationWorksheet = destinationWorkbook.getWorksheets().get(0);
```

Att skapa en ny arbetsbok säkerställer att destinationen inte redan innehåller en konfliktande pivot‑cache. Detta tillvägagångssätt är det säkraste sättet att **duplicate pivot table** objekt.

## Steg 4: Kopiera det definierade området – kärnan i "copy range between workbooks"

```java
        // Perform the actual copy. The source range includes the pivot definition.
        destinationWorksheet.getCells().copyRange(
                pivotRange,
                destinationWorksheet.getCells().createRange("A1")
        );

        // Save the new workbook
        destinationWorkbook.save("YOUR_DIRECTORY/dest.xlsx");
    }
}
```

`copyRange`‑metoden kopierar allt inom `pivotRange`, inklusive pivot‑cachen, fältinställningarna och formateringen. Efter detta anrop innehåller destinationsarbetsboken en **duplicate excel pivot** som beter sig exakt som originalet.

### Vad koden gör, steg för steg

1. **Loads** källfilen (`source.xlsx`).  
2. **Defines** det exakta området som innehåller pivoten (`A1:G20`).  
3. **Creates** en helt ny arbetsbok för att undvika cache‑kollisioner.  
4. **Copies** området från källa till destination, och bevarar pivottabellens definition.  
5. **Saves** resultatet som `dest.xlsx`.

## Steg 5: Verifiera den duplicerade pivottabellen

Öppna `dest.xlsx` i Excel:

- Pivottabellen visas i cell `A1` på det första bladet.  
- Att uppdatera pivoten visar samma datakälla som originalet.  
- Formatering (kolumnbredder, talformat) är intakt.

Om du behöver kopiera flera pivoter, upprepa **Steg 2** med lämpliga områdesadresser och anropa `copyRange` för var och en.

## Hantera vanliga kantfall

| Situation | Hur man hanterar det |
|-----------|----------------------|
| **Pivot uses an external data source** | Efter kopiering, anropa `pivotTable.refresh()` för att återupprätta länken, eller ställ manuellt in datakällan med `pivotTable.setDataSource("Sheet1!A1:D100")`. |
| **Multiple worksheets contain related pivots** | Skapa ett destinationsblad för varje källblad, och kopiera sedan området till motsvarande blad. |
| **Preserving slicers or timelines** | Slicers är separata objekt; kopiera dem med `destinationWorksheet.getShapes().addCopy(sourceWorksheet.getShapes().get(i))`. |
| **Large workbooks ( > 10 MB )** | Använd `WorkbookSettings.setMemorySetting(MemorySetting.MEMORY_PREFERENCE)` innan inläsning för att minska minnesbelastningen. |

Dessa variationer håller din **duplicate excel pivot**‑logik robust i verkliga scenarier.

## Proffstips: Använd namngivna områden för framtidssäker kopiering

Istället för att hårdkoda `"A1:G20"` definierar du ett namngivet område i källarbetsboken (t.ex. `PivotArea`). Hämta det sedan med:

```java
Name pivotName = sourceWorkbook.getWorksheets().getNames().get("PivotArea");
Range pivotRange = pivotName.getRange();
```

Namngivna områden anpassar sig automatiskt om pivoten expanderar, så ditt **how to copy pivot**‑skript förblir giltigt utan kodändringar.

## Fullt, körbart exempel

```java
import com.aspose.cells.*;

public class PivotCopyDemo {
    public static void main(String[] args) throws Exception {

        // 1️⃣ Load the source workbook containing the pivot table
        Workbook sourceWorkbook = new Workbook("YOUR_DIRECTORY/source.xlsx");
        Worksheet sourceWorksheet = sourceWorkbook.getWorksheets().get(0);

        // 2️⃣ Define the range that includes the pivot table (define pivot table range)
        Range pivotRange = sourceWorksheet.getCells().createRange("A1:G20");

        // 3️⃣ Create a fresh destination workbook
        Workbook destinationWorkbook = new Workbook();
        Worksheet destinationWorksheet = destinationWorkbook.getWorksheets().get(0);

        // 4️⃣ Copy the defined range – this is the core of copy range between workbooks
        destinationWorksheet.getCells().copyRange(
                pivotRange,
                destinationWorksheet.getCells().createRange("A1")
        );

        // 5️⃣ Save the result
        destinationWorkbook.save("YOUR_DIRECTORY/dest.xlsx");

        System.out.println("Pivot table successfully duplicated!");
    }
}
```

När programmet körs skrivs *“Pivot table successfully duplicated!”* ut och skapar `dest.xlsx` med en exakt kopia av den ursprungliga pivoten. Detta kompletta kodexempel uppfyller kravet **how to copy pivot** utan att behöva externa skript.

## Slutsats

Du vet nu **how to copy pivot** tabeller mellan Excel‑arbetsböcker i Java. Genom att **define pivot table range**, använda **copy range between workbooks**, och spara resultatet, får du ett pålitligt **duplicate pivot table**‑arbetsflöde. Härifrån kan du:

- Utöka skriptet för att hantera flera pivoter eller arbetsblad.  
- Inkludera kopiering av slicers för rikare interaktivitet.  
- Automatisera processen i ett batch‑jobb som konsoliderar dussintals rapporter.

Känn dig fri att experimentera med de diskuterade variationerna och dela dina framgångshistorier i kommentarerna. Lycka till med kodandet!

## Vad bör du lära dig härnäst?

Följande handledningar täcker närbesläktade ämnen som bygger på teknikerna som demonstreras i den här guiden. Varje resurs innehåller kompletta fungerande kodexempel med steg‑för‑steg‑förklaringar för att hjälpa dig bemästra ytterligare API‑funktioner och utforska alternativa implementationsmetoder i dina egna projekt.

- [Kopiera pivottabell mellan arbetsböcker – Steg‑för‑steg Java‑guide](/cells/english/java/excel-pivot-tables/copy-pivot-table-between-workbooks-step-by-step-java-guide/)
- [Hur man duplicerar pivottabeller med Aspose.Cells Java](/cells/english/java/excel-pivot-tables/how-to-duplicate-pivot-tables-using-aspose-cells-java/)
- [Hur man kopierar en pivottabell mellan arbetsblad i Java](/cells/english/java/excel-pivot-tables/how-to-copy-a-pivot-table-between-worksheets-in-java/)