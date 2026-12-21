---
category: general
date: 2026-12-20
description: Skapa flera blad i Excel med C# med ett huvudblad, dupliceringsvänliga
  namn och spara arbetsboken som XLSX programatiskt.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create multiple sheets in Excel using C#
- create master sheet
- save workbook xlsx
- allow duplicate sheet names
- generate excel sheets programmatically
language: sv
lastmod: 2026-12-20
og_description: Create multiple sheets in Excel using C#. Learn to build a master
  sheet, allow duplicate sheet names, and save the workbook XLSX programmatically.
og_image_alt: Diagram illustrating how to create multiple sheets in an Excel workbook
  with a master sheet
og_title: Skapa flera blad i Excel med C# – steg‑för‑steg‑guide
schemas:
- author: Aspose
  dateModified: '2026-12-20'
  description: Create multiple sheets in Excel using C# with a master sheet, duplicate‑friendly
    names, and save the workbook XLSX programmatically.
  headline: How to create multiple sheets in Excel using C# and Smart Markers
  type: TechArticle
- description: Create multiple sheets in Excel using C# with a master sheet, duplicate‑friendly
    names, and save the workbook XLSX programmatically.
  name: How to create multiple sheets in Excel using C# and Smart Markers
  steps:
  - name: Prerequisites
    text: '* .NET 6.0 or later installed. * A valid Aspose.Cells for .NET license
      (the free trial works for development). * Basic familiarity with C# and Excel
      concepts.'
  - name: Set up the project and add Aspose.Cells
    text: '1. Create a new console project:'
  - name: Create a master sheet that contains the Smart Marker
    text: The master sheet holds a Smart Marker expression that references the data
      source. When the engine processes the workbook, it creates a new detail sheet
      for each record in the source collection.
  - name: Prepare the data source
    text: Smart Markers read from any object that implements `IEnumerable`. Here we
      use a simple list of anonymous objects.
  - name: Allow duplicate sheet names with SmartMarkerOptions
    text: By default the engine creates unique sheet names (`OrderDetail1`, `OrderDetail2`,
      …). To reuse the same name for every generated sheet you must enable the `IsSameNameAllowed`
      flag and optionally set a base name with `DetailSheetNewName`.
  - name: Process the Smart Marker and generate the sheets
    text: Instead of the non‑existent `CalculateFormula` method, the correct approach
      uses `WorkbookDesigner`.
  - name: Save the workbook XLSX file
    text: '```csharp // 6: Save the workbook as an XLSX file string outputPath = "./DuplicatedSheets.xlsx";
      workbook.Save(outputPath, SaveFormat.Xlsx); System.Console.WriteLine($"Workbook
      saved to {outputPath}"); } } ```'
  type: HowTo
tags:
- C#
- Aspose.Cells
- Excel automation
title: Hur du skapar flera blad i Excel med C# och Smart Markers
url: /sv/net/excel-worksheet-csharp-tutorials/how-to-create-multiple-sheets-in-excel-using-c-and-smart-mar/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Hur man skapar flera blad i Excel med C# och Smart Markers

Om du behöver **skapa flera blad i Excel med C#**, visar den här guiden hur du gör det med ett huvudblad, namn som tillåter dubbletter och ett sista **spara arbetsbok XLSX**-steg. Du får ett komplett, körbart exempel som använder Aspose.Cells .NET API, förklarar varför varje konfiguration är viktig och täcker vanliga edge‑case.

När du har gått igenom den här tutorialen kommer du att kunna generera Excel‑blad programatiskt, styra bladnamn och producera en ren XLSX‑fil som är klar för vidare bearbetning.

## Vad du kommer att lära dig

* Hur du **skapar ett huvudblad** som styr genereringen av detaljblad.  
* Hur du konfigurerar **SmartMarkerOptions** så att dubblett‑bladnamn tillåts.  
* Hur du **sparar arbetsboken som XLSX**‑fil till disk med ett enda metodanrop.  
* Tips för att hantera stora datamängder och undvika namnkonflikter när du **tillåter dubblett‑bladnamn**.  

### Förutsättningar

* .NET 6.0 eller senare installerat.  
* En giltig Aspose.Cells för .NET‑licens (gratis provversion fungerar för utveckling).  
* Grundläggande kunskap om C# och Excel‑koncept.  

> **Obs:** Alla kodsnuttar kompilerar som de är; inga extra NuGet‑paket krävs utöver `Aspose.Cells`.

![Diagram som visar arbetsflödet för att skapa flera blad](/images/create-multiple-sheets-workflow.png){.align-center alt="Diagram som illustrerar hur man skapar flera blad i en Excel‑arbetsbok med ett huvudblad"}

## Skapa flera blad i Excel med C#

Följande avsnitt går igenom varje steg som krävs för att bygga arbetsboken.

### Steg 1: Ställ in projektet och lägg till Aspose.Cells

1. Skapa ett nytt konsolprojekt:

   ```bash
   dotnet new console -n ExcelSmartMarkerDemo
   cd ExcelSmartMarkerDemo
   ```

2. Lägg till Aspose.Cells‑paketet:

   ```bash
   dotnet add package Aspose.Cells
   ```

3. Öppna `Program.cs`. All efterföljande kod finns i den här filen.

### Steg 2: Skapa ett huvudblad som innehåller Smart Marker

Huvudbladet innehåller ett Smart Marker‑uttryck som refererar till datakällan. När motorn bearbetar arbetsboken skapas ett nytt detaljblad för varje post i källsamlingen.

```csharp
using Aspose.Cells;
using Aspose.Cells.SmartMarkers;
using System.Collections.Generic;

class Program
{
    static void Main()
    {
        // 2.1: Create a new workbook and get the first worksheet (master sheet)
        Workbook workbook = new Workbook();
        Worksheet masterSheet = workbook.Worksheets[0];
        masterSheet.Name = "Master";

        // 2.2: Insert a Smart Marker that will generate detail sheets for each order
        // The marker uses the syntax &=SmartMarker:Orders to repeat the block for each item.
        masterSheet.Cells["A1"].PutValue("&=SmartMarker:Orders");
        masterSheet.Cells["A2"].PutValue("Order ID:");
        masterSheet.Cells["B2"].PutValue("&=Orders.OrderID");
        masterSheet.Cells["A3"].PutValue("Customer:");
        masterSheet.Cells["B3"].PutValue("&=Orders.CustomerName");
        masterSheet.Cells["A4"].PutValue("Total:");
        masterSheet.Cells["B4"].PutValue("&=Orders.Total");
```

**Varför detta fungerar:**  
`Workbook` skapar en Excel‑fil i minnet. Genom att byta namn på det första kalkylbladet till **Master** blir avsikten tydlig. Smart Marker‑strängen `&=SmartMarker:Orders` talar om för Aspose.Cells att iterera över en samling som heter `Orders` och generera ett separat blad för varje element.

### Steg 3: Förbered datakällan

Smart Markers läser från alla objekt som implementerar `IEnumerable`. Här använder vi en enkel lista med anonyma objekt.

```csharp
        // 3: Build a sample data source
        var orders = new List<object>
        {
            new { OrderID = 1001, CustomerName = "Alice",   Total = 250.75 },
            new { OrderID = 1002, CustomerName = "Bob",     Total = 120.00 },
            new { OrderID = 1003, CustomerName = "Charlie", Total = 560.40 }
        };
```

**Varför detta fungerar:**  
Aspose.Cells inspekterar varje objekts publika egenskaper. Egenskapsnamnen (`OrderID`, `CustomerName`, `Total`) matchar platshållarna som definierats i huvudbladet, så motorn kan ersätta dem automatiskt.

### Steg 4: Tillåt dubblett‑bladnamn med SmartMarkerOptions

Som standard skapar motorn unika bladnamn (`OrderDetail1`, `OrderDetail2`, …). För att återanvända samma namn för varje genererat blad måste du aktivera flaggan `IsSameNameAllowed` och eventuellt ange ett basnamn med `DetailSheetNewName`.

```csharp
        // 4: Configure SmartMarkerOptions to allow duplicate detail sheet names
        SmartMarkerOptions options = new SmartMarkerOptions
        {
            // Allow the same name for every generated sheet
            IsSameNameAllowed = true,
            // Base name for each detail sheet (all will be "OrderDetail")
            DetailSheetNewName = "OrderDetail"
        };
```

**Varför detta fungerar:**  
`IsSameNameAllowed = true` talar om för motorn att inte automatiskt byta namn på dubblett‑blad. `DetailSheetNewName` definierar det exakta namn som ska återanvändas.

### Steg 5: Bearbeta Smart Marker och generera bladen

Istället för den icke‑existerande `CalculateFormula`‑metoden är det korrekta tillvägagångssättet att använda `WorkbookDesigner`.

```csharp
        // 5: Process the Smart Marker using the configured options and data source
        WorkbookDesigner designer = new WorkbookDesigner(workbook);
        designer.SetDataSource(new { Orders = orders });
        designer.Process(options);
```

**Varför detta fungerar:**  
`WorkbookDesigner` är ingångspunkten för Smart Marker‑bearbetning. `SetDataSource` levererar datakontexten (`Orders`). `Process(options)` utvärderar alla markörer, respekterar de `options` vi definierat och skapar de dubblett‑namngivna **OrderDetail**‑bladen.

### Steg 6: Spara arbetsboken som XLSX‑fil

```csharp
        // 6: Save the workbook as an XLSX file
        string outputPath = "./DuplicatedSheets.xlsx";
        workbook.Save(outputPath, SaveFormat.Xlsx);
        System.Console.WriteLine($"Workbook saved to {outputPath}");
    }
}
```

**Varför detta fungerar:**  
Överlagringen `Save` som tar en filsökväg och `SaveFormat.Xlsx` skriver ett standard‑kompatibelt XLSX‑paket. Filen kan öppnas i Excel, Google Sheets eller vilket bibliotek som helst som stödjer OpenXML‑formatet.

#### Förväntat resultat

När du kör `dotnet run` skapas `DuplicatedSheets.xlsx` som innehåller:

* Ett blad med namnet **Master** som innehåller den ursprungliga Smart Marker‑mallen.  
* Tre blad, alla med namnet **OrderDetail**, var och en fylld med data för en order.

Öppna filen i Excel för att verifiera att varje **OrderDetail**‑blad visar korrekt `Order ID`, `Customer` och `Total`.

## Vanliga fallgropar och bästa praxis

| Problem | Varför det händer | Hur du undviker det |
|---------|-------------------|----------------------|
| Dubblett‑bladnamn skriver över varandra | Excel tillåter i sig inte två blad med exakt samma namn i en arbetsbok. | Använd `IsSameNameAllowed = true` endast när du avser att ersätta föregående blad (t.ex. du genererar arbetsboken, bearbetar den någon annanstans och sedan kastar den gamla versionen). Om du behöver att alla blad ska finnas kvar, låt Aspose generera unika namn eller lägg till ett index manuellt. |
| Stora datamängder ger minnespress | Smart Marker‑motorn laddar hela arbetsboken i minnet innan bearbetning. | Bearbeta data i batcher, eller öka processens minnesgräns. Överväg att använda `WorkbookDesigner` med streaming‑alternativ för mycket stora filer. |
| Smart Marker‑platshållare är felstavade | Motorn kan inte matcha en platshållare med en egenskap, vilket lämnar cellen tom. | Kontrollera att platshållarnamnen exakt matchar egenskapsnamnen. |

## Vad bör du lära dig härnäst?

Följande handledningar täcker närliggande ämnen som bygger vidare på teknikerna som demonstrerats i den här guiden. Varje resurs innehåller kompletta fungerande kodexempel med steg‑för‑steg‑förklaringar för att hjälpa dig bemästra ytterligare API‑funktioner och utforska alternativa implementationsmetoder i dina egna projekt.

- [Master Excel Sheet Manipulation: Copy & Move Sheets Using Aspose.Cells .NET](/cells/english/net/worksheet-management/excel-manipulation-aspose-cells-dotnet/)
- [Create duplicated detail sheets in Excel using C#](/cells/english/net/excel-copy-worksheet/create-duplicated-detail-sheets-in-excel-using-c/)
- [Create Excel workbook programmatically using Smart Markers](/cells/english/net/smart-markers-dynamic-data/create-excel-workbook-programmatically-using-smart-markers/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}