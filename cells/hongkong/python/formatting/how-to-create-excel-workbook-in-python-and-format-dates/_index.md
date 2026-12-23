---
category: general
date: 2026-12-20
description: 學習如何使用 Python 建立 Excel 工作簿、插入日期、將儲存格格式設定為 mm/dd/yyyy、根據日期為儲存格著色，並將工作簿另存為
  XLSX。
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create excel workbook python
- color cells based on date
- save workbook as xlsx
- insert dates into excel cells
- format cells with mm/dd/yyyy
language: zh-hant
lastmod: 2026-12-20
og_description: 使用 Python 建立 Excel 工作簿、插入日期、套用 mm/dd/yyyy 格式、根據日期為儲存格著色，並儲存為 XLSX
  – 完整步驟指南.
og_image_alt: Screenshot of an Excel sheet where rows are colored pink for dates that
  fall on yesterday
og_title: 在 Python 中建立 Excel 工作簿 – 添加日期、格式化與著色儲存格
schemas:
- author: Aspose
  dateModified: '2026-12-20'
  description: Learn how to create Excel workbook Python, insert dates, format cells
    with mm/dd/yyyy, color cells based on date, and save workbook as XLSX.
  headline: How to create Excel workbook in Python and format dates
  type: TechArticle
- description: Learn how to create Excel workbook Python, insert dates, format cells
    with mm/dd/yyyy, color cells based on date, and save workbook as XLSX.
  name: How to create Excel workbook in Python and format dates
  steps:
  - name: Open `TimePeriodExample.xlsx` in Microsoft Excel or LibreOffice Calc.
    text: Open `TimePeriodExample.xlsx` in Microsoft Excel or LibreOffice Calc.
  - name: Check that cells `I19` and `K20` display dates in the `mm/dd/yyyy` format.
    text: Check that cells `I19` and `K20` display dates in the `mm/dd/yyyy` format.
  - name: If one of the dates equals yesterday’s date, the cell background should
      be pink.
    text: If one of the dates equals yesterday’s date, the cell background should
      be pink.
  - name: The label “Yesterday” appears in cell `I20`.
    text: The label “Yesterday” appears in cell `I20`.
  type: HowTo
tags:
- Python
- Excel automation
- Aspose.Cells
- Date formatting
title: 如何在 Python 中建立 Excel 活頁簿並格式化日期
url: /zh-hant/python/formatting/how-to-create-excel-workbook-in-python-and-format-dates/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# 如何在 Python 中建立 Excel 活頁簿並格式化日期

如果你需要 **create Excel workbook Python** 並根據日期套用視覺提示，本指南將向你展示具體步驟。你將看到如何將日期插入 Excel 儲存格、將這些儲存格格式化為 `mm/dd/yyyy`、根據日期為儲存格著色，最後 **save workbook as XLSX**。

在試算表中處理日期是報告、儀表板和資料驗證的常見需求。完成本教學後，你將擁有一個可直接執行的腳本，產生的活頁簿會將昨天的日期以粉紅色標示，讓趨勢一目了然。

## 前置條件

在開始之前，請確保你已具備：

* 已安裝 Python 3.8+  
* `aspose-cells` Python 套件（本範例使用的商業函式庫）  
* 具備 Python 函式與物件導向程式碼的基本概念  

你可以使用 pip 安裝 Aspose.Cells 套件：

```bash
pip install aspose-cells
```

> **Note:** Aspose.Cells 提供免費的評估模式，可在未取得授權的情況下進行測試。

## 步驟 1：設定專案結構

為本教學建立一個新資料夾，例如 `excel_date_demo`。在該資料夾內新增一個名為 `main.py` 的檔案。將腳本獨立保存可讓執行與重用更為簡便。

```text
excel_date_demo/
├── main.py
└── README.md   # optional documentation
```

## 步驟 2：在 Python 中建立 Excel 活頁簿

第一個可執行的步驟是使用 Aspose.Cells **create Excel workbook Python**。`Workbook` 物件代表整個檔案，且第一個工作表已可供輸入資料。

```python
# main.py
from aspose.cells import Workbook, FormatConditionType, BackgroundType, TimePeriodType, SaveFormat
from aspose.pydrawing import Color
from datetime import datetime

# Create a new workbook and get the first worksheet
workbook = Workbook()
worksheet = workbook.worksheets[0]
```

以此方式建立活頁簿可讓你在不啟動 Excel 本身的情況下，完整控制工作表、儲存格與格式設定。

## 步驟 3：將日期插入 Excel 儲存格

接下來，**insert dates into Excel cells**。範例將兩個樣本日期（2008 年 7 月 30 日與 2008 年 8 月 3 日）寫入儲存格 `I19` 與 `K20`。你可以在字典中加入任何需要的日期。

```python
# Insert sample dates and apply a standard date number format (mm/dd/yyyy)
sample_dates = {
    "I19": datetime(2008, 7, 30),
    "K20": datetime(2008, 8, 3)
}

for address, date_value in sample_dates.items():
    cell = worksheet.cells[address]
    cell.put_value(date_value)          # place the datetime object
    style = cell.get_style()
    style.number = 30                    # 30 = "mm/dd/yyyy"
    cell.set_style(style)                # apply the mm/dd/yyyy format
```

`style.number = 30` 這行實作了 **format cells with mm/dd/yyyy** 的需求，確保 Excel 以指定的格式顯示日期。

## 步驟 4：定義條件格式以根據日期為儲存格著色

