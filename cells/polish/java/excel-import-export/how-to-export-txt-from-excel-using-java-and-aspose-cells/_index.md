---
category: general
date: 2026-11-28
description: Jak wyeksportować plik txt z Excela przy użyciu Aspose.Cells. Dowiedz
  się, jak ustawić znaczące cyfry, zachować znaczące cyfry i zapisać skoroszyt jako
  txt w kilku krokach.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to export txt
- set significant digits
- keep significant digits
- export excel to txt
- save workbook as txt
language: pl
lastmod: 2026-11-28
og_description: Jak wyeksportować plik txt z Excela przy użyciu Aspose.Cells. Ten
  przewodnik pokazuje, jak ustawić znaczące cyfry, zachować znaczące cyfry i efektywnie
  zapisać skoroszyt jako txt.
og_image_alt: Screenshot of Java code that demonstrates how to export txt from Excel
  while preserving significant digits
og_title: Jak wyeksportować plik txt z Excela przy użyciu Javy – pełny przewodnik
  krok po kroku
schemas:
- author: Aspose
  dateModified: '2026-11-28'
  description: How to export txt from Excel with Aspose.Cells. Learn to set significant
    digits, keep significant digits, and save workbook as txt in a few steps.
  headline: How to export txt from Excel using Java and Aspose.Cells
  type: TechArticle
- description: How to export txt from Excel with Aspose.Cells. Learn to set significant
    digits, keep significant digits, and save workbook as txt in a few steps.
  name: How to export txt from Excel using Java and Aspose.Cells
  steps:
  - name: Expected output
    text: 'After execution, open `output/SigDigits.txt`. You should see:'
  - name: Exporting an entire range
    text: If you need to **export excel to txt** for a specific range rather than
      the whole sheet, set the `setRange` property on `TxtSaveOptions`.
  - name: Using a custom delimiter
    text: 'By default Aspose.Cells separates columns with a tab character. To change
      the delimiter (e.g., to a comma), use:'
  - name: Handling empty cells
    text: 'Empty cells are written as empty strings. If you prefer a placeholder such
      as `NULL`, configure:'
  - name: Large workbooks
    text: 'When dealing with worksheets that contain millions of rows, enable streaming
      to reduce memory consumption:'
  type: HowTo
tags:
- Aspose.Cells
- Java
- TXT export
- Excel automation
title: Jak wyeksportować txt z Excela przy użyciu Javy i Aspose.Cells
url: /pl/java/excel-import-export/how-to-export-txt-from-excel-using-java-and-aspose-cells/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Jak wyeksportować txt z Excela przy użyciu Javy i Aspose.Cells

Jeśli potrzebujesz **jak wyeksportować txt** z skoroszytu Excel, ten przewodnik zapewnia pełne rozwiązanie. Zobaczysz, jak ustawić znaczące cyfry, zachować znaczące cyfry oraz ostatecznie zapisać skoroszyt jako txt przy użyciu kilku linii kodu Java.

Eksportowanie danych do plików tekstowych jest częstym wymogiem w przepływach danych, systemach legacy lub prostych raportach. Poniższy przykład używa biblioteki Aspose.Cells for Java, która oferuje precyzyjną kontrolę nad procesem konwersji do TXT. Po zakończeniu tego samouczka będziesz mieć działający program, który tworzy plik Excel, formatuje wartości liczbowe z określoną liczbą znaczących cyfr i zapisuje wynik do pliku TXT.

## Wymagania wstępne

* Java Development Kit 17 (lub nowszy) zainstalowany.
* Maven lub Gradle do zarządzania zależnościami.
* Aktywna licencja Aspose.Cells for Java (bezpłatna wersja próbna działa w ocenie).
* Podstawowa znajomość składni Java oraz struktury projektu Maven.

## Krok 1: Konfiguracja projektu Maven

Utwórz nowy projekt Maven lub dodaj zależność Aspose.Cells do istniejącego projektu.

```xml
<!-- pom.xml snippet -->
<dependencies>
    <dependency>
        <groupId>com.aspose</groupId>
        <artifactId>aspose-cells</artifactId>
        <version>24.10</version> <!-- Use the latest stable version -->
    </dependency>
</dependencies>
```

Dodanie zależności pobiera bibliotekę oraz jej transitive JAR‑y, dzięki czemu możesz używać API bez ręcznego zarządzania plikami JAR.

