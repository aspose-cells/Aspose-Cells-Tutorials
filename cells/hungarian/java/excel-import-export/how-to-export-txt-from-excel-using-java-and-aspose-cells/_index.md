---
category: general
date: 2026-11-28
description: Hogyan exportáljunk txt fájlt az Excelből az Aspose.Cells segítségével.
  Tanulja meg, hogyan állíthat be jelentős számjegyeket, hogyan tarthatja meg a jelentős
  számjegyeket, és néhány lépésben mentheti a munkafüzetet txt formátumban.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to export txt
- set significant digits
- keep significant digits
- export excel to txt
- save workbook as txt
language: hu
lastmod: 2026-11-28
og_description: Hogyan exportáljunk txt fájlt az Excelből az Aspose.Cells segítségével.
  Ez az útmutató megmutatja, hogyan állítható be a jelentős számjegyek száma, hogyan
  tarthatók meg a jelentős számjegyek, és hogyan menthető a munkafüzet txt formátumban
  hatékonyan.
og_image_alt: Screenshot of Java code that demonstrates how to export txt from Excel
  while preserving significant digits
og_title: Hogyan exportáljunk txt fájlt Excelből Java-val – teljes lépésről lépésre
  útmutató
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
title: Hogyan exportáljunk txt-et Excelből Java és az Aspose.Cells segítségével
url: /hu/java/excel-import-export/how-to-export-txt-from-excel-using-java-and-aspose-cells/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Hogyan exportáljunk txt-et Excelből Java és Aspose.Cells használatával

Ha **hogyan exportáljunk txt-et** egy Excel munkafüzetből, ez az útmutató teljes megoldást nyújt. Megmutatjuk, hogyan állítható be a jelentős számjegyek száma, hogyan tartható meg a jelentős számjegyek, és végül hogyan menthető a munkafüzet txt formátumban néhány Java kódsorral.

Az adatok plain‑text fájlokba exportálása gyakori igény adatcsővezetékek, régi rendszerek vagy egyszerű jelentések esetén. Az alábbi példa az Aspose.Cells for Java könyvtárat használja, amely finomhangolt vezérlést biztosít a TXT konverziós folyamat felett. A tutorial végére egy futtatható programot kap, amely létrehoz egy Excel fájlt, a numerikus értékeket egy meghatározott számú jelentős számjeggyel formázza, és az eredményt egy TXT fájlba írja.

## Előfeltételek

Mielőtt elkezdené, győződjön meg róla, hogy rendelkezik:

* Java Development Kit 17‑tel (vagy újabb verzióval) telepítve.
* Maven‑nel vagy Gradle‑lel a függőségek kezeléséhez.
* Aktív Aspose.Cells for Java licenccel (az ingyenes próbaverzió elegendő az értékeléshez).
* Alapvető ismeretekkel a Java szintaxisról és a Maven projekt struktúrájáról.

## 1. lépés: Maven projekt beállítása

Hozzon létre egy új Maven projektet, vagy adja hozzá az Aspose.Cells függőséget egy meglévőhöz.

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

A függőség hozzáadása letölti a könyvtárat és a transzitív JAR‑okat, így az API‑t manuális JAR‑kezelés nélkül használhatja.

## 2. lépés: Munkafüzet létrehozása és kis numerikus érték írása

Az első kódrészlet létrehoz egy új `Workbook` objektumot, eléri az alapértelmezett munkalapot, és egy apró számot helyez a **A1** cellába. Ez az érték demonstrálja, hogyan befolyásolja a **set significant digits** opció a kimenetet.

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

A `putValue` metódus a nyers double‑precision számot tárolja. Ebben a pontban a munkafüzet csak a memóriában létezik.

## 3. lépés: TXT mentési beállítások konfigurálása a jelentős számjegyek megtartásához

Az Aspose.Cells biztosítja a `TxtSaveOptions` osztályt, amely lehetővé teszi, hogy szabályozza, hogyan íródnak a számok plain‑text fájlba. A `setSignificantDigitsCount` metódus azt mondja az exportálónak, hogy **keep significant digits** használjon a fix decimális formátum helyett.

```java
        // Configure TXT save options
        TxtSaveOptions txtOptions = new TxtSaveOptions();
        // Retain 5 significant digits when exporting
        txtOptions.setSignificantDigitsCount(5); // keep significant digits
```

Az érték `5`‑re állítása azt jelenti, hogy a kimenet az eredeti érték első öt nem‑nulla számjegyét tartalmazza, függetlenül a nagyságrendjétől. Ez a **export excel to txt** követelmény magja, amikor a pontosság számít.

## 4. lépés: Munkafüzet mentése txt‑ként a konfigurált beállításokkal

Most hívja meg a `save` metódust, megadva a kívánt fájlútvonalat és a `TxtSaveOptions` példányt. Ez a lépés befejezi a **save workbook as txt** műveletet.

```java
        // Save the workbook as a TXT file
        String outputPath = "output/SigDigits.txt";
        workbook.save(outputPath, txtOptions);
    }
}
```

A program futtatása egy `SigDigits.txt` nevű fájlt hoz létre az `output` mappában. A fájl egyetlen sort tartalmaz:

```
0.00012346
```

Figyelje meg, hogy a szám öt jelentős számjegyre (`12346`) van kerekítve, ami megegyezik a **step 3**‑ban beállított konfigurációval. Ha a `setSignificantDigitsCount` értékét `3`‑ra változtatja, a fájl `0.000123`‑at tartalmazna.

