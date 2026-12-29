---
category: general
date: 2026-12-28
description: สร้างเวิร์กบุ๊ก Excel ใน C# และตั้งชื่อแผ่นงาน Excel ขณะเขียนเมตาดาต้ากำหนดเอง
  ทำตามคำแนะนำขั้นตอนต่อขั้นตอนนี้เพื่อสร้างไฟล์ XLSB
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create excel workbook
- set worksheet name
- name excel worksheet
- create worksheet with name
- write custom metadata
language: th
lastmod: 2026-12-28
og_description: สร้างไฟล์ Excel workbook ด้วย C# และตั้งชื่อ worksheet ของ Excel ขณะเขียนเมตาดาต้าตามต้องการ
  บทเรียนนี้แสดงวิธีแก้ปัญหาที่สมบูรณ์และสามารถรันได้
og_image_alt: Create excel workbook illustration showing a saved XLSB file with custom
  metadata
og_title: สร้างเวิร์กบุ๊ก Excel และตั้งชื่อแผ่นงานใน C# – คู่มือเต็ม
schemas:
- author: Aspose
  dateModified: '2026-12-28'
  description: Create excel workbook in C# and name excel worksheet while writing
    custom metadata. Follow this step‑by‑step guide to generate an XLSB file.
  headline: Create excel workbook and set worksheet name in C#
  type: TechArticle
- description: Create excel workbook in C# and name excel worksheet while writing
    custom metadata. Follow this step‑by‑step guide to generate an XLSB file.
  name: Create excel workbook and set worksheet name in C#
  steps:
  - name: Expected result
    text: '* A file named `output.xlsb` appears in the specified directory. * Opening
      the file in Excel shows a single sheet titled **DataSheet**. * In **File → Info
      → Properties → Advanced Properties → Custom**, you’ll find the two custom properties
      (`ReportId` = 12345, `GeneratedBy` = MyApp).'
  - name: Adding multiple worksheets with specific names
    text: 'If your report needs several sheets, repeat the `Add` method:'
  - name: Handling existing files
    text: Attempting to overwrite a file that is open in Excel throws an `IOException`.
      Wrap the `Save` call in a `try/catch` block and either close the file or choose
      a new name.
  - name: Setting worksheet‑level data
    text: 'To populate cells, use the `Cells` collection of a worksheet:'
  - name: Setting workbook‑level custom properties
    text: If you need metadata that applies to the whole workbook (as shown in Step
      3), keep using `workbook.CustomDocumentProperties`. There is no separate worksheet‑level
      custom‑property collection in Aspose.Cells.
  type: HowTo
tags:
- C#
- Aspose.Cells
- Excel automation
title: สร้างสมุดงาน Excel และตั้งชื่อแผ่นงานใน C#
url: /th/net/excel-workbook/create-excel-workbook-and-set-worksheet-name-in-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# สร้าง excel workbook และตั้งชื่อ worksheet ใน C#

หากคุณต้องการ **create excel workbook** อย่างอัตโนมัติ คู่มือนี้จะแสดงให้คุณเห็นอย่างชัดเจน คุณจะได้เรียนรู้วิธีตั้งชื่อ worksheet, เพิ่ม custom metadata, และบันทึกไฟล์เป็น binary XLSB workbook—ทั้งหมดในไม่กี่ขั้นตอนสั้น ๆ

การทำงานกับไฟล์ Excel เป็นความต้องการทั่วไปสำหรับการรายงาน, การส่งออกข้อมูล, หรือการสร้างเอกสารอัตโนมัติ บทเรียนนี้ครอบคลุมทุกอย่างที่คุณต้องการ ตั้งแต่การตั้งค่าโครงการจนถึงไฟล์ที่บันทึกเสร็จสิ้น และใช้ไลบรารี Aspose.Cells เนื่องจากสามารถจัดการรูปแบบ XLSB ได้โดยไม่ต้องติดตั้ง Microsoft Office บนเครื่องโฮสต์

## ข้อกำหนดเบื้องต้น

* .NET 6.0 SDK หรือรุ่นที่ใหม่กว่า (โค้ดนี้ยังทำงานได้กับ .NET Framework 4.6+).  
* สภาพแวดล้อมการพัฒนา เช่น Visual Studio 2022 หรือ VS Code.  
* แพ็กเกจ NuGet **Aspose.Cells for .NET** (`Install-Package Aspose.Cells`).  
* สิทธิ์การเขียนไปยังไดเรกทอรีผลลัพธ์ที่คุณระบุ.

ไม่ต้องมีการกำหนดค่าเพิ่มเติม; ไลบรารีมาพร้อมกับ codec ทั้งหมดที่จำเป็นสำหรับ XLSB.

