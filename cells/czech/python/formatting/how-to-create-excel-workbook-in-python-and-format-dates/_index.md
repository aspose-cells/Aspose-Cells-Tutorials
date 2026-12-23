---
category: general
date: 2026-12-20
description: Naučte se, jak v Pythonu vytvořit sešit Excel, vložit data, formátovat
  buňky ve formátu mm/dd/yyyy, barvit buňky podle data a uložit sešit jako XLSX.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create excel workbook python
- color cells based on date
- save workbook as xlsx
- insert dates into excel cells
- format cells with mm/dd/yyyy
language: cs
lastmod: 2026-12-20
og_description: Vytvořte Excel sešit pomocí Pythonu, vložte data, použijte formát
  mm/dd/yyyy, obarvěte buňky podle data a uložte jako XLSX – kompletní návod krok
  po kroku.
og_image_alt: Screenshot of an Excel sheet where rows are colored pink for dates that
  fall on yesterday
og_title: Vytvořte sešit Excel v Pythonu – přidejte datumy, formátujte a barvěte buňky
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
title: Jak vytvořit sešit Excel v Pythonu a formátovat data
url: /cs/python/formatting/how-to-create-excel-workbook-in-python-and-format-dates/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Jak vytvořit Excel sešit v Pythonu a formátovat data

Pokud potřebujete **create Excel workbook Python** a aplikovat vizuální nápovědy založené na datech, tento průvodce vám ukáže přesné kroky. Uvidíte, jak vložit data do buněk Excelu, formátovat tyto buňky pomocí `mm/dd/yyyy`, obarvit buňky podle data a nakonec **save workbook as XLSX**.

Práce s daty v tabulkách je běžnou požadavkem pro reportování, dashboardy a validaci dat. Na konci tohoto tutoriálu budete mít připravený skript, který vytvoří sešit, kde jsou včerejší data zvýrazněna růžově, což okamžitě zviditelní trendy.

## Požadavky

* Python 3.8+ nainstalován  
* `aspose-cells` Python balíček (komerční knihovna použitá v příkladu)  
* Základní znalost Python funkcí a objektově orientovaného kódu  

Můžete nainstalovat balíček Aspose.Cells pomocí pip:

```bash
pip install aspose-cells
```

> **Poznámka:** Aspose.Cells nabízí bezplatný evaluační režim, který funguje bez licence pro testovací účely.

## Krok 1: Nastavení struktury projektu

Vytvořte novou složku pro tutoriál, např. `excel_date_demo`.  
Uvnitř této složky přidejte soubor pojmenovaný `main.py`.  
Udržení skriptu izolovaného usnadňuje jeho spuštění a opětovné použití.

```text
excel_date_demo/
├── main.py
└── README.md   # optional documentation
```

## Krok 2: Vytvořit Excel sešit v Pythonu

Prvním konkrétním krokem je **create Excel workbook Python** pomocí Aspose.Cells.  
`Workbook` objekt představuje celý soubor a první list je připraven pro zadávání dat.

```python
# main.py
from aspose.cells import Workbook, FormatConditionType, BackgroundType, TimePeriodType, SaveFormat
from aspose.pydrawing import Color
from datetime import datetime

# Create a new workbook and get the first worksheet
workbook = Workbook()
worksheet = workbook.worksheets[0]
```

Vytvoření sešitu tímto způsobem vám dává plnou kontrolu nad listy, buňkami a formátováním, aniž byste spouštěli samotný Excel.

## Krok 3: Vložit data do buněk Excelu

Dále, **insert dates into Excel cells**.  
Příklad zapíše dva ukázková data—30. července 2008 a 3. srpna 2008—do buněk `I19` a `K20`.  
Můžete rozšířit slovník o libovolná data, která potřebujete.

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

Řádek `style.number = 30` implementuje požadavek **format cells with mm/dd/yyyy**, čímž zajistí, že Excel zobrazí datum přesně tak, jak je požadováno.

## Krok 4: Definovat podmíněné formátování pro obarvení buněk podle data

Nyní řešíme požadavek **color cells based on date**.  
Aspose.Cells podporuje typy podmíněného formátování, včetně `TIME_PERIOD`.  
Zvýrazníme každou buňku, která obsahuje datum odpovídající „Yesterday“.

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

Řádek `condition.time_period = TimePeriodType.YESTERDAY` říká Excelu, aby vyhodnotil každou buňku v rozsahu a aplikoval růžové pozadí, když datum odpovídá včerejšímu datu.

### Volitelný popisek pro přehlednost

Přidání popisku pomáhá čtenářům pochopit, proč je buňka obarvena.

```python
# Optional: add a label indicating the condition
worksheet.cells["I20"].put_value("Yesterday")
```

## Krok 5: Automaticky přizpůsobit sloupce, aby byly formátované buňky plně viditelné

