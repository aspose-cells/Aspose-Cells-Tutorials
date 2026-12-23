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
language: pl
lastmod: 2026-12-20
og_description: Utwórz skoroszyt Excel w Pythonie, wstaw daty, zastosuj format mm/dd/yyyy,
  pokoloruj komórki w zależności od daty i zapisz jako XLSX – kompletny przewodnik
  krok po kroku.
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
url: /pl/python/formatting/how-to-create-excel-workbook-in-python-and-format-dates/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Jak utworzyć skoroszyt Excel w Pythonie i formatować daty

Jeśli potrzebujesz **create Excel workbook Python** i zastosować wskazówki wizualne oparte na datach, ten przewodnik pokaże Ci dokładne kroki. Zobaczysz, jak wstawić daty do komórek Excel, sformatować te komórki jako `mm/dd/yyyy`, pokolorować komórki w zależności od daty oraz ostatecznie **save workbook as XLSX**.

Praca z datami w arkuszach kalkulacyjnych jest powszechnym wymogiem przy raportowaniu, pulpitach nawigacyjnych i walidacji danych. Po zakończeniu tego samouczka będziesz mieć gotowy do uruchomienia skrypt, który tworzy skoroszyt, w którym wczorajsze daty są podświetlone na różowo, co natychmiast uwidacznia trendy.

## Wymagania wstępne

* Python 3.8+ zainstalowany  
* `aspose-cells` pakiet Python (komercyjna biblioteka użyta w przykładzie)  
* Podstawowa znajomość funkcji Pythona i kodu obiektowo‑zorientowanego  

Możesz zainstalować pakiet Aspose.Cells przy użyciu pip:

```bash
pip install aspose-cells
```

> **Uwaga:** Aspose.Cells oferuje darmowy tryb ewaluacji, który działa bez licencji w celach testowych.

## Krok 1: Przygotuj strukturę projektu

Utwórz nowy folder dla samouczka, np. `excel_date_demo`. Wewnątrz tego folderu dodaj plik o nazwie `main.py`. Trzymanie skryptu w izolacji ułatwia jego uruchamianie i ponowne użycie.

```text
excel_date_demo/
├── main.py
└── README.md   # optional documentation
```

## Krok 2: Utwórz skoroszyt Excel w Pythonie

Pierwszym praktycznym krokiem jest **create Excel workbook Python** przy użyciu Aspose.Cells. Obiekt `Workbook` reprezentuje cały plik, a pierwszy arkusz jest gotowy do wprowadzania danych.

```python
# main.py
from aspose.cells import Workbook, FormatConditionType, BackgroundType, TimePeriodType, SaveFormat
from aspose.pydrawing import Color
from datetime import datetime

# Create a new workbook and get the first worksheet
workbook = Workbook()
worksheet = workbook.worksheets[0]
```

Tworzenie skoroszytu w ten sposób daje pełną kontrolę nad arkuszami, komórkami i formatowaniem bez uruchamiania samego Excela.

## Krok 3: Wstaw daty do komórek Excel

Następnie **insert dates into Excel cells**. Przykład zapisuje dwie przykładowe daty — 30 lipca 2008 i 3 sierpnia 2008 — do komórek `I19` i `K20`. Możesz rozszerzyć słownik o dowolną potrzebną datę.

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

Linia `style.number = 30` realizuje wymóg **format cells with mm/dd/yyyy**, zapewniając, że Excel wyświetla datę dokładnie tak, jak pożądane.

## Krok 4: Zdefiniuj format warunkowy, aby pokolorować komórki w zależności od daty

Teraz zajmiemy się wymogiem **color cells based on date**. Aspose.Cells obsługuje typy formatowania warunkowego, w tym `TIME_PERIOD`. Podświetlimy każdą komórkę, która zawiera datę pasującą do „Yesterday”.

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

Linia `condition.time_period = TimePeriodType.YESTERDAY` instruuje Excel, aby ocenił każdą komórkę w zakresie i zastosował różowe tło, gdy data jest równa wczorajszej dacie.

### Opcjonalna etykieta dla przejrzystości

Dodanie etykiety pomaga czytelnikom zrozumieć, dlaczego komórka jest pokolorowana.

```python
# Optional: add a label indicating the condition
worksheet.cells["I20"].put_value("Yesterday")
```

## Krok 5: Automatycznie dopasuj szerokość kolumn, aby sformatowane komórki były w pełni widoczne

Excel może obcinać zawartość komórek, jeśli szerokość kolumn jest zbyt mała. Automatyczne dopasowanie zapewnia, że daty i różowe tło są w pełni widoczne.

```python
# Auto‑fit column L (index 12) to show the formatted cells
worksheet.auto_fit_column(12)
```

## Krok 6: Zapisz skoroszyt jako XLSX

Na koniec **save workbook as XLSX**. Wybierz katalog, w którym masz uprawnienia do zapisu; skrypt wypisze pełną ścieżkę po zapisaniu.

