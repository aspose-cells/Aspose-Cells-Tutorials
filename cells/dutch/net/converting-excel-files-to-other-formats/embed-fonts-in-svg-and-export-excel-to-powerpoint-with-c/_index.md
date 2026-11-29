---
category: general
date: 2026-11-28
description: Lettertypen insluiten in SVG met Aspose.Cells voor .NET en leer hoe je
  Excel naar PowerPoint exporteert, een werkmap opslaat als SVG, en Excel vult vanuit
  JSON in C#.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- embed fonts in svg
- export excel to powerpoint
- save workbook as svg
- populate excel from json
language: nl
lastmod: 2026-11-28
og_description: Lettertypen insluiten in SVG met Aspose.Cells voor .NET, vervolgens
  Excel exporteren naar PowerPoint, werkmap opslaan als SVG en Excel vullen vanuit
  JSON met C#.
og_image_alt: Screenshot showing an SVG file with embedded fonts generated from a
  C# workbook
og_title: Lettertypen insluiten in SVG en Excel exporteren naar PowerPoint – C#‑gids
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
title: Lettertypen insluiten in SVG en Excel exporteren naar PowerPoint met C#
url: /nl/net/converting-excel-files-to-other-formats/embed-fonts-in-svg-and-export-excel-to-powerpoint-with-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Lettertypen insluiten in SVG en Excel exporteren naar PowerPoint met C#

Als je **lettertypen in SVG moet insluiten** tijdens het werken met Excel‑bestanden in C#, laat deze gids je een volledige end‑to‑end‑oplossing zien. Je leert ook hoe je **Excel naar PowerPoint exporteert**, **werkmap opslaat als SVG**, en **Excel vult vanuit JSON** met Aspose.Cells voor .NET.

Deze scenario’s komen vaak voor bij het bouwen van rapportagedashboards, het genereren van afdrukbare graphics, of het automatiseren van data‑gedreven presentaties. Aan het einde van de tutorial heb je vier uitvoerbare code‑samples die je in elk .NET‑project kunt plaatsen.

## Vereisten

- .NET 6.0 of hoger (de code werkt ook met .NET Framework 4.7+)
- Aspose.Cells for .NET NuGet‑pakket (`Install-Package Aspose.Cells`)
- Basiskennis van C# en JSON‑syntaxis
- Een IDE zoals Visual Studio 2022 (elke editor die .cs‑bestanden ondersteunt werkt)

---

![Embed fonts in SVG example](/images/embed-fonts-svg.png){: .align-center }

*De afbeelding hierboven toont een SVG‑bestand dat ingesloten lettertype‑gegevens bevat, zodat tekst op elk apparaat correct wordt weergegeven.*

## 1. Lettertypen insluiten in SVG met Aspose.Cells

Lettertypen insluiten zorgt ervoor dat de SVG die je genereert er in elke browser identiek uitziet, zelfs wanneer de doelmachine niet over het oorspronkelijke lettertype beschikt. Aspose.Cells biedt twee eigenschappen op `SvgSaveOptions` om dit te realiseren:

- `EmbedFonts` – voegt de lettertypebestanden toe binnen de SVG.
- `FontVariationSelectors` – voegt ondersteuning toe voor Unicode‑variatie‑selectors (handig voor complexe scripts).

### Stapsgewijze implementatie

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

**Waarom het werkt:**  
`EmbedFonts` kopieert de lettertypebestanden waarnaar de werkmap verwijst naar de `<defs>`‑sectie van de SVG. Wanneer een browser het bestand laadt, leest hij de ingesloten `<font-face>`‑definities en rendert de tekst precies zoals deze in Excel verschijnt. `FontVariationSelectors` zorgt ervoor dat tekens die Unicode‑variatie‑selectors vereisen (bijv. emoji of bepaalde Aziatische scripts) behouden blijven.

**Veelvoorkomende valkuilen**

- De bron‑werkmap moet een lettertype gebruiken dat op de machine waarop de code draait geïnstalleerd is; anders kan Aspose het niet insluiten.
- Grote lettertypebestanden vergroten de SVG‑grootte. Gebruik alleen de lettertypen die je echt nodig hebt.

---

## 2. Werkmap opslaan als SVG (zonder lettertype‑insluiting)

