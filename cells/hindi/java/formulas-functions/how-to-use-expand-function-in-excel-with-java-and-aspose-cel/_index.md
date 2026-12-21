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
language: hi
lastmod: 2026-12-20
og_description: जावा के साथ एक्सेल में एक्सपैंड फ़ंक्शन का उपयोग करके डायनेमिक एरे
  बनाएं। वर्कबुक निर्माण से लेकर फ़ॉर्मूला मूल्यांकन तक पूरी कार्यप्रवाह सीखें।
og_image_alt: Screenshot of Java code creating an Excel workbook that uses the EXPAND
  function
og_title: जावा के साथ एक्सेल में एक्सपैंड फ़ंक्शन का उपयोग करें – पूर्ण प्रोग्रामिंग
  गाइड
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
title: जावा और Aspose.Cells के साथ एक्सेल में एक्सपैंड फ़ंक्शन का उपयोग कैसे करें
url: /hi/java/formulas-functions/how-to-use-expand-function-in-excel-with-java-and-aspose-cel/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Java और Aspose.Cells के साथ Excel में EXPAND फ़ंक्शन का उपयोग कैसे करें

यदि आपको Java से स्प्रेडशीट बनाते समय **Excel में EXPAND फ़ंक्शन का उपयोग** करना है, तो यह गाइड आपको सटीक चरण दिखाता है। आप देखेंगे कि कैसे एक वर्कबुक बनाएं, `EXPAND` डायनामिक‑ऐरे फ़ॉर्मूला डालें, गणना को मजबूर करें, और परिणाम पढ़ें—सभी Aspose.Cells for Java के साथ।

यह ट्यूटोरियल Excel फ़ॉर्मूले को स्वचालित करने के लिए आवश्यक सभी चीज़ें कवर करता है, ताकि आप रिपोर्ट, डैशबोर्ड या डेटा‑प्रोसेसिंग पाइपलाइन में मैन्युअल हस्तक्षेप के बिना डायनामिक ऐरे एम्बेड कर सकें।

## Prerequisites

शुरू करने से पहले सुनिश्चित करें कि आपके पास है:

* Java 17 या उसके बाद का संस्करण स्थापित हो।
* निर्भरताओं को प्रबंधित करने के लिए Maven या Gradle।
* एक वैध Aspose.Cells for Java लाइसेंस (या परीक्षण के लिए एवाल्यूएशन संस्करण)।
* Java सिंटैक्स और Excel फ़ॉर्मूले की बुनियादी समझ।

निम्नलिखित सेक्शन एक मानक Maven प्रोजेक्ट मानते हैं।

## Step 1: Add Aspose.Cells to your project

`pom.xml` (या समकक्ष Gradle एंट्री) में Aspose.Cells डिपेंडेंसी जोड़ें। यह लाइब्रेरी बाद में उपयोग होने वाले `Workbook` और `Worksheet` क्लासेस प्रदान करती है।

```xml
<!-- pom.xml -->
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-cells</artifactId>
    <version>24.9</version> <!-- Use the latest stable version -->
</dependency>
```

> **Pro tip:** लाइब्रेरी को हमेशा अपडेट रखें; नए संस्करण नवीनतम Excel फ़ंक्शन, जिसमें `EXPAND` भी शामिल है, का समर्थन जोड़ते हैं।

## Step 2: Create a new workbook and select the first worksheet

कोड की पहली लाइन एक खाली वर्कबुक बनाती है। Aspose.Cells स्वचालित रूप से एक डिफ़ॉल्ट शीट जोड़ता है, जिसे आप इंडेक्स 0 से प्राप्त करते हैं।

```java
import com.aspose.cells.*;

public class ExpandFunctionDemo {
    public static void main(String[] args) throws Exception {
        // Step 2: Create a new workbook and get the first worksheet
        Workbook workbook = new Workbook();               // creates an empty .xlsx file in memory
        Worksheet worksheet = workbook.getWorksheets().get(0);
```

वर्कबुक को मेमोरी में बनाना मतलब है कि आप फ़ाइल सिस्टम को तब तक नहीं छूते जब तक स्पष्ट रूप से सेव न करें, जिससे यूनिट टेस्ट और सर्वर‑साइड प्रोसेसिंग तेज़ हो जाता है।

## Step 3: Populate the source cell (B1) that the EXPAND function will reference

