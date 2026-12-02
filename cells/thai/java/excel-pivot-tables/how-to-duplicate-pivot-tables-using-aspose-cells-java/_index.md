---
category: general
date: 2026-12-02
description: วิธีทำสำเนาตาราง Pivot ใน Excel ด้วย Aspose.Cells Java. เรียนรู้วิธีคัดลอกแถว,
  รักษาตาราง Pivot, และบันทึกเวิร์กบุ๊กอย่างมีประสิทธิภาพ.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to duplicate pivot
- how to copy rows
- copy rows excel workbook
- copy rows with pivot
- aspose.cells copy rows
language: th
lastmod: 2026-12-02
og_description: วิธีทำสำเนาตาราง Pivot ด้วย Aspose.Cells Java. ปฏิบัติตามคู่มือขั้นตอนนี้เพื่อคัดลอกแถว,
  รักษาตาราง Pivot ไว้ไม่เปลี่ยนแปลง, และบันทึกเวิร์กบุ๊ก.
og_image_alt: Screenshot showing how to duplicate pivot tables by copying rows in
  an Excel workbook
og_title: ทำสำเนาตาราง Pivot ใน Excel ด้วย Aspose.Cells Java
schemas:
- author: Aspose
  dateModified: '2026-12-02'
  description: How to duplicate pivot tables in Excel with Aspose.Cells Java. Learn
    how to copy rows, preserve pivots, and save the workbook efficiently.
  headline: How to duplicate pivot tables using Aspose.Cells Java
  type: TechArticle
- description: How to duplicate pivot tables in Excel with Aspose.Cells Java. Learn
    how to copy rows, preserve pivots, and save the workbook efficiently.
  name: How to duplicate pivot tables using Aspose.Cells Java
  steps:
  - name: Common variations
    text: '| Variation | Code snippet | When to use | |-----------|--------------|-------------|
      | Copy a different range | `worksheet.getCells().copyRows(5, 10, 50);` | When
      the pivot starts at a later row. | | Preserve original formatting only | `CopyOptions
      options = new CopyOptions(); options.setPasteType('
  - name: 1. Multiple pivot tables on the same sheet
    text: 'If the source range includes more than one pivot, `copyRows` duplicates
      **all** pivots in that range. To copy a single pivot, isolate its range first:'
  - name: 2. Large workbooks
    text: Copying thousands of rows can consume memory. Use `Workbook.setMemorySetting(MemorySetting.MEMORY_PREFERENCE)`
      to let Aspose.Cells work in a low‑memory mode.
  - name: 3. Preserving formulas that reference the original pivot
    text: 'Formulas that point to the original pivot remain unchanged. If you need
      them to reference the new pivot, adjust the formulas after copying:'
  - name: 4. When the pivot uses an external data source
    text: The duplicated pivot continues to use the same external connection. Ensure
      the connection is still valid, or recreate it using `PivotTable.setDataSource()`.
  - name: 5. Copying rows without a pivot
    text: If the source range does **not** contain a pivot, `copyRows` behaves like
      a normal row copy. This is useful when you want to **copy rows excel workbook**
      for other purposes, such as moving header rows.
  type: HowTo
- questions:
  - answer: Yes. By default Aspose.Cells copies values, formulas, formats, and merged
      cells. Use `CopyOptions` to change this behavior.
    question: Does `copyRows` also copy cell styles?
  - answer: Not directly with `copyRows`. Instead, copy the range to a `Range` object
      and then use `range.copy(anotherWorksheet.getCells())`.
    question: Can I copy rows to a different worksheet?
  - answer: 'The method overwrites existing rows starting at the destination index.
      Clear the target rows first if you need to preserve them. ## Conclusion You
      now know **how to duplicate pivot** tables in an Excel workbook by using Aspose.Cells
      Java’s `copyRows` method {{< /blocks/products/pf/tutorial-page-sect'
    question: What if the destination row already contains data?
  type: FAQPage
tags:
- Aspose.Cells
- Java
- Excel automation
- Pivot tables
title: วิธีทำสำเนาตาราง Pivot ด้วย Aspose.Cells Java
url: /th/java/excel-pivot-tables/how-to-duplicate-pivot-tables-using-aspose-cells-java/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# วิธีทำสำเนาตาราง Pivot ด้วย Aspose.Cells Java

หากคุณต้องการ **ทำสำเนาตาราง Pivot** ในไฟล์ Excel workbook นี้ คู่มือนี้จะแสดงวิธีแก้ไขที่สมบูรณ์และพร้อมรัน โดยการคัดลอกแถวที่มี Pivot ดั้งเดิม Aspose.Cells จะสร้าง Pivot สำเนาในตำแหน่งใหม่โดยอัตโนมัติ พร้อมคงการเชื่อมต่อข้อมูลและการจัดรูปแบบทั้งหมด

การคัดลอกแถวใน Excel อาจซับซ้อนเมื่อมีตาราง Pivot เข้ามาเกี่ยวข้อง แต่ Aspose.Cells จะจัดการตรรกะของช่วงให้คุณเอง ในส่วนต่อไปนี้คุณจะได้เห็นวิธี **คัดลอกแถว** รักษา Pivot ไว้ครบถ้วนและบันทึกไฟล์ที่แก้ไขแล้ว—ทั้งหมดด้วยโค้ด Java ธรรมดา

## ข้อกำหนดเบื้องต้น

ก่อนเริ่มทำงาน โปรดตรวจสอบว่าคุณมี:

- Java 17 (หรือใหม่กว่า) ที่ติดตั้งและกำหนดค่าใน IDE ของคุณ
- Aspose.Cells for Java 23.9 หรือใหม่กว่า คุณสามารถดาวน์โหลดได้จาก [เว็บไซต์ Aspose](https://purchase.aspose.com/)
- ไฟล์ Excel workbook (`input.xlsx`) ที่มีอย่างน้อยหนึ่งตาราง Pivot ใน worksheet แรก
- ความคุ้นเคยพื้นฐานกับโครงสร้างโปรเจกต์ Java และการจัดการ dependencies ด้วย Maven/Gradle

## ขั้นตอนที่ 1: โหลด workbook ที่มีตาราง Pivot

การดำเนินการแรกคือการเปิด workbook ต้นทาง Aspose.Cells จะอ่านไฟล์เข้าเป็นอ็อบเจกต์ `Workbook` ทำให้คุณเข้าถึงทุก worksheet, cell, และ pivot table ได้

```java
import com.aspose.cells.*;

