---
category: general
date: 2026-12-28
description: ลบ autofilter จาก Excel ด้วย C# และ Aspose.Cells เรียนรู้วิธีการลบ autofilter
  ปิดการทำงานของ autofilter และลบตัวกรองตาราง Excel ในไม่กี่ขั้นตอนง่าย ๆ.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- remove autofilter from excel
- how to delete autofilter
- turn off autofilter
- delete excel table filter
language: th
lastmod: 2026-12-28
og_description: ลบ Autofilter จาก Excel ได้ทันที ตามคำแนะนำนี้เพื่อทำการลบ Autofilter
  ปิดการทำงานของ Autofilter และทำความสะอาดตาราง Excel ด้วย Aspose.Cells.
og_image_alt: Screenshot showing Excel worksheet after remove autofilter from excel
og_title: ลบ Autofilter จาก Excel ด้วย Aspose.Cells – คู่มือ C# อย่างรวดเร็ว
schemas:
- author: Aspose
  dateModified: '2026-12-28'
  description: remove autofilter from excel using C# and Aspose.Cells. Learn how to
    delete autofilter, turn off autofilter, and delete excel table filter in a few
    simple steps.
  headline: How to remove autofilter from Excel with Aspose.Cells
  type: TechArticle
tags:
- Aspose.Cells
- C#
- Excel automation
title: วิธีลบตัวกรองอัตโนมัติจาก Excel ด้วย Aspose.Cells
url: /th/net/excel-autofilter-validation/how-to-remove-autofilter-from-excel-with-aspose-cells/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# วิธีลบ autofilter จาก Excel ด้วย Aspose.Cells

หากคุณต้องการ **remove autofilter from Excel** คู่มือนี้จะแสดงวิธีแก้ไขที่สมบูรณ์และพร้อมใช้งาน ไม่ว่าจะคุณกำลังทำความสะอาดรายงาน, เตรียมข้อมูลสำหรับการนำเข้า, หรือแค่ต้องการเวิร์กบุ๊กที่เรียบร้อย คุณจะได้เรียนรู้วิธีลบ autofilter, ปิด autofilter, และลบ excel table filter ด้วย Aspose.Cells API

บทเรียนนี้ครอบคลุมทุกอย่างที่คุณต้องการ: แพ็กเกจ NuGet ที่จำเป็น, การอธิบายโค้ดทีละขั้นตอน, และเคล็ดลับการจัดการกรณีขอบเช่นตารางหลายตารางบนชีตเดียวกัน เมื่อจบคุณจะมีเมธอด C# ที่สามารถนำกลับมาใช้ใหม่ได้ซึ่งลบ UI ของ AutoFilter แต่ยังคงรักษาข้อมูลตารางไว้

## ลบ autofilter จาก Excel – ภาพรวม

ส่วนนี้สรุปปัญหาและวิธีแก้ไขระดับสูงอย่างสั้น ๆ คุณจะโหลดเวิร์กบุ๊ก, ค้นหาตารางเป้าหมาย, ล้าง AutoFilter ของมัน, แล้วบันทึกไฟล์กลับไปยังดิสก์ รูปแบบเดียวกันนี้สามารถนำไปใช้กับเวิร์กบุ๊กใด ๆ ที่มีฟิลเตอร์ระดับตารางได้

## ข้อกำหนดเบื้องต้น

ก่อนเริ่มทำงาน โปรดตรวจสอบว่าคุณมี:

* .NET 6.0 หรือใหม่กว่า (โค้ดนี้ยังทำงานได้กับ .NET Core 3.1 และ .NET Framework 4.7+)
* Visual Studio 2022 หรือ IDE C# ที่คุณชื่นชอบ
* ใบอนุญาต Aspose.Cells (รุ่นทดลองฟรีใช้สำหรับการทดสอบได้)
* เวิร์กบุ๊กที่มี AutoFilter อยู่แล้ว (ไฟล์ตัวอย่าง `TableWithAutoFilter.xlsx` ถูกใช้ในตัวอย่าง)

## ติดตั้ง Aspose.Cells

เพิ่มแพ็กเกจ Aspose.Cells ลงในโปรเจกต์ของคุณ:

```bash
dotnet add package Aspose.Cells
```

หรือใช้ NuGet Package Manager UI ใน Visual Studio แพ็กเกจนี้จะให้คลาส `Workbook`, `Worksheet`, และ `Table` ที่จำเป็นสำหรับการจัดการไฟล์ Excel

## ขั้นตอนที่ 1: โหลดเวิร์กบุ๊กที่มีตารางพร้อม AutoFilter

```csharp
using Aspose.Cells;

// Provide the full path to the source workbook
string sourcePath = @"C:\Data\TableWithAutoFilter.xlsx";

Workbook workbook = new Workbook(sourcePath);
```

*Why this step matters*: การโหลดเวิร์กบุ๊กจะสร้างการแสดงผลในหน่วยความจำของไฟล์ Excel ทำให้คุณสามารถตรวจสอบและแก้ไขเนื้อหาได้โดยไม่ต้องเปิด Excel จริง

## ขั้นตอนที่ 2: เข้าถึง worksheet ที่บรรจุตาราง

```csharp
// Index 0 refers to the first worksheet; adjust if your table is elsewhere
Worksheet worksheet = workbook.Worksheets[0];
```

หากคุณมีหลาย worksheet คุณสามารถหาชีตที่ต้องการโดยใช้ชื่อได้:

```csharp
Worksheet worksheet = workbook.Worksheets["DataSheet"];
```

