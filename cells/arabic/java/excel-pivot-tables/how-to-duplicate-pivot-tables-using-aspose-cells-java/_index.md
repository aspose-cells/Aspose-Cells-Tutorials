---
category: general
date: 2026-12-02
description: كيفية تكرار جداول Pivot في Excel باستخدام Aspose.Cells Java. تعلّم كيفية
  نسخ الصفوف، الحفاظ على الجداول المحورية، وحفظ المصنف بكفاءة.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to duplicate pivot
- how to copy rows
- copy rows excel workbook
- copy rows with pivot
- aspose.cells copy rows
language: ar
lastmod: 2026-12-02
og_description: كيفية تكرار جداول المحور باستخدام Aspose.Cells Java. اتبع هذا الدليل
  خطوة بخطوة لنسخ الصفوف، والحفاظ على جدول المحور دون تغيير، وحفظ المصنف.
og_image_alt: Screenshot showing how to duplicate pivot tables by copying rows in
  an Excel workbook
og_title: تكرار جداول المحور في Excel باستخدام Aspose.Cells Java
schemas:
- author: Aspose
  dateModified: '2026-12-02'
  description: How to duplicate pivot tables in Excel with Aspose.Cells Java. Learn
    how to copy rows, preserve pivots, and save the workbook efficiently.
  headline: How to duplicate pivot tables using Aspose.Cells Java
  type: TechArticle
- description: How to duplicate pivot tables in Excel with Aspose.Cells Java. Learn
    how to copy rows, preserve pivots, and save the workbook efficiently.
  name: How to duplicate pivot tables using Aspose.Cells Java
  steps:
  - name: Common variations
    text: '| Variation | Code snippet | When to use | |-----------|--------------|-------------|
      | Copy a different range | `worksheet.getCells().copyRows(5, 10, 50);` | When
      the pivot starts at a later row. | | Preserve original formatting only | `CopyOptions
      options = new CopyOptions(); options.setPasteType('
  - name: 1. Multiple pivot tables on the same sheet
    text: 'If the source range includes more than one pivot, `copyRows` duplicates
      **all** pivots in that range. To copy a single pivot, isolate its range first:'
  - name: 2. Large workbooks
    text: Copying thousands of rows can consume memory. Use `Workbook.setMemorySetting(MemorySetting.MEMORY_PREFERENCE)`
      to let Aspose.Cells work in a low‑memory mode.
  - name: 3. Preserving formulas that reference the original pivot
    text: 'Formulas that point to the original pivot remain unchanged. If you need
      them to reference the new pivot, adjust the formulas after copying:'
  - name: 4. When the pivot uses an external data source
    text: The duplicated pivot continues to use the same external connection. Ensure
      the connection is still valid, or recreate it using `PivotTable.setDataSource()`.
  - name: 5. Copying rows without a pivot
    text: If the source range does **not** contain a pivot, `copyRows` behaves like
      a normal row copy. This is useful when you want to **copy rows excel workbook**
      for other purposes, such as moving header rows.
  type: HowTo
- questions:
  - answer: Yes. By default Aspose.Cells copies values, formulas, formats, and merged
      cells. Use `CopyOptions` to change this behavior.
    question: Does `copyRows` also copy cell styles?
  - answer: Not directly with `copyRows`. Instead, copy the range to a `Range` object
      and then use `range.copy(anotherWorksheet.getCells())`.
    question: Can I copy rows to a different worksheet?
  - answer: 'The method overwrites existing rows starting at the destination index.
      Clear the target rows first if you need to preserve them. ## Conclusion You
      now know **how to duplicate pivot** tables in an Excel workbook by using Aspose.Cells
      Java’s `copyRows` method {{< /blocks/products/pf/tutorial-page-sect'
    question: What if the destination row already contains data?
  type: FAQPage
tags:
- Aspose.Cells
- Java
- Excel automation
- Pivot tables
title: كيفية تكرار جداول المحور باستخدام Aspose.Cells Java
url: /ar/java/excel-pivot-tables/how-to-duplicate-pivot-tables-using-aspose-cells-java/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# كيفية تكرار جداول Pivot باستخدام Aspose.Cells Java

إذا كنت بحاجة إلى **كيفية تكرار Pivot** في مصنف Excel، فإن هذا الدليل يوضح لك حلاً كاملاً وجاهزًا للتنفيذ. عن طريق نسخ الصفوف التي تحتوي على Pivot الأصلي، يقوم Aspose.Cells تلقائيًا بإنشاء Pivot مكرر في الموقع الجديد، مع الحفاظ على جميع اتصالات البيانات والتنسيق.

نسخ الصفوف في Excel قد يكون صعبًا عندما تكون هناك جدول Pivot، لكن Aspose.Cells يتعامل مع منطق النطاق الأساسي نيابةً عنك. في الأقسام أدناه سترى كيفية **كيفية نسخ الصفوف**، الحفاظ على Pivot دون تغيير، وحفظ الملف المعدل — كل ذلك باستخدام كود Java بسيط.

## المتطلبات المسبقة

- Java 17 (أو أحدث) مثبت ومُعد في بيئة التطوير المتكاملة (IDE) الخاصة بك.
- Aspose.Cells for Java 23.9 أو أحدث. يمكنك الحصول عليه من [موقع Aspose](https://purchase.aspose.com/).
- مصنف Excel (`input.xlsx`) يحتوي على جدول Pivot واحد على الأقل في ورقة العمل الأولى.
- إلمام أساسي بهيكل مشروع Java وإدارة الاعتمادات باستخدام Maven/Gradle.

## الخطوة 1: تحميل المصنف الذي يحتوي على جدول Pivot

العملية الأولى هي فتح المصنف المصدر. يقوم Aspose.Cells بقراءة الملف إلى كائن `Workbook`، مما يمنحك الوصول إلى كل ورقة عمل، خلية، وجدول Pivot.

```java
import com.aspose.cells.*;

