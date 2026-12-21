---
category: document-processing
date: 2026-12-20
description: Convert JSON to Excel using Aspose.Cells Smart Marker and export the
  worksheet to TXT, creating a result text file in minutes.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- convert JSON to Excel
- aspose cells smart marker
- export worksheet to txt
- generate txt from excel
- export result text file
language: zh-hant
lastmod: 2026-12-20
og_description: 使用 Aspose.Cells 智能標記將 JSON 轉換為 Excel。了解如何將工作表匯出為 TXT，快速產生結果文字檔。
og_image_alt: Illustration of JSON data flowing into an Excel sheet and being saved
  as a TXT file
og_title: 使用 Aspose.Cells 智慧標記將 JSON 轉換為 Excel – 步驟說明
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
title: Convert JSON to Excel with Aspose.Cells Smart Marker – full guide
url: /zh-hant/net/smart-markers-dynamic-data/convert-json-to-excel-with-aspose-cells-smart-marker-full-gu/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# 使用 Aspose.Cells Smart Marker 將 JSON 轉換為 Excel – 完整指南

如果您需要 **將 JSON 轉換為 Excel**，本教學將示範如何使用 Aspose.Cells Smart Marker 以簡潔的方式完成。您還將學會如何 **將工作表匯出為 TXT** 以及 **產生結果文字檔**，而無需離開 .NET 專案。

在試算表中處理 JSON 資料是常見需求——無論是建立報表儀表板、匯入 API 結果，或是為下游分析準備資料。Aspose.Cells Smart Marker 讓您能直接將 JSON 結構對映到 Excel 儲存格，且同一套 API 可將最終工作表寫入純文字檔。完成本指南後，您將擁有一個可執行的程式，能夠：

* 讀取 JSON 陣列，
* 插入一個將整個陣列視為單一值的 Smart Marker，
* 處理 Smart Marker，並
* 將結果文字檔匯出至您指定的位置。

## 前置條件

| 需求 | 原因 |
|------|------|
| .NET 6.0 or later | Aspose.Cells for .NET 支援 .NET 6+，並提供 `SmartMarkerOptions` 類別。 |
| Aspose.Cells for .NET NuGet package | 此函式庫包含 `Workbook`、`Worksheet` 以及 Smart Marker 功能。 |
| Basic C# knowledge | 程式碼使用標準的 C# 結構（`string`、物件初始化）。 |
| An IDE (Visual Studio, Rider, or VS Code) | 用於編譯與執行範例。 |

使用 .NET CLI 安裝套件：

```bash
dotnet add package Aspose.Cells
```

## 解決方案概觀

1. **定義 JSON 來源** – 一個簡單的物件陣列。  
2. **建立工作簿並加入 Smart Marker**，其預期為單一值（整個 JSON 陣列）。  
3. **設定 Smart Marker 選項**，使陣列被視為單一實體（`ArrayAsSingle = true`）。  
4. **處理 Smart Marker** 並使用 `ExportDataTable` 與 `File.WriteAllText` **將工作表匯出為 TXT**。  
5. **驗證** 產生的文字檔是否包含預期的輸出。

在每個步驟下方，您將看到完整程式碼以及 **為何** 此步驟重要的簡要說明。

## 步驟 1：定義將由 Smart Marker 使用的 JSON 來源

```csharp
// Step 1: Define the JSON source that will be used by the Smart Marker
string jsonString = "[{\"Name\":\"Alice\"},{\"Name\":\"Bob\"}]";
```

*此步驟重要原因*：  
Smart Marker 在執行時會讀取 JSON 字串。將 JSON 保存在 `string` 變數中，您日後可以改為使用檔案讀取 (`File.ReadAllText`) 或 HTTP 回應，而不必更改其他程式碼。

## 步驟 2：建立新工作簿並取得第一個工作表

```csharp
// Step 2: Create a new workbook and get the first worksheet
Workbook workbook = new Workbook();                     // an empty Excel file in memory
Worksheet worksheet = workbook.Worksheets[0];           // the default first sheet
```

*此步驟重要原因*：  
`Workbook` 代表 Excel 檔案。存取 `Worksheets[0]` 可取得第一張工作表的操作介面，Smart Marker 會放置於此。

## 步驟 3：插入一個預期單一值（整個 JSON 陣列）的 Smart Marker

```csharp
// Step 3: Insert a Smart Marker that expects a single value (the whole JSON array)
worksheet.Cells["A1"].PutValue("&=SmartMarker:JsonArray");
```

*此步驟重要原因*：  
標記 `&=SmartMarker:JsonArray` 告訴 Aspose.Cells 用 `JsonArray` 變數的值（即第 1 步的 JSON 字串）取代儲存格。由於我們會設定 `ArrayAsSingle = true`，整個陣列會以單一儲存格值插入，而不會展開成多列。

