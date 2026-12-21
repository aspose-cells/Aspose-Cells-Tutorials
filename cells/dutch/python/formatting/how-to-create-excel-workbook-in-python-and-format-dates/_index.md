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
language: nl
lastmod: 2026-12-20
og_description: Maak een Excel-werkmap met Python, voeg datums toe, pas het formaat
  mm/dd/jjjj toe, kleur cellen op basis van datum en sla op als XLSX – volledige stapsgewijze
  handleiding.
og_image_alt: Screenshot of an Excel sheet where rows are colored pink for dates that
  fall on yesterday
og_title: Maak een Excel-werkboek in Python – voeg datums toe, formatteer en kleur
  cellen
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
title: Hoe maak je een Excel-werkmap in Python en formatteer je datums
url: /nl/python/formatting/how-to-create-excel-workbook-in-python-and-format-dates/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Hoe een Excel-werkmap te maken in Python en datums te formatteren

Als je een **Excel-werkmap in Python** moet maken en visuele aanwijzingen op basis van datums wilt toepassen, laat deze gids je de exacte stappen zien. Je ziet hoe je datums in Excel-cellen invoegt, die cellen formatteert met `mm/dd/yyyy`, cellen kleurt op basis van datum, en uiteindelijk **de werkmap opslaat als XLSX**.

Werken met datums in spreadsheets is een veelvoorkomende eis voor rapportage, dashboards en gegevensvalidatie. Aan het einde van deze tutorial heb je een kant‑klaar script dat een werkmap produceert waarin de datums van gisteren in roze worden gemarkeerd, waardoor trends direct zichtbaar zijn.

## Vereisten

* Python 3.8+ geïnstalleerd  
* `aspose-cells` Python‑pakket (de commerciële bibliotheek die in het voorbeeld wordt gebruikt)  
* Basiskennis van Python‑functies en object‑georiënteerde code  

Je kunt het Aspose.Cells‑pakket installeren met pip:

```bash
pip install aspose-cells
```

> **Opmerking:** Aspose.Cells biedt een gratis evaluatiemodus die zonder licentie werkt voor testdoeleinden.

## Stap 1: Projectstructuur opzetten

Maak een nieuwe map voor de tutorial, bijvoorbeeld `excel_date_demo`. Voeg in die map een bestand toe met de naam `main.py`. Het script geïsoleerd houden maakt het eenvoudig om uit te voeren en opnieuw te gebruiken.

```text
excel_date_demo/
├── main.py
└── README.md   # optional documentation
```

## Stap 2: Excel-werkmap maken in Python

De eerste concrete stap is om **een Excel-werkmap in Python** te **maken** met Aspose.Cells. Een `Workbook`‑object vertegenwoordigt het volledige bestand, en het eerste werkblad is klaar voor gegevensinvoer.

```python
# main.py
from aspose.cells import Workbook, FormatConditionType, BackgroundType, TimePeriodType, SaveFormat
from aspose.pydrawing import Color
from datetime import datetime

# Create a new workbook and get the first worksheet
workbook = Workbook()
worksheet = workbook.worksheets[0]
```

Het op deze manier maken van de werkmap geeft je volledige controle over bladen, cellen en opmaak zonder Excel zelf te starten.

## Stap 3: Datums invoegen in Excel-cellen

Vervolgens **datums invoegen in Excel-cellen**. Het voorbeeld schrijft twee voorbeelddatums — 30 juli 2008 en 3 augustus 2008 — in de cellen `I19` en `K20`. Je kunt de dictionary uitbreiden met elke datum die je nodig hebt.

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

De regel `style.number = 30` implementeert de **formatteer cellen met mm/dd/yyyy**‑vereiste, waardoor Excel de datum precies weergeeft zoals gewenst.

## Stap 4: Een voorwaardelijke opmaak definiëren om cellen te kleuren op basis van datum

Nu behandelen we de **kleur cellen op basis van datum**‑vereiste. Aspose.Cells ondersteunt voorwaardelijke opmaaktypen, waaronder `TIME_PERIOD`. We zullen elke cel markeren die een datum bevat die overeenkomt met “Yesterday”.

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

De regel `condition.time_period = TimePeriodType.YESTERDAY` vertelt Excel elke cel in het bereik te evalueren en de roze achtergrond toe te passen wanneer de datum gelijk is aan de datum van gisteren.

### Optioneel label voor duidelijkheid

Een label toevoegen helpt lezers te begrijpen waarom een cel gekleurd is.

```python
# Optional: add a label indicating the condition
worksheet.cells["I20"].put_value("Yesterday")
```

## Stap 5: Kolommen automatisch aanpassen zodat de opgemaakte cellen volledig zichtbaar zijn

Excel kan de inhoud van cellen afkappen als de kolombreedtes te smal zijn. Automatisch aanpassen zorgt ervoor dat de datums en de roze achtergrond volledig zichtbaar zijn.

```python
# Auto‑fit column L (index 12) to show the formatted cells
worksheet.auto_fit_column(12)
```

