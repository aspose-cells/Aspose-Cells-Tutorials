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
language: de
lastmod: 2026-12-20
og_description: Create Excel workbook Python, insert dates, apply mm/dd/yyyy format,
  color cells based on date and save as XLSX – complete step‑by‑step guide.
og_image_alt: Screenshot of an Excel sheet where rows are colored pink for dates that
  fall on yesterday
og_title: Excel-Arbeitsmappe in Python erstellen – Daten hinzufügen, formatieren und
  Zellen färben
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
title: Wie man in Python ein Excel‑Arbeitsbuch erstellt und Datumswerte formatiert
url: /de/python/formatting/how-to-create-excel-workbook-in-python-and-format-dates/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Wie man ein Excel‑Arbeitsbuch in Python erstellt und Daten formatiert

Wenn Sie **create Excel workbook Python** erstellen und visuelle Hinweise basierend auf Daten anwenden müssen, zeigt Ihnen diese Anleitung die genauen Schritte. Sie sehen, wie Sie Daten in Excel‑Zellen einfügen, diese Zellen mit `mm/dd/yyyy` formatieren, Zellen basierend auf dem Datum färben und schließlich **save workbook as XLSX**.

Die Arbeit mit Daten in Tabellen ist eine häufige Anforderung für Berichte, Dashboards und Datenvalidierung. Am Ende dieses Tutorials verfügen Sie über ein sofort ausführbares Skript, das ein Arbeitsbuch erzeugt, in dem die Daten von gestern rosa hervorgehoben werden, sodass Trends sofort sichtbar sind.

## Voraussetzungen

Bevor Sie beginnen, stellen Sie sicher, dass Sie:

* Python 3.8+ installiert  
* `aspose-cells` Python‑Paket (die kommerzielle Bibliothek, die im Beispiel verwendet wird)  
* Grundlegende Kenntnisse in Python‑Funktionen und objektorientiertem Code  

Sie können das Aspose.Cells‑Paket mit pip installieren:

```bash
pip install aspose-cells
```

> **Hinweis:** Aspose.Cells bietet einen kostenlosen Evaluierungsmodus, der ohne Lizenz für Testzwecke funktioniert.

## Schritt 1: Projektstruktur einrichten

Erstellen Sie einen neuen Ordner für das Tutorial, z. B. `excel_date_demo`. In diesem Ordner fügen Sie eine Datei namens `main.py` hinzu. Das Isolieren des Skripts erleichtert das Ausführen und Wiederverwenden.

```text
excel_date_demo/
├── main.py
└── README.md   # optional documentation
```

## Schritt 2: Excel‑Arbeitsbuch in Python erstellen

Der erste umsetzbare Schritt ist, **create Excel workbook Python** mit Aspose.Cells zu verwenden. Ein `Workbook`‑Objekt repräsentiert die gesamte Datei, und das erste Arbeitsblatt ist bereit für die Dateneingabe.

```python
# main.py
from aspose.cells import Workbook, FormatConditionType, BackgroundType, TimePeriodType, SaveFormat
from aspose.pydrawing import Color
from datetime import datetime

# Create a new workbook and get the first worksheet
workbook = Workbook()
worksheet = workbook.worksheets[0]
```

Das Erstellen des Arbeitsbuchs auf diese Weise gibt Ihnen volle Kontrolle über Blätter, Zellen und Formatierung, ohne Excel selbst zu starten.

## Schritt 3: Daten in Excel‑Zellen einfügen

Als Nächstes **insert dates into Excel cells**. Das Beispiel schreibt zwei Beispieldaten – 30. Juli 2008 und 3. August 2008 – in die Zellen `I19` und `K20`. Sie können das Wörterbuch mit jedem gewünschten Datum erweitern.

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

Die Zeile `style.number = 30` implementiert die Anforderung **format cells with mm/dd/yyyy** und stellt sicher, dass Excel das Datum exakt wie gewünscht anzeigt.

## Schritt 4: Bedingte Formatierung definieren, um Zellen basierend auf dem Datum zu färben

Jetzt gehen wir auf die Anforderung **color cells based on date** ein. Aspose.Cells unterstützt bedingte Formatierungstypen, einschließlich `TIME_PERIOD`. Wir heben jede Zelle hervor, die ein Datum enthält, das „Yesterday“ entspricht.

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

Die Zeile `condition.time_period = TimePeriodType.YESTERDAY` weist Excel an, jede Zelle im Bereich zu prüfen und den rosa Hintergrund anzuwenden, wenn das Datum dem gestrigen Datum entspricht.

### Optionales Label zur Klarheit

Ein Label hilft den Lesern zu verstehen, warum eine Zelle gefärbt ist.

```python
# Optional: add a label indicating the condition
worksheet.cells["I20"].put_value("Yesterday")
```

## Schritt 5: Spalten automatisch anpassen, damit die formatierten Zellen vollständig sichtbar sind

Excel kann Zellinhalte abschneiden, wenn die Spaltenbreiten zu schmal sind. Das automatische Anpassen stellt sicher, dass die Daten und der rosa Hintergrund vollständig sichtbar sind.

```python
# Auto‑fit column L (index 12) to show the formatted cells
worksheet.auto_fit_column(12)
```

## Schritt 6: Arbeitsbuch als XLSX speichern

