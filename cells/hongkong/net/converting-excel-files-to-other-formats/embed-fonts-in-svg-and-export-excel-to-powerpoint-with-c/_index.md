---
category: general
date: 2026-11-28
description: 使用 Aspose.Cells for .NET 在 SVG 中嵌入字型，並學習如何將 Excel 匯出至 PowerPoint、將活頁簿另存為
  SVG，以及在 C# 中從 JSON 填充 Excel。
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- embed fonts in svg
- export excel to powerpoint
- save workbook as svg
- populate excel from json
language: zh-hant
lastmod: 2026-11-28
og_description: 使用 Aspose.Cells for .NET 在 SVG 中嵌入字型，然後將 Excel 匯出為 PowerPoint，將活頁簿另存為
  SVG，並使用 C# 從 JSON 填充 Excel。
og_image_alt: Screenshot showing an SVG file with embedded fonts generated from a
  C# workbook
og_title: 在 SVG 中嵌入字型並將 Excel 匯出至 PowerPoint – C# 教學
schemas:
- author: Aspose
  dateModified: '2026-11-28'
  description: Embed fonts in SVG using Aspose.Cells for .NET and learn how to export
    Excel to PowerPoint, save workbook as SVG, and populate Excel from JSON in C#.
  headline: Embed fonts in SVG and export Excel to PowerPoint with C#
  type: TechArticle
- description: Embed fonts in SVG using Aspose.Cells for .NET and learn how to export
    Excel to PowerPoint, save workbook as SVG, and populate Excel from JSON in C#.
  name: Embed fonts in SVG and export Excel to PowerPoint with C#
  steps:
  - name: Step‑by‑step implementation
    text: '```csharp using Aspose.Cells; using Aspose.Cells.Rendering;'
  - name: Code example
    text: '```csharp using Aspose.Cells;'
  - name: Step‑by‑step implementation
    text: '```csharp using Aspose.Cells; using Aspose.Cells.Export;'
  - name: Full walkthrough
    text: '```csharp using Aspose.Cells; using Aspose.Cells.SmartMarkers;'
  type: HowTo
tags:
- Aspose.Cells
- C#
- Excel automation
title: 在 SVG 中嵌入字型，並使用 C# 將 Excel 匯出至 PowerPoint
url: /zh-hant/net/converting-excel-files-to-other-formats/embed-fonts-in-svg-and-export-excel-to-powerpoint-with-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# 在 C# 中將字型嵌入 SVG 並將 Excel 匯出至 PowerPoint

如果您在 C# 中處理 Excel 檔案時需要 **在 SVG 中嵌入字型**，本指南將為您展示完整的端對端解決方案。您還將學習如何 **將 Excel 匯出至 PowerPoint**、**將活頁簿另存為 SVG**，以及使用 Aspose.Cells for .NET **從 JSON 填充 Excel**。

這些情境在建立報表儀表板、產生可列印圖形或自動化資料驅動簡報時相當常見。完成本教學後，您將擁有四個可直接放入任何 .NET 專案的可執行程式碼範例。

## 前置條件

- .NET 6.0 或更新版本（此程式碼亦相容 .NET Framework 4.7+）
- Aspose.Cells for .NET NuGet 套件（`Install-Package Aspose.Cells`）
- 基本的 C# 與 JSON 語法概念
- 如 Visual Studio 2022 等 IDE（任何支援 .cs 檔的編輯器皆可）

---

![在 SVG 中嵌入字型範例](/images/embed-fonts-svg.png){: .align-center }

*上圖說明了一個包含嵌入字型資料的 SVG 檔案，確保文字在任何裝置上皆能正確呈現。*

## 1. 使用 Aspose.Cells 在 SVG 中嵌入字型

將字型嵌入可保證產生的 SVG 在所有瀏覽器上外觀相同，即使目標機器未安裝原始字型。Aspose.Cells 在 `SvgSaveOptions` 上提供兩個屬性以達成此目的：

- `EmbedFonts` – 將字型檔案包含在 SVG 內。
- `FontVariationSelectors` – 加入 Unicode 變體選擇器支援（對於複雜腳本很有用）。

### 步驟說明

```csharp
using Aspose.Cells;
using Aspose.Cells.Rendering;

// 1️⃣ Create a workbook (or load an existing one)
Workbook workbook = new Workbook();               // starts with a blank workbook
Worksheet sheet = workbook.Worksheets[0];
sheet.Cells["A1"].PutValue("Hello, world!");

// 2️⃣ Configure SVG save options to embed fonts
SvgSaveOptions svgOptions = new SvgSaveOptions
{
    EmbedFonts = true,                     // embed the font data
    FontVariationSelectors = true         // enable variation selector support (v25.9)
};

// 3️⃣ Save the workbook as an SVG file
string svgPath = @"C:\Temp\EmbeddedFont.svg";
workbook.Save(svgPath, svgOptions);
```

**為什麼它會有效：**  
`EmbedFonts` 會將活頁簿所參照的字型檔案複製到 SVG 的 `<defs>` 區段。瀏覽器載入檔案時，會讀取嵌入的 `<font-face>` 定義，並以 Excel 中的呈現方式顯示文字。`FontVariationSelectors` 確保需要 Unicode 變體選擇器的字元（例如表情符號或某些亞洲文字）得以保留。

**常見陷阱**

- 來源活頁簿必須使用已安裝於執行程式的機器上的字型，否則 Aspose 無法嵌入。
- 大型字型檔案會增加 SVG 大小，請僅使用真正需要的字型。

---

## 2. 將活頁簿另存為 SVG（不嵌入字型）

有時您只需要輕量的 SVG，且願意依賴檢視器已安裝的字型。相同的 `SvgSaveOptions` 類別可讓您關閉嵌入功能。

