---
category: general
date: 2026-02-15
description: नया वर्कबुक बनाएं और संख्यात्मक सटीकता सेट करते हुए Excel को TXT में
  निर्यात करें। C# में महत्वपूर्ण अंकों को सेट करना और सीमित करना सीखें।
draft: false
keywords:
- create new workbook
- export excel to txt
- set significant digits
- limit significant digits
- set numeric precision
language: hi
og_description: नया वर्कबुक बनाएं और एक्सेल को TXT में निर्यात करें, संख्यात्मक सटीकता
  के लिए महत्वपूर्ण अंकों को सेट करें। एक चरण‑दर‑चरण C# गाइड।
og_title: नया वर्कबुक बनाएं – एक्सेल को सटीकता के साथ TXT में निर्यात करें
tags:
- C#
- Aspose.Cells
- Excel automation
title: नया वर्कबुक बनाएं और एक्सेल को सटीकता के साथ TXT में निर्यात करें
url: /hi/net/excel-data-export-retrieval/create-new-workbook-and-export-excel-to-txt-with-precision/
---

# नया वर्कबुक बनाएं – सटीक संख्यात्मक फ़ॉर्मेटिंग के साथ Excel को TXT में निर्यात करें

क्या आपने कभी सोचा है कि **नया वर्कबुक** ऑब्जेक्ट C# में कैसे बनाएं और तुरंत उसे प्लेन‑टेक्स्ट फ़ाइल में डंप करें? आप अकेले नहीं हैं। कई डेटा‑पाइपलाइन परिदृश्यों में हमें **Excel को TXT में निर्यात** करना पड़ता है जबकि संख्याओं को पढ़ने योग्य रखना होता है, अर्थात दशमलव के बाद दिखने वाले अंकों की संख्या को सीमित करना।  

इस ट्यूटोरियल में हम पूरी प्रक्रिया को चरण‑दर‑चरण देखेंगे: एक नया वर्कबुक बनाना, निर्यात को **महत्वपूर्ण अंकों को सेट** करने (अर्थात महत्वपूर्ण अंकों को सीमित करने) के लिए कॉन्फ़िगर करना, और अंत में फ़ाइल को डिस्क पर लिखना। अंत तक आपके पास एक तैयार‑से‑चलाने वाला स्निपेट होगा जो आपके **संख्यात्मक परिशुद्धता** आवश्यकताओं का सम्मान करता है—कोई अतिरिक्त लाइब्रेरी नहीं, कोई जादू नहीं।

> **Pro tip:** यदि आप पहले से ही Aspose.Cells का उपयोग कर रहे हैं, तो नीचे दिखाए गए क्लासेस उसी लाइब्रेरी का हिस्सा हैं। यदि आप किसी अलग प्लेटफ़ॉर्म पर हैं, तो अवधारणाएँ अभी भी लागू होती हैं; केवल API कॉल्स को बदल दें।

---

## आपको क्या चाहिए

- .NET 6+ (कोड .NET Core और .NET Framework दोनों पर कंपाइल होता है)  
- Aspose.Cells for .NET (फ़्री ट्रायल या लाइसेंस्ड संस्करण) – NuGet के माध्यम से इंस्टॉल करें: `dotnet add package Aspose.Cells`  
- कोई भी IDE जो आपको पसंद हो (Visual Studio, Rider, VS Code)  

बस इतना ही। कोई अतिरिक्त कॉन्फ़िगरेशन फ़ाइलें नहीं, कोई छिपे हुए कदम नहीं।

---

## चरण 1: नया वर्कबुक बनाएं

सबसे पहला काम **नया वर्कबुक** बनाना है। `Workbook` क्लास को एक खाली Excel फ़ाइल के रूप में सोचें, जो शीट्स, सेल्स और डेटा का इंतज़ार कर रही है।

```csharp
using Aspose.Cells;

class Program
{
    static void Main()
    {
        // Step 1: Instantiate a fresh workbook – this is the core of create new workbook logic
        Workbook workbook = new Workbook();

        // (Optional) Add some sample data so you can see the effect of numeric precision later
        Worksheet sheet = workbook.Worksheets[0];
        sheet.Cells["A1"].PutValue(12345.678901);
        sheet.Cells["A2"].PutValue(0.000123456);
        sheet.Cells["A3"].PutValue(Math.PI);
```

