---
category: general
date: 2026-12-28
description: Aspose.Cells के साथ जावा में रेंज कैसे कॉपी करें। चयनित सेल्स को निर्यात
  करना, एक्सेल सेल्स को कॉपी करना, और वर्कबुक्स के बीच वर्कशीट डेटा को डुप्लिकेट करना
  सीखें।
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to copy range
- export selected cells
- copy excel cells
- copy range between workbooks
- duplicate worksheet data
language: hi
lastmod: 2026-12-28
og_description: Aspose.Cells के साथ जावा में रेंज कैसे कॉपी करें। यह गाइड आपको दिखाता
  है कि चयनित सेल्स को कैसे निर्यात करें, एक्सेल सेल्स को कैसे कॉपी करें, और वर्कबुक्स
  के बीच वर्कशीट डेटा को कैसे डुप्लिकेट करें।
og_image_alt: Screenshot of Java code that copies a range of cells between Excel workbooks
og_title: Java में रेंज कैसे कॉपी करें – पूर्ण Aspose.Cells ट्यूटोरियल
schemas:
- author: Aspose
  dateModified: '2026-12-28'
  description: How to copy range in Java with Aspose.Cells. Learn to export selected
    cells, copy excel cells, and duplicate worksheet data between workbooks.
  headline: How to copy range in Java using Aspose.Cells – step‑by‑step guide
  type: TechArticle
