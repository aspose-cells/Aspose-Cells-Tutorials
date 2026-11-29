---
category: general
date: 2026-11-28
description: Comment exporter un fichier txt depuis Excel avec Aspose.Cells. Apprenez
  à définir les chiffres significatifs, à les conserver, et à enregistrer le classeur
  au format txt en quelques étapes.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to export txt
- set significant digits
- keep significant digits
- export excel to txt
- save workbook as txt
language: fr
lastmod: 2026-11-28
og_description: Comment exporter du txt depuis Excel avec Aspose.Cells. Ce guide vous
  montre comment définir les chiffres significatifs, les conserver et enregistrer
  le classeur au format txt efficacement.
og_image_alt: Screenshot of Java code that demonstrates how to export txt from Excel
  while preserving significant digits
og_title: Comment exporter un fichier txt depuis Excel avec Java – guide complet étape
  par étape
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
title: Comment exporter du txt depuis Excel avec Java et Aspose.Cells
url: /fr/java/excel-import-export/how-to-export-txt-from-excel-using-java-and-aspose-cells/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Comment exporter du txt depuis Excel avec Java et Aspose.Cells

Si vous avez besoin de **comment exporter du txt** depuis un classeur Excel, ce guide fournit une solution complète. Vous verrez comment définir les chiffres significatifs, conserver les chiffres significatifs, et enfin enregistrer le classeur au format txt en quelques lignes de code Java.

Exporter des données vers des fichiers texte brut est une exigence courante pour les pipelines de données, les systèmes hérités ou les rapports simples. L’exemple ci‑dessous utilise la bibliothèque Aspose.Cells for Java, qui offre un contrôle fin sur le processus de conversion en TXT. À la fin de ce tutoriel, vous disposerez d’un programme exécutable qui crée un fichier Excel, formate les valeurs numériques avec un nombre spécifique de chiffres significatifs, et écrit le résultat dans un fichier TXT.

## Prérequis

Avant de commencer, assurez‑vous d’avoir :

* Java Development Kit 17 (ou version ultérieure) installé.  
* Maven ou Gradle pour gérer les dépendances.  
* Une licence active d’Aspose.Cells for Java (une version d’évaluation suffit pour les tests).  
* Une connaissance de base de la syntaxe Java et de la structure d’un projet Maven.

## Étape 1 : Configurer le projet Maven

Créez un nouveau projet Maven ou ajoutez la dépendance Aspose.Cells à un projet existant.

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

L’ajout de la dépendance télécharge la bibliothèque et ses JAR transitifs, ce qui vous permet d’utiliser l’API sans gérer manuellement les JAR.

## Étape 2 : Créer un classeur et écrire une petite valeur numérique

Le premier bloc de code crée un nouvel objet `Workbook`, accède à la feuille de calcul par défaut, et place un petit nombre dans la cellule **A1**. Cette valeur illustrera comment l’option **set significant digits** influence la sortie.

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

La méthode `putValue` stocke le nombre à double précision brut. À ce stade, le classeur n’existe qu’en mémoire.

## Étape 3 : Configurer les options d’enregistrement TXT pour conserver les chiffres significatifs

Aspose.Cells fournit la classe `TxtSaveOptions`, qui vous permet de contrôler la façon dont les nombres sont écrits dans un fichier texte. La méthode `setSignificantDigitsCount` indique à l’exportateur de **keep significant digits** au lieu d’utiliser un format décimal fixe.

```java
        // Configure TXT save options
        TxtSaveOptions txtOptions = new TxtSaveOptions();
        // Retain 5 significant digits when exporting
        txtOptions.setSignificantDigitsCount(5); // keep significant digits
```

Définir le compteur à `5` signifie que la sortie contiendra les cinq premiers chiffres non nuls de la valeur d’origine, quelle que soit son ampleur. C’est le cœur du besoin **export excel to txt** lorsque la précision est importante.

## Étape 4 : Enregistrer le classeur au format txt en utilisant les options configurées

Vous invoquez maintenant la méthode `save`, en passant le chemin de fichier souhaité ainsi que l’instance `TxtSaveOptions`. Cette étape finalise l’opération **save workbook as txt**.

```java
        // Save the workbook as a TXT file
        String outputPath = "output/SigDigits.txt";
        workbook.save(outputPath, txtOptions);
    }
}
```

L’exécution du programme crée un fichier nommé `SigDigits.txt` dans le dossier `output`. Le fichier contient une seule ligne :

```
0.00012346
```

Remarquez que le nombre est arrondi à cinq chiffres significatifs (`12346`), ce qui correspond à la configuration de l’**étape 3**. Si vous changez `setSignificantDigitsCount` à `3`, le fichier contiendrait `0.000123`.

## Exemple complet fonctionnel

