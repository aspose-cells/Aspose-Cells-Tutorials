---
category: general
date: 2026-12-20
description: 使用 Java 在 Excel 中的 expand 函數建立動態陣列公式——Excel 自動化逐步指南。
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- use expand function in excel
- Aspose.Cells Java
- Excel dynamic array
- Java Excel automation
- EXPAND formula example
- calculate formulas programmatically
language: zh-hant
lastmod: 2026-12-20
og_description: 在 Excel 中使用 Java 的 EXPAND 函數建立動態陣列。了解完整工作流程，從工作簿建立到公式評估。
og_image_alt: Screenshot of Java code creating an Excel workbook that uses the EXPAND
  function
og_title: Use expand function in Excel with Java – complete programming guide
schemas:
- author: Aspose
  dateModified: '2026-12-20'
  description: Use expand function in Excel with Java to build dynamic array formulas—step‑by‑step
    guide for Excel automation.
  headline: How to use expand function in Excel with Java and Aspose.Cells
  type: TechArticle
tags:
- Excel
- Java
- Aspose.Cells
title: How to use expand function in Excel with Java and Aspose.Cells
url: /zh-hant/java/formulas-functions/how-to-use-expand-function-in-excel-with-java-and-aspose-cel/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# 如何在 Excel 中使用 Java 與 Aspose.Cells 的 EXPAND 函數

如果您需要在使用 Java 產生試算表時 **在 Excel 中使用 EXPAND 函數**，本指南將為您展示完整步驟。您將會看到如何建立工作簿、插入 `EXPAND` 動態陣列公式、強制計算以及讀取結果——全部透過 Aspose.Cells for Java。

本教學涵蓋自動化 Excel 公式所需的全部內容，讓您能在報表、儀表板或資料處理流程中嵌入動態陣列，而無需手動操作。

## 前置條件

* 已安裝 Java 17 或更新版本。
* 使用 Maven 或 Gradle 來管理相依性。
* 有效的 Aspose.Cells for Java 授權（或測試用的評估版）。
* 具備 Java 語法與 Excel 公式的基本認識。

以下章節假設使用標準的 Maven 專案。

## 步驟 1：將 Aspose.Cells 加入您的專案

將 Aspose.Cells 相依性加入您的 `pom.xml`（或等效的 Gradle 設定）中。此函式庫提供稍後會使用的 `Workbook` 與 `Worksheet` 類別。

```xml
<!-- pom.xml -->
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-cells</artifactId>
    <version>24.9</version> <!-- Use the latest stable version -->
</dependency>
```

> **專業提示：** 請保持函式庫為最新版本；較新的版本會支援最新的 Excel 函數，包括 `EXPAND`。

## 步驟 2：建立新工作簿並選取第一個工作表

第一行程式碼會建立一個空的工作簿。Aspose.Cells 會自動新增預設工作表，您可以透過索引 0 取得它。

```java
import com.aspose.cells.*;

public class ExpandFunctionDemo {
    public static void main(String[] args) throws Exception {
        // Step 2: Create a new workbook and get the first worksheet
        Workbook workbook = new Workbook();               // creates an empty .xlsx file in memory
        Worksheet worksheet = workbook.getWorksheets().get(0);
```

在記憶體中建立工作簿意味著在您明確儲存之前不會觸及檔案系統，這可加速單元測試與伺服器端處理。

## 步驟 3：填入 EXPAND 函數將參照的來源儲存格 (B1)

`EXPAND` 需要一個來源值。在此範例中，我們在儲存格 **B1** 中放入數字 **42**。您也可以將此值換成其他範圍、公式或命名範圍的參照。

```java
        // Populate source cell B1 with a sample value
        worksheet.getCells().get("B1").putValue(42);
```

> **為什麼這很重要：** `EXPAND` 會將 B1 的 *值* 展開成更大的陣列；若 B1 包含返回範圍的公式，`EXPAND` 會傳遞該範圍。

## 步驟 4：在 A1 設定 EXPAND 公式

現在插入 `EXPAND` 動態陣列公式。語法 `=EXPAND(B1,5,3)` 告訴 Excel 建立一個 **5 列 3 欄** 的陣列，重複 B1 的值。

```java
        // Step 4: Set a formula that expands the range of B1 to a 5‑row by 3‑column array
        worksheet.getCells().get("A1").setFormula("=EXPAND(B1,5,3)");
```

`EXPAND` 函數屬於 Office 365 中引入的 Excel 動態陣列系列。Aspose.Cells 版本 24.9 以上可解析並計算此函數，無需實際的 Excel 執行環境。

## 步驟 5：強制計算所有公式

Aspose.Cells 在設定公式時 **不會** 自動計算。您必須明確呼叫計算引擎。

```java
        // Step 5: Force calculation of all formulas in the workbook
        workbook.calculateFormula();
```

呼叫 `calculateFormula()` 可確保 `EXPAND` 的結果實際寫入工作表儲存格，讓 API 能夠存取。

## 步驟 6：取得展開後的陣列值

