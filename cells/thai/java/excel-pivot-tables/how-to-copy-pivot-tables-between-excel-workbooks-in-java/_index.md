---
category: general
date: 2027-01-01
description: วิธีคัดลอก Pivot Table ใน Java ด้วย Aspose.Cells เรียนรู้การทำสำเนา Pivot
  Table, กำหนดช่วงของ Pivot Table, และคัดลอกช่วงระหว่างเวิร์กบุ๊ก
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to copy pivot
- duplicate pivot table
- duplicate excel pivot
- define pivot table range
- copy range between workbooks
language: th
lastmod: 2027-01-01
og_description: วิธีคัดลอก Pivot Table ใน Java ด้วย Aspose.Cells คู่มือนี้จะแสดงวิธีทำสำเนา
  Pivot Table กำหนดช่วงของ Pivot Table และคัดลอกช่วงระหว่างเวิร์กบุ๊ก
og_image_alt: Screenshot showing how to copy pivot tables between Excel workbooks
  in Java
og_title: วิธีคัดลอกตาราง Pivot ระหว่างไฟล์ Excel ใน Java
schemas:
- author: Aspose
  dateModified: '2027-01-01'
  description: How to copy pivot tables in Java using Aspose.Cells. Learn to duplicate
    pivot tables, define pivot table range, and copy range between workbooks.
  headline: How to copy pivot tables between Excel workbooks in Java
  type: TechArticle
- description: How to copy pivot tables in Java using Aspose.Cells. Learn to duplicate
    pivot tables, define pivot table range, and copy range between workbooks.
  name: How to copy pivot tables between Excel workbooks in Java
  steps:
  - name: '**Loads** the source file (`source.xlsx`).'
    text: '**Loads** the source file (`source.xlsx`).'
  - name: '**Defines** the exact area that holds the pivot (`A1:G20`).'
    text: '**Defines** the exact area that holds the pivot (`A1:G20`).'
  - name: '**Creates** a brand‑new workbook to avoid cache collisions.'
    text: '**Creates** a brand‑new workbook to avoid cache collisions.'
  - name: '**Copies** the range from source to destination, preserving the pivot definition.'
    text: '**Copies** the range from source to destination, preserving the pivot definition.'
  - name: '**Saves** the result as `dest.xlsx`.'
    text: '**Saves** the result as `dest.xlsx`.'
  type: HowTo
tags:
- Java
- Aspose.Cells
- Excel automation
- Pivot tables
title: วิธีคัดลอกตาราง Pivot ระหว่างไฟล์ Excel ใน Java
url: /th/java/excel-pivot-tables/how-to-copy-pivot-tables-between-excel-workbooks-in-java/
---

# วิธีคัดลอก pivot tables ระหว่าง Excel workbooks ใน Java

หากคุณต้องการ **how to copy pivot** tables จาก workbook หนึ่งไปยังอีก workbook หนึ่ง คู่มือฉบับนี้จะให้วิธีแก้ที่สมบูรณ์และพร้อมรัน ไม่ว่าคุณจะกำลังสร้าง engine รายงานหรือทำอัตโนมัติการรวมข้อมูล คุณจะได้เห็นวิธีทำสำเนา pivot table อย่างแม่นยำโดยไม่สูญเสียการกำหนดหรือรูปแบบใด ๆ

การคัดลอก pivot table ไม่ใช่แค่การย้ายเซลล์ดิบ; คุณต้องรักษา pivot cache และช่วงข้อมูลที่อยู่ภายใต้มันไว้ ในขั้นตอนต่อไปเราจะ **duplicate pivot table** objects, **define pivot table range**, และ **copy range between workbooks** ด้วยไลบรารี Aspose.Cells for Java

## สิ่งที่คุณต้องการ

- Java 17 หรือใหม่กว่า (โค้ดสามารถคอมไพล์กับ JDK 8+ ได้เช่นกัน)
- Aspose.Cells for Java (เวอร์ชัน 23.10 หรือใหม่กว่า) – เพิ่ม dependency ของ Maven ตามที่แสดงในบล็อกโค้ดแรก
- ไฟล์ Excel 2 ไฟล์: workbook ต้นทางที่มี pivot table และ workbook ปลายทางเปล่า (บทเรียนนี้จะสร้าง workbook ปลายทางให้โดยอัตโนมัติ)

## ขั้นตอนที่ 1: เพิ่ม Aspose.Cells ไปยังโปรเจกต์ของคุณ

```xml
<!-- pom.xml -->
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-cells</artifactId>
    <version>23.10</version>
</dependency>
```

การเพิ่ม dependency จะทำให้คลาส `Workbook`, `Worksheet`, และ `Range` พร้อมใช้งาน หลังจากการ build เสร็จสิ้น คุณสามารถเริ่มเขียนโค้ด Java ที่ **how to copy pivot** data ได้ทันที

## ขั้นตอนที่ 2: โหลด workbook ต้นทางและหาช่วง pivot table

