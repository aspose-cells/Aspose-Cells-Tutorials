---
category: general
date: 2026-12-20
description: Save excel file c# and apply alternating row colors by importing a DataTable
  and styling rows in just a few steps.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- save excel file c#
- apply alternating row colors
- import datatable to excel
- generate excel with alternating colors
- how to set row background color
language: hi
lastmod: 2026-12-20
og_description: Excel फ़ाइल को C# में सहेजें और तुरंत वैकल्पिक पंक्तियों के रंग जोड़ें।
  DataTable आयात करना, पंक्तियों को स्टाइल करना, और एक स्टाइल्ड वर्कबुक बनाना सीखें।
og_image_alt: C# console app saving an Excel workbook with alternating row colors
og_title: Save excel file c# – quick guide to alternating row colors
schemas:
- author: Aspose
  dateModified: '2026-12-20'
  description: Save excel file c# and apply alternating row colors by importing a
    DataTable and styling rows in just a few steps.
  headline: Save excel file c# with alternating row colors
  type: TechArticle
tags:
- C#
- Excel automation
- Aspose.Cells
title: वैकल्पिक पंक्तियों के रंगों के साथ C# में एक्सेल फ़ाइल सहेजें
url: /hi/net/excel-colors-and-background-settings/save-excel-file-c-with-alternating-row-colors/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Save excel file c# with alternating row colors

यदि आपको **save excel file c#** करना है और पंक्तियों को पढ़ने में आसान बनाना है, तो यह गाइड दिखाता है कि कैसे `DataTable` को इम्पोर्ट करें, वैकल्पिक बैकग्राउंड रंग लागू करें, और वर्कबुक को डिस्क पर लिखें। आप एक पूर्ण, चलाने योग्य उदाहरण देखेंगे जो केवल Aspose.Cells और कोर .NET APIs का उपयोग करता है।

टेबलर डेटा को Excel में एक्सपोर्ट करना रिपोर्टिंग, एनालिटिक्स, और यूज़र‑डाउनलोड फीचर्स के लिए एक सामान्य कार्य है। इस ट्यूटोरियल के अंत तक आप **import datatable to excel**, **apply alternating row colors**, और **save excel file c#** को एक ही मेथड कॉल से कर पाएँगे।

## Prerequisites

सुनिश्चित करें कि आपके पास है:

* .NET 6.0 या बाद का संस्करण स्थापित हो।
* Aspose.Cells for .NET लाइसेंस (डेवलपमेंट के लिए फ्री ट्रायल काम करता है)।
* `DataTable` का बेसिक ज्ञान।
* Visual Studio 2022 या कोई भी C#‑संगत IDE।

## Step 1: Set up the project and add Aspose.Cells

एक कंसोल प्रोजेक्ट बनाएँ और Aspose.Cells NuGet पैकेज जोड़ें:

```bash
dotnet new console -n ExcelStyler
cd ExcelStyler
dotnet add package Aspose.Cells
```

यह पैकेज `Workbook`, `Style`, और संबंधित टाइप्स प्रदान करता है जो **save excel file c#** को कस्टम फॉर्मेटिंग के साथ करने के लिए आवश्यक हैं।

## Step 2: Prepare a sample DataTable

डेमॉन्स्ट्रेशन के लिए हम एक छोटा `DataTable` बनाते हैं। आवश्यकता अनुसार इसे अपने डेटा स्रोत से बदलें।

```csharp
using System;
using System.Data;

DataTable GetSampleData()
{
    var table = new DataTable("Report");
    table.Columns.Add("Id", typeof(int));
    table.Columns.Add("Name", typeof(string));
    table.Columns.Add("Score", typeof(double));

    table.Rows.Add(1, "Alice", 85.5);
    table.Rows.Add(2, "Bob", 92.0);
    table.Rows.Add(3, "Charlie", 78.3);
    table.Rows.Add(4, "Diana", 88.8);
    table.Rows.Add(5, "Ethan", 91.2);

    return table;
}
```

## Step 3: Create the workbook and define row styles

**how to set row background color** का मूल भाग एक `Style[]` बनाना है जो दो शेड्स के बीच वैकल्पिक रूप से बदलता है। Aspose.Cells आपको प्रत्येक पंक्ति के लिए एक नया `Style` ऑब्जेक्ट बनाने और उसकी फ़िल को कस्टमाइज़ करने की अनुमति देता है।

