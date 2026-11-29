---
category: general
date: 2026-11-28
description: Aspose.Cells for .NET का उपयोग करके SVG में फ़ॉन्ट एम्बेड करें और सीखें
  कि Excel को PowerPoint में कैसे निर्यात करें, वर्कबुक को SVG के रूप में सहेजें,
  और C# में JSON से Excel को कैसे भरें।
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- embed fonts in svg
- export excel to powerpoint
- save workbook as svg
- populate excel from json
language: hi
lastmod: 2026-11-28
og_description: Aspose.Cells for .NET के साथ SVG में फ़ॉन्ट एम्बेड करें, फिर Excel
  को PowerPoint में निर्यात करें, वर्कबुक को SVG के रूप में सहेजें, और C# का उपयोग
  करके JSON से Excel को भरें।
og_image_alt: Screenshot showing an SVG file with embedded fonts generated from a
  C# workbook
og_title: SVG में फ़ॉन्ट एम्बेड करें और Excel को PowerPoint में निर्यात करें – C#
  गाइड
schemas:
- author: Aspose
  dateModified: '2026-11-28'
  description: Embed fonts in SVG using Aspose.Cells for .NET and learn how to export
    Excel to PowerPoint, save workbook as SVG, and populate Excel from JSON in C#.
  headline: Embed fonts in SVG and export Excel to PowerPoint with C#
  type: TechArticle
- description: Embed fonts in SVG using Aspose.Cells for .NET and learn how to export
    Excel to PowerPoint, save workbook as SVG, and populate Excel from JSON in C#.
  name: Embed fonts in SVG and export Excel to PowerPoint with C#
  steps:
  - name: Step‑by‑step implementation
    text: '```csharp using Aspose.Cells; using Aspose.Cells.Rendering;'
  - name: Code example
    text: '```csharp using Aspose.Cells;'
  - name: Step‑by‑step implementation
    text: '```csharp using Aspose.Cells; using Aspose.Cells.Export;'
  - name: Full walkthrough
    text: '```csharp using Aspose.Cells; using Aspose.Cells.SmartMarkers;'
  type: HowTo
tags:
- Aspose.Cells
- C#
- Excel automation
title: SVG में फ़ॉन्ट एम्बेड करें और C# के साथ Excel को PowerPoint में निर्यात करें
url: /hi/net/converting-excel-files-to-other-formats/embed-fonts-in-svg-and-export-excel-to-powerpoint-with-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# SVG में फ़ॉन्ट एम्बेड करें और C# के साथ Excel को PowerPoint में एक्सपोर्ट करें

यदि आपको C# में Excel फ़ाइलों के साथ काम करते समय **SVG में फ़ॉन्ट एम्बेड** करने की आवश्यकता है, तो यह गाइड आपको एक पूर्ण, अंत‑से‑अंत समाधान दिखाता है। आप यह भी सीखेंगे कि **Excel को PowerPoint में एक्सपोर्ट** कैसे करें, **वर्कबुक को SVG के रूप में सहेजें**, और **Aspose.Cells for .NET** का उपयोग करके **JSON से Excel को पॉपुलेट** कैसे करें।

ये परिदृश्य रिपोर्टिंग डैशबोर्ड बनाते समय, प्रिंटेबल ग्राफ़िक्स जेनरेट करते समय, या डेटा‑ड्रिवेन प्रेज़ेंटेशन को ऑटोमेट करते समय आम होते हैं। ट्यूटोरियल के अंत तक आपके पास चार चलाने योग्य कोड नमूने होंगे जिन्हें आप किसी भी .NET प्रोजेक्ट में डाल सकते हैं।

## आवश्यकताएँ

- .NET 6.0 या बाद का संस्करण (कोड .NET Framework 4.7+ के साथ भी काम करता है)
- Aspose.Cells for .NET NuGet पैकेज (`Install-Package Aspose.Cells`)
- C# और JSON सिंटैक्स की बुनियादी समझ
- Visual Studio 2022 जैसा IDE (कोई भी एडिटर जो .cs फ़ाइलों को सपोर्ट करता है, काम करेगा)