```java
import com.aspose.cells.*;

public class PivotCopyDemo {
    public static void main(String[] args) throws Exception {

        // Load the source workbook that already contains a pivot table
        Workbook sourceWorkbook = new Workbook("YOUR_DIRECTORY/source.xlsx");

        // Get the first worksheet (adjust the index if your pivot lives elsewhere)
        Worksheet sourceWorksheet = sourceWorkbook.getWorksheets().get(0);

        // Define the range that encloses the entire pivot table.
        // This is the essential part of "define pivot table range".
        Range pivotRange = sourceWorksheet.getCells().createRange("A1:G20");

        // -------------------------------------------------------------
        // From here we will duplicate the pivot table into a new workbook.
        // -------------------------------------------------------------
```

**Why we define the range**: Aspose.Cells ถือว่า pivot table เป็นชุดเซลล์ที่จัดกลุ่มไว้ การสร้าง `Range` ที่ครอบคลุม pivot อย่างชัดเจนจะทำให้แน่ใจว่า cache และการตั้งค่าฟิลด์จะเดินทางพร้อมกับข้อมูล การข้ามขั้นตอนนี้มักทำให้ได้เพียงการคัดลอกค่าธรรมดา ซึ่งทำลายจุดประสงค์ของการทำ **duplicate excel pivot** อย่างแน่นอน

## ขั้นตอนที่ 3: สร้าง workbook ปลายทาง

```java
        // Create an empty workbook that will receive the copied pivot
        Workbook destinationWorkbook = new Workbook();
        Worksheet destinationWorksheet = destinationWorkbook.getWorksheets().get(0);
```

การสร้าง workbook ใหม่จะทำให้แน่ใจว่า workbook ปลายทางไม่มี pivot cache ที่ขัดแย้ง วิธีนี้เป็นวิธีที่ปลอดภัยที่สุดในการ **duplicate pivot table** objects

## ขั้นตอนที่ 4: คัดลอกช่วงที่กำหนด – แกนหลักของ "copy range between workbooks"

```java
        // Perform the actual copy. The source range includes the pivot definition.
        destinationWorksheet.getCells().copyRange(
                pivotRange,
                destinationWorksheet.getCells().createRange("A1")
        );

        // Save the new workbook
        destinationWorkbook.save("YOUR_DIRECTORY/dest.xlsx");
    }
}
```

เมธอด `copyRange` จะคัดลอกทุกอย่างภายใน `pivotRange` รวมถึง pivot cache, การตั้งค่าฟิลด์, และรูปแบบ หลังจากเรียกเมธอดนี้ workbook ปลายทางจะมี **duplicate excel pivot** ที่ทำงานเหมือนต้นฉบับอย่างเต็มที่

### สิ่งที่โค้ดทำขั้นตอนต่อขั้นตอน

1. **Loads** ไฟล์ต้นทาง (`source.xlsx`)  
2. **Defines** พื้นที่ที่เก็บ pivot อย่างแม่นยำ (`A1:G20`)  
3. **Creates** workbook ใหม่เพื่อหลีกเลี่ยงการชนกันของ cache  
4. **Copies** ช่วงจากต้นทางไปยังปลายทาง โดยคงการกำหนดของ pivot ไว้  
5. **Saves** ผลลัพธ์เป็น `dest.xlsx`

## ขั้นตอนที่ 5: ตรวจสอบ pivot ที่ถูกทำสำเนา

เปิด `dest.xlsx` ใน Excel:

- Pivot table ปรากฏที่เซลล์ `A1` ของชีตแรก  
- การรีเฟรช pivot แสดงแหล่งข้อมูลเดียวกับต้นฉบับ  
- รูปแบบ (ความกว้างคอลัมน์, รูปแบบตัวเลข) ยังคงอยู่ครบถ้วน

หากคุณต้องการคัดลอกหลาย pivot ให้ทำซ้ำ **Step 2** ด้วยช่วงที่เหมาะสมและเรียก `copyRange` สำหรับแต่ละรายการ

## จัดการกับกรณีขอบที่พบบ่อย

| สถานการณ์ | วิธีแก้ไข |
|-----------|-----------|
| **Pivot ใช้แหล่งข้อมูลภายนอก** | หลังจากคัดลอก ให้เรียก `pivotTable.refresh()` เพื่อเชื่อมลิงก์ใหม่ หรือกำหนดแหล่งข้อมูลด้วยตนเองโดยใช้ `pivotTable.setDataSource("Sheet1!A1:D100")` |
| **หลาย worksheet มี pivot ที่เกี่ยวข้อง** | สร้าง worksheet ปลายทางสำหรับแต่ละ worksheet ต้นทาง แล้วคัดลอกช่วงไปยัง worksheet ที่ตรงกัน |
| **ต้องการคง slicers หรือ timelines** | slicers เป็นอ็อบเจ็กต์แยกต่างหาก; คัดลอกด้วย `destinationWorksheet.getShapes().addCopy(sourceWorksheet.getShapes().get(i))` |
| **Workbook ขนาดใหญ่ ( > 10 MB )** | ใช้ `WorkbookSettings.setMemorySetting(MemorySetting.MEMORY_PREFERENCE)` ก่อนโหลดเพื่อบรรเทาการใช้หน่วยความจำ |

