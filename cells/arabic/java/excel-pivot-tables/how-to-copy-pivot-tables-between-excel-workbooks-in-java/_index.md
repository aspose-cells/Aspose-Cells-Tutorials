---
category: general
date: 2027-01-01
description: كيفية نسخ جداول المحور في Java باستخدام Aspose.Cells. تعلم كيفية تكرار
  جداول المحور، تعريف نطاق جدول المحور، ونسخ النطاق بين دفاتر العمل.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to copy pivot
- duplicate pivot table
- duplicate excel pivot
- define pivot table range
- copy range between workbooks
language: ar
lastmod: 2027-01-01
og_description: كيفية نسخ الجداول المحورية في Java باستخدام Aspose.Cells. يوضح لك
  هذا الدليل كيفية تكرار الجداول المحورية، وتحديد نطاق الجدول المحوري، ونسخ النطاق
  بين دفاتر العمل.
og_image_alt: Screenshot showing how to copy pivot tables between Excel workbooks
  in Java
og_title: كيفية نسخ جداول Pivot بين ملفات Excel في Java
schemas:
- author: Aspose
  dateModified: '2027-01-01'
  description: How to copy pivot tables in Java using Aspose.Cells. Learn to duplicate
    pivot tables, define pivot table range, and copy range between workbooks.
  headline: How to copy pivot tables between Excel workbooks in Java
  type: TechArticle
- description: How to copy pivot tables in Java using Aspose.Cells. Learn to duplicate
    pivot tables, define pivot table range, and copy range between workbooks.
  name: How to copy pivot tables between Excel workbooks in Java
  steps:
  - name: '**Loads** the source file (`source.xlsx`).'
    text: '**Loads** the source file (`source.xlsx`).'
  - name: '**Defines** the exact area that holds the pivot (`A1:G20`).'
    text: '**Defines** the exact area that holds the pivot (`A1:G20`).'
  - name: '**Creates** a brand‑new workbook to avoid cache collisions.'
    text: '**Creates** a brand‑new workbook to avoid cache collisions.'
  - name: '**Copies** the range from source to destination, preserving the pivot definition.'
    text: '**Copies** the range from source to destination, preserving the pivot definition.'
  - name: '**Saves** the result as `dest.xlsx`.'
    text: '**Saves** the result as `dest.xlsx`.'
  type: HowTo
tags:
- Java
- Aspose.Cells
- Excel automation
- Pivot tables
title: كيفية نسخ جداول Pivot بين ملفات Excel باستخدام Java
url: /ar/java/excel-pivot-tables/how-to-copy-pivot-tables-between-excel-workbooks-in-java/
---

# كيفية نسخ جداول Pivot بين دفاتر Excel في Java

إذا كنت بحاجة إلى **how to copy pivot** جداول من دفتر عمل إلى آخر، فإن هذا الدليل يقدم لك حلاً كاملاً وجاهزًا للتنفيذ. سواءً كنت تبني محرك تقارير أو تقوم بأتمتة تجميع البيانات، سترى بالضبط كيفية تكرار جدول Pivot دون فقدان تعريفه أو تنسيقه.

نسخ جدول Pivot هو أكثر من مجرد نقل الخلايا الخام؛ يجب عليك الحفاظ على ذاكرة التخزين المؤقت للـ Pivot والنطاق الأساسي. في الخطوات أدناه سنقوم بـ **duplicate pivot table** الكائنات، **define pivot table range**، و **copy range between workbooks** باستخدام مكتبة Aspose.Cells for Java.

## ما ستحتاجه

- Java 17 أو أحدث (الكود يُترجم أيضًا مع JDK 8+)
- Aspose.Cells for Java (الإصدار 23.10 أو أحدث) – أضف تبعية Maven الموضحة في كتلة الشيفرة الأولى
- ملفّان Excel: دفتر عمل مصدر يحتوي على جدول Pivot ودفتر عمل هدف فارغ (الدليل ينشئ الهدف تلقائيًا)

## الخطوة 1: إضافة Aspose.Cells إلى مشروعك

```xml
<!-- pom.xml -->
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-cells</artifactId>
    <version>23.10</version>
</dependency>
```

إضافة التبعية تجعل الفئات `Workbook` و `Worksheet` و `Range` متاحة. بعد انتهاء عملية البناء، يمكنك البدء بكتابة كود Java الذي **how to copy pivot** البيانات.

