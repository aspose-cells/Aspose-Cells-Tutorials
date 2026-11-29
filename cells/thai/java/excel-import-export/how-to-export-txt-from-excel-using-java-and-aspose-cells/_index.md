---
category: general
date: 2026-11-28
description: วิธีส่งออกไฟล์ txt จาก Excel ด้วย Aspose.Cells เรียนรู้การตั้งค่าตัวเลขที่สำคัญ,
  การคงตัวเลขที่สำคัญ, และการบันทึกเวิร์กบุ๊กเป็น txt เพียงไม่กี่ขั้นตอน.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to export txt
- set significant digits
- keep significant digits
- export excel to txt
- save workbook as txt
language: th
lastmod: 2026-11-28
og_description: วิธีส่งออกไฟล์ txt จาก Excel ด้วย Aspose.Cells คู่มือนี้จะแสดงวิธีตั้งค่าตัวเลขที่สำคัญ,
  รักษาตัวเลขที่สำคัญ, และบันทึกเวิร์กบุ๊กเป็นไฟล์ txt อย่างมีประสิทธิภาพ
og_image_alt: Screenshot of Java code that demonstrates how to export txt from Excel
  while preserving significant digits
og_title: วิธีส่งออกไฟล์ txt จาก Excel ด้วย Java – คู่มือเต็มขั้นตอนโดยละเอียด
schemas:
- author: Aspose
  dateModified: '2026-11-28'
  description: How to export txt from Excel with Aspose.Cells. Learn to set significant
    digits, keep significant digits, and save workbook as txt in a few steps.
  headline: How to export txt from Excel using Java and Aspose.Cells
  type: TechArticle
- description: How to export txt from Excel with Aspose.Cells. Learn to set significant
    digits, keep significant digits, and save workbook as txt in a few steps.
  name: How to export txt from Excel using Java and Aspose.Cells
  steps:
  - name: Expected output
    text: 'After execution, open `output/SigDigits.txt`. You should see:'
  - name: Exporting an entire range
    text: If you need to **export excel to txt** for a specific range rather than
      the whole sheet, set the `setRange` property on `TxtSaveOptions`.
  - name: Using a custom delimiter
    text: 'By default Aspose.Cells separates columns with a tab character. To change
      the delimiter (e.g., to a comma), use:'
  - name: Handling empty cells
    text: 'Empty cells are written as empty strings. If you prefer a placeholder such
      as `NULL`, configure:'
  - name: Large workbooks
    text: 'When dealing with worksheets that contain millions of rows, enable streaming
      to reduce memory consumption:'
  type: HowTo
tags:
- Aspose.Cells
- Java
- TXT export
- Excel automation
title: วิธีส่งออกไฟล์ txt จาก Excel ด้วย Java และ Aspose.Cells
url: /th/java/excel-import-export/how-to-export-txt-from-excel-using-java-and-aspose-cells/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# วิธีการส่งออก txt จาก Excel ด้วย Java และ Aspose.Cells

หากคุณต้องการ **how to export txt** จากเวิร์กบุ๊ก Excel คู่มือนี้จะให้วิธีแก้ไขที่ครบถ้วน คุณจะได้เห็นวิธีตั้งค่า significant digits, keep significant digits, และสุดท้ายบันทึกเวิร์กบุ๊กเป็น txt ด้วยเพียงไม่กี่บรรทัดของโค้ด Java

การส่งออกข้อมูลเป็นไฟล์ plain‑text เป็นความต้องการทั่วไปสำหรับ data pipelines, ระบบ legacy หรือการรายงานอย่างง่าย ตัวอย่างด้านล่างใช้ไลบรารี Aspose.Cells for Java ซึ่งให้การควบคุมระดับละเอียดต่อกระบวนการแปลงเป็น TXT เมื่อจบบทเรียนนี้คุณจะมีโปรแกรมที่ทำงานได้ซึ่งสร้างไฟล์ Excel, จัดรูปแบบค่าตัวเลขด้วยจำนวน significant digits ที่กำหนด, และเขียนผลลัพธ์ลงไฟล์ TXT

