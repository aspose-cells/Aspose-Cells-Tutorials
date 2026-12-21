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
language: th
lastmod: 2026-12-20
og_description: สร้างไฟล์ Excel ด้วย Python, แทรกวันที่, กำหนดรูปแบบ mm/dd/yyyy, เติมสีให้เซลล์ตามวันที่และบันทึกเป็น
  XLSX – คู่มือขั้นตอนเต็ม.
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
title: วิธีสร้างเวิร์กบุ๊ก Excel ด้วย Python และจัดรูปแบบวันที่
url: /th/python/formatting/how-to-create-excel-workbook-in-python-and-format-dates/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# วิธีสร้าง Excel workbook ใน Python และจัดรูปแบบวันที่

หากคุณต้องการ **create Excel workbook Python** และใช้สัญญาณภาพตามวันที่ คู่มือนี้จะแสดงขั้นตอนที่แน่นอน คุณจะได้เห็นวิธีแทรกวันที่ลงในเซลล์ Excel, จัดรูปแบบเซลล์ด้วย `mm/dd/yyyy`, เติมสีให้เซลล์ตามวันที่, และสุดท้าย **save workbook as XLSX**.

การทำงานกับวันที่ในสเปรดชีตเป็นความต้องการทั่วไปสำหรับการรายงาน, แดชบอร์ด, และการตรวจสอบข้อมูล เมื่อจบบทเรียนนี้คุณจะมีสคริปต์พร้อมรันที่สร้าง workbook ที่วันที่ของเมื่อวานถูกไฮไลท์เป็นสีชมพู ทำให้แนวโน้มปรากฏชัดเจนทันที.

## ข้อกำหนดเบื้องต้น

* ติดตั้ง Python 3.8+  
* แพคเกจ Python `aspose-cells` (ไลบรารีเชิงพาณิชย์ที่ใช้ในตัวอย่าง)  
* ความคุ้นเคยพื้นฐานกับฟังก์ชัน Python และโค้ดเชิงวัตถุ  

คุณสามารถติดตั้งแพคเกจ Aspose.Cells ด้วย pip:

```bash
pip install aspose-cells
```

> **Note:** Aspose.Cells มีโหมดประเมินผลฟรีที่ทำงานโดยไม่ต้องมีลายเซ็นสำหรับการทดสอบ.

## ขั้นตอนที่ 1: ตั้งค่าโครงสร้างโปรเจกต์

สร้างโฟลเดอร์ใหม่สำหรับบทเรียน เช่น `excel_date_demo`. ภายในโฟลเดอร์นั้นให้เพิ่มไฟล์ชื่อ `main.py`. การแยกสคริปต์ออกทำให้การรันและการนำกลับมาใช้ใหม่ทำได้ง่าย.

```text
excel_date_demo/
├── main.py
└── README.md   # optional documentation
```

## ขั้นตอนที่ 2: สร้าง Excel workbook ใน Python

ขั้นตอนแรกที่ทำได้คือ **create Excel workbook Python** ด้วย Aspose.Cells. อ็อบเจ็กต์ `Workbook` แทนไฟล์ทั้งหมด และแผ่นงานแรกพร้อมสำหรับการใส่ข้อมูล.

```python
# main.py
from aspose.cells import Workbook, FormatConditionType, BackgroundType, TimePeriodType, SaveFormat
from aspose.pydrawing import Color
from datetime import datetime

# Create a new workbook and get the first worksheet
workbook = Workbook()
worksheet = workbook.worksheets[0]
```

การสร้าง workbook แบบนี้ให้คุณควบคุมแผ่นงาน, เซลล์, และการจัดรูปแบบได้เต็มที่โดยไม่ต้องเปิด Excel เอง.

## ขั้นตอนที่ 3: แทรกวันที่ลงในเซลล์ Excel

ต่อไป, **insert dates into Excel cells**. ตัวอย่างนี้เขียนวันที่ตัวอย่างสองวัน—30 กรกฎาคม 2008 และ 3 สิงหาคม 2008—ลงในเซลล์ `I19` และ `K20`. คุณสามารถขยายดิกชันนารีด้วยวันที่ใดก็ได้ที่ต้องการ.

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