## ขั้นตอนที่ 1: Create excel workbook ด้วย Aspose.Cells

การดำเนินการแรกคือการสร้างอ็อบเจ็กต์ **Workbook** นี้เป็นตัวแทนของไฟล์ Excel ทั้งหมดและให้คุณเข้าถึงคอลเลกชันของ worksheets

```csharp
using System;
using Aspose.Cells;

namespace ExcelDemo
{
    class Program
    {
        static void Main()
        {
            // Step 1: Create a new workbook instance
            Workbook workbook = new Workbook();

            // The workbook automatically contains one default worksheet at index 0
            Worksheet sheet = workbook.Worksheets[0];
```

การสร้าง workbook ด้วยวิธีนี้ทำให้ไฟล์อยู่ **in memory** และพร้อมสำหรับการแก้ไขต่อไปก่อนที่คุณจะบันทึกลงดิสก์

## ขั้นตอนที่ 2: Set worksheet name (ตั้งชื่อ worksheet)

เมื่อคุณมีอ้างอิงถึง worksheet แล้ว คุณสามารถ **set worksheet name** ได้ การตั้งชื่อที่มีความหมายช่วยให้ไฟล์อ่านง่ายเมื่อผู้ใช้เปิดในภายหลัง

```csharp
            // Step 2: Rename the default worksheet
            sheet.Name = "DataSheet";

            // Alternative: create a new worksheet with a specific name
            // Worksheet newSheet = workbook.Worksheets.Add("Summary");
```

คุณสมบัติ `Name` เป็นวิธีที่ตรงที่สุดในการ **name excel worksheet** หากคุณต้องการ **create worksheet with name** ในภายหลัง ให้ใช้ overload `Add(string)` ตามที่แสดงในคอมเมนต์

## ขั้นตอนที่ 3: Write custom metadata (เขียน custom metadata)

excel workbook สามารถเก็บคู่คีย์‑ค่าใด ๆ ที่เรียกว่า *custom document properties* ซึ่งมีประโยชน์สำหรับการติดตาม Report IDs, ข้อมูลผู้เขียน, หรือบริบททางธุรกิจอื่น ๆ

```csharp
            // Step 3: Add custom document properties to the workbook
            workbook.CustomDocumentProperties.Add("ReportId", 12345);
            workbook.CustomDocumentProperties.Add("GeneratedBy", "MyApp");
```

คอลเลกชัน `CustomDocumentProperties` ทำงานคล้ายกับดิกชันนารี แต่ละรายการจะถูกบันทึกไว้ในไฟล์ XLSX/XLSB และสามารถอ่านกลับโดยเครื่องมืออื่นหรือการรันแอปพลิเคชันในภายหลัง

## ขั้นตอนที่ 4: Save the workbook ในรูปแบบ binary XLSB

สุดท้าย ให้บันทึก workbook ลงดิสก์โดยใช้เมธอด `Save` ค่า enum `SaveFormat.Xlsb` บอก Aspose.Cells ให้เขียนไฟล์ binary XLSB ซึ่งมีขนาดกะทัดรัดกว่ามาตรฐาน XLSX

```csharp
            // Step 4: Save the workbook as an XLSB file
            string outputPath = @"YOUR_DIRECTORY\output.xlsb";
            workbook.Save(outputPath, SaveFormat.Xlsb);

            Console.WriteLine($"Workbook saved successfully to {outputPath}");
        }
    }
}
```

เมื่อคุณรันโปรแกรม คุณจะเห็นข้อความในคอนโซลยืนยันตำแหน่งของไฟล์ที่สร้างใหม่

### ผลลัพธ์ที่คาดหวัง

* ไฟล์ชื่อ `output.xlsb` ปรากฏในไดเรกทอรีที่ระบุ.  
* การเปิดไฟล์ใน Excel จะเห็นแผ่นเดียวที่มีชื่อ **DataSheet**.  
* ใน **File → Info → Properties → Advanced Properties → Custom** คุณจะพบ custom properties สองรายการ (`ReportId` = 12345, `GeneratedBy` = MyApp).

![Create excel workbook illustration](image.png){.align-center alt="ภาพประกอบการสร้าง excel workbook แสดงไฟล์ XLSB ที่บันทึกแล้วพร้อม custom metadata"}

## ความแตกต่างทั่วไปและกรณีขอบ

### การเพิ่มหลาย worksheet พร้อมชื่อเฉพาะ

หากรายงานของคุณต้องการหลายแผ่น ให้เรียกใช้เมธอด `Add` ซ้ำ:

```csharp
Worksheet summary = workbook.Worksheets.Add("Summary");
Worksheet details = workbook.Worksheets.Add("Details");
```

