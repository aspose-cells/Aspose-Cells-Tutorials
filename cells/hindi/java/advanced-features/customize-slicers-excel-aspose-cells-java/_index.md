---
date: '2026-12-05'
description: Aspose.Cells for Java का उपयोग करके Excel में स्लाइसर जोड़ना और उसे रिफ्रेश
  करना सीखें, जिसमें Maven सेटअप, स्लाइसर कस्टमाइज़ेशन और डायनेमिक रिफ्रेश शामिल हैं।
keywords:
- how to add slicer
- customize excel slicer
- maven aspose cells
- refresh excel slicer
- dynamic excel slicer
lastmod: '2026-12-05'
og_description: Aspose.Cells for Java का उपयोग करके Excel में स्लाइसर जोड़ना और उसे
  रिफ्रेश करना सीखें, जिसमें Maven सेटअप, स्लाइसर कस्टमाइज़ेशन और डायनेमिक रिफ्रेश
  शामिल हैं।
og_image_alt: Step‑by‑step guide for adding and refreshing Excel slicers with Aspose.Cells
  Java SDK
og_title: Aspose.Cells for Java के साथ Excel में स्लाइसर कैसे जोड़ें
schemas:
- author: Aspose
  dateModified: '2026-12-05'
  description: Learn how to add slicer to Excel and refresh it using Aspose.Cells
    for Java, covering Maven setup, slicer customization, and dynamic refresh.
  headline: How to add slicer to Excel with Aspose.Cells for Java
  type: TechArticle
- description: Learn how to add slicer to Excel and refresh it using Aspose.Cells
    for Java, covering Maven setup, slicer customization, and dynamic refresh.
  name: How to add slicer to Excel with Aspose.Cells for Java
  steps:
  - name: '**Java Development Kit** – JDK 8 or newer installed.'
    text: '**Java Development Kit** – JDK 8 or newer installed.'
  - name: '**Maven** – for dependency management (or Gradle if you prefer).'
    text: '**Maven** – for dependency management (or Gradle if you prefer).'
  - name: '**Aspose.Cells for Java** – either a free trial or a licensed version.'
    text: '**Aspose.Cells for Java** – either a free trial or a licensed version.'
  - name: '**Basic Java knowledge** – you should be comfortable creating Maven projects
      and running Java applications.'
    text: '**Basic Java knowledge** – you should be comfortable creating Maven projects
      and running Java applications.'
  - name: Retrieve the `Worksheet` that contains the table.
    text: Retrieve the `Worksheet` that contains the table.
  - name: Call `worksheet.getSlicers().add()` with the table name and column you want
      to filter.
    text: Call `worksheet.getSlicers().add()` with the table name and column you want
      to filter.
  - name: Adjust properties such as `setTop`, `setLeft`, `setHeight`, `setWidth`,
      and `setTitle`.
    text: Adjust properties such as `setTop`, `setLeft`, `setHeight`, `setWidth`,
      and `setTitle`.
  - name: '**Data analysis portals** – Provide analysts with one‑click filters that
      mirror the underlying data model.'
    text: '**Data analysis portals** – Provide analysts with one‑click filters that
      mirror the underlying data model.'
  - name: '**Automated reporting pipelines** – Generate daily dashboards where slicers
      are pre‑positioned and titled for executive consumption.'
    text: '**Automated reporting pipelines** – Generate daily dashboards where slicers
      are pre‑positioned and titled for executive consumption.'
  - name: '**Embedded Excel dashboards** – When Excel files are embedded in SharePoint
      or Teams, slicers let users explore data without leaving the host application.'
    text: '**Embedded Excel dashboards** – When Excel files are embedded in SharePoint
      or Teams, slicers let users explore data without leaving the host application.'
  type: HowTo
- questions:
  - answer: Add a slicer to Excel and refresh its view programmatically.
    question: What is the main goal?
  - answer: Aspose.Cells for Java (available via Maven).
    question: Which library provides the API?
  - answer: Yes—a commercial license is required; a free trial works for evaluation.
    question: Do I need a license for production?
  - answer: JDK 8 or higher.
    question: Which Java versions are supported?
  - answer: Absolutely—just add the Aspose.Cells dependency shown below.
    question: Can I use this in a Maven project?
  type: FAQPage
tags:
- add slicer to excel
- aspose.cells
- java excel automation
title: Aspose.Cells for Java के साथ Excel में स्लाइसर कैसे जोड़ें
url: /hi/java/advanced-features/customize-slicers-excel-aspose-cells-java/
weight: 1
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Aspose.Cells for Java के साथ Excel स्लाइसर अनुकूलन में महारत हासिल करना

