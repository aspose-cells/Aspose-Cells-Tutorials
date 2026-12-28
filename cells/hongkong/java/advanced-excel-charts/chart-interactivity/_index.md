---
date: 2026-12-28
description: 了解如何使用 Aspose.Cells for Java 在 Excel 圖表中添加 tooltips、data labels 以及變更
  chart type——一步一步的指南，附有互動範例。
images:
- /java/advanced-excel-charts/chart-interactivity/og-image.png
keywords:
- how to add tooltips
- how to change chart
- add data labels excel
- how to add labels
- export chart to html
lastmod: 2026-12-28
linktitle: 變更 Excel Chart Type
og_description: 了解如何使用 Aspose.Cells for Java 在 Excel 圖表中添加 tooltips、data labels 以及變更
  chart type——詳細的一步一步指南，教您如何為 Web 儀表板建立互動且可匯出的圖表。
og_image_alt: 'Developer guide: Adding tooltips and data labels to Excel charts with
  Aspose.Cells for Java'
og_title: 如何在 Java 中為 Excel 圖表添加 tooltips 和 data labels
schemas:
- author: Aspose
  dateModified: '2026-12-28'
  description: Learn how to add tooltips, data labels, and change chart type in Excel
    charts using Aspose.Cells for Java – step‑by‑step guide with interactive examples.
  headline: How to add tooltips and data labels to Excel charts in Java
  type: TechArticle
