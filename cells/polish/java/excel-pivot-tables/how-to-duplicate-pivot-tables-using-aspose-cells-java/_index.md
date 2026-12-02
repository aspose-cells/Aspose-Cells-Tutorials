---
category: general
date: 2026-12-02
description: Jak duplikować tabele przestawne w Excelu przy użyciu Aspose.Cells Java.
  Dowiedz się, jak kopiować wiersze, zachować tabele przestawne i efektywnie zapisać
  skoroszyt.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to duplicate pivot
- how to copy rows
- copy rows excel workbook
- copy rows with pivot
- aspose.cells copy rows
language: pl
lastmod: 2026-12-02
og_description: Jak duplikować tabele przestawne przy użyciu Aspose.Cells Java. Postępuj
  zgodnie z tym przewodnikiem krok po kroku, aby kopiować wiersze, zachować integralność
  tabeli przestawnej i zapisać skoroszyt.
og_image_alt: Screenshot showing how to duplicate pivot tables by copying rows in
  an Excel workbook
og_title: Duplikowanie tabel przestawnych w Excelu z Aspose.Cells Java
schemas:
- author: Aspose
  dateModified: '2026-12-02'
  description: How to duplicate pivot tables in Excel with Aspose.Cells Java. Learn
    how to copy rows, preserve pivots, and save the workbook efficiently.
  headline: How to duplicate pivot tables using Aspose.Cells Java
  type: TechArticle
- description: How to duplicate pivot tables in Excel with Aspose.Cells Java. Learn
    how to copy rows, preserve pivots, and save the workbook efficiently.
  name: How to duplicate pivot tables using Aspose.Cells Java
  steps:
  - name: Common variations
    text: '| Variation | Code snippet | When to use | |-----------|--------------|-------------|
      | Copy a different range | `worksheet.getCells().copyRows(5, 10, 50);` | When
      the pivot starts at a later row. | | Preserve original formatting only | `CopyOptions
      options = new CopyOptions(); options.setPasteType('
  - name: 1. Multiple pivot tables on the same sheet
    text: 'If the source range includes more than one pivot, `copyRows` duplicates
      **all** pivots in that range. To copy a single pivot, isolate its range first:'
  - name: 2. Large workbooks
    text: Copying thousands of rows can consume memory. Use `Workbook.setMemorySetting(MemorySetting.MEMORY_PREFERENCE)`
      to let Aspose.Cells work in a low‑memory mode.
  - name: 3. Preserving formulas that reference the original pivot
    text: 'Formulas that point to the original pivot remain unchanged. If you need
      them to reference the new pivot, adjust the formulas after copying:'
  - name: 4. When the pivot uses an external data source
    text: The duplicated pivot continues to use the same external connection. Ensure
      the connection is still valid, or recreate it using `PivotTable.setDataSource()`.
  - name: 5. Copying rows without a pivot
    text: If the source range does **not** contain a pivot, `copyRows` behaves like
      a normal row copy. This is useful when you want to **copy rows excel workbook**
      for other purposes, such as moving header rows.
  type: HowTo
- questions:
  - answer: Yes. By default Aspose.Cells copies values, formulas, formats, and merged
      cells. Use `CopyOptions` to change this behavior.
    question: Does `copyRows` also copy cell styles?
  - answer: Not directly with `copyRows`. Instead, copy the range to a `Range` object
      and then use `range.copy(anotherWorksheet.getCells())`.
    question: Can I copy rows to a different worksheet?
  - answer: 'The method overwrites existing rows starting at the destination index.
      Clear the target rows first if you need to preserve them. ## Conclusion You
      now know **how to duplicate pivot** tables in an Excel workbook by using Aspose.Cells
      Java’s `copyRows` method {{< /blocks/products/pf/tutorial-page-sect'
    question: What if the destination row already contains data?
  type: FAQPage
tags:
- Aspose.Cells
- Java
- Excel automation
- Pivot tables
title: Jak duplikować tabele przestawne przy użyciu Aspose.Cells Java
url: /pl/java/excel-pivot-tables/how-to-duplicate-pivot-tables-using-aspose-cells-java/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Jak duplikować tabele przestawne przy użyciu Aspose.Cells Java

Jeśli potrzebujesz **jak duplikować tabele przestawne** w skoroszycie Excel, ten przewodnik pokazuje kompletną, gotową do uruchomienia rozwiązanie. Kopiując wiersze zawierające oryginalną tabelę przestawną, Aspose.Cells automatycznie tworzy jej duplikat w nowej lokalizacji, zachowując wszystkie połączenia danych i formatowanie.

Kopiowanie wierszy w Excelu może być trudne, gdy w grę wchodzi tabela przestawna, ale Aspose.Cells zajmuje się logiką zakresów za Ciebie. W kolejnych sekcjach zobaczysz, jak **skopiować wiersze**, zachować tabelę przestawną nienaruszoną i zapisać zmodyfikowany plik — wszystko przy użyciu czystego kodu Java.

## Wymagania wstępne

- Java 17 (lub nowsza) zainstalowana i skonfigurowana w Twoim IDE.
- Aspose.Cells for Java 23.9 lub nowsza. Możesz ją uzyskać ze [strony Aspose](https://purchase.aspose.com/).
- Skoroszyt Excel (`input.xlsx`) zawierający przynajmniej jedną tabelę przestawną na pierwszym arkuszu.
- Podstawowa znajomość struktury projektu Java oraz zarządzania zależnościami Maven/Gradle.

## Krok 1: Załaduj skoroszyt zawierający tabelę przestawną

Pierwszą operacją jest otwarcie źródłowego skoroszytu. Aspose.Cells odczytuje plik do obiektu `Workbook`, dając dostęp do każdego arkusza, komórki i tabeli przestawnej.

```java
import com.aspose.cells.*;

