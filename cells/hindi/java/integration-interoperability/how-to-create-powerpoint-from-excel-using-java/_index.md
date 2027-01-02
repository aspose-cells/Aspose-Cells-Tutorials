---
category: general
date: 2027-01-01
description: Java के साथ Excel से PowerPoint बनाएं। Excel को PPTX में बदलें, Excel
  को PPTX में निर्यात करें, और कुछ स्पष्ट चरणों में Excel को PowerPoint के रूप में
  सहेजें।
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create powerpoint from excel
- convert excel to pptx
- convert xlsx to pptx
- save excel as powerpoint
- export excel to pptx
language: hi
lastmod: 2027-01-01
og_description: जावा का उपयोग करके एक्सेल से पावरपॉइंट बनाएं। यह ट्यूटोरियल दिखाता
  है कि एक्सेल को PPTX में कैसे बदलें, एक्सेल को PPTX में निर्यात करें, और Aspose.Cells
  के साथ एक्सेल को पावरपॉइंट के रूप में सहेजें।
og_image_alt: Screenshot of Java code that creates a PowerPoint file from an Excel
  workbook
og_title: जावा का उपयोग करके एक्सेल से पावरपॉइंट बनाएं – चरण-दर-चरण गाइड
schemas:
- author: Aspose
  dateModified: '2027-01-01'
  description: Create PowerPoint from Excel with Java. Convert Excel to PPTX, export
    Excel to PPTX, and save Excel as PowerPoint in a few clear steps.
  headline: How to create PowerPoint from Excel using Java
  type: TechArticle
- description: Create PowerPoint from Excel with Java. Convert Excel to PPTX, export
    Excel to PPTX, and save Excel as PowerPoint in a few clear steps.
  name: How to create PowerPoint from Excel using Java
  steps:
  - name: Expected output
    text: 'When you run the program, you should see:'
  - name: Converting a large workbook
    text: 'If the source Excel file contains many sheets or high‑resolution images,
      you may run into memory pressure. Consider enabling streaming mode:'
  - name: Preserving sheet order
    text: 'Aspose.Cells follows the original sheet order when creating slides. If
      you need a custom order, rearrange the sheets before saving:'
  - name: Converting only selected sheets
    text: 'You can limit the conversion to specific worksheets:'
  - name: Exporting to PDF instead of PPTX
    text: 'If you later decide to **convert xlsx to pptx** and then to PDF, you can
      reuse the same `PdfSaveOptions` but change the format:'
  - name: Next steps
    text: '* Explore **convert xlsx to pptx** with custom slide layouts by using `Worksheet.getPageSetup()`
      to control slide dimensions. * Combine this conversion with **Apache POI** if
      you need to manipulate Excel files before exporting. * Automate batch processing:
      loop over a directory of `.xlsx` files and '
  type: HowTo
tags:
- Java
- Aspose.Cells
- Excel
- PowerPoint
- File conversion
title: जावा का उपयोग करके एक्सेल से पावरपॉइंट कैसे बनाएं
url: /hi/java/integration-interoperability/how-to-create-powerpoint-from-excel-using-java/
---

# Excel से PowerPoint बनाना Java का उपयोग करके

यदि आपको Java एप्लिकेशन में **Excel से PowerPoint बनाना** है, तो यह गाइड आपको एक पूर्ण, तैयार‑चलाने योग्य समाधान देता है। आप देखेंगे कि कैसे **Excel को PPTX में बदलें**, वर्कबुक के चार्ट और टेबल निर्यात करें, और परिणाम को PowerPoint प्रस्तुति के रूप में सहेजें—सभी Aspose.Cells for Java लाइब्रेरी के साथ।

ट्यूटोरियल में वह सब कुछ शामिल है जिसकी आपको आवश्यकता है: आवश्यक डिपेंडेंसीज़, पूर्ण कोड लिस्टिंग, प्रत्येक लाइन के महत्व की व्याख्याएँ, और बड़े वर्कबुक या कस्टम शीट लेआउट जैसे सामान्य किनारे के मामलों को संभालने के टिप्स। अंत तक, आप इस रूपांतरण को किसी भी Java प्रोजेक्ट में एकीकृत कर पाएँगे।