### 程式碼範例

```csharp
using Aspose.Cells;

Workbook wb = new Workbook(@"C:\Data\Sample.xlsx");

// Disable font embedding for a smaller file
SvgSaveOptions opts = new SvgSaveOptions
{
    EmbedFonts = false,
    FontVariationSelectors = false
};

wb.Save(@"C:\Output\Sample.svg", opts);
```

**結果：** 產生的 `Sample.svg` 只包含指向原始字型族名稱的純文字元素。若檢視器缺少這些字型，文字將回退至系統預設字型。

---

## 3. 匯出 Excel 至 PowerPoint 並保持 OLE 物件可編輯

PowerPoint 簡報常需嵌入圖表、表格或其他 OLE 物件，且在匯出後仍能編輯。Aspose.Cells 的 `PresentationExportOptions` 提供一個開關即可保留 OLE 內容。

### 步驟說明

```csharp
using Aspose.Cells;
using Aspose.Cells.Export;

// Load a workbook that contains an OLE object (e.g., an embedded Word document)
Workbook wb = new Workbook(@"C:\Data\OleObject.xlsx");

// Configure export options to retain OLE objects
PresentationExportOptions pptOptions = new PresentationExportOptions
{
    ExportOleObjects = true   // keep OLE objects editable in the PPTX
};

// Save as PowerPoint presentation
wb.Save(@"C:\Output\ExcelToPpt.pptx", SaveFormat.Pptx, pptOptions);
```

**說明：**  
當 `ExportOleObjects` 為 `true` 時，工作表中的每個 OLE 物件會轉換為 PowerPoint 原生形狀，並保留原始嵌入檔案。使用者可在 PowerPoint 中雙擊該形狀，於其來源應用程式（Word、Excel 等）直接開啟並編輯 OLE 內容。

**小技巧**

- 確認目標 PowerPoint 檢視器支援 OLE 編輯（桌面版 PowerPoint 支援；部分線上檢視器可能不支援）。
- 大型 OLE 物件會增加 PPTX 檔案大小，建議在嵌入前先壓縮影像。

---

## 4. 使用 Smart Marker（主從）從 JSON 填充 Excel

Smart Marker 讓您在不撰寫迴圈程式碼的情況下，將 JSON、XML 或 DataTable 資料合併至 Excel 範本。`RepeatWorksheet` 選項會為每筆主記錄建立新工作表，非常適合訂單與明細等主從報表。

### 完整操作說明

```csharp
using Aspose.Cells;
using Aspose.Cells.SmartMarkers;

// 1️⃣ Sample JSON representing master records with detail lines
string json = @"
[
  {
    ""OrderId"": 1,
    ""Customer"": ""Acme Corp"",
    ""Lines"": [
      { ""Item"": ""Widget A"", ""Qty"": 2, ""Price"": 9.99 },
      { ""Item"": ""Widget B"", ""Qty"": 1, ""Price"": 19.99 }
    ]
  },
  {
    ""OrderId"": 2,
    ""Customer"": ""Beta Ltd"",
    ""Lines"": [
      { ""Item"": ""Gadget C"", ""Qty"": 5, ""Price"": 4.99 }
    ]
  }
]";

// 2️⃣ Load the Excel template that contains Smart Marker tags
// Example tags in TemplateSheet.xlsx:
//   ${OrderId}   ${Customer}
//   ${Lines.Item}   ${Lines.Qty}   ${Lines.Price}
SmartMarkerProcessor sm = new SmartMarkerProcessor(new Workbook(@"C:\Templates\TemplateSheet.xlsx"));

// Enable worksheet repetition for each master record
sm.Options.RepeatWorksheet = true;

// 3️⃣ Process the JSON and generate the result workbook
sm.Process(json);

// 4️⃣ Save the populated workbook
sm.Workbook.Save(@"C:\Output\MasterDetailResult.xlsx");
```

**運作方式：**  
Smart Marker 會掃描範本中以 `${}` 包圍的佔位符。當 `RepeatWorksheet` 為 `true` 時，處理器會為每個頂層 JSON 物件（每筆訂單）克隆範本工作表。於每個克隆的工作表內，`Lines` 陣列會展開為表格，形成典型的主從版面配置。

**需留意的邊緣情況**

- 若 JSON 結構包含 null 值，Smart Marker 會寫入空白儲存格；您可透過 `sm.Options.NullValue` 自訂此行為。
- 大量 JSON 資料可能導致記憶體使用量升高，建議使用串流或分批處理。

---

## 5. 整合示範 – 完整範例專案

以下是一個最小化的主控台應用程式，示範四種情境於同一個可執行檔中。調整檔案路徑後即可執行。



## 接下來您應該學習什麼？

以下教學涵蓋與本指南技術緊密相關的主題，並在此基礎上進一步延伸。每個資源皆提供完整可執行的程式碼範例與逐步說明，協助您精通更多 API 功能，並在自己的專案中探索替代實作方式。

- [在將 Excel 檔案轉換為 SVG 與 PowerPoint 時如何嵌入字型](/cells/english/net/converting-excel-files-to-other-formats/how-to-embed-fonts-in-svg-when-converting-excel-files-to-svg/)
- [使用 Aspose.Cells for .NET 以自訂字型將 Excel 活頁簿另存為 PDF](/cells/english/net/workbook-operations/save-excel-workbook-pdf-custom-fonts-aspose-cells-net/)
- [在 HTML 中嵌入字型 – 使用 Aspose.Cells 匯出 Excel 活頁簿至 HTML](/cells/english/net/exporting-excel-to-html-with-advanced-options/embed-fonts-in-html-export-excel-workbook-to-html-with-aspos/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}