public class CopyPivotTableTutorial {
    public static void main(String[] args) throws Exception {
        // Load the workbook that contains the pivot table
        Workbook workbook = new Workbook("YOUR_DIRECTORY/input.xlsx");
```

**Dlaczego to ważne:** Ładowanie pliku tworzy reprezentację w pamięci, więc kolejne operacje, takie jak **kopiowanie wierszy z tabelą przestawną**, są wykonywane bez modyfikacji oryginalnego pliku na dysku.

## Krok 2: Uzyskaj dostęp do arkusza, w którym znajduje się tabela przestawna

Większość skoroszytów umieszcza tabelę przestawną na pierwszym arkuszu, ale możesz wybrać dowolny arkusz według indeksu lub nazwy. Tutaj pobieramy pierwszy arkusz (`0`‑indeksowany).

```java
        // Access the first worksheet where the pivot table resides
        Worksheet worksheet = workbook.getWorksheets().get(0);
```

**Wskazówka:** Jeśli masz wiele tabel przestawnych, użyj `worksheet.getPivotTables().get(index)`, aby wybrać konkretną przed kopiowaniem wierszy.

## Krok 3: Skopiuj wiersze 0‑20, aby rozpocząć od wiersza 30 (duplikuj tabelę przestawną)

Metoda `copyRows` kopiuje cały blok wierszy, w tym osadzone tabele przestawne. Poniższe wywołanie kopiuje wiersze 0‑20 i wstawia duplikat zaczynający się od wiersza 30.

```java
        // Copy rows 0‑20 to start at row 30.
        // This range copy also duplicates the pivot table within the new area.
        worksheet.getCells().copyRows(0, 20, 30);
```

**Jak to działa:**  
- `firstRow` = 0 – indeks pierwszego wiersza do skopiowania (zero‑indeksowany).  
- `totalRows` = 20 – liczba wierszy do skopiowania.  
- `newRowIndex` = 30 – indeks początkowego wiersza docelowego.  

Ponieważ zakres źródłowy zawiera tabelę przestawną, Aspose.Cells automatycznie tworzy nową definicję tabeli przestawnej w zakresie docelowym. To jest sedno **jak duplikować tabelę przestawną** bez ręcznego odtwarzania pamięci podręcznej tabeli przestawnej.

### Typowe warianty

| Wariant | Fragment kodu | Kiedy używać |
|-----------|--------------|-------------|
| Kopiuj inny zakres | `worksheet.getCells().copyRows(5, 10, 50);` | Kiedy tabela przestawna zaczyna się w późniejszym wierszu. |
| Zachowaj tylko oryginalne formatowanie | `CopyOptions options = new CopyOptions(); options.setPasteType(PasteType.ALL); worksheet.getCells().copyRows(0, 20, 30, options);` | Jeśli potrzebujesz precyzyjnej kontroli nad tym, co jest kopiowane. |
| Duplikuj wiele tabel przestawnych | Loop over `worksheet.getPivotTables()` and call `copyRows` for each pivot’s range. | Skoroszyty z kilkoma tabelami przestawnymi na tym samym arkuszu. |

## Krok 4: Zapisz zmodyfikowany skoroszyt

Po operacji kopiowania zapisz skoroszyt z powrotem na dysk. Możesz nadpisać oryginalny plik lub utworzyć nowy.

```java
        // Save the modified workbook with the copied pivot table
        workbook.save("YOUR_DIRECTORY/output.xlsx");
    }
}
```

**Weryfikacja wyniku:** Otwórz `output.xlsx` w Excelu. Zobaczysz niezmienioną oryginalną tabelę przestawną oraz drugą tabelę zaczynającą się od wiersza 31 (ponieważ wiersze są zero‑indeksowane, wiersz 30 to 31‑szy wiersz). Wszystkie pola danych, filtry i elementy obliczeniowe są zachowane.

## Pełny, uruchamialny przykład

Zbierając wszystkie elementy razem, oto kompletny program, który możesz wkleić do klasy Java i uruchomić od razu:

```java
import com.aspose.cells.*;

