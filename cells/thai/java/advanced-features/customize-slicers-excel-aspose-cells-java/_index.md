---
date: '2026-12-05'
description: เรียนรู้วิธีเพิ่ม slicer ใน Excel และรีเฟรชโดยใช้ Aspose.Cells for Java
  ครอบคลุมการตั้งค่า Maven, การปรับแต่ง slicer, และการรีเฟรชแบบไดนามิก
keywords:
- how to add slicer
- customize excel slicer
- maven aspose cells
- refresh excel slicer
- dynamic excel slicer
lastmod: '2026-12-05'
og_description: เรียนรู้วิธีเพิ่ม slicer ใน Excel และรีเฟรชโดยใช้ Aspose.Cells for
  Java คู่มือรวมการตั้งค่า Maven dependency, การปรับแต่ง slicer, และขั้นตอนการรีเฟรชแบบไดนามิก
og_image_alt: Step‑by‑step guide for adding and refreshing Excel slicers with Aspose.Cells
  Java SDK
og_title: วิธีเพิ่ม slicer ใน Excel ด้วย Aspose.Cells for Java
schemas:
- author: Aspose
  dateModified: '2026-12-05'
  description: Learn how to add slicer to Excel and refresh it using Aspose.Cells
    for Java, covering Maven setup, slicer customization, and dynamic refresh.
  headline: How to add slicer to Excel with Aspose.Cells for Java
  type: TechArticle
- description: Learn how to add slicer to Excel and refresh it using Aspose.Cells
    for Java, covering Maven setup, slicer customization, and dynamic refresh.
  name: How to add slicer to Excel with Aspose.Cells for Java
  steps:
  - name: '**Java Development Kit** – JDK 8 or newer installed.'
    text: '**Java Development Kit** – JDK 8 or newer installed.'
  - name: '**Maven** – for dependency management (or Gradle if you prefer).'
    text: '**Maven** – for dependency management (or Gradle if you prefer).'
  - name: '**Aspose.Cells for Java** – either a free trial or a licensed version.'
    text: '**Aspose.Cells for Java** – either a free trial or a licensed version.'
  - name: '**Basic Java knowledge** – you should be comfortable creating Maven projects
      and running Java applications.'
    text: '**Basic Java knowledge** – you should be comfortable creating Maven projects
      and running Java applications.'
  - name: Retrieve the `Worksheet` that contains the table.
    text: Retrieve the `Worksheet` that contains the table.
  - name: Call `worksheet.getSlicers().add()` with the table name and column you want
      to filter.
    text: Call `worksheet.getSlicers().add()` with the table name and column you want
      to filter.
  - name: Adjust properties such as `setTop`, `setLeft`, `setHeight`, `setWidth`,
      and `setTitle`.
    text: Adjust properties such as `setTop`, `setLeft`, `setHeight`, `setWidth`,
      and `setTitle`.
  - name: '**Data analysis portals** – Provide analysts with one‑click filters that
      mirror the underlying data model.'
    text: '**Data analysis portals** – Provide analysts with one‑click filters that
      mirror the underlying data model.'
  - name: '**Automated reporting pipelines** – Generate daily dashboards where slicers
      are pre‑positioned and titled for executive consumption.'
    text: '**Automated reporting pipelines** – Generate daily dashboards where slicers
      are pre‑positioned and titled for executive consumption.'
  - name: '**Embedded Excel dashboards** – When Excel files are embedded in SharePoint
      or Teams, slicers let users explore data without leaving the host application.'
    text: '**Embedded Excel dashboards** – When Excel files are embedded in SharePoint
      or Teams, slicers let users explore data without leaving the host application.'
  type: HowTo
- questions:
  - answer: Add a slicer to Excel and refresh its view programmatically.
    question: What is the main goal?
  - answer: Aspose.Cells for Java (available via Maven).
    question: Which library provides the API?
  - answer: Yes—a commercial license is required; a free trial works for evaluation.
    question: Do I need a license for production?
  - answer: JDK 8 or higher.
    question: Which Java versions are supported?
  - answer: Absolutely—just add the Aspose.Cells dependency shown below.
    question: Can I use this in a Maven project?
  type: FAQPage
tags:
- add slicer to excel
- aspose.cells
- java excel automation
title: วิธีเพิ่ม slicer ใน Excel ด้วย Aspose.Cells for Java
url: /th/java/advanced-features/customize-slicers-excel-aspose-cells-java/
weight: 1
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# เชี่ยวชาญการปรับแต่ง Slicer ใน Excel ด้วย Aspose.Cells สำหรับ Java

