---
date: 2026-12-28
description: Ismerje meg, hogyan adhat hozzá tooltip-eket, data label-eket, és változtathatja
  meg a chart type-ot az Excel charts-ban az Aspose.Cells for Java használatával –
  lépésről‑lépésre útmutató interaktív példákkal.
images:
- /java/advanced-excel-charts/chart-interactivity/og-image.png
keywords:
- how to add tooltips
- how to change chart
- add data labels excel
- how to add labels
- export chart to html
lastmod: 2026-12-28
linktitle: Excel chart típusának módosítása
og_description: Ismerje meg, hogyan adhat hozzá tooltip-eket, data label-eket, és
  módosíthatja a chart type-ot az Excel charts-ban az Aspose.Cells for Java segítségével
  – részletes, lépésről‑lépésre útmutató, amely bemutatja, hogyan hozhat létre interaktív,
  exportálásra kész chartokat webes irányítópultokhoz.
og_image_alt: 'Developer guide: Adding tooltips and data labels to Excel charts with
  Aspose.Cells for Java'
og_title: Hogyan adjon hozzá tooltip-eket és data label-eket az Excel charts-hoz Java-ban
schemas:
- author: Aspose
  dateModified: '2026-12-28'
  description: Learn how to add tooltips, data labels, and change chart type in Excel
    charts using Aspose.Cells for Java – step‑by‑step guide with interactive examples.
  headline: How to add tooltips and data labels to Excel charts in Java
  type: TechArticle
