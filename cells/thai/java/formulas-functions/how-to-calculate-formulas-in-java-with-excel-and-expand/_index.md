---
category: general
date: 2027-01-01
description: เรียนรู้วิธีคำนวณสูตรใน Java โดยการสร้างเวิร์กบุ๊ก Excel ตั้งสูตรใน Excel
  และใช้ฟังก์ชัน EXPAND สำหรับอาเรย์แบบไดนามิก
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to calculate formulas
- set formula in excel
- add formula to cell
- how to use expand
- create excel workbook java
language: th
lastmod: 2027-01-01
og_description: วิธีคำนวณสูตรใน Java? คู่มือนี้จะแสดงวิธีสร้างเวิร์กบุ๊ก Excel, ตั้งสูตรใน
  Excel และใช้ฟังก์ชัน EXPAND สำหรับอาร์เรย์แบบไดนามิก
og_image_alt: Screenshot showing how to calculate formulas in Java with EXPAND
og_title: วิธีคำนวณสูตรใน Java ด้วย Excel และ EXPAND
schemas:
- author: Aspose
  dateModified: '2027-01-01'
  description: Learn how to calculate formulas in Java by creating an Excel workbook,
    setting a formula in Excel, and using the EXPAND function for dynamic arrays.
  headline: How to calculate formulas in Java with Excel and EXPAND
  type: TechArticle
- description: Learn how to calculate formulas in Java by creating an Excel workbook,
    setting a formula in Excel, and using the EXPAND function for dynamic arrays.
  name: How to calculate formulas in Java with Excel and EXPAND
  steps:
  - name: Expected output
    text: '``` Expanded values from A1:C5: 42 42 42 42 42 42 42 42 42 42 42 42 42
      42 42 ```'
  - name: Does `EXPAND` work on older Excel versions?
    text: '`EXPAND` is part of the dynamic‑array functions introduced in Office 365.
      If you open the generated file in Excel 2016 or earlier, the cell will display
      `#NAME?`. The calculation in Java still succeeds because Aspose.Cells implements
      the function internally.'
  - name: What if I need a different size?
    text: Change the second and third arguments of `EXPAND`. For example, `=EXPAND(B1,2,4)`
      creates a 2‑row by 4‑column block. The same Java code works; only the formula
      string changes.
  - name: Can I expand a range instead of a single cell?
    text: Yes. Use
  type: HowTo
tags:
- Java
- Excel
- Aspose.Cells
- Formulas
title: วิธีคำนวณสูตรใน Java ด้วย Excel และ EXPAND
url: /th/java/formulas-functions/how-to-calculate-formulas-in-java-with-excel-and-expand/
---

# วิธีคำนวณสูตรใน Java ด้วย Excel และ EXPAND

หากคุณต้องการ **how to calculate formulas** ใน Java คู่มือนี้จะให้โซลูชันที่สมบูรณ์และสามารถรันได้ คุณจะสร้าง Excel workbook, **set a formula in Excel**, และดูผลลัพธ์ของฟังก์ชัน `EXPAND` — ทั้งหมดโดยไม่ต้องออกจากโค้ด Java ของคุณ

การทำงานกับ Excel จาก Java เป็นความต้องการทั่วไปสำหรับการรายงาน, การตรวจสอบข้อมูล, หรือการสร้างสเปรดชีตอัตโนมัติ เมื่อจบบทเรียนนี้คุณจะสามารถ **add formula to cell** A1, ให้เอนจินประเมินค่า, และอ่านอาร์เรย์ที่ขยายออกมาได้

## Prerequisites

- Java 17 หรือใหม่กว่า (โค้ดสามารถคอมไพล์กับเวอร์ชันก่อนหน้าได้ แต่ Java 17 เป็น LTS ปัจจุบัน)
- Maven หรือ Gradle สำหรับการจัดการ dependencies
- สำเนาของไลบรารี Aspose.Cells for Java (รุ่นทดลองฟรีหรือเวอร์ชันที่มีลิขสิทธิ์)
- ความคุ้นเคยพื้นฐานกับไวยากรณ์ Java และสูตร Excel