`EXPAND` को एक स्रोत मान चाहिए। इस उदाहरण में हम संख्या **42** को सेल **B1** में रखते हैं। आप इस मान को किसी अन्य रेंज, फ़ॉर्मूला, या नामित रेंज के रेफ़रेंस से बदल सकते हैं।

```java
        // Populate source cell B1 with a sample value
        worksheet.getCells().get("B1").putValue(42);
```

> **Why this matters:** `EXPAND` फ़ंक्शन B1 के *मान* को बड़े ऐरे में विस्तारित करता है; यदि B1 में ऐसा फ़ॉर्मूला है जो रेंज लौटाता है, तो `EXPAND` वह रेंज प्रसारित करेगा।

## Step 4: Set the EXPAND formula in A1

अब `EXPAND` डायनामिक‑ऐरे फ़ॉर्मूला डालें। सिंटैक्स `=EXPAND(B1,5,3)` Excel को बताता है कि वह **5‑पंक्तियों × 3‑कॉलम** का ऐरे बनाए जो B1 के मान को दोहराता है।

```java
        // Step 4: Set a formula that expands the range of B1 to a 5‑row by 3‑column array
        worksheet.getCells().get("A1").setFormula("=EXPAND(B1,5,3)");
```

`EXPAND` फ़ंक्शन Excel के डायनामिक‑ऐरे परिवार का हिस्सा है, जो Office 365 में पेश किया गया था। Aspose.Cells संस्करण 24.9+ इसे बिना लाइव Excel इंस्टेंस के पार्स और इवैल्यूएट करता है।

## Step 5: Force calculation of all formulas

Aspose.Cells फ़ॉर्मूले को स्वतः नहीं गणना करता जब आप उन्हें सेट करते हैं। आपको गणना इंजन को स्पष्ट रूप से कॉल करना होगा।

```java
        // Step 5: Force calculation of all formulas in the workbook
        workbook.calculateFormula();
```

`calculateFormula()` को कॉल करने से `EXPAND` का परिणाम वर्कशीट की सेल्स में वास्तविक रूप से बन जाता है, जिससे API के माध्यम से उसे एक्सेस किया जा सकता है।

## Step 6: Retrieve the expanded array values

गणना के बाद, विस्तारित क्षेत्र की प्रत्येक सेल में दोहराया गया स्रोत मान होता है। आप किसी भी सेल को पढ़ सकते हैं; उदाहरण में टॉप‑लेफ़्ट सेल **A1** पढ़ी गई है।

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

**Expected console output**

```
A1 = 42
42	42	42	
42	42	42	
42	42	42	
42	42	42	
42	42	42	
```

लूप पूरी 5 × 3 मैट्रिक्स प्रिंट करता है, यह पुष्टि करता है कि `EXPAND` फ़ंक्शन ने स्रोत मान को अनुरोधित आयामों में डुप्लिकेट कर दिया है।

## Step 7: Save the workbook (optional)

यदि आप फ़ाइल को Excel में देखना चाहते हैं, तो उसे डिस्क पर सेव करें। सेव की गई फ़ाइल खोलने पर वही विस्तारित ऐरे दिखेगा।

```java
        // Save the workbook for manual inspection
        workbook.save("ExpandFunctionDemo.xlsx");
    }
}
```

सेव करना स्वचालित पाइपलाइन के लिए वैकल्पिक है; इन‑मेमोरी वर्कबुक आगे की प्रोसेसिंग (जैसे वेब क्लाइंट को स्ट्रीमिंग) के लिए पर्याप्त है।

## Common variations and edge cases

| Scenario | How to adapt the code |
|----------|-----------------------|
| **Source cell contains a range** | `B1` को `=A10:C12` जैसे फ़ॉर्मूला से सेट करें और वही `EXPAND` कॉल रखें; परिणामस्वरूप ऐरे स्रोत रेंज के आकार से मेल खाएगा, फिर विस्तार होगा। |
| **Dynamic row or column count** | हार्ड‑कोडेड संख्याओं को सेल रेफ़रेंसेज़ से बदलें, जैसे `=EXPAND(B1, D1, E1)`, जहाँ `D1` और `E1` वांछित आयाम रखती हैं। |
| **Using named ranges** | वर्कबुक में नामित रेंज परिभाषित करें (`workbook.getNames().add("Source", "Sheet1!B1")`) और फ़ॉर्मूला में रेफ़रेंस करें: `=EXPAND(Source,5,3)`। |
| **Large arrays** | 10 000 से अधिक सेल्स वाले ऐरे के लिए गणना इंजन की मेमोरी बजट बढ़ाएँ: `workbook.getSettings().setMemorySetting(MemorySetting.MEMORY_PREFERENCE);`। |
| **Formula errors** | `calculateFormula()` के बाद `worksheet.getCells().get("A1").getErrorValue()` चेक करें ताकि `#VALUE!` या `#SPILL!` जैसी त्रुटियों का पता लगाया जा सके, जो अपर्याप्त स्पेस के कारण उत्पन्न हो सकती हैं। |

