---
category: general
date: 2026-12-28
description: تعلم كيفية تصدير Excel إلى PowerPoint، تحويل Excel إلى PPTX، تعيين منطقة
  الطباعة، وإنشاء PowerPoint من Excel باستخدام مثال Java جاهز للتنفيذ.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to export excel
- convert excel to pptx
- set print area
- create powerpoint from excel
- convert xlsx to pptx
language: ar
lastmod: 2026-12-28
og_description: كيفية تصدير Excel إلى PowerPoint باستخدام Java. يوضح لك هذا الدليل
  كيفية تحويل Excel إلى PPTX، وتحديد منطقة الطباعة، وإنشاء عرض PowerPoint من Excel
  في دقائق.
og_image_alt: Java code converting an Excel worksheet to a PowerPoint presentation
og_title: كيفية تصدير Excel إلى PowerPoint – دليل Java الكامل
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
title: كيفية تصدير إكسل إلى باوربوينت – دليل جافا كامل
url: /ar/java/excel-import-export/how-to-export-excel-to-powerpoint-a-complete-java-guide/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# كيفية تصدير Excel إلى PowerPoint – دليل Java كامل

إذا كنت بحاجة إلى **كيفية تصدير بيانات Excel** إلى عرض تقديمي PowerPoint، فإن هذا الدرس يقدم لك حلًا جاهزًا للتنفيذ. ستتعرف على كيفية *تحويل Excel إلى PPTX*، وتحديد *منطقة الطباعة*، و*إنشاء PowerPoint من Excel* باستخدام مكتبة Aspose.Cells for Java.

تصدير أوراق عمل Excel إلى شرائح PowerPoint هو طلب شائع عندما تريد دمج بيانات حية في مجموعة شرائح، أو أتمتة التقارير، أو مشاركة التحليل مع أصحاب المصلحة غير التقنيين. بنهاية هذا الدليل ستتمكن من **تحويل xlsx إلى pptx** باستدعاء طريقة واحدة فقط والتحكم بدقة في الخلايا التي تظهر على كل شريحة.

## المتطلبات المسبقة

قبل أن تبدأ، تأكد من وجود ما يلي:

* مجموعة تطوير جافا (JDK) 8 أو أحدث.
* Maven أو Gradle لإدارة التبعيات.
* ترخيص Aspose.Cells for Java (ترخيص مؤقت مجاني يكفي للتقييم).
* فهم أساسي لمعالجة الاستثناءات في Java.

## ما يغطيه الدرس

* تحميل مصنف Excel من القرص.  
* تمكين تصدير مربعات النص القابلة للتحرير بحيث يبقى نص الخلايا قابلاً للتحرير في PowerPoint الناتج.  
* تعيين **منطقة الطباعة** لورقة العمل المصدر (مثال: `A1:D20`).  
* حفظ المصنف كملف **PPTX**، أي **إنشاء PowerPoint من Excel**.  

كل خطوة تتضمن كودًا كاملاً، وتوضيحات **لِمَ** هي مهمة، ونصائح لتجنب الأخطاء الشائعة.

## الخطوة 1: إضافة Aspose.Cells إلى مشروعك

أولاً، أضف تبعية Aspose.Cells. إذا كنت تستخدم Maven، أضف ما يلي إلى ملف `pom.xml` الخاص بك:

```xml
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-cells</artifactId>
    <version>24.9</version> <!-- Use the latest version available -->
</dependency>
```

لـ Gradle، أضف:

```gradle
implementation 'com.aspose:aspose-cells:24.9'
```

> **نصيحة احترافية:** استخدم دائمًا أحدث نسخة مستقرة للاستفادة من إصلاحات الأخطاء والميزات الجديدة في التصدير.

## الخطوة 2: تحميل المصنف وتمكين مربعات النص القابلة للتحرير

تحميل المصنف سهل. تمثل فئة `Workbook` الملف Excel بالكامل. تمكين **تصدير مربعات النص القابلة للتحرير** يضمن أن النص داخل الخلايا يتحول إلى أشكال قابلة للتحرير في PowerPoint، وهو ما يُطلب غالبًا للتحرير اللاحق.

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

**لماذا هذا مهم:**  
إذا تخطيت `setExportEditableTextBoxes(true)`، سيُحول النص إلى صورة، مما يجعل تحريره مباشرة في PowerPoint مستحيلًا. هذا الخيار يحافظ على تنسيق الخلايا الأصلي كأشكال PowerPoint قابلة للتحرير.

## الخطوة 3: تحديد منطقة الطباعة لورقة العمل

تحدد **منطقة الطباعة** الخلايا التي تُرسم على كل شريحة. تعيينها صراحةً يمنع الصفحات الفارغة ويقلل حجم الملف.

```java
            // Step 3: Set the print area for the first worksheet (e.g., cells A1 to D20)
            Worksheet sheet = workbook.getWorksheets().get(0);
            sheet.getPageSetup().setPrintArea("A1:D20");
```

**لماذا يجب عليك تعيين منطقة طباعة:**  
بدون تحديد منطقة طباعة، قد تقوم Aspose.Cells بتصدير الورقة بالكامل، بما في ذلك الصفوف والأعمدة غير المستخدمة، مما ينتج عنه شرائح فارغة أو ملفات PPTX كبيرة غير ضرورية. تخصيص النطاق إلى `A1:D20` (أو أي نطاق تحتاجه) يمنحك تحكمًا دقيقًا في محتوى الشرائح.

## الخطوة 4: حفظ المصنف كعرض تقديمي PowerPoint

أخيرًا، استدعِ `save` مع `SaveFormat.PPTX`. تقوم المكتبة تلقائيًا بإنشاء شريحة لكل صفحة قابلة للطباعة من ورقة العمل.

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

**النتيجة:**  
تشغيل البرنامج ينتج ملف `output.pptx` في الدليل المحدد. افتحه في Microsoft PowerPoint أو أي عارض متوافق، وسترى شريحة تحتوي على الخلايا `A1:D20` من ملف Excel الأصلي. تكون مربعات النص قابلة للتحرير، مطابقةً لمحتوى الخلايا الأصلي.

## مثال كامل قابل للتنفيذ

بجمع جميع الأجزاء معًا، إليك الفئة الكاملة التي يمكنك نسخها ولصقها في بيئة التطوير المتكاملة الخاصة بك:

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

### النتيجة المتوقعة

عند تشغيل البرنامج:

```
Excel has been successfully exported to PowerPoint.
```

وسيحتوي الملف `output.pptx` على شريحة واحدة تعرض النطاق `A1:D20` كمربعات نص قابلة للتحرير.

## الاختلافات الشائعة والحالات الخاصة

| الحالة | التعديل المقترح |
|-----------|----------------------|
| **عدة أوراق عمل** | قم بالتكرار عبر `workbook.getWorksheets()` واستدعِ `save` لكل منها، أو اجمعها في PPTX واحد باستخدام كائنات `Presentation`. |
| **توجيه الصفحة مختلف** | استخدم `sheet.getPageSetup().setOrientation(PageOrientationType.LANDSCAPE)` قبل تعيين منطقة الطباعة. |
| **نطاقات كبيرة** | زد حجم الشريحة عبر `exportOptions.setImageFormat(ImageFormat.PNG)` واضبط DPI باستخدام `exportOptions.setResolution(300)`. |
| **لا حاجة للنص القابل للتحرير** | احذف `setExportEditableTextBoxes(true)` للحصول على PPTX أسرع وأصغر مع محتوى مصور. |
| **قيود الترخيص** | أثناء التقييم، ضع ملف الترخيص المؤقت في جذر مشروعك واستدعِ `License license = new License(); license.setLicense("Aspose.Cells.lic");`. |

## نصائح لتجنب المشكلات

* **معالجة المسارات:** استخدم `Paths.get(...)` أو واجهة برمجة تطبيقات `File` في Java لبناء مسارات مستقلة عن النظام. كتابة `"YOUR_DIRECTORY"` صريحةً تعمل في الأمثلة لكنها قد تتعطل على أنظمة تشغيل مختلفة.  
* **استهلاك الذاكرة:** بالنسبة للمصنفات الكبيرة جدًا، فكر في تحويل ورقة واحدة في كل مرة وتفريغ كائن `Workbook` بعد كل تحويل (`workbook.dispose();`).  
* **مشكلات الخطوط:** تأكد من تثبيت الخطوط المستخدمة في Excel على الجهاز الذي يجري التحويل؛ وإلا قد يستبدل PowerPoint الخطوط تلقائيًا.

## الخلاصة

أنت الآن تعرف **كيفية تصدير Excel** إلى عرض تقديمي PowerPoint باستخدام Java، وكيفية **تحويل excel إلى pptx**، وكيفية **تعيين منطقة الطباعة**، وكيفية **إنشاء PowerPoint من Excel** في برنامج واحد مختصر. يمكن توسيع النمط نفسه لمعالجة دفعات متعددة من الملفات أو دمج التحويل في خدمة ويب.

### الخطوات التالية

* استكشف **تحويل xlsx إلى pptx** لعدة أوراق عمل عبر التكرار على أوراق العمل.  
* دمج PPTX المُنشأ مع شرائح موجودة باستخدام `XSLFSlideShow` من Apache POI.  
* أتمتة سير العمل في نقطة نهاية REST باستخدام Spring Boot للسماح للمستخدمين بتحميل ملف `.xlsx` والحصول على `.pptx` فورًا.

لا تتردد في تجربة مناطق طباعة مختلفة، وتوجيهات، وخيارات تصدير. إذا واجهت أي مشاكل، فإن وثائق Aspose.Cells for Java توفر مراجع تفصيلية لكل فئة تم استخدامها في هذا الدليل. Happy coding!

## ماذا يجب أن تتعلم بعد ذلك؟

الدروس التالية تغطي مواضيع ذات صلة وثيقة تبني على التقنيات الموضحة في هذا الدليل. كل مصدر يتضمن أمثلة شيفرة كاملة مع شروحات خطوة بخطوة لمساعدتك على إتقان ميزات API إضافية واستكشاف نهج تنفيذ بديلة في مشاريعك.

- [How to set print area excel and export to PowerPoint](/cells/english/java/excel-import-export/how-to-set-print-area-excel-and-export-to-powerpoint/)
- [How to Export PPTX from Excel – Complete Java Guide](/cells/english/java/excel-import-export/how-to-export-pptx-from-excel-complete-java-guide/)
- [How to Export Charts from Excel to PowerPoint – Full Java Guide](/cells/english/java/integration-interoperability/how-to-export-charts-from-excel-to-powerpoint-full-java-guid/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}