---
category: general
date: 2027-01-01
description: Jak kopiować tabele przestawne w Javie przy użyciu Aspose.Cells. Dowiedz
  się, jak duplikować tabele przestawne, definiować zakres tabeli przestawnej i kopiować
  zakres między skoroszytami.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to copy pivot
- duplicate pivot table
- duplicate excel pivot
- define pivot table range
- copy range between workbooks
language: pl
lastmod: 2027-01-01
og_description: Jak kopiować tabele przestawne w Javie przy użyciu Aspose.Cells. Ten
  przewodnik pokazuje, jak duplikować tabele przestawne, definiować zakres tabeli
  przestawnej oraz kopiować zakres między skoroszytami.
og_image_alt: Screenshot showing how to copy pivot tables between Excel workbooks
  in Java
og_title: Jak kopiować tabele przestawne między skoroszytami Excela w Javie
schemas:
- author: Aspose
  dateModified: '2027-01-01'
  description: How to copy pivot tables in Java using Aspose.Cells. Learn to duplicate
    pivot tables, define pivot table range, and copy range between workbooks.
  headline: How to copy pivot tables between Excel workbooks in Java
  type: TechArticle
- description: How to copy pivot tables in Java using Aspose.Cells. Learn to duplicate
    pivot tables, define pivot table range, and copy range between workbooks.
  name: How to copy pivot tables between Excel workbooks in Java
  steps:
  - name: '**Loads** the source file (`source.xlsx`).'
    text: '**Loads** the source file (`source.xlsx`).'
  - name: '**Defines** the exact area that holds the pivot (`A1:G20`).'
    text: '**Defines** the exact area that holds the pivot (`A1:G20`).'
  - name: '**Creates** a brand‑new workbook to avoid cache collisions.'
    text: '**Creates** a brand‑new workbook to avoid cache collisions.'
  - name: '**Copies** the range from source to destination, preserving the pivot definition.'
    text: '**Copies** the range from source to destination, preserving the pivot definition.'
  - name: '**Saves** the result as `dest.xlsx`.'
    text: '**Saves** the result as `dest.xlsx`.'
  type: HowTo
tags:
- Java
- Aspose.Cells
- Excel automation
- Pivot tables
title: Jak kopiować tabele przestawne między skoroszytami Excela w Javie
url: /pl/java/excel-pivot-tables/how-to-copy-pivot-tables-between-excel-workbooks-in-java/
---

# Jak skopiować tabele przestawne między skoroszytami Excel w Javie

Jeśli potrzebujesz **jak skopiować przestawną** tabelę z jednego skoroszytu do drugiego, ten przewodnik dostarcza kompletną, gotową‑do‑uruchomienia rozwiązanie. Niezależnie od tego, czy budujesz silnik raportowy, czy automatyzujesz konsolidację danych, zobaczysz dokładnie, jak zduplikować tabelę przestawną bez utraty jej definicji ani formatowania.

Kopiowanie tabeli przestawnej to nie tylko przenoszenie surowych komórek; musisz zachować pamięć podręczną przestawnej oraz bazowy zakres. W poniższych krokach **zduplikujemy obiekty tabeli przestawnej**, **zdefiniujemy zakres tabeli przestawnej** oraz **skopiujemy zakres między skoroszytami** przy użyciu biblioteki Aspose.Cells for Java.

## Czego będziesz potrzebować

- Java 17 lub nowsza (kod kompiluje się również z JDK 8+)
- Aspose.Cells for Java (wersja 23.10 lub późniejsza) – dodaj zależność Maven pokazaną w pierwszym bloku kodu
- Dwa pliki Excel: skoroszyt źródłowy zawierający tabelę przestawną oraz pusty skoroszyt docelowy (tutorial tworzy docelowy automatycznie)

## Krok 1: Dodaj Aspose.Cells do projektu

```xml
<!-- pom.xml -->
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-cells</artifactId>
    <version>23.10</version>
</dependency>
```

Dodanie zależności udostępnia klasy `Workbook`, `Worksheet` i `Range`. Po zakończeniu budowania możesz rozpocząć pisanie kodu Java, który **jak skopiować przestawną** dane.

## Krok 2: Załaduj skoroszyt źródłowy i zlokalizuj zakres tabeli przestawnej

