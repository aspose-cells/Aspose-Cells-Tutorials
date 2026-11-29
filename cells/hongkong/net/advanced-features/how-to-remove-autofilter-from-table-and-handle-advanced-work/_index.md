---
category: general
date: 2026-11-28
description: 學習如何從表格中移除自動篩選、將範圍複製到工作簿、將圖表匯出至 PowerPoint，並將工作簿另存為 pptx，並提供完整程式碼範例。
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- remove autofilter from table
- copy range to workbook
- export charts to powerpoint
- save workbook as pptx
language: zh-hant
lastmod: 2026-11-28
og_description: 從表格中移除自動篩選，將範圍複製到工作簿，將圖表匯出至 PowerPoint，並以清晰可執行的 C# 程式碼將工作簿另存為 pptx。
og_image_alt: Code editor showing removal of autofilter from table in a C# Aspose.Cells
  project
og_title: 在 C# 中從表格與主工作簿匯出中移除自動篩選
schemas:
- author: Aspose
  dateModified: '2026-11-28'
  description: Learn how to remove autofilter from table, copy range to workbook,
    export charts to Powerpoint, and save workbook as pptx with full code examples.
  headline: How to remove autofilter from table and handle advanced workbook tasks
    in C#
  type: TechArticle
tags:
- Aspose.Cells
- C#
- Excel automation
title: 如何從表格中移除自動篩選，並在 C# 中處理進階工作簿任務
url: /zh-hant/net/advanced-features/how-to-remove-autofilter-from-table-and-handle-advanced-work/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# 如何從表格中移除自動篩選並處理進階工作簿任務（C#）

如果您需要在 Excel 檔案中 **remove autofilter from table**，本指南將示範使用 Aspose.Cells for .NET 的完整步驟。您還會看到如何 **copy range to workbook**、**export charts to Powerpoint**，以及 **save workbook as pptx**，同時保持圖形可編輯。完整可執行的程式碼已包含，您可以直接放入專案，即時看到結果。

以程式方式操作 Excel 通常涉及多個相關動作——樞紐分析表、圖表與 SmartMarker 處理。本教學涵蓋四個常見情境，說明每個步驟的重要性，並強調在實務自動化流程中可能遇到的邊緣案例。

## 前置條件

- .NET 6.0 或更新版本（程式碼亦可在 .NET Framework 4.7+ 上執行）
- Aspose.Cells for .NET（版本 25.11 或更新以使用 `ExportEditableTextBoxes`）
- 具備 C# 及 Visual Studio 或您偏好的 IDE 的基本知識
- 將範例工作簿放置於您可控制的資料夾中（將 `YOUR_DIRECTORY` 替換為實際路徑）

---

## 如何從表格中移除自動篩選

第一個任務是清除使用者可能在 Excel 表格上套用的 AutoFilter。移除它可確保後續流程（例如資料匯出或 SmartMarker）使用完整的資料集。

```csharp
using Aspose.Cells;

// Load the workbook that contains the table
Workbook wb = new Workbook("YOUR_DIRECTORY/ChartAndShapes.xlsx");

// Access the first worksheet and its first table
Worksheet ws = wb.Worksheets[0];
Table table = ws.Tables[0];

// Clear the AutoFilter by setting the property to null
table.AutoFilter = null;

// Save the workbook (optional, to verify the change)
wb.Save("YOUR_DIRECTORY/NoAutoFilter.xlsx");
```

**為什麼這樣做有效：**  
`Table.AutoFilter` 保存篩選定義。將其設定為 `null` 可完全移除篩選，而不僅是隱藏的列。表格結構保持不變，任何公式或參照仍能正常運作。

**常見陷阱：**  
如果呼叫 `table.AutoFilter.Clear()` 而非將屬性設為 `null`，篩選 UI 會消失，但底層的篩選物件仍然存在，仍可能影響後續操作。務必指派 `null` 以徹底清除。

---

## 如何在保留樞紐分析表的情況下將範圍複製到工作簿

