---
category: general
date: 2026-12-28
description: ส่งออก Excel เป็น PPTX ด้วย Aspose.Cells ใน C# . เรียนรู้วิธีแปลงแผ่นงาน
  Excel เป็น PowerPoint พร้อมรูปร่างที่แก้ไขได้ในไม่กี่นาที.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- export excel to pptx
- convert excel worksheet to powerpoint
- how to export excel as powerpoint
- generate pptx from excel
language: th
lastmod: 2026-12-28
og_description: ส่งออก Excel เป็น PPTX ด้วย Aspose.Cells ใน C# บทเรียนนี้จะแนะนำขั้นตอนการแปลงแผ่นงาน
  Excel ไปเป็น PowerPoint โดยคงรูปทรงที่แก้ไขได้และการจัดวางไว้
og_image_alt: Screenshot of a PowerPoint slide generated from an Excel sheet using
  Aspose.Cells
og_title: ส่งออก Excel เป็น PPTX – บทเรียน C# ฉบับสมบูรณ์สำหรับนักพัฒนา
schemas:
- author: Aspose
  dateModified: '2026-12-28'
  description: Export Excel to PPTX using Aspose.Cells in C#. Learn how to convert
    an Excel worksheet to PowerPoint with editable shapes in minutes.
  headline: Export Excel to PPTX with Aspose.Cells – step‑by‑step guide
  type: TechArticle
- description: Export Excel to PPTX using Aspose.Cells in C#. Learn how to convert
    an Excel worksheet to PowerPoint with editable shapes in minutes.
  name: Export Excel to PPTX with Aspose.Cells – step‑by‑step guide
  steps:
  - name: '**Create a new console project**'
    text: '**Create a new console project**'
  - name: '**Add the required NuGet packages**'
    text: '**Add the required NuGet packages**'
  - name: '**Copy `input.xlsx`** into the project root or a dedicated `data` folder.'
    text: '**Copy `input.xlsx`** into the project root or a dedicated `data` folder.'
  - name: '**Check shape editability** – Right‑click a shape in PowerPoint and choose
      **Edit Text**. If the option is available, the export succeeded.'
    text: '**Check shape editability** – Right‑click a shape in PowerPoint and choose
      **Edit Text**. If the option is available, the export succeeded.'
  - name: '**Missing shapes** – Ensure the original Excel shapes are not grouped with
      images; grouped objects may be rendered as a single image.'
    text: '**Missing shapes** – Ensure the original Excel shapes are not grouped with
      images; grouped objects may be rendered as a single image.'
  - name: '**Large ranges** – If the content looks cramped, increase the print area
      or adjust `FitToPages` to `(2,1)` to spread across two slides horizontally.'
    text: '**Large ranges** – If the content looks cramped, increase the print area
      or adjust `FitToPages` to `(2,1)` to spread across two slides horizontally.'
  type: HowTo
tags:
- Aspose.Cells
- C#
- PowerPoint automation
title: ส่งออก Excel ไปเป็น PPTX ด้วย Aspose.Cells – คู่มือแบบขั้นตอนต่อขั้นตอน
url: /th/net/converting-excel-files-to-other-formats/export-excel-to-pptx-with-aspose-cells-step-by-step-guide/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# ส่งออก Excel ไปยัง PPTX ด้วย Aspose.Cells – คู่มือขั้นตอนโดยละเอียด

หากคุณต้องการ **export Excel to PPTX** คู่มือนี้จะแสดงวิธีทำด้วย Aspose.Cells ใน C# ไม่ว่าคุณจะต้องการ *convert an Excel worksheet to PowerPoint* สำหรับสไลด์การขายหรือฝังข้อมูลสดในงานนำเสนอ ขั้นตอนต่อไปนี้จะช่วยให้คุณสร้างไฟล์ PPTX ที่คงไว้ซึ่งกล่องข้อความและรูปร่างที่สามารถแก้ไขได้

คุณจะได้เรียนรู้วิธีกำหนดค่า export options, กำหนดพื้นที่ worksheet, และสร้างสไลด์ที่ดูเหมือนกับช่วงข้อมูลต้นฉบับอย่างแม่นยำ บทเรียนนี้ยังครอบคลุมข้อผิดพลาดทั่วไป เช่น การคงความสามารถแก้ไขของรูปร่างและการปรับช่วงข้อมูลขนาดใหญ่ให้พอดีบนสไลด์เดียว สุดท้ายคุณจะสามารถ **generate PPTX from Excel** ในแอปพลิเคชัน .NET ใดก็ได้

