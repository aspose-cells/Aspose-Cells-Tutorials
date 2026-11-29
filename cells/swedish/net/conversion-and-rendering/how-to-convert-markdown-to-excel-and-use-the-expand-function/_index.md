---
category: general
date: 2026-11-28
description: konvertera markdown till Excel med Aspose.Cells och lär dig hur du använder
  expand‑funktionen i Excel för dynamiska arrayer.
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
language: sv
lastmod: 2026-11-28
og_description: Konvertera markdown till Excel med en steg‑för‑steg‑guide. Lär dig
  använda expand‑funktionen i Excel och bevara formatering vid export.
og_image_alt: Diagram showing convert markdown to Excel process
og_title: Konvertera markdown till Excel och bemästra expand‑funktionen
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
title: Hur man konverterar markdown till Excel och använder expand‑funktionen
url: /sv/net/conversion-and-rendering/how-to-convert-markdown-to-excel-and-use-the-expand-function/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Hur du konverterar markdown till Excel och använder expand‑funktionen

Om du behöver **konvertera markdown till Excel**, visar den här guiden en komplett, körbar lösning med Aspose.Cells för .NET. Samtidigt får du se hur du **använder expand‑funktionen i Excel** för att generera dynamiska arrayer utan VBA. Båda uppgifterna är vanliga när du bygger rapporteringspipelines som börjar med lättviktig markdown‑dokumentation och slutar med rika Excel‑arbetsböcker.

Du går igenom fyra praktiska steg: läsa in en markdown‑fil (inklusive Base64‑kodade bilder), exportera en arbetsbok samtidigt som frysta rader bevaras, applicera en villkorlig Smart Marker och slutligen utnyttja `EXPAND`‑funktionen för dynamiska områden. Inga externa verktyg krävs – bara Aspose.Cells‑biblioteket och en aktuell .NET‑runtime.

## Förutsättningar

Innan du börjar, se till att du har:

