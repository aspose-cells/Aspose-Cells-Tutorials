---
category: general
date: 2027-01-01
description: 如何在 Java 中使用 Aspose.Cells 複製樞紐分析表。學習如何複製樞紐分析表、定義樞紐分析表範圍，以及在工作簿之間複製範圍。
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to copy pivot
- duplicate pivot table
- duplicate excel pivot
- define pivot table range
- copy range between workbooks
language: zh-hant
lastmod: 2027-01-01
og_description: 如何在 Java 中使用 Aspose.Cells 複製樞紐分析表。本指南將向您展示如何複製樞紐分析表、定義樞紐分析表範圍，以及在工作簿之間複製範圍。
og_image_alt: Screenshot showing how to copy pivot tables between Excel workbooks
  in Java
og_title: 如何在 Java 中於 Excel 工作簿之間複製樞紐分析表
schemas:
- author: Aspose
  dateModified: '2027-01-01'
  description: How to copy pivot tables in Java using Aspose.Cells. Learn to duplicate
    pivot tables, define pivot table range, and copy range between workbooks.
  headline: How to copy pivot tables between Excel workbooks in Java
  type: TechArticle
- description: How to copy pivot tables in Java using Aspose.Cells. Learn to duplicate
    pivot tables, define pivot table range, and copy range between workbooks.
  name: How to copy pivot tables between Excel workbooks in Java
  steps:
  - name: '**Loads** the source file (`source.xlsx`).'
    text: '**Loads** the source file (`source.xlsx`).'
  - name: '**Defines** the exact area that holds the pivot (`A1:G20`).'
    text: '**Defines** the exact area that holds the pivot (`A1:G20`).'
  - name: '**Creates** a brand‑new workbook to avoid cache collisions.'
    text: '**Creates** a brand‑new workbook to avoid cache collisions.'
  - name: '**Copies** the range from source to destination, preserving the pivot definition.'
    text: '**Copies** the range from source to destination, preserving the pivot definition.'
  - name: '**Saves** the result as `dest.xlsx`.'
    text: '**Saves** the result as `dest.xlsx`.'
  type: HowTo
tags:
- Java
- Aspose.Cells
- Excel automation
- Pivot tables
title: 如何在 Java 中於 Excel 工作簿之間複製樞紐分析表
url: /zh-hant/java/excel-pivot-tables/how-to-copy-pivot-tables-between-excel-workbooks-in-java/
---

# 如何在 Java 中於 Excel 活頁簿之間複製樞紐分析表

如果你需要 **how to copy pivot** 樞紐分析表從一個活頁簿複製到另一個活頁簿，本指南提供完整、可直接執行的解決方案。無論你是構建報表引擎或自動化資料整合，都能清楚看到如何在不遺失定義或格式的情況下複製樞紐分析表。

複製樞紐分析表不只是搬移原始儲存格；必須保留樞紐快取與底層範圍。以下步驟中，我們將使用 Aspose.Cells for Java 函式庫 **duplicate pivot table** 物件、**define pivot table range**，以及 **copy range between workbooks**。

## 需求環境

- Java 17 或更新版本（程式碼亦可在 JDK 8+ 上編譯）
- Aspose.Cells for Java（版本 23.10 或更新）— 在第一個程式碼區塊中加入 Maven 依賴
- 兩個 Excel 檔案：一個包含樞紐分析表的來源活頁簿，以及一個空的目標活頁簿（本教學會自動建立目標活頁簿）

## Step 1: Add Aspose.Cells to your project

```xml
<!-- pom.xml -->
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-cells</artifactId>
    <version>23.10</version>
</dependency>
```

加入此依賴後，即可使用 `Workbook`、`Worksheet` 與 `Range` 類別。建置完成後，你就可以開始撰寫 **how to copy pivot** 資料的 Java 程式碼。

## Step 2: Load the source workbook and locate the pivot table range

```java
import com.aspose.cells.*;

public class PivotCopyDemo {
    public static void main(String[] args) throws Exception {

        // Load the source workbook that already contains a pivot table
        Workbook sourceWorkbook = new Workbook("YOUR_DIRECTORY/source.xlsx");

        // Get the first worksheet (adjust the index if your pivot lives elsewhere)
        Worksheet sourceWorksheet = sourceWorkbook.getWorksheets().get(0);

        // Define the range that encloses the entire pivot table.
        // This is the essential part of "define pivot table range".
        Range pivotRange = sourceWorksheet.getCells().createRange("A1:G20");

        // -------------------------------------------------------------
        // From here we will duplicate the pivot table into a new workbook.
        // -------------------------------------------------------------
```

**為何要定義範圍**：Aspose.Cells 將樞紐分析表視為一組已分組的儲存格。透過明確建立覆蓋樞紐的 `Range`，可確保快取與欄位設定一併搬移。若省略此步驟，往往只會得到純值的複製，失去 **duplicate excel pivot** 操作的意義。

## Step 3: Create the destination workbook

```java
        // Create an empty workbook that will receive the copied pivot
        Workbook destinationWorkbook = new Workbook();
        Worksheet destinationWorksheet = destinationWorkbook.getWorksheets().get(0);
```

建立全新的活頁簿可確保目標端不會已有衝突的樞紐快取。此做法是 **duplicate pivot table** 物件最安全的方式。

## Step 4: Copy the defined range – the core of "copy range between workbooks"

