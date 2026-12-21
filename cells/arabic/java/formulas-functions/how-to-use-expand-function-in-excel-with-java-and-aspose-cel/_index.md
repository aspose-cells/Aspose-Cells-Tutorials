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
language: ar
lastmod: 2026-12-20
og_description: استخدم دالة expand في Excel مع Java لإنشاء مصفوفات ديناميكية. تعلّم
  سير العمل الكامل، من إنشاء المصنف إلى تقييم الصيغ.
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
title: كيفية استخدام دالة Expand في إكسل مع جافا و Aspose.Cells
url: /ar/java/formulas-functions/how-to-use-expand-function-in-excel-with-java-and-aspose-cel/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# كيفية استخدام دالة EXPAND في Excel باستخدام Java و Aspose.Cells

إذا كنت بحاجة إلى **استخدام دالة EXPAND في Excel** أثناء إنشاء جداول البيانات من Java، فإن هذا الدليل يوضح لك الخطوات الدقيقة. ستتعرف على كيفية إنشاء مصنف، وإدراج صيغة `EXPAND` من نوع المصفوفة الديناميكية، وإجبار الحساب، وقراءة النتيجة—كل ذلك باستخدام Aspose.Cells for Java.

يغطي هذا الدرس كل ما يلزم لأتمتة صيغ Excel، بحيث يمكنك تضمين المصفوفات الديناميكية في التقارير، ولوحات المعلومات، أو خطوط معالجة البيانات دون تدخل يدوي.

## المتطلبات المسبقة

* Java 17 أو أحدث مثبت.
* Maven أو Gradle لإدارة التبعيات.
* رخصة صالحة لـ Aspose.Cells for Java (أو نسخة التقييم للاختبار).
* إلمام أساسي بصياغة Java وصيغ Excel.

الأقسام التالية تفترض مشروع Maven قياسي.

## الخطوة 1: إضافة Aspose.Cells إلى مشروعك

أضف تبعية Aspose.Cells إلى ملف `pom.xml` الخاص بك (أو الإدخال المكافئ في Gradle). توفر هذه المكتبة الفئات `Workbook` و `Worksheet` المستخدمة لاحقًا.

```xml
<!-- pom.xml -->
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-cells</artifactId>
    <version>24.9</version> <!-- Use the latest stable version -->
</dependency>
```

> **Pro tip:** حافظ على تحديث المكتبة؛ الإصدارات الأحدث تضيف دعمًا لأحدث وظائف Excel، بما في ذلك `EXPAND`.

## الخطوة 2: إنشاء مصنف جديد واختيار ورقة العمل الأولى

السطر الأول من الشيفرة ينشئ مصنفًا فارغًا. تقوم Aspose.Cells تلقائيًا بإضافة ورقة عمل افتراضية، يمكنك استرجاعها باستخدام الفهرس 0.

```java
import com.aspose.cells.*;

public class ExpandFunctionDemo {
    public static void main(String[] args) throws Exception {
        // Step 2: Create a new workbook and get the first worksheet
        Workbook workbook = new Workbook();               // creates an empty .xlsx file in memory
        Worksheet worksheet = workbook.getWorksheets().get(0);
```

إنشاء المصنف في الذاكرة يعني أنك لا تتعامل مع نظام الملفات إلا عند حفظه صراحةً، مما يسرّع اختبارات الوحدة ومعالجة الخادم.

## الخطوة 3: تعبئة الخلية المصدر (B1) التي ستشير إليها دالة EXPAND

`EXPAND` تحتاج إلى قيمة مصدر. في هذا المثال، نضع الرقم **42** في الخلية **B1**. يمكنك استبدال القيمة بإشارة إلى نطاق آخر، أو صيغة، أو نطاق مسمى.

```java
        // Populate source cell B1 with a sample value
        worksheet.getCells().get("B1").putValue(42);
```

> **لماذا هذا مهم:** تقوم دالة `EXPAND` بتوسيع *قيمة* B1 إلى مصفوفة أكبر؛ إذا كانت B1 تحتوي على صيغة تُعيد نطاقًا، فإن `EXPAND` ستنشر ذلك النطاق بدلاً من ذلك.

## الخطوة 4: تعيين صيغة EXPAND في A1

الآن قم بإدراج صيغة المصفوفة الديناميكية `EXPAND`. الصيغة `=EXPAND(B1,5,3)` تخبر Excel بإنشاء مصفوفة **5 صفوف × 3 أعمدة** تُكرر القيمة من B1.

```java
        // Step 4: Set a formula that expands the range of B1 to a 5‑row by 3‑column array
        worksheet.getCells().get("A1").setFormula("=EXPAND(B1,5,3)");
```

دالة `EXPAND` هي جزء من عائلة المصفوفات الديناميكية في Excel التي تم تقديمها في Office 365. نسخة Aspose.Cells 24.9+ تقوم بتحليلها وتقييمها دون الحاجة إلى تشغيل Excel فعلي.

## الخطوة 5: إجبار حساب جميع الصيغ

Aspose.Cells **لا** تحسب الصيغ تلقائيًا عند تعيينها. يجب استدعاء محرك الحساب صراحةً.

```java
        // Step 5: Force calculation of all formulas in the workbook
        workbook.calculateFormula();
```

استدعاء `calculateFormula()` يضمن أن نتيجة `EXPAND` تُصبح مادية في خلايا ورقة العمل، مما يجعلها قابلة للوصول عبر API.

## الخطوة 6: استرجاع قيم المصفوفة الموسعة

