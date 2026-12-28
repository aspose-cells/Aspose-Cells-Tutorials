---
category: general
date: 2026-12-28
description: Exporteer Excel naar PPTX met Aspose.Cells in C#. Leer hoe je een Excel-werkblad
  in enkele minuten naar PowerPoint kunt converteren met bewerkbare vormen.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- export excel to pptx
- convert excel worksheet to powerpoint
- how to export excel as powerpoint
- generate pptx from excel
language: nl
lastmod: 2026-12-28
og_description: Exporteer Excel naar PPTX met Aspose.Cells in C#. Deze tutorial leidt
  je door het converteren van een Excel-werkblad naar PowerPoint, waarbij bewerkbare
  vormen en lay‑out behouden blijven.
og_image_alt: Screenshot of a PowerPoint slide generated from an Excel sheet using
  Aspose.Cells
og_title: Export Excel naar PPTX – volledige C#‑tutorial voor ontwikkelaars
schemas:
- author: Aspose
  dateModified: '2026-12-28'
  description: Export Excel to PPTX using Aspose.Cells in C#. Learn how to convert
    an Excel worksheet to PowerPoint with editable shapes in minutes.
  headline: Export Excel to PPTX with Aspose.Cells – step‑by‑step guide
  type: TechArticle
- description: Export Excel to PPTX using Aspose.Cells in C#. Learn how to convert
    an Excel worksheet to PowerPoint with editable shapes in minutes.
  name: Export Excel to PPTX with Aspose.Cells – step‑by‑step guide
  steps:
  - name: '**Create a new console project**'
    text: '**Create a new console project**'
  - name: '**Add the required NuGet packages**'
    text: '**Add the required NuGet packages**'
  - name: '**Copy `input.xlsx`** into the project root or a dedicated `data` folder.'
    text: '**Copy `input.xlsx`** into the project root or a dedicated `data` folder.'
  - name: '**Check shape editability** – Right‑click a shape in PowerPoint and choose
      **Edit Text**. If the option is available, the export succeeded.'
    text: '**Check shape editability** – Right‑click a shape in PowerPoint and choose
      **Edit Text**. If the option is available, the export succeeded.'
  - name: '**Missing shapes** – Ensure the original Excel shapes are not grouped with
      images; grouped objects may be rendered as a single image.'
    text: '**Missing shapes** – Ensure the original Excel shapes are not grouped with
      images; grouped objects may be rendered as a single image.'
  - name: '**Large ranges** – If the content looks cramped, increase the print area
      or adjust `FitToPages` to `(2,1)` to spread across two slides horizontally.'
    text: '**Large ranges** – If the content looks cramped, increase the print area
      or adjust `FitToPages` to `(2,1)` to spread across two slides horizontally.'
  type: HowTo
tags:
- Aspose.Cells
- C#
- PowerPoint automation
title: Excel exporteren naar PPTX met Aspose.Cells – stapsgewijze handleiding
url: /nl/net/converting-excel-files-to-other-formats/export-excel-to-pptx-with-aspose-cells-step-by-step-guide/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Excel naar PPTX exporteren met Aspose.Cells – stapsgewijze handleiding

Als je **Excel naar PPTX wilt exporteren**, laat deze gids je zien hoe je dat doet met Aspose.Cells in C#. Of je nu *een Excel-werkblad naar PowerPoint wilt converteren* voor een verkooppresentatie of live‑data in een presentatie wilt insluiten, de volgende stappen laten je een PPTX‑bestand genereren dat bewerkbare tekstvakken en vormen behoudt.

Je leert hoe je de exportopties configureert, het werkbladgebied definieert en een dia maakt die er precies uitziet als het bronbereik. De tutorial behandelt ook veelvoorkomende valkuilen, zoals het behouden van bewerkbare vormen en het passend maken van grote bereiken op één dia. Aan het einde kun je **PPTX genereren vanuit Excel** in elke .NET‑applicatie.

## Voorvereisten

Voordat je begint, zorg dat je het volgende hebt:

* .NET 6.0 (of .NET Framework 4.7.2+) geïnstalleerd  
* Een gelicentieerde kopie van **Aspose.Cells** en **Aspose.Slides** (de gratis evaluatie werkt voor testen)  
* Een IDE zoals Visual Studio 2022 of VS Code met de C#‑extensie  
* Een Excel‑bestand (`input.xlsx`) dat de data en vormen bevat die je wilt exporteren  

> **Pro tip:** Houd je Excel‑werkmap in dezelfde map als het project om pad‑resolutieproblemen tijdens de ontwikkeling te vermijden.

## Excel naar PPTX exporteren – project opzetten

1. **Maak een nieuw console‑project**  

   ```bash
   dotnet new console -n ExcelToPptxDemo
   cd ExcelToPptxDemo
   ```

2. **Voeg de benodigde NuGet‑pakketten toe**  

   ```bash
   dotnet add package Aspose.Cells
   dotnet add package Aspose.Slides
   ```

3. **Kopieer `input.xlsx`** naar de project‑root of een speciale `data`‑map.  

   Je mapstructuur moet er als volgt uitzien:

   ```
   ExcelToPptxDemo/
   ├─ Program.cs
   ├─ input.xlsx
   └─ ExcelToPptxDemo.csproj
   ```

## Stap 1: Laad de Excel‑werkmap die vormen bevat

De eerste regel code opent de werkmap. Aspose.Cells leest het bestand zonder dat Microsoft Office geïnstalleerd hoeft te zijn.

```csharp
using Aspose.Cells;
using Aspose.Slides;   // required for PPTX output

// Load the workbook
Workbook workbook = new Workbook("input.xlsx");
```

