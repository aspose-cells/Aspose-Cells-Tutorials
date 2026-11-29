---
category: general
date: 2026-11-28
description: Aspose.Cells के साथ Excel से txt निर्यात कैसे करें। महत्वपूर्ण अंकों
  को सेट करना, महत्वपूर्ण अंकों को बनाए रखना, और कुछ चरणों में वर्कबुक को txt के रूप
  में सहेजना सीखें।
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to export txt
- set significant digits
- keep significant digits
- export excel to txt
- save workbook as txt
language: hi
lastmod: 2026-11-28
og_description: Aspose.Cells का उपयोग करके Excel से txt निर्यात कैसे करें। यह गाइड
  आपको दिखाता है कि महत्वपूर्ण अंकों को कैसे सेट करें, महत्वपूर्ण अंकों को कैसे बनाए
  रखें, और वर्कबुक को प्रभावी ढंग से txt के रूप में कैसे सहेजें।
og_image_alt: Screenshot of Java code that demonstrates how to export txt from Excel
  while preserving significant digits
og_title: जावा के साथ एक्सेल से txt निर्यात कैसे करें – पूर्ण चरण-दर-चरण गाइड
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
title: जावा और Aspose.Cells का उपयोग करके एक्सेल से txt निर्यात कैसे करें
url: /hi/java/excel-import-export/how-to-export-txt-from-excel-using-java-and-aspose-cells/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Excel से txt निर्यात करने के लिए Java और Aspose.Cells का उपयोग कैसे करें

यदि आपको Excel वर्कबुक से **how to export txt** निर्यात करने की आवश्यकता है, तो यह गाइड एक पूर्ण समाधान प्रदान करता है। आप देखेंगे कि महत्वपूर्ण अंकों को कैसे सेट किया जाए, महत्वपूर्ण अंकों को कैसे रखा जाए, और अंत में कुछ ही Java कोड लाइनों के साथ वर्कबुक को txt के रूप में कैसे सहेजा जाए।

डेटा को प्लेन‑टेक्स्ट फ़ाइलों में निर्यात करना डेटा पाइपलाइनों, लेगेसी सिस्टमों, या सरल रिपोर्टिंग के लिए एक सामान्य आवश्यकता है। नीचे दिया गया उदाहरण Aspose.Cells for Java लाइब्रेरी का उपयोग करता है, जो TXT रूपांतरण प्रक्रिया पर सूक्ष्म नियंत्रण प्रदान करती है। इस ट्यूटोरियल के अंत तक आपके पास एक चलाने योग्य प्रोग्राम होगा जो एक Excel फ़ाइल बनाता है, संख्यात्मक मानों को विशिष्ट संख्या के महत्वपूर्ण अंकों के साथ फॉर्मेट करता है, और परिणाम को एक TXT फ़ाइल में लिखता है।

## आवश्यकताएँ

* Java Development Kit 17 (या बाद का) स्थापित हो।
* निर्भरताओं को प्रबंधित करने के लिए Maven या Gradle।
* एक सक्रिय Aspose.Cells for Java लाइसेंस (मुफ़्त ट्रायल मूल्यांकन के लिए काम करता है)।
* Java सिंटैक्स और Maven प्रोजेक्ट संरचना की बुनियादी परिचितता।

## चरण 1: Maven प्रोजेक्ट सेट अप करें

एक नया Maven प्रोजेक्ट बनाएं या मौजूदा प्रोजेक्ट में Aspose.Cells निर्भरता जोड़ें।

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

निर्भरता जोड़ने से लाइब्रेरी और उसकी ट्रांज़िटिव JARs डाउनलोड हो जाते हैं, इसलिए आप API को मैन्युअल JAR हैंडलिंग के बिना उपयोग कर सकते हैं।

## चरण 2: एक वर्कबुक बनाएं और एक छोटा संख्यात्मक मान लिखें

पहला कोड ब्लॉक एक नया `Workbook` ऑब्जेक्ट बनाता है, डिफ़ॉल्ट वर्कशीट तक पहुंचता है, और सेल **A1** में एक छोटा संख्या डालता है। यह मान दिखाएगा कि **set significant digits** विकल्प आउटपुट को कैसे प्रभावित करता है।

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

`putValue` मेथड कच्चे डबल‑प्रिसिशन संख्या को संग्रहीत करता है। इस चरण में वर्कबुक केवल मेमोरी में ही मौजूद है।

## चरण 3: महत्वपूर्ण अंकों को रखने के लिए TXT सहेजने विकल्प कॉन्फ़िगर करें

