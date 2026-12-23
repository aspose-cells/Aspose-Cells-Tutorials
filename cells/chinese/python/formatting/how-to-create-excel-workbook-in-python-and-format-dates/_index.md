---
category: general
date: 2026-12-20
description: 学习如何使用 Python 创建 Excel 工作簿、插入日期、将单元格格式设置为 mm/dd/yyyy、根据日期为单元格着色，并将工作簿保存为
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
language: zh
lastmod: 2026-12-20
og_description: Create Excel workbook Python, insert dates, apply mm/dd/yyyy format,
  color cells based on date and save as XLSX – complete step‑by‑step guide.
og_image_alt: Screenshot of an Excel sheet where rows are colored pink for dates that
  fall on yesterday
og_title: 使用 Python 创建 Excel 工作簿——添加日期、设置格式并为单元格着色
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
title: 如何在 Python 中创建 Excel 工作簿并格式化日期
url: /zh/python/formatting/how-to-create-excel-workbook-in-python-and-format-dates/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# 如何在 Python 中创建 Excel 工作簿并格式化日期

如果您需要 **create Excel workbook Python** 并根据日期应用可视化提示，本指南将向您展示具体步骤。您将看到如何将日期插入 Excel 单元格、使用 `mm/dd/yyyy` 格式化这些单元格、根据日期为单元格着色，最后 **save workbook as XLSX**。

在电子表格中处理日期是报告、仪表板和数据验证的常见需求。通过本教程，您将拥有一个可直接运行的脚本，生成的工作簿会将昨天的日期以粉红色高亮显示，使趋势一目了然。

## 前提条件

* Python 3.8+ 已安装  
* `aspose-cells` Python 包（示例中使用的商业库）  
* 对 Python 函数和面向对象代码有基本了解  

您可以使用 pip 安装 Aspose.Cells 包：

```bash
pip install aspose-cells
```

> **注意：** Aspose.Cells 提供免费评估模式，可在无需许可证的情况下用于测试。

## 步骤 1：设置项目结构

为本教程创建一个新文件夹，例如 `excel_date_demo`。在该文件夹内添加一个名为 `main.py` 的文件。将脚本保持独立有助于轻松运行和复用。

```text
excel_date_demo/
├── main.py
└── README.md   # optional documentation
```

## 步骤 2：在 Python 中创建 Excel 工作簿

第一步是使用 Aspose.Cells **create Excel workbook Python**。`Workbook` 对象代表整个文件，第一张工作表已准备好进行数据输入。

```python
# main.py
from aspose.cells import Workbook, FormatConditionType, BackgroundType, TimePeriodType, SaveFormat
from aspose.pydrawing import Color
from datetime import datetime

# Create a new workbook and get the first worksheet
workbook = Workbook()
worksheet = workbook.worksheets[0]
```

以这种方式创建工作簿可让您在不启动 Excel 本身的情况下，完全控制工作表、单元格和格式。

## 步骤 3：向 Excel 单元格插入日期

接下来，**insert dates into Excel cells**。示例将两个示例日期——2008 年 7 月 30 日和 2008 年 8 月 3 日——写入单元格 `I19` 和 `K20`。您可以在字典中添加任何需要的日期。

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

`style.number = 30` 这一行实现了 **format cells with mm/dd/yyyy** 的要求，确保 Excel 按所需的格式显示日期。

## 步骤 4：定义基于日期的条件格式以着色单元格

现在我们来满足 **color cells based on date** 的需求。Aspose.Cells 支持包括 `TIME_PERIOD` 在内的条件格式类型。我们将高亮显示任何包含“Yesterday”（昨天）日期的单元格。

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

`condition.time_period = TimePeriodType.YESTERDAY` 这一行指示 Excel 对范围内的每个单元格进行评估，并在日期等于昨天时应用粉红色背景。

### 可选标签以提高清晰度

添加标签有助于读者了解单元格被着色的原因。

```python
# Optional: add a label indicating the condition
worksheet.cells["I20"].put_value("Yesterday")
```

## 步骤 5：自动调整列宽以完整显示格式化的单元格

如果列宽过窄，Excel 可能会截断单元格内容。自动调整列宽可确保日期和粉红色背景完整可见。

