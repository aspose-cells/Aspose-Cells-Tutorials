---
category: general
date: 2027-01-01
description: Créer un PowerPoint à partir d'Excel avec Java. Convertir Excel en PPTX,
  exporter Excel en PPTX et enregistrer Excel en tant que PowerPoint en quelques étapes
  claires.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create powerpoint from excel
- convert excel to pptx
- convert xlsx to pptx
- save excel as powerpoint
- export excel to pptx
language: fr
lastmod: 2027-01-01
og_description: Créer un PowerPoint à partir d'Excel en Java. Ce tutoriel montre comment
  convertir Excel en PPTX, exporter Excel vers PPTX et enregistrer Excel en tant que
  PowerPoint avec Aspose.Cells.
og_image_alt: Screenshot of Java code that creates a PowerPoint file from an Excel
  workbook
og_title: Créer un PowerPoint à partir d'Excel avec Java – guide étape par étape
schemas:
- author: Aspose
  dateModified: '2027-01-01'
  description: Create PowerPoint from Excel with Java. Convert Excel to PPTX, export
    Excel to PPTX, and save Excel as PowerPoint in a few clear steps.
  headline: How to create PowerPoint from Excel using Java
  type: TechArticle
- description: Create PowerPoint from Excel with Java. Convert Excel to PPTX, export
    Excel to PPTX, and save Excel as PowerPoint in a few clear steps.
  name: How to create PowerPoint from Excel using Java
  steps:
  - name: Expected output
    text: 'When you run the program, you should see:'
  - name: Converting a large workbook
    text: 'If the source Excel file contains many sheets or high‑resolution images,
      you may run into memory pressure. Consider enabling streaming mode:'
  - name: Preserving sheet order
    text: 'Aspose.Cells follows the original sheet order when creating slides. If
      you need a custom order, rearrange the sheets before saving:'
  - name: Converting only selected sheets
    text: 'You can limit the conversion to specific worksheets:'
  - name: Exporting to PDF instead of PPTX
    text: 'If you later decide to **convert xlsx to pptx** and then to PDF, you can
      reuse the same `PdfSaveOptions` but change the format:'
  - name: Next steps
    text: '* Explore **convert xlsx to pptx** with custom slide layouts by using `Worksheet.getPageSetup()`
      to control slide dimensions. * Combine this conversion with **Apache POI** if
      you need to manipulate Excel files before exporting. * Automate batch processing:
      loop over a directory of `.xlsx` files and '
  type: HowTo
tags:
- Java
- Aspose.Cells
- Excel
- PowerPoint
- File conversion
title: Comment créer un PowerPoint à partir d'Excel avec Java
url: /fr/java/integration-interoperability/how-to-create-powerpoint-from-excel-using-java/
---

# Comment créer un PowerPoint à partir d'Excel avec Java

Si vous devez **créer un PowerPoint à partir d'Excel** dans une application Java, ce guide vous fournit une solution complète, prête à l’emploi. Vous verrez comment **convertir Excel en PPTX**, exporter les graphiques et tableaux du classeur, et enregistrer le résultat sous forme de présentation PowerPoint—le tout avec la bibliothèque Aspose.Cells for Java.

Le tutoriel couvre tout ce dont vous avez besoin : dépendances requises, listing complet du code, explications sur l’importance de chaque ligne, et astuces pour gérer les cas particuliers comme les classeurs volumineux ou les mises en page personnalisées. À la fin, vous pourrez intégrer la conversion dans n’importe quel projet Java.

## Prérequis

Avant de commencer, assurez‑vous d’avoir :

* Java Development Kit 17 ou supérieur.  
* Maven 3.6+ (ou Gradle, si vous le préférez).  
* Une licence valide d’Aspose.Cells for Java (l’évaluation gratuite suffit pour les tests).  
* Un fichier Excel (`.xlsx`) contenant les données ou graphiques que vous souhaitez voir apparaître dans le fichier PowerPoint.

> **Astuce :** Placez le fichier Excel dans le même répertoire que le dossier `resources` de votre projet afin d’éviter les erreurs liées aux chemins d’accès.

## Ajouter Aspose.Cells à votre projet

Si vous utilisez Maven, ajoutez la dépendance suivante à votre `pom.xml` :

```xml
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-cells</artifactId>
    <version>24.9</version> <!-- Use the latest version -->
</dependency>
```