Aspose.Cells `TxtSaveOptions` क्लास प्रदान करता है, जो आपको नियंत्रित करने देता है कि संख्याएँ प्लेन‑टेक्स्ट फ़ाइल में कैसे लिखी जाएँ। `setSignificantDigitsCount` मेथड निर्यातकर्ता को **keep significant digits** करने के लिए कहता है, बजाय एक स्थिर दशमलव फ़ॉर्मेट के उपयोग के।

```java
        // Configure TXT save options
        TxtSaveOptions txtOptions = new TxtSaveOptions();
        // Retain 5 significant digits when exporting
        txtOptions.setSignificantDigitsCount(5); // keep significant digits
```

`5` पर काउंट सेट करने का मतलब है कि आउटपुट मूल मान के पहले पाँच गैर‑शून्य अंकों को शामिल करेगा, चाहे उसका आकार कुछ भी हो। यह **export excel to txt** आवश्यकता का मुख्य भाग है जब सटीकता महत्वपूर्ण हो।

## चरण 4: कॉन्फ़िगर किए गए विकल्पों का उपयोग करके वर्कबुक को txt के रूप में सहेजें

अब आप `save` मेथड को कॉल करते हैं, वांछित फ़ाइल पाथ और `TxtSaveOptions` इंस्टेंस पास करते हुए। यह चरण **save workbook as txt** ऑपरेशन को पूरा करता है।

```java
        // Save the workbook as a TXT file
        String outputPath = "output/SigDigits.txt";
        workbook.save(outputPath, txtOptions);
    }
}
```

प्रोग्राम चलाने से `output` फ़ोल्डर में `SigDigits.txt` नाम की फ़ाइल बनती है। फ़ाइल में एक ही पंक्ति होती है:

```
0.00012346
```

ध्यान दें कि संख्या पाँच महत्वपूर्ण अंकों (`12346`) तक गोल की गई है, जो **step 3** की कॉन्फ़िगरेशन से मेल खाती है। यदि आप `setSignificantDigitsCount` को `3` बदलते हैं, तो फ़ाइल में `0.000123` होगा।

## पूर्ण कार्यशील उदाहरण

नीचे पूर्ण Java स्रोत फ़ाइल है, जिसे संकलित और चलाने के लिए तैयार है। अतिरिक्त कोड की आवश्यकता नहीं है।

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

### अपेक्षित आउटपुट

चलाने के बाद, `output/SigDigits.txt` खोलें। आपको यह दिखना चाहिए:

```
0.00012346
```

फ़ाइल में संख्यात्मक मान ठीक पाँच महत्वपूर्ण अंकों के साथ फॉर्मेट किया गया है, जो दर्शाता है कि **set significant digits** फीचर इच्छित रूप से काम करता है।

## क्यों उपयोग करें महत्वपूर्ण अंक स्थिर दशमलव के बजाय?

* **Data integrity** – कुछ वैज्ञानिक या वित्तीय डेटासेट्स को कई क्रमों के आकार में समान सापेक्ष सटीकता की आवश्यकता होती है। स्थिर दशमलव या तो महत्वपूर्ण जानकारी को काट सकते हैं या अनावश्यक ट्रेलिंग ज़ीरो जोड़ सकते हैं।
* **Compatibility** – लेगेसी सिस्टम जो प्लेन‑टेक्स्ट को उपभोग करते हैं, अक्सर संख्याओं को वैज्ञानिक नोटेशन या विशिष्ट सटीकता के साथ अपेक्षित रखते हैं। महत्वपूर्ण अंकों को नियंत्रित करने से आप इन अपेक्षाओं को पोस्ट‑प्रोसेसिंग के बिना पूरा कर सकते हैं।
* **Readability** – जब डेटा को अंतिम उपयोगकर्ताओं को प्रस्तुत किया जाता है, तो कम लेकिन सार्थक अंक स्पष्टता को बढ़ाते हैं।

## सामान्य विविधताएँ और किनारे के मामलों

### पूरी रेंज निर्यात करना

यदि आपको पूरे शीट के बजाय किसी विशिष्ट रेंज के लिए **export excel to txt** करने की आवश्यकता है, तो `TxtSaveOptions` पर `setRange` प्रॉपर्टी सेट करें।

```java
txtOptions.setRange("A1:B10"); // only export cells A1 through B10
```

### कस्टम डिलिमिटर का उपयोग

