---
category: general
date: 2026-12-02
description: Jak duplikovat kontingenční tabulky v Excelu pomocí Aspose.Cells Java.
  Naučte se, jak kopírovat řádky, zachovat kontingenční tabulky a efektivně uložit
  sešit.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to duplicate pivot
- how to copy rows
- copy rows excel workbook
- copy rows with pivot
- aspose.cells copy rows
language: cs
lastmod: 2026-12-02
og_description: Jak duplikovat kontingenční tabulky pomocí Aspose.Cells Java. Postupujte
  podle tohoto krok‑za‑krokem průvodce pro kopírování řádků, zachování kontingenční
  tabulky a uložení sešitu.
og_image_alt: Screenshot showing how to duplicate pivot tables by copying rows in
  an Excel workbook
og_title: Duplikovat kontingenční tabulky v Excelu pomocí Aspose.Cells Java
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
title: Jak duplikovat kontingenční tabulky pomocí Aspose.Cells Java
url: /cs/java/excel-pivot-tables/how-to-duplicate-pivot-tables-using-aspose-cells-java/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Jak duplikovat kontingenční tabulky pomocí Aspose.Cells Java

Pokud potřebujete **jak duplikovat kontingenční** tabulky v sešitu Excel, tento průvodce vám ukáže kompletní, připravené řešení. Kopírováním řádků, které obsahují původní kontingenční tabulku, Aspose.Cells automaticky vytvoří duplikát kontingenční tabulky na novém místě a zachová všechna datová spojení a formátování.

Kopírování řádků v Excelu může být obtížné, když je zapojena kontingenční tabulka, ale Aspose.Cells pro vás řeší logiku rozsahu. V následujících sekcích uvidíte, jak **kopírovat řádky**, zachovat kontingenční tabulku nedotčenou a uložit upravený soubor – vše pomocí čistého Java kódu.

## Požadavky

