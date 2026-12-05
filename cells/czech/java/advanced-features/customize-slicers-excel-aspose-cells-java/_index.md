---
date: '2026-12-05'
description: Naučte se, jak přidat slicer do Excelu a aktualizovat jej pomocí Aspose.Cells
  for Java, včetně nastavení Maven, přizpůsobení sliceru a dynamického obnovení.
keywords:
- how to add slicer
- customize excel slicer
- maven aspose cells
- refresh excel slicer
- dynamic excel slicer
lastmod: '2026-12-05'
og_description: Naučte se, jak přidat slicer do Excelu a aktualizovat jej pomocí Aspose.Cells
  for Java. Průvodce zahrnuje nastavení závislosti Maven, přizpůsobení sliceru a kroky
  dynamického obnovení.
og_image_alt: Step‑by‑step guide for adding and refreshing Excel slicers with Aspose.Cells
  Java SDK
og_title: Jak přidat slicer do Excelu s Aspose.Cells for Java
schemas:
- author: Aspose
  dateModified: '2026-12-05'
  description: Learn how to add slicer to Excel and refresh it using Aspose.Cells
    for Java, covering Maven setup, slicer customization, and dynamic refresh.
  headline: How to add slicer to Excel with Aspose.Cells for Java
  type: TechArticle
- description: Learn how to add slicer to Excel and refresh it using Aspose.Cells
    for Java, covering Maven setup, slicer customization, and dynamic refresh.
  name: How to add slicer to Excel with Aspose.Cells for Java
  steps:
  - name: '**Java Development Kit** – JDK 8 or newer installed.'
    text: '**Java Development Kit** – JDK 8 or newer installed.'
  - name: '**Maven** – for dependency management (or Gradle if you prefer).'
    text: '**Maven** – for dependency management (or Gradle if you prefer).'
  - name: '**Aspose.Cells for Java** – either a free trial or a licensed version.'
    text: '**Aspose.Cells for Java** – either a free trial or a licensed version.'
  - name: '**Basic Java knowledge** – you should be comfortable creating Maven projects
      and running Java applications.'
    text: '**Basic Java knowledge** – you should be comfortable creating Maven projects
      and running Java applications.'
  - name: Retrieve the `Worksheet` that contains the table.
    text: Retrieve the `Worksheet` that contains the table.
  - name: Call `worksheet.getSlicers().add()` with the table name and column you want
      to filter.
    text: Call `worksheet.getSlicers().add()` with the table name and column you want
      to filter.
  - name: Adjust properties such as `setTop`, `setLeft`, `setHeight`, `setWidth`,
      and `setTitle`.
    text: Adjust properties such as `setTop`, `setLeft`, `setHeight`, `setWidth`,
      and `setTitle`.
  - name: '**Data analysis portals** – Provide analysts with one‑click filters that
      mirror the underlying data model.'
    text: '**Data analysis portals** – Provide analysts with one‑click filters that
      mirror the underlying data model.'
  - name: '**Automated reporting pipelines** – Generate daily dashboards where slicers
      are pre‑positioned and titled for executive consumption.'
    text: '**Automated reporting pipelines** – Generate daily dashboards where slicers
      are pre‑positioned and titled for executive consumption.'
  - name: '**Embedded Excel dashboards** – When Excel files are embedded in SharePoint
      or Teams, slicers let users explore data without leaving the host application.'
    text: '**Embedded Excel dashboards** – When Excel files are embedded in SharePoint
      or Teams, slicers let users explore data without leaving the host application.'
  type: HowTo
- questions:
  - answer: Add a slicer to Excel and refresh its view programmatically.
    question: What is the main goal?
  - answer: Aspose.Cells for Java (available via Maven).
    question: Which library provides the API?
  - answer: Yes—a commercial license is required; a free trial works for evaluation.
    question: Do I need a license for production?
  - answer: JDK 8 or higher.
    question: Which Java versions are supported?
  - answer: Absolutely—just add the Aspose.Cells dependency shown below.
    question: Can I use this in a Maven project?
  type: FAQPage
tags:
- add slicer to excel
- aspose.cells
- java excel automation
title: Jak přidat slicer do Excelu s Aspose.Cells for Java
url: /cs/java/advanced-features/customize-slicers-excel-aspose-cells-java/
weight: 1
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Ovládání přizpůsobení sliceru v Excelu pomocí Aspose.Cells pro Java

## Úvod

Když potřebujete uživatelům poskytnout intuitivní způsob filtrování velkých datových tabulek, **přidání sliceru do Excelu** je nejvizuálnější řešení. V mnoha podnikových zprávách musí být slicer vytvořen, umístěn a automaticky aktualizován, aby se sešit vždy odrážel nejnovější data. Tento tutoriál vám ukáže **jak přidat slicer do Excelu** a udržet jej synchronizovaný pomocí Aspose.Cells pro Java. Uvidíte vše od instalace Maven závislosti až po ukládání sešitu, s praktickými tipy pro reálné scénáře reportování.

**Co se naučíte**

- Instalovat a nakonfigurovat Maven balíček Aspose.Cells
- Vytvořit slicer, nastavit jeho velikost, název a umístění
- Programově aktualizovat slicer po změně dat
- Optimalizovat výkon pro velké sešity

Jste připraveni učinit své Excel dashboardy interaktivními? Ponořme se.

## Rychlé odpovědi
- **Jaký je hlavní cíl?** Přidat slicer do Excelu a programově aktualizovat jeho zobrazení.  
- **Která knihovna poskytuje API?** Aspose.Cells pro Java (k dispozici přes Maven).  
- **Potřebuji licenci pro produkci?** Ano—vyžaduje se komerční licence; pro hodnocení funguje bezplatná zkušební verze.  
- **Jaké verze Javy jsou podporovány?** JDK 8 nebo vyšší.  
- **Mohu to použít v Maven projektu?** Rozhodně—stačí přidat níže uvedenou závislost Aspose.Cells.

## Co je „přidání sliceru do Excelu“?

Slicer je interaktivní ovládací prvek ve stylu tlačítka, který uživatelům umožňuje filtrovat data v tabulce jediným kliknutím. Přidání sliceru do Excelu poskytuje koncovým uživatelům vizuální způsob, jak rozdělovat a třídit data bez otevírání dialogu filtru. **Aspose.Cells vám umožňuje vytvářet a stylovat slicery kompletně z Java kódu**, což je ideální pro automatizovanou tvorbu reportů a dávkové zpracování.

## Proč přizpůsobovat slicery pomocí Aspose.Cells?

Měli byste přizpůsobovat slicery, když potřebujete **plnou programovou kontrolu**, konzistentní značkování a **dynamické aktualizace**. Aspose.Cells podporuje **více než 50 formátů souborů** a může zpracovávat sešity s **více než 1 milionem řádků** bez načítání celého souboru do paměti, což jej činí ideálním pro rozsáhlé reportingové pipeline. Přizpůsobené slicery vám také umožní:

- Zarovnat barvy a písma s firemními stylovými příručkami  
- Přesně umístit slicery na list pro vylepšené rozvržení  
- Automaticky aktualizovat slicery po obnovení dat, aby dashboardy zůstaly přesné  

## Požadavky

Než začnete, ujistěte se, že máte:

1. **Java Development Kit** – nainstalovaný JDK 8 nebo novější.  
2. **Maven** – pro správu závislostí (nebo Gradle, pokud dáváte přednost).  
3. **Aspose.Cells pro Java** – buď bezplatnou zkušební verzi, nebo licencovanou verzi.  
4. **Základní znalost Javy** – měli byste být schopni vytvářet Maven projekty a spouštět Java aplikace.

## Nastavení Aspose.Cells pro Java

### Maven závislost Aspose.Cells

Přidejte následující úryvek do vašeho `pom.xml` uvnitř elementu `<dependencies>`:

```xml
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-cells</artifactId>
    <version>25.3</version>
    <classifier>jdk17</classifier>
</dependency>
```

```xml
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-cells</artifactId>
    <version>25.3</version>
</dependency>
```

### Konfigurace Gradle

Pokud používáte Gradle, umístěte tento řádek do souboru `build.gradle`:

```groovy
implementation 'com.aspose:aspose-cells:25.3:jdk17'
```

```gradle
compile(group: 'com.aspose', name: 'aspose-cells', version: '25.3')
```

### Získání licence

Začněte s **bezplatnou zkušební verzí** Aspose.Cells a prozkoumejte její funkce:

- [Bezplatná zkušební verze](https://releases.aspose.com/cells/java/)  

Pro produkční použití zakupte licenci nebo požádejte o dočasnou:

- [Koupit](https://purchase.aspose.com/buy)  
- [Dočasná licence](https://purchase.aspose.com/temporary-license/)

### Základní inicializace

Po přidání závislosti můžete začít pracovat se sešity. Prvním krokem je vytvořit objekt `License` (pokud máte licenční soubor) a poté načíst sešit:

```java
import com.aspose.cells.*;

public class SlicerDemo {
    public static void main(String[] args) throws Exception {
        // Apply license if you have one
        License license = new License();
        license.setLicense("Aspose.Cells.lic");

        // Load an existing workbook
        Workbook workbook = new Workbook("input.xlsx");
        // Your code will continue here...
    }
}
```

```java
import com.aspose.cells.Workbook;
```

## Jak přidat slicer do Excelu pomocí Aspose.Cells pro Java

Načtěte sešit, najděte tabulku, kterou chcete filtrovat, a poté zavolejte API pro vytvoření sliceru. Tato přímá odpověď vysvětluje základní kroky ve dvou řádcích kódu: vytvořit objekt `Slicer` s názvem cílového sloupce a přidat jej do listu. Poté můžete upravit jeho vizuální vlastnosti.

### Načítání a přístup k vašemu sešitu

`Workbook` je nejvyšší objekt Aspose.Cells, který představuje jeden Excel soubor v paměti. Jakmile máte instanci `Workbook`, můžete pracovat s jejími listy, tabulkami a slicery.

```java
// Load sample Excel file containing a table.
Workbook workbook = new Workbook("sampleCreateSlicerToExcelTable.xlsx");

// Access first worksheet.
Worksheet worksheet = workbook.getWorksheets().get(0);
```

### Přidávání a přizpůsobení slicerů

Třída `Slicer` poskytuje metody pro vytvoření sliceru, nastavení jeho pozice, velikosti, názvu a viditelnosti. Níže je typický postup:

1. Získat `Worksheet`, který obsahuje tabulku.  
2. Zavolat `worksheet.getSlicers().add()` s názvem tabulky a sloupcem, který chcete filtrovat.  
3. Upravit vlastnosti jako `setTop`, `setLeft`, `setHeight`, `setWidth` a `setTitle`.  

```java
// Access the first table in the worksheet.
ListObject table = worksheet.getListObjects().get(0);

// Add a slicer for the first column.
int idx = worksheet.getSlicers().add(table, 0, "H5");
Slicer slicer = worksheet.getSlicers().get(idx);
```

#### Umístění

Můžete řídit, kde se slicer objeví, nastavením jeho souřadnic vlevo‑nahoře (v bodech). Například `slicer.setTop(50); slicer.setLeft(300);` umístí slicer 50 bodů od horního okraje a 300 bodů od levého okraje listu.

```java
slicer.setPlacement(PlacementType.FREE_FLOATING); // Free-floating placement
```

#### Velikost a název

Vizuální rozměr sliceru je definován výškou a šířkou. Použijte `slicer.setHeight(150); slicer.setWidth(200);`, aby byl dostatečně velký pro snadné klikání. Název, zobrazený nad tlačítky, lze nastavit pomocí `slicer.setTitle("Region");`, aby uživatelé jasně viděli, co slicer ovládá.

```java
slicer.setRowHeightPixel(50);
slicer.setWidthPixel(500);
slicer.setTitle("Aspose");
slicer.setAlternativeText("Alternate Text");
```

#### Viditelnost a zamknutí

Pokud potřebujete slicer dočasně skrýt nebo zabránit uživatelům v jeho přesunu, zavolejte `slicer.setVisible(false);` nebo `slicer.setLocked(true);`. Tyto vlastnosti jsou užitečné při generování reportů, které jsou později distribuovány jako soubory jen pro čtení.

```java
slicer.setPrintable(false); // Do not include slicer in prints
slicer.setLocked(false);    // Allow edits to the slicer
```

## Jak aktualizovat slicer v Excelu

Po úpravě dat nebo změně vlastností sliceru musíte **obnovit slicer v Excelu**, aby vizuál odrážel nejnovější stav. Zavolejte `slicer.refresh();` na každý upravený slicer. Tato jediná metoda přepočítá tlačítka filtru a aktualizuje propojenou tabulku, aniž by uživatel musel otevřít Excel.

```java
slicer.refresh();
```

## Ukládání vašeho sešitu

Když jsou všechny úpravy dokončeny, uložte sešit v požadovaném formátu. Aspose.Cells může zapisovat do XLSX, XLS, CSV, PDF a dalších. Použijte `workbook.save("output.xlsx", SaveFormat.XLSX);` k vytvoření standardního Excel souboru, který zachovává funkčnost sliceru.

```java
workbook.save("outputChangeSlicerProperties.xlsx", SaveFormat.XLSX);
```

## Praktické aplikace

Přizpůsobení slicerů vyniká v několika reálných scénářích:

1. **Portály pro analýzu dat** – Poskytněte analytikům jedním kliknutím filtry, které odrážejí podkladový datový model.  
2. **Automatizované reportingové pipeline** – Generujte denní dashboardy, kde jsou slicery předem umístěny a pojmenovány pro vedení.  
3. **Vložené Excel dashboardy** – Když jsou Excel soubory vloženy v SharePointu nebo Teams, slicery umožňují uživatelům prozkoumávat data bez opuštění hostitelské aplikace.  

## Úvahy o výkonu

Při práci s velkými sešity nebo mnoha slicery mějte na paměti následující osvědčené postupy:

- **Správa paměti** – Uvolněte objekty sešitu (`workbook.dispose();`) hned, jakmile skončíte, aby se uvolnila nativní paměť.  
- **Dávkové aktualizace vlastností** – Nejprve změňte všechny vlastnosti sliceru, pak zavolejte `refresh()` jednou, aby se předešlo opakovaným přepočtům.  
- **Selektivní aktualizace** – Aktualizujte jen slicery, jejichž podkladová data se změnila; to snižuje využití CPU až o 40 % v náročných scénářích.  

## Často kladené otázky

**Q:** Co když narazím na chyby při přidávání sliceru?  
**A:** Ověřte, že list obsahuje platnou Excel tabulku (ListObject). API sliceru funguje pouze s tabulkami, ne s čistými oblastmi.

**Q:** Mohu měnit slicery dynamicky na základě vstupu uživatele?  
**A:** Ano—poskytněte jednoduché UI (např. Java Swing dialog), které sbírá hodnoty filtrů, pak zavolejte `slicer.setSelectedItems(...)` následované `slicer.refresh();`.

**Q:** Jaké jsou běžné úskalí při přizpůsobování slicerů?  
**A:** Zapomenutí zavolat `slicer.refresh()` po změně vlastností vede k zastaralému vizuálu. Také používání názvů sloupců se speciálními znaky může vyžadovat escapování.

**Q:** Jak zacházet s velkými Excel soubory s více slicery?  
**A:** Použijte streaming API Aspose.Cells (`WorkbookFactory.create(InputStream, LoadOptions)`) k načtení jen potřebných částí a selektivně aktualizujte slicery.

**Q:** Je k dispozici podpora, pokud potřebuji pomoc?  
**A:** Rozhodně—navštivte [Aspose Support Forums](https://forum.aspose.com/c/cells/9) pro pomoc od týmu produktu a komunity.

## Zdroje
- **Dokumentace:** [Aspose.Cells Java Documentation](https://reference.aspose.com/cells/java/)  
- **Stáhnout:** [Aspose.Cells Java Releases](https://releases.aspose.com/cells/java/)  
- **Nákup a licence:** [Buy Aspose Cells](https://purchase.aspose.com/buy)  
- **Zkušební verze a licence:** [Free Trial](https://releases.aspose.com/cells/java/) | [Temporary License](https://purchase.aspose.com/temporary-license/)

Vydejte se na cestu k ovládání přizpůsobení sliceru v Excelu pomocí Aspose.Cells pro Java a posuňte své datové prezentace na další úroveň!

---

**Poslední aktualizace:** 2026-12-05  
**Testováno s:** Aspose.Cells 25.3 for Java  
**Autor:** Aspose

## Související tutoriály

- [Uložit Excel soubor Java & aktualizovat slicery pomocí Aspose.Cells pro Java](/cells/java/advanced-features/update-slicers-java-excel-aspose-cells/)
- [Jak aktualizovat Excel sešity v Java pomocí Aspose Cells](/cells/java/calculation-engine/how-to-refresh-excel-workbooks-in-java-using-aspose-cells/)
- [Jak použít Aspose.Cells pro Java – Přidat tlačítko do Excelu](/cells/java/automation-batch-processing/create-excel-workbook-button-aspose-cells-java/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}