## आवश्यकताएँ

शुरू करने से पहले सुनिश्चित करें कि आपके पास है:

* Java Development Kit 17 या नया।  
* Maven 3.6+ (या Gradle, यदि आप पसंद करते हैं)।  
* एक वैध Aspose.Cells for Java लाइसेंस (नि:शुल्क मूल्यांकन परीक्षण के लिए काम करता है)।  
* एक Excel फ़ाइल (`.xlsx`) जिसमें वह डेटा या चार्ट हों जो आप PowerPoint फ़ाइल में दिखाना चाहते हैं।

> **प्रो टिप:** Excel फ़ाइल को अपने प्रोजेक्ट के `resources` फ़ोल्डर के समान डायरेक्टरी में रखें ताकि पाथ‑संबंधी त्रुटियों से बचा जा सके।

## अपने प्रोजेक्ट में Aspose.Cells जोड़ें

यदि आप Maven का उपयोग करते हैं, तो अपनी `pom.xml` में निम्न डिपेंडेंसी जोड़ें:

```xml
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-cells</artifactId>
    <version>24.9</version> <!-- Use the latest version -->
</dependency>
```

Gradle के लिए, इस लाइन को `build.gradle` में रखें:

```gradle
implementation 'com.aspose:aspose-cells:24.9'
```

ये कॉर्डिनेट्स **Aspose.Cells** लाइब्रेरी को लाते हैं, जो रूपांतरण कोड में उपयोग की जाने वाली `Workbook`, `PdfSaveOptions`, और `SaveFormat` क्लासेज़ प्रदान करती है।

## चरण 1: चार्ट वाले वर्कबुक को लोड करें

पहला ऑपरेशन Excel वर्कबुक को खोलना है। `Workbook` पूरी फ़ाइल को मेमोरी में पढ़ता है, जिससे आप शीट्स, चार्ट और फ़ॉर्मेटिंग तक पहुँच सकते हैं।

```java
import com.aspose.cells.Workbook;
import com.aspose.cells.SaveFormat;

public class ExcelToPowerPoint {
    public static void main(String[] args) throws Exception {
        // Load the workbook containing the charts and data
        Workbook workbook = new Workbook("src/main/resources/charts.xlsx");
```

*यह क्यों महत्वपूर्ण है:* वर्कबुक को लोड करने से फ़ाइल फ़ॉर्मेट की वैधता जांची जाती है और सभी आंतरिक ऑब्जेक्ट तैयार होते हैं। यदि फ़ाइल गायब या भ्रष्ट है, तो Aspose.Cells स्पष्ट `FileNotFoundException` या `CellsException` फेंकता है, जिसे आप पकड़ कर उपयोगकर्ता‑अनुकूल त्रुटि संदेश दिखा सकते हैं।

## चरण 2: PowerPoint निर्यात के लिए सेव विकल्प कॉन्फ़िगर करें

Aspose.Cells `PdfSaveOptions` का उपयोग करता है यह नियंत्रित करने के लिए कि Excel कंटेंट को PowerPoint (`.pptx`) में बदलते समय कैसे अनुवादित किया जाए। **Editable text boxes** को सक्षम करने से परिणामस्वरूप PPTX में टेक्स्ट शैप्स को सीधे PowerPoint में संपादित किया जा सकता है।

```java
        // Create save options specific to PPTX conversion
        com.aspose.cells.PdfSaveOptions saveOptions = new com.aspose.cells.PdfSaveOptions();
        // Export shapes as editable text boxes so users can modify them later
        saveOptions.setExportEditableTextBoxes(true);
```

*यह क्यों महत्वपूर्ण है:* डिफ़ॉल्ट रूप से, शैप्स स्थैतिक इमेज़ के रूप में रेंडर होते हैं, जिससे अंतिम उपयोगकर्ता शीर्षक या लेबल नहीं बदल पाते। `setExportEditableTextBoxes(true)` सेट करने से मूल टेक्स्ट को PowerPoint टेक्स्ट फ्रेम के रूप में संरक्षित किया जाता है, जिससे रूपांतरण **save excel as powerpoint** वास्तव में डाउनस्ट्रीम एडिटिंग के लिए उपयोगी बन जाता है।

