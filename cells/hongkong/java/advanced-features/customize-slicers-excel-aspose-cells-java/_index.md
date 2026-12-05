---
date: '2026-12-05'
description: 了解如何在 Excel 中添加切片器並使用 Aspose.Cells for Java 重新整理，內容涵蓋 Maven 設定、切片器自訂以及動態重新整理。
keywords:
- how to add slicer
- customize excel slicer
- maven aspose cells
- refresh excel slicer
- dynamic excel slicer
lastmod: '2026-12-05'
og_description: 了解如何在 Excel 中添加切片器並使用 Aspose.Cells for Java 重新整理，內容涵蓋 Maven 設定、切片器自訂以及動態重新整理。
og_image_alt: Step‑by‑step guide for adding and refreshing Excel slicers with Aspose.Cells
  Java SDK
og_title: 如何在 Excel 中使用 Aspose.Cells for Java 添加切片器
schemas:
- author: Aspose
  dateModified: '2026-12-05'
  description: Learn how to add slicer to Excel and refresh it using Aspose.Cells
    for Java, covering Maven setup, slicer customization, and dynamic refresh.
  headline: How to add slicer to Excel with Aspose.Cells for Java
  type: TechArticle
- description: Learn how to add slicer to Excel and refresh it using Aspose.Cells
    for Java, covering Maven setup, slicer customization, and dynamic refresh.
  name: How to add slicer to Excel with Aspose.Cells for Java
  steps:
  - name: '**Java Development Kit** – JDK 8 or newer installed.'
    text: '**Java Development Kit** – JDK 8 or newer installed.'
  - name: '**Maven** – for dependency management (or Gradle if you prefer).'
    text: '**Maven** – for dependency management (or Gradle if you prefer).'
  - name: '**Aspose.Cells for Java** – either a free trial or a licensed version.'
    text: '**Aspose.Cells for Java** – either a free trial or a licensed version.'
  - name: '**Basic Java knowledge** – you should be comfortable creating Maven projects
      and running Java applications.'
    text: '**Basic Java knowledge** – you should be comfortable creating Maven projects
      and running Java applications.'
  - name: Retrieve the `Worksheet` that contains the table.
    text: Retrieve the `Worksheet` that contains the table.
  - name: Call `worksheet.getSlicers().add()` with the table name and column you want
      to filter.
    text: Call `worksheet.getSlicers().add()` with the table name and column you want
      to filter.
  - name: Adjust properties such as `setTop`, `setLeft`, `setHeight`, `setWidth`,
      and `setTitle`.
    text: Adjust properties such as `setTop`, `setLeft`, `setHeight`, `setWidth`,
      and `setTitle`.
  - name: '**Data analysis portals** – Provide analysts with one‑click filters that
      mirror the underlying data model.'
    text: '**Data analysis portals** – Provide analysts with one‑click filters that
      mirror the underlying data model.'
  - name: '**Automated reporting pipelines** – Generate daily dashboards where slicers
      are pre‑positioned and titled for executive consumption.'
    text: '**Automated reporting pipelines** – Generate daily dashboards where slicers
      are pre‑positioned and titled for executive consumption.'
  - name: '**Embedded Excel dashboards** – When Excel files are embedded in SharePoint
      or Teams, slicers let users explore data without leaving the host application.'
    text: '**Embedded Excel dashboards** – When Excel files are embedded in SharePoint
      or Teams, slicers let users explore data without leaving the host application.'
  type: HowTo
- questions:
  - answer: Add a slicer to Excel and refresh its view programmatically.
    question: What is the main goal?
  - answer: Aspose.Cells for Java (available via Maven).
    question: Which library provides the API?
  - answer: Yes—a commercial license is required; a free trial works for evaluation.
    question: Do I need a license for production?
  - answer: JDK 8 or higher.
    question: Which Java versions are supported?
  - answer: Absolutely—just add the Aspose.Cells dependency shown below.
    question: Can I use this in a Maven project?
  type: FAQPage
