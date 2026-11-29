---
category: general
date: 2026-11-28
description: Converteer markdown naar Excel met Aspose.Cells en leer hoe je de EXPAND-functie
  in Excel kunt gebruiken voor dynamische arrays.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- convert markdown to Excel
- use expand function excel
- Aspose.Cells markdown import
- Excel dynamic arrays
- Smart Marker IF condition
- Preserve frozen rows HTML
language: nl
lastmod: 2026-11-28
og_description: Converteer markdown naar Excel met een stapsgewijze handleiding. Leer
  de EXPAND‑functie in Excel te gebruiken en behoud de opmaak bij het exporteren.
og_image_alt: Diagram showing convert markdown to Excel process
og_title: Converteer markdown naar Excel en beheers de uitbreidingsfunctie
schemas:
- author: Aspose
  dateModified: '2026-11-28'
  description: convert markdown to Excel with Aspose.Cells and learn how to use the
    expand function in Excel for dynamic arrays.
  headline: How to convert markdown to Excel and use the expand function
  type: TechArticle
tags:
- Aspose.Cells
- C#
- Excel automation
title: Hoe markdown naar Excel te converteren en de expand-functie te gebruiken
url: /nl/net/conversion-and-rendering/how-to-convert-markdown-to-excel-and-use-the-expand-function/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Hoe markdown naar Excel te converteren en de expand-functie te gebruiken

Als je **markdown naar Excel wilt converteren**, laat deze gids je een complete, uitvoerbare oplossing zien met Aspose.Cells voor .NET. Tegelijkertijd zie je hoe je **de expand-functie in Excel kunt gebruiken** om dynamische arrays te genereren zonder VBA. Beide taken zijn gebruikelijk bij het bouwen van rapportage‑pijplijnen die beginnen met lichtgewicht markdown‑documentatie en eindigen met rijke Excel‑werkboeken.

Je doorloopt vier praktische stappen: een markdown‑bestand laden (inclusief Base64‑gecodeerde afbeeldingen), een werkmap exporteren terwijl bevroren rijen behouden blijven, een voorwaardelijke Smart Marker toepassen, en tenslotte de `EXPAND`‑functie gebruiken voor dynamische bereiken. Er zijn geen externe tools nodig — alleen de Aspose.Cells‑bibliotheek en een recente .NET‑runtime.

## Vereisten

