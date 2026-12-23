---
category: general
date: 2026-12-20
description: Użyj funkcji EXPAND w Excelu z Javą, aby tworzyć dynamiczne formuły tablicowe
  — przewodnik krok po kroku po automatyzacji Excela.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- use expand function in excel
- Aspose.Cells Java
- Excel dynamic array
- Java Excel automation
- EXPAND formula example
- calculate formulas programmatically
language: pl
lastmod: 2026-12-20
og_description: Użyj funkcji EXPAND w Excelu z Javą, aby tworzyć dynamiczne tablice.
  Poznaj pełny przepływ pracy, od tworzenia skoroszytu po ocenę formuły.
og_image_alt: Screenshot of Java code creating an Excel workbook that uses the EXPAND
  function
og_title: Użyj funkcji EXPAND w Excelu z Javą – kompletny przewodnik programistyczny
schemas:
- author: Aspose
  dateModified: '2026-12-20'
  description: Use expand function in Excel with Java to build dynamic array formulas—step‑by‑step
    guide for Excel automation.
  headline: How to use expand function in Excel with Java and Aspose.Cells
  type: TechArticle
tags:
- Excel
- Java
- Aspose.Cells
title: How to use expand function in Excel with Java and Aspose.Cells
url: /pl/java/formulas-functions/how-to-use-expand-function-in-excel-with-java-and-aspose-cel/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Jak używać funkcji EXPAND w Excelu z Javą i Aspose.Cells

Jeśli potrzebujesz **używać funkcji EXPAND w Excelu** podczas generowania arkuszy kalkulacyjnych z Javy, ten przewodnik pokaże Ci dokładne kroki. Zobaczysz, jak utworzyć skoroszyt, wstawić formułę dynamicznej tablicy `EXPAND`, wymusić obliczenia i odczytać wynik — wszystko przy użyciu Aspose.Cells for Java.

Tutorial obejmuje wszystko, co potrzebne do automatyzacji formuł Excela, dzięki czemu możesz osadzać dynamiczne tablice w raportach, dashboardach lub potokach przetwarzania danych bez ręcznej interwencji.

## Wymagania wstępne

Zanim rozpoczniesz, upewnij się, że masz:

* Java 17 lub nowszą.
* Maven lub Gradle do zarządzania zależnościami.
* Ważną licencję Aspose.Cells for Java (lub wersję ewaluacyjną do testów).
* Podstawową znajomość składni Javy i formuł Excela.

Poniższe sekcje zakładają standardowy projekt Maven.

## Krok 1: Dodaj Aspose.Cells do projektu

Dodaj zależność Aspose.Cells do swojego `pom.xml` (lub odpowiedni wpis w Gradle). Biblioteka dostarcza klasy `Workbook` i `Worksheet` używane później.

```xml
<!-- pom.xml -->
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-cells</artifactId>
    <version>24.9</version> <!-- Use the latest stable version -->
</dependency>
```

> **Pro tip:** Utrzymuj bibliotekę w najnowszej wersji; nowsze wydania dodają wsparcie dla najnowszych funkcji Excela, w tym `EXPAND`.

## Krok 2: Utwórz nowy skoroszyt i wybierz pierwszy arkusz

Pierwsza linia kodu tworzy pusty skoroszyt. Aspose.Cells automatycznie dodaje domyślny arkusz, który pobierasz przy użyciu indeksu 0.

```java
import com.aspose.cells.*;

public class ExpandFunctionDemo {
    public static void main(String[] args) throws Exception {
        // Step 2: Create a new workbook and get the first worksheet
        Workbook workbook = new Workbook();               // creates an empty .xlsx file in memory
        Worksheet worksheet = workbook.getWorksheets().get(0);
```

Tworzenie skoroszytu w pamięci oznacza, że nie dotykasz systemu plików, dopóki nie zapiszesz go jawnie, co przyspiesza testy jednostkowe i przetwarzanie po stronie serwera.

## Krok 3: Wypełnij komórkę źródłową (B1), do której będzie odnosić się funkcja EXPAND