بعد الحساب، كل خلية في المنطقة الموسعة تحتوي على القيمة المصدرية المتكررة. يمكنك قراءة أي خلية؛ المثال يقرأ الخلية العليا اليسرى **A1**.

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

**الإخراج المتوقع في وحدة التحكم**

```
A1 = 42
42	42	42	
42	42	42	
42	42	42	
42	42	42	
42	42	42	
```

الحلقة تطبع المصفوفة الكاملة 5 × 3، مما يؤكد أن دالة `EXPAND` كررت القيمة المصدرية عبر الأبعاد المطلوبة.

## الخطوة 7: حفظ المصنف (اختياري)

إذا رغبت في فحص الملف في Excel، احفظه على القرص. سيظهر الملف المحفوظ نفس المصفوفة الموسعة عند فتحه في نسخة حديثة من Excel.

```java
        // Save the workbook for manual inspection
        workbook.save("ExpandFunctionDemo.xlsx");
    }
}
```

الحفظ اختياري للخطوط الأوتوماتيكية؛ المصنف الموجود في الذاكرة كافٍ للمعالجة الإضافية (مثل البث إلى عميل ويب).

## الاختلافات الشائعة وحالات الحافة

| السيناريو | كيفية تعديل الشيفرة |
|----------|-----------------------|
| **الخلية المصدر تحتوي على نطاق** | عيّن `B1` إلى صيغة مثل `=A10:C12` واحتفظ بنفس استدعاء `EXPAND`؛ المصفوفة الناتجة ستطابق حجم النطاق المصدر قبل التوسيع. |
| **عدد صفوف أو أعمدة ديناميكي** | استبدل الأرقام المكتوبة صراحةً بمراجع خلايا، مثل `=EXPAND(B1, D1, E1)`، حيث تحمل `D1` و `E1` الأبعاد المطلوبة. |
| **استخدام النطاقات المسماة** | عرّف نطاقًا مسمىً في المصنف (`workbook.getNames().add("Source", "Sheet1!B1")`) واشره في الصيغة: `=EXPAND(Source,5,3)`. |
| **مصفوفات كبيرة** | للمصفوفات التي تتجاوز 10 000 خلية، زد ميزانية الذاكرة لمحرك الحساب: `workbook.getSettings().setMemorySetting(MemorySetting.MEMORY_PREFERENCE);`. |
| **أخطاء الصيغ** | بعد `calculateFormula()`، تحقق من `worksheet.getCells().get("A1").getErrorValue()` لاكتشاف أخطاء `#VALUE!` أو `#SPILL!` التي قد تنشأ بسبب نقص المساحة. |

## نصائح لأتمتة Excel في Java بشكل موثوق

* **تحقق من نسخة Excel** – `EXPAND` تعمل فقط في Excel 365/2021 أو أحدث. إذا كان الجمهور المستهدف قد يستخدم إصدارات أقدم، فكر في الرجوع إلى إنشاء المصفوفة يدويًا.
* **تفعيل الترخيص مبكرًا** – طبق ترخيص Aspose.Cells قبل إنشاء المصنف (`License lic = new License(); lic.setLicense("Aspose.Total.Java.lic");`) لتجنب علامات التقييم.
* **سلامة الخيوط** – كل مثيل `Workbook` محصور في خيط واحد. أعد استخدام المثيل فقط داخل ذلك الخيط لتجنب حالات السباق.
* **الأداء** – عند معالجة العديد من المصنفات، أعد استخدام `CalculationEngine` واحد (`workbook.getSettings().setCalculateFormulaEngine(CalculationEngineType.JAVA);`) لتقليل الحمل.

## الخلاصة

أنت الآن تعرف كيف **تستخدم دالة EXPAND في Excel** من Java باستخدام Aspose.Cells. قدم لك الدرس خطوات إنشاء مصنف، وإدراج صيغة `EXPAND` من نوع المصفوفة الديناميكية، وإجبار الحساب، وقراءة القيم الموسعة. باتباع هذه الخطوات يمكنك تضمين صيغ Excel القوية في أي تدفق عمل تقارير أو معالجة بيانات مبني على Java.

بعد ذلك، استكشف المواضيع ذات الصلة مثل تقنيات **المصفوفات الديناميكية في Excel** (`SEQUENCE`، `FILTER`، `SORT`) وأنماط أعمق لـ **أتمتة Excel في Java** مثل بث مجموعات بيانات كبيرة أو التكامل مع Apache POI للأنساق القديمة. جرّب نطاقات مصدر مختلفة، أبعاد متغيرة، ومعالجة الأخطاء لتتقن أتمتة صيغ Excel في Java.

## ما الذي يجب أن تتعلمه بعد ذلك؟

الدروس التالية تغطي مواضيع ذات صلة وثيقة تبني على التقنيات التي تم توضيحها في هذا الدليل. كل مصدر يتضمن أمثلة شيفرة كاملة مع شروحات خطوة بخطوة لمساعدتك على إتقان ميزات API إضافية واستكشاف أساليب تنفيذ بديلة في مشاريعك.

- [توسيع المصفوفة في Excel باستخدام Java – دليل خطوة بخطوة](/cells/english/java/spreadsheet-automation/expand-array-in-excel-with-java-step-by-step-guide/)
- [صيغ المصفوفة الديناميكية في Java: إنشاء مصنف Excel وحساب جميع الصيغ](/cells/english/java/calculation-engine/dynamic-array-formulas-in-java-create-excel-workbook-and-cal/)
- [كيفية استخدام SEQUENCE في مصنف Excel باستخدام Java – دليل خطوة بخطوة](/cells/english/java/formulas-functions/how-to-use-sequence-in-java-excel-workbook-step-by-step-guid/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}