- description: How to copy range in Java with Aspose.Cells. Learn to export selected
    cells, copy excel cells, and duplicate worksheet data between workbooks.
  name: How to copy range in Java using Aspose.Cells – step‑by‑step guide
  steps:
  - name: Load the source workbook
    text: '```java import com.aspose.cells.*;'
  - name: Define the range you want to export selected cells
    text: '```java private static Range getSourceRange(Workbook source, String address)
      { // Access the first worksheet (index 0) – adjust if you need a different sheet.
      Worksheet sheet = source.getWorksheets().get(0); // Create a Range object that
      covers the address you specify. return sheet.getCells().create'
  - name: Copy the range to a new workbook
    text: '```java private static Workbook copyRangeToNewWorkbook(Range sourceRange)
      throws Exception { // Create an empty workbook that will receive the copied
      data. Workbook dest = new Workbook(); // Add a new worksheet named "Copy". The
      default sheet can be removed if you prefer. Worksheet destSheet = dest.'
  - name: Save the destination workbook
    text: '```java private static void saveDestination(Workbook dest, String outPath)
      throws Exception { // Saves the workbook in XLSX format. You can change the
      format by using a different extension. dest.save(outPath); } ```'
  - name: Full working example
    text: 'Putting the pieces together yields a concise program that demonstrates
      **copy range between workbooks**:'
  - name: Copying merged cells
    text: Merged cells are part of the range metadata. The `copyRange` call automatically
      reproduces the merge information. If you later need to unmerge them, call `destSheet.getCells().unmerge()`
      on the relevant area.
  - name: Preserving conditional formatting
    text: Conditional formatting rules attached to the source range travel with the
      copy operation. No extra code is required, but be aware that rules referencing
      external ranges may need adjustment after the copy.
  - name: Working with large files
    text: 'When copying ranges from workbooks larger than 100 MB, consider enabling
      **memory‑optimized loading**:'
  - name: Copying between different file formats
    text: Aspose.Cells supports XLS, XLSX, CSV, and ODS. The same code works; just
      change the file extensions in the `save` call. For CSV output, use `dest.save("out.csv",
      SaveFormat.CSV);`.
  type: HowTo
- questions:
  - answer: '`copyRange` works on a single worksheet at a time. To copy across sheets,
      repeat the process for each sheet and adjust the destination address accordingly.'
    question: Can I copy a range that spans multiple worksheets?
  - answer: The `copyRange` method overwrites any existing cells in the target area.
      If you need to preserve existing data, choose a destination address that does
      not intersect with populated cells.
    question: What if the destination workbook already contains data?
  - answer: 'Charts are not copied by `copyRange`. To duplicate charts, you must copy
      the entire worksheet (`sourceWorksheet.copy(destinationWorksheet)`) or recreate
      the chart programmatically. ## Recap You now know **how to copy range** in Java
      with Aspose.Cells, how to **export selected cells**, how to **copy '
    question: Does this approach keep chart objects linked to the copied cells?
  type: FAQPage
tags:
- Aspose.Cells
- Java
- Excel automation
title: Aspose.Cells का उपयोग करके जावा में रेंज कैसे कॉपी करें – चरण‑दर‑चरण गाइड
url: /hi/java/range-management/how-to-copy-range-in-java-using-aspose-cells-step-by-step-gu/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# जावा में Aspose.Cells का उपयोग करके रेंज कॉपी करने का तरीका – चरण‑दर‑चरण गाइड

यदि आपको जावा एप्लिकेशन में **रेंज कॉपी करने का तरीका** चाहिए, तो यह ट्यूटोरियल एक तैयार‑से‑चलाने योग्य समाधान प्रदान करता है। आप देखेंगे कि एक वर्कबुक से चयनित सेल्स को कैसे एक्सपोर्ट करें, एक्सेल सेल्स को दूसरे फ़ाइल में कैसे कॉपी करें, और फ़ॉर्मूले और फ़ॉर्मेटिंग को अपरिवर्तित रखें।

यह उदाहरण Aspose.Cells for Java 23.12, नवीनतम स्थिर रिलीज़ के साथ काम करता है। कोई अतिरिक्त थर्ड‑पार्टी लाइब्रेरीज़ आवश्यक नहीं हैं, और कोड किसी भी Java 11+ रनटाइम पर चलता है।

## आवश्यकताएँ

* Java 11 या उससे नया स्थापित हो।
* Maven 3.6+ (या कोई अन्य बिल्ड टूल) डिपेंडेंसीज़ को मैनेज करने के लिए।
* IntelliJ IDEA या Eclipse जैसे IDE – कोई भी एडिटर जो जावा कोड को कम्पाइल कर सके, काम करेगा।

`pom.xml` में Aspose.Cells डिपेंडेंसी जोड़ें:

```xml
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-cells</artifactId>
    <version>23.12</version>
    <classifier>jdk17</classifier> <!-- use jdk11 if you run on Java 11 -->
</dependency>
```

> **प्रो टिप:** यदि आप Gradle पसंद करते हैं, तो समकक्ष एंट्री है `implementation "com.aspose:aspose-cells:23.12"`।

## जावा में रेंज कॉपी करने का तरीका (मुख्य चरण)

प्रक्रिया तीन तार्किक चरणों में विभाजित है:

1. स्रोत वर्कबुक लोड करें।
2. इच्छित रेंज को परिभाषित करें और कॉपी करें।
3. गंतव्य वर्कबुक सहेजें।

प्रत्येक चरण को अपने स्वयं के मेथड में लपेटा गया है ताकि आप बड़े प्रोजेक्ट्स में लॉजिक को पुन: उपयोग कर सकें।

### चरण 1: स्रोत वर्कबुक लोड करें

```java
import com.aspose.cells.*;

public class RangeCopyDemo {

    private static Workbook loadSource(String path) throws Exception {
        // Loads the source Excel file from the given file system location.
        return new Workbook(path);
    }
}
```

*यह क्यों महत्वपूर्ण है*: वर्कबुक लोड करने से सभी वर्कशीट्स, स्टाइल्स और फ़ॉर्मूले की इन‑मेमोरी प्रतिनिधित्व बनती है। Aspose.Cells फ़ाइल को एक बार पार्स करता है, इसलिए बाद के ऑपरेशन्स तेज़ होते हैं।

### चरण 2: वह रेंज परिभाषित करें जिसे आप चयनित सेल्स को एक्सपोर्ट करना चाहते हैं

```java
private static Range getSourceRange(Workbook source, String address) {
    // Access the first worksheet (index 0) – adjust if you need a different sheet.
    Worksheet sheet = source.getWorksheets().get(0);
    // Create a Range object that covers the address you specify.
    return sheet.getCells().createRange(address);
}
```

आप कोई भी A1‑स्टाइल एड्रेस पास कर सकते हैं, उदाहरण के लिए `"A1:G20"` या `"B2:D5"`। यह मेथड **copy excel cells** करने के लिए काम करता है जिसमें फ़ॉर्मूले, मर्ज्ड रीजन या पिवट टेबल्स होते हैं, और अंतर्निहित डेटा स्ट्रक्चर को संरक्षित रखता है।

### चरण 3: रेंज को नई वर्कबुक में कॉपी करें

```java
private static Workbook copyRangeToNewWorkbook(Range sourceRange) throws Exception {
    // Create an empty workbook that will receive the copied data.
    Workbook dest = new Workbook();
    // Add a new worksheet named "Copy". The default sheet can be removed if you prefer.
    Worksheet destSheet = dest.getWorksheets().add("Copy");
    // Perform the actual copy. The destination address "A1" marks the top‑left corner.
    destSheet.getCells().copyRange(sourceRange, "A1");
    return dest;
}
```

`copyRange` मेथड **डुप्लिकेट वर्कशीट डेटा** कॉपी करता है जिसमें सेल वैल्यूज़, फ़ॉर्मूले, फ़ॉर्मेटिंग और कमेंट्स शामिल हैं। यदि स्रोत रेंज में पिवट टेबल है, तो पिवट कैश भी ट्रांसफ़र हो जाता है, जिससे गंतव्य वर्कबुक सही तरीके से पुनः गणना कर सके।

### चरण 4: गंतव्य वर्कबुक सहेजें

```java
private static void saveDestination(Workbook dest, String outPath) throws Exception {
    // Saves the workbook in XLSX format. You can change the format by using a different extension.
    dest.save(outPath);
}
```

### पूर्ण कार्यशील उदाहरण

इन भागों को मिलाकर एक संक्षिप्त प्रोग्राम बनता है जो **वर्कबुक्स के बीच रेंज कॉपी** को दर्शाता है:

```java
import com.aspose.cells.*;

public class RangeCopyDemo {

    public static void main(String[] args) throws Exception {
        // Adjust these paths to match your environment.
        String sourcePath = "YOUR_DIRECTORY/source.xlsx";
        String destinationPath = "YOUR_DIRECTORY/copied.xlsx";

        // 1. Load the source workbook.
        Workbook sourceWorkbook = loadSource(sourcePath);

        // 2. Define the range you want to copy (including any pivot tables).
        Range sourceRange = getSourceRange(sourceWorkbook, "A1:G20");

        // 3. Copy the range into a new workbook.
        Workbook destinationWorkbook = copyRangeToNewWorkbook(sourceRange);

        // 4. Save the result.
        saveDestination(destinationWorkbook, destinationPath);

        System.out.println("Range copied successfully to " + destinationPath);
    }

    private static Workbook loadSource(String path) throws Exception {
        return new Workbook(path);
    }

    private static Range getSourceRange(Workbook source, String address) {
        Worksheet sheet = source.getWorksheets().get(0);
        return sheet.getCells().createRange(address);
    }

    private static Workbook copyRangeToNewWorkbook(Range sourceRange) throws Exception {
        Workbook dest = new Workbook();
        Worksheet destSheet = dest.getWorksheets().add("Copy");
        destSheet.getCells().copyRange(sourceRange, "A1");
        return dest;
    }

    private static void saveDestination(Workbook dest, String outPath) throws Exception {
        dest.save(outPath);
    }
}
```

**अपेक्षित आउटपुट**

प्रोग्राम चलाने पर यह प्रिंट करता है:

```
Range copied successfully to YOUR_DIRECTORY/copied.xlsx
```

`copied.xlsx` फ़ाइल अब एक वर्कशीट जिसमें नाम **Copy** है, रखती है वही सटीक डेटा, फ़ॉर्मेटिंग और फ़ॉर्मूले जो मूल `source.xlsx` के `"A1:G20"` ब्लॉक में थे।

## सामान्य विविधताओं और किनारी मामलों को संभालना

### मर्ज्ड सेल्स को कॉपी करना

मर्ज्ड सेल्स रेंज मेटाडेटा का हिस्सा होते हैं। `copyRange` कॉल स्वचालित रूप से मर्ज जानकारी को पुनः उत्पन्न करता है। यदि बाद में आपको उन्हें अनमर्ज करना हो, तो संबंधित क्षेत्र पर `destSheet.getCells().unmerge()` कॉल करें।

### कंडीशनल फ़ॉर्मेटिंग को संरक्षित रखना

स्रोत रेंज से जुड़ी कंडीशनल फ़ॉर्मेटिंग नियम कॉपी ऑपरेशन के साथ चलते हैं। अतिरिक्त कोड की आवश्यकता नहीं है, लेकिन ध्यान रखें कि बाहरी रेंज को रेफ़र करने वाले नियमों को कॉपी के बाद समायोजन की आवश्यकता हो सकती है।

### बड़े फ़ाइलों के साथ काम करना

जब 100 MB से बड़ी वर्कबुक्स से रेंज कॉपी कर रहे हों, तो **मेमोरी‑ऑप्टिमाइज़्ड लोडिंग** सक्षम करने पर विचार करें:

```java
LoadOptions opts = new LoadOptions(LoadOptions.XLSX);
opts.setMemorySetting(LoadOptions.MemorySetting.MEMORY_PREFERENCE);
Workbook largeWorkbook = new Workbook("bigfile.xlsx", opts);
```

### विभिन्न फ़ाइल फ़ॉर्मैट्स के बीच कॉपी करना

Aspose.Cells XLS, XLSX, CSV, और ODS को सपोर्ट करता है। वही कोड काम करता है; बस `save` कॉल में फ़ाइल एक्सटेंशन बदल दें। CSV आउटपुट के लिए, `dest.save("out.csv", SaveFormat.CSV);` का उपयोग करें।

## अक्सर पूछे जाने वाले प्रश्न

**प्रश्न: क्या मैं ऐसी रेंज कॉपी कर सकता हूँ जो कई वर्कशीट्स में फैली हो?**  
**उत्तर:** `copyRange` एक समय में एक ही वर्कशीट पर काम करता है। कई शीट्स के बीच कॉपी करने के लिए, प्रत्येक शीट के लिए प्रक्रिया दोहराएँ और गंतव्य एड्रेस को तदनुसार समायोजित करें।

**प्रश्न: यदि गंतव्य वर्कबुक में पहले से डेटा मौजूद है तो क्या होगा?**  
**उत्तर:** `copyRange` मेथड लक्ष्य क्षेत्र में मौजूदा किसी भी सेल को ओवरराइट कर देता है। यदि आपको मौजूदा डेटा को संरक्षित रखना है, तो ऐसा गंतव्य एड्रेस चुनें जो भरे हुए सेल्स के साथ टकराव न करे।

**प्रश्न: क्या यह तरीका कॉपी किए गए सेल्स से जुड़े चार्ट ऑब्जेक्ट्स को रखता है?**  
**उत्तर:** चार्ट्स `copyRange` द्वारा कॉपी नहीं होते। चार्ट्स को डुप्लिकेट करने के लिए, आपको पूरी वर्कशीट कॉपी करनी होगी (`sourceWorksheet.copy(destinationWorksheet)`) या प्रोग्रामेटिकली चार्ट को फिर से बनाना होगा।

## सारांश

अब आप जावा में Aspose.Cells के साथ **रेंज कॉपी करने का तरीका** जानते हैं, **चयनित सेल्स को एक्सपोर्ट करने** का तरीका, फ़ॉर्मूले और फ़ॉर्मेटिंग को संरक्षित रखते हुए **एक्सेल सेल्स कॉपी** करने का तरीका, और वर्कबुक्स के बीच **वर्कशीट डेटा डुप्लिकेट** करने का तरीका। पूर्ण, चलाने योग्य उदाहरण को किसी भी जावा प्रोजेक्ट में डाला जा सकता है।

## अगले कदम

* `sourceWorksheet.copy(destinationWorksheet)` का उपयोग करके पूरे शीट्स के लिए **वर्कबुक्स के बीच रेंज कॉपी** का अन्वेषण करें।
* `SaveFormat.CSV` या `SaveFormat.PDF` के साथ कॉपी की गई रेंज को CSV या PDF में एक्सपोर्ट करने की कोशिश करें।
* इस लॉजिक को एक वेब सर्विस में इंटीग्रेट करें जो अपलोडेड एक्सेल फ़ाइल को स्वीकार करे और फ़िल्टर किया हुआ वर्कबुक रिटर्न करे।

विभिन्न रेंज एड्रेस, वर्कबुक फ़ॉर्मैट्स, और एरर‑हैंडलिंग स्ट्रैटेजीज़ के साथ प्रयोग करने में संकोच न करें। यदि आप कोई ऐसा परिदृश्य पाते हैं जो यहाँ कवर नहीं किया गया है, तो Aspose.Cells API रेफ़रेंस उन्नत कॉपी विकल्पों के लिए विस्तृत मार्गदर्शन प्रदान करता है। कोडिंग का आनंद लें!

## अगला आप क्या सीखें?

निम्नलिखित ट्यूटोरियल्स उन निकट संबंधित विषयों को कवर करते हैं जो इस गाइड में प्रदर्शित तकनीकों पर आधारित हैं। प्रत्येक संसाधन में पूर्ण कार्यशील कोड उदाहरण और चरण‑दर‑चरण व्याख्याएँ शामिल हैं जो आपको अतिरिक्त API फीचर्स में महारत हासिल करने और अपने प्रोजेक्ट्स में वैकल्पिक इम्प्लीमेंटेशन अप्रोचेज़ को एक्सप्लोर करने में मदद करती हैं।

- [How to copy cells between Excel workbooks in Java](/cells/english/java/workbook-operations/how-to-copy-cells-between-excel-workbooks-in-java/)
- [Create new worksheet and copy Excel range with Aspose.Cells](/cells/english/java/range-management/create-new-worksheet-and-copy-excel-range-with-aspose-cells/)
- [How to export Excel range as image in Java with Aspose.Cells](/cells/english/java/images-shapes/how-to-export-excel-range-as-image-in-java-with-aspose-cells/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}