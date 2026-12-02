---
category: general
date: 2026-12-02
description: 如何在 Excel 中使用 Aspose.Cells Java 複製樞紐分析表。了解如何複製列、保留樞紐分析表，並有效儲存工作簿。
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to duplicate pivot
- how to copy rows
- copy rows excel workbook
- copy rows with pivot
- aspose.cells copy rows
language: zh-hant
lastmod: 2026-12-02
og_description: 如何使用 Aspose.Cells Java 複製樞紐分析表。請按照此一步一步的指南來複製列、保持樞紐分析表完整，並儲存工作簿。
og_image_alt: Screenshot showing how to duplicate pivot tables by copying rows in
  an Excel workbook
og_title: 使用 Aspose.Cells Java 複製 Excel 樞紐分析表
schemas:
- author: Aspose
  dateModified: '2026-12-02'
  description: How to duplicate pivot tables in Excel with Aspose.Cells Java. Learn
    how to copy rows, preserve pivots, and save the workbook efficiently.
  headline: How to duplicate pivot tables using Aspose.Cells Java
  type: TechArticle
- description: How to duplicate pivot tables in Excel with Aspose.Cells Java. Learn
    how to copy rows, preserve pivots, and save the workbook efficiently.
  name: How to duplicate pivot tables using Aspose.Cells Java
  steps:
  - name: Common variations
    text: '| Variation | Code snippet | When to use | |-----------|--------------|-------------|
      | Copy a different range | `worksheet.getCells().copyRows(5, 10, 50);` | When
      the pivot starts at a later row. | | Preserve original formatting only | `CopyOptions
      options = new CopyOptions(); options.setPasteType('
  - name: 1. Multiple pivot tables on the same sheet
    text: 'If the source range includes more than one pivot, `copyRows` duplicates
      **all** pivots in that range. To copy a single pivot, isolate its range first:'
  - name: 2. Large workbooks
    text: Copying thousands of rows can consume memory. Use `Workbook.setMemorySetting(MemorySetting.MEMORY_PREFERENCE)`
      to let Aspose.Cells work in a low‑memory mode.
  - name: 3. Preserving formulas that reference the original pivot
    text: 'Formulas that point to the original pivot remain unchanged. If you need
      them to reference the new pivot, adjust the formulas after copying:'
  - name: 4. When the pivot uses an external data source
    text: The duplicated pivot continues to use the same external connection. Ensure
      the connection is still valid, or recreate it using `PivotTable.setDataSource()`.
  - name: 5. Copying rows without a pivot
    text: If the source range does **not** contain a pivot, `copyRows` behaves like
      a normal row copy. This is useful when you want to **copy rows excel workbook**
      for other purposes, such as moving header rows.
  type: HowTo
- questions:
  - answer: Yes. By default Aspose.Cells copies values, formulas, formats, and merged
      cells. Use `CopyOptions` to change this behavior.
    question: Does `copyRows` also copy cell styles?
  - answer: Not directly with `copyRows`. Instead, copy the range to a `Range` object
      and then use `range.copy(anotherWorksheet.getCells())`.
    question: Can I copy rows to a different worksheet?
  - answer: 'The method overwrites existing rows starting at the destination index.
      Clear the target rows first if you need to preserve them. ## Conclusion You
      now know **how to duplicate pivot** tables in an Excel workbook by using Aspose.Cells
      Java’s `copyRows` method {{< /blocks/products/pf/tutorial-page-sect'
    question: What if the destination row already contains data?
  type: FAQPage
tags:
- Aspose.Cells
- Java
- Excel automation
- Pivot tables
title: 如何使用 Aspose.Cells Java 複製樞紐分析表
url: /zh-hant/java/excel-pivot-tables/how-to-duplicate-pivot-tables-using-aspose-cells-java/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# 如何使用 Aspose.Cells Java 複製樞紐分析表

如果您需要在 Excel 活頁簿中 **how to duplicate pivot** 表格，本指南將為您展示一個完整、可直接執行的解決方案。透過複製包含原始樞紐分析表的列，Aspose.Cells 會自動在新位置建立複製的樞紐分析表，並保留所有資料連接與格式設定。

在 Excel 中複製列時若涉及樞紐分析表可能較為複雜，但 Aspose.Cells 會為您處理底層的範圍邏輯。以下各節將說明如何 **how to copy rows**、保持樞紐分析表完整，並儲存修改後的檔案——全部使用純 Java 程式碼。

## 前置條件

- 已在 IDE 中安裝並設定 Java 17（或更新版本）。
- Aspose.Cells for Java 23.9 或更新版本。您可從 [Aspose website](https://purchase.aspose.com/) 取得。
- 一個 Excel 活頁簿（`input.xlsx`），其第一個工作表上至少包含一個樞紐分析表。
- 具備 Java 專案結構以及 Maven/Gradle 依賴管理的基本知識。

## 步驟 1：載入包含樞紐分析表的活頁簿

第一步是開啟來源活頁簿。Aspose.Cells 會將檔案讀取為 `Workbook` 物件，讓您可以存取每個工作表、儲存格與樞紐分析表。

```java
import com.aspose.cells.*;

