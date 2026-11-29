---
category: general
date: 2026-11-28
description: كيفية تصدير ملف txt من Excel باستخدام Aspose.Cells. تعلّم تعيين الأرقام
  ذات الدقة، الحفاظ على الأرقام ذات الدقة، وحفظ المصنف كملف txt في بضع خطوات.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to export txt
- set significant digits
- keep significant digits
- export excel to txt
- save workbook as txt
language: ar
lastmod: 2026-11-28
og_description: كيفية تصدير ملف txt من Excel باستخدام Aspose.Cells. يوضح لك هذا الدليل
  كيفية ضبط الأرقام ذات الدقة العالية، الحفاظ على الأرقام ذات الدقة العالية، وحفظ
  المصنف كملف txt بكفاءة.
og_image_alt: Screenshot of Java code that demonstrates how to export txt from Excel
  while preserving significant digits
og_title: كيفية تصدير ملف txt من Excel باستخدام Java – دليل خطوة بخطوة كامل
schemas:
- author: Aspose
  dateModified: '2026-11-28'
  description: How to export txt from Excel with Aspose.Cells. Learn to set significant
    digits, keep significant digits, and save workbook as txt in a few steps.
  headline: How to export txt from Excel using Java and Aspose.Cells
  type: TechArticle
- description: How to export txt from Excel with Aspose.Cells. Learn to set significant
    digits, keep significant digits, and save workbook as txt in a few steps.
  name: How to export txt from Excel using Java and Aspose.Cells
  steps:
  - name: Expected output
    text: 'After execution, open `output/SigDigits.txt`. You should see:'
  - name: Exporting an entire range
    text: If you need to **export excel to txt** for a specific range rather than
      the whole sheet, set the `setRange` property on `TxtSaveOptions`.
  - name: Using a custom delimiter
    text: 'By default Aspose.Cells separates columns with a tab character. To change
      the delimiter (e.g., to a comma), use:'
  - name: Handling empty cells
    text: 'Empty cells are written as empty strings. If you prefer a placeholder such
      as `NULL`, configure:'
  - name: Large workbooks
    text: 'When dealing with worksheets that contain millions of rows, enable streaming
      to reduce memory consumption:'
  type: HowTo
tags:
- Aspose.Cells
- Java
- TXT export
- Excel automation
title: كيفية تصدير ملف txt من Excel باستخدام Java و Aspose.Cells
url: /ar/java/excel-import-export/how-to-export-txt-from-excel-using-java-and-aspose-cells/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# كيفية تصدير txt من Excel باستخدام Java و Aspose.Cells

إذا كنت بحاجة إلى **how to export txt** من مصنف Excel، فإن هذا الدليل يقدم حلاً كاملاً. ستتعرف على كيفية ضبط الأرقام ذات الأهمية، الحفاظ على الأرقام ذات الأهمية، وأخيرًا حفظ المصنف كملف txt ببضع أسطر من كود Java فقط.

تصدير البيانات إلى ملفات نصية عادية هو طلب شائع في خطوط البيانات، الأنظمة القديمة، أو التقارير البسيطة. يستخدم المثال أدناه مكتبة Aspose.Cells for Java، التي توفر تحكمًا دقيقًا في عملية تحويل TXT. بحلول نهاية هذا الدليل ستحصل على برنامج قابل للتنفيذ ينشئ ملف Excel، ينسق القيم الرقمية بعدد محدد من الأرقام ذات الأهمية، ويكتب النتيجة إلى ملف TXT.

## المتطلبات المسبقة

* Java Development Kit 17 (أو أحدث) مثبت.
* Maven أو Gradle لإدارة التبعيات.
* رخصة Aspose.Cells for Java سارية (الإصدار التجريبي المجاني يكفي للتقييم).
* إلمام أساسي بصياغة Java وبنية مشروع Maven.

## الخطوة 1: إعداد مشروع Maven

أنشئ مشروع Maven جديد أو أضف تبعية Aspose.Cells إلى مشروع موجود.

```xml
<!-- pom.xml snippet -->
<dependencies>
    <dependency>
        <groupId>com.aspose</groupId>
        <artifactId>aspose-cells</artifactId>
        <version>24.10</version> <!-- Use the latest stable version -->
    </dependency>
</dependencies>
```

إضافة التبعية تقوم بتحميل المكتبة وملفات JAR التابعة لها، بحيث يمكنك استخدام الـ API دون الحاجة إلى التعامل اليدوي مع ملفات JAR.