`EXPAND` potrzebuje wartości źródłowej. W tym przykładzie umieszczamy liczbę **42** w komórce **B1**. Możesz zamienić tę wartość na odwołanie do innego zakresu, formuły lub nazwanego zakresu.

```java
        // Populate source cell B1 with a sample value
        worksheet.getCells().get("B1").putValue(42);
```

> **Dlaczego to ważne:** Funkcja `EXPAND` rozszerza *wartość* B1 do większej tablicy; jeśli B1 zawiera formułę zwracającą zakres, `EXPAND` rozpropaguje ten zakres.

## Krok 4: Ustaw formułę EXPAND w A1

Teraz wstawiamy formułę dynamicznej tablicy `EXPAND`. Składnia `=EXPAND(B1,5,3)` mówi Excelowi, aby utworzył tablicę **5 wierszy na 3 kolumny**, powtarzając wartość z B1.

```java
        // Step 4: Set a formula that expands the range of B1 to a 5‑row by 3‑column array
        worksheet.getCells().get("A1").setFormula("=EXPAND(B1,5,3)");
```

Funkcja `EXPAND` jest częścią rodziny dynamicznych tablic Excela wprowadzonej w Office 365. Aspose.Cells w wersji 24.9+ parsuje i ocenia ją bez potrzeby uruchamiania rzeczywistego Excela.

## Krok 5: Wymuś obliczenie wszystkich formuł

Aspose.Cells **nie** oblicza formuł automatycznie po ich ustawieniu. Musisz wywołać silnik obliczeniowy ręcznie.

```java
        // Step 5: Force calculation of all formulas in the workbook
        workbook.calculateFormula();
```

Wywołanie `calculateFormula()` zapewnia, że wynik `EXPAND` zostaje zapisany w komórkach arkusza, co umożliwia dostęp do niego przez API.

## Krok 6: Pobierz wartości rozszerzonej tablicy

Po obliczeniu każda komórka w rozszerzonym obszarze zawiera powtórzoną wartość źródłową. Możesz odczytać dowolną komórkę; w przykładzie odczytujemy lewą górną komórkę **A1**.

```java
        // Step 6: Retrieve and display the result of the formula in A1
        String result = worksheet.getCells().get("A1").getStringValue();
        System.out.println("A1 = " + result); // Expected output: A1 = 42

        // Optionally, iterate over the whole 5x3 block to verify the expansion
        for (int row = 0; row < 5; row++) {
            for (int col = 0; col < 3; col++) {
                String cellRef = new CellArea(row, col).format(new Style()));
                // Simpler: use cell name conversion
                String address = CellsHelper.cellIndexToName(row, col);
                String value = worksheet.getCells().get(address).getStringValue();
                System.out.print(value + "\t");
            }
            System.out.println();
        }
    }
}
```

**Oczekiwany wynik w konsoli**

```
A1 = 42
42	42	42	
42	42	42	
42	42	42	
42	42	42	
42	42	42	
```

Pętla wypisuje całą macierz 5 × 3, potwierdzając, że funkcja `EXPAND` zduplikowała wartość źródłową w żądanych wymiarach.

## Krok 7: Zapisz skoroszyt (opcjonalnie)

Jeśli chcesz przejrzeć plik w Excelu, zapisz go na dysku. Zapisany plik pokaże tę samą rozszerzoną tablicę po otwarciu w najnowszej wersji Excela.

```java
        // Save the workbook for manual inspection
        workbook.save("ExpandFunctionDemo.xlsx");
    }
}
```

Zapisywanie jest opcjonalne w zautomatyzowanych potokach; skoroszyt w pamięci wystarczy do dalszego przetwarzania (np. strumieniowania do klienta webowego).

## Typowe warianty i przypadki brzegowe