## चरण 3: वर्कबुक को PowerPoint फ़ाइल के रूप में सहेजें

अब आप Aspose.Cells को बताते हैं कि वर्कबुक को `.pptx` फ़ाइल के रूप में लिखे। `save` मेथड आउटपुट पाथ और `SaveFormat.PPTX` कॉन्स्टेंट लेता है।

```java
        // Save the workbook as a PowerPoint presentation
        workbook.save("output/presentation.pptx", SaveFormat.PPTX, saveOptions);
        System.out.println("PowerPoint file created successfully.");
    }
}
```

*यह क्यों महत्वपूर्ण है:* `save` कॉल भारी काम करती है: प्रत्येक वर्कशीट एक स्लाइड में बदल जाती है, चार्ट PowerPoint चार्ट ऑब्जेक्ट बनते हैं, और टेबल संपादन योग्य PowerPoint टेबल बनते हैं। यह मेथड पिछले चरण में सेट किए गए विकल्पों को सम्मानित करता है, इसलिए परिणामस्वरूप फ़ाइल पूरी तरह से संपादन योग्य होती है।

## पूर्ण, चलाने योग्य उदाहरण

तीन चरणों को मिलाकर आपको एक स्व-निहित Java क्लास मिलती है जिसे आप तुरंत कंपाइल और रन कर सकते हैं:

```java
import com.aspose.cells.Workbook;
import com.aspose.cells.SaveFormat;
import com.aspose.cells.PdfSaveOptions;

public class ExcelToPowerPoint {
    public static void main(String[] args) throws Exception {
        // 1️⃣ Load the workbook containing the charts
        Workbook workbook = new Workbook("src/main/resources/charts.xlsx");

        // 2️⃣ Configure export options to keep text editable
        PdfSaveOptions saveOptions = new PdfSaveOptions();
        saveOptions.setExportEditableTextBoxes(true);   // makes shapes editable in PPTX

        // 3️⃣ Convert Excel to PPTX and write the file
        workbook.save("output/presentation.pptx", SaveFormat.PPTX, saveOptions);

        System.out.println("PowerPoint file created successfully at output/presentation.pptx");
    }
}
```

### अपेक्षित आउटपुट

प्रोग्राम चलाने पर आपको यह दिखना चाहिए:

```
PowerPoint file created successfully at output/presentation.pptx
```

`output/presentation.pptx` को Microsoft PowerPoint में खोलें। प्रत्येक वर्कशीट एक अलग स्लाइड के रूप में दिखाई देती है, चार्ट पूरी तरह कार्यशील होते हैं, और सभी टेक्स्ट बॉक्स सीधे संपादित किए जा सकते हैं।

## सामान्य विविधताओं और किनारे के मामलों को संभालना

### बड़े वर्कबुक को बदलना

यदि स्रोत Excel फ़ाइल में कई शीट्स या हाई‑रेज़ोल्यूशन इमेज़ हैं, तो मेमोरी प्रेशर हो सकता है। स्ट्रीमिंग मोड सक्षम करने पर विचार करें:

```java
PdfSaveOptions saveOptions = new PdfSaveOptions();
saveOptions.setExportEditableTextBoxes(true);
saveOptions.setUseMemoryCache(true); // reduces heap usage
```

### शीट क्रम को बनाए रखना

Aspose.Cells स्लाइड बनाते समय मूल शीट क्रम का पालन करता है। यदि आपको कस्टम क्रम चाहिए, तो सहेजने से पहले शीट्स को पुनः व्यवस्थित करें:

```java
workbook.getWorksheets().moveTo(2, 0); // move sheet at index 2 to the first position
```

### केवल चयनित शीट्स को बदलना

आप रूपांतरण को विशिष्ट वर्कशीट्स तक सीमित कर सकते हैं:

```java
saveOptions.setSheetIndex(0); // export only the first sheet as a slide
```

### PPTX के बजाय PDF में निर्यात करना

