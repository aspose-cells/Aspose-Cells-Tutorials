---
category: general
date: 2026-11-28
description: Jak exportovat txt z Excelu pomocí Aspose.Cells. Naučte se nastavit počet
  významných číslic, zachovat je a uložit sešit jako txt během několika kroků.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to export txt
- set significant digits
- keep significant digits
- export excel to txt
- save workbook as txt
language: cs
lastmod: 2026-11-28
og_description: Jak exportovat txt z Excelu pomocí Aspose.Cells. Tento průvodce vám
  ukáže, jak nastavit významné číslice, zachovat významné číslice a efektivně uložit
  sešit jako txt.
og_image_alt: Screenshot of Java code that demonstrates how to export txt from Excel
  while preserving significant digits
og_title: Jak exportovat txt z Excelu pomocí Javy – kompletní průvodce krok za krokem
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
title: Jak exportovat txt z Excelu pomocí Javy a Aspose.Cells
url: /cs/java/excel-import-export/how-to-export-txt-from-excel-using-java-and-aspose-cells/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Jak exportovat txt z Excelu pomocí Javy a Aspose.Cells

Pokud potřebujete **jak exportovat txt** z Excel sešitu, tento průvodce poskytuje kompletní řešení. Ukážeme si, jak nastavit významné číslice, zachovat významné číslice a nakonec uložit sešit jako txt pomocí jen několika řádků kódu v Javě.

Exportování dat do souborů prostého textu je běžnou požadavkem pro datové pipeline, starší systémy nebo jednoduché reportování. Níže uvedený příklad používá knihovnu Aspose.Cells pro Java, která nabízí detailní kontrolu nad procesem konverze do TXT. Na konci tohoto tutoriálu budete mít spustitelný program, který vytvoří Excel soubor, naformátuje číselné hodnoty s konkrétním počtem významných číslic a zapíše výsledek do souboru TXT.

## Požadavky

* Java Development Kit 17 (nebo novější) nainstalovaný.
* Maven nebo Gradle pro správu závislostí.
* Aktivní licence Aspose.Cells pro Java (pro hodnocení stačí bezplatná zkušební verze).
* Základní znalost syntaxe Javy a struktury Maven projektu.

## Krok 1: Nastavení Maven projektu

Vytvořte nový Maven projekt nebo přidejte závislost Aspose.Cells do existujícího.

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

Přidání závislosti stáhne knihovnu a její transitivní JAR soubory, takže můžete API používat bez ručního manipulování s JAR soubory.

## Krok 2: Vytvoření sešitu a zápis malé číselné hodnoty

První blok kódu vytvoří nový objekt `Workbook`, přistoupí k výchozímu listu a vloží malý počet do buňky **A1**. Tato hodnota ukáže, jak volba **set significant digits** ovlivňuje výstup.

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

Metoda `putValue` uloží surové číslo s dvojitou přesností. V tomto okamžiku sešit stále existuje pouze v paměti.

## Krok 3: Konfigurace možností uložení TXT pro zachování významných číslic

Aspose.Cells poskytuje třídu `TxtSaveOptions`, která vám umožní řídit, jak jsou čísla zapisována do souboru prostého textu. Metoda `setSignificantDigitsCount` říká exportéru, aby **keep significant digits** místo použití pevného desetinného formátu.

```java
        // Configure TXT save options
        TxtSaveOptions txtOptions = new TxtSaveOptions();
        // Retain 5 significant digits when exporting
        txtOptions.setSignificantDigitsCount(5); // keep significant digits
```

Nastavení počtu na `5` znamená, že výstup bude obsahovat prvních pět nenulových číslic původní hodnoty, bez ohledu na její velikost. To je jádro požadavku **export excel to txt**, když je důležitá přesnost.

## Krok 4: Uložení sešitu jako txt pomocí nakonfigurovaných možností

Nyní zavoláte metodu `save`, předáte požadovanou cestu k souboru a instanci `TxtSaveOptions`. Tento krok dokončuje operaci **save workbook as txt**.

```java
        // Save the workbook as a TXT file
        String outputPath = "output/SigDigits.txt";
        workbook.save(outputPath, txtOptions);
    }
}
```

Spuštěním programu vznikne soubor pojmenovaný `SigDigits.txt` ve složce `output`. Soubor obsahuje jediný řádek:

```
0.00012346
```

Všimněte si, že číslo je zaokrouhleno na pět významných číslic (`12346`), což odpovídá nastavení z **kroku 3**. Pokud změníte `setSignificantDigitsCount` na `3`, soubor by obsahoval `0.000123`.

