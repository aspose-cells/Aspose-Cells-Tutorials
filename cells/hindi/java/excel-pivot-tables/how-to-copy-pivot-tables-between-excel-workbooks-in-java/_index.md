---
category: general
date: 2027-01-01
description: Aspose.Cells का उपयोग करके जावा में पिवट टेबल्स को कैसे कॉपी करें। पिवट
  टेबल्स को डुप्लिकेट करना, पिवट टेबल रेंज को परिभाषित करना, और वर्कबुक्स के बीच रेंज
  कॉपी करना सीखें।
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to copy pivot
- duplicate pivot table
- duplicate excel pivot
- define pivot table range
- copy range between workbooks
language: hi
lastmod: 2027-01-01
og_description: Aspose.Cells के साथ जावा में पिवट टेबल्स को कैसे कॉपी करें। यह गाइड
  आपको पिवट टेबल्स को डुप्लिकेट करने, पिवट टेबल रेंज निर्धारित करने, और वर्कबुक्स
  के बीच रेंज कॉपी करने का तरीका दिखाता है।
og_image_alt: Screenshot showing how to copy pivot tables between Excel workbooks
  in Java
og_title: जावा में एक्सेल वर्कबुक के बीच पिवट टेबल्स को कैसे कॉपी करें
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
title: जावा में एक्सेल वर्कबुक्स के बीच पिवट टेबल्स कैसे कॉपी करें
url: /hi/java/excel-pivot-tables/how-to-copy-pivot-tables-between-excel-workbooks-in-java/
---

# Excel कार्यपुस्तिकाओं के बीच Pivot तालिकाएँ Java में कैसे कॉपी करें

यदि आपको एक कार्यपुस्तिका से दूसरी कार्यपुस्तिका में **how to copy pivot** तालिकाएँ कॉपी करनी हों, तो यह गाइड आपको एक पूर्ण, तैयार‑से‑चलाने वाला समाधान देता है। चाहे आप रिपोर्टिंग इंजन बना रहे हों या डेटा समेकन को स्वचालित कर रहे हों, आप देखेंगे कि Pivot तालिका को उसकी परिभाषा या स्वरूपण खोए बिना कैसे डुप्लिकेट किया जाता है।

Pivot तालिका को कॉपी करना केवल कच्चे सेल्स को स्थानांतरित करने से अधिक है; आपको Pivot कैश और अंतर्निहित रेंज को संरक्षित रखना होगा। नीचे दिए गए चरणों में हम Aspose.Cells for Java लाइब्रेरी का उपयोग करके **duplicate pivot table** ऑब्जेक्ट्स, **define pivot table range**, और **copy range between workbooks** करेंगे।

## आपको क्या चाहिए

- Java 17 या नया (कोड JDK 8+ के साथ भी कम्पाइल होता है)
- Aspose.Cells for Java (संस्करण 23.10 या बाद का) – पहले कोड ब्लॉक में दिखाए गए Maven डिपेंडेंसी को जोड़ें
- दो Excel फ़ाइलें: एक स्रोत कार्यपुस्तिका जिसमें Pivot तालिका है और एक खाली गंतव्य कार्यपुस्तिका (ट्यूटोरियल स्वचालित रूप से गंतव्य बनाता है)

## चरण 1: अपने प्रोजेक्ट में Aspose.Cells जोड़ें

```xml
<!-- pom.xml -->
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-cells</artifactId>
    <version>23.10</version>
</dependency>
```

डिपेंडेंसी जोड़ने से `Workbook`, `Worksheet`, और `Range` क्लास उपलब्ध हो जाती हैं। बिल्ड समाप्त होने के बाद, आप Java कोड लिखना शुरू कर सकते हैं जो **how to copy pivot** डेटा को संभालता है।

## चरण 2: स्रोत कार्यपुस्तिका लोड करें और Pivot तालिका रेंज खोजें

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