## ข้อกำหนดเบื้องต้น

* ติดตั้ง Java Development Kit 17 (หรือใหม่กว่า)
* มี Maven หรือ Gradle เพื่อจัดการ dependencies
* มีลิขสิทธิ์ Aspose.Cells for Java ที่ใช้งานได้ (สามารถใช้ trial ฟรีเพื่อประเมิน)
* มีความคุ้นเคยพื้นฐานกับไวยากรณ์ Java และโครงสร้างโครงการ Maven

## ขั้นตอนที่ 1: ตั้งค่าโครงการ Maven

สร้างโครงการ Maven ใหม่หรือเพิ่ม dependency ของ Aspose.Cells ลงในโครงการที่มีอยู่

```xml
<!-- pom.xml snippet -->
<dependencies>
    <dependency>
        <groupId>com.aspose</groupId>
        <artifactId>aspose-cells</artifactId>
        <version>24.10</version> <!-- Use the latest stable version -->
    </dependency>
</dependencies>
```

การเพิ่ม dependency จะดาวน์โหลดไลบรารีและ JAR ที่เป็น transitive ให้คุณสามารถใช้ API ได้โดยไม่ต้องจัดการ JAR ด้วยตนเอง

## ขั้นตอนที่ 2: สร้างเวิร์กบุ๊กและเขียนค่าตัวเลขขนาดเล็ก

บล็อกโค้ดแรกสร้างอ็อบเจกต์ `Workbook` ใหม่, เข้าถึง worksheet เริ่มต้น, และใส่ค่าตัวเลขเล็ก ๆ ลงในเซลล์ **A1** ค่าดังกล่าวจะแสดงให้เห็นว่าออปชัน **set significant digits** มีผลต่อผลลัพธ์อย่างไร

```java
import com.aspose.cells.*;

public class TxtExportDemo {
    public static void main(String[] args) throws Exception {
        // Create a new workbook and get the first worksheet
        Workbook workbook = new Workbook();
        Worksheet sheet = workbook.getWorksheets().get(0);

        // Put a small numeric value into cell A1
        Cell cell = sheet.getCells().get("A1");
        cell.putValue(0.000123456789);
```

เมธอด `putValue` จะเก็บค่าตัวเลข double‑precision ดิบ ณ จุดนี้เวิร์กบุ๊กยังคงอยู่ในหน่วยความจำเท่านั้น

## ขั้นตอนที่ 3: กำหนดค่า TXT save options เพื่อเก็บ significant digits

Aspose.Cells มีคลาส `TxtSaveOptions` ที่ให้คุณควบคุมวิธีการเขียนตัวเลขลงไฟล์ plain‑text เมธอด `setSignificantDigitsCount` บอกตัวส่งออกให้ **keep significant digits** แทนการใช้รูปแบบทศนิยมคงที่

```java
        // Configure TXT save options
        TxtSaveOptions txtOptions = new TxtSaveOptions();
        // Retain 5 significant digits when exporting
        txtOptions.setSignificantDigitsCount(5); // keep significant digits
```

การตั้งค่าจำนวนเป็น `5` หมายความว่าผลลัพธ์จะมีห้าตัวเลขที่ไม่เป็นศูนย์แรกของค่าต้นฉบับ ไม่ว่าจะมีขนาดเท่าใดก็ตาม นี่คือหัวใจของความต้องการ **export excel to txt** เมื่อความแม่นยำเป็นสิ่งสำคัญ

## ขั้นตอนที่ 4: บันทึกเวิร์กบุ๊กเป็น txt ด้วยตัวเลือกที่กำหนด

ตอนนี้คุณเรียกเมธอด `save` โดยส่งพาธไฟล์ที่ต้องการและอ็อบเจกต์ `TxtSaveOptions` ขั้นตอนนี้จะทำให้การดำเนินการ **save workbook as txt** เสร็จสมบูรณ์

```java
        // Save the workbook as a TXT file
        String outputPath = "output/SigDigits.txt";
        workbook.save(outputPath, txtOptions);
    }
}
```