## Prerequisites

ก่อนเริ่มทำงาน โปรดตรวจสอบว่าคุณมี:

* .NET 6.0 (หรือ .NET Framework 4.7.2+) ติดตั้งอยู่  
* สำเนา **Aspose.Cells** และ **Aspose.Slides** ที่มีลิขสิทธิ์ (รุ่นทดลองฟรีใช้สำหรับทดสอบได้)  
* IDE เช่น Visual Studio 2022 หรือ VS Code พร้อมส่วนขยาย C#  
* ไฟล์ Excel (`input.xlsx`) ที่มีข้อมูลและรูปร่างที่ต้องการส่งออก  

> **Pro tip:** เก็บ workbook ของ Excel ไว้ในโฟลเดอร์เดียวกับโปรเจกต์เพื่อหลีกเลี่ยงปัญหา path‑resolution ระหว่างการพัฒนา

## Export Excel to PPTX – setting up the project

1. **Create a new console project**  

   ```bash
   dotnet new console -n ExcelToPptxDemo
   cd ExcelToPptxDemo
   ```

2. **Add the required NuGet packages**  

   ```bash
   dotnet add package Aspose.Cells
   dotnet add package Aspose.Slides
   ```

3. **Copy `input.xlsx`** into the project root or a dedicated `data` folder.  

   โครงสร้างไฟล์ของคุณควรเป็นดังนี้:

   ```
   ExcelToPptxDemo/
   ├─ Program.cs
   ├─ input.xlsx
   └─ ExcelToPptxDemo.csproj
   ```

## Step 1: Load the Excel workbook that contains shapes

บรรทัดแรกของโค้ดเปิด workbook Aspose.Cells จะอ่านไฟล์โดยไม่ต้องติดตั้ง Microsoft Office

```csharp
using Aspose.Cells;
using Aspose.Slides;   // required for PPTX output

// Load the workbook
Workbook workbook = new Workbook("input.xlsx");
```

*ทำไมจึงสำคัญ:* การโหลด workbook ทำให้คุณเข้าถึง worksheets, charts, และวัตถุการวาด (shapes, text boxes) ที่คุณต้องการให้สามารถแก้ไขได้ใน PowerPoint ต่อไป

## Step 2: Configure export options to keep shapes editable

เมื่อทำการแปลง Excel ไปยัง PowerPoint คุณมักต้องการให้รูปร่างยังคงแก้ไขได้; หากไม่ตั้งค่า รูปร่างจะกลายเป็นภาพคงที่ คลาส `ImageOrPrintOptions` ช่วยควบคุมพฤติกรรมนี้

```csharp
// Configure export options
ImageOrPrintOptions exportOptions = new ImageOrPrintOptions
{
    SaveFormat = SaveFormat.Pptx,          // Target format
    ExportEditableShapes = true            // Preserve TextBox/Shape editability
};
```

*ทำไมจึงสำคัญ:* การตั้งค่า `ExportEditableShapes = true` ทำให้สไลด์ PPTX ที่สร้างขึ้นมีรูปร่าง PowerPoint แบบเนทีฟ ไม่ใช่ภาพที่แบนราบ ซึ่งจำเป็นสำหรับผู้ที่ต้องการปรับแต่งสไลด์หลังการส่งออก

## Step 3: Define the worksheet area to export and fit it to a single slide

คุณสามารถส่งออกทั้งแผ่นหรือช่วงเฉพาะได้ ที่นี่เราตั้งค่า print area (`A1:G20`) และบังคับให้เนื้อหาใส่บนสไลด์เดียว

```csharp
// Choose the first worksheet
Worksheet sheet = workbook.Worksheets[0];

// Define the printable area (adjust as needed)
sheet.PageSetup.PrintArea = "A1:G20";

// Fit the range to a single slide (1 page wide, 1 page tall)
sheet.PageSetup.FitToPages(1, 1);
```

*ทำไมจึงสำคัญ:* `PrintArea` จำกัดการส่งออกให้เฉพาะเซลล์ที่คุณต้องการ ส่วน `FitToPages(1, 1)` ปรับสเกลเนื้อหาให้ไม่ล้นไปยังสไลด์เพิ่มเติม นี่เป็นความต้องการทั่วไปเมื่อคุณ *how to export Excel as PowerPoint* สำหรับการนำเสนอที่กระชับ

## Step 4: Export the range as a PPTX slide

ต่อไปเราจะเรียกเมธอด `ExportToImage` บนคอลเลกชัน `Cells` ของ worksheet แม้ว่าชื่อเมธอดจะบอกว่า “image” แต่จะเคารพ `SaveFormat` ที่ตั้งไว้และสามารถสร้างไฟล์ PPTX ได้

```csharp
// Export the defined range to PPTX
sheet.Cells.ExportToImage(
    startRow: 0,
    startColumn: 0,
    totalRows: sheet.Cells.MaxDataRow + 1,
    totalColumns: sheet.Cells.MaxDataColumn + 1,
    exportOptions,
    "output.pptx");
```

*ทำไมจึงสำคัญ:* `ExportToImage` อ่านเมทริกซ์เซลล์, เรนเดอร์ด้วยตัวเลือกที่กำหนด, และเขียนสไลด์ PowerPoint ที่แก้ไขได้เต็มรูปแบบลงใน `output.pptx` เมธอดจะสร้างสไลด์ตามการตั้งค่า page‑setup โดยใช้ `FitToPages(1,1)` จะได้สไลด์เดียวเท่านั้น

### Expected output

เปิด `output.pptx` ด้วย Microsoft PowerPoint:

* สไลด์จะสะท้อนเลย์เอาต์ของ `A1:G20` จากไฟล์ Excel ต้นฉบับ  
* กล่องข้อความ, รูปร่าง, และแผนภูมิทั้งหมดจะแสดงเป็นวัตถุ PowerPoint แบบเนทีฟ พร้อมแก้ไขต่อไปได้  
* ไม่สูญเสียการจัดรูปแบบ—ฟอนต์, สี, และเส้นขอบทั้งหมดจะคงอยู่

## Step 5: Verify editability and troubleshoot common issues

1. **Check shape editability** – คลิกขวาที่รูปร่างใน PowerPoint แล้วเลือก **Edit Text** หากตัวเลือกปรากฏ แสดงว่าการส่งออกสำเร็จ  
2. **Missing shapes** – ตรวจสอบให้แน่ใจว่ารูปร่างใน Excel ไม่ได้ถูกจัดกลุ่มกับภาพ; วัตถุที่จัดกลุ่มอาจถูกเรนเดอร์เป็นภาพเดียว  
3. **Large ranges** – หากเนื้อหาดูแออัด ให้เพิ่มขนาด print area หรือปรับ `FitToPages` เป็น `(2,1)` เพื่อกระจายบนสองสไลด์แนวนอน  

> **Pro tip:** เมื่อคุณ *generate PPTX from Excel* สำหรับเทมเพลตองค์กร ให้ตั้งค่าขอบหน้ากระดาษของ worksheet ให้ตรงกับขอบสไลด์ เพื่อลดความจำเป็นในการปรับตำแหน่งด้วยตนเองในภายหลัง

## Full working example

ด้านล่างเป็นไฟล์ `Program.cs` ฉบับเต็มที่คุณสามารถคัดลอก, วาง, และรันได้โดยตรง



## What Should You Learn Next?

บทแนะนำต่อไปนี้ครอบคลุมหัวข้อที่เกี่ยวข้องอย่างใกล้ชิดและต่อยอดจากเทคนิคในคู่มือนี้ แต่ละแหล่งข้อมูลมีโค้ดตัวอย่างทำงานครบถ้วนพร้อมคำอธิบายขั้นตอนเพื่อช่วยให้คุณเชี่ยวชาญฟีเจอร์ API เพิ่มเติมและสำรวจวิธีการทำงานทางเลือกในโปรเจกต์ของคุณเอง

- [Copy pivot table and export Excel to PPTX with Aspose.Cells](/cells/english/net/converting-excel-files-to-other-formats/copy-pivot-table-and-export-excel-to-pptx-with-aspose-cells/)
- [Export Excel Workbook and Worksheet Properties to HTML Using Aspose.Cells for .NET](/cells/english/net/workbook-operations/export-excel-properties-to-html-aspose-cells-net/)
- [How to Export Excel to HTML with Grid Lines Using Aspose.Cells for .NET](/cells/english/net/workbook-operations/export-excel-to-html-grid-lines-aspose-cells-net/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}