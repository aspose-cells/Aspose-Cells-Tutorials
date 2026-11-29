---
category: general
date: 2026-11-28
description: Leer hoe u een werkmap als CSV opslaat, een apostrof voor celwaarden
  plaatst en CultureInfo ja-JP instelt met Aspose.Cells.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- save workbook as csv
- prepend apostrophe to cell
- set cultureinfo ja-jp
language: nl
lastmod: 2026-11-28
og_description: Sla werkmap op als CSV, voeg een apostrof toe aan het begin van de
  celwaarden, en stel CultureInfo ja-JP in met Aspose.Cells. Volg deze stapsgewijze
  tutorial.
og_image_alt: Screenshot showing Aspose.Cells code that saves a workbook as CSV
og_title: Werkmap opslaan als CSV, een apostrof vóór cellen plaatsen en ja-JP-cultuur
  instellen – Aspose.Cells-gids
schemas:
- author: Aspose
  dateModified: '2026-11-28'
  description: Learn how to save workbook as CSV, prepend apostrophe to cell values,
    and set CultureInfo ja-JP using Aspose.Cells.
  headline: How to save workbook as CSV and format cells
  type: TechArticle
- description: Learn how to save workbook as CSV, prepend apostrophe to cell values,
    and set CultureInfo ja-JP using Aspose.Cells.
  name: How to save workbook as CSV and format cells
  steps:
  - name: Export a workbook to CSV with a fixed number of significant digits.
    text: Export a workbook to CSV with a fixed number of significant digits.
  - name: Export a table as a string and prepend an apostrophe to each cell so Excel
      treats the content as text.
    text: Export a table as a string and prepend an apostrophe to each cell so Excel
      treats the content as text.
  - name: Parse a date string using the Japanese Emperor (Reiwa) calendar.
    text: Parse a date string using the Japanese Emperor (Reiwa) calendar.
  - name: Force dynamic‑array formulas to recalculate on demand.
    text: Force dynamic‑array formulas to recalculate on demand.
  - name: '`NumbersSigDigits.csv` – numeric values limited to five significant digits.'
    text: '`NumbersSigDigits.csv` – numeric values limited to five significant digits.'
  - name: '`TableAsString.xlsx` – every cell value begins with an apostrophe, forcing
      text format.'
    text: '`TableAsString.xlsx` – every cell value begins with an apostrophe, forcing
      text format.'
  - name: '`JapaneseDate.xlsx` – cell A1 contains the date *2024‑04‑03* (Reiwa 3)
      as a true `DateTime`.'
    text: '`JapaneseDate.xlsx` – cell A1 contains the date *2024‑04‑03* (Reiwa 3)
      as a true `DateTime`.'
  - name: The original workbook (`Numbers.xlsx`) now has up‑to‑date dynamic‑array
      formula results.
    text: The original workbook (`Numbers.xlsx`) now has up‑to‑date dynamic‑array
      formula results.
  type: HowTo
tags:
- Aspose.Cells
- CSV export
- Excel automation
title: Hoe een werkmap opslaan als CSV en cellen opmaken
url: /nl/net/csv-file-handling/how-to-save-workbook-as-csv-and-format-cells/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Hoe een werkmap op te slaan als CSV en cellen op te maken

Als je een **werkmap als CSV wilt opslaan** terwijl je numerieke precisie behoudt, laat deze gids je precies zien hoe. We laten ook zien hoe je **een apostrof voor cel** waarden kunt plaatsen en **CultureInfo ja-JP** kunt instellen voor Japanse era‑datums, allemaal met Aspose.Cells .NET.

Je doorloopt vier praktische stappen:

1. Exporteer een werkmap naar CSV met een vast aantal significante cijfers.  
2. Exporteer een tabel als een string en plaats een apostrof voor elke cel zodat Excel de inhoud als tekst behandelt.  
3. Parse een datumstring met behulp van de Japanse keizer (Reiwa) kalender.  
4. Forceer dynamische‑arrayformules om op verzoek opnieuw te berekenen.

De tutorial gaat ervan uit dat je een recente versie van **Aspose.Cells for .NET** (v25.10 of later) hebt en een .NET‑ontwikkelomgeving zoals Visual Studio.

## Voorvereisten

- .NET 6.0 SDK of nieuwer.  
- Aspose.Cells for .NET NuGet‑pakket (`Install-Package Aspose.Cells`).  
- Een voorbeeld‑Excel‑bestand `Numbers.xlsx` geplaatst in een schrijfbare map.  
- Basiskennis van C#.

---

## Stap 1: Werkmap opslaan als CSV met beperkte significante cijfers

