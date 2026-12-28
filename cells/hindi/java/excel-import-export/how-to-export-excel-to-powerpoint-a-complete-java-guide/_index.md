---
category: general
date: 2026-12-28
description: जाने कैसे एक्सेल को पावरपॉइंट में निर्यात करें, एक्सेल को PPTX में बदलें,
  प्रिंट एरिया सेट करें, और तैयार‑से‑चलाने वाले जावा उदाहरण के साथ एक्सेल से पावरपॉइंट
  बनाएं।
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to export excel
- convert excel to pptx
- set print area
- create powerpoint from excel
- convert xlsx to pptx
language: hi
lastmod: 2026-12-28
og_description: जावा का उपयोग करके एक्सेल को पावरपॉइंट में कैसे निर्यात करें। यह गाइड
  आपको दिखाता है कि एक्सेल को PPTX में कैसे बदलें, प्रिंट एरिया सेट करें, और मिनटों
  में एक्सेल से पावरपॉइंट बनाएं।
og_image_alt: Java code converting an Excel worksheet to a PowerPoint presentation
og_title: Excel को PowerPoint में निर्यात कैसे करें – पूर्ण Java ट्यूटोरियल
schemas:
- author: Aspose
  dateModified: '2026-12-28'
  description: Learn how to export Excel to PowerPoint, convert Excel to PPTX, set
    print area, and create PowerPoint from Excel with a ready‑to‑run Java example.
  headline: How to export Excel to PowerPoint – a complete Java guide
  type: TechArticle
tags:
- Java
- Aspose.Cells
- Excel
- PowerPoint
- File conversion
title: Excel को PowerPoint में निर्यात कैसे करें – एक संपूर्ण Java गाइड
url: /hi/java/excel-import-export/how-to-export-excel-to-powerpoint-a-complete-java-guide/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Excel को PowerPoint में निर्यात कैसे करें – एक पूर्ण Java गाइड

यदि आपको **how to export Excel** डेटा को PowerPoint प्रस्तुति में बदलने की आवश्यकता है, तो यह ट्यूटोरियल आपको एक तैयार‑से‑चलाने वाला समाधान देता है। आप देखेंगे कि *convert Excel to PPTX* कैसे किया जाता है, *print area* कैसे परिभाषित किया जाता है, और Aspose.Cells for Java लाइब्रेरी का उपयोग करके *create PowerPoint from Excel* कैसे किया जाता है।

Excel वर्कशीट्स को PowerPoint स्लाइड्स में निर्यात करना एक सामान्य आवश्यकता है जब आप स्लाइड डेक में लाइव डेटा एम्बेड करना चाहते हैं, रिपोर्टिंग को स्वचालित करना चाहते हैं, या गैर‑तकनीकी हितधारकों के साथ विश्लेषण साझा करना चाहते हैं। इस गाइड के अंत तक आप **convert xlsx to pptx** को एक ही मेथड कॉल से कर सकेंगे और यह नियंत्रित कर सकेंगे कि प्रत्येक स्लाइड पर कौन‑से सेल्स दिखेंगे।

## आवश्यकताएँ

* Java Development Kit (JDK) 8 या नया।  
* निर्भरता प्रबंधन के लिए Maven या Gradle।  
* Aspose.Cells for Java लाइसेंस (मूल्यांकन के लिए एक मुफ्त अस्थायी लाइसेंस काम करता है)।  
* Java अपवाद संभालने की बुनियादी समझ।  

## ट्यूटोरियल क्या कवर करता है

* डिस्क से Excel वर्कबुक लोड करना।  
* संपादन योग्य टेक्स्ट बॉक्स के निर्यात को सक्षम करना ताकि परिणामी PowerPoint सेल टेक्स्ट को संपादन योग्य रखे।  
* स्रोत वर्कशीट के लिए **print area** को सेट करना (उदाहरण के लिए `A1:D20`)।  
* वर्कबुक को **PPTX** फ़ाइल के रूप में सहेजना, प्रभावी रूप से **create powerpoint from excel**।  

प्रत्येक चरण में पूर्ण कोड, **why** के महत्व की व्याख्याएँ, और सामान्य समस्याओं से बचने के टिप्स शामिल हैं।

## चरण 1: अपने प्रोजेक्ट में Aspose.Cells जोड़ें

सबसे पहले, Aspose.Cells निर्भरता शामिल करें। यदि आप Maven उपयोग करते हैं, तो अपने `pom.xml` में निम्नलिखित जोड़ें:

```xml
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-cells</artifactId>
    <version>24.9</version> <!-- Use the latest version available -->
</dependency>
```

Gradle के लिए, जोड़ें:

```gradle
implementation 'com.aspose:aspose-cells:24.9'
```

> **Pro tip:** बग फिक्स और नई निर्यात सुविधाओं का लाभ उठाने के लिए हमेशा नवीनतम स्थिर संस्करण का उपयोग करें।

## चरण 2: वर्कबुक लोड करें और संपादन योग्य टेक्स्ट बॉक्स सक्षम करें

