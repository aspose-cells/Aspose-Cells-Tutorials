---
category: general
date: 2026-02-15
description: Aspose.Cells के साथ वर्कबुक कैसे बनाएं, स्ट्रिंग को डेट में बदलें, और
  सेल को डेट के रूप में फॉर्मेट करें। सेल नंबर फॉर्मेट सेट करना और Excel की डेट को
  आसानी से पढ़ना सीखें।
draft: false
keywords:
- how to create workbook
- convert string to date
- format cell as date
- set cell number format
- read excel date
language: hi
og_description: वर्कबुक कैसे बनाएं, स्ट्रिंग को डेट में बदलें, और सेल को डेट के रूप
  में फ़ॉर्मेट करें। एक्सेल डेट पढ़ने के लिए पूर्ण चरण‑दर‑चरण गाइड।
og_title: C# में वर्कबुक कैसे बनाएं और स्ट्रिंग को डेट में बदलें
tags:
- C#
- Aspose.Cells
- Excel automation
title: C# में वर्कबुक कैसे बनाएं और स्ट्रिंग को डेट में बदलें
url: /hi/net/excel-custom-number-date-formatting/how-to-create-workbook-and-convert-string-to-date-in-c/
---

# C# में वर्कबुक कैसे बनाएं और स्ट्रिंग को तिथि में बदलें

क्या आपने कभी सोचा है **how to create workbook** जो साधारण टेक्स्ट जैसे `"R3-04-01"` को वास्तविक `DateTime` मान में बदल देता है? आप अकेले नहीं हैं—कई डेवलपर्स को लेगेसी सिस्टम या यूज़र इनपुट से डेटा खींचते समय यही समस्या आती है। अच्छी खबर? कुछ ही लाइनों के C# और Aspose.Cells के साथ आप इसे तुरंत कर सकते हैं, बिना मैन्युअल पार्सिंग के।

इस ट्यूटोरियल में हम पूरी प्रक्रिया को चरण-दर-चरण देखेंगे: वर्कबुक बनाना, तिथि स्ट्रिंग डालना, सही **format cell as date** लागू करना, इंजन को **set cell number format** करने के लिए मजबूर करना, और अंत में **read excel date** को `DateTime` के रूप में पढ़ना। अंत तक आपके पास एक runnable स्निपेट होगा जिसे आप किसी भी .NET प्रोजेक्ट में डाल सकते हैं।

## आवश्यकताएँ

- .NET 6+ (या .NET Framework 4.7.2+)
- **Aspose.Cells for .NET** NuGet पैकेज (`Install-Package Aspose.Cells`)
- C# सिंटैक्स की बुनियादी समझ
- Visual Studio या VS Code जैसा IDE (कोई भी चलेगा)

कोई अतिरिक्त कॉन्फ़िगरेशन आवश्यक नहीं है—Aspose.Cells सभी जटिल कार्यों को आंतरिक रूप से संभालता है।

## चरण 1: How to create workbook – Excel फ़ाइल को इनिशियलाइज़ करें

सबसे पहले, हमें एक नया workbook ऑब्जेक्ट चाहिए। इसे एक खाली नोटबुक की तरह सोचें जहाँ प्रत्येक worksheet एक पेज होता है।

```csharp
using Aspose.Cells;

 // Step 1: Create a new workbook
 var workbook = new Workbook();          // Empty workbook with one default sheet
```

*Why this matters:* वर्कबुक बनाना हमें सेल्स, स्टाइल्स और फॉर्मूले के लिए एक कंटेनर देता है। इसके बिना, तिथि स्ट्रिंग रखने की कोई जगह नहीं रहती।

## चरण 2: Convert string to date – कच्चा टेक्स्ट डालें

अब हम कच्ची तिथि स्ट्रिंग को पहले worksheet की सेल **A1** में डालते हैं। स्ट्रिंग एक कस्टम फॉर्मेट (`R3-04-01`) का उपयोग करती है जिसे Excel डिफ़ॉल्ट रूप से पहचानता नहीं है।