## Tips for reliable Java Excel automation

* **Validate Excel version** – `EXPAND` केवल Excel 365/2021 या बाद के संस्करणों में काम करता है। यदि लक्ष्य उपयोगकर्ता पुराने संस्करण उपयोग कर सकते हैं, तो मैन्युअल ऐरे निर्माण पर विचार करें।
* **License early** – वर्कबुक बनाने से पहले अपना Aspose.Cells लाइसेंस लागू करें (`License lic = new License(); lic.setLicense("Aspose.Total.Java.lic");`) ताकि एवाल्यूएशन वॉटरमार्क न दिखें।
* **Thread safety** – प्रत्येक `Workbook` इंस्टेंस केवल एक थ्रेड तक सीमित रखें। उसी थ्रेड के भीतर ही इंस्टेंस को पुन: उपयोग करें ताकि रेस कंडीशन से बचा जा सके।
* **Performance** – कई वर्कबुक प्रोसेस करते समय एक ही `CalculationEngine` पुन: उपयोग करें (`workbook.getSettings().setCalculateFormulaEngine(CalculationEngineType.JAVA);`) ताकि ओवरहेड कम हो।

## Conclusion

अब आप Java से Aspose.Cells का उपयोग करके **Excel में EXPAND फ़ंक्शन** कैसे उपयोग करें, जानते हैं। इस ट्यूटोरियल ने आपको वर्कबुक बनाना, `EXPAND` डायनामिक‑ऐरे फ़ॉर्मूला डालना, गणना को मजबूर करना, और विस्तारित मान पढ़ना सिखाया। इन चरणों का पालन करके आप किसी भी Java‑आधारित रिपोर्टिंग या डेटा‑प्रोसेसिंग वर्कफ़्लो में शक्तिशाली Excel फ़ॉर्मूले एम्बेड कर सकते हैं।

अगला, संबंधित विषयों जैसे **Excel डायनामिक ऐरे** तकनीकें (`SEQUENCE`, `FILTER`, `SORT`) और गहरी **Java Excel ऑटोमेशन** पैटर्न (जैसे बड़े डेटा सेट को स्ट्रीम करना या Apache POI के साथ लेगेसी फ़ॉर्मेट को इंटीग्रेट करना) का अन्वेषण करें। विभिन्न स्रोत रेंज, वैरिएबल आयाम, और एरर हैंडलिंग के साथ प्रयोग करें ताकि Java में Excel फ़ॉर्मूला ऑटोमेशन में महारत हासिल कर सकें।

## What Should You Learn Next?

नीचे दिए गए ट्यूटोरियल उन विषयों को कवर करते हैं जो इस गाइड में दिखाए गए तकनीकों पर आधारित हैं। प्रत्येक संसाधन में पूर्ण कार्यशील कोड उदाहरण और चरण‑दर‑चरण व्याख्याएँ शामिल हैं, जिससे आप अतिरिक्त API फीचर्स को मास्टर कर सकें और अपने प्रोजेक्ट्स में वैकल्पिक इम्प्लीमेंटेशन एप्रोच को एक्सप्लोर कर सकें।

- [Expand Array in Excel with Java – Step‑by‑Step Guide](/cells/english/java/spreadsheet-automation/expand-array-in-excel-with-java-step-by-step-guide/)
- [Dynamic Array Formulas in Java: Create Excel Workbook and Calculate All Formulas](/cells/english/java/calculation-engine/dynamic-array-formulas-in-java-create-excel-workbook-and-cal/)
- [How to Use SEQUENCE in Java Excel Workbook – Step‑by‑Step Guide](/cells/english/java/formulas-functions/how-to-use-sequence-in-java-excel-workbook-step-by-step-guid/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}