* .NET 6.0 SDK eller senare installerat  
* Visual Studio 2022 (eller någon C#‑kompatibel IDE)  
* NuGet‑paketet **Aspose.Cells** (version 23.10 eller nyare)  

Kodsnuttarna nedan kompileras som ett konsolprogram, men du kan anpassa dem till vilken C#‑projekt­typ som helst.

## Steg 1: Ladda en markdown‑fil som innehåller en Base64‑kodad bild

Markdown‑filer är enkla att skapa, men Excel kan inte läsa dem direkt. Aspose.Cells tillhandahåller `MarkdownLoadOptions` för att tolka markdown och automatiskt konvertera data‑uri‑bilder till arbetsboks‑bilder.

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

**Varför detta fungerar:** `MarkdownLoadOptions.LoadBase64Images` instruerar parsern att avkoda alla `![alt](data:image/png;base64,…)`‑strängar och bädda in den resulterande bitmap‑filen i arbetsboken. Den resulterande `.xlsx`‑filen innehåller den ursprungliga markdown‑texten i cellerna och bilden som en flytande form, vilket bevarar den visuella layouten.

**Förväntat resultat:** Öppna `FromMarkdown.xlsx`. Du kommer att se markdown‑rubrikerna i kolumn A och den avkodade bilden placerad bredvid motsvarande cell.

## Steg 2: Bevara frysta rader när arbetsboken exporteras till HTML

När du delar en arbetsbok som HTML går frysta rutor ofta förlorade, vilket förstör den avsedda vyn. Genom att sätta `HtmlSaveOptions.PreserveFrozenRows` behålls det frysta tillståndet i den genererade HTML‑sidan.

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

**Varför detta är viktigt:** Användare som öppnar HTML‑filen i en webbläsare ser de översta raderna låsta, vilket efterliknar Excel‑upplevelsen. Detta är avgörande för instrumentpaneler där rubrikrader måste förbli synliga vid scrollning.

**Verifiering:** Öppna `FrozenRows.html` i en webbläsare och scrolla ner; de första raderna bör förbli fasta.

## Steg 3: Använd en Smart Marker med ett IF‑villkor

Smart Markers låter dig fylla mallar med dataobjekt. Genom att aktivera `IF`‑processorn läggs villkorlig logik direkt in i mallsträngen.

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

**Förklaring:** Syntaxen `${if:Condition='${IsVip}' …}` kontrollerar egenskapen `IsVip`. Om `true` får cellen värdet “VIP Customer”; annars får den “Regular”. Detta eliminerar efterbearbetningskod och håller mallen deklarativ.

**Resultat:** När du öppnar `IfSmartMarker.xlsx` visas cellen fylld med “VIP Customer”.

## Steg 4: Använd expand‑funktionen i Excel för dynamiska arrayer

Dynamiska arrayer förenklar formler som måste spilla resultat till intilliggande celler. `EXPAND`‑funktionen kan omvandla en enstaka cellreferens till ett rektangulärt område av angiven storlek.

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

**Hur det fungerar:** `EXPAND(source, rows, columns)` tar källområdet (`A1:A3`) och expanderar det till en 5 × 1‑matris. Excel fyller automatiskt de extra raderna med `#N/A` om du inte tillhandahåller ytterligare data, men funktionen är användbar för utfyllnad eller justering av områden inför senare beräkningar.

**Verifiering av resultat:** Efter att ha öppnat `ExpandFunctionDemo.xlsx` visar cellerna **B1:B5** de ursprungliga tre värdena följda av `#N/A`‑platshållare, vilket bekräftar att `EXPAND`‑funktionen kördes korrekt. Cell **C1** visar `1`, cotangenten av 45°.

## Komplett fungerande exempel

Nedan är hela programmet som kombinerar alla fyra steg. Du kan kopiera‑klistra in det i `Program.cs` och köra det som ett konsolprogram.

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

Kör programmet, och inspektera sedan de genererade filerna i `YOUR_DIRECTORY`. Varje fil demonstrerar en särskild funktion som tillsammans bildar ett robust arbetsflöde för **konvertera markdown till Excel** samtidigt som du behärskar **använda expand‑funktionen i Excel**.

## Vanliga frågor

* **Fungerar `EXPAND`‑funktionen i äldre versioner av Excel?**  
  `EXPAND` är tillgänglig från och med Excel 365 (dynamisk array‑motor). För äldre versioner måste du manuellt kopiera källområdet eller använda VBA.

* **Kan jag läsa in markdown från en ström istället för en filsökväg?**  
  Ja. Använd konstruktorn `Workbook(Stream, LoadOptions)` och skicka en `MemoryStream` som innehåller markdown‑texten.

* **Vilka bildformat stöds när `LoadBase64Images` är true?**  
  Alla format som .NET `System.Drawing.Image` kan avkoda (PNG, JPEG, GIF, BMP osv.) stöds.

* **Kommer frysta rader att bevaras vid export till PDF?**  
  Klassen `PdfSaveOptions` har ingen flagga `PreserveFrozenRows` eftersom PDF‑rendering redan respekterar vyn vid exporttid.

## Vad du bör lära dig härnäst?

Följande handledningar täcker närliggande ämnen som bygger vidare på teknikerna som demonstreras i den här guiden. Varje resurs innehåller kompletta fungerande kodexempel med steg‑för‑steg‑förklaringar för att hjälpa dig bemästra ytterligare API‑funktioner och utforska alternativa implementationsmetoder i dina egna projekt.

- [Hur du använder Aspose.Cells ImportFromMarkdown för att skapa Excel från Markdown i C# – steg‑för‑steg‑guide](/cells/english/net/conversion-and-rendering/how-to-create-excel-from-markdown-in-c-step-by-step-guide/)
- [Konvertera Markdown till Excel – komplett guide med Aspose.Cells](/cells/english/java/excel-import-export/convert-markdown-to-excel-complete-guide-using-aspose-cells/)
- [Hur du laddar Markdown och konverterar det till Excel – steg‑för‑steg‑guide](/cells/english/net/conversion-and-rendering/how-to-load-markdown-and-convert-it-to-excel-step-by-step-gu/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}