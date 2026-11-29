---
category: general
date: 2026-11-28
description: Naučte se, jak vytvořit sešit Excel a zapsat datum do buňky pomocí Aspose.Cells.
  Tento krok‑za‑krokem průvodce ukazuje, jak použít Aspose k parsování japonských
  dat podle éry.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create excel workbook
- write date to cell
- how to use aspose
language: cs
lastmod: 2026-11-28
og_description: Vytvořte sešit Excel a zapište datum do buňky pomocí Aspose.Cells.
  Postupujte podle tohoto kompletního příkladu v jazyce Java, který zpracovává japonská
  data podle éry a uloží soubor.
og_image_alt: Screenshot of Java code that creates an Excel workbook and writes a
  Japanese era date into a cell using Aspose.Cells
og_title: Vytvořte sešit Excel a zapište datum do buňky pomocí Aspose.Cells – průvodce
  pro Javu
schemas:
- author: Aspose
  dateModified: '2026-11-28'
  description: Learn how to create excel workbook and write date to cell with Aspose.Cells.
    This step‑by‑step guide shows how to use Aspose to parse Japanese era dates.
  headline: How to create excel workbook and write date to cell using Aspose.Cells
    in Java
  type: TechArticle
tags:
- Aspose.Cells
- Java Excel
- Date parsing
title: Jak vytvořit sešit Excel a zapsat datum do buňky pomocí Aspose.Cells v Javě
url: /cs/java/cell-operations/how-to-create-excel-workbook-and-write-date-to-cell-using-as/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Jak vytvořit excel sešit a zapsat datum do buňky pomocí Aspose.Cells v Javě

Pokud potřebujete **vytvořit excel sešit** programově, tento tutoriál vám ukáže přesně jak. Uvidíte kompletní Java příklad, který načte datum v japonském období a zapíše výslednou hodnotu `DateTime` do buňky listu. Na konci průvodce budete schopni replikovat řešení v libovolném Java projektu, který používá Aspose.Cells.

Průvodce pokrývá vše, co potřebujete: požadované závislosti, kulturu‑specifické parsování, zápis do buňky a uložení souboru. Nepotřebujete žádné externí odkazy – stačí zkopírovat kód, upravit cestu k souboru a spustit jej.

## Požadavky

Než začnete, ujistěte se, že máte:

* Java Development Kit (JDK) 8 nebo novější.
* Aspose.Cells for Java 23.9 (nebo nejnovější verzi) na class‑path.
* Základní znalosti syntaxe Javy a Maven/Gradle (nebo ruční manipulaci s jar soubory).

Tyto položky zajistí, že se kód zkompiluje a spustí bez další konfigurace.

## Krok 1: Nastavení knihovny Aspose.Cells

Přidejte závislost Aspose.Cells do svého build souboru. Pro Maven zahrňte:

```xml
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-cells</artifactId>
    <version>23.9</version>
</dependency>
```

Pokud dáváte přednost Gradlu, přidejte:

```gradle
implementation 'com.aspose:aspose-cells:23.9'
```

Začleněním knihovny získáte přístup ke třídám `Workbook`, `Cells`, `DateTime` a `CultureInfo`, které budou použity později.

## Krok 2: Vytvoření excel sešitu

Prvním akčním krokem je **vytvořit excel sešit** v paměti. Tento objekt představuje celý soubor tabulky.

```java
import com.aspose.cells.*;

public class JapaneseEraParse {
    public static void main(String[] args) throws Exception {
        // Create a new workbook instance
        Workbook workbook = new Workbook();

        // Access the cells collection of the first worksheet
        Cells cells = workbook.getWorksheets().get(0).getCells();
```

`Workbook()` vytvoří prázdný Excel soubor s výchozím listem. Přístup k `cells` vám umožní číst nebo zapisovat hodnoty přímo.

## Krok 3: Definování a parsování japonského data období

Aspose.Cells dokáže interpretovat formáty japonských období pomocí kódu kultury `ja-JP`. Vzor `"jjjj/MM/dd"` mapuje symbol období (např. `R` pro Reiwa) na gregoriánské datum.

```java
        // Japanese era date string – Reiwa year 3, April 1
        String eraDate = "R3/04/01";

        // Parse the string using the Japanese culture format
        DateTime parsedDate = DateTime.parse(
                eraDate,
                "jjjj/MM/dd",
                CultureInfo.getCultureInfo("ja-JP")
        );
```

`DateTime.parse` vrací objekt Aspose `DateTime`, který rozumí tabulkový engine. Použití správné kultury eliminuje ruční konverzní logiku a zabraňuje chybám typu off‑by‑one.

## Krok 4: Zapsání data do buňky

Nyní **zapíšete datum do buňky** A1. Aspose automaticky formátuje buňku jako datum, když předáte instanci `DateTime`.

```java
        // Write the parsed DateTime value into cell A1
        cells.get("A1").putValue(parsedDate);
```

`putValue` rozpozná datový typ a použije odpovídající Excel formát čísla. Pokud potřebujete vlastní zobrazovací formát, můžete po tomto kroku upravit styl buňky.

## Krok 5: Uložení sešitu na disk

