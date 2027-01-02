---
category: general
date: 2027-01-01
description: Jak kopírovat kontingenční tabulky v Javě pomocí Aspose.Cells. Naučte
  se duplikovat kontingenční tabulky, definovat oblast kontingenční tabulky a kopírovat
  oblast mezi sešity.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to copy pivot
- duplicate pivot table
- duplicate excel pivot
- define pivot table range
- copy range between workbooks
language: cs
lastmod: 2027-01-01
og_description: Jak kopírovat kontingenční tabulky v Javě s Aspose.Cells. Tento průvodce
  vám ukáže, jak duplikovat kontingenční tabulky, definovat oblast kontingenční tabulky
  a kopírovat oblast mezi sešity.
og_image_alt: Screenshot showing how to copy pivot tables between Excel workbooks
  in Java
og_title: Jak zkopírovat kontingenční tabulky mezi sešity Excelu v Javě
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
title: Jak kopírovat kontingenční tabulky mezi sešity Excelu v Javě
url: /cs/java/excel-pivot-tables/how-to-copy-pivot-tables-between-excel-workbooks-in-java/
---

# Jak zkopírovat kontingenční tabulky mezi sešity Excelu v Javě

Pokud potřebujete **how to copy pivot** tabulky z jednoho sešitu do druhého, tento průvodce vám poskytne kompletní, připravené řešení. Ať už budujete reportingový engine nebo automatizujete konsolidaci dat, uvidíte přesně, jak duplikovat kontingenční tabulku, aniž byste ztratili její definici nebo formátování.

Kopírování kontingenční tabulky není jen přesun surových buněk; musíte zachovat pivot cache a podkladový rozsah. V následujících krocích budeme **duplicate pivot table** objekty, **define pivot table range**, a **copy range between workbooks** pomocí knihovny Aspose.Cells pro Javu.

## Co budete potřebovat

- Java 17 nebo novější (kód se také kompiluje s JDK 8+)
- Aspose.Cells pro Javu (verze 23.10 nebo novější) – přidejte Maven závislost uvedenou v prvním kódu
- Dvě soubory Excel: zdrojový sešit obsahující kontingenční tabulku a prázdný cílový sešit (tutorial vytvoří cílový automaticky)

## Krok 1: Přidejte Aspose.Cells do svého projektu

```xml
<!-- pom.xml -->
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-cells</artifactId>
    <version>23.10</version>
</dependency>
```

Přidání závislosti zpřístupní třídy `Workbook`, `Worksheet` a `Range`. Po dokončení sestavení můžete začít psát Java kód, který **how to copy pivot** data.

## Krok 2: Načtěte zdrojový sešit a najděte rozsah kontingenční tabulky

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

**Why we define the range**: Aspose.Cells považuje kontingenční tabulku za seskupenou sadu buněk. Explicitním vytvořením `Range`, který zahrnuje pivot, zajišťujeme, že cache a nastavení polí cestují s daty. Přeskočení tohoto kroku často vede k prostému kopírování hodnot, což podkopává účel **duplicate excel pivot** operací.

## Krok 3: Vytvořte cílový sešit

```java
        // Create an empty workbook that will receive the copied pivot
        Workbook destinationWorkbook = new Workbook();
        Worksheet destinationWorksheet = destinationWorkbook.getWorksheets().get(0);
```

Vytvoření nového sešitu zajišťuje, že cílový sešit neobsahuje již konfliktní pivot cache. Tento přístup je nejbezpečnější způsob, jak **duplicate pivot table** objekty.

## Krok 4: Zkopírujte definovaný rozsah – jádro "copy range between workbooks"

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

Metoda `copyRange` zkopíruje vše uvnitř `pivotRange`, včetně pivot cache, nastavení polí a formátování. Po tomto volání obsahuje cílový sešit **duplicate excel pivot**, který se chová přesně jako originál.

### Co kód dělá, krok po kroku

1. **Načte** zdrojový soubor (`source.xlsx`).  
2. **Definuje** přesnou oblast, která obsahuje pivot (`A1:G20`).  
3. **Vytvoří** zcela nový sešit, aby se předešlo kolizím cache.  
4. **Zkopíruje** rozsah ze zdroje do cíle, zachovávajíc definici pivotu.  
5. **Uloží** výsledek jako `dest.xlsx`.

## Krok 5: Ověřte duplikovanou kontingenční tabulku

Otevřete `dest.xlsx` v Excelu:

- Kontingenční tabulka se objeví v buňce `A1` na první listu.  
- Aktualizace pivotu ukáže stejný zdroj dat jako originál.  
- Formátování (šířky sloupců, formáty čísel) je zachováno.

Pokud potřebujete zkopírovat více pivotů, opakujte **Krok 2** s odpovídajícími adresami rozsahů a zavolejte `copyRange` pro každý z nich.

## Řešení běžných okrajových případů

| Situace | Jak to řešit |
|-----------|-------------------|
| **Pivot používá externí zdroj dat** | Po kopírování zavolejte `pivotTable.refresh()`, aby se znovu navázal odkaz, nebo ručně nastavte zdroj dat pomocí `pivotTable.setDataSource("Sheet1!A1:D100")`. |
| **Více listů obsahuje související pivoty** | Vytvořte cílový list pro každý zdrojový list a poté zkopírujte rozsah do odpovídajícího listu. |
| **Zachování slicerů nebo časových os** | Slicery jsou samostatné objekty; zkopírujte je pomocí `destinationWorksheet.getShapes().addCopy(sourceWorksheet.getShapes().get(i))`. |
| **Velké sešity ( > 10 MB )** | Použijte `WorkbookSettings.setMemorySetting(MemorySetting.MEMORY_PREFERENCE)` před načtením, aby se snížil tlak na paměť. |

Tyto varianty udržují vaši logiku **duplicate excel pivot** robustní v reálných scénářích.

## Pro tip: Používejte pojmenované rozsahy pro budoucí kopírování

Místo pevného kódování "A1:G20" definujte pojmenovaný rozsah ve zdrojovém sešitu (např. `PivotArea`). Pak jej načtěte pomocí:

```java
Name pivotName = sourceWorkbook.getWorksheets().getNames().get("PivotArea");
Range pivotRange = pivotName.getRange();
```

Pojmenované rozsahy se automaticky přizpůsobí, pokud se pivot rozšíří, takže váš skript **how to copy pivot** zůstane platný bez změn kódu.

## Kompletní, spustitelný příklad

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

Spuštěním programu se vypíše *„Pivot table successfully duplicated!“* a vytvoří se `dest.xlsx` s přesnou kopií originálního pivotu. Tento kompletní úryvek splňuje požadavek **how to copy pivot** bez potřeby externích skriptů.

## Závěr

Nyní víte **how to copy pivot** tabulky mezi sešity Excelu v Javě. Definováním **pivot table range**, použitím **copy range between workbooks** a uložením výsledku získáte spolehlivý workflow **duplicate pivot table**. Odtud můžete:

- Rozšířit skript pro zpracování více pivotů nebo listů.  
- Zahrnout kopírování slicerů pro bohatší interaktivitu.  
- Automatizovat proces v dávkové úloze, která konsoliduje desítky reportů.

Neváhejte experimentovat s diskutovanými variantami a sdílet své úspěšné příběhy v komentářích. Šťastné kódování!

## Co byste se měli naučit dál?

Následující tutoriály pokrývají úzce související témata, která staví na technikách předvedených v tomto průvodci. Každý zdroj obsahuje kompletní funkční příklady kódu s podrobnými vysvětleními, které vám pomohou zvládnout další funkce API a prozkoumat alternativní přístupy k implementaci ve vašich projektech.

- [Kopírování kontingenční tabulky mezi sešity – krok za krokem Java průvodce](/cells/english/java/excel-pivot-tables/copy-pivot-table-between-workbooks-step-by-step-java-guide/)
- [Jak duplikovat kontingenční tabulky pomocí Aspose.Cells Java](/cells/english/java/excel-pivot-tables/how-to-duplicate-pivot-tables-using-aspose-cells-java/)
- [Jak zkopírovat kontingenční tabulku mezi listy v Javě](/cells/english/java/excel-pivot-tables/how-to-copy-a-pivot-table-between-worksheets-in-java/)