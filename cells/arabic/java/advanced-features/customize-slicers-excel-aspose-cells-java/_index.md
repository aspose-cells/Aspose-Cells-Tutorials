---
date: '2026-12-05'
description: تعلم كيفية إضافة محدد إلى Excel وتحديثه باستخدام Aspose.Cells for Java،
  مع تغطية إعداد Maven، تخصيص المحدد، والتحديث الديناميكي.
keywords:
- how to add slicer
- customize excel slicer
- maven aspose cells
- refresh excel slicer
- dynamic excel slicer
lastmod: '2026-12-05'
og_description: تعلم كيفية إضافة محدد إلى Excel وتحديثه باستخدام Aspose.Cells for
  Java. يتضمن الدليل إعداد تبعية Maven، تخصيص المحدد، وخطوات التحديث الديناميكي.
og_image_alt: Step‑by‑step guide for adding and refreshing Excel slicers with Aspose.Cells
  Java SDK
og_title: كيفية إضافة محدد إلى Excel باستخدام Aspose.Cells for Java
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
title: كيفية إضافة محدد إلى Excel باستخدام Aspose.Cells for Java
url: /ar/java/advanced-features/customize-slicers-excel-aspose-cells-java/
weight: 1
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# إتقان تخصيص مقطع Excel باستخدام Aspose.Cells للـ Java

## المقدمة

عندما تحتاج إلى توفير طريقة بديهية للمستخدمين النهائيين لتصفية جداول البيانات الكبيرة، فإن **إضافة مقطع إلى Excel** هي الحل الأكثر بصرية. في العديد من تقارير المؤسسات يجب إنشاء المقطع وتحديد موقعه وتحديثه تلقائيًا بحيث يعكس المصنف دائمًا أحدث البيانات. يوضح لك هذا البرنامج التعليمي **كيفية إضافة مقطع إلى Excel** والحفاظ على تزامنه باستخدام Aspose.Cells للـ Java. ستشاهد كل شيء من تثبيت تبعية Maven إلى حفظ المصنف، مع نصائح عملية لسيناريوهات التقارير الواقعية.

**ما ستتعلمه**

- تثبيت وتكوين حزمة Aspose.Cells Maven
- إنشاء مقطع، وتحديد حجمه، وعنوانه، وموقعه
- تحديث المقطع برمجيًا بعد تغيّر البيانات
- تحسين الأداء لأوراق عمل كبيرة  

هل أنت مستعد لجعل لوحات تحكم Excel تفاعلية؟ هيا نبدأ.

## إجابات سريعة
- **ما هو الهدف الرئيسي؟** إضافة مقطع إلى Excel وتحديث عرضه برمجيًا.  
- **ما المكتبة التي توفر الـ API؟** Aspose.Cells للـ Java (متاحة عبر Maven).  
- **هل أحتاج إلى ترخيص للإنتاج؟** نعم—يتطلب ترخيص تجاري؛ النسخة التجريبية المجانية تكفي للتقييم.  
- **ما إصدارات Java المدعومة؟** JDK 8 أو أعلى.  
- **هل يمكنني استخدام هذا في مشروع Maven؟** بالتأكيد—فقط أضف تبعية Aspose.Cells الموضحة أدناه.

## ما هو “إضافة مقطع إلى Excel”؟

المقطع هو عنصر تحكم تفاعلي على شكل زر يتيح للمستخدمين تصفية بيانات الجدول بنقرة واحدة. إضافة مقطع إلى Excel توفر للمستخدمين النهائيين طريقة بصرية لتقطيع البيانات دون فتح مربع حوار الفلتر. **تمكنك Aspose.Cells من إنشاء وتنسيق المقاطع بالكامل من خلال كود Java**، وهو مثالي لتوليد التقارير الآلية ومعالجة الدُفعات.

## لماذا تخصيص المقاطع باستخدام Aspose.Cells؟

يجب عليك تخصيص المقاطع عندما تحتاج إلى **تحكم برمجي كامل**، وهوية بصرية متسقة، و**تحديثات ديناميكية**. تدعم Aspose.Cells **أكثر من 50 تنسيق ملف** ويمكنها معالجة المصنفات التي تحتوي على **أكثر من مليون صف** دون تحميل الملف بالكامل إلى الذاكرة، مما يجعلها مثالية لأنابيب التقارير على نطاق واسع. كما تتيح لك المقاطع المخصصة:

- محاذاة الألوان والخطوط مع دليل الأنماط المؤسسي
- تحديد موقع المقاطع بدقة على ورقة العمل للحصول على تخطيطات مصقولة
- تحديث المقاطع تلقائيًا بعد تحديث البيانات، مما يحافظ على دقة لوحات التحكم  

## المتطلبات المسبقة

1. **Java Development Kit** – JDK 8 أو أحدث مثبت.  
2. **Maven** – لإدارة التبعيات (أو Gradle إذا كنت تفضل).  
3. **Aspose.Cells للـ Java** – إما نسخة تجريبية مجانية أو نسخة مرخصة.  
4. **معرفة أساسية بـ Java** – يجب أن تكون مرتاحًا لإنشاء مشاريع Maven وتشغيل تطبيقات Java.  

## إعداد Aspose.Cells للـ Java

### تبعية Maven Aspose.Cells

أضف المقتطف التالي إلى ملف `pom.xml` داخل عنصر `<dependencies>`:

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

### تكوين Gradle

إذا كنت تستخدم Gradle، ضع هذا السطر في ملف `build.gradle` الخاص بك:

```groovy
implementation 'com.aspose:aspose-cells:25.3:jdk17'
```

```gradle
compile(group: 'com.aspose', name: 'aspose-cells', version: '25.3')
```

### الحصول على الترخيص

ابدأ بـ **نسخة تجريبية مجانية** من Aspose.Cells لاستكشاف ميزاته:

- [نسخة تجريبية](https://releases.aspose.com/cells/java/)  

للاستخدام في الإنتاج، اشترِ ترخيصًا أو اطلب ترخيصًا مؤقتًا:

- [شراء](https://purchase.aspose.com/buy)  
- [ترخيص مؤقت](https://purchase.aspose.com/temporary-license/)  

### التهيئة الأساسية

بعد إضافة التبعية، يمكنك البدء في العمل مع المصنفات. الخطوة الأولى هي إنشاء كائن `License` (إذا كان لديك ملف ترخيص) ثم تحميل مصنف:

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

## كيفية إضافة مقطع إلى Excel باستخدام Aspose.Cells للـ Java

حمّل المصنف، حدد الجدول الذي تريد تصفيته، ثم استدعِ API لإنشاء المقطع. يشرح هذا الجواب المباشر الخطوات الأساسية في سطرين من الكود: إنشاء كائن `Slicer` باسم العمود المستهدف وإضافته إلى ورقة العمل. بعد ذلك يمكنك تعديل خصائصه البصرية.

### تحميل والوصول إلى المصنف الخاص بك

`Workbook` هو الكائن الأعلى مستوى في Aspose.Cells الذي يمثل ملف Excel واحد في الذاكرة. بمجرد حصولك على نسخة `Workbook`، يمكنك العمل مع أوراق العمل والجداول والمقاطع الخاصة به.

```java
// Load sample Excel file containing a table.
Workbook workbook = new Workbook("sampleCreateSlicerToExcelTable.xlsx");

// Access first worksheet.
Worksheet worksheet = workbook.getWorksheets().get(0);
```

### إضافة وتخصيص المقاطع

توفر فئة `Slicer` طرقًا لإنشاء مقطع، وتحديد موقعه، وحجمه، وعنوانه، ورؤيته. فيما يلي سير العمل النموذجي:

1. استرجاع الـ `Worksheet` الذي يحتوي على الجدول.  
2. استدعِ `worksheet.getSlicers().add()` مع اسم الجدول والعمود الذي تريد تصفيته.  
3. ضبط الخصائص مثل `setTop`، `setLeft`، `setHeight`، `setWidth`، و `setTitle`.  

```java
// Access the first table in the worksheet.
ListObject table = worksheet.getListObjects().get(0);

// Add a slicer for the first column.
int idx = worksheet.getSlicers().add(table, 0, "H5");
Slicer slicer = worksheet.getSlicers().get(idx);
```

#### الموضع

يمكنك التحكم في موضع المقطع عن طريق تعيين إحداثياته العلوية اليسرى (بالنقاط). على سبيل المثال، `slicer.setTop(50); slicer.setLeft(300);` يضع المقطع على بعد 50 نقطة من الحافة العلوية و300 نقطة من الحافة اليسرى لورقة العمل.

```java
slicer.setPlacement(PlacementType.FREE_FLOATING); // Free-floating placement
```

#### الحجم والعنوان

يتم تحديد البصمة البصرية للمقطع عبر الارتفاع والعرض. استخدم `slicer.setHeight(150); slicer.setWidth(200);` لجعله كبيرًا بما يكفي للنقر بسهولة. يمكن تعيين العنوان، المعروض فوق الأزرار، باستخدام `slicer.setTitle("Region");` لتزويد المستخدمين بإشارة واضحة لما يتحكم فيه المقطع.

```java
slicer.setRowHeightPixel(50);
slicer.setWidthPixel(500);
slicer.setTitle("Aspose");
slicer.setAlternativeText("Alternate Text");
```

#### الرؤية والقفل

إذا كنت بحاجة إلى إخفاء المقطع مؤقتًا أو منع المستخدمين من تحريكه، استدعِ `slicer.setVisible(false);` أو `slicer.setLocked(true);` على التوالي. هذه الخصائص مفيدة عند إنشاء تقارير تُوزَّع لاحقًا كملفات للقراءة فقط.

```java
slicer.setPrintable(false); // Do not include slicer in prints
slicer.setLocked(false);    // Allow edits to the slicer
```

## كيفية تحديث مقطع Excel

بعد تعديل البيانات أو تغيير خصائص المقطع، يجب عليك **تحديث مقطع Excel** حتى يعكس العرض الحالة الأحدث. استدعِ `slicer.refresh();` على كل مقطع قمت بتعديله. هذه الطريقة الواحدة تعيد حساب أزرار الفلتر وتحدّث الجدول المرتبط دون الحاجة إلى فتح Excel من قبل المستخدم.

```java
slicer.refresh();
```

## حفظ المصنف الخاص بك

عند إكمال جميع التخصيصات، احفظ المصنف بالتنسيق المطلوب. يمكن لـ Aspose.Cells الكتابة إلى XLSX، XLS، CSV، PDF، والمزيد. استخدم `workbook.save("output.xlsx", SaveFormat.XLSX);` لإنشاء ملف Excel قياسي يحافظ على وظائف المقطع.

```java
workbook.save("outputChangeSlicerProperties.xlsx", SaveFormat.XLSX);
```

## التطبيقات العملية

يبرز تخصيص المقاطع في عدة سيناريوهات واقعية:

1. **بوابات تحليل البيانات** – توفير مرشحات بنقرة واحدة للمحللين تعكس نموذج البيانات الأساسي.  
2. **أنابيب التقارير الآلية** – توليد لوحات تحكم يومية حيث يتم وضع المقاطع مسبقًا وتعيين عناوينها للاستخدام التنفيذي.  
3. **لوحات تحكم Excel المدمجة** – عندما تُدمج ملفات Excel في SharePoint أو Teams، تسمح المقاطع للمستخدمين باستكشاف البيانات دون مغادرة التطبيق المستضيف.  

## اعتبارات الأداء

عند التعامل مع مصنفات كبيرة أو العديد من المقاطع، احرص على مراعاة أفضل الممارسات التالية:

- **إدارة الذاكرة** – حرّر كائنات المصنف (`workbook.dispose();`) بمجرد الانتهاء لتحرير الذاكرة الأصلية.  
- **تحديثات الخصائص على دفعات** – غيّر جميع خصائص المقطع أولاً، ثم استدعِ `refresh()` مرة واحدة لتجنب إعادة الحساب المتكررة.  
- **تحديث انتقائي** – قم بتحديث المقاطع التي تغيرت بياناتها الأساسية فقط؛ هذا يقلل من استهلاك المعالج بنسبة تصل إلى 40 % في سيناريوهات الحمل الثقيل.  

## الأسئلة المتكررة

**س:** ماذا لو واجهت أخطاءً عند إضافة مقطع؟  
**ج:** تحقق من أن ورقة العمل تحتوي على جدول Excel صالح (ListObject). API الخاص بالمقاطع يعمل فقط مع الجداول، وليس مع النطاقات الخام.

**س:** هل يمكنني تغيير المقاطع ديناميكيًا بناءً على إدخال المستخدم؟  
**ج:** نعم—اعرض واجهة مستخدم بسيطة (مثل حوار Java Swing) لجمع قيم الفلتر، ثم استدعِ `slicer.setSelectedItems(...)` متبوعًا بـ `slicer.refresh();`.

**س:** ما هي الأخطاء الشائعة عند تخصيص المقاطع؟  
**ج:** نسيان استدعاء `slicer.refresh()` بعد تغيير الخصائص يؤدي إلى عرض غير محدث. أيضًا، قد يتطلب استخدام أسماء أعمدة تحتوي على أحرف خاصة عملية هروب.

**س:** كيف يمكنني التعامل مع ملفات Excel الكبيرة التي تحتوي على مقاطع متعددة؟  
**ج:** استخدم API البث في Aspose.Cells (`WorkbookFactory.create(InputStream, LoadOptions)`) لتحميل الأجزاء المطلوبة فقط، وقم بتحديث المقاطع بشكل انتقائي.

**س:** هل يتوفر الدعم إذا احتجت مساعدة؟  
**ج:** بالتأكيد—قم بزيارة [منتديات دعم Aspose](https://forum.aspose.com/c/cells/9) للحصول على المساعدة من فريق المنتج والمجتمع.

## الموارد
- **التوثيق:** [توثيق Aspose.Cells Java](https://reference.aspose.com/cells/java/)  
- **التنزيل:** [إصدارات Aspose.Cells Java](https://releases.aspose.com/cells/java/)  
- **الشراء والترخيص:** [شراء Aspose Cells](https://purchase.aspose.com/buy)  
- **التجربة والترخيص:** [نسخة تجريبية](https://releases.aspose.com/cells/java/) | [ترخيص مؤقت](https://purchase.aspose.com/temporary-license/)

ابدأ رحلتك لإتقان تخصيص مقاطع Excel باستخدام Aspose.Cells للـ Java، وارتقِ بعروض البيانات إلى المستوى التالي!

---

**Last Updated:** 2026-12-05  
**Tested With:** Aspose.Cells 25.3 for Java  
**Author:** Aspose

## دروس ذات صلة

- [حفظ ملف Excel Java وتحديث المقاطع باستخدام Aspose.Cells للـ Java](/cells/java/advanced-features/update-slicers-java-excel-aspose-cells/)
- [كيفية تحديث مصنفات Excel في Java باستخدام Aspose Cells](/cells/java/calculation-engine/how-to-refresh-excel-workbooks-in-java-using-aspose-cells/)
- [كيفية استخدام Aspose.Cells للـ Java – إضافة زر إلى Excel](/cells/java/automation-batch-processing/create-excel-workbook-button-aspose-cells-java/)


{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}