- Java 17 (nebo novější) nainstalovaný a nakonfigurovaný ve vašem IDE.
- Aspose.Cells for Java 23.9 nebo novější. Můžete jej získat na [Aspose website](https://purchase.aspose.com/).
- Excelový sešit (`input.xlsx`) obsahující alespoň jednu kontingenční tabulku na prvním listu.
- Základní znalost struktury projektu Java a správy závislostí pomocí Maven/Gradle.

## Krok 1: Načtení sešitu, který obsahuje kontingenční tabulku

Prvním krokem je otevřít zdrojový sešit. Aspose.Cells načte soubor do objektu `Workbook`, který vám poskytne přístup ke každému listu, buňce a kontingenční tabulce.

```java
import com.aspose.cells.*;

public class CopyPivotTableTutorial {
    public static void main(String[] args) throws Exception {
        // Load the workbook that contains the pivot table
        Workbook workbook = new Workbook("YOUR_DIRECTORY/input.xlsx");
```

**Proč je to důležité:** Načtení souboru vytvoří reprezentaci v paměti, takže následné operace jako **kopírování řádků s kontingenční tabulkou** jsou prováděny bez změny původního souboru na disku.

## Krok 2: Přístup k listu, kde se kontingenční tabulka nachází

Většina sešitů umisťuje kontingenční tabulku na první list, ale můžete vybrat libovolný list podle indexu nebo názvu. Zde získáme první list (`0`‑based index).

```java
        // Access the first worksheet where the pivot table resides
        Worksheet worksheet = workbook.getWorksheets().get(0);
```

**Tip:** Pokud máte více kontingenčních tabulek, použijte `worksheet.getPivotTables().get(index)`, abyste cílovali konkrétní tabulku před kopírováním řádků.

## Krok 3: Kopírovat řádky 0‑20 a začít na řádku 30 (duplikovat kontingenční tabulku)

Metoda `copyRows` kopíruje celý blok řádků, včetně vložených kontingenčních tabulek. Níže uvedené volání kopíruje řádky 0‑20 a vloží duplikát začínající na řádku 30.

```java
        // Copy rows 0‑20 to start at row 30.
        // This range copy also duplicates the pivot table within the new area.
        worksheet.getCells().copyRows(0, 20, 30);
```

**Jak to funguje:**  
- `firstRow` = 0 – index prvního řádku k kopírování (nulový index).  
- `totalRows` = 20 – počet řádků k kopírování.  
- `newRowIndex` = 30 – počáteční řádek cíle.  

Protože zdrojový rozsah obsahuje kontingenční tabulku, Aspose.Cells automaticky vytvoří novou definici kontingenční tabulky v cílovém rozsahu. To je podstata **jak duplikovat kontingenční** bez ručního vytváření cache kontingenční tabulky.

### Běžné varianty

| Varianta | Kódový úryvek | Kdy použít |
|-----------|--------------|-------------|
| Kopírovat jiný rozsah | `worksheet.getCells().copyRows(5, 10, 50);` | Když kontingenční tabulka začíná na pozdějším řádku. |
| Zachovat pouze původní formátování | `CopyOptions options = new CopyOptions(); options.setPasteType(PasteType.ALL); worksheet.getCells().copyRows(0, 20, 30, options);` | Pokud potřebujete detailní kontrolu nad tím, co se kopíruje. |
| Duplikovat více kontingenčních tabulek | Loop over `worksheet.getPivotTables()` and call `copyRows` for each pivot’s range. | Sešity s několika kontingenčními tabulkami na stejném listu. |

## Krok 4: Uložení upraveného sešitu

Po operaci kopírování zapište sešit zpět na disk. Můžete přepsat původní soubor nebo vytvořit nový.

```java
        // Save the modified workbook with the copied pivot table
        workbook.save("YOUR_DIRECTORY/output.xlsx");
    }
}
```

**Ověření výsledku:** Otevřete `output.xlsx` v Excelu. Uvidíte původní kontingenční tabulku beze změny a druhou kontingenční tabulku začínající na řádku 31 (protože řádky jsou nulové, řádek 30 je 31. řádek). Všechna datová pole, filtry a vypočtené položky jsou zachovány.

## Kompletní, spustitelný příklad

Spojením všech částí zde máte kompletní program, který můžete vložit do třídy Java a okamžitě spustit:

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

**Očekávaný výstup:**  
- `output.xlsx` obsahuje původní kontingenční tabulku na jejím původním místě.  
- Druhá kontingenční tabulka se objeví začínající na řádku 31 a bude odrážet původní rozvržení a zdroj dat.

Nyní můžete duplikovanou kontingenční tabulku použít pro srovnávací analýzu, reportování různých časových období nebo jednoduše jako záložní kopii.

## Okrajové případy a tipy pro nejlepší praxi

### 1. Více kontingenčních tabulek na stejném listu
Pokud zdrojový rozsah zahrnuje více než jednu kontingenční tabulku, `copyRows` duplikuje **všechny** kontingenční tabulky v tomto rozsahu. Pro kopírování jedné kontingenční tabulky nejprve izolujte její rozsah:

```java
int pivotStart = worksheet.getPivotTables().get(0).getRow();
int pivotRows = worksheet.getPivotTables().get(0).getRowCount();
worksheet.getCells().copyRows(pivotStart, pivotRows, newRow);
```

### 2. Velké sešity
Kopírování tisíců řádků může spotřebovat paměť. Použijte `Workbook.setMemorySetting(MemorySetting.MEMORY_PREFERENCE)`, aby Aspose.Cells pracoval v režimu nízké paměti.

### 3. Zachování vzorců odkazujících na původní kontingenční tabulku
Vzorce, které odkazují na původní kontingenční tabulku, zůstávají beze změny. Pokud potřebujete, aby odkazovaly na novou kontingenční tabulku, upravte vzorce po kopírování:

```java
worksheet.getCells().replace("\\$A\\$1", "$A$31", new ReplaceOptions(ReplaceOptions.REGEX));
```

### 4. Když kontingenční tabulka používá externí zdroj dat
Duplikovaná kontingenční tabulka nadále používá stejné externí spojení. Ujistěte se, že spojení je stále platné, nebo jej vytvořte znovu pomocí `PivotTable.setDataSource()`.

### 5. Kopírování řádků bez kontingenční tabulky
Pokud zdrojový rozsah **neobsahuje** kontingenční tabulku, `copyRows` se chová jako běžné kopírování řádků. To je užitečné, když chcete **kopírovat řádky excel sešitu** pro jiné účely, například přesunutí řádků hlavičky.

## Často kladené otázky

**Q: Kopíruje `copyRows` také styly buněk?**  
A: Ano. Ve výchozím nastavení Aspose.Cells kopíruje hodnoty, vzorce, formáty a sloučené buňky. Použijte `CopyOptions` pro změnu tohoto chování.

**Q: Mohu kopírovat řádky do jiného listu?**  
A: Ne přímo pomocí `copyRows`. Místo toho zkopírujte rozsah do objektu `Range` a poté použijte `range.copy(anotherWorksheet.getCells())`.

**Q: Co když cílový řádek již obsahuje data?**  
A: Metoda přepíše existující řádky počínaje cílovým indexem. Pokud potřebujete zachovat cílové řádky, nejprve je vymažte.

## Závěr

Nyní víte, **jak duplikovat kontingenční** tabulky v sešitu Excel pomocí metody `copyRows` v Aspose.Cells Java

## Co byste se měli naučit dál?

Následující tutoriály pokrývají úzce související témata, která staví na technikách předvedených v tomto průvodci. Každý zdroj obsahuje kompletní funkční ukázky kódu s podrobnými vysvětleními, které vám pomohou zvládnout další funkce API a prozkoumat alternativní implementační přístupy ve vašich projektech.

- [Jak kopírovat kontingenční tabulku v Javě s Aspose.Cells – krok za krokem průvodce](/cells/english/java/excel-pivot-tables/how-to-copy-pivot-table-in-java-with-aspose-cells-step-by-st/)
- [Jak kopírovat kontingenční tabulky mezi sešity Excel v Javě](/cells/english/java/excel-pivot-tables/how-to-copy-pivot-tables-between-excel-workbooks-in-java/)
- [Jak vytvořit kontingenční tabulky v Excelu pomocí Aspose.Cells pro Java&#58; Kompletní průvodce](/cells/english/java/data-analysis/create-pivot-tables-excel-aspose-cells-java/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}