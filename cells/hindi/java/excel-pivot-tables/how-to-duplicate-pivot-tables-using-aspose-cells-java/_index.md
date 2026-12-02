---
category: general
date: 2026-12-02
description: Aspose.Cells Java के साथ Excel में पिवट टेबल को डुप्लिकेट कैसे करें।
  पंक्तियों को कॉपी करना, पिवट को संरक्षित रखना, और वर्कबुक को कुशलतापूर्वक सहेजना
  सीखें।
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to duplicate pivot
- how to copy rows
- copy rows excel workbook
- copy rows with pivot
- aspose.cells copy rows
language: hi
lastmod: 2026-12-02
og_description: Aspose.Cells Java का उपयोग करके पिवट टेबल्स को डुप्लिकेट करने का तरीका।
  पंक्तियों को कॉपी करने, पिवट को अपरिवर्तित रखने और वर्कबुक को सहेजने के लिए इस चरण‑दर‑चरण
  गाइड का पालन करें।
og_image_alt: Screenshot showing how to duplicate pivot tables by copying rows in
  an Excel workbook
og_title: Aspose.Cells Java के साथ Excel में पिवट टेबल्स की प्रतिलिपि बनाना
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
title: Aspose.Cells Java का उपयोग करके पिवट टेबल्स को डुप्लिकेट कैसे करें
url: /hi/java/excel-pivot-tables/how-to-duplicate-pivot-tables-using-aspose-cells-java/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Aspose.Cells Java का उपयोग करके पिवट टेबल्स को डुप्लिकेट कैसे करें

यदि आपको Excel वर्कबुक में **how to duplicate pivot** टेबल्स की आवश्यकता है, तो यह गाइड आपको एक पूर्ण, तैयार‑से‑चलाने वाला समाधान दिखाता है। मूल पिवट वाले पंक्तियों को कॉपी करके, Aspose.Cells स्वचालित रूप से नई जगह पर एक डुप्लिकेट पिवट बनाता है, सभी डेटा कनेक्शन और फ़ॉर्मेटिंग को संरक्षित रखते हुए।

Excel में पंक्तियों को कॉपी करना पिवट टेबल शामिल होने पर जटिल हो सकता है, लेकिन Aspose.Cells आपके लिए अंतर्निहित रेंज लॉजिक को संभालता है। नीचे के सेक्शन में आप देखेंगे कि **how to copy rows** कैसे करें, पिवट को अपरिवर्तित रखें, और संशोधित फ़ाइल को सहेजें—सभी साधारण Java कोड के साथ।

## पूर्वापेक्षाएँ

