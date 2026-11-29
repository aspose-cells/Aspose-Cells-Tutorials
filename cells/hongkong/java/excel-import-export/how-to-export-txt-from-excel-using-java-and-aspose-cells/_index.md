---
category: general
date: 2026-11-28
description: 如何使用 Aspose.Cells 從 Excel 匯出 txt。學習設定有效位數、保留有效位數，並在幾個步驟內將活頁簿另存為 txt。
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to export txt
- set significant digits
- keep significant digits
- export excel to txt
- save workbook as txt
language: zh-hant
lastmod: 2026-11-28
og_description: 如何使用 Aspose.Cells 從 Excel 匯出 txt。此指南將示範如何設定有效位數、保留有效位數，以及如何高效地將活頁簿另存為
  txt。
og_image_alt: Screenshot of Java code that demonstrates how to export txt from Excel
  while preserving significant digits
og_title: 如何使用 Java 從 Excel 匯出 txt – 完整逐步指南
schemas:
- author: Aspose
  dateModified: '2026-11-28'
  description: How to export txt from Excel with Aspose.Cells. Learn to set significant
    digits, keep significant digits, and save workbook as txt in a few steps.
  headline: How to export txt from Excel using Java and Aspose.Cells
  type: TechArticle
- description: How to export txt from Excel with Aspose.Cells. Learn to set significant
    digits, keep significant digits, and save workbook as txt in a few steps.
  name: How to export txt from Excel using Java and Aspose.Cells
  steps:
  - name: Expected output
    text: 'After execution, open `output/SigDigits.txt`. You should see:'
  - name: Exporting an entire range
    text: If you need to **export excel to txt** for a specific range rather than
      the whole sheet, set the `setRange` property on `TxtSaveOptions`.
  - name: Using a custom delimiter
    text: 'By default Aspose.Cells separates columns with a tab character. To change
      the delimiter (e.g., to a comma), use:'
  - name: Handling empty cells
    text: 'Empty cells are written as empty strings. If you prefer a placeholder such
      as `NULL`, configure:'
  - name: Large workbooks
    text: 'When dealing with worksheets that contain millions of rows, enable streaming
      to reduce memory consumption:'
  type: HowTo
tags:
- Aspose.Cells
- Java
- TXT export
- Excel automation
title: 如何使用 Java 與 Aspose.Cells 從 Excel 匯出 txt 檔
url: /zh-hant/java/excel-import-export/how-to-export-txt-from-excel-using-java-and-aspose-cells/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# 如何使用 Java 與 Aspose.Cells 從 Excel 匯出 txt

如果您需要 **如何匯出 txt** 從 Excel 工作簿，本指南提供完整解決方案。您將會看到如何設定有效位數、保留有效位數，並最終僅用幾行 Java 程式碼將工作簿儲存為 txt。

將資料匯出為純文字檔案是資料管線、舊有系統或簡易報表的常見需求。以下範例使用 Aspose.Cells for Java 函式庫，提供對 TXT 轉換過程的精細控制。完成本教學後，您將擁有一個可執行的程式，能建立 Excel 檔案、以特定的有效位數格式化數值，並將結果寫入 TXT 檔案。

## 前置條件

在開始之前，請確保您已具備：

* 已安裝 Java Development Kit 17（或更新版本）。
* 使用 Maven 或 Gradle 來管理相依性。
* 有效的 Aspose.Cells for Java 授權（免費試用版可用於評估）。
* 具備 Java 語法與 Maven 專案結構的基本認識。

## 步驟 1：設定 Maven 專案

建立新的 Maven 專案，或在現有專案中加入 Aspose.Cells 相依性。

```xml
<!-- pom.xml snippet -->
<dependencies>
    <dependency>
        <groupId>com.aspose</groupId>
        <artifactId>aspose-cells</artifactId>
        <version>24.10</version> <!-- Use the latest stable version -->
    </dependency>
</dependencies>
```

加入相依性後會下載函式庫及其傳遞性 JAR，讓您無需手動處理 JAR 即可使用 API。

## 步驟 2：建立工作簿並寫入小數值

第一段程式碼會建立新的 `Workbook` 物件、存取預設工作表，並將一個極小的數字寫入儲存格 **A1**。此數值將示範 **set significant digits** 選項如何影響輸出結果。

```java
import com.aspose.cells.*;

public class TxtExportDemo {
    public static void main(String[] args) throws Exception {
        // Create a new workbook and get the first worksheet
        Workbook workbook = new Workbook();
        Worksheet sheet = workbook.getWorksheets().get(0);

        // Put a small numeric value into cell A1
        Cell cell = sheet.getCells().get("A1");
        cell.putValue(0.000123456789);
```

`putValue` 方法會儲存原始的 double 精度數值。此時工作簿仍僅存在於記憶體中。

## 步驟 3：設定 TXT 儲存選項以保留有效位數

Aspose.Cells 提供 `TxtSaveOptions` 類別，讓您控制數字寫入純文字檔的方式。`setSignificantDigitsCount` 方法告訴匯出器 **keep significant digits**，而非使用固定小數位格式。

```java
        // Configure TXT save options
        TxtSaveOptions txtOptions = new TxtSaveOptions();
        // Retain 5 significant digits when exporting
        txtOptions.setSignificantDigitsCount(5); // keep significant digits
```

將計數設定為 `5` 代表輸出將包含原始值的前五個非零位數，無論其大小為何。這正是 **export excel to txt** 在精度重要時的核心需求。