## บทนำ

เมื่อคุณต้องการให้ผู้ใช้ปลายทางมีวิธีการกรองตารางข้อมูลขนาดใหญ่ที่เข้าใจง่าย, **การเพิ่ม slicer ลงใน Excel** เป็นวิธีที่มองเห็นได้ชัดเจนที่สุด ในหลายรายงานระดับองค์กร slicer ต้องถูกสร้าง, วางตำแหน่ง, และรีเฟรชโดยอัตโนมัติเพื่อให้สมุดงานสอดคล้องกับข้อมูลล่าสุดอยู่เสมอ บทเรียนนี้จะแสดงให้คุณ **วิธีเพิ่ม slicer ลงใน Excel** และทำให้มันซิงโครไนซ์โดยใช้ Aspose.Cells สำหรับ Java คุณจะได้เห็นทุกอย่างตั้งแต่การติดตั้ง Maven dependency จนถึงการบันทึกสมุดงาน พร้อมเคล็ดลับการใช้งานจริงสำหรับสถานการณ์การรายงาน

**What you’ll learn**

- ติดตั้งและกำหนดค่าแพคเกจ Aspose.Cells Maven
- สร้าง slicer, ตั้งค่าขนาด, ชื่อ, และตำแหน่ง
- รีเฟรช slicer อย่างโปรแกรมเมติกหลังจากข้อมูลเปลี่ยนแปลง
- เพิ่มประสิทธิภาพการทำงานสำหรับสมุดงานขนาดใหญ่

พร้อมทำให้แดชบอร์ด Excel ของคุณโต้ตอบได้หรือยัง? ไปดำน้ำกันเลย.

## คำตอบอย่างรวดเร็ว
- **เป้าหมายหลักคืออะไร?** เพิ่ม slicer ลงใน Excel และรีเฟรชมุมมองโดยโปรแกรมเมติก
- **ไลบรารีใดให้ API?** Aspose.Cells สำหรับ Java (พร้อมให้ใช้ผ่าน Maven)
- **ต้องการไลเซนส์สำหรับการผลิตหรือไม่?** ใช่—ต้องมีไลเซนส์เชิงพาณิชย์; เวอร์ชันทดลองฟรีใช้สำหรับการประเมิน
- **รองรับเวอร์ชัน Java ใด?** JDK 8 หรือสูงกว่า
- **สามารถใช้ในโปรเจกต์ Maven ได้หรือไม่?** แน่นอน—เพียงเพิ่ม dependency ของ Aspose.Cells ตามที่แสดงด้านล่าง

## “add slicer to excel” คืออะไร?

Slicer คือคอนโทรลแบบปุ่มโต้ตอบที่ช่วยให้ผู้ใช้กรองข้อมูลตารางด้วยการคลิกเดียว การเพิ่ม slicer ลงใน Excel ให้ผู้ใช้ปลายทางมีวิธีการมองเห็นเพื่อแบ่งและกรองข้อมูลโดยไม่ต้องเปิดกล่องโต้ตอบฟิลเตอร์ **Aspose.Cells ให้คุณสร้างและจัดรูปแบบ slicer ทั้งหมดจากโค้ด Java** ซึ่งเหมาะอย่างยิ่งสำหรับการสร้างรายงานอัตโนมัติและการประมวลผลเป็นชุด

## ทำไมต้องปรับแต่ง slicer ด้วย Aspose.Cells?

คุณควรปรับแต่ง slicer เมื่อคุณต้องการ **การควบคุมแบบโปรแกรมเมติกเต็มรูปแบบ**, การสร้างแบรนด์ที่สอดคล้อง, และ **การอัปเดตแบบไดนามิก** Aspose.Cells รองรับ **ไฟล์ฟอร์แมตกว่า 50 ประเภท** และสามารถประมวลผลสมุดงานที่มี **มากกว่า 1 ล้านแถว** โดยไม่ต้องโหลดไฟล์ทั้งหมดเข้าสู่หน่วยความจำ ทำให้เหมาะสำหรับสายงานการรายงานขนาดใหญ่ slicer ที่ปรับแต่งแล้วยังช่วยให้คุณ:
- จัดสีและฟอนต์ให้สอดคล้องกับแนวทางสไตล์ขององค์กร
- วาง slicer อย่างแม่นยำบนแผ่นงานเพื่อให้ได้เลย์เอาต์ที่เรียบหรู
- รีเฟรช slicer อัตโนมัติหลังจากรีเฟรชข้อมูล เพื่อให้แดชบอร์ดแม่นยำ

## ข้อกำหนดเบื้องต้น

