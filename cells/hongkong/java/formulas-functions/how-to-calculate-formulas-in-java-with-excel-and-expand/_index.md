---
category: general
date: 2027-01-01
description: 學習如何在 Java 中計算公式，方法是建立 Excel 活頁簿、在 Excel 中設定公式，並使用 EXPAND 函數處理動態陣列。
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to calculate formulas
- set formula in excel
- add formula to cell
- how to use expand
- create excel workbook java
language: zh-hant
lastmod: 2027-01-01
og_description: 如何在 Java 中計算公式？本指南將向您展示如何建立 Excel 活頁簿、在 Excel 中設定公式，以及使用 EXPAND 函數處理動態陣列。
og_image_alt: Screenshot showing how to calculate formulas in Java with EXPAND
og_title: 如何在 Java 中使用 Excel 及 EXPAND 計算公式
schemas:
- author: Aspose
  dateModified: '2027-01-01'
  description: Learn how to calculate formulas in Java by creating an Excel workbook,
    setting a formula in Excel, and using the EXPAND function for dynamic arrays.
  headline: How to calculate formulas in Java with Excel and EXPAND
  type: TechArticle
- description: Learn how to calculate formulas in Java by creating an Excel workbook,
    setting a formula in Excel, and using the EXPAND function for dynamic arrays.
  name: How to calculate formulas in Java with Excel and EXPAND
  steps:
  - name: Expected output
    text: '``` Expanded values from A1:C5: 42 42 42 42 42 42 42 42 42 42 42 42 42
      42 42 ```'
  - name: Does `EXPAND` work on older Excel versions?
    text: '`EXPAND` is part of the dynamic‑array functions introduced in Office 365.
      If you open the generated file in Excel 2016 or earlier, the cell will display
      `#NAME?`. The calculation in Java still succeeds because Aspose.Cells implements
      the function internally.'
  - name: What if I need a different size?
    text: Change the second and third arguments of `EXPAND`. For example, `=EXPAND(B1,2,4)`
      creates a 2‑row by 4‑column block. The same Java code works; only the formula
      string changes.
  - name: Can I expand a range instead of a single cell?
    text: Yes. Use
  type: HowTo
tags:
- Java
- Excel
- Aspose.Cells
- Formulas
title: 如何在 Java 中使用 Excel 與 EXPAND 計算公式
url: /zh-hant/java/formulas-functions/how-to-calculate-formulas-in-java-with-excel-and-expand/
---

# 如何在 Java 中使用 Excel 和 EXPAND 計算公式

如果您需要在 Java 中 **如何計算公式**，本指南提供完整且可執行的解決方案。您將建立一個 Excel 活頁簿，**在 Excel 中設定公式**，並查看 `EXPAND` 函數的結果——全部在 Java 程式碼中完成。

從 Java 操作 Excel 是報表、資料驗證或自動化試算表產生的常見需求。完成本教學後，您將能夠 **在儲存格加入公式** A1，讓引擎計算，並讀回展開的陣列。

## 前置條件

- Java 17 或更新版本（程式碼可在較早版本編譯，但 Java 17 為目前的長期支援版）
- 用於相依管理的 Maven 或 Gradle
- Aspose.Cells for Java 函式庫的副本（免費試用版或授權版）
- 具備 Java 語法與 Excel 公式的基本認識

> **專業提示：** Aspose.Cells 支援完整的 Excel 計算引擎，包括 Excel 365 中推出的動態陣列 `EXPAND` 函數。若您的目標是較舊的 Excel 版本，請考慮改用傳統函數。

## 步驟 1：在 Java 中建立 Excel 活頁簿  

首先，您必須 **建立 Excel 活頁簿的 Java 程式碼** 的第一步是實例化 `Workbook` 類別。此物件在記憶體中代表整個 .xlsx 檔案。

```java
import com.aspose.cells.*;

public class ExpandFormulaDemo {
    public static void main(String[] args) throws Exception {
        // Step 1: Create a new workbook
        Workbook workbook = new Workbook();

        // The workbook now contains a default worksheet (index 0)
        // Continue with the next steps...
```

建立活頁簿後，您將得到一個全新的空白工作表，您可以以程式方式 **在 Excel 中設定公式** 儲存格。

## 步驟 2：存取第一個工作表  

大多數範例使用第一張工作表，但您也可以依名稱或索引取得任何工作表。

```java
        // Step 2: Access the first worksheet (index 0)
        Worksheet worksheet = workbook.getWorksheets().get(0);
```

`Worksheet` 物件提供 `Cells` 集合，您可以在此 **在儲存格加入公式** 物件。

## 步驟 3：填入來源資料（可選）  