Excel může oříznout obsah buněk, pokud jsou šířky sloupců příliš úzké.  
Automatické přizpůsobení zajistí, že data a růžové pozadí jsou plně viditelné.

```python
# Auto‑fit column L (index 12) to show the formatted cells
worksheet.auto_fit_column(12)
```

## Krok 6: Uložit sešit jako XLSX

Nakonec **save workbook as XLSX**.  
Vyberte adresář, do kterého máte právo zápisu; skript po uložení vypíše úplnou cestu.

```python
# Save the workbook
output_path = "TimePeriodExample.xlsx"   # adjust path as needed
workbook.save(output_path, SaveFormat.XLSX)

print(f"Workbook saved to: {output_path}")
```

Spuštěním `main.py` se vytvoří `TimePeriodExample.xlsx` ve stejné složce.  
Otevřením souboru v Excelu se zobrazí obě data, obě formátovaná jako `mm/dd/yyyy`.  
Pokud je některé z dat včerejší, pozadí buňky se zobrazí růžově.

## Krok 7: Ověřit výsledek

Pro potvrzení, že vše funguje:

1. Otevřete `TimePeriodExample.xlsx` v Microsoft Excel nebo LibreOffice Calc.  
2. Zkontrolujte, že buňky `I19` a `K20` zobrazují data ve formátu `mm/dd/yyyy`.  
3. Pokud jedno z dat odpovídá včerejšímu datu, pozadí buňky by mělo být růžové.  
4. Popisek „Yesterday“ se objeví v buňce `I20`.

Pokud se barvy neobjeví, ujistěte se, že rozsah podmíněného formátování (`I19:K20`) zahrnuje cílové buňky a že konstanta `TimePeriodType.YESTERDAY` je nastavená správně.

## Běžné varianty a okrajové případy

| Situace | Úprava |
|-----------|------------|
| **Různý rozsah dat** | Změňte řetězec rozsahu v `add_range("I19:K20")`, aby odpovídal vašim datům. |
| **Jiné časové období** | Nahraďte `TimePeriodType.YESTERDAY` za `TODAY`, `LAST_WEEK`, `NEXT_MONTH` atd. |
| **Více barev** | Přidejte další podmínky do stejného `cond_range` s různými hodnotami `background_color`. |
| **Velké datové sady** | Procházejte řádky programově a aplikujte podmíněné formátování na celý sloupec (např. `"A2:A1000"`). |
| **Bez licence Aspose** | Evaluační režim funguje, ale v uloženém souboru se objeví vodoznak. Získejte licenci pro produkční použití. |

## Pro tip: znovupoužít logiku formátování

Pokud potřebujete použít stejný pravidlo **color cells based on date** napříč mnoha listy, zabalte logiku do funkce:

```python
def apply_yesterday_highlight(worksheet, address_range):
    cond_range = worksheet.conditional_formattings.add_range(address_range)
    cond_index = cond_range.add_condition(FormatConditionType.TIME_PERIOD)
    condition = cond_range[cond_index]
    condition.style.background_color = Color.pink
    condition.style.pattern = BackgroundType.SOLID
    condition.time_period = TimePeriodType.YESTERDAY
```

Zavolejte `apply_yesterday_highlight(worksheet, "I19:K20")` kdekoliv potřebujete pravidlo.

## Závěr

Nyní víte, jak **create Excel workbook Python**, **insert dates into Excel cells**, **format cells with mm/dd/yyyy**, **color cells based on date**, a také **save workbook as XLSX** pomocí Aspose.Cells.  
Kompletní skript běží bez externích instalací Excelu a vytváří profesionálně vypadající soubor připravený pro reportování nebo další automatizaci.

Dále prozkoumejte související témata, jako jsou:

* Přidání grafů, které reagují na podmíněné formátování  
* Export sešitu do PDF pomocí `SaveFormat.PDF`  
* Použití open‑source alternativ jako `openpyxl` pro základní stylování  

Experimentujte s různými rozsahy dat, barvami a podmíněnými pravidly, aby vyhovovaly vašemu konkrétnímu případu. Šťastné programování!

## Co byste se měli naučit dál?

Následující tutoriály pokrývají úzce související témata, která staví na technikách předvedených v tomto průvodci. Každý zdroj obsahuje kompletní funkční ukázky kódu s podrobnými vysvětleními, které vám pomohou zvládnout další funkce API a prozkoumat alternativní přístupy k implementaci ve vašich projektech.

- [Vytvořit Excel sešit Python s Aspose.Cells](/cells/english/python/workbook-operations/create-excel-workbook-python-with-aspose-cells/)
- [Vytvořit Excel sešit Python – krok za krokem s Aspose.Cells](/cells/english/python/workbook-operations/create-excel-workbook-python-step-by-step-guide-with-aspose/)
- [Vytvořit Excel sešit Python – kompletní průvodce s Aspose.Cells](/cells/english/python/formatting/create-excel-workbook-python-full-guide-with-aspose-cells/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}