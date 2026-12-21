---
category: general
date: 2026-12-20
description: Használja az EXPAND függvényt Excelben Java-val dinamikus tömbképletek
  létrehozásához – lépésről lépésre útmutató az Excel automatizálásához.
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
language: hu
lastmod: 2026-12-20
og_description: Használd az expand függvényt az Excelben Java-val dinamikus tömbök
  létrehozásához. Ismerd meg a teljes munkafolyamatot, a munkafüzet létrehozásától
  a képlet kiértékeléséig.
og_image_alt: Screenshot of Java code creating an Excel workbook that uses the EXPAND
  function
og_title: Az expand függvény használata Excelben Java-val – teljes programozási útmutató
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
url: /hu/java/formulas-functions/how-to-use-expand-function-in-excel-with-java-and-aspose-cel/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Hogyan használjuk az expand függvényt Excelben Java-val és az Aspose.Cells-szel

Ha **az expand függvényt szeretné használni Excelben** Java‑ból generált táblázatok létrehozásakor, ez az útmutató pontos lépéseket mutat. Megmutatjuk, hogyan hozhat létre egy munkafüzetet, hogyan szúrhat be egy `EXPAND` dinamikus‑tömb képletet, hogyan kényszerítheti a számítást, és hogyan olvashatja ki az eredményt – mindezt az Aspose.Cells for Java segítségével.

Az útmutató mindent lefed, ami az Excel képletek automatizálásához szükséges, így dinamikus tömböket ágyazhat be jelentésekbe, műszerfalakba vagy adatfeldolgozó csővezetékekbe manuális beavatkozás nélkül.

## Előfeltételek

Mielőtt elkezdené, győződjön meg róla, hogy rendelkezik:

* Java 17 vagy újabb telepítve.
* Maven vagy Gradle a függőségek kezeléséhez.
* Érvényes Aspose.Cells for Java licenc (vagy a teszteléshez elérhető értékelő verzió).
* Alapvető ismeretek a Java szintaxisról és az Excel képletekről.

A következő szakaszok egy szabványos Maven projektet feltételeznek.

## 1. lépés: Aspose.Cells hozzáadása a projekthez

Adja hozzá az Aspose.Cells függőséget a `pom.xml` fájlhoz (vagy a megfelelő Gradle bejegyzéshez). Ez a könyvtár biztosítja a később használt `Workbook` és `Worksheet` osztályokat.

```xml
<!-- pom.xml -->
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-cells</artifactId>
    <version>24.9</version> <!-- Use the latest stable version -->
</dependency>
```

> **Pro tipp:** Tartsa a könyvtárat naprakészen; az újabb verziók támogatják a legújabb Excel függvényeket, köztük az `EXPAND`‑et.

## 2. lépés: Új munkafüzet létrehozása és az első munkalap kiválasztása

Az első kódsor egy üres munkafüzetet hoz létre. Az Aspose.Cells automatikusan hozzáad egy alapértelmezett munkalapot, amelyet az 0‑ás indexszel kérhet le.

```java
import com.aspose.cells.*;

public class ExpandFunctionDemo {
    public static void main(String[] args) throws Exception {
        // Step 2: Create a new workbook and get the first worksheet
        Workbook workbook = new Workbook();               // creates an empty .xlsx file in memory
        Worksheet worksheet = workbook.getWorksheets().get(0);
```

A munkafüzet memóriában történő létrehozása azt jelenti, hogy a fájlrendszert csak akkor érinti, ha kifejezetten ment, ami felgyorsítja az egységteszteket és a szerveroldali feldolgozást.

## 3. lépés: A forráscellá (B1) feltöltése, amelyre az EXPAND függvény hivatkozni fog

`EXPAND`-nek szüksége van egy forrásértékre. Ebben a példában a **42** számot helyezzük a **B1** cellába. A értéket helyettesítheti egy másik tartományra, egy képletre vagy egy névvel ellátott tartományra mutató hivatkozással.

```java
        // Populate source cell B1 with a sample value
        worksheet.getCells().get("B1").putValue(42);
```

> **Miért fontos:** Az `EXPAND` függvény a B1 *értékét* egy nagyobb tömbbe terjeszti; ha a B1 egy tartományt visszaadó képletet tartalmaz, az `EXPAND` azt a tartományt fogja továbbadni.

## 4. lépés: Az EXPAND képlet beállítása az A1 cellában

Most szúrja be az `EXPAND` dinamikus‑tömb képletet. Az `=EXPAND(B1,5,3)` szintaxis azt mondja az Excelnek, hogy hozzon létre egy **5 soros és 3 oszlopos** tömböt, amely megismétli a B1 értékét.

```java
        // Step 4: Set a formula that expands the range of B1 to a 5‑row by 3‑column array
        worksheet.getCells().get("A1").setFormula("=EXPAND(B1,5,3)");
```

Az `EXPAND` függvény az Excel dinamikus‑tömb családjának része, amelyet az Office 365 bevezetett. Az Aspose.Cells 24.9+ verziója képes értelmezni és kiértékelni anélkül, hogy élő Excel példányra lenne szükség.

## 5. lépés: Minden képlet számításának kényszerítése

Az Aspose.Cells **nem** számítja ki automatikusan a képleteket, amikor beállítja őket. Kifejezetten meg kell hívnia a számítási motorot.

```java
        // Step 5: Force calculation of all formulas in the workbook
        workbook.calculateFormula();
```

A `calculateFormula()` hívása biztosítja, hogy az `EXPAND` eredménye megjelenjen a munkalap celláiban, így az API-n keresztül elérhető lesz.

## 6. lépés: A kiterjesztett tömb értékeinek lekérése

