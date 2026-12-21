---
category: general
date: 2026-12-20
description: Použijte funkci EXPAND v Excelu s Javou k vytvoření dynamických maticových
  vzorců – krok za krokem průvodce automatizací Excelu.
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
language: cs
lastmod: 2026-12-20
og_description: Use expand function in Excel with Java to create dynamic arrays. Learn
  the full workflow, from workbook creation to formula evaluation.
og_image_alt: Screenshot of Java code creating an Excel workbook that uses the EXPAND
  function
og_title: Použijte funkci expand v Excelu s Javou – kompletní programovací průvodce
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
title: Jak použít funkci expand v Excelu s Javou a Aspose.Cells
url: /cs/java/formulas-functions/how-to-use-expand-function-in-excel-with-java-and-aspose-cel/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Jak použít funkci expand v Excelu s Javou a Aspose.Cells

Pokud potřebujete **použít funkci expand v Excelu** při generování tabulek z Javy, tento průvodce vám ukáže přesné kroky. Uvidíte, jak vytvořit sešit, vložit dynamický‑polecový vzorec `EXPAND`, vynutit výpočet a přečíst výsledek — vše s Aspose.Cells pro Javu.

Tutoriál pokrývá vše, co je potřeba k automatizaci Excelových vzorců, takže můžete vložit dynamická pole do reportů, dashboardů nebo datových pipeline bez ručního zásahu.

## Požadavky

* Java 17 nebo novější nainstalovaná.
* Maven nebo Gradle pro správu závislostí.
* Platná licence Aspose.Cells pro Java (nebo evaluační verze pro testování).
* Základní znalost syntaxe Javy a Excelových vzorců.

Následující sekce předpokládají standardní Maven projekt.

## Krok 1: Přidejte Aspose.Cells do svého projektu

Přidejte závislost Aspose.Cells do vašeho `pom.xml` (nebo ekvivalentního záznamu v Gradle). Tato knihovna poskytuje třídy `Workbook` a `Worksheet`, které jsou použity později.

```xml
<!-- pom.xml -->
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-cells</artifactId>
    <version>24.9</version> <!-- Use the latest stable version -->
</dependency>
```

> **Tip:** Udržujte knihovnu aktuální; novější verze přidávají podporu pro nejnovější Excel funkce, včetně `EXPAND`.

## Krok 2: Vytvořte nový sešit a vyberte první list

První řádek kódu vytvoří prázdný sešit. Aspose.Cells automaticky přidá výchozí list, který získáte pomocí indexu 0.

```java
import com.aspose.cells.*;

public class ExpandFunctionDemo {
    public static void main(String[] args) throws Exception {
        // Step 2: Create a new workbook and get the first worksheet
        Workbook workbook = new Workbook();               // creates an empty .xlsx file in memory
        Worksheet worksheet = workbook.getWorksheets().get(0);
```

Vytvoření sešitu v paměti znamená, že se souborový systém nedotýkáte, dokud jej výslovně neuložíte, což urychluje jednotkové testy a server‑side zpracování.

## Krok 3: Naplňte zdrojovou buňku (B1), na kterou bude funkce EXPAND odkazovat

`EXPAND` potřebuje zdrojovou hodnotu. V tomto příkladu umístíme číslo **42** do buňky **B1**. Hodnotu můžete nahradit odkazem na jinou oblast, vzorec nebo pojmenovanou oblast.

```java
        // Populate source cell B1 with a sample value
        worksheet.getCells().get("B1").putValue(42);
```

> **Proč je to důležité:** Funkce `EXPAND` rozšiřuje *hodnotu* B1 do většího pole; pokud B1 obsahuje vzorec, který vrací oblast, `EXPAND` tuto oblast rozšíří.

## Krok 4: Nastavte vzorec EXPAND v buňce A1

Nyní vložte dynamický‑polecový vzorec `EXPAND`. Syntaxe `=EXPAND(B1,5,3)` říká Excelu, aby vytvořil **pole 5 řádků × 3 sloupců**, které opakuje hodnotu z B1.

```java
        // Step 4: Set a formula that expands the range of B1 to a 5‑row by 3‑column array
        worksheet.getCells().get("A1").setFormula("=EXPAND(B1,5,3)");
```

Funkce `EXPAND` je součástí rodiny dynamických polí v Excelu, zavedené v Office 365. Aspose.Cells verze 24.9+ ji parsuje a vyhodnocuje bez potřeby živé instance Excelu.

## Krok 5: Vynutit výpočet všech vzorců

Aspose.Cells **ne**počítá vzorce automaticky při jejich nastavení. Musíte explicitně spustit výpočetní engine.

```java
        // Step 5: Force calculation of all formulas in the workbook
        workbook.calculateFormula();
```

Volání `calculateFormula()` zajistí, že výsledek `EXPAND` bude materializován v buňkách listu a bude přístupný přes API.

## Krok 6: Získat rozšířené hodnoty pole

Po výpočtu každá buňka v rozšířené oblasti obsahuje opakovanou zdrojovou hodnotu. Můžete číst libovolnou buňku; příklad čte buňku v levém horním rohu **A1**.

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