Voici le fichier source Java complet, prêt à être compilé et exécuté. Aucun code supplémentaire n’est requis.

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

### Résultat attendu

Après exécution, ouvrez `output/SigDigits.txt`. Vous devriez voir :

```
0.00012346
```

Le fichier contient la valeur numérique formatée avec exactement cinq chiffres significatifs, démontrant que la fonctionnalité **set significant digits** fonctionne comme prévu.

## Pourquoi utiliser les chiffres significatifs plutôt que des décimales fixes ?

* **Intégrité des données** – Certains ensembles de données scientifiques ou financières exigent la même précision relative sur plusieurs ordres de grandeur. Les décimales fixes peuvent soit tronquer des informations importantes, soit ajouter des zéros superflus.  
* **Compatibilité** – Les systèmes hérités qui consomment du texte brut attendent souvent des nombres en notation scientifique ou avec une précision précise. Contrôler les chiffres significatifs vous permet de répondre à ces attentes sans post‑traitement.  
* **Lisibilité** – Lors de la présentation de données aux utilisateurs finaux, moins de chiffres mais pertinents améliorent la clarté.

## Variations courantes et cas limites

### Exporter une plage entière

Si vous devez **export excel to txt** pour une plage spécifique plutôt que pour toute la feuille, définissez la propriété `setRange` sur `TxtSaveOptions`.

```java
txtOptions.setRange("A1:B10"); // only export cells A1 through B10
```

### Utiliser un séparateur personnalisé

Par défaut, Aspose.Cells sépare les colonnes avec un caractère de tabulation. Pour changer le séparateur (par ex., en virgule), utilisez :

```java
txtOptions.setSeparator(',');
```

### Gérer les cellules vides

Les cellules vides sont écrites comme des chaînes vides. Si vous préférez un espace réservé tel que `NULL`, configurez :

```java
txtOptions.setEmptyCellString("NULL");
```

### Grands classeurs

Lorsque vous traitez des feuilles contenant des millions de lignes, activez le streaming pour réduire la consommation de mémoire :

```java
txtOptions.setEnableMemoryOptimization(true);
```

## Astuces professionnelles

* **Réutilisez le même objet `TxtSaveOptions`** pour plusieurs enregistrements si les règles de formatage restent constantes. Cela évite la création répétée d’objets.  
* **Validez la sortie** en lisant le fichier TXT généré avec un `BufferedReader` et en vérifiant le nombre de chiffres. Des tests automatisés aident à garantir que le paramètre **keep significant digits** ne régresse jamais.  
* **Placement de la licence** – Placez votre fichier de licence Aspose.Cells (`Aspose.Total.lic`) à la racine du classpath. Appelez `License license = new License(); license.setLicense("Aspose.Total.lic");` avant de créer le classeur afin d’éviter les filigranes d’évaluation.

## Conclusion

Vous savez maintenant **comment exporter du txt** depuis un classeur Excel avec Java et Aspose.Cells, comment **set significant digits**, comment **keep significant digits** dans le fichier exporté, et comment **save workbook as txt** avec un contrôle complet du format de sortie. Cette approche fonctionne aussi bien pour des exemples à une seule cellule que pour de grands ensembles de données, et elle vous offre la flexibilité d’adapter le processus d’exportation à une variété de systèmes en aval.

Ensuite, explorez des sujets connexes tels que **export excel to csv**, **convert Excel to JSON with Aspose.Cells**, ou **apply custom number formats before export**. Chacun de ces sujets s’appuie sur la même surface d’API et peut encore simplifier vos flux d’échange de données.

N’hésitez pas à expérimenter avec différents comptes de chiffres, séparateurs et sélections de plages pour répondre exactement aux exigences de votre projet. Bon codage !

## Que devez‑vous apprendre ensuite ?

Les tutoriels suivants couvrent des sujets étroitement liés qui s’appuient sur les techniques présentées dans ce guide. Chaque ressource inclut des exemples de code complets avec des explications pas à pas pour vous aider à maîtriser des fonctionnalités API supplémentaires et à explorer des approches d’implémentation alternatives dans vos propres projets.

- [Enregistrer Excel en txt – Guide complet C# pour exporter les nombres avec chiffres significatifs](/cells/english/net/converting-excel-files-to-other-formats/save-excel-as-txt-complete-c-guide-to-export-numbers-with-si/)
- [Comment exporter Excel en TXT avec un nombre limité de chiffres significatifs en Java](/cells/english/java/excel-import-export/how-to-export-excel-to-txt-with-limited-significant-digits-u/)
- [Définir un séparateur de cellule personnalisé – Exporter un tableau Excel en TXT](/cells/english/java/excel-import-export/set-custom-cell-separator-export-excel-table-to-txt/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}