A számítás után a kiterjesztett terület minden cellája a megismételt forrásértéket tartalmazza. Bármely cellát kiolvashatja; a példában a bal‑felső **A1** cellát olvassuk.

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

**Várt konzolkimenet**

```
A1 = 42
42	42	42	
42	42	42	
42	42	42	
42	42	42	
42	42	42	
```

A ciklus kiírja a teljes 5 × 3 mátrixot, megerősítve, hogy az `EXPAND` függvény megduplázta a forrásértéket a kért dimenziókban.

## 7. lépés: A munkafüzet mentése (opcionális)

Ha szeretné megtekinteni a fájlt Excelben, mentse le a lemezre. A mentett fájl ugyanazt a kiterjesztett tömböt fogja mutatni, ha egy újabb Excel verzióval nyitja meg.

```java
        // Save the workbook for manual inspection
        workbook.save("ExpandFunctionDemo.xlsx");
    }
}
```

A mentés opcionális az automatizált csővezetékekhez; a memóriában lévő munkafüzet elegendő a további feldolgozáshoz (pl. streaming egy webkliensnek).

## Gyakori variációk és szélhelyzetek

| Szenárió | Hogyan kell módosítani a kódot |
|----------|-------------------------------|
| **Forráscellában tartomány** | Állítsa be a `B1`-et egy olyan képletre, mint `=A10:C12`, és tartsa meg ugyanazt az `EXPAND` hívást; az eredményül kapott tömb a kiterjesztés előtt a forrás tartomány méretével egyező lesz. |
| **Dinamikus sor vagy oszlop szám** | Cserélje le a keménykódolt számokat cellahivatkozásokra, pl. `=EXPAND(B1, D1, E1)`, ahol a `D1` és `E1` a kívánt dimenziókat tartalmazzák. |
| **Névvel ellátott tartományok használata** | Definiáljon egy névvel ellátott tartományt a munkafüzetben (`workbook.getNames().add("Source", "Sheet1!B1")`) és hivatkozzon rá a képletben: `=EXPAND(Source,5,3)`. |
| **Nagy tömbök** | 10 000 cellánál nagyobb tömbök esetén növelje a számítási motor memóriakeretét: `workbook.getSettings().setMemorySetting(MemorySetting.MEMORY_PREFERENCE);`. |
| **Képlet hibák** | A `calculateFormula()` után ellenőrizze a `worksheet.getCells().get("A1").getErrorValue()` értéket, hogy észlelje a `#VALUE!` vagy `#SPILL!` hibákat, amelyek a nem elegendő hely miatt fordulhatnak elő. |

## Tippek a megbízható Java Excel automatizáláshoz

* **Excel verzió ellenőrzése** – az `EXPAND` csak az Excel 365/2021 vagy újabb verzióiban működik. Ha a célközönség régebbi verziókat használhat, fontolja meg a manuális tömbkészítésre való visszatérést.
* **Licenc korai alkalmazása** – Alkalmazza az Aspose.Cells licencet a munkafüzet létrehozása előtt (`License lic = new License(); lic.setLicense("Aspose.Total.Java.lic");`), hogy elkerülje a kiértékelési vízjeleket.
* **Szálbiztonság** – Minden `Workbook` példány egyetlen szálhoz van kötve. Használja újra a példányt csak azon a szálon, hogy elkerülje a versenyhelyzeteket.
* **Teljesítmény** – Sok munkafüzet feldolgozásakor használjon egyetlen `CalculationEngine` példányt (`workbook.getSettings().setCalculateFormulaEngine(CalculationEngineType.JAVA);`), hogy csökkentse a terhelést.

## Következtetés

Most már tudja, hogyan **használja az expand függvényt Excelben** Java‑ból az Aspose.Cells segítségével. Az útmutató végigvezette a munkafüzet létrehozásán, egy `EXPAND` dinamikus‑tömb képlet beillesztésén, a számítás kényszerítésén és a kiterjesztett értékek kiolvasásán. E lépések követésével bármely Java‑alapú jelentéskészítési vagy adatfeldolgozó munkafolyamatba beágyazhat erőteljes Excel képleteket.

Ezután fedezze fel a kapcsolódó témákat, például az **Excel dinamikus tömb** technikákat (`SEQUENCE`, `FILTER`, `SORT`) és a mélyebb **Java Excel automatizálás** mintákat, mint a nagy adathalmazok streamingje vagy az Apache POI integrálása régi formátumokhoz. Kísérletezzen különböző forrás tartományokkal, változó dimenziókkal és hibakezeléssel, hogy mesterré váljon az Excel képlet automatizálásában Java‑ban.

## Mit érdemes még megtanulni?

A következő útmutatók szorosan kapcsolódó témákat fednek le, amelyek a jelen útmutatóban bemutatott technikákra épülnek. Minden forrás teljes, működő kódrészleteket tartalmaz lépésről‑lépésre magyarázatokkal, hogy segítsen elsajátítani további API funkciókat és alternatív megvalósítási megközelítéseket a saját projektjeiben.

- [Expand Array in Excel with Java – Lépésről‑lépésre útmutató](/cells/english/java/spreadsheet-automation/expand-array-in-excel-with-java-step-by-step-guide/)
- [Dinamikus tömb képletek Java‑ban: Excel munkafüzet létrehozása és minden képlet kiszámítása](/cells/english/java/calculation-engine/dynamic-array-formulas-in-java-create-excel-workbook-and-cal/)
- [Hogyan használjuk a SEQUENCE‑t Java Excel munkafüzetben – Lépésről‑lépésre útmutató](/cells/english/java/formulas-functions/how-to-use-sequence-in-java-excel-workbook-step-by-step-guid/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}