public class CopyPivotTableTutorial {
    public static void main(String[] args) throws Exception {
        // Load the workbook that contains the pivot table
        Workbook workbook = new Workbook("YOUR_DIRECTORY/input.xlsx");
```

**ทำไมเรื่องนี้ถึงสำคัญ:** การโหลดไฟล์จะสร้างการแสดงผลในหน่วยความจำ ดังนั้นการดำเนินการต่อไปเช่น **คัดลอกแถวพร้อม Pivot** จะทำได้โดยไม่กระทบไฟล์ต้นฉบับบนดิสก์

## ขั้นตอนที่ 2: เขาถึง worksheet ที่มี Pivot

โดยส่วนใหญ่ workbook จะวาง Pivot ไว้บนชีตแรก แต่คุณก็สามารถเลือกชีตใดก็ได้โดยใช้ดัชนีหรือชื่อ ที่นี่เราจะดึง worksheet แรก (`0`‑based index)

```java
        // Access the first worksheet where the pivot table resides
        Worksheet worksheet = workbook.getWorksheets().get(0);
```

**เคล็ดลับ:** หากคุณมีหลาย Pivot ให้ใช้ `worksheet.getPivotTables().get(index)` เพื่อระบุ Pivot ที่ต้องการก่อนทำการคัดลอกแถว

## ขั้นตอนที่ 3: คัดลอกแถว 0‑20 ไปเริ่มที่แถว 30 (ทำสำเนา Pivot)

เมธอด `copyRows` จะคัดลอกบล็อกแถวทั้งหมดรวมถึง Pivot ที่ฝังอยู่ด้วย คำสั่งด้านล่างจะคัดลอกแถว 0‑20 และแทรกสำเนาเริ่มที่แถว 30

```java
        // Copy rows 0‑20 to start at row 30.
        // This range copy also duplicates the pivot table within the new area.
        worksheet.getCells().copyRows(0, 20, 30);
```

**วิธีการทำงาน:**  
- `firstRow` = 0 – ดัชนีของแถวแรกที่ต้องคัดลอก (เริ่มจากศูนย์)  
- `totalRows` = 20 – จำนวนแถวที่ต้องคัดลอก  
- `newRowIndex` = 30 – แถวเริ่มต้นของตำแหน่งปลายทาง  

เนื่องจากช่วงต้นทางมี Pivot อยู่ Aspose.Cells จะสร้างการกำหนด Pivot ใหม่ในช่วงปลายทางโดยอัตโนมัติ นี่คือหัวใจของ **การทำสำเนาตาราง Pivot** โดยไม่ต้องสร้างแคช Pivot ใหม่ด้วยตนเอง

### การเปลี่ยนแปลงทั่วไป

| Variation | Code snippet | When to use |
|-----------|--------------|-------------|
| คัดลอกช่วงอื่น | `worksheet.getCells().copyRows(5, 10, 50);` | เมื่อ Pivot เริ่มที่แถวที่อยู่หลัง |
| คงรูปแบบเดิมเท่านั้น | `CopyOptions options = new CopyOptions(); options.setPasteType(PasteType.ALL); worksheet.getCells().copyRows(0, 20, 30, options);` | หากคุณต้องการควบคุมอย่างละเอียดว่ามีอะไรบ้างที่ถูกคัดลอก |
| ทำสำเนาหลาย Pivot | Loop over `worksheet.getPivotTables()` และเรียก `copyRows` สำหรับช่วงของแต่ละ Pivot | Workbook ที่มีหลายตาราง Pivot บนชีตเดียวกัน |

## ขั้นตอนที่ 4: บันทึก workbook ที่แก้ไขแล้ว

หลังจากคัดลอกเสร็จ ให้เขียน workbook กลับลงดิสก์ คุณสามารถเขียนทับไฟล์เดิมหรือสร้างไฟล์ใหม่ได้

```java
        // Save the modified workbook with the copied pivot table
        workbook.save("YOUR_DIRECTORY/output.xlsx");
    }
}
```

**การตรวจสอบผลลัพธ์:** เปิด `output.xlsx` ใน Excel คุณจะเห็นตาราง Pivot ดั้งเดิมยังคงอยู่ไม่เปลี่ยนแปลง พร้อมกับ Pivot ที่สองเริ่มที่แถว 31 (เพราะแถวเริ่มจากศูนย์ แถว 30 คือแถวที่ 31) ฟิลด์ข้อมูล, ตัวกรอง, และรายการคำนวณทั้งหมดถูกคงไว้

## ตัวอย่างเต็มที่สามารถรันได้

รวมส่วนต่าง ๆ เข้าด้วยกัน นี่คือโปรแกรมเต็มที่คุณสามารถวางลงในคลาส Java แล้วรันได้ทันที:

```java
import com.aspose.cells.*;

