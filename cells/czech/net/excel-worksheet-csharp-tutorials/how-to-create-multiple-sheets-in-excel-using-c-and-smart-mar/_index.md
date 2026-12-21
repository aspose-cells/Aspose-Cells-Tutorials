---
category: general
date: 2026-12-20
description: Create multiple sheets in Excel using C# with a master sheet, duplicate‑friendly
  names, and save the workbook XLSX programmatically.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create multiple sheets in Excel using C#
- create master sheet
- save workbook xlsx
- allow duplicate sheet names
- generate excel sheets programmatically
language: cs
lastmod: 2026-12-20
og_description: Vytvořte v Excelu více listů pomocí C#. Naučte se vytvořit hlavní
  list, povolit duplicitní názvy listů a programově uložit sešit ve formátu XLSX.
og_image_alt: Diagram illustrating how to create multiple sheets in an Excel workbook
  with a master sheet
og_title: Vytvořte v Excelu více listů pomocí C# – průvodce krok za krokem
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
title: Jak vytvořit více listů v Excelu pomocí C# a Smart Markers
url: /cs/net/excel-worksheet-csharp-tutorials/how-to-create-multiple-sheets-in-excel-using-c-and-smart-mar/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Jak vytvořit více listů v Excelu pomocí C# a Smart Markerů

Pokud potřebujete **vytvořit více listů v Excelu pomocí C#**, tento průvodce vám ukáže, jak na to s pomocí hlavního listu, názvů listů přátelských k duplicitám a konečného kroku **uložení sešitu XLSX**. Uvidíte kompletní, spustitelný příklad, který používá Aspose.Cells .NET API, vysvětlí, proč je každé nastavení důležité, a pokryje běžné okrajové případy.

Na konci tohoto tutoriálu budete schopni programově generovat listy v Excelu, řídit pojmenování listů a vytvořit čistý soubor XLSX připravený pro další zpracování.

## Co se naučíte

* Jak **vytvořit hlavní list**, který řídí generování detailních listů.  
* Jak nakonfigurovat **SmartMarkerOptions**, aby byly povoleny duplicitní názvy listů.  
* Jak **uložit sešit XLSX** na disk jedním voláním metody.  
* Tipy pro práci s velkými datovými sadami a vyhnutí se kolizím názvů, když **povolíte duplicitní názvy listů**.  

### Předpoklady

* Nainstalovaný .NET 6.0 nebo novější.  
* Platná licence Aspose.Cells pro .NET (zkušební verze funguje pro vývoj).  
* Základní znalost C# a konceptů Excelu.  

> **Poznámka:** Všechny úryvky kódu se kompilují tak, jak jsou; není potřeba žádných dalších NuGet balíčků kromě `Aspose.Cells`.

![Diagram showing create multiple sheets workflow](/images/create-multiple-sheets-workflow.png){.align-center alt="Diagram ilustrující, jak vytvořit více listů v Excel sešitu s hlavním listem"}

## Vytvoření více listů v Excelu pomocí C#

Následující sekce vás provede každým krokem potřebným k vytvoření sešitu.

### Krok 1: Nastavení projektu a přidání Aspose.Cells

1. Vytvořte nový konzolový projekt:

   ```bash
   dotnet new console -n ExcelSmartMarkerDemo
   cd ExcelSmartMarkerDemo
   ```

2. Přidejte balíček Aspose.Cells:

   ```bash
   dotnet add package Aspose.Cells
   ```

3. Otevřete `Program.cs`. Veškerý následující kód bude v tomto souboru.

### Krok 2: Vytvoření hlavního listu, který obsahuje Smart Marker

Hlavní list obsahuje výraz Smart Marker, který odkazuje na zdroj dat. Když engine zpracuje sešit, vytvoří nový detailní list pro každý záznam ve zdrojové kolekci.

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

**Proč to funguje:**  
`Workbook` vytvoří Excel soubor v paměti. Přejmenování prvního listu na **Master** dává záměru explicitní význam. Řetězec Smart Marker `&=SmartMarker:Orders` říká Aspose.Cells, aby iteroval přes kolekci pojmenovanou `Orders` a vygeneroval samostatný list pro každý prvek.

### Krok 3: Příprava zdroje dat

Smart Markery čtou z libovolného objektu, který implementuje `IEnumerable`. Zde použijeme jednoduchý seznam anonymních objektů.

```csharp
        // 3: Build a sample data source
        var orders = new List<object>
        {
            new { OrderID = 1001, CustomerName = "Alice",   Total = 250.75 },
            new { OrderID = 1002, CustomerName = "Bob",     Total = 120.00 },
            new { OrderID = 1003, CustomerName = "Charlie", Total = 560.40 }
        };
```