- questions:
  - answer: You need to create a new chart with the desired `ChartType`. Aspose.Cells
      does not provide an in‑place type conversion, so remove the old chart and add
      a new one.
    question: How can I change the chart type after it’s created?
  - answer: Yes. Use the `DataLabel` properties such as `setFontSize`, `setFontColor`,
      and `setBackgroundColor` to style the tooltip text.
    question: Can I customize the appearance of tooltips?
  - answer: Export the workbook to an HTML or XLSX file and use JavaScript on the
      client side to capture click events on chart elements.
    question: How do I handle user interactions in a web application?
  - answer: Visit the [Aspose.Cells Java API Reference](https://reference.aspose.com/cells/java/)
      for a full list of chart‑related classes and methods.
    question: Where can I find more examples and documentation?
  type: FAQPage
second_title: Aspose.Cells Java Excel Processing API
tags:
- Aspose.Cells
- Java chart
- Excel interactivity
- tooltips
- data labels
title: 如何在 Java 中為 Excel 圖表添加 tooltips 和 data labels
url: /zh-hant/java/advanced-excel-charts/chart-interactivity/
weight: 19
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# 在 Excel 圖表中新增資料標籤並變更圖表類型 – Aspose.Cells Java

互動圖表為您的 Excel 報表帶來全新層次的洞察，**如何新增工具提示** 讓資訊即時可讀。在本教學中，您將學會 **在 Excel 圖表中新增資料標籤**、**變更圖表類型**，以及使用 Aspose.Cells 建立互動式 Java 解決方案。我們也會示範如何加入工具提示以及簡易的下鑽超連結，讓您的觀眾深入探索資料。

## 快速解答
- **使用的函式庫是什麼？** Aspose.Cells for Java  
- **我可以變更圖表類型嗎？** 可以 – 只要在建立圖表時修改 `ChartType` 列舉即可。  
- **如何在圖表中新增工具提示？** 使用資料標籤 API（`setHasDataLabels(true)`）並啟用顯示值。  
- **是否支援下鑽？** 您可以將超連結附加到資料點，以實現基本的下鑽行為。  
- **先決條件？** Java IDE、Aspose.Cells JAR，以及包含範例資料的 Excel 檔案。

## 什麼是「如何新增工具提示」？

**How to add tooltips** 是在 Excel 圖表上啟用滑鼠懸停文字的過程，該文字會顯示資料點的值或自訂資訊。於 Aspose.Cells 中，這透過圖表的資料標籤設定來實現。工具提示可協助使用者快速了解資料，且不會使圖表雜亂，亦可自訂字型、顏色與格式。

## 為什麼要在 Aspose.Cells 中使用互動圖表？

Aspose.Cells 支援 **50+ 輸入與輸出格式**——包括 XLSX、CSV、PDF 與 HTML，且可在不將整個檔案載入記憶體的情況下處理 **超過 1 000 張工作表**，提供快速的伺服器端圖表產生，適用於企業報表。互動圖表亦允許嵌入超連結、動態資料更新，並匯出為網頁友善格式，十分適合儀表板與報表入口網站。

## 先決條件

在開始之前，請確保您具備以下項目：

- Java 開發環境（建議 JDK 8 以上）  
- Aspose.Cells for Java 函式庫（可從 [Aspose.Cells for Java 下載頁面](https://releases.aspose.com/cells/java/) 取得）  
- 含有您欲視覺化資料的範例活頁簿（`data.xlsx`）  

## 步驟 1：設定 Java 專案

1. 在您喜愛的 IDE（IntelliJ IDEA、Eclipse 等）中建立新 Java 專案。  
2. 將 Aspose.Cells JAR 加入專案的建置路徑或 Maven/Gradle 相依性中。

## 步驟 2：載入資料

要操作圖表，首先需要將活頁簿載入記憶體。

`Workbook` 類別代表一個 Excel 檔案，`Worksheet` 代表該檔案中的單一工作表。

```java
// Load the Excel file
Workbook workbook = new Workbook("data.xlsx");
Worksheet worksheet = workbook.getWorksheets().get(0);
```

## 如何在 Aspose.Cells 中變更圖表類型？

建立一個使用目標 `ChartType` 列舉的新圖表；Aspose.Cells 不會在原位修改既有圖表的類型，因此必須新增正確類型的圖表，並視需要移除舊圖表。此作法可確保所有系列與座標軸皆依新視覺呈現正確重建。

## 步驟 3：建立圖表（並變更其類型）

您可以選擇任何符合分析需求的圖表類型。以下範例建立 **柱狀圖**，但只要變更 `ChartType` 列舉，即可輕鬆切換為折線圖、圓餅圖或長條圖。

`Chart` 物件提供設定工作表中資料視覺呈現的方法。

```java
// Create a column chart
int chartIndex = worksheet.getCharts().add(ChartType.COLUMN, 5, 0, 15, 5);
Chart chart = worksheet.getCharts().get(chartIndex);
```

> **專業提示：** 若要 **變更 Excel 圖表類型**，請將 `ChartType.COLUMN` 替換為 `ChartType.LINE`、`ChartType.PIE` 等。

## 如何在 Excel 圖表中新增工具提示？

載入圖表後，啟用資料標籤，並設定 `showValue` 旗標。如此一來，當使用者在已渲染的 Excel 檔或 HTML 檢視中將滑鼠懸停於資料點時，即會顯示底層儲存格的值。您亦可自訂工具提示的字型、顏色與背景，以符合報表風格。

`DataLabel` 類別控制資料標籤的外觀與內容，同時也充當工具提示。

```java
// Enable tooltips for data points
chart.getNSeries().get(0).getPoints().setHasDataLabels(true);
chart.getNSeries().get(0).getPoints().getDataLabels().setShowValue(true);
```

## 步驟 4：加入互動功能

### 4.1. 新增工具提示（在圖表中新增工具提示）

當使用者將滑鼠懸停於資料點時，即會顯示工具提示。以下程式碼啟用資料標籤並將值作為工具提示顯示。

```java
// Enable data labels for data points
chart.getNSeries().get(0).getPoints().setHasDataLabels(true);
chart.getNSeries().get(0).getPoints().getDataLabels().setShowLabelAsDataCallout(true);
```

### 4.2. 新增資料標籤 – **add data labels to excel chart**

資料標籤在圖表本身提供永久的視覺提示。您可以將其顯示為標註，以提升可讀性。

`DataLabel` 類別控制每個系列標籤的外觀。透過呼叫 `setHasDataLabels(true)` 並設定 `setShowValue(true)` 等屬性，即可將數值直接嵌入圖表，使其在未互動的情況下即時可見。其他選項允許顯示系列名稱、百分比或自訂文字，以提供更豐富的上下文。

> **為什麼要加入資料標籤？** 直接在圖表上顯示資料標籤，可免除使用者懸停或猜測數值的需求，提升報表清晰度。

### 4.3. 實作下鑽（資料點上的超連結）

加入下鑽功能的簡易方式是將超連結附加至特定資料點。點擊該點即會開啟包含詳細資訊的網頁。

`Hyperlink` 類別將可點擊的連結附加至圖表元素，實現下鑽導覽。

```java
// Add a hyperlink to a data point
String url = "https://example.com/data-details";
chart.getNSeries().get(0).getPoints().get(0).getHyperlinks().add(url);
```

## 如何在 Excel 圖表中新增資料標籤？

`DataLabel` 類別控制每個系列標籤的外觀。透過呼叫 `setHasDataLabels(true)` 並設定 `setShowValue(true)` 等屬性，即可將數值直接嵌入圖表，使其在未互動的情況下即時可見。其他選項允許顯示系列名稱、百分比或自訂文字，以提供更豐富的上下文。

## 步驟 5：儲存活頁簿

完成圖表設定後，將活頁簿持久化，以便將互動功能寫入輸出檔案。

呼叫 `workbook.save` 即可將已修改的活頁簿寫入指定格式的檔案。

```java
// Save the workbook
workbook.save("interactive_chart_output.xlsx");
```

## 常見問題與解決方案

| 問題 | 解決方案 |
|-------|----------|
| **工具提示未顯示** | 確認在設定 `setShowValue(true)` 之前已呼叫 `setHasDataLabels(true)`。 |
| **超連結無法點擊** | 檢查輸出格式是否支援超連結（例如 XLSX 支援，CSV 不支援）。 |
| **圖表類型未變更** | 再次確認在新增圖表時使用了正確的 `ChartType` 列舉。 |

## 常見問答

**Q: 如何在圖表建立後變更圖表類型？**  
A: 必須使用目標 `ChartType` 建立新圖表。Aspose.Cells 不提供即時類型轉換，請移除舊圖表後再新增新圖表。

**Q: 我可以自訂工具提示的外觀嗎？**  
A: 可以。使用 `DataLabel` 的屬性，如 `setFontSize`、`setFontColor`、`setBackgroundColor` 來樣式化工具提示文字。

**Q: 如何在 Web 應用程式中處理使用者互動？**  
A: 將活頁簿匯出為 HTML 或 XLSX 檔，並在客戶端使用 JavaScript 捕捉圖表元素的點擊事件。

**Q: 哪裡可以找到更多範例與文件？**  
A: 前往 [Aspose.Cells Java API 參考文件](https://reference.aspose.com/cells/java/) 查看完整的圖表相關類別與方法列表。

## 結論

您現在已瞭解如何 **在 Excel 圖表中新增資料標籤**、**變更 Excel 圖表類型**、**建立互動式 Java 圖表** 解決方案，並使用 Aspose.Cells for Java 為圖表加入工具提示、資料標籤與下鑽超連結。這些增強功能可讓您的 Excel 報表對最終使用者更具吸引力與洞察力。

---

**Last Updated:** 2026-12-28  
**Tested With:** Aspose.Cells for Java 24.12  
**Author:** Aspose

## 相關教學

- [如何使用 Aspose.Cells for Java 修改 Excel 圖表和資料標籤](/cells/java/charts-graphs/aspose-cells-java-modify-excel-charts-data-labels/)
- [使用 Aspose.Cells Java 提取 Excel 圖表軸標籤：完整指南](/cells/java/charts-graphs/aspose-cells-java-excel-chart-axis-labels/)
- [使用 Aspose.Cells for Java 在 Excel 中建立氣泡圖：逐步指南](/cells/java/charts-graphs/aspose-cells-java-create-bubble-charts/)


{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}

{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}