บรรทัด `style.number = 30` ทำให้ **format cells with mm/dd/yyyy** ตามที่ต้องการ, ทำให้ Excel แสดงวันที่ตรงตามที่กำหนด.

## ขั้นตอนที่ 4: กำหนดการจัดรูปแบบเชิงเงื่อนไขเพื่อเติมสีให้เซลล์ตามวันที่

ตอนนี้เราจะจัดการกับความต้องการ **color cells based on date**. Aspose.Cells รองรับประเภทการจัดรูปแบบเชิงเงื่อนไข, รวมถึง `TIME_PERIOD`. เราจะไฮไลท์เซลล์ใดก็ตามที่มีวันที่ตรงกับ “Yesterday”.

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

บรรทัด `condition.time_period = TimePeriodType.YESTERDAY` บอก Excel ให้ประเมินแต่ละเซลล์ในช่วงและใส่พื้นหลังสีชมพูเมื่อวันที่เท่ากับวันที่ของเมื่อวาน.

### ป้ายกำกับเสริมเพื่อความชัดเจน

การเพิ่มป้ายกำกับช่วยให้ผู้อ่านเข้าใจว่าทำไมเซลล์ถึงถูกเติมสี.

```python
# Optional: add a label indicating the condition
worksheet.cells["I20"].put_value("Yesterday")
```

## ขั้นตอนที่ 5: ปรับขนาดคอลัมน์อัตโนมัติเพื่อให้เซลล์ที่จัดรูปแบบมองเห็นได้เต็มที่

Excel อาจตัดเนื้อหาเซลล์ถ้าความกว้างคอลัมน์แคบเกินไป. การปรับขนาดอัตโนมัติทำให้วันที่และพื้นหลังสีชมพูมองเห็นได้เต็มที่.

```python
# Auto‑fit column L (index 12) to show the formatted cells
worksheet.auto_fit_column(12)
```

## ขั้นตอนที่ 6: บันทึก workbook เป็น XLSX

สุดท้าย, เรา **save workbook as XLSX**. เลือกไดเรกทอรีที่คุณมีสิทธิ์เขียน; สคริปต์จะแสดงพาธเต็มเมื่อบันทึกเสร็จ.

```python
# Save the workbook
output_path = "TimePeriodExample.xlsx"   # adjust path as needed
workbook.save(output_path, SaveFormat.XLSX)

print(f"Workbook saved to: {output_path}")
```

การรัน `main.py` จะสร้าง `TimePeriodExample.xlsx` ในโฟลเดอร์เดียวกัน. การเปิดไฟล์ใน Excel จะแสดงวันที่สองวัน, ทั้งสองจัดรูปแบบเป็น `mm/dd/yyyy`. หากวันใดเป็นวันของเมื่อวาน, พื้นหลังเซลล์จะเป็นสีชมพู.

## ขั้นตอนที่ 7: ตรวจสอบผลลัพธ์

เพื่อยืนยันว่าทุกอย่างทำงานได้:

1. เปิด `TimePeriodExample.xlsx` ใน Microsoft Excel หรือ LibreOffice Calc.  
2. ตรวจสอบว่าเซลล์ `I19` และ `K20` แสดงวันที่ในรูปแบบ `mm/dd/yyyy`.  
3. หากหนึ่งในวันที่เท่ากับวันที่ของเมื่อวาน, พื้นหลังเซลล์ควรเป็นสีชมพู.  
4. ป้าย “Yesterday” ปรากฏในเซลล์ `I20`.

หากสีไม่ปรากฏ, ตรวจสอบให้แน่ใจว่าช่วงการจัดรูปแบบเชิงเงื่อนไข (`I19:K20`) ครอบคลุมเซลล์เป้าหมายและค่าสถิต `TimePeriodType.YESTERDAY` ถูกตั้งค่าอย่างถูกต้อง.

## ความแปรผันทั่วไปและกรณีขอบ