- Java 17 (या बाद का) आपके IDE में स्थापित और कॉन्फ़िगर किया हुआ।
- Aspose.Cells for Java 23.9 या नया। आप इसे [Aspose वेबसाइट](https://purchase.aspose.com/) से प्राप्त कर सकते हैं।
- एक Excel वर्कबुक (`input.xlsx`) जिसमें पहले वर्कशीट पर कम से कम एक पिवट टेबल हो।
- Java प्रोजेक्ट संरचना और Maven/Gradle डिपेंडेंसी मैनेजमेंट की बुनियादी जानकारी।

## चरण 1: पिवट टेबल वाली वर्कबुक लोड करें

पहला ऑपरेशन स्रोत वर्कबुक को खोलना है। Aspose.Cells फ़ाइल को एक `Workbook` ऑब्जेक्ट में पढ़ता है, जिससे आपको प्रत्येक वर्कशीट, सेल, और पिवट टेबल तक पहुंच मिलती है।

```java
import com.aspose.cells.*;

public class CopyPivotTableTutorial {
    public static void main(String[] args) throws Exception {
        // Load the workbook that contains the pivot table
        Workbook workbook = new Workbook("YOUR_DIRECTORY/input.xlsx");
```

**यह क्यों महत्वपूर्ण है:** फ़ाइल को लोड करने से एक इन‑मेमारी प्रतिनिधित्व बनता है, इसलिए बाद के ऑपरेशन्स जैसे **copy rows with pivot** डिस्क पर मूल फ़ाइल को बदले बिना किए जाते हैं।

## चरण 2: वह वर्कशीट एक्सेस करें जहाँ पिवट स्थित है

अधिकांश वर्कबुक पिवट को पहली शीट पर रखती हैं, लेकिन आप इंडेक्स या नाम से कोई भी शीट चुन सकते हैं। यहाँ हम पहली वर्कशीट (`0`‑आधारित इंडेक्स) ले रहे हैं।

```java
        // Access the first worksheet where the pivot table resides
        Worksheet worksheet = workbook.getWorksheets().get(0);
```

**Tip:** यदि आपके पास कई पिवट हैं, तो पंक्तियों को कॉपी करने से पहले किसी विशिष्ट पिवट को टार्गेट करने के लिए `worksheet.getPivotTables().get(index)` का उपयोग करें।

## चरण 3: पंक्तियों 0‑20 को पंक्ति 30 से शुरू करके कॉपी करें (पिवट को डुप्लिकेट करें)

`copyRows` मेथड पूरी पंक्तियों का ब्लॉक कॉपी करता है, जिसमें एम्बेडेड पिवट टेबल्स भी शामिल हैं। नीचे का कॉल पंक्तियों 0‑20 को कॉपी करता है और डुप्लिकेट को पंक्ति 30 से शुरू करके डालता है।

```java
        // Copy rows 0‑20 to start at row 30.
        // This range copy also duplicates the pivot table within the new area.
        worksheet.getCells().copyRows(0, 20, 30);
```

**यह कैसे काम करता है:**  
- `firstRow` = 0 – कॉपी करने वाली पहली पंक्ति का इंडेक्स (शून्य‑आधारित)।
- `totalRows` = 20 – कॉपी की जाने वाली पंक्तियों की संख्या।
- `newRowIndex` = 30 – गंतव्य प्रारंभ पंक्ति।  

चूंकि स्रोत रेंज में पिवट शामिल है, Aspose.Cells स्वचालित रूप से गंतव्य रेंज में एक नया पिवट परिभाषा बनाता है। यह **how to duplicate pivot** को मैन्युअली पिवट कैश को पुनः बनाने के बिना करने का मूल है।

### सामान्य विविधताएँ

| विविधता | कोड स्निपेट | कब उपयोग करें |
|-----------|--------------|-------------|
| एक अलग रेंज कॉपी करें | `worksheet.getCells().copyRows(5, 10, 50);` | जब पिवट बाद की पंक्ति से शुरू होता है। |
| केवल मूल फ़ॉर्मेटिंग संरक्षित रखें | `CopyOptions options = new CopyOptions(); options.setPasteType(PasteType.ALL); worksheet.getCells().copyRows(0, 20, 30, options);` | यदि आपको कॉपी किए जाने वाले तत्वों पर सूक्ष्म नियंत्रण चाहिए। |
| एकाधिक पिवट्स को डुप्लिकेट करें | Loop over `worksheet.getPivotTables()` and call `copyRows` for each pivot’s range. | एक ही शीट पर कई पिवट टेबल्स वाले वर्कबुक्स। |

## चरण 4: संशोधित वर्कबुक सहेजें

कॉपी ऑपरेशन के बाद, वर्कबुक को डिस्क पर वापस लिखें। आप मूल फ़ाइल को ओवरराइट कर सकते हैं या नई फ़ाइल बना सकते हैं।

```java
        // Save the modified workbook with the copied pivot table
        workbook.save("YOUR_DIRECTORY/output.xlsx");
    }
}
```

**परिणाम सत्यापन:** Excel में `output.xlsx` खोलें। आप मूल पिवट टेबल को अपरिवर्तित देखेंगे, साथ ही पंक्ति 31 से शुरू होने वाला दूसरा पिवट (क्योंकि पंक्तियाँ शून्य‑आधारित हैं, पंक्ति 30 31वीं पंक्ति है)। सभी डेटा फ़ील्ड, फ़िल्टर, और गणना किए गए आइटम संरक्षित रहते हैं।

## पूर्ण, चलाने योग्य उदाहरण

सभी हिस्सों को मिलाकर, यहाँ पूरा प्रोग्राम है जिसे आप एक Java क्लास में पेस्ट करके तुरंत चला सकते हैं:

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

**अपेक्षित आउटपुट:**  
- `output.xlsx` में मूल पिवट अपनी मूल जगह पर रहता है।  
- दूसरा पिवट पंक्ति 31 से शुरू होता है, मूल लेआउट और डेटा स्रोत को प्रतिबिंबित करता है।

अब आप डुप्लिकेट पिवट का उपयोग तुलनात्मक विश्लेषण, विभिन्न समय अवधियों की रिपोर्टिंग, या बस बैकअप कॉपी के रूप में कर सकते हैं।

## किनारे के मामलों और सर्वोत्तम‑प्रैक्टिस टिप्स

### 1. एक ही शीट पर कई पिवट टेबल्स

यदि स्रोत रेंज में एक से अधिक पिवट हैं, तो `copyRows` उस रेंज में **सभी** पिवट्स को डुप्लिकेट करता है। एकल पिवट को कॉपी करने के लिए, पहले उसकी रेंज को अलग करें:

```java
int pivotStart = worksheet.getPivotTables().get(0).getRow();
int pivotRows = worksheet.getPivotTables().get(0).getRowCount();
worksheet.getCells().copyRows(pivotStart, pivotRows, newRow);
```

### 2. बड़े वर्कबुक्स

हजारों पंक्तियों को कॉपी करने से मेमोरी की खपत हो सकती है। `Workbook.setMemorySetting(MemorySetting.MEMORY_PREFERENCE)` का उपयोग करके Aspose.Cells को लो‑मेमोरी मोड में काम करने दें।

### 3. मूल पिवट को रेफ़र करने वाले फ़ॉर्मूले को संरक्षित रखना

मूल पिवट को इंगित करने वाले फ़ॉर्मूले अपरिवर्तित रहते हैं। यदि आपको उन्हें नए पिवट को रेफ़र करना है, तो कॉपी करने के बाद फ़ॉर्मूले को समायोजित करें:

```java
worksheet.getCells().replace("\\$A\\$1", "$A$31", new ReplaceOptions(ReplaceOptions.REGEX));
```

### 4. जब पिवट बाहरी डेटा स्रोत का उपयोग करता है

डुप्लिकेट पिवट वही बाहरी कनेक्शन उपयोग करता रहता है। सुनिश्चित करें कि कनेक्शन अभी भी वैध है, या `PivotTable.setDataSource()` का उपयोग करके इसे पुनः बनाएं।

### 5. पिवट के बिना पंक्तियों को कॉपी करना

यदि स्रोत रेंज में पिवट **नहीं** है, तो `copyRows` सामान्य पंक्ति कॉपी की तरह व्यवहार करता है। यह तब उपयोगी है जब आप अन्य उद्देश्यों के लिए, जैसे हेडर पंक्तियों को स्थानांतरित करना, **copy rows excel workbook** करना चाहते हैं।

## अक्सर पूछे जाने वाले प्रश्न

**Q: क्या `copyRows` सेल स्टाइल्स भी कॉपी करता है?**  
A: हाँ। डिफ़ॉल्ट रूप से Aspose.Cells मान, फ़ॉर्मूले, फ़ॉर्मेट, और मर्ज्ड सेल्स को कॉपी करता है। इस व्यवहार को बदलने के लिए `CopyOptions` का उपयोग करें।

**Q: क्या मैं पंक्तियों को किसी अलग वर्कशीट में कॉपी कर सकता हूँ?**  
A: `copyRows` के साथ सीधे नहीं। इसके बजाय, रेंज को एक `Range` ऑब्जेक्ट में कॉपी करें और फिर `range.copy(anotherWorksheet.getCells())` का उपयोग करें।

**Q: यदि गंतव्य पंक्ति में पहले से डेटा है तो क्या होगा?**  
A: यह मेथड गंतव्य इंडेक्स से शुरू होने वाली मौजूदा पंक्तियों को ओवरराइट कर देता है। यदि आपको उन्हें संरक्षित रखना है तो पहले लक्ष्य पंक्तियों को साफ़ करें।

## निष्कर्ष

अब आप Aspose.Cells Java के `copyRows` मेथड का उपयोग करके Excel वर्कबुक में **how to duplicate pivot** टेबल्स को डुप्लिकेट करना जानते हैं।

## अब आप क्या सीखें?

निम्नलिखित ट्यूटोरियल्स उन निकट संबंधित विषयों को कवर करते हैं जो इस गाइड में प्रदर्शित तकनीकों पर आधारित हैं। प्रत्येक संसाधन में पूर्ण कार्यशील कोड उदाहरण और चरण‑दर‑चरण व्याख्याएँ शामिल हैं, जो आपको अतिरिक्त API फीचर्स में महारत हासिल करने और अपने प्रोजेक्ट्स में वैकल्पिक इम्प्लीमेंटेशन एप्रोच को खोजने में मदद करेंगे।

- [Java में Aspose.Cells के साथ पिवट टेबल कॉपी करने का तरीका – चरण‑दर‑चरण गाइड](/cells/english/java/excel-pivot-tables/how-to-copy-pivot-table-in-java-with-aspose-cells-step-by-st/)
- [Java में Excel वर्कबुक्स के बीच पिवट टेबल्स कॉपी करने का तरीका](/cells/english/java/excel-pivot-tables/how-to-copy-pivot-tables-between-excel-workbooks-in-java/)
- [Java के लिए Aspose.Cells का उपयोग करके Excel में पिवट टेबल्स बनाना: एक व्यापक गाइड](/cells/english/java/data-analysis/create-pivot-tables-excel-aspose-cells-java/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}