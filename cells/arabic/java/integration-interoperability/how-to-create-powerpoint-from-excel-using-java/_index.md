---
category: general
date: 2027-01-01
description: إنشاء PowerPoint من Excel باستخدام Java. تحويل Excel إلى PPTX، تصدير
  Excel إلى PPTX، وحفظ Excel كـ PowerPoint في بضع خطوات واضحة.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create powerpoint from excel
- convert excel to pptx
- convert xlsx to pptx
- save excel as powerpoint
- export excel to pptx
language: ar
lastmod: 2027-01-01
og_description: إنشاء عرض PowerPoint من Excel باستخدام Java. يوضح هذا الدرس كيفية
  تحويل Excel إلى PPTX، وتصدير Excel إلى PPTX، وحفظ Excel كملف PowerPoint باستخدام
  Aspose.Cells.
og_image_alt: Screenshot of Java code that creates a PowerPoint file from an Excel
  workbook
og_title: إنشاء عرض PowerPoint من Excel باستخدام Java – دليل خطوة بخطوة
schemas:
- author: Aspose
  dateModified: '2027-01-01'
  description: Create PowerPoint from Excel with Java. Convert Excel to PPTX, export
    Excel to PPTX, and save Excel as PowerPoint in a few clear steps.
  headline: How to create PowerPoint from Excel using Java
  type: TechArticle
- description: Create PowerPoint from Excel with Java. Convert Excel to PPTX, export
    Excel to PPTX, and save Excel as PowerPoint in a few clear steps.
  name: How to create PowerPoint from Excel using Java
  steps:
  - name: Expected output
    text: 'When you run the program, you should see:'
  - name: Converting a large workbook
    text: 'If the source Excel file contains many sheets or high‑resolution images,
      you may run into memory pressure. Consider enabling streaming mode:'
  - name: Preserving sheet order
    text: 'Aspose.Cells follows the original sheet order when creating slides. If
      you need a custom order, rearrange the sheets before saving:'
  - name: Converting only selected sheets
    text: 'You can limit the conversion to specific worksheets:'
  - name: Exporting to PDF instead of PPTX
    text: 'If you later decide to **convert xlsx to pptx** and then to PDF, you can
      reuse the same `PdfSaveOptions` but change the format:'
  - name: Next steps
    text: '* Explore **convert xlsx to pptx** with custom slide layouts by using `Worksheet.getPageSetup()`
      to control slide dimensions. * Combine this conversion with **Apache POI** if
      you need to manipulate Excel files before exporting. * Automate batch processing:
      loop over a directory of `.xlsx` files and '
  type: HowTo
tags:
- Java
- Aspose.Cells
- Excel
- PowerPoint
- File conversion
title: كيفية إنشاء PowerPoint من Excel باستخدام Java
url: /ar/java/integration-interoperability/how-to-create-powerpoint-from-excel-using-java/
---

# كيفية إنشاء PowerPoint من Excel باستخدام Java

إذا كنت بحاجة إلى **إنشاء PowerPoint من Excel** في تطبيق Java، فإن هذا الدليل يقدم لك حلاً كاملاً وجاهزًا للتنفيذ. ستتعرف على كيفية **تحويل Excel إلى PPTX**، وتصدير المخططات والجداول من المصنف، وحفظ النتيجة كعرض تقديمي PowerPoint — كل ذلك باستخدام مكتبة Aspose.Cells for Java.

يغطي الدليل كل ما تحتاجه: الاعتمادات المطلوبة، قائمة كاملة بالكود، شرح لماذا كل سطر مهم، ونصائح للتعامل مع الحالات الشائعة مثل المصنفات الكبيرة أو تخطيطات الأوراق المخصصة. في النهاية، ستكون قادرًا على دمج عملية التحويل في أي مشروع Java.

## المتطلبات المسبقة

قبل أن تبدأ، تأكد من وجود ما يلي:

* مجموعة تطوير جافا (Java Development Kit) الإصدار 17 أو أحدث.  
* Maven 3.6+ (أو Gradle إذا كنت تفضله).  
* رخصة صالحة لـ Aspose.Cells for Java (التقييم المجاني يكفي للاختبار).  
* ملف Excel (`.xlsx`) يحتوي على البيانات أو المخططات التي تريد ظهورها في ملف PowerPoint.

> **نصيحة احترافية:** احفظ ملف Excel في نفس دليل مجلد `resources` الخاص بالمشروع لتجنب الأخطاء المتعلقة بالمسارات.

## إضافة Aspose.Cells إلى مشروعك

إذا كنت تستخدم Maven، أضف الاعتماد التالي إلى ملف `pom.xml` الخاص بك:

```xml
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-cells</artifactId>
    <version>24.9</version> <!-- Use the latest version -->
</dependency>
```

لـ Gradle، ضع هذا السطر في `build.gradle`:

```gradle
implementation 'com.aspose:aspose-cells:24.9'
```

هذه الإحداثيات تجلب مكتبة **Aspose.Cells**، التي توفر الفئات `Workbook` و `PdfSaveOptions` و `SaveFormat` المستخدمة في كود التحويل.

## الخطوة 1: تحميل المصنف الذي يحتوي على المخططات

العملية الأولى هي فتح مصنف Excel. تقوم الفئة `Workbook` بقراءة الملف بالكامل إلى الذاكرة، مما يتيح لك الوصول إلى الأوراق، المخططات، والتنسيقات.

```java
import com.aspose.cells.Workbook;
import com.aspose.cells.SaveFormat;

public class ExcelToPowerPoint {
    public static void main(String[] args) throws Exception {
        // Load the workbook containing the charts and data
        Workbook workbook = new Workbook("src/main/resources/charts.xlsx");
```

*لماذا هذا مهم:* تحميل المصنف يتحقق من صحة تنسيق الملف ويجهز جميع الكائنات الداخلية. إذا كان الملف مفقودًا أو تالفًا، فإن Aspose.Cells يرمي استثناءً واضحًا مثل `FileNotFoundException` أو `CellsException`، يمكنك التقاطه لتقديم رسالة خطأ صديقة للمستخدم.

## الخطوة 2: تكوين خيارات الحفظ لتصدير PowerPoint

تستخدم Aspose.Cells الفئة `PdfSaveOptions` للتحكم في كيفية ترجمة محتوى Excel عندما يكون التنسيق المستهدف هو PowerPoint (`.pptx`). تمكين **صناديق النص القابلة للتحرير** يضمن أن أشكال النص في ملف PPTX الناتج يمكن تعديلها مباشرة في PowerPoint.

```java
        // Create save options specific to PPTX conversion
        com.aspose.cells.PdfSaveOptions saveOptions = new com.aspose.cells.PdfSaveOptions();
        // Export shapes as editable text boxes so users can modify them later
        saveOptions.setExportEditableTextBoxes(true);
```

*لماذا هذا مهم:* بشكل افتراضي، تُرسم الأشكال كصور ثابتة، مما يمنع المستخدمين النهائيين من تعديل العناوين أو التسميات. ضبط `setExportEditableTextBoxes(true)` يحافظ على النص الأصلي كإطارات نصية في PowerPoint، مما يجعل عملية **save excel as powerpoint** مفيدة فعلاً للتحرير اللاحق.

## الخطوة 3: حفظ المصنف كملف PowerPoint

الآن تخبر Aspose.Cells بكتابة المصنف كملف `.pptx`. طريقة `save` تأخذ مسار الإخراج والثابت `SaveFormat.PPTX`.

```java
        // Save the workbook as a PowerPoint presentation
        workbook.save("output/presentation.pptx", SaveFormat.PPTX, saveOptions);
        System.out.println("PowerPoint file created successfully.");
    }
}
```

*لماذا هذا مهم:* استدعاء `save` يقوم بالعمل الشاق: كل ورقة عمل تتحول إلى شريحة، المخططات تصبح كائنات مخطط PowerPoint، والجداول تصبح جداول PowerPoint قابلة للتحرير. الطريقة تحترم الخيارات التي ضبطتها في الخطوة السابقة، لذا يكون الملف الناتج قابلاً للتحرير بالكامل.

## مثال كامل قابل للتنفيذ

جمع الخطوات الثلاث معًا يمنحك فئة Java مستقلة يمكنك تجميعها وتشغيلها فورًا:

```java
import com.aspose.cells.Workbook;
import com.aspose.cells.SaveFormat;
import com.aspose.cells.PdfSaveOptions;

public class ExcelToPowerPoint {
    public static void main(String[] args) throws Exception {
        // 1️⃣ Load the workbook containing the charts
        Workbook workbook = new Workbook("src/main/resources/charts.xlsx");

        // 2️⃣ Configure export options to keep text editable
        PdfSaveOptions saveOptions = new PdfSaveOptions();
        saveOptions.setExportEditableTextBoxes(true);   // makes shapes editable in PPTX

        // 3️⃣ Convert Excel to PPTX and write the file
        workbook.save("output/presentation.pptx", SaveFormat.PPTX, saveOptions);

        System.out.println("PowerPoint file created successfully at output/presentation.pptx");
    }
}
```

### النتيجة المتوقعة

عند تشغيل البرنامج، يجب أن ترى:

```
PowerPoint file created successfully at output/presentation.pptx
```

افتح `output/presentation.pptx` في Microsoft PowerPoint. كل ورقة عمل تظهر كشريحة منفصلة، المخططات تعمل بالكامل، وأي صناديق نص يمكن تعديلها مباشرة.

## التعامل مع الاختلافات الشائعة وحالات الحافة

### تحويل مصنف كبير

إذا كان ملف Excel المصدر يحتوي على العديد من الأوراق أو صور عالية الدقة، قد تواجه ضغطًا على الذاكرة. فكر في تمكين وضع البث:

```java
PdfSaveOptions saveOptions = new PdfSaveOptions();
saveOptions.setExportEditableTextBoxes(true);
saveOptions.setUseMemoryCache(true); // reduces heap usage
```

### الحفاظ على ترتيب الأوراق

يتبع Aspose.Cells ترتيب الأوراق الأصلي عند إنشاء الشرائح. إذا كنت بحاجة إلى ترتيب مخصص، أعد ترتيب الأوراق قبل الحفظ:

```java
workbook.getWorksheets().moveTo(2, 0); // move sheet at index 2 to the first position
```

### تحويل أوراق محددة فقط

يمكنك حصر التحويل على أوراق عمل معينة:

```java
saveOptions.setSheetIndex(0); // export only the first sheet as a slide
```

### التصدير إلى PDF بدلاً من PPTX

إذا قررت لاحقًا **convert xlsx to pptx** ثم إلى PDF، يمكنك إعادة استخدام نفس `PdfSaveOptions` لكن تغيير التنسيق:

```java
workbook.save("output/presentation.pdf", SaveFormat.PDF, saveOptions);
```

## أفضل الممارسات وحل المشكلات

| الحالة                                 | الإجراء الموصى به |
|----------------------------------------|-------------------|
| `java.lang.OutOfMemoryError`           | تمكين `setUseMemoryCache(true)` وزيادة علم JVM `-Xmx`. |
| صناديق النص تظهر كصور                  | تأكد من ضبط `setExportEditableTextBoxes(true)` قبل `save`. |
| الشرائح تفتقد المخططات                 | تأكد من أن المخططات غير مخفية في ملف Excel؛ Aspose.Cells يتخطى الكائنات المخفية. |
| استثناء الترخيص                         | تطبيق رخصة Aspose.Cells صالحة باستخدام `License license = new License(); license.setLicense("Aspose.Cells.lic");` قبل تحميل المصنف. |

## الخلاصة

أنت الآن تعرف كيف **create PowerPoint from Excel** باستخدام Java وAspose.Cells. أظهر لك الدليل كيفية **convert Excel to PPTX**، **export Excel to PPTX**، و**save Excel as PowerPoint** مع الحفاظ على النص القابل للتحرير. من خلال تعديل `PdfSaveOptions` ومعالجة اعتبارات الذاكرة، يمكنك تكييف هذا الحل لمجموعة واسعة من السيناريوهات الواقعية.

### الخطوات التالية

* استكشف **convert xlsx to pptx** مع تخطيطات شرائح مخصصة باستخدام `Worksheet.getPageSetup()` للتحكم في أبعاد الشريحة.  
* دمج هذا التحويل مع **Apache POI** إذا كنت بحاجة إلى تعديل ملفات Excel قبل التصدير.  
* أتمتة المعالجة الدفعية: حلقة عبر دليل يحتوي على ملفات `.xlsx` وأنشئ PowerPoint لكل منها.

لا تتردد في تجربة أنواع مخططات مختلفة، أنماط جداول، وانتقالات شرائح. النمط نفسه يعمل مع صيغ مستندات أخرى، لذا يمكنك توسيعه لتوليد PDFs أو صور أو حتى تقارير HTML من بيانات Excel. Happy coding!

## ما الذي يجب أن تتعلمه بعد ذلك؟

الدروس التالية تغطي مواضيع ذات صلة وثيقة تبني على التقنيات التي تم توضيحها في هذا الدليل. كل مورد يتضمن أمثلة كود كاملة مع شروحات خطوة بخطوة لمساعدتك على إتقان ميزات API إضافية واستكشاف نهج تنفيذ بديلة في مشاريعك.

- [Create PowerPoint from Excel – Full Java Guide](/cells/english/java/integration-interoperability/create-powerpoint-from-excel-full-java-guide/)
- [How to export Excel sheet to PowerPoint with Aspose.Cells in Java](/cells/english/java/excel-import-export/how-to-export-excel-sheet-to-powerpoint-with-aspose-cells-in/)
- [How to export shape from Excel to PowerPoint using Java](/cells/english/java/integration-interoperability/how-to-export-shape-from-excel-to-powerpoint-using-java/)