## Stap 6: Werkmap opslaan als XLSX

Tot slot **slaan we de werkmap op als XLSX**. Kies een map waarin je schrijfrechten hebt; het script drukt het volledige pad af zodra het is opgeslagen.

```python
# Save the workbook
output_path = "TimePeriodExample.xlsx"   # adjust path as needed
workbook.save(output_path, SaveFormat.XLSX)

print(f"Workbook saved to: {output_path}")
```

Het uitvoeren van `main.py` maakt `TimePeriodExample.xlsx` aan in dezelfde map. Het openen van het bestand in Excel toont de twee datums, beide geformatteerd als `mm/dd/yyyy`. Als een van de datums gisteren is, verschijnt de celachtergrond roze.

## Stap 7: Het resultaat verifiëren

Om te bevestigen dat alles werkt:

1. Open `TimePeriodExample.xlsx` in Microsoft Excel of LibreOffice Calc.  
2. Controleer of de cellen `I19` en `K20` datums weergeven in het `mm/dd/yyyy`‑formaat.  
3. Als een van de datums gelijk is aan de datum van gisteren, moet de celachtergrond roze zijn.  
4. Het label “Yesterday” verschijnt in cel `I20`.

Als de kleuren niet verschijnen, zorg er dan voor dat het bereik voor voorwaardelijke opmaak (`I19:K20`) de doelcellen omvat en dat de constante `TimePeriodType.YESTERDAY` correct is ingesteld.

## Veelvoorkomende variaties en randgevallen

| Situatie | Aanpassing |
|-----------|------------|
| **Ander datumbereik** | Wijzig de bereik‑string in `add_range("I19:K20")` zodat deze overeenkomt met jouw gegevens. |
| **Andere tijdsperioden** | Vervang `TimePeriodType.YESTERDAY` door `TODAY`, `LAST_WEEK`, `NEXT_MONTH`, enz. |
| **Meerdere kleuren** | Voeg extra voorwaarden toe aan dezelfde `cond_range` met verschillende `background_color`‑waarden. |
| **Grote datasets** | Loop programmatisch door rijen en pas voorwaardelijke opmaak toe op de volledige kolom (bijv. `"A2:A1000"`). |
| **Geen Aspose‑licentie** | De evaluatiemodus werkt, maar er verschijnt een watermerk in het opgeslagen bestand. Schaf een licentie aan voor productiegebruik. |

## Pro‑tip: de opmaaklogica hergebruiken

Als je dezelfde **kleur cellen op basis van datum**‑regel wilt toepassen op meerdere werkbladen, verpak dan de logica in een functie:

```python
def apply_yesterday_highlight(worksheet, address_range):
    cond_range = worksheet.conditional_formattings.add_range(address_range)
    cond_index = cond_range.add_condition(FormatConditionType.TIME_PERIOD)
    condition = cond_range[cond_index]
    condition.style.background_color = Color.pink
    condition.style.pattern = BackgroundType.SOLID
    condition.time_period = TimePeriodType.YESTERDAY
```

Roep `apply_yesterday_highlight(worksheet, "I19:K20")` aan waar je de regel nodig hebt.

## Conclusie

Je weet nu hoe je **een Excel-werkmap in Python** kunt **maken**, **datums in Excel-cellen** kunt **invoegen**, **cellen kunt formatteren met mm/dd/yyyy**, **cellen kunt kleuren op basis van datum**, en **de werkmap kunt opslaan als XLSX** met Aspose.Cells. Het volledige script draait zonder externe Excel‑installaties en produceert een professioneel ogend bestand dat klaar is voor rapportage of verdere automatisering.

Vervolgens kun je gerelateerde onderwerpen verkennen, zoals:

* Grafieken toevoegen die reageren op voorwaardelijke opmaak  
* De werkmap exporteren naar PDF met `SaveFormat.PDF`  
* Open‑source alternatieven gebruiken zoals `openpyxl` voor basisopmaak  

Experimenteer met verschillende datumbereiken, kleuren en voorwaardelijke regels om aan jouw specifieke gebruikssituatie te voldoen. Veel programmeerplezier!

## Wat moet je hierna leren?

De volgende tutorials behandelen nauw verwante onderwerpen die voortbouwen op de technieken die in deze gids worden getoond. Elke bron bevat volledige werkende code‑voorbeelden met stap‑voor‑stap‑uitleg om je te helpen extra API‑functies onder de knie te krijgen en alternatieve implementatie‑benaderingen in je eigen projecten te verkennen.

- [Create Excel Workbook Python with Aspose.Cells](/cells/english/python/workbook-operations/create-excel-workbook-python-with-aspose-cells/)
- [Create Excel Workbook Python – Step‑by‑Step Guide with Aspose.Cells](/cells/english/python/workbook-operations/create-excel-workbook-python-step-by-step-guide-with-aspose/)
- [Create Excel Workbook Python – Full Guide with Aspose.Cells](/cells/english/python/formatting/create-excel-workbook-python-full-guide-with-aspose-cells/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}