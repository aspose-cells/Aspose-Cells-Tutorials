---
category: general
date: 2026-12-20
description: Learn how to create Excel workbook Python, insert dates, format cells
  with mm/dd/yyyy, color cells based on date, and save workbook as XLSX.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create excel workbook python
- color cells based on date
- save workbook as xlsx
- insert dates into excel cells
- format cells with mm/dd/yyyy
language: sv
lastmod: 2026-12-20
og_description: Skapa Excel‑arbetsbok med Python, infoga datum, tillämpa formatet
  mm/dd/yyyy, färga celler baserat på datum och spara som XLSX – komplett steg‑för‑steg‑guide.
og_image_alt: Screenshot of an Excel sheet where rows are colored pink for dates that
  fall on yesterday
og_title: Skapa Excel-arbetsbok i Python – lägg till datum, formatera och färga celler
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
title: Hur man skapar en Excel-arbetsbok i Python och formaterar datum
url: /sv/python/formatting/how-to-create-excel-workbook-in-python-and-format-dates/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Hur man skapar Excel‑arbetsbok i Python och formaterar datum

Om du behöver **create Excel workbook Python** och applicera visuella ledtrådar baserat på datum, visar den här guiden de exakta stegen. Du får se hur du sätter in datum i Excel‑celler, formaterar dessa celler med `mm/dd/yyyy`, färgar celler baserat på datum och slutligen **save workbook as XLSX**.

Att arbeta med datum i kalkylblad är ett vanligt krav för rapportering, instrumentpaneler och datavalidering. I slutet av den här tutorialen har du ett färdigt skript som producerar en arbetsbok där gårdagens datum markeras i rosa, vilket gör trender omedelbart synliga.

## Förutsättningar

Innan du börjar, se till att du har:

* Python 3.8+ installerat  
* `aspose-cells` Python‑paket (det kommersiella biblioteket som används i exemplet)  
* Grundläggande kunskap om Python‑funktioner och objekt‑orienterad kod  

Du kan installera Aspose.Cells‑paketet med pip:

```bash
pip install aspose-cells
```

> **Note:** Aspose.Cells erbjuder ett gratis utvärderingsläge som fungerar utan licens för teständamål.

## Steg 1: Ställ in projektstrukturen

Skapa en ny mapp för tutorialen, t.ex. `excel_date_demo`. Lägg i den mappen en fil med namnet `main.py`. Att hålla skriptet isolerat gör det enkelt att köra och återanvända.

```text
excel_date_demo/
├── main.py
└── README.md   # optional documentation
```

## Steg 2: Skapa Excel‑arbetsbok i Python

Det första konkreta steget är att **create Excel workbook Python** med Aspose.Cells. Ett `Workbook`‑objekt representerar hela filen, och det första kalkylbladet är redo för datainmatning.

```python
# main.py
from aspose.cells import Workbook, FormatConditionType, BackgroundType, TimePeriodType, SaveFormat
from aspose.pydrawing import Color
from datetime import datetime

# Create a new workbook and get the first worksheet
workbook = Workbook()
worksheet = workbook.worksheets[0]
```

Att skapa arbetsboken på detta sätt ger dig full kontroll över blad, celler och formatering utan att starta Excel.

## Steg 3: Sätt in datum i Excel‑celler

Nästa steg är att **insert dates into Excel cells**. Exemplet skriver två exempeldatum—30 juli 2008 och 3 augusti 2008—i cellerna `I19` och `K20`. Du kan utöka ordboken med vilket datum du än behöver.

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

Raden `style.number = 30` implementerar kravet **format cells with mm/dd/yyyy**, så att Excel visar datumet exakt som önskat.

## Steg 4: Definiera ett villkorligt format för att färga celler baserat på datum

Nu adresserar vi kravet **color cells based on date**. Aspose.Cells stöder villkorliga formateringstyper, inklusive `TIME_PERIOD`. Vi kommer att markera varje cell som innehåller ett datum som matchar “Yesterday”.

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

Raden `condition.time_period = TimePeriodType.YESTERDAY` talar om för Excel att utvärdera varje cell i intervallet och applicera rosa bakgrund när datumet är gårdagens datum.

### Valfri etikett för tydlighet

Att lägga till en etikett hjälper läsarna att förstå varför en cell är färgad.

```python
# Optional: add a label indicating the condition
worksheet.cells["I20"].put_value("Yesterday")
```

## Steg 5: Auto‑justera kolumner så de formaterade cellerna är fullt synliga

Excel kan trunkera cellinnehåll om kolumnbredderna är för smala. Auto‑justering säkerställer att datum och rosa bakgrund visas helt.