```csharp
 // Step 2: Insert a date string into cell A1 of the first worksheet
 var targetCell = workbook.Worksheets[0].Cells["A1"];
 targetCell.PutValue("R3-04-01");        // Raw text, not yet a date
```

*Why we do this:* `PutValue` लिटरल टेक्स्ट को स्टोर करता है। यदि हम सीधे `DateTime` सेट करने की कोशिश करें, तो कस्टम फॉर्मेट खो जाएगा। इसे टेक्स्ट के रूप में रखने से बाद में हम **set cell number format** लागू कर सकते हैं जो Excel को बताता है कि इसे कैसे इंटरप्रेट करना है।

## चरण 3: Format cell as date – स्टाइल नंबर 14 लागू करें

Excel की बिल्ट‑इन डेट स्टाइल 14 `mm-dd-yy` के बराबर है। इस स्टाइल को असाइन करके हम इंजन को बताते हैं, “इस सेल की सामग्री को एक तिथि के रूप में ट्रीट करें।”

```csharp
 // Step 3: Apply a date number format (style number 14) to the cell
 targetCell.SetStyle(new Style { Number = 14 });
```

*What happens under the hood:* `Number` प्रॉपर्टी Excel के आंतरिक number‑format IDs से मैप होती है। जब वर्कबुक री‑कैल्कुलेट होता है, तो Excel प्रदान किए गए फॉर्मेट का उपयोग करके टेक्स्ट को एक सीरियल डेट में बदलने की कोशिश करेगा।

## चरण 4: Set cell number format – री‑कैल्कुलेशन को मजबूर करें

Excel तब तक टेक्स्ट को जादू से नहीं बदलेगा जब तक हम उसे फॉर्मूले इवैल्युएट करने (या इस केस में, सेल को री‑इंटरप्रेट) नहीं कहते। `CalculateFormula` को कॉल करने से वह कन्वर्ज़न ट्रिगर होता है।

```csharp
 // Step 4: Recalculate any formulas so the cell value is interpreted as a date
 workbook.CalculateFormula();
```

*Tip:* यदि आप कई सेल्स के साथ काम कर रहे हैं, तो सभी फॉर्मेटिंग समाप्त करने के बाद आप `CalculateFormula` को एक बार कॉल कर सकते हैं—यह कुछ मिलीसेकंड बचाता है।

## चरण 5: Read Excel date – DateTime मान प्राप्त करें

अंत में, हम सेल से `DateTime` प्रतिनिधित्व निकालते हैं। Aspose.Cells इसे `DateTimeValue` के माध्यम से एक्सपोज़ करता है।

```csharp
 // Step 5: Retrieve the DateTime representation and display it
 Console.WriteLine(targetCell.DateTimeValue);
```

**अपेक्षित आउटपुट (डिफ़ॉल्ट ग्रेगोरियन कैलेंडर मानते हुए):**

```
2023-04-01 00:00:00
```

ध्यान दें कि `"R3-"` प्रीफ़िक्स को अनदेखा किया जाता है क्योंकि जब स्टाइल डेट होता है, तो Excel का डेट पार्सर संख्यात्मक भाग पर फोकस करता है। यदि आपकी स्ट्रिंग्स में अन्य प्रीफ़िक्स हैं, तो आपको उन्हें प्री‑प्रोसेस करना पड़ सकता है, लेकिन कई लेगेसी फॉर्मेट्स के लिए यह तरीका पूरी तरह काम करता है।

## पूर्ण कार्यशील उदाहरण

सब कुछ एक साथ मिलाकर, यहाँ पूरा, तैयार‑चलाने योग्य प्रोग्राम है:

```csharp
using System;
using Aspose.Cells;

class Program
{
    static void Main()
    {
        // Step 1: Create a new workbook
        var workbook = new Workbook();

        // Step 2: Insert a date string into cell A1 of the first worksheet
        var targetCell = workbook.Worksheets[0].Cells["A1"];
        targetCell.PutValue("R3-04-01");

        // Step 3: Apply a date number format (style number 14) to the cell
        targetCell.SetStyle(new Style { Number = 14 });

        // Step 4: Recalculate any formulas so the cell value is interpreted as a date
        workbook.CalculateFormula();

        // Step 5: Retrieve the DateTime representation and display it
        Console.WriteLine(targetCell.DateTimeValue);
    }
}
```

