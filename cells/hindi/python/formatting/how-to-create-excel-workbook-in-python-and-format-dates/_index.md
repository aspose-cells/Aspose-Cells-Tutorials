---
category: general
date: 2026-12-20
description: जानिए कैसे Python में Excel वर्कबुक बनाएं, तिथियां डालें, सेल्स को mm/dd/yyyy
  फॉर्मेट में फॉर्मेट करें, तिथि के आधार पर सेल्स को रंगें, और वर्कबुक को XLSX के
  रूप में सहेजें।
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create excel workbook python
- color cells based on date
- save workbook as xlsx
- insert dates into excel cells
- format cells with mm/dd/yyyy
language: hi
lastmod: 2026-12-20
og_description: Python से Excel वर्कबुक बनाएं, तिथियां डालें, mm/dd/yyyy फ़ॉर्मेट
  लागू करें, तिथि के आधार पर सेल्स को रंगें और XLSX के रूप में सहेजें – पूर्ण चरण‑दर‑चरण
  गाइड।
og_image_alt: Screenshot of an Excel sheet where rows are colored pink for dates that
  fall on yesterday
og_title: Create Excel workbook in Python – add dates, format, and color cells
schemas:
- author: Aspose
  dateModified: '2026-12-20'
  description: Learn how to create Excel workbook Python, insert dates, format cells
    with mm/dd/yyyy, color cells based on date, and save workbook as XLSX.
  headline: How to create Excel workbook in Python and format dates
  type: TechArticle
- description: Learn how to create Excel workbook Python, insert dates, format cells
    with mm/dd/yyyy, color cells based on date, and save workbook as XLSX.
  name: How to create Excel workbook in Python and format dates
  steps:
  - name: Open `TimePeriodExample.xlsx` in Microsoft Excel or LibreOffice Calc.
    text: Open `TimePeriodExample.xlsx` in Microsoft Excel or LibreOffice Calc.
  - name: Check that cells `I19` and `K20` display dates in the `mm/dd/yyyy` format.
    text: Check that cells `I19` and `K20` display dates in the `mm/dd/yyyy` format.
  - name: If one of the dates equals yesterday’s date, the cell background should
      be pink.
    text: If one of the dates equals yesterday’s date, the cell background should
      be pink.
  - name: The label “Yesterday” appears in cell `I20`.
    text: The label “Yesterday” appears in cell `I20`.
  type: HowTo
tags:
- Python
- Excel automation
- Aspose.Cells
- Date formatting
title: How to create Excel workbook in Python and format dates
url: /hi/python/formatting/how-to-create-excel-workbook-in-python-and-format-dates/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Python में Excel वर्कबुक बनाना और तिथियों को फ़ॉर्मेट करना

यदि आपको **Python में Excel वर्कबुक बनानी** है और तिथियों के आधार पर दृश्य संकेत लागू करने हैं, तो यह गाइड आपको सटीक कदम दिखाता है। आप देखेंगे कि Excel कोशिकाओं में तिथियां कैसे डालें, उन कोशिकाओं को `mm/dd/yyyy` फ़ॉर्मेट में कैसे फ़ॉर्मेट करें, तिथि के आधार पर कोशिकाओं का रंग कैसे बदलें, और अंत में **वर्कबुक को XLSX के रूप में सहेजें**।

स्प्रेडशीट में तिथियों के साथ काम करना रिपोर्टिंग, डैशबोर्ड और डेटा वैलिडेशन के लिए एक सामान्य आवश्यकता है। इस ट्यूटोरियल के अंत तक आपके पास एक तैयार‑से‑चलाने‑योग्य स्क्रिप्ट होगी जो एक वर्कबुक उत्पन्न करती है जहाँ कल की तिथियां गुलाबी रंग में हाइलाइट की गई हैं, जिससे रुझान तुरंत दिखाई देते हैं।

## आवश्यकताएँ

