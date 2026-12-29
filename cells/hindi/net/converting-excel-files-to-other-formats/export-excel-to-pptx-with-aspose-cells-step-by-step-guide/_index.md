---
category: general
date: 2026-12-28
description: Aspose.Cells का उपयोग करके C# में Excel को PPTX में निर्यात करें। मिनटों
  में संपादन योग्य आकारों के साथ Excel वर्कशीट को PowerPoint में कैसे बदलें, सीखें।
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- export excel to pptx
- convert excel worksheet to powerpoint
- how to export excel as powerpoint
- generate pptx from excel
language: hi
lastmod: 2026-12-28
og_description: Aspose.Cells के साथ C# में Excel को PPTX में निर्यात करें। यह ट्यूटोरियल
  आपको Excel वर्कशीट को PowerPoint में परिवर्तित करने की प्रक्रिया दिखाता है, जिससे
  संपादन योग्य आकार और लेआउट संरक्षित रहता है।
og_image_alt: Screenshot of a PowerPoint slide generated from an Excel sheet using
  Aspose.Cells
og_title: एक्सेल को PPTX में निर्यात करें – डेवलपर्स के लिए पूर्ण C# ट्यूटोरियल
schemas:
- author: Aspose
  dateModified: '2026-12-28'
  description: Export Excel to PPTX using Aspose.Cells in C#. Learn how to convert
    an Excel worksheet to PowerPoint with editable shapes in minutes.
  headline: Export Excel to PPTX with Aspose.Cells – step‑by‑step guide
  type: TechArticle
- description: Export Excel to PPTX using Aspose.Cells in C#. Learn how to convert
    an Excel worksheet to PowerPoint with editable shapes in minutes.
  name: Export Excel to PPTX with Aspose.Cells – step‑by‑step guide
  steps:
  - name: '**Create a new console project**'
    text: '**Create a new console project**'
  - name: '**Add the required NuGet packages**'
    text: '**Add the required NuGet packages**'
  - name: '**Copy `input.xlsx`** into the project root or a dedicated `data` folder.'
    text: '**Copy `input.xlsx`** into the project root or a dedicated `data` folder.'
  - name: '**Check shape editability** – Right‑click a shape in PowerPoint and choose
      **Edit Text**. If the option is available, the export succeeded.'
    text: '**Check shape editability** – Right‑click a shape in PowerPoint and choose
      **Edit Text**. If the option is available, the export succeeded.'
  - name: '**Missing shapes** – Ensure the original Excel shapes are not grouped with
      images; grouped objects may be rendered as a single image.'
    text: '**Missing shapes** – Ensure the original Excel shapes are not grouped with
      images; grouped objects may be rendered as a single image.'
  - name: '**Large ranges** – If the content looks cramped, increase the print area
      or adjust `FitToPages` to `(2,1)` to spread across two slides horizontally.'
    text: '**Large ranges** – If the content looks cramped, increase the print area
      or adjust `FitToPages` to `(2,1)` to spread across two slides horizontally.'
  type: HowTo
tags:
- Aspose.Cells
- C#
- PowerPoint automation
title: Aspose.Cells के साथ Excel को PPTX में निर्यात करें – चरण‑दर‑चरण मार्गदर्शिका
url: /hi/net/converting-excel-files-to-other-formats/export-excel-to-pptx-with-aspose-cells-step-by-step-guide/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Excel को PPTX में निर्यात करें Aspose.Cells के साथ – चरण‑दर‑चरण गाइड

यदि आपको **Excel को PPTX में निर्यात** करना है, तो यह गाइड आपको Aspose.Cells का उपयोग करके C# में यह कैसे करें दिखाता है। चाहे आप *एक Excel वर्कशीट को PowerPoint में बदलना* चाहते हों बिक्री प्रस्तुति के लिए या प्रस्तुति में लाइव डेटा एम्बेड करना चाहते हों, नीचे दिए गए चरणों से आप एक ऐसा PPTX फ़ाइल बना सकते हैं जिसमें संपादन योग्य टेक्स्ट बॉक्स और शैप्स बरकरार रहें।

आप सीखेंगे कि निर्यात विकल्पों को कैसे कॉन्फ़िगर करें, वर्कशीट क्षेत्र को कैसे परिभाषित करें, और एक स्लाइड कैसे बनाएं जो स्रोत रेंज जैसी दिखे। ट्यूटोरियल में सामान्य समस्याओं जैसे शैप्स की संपादन योग्यता बनाए रखना और बड़े रेंज को एक ही स्लाइड में फिट करना भी शामिल है। अंत तक, आप किसी भी .NET एप्लिकेशन में **Excel से PPTX जेनरेट** कर सकेंगे।

## आवश्यकताएँ