1. **Java Development Kit** – ติดตั้ง JDK 8 หรือใหม่กว่า
2. **Maven** – สำหรับการจัดการ dependency (หรือ Gradle หากคุณต้องการ)
3. **Aspose.Cells for Java** – ไม่ว่าจะเป็นเวอร์ชันทดลองฟรีหรือเวอร์ชันที่มีไลเซนส์
4. **ความรู้พื้นฐาน Java** – คุณควรคุ้นเคยกับการสร้างโปรเจกต์ Maven และการรันแอปพลิเคชัน Java

## การตั้งค่า Aspose.Cells สำหรับ Java

### การกำหนดค่า Maven Aspose.Cells dependency

เพิ่มโค้ดสแนปเปิ้ลต่อไปนี้ลงในไฟล์ `pom.xml` ของคุณภายในแท็ก `<dependencies>`:

```xml
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-cells</artifactId>
    <version>25.3</version>
    <classifier>jdk17</classifier>
</dependency>
```

```xml
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-cells</artifactId>
    <version>25.3</version>
</dependency>
```

### การกำหนดค่า Gradle

หากคุณใช้ Gradle ให้ใส่บรรทัดนี้ในไฟล์ `build.gradle` ของคุณ:

```groovy
implementation 'com.aspose:aspose-cells:25.3:jdk17'
```

```gradle
compile(group: 'com.aspose', name: 'aspose-cells', version: '25.3')
```

### การรับไลเซนส์

เริ่มต้นด้วย **การทดลองใช้ฟรี** ของ Aspose.Cells เพื่อสำรวจคุณสมบัติต่าง ๆ:

- [Free Trial](https://releases.aspose.com/cells/java/)  

สำหรับการใช้งานในผลิตภัณฑ์ ให้ซื้อไลเซนส์หรือขอไลเซนส์ชั่วคราว:

- [Purchase](https://purchase.aspose.com/buy)  
- [Temporary License](https://purchase.aspose.com/temporary-license/)

### การเริ่มต้นพื้นฐาน

หลังจากเพิ่ม dependency แล้ว คุณสามารถเริ่มทำงานกับสมุดงานได้ ขั้นตอนแรกคือสร้างอ็อบเจ็กต์ `License` (หากคุณมีไฟล์ไลเซนส์) แล้วโหลดสมุดงาน:

```java
import com.aspose.cells.*;

public class SlicerDemo {
    public static void main(String[] args) throws Exception {
        // Apply license if you have one
        License license = new License();
        license.setLicense("Aspose.Cells.lic");

        // Load an existing workbook
        Workbook workbook = new Workbook("input.xlsx");
        // Your code will continue here...
    }
}
```

```java
import com.aspose.cells.Workbook;
```

## วิธีเพิ่ม slicer ลงใน Excel ด้วย Aspose.Cells สำหรับ Java

โหลดสมุดงาน, ค้นหาตารางที่ต้องการกรอง, แล้วเรียก API การสร้าง slicer คำตอบโดยตรงนี้อธิบายขั้นตอนหลักในสองบรรทัดโค้ด: สร้างอ็อบเจ็กต์ `Slicer` ด้วยชื่อคอลัมน์เป้าหมายและเพิ่มลงในแผ่นงาน หลังจากนั้นคุณสามารถปรับคุณสมบัติดูได้

### การโหลดและเข้าถึงสมุดงานของคุณ

`Workbook` คืออ็อบเจ็กต์ระดับบนสุดของ Aspose.Cells ที่แสดงไฟล์ Excel หนึ่งไฟล์ในหน่วยความจำ เมื่อคุณมีอินสแตนซ์ `Workbook` แล้ว คุณสามารถทำงานกับแผ่นงาน, ตาราง, และ slicer ได้

```java
// Load sample Excel file containing a table.
Workbook workbook = new Workbook("sampleCreateSlicerToExcelTable.xlsx");

// Access first worksheet.
Worksheet worksheet = workbook.getWorksheets().get(0);
```

### การเพิ่มและปรับแต่ง slicer

คลาส `Slicer` มีเมธอดสำหรับสร้าง slicer, ตั้งค่าตำแหน่ง, ขนาด, ชื่อ, และการมองเห็น ด้านล่างเป็นขั้นตอนการทำงานทั่วไป:
1. ดึง `Worksheet` ที่มีตารางอยู่
2. เรียก `worksheet.getSlicers().add()` พร้อมชื่อเทเบิลและคอลัมน์ที่ต้องการกรอง
3. ปรับคุณสมบัติเช่น `setTop`, `setLeft`, `setHeight`, `setWidth`, และ `setTitle`

```java
// Access the first table in the worksheet.
ListObject table = worksheet.getListObjects().get(0);

// Add a slicer for the first column.
int idx = worksheet.getSlicers().add(table, 0, "H5");
Slicer slicer = worksheet.getSlicers().get(idx);
```

#### การวางตำแหน่ง

คุณสามารถควบคุมตำแหน่งที่ slicer ปรากฏโดยตั้งค่าพิกัดบน‑ซ้าย (เป็นจุด) ตัวอย่างเช่น `slicer.setTop(50); slicer.setLeft(300);` จะวาง slicer ห่างจากขอบบน 50 จุดและจากขอบซ้าย 300 จุดของแผ่นงาน

```java
slicer.setPlacement(PlacementType.FREE_FLOATING); // Free-floating placement
```

#### ขนาดและชื่อ

ขนาดการแสดงผลของ slicer กำหนดโดยความสูงและความกว้าง ใช้ `slicer.setHeight(150); slicer.setWidth(200);` เพื่อทำให้มันใหญ่พอสำหรับการคลิกง่าย ชื่อที่แสดงเหนือปุ่มสามารถตั้งค่าได้ด้วย `slicer.setTitle("Region");` เพื่อให้ผู้ใช้เข้าใจว่าปุ่มควบคุมอะไร

```java
slicer.setRowHeightPixel(50);
slicer.setWidthPixel(500);
slicer.setTitle("Aspose");
slicer.setAlternativeText("Alternate Text");
```

#### การมองเห็นและการล็อค

หากต้องการซ่อน slicer ชั่วคราวหรือป้องกันไม่ให้ผู้ใช้ย้ายมัน ให้เรียก `slicer.setVisible(false);` หรือ `slicer.setLocked(true);` ตามลำดับ คุณสมบัติเหล่านี้มีประโยชน์เมื่อสร้างรายงานที่จะเผยแพร่ต่อไปเป็นไฟล์อ่าน‑อย่างเดียว

```java
slicer.setPrintable(false); // Do not include slicer in prints
slicer.setLocked(false);    // Allow edits to the slicer
```

## วิธีรีเฟรช slicer ใน Excel

หลังจากที่คุณแก้ไขข้อมูลหรือเปลี่ยนแปลงคุณสมบัติของ slicer คุณต้อง **รีเฟรช slicer ใน Excel** เพื่อให้การแสดงผลสะท้อนสถานะล่าสุด เรียก `slicer.refresh();` บนแต่ละ slicer ที่คุณแก้ไข วิธีเดียวนี้จะคำนวณปุ่มฟิลเตอร์ใหม่และอัปเดตตารางที่เชื่อมโยงโดยไม่ต้องให้ผู้ใช้เปิด Excel

```java
slicer.refresh();
```

## การบันทึกสมุดงานของคุณ

เมื่อการปรับแต่งทั้งหมดเสร็จสิ้น ให้บันทึกสมุดงานในรูปแบบที่ต้องการ Aspose.Cells สามารถเขียนเป็น XLSX, XLS, CSV, PDF และอื่น ๆ ใช้ `workbook.save("output.xlsx", SaveFormat.XLSX);` เพื่อสร้างไฟล์ Excel มาตรฐานที่คงฟังก์ชัน slicer ไว้

```java
workbook.save("outputChangeSlicerProperties.xlsx", SaveFormat.XLSX);
```

## การประยุกต์ใช้ในทางปฏิบัติ

การปรับแต่ง slicer มีประโยชน์ในหลายสถานการณ์จริง:
1. **พอร์ทัลการวิเคราะห์ข้อมูล** – ให้ผู้วิเคราะห์ใช้ฟิลเตอร์คลิกเดียวที่สะท้อนโมเดลข้อมูลพื้นฐาน
2. **สายงานการรายงานอัตโนมัติ** – สร้างแดชบอร์ดประจำวันที่ slicer ถูกวางตำแหน่งและตั้งชื่อไว้ล่วงหน้าเพื่อการใช้งานของผู้บริหาร
3. **แดชบอร์ด Excel ฝังในระบบ** – เมื่อไฟล์ Excel ฝังใน SharePoint หรือ Teams, slicer ช่วยให้ผู้ใช้สำรวจข้อมูลโดยไม่ต้องออกจากแอปพลิเคชันโฮสต์

## ข้อควรพิจารณาด้านประสิทธิภาพ

เมื่อจัดการกับสมุดงานขนาดใหญ่หรือ slicer จำนวนมาก ให้คำนึงถึงแนวทางปฏิบัติที่ดีที่สุดต่อไปนี้:
- **การจัดการหน่วยความจำ** – ปล่อยอ็อบเจ็กต์สมุดงาน (`workbook.dispose();`) ทันทีเมื่อเสร็จเพื่อคืนหน่วยความจำเนทีฟ
- **อัปเดตคุณสมบัติเป็นชุด** – เปลี่ยนคุณสมบัติของ slicer ทั้งหมดก่อน แล้วเรียก `refresh()` ครั้งเดียวเพื่อหลีกเลี่ยงการคำนวณซ้ำ
- **รีเฟรชแบบเลือก** – รีเฟรชเฉพาะ slicer ที่ข้อมูลพื้นฐานเปลี่ยนแปลง; นี้ช่วยลดการใช้ CPU ได้ถึง 40 % ในสถานการณ์ที่โหลดสูง

## คำถามที่พบบ่อย

**ถาม:** หากฉันพบข้อผิดพลาดในการเพิ่ม slicer จะทำอย่างไร?  
**ตอบ:** ตรวจสอบว่าแผ่นงานมีตาราง Excel ที่ถูกต้อง (ListObject) API ของ slicer ทำงานได้เฉพาะกับตาราง ไม่ใช่ช่วงข้อมูลดิบ

**ถาม:** ฉันสามารถเปลี่ยน slicer แบบไดนามิกตามอินพุตของผู้ใช้ได้หรือไม่?  
**ตอบ:** ได้—เปิด UI ง่าย ๆ (เช่น Java Swing dialog) เพื่อรับค่าฟิลเตอร์ แล้วเรียก `slicer.setSelectedItems(...)` ตามด้วย `slicer.refresh();`

**ถาม:** ข้อผิดพลาดทั่วไปเมื่อปรับแต่ง slicer มีอะไรบ้าง?  
**ตอบ:** ลืมเรียก `slicer.refresh()` หลังจากเปลี่ยนคุณสมบัติจะทำให้การแสดงผลล้าสมัย นอกจากนี้ การใช้ชื่อคอลัมน์ที่มีอักขระพิเศษอาจต้องทำการ escape

**ถาม:** จะจัดการไฟล์ Excel ขนาดใหญ่ที่มี slicer หลายตัวอย่างไร?  
**ตอบ:** ใช้ streaming API ของ Aspose.Cells (`WorkbookFactory.create(InputStream, LoadOptions)`) เพื่อโหลดเฉพาะส่วนที่ต้องการ และรีเฟรช slicer อย่างเลือกสรร

**ถาม:** มีการสนับสนุนหากต้องการความช่วยเหลือหรือไม่?  
**ตอบ:** แน่นอน—เยี่ยมชม [Aspose Support Forums](https://forum.aspose.com/c/cells/9) เพื่อรับความช่วยเหลือจากทีมผลิตภัณฑ์และชุมชน

## แหล่งข้อมูล
- **เอกสาร:** [Aspose.Cells Java Documentation](https://reference.aspose.com/cells/java/)  
- **ดาวน์โหลด:** [Aspose.Cells Java Releases](https://releases.aspose.com/cells/java/)  
- **การซื้อและไลเซนส์:** [Buy Aspose Cells](https://purchase.aspose.com/buy)  
- **ทดลองและไลเซนส์:** [Free Trial](https://releases.aspose.com/cells/java/) | [Temporary License](https://purchase.aspose.com/temporary-license/)

เริ่มต้นการเดินทางสู่การเชี่ยวชาญการปรับแต่ง slicer ใน Excel ด้วย Aspose.Cells สำหรับ Java และยกระดับการนำเสนอข้อมูลของคุณไปอีกขั้น!

**อัปเดตล่าสุด:** 2026-12-05  
**ทดสอบกับ:** Aspose.Cells 25.3 for Java  
**ผู้เขียน:** Aspose

## บทแนะนำที่เกี่ยวข้อง

- [บันทึกไฟล์ Excel Java & อัปเดต Slicers ด้วย Aspose.Cells สำหรับ Java](/cells/java/advanced-features/update-slicers-java-excel-aspose-cells/)
- [วิธีรีเฟรชสมุดงาน Excel ใน Java ด้วย Aspose Cells](/cells/java/calculation-engine/how-to-refresh-excel-workbooks-in-java-using-aspose-cells/)
- [วิธีใช้ Aspose.Cells สำหรับ Java – เพิ่มปุ่มใน Excel](/cells/java/automation-batch-processing/create-excel-workbook-button-aspose-cells-java/)


{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}