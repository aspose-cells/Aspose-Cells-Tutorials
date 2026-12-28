---
category: general
date: 2026-12-28
description: كيفية نسخ نطاق في Java باستخدام Aspose.Cells. تعلم تصدير الخلايا المحددة،
  نسخ خلايا Excel، وتكرار بيانات ورقة العمل بين المصنفات.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to copy range
- export selected cells
- copy excel cells
- copy range between workbooks
- duplicate worksheet data
language: ar
lastmod: 2026-12-28
og_description: كيفية نسخ النطاق في جافا باستخدام Aspose.Cells. يوضح لك هذا الدليل
  كيفية تصدير الخلايا المحددة، نسخ خلايا إكسل، وتكرار بيانات ورقة العمل عبر دفاتر
  العمل.
og_image_alt: Screenshot of Java code that copies a range of cells between Excel workbooks
og_title: كيفية نسخ النطاق في جافا – دليل Aspose.Cells الكامل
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
title: كيفية نسخ النطاق في جافا باستخدام Aspose.Cells – دليل خطوة بخطوة
url: /ar/java/range-management/how-to-copy-range-in-java-using-aspose-cells-step-by-step-gu/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# كيفية نسخ نطاق في Java باستخدام Aspose.Cells – دليل خطوة بخطوة

إذا كنت بحاجة إلى **how to copy range** في تطبيق Java، فإن هذا الدرس يوفر حلاً جاهزًا للتنفيذ. ستتعرف على كيفية تصدير الخلايا المحددة من مصنف واحد، نسخ خلايا Excel إلى ملف آخر، والحفاظ على الصيغ والتنسيق دون تغيير.

يعمل المثال مع Aspose.Cells for Java 23.12، أحدث إصدار ثابت. لا توجد مكتبات طرف ثالث إضافية مطلوبة، ويعمل الكود على أي بيئة تشغيل Java 11+.

## المتطلبات المسبقة

* Java 11 أو أحدث مثبت.
* Maven 3.6+ (أو أداة بناء أخرى) لإدارة الاعتمادات.
* بيئة تطوير متكاملة مثل IntelliJ IDEA أو Eclipse – أي محرر يمكنه تجميع كود Java يعمل.

أضف اعتماد Aspose.Cells إلى ملف `pom.xml` الخاص بك:

```xml
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-cells</artifactId>
    <version>23.12</version>
    <classifier>jdk17</classifier> <!-- use jdk11 if you run on Java 11 -->
</dependency>
```

> **نصيحة احترافية:** إذا كنت تفضل Gradle، فإن الإدخال المكافئ هو `implementation "com.aspose:aspose-cells:23.12"`.

## كيفية نسخ نطاق في Java (الخطوات الأساسية)

تتكون العملية من ثلاث مراحل منطقية:

1. تحميل مصنف المصدر.
2. تعريف ونسخ النطاق المطلوب.
3. حفظ مصنف الوجهة.

كل مرحلة مغلفة في دالتها الخاصة بحيث يمكنك إعادة استخدام المنطق في مشاريع أكبر.

### الخطوة 1: تحميل مصنف المصدر

```java
import com.aspose.cells.*;

public class RangeCopyDemo {

    private static Workbook loadSource(String path) throws Exception {
        // Loads the source Excel file from the given file system location.
        return new Workbook(path);
    }
}
```

*لماذا هذا مهم*: تحميل المصنف ينشئ تمثيلًا في الذاكرة لجميع أوراق العمل، الأنماط، والصيغ. تقوم Aspose.Cells بتحليل الملف مرة واحدة، لذا تكون العمليات اللاحقة سريعة.

### الخطوة 2: تعريف النطاق الذي تريد تصدير الخلايا المحددة منه

```java
private static Range getSourceRange(Workbook source, String address) {
    // Access the first worksheet (index 0) – adjust if you need a different sheet.
    Worksheet sheet = source.getWorksheets().get(0);
    // Create a Range object that covers the address you specify.
    return sheet.getCells().createRange(address);
}
```

يمكنك تمرير أي عنوان بنمط A1، على سبيل المثال `"A1:G20"` أو `"B2:D5"`. تعمل الطريقة لـ **copy excel cells** التي تحتوي على صيغ، مناطق مدمجة، أو جداول محورية، مع الحفاظ على هياكل البيانات الأساسية.

### الخطوة 3: نسخ النطاق إلى مصنف جديد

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

طريقة `copyRange` تنسخ **duplicate worksheet data** بما في ذلك قيم الخلايا، الصيغ، التنسيق، والتعليقات. إذا كان النطاق المصدر يحتوي على جدول محوري، يتم أيضًا نقل ذاكرة التخزين المؤقت للجدول المحوري، مما يتيح للمصنف الوجهة إعادة الحساب بشكل صحيح.

### الخطوة 4: حفظ المصنف الوجهة

```java
private static void saveDestination(Workbook dest, String outPath) throws Exception {
    // Saves the workbook in XLSX format. You can change the format by using a different extension.
    dest.save(outPath);
}
```

### مثال كامل يعمل

جمع الأجزاء معًا ينتج برنامجًا مختصرًا يوضح **copy range between workbooks**:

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