शुरू करने से पहले सुनिश्चित करें कि आपके पास हैं:

* .NET 6.0 (या .NET Framework 4.7.2+) स्थापित  
* **Aspose.Cells** और **Aspose.Slides** की लाइसेंस्ड कॉपी (टेस्टिंग के लिए मुफ्त इवैल्यूएशन चलती है)  
* Visual Studio 2022 या VS Code के साथ C# एक्सटेंशन वाला IDE  
* एक Excel फ़ाइल (`input.xlsx`) जिसमें वह डेटा और शैप्स हों जिन्हें आप निर्यात करना चाहते हैं  

> **Pro tip:** विकास के दौरान पाथ‑रिज़ॉल्यूशन समस्याओं से बचने के लिए अपनी Excel वर्कबुक को प्रोजेक्ट के समान फ़ोल्डर में रखें।

## Excel को PPTX में निर्यात – प्रोजेक्ट सेटअप

1. **एक नया कंसोल प्रोजेक्ट बनाएं**  

   ```bash
   dotnet new console -n ExcelToPptxDemo
   cd ExcelToPptxDemo
   ```

2. **आवश्यक NuGet पैकेज जोड़ें**  

   ```bash
   dotnet add package Aspose.Cells
   dotnet add package Aspose.Slides
   ```

3. **`input.xlsx` को प्रोजेक्ट रूट या एक समर्पित `data` फ़ोल्डर में कॉपी करें**।  

   आपकी फ़ाइल संरचना इस प्रकार दिखनी चाहिए:

   ```
   ExcelToPptxDemo/
   ├─ Program.cs
   ├─ input.xlsx
   └─ ExcelToPptxDemo.csproj
   ```

## चरण 1: शैप्स वाले Excel वर्कबुक को लोड करें

कोड की पहली पंक्ति वर्कबुक को खोलती है। Aspose.Cells फ़ाइल को पढ़ता है बिना Microsoft Office स्थापित किए।

```csharp
using Aspose.Cells;
using Aspose.Slides;   // required for PPTX output

// Load the workbook
Workbook workbook = new Workbook("input.xlsx");
```

*यह क्यों महत्वपूर्ण है:* वर्कबुक लोड करने से आपको वर्कशीट्स, चार्ट्स और किसी भी ड्रॉइंग ऑब्जेक्ट (शैप्स, टेक्स्ट बॉक्स) तक पहुंच मिलती है जिन्हें आप बाद में PowerPoint में संपादन योग्य रखना चाहते हैं।

## चरण 2: शैप्स को संपादन योग्य रखने के लिए निर्यात विकल्प कॉन्फ़िगर करें

Excel को PowerPoint में बदलते समय आमतौर पर आप चाहते हैं कि शैप्स संपादन योग्य रहें; अन्यथा वे स्थैतिक इमेज बन जाते हैं। `ImageOrPrintOptions` क्लास इस व्यवहार को नियंत्रित करती है।

```csharp
// Configure export options
ImageOrPrintOptions exportOptions = new ImageOrPrintOptions
{
    SaveFormat = SaveFormat.Pptx,          // Target format
    ExportEditableShapes = true            // Preserve TextBox/Shape editability
};
```

*यह क्यों महत्वपूर्ण है:* `ExportEditableShapes = true` सेट करने से परिणामस्वरूप PPTX स्लाइड में नेटिव PowerPoint शैप्स होते हैं, न कि फ्लैटेड इमेज। यह उन लोगों के लिए आवश्यक है जो निर्यात के बाद स्लाइड को संशोधित करना चाहते हैं।

## चरण 3: निर्यात करने के लिए वर्कशीट क्षेत्र निर्धारित करें और उसे एक स्लाइड में फिट करें

आप पूरी शीट या किसी विशिष्ट रेंज को निर्यात कर सकते हैं। यहाँ हम एक प्रिंट एरिया (`A1:G20`) सेट करते हैं और कंटेंट को एक स्लाइड में फिट करने के लिए मजबूर करते हैं।

```csharp
// Choose the first worksheet
Worksheet sheet = workbook.Worksheets[0];

// Define the printable area (adjust as needed)
sheet.PageSetup.PrintArea = "A1:G20";

// Fit the range to a single slide (1 page wide, 1 page tall)
sheet.PageSetup.FitToPages(1, 1);
```

*यह क्यों महत्वपूर्ण है:* `PrintArea` निर्यात को उन सेल्स तक सीमित करता है जिनकी आपको ज़रूरत है, जबकि `FitToPages(1, 1)` कंटेंट को स्केल करता है ताकि वह अतिरिक्त स्लाइड्स में न फैले। यह अक्सर तब आवश्यक होता है जब आप *Excel को PowerPoint में निर्यात* करना चाहते हैं एक संक्षिप्त प्रस्तुति के लिए।