| สถานการณ์ | การปรับเปลี่ยน |
|-----------|------------|
| **ช่วงวันที่ต่างกัน** | เปลี่ยนสตริงช่วงใน `add_range("I19:K20")` ให้ตรงกับข้อมูลของคุณ. |
| **ช่วงเวลาอื่น** | แทนที่ `TimePeriodType.YESTERDAY` ด้วย `TODAY`, `LAST_WEEK`, `NEXT_MONTH` เป็นต้น. |
| **หลายสี** | เพิ่มเงื่อนไขเพิ่มเติมใน `cond_range` เดียวกันโดยใช้ค่า `background_color` ที่ต่างกัน. |
| **ชุดข้อมูลขนาดใหญ่** | วนลูปผ่านแถวโดยโปรแกรมและใช้การจัดรูปแบบเชิงเงื่อนไขกับคอลัมน์ทั้งหมด (เช่น `"A2:A1000"`). |
| **ไม่มีลิขสิทธิ์ Aspose** | โหมดประเมินผลทำงานได้, แต่จะมีลายน้ำปรากฏในไฟล์ที่บันทึก. ควรซื้อไลเซนส์สำหรับการใช้งานจริง. |

## เคล็ดลับมืออาชีพ: ใช้ตรรกะการจัดรูปแบบซ้ำ

หากคุณต้องการใช้กฎ **color cells based on date** เดียวกันในหลายแผ่นงาน, ให้ห่อหุ้มตรรกะในฟังก์ชัน:

```python
def apply_yesterday_highlight(worksheet, address_range):
    cond_range = worksheet.conditional_formattings.add_range(address_range)
    cond_index = cond_range.add_condition(FormatConditionType.TIME_PERIOD)
    condition = cond_range[cond_index]
    condition.style.background_color = Color.pink
    condition.style.pattern = BackgroundType.SOLID
    condition.time_period = TimePeriodType.YESTERDAY
```

เรียก `apply_yesterday_highlight(worksheet, "I19:K20")` ที่ใดที่คุณต้องการกฎนี้.

## สรุป

ตอนนี้คุณรู้วิธี **create Excel workbook Python**, **insert dates into Excel cells**, **format cells with mm/dd/yyyy**, **color cells based on date**, และ **save workbook as XLSX** ด้วย Aspose.Cells. สคริปต์เต็มทำงานโดยไม่ต้องติดตั้ง Excel ภายนอกและสร้างไฟล์ที่ดูเป็นมืออาชีพพร้อมสำหรับการรายงานหรือการทำอัตโนมัติต่อไป.

ต่อไป, สำรวจหัวข้อที่เกี่ยวข้องเช่น:

* เพิ่มแผนภูมิที่ตอบสนองต่อการจัดรูปแบบเชิงเงื่อนไข  
* ส่งออก workbook เป็น PDF ด้วย `SaveFormat.PDF`  
* ใช้ทางเลือกโอเพ่นซอร์สเช่น `openpyxl` สำหรับการจัดสไตล์พื้นฐาน  

ทดลองกับช่วงวันที่, สี, และกฎเชิงเงื่อนไขต่าง ๆ เพื่อให้เหมาะกับกรณีการใช้งานของคุณ. Happy coding!

## สิ่งที่คุณควรเรียนต่อไป?

บทเรียนต่อไปนี้ครอบคลุมหัวข้อที่เกี่ยวข้องอย่างใกล้ชิดซึ่งต่อยอดจากเทคนิคที่แสดงในคู่มือนี้. แต่ละแหล่งข้อมูลมีตัวอย่างโค้ดทำงานเต็มรูปแบบพร้อมคำอธิบายทีละขั้นตอนเพื่อช่วยคุณเชี่ยวชาญฟีเจอร์ API เพิ่มเติมและสำรวจวิธีการทำงานทางเลือกในโครงการของคุณ.

- [สร้าง Excel Workbook Python ด้วย Aspose.Cells](/cells/english/python/workbook-operations/create-excel-workbook-python-with-aspose-cells/)
- [สร้าง Excel Workbook Python – คู่มือขั้นตอนโดยละเอียดด้วย Aspose.Cells](/cells/english/python/workbook-operations/create-excel-workbook-python-step-by-step-guide-with-aspose/)
- [สร้าง Excel Workbook Python – คู่มือเต็มรูปแบบด้วย Aspose.Cells](/cells/english/python/formatting/create-excel-workbook-python-full-guide-with-aspose-cells/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}