## Teljes működő példa

Az alábbiakban a teljes Java forrásfájl látható, készen áll a fordításra és futtatásra. További kód nem szükséges.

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

### Várt kimenet

A futtatás után nyissa meg a `output/SigDigits.txt` fájlt. A következőt kell látnia:

```
0.00012346
```

A fájl pontosan öt jelentős számjegyre formázott numerikus értéket tartalmaz, bizonyítva, hogy a **set significant digits** funkció a várt módon működik.

## Miért használjunk jelentős számjegyeket a fix decimális helyett?

* **Adatintegritás** – Egyes tudományos vagy pénzügyi adathalmazoknak ugyanazt a relatív pontosságot kell megőrizni több nagyságrendi szinten. A fix decimális helyek vagy elveszíthetik a fontos információkat, vagy felesleges nullákat adhatnak hozzá.
* **Kompatibilitás** – A régi rendszerek, amelyek plain‑text fájlokat fogyasztanak, gyakran tudományos jelölést vagy meghatározott pontosságot várnak. A jelentős számjegyek szabályozása lehetővé teszi, hogy ezeket az elvárásokat post‑processzing nélkül teljesítse.
* **Olvashatóság** – Amikor a végfelhasználók számára mutatjuk az adatokat, a kevesebb, de jelentős számjegy javítja a tisztaságot.

## Gyakori variációk és szélhelyzetek

### Teljes tartomány exportálása

Ha egy adott tartományt szeretne **export excel to txt**‑ként exportálni a teljes lap helyett, állítsa be a `setRange` tulajdonságot a `TxtSaveOptions`‑on.

```java
txtOptions.setRange("A1:B10"); // only export cells A1 through B10
```

### Egyedi elválasztó használata

Alapértelmezés szerint az Aspose.Cells tabulátor karakterrel választja el az oszlopokat. Az elválasztó megváltoztatásához (például vesszőre) használja:

```java
txtOptions.setSeparator(',');
```

### Üres cellák kezelése

Az üres cellák üres karakterláncként kerülnek írásra. Ha helyettesítőt, például `NULL`‑t szeretne, konfigurálja:

```java
txtOptions.setEmptyCellString("NULL");
```

### Nagy munkafüzetek

Amikor olyan munkalapokkal dolgozik, amelyek millió sorokat tartalmaznak, engedélyezze a streaminget a memóriafogyasztás csökkentése érdekében:

```java
txtOptions.setEnableMemoryOptimization(true);
```

## Pro tippek

* **Használja ugyanazt a `TxtSaveOptions` objektumot** több mentéshez, ha a formázási szabályok állandóak. Ez elkerüli az ismételt objektumlétrehozást.
* **Ellenőrizze a kimenetet** úgy, hogy a generált TXT fájlt visszaolvassa egy `BufferedReader`‑rel, és ellenőrzi a számjegyek számát. Az automatizált tesztek segítenek garantálni, hogy a **keep significant digits** beállítás soha ne regresszáljon.
* **Licenc elhelyezése** – Helyezze az Aspose.Cells licencfájlt (`Aspose.Total.lic`) a classpath gyökerébe. Hívja meg a `License license = new License(); license.setLicense("Aspose.Total.lic");` kódot a munkafüzet létrehozása előtt, hogy elkerülje a kiértékelési vízjelek megjelenését.

## Következtetés

Most már tudja, **hogyan exportáljunk txt-et** egy Excel munkafüzetből Java és Aspose.Cells segítségével, hogyan **állítsa be a jelentős számjegyeket**, hogyan **tartsa meg a jelentős számjegyeket** az exportált fájlban, és hogyan **mentse a munkafüzetet txt‑ként** teljes ellenőrzéssel a kimeneti formátum felett. Ez a megközelítés működik egy‑cellás példákra és nagy adatállományokra egyaránt, és rugalmasságot biztosít az export folyamat testreszabásához különféle downstream rendszerekhez.

Ezután fedezze fel a kapcsolódó témákat, mint például **export excel to csv**, **convert Excel to JSON with Aspose.Cells**, vagy **apply custom number formats before export**. Mindegyik azonos API felületre épül, és tovább egyszerűsítheti az adat‑csere munkafolyamatait.

Nyugodtan kísérletezzen különböző számjegyszámokkal, elválasztókkal és tartományválasztásokkal, hogy pontosan megfeleljen projektje követelményeinek. Boldog kódolást!

## Mit érdemes legközelebb megtanulni?

Az alábbi tutorialok szorosan kapcsolódó témákat fednek le, amelyek a jelen útmutatóban bemutatott technikákra épülnek. Minden forrás teljesen működő kódpéldákat tartalmaz lépésről‑lépésre magyarázatokkal, hogy segítsenek elsajátítani további API funkciókat és alternatív megvalósítási megközelítéseket saját projektjeiben.

- [Save Excel as txt – Complete C# Guide to Export Numbers with Significant Digits](/cells/english/net/converting-excel-files-to-other-formats/save-excel-as-txt-complete-c-guide-to-export-numbers-with-si/)
- [How to export Excel to TXT with limited significant digits using Java](/cells/english/java/excel-import-export/how-to-export-excel-to-txt-with-limited-significant-digits-u/)
- [Set Custom Cell Separator – Export Excel Table to TXT](/cells/english/java/excel-import-export/set-custom-cell-separator-export-excel-table-to-txt/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}