## الخطوة 2: تحميل دفتر العمل المصدر وتحديد نطاق جدول Pivot

```java
import com.aspose.cells.*;

public class PivotCopyDemo {
    public static void main(String[] args) throws Exception {

        // Load the source workbook that already contains a pivot table
        Workbook sourceWorkbook = new Workbook("YOUR_DIRECTORY/source.xlsx");

        // Get the first worksheet (adjust the index if your pivot lives elsewhere)
        Worksheet sourceWorksheet = sourceWorkbook.getWorksheets().get(0);

        // Define the range that encloses the entire pivot table.
        // This is the essential part of "define pivot table range".
        Range pivotRange = sourceWorksheet.getCells().createRange("A1:G20");

        // -------------------------------------------------------------
        // From here we will duplicate the pivot table into a new workbook.
        // -------------------------------------------------------------
```

**Why we define the range**: Aspose.Cells يعامل جدول Pivot كمجموعة خلايا مجمعة. من خلال إنشاء `Range` يغطي الـ Pivot صراحةً، نضمن أن ذاكرة التخزين المؤقت وإعدادات الحقول تنتقل مع البيانات. تخطي هذه الخطوة غالبًا ما ينتج نسخة عادية من القيم، مما يُبطل هدف عمليات **duplicate excel pivot**.

## الخطوة 3: إنشاء دفتر العمل الهدف

```java
        // Create an empty workbook that will receive the copied pivot
        Workbook destinationWorkbook = new Workbook();
        Worksheet destinationWorksheet = destinationWorkbook.getWorksheets().get(0);
```

إنشاء دفتر عمل جديد يضمن أن الهدف لا يحتوي بالفعل على ذاكرة تخزين مؤقت للـ Pivot متعارضة. هذا النهج هو الأكثر أمانًا لإنشاء كائنات **duplicate pivot table**.

## الخطوة 4: نسخ النطاق المحدد – جوهر "copy range between workbooks"

```java
        // Perform the actual copy. The source range includes the pivot definition.
        destinationWorksheet.getCells().copyRange(
                pivotRange,
                destinationWorksheet.getCells().createRange("A1")
        );

        // Save the new workbook
        destinationWorkbook.save("YOUR_DIRECTORY/dest.xlsx");
    }
}
```

طريقة `copyRange` تنسخ كل ما داخل `pivotRange`، بما في ذلك ذاكرة التخزين المؤقت للـ Pivot، إعدادات الحقول، والتنسيق. بعد هذا الاستدعاء، يحتوي دفتر العمل الهدف على **duplicate excel pivot** يتصرف تمامًا مثل الأصلي.

### ما يفعله الكود خطوة بخطوة

1. **Loads** ملف المصدر (`source.xlsx`).  
2. **Defines** المنطقة الدقيقة التي تحتوي على الـ Pivot (`A1:G20`).  
3. **Creates** دفتر عمل جديد لتجنب تصادم الذاكرة المؤقتة.  
4. **Copies** النطاق من المصدر إلى الهدف، مع الحفاظ على تعريف الـ Pivot.  
5. **Saves** النتيجة كـ `dest.xlsx`.

## الخطوة 5: التحقق من الـ Pivot المكرر

افتح `dest.xlsx` في Excel:

- يظهر جدول Pivot في الخلية `A1` من الورقة الأولى.  
- تحديث الـ Pivot يظهر نفس مصدر البيانات كما في الأصلي.  
- التنسيق (عرض الأعمدة، تنسيقات الأرقام) سليم.

إذا كنت بحاجة إلى نسخ عدة جداول Pivot، كرّر **Step 2** مع عناوين النطاق المناسبة واستدعِ `copyRange` لكل واحدة.

## معالجة الحالات الحدية الشائعة

| Situation | How to address it |
|-----------|-------------------|
| **Pivot يستخدم مصدر بيانات خارجي** | بعد النسخ، استدعِ `pivotTable.refresh()` لإعادة إنشاء الرابط، أو اضبط مصدر البيانات يدويًا باستخدام `pivotTable.setDataSource("Sheet1!A1:D100")`. |
| **عدة أوراق عمل تحتوي على جداول Pivot ذات صلة** | أنشئ ورقة عمل هدف لكل ورقة مصدر، ثم انسخ النطاق إلى الورقة المطابقة. |
| **الحفاظ على مقاطع التصفية أو المخططات الزمنية** | مقاطع التصفية هي كائنات منفصلة؛ انسخها باستخدام `destinationWorksheet.getShapes().addCopy(sourceWorksheet.getShapes().get(i))`. |
| **دفاتر عمل كبيرة ( > 10 ميغابايت )** | استخدم `WorkbookSettings.setMemorySetting(MemorySetting.MEMORY_PREFERENCE)` قبل التحميل لتقليل ضغط الذاكرة. |

