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
language: ru
lastmod: 2026-12-20
og_description: Создайте Excel‑книгу с помощью Python, вставьте даты, примените формат
  мм/дд/гггг, раскрасьте ячейки в зависимости от даты и сохраните как XLSX – полное
  пошаговое руководство.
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
title: Как создать книгу Excel в Python и отформатировать даты
url: /ru/python/formatting/how-to-create-excel-workbook-in-python-and-format-dates/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Как создать рабочую книгу Excel в Python и форматировать даты

Если вам нужно **create Excel workbook Python** и применять визуальные подсказки на основе дат, это руководство покажет вам точные шаги. Вы увидите, как вставлять даты в ячейки Excel, форматировать эти ячейки как `mm/dd/yyyy`, раскрашивать ячейки в зависимости от даты и, наконец, **save workbook as XLSX**.

Работа с датами в электронных таблицах — распространённая задача для отчётности, панелей мониторинга и проверки данных. К концу этого урока у вас будет готовый к запуску скрипт, который создаёт книгу, где даты вчерашнего дня выделены розовым цветом, делая тенденции сразу заметными.

## Prerequisites

Перед началом убедитесь, что у вас есть:

* Python 3.8+ установлен  
* Python‑пакет `aspose-cells` (коммерческая библиотека, используемая в примере)  
* Базовое знакомство с функциями Python и объектно‑ориентированным кодом  

Вы можете установить пакет Aspose.Cells с помощью pip:

```bash
pip install aspose-cells
```

> **Note:** Aspose.Cells предлагает бесплатный режим оценки, который работает без лицензии для целей тестирования.

## Step 1: Set up the project structure

Создайте новую папку для урока, например `excel_date_demo`. Внутри этой папки добавьте файл с именем `main.py`. Изоляция скрипта упрощает его запуск и повторное использование.

```text
excel_date_demo/
├── main.py
└── README.md   # optional documentation
```

## Step 2: Create Excel workbook in Python

Первый практический шаг — **create Excel workbook Python** с помощью Aspose.Cells. Объект `Workbook` представляет весь файл, а первый лист готов к вводу данных.

```python
# main.py
from aspose.cells import Workbook, FormatConditionType, BackgroundType, TimePeriodType, SaveFormat
from aspose.pydrawing import Color
from datetime import datetime

# Create a new workbook and get the first worksheet
workbook = Workbook()
worksheet = workbook.worksheets[0]
```

Создание книги таким способом даёт полный контроль над листами, ячейками и форматированием без запуска самого Excel.

## Step 3: Insert dates into Excel cells

Далее **insert dates into Excel cells**. В примере записываются две даты — 30 июля 2008 г. и 3 августа 2008 г. — в ячейки `I19` и `K20`. Вы можете расширить словарь любыми необходимыми датами.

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

Строка `style.number = 30` реализует требование **format cells with mm/dd/yyyy**, гарантируя, что Excel отобразит дату точно в нужном виде.

## Step 4: Define a conditional format to color cells based on date

Теперь решаем задачу **color cells based on date**. Aspose.Cells поддерживает типы условного форматирования, включая `TIME_PERIOD`. Мы выделим любой ячейку, содержащую дату «Вчера».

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

Строка `condition.time_period = TimePeriodType.YESTERDAY` указывает Excel проверять каждую ячейку в диапазоне и применять розовый фон, когда дата соответствует вчерашнему дню.

### Optional label for clarity

Добавление подписи помогает читателям понять, почему ячейка раскрашена.

```python
# Optional: add a label indicating the condition
worksheet.cells["I20"].put_value("Yesterday")
```

## Step 5: Auto‑fit columns so the formatted cells are fully visible

Excel может обрезать содержимое ячеек, если ширина столбцов слишком мала. Автоподгонка гарантирует, что даты и розовый фон будут полностью видны.

```python
# Auto‑fit column L (index 12) to show the formatted cells
worksheet.auto_fit_column(12)
```

## Step 6: Save workbook as XLSX

Наконец, **save workbook as XLSX**. Выберите каталог, в который у вас есть права записи; скрипт выведет полный путь после сохранения.

