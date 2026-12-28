---
category: general
date: 2026-12-28
description: 如何在 Java 中使用 Aspose.Cells 複製範圍。了解如何匯出選取的儲存格、複製 Excel 儲存格，以及在工作簿之間複製工作表資料。
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to copy range
- export selected cells
- copy excel cells
- copy range between workbooks
- duplicate worksheet data
language: zh-hant
lastmod: 2026-12-28
og_description: 如何在 Java 中使用 Aspose.Cells 複製範圍。本指南將示範如何匯出選取的儲存格、複製 Excel 儲存格，以及在不同活頁簿之間複製工作表資料。
og_image_alt: Screenshot of Java code that copies a range of cells between Excel workbooks
og_title: 如何在 Java 中複製範圍 – 完整 Aspose.Cells 教程
schemas:
- author: Aspose
  dateModified: '2026-12-28'
  description: How to copy range in Java with Aspose.Cells. Learn to export selected
    cells, copy excel cells, and duplicate worksheet data between workbooks.
  headline: How to copy range in Java using Aspose.Cells – step‑by‑step guide
  type: TechArticle
- description: How to copy range in Java with Aspose.Cells. Learn to export selected
    cells, copy excel cells, and duplicate worksheet data between workbooks.
  name: How to copy range in Java using Aspose.Cells – step‑by‑step guide
  steps:
  - name: Load the source workbook
    text: '```java import com.aspose.cells.*;'
  - name: Define the range you want to export selected cells
    text: '```java private static Range getSourceRange(Workbook source, String address)
      { // Access the first worksheet (index 0) – adjust if you need a different sheet.
      Worksheet sheet = source.getWorksheets().get(0); // Create a Range object that
      covers the address you specify. return sheet.getCells().create'
  - name: Copy the range to a new workbook
    text: '```java private static Workbook copyRangeToNewWorkbook(Range sourceRange)
      throws Exception { // Create an empty workbook that will receive the copied
      data. Workbook dest = new Workbook(); // Add a new worksheet named "Copy". The
      default sheet can be removed if you prefer. Worksheet destSheet = dest.'
  - name: Save the destination workbook
    text: '```java private static void saveDestination(Workbook dest, String outPath)
      throws Exception { // Saves the workbook in XLSX format. You can change the
      format by using a different extension. dest.save(outPath); } ```'
  - name: Full working example
    text: 'Putting the pieces together yields a concise program that demonstrates
      **copy range between workbooks**:'
  - name: Copying merged cells
    text: Merged cells are part of the range metadata. The `copyRange` call automatically
      reproduces the merge information. If you later need to unmerge them, call `destSheet.getCells().unmerge()`
      on the relevant area.
  - name: Preserving conditional formatting
    text: Conditional formatting rules attached to the source range travel with the
      copy operation. No extra code is required, but be aware that rules referencing
      external ranges may need adjustment after the copy.
  - name: Working with large files
    text: 'When copying ranges from workbooks larger than 100 MB, consider enabling
      **memory‑optimized loading**:'
  - name: Copying between different file formats
    text: Aspose.Cells supports XLS, XLSX, CSV, and ODS. The same code works; just
      change the file extensions in the `save` call. For CSV output, use `dest.save("out.csv",
      SaveFormat.CSV);`.
  type: HowTo
- questions:
  - answer: '`copyRange` works on a single worksheet at a time. To copy across sheets,
      repeat the process for each sheet and adjust the destination address accordingly.'
    question: Can I copy a range that spans multiple worksheets?
  - answer: The `copyRange` method overwrites any existing cells in the target area.
      If you need to preserve existing data, choose a destination address that does
      not intersect with populated cells.
    question: What if the destination workbook already contains data?
  - answer: 'Charts are not copied by `copyRange`. To duplicate charts, you must copy
      the entire worksheet (`sourceWorksheet.copy(destinationWorksheet)`) or recreate
      the chart programmatically. ## Recap You now know **how to copy range** in Java
      with Aspose.Cells, how to **export selected cells**, how to **copy '
    question: Does this approach keep chart objects linked to the copied cells?
  type: FAQPage
tags:
- Aspose.Cells
- Java
- Excel automation
title: 在 Java 中使用 Aspose.Cells 複製範圍 – 逐步教學
url: /zh-hant/java/range-management/how-to-copy-range-in-java-using-aspose-cells-step-by-step-gu/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# 如何在 Java 中使用 Aspose.Cells 複製範圍 – 步驟說明指南

如果您需要在 Java 應用程式中 **複製範圍**，本教學提供即時可執行的解決方案。您將會看到如何從一個活頁簿匯出選取的儲存格、將 Excel 儲存格複製到另一個檔案，並保持公式與格式不變。

此範例使用 Aspose.Cells for Java 23.12（最新穩定版）執行。無需額外的第三方函式庫，程式碼可在任何 Java 11+ 執行環境上運行。

## 前置條件

在開始之前，請確保您已具備：

* 已安裝 Java 11 或更新版本。
* Maven 3.6+（或其他建置工具）用於管理相依性。
* 如 IntelliJ IDEA 或 Eclipse 等 IDE – 任何能編譯 Java 程式碼的編輯器皆可。

將 Aspose.Cells 相依性加入您的 `pom.xml`：

```xml
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-cells</artifactId>
    <version>23.12</version>
    <classifier>jdk17</classifier> <!-- use jdk11 if you run on Java 11 -->
</dependency>
```

> **小技巧：** 如果您偏好使用 Gradle，等效的設定為 `implementation "com.aspose:aspose-cells:23.12"`。

## 在 Java 中複製範圍的步驟（核心流程）

此流程包含三個邏輯階段：

1. 載入來源活頁簿。
2. 定義並複製目標範圍。
3. 儲存目標活頁簿。

每個階段皆封裝於獨立的方法中，方便在更大型的專案中重複使用此邏輯。

### 步驟 1：載入來源活頁簿

```java
import com.aspose.cells.*;

public class RangeCopyDemo {

    private static Workbook loadSource(String path) throws Exception {
        // Loads the source Excel file from the given file system location.
        return new Workbook(path);
    }
}
```

*為什麼這很重要*：載入活頁簿會在記憶體中建立所有工作表、樣式與公式的表示。Aspose.Cells 只會解析檔案一次，之後的操作因此相當快速。

### 步驟 2：定義要匯出的儲存格範圍

```java
private static Range getSourceRange(Workbook source, String address) {
    // Access the first worksheet (index 0) – adjust if you need a different sheet.
    Worksheet sheet = source.getWorksheets().get(0);
    // Create a Range object that covers the address you specify.
    return sheet.getCells().createRange(address);
}
```

您可以傳入任意 A1 形式的地址，例如 `"A1:G20"` 或 `"B2:D5"`。此方法適用於 **複製 Excel 儲存格**，可處理包含公式、合併儲存格或樞紐分析表的範圍，並保留底層資料結構。

### 步驟 3：將範圍複製至新活頁簿

```java
private static Workbook copyRangeToNewWorkbook(Range sourceRange) throws Exception {
    // Create an empty workbook that will receive the copied data.
    Workbook dest = new Workbook();
    // Add a new worksheet named "Copy". The default sheet can be removed if you prefer.
    Worksheet destSheet = dest.getWorksheets().add("Copy");
    // Perform the actual copy. The destination address "A1" marks the top‑left corner.
    destSheet.getCells().copyRange(sourceRange, "A1");
    return dest;
}
```

`copyRange` 方法會複製 **工作表資料的副本**，包括儲存格值、公式、格式與註解。若來源範圍包含樞紐分析表，樞紐快取亦會一併轉移，使目標活頁簿能正確重新計算。

### 步驟 4：儲存目標活頁簿

```java
private static void saveDestination(Workbook dest, String outPath) throws Exception {
    // Saves the workbook in XLSX format. You can change the format by using a different extension.
    dest.save(outPath);
}
```

### 完整範例程式

將上述程式碼組合起來，可得到一個簡潔的範例程式，示範 **在活頁簿之間複製範圍**：

```java
import com.aspose.cells.*;

public class RangeCopyDemo {

    public static void main(String[] args) throws Exception {
        // Adjust these paths to match your environment.
        String sourcePath = "YOUR_DIRECTORY/source.xlsx";
        String destinationPath = "YOUR_DIRECTORY/copied.xlsx";

        // 1. Load the source workbook.
        Workbook sourceWorkbook = loadSource(sourcePath);

        // 2. Define the range you want to copy (including any pivot tables).
        Range sourceRange = getSourceRange(sourceWorkbook, "A1:G20");

        // 3. Copy the range into a new workbook.
        Workbook destinationWorkbook = copyRangeToNewWorkbook(sourceRange);

        // 4. Save the result.
        saveDestination(destinationWorkbook, destinationPath);

        System.out.println("Range copied successfully to " + destinationPath);
    }

    private static Workbook loadSource(String path) throws Exception {
        return new Workbook(path);
    }

    private static Range getSourceRange(Workbook source, String address) {
        Worksheet sheet = source.getWorksheets().get(0);
        return sheet.getCells().createRange(address);
    }

    private static Workbook copyRangeToNewWorkbook(Range sourceRange) throws Exception {
        Workbook dest = new Workbook();
        Worksheet destSheet = dest.getWorksheets().add("Copy");
        destSheet.getCells().copyRange(sourceRange, "A1");
        return dest;
    }

    private static void saveDestination(Workbook dest, String outPath) throws Exception {
        dest.save(outPath);
    }
}
```

**預期輸出**

執行程式後會印出：

```
Range copied successfully to YOUR_DIRECTORY/copied.xlsx
```

`copied.xlsx` 檔案現在包含一個名為 **Copy** 的工作表，內含與原始 `source.xlsx` 中 `"A1:G20"` 區塊完全相同的資料、格式與公式。

## 處理常見變化與邊緣案例

### 複製合併儲存格

合併儲存格屬於範圍的中繼資料。`copyRange` 呼叫會自動重建合併資訊。若之後需要取消合併，可在相關區域呼叫 `destSheet.getCells().unmerge()`。

### 保留條件格式

套用於來源範圍的條件格式規則會隨複製操作一起搬移。無需額外程式碼，但請留意若規則參照了外部範圍，可能需要在複製後進行調整。

### 處理大型檔案

若要從超過 100 MB 的活頁簿複製範圍，建議啟用 **記憶體最佳化載入**：

```java
LoadOptions opts = new LoadOptions(LoadOptions.XLSX);
opts.setMemorySetting(LoadOptions.MemorySetting.MEMORY_PREFERENCE);
Workbook largeWorkbook = new Workbook("bigfile.xlsx", opts);
```

### 在不同檔案格式之間複製

Aspose.Cells 支援 XLS、XLSX、CSV 與 ODS。相同程式碼即可使用，只需在 `save` 呼叫中更改檔案副檔名。若要輸出為 CSV，請使用 `dest.save("out.csv", SaveFormat.CSV);`。

## 常見問題

**問：我可以複製跨越多個工作表的範圍嗎？**  
答：`copyRange` 一次只能作用於單一工作表。若需跨工作表複製，請對每張工作表分別執行此程序，並相應調整目標地址。

**問：如果目標活頁簿已經有資料該怎麼辦？**  
答：`copyRange` 方法會覆寫目標區域內的任何現有儲存格。若需保留現有資料，請選擇不與已填寫儲存格重疊的目標地址。

**問：此方法會保留與複製儲存格相關聯的圖表物件嗎？**  
答：`copyRange` 不會複製圖表。若要複製圖表，必須複製整個工作表（`sourceWorksheet.copy(destinationWorksheet)`）或以程式方式重新建立圖表。

## 重點回顧

現在您已了解如何在 Java 中使用 Aspose.Cells **複製範圍**、如何 **匯出選取的儲存格**、如何在保留公式與格式的情況下 **複製 Excel 儲存格**，以及如何在活頁簿之間 **複製工作表資料**。完整且可執行的範例可直接放入任何 Java 專案中使用。

## 往後步驟

* 探索使用 `sourceWorksheet.copy(destinationWorksheet)` 於整張工作表上 **在活頁簿之間複製範圍**。
* 嘗試以 `SaveFormat.CSV` 或 `SaveFormat.PDF` 將複製的範圍匯出為 CSV 或 PDF。
* 將此邏輯整合至 Web 服務，**接受上傳的 Excel 檔案** 並回傳 **已過濾的活頁簿**。

歡迎隨意嘗試不同的範圍地址、活頁簿格式與錯誤處理策略。若遇到本教學未涵蓋的情況，請參考 Aspose.Cells API 文件，裡面有關於進階複製選項的詳細說明。祝開發順利！

## 接下來該學什麼？

以下教學涵蓋與本指南緊密相關的主題，並以此為基礎延伸技術。每篇資源皆提供完整可執行的程式碼範例與逐步說明，協助您精通更多 API 功能，並在自己的專案中探索其他實作方式。

- [如何在 Java 中於 Excel 活頁簿之間複製儲存格](/cells/english/java/workbook-operations/how-to-copy-cells-between-excel-workbooks-in-java/)
- [使用 Aspose.Cells 建立新工作表並複製 Excel 範圍](/cells/english/java/range-management/create-new-worksheet-and-copy-excel-range-with-aspose-cells/)
- [如何在 Java 中使用 Aspose.Cells 將 Excel 範圍匯出為圖片](/cells/english/java/images-shapes/how-to-export-excel-range-as-image-in-java-with-aspose-cells/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}