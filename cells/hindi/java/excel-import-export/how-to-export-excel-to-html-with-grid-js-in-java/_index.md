---
category: general
date: 2026-12-20
description: Export Excel to HTML using Java and Grid.js for an interactive web page.
  Follow this step‑by‑step guide with complete code and explanations.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- export excel to html
- Grid.js rendering
- collaborative mode
- Aspose.Cells
- interactive HTML table
language: hi
lastmod: 2026-12-20
og_description: Java और Grid.js का उपयोग करके Excel को HTML में निर्यात करें। कुछ
  ही चरणों में सहयोगी मोड के साथ एक इंटरैक्टिव HTML टेबल बनाना सीखें।
og_image_alt: Screenshot of an Excel file rendered as an interactive Grid.js HTML
  table
og_title: Java में Grid.js के साथ Excel को HTML में निर्यात करें – पूर्ण गाइड
schemas:
- author: Aspose
  dateModified: '2026-12-20'
  description: Export Excel to HTML using Java and Grid.js for an interactive web
    page. Follow this step‑by‑step guide with complete code and explanations.
  headline: How to export Excel to HTML with Grid.js in Java
  type: TechArticle
- description: Export Excel to HTML using Java and Grid.js for an interactive web
    page. Follow this step‑by‑step guide with complete code and explanations.
  name: How to export Excel to HTML with Grid.js in Java
  steps:
  - name: Open a terminal and navigate to the project root.
    text: Open a terminal and navigate to the project root.
  - name: Execute `mvn compile exec:java -Dexec.mainClass="com.example.excelhtml.ExcelToHtmlExporter"`.
    text: Execute `mvn compile exec:java -Dexec.mainClass="com.example.excelhtml.ExcelToHtmlExporter"`.
  - name: After the console prints “Export complete…”, open `gridjs.html` in a browser.
    text: After the console prints “Export complete…”, open `gridjs.html` in a browser.
  - name: '**Memory consumption** – Aspose.Cells streams data, but enabling `setPageSize`
      reduces the amount of HTML generated at once.'
    text: '**Memory consumption** – Aspose.Cells streams data, but enabling `setPageSize`
      reduces the amount of HTML generated at once.'
  - name: '**Formula evaluation** – By default, formulas are calculated before export.
      If you want the raw formula text, call `workbook.calculateFormula()` **after**
      loading, then set `renderOptions.setShowFormulas(true)`.'
    text: '**Formula evaluation** – By default, formulas are calculated before export.
      If you want the raw formula text, call `workbook.calculateFormula()` **after**
      loading, then set `renderOptions.setShowFormulas(true)`.'
  - name: '**Images and charts** – Grid.js does not render embedded images or charts.
      If you need them, export the workbook to a static HTML page (`HtmlSaveOptions`)
      as a fallback.'
    text: '**Images and charts** – Grid.js does not render embedded images or charts.
      If you need them, export the workbook to a static HTML page (`HtmlSaveOptions`)
      as a fallback.'
  type: HowTo
tags:
- excel
- html
- java
- gridjs
- file conversion
title: How to export Excel to HTML with Grid.js in Java
url: /hi/java/excel-import-export/how-to-export-excel-to-html-with-grid-js-in-java/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Java में Grid.js के साथ Excel को HTML में निर्यात कैसे करें

यदि आपको **Excel को HTML में निर्यात** करने की आवश्यकता है ताकि वेब‑तैयार, इंटरैक्टिव दृश्य मिल सके, तो यह गाइड आपको जावा के साथ यह करने का सटीक तरीका दिखाता है। Aspose.Cells लाइब्रेरी को Grid.js रेंडरिंग विकल्पों के साथ उपयोग करके आप एक सामान्य `.xlsx` वर्कबुक को पूरी तरह कार्यात्मक HTML पेज में बदल सकते हैं जो सॉर्टिंग, पेजिंग और सहयोगी संपादन को सपोर्ट करता है।

Excel को HTML में निर्यात करना एक सामान्य आवश्यकता है जब आप रिपोर्ट, डैशबोर्ड या डेटा टेबल्स को साझा करना चाहते हैं बिना उपयोगकर्ताओं को Microsoft Excel स्थापित करने के लिए मजबूर किए। नीचे दिया गया समाधान बॉक्स से बाहर काम करता है, केवल एक Maven डिपेंडेंसी की आवश्यकता होती है, और एक HTML फ़ाइल उत्पन्न करता है जिसे किसी भी वेब सर्वर में डाला जा सकता है।

इस ट्यूटोरियल में आप सीखेंगे:

* डिस्क से Excel वर्कबुक कैसे लोड करें।
* **Grid.js रेंडरिंग** को कैसे कॉन्फ़िगर करें और **सहयोगी मोड** को सक्षम करें।
* वर्कबुक को **इंटरैक्टिव HTML टेबल** के रूप में कैसे सहेजें।
* आउटपुट को कस्टमाइज़ करने और बड़े वर्कबुक्स को संभालने के टिप्स।

## आवश्यकताएँ

शुरू करने से पहले सुनिश्चित करें कि आपके पास है:

* JDK 17 या नया स्थापित हो।
* Maven 3.6+ डिपेंडेंसी मैनेजमेंट के लिए।
* Java प्रोग्रामिंग का बुनियादी ज्ञान।
* वह Excel फ़ाइल (`Data.xlsx`) जिसे आप कनवर्ट करना चाहते हैं।

> **Pro tip:** Aspose.Cells for Java लाइब्रेरी व्यावसायिक है, लेकिन यह एक मुफ्त इवैल्यूएशन मोड प्रदान करती है जो उत्पन्न HTML में वॉटरमार्क जोड़ता है। प्रोडक्शन उपयोग के लिए, वॉटरमार्क हटाने हेतु लाइसेंस प्राप्त करें।

## चरण 1: Aspose.Cells डिपेंडेंसी जोड़ें

अपने `pom.xml` में निम्न एंट्री जोड़ें। यह **Aspose.Cells** API लाता है, जिसमें `GridJsRenderOptions` क्लास शामिल है जो **Grid.js रेंडरिंग** के लिए उपयोग किया जाता है।

```xml
<dependencies>
    <!-- Aspose.Cells for Java -->
    <dependency>
        <groupId>com.aspose</groupId>
        <artifactId>aspose-cells</artifactId>
        <version>24.10</version>
        <classifier>jdk17</classifier>
    </dependency>
</dependencies>
```

> **यह चरण क्यों महत्वपूर्ण है:** लाइब्रेरी के बिना आप `Workbook` क्लास या रेंडरिंग विकल्पों तक पहुंच नहीं सकते जो **इंटरैक्टिव HTML टेबल** आउटपुट को सक्षम करते हैं।

## चरण 2: रूपांतरण करने के लिए एक Java क्लास बनाएं

नीचे एक पूर्ण, चलाने योग्य Java प्रोग्राम `ExcelToHtmlExporter` दिया गया है। यह Grid.js का उपयोग करके **Excel को HTML में निर्यात** करने की तीन‑स्टेप प्रक्रिया को दर्शाता है।

```java
package com.example.excelhtml;

import com.aspose.cells.*;

import java.io.IOException;

/**
 * Demonstrates how to export Excel to HTML with Grid.js rendering and collaborative mode.
 */
public class ExcelToHtmlExporter {

    /**
     * Main entry point.
     *
     * @param args command‑line arguments (not used)
     * @throws IOException if the output file cannot be written
     */
    public static void main(String[] args) throws IOException {
        // --------------------------------------------------------------------
        // Step 1: Load the workbook from a file
        // --------------------------------------------------------------------
        // Replace YOUR_DIRECTORY with the absolute or relative path where Data.xlsx resides.
        String inputPath = "YOUR_DIRECTORY/Data.xlsx";
        Workbook workbook = new Workbook(inputPath);
        System.out.println("Workbook loaded successfully.");

        // --------------------------------------------------------------------
        // Step 2: Configure Grid.js rendering options
        // --------------------------------------------------------------------
        GridJsRenderOptions renderOptions = new GridJsRenderOptions();

        // Enable collaborative mode so multiple users can edit the table simultaneously.
        renderOptions.setCollaborativeMode(true);

        // Optional: customize the theme (default is "light")
        // renderOptions.setTheme(GridJsRenderOptions.Theme.DARK);

        // Optional: limit the number of rows per page for better performance on large files.
        // renderOptions.setPageSize(500);

        System.out.println("Render options configured (collaborative mode enabled).");

        // --------------------------------------------------------------------
        // Step 3: Save the workbook as an interactive Grid.js HTML page
        // --------------------------------------------------------------------
        // The output HTML will include all necessary CSS/JS to render the table in a browser.
        String outputPath = "YOUR_DIRECTORY/gridjs.html";
        workbook.save(outputPath, renderOptions);
        System.out.println("Export complete. HTML saved to: " + outputPath);
    }
}
```

### कोड की व्याख्या