```csharp
using Aspose.Cells;
using System.Drawing;

// Create a new workbook
var workbook = new Workbook();

// Retrieve the source data
DataTable dataTable = GetSampleData();

// Build a style array – one style per data row
Style[] rowStyles = new Style[dataTable.Rows.Count];
for (int i = 0; i < rowStyles.Length; i++)
{
    // Create a new style instance
    rowStyles[i] = workbook.CreateStyle();

    // Alternate between LightYellow and LightCyan
    rowStyles[i].ForegroundColor = (i % 2 == 0) ? Color.LightYellow : Color.LightCyan;
    rowStyles[i].Pattern = BackgroundType.Solid;
}
```

**Why this works**

* `CreateStyle()` एक अलग स्टाइल लौटाता है जो अन्य सेल्स को प्रभावित नहीं करेगा।  
* `ForegroundColor` को `Pattern = BackgroundType.Solid` के साथ सेट करने से सेल बैकग्राउंड भर जाता है।  
* मोड्यूलो ऑपरेशन (`i % 2`) वैकल्पिक प्रभाव बनाता है जो **apply alternating row colors** के लिए आवश्यक है।

## Step 4: Import the DataTable with the style array

अब डेटा को पहले वर्कशीट में इम्पोर्ट करें और पहले से निर्मित स्टाइल एरे को संलग्न करें। `ImportDataTable` ओवरलोड जो `Style[]` स्वीकार करता है, प्रत्येक स्टाइल को संबंधित पंक्ति पर लागू करता है।

```csharp
// Import the DataTable into the first worksheet, applying the style array
Worksheet sheet = workbook.Worksheets[0];
sheet.Cells.ImportDataTable(dataTable, true, "A1", rowStyles);
```

मुख्य बिंदु:

* `true` Aspose.Cells को कॉलम हेडर लिखने के लिए बताता है।  
* `"A1"` वह टॉप‑लेफ़्ट सेल दर्शाता है जहाँ डेटा शुरू होता है।  
* `rowStyles` प्रदान करने से यह सुनिश्चित होता है कि प्रत्येक इम्पोर्टेड पंक्ति को सही बैकग्राउंड रंग मिले।

## Step 5: Save the styled workbook to disk

अंत में वर्कबुक को सहेजें। यह चरण **save excel file c#** लक्ष्य को पूरा करता है।

```csharp
using System.IO;

// Define the output path – adjust as needed
string outputPath = Path.Combine(
    Environment.GetFolderPath(Environment.SpecialFolder.Desktop),
    "StyledReport.xlsx");

// Save the workbook
workbook.Save(outputPath);

Console.WriteLine($"Workbook saved to: {outputPath}");
```

जब आप `StyledReport.xlsx` खोलेंगे तो आपको हेडर पंक्ति डिफ़ॉल्ट स्टाइलिंग के साथ और प्रत्येक डेटा पंक्ति LightYellow और LightCyan में वैकल्पिक रूप से रंगी हुई दिखेगी।

## Full working example

निम्नलिखित स्व-निहित प्रोग्राम को कॉपी, पेस्ट और चलाएँ:

```csharp
using System;
using System.Data;
using System.Drawing;
using System.IO;
using Aspose.Cells;

class Program
{
    static void Main()
    {
        // Step 1: Create sample data
        DataTable dataTable = GetSampleData();

        // Step 2: Initialize workbook
        var workbook = new Workbook();

        // Step 3: Build alternating row styles
        Style[] rowStyles = new Style[dataTable.Rows.Count];
        for (int i = 0; i < rowStyles.Length; i++)


## What Should You Learn Next?


निम्नलिखित ट्यूटोरियल्स उन विषयों को कवर करते हैं जो इस गाइड में दिखाए गए तकनीकों पर आधारित हैं। प्रत्येक संसाधन में पूर्ण कार्यशील कोड उदाहरण और चरण‑दर‑चरण व्याख्याएँ शामिल हैं, जिससे आप अतिरिक्त API फीचर्स में महारत हासिल कर सकें और अपने प्रोजेक्ट्स में वैकल्पिक इम्प्लीमेंटेशन अप्रोच को एक्सप्लोर कर सकें।

- [Apply Alternating Row Colors in Excel with C# – Complete Guide](/cells/english/net/excel-colors-and-background-settings/apply-alternating-row-colors-in-excel-with-c-complete-guide/)
- [Add background color excel – Alternating Row Styles in C#](/cells/english/net/excel-colors-and-background-settings/add-background-color-excel-alternating-row-styles-in-c/)
- [How to add alternating column colors in Excel using C#](/cells/english/net/excel-colors-and-background-settings/how-to-add-alternating-column-colors-in-excel-using-c/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}