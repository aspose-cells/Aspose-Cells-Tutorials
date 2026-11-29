---
category: general
date: 2026-11-28
description: Bädda in typsnitt i SVG med Aspose.Cells för .NET och lär dig hur du
  exporterar Excel till PowerPoint, sparar arbetsbok som SVG och fyller i Excel från
  JSON i C#.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- embed fonts in svg
- export excel to powerpoint
- save workbook as svg
- populate excel from json
language: sv
lastmod: 2026-11-28
og_description: Bädda in typsnitt i SVG med Aspose.Cells för .NET, exportera sedan
  Excel till PowerPoint, spara arbetsboken som SVG och fyll i Excel från JSON med
  C#.
og_image_alt: Screenshot showing an SVG file with embedded fonts generated from a
  C# workbook
og_title: Bädda in typsnitt i SVG och exportera Excel till PowerPoint – C#‑guide
schemas:
- author: Aspose
  dateModified: '2026-11-28'
  description: Embed fonts in SVG using Aspose.Cells for .NET and learn how to export
    Excel to PowerPoint, save workbook as SVG, and populate Excel from JSON in C#.
  headline: Embed fonts in SVG and export Excel to PowerPoint with C#
  type: TechArticle
- description: Embed fonts in SVG using Aspose.Cells for .NET and learn how to export
    Excel to PowerPoint, save workbook as SVG, and populate Excel from JSON in C#.
  name: Embed fonts in SVG and export Excel to PowerPoint with C#
  steps:
  - name: Step‑by‑step implementation
    text: '```csharp using Aspose.Cells; using Aspose.Cells.Rendering;'
  - name: Code example
    text: '```csharp using Aspose.Cells;'
  - name: Step‑by‑step implementation
    text: '```csharp using Aspose.Cells; using Aspose.Cells.Export;'
  - name: Full walkthrough
    text: '```csharp using Aspose.Cells; using Aspose.Cells.SmartMarkers;'
  type: HowTo
tags:
- Aspose.Cells
- C#
- Excel automation
title: Bädda in typsnitt i SVG och exportera Excel till PowerPoint med C#
url: /sv/net/converting-excel-files-to-other-formats/embed-fonts-in-svg-and-export-excel-to-powerpoint-with-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Inbädda teckensnitt i SVG och exportera Excel till PowerPoint med C#

Om du behöver **embed fonts in SVG** medan du arbetar med Excel‑filer i C#, visar den här guiden en komplett, end‑to‑end‑lösning. Du kommer också att lära dig hur du **export Excel to PowerPoint**, **save workbook as SVG**, och **populate Excel from JSON** med Aspose.Cells för .NET.

Dessa scenarier är vanliga när du bygger rapporteringsdashboards, genererar utskrivbara grafik eller automatiserar datadrivna presentationer. I slutet av handledningen kommer du att ha fyra körbara kodexempel som du kan lägga in i vilket .NET‑projekt som helst.

## Förutsättningar

- .NET 6.0 eller senare (koden fungerar också med .NET Framework 4.7+)
- Aspose.Cells for .NET NuGet‑paket (`Install-Package Aspose.Cells`)
- Grundläggande kunskap om C# och JSON‑syntax
- En IDE såsom Visual Studio 2022 (vilken editor som helst som stöder .cs‑filer fungerar)

---

![Embed fonts in SVG example](/images/embed-fonts-svg.png){: .align-center }

*Bilden ovan visar en SVG‑fil som innehåller inbäddade teckensnittsdata, vilket säkerställer att text renderas korrekt på alla enheter.*

## 1. Inbädda teckensnitt i SVG med Aspose.Cells

Att inbädda teckensnitt garanterar att den SVG du genererar ser identisk ut i alla webbläsare, även när målmaskinen saknar den ursprungliga typsnittet. Aspose.Cells tillhandahåller två egenskaper på `SvgSaveOptions` för att uppnå detta:

- `EmbedFonts` – inkluderar teckensnitts‑filerna i SVG‑filen.
- `FontVariationSelectors` – lägger till stöd för Unicode‑variationsväljare (användbart för komplexa skript).