การรันโปรแกรมจะสร้างไฟล์ชื่อ `SigDigits.txt` ในโฟลเดอร์ `output` ไฟล์นี้จะมีบรรทัดเดียว:

```
0.00012346
```

สังเกตว่าตัวเลขถูกปัดเป็นห้าตัวเลขสำคัญ (`12346`) ซึ่งตรงกับการตั้งค่าจาก **step 3** หากคุณเปลี่ยน `setSignificantDigitsCount` เป็น `3` ไฟล์จะมีค่า `0.000123`

## ตัวอย่างการทำงานเต็มรูปแบบ

ด้านล่างเป็นไฟล์ซอร์ส Java ฉบับสมบูรณ์ พร้อมคอมไพล์และรัน ไม่ต้องเขียนโค้ดเพิ่มเติมใด ๆ

```java
import com.aspose.cells.*;

public class TxtExportDemo {
    public static void main(String[] args) throws Exception {
        // Step 1: Create a new workbook and access the first worksheet
        Workbook workbook = new Workbook();
        Worksheet sheet = workbook.getWorksheets().get(0);

        // Step 2: Put a small numeric value into cell A1
        Cell cell = sheet.getCells().get("A1");
        cell.putValue(0.000123456789);

        // Step 3: Configure TXT save options to keep a specific number of significant digits
        TxtSaveOptions txtOptions = new TxtSaveOptions();
        txtOptions.setSignificantDigitsCount(5); // retain 5 significant digits

        // Step 4: Save the workbook as a TXT file using the configured options
        workbook.save("output/SigDigits.txt", txtOptions);
    }
}
```

### ผลลัพธ์ที่คาดหวัง

หลังจากรันเสร็จ ให้เปิด `output/SigDigits.txt` คุณควรเห็น:

```
0.00012346
```

ไฟล์จะมีค่าตัวเลขที่จัดรูปแบบด้วยห้าตัวเลขสำคัญพอดี แสดงให้เห็นว่าฟีเจอร์ **set significant digits** ทำงานตามที่คาดไว้

## ทำไมต้องใช้ significant digits แทนการกำหนดทศนิยมคงที่?

* **Data integrity** – ชุดข้อมูลทางวิทยาศาสตร์หรือการเงินบางชุดต้องการความแม่นยำสัมพัทธ์เดียวกันทั่วหลายระดับขนาด การกำหนดทศนิยมคงที่อาจตัดข้อมูลสำคัญหรือเพิ่มศูนย์ต่อท้ายที่ไม่จำเป็น
* **Compatibility** – ระบบ legacy ที่รับข้อมูล plain‑text มักคาดหวังตัวเลขในรูปแบบ scientific notation หรือความแม่นยำที่กำหนด การควบคุม significant digits ทำให้คุณตอบสนองความต้องการเหล่านั้นได้โดยไม่ต้องทำ post‑processing
* **Readability** – เมื่อแสดงข้อมูลต่อผู้ใช้ ปริมาณตัวเลขที่น้อยแต่มีความหมายช่วยให้เข้าใจได้ชัดเจนขึ้น

## ความแปรผันทั่วไปและกรณีขอบ

### การส่งออกช่วงทั้งหมด

หากคุณต้องการ **export excel to txt** สำหรับช่วงเฉพาะแทนการส่งออกทั้งชีต ให้ตั้งค่า property `setRange` บน `TxtSaveOptions`

```java
txtOptions.setRange("A1:B10"); // only export cells A1 through B10
```

### การใช้ตัวคั่นแบบกำหนดเอง

โดยค่าเริ่มต้น Aspose.Cells แยกคอลัมน์ด้วยอักขระแท็บ หากต้องการเปลี่ยนตัวคั่น (เช่น เป็นคอมม่า) ให้ใช้:

```java
txtOptions.setSeparator(',');
```

### การจัดการเซลล์ว่าง

เซลล์ว่างจะถูกเขียนเป็นสตริงว่าง หากคุณต้องการ placeholder เช่น `NULL` ให้กำหนดค่า:

```java
txtOptions.setEmptyCellString("NULL");
```