計算完成後，展開區域的每個儲存格都包含重複的來源值。您可以讀取任意儲存格；範例讀取左上角的儲存格 **A1**。

```java
        // Step 6: Retrieve and display the result of the formula in A1
        String result = worksheet.getCells().get("A1").getStringValue();
        System.out.println("A1 = " + result); // Expected output: A1 = 42

        // Optionally, iterate over the whole 5x3 block to verify the expansion
        for (int row = 0; row < 5; row++) {
            for (int col = 0; col < 3; col++) {
                String cellRef = new CellArea(row, col).format(new Style()));
                // Simpler: use cell name conversion
                String address = CellsHelper.cellIndexToName(row, col);
                String value = worksheet.getCells().get(address).getStringValue();
                System.out.print(value + "\t");
            }
            System.out.println();
        }
    }
}
```

**預期的主控台輸出**

```
A1 = 42
42	42	42	
42	42	42	
42	42	42	
42	42	42	
42	42	42	
```

此迴圈會印出完整的 5 × 3 矩陣，證實 `EXPAND` 函數已在指定的維度上複製來源值。

## 步驟 7：儲存工作簿（可選）

如果您想在 Excel 中檢視檔案，請將其儲存至磁碟。使用較新版本的 Excel 開啟時，儲存的檔案會顯示相同的展開陣列。

```java
        // Save the workbook for manual inspection
        workbook.save("ExpandFunctionDemo.xlsx");
    }
}
```

對於自動化流程而言，儲存是可選的；記憶體中的工作簿已足以進行後續處理（例如串流至 Web 用戶端）。

## 常見變化與邊緣案例

| 情境 | 程式碼調整方式 |
|----------|-----------------------|
| **來源儲存格包含範圍** | 將 `B1` 設為類似 `=A10:C12` 的公式，並保持相同的 `EXPAND` 呼叫；結果陣列的大小會在展開前與來源範圍相同。 |
| **動態列或欄數** | 將硬編碼的數字改為儲存格參照，例如 `=EXPAND(B1, D1, E1)`，其中 `D1` 與 `E1` 保存所需的維度。 |
| **使用命名範圍** | 在工作簿中定義命名範圍 (`workbook.getNames().add("Source", "Sheet1!B1")`)，並在公式中引用：`=EXPAND(Source,5,3)`。 |
| **大型陣列** | 若陣列超過 10 000 個儲存格，請提升計算引擎的記憶體預算：`workbook.getSettings().setMemorySetting(MemorySetting.MEMORY_PREFERENCE);`。 |
| **公式錯誤** | 在呼叫 `calculateFormula()` 後，檢查 `worksheet.getCells().get("A1").getErrorValue()` 以偵測因空間不足而產生的 `#VALUE!` 或 `#SPILL!` 錯誤。 |

## Java Excel 自動化的可靠技巧

* **驗證 Excel 版本** – `EXPAND` 僅在 Excel 365/2021 或更新版本中可用。若目標使用者可能使用較舊版本，請考慮改用手動陣列建構。
* **提前授權** – 在建立工作簿之前套用 Aspose.Cells 授權 (`License lic = new License(); lic.setLicense("Aspose.Total.Java.lic");`) 以避免評估水印。
* **執行緒安全** – 每個 `Workbook` 實例只能在單一執行緒中使用。僅在該執行緒內重複使用實例，以避免競爭條件。
* **效能** – 處理大量工作簿時，重複使用單一 `CalculationEngine` (`workbook.getSettings().setCalculateFormulaEngine(CalculationEngineType.JAVA);`) 可降低開銷。

## 結論

現在您已了解如何透過 Java 使用 Aspose.Cells **在 Excel 中使用 EXPAND 函數**。本教學帶您完成建立工作簿、插入 `EXPAND` 動態陣列公式、強制計算以及讀取展開值的全過程。依循這些步驟，您即可將強大的 Excel 公式嵌入任何基於 Java 的報表或資料處理工作流程中。

接下來，您可以探索相關主題，例如 **Excel 動態陣列** 技術（`SEQUENCE`、`FILTER`、`SORT`）以及更深入的 **Java Excel 自動化** 模式，如串流大型資料集或結合 Apache POI 處理舊版格式。嘗試不同的來源範圍、可變維度與錯誤處理，以精通 Java 中的 Excel 公式自動化。

## 接下來該學什麼？

以下教學涵蓋與本指南技術緊密相關的主題。每個資源皆提供完整可執行的程式碼範例與逐步說明，協助您掌握更多 API 功能，並在專案中探索替代實作方式。

- [在 Excel 中使用 Java 展開陣列 – 步驟指南](/cells/english/java/spreadsheet-automation/expand-array-in-excel-with-java-step-by-step-guide/)
- [Java 中的動態陣列公式：建立 Excel 工作簿並計算所有公式](/cells/english/java/calculation-engine/dynamic-array-formulas-in-java-create-excel-workbook-and-cal/)
- [如何在 Java Excel 工作簿中使用 SEQUENCE – 步驟指南](/cells/english/java/formulas-functions/how-to-use-sequence-in-java-excel-workbook-step-by-step-guid/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}