---

![SVG में फ़ॉन्ट एम्बेड करने का उदाहरण](/images/embed-fonts-svg.png){: .align-center }

*ऊपर की छवि एक SVG फ़ाइल को दर्शाती है जिसमें एम्बेडेड फ़ॉन्ट डेटा होता है, जिससे टेक्स्ट किसी भी डिवाइस पर सही ढंग से रेंडर होता है।*

## 1. Aspose.Cells के साथ SVG में फ़ॉन्ट एम्बेड करें

फ़ॉन्ट एम्बेड करने से यह सुनिश्चित होता है कि आप द्वारा जेनरेट किया गया SVG हर ब्राउज़र में बिल्कुल समान दिखे, भले ही लक्ष्य मशीन पर मूल टाइपफ़ेस उपलब्ध न हो। Aspose.Cells `SvgSaveOptions` पर दो प्रॉपर्टी प्रदान करता है जिससे यह संभव होता है:

- `EmbedFonts` – फ़ॉन्ट फ़ाइलों को SVG के अंदर शामिल करता है।
- `FontVariationSelectors` – यूनिकोड वैरिएशन सिलेक्टर सपोर्ट जोड़ता है (जटिल स्क्रिप्ट्स के लिए उपयोगी)।

### चरण‑दर‑चरण कार्यान्वयन

```csharp
using Aspose.Cells;
using Aspose.Cells.Rendering;

// 1️⃣ Create a workbook (or load an existing one)
Workbook workbook = new Workbook();               // starts with a blank workbook
Worksheet sheet = workbook.Worksheets[0];
sheet.Cells["A1"].PutValue("Hello, world!");

// 2️⃣ Configure SVG save options to embed fonts
SvgSaveOptions svgOptions = new SvgSaveOptions
{
    EmbedFonts = true,                     // embed the font data
    FontVariationSelectors = true         // enable variation selector support (v25.9)
};

// 3️⃣ Save the workbook as an SVG file
string svgPath = @"C:\Temp\EmbeddedFont.svg";
workbook.Save(svgPath, svgOptions);
```

**यह क्यों काम करता है:**  
`EmbedFonts` वर्कबुक द्वारा संदर्भित फ़ॉन्ट फ़ाइलों को SVG के `<defs>` सेक्शन में कॉपी कर देता है। जब ब्राउज़र फ़ाइल लोड करता है, तो वह एम्बेडेड `<font-face>` परिभाषाओं को पढ़ता है और टेक्स्ट को ठीक उसी तरह रेंडर करता है जैसा Excel में दिखता है। `FontVariationSelectors` यह सुनिश्चित करता है कि यूनिकोड वैरिएशन सिलेक्टर की आवश्यकता वाले कैरेक्टर (जैसे इमोजी या कुछ एशियाई स्क्रिप्ट्स) संरक्षित रहें।

**सामान्य समस्याएँ**

- स्रोत वर्कबुक को उस फ़ॉन्ट का उपयोग करना चाहिए जो कोड चलाने वाली मशीन पर इंस्टॉल हो; अन्यथा Aspose उसे एम्बेड नहीं कर पाएगा।
- बड़े फ़ॉन्ट फ़ाइलें SVG का आकार बढ़ा देती हैं। केवल वही फ़ॉन्ट उपयोग करें जिनकी आपको वास्तव में आवश्यकता है।

---

## 2. फ़ॉन्ट एम्बेडिंग के बिना वर्कबुक को SVG के रूप में सहेजें

कभी‑कभी आपको केवल हल्का SVG चाहिए और आप व्यूअर के इंस्टॉल किए गए फ़ॉन्ट्स पर भरोसा करने को तैयार होते हैं। वही `SvgSaveOptions` क्लास एम्बेडिंग को बंद करने की सुविधा देती है।

### कोड उदाहरण

