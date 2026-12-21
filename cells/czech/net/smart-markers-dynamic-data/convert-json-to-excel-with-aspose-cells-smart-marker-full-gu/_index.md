---
category: document-processing
date: 2026-12-20
description: Převeďte JSON do Excelu pomocí Aspose.Cells Smart Marker a exportujte
  list do TXT, čímž během několika minut vytvoříte výsledný textový soubor.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- convert JSON to Excel
- aspose cells smart marker
- export worksheet to txt
- generate txt from excel
- export result text file
language: cs
lastmod: 2026-12-20
og_description: Convert JSON to Excel using Aspose.Cells Smart Marker. Learn how to
  export the worksheet to TXT and generate a result text file quickly.
og_image_alt: Illustration of JSON data flowing into an Excel sheet and being saved
  as a TXT file
og_title: Převést JSON do Excelu pomocí Aspose.Cells Smart Marker – krok za krokem
schemas:
- author: Aspose
  dateModified: '2026-12-20'
  description: Convert JSON to Excel using Aspose.Cells Smart Marker and export the
    worksheet to TXT, creating a result text file in minutes.
  headline: Convert JSON to Excel with Aspose.Cells Smart Marker – full guide
  type: TechArticle
- description: Convert JSON to Excel using Aspose.Cells Smart Marker and export the
    worksheet to TXT, creating a result text file in minutes.
  name: Convert JSON to Excel with Aspose.Cells Smart Marker – full guide
  steps:
  - name: '**Define the JSON source** – a simple array of objects.'
    text: '**Define the JSON source** – a simple array of objects.'
  - name: '**Create a workbook and add a Smart Marker** that expects a single value
      (the whole JSON array).'
    text: '**Create a workbook and add a Smart Marker** that expects a single value
      (the whole JSON array).'
  - name: '**Configure Smart Marker options** so the array is treated as one entity
      (`ArrayAsSingle = true`).'
    text: '**Configure Smart Marker options** so the array is treated as one entity
      (`ArrayAsSingle = true`).'
  - name: '**Process the Smart Marker** and **export the worksheet to TXT** using
      `ExportDataTable` and `File.WriteAllText`.'
    text: '**Process the Smart Marker** and **export the worksheet to TXT** using
      `ExportDataTable` and `File.WriteAllText`.'
  - name: '**Verify** that the generated text file contains the expected output.'
    text: '**Verify** that the generated text file contains the expected output.'
  type: HowTo
tags:
- Aspose.Cells
- JSON
- Excel automation
- Text export
title: Převod JSON do Excelu pomocí Aspose.Cells Smart Marker – kompletní průvodce
url: /cs/net/smart-markers-dynamic-data/convert-json-to-excel-with-aspose-cells-smart-marker-full-gu/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Převod JSON do Excelu pomocí Aspose.Cells Smart Marker – kompletní průvodce

Pokud potřebujete **převést JSON do Excelu**, tento tutoriál vám ukáže stručný způsob, jak to provést pomocí Aspose.Cells Smart Marker. Také se naučíte, jak **exportovat list do TXT** a **vytvořit výsledný textový soubor** aniž byste opustili svůj .NET projekt.

Práce s JSON daty v tabulkových kalkulacích je běžná potřeba – ať už vytváříte dashboard pro reportování, importujete výsledky API, nebo připravujete data pro následnou analytiku. Aspose.Cells Smart Marker vám umožní mapovat struktury JSON přímo do buněk Excelu a stejná API může zapsat finální list do prostého textového souboru. Na konci tohoto průvodce budete mít spustitelný program, který:

* Načte JSON pole,
* Vloží Smart Marker, který zachází s celým polem jako s jednou hodnotou,
* Zpracuje Smart Marker a
* Exportuje výsledný textový soubor na vámi zvolené místo.

## Prerequisites

| Požadavek | Důvod |
|-------------|--------|
| .NET 6.0 nebo novější | Aspose.Cells for .NET podporuje .NET 6+ a poskytuje třídu `SmartMarkerOptions`. |
| Balíček Aspose.Cells pro .NET NuGet | Knihovna obsahuje funkce `Workbook`, `Worksheet` a Smart Marker. |
| Základní znalost C# | Kód používá standardní konstrukty C# (`string`, inicializace objektu). |
| IDE (Visual Studio, Rider nebo VS Code) | Pro kompilaci a spuštění příkladu. |

Install the package via the .NET CLI:

```bash
dotnet add package Aspose.Cells
```

## Přehled řešení

1. **Definujte JSON zdroj** – jednoduché pole objektů.  
2. **Vytvořte sešit a přidejte Smart Marker**, který očekává jednu hodnotu (celé JSON pole).  
3. **Nakonfigurujte možnosti Smart Marker**, aby bylo pole považováno za jednu entitu (`ArrayAsSingle = true`).  
4. **Zpracujte Smart Marker** a **exportujte list do TXT** pomocí `ExportDataTable` a `File.WriteAllText`.  
5. **Ověřte**, že vygenerovaný textový soubor obsahuje očekávaný výstup.