## परिचय

जब आपको अंतिम उपयोगकर्ताओं को बड़े डेटा टेबल को फ़िल्टर करने का सहज तरीका देना हो, तो **Excel में स्लाइसर जोड़ना** सबसे दृश्य समाधान है। कई एंटरप्राइज़ रिपोर्टों में स्लाइसर को स्वचालित रूप से बनाया, स्थित और रिफ्रेश किया जाना चाहिए ताकि वर्कबुक हमेशा नवीनतम डेटा को प्रतिबिंबित करे। यह ट्यूटोरियल आपको **Excel में स्लाइसर कैसे जोड़ें** और इसे Aspose.Cells for Java का उपयोग करके सिंक्रनाइज़ रखना दिखाता है। आप Maven डिपेंडेंसी इंस्टॉलेशन से लेकर वर्कबुक सेव करने तक सब कुछ देखेंगे, साथ ही वास्तविक‑दुनिया की रिपोर्टिंग परिस्थितियों के लिए व्यावहारिक टिप्स भी।

**आप क्या सीखेंगे**

- Aspose.Cells Maven पैकेज को इंस्टॉल और कॉन्फ़िगर करना  
- स्लाइसर बनाना, उसका आकार, शीर्षक और प्लेसमेंट सेट करना  
- डेटा परिवर्तन के बाद प्रोग्रामेटिकली स्लाइसर को रिफ्रेश करना  
- बड़े वर्कबुक के लिए प्रदर्शन को अनुकूलित करना  

क्या आप अपने Excel डैशबोर्ड को इंटरैक्टिव बनाना चाहते हैं? चलिए शुरू करते हैं।

## त्वरित उत्तर
- **मुख्य लक्ष्य क्या है?** Excel में स्लाइसर जोड़ना और उसे प्रोग्रामेटिकली रिफ्रेश करना।  
- **कौन सी लाइब्रेरी API प्रदान करती है?** Aspose.Cells for Java (Maven के माध्यम से उपलब्ध)।  
- **उत्पादन के लिए लाइसेंस चाहिए?** हाँ—एक व्यावसायिक लाइसेंस आवश्यक है; मूल्यांकन के लिए मुफ्त ट्रायल काम करता है।  
- **कौन से Java संस्करण समर्थित हैं?** JDK 8 या उससे ऊपर।  
- **क्या इसे Maven प्रोजेक्ट में उपयोग कर सकते हैं?** बिल्कुल—नीचे दिखाए गए Aspose.Cells डिपेंडेंसी को जोड़ें।

## “Excel में स्लाइसर जोड़ना” क्या है?

स्लाइसर एक इंटरैक्टिव बटन‑स्टाइल कंट्रोल है जो उपयोगकर्ताओं को एक क्लिक में टेबल डेटा को फ़िल्टर करने देता है। Excel में स्लाइसर जोड़ने से अंतिम‑उपयोगकर्ताओं को फ़िल्टर डायलॉग खोले बिना डेटा को स्लाइस और डाइस करने का दृश्य तरीका मिलता है। **Aspose.Cells आपको Java कोड से पूरी तरह स्लाइसर बनाने और स्टाइल करने की सुविधा देता है**, जो स्वचालित रिपोर्ट जेनरेशन और बैच प्रोसेसिंग के लिए आदर्श है।

## Aspose.Cells के साथ स्लाइसर को कस्टमाइज़ क्यों करें?

जब आपको **पूर्ण प्रोग्रामेटिक नियंत्रण**, सुसंगत ब्रांडिंग, और **डायनामिक अपडेट** चाहिए, तो स्लाइसर को कस्टमाइज़ करना चाहिए। Aspose.Cells **50+ फ़ाइल फ़ॉर्मेट** का समर्थन करता है और **1 मिलियन से अधिक पंक्तियों** वाले वर्कबुक को पूरी फ़ाइल को मेमोरी में लोड किए बिना प्रोसेस कर सकता है, जिससे यह बड़े‑पैमाने पर रिपोर्टिंग पाइपलाइन के लिए उपयुक्त बनता है। कस्टमाइज़्ड स्लाइसर आपको यह भी सक्षम बनाते हैं:

- कॉर्पोरेट स्टाइल गाइड के अनुसार रंग और फ़ॉन्ट संरेखित करना  
- परिष्कृत लेआउट के लिए वर्कशीट पर स्लाइसर को सटीक रूप से स्थित करना  
- डेटा रिफ्रेश के बाद स्लाइसर को स्वचालित रूप से रिफ्रेश करना, जिससे डैशबोर्ड सटीक रहे  

