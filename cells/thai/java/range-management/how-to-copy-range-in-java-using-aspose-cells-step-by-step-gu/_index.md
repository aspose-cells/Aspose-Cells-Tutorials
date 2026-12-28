---
category: general
date: 2026-12-28
description: วิธีคัดลอกช่วงใน Java ด้วย Aspose.Cells. เรียนรู้การส่งออกเซลล์ที่เลือก,
  คัดลอกเซลล์ Excel, และทำสำเนาข้อมูลแผ่นงานระหว่างสมุดงาน.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to copy range
- export selected cells
- copy excel cells
- copy range between workbooks
- duplicate worksheet data
language: th
lastmod: 2026-12-28
og_description: วิธีคัดลอกช่วงใน Java ด้วย Aspose.Cells คู่มือนี้จะแสดงวิธีส่งออกเซลล์ที่เลือก,
  คัดลอกเซลล์ Excel, และทำสำเนาข้อมูลแผ่นงานข้ามเวิร์กบุ๊ก
og_image_alt: Screenshot of Java code that copies a range of cells between Excel workbooks
og_title: วิธีคัดลอกช่วงใน Java – บทเรียน Aspose.Cells อย่างครบถ้วน
schemas:
- author: Aspose
  dateModified: '2026-12-28'
  description: How to copy range in Java with Aspose.Cells. Learn to export selected
    cells, copy excel cells, and duplicate worksheet data between workbooks.
  headline: How to copy range in Java using Aspose.Cells – step‑by‑step guide
  type: TechArticle
