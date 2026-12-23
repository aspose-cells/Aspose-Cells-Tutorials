---
category: general
date: 2026-12-20
description: Gebruik de expand‑functie in Excel met Java om dynamische array‑formules
  te bouwen — stap‑voor‑stap gids voor Excel‑automatisering.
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
language: nl
lastmod: 2026-12-20
og_description: Gebruik de EXPAND-functie in Excel met Java om dynamische arrays te
  maken. Leer de volledige workflow, van het aanmaken van een werkmap tot het evalueren
  van formules.
og_image_alt: Screenshot of Java code creating an Excel workbook that uses the EXPAND
  function
og_title: Gebruik de expand‑functie in Excel met Java – volledige programmeergids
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
url: /nl/java/formulas-functions/how-to-use-expand-function-in-excel-with-java-and-aspose-cel/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Hoe de expand-functie in Excel te gebruiken met Java en Aspose.Cells

Als je de **expand-functie in Excel** moet gebruiken bij het genereren van spreadsheets vanuit Java, laat deze gids je de exacte stappen zien. Je ziet hoe je een werkmap maakt, een `EXPAND` dynamische‑array‑formule invoegt, de berekening forceert en het resultaat uitleest — allemaal met Aspose.Cells voor Java.

De tutorial behandelt alles wat nodig is om Excel‑formules te automatiseren, zodat je dynamische arrays kunt opnemen in rapporten, dashboards of gegevensverwerkings‑pijplijnen zonder handmatige tussenkomst.

## Vereisten

* Java 17 of later geïnstalleerd.
* Maven of Gradle om afhankelijkheden te beheren.
* Een geldige Aspose.Cells for Java‑licentie (of de evaluatieversie voor testen).
* Basiskennis van Java‑syntaxis en Excel‑formules.

De volgende secties gaan uit van een standaard Maven‑project.

## Stap 1: Voeg Aspose.Cells toe aan je project

Voeg de Aspose.Cells‑afhankelijkheid toe aan je `pom.xml` (of het equivalente Gradle‑item). Deze bibliotheek levert de `Workbook`‑ en `Worksheet`‑klassen die later worden gebruikt.

```xml
<!-- pom.xml -->
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-cells</artifactId>
    <version>24.9</version> <!-- Use the latest stable version -->
</dependency>
```

> **Pro tip:** Houd de bibliotheek up‑to‑date; nieuwere versies voegen ondersteuning toe voor de nieuwste Excel‑functies, inclusief `EXPAND`.

## Stap 2: Maak een nieuwe werkmap en selecteer het eerste werkblad

De eerste regel code maakt een lege werkmap. Aspose.Cells voegt automatisch een standaard werkblad toe, dat je ophaalt met index 0.

```java
import com.aspose.cells.*;

public class ExpandFunctionDemo {
    public static void main(String[] args) throws Exception {
        // Step 2: Create a new workbook and get the first worksheet
        Workbook workbook = new Workbook();               // creates an empty .xlsx file in memory
        Worksheet worksheet = workbook.getWorksheets().get(0);
```

Het maken van de werkmap in het geheugen betekent dat je het bestandssysteem pas aanraakt wanneer je expliciet opslaat, wat unit‑tests en server‑side verwerking versnelt.

## Stap 3: Vul de broncel (B1) in waar de EXPAND‑functie naar verwijst

`EXPAND` heeft een bronwaarde nodig. In dit voorbeeld plaatsen we het getal **42** in cel **B1**. Je kunt de waarde vervangen door een verwijzing naar een ander bereik, een formule of een benoemd bereik.

```java
        // Populate source cell B1 with a sample value
        worksheet.getCells().get("B1").putValue(42);
```

**Waarom dit belangrijk is:** De `EXPAND`‑functie breidt de *waarde* van B1 uit tot een grotere array; als B1 een formule bevat die een bereik retourneert, zal `EXPAND` dat bereik in plaats daarvan propageren.

## Stap 4: Stel de EXPAND‑formule in A1 in

Voeg nu de `EXPAND` dynamische‑array‑formule in. De syntaxis `=EXPAND(B1,5,3)` vertelt Excel om een **5‑rijen bij 3‑kolommen** grote array te maken die de waarde uit B1 herhaalt.

```java
        // Step 4: Set a formula that expands the range of B1 to a 5‑row by 3‑column array
        worksheet.getCells().get("A1").setFormula("=EXPAND(B1,5,3)");
```

De `EXPAND`‑functie maakt deel uit van de dynamische‑array‑familie van Excel die werd geïntroduceerd in Office 365. Aspose.Cells versie 24.9+ parseert en evalueert deze zonder een live Excel‑instantie.

## Stap 5: Forceer de berekening van alle formules

Aspose.Cells **berekent** formules niet automatisch wanneer je ze instelt. Je moet de berekeningsengine expliciet aanroepen.

```java
        // Step 5: Force calculation of all formulas in the workbook
        workbook.calculateFormula();
```

Het aanroepen van `calculateFormula()` zorgt ervoor dat het `EXPAND`‑resultaat wordt gematerialiseerd in de werkbladcellen, waardoor het toegankelijk is via de API.

## Stap 6: Haal de uitgebreide array‑waarden op

