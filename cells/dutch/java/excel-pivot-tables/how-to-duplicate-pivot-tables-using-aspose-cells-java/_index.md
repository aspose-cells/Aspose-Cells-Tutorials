---
category: general
date: 2026-12-02
description: Hoe pivot‑tabellen in Excel te dupliceren met Aspose.Cells Java. Leer
  hoe je rijen kopieert, pivots behoudt en de werkmap efficiënt opslaat.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to duplicate pivot
- how to copy rows
- copy rows excel workbook
- copy rows with pivot
- aspose.cells copy rows
language: nl
lastmod: 2026-12-02
og_description: Hoe draaitabellen te dupliceren met Aspose.Cells Java. Volg deze stapsgewijze
  handleiding om rijen te kopiëren, de draaitabel intact te houden en het werkboek
  op te slaan.
og_image_alt: Screenshot showing how to duplicate pivot tables by copying rows in
  an Excel workbook
og_title: Draaitabellen dupliceren in Excel met Aspose.Cells Java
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
title: Hoe draaitabellen dupliceren met Aspose.Cells Java
url: /nl/java/excel-pivot-tables/how-to-duplicate-pivot-tables-using-aspose-cells-java/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Hoe draaitabellen te dupliceren met Aspose.Cells Java

Als je **hoe draaitabellen te dupliceren** in een Excel-werkmap nodig hebt, laat deze gids je een complete, kant-en-klare oplossing zien. Door rijen te kopiëren die de oorspronkelijke draaitabel bevatten, maakt Aspose.Cells automatisch een duplicaat van de draaitabel op de nieuwe locatie, waarbij alle gegevensverbindingen en opmaak behouden blijven.

Rijen kopiëren in Excel kan lastig zijn wanneer er een draaitabel bij betrokken is, maar Aspose.Cells behandelt de onderliggende bereiklogica voor je. In de onderstaande secties zie je hoe je **hoe rijen te kopiëren** kunt doen, de draaitabel intact houdt, en het gewijzigde bestand opslaat — allemaal met gewone Java-code.

## Vereisten