**Why we define the range**: Aspose.Cells Pivot तालिका को सेल्स के समूह के रूप में मानता है। Pivot को कवर करने वाला `Range` स्पष्ट रूप से बनाकर, हम सुनिश्चित करते हैं कि कैश और फ़ील्ड सेटिंग्स डेटा के साथ जाएँ। इस चरण को छोड़ने से अक्सर केवल मानों की साधारण कॉपी बनती है, जो **duplicate excel pivot** ऑपरेशन्स के उद्देश्य को नकारता है।

## चरण 3: गंतव्य कार्यपुस्तिका बनाएं

```java
        // Create an empty workbook that will receive the copied pivot
        Workbook destinationWorkbook = new Workbook();
        Worksheet destinationWorksheet = destinationWorkbook.getWorksheets().get(0);
```

एक नई कार्यपुस्तिका बनाने से यह सुनिश्चित होता है कि गंतव्य में पहले से कोई टकराव वाला Pivot कैश न हो। यह तरीका **duplicate pivot table** ऑब्जेक्ट्स को बनाने का सबसे सुरक्षित तरीका है।

## चरण 4: परिभाषित रेंज कॉपी करें – "copy range between workbooks" का मूल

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

`copyRange` मेथड `pivotRange` के भीतर सब कुछ कॉपी करता है, जिसमें Pivot कैश, फ़ील्ड सेटिंग्स, और फ़ॉर्मेटिंग शामिल हैं। इस कॉल के बाद, गंतव्य कार्यपुस्तिका में एक **duplicate excel pivot** होता है जो मूल की तरह ही व्यवहार करता है।

### कोड क्या करता है, चरण दर चरण

1. **Loads** स्रोत फ़ाइल (`source.xlsx`) को लोड करता है।  
2. **Defines** वह सटीक क्षेत्र जो Pivot को रखता है (`A1:G20`) को परिभाषित करता है।  
3. **Creates** कैश टकराव से बचने के लिए एक नई कार्यपुस्तिका बनाता है।  
4. **Copies** स्रोत से गंतव्य तक रेंज कॉपी करता है, Pivot परिभाषा को संरक्षित रखते हुए।  
5. **Saves** परिणाम को `dest.xlsx` के रूप में सहेजता है।

## चरण 5: डुप्लिकेट किए गए Pivot की जाँच करें

Excel में `dest.xlsx` खोलें:

- Pivot तालिका पहली शीट की सेल `A1` में दिखाई देती है।  
- Pivot को रिफ्रेश करने पर मूल के समान डेटा स्रोत दिखता है।  
- फ़ॉर्मेटिंग (कॉलम चौड़ाई, नंबर फ़ॉर्मेट) बरकरार रहती है।

यदि आपको कई Pivot कॉपी करने हैं, तो उपयुक्त रेंज पतों के साथ **Step 2** दोहराएँ और प्रत्येक के लिए `copyRange` कॉल करें।

## सामान्य किनारी मामलों को संभालना

| Situation | How to address it |
|-----------|-------------------|
| **Pivot uses an external data source** | कॉपी करने के बाद, लिंक को पुनः स्थापित करने के लिए `pivotTable.refresh()` कॉल करें, या मैन्युअल रूप से डेटा स्रोत को `pivotTable.setDataSource("Sheet1!A1:D100")` के साथ सेट करें। |
| **Multiple worksheets contain related pivots** | प्रत्येक स्रोत शीट के लिए एक गंतव्य शीट बनाएं, फिर रेंज को मिलती‑जुलती शीट में कॉपी करें। |
| **Preserving slicers or timelines** | Slicers अलग ऑब्जेक्ट होते हैं; उन्हें `destinationWorksheet.getShapes().addCopy(sourceWorksheet.getShapes().get(i))` के साथ कॉपी करें। |
| **Large workbooks ( > 10 MB )** | लोड करने से पहले मेमोरी दबाव कम करने के लिए `WorkbookSettings.setMemorySetting(MemorySetting.MEMORY_PREFERENCE)` का उपयोग करें। |

