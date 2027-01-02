---
category: general
date: 2027-01-01
description: สร้าง PowerPoint จาก Excel ด้วย Java. แปลง Excel เป็น PPTX, ส่งออก Excel
  เป็น PPTX, และบันทึก Excel เป็น PowerPoint ในไม่กี่ขั้นตอนที่ชัดเจน.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create powerpoint from excel
- convert excel to pptx
- convert xlsx to pptx
- save excel as powerpoint
- export excel to pptx
language: th
lastmod: 2027-01-01
og_description: สร้าง PowerPoint จาก Excel ด้วย Java บทเรียนนี้แสดงวิธีแปลง Excel
  เป็น PPTX ส่งออก Excel เป็น PPTX และบันทึก Excel เป็น PowerPoint ด้วย Aspose.Cells
og_image_alt: Screenshot of Java code that creates a PowerPoint file from an Excel
  workbook
og_title: สร้าง PowerPoint จาก Excel ด้วย Java – คู่มือแบบทีละขั้นตอน
schemas:
- author: Aspose
  dateModified: '2027-01-01'
  description: Create PowerPoint from Excel with Java. Convert Excel to PPTX, export
    Excel to PPTX, and save Excel as PowerPoint in a few clear steps.
  headline: How to create PowerPoint from Excel using Java
  type: TechArticle
- description: Create PowerPoint from Excel with Java. Convert Excel to PPTX, export
    Excel to PPTX, and save Excel as PowerPoint in a few clear steps.
  name: How to create PowerPoint from Excel using Java
  steps:
  - name: Expected output
    text: 'When you run the program, you should see:'
  - name: Converting a large workbook
    text: 'If the source Excel file contains many sheets or high‑resolution images,
      you may run into memory pressure. Consider enabling streaming mode:'
  - name: Preserving sheet order
    text: 'Aspose.Cells follows the original sheet order when creating slides. If
      you need a custom order, rearrange the sheets before saving:'
  - name: Converting only selected sheets
    text: 'You can limit the conversion to specific worksheets:'
  - name: Exporting to PDF instead of PPTX
    text: 'If you later decide to **convert xlsx to pptx** and then to PDF, you can
      reuse the same `PdfSaveOptions` but change the format:'
  - name: Next steps
    text: '* Explore **convert xlsx to pptx** with custom slide layouts by using `Worksheet.getPageSetup()`
      to control slide dimensions. * Combine this conversion with **Apache POI** if
      you need to manipulate Excel files before exporting. * Automate batch processing:
      loop over a directory of `.xlsx` files and '
  type: HowTo
tags:
- Java
- Aspose.Cells
- Excel
- PowerPoint
- File conversion
title: วิธีสร้าง PowerPoint จาก Excel ด้วย Java
url: /th/java/integration-interoperability/how-to-create-powerpoint-from-excel-using-java/
---

# วิธีสร้าง PowerPoint จาก Excel ด้วย Java

หากคุณต้องการ **สร้าง PowerPoint จาก Excel** ในแอปพลิเคชัน Java คำแนะนำนี้จะให้โซลูชันที่พร้อมใช้งานครบถ้วน คุณจะได้เห็นวิธี **แปลง Excel เป็น PPTX** ส่งออกแผนภูมิและตารางจากเวิร์กบุ๊ก และบันทึกผลลัพธ์เป็นไฟล์ PowerPoint — ทั้งหมดนี้ด้วยไลบรารี Aspose.Cells for Java

บทเรียนนี้ครอบคลุมทุกสิ่งที่คุณต้องการ: การกำหนด dependencies ที่จำเป็น, ตัวอย่างโค้ดเต็มรูปแบบ, คำอธิบายว่าทำไมแต่ละบรรทัดจึงสำคัญ, และเคล็ดลับการจัดการกรณีขอบที่พบบ่อย เช่น เวิร์กบุ๊กขนาดใหญ่หรือการจัดเรียงชีตแบบกำหนดเอง เมื่อจบแล้วคุณจะสามารถผสานการแปลงนี้เข้าไปในโปรเจกต์ Java ใดก็ได้

## ข้อกำหนดเบื้องต้น

