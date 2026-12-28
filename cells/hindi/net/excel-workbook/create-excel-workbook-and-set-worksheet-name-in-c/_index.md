---
category: general
date: 2026-12-28
description: C# में एक्सेल वर्कबुक बनाएं और कस्टम मेटाडेटा लिखते समय एक्सेल वर्कशीट
  का नाम रखें। इस चरण‑दर‑चरण गाइड का पालन करके XLSB फ़ाइल बनाएं।
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create excel workbook
- set worksheet name
- name excel worksheet
- create worksheet with name
- write custom metadata
language: hi
lastmod: 2026-12-28
og_description: C# में एक्सेल वर्कबुक बनाएं और कस्टम मेटाडेटा लिखते समय एक्सेल वर्कशीट
  का नाम रखें। यह ट्यूटोरियल एक पूर्ण, चलाने योग्य समाधान दिखाता है।
og_image_alt: Create excel workbook illustration showing a saved XLSB file with custom
  metadata
og_title: C# में एक्सेल वर्कबुक बनाएं और वर्कशीट का नाम सेट करें – पूर्ण मार्गदर्शिका
schemas:
- author: Aspose
  dateModified: '2026-12-28'
  description: Create excel workbook in C# and name excel worksheet while writing
    custom metadata. Follow this step‑by‑step guide to generate an XLSB file.
  headline: Create excel workbook and set worksheet name in C#
  type: TechArticle
- description: Create excel workbook in C# and name excel worksheet while writing
    custom metadata. Follow this step‑by‑step guide to generate an XLSB file.
  name: Create excel workbook and set worksheet name in C#
  steps:
  - name: Expected result
    text: '* A file named `output.xlsb` appears in the specified directory. * Opening
      the file in Excel shows a single sheet titled **DataSheet**. * In **File → Info
      → Properties → Advanced Properties → Custom**, you’ll find the two custom properties
      (`ReportId` = 12345, `GeneratedBy` = MyApp).'
  - name: Adding multiple worksheets with specific names
    text: 'If your report needs several sheets, repeat the `Add` method:'
  - name: Handling existing files
    text: Attempting to overwrite a file that is open in Excel throws an `IOException`.
      Wrap the `Save` call in a `try/catch` block and either close the file or choose
      a new name.
  - name: Setting worksheet‑level data
    text: 'To populate cells, use the `Cells` collection of a worksheet:'
  - name: Setting workbook‑level custom properties
    text: If you need metadata that applies to the whole workbook (as shown in Step
      3), keep using `workbook.CustomDocumentProperties`. There is no separate worksheet‑level
      custom‑property collection in Aspose.Cells.
  type: HowTo
tags:
- C#
- Aspose.Cells
- Excel automation
title: C# में एक्सेल वर्कबुक बनाएं और वर्कशीट का नाम सेट करें
url: /hi/net/excel-workbook/create-excel-workbook-and-set-worksheet-name-in-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# C# में Excel वर्कबुक बनाएं और वर्कशीट का नाम सेट करें

यदि आपको प्रोग्रामेटिक रूप से **create excel workbook** बनाना है, तो यह गाइड आपको बिल्कुल बताता है कैसे। आप वर्कशीट का नाम सेट करना, कस्टम मेटाडेटा जोड़ना, और फ़ाइल को बाइनरी XLSB वर्कबुक के रूप में सहेजना सीखेंगे—सभी कुछ संक्षिप्त चरणों में।

Excel फ़ाइलों के साथ काम करना रिपोर्टिंग, डेटा निर्यात, या स्वचालित दस्तावेज़ निर्माण के लिए एक सामान्य आवश्यकता है। यह ट्यूटोरियल आपको वह सब कुछ कवर करता है जिसकी आपको आवश्यकता है, प्रोजेक्ट सेटअप से लेकर अंतिम सहेजी गई फ़ाइल तक, और यह Aspose.Cells लाइब्रेरी का उपयोग करता है क्योंकि यह XLSB फ़ॉर्मेट को बिना होस्ट मशीन पर Microsoft Office की आवश्यकता के संभालती है।

## आवश्यकताएँ

* .NET 6.0 SDK या बाद का (कोड .NET Framework 4.6+ के साथ भी काम करता है)।  
* Visual Studio 2022 या VS Code जैसे विकास वातावरण।  
* **Aspose.Cells for .NET** NuGet पैकेज (`Install-Package Aspose.Cells`)।  
* आपके द्वारा निर्दिष्ट आउटपुट डायरेक्टरी में लिखने की अनुमति।

कोई अतिरिक्त कॉन्फ़िगरेशन आवश्यक नहीं है; लाइब्रेरी में XLSB के लिए आवश्यक सभी कोडेक्स शामिल हैं।