tags:
- add slicer to excel
- aspose.cells
- java excel automation
title: 如何在 Excel 中使用 Aspose.Cells for Java 添加切片器
url: /zh-hant/java/advanced-features/customize-slicers-excel-aspose-cells-java/
weight: 1
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# 精通 Excel 切片器自訂與 Aspose.Cells for Java

## 簡介

當您需要為最終使用者提供直觀的方式來篩選大型資料表時，**在 Excel 中加入切片器**是最具視覺效果的解決方案。在許多企業報告中，切片器必須自動建立、定位與重新整理，以確保活頁簿始終反映最新資料。本教學將示範**如何在 Excel 中加入切片器**，並使用 Aspose.Cells for Java 使其保持同步。您將看到從 Maven 相依性安裝到工作簿儲存的完整流程，並提供實務報告情境的實用技巧。

**您將學會**

- 安裝與設定 Aspose.Cells Maven 套件  
- 建立切片器，設定其大小、標題與位置  
- 在資料變更後以程式方式重新整理切片器  
- 為大型工作簿優化效能  

準備好讓您的 Excel 儀表板變得互動了嗎？讓我們開始吧。

## 快速答覆
- **主要目標是什麼？** 在 Excel 中加入切片器，並以程式方式重新整理其視圖。  
- **哪個函式庫提供 API？** Aspose.Cells for Java（可透過 Maven 取得）。  
- **正式環境需要授權嗎？** 需要—必須購買商業授權；免費試用可用於評估。  
- **支援哪個 Java 版本？** JDK 8 或更高版本。  
- **可以在 Maven 專案中使用嗎？** 當然可以—只需加入下方示範的 Aspose.Cells 相依性。

## 什麼是「在 Excel 中加入切片器」？

切片器是一種互動式的按鈕式控制項，讓使用者只需點擊一次即可篩選表格資料。將切片器加入 Excel 後，最終使用者可以以視覺化方式切分資料，而不必開啟篩選對話框。**Aspose.Cells 允許您完全透過 Java 程式碼建立與樣式化切片器**，這對於自動化報告產生與批次處理非常適合。

## 為什麼要使用 Aspose.Cells 自訂切片器？

當您需要**完整的程式控制**、一致的品牌形象以及**動態更新**時，就應該自訂切片器。Aspose.Cells 支援**超過 50 種檔案格式**，且能在不將整個檔案載入記憶體的情況下處理**超過 100 萬列**的工作簿，這使其非常適合大規模報告管線。自訂切片器還能讓您：

- 依企業樣式指南對齊顏色與字型  
- 精確定位切片器於工作表上，以獲得精緻版面  
- 在資料重新整理後自動刷新切片器，確保儀表板的準確性  

## 先決條件

在開始之前，請確保您已具備：

1. **Java Development Kit** – 已安裝 JDK 8 或更新版本。  
2. **Maven** – 用於相依性管理（若偏好亦可使用 Gradle）。  
3. **Aspose.Cells for Java** – 可使用免費試用版或授權版。  
4. **基本的 Java 知識** – 您應能熟悉建立 Maven 專案與執行 Java 應用程式。  

## 設定 Aspose.Cells for Java

### Maven Aspose.Cells 相依性

在 `<dependencies>` 元素內的 `pom.xml` 中加入以下程式碼片段：

```xml
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-cells</artifactId>
    <version>25.3</version>
    <classifier>jdk17</classifier>
</dependency>
```

```xml
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-cells</artifactId>
    <version>25.3</version>
</dependency>
```

### Gradle 設定

如果您使用 Gradle，請將此行放入 `build.gradle` 檔案中：

```groovy
implementation 'com.aspose:aspose-cells:25.3:jdk17'
```

```gradle
compile(group: 'com.aspose', name: 'aspose-cells', version: '25.3')
```

### 取得授權

先使用 Aspose.Cells 的**免費試用**以探索其功能：

