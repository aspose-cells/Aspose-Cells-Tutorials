---
category: general
date: 2026-12-28
description: 在 C# 中建立 Excel 活頁簿，並在寫入自訂中繼資料時命名工作表。請依照此逐步指南產生 XLSB 檔案。
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create excel workbook
- set worksheet name
- name excel worksheet
- create worksheet with name
- write custom metadata
language: zh-hant
lastmod: 2026-12-28
og_description: 在 C# 中建立 Excel 活頁簿，並在寫入自訂中繼資料的同時命名工作表。本教學示範完整且可執行的解決方案。
og_image_alt: Create excel workbook illustration showing a saved XLSB file with custom
  metadata
og_title: 在 C# 中建立 Excel 工作簿並設定工作表名稱 – 完整指南
schemas:
- author: Aspose
  dateModified: '2026-12-28'
  description: Create excel workbook in C# and name excel worksheet while writing
    custom metadata. Follow this step‑by‑step guide to generate an XLSB file.
  headline: Create excel workbook and set worksheet name in C#
  type: TechArticle
- description: Create excel workbook in C# and name excel worksheet while writing
    custom metadata. Follow this step‑by‑step guide to generate an XLSB file.
  name: Create excel workbook and set worksheet name in C#
  steps:
  - name: Expected result
    text: '* A file named `output.xlsb` appears in the specified directory. * Opening
      the file in Excel shows a single sheet titled **DataSheet**. * In **File → Info
      → Properties → Advanced Properties → Custom**, you’ll find the two custom properties
      (`ReportId` = 12345, `GeneratedBy` = MyApp).'
  - name: Adding multiple worksheets with specific names
    text: 'If your report needs several sheets, repeat the `Add` method:'
  - name: Handling existing files
    text: Attempting to overwrite a file that is open in Excel throws an `IOException`.
      Wrap the `Save` call in a `try/catch` block and either close the file or choose
      a new name.
  - name: Setting worksheet‑level data
    text: 'To populate cells, use the `Cells` collection of a worksheet:'
  - name: Setting workbook‑level custom properties
    text: If you need metadata that applies to the whole workbook (as shown in Step
      3), keep using `workbook.CustomDocumentProperties`. There is no separate worksheet‑level
      custom‑property collection in Aspose.Cells.
  type: HowTo
tags:
- C#
- Aspose.Cells
- Excel automation
title: 在 C# 中建立 Excel 工作簿並設定工作表名稱
url: /zh-hant/net/excel-workbook/create-excel-workbook-and-set-worksheet-name-in-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# 在 C# 中建立 excel 工作簿並設定工作表名稱

如果您需要以程式方式 **建立 excel 工作簿**，本指南將完整說明。您將學會設定工作表名稱、加入自訂中繼資料，並將檔案儲存為二進位 XLSB 工作簿——只需幾個簡潔步驟。

處理 Excel 檔案是報表、資料匯出或自動化文件產生的常見需求。本教學涵蓋您所需的一切，從專案設定到最終儲存的檔案，並使用 Aspose.Cells 函式庫，因為它能在不需要主機安裝 Microsoft Office 的情況下處理 XLSB 格式。

## 前置條件

* .NET 6.0 SDK 或更新版本（此程式碼亦可在 .NET Framework 4.6+ 上執行）。  
* 開發環境，例如 Visual Studio 2022 或 VS Code。  
* **Aspose.Cells for .NET** NuGet 套件 (`Install-Package Aspose.Cells`)。  
* 對您將指定的輸出目錄具有寫入權限。

不需要額外的設定；此函式庫已內建處理 XLSB 所需的所有編解碼器。

## 步驟 1：使用 Aspose.Cells 建立 excel 工作簿

第一個操作是實例化一個 **Workbook** 物件。此物件代表整個 Excel 檔案，並讓您存取其工作表集合。

```csharp
using System;
using Aspose.Cells;

namespace ExcelDemo
{
    class Program
    {
        static void Main()
        {
            // Step 1: Create a new workbook instance
            Workbook workbook = new Workbook();

            // The workbook automatically contains one default worksheet at index 0
            Worksheet sheet = workbook.Worksheets[0];
```

以此方式建立工作簿可確保檔案 **在記憶體中**，並在寫入磁碟前可進一步修改。

## 步驟 2：設定工作表名稱（set worksheet name）

現在您已取得工作表參考，便可 **set worksheet name**。為工作表命名有助於使用者日後開啟檔案時提升可讀性。

```csharp
            // Step 2: Rename the default worksheet
            sheet.Name = "DataSheet";

            // Alternative: create a new worksheet with a specific name
            // Worksheet newSheet = workbook.Worksheets.Add("Summary");
```

`Name` 屬性是 **name excel worksheet** 最直接的方式。若日後需要 **create worksheet with name**，請如註解所示使用 `Add(string)` 之重載。

## 步驟 3：寫入自訂中繼資料（write custom metadata）

Excel 工作簿可以儲存稱為 *custom document properties* 的任意鍵值對。這些屬性可用於追蹤報表 ID、作者資訊或其他業務相關資訊。

