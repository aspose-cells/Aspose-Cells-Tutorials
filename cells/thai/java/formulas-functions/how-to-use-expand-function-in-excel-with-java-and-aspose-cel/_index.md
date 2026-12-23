---
category: general
date: 2026-12-20
description: Use expand function in Excel with Java to build dynamic array formulas—step‑by‑step
  guide for Excel automation.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- use expand function in excel
- Aspose.Cells Java
- Excel dynamic array
- Java Excel automation
- EXPAND formula example
- calculate formulas programmatically
language: th
lastmod: 2026-12-20
og_description: ใช้ฟังก์ชัน expand ใน Excel กับ Java เพื่อสร้างอาร์เรย์แบบไดนามิก
  เรียนรู้กระบวนการทำงานทั้งหมด ตั้งแต่การสร้างเวิร์กบุ๊กจนถึงการประเมินสูตร
og_image_alt: Screenshot of Java code creating an Excel workbook that uses the EXPAND
  function
og_title: Use expand function in Excel with Java – complete programming guide
schemas:
- author: Aspose
  dateModified: '2026-12-20'
  description: Use expand function in Excel with Java to build dynamic array formulas—step‑by‑step
    guide for Excel automation.
  headline: How to use expand function in Excel with Java and Aspose.Cells
  type: TechArticle
tags:
- Excel
- Java
- Aspose.Cells
title: วิธีใช้ฟังก์ชัน expand ใน Excel ด้วย Java และ Aspose.Cells
url: /th/java/formulas-functions/how-to-use-expand-function-in-excel-with-java-and-aspose-cel/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# วิธีใช้ฟังก์ชัน expand ใน Excel ด้วย Java และ Aspose.Cells

หากคุณต้องการ **ใช้ฟังก์ชัน expand ใน Excel** ขณะสร้างสเปรดชีตจาก Java คู่มือนี้จะแสดงขั้นตอนที่ชัดเจนให้คุณ คุณจะได้เห็นวิธีสร้าง workbook, แทรกสูตร `EXPAND` แบบอาร์เรย์ไดนามิก, บังคับการคำนวณ, และอ่านผลลัพธ์—ทั้งหมดด้วย Aspose.Cells for Java.

บทแนะนำนี้ครอบคลุมทุกอย่างที่จำเป็นสำหรับการทำอัตโนมัติสูตร Excel เพื่อให้คุณสามารถฝังอาร์เรย์ไดนามิกในรายงาน, แดชบอร์ด หรือกระบวนการประมวลผลข้อมูลโดยไม่ต้องทำด้วยตนเอง.

## ข้อกำหนดเบื้องต้น

* Java 17 หรือใหม่กว่า ที่ติดตั้งไว้
* Maven หรือ Gradle เพื่อจัดการ dependencies
* ใบอนุญาต Aspose.Cells for Java ที่ถูกต้อง (หรือเวอร์ชันทดลองสำหรับการทดสอบ)
* ความคุ้นเคยพื้นฐานกับไวยากรณ์ Java และสูตร Excel

ส่วนต่อไปนี้สมมติว่าคุณใช้โครงการ Maven มาตรฐาน

## ขั้นตอนที่ 1: เพิ่ม Aspose.Cells ไปยังโครงการของคุณ

เพิ่ม dependency ของ Aspose.Cells ลงในไฟล์ `pom.xml` ของคุณ (หรือรายการที่เทียบเท่าใน Gradle) ไลบรารีนี้ให้คลาส `Workbook` และ `Worksheet` ที่จะใช้ในภายหลัง.

```xml
<!-- pom.xml -->
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-cells</artifactId>
    <version>24.9</version> <!-- Use the latest stable version -->
</dependency>
```

> **เคล็ดลับ:** ควรอัปเดตไลบรารีให้เป็นเวอร์ชันล่าสุด; เวอร์ชันใหม่เพิ่มการสนับสนุนฟังก์ชัน Excel ล่าสุด รวมถึง `EXPAND`.

