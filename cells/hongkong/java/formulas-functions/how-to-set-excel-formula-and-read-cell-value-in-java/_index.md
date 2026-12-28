---
category: general
date: 2026-12-28
description: 設定 Excel 公式於 Java（使用 Aspose.Cells），讀取儲存格值，並列印 Excel 儲存格輸出。學習撰寫陣列公式及展開陣列
  Excel 範例。
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- set excel formula
- read cell value
- print excel cell
- write array formula
- expand array excel
language: zh-hant
lastmod: 2026-12-28
og_description: 設定 Excel 公式於 Java，讀取儲存格值並列印 Excel 儲存格結果。本教學說明如何編寫陣列公式以及使用 Aspose.Cells
  展開陣列 Excel。
og_image_alt: Screenshot showing set Excel formula result in Java console
og_title: 在 Java 中設定 Excel 公式 – 完整讀取與列印儲存格指南
schemas:
- author: Aspose
  dateModified: '2026-12-28'
  description: Set Excel formula in Java with Aspose.Cells, read cell value, and print
    Excel cell output. Learn to write array formula and expand array Excel examples.
  headline: How to set Excel formula and read cell value in Java
  type: TechArticle
- description: Set Excel formula in Java with Aspose.Cells, read cell value, and print
    Excel cell output. Learn to write array formula and expand array Excel examples.
  name: How to set Excel formula and read cell value in Java
  steps:
  - name: Create a workbook.
    text: Create a workbook.
  - name: '**Set Excel formula** (`EXPAND`) in a target cell.'
    text: '**Set Excel formula** (`EXPAND`) in a target cell.'
  - name: Recalculate the worksheet.
    text: Recalculate the worksheet.
  - name: '**Read cell value** and display it.'
    text: '**Read cell value** and display it.'
  type: HowTo
tags:
- Java
- Aspose.Cells
- Excel automation
title: 如何在 Java 中設定 Excel 公式並讀取儲存格值
url: /zh-hant/java/formulas-functions/how-to-set-excel-formula-and-read-cell-value-in-java/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# 如何在 Java 中設定 Excel 公式並讀取儲存格值

如果您需要 **在 Java 程式碼中設定 Excel 公式**，本指南將示範如何使用 Aspose.Cells 完成。您還將學會 **讀取儲存格值**、**列印 Excel 儲存格** 內容，以及使用 `EXPAND` 函式 **寫入陣列公式**——這是 **展開陣列 Excel** 計算的常見方式。

在以下各節中，我們會一步步說明，從建立工作簿到顯示最終結果，讓您可以直接將完整、可執行的程式碼複製貼上到專案中。

## 前置條件

在開始之前，請確保您已具備：