複製包含樞紐分析表的範圍可能較為複雜，因為樞紐快取必須保持與來源資料的連結。Aspose.Cells 只需一次 `CopyRange` 呼叫即可維持樞紐分析表的完整性。

```csharp
using Aspose.Cells;

// Load the source workbook that holds the pivot table
Workbook srcWb = new Workbook("YOUR_DIRECTORY/Source.xlsx");

// Define the range that includes the pivot table (e.g., A1:G20)
Worksheet srcSheet = srcWb.Worksheets[0];
Range srcRange = srcSheet.Cells.CreateRange("A1:G20");

// Create a fresh workbook for the destination
Workbook dstWb = new Workbook();
Worksheet dstSheet = dstWb.Worksheets[0];

// Copy the range; the last parameter 'true' copies all objects, including the pivot
dstSheet.Cells.CopyRange(srcRange, 0, 0, true);

// Save the destination workbook
dstWb.Save("YOUR_DIRECTORY/CopyWithPivot.xlsx");
```

**為什麼 `true` 旗標很重要：**  
當 `CopyRange` 的 `copyStyle` 參數傳入 `true` 時，會同時複製嵌入的物件，例如樞紐分析表、圖表與圖片。若省略此參數，將產生不具樞紐功能的靜態複本。

**邊緣案例：**  
若來源工作簿的樞紐分析表使用外部資料連線，請確保目的地能存取相同的資料來源；否則樞紐將顯示 `#REF!` 錯誤。

---

## 如何將圖表匯出至 Powerpoint 並保持圖形可編輯

將包含圖表、文字方塊或其他圖形的工作表匯出至 PowerPoint 可透過一次呼叫完成。設定 `ExportEditableTextBoxes` 可使產生的 PPTX 可編輯，這對於之後的設計微調相當重要。

```csharp
using Aspose.Cells;
using Aspose.Cells.Rendering;

// Load the workbook with charts and shapes
Workbook wb = new Workbook("YOUR_DIRECTORY/ChartAndShapes.xlsx");

// Configure export options to keep text boxes editable (available from v25.11)
PresentationExportOptions pptOptions = new PresentationExportOptions
{
    ExportEditableTextBoxes = true
};

// Export the first worksheet as an editable PowerPoint file
wb.Save("YOUR_DIRECTORY/EditableShapes.pptx", SaveFormat.Pptx, pptOptions);
```

**為什麼需要 `ExportEditableTextBoxes`：**  
預設情況下，Aspose.Cells 會將文字方塊轉換為圖片，導致內容被鎖定。啟用此旗標可保留原始 Office 繪圖物件，讓最終使用者能直接在 PowerPoint 中編輯文字。

**提示：**  
若有多個工作表需要匯出，可遍歷 `wb.Worksheets`，對每張工作表呼叫 `Save`，並使用唯一的檔名。

---

## 如何以完整保真度將工作簿儲存為 pptx

將整個工作簿儲存為 PPTX 檔案可快速製作簡報。與可編輯圖形相同的 `PresentationExportOptions` 物件亦可控制轉換的整體保真度。

```csharp
using Aspose.Cells;
using Aspose.Cells.Rendering;

// Load the source workbook
Workbook wb = new Workbook("YOUR_DIRECTORY/ChartAndShapes.xlsx");

// Use the same options to keep shapes editable
PresentationExportOptions options = new PresentationExportOptions
{
    ExportEditableTextBoxes = true
};

// Save the workbook as PPTX (each worksheet becomes a slide)
wb.Save("YOUR_DIRECTORY/WorkbookAsPresentation.pptx", SaveFormat.Pptx, options);
```

**結果：**  
每張工作表會顯示為單獨的投影片。圖表、表格與圖形保留原始格式，且文字方塊因 `ExportEditableTextBoxes` 而保持可編輯。

**何時使用此方法：**  
- 自動從財務模型建立投影片組  
- 產生報告簡報而無需手動複製貼上  

---

## 加分項：Smart Marker – 將 JSON 陣列匯出為單一儲存格值