`EXPAND` 需要來源值才能展開。讓我們在 **B1** 放入一個簡單的數字。

```java
        // Optional: put a source value in B1
        worksheet.getCells().get("B1").putValue(42);
```

您也可以填滿一個範圍的多個值；`EXPAND` 會將來源值複製到所請求的維度。

## 步驟 4：在儲存格中設定 EXPAND 公式  

現在我們在儲存格 A1 **在 Excel 中設定公式**。此公式會將 B1 的值展開為 5 列 3 欄的陣列。

```java
        // Step 4: Set a formula that uses the EXPAND function
        // The formula expands the array from cell B1 to a 5‑row by 3‑column range
        worksheet.getCells().get("A1").setFormula("=EXPAND(B1,5,3)");
```

字串 `=EXPAND(B1,5,3)` 完全遵循 Excel 語法，因此 **如何使用 expand** 只需要傳入正確的參數即可。

## 步驟 5：重新計算活頁簿  

當您在記憶體中操作檔案時，Excel 不會自動計算公式。必須明確觸發計算引擎。

```java
        // Step 5: Recalculate the workbook so the formula is evaluated
        workbook.calculateFormula();
```

呼叫此方法後，展開範圍的值會儲存在工作表的儲存格中，隨時可讀回。

## 步驟 6：讀取展開結果  

為了驗證公式正確計算，遍歷目標範圍並列印每個值。

```java
        // Step 6: Read and display the expanded array (A1:C5)
        System.out.println("Expanded values from A1:C5:");
        for (int row = 0; row < 5; row++) {          // 5 rows
            for (int col = 0; col < 3; col++) {      // 3 columns
                Cell cell = worksheet.getCells().get(row, col);
                System.out.print(cell.getStringValue() + "\t");
            }
            System.out.println();
        }

        // Optional: save the workbook to verify in Excel
        workbook.save("ExpandDemo.xlsx");
    }
}
```

### 預期輸出

```
Expanded values from A1:C5:
42	42	42	
42	42	42	
42	42	42	
42	42	42	
42	42	42	
```

`A1:C5` 區塊的全部 15 個儲存格皆包含來源值 **42**，證實 `EXPAND` 函數如預期運作。

## 為何每個步驟都很重要

| Step | Reason |
|------|--------|
| **建立活頁簿** | 提供 .xlsx 檔案的記憶體內表示；若沒有它，您就無法 **在儲存格加入公式**。 |
| **存取工作表** | 讓您能針對特定工作表；預設工作表對大多數示範已足夠。 |
| **填入來源資料** | `EXPAND` 需要來源；使用單一儲存格可讓範例聚焦於公式本身。 |
| **設定公式** | 這是涉及動態陣列的 **如何計算公式** 的核心。 |
| **重新計算** | Aspose.Cells 不會自動計算；呼叫 `calculateFormula()` 可確保引擎計算每個公式，包括 `EXPAND`。 |
| **讀取結果** | 驗證計算結果，並示範如何 **在 Excel 中設定公式**，再取得計算後的值。 |

## 常見問題與邊緣案例

### `EXPAND` 在較舊的 Excel 版本上是否可用？

`EXPAND` 為 Office 365 引入的動態陣列函數之一。若在 Excel 2016 或更早版本開啟產生的檔案，該儲存格會顯示 `#NAME?`。Java 端的計算仍會成功，因為 Aspose.Cells 於內部實作了此函數。

### 若需要不同的尺寸該怎麼辦？

更改 `EXPAND` 的第二與第三個參數。例如，`=EXPAND(B1,2,4)` 會產生 2 列 4 欄的區塊。Java 程式碼保持不變，僅公式字串會改變。

### 能否展開一個範圍而非單一儲存格？

Yes. Use

## 接下來該學什麼？

以下教學涵蓋與本指南密切相關的主題，並以此為基礎。每個資源皆提供完整可執行的程式碼範例與逐步說明，協助您精通更多 API 功能，並在自己的專案中探索替代實作方式。

- [Java 中的動態陣列公式：建立 Excel 活頁簿並計算所有公式](/cells/english/java/calculation-engine/dynamic-array-formulas-in-java-create-excel-workbook-and-cal/)
- [如何在 Excel 中使用 Java 與 Aspose.Cells 的 expand 函數](/cells/english/java/formulas-functions/how-to-use-expand-function-in-excel-with-java-and-aspose-cel/)
- [如何在 Java 中使用 WRAPCOLS – 完整的 Excel 陣列公式指南](/cells/english/java/integration-interoperability/how-to-use-wrapcols-in-java-complete-guide-to-excel-array-fo/)