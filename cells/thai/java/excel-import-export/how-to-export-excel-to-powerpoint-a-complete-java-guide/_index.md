---
category: general
date: 2026-12-28
description: เรียนรู้วิธีส่งออก Excel ไปยัง PowerPoint, แปลง Excel เป็น PPTX, กำหนดพื้นที่พิมพ์,
  และสร้าง PowerPoint จาก Excel ด้วยตัวอย่าง Java ที่พร้อมใช้งาน
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to export excel
- convert excel to pptx
- set print area
- create powerpoint from excel
- convert xlsx to pptx
language: th
lastmod: 2026-12-28
og_description: วิธีส่งออก Excel ไปยัง PowerPoint ด้วย Java คู่มือนี้จะแสดงวิธีแปลง
  Excel เป็น PPTX ตั้งค่าพื้นที่พิมพ์ และสร้าง PowerPoint จาก Excel ภายในไม่กี่นาที
og_image_alt: Java code converting an Excel worksheet to a PowerPoint presentation
og_title: วิธีส่งออก Excel ไปยัง PowerPoint – บทเรียน Java เต็มรูปแบบ
schemas:
- author: Aspose
  dateModified: '2026-12-28'
  description: Learn how to export Excel to PowerPoint, convert Excel to PPTX, set
    print area, and create PowerPoint from Excel with a ready‑to‑run Java example.
  headline: How to export Excel to PowerPoint – a complete Java guide
  type: TechArticle
tags:
- Java
- Aspose.Cells
- Excel
- PowerPoint
- File conversion
title: วิธีส่งออก Excel ไปยัง PowerPoint – คู่มือ Java ฉบับสมบูรณ์
url: /th/java/excel-import-export/how-to-export-excel-to-powerpoint-a-complete-java-guide/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# วิธีส่งออก Excel ไปยัง PowerPoint – คู่มือ Java ฉบับสมบูรณ์

หากคุณต้องการ **how to export Excel** ข้อมูลไปยังงานนำเสนอ PowerPoint, บทแนะนำนี้ให้วิธีแก้ที่พร้อมใช้งาน คุณจะได้เห็นวิธี *convert Excel to PPTX*, กำหนด *print area*, และ *create PowerPoint from Excel* โดยใช้ไลบรารี Aspose.Cells for Java.

การส่งออกแผ่นงาน Excel ไปยังสไลด์ PowerPoint เป็นความต้องการทั่วไปเมื่อคุณต้องการฝังข้อมูลสดในชุดสไลด์, ทำการรายงานอัตโนมัติ, หรือแชร์การวิเคราะห์กับผู้มีส่วนได้ส่วนเสียที่ไม่ใช่เทคนิค. เมื่อจบคู่มือนี้คุณจะสามารถ **convert xlsx to pptx** ด้วยการเรียกเมธอดเดียวและควบคุมได้อย่างแม่นยำว่าตารางใดปรากฏบนแต่ละสไลด์.

## ข้อกำหนดเบื้องต้น

* Java Development Kit (JDK) 8 หรือใหม่กว่า.
* Maven หรือ Gradle สำหรับการจัดการ dependencies.
* ใบอนุญาต Aspose.Cells for Java (ใบอนุญาตชั่วคราวฟรีใช้สำหรับการประเมินผลได้).
* ความเข้าใจพื้นฐานเกี่ยวกับการจัดการข้อยกเว้นใน Java.

## สิ่งที่บทแนะนำครอบคลุม

* โหลดไฟล์ Excel workbook จากดิสก์.  
* เปิดใช้งานการส่งออกกล่องข้อความที่แก้ไขได้เพื่อให้ PowerPoint ที่ได้เก็บข้อความในเซลล์เป็นแบบแก้ไขได้.  
* กำหนด **print area** สำหรับแผ่นงานต้นทาง (เช่น `A1:D20`).  
* บันทึก workbook เป็นไฟล์ **PPTX**, ซึ่งเท่ากับ **create powerpoint from excel**.  

แต่ละขั้นตอนจะรวมโค้ดเต็ม, คำอธิบายของ **why** ที่สำคัญ, และเคล็ดลับเพื่อหลีกเลี่ยงข้อผิดพลาดทั่วไป.

## ขั้นตอนที่ 1: เพิ่ม Aspose.Cells ไปยังโปรเจกต์ของคุณ

ขั้นแรก, ให้เพิ่ม dependency ของ Aspose.Cells. หากคุณใช้ Maven, เพิ่มโค้ดต่อไปนี้ในไฟล์ `pom.xml` ของคุณ:

```xml
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-cells</artifactId>
    <version>24.9</version> <!-- Use the latest version available -->
</dependency>
```

สำหรับ Gradle, เพิ่ม:

```gradle
implementation 'com.aspose:aspose-cells:24.9'
```

> **Pro tip:** ควรใช้เวอร์ชัน stable ล่าสุดเสมอเพื่อรับประโยชน์จากการแก้บั๊กและฟีเจอร์การส่งออกใหม่.

## ขั้นตอนที่ 2: โหลด workbook และเปิดใช้งานกล่องข้อความที่แก้ไขได้

