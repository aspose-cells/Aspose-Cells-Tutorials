---
category: general
date: 2026-12-28
description: Exportera Excel till PPTX med Aspose.Cells i C#. Lär dig hur du konverterar
  ett Excel‑ark till PowerPoint med redigerbara former på några minuter.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- export excel to pptx
- convert excel worksheet to powerpoint
- how to export excel as powerpoint
- generate pptx from excel
language: sv
lastmod: 2026-12-28
og_description: Exportera Excel till PPTX med Aspose.Cells i C#. Den här handledningen
  visar hur du konverterar ett Excel-ark till PowerPoint och bevarar redigerbara former
  och layout.
og_image_alt: Screenshot of a PowerPoint slide generated from an Excel sheet using
  Aspose.Cells
og_title: Exportera Excel till PPTX – komplett C#‑handledning för utvecklare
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
title: Exportera Excel till PPTX med Aspose.Cells – steg‑för‑steg‑guide
url: /sv/net/converting-excel-files-to-other-formats/export-excel-to-pptx-with-aspose-cells-step-by-step-guide/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Exportera Excel till PPTX med Aspose.Cells – steg‑för‑steg guide

Om du behöver **exportera Excel till PPTX**, visar den här guiden hur du gör det med Aspose.Cells i C#. Oavsett om du vill *konvertera ett Excel‑arbetsblad till PowerPoint* för en säljpresentation eller bädda in live‑data i en presentation, låter följande steg dig skapa en PPTX‑fil som behåller redigerbara textrutor och former.

Du kommer att lära dig hur du konfigurerar exportalternativen, definierar arbetsbladsområdet och skapar en bild som ser exakt ut som källområdet. Handledningen täcker också vanliga fallgropar, såsom att bevara formers redigerbarhet och att anpassa stora områden till en enda bild. I slutet kommer du att kunna **generera PPTX från Excel** i vilken .NET‑applikation som helst.

## Förutsättningar

* .NET 6.0 (eller .NET Framework 4.7.2+) installerat  
* En licensierad kopia av **Aspose.Cells** och **Aspose.Slides** (den kostnadsfria utvärderingen fungerar för testning)  
* En IDE såsom Visual Studio 2022 eller VS Code med C#‑tillägget  
* En Excel‑fil (`input.xlsx`) som innehåller data och former du vill exportera  

> **Pro tip:** Behåll din Excel‑arbetsbok i samma mapp som projektet för att undvika problem med sökvägsupplösning under utveckling.

## Exportera Excel till PPTX – konfigurera projektet

1. **Skapa ett nytt konsolprojekt**  

   ```bash
   dotnet new console -n ExcelToPptxDemo
   cd ExcelToPptxDemo
   ```

2. **Lägg till de nödvändiga NuGet‑paketen**  

   ```bash
   dotnet add package Aspose.Cells
   dotnet add package Aspose.Slides
   ```

3. **Kopiera `input.xlsx`** till projektets rot eller en dedikerad `data`‑mapp.  

   Din filstruktur bör se ut så här:

   ```
   ExcelToPptxDemo/
   ├─ Program.cs
   ├─ input.xlsx
   └─ ExcelToPptxDemo.csproj
   ```

## Steg 1: Ladda Excel‑arbetsboken som innehåller former

Den första kodraden öppnar arbetsboken. Aspose.Cells läser filen utan att Microsoft Office behöver vara installerat.

```csharp
using Aspose.Cells;
using Aspose.Slides;   // required for PPTX output

// Load the workbook
Workbook workbook = new Workbook("input.xlsx");
```

*Varför detta är viktigt:* Att ladda arbetsboken ger dig åtkomst till arbetsblad, diagram och alla ritobjekt (former, textrutor) som du senare vill behålla redigerbara i PowerPoint.

## Steg 2: Konfigurera exportalternativ för att behålla former redigerbara

När du konverterar Excel till PowerPoint vill du vanligtvis att formerna förblir redigerbara; annars blir de statiska bilder. Klassen `ImageOrPrintOptions` låter dig styra detta beteende.

```csharp
// Configure export options
ImageOrPrintOptions exportOptions = new ImageOrPrintOptions
{
    SaveFormat = SaveFormat.Pptx,          // Target format
    ExportEditableShapes = true            // Preserve TextBox/Shape editability
};
```

