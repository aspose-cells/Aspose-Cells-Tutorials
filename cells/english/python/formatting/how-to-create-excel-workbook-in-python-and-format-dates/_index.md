---
category: general
date: 2026-12-20
description: Learn how to create Excel workbook Python, insert dates, format cells
  with mm/dd/yyyy, color cells based on date, and save workbook as XLSX.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create excel workbook python
- color cells based on date
- save workbook as xlsx
- insert dates into excel cells
- format cells with mm/dd/yyyy
language: en
lastmod: 2026-12-20
og_description: Create Excel workbook Python, insert dates, apply mm/dd/yyyy format,
  color cells based on date and save as XLSX – complete step‑by‑step guide.
og_image_alt: Screenshot of an Excel sheet where rows are colored pink for dates that
  fall on yesterday
og_title: Create Excel workbook in Python – add dates, format, and color cells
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
title: How to create Excel workbook in Python and format dates
url: /python/formatting/how-to-create-excel-workbook-in-python-and-format-dates/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# How to create Excel workbook in Python and format dates

If you need to **create Excel workbook Python** and apply visual cues based on dates, this guide shows you the exact steps. You’ll see how to insert dates into Excel cells, format those cells with `mm/dd/yyyy`, color cells based on date, and finally **save workbook as XLSX**.

Working with dates in spreadsheets is a common requirement for reporting, dashboards, and data validation. By the end of this tutorial you will have a ready‑to‑run script that produces a workbook where yesterday’s dates are highlighted in pink, making trends instantly visible.

## Prerequisites

Before you start, make sure you have:

* Python 3.8+ installed  
* `aspose-cells` Python package (the commercial library used in the example)  
* Basic familiarity with Python functions and object‑oriented code  

You can install the Aspose.Cells package with pip:

```bash
pip install aspose-cells
```

> **Note:** Aspose.Cells offers a free evaluation mode that works without a license for testing purposes.

## Step 1: Set up the project structure

Create a new folder for the tutorial, e.g. `excel_date_demo`. Inside that folder, add a file named `main.py`. Keeping the script isolated makes it easy to run and reuse.

```text
excel_date_demo/
├── main.py
└── README.md   # optional documentation
```

## Step 2: Create Excel workbook in Python

The first actionable step is to **create Excel workbook Python** using Aspose.Cells. A `Workbook` object represents the entire file, and the first worksheet is ready for data entry.

```python
# main.py
from aspose.cells import Workbook, FormatConditionType, BackgroundType, TimePeriodType, SaveFormat
from aspose.pydrawing import Color
from datetime import datetime

# Create a new workbook and get the first worksheet
workbook = Workbook()
worksheet = workbook.worksheets[0]
```

Creating the workbook this way gives you full control over sheets, cells, and formatting without launching Excel itself.

## Step 3: Insert dates into Excel cells

Next, **insert dates into Excel cells**. The example writes two sample dates—July 30 2008 and August 3 2008—into cells `I19` and `K20`. You can extend the dictionary with any date you need.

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

The `style.number = 30` line implements the **format cells with mm/dd/yyyy** requirement, ensuring that Excel displays the date exactly as desired.

## Step 4: Define a conditional format to color cells based on date

Now we address the **color cells based on date** requirement. Aspose.Cells supports conditional formatting types, including `TIME_PERIOD`. We’ll highlight any cell that contains a date matching “Yesterday”.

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

The `condition.time_period = TimePeriodType.YESTERDAY` line tells Excel to evaluate each cell in the range and apply the pink background when the date equals yesterday’s date.

### Optional label for clarity

Adding a label helps readers understand why a cell is colored.

```python
# Optional: add a label indicating the condition
worksheet.cells["I20"].put_value("Yesterday")
```

## Step 5: Auto‑fit columns so the formatted cells are fully visible

Excel may truncate cell contents if column widths are too narrow. Auto‑fitting ensures the dates and the pink background are fully visible.