### Steg‑för‑steg‑implementering

```csharp
using Aspose.Cells;
using Aspose.Cells.Rendering;

// 1️⃣ Create a workbook (or load an existing one)
Workbook workbook = new Workbook();               // starts with a blank workbook
Worksheet sheet = workbook.Worksheets[0];
sheet.Cells["A1"].PutValue("Hello, world!");

// 2️⃣ Configure SVG save options to embed fonts
SvgSaveOptions svgOptions = new SvgSaveOptions
{
    EmbedFonts = true,                     // embed the font data
    FontVariationSelectors = true         // enable variation selector support (v25.9)
};

// 3️⃣ Save the workbook as an SVG file
string svgPath = @"C:\Temp\EmbeddedFont.svg";
workbook.Save(svgPath, svgOptions);
```

**Varför det fungerar:**  
`EmbedFonts` kopierar teckensnitts‑filerna som refereras av arbetsboken till `<defs>`‑sektionen i SVG‑filen. När en webbläsare laddar filen läser den de inbäddade `<font-face>`‑definitionerna och renderar texten exakt som den visas i Excel. `FontVariationSelectors` säkerställer att tecken som kräver Unicode‑variationsväljare (t.ex. emoji eller vissa asiatiska skript) bevaras.

**Vanliga fallgropar**

- Källarbetsboken måste använda ett teckensnitt som är installerat på maskinen som kör koden; annars kan Aspose inte inbädda det.
- Stora teckensnitts‑filer ökar SVG‑storleken. Använd endast de teckensnitt du verkligen behöver.

---

## 2. Spara arbetsbok som SVG (utan inbäddning av teckensnitt)

Ibland behöver du bara en lättviktig SVG och är villig att förlita dig på de teckensnitt som är installerade i visningsprogrammet. Samma `SvgSaveOptions`‑klass låter dig stänga av inbäddning.

### Kodexempel

```csharp
using Aspose.Cells;

Workbook wb = new Workbook(@"C:\Data\Sample.xlsx");

// Disable font embedding for a smaller file
SvgSaveOptions opts = new SvgSaveOptions
{
    EmbedFonts = false,
    FontVariationSelectors = false
};

wb.Save(@"C:\Output\Sample.svg", opts);
```

**Resultat:** Den genererade `Sample.svg` innehåller enkla textelement som refererar till de ursprungliga teckensnittsfamiljenamnen. Om visningsprogrammet saknar dessa teckensnitt kommer texten att falla tillbaka på systemstandard.

---

## 3. Exportera Excel till PowerPoint samtidigt som OLE‑objekt förblir redigerbara

PowerPoint‑presentationer behöver ofta inbädda diagram, tabeller eller andra OLE‑objekt som förblir redigerbara efter exporten. Aspose.Cells `PresentationExportOptions` erbjuder en enkel växel för att bevara OLE‑innehåll.

### Steg‑för‑steg‑implementering

```csharp
using Aspose.Cells;
using Aspose.Cells.Export;

// Load a workbook that contains an OLE object (e.g., an embedded Word document)
Workbook wb = new Workbook(@"C:\Data\OleObject.xlsx");

// Configure export options to retain OLE objects
PresentationExportOptions pptOptions = new PresentationExportOptions
{
    ExportOleObjects = true   // keep OLE objects editable in the PPTX
};

// Save as PowerPoint presentation
wb.Save(@"C:\Output\ExcelToPpt.pptx", SaveFormat.Pptx, pptOptions);
```

**Förklaring:**  
När `ExportOleObjects` är `true` konverteras varje OLE‑objekt från arbetsbladet till en inbyggd PowerPoint‑form som bevarar den ursprungliga inbäddade filen. Användare kan dubbelklicka på formen i PowerPoint för att öppna OLE‑innehållet i dess källapplikation (Word, Excel, etc.) och redigera det direkt.

**Tips**

- Verifiera att mål‑PowerPoint‑visaren stödjer OLE‑redigering (desktop‑PowerPoint gör det; vissa online‑visare kanske inte).
- Stora OLE‑objekt ökar PPTX‑storleken; överväg att komprimera bilder innan inbäddning.