```java
import com.aspose.cells.*;

public class PivotCopyDemo {
    public static void main(String[] args) throws Exception {

        // Load the source workbook that already contains a pivot table
        Workbook sourceWorkbook = new Workbook("YOUR_DIRECTORY/source.xlsx");

        // Get the first worksheet (adjust the index if your pivot lives elsewhere)
        Worksheet sourceWorksheet = sourceWorkbook.getWorksheets().get(0);

        // Define the range that encloses the entire pivot table.
        // This is the essential part of "define pivot table range".
        Range pivotRange = sourceWorksheet.getCells().createRange("A1:G20");

        // -------------------------------------------------------------
        // From here we will duplicate the pivot table into a new workbook.
        // -------------------------------------------------------------
```

**Dlaczego definiujemy zakres**: Aspose.Cells traktuje tabelę przestawną jako grupę komórek. Tworząc explicite `Range`, które obejmuje przestawną, zapewniamy, że pamięć podręczna i ustawienia pól podróżują razem z danymi. Pominięcie tego kroku często skutkuje zwykłą kopią wartości, co podważa sens operacji **duplicate excel pivot**.

## Krok 3: Utwórz skoroszyt docelowy

```java
        // Create an empty workbook that will receive the copied pivot
        Workbook destinationWorkbook = new Workbook();
        Worksheet destinationWorksheet = destinationWorkbook.getWorksheets().get(0);
```

Utworzenie nowego skoroszytu zapewnia, że docelowy nie zawiera już konfliktującej pamięci podręcznej przestawnej. To najbezpieczniejszy sposób na **duplicate pivot table** obiekty.

## Krok 4: Skopiuj zdefiniowany zakres – sedno „copy range between workbooks”

```java
        // Perform the actual copy. The source range includes the pivot definition.
        destinationWorksheet.getCells().copyRange(
                pivotRange,
                destinationWorksheet.getCells().createRange("A1")
        );

        // Save the new workbook
        destinationWorkbook.save("YOUR_DIRECTORY/dest.xlsx");
    }
}
```

Metoda `copyRange` kopiuje wszystko wewnątrz `pivotRange`, w tym pamięć podręczną przestawnej, ustawienia pól oraz formatowanie. Po tym wywołaniu skoroszyt docelowy zawiera **duplicate excel pivot**, który zachowuje się dokładnie tak jak oryginał.

### Co robi kod, krok po kroku

1. **Ładuje** plik źródłowy (`source.xlsx`).  
2. **Definiuje** dokładny obszar, w którym znajduje się przestawna (`A1:G20`).  
3. **Tworzy** zupełnie nowy skoroszyt, aby uniknąć kolizji pamięci podręcznej.  
4. **Kopiuje** zakres ze źródła do docelowego, zachowując definicję przestawnej.  
5. **Zapisuje** wynik jako `dest.xlsx`.

## Krok 5: Zweryfikuj zduplikowaną przestawną

Otwórz `dest.xlsx` w Excelu:

- Tabela przestawna pojawia się w komórce `A1` pierwszego arkusza.  
- Odświeżenie przestawnej pokazuje ten sam źródłowy zestaw danych, co oryginał.  
- Formatowanie (szerokości kolumn, formaty liczb) jest nienaruszone.

Jeśli musisz skopiować wiele przestawnych, powtórz **Krok 2** z odpowiednimi adresami zakresów i wywołaj `copyRange` dla każdej z nich.

## Obsługa typowych przypadków brzegowych

| Sytuacja | Jak sobie radzić |
|-----------|-------------------|
| **Przestawna używa zewnętrznego źródła danych** | Po skopiowaniu wywołaj `pivotTable.refresh()`, aby przywrócić połączenie, lub ręcznie ustaw źródło danych za pomocą `pivotTable.setDataSource("Sheet1!A1:D100")`. |
| **Wiele arkuszy zawiera powiązane przestawne** | Utwórz arkusz docelowy dla każdego arkusza źródłowego, a następnie skopiuj zakres do odpowiadającego arkusza. |
| **Zachowanie slicerów lub timeline** | Slicery są oddzielnymi obiektami; skopiuj je przy pomocy `destinationWorksheet.getShapes().addCopy(sourceWorksheet.getShapes().get(i))`. |
| **Duże skoroszyty ( > 10 MB )** | Użyj `WorkbookSettings.setMemorySetting(MemorySetting.MEMORY_PREFERENCE)` przed załadowaniem, aby zmniejszyć obciążenie pamięci. |