## चरण 1: Aspose.Cells के साथ excel workbook बनाएं

पहला ऑपरेशन **Workbook** ऑब्जेक्ट को इंस्टैंशिएट करना है। यह ऑब्जेक्ट पूरे Excel फ़ाइल का प्रतिनिधित्व करता है और आपको उसकी worksheets कलेक्शन तक पहुँच देता है।

```csharp
using System;
using Aspose.Cells;

namespace ExcelDemo
{
    class Program
    {
        static void Main()
        {
            // Step 1: Create a new workbook instance
            Workbook workbook = new Workbook();

            // The workbook automatically contains one default worksheet at index 0
            Worksheet sheet = workbook.Worksheets[0];
```

इस तरह वर्कबुक बनाना सुनिश्चित करता है कि फ़ाइल **in memory** है और डिस्क पर लिखने से पहले आगे के संशोधनों के लिए तैयार है।

## चरण 2: वर्कशीट का नाम सेट करें (set worksheet name)

अब जब आपके पास वर्कशीट रेफ़रेंस है, आप **set worksheet name** कर सकते हैं। एक सार्थक नाम देना फ़ाइल को बाद में उपयोगकर्ताओं द्वारा खोलने पर पठनीयता बढ़ाता है।

```csharp
            // Step 2: Rename the default worksheet
            sheet.Name = "DataSheet";

            // Alternative: create a new worksheet with a specific name
            // Worksheet newSheet = workbook.Worksheets.Add("Summary");
```

`Name` प्रॉपर्टी **name excel worksheet** करने का सबसे सीधा तरीका है। यदि आपको बाद में **create worksheet with name** करने की आवश्यकता है, तो टिप्पणी में दिखाए गए अनुसार `Add(string)` ओवरलोड का उपयोग करें।

## चरण 3: कस्टम मेटाडेटा लिखें (write custom metadata)

Excel वर्कबुक *custom document properties* कहलाने वाले 任意 key‑value जोड़े संग्रहीत कर सकते हैं। ये रिपोर्ट IDs, लेखक जानकारी, या किसी भी अन्य व्यावसायिक संदर्भ को ट्रैक करने में उपयोगी होते हैं।

```csharp
            // Step 3: Add custom document properties to the workbook
            workbook.CustomDocumentProperties.Add("ReportId", 12345);
            workbook.CustomDocumentProperties.Add("GeneratedBy", "MyApp");
```

`CustomDocumentProperties` कलेक्शन एक डिक्शनरी की तरह व्यवहार करता है। प्रत्येक एंट्री XLSX/XLSB फ़ाइल के भीतर सहेजी जाती है और अन्य टूल्स या आपके एप्लिकेशन के बाद के रन द्वारा पढ़ी जा सकती है।

## चरण 4: बाइनरी XLSB फ़ॉर्मेट में वर्कबुक सहेजें

अंत में, `Save` मेथड का उपयोग करके वर्कबुक को डिस्क पर सहेजें। `SaveFormat.Xlsb` एन्‍उम Aspose.Cells को बाइनरी XLSB फ़ाइल लिखने के लिए बताता है, जो मानक XLSX से अधिक कॉम्पैक्ट है।

```csharp
            // Step 4: Save the workbook as an XLSB file
            string outputPath = @"YOUR_DIRECTORY\output.xlsb";
            workbook.Save(outputPath, SaveFormat.Xlsb);

            Console.WriteLine($"Workbook saved successfully to {outputPath}");
        }
    }
}
```

जब आप प्रोग्राम चलाएंगे, तो आपको कंसोल में एक संदेश दिखाई देगा जो नई बनाई गई फ़ाइल के स्थान की पुष्टि करेगा।

### अपेक्षित परिणाम

* `output.xlsb` नाम की फ़ाइल निर्दिष्ट डायरेक्टरी में दिखाई देती है।  
* Excel में फ़ाइल खोलने पर एक ही शीट **DataSheet** शीर्षक के साथ दिखती है।  
* **File → Info → Properties → Advanced Properties → Custom** में आप दो कस्टम प्रॉपर्टीज़ पाएँगे (`ReportId` = 12345, `GeneratedBy` = MyApp)।

![Excel वर्कबुक बनाने का चित्रण](image.png){.align-center alt="एक सहेजी गई XLSB फ़ाइल के साथ कस्टम मेटाडेटा दर्शाते हुए Excel वर्कबुक बनाने का चित्रण"}

## सामान्य विविधताएँ और किनारे के मामले

### विशिष्ट नामों के साथ कई वर्कशीट्स जोड़ना

यदि आपके रिपोर्ट को कई शीट्स चाहिए, तो `Add` मेथड को दोहराएँ:

```csharp
Worksheet summary = workbook.Worksheets.Add("Summary");
Worksheet details = workbook.Worksheets.Add("Details");
```

### मौजूदा फ़ाइलों को संभालना

Excel में खुली फ़ाइल को ओवरराइट करने का प्रयास करने पर `IOException` फेंका जाता है। `Save` कॉल को `try/catch` ब्लॉक में रैप करें और या तो फ़ाइल बंद करें या नया नाम चुनें।

```csharp
try
{
    workbook.Save(outputPath, SaveFormat.Xlsb);
}
catch (IOException ex)
{
    Console.WriteLine("File is in use. Choose a different name or close the file.");
}
```

### वर्कशीट‑स्तर का डेटा सेट करना

सेल्स को भरने के लिए, वर्कशीट की `Cells` कलेक्शन का उपयोग करें:

```csharp
sheet.Cells["A1"].PutValue("Hello, world!");
sheet.Cells["B2"].PutValue(2024);
```

### वर्कबुक‑स्तर के कस्टम प्रॉपर्टीज़ सेट करना

यदि आपको पूरे वर्कबुक पर लागू होने वाला मेटाडेटा चाहिए (जैसा कि चरण 3 में दिखाया गया है), तो `workbook.CustomDocumentProperties` का उपयोग जारी रखें। Aspose.Cells में कोई अलग वर्कशीट‑स्तर का कस्टम‑प्रॉपर्टी कलेक्शन नहीं है।

## प्रो टिप्स

* **Performance tip:** बड़े वर्कबुक बनाते समय, सभी डेटा भरने के बाद तक स्वचालित गणना (`workbook.Settings.CalculateFormula = false`) को निष्क्रिय करें।  
* **Memory tip:** बहुत बड़े XLSB फ़ाइलों के लिए, पूरी फ़ाइल को मेमोरी में लोड करने से बचने हेतु स्ट्रीमिंग API (`Workbook.CreateStream`) पर विचार करें।  
* **Compatibility tip:** XLSB को Excel 2007 और बाद के संस्करण समर्थन करते हैं। यदि आपको पुराने संस्करणों का समर्थन चाहिए, तो `SaveFormat.Xlsx` पर स्विच करें।

## निष्कर्ष

अब आप जानते हैं कि Aspose.Cells का उपयोग करके C# में **create excel workbook**, **set worksheet name**, और **write custom metadata** कैसे किया जाता है। पूर्ण समाधान एक साफ़, पुन: उपयोग योग्य पैटर्न दर्शाता है जिसे आप मल्टी‑शीट रिपोर्ट, अधिक समृद्ध मेटाडेटा, या वैकल्पिक आउटपुट फ़ॉर्मेट जैसे XLSX या CSV के लिए विस्तारित कर सकते हैं।

अगला, आप निम्नलिखित का अन्वेषण कर सकते हैं:

* **populate cells with data** (`sheet.Cells["A1"].PutValue("Hello")`);
* **apply styling** (`Style style = workbook.CreateStyle(); style.Font.Color = System.Drawing.Color.Blue;`);
* **export to PDF** (`workbook.Save("report.pdf", SaveFormat.Pdf)`).

ये विषय यहाँ कवर किए गए अवधारणाओं पर सीधे आधारित हैं और आपको किसी भी .NET एप्लिकेशन के लिए मजबूत, स्वचालित Excel समाधान बनाने में मदद करेंगे। कोडिंग का आनंद लें!

## अगला आप क्या सीखें?

निम्नलिखित ट्यूटोरियल्स निकट संबंधित विषयों को कवर करते हैं जो इस गाइड में प्रदर्शित तकनीकों पर आधारित हैं। प्रत्येक संसाधन में पूर्ण कार्यशील कोड उदाहरण और चरण‑दर‑चरण व्याख्याएँ शामिल हैं जो आपको अतिरिक्त API सुविधाओं में महारत हासिल करने और अपने प्रोजेक्ट्स में वैकल्पिक कार्यान्वयन दृष्टिकोणों का अन्वेषण करने में मदद करती हैं।

- [Excel वर्कबुक बनाएं – कस्टम प्रॉपर्टीज़ जोड़ें और XLSB के रूप में सहेजें](/cells/english/net/document-properties/create-excel-workbook-add-custom-properties-and-save-as-xlsb/)
- [C# में Excel वर्कबुक बनाएं और डेटा लिखें – पूर्ण चरण‑दर‑चरण गाइड](/cells/english/net/excel-workbook/create-excel-workbook-and-write-data-in-c-full-step-by-step/)
- [Excel वर्कबुक बनाएं और C# में वर्कशीट में तिथि जोड़ें](/cells/english/net/excel-workbook/create-excel-workbook-and-add-date-to-worksheet-in-c/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}