```csharp
using Aspose.Cells;

Workbook wb = new Workbook(@"C:\Data\Sample.xlsx");

// Disable font embedding for a smaller file
SvgSaveOptions opts = new SvgSaveOptions
{
    EmbedFonts = false,
    FontVariationSelectors = false
};

wb.Save(@"C:\Output\Sample.svg", opts);
```

**परिणाम:** जेनरेट किया गया `Sample.svg` साधारण टेक्स्ट एलिमेंट्स रखता है जो मूल फ़ॉन्ट फ़ैमिली नामों को रेफ़र करते हैं। यदि व्यूअर के पास ये फ़ॉन्ट नहीं हैं, तो टेक्स्ट सिस्टम डिफ़ॉल्ट फ़ॉन्ट पर फ़ॉल्बैक हो जाएगा।

---

## 3. Excel को PowerPoint में एक्सपोर्ट करें और OLE ऑब्जेक्ट्स को संपादन योग्य रखें

PowerPoint प्रेज़ेंटेशन अक्सर चार्ट, टेबल या अन्य OLE ऑब्जेक्ट्स को एम्बेड करने की आवश्यकता रखते हैं जो एक्सपोर्ट के बाद भी संपादन योग्य रहें। Aspose.Cells का `PresentationExportOptions` OLE कंटेंट को संरक्षित रखने के लिए एक ही स्विच प्रदान करता है।

### चरण‑दर‑चरण कार्यान्वयन

```csharp
using Aspose.Cells;
using Aspose.Cells.Export;

// Load a workbook that contains an OLE object (e.g., an embedded Word document)
Workbook wb = new Workbook(@"C:\Data\OleObject.xlsx");

// Configure export options to retain OLE objects
PresentationExportOptions pptOptions = new PresentationExportOptions
{
    ExportOleObjects = true   // keep OLE objects editable in the PPTX
};

// Save as PowerPoint presentation
wb.Save(@"C:\Output\ExcelToPpt.pptx", SaveFormat.Pptx, pptOptions);
```

**व्याख्या:**  
जब `ExportOleObjects` `true` होता है, तो वर्कशीट से प्रत्येक OLE ऑब्जेक्ट को एक नेटिव PowerPoint शैप में बदल दिया जाता है जो मूल एम्बेडेड फ़ाइल को संरक्षित रखता है। उपयोगकर्ता PowerPoint में शैप पर डबल‑क्लिक करके OLE कंटेंट को उसके स्रोत एप्लिकेशन (Word, Excel आदि) में खोल सकते हैं और सीधे संपादित कर सकते हैं।

**टिप्स**

- सुनिश्चित करें कि लक्ष्य PowerPoint व्यूअर OLE एडिटिंग को सपोर्ट करता है (डेस्कटॉप PowerPoint करता है; कुछ ऑनलाइन व्यूअर नहीं कर सकते)।
- बड़े OLE ऑब्जेक्ट्स PPTX का आकार बढ़ा देते हैं; एम्बेड करने से पहले इमेज को कॉम्प्रेस करने पर विचार करें।

---

## 4. Smart Marker (मास्टर‑डिटेल) का उपयोग करके JSON से Excel को पॉपुलेट करें

Smart Marker आपको JSON, XML, या DataTable डेटा को Excel टेम्पलेट में बिना कोई लूपिंग कोड लिखे मर्ज करने की सुविधा देता है। `RepeatWorksheet` विकल्प प्रत्येक मास्टर रिकॉर्ड के लिए एक नया वर्कशीट बनाता है, जो ऑर्डर‑लाइन‑आइटम जैसी मास्टर‑डिटेल रिपोर्ट्स के लिए आदर्श है।

### पूर्ण walkthrough