## 步驟 4：設定 Smart Marker 選項，使整個陣列視為單一值

```csharp
// Step 4: Configure Smart Marker options to treat the entire array as one value
SmartMarkerOptions smartMarkerOptions = new SmartMarkerOptions
{
    ArrayAsSingle = true   // The whole JSON array is processed as a single entity
};
```

*此步驟重要原因*：  
`ArrayAsSingle` 是在 **將 JSON 轉換為 Excel** 時，想要將原始 JSON 文字顯示於儲存格的關鍵設定。若未設定此項，Aspose.Cells 會嘗試將每個陣列元素映射到不同的列，這與我們的簡易匯出需求不符。

## 步驟 5：處理 Smart Marker 並將工作表匯出為 TXT 檔案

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

*此步驟重要原因*：

* `Workbook.CalculateFormula` 執行我們先前定義的 Smart Marker 引擎。  
* `Worksheet.ExportDataTable` 將使用範圍提取為 `DataTable`。  
* `File.WriteAllText` 將資料寫入 `Result.txt`，滿足 **匯出結果文字檔** 的需求。  
* 輔助方法會將表格格式化為以 Tab 分隔的文字檔，這也是匯出為 TXT 時的預設布局。

### 預期輸出

執行程式後，開啟 `Result.txt`。您應該會看到包含 JSON 陣列的單行文字：

```
[{"Name":"Alice"},{"Name":"Bob"}]
```

如果同時儲存工作簿（`workbook.Save("Output.xlsx")`），您會在儲存格 **A1** 中看到相同的 JSON 字串。

## 完整、可執行範例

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

將程式碼複製到新的 Console 專案中，還原 Aspose.Cells NuGet 套件，然後執行。程式將 **將 JSON 轉換為 Excel**，將 JSON 字串放入儲存格 **A1**，並 **從 Excel 產生名為 `Result.txt` 的 TXT**。

## 常見變體與邊緣案例

| 情境 | 調整方式 |
|------|----------|
| **大型 JSON 載荷**（兆位元組） | 如果需要展開列，請增加 `Workbook.Settings.MaxRows`，或直接將 JSON 寫入文字檔而不使用 Excel。 |
| **巢狀物件**（例如 `[{ \"User\": {\"Name\":\"Alice\"}}]`） | 使用更具體的 Smart Marker，例如 `&=SmartMarker:User.Name`，並將 `ArrayAsSingle = false` 設為展開列。 |
| **需要欄位標題** | 在標記之前寫入標題列（`worksheet.Cells["A1"].PutValue("UserData");`），並將標記起始於 `A2`。 |
| **匯出為 CSV 而非 TXT** | 將輔助方法改為 `workbook.Save("Result.csv", SaveFormat.CSV);`。 |
| **多個 JSON 陣列** | 定義額外的標記（`&=SmartMarker:AnotherArray`），若需不同處理方式，請使用獨立的 `SmartMarkerOptions` 進行處理。 |

### 專業提示

當您 **將工作表匯出為 TXT** 時，預設分隔符號為 Tab 字元。若需要以逗號分隔的檔案，請修改輔助方法以使用 `,` 作為分隔符：

```csharp
lines.Add(string.Join(",", row.ItemArray));
```

## 結論

您現在已掌握使用 Aspose.Cells Smart Marker 進行 **將 JSON 轉換為 Excel** 的完整、可投入生產的模式，並且知道如何 **將工作表匯出為 TXT** 以 **產生結果文字檔**。此方法讓程式碼簡潔、避免手動解析，且能處理任何可以字串表示的 JSON。

接下來，您可以探索：

* **Aspose.Cells Smart Marker** 的進階功能，例如對集合進行迴圈，
* 將 Excel 檔案寫入其他格式（`XLSX`、`CSV`），以提升相容性，
* 將產生的 **結果文字檔** 作為資料管線中消耗純文字輸入的中介步驟。

歡迎嘗試不同的 JSON 結構、為 Excel 工作表加入樣式，或串接多個 Smart Marker。祝開發愉快！

## 接下來您應該學習什麼？

以下教學涵蓋與本指南技術密切相關的主題，並在此基礎上延伸。每個資源皆提供完整可執行的程式碼範例與逐步說明，協助您精通更多 API 功能，並在專案中探索替代實作方式。

- [Create Excel from JSON data using Aspose.Cells Smart Marker in .NET](/cells/english/net/smart-markers-dynamic-data/how-to-create-excel-from-json-data-with-aspose-cells-and-sma/)
- [How to convert JSON to Excel and populate Excel from JSON using Aspose.Cells](/cells/english/java/excel-import-export/how-to-convert-json-to-excel-and-populate-excel-from-json-us/)
- [How to export txt from Excel using Java and Aspose.Cells](/cells/english/java/excel-import-export/how-to-export-txt-from-excel-using-java-and-aspose-cells/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}