Pour Gradle, placez cette ligne dans `build.gradle` :

```gradle
implementation 'com.aspose:aspose-cells:24.9'
```

Ces coordonnées importent la bibliothèque **Aspose.Cells**, qui fournit les classes `Workbook`, `PdfSaveOptions` et `SaveFormat` utilisées dans le code de conversion.

## Étape 1 : Charger le classeur contenant les graphiques

La première opération consiste à ouvrir le classeur Excel. `Workbook` lit l’ensemble du fichier en mémoire, vous permettant d’accéder aux feuilles, graphiques et formats.

```java
import com.aspose.cells.Workbook;
import com.aspose.cells.SaveFormat;

public class ExcelToPowerPoint {
    public static void main(String[] args) throws Exception {
        // Load the workbook containing the charts and data
        Workbook workbook = new Workbook("src/main/resources/charts.xlsx");
```

*Pourquoi c’est important :* Le chargement du classeur valide le format du fichier et prépare tous les objets internes. Si le fichier est absent ou corrompu, Aspose.Cells lève une `FileNotFoundException` ou `CellsException` claire, que vous pouvez intercepter pour afficher un message d’erreur convivial.

## Étape 2 : Configurer les options d’enregistrement pour l’exportation PowerPoint

Aspose.Cells utilise `PdfSaveOptions` pour contrôler la façon dont le contenu Excel est traduit lorsque le format cible est PowerPoint (`.pptx`). Activer les **boîtes de texte éditables** garantit que les formes de texte du PPTX résultant peuvent être modifiées directement dans PowerPoint.

```java
        // Create save options specific to PPTX conversion
        com.aspose.cells.PdfSaveOptions saveOptions = new com.aspose.cells.PdfSaveOptions();
        // Export shapes as editable text boxes so users can modify them later
        saveOptions.setExportEditableTextBoxes(true);
```

*Pourquoi c’est important :* Par défaut, les formes sont rendues comme des images statiques, ce qui empêche les utilisateurs finaux de modifier les titres ou libellés. Le réglage `setExportEditableTextBoxes(true)` conserve le texte original sous forme de cadres de texte PowerPoint, rendant la conversion **save excel as powerpoint** réellement utile pour l’édition ultérieure.

## Étape 3 : Enregistrer le classeur en tant que fichier PowerPoint

Vous indiquez maintenant à Aspose.Cells d’écrire le classeur sous forme de fichier `.pptx`. La méthode `save` prend le chemin de sortie et la constante `SaveFormat.PPTX`.

```java
        // Save the workbook as a PowerPoint presentation
        workbook.save("output/presentation.pptx", SaveFormat.PPTX, saveOptions);
        System.out.println("PowerPoint file created successfully.");
    }
}
```

*Pourquoi c’est important :* L’appel `save` effectue le travail lourd : chaque feuille devient une diapositive, les graphiques sont transformés en objets de graphique PowerPoint, et les tableaux deviennent des tableaux PowerPoint éditables. La méthode respecte les options définies à l’étape précédente, de sorte que le fichier résultant est entièrement modifiable.

## Exemple complet, exécutable

En combinant les trois étapes, vous obtenez une classe Java autonome que vous pouvez compiler et exécuter immédiatement :

```java
import com.aspose.cells.Workbook;
import com.aspose.cells.SaveFormat;
import com.aspose.cells.PdfSaveOptions;

public class ExcelToPowerPoint {
    public static void main(String[] args) throws Exception {
        // 1️⃣ Load the workbook containing the charts
        Workbook workbook = new Workbook("src/main/resources/charts.xlsx");

        // 2️⃣ Configure export options to keep text editable
        PdfSaveOptions saveOptions = new PdfSaveOptions();
        saveOptions.setExportEditableTextBoxes(true);   // makes shapes editable in PPTX

        // 3️⃣ Convert Excel to PPTX and write the file
        workbook.save("output/presentation.pptx", SaveFormat.PPTX, saveOptions);

        System.out.println("PowerPoint file created successfully at output/presentation.pptx");
    }
}
```

### Résultat attendu

Lorsque vous lancez le programme, vous devriez voir :

```
PowerPoint file created successfully at output/presentation.pptx
```

