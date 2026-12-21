---
category: general
date: 2026-12-20
description: Impara a creare un workbook Excel con Python, inserire date, formattare
  le celle con mm/dd/yyyy, colorare le celle in base alla data e salvare il workbook
  come XLSX.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create excel workbook python
- color cells based on date
- save workbook as xlsx
- insert dates into excel cells
- format cells with mm/dd/yyyy
language: it
lastmod: 2026-12-20
og_description: Create Excel workbook Python, insert dates, apply mm/dd/yyyy format,
  color cells based on date and save as XLSX – complete step‑by‑step guide.
og_image_alt: Screenshot of an Excel sheet where rows are colored pink for dates that
  fall on yesterday
og_title: Crea una cartella di lavoro Excel in Python – aggiungi date, formatta e
  colora le celle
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
title: Come creare una cartella di lavoro Excel in Python e formattare le date
url: /it/python/formatting/how-to-create-excel-workbook-in-python-and-format-dates/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Come creare una cartella di lavoro Excel in Python e formattare le date

Se hai bisogno di **create Excel workbook Python** e applicare indicazioni visive basate sulle date, questa guida ti mostra i passaggi esatti. Vedrai come inserire date nelle celle di Excel, formattare quelle celle con `mm/dd/yyyy`, colorare le celle in base alla data e infine **save workbook as XLSX**.

Lavorare con le date nei fogli di calcolo è una necessità comune per report, dashboard e convalida dei dati. Alla fine di questo tutorial avrai uno script pronto all'uso che genera una cartella di lavoro in cui le date di ieri sono evidenziate in rosa, rendendo le tendenze immediatamente visibili.

## Prerequisiti