* Python 3.8+ स्थापित हो  
* `aspose-cells` Python पैकेज (उदाहरण में उपयोग किया गया व्यावसायिक लाइब्रेरी)  
* Python फ़ंक्शन्स और ऑब्जेक्ट‑ओरिएंटेड कोड की बुनियादी परिचितता  

```bash
pip install aspose-cells
```

> **Note:** Aspose.Cells एक मुफ्त मूल्यांकन मोड प्रदान करता है जो परीक्षण उद्देश्यों के लिए लाइसेंस के बिना काम करता है।

## चरण 1: प्रोजेक्ट संरचना सेट अप करें

ट्यूटोरियल के लिए एक नया फ़ोल्डर बनाएं, उदाहरण के लिए `excel_date_demo`। इस फ़ोल्डर के अंदर `main.py` नाम की फ़ाइल जोड़ें। स्क्रिप्ट को अलग रखने से इसे चलाना और पुन: उपयोग करना आसान हो जाता है।

```text
excel_date_demo/
├── main.py
└── README.md   # optional documentation
```

## चरण 2: Python में Excel वर्कबुक बनाएं

पहला कार्यात्मक कदम Aspose.Cells का उपयोग करके **Python में Excel वर्कबुक बनाना** है। एक `Workbook` ऑब्जेक्ट पूरी फ़ाइल का प्रतिनिधित्व करता है, और पहला वर्कशीट डेटा एंट्री के लिए तैयार है।

```python
# main.py
from aspose.cells import Workbook, FormatConditionType, BackgroundType, TimePeriodType, SaveFormat
from aspose.pydrawing import Color
from datetime import datetime

# Create a new workbook and get the first worksheet
workbook = Workbook()
worksheet = workbook.worksheets[0]
```

इस तरह वर्कबुक बनाकर आपको शीट्स, सेल्स और फ़ॉर्मेटिंग पर पूर्ण नियंत्रण मिलता है बिना Excel को लॉन्च किए।

## चरण 3: Excel कोशिकाओं में तिथियां डालें

अब, **Excel कोशिकाओं में तिथियां डालें**। उदाहरण दो नमूना तिथियां—30 जुलाई 2008 और 3 अगस्त 2008—को `I19` और `K20` कोशिकाओं में लिखता है। आप अपनी आवश्यकता के अनुसार डिक्शनरी में कोई भी तिथि जोड़ सकते हैं।

```python
# Insert sample dates and apply a standard date number format (mm/dd/yyyy)
sample_dates = {
    "I19": datetime(2008, 7, 30),
    "K20": datetime(2008, 8, 3)
}

for address, date_value in sample_dates.items():
    cell = worksheet.cells[address]
    cell.put_value(date_value)          # place the datetime object
    style = cell.get_style()
    style.number = 30                    # 30 = "mm/dd/yyyy"
    cell.set_style(style)                # apply the mm/dd/yyyy format
```

`style.number = 30` पंक्ति **mm/dd/yyyy के साथ कोशिकाओं को फ़ॉर्मेट करने** की आवश्यकता को लागू करती है, जिससे Excel तिथि को बिल्कुल इच्छित रूप में दिखाता है।

## चरण 4: तिथि के आधार पर कोशिकाओं का रंग बदलने के लिए कंडीशनल फ़ॉर्मेट परिभाषित करें

अब हम **तिथि के आधार पर कोशिकाओं का रंग बदलने** की आवश्यकता को संबोधित करेंगे। Aspose.Cells कंडीशनल फ़ॉर्मेटिंग प्रकारों को सपोर्ट करता है, जिसमें `TIME_PERIOD` भी शामिल है। हम किसी भी ऐसी कोशिका को हाइलाइट करेंगे जिसमें तिथि “Yesterday” से मेल खाती हो।

```python
# Add a Time‑Period conditional format (Yesterday) to the range I19:K20
cond_range = worksheet.conditional_formattings.add_range("I19:K20")
cond_index = cond_range.add_condition(FormatConditionType.TIME_PERIOD)
condition = cond_range[cond_index]

# Define the visual style applied when the condition matches
condition.style.background_color = Color.pink
condition.style.pattern = BackgroundType.SOLID
condition.time_period = TimePeriodType.YESTERDAY
```

