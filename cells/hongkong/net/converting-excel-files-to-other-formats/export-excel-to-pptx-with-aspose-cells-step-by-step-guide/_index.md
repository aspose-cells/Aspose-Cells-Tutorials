---
category: general
date: 2026-12-28
description: 使用 Aspose.Cells 於 C# 匯出 Excel 為 PPTX。了解如何在數分鐘內將 Excel 工作表轉換為 PowerPoint，並保留可編輯的圖形。
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- export excel to pptx
- convert excel worksheet to powerpoint
- how to export excel as powerpoint
- generate pptx from excel
language: zh-hant
lastmod: 2026-12-28
og_description: 使用 Aspose.Cells 在 C# 中將 Excel 匯出為 PPTX。此教學將帶領您將 Excel 工作表轉換為 PowerPoint，並保留可編輯的圖形與版面配置。
og_image_alt: Screenshot of a PowerPoint slide generated from an Excel sheet using
  Aspose.Cells
og_title: 將 Excel 匯出為 PPTX – 完整 C# 開發者教學
schemas:
- author: Aspose
  dateModified: '2026-12-28'
  description: Export Excel to PPTX using Aspose.Cells in C#. Learn how to convert
    an Excel worksheet to PowerPoint with editable shapes in minutes.
  headline: Export Excel to PPTX with Aspose.Cells – step‑by‑step guide
  type: TechArticle
- description: Export Excel to PPTX using Aspose.Cells in C#. Learn how to convert
    an Excel worksheet to PowerPoint with editable shapes in minutes.
  name: Export Excel to PPTX with Aspose.Cells – step‑by‑step guide
  steps:
  - name: '**Create a new console project**'
    text: '**Create a new console project**'
  - name: '**Add the required NuGet packages**'
    text: '**Add the required NuGet packages**'
  - name: '**Copy `input.xlsx`** into the project root or a dedicated `data` folder.'
    text: '**Copy `input.xlsx`** into the project root or a dedicated `data` folder.'
  - name: '**Check shape editability** – Right‑click a shape in PowerPoint and choose
      **Edit Text**. If the option is available, the export succeeded.'
    text: '**Check shape editability** – Right‑click a shape in PowerPoint and choose
      **Edit Text**. If the option is available, the export succeeded.'
  - name: '**Missing shapes** – Ensure the original Excel shapes are not grouped with
      images; grouped objects may be rendered as a single image.'
    text: '**Missing shapes** – Ensure the original Excel shapes are not grouped with
      images; grouped objects may be rendered as a single image.'
  - name: '**Large ranges** – If the content looks cramped, increase the print area
      or adjust `FitToPages` to `(2,1)` to spread across two slides horizontally.'
    text: '**Large ranges** – If the content looks cramped, increase the print area
      or adjust `FitToPages` to `(2,1)` to spread across two slides horizontally.'
  type: HowTo
tags:
- Aspose.Cells
- C#
- PowerPoint automation
title: 使用 Aspose.Cells 將 Excel 匯出為 PPTX – 逐步指南
url: /zh-hant/net/converting-excel-files-to-other-formats/export-excel-to-pptx-with-aspose-cells-step-by-step-guide/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# 使用 Aspose.Cells 將 Excel 匯出為 PPTX – 步驟說明指南

如果您需要 **將 Excel 匯出為 PPTX**，本指南將示範如何在 C# 中使用 Aspose.Cells 完成。無論您想要 *將 Excel 工作表轉換為 PowerPoint* 以製作銷售簡報，或是在簡報中嵌入即時資料，以下步驟都能讓您產生保留可編輯文字方塊與圖形的 PPTX 檔案。

您將學會如何設定匯出選項、定義工作表範圍，並產生與來源範圍外觀完全相同的投影片。本教學亦會說明常見的陷阱，例如保持圖形可編輯性以及將大型範圍縮放至單一投影片。完成後，您即可在任何 .NET 應用程式中 **從 Excel 產生 PPTX**。

## 前置條件

* .NET 6.0（或 .NET Framework 4.7.2+）已安裝  
* 已取得 **Aspose.Cells** 與 **Aspose.Slides** 的授權版（免費評估版可用於測試）  
* 使用 Visual Studio 2022 或 VS Code（搭配 C# 擴充套件）等 IDE  
* 一個包含欲匯出之資料與圖形的 Excel 檔案（`input.xlsx`）

> **專業提示：** 請將 Excel 活頁簿放在與專案相同的資料夾中，以避免開發期間的路徑解析問題。

## 匯出 Excel 為 PPTX – 設定專案

1. **建立新的主控台專案**  

   ```bash
   dotnet new console -n ExcelToPptxDemo
   cd ExcelToPptxDemo
   ```

2. **加入必要的 NuGet 套件**  

   ```bash
   dotnet add package Aspose.Cells
   dotnet add package Aspose.Slides
   ```

3. **將 `input.xlsx` 複製** 到專案根目錄或專用的 `data` 資料夾。  

   您的檔案結構應如下所示：

   ```
   ExcelToPptxDemo/
   ├─ Program.cs
   ├─ input.xlsx
   └─ ExcelToPptxDemo.csproj
   ```