### การจัดการไฟล์ที่มีอยู่แล้ว

การพยายามเขียนทับไฟล์ที่เปิดอยู่ใน Excel จะทำให้เกิด `IOException` ให้ห่อการเรียก `Save` ด้วยบล็อก `try/catch` และปิดไฟล์หรือเลือกชื่อใหม่

```csharp
try
{
    workbook.Save(outputPath, SaveFormat.Xlsb);
}
catch (IOException ex)
{
    Console.WriteLine("File is in use. Choose a different name or close the file.");
}
```

### การตั้งค่าข้อมูลระดับ worksheet

เพื่อใส่ค่าลงในเซลล์ ใช้คอลเลกชัน `Cells` ของ worksheet:

```csharp
sheet.Cells["A1"].PutValue("Hello, world!");
sheet.Cells["B2"].PutValue(2024);
```

### การตั้งค่า custom properties ระดับ workbook

หากคุณต้องการ metadata ที่ใช้กับทั้ง workbook (เช่นในขั้นตอน 3) ให้ใช้ `workbook.CustomDocumentProperties` ต่อไป ไม่มีคอลเลกชัน custom‑property ระดับ worksheet แยกต่างหากใน Aspose.Cells

## เคล็ดลับระดับมืออาชีพ

* **Performance tip:** เมื่อสร้าง workbook ขนาดใหญ่ ให้ปิดการคำนวณอัตโนมัติ (`workbook.Settings.CalculateFormula = false`) จนกว่าจะเติมข้อมูลครบ.  
* **Memory tip:** สำหรับไฟล์ XLSB ขนาดใหญ่มาก ให้พิจารณาใช้ streaming APIs (`Workbook.CreateStream`) เพื่อหลีกเลี่ยงการโหลดไฟล์ทั้งหมดเข้าสู่หน่วยความจำ.  
* **Compatibility tip:** XLSB รองรับโดย Excel 2007 และรุ่นต่อไป หากต้องการสนับสนุนเวอร์ชันเก่า ให้เปลี่ยนเป็น `SaveFormat.Xlsx`.

## สรุป

ตอนนี้คุณรู้วิธี **create excel workbook**, **set worksheet name**, และ **write custom metadata** ด้วย Aspose.Cells ใน C# โซลูชันเต็มรูปแบบแสดงรูปแบบที่สะอาดและนำกลับมาใช้ใหม่ได้ ซึ่งคุณสามารถขยายต่อสำหรับรายงานหลาย‑sheet, metadata ที่ละเอียดขึ้น, หรือรูปแบบผลลัพธ์อื่น ๆ เช่น XLSX หรือ CSV

ต่อไปคุณอาจสำรวจ:

* **populate cells with data** (`sheet.Cells["A1"].PutValue("Hello")`);
* **apply styling** (`Style style = workbook.CreateStyle(); style.Font.Color = System.Drawing.Color.Blue;`);
* **export to PDF** (`workbook.Save("report.pdf", SaveFormat.Pdf)`).

หัวข้อเหล่านี้ต่อเนื่องจากแนวคิดที่อธิบายไว้ที่นี่และจะช่วยให้คุณสร้างโซลูชัน Excel ที่แข็งแรงและอัตโนมัติสำหรับแอปพลิเคชัน .NET ใด ๆ ขอให้สนุกกับการเขียนโค้ด!

## คุณควรเรียนรู้อะไรต่อไป?

บทเรียนต่อไปนี้ครอบคลุมหัวข้อที่เกี่ยวข้องอย่างใกล้ชิดและต่อยอดจากเทคนิคที่แสดงในคู่มือนี้ แต่ละแหล่งข้อมูลมีตัวอย่างโค้ดทำงานครบถ้วนพร้อมคำอธิบายทีละขั้นตอน เพื่อช่วยให้คุณเชี่ยวชาญฟีเจอร์ API เพิ่มเติมและสำรวจวิธีการทำงานแบบอื่นในโครงการของคุณ

- [สร้าง Excel Workbook – เพิ่ม Custom Properties และบันทึกเป็น XLSB](/cells/english/net/document-properties/create-excel-workbook-add-custom-properties-and-save-as-xlsb/)
- [สร้าง Excel Workbook และเขียนข้อมูลใน C# – คู่มือเต็มขั้นตอน](/cells/english/net/excel-workbook/create-excel-workbook-and-write-data-in-c-full-step-by-step/)
- [สร้าง excel workbook และเพิ่มวันที่ลงใน worksheet ใน C#](/cells/english/net/excel-workbook/create-excel-workbook-and-add-date-to-worksheet-in-c/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}