public class CopyPivotTableTutorial {
    public static void main(String[] args) throws Exception {
        // Load the workbook that contains the pivot table
        Workbook workbook = new Workbook("YOUR_DIRECTORY/input.xlsx");
```

**為何重要：** 載入檔案會建立記憶體中的表示，因而後續如 **copy rows with pivot** 等操作皆在不改變磁碟上原始檔案的情況下執行。

## 步驟 2：存取樞紐分析表所在的工作表

大多數活頁簿會將樞紐分析表放在第一張工作表，但您也可以依索引或名稱選取任意工作表。此處我們取得第一個工作表（以 `0` 為起始索引）。

```java
        // Access the first worksheet where the pivot table resides
        Worksheet worksheet = workbook.getWorksheets().get(0);
```

**提示：** 若有多個樞紐分析表，可使用 `worksheet.getPivotTables().get(index)` 於複製列之前定位特定的樞紐分析表。

## 步驟 3：將第 0‑20 列複製至第 30 列開始（複製樞紐分析表）

`copyRows` 方法會複製整個列區塊，包含任何內嵌的樞紐分析表。以下呼叫會將第 0‑20 列複製，並在第 30 列開始插入複製品。

```java
        // Copy rows 0‑20 to start at row 30.
        // This range copy also duplicates the pivot table within the new area.
        worksheet.getCells().copyRows(0, 20, 30);
```

**運作原理：**  
- `firstRow` = 0 – 要複製的第一列索引（以 0 為起點）。  
- `totalRows` = 20 – 要複製的列數。  
- `newRowIndex` = 30 – 目標起始列。  

由於來源範圍包含樞紐分析表，Aspose.Cells 會自動在目標範圍建立新的樞紐分析表定義。這即是 **how to duplicate pivot** 的核心，無需手動重新建立樞紐快取。

### 常見變形

| Variation | Code snippet | When to use |
|-----------|--------------|-------------|
| 複製不同的範圍 | `worksheet.getCells().copyRows(5, 10, 50);` | 當樞紐分析表起始於較後的列時。 |
| 僅保留原始格式 | `CopyOptions options = new CopyOptions(); options.setPasteType(PasteType.ALL); worksheet.getCells().copyRows(0, 20, 30, options);` | 如果需要對複製內容進行細緻控制。 |
| 複製多個樞紐分析表 | Loop over `worksheet.getPivotTables()` and call `copyRows` for each pivot’s range. | 同一工作表上有多個樞紐分析表的活頁簿。 |

## 步驟 4：儲存已修改的活頁簿

完成複製操作後，將活頁簿寫回磁碟。您可以覆寫原始檔案或建立新檔案。

```java
        // Save the modified workbook with the copied pivot table
        workbook.save("YOUR_DIRECTORY/output.xlsx");
    }
}
```

**結果驗證：** 在 Excel 中開啟 `output.xlsx`。您會看到原始樞紐分析表保持不變，且在第 31 列（因為列索引從 0 開始，第 30 列即第 31 行）開始出現第二個樞紐分析表。所有資料欄位、篩選條件與計算項目皆被保留。

## 完整、可執行的範例

將上述程式碼組合起來，以下是完整的程式，您可以直接貼到 Java 類別中並立即執行：

```java
import com.aspose.cells.*;

