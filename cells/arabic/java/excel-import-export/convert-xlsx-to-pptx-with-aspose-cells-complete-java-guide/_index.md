---
category: general
date: 2026-11-28
description: تحويل xlsx إلى pptx باستخدام Aspose.Cells في Java. تعلم كيفية حفظ Excel
  كـ PowerPoint، وتصدير المخطط إلى PowerPoint، والحفاظ على قابلية تعديل المخططات.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- convert xlsx to pptx
- save excel as powerpoint
- export chart to powerpoint
- how to export excel to pptx
- save workbook as pptx
language: ar
lastmod: 2026-11-28
og_description: تحويل xlsx إلى pptx باستخدام Aspose.Cells. يوضح لك هذا الدليل كيفية
  حفظ Excel كـ PowerPoint، وتصدير المخطط إلى PowerPoint، والحفاظ على إمكانية تحرير
  المخطط.
og_image_alt: Diagram illustrating the convert xlsx to pptx workflow in a Java IDE
og_title: تحويل xlsx إلى pptx باستخدام Aspose.Cells – دليل Java خطوة بخطوة
schemas:
- author: Aspose
  dateModified: '2026-11-28'
  description: Convert xlsx to pptx using Aspose.Cells in Java. Learn how to save
    Excel as PowerPoint, export chart to PowerPoint, and keep charts editable.
  headline: Convert xlsx to pptx with Aspose.Cells – complete Java guide
  type: TechArticle
- description: Convert xlsx to pptx using Aspose.Cells in Java. Learn how to save
    Excel as PowerPoint, export chart to PowerPoint, and keep charts editable.
  name: Convert xlsx to pptx with Aspose.Cells – complete Java guide
  steps:
  - name: Maven
    text: '```xml <dependency> <groupId>com.aspose</groupId> <artifactId>aspose-cells</artifactId>
      <version>24.9</version> <!-- Use the latest stable version --> </dependency>
      ```'
  - name: Gradle
    text: '```groovy implementation ''com.aspose:aspose-cells:24.9'' ```'
  - name: Can I convert a workbook with multiple worksheets?
    text: Yes. Each worksheet becomes a separate slide. If a sheet has no chart, Aspose.Cells
      adds a blank slide, which you can later delete manually or programmatically.
  - name: What about password‑protected workbooks?
    text: 'Load the workbook with a password:'
  - name: Do I need a license for large files?
    text: The evaluation version works for files up to 5 MB. For production workloads,
      obtain a commercial license to remove size limits and watermarks.
  - name: How to keep original column widths in PowerPoint?
    text: Use `PptxSaveOptions.setPreserveColumnWidths(true)`. This ensures that any
      data tables embedded in the slide keep the same visual layout as in Excel.
  type: HowTo
tags:
- Aspose.Cells
- Java
- Excel‑to‑PowerPoint
- chart export
title: تحويل xlsx إلى pptx باستخدام Aspose.Cells – دليل Java الكامل
url: /ar/java/excel-import-export/convert-xlsx-to-pptx-with-aspose-cells-complete-java-guide/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# تحويل xlsx إلى pptx باستخدام Aspose.Cells – دليل Java كامل

إذا كنت بحاجة إلى **convert xlsx to pptx** مع الحفاظ على المخططات القابلة للتحرير، فإن هذا الدليل يوضح لك بالضبط كيفية ذلك. باستخدام Aspose.Cells for Java يمكنك **save Excel as PowerPoint** بسطر واحد من الشيفرة، مما يجعل المخطط وأي كائنات OLE مدمجة قابلة للتحرير بالكامل في PowerPoint.

سنستعرض العملية بالكامل — من إضافة المكتبة إلى مشروعك، تحميل المصنف، وأخيرًا تصديره كملف PPTX. في النهاية ستتمكن من **export chart to PowerPoint** والحفاظ على التفاعلية الأصلية.

## ما ستحتاجه

- Java 17 أو أحدث (الكود يعمل مع Java 8+ أيضاً)  
- Maven أو Gradle لإدارة الاعتمادات (اختياري لكن يُنصح به)  
- ملف Excel (`.xlsx`) يحتوي على مخطط واحد على الأقل أو كائن OLE  
- ترخيص Aspose.Cells for Java (الإصدار التجريبي المجاني يكفي للاختبار)  

> **نصيحة احترافية:** إذا كنت تخطط لتشغيل هذا على خادم CI، احفظ ملف الترخيص في موقع آمن وحمّله برمجياً لتجنب علامات مائية التقييم.

## الخطوة 1: إضافة Aspose.Cells إلى مشروعك

### Maven

```xml
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-cells</artifactId>
    <version>24.9</version> <!-- Use the latest stable version -->