```csharp
            // Step 3: Add custom document properties to the workbook
            workbook.CustomDocumentProperties.Add("ReportId", 12345);
            workbook.CustomDocumentProperties.Add("GeneratedBy", "MyApp");
```

`CustomDocumentProperties` 集合的行為類似字典。每個條目會儲存在 XLSX/XLSB 檔案內，並可被其他工具或稍後執行的應用程式讀取。

## 步驟 4：以二進位 XLSB 格式儲存工作簿

最後，使用 `Save` 方法將工作簿寫入磁碟。`SaveFormat.Xlsb` 列舉會指示 Aspose.Cells 產生二進位 XLSB 檔案，其大小較標準的 XLSX 更為緊湊。

```csharp
            // Step 4: Save the workbook as an XLSB file
            string outputPath = @"YOUR_DIRECTORY\output.xlsb";
            workbook.Save(outputPath, SaveFormat.Xlsb);

            Console.WriteLine($"Workbook saved successfully to {outputPath}");
        }
    }
}
```

執行程式後，您會在主控台看到訊息，確認新建立檔案的位置。

### 預期結果

* 在指定目錄中會出現名為 `output.xlsb` 的檔案。  
* 在 Excel 中開啟該檔案會顯示一個名為 **DataSheet** 的單一工作表。  
* 在 **File → Info → Properties → Advanced Properties → Custom** 中，您會看到兩個自訂屬性（`ReportId` = 12345，`GeneratedBy` = MyApp）。

![建立 excel 工作簿示意圖](image.png){.align-center alt="建立 excel 工作簿示意圖，顯示已儲存的含自訂中繼資料的 XLSB 檔案"}

## 常見變體與邊緣情況

### 新增多個具特定名稱的工作表

如果您的報表需要多個工作表，請重複使用 `Add` 方法：

```csharp
Worksheet summary = workbook.Worksheets.Add("Summary");
Worksheet details = workbook.Worksheets.Add("Details");
```

### 處理已存在的檔案

若嘗試覆寫正在 Excel 中開啟的檔案，會拋出 `IOException`。請將 `Save` 呼叫包在 `try/catch` 區塊中，並關閉檔案或改用新名稱。

```csharp
try
{
    workbook.Save(outputPath, SaveFormat.Xlsb);
}
catch (IOException ex)
{
    Console.WriteLine("File is in use. Choose a different name or close the file.");
}
```

### 設定工作表層級資料

若要填入儲存格，請使用工作表的 `Cells` 集合：

```csharp
sheet.Cells["A1"].PutValue("Hello, world!");
sheet.Cells["B2"].PutValue(2024);
```

### 設定工作簿層級自訂屬性

若您需要適用於整個工作簿的中繼資料（如步驟 3 所示），請持續使用 `workbook.CustomDocumentProperties`。Aspose.Cells 中沒有獨立的工作表層級自訂屬性集合。

## 專業提示

* **Performance tip:** 建立大型工作簿時，請在填入所有資料之前停用自動計算 (`workbook.Settings.CalculateFormula = false`)。  
* **Memory tip:** 對於非常大的 XLSB 檔案，建議使用串流 API (`Workbook.CreateStream`) 以避免將整個檔案載入記憶體。  
* **Compatibility tip:** XLSB 受 Excel 2007 及之後版本支援。若需相容舊版，請改用 `SaveFormat.Xlsx`。

## 結論

現在您已了解如何使用 Aspose.Cells 在 C# 中 **create excel workbook**、**set worksheet name** 與 **write custom metadata**。完整的解決方案示範了一個簡潔且可重用的模式，您可以將其擴充至多工作表報表、更多中繼資料，或其他輸出格式（如 XLSX 或 CSV）。

接下來，您可以探索：

* **populate cells with data** (`sheet.Cells["A1"].PutValue("Hello")`);
* **apply styling** (`Style style = workbook.CreateStyle(); style.Font.Color = System.Drawing.Color.Blue;`);
* **export to PDF** (`workbook.Save("report.pdf", SaveFormat.Pdf)`).

這些主題直接建立在此處介紹的概念之上，將協助您為任何 .NET 應用程式打造穩健、自动化的 Excel 解決方案。祝開發愉快！

## 接下來該學什麼？

以下教學涵蓋與本指南緊密相關的主題，並以此為基礎。每個資源皆提供完整可執行的程式碼範例與逐步說明，協助您精通更多 API 功能，並在專案中探索其他實作方式。

- [建立 Excel 工作簿 – 新增自訂屬性並儲存為 XLSB](/cells/english/net/document-properties/create-excel-workbook-add-custom-properties-and-save-as-xlsb/)
- [建立 Excel 工作簿並寫入資料（C#） – 完整步驟指南](/cells/english/net/excel-workbook/create-excel-workbook-and-write-data-in-c-full-step-by-step/)
- [建立 excel 工作簿並在工作表加入日期（C#）](/cells/english/net/excel-workbook/create-excel-workbook-and-add-date-to-worksheet-in-c/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}