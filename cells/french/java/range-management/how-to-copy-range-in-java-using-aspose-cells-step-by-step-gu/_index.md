---
category: general
date: 2026-12-28
description: Comment copier une plage en Java avec Aspose.Cells. Apprenez à exporter
  des cellules sélectionnées, copier des cellules Excel et dupliquer les données d’une
  feuille de calcul entre classeurs.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to copy range
- export selected cells
- copy excel cells
- copy range between workbooks
- duplicate worksheet data
language: fr
lastmod: 2026-12-28
og_description: Comment copier une plage en Java avec Aspose.Cells. Ce guide vous
  montre comment exporter des cellules sélectionnées, copier des cellules Excel et
  dupliquer les données d’une feuille de calcul entre classeurs.
og_image_alt: Screenshot of Java code that copies a range of cells between Excel workbooks
og_title: Comment copier une plage en Java – tutoriel complet Aspose.Cells
schemas:
- author: Aspose
  dateModified: '2026-12-28'
  description: How to copy range in Java with Aspose.Cells. Learn to export selected
    cells, copy excel cells, and duplicate worksheet data between workbooks.
  headline: How to copy range in Java using Aspose.Cells – step‑by‑step guide
  type: TechArticle
- description: How to copy range in Java with Aspose.Cells. Learn to export selected
    cells, copy excel cells, and duplicate worksheet data between workbooks.
  name: How to copy range in Java using Aspose.Cells – step‑by‑step guide
  steps:
  - name: Load the source workbook
    text: '```java import com.aspose.cells.*;'
  - name: Define the range you want to export selected cells
    text: '```java private static Range getSourceRange(Workbook source, String address)
      { // Access the first worksheet (index 0) – adjust if you need a different sheet.
      Worksheet sheet = source.getWorksheets().get(0); // Create a Range object that
      covers the address you specify. return sheet.getCells().create'
  - name: Copy the range to a new workbook
    text: '```java private static Workbook copyRangeToNewWorkbook(Range sourceRange)
      throws Exception { // Create an empty workbook that will receive the copied
      data. Workbook dest = new Workbook(); // Add a new worksheet named "Copy". The
      default sheet can be removed if you prefer. Worksheet destSheet = dest.'
  - name: Save the destination workbook
    text: '```java private static void saveDestination(Workbook dest, String outPath)
      throws Exception { // Saves the workbook in XLSX format. You can change the
      format by using a different extension. dest.save(outPath); } ```'
  - name: Full working example
    text: 'Putting the pieces together yields a concise program that demonstrates
      **copy range between workbooks**:'
  - name: Copying merged cells
    text: Merged cells are part of the range metadata. The `copyRange` call automatically
      reproduces the merge information. If you later need to unmerge them, call `destSheet.getCells().unmerge()`
      on the relevant area.
  - name: Preserving conditional formatting
    text: Conditional formatting rules attached to the source range travel with the
      copy operation. No extra code is required, but be aware that rules referencing
      external ranges may need adjustment after the copy.
  - name: Working with large files
    text: 'When copying ranges from workbooks larger than 100 MB, consider enabling
      **memory‑optimized loading**:'
  - name: Copying between different file formats
    text: Aspose.Cells supports XLS, XLSX, CSV, and ODS. The same code works; just
      change the file extensions in the `save` call. For CSV output, use `dest.save("out.csv",
      SaveFormat.CSV);`.
  type: HowTo
- questions:
  - answer: '`copyRange` works on a single worksheet at a time. To copy across sheets,
      repeat the process for each sheet and adjust the destination address accordingly.'
    question: Can I copy a range that spans multiple worksheets?
  - answer: The `copyRange` method overwrites any existing cells in the target area.
      If you need to preserve existing data, choose a destination address that does
      not intersect with populated cells.
    question: What if the destination workbook already contains data?
  - answer: 'Charts are not copied by `copyRange`. To duplicate charts, you must copy
      the entire worksheet (`sourceWorksheet.copy(destinationWorksheet)`) or recreate
      the chart programmatically. ## Recap You now know **how to copy range** in Java
      with Aspose.Cells, how to **export selected cells**, how to **copy '
    question: Does this approach keep chart objects linked to the copied cells?
  type: FAQPage
tags:
- Aspose.Cells
- Java
- Excel automation
title: Comment copier une plage en Java avec Aspose.Cells – guide étape par étape
url: /fr/java/range-management/how-to-copy-range-in-java-using-aspose-cells-step-by-step-gu/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Comment copier une plage en Java avec Aspose.Cells – guide étape par étape

Si vous avez besoin de **comment copier une plage** dans une application Java, ce tutoriel fournit une solution prête à l'emploi. Vous verrez comment exporter des cellules sélectionnées d'un classeur, copier des excel cells dans un autre fichier, et conserver les formules et le formatage intacts.

L'exemple fonctionne avec Aspose.Cells for Java 23.12, la dernière version stable. Aucune bibliothèque tierce supplémentaire n'est requise, et le code s'exécute sur n'importe quel runtime Java 11+.

## Prérequis

Avant de commencer, assurez‑vous d'avoir :

* Java 11 ou une version plus récente installé.
* Maven 3.6+ (ou un autre outil de construction) pour gérer les dépendances.
* Un IDE tel qu'IntelliJ IDEA ou Eclipse – tout éditeur capable de compiler du code Java fonctionne.

Ajoutez la dépendance Aspose.Cells à votre `pom.xml` :

```xml
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-cells</artifactId>
    <version>23.12</version>
    <classifier>jdk17</classifier> <!-- use jdk11 if you run on Java 11 -->
</dependency>
```

> **Astuce :** Si vous préférez Gradle, l'entrée équivalente est `implementation "com.aspose:aspose-cells:23.12"`.

## Comment copier une plage en Java (étapes principales)

Le processus se compose de trois phases logiques :

1. Charger le classeur source.
2. Définir et copier la plage souhaitée.
3. Enregistrer le classeur de destination.

Chaque phase est encapsulée dans sa propre méthode afin que vous puissiez réutiliser la logique dans des projets plus importants.

### Étape 1 : Charger le classeur source

```java
import com.aspose.cells.*;

public class RangeCopyDemo {

    private static Workbook loadSource(String path) throws Exception {
        // Loads the source Excel file from the given file system location.
        return new Workbook(path);
    }
}
```

*Pourquoi c'est important* : Charger le classeur crée une représentation en mémoire de toutes les feuilles, styles et formules. Aspose.Cells analyse le fichier une fois, de sorte que les opérations suivantes sont rapides.

### Étape 2 : Définir la plage que vous souhaitez exporter

```java
private static Range getSourceRange(Workbook source, String address) {
    // Access the first worksheet (index 0) – adjust if you need a different sheet.
    Worksheet sheet = source.getWorksheets().get(0);
    // Create a Range object that covers the address you specify.
    return sheet.getCells().createRange(address);
}
```

Vous pouvez fournir n'importe quelle adresse de style A1, par exemple `"A1:G20"` ou `"B2:D5"`. La méthode fonctionne pour **copy excel cells** qui contiennent des formules, des zones fusionnées ou des tableaux croisés dynamiques, en préservant les structures de données sous‑jacentes.

### Étape 3 : Copier la plage dans un nouveau classeur

```java
private static Workbook copyRangeToNewWorkbook(Range sourceRange) throws Exception {
    // Create an empty workbook that will receive the copied data.
    Workbook dest = new Workbook();
    // Add a new worksheet named "Copy". The default sheet can be removed if you prefer.
    Worksheet destSheet = dest.getWorksheets().add("Copy");
    // Perform the actual copy. The destination address "A1" marks the top‑left corner.
    destSheet.getCells().copyRange(sourceRange, "A1");
    return dest;
}
```

La méthode `copyRange` copie **duplicate worksheet data** incluant les valeurs des cellules, les formules, le formatage et les commentaires. Si la plage source contient un tableau croisé dynamique, le cache du tableau croisé est également transféré, permettant au classeur de destination de recalculer correctement.

### Étape 4 : Enregistrer le classeur de destination

```java
private static void saveDestination(Workbook dest, String outPath) throws Exception {
    // Saves the workbook in XLSX format. You can change the format by using a different extension.
    dest.save(outPath);
}
```

### Exemple complet fonctionnel

Assembler les éléments donne un programme concis qui démontre **copy range between workbooks** :

```java
import com.aspose.cells.*;

public class RangeCopyDemo {

    public static void main(String[] args) throws Exception {
        // Adjust these paths to match your environment.
        String sourcePath = "YOUR_DIRECTORY/source.xlsx";
        String destinationPath = "YOUR_DIRECTORY/copied.xlsx";

        // 1. Load the source workbook.
        Workbook sourceWorkbook = loadSource(sourcePath);

        // 2. Define the range you want to copy (including any pivot tables).
        Range sourceRange = getSourceRange(sourceWorkbook, "A1:G20");

        // 3. Copy the range into a new workbook.
        Workbook destinationWorkbook = copyRangeToNewWorkbook(sourceRange);

        // 4. Save the result.
        saveDestination(destinationWorkbook, destinationPath);

        System.out.println("Range copied successfully to " + destinationPath);
    }

    private static Workbook loadSource(String path) throws Exception {
        return new Workbook(path);
    }

    private static Range getSourceRange(Workbook source, String address) {
        Worksheet sheet = source.getWorksheets().get(0);
        return sheet.getCells().createRange(address);
    }

    private static Workbook copyRangeToNewWorkbook(Range sourceRange) throws Exception {
        Workbook dest = new Workbook();
        Worksheet destSheet = dest.getWorksheets().add("Copy");
        destSheet.getCells().copyRange(sourceRange, "A1");
        return dest;
    }

    private static void saveDestination(Workbook dest, String outPath) throws Exception {
        dest.save(outPath);
    }
}
```

**Sortie attendue**

L'exécution du programme affiche :

```
Range copied successfully to YOUR_DIRECTORY/copied.xlsx
```

Le fichier `copied.xlsx` contient maintenant une feuille nommée **Copy** avec les mêmes données, formatage et formules que le bloc original `"A1:G20"` de `source.xlsx`.

## Gestion des variations courantes et des cas limites

### Copier les cellules fusionnées

Les cellules fusionnées font partie des métadonnées de la plage. L'appel `copyRange` reproduit automatiquement les informations de fusion. Si vous devez les désfusionner plus tard, appelez `destSheet.getCells().unmerge()` sur la zone concernée.

### Conserver le formatage conditionnel

Les règles de formatage conditionnel attachées à la plage source sont transférées avec l'opération de copie. Aucun code supplémentaire n'est requis, mais sachez que les règles faisant référence à des plages externes peuvent nécessiter un ajustement après la copie.

### Travailler avec de gros fichiers

Lors de la copie de plages depuis des classeurs de plus de 100 Mo, envisagez d'activer le **memory‑optimized loading** :

```java
LoadOptions opts = new LoadOptions(LoadOptions.XLSX);
opts.setMemorySetting(LoadOptions.MemorySetting.MEMORY_PREFERENCE);
Workbook largeWorkbook = new Workbook("bigfile.xlsx", opts);
```

### Copier entre différents formats de fichier

Aspose.Cells prend en charge XLS, XLSX, CSV et ODS. Le même code fonctionne ; il suffit de changer les extensions de fichier dans l'appel `save`. Pour une sortie CSV, utilisez `dest.save("out.csv", SaveFormat.CSV);`.

## Questions fréquentes

**Q : Puis‑je copier une plage qui s'étend sur plusieurs feuilles de calcul ?**  
R : `copyRange` fonctionne sur une seule feuille à la fois. Pour copier entre feuilles, répétez le processus pour chaque feuille et ajustez l'adresse de destination en conséquence.

**Q : Que se passe‑t‑il si le classeur de destination contient déjà des données ?**  
R : La méthode `copyRange` écrase toutes les cellules existantes dans la zone cible. Si vous devez préserver les données existantes, choisissez une adresse de destination qui n'intersecte pas les cellules déjà remplies.

**Q : Cette approche conserve‑t‑elle les objets de graphique liés aux cellules copiées ?**  
R : Les graphiques ne sont pas copiés par `copyRange`. Pour dupliquer les graphiques, vous devez copier la feuille entière (`sourceWorksheet.copy(destinationWorksheet)`) ou recréer le graphique par programmation.

## Récapitulatif

Vous savez maintenant **how to copy range** en Java avec Aspose.Cells, comment **export selected cells**, comment **copy excel cells** tout en préservant les formules et le formatage, et comment **duplicate worksheet data** entre classeurs. L'exemple complet et exécutable peut être intégré à n'importe quel projet Java.

## Prochaines étapes

* Explorez **copy range between workbooks** pour des feuilles entières en utilisant `sourceWorksheet.copy(destinationWorksheet)`.
* Essayez d'exporter la plage copiée vers CSV ou PDF avec `SaveFormat.CSV` ou `SaveFormat.PDF`.
* Intégrez cette logique dans un service web qui accepte un fichier Excel téléchargé et renvoie un classeur filtré.

N'hésitez pas à expérimenter avec différentes adresses de plage, formats de classeur et stratégies de gestion des erreurs. Si vous rencontrez un scénario non couvert ici, la référence API d'Aspose.Cells fournit des indications détaillées pour des options de copie avancées. Bon codage !

## Que devriez‑vous apprendre ensuite ?

Les tutoriels suivants couvrent des sujets étroitement liés qui s'appuient sur les techniques démontrées dans ce guide. Chaque ressource inclut des exemples de code complets et fonctionnels avec des explications étape par étape pour vous aider à maîtriser des fonctionnalités API supplémentaires et explorer des approches d'implémentation alternatives dans vos propres projets.

- [Comment copier des cellules entre classeurs Excel en Java](/cells/english/java/workbook-operations/how-to-copy-cells-between-excel-workbooks-in-java/)
- [Créer une nouvelle feuille et copier une plage Excel avec Aspose.Cells](/cells/english/java/range-management/create-new-worksheet-and-copy-excel-range-with-aspose-cells/)
- [Comment exporter une plage Excel en image en Java avec Aspose.Cells](/cells/english/java/images-shapes/how-to-export-excel-range-as-image-in-java-with-aspose-cells/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}