**الناتج المتوقع**

Running the program prints:

```
Range copied successfully to YOUR_DIRECTORY/copied.xlsx
```

الملف `copied.xlsx` الآن يحتوي على ورقة عمل باسم **Copy** مع البيانات، التنسيق، والصيغ الدقيقة التي كانت موجودة في الجزء الأصلي `"A1:G20"` من `source.xlsx`.

## التعامل مع التغييرات الشائعة وحالات الحافة

### نسخ الخلايا المدمجة

الخلايا المدمجة هي جزء من بيانات تعريف النطاق. استدعاء `copyRange` يعيد تلقائيًا معلومات الدمج. إذا احتجت لاحقًا إلى إلغاء دمجها، استدعِ `destSheet.getCells().unmerge()` على المنطقة المعنية.

### الحفاظ على التنسيق الشرطي

قواعد التنسيق الشرطي المرفقة بالنطاق المصدر تنتقل مع عملية النسخ. لا يلزم أي كود إضافي، لكن كن على علم بأن القواعد التي تشير إلى نطاقات خارجية قد تحتاج إلى تعديل بعد النسخ.

### العمل مع ملفات كبيرة

عند نسخ نطاقات من مصنفات أكبر من 100 MB، فكر في تمكين **memory‑optimized loading**:

```java
LoadOptions opts = new LoadOptions(LoadOptions.XLSX);
opts.setMemorySetting(LoadOptions.MemorySetting.MEMORY_PREFERENCE);
Workbook largeWorkbook = new Workbook("bigfile.xlsx", opts);
```

### النسخ بين صيغ ملفات مختلفة

تدعم Aspose.Cells صيغ XLS، XLSX، CSV، و ODS. يعمل نفس الكود؛ فقط غيّر امتدادات الملفات في استدعاء `save`. لإخراج CSV، استخدم `dest.save("out.csv", SaveFormat.CSV);`.

## الأسئلة المتكررة

**س: هل يمكنني نسخ نطاق يمتد عبر عدة أوراق عمل؟**  
ج: `copyRange` يعمل على ورقة عمل واحدة في كل مرة. لنسخ عبر الأوراق، كرّر العملية لكل ورقة واضبط عنوان الوجهة وفقًا لذلك.

**س: ماذا لو كان المصنف الوجهة يحتوي بالفعل على بيانات؟**  
ج: طريقة `copyRange` تستبدل أي خلايا موجودة في المنطقة المستهدفة. إذا كنت بحاجة إلى الحفاظ على البيانات الحالية، اختر عنوان وجهة لا يتقاطع مع الخلايا المملوءة.

**س: هل يحافظ هذا النهج على كائنات المخططات المرتبطة بالخلايا المنسوخة؟**  
ج: المخططات لا يتم نسخها بواسطة `copyRange`. لتكرار المخططات، يجب نسخ ورقة العمل بالكامل (`sourceWorksheet.copy(destinationWorksheet)`) أو إعادة إنشاء المخطط برمجيًا.

## ملخص

أنت الآن تعرف **how to copy range** في Java باستخدام Aspose.Cells، وكيفية **export selected cells**، وكيفية **copy excel cells** مع الحفاظ على الصيغ والتنسيق، وكيفية **duplicate worksheet data** عبر المصنفات. يمكن إدراج المثال الكامل القابل للتنفيذ في أي مشروع Java.

## الخطوات التالية

* استكشف **copy range between workbooks** للأوراق الكاملة باستخدام `sourceWorksheet.copy(destinationWorksheet)`.
* جرّب تصدير النطاق المنسوخ إلى CSV أو PDF باستخدام `SaveFormat.CSV` أو `SaveFormat.PDF`.
* دمج هذه المنطق في خدمة ويب تقبل ملف Excel مرفوع وتعيد مصنفًا مُفلترًا.

لا تتردد في تجربة عناوين نطاق مختلفة، صيغ المصنفات، واستراتيجيات معالجة الأخطاء. إذا واجهت سيناريو غير مغطى هنا، فإن مرجع Aspose.Cells API يقدم إرشادات مفصلة لخيارات النسخ المتقدمة. برمجة سعيدة!

## ما الذي يجب أن تتعلمه بعد ذلك؟

الدروس التالية تغطي مواضيع ذات صلة وثيقة تبني على التقنيات الموضحة في هذا الدليل. كل مورد يتضمن أمثلة كود كاملة مع شروحات خطوة بخطوة لمساعدتك على إتقان ميزات API إضافية واستكشاف أساليب تنفيذ بديلة في مشاريعك.

- [كيفية نسخ الخلايا بين مصنفات Excel في Java](/cells/english/java/workbook-operations/how-to-copy-cells-between-excel-workbooks-in-java/)
- [إنشاء ورقة عمل جديدة ونسخ نطاق Excel باستخدام Aspose.Cells](/cells/english/java/range-management/create-new-worksheet-and-copy-excel-range-with-aspose-cells/)
- [كيفية تصدير نطاق Excel كصورة في Java باستخدام Aspose.Cells](/cells/english/java/images-shapes/how-to-export-excel-range-as-image-in-java-with-aspose-cells/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}