```python
# Auto‑fit column L (index 12) to show the formatted cells
worksheet.auto_fit_column(12)
```

## Steg 6: Spara arbetsbok som XLSX

Till sist **save workbook as XLSX**. Välj en katalog där du har skrivbehörighet; skriptet skriver ut hela sökvägen när filen har sparats.

```python
# Save the workbook
output_path = "TimePeriodExample.xlsx"   # adjust path as needed
workbook.save(output_path, SaveFormat.XLSX)

print(f"Workbook saved to: {output_path}")
```

När du kör `main.py` skapas `TimePeriodExample.xlsx` i samma mapp. När du öppnar filen i Excel visas de två datumen, båda formaterade som `mm/dd/yyyy`. Om något av datumen råkar vara gårdagen blir cellbakgrunden rosa.

## Steg 7: Verifiera resultatet

För att bekräfta att allt fungerade:

1. Öppna `TimePeriodExample.xlsx` i Microsoft Excel eller LibreOffice Calc.  
2. Kontrollera att cellerna `I19` och `K20` visar datum i formatet `mm/dd/yyyy`.  
3. Om ett av datumen är gårdagens datum, bör cellbakgrunden vara rosa.  
4. Etiketten “Yesterday” visas i cell `I20`.

Om färgerna inte visas, kontrollera att det villkorliga formateringsintervallet (`I19:K20`) täcker målcellena och att konstanten `TimePeriodType.YESTERDAY` är korrekt inställd.

## Vanliga variationer och kantfall

| Situation | Anpassning |
|-----------|------------|
| **Annat datumintervall** | Ändra intervalldelen i `add_range("I19:K20")` så att den matchar dina data. |
| **Andra tidsperioder** | Byt ut `TimePeriodType.YESTERDAY` mot `TODAY`, `LAST_WEEK`, `NEXT_MONTH` osv. |
| **Flera färger** | Lägg till ytterligare villkor till samma `cond_range` med olika `background_color`‑värden. |
| **Stora dataset** | Loop igenom rader programatiskt och applicera villkorlig formatering på hela kolumnen (t.ex. `"A2:A1000"`). |
| **Ingen Aspose‑licens** | Utvärderingsläget fungerar, men ett vattenmärke visas i den sparade filen. Skaffa en licens för produktionsbruk. |

## Pro‑tips: återanvänd formateringslogiken

Om du behöver tillämpa samma **color cells based on date**‑regel i många kalkylblad, kapsla in logiken i en funktion:

```python
def apply_yesterday_highlight(worksheet, address_range):
    cond_range = worksheet.conditional_formattings.add_range(address_range)
    cond_index = cond_range.add_condition(FormatConditionType.TIME_PERIOD)
    condition = cond_range[cond_index]
    condition.style.background_color = Color.pink
    condition.style.pattern = BackgroundType.SOLID
    condition.time_period = TimePeriodType.YESTERDAY
```

Anropa `apply_yesterday_highlight(worksheet, "I19:K20")` där du än behöver regeln.

## Slutsats

Du vet nu hur du **create Excel workbook Python**, **insert dates into Excel cells**, **format cells with mm/dd/yyyy**, **color cells based on date** och **save workbook as XLSX** med Aspose.Cells. Det kompletta skriptet körs utan externa Excel‑installationer och producerar en professionell fil klar för rapportering eller vidare automatisering.

Nästa steg, utforska relaterade ämnen såsom:

* Lägga till diagram som reagerar på villkorlig formatering  
* Exportera arbetsboken till PDF med `SaveFormat.PDF`  
* Använda öppna källkods‑alternativ som `openpyxl` för grundläggande styling  

Experimentera med olika datumintervall, färger och villkorliga regler för att passa just ditt användningsområde. Lycka till med kodandet!

## Vad bör du lära dig härnäst?

De följande tutorialerna täcker närbesläktade ämnen som bygger vidare på teknikerna som demonstrerats i den här guiden. Varje resurs innehåller kompletta fungerande kodexempel med steg‑för‑steg‑förklaringar för att hjälpa dig bemästra ytterligare API‑funktioner och utforska alternativa implementationsmetoder i dina egna projekt.

- [Create Excel Workbook Python with Aspose.Cells](/cells/english/python/workbook-operations/create-excel-workbook-python-with-aspose-cells/)
- [Create Excel Workbook Python – Step‑by‑Step Guide with Aspose.Cells](/cells/english/python/workbook-operations/create-excel-workbook-python-step-by-step-guide-with-aspose/)
- [Create Excel Workbook Python – Full Guide with Aspose.Cells](/cells/english/python/formatting/create-excel-workbook-python-full-guide-with-aspose-cells/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}