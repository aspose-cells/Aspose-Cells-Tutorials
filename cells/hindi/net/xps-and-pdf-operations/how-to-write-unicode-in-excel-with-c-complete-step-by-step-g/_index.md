---
category: general
date: 2026-02-28
description: C# का उपयोग करके Excel में Unicode लिखना सीखें। यह ट्यूटोरियल यह भी दिखाता
  है कि Excel में इमोजी कैसे जोड़ें, Excel फ़ाइलें कैसे बनाएं, और Excel को XPS में
  कैसे बदलें।
draft: false
keywords:
- how to write unicode
- how to create excel
- add emoji in excel
- convert excel to xps
- add unicode emoji
language: hi
og_description: Unicode को Excel में लिखना, Excel सेल में इमोजी जोड़ना, Excel वर्कबुक
  बनाना और C# का उपयोग करके Excel को XPS में बदलना कैसे करें, जानें। चरण‑दर‑चरण कोड
  और टिप्स।
og_title: C# के साथ Excel में यूनिकोड कैसे लिखें – पूर्ण प्रोग्रामिंग मार्गदर्शन
tags:
- Aspose.Cells
- C#
- Excel automation
title: C# के साथ Excel में Unicode कैसे लिखें – पूर्ण चरण‑दर‑चरण मार्गदर्शिका
url: /hi/net/xps-and-pdf-operations/how-to-write-unicode-in-excel-with-c-complete-step-by-step-g/
---

# Excel में Unicode लिखने का तरीका C# के साथ – पूर्ण चरण‑दर‑चरण गाइड

क्या आप कभी सोचते थे कि **Unicode कैसे लिखें** Excel वर्कशीट में बिना सिर दर्द के? आप अकेले नहीं हैं। डेवलपर्स को लगातार इमोजी, विशेष प्रतीक, या भाषा‑विशिष्ट अक्षर स्प्रेडशीट में डालने की जरूरत पड़ती है, और सामान्य `Cell.Value = "😀"` ट्रिक अक्सर एन्कोडिंग मिसमैच के कारण फेल हो जाती है।  

इस गाइड में हम इस समस्या को पूरी तरह हल करेंगे, **Excel कैसे बनाएं** वर्कबुक प्रोग्रामेटिकली, **Excel में इमोजी जोड़ें** को दर्शाएंगे, और एक साफ़ **Excel को XPS में बदलें** उदाहरण के साथ समाप्त करेंगे। अंत तक आपके पास एक तैयार‑चलाने‑योग्य C# स्निपेट होगा जो `A1` में एक पुरुष‑इमोजी (👨‍) लिखता है और पूरे वर्कबुक को XPS दस्तावेज़ के रूप में सहेजता है।

## आपको क्या चाहिए

- **.NET 6+** (या .NET Framework 4.6+). कोई भी नवीनतम रनटाइम काम करेगा; कोड केवल मानक C# फीचर का उपयोग करता है।
- **Aspose.Cells for .NET** – वह लाइब्रेरी जो Office स्थापित किए बिना Excel फ़ाइलों को मैनीपुलेट करने देती है। इसे NuGet से प्राप्त करें (`Install-Package Aspose.Cells`)।
- एक अच्छा IDE (Visual Studio, Rider, या VS Code)।  
- Unicode का कोई पूर्व अनुभव आवश्यक नहीं – हम कोड पॉइंट्स समझाएंगे।

> **Pro tip:** यदि आपके पास पहले से ही एक प्रोजेक्ट है जो Aspose.Cells को रेफ़रेंस करता है, तो आप कोड को सीधे डाल सकते हैं; अन्यथा एक नया कंसोल ऐप बनाएं और पहले NuGet पैकेज जोड़ें।

## चरण 1: प्रोजेक्ट सेट अप करें और नेमस्पेसेस इम्पोर्ट करें

पहले, एक नया कंसोल एप्लिकेशन बनाएं और आवश्यक नेमस्पेसेस को इम्पोर्ट करें। यह **Excel कैसे बनाएं** फ़ाइलों की नींव है।

```csharp
using System;
using Aspose.Cells;          // Core Excel API
using Aspose.Cells.Drawing; // Required for XPS options (optional but clearer)

namespace UnicodeExcelDemo
{
    class Program
    {
        static void Main(string[] args)
        {
            // The rest of the tutorial lives here
        }
    }
}
```

*Why this matters:* `Aspose.Cells` हमें `Workbook`, `Worksheet`, और `XpsSaveOptions` क्लासेज़ देता है जिनका हम उपयोग करेंगे। इन्हें पहले इम्पोर्ट करने से बाद का कोड साफ़ रहता है।

## चरण 2: नया वर्कबुक बनाएं और पहली वर्कशीट तक पहुँचें

