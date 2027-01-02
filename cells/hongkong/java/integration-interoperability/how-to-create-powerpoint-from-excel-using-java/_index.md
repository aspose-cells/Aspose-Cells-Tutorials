---
category: general
date: 2027-01-01
description: 使用 Java 從 Excel 建立 PowerPoint。將 Excel 轉換為 PPTX、匯出 Excel 為 PPTX，並在幾個簡單步驟中將
  Excel 儲存為 PowerPoint。
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create powerpoint from excel
- convert excel to pptx
- convert xlsx to pptx
- save excel as powerpoint
- export excel to pptx
language: zh-hant
lastmod: 2027-01-01
og_description: 使用 Java 從 Excel 建立 PowerPoint。本教學示範如何將 Excel 轉換為 PPTX、匯出 Excel 為 PPTX，以及使用
  Aspose.Cells 將 Excel 儲存為 PowerPoint。
og_image_alt: Screenshot of Java code that creates a PowerPoint file from an Excel
  workbook
og_title: 使用 Java 從 Excel 建立 PowerPoint 簡報 – 步驟教學
schemas:
- author: Aspose
  dateModified: '2027-01-01'
  description: Create PowerPoint from Excel with Java. Convert Excel to PPTX, export
    Excel to PPTX, and save Excel as PowerPoint in a few clear steps.
  headline: How to create PowerPoint from Excel using Java
  type: TechArticle
- description: Create PowerPoint from Excel with Java. Convert Excel to PPTX, export
    Excel to PPTX, and save Excel as PowerPoint in a few clear steps.
  name: How to create PowerPoint from Excel using Java
  steps:
  - name: Expected output
    text: 'When you run the program, you should see:'
  - name: Converting a large workbook
    text: 'If the source Excel file contains many sheets or high‑resolution images,
      you may run into memory pressure. Consider enabling streaming mode:'
  - name: Preserving sheet order
    text: 'Aspose.Cells follows the original sheet order when creating slides. If
      you need a custom order, rearrange the sheets before saving:'
  - name: Converting only selected sheets
    text: 'You can limit the conversion to specific worksheets:'
  - name: Exporting to PDF instead of PPTX
    text: 'If you later decide to **convert xlsx to pptx** and then to PDF, you can
      reuse the same `PdfSaveOptions` but change the format:'
  - name: Next steps
    text: '* Explore **convert xlsx to pptx** with custom slide layouts by using `Worksheet.getPageSetup()`
      to control slide dimensions. * Combine this conversion with **Apache POI** if
      you need to manipulate Excel files before exporting. * Automate batch processing:
      loop over a directory of `.xlsx` files and '
  type: HowTo
tags:
- Java
- Aspose.Cells
- Excel
- PowerPoint
- File conversion
title: 如何使用 Java 從 Excel 建立 PowerPoint 簡報
url: /zh-hant/java/integration-interoperability/how-to-create-powerpoint-from-excel-using-java/
---

# 如何使用 Java 從 Excel 建立 PowerPoint

如果您需要在 Java 應用程式中 **create PowerPoint from Excel**，本指南提供完整、可直接執行的解決方案。您將會看到如何 **convert Excel to PPTX**、匯出活頁簿的圖表與表格，並將結果儲存為 PowerPoint 簡報——全部使用 Aspose.Cells for Java 函式庫。

本教學涵蓋您所需的一切：必要的相依性、完整程式碼清單、每一行程式碼的重要性說明，以及處理常見例外情況（如大型活頁簿或自訂工作表版面）的技巧。完成後，您即可將此轉換功能整合至任何 Java 專案。

## 前置條件

開始之前，請確保您已具備：

* Java Development Kit 17 或更新版本。  
* Maven 3.6+（或 Gradle，若您偏好）。  
* 有效的 Aspose.Cells for Java 授權（免費評估版可用於測試）。  
* 一個包含您想在 PowerPoint 中呈現之資料或圖表的 Excel 檔案（`.xlsx`）。