### เวิร์กบุ๊กขนาดใหญ่

เมื่อทำงานกับ worksheet ที่มีแถวหลายล้านแถว ให้เปิดใช้งาน streaming เพื่อลดการใช้หน่วยความจำ:

```java
txtOptions.setEnableMemoryOptimization(true);
```

## เคล็ดลับระดับมืออาชีพ

* **Reuse the same `TxtSaveOptions`** object สำหรับการบันทึกหลายครั้งหากกฎการจัดรูปแบบคงที่ จะช่วยหลีกเลี่ยงการสร้างอ็อบเจกต์ซ้ำ ๆ
* **Validate the output** โดยอ่านไฟล์ TXT ที่สร้างขึ้นกลับเข้า `BufferedReader` แล้วตรวจสอบจำนวนตัวเลข การทดสอบอัตโนมัติช่วยรับประกันว่า setting **keep significant digits** จะไม่ถอยหลัง
* **License placement** – วางไฟล์ลิขสิทธิ์ Aspose.Cells (`Aspose.Total.lic`) ไว้ที่รากของ classpath เรียก `License license = new License(); license.setLicense("Aspose.Total.lic");` ก่อนสร้างเวิร์กบุ๊กเพื่อหลีกเลี่ยง watermark ของรุ่นทดลอง

## สรุป

คุณได้เรียนรู้ **how to export txt** จากเวิร์กบุ๊ก Excel ด้วย Java และ Aspose.Cells, วิธี **set significant digits**, วิธี **keep significant digits** ในไฟล์ที่ส่งออก, และวิธี **save workbook as txt** ด้วยการควบคุมรูปแบบผลลัพธ์อย่างเต็มที่ วิธีนี้ทำงานได้ทั้งตัวอย่างเซลล์เดียวและชุดข้อมูลขนาดใหญ่ และให้ความยืดหยุ่นในการปรับกระบวนการส่งออกให้เข้ากับระบบ downstream ต่าง ๆ

ต่อไปให้สำรวจหัวข้อที่เกี่ยวข้องเช่น **export excel to csv**, **convert Excel to JSON with Aspose.Cells**, หรือ **apply custom number formats before export** แต่ละหัวข้อสร้างบน API เดียวกันและช่วยทำให้กระบวนการแลกเปลี่ยนข้อมูลของคุณราบรื่นยิ่งขึ้น

อย่ากลัวที่จะทดลองเปลี่ยนจำนวน digit, ตัวคั่น, และช่วงที่เลือกเพื่อให้ตรงกับความต้องการของโครงการของคุณ ขอให้เขียนโค้ดอย่างสนุกสนาน!

## สิ่งที่คุณควรเรียนต่อไป?

บทแนะนำต่อไปนี้ครอบคลุมหัวข้อที่เกี่ยวข้องอย่างใกล้ชิดและต่อยอดจากเทคนิคที่แสดงในคู่มือนี้ แต่ละแหล่งข้อมูลมีตัวอย่างโค้ดทำงานครบถ้วนพร้อมคำอธิบายทีละขั้นตอน เพื่อช่วยคุณเชี่ยวชาญฟีเจอร์ API เพิ่มเติมและสำรวจแนวทางการทำงานอื่น ๆ ในโปรเจกต์ของคุณ

- [บันทึก Excel เป็น txt – คู่มือ C# ฉบับสมบูรณ์เพื่อส่งออกตัวเลขด้วย Significant Digits](/cells/english/net/converting-excel-files-to-other-formats/save-excel-as-txt-complete-c-guide-to-export-numbers-with-si/)
- [วิธีส่งออก Excel เป็น TXT ด้วย significant digits จำกัดโดยใช้ Java](/cells/english/java/excel-import-export/how-to-export-excel-to-txt-with-limited-significant-digits-u/)
- [ตั้งค่าตัวคั่นเซลล์แบบกำหนดเอง – ส่งออกตาราง Excel ไปยัง TXT](/cells/english/java/excel-import-export/set-custom-cell-separator-export-excel-table-to-txt/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}