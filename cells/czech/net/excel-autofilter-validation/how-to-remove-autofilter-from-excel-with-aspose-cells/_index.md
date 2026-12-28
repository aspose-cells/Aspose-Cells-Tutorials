---
category: general
date: 2026-12-28
description: Odstraňte automatický filtr z Excelu pomocí C# a Aspose.Cells. Naučte
  se, jak smazat automatický filtr, vypnout automatický filtr a odstranit filtr tabulky
  v Excelu během několika jednoduchých kroků.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- remove autofilter from excel
- how to delete autofilter
- turn off autofilter
- delete excel table filter
language: cs
lastmod: 2026-12-28
og_description: Odstraňte automatický filtr z Excelu okamžitě. Následujte tento průvodce,
  jak smazat automatický filtr, vypnout automatický filtr a vyčistit tabulky v Excelu
  pomocí Aspose.Cells.
og_image_alt: Screenshot showing Excel worksheet after remove autofilter from excel
og_title: Odstraňte automatický filtr z Excelu pomocí Aspose.Cells – rychlý průvodce
  C#
schemas:
- author: Aspose
  dateModified: '2026-12-28'
  description: remove autofilter from excel using C# and Aspose.Cells. Learn how to
    delete autofilter, turn off autofilter, and delete excel table filter in a few
    simple steps.
  headline: How to remove autofilter from Excel with Aspose.Cells
  type: TechArticle
tags:
- Aspose.Cells
- C#
- Excel automation
title: Jak odstranit automatický filtr z Excelu pomocí Aspose.Cells
url: /cs/net/excel-autofilter-validation/how-to-remove-autofilter-from-excel-with-aspose-cells/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Jak odstranit autofilter z Excelu pomocí Aspose.Cells

Pokud potřebujete **odstranit autofilter z Excelu**, tento průvodce vám ukáže kompletní, připravené řešení. Ať už čistíte zprávu, připravujete data k importu, nebo jen chcete přehledný sešit, naučíte se, jak smazat autofilter, vypnout autofilter a smazat filtr tabulky v Excelu pomocí Aspose.Cells API.

Tutoriál pokrývá vše, co potřebujete: požadované NuGet balíčky, krok‑za‑krokem průchod kódem a tipy pro řešení okrajových případů, jako jsou více tabulek na stejném listu. Na konci budete mít znovupoužitelnou C# metodu, která odstraní uživatelské rozhraní AutoFilter a zároveň zachová podkladová data tabulky.

## Odstranění autofilteru z Excelu – přehled

Tato sekce stručně shrnuje problém a řešení na vysoké úrovni. Načtete sešit, najdete cílovou tabulku, vymažete její AutoFilter a soubor uložíte zpět na disk. Stejný vzor lze použít na jakýkoli sešit, který obsahuje filtr na úrovni tabulky.

## Požadavky

Before you start, make sure you have:

* .NET 6.0 nebo novější (kód také funguje s .NET Core 3.1 a .NET Framework 4.7+)
* Visual Studio 2022 nebo jakékoli C# IDE, které preferujete
* Licence Aspose.Cells (bezplatná zkušební verze funguje pro testování)
* Sešit, který již obsahuje AutoFilter (v příkladu se používá ukázkový soubor `TableWithAutoFilter.xlsx`)

## Instalace Aspose.Cells

Přidejte balíček Aspose.Cells do svého projektu:

```bash
dotnet add package Aspose.Cells
```

Nebo použijte UI NuGet Package Manageru ve Visual Studiu. Balíček poskytuje třídy `Workbook`, `Worksheet` a `Table`, které jsou potřebné pro manipulaci se soubory Excel.

## Krok 1: Načtení sešitu, který obsahuje tabulku s AutoFilterem

```csharp
using Aspose.Cells;

// Provide the full path to the source workbook
string sourcePath = @"C:\Data\TableWithAutoFilter.xlsx";

Workbook workbook = new Workbook(sourcePath);
```

*Proč je tento krok důležitý*: Načtení sešitu vytvoří v‑paměti reprezentaci souboru Excel, což vám umožní prohlížet a upravovat jeho obsah, aniž byste museli otevřít samotný Excel.

## Krok 2: Přístup k listu, který obsahuje tabulku

```csharp
// Index 0 refers to the first worksheet; adjust if your table is elsewhere
Worksheet worksheet = workbook.Worksheets[0];
```

Pokud máte více listů, můžete správný najít podle názvu:

```csharp
Worksheet worksheet = workbook.Worksheets["DataSheet"];
```

## Krok 3: Získání tabulky (ListObject), kterou chcete vyčistit

