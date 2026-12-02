---
category: general
date: 2026-12-02
description: Hogyan duplikáljuk a pivot táblákat az Excelben az Aspose.Cells Java
  segítségével. Tanulja meg, hogyan másolhat sorokat, megőrizheti a pivot táblákat,
  és hatékonyan mentheti a munkafüzetet.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to duplicate pivot
- how to copy rows
- copy rows excel workbook
- copy rows with pivot
- aspose.cells copy rows
language: hu
lastmod: 2026-12-02
og_description: Hogyan duplikálhatók a pivot táblák az Aspose.Cells Java segítségével.
  Kövesse ezt a lépésről‑lépésre útmutatót a sorok másolásához, a pivot érintetlen
  megtartásához és a munkafüzet mentéséhez.
og_image_alt: Screenshot showing how to duplicate pivot tables by copying rows in
  an Excel workbook
og_title: Pivot táblák duplikálása Excelben az Aspose.Cells Java-val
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
title: Hogyan lehet duplikálni a pivot táblákat az Aspose.Cells Java használatával
url: /hu/java/excel-pivot-tables/how-to-duplicate-pivot-tables-using-aspose-cells-java/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Hogyan duplikáljunk pivot táblákat az Aspose.Cells Java segítségével

Ha **hogyan duplikáljon pivot** táblákat szeretne egy Excel munkafüzetben, ez az útmutató egy teljes, azonnal futtatható megoldást mutat be. Az eredeti pivotot tartalmazó sorok másolásával az Aspose.Cells automatikusan létrehoz egy duplikált pivotot az új helyen, megőrizve az összes adatkapcsolatot és formázást.

Sorok másolása Excelben nehézkes lehet, ha pivot tábla is szerepel, de az Aspose.Cells kezeli a háttérben lévő tartománylogikát. Az alábbi szakaszokban láthatja, hogyan **hogyan másolja a sorokat**, tartsa meg a pivotot érintetlenül, és mentse el a módosított fájlt – mindezt egyszerű Java kóddal.

## Előfeltételek

