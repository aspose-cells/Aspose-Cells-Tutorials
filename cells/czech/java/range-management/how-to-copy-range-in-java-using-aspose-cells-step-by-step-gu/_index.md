---
category: general
date: 2026-12-28
description: Jak kopírovat oblast v Javě pomocí Aspose.Cells. Naučte se exportovat
  vybrané buňky, kopírovat buňky v Excelu a duplikovat data listu mezi sešity.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to copy range
- export selected cells
- copy excel cells
- copy range between workbooks
- duplicate worksheet data
language: cs
lastmod: 2026-12-28
og_description: Jak zkopírovat oblast v Javě pomocí Aspose.Cells. Tento průvodce vám
  ukáže, jak exportovat vybrané buňky, kopírovat buňky v Excelu a duplikovat data
  listu napříč sešity.
og_image_alt: Screenshot of Java code that copies a range of cells between Excel workbooks
og_title: Jak zkopírovat oblast v Javě – kompletní tutoriál Aspose.Cells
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
title: Jak zkopírovat rozsah v Javě pomocí Aspose.Cells – krok za krokem
url: /cs/java/range-management/how-to-copy-range-in-java-using-aspose-cells-step-by-step-gu/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Jak zkopírovat oblast v Javě pomocí Aspose.Cells – krok za krokem průvodce

Pokud potřebujete **jak zkopírovat oblast** v Java aplikaci, tento tutoriál poskytuje připravené řešení. Uvidíte, jak exportovat vybrané buňky z jednoho sešitu, zkopírovat excelové buňky do jiného souboru a zachovat vzorce i formátování.

Příklad funguje s Aspose.Cells pro Java 23.12, nejnovějším stabilním vydáním. Není vyžadována žádná další knihovna třetí strany a kód běží na libovolném runtime Java 11+.

## Požadavky

* Nainstalovaná Java 11 nebo novější.
* Maven 3.6+ (nebo jiný nástroj pro sestavování) pro správu závislostí.
* IDE jako IntelliJ IDEA nebo Eclipse – jakýkoli editor, který dokáže kompilovat Java kód, funguje.

Přidejte závislost Aspose.Cells do svého `pom.xml`:

```xml
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-cells</artifactId>
    <version>23.12</version>
    <classifier>jdk17</classifier> <!-- use jdk11 if you run on Java 11 -->
</dependency>
```

> **Tip:** Pokud dáváte přednost Gradlu, ekvivalentní záznam je `implementation "com.aspose:aspose-cells:23.12"`.

## Jak zkopírovat oblast v Javě (hlavní kroky)

Proces se skládá ze tří logických fází:

1. Načíst zdrojový sešit.
2. Definovat a zkopírovat požadovanou oblast.
3. Uložit cílový sešit.

Každá fáze je zabalena do vlastní metody, takže můžete logiku znovu použít ve větších projektech.

### Krok 1: Načíst zdrojový sešit

```java
import com.aspose.cells.*;

public class RangeCopyDemo {

    private static Workbook loadSource(String path) throws Exception {
        // Loads the source Excel file from the given file system location.
        return new Workbook(path);
    }
}
```

*Proč je to důležité*: Načtení sešitu vytvoří v‑paměti reprezentaci všech listů, stylů a vzorců. Aspose.Cells soubor načte jednou, takže následné operace jsou rychlé.

### Krok 2: Definovat oblast, kterou chcete exportovat vybrané buňky

```java
private static Range getSourceRange(Workbook source, String address) {
    // Access the first worksheet (index 0) – adjust if you need a different sheet.
    Worksheet sheet = source.getWorksheets().get(0);
    // Create a Range object that covers the address you specify.
    return sheet.getCells().createRange(address);
}
```

Můžete zadat libovolnou adresu ve stylu A1, například `"A1:G20"` nebo `"B2:D5"`. Metoda funguje pro **copy excel cells**, které obsahují vzorce, sloučené oblasti nebo kontingenční tabulky, a zachovává podkladové datové struktury.

### Krok 3: Zkopírovat oblast do nového sešitu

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

Metoda `copyRange` kopíruje **duplicate worksheet data**, včetně hodnot buněk, vzorců, formátování a komentářů. Pokud zdrojová oblast obsahuje kontingenční tabulku, přenese se také pivot cache, což umožní cílovému sešitu správně přepočítat.

### Krok 4: Uložit cílový sešit

```java
private static void saveDestination(Workbook dest, String outPath) throws Exception {
    // Saves the workbook in XLSX format. You can change the format by using a different extension.
    dest.save(outPath);
}
```

### Kompletní funkční příklad