- Java 17 (of hoger) geïnstalleerd en geconfigureerd in je IDE.
- Aspose.Cells for Java 23.9 of nieuwer. Je kunt het verkrijgen via de [Aspose website](https://purchase.aspose.com/).
- Een Excel-werkmap (`input.xlsx`) die minstens één draaitabel bevat op het eerste werkblad.
- Basiskennis van de Java-projectstructuur en Maven/Gradle-dependency‑beheer.

## Stap 1: Laad de werkmap die de draaitabel bevat

De eerste handeling is het openen van de bronwerkmap. Aspose.Cells leest het bestand in een `Workbook`‑object, waardoor je toegang krijgt tot elk werkblad, elke cel en elke draaitabel.

```java
import com.aspose.cells.*;

public class CopyPivotTableTutorial {
    public static void main(String[] args) throws Exception {
        // Load the workbook that contains the pivot table
        Workbook workbook = new Workbook("YOUR_DIRECTORY/input.xlsx");
```

**Waarom dit belangrijk is:** Het laden van het bestand creëert een in‑memory representatie, zodat volgende bewerkingen zoals **rijen kopiëren met draaitabel** worden uitgevoerd zonder het oorspronkelijke bestand op schijf te wijzigen.

## Stap 2: Toegang tot het werkblad waar de draaitabel zich bevindt

De meeste werkmappen plaatsen de draaitabel op het eerste blad, maar je kunt elk blad selecteren op index of naam. Hier pakken we het eerste werkblad (`0`‑gebaseerde index).

```java
        // Access the first worksheet where the pivot table resides
        Worksheet worksheet = workbook.getWorksheets().get(0);
```

**Tip:** Als je meerdere draaitabellen hebt, gebruik dan `worksheet.getPivotTables().get(index)` om een specifieke te selecteren voordat je rijen kopieert.

## Stap 3: Kopieer rijen 0‑20 om te starten bij rij 30 (dupliceer de draaitabel)

De `copyRows`‑methode kopieert een heel blok rijen, inclusief eventuele ingesloten draaitabellen. De onderstaande aanroep kopieert rijen 0‑20 en plaatst het duplicaat beginnend bij rij 30.

```java
        // Copy rows 0‑20 to start at row 30.
        // This range copy also duplicates the pivot table within the new area.
        worksheet.getCells().copyRows(0, 20, 30);
```

**Hoe het werkt:**  
- `firstRow` = 0 – de index van de eerste te kopiëren rij (nul‑gebaseerd).  
- `totalRows` = 20 – aantal rijen om te kopiëren.  
- `newRowIndex` = 30 – de startrij van de bestemming.  

Omdat het bronbereik een draaitabel bevat, maakt Aspose.Cells automatisch een nieuwe draaitabeldefinitie aan in het bestemmingsbereik. Dit is de kern van **hoe draaitabellen te dupliceren** zonder handmatig de draaitabel‑cache opnieuw te maken.

### Veelvoorkomende variaties

| Variatie | Codefragment | Wanneer te gebruiken |
|-----------|--------------|----------------------|
| Kopieer een ander bereik | `worksheet.getCells().copyRows(5, 10, 50);` | Wanneer de draaitabel op een latere rij begint. |
| Alleen oorspronkelijke opmaak behouden | `CopyOptions options = new CopyOptions(); options.setPasteType(PasteType.ALL); worksheet.getCells().copyRows(0, 20, 30, options);` | Als je fijnmazige controle nodig hebt over wat er gekopieerd wordt. |
| Meerdere draaitabellen dupliceren | Loop over `worksheet.getPivotTables()` and call `copyRows` for each pivot’s range. | Werkmappen met meerdere draaitabellen op hetzelfde blad. |

## Stap 4: Sla de gewijzigde werkmap op

Na de kopieerbewerking schrijf je de werkmap terug naar schijf. Je kunt het oorspronkelijke bestand overschrijven of een nieuw bestand aanmaken.

```java
        // Save the modified workbook with the copied pivot table
        workbook.save("YOUR_DIRECTORY/output.xlsx");
    }
}
```

**Resultaatverificatie:** Open `output.xlsx` in Excel. Je ziet de oorspronkelijke draaitabel ongewijzigd, plus een tweede draaitabel die start bij rij 31 (aangezien rijen nul‑gebaseerd zijn, is rij 30 de 31e rij). Alle gegevensvelden, filters en berekende items blijven behouden.

## Volledig, uitvoerbaar voorbeeld

Door de onderdelen samen te voegen, hier is het volledige programma dat je kunt plakken in een Java‑klasse en direct kunt uitvoeren:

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

**Verwachte output:**  
- `output.xlsx` bevat de oorspronkelijke draaitabel op de oorspronkelijke locatie.  
- Een tweede draaitabel verschijnt beginnend bij rij 31, die de oorspronkelijke lay-out en gegevensbron weerspiegelt.

Je kunt nu de gedupliceerde draaitabel gebruiken voor vergelijkende analyses, rapportage over verschillende periodes, of simpelweg als back‑upkopie.

## Randgevallen en best‑practice tips

### 1. Meerdere draaitabellen op hetzelfde blad

Als het bronbereik meer dan één draaitabel bevat, dupliceert `copyRows` **alle** draaitabellen in dat bereik. Om één draaitabel te kopiëren, isoleer je eerst het bereik:

```java
int pivotStart = worksheet.getPivotTables().get(0).getRow();
int pivotRows = worksheet.getPivotTables().get(0).getRowCount();
worksheet.getCells().copyRows(pivotStart, pivotRows, newRow);
```

### 2. Grote werkmappen

Het kopiëren van duizenden rijen kan veel geheugen verbruiken. Gebruik `Workbook.setMemorySetting(MemorySetting.MEMORY_PREFERENCE)` om Aspose.Cells in een low‑memory modus te laten werken.

### 3. Formules behouden die naar de oorspronkelijke draaitabel verwijzen

Formules die naar de oorspronkelijke draaitabel verwijzen blijven ongewijzigd. Als je wilt dat ze naar de nieuwe draaitabel verwijzen, pas dan de formules aan na het kopiëren:

```java
worksheet.getCells().replace("\\$A\\$1", "$A$31", new ReplaceOptions(ReplaceOptions.REGEX));
```

### 4. Wanneer de draaitabel een externe gegevensbron gebruikt

De gedupliceerde draaitabel blijft dezelfde externe verbinding gebruiken. Zorg ervoor dat de verbinding nog geldig is, of maak deze opnieuw aan met `PivotTable.setDataSource()`.

### 5. Rijen kopiëren zonder draaitabel

Als het bronbereik **geen** draaitabel bevat, gedraagt `copyRows` zich als een normale rij‑kopie. Dit is handig wanneer je **rijen wilt kopiëren in een Excel‑werkmap** voor andere doeleinden, zoals het verplaatsen van koprijen.

## Veelgestelde vragen

**V: Kopieert `copyRows` ook celstijlen?**  
A: Ja. Standaard kopieert Aspose.Cells waarden, formules, opmaak en samengevoegde cellen. Gebruik `CopyOptions` om dit gedrag te wijzigen.

**V: Kan ik rijen naar een ander werkblad kopiëren?**  
A: Niet rechtstreeks met `copyRows`. Kopieer in plaats daarvan het bereik naar een `Range`‑object en gebruik vervolgens `range.copy(anotherWorksheet.getCells())`.

**V: Wat als de doelrij al gegevens bevat?**  
A: De methode overschrijft bestaande rijen beginnend bij de doel‑index. Maak de doelrijen eerst leeg als je ze wilt behouden.

## Conclusie

Je weet nu **hoe draaitabellen te dupliceren** in een Excel‑werkmap door gebruik te maken van de `copyRows`‑methode van Aspose.Cells Java

## Wat moet je hierna leren?

De volgende tutorials behandelen nauw verwante onderwerpen die voortbouwen op de technieken die in deze gids worden gedemonstreerd. Elke bron bevat volledige werkende code‑voorbeelden met stap‑voor‑stap‑uitleg om je te helpen extra API‑functies onder de knie te krijgen en alternatieve implementatie‑benaderingen in je eigen projecten te verkennen.

- [Hoe draaitabel te kopiëren in Java met Aspose.Cells – stap‑voor‑stap gids](/cells/english/java/excel-pivot-tables/how-to-copy-pivot-table-in-java-with-aspose-cells-step-by-st/)
- [Hoe draaitabellen te kopiëren tussen Excel‑werkmappen in Java](/cells/english/java/excel-pivot-tables/how-to-copy-pivot-tables-between-excel-workbooks-in-java/)
- [Hoe draaitabellen te maken in Excel met Aspose.Cells voor Java&#58; Een uitgebreide gids](/cells/english/java/data-analysis/create-pivot-tables-excel-aspose-cells-java/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}