</dependency>
```

### Gradle

```groovy
implementation 'com.aspose:aspose-cells:24.9'
```

إضافة الاعتمادية تجعل فئات `Workbook` و `SaveFormat` متاحة، وهي ضرورية لعملية **convert xlsx to pptx**.

## الخطوة 2: تحميل مصنف Excel الذي يحتوي على المخطط

```java
import com.aspose.cells.*;

public class EditableChartToPptx {
    public static void main(String[] args) throws Exception {
        // Load the .xlsx file that holds the chart and any embedded OLE objects
        Workbook workbook = new Workbook("YOUR_DIRECTORY/ChartWithOle.xlsx");
```

*لماذا هذا مهم:*  
كائن `Workbook` يمثل ملف Excel بالكامل في الذاكرة. عندما يتضمن الملف مخططًا، تتعامل Aspose.Cells مع المخطط ككائن رسم أصلي، يمكن لاحقًا ربطه بشكل شريحة PowerPoint.

## الخطوة 3: (اختياري) تكوين خيارات الحفظ

لأغلب السيناريوهات لا تحتاج إلى خيارات خاصة — Aspose.Cells يحتفظ بالمخطط قابلاً للتحرير تلقائيًا. إذا أردت التحكم في جودة الصورة أو حجم الشريحة، يمكنك استخدام `PptxSaveOptions`:

```java
        // Optional: fine‑tune the PPTX output
        PptxSaveOptions options = new PptxSaveOptions();
        options.setSlideSize(PptxSaveOptions.SlideSize.A4); // example: set slide size to A4
        // No need to set anything else for editability
```

ترك الخيارات دون تحديد يعمل بشكل مثالي لتحويل **save workbook as pptx** بسيط.

## الخطوة 4: حفظ المصنف كملف PPTX

```java
        // Save the workbook as PowerPoint; charts and OLE objects stay editable
        workbook.save("YOUR_DIRECTORY/ChartEditable.pptx", SaveFormat.PPTX);
    }
}
```

*شرح:*  
`SaveFormat.PPTX` يخبر Aspose.Cells بإنشاء عرض تقديمي PowerPoint. داخليًا تقوم المكتبة بتحويل كل ورقة عمل Excel إلى شريحة وتربط المخططات بكائنات مخطط PowerPoint، مع الحفاظ على قابلية تحريرها. هذا هو جوهر **how to export excel to pptx**.

## الخطوة 5: التحقق من النتيجة

1. افتح `ChartEditable.pptx` في Microsoft PowerPoint.  
2. انقر على المخطط – يجب أن ترى واجهة تحرير مخطط PowerPoint الأصلية (سلسلة البيانات، المحاور، إلخ).  
3. إذا كان المصنف يحتوي على كائن OLE مدمج (مثل ملف Excel آخر)، انقر مزدوجًا عليه؛ سيقوم PowerPoint بفتح المحرر المدمج.

إذا ظهر المخطط كصورة ثابتة، تحقق مرة أخرى من أنك استخدمت أحدث نسخة من Aspose.Cells وأن ملف Excel المصدر يحتوي فعليًا على كائن مخطط، وليس صورة.

## أسئلة شائعة وحالات خاصة

### هل يمكنني تحويل مصنف يحتوي على عدة أوراق عمل؟

نعم. كل ورقة عمل تصبح شريحة منفصلة. إذا لم تحتوي الورقة على مخطط، تضيف Aspose.Cells شريحة فارغة، يمكنك حذفها لاحقًا يدويًا أو برمجيًا.

### ماذا عن المصنفات المحمية بكلمة مرور؟

حمّل المصنف باستخدام كلمة مرور:

```java
LoadOptions loadOptions = new LoadOptions(LoadFormat.XLSX);
loadOptions.setPassword("mySecret");
Workbook protectedWb = new Workbook("Protected.xlsx", loadOptions);
```

ثم احفظ كـ PPTX كما هو موضح سابقًا. كلمة المرور **لا** تؤثر على قابلية تحرير المخططات في ملف PowerPoint الناتج.

### هل أحتاج إلى ترخيص للملفات الكبيرة؟

الإصدار التجريبي يعمل للملفات حتى 5 ميغابايت. لأعباء الإنتاج، احصل على ترخيص تجاري لإزالة حدود الحجم والعلامات المائية.

### كيف أحافظ على عرض الأعمدة الأصلي في PowerPoint؟

استخدم `PptxSaveOptions.setPreserveColumnWidths(true)`. يضمن ذلك أن أي جداول بيانات مدمجة في الشريحة تحتفظ بنفس التخطيط البصري كما في Excel.

## مثال كامل يعمل

```java
import com.aspose.cells.*;