Poskládáním částí dohromady získáte stručný program, který demonstruje **copy range between workbooks**:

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

**Očekávaný výstup**

Spuštěním programu se vypíše:

```
Range copied successfully to YOUR_DIRECTORY/copied.xlsx
```

Soubor `copied.xlsx` nyní obsahuje list pojmenovaný **Copy** s přesnými daty, formátováním a vzorci, které byly přítomny v původním bloku `"A1:G20"` souboru `source.xlsx`.

## Řešení běžných variant a okrajových případů

### Kopírování sloučených buněk

Sloučené buňky jsou součástí metadat oblasti. Volání `copyRange` automaticky reprodukuje informace o sloučení. Pokud je později potřebujete rozdělit, zavolejte `destSheet.getCells().unmerge()` na příslušné oblasti.

### Zachování podmíněného formátování

Pravidla podmíněného formátování připojená ke zdrojové oblasti jsou přenesena s operací kopírování. Není potřeba žádný další kód, ale mějte na paměti, že pravidla odkazující na externí oblasti mohou po kopírování vyžadovat úpravu.

### Práce s velkými soubory

Když kopírujete oblasti ze sešitů větších než 100 MB, zvažte povolení **memory‑optimized loading**:

```java
LoadOptions opts = new LoadOptions(LoadOptions.XLSX);
opts.setMemorySetting(LoadOptions.MemorySetting.MEMORY_PREFERENCE);
Workbook largeWorkbook = new Workbook("bigfile.xlsx", opts);
```

### Kopírování mezi různými formáty souborů

Aspose.Cells podporuje XLS, XLSX, CSV a ODS. Stejný kód funguje; stačí změnit přípony souborů v volání `save`. Pro výstup CSV použijte `dest.save("out.csv", SaveFormat.CSV);`.

## Často kladené otázky

**Q: Mohu zkopírovat oblast, která přesahuje více listů?**  
A: `copyRange` funguje na jednom listu najednou. Pro kopírování napříč listy opakujte proces pro každý list a podle toho upravte cílovou adresu.

**Q: Co když cílový sešit již obsahuje data?**  
A: Metoda `copyRange` přepíše všechny existující buňky v cílové oblasti. Pokud potřebujete zachovat existující data, zvolte cílovou adresu, která se nepřekrývá s vyplněnými buňkami.

**Q: Zachovává tento přístup grafické objekty propojené se zkopírovanými buňkami?**  
A: Grafy nejsou kopírovány metodou `copyRange`. Pro duplikaci grafů musíte zkopírovat celý list (`sourceWorksheet.copy(destinationWorksheet)`) nebo graf vytvořit programově.

## Shrnutí

Nyní víte **jak zkopírovat oblast** v Javě s Aspose.Cells, jak **exportovat vybrané buňky**, jak **copy excel cells** při zachování vzorců a formátování, a jak **duplicate worksheet data** mezi sešity. Kompletní, spustitelný příklad můžete vložit do libovolného Java projektu.

## Další kroky

* Prozkoumejte **copy range between workbooks** pro celé listy pomocí `sourceWorksheet.copy(destinationWorksheet)`.
* Zkuste exportovat zkopírovanou oblast do CSV nebo PDF pomocí `SaveFormat.CSV` nebo `SaveFormat.PDF`.
* Integrovat tuto logiku do webové služby, která přijímá nahraný Excel soubor a vrací filtrovaný sešit.

Neváhejte experimentovat s různými adresami oblastí, formáty sešitů a strategiemi pro zpracování chyb. Pokud narazíte na scénář, který zde není pokryt, referenční dokumentace Aspose.Cells API poskytuje podrobné pokyny pro pokročilé možnosti kopírování. Šťastné programování!

## Co byste se měli naučit dál?

Následující tutoriály pokrývají úzce související témata, která staví na technikách předvedených v tomto průvodci. Každý zdroj obsahuje kompletní funkční ukázky kódu s podrobnými vysvětleními krok za krokem, aby vám pomohly zvládnout další funkce API a prozkoumat alternativní přístupy k implementaci ve vašich projektech.

- [Jak zkopírovat buňky mezi Excel sešity v Javě](/cells/english/java/workbook-operations/how-to-copy-cells-between-excel-workbooks-in-java/)
- [Vytvořit nový list a zkopírovat Excel oblast pomocí Aspose.Cells](/cells/english/java/range-management/create-new-worksheet-and-copy-excel-range-with-aspose-cells/)
- [Jak exportovat Excel oblast jako obrázek v Javě s Aspose.Cells](/cells/english/java/images-shapes/how-to-export-excel-range-as-image-in-java-with-aspose-cells/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}