Pod každým krokem uvidíte přesný kód a stručné vysvětlení **proč** je krok důležitý.

## Krok 1: Definujte JSON zdroj, který bude použit Smart Markerem

```csharp
// Step 1: Define the JSON source that will be used by the Smart Marker
string jsonString = "[{\"Name\":\"Alice\"},{\"Name\":\"Bob\"}]";
```

*Proč je to důležité*:  
Smart Marker načítá JSON řetězec za běhu. Pokud JSON uchováte v proměnné typu `string`, můžete ji později nahradit načtením ze souboru (`File.ReadAllText`) nebo HTTP odpovědí, aniž byste měnili zbytek kódu.

## Krok 2: Vytvořte nový sešit a získejte první list

```csharp
// Step 2: Create a new workbook and get the first worksheet
Workbook workbook = new Workbook();                     // an empty Excel file in memory
Worksheet worksheet = workbook.Worksheets[0];           // the default first sheet
```

*Proč je to důležité*:  
`Workbook` představuje soubor Excel. Přístup k `Worksheets[0]` vám poskytne odkaz na první list, kam bude umístěn Smart Marker.

## Krok 3: Vložte Smart Marker, který očekává jednu hodnotu (celé JSON pole)

```csharp
// Step 3: Insert a Smart Marker that expects a single value (the whole JSON array)
worksheet.Cells["A1"].PutValue("&=SmartMarker:JsonArray");
```

*Proč je to důležité*:  
Marker `&=SmartMarker:JsonArray` říká Aspose.Cells, aby nahradil buňku hodnotou proměnné `JsonArray` (JSON řetězec ze kroku 1). Protože nastavíme `ArrayAsSingle = true`, celé pole je vloženo jako jednorázová hodnota buňky místo rozšíření do řádků.

## Krok 4: Nakonfigurujte možnosti Smart Marker tak, aby celé pole bylo považováno za jednu hodnotu

```csharp
// Step 4: Configure Smart Marker options to treat the entire array as one value
SmartMarkerOptions smartMarkerOptions = new SmartMarkerOptions
{
    ArrayAsSingle = true   // The whole JSON array is processed as a single entity
};
```

*Proč je to důležité*:  
`ArrayAsSingle` je klíčové nastavení pro **převod JSON do Excelu**, když chcete, aby se surový JSON text objevil v buňce. Bez něj by Aspose.Cells se pokusil mapovat každý prvek pole do samostatných řádků, což pro jednoduchý export nepotřebujeme.

## Krok 5: Zpracujte Smart Marker a exportujte list do TXT souboru

```csharp
// Step 5: Process the Smart Marker and export the worksheet to a TXT file
workbook.CalculateFormula(smartMarkerOptions); // runs the Smart Marker engine

// Export the used range of the worksheet to a DataTable
DataTable dt = worksheet.ExportDataTable(0, 0, true);

// Write the DataTable content to a plain‑text file (tab‑delimited by default)
string outputPath = Path.Combine(Environment.CurrentDirectory, "Result.txt");
File.WriteAllText(outputPath, ConvertDataTableToText(dt));

Console.WriteLine($"Result text file created at: {outputPath}");
```
```csharp
// Helper method that converts a DataTable to a tab‑delimited string
static string ConvertDataTableToText(DataTable table)
{
    var lines = new List<string>();

    // Optional: include column headers
    lines.Add(string.Join("\t", table.Columns.Cast<DataColumn>()
                                          .Select(col => col.ColumnName)));

    foreach (DataRow row in table.Rows)
    {
        lines.Add(string.Join("\t", row.ItemArray));
    }

    return string.Join(Environment.NewLine, lines);
}
```

*Proč je to důležité*:  

* `Workbook.CalculateFormula` spustí engine Smart Marker s nastaveními, která jsme definovali.  
* `Worksheet.ExportDataTable` extrahuje použitý rozsah do `DataTable`.  
* `File.WriteAllText` zapíše tato data do `Result.txt`, čímž splňuje požadavek na **export výsledného textového souboru**.  
* Pomocná metoda formátuje tabulku jako textový soubor oddělený tabulátory, což je výchozí rozvržení při exportu do TXT.

### Očekávaný výstup

Po spuštění programu otevřete `Result.txt`. Měli byste vidět jediný řádek, který obsahuje JSON pole:

```
[{"Name":"Alice"},{"Name":"Bob"}]
```

Pokud také uložíte sešit (`workbook.Save("Output.xlsx")`), uvidíte stejný JSON řetězec v buňce **A1**.

## Kompletní, spustitelný příklad