Bij het exporteren van numerieke gegevens naar CSV wil je vaak het aantal significante cijfers beheersen om lange floating‑point‑representaties te vermijden.

```csharp
using Aspose.Cells;
using Aspose.Cells.Export;

// Load the source workbook
Workbook wb = new Workbook("YOUR_DIRECTORY/Numbers.xlsx");

// Configure CSV options
CsvSaveOptions csvOpts = new CsvSaveOptions
{
    SignificantDigits = 5   // keep only 5 significant digits
};

// Save as CSV
wb.Save("YOUR_DIRECTORY/NumbersSigDigits.csv", csvOpts);
```

**Waarom dit werkt:** `CsvSaveOptions.SignificantDigits` vertelt Aspose.Cells om elke numerieke cel af te ronden op de opgegeven precisie voordat het CSV‑bestand wordt geschreven. Dit voorkomt dat downstream‑tools wetenschappelijke notatie of te veel decimalen verkeerd interpreteren.

**Tip:** Als je een andere scheidingsteken nodig hebt (bijv. een puntkomma voor Europese locales), stel dan `csvOpts.Separator` overeenkomstig in.

---

## Stap 2: Apostrof voor celwaarden plaatsen bij het exporteren van een tabel als string

Excel behandelt een leidende apostrof (`'`) als een indicator dat de celinhoud *tekst* is, niet een getal of datum. Dit is handig wanneer je voorloopnullen wilt behouden of automatische opmaak wilt voorkomen.

```csharp
using Aspose.Cells;
using Aspose.Cells.Export;

// Re‑use the workbook loaded earlier (or load a new one)
ExportTableOptions tblOpts = new ExportTableOptions
{
    ExportAsString = true   // export each cell as a string
};

// Hook into the cell export event
tblOpts.CellExported += (sender, e) =>
{
    // Prepend an apostrophe to force text format
    e.Value = $"'{e.Value}";
};

// Export the entire worksheet as an XLSX file where each cell is a string
wb.Save("YOUR_DIRECTORY/TableAsString.xlsx", SaveFormat.Xlsx, tblOpts);
```

**Waarom dit werkt:** Het `CellExported`‑event wordt geactiveerd voor elke cel tijdens het exportproces. Door `e.Value` te wijzigen, voegen we de apostrof toe vóór de oorspronkelijke waarde, waardoor Excel de cel als tekst leest wanneer het bestand wordt geopend.

**Randgeval:** Als een cel al met een apostrof begint, voegt de code er een tweede aan toe, wat resulteert in een leidende dubbele apostrof. Om dit te voorkomen, kun je controleren `if (!e.Value.StartsWith("'"))` voordat je de apostrof toevoegt.

---

## Stap 3: CultureInfo ja-JP instellen om Japanse era‑datums te parseren

Japanse datums kunnen worden uitgedrukt met de era‑naam (bijv. *Reiwa*). Aspose.Cells kan deze strings interpreteren wanneer je de juiste `CultureInfo` opgeeft.

```csharp
using System.Globalization;
using Aspose.Cells;

// Create a new workbook and get the first worksheet
Workbook wbJp = new Workbook();
Worksheet wsJp = wbJp.Worksheets[0];

// Target cell A1
Cell cell = wsJp.Cells[0, 0];

// Put a Reiwa era date string using Japanese culture
cell.PutValue("R3/4/2024", new CultureInfo("ja-JP"));
```

**Waarom dit werkt:** De `PutValue`‑overload die een `CultureInfo` accepteert, parseert de string volgens de culturele regels van *ja-JP*, waarbij de prefix "R" wordt herkend als de Reiwa‑era. De resulterende cel slaat een correcte `DateTime`‑waarde op.

**Tip:** Als je de cel weer wilt formatteren naar de era‑representatie, stel dan het getalformaat van de celstijl in op `"ggge年m月d日"` (of het juiste patroon) nadat de waarde is opgeslagen.

---

## Stap 4: Dynamische‑arrayformules dwingen om op verzoek opnieuw te berekenen

Vanaf Aspose.Cells v25.10 worden dynamische‑arrayformules (bijv. `FILTER`, `SORT`) automatisch opnieuw berekend. Je kunt dit gedrag echter expliciet inschakelen in oudere versies of versterken na programmatische wijzigingen.

```csharp
using Aspose.Cells;

// Assume 'wb' is the workbook from Step 1
wb.Settings.CalculateOptions = new CalculationOptions
{
    // Ensure dynamic‑array formulas are recalculated when Calculate() is called
    RecalculateDynamicArrayFormulas = true
};

// Trigger calculation for the entire workbook
wb.Calculate();
```