| Scenariusz | Jak dostosować kod |
|------------|--------------------|
| **Komórka źródłowa zawiera zakres** | Ustaw `B1` na formułę taką jak `=A10:C12` i zachowaj to samo wywołanie `EXPAND`; wynikowa tablica będzie odpowiadała rozmiarowi zakresu źródłowego przed rozszerzeniem. |
| **Dynamiczna liczba wierszy lub kolumn** | Zastąp liczby stałe odwołaniami do komórek, np. `=EXPAND(B1, D1, E1)`, gdzie `D1` i `E1` zawierają pożądane wymiary. |
| **Użycie nazwanych zakresów** | Zdefiniuj nazwany zakres w skoroszycie (`workbook.getNames().add("Source", "Sheet1!B1")`) i odwołaj się do niego w formule: `=EXPAND(Source,5,3)`. |
| **Duże tablice** | Dla tablic większych niż 10 000 komórek zwiększ budżet pamięci silnika obliczeniowego: `workbook.getSettings().setMemorySetting(MemorySetting.MEMORY_PREFERENCE);`. |
| **Błędy formuły** | Po `calculateFormula()` sprawdź `worksheet.getCells().get("A1").getErrorValue()`, aby wykryć błędy `#VALUE!` lub `#SPILL!`, które mogą wystąpić przy niewystarczającej przestrzeni. |

## Wskazówki dla niezawodnej automatyzacji Excel w Javie

* **Sprawdź wersję Excela** – `EXPAND` działa tylko w Excel 365/2021 lub nowszych. Jeśli docelowi użytkownicy mogą korzystać ze starszych wersji, rozważ ręczną budowę tablicy.
* **Licencja od razu** – Zastosuj licencję Aspose.Cells przed utworzeniem skoroszytu (`License lic = new License(); lic.setLicense("Aspose.Total.Java.lic");`), aby uniknąć znaków wodnych wersji ewaluacyjnej.
* **Bezpieczeństwo wątków** – Każda instancja `Workbook` jest przeznaczona dla jednego wątku. Ponowne użycie obiektu poza tym wątkiem może prowadzić do wyścigów.
* **Wydajność** – Przy przetwarzaniu wielu skoroszytów, ponownie użyj jednego `CalculationEngine` (`workbook.getSettings().setCalculateFormulaEngine(CalculationEngineType.JAVA);`), aby zmniejszyć narzut.

## Podsumowanie

Teraz wiesz, jak **używać funkcji EXPAND w Excelu** z Javy przy pomocy Aspose.Cells. Tutorial przeprowadził Cię przez tworzenie skoroszytu, wstawianie formuły dynamicznej tablicy `EXPAND`, wymuszenie obliczeń i odczyt rozszerzonych wartości. Stosując te kroki, możesz osadzać potężne formuły Excela w dowolnym procesie raportowania lub przetwarzania danych opartym na Javie.

Następnie eksploruj powiązane tematy, takie jak techniki **dynamicznych tablic Excela** (`SEQUENCE`, `FILTER`, `SORT`) oraz głębsze wzorce **automatyzacji Excel w Javie**, np. strumieniowanie dużych zestawów danych lub integrację z Apache POI dla starszych formatów. Eksperymentuj z różnymi zakresami źródłowymi, zmiennymi wymiarami i obsługą błędów, aby opanować automatyzację formuł Excela w Javie.

## Co powinieneś nauczyć się dalej?

Poniższe tutoriale obejmują ściśle powiązane tematy, które rozwijają techniki przedstawione w tym przewodniku. Każdy zasób zawiera kompletne, działające przykłady kodu oraz szczegółowe wyjaśnienia krok po kroku, aby pomóc Ci opanować dodatkowe funkcje API i odkrywać alternatywne podejścia w własnych projektach.

- [Expand Array in Excel with Java – Step‑by‑Step Guide](/cells/english/java/spreadsheet-automation/expand-array-in-excel-with-java-step-by-step-guide/)
- [Dynamic Array Formulas in Java: Create Excel Workbook and Calculate All Formulas](/cells/english/java/calculation-engine/dynamic-array-formulas-in-java-create-excel-workbook-and-cal/)
- [How to Use SEQUENCE in Java Excel Workbook – Step‑by‑Step Guide](/cells/english/java/formulas-functions/how-to-use-sequence-in-java-excel-workbook-step-by-step-guid/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}