Te warianty utrzymują Twoją logikę **duplicate excel pivot** odporną na realne scenariusze.

## Pro tip: Używaj nazwanych zakresów dla przyszłej elastyczności kopiowania

Zamiast twardo kodować `"A1:G20"`, zdefiniuj nazwany zakres w skoroszycie źródłowym (np. `PivotArea`). Następnie pobierz go tak:

```java
Name pivotName = sourceWorkbook.getWorksheets().getNames().get("PivotArea");
Range pivotRange = pivotName.getRange();
```

Nazwane zakresy automatycznie dopasowują się, jeśli przestawna się rozrośnie, więc Twój skrypt **jak skopiować przestawną** pozostaje ważny bez zmian w kodzie.

## Pełny, gotowy do uruchomienia przykład

```java
import com.aspose.cells.*;

public class PivotCopyDemo {
    public static void main(String[] args) throws Exception {

        // 1️⃣ Load the source workbook containing the pivot table
        Workbook sourceWorkbook = new Workbook("YOUR_DIRECTORY/source.xlsx");
        Worksheet sourceWorksheet = sourceWorkbook.getWorksheets().get(0);

        // 2️⃣ Define the range that includes the pivot table (define pivot table range)
        Range pivotRange = sourceWorksheet.getCells().createRange("A1:G20");

        // 3️⃣ Create a fresh destination workbook
        Workbook destinationWorkbook = new Workbook();
        Worksheet destinationWorksheet = destinationWorkbook.getWorksheets().get(0);

        // 4️⃣ Copy the defined range – this is the core of copy range between workbooks
        destinationWorksheet.getCells().copyRange(
                pivotRange,
                destinationWorksheet.getCells().createRange("A1")
        );

        // 5️⃣ Save the result
        destinationWorkbook.save("YOUR_DIRECTORY/dest.xlsx");

        System.out.println("Pivot table successfully duplicated!");
    }
}
```

Uruchomienie programu wypisuje *„Pivot table successfully duplicated!”* i tworzy `dest.xlsx` z dokładną kopią oryginalnej przestawnej. Ten kompletny fragment spełnia wymaganie **jak skopiować przestawną** bez potrzeby dodatkowych skryptów.

## Zakończenie

Teraz wiesz **jak skopiować tabele przestawne** między skoroszytami Excel w Javie. Poprzez **definiowanie zakresu tabeli przestawnej**, użycie **copy range between workbooks** oraz zapisanie wyniku, uzyskujesz niezawodny **duplicate pivot table** workflow. Od tego momentu możesz:

- Rozszerzyć skrypt o obsługę wielu przestawnych lub arkuszy.  
- Dodać kopiowanie slicerów dla większej interaktywności.  
- Zautomatyzować proces w zadaniu wsadowym, które konsoliduje dziesiątki raportów.

Śmiało eksperymentuj z omówionymi wariantami i podziel się swoimi historiami sukcesu w komentarzach. Szczęśliwego kodowania!

## Co powinieneś nauczyć się dalej?

Poniższe tutoriale obejmują ściśle powiązane tematy, które rozwijają techniki przedstawione w tym przewodniku. Każdy zasób zawiera kompletne działające przykłady kodu z wyjaśnieniami krok po kroku, aby pomóc Ci opanować dodatkowe funkcje API i odkrywać alternatywne podejścia implementacyjne w własnych projektach.

- [Copy Pivot Table Between Workbooks – Step‑by‑Step Java Guide](/cells/english/java/excel-pivot-tables/copy-pivot-table-between-workbooks-step-by-step-java-guide/)
- [How to duplicate pivot tables using Aspose.Cells Java](/cells/english/java/excel-pivot-tables/how-to-duplicate-pivot-tables-using-aspose-cells-java/)
- [How to copy a pivot table between worksheets in Java](/cells/english/java/excel-pivot-tables/how-to-copy-a-pivot-table-between-worksheets-in-java/)