```csharp
using Aspose.Cells;
using Aspose.Cells.SmartMarkers;

// 1️⃣ Sample JSON representing master records with detail lines
string json = @"
[
  {
    ""OrderId"": 1,
    ""Customer"": ""Acme Corp"",
    ""Lines"": [
      { ""Item"": ""Widget A"", ""Qty"": 2, ""Price"": 9.99 },
      { ""Item"": ""Widget B"", ""Qty"": 1, ""Price"": 19.99 }
    ]
  },
  {
    ""OrderId"": 2,
    ""Customer"": ""Beta Ltd"",
    ""Lines"": [
      { ""Item"": ""Gadget C"", ""Qty"": 5, ""Price"": 4.99 }
    ]
  }
]";

// 2️⃣ Load the Excel template that contains Smart Marker tags
// Example tags in TemplateSheet.xlsx:
//   ${OrderId}   ${Customer}
//   ${Lines.Item}   ${Lines.Qty}   ${Lines.Price}
SmartMarkerProcessor sm = new SmartMarkerProcessor(new Workbook(@"C:\Templates\TemplateSheet.xlsx"));

// Enable worksheet repetition for each master record
sm.Options.RepeatWorksheet = true;

// 3️⃣ Process the JSON and generate the result workbook
sm.Process(json);

// 4️⃣ Save the populated workbook
sm.Workbook.Save(@"C:\Output\MasterDetailResult.xlsx");
```

**यह कैसे काम करता है:**  
Smart Marker टेम्पलेट में `${}` से घिरे प्लेसहोल्डर को स्कैन करता है। जब `RepeatWorksheet` `true` होता है, प्रोसेसर टेम्पलेट वर्कशीट को प्रत्येक टॉप‑लेवल JSON ऑब्जेक्ट (प्रत्येक ऑर्डर) के लिए क्लोन करता है। प्रत्येक क्लोन की गई शीट के अंदर, `Lines` एरे को टेबल में विस्तारित किया जाता है, जिससे क्लासिक मास्टर‑डिटेल लेआउट बनता है।

**विचार करने योग्य किनारे के मामले**

- यदि JSON संरचना में null मान हैं, तो Smart Marker खाली सेल लिखता है; आप इस व्यवहार को `sm.Options.NullValue` से कस्टमाइज़ कर सकते हैं।
- बड़े JSON पेलोड्स मेमोरी उपयोग को बढ़ा सकते हैं; डेटा को स्ट्रीम करने या बैच में प्रोसेस करने पर विचार करें।

---

## 5. सब कुछ एक साथ जोड़ना – एक पूर्ण सैंपल प्रोजेक्ट

नीचे एक न्यूनतम कंसोल एप्लिकेशन दिया गया है जो चारों परिदृश्यों को एक ही एक्सीक्यूटेबल में प्रदर्शित करता है। फ़ाइल पाथ को समायोजित करने के बाद आप इसे चला सकते हैं।



## आगे क्या सीखें?

निम्नलिखित ट्यूटोरियल्स उन विषयों को कवर करते हैं जो इस गाइड में प्रदर्शित तकनीकों पर आधारित हैं। प्रत्येक संसाधन में पूर्ण कार्यशील कोड उदाहरण और चरण‑दर‑चरण व्याख्याएँ शामिल हैं, जिससे आप अतिरिक्त API फीचर्स में महारत हासिल कर सकें और अपने प्रोजेक्ट्स में वैकल्पिक इम्प्लीमेंटेशन एप्रोच को एक्सप्लोर कर सकें।

- [Excel फ़ाइलों को SVG और PowerPoint में कन्वर्ट करते समय SVG में फ़ॉन्ट एम्बेड करने का तरीका](/cells/english/net/converting-excel-files-to-other-formats/how-to-embed-fonts-in-svg-when-converting-excel-files-to-svg/)
- [Aspose.Cells for .NET का उपयोग करके कस्टम फ़ॉन्ट्स के साथ Excel वर्कबुक को PDF के रूप में सहेजें](/cells/english/net/workbook-operations/save-excel-workbook-pdf-custom-fonts-aspose-cells-net/)
- [HTML में फ़ॉन्ट एम्बेड करें – Aspose.Cells के साथ Excel वर्कबुक को HTML में एक्सपोर्ट करें](/cells/english/net/exporting-excel-to-html-with-advanced-options/embed-fonts-in-html-export-excel-workbook-to-html-with-aspos/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}