ก่อนเริ่มทำงาน ให้ตรวจสอบว่าคุณมี:

* Java Development Kit 17 หรือใหม่กว่า  
* Maven 3.6+ (หรือ Gradle หากคุณต้องการ)  
* ใบอนุญาต Aspose.Cells for Java ที่ถูกต้อง (รุ่นทดลองฟรีใช้สำหรับการทดสอบได้)  
* ไฟล์ Excel (`.xlsx`) ที่มีข้อมูลหรือแผนภูมิที่คุณต้องการให้ปรากฏในไฟล์ PowerPoint

> **เคล็ดลับ:** เก็บไฟล์ Excel ไว้ในโฟลเดอร์ `resources` ของโปรเจกต์เดียวกันเพื่อหลีกเลี่ยงข้อผิดพลาดเกี่ยวกับเส้นทางไฟล์

## เพิ่ม Aspose.Cells ไปยังโปรเจกต์ของคุณ

หากคุณใช้ Maven ให้เพิ่ม dependency ต่อไปนี้ในไฟล์ `pom.xml` ของคุณ:

```xml
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-cells</artifactId>
    <version>24.9</version> <!-- Use the latest version -->
</dependency>
```

สำหรับ Gradle ให้ใส่บรรทัดนี้ใน `build.gradle`:

```gradle
implementation 'com.aspose:aspose-cells:24.9'
```

พิกัดเหล่านี้จะดึงไลบรารี **Aspose.Cells** ที่ให้คลาส `Workbook`, `PdfSaveOptions`, และ `SaveFormat` ที่ใช้ในโค้ดการแปลง

## ขั้นตอนที่ 1: โหลดเวิร์กบุ๊กที่มีแผนภูมิ

การดำเนินการแรกคือการเปิดไฟล์ Excel เวิร์กบุ๊ก `Workbook` จะอ่านไฟล์ทั้งหมดเข้าสู่หน่วยความจำ ทำให้คุณเข้าถึงชีต, แผนภูมิ, และการจัดรูปแบบได้

```java
import com.aspose.cells.Workbook;
import com.aspose.cells.SaveFormat;

public class ExcelToPowerPoint {
    public static void main(String[] args) throws Exception {
        // Load the workbook containing the charts and data
        Workbook workbook = new Workbook("src/main/resources/charts.xlsx");
```

*เหตุผลที่สำคัญ:* การโหลดเวิร์กบุ๊กจะตรวจสอบรูปแบบไฟล์และเตรียมอ็อบเจ็กต์ภายในทั้งหมด หากไฟล์หายหรือเสียหาย Aspose.Cells จะโยน `FileNotFoundException` หรือ `CellsException` ที่คุณสามารถจับเพื่อแสดงข้อความข้อผิดพลาดที่เป็นมิตรต่อผู้ใช้ได้

## ขั้นตอนที่ 2: กำหนดค่าตัวเลือกการบันทึกสำหรับการส่งออกเป็น PowerPoint

Aspose.Cells ใช้ `PdfSaveOptions` เพื่อควบคุมวิธีที่เนื้อหา Excel ถูกแปลงเมื่อรูปแบบเป้าหมายเป็น PowerPoint (`.pptx`) การเปิดใช้งาน **editable text boxes** จะทำให้รูปทรงข้อความในไฟล์ PPTX ที่ได้สามารถแก้ไขโดยตรงใน PowerPoint

```java
        // Create save options specific to PPTX conversion
        com.aspose.cells.PdfSaveOptions saveOptions = new com.aspose.cells.PdfSaveOptions();
        // Export shapes as editable text boxes so users can modify them later
        saveOptions.setExportEditableTextBoxes(true);
```

*เหตุผลที่สำคัญ:* โดยค่าเริ่มต้น รูปทรงจะถูกเรนเดอร์เป็นภาพคงที่ ซึ่งทำให้ผู้ใช้ไม่สามารถแก้ไขหัวข้อหรือป้ายกำกับได้ การตั้งค่า `setExportEditableTextBoxes(true)` จะเก็บข้อความเดิมเป็นกรอบข้อความของ PowerPoint ทำให้การแปลง **save excel as powerpoint** มีประโยชน์จริงสำหรับการแก้ไขต่อไป