## पूर्वापेक्षाएँ

शुरू करने से पहले सुनिश्चित करें कि आपके पास निम्नलिखित हों:

1. **Java Development Kit** – JDK 8 या नया स्थापित हो।  
2. **Maven** – डिपेंडेंसी मैनेजमेंट के लिए (या यदि आप पसंद करें तो Gradle)।  
3. **Aspose.Cells for Java** – मुफ्त ट्रायल या लाइसेंस्ड संस्करण।  
4. **बेसिक Java ज्ञान** – आपको Maven प्रोजेक्ट बनाने और Java एप्लिकेशन चलाने में सहज होना चाहिए।

## Aspose.Cells for Java सेटअप करना

### Maven Aspose.Cells डिपेंडेंसी

अपने `pom.xml` के `<dependencies>` एलिमेंट के अंदर निम्न स्निपेट जोड़ें:

```xml
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-cells</artifactId>
    <version>25.3</version>
    <classifier>jdk17</classifier>
</dependency>
```

```xml
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-cells</artifactId>
    <version>25.3</version>
</dependency>
```

### Gradle कॉन्फ़िगरेशन

यदि आप Gradle उपयोग करते हैं, तो यह लाइन अपने `build.gradle` फ़ाइल में रखें:

```groovy
implementation 'com.aspose:aspose-cells:25.3:jdk17'
```

```gradle
compile(group: 'com.aspose', name: 'aspose-cells', version: '25.3')
```

### लाइसेंस प्राप्त करना

Aspose.Cells की सुविधाओं को एक्सप्लोर करने के लिए **मुफ्त ट्रायल** से शुरू करें:

- [Free Trial](https://releases.aspose.com/cells/java/)  

उत्पादन उपयोग के लिए, लाइसेंस खरीदें या अस्थायी लाइसेंस का अनुरोध करें:

- [Purchase](https://purchase.aspose.com/buy)  
- [Temporary License](https://purchase.aspose.com/temporary-license/)

### बेसिक इनिशियलाइज़ेशन

डिपेंडेंसी जोड़ने के बाद, आप वर्कबुक के साथ काम करना शुरू कर सकते हैं। पहला कदम `License` ऑब्जेक्ट बनाना है (यदि आपके पास लाइसेंस फ़ाइल है) और फिर वर्कबुक लोड करना:

```java
import com.aspose.cells.*;

public class SlicerDemo {
    public static void main(String[] args) throws Exception {
        // Apply license if you have one
        License license = new License();
        license.setLicense("Aspose.Cells.lic");

        // Load an existing workbook
        Workbook workbook = new Workbook("input.xlsx");
        // Your code will continue here...
    }
}
```

```java
import com.aspose.cells.Workbook;
```

## Aspose.Cells for Java के साथ Excel में स्लाइसर कैसे जोड़ें

वर्कबुक लोड करें, उस टेबल को locate करें जिसे आप फ़िल्टर करना चाहते हैं, और फिर स्लाइसर‑क्रिएशन API को कॉल करें। यह सीधा उत्तर दो लाइनों के कोड में मुख्य चरणों को समझाता है: लक्ष्य कॉलम नाम के साथ `Slicer` ऑब्जेक्ट को instantiate करें और उसे वर्कशीट में जोड़ें। उसके बाद आप उसकी विज़ुअल प्रॉपर्टीज़ को समायोजित कर सकते हैं।

### वर्कबुक लोड करना और एक्सेस करना

`Workbook` Aspose.Cells का टॉप‑लेवल ऑब्जेक्ट है जो मेमोरी में एकल Excel फ़ाइल का प्रतिनिधित्व करता है। एक बार जब आपके पास `Workbook` इंस्टेंस हो, तो आप उसकी वर्कशीट्स, टेबल्स, और स्लाइसर के साथ काम कर सकते हैं।

```java
// Load sample Excel file containing a table.
Workbook workbook = new Workbook("sampleCreateSlicerToExcelTable.xlsx");

// Access first worksheet.
Worksheet worksheet = workbook.getWorksheets().get(0);
```

### स्लाइसर जोड़ना और कस्टमाइज़ करना

`Slicer` क्लास स्लाइसर बनाने, उसकी पोजीशन, आकार, शीर्षक, और विज़िबिलिटी सेट करने के मेथड प्रदान करती है। नीचे सामान्य वर्कफ़्लो दिया गया है:

1. वह `Worksheet` प्राप्त करें जिसमें टेबल मौजूद है।  
2. `worksheet.getSlicers().add()` को टेबल नाम और वह कॉलम पास करें जिसे आप फ़िल्टर करना चाहते हैं।  
3. `setTop`, `setLeft`, `setHeight`, `setWidth`, और `setTitle` जैसी प्रॉपर्टीज़ को समायोजित करें।  

```java
// Access the first table in the worksheet.
ListObject table = worksheet.getListObjects().get(0);

// Add a slicer for the first column.
int idx = worksheet.getSlicers().add(table, 0, "H5");
Slicer slicer = worksheet.getSlicers().get(idx);
```

#### प्लेसमेंट

आप स्लाइसर के टॉप‑लेफ़्ट कोऑर्डिनेट्स (पॉइंट्स में) सेट करके यह नियंत्रित कर सकते हैं कि वह कहाँ दिखाई देगा। उदाहरण के लिए, `slicer.setTop(50); slicer.setLeft(300);` स्लाइसर को वर्कशीट के टॉप एज से 50 पॉइंट और लेफ़्ट एज से 300 पॉइंट पर रखता है।

```java
slicer.setPlacement(PlacementType.FREE_FLOATING); // Free-floating placement
```

#### आकार और शीर्षक

स्लाइसर का विज़ुअल फुटप्रिंट ऊँचाई और चौड़ाई से निर्धारित होता है। `slicer.setHeight(150); slicer.setWidth(200);` का उपयोग करके इसे क्लिक करने में आसान बनाएं। शीर्षक, जो बटनों के ऊपर दिखता है, `slicer.setTitle("Region");` से सेट किया जा सकता है ताकि उपयोगकर्ताओं को स्पष्ट संकेत मिले कि स्लाइसर क्या नियंत्रित करता है।

```java
slicer.setRowHeightPixel(50);
slicer.setWidthPixel(500);
slicer.setTitle("Aspose");
slicer.setAlternativeText("Alternate Text");
```

#### विज़िबिलिटी और लॉकिंग

यदि आपको स्लाइसर को अस्थायी रूप से छिपाना है या उपयोगकर्ताओं को इसे मूव करने से रोकना है, तो क्रमशः `slicer.setVisible(false);` या `slicer.setLocked(true);` कॉल करें। ये प्रॉपर्टीज़ उन रिपोर्टों के लिए उपयोगी हैं जो बाद में रीड‑ओनली फ़ाइलों के रूप में वितरित की जाती हैं।

```java
slicer.setPrintable(false); // Do not include slicer in prints
slicer.setLocked(false);    // Allow edits to the slicer
```

## Excel स्लाइसर को कैसे रिफ्रेश करें

डेटा संशोधित करने या स्लाइसर प्रॉपर्टीज़ बदलने के बाद, आपको **Excel स्लाइसर को रिफ्रेश** करना चाहिए ताकि विज़ुअल नवीनतम स्थिति को दर्शाए। प्रत्येक संशोधित स्लाइसर पर `slicer.refresh();` कॉल करें। यह एकल मेथड फ़िल्टर बटनों को पुनः गणना करता है और लिंक्ड टेबल को अपडेट करता है, बिना उपयोगकर्ता को Excel खोलने की आवश्यकता के।

```java
slicer.refresh();
```

## वर्कबुक को सेव करना

जब सभी कस्टमाइज़ेशन पूर्ण हो जाएँ, तो वर्कबुक को इच्छित फ़ॉर्मेट में सेव करें। Aspose.Cells XLSX, XLS, CSV, PDF, आदि में लिख सकता है। `workbook.save("output.xlsx", SaveFormat.XLSX);` का उपयोग करके एक मानक Excel फ़ाइल जनरेट करें जो स्लाइसर फ़ंक्शनैलिटी को संरक्षित रखती है।

```java
workbook.save("outputChangeSlicerProperties.xlsx", SaveFormat.XLSX);
```

## व्यावहारिक अनुप्रयोग

स्लाइसर कस्टमाइज़ेशन कई वास्तविक‑दुनिया परिदृश्यों में चमकता है:

1. **डेटा एनालिसिस पोर्टल** – विश्लेषकों को एक‑क्लिक फ़िल्टर प्रदान करें जो अंतर्निहित डेटा मॉडल को प्रतिबिंबित करता है।  
2. **ऑटोमेटेड रिपोर्टिंग पाइपलाइन** – दैनिक डैशबोर्ड जनरेट करें जहाँ स्लाइसर पूर्व‑स्थित और शीर्षकित हों, ताकि एग्जीक्यूटिव उपयोग के लिए तैयार हों।  
3. **एम्बेडेड Excel डैशबोर्ड** – जब Excel फ़ाइलें SharePoint या Teams में एम्बेड की जाती हैं, तो स्लाइसर उपयोगकर्ताओं को होस्ट एप्लिकेशन छोड़े बिना डेटा एक्सप्लोर करने देता है।  

## प्रदर्शन विचार

बड़े वर्कबुक या कई स्लाइसर को संभालते समय इन सर्वोत्तम प्रथाओं को याद रखें:

- **मेमोरी मैनेजमेंट** – काम समाप्त होते ही workbook ऑब्जेक्ट (`workbook.dispose();`) को रिलीज़ करें ताकि नेटिव मेमोरी मुक्त हो सके।  
- **बैच प्रॉपर्टी अपडेट** – सभी स्लाइसर प्रॉपर्टीज़ पहले बदलें, फिर एक बार `refresh()` कॉल करें ताकि दोहराए गए री‑कैल्कुलेशन से बचा जा सके।  
- **सेलेक्टिव रिफ्रेश** – केवल उन स्लाइसर को रिफ्रेश करें जिनका अंतर्निहित डेटा बदला है; यह भारी‑लोड परिदृश्यों में CPU उपयोग को 40 % तक कम कर सकता है।  

## अक्सर पूछे जाने वाले प्रश्न

**प्रश्न:** यदि स्लाइसर जोड़ते समय त्रुटि आती है तो क्या करें?  
**उत्तर:** सुनिश्चित करें कि वर्कशीट में एक वैध Excel टेबल (ListObject) मौजूद है। स्लाइसर API केवल टेबल्स के साथ काम करती है, कच्चे रेंज नहीं।

**प्रश्न:** क्या मैं उपयोगकर्ता इनपुट के आधार पर स्लाइसर को डायनामिकली बदल सकता हूँ?  
**उत्तर:** हाँ—एक सरल UI (जैसे Java Swing डायलॉग) बनाकर फ़िल्टर वैल्यू एकत्र करें, फिर `slicer.setSelectedItems(...)` कॉल करें और उसके बाद `slicer.refresh();`।

**प्रश्न:** स्लाइसर कस्टमाइज़ करते समय आम pitfalls क्या हैं?  
**उत्तर:** प्रॉपर्टी बदलने के बाद `slicer.refresh()` न कॉल करना विज़ुअल को पुराना बना देता है। साथ ही, विशेष अक्षरों वाले कॉलम नामों को एस्केप करने की आवश्यकता हो सकती है।

**प्रश्न:** कई स्लाइसर वाले बड़े Excel फ़ाइलों को कैसे संभालें?  
**उत्तर:** Aspose.Cells की स्ट्रीमिंग API (`WorkbookFactory.create(InputStream, LoadOptions)`) का उपयोग करके केवल आवश्यक भाग लोड करें, और स्लाइसर को सेलेक्टिवली रिफ्रेश करें।

**प्रश्न:** क्या सहायता उपलब्ध है यदि मुझे मदद चाहिए?  
**उत्तर:** बिल्कुल—सहायता के लिए [Aspose Support Forums](https://forum.aspose.com/c/cells/9) पर जाएँ जहाँ प्रोडक्ट टीम और कम्युनिटी मदद करती है।

## संसाधन
- **डॉक्यूमेंटेशन:** [Aspose.Cells Java Documentation](https://reference.aspose.com/cells/java/)  
- **डाउनलोड:** [Aspose.Cells Java Releases](https://releases.aspose.com/cells/java/)  
- **खरीद और लाइसेंसिंग:** [Buy Aspose Cells](https://purchase.aspose.com/buy)  
- **ट्रायल & लाइसेंस:** [Free Trial](https://releases.aspose.com/cells/java/) | [Temporary License](https://purchase.aspose.com/temporary-license/)

Aspose.Cells for Java के साथ Excel स्लाइसर कस्टमाइज़ेशन में महारत हासिल करने की अपनी यात्रा शुरू करें, और अपने डेटा प्रस्तुतियों को अगले स्तर पर ले जाएँ!

---

**Last Updated:** 2026-12-05  
**Tested With:** Aspose.Cells 25.3 for Java  
**Author:** Aspose

## संबंधित ट्यूटोरियल

- [Save Excel File Java & Update Slicers Using Aspose.Cells for Java](/cells/java/advanced-features/update-slicers-java-excel-aspose-cells/)
- [How To Refresh Excel Workbooks In Java Using Aspose Cells](/cells/java/calculation-engine/how-to-refresh-excel-workbooks-in-java-using-aspose-cells/)
- [How to Use Aspose.Cells for Java – Add a Button to Excel](/cells/java/automation-batch-processing/create-excel-workbook-button-aspose-cells-java/)


{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}