การปรับเปลี่ยนเหล่านี้ทำให้ตรรกะ **duplicate excel pivot** ของคุณแข็งแรงแม้ในสถานการณ์จริง

## เคล็ดลับพิเศษ: ใช้ named ranges เพื่อการคัดลอกที่ทนต่อการเปลี่ยนแปลงในอนาคต

แทนการกำหนดค่าแบบฮาร์ดโค้ด `"A1:G20"` ให้กำหนด named range ใน workbook ต้นทาง (เช่น `PivotArea`) แล้วดึงค่ามาโดยใช้:

```java
Name pivotName = sourceWorkbook.getWorksheets().getNames().get("PivotArea");
Range pivotRange = pivotName.getRange();
```

Named ranges จะปรับตัวอัตโนมัติหาก pivot ขยายขนาด ทำให้สคริปต์ **how to copy pivot** ของคุณยังคงใช้ได้โดยไม่ต้องแก้ไขโค้ด

## ตัวอย่างเต็มที่พร้อมรัน

```java
import com.aspose.cells.*;

public class PivotCopyDemo {
    public static void main(String[] args) throws Exception {

        // 1️⃣ Load the source workbook containing the pivot table
        Workbook sourceWorkbook = new Workbook("YOUR_DIRECTORY/source.xlsx");
        Worksheet sourceWorksheet = sourceWorkbook.getWorksheets().get(0);

        // 2️⃣ Define the range that includes the pivot table (define pivot table range)
        Range pivotRange = sourceWorksheet.getCells().createRange("A1:G20");

        // 3️⃣ Create a fresh destination workbook
        Workbook destinationWorkbook = new Workbook();
        Worksheet destinationWorksheet = destinationWorkbook.getWorksheets().get(0);

        // 4️⃣ Copy the defined range – this is the core of copy range between workbooks
        destinationWorksheet.getCells().copyRange(
                pivotRange,
                destinationWorksheet.getCells().createRange("A1")
        );

        // 5️⃣ Save the result
        destinationWorkbook.save("YOUR_DIRECTORY/dest.xlsx");

        System.out.println("Pivot table successfully duplicated!");
    }
}
```

เมื่อรันโปรแกรมจะพิมพ์ *“Pivot table successfully duplicated!”* และสร้าง `dest.xlsx` ที่เป็นสำเนาแบบตรงของ pivot ต้นฉบับ ตัวอย่างโค้ดนี้ตอบโจทย์ **how to copy pivot** อย่างครบถ้วนโดยไม่ต้องพึ่งสคริปต์ภายนอก

## สรุป

คุณได้เรียนรู้ **how to copy pivot** tables ระหว่าง Excel workbooks ใน Java แล้ว ด้วยการ **defining the pivot table range**, การใช้ **copy range between workbooks**, และการบันทึกผลลัพธ์ คุณจะได้ workflow **duplicate pivot table** ที่เชื่อถือได้ จากนี้คุณสามารถ:

- ขยายสคริปต์เพื่อจัดการหลาย pivot หรือหลาย worksheet  
- รวมการคัดลอก slicer เพื่อเพิ่มความโต้ตอบ  
- ทำอัตโนมัติในงาน batch ที่รวมรายงานหลายสิบฉบับ

ลองทดลองกับวิธีต่าง ๆ ที่กล่าวมาและแบ่งปันเรื่องราวความสำเร็จของคุณในคอมเมนต์ได้เลย ขอให้สนุกกับการเขียนโค้ด!

## คุณควรเรียนรู้อะไรต่อไป?

บทแนะนำต่อไปนี้ครอบคลุมหัวข้อที่เกี่ยวข้องอย่างใกล้ชิดและต่อยอดจากเทคนิคที่แสดงในคู่มือนี้ แต่ละแหล่งข้อมูลมีตัวอย่างโค้ดทำงานครบถ้วนพร้อมคำอธิบายขั้นตอนเพื่อช่วยให้คุณเชี่ยวชาญฟีเจอร์ API เพิ่มเติมและสำรวจแนวทางการทำงานอื่น ๆ ในโปรเจกต์ของคุณ

- [คัดลอก Pivot Table ระหว่าง Workbooks – คู่มือ Java ขั้นตอนโดยขั้นตอน](/cells/english/java/excel-pivot-tables/copy-pivot-table-between-workbooks-step-by-step-java-guide/)
- [วิธีทำ duplicate pivot tables ด้วย Aspose.Cells Java](/cells/english/java/excel-pivot-tables/how-to-duplicate-pivot-tables-using-aspose-cells-java/)
- [วิธีคัดลอก pivot table ระหว่าง worksheets ใน Java](/cells/english/java/excel-pivot-tables/how-to-copy-a-pivot-table-between-worksheets-in-java/)