## ขั้นตอนที่ 3: บันทึกเวิร์กบุ๊กเป็นไฟล์ PowerPoint

ตอนนี้คุณบอก Aspose.Cells ให้เขียนเวิร์กบุ๊กออกเป็นไฟล์ `.pptx` เมธอด `save` รับพาธของไฟล์ผลลัพธ์และคอนสแตนท์ `SaveFormat.PPTX`

```java
        // Save the workbook as a PowerPoint presentation
        workbook.save("output/presentation.pptx", SaveFormat.PPTX, saveOptions);
        System.out.println("PowerPoint file created successfully.");
    }
}
```

*เหตุผลที่สำคัญ:* การเรียก `save` ทำหน้าที่หลักทั้งหมด: แต่ละชีตจะถูกแปลงเป็นสไลด์, แผนภูมิจะกลายเป็นอ็อบเจ็กต์แผนภูมิของ PowerPoint, และตารางจะกลายเป็นตาราง PowerPoint ที่แก้ไขได้ เมธอดจะเคารพตัวเลือกที่คุณตั้งค่าในขั้นตอนก่อนหน้า ทำให้ไฟล์ที่ได้สามารถแก้ไขได้อย่างเต็มที่

## ตัวอย่างเต็มที่สามารถรันได้

การรวมสามขั้นตอนเข้าด้วยกันจะได้คลาส Java ที่เป็นอิสระและสามารถคอมไพล์และรันได้ทันที:

```java
import com.aspose.cells.Workbook;
import com.aspose.cells.SaveFormat;
import com.aspose.cells.PdfSaveOptions;

public class ExcelToPowerPoint {
    public static void main(String[] args) throws Exception {
        // 1️⃣ Load the workbook containing the charts
        Workbook workbook = new Workbook("src/main/resources/charts.xlsx");

        // 2️⃣ Configure export options to keep text editable
        PdfSaveOptions saveOptions = new PdfSaveOptions();
        saveOptions.setExportEditableTextBoxes(true);   // makes shapes editable in PPTX

        // 3️⃣ Convert Excel to PPTX and write the file
        workbook.save("output/presentation.pptx", SaveFormat.PPTX, saveOptions);

        System.out.println("PowerPoint file created successfully at output/presentation.pptx");
    }
}
```

### ผลลัพธ์ที่คาดหวัง

เมื่อคุณรันโปรแกรม ควรเห็น:

```
PowerPoint file created successfully at output/presentation.pptx
```

เปิด `output/presentation.pptx` ด้วย Microsoft PowerPoint แต่ละชีตจะปรากฏเป็นสไลด์แยกกัน, แผนภูมิทำงานเต็มที่, และกล่องข้อความใด ๆ สามารถแก้ไขโดยตรง

## การจัดการความแตกต่างและกรณีขอบที่พบบ่อย

### การแปลงเวิร์กบุ๊กขนาดใหญ่

หากไฟล์ Excel ต้นทางมีหลายชีตหรือรูปภาพความละเอียดสูง คุณอาจเจอปัญหาแรงดันหน่วยความจำ พิจารณาเปิดใช้งานโหมดสตรีมมิ่ง:

```java
PdfSaveOptions saveOptions = new PdfSaveOptions();
saveOptions.setExportEditableTextBoxes(true);
saveOptions.setUseMemoryCache(true); // reduces heap usage
```

### การรักษาลำดับชีต

Aspose.Cells จะทำตามลำดับชีตเดิมเมื่อสร้างสไลด์ หากคุณต้องการลำดับแบบกำหนดเอง ให้จัดเรียงชีตใหม่ก่อนบันทึก:

```java
workbook.getWorksheets().moveTo(2, 0); // move sheet at index 2 to the first position
```

### การแปลงเฉพาะชีตที่เลือก

คุณสามารถจำกัดการแปลงให้กับชีตเฉพาะได้:

```java
saveOptions.setSheetIndex(0); // export only the first sheet as a slide
```

### ส่งออกเป็น PDF แทน PPTX

หากคุณต้องการ **convert xlsx to pptx** แล้วต่อด้วย PDF คุณสามารถใช้ `PdfSaveOptions` เดียวกันแต่เปลี่ยนรูปแบบเป็น PDF:

```java
workbook.save("output/presentation.pdf", SaveFormat.PDF, saveOptions);
```

## แนวทางปฏิบัติที่ดีที่สุดและการแก้ไขปัญหา

| สถานการณ์ | การดำเนินการที่แนะนำ |
|---|---|
| `java.lang.OutOfMemoryError` | เปิดใช้งาน `setUseMemoryCache(true)` และเพิ่มค่าแฟล็ก JVM `-Xmx` |
| กล่องข้อความแสดงเป็นภาพ | ตรวจสอบว่าได้ตั้งค่า `setExportEditableTextBoxes(true)` ก่อนเรียก `save` |
| สไลด์ขาดแคลนแผนภูมิ | ตรวจสอบว่าแผนภูมิไม่ได้ถูกซ่อนในไฟล์ Excel; Aspose.Cells จะข้ามอ็อบเจ็กต์ที่ซ่อนอยู่ |
| ข้อผิดพลาดใบอนุญาต | ใช้ใบอนุญาต Aspose.Cells ที่ถูกต้องด้วย `License license = new License(); license.setLicense("Aspose.Cells.lic");` ก่อนโหลดเวิร์กบุ๊ก |

## สรุป

ตอนนี้คุณรู้วิธี **สร้าง PowerPoint จาก Excel** ด้วย Java และ Aspose.Cells แล้ว บทเรียนได้สาธิตวิธี **แปลง Excel เป็น PPTX**, **ส่งออก Excel ไปยัง PPTX**, และ **บันทึก Excel เป็น PowerPoint** พร้อมคงไว้ซึ่งข้อความที่แก้ไขได้ ด้วยการปรับ `PdfSaveOptions` และจัดการเรื่องหน่วยความจำ คุณสามารถปรับโซลูชันนี้ให้เข้ากับสถานการณ์จริงได้หลากหลาย

### ขั้นตอนต่อไป

* สำรวจ **convert xlsx to pptx** ด้วยการจัดรูปแบบสไลด์แบบกำหนดเองโดยใช้ `Worksheet.getPageSetup()` เพื่อควบคุมขนาดสไลด์  
* ผสานการแปลงนี้กับ **Apache POI** หากต้องการจัดการไฟล์ Excel ก่อนส่งออก  
* ทำการประมวลผลแบบแบตช์อัตโนมัติ: วนลูปผ่านโฟลเดอร์ของไฟล์ `.xlsx` และสร้าง PowerPoint สำหรับแต่ละไฟล์

ลองทดลองกับประเภทแผนภูมิต่าง ๆ, สไตล์ตาราง, และการเปลี่ยนสไลด์ คุณสามารถใช้รูปแบบเดียวกันนี้เพื่อสร้าง PDF, รูปภาพ, หรือแม้กระทั่งรายงาน HTML จากข้อมูล Excel ได้เช่นกัน ขอให้เขียนโค้ดอย่างสนุกสนาน!

## คุณควรเรียนรู้อะไรต่อไป?

บทแนะนำต่อไปนี้ครอบคลุมหัวข้อที่เกี่ยวข้องอย่างใกล้ชิดและต่อยอดจากเทคนิคที่แสดงในคู่มือนี้ แต่ละแหล่งรวมตัวอย่างโค้ดทำงานเต็มรูปแบบพร้อมคำอธิบายทีละขั้นตอน เพื่อช่วยให้คุณเชี่ยวชาญฟีเจอร์ API เพิ่มเติมและสำรวจวิธีการทำงานทางเลือกในโปรเจกต์ของคุณเอง

- [Create PowerPoint from Excel – Full Java Guide](/cells/english/java/integration-interoperability/create-powerpoint-from-excel-full-java-guide/)
- [How to export Excel sheet to PowerPoint with Aspose.Cells in Java](/cells/english/java/excel-import-export/how-to-export-excel-sheet-to-powerpoint-with-aspose-cells-in/)
- [How to export shape from Excel to PowerPoint using Java](/cells/english/java/integration-interoperability/how-to-export-shape-from-excel-to-powerpoint-using-java/)