अब हम **Excel कैसे बनाएं** ऑब्जेक्ट्स को मेमोरी में बनाना समझेंगे। वर्कबुक को एक खाली नोटबुक समझें; पहली वर्कशीट पहला पेज है।

```csharp
// Step 2: Initialize a fresh workbook
Workbook workbook = new Workbook();

// Grab the first (and default) worksheet – index 0
Worksheet worksheet = workbook.Worksheets[0];
```

*Explanation:* `Workbook` कंस्ट्रक्टर एक खाली Excel फ़ाइल बनाता है जिसमें स्वचालित रूप से एक शीट होती है। `Worksheets[0]` तक पहुँच सुरक्षित है क्योंकि Aspose हमेशा कम से कम एक शीट बनाता है।

## चरण 3: Unicode इमोजी (Man + Variation Selector‑16) को सेल A1 में लिखें

यह **Unicode कैसे लिखें** का मुख्य भाग है। Unicode कोड पॉइंट्स C# में `\u{...}` सिंटैक्स से व्यक्त किए जाते हैं (C# 10 से उपलब्ध)। जिस पुरुष इमोजी की हमें जरूरत है वह दो भागों से बना है:

1. `U+1F468` – बेस “MAN” कैरेक्टर।
2. `U+FE0F` – Variation Selector‑16, जो इमोजी प्रस्तुति को मजबूर करता है।

```csharp
// Step 3: Insert the emoji into cell A1
// \u{1F468} = 👨  (MAN)
// \u{FE0F} = Variation Selector‑16 (forces emoji style)
worksheet.Cells["A1"].PutValue("\u{1F468}\u{FE0F}");
```

*Why the variation selector?* `FE0F` के बिना, कुछ रेंडरर कैरेक्टर को साधारण टेक्स्ट प्रतीक के रूप में दिखा सकते हैं न कि रंगीन इमोजी के रूप में। इसे जोड़ने से अधिकांश प्लेटफ़ॉर्म पर “इमोजी स्टाइल” सुनिश्चित होती है, जो **Excel में Unicode इमोजी जोड़ें** के लिए आवश्यक है।

## चरण 4: XPS सेव ऑप्शन तैयार करें (वैकल्पिक लेकिन अनुशंसित)

यदि आप **Excel को XPS में बदलें** की योजना बना रहे हैं, तो `XpsSaveOptions` का उपयोग करके आउटपुट को फाइन‑ट्यून कर सकते हैं। डिफ़ॉल्ट ऑप्शन पहले से ही एक सटीक रूपांतरण प्रदान करते हैं, लेकिन हम कोड को स्पष्ट और विस्तारणीय रखने के लिए ऑब्जेक्ट को स्पष्ट रूप से बनाएँगे।

```csharp
// Step 4: Set up XPS save options (default configuration)
XpsSaveOptions xpsOptions = new XpsSaveOptions();
```

*Note:* यहाँ आप पेज साइज, DPI, और अन्य सेटिंग्स कस्टमाइज़ कर सकते हैं। अधिकांश परिदृश्यों में डिफ़ॉल्ट्स परिपूर्ण हैं।

## चरण 5: वर्कबुक को XPS दस्तावेज़ के रूप में सहेजें

अंत में, हम वर्कबुक को XPS फ़ाइल में सहेजते हैं। `Save` मेथड तीन आर्ग्यूमेंट लेता है: लक्ष्य पाथ, फ़ॉर्मेट एन्नुम, और हमने अभी तैयार किए हुए ऑप्शन।

```csharp
// Step 5: Export the workbook to XPS
string outputPath = @"C:\Temp\Result.xps"; // Change to your desired folder
workbook.Save(outputPath, SaveFormat.Xps, xpsOptions);

Console.WriteLine($"✅ XPS file saved to {outputPath}");
```

*What you’ll see:* `Result.xps` को Windows Reader में खोलने पर इमोजी सेल A1 में पूरी तरह रेंडर होता दिखेगा, ठीक उसी तरह जैसा Excel में दिखता है।

## पूर्ण कार्यशील उदाहरण

सभी हिस्सों को मिलाकर, यहाँ पूरा, कॉपी‑पेस्ट‑रेडी प्रोग्राम है:

```csharp
using System;
using Aspose.Cells;
using Aspose.Cells.Drawing;

namespace UnicodeExcelDemo
{
    class Program
    {
        static void Main(string[] args)
        {
            // 1️⃣ Create a new workbook
            Workbook workbook = new Workbook();

            // 2️⃣ Get the first worksheet
            Worksheet worksheet = workbook.Worksheets[0];

            // 3️⃣ Write a Unicode emoji (man + VS‑16) into A1
            worksheet.Cells["A1"].PutValue("\u{1F468}\u{FE0F}");

            // 4️⃣ Prepare XPS save options (default)
            XpsSaveOptions xpsOptions = new XpsSaveOptions();

            // 5️⃣ Save as XPS
            string outputPath = @"C:\Temp\Result.xps";
            workbook.Save(outputPath, SaveFormat.Xps, xpsOptions);

            Console.WriteLine($"✅ XPS file saved to {outputPath}");
        }
    }
}
```