public class CopyPivotTableTutorial {
    public static void main(String[] args) throws Exception {
        // Load the workbook that contains the pivot table
        Workbook workbook = new Workbook("YOUR_DIRECTORY/input.xlsx");
```

**لماذا هذا مهم:** تحميل الملف يُنشئ تمثيلًا في الذاكرة، لذا تُجرى العمليات اللاحقة مثل **نسخ الصفوف مع Pivot** دون تعديل الملف الأصلي على القرص.

## الخطوة 2: الوصول إلى ورقة العمل التي يتواجد فيها Pivot

معظم المصنفات تضع Pivot في الورقة الأولى، لكن يمكنك اختيار أي ورقة باستخدام الفهرس أو الاسم. هنا نأخذ ورقة العمل الأولى (`0`‑based index).

```java
        // Access the first worksheet where the pivot table resides
        Worksheet worksheet = workbook.getWorksheets().get(0);
```

**نصيحة:** إذا كان لديك عدة جداول Pivot، استخدم `worksheet.getPivotTables().get(index)` لاستهداف جدول محدد قبل نسخ الصفوف.

## الخطوة 3: نسخ الصفوف 0‑20 للبدء عند الصف 30 (تكرار Pivot)

طريقة `copyRows` تنسخ كتلة كاملة من الصفوف، بما في ذلك أي جداول Pivot مدمجة. الاستدعاء أدناه ينسخ الصفوف 0‑20 ويُدرج النسخة المكررة بدءًا من الصف 30.

```java
        // Copy rows 0‑20 to start at row 30.
        // This range copy also duplicates the pivot table within the new area.
        worksheet.getCells().copyRows(0, 20, 30);
```

**كيف يعمل:**  
- `firstRow` = 0 – فهرس أول صف للنسخ (صفر‑مؤشر).  
- `totalRows` = 20 – عدد الصفوف التي سيتم نسخها.  
- `newRowIndex` = 30 – صف البداية في الوجهة.  

نظرًا لأن النطاق المصدر يحتوي على Pivot، يقوم Aspose.Cells تلقائيًا بإنشاء تعريف Pivot جديد في النطاق الوجهة. هذا هو جوهر **كيفية تكرار Pivot** دون الحاجة إلى إعادة إنشاء ذاكرة التخزين المؤقت للـ Pivot يدويًا.

### تنويعات شائعة

| التنويعة | مقتطف الكود | متى يُستخدم |
|-----------|--------------|-------------|
| نسخ نطاق مختلف | `worksheet.getCells().copyRows(5, 10, 50);` | عندما يبدأ Pivot في صف لاحق. |
| الحفاظ على التنسيق الأصلي فقط | `CopyOptions options = new CopyOptions(); options.setPasteType(PasteType.ALL); worksheet.getCells().copyRows(0, 20, 30, options);` | إذا كنت بحاجة إلى تحكم دقيق فيما يتم نسخه. |
| تكرار عدة جداول Pivot | Loop over `worksheet.getPivotTables()` and call `copyRows` for each pivot’s range. | مصنفات تحتوي على عدة جداول Pivot في نفس الورقة. |

## الخطوة 4: حفظ المصنف المعدل

بعد عملية النسخ، اكتب المصنف مرة أخرى إلى القرص. يمكنك استبدال الملف الأصلي أو إنشاء ملف جديد.

```java
        // Save the modified workbook with the copied pivot table
        workbook.save("YOUR_DIRECTORY/output.xlsx");
    }
}
```

**التحقق من النتيجة:** افتح `output.xlsx` في Excel. سترى جدول Pivot الأصلي غير متغير، بالإضافة إلى Pivot ثانٍ يبدأ عند الصف 31 (نظرًا لأن الفهارس صفر‑مؤشر، الصف 30 هو الصف الـ31). جميع حقول البيانات، الفلاتر، والعناصر المحسوبة محفوظة.

## مثال كامل قابل للتنفيذ

بجمع الأجزاء معًا، إليك البرنامج الكامل الذي يمكنك لصقه في فئة Java وتشغيله فورًا:

```java
import com.aspose.cells.*;