- [Free Trial](https://releases.aspose.com/cells/java/)  

若用於正式環境，請購買授權或申請臨時授權：

- [Purchase](https://purchase.aspose.com/buy)  
- [Temporary License](https://purchase.aspose.com/temporary-license/)

### 基本初始化

加入相依性後，即可開始操作工作簿。第一步是建立 `License` 物件（若您有授權檔案），然後載入工作簿：

```java
import com.aspose.cells.*;

public class SlicerDemo {
    public static void main(String[] args) throws Exception {
        // Apply license if you have one
        License license = new License();
        license.setLicense("Aspose.Cells.lic");

        // Load an existing workbook
        Workbook workbook = new Workbook("input.xlsx");
        // Your code will continue here...
    }
}
```

```java
import com.aspose.cells.Workbook;
```

## 如何使用 Aspose.Cells for Java 在 Excel 中加入切片器

載入工作簿、定位要篩選的表格，然後呼叫切片器建立 API。本段直接說明核心步驟，只需兩行程式碼：以目標欄位名稱實例化 `Slicer` 物件並將其加入工作表。之後您即可調整其視覺屬性。

### 載入與存取工作簿

`Workbook` 是 Aspose.Cells 的頂層物件，代表記憶體中的單一 Excel 檔案。取得 `Workbook` 實例後，您即可操作其工作表、表格與切片器。

```java
// Load sample Excel file containing a table.
Workbook workbook = new Workbook("sampleCreateSlicerToExcelTable.xlsx");

// Access first worksheet.
Worksheet worksheet = workbook.getWorksheets().get(0);
```

### 加入與自訂切片器

`Slicer` 類別提供建立切片器、設定位置、大小、標題與可見性的相關方法。以下為典型工作流程：

1. 取得包含該表格的 `Worksheet`。  
2. 使用表格名稱與欲篩選的欄位呼叫 `worksheet.getSlicers().add()`。  
3. 調整屬性，例如 `setTop`、`setLeft`、`setHeight`、`setWidth` 與 `setTitle`。  

```java
// Access the first table in the worksheet.
ListObject table = worksheet.getListObjects().get(0);

// Add a slicer for the first column.
int idx = worksheet.getSlicers().add(table, 0, "H5");
Slicer slicer = worksheet.getSlicers().get(idx);
```

#### 位置

您可以透過設定左上座標（以點為單位）來控制切片器顯示的位置。例如，`slicer.setTop(50); slicer.setLeft(300);` 會將切片器置於距工作表上緣 50 點、左緣 300 點的位置。

```java
slicer.setPlacement(PlacementType.FREE_FLOATING); // Free-floating placement
```

#### 大小與標題

切片器的視覺範圍由高度與寬度決定。使用 `slicer.setHeight(150); slicer.setWidth(200);` 可讓其足夠大以便點擊。標題顯示於按鈕上方，可透過 `slicer.setTitle("Region");` 設定，讓使用者清楚了解切片器控制的內容。

```java
slicer.setRowHeightPixel(50);
slicer.setWidthPixel(500);
slicer.setTitle("Aspose");
slicer.setAlternativeText("Alternate Text");
```

#### 可見性與鎖定

若需暫時隱藏切片器或防止使用者移動，分別呼叫 `slicer.setVisible(false);` 或 `slicer.setLocked(true);`。在產生後續以唯讀方式分發的報告時，這些屬性相當有用。

```java
slicer.setPrintable(false); // Do not include slicer in prints
slicer.setLocked(false);    // Allow edits to the slicer
```

## 如何重新整理 Excel 切片器

在修改資料或變更切片器屬性後，必須**重新整理 Excel 切片器**，使視覺效果反映最新狀態。對每個已變更的切片器呼叫 `slicer.refresh();`。此單一方法會重新計算篩選按鈕並更新關聯的表格，無需使用者開啟 Excel。

```java
slicer.refresh();
```

## 儲存工作簿

完成所有自訂後，將工作簿儲存為所需格式。Aspose.Cells 可寫入 XLSX、XLS、CSV、PDF 等多種格式。使用 `workbook.save("output.xlsx", SaveFormat.XLSX);` 產生保留切片器功能的標準 Excel 檔案。

```java
workbook.save("outputChangeSlicerProperties.xlsx", SaveFormat.XLSX);
```

## 實務應用

在多種實務情境中，自訂切片器展現其價值：

1. **資料分析入口** – 為分析師提供一鍵篩選，與底層資料模型同步。  
2. **自動化報告管線** – 產生每日儀表板，切片器預先定位並加上標題，供主管使用。  
3. **嵌入式 Excel 儀表板** – 當 Excel 檔案嵌入於 SharePoint 或 Teams 時，切片器讓使用者在不離開主應用程式的情況下探索資料。  

## 效能考量

處理大型工作簿或大量切片器時，請留意以下最佳實踐：

- **記憶體管理** – 完成後立即釋放工作簿物件 (`workbook.dispose();`) 以釋放原生記憶體。  
- **批次屬性更新** – 先變更所有切片器屬性，然後一次呼叫 `refresh()`，以避免重複重新計算。  
- **選擇性重新整理** – 僅重新整理底層資料變更的切片器；在高負載情境下可降低最高 40 % 的 CPU 使用率。  

## 常見問題

**Q:** 如果在加入切片器時遇到錯誤該怎麼辦？  
**A:** 請確認工作表包含有效的 Excel 表格（ListObject）。切片器 API 只適用於表格，無法作用於原始範圍。

**Q:** 能否根據使用者輸入動態變更切片器？  
**A:** 可以—提供簡易 UI（例如 Java Swing 對話框）收集篩選值，然後呼叫 `slicer.setSelectedItems(...)` 再執行 `slicer.refresh();`。

**Q:** 自訂切片器時常見的陷阱是什麼？  
**A:** 在屬性變更後忘記呼叫 `slicer.refresh()` 會導致視覺畫面未更新。另外，使用含特殊字元的欄位名稱可能需要跳脫。

**Q:** 如何處理包含多個切片器的大型 Excel 檔案？  
**A:** 使用 Aspose.Cells 的串流 API（`WorkbookFactory.create(InputStream, LoadOptions)`）僅載入所需部分，並選擇性刷新切片器。

**Q:** 若需要協助，是否有支援服務？  
**A:** 當然有—請前往 [Aspose Support Forums](https://forum.aspose.com/c/cells/9) 取得產品團隊與社群的協助。

## 資源
- **文件說明:** [Aspose.Cells Java Documentation](https://reference.aspose.com/cells/java/)  
- **下載:** [Aspose.Cells Java Releases](https://releases.aspose.com/cells/java/)  
- **購買與授權:** [Buy Aspose Cells](https://purchase.aspose.com/buy)  
- **試用與授權:** [Free Trial](https://releases.aspose.com/cells/java/) | [Temporary License](https://purchase.aspose.com/temporary-license/)

踏上精通 Excel 切片器自訂（使用 Aspose.Cells for Java）的旅程，讓您的資料呈現更上一層樓！

---

**Last Updated:** 2026-12-05  
**Tested With:** Aspose.Cells 25.3 for Java  
**Author:** Aspose

## 相關教學

- [使用 Aspose.Cells for Java 儲存 Excel 檔案與更新切片器](/cells/java/advanced-features/update-slicers-java-excel-aspose-cells/)  
- [如何使用 Aspose Cells 在 Java 中重新整理 Excel 工作簿](/cells/java/calculation-engine/how-to-refresh-excel-workbooks-in-java-using-aspose-cells/)  
- [如何使用 Aspose.Cells for Java – 在 Excel 中加入按鈕](/cells/java/automation-batch-processing/create-excel-workbook-button-aspose-cells-java/)


{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}