`condition.time_period = TimePeriodType.YESTERDAY` पंक्ति Excel को बताती है कि रेंज में प्रत्येक कोशिका का मूल्यांकन करे और जब तिथि कल की तिथि के बराबर हो तो गुलाबी पृष्ठभूमि लागू करे।

### स्पष्टता के लिए वैकल्पिक लेबल

लेबल जोड़ने से पाठकों को समझने में मदद मिलती है कि किसी कोशिका का रंग क्यों बदल गया है।

```python
# Optional: add a label indicating the condition
worksheet.cells["I20"].put_value("Yesterday")
```

## चरण 5: कॉलम को ऑटो‑फ़िट करें ताकि फ़ॉर्मेटेड कोशिकाएं पूरी तरह दिखें

यदि कॉलम की चौड़ाई बहुत संकरी हो तो Excel कोशिका की सामग्री को ट्रंकेट कर सकता है। ऑटो‑फ़िटिंग सुनिश्चित करती है कि तिथियां और गुलाबी पृष्ठभूमि पूरी तरह दिखाई दें।

```python
# Auto‑fit column L (index 12) to show the formatted cells
worksheet.auto_fit_column(12)
```

## चरण 6: वर्कबुक को XLSX के रूप में सहेजें

अंत में, हम **वर्कबुक को XLSX के रूप में सहेजते** हैं। ऐसी डायरेक्टरी चुनें जहाँ आपके पास लिखने की अनुमति हो; स्क्रिप्ट सहेजने के बाद पूर्ण पथ प्रिंट करती है।

```python
# Save the workbook
output_path = "TimePeriodExample.xlsx"   # adjust path as needed
workbook.save(output_path, SaveFormat.XLSX)

print(f"Workbook saved to: {output_path}")
```

`main.py` चलाने से उसी फ़ोल्डर में `TimePeriodExample.xlsx` बनता है। Excel में फ़ाइल खोलने पर दो तिथियां दिखती हैं, दोनों `mm/dd/yyyy` के रूप में फ़ॉर्मेटेड हैं। यदि कोई भी तिथि कल की है, तो कोशिका की पृष्ठभूमि गुलाबी दिखाई देती है।

## चरण 7: परिणाम की पुष्टि करें

सभी चीज़ें सही काम कर रही हैं यह पुष्टि करने के लिए:

1. `TimePeriodExample.xlsx` को Microsoft Excel या LibreOffice Calc में खोलें।  
2. जाँचें कि कोशिकाएं `I19` और `K20` `mm/dd/yyyy` फ़ॉर्मेट में तिथियां दिखा रही हैं।  
3. यदि तिथियों में से कोई एक कल की तिथि के बराबर है, तो कोशिका की पृष्ठभूमि गुलाबी होनी चाहिए।  
4. लेबल “Yesterday” कोशिका `I20` में दिखाई देता है।

यदि रंग नहीं दिखते हैं, तो सुनिश्चित करें कि कंडीशनल फ़ॉर्मेटिंग रेंज (`I19:K20`) लक्ष्य कोशिकाओं को कवर करती है और `TimePeriodType.YESTERDAY` कॉन्स्टेंट सही ढंग से सेट है।

## सामान्य विविधताएँ और किनारे के मामले

| Situation | Adjustment |
|-----------|------------|
| **विभिन्न तिथि रेंज** | `add_range("I19:K20")` में रेंज स्ट्रिंग को अपने डेटा के अनुसार बदलें। |
| **अन्य समय अवधि** | `TimePeriodType.YESTERDAY` को `TODAY`, `LAST_WEEK`, `NEXT_MONTH` आदि से बदलें। |
| **एकाधिक रंग** | विभिन्न `background_color` मानों के साथ समान `cond_range` में अतिरिक्त शर्तें जोड़ें। |
| **बड़े डेटा सेट** | पंक्तियों के माध्यम से प्रोग्रामेटिकली लूप करें और पूरे कॉलम (जैसे, `"A2:A1000"`) पर कंडीशनल फ़ॉर्मेटिंग लागू करें। |
| **Aspose लाइसेंस नहीं** | मूल्यांकन मोड काम करता है, लेकिन सहेजी गई फ़ाइल में वॉटरमार्क दिखाई देगा। उत्पादन उपयोग के लिए लाइसेंस प्राप्त करें। |