## चरण 4: रेंज को PPTX स्लाइड के रूप में निर्यात करें

अब हम वर्कशीट की `Cells` कलेक्शन पर `ExportToImage` मेथड को कॉल करते हैं। यद्यपि मेथड नाम में “image” है, यह हमने सेट किए हुए `SaveFormat` का सम्मान करता है और PPTX फ़ाइल बना सकता है।

```csharp
// Export the defined range to PPTX
sheet.Cells.ExportToImage(
    startRow: 0,
    startColumn: 0,
    totalRows: sheet.Cells.MaxDataRow + 1,
    totalColumns: sheet.Cells.MaxDataColumn + 1,
    exportOptions,
    "output.pptx");
```

*यह क्यों महत्वपूर्ण है:* `ExportToImage` सेल मैट्रिक्स को पढ़ता है, कॉन्फ़िगर किए हुए विकल्पों के साथ रेंडर करता है, और `output.pptx` में पूरी तरह संपादन योग्य PowerPoint स्लाइड लिखता है। यह मेथड पेज‑सेटअप कॉन्फ़िगरेशन के अनुसार स्वचालित रूप से स्लाइड बनाता है, इसलिए `FitToPages(1,1)` के साथ आपको ठीक एक स्लाइड मिलती है।

### अपेक्षित आउटपुट

`output.pptx` को Microsoft PowerPoint में खोलें:

* स्लाइड मूल Excel फ़ाइल के `A1:G20` लेआउट को प्रतिबिंबित करती है।  
* सभी टेक्स्ट बॉक्स, शैप्स, और चार्ट नेटिव PowerPoint ऑब्जेक्ट्स के रूप में दिखते हैं, आगे के संपादन के लिए तैयार।  
* फ़ॉर्मेटिंग का कोई नुकसान नहीं—फ़ॉन्ट, रंग, और बॉर्डर बरकरार रहते हैं।

## चरण 5: संपादन योग्यता सत्यापित करें और सामान्य समस्याओं का निवारण करें

1. **शैप संपादन योग्यता जांचें** – PowerPoint में किसी शैप पर राइट‑क्लिक करें और **Edit Text** चुनें। यदि विकल्प उपलब्ध है, तो निर्यात सफल रहा।  
2. **गायब शैप्स** – सुनिश्चित करें कि मूल Excel शैप्स इमेज के साथ ग्रुप नहीं किए गए हैं; ग्रुप्ड ऑब्जेक्ट्स एक ही इमेज के रूप में रेंडर हो सकते हैं।  
3. **बड़े रेंज** – यदि कंटेंट बहुत संकुचित दिखे, तो प्रिंट एरिया बढ़ाएँ या `FitToPages` को `(2,1)` पर सेट करें ताकि दो स्लाइड्स में क्षैतिज रूप से फैला सके।  

> **Pro tip:** जब आप *Excel से PPTX जेनरेट* कर रहे हों किसी कॉरपोरेट टेम्पलेट के लिए, तो वर्कशीट के पेज मार्जिन को स्लाइड के मार्जिन सेटिंग्स से मिलाएँ। इससे बाद में मैन्युअल रीपोज़िशनिंग की आवश्यकता कम होती है।

## पूर्ण कार्यशील उदाहरण

नीचे पूरा `Program.cs` फ़ाइल दिया गया है जिसे आप कॉपी, पेस्ट और सीधे चलाकर देख सकते हैं।

```csharp
using System;
using Aspose.Cells;
using Aspose.Slides;   // required for PPTX output

namespace ExcelTo


## आगे आप क्या सीखें?

नीचे दिए गए ट्यूटोरियल्स उन विषयों को कवर करते हैं जो इस गाइड में प्रदर्शित तकनीकों पर आधारित हैं। प्रत्येक संसाधन में पूर्ण कार्यशील कोड उदाहरण और चरण‑दर‑चरण व्याख्याएँ शामिल हैं, जिससे आप अतिरिक्त API फीचर्स में महारत हासिल कर सकें और अपने प्रोजेक्ट्स में वैकल्पिक इम्प्लीमेंटेशन एप्रोच को एक्सप्लोर कर सकें।

- [Copy pivot table and export Excel to PPTX with Aspose.Cells](/cells/english/net/converting-excel-files-to-other-formats/copy-pivot-table-and-export-excel-to-pptx-with-aspose-cells/)
- [Export Excel Workbook and Worksheet Properties to HTML Using Aspose.Cells for .NET](/cells/english/net/workbook-operations/export-excel-properties-to-html-aspose-cells-net/)
- [How to Export Excel to HTML with Grid Lines Using Aspose.Cells for .NET](/cells/english/net/workbook-operations/export-excel-to-html-grid-lines-aspose-cells-net/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}