> **專業提示：** 將 Excel 檔案放在專案的 `resources` 資料夾下，避免因路徑問題產生錯誤。

## 將 Aspose.Cells 加入您的專案

如果使用 Maven，請在 `pom.xml` 中加入以下相依性：

```xml
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-cells</artifactId>
    <version>24.9</version> <!-- Use the latest version -->
</dependency>
```

若使用 Gradle，請在 `build.gradle` 中加入此行：

```gradle
implementation 'com.aspose:aspose-cells:24.9'
```

上述座標會下載 **Aspose.Cells** 函式庫，該函式庫提供 `Workbook`、`PdfSaveOptions` 與 `SaveFormat` 等在轉換程式碼中使用的類別。

## 步驟 1：載入包含圖表的活頁簿

第一步是開啟 Excel 活頁簿。`Workbook` 會將整個檔案讀入記憶體，讓您可以存取工作表、圖表與格式設定。

```java
import com.aspose.cells.Workbook;
import com.aspose.cells.SaveFormat;

public class ExcelToPowerPoint {
    public static void main(String[] args) throws Exception {
        // Load the workbook containing the charts and data
        Workbook workbook = new Workbook("src/main/resources/charts.xlsx");
```

*為什麼這很重要：* 載入活頁簿會驗證檔案格式並建立所有內部物件。若檔案遺失或損毀，Aspose.Cells 會拋出明確的 `FileNotFoundException` 或 `CellsException`，您可以捕捉它們並提供使用者友善的錯誤訊息。

## 步驟 2：設定 PowerPoint 匯出的儲存選項

Aspose.Cells 使用 `PdfSaveOptions` 來控制 Excel 內容在目標格式為 PowerPoint（`.pptx`）時的轉換方式。啟用 **editable text boxes** 可確保最終 PPTX 中的文字形狀可直接在 PowerPoint 中編輯。

```java
        // Create save options specific to PPTX conversion
        com.aspose.cells.PdfSaveOptions saveOptions = new com.aspose.cells.PdfSaveOptions();
        // Export shapes as editable text boxes so users can modify them later
        saveOptions.setExportEditableTextBoxes(true);
```

*為什麼這很重要：* 預設情況下，形狀會被渲染成靜態影像，使用者無法編輯標題或標籤。設定 `setExportEditableTextBoxes(true)` 後，原始文字會保留為 PowerPoint 文字框，讓 **save excel as powerpoint** 的轉換真正具備後續編輯的價值。

## 步驟 3：將活頁簿儲存為 PowerPoint 檔案

現在告訴 Aspose.Cells 將活頁簿寫出為 `.pptx` 檔案。`save` 方法接受輸出路徑與 `SaveFormat.PPTX` 常數。

```java
        // Save the workbook as a PowerPoint presentation
        workbook.save("output/presentation.pptx", SaveFormat.PPTX, saveOptions);
        System.out.println("PowerPoint file created successfully.");
    }
}
```

*為什麼這很重要：* `save` 呼叫執行主要工作：每個工作表會變成一張投影片，圖表會轉換為 PowerPoint 圖表物件，表格則會變成可編輯的 PowerPoint 表格。此方法會遵循前一步設定的選項，確保產生的檔案完全可編輯。

## 完整、可執行的範例

將上述三個步驟結合，即可得到一個自包含的 Java 類別，您可以立即編譯並執行：

```java
import com.aspose.cells.Workbook;
import com.aspose.cells.SaveFormat;
import com.aspose.cells.PdfSaveOptions;

public class ExcelToPowerPoint {
    public static void main(String[] args) throws Exception {
        // 1️⃣ Load the workbook containing the charts
        Workbook workbook = new Workbook("src/main/resources/charts.xlsx");

        // 2️⃣ Configure export options to keep text editable
        PdfSaveOptions saveOptions = new PdfSaveOptions();
        saveOptions.setExportEditableTextBoxes(true);   // makes shapes editable in PPTX

        // 3️⃣ Convert Excel to PPTX and write the file
        workbook.save("output/presentation.pptx", SaveFormat.PPTX, saveOptions);

        System.out.println("PowerPoint file created successfully at output/presentation.pptx");
    }
}
```