- questions:
  - answer: You need to create a new chart with the desired `ChartType`. Aspose.Cells
      does not provide an in‑place type conversion, so remove the old chart and add
      a new one.
    question: How can I change the chart type after it’s created?
  - answer: Yes. Use the `DataLabel` properties such as `setFontSize`, `setFontColor`,
      and `setBackgroundColor` to style the tooltip text.
    question: Can I customize the appearance of tooltips?
  - answer: Export the workbook to an HTML or XLSX file and use JavaScript on the
      client side to capture click events on chart elements.
    question: How do I handle user interactions in a web application?
  - answer: Visit the [Aspose.Cells Java API Reference](https://reference.aspose.com/cells/java/)
      for a full list of chart‑related classes and methods.
    question: Where can I find more examples and documentation?
  type: FAQPage
second_title: Aspose.Cells Java Excel Processing API
tags:
- Aspose.Cells
- Java chart
- Excel interactivity
- tooltips
- data labels
title: Hogyan adjon hozzá tooltip-eket és data label-eket az Excel charts-hoz Java-ban
url: /hu/java/advanced-excel-charts/chart-interactivity/
weight: 19
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Adjon adatcímkéket az Excel diagramhoz és változtassa meg a diagram típusát – Aspose.Cells Java

Az interaktív diagramok új szintre emelik az Excel jelentéseit, és a **hogyan adjunk hozzá tooltip-eket** lehetővé teszi, hogy az információ azonnal olvasható legyen. Ebben az oktatóanyagban megtanulja, hogyan **adjunk adatcímkéket az Excel diagramhoz**, **változtassuk meg a diagram típusát**, és hogyan hozzunk létre interaktív Java megoldásokat az Aspose.Cells segítségével. Megmutatjuk, hogyan adjon hozzá tooltip-eket és egy egyszerű drill‑down hiperhivatkozást, hogy a közönség mélyebben felfedezhesse az adatokat.

## Gyors válaszok
- **Melyik könyvtárat használják?** Aspose.Cells for Java  
- **Módosíthatom a diagram típusát?** Igen – egyszerűen módosítsa a `ChartType` enumot a diagram létrehozásakor.  
- **Hogyan adhatok hozzá tooltip-eket egy diagramhoz?** Használja az adatcímke API‑t (`setHasDataLabels(true)`) és engedélyezze az érték megjelenítését.  
- **Támogatott a drill‑down?** Csatolhat hiperhivatkozásokat az adatpontokhoz az alapvető drill‑down viselkedéshez.  
- **Előfeltételek?** Java IDE, Aspose.Cells JAR, és egy Excel fájl mintadatokkal.

## Mi az a tooltip hozzáadása?

**Hogyan adjunk hozzá tooltip-eket** az a folyamat, amely lehetővé teszi a hover‑over szöveg megjelenítését, amely egy adatpont értékét vagy egyéni információt mutat egy Excel diagramon. Az Aspose.Cells-ben ez a diagram adatcímke beállításain keresztül valósul meg. A tooltip-ek segítik a felhasználókat gyorsan megérteni az adatokat anélkül, hogy a diagramot túlzsúfolnák, és testre szabhatók betűtípus, szín és formátum szerint.

## Miért használjunk interaktív diagramokat az Aspose.Cells-szel?

Az Aspose.Cells támogatja a **50+ bemeneti és kimeneti formátumot** – köztük az XLSX, CSV, PDF és HTML formátumokat – és képes több mint **1 000 munkalappal** rendelkező munkafüzeteket feldolgozni anélkül, hogy a teljes fájlt a memóriába töltené, így gyors, szerver‑oldali diagramgenerálást biztosít vállalati jelentésekhez. Az interaktív diagramok lehetővé teszik hiperhivatkozások beágyazását, dinamikus adatfrissítéseket és exportálást web‑barát formátumokba, így ideálisak irányítópultok és jelentésportálok számára.

## Előfeltételek

Mielőtt elkezdenénk, győződjön meg róla, hogy a következőkkel rendelkezik:

- Java fejlesztői környezet (JDK 8+ ajánlott)  
- Aspose.Cells for Java könyvtár (letölthető a [Aspose.Cells for Java letöltési oldalról](https://releases.aspose.com/cells/java/))  
- Minta munkafüzet (`data.xlsx`) a megjeleníteni kívánt adatokkal  

## 1. lépés: Java projekt beállítása

1. Hozzon létre egy új Java projektet a kedvenc IDE-jében (IntelliJ IDEA, Eclipse, stb.).  
2. Adja hozzá az Aspose.Cells JAR-t a projekt build útvonalához vagy Maven/Gradle függőségekhez.

## 2. lépés: adatok betöltése

A diagramokkal való munka előtt először be kell tölteni egy munkafüzetet a memóriába.

A `Workbook` osztály egy Excel fájlt képvisel, a `Worksheet` pedig egyetlen munkalapot a fájlon belül.

```java
// Load the Excel file
Workbook workbook = new Workbook("data.xlsx");
Worksheet worksheet = workbook.getWorksheets().get(0);
```

## Hogyan változtassuk meg a diagram típusát az Aspose.Cells-ben?

Hozzon létre egy új diagramot a kívánt `ChartType` enummal; az Aspose.Cells nem módosítja egy meglévő diagram típusát helyben, ezért friss diagramot kell hozzáadni a megfelelő típussal, és opcionálisan el kell távolítani a régit. Ez a megközelítés garantálja, hogy az összes sorozat és tengely helyesen újraépül az új vizuális ábrázoláshoz.

## 3. lépés: diagram létrehozása (és a típusának módosítása)

Bármelyik diagram típust kiválaszthatja, amely illeszkedik az elemzéséhez. Az alábbiakban egy **column chart**-ot hozunk létre, de könnyen átválthat egy vonal-, kör- vagy oszlopdiagramra a `ChartType` enum módosításával.

A `Chart` objektum metódusokat biztosít a munkalapon lévő adatok vizuális ábrázolásának konfigurálásához.

```java
// Create a column chart
int chartIndex = worksheet.getCharts().add(ChartType.COLUMN, 5, 0, 15, 5);
Chart chart = worksheet.getCharts().get(chartIndex);
```

> **Pro tip:** A **Excel diagram típusának megváltoztatásához** cserélje a `ChartType.COLUMN`-t `ChartType.LINE`, `ChartType.PIE` stb. értékekre.

## Hogyan adjunk hozzá tooltip-eket egy Excel diagramhoz?

Töltse be a diagramot, engedélyezze az adatcímkéket, és állítsa be a `showValue` jelzőt. A tooltip ezután megjeleníti a mögöttes cellaértéket, amikor a felhasználó egy adatpontra húzza az egeret a megjelenített Excel fájlban vagy HTML nézetben. Testre szabhatja a tooltip betűtípusát, színét és háttérszínét, hogy illeszkedjen a jelentés stílusához.

A `DataLabel` osztály szabályozza az adatcímkék megjelenését és tartalmát, amelyek egyben tooltip‑ként is működnek.

```java
// Enable tooltips for data points
chart.getNSeries().get(0).getPoints().setHasDataLabels(true);
chart.getNSeries().get(0).getPoints().getDataLabels().setShowValue(true);
```

## 4. lépés: interaktivitás hozzáadása

### 4.1. Tooltip-ek hozzáadása (tooltip-ek hozzáadása a diagramhoz)

A tooltip-ek megjelennek, amikor a felhasználó egy adatpontra húzza az egeret. Az alábbi kód engedélyezi az adatcímkéket és a tooltip‑ként megjelenő értéket.

```java
// Enable data labels for data points
chart.getNSeries().get(0).getPoints().setHasDataLabels(true);
chart.getNSeries().get(0).getPoints().getDataLabels().setShowLabelAsDataCallout(true);
```

### 4.2. Adatcímkék hozzáadása – **add data labels to excel chart**

Az adatcímkék állandó vizuális jelzést biztosítanak a diagramon magán. Megjelenítheti őket felhívásokként a jobb olvashatóság érdekében.

A `DataLabel` osztály szabályozza az egyes sorozatok címkéinek megjelenését. A `setHasDataLabels(true)` hívás és a `setShowValue(true)` beállítások segítségével a numerikus értéket közvetlenül a diagramra ágyazza, így az azonnal látható anélkül, hogy interakcióra lenne szükség. További lehetőségek révén megjeleníthető a sorozat neve, százalékos arány vagy egyéni szöveg a gazdagabb kontextusért.

> **Miért adjunk adatcímkéket?** Az adatcímkék közvetlenül a diagramon való elhelyezése megszünteti a felhasználók hover‑ vagy találgatási igényét, ezáltal javítva a jelentés átláthatóságát.

### 4.3. Drill‑down megvalósítása (hyperlink egy adatpontra)

Egy egyszerű módja a drill‑down képesség hozzáadásának, ha egy adott ponthoz hiperhivatkozást csatol. A pontra kattintva egy részletes információkat tartalmazó weboldal nyílik meg.

A `Hyperlink` osztály kattintható linket csatol egy diagram elemhez, lehetővé téve a drill‑down navigációt.

```java
// Add a hyperlink to a data point
String url = "https://example.com/data-details";
chart.getNSeries().get(0).getPoints().get(0).getHyperlinks().add(url);
```

## Hogyan adjunk hozzá adatcímkéket egy Excel diagramhoz?

A `DataLabel` osztály szabályozza az egyes sorozatok címkéinek megjelenését. A `setHasDataLabels(true)` hívás és a `setShowValue(true)` beállítások segítségével a numerikus értéket közvetlenül a diagramra ágyazza, így az azonnal látható anélkül, hogy interakcióra lenne szükség. További lehetőségek révén megjeleníthető a sorozat neve, százalékos arány vagy egyéni szöveg a gazdagabb kontextusért.

## 5. lépés: munkafüzet mentése

A diagram konfigurálása után mentse a munkafüzetet, hogy az interaktív funkciók a kimeneti fájlban tárolódjanak.

A `workbook.save` hívás a módosított munkafüzetet a kiválasztott formátumban egy fájlba írja.

```java
// Save the workbook
workbook.save("interactive_chart_output.xlsx");
```

## Gyakori problémák és megoldások

| Issue | Solution |
|-------|----------|
| **Tooltip-ek nem jelennek meg** | Győződjön meg arról, hogy a `setHasDataLabels(true)` hívás megtörtént a `setShowValue(true)` konfigurálása előtt. |
| **Hyperlink nem kattintható** | Ellenőrizze, hogy a kimeneti formátum támogatja-e a hyperlinkeket (pl. XLSX, nem CSV). |
| **A diagram típusa nem változik** | Ellenőrizze, hogy a megfelelő `ChartType` enumot módosította-e a diagram hozzáadása során. |

## Gyakran feltett kérdések

**Q: Hogyan változtathatom meg a diagram típusát a létrehozása után?**  
A: Új diagramot kell létrehoznia a kívánt `ChartType` értékkel. Az Aspose.Cells nem biztosít helyben történő típuskonverziót, ezért el kell távolítania a régi diagramot és újat kell hozzáadnia.

**Q: Testreszabhatom a tooltip-ek megjelenését?**  
A: Igen. Használja a `DataLabel` tulajdonságokat, például a `setFontSize`, `setFontColor` és `setBackgroundColor` metódusokat a tooltip szövegének stílusozásához.

**Q: Hogyan kezeljem a felhasználói interakciókat egy webalkalmazásban?**  
A: Exportálja a munkafüzetet HTML vagy XLSX formátumba, és használjon JavaScriptet a kliensoldalon a diagram elemein történő kattintási események rögzítéséhez.

**Q: Hol találok további példákat és dokumentációt?**  
A: Látogassa meg a [Aspose.Cells Java API Reference](https://reference.aspose.com/cells/java/) oldalt a diagramokkal kapcsolatos osztályok és metódusok teljes listájáért.

## Következtetés

Most már tudja, hogyan **add data labels to Excel chart**, **change Excel chart type**, **create interactive chart Java** megoldásokat, és hogyan gazdagíthatja őket tooltip-ekkel, adatcímkékkel és drill‑down hiperhivatkozásokkal az Aspose.Cells for Java használatával. Ezek a fejlesztések sokkal vonzóbbá és informatívabbá teszik az Excel jelentéseket a végfelhasználók számára.

---

**Legutóbb frissítve:** 2026-12-28  
**Tesztelve a következővel:** Aspose.Cells for Java 24.12  
**Szerző:** Aspose

## Kapcsolódó oktatóanyagok

- [Hogyan módosítsuk az Excel diagramokat és adatcímkéket az Aspose.Cells for Java használatával](/cells/java/charts-graphs/aspose-cells-java-modify-excel-charts-data-labels/)
- [Excel diagram tengelycímkék kinyerése Aspose.Cells Java-val: Átfogó útmutató](/cells/java/charts-graphs/aspose-cells-java-excel-chart-axis-labels/)
- [Buborék diagramok létrehozása Excelben az Aspose.Cells for Java használatával: Lépésről‑lépésre útmutató](/cells/java/charts-graphs/aspose-cells-java-create-bubble-charts/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}

{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}