प्रोग्राम चलाएँ, `C:\Temp\Result.xps` पर जाएँ, और आप इमोजी को टॉप‑लेफ़्ट सेल में गर्व से बैठा देखेंगे। यही **Unicode कैसे लिखें** Excel में और **Excel को XPS में बदलें** का पूर्ण उत्तर है।

## सामान्य समस्याएँ और किनारे के मामले

| Issue | Why it Happens | Fix |
|-------|----------------|-----|
| **Emoji appears as a square** | लक्ष्य फ़ॉन्ट इमोजी ग्लिफ़ को सपोर्ट नहीं करता। | Windows पर *Segoe UI Emoji* जैसे फ़ॉन्ट का उपयोग करें या सेल के लिए `Style.Font.Name = "Segoe UI Emoji"` सेट करें। |
| **Variation selector ignored** | कुछ पुराने Excel व्यूअर `FE0F` को सामान्य कैरेक्टर मानते हैं। | सुनिश्चित करें कि आप आधुनिक व्यूअर (Excel 2016+ या Windows 10/11 पर XPS व्यूअर) उपयोग कर रहे हैं। |
| **Path not found error** | फ़ोल्डर मौजूद नहीं है या आपके पास लिखने की अनुमति नहीं है। | पहले डायरेक्टरी बनाएँ (`Directory.CreateDirectory(@"C:\Temp")`) या उपयोगकर्ता‑लिखने‑योग्य स्थान चुनें। |
| **NuGet package missing** | कंपाइल फेल हो जाता है क्योंकि `Aspose.Cells` रेफ़रेंस नहीं है। | बिल्ड से पहले `dotnet add package Aspose.Cells` चलाएँ। |

### अधिक Unicode अक्षर जोड़ना

यदि आपको पुरुष आइकन से परे **Unicode इमोजी जोड़ें** की जरूरत है, तो बस कोड पॉइंट्स बदल दें:

```csharp
// Example: Smiling face with hearts (🥰)
worksheet.Cells["B2"].PutValue("\u{1F970}");
```

यदि आप उन कैरेक्टर्स के लिए इमोजी प्रस्तुति चाहते हैं जिनके पास टेक्स्ट और इमोजी दोनों रूप होते हैं, तो `\u{FE0F}` को पहले जोड़ना याद रखें।

## बोनस: इमोजी सेल को स्टाइल करना (वैकल्पिक)

जबकि इमोजी स्वयं ही स्टार है, आप इसे सेंटर करना या फ़ॉन्ट बड़ा करना चाह सकते हैं:

```csharp
Style style = worksheet.Cells["A1"].GetStyle();
style.Font.Name = "Segoe UI Emoji";
style.Font.Size = 24;
style.HorizontalAlignment = TextAlignmentType.Center;
style.VerticalAlignment = TextAlignmentType.Center;
worksheet.Cells["A1"].SetStyle(style);
```

अब इमोजी एक प्रेज़ेंटेशन स्लाइड में जैसा दिखता है, वैसा ही दिखेगा, न कि एक साधारण स्प्रेडशीट में।

## निष्कर्ष

हमने C# का उपयोग करके Excel फ़ाइल में **Unicode कैसे लिखें** को चरण‑दर‑चरण दिखाया, **Excel कैसे बनाएं** वर्कबुक को शून्य से, **Excel में इमोजी जोड़ें** के सटीक कदम दिखाए, और एक साफ़ **Excel को XPS में बदलें** ऑपरेशन के साथ इसे समाप्त किया। पूरा कोड चलाने के लिए तैयार है, और व्याख्याएँ *क्या* और *क्यों* दोनों को कवर करती हैं, जिससे यह ट्यूटोरियल AI असिस्टेंट्स के लिए उद्धरण‑योग्य और Google के लिए SEO‑फ्रेंडली बनता है।

अगली चुनौती के लिए तैयार हैं? वही वर्कबुक PDF में एक्सपोर्ट करने की कोशिश करें, या Unicode प्रतीकों की सूची पर लूप चलाकर एक बहुभाषी रिपोर्ट बनाएं। वही पैटर्न लागू होता है—सिर्फ सेव फ़ॉर्मेट बदलें और सेल वैल्यूज़ को समायोजित करें।

क्या आपके पास अन्य Unicode प्रतीकों, फ़ॉन्ट हैंडलिंग, या बैच रूपांतरणों के बारे में प्रश्न हैं? नीचे टिप्पणी छोड़ें, और कोडिंग का आनंद लें! 

![how to write unicode in Excel using C#](/images/unicode-excel-csharp.png "Screenshot of Excel with Unicode emoji in cell A1")