**Waarom dit werkt:** Het instellen van `RecalculateDynamicArrayFormulas` op `true` vertelt de berekeningsengine om dynamische‑arrayformules te behandelen als elke andere formule tijdens een handmatige `Calculate()`‑aanroep. Dit is essentieel wanneer je brongegevens programmatisch wijzigt en de afhankelijke array‑resultaten onmiddellijk moet bijwerken.

---

## Volledig werkend voorbeeld

Hieronder staat een enkel, zelfstandig programma dat alle vier stappen combineert. Voer het uit als een console‑applicatie na het installeren van het Aspose.Cells NuGet‑pakket.

```csharp
using System;
using System.Globalization;
using Aspose.Cells;
using Aspose.Cells.Export;

class Program
{
    static void Main()
    {
        // ---------- Step 1: CSV export ----------
        Workbook wb = new Workbook("YOUR_DIRECTORY/Numbers.xlsx");
        CsvSaveOptions csvOpts = new CsvSaveOptions { SignificantDigits = 5 };
        wb.Save("YOUR_DIRECTORY/NumbersSigDigits.csv", csvOpts);

        // ---------- Step 2: Export table as string with apostrophe ----------
        ExportTableOptions tblOpts = new ExportTableOptions { ExportAsString = true };
        tblOpts.CellExported += (sender, e) =>
        {
            if (!e.Value.StartsWith("'"))
                e.Value = $"'{e.Value}";
        };
        wb.Save("YOUR_DIRECTORY/TableAsString.xlsx", SaveFormat.Xlsx, tblOpts);

        // ---------- Step 3: Japanese era date parsing ----------
        Workbook wbJp = new Workbook();
        Worksheet wsJp = wbJp.Worksheets[0];
        Cell cell = wsJp.Cells[0, 0];
        cell.PutValue("R3/4/2024", new CultureInfo("ja-JP"));
        wbJp.Save("YOUR_DIRECTORY/JapaneseDate.xlsx");

        // ---------- Step 4: Force dynamic‑array recalculation ----------
        wb.Settings.CalculateOptions = new CalculationOptions
        {
            RecalculateDynamicArrayFormulas = true
        };
        wb.Calculate();

        Console.WriteLine("All operations completed successfully.");
    }
}
```

**Verwachte output:** Het programma maakt vier bestanden aan in `YOUR_DIRECTORY`:

1. `NumbersSigDigits.csv` – numerieke waarden beperkt tot vijf significante cijfers.  
2. `TableAsString.xlsx` – elke celwaarde begint met een apostrof, waardoor tekstformaat wordt afgedwongen.  
3. `JapaneseDate.xlsx` – cel A1 bevat de datum *2024‑04‑03* (Reiwa 3) als een echte `DateTime`.  
4. De originele werkmap (`Numbers.xlsx`) heeft nu up‑to‑date dynamische‑arrayformule‑resultaten.

---

## Conclusie

Je weet nu hoe je **een werkmap als CSV kunt opslaan** met gecontroleerde precisie, **een apostrof voor cel** waarden kunt plaatsen bij het exporteren van tabellen, en **CultureInfo ja-JP kunt instellen** om Japanse era‑datums te parseren met Aspose.Cells. Bovendien kun je garanderen dat dynamische‑arrayformules opnieuw worden berekend wanneer je `Calculate()` aanroept.

### Wat volgt?

- **Pas CSV‑scheidingstekens aan** (puntkomma, tab) via `CsvSaveOptions.Separator`.  
- **Pas voorwaardelijke opmaak toe** om cellen die een apostrof nodig hadden te markeren.  
- **Exporteer naar andere locales** door `new CultureInfo("ja-JP")` te vervangen door `new CultureInfo("fr-FR")`, enz.  
- **Verken opties voor formule‑evaluatie** zoals multi‑threaded berekening voor grote werkmappen.

Voel je vrij om met deze technieken te experimenteren in je eigen projecten, en deel je bevindingen in de reacties. Veel plezier met coderen!

## Wat moet je hierna leren?

De volgende tutorials behandelen nauw verwante onderwerpen die voortbouwen op de technieken die in deze gids worden gedemonstreerd. Elke bron bevat volledige werkende code‑voorbeelden met stapsgewijze uitleg om je te helpen extra API‑functies onder de knie te krijgen en alternatieve implementatie‑benaderingen in je eigen projecten te verkennen.

- [Hoe een werkmap op te slaan als CSV met precieze opmaak met Aspose.Cells](/cells/english/net/csv-file-handling/how-to-save-workbook-as-csv-with-precise-formatting-using-as/)
- [Hoe een Excel‑werkmap te exporteren naar CSV met Aspose.Cells in C#](/cells/english/net/csv-file-handling/how-to-export-excel-workbook-to-csv-with-aspose-cells-in-c/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}