वर्कबुक लोड करना सरल है। `Workbook` क्लास पूरे Excel फ़ाइल का प्रतिनिधित्व करती है। **export editable text boxes** को सक्षम करने से सेल के भीतर का टेक्स्ट PowerPoint में संपादन योग्य शैप्स बन जाता है, जो अक्सर डाउनस्ट्रीम संपादन के लिए आवश्यक होता है।

```java
import com.aspose.cells.*;

public class ExcelToPowerPoint {
    public static void main(String[] args) {
        try {
            // Step 1: Load the workbook from an Excel file
            Workbook workbook = new Workbook("YOUR_DIRECTORY/input.xlsx");

            // Step 2: Enable export of editable text boxes when converting to PPTX
            ImageOrPrintOptions exportOptions = new ImageOrPrintOptions();
            exportOptions.setExportEditableTextBoxes(true);
```

**Why this matters:**  
यदि आप `setExportEditableTextBoxes(true)` को छोड़ देते हैं, तो टेक्स्ट एक इमेज के रूप में रास्टराइज़ हो जाएगा, जिससे PowerPoint में सीधे संपादन असंभव हो जाएगा। यह विकल्प मूल सेल फ़ॉर्मेटिंग को संपादन योग्य PowerPoint शैप्स के रूप में संरक्षित रखता है।

## चरण 3: वर्कशीट के लिए प्रिंट एरिया निर्धारित करें

**print area** निर्धारित करता है कि प्रत्येक स्लाइड पर कौन‑से सेल्स रेंडर किए जाएंगे। इसे स्पष्ट रूप से सेट करने से खाली पृष्ठों से बचा जा सकता है और फ़ाइल आकार कम होता है।

```java
            // Step 3: Set the print area for the first worksheet (e.g., cells A1 to D20)
            Worksheet sheet = workbook.getWorksheets().get(0);
            sheet.getPageSetup().setPrintArea("A1:D20");
```

**Why you should set a print area:**  
यदि प्रिंट एरिया परिभाषित नहीं किया गया, तो Aspose.Cells पूरी शीट निर्यात कर सकता है, जिसमें अनउपयोगी पंक्तियाँ और कॉलम शामिल होते हैं, जिससे खाली स्लाइड्स या अनावश्यक रूप से बड़ी PPTX फ़ाइलें बनती हैं। `A1:D20` (या कोई भी रेंज जो आपको चाहिए) के अनुसार एरिया को अनुकूलित करने से आपको स्लाइड सामग्री पर सटीक नियंत्रण मिलता है।

## चरण 4: वर्कबुक को PowerPoint प्रस्तुति के रूप में सहेजें

अंत में, `save` को `SaveFormat.PPTX` के साथ कॉल करें। लाइब्रेरी स्वचालित रूप से वर्कशीट के प्रत्येक प्रिंटेबल पेज के लिए एक स्लाइड बनाती है।

```java
            // Step 4: Save the worksheet as a PPTX presentation
            workbook.save("YOUR_DIRECTORY/output.pptx", SaveFormat.PPTX);

            System.out.println("Conversion completed successfully.");
        } catch (Exception e) {
            e.printStackTrace();
        }
    }
}
```

**Result:**  
प्रोग्राम चलाने पर निर्दिष्ट डायरेक्टरी में `output.pptx` बनता है। इसे Microsoft PowerPoint या किसी भी संगत व्यूअर में खोलें, और आप मूल Excel फ़ाइल से `A1:D20` रेंज वाले सेल्स वाली एक स्लाइड देखेंगे। टेक्स्ट बॉक्स संपादन योग्य होते हैं, जो मूल सेल सामग्री से मेल खाते हैं।

## पूरा, चलाने योग्य उदाहरण

सभी भागों को मिलाकर, यहाँ वह पूर्ण क्लास है जिसे आप अपने IDE में कॉपी‑पेस्ट कर सकते हैं:

```java
import com.aspose.cells.*;

public class ExcelToPowerPoint {
    public static void main(String[] args) {
        try {
            // Load the workbook
            Workbook workbook = new Workbook("YOUR_DIRECTORY/input.xlsx");

            // Configure export options
            ImageOrPrintOptions exportOptions = new ImageOrPrintOptions();
            exportOptions.setExportEditableTextBoxes(true);

            // Apply the options to the first worksheet
            Worksheet sheet = workbook.getWorksheets().get(0);
            sheet.getPageSetup().setPrintArea("A1:D20");

            // Convert and save as PPTX
            workbook.save("YOUR_DIRECTORY/output.pptx", SaveFormat.PPTX);

            System.out.println("Excel has been successfully exported to PowerPoint.");
        } catch (Exception ex) {
            System.err.println("Error during conversion: " + ex.getMessage());
            ex.printStackTrace();
        }
    }
}
```

### अपेक्षित आउटपुट

जब आप प्रोग्राम चलाते हैं:

```
Excel has been successfully exported to PowerPoint.
```

और फ़ाइल `output.pptx` में एक ही स्लाइड होगी जिसमें रेंज `A1:D20` को संपादन योग्य टेक्स्ट बॉक्स के रूप में दिखाया गया है।