有時需要直接在儲存格中嵌入 JSON 資料以供後續處理。新的 `ArrayAsSingle` 旗標會將整個 JSON 陣列視為單一儲存格值，而非展開成多列。

```csharp
using Aspose.Cells;
using Aspose.Cells.SmartMarker;

// Prepare JSON data (array of objects)
string json = "[{'Name':'John','Age':30},{'Name':'Anna','Age':28}]";

// Create a new workbook that will host the result
Workbook smartWb = new Workbook();
Worksheet smartSheet = smartWb.Worksheets[0];

// Initialise the SmartMarker processor
SmartMarkerProcessor smProcessor = new SmartMarkerProcessor(smartWb)
{
    Options = { ArrayAsSingle = true }   // Treat the whole array as one cell
};

// Process a template workbook (you can create a template with a Smart Marker placeholder)
smProcessor.Process("YOUR_DIRECTORY/Template.xlsx", json);

// Save the processed workbook
smartWb.Save("YOUR_DIRECTORY/SmartMarkerResult.xlsx");
```

**為什麼 `ArrayAsSingle` 很有用：**  
若未使用此旗標，Aspose.Cells 會將 JSON 陣列展開為多列，當您僅需原始 JSON 字串供 API 呼叫或記錄時，這可能不是您想要的行為。

**驗證方式：**  
開啟 `SmartMarkerResult.xlsx`，您會看到 JSON 字串顯示在放置 Smart Marker 佔位符的儲存格中。

---

## 預期輸出與驗證

| 步驟 | 預期檔案 | 驗證內容 |
|------|----------------|----------------|
| 移除自動篩選 | `NoAutoFilter.xlsx` | 表格上無篩選下拉選單；所有列皆可見 |
| 複製範圍 | `CopyWithPivot.xlsx` | 樞紐分析表正常運作，且反映相同的來源資料 |
| 匯出圖表 | `EditableShapes.pptx` | 在 PowerPoint 中開啟 → 文字方塊可選取且可編輯 |
| 儲存為 PPTX | `WorkbookAsPresentation.pptx` | 每張工作表皆為一張投影片；圖表保留格式 |
| Smart Marker | `SmartMarkerResult.xlsx` | 儲存格內含完整的 JSON 陣列字串 |

---

## 結論

現在您已了解如何使用 Aspose.Cells for .NET **remove autofilter from table**、**copy range to workbook**、**export charts to Powerpoint**，以及 **save workbook as pptx**。這些程式碼片段涵蓋最常見的邊緣案例——保留樞紐分析表、保持文字方塊可編輯，以及將 JSON 陣列作為單一儲存格值處理——讓您能有信心將它們整合到更大型的自動化工作流程中。

**下一步**

- 探索其他 `PresentationExportOptions`（例如 `ExportChartAsImage`），若您需要光柵化的圖表。  
- 將 `copy range` 邏輯與 `SmartMarker` 結合，產生包含樞紐分析表的範本報告。  
- 嘗試 `Workbook.Save` 的多載，以直接匯出為 PDF 或 HTML，支援多格式報告。

請依您的環境自行調整路徑、工作表索引與 JSON 資料。祝開發順利！

---

## 接下來該學什麼？

以下教學涵蓋與本指南技術緊密相關的主題，並在此基礎上延伸。每個資源皆提供完整可執行的程式碼範例與逐步說明，協助您精通更多 API 功能，並在專案中探索替代實作方式。

- [如何在 Excel 中使用 Java 移除自動篩選](/cells/english/java/spreadsheet-automation/how-to-remove-autofilter-from-table-in-excel-using-java/)
- [如何使用 Java 從 Excel 複製範圍並匯出至 PowerPoint](/cells/english/java/integration-interoperability/how-to-copy-range-from-excel-and-export-it-to-powerpoint-usi/)
- [如何從 Excel 儲存為 PPTX – 完整指南：將 Excel 工作表匯出至 PowerPoint](/cells/english/java/integration-interoperability/how-to-save-pptx-from-excel-complete-guide-to-export-excel-s/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}