هذه التغييرات تحافظ على منطق **duplicate excel pivot** الخاص بك قويًا عبر السيناريوهات الواقعية.

## نصيحة احترافية: استخدم النطاقات المسماة للنسخ المستقبلي

بدلاً من كتابة `"A1:G20"` صراحةً، عرّف نطاقًا مسمىً في دفتر العمل المصدر (مثلاً `PivotArea`). ثم استرجعه باستخدام:

```java
Name pivotName = sourceWorkbook.getWorksheets().getNames().get("PivotArea");
Range pivotRange = pivotName.getRange();
```

النطاقات المسماة تتكيف تلقائيًا إذا توسّع الـ Pivot، لذا يظل سكريبت **how to copy pivot** صالحًا دون تعديل الكود.

## مثال كامل قابل للتنفيذ

```java
import com.aspose.cells.*;

public class PivotCopyDemo {
    public static void main(String[] args) throws Exception {

        // 1️⃣ Load the source workbook containing the pivot table
        Workbook sourceWorkbook = new Workbook("YOUR_DIRECTORY/source.xlsx");
        Worksheet sourceWorksheet = sourceWorkbook.getWorksheets().get(0);

        // 2️⃣ Define the range that includes the pivot table (define pivot table range)
        Range pivotRange = sourceWorksheet.getCells().createRange("A1:G20");

        // 3️⃣ Create a fresh destination workbook
        Workbook destinationWorkbook = new Workbook();
        Worksheet destinationWorksheet = destinationWorkbook.getWorksheets().get(0);

        // 4️⃣ Copy the defined range – this is the core of copy range between workbooks
        destinationWorksheet.getCells().copyRange(
                pivotRange,
                destinationWorksheet.getCells().createRange("A1")
        );

        // 5️⃣ Save the result
        destinationWorkbook.save("YOUR_DIRECTORY/dest.xlsx");

        System.out.println("Pivot table successfully duplicated!");
    }
}
```

تشغيل البرنامج يطبع *“Pivot table successfully duplicated!”* وينتج `dest.xlsx` بنسخة مطابقة تمامًا من الـ Pivot الأصلي. هذا المقتطف الكامل يلبي المتطلب **how to copy pivot** دون الحاجة إلى أي سكريبتات خارجية.

## الخلاصة

أنت الآن تعرف **how to copy pivot** جداول بين دفاتر Excel في Java. من خلال **defining the pivot table range**، واستخدام **copy range between workbooks**، وحفظ النتيجة، ستحصل على سير عمل **duplicate pivot table** موثوق. من هنا يمكنك:

- توسيع السكريبت للتعامل مع عدة جداول Pivot أو أوراق عمل.  
- دمج نسخ مقاطع التصفية لتفاعلية أغنى.  
- أتمتة العملية في مهمة دفعة تجمع العشرات من التقارير.

لا تتردد في تجربة التغييرات المذكورة، ومشاركة قصص نجاحك في التعليقات. برمجة سعيدة!

## ما الذي يجب أن تتعلمه بعد ذلك؟

الدروس التالية تغطي مواضيع ذات صلة وثيقة تبني على التقنيات المعروضة في هذا الدليل. كل مصدر يتضمن أمثلة شيفرة كاملة مع شروحات خطوة بخطوة لمساعدتك على إتقان ميزات API إضافية واستكشاف أساليب تنفيذ بديلة في مشاريعك.

- [Copy Pivot Table Between Workbooks – Step‑by‑Step Java Guide](/cells/english/java/excel-pivot-tables/copy-pivot-table-between-workbooks-step-by-step-java-guide/)
- [How to duplicate pivot tables using Aspose.Cells Java](/cells/english/java/excel-pivot-tables/how-to-duplicate-pivot-tables-using-aspose-cells-java/)
- [How to copy a pivot table between worksheets in Java](/cells/english/java/excel-pivot-tables/how-to-copy-a-pivot-table-between-worksheets-in-java/)