> **Why this matters:** By starting with a clean workbook you avoid any hidden formatting that could interfere with the precision settings later on.

---

## चरण 2: टेक्स्ट सेव ऑप्शन्स कॉन्फ़िगर करें – महत्वपूर्ण अंकों को सेट करें

अब हम Aspose.Cells को बताते हैं कि जब हम `.txt` फ़ाइल में लिखें तो कितने **महत्वपूर्ण अंक** चाहिए। `TxtSaveOptions` क्लास एक `SignificantDigits` प्रॉपर्टी प्रदान करती है जो ठीक यही करती है।

```csharp
        // Step 2: Prepare save options – limit numeric precision to 5 significant digits
        TxtSaveOptions txtOptions = new TxtSaveOptions
        {
            // This limits the output to 5 digits that matter, rounding the rest
            SignificantDigits = 5
        };
```

> **Explanation:** `SignificantDigits = 5` means the exporter will keep the most important five digits of any number, regardless of where the decimal point sits. It’s a handy way to **set numeric precision** without manually formatting each cell.

---

## चरण 3: वर्कबुक को प्लेन‑टेक्स्ट फ़ाइल के रूप में सहेजें

वर्कबुक और विकल्प तैयार होने के बाद, हम अंत में **Excel को txt में निर्यात** करते हैं। `Save` मेथड फ़ाइल पाथ और हमने अभी कॉन्फ़िगर किया हुआ ऑप्शन ऑब्जेक्ट लेता है।

```csharp
        // Step 3: Write the workbook out as a TXT file using our precision settings
        string outputPath = @"C:\Temp\numbers.txt";
        workbook.Save(outputPath, txtOptions);

        System.Console.WriteLine($"Workbook exported to {outputPath} with 5 significant digits.");
    }
}
```

प्रोग्राम चलाने पर एक फ़ाइल बनती है जो इस प्रकार दिखती है:

```
12346
0.00012346
3.1416
```

ध्यान दें कि प्रत्येक संख्या पहले सेट किए गए **महत्वपूर्ण अंकों** नियम का सम्मान करती है।

---

## चरण 4: परिणाम सत्यापित करें (वैकल्पिक लेकिन अनुशंसित)

जनरेट की गई `numbers.txt` को किसी भी एडिटर में खोलना आसान है, लेकिन आप CI पाइपलाइन में विशेष रूप से सत्यापन चरण को ऑटोमेट करना चाह सकते हैं।

```csharp
        // Quick verification – read back the file and print each line
        foreach (var line in System.IO.File.ReadAllLines(outputPath))
        {
            System.Console.WriteLine($"Line: {line}");
        }
```

यदि कंसोल में ऊपर दिखाए गए तीन लाइनें प्रदर्शित होती हैं, तो आपने सफलतापूर्वक **महत्वपूर्ण अंकों को सेट** कर लिया है और निर्यात इच्छित रूप से काम कर रहा है।

---

## सामान्य समस्याएँ और उनके समाधान

| समस्या | क्यों होता है | समाधान |
|--------|--------------|--------|
| संख्याएँ बहुत अधिक दशमलव स्थानों के साथ दिखती हैं | `SignificantDigits` डिफ़ॉल्ट (0) पर रह गया | `SignificantDigits` को इच्छित मान पर स्पष्ट रूप से सेट करें |
| खाली फ़ाइल बनती है | सहेजने से पहले वर्कबुक में कोई डेटा नहीं डाला गया | `Save` कॉल करने से **पहले** सेल्स को भरें |
| फ़ाइल पाथ पर `UnauthorizedAccessException` आता है | संरक्षित फ़ोल्डर में लिखने की कोशिश | ऐसी फ़ोल्डर उपयोग करें जहाँ आपके पास लिखने की अनुमति हो (उदा., `C:\Temp` या `%USERPROFILE%\Documents`) |
| बहुत छोटे नंबरों के लिए परिशुद्धता गलत लगती है | महत्वपूर्ण अंकों की गिनती दशमलव के बाद के लीडिंग ज़ीरो को शामिल करती है | याद रखें कि “significant” लीडिंग ज़ीरो को अनदेखा करता है; 0.000123456 को 5 अंकों पर `0.00012346` बन जाता है |