```python
# Save the workbook
output_path = "TimePeriodExample.xlsx"   # adjust path as needed
workbook.save(output_path, SaveFormat.XLSX)

print(f"Workbook saved to: {output_path}")
```

Uruchomienie `main.py` tworzy `TimePeriodExample.xlsx` w tym samym folderze. Otworzenie pliku w Excelu pokazuje dwie daty, obie sformatowane jako `mm/dd/yyyy`. Jeśli którakolwiek z dat przypada na wczoraj, tło komórki będzie różowe.

## Krok 7: Zweryfikuj wynik

Aby potwierdzić, że wszystko działa:

1. Otwórz `TimePeriodExample.xlsx` w Microsoft Excel lub LibreOffice Calc.  
2. Sprawdź, czy komórki `I19` i `K20` wyświetlają daty w formacie `mm/dd/yyyy`.  
3. Jeśli jedna z dat jest równa wczorajszej dacie, tło komórki powinno być różowe.  
4. Etykieta „Yesterday” pojawia się w komórce `I20`.

Jeśli kolory się nie pojawiają, upewnij się, że zakres formatowania warunkowego (`I19:K20`) obejmuje docelowe komórki oraz że stała `TimePeriodType.YESTERDAY` jest poprawnie ustawiona.

## Typowe warianty i przypadki brzegowe

| Sytuacja | Dostosowanie |
|-----------|------------|
| **Inny zakres dat** | Zmień ciąg zakresu w `add_range("I19:K20")`, aby pasował do Twoich danych. |
| **Inne okresy czasu** | Zastąp `TimePeriodType.YESTERDAY` przez `TODAY`, `LAST_WEEK`, `NEXT_MONTH` itd. |
| **Wiele kolorów** | Dodaj dodatkowe warunki do tego samego `cond_range` z różnymi wartościami `background_color`. |
| **Duże zestawy danych** | Iteruj po wierszach programowo i zastosuj formatowanie warunkowe do całej kolumny (np. `"A2:A1000"`). |
| **Brak licencji Aspose** | Tryb ewaluacji działa, ale w zapisanym pliku pojawi się znak wodny. Uzyskaj licencję do użytku produkcyjnego. |

## Porada: ponowne użycie logiki formatowania

Jeśli potrzebujesz zastosować tę samą regułę **color cells based on date** w wielu arkuszach, zamknij logikę w funkcji:

```python
def apply_yesterday_highlight(worksheet, address_range):
    cond_range = worksheet.conditional_formattings.add_range(address_range)
    cond_index = cond_range.add_condition(FormatConditionType.TIME_PERIOD)
    condition = cond_range[cond_index]
    condition.style.background_color = Color.pink
    condition.style.pattern = BackgroundType.SOLID
    condition.time_period = TimePeriodType.YESTERDAY
```

Wywołaj `apply_yesterday_highlight(worksheet, "I19:K20")` tam, gdzie potrzebujesz tej reguły.

## Zakończenie

Teraz wiesz, jak **create Excel workbook Python**, **insert dates into Excel cells**, **format cells with mm/dd/yyyy**, **color cells based on date** i **save workbook as XLSX** przy użyciu Aspose.Cells. Pełny skrypt działa bez zewnętrznych instalacji Excela i generuje profesjonalnie wyglądający plik gotowy do raportowania lub dalszej automatyzacji.

Następnie, zapoznaj się z powiązanymi tematami, takimi jak:

* Dodawanie wykresów reagujących na formatowanie warunkowe  
* Eksportowanie skoroszytu do PDF przy użyciu `SaveFormat.PDF`  
* Używanie otwarto‑źródłowych alternatyw, takich jak `openpyxl`, do podstawowego stylowania  

Eksperymentuj z różnymi zakresami dat, kolorami i regułami warunkowymi, aby dopasować je do swojego konkretnego przypadku użycia. Szczęśliwego kodowania!

## Co powinieneś nauczyć się dalej?

Poniższe samouczki obejmują ściśle powiązane tematy, które rozwijają techniki przedstawione w tym przewodniku. Każdy zasób zawiera kompletne działające przykłady kodu z wyjaśnieniami krok po kroku, aby pomóc Ci opanować dodatkowe funkcje API i odkrywać alternatywne podejścia implementacyjne w własnych projektach.

- [Utwórz skoroszyt Excel w Pythonie z Aspose.Cells](/cells/english/python/workbook-operations/create-excel-workbook-python-with-aspose-cells/)
- [Utwórz skoroszyt Excel w Pythonie – Przewodnik krok po kroku z Aspose.Cells](/cells/english/python/workbook-operations/create-excel-workbook-python-step-by-step-guide-with-aspose/)
- [Utwórz skoroszyt Excel w Pythonie – Pełny przewodnik z Aspose.Cells](/cells/english/python/formatting/create-excel-workbook-python-full-guide-with-aspose-cells/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}