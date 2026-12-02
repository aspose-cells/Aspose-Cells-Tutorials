---
category: general
date: 2026-12-02
description: Hur man duplicerar pivottabeller i Excel med Aspose.Cells Java. Lär dig
  hur du kopierar rader, bevarar pivottabeller och sparar arbetsboken effektivt.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to duplicate pivot
- how to copy rows
- copy rows excel workbook
- copy rows with pivot
- aspose.cells copy rows
language: sv
lastmod: 2026-12-02
og_description: Hur man duplicerar pivottabeller med Aspose.Cells Java. Följ den här
  steg‑för‑steg‑guiden för att kopiera rader, behålla pivottabellen intakt och spara
  arbetsboken.
og_image_alt: Screenshot showing how to duplicate pivot tables by copying rows in
  an Excel workbook
og_title: Duplicera pivottabeller i Excel med Aspose.Cells Java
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
title: Hur man duplicerar pivottabeller med Aspose.Cells Java
url: /sv/java/excel-pivot-tables/how-to-duplicate-pivot-tables-using-aspose-cells-java/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# How to duplicate pivot tables using Aspose.Cells Java

Om du behöver **how to duplicate pivot** tabeller i en Excel-arbetsbok visar den här guiden en komplett, färdig‑körbar lösning. Genom att kopiera rader som innehåller den ursprungliga pivottabellen skapar Aspose.Cells automatiskt en duplicerad pivottabell på den nya platsen och bevarar alla datakopplingar och formatering.

Att kopiera rader i Excel kan vara knepigt när en pivottabell är inblandad, men Aspose.Cells hanterar den underliggande områdeslogiken åt dig. I avsnitten nedan kommer du att se hur man **how to copy rows**, behåller pivottabellen intakt och sparar den modifierade filen — allt med ren Java‑kod.

## Förutsättningar