*Varför detta är viktigt:* Att sätta `ExportEditableShapes = true` säkerställer att den resulterande PPTX‑bilden innehåller inbyggda PowerPoint‑former, inte plattade bilder. Detta är avgörande för alla som planerar att justera bilden efter export.

## Steg 3: Definiera arbetsbladsområdet att exportera och anpassa det till en enda bild

Du kan exportera hela bladet eller ett specifikt område. Här sätter vi ett utskriftsområde (`A1:G20`) och tvingar innehållet att passa på en bild.

```csharp
// Choose the first worksheet
Worksheet sheet = workbook.Worksheets[0];

// Define the printable area (adjust as needed)
sheet.PageSetup.PrintArea = "A1:G20";

// Fit the range to a single slide (1 page wide, 1 page tall)
sheet.PageSetup.FitToPages(1, 1);
```

*Varför detta är viktigt:* `PrintArea` begränsar exporten till de celler du är intresserad av, medan `FitToPages(1, 1)` skalar innehållet så att det inte sprider sig över flera bilder. Detta är ett vanligt krav när du *hur man exporterar Excel som PowerPoint* för en koncis presentation.

## Steg 4: Exportera området som en PPTX‑bild

Nu anropar vi metoden `ExportToImage` på arbetsbladets `Cells`‑samling. Även om metodnamnet nämner “image”, respekterar den det `SaveFormat` vi har satt och kan producera en PPTX‑fil.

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

*Varför detta är viktigt:* `ExportToImage` läser cellmatrisen, renderar den med de alternativ vi konfigurerat och skriver en helt redigerbar PowerPoint‑bild till `output.pptx`. Metoden skapar automatiskt en bild per sidinställningskonfiguration, så med `FitToPages(1,1)` får du exakt en bild.

### Förväntat resultat

Öppna `output.pptx` i Microsoft PowerPoint:

* Bilden speglar layouten av `A1:G20` från den ursprungliga Excel‑filen.  
* Alla textrutor, former och diagram visas som inbyggda PowerPoint‑objekt, redo för vidare redigering.  
* Ingen förlust av formatering—typsnitt, färger och kantlinjer bevaras.

## Steg 5: Verifiera redigerbarhet och felsök vanliga problem

1. **Kontrollera formens redigerbarhet** – Högerklicka på en form i PowerPoint och välj **Edit Text**. Om alternativet är tillgängligt har exporten lyckats.  
2. **Saknade former** – Se till att de ursprungliga Excel‑formerna inte är grupperade med bilder; grupperade objekt kan renderas som en enda bild.  
3. **Stora områden** – Om innehållet ser trångt ut, öka utskriftsområdet eller justera `FitToPages` till `(2,1)` för att sprida över två bilder horisontellt.  

> **Pro tip:** När du *genererar PPTX från Excel* för en företagsmall, ställ in arbetsbladets sidmarginaler så att de matchar bildens marginalinställningar. Detta minskar behovet av manuell omplacering senare.

## Fullt fungerande exempel

Nedan är den kompletta `Program.cs`‑filen som du kan kopiera, klistra in och köra direkt.



## Vad bör du lära dig härnäst?

Följande handledningar täcker närliggande ämnen som bygger på teknikerna som demonstreras i den här guiden. Varje resurs innehåller kompletta fungerande kodexempel med steg‑för‑steg‑förklaringar för att hjälpa dig bemästra ytterligare API‑funktioner och utforska alternativa implementationsmetoder i dina egna projekt.

- [Kopiera pivottabell och exportera Excel till PPTX med Aspose.Cells](/cells/english/net/converting-excel-files-to-other-formats/copy-pivot-table-and-export-excel-to-pptx-with-aspose-cells/)
- [Exportera Excel‑arbetsbok och arbetsblads‑egenskaper till HTML med Aspose.Cells för .NET](/cells/english/net/workbook-operations/export-excel-properties-to-html-aspose-cells-net/)
- [Hur man exporterar Excel till HTML med rutnätslinjer med Aspose.Cells för .NET](/cells/english/net/workbook-operations/export-excel-to-html-grid-lines-aspose-cells-net/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}