- description: How to copy range in Java with Aspose.Cells. Learn to export selected
    cells, copy excel cells, and duplicate worksheet data between workbooks.
  name: How to copy range in Java using Aspose.Cells – step‑by‑step guide
  steps:
  - name: Load the source workbook
    text: '```java import com.aspose.cells.*;'
  - name: Define the range you want to export selected cells
    text: '```java private static Range getSourceRange(Workbook source, String address)
      { // Access the first worksheet (index 0) – adjust if you need a different sheet.
      Worksheet sheet = source.getWorksheets().get(0); // Create a Range object that
      covers the address you specify. return sheet.getCells().create'
  - name: Copy the range to a new workbook
    text: '```java private static Workbook copyRangeToNewWorkbook(Range sourceRange)
      throws Exception { // Create an empty workbook that will receive the copied
      data. Workbook dest = new Workbook(); // Add a new worksheet named "Copy". The
      default sheet can be removed if you prefer. Worksheet destSheet = dest.'
  - name: Save the destination workbook
    text: '```java private static void saveDestination(Workbook dest, String outPath)
      throws Exception { // Saves the workbook in XLSX format. You can change the
      format by using a different extension. dest.save(outPath); } ```'
  - name: Full working example
    text: 'Putting the pieces together yields a concise program that demonstrates
      **copy range between workbooks**:'
  - name: Copying merged cells
    text: Merged cells are part of the range metadata. The `copyRange` call automatically
      reproduces the merge information. If you later need to unmerge them, call `destSheet.getCells().unmerge()`
      on the relevant area.
  - name: Preserving conditional formatting
    text: Conditional formatting rules attached to the source range travel with the
      copy operation. No extra code is required, but be aware that rules referencing
      external ranges may need adjustment after the copy.
  - name: Working with large files
    text: 'When copying ranges from workbooks larger than 100 MB, consider enabling
      **memory‑optimized loading**:'
  - name: Copying between different file formats
    text: Aspose.Cells supports XLS, XLSX, CSV, and ODS. The same code works; just
      change the file extensions in the `save` call. For CSV output, use `dest.save("out.csv",
      SaveFormat.CSV);`.
  type: HowTo
- questions:
  - answer: '`copyRange` works on a single worksheet at a time. To copy across sheets,
      repeat the process for each sheet and adjust the destination address accordingly.'
    question: Can I copy a range that spans multiple worksheets?
  - answer: The `copyRange` method overwrites any existing cells in the target area.
      If you need to preserve existing data, choose a destination address that does
      not intersect with populated cells.
    question: What if the destination workbook already contains data?
  - answer: 'Charts are not copied by `copyRange`. To duplicate charts, you must copy
      the entire worksheet (`sourceWorksheet.copy(destinationWorksheet)`) or recreate
      the chart programmatically. ## Recap You now know **how to copy range** in Java
      with Aspose.Cells, how to **export selected cells**, how to **copy '
    question: Does this approach keep chart objects linked to the copied cells?
  type: FAQPage
tags:
- Aspose.Cells
- Java
- Excel automation
title: วิธีคัดลอกช่วงใน Java ด้วย Aspose.Cells – คู่มือทีละขั้นตอน
url: /th/java/range-management/how-to-copy-range-in-java-using-aspose-cells-step-by-step-gu/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# วิธีคัดลอกช่วงใน Java ด้วย Aspose.Cells – คู่มือขั้นตอนต่อขั้นตอน

หากคุณต้องการ **how to copy range** ในแอปพลิเคชัน Java นี้, บทแนะนำนี้ให้โซลูชันที่พร้อมใช้งาน คุณจะได้เห็นวิธีการส่งออกเซลล์ที่เลือกจากเวิร์กบุ๊กหนึ่ง, คัดลอก excel cells ไปยังไฟล์อื่น, และรักษาสูตรและรูปแบบให้คงเดิม

ตัวอย่างทำงานกับ Aspose.Cells for Java 23.12 รุ่นเสถียรล่าสุด ไม่จำเป็นต้องใช้ไลบรารีของบุคคลที่สามเพิ่มเติม และโค้ดสามารถทำงานบน runtime ของ Java 11+ ใดก็ได้

## ข้อกำหนดเบื้องต้น

* Java 11 หรือใหม่กว่า ที่ติดตั้งแล้ว.
* Maven 3.6+ (หรือเครื่องมือสร้างอื่น) เพื่อจัดการ dependencies.
* IDE เช่น IntelliJ IDEA หรือ Eclipse – ตัวแก้ไขใด ๆ ที่สามารถคอมไพล์โค้ด Java ได้ก็ใช้ได้.

Add the Aspose.Cells dependency to your `pom.xml`:

```xml
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-cells</artifactId>
    <version>23.12</version>
    <classifier>jdk17</classifier> <!-- use jdk11 if you run on Java 11 -->
</dependency>
```

> **Pro tip:** หากคุณชอบใช้ Gradle, รายการที่เทียบเท่าคือ `implementation "com.aspose:aspose-cells:23.12"`.

## วิธีคัดลอกช่วงใน Java (ขั้นตอนหลัก)

กระบวนการประกอบด้วยสามขั้นตอนเชิงตรรกะ:

1. โหลดเวิร์กบุ๊กต้นฉบับ.
2. กำหนดและคัดลอกช่วงที่ต้องการ.
3. บันทึกเวิร์กบุ๊กปลายทาง.

แต่ละขั้นตอนถูกห่อหุ้มในเมธอดของตนเองเพื่อให้คุณสามารถนำตรรกะไปใช้ซ้ำในโครงการขนาดใหญ่ได้

### ขั้นตอน 1: โหลดเวิร์กบุ๊กต้นฉบับ

```java
import com.aspose.cells.*;

public class RangeCopyDemo {

    private static Workbook loadSource(String path) throws Exception {
        // Loads the source Excel file from the given file system location.
        return new Workbook(path);
    }
}
```

*Why this matters*: การโหลดเวิร์กบุ๊กสร้างการแสดงผลในหน่วยความจำของทุกแผ่นงาน, สไตล์, และสูตร Aspose.Cells จะทำการพาร์สไฟล์เพียงครั้งเดียว ทำให้การดำเนินการต่อไปเร็วขึ้น

### ขั้นตอน 2: กำหนดช่วงที่คุณต้องการส่งออกเซลล์ที่เลือก

```java
private static Range getSourceRange(Workbook source, String address) {
    // Access the first worksheet (index 0) – adjust if you need a different sheet.
    Worksheet sheet = source.getWorksheets().get(0);
    // Create a Range object that covers the address you specify.
    return sheet.getCells().createRange(address);
}
```

คุณสามารถส่งผ่านที่อยู่รูปแบบ A1 ใดก็ได้ เช่น `"A1:G20"` หรือ `"B2:D5"` เมธอดนี้ทำงานสำหรับ **copy excel cells** ที่มีสูตร, พื้นที่รวม, หรือ pivot tables, โดยคงโครงสร้างข้อมูลพื้นฐานไว้

### ขั้นตอน 3: คัดลอกช่วงไปยังเวิร์กบุ๊กใหม่

```java
private static Workbook copyRangeToNewWorkbook(Range sourceRange) throws Exception {
    // Create an empty workbook that will receive the copied data.
    Workbook dest = new Workbook();
    // Add a new worksheet named "Copy". The default sheet can be removed if you prefer.
    Worksheet destSheet = dest.getWorksheets().add("Copy");
    // Perform the actual copy. The destination address "A1" marks the top‑left corner.
    destSheet.getCells().copyRange(sourceRange, "A1");
    return dest;
}
```

เมธอด `copyRange` จะคัดลอก **duplicate worksheet data** รวมถึงค่าของเซลล์, สูตร, การจัดรูปแบบ, และคอมเมนต์ หากช่วงต้นทางมี pivot table, แคชของ pivot จะถูกถ่ายโอนด้วย ทำให้เวิร์กบุ๊กปลายทางสามารถคำนวณใหม่ได้อย่างถูกต้อง

### ขั้นตอน 4: บันทึกเวิร์กบุ๊กปลายทาง

```java
private static void saveDestination(Workbook dest, String outPath) throws Exception {
    // Saves the workbook in XLSX format. You can change the format by using a different extension.
    dest.save(outPath);
}
```

### ตัวอย่างทำงานเต็ม

การรวมส่วนต่าง ๆ เข้าด้วยกันให้ได้โปรแกรมสั้น ๆ ที่แสดง **copy range between workbooks**:

```java
import com.aspose.cells.*;

public class RangeCopyDemo {

    public static void main(String[] args) throws Exception {
        // Adjust these paths to match your environment.
        String sourcePath = "YOUR_DIRECTORY/source.xlsx";
        String destinationPath = "YOUR_DIRECTORY/copied.xlsx";

        // 1. Load the source workbook.
        Workbook sourceWorkbook = loadSource(sourcePath);

        // 2. Define the range you want to copy (including any pivot tables).
        Range sourceRange = getSourceRange(sourceWorkbook, "A1:G20");

        // 3. Copy the range into a new workbook.
        Workbook destinationWorkbook = copyRangeToNewWorkbook(sourceRange);

        // 4. Save the result.
        saveDestination(destinationWorkbook, destinationPath);

        System.out.println("Range copied successfully to " + destinationPath);
    }

    private static Workbook loadSource(String path) throws Exception {
        return new Workbook(path);
    }

    private static Range getSourceRange(Workbook source, String address) {
        Worksheet sheet = source.getWorksheets().get(0);
        return sheet.getCells().createRange(address);
    }

    private static Workbook copyRangeToNewWorkbook(Range sourceRange) throws Exception {
        Workbook dest = new Workbook();
        Worksheet destSheet = dest.getWorksheets().add("Copy");
        destSheet.getCells().copyRange(sourceRange, "A1");
        return dest;
    }

    private static void saveDestination(Workbook dest, String outPath) throws Exception {
        dest.save(outPath);
    }
}
```

**ผลลัพธ์ที่คาดหวัง**

การรันโปรแกรมจะแสดงผล:

```
Range copied successfully to YOUR_DIRECTORY/copied.xlsx
```

ไฟล์ `copied.xlsx` ตอนนี้มีแผ่นงานชื่อ **Copy** พร้อมข้อมูล, การจัดรูปแบบ, และสูตรที่ตรงกับบล็อก `"A1:G20"` ดั้งเดิมของ `source.xlsx`

## การจัดการกับความแปรผันทั่วไปและกรณีขอบ

### การคัดลอกเซลล์ที่รวมกัน

เซลล์ที่รวมกันเป็นส่วนหนึ่งของเมตาดาต้าของช่วง การเรียก `copyRange` จะสร้างข้อมูลการรวมใหม่โดยอัตโนมัติ หากคุณต้องการยกเลิกการรวมในภายหลัง ให้เรียก `destSheet.getCells().unmerge()` บนพื้นที่ที่เกี่ยวข้อง

### การคงรูปแบบตามเงื่อนไข

กฎการจัดรูปแบบตามเงื่อนไขที่แนบกับช่วงต้นทางจะถูกคัดลอกพร้อมการดำเนินการ ไม่จำเป็นต้องเขียนโค้ดเพิ่มเติม แต่ควรระวังว่ากฎที่อ้างอิงช่วงภายนอกอาจต้องปรับหลังการคัดลอก

### การทำงานกับไฟล์ขนาดใหญ่

เมื่อคัดลอกช่วงจากเวิร์กบุ๊กที่ใหญ่กว่า 100 MB, ควรพิจารณาเปิดใช้งาน **memory‑optimized loading**:

```java
LoadOptions opts = new LoadOptions(LoadOptions.XLSX);
opts.setMemorySetting(LoadOptions.MemorySetting.MEMORY_PREFERENCE);
Workbook largeWorkbook = new Workbook("bigfile.xlsx", opts);
```

### การคัดลอกระหว่างรูปแบบไฟล์ต่าง ๆ

Aspose.Cells รองรับ XLS, XLSX, CSV, และ ODS. โค้ดเดียวกันทำงานได้; เพียงเปลี่ยนส่วนขยายไฟล์ในคำสั่ง `save` สำหรับการส่งออกเป็น CSV ให้ใช้ `dest.save("out.csv", SaveFormat.CSV);`.

## คำถามที่พบบ่อย

**Q: Can I copy a range that spans multiple worksheets?**  
A: `copyRange` ทำงานบนแผ่นงานเดียวในแต่ละครั้ง หากต้องการคัดลอกจากหลายแผ่นงาน ให้ทำซ้ำกระบวนการสำหรับแต่ละแผ่นและปรับที่อยู่ปลายทางให้เหมาะสม

**Q: What if the destination workbook already contains data?**  
A: เมธอด `copyRange` จะเขียนทับเซลล์ที่มีอยู่ในพื้นที่เป้าหมาย หากคุณต้องการคงข้อมูลเดิม ให้เลือกที่อยู่ปลายทางที่ไม่ทับกับเซลล์ที่มีข้อมูล

**Q: Does this approach keep chart objects linked to the copied cells?**  
A: ชาร์ตจะไม่ถูกคัดลอกโดย `copyRange` หากต้องการคัดลอกชาร์ต คุณต้องคัดลอกแผ่นงานทั้งหมด (`sourceWorksheet.copy(destinationWorksheet)`) หรือสร้างชาร์ตใหม่ด้วยโปรแกรม

## สรุป

ตอนนี้คุณรู้แล้วว่า **how to copy range** ใน Java ด้วย Aspose.Cells, วิธี **export selected cells**, วิธี **copy excel cells** พร้อมคงสูตรและการจัดรูปแบบ, และวิธี **duplicate worksheet data** ระหว่างเวิร์กบุ๊ก ตัวอย่างที่สมบูรณ์และสามารถรันได้สามารถนำไปใส่ในโครงการ Java ใดก็ได้

## ขั้นตอนต่อไป

* สำรวจ **copy range between workbooks** สำหรับแผ่นงานทั้งหมดโดยใช้ `sourceWorksheet.copy(destinationWorksheet)`.
* ลองส่งออกช่วงที่คัดลอกเป็น CSV หรือ PDF ด้วย `SaveFormat.CSV` หรือ `SaveFormat.PDF`.
* ผสานตรรกะนี้เข้ากับเว็บเซอร์วิสที่รับไฟล์ Excel ที่อัปโหลดและส่งคืนเวิร์กบุ๊กที่กรองแล้ว.

คุณสามารถทดลองกับที่อยู่ช่วงต่าง ๆ, รูปแบบเวิร์กบุ๊ก, และกลยุทธ์การจัดการข้อผิดพลาดได้ตามต้องการ หากคุณเจอสถานการณ์ที่ไม่ได้กล่าวถึงในที่นี้, เอกสารอ้างอิง Aspose.Cells API มีคำแนะนำโดยละเอียดสำหรับตัวเลือกการคัดลอกขั้นสูง ขอให้สนุกกับการเขียนโค้ด!

## คุณควรเรียนรู้อะไรต่อไป?

บทแนะนำต่อไปนี้ครอบคลุมหัวข้อที่เกี่ยวข้องอย่างใกล้ชิดและต่อยอดจากเทคนิคที่แสดงในคู่มือนี้ แต่ละแหล่งข้อมูลมีตัวอย่างโค้ดทำงานครบถ้วนพร้อมคำอธิบายขั้นตอนต่อขั้นตอน เพื่อช่วยให้คุณเชี่ยวชาญฟีเจอร์ API เพิ่มเติมและสำรวจวิธีการดำเนินการทางเลือกในโครงการของคุณ

- [วิธีคัดลอกเซลล์ระหว่างเวิร์กบุ๊ก Excel ใน Java](/cells/english/java/workbook-operations/how-to-copy-cells-between-excel-workbooks-in-java/)
- [สร้างแผ่นงานใหม่และคัดลอกช่วง Excel ด้วย Aspose.Cells](/cells/english/java/range-management/create-new-worksheet-and-copy-excel-range-with-aspose-cells/)
- [วิธีส่งออกช่วง Excel เป็นภาพใน Java ด้วย Aspose.Cells](/cells/english/java/images-shapes/how-to-export-excel-range-as-image-in-java-with-aspose-cells/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}