> **Pro tip:** Aspose.Cells รองรับเอนจินการคำนวณของ Excel อย่างเต็มรูปแบบ รวมถึงฟังก์ชัน dynamic‑array `EXPAND` ที่แนะนำใน Excel 365 หากคุณต้องการรองรับเวอร์ชัน Excel เก่า ให้พิจารณาใช้ฟังก์ชันแบบดั้งเดิมแทน

## Step 1: Create an Excel workbook in Java  

สิ่งแรกที่คุณต้องทำเพื่อ **create excel workbook java** คือการสร้างอินสแตนซ์ของคลาส `Workbook` วัตถุนี้แทนไฟล์ .xlsx ทั้งไฟล์ในหน่วยความจำ

```java
import com.aspose.cells.*;

public class ExpandFormulaDemo {
    public static void main(String[] args) throws Exception {
        // Step 1: Create a new workbook
        Workbook workbook = new Workbook();

        // The workbook now contains a default worksheet (index 0)
        // Continue with the next steps...
```

การสร้าง workbook จะให้ “กระดานว่าง” ที่คุณสามารถ **set formula in excel** ให้กับเซลล์ได้โดยโปรแกรม

## Step 2: Access the first worksheet  

ตัวอย่างส่วนใหญ่ทำงานกับชีตแรก แต่คุณก็สามารถดึงชีตใดก็ได้โดยใช้ชื่อหรือดัชนี

```java
        // Step 2: Access the first worksheet (index 0)
        Worksheet worksheet = workbook.getWorksheets().get(0);
```

อ็อบเจกต์ `Worksheet` มีคอลเลกชัน `Cells` ซึ่งเป็นที่ที่คุณ **add formula to cell** อยู่

## Step 3: Populate source data (optional)  

`EXPAND` ต้องการค่าต้นทางเพื่อขยาย เราจะใส่ตัวเลขง่าย ๆ ที่ **B1**

```java
        // Optional: put a source value in B1
        worksheet.getCells().get("B1").putValue(42);
```

คุณยังสามารถเติมช่วงด้วยค่าหลายค่า; `EXPAND` จะคัดลอกค่าต้นทางตามมิติที่ร้องขอ

## Step 4: Set the EXPAND formula in a cell  

ตอนนี้เราจะ **set formula in excel** ที่เซลล์ A1 สูตรจะขยายค่าจาก B1 ไปเป็นอาร์เรย์ 5 แถว × 3 คอลัมน์

```java
        // Step 4: Set a formula that uses the EXPAND function
        // The formula expands the array from cell B1 to a 5‑row by 3‑column range
        worksheet.getCells().get("A1").setFormula("=EXPAND(B1,5,3)");
```

สตริง `=EXPAND(B1,5,3)` ปฏิบัติตามไวยากรณ์ของ Excel อย่างแม่นยำ ดังนั้น **how to use expand** จึงเป็นแค่การส่งอาร์กิวเมนต์ที่ถูกต้อง

## Step 5: Recalculate the workbook  

Excel ไม่ได้ประเมินสูตรโดยอัตโนมัติเมื่อทำงานกับไฟล์ในหน่วยความจำ คุณต้องเรียกเอนจินคำนวณอย่างชัดเจน

```java
        // Step 5: Recalculate the workbook so the formula is evaluated
        workbook.calculateFormula();
```

หลังจากเรียกนี้ ค่าของช่วงที่ขยายจะถูกเก็บไว้ในเซลล์ของ worksheet พร้อมอ่านคืนได้

## Step 6: Read the expanded results  

เพื่อยืนยันว่าสูตรถูกประเมินอย่างถูกต้อง ให้วนลูปผ่านช่วงเป้าหมายและพิมพ์ค่าทุกค่า