इसे `Program.cs` के रूप में सेव करें, Aspose.Cells पैकेज रिस्टोर करें, और `dotnet run` चलाएँ। आपको कंसोल में फॉर्मेटेड `DateTime` प्रिंट होते हुए दिखेगा।

## सामान्य विविधताएँ और किनारे के केस

### विभिन्न तिथि स्ट्रिंग्स

यदि आपका स्रोत डेटा `"2023/04/01"` या `"01‑Apr‑2023"` जैसा दिखता है, तो आप अभी भी उसी वर्कफ़्लो पर भरोसा कर सकते हैं—बस **Number** प्रॉपर्टी को उस पैटर्न से मेल खाने वाले फॉर्मेट में बदलें (उदाहरण के लिए, `d-mmm-yy` के लिए `Number = 15`)।

### लोकेल‑विशिष्ट फॉर्मेट्स

Excel वर्कबुक की लोकेल सेटिंग्स का सम्मान करता है। US‑स्टाइल पार्सिंग को मजबूर करने के लिए, वर्कबुक की कल्चर सेट करें:

```csharp
workbook.Settings.CultureInfo = new System.Globalization.CultureInfo("en-US");
```

### जब स्ट्रिंग पहचानी नहीं जाती

कभी‑कभी Excel तिथि का अनुमान नहीं लगा पाता (जैसे, `"R3-13-40"`). ऐसे मामलों में, स्ट्रिंग को प्री‑प्रोसेस करें:

```csharp
string raw = "R3-04-01";
string cleaned = raw.Replace("R3-", "");   // Remove the prefix
targetCell.PutValue(cleaned);
```

फिर वही नंबर फॉर्मेट लागू करें।

## प्रो टिप्स और पिटफ़ॉल्स

- **Pro tip:** केवल नंबर फॉर्मेट को बदलने के लिए `StyleFlag` का उपयोग करें, अन्य स्टाइल एट्रिब्यूट्स को जैसा है वैसा ही रखें।  
  ```csharp
  var style = targetCell.GetStyle();
  style.Number = 14;
  var flag = new StyleFlag { Number = true };
  targetCell.SetStyle(style, flag);
  ```
- **Watch out for:** ऐसे सेल पर मौजूदा स्टाइल्स को ओवर‑राइट करने से बचें जिसमें पहले से बॉर्डर या फ़ॉन्ट्स हों। `StyleFlag` एप्रोच इसे रोकता है।
- **Performance note:** यदि आप हजारों पंक्तियों को प्रोसेस कर रहे हैं, तो सभी अपडेट्स समाप्त करने के बाद `CalculateFormula` कॉल को बैच में करें; प्रत्येक पंक्ति पर कॉल करने से अनावश्यक ओवरहेड बढ़ता है।

## निष्कर्ष

अब आप जानते हैं **how to create workbook**, **convert string to date**, **format cell as date**, **set cell number format**, और अंत में **read excel date** को `DateTime` में वापस पढ़ना। पैटर्न सरल है: कच्चा टेक्स्ट डालें, डेट स्टाइल लागू करें, री‑कैल्कुलेशन को मजबूर करें, फिर वैल्यू पढ़ें।

यहाँ से आप इस लॉजिक को पूरे कॉलम्स तक विस्तारित कर सकते हैं, CSV डेटा इम्पोर्ट कर सकते हैं, या ऐसे रिपोर्ट बना सकते हैं जो स्वचालित रूप से लेगेसी डेट स्ट्रिंग्स को उचित Excel डेट में बदलते हैं।

उन्नत स्तर पर जाने के लिए तैयार हैं? कस्टम नंबर फॉर्मेट (`Number = 22`) लागू करके तिथियों को `yyyy-mm-dd` के रूप में दिखाने की कोशिश करें, या अधिक जटिल परिदृश्यों के लिए Aspose.Cells के `DateTimeConversion` यूटिलिटीज़ को एक्सप्लोर करें।

कोडिंग का आनंद लें! 🚀