इन विविधताओं से आपका **duplicate excel pivot** लॉजिक वास्तविक‑दुनिया के परिदृश्यों में मजबूत बना रहता है।

## प्रो टिप: भविष्य‑सुरक्षित कॉपी के लिए नेम्ड रेंजेज़ का उपयोग करें

`"A1:G20"` को हार्ड‑कोड करने के बजाय, स्रोत कार्यपुस्तिका में एक नेम्ड रेंज परिभाषित करें (उदा., `PivotArea`)। फिर इसे इस प्रकार प्राप्त करें:

```java
Name pivotName = sourceWorkbook.getWorksheets().getNames().get("PivotArea");
Range pivotRange = pivotName.getRange();
```

यदि Pivot विस्तारित होता है तो नेम्ड रेंजेज़ स्वचालित रूप से अनुकूलित हो जाते हैं, इसलिए आपका **how to copy pivot** स्क्रिप्ट कोड में बदलाव किए बिना वैध रहता है।

## पूर्ण, चलाने योग्य उदाहरण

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

प्रोग्राम चलाने पर *“Pivot table successfully duplicated!”* प्रिंट होता है और `dest.xlsx` बनता है जिसमें मूल Pivot की सटीक कॉपी होती है। यह पूर्ण स्निपेट **how to copy pivot** की आवश्यकता को बिना किसी बाहरी स्क्रिप्ट के पूरा करता है।

## निष्कर्ष

अब आप जानते हैं कि Java में Excel कार्यपुस्तिकाओं के बीच **how to copy pivot** तालिकाएँ कैसे कॉपी करें। **pivot table range** को परिभाषित करके, **copy range between workbooks** का उपयोग करके, और परिणाम सहेजकर, आप एक विश्वसनीय **duplicate pivot table** वर्कफ़्लो प्राप्त करते हैं। अब आप कर सकते हैं:

- स्क्रिप्ट को कई Pivot या शीट्स को संभालने के लिए विस्तारित करें।  
- अधिक इंटरैक्टिविटी के लिए स्लाइसर कॉपी को शामिल करें।  
- प्रक्रिया को बैच जॉब में स्वचालित करें जो दर्जनों रिपोर्टों को समेकित करता है।

उल्लेखित विविधताओं के साथ प्रयोग करने में संकोच न करें, और अपनी सफलता की कहानियाँ टिप्पणियों में साझा करें। कोडिंग का आनंद लें!

## अगला आप क्या सीखें?

निम्नलिखित ट्यूटोरियल्स उन निकट-संबंधित विषयों को कवर करते हैं जो इस गाइड में प्रदर्शित तकनीकों पर आधारित हैं। प्रत्येक संसाधन में पूर्ण कार्यशील कोड उदाहरण और चरण‑दर‑चरण व्याख्याएँ शामिल हैं जो आपको अतिरिक्त API सुविधाओं में निपुण बनने और अपने प्रोजेक्ट्स में वैकल्पिक कार्यान्वयन दृष्टिकोणों का अन्वेषण करने में मदद करती हैं।

- [कार्यपुस्तिकाओं के बीच Pivot तालिका कॉपी करें – चरण‑दर‑चरण Java गाइड](/cells/english/java/excel-pivot-tables/copy-pivot-table-between-workbooks-step-by-step-java-guide/)
- [Aspose.Cells Java का उपयोग करके Pivot तालिकाओं को डुप्लिकेट कैसे करें](/cells/english/java/excel-pivot-tables/how-to-duplicate-pivot-tables-using-aspose-cells-java/)
- [Java में शीट्स के बीच Pivot तालिका कॉपी कैसे करें](/cells/english/java/excel-pivot-tables/how-to-copy-a-pivot-table-between-worksheets-in-java/)