```java
        // Step 6: Read and display the expanded array (A1:C5)
        System.out.println("Expanded values from A1:C5:");
        for (int row = 0; row < 5; row++) {          // 5 rows
            for (int col = 0; col < 3; col++) {      // 3 columns
                Cell cell = worksheet.getCells().get(row, col);
                System.out.print(cell.getStringValue() + "\t");
            }
            System.out.println();
        }

        // Optional: save the workbook to verify in Excel
        workbook.save("ExpandDemo.xlsx");
    }
}
```

### Expected output

```
Expanded values from A1:C5:
42	42	42	
42	42	42	
42	42	42	
42	42	42	
42	42	42	
```

เซลล์ทั้งหมด 15 เซลล์ในบล็อก `A1:C5` มีค่าต้นทาง **42** ยืนยันว่าฟังก์ชัน `EXPAND` ทำงานตามที่คาดไว้

## Why each step matters

| Step | Reason |
|------|--------|
| **Create workbook** | ให้การแสดงผลในหน่วยความจำของไฟล์ .xlsx; หากไม่มีคุณไม่สามารถ **add formula to cell** ได้ |
| **Access worksheet** | ช่วยให้คุณเลือกชีตเฉพาะ; ชีตเริ่มต้นเพียงพอสำหรับการสาธิตส่วนใหญ่ |
| **Populate source data** | `EXPAND` ต้องการค่าต้นทาง; การใช้เซลล์เดียวทำให้ตัวอย่างมุ่งเน้นที่สูตรเอง |
| **Set formula** | นี่คือหัวใจของ **how to calculate formulas** ที่เกี่ยวข้องกับอาร์เรย์ไดนามิก |
| **Recalculate** | Aspose.Cells ไม่ทำการคำนวณอัตโนมัติ; การเรียก `calculateFormula()` ทำให้เอนจินประเมินทุกสูตรรวมถึง `EXPAND` |
| **Read results** | ตรวจสอบการคำนวณและแสดงวิธี **set formula in excel** แล้วดึงค่าที่คำนวณได้กลับมา |

## Common questions and edge cases

### Does `EXPAND` work on older Excel versions?

`EXPAND` เป็นส่วนหนึ่งของฟังก์ชัน dynamic‑array ที่แนะนำใน Office 365 หากคุณเปิดไฟล์ที่สร้างใน Excel 2016 หรือเก่ากว่า เซลล์จะแสดง `#NAME?` การคำนวณใน Java ยังคงสำเร็จเพราะ Aspose.Cells มีการทำงานของฟังก์ชันนี้ภายใน

### What if I need a different size?

เปลี่ยนอาร์กิวเมนต์ที่สองและสามของ `EXPAND` ตัวอย่างเช่น `=EXPAND(B1,2,4)` จะสร้างบล็อก 2 แถว × 4 คอลัมน์ โค้ด Java เดิมทำงานได้; เพียงเปลี่ยนสตริงสูตรเท่านั้น

### Can I expand a range instead of a single cell?

ใช่ ใช้

## What Should You Learn Next?

บทแนะนำต่อไปนี้ครอบคลุมหัวข้อที่เกี่ยวข้องอย่างใกล้ชิดและต่อยอดจากเทคนิคที่แสดงในคู่มือนี้ แต่ละแหล่งข้อมูลมีตัวอย่างโค้ดที่ทำงานครบถ้วนพร้อมคำอธิบายทีละขั้นตอนเพื่อช่วยคุณเชี่ยวชาญฟีเจอร์ API เพิ่มเติมและสำรวจวิธีการทำงานแบบอื่นในโปรเจกต์ของคุณ

- [Dynamic Array Formulas in Java: Create Excel Workbook and Calculate All Formulas](/cells/english/java/calculation-engine/dynamic-array-formulas-in-java-create-excel-workbook-and-cal/)
- [How to use expand function in Excel with Java and Aspose.Cells](/cells/english/java/formulas-functions/how-to-use-expand-function-in-excel-with-java-and-aspose-cel/)
- [How to Use WRAPCOLS in Java – Complete Guide to Excel Array Formulas](/cells/english/java/integration-interoperability/how-to-use-wrapcols-in-java-complete-guide-to-excel-array-fo/)