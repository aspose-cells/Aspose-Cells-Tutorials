---
category: general
date: 2026-12-20
description: Save excel file c# and apply alternating row colors by importing a DataTable
  and styling rows in just a few steps.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- save excel file c#
- apply alternating row colors
- import datatable to excel
- generate excel with alternating colors
- how to set row background color
language: th
lastmod: 2026-12-20
og_description: บันทึกไฟล์ Excel ด้วย C# และเพิ่มสีแถวสลับทันที เรียนรู้การนำเข้า
  DataTable, การจัดรูปแบบแถว, และการสร้างเวิร์กบุ๊กที่มีสไตล์
og_image_alt: C# console app saving an Excel workbook with alternating row colors
og_title: Save excel file c# – quick guide to alternating row colors
schemas:
- author: Aspose
  dateModified: '2026-12-20'
  description: Save excel file c# and apply alternating row colors by importing a
    DataTable and styling rows in just a few steps.
  headline: Save excel file c# with alternating row colors
  type: TechArticle
tags:
- C#
- Excel automation
- Aspose.Cells
title: บันทึกไฟล์ Excel ด้วย C# พร้อมสีแถวสลับ
url: /th/net/excel-colors-and-background-settings/save-excel-file-c-with-alternating-row-colors/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# บันทึกไฟล์ excel c# ด้วยสีแถวสลับ

หากคุณต้องการ **save excel file c#** และทำให้แถวอ่านง่ายขึ้น คู่มือนี้จะแสดงวิธีนำเข้า `DataTable` ใช้สีพื้นหลังสลับ และเขียนเวิร์กบุ๊กลงดิสก์ คุณจะได้เห็นตัวอย่างที่ทำงานได้ครบถ้วนโดยใช้เพียง Aspose.Cells และ .NET API พื้นฐาน

การส่งออกข้อมูลตารางเป็น Excel เป็นงานที่ทำบ่อยสำหรับการรายงาน การวิเคราะห์ และฟีเจอร์ให้ผู้ใช้ดาวน์โหลด เมื่อจบบทเรียนนี้คุณจะสามารถ **import datatable to excel**, **apply alternating row colors**, และ **save excel file c#** ด้วยการเรียกเมธอดเดียว

## ข้อกำหนดเบื้องต้น

* ติดตั้ง .NET 6.0 หรือใหม่กว่า
* มีใบอนุญาต Aspose.Cells for .NET (รุ่นทดลองฟรีใช้ได้สำหรับการพัฒนา)
* มีความรู้พื้นฐานเกี่ยวกับ `DataTable`
* Visual Studio 2022 หรือ IDE ที่รองรับ C# ใด ๆ

## ขั้นตอนที่ 1: ตั้งค่าโปรเจกต์และเพิ่ม Aspose.Cells

สร้างโปรเจกต์คอนโซลและเพิ่มแพ็กเกจ NuGet ของ Aspose.Cells:

```bash
dotnet new console -n ExcelStyler
cd ExcelStyler
dotnet add package Aspose.Cells
```

แพ็กเกจนี้ให้ `Workbook`, `Style` และประเภทที่เกี่ยวข้องที่จำเป็นสำหรับการ **save excel file c#** ด้วยการจัดรูปแบบแบบกำหนดเอง

## ขั้นตอนที่ 2: เตรียม DataTable ตัวอย่าง

เพื่อการสาธิต เราจะสร้าง `DataTable` ขนาดเล็ก แทนที่ด้วยแหล่งข้อมูลของคุณเองเมื่อจำเป็น

```csharp
using System;
using System.Data;

DataTable GetSampleData()
{
    var table = new DataTable("Report");
    table.Columns.Add("Id", typeof(int));
    table.Columns.Add("Name", typeof(string));
    table.Columns.Add("Score", typeof(double));

    table.Rows.Add(1, "Alice", 85.5);
    table.Rows.Add(2, "Bob", 92.0);
    table.Rows.Add(3, "Charlie", 78.3);
    table.Rows.Add(4, "Diana", 88.8);
    table.Rows.Add(5, "Ethan", 91.2);

    return table;
}
```

## ขั้นตอนที่ 3: สร้างเวิร์กบุ๊กและกำหนดสไตล์แถว

หัวใจของ **how to set row background color** คือการสร้าง `Style[]` ที่สลับระหว่างสองเฉดสี Aspose.Cells ให้คุณสร้างอ็อบเจ็กต์ `Style` ใหม่สำหรับแต่ละแถวและปรับแต่งการเติมสี