## Krok 2: Utwórz skoroszyt i zapisz małą wartość numeryczną

Pierwszy blok kodu tworzy nowy obiekt `Workbook`, uzyskuje dostęp do domyślnego arkusza i wpisuje małą liczbę do komórki **A1**. Wartość ta pokaże, jak opcja **ustaw znaczące cyfry** wpływa na wynik.

```java
import com.aspose.cells.*;

public class TxtExportDemo {
    public static void main(String[] args) throws Exception {
        // Create a new workbook and get the first worksheet
        Workbook workbook = new Workbook();
        Worksheet sheet = workbook.getWorksheets().get(0);

        // Put a small numeric value into cell A1
        Cell cell = sheet.getCells().get("A1");
        cell.putValue(0.000123456789);
```

Metoda `putValue` zapisuje surową liczbę podwójnej precyzji. W tym momencie skoroszyt istnieje wyłącznie w pamięci.

## Krok 3: Skonfiguruj opcje zapisu TXT, aby zachować znaczące cyfry

Aspose.Cells udostępnia klasę `TxtSaveOptions`, która pozwala kontrolować sposób zapisu liczb do pliku tekstowego. Metoda `setSignificantDigitsCount` instruuje eksporter, aby **zachować znaczące cyfry** zamiast używać stałego formatu dziesiętnego.

```java
        // Configure TXT save options
        TxtSaveOptions txtOptions = new TxtSaveOptions();
        // Retain 5 significant digits when exporting
        txtOptions.setSignificantDigitsCount(5); // keep significant digits
```

Ustawienie liczby na `5` oznacza, że wynik będzie zawierał pierwsze pięć nie‑zerowych cyfr oryginalnej wartości, niezależnie od jej wielkości. To jest sedno wymogu **eksportować excel do txt**, gdy precyzja ma znaczenie.

## Krok 4: Zapisz skoroszyt jako txt przy użyciu skonfigurowanych opcji

Teraz wywołujesz metodę `save`, przekazując żądaną ścieżkę pliku oraz instancję `TxtSaveOptions`. Ten krok kończy operację **zapisz skoroszyt jako txt**.

```java
        // Save the workbook as a TXT file
        String outputPath = "output/SigDigits.txt";
        workbook.save(outputPath, txtOptions);
    }
}
```

Uruchomienie programu tworzy plik o nazwie `SigDigits.txt` w folderze `output`. Plik zawiera jedną linię:

```
0.00012346
```

Zauważ, że liczba została zaokrąglona do pięciu znaczących cyfr (`12346`), co odpowiada konfiguracji z **kroku 3**. Jeśli zmienisz `setSignificantDigitsCount` na `3`, plik będzie zawierał `0.000123`.

## Pełny działający przykład

Poniżej znajduje się kompletny plik źródłowy Java, gotowy do kompilacji i uruchomienia. Nie jest wymagana dodatkowa kod.

```java
import com.aspose.cells.*;

public class TxtExportDemo {
    public static void main(String[] args) throws Exception {
        // Step 1: Create a new workbook and access the first worksheet
        Workbook workbook = new Workbook();
        Worksheet sheet = workbook.getWorksheets().get(0);

        // Step 2: Put a small numeric value into cell A1
        Cell cell = sheet.getCells().get("A1");
        cell.putValue(0.000123456789);

        // Step 3: Configure TXT save options to keep a specific number of significant digits
        TxtSaveOptions txtOptions = new TxtSaveOptions();
        txtOptions.setSignificantDigitsCount(5); // retain 5 significant digits

        // Step 4: Save the workbook as a TXT file using the configured options
        workbook.save("output/SigDigits.txt", txtOptions);
    }
}
```

### Oczekiwany wynik

Po wykonaniu otwórz `output/SigDigits.txt`. Powinieneś zobaczyć:

```
0.00012346
```

Plik zawiera wartość liczbową sformatowaną dokładnie pięcioma znaczącymi cyframi, co pokazuje, że funkcja **ustaw znaczące cyfry** działa zgodnie z przeznaczeniem.

## Dlaczego używać znaczących cyfr zamiast stałych miejsc dziesiętnych?