- Java 17 (eller senare) installerat och konfigurerat i din IDE.
- Aspose.Cells för Java 23.9 eller nyare. Du kan skaffa det från [Aspose website](https://purchase.aspose.com/).
- En Excel-arbetsbok (`input.xlsx`) som innehåller minst en pivottabell på det första kalkylbladet.
- Grundläggande kunskap om Java‑projektstruktur och Maven/Gradle‑beroendehantering.

## Steg 1: Läs in arbetsboken som innehåller pivottabellen

Den första operationen är att öppna källarbetsboken. Aspose.Cells läser filen till ett `Workbook`‑objekt, vilket ger dig åtkomst till varje kalkylblad, cell och pivottabell.

```java
import com.aspose.cells.*;

public class CopyPivotTableTutorial {
    public static void main(String[] args) throws Exception {
        // Load the workbook that contains the pivot table
        Workbook workbook = new Workbook("YOUR_DIRECTORY/input.xlsx");
```

**Varför detta är viktigt:** Att läsa in filen skapar en minnesrepresentation, så efterföljande operationer som **copy rows with pivot** utförs utan att ändra originalfilen på disken.

## Steg 2: Åtkomst till kalkylbladet där pivottabellen finns

De flesta arbetsböcker placerar pivottabellen på det första bladet, men du kan välja vilket blad som helst via index eller namn. Här hämtar vi det första kalkylbladet (`0`‑baserat index).

```java
        // Access the first worksheet where the pivot table resides
        Worksheet worksheet = workbook.getWorksheets().get(0);
```

**Tips:** Om du har flera pivottabeller, använd `worksheet.getPivotTables().get(index)` för att rikta in dig på en specifik innan du kopierar rader.

## Steg 3: Kopiera rader 0‑20 för att börja på rad 30 (duplicera pivottabellen)

`copyRows`‑metoden kopierar ett helt block av rader, inklusive eventuella inbäddade pivottabeller. Anropet nedan kopierar rader 0‑20 och infogar dupliceringen som startar på rad 30.

```java
        // Copy rows 0‑20 to start at row 30.
        // This range copy also duplicates the pivot table within the new area.
        worksheet.getCells().copyRows(0, 20, 30);
```

**Hur det fungerar:**  
- `firstRow` = 0 – indexet för den första raden att kopiera (noll‑baserat).  
- `totalRows` = 20 – antal rader att kopiera.  
- `newRowIndex` = 30 – startrad för destinationen.  

Eftersom källområdet innehåller en pivottabell skapar Aspose.Cells automatiskt en ny pivottabelldefinition i destinationsområdet. Detta är kärnan i **how to duplicate pivot** utan att manuellt återskapa pivottabellens cache.

### Vanliga variationer

| Variation | Kodsnutt | När det ska användas |
|-----------|----------|----------------------|
| Kopiera ett annat område | `worksheet.getCells().copyRows(5, 10, 50);` | När pivottabellen börjar på en senare rad. |
| Bevara endast originalformatering | `CopyOptions options = new CopyOptions(); options.setPasteType(PasteType.ALL); worksheet.getCells().copyRows(0, 20, 30, options);` | Om du behöver fin‑granulär kontroll över vad som kopieras. |
| Duplicera flera pivottabeller | Loop over `worksheet.getPivotTables()` and call `copyRows` for each pivot’s range. | Arbetsböcker med flera pivottabeller på samma blad. |

## Steg 4: Spara den modifierade arbetsboken

Efter kopieringsoperationen skriver du arbetsboken tillbaka till disk. Du kan skriva över originalfilen eller skapa en ny.

```java
        // Save the modified workbook with the copied pivot table
        workbook.save("YOUR_DIRECTORY/output.xlsx");
    }
}
```

**Verifiering av resultat:** Öppna `output.xlsx` i Excel. Du kommer att se den ursprungliga pivottabellen oförändrad, samt en andra pivottabell som startar på rad 31 (eftersom rader är noll‑baserade, är rad 30 den 31:a raden). Alla datafält, filter och beräknade objekt bevaras.

## Fullt, körbart exempel

När vi sätter ihop bitarna, här är det kompletta programmet som du kan klistra in i en Java‑klass och köra omedelbart:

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

**Förväntat resultat:**  
- `output.xlsx` innehåller den ursprungliga pivottabellen på sin ursprungliga plats.  
- En andra pivottabell visas med början på rad 31, och speglar den ursprungliga layouten och datakällan.

Du kan nu använda den duplicerade pivottabellen för jämförande analyser, rapportering av olika tidsperioder, eller helt enkelt som en säkerhetskopia.

## Edge‑fall och bästa‑praxis‑tips

### 1. Flera pivottabeller på samma blad

Om källområdet innehåller mer än en pivottabell duplicerar `copyRows` **alla** pivottabeller i det området. För att kopiera en enskild pivottabell, isolera dess område först:

```java
int pivotStart = worksheet.getPivotTables().get(0).getRow();
int pivotRows = worksheet.getPivotTables().get(0).getRowCount();
worksheet.getCells().copyRows(pivotStart, pivotRows, newRow);
```

### 2. Stora arbetsböcker

Att kopiera tusentals rader kan förbruka minne. Använd `Workbook.setMemorySetting(MemorySetting.MEMORY_PREFERENCE)` för att låta Aspose.Cells arbeta i ett lågminnesläge.

### 3. Bevara formler som refererar till den ursprungliga pivottabellen

Formler som pekar på den ursprungliga pivottabellen förblir oförändrade. Om du behöver att de refererar till den nya pivottabellen, justera formlerna efter kopieringen:

```java
worksheet.getCells().replace("\\$A\\$1", "$A$31", new ReplaceOptions(ReplaceOptions.REGEX));
```

### 4. När pivottabellen använder en extern datakälla

Den duplicerade pivottabellen fortsätter att använda samma externa anslutning. Säkerställ att anslutningen fortfarande är giltig, eller återskapa den med `PivotTable.setDataSource()`.

### 5. Kopiera rader utan en pivottabell

Om källområdet **inte** innehåller en pivottabell beter sig `copyRows` som en vanlig radkopiering. Detta är användbart när du vill **copy rows excel workbook** för andra ändamål, såsom att flytta rubrikrader.

## Vanliga frågor

**Q: Kopierar `copyRows` också cellstilar?**  
A: Ja. Som standard kopierar Aspose.Cells värden, formler, format och sammanslagna celler. Använd `CopyOptions` för att ändra detta beteende.

**Q: Kan jag kopiera rader till ett annat kalkylblad?**  
A: Inte direkt med `copyRows`. Kopiera istället området till ett `Range`‑objekt och använd sedan `range.copy(anotherWorksheet.getCells())`.

**Q: Vad händer om destinationsraden redan innehåller data?**  
A: Metoden skriver över befintliga rader som startar på destinationsindexet. Rensa mål‑raderna först om du behöver bevara dem.

## Slutsats

Du vet nu hur man **how to duplicate pivot** tabeller i en Excel‑arbetsbok genom att använda Aspose.Cells Javas `copyRows`‑metod

## Vad bör du lära dig härnäst?

Följande handledningar täcker närliggande ämnen som bygger på teknikerna som demonstreras i den här guiden. Varje resurs innehåller kompletta fungerande kodexempel med steg‑för‑steg‑förklaringar för att hjälpa dig bemästra ytterligare API‑funktioner och utforska alternativa implementationsmetoder i dina egna projekt.

- [Hur man kopierar pivottabell i Java med Aspose.Cells – steg‑för‑steg‑guide](/cells/english/java/excel-pivot-tables/how-to-copy-pivot-table-in-java-with-aspose-cells-step-by-st/)
- [Hur man kopierar pivottabeller mellan Excel‑arbetsböcker i Java](/cells/english/java/excel-pivot-tables/how-to-copy-pivot-tables-between-excel-workbooks-in-java/)
- [Hur man skapar pivottabeller i Excel med Aspose.Cells för Java&#58; En omfattande guide](/cells/english/java/data-analysis/create-pivot-tables-excel-aspose-cells-java/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}