```java
        // Perform the actual copy. The source range includes the pivot definition.
        destinationWorksheet.getCells().copyRange(
                pivotRange,
                destinationWorksheet.getCells().createRange("A1")
        );

        // Save the new workbook
        destinationWorkbook.save("YOUR_DIRECTORY/dest.xlsx");
    }
}
```

`copyRange` 方法會複製 `pivotRange` 內的所有內容，包含樞紐快取、欄位設定與格式。呼叫此方法後，目標活頁簿將擁有一個 **duplicate excel pivot**，其行為與原始檔案完全相同。

### 程式碼執行流程說明

1. **載入**來源檔案 (`source.xlsx`).  
2. **定義**包含樞紐的精確區域 (`A1:G20`).  
3. **建立**全新活頁簿以避免快取衝突.  
4. **複製**來源至目標的範圍，保留樞紐定義.  
5. **儲存**結果為 `dest.xlsx`.

## Step 5: Verify the duplicated pivot

在 Excel 中開啟 `dest.xlsx`：

- 樞紐分析表出現在第一個工作表的 `A1` 儲存格。  
- 重新整理樞紐後，資料來源與原始檔相同。  
- 格式（欄寬、數字格式）保持不變。

若需複製多個樞紐，請以適當的範圍地址重複 **Step 2**，並對每個範圍呼叫 `copyRange`。

## Handling common edge cases

| Situation | How to address it |
|-----------|-------------------|
| **樞紐使用外部資料來源** | 複製後，呼叫 `pivotTable.refresh()` 重新建立連結，或使用 `pivotTable.setDataSource("Sheet1!A1:D100")` 手動設定資料來源。 |
| **多個工作表包含相關樞紐** | 為每個來源工作表建立對應的目標工作表，然後將範圍複製至相符的工作表。 |
| **保留切片器或時間軸** | 切片器是獨立物件；可使用 `destinationWorksheet.getShapes().addCopy(sourceWorksheet.getShapes().get(i))` 進行複製。 |
| **大型活頁簿（> 10 MB）** | 在載入前使用 `WorkbookSettings.setMemorySetting(MemorySetting.MEMORY_PREFERENCE)` 以降低記憶體壓力。 |

這些變化確保你的 **duplicate excel pivot** 邏輯在實務情境中保持穩健。

## Pro tip: Use named ranges for future‑proof copying

與其硬編碼 "A1:G20"，不如在來源活頁簿中定義命名範圍（例如 `PivotArea`），然後透過以下方式取得：

```java
Name pivotName = sourceWorkbook.getWorksheets().getNames().get("PivotArea");
Range pivotRange = pivotName.getRange();
```

命名範圍會自動調整，讓你的 **how to copy pivot** 程式碼無需更改即可保持有效。

## Full, runnable example

```java
import com.aspose.cells.*;

public class PivotCopyDemo {
    public static void main(String[] args) throws Exception {

        // 1️⃣ Load the source workbook containing the pivot table
        Workbook sourceWorkbook = new Workbook("YOUR_DIRECTORY/source.xlsx");
        Worksheet sourceWorksheet = sourceWorkbook.getWorksheets().get(0);

        // 2️⃣ Define the range that includes the pivot table (define pivot table range)
        Range pivotRange = sourceWorksheet.getCells().createRange("A1:G20");

        // 3️⃣ Create a fresh destination workbook
        Workbook destinationWorkbook = new Workbook();
        Worksheet destinationWorksheet = destinationWorkbook.getWorksheets().get(0);

        // 4️⃣ Copy the defined range – this is the core of copy range between workbooks
        destinationWorksheet.getCells().copyRange(
                pivotRange,
                destinationWorksheet.getCells().createRange("A1")
        );

        // 5️⃣ Save the result
        destinationWorkbook.save("YOUR_DIRECTORY/dest.xlsx");

        System.out.println("Pivot table successfully duplicated!");
    }
}
```

執行程式會印出 *“Pivot table successfully duplicated!”*，並產生包含原始樞紐完整副本的 `dest.xlsx`。此完整程式碼片段滿足 **how to copy pivot** 的需求，且不需任何外部腳本。

## Conclusion

現在你已了解如何在 Java 中於 Excel 活頁簿之間 **how to copy pivot** 樞紐分析表。透過 **defining the pivot table range**、使用 **copy range between workbooks**，並儲存結果，即可建立可靠的 **duplicate pivot table** 工作流程。接下來你可以：

- 擴充腳本以處理多個樞紐或多個工作表。  
- 加入切片器複製以提升互動性。  
- 在批次工作中自動化此流程，以整合數十份報表。

歡迎嘗試上述變化，並在留言區分享你的成功案例。祝開發愉快！

## 接下來該學什麼？

以下教學涵蓋與本指南技術密切相關的主題，並以完整可執行的程式碼範例與逐步說明，協助你掌握更多 API 功能，並在專案中探索其他實作方式。

- [在活頁簿之間複製樞紐分析表 – 步驟說明 Java 指南](/cells/english/java/excel-pivot-tables/copy-pivot-table-between-workbooks-step-by-step-java-guide/)
- [如何使用 Aspose.Cells Java 複製樞紐分析表](/cells/english/java/excel-pivot-tables/how-to-duplicate-pivot-tables-using-aspose-cells-java/)
- [如何在 Java 中於工作表之間複製樞紐分析表](/cells/english/java/excel-pivot-tables/how-to-copy-a-pivot-table-between-worksheets-in-java/)