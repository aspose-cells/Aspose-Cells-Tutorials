---
category: general
date: 2026-12-20
description: Tanulja meg, hogyan hozhat létre Excel munkafüzetet Pythonban, szúrjon
  be dátumokat, formázza a cellákat mm/dd/yyyy formátumban, színezze a cellákat dátum
  alapján, és mentse a munkafüzetet XLSX formátumban.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create excel workbook python
- color cells based on date
- save workbook as xlsx
- insert dates into excel cells
- format cells with mm/dd/yyyy
language: hu
lastmod: 2026-12-20
og_description: Create Excel workbook Python, insert dates, apply mm/dd/yyyy format,
  color cells based on date and save as XLSX – complete step‑by‑step guide.
og_image_alt: Screenshot of an Excel sheet where rows are colored pink for dates that
  fall on yesterday
og_title: Excel munkafüzet létrehozása Pythonban – dátumok hozzáadása, formázás és
  cellák színezése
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
title: Hogyan hozzunk létre Excel munkafüzetet Pythonban, és formázzuk a dátumokat
url: /hu/python/formatting/how-to-create-excel-workbook-in-python-and-format-dates/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Hogyan hozzunk létre Excel munkafüzetet Pythonban és formázzuk a dátumokat

Ha **create Excel workbook Python**-ra van szükséged, és vizuális jelzéseket szeretnél alkalmazni a dátumok alapján, ez az útmutató pontos lépéseket mutat. Megmutatjuk, hogyan szúrj be dátumokat az Excel cellákba, formázd ezeket a cellákat `mm/dd/yyyy` formátummal, színezd a cellákat a dátum alapján, és végül **save workbook as XLSX**.

A dátumok kezelése táblázatokban gyakori követelmény a jelentések, műszerfalak és adatellenőrzés számára. A tutorial végére egy kész‑futtatható szkriptet kapsz, amely egy munkafüzetet hoz létre, ahol a tegnapi dátumok rózsaszínre vannak kiemelve, így a trendek azonnal láthatóak.

## Előfeltételek

* Python 3.8+ telepítve  
* `aspose-cells` Python csomag (a példában használt kereskedelmi könyvtár)  
* Alapvető ismeretek a Python függvényekkel és objektum‑orientált kóddal kapcsolatban  

Az Aspose.Cells csomagot pip-pel telepítheted:

```bash
pip install aspose-cells
```

> **Megjegyzés:** Az Aspose.Cells ingyenes értékelő módot kínál, amely licenc nélkül is működik tesztelési célokra.

## 1. lépés: A projekt struktúrájának beállítása

Hozz létre egy új mappát a tutorialhoz, például `excel_date_demo`. Ennek a mappának a belsejében adj hozzá egy `main.py` nevű fájlt. A szkript elkülönítése megkönnyíti a futtatást és az újrahasználatot.

```text
excel_date_demo/
├── main.py
└── README.md   # optional documentation
```

## 2. lépés: Excel munkafüzet létrehozása Pythonban

Az első végrehajtható lépés a **create Excel workbook Python** Aspose.Cells használatával. A `Workbook` objektum a teljes fájlt képviseli, és az első munkalap készen áll az adatok bevitelére.

```python
# main.py
from aspose.cells import Workbook, FormatConditionType, BackgroundType, TimePeriodType, SaveFormat
from aspose.pydrawing import Color
from datetime import datetime

# Create a new workbook and get the first worksheet
workbook = Workbook()
worksheet = workbook.worksheets[0]
```

A munkafüzet ilyen módon történő létrehozása teljes irányítást ad a lapok, cellák és formázás felett anélkül, hogy elindítanád az Excelt.

## 3. lépés: Dátumok beszúrása az Excel cellákba

Ezután **insert dates into Excel cells**. A példa két mintadátumot ír – 2008. július 30‑at és 2008. augusztus 3‑at – a `I19` és `K20` cellákba. A szótárat bővítheted bármilyen szükséges dátummal.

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

A `style.number = 30` sor valósítja meg a **format cells with mm/dd/yyyy** követelményt, biztosítva, hogy az Excel a dátumot pontosan a kívánt módon jelenítse meg.

## 4. lépés: Feltételes formátum meghatározása a cellák dátum alapján történő színezéséhez

Most a **color cells based on date** követelményt kezeljük. Az Aspose.Cells támogatja a feltételes formázási típusokat, többek között a `TIME_PERIOD`-t. Kiemelünk minden olyan cellát, amely „Yesterday” (tegnap) dátummal egyezik.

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

A `condition.time_period = TimePeriodType.YESTERDAY` sor azt mondja az Excelnek, hogy értékelje ki a tartomány minden celláját, és rózsaszín háttérrel jelölje, ha a dátum megegyezik a tegnapi dátummal.

### Opcionális címke a tisztaság kedvéért

Címke hozzáadása segít az olvasóknak megérteni, miért van egy cella színezve.

```python
# Optional: add a label indicating the condition
worksheet.cells["I20"].put_value("Yesterday")
```

## 5. lépés: Oszlopok automatikus méretezése, hogy a formázott cellák teljesen láthatóak legyenek

Az Excel levághatja a cella tartalmát, ha az oszlopszélesség túl szűk. Az automatikus méretezés biztosítja, hogy a dátumok és a rózsaszín háttér teljesen láthatóak legyenek.