現在我們處理 **color cells based on date** 的需求。Aspose.Cells 支援包括 `TIME_PERIOD` 在內的條件格式類型。我們將突出顯示任何日期等於「Yesterday」的儲存格。

```python
# Add a Time‑Period conditional format (Yesterday) to the range I19:K20
cond_range = worksheet.conditional_formattings.add_range("I19:K20")
cond_index = cond_range.add_condition(FormatConditionType.TIME_PERIOD)
condition = cond_range[cond_index]

# Define the visual style applied when the condition matches
condition.style.background_color = Color.pink
condition.style.pattern = BackgroundType.SOLID
condition.time_period = TimePeriodType.YESTERDAY
```

`condition.time_period = TimePeriodType.YESTERDAY` 這行指示 Excel 於指定範圍內評估每個儲存格，若日期等於昨天則套用粉紅色背景。

### 可選的標籤說明

加入標籤可協助讀者了解儲存格被著色的原因。

```python
# Optional: add a label indicating the condition
worksheet.cells["I20"].put_value("Yesterday")
```

## 步驟 5：自動調整欄寬以完整顯示格式化的儲存格

若欄寬過窄，Excel 可能會截斷儲存格內容。自動調整可確保日期與粉紅色背景完整顯示。

```python
# Auto‑fit column L (index 12) to show the formatted cells
worksheet.auto_fit_column(12)
```

## 步驟 6：將活頁簿儲存為 XLSX

最後，我們 **save workbook as XLSX**。選擇一個你具有寫入權限的目錄；腳本在儲存完成後會印出完整路徑。

```python
# Save the workbook
output_path = "TimePeriodExample.xlsx"   # adjust path as needed
workbook.save(output_path, SaveFormat.XLSX)

print(f"Workbook saved to: {output_path}")
```

執行 `main.py` 後會在同一資料夾產生 `TimePeriodExample.xlsx`。在 Excel 中開啟該檔案會顯示兩個日期，皆以 `mm/dd/yyyy` 格式呈現。若其中任一日期恰好是昨天，該儲存格背景會變成粉紅色。

## 步驟 7：驗證結果

為確認一切正常：

1. 在 Microsoft Excel 或 LibreOffice Calc 中開啟 `TimePeriodExample.xlsx`。  
2. 確認儲存格 `I19` 與 `K20` 以 `mm/dd/yyyy` 格式顯示日期。  
3. 若其中一個日期等於昨天，該儲存格背景應為粉紅色。  
4. 標籤 “Yesterday” 會出現在儲存格 `I20`。

若顏色未出現，請確認條件格式的範圍 (`I19:K20`) 已涵蓋目標儲存格，且 `TimePeriodType.YESTERDAY` 常數已正確設定。

## 常見變化與邊緣情況

| Situation | Adjustment |
|-----------|------------|
| **不同的日期範圍** | 將 `add_range("I19:K20")` 中的範圍字串改為符合你的資料。 |
| **其他時間段** | 將 `TimePeriodType.YESTERDAY` 替換為 `TODAY`、`LAST_WEEK`、`NEXT_MONTH` 等。 |
| **多種顏色** | 在相同的 `cond_range` 中加入其他條件，使用不同的 `background_color` 值。 |
| **大型資料集** | 以程式方式迴圈遍歷列，並將條件格式套用至整欄（例如 `"A2:A1000"`）。 |
| **沒有 Aspose 授權** | 評估模式可使用，但儲存的檔案會出現浮水印。請取得授權以供正式使用。 |

## 專業提示：重複使用格式化邏輯

如果需要在多個工作表中套用相同的 **color cells based on date** 規則，可將邏輯封裝成函式：

```python
def apply_yesterday_highlight(worksheet, address_range):
    cond_range = worksheet.conditional_formattings.add_range(address_range)
    cond_index = cond_range.add_condition(FormatConditionType.TIME_PERIOD)
    condition = cond_range[cond_index]
    condition.style.background_color = Color.pink
    condition.style.pattern = BackgroundType.SOLID
    condition.time_period = TimePeriodType.YESTERDAY
```

在需要此規則的任何地方呼叫 `apply_yesterday_highlight(worksheet, "I19:K20")`。

## 結論

現在你已了解如何使用 Aspose.Cells **create Excel workbook Python**、**insert dates into Excel cells**、**format cells with mm/dd/yyyy**、**color cells based on date**，以及 **save workbook as XLSX**。完整腳本可在未安裝 Excel 的環境下執行，產生外觀專業的檔案，適合用於報告或進一步自動化。

接下來，可探索以下相關主題：

* 加入會根據條件格式變化的圖表  
* 使用 `SaveFormat.PDF` 將活頁簿匯出為 PDF  
* 使用開源替代方案如 `openpyxl` 進行基本樣式設定  

嘗試不同的日期範圍、顏色與條件規則，以符合你的特定需求。祝編程愉快！

## 接下來該學什麼？

以下教學涵蓋與本指南示範技術密切相關的主題。每個資源皆提供完整可執行的程式碼範例與逐步說明，協助你精通更多 API 功能，並在專案中探索替代實作方式。

- [使用 Aspose.Cells 建立 Excel 活頁簿（Python）](/cells/english/python/workbook-operations/create-excel-workbook-python-with-aspose-cells/)
- [使用 Aspose.Cells 的 Python Excel 活頁簿建立逐步指南](/cells/english/python/workbook-operations/create-excel-workbook-python-step-by-step-guide-with-aspose/)
- [使用 Aspose.Cells 的 Python Excel 活頁簿完整指南](/cells/english/python/formatting/create-excel-workbook-python-full-guide-with-aspose-cells/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}