Na de berekening bevat elke cel in het uitgebreide gebied de herhaalde bronwaarde. Je kunt elke cel uitlezen; het voorbeeld leest de linkerbovenste cel **A1**.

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

**Verwachte console‑output**

```
A1 = 42
42	42	42	
42	42	42	
42	42	42	
42	42	42	
42	42	42	
```

De lus print de volledige 5 × 3‑matrix, wat bevestigt dat de `EXPAND`‑functie de bronwaarde heeft gedupliceerd over de gevraagde dimensies.

## Stap 7: Sla de werkmap op (optioneel)

Als je het bestand in Excel wilt inspecteren, sla het dan op schijf op. Het opgeslagen bestand toont dezelfde uitgebreide array wanneer het wordt geopend in een recente versie van Excel.

```java
        // Save the workbook for manual inspection
        workbook.save("ExpandFunctionDemo.xlsx");
    }
}
```

Opslaan is optioneel voor geautomatiseerde pipelines; de werkmap in het geheugen is voldoende voor verdere verwerking (bijv. streaming naar een webclient).

## Veelvoorkomende variaties en randgevallen

| Scenario | Hoe de code aan te passen |
|----------|----------------------------|
| **Broncel bevat een bereik** | Stel `B1` in op een formule zoals `=A10:C12` en behoud dezelfde `EXPAND`‑aanroep; de resulterende array zal overeenkomen met de grootte van het bronbereik vóór uitbreiding. |
| **Dynamisch aantal rijen of kolommen** | Vervang de hard‑gecodeerde getallen door celverwijzingen, bijv. `=EXPAND(B1, D1, E1)`, waarbij `D1` en `E1` de gewenste dimensies bevatten. |
| **Gebruik van benoemde bereiken** | Definieer een benoemd bereik in de werkmap (`workbook.getNames().add("Source", "Sheet1!B1")`) en verwijs ernaar in de formule: `=EXPAND(Source,5,3)`. |
| **Grote arrays** | Voor arrays groter dan 10 000 cellen, vergroot je het geheugenbudget van de berekeningsengine: `workbook.getSettings().setMemorySetting(MemorySetting.MEMORY_PREFERENCE);`. |
| **Formule‑fouten** | Na `calculateFormula()` controleer je `worksheet.getCells().get("A1").getErrorValue()` om `#VALUE!`‑ of `#SPILL!`‑fouten te detecteren die kunnen ontstaan door onvoldoende ruimte. |

## Tips voor betrouwbare Java‑Excel‑automatisering

* **Valideer Excel‑versie** – `EXPAND` werkt alleen in Excel 365/2021 of later. Als de doelgroep mogelijk oudere versies gebruikt, overweeg dan terug te vallen op handmatige array‑constructie.
* **Licentie vroeg** – Pas je Aspose.Cells‑licentie toe vóór het maken van de werkmap (`License lic = new License(); lic.setLicense("Aspose.Total.Java.lic");`) om evaluatiewatermerken te vermijden.
* **Thread‑veiligheid** – Elke `Workbook`‑instantie is beperkt tot één thread. Hergebruik de instantie alleen binnen die thread om race‑condities te voorkomen.
* **Prestaties** – Bij het verwerken van veel werkmappen, hergebruik een enkele `CalculationEngine` (`workbook.getSettings().setCalculateFormulaEngine(CalculationEngineType.JAVA);`) om overhead te verminderen.

## Conclusie

Je weet nu hoe je de **expand‑functie in Excel** vanuit Java kunt gebruiken met Aspose.Cells. De tutorial heeft je stap voor stap geleid door het maken van een werkmap, het invoegen van een `EXPAND` dynamische‑array‑formule, het forceren van de berekening en het uitlezen van de uitgebreide waarden. Door deze stappen te volgen kun je krachtige Excel‑formules in elke Java‑gebaseerde rapportage‑ of gegevensverwerkings‑workflow integreren.

Vervolgens kun je gerelateerde onderwerpen verkennen, zoals **Excel dynamische array**‑technieken (`SEQUENCE`, `FILTER`, `SORT`) en diepere **Java Excel‑automatisering**‑patronen zoals het streamen van grote datasets of integratie met Apache POI voor legacy‑formaten. Experimenteer met verschillende bronbereiken, variabele dimensies en foutafhandeling om Excel‑formule‑automatisering in Java te beheersen.

## Wat moet je hierna leren?

De volgende tutorials behandelen nauw verwante onderwerpen die voortbouwen op de technieken die in deze gids worden getoond. Elke bron bevat volledige werkende code‑voorbeelden met stap‑voor‑stap uitleg om je te helpen extra API‑functies onder de knie te krijgen en alternatieve implementatie‑benaderingen in je eigen projecten te verkennen.

- [Uitgebreide array in Excel met Java – Stapsgewijze gids](/cells/english/java/spreadsheet-automation/expand-array-in-excel-with-java-step-by-step-guide/)
- [Dynamische array‑formules in Java: Excel‑werkmap maken en alle formules berekenen](/cells/english/java/calculation-engine/dynamic-array-formulas-in-java-create-excel-workbook-and-cal/)
- [Hoe SEQUENCE te gebruiken in Java Excel‑werkmap – Stapsgewijze gids](/cells/english/java/formulas-functions/how-to-use-sequence-in-java-excel-workbook-step-by-step-guid/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}