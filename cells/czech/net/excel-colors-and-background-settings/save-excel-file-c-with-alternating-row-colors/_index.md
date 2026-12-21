---
category: general
date: 2026-12-20
description: Uložte soubor Excel v C# a aplikujte střídavé barvy řádků importováním
  DataTable a stylováním řádků během několika kroků.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- save excel file c#
- apply alternating row colors
- import datatable to excel
- generate excel with alternating colors
- how to set row background color
language: cs
lastmod: 2026-12-20
og_description: Uložte soubor Excel v C# a okamžitě přidejte střídavé barvy řádků.
  Naučte se importovat DataTable, stylovat řádky a vytvořit stylovaný sešit.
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
title: Uložit Excel soubor v C# s alternujícími barvami řádků
url: /cs/net/excel-colors-and-background-settings/save-excel-file-c-with-alternating-row-colors/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Uložení souboru Excel v C# s barvami střídajících se řádků

Pokud potřebujete **save excel file c#** a usnadnit čtení řádků, tento průvodce vám ukáže, jak importovat `DataTable`, použít střídající se barvy pozadí a zapsat sešit na disk. Uvidíte kompletní, spustitelný příklad, který používá pouze Aspose.Cells a základní .NET API.  

Exportování tabulkových dat do Excelu je častý úkol pro reportování, analytiku a funkce stahování uživateli. Na konci tohoto tutoriálu budete schopni **import datatable to excel**, **apply alternating row colors** a **save excel file c#** jedním voláním metody.

## Požadavky

* .NET 6.0 nebo novější nainstalováno.  
* Licence Aspose.Cells pro .NET (bezplatná zkušební verze funguje pro vývoj).  
* Základní znalost `DataTable`.  
* Visual Studio 2022 nebo jakékoli IDE kompatibilní s C#.

## Krok 1: Nastavení projektu a přidání Aspose.Cells

Vytvořte konzolový projekt a přidejte NuGet balíček Aspose.Cells:

```bash
dotnet new console -n ExcelStyler
cd ExcelStyler
dotnet add package Aspose.Cells
```

Balíček poskytuje `Workbook`, `Style` a související typy potřebné k **save excel file c#** s vlastním formátováním.

## Krok 2: Připravte ukázkový DataTable

Pro demonstraci vytvoříme malý `DataTable`. V případě potřeby jej nahraďte vlastním zdrojem dat.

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

## Krok 3: Vytvořte sešit a definujte styly řádků

Jádrem **how to set row background color** je vytvoření pole `Style[]`, které střídá dva odstíny. Aspose.Cells vám umožní vytvořit nový objekt `Style` pro každý řádek a přizpůsobit jeho výplň.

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

**Proč to funguje**

* `CreateStyle()` vrací izolovaný styl, který neovlivní ostatní buňky.  
* Nastavení `ForegroundColor` spolu s `Pattern = BackgroundType.Solid` vyplní pozadí buňky.  
* Operace modulo (`i % 2`) vytváří střídavý efekt požadovaný pro **apply alternating row colors**.

## Krok 4: Importujte DataTable s polem stylů

Nyní importujte data do prvního listu a připojte předem vytvořené pole stylů. Přetížení `ImportDataTable`, které přijímá `Style[]`, aplikuje každý styl na odpovídající řádek.

```csharp
// Import the DataTable into the first worksheet, applying the style array
Worksheet sheet = workbook.Worksheets[0];
sheet.Cells.ImportDataTable(dataTable, true, "A1", rowStyles);
```

Klíčové body:

* `true` říká Aspose.Cells, aby zapisoval záhlaví sloupců.  
* `"A1"` označuje levý horní buňku, kde data začínají.  
* Poskytnutí `rowStyles` zaručuje, že každý importovaný řádek získá správnou barvu pozadí.

## Krok 5: Uložte stylovaný sešit na disk

Nakonec uložte sešit. Tento krok splňuje cíl **save excel file c#**.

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

Když otevřete `StyledReport.xlsx`, uvidíte řádek záhlaví s výchozím stylem a každý datový řádek bude střídavě obarvený barvami LightYellow a LightCyan.

## Kompletní funkční příklad

Zkopírujte, vložte a spusťte následující samostatný program:



## Co byste se měli naučit dál?

Následující tutoriály pokrývají úzce související témata, která staví na technikách předvedených v tomto průvodci. Každý zdroj obsahuje kompletní funkční ukázky kódu s podrobnými vysvětleními, které vám pomohou zvládnout další funkce API a prozkoumat alternativní přístupy k implementaci ve vašich projektech.

- [Použít střídavé barvy řádků v Excelu s C# – Kompletní průvodce](/cells/english/net/excel-colors-and-background-settings/apply-alternating-row-colors-in-excel-with-c-complete-guide/)
- [Přidat barvu pozadí v Excelu – Střídavé styly řádků v C#](/cells/english/net/excel-colors-and-background-settings/add-background-color-excel-alternating-row-styles-in-c/)
- [Jak přidat střídavé barvy sloupců v Excelu pomocí C#](/cells/english/net/excel-colors-and-background-settings/how-to-add-alternating-column-colors-in-excel-using-c/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}