डिफ़ॉल्ट रूप से Aspose.Cells कॉलम को टैब कैरेक्टर से अलग करता है। डिलिमिटर बदलने के लिए (जैसे कॉमा), उपयोग करें:

```java
txtOptions.setSeparator(',');
```

### खाली सेल्स को संभालना

खाली सेल्स को खाली स्ट्रिंग के रूप में लिखा जाता है। यदि आप `NULL` जैसे प्लेसहोल्डर को पसंद करते हैं, तो कॉन्फ़िगर करें:

```java
txtOptions.setEmptyCellString("NULL");
```

### बड़े वर्कबुक्स

जब आप ऐसे वर्कशीट्स से निपट रहे हों जिनमें मिलियन पंक्तियाँ हों, तो मेमोरी खपत कम करने के लिए स्ट्रीमिंग सक्षम करें:

```java
txtOptions.setEnableMemoryOptimization(true);
```

## प्रो टिप्स

* **Reuse the same `TxtSaveOptions`** ऑब्जेक्ट को कई सहेजने के लिए पुन: उपयोग करें यदि फॉर्मेटिंग नियम स्थिर रहें। इससे दोहराए गए ऑब्जेक्ट निर्माण से बचा जा सकता है।
* **Validate the output** को जनरेटेड TXT फ़ाइल को `BufferedReader` में पढ़कर और अंकों की संख्या जाँचकर वैध करें। ऑटोमेटेड टेस्ट यह सुनिश्चित करने में मदद करते हैं कि **keep significant digits** सेटिंग कभी घटे नहीं।
* **License placement** – अपने Aspose.Cells लाइसेंस फ़ाइल (`Aspose.Total.lic`) को क्लासपाथ रूट में रखें। वर्कबुक बनाने से पहले `License license = new License(); license.setLicense("Aspose.Total.lic");` कॉल करें ताकि मूल्यांकन वॉटरमार्क से बचा जा सके।

## निष्कर्ष

अब आप जानते हैं कि Java और Aspose.Cells का उपयोग करके Excel वर्कबुक से **how to export txt** कैसे किया जाता है, **set significant digits** कैसे सेट किया जाता है, निर्यातित फ़ाइल में **keep significant digits** कैसे रखा जाता है, और **save workbook as txt** को आउटपुट फ़ॉर्मेट पर पूर्ण नियंत्रण के साथ कैसे सहेजा जाता है। यह दृष्टिकोण सिंगल‑सेल उदाहरणों के साथ-साथ बड़े डेटा सेटों के लिए भी काम करता है, और यह आपको विभिन्न डाउनस्ट्रीम सिस्टमों के लिए निर्यात प्रक्रिया को अनुकूलित करने की लचीलापन देता है।

आगे, संबंधित विषयों का अन्वेषण करें जैसे **export excel to csv**, **convert Excel to JSON with Aspose.Cells**, या **apply custom number formats before export**। इनमें से प्रत्येक समान API सतह पर आधारित है और आपके डेटा‑एक्सचेंज वर्कफ़्लो को और अधिक सुव्यवस्थित कर सकता है।

अपने प्रोजेक्ट की सटीक आवश्यकताओं के अनुसार विभिन्न अंक गणना, डिलिमिटर, और रेंज चयन के साथ प्रयोग करने में संकोच न करें। कोडिंग का आनंद लें!

## आगे आप क्या सीखें?

निम्नलिखित ट्यूटोरियल्स निकट-संबंधित विषयों को कवर करते हैं जो इस गाइड में दिखाए गए तकनीकों पर आधारित हैं। प्रत्येक संसाधन में पूर्ण कार्यशील कोड उदाहरण और चरण‑दर‑चरण व्याख्याएँ शामिल हैं जो आपको अतिरिक्त API फीचर्स में महारत हासिल करने और अपने प्रोजेक्ट्स में वैकल्पिक कार्यान्वयन दृष्टिकोणों का अन्वेषण करने में मदद करती हैं।

- [Save Excel as txt – Complete C# Guide to Export Numbers with Significant Digits](/cells/english/net/converting-excel-files-to-other-formats/save-excel-as-txt-complete-c-guide-to-export-numbers-with-si/)
- [How to export Excel to TXT with limited significant digits using Java](/cells/english/java/excel-import-export/how-to-export-excel-to-txt-with-limited-significant-digits-u/)
- [Set Custom Cell Separator – Export Excel Table to TXT](/cells/english/java/excel-import-export/set-custom-cell-separator-export-excel-table-to-txt/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}