การโหลด workbook ทำได้อย่างง่ายดาย คลาส `Workbook` แสดงไฟล์ Excel ทั้งหมด การเปิดใช้งาน **export editable text boxes** ทำให้ข้อความภายในเซลล์กลายเป็นรูปร่างที่แก้ไขได้ใน PowerPoint ซึ่งมักจำเป็นสำหรับการแก้ไขต่อไป.

```java
import com.aspose.cells.*;

public class ExcelToPowerPoint {
    public static void main(String[] args) {
        try {
            // Step 1: Load the workbook from an Excel file
            Workbook workbook = new Workbook("YOUR_DIRECTORY/input.xlsx");

            // Step 2: Enable export of editable text boxes when converting to PPTX
            ImageOrPrintOptions exportOptions = new ImageOrPrintOptions();
            exportOptions.setExportEditableTextBoxes(true);
```

**Why this matters:**  
หากคุณละเว้น `setExportEditableTextBoxes(true)`, ข้อความจะถูกแปลงเป็นภาพ rasterized ทำให้ไม่สามารถแก้ไขโดยตรงใน PowerPoint ตัวเลือกนี้จะรักษาการจัดรูปแบบเซลล์ต้นฉบับเป็นรูปร่าง PowerPoint ที่แก้ไขได้.

## ขั้นตอนที่ 3: กำหนด print area สำหรับแผ่นงาน

**print area** กำหนดว่าตารางใดจะถูกเรนเดอร์บนแต่ละสไลด์ การตั้งค่าอย่างชัดเจนช่วยป้องกันหน้าว่างและลดขนาดไฟล์.

```java
            // Step 3: Set the print area for the first worksheet (e.g., cells A1 to D20)
            Worksheet sheet = workbook.getWorksheets().get(0);
            sheet.getPageSetup().setPrintArea("A1:D20");
```

**Why you should set a print area:**  
หากไม่มีการกำหนด print area, Aspose.Cells อาจส่งออกทั้งแผ่นรวมถึงแถวและคอลัมน์ที่ไม่ได้ใช้ ทำให้เกิดสไลด์ว่างหรือไฟล์ PPTX ขนาดใหญ่เกินความจำเป็น การปรับพื้นที่เป็น `A1:D20` (หรือช่วงใดก็ได้ที่คุณต้องการ) จะให้การควบคุมเนื้อหาสไลด์อย่างแม่นยำ.

## ขั้นตอนที่ 4: บันทึก workbook เป็นการนำเสนอ PowerPoint

สุดท้าย, เรียก `save` ด้วย `SaveFormat.PPTX`. ไลบรารีจะสร้างสไลด์โดยอัตโนมัติสำหรับแต่ละหน้าที่พิมพ์ได้ของแผ่นงาน.

```java
            // Step 4: Save the worksheet as a PPTX presentation
            workbook.save("YOUR_DIRECTORY/output.pptx", SaveFormat.PPTX);

            System.out.println("Conversion completed successfully.");
        } catch (Exception e) {
            e.printStackTrace();
        }
    }
}
```

**Result:**  
การรันโปรแกรมจะสร้างไฟล์ `output.pptx` ในไดเรกทอรีที่ระบุ เปิดไฟล์ด้วย Microsoft PowerPoint หรือโปรแกรมดูที่รองรับ, คุณจะเห็นสไลด์ที่มีเซลล์ `A1:D20` จากไฟล์ Excel ต้นฉบับ กล่องข้อความสามารถแก้ไขได้ตรงกับเนื้อหาเซลล์เดิม.

## ตัวอย่างเต็มที่สามารถรันได้

รวมทุกส่วนเข้าด้วยกัน, นี่คือคลาสเต็มที่คุณสามารถคัดลอก‑วางลงใน IDE ของคุณ:

```java
import com.aspose.cells.*;

public class ExcelToPowerPoint {
    public static void main(String[] args) {
        try {
            // Load the workbook
            Workbook workbook = new Workbook("YOUR_DIRECTORY/input.xlsx");

            // Configure export options
            ImageOrPrintOptions exportOptions = new ImageOrPrintOptions();
            exportOptions.setExportEditableTextBoxes(true);

            // Apply the options to the first worksheet
            Worksheet sheet = workbook.getWorksheets().get(0);
            sheet.getPageSetup().setPrintArea("A1:D20");

            // Convert and save as PPTX
            workbook.save("YOUR_DIRECTORY/output.pptx", SaveFormat.PPTX);

            System.out.println("Excel has been successfully exported to PowerPoint.");
        } catch (Exception ex) {
            System.err.println("Error during conversion: " + ex.getMessage());
            ex.printStackTrace();
        }
    }
}
```

### ผลลัพธ์ที่คาดหวัง

เมื่อคุณรันโปรแกรม:

```
Excel has been successfully exported to PowerPoint.
```

และไฟล์ `output.pptx` จะมีสไลด์เดียวที่แสดงช่วง `A1:D20` เป็นกล่องข้อความที่แก้ไขได้.

## ความแปรผันทั่วไปและกรณีขอบ