public class CopyPivotTableTutorial {
    public static void main(String[] args) throws Exception {
        // 1️⃣ Load the workbook that contains the pivot table
        Workbook workbook = new Workbook("YOUR_DIRECTORY/input.xlsx");

        // 2️⃣ Access the first worksheet where the pivot table resides
        Worksheet worksheet = workbook.getWorksheets().get(0);

        // 3️⃣ Copy rows 0‑20 to start at row 30.
        //    This duplicates the pivot table together with its data.
        worksheet.getCells().copyRows(0, 20, 30);

        // 4️⃣ Save the modified workbook with the copied pivot table
        workbook.save("YOUR_DIRECTORY/output.xlsx");
    }
}
```

**ผลลัพธ์ที่คาดหวัง:**  
- `output.xlsx` มี Pivot ดั้งเดิมอยู่ที่ตำแหน่งเดิม  
- Pivot ที่สองปรากฏเริ่มที่แถว 31 โดยคัดลอกเลย์เอาต์และแหล่งข้อมูลเดิม  

คุณสามารถใช้ Pivot ที่ทำสำเนานี้เพื่อการวิเคราะห์เปรียบเทียบ รายงานช่วงเวลาต่าง ๆ หรือเพียงเป็นสำเนาสำรองก็ได้

## กรณีขอบและเคล็ดลับการปฏิบัติที่ดีที่สุด

### 1. หลายตาราง Pivot บนชีตเดียวกัน
หากช่วงต้นทางรวม Pivot มากกว่าหนึ่งตัว `copyRows` จะทำสำเนา **ทุก** Pivot ในช่วงนั้น หากต้องการคัดลอกเพียง Pivot เดียว ให้แยกช่วงของ Pivot นั้นก่อน:

```java
int pivotStart = worksheet.getPivotTables().get(0).getRow();
int pivotRows = worksheet.getPivotTables().get(0).getRowCount();
worksheet.getCells().copyRows(pivotStart, pivotRows, newRow);
```

### 2. Workbook ขนาดใหญ่
การคัดลอกหลายพันแถวอาจใช้หน่วยความจำมาก ใช้ `Workbook.setMemorySetting(MemorySetting.MEMORY_PREFERENCE)` เพื่อให้ Aspose.Cells ทำงานในโหมดใช้หน่วยความจำน้อย

### 3. การคงสูตรที่อ้างอิง Pivot ดั้งเดิม
สูตรที่อ้างอิง Pivot ดั้งเดิมจะคงไว้ไม่เปลี่ยน หากต้องการให้สูตรอ้างอิง Pivot ใหม่ ให้ปรับสูตรหลังจากคัดลอกเสร็จ:

```java
worksheet.getCells().replace("\\$A\\$1", "$A$31", new ReplaceOptions(ReplaceOptions.REGEX));
```

### 4. เมื่อ Pivot ใช้แหล่งข้อมูลภายนอก
Pivot ที่ทำสำเนาจะยังคงใช้การเชื่อมต่อภายนอกเดียวกัน ตรวจสอบให้แน่ใจว่าการเชื่อมต่อยังใช้งานได้ หรือสร้างใหม่ด้วย `PivotTable.setDataSource()`

### 5. การคัดลอกแถวโดยไม่มี Pivot
หากช่วงต้นทาง **ไม่มี** Pivot `copyRows` จะทำงานเหมือนการคัดลอกแถวปกติ ซึ่งเป็นประโยชน์เมื่อคุณต้องการ **คัดลอกแถวใน Excel workbook** เพื่อวัตถุประสงค์อื่น เช่น ย้ายแถวหัวตาราง

## คำถามที่พบบ่อย

**ถาม: `copyRows` คัดลอกสไตล์ของเซลล์ด้วยหรือไม่?**  
**ตอบ:** ใช่ โดยค่าเริ่มต้น Aspose.Cells จะคัดลอกค่, สูตร, รูปแบบ, และเซลล์ที่รวมกัน ใช้ `CopyOptions` เพื่อเปลี่ยนพฤติกรรมนี้ได้

**ถาม: ฉันสามารถคัดลอกแถวไปยัง worksheet อื่นได้หรือไม่?**  
**ตอบ:** ไม่ได้โดยตรงกับ `copyRows` แต่คุณสามารถคัดลอกช่วงเป็นอ็อบเจกต์ `Range` แล้วใช้ `range.copy(anotherWorksheet.getCells())` เพื่อย้ายไปยังชีตอื่น

**ถาม: ถ้าแถวปลายทางมีข้อมูลอยู่แล้วจะเป็นอย่างไร?**  
**ตอบ:** เมธอดจะเขียนทับแถวที่มีอยู่เริ่มจากตำแหน่งปลายทาง หากต้องการเก็บข้อมูลเดิมไว้ให้ลบแถวเป้าหมายก่อน

## สรุป

คุณได้เรียนรู้ **วิธีทำสำเนาตาราง Pivot** ในไฟล์ Excel โดยใช้เมธอด `copyRows` ของ Aspose.Cells Java แล้ว

## คุณควรเรียนรู้อะไรต่อไป?

บทแนะนำต่อไปนี้ครอบคลุมหัวข้อที่เกี่ยวข้องอย่างใกล้ชิดและต่อยอดจากเทคนิคที่แสดงในคู่มือนี้ ทุกแหล่งข้อมูลมีตัวอย่างโค้ดทำงานครบถ้วนพร้อมคำอธิบายขั้นตอนเพื่อช่วยให้คุณเชี่ยวชาญฟีเจอร์ API เพิ่มเติมและสำรวจวิธีการทำงานแบบอื่นในโปรเจกต์ของคุณ

- [วิธีคัดลอกตาราง Pivot ใน Java ด้วย Aspose.Cells – คู่มือขั้นตอนโดยละเอียด](/cells/english/java/excel-pivot-tables/how-to-copy-pivot-table-in-java-with-aspose-cells-step-by-st/)
- [วิธีคัดลอกตาราง Pivot ระหว่าง Excel workbook ใน Java](/cells/english/java/excel-pivot-tables/how-to-copy-pivot-tables-between-excel-workbooks-in-java/)
- [วิธีสร้างตาราง Pivot ใน Excel ด้วย Aspose.Cells for Java&#58; คู่มือฉบับสมบูรณ์](/cells/english/java/data-analysis/create-pivot-tables-excel-aspose-cells-java/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}