* Java 17 或更新版本（程式碼可在任何近期的 JDK 上編譯）
* Aspose.Cells for Java 23.9 或更新版本 – 從 [Aspose 官方網站](https://purchase.aspose.com/) 下載
* 如 IntelliJ IDEA、Eclipse 或 VS Code 等開發環境

本教學不需要額外的 Maven 或 Gradle 設定，我們將使用簡單的 `classpath` 執行方式。

## 步驟 1：建立工作簿並存取第一個工作表

首先必須在全新的工作簿上 **設定 Excel 公式**。建立工作簿可提供乾淨的畫布，讓您在不影響既有檔案的情況下安全測試公式。

```java
import com.aspose.cells.*;

public class SetExcelFormulaExample {
    public static void main(String[] args) throws Exception {
        // 1️⃣ Create a new workbook (in‑memory) and get the first worksheet
        Workbook workbook = new Workbook();                 // empty workbook
        Worksheet worksheet = workbook.getWorksheets().get(0);
        Cells cells = worksheet.getCells();
```

*為什麼重要*：`Workbook` 是所有 Excel 操作的入口點。使用記憶體中的工作簿可避免 I/O 開銷，同時測試公式。

## 步驟 2：使用 EXPAND 函式寫入陣列公式

現在我們 **寫入陣列公式**，將靜態陣列 `{1,2,3}` 展開為 5 列 1 欄的範圍。`EXPAND` 函式屬於 Excel 的動態陣列引擎，非常適合程式化產生資料。

```java
        // 2️⃣ Set the formula that expands an array and place it in cell A1
        cells.get("A1").setFormula("=EXPAND({1,2,3},5,1)"); // write array formula
```

*說明*：  
* `EXPAND(array, rows, columns)` 告訴 Excel 取給定的陣列，並填滿指定大小的格子。  
* `{1,2,3}` 為文字陣列；`5` 列 `1` 欄會產生垂直清單：1、2、3、0、0（空白儲存格在以字串讀取時會顯示為 0）。

## 步驟 3：重新計算工作表以評估公式

Aspose.Cells 不會在設定公式後自動計算。必須手動觸發一次計算。

```java
        // 3️⃣ Force calculation so the EXPAND formula is evaluated
        cells.calculate();   // recalculate the worksheet
```

*原因*：若未呼叫此方法，儲存格仍只保存公式文字，之後的 **讀取儲存格值** 會回傳未計算的表達式。

## 步驟 4：讀取儲存格值並列印 Excel 儲存格

最後，我們 **讀取 `A1` 的儲存格值**，並 **列印 Excel 儲存格** 結果到主控台。此步驟證明公式已成功評估。

```java
        // 4️⃣ Retrieve the calculated value from A1 and print it
        String result = cells.get("A1").getStringValue(); // read cell value
        System.out.println("Result in A1: " + result);    // print excel cell
    }
}
```

執行程式後，您應該會看到：

```
Result in A1: 1
```

只有展開陣列的第一個元素會出現在 `A1`；其餘列 (`A2`‑`A5`) 保存其他值。您可以以相同方式取得 `A2`‑`A5` 以驗證結果。

## 完整原始碼（可直接複製）

```java
import com.aspose.cells.*;

public class SetExcelFormulaExample {
    public static void main(String[] args) throws Exception {
        // Step 1 – create workbook and worksheet
        Workbook workbook = new Workbook();
        Worksheet worksheet = workbook.getWorksheets().get(0);
        Cells cells = worksheet.getCells();

        // Step 2 – write array formula that expands {1,2,3} to 5 rows, 1 column
        cells.get("A1").setFormula("=EXPAND({1,2,3},5,1)");

        // Step 3 – calculate the worksheet so the formula takes effect
        cells.calculate();

        // Step 4 – read the evaluated value and print it
        String result = cells.get("A1").getStringValue(); // read cell value
        System.out.println("Result in A1: " + result);    // print excel cell
    }
}
```

### 預期輸出

```
Result in A1: 1
```

若查詢 `A2` 至 `A5`，分別會得到 `2`、`3`、`0`、`0`。

## 常見問題與最佳實踐

| 問題 | 為什麼會發生 | 解決方式 |
|------|--------------|----------|
| **公式未被計算** | 忘記呼叫 `cells.calculate()`，導致儲存格只保留原始公式字串。 | 設定公式後務必呼叫 `calculate()`。 |
| **陣列維度不正確** | 提供的列數小於來源陣列長度，會截斷資料。 | 確認 `rows` 參數 ≥ 陣列元素數量。 |
| **讀取錯誤的資料型別** | 在純文字儲存格上使用 `getDoubleValue()` 會拋出例外。 | 以一般讀取使用 `getStringValue()`，或僅在確定儲存格為數值時才使用 `getDoubleValue()`。 |
| **缺少 Aspose.Cells JAR** | 若類庫未加入 classpath，程式將無法編譯。 | 將 `aspose-cells-23.9.jar` 加入專案的建置路徑或 Maven/Gradle 依賴中。 |

## 延伸範例

您可以輕鬆將此模式套用到其他情境：

* **寫入多儲存格陣列公式** – 在範圍左上角儲存格設定公式，讓 `EXPAND` 自動填滿其餘格子。  
* **讀取整個展開範圍** – 迴圈 `cells.getRows().get(i).get("A"+i)` 以收集所有值。  
* **匯出為實體 .xlsx 檔案** – 計算完成後呼叫 `workbook.save("output.xlsx");` 以持久化結果。

這些延伸讓您能構建完整的 Excel 自動化流程，同時保持核心步驟——**設定 Excel 公式**、**讀取儲存格值**、**列印 Excel 儲存格**——不變。

## 結論

現在您已掌握從 Java **設定 Excel 公式**、使用 `EXPAND` **寫入陣列公式**、**讀取儲存格值**，以及 **列印 Excel 儲存格** 輸出的完整端對端解決方案。示例展示了關鍵工作流程：

1. 建立工作簿。  
2. 在目標儲存格中 **設定 Excel 公式**（`EXPAND`）。  
3. 重新計算工作表。  
4. **讀取儲存格值** 並顯示。

接下來您可以探索更進階的函式、處理更大資料集，或將此邏輯整合至 Web 服務、批次工作或桌面工具中。祝開發順利！

## 接下來該學什麼？

以下教學與本指南緊密相關，能進一步深化您所學的技巧。每篇資源皆提供完整可執行的程式碼範例與逐步說明，協助您掌握更多 API 功能，並在專案中探索替代實作方式。

- [Read Excel File Java – Master Workbook Cell Manipulation with Aspose.Cells](/cells/english/java/cell-operations/aspose-cells-java-workbook-cell-manipulation/)
- [Sort Unique Values Excel – Complete Java Guide to Set Array Formulas](/cells/english/java/formulas-functions/sort-unique-values-excel-complete-java-guide-to-set-array-fo/)
- [Mastering Aspose.Cells Java: How to interrupt formula calculation in Excel](/cells/english/java/calculation-engine/master-aspose-cells-java-interrupt-formula-calculation-workbook/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}