## Kompletní funkční příklad

Níže je kompletní Java zdrojový soubor, připravený ke kompilaci a spuštění. Není potřeba žádný další kód.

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

### Očekávaný výstup

Po spuštění otevřete `output/SigDigits.txt`. Měli byste vidět:

```
0.00012346
```

Soubor obsahuje číselnou hodnotu naformátovanou přesně na pět významných číslic, což dokazuje, že funkce **set significant digits** funguje podle očekávání.

## Proč používat významné číslice místo pevného desetinného formátu?

* **Data integrity** – Některé vědecké nebo finanční datové sady vyžadují stejnou relativní přesnost napříč mnoha řády velikosti. Pevné desetinné formáty mohou buď oříznout důležité informace, nebo přidat zbytečné koncové nuly.
* **Compatibility** – Starší systémy, které konzumují prostý text, často očekávají čísla ve vědecké notaci nebo s konkrétní přesností. Řízení významných číslic vám umožní splnit tato očekávání bez následného zpracování.
* **Readability** – Při prezentaci dat koncovým uživatelům méně, ale smysluplných číslic zlepšuje přehlednost.

## Běžné varianty a okrajové případy

### Export celého rozsahu

Pokud potřebujete **export excel to txt** pro konkrétní rozsah místo celého listu, nastavte vlastnost `setRange` na `TxtSaveOptions`.

```java
txtOptions.setRange("A1:B10"); // only export cells A1 through B10
```

### Použití vlastního oddělovače

Ve výchozím nastavení Aspose.Cells odděluje sloupce znakem tabulátoru. Pro změnu oddělovače (např. na čárku) použijte:

```java
txtOptions.setSeparator(',');
```

### Zpracování prázdných buněk

Prázdné buňky jsou zapisovány jako prázdné řetězce. Pokud dáváte přednost zástupci jako `NULL`, nakonfigurujte:

```java
txtOptions.setEmptyCellString("NULL");
```

### Velké sešity

Při práci s listy, které obsahují miliony řádků, povolte streamování pro snížení spotřeby paměti:

```java
txtOptions.setEnableMemoryOptimization(true);
```

## Profesionální tipy

* **Reuse the same `TxtSaveOptions`** object for multiple saves if the formatting rules stay constant. This avoids repeated object creation.
* **Validate the output** by reading the generated TXT file back into a `BufferedReader` and checking the number of digits. Automated tests help guarantee that the **keep significant digits** setting never regresses.
* **License placement** – Put your Aspose.Cells license file (`Aspose.Total.lic`) in the classpath root. Call `License license = new License(); license.setLicense("Aspose.Total.lic");` before creating the workbook to avoid evaluation watermarks.

## Závěr

Nyní víte **jak exportovat txt** z Excel sešitu pomocí Javy a Aspose.Cells, jak **nastavit významné číslice**, jak **zachovat významné číslice** v exportovaném souboru a jak **uložit sešit jako txt** s plnou kontrolou nad výstupním formátem. Tento přístup funguje jak pro příklady s jednou buňkou, tak pro velké datové sady, a dává vám flexibilitu přizpůsobit exportní proces různým downstream systémům.

Dále prozkoumejte související témata jako **export excel to csv**, **convert Excel to JSON with Aspose.Cells**, nebo **apply custom number formats before export**. Každé z nich staví na stejném API a může dále zefektivnit vaše workflow pro výměnu dat.

Neváhejte experimentovat s různými počty číslic, oddělovači a výběry rozsahů, aby přesně odpovídaly požadavkům vašeho projektu. Šťastné programování!

## Co byste se měli naučit dál?

Následující tutoriály pokrývají úzce související témata, která staví na technikách předvedených v tomto průvodci. Každý zdroj obsahuje kompletní funkční ukázky kódu s podrobnými vysvětleními, která vám pomohou zvládnout další funkce API a prozkoumat alternativní implementační přístupy ve vašich projektech.

- [Uložit Excel jako txt – Kompletní C# průvodce exportem čísel s významnými číslicemi](/cells/english/net/converting-excel-files-to-other-formats/save-excel-as-txt-complete-c-guide-to-export-numbers-with-si/)
- [Jak exportovat Excel do TXT s omezeným počtem významných číslic pomocí Javy](/cells/english/java/excel-import-export/how-to-export-excel-to-txt-with-limited-significant-digits-u/)
- [Nastavit vlastní oddělovač buněk – Export tabulky Excel do TXT](/cells/english/java/excel-import-export/set-custom-cell-separator-export-excel-table-to-txt/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}