* **Data integrity** – Niektóre zestawy danych naukowych lub finansowych wymagają takiej samej względnej precyzji w wielu rzędach wielkości. Stałe miejsca dziesiętne mogą albo obcinać ważne informacje, albo dodawać niepotrzebne zera na końcu.
* **Compatibility** – Systemy legacy, które konsumują pliki tekstowe, często oczekują liczb w notacji naukowej lub o określonej precyzji. Kontrolowanie znaczących cyfr pozwala spełnić te oczekiwania bez dodatkowego przetwarzania.
* **Readability** – Przy prezentacji danych użytkownikom, mniejsza liczba, ale znacząca cyfry zwiększają przejrzystość.

## Typowe warianty i przypadki brzegowe

### Eksport całego zakresu

Jeśli potrzebujesz **eksportować excel do txt** dla określonego zakresu zamiast całego arkusza, ustaw właściwość `setRange` w `TxtSaveOptions`.

```java
txtOptions.setRange("A1:B10"); // only export cells A1 through B10
```

### Użycie własnego separatora

Domyślnie Aspose.Cells oddziela kolumny znakiem tabulacji. Aby zmienić separator (np. na przecinek), użyj:

```java
txtOptions.setSeparator(',');
```

### Obsługa pustych komórek

Puste komórki są zapisywane jako puste ciągi znaków. Jeśli wolisz placeholder, taki jak `NULL`, skonfiguruj:

```java
txtOptions.setEmptyCellString("NULL");
```

### Duże skoroszyty

Podczas pracy z arkuszami zawierającymi miliony wierszy, włącz streaming, aby zmniejszyć zużycie pamięci:

```java
txtOptions.setEnableMemoryOptimization(true);
```

## Porady profesjonalne

* **Reuse the same `TxtSaveOptions`** object for multiple saves if the formatting rules stay constant. This avoids repeated object creation.
* **Validate the output** by reading the generated TXT file back into a `BufferedReader` and checking the number of digits. Automated tests help guarantee that the **zachować znaczące cyfry** setting never regresses.
* **License placement** – Umieść plik licencji Aspose.Cells (`Aspose.Total.lic`) w katalogu głównym classpath. Wywołaj `License license = new License(); license.setLicense("Aspose.Total.lic");` przed utworzeniem skoroszytu, aby uniknąć znaków wodnych wersji ewaluacyjnej.

## Zakończenie

Teraz wiesz **jak wyeksportować txt** z skoroszytu Excel przy użyciu Javy i Aspose.Cells, jak **ustawić znaczące cyfry**, jak **zachować znaczące cyfry** w wyeksportowanym pliku oraz jak **zapisz skoroszyt jako txt** z pełną kontrolą nad formatem wyjściowym. To podejście działa zarówno dla przykładów jednowierszowych, jak i dużych zestawów danych, dając elastyczność dostosowania procesu eksportu do różnych systemów docelowych.

Następnie zapoznaj się z pokrewnymi tematami, takimi jak **eksportować excel do csv**, **konwertować Excel na JSON przy użyciu Aspose.Cells** lub **zastosować własne formaty liczb przed eksportem**. Każdy z nich opiera się na tym samym API i może dodatkowo usprawnić Twoje przepływy wymiany danych.

Śmiało eksperymentuj z różnymi liczbami cyfr, separatorami i zakresami, aby dopasować je do dokładnych wymagań Twojego projektu. Szczęśliwego kodowania!

## Co powinieneś nauczyć się dalej?

Poniższe samouczki obejmują ściśle powiązane tematy, które rozwijają techniki przedstawione w tym przewodniku. Każdy zasób zawiera kompletne działające przykłady kodu z wyjaśnieniami krok po kroku, aby pomóc Ci opanować dodatkowe funkcje API i odkrywać alternatywne podejścia implementacyjne w własnych projektach.

- [Save Excel as txt – Complete C# Guide to Export Numbers with Significant Digits](/cells/english/net/converting-excel-files-to-other-formats/save-excel-as-txt-complete-c-guide-to-export-numbers-with-si/)
- [How to export Excel to TXT with limited significant digits using Java](/cells/english/java/excel-import-export/how-to-export-excel-to-txt-with-limited-significant-digits-u/)
- [Set Custom Cell Separator – Export Excel Table to TXT](/cells/english/java/excel-import-export/set-custom-cell-separator-export-excel-table-to-txt/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}