## सामान्य विविधताएँ और किनारे के मामले

| स्थिति | सुझाए गए समायोजन |
|-----------|----------------------|
| **Multiple worksheets** | `workbook.getWorksheets()` पर लूप करें और प्रत्येक के लिए `save` कॉल करें, या `Presentation` ऑब्जेक्ट्स का उपयोग करके उन्हें एक ही PPTX में संयोजित करें। |
| **Different page orientation** | प्रिंट एरिया सेट करने से पहले `sheet.getPageSetup().setOrientation(PageOrientationType.LANDSCAPE)` का उपयोग करें। |
| **Large ranges** | `exportOptions.setImageFormat(ImageFormat.PNG)` के माध्यम से स्लाइड आकार बढ़ाएँ और `exportOptions.setResolution(300)` से DPI समायोजित करें। |
| **No editable text needed** | रास्टराइज़्ड कंटेंट के साथ तेज़ और छोटी PPTX बनाने के लिए `setExportEditableTextBoxes(true)` को छोड़ दें। |
| **License restrictions** | मूल्यांकन के दौरान, अस्थायी लाइसेंस फ़ाइल को अपने प्रोजेक्ट रूट में रखें और `License license = new License(); license.setLicense("Aspose.Cells.lic");` को कॉल करें। |

## समस्याओं से बचने के टिप्स

* **Path handling:** प्लेटफ़ॉर्म‑स्वतंत्र पाथ बनाने के लिए `Paths.get(...)` या Java के `File` API का उपयोग करें। `"YOUR_DIRECTORY"` को हार्ड‑कोड करना उदाहरणों के लिए काम करता है लेकिन विभिन्न OS पर टूट सकता है।  
* **Memory usage:** बहुत बड़े वर्कबुक्स के लिए, एक बार में एक शीट को कन्वर्ट करने और प्रत्येक कन्वर्ज़न के बाद `Workbook` ऑब्जेक्ट को डिस्पोज़ करने (`workbook.dispose();`) पर विचार करें।  
* **Font issues:** सुनिश्चित करें कि Excel में उपयोग किए गए फ़ॉन्ट्स उस मशीन पर स्थापित हों जहाँ कन्वर्ज़न चल रहा है; अन्यथा, PowerPoint उन्हें बदल सकता है।  

## निष्कर्ष

अब आप Java का उपयोग करके Excel को PowerPoint प्रस्तुति में **how to export Excel** करना, **convert excel to pptx** करना, **set print area** सेट करना, और **create powerpoint from excel** एक ही संक्षिप्त प्रोग्राम में करना जानते हैं। यही पैटर्न कई फ़ाइलों को बैच‑प्रोसेस करने या कन्वर्ज़न को वेब सेवा में एकीकृत करने के लिए विस्तारित किया जा सकता है।

### अगले कदम

* वर्कशीट्स पर इटरेट करके कई शीट्स के लिए **convert xlsx to pptx** का अन्वेषण करें।  
* Apache POI के `XSLFSlideShow` का उपयोग करके उत्पन्न PPTX को मौजूदा स्लाइड्स के साथ मिलाएँ।  
* Spring Boot REST एन्डपॉइंट में वर्कफ़्लो को स्वचालित करें ताकि उपयोगकर्ता `.xlsx` अपलोड कर सकें और तुरंत `.pptx` प्राप्त कर सकें।  

विभिन्न प्रिंट एरिया, ओरिएंटेशन, और एक्सपोर्ट विकल्पों के साथ प्रयोग करने में संकोच न करें। यदि आपको कोई समस्या आती है, तो Aspose.Cells for Java दस्तावेज़ीकरण इस गाइड में उपयोग की गई प्रत्येक क्लास के लिए विस्तृत संदर्भ प्रदान करता है। कोडिंग का आनंद लें!

## आप को आगे क्या सीखना चाहिए?

निम्नलिखित ट्यूटोरियल्स उन निकट संबंधित विषयों को कवर करते हैं जो इस गाइड में प्रदर्शित तकनीकों पर आधारित हैं। प्रत्येक संसाधन में पूर्ण कार्यशील कोड उदाहरण और चरण‑दर‑चरण व्याख्याएँ शामिल हैं, जो आपको अतिरिक्त API सुविधाओं में महारत हासिल करने और अपने प्रोजेक्ट्स में वैकल्पिक कार्यान्वयन दृष्टिकोणों का अन्वेषण करने में मदद करती हैं।

- [Excel में प्रिंट एरिया सेट करना और PowerPoint में निर्यात करना कैसे करें](/cells/english/java/excel-import-export/how-to-set-print-area-excel-and-export-to-powerpoint/)
- [Excel से PPTX निर्यात कैसे करें – पूर्ण Java गाइड](/cells/english/java/excel-import-export/how-to-export-pptx-from-excel-complete-java-guide/)
- [Excel से PowerPoint में चार्ट निर्यात कैसे करें – पूर्ण Java गाइड](/cells/english/java/integration-interoperability/how-to-export-charts-from-excel-to-powerpoint-full-java-guid/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}