```python
# Auto‑fit column L (index 12) to show the formatted cells
worksheet.auto_fit_column(12)
```

## 6. lépés: Munkafüzet mentése XLSX formátumban

Végül **save workbook as XLSX**. Válassz egy olyan könyvtárat, amelybe írási jogosultsággal rendelkezel; a szkript a mentés után kiírja a teljes elérési utat.

```python
# Save the workbook
output_path = "TimePeriodExample.xlsx"   # adjust path as needed
workbook.save(output_path, SaveFormat.XLSX)

print(f"Workbook saved to: {output_path}")
```

`main.py` futtatása létrehozza a `TimePeriodExample.xlsx` fájlt ugyanabban a mappában. A fájl Excelben való megnyitása megjeleníti a két dátumot, mindkettő `mm/dd/yyyy` formátumban. Ha bármelyik dátum tegnapra esik, a cella háttér rózsaszín lesz.

## 7. lépés: Az eredmény ellenőrzése

1. Nyisd meg a `TimePeriodExample.xlsx` fájlt Microsoft Excelben vagy LibreOffice Calc-ban.  
2. Ellenőrizd, hogy a `I19` és `K20` cellák `mm/dd/yyyy` formátumban jelenítik-e meg a dátumokat.  
3. Ha a dátumok egyike tegnapra esik, a cella háttérnek rózsaszínnek kell lennie.  
4. A „Yesterday” címke a `I20` cellában jelenik meg.

Ha a színek nem jelennek meg, ellenőrizd, hogy a feltételes formázási tartomány (`I19:K20`) lefedi-e a célcellákat, és hogy a `TimePeriodType.YESTERDAY` állandó helyesen van beállítva.

## Gyakori változatok és szélhelyzetek

| Situation | Adjustment |
|-----------|------------|
| **Eltérő dátumtartomány** | Módosítsd a tartomány karakterláncot a `add_range("I19:K20")`‑ben, hogy megfeleljen az adataidnak. |
| **Más időszakok** | Cseréld le a `TimePeriodType.YESTERDAY`‑t `TODAY`, `LAST_WEEK`, `NEXT_MONTH` stb. értékekre. |
| **Több szín** | Adj hozzá további feltételeket ugyanahhoz a `cond_range`‑hez különböző `background_color` értékekkel. |
| **Nagy adathalmazok** | Programozottan iterálj a sorokon, és alkalmazd a feltételes formázást az egész oszlopra (pl. `"A2:A1000"`). |
| **Nincs Aspose licenc** | Az értékelő mód működik, de egy vízjel jelenik meg a mentett fájlban. Szerezz licencet a termelési használathoz. |

## Profi tipp: a formázási logika újrahasználata

Ha ugyanazt a **color cells based on date** szabályt sok munkalapon szeretnéd alkalmazni, tedd a logikát egy függvénybe:

```python
def apply_yesterday_highlight(worksheet, address_range):
    cond_range = worksheet.conditional_formattings.add_range(address_range)
    cond_index = cond_range.add_condition(FormatConditionType.TIME_PERIOD)
    condition = cond_range[cond_index]
    condition.style.background_color = Color.pink
    condition.style.pattern = BackgroundType.SOLID
    condition.time_period = TimePeriodType.YESTERDAY
```

Hívd meg a `apply_yesterday_highlight(worksheet, "I19:K20")` függvényt bárhol, ahol szükség van a szabályra.

## Összegzés

Most már tudod, hogyan **create Excel workbook Python**, **insert dates into Excel cells**, **format cells with mm/dd/yyyy**, **color cells based on date**, és **save workbook as XLSX** az Aspose.Cells használatával. A teljes szkript külső Excel telepítés nélkül fut, és egy professzionális megjelenésű fájlt hoz létre, amely készen áll a jelentéskészítésre vagy további automatizálásra.

Next, explore related topics such as:

* Diagramok hozzáadása, amelyek reagálnak a feltételes formázásra  
* A munkafüzet PDF-be exportálása `SaveFormat.PDF` használatával  
* Nyílt forráskódú alternatívák, például `openpyxl` használata alapvető stílusokhoz  

Kísérletezz különböző dátumtartományokkal, színekkel és feltételes szabályokkal, hogy megfeleljenek a konkrét felhasználási esetnek. Boldog kódolást!

## Mit érdemes legközelebb megtanulni?

A következő tutorialok szorosan kapcsolódó témákat fednek le, amelyek a jelen útmutatóban bemutatott technikákra épülnek. Minden forrás teljesen működő kódrészleteket tartalmaz lépésről‑lépésre magyarázatokkal, hogy segítsenek elsajátítani további API funkciókat és alternatív megvalósítási megközelítéseket a saját projektjeidben.

- [Excel munkafüzet létrehozása Pythonban az Aspose.Cells segítségével](/cells/english/python/workbook-operations/create-excel-workbook-python-with-aspose-cells/)
- [Excel munkafüzet létrehozása Pythonban – Lépésről‑lépésre útmutató az Aspose.Cells segítségével](/cells/english/python/workbook-operations/create-excel-workbook-python-step-by-step-guide-with-aspose/)
- [Excel munkafüzet létrehozása Pythonban – Teljes útmutató az Aspose.Cells segítségével](/cells/english/python/formatting/create-excel-workbook-python-full-guide-with-aspose-cells/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}