## ขั้นตอนที่ 2: สร้าง workbook ใหม่และเลือก worksheet แรก

บรรทัดแรกของโค้ดสร้าง workbook ว่าง Aspose.Cells จะเพิ่ม worksheet เริ่มต้นโดยอัตโนมัติ ซึ่งคุณสามารถดึงได้ด้วยดัชนี 0.

```java
import com.aspose.cells.*;

public class ExpandFunctionDemo {
    public static void main(String[] args) throws Exception {
        // Step 2: Create a new workbook and get the first worksheet
        Workbook workbook = new Workbook();               // creates an empty .xlsx file in memory
        Worksheet worksheet = workbook.getWorksheets().get(0);
```

การสร้าง workbook ในหน่วยความจำหมายความว่าคุณจะไม่ต้องเข้าถึงระบบไฟล์จนกว่าจะบันทึกอย่างชัดเจน ซึ่งช่วยเร่งการทดสอบหน่วยและการประมวลผลฝั่งเซิร์ฟเวอร์.

## ขั้นตอนที่ 3: เติมค่าลงในเซลล์ต้นทาง (B1) ที่ฟังก์ชัน EXPAND จะอ้างอิง

`EXPAND` ต้องการค่าต้นทาง ในตัวอย่างนี้ เราใส่เลข **42** ลงในเซลล์ **B1** คุณสามารถเปลี่ยนค่าดังกล่าวเป็นการอ้างอิงช่วงอื่น, สูตร, หรือชื่อช่วงได้

```java
        // Populate source cell B1 with a sample value
        worksheet.getCells().get("B1").putValue(42);
```

> **ทำไมเรื่องนี้สำคัญ:** ฟังก์ชัน `EXPAND` จะขยาย *ค่า* ของ B1 ไปเป็นอาร์เรย์ที่ใหญ่ขึ้น; หาก B1 มีสูตรที่คืนค่าช่วง, `EXPAND` จะกระจายช่วงนั้นต่อไป

## ขั้นตอนที่ 4: ตั้งสูตร EXPAND ใน A1

ตอนนี้ให้แทรกสูตรอาร์เรย์ไดนามิก `EXPAND` ไวยากรณ์ `=EXPAND(B1,5,3)` บอก Excel ให้สร้างอาร์เรย์ **5 แถวโดย 3 คอลัมน์** ที่ทำซ้ำค่าจาก B1.

```java
        // Step 4: Set a formula that expands the range of B1 to a 5‑row by 3‑column array
        worksheet.getCells().get("A1").setFormula("=EXPAND(B1,5,3)");
```

ฟังก์ชัน `EXPAND` เป็นส่วนหนึ่งของตระกูลอาร์เรย์ไดนามิกของ Excel ที่แนะนำใน Office 365. Aspose.Cells รุ่น 24.9+ จะทำการพาร์สและประเมินผลโดยไม่ต้องใช้ Excel ที่ทำงานอยู่.

## ขั้นตอนที่ 5: บังคับการคำนวณสูตรทั้งหมด

Aspose.Cells **ไม่** คำนวณสูตรโดยอัตโนมัติเมื่อคุณตั้งค่า คุณต้องเรียกใช้เอนจินการคำนวณอย่างชัดเจน.

```java
        // Step 5: Force calculation of all formulas in the workbook
        workbook.calculateFormula();
```

การเรียก `calculateFormula()` จะทำให้ผลลัพธ์ของ `EXPAND` ปรากฏในเซลล์ของ worksheet ทำให้สามารถเข้าถึงได้ผ่าน API.

## ขั้นตอนที่ 6: ดึงค่าของอาร์เรย์ที่ขยายแล้ว

หลังจากคำนวณแล้ว แต่ละเซลล์ในพื้นที่ที่ขยายจะมีค่าต้นทางที่ทำซ้ำ คุณสามารถอ่านเซลล์ใดก็ได้; ตัวอย่างนี้อ่านเซลล์มุมซ้ายบน **A1**.

```java
        // Step 6: Retrieve and display the result of the formula in A1
        String result = worksheet.getCells().get("A1").getStringValue();
        System.out.println("A1 = " + result); // Expected output: A1 = 42

        // Optionally, iterate over the whole 5x3 block to verify the expansion
        for (int row = 0; row < 5; row++) {
            for (int col = 0; col < 3; col++) {
                String cellRef = new CellArea(row, col).format(new Style()));
                // Simpler: use cell name conversion
                String address = CellsHelper.cellIndexToName(row, col);
                String value = worksheet.getCells().get(address).getStringValue();
                System.out.print(value + "\t");
            }
            System.out.println();
        }
    }
}
```

**ผลลัพธ์ที่คาดหวังในคอนโซล**

```
A1 = 42
42	42	42	
42	42	42	
42	42	42	
42	42	42	
42	42	42	
```

ลูปนี้พิมพ์เมทริกซ์ 5 × 3 ทั้งหมด ยืนยันว่า `EXPAND` ทำซ้ำค่าต้นทางตามมิติที่ร้องขอ.

## ขั้นตอนที่ 7: บันทึก workbook (ไม่บังคับ)

หากคุณต้องการตรวจสอบไฟล์ใน Excel ให้บันทึกลงดิสก์ ไฟล์ที่บันทึกจะแสดงอาร์เรย์ที่ขยายเดียวกันเมื่อเปิดใน Excel เวอร์ชันล่าสุด.

```java
        // Save the workbook for manual inspection
        workbook.save("ExpandFunctionDemo.xlsx");
    }
}
```

การบันทึกเป็นทางเลือกสำหรับ pipeline อัตโนมัติ; workbook ในหน่วยความจำเพียงพอสำหรับการประมวลผลต่อ (เช่น สตรีมไปยังเว็บไคลเอนต์).

## รูปแบบทั่วไปและกรณีขอบ

| สถานการณ์ | วิธีปรับโค้ด |
|----------|-----------------------|
| **เซลล์ต้นทางเป็นช่วง** | ตั้งค่า `B1` เป็นสูตรเช่น `=A10:C12` และใช้การเรียก `EXPAND` เดิม; อาร์เรย์ที่ได้จะมีขนาดเท่ากับช่วงต้นทางก่อนการขยาย. |
| **จำนวนแถวหรือคอลัมน์แบบไดนามิก** | แทนที่ตัวเลขที่กำหนดไว้ล่วงหน้าด้วยการอ้างอิงเซลล์ เช่น `=EXPAND(B1, D1, E1)`, ที่ `D1` และ `E1` มีค่ามิติที่ต้องการ. |
| **ใช้ชื่อช่วง** | กำหนดชื่อช่วงใน workbook (`workbook.getNames().add("Source", "Sheet1!B1")`) แล้วอ้างอิงในสูตร: `=EXPAND(Source,5,3)`. |
| **อาร์เรย์ขนาดใหญ่** | สำหรับอาร์เรย์ที่มีมากกว่า 10 000 เซลล์ ให้เพิ่มงบประมาณหน่วยความจำของเอนจินการคำนวณ: `workbook.getSettings().setMemorySetting(MemorySetting.MEMORY_PREFERENCE);`. |
| **ข้อผิดพลาดของสูตร** | หลังจาก `calculateFormula()` ให้ตรวจสอบ `worksheet.getCells().get("A1").getErrorValue()` เพื่อค้นหาข้อผิดพลาด `#VALUE!` หรือ `#SPILL!` ที่อาจเกิดจากพื้นที่ไม่พอ. |

## เคล็ดลับสำหรับการทำอัตโนมัติ Excel ด้วย Java อย่างเชื่อถือได้

* **ตรวจสอบเวอร์ชัน Excel** – `EXPAND` ทำงานเฉพาะใน Excel 365/2021 หรือใหม่กว่า หากผู้ใช้เป้าหมายอาจใช้เวอร์ชันเก่า ให้พิจารณาใช้การสร้างอาร์เรย์ด้วยตนเอง.
* **ลงทะเบียนลิขสิทธิ์ตั้งแต่ต้น** – ใช้ลิขสิทธิ์ Aspose.Cells ก่อนสร้าง workbook (`License lic = new License(); lic.setLicense("Aspose.Total.Java.lic");`) เพื่อหลีกเลี่ยงลายน้ำการประเมินผล.
* **ความปลอดภัยของเธรด** – แต่ละอินสแตนซ์ `Workbook` จำกัดอยู่ในเธรดเดียว ใช้อินสแตนซ์ซ้ำได้เฉพาะในเธรดนั้นเพื่อหลีกเลี่ยงสภาวะแข่งขัน.
* **ประสิทธิภาพ** – เมื่อประมวลผลหลาย workbook ให้ใช้ `CalculationEngine` ตัวเดียวซ้ำ (`workbook.getSettings().setCalculateFormulaEngine(CalculationEngineType.JAVA);`) เพื่อลดภาระ.

## สรุป

ตอนนี้คุณรู้วิธี **ใช้ฟังก์ชัน expand ใน Excel** จาก Java ด้วย Aspose.Cells แล้ว บทแนะนำได้พาคุณผ่านการสร้าง workbook, แทรกสูตรอาร์เรย์ไดนามิก `EXPAND`, บังคับการคำนวณ, และอ่านค่าที่ขยายออกมา ด้วยการทำตามขั้นตอนเหล่านี้คุณสามารถฝังสูตร Excel ที่ทรงพลังลงในกระบวนการรายงานหรือการประมวลผลข้อมูลใด ๆ ที่ใช้ Java ได้

ต่อไปสำรวจหัวข้อที่เกี่ยวข้อง เช่น เทคนิค **อาร์เรย์ไดนามิกของ Excel** (`SEQUENCE`, `FILTER`, `SORT`) และรูปแบบ **การทำอัตโนมัติ Excel ด้วย Java** ที่ลึกขึ้น เช่น การสตรีมข้อมูลชุดใหญ่หรือการรวมกับ Apache POI สำหรับรูปแบบเก่า ทดลองกับช่วงต้นทางที่ต่างกัน, มิติที่เป็นตัวแปร, และการจัดการข้อผิดพลาดเพื่อเชี่ยวชาญการทำอัตโนมัติสูตร Excel ด้วย Java.

## สิ่งที่คุณควรเรียนต่อไป?

บทแนะนำต่อไปนี้ครอบคลุมหัวข้อที่เกี่ยวข้องอย่างใกล้ชิดซึ่งต่อยอดจากเทคนิคที่แสดงในคู่มือนี้ แต่ละแหล่งข้อมูลมีตัวอย่างโค้ดทำงานครบถ้วนพร้อมคำอธิบายทีละขั้นตอน เพื่อช่วยให้คุณเชี่ยวชาญคุณลักษณะ API เพิ่มเติมและสำรวจแนวทางการนำไปใช้แบบอื่นในโครงการของคุณ.

- [ขยายอาร์เรย์ใน Excel ด้วย Java – คู่มือขั้นตอนโดยละเอียด](/cells/english/java/spreadsheet-automation/expand-array-in-excel-with-java-step-by-step-guide/)
- [สูตรอาร์เรย์ไดนามิกใน Java: สร้าง Excel Workbook และคำนวณสูตรทั้งหมด](/cells/english/java/calculation-engine/dynamic-array-formulas-in-java-create-excel-workbook-and-cal/)
- [วิธีใช้ SEQUENCE ใน Java Excel Workbook – คู่มือขั้นตอนโดยละเอียด](/cells/english/java/formulas-functions/how-to-use-sequence-in-java-excel-workbook-step-by-step-guid/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}