```python
# Auto‑fit column L (index 12) to show the formatted cells
worksheet.auto_fit_column(12)
```

## 步骤 6：将工作簿保存为 XLSX

最后，我们 **save workbook as XLSX**。选择一个您有写入权限的目录；脚本保存后会打印完整路径。

```python
# Save the workbook
output_path = "TimePeriodExample.xlsx"   # adjust path as needed
workbook.save(output_path, SaveFormat.XLSX)

print(f"Workbook saved to: {output_path}")
```

运行 `main.py` 会在同一文件夹中创建 `TimePeriodExample.xlsx`。在 Excel 中打开该文件会显示这两个日期，均已格式化为 `mm/dd/yyyy`。如果其中任意日期恰好是昨天，单元格背景将显示为粉红色。

## 步骤 7：验证结果

要确认一切正常：

1. 在 Microsoft Excel 或 LibreOffice Calc 中打开 `TimePeriodExample.xlsx`。  
2. 检查单元格 `I19` 和 `K20` 是否以 `mm/dd/yyyy` 格式显示日期。  
3. 如果其中一个日期等于昨天，单元格背景应为粉红色。  
4. 标签 “Yesterday” 出现在单元格 `I20` 中。  

如果颜色未出现，请确保条件格式范围 (`I19:K20`) 包含目标单元格，并且 `TimePeriodType.YESTERDAY` 常量设置正确。

## 常见变体和边缘情况

| 情况 | 调整 |
|-----------|------------|
| **不同的日期范围** | 将 `add_range("I19:K20")` 中的范围字符串更改为匹配您的数据。 |
| **其他时间段** | 将 `TimePeriodType.YESTERDAY` 替换为 `TODAY`、`LAST_WEEK`、`NEXT_MONTH` 等。 |
| **多种颜色** | 在同一 `cond_range` 中添加额外条件，并使用不同的 `background_color` 值。 |
| **大型数据集** | 以编程方式遍历行，并将条件格式应用于整列（例如，`"A2:A1000"`）。 |
| **没有 Aspose 许可证** | 评估模式可用，但保存的文件中会出现水印。请获取许可证用于生产环境。 |

## 专业提示：复用格式化逻辑

如果您需要在多个工作表中应用相同的 **color cells based on date** 规则，请将逻辑封装在函数中：

```python
def apply_yesterday_highlight(worksheet, address_range):
    cond_range = worksheet.conditional_formattings.add_range(address_range)
    cond_index = cond_range.add_condition(FormatConditionType.TIME_PERIOD)
    condition = cond_range[cond_index]
    condition.style.background_color = Color.pink
    condition.style.pattern = BackgroundType.SOLID
    condition.time_period = TimePeriodType.YESTERDAY
```

在需要该规则的任何位置调用 `apply_yesterday_highlight(worksheet, "I19:K20")`。

## 结论

现在，您已经了解如何使用 Aspose.Cells **create Excel workbook Python**、**insert dates into Excel cells**、**format cells with mm/dd/yyyy**、**color cells based on date**，以及 **save workbook as XLSX**。完整脚本无需外部 Excel 安装即可运行，并生成专业外观的文件，适用于报告或进一步自动化。

接下来，探索相关主题，例如：

* 添加响应条件格式的图表  
* 使用 `SaveFormat.PDF` 将工作簿导出为 PDF  
* 使用开源替代方案如 `openpyxl` 进行基本样式设置  

尝试不同的日期范围、颜色和条件规则，以适应您的具体使用场景。祝编码愉快！

## 接下来您应该学习什么？

以下教程涵盖与本指南技术密切相关的主题，帮助您进一步学习。每个资源都包含完整的可运行代码示例和逐步解释，帮助您掌握更多 API 功能并在项目中探索替代实现方法。

- [使用 Aspose.Cells 创建 Excel 工作簿 Python](/cells/english/python/workbook-operations/create-excel-workbook-python-with-aspose-cells/)
- [创建 Excel 工作簿 Python – Aspose.Cells 步骤指南](/cells/english/python/workbook-operations/create-excel-workbook-python-step-by-step-guide-with-aspose/)
- [创建 Excel 工作簿 Python – Aspose.Cells 完整指南](/cells/english/python/formatting/create-excel-workbook-python-full-guide-with-aspose-cells/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}