**Proč to funguje:**  
Aspose.Cells prozkoumá veřejné vlastnosti každého objektu. Názvy vlastností (`OrderID`, `CustomerName`, `Total`) odpovídají zástupným znakům definovaným v hlavním listu, takže engine je může automaticky nahradit.

### Krok 4: Povolení duplicitních názvů listů pomocí SmartMarkerOptions

Ve výchozím nastavení engine vytváří jedinečné názvy listů (`OrderDetail1`, `OrderDetail2`, …). Chcete-li pro každý vygenerovaný list použít stejný název, musíte povolit příznak `IsSameNameAllowed` a volitelně nastavit základní název pomocí `DetailSheetNewName`.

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

**Proč to funguje:**  
`IsSameNameAllowed = true` říká engine, aby neprováděl automatické přejmenování duplicitních listů. `DetailSheetNewName` určuje přesný název, který bude znovu použit.

### Krok 5: Zpracování Smart Markeru a generování listů

Místo neexistující metody `CalculateFormula` je správný přístup použít `WorkbookDesigner`.

```csharp
        // 5: Process the Smart Marker using the configured options and data source
        WorkbookDesigner designer = new WorkbookDesigner(workbook);
        designer.SetDataSource(new { Orders = orders });
        designer.Process(options);
```

**Proč to funguje:**  
`WorkbookDesigner` je vstupní bod pro zpracování Smart Markerů. `SetDataSource` poskytuje kontext dat (`Orders`). `Process(options)` vyhodnotí všechny markery, respektuje definované `options` a vytvoří listy s duplicitním názvem **OrderDetail**.

### Krok 6: Uložení sešitu XLSX

```csharp
        // 6: Save the workbook as an XLSX file
        string outputPath = "./DuplicatedSheets.xlsx";
        workbook.Save(outputPath, SaveFormat.Xlsx);
        System.Console.WriteLine($"Workbook saved to {outputPath}");
    }
}
```

**Proč to funguje:**  
Přetížení `Save`, které přijímá cestu k souboru a `SaveFormat.Xlsx`, zapíše standardně kompatibilní XLSX balíček. Soubor lze otevřít v Excelu, Google Sheets nebo v jakékoli knihovně podporující formát OpenXML.

#### Očekávaný výsledek

Spuštěním `dotnet run` se vytvoří soubor `DuplicatedSheets.xlsx`, který obsahuje:

* List pojmenovaný **Master** s původní šablonou Smart Markeru.  
* Tři listy, všechny pojmenované **OrderDetail**, každý naplněný daty jedné objednávky.

Otevřete soubor v Excelu a ověřte, že každý list **OrderDetail** zobrazuje správné `Order ID`, `Customer` a `Total`.

## Časté problémy a osvědčené postupy

| Problém | Proč k tomu dochází | Jak tomu předejít |
|---------|---------------------|-------------------|
| Duplicitní názvy listů přepisují jeden druhý | Excel sám neumožňuje mít ve stejném sešitu dva listy se stejným názvem. | Používejte `IsSameNameAllowed = true` pouze tehdy, když chcete přepsat předchozí list (např. vygenerujete sešit, zpracujete ho jinde a starou verzi zahodíte). Pokud potřebujete, aby všechny listy zůstaly, nechte Aspose generovat jedinečné názvy nebo ručně přidejte index. |
| Velké datové sady způsobují tlak na paměť | Engine Smart Marker načte celý sešit do paměti před zpracováním. | Zpracovávejte data po dávkách nebo zvýšte limit paměti procesu. Zvažte použití `WorkbookDesigner` s možnostmi streamování pro velmi velké soubory. |
| Zástupné znaky Smart Markeru jsou špatně napsané | Engine nedokáže přiřadit zástupný znak k vlastnosti, takže buňka zůstane prázdná. | Ověřte, že názvy zástupných znaků přesně odpovídají názvům vlastností. |

## Co byste se měli naučit dál?

Následující tutoriály se zabývají úzce souvisejícími tématy, která staví na technikách předvedených v tomto průvodci. Každý zdroj obsahuje kompletní funkční ukázky kódu s podrobným krok‑za‑krokem vysvětlením, aby vám pomohl zvládnout další funkce API a prozkoumat alternativní implementační přístupy ve vašich projektech.

- [Master Excel Sheet Manipulation: Copy & Move Sheets Using Aspose.Cells .NET](/cells/english/net/worksheet-management/excel-manipulation-aspose-cells-dotnet/)
- [Create duplicated detail sheets in Excel using C#](/cells/english/net/excel-copy-worksheet/create-duplicated-detail-sheets-in-excel-using-c/)
- [Create Excel workbook programmatically using Smart Markers](/cells/english/net/smart-markers-dynamic-data/create-excel-workbook-programmatically-using-smart-markers/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}