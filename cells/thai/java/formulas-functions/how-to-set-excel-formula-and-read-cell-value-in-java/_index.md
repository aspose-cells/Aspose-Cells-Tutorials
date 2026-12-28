---
category: general
date: 2026-12-28
description: ตั้งสูตร Excel ใน Java ด้วย Aspose.Cells, อ่านค่าของเซลล์ และพิมพ์ผลลัพธ์ของเซลล์
  Excel. เรียนรู้การเขียนสูตรอาเรย์และการขยายตัวอย่างอาเรย์ใน Excel.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- set excel formula
- read cell value
- print excel cell
- write array formula
- expand array excel
language: th
lastmod: 2026-12-28
og_description: ตั้งสูตร Excel ใน Java, อ่านค่าของเซลล์และพิมพ์ผลลัพธ์ของเซลล์ Excel.
  บทเรียนนี้แสดงวิธีเขียนสูตรอาเรย์และขยายอาเรย์ Excel ด้วย Aspose.Cells.
og_image_alt: Screenshot showing set Excel formula result in Java console
og_title: ตั้งสูตร Excel ใน Java – คู่มือเต็มสำหรับอ่านและพิมพ์เซลล์
schemas:
- author: Aspose
  dateModified: '2026-12-28'
  description: Set Excel formula in Java with Aspose.Cells, read cell value, and print
    Excel cell output. Learn to write array formula and expand array Excel examples.
  headline: How to set Excel formula and read cell value in Java
  type: TechArticle
- description: Set Excel formula in Java with Aspose.Cells, read cell value, and print
    Excel cell output. Learn to write array formula and expand array Excel examples.
  name: How to set Excel formula and read cell value in Java
  steps:
  - name: Create a workbook.
    text: Create a workbook.
  - name: '**Set Excel formula** (`EXPAND`) in a target cell.'
    text: '**Set Excel formula** (`EXPAND`) in a target cell.'
  - name: Recalculate the worksheet.
    text: Recalculate the worksheet.
  - name: '**Read cell value** and display it.'
    text: '**Read cell value** and display it.'
  type: HowTo
tags:
- Java
- Aspose.Cells
- Excel automation
title: วิธีตั้งสูตร Excel และอ่านค่าของเซลล์ใน Java
url: /th/java/formulas-functions/how-to-set-excel-formula-and-read-cell-value-in-java/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# วิธีตั้งสูตร Excel และอ่านค่ากเซลล์ใน Java

หากคุณต้องการ **set Excel formula** จากโค้ด Java คู่มือนี้จะแสดงให้คุณเห็นอย่างละเอียดว่าทำอย่างไรโดยใช้ Aspose.Cells คุณจะได้เรียนรู้วิธี **read cell value**, **print Excel cell** contents, และ **write array formula** ด้วยฟังก์ชัน `EXPAND` – วิธีทั่วไปในการ **expand array Excel** calculations.

ในส่วนต่อไปนี้เราจะครอบคลุมทุกขั้นตอน ตั้งแต่การสร้าง workbook จนถึงการแสดงผลลัพธ์สุดท้าย เพื่อให้คุณสามารถคัดลอก‑วางโปรแกรมที่ทำงานได้เต็มรูปแบบเข้าไปในโปรเจกต์ของคุณได้ทันที

## ข้อกำหนดเบื้องต้น

ก่อนเริ่มทำงาน โปรดตรวจสอบว่าคุณมี:

* Java 17 หรือใหม่กว่า (โค้ดนี้คอมไพล์ได้กับ JDK เวอร์ชันล่าสุดใดก็ได้)
* Aspose.Cells for Java 23.9 หรือใหม่กว่า – ดาวน์โหลดจาก [Aspose website](https://purchase.aspose.com/).
* สภาพแวดล้อมการพัฒนา เช่น IntelliJ IDEA, Eclipse หรือ VS Code.

ไม่จำเป็นต้องตั้งค่า Maven หรือ Gradle เพิ่มเติมสำหรับบทเรียนนี้; เราจะใช้การรันแบบ `classpath` อย่างง่าย

## ขั้นตอนที่ 1: สร้าง workbook และเข้าถึง worksheet แรก

สิ่งแรกที่คุณต้องทำคือ **set Excel formula** บน workbook ใหม่ การสร้าง workbook จะให้คุณมีผืนผ้าเปล่าสำหรับทดลองสูตรโดยไม่กระทบไฟล์ที่มีอยู่

```java
import com.aspose.cells.*;

public class SetExcelFormulaExample {
    public static void main(String[] args) throws Exception {
        // 1️⃣ Create a new workbook (in‑memory) and get the first worksheet
        Workbook workbook = new Workbook();                 // empty workbook
        Worksheet worksheet = workbook.getWorksheets().get(0);
        Cells cells = worksheet.getCells();
```

*ทำไมเรื่องนี้ถึงสำคัญ*: `Workbook` เป็นจุดเริ่มต้นสำหรับการทำงานทั้งหมดกับ Excel การทำงานกับ workbook ที่อยู่ในหน่วยความจำช่วยหลีกเลี่ยงภาระ I/O ขณะทดสอบสูตร

## ขั้นตอนที่ 2: เขียน array formula โดยใช้ฟังก์ชัน EXPAND

ตอนนี้เราจะ **write array formula** ที่ขยายอาร์เรย์คงที่ `{1,2,3}` ให้เป็นช่วง 5 แถว 1 คอลัมน์ ฟังก์ชัน `EXPAND` เป็นส่วนหนึ่งของเอนจิน dynamic‑array ของ Excel และเหมาะอย่างยิ่งสำหรับการสร้างข้อมูลโดยอัตโนมัติ

```java
        // 2️⃣ Set the formula that expands an array and place it in cell A1
        cells.get("A1").setFormula("=EXPAND({1,2,3},5,1)"); // write array formula
```

*คำอธิบาย*:
* `EXPAND(array, rows, columns)` บอก Excel ให้รับอาร์เรย์ที่ระบุและเติมกริดตามขนาดที่ต้องการ
* `{1,2,3}` คืออาร์เรย์ลิเทรัล; `5` แถวและ `1` คอลัมน์จะสร้างรายการแนวตั้ง: 1, 2, 3, 0, 0 (เซลล์ว่างจะแสดงเป็น 0 เมื่ออ่านเป็นสตริง)

## ขั้นตอนที่ 3: คำนวณ worksheet ใหม่เพื่อให้สูตรถูกประเมินผล

Aspose.Cells ไม่ได้ประเมินสูตรโดยอัตโนมัติหลังจากที่คุณตั้งค่า คุณต้องเรียกการคำนวณด้วยตนเอง

```java
        // 3️⃣ Force calculation so the EXPAND formula is evaluated
        cells.calculate();   // recalculate the worksheet
```

*ทำไม*: หากไม่ได้เรียกเมธอดนี้ เซลล์จะยังคงมีข้อความสูตรอยู่และการทำงาน **read cell value** ใด ๆ ต่อมาจะคืนค่าการแสดงสูตรที่ยังไม่ได้ประเมิน

## ขั้นตอนที่ 4: อ่านค่ากเซลล์และพิมพ์ Excel cell

สุดท้ายเราจะ **read cell value** จาก `A1` และ **print Excel cell** ผลลัพธ์ไปยังคอนโซล ซึ่งแสดงให้เห็นว่าสูตรถูกประเมินสำเร็จแล้ว

```java
        // 4️⃣ Retrieve the calculated value from A1 and print it
        String result = cells.get("A1").getStringValue(); // read cell value
        System.out.println("Result in A1: " + result);    // print excel cell
    }
}
```

เมื่อคุณรันโปรแกรม ควรเห็นผลลัพธ์ดังนี้:

```
Result in A1: 1
```

เพียงค่าแรกของอาร์เรย์ที่ขยายจะแสดงใน `A1`; แถวที่เหลือ (`A2`‑`A5`) จะเก็บค่าที่เหลือ คุณสามารถตรวจสอบได้โดยดึงค่า `A2`‑`A5` ด้วยวิธีเดียวกัน

## โค้ดต้นฉบับเต็ม (พร้อมคัดลอก)

```java
import com.aspose.cells.*;

public class SetExcelFormulaExample {
    public static void main(String[] args) throws Exception {
        // Step 1 – create workbook and worksheet
        Workbook workbook = new Workbook();
        Worksheet worksheet = workbook.getWorksheets().get(0);
        Cells cells = worksheet.getCells();

        // Step 2 – write array formula that expands {1,2,3} to 5 rows, 1 column
        cells.get("A1").setFormula("=EXPAND({1,2,3},5,1)");

        // Step 3 – calculate the worksheet so the formula takes effect
        cells.calculate();

        // Step 4 – read the evaluated value and print it
        String result = cells.get("A1").getStringValue(); // read cell value
        System.out.println("Result in A1: " + result);    // print excel cell
    }
}
```

### ผลลัพธ์ที่คาดหวัง

```
Result in A1: 1
```

หากคุณสืบค้น `A2` ถึง `A5` คุณจะได้รับค่า `2`, `3`, `0`, และ `0` ตามลำดับ

## ข้อผิดพลาดทั่วไปและเคล็ดลับปฏิบัติที่ดีที่สุด

| ปัญหา | ทำไมถึงเกิด | วิธีแก้ |
|-------|----------------|-----|
| **Formula not evaluated** | ลืมเรียก `cells.calculate()` ทำให้เซลล์ยังคงมีสูตรดิบอยู่ | เรียก `calculate()` เสมอหลังจากตั้งสูตร |
| **Incorrect array dimensions** | ระบุจำนวนแถวที่น้อยกว่าขนาดอาร์เรย์ต้นฉบับทำให้ข้อมูลถูกตัด | ตรวจสอบให้แน่ใจว่าอาร์กิวเมนต์ `rows` ≥ จำนวนสมาชิกในอาร์เรย์ต้นฉบับ |
| **Reading the wrong data type** | ใช้ `getDoubleValue()` กับเซลล์ที่มีข้อความเท่านั้นจะทำให้เกิดข้อยกเว้น | ใช้ `getStringValue()` สำหรับการอ่านทั่วไป หรือใช้ `getDoubleValue()` ก็ต่อเมื่อคุณแน่ใจว่าเซลล์มีผลลัพธ์เป็นตัวเลข |
| **Missing Aspose.Cells JAR** | โปรแกรมจะไม่คอมไพล์หากไลบรารีไม่ได้อยู่ใน classpath | เพิ่ม `aspose-cells-23.9.jar` ไปยัง build path ของโปรเจกต์หรือกำหนดเป็น dependency ของ Maven/Gradle |

## การขยายตัวอย่าง

คุณสามารถปรับใช้รูปแบบนี้กับสถานการณ์อื่น ๆ ได้อย่างง่ายดาย:

* **Write a multi‑cell array formula** – ตั้งสูตรบนเซลล์ซ้ายบนของช่วงแล้วให้ `EXPAND` เติมส่วนที่เหลือ
* **Read the entire expanded range** – วนลูป `cells.getRows().get(i).get("A"+i)` เพื่อเก็บค่าทั้งหมด
* **Export to an actual .xlsx file** – หลังจากคำนวณแล้วเรียก `workbook.save("output.xlsx");` เพื่อบันทึกผลลัพธ์

ส่วนขยายเหล่านี้ช่วยให้คุณสร้าง pipeline การทำงานอัตโนมัติของ Excel ที่ครบวงจรได้ ในขณะที่ขั้นตอนหลัก—**set Excel formula**, **read cell value**, **print Excel cell**—ยังคงเหมือนเดิม

## สรุป

คุณมีโซลูชันครบวงจรจากต้นจนจบสำหรับการ **set Excel formula** จาก Java, **write array formula** ด้วย `EXPAND`, **read cell value**, และ **print Excel cell** ด้วย Aspose.Cells ตัวอย่างนี้แสดงขั้นตอนสำคัญดังนี้:

1. สร้าง workbook.  
2. **Set Excel formula** (`EXPAND`) ในเซลล์เป้าหมาย.  
3. คำนวณ worksheet ใหม่.  
4. **Read cell value** และแสดงผล.

จากนี้คุณสามารถสำรวจฟังก์ชันขั้นสูง ชุดข้อมูลขนาดใหญ่ หรือผสานตรรกะนี้เข้ากับเว็บเซอร์วิส งานแบตช์ หรือเครื่องมือเดสก์ท็อปได้ต่อไป ขอให้เขียนโค้ดสนุก!

## สิ่งที่คุณควรเรียนต่อไป?

บทเรียนต่อไปนี้ครอบคลุมหัวข้อที่เกี่ยวข้องอย่างใกล้ชิดและต่อยอดจากเทคนิคในคู่มือนี้ แต่ละแหล่งรวมตัวอย่างโค้ดทำงานเต็มรูปแบบพร้อมคำอธิบายทีละขั้นตอน เพื่อช่วยให้คุณเชี่ยวชาญฟีเจอร์ API เพิ่มเติมและสำรวจแนวทางการทำงานอื่น ๆ ในโปรเจกต์ของคุณ

- [อ่านไฟล์ Excel ด้วย Java – เชี่ยวชาญการจัดการเซลล์ Workbook ด้วย Aspose.Cells](/cells/english/java/cell-operations/aspose-cells-java-workbook-cell-manipulation/)
- [จัดเรียงค่าที่ไม่ซ้ำใน Excel – คู่มือ Java ฉบับสมบูรณ์สำหรับตั้ง Array Formulas](/cells/english/java/formulas-functions/sort-unique-values-excel-complete-java-guide-to-set-array-fo/)
- [เชี่ยวชาญ Aspose.Cells Java: วิธีหยุดการคำนวณสูตรใน Excel](/cells/english/java/calculation-engine/master-aspose-cells-java-interrupt-formula-calculation-workbook/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}