- Java 17 (vagy újabb) telepítve és konfigurálva legyen az IDE-jében.
- Aspose.Cells for Java 23.9 vagy újabb. Letöltheti a [Aspose weboldalról](https://purchase.aspose.com/).
- Egy Excel munkafüzet (`input.xlsx`), amely legalább egy pivot táblát tartalmaz az első munkalapon.
- Alapvető ismeretek a Java projekt struktúrájáról és a Maven/Gradle függőségkezelésről.

## 1. lépés: A pivot táblát tartalmazó munkafüzet betöltése

Az első művelet a forrás munkafüzet megnyitása. Az Aspose.Cells beolvassa a fájlt egy `Workbook` objektumba, amely hozzáférést biztosít minden munkalaphoz, cellához és pivot táblához.

```java
import com.aspose.cells.*;

public class CopyPivotTableTutorial {
    public static void main(String[] args) throws Exception {
        // Load the workbook that contains the pivot table
        Workbook workbook = new Workbook("YOUR_DIRECTORY/input.xlsx");
```

**Miért fontos ez:**  
A fájl betöltése egy memóriában létező reprezentációt hoz létre, így a későbbi műveletek, például a **pivotos sorok másolása**, a lemezen lévő eredeti fájlt módosítás nélkül hajthatók végre.

## 2. lépés: A pivotot tartalmazó munkalap elérése

A legtöbb munkafüzet az első lapon helyezi el a pivotot, de bármelyik lapot kiválaszthatja index vagy név alapján. Itt az első munkalapot (`0`‑alapú index) kapjuk meg.

```java
        // Access the first worksheet where the pivot table resides
        Worksheet worksheet = workbook.getWorksheets().get(0);
```

**Tipp:**  
Ha több pivotja van, használja a `worksheet.getPivotTables().get(index)` metódust, hogy a sorok másolása előtt egy konkrét pivotot célozzon meg.

## 3. lépés: Sorok 0‑20 másolása a 30‑as sorra (pivot duplikálása)

A `copyRows` metódus egy teljes sorblokkot másol, beleértve a beágyazott pivot táblákat is. Az alábbi hívás a 0‑20 sorokat másolja, és a duplikátumot a 30‑as sorban helyezi el.

```java
        // Copy rows 0‑20 to start at row 30.
        // This range copy also duplicates the pivot table within the new area.
        worksheet.getCells().copyRows(0, 20, 30);
```

**Hogyan működik:**  
- `firstRow` = 0 – a másolandó első sor indexe (nulla‑alapú).  
- `totalRows` = 20 – a másolandó sorok száma.  
- `newRowIndex` = 30 – a cél kezdősora.  

Mivel a forrás tartomány pivotot tartalmaz, az Aspose.Cells automatikusan létrehoz egy új pivot definíciót a cél tartományban. Ez a **hogyan duplikáljon pivot** lényege, anélkül, hogy manuálisan újra kellene hozni a pivot gyorsítótárat.

### Gyakori változatok

| Változat | Kódrészlet | Mikor használjuk |
|-----------|--------------|-------------|
| Más tartomány másolása | `worksheet.getCells().copyRows(5, 10, 50);` | Amikor a pivot későbbi sorban kezdődik. |
| Csak az eredeti formázás megőrzése | `CopyOptions options = new CopyOptions(); options.setPasteType(PasteType.ALL); worksheet.getCells().copyRows(0, 20, 30, options);` | Ha finomhangolt vezérlésre van szükség a másolt elemek felett. |
| Több pivot duplikálása | Iteráljon a `worksheet.getPivotTables()`-en, és hívja meg a `copyRows`-t minden pivot tartományára. | Munkafüzetek, ahol több pivot tábla van ugyanazon a lapon. |

## 4. lépés: A módosított munkafüzet mentése

A másolási művelet után írja vissza a munkafüzetet a lemezre. Felülírhatja az eredeti fájlt, vagy létrehozhat egy újat.

```java
        // Save the modified workbook with the copied pivot table
        workbook.save("YOUR_DIRECTORY/output.xlsx");
    }
}
```

**Az eredmény ellenőrzése:**  
Nyissa meg az `output.xlsx` fájlt Excelben. Látni fogja, hogy az eredeti pivot tábla változatlan maradt, plusz egy második pivot, amely a 31‑es sorban kezdődik (mivel a sorok nulla‑alapúak, a 30‑as sor a 31‑ik sor). Az összes adatmező, szűrő és számított elem megmarad.

## Teljes, futtatható példa

Összeállítva, itt a teljes program, amelyet beilleszthet egy Java osztályba és azonnal futtathat:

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

**Várható kimenet:**  
- `output.xlsx` tartalmazza az eredeti pivotot az eredeti helyén.  
- Egy második pivot jelenik meg a 31‑es sorban, tükrözve az eredeti elrendezést és adatforrást.  

Most már használhatja a duplikált pivotot összehasonlító elemzéshez, különböző időszakok jelentéséhez, vagy egyszerűen biztonsági másolatként.

## Szélsőséges esetek és legjobb gyakorlatok

### 1. Több pivot tábla ugyanazon a lapon
Ha a forrás tartomány több pivotot tartalmaz, a `copyRows` **összes** pivotot duplikál ebben a tartományban. Egyetlen pivot másolásához először izolálja annak tartományát:

```java
int pivotStart = worksheet.getPivotTables().get(0).getRow();
int pivotRows = worksheet.getPivotTables().get(0).getRowCount();
worksheet.getCells().copyRows(pivotStart, pivotRows, newRow);
```

### 2. Nagy munkafüzetek
Ezrek sorok másolása memóriát fogyaszthat. Használja a `Workbook.setMemorySetting(MemorySetting.MEMORY_PREFERENCE)` metódust, hogy az Aspose.Cells alacsony memória módot használjon.

### 3. Az eredeti pivotra hivatkozó képletek megőrzése
Az eredeti pivotra mutató képletek változatlanok maradnak. Ha azt szeretné, hogy az új pivotra hivatkozzanak, a másolás után módosítsa a képleteket:

```java
worksheet.getCells().replace("\\$A\\$1", "$A$31", new ReplaceOptions(ReplaceOptions.REGEX));
```

### 4. Ha a pivot külső adatforrást használ
A duplikált pivot továbbra is ugyanazt a külső kapcsolatot használja. Győződjön meg róla, hogy a kapcsolat még érvényes, vagy hozza létre újra a `PivotTable.setDataSource()` segítségével.

### 5. Sorok másolása pivot nélkül
Ha a forrás tartomány **nem** tartalmaz pivotot, a `copyRows` úgy viselkedik, mint egy normál sor másolás. Ez hasznos, ha **sorokat szeretne másolni Excel munkafüzetben** más célokra, például fejlécsorok áthelyezésére.

## Gyakran ismételt kérdések

**K: A `copyRows` másolja-e a cella stílusokat is?**  
Igen. Alapértelmezés szerint az Aspose.Cells másolja az értékeket, képleteket, formátumokat és az egyesített cellákat. Használja a `CopyOptions`-t a viselkedés módosításához.

**K: Másolhatok sorokat egy másik munkalapra?**  
Nem közvetlenül a `copyRows`-szal. Ehelyett másolja a tartományt egy `Range` objektumba, majd használja a `range.copy(anotherWorksheet.getCells())` metódust.

**K: Mi van, ha a cél sor már tartalmaz adatot?**  
A metódus felülírja a meglévő sorokat a cél indexnél kezdve. Ha meg kell őriznie őket, először törölje a cél sorokat.

## Következtetés

Most már tudja, **hogyan duplikáljon pivot** táblákat egy Excel munkafüzetben az Aspose.Cells Java `copyRows` metódusának használatával

## Mit érdemes következőként megtanulni?

A következő oktatóanyagok szorosan kapcsolódó témákat fednek le, amelyek a jelen útmutatóban bemutatott technikákra épülnek. Minden forrás teljes, működő kódrészleteket tartalmaz lépésről‑lépésre magyarázatokkal, hogy segítsen elsajátítani további API funkciókat és alternatív megvalósítási megközelítéseket saját projektjeiben.

- [Hogyan másoljunk pivot táblát Java-ban az Aspose.Cells segítségével – lépésről‑lépésre útmutató](/cells/english/java/excel-pivot-tables/how-to-copy-pivot-table-in-java-with-aspose-cells-step-by-st/)
- [Hogyan másoljunk pivot táblákat Excel munkafüzetek között Java-ban](/cells/english/java/excel-pivot-tables/how-to-copy-pivot-tables-between-excel-workbooks-in-java/)
- [Hogyan hozzunk létre pivot táblákat Excelben az Aspose.Cells for Java&#58; Átfogó útmutató](/cells/english/java/data-analysis/create-pivot-tables-excel-aspose-cells-java/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}