| สถานการณ์ | การปรับแต่งที่แนะนำ |
|-----------|----------------------|
| **Multiple worksheets** | วนลูป `workbook.getWorksheets()` และเรียก `save` สำหรับแต่ละแผ่น, หรือรวมเป็น PPTX เดียวโดยใช้วัตถุ `Presentation`. |
| **Different page orientation** | ใช้ `sheet.getPageSetup().setOrientation(PageOrientationType.LANDSCAPE)` ก่อนกำหนด print area. |
| **Large ranges** | เพิ่มขนาดสไลด์โดยใช้ `exportOptions.setImageFormat(ImageFormat.PNG)` และปรับ DPI ด้วย `exportOptions.setResolution(300)`. |
| **No editable text needed** | ละเว้น `setExportEditableTextBoxes(true)` เพื่อสร้าง PPTX ที่เร็วกว่าและขนาดเล็กกว่าโดยใช้เนื้อหาแบบ rasterized. |
| **License restrictions** | ในช่วงการประเมิน, วางไฟล์ใบอนุญาตชั่วคราวในโฟลเดอร์รากของโปรเจกต์และเรียก `License license = new License(); license.setLicense("Aspose.Cells.lic");`. |

## เคล็ดลับเพื่อหลีกเลี่ยงข้อผิดพลาด

* **Path handling:** ใช้ `Paths.get(...)` หรือ API `File` ของ Java เพื่อสร้างเส้นทางที่ทำงานข้ามแพลตฟอร์ม การกำหนดค่าแบบฮาร์ดโค้ด `"YOUR_DIRECTORY"` ใช้ได้ในตัวอย่างแต่อาจทำให้เกิดข้อผิดพลาดบนระบบปฏิบัติการต่างๆ.
* **Memory usage:** สำหรับ workbook ขนาดใหญ่มาก, พิจารณาแปลงทีละแผ่นและทำลายอ็อบเจ็กต์ `Workbook` หลังจากแต่ละการแปลง (`workbook.dispose();`).
* **Font issues:** ตรวจสอบให้แน่ใจว่าแบบอักษรที่ใช้ใน Excel ถูกติดตั้งบนเครื่องที่ทำการแปลง; หากไม่เช่นนั้น PowerPoint อาจแทนที่ด้วยแบบอักษรอื่น.

## สรุป

ตอนนี้คุณรู้แล้วว่า **how to export Excel** ไปยังการนำเสนอ PowerPoint ด้วย Java, วิธี **convert excel to pptx**, วิธี **set print area**, และวิธี **create powerpoint from excel** ในโปรแกรมสั้น ๆ เพียงหนึ่งเดียว รูปแบบเดียวกันนี้สามารถขยายเพื่อประมวลผลหลายไฟล์เป็นชุดหรือผสานการแปลงเข้าไปในเว็บเซอร์วิสได้.

### ขั้นตอนต่อไป

* สำรวจ **convert xlsx to pptx** สำหรับหลายแผ่นโดยวนลูปผ่าน worksheets.  
* รวม PPTX ที่สร้างขึ้นกับสไลด์ที่มีอยู่โดยใช้ `XSLFSlideShow` ของ Apache POI.  
* ทำงานอัตโนมัติใน Spring Boot REST endpoint เพื่อให้ผู้ใช้อัปโหลดไฟล์ `.xlsx` และรับไฟล์ `.pptx` ทันที.

คุณสามารถทดลองกับ print area, การจัดหน้า, และตัวเลือกการส่งออกที่ต่างกันได้ตามต้องการ หากพบปัญหาใด ๆ เอกสาร Aspose.Cells for Java มีอ้างอิงรายละเอียดสำหรับทุกคลาสที่ใช้ในคู่มือนี้ ขอให้เขียนโค้ดอย่างสนุกสนาน!

## คุณควรเรียนรู้อะไรต่อไป?

บทแนะนำต่อไปนี้ครอบคลุมหัวข้อที่เกี่ยวข้องอย่างใกล้ชิดและต่อยอดจากเทคนิคที่แสดงในคู่มือนี้ แต่ละแหล่งข้อมูลมีตัวอย่างโค้ดทำงานเต็มรูปแบบพร้อมคำอธิบายขั้นตอนเพื่อช่วยให้คุณเชี่ยวชาญฟีเจอร์ API เพิ่มเติมและสำรวจวิธีการทำงานทางเลือกในโครงการของคุณ.

- [วิธีตั้งค่า print area ใน Excel และส่งออกไปยัง PowerPoint](/cells/english/java/excel-import-export/how-to-set-print-area-excel-and-export-to-powerpoint/)
- [วิธีส่งออก PPTX จาก Excel – คู่มือ Java ฉบับสมบูรณ์](/cells/english/java/excel-import-export/how-to-export-pptx-from-excel-complete-java-guide/)
- [วิธีส่งออกแผนภูมิจาก Excel ไปยัง PowerPoint – คู่มือ Java ฉบับเต็ม](/cells/english/java/integration-interoperability/how-to-export-charts-from-excel-to-powerpoint-full-java-guid/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}