*Waarom dit belangrijk is:* Het laden van de werkmap geeft je toegang tot werkbladen, grafieken en alle tekenobjecten (vormen, tekstvakken) die je later bewerkbaar wilt houden in PowerPoint.

## Stap 2: Configureer exportopties om vormen bewerkbaar te houden

Bij het converteren van Excel naar PowerPoint wil je meestal dat de vormen bewerkbaar blijven; anders worden ze statische afbeeldingen. De `ImageOrPrintOptions`‑klasse laat je dit gedrag regelen.

```csharp
// Configure export options
ImageOrPrintOptions exportOptions = new ImageOrPrintOptions
{
    SaveFormat = SaveFormat.Pptx,          // Target format
    ExportEditableShapes = true            // Preserve TextBox/Shape editability
};
```

*Waarom dit belangrijk is:* Het instellen van `ExportEditableShapes = true` zorgt ervoor dat de resulterende PPTX‑dia native PowerPoint‑vormen bevat, geen afgeplatte afbeeldingen. Dit is essentieel voor iedereen die de dia na export wil aanpassen.

## Stap 3: Definieer het werkbladgebied dat geëxporteerd moet worden en pas het aan één dia aan

Je kunt het volledige blad of een specifiek bereik exporteren. Hier stellen we een afdrukgebied (`A1:G20`) in en dwingen we de inhoud op één dia te passen.

```csharp
// Choose the first worksheet
Worksheet sheet = workbook.Worksheets[0];

// Define the printable area (adjust as needed)
sheet.PageSetup.PrintArea = "A1:G20";

// Fit the range to a single slide (1 page wide, 1 page tall)
sheet.PageSetup.FitToPages(1, 1);
```

*Waarom dit belangrijk is:* De `PrintArea` beperkt de export tot de cellen die je nodig hebt, terwijl `FitToPages(1, 1)` de inhoud schaalt zodat deze niet overloopt naar extra dia's. Dit is een veelvoorkomende eis wanneer je *Excel als PowerPoint wilt exporteren* voor een beknopte presentatie.

## Stap 4: Exporteer het bereik als een PPTX‑dia

Nu roepen we de `ExportToImage`‑methode aan op de `Cells`‑collectie van het werkblad. Hoewel de methodenaam “image” bevat, respecteert hij het `SaveFormat` dat we hebben ingesteld en kan hij een PPTX‑bestand produceren.

```csharp
// Export the defined range to PPTX
sheet.Cells.ExportToImage(
    startRow: 0,
    startColumn: 0,
    totalRows: sheet.Cells.MaxDataRow + 1,
    totalColumns: sheet.Cells.MaxDataColumn + 1,
    exportOptions,
    "output.pptx");
```

*Waarom dit belangrijk is:* `ExportToImage` leest de celmatrix, rendert deze met de opties die we hebben geconfigureerd en schrijft een volledig bewerkbare PowerPoint‑dia naar `output.pptx`. De methode maakt automatisch een dia per pagina‑instelling, dus met `FitToPages(1,1)` krijg je precies één dia.

### Verwachte output

Open `output.pptx` in Microsoft PowerPoint:

* De dia spiegelt de lay‑out van `A1:G20` uit het originele Excel‑bestand.  
* Alle tekstvakken, vormen en grafieken verschijnen als native PowerPoint‑objecten, klaar voor verdere bewerking.  
* Geen verlies van opmaak — lettertypen, kleuren en randen blijven behouden.

## Stap 5: Controleer bewerkbaarheid en los veelvoorkomende problemen op

1. **Controleer bewerkbaarheid van vormen** – Klik met de rechtermuisknop op een vorm in PowerPoint en kies **Edit Text**. Als de optie beschikbaar is, is de export geslaagd.  
2. **Ontbrekende vormen** – Zorg ervoor dat de originele Excel‑vormen niet gegroepeerd zijn met afbeeldingen; gegroepeerde objecten kunnen als één afbeelding worden gerenderd.  
3. **Grote bereiken** – Als de inhoud er krap uitziet, vergroot dan het afdrukgebied of pas `FitToPages` aan naar `(2,1)` om over twee dia's horizontaal te spreiden.  

> **Pro tip:** Wanneer je *PPTX vanuit Excel genereert* voor een bedrijfs‑template, stel dan de paginamarges van het werkblad in op de marges van de dia. Dit vermindert later handmatig herschikken.

## Volledig werkend voorbeeld

Hieronder vind je het volledige `Program.cs`‑bestand dat je kunt kopiëren, plakken en direct kunt uitvoeren.



## Wat moet je hierna leren?

De volgende tutorials behandelen nauw verwante onderwerpen die voortbouwen op de technieken die in deze gids worden gedemonstreerd. Elke bron bevat complete werkende code‑voorbeelden met stapsgewijze uitleg om je te helpen extra API‑functies onder de knie te krijgen en alternatieve implementatie‑benaderingen in je eigen projecten te verkennen.

- [Kopieer draaitabel en exporteer Excel naar PPTX met Aspose.Cells](/cells/english/net/converting-excel-files-to-other-formats/copy-pivot-table-and-export-excel-to-pptx-with-aspose-cells/)
- [Export Excel‑werkmap en werkblad‑eigenschappen naar HTML met Aspose.Cells voor .NET](/cells/english/net/workbook-operations/export-excel-properties-to-html-aspose-cells-net/)
- [Hoe Excel naar HTML exporteren met rasterlijnen met Aspose.Cells voor .NET](/cells/english/net/workbook-operations/export-excel-to-html-grid-lines-aspose-cells-net/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}