| सेक्शन | क्या करता है | क्यों महत्वपूर्ण है |
|---------|--------------|----------------|
| **वर्कबुक लोड करें** | `new Workbook(inputPath)` `.xlsx` फ़ाइल को मेमोरी में पढ़ता है। | यह किसी भी **Excel से HTML** रूपांतरण का पहला कदम है; लाइब्रेरी फ़ॉर्मूले, स्टाइल और डेटा को पार्स करती है। |
| **Grid.js रेंडरिंग कॉन्फ़िगर करें** | `GridJsRenderOptions` Aspose.Cells को **Grid.js**‑संगत मार्कअप जनरेट करने के लिए बताता है। `setCollaborativeMode(true)` सक्षम करने से रियल‑टाइम सहयोग स्क्रिप्ट्स जुड़ते हैं। | इन विकल्पों के बिना आपको एक स्थैतिक HTML टेबल मिलेगा। सहयोगी मोड पेज को लाइव एडिटिंग सतह में बदल देता है, जो टीमों के बीच साझा डैशबोर्ड के लिए उपयोगी है। |
| **HTML के रूप में सहेजें** | `workbook.save(outputPath, renderOptions)` इंटरैक्टिव पेज लिखता है। | यह एकल कॉल मैन्युअल HTML जनरेशन की दर्जनों लाइनों को बदल देता है और सुनिश्चित करता है कि आउटपुट मूल Excel लेआउट को प्रतिबिंबित करे। |

## चरण 3: प्रोग्राम चलाएँ और परिणाम सत्यापित करें

1. टर्मिनल खोलें और प्रोजेक्ट रूट पर जाएँ।
2. `mvn compile exec:java -Dexec.mainClass="com.example.excelhtml.ExcelToHtmlExporter"` चलाएँ।
3. कंसोल में “Export complete…” दिखने के बाद `gridjs.html` को ब्राउज़र में खोलें।

आपको एक इंटरैक्टिव टेबल दिखना चाहिए जो:

* हेडर पर क्लिक करके कॉलम सॉर्टिंग की अनुमति देता है।
* यदि आपने `setPageSize` सक्षम किया है तो पेजिनेशन सपोर्ट करता है।
* जब पेज वेब सर्वर से सर्व किया जाता है तो कई उपयोगकर्ता एक साथ सेल्स को संपादित कर सकते हैं (सहयोगी मोड)।

**अपेक्षित आउटपुट स्क्रीनशॉट** (केवल उदाहरण):

![Interactive Grid.js table generated from Excel](/images/gridjs-screenshot.png){alt="Excel से उत्पन्न इंटरैक्टिव Grid.js टेबल"}

*यदि स्क्रीनशॉट लोड नहीं होता, तो बस उत्पन्न HTML फ़ाइल खोलें और लाइव टेबल देखें।*

## HTML आउटपुट को कस्टमाइज़ करना

डिफ़ॉल्ट सेटिंग्स पहले से ही एक साफ़, रिस्पॉन्सिव टेबल बनाती हैं, लेकिन आप रूप‑रंग या व्यवहार को अपनी जरूरतों के अनुसार बदलना चाह सकते हैं:

| कस्टमाइज़ेशन | कोड स्निपेट | प्रभाव |
|---------------|--------------|--------|
| थीम को डार्क बदलें | `renderOptions.setTheme(GridJsRenderOptions.Theme.DARK);` | रात‑मोड वेबसाइटों के साथ मेल खाने वाला डार्क कलर स्कीम लागू करता है। |
| कस्टम CSS जोड़ें | `renderOptions.setCustomCss(".gridjs-table {font-size:14px;}");` | फ़ॉन्ट, बॉर्डर या स्पेसिंग को फाइन‑ट्यून करने की अनुमति देता है। |
| कॉलम सीमित करें | `renderOptions.setColumns(new int[]{0, 2, 4});` | केवल पहले, तीसरे और पाँचवें कॉलम को निर्यात करता है, जो प्राइवेसी के लिए उपयोगी है। |
| सर्वर‑साइड पेजिनेशन सक्षम करें | `renderOptions.setServerSidePaging(true);` | बड़े डेटा सेट के लिए पेजिंग को बैकएंड पर डेलीगेट करता है। |

> **इन विकल्पों का उपयोग क्यों करें:** वास्तविक प्रोजेक्ट्स अक्सर टेबल की लुक को मौजूदा UI फ्रेमवर्क (जैसे Bootstrap) के साथ मिलाना चाहते हैं या सुरक्षा कारणों से डेटा एक्सपोज़र को सीमित करना चाहते हैं। **Grid.js रेंडरिंग** API आपको अतिरिक्त JavaScript के बिना वही नियंत्रण देती है।

## बड़े वर्कबुक और एज केस को संभालना

हज़ारों पंक्तियों वाले वर्कबुक को कनवर्ट करते समय निम्न बातों पर विचार करें:

1. **मेमोरी उपयोग** – Aspose.Cells डेटा को स्ट्रीम करता है, लेकिन `setPageSize` सक्षम करने से एक बार में जेनरेट होने वाले HTML की मात्रा घटती है।
2. **फ़ॉर्मूला मूल्यांकन** – डिफ़ॉल्ट रूप से, निर्यात से पहले फ़ॉर्मूले कैलकुलेट होते हैं। यदि आप कच्चा फ़ॉर्मूला टेक्स्ट चाहते हैं, तो लोड करने के बाद `workbook.calculateFormula()` कॉल करें, फिर `renderOptions.setShowFormulas(true)` सेट करें।
3. **इमेज और चार्ट** – Grid.js एम्बेडेड इमेज या चार्ट नहीं रेंडर करता। यदि आपको उनकी जरूरत है, तो बैकअप के रूप में `HtmlSaveOptions` के साथ वर्कबुक को स्टैटिक HTML पेज में निर्यात करें।

## पूर्ण स्रोत कोड पुनरावलोकन

त्वरित कॉपी‑पेस्ट के लिए, यहाँ पूरा प्रोग्राम फिर से बिना टिप्पणियों के दिया गया है:

```java
package com.example.excelhtml;

import com.aspose.cells.*;

import java.io.IOException;

public class ExcelToHtmlExporter {
    public static void main(String[] args) throws IOException {
        String inputPath = "YOUR_DIRECTORY/Data.xlsx";
        Workbook workbook = new Workbook(inputPath);

        GridJsRenderOptions renderOptions = new GridJsRenderOptions();
        renderOptions.setCollaborativeMode(true);

        String outputPath = "YOUR_DIRECTORY/gridjs.html";
        workbook.save(outputPath, renderOptions);
    }
}
```

इसे `ExcelToHtmlExporter.java` के रूप में सहेजें, `YOUR_DIRECTORY` प्लेसहोल्डर्स को समायोजित करें, और पहले दिखाए गए Maven कमांड को चलाएँ।

## निष्कर्ष

अब आप जानते हैं कि Java, Aspose.Cells और **Grid.js रेंडरिंग** के साथ **सहयोगी मोड** सक्षम करके **Excel को HTML में निर्यात** कैसे किया जाता है। प्रक्रिया मुख्यतः वर्कबुक लोड करना, रेंडरिंग विकल्प कॉन्फ़िगर करना, और परिणाम को इंटरैक्टिव HTML पेज के रूप में सहेजना है। अब आप आगे की कस्टमाइज़ेशन—जैसे डार्क थीम, सर्वर‑साइड पेजिनेशन, या चयनात्मक कॉलम निर्यात—की खोज कर सकते हैं ताकि आपका प्रोजेक्ट ठीक उसी तरह फिट हो जैसा आप चाहते हैं।

**अगले कदम** जो आप आज़मा सकते हैं:

* उत्पन्न HTML को एक Spring Boot वेब एप्लिकेशन में इंटीग्रेट करें।
* इमेज और चार्ट सहित स्टैटिक एक्सपोर्ट के लिए `HtmlSaveOptions` क्लास का उपयोग करें।
* **इंटरैक्टिव HTML टेबल** को WebSocket बैकएंड के साथ जोड़ें ताकि संपादन को मूल Excel फ़ाइल में वापस सहेजा जा सके।

कोडिंग का आनंद लें, और स्प्रेडशीट्स को वेब‑तैयार, सहयोगी अनुभवों में बदलने का मज़ा लें!


## आप अगला क्या सीखें?

निम्नलिखित ट्यूटोरियल्स उन विषयों को कवर करते हैं जो इस गाइड में दिखाए गए तकनीकों पर आधारित हैं। प्रत्येक संसाधन में पूर्ण कार्यशील कोड उदाहरण और चरण‑दर‑चरण व्याख्याएँ शामिल हैं, जिससे आप अतिरिक्त API फीचर्स में महारत हासिल कर सकें और अपने प्रोजेक्ट्स में वैकल्पिक इम्प्लीमेंटेशन एप्रोच को एक्सप्लोर कर सकें।

- [Aspose.Cells for Java के साथ बॉर्डर स्टाइल को बनाए रखते हुए Excel को HTML में निर्यात करें](/cells/english/java/workbook-operations/aspose-cells-java-export-excel-html-border-styles/)
- [IStreamProvider & Aspose.Cells for Java का उपयोग करके Excel को HTML में निर्यात: एक व्यापक गाइड](/cells/english/java/workbook-operations/export-excel-html-streamprovider-aspose-cells-java/)
- [Aspose.Cells Java का उपयोग करके Excel डेटा को HTML5 में निर्यात करने का तरीका](/cells/english/java/import-export/aspose-cells-java-export-excel-html5/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}