## 步驟 1：載入包含圖形的 Excel 活頁簿

第一行程式碼會開啟活頁簿。Aspose.Cells 會在不需要安裝 Microsoft Office 的情況下讀取檔案。

```csharp
using Aspose.Cells;
using Aspose.Slides;   // required for PPTX output

// Load the workbook
Workbook workbook = new Workbook("input.xlsx");
```

*為什麼這很重要：* 載入活頁簿後，您即可存取工作表、圖表以及任何繪圖物件（圖形、文字方塊），之後可在 PowerPoint 中保持可編輯。

## 步驟 2：設定匯出選項以保持圖形可編輯

將 Excel 轉換為 PowerPoint 時，通常希望圖形保持可編輯；否則會變成靜態影像。`ImageOrPrintOptions` 類別可讓您控制此行為。

```csharp
// Configure export options
ImageOrPrintOptions exportOptions = new ImageOrPrintOptions
{
    SaveFormat = SaveFormat.Pptx,          // Target format
    ExportEditableShapes = true            // Preserve TextBox/Shape editability
};
```

*為什麼這很重要：* 設定 `ExportEditableShapes = true` 可確保產生的 PPTX 投影片包含原生 PowerPoint 圖形，而非平面化的影像。對於需要在匯出後調整投影片的人而言，這是必須的。

## 步驟 3：定義要匯出的工作表區域並將其調整至單一投影片

您可以匯出整張工作表或特定範圍。此處我們設定列印區域 (`A1:G20`) 並強制內容適合於單一投影片。

```csharp
// Choose the first worksheet
Worksheet sheet = workbook.Worksheets[0];

// Define the printable area (adjust as needed)
sheet.PageSetup.PrintArea = "A1:G20";

// Fit the range to a single slide (1 page wide, 1 page tall)
sheet.PageSetup.FitToPages(1, 1);
```

*為什麼這很重要：* `PrintArea` 限制匯出僅包含您關心的儲存格，而 `FitToPages(1, 1)` 會縮放內容，使其不會溢出至其他投影片。這在您 *如何將 Excel 匯出為 PowerPoint* 以製作簡潔簡報時是常見需求。

## 步驟 4：將範圍匯出為 PPTX 投影片

現在我們在工作表的 `Cells` 集合上呼叫 `ExportToImage` 方法。雖然方法名稱提到「image」，但它會遵循我們設定的 `SaveFormat`，並可產生 PPTX 檔案。

```csharp
// Export the defined range to PPTX
sheet.Cells.ExportToImage(
    startRow: 0,
    startColumn: 0,
    totalRows: sheet.Cells.MaxDataRow + 1,
    totalColumns: sheet.Cells.MaxDataColumn + 1,
    exportOptions,
    "output.pptx");
```

*為什麼這很重要：* `ExportToImage` 會讀取儲存格矩陣，使用我們設定的選項進行渲染，並將完整可編輯的 PowerPoint 投影片寫入 `output.pptx`。此方法會依頁面設定自動建立投影片，使用 `FitToPages(1,1)` 時正好產生一張投影片。

### 預期輸出

在 Microsoft PowerPoint 中開啟 `output.pptx`：

* 投影片與原始 Excel 檔案中 `A1:G20` 的版面相同。  
* 所有文字方塊、圖形與圖表皆以原生 PowerPoint 物件呈現，可進一步編輯。  
* 格式不會遺失——字型、顏色與邊框皆被保留。

## 步驟 5：驗證可編輯性並排除常見問題

1. **檢查圖形可編輯性** – 在 PowerPoint 中右鍵點擊圖形，選擇 **Edit Text**。若此選項可用，表示匯出成功。  
2. **遺失圖形** – 確認原始 Excel 圖形未與影像群組；群組物件可能會被渲染為單一影像。  
3. **大型範圍** – 若內容顯得擁擠，請擴大列印區域或將 `FitToPages` 調整為 `(2,1)`，以水平分佈至兩張投影片。  

> **專業提示：** 當您為企業範本 *從 Excel 產生 PPTX* 時，請將工作表的頁面邊距設定為與投影片的邊距相同。這可減少之後手動重新定位的需求。

## 完整範例程式

以下是完整的 `Program.cs` 檔案，您可以直接複製、貼上並執行。



## 接下來您應該學習什麼？

以下教學涵蓋與本指南緊密相關的主題，並在此基礎上進一步說明。每個資源皆提供完整可執行的程式碼範例與步驟說明，協助您精通其他 API 功能，並在自己的專案中探索替代實作方式。

- [複製樞紐分析表並使用 Aspose.Cells 匯出 Excel 為 PPTX](/cells/english/net/converting-excel-files-to-other-formats/copy-pivot-table-and-export-excel-to-pptx-with-aspose-cells/)
- [使用 Aspose.Cells for .NET 將 Excel 活頁簿與工作表屬性匯出為 HTML](/cells/english/net/workbook-operations/export-excel-properties-to-html-aspose-cells-net/)
- [如何使用 Aspose.Cells for .NET 匯出帶格線的 Excel 為 HTML](/cells/english/net/workbook-operations/export-excel-to-html-grid-lines-aspose-cells-net/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}