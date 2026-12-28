---
category: general
date: 2026-12-28
description: 使用 C# 與 Aspose.Cells 從 Excel 中移除自動篩選。了解如何刪除自動篩選、關閉自動篩選，以及刪除 Excel 表格篩選，只需簡單幾步。
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- remove autofilter from excel
- how to delete autofilter
- turn off autofilter
- delete excel table filter
language: zh-hant
lastmod: 2026-12-28
og_description: 即時從 Excel 移除自動篩選。按照本指南，使用 Aspose.Cells 刪除自動篩選、關閉自動篩選，並清理 Excel 表格。
og_image_alt: Screenshot showing Excel worksheet after remove autofilter from excel
og_title: 使用 Aspose.Cells 從 Excel 移除自動篩選 – 快速 C# 指南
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
title: 如何使用 Aspose.Cells 從 Excel 中移除自動篩選
url: /zh-hant/net/excel-autofilter-validation/how-to-remove-autofilter-from-excel-with-aspose-cells/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# 如何使用 Aspose.Cells 從 Excel 中移除自動篩選

如果您需要 **從 Excel 中移除自動篩選**，本指南將為您展示一個完整、可直接執行的解決方案。無論您是要清理報表、為匯入做資料準備，或只是想要一個整潔的活頁簿，您都將學會如何刪除自動篩選、關閉自動篩選，以及使用 Aspose.Cells API 刪除 Excel 表格篩選。

本教學涵蓋您所需的一切：必備的 NuGet 套件、逐步的程式碼說明，以及處理如同一工作表上有多個表格等邊緣案例的技巧。完成後，您將擁有一個可重複使用的 C# 方法，能在保留底層表格資料的同時移除 AutoFilter 介面。

## 從 Excel 中移除自動篩選 – 概觀

本節簡要說明問題與高層次的解決方案。您將載入活頁簿、定位目標表格、清除其 AutoFilter，並將檔案儲存回磁碟。相同的模式可套用於任何包含表格層級篩選的活頁簿。

## 前置條件

* .NET 6.0 或更新版本（此程式碼亦相容於 .NET Core 3.1 與 .NET Framework 4.7+）
* Visual Studio 2022 或您偏好的任何 C# IDE
* Aspose.Cells 授權（免費評估版可用於測試）
* 已包含 AutoFilter 的活頁簿（範例檔案 `TableWithAutoFilter.xlsx` 於示例中使用）

## 安裝 Aspose.Cells

將 Aspose.Cells 套件加入您的專案：

```bash
dotnet add package Aspose.Cells
```

或在 Visual Studio 中使用 NuGet 套件管理員 UI。此套件提供操作 Excel 檔案所需的 `Workbook`、`Worksheet` 與 `Table` 類別。

## 步驟 1：載入包含自動篩選表格的活頁簿

```csharp
using Aspose.Cells;

// Provide the full path to the source workbook
string sourcePath = @"C:\Data\TableWithAutoFilter.xlsx";

Workbook workbook = new Workbook(sourcePath);
```

*此步驟的重要性*：載入活頁簿會在記憶體中建立 Excel 檔案的表示，讓您能在不開啟 Excel 本身的情況下檢視與修改其內容。

## 步驟 2：存取包含表格的工作表

```csharp
// Index 0 refers to the first worksheet; adjust if your table is elsewhere
Worksheet worksheet = workbook.Worksheets[0];
```

如果您有多個工作表，可透過名稱定位正確的工作表：

```csharp
Worksheet worksheet = workbook.Worksheets["DataSheet"];
```

## 步驟 3：取得您想要清理的表格（ListObject）

```csharp
// The first ListObject on the sheet is accessed with index 0
Table table = worksheet.ListObjects[0];
```

*提示*：當工作表包含多個表格時，遍歷 `worksheet.ListObjects`，並挑選 `DisplayName` 與目標相符的那一個。

## 步驟 4：在保留表格完整性的同時移除 AutoFilter

```csharp
// Clear any filter criteria applied to the table
if (table.AutoFilter != null)
{
    // Remove all filter columns – this effectively turns off the AutoFilter UI
    table.AutoFilter.FilterColumns.Clear();
}
```

上述程式碼 **關閉了所選表格的自動篩選**，但並未刪除表格本身。所有列仍保持可見，且引用該表格的公式仍可正常運作。

### 如何從多個表格中刪除自動篩選

```csharp
foreach (Table tbl in worksheet.ListObjects)
{
    if (tbl.AutoFilter != null)
    {
        tbl.AutoFilter.FilterColumns.Clear(); // delete autofilter for each table
    }
}
```

此迴圈確保一次遍歷即可處理工作表上每個表格的 **如何刪除自動篩選**。

## 步驟 5：儲存不含 AutoFilter 介面的活頁簿

```csharp
// Choose a new file name to avoid overwriting the original
string outputPath = @"C:\Data\Output_NoAutoFilter.xlsx";
workbook.Save(outputPath);
```

儲存後，於 Excel 開啟 `Output_NoAutoFilter.xlsx` 會看到表格不再有任何篩選下拉選單——正是您在 **從 Excel 中移除自動篩選** 時所期待的結果。

## 完整、可執行範例

以下為將所有步驟整合的完整程式。將其複製到主控台應用程式中並執行。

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

**預期輸出**  
執行程式時，主控台會印出：

```
AutoFilter removed. Saved file: C:\Data\Output_NoAutoFilter.xlsx
```

開啟產生的 Excel 檔案會看到表格沒有任何篩選箭頭，證實 **刪除 Excel 表格篩選** 操作已成功。

## 常見問題與

## 接下來該學什麼？

以下教學涵蓋與本指南密切相關的主題，並在此基礎上延伸技術。每個資源皆提供完整可執行的程式碼範例與逐步說明，協助您精通更多 API 功能，並在自己的專案中探索替代實作方式。

- [如何使用 C# 從 Excel 表格中移除自動篩選](/cells/english/net/excel-autofilter-validation/how-to-remove-autofilter-from-excel-tables-using-c/)
- [從 Excel 中移除 AutoFilter – 完整 C# 指南](/cells/english/net/excel-autofilter-validation/remove-autofilter-from-excel-complete-c-guide/)
- [使用 C# 清除 Excel 篩選介面 – 移除 AutoFilter 按鈕](/cells/english/net/excel-autofilter-validation/clear-filter-ui-in-excel-with-c-remove-autofilter-button/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}