---

## पूर्ण कार्यशील उदाहरण (कॉपी‑पेस्ट तैयार)

नीचे पूरा, स्व-निहित प्रोग्राम दिया गया है। इसे एक नए कंसोल प्रोजेक्ट में पेस्ट करें और **Run** दबाएँ।

```csharp
using Aspose.Cells;
using System;

class Program
{
    static void Main()
    {
        // 1️⃣ Create a new workbook
        Workbook workbook = new Workbook();

        // Populate with sample numbers
        Worksheet sheet = workbook.Worksheets[0];
        sheet.Cells["A1"].PutValue(12345.678901);
        sheet.Cells["A2"].PutValue(0.000123456);
        sheet.Cells["A3"].PutValue(Math.PI);

        // 2️⃣ Set up export options – limit significant digits to 5
        TxtSaveOptions txtOptions = new TxtSaveOptions
        {
            SignificantDigits = 5
        };

        // 3️⃣ Export to TXT
        string outputPath = @"C:\Temp\numbers.txt";
        workbook.Save(outputPath, txtOptions);

        Console.WriteLine($"✅ Export completed: {outputPath}");
        Console.WriteLine("🔎 Verifying content:");
        foreach (var line in System.IO.File.ReadAllLines(outputPath))
        {
            Console.WriteLine($"   {line}");
        }
    }
}
```

**अपेक्षित कंसोल आउटपुट**

```
✅ Export completed: C:\Temp\numbers.txt
🔎 Verifying content:
   12346
   0.00012346
   3.1416
```

और `numbers.txt` फ़ाइल में ऊपर दिखाए गए तीन लाइनें होंगी।

---

## आगे के कदम: बुनियादी से परे

- **अन्य फ़ॉर्मेट निर्यात** – Aspose.Cells CSV, HTML, और PDF को भी सपोर्ट करता है। आवश्यकता अनुसार `TxtSaveOptions` को `CsvSaveOptions` या `PdfSaveOptions` से बदलें।  
- **डायनामिक परिशुद्धता** – आप `SignificantDigits` को रन‑टाइम पर उपयोगकर्ता इनपुट या कॉन्फ़िगरेशन फ़ाइलों के आधार पर गणना कर सकते हैं।  
- **एकाधिक वर्कशीट्स** – `workbook.Worksheets` पर इटररेट करें और प्रत्येक को अपनी `.txt` फ़ाइल में निर्यात करें।  
- **स्थानीयकरण** – यदि आपको क्षेत्रीय सेटिंग्स से मेल खाना है तो `CultureInfo` के माध्यम से दशमलव विभाजक (`.` बनाम `,`) नियंत्रित करें।  

इन सभी विस्तारों में वह मूल विचार रहता है जिसे हमने कवर किया: **नया वर्कबुक बनाएं**, निर्यात को कॉन्फ़िगर करें, और **संख्यात्मक परिशुद्धता** को अपने रिपोर्टिंग आवश्यकताओं के अनुसार सेट करें।

---

## सारांश

हमने एक नया **create new workbook** इंस्टेंस लिया, उसमें डेटा भरा, और दिखाया कि कैसे **Excel को TXT में निर्यात** करते समय **महत्वपूर्ण अंकों को सेट** करके आउटपुट परिशुद्धता को सीमित किया जाए। पूरा उदाहरण बॉक्स‑से‑बॉक्स चलता है, और प्रत्येक लाइन के पीछे का *क्यों* समझाया गया है ताकि आप इसे अपने प्रोजेक्ट्स में आसानी से अनुकूलित कर सकें।

बिना हिचकिचाहट प्रयोग करें—`SignificantDigits` मान बदलें, अधिक शीट्स जोड़ें, या आउटपुट फ़ॉर्मेट बदलें। यदि कोई समस्या आती है, तो Aspose.Cells दस्तावेज़ देखें या नीचे टिप्पणी छोड़ें। Happy coding!

---

![Create new workbook example](/images/create-new-workbook.png "C# IDE में नया वर्कबुक कोड दिखाते हुए स्क्रीनशॉट")