```csharp
// The first ListObject on the sheet is accessed with index 0
Table table = worksheet.ListObjects[0];
```

*Tip*: Když list obsahuje několik tabulek, projděte `worksheet.ListObjects` a vyberte tu, jejíž `DisplayName` odpovídá vašemu cíli.

## Krok 4: Odstranění AutoFilteru při zachování tabulky

```csharp
// Clear any filter criteria applied to the table
if (table.AutoFilter != null)
{
    // Remove all filter columns – this effectively turns off the AutoFilter UI
    table.AutoFilter.FilterColumns.Clear();
}
```

Výše uvedený kód **vypíná autofilter** pro vybranou tabulku, aniž by smazal samotnou tabulku. Všechny řádky zůstávají viditelné a vzorce odkazující na tabulku nadále fungují.

### Jak smazat autofilter z více tabulek

```csharp
foreach (Table tbl in worksheet.ListObjects)
{
    if (tbl.AutoFilter != null)
    {
        tbl.AutoFilter.FilterColumns.Clear(); // delete autofilter for each table
    }
}
```

Smyčka zajišťuje, že **jak smazat autofilter** z každé tabulky na listu je provedeno v jediném průchodu.

## Krok 5: Uložení sešitu bez uživatelského rozhraní AutoFilter

```csharp
// Choose a new file name to avoid overwriting the original
string outputPath = @"C:\Data\Output_NoAutoFilter.xlsx";
workbook.Save(outputPath);
```

Po uložení, otevření `Output_NoAutoFilter.xlsx` v Excelu zobrazí tabulku bez jakýchkoli rozbalovacích filtrů – přesně to, co očekáváte, když **odstraníte autofilter z Excelu**.

## Kompletní, spustitelný příklad

Níže je kompletní program, který spojuje všechny kroky. Zkopírujte jej do konzolové aplikace a spusťte.

```csharp
using System;
using Aspose.Cells;

namespace RemoveAutoFilterDemo
{
    class Program
    {
        static void Main()
        {
            // Paths – adjust to your environment
            string sourcePath = @"C:\Data\TableWithAutoFilter.xlsx";
            string outputPath = @"C:\Data\Output_NoAutoFilter.xlsx";

            // 1. Load workbook
            Workbook workbook = new Workbook(sourcePath);

            // 2. Get the first worksheet
            Worksheet worksheet = workbook.Worksheets[0];

            // 3. Ensure the worksheet contains at least one table
            if (worksheet.ListObjects.Count == 0)
            {
                Console.WriteLine("No tables found on the worksheet.");
                return;
            }

            // 4. Access the first table (ListObject)
            Table table = worksheet.ListObjects[0];

            // 5. Remove the AutoFilter – this **turns off autofilter** for the table
            if (table.AutoFilter != null)
            {
                table.AutoFilter.FilterColumns.Clear();
            }

            // Optional: remove autofilter from all tables on the sheet
            // foreach (Table tbl in worksheet.ListObjects)
            // {
            //     if (tbl.AutoFilter != null) tbl.AutoFilter.FilterColumns.Clear();
            // }

            // 6. Save the modified workbook
            workbook.Save(outputPath);

            Console.WriteLine($"AutoFilter removed. Saved file: {outputPath}");
        }
    }
}
```

**Očekávaný výstup**  
Když spustíte program, konzole vypíše:

```
AutoFilter removed. Saved file: C:\Data\Output_NoAutoFilter.xlsx
```

Otevření výsledného souboru Excel zobrazí tabulku bez jakýchkoli šipek filtrů, což potvrzuje, že operace **delete excel table filter** byla úspěšná.

## Časté otázky a

## Co byste se měli naučit dál?

Následující tutoriály pokrývají úzce související témata, která staví na technikách předvedených v tomto průvodci. Každý zdroj obsahuje kompletní funkční ukázky kódu s krok‑za‑krokem vysvětlením, které vám pomohou zvládnout další funkce API a prozkoumat alternativní přístupy k implementaci ve vašich projektech.

- [Jak odstranit autofilter z tabulek Excel pomocí C#](/cells/english/net/excel-autofilter-validation/how-to-remove-autofilter-from-excel-tables-using-c/)
- [Odstranění AutoFilter z Excelu – Kompletní průvodce C#](/cells/english/net/excel-autofilter-validation/remove-autofilter-from-excel-complete-c-guide/)
- [Vymazání UI filtru v Excelu pomocí C# – Tlačítko Odstranit AutoFilter](/cells/english/net/excel-autofilter-validation/clear-filter-ui-in-excel-with-c-remove-autofilter-button/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}