* Python 3.8+ installato  
* Pacchetto Python `aspose-cells` (la libreria commerciale usata nell'esempio)  
* Familiarità di base con le funzioni Python e il codice orientato agli oggetti  

Puoi installare il pacchetto Aspose.Cells con pip:

```bash
pip install aspose-cells
```

> **Nota:** Aspose.Cells offre una modalità di valutazione gratuita che funziona senza licenza per scopi di test.

## Passo 1: Configurare la struttura del progetto

Crea una nuova cartella per il tutorial, ad es. `excel_date_demo`. All'interno di quella cartella, aggiungi un file chiamato `main.py`. Mantenere lo script isolato lo rende facile da eseguire e riutilizzare.

```text
excel_date_demo/
├── main.py
└── README.md   # optional documentation
```

## Passo 2: Creare una cartella di lavoro Excel in Python

Il primo passo pratico è **create Excel workbook Python** usando Aspose.Cells. Un oggetto `Workbook` rappresenta l'intero file, e il primo foglio di lavoro è pronto per l'inserimento dei dati.

```python
# main.py
from aspose.cells import Workbook, FormatConditionType, BackgroundType, TimePeriodType, SaveFormat
from aspose.pydrawing import Color
from datetime import datetime

# Create a new workbook and get the first worksheet
workbook = Workbook()
worksheet = workbook.worksheets[0]
```

Creare la cartella di lavoro in questo modo ti dà il pieno controllo su fogli, celle e formattazione senza avviare Excel.

## Passo 3: Inserire date nelle celle di Excel

Successivamente, **insert dates into Excel cells**. L'esempio scrive due date di esempio—30 luglio 2008 e 3 agosto 2008—nelle celle `I19` e `K20`. Puoi estendere il dizionario con qualsiasi data tu abbia bisogno.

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

La riga `style.number = 30` implementa il requisito **format cells with mm/dd/yyyy**, garantendo che Excel visualizzi la data esattamente come desiderato.

## Passo 4: Definire una formattazione condizionale per colorare le celle in base alla data

Ora affrontiamo il requisito **color cells based on date**. Aspose.Cells supporta tipi di formattazione condizionale, incluso `TIME_PERIOD`. Evidenzieremo qualsiasi cella che contiene una data corrispondente a “Yesterday”.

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

La riga `condition.time_period = TimePeriodType.YESTERDAY` indica a Excel di valutare ogni cella nell'intervallo e applicare lo sfondo rosa quando la data corrisponde a quella di ieri.

### Etichetta opzionale per chiarezza

Aggiungere un'etichetta aiuta i lettori a capire perché una cella è colorata.

```python
# Optional: add a label indicating the condition
worksheet.cells["I20"].put_value("Yesterday")
```

## Passo 5: Auto‑adattare le colonne affinché le celle formattate siano completamente visibili

Excel può troncare il contenuto delle celle se la larghezza delle colonne è troppo stretta. L'auto‑adattamento garantisce che le date e lo sfondo rosa siano completamente visibili.

```python
# Auto‑fit column L (index 12) to show the formatted cells
worksheet.auto_fit_column(12)
```

## Passo 6: Salvare la cartella di lavoro come XLSX

Infine, **save workbook as XLSX**. Scegli una directory in cui hai i permessi di scrittura; lo script stampa il percorso completo una volta salvato.

```python
# Save the workbook
output_path = "TimePeriodExample.xlsx"   # adjust path as needed
workbook.save(output_path, SaveFormat.XLSX)

print(f"Workbook saved to: {output_path}")
```

Eseguendo `main.py` si crea `TimePeriodExample.xlsx` nella stessa cartella. Aprendo il file in Excel vengono mostrate le due date, entrambe formattate come `mm/dd/yyyy`. Se una delle date è ieri, lo sfondo della cella appare rosa.

## Passo 7: Verificare il risultato

Per confermare che tutto abbia funzionato:

1. Apri `TimePeriodExample.xlsx` in Microsoft Excel o LibreOffice Calc.  
2. Verifica che le celle `I19` e `K20` mostrino le date nel formato `mm/dd/yyyy`.  
3. Se una delle date corrisponde alla data di ieri, lo sfondo della cella dovrebbe essere rosa.  
4. L'etichetta “Yesterday” appare nella cella `I20`.

Se i colori non compaiono, assicurati che l'intervallo di formattazione condizionale (`I19:K20`) copra le celle target e che la costante `TimePeriodType.YESTERDAY` sia impostata correttamente.

## Variazioni comuni e casi limite

| Situazione | Adeguamento |
|-----------|------------|
| **Intervallo di date diverso** | Modifica la stringa dell'intervallo in `add_range("I19:K20")` per corrispondere ai tuoi dati. |
| **Altri periodi di tempo** | Sostituisci `TimePeriodType.YESTERDAY` con `TODAY`, `LAST_WEEK`, `NEXT_MONTH`, ecc. |
| **Colori multipli** | Aggiungi condizioni aggiuntive allo stesso `cond_range` con valori `background_color` diversi. |
| **Set di dati grandi** | Itera le righe programmaticamente e applica la formattazione condizionale all'intera colonna (ad es., `"A2:A1000"`). |
| **Nessuna licenza Aspose** | La modalità di valutazione funziona, ma un watermark apparirà nel file salvato. Acquista una licenza per l'uso in produzione. |

## Consiglio professionale: riutilizzare la logica di formattazione

Se hai bisogno di applicare la stessa regola **color cells based on date** su molti fogli di lavoro, incapsula la logica in una funzione:

```python
def apply_yesterday_highlight(worksheet, address_range):
    cond_range = worksheet.conditional_formattings.add_range(address_range)
    cond_index = cond_range.add_condition(FormatConditionType.TIME_PERIOD)
    condition = cond_range[cond_index]
    condition.style.background_color = Color.pink
    condition.style.pattern = BackgroundType.SOLID
    condition.time_period = TimePeriodType.YESTERDAY
```

Chiama `apply_yesterday_highlight(worksheet, "I19:K20")` ovunque tu abbia bisogno della regola.

## Conclusione

Ora sai come **create Excel workbook Python**, **insert dates into Excel cells**, **format cells with mm/dd/yyyy**, **color cells based on date**, e **save workbook as XLSX** usando Aspose.Cells. Lo script completo funziona senza installazioni esterne di Excel e produce un file dall'aspetto professionale pronto per il reporting o ulteriori automazioni.

Successivamente, esplora argomenti correlati come:

* Aggiungere grafici che reagiscono alla formattazione condizionale  
* Esportare la cartella di lavoro in PDF con `SaveFormat.PDF`  
* Usare alternative open‑source come `openpyxl` per la formattazione di base  

Sperimenta con diversi intervalli di date, colori e regole condizionali per adattarli al tuo caso d'uso specifico. Buon coding!

## Cosa dovresti imparare dopo?

I tutorial seguenti coprono argomenti strettamente correlati che si basano sulle tecniche dimostrate in questa guida. Ogni risorsa include esempi di codice completi e funzionanti con spiegazioni passo‑passo per aiutarti a padroneggiare funzionalità API aggiuntive ed esplorare approcci di implementazione alternativi nei tuoi progetti.

- [Crea cartella di lavoro Excel Python con Aspose.Cells](/cells/english/python/workbook-operations/create-excel-workbook-python-with-aspose-cells/)
- [Crea cartella di lavoro Excel Python – Guida passo‑passo con Aspose.Cells](/cells/english/python/workbook-operations/create-excel-workbook-python-step-by-step-guide-with-aspose/)
- [Crea cartella di lavoro Excel Python – Guida completa con Aspose.Cells](/cells/english/python/formatting/create-excel-workbook-python-full-guide-with-aspose-cells/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}