public class CopyPivotTableTutorial {
    public static void main(String[] args) throws Exception {
        // 1️⃣ Load the workbook that contains the pivot table
        Workbook workbook = new Workbook("YOUR_DIRECTORY/input.xlsx");

        // 2️⃣ Access the first worksheet where the pivot table resides
        Worksheet worksheet = workbook.getWorksheets().get(0);

        // 3️⃣ Copy rows 0‑20 to start at row 30.
        //    This duplicates the pivot table together with its data.
        worksheet.getCells().copyRows(0, 20, 30);

        // 4️⃣ Save the modified workbook with the copied pivot table
        workbook.save("YOUR_DIRECTORY/output.xlsx");
    }
}
```

**預期輸出：**  
- `output.xlsx` 包含原始位置的樞紐分析表。  
- 第二個樞紐分析表從第 31 列開始，鏡像原始的版面配置與資料來源。  

您現在可以使用複製的樞紐分析表進行比較分析、報告不同時段的資料，或僅作為備份副本。

## 邊緣情況與最佳實踐提示

### 1. 同一工作表上的多個樞紐分析表
如果來源範圍包含多於一個樞紐分析表，`copyRows` 會複製該範圍內的 **所有** 樞紐分析表。若只想複製單一樞紐分析表，請先將其範圍獨立出來：

```java
int pivotStart = worksheet.getPivotTables().get(0).getRow();
int pivotRows = worksheet.getPivotTables().get(0).getRowCount();
worksheet.getCells().copyRows(pivotStart, pivotRows, newRow);
```

### 2. 大型活頁簿
複製數千列可能會佔用大量記憶體。可使用 `Workbook.setMemorySetting(MemorySetting.MEMORY_PREFERENCE)` 讓 Aspose.Cells 以低記憶體模式運作。

### 3. 保留引用原始樞紐分析表的公式
指向原始樞紐分析表的公式會保持不變。若需改為引用新樞紐分析表，請在複製後調整公式：

```java
worksheet.getCells().replace("\\$A\\$1", "$A$31", new ReplaceOptions(ReplaceOptions.REGEX));
```

### 4. 當樞紐分析表使用外部資料來源時
複製的樞紐分析表仍會使用相同的外部連線。請確認該連線仍然有效，或使用 `PivotTable.setDataSource()` 重新建立。

### 5. 複製不含樞紐分析表的列
若來源範圍 **不** 包含樞紐分析表，`copyRows` 會像一般的列複製一樣運作。這在您想要 **copy rows excel workbook** 用於其他目的（例如搬移標題列）時相當有用。

## 常見問答

**Q: `copyRows` 也會複製儲存格樣式嗎？**  
A: 會。預設情況下 Aspose.Cells 會複製值、公式、格式與合併儲存格。可使用 `CopyOptions` 變更此行為。

**Q: 我可以將列複製到不同的工作表嗎？**  
A: `copyRows` 無法直接做到。您可以先將範圍複製到 `Range` 物件，然後使用 `range.copy(anotherWorksheet.getCells())`。

**Q: 若目標列已經有資料怎麼辦？**  
A: 此方法會從目標索引開始覆寫現有列。若需保留目標列，請先清除它們。

## 結論

現在您已了解如何透過 Aspose.Cells Java 的 `copyRows` 方法在 Excel 活頁簿中 **how to duplicate pivot** 表格。

## 接下來該學什麼？

以下教學涵蓋與本指南緊密相關的主題，並以此為基礎。每個資源皆提供完整可執行的程式碼範例與逐步說明，協助您精通其他 API 功能，並在自己的專案中探索替代實作方式。

- [如何在 Java 中使用 Aspose.Cells 複製樞紐分析表 – 步驟指南](/cells/english/java/excel-pivot-tables/how-to-copy-pivot-table-in-java-with-aspose-cells-step-by-st/)
- [如何在 Java 中於 Excel 活頁簿之間複製樞紐分析表](/cells/english/java/excel-pivot-tables/how-to-copy-pivot-tables-between-excel-workbooks-in-java/)
- [如何使用 Aspose.Cells for Java 在 Excel 中建立樞紐分析表&#58; 完整指南](/cells/english/java/data-analysis/create-pivot-tables-excel-aspose-cells-java/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}