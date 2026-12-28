---
category: general
date: 2026-12-28
description: Jak kopiować zakres w Javie przy użyciu Aspose.Cells. Dowiedz się, jak
  eksportować wybrane komórki, kopiować komórki Excel oraz duplikować dane arkusza
  między skoroszytami.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to copy range
- export selected cells
- copy excel cells
- copy range between workbooks
- duplicate worksheet data
language: pl
lastmod: 2026-12-28
og_description: Jak skopiować zakres w Javie przy użyciu Aspose.Cells. Ten przewodnik
  pokazuje, jak eksportować wybrane komórki, kopiować komórki Excela oraz duplikować
  dane arkusza w różnych skoroszytach.
og_image_alt: Screenshot of Java code that copies a range of cells between Excel workbooks
og_title: Jak skopiować zakres w Javie – kompletny poradnik Aspose.Cells
schemas:
- author: Aspose
  dateModified: '2026-12-28'
  description: How to copy range in Java with Aspose.Cells. Learn to export selected
    cells, copy excel cells, and duplicate worksheet data between workbooks.
  headline: How to copy range in Java using Aspose.Cells – step‑by‑step guide
  type: TechArticle
- description: How to copy range in Java with Aspose.Cells. Learn to export selected
    cells, copy excel cells, and duplicate worksheet data between workbooks.
  name: How to copy range in Java using Aspose.Cells – step‑by‑step guide
  steps:
  - name: Load the source workbook
    text: '```java import com.aspose.cells.*;'
  - name: Define the range you want to export selected cells
    text: '```java private static Range getSourceRange(Workbook source, String address)
      { // Access the first worksheet (index 0) – adjust if you need a different sheet.
      Worksheet sheet = source.getWorksheets().get(0); // Create a Range object that
      covers the address you specify. return sheet.getCells().create'
  - name: Copy the range to a new workbook
    text: '```java private static Workbook copyRangeToNewWorkbook(Range sourceRange)
      throws Exception { // Create an empty workbook that will receive the copied
      data. Workbook dest = new Workbook(); // Add a new worksheet named "Copy". The
      default sheet can be removed if you prefer. Worksheet destSheet = dest.'
  - name: Save the destination workbook
    text: '```java private static void saveDestination(Workbook dest, String outPath)
      throws Exception { // Saves the workbook in XLSX format. You can change the
      format by using a different extension. dest.save(outPath); } ```'
  - name: Full working example
    text: 'Putting the pieces together yields a concise program that demonstrates
      **copy range between workbooks**:'
  - name: Copying merged cells
    text: Merged cells are part of the range metadata. The `copyRange` call automatically
      reproduces the merge information. If you later need to unmerge them, call `destSheet.getCells().unmerge()`
      on the relevant area.
  - name: Preserving conditional formatting
    text: Conditional formatting rules attached to the source range travel with the
      copy operation. No extra code is required, but be aware that rules referencing
      external ranges may need adjustment after the copy.
  - name: Working with large files
    text: 'When copying ranges from workbooks larger than 100 MB, consider enabling
      **memory‑optimized loading**:'
  - name: Copying between different file formats
    text: Aspose.Cells supports XLS, XLSX, CSV, and ODS. The same code works; just
      change the file extensions in the `save` call. For CSV output, use `dest.save("out.csv",
      SaveFormat.CSV);`.
  type: HowTo
- questions:
  - answer: '`copyRange` works on a single worksheet at a time. To copy across sheets,
      repeat the process for each sheet and adjust the destination address accordingly.'
    question: Can I copy a range that spans multiple worksheets?
  - answer: The `copyRange` method overwrites any existing cells in the target area.
      If you need to preserve existing data, choose a destination address that does
      not intersect with populated cells.
    question: What if the destination workbook already contains data?
  - answer: 'Charts are not copied by `copyRange`. To duplicate charts, you must copy
      the entire worksheet (`sourceWorksheet.copy(destinationWorksheet)`) or recreate
      the chart programmatically. ## Recap You now know **how to copy range** in Java
      with Aspose.Cells, how to **export selected cells**, how to **copy '
    question: Does this approach keep chart objects linked to the copied cells?
  type: FAQPage
tags:
- Aspose.Cells
- Java
- Excel automation
title: Jak skopiować zakres w Javie przy użyciu Aspose.Cells – przewodnik krok po
  kroku
url: /pl/java/range-management/how-to-copy-range-in-java-using-aspose-cells-step-by-step-gu/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Jak skopiować zakres w Javie przy użyciu Aspose.Cells – przewodnik krok po kroku

Jeśli potrzebujesz **jak skopiować zakres** w aplikacji Java, ten tutorial zapewnia gotowe rozwiązanie. Zobaczysz, jak wyeksportować wybrane komórki z jednego skoroszytu, **skopiować komórki Excel** do innego pliku i zachować formuły oraz formatowanie.

Przykład działa z Aspose.Cells for Java 23.12, najnowszą stabilną wersją. Nie są wymagane dodatkowe biblioteki firm trzecich, a kod działa na dowolnym środowisku uruchomieniowym Java 11+.

## Wymagania wstępne

* Java 11 lub nowsza zainstalowana.
* Maven 3.6+ (lub inne narzędzie budujące) do zarządzania zależnościami.
* IDE, takie jak IntelliJ IDEA lub Eclipse – każdy edytor, który potrafi kompilować kod Java, będzie działał.

Dodaj zależność Aspose.Cells do swojego `pom.xml`:

```xml
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-cells</artifactId>
    <version>23.12</version>
    <classifier>jdk17</classifier> <!-- use jdk11 if you run on Java 11 -->
</dependency>
```

> **Wskazówka:** Jeśli wolisz Gradle, równoważny wpis to `implementation "com.aspose:aspose-cells:23.12"`.

## Jak skopiować zakres w Javie (główne kroki)

Proces składa się z trzech logicznych faz:

1. Załaduj źródłowy skoroszyt.
2. Zdefiniuj i skopiuj żądany zakres.
3. Zapisz docelowy skoroszyt.

Każda faza jest opakowana w osobną metodę, aby można było ponownie wykorzystać logikę w większych projektach.

### Krok 1: Załaduj źródłowy skoroszyt

```java
import com.aspose.cells.*;

public class RangeCopyDemo {

    private static Workbook loadSource(String path) throws Exception {
        // Loads the source Excel file from the given file system location.
        return new Workbook(path);
    }
}
```

*Dlaczego to ważne*: Ładowanie skoroszytu tworzy w‑pamięci reprezentację wszystkich arkuszy, stylów i formuł. Aspose.Cells parsuje plik raz, więc kolejne operacje są szybkie.

### Krok 2: Zdefiniuj zakres, który chcesz wyeksportować wybrane komórki

```java
private static Range getSourceRange(Workbook source, String address) {
    // Access the first worksheet (index 0) – adjust if you need a different sheet.
    Worksheet sheet = source.getWorksheets().get(0);
    // Create a Range object that covers the address you specify.
    return sheet.getCells().createRange(address);
}
```

Możesz podać dowolny adres w stylu A1, na przykład `"A1:G20"` lub `"B2:D5"`. Metoda działa dla **skopiować komórki Excel**, które zawierają formuły, scalone regiony lub tabele przestawne, zachowując podstawowe struktury danych.

### Krok 3: Skopiuj zakres do nowego skoroszytu

```java
private static Workbook copyRangeToNewWorkbook(Range sourceRange) throws Exception {
    // Create an empty workbook that will receive the copied data.
    Workbook dest = new Workbook();
    // Add a new worksheet named "Copy". The default sheet can be removed if you prefer.
    Worksheet destSheet = dest.getWorksheets().add("Copy");
    // Perform the actual copy. The destination address "A1" marks the top‑left corner.
    destSheet.getCells().copyRange(sourceRange, "A1");
    return dest;
}
```

Metoda `copyRange` kopiuje **zduplikowane dane arkusza** w tym wartości komórek, formuły, formatowanie i komentarze. Jeśli zakres źródłowy zawiera tabelę przestawną, pamięć podręczna przestawnej jest również przenoszona, umożliwiając prawidłowe przeliczenie docelowego skoroszytu.

### Krok 4: Zapisz docelowy skoroszyt

```java
private static void saveDestination(Workbook dest, String outPath) throws Exception {
    // Saves the workbook in XLSX format. You can change the format by using a different extension.
    dest.save(outPath);
}
```

### Pełny działający przykład

Połączenie elementów daje zwięzły program, który demonstruje **kopiowanie zakresu między skoroszytami**:

```java
import com.aspose.cells.*;

public class RangeCopyDemo {

    public static void main(String[] args) throws Exception {
        // Adjust these paths to match your environment.
        String sourcePath = "YOUR_DIRECTORY/source.xlsx";
        String destinationPath = "YOUR_DIRECTORY/copied.xlsx";

        // 1. Load the source workbook.
        Workbook sourceWorkbook = loadSource(sourcePath);

        // 2. Define the range you want to copy (including any pivot tables).
        Range sourceRange = getSourceRange(sourceWorkbook, "A1:G20");

        // 3. Copy the range into a new workbook.
        Workbook destinationWorkbook = copyRangeToNewWorkbook(sourceRange);

        // 4. Save the result.
        saveDestination(destinationWorkbook, destinationPath);

        System.out.println("Range copied successfully to " + destinationPath);
    }

    private static Workbook loadSource(String path) throws Exception {
        return new Workbook(path);
    }

    private static Range getSourceRange(Workbook source, String address) {
        Worksheet sheet = source.getWorksheets().get(0);
        return sheet.getCells().createRange(address);
    }

    private static Workbook copyRangeToNewWorkbook(Range sourceRange) throws Exception {
        Workbook dest = new Workbook();
        Worksheet destSheet = dest.getWorksheets().add("Copy");
        destSheet.getCells().copyRange(sourceRange, "A1");
        return dest;
    }

    private static void saveDestination(Workbook dest, String outPath) throws Exception {
        dest.save(outPath);
    }
}
```

**Oczekiwany wynik**

Running the program prints:

```
Range copied successfully to YOUR_DIRECTORY/copied.xlsx
```

Plik `copied.xlsx` zawiera teraz arkusz o nazwie **Copy** z dokładnymi danymi, formatowaniem i formułami, które były obecne w oryginalnym bloku `"A1:G20"` pliku `source.xlsx`.

## Obsługa typowych wariantów i przypadków brzegowych

### Kopiowanie scalonych komórek

Scalone komórki są częścią metadanych zakresu. Wywołanie `copyRange` automatycznie odtwarza informacje o scalaniu. Jeśli później będziesz potrzebować ich rozdzielić, wywołaj `destSheet.getCells().unmerge()` na odpowiednim obszarze.

### Zachowanie formatowania warunkowego

Reguły formatowania warunkowego dołączone do zakresu źródłowego przenoszone są wraz z operacją kopiowania. Nie wymaga dodatkowego kodu, ale pamiętaj, że reguły odwołujące się do zewnętrznych zakresów mogą wymagać korekty po kopiowaniu.

### Praca z dużymi plikami

Podczas kopiowania zakresów z skoroszytów większych niż 100 MB, rozważ włączenie **ładowania zoptymalizowanego pod kątem pamięci**:

```java
LoadOptions opts = new LoadOptions(LoadOptions.XLSX);
opts.setMemorySetting(LoadOptions.MemorySetting.MEMORY_PREFERENCE);
Workbook largeWorkbook = new Workbook("bigfile.xlsx", opts);
```

### Kopiowanie między różnymi formatami plików

Aspose.Cells obsługuje XLS, XLSX, CSV i ODS. Ten sam kod działa; wystarczy zmienić rozszerzenia plików w wywołaniu `save`. Dla wyjścia CSV użyj `dest.save("out.csv", SaveFormat.CSV);`.

## Najczęściej zadawane pytania

**P: Czy mogę skopiować zakres obejmujący wiele arkuszy?**  
O: `copyRange` działa na jednym arkuszu naraz. Aby kopiować między arkuszami, powtórz proces dla każdego arkusza i odpowiednio dostosuj adres docelowy.

**P: Co jeśli docelowy skoroszyt już zawiera dane?**  
O: Metoda `copyRange` nadpisuje wszystkie istniejące komórki w docelowym obszarze. Jeśli musisz zachować istniejące dane, wybierz adres docelowy, który nie pokrywa się z wypełnionymi komórkami.

**P: Czy to podejście zachowuje obiekty wykresów powiązane ze skopiowanymi komórkami?**  
O: Wykresy nie są kopiowane przez `copyRange`. Aby zduplikować wykresy, musisz skopiować cały arkusz (`sourceWorksheet.copy(destinationWorksheet)`) lub odtworzyć wykres programowo.

## Podsumowanie

Teraz wiesz, **jak skopiować zakres** w Javie z Aspose.Cells, jak **wyeksportować wybrane komórki**, jak **skopiować komórki Excel** zachowując formuły i formatowanie oraz jak **zduplikować dane arkusza** między skoroszytami. Pełny, działający przykład można wkleić do dowolnego projektu Java.

## Kolejne kroki

* Zbadaj **kopiowanie zakresu między skoroszytami** dla całych arkuszy używając `sourceWorksheet.copy(destinationWorksheet)`.
* Spróbuj wyeksportować skopiowany zakres do CSV lub PDF przy użyciu `SaveFormat.CSV` lub `SaveFormat.PDF`.
* Zintegruj tę logikę w usłudze sieciowej, która przyjmuje przesłany plik Excel i zwraca przefiltrowany skoroszyt.

Śmiało eksperymentuj z różnymi adresami zakresów, formatami skoroszytów i strategiami obsługi błędów. Jeśli napotkasz scenariusz nieobjęty w tym przewodniku, odniesienie API Aspose.Cells dostarcza szczegółowych wskazówek dotyczących zaawansowanych opcji kopiowania. Szczęśliwego kodowania!

## Co powinieneś nauczyć się dalej?

Poniższe tutoriale obejmują tematy ściśle powiązane, które rozwijają techniki przedstawione w tym przewodniku. Każdy zasób zawiera kompletne działające przykłady kodu z wyjaśnieniami krok po kroku, aby pomóc Ci opanować dodatkowe funkcje API i odkrywać alternatywne podejścia implementacyjne w własnych projektach.

- [Jak skopiować komórki między skoroszytami Excel w Javie](/cells/english/java/workbook-operations/how-to-copy-cells-between-excel-workbooks-in-java/)
- [Utwórz nowy arkusz i skopiuj zakres Excel przy użyciu Aspose.Cells](/cells/english/java/range-management/create-new-worksheet-and-copy-excel-range-with-aspose-cells/)
- [Jak wyeksportować zakres Excel jako obraz w Javie przy użyciu Aspose.Cells](/cells/english/java/images-shapes/how-to-export-excel-range-as-image-in-java-with-aspose-cells/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}