public class CopyPivotTableTutorial {
    public static void main(String[] args) throws Exception {
        // 1️⃣ Load the workbook that contains the pivot table
        Workbook workbook = new Workbook("YOUR_DIRECTORY/input.xlsx");

        // 2️⃣ Access the first worksheet where the pivot table resides
        Worksheet worksheet = workbook.getWorksheets().get(0);

        // 3️⃣ Copy rows 0‑20 to start at row 30.
        //    This duplicates the pivot table together with its data.
        worksheet.getCells().copyRows(0, 20, 30);

        // 4️⃣ Save the modified workbook with the copied pivot table
        workbook.save("YOUR_DIRECTORY/output.xlsx");
    }
}
```

**Oczekiwany wynik:**  
- `output.xlsx` zawiera oryginalną tabelę przestawną w jej pierwotnym miejscu.  
- Druga tabela przestawna pojawia się od wiersza 31, odzwierciedlając oryginalny układ i źródło danych.  

Możesz teraz używać zduplikowanej tabeli przestawnej do analizy porównawczej, raportowania różnych okresów czasu lub po prostu jako kopii zapasowej.

## Przypadki brzegowe i wskazówki najlepszych praktyk

### 1. Wiele tabel przestawnych na tym samym arkuszu
Jeśli zakres źródłowy zawiera więcej niż jedną tabelę przestawną, `copyRows` duplikuje **wszystkie** tabele przestawne w tym zakresie. Aby skopiować pojedynczą tabelę, najpierw odizoluj jej zakres:

```java
int pivotStart = worksheet.getPivotTables().get(0).getRow();
int pivotRows = worksheet.getPivotTables().get(0).getRowCount();
worksheet.getCells().copyRows(pivotStart, pivotRows, newRow);
```

### 2. Duże skoroszyty
Kopiowanie tysięcy wierszy może zużywać dużo pamięci. Użyj `Workbook.setMemorySetting(MemorySetting.MEMORY_PREFERENCE)`, aby Aspose.Cells działał w trybie niskiego zużycia pamięci.

### 3. Zachowanie formuł odwołujących się do oryginalnej tabeli przestawnej
Formuły odwołujące się do oryginalnej tabeli przestawnej pozostają niezmienione. Jeśli potrzebujesz, aby odwoływały się do nowej tabeli, dostosuj formuły po kopiowaniu:

```java
worksheet.getCells().replace("\\$A\\$1", "$A$31", new ReplaceOptions(ReplaceOptions.REGEX));
```

### 4. Gdy tabela przestawna używa zewnętrznego źródła danych
Zduplikowana tabela przestawna nadal używa tego samego zewnętrznego połączenia. Upewnij się, że połączenie jest nadal ważne, lub odtwórz je przy użyciu `PivotTable.setDataSource()`.

### 5. Kopiowanie wierszy bez tabeli przestawnej
Jeśli zakres źródłowy **nie** zawiera tabeli przestawnej, `copyRows` zachowuje się jak zwykłe kopiowanie wierszy. Jest to przydatne, gdy chcesz **skopiować wiersze w skoroszycie Excel** w innych celach, np. przenosząc wiersze nagłówka.

## Najczęściej zadawane pytania

**P: Czy `copyRows` również kopiuje style komórek?**  
**O: Tak. Domyślnie Aspose.Cells kopiuje wartości, formuły, formaty i scalone komórki. Użyj `CopyOptions`, aby zmienić to zachowanie.**

**P: Czy mogę skopiować wiersze do innego arkusza?**  
**O: Nie bezpośrednio przy użyciu `copyRows`. Zamiast tego skopiuj zakres do obiektu `Range`, a następnie użyj `range.copy(anotherWorksheet.getCells())`.**

**P: Co jeśli docelowy wiersz już zawiera dane?**  
**O: Metoda nadpisuje istniejące wiersze zaczynając od indeksu docelowego. Wyczyść najpierw wiersze docelowe, jeśli chcesz je zachować.**

## Podsumowanie

Teraz wiesz **jak duplikować tabele przestawne** w skoroszycie Excel, używając metody `copyRows` z Aspose.Cells Java.

## Co powinieneś się nauczyć dalej?

Poniższe samouczki obejmują tematy ściśle powiązane, które rozwijają techniki przedstawione w tym przewodniku. Każdy zasób zawiera kompletne działające przykłady kodu z wyjaśnieniami krok po kroku, aby pomóc Ci opanować dodatkowe funkcje API i odkrywać alternatywne podejścia implementacyjne w własnych projektach.

- [Jak skopiować tabelę przestawną w Javie z Aspose.Cells – przewodnik krok po kroku](/cells/english/java/excel-pivot-tables/how-to-copy-pivot-table-in-java-with-aspose-cells-step-by-st/)
- [Jak skopiować tabele przestawne między skoroszytami Excel w Javie](/cells/english/java/excel-pivot-tables/how-to-copy-pivot-tables-between-excel-workbooks-in-java/)
- [Jak tworzyć tabele przestawne w Excelu przy użyciu Aspose.Cells dla Java&#58; Kompletny przewodnik](/cells/english/java/data-analysis/create-pivot-tables-excel-aspose-cells-java/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}