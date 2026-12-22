---
date: 2026-12-22
description: เรียนรู้วิธีบันทึกแผนภูมิ Excel เป็นภาพและสร้างแผนภูมิวงกลม 3 มิติใน
  Java ด้วย Aspose.Cells. สร้างแผนภูมิแท่ง 3 มิติ, ส่งออกเป็น PNG/JPEG, และบันทึกเวิร์กบุ๊กเป็น
  XLSX.
images:
- /java/advanced-excel-charts/3d-charts/og-image.png
keywords:
- how to save excel chart as image
- export excel chart as image
- 3d pie chart java
- 3d bar chart java
- add 3d chart excel
lastmod: 2026-12-22
linktitle: สร้างแผนภูมิวงกลม 3 มิติใน Java
og_description: วิธีบันทึกแผนภูมิ Excel เป็นภาพโดยใช้ Aspose.Cells สำหรับ Java. เรียนรู้การสร้างแผนภูมิวงกลมและแท่ง
  3 มิติ, ส่งออกเป็น PNG หรือ JPEG, และบันทึกเวิร์กบุ๊กเป็น XLSX.
og_image_alt: Developer guide showing how to export a 3D chart as an image with Aspose.Cells
  for Java
og_title: วิธีบันทึกแผนภูมิ Excel เป็นภาพใน Java ด้วย Aspose.Cells
schemas:
- author: Aspose
  dateModified: '2026-12-22'
  description: Learn how to save Excel chart as image and create 3D pie charts in
    Java with Aspose.Cells. Generate 3D bar charts, add 3D charts to Excel, and save
    workbooks as XLSX.
  headline: How to save Excel chart as image and create 3D pie chart in Java
  type: TechArticle