Soms heb je alleen een lichte SVG nodig en ben je bereid te vertrouwen op de geïnstalleerde lettertypen van de kijker. Dezelfde `SvgSaveOptions`‑klasse laat je insluiting uitschakelen.

### Code‑voorbeeld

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

**Resultaat:** De gegenereerde `Sample.svg` bevat gewone textelementen die verwijzen naar de oorspronkelijke lettertype‑familienamen. Als de kijker die lettertypen niet heeft, valt de tekst terug op de systeemstandaard.

---

## 3. Excel exporteren naar PowerPoint terwijl OLE‑objecten bewerkbaar blijven

PowerPoint‑presentaties moeten vaak grafieken, tabellen of andere OLE‑objecten bevatten die na de export bewerkbaar blijven. Aspose.Cells’ `PresentationExportOptions` biedt een enkele schakelaar om OLE‑inhoud te behouden.

### Stapsgewijze implementatie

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

**Uitleg:**  
Wanneer `ExportOleObjects` `true` is, wordt elk OLE‑object uit het werkblad omgezet in een native PowerPoint‑vorm die het oorspronkelijke ingesloten bestand behoudt. Gebruikers kunnen dubbelklikken op de vorm in PowerPoint om de OLE‑inhoud te openen in de bron‑applicatie (Word, Excel, enz.) en direct bewerken.

**Tips**

- Controleer of de doel‑PowerPoint‑viewer OLE‑bewerking ondersteunt (desktop‑PowerPoint wel; sommige online viewers mogelijk niet).
- Grote OLE‑objecten vergroten de PPTX‑grootte; overweeg afbeeldingen te comprimeren vóór insluiting.

---

## 4. Excel vullen vanuit JSON met Smart Marker (master‑detail)

Smart Marker laat je JSON, XML of DataTable‑gegevens in een Excel‑sjabloon samenvoegen zonder handmatig te loopen. De optie `RepeatWorksheet` maakt een nieuw werkblad aan voor elk master‑record, ideaal voor master‑detail‑rapporten zoals bestellingen met regelitems.

### Volledige walkthrough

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

**Hoe het werkt:**  
Smart Marker scant het sjabloon op plaatsaanduidingen omgeven door `${}`. Wanneer `RepeatWorksheet` `true` is, kloont de processor het sjabloon‑werkblad voor elk top‑level JSON‑object (elke bestelling). In elk gekloond blad wordt de `Lines`‑array uitgebreid tot een tabel, waardoor een klassiek master‑detail‑layout ontstaat.

**Randgevallen om in gedachten te houden**

- Als de JSON‑structuur null‑waarden bevat, schrijft Smart Marker lege cellen; je kunt dit gedrag aanpassen met `sm.Options.NullValue`.
- Grote JSON‑payloads kunnen veel geheugen verbruiken; overweeg streaming of batch‑verwerking.

---

## 5. Alles samenvoegen – een compleet voorbeeldproject

Hieronder vind je een minimale console‑applicatie die alle vier scenario’s in één uitvoerbaar bestand demonstreert. Je kunt het uitvoeren nadat je de bestandspaden hebt aangepast.



## Wat kun je hierna leren?

De volgende tutorials behandelen nauw verwante onderwerpen die voortbouwen op de technieken die in deze gids zijn gedemonstreerd. Elke bron bevat volledige werkende code‑voorbeelden met stap‑voor‑stap‑uitleg om je te helpen extra API‑functies onder de knie te krijgen en alternatieve implementatie‑benaderingen in je eigen projecten te verkennen.

- [Hoe lettertypen in SVG insluiten bij het converteren van Excel‑bestanden naar SVG en PowerPoint](/cells/english/net/converting-excel-files-to-other-formats/how-to-embed-fonts-in-svg-when-converting-excel-files-to-svg/)
- [Werkmap opslaan als PDF met aangepaste lettertypen met Aspose.Cells voor .NET](/cells/english/net/workbook-operations/save-excel-workbook-pdf-custom-fonts-aspose-cells-net/)
- [Lettertypen insluiten in HTML – Werkmap exporteren naar HTML met Aspose.Cells](/cells/english/net/exporting-excel-to-html-with-advanced-options/embed-fonts-in-html-export-excel-workbook-to-html-with-aspos/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}