Nakonec uložte sešit do fyzického souboru. Nahraďte `YOUR_DIRECTORY` skutečnou cestou na vašem počítači.

```java
        // Save the workbook as an .xlsx file
        workbook.save("YOUR_DIRECTORY/JapaneseEra.xlsx");
    }
}
```

Po dokončení programu bude soubor `JapaneseEra.xlsx` obsahovat parsované datum v buňce A1. Otevřením souboru v Excelu uvidíte gregoriánský ekvivalent japonského data období.

## Kompletní, spustitelný příklad

Sestavením všech částí získáte samostatný program:

```java
import com.aspose.cells.*;

public class JapaneseEraParse {
    public static void main(String[] args) throws Exception {
        // Step 1: Create a new workbook and access the first worksheet's cells
        Workbook workbook = new Workbook();
        Cells cells = workbook.getWorksheets().get(0).getCells();

        // Step 2: Define a Japanese era date string (e.g., "R3/04/01")
        String eraDate = "R3/04/01";

        // Step 3: Parse the era date using the Japanese culture format "jjjj/MM/dd"
        DateTime parsedDate = DateTime.parse(
                eraDate,
                "jjjj/MM/dd",
                CultureInfo.getCultureInfo("ja-JP")
        );

        // Step 4: Write the parsed DateTime value into cell A1
        cells.get("A1").putValue(parsedDate);

        // Step 5: Save the workbook to a file
        workbook.save("YOUR_DIRECTORY/JapaneseEra.xlsx");
    }
}
```

### Očekávaný výstup

* Po spuštění existuje `JapaneseEra.xlsx` ve zvolené složce.
* Otevřením souboru se v buňce **A1** zobrazí datum **2021‑04‑01** (gregoriánský ekvivalent Reiwa 3, 1. dubna).

## Proč tento přístup funguje

* **create excel workbook** – Použití `new Workbook()` zajišťuje čistý soubor bez zbytkových metadat.
* **write date to cell** – Předání objektu `DateTime` nechá Aspose provést interní převod sériového čísla Excelu, což garantuje správnou datumovou aritmetiku později.
* **how to use aspose** – Statická metoda knihovny `CultureInfo.getCultureInfo` abstrahuje locale‑specifické parsování, takže se vyhnete ručním výpočtům období‑na‑rok.

## Řešení okrajových případů

| Situace | Doporučená úprava |
|-----------|------------------------|
| Vstupní řetězec používá jiný symbol období (např. `H` pro Heisei) | Stejný vzor `"jjjj/MM/dd"` funguje; Aspose automaticky rozpozná `H`, `R`, `S` atd. |
| Řetězec data je poškozený | Zabalte `DateTime.parse` do try‑catch bloku a zaznamenejte `ParseException`, aby nedošlo k pádu aplikace. |
| Potřebujete jiný zobrazovací formát (např. `dd‑MM‑yyyy`) | Po `putValue` získejte styl buňky a nastavte `style.setCustom("dd-MM-yyyy")`. |

## Profesionální tipy

* **Znovu použijte jedinou instanci sešitu** při generování více listů; vytváření nového sešitu pro každý list přináší zbytečnou režii.
* **Nastavte možnosti výpočtu sešitu** (`workbook.getSettings().setCalculateFormula(true)`), pokud později přidáváte vzorce odkazující na buňku s datem.
* **Vyhněte se pevně zakódovaným cestám k souborům** v produkčním kódu; použijte `java.nio.file.Paths` pro tvorbu platformně nezávislých cest.

## Další kroky

Nyní, když víte, jak **vytvořit excel sešit** a **zapsat datum do buňky** pomocí Aspose.Cells, můžete zkusit:

* Přidat více řádků s daty období v cyklu.
* Použít podmíněné formátování na základě časových intervalů.
* Exportovat sešit do PDF pomocí `workbook.save("output.pdf", SaveFormat.PDF)`.

Tyto rozšíření prohloubí vaše znalosti **jak používat aspose** pro širší úlohy automatizace dokumentů.

---

*Naučili jste se, jak programově generovat Excel soubor, parsovat kulturu‑specifické datum a uložit jej do buňky listu – vše pomocí jediné, stručné Java třídy.*


## Co byste se měli naučit dál?

Následující tutoriály pokrývají úzce související témata, která staví na technikách předvedených v tomto průvodci. Každý zdroj obsahuje kompletní funkční ukázky kódu s krok‑za‑krokem vysvětlením, aby vám pomohl zvládnout další funkce API a prozkoumat alternativní implementační přístupy ve vlastních projektech.

- [Vytvoření Excel sešitu pomocí Aspose.Cells v Javě: průvodce krok za krokem](/cells/english/java/getting-started/create-excel-workbook-aspose-cells-java/)
- [Jak vytvořit excel sešit s japonskými daty období v Javě](/cells/english/java/formatting/how-to-create-excel-workbook-with-japanese-era-dates-in-java/)
- [Jak vytvořit a formátovat Excel buňky pomocí Aspose.Cells pro Java: průvodce krok za krokem](/cells/english/java/formatting/aspose-cells-java-excel-automation-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}