यदि बाद में आप **convert xlsx to pptx** करके फिर PDF बनाना चाहते हैं, तो आप वही `PdfSaveOptions` उपयोग कर सकते हैं लेकिन फ़ॉर्मेट बदलें:

```java
workbook.save("output/presentation.pdf", SaveFormat.PDF, saveOptions);
```

## सर्वोत्तम प्रथाएँ और समस्या निवारण

| स्थिति                              | सिफारिशित कार्रवाई |
|------------------------------------|----------------------|
| `java.lang.OutOfMemoryError`       | `setUseMemoryCache(true)` सक्षम करें और JVM `-Xmx` फ़्लैग बढ़ाएँ। |
| Text boxes appear as images        | `save` से पहले `setExportEditableTextBoxes(true)` सेट है या नहीं, जाँचें। |
| Slides are missing charts          | सुनिश्चित करें कि Excel फ़ाइल में चार्ट छिपे नहीं हैं; Aspose.Cells छिपी वस्तुओं को छोड़ देता है। |
| License exception                  | वर्कबुक लोड करने से पहले `License license = new License(); license.setLicense("Aspose.Cells.lic");` के साथ एक वैध Aspose.Cells लाइसेंस लागू करें। |

## निष्कर्ष

आप अब जानते हैं कि Java और Aspose.Cells का उपयोग करके **Excel से PowerPoint बनाना** कैसे किया जाता है। ट्यूटोरियल ने दिखाया कि कैसे **Excel को PPTX में बदलें**, **Excel को PPTX में निर्यात करें**, और **Excel को PowerPoint के रूप में सहेजें** जबकि संपादन योग्य टेक्स्ट को संरक्षित रखें। `PdfSaveOptions` को समायोजित करके और मेमोरी विचारों को संभालकर, आप इस समाधान को विभिन्न वास्तविक‑दुनिया परिदृश्यों में लागू कर सकते हैं।

### अगले कदम

* कस्टम स्लाइड लेआउट के साथ **convert xlsx to pptx** का अन्वेषण करें, `Worksheet.getPageSetup()` का उपयोग करके स्लाइड आयाम नियंत्रित करें।  
* यदि आपको निर्यात से पहले Excel फ़ाइलों को बदलना है तो इस रूपांतरण को **Apache POI** के साथ मिलाएँ।  
* बैच प्रोसेसिंग को स्वचालित करें: `.xlsx` फ़ाइलों की डायरेक्टरी पर लूप चलाएँ और प्रत्येक के लिए PowerPoint जनरेट करें।

विभिन्न चार्ट प्रकार, टेबल स्टाइल, और स्लाइड ट्रांज़िशन के साथ प्रयोग करने में संकोच न करें। वही पैटर्न अन्य दस्तावेज़ फ़ॉर्मेट्स के लिए भी काम करता है, इसलिए आप इसे PDFs, इमेजेज, या यहाँ तक कि HTML रिपोर्ट्स को Excel डेटा से जनरेट करने के लिए भी विस्तारित कर सकते हैं। Happy coding!

## आगे आप क्या सीखें?

निम्नलिखित ट्यूटोरियल्स उन विषयों को कवर करते हैं जो इस गाइड में दिखाए गए तकनीकों पर आधारित हैं। प्रत्येक संसाधन में पूर्ण कार्यशील कोड उदाहरण और चरण‑दर‑चरण व्याख्याएँ शामिल हैं, जिससे आप अतिरिक्त API फीचर्स में महारत हासिल कर सकें और अपने प्रोजेक्ट्स में वैकल्पिक कार्यान्वयन दृष्टिकोणों का अन्वेषण कर सकें।

- [Excel से PowerPoint बनाना – पूर्ण Java गाइड](/cells/english/java/integration-interoperability/create-powerpoint-from-excel-full-java-guide/)
- [Aspose.Cells के साथ Java में Excel शीट को PowerPoint में निर्यात कैसे करें](/cells/english/java/excel-import-export/how-to-export-excel-sheet-to-powerpoint-with-aspose-cells-in/)
- [Java का उपयोग करके Excel से PowerPoint में आकार निर्यात कैसे करें](/cells/english/java/integration-interoperability/how-to-export-shape-from-excel-to-powerpoint-using-java/)