---

## 4. Fyll i Excel från JSON med Smart Marker (master‑detail)

Smart Marker låter dig slå ihop JSON, XML eller DataTable‑data i en Excel‑mall utan att skriva någon loop‑kod. `RepeatWorksheet`‑alternativet skapar ett nytt arbetsblad för varje huvudpost, vilket är perfekt för master‑detail‑rapporter såsom beställningar med radposter.

### Fullständig genomgång

```csharp
using Aspose.Cells;
using Aspose.Cells.SmartMarkers;

// 1️⃣ Sample JSON representing master records with detail lines
string json = @"
[
  {
    ""OrderId"": 1,
    ""Customer"": ""Acme Corp"",
    ""Lines"": [
      { ""Item"": ""Widget A"", ""Qty"": 2, ""Price"": 9.99 },
      { ""Item"": ""Widget B"", ""Qty"": 1, ""Price"": 19.99 }
    ]
  },
  {
    ""OrderId"": 2,
    ""Customer"": ""Beta Ltd"",
    ""Lines"": [
      { ""Item"": ""Gadget C"", ""Qty"": 5, ""Price"": 4.99 }
    ]
  }
]";

// 2️⃣ Load the Excel template that contains Smart Marker tags
// Example tags in TemplateSheet.xlsx:
//   ${OrderId}   ${Customer}
//   ${Lines.Item}   ${Lines.Qty}   ${Lines.Price}
SmartMarkerProcessor sm = new SmartMarkerProcessor(new Workbook(@"C:\Templates\TemplateSheet.xlsx"));

// Enable worksheet repetition for each master record
sm.Options.RepeatWorksheet = true;

// 3️⃣ Process the JSON and generate the result workbook
sm.Process(json);

// 4️⃣ Save the populated workbook
sm.Workbook.Save(@"C:\Output\MasterDetailResult.xlsx");
```

**Hur det fungerar:**  
Smart Marker skannar mallen efter platshållare omgivna av `${}`. När `RepeatWorksheet` är `true` klonar processorn mall‑arbetsbladet för varje JSON‑objekt på toppnivå (varje beställning). I varje klonat blad expanderas `Lines`‑arrayen till en tabell, vilket skapar en klassisk master‑detail‑layout.

**Särskilda fall att beakta**

- Om JSON‑strukturen innehåller null‑värden skriver Smart Marker tomma celler; du kan anpassa detta beteende med `sm.Options.NullValue`.
- Stora JSON‑payloads kan leda till hög minnesanvändning; överväg att strömma data eller bearbeta i batchar.

---

## 5. Sätt ihop allt – ett komplett exempelprojekt

Nedan är ett minimalt konsolprogram som demonstrerar alla fyra scenarier i en körbar fil. Du kan köra det efter att ha justerat filsökvägarna.



## Vad bör du lära dig härnäst?

Följande handledningar täcker närbesläktade ämnen som bygger på teknikerna som demonstreras i den här guiden. Varje resurs innehåller kompletta fungerande kodexempel med steg‑för‑steg‑förklaringar för att hjälpa dig bemästra ytterligare API‑funktioner och utforska alternativa implementationsmetoder i dina egna projekt.

- [Hur man inbäddar teckensnitt i SVG när man konverterar Excel‑filer till SVG och PowerPoint](/cells/english/net/converting-excel-files-to-other-formats/how-to-embed-fonts-in-svg-when-converting-excel-files-to-svg/)
- [Spara Excel‑arbetsbok som PDF med anpassade teckensnitt med Aspose.Cells för .NET](/cells/english/net/workbook-operations/save-excel-workbook-pdf-custom-fonts-aspose-cells-net/)
- [Inbädda teckensnitt i HTML – Exportera Excel‑arbetsbok till HTML med Aspose.Cells](/cells/english/net/exporting-excel-to-html-with-advanced-options/embed-fonts-in-html-export-excel-workbook-to-html-with-aspos/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}