public class EditableChartToPptx {
    public static void main(String[] args) throws Exception {
        // 1️⃣ Load the workbook that contains the chart and any OLE objects
        Workbook workbook = new Workbook("YOUR_DIRECTORY/ChartWithOle.xlsx");

        // 2️⃣ (Optional) Set PPTX-specific options – not required for editability
        PptxSaveOptions options = new PptxSaveOptions();
        options.setPreserveColumnWidths(true); // keep table layout if needed

        // 3️⃣ Save the workbook as a PowerPoint presentation
        workbook.save("YOUR_DIRECTORY/ChartEditable.pptx", SaveFormat.PPTX);
        // The resulting PPTX keeps the chart fully editable
    }
}
```

**الناتج المتوقع:** ملف باسم `ChartEditable.pptx` يظهر في `YOUR_DIRECTORY`. فتحه في PowerPoint يعرض كل ورقة عمل كشريحة، مع أي مخطط يتم عرضه ككائن مخطط PowerPoint قابل للتحرير.

## الخلاصة

أنت الآن تعرف كيف **convert xlsx to pptx** باستخدام Aspose.Cells for Java، مع الحفاظ على المخططات وكائنات OLE قابلة للتحرير بالكامل. هذه الطريقة هي الأكثر موثوقية لـ **save Excel as PowerPoint**، كما أنها تجيب على السؤال الشائع **how to export excel to pptx**.

بعد ذلك، استكشف المواضيع ذات الصلة مثل **export chart to PowerPoint** مع سمات مخصصة، أو أتمتة تحويلات جماعية لعدة مصنفات باستخدام النمط نفسه. جرب `PptxSaveOptions` لضبط حجم الشريحة، جودة الصورة، والتخطيط، وستحصل على خط أنابيب جاهز للإنتاج لتحويلات Excel‑to‑PowerPoint.

## ما الذي يجب أن تتعلمه بعد ذلك؟

الدروس التالية تغطي مواضيع ذات صلة وثيقة تبني على التقنيات الموضحة في هذا الدليل. كل مورد يتضمن أمثلة شيفرة كاملة مع شروحات خطوة بخطوة لمساعدتك على إتقان ميزات API إضافية واستكشاف أساليب تنفيذ بديلة في مشاريعك.

- [كيفية حفظ PPTX من Excel – دليل كامل لتصدير ورقة Excel إلى PowerPoint](/cells/english/java/integration-interoperability/how-to-save-pptx-from-excel-complete-guide-to-export-excel-s/)
- [كيفية تحويل Excel إلى PowerPoint باستخدام Aspose.Cells for Java](/cells/english/java/integration-interoperability/how-to-convert-excel-to-powerpoint-with-aspose-cells-for-jav/)
- [كيفية تصدير ورقة Excel إلى PowerPoint باستخدام Aspose.Cells في Java](/cells/english/java/excel-import-export/how-to-export-excel-sheet-to-powerpoint-with-aspose-cells-in/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}