## ขั้นตอนที่ 3: ดึงตาราง (ListObject) ที่คุณต้องการทำความสะอาด

```csharp
// The first ListObject on the sheet is accessed with index 0
Table table = worksheet.ListObjects[0];
```

*Tip*: เมื่อชีตมีหลายตาราง ให้วนลูป `worksheet.ListObjects` แล้วเลือกตารางที่ `DisplayName` ตรงกับเป้าหมายของคุณ

## ขั้นตอนที่ 4: ลบ AutoFilter ขณะยังคงตารางอยู่ครบ

```csharp
// Clear any filter criteria applied to the table
if (table.AutoFilter != null)
{
    // Remove all filter columns – this effectively turns off the AutoFilter UI
    table.AutoFilter.FilterColumns.Clear();
}
```

โค้ดด้านบน **turns off autofilter** สำหรับตารางที่เลือกโดยไม่ลบตารางออก ทั้งแถวทั้งหมดยังคงแสดงอยู่ และสูตรที่อ้างอิงตารางจะทำงานต่อไป

### วิธีลบ autofilter จากหลายตาราง

```csharp
foreach (Table tbl in worksheet.ListObjects)
{
    if (tbl.AutoFilter != null)
    {
        tbl.AutoFilter.FilterColumns.Clear(); // delete autofilter for each table
    }
}
```

ลูปนี้ทำให้ **how to delete autofilter** จากทุกตารางบนชีตถูกจัดการในรอบเดียว

## ขั้นตอนที่ 5: บันทึกเวิร์กบุ๊กโดยไม่มี UI ของ AutoFilter

```csharp
// Choose a new file name to avoid overwriting the original
string outputPath = @"C:\Data\Output_NoAutoFilter.xlsx";
workbook.Save(outputPath);
```

หลังจากบันทึก การเปิด `Output_NoAutoFilter.xlsx` ใน Excel จะเห็นตารางที่ไม่มี dropdown ฟิลเตอร์ใด ๆ — พอดีกับที่คุณคาดหวังเมื่อ **remove autofilter from excel**

## ตัวอย่างเต็มที่สามารถรันได้

ด้านล่างเป็นโปรแกรมครบชุดที่รวมทุกขั้นตอนเข้าด้วยกัน คัดลอกไปยังแอปพลิเคชันคอนโซลและรันได้เลย

```csharp
using System;
using Aspose.Cells;

namespace RemoveAutoFilterDemo
{
    class Program
    {
        static void Main()
        {
            // Paths – adjust to your environment
            string sourcePath = @"C:\Data\TableWithAutoFilter.xlsx";
            string outputPath = @"C:\Data\Output_NoAutoFilter.xlsx";

            // 1. Load workbook
            Workbook workbook = new Workbook(sourcePath);

            // 2. Get the first worksheet
            Worksheet worksheet = workbook.Worksheets[0];

            // 3. Ensure the worksheet contains at least one table
            if (worksheet.ListObjects.Count == 0)
            {
                Console.WriteLine("No tables found on the worksheet.");
                return;
            }

            // 4. Access the first table (ListObject)
            Table table = worksheet.ListObjects[0];

            // 5. Remove the AutoFilter – this **turns off autofilter** for the table
            if (table.AutoFilter != null)
            {
                table.AutoFilter.FilterColumns.Clear();
            }

            // Optional: remove autofilter from all tables on the sheet
            // foreach (Table tbl in worksheet.ListObjects)
            // {
            //     if (tbl.AutoFilter != null) tbl.AutoFilter.FilterColumns.Clear();
            // }

            // 6. Save the modified workbook
            workbook.Save(outputPath);

            Console.WriteLine($"AutoFilter removed. Saved file: {outputPath}");
        }
    }
}
```

**Expected output**  
เมื่อคุณรันโปรแกรม คอนโซลจะแสดงผล:

```
AutoFilter removed. Saved file: C:\Data\Output_NoAutoFilter.xlsx
```

การเปิดไฟล์ Excel ที่ได้จะเห็นตารางที่ไม่มีลูกศรฟิลเตอร์ใด ๆ ยืนยันว่าการดำเนินการ **delete excel table filter** สำเร็จ

## คำถามที่พบบ่อยและ

## สิ่งที่คุณควรเรียนต่อไป?

บทเรียนต่อไปนี้ครอบคลุมหัวข้อที่เกี่ยวข้องอย่างใกล้ชิดและต่อยอดจากเทคนิคที่แสดงในคู่มือนี้ แต่ละแหล่งรวมตัวอย่างโค้ดทำงานเต็มรูปแบบพร้อมคำอธิบายทีละขั้นตอน เพื่อช่วยให้คุณเชี่ยวชาญฟีเจอร์ API เพิ่มเติมและสำรวจแนวทางการทำงานอื่น ๆ ในโครงการของคุณเอง

- [วิธีลบ autofilter จากตาราง Excel ด้วย C#](/cells/english/net/excel-autofilter-validation/how-to-remove-autofilter-from-excel-tables-using-c/)
- [ลบ AutoFilter จาก Excel – คู่มือ C# ฉบับเต็ม](/cells/english/net/excel-autofilter-validation/remove-autofilter-from-excel-complete-c-guide/)
- [ลบ UI ฟิลเตอร์ใน Excel ด้วย C# – ปุ่ม Remove AutoFilter](/cells/english/net/excel-autofilter-validation/clear-filter-ui-in-excel-with-c-remove-autofilter-button/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}