```python
# Save the workbook
output_path = "TimePeriodExample.xlsx"   # adjust path as needed
workbook.save(output_path, SaveFormat.XLSX)

print(f"Workbook saved to: {output_path}")
```

Запуск `main.py` создаёт `TimePeriodExample.xlsx` в той же папке. Открытие файла в Excel показывает две даты, обе отформатированные как `mm/dd/yyyy`. Если одна из дат совпадает с вчерашним днём, фон ячейки будет розовым.

## Step 7: Verify the result

Чтобы убедиться, что всё работает:

1. Откройте `TimePeriodExample.xlsx` в Microsoft Excel или LibreOffice Calc.  
2. Проверьте, что ячейки `I19` и `K20` отображают даты в формате `mm/dd/yyyy`.  
3. Если одна из дат равна вчерашней, фон ячейки должен быть розовым.  
4. Подпись «Yesterday» появляется в ячейке `I20`.

Если цвета не отображаются, убедитесь, что диапазон условного форматирования (`I19:K20`) охватывает целевые ячейки и что константа `TimePeriodType.YESTERDAY` установлена правильно.

## Common variations and edge cases

| Situation | Adjustment |
|-----------|------------|
| **Different date range** | Измените строку диапазона в `add_range("I19:K20")`, чтобы соответствовать вашим данным. |
| **Other time periods** | Замените `TimePeriodType.YESTERDAY` на `TODAY`, `LAST_WEEK`, `NEXT_MONTH` и т.д. |
| **Multiple colors** | Добавьте дополнительные условия к тому же `cond_range` с разными значениями `background_color`. |
| **Large datasets** | Программно пройдитесь по строкам и примените условное форматирование ко всему столбцу (например, `"A2:A1000"`). |
| **No Aspose license** | Режим оценки работает, но в сохранённом файле появится водяной знак. Приобретите лицензию для использования в продакшене. |

## Pro tip: reuse the formatting logic

Если вам нужно применять одно и то же правило **color cells based on date** во многих листах, вынесите логику в функцию:

```python
def apply_yesterday_highlight(worksheet, address_range):
    cond_range = worksheet.conditional_formattings.add_range(address_range)
    cond_index = cond_range.add_condition(FormatConditionType.TIME_PERIOD)
    condition = cond_range[cond_index]
    condition.style.background_color = Color.pink
    condition.style.pattern = BackgroundType.SOLID
    condition.time_period = TimePeriodType.YESTERDAY
```

Вызовите `apply_yesterday_highlight(worksheet, "I19:K20")` в любом месте, где требуется правило.

## Conclusion

Теперь вы знаете, как **create Excel workbook Python**, **insert dates into Excel cells**, **format cells with mm/dd/yyyy**, **color cells based on date** и **save workbook as XLSX** с помощью Aspose.Cells. Полный скрипт работает без установки внешнего Excel и создаёт профессионально выглядящий файл, готовый к отчётности или дальнейшей автоматизации.

Далее изучайте связанные темы, такие как:

* Добавление диаграмм, реагирующих на условное форматирование  
* Экспорт книги в PDF с помощью `SaveFormat.PDF`  
* Использование открытых альтернатив, таких как `openpyxl`, для базового стилирования  

Экспериментируйте с различными диапазонами дат, цветами и условными правилами, чтобы подобрать оптимальное решение для вашего случая. Happy coding!

## What Should You Learn Next?

Следующие уроки охватывают тесно связанные темы, расширяющие техники, продемонстрированные в этом руководстве. Каждый ресурс включает полностью работающие примеры кода с пошаговыми объяснениями, помогающими освоить дополнительные возможности API и исследовать альтернативные подходы в ваших проектах.

- [Create Excel Workbook Python with Aspose.Cells](/cells/english/python/workbook-operations/create-excel-workbook-python-with-aspose-cells/)
- [Create Excel Workbook Python – Step‑by‑Step Guide with Aspose.Cells](/cells/english/python/workbook-operations/create-excel-workbook-python-step-by-step-guide-with-aspose/)
- [Create Excel Workbook Python – Full Guide with Aspose.Cells](/cells/english/python/formatting/create-excel-workbook-python-full-guide-with-aspose-cells/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}