- questions:
  - answer: Use `chart.getNSeries().add()` for each series range and ensure the chart
      type remains 3‑D (e.g., `ChartType.BAR_3_D` or `ChartType.PIE_3_D`).
    question: How can I add multiple data series to a 3D chart?
  - answer: Yes, you can save the chart as PNG, JPEG, or PDF by calling the appropriate
      `chart.toImage()` overload or `workbook.save()` with an image or PDF format,
      satisfying the **convert chart png** requirement.
    question: Can I export 3D charts created with Aspose.Cells for Java to other formats?
  - answer: Aspose.Cells focuses on static Excel charts. For interactive web‑based
      3‑D visualizations, consider coupling Excel data with JavaScript libraries such
      as Three.js.
    question: Is it possible to create interactive 3D charts with Aspose.Cells for
      Java?
  - answer: Absolutely. Load new data into the worksheet programmatically and refresh
      the chart range; the next time the workbook is opened, the chart reflects the
      updated values.
    question: Can I automate the process of updating data in my 3D charts?
  - answer: 'You can find comprehensive documentation and resources for Aspose.Cells
      for Java at the website: [Aspose.Cells for Java Documentation](https://reference.aspose.com/cells/java/).'
    question: Where can I find more resources and documentation for Aspose.Cells for
      Java?
  type: FAQPage
second_title: Aspose.Cells Java Excel Processing API
tags:
- how to save excel chart as image
- export excel chart as image
- 3d pie chart
- Aspose.Cells Java
- Excel chart automation
title: วิธีบันทึกแผนภูมิ Excel เป็นภาพและสร้างแผนภูมิวงกลม 3 มิติใน Java
url: /th/java/advanced-excel-charts/3d-charts/
weight: 13
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# วิธีบันทึกแผนภูมิ Excel เป็นภาพและสร้างแผนภูมิวงกลม 3 มิติใน Java

## บทนำสู่แผนภูมิ 3 มิติ

Aspose.Cells for Java เป็น Java API ที่มีประสิทธิภาพสำหรับทำงานกับไฟล์ Excel และทำให้การ **สร้างแผนภูมิวงกลม 3 มิติ** เป็นเรื่องง่าย รวมถึงการแสดงผลแผนภูมิแท่ง 3‑D แบบคลาสสิก ในบทแนะนำนี้คุณจะได้เห็นวิธี **ส่งออกแผนภูมิเป็นภาพ** อย่างชัดเจน การสร้างแผนภูมิแท่ง 3‑D ปรับวิธีเดียวกันสำหรับแผนภูมิวงกลม 3‑D ปรับแต่งลักษณะการแสดงผล และในที่สุด **เพิ่มไฟล์แผนภูมิ 3 มิติ Excel** ไปยังรายงานของคุณ ไม่ว่าคุณจะสร้างแดชบอร์ดการเงิน แผ่นงานประสิทธิภาพการขาย หรือการแสดงผลข้อมูลทางวิทยาศาสตร์ ขั้นตอนต่อไปนี้จะให้พื้นฐานที่มั่นคง สำหรับอ้างอิง API อย่างละเอียด โปรดดู [เอกสาร Aspose.Cells for Java](https://reference.aspose.com/cells/java/).

## คำตอบอย่างรวดเร็ว
- **ต้องการไลบรารีอะไร?** Aspose.Cells for Java (รุ่นล่าสุด)  
- **ฉันสามารถสร้างแผนภูมิแท่ง 3 มิติได้หรือไม่?** ใช่ – ใช้ `ChartType.BAR_3_D`  
- **ฉันต้องการใบอนุญาตหรือไม่?** ใบอนุญาตที่ถูกต้องจะลบข้อจำกัดการประเมิน  
- **เวอร์ชัน Excel ที่รองรับคืออะไร?** ทุกเวอร์ชันหลักตั้งแต่ 2003 ถึง 2023  
- **สามารถส่งออกแผนภูมิเป็นภาพได้หรือไม่?** ใช่ – เรียก `chart.toImage()` หลังจากสร้างแผนภูมิแล้ว  

## แผนภูมิ 3 มิติคืออะไร?
แผนภูมิ 3 มิติเพิ่มความลึกให้กับการแสดงผล 2 มิติแบบดั้งเดิม ช่วยให้ผู้ชมเข้าใจความสัมพันธ์หลายมิตได้อย่างเป็นธรรมชาติมากขึ้น พวกมันมีประโยชน์เป็นพิเศษเมื่อคุณต้องการเปรียบเทียบหลายหมวดหมู่เคียงข้างกันพร้อมกับคงลำดับชั้นการแสดงผลที่ชัดเจน โดยการเพิ่มมิติที่สาม แผนภูมิเหล่านี้สามารถเน้นความแตกต่างในระดับที่อาจไม่ชัดเจนในรูปแบบแบน ทำให้ข้อมูลที่ซับซ้อนง่ายต่อการตีความสำหรับผู้มีส่วนได้ส่วนเสียทางธุรกิจ

## ทำไมต้องใช้ Aspose.Cells for Java เพื่อสร้างแผนภูมิแท่ง 3 มิติ?
Aspose.Cells for Java มีแผนภูมิในตัวมากกว่า 150 ประเภทและรองรับฟังก์ชัน Excel มากกว่า 100 รายการ ให้คุณมีเอนจินที่ครบถ้วนทำงานได้กับทุกเวอร์ชันของ Excel ตั้งแต่ 2003 ถึง 2023 โดยไม่ต้องใช้ Microsoft Office ซึ่งหมายความว่าคุณสามารถ **สร้างแผนภูมิแท่ง 3 มิติ** อย่างเป็นโปรแกรมด้วยผลลัพธ์ที่คาดการณ์ได้และใช้ทรัพยากรน้อย

## การตั้งค่า Aspose.Cells for Java

### ดาวน์โหลดและติดตั้ง
คุณสามารถดาวน์โหลดไลบรารี Aspose.Cells for Java จากเว็บไซต์อย่างเป็นทางการ ทำตามคำแนะนำ Maven/Gradle ที่ให้ไว้ หรือเพิ่มไฟล์ JAR ลงใน classpath ของโครงการของคุณโดยตรง

### การเริ่มต้นใบอนุญาต
คลาส `License` ใช้เพื่อกำหนดใบอนุญาต Aspose.Cells ของคุณและเปิดใช้งานฟังก์ชันเต็มรูปแบบ  

## วิธีบันทึกแผนภูมิ Excel เป็นภาพ?
`Chart.toImage()` แสดงผลแผนภูมิเป็นไฟล์ภาพ  
โหลด workbook ของคุณ สร้างแผนภูมิ แล้วเรียกเมธอด `toImage` – การเรียกครั้งเดียวนี้จะเขียนการแสดงผลของแผนภูมิเป็นไฟล์ PNG, JPEG หรือ BMP ลงบนดิสก์ ภาพที่ส่งออกจะคงมุมมอง 3‑D สีและคำอธิบายที่คุณเห็นใน Excel ทำให้พร้อมสำหรับฝังในรายงาน หน้าเว็บ หรือสรุปอีเมล

## การสร้างแผนภูมิ 3 มิติพื้นฐาน

### การนำเข้าไลบรารีที่จำเป็น
ขั้นแรก นำคลาสที่จำเป็นเข้ามาในสโคป:  

### การเริ่มต้น Workbook
`Workbook` แสดงถึงไฟล์ Excel ในหน่วยความจำ  
สร้าง workbook ใหม่ที่จะเป็นโฮสต์ของแผนภูมิ:  

### การเพิ่มข้อมูลลงในแผนภูมิ
เติมข้อมูลตัวอย่างลงในแผ่นงานที่แผนภูมิจะอ้างอิง:  

## วิธีสร้างแผนภูมิแท่ง 3 มิติใน Java
`ChartType.BAR_3_D` ระบุแผนภูมิแท่งสามมิติ  
เพื่อสร้างแผนภูมิแท่ง 3 มิติ คุณเพิ่มอ็อบเจ็กต์แผนภูมิลงในแผ่นงาน ตั้งประเภทเป็น `ChartType.BAR_3_D` แล้วผูกชุดข้อมูลกับเซลล์ที่มีค่าของคุณ หลังจากกำหนดลักษณะการแสดงผลของแผนภูมิแล้ว คุณสามารถเรนเดอร์หรือส่งออกตามต้องการ  

## การบันทึกแผนภูมิลงไฟล์
สุดท้าย เขียน workbook (ซึ่งตอนนี้มีแผนภูมิ 3‑D) ลงดิสก์ ซึ่งยัง **บันทึก workbook xlsx** ในรูปแบบ Excel มาตรฐาน:  

## วิธีสร้างแผนภูมิวงกลม 3 มิติด้วย Aspose.Cells for Java
หากคุณต้องการการแสดงผลแบบวงกลม ขั้นตอนการทำงานจะเกือบเหมือนกัน—เพียงแค่ค่า enum `ChartType` เปลี่ยนไป แทนที่ `ChartType.BAR_3_D` ด้วย `ChartType.PIE_3_D` เมื่อติดตั้งแผนภูมิ และชี้ชุดข้อมูลไปยังช่วงข้อมูลเดียวกัน หลังจากสร้างแผนภูมิแล้ว คุณสามารถตั้งชื่อเรื่องที่อธิบายได้ ปรับสีของชิ้นส่วน และส่งออกผลลัพธ์เป็นภาพ วิธีนี้ทำให้คุณใช้โค้ดเตรียมข้อมูลเดียวกันซ้ำได้ในขณะที่ให้มุมมองภาพที่แตกต่าง  

## วิธีส่งออกแผนภูมิเป็นภาพใน Java
`ImageFormat.getPng()` คืนค่ารูปแบบภาพ PNG สำหรับการส่งออก  
เมธอด `toImage` ของอ็อบเจ็กต์ `Chart` บันทึกแผนภูมิเป็นไฟล์ภาพ คุณสามารถส่งออกแผนภูมิ 3 มิติใด ๆ เป็นภาพเรสเตอร์ด้วยการเรียกครั้งเดียว: `chart.toImage("myChart.png", ImageFormat.getPng())`. เมธอดนี้แสดงผลแผนภูมิเช่นเดียวกับที่ปรากฏใน Excel คงความลึก 3‑D สีและคำอธิบาย และเขียนผลลัพธ์ไปยังเส้นทางไฟล์ที่ระบุ ใช้ PNG สำหรับคุณภาพไม่มีการสูญเสียหรือ JPEG สำหรับขนาดไฟล์ที่เล็กลงเมื่อฝังภาพในรายงานเว็บ  

## ประเภทต่าง ๆ ของแผนภูมิ 3 มิติ
Aspose.Cells for Java รองรับหลายรูปแบบของแผนภูมิ 3 มิติที่คุณสามารถ **เพิ่มไฟล์แผนภูมิ 3 มิติ Excel** ได้:
- **แผนภูมิแท่ง** – เหมาะสำหรับเปรียบเทียบหมวดหมู่.  
- **แผนภูมิวงกลม** – แสดงส่วนแบ่งสัดส่วน (รวมถึงวงกลม 3 มิติ).  
- **แผนภูมิเส้น** – แสดงแนวโน้มตามเวลา.  
- **แผนภูมิพื้นที่** – เน้นขนาดของการเปลี่ยนแปลง.  

คุณสามารถสลับค่า enum `ChartType` ไปยังใด ๆ ข้างต้นโดยคงรูปแบบการสร้างเดียวกัน  

## การปรับแต่งแผนภูมิขั้นสูง

### การเพิ่มหัวเรื่องและป้ายกำกับ
ให้บริบทกับแผนภูมิของคุณโดยตั้งชื่อเรื่องที่อธิบายและป้ายแกน  

### การปรับสีและสไตล์
ใช้เมธอด `chart.getSeries().get(i).getArea().setForegroundColor(Color.getRGB(...))` เพื่อให้ตรงกับแบรนด์ขององค์กร  

### การทำงานกับแกนของแผนภูมิ
ปรับแต่งสเกลของแกน ช่วงเวลา และเครื่องหมายติกเพื่อเพิ่มความอ่านง่าย  

### การเพิ่มคำอธิบาย (Legend)
เปิดใช้งานคำอธิบายด้วย `chart.getLegend().setVisible(true)` เพื่อให้ผู้ชมสามารถระบุชุดข้อมูลแต่ละชุดได้  

### การส่งออกแผนภูมิเป็นภาพ
เมื่อคุณต้องการภาพคงที่สำหรับรายงานเว็บ ให้เรียก `chart.toImage("chart.png", ImageFormat.getPng())`. วิธีนี้ตอบสนองการใช้ **convert chart png** โดยไม่ต้องออกจาก workbook  

## การบูรณาการข้อมูล
Aspose.Cells for Java สามารถดึงข้อมูลจากฐานข้อมูล ไฟล์ CSV หรือ API สด เพียงเติมเซลล์ในแผ่นงานด้วยข้อมูลที่ดึงมา ก่อนเชื่อมช่วงข้อมูลกับแผนภูมิ วิธีนี้ทำให้กระบวนการ **add 3d chart excel** ของคุณเป็นแบบไดนามิกและอัปเดตอยู่เสมอ  

## คำถามที่พบบ่อย

**Q: ฉันจะเพิ่มชุดข้อมูลหลายชุดให้กับแผนภูมิ 3 มิติได้อย่างไร?**  
A: ใช้ `chart.getNSeries().add()` สำหรับแต่ละช่วงชุดข้อมูลและตรวจสอบให้ประเภทแผนภูมียังคงเป็น 3‑D (เช่น `ChartType.BAR_3_D` หรือ `ChartType.PIE_3_D`).  

**Q: ฉันสามารถส่งออกแผนภูมิ 3 มิติที่สร้างด้วย Aspose.Cells for Java ไปยังรูปแบบอื่นได้หรือไม่?**  
A: ใช่ คุณสามารถบันทึกแผนภูมิเป็น PNG, JPEG หรือ PDF โดยเรียกโอเวอร์โหลด `chart.toImage()` ที่เหมาะสมหรือ `workbook.save()` ด้วยรูปแบบภาพหรือ PDF ซึ่งตอบสนองความต้องการ **convert chart png**.  

**Q: สามารถสร้างแผนภูมิ 3 มิติแบบโต้ตอบได้ด้วย Aspose.Cells for Java หรือไม่?**  
A: Aspose.Cells มุ่งเน้นที่แผนภูมิ Excel แบบคงที่ สำหรับการแสดงผล 3‑D แบบโต้ตอบบนเว็บ ให้พิจารณาเชื่อมข้อมูล Excel กับไลบรารี JavaScript เช่น Three.js  

**Q: ฉันสามารถทำกระบวนการอัปเดตข้อมูลในแผนภูมิ 3 มิติของฉันโดยอัตโนมัติได้หรือไม่?**  
A: แน่นอน โหลดข้อมูลใหม่เข้าสู่แผ่นงานโดยโปรแกรมและรีเฟรชช่วงของแผนภูมิ; ครั้งต่อไปที่เปิด workbook แผนภูมิจะแสดงค่าที่อัปเดตแล้ว  

**Q: ฉันจะหาแหล่งข้อมูลและเอกสารเพิ่มเติมสำหรับ Aspose.Cells for Java ได้จากที่ไหน?**  
A: คุณสามารถพบเอกสารและแหล่งข้อมูลที่ครอบคลุมสำหรับ Aspose.Cells for Java ได้ที่เว็บไซต์: [เอกสาร Aspose.Cells for Java](https://reference.aspose.com/cells/java/).  

**Q: ฉันจะควบคุมความละเอียดของภาพเมื่อส่งออกแผนภูมิได้อย่างไร?**  
A: ตั้งค่าคุณสมบัติ `setResolution` ของอ็อบเจ็กต์ `ImageOrPrintOptions` ก่อนเรียก `chart.toImage()` ค่าดีพีไอสูงจะให้ภาพคมชัดมากขึ้น ซึ่งเหมาะสำหรับรายงานที่พร้อมพิมพ์  

**Q: ฉันสามารถส่งออกแผนภูมิโดยตรงเป็นไฟล์ PDF ได้หรือไม่?**  
A: ใช่ ใช้ `chart.toImage("chart.pdf", ImageFormat.getPdf())` หรือบันทึก workbook ทั้งหมดเป็น PDF ด้วย `workbook.save("output.pdf", SaveFormat.Pdf)`; แผนภูมิจะถูกฝังใน PDF  

**อัปเดตล่าสุด:** 2026-12-22  
**ทดสอบด้วย:** Aspose.Cells for Java 24.12 (latest)  
**ผู้เขียน:** Aspose

## บทแนะนำที่เกี่ยวข้อง

- [สร้างแผนภูมิวงกลมใน Excel ด้วย Aspose.Cells for Java: คู่มือฉบับสมบูรณ์](/cells/java/charts-graphs/master-pie-chart-creation-excel-aspose-cells-java/)
- [aspose cells java – สร้างแผนภูมิ Excel พร้อมคำอธิบาย](/cells/java/advanced-excel-charts/chart-annotations/)
- [เพิ่มป้ายข้อมูลในแผนภูมิ Excel ด้วย Aspose.Cells Java](/cells/java/advanced-excel-charts/chart-interactivity/)








```java
// Initialize Aspose.Cells license
License license = new License();
license.setLicense("path_to_license_file.xml");
```

```java
import com.aspose.cells.*;
```

```java
Workbook workbook = new Workbook();
```

```java
Worksheet worksheet = workbook.getWorksheets().get(0);

// Adding data to cells
worksheet.getCells().get("A1").putValue("Category");
worksheet.getCells().get("A2").putValue("A");
worksheet.getCells().get("A3").putValue("B");
worksheet.getCells().get("A4").putValue("C");

worksheet.getCells().get("B1").putValue("Value");
worksheet.getCells().get("B2").putValue(10);
worksheet.getCells().get("B3").putValue(20);
worksheet.getCells().get("B4").putValue(30);
```

```java
int chartIndex = worksheet.getCharts().add(ChartType.BAR_3_D, 5, 0, 15, 5);
Chart chart = worksheet.getCharts().get(chartIndex);

// Setting the data range for the chart
chart.getNSeries().add("A2:B4", true);

// Customizing chart attributes
chart.getChartArea().getBorder().setVisible(false);
chart.getChartTitle().setText("3D Bar Chart");
```

```java
workbook.save("3D_Chart.xlsx");
```

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}