```csharp
using System;
using System.Collections.Generic;
using System.Data;
using System.IO;
using Aspose.Cells;

class JsonToExcelDemo
{
    static void Main()
    {
        // 1. JSON source
        string jsonString = "[{\"Name\":\"Alice\"},{\"Name\":\"Bob\"}]";

        // 2. Create workbook and worksheet
        Workbook workbook = new Workbook();
        Worksheet worksheet = workbook.Worksheets[0];

        // 3. Insert Smart Marker that expects the whole JSON array
        worksheet.Cells["A1"].PutValue("&=SmartMarker:JsonArray");

        // 4. Configure Smart Marker to treat the array as a single value
        SmartMarkerOptions options = new SmartMarkerOptions
        {
            ArrayAsSingle = true
        };

        // 5. Process Smart Marker
        workbook.CalculateFormula(options);

        // 6. Export worksheet content to a TXT file
        DataTable dt = worksheet.ExportDataTable(0, 0, true);
        string txtPath = Path.Combine(Environment.CurrentDirectory, "Result.txt");
        File.WriteAllText(txtPath, ConvertDataTableToText(dt));

        Console.WriteLine($"JSON has been converted to Excel and exported to: {txtPath}");
    }

    // Helper: convert DataTable to tab‑delimited text
    static string ConvertDataTableToText(DataTable table)
    {
        var lines = new List<string>();
        lines.Add(string.Join("\t", table.Columns.Cast<DataColumn>()
                                                .Select(col => col.ColumnName)));
        foreach (DataRow row in table.Rows)
        {
            lines.Add(string.Join("\t", row.ItemArray));
        }
        return string.Join(Environment.NewLine, lines);
    }
}
```

Zkopírujte kód do nového konzolového projektu, obnovte NuGet balíček Aspose.Cells a spusťte. Program **převede JSON do Excelu**, umístí JSON řetězec do buňky **A1** a **vygeneruje TXT z Excelu** pojmenovaný `Result.txt`.

## Běžné varianty a okrajové případy

| Scénář | Úprava |
|----------|------------|
| **Velké JSON zatížení** (megabajty) | Zvyšte `Workbook.Settings.MaxRows`, pokud potřebujete rozšířit řádky, nebo zapište JSON přímo do textového souboru bez zapojení Excelu. |
| **Vnořené objekty** (např. `[{ "User": {"Name":"Alice"}}]`) | Použijte konkrétnější Smart Marker jako `&=SmartMarker:User.Name` a nastavte `ArrayAsSingle = false`, aby se řádky rozšířily. |
| **Potřeba záhlaví sloupců** | Zapište řádek záhlaví před marker (`worksheet.Cells["A1"].PutValue("UserData");`) a začněte marker na `A2`. |
| **Export do CSV místo TXT** | Nahraďte pomocnou metodu voláním `workbook.Save("Result.csv", SaveFormat.CSV);`. |
| **Více JSON polí** | Definujte další markery (`&=SmartMarker:AnotherArray`) a zpracujte je s oddělenými `SmartMarkerOptions`, pokud vyžadují odlišné zacházení. |

### Pro tip

Když **exportujete list do TXT**, výchozí oddělovač je znak tabulátoru. Pokud potřebujete soubor s čárkou jako oddělovačem, upravte pomocnou metodu tak, aby používala `,` jako oddělovač:

```csharp
lines.Add(string.Join(",", row.ItemArray));
```

## Závěr

Nyní máte kompletní, připravený vzor pro **převod JSON do Excelu** pomocí Aspose.Cells Smart Marker a víte, jak **exportovat list do TXT** a **vytvořit výsledný textový soubor**. Tento přístup udržuje váš kód stručný, vyhýbá se ručnímu parsování a funguje s libovolným JSON, který lze představit jako řetězec.

Další kroky, které můžete zvážit:

* **Aspose.Cells Smart Marker** pokročilé funkce jako iterace přes kolekce,
* Zápis Excel souboru do jiných formátů (`XLSX`, `CSV`) pro širší kompatibilitu,
* Použití vygenerovaného **výsledného textového souboru** jako mezikroku pro datové pipeline, které konzumují prostý text.

Neváhejte experimentovat s různými JSON strukturami, přidávat stylování do Excel listu nebo řetězit více Smart Markerů dohromady. Šťastné programování!

## Co byste se měli naučit dál?

Následující tutoriály pokrývají úzce související témata, která staví na technikách předvedených v tomto průvodci. Každý zdroj obsahuje kompletní funkční ukázky kódu s podrobnými vysvětleními, které vám pomohou zvládnout další funkce API a prozkoumat alternativní přístupy k implementaci ve vašich projektech.

- [Vytvořit Excel z JSON dat pomocí Aspose.Cells Smart Marker v .NET](/cells/english/net/smart-markers-dynamic-data/how-to-create-excel-from-json-data-with-aspose-cells-and-sma/)
- [Jak převést JSON do Excelu a naplnit Excel z JSON pomocí Aspose.Cells](/cells/english/java/excel-import-export/how-to-convert-json-to-excel-and-populate-excel-from-json-us/)
- [Jak exportovat txt z Excelu pomocí Java a Aspose.Cells](/cells/english/java/excel-import-export/how-to-export-txt-from-excel-using-java-and-aspose-cells/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}