Ouvrez `output/presentation.pptx` avec Microsoft PowerPoint. Chaque feuille apparaît comme une diapositive distincte, les graphiques sont pleinement fonctionnels, et toutes les zones de texte peuvent être modifiées directement.

## Gestion des variations courantes et des cas limites

### Conversion d’un classeur volumineux

Si le fichier Excel source contient de nombreuses feuilles ou des images haute résolution, vous pouvez rencontrer des problèmes de mémoire. Envisagez d’activer le mode streaming :

```java
PdfSaveOptions saveOptions = new PdfSaveOptions();
saveOptions.setExportEditableTextBoxes(true);
saveOptions.setUseMemoryCache(true); // reduces heap usage
```

### Conservation de l’ordre des feuilles

Aspose.Cells respecte l’ordre original des feuilles lors de la création des diapositives. Si vous avez besoin d’un ordre personnalisé, réarrangez les feuilles avant l’enregistrement :

```java
workbook.getWorksheets().moveTo(2, 0); // move sheet at index 2 to the first position
```

### Conversion de feuilles sélectionnées uniquement

Vous pouvez limiter la conversion à des feuilles de calcul spécifiques :

```java
saveOptions.setSheetIndex(0); // export only the first sheet as a slide
```

### Exportation vers PDF au lieu de PPTX

Si vous décidez plus tard de **convertir xlsx en pptx** puis en PDF, vous pouvez réutiliser le même `PdfSaveOptions` mais changer le format :

```java
workbook.save("output/presentation.pdf", SaveFormat.PDF, saveOptions);
```

## Bonnes pratiques et dépannage

| Situation                              | Action recommandée |
|----------------------------------------|--------------------|
| `java.lang.OutOfMemoryError`           | Activer `setUseMemoryCache(true)` et augmenter le paramètre JVM `-Xmx`. |
| Les zones de texte apparaissent comme des images | Vérifier que `setExportEditableTextBoxes(true)` est bien défini avant `save`. |
| Les diapositives manquent de graphiques | S’assurer que les graphiques ne sont pas masqués dans le fichier Excel ; Aspose.Cells ignore les objets cachés. |
| Exception de licence                   | Appliquer une licence Aspose.Cells valide avec `License license = new License(); license.setLicense("Aspose.Cells.lic");` avant de charger le classeur. |

## Conclusion

Vous savez maintenant comment **créer un PowerPoint à partir d’Excel** avec Java et Aspose.Cells. Le tutoriel vous a montré comment **convertir Excel en PPTX**, **exporter Excel vers PPTX**, et **enregistrer Excel en PowerPoint** tout en conservant le texte éditable. En ajustant `PdfSaveOptions` et en gérant les considérations de mémoire, vous pouvez adapter cette solution à de nombreux scénarios réels.

### Prochaines étapes

* Explorez **convert xlsx to pptx** avec des mises en page de diapositives personnalisées en utilisant `Worksheet.getPageSetup()` pour contrôler les dimensions des diapositives.  
* Combinez cette conversion avec **Apache POI** si vous devez manipuler les fichiers Excel avant l’exportation.  
* Automatisez le traitement par lots : parcourez un répertoire de fichiers `.xlsx` et générez un PowerPoint pour chacun.

N’hésitez pas à expérimenter avec différents types de graphiques, styles de tableau et transitions de diapositives. Le même modèle fonctionne pour d’autres formats de documents, vous permettant ainsi de générer des PDF, des images ou même des rapports HTML à partir de données Excel. Bon codage !

## Que devez‑vous apprendre ensuite ?

Les tutoriels suivants couvrent des sujets étroitement liés qui s’appuient sur les techniques démontrées dans ce guide. Chaque ressource inclut des exemples de code complets avec des explications pas à pas pour vous aider à maîtriser des fonctionnalités API supplémentaires et explorer des approches d’implémentation alternatives dans vos propres projets.

- [Créer un PowerPoint à partir d’Excel – Guide complet Java](/cells/english/java/integration-interoperability/create-powerpoint-from-excel-full-java-guide/)
- [Comment exporter une feuille Excel vers PowerPoint avec Aspose.Cells en Java](/cells/english/java/excel-import-export/how-to-export-excel-sheet-to-powerpoint-with-aspose-cells-in/)
- [Comment exporter une forme d’Excel vers PowerPoint en Java](/cells/english/java/integration-interoperability/how-to-export-shape-from-excel-to-powerpoint-using-java/)