* .NET 6.0 SDK of later geïnstalleerd  
* Visual Studio 2022 (of een andere C#‑compatibele IDE)  
* NuGet‑pakket **Aspose.Cells** (versie 23.10 of nieuwer)  

De code‑fragmenten hieronder compileren als een console‑applicatie, maar je kunt ze aanpassen aan elk C#‑projecttype.

## Stap 1: Een markdown‑bestand laden dat een Base64‑gecodeerde afbeelding bevat

Markdown‑bestanden zijn eenvoudig te maken, maar Excel kan ze niet rechtstreeks lezen. Aspose.Cells biedt `MarkdownLoadOptions` om markdown te parseren en automatisch data‑uri‑afbeeldingen om te zetten naar werkmap‑afbeeldingen.

```csharp
using Aspose.Cells;
using Aspose.Cells.Loading;

// Enable loading of Base64 images from markdown
MarkdownLoadOptions mdOpts = new MarkdownLoadOptions
{
    LoadBase64Images = true // imports data‑uri images as Excel pictures
};

// Load the markdown document located in YOUR_DIRECTORY
Workbook mdWorkbook = new Workbook("YOUR_DIRECTORY/DocWithImage.md", mdOpts);

// Save as an Excel file to verify the import
mdWorkbook.Save("YOUR_DIRECTORY/FromMarkdown.xlsx");
```

**Waarom dit werkt:** `MarkdownLoadOptions.LoadBase64Images` vertelt de parser om elke `![alt](data:image/png;base64,…)`‑string te decoderen en de resulterende bitmap in de werkmap in te sluiten. Het resulterende `.xlsx`‑bestand bevat de oorspronkelijke markdown‑tekst in cellen en de afbeelding als een zwevende vorm, waardoor de visuele lay-out behouden blijft.

**Verwachte output:** Open `FromMarkdown.xlsx`. Je ziet de markdown‑koppen in kolom A en de gedecodeerde afbeelding naast de corresponderende cel geplaatst.

## Stap 2: Bevroren rijen behouden bij het exporteren van de werkmap naar HTML

Wanneer je een werkmap deelt als HTML, gaan bevroren panelen vaak verloren, waardoor de beoogde weergave wordt verbroken. Het instellen van `HtmlSaveOptions.PreserveFrozenRows` behoudt de bevroren status in de gegenereerde HTML‑pagina.

```csharp
using Aspose.Cells;
using Aspose.Cells.Saving;

// Load an existing workbook that already has frozen rows
Workbook wbFrozen = new Workbook("YOUR_DIRECTORY/FrozenRows.xlsx");

// Configure HTML export options
HtmlSaveOptions htmlOpts = new HtmlSaveOptions
{
    PreserveFrozenRows = true // retains frozen rows in the HTML output
};

// Export to HTML
wbFrozen.Save("YOUR_DIRECTORY/FrozenRows.html", htmlOpts);
```

**Waarom dit belangrijk is:** Gebruikers die het HTML‑bestand in een browser openen, zien de bovenste rijen vergrendeld, wat de Excel‑ervaring nabootst. Dit is cruciaal voor dashboards waarbij koprijen zichtbaar moeten blijven tijdens het scrollen.

**Verificatie:** Open `FrozenRows.html` in een browser en scroll naar beneden; de eerste rijen moeten vast blijven staan.

## Stap 3: Een Smart Marker toepassen met een IF‑conditie

Smart Markers laten je sjablonen vullen met data‑objecten. Het inschakelen van de `IF`‑processor voegt voorwaardelijke logica direct toe binnen de sjabloon‑string.

```csharp
using Aspose.Cells;
using Aspose.Cells.SmartMarkers;

// Define a Smart Marker template that evaluates a boolean property
string template = "${if:Condition='${IsVip}' then='VIP Customer' else='Regular'}";

// Create a new workbook to receive the processed marker
Workbook smWorkbook = new Workbook();
SmartMarkerProcessor processor = new SmartMarkerProcessor(smWorkbook);

// Turn on IF processing
processor.Options.EnableIf = true;

// Process the template with a sample data object
processor.Process(template, new { IsVip = true });

// Save the result
smWorkbook.Save("YOUR_DIRECTORY/IfSmartMarker.xlsx");
```

**Uitleg:** De `${if:Condition='${IsVip}' …}`‑syntaxis controleert de `IsVip`‑eigenschap. Als `true`, krijgt de cel “VIP Customer”; anders krijgt hij “Regular”. Dit elimineert post‑processing code en houdt het sjabloon declaratief.

**Resultaat:** Het openen van `IfSmartMarker.xlsx` toont de cel gevuld met “VIP Customer”.

## Stap 4: De expand‑functie gebruiken in Excel voor dynamische arrays

Dynamische arrays vereenvoudigen formules die resultaten naar aangrenzende cellen moeten laten uitvloeien. De `EXPAND`‑functie kan een enkele‑cel‑referentie omzetten naar een rechthoekig bereik van een opgegeven grootte.

```csharp
using Aspose.Cells;

// Create a fresh workbook and access the first worksheet
Workbook wb = new Workbook();
Worksheet ws = wb.Worksheets[0];

// Populate source data in A1:A3
ws.Cells["A1"].PutValue(10);
ws.Cells["A2"].PutValue(20);
ws.Cells["A3"].PutValue(30);

// Apply the EXPAND function: expand A1:A3 to 5 rows, 1 column
ws.Cells["B1"].Formula = "=EXPAND(A1:A3,5,1)"; // results spill into B1:B5

// Demonstrate a second formula: cotangent of 45°
ws.Cells["C1"].Formula = "=COT(PI()/4)";

// Calculate all formulas
wb.Calculate();

// Save the workbook
wb.Save("YOUR_DIRECTORY/ExpandFunctionDemo.xlsx");
```

**Hoe het werkt:** `EXPAND(source, rows, columns)` neemt het `source`‑bereik (`A1:A3`) en breidt het uit tot een 5 × 1‑matrix. Excel vult de extra rijen automatisch met `#N/A` tenzij je extra data levert, maar de functie is nuttig voor het opvullen of uitlijnen van bereiken voor latere berekeningen.

**Resultaatverificatie:** Na het openen van `ExpandFunctionDemo.xlsx` tonen de cellen **B1:B5** de oorspronkelijke drie waarden gevolgd door `#N/A`‑plaatsaanduidingen, wat bevestigt dat de `EXPAND`‑functie correct is uitgevoerd. Cel **C1** toont `1`, de cotangens van 45°.

## Volledig werkend voorbeeld

Hieronder staat het volledige programma dat alle vier stappen combineert. Je kunt het kopiëren‑plakken in `Program.cs` en uitvoeren als een console‑app.

```csharp
using System;
using Aspose.Cells;
using Aspose.Cells.Loading;
using Aspose.Cells.Saving;
using Aspose.Cells.SmartMarkers;

namespace AsposeCellsDemo
{
    class Program
    {
        static void Main()
        {
            // ---------- Step 1: Markdown → Excel ----------
            var mdOpts = new MarkdownLoadOptions { LoadBase64Images = true };
            var mdWorkbook = new Workbook("YOUR_DIRECTORY/DocWithImage.md", mdOpts);
            mdWorkbook.Save("YOUR_DIRECTORY/FromMarkdown.xlsx");

            // ---------- Step 2: Preserve frozen rows ----------
            var wbFrozen = new Workbook("YOUR_DIRECTORY/FrozenRows.xlsx");
            var htmlOpts = new HtmlSaveOptions { PreserveFrozenRows = true };
            wbFrozen.Save("YOUR_DIRECTORY/FrozenRows.html", htmlOpts);

            // ---------- Step 3: Smart Marker IF ----------
            string template = "${if:Condition='${IsVip}' then='VIP Customer' else='Regular'}";
            var smWorkbook = new Workbook();
            var processor = new SmartMarkerProcessor(smWorkbook);
            processor.Options.EnableIf = true;
            processor.Process(template, new { IsVip = true });
            smWorkbook.Save("YOUR_DIRECTORY/IfSmartMarker.xlsx");

            // ---------- Step 4: Use EXPAND function ----------
            var wb = new Workbook();
            var ws = wb.Worksheets[0];
            ws.Cells["A1"].PutValue(10);
            ws.Cells["A2"].PutValue(20);
            ws.Cells["A3"].PutValue(30);
            ws.Cells["B1"].Formula = "=EXPAND(A1:A3,5,1)";
            ws.Cells["C1"].Formula = "=COT(PI()/4)";
            wb.Calculate();
            wb.Save("YOUR_DIRECTORY/ExpandFunctionDemo.xlsx");

            Console.WriteLine("All operations completed successfully.");
        }
    }
}
```

Voer het programma uit en inspecteer vervolgens de gegenereerde bestanden in `YOUR_DIRECTORY`. Elk bestand demonstreert een aparte mogelijkheid die samen een robuuste workflow vormt voor **markdown naar Excel converteren** terwijl je tevens de **expand‑functie in Excel gebruiken** onder de knie krijgt.

## Veelgestelde vragen

* **Werkt de `EXPAND`‑functie in oudere Excel‑versies?**  
  `EXPAND` is beschikbaar vanaf Excel 365 (dynamic array engine). Voor oudere versies moet je het bronbereik handmatig kopiëren of VBA gebruiken.

* **Kan ik markdown laden vanuit een stream in plaats van een bestandspad?**  
  Ja. Gebruik de `Workbook(Stream, LoadOptions)`‑constructor en geef een `MemoryStream` door die de markdown‑tekst bevat.

* **Welke afbeeldingsformaten worden ondersteund wanneer `LoadBase64Images` true is?**  
  Alle formaten die .NET `System.Drawing.Image` kan decoderen (PNG, JPEG, GIF, BMP, enz.) worden ondersteund.

* **Worden bevroren rijen behouden bij exporteren naar PDF?**  
  De `PdfSaveOptions`‑klasse heeft geen `PreserveFrozenRows`‑vlag omdat PDF‑rendering de weergave al bij het exporteren respecteert.

## Wat moet je hierna leren?

De volgende tutorials behandelen nauw verwante onderwerpen die voortbouwen op de technieken die in deze gids worden getoond. Elke bron bevat volledige werkende code‑voorbeelden met stapsgewijze uitleg om je te helpen extra API‑functies onder de knie te krijgen en alternatieve implementatie‑benaderingen in je eigen projecten te verkennen.

- [Hoe Aspose.Cells ImportFromMarkdown te gebruiken om Excel uit Markdown te maken in C# – stapsgewijze gids](/cells/english/net/conversion-and-rendering/how-to-create-excel-from-markdown-in-c-step-by-step-guide/)
- [Markdown naar Excel converteren – Complete gids met gebruik van Aspose.Cells](/cells/english/java/excel-import-export/convert-markdown-to-excel-complete-guide-using-aspose-cells/)
- [Hoe Markdown te laden en te converteren naar Excel – Stapsgewijze gids](/cells/english/net/conversion-and-rendering/how-to-load-markdown-and-convert-it-to-excel-step-by-step-gu/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}