## प्रो टिप: फ़ॉर्मेटिंग लॉजिक को पुन: उपयोग करें

यदि आपको कई वर्कशीट्स में समान **तिथि के आधार पर कोशिकाओं का रंग बदलने** नियम लागू करना है, तो इस लॉजिक को एक फ़ंक्शन में संलग्न करें:

```python
def apply_yesterday_highlight(worksheet, address_range):
    cond_range = worksheet.conditional_formattings.add_range(address_range)
    cond_index = cond_range.add_condition(FormatConditionType.TIME_PERIOD)
    condition = cond_range[cond_index]
    condition.style.background_color = Color.pink
    condition.style.pattern = BackgroundType.SOLID
    condition.time_period = TimePeriodType.YESTERDAY
```

जहाँ भी आपको यह नियम चाहिए, `apply_yesterday_highlight(worksheet, "I19:K20")` को कॉल करें।

## निष्कर्ष

अब आप जानते हैं कि Aspose.Cells का उपयोग करके **Python में Excel वर्कबुक बनाना**, **Excel कोशिकाओं में तिथियां डालना**, **mm/dd/yyyy के साथ कोशिकाओं को फ़ॉर्मेट करना**, **तिथि के आधार पर कोशिकाओं का रंग बदलना**, और **वर्कबुक को XLSX के रूप में सहेजना** कैसे किया जाता है। पूर्ण स्क्रिप्ट बाहरी Excel इंस्टॉलेशन के बिना चलती है और एक पेशेवर‑दिखावट वाली फ़ाइल उत्पन्न करती है जो रिपोर्टिंग या आगे के ऑटोमेशन के लिए तैयार है।

अगला, संबंधित विषयों का अन्वेषण करें जैसे:

* कंडीशनल फ़ॉर्मेटिंग पर प्रतिक्रिया देने वाले चार्ट जोड़ना  
* `SaveFormat.PDF` के साथ वर्कबुक को PDF में निर्यात करना  
* बुनियादी स्टाइलिंग के लिए `openpyxl` जैसे ओपन‑सोर्स विकल्पों का उपयोग करना  

विभिन्न तिथि रेंज, रंग, और कंडीशनल नियमों के साथ प्रयोग करें ताकि आपके विशिष्ट उपयोग केस में फिट हो सके। कोडिंग का आनंद लें!

## अब आपको क्या सीखना चाहिए?

निम्नलिखित ट्यूटोरियल्स उन निकट संबंधित विषयों को कवर करते हैं जो इस गाइड में प्रदर्शित तकनीकों पर आधारित हैं। प्रत्येक संसाधन में पूर्ण कार्यशील कोड उदाहरण और चरण‑दर‑चरण व्याख्याएँ शामिल हैं जो आपको अतिरिक्त API फीचर्स में महारत हासिल करने और अपने प्रोजेक्ट्स में वैकल्पिक इम्प्लीमेंटेशन अप्रोच को एक्सप्लोर करने में मदद करती हैं।

- [Aspose.Cells के साथ Python में Excel वर्कबुक बनाएं](/cells/english/python/workbook-operations/create-excel-workbook-python-with-aspose-cells/)
- [Aspose.Cells के साथ Python में Excel वर्कबुक बनाना – चरण‑दर‑चरण गाइड](/cells/english/python/workbook-operations/create-excel-workbook-python-step-by-step-guide-with-aspose/)
- [Aspose.Cells के साथ Python में Excel वर्कबुक बनाना – पूर्ण गाइड](/cells/english/python/formatting/create-excel-workbook-python-full-guide-with-aspose-cells/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}