## 步驟 4：使用已設定的選項將工作簿儲存為 txt

現在呼叫 `save` 方法，傳入目標檔案路徑與 `TxtSaveOptions` 實例。此步驟完成 **save workbook as txt** 操作。

```java
        // Save the workbook as a TXT file
        String outputPath = "output/SigDigits.txt";
        workbook.save(outputPath, txtOptions);
    }
}
```

執行程式後會在 `output` 資料夾產生名為 `SigDigits.txt` 的檔案。該檔案包含單一行：

```
0.00012346
```

請注意，數字已四捨五入至五個有效位數（`12346`），與 **step 3** 的設定相符。若將 `setSignificantDigitsCount` 改為 `3`，檔案則會顯示 `0.000123`。

## 完整範例

以下為完整的 Java 原始檔，可直接編譯與執行。無需額外程式碼。

```java
import com.aspose.cells.*;

public class TxtExportDemo {
    public static void main(String[] args) throws Exception {
        // Step 1: Create a new workbook and access the first worksheet
        Workbook workbook = new Workbook();
        Worksheet sheet = workbook.getWorksheets().get(0);

        // Step 2: Put a small numeric value into cell A1
        Cell cell = sheet.getCells().get("A1");
        cell.putValue(0.000123456789);

        // Step 3: Configure TXT save options to keep a specific number of significant digits
        TxtSaveOptions txtOptions = new TxtSaveOptions();
        txtOptions.setSignificantDigitsCount(5); // retain 5 significant digits

        // Step 4: Save the workbook as a TXT file using the configured options
        workbook.save("output/SigDigits.txt", txtOptions);
    }
}
```

### 預期輸出

執行完畢後，開啟 `output/SigDigits.txt`。您應該會看到：

```
0.00012346
```

檔案內的數值以恰好五個有效位數格式化，證明 **set significant digits** 功能如預期運作。

## 為何使用有效位數而非固定小數位？

* **資料完整性** – 某些科學或金融資料集需要在多個量級上保持相同的相對精度。固定小數位可能會截斷重要資訊或加入不必要的尾零。
* **相容性** – 讀取純文字的舊有系統通常期待以科學記號或特定精度的數字。控制有效位數即可滿足這些需求，無需後續處理。
* **可讀性** – 向最終使用者呈現資料時，較少但具意義的位數能提升清晰度。

## 常見變化與邊緣情況

### 匯出整個範圍

如果您需要 **export excel to txt** 某個特定範圍而非整張工作表，請在 `TxtSaveOptions` 上設定 `setRange` 屬性。

```java
txtOptions.setRange("A1:B10"); // only export cells A1 through B10
```

### 使用自訂分隔符號

預設情況下，Aspose.Cells 以 Tab 字元分隔欄位。若要變更分隔符號（例如改為逗號），可使用：

```java
txtOptions.setSeparator(',');
```

### 處理空白儲存格

空白儲存格會寫入空字串。若您想使用如 `NULL` 的佔位符，可這樣設定：

```java
txtOptions.setEmptyCellString("NULL");
```

### 大型工作簿

處理包含數百萬列的工作表時，請啟用串流以降低記憶體使用量：

```java
txtOptions.setEnableMemoryOptimization(true);
```

## 專業提示

* **在多次儲存時重複使用相同的 `TxtSaveOptions` 物件**，若格式規則保持不變，可避免重複建立物件。
* **驗證輸出**：將產生的 TXT 檔案重新讀入 `BufferedReader`，檢查位數。自動化測試可確保 **keep significant digits** 設定不會退化。
* **授權檔案位置** – 將 Aspose.Cells 授權檔 (`Aspose.Total.lic`) 放置於 classpath 根目錄。於建立工作簿前呼叫 `License license = new License(); license.setLicense("Aspose.Total.lic");` 以避免評估水印。

## 結論

現在您已了解如何使用 Java 與 Aspose.Cells **匯出 txt** 從 Excel 工作簿、如何 **設定有效位數**、如何在匯出檔案中 **保留有效位數**，以及如何 **將工作簿儲存為 txt**，並完整掌控輸出格式。此方法適用於單儲存格範例與大型資料集，並提供彈性以因應各種下游系統的需求。

接下來，您可以探索相關主題，例如 **export excel to csv**、**convert Excel to JSON with Aspose.Cells**，或 **apply custom number formats before export**。這些皆基於相同的 API，能進一步簡化您的資料交換工作流程。

歡迎嘗試不同的位數、分隔符號與範圍選擇，以符合專案的精確需求。祝開發順利！

## 接下來該學什麼？

以下教學涵蓋與本指南密切相關的主題，並以此為基礎。每個資源皆提供完整可執行的程式碼範例與逐步說明，協助您精通其他 API 功能，並在自己的專案中探索替代實作方式。

- [將 Excel 儲存為 txt – 完整 C# 指南：以有效位數匯出數字](/cells/english/net/converting-excel-files-to-other-formats/save-excel-as-txt-complete-c-guide-to-export-numbers-with-si/)
- [如何使用 Java 匯出 Excel 為 TXT（限制有效位數）](/cells/english/java/excel-import-export/how-to-export-excel-to-txt-with-limited-significant-digits-u/)
- [設定自訂儲存格分隔符號 – 匯出 Excel 表格為 TXT](/cells/english/java/excel-import-export/set-custom-cell-separator-export-excel-table-to-txt/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}