---
category: general
date: 2026-12-20
description: Save excel file c# and apply alternating row colors by importing a DataTable
  and styling rows in just a few steps.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- save excel file c#
- apply alternating row colors
- import datatable to excel
- generate excel with alternating colors
- how to set row background color
language: sv
lastmod: 2026-12-20
og_description: Spara Excel-fil i C# och lägg omedelbart till alternerande radfärger.
  Lär dig att importera en DataTable, formatera rader och skapa en stiliserad arbetsbok.
og_image_alt: C# console app saving an Excel workbook with alternating row colors
og_title: Save excel file c# – quick guide to alternating row colors
schemas:
- author: Aspose
  dateModified: '2026-12-20'
  description: Save excel file c# and apply alternating row colors by importing a
    DataTable and styling rows in just a few steps.
  headline: Save excel file c# with alternating row colors
  type: TechArticle
tags:
- C#
- Excel automation
- Aspose.Cells
title: Spara Excel-fil i C# med alternerande radfärger
url: /sv/net/excel-colors-and-background-settings/save-excel-file-c-with-alternating-row-colors/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Spara Excel-fil c# med alternerande radfärger

Om du behöver **save excel file c#** och göra raderna lättare att läsa, visar den här guiden hur du importerar en `DataTable`, applicerar alternerande bakgrundsfärger och skriver arbetsboken till disk. Du kommer att se ett komplett, körbart exempel som bara använder Aspose.Cells och kärn‑.NET‑API:er.

Att exportera tabulära data till Excel är en vanlig uppgift för rapportering, analys och funktioner för användar‑nedladdning. I slutet av den här handledningen kommer du att kunna **import datatable to excel**, **apply alternating row colors**, och **save excel file c#** med ett enda metodanrop.

## Förutsättningar

* .NET 6.0 eller senare installerat.
* En Aspose.Cells för .NET-licens (gratis provversion fungerar för utveckling).
* Grundläggande kunskap om `DataTable`.
* Visual Studio 2022 eller någon C#‑kompatibel IDE.

## Steg 1: Ställ in projektet och lägg till Aspose.Cells

Skapa ett konsolprojekt och lägg till Aspose.Cells NuGet‑paketet:

```bash
dotnet new console -n ExcelStyler
cd ExcelStyler
dotnet add package Aspose.Cells
```

Paketet tillhandahåller `Workbook`, `Style` och relaterade typer som behövs för att **save excel file c#** med anpassad formatering.

## Steg 2: Förbered ett exempel‑DataTable

För demonstration bygger vi ett litet `DataTable`. Ersätt detta med din egen datakälla vid behov.

```csharp
using System;
using System.Data;

DataTable GetSampleData()
{
    var table = new DataTable("Report");
    table.Columns.Add("Id", typeof(int));
    table.Columns.Add("Name", typeof(string));
    table.Columns.Add("Score", typeof(double));

    table.Rows.Add(1, "Alice", 85.5);
    table.Rows.Add(2, "Bob", 92.0);
    table.Rows.Add(3, "Charlie", 78.3);
    table.Rows.Add(4, "Diana", 88.8);
    table.Rows.Add(5, "Ethan", 91.2);

    return table;
}
```

## Steg 3: Skapa arbetsboken och definiera radstilar

Kärnan i **how to set row background color** är att bygga en `Style[]` som alternerar mellan två nyanser. Aspose.Cells låter dig skapa ett nytt `Style`‑objekt för varje rad och anpassa dess fyllning.

```csharp
using Aspose.Cells;
using System.Drawing;

// Create a new workbook
var workbook = new Workbook();

// Retrieve the source data
DataTable dataTable = GetSampleData();

// Build a style array – one style per data row
Style[] rowStyles = new Style[dataTable.Rows.Count];
for (int i = 0; i < rowStyles.Length; i++)
{
    // Create a new style instance
    rowStyles[i] = workbook.CreateStyle();

    // Alternate between LightYellow and LightCyan
    rowStyles[i].ForegroundColor = (i % 2 == 0) ? Color.LightYellow : Color.LightCyan;
    rowStyles[i].Pattern = BackgroundType.Solid;
}
```

**Varför detta fungerar**

* `CreateStyle()` returnerar en isolerad stil som inte påverkar andra celler.  
* Att sätta `ForegroundColor` tillsammans med `Pattern = BackgroundType.Solid` fyller cellens bakgrund.  
* Modulo‑operationen (`i % 2`) skapar den alternerande effekten som krävs för **apply alternating row colors**.

## Steg 4: Importera DataTable med stilarrayen

Importera nu data till det första kalkylbladet samtidigt som du bifogar den förbyggda stilarrayen. Överlagringen `ImportDataTable` som accepterar `Style[]` applicerar varje stil på motsvarande rad.

```csharp
// Import the DataTable into the first worksheet, applying the style array
Worksheet sheet = workbook.Worksheets[0];
sheet.Cells.ImportDataTable(dataTable, true, "A1", rowStyles);
```

Viktiga punkter:

* `true` talar om för Aspose.Cells att skriva kolumnrubriker.  
* `"A1"` markerar den översta vänstra cellen där data börjar.  
* Genom att tillhandahålla `rowStyles` garanteras att varje importerad rad får rätt bakgrundsfärg.

## Steg 5: Spara den stilade arbetsboken till disk

Spara slutligen arbetsboken. Detta steg uppfyller målet **save excel file c#**.

```csharp
using System.IO;

// Define the output path – adjust as needed
string outputPath = Path.Combine(
    Environment.GetFolderPath(Environment.SpecialFolder.Desktop),
    "StyledReport.xlsx");

// Save the workbook
workbook.Save(outputPath);

Console.WriteLine($"Workbook saved to: {outputPath}");
```

När du öppnar `StyledReport.xlsx` kommer du att se rubrikraden med standardstil och varje datarad färgad alternerande i LightYellow och LightCyan.

## Fullt fungerande exempel

Kopiera, klistra in och kör följande fristående program:



## Vad bör du lära dig härnäst?

Följande handledningar täcker närbesläktade ämnen som bygger på teknikerna som demonstreras i den här guiden. Varje resurs innehåller kompletta fungerande kodexempel med steg‑för‑steg‑förklaringar för att hjälpa dig bemästra ytterligare API‑funktioner och utforska alternativa implementationsmetoder i dina egna projekt.

- [Apply Alternating Row Colors in Excel with C# – Complete Guide](/cells/english/net/excel-colors-and-background-settings/apply-alternating-row-colors-in-excel-with-c-complete-guide/)
- [Add background color excel – Alternating Row Styles in C#](/cells/english/net/excel-colors-and-background-settings/add-background-color-excel-alternating-row-styles-in-c/)
- [How to add alternating column colors in Excel using C#](/cells/english/net/excel-colors-and-background-settings/how-to-add-alternating-column-colors-in-excel-using-c/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}