Schließlich **save workbook as XLSX**. Wählen Sie ein Verzeichnis, in das Sie Schreibrechte haben; das Skript gibt den vollständigen Pfad aus, sobald die Datei gespeichert ist.

```python
# Save the workbook
output_path = "TimePeriodExample.xlsx"   # adjust path as needed
workbook.save(output_path, SaveFormat.XLSX)

print(f"Workbook saved to: {output_path}")
```

Das Ausführen von `main.py` erzeugt `TimePeriodExample.xlsx` im selben Ordner. Beim Öffnen der Datei in Excel werden die beiden Daten im Format `mm/dd/yyyy` angezeigt. Wenn einer der Daten gestern war, erscheint der Zellenhintergrund rosa.

## Schritt 7: Ergebnis überprüfen

Um zu bestätigen, dass alles funktioniert hat:

1. Öffnen Sie `TimePeriodExample.xlsx` in Microsoft Excel oder LibreOffice Calc.  
2. Prüfen Sie, dass die Zellen `I19` und `K20` das Datum im Format `mm/dd/yyyy` anzeigen.  
3. Wenn eines der Daten dem gestrigen Datum entspricht, sollte der Zellenhintergrund rosa sein.  
4. Das Label „Yesterday“ erscheint in Zelle `I20`.

Falls die Farben nicht angezeigt werden, stellen Sie sicher, dass der Bereich für die bedingte Formatierung (`I19:K20`) die Zielzellen abdeckt und dass die Konstante `TimePeriodType.YESTERDAY` korrekt gesetzt ist.

## Gemeinsame Variationen und Randfälle

| Situation | Anpassung |
|-----------|-----------|
| **Different date range** | Ändern Sie den Bereichs‑String in `add_range("I19:K20")`, um Ihre Daten zu entsprechen. |
| **Other time periods** | Ersetzen Sie `TimePeriodType.YESTERDAY` durch `TODAY`, `LAST_WEEK`, `NEXT_MONTH` usw. |
| **Multiple colors** | Fügen Sie dem selben `cond_range` weitere Bedingungen mit unterschiedlichen `background_color`‑Werten hinzu. |
| **Large datasets** | Durchlaufen Sie Zeilen programmgesteuert und wenden Sie die bedingte Formatierung auf die gesamte Spalte an (z. B. `"A2:A1000"`). |
| **No Aspose license** | Der Evaluierungsmodus funktioniert, aber ein Wasserzeichen erscheint in der gespeicherten Datei. Erwerben Sie eine Lizenz für den Produktionseinsatz. |

## Pro‑Tipp: Formatierungslogik wiederverwenden

Wenn Sie dieselbe **color cells based on date**‑Regel über viele Arbeitsblätter hinweg anwenden müssen, kapseln Sie die Logik in einer Funktion:

```python
def apply_yesterday_highlight(worksheet, address_range):
    cond_range = worksheet.conditional_formattings.add_range(address_range)
    cond_index = cond_range.add_condition(FormatConditionType.TIME_PERIOD)
    condition = cond_range[cond_index]
    condition.style.background_color = Color.pink
    condition.style.pattern = BackgroundType.SOLID
    condition.time_period = TimePeriodType.YESTERDAY
```

Rufen Sie `apply_yesterday_highlight(worksheet, "I19:K20")` überall dort auf, wo Sie die Regel benötigen.

## Fazit

Sie wissen jetzt, wie man **create Excel workbook Python**, **insert dates into Excel cells**, **format cells with mm/dd/yyyy**, **color cells based on date** und **save workbook as XLSX** mit Aspose.Cells verwendet. Das komplette Skript läuft ohne externe Excel‑Installationen und erzeugt eine professionell aussehende Datei, die bereit für Berichte oder weitere Automatisierung ist.

Als Nächstes können Sie verwandte Themen erkunden, wie zum Beispiel:

* Hinzufügen von Diagrammen, die auf bedingte Formatierung reagieren  
* Export des Arbeitsbuchs nach PDF mit `SaveFormat.PDF`  
* Verwendung von Open‑Source‑Alternativen wie `openpyxl` für grundlegende Formatierung  

Experimentieren Sie mit verschiedenen Datumsbereichen, Farben und bedingten Regeln, um sie an Ihren konkreten Anwendungsfall anzupassen. Viel Spaß beim Coden!

## Was sollten Sie als Nächstes lernen?

Die folgenden Tutorials behandeln eng verwandte Themen, die auf den in diesem Leitfaden gezeigten Techniken aufbauen. Jede Ressource enthält vollständige, funktionierende Codebeispiele mit Schritt‑für‑Schritt‑Erklärungen, um Ihnen zu helfen, zusätzliche API‑Funktionen zu meistern und alternative Implementierungsansätze in Ihren eigenen Projekten zu erkunden.

- [Excel‑Arbeitsbuch mit Python und Aspose.Cells erstellen](/cells/english/python/workbook-operations/create-excel-workbook-python-with-aspose-cells/)
- [Excel‑Arbeitsbuch mit Python – Schritt‑für‑Schritt‑Anleitung mit Aspose.Cells](/cells/english/python/workbook-operations/create-excel-workbook-python-step-by-step-guide-with-aspose/)
- [Excel‑Arbeitsbuch mit Python – Vollständige Anleitung mit Aspose.Cells](/cells/english/python/formatting/create-excel-workbook-python-full-guide-with-aspose-cells/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}