### 預期輸出

執行程式後，您應該會看到：

```
PowerPoint file created successfully at output/presentation.pptx
```

在 Microsoft PowerPoint 中開啟 `output/presentation.pptx`。每個工作表會顯示為獨立投影片，圖表功能完整，且所有文字方塊皆可直接編輯。

## 處理常見變化與例外情況

### 轉換大型活頁簿

若來源 Excel 檔案包含大量工作表或高解析度影像，可能會遭遇記憶體壓力。建議啟用串流模式：

```java
PdfSaveOptions saveOptions = new PdfSaveOptions();
saveOptions.setExportEditableTextBoxes(true);
saveOptions.setUseMemoryCache(true); // reduces heap usage
```

### 保留工作表順序

Aspose.Cells 會依原始工作表順序建立投影片。若需自訂順序，請在儲存前重新排列工作表：

```java
workbook.getWorksheets().moveTo(2, 0); // move sheet at index 2 to the first position
```

### 僅轉換選定的工作表

您可以限制只轉換特定工作表：

```java
saveOptions.setSheetIndex(0); // export only the first sheet as a slide
```

### 匯出為 PDF 而非 PPTX

若之後想 **convert xlsx to pptx** 後再轉成 PDF，可重複使用相同的 `PdfSaveOptions`，只需更改格式：

```java
workbook.save("output/presentation.pdf", SaveFormat.PDF, saveOptions);
```

## 最佳實踐與故障排除

| 情況                              | 建議的處理方式 |
|-----------------------------------|----------------|
| `java.lang.OutOfMemoryError`      | 啟用 `setUseMemoryCache(true)` 並增加 JVM `-Xmx` 參數。 |
| 文字方塊顯示為影像                | 確認在 `save` 前已設定 `setExportEditableTextBoxes(true)`。 |
| 投影片缺少圖表                    | 確認 Excel 檔案中的圖表未被隱藏；Aspose.Cells 會略過隱藏的物件。 |
| 授權例外                          | 在載入活頁簿前先套用有效的 Aspose.Cells 授權：`License license = new License(); license.setLicense("Aspose.Cells.lic");` |

## 結論

現在您已掌握如何使用 Java 與 Aspose.Cells **create PowerPoint from Excel**。本教學示範了 **convert Excel to PPTX**、**export Excel to PPTX**，以及在保留可編輯文字的同時 **save Excel as PowerPoint**。透過調整 `PdfSaveOptions` 並注意記憶體使用，您可以將此解決方案套用於各種實務情境。

### 後續步驟

* 透過 `Worksheet.getPageSetup()` 自訂投影片尺寸，深入探索 **convert xlsx to pptx** 的自訂版面配置。  
* 若需在匯出前先操作 Excel 檔案，可結合 **Apache POI** 使用。  
* 自動化批次處理：遍歷 `.xlsx` 資料夾，為每個檔案產生對應的 PowerPoint。

歡迎嘗試不同的圖表類型、表格樣式與投影片轉場效果。同樣的模式亦適用於其他文件格式，您可以延伸至產生 PDF、影像，甚至是 HTML 報告。祝開發順利！

## 您接下來應該學習什麼？

以下教學與本指南緊密相關，能進一步深化您所學的技巧。每篇資源皆提供完整可執行的程式碼範例與逐步說明，協助您掌握更多 API 功能，並探索在專案中實作的其他方式。

- [Create PowerPoint from Excel – Full Java Guide](/cells/english/java/integration-interoperability/create-powerpoint-from-excel-full-java-guide/)
- [How to export Excel sheet to PowerPoint with Aspose.Cells in Java](/cells/english/java/excel-import-export/how-to-export-excel-sheet-to-powerpoint-with-aspose-cells-in/)
- [How to export shape from Excel to PowerPoint using Java](/cells/english/java/integration-interoperability/how-to-export-shape-from-excel-to-powerpoint-using-java/)