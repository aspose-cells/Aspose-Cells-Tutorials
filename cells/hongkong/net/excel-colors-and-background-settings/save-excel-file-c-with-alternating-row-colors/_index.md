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
language: zh-hant
lastmod: 2026-12-20
og_description: 在 C# 中儲存 Excel 檔案並即時加入交錯列顏色。學習匯入 DataTable、設定列樣式，並產生已樣式化的活頁簿。
og_image_alt: C# console app saving an Excel workbook with alternating row colors
og_title: 儲存 Excel 檔案 C# – 交錯列顏色快速指南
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
title: 使用 C# 儲存 Excel 檔案並套用交錯列顏色
url: /zh-hant/net/excel-colors-and-background-settings/save-excel-file-c-with-alternating-row-colors/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# 儲存 Excel 檔案（C#）並套用交錯列顏色

如果你需要 **save excel file c#** 並讓列更易於閱讀，本指南將示範如何匯入 `DataTable`、套用交錯背景顏色，並將活頁簿寫入磁碟。你將看到只使用 Aspose.Cells 與核心 .NET API 的完整可執行範例。

將表格資料匯出至 Excel 是報表、分析與使用者下載功能中常見的工作。完成本教學後，你將能夠 **import datatable to excel**、**apply alternating row colors**，以及 **save excel file c#**，只需一次方法呼叫。

## 前置條件

* .NET 6.0 或更新版本已安裝。  
* Aspose.Cells for .NET 授權（免費試用版可用於開發）。  
* `DataTable` 的基本知識。  
* Visual Studio 2022 或任何相容 C# 的 IDE。

## 步驟 1：設定專案並加入 Aspose.Cells

建立一個 Console 專案，並加入 Aspose.Cells NuGet 套件：

```bash
dotnet new console -n ExcelStyler
cd ExcelStyler
dotnet add package Aspose.Cells
```

此套件提供 `Workbook`、`Style` 以及其他相關類型，以便 **save excel file c#** 時使用自訂格式。

## 步驟 2：準備範例 DataTable

為示範，我們建立一個小型的 `DataTable`。實際使用時請改為自己的資料來源。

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

## 步驟 3：建立活頁簿並定義列樣式

**how to set row background color** 的核心是建立一個在兩種色調之間交替的 `Style[]`。Aspose.Cells 讓你可以為每一列建立全新的 `Style` 物件並自訂其填色。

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

**為什麼這樣做會有效**

* `CreateStyle()` 會回傳一個獨立的樣式，不會影響其他儲存格。  
* 同時設定 `ForegroundColor` 與 `Pattern = BackgroundType.Solid` 即可填滿儲存格背景。  
* 取模運算 (`i % 2`) 產生交錯效果，符合 **apply alternating row colors** 的需求。

## 步驟 4：使用樣式陣列匯入 DataTable

現在將資料匯入第一個工作表，同時套用事先建立好的樣式陣列。接受 `Style[]` 的 `ImportDataTable` 重載會將每個樣式套用至對應的列。

```csharp
// Import the DataTable into the first worksheet, applying the style array
Worksheet sheet = workbook.Worksheets[0];
sheet.Cells.ImportDataTable(dataTable, true, "A1", rowStyles);
```

要點：

* `true` 告訴 Aspose.Cells 寫入欄位標題。  
* `"A1"` 標示資料開始的左上儲存格。  
* 提供 `rowStyles` 可確保每一列匯入時都得到正確的背景顏色。

## 步驟 5：將已套樣式的活頁簿儲存至磁碟

最後將活頁簿寫入磁碟。此步驟完成 **save excel file c#** 的目標。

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

當你開啟 `StyledReport.xlsx` 時，會看到標題列使用預設樣式，而每筆資料列則交替以 LightYellow 與 LightCyan 顏色呈現。

## 完整可執行範例

複製、貼上並執行以下獨立程式：



## 接下來該學什麼？

以下教學涵蓋與本指南緊密相關的主題，並以此為基礎延伸。每篇資源皆提供完整可執行的程式碼範例與逐步說明，協助你精通更多 API 功能，並在自己的專案中探索其他實作方式。

- [在 Excel 中使用 C# 套用交錯列顏色 – 完整指南](/cells/english/net/excel-colors-and-background-settings/apply-alternating-row-colors-in-excel-with-c-complete-guide/)
- [在 Excel 中加入背景顏色 – C# 交錯列樣式](/cells/english/net/excel-colors-and-background-settings/add-background-color-excel-alternating-row-styles-in-c/)
- [如何在 Excel 中使用 C# 加入交錯欄位顏色](/cells/english/net/excel-colors-and-background-settings/how-to-add-alternating-column-colors-in-excel-using-c/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}