```python
# Auto‑fit column L (index 12) to show the formatted cells
worksheet.auto_fit_column(12)
```

## Step 6: Save workbook as XLSX

Finally, we **save workbook as XLSX**. Choose a directory you have write permission to; the script prints the full path once saved.

```python
# Save the workbook
output_path = "TimePeriodExample.xlsx"   # adjust path as needed
workbook.save(output_path, SaveFormat.XLSX)

print(f"Workbook saved to: {output_path}")
```

Running `main.py` creates `TimePeriodExample.xlsx` in the same folder. Opening the file in Excel shows the two dates, both formatted as `mm/dd/yyyy`. If either date happens to be yesterday, the cell background appears pink.

## Step 7: Verify the result

To confirm everything worked:

1. Open `TimePeriodExample.xlsx` in Microsoft Excel or LibreOffice Calc.  
2. Check that cells `I19` and `K20` display dates in the `mm/dd/yyyy` format.  
3. If one of the dates equals yesterday’s date, the cell background should be pink.  
4. The label “Yesterday” appears in cell `I20`.

If the colors do not appear, make sure the conditional formatting range (`I19:K20`) covers the target cells and that the `TimePeriodType.YESTERDAY` constant is correctly set.

## Common variations and edge cases

| Situation | Adjustment |
|-----------|------------|
| **Different date range** | Change the range string in `add_range("I19:K20")` to match your data. |
| **Other time periods** | Replace `TimePeriodType.YESTERDAY` with `TODAY`, `LAST_WEEK`, `NEXT_MONTH`, etc. |
| **Multiple colors** | Add additional conditions to the same `cond_range` with different `background_color` values. |
| **Large datasets** | Loop through rows programmatically and apply conditional formatting to the entire column (e.g., `"A2:A1000"`). |
| **No Aspose license** | The evaluation mode works, but a watermark will appear in the saved file. Acquire a license for production use. |

## Pro tip: reuse the formatting logic

If you need to apply the same **color cells based on date** rule across many worksheets, encapsulate the logic in a function:

```python
def apply_yesterday_highlight(worksheet, address_range):
    cond_range = worksheet.conditional_formattings.add_range(address_range)
    cond_index = cond_range.add_condition(FormatConditionType.TIME_PERIOD)
    condition = cond_range[cond_index]
    condition.style.background_color = Color.pink
    condition.style.pattern = BackgroundType.SOLID
    condition.time_period = TimePeriodType.YESTERDAY
```

Call `apply_yesterday_highlight(worksheet, "I19:K20")` wherever you need the rule.

## Conclusion

You now know how to **create Excel workbook Python**, **insert dates into Excel cells**, **format cells with mm/dd/yyyy**, **color cells based on date**, and **save workbook as XLSX** using Aspose.Cells. The complete script runs without external Excel installations and produces a professional‑looking file ready for reporting or further automation.

Next, explore related topics such as:

* Adding charts that react to conditional formatting  
* Exporting the workbook to PDF with `SaveFormat.PDF`  
* Using open‑source alternatives like `openpyxl` for basic styling  

Experiment with different date ranges, colors, and conditional rules to fit your specific use case. Happy coding!


## What Should You Learn Next?


The following tutorials cover closely related topics that build on the techniques demonstrated in this guide. Each resource includes complete working code examples with step-by-step explanations to help you master additional API features and explore alternative implementation approaches in your own projects.

- [Create Excel Workbook Python with Aspose.Cells](/cells/english/python/workbook-operations/create-excel-workbook-python-with-aspose-cells/)
- [Create Excel Workbook Python – Step‑by‑Step Guide with Aspose.Cells](/cells/english/python/workbook-operations/create-excel-workbook-python-step-by-step-guide-with-aspose/)
- [Create Excel Workbook Python – Full Guide with Aspose.Cells](/cells/english/python/formatting/create-excel-workbook-python-full-guide-with-aspose-cells/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}