## الخطوة 2: إنشاء مصنف وكتابة قيمة عددية صغيرة

كتلة الكود الأولى تنشئ كائن `Workbook` جديد، تصل إلى ورقة العمل الافتراضية، وتضع رقمًا صغيرًا في الخلية **A1**. هذه القيمة ستظهر كيف أن خيار **set significant digits** يؤثر على الناتج.

```java
import com.aspose.cells.*;

public class TxtExportDemo {
    public static void main(String[] args) throws Exception {
        // Create a new workbook and get the first worksheet
        Workbook workbook = new Workbook();
        Worksheet sheet = workbook.getWorksheets().get(0);

        // Put a small numeric value into cell A1
        Cell cell = sheet.getCells().get("A1");
        cell.putValue(0.000123456789);
```

طريقة `putValue` تخزن الرقم ذو الدقة المزدوجة الخام. في هذه المرحلة لا يزال المصنف موجودًا فقط في الذاكرة.

## الخطوة 3: تكوين خيارات حفظ TXT للحفاظ على الأرقام ذات الأهمية

توفر Aspose.Cells الفئة `TxtSaveOptions`، التي تتيح لك التحكم في كيفية كتابة الأرقام إلى ملف نصي عادي. طريقة `setSignificantDigitsCount` تخبر المصدّر بـ **keep significant digits** بدلاً من استخدام تنسيق عشري ثابت.

```java
        // Configure TXT save options
        TxtSaveOptions txtOptions = new TxtSaveOptions();
        // Retain 5 significant digits when exporting
        txtOptions.setSignificantDigitsCount(5); // keep significant digits
```

ضبط العدد إلى `5` يعني أن الناتج سيحتوي على أول خمسة أرقام غير صفرية من القيمة الأصلية، بغض النظر عن حجمها. هذا هو جوهر متطلب **export excel to txt** عندما تكون الدقة مهمة.

## الخطوة 4: حفظ المصنف كملف txt باستخدام الخيارات المكوّنة

الآن تستدعي طريقة `save`، مع تمرير مسار الملف المطلوب وكائن `TxtSaveOptions`. هذه الخطوة تكمل عملية **save workbook as txt**.

```java
        // Save the workbook as a TXT file
        String outputPath = "output/SigDigits.txt";
        workbook.save(outputPath, txtOptions);
    }
}
```

تشغيل البرنامج ينتج ملفًا باسم `SigDigits.txt` في مجلد `output`. يحتوي الملف على سطر واحد:

```
0.00012346
```

لاحظ أن الرقم تم تقريبه إلى خمسة أرقام ذات أهمية (`12346`)، وهو ما يتطابق مع الإعداد من **step 3**. إذا غيرت `setSignificantDigitsCount` إلى `3`، سيحتوي الملف على `0.000123`.

## مثال كامل يعمل

فيما يلي ملف المصدر الكامل للـ Java، جاهز للترجمة والتنفيذ. لا يلزم أي كود إضافي.

```java
import com.aspose.cells.*;

public class TxtExportDemo {
    public static void main(String[] args) throws Exception {
        // Step 1: Create a new workbook and access the first worksheet
        Workbook workbook = new Workbook();
        Worksheet sheet = workbook.getWorksheets().get(0);

        // Step 2: Put a small numeric value into cell A1
        Cell cell = sheet.getCells().get("A1");
        cell.putValue(0.000123456789);

        // Step 3: Configure TXT save options to keep a specific number of significant digits
        TxtSaveOptions txtOptions = new TxtSaveOptions();
        txtOptions.setSignificantDigitsCount(5); // retain 5 significant digits

        // Step 4: Save the workbook as a TXT file using the configured options
        workbook.save("output/SigDigits.txt", txtOptions);
    }
}
```

### النتيجة المتوقعة

بعد التنفيذ، افتح `output/SigDigits.txt`. يجب أن ترى:

```
0.00012346
```

الملف يحتوي على القيمة الرقمية منسقة بخمسة أرقام ذات أهمية بالضبط، مما يثبت أن ميزة **set significant digits** تعمل كما هو مقصود.

## لماذا نستخدم الأرقام ذات الأهمية بدلاً من الكسور الثابتة؟