public class CopyPivotTableTutorial {
    public static void main(String[] args) throws Exception {
        // 1️⃣ Load the workbook that contains the pivot table
        Workbook workbook = new Workbook("YOUR_DIRECTORY/input.xlsx");

        // 2️⃣ Access the first worksheet where the pivot table resides
        Worksheet worksheet = workbook.getWorksheets().get(0);

        // 3️⃣ Copy rows 0‑20 to start at row 30.
        //    This duplicates the pivot table together with its data.
        worksheet.getCells().copyRows(0, 20, 30);

        // 4️⃣ Save the modified workbook with the copied pivot table
        workbook.save("YOUR_DIRECTORY/output.xlsx");
    }
}
```

**الناتج المتوقع:**  
- يحتوي `output.xlsx` على Pivot الأصلي في موقعه الأصلي.  
- يظهر Pivot ثانٍ يبدأ عند الصف 31، مكررًا التخطيط ومصدر البيانات الأصلي.

يمكنك الآن استخدام Pivot المكرر للتحليل المقارن، إعداد تقارير لفترات زمنية مختلفة، أو ببساطة كنسخة احتياطية.

## الحالات الخاصة ونصائح الممارسات الأفضل

### 1. عدة جداول Pivot في نفس الورقة

إذا كان النطاق المصدر يحتوي على أكثر من Pivot واحد، فإن `copyRows` يكرر **جميع** الـ Pivot في ذلك النطاق. لنسخ Pivot واحد فقط، عزل نطاقه أولاً:

```java
int pivotStart = worksheet.getPivotTables().get(0).getRow();
int pivotRows = worksheet.getPivotTables().get(0).getRowCount();
worksheet.getCells().copyRows(pivotStart, pivotRows, newRow);
```

### 2. المصنفات الكبيرة

نسخ آلاف الصفوف قد يستهلك الذاكرة. استخدم `Workbook.setMemorySetting(MemorySetting.MEMORY_PREFERENCE)` للسماح لـ Aspose.Cells بالعمل في وضع منخفض الذاكرة.

### 3. الحفاظ على الصيغ التي تشير إلى Pivot الأصلي

الصيغ التي تشير إلى Pivot الأصلي تظل دون تغيير. إذا كنت بحاجة إلى أن تشير إلى Pivot الجديد، عدل الصيغ بعد النسخ:

```java
worksheet.getCells().replace("\\$A\\$1", "$A$31", new ReplaceOptions(ReplaceOptions.REGEX));
```

### 4. عندما يستخدم Pivot مصدر بيانات خارجي

يستمر Pivot المكرر في استخدام نفس الاتصال الخارجي. تأكد من أن الاتصال لا يزال صالحًا، أو أعد إنشائه باستخدام `PivotTable.setDataSource()`.

### 5. نسخ الصفوف بدون Pivot

إذا كان النطاق المصدر **لا** يحتوي على Pivot، فإن `copyRows` يتصرف كنسخ صفوف عادي. هذا مفيد عندما تريد **نسخ الصفوف في مصنف Excel** لأغراض أخرى، مثل نقل صفوف العناوين.

## الأسئلة المتكررة

**س: هل `copyRows` ينسخ أيضًا أنماط الخلايا؟**  
ج: نعم. بشكل افتراضي يقوم Aspose.Cells بنسخ القيم، الصيغ، التنسيقات، والخلايا المدمجة. استخدم `CopyOptions` لتغيير هذا السلوك.

**س: هل يمكنني نسخ الصفوف إلى ورقة عمل مختلفة؟**  
ج: ليس مباشرة باستخدام `copyRows`. بدلاً من ذلك، انسخ النطاق إلى كائن `Range` ثم استخدم `range.copy(anotherWorksheet.getCells())`.

**س: ماذا لو كان الصف الوجهة يحتوي بالفعل على بيانات؟**  
ج: الطريقة تستبدل الصفوف الموجودة بدءًا من فهرس الوجهة. امسح الصفوف المستهدفة أولاً إذا كنت بحاجة إلى الحفاظ عليها.

## الخلاصة

أنت الآن تعرف **كيفية تكرار جداول Pivot** في مصنف Excel باستخدام طريقة `copyRows` في Aspose.Cells for Java

## ماذا يجب أن تتعلم بعد ذلك؟

الدروس التالية تغطي مواضيع ذات صلة وثيقة تبني على التقنيات الموضحة في هذا الدليل. كل مورد يتضمن أمثلة كود كاملة مع شروحات خطوة بخطوة لمساعدتك على إتقان ميزات API إضافية واستكشاف أساليب تنفيذ بديلة في مشاريعك.

- [كيفية نسخ جدول Pivot في Java باستخدام Aspose.Cells – دليل خطوة بخطوة](/cells/english/java/excel-pivot-tables/how-to-copy-pivot-table-in-java-with-aspose-cells-step-by-st/)
- [كيفية نسخ جداول Pivot بين مصنفات Excel في Java](/cells/english/java/excel-pivot-tables/how-to-copy-pivot-tables-between-excel-workbooks-in-java/)
- [كيفية إنشاء جداول Pivot في Excel باستخدام Aspose.Cells for Java&#58; دليل شامل](/cells/english/java/data-analysis/create-pivot-tables-excel-aspose-cells-java/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}