```csharp
using Aspose.Cells;
using System.Drawing;

// Create a new workbook
var workbook = new Workbook();

// Retrieve the source data
DataTable dataTable = GetSampleData();

// Build a style array – one style per data row
Style[] rowStyles = new Style[dataTable.Rows.Count];
for (int i = 0; i < rowStyles.Length; i++)
{
    // Create a new style instance
    rowStyles[i] = workbook.CreateStyle();

    // Alternate between LightYellow and LightCyan
    rowStyles[i].ForegroundColor = (i % 2 == 0) ? Color.LightYellow : Color.LightCyan;
    rowStyles[i].Pattern = BackgroundType.Solid;
}
```

**ทำไมวิธีนี้ถึงได้ผล**

* `CreateStyle()` คืนค่าสไตล์แยกที่ไม่ส่งผลต่อเซลล์อื่น
* การตั้งค่า `ForegroundColor` พร้อมกับ `Pattern = BackgroundType.Solid` จะเติมสีพื้นหลังของเซลล์
* การดำเนินการโมดูลัส (`i % 2`) สร้างเอฟเฟกต์สลับที่จำเป็นสำหรับ **apply alternating row colors**

## ขั้นตอนที่ 4: นำเข้า DataTable พร้อมอาร์เรย์สไตล์

ตอนนี้ให้นำเข้าข้อมูลไปยังเวิร์กชีตแรกพร้อมแนบอาร์เรย์สไตล์ที่สร้างไว้ล่วงหน้า `ImportDataTable` overload ที่รับ `Style[]` จะใช้สไตล์แต่ละอันกับแถวที่สอดคล้อง

```csharp
// Import the DataTable into the first worksheet, applying the style array
Worksheet sheet = workbook.Worksheets[0];
sheet.Cells.ImportDataTable(dataTable, true, "A1", rowStyles);
```

จุดสำคัญ:

* `true` บอก Aspose.Cells ให้เขียนหัวคอลัมน์
* `"A1"` ระบุตำแหน่งเซลล์ซ้ายบนที่ข้อมูลเริ่มต้น
* การให้ `rowStyles` รับประกันว่าแต่ละแถวที่นำเข้าจะได้รับสีพื้นหลังที่ถูกต้อง

## ขั้นตอนที่ 5: บันทึกเวิร์กบุ๊กที่มีสไตล์ลงดิสก์

สุดท้ายบันทึกเวิร์กบุ๊ก ขั้นตอนนี้ทำให้บรรลุเป้าหมาย **save excel file c#**

```csharp
using System.IO;

// Define the output path – adjust as needed
string outputPath = Path.Combine(
    Environment.GetFolderPath(Environment.SpecialFolder.Desktop),
    "StyledReport.xlsx");

// Save the workbook
workbook.Save(outputPath);

Console.WriteLine($"Workbook saved to: {outputPath}");
```

เมื่อคุณเปิด `StyledReport.xlsx` คุณจะเห็นแถวหัวตารางด้วยสไตล์เริ่มต้นและแต่ละแถวข้อมูลจะมีสีสลับเป็น LightYellow และ LightCyan

## ตัวอย่างทำงานเต็มรูปแบบ

คัดลอก วาง และรันโปรแกรมอิสระต่อไปนี้:



## คุณควรเรียนรู้อะไรต่อไป?

บทเรียนต่อไปนี้ครอบคลุมหัวข้อที่เกี่ยวข้องอย่างใกล้ชิดและต่อยอดจากเทคนิคที่แสดงในคู่มือนี้ แต่ละแหล่งข้อมูลมีตัวอย่างโค้ดที่ทำงานครบถ้วนพร้อมคำอธิบายทีละขั้นตอน เพื่อช่วยให้คุณเชี่ยวชาญฟีเจอร์ API เพิ่มเติมและสำรวจวิธีการทำงานแบบอื่นในโครงการของคุณ

- [ใช้สีแถวสลับใน Excel ด้วย C# – คู่มือเต็ม](/cells/english/net/excel-colors-and-background-settings/apply-alternating-row-colors-in-excel-with-c-complete-guide/)
- [เพิ่มสีพื้นหลังใน Excel – สไตล์แถวสลับใน C#](/cells/english/net/excel-colors-and-background-settings/add-background-color-excel-alternating-row-styles-in-c/)
- [วิธีเพิ่มสีคอลัมน์สลับใน Excel ด้วย C#](/cells/english/net/excel-colors-and-background-settings/how-to-add-alternating-column-colors-in-excel-using-c/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}