**Očekávaný výstup v konzoli**

```
A1 = 42
42	42	42	
42	42	42	
42	42	42	
42	42	42	
42	42	42	
```

Smyčka vytiskne celé 5 × 3 matice, což potvrzuje, že funkce `EXPAND` duplikovala zdrojovou hodnotu napříč požadovanými rozměry.

## Krok 7: Uložit sešit (volitelné)

Pokud chcete soubor prohlédnout v Excelu, uložte jej na disk. Uložený soubor zobrazí stejné rozšířené pole při otevření v nedávné verzi Excelu.

```java
        // Save the workbook for manual inspection
        workbook.save("ExpandFunctionDemo.xlsx");
    }
}
```

Ukládání je volitelné pro automatizované pipeline; sešit v paměti je dostačující pro další zpracování (např. streamování klientovi webu).

## Běžné varianty a okrajové případy

| Scénář | Jak přizpůsobit kód |
|----------|-----------------------|
| **Zdrojová buňka obsahuje oblast** | Nastavte `B1` na vzorec jako `=A10:C12` a ponechte stejný volání `EXPAND`; výsledné pole bude odpovídat velikosti zdrojové oblasti před rozšířením. |
| **Dynamický počet řádků nebo sloupců** | Nahraďte pevně zakódovaná čísla odkazy na buňky, např. `=EXPAND(B1, D1, E1)`, kde `D1` a `E1` obsahují požadované rozměry. |
| **Použití pojmenovaných oblastí** | Definujte pojmenovanou oblast v sešitu (`workbook.getNames().add("Source", "Sheet1!B1")`) a odkažte na ni ve vzorci: `=EXPAND(Source,5,3)`. |
| **Velká pole** | Pro pole větší než 10 000 buněk zvyšte paměťový rozpočet výpočetního enginu: `workbook.getSettings().setMemorySetting(MemorySetting.MEMORY_PREFERENCE);`. |
| **Chyby ve vzorcích** | Po `calculateFormula()` zkontrolujte `worksheet.getCells().get("A1").getErrorValue()`, abyste detekovali chyby `#VALUE!` nebo `#SPILL!`, které mohou vzniknout při nedostatečném prostoru. |

## Tipy pro spolehlivou automatizaci Excelu v Javě

* **Ověřte verzi Excelu** – `EXPAND` funguje pouze v Excelu 365/2021 nebo novějším. Pokud může cílové publikum používat starší verze, zvažte návrat k ručnímu vytváření pole.
* **Licencujte včas** – Aplikujte licenci Aspose.Cells před vytvořením sešitu (`License lic = new License(); lic.setLicense("Aspose.Total.Java.lic");`) aby se předešlo vodoznakům z evaluační verze.
* **Bezpečnost vláken** – Každá instance `Workbook` je vázána na jeden vlákno. Znovu používejte instanci pouze v tomto vlákně, aby nedošlo k závodním podmínkám.
* **Výkon** – Při zpracování mnoha sešitů znovu použijte jediný `CalculationEngine` (`workbook.getSettings().setCalculateFormulaEngine(CalculationEngineType.JAVA);`) pro snížení režie.

## Závěr

Nyní víte, jak **použít funkci expand v Excelu** z Javy pomocí Aspose.Cells. Tutoriál vás provedl vytvořením sešitu, vložením dynamického‑polecového vzorce `EXPAND`, vynucením výpočtu a čtením rozšířených hodnot. Dodržením těchto kroků můžete vložit výkonné Excelové vzorce do jakéhokoli Java‑založeného reportingu nebo datového zpracování.

Dále prozkoumejte související témata, jako jsou techniky **Excel dynamických polí** (`SEQUENCE`, `FILTER`, `SORT`) a pokročilejší **Java Excel automatizace** vzory, např. streamování velkých datových sad nebo integrace s Apache POI pro starší formáty. Experimentujte s různými zdrojovými oblastmi, proměnnými rozměry a ošetřením chyb, abyste si osvojili automatizaci Excelových vzorců v Javě.

## Co byste se měli naučit dál?

Následující tutoriály pokrývají úzce související témata, která staví na technikách předvedených v tomto průvodci. Každý zdroj obsahuje kompletní funkční příklady kódu s podrobnými vysvětleními, které vám pomohou osvojit si další funkce API a prozkoumat alternativní přístupy k implementaci ve vašich projektech.

- [Expand Array in Excel with Java – Step‑by‑Step Guide](/cells/english/java/spreadsheet-automation/expand-array-in-excel-with-java-step-by-step-guide/)
- [Dynamic Array Formulas in Java: Create Excel Workbook and Calculate All Formulas](/cells/english/java/calculation-engine/dynamic-array-formulas-in-java-create-excel-workbook-and-cal/)
- [How to Use SEQUENCE in Java Excel Workbook – Step‑by‑Step Guide](/cells/english/java/formulas-functions/how-to-use-sequence-in-java-excel-workbook-step-by-step-guid/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}