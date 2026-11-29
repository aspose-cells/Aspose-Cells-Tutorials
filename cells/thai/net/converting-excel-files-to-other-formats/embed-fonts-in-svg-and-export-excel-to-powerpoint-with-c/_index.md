---
category: general
date: 2026-11-28
description: ฝังฟอนต์ใน SVG ด้วย Aspose.Cells สำหรับ .NET และเรียนรู้วิธีส่งออก Excel
  ไปยัง PowerPoint, บันทึกเวิร์กบุ๊กเป็น SVG, และเติมข้อมูล Excel จาก JSON ด้วย C#
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- embed fonts in svg
- export excel to powerpoint
- save workbook as svg
- populate excel from json
language: th
lastmod: 2026-11-28
og_description: ฝังฟอนต์ใน SVG ด้วย Aspose.Cells สำหรับ .NET, จากนั้นส่งออก Excel
  ไปยัง PowerPoint, บันทึกเวิร์กบุ๊กเป็น SVG, และเติมข้อมูล Excel จาก JSON ด้วย C#
og_image_alt: Screenshot showing an SVG file with embedded fonts generated from a
  C# workbook
og_title: ฝังฟอนต์ใน SVG และส่งออก Excel ไปยัง PowerPoint – คู่มือ C#
schemas:
- author: Aspose
  dateModified: '2026-11-28'
  description: Embed fonts in SVG using Aspose.Cells for .NET and learn how to export
    Excel to PowerPoint, save workbook as SVG, and populate Excel from JSON in C#.
  headline: Embed fonts in SVG and export Excel to PowerPoint with C#
  type: TechArticle
- description: Embed fonts in SVG using Aspose.Cells for .NET and learn how to export
    Excel to PowerPoint, save workbook as SVG, and populate Excel from JSON in C#.
  name: Embed fonts in SVG and export Excel to PowerPoint with C#
  steps:
  - name: Step‑by‑step implementation
    text: '```csharp using Aspose.Cells; using Aspose.Cells.Rendering;'
  - name: Code example
    text: '```csharp using Aspose.Cells;'
  - name: Step‑by‑step implementation
    text: '```csharp using Aspose.Cells; using Aspose.Cells.Export;'
  - name: Full walkthrough
    text: '```csharp using Aspose.Cells; using Aspose.Cells.SmartMarkers;'
  type: HowTo
tags:
- Aspose.Cells
- C#
- Excel automation
title: ฝังฟอนต์ใน SVG และส่งออก Excel ไปยัง PowerPoint ด้วย C#
url: /th/net/converting-excel-files-to-other-formats/embed-fonts-in-svg-and-export-excel-to-powerpoint-with-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# ฝังฟอนต์ใน SVG และส่งออก Excel ไปยัง PowerPoint ด้วย C#

หากคุณต้องการ **ฝังฟอนต์ใน SVG** ขณะทำงานกับไฟล์ Excel ใน C# คู่มือนี้จะแสดงวิธีแก้ไขแบบครบวงจร ตั้งแต่ต้นจนจบ คุณจะได้เรียนรู้วิธี **ส่งออก Excel ไปยัง PowerPoint**, **บันทึกเวิร์กบุ๊กเป็น SVG**, และ **เติมข้อมูล Excel จาก JSON** ด้วย Aspose.Cells for .NET.

สถานการณ์เหล่านี้พบได้บ่อยเมื่อสร้างแดชบอร์ดรายงาน, สร้างกราฟิกที่พิมพ์ได้, หรืออัตโนมัติการนำเสนอที่ขับเคลื่อนด้วยข้อมูล. เมื่อจบบทเรียนคุณจะมีตัวอย่างโค้ดสี่ชุดที่สามารถนำไปใช้ในโปรเจกต์ .NET ใดก็ได้.

## ข้อกำหนดเบื้องต้น

- .NET 6.0 หรือรุ่นถัดไป (โค้ดนี้ยังทำงานได้กับ .NET Framework 4.7+)
- แพคเกจ NuGet ของ Aspose.Cells for .NET (`Install-Package Aspose.Cells`)
- ความคุ้นเคยพื้นฐานกับ C# และไวยากรณ์ JSON
- IDE เช่น Visual Studio 2022 (โปรแกรมแก้ไขใด ๆ ที่รองรับไฟล์ .cs ก็ใช้ได้)

---

![ตัวอย่างการฝังฟอนต์ใน SVG](/images/embed-fonts-svg.png){: .align-center }

*ภาพด้านบนแสดงไฟล์ SVG ที่มีข้อมูลฟอนต์ฝังอยู่, ทำให้ข้อความแสดงผลได้อย่างถูกต้องบนอุปกรณ์ใด ๆ*

## 1. ฝังฟอนต์ใน SVG ด้วย Aspose.Cells

การฝังฟอนต์รับประกันว่า SVG ที่คุณสร้างจะดูเหมือนกันบนทุกเบราว์เซอร์ แม้เครื่องปลายทางจะไม่มีแบบอักษรต้นฉบับ Aspose.Cells มีคุณสมบัติสองอย่างใน `SvgSaveOptions` เพื่อทำเช่นนี้:

- `EmbedFonts` – รวมไฟล์ฟอนต์ไว้ภายใน SVG.
- `FontVariationSelectors` – เพิ่มการสนับสนุน Unicode variation selector (มีประโยชน์สำหรับสคริปต์ที่ซับซ้อน).

### ขั้นตอนการดำเนินการทีละขั้นตอน

```csharp
using Aspose.Cells;
using Aspose.Cells.Rendering;

// 1️⃣ Create a workbook (or load an existing one)
Workbook workbook = new Workbook();               // starts with a blank workbook
Worksheet sheet = workbook.Worksheets[0];
sheet.Cells["A1"].PutValue("Hello, world!");

// 2️⃣ Configure SVG save options to embed fonts
SvgSaveOptions svgOptions = new SvgSaveOptions
{
    EmbedFonts = true,                     // embed the font data
    FontVariationSelectors = true         // enable variation selector support (v25.9)
};

// 3️⃣ Save the workbook as an SVG file
string svgPath = @"C:\Temp\EmbeddedFont.svg";
workbook.Save(svgPath, svgOptions);
```

**ทำไมถึงทำงานได้:**  
`EmbedFonts` คัดลอกไฟล์ฟอนต์ที่อ้างอิงจากเวิร์กบุ๊กไปยังส่วน `<defs>` ของ SVG. เมื่อเบราว์เซอร์โหลดไฟล์ มันจะอ่านคำนิยาม `<font-face>` ที่ฝังอยู่และแสดงข้อความตรงตามที่ปรากฏใน Excel. `FontVariationSelectors` ทำให้ตัวอักษรที่ต้องการ Unicode variation selector (เช่น emoji หรือสคริปต์เอเชียบางประเภท) ถูกเก็บรักษาไว้.

**ข้อผิดพลาดทั่วไป**

- เวิร์กบุ๊กต้นฉบับต้องใช้ฟอนต์ที่ติดตั้งบนเครื่องที่รันโค้ด; หากไม่เช่นนั้น Aspose จะไม่สามารถฝังฟอนต์ได้.
- ไฟล์ฟอนต์ขนาดใหญ่จะทำให้ขนาด SVG เพิ่มขึ้น. ใช้ฟอนต์ที่คุณต้องการจริง ๆ เท่านั้น.

---

## 2. บันทึกเวิร์กบุ๊กเป็น SVG (โดยไม่ฝังฟอนต์)

บางครั้งคุณอาจต้องการ SVG ที่มีขนาดเบาและยอมพึ่งพาฟอนต์ที่ติดตั้งบนเครื่องผู้ชม. คลาส `SvgSaveOptions` เดียวกันนี้อนุญาตให้ปิดการฝังฟอนต์.

### ตัวอย่างโค้ด

```csharp
using Aspose.Cells;

Workbook wb = new Workbook(@"C:\Data\Sample.xlsx");

// Disable font embedding for a smaller file
SvgSaveOptions opts = new SvgSaveOptions
{
    EmbedFonts = false,
    FontVariationSelectors = false
};

wb.Save(@"C:\Output\Sample.svg", opts);
```

**ผลลัพธ์:** ไฟล์ `Sample.svg` ที่สร้างขึ้นจะมีองค์ประกอบข้อความธรรมดาที่อ้างอิงชื่อฟอนต์ต้นฉบับ. หากผู้ชมไม่มีฟอนต์เหล่านั้น, ข้อความจะใช้ฟอนต์เริ่มต้นของระบบแทน.

---

## 3. ส่งออก Excel ไปยัง PowerPoint พร้อมคงความสามารถแก้ไข OLE objects

การนำเสนอ PowerPoint มักต้องฝังแผนภูมิ, ตาราง หรือ OLE objects อื่น ๆ ที่สามารถแก้ไขได้หลังการส่งออก. `PresentationExportOptions` ของ Aspose.Cells มีสวิตช์เดียวเพื่อคงเนื้อหา OLE.

### ขั้นตอนการดำเนินการทีละขั้นตอน

```csharp
using Aspose.Cells;
using Aspose.Cells.Export;

// Load a workbook that contains an OLE object (e.g., an embedded Word document)
Workbook wb = new Workbook(@"C:\Data\OleObject.xlsx");

// Configure export options to retain OLE objects
PresentationExportOptions pptOptions = new PresentationExportOptions
{
    ExportOleObjects = true   // keep OLE objects editable in the PPTX
};

// Save as PowerPoint presentation
wb.Save(@"C:\Output\ExcelToPpt.pptx", SaveFormat.Pptx, pptOptions);
```

**คำอธิบาย:**  
เมื่อ `ExportOleObjects` มีค่า `true`, OLE object แต่ละตัวจากเวิร์กชีตจะถูกแปลงเป็นรูปร่าง PowerPoint แบบดั้งเดิมที่คงไฟล์ฝังต้นฉบับไว้. ผู้ใช้สามารถดับเบิลคลิกที่รูปร่างใน PowerPoint เพื่อเปิดเนื้อหา OLE ในแอปพลิเคชันต้นทาง (Word, Excel ฯลฯ) และแก้ไขโดยตรง.

**เคล็ดลับ**

- ตรวจสอบให้แน่ใจว่าโปรแกรมดู PowerPoint ปลายทางรองรับการแก้ไข OLE (PowerPoint บนเดสก์ท็อปทำได้; บางโปรแกรมดูออนไลน์อาจไม่รองรับ).
- OLE objects ขนาดใหญ่จะทำให้ไฟล์ PPTX ใหญ่ขึ้น; พิจารณาบีบอัดภาพก่อนฝัง.

---

## 4. เติมข้อมูล Excel จาก JSON ด้วย Smart Marker (master‑detail)

Smart Marker ช่วยให้คุณรวมข้อมูลจาก JSON, XML หรือ DataTable ลงในเทมเพลต Excel โดยไม่ต้องเขียนโค้ดวนลูป. ตัวเลือก `RepeatWorksheet` จะสร้างเวิร์กชีตใหม่สำหรับแต่ละเรคคอร์ดหลัก, ซึ่งเหมาะอย่างยิ่งสำหรับรายงาน master‑detail เช่น คำสั่งซื้อพร้อมรายการสินค้า.

### การสาธิตเต็มรูปแบบ

```csharp
using Aspose.Cells;
using Aspose.Cells.SmartMarkers;

// 1️⃣ Sample JSON representing master records with detail lines
string json = @"
[
  {
    ""OrderId"": 1,
    ""Customer"": ""Acme Corp"",
    ""Lines"": [
      { ""Item"": ""Widget A"", ""Qty"": 2, ""Price"": 9.99 },
      { ""Item"": ""Widget B"", ""Qty"": 1, ""Price"": 19.99 }
    ]
  },
  {
    ""OrderId"": 2,
    ""Customer"": ""Beta Ltd"",
    ""Lines"": [
      { ""Item"": ""Gadget C"", ""Qty"": 5, ""Price"": 4.99 }
    ]
  }
]";

// 2️⃣ Load the Excel template that contains Smart Marker tags
// Example tags in TemplateSheet.xlsx:
//   ${OrderId}   ${Customer}
//   ${Lines.Item}   ${Lines.Qty}   ${Lines.Price}
SmartMarkerProcessor sm = new SmartMarkerProcessor(new Workbook(@"C:\Templates\TemplateSheet.xlsx"));

// Enable worksheet repetition for each master record
sm.Options.RepeatWorksheet = true;

// 3️⃣ Process the JSON and generate the result workbook
sm.Process(json);

// 4️⃣ Save the populated workbook
sm.Workbook.Save(@"C:\Output\MasterDetailResult.xlsx");
```

**วิธีการทำงาน:**  
Smart Marker สแกนเทมเพลตเพื่อค้นหา placeholder ที่ล้อมรอบด้วย `${}`. เมื่อ `RepeatWorksheet` มีค่า `true`, ตัวประมวลผลจะทำสำเนาเวิร์กชีตเทมเพลตสำหรับแต่ละอ็อบเจ็กต์ JSON ระดับบน (แต่ละคำสั่งซื้อ). ภายในแต่ละชีตที่สำเนา, อาร์เรย์ `Lines` จะถูกขยายเป็นตาราง, สร้างรูปแบบ master‑detail แบบคลาสสิก.

**กรณีขอบเขตที่ควรพิจารณา**

- หากโครงสร้าง JSON มีค่า null, Smart Marker จะเขียนเซลล์ว่าง; คุณสามารถปรับพฤติกรรมนี้ได้ด้วย `sm.Options.NullValue`.
- JSON ขนาดใหญ่อาจทำให้ใช้หน่วยความจำสูง; พิจารณา stream ข้อมูลหรือประมวลผลเป็นชุด.

---

## 5. รวมทุกอย่างเข้าด้วยกัน – โครงการตัวอย่างเต็มรูปแบบ

ด้านล่างเป็นแอปพลิเคชันคอนโซลขนาดเล็กที่สาธิตสี่สถานการณ์ทั้งหมดในไฟล์ executable เดียว. คุณสามารถรันได้หลังจากปรับเส้นทางไฟล์ให้ตรง.



## คุณควรเรียนรู้อะไรต่อไป?

บทเรียนต่อไปนี้ครอบคลุมหัวข้อที่เกี่ยวข้องอย่างใกล้ชิดและต่อยอดจากเทคนิคที่แสดงในคู่มือนี้. แต่ละแหล่งข้อมูลมีตัวอย่างโค้ดทำงานเต็มรูปแบบพร้อมคำอธิบายทีละขั้นตอน เพื่อช่วยให้คุณเชี่ยวชาญฟีเจอร์ API เพิ่มเติมและสำรวจวิธีการทำงานทางเลือกในโปรเจกต์ของคุณ.

- [วิธีฝังฟอนต์ใน SVG เมื่อแปลงไฟล์ Excel เป็น SVG และ PowerPoint](/cells/english/net/converting-excel-files-to-other-formats/how-to-embed-fonts-in-svg-when-converting-excel-files-to-svg/)
- [บันทึกเวิร์กบุ๊ก Excel เป็น PDF ด้วยฟอนต์กำหนดเองโดยใช้ Aspose.Cells for .NET](/cells/english/net/workbook-operations/save-excel-workbook-pdf-custom-fonts-aspose-cells-net/)
- [ฝังฟอนต์ใน HTML – ส่งออกเวิร์กบุ๊ก Excel ไปยัง HTML ด้วย Aspose.Cells](/cells/english/net/exporting-excel-to-html-with-advanced-options/embed-fonts-in-html-export-excel-workbook-to-html-with-aspos/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}