* **Data integrity** – بعض مجموعات البيانات العلمية أو المالية تتطلب نفس الدقة النسبية عبر مستويات متعددة من الحجم. يمكن للكسور الثابتة إما قطع معلومات مهمة أو إضافة أصفار غير ضرورية في النهاية.
* **Compatibility** – الأنظمة القديمة التي تستهلك النص العادي غالبًا ما تتوقع أرقامًا بصيغة علمية أو بدقة محددة. التحكم في الأرقام ذات الأهمية يتيح لك تلبية تلك التوقعات دون معالجة لاحقة.
* **Readability** – عند عرض البيانات للمستخدمين النهائيين، فإن عددًا أقل من الأرقام ولكن ذات معنى يحسن الوضوح.

## الاختلافات الشائعة وحالات الحافة

### تصدير نطاق كامل

إذا كنت بحاجة إلى **export excel to txt** لنطاق محدد بدلاً من الورقة بأكملها، قم بتعيين خاصية `setRange` على `TxtSaveOptions`.

```java
txtOptions.setRange("A1:B10"); // only export cells A1 through B10
```

### استخدام فاصل مخصص

بشكل افتراضي، تقوم Aspose.Cells بفصل الأعمدة باستخدام حرف الجدولة. لتغيير الفاصل (مثلاً إلى فاصلة)، استخدم:

```java
txtOptions.setSeparator(',');
```

### معالجة الخلايا الفارغة

الخلايا الفارغة تُكتب كسلاسل فارغة. إذا كنت تفضل وضع عنصر نائب مثل `NULL`، قم بالتهيئة:

```java
txtOptions.setEmptyCellString("NULL");
```

### مصنفات كبيرة

عند التعامل مع أوراق عمل تحتوي على ملايين الصفوف، فعّل البث لتقليل استهلاك الذاكرة:

```java
txtOptions.setEnableMemoryOptimization(true);
```

## نصائح احترافية

* **Reuse the same `TxtSaveOptions`** كائن لإجراء عمليات حفظ متعددة إذا ظلت قواعد التنسيق ثابتة. هذا يجنب إنشاء الكائنات المتكررة.
* **Validate the output** بقراءة ملف TXT المُنشأ مرة أخرى باستخدام `BufferedReader` والتحقق من عدد الأرقام. تساعد الاختبارات الآلية على ضمان أن إعداد **keep significant digits** لا يتراجع أبداً.
* **License placement** – ضع ملف ترخيص Aspose.Cells الخاص بك (`Aspose.Total.lic`) في جذر الـ classpath. استدعِ `License license = new License(); license.setLicense("Aspose.Total.lic");` قبل إنشاء المصنف لتجنب علامات تقييم النسخة التجريبية.

## الخلاصة

أنت الآن تعرف **how to export txt** من مصنف Excel باستخدام Java و Aspose.Cells، وكيفية **set significant digits**، وكيفية **keep significant digits** في الملف المُصدّر، وكيفية **save workbook as txt** مع تحكم كامل في تنسيق الناتج. هذا النهج يعمل مع أمثلة الخلية الواحدة وكذلك مع مجموعات بيانات كبيرة، ويمنحك المرونة لتكييف عملية التصدير مع مجموعة متنوعة من الأنظمة المستقبلة.

بعد ذلك، استكشف المواضيع ذات الصلة مثل **export excel to csv**، **convert Excel to JSON with Aspose.Cells**، أو **apply custom number formats before export**. كل منها يبني على نفس واجهة الـ API ويمكنه تحسين سير عمل تبادل البيانات لديك.

لا تتردد في تجربة عدد مختلف من الأرقام، والفواصل، واختيارات النطاق لتتناسب مع المتطلبات الدقيقة لمشروعك. برمجة سعيدة!

## ما الذي يجب أن تتعلمه بعد ذلك؟

الدروس التالية تغطي مواضيع ذات صلة وثيقة تبني على التقنيات الموضحة في هذا الدليل. كل مصدر يتضمن أمثلة كود كاملة تعمل مع شروحات خطوة بخطوة لمساعدتك على إتقان ميزات API إضافية واستكشاف أساليب تنفيذ بديلة في مشاريعك.

- [Save Excel as txt – Complete C# Guide to Export Numbers with Significant Digits](/cells/english/net/converting-excel-files-to-other-formats/save-excel-as-txt-complete-c-guide-to-export-numbers-with-si/)
- [How to export Excel to TXT with limited significant digits using Java](/cells/english/java/excel-import-export/how-to-export-excel-to-txt-with-limited-significant-digits-u/)
- [Set Custom Cell Separator – Export Excel Table to TXT](/cells/english/java/excel-import-export/set-custom-cell-separator-export-excel-table-to-txt/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}