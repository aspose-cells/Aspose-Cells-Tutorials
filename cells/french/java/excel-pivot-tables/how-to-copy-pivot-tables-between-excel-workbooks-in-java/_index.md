---
category: general
date: 2027-01-01
description: Comment copier des tableaux croisés dynamiques en Java avec Aspose.Cells.
  Apprenez à dupliquer les tableaux croisés dynamiques, à définir la plage du tableau
  croisé dynamique et à copier la plage entre les classeurs.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to copy pivot
- duplicate pivot table
- duplicate excel pivot
- define pivot table range
- copy range between workbooks
language: fr
lastmod: 2027-01-01
og_description: Comment copier des tableaux croisés dynamiques en Java avec Aspose.Cells.
  Ce guide vous montre comment dupliquer des tableaux croisés dynamiques, définir
  la plage du tableau croisé dynamique et copier la plage entre des classeurs.
og_image_alt: Screenshot showing how to copy pivot tables between Excel workbooks
  in Java
og_title: Comment copier des tableaux croisés dynamiques entre des classeurs Excel
  en Java
schemas:
- author: Aspose
  dateModified: '2027-01-01'
  description: How to copy pivot tables in Java using Aspose.Cells. Learn to duplicate
    pivot tables, define pivot table range, and copy range between workbooks.
  headline: How to copy pivot tables between Excel workbooks in Java
  type: TechArticle
- description: How to copy pivot tables in Java using Aspose.Cells. Learn to duplicate
    pivot tables, define pivot table range, and copy range between workbooks.
  name: How to copy pivot tables between Excel workbooks in Java
  steps:
  - name: '**Loads** the source file (`source.xlsx`).'
    text: '**Loads** the source file (`source.xlsx`).'
  - name: '**Defines** the exact area that holds the pivot (`A1:G20`).'
    text: '**Defines** the exact area that holds the pivot (`A1:G20`).'
  - name: '**Creates** a brand‑new workbook to avoid cache collisions.'
    text: '**Creates** a brand‑new workbook to avoid cache collisions.'
  - name: '**Copies** the range from source to destination, preserving the pivot definition.'
    text: '**Copies** the range from source to destination, preserving the pivot definition.'
  - name: '**Saves** the result as `dest.xlsx`.'
    text: '**Saves** the result as `dest.xlsx`.'
  type: HowTo
tags:
- Java
- Aspose.Cells
- Excel automation
- Pivot tables
title: Comment copier des tableaux croisés dynamiques entre des classeurs Excel en
  Java
url: /fr/java/excel-pivot-tables/how-to-copy-pivot-tables-between-excel-workbooks-in-java/
---

# Comment copier des tableaux croisés dynamiques entre des classeurs Excel en Java

Si vous avez besoin de **how to copy pivot** tables d'un classeur à un autre, ce guide vous fournit une solution complète, prête à l'exécution. Que vous construisiez un moteur de reporting ou que vous automatisiez la consolidation de données, vous verrez exactement comment dupliquer un tableau croisé dynamique sans perdre sa définition ni son formatage.

Copier un tableau croisé dynamique, c’est plus que déplacer des cellules brutes ; vous devez préserver le cache du tableau croisé dynamique et la plage sous‑jacente. Dans les étapes ci‑dessous, nous allons **duplicate pivot table** objects, **define pivot table range**, et **copy range between workbooks** en utilisant la bibliothèque Aspose.Cells for Java.

## Ce dont vous avez besoin

- Java 17 ou plus récent (le code se compile également avec JDK 8+)
- Aspose.Cells for Java (version 23.10 ou ultérieure) – ajoutez la dépendance Maven affichée dans le premier bloc de code
- Deux fichiers Excel : un classeur source contenant le tableau croisé dynamique et un classeur de destination vide (le tutoriel crée la destination automatiquement)

## Étape 1 : Ajouter Aspose.Cells à votre projet

```xml
<!-- pom.xml -->
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-cells</artifactId>
    <version>23.10</version>
</dependency>
```

L’ajout de la dépendance rend les classes `Workbook`, `Worksheet` et `Range` disponibles. Une fois la construction terminée, vous pouvez commencer à écrire du code Java qui **how to copy pivot** data.

## Étape 2 : Charger le classeur source et localiser la plage du tableau croisé dynamique

```java
import com.aspose.cells.*;

public class PivotCopyDemo {
    public static void main(String[] args) throws Exception {

        // Load the source workbook that already contains a pivot table
        Workbook sourceWorkbook = new Workbook("YOUR_DIRECTORY/source.xlsx");

        // Get the first worksheet (adjust the index if your pivot lives elsewhere)
        Worksheet sourceWorksheet = sourceWorkbook.getWorksheets().get(0);

        // Define the range that encloses the entire pivot table.
        // This is the essential part of "define pivot table range".
        Range pivotRange = sourceWorksheet.getCells().createRange("A1:G20");

        // -------------------------------------------------------------
        // From here we will duplicate the pivot table into a new workbook.
        // -------------------------------------------------------------
```

**Why we define the range** : Aspose.Cells considère un tableau croisé dynamique comme un ensemble de cellules groupées. En créant explicitement un `Range` qui couvre le tableau croisé dynamique, nous garantissons que le cache et les paramètres de champs voyagent avec les données. Ignorer cette étape entraîne souvent une simple copie des valeurs, ce qui va à l’encontre du but des opérations **duplicate excel pivot**.

## Étape 3 : Créer le classeur de destination

```java
        // Create an empty workbook that will receive the copied pivot
        Workbook destinationWorkbook = new Workbook();
        Worksheet destinationWorksheet = destinationWorkbook.getWorksheets().get(0);
```

Créer un nouveau classeur garantit que la destination ne contient pas déjà un cache de tableau croisé dynamique en conflit. Cette approche est la façon la plus sûre de **duplicate pivot table** objects.

## Étape 4 : Copier la plage définie – le cœur de "copy range between workbooks"

```java
        // Perform the actual copy. The source range includes the pivot definition.
        destinationWorksheet.getCells().copyRange(
                pivotRange,
                destinationWorksheet.getCells().createRange("A1")
        );

        // Save the new workbook
        destinationWorkbook.save("YOUR_DIRECTORY/dest.xlsx");
    }
}
```

La méthode `copyRange` copie tout ce qui se trouve dans `pivotRange`, y compris le cache du tableau croisé dynamique, les paramètres de champs et le formatage. Après cet appel, le classeur de destination contient un **duplicate excel pivot** qui se comporte exactement comme l’original.

### Ce que fait le code, étape par étape

1. **Loads** le fichier source (`source.xlsx`).  
2. **Defines** la zone exacte qui contient le tableau croisé dynamique (`A1:G20`).  
3. **Creates** un tout nouveau classeur pour éviter les collisions de cache.  
4. **Copies** la plage du source vers la destination, en préservant la définition du tableau croisé dynamique.  
5. **Saves** le résultat sous `dest.xlsx`.

## Étape 5 : Vérifier le tableau croisé dynamique dupliqué

Ouvrez `dest.xlsx` dans Excel :

- Le tableau croisé dynamique apparaît dans la cellule `A1` de la première feuille.  
- Actualiser le tableau croisé dynamique montre la même source de données que l’original.  
- Le formatage (largeurs de colonnes, formats numériques) est intact.

Si vous devez copier plusieurs tableaux croisés dynamiques, répétez **Step 2** avec les adresses de plage appropriées et appelez `copyRange` pour chacun d’eux.

## Gestion des cas limites courants

| Situation | How to address it |
|-----------|-------------------|
| **Le tableau croisé dynamique utilise une source de données externe** | Après la copie, appelez `pivotTable.refresh()` pour rétablir le lien, ou définissez manuellement la source de données avec `pivotTable.setDataSource("Sheet1!A1:D100")`. |
| **Plusieurs feuilles de calcul contiennent des tableaux croisés dynamiques liés** | Créez une feuille de destination pour chaque feuille source, puis copiez la plage dans la feuille correspondante. |
| **Préserver les slicers ou les timelines** | Les slicers sont des objets séparés ; copiez‑les avec `destinationWorksheet.getShapes().addCopy(sourceWorksheet.getShapes().get(i))`. |
| **Grand classeur (> 10 Mo)** | Utilisez `WorkbookSettings.setMemorySetting(MemorySetting.MEMORY_PREFERENCE)` avant le chargement pour réduire la pression mémoire. |

Ces variantes maintiennent votre logique **duplicate excel pivot** robuste dans des scénarios réels.

## Astuce : Utiliser des plages nommées pour une copie pérenne

Au lieu de coder en dur `"A1:G20"`, définissez une plage nommée dans le classeur source (par ex., `PivotArea`). Puis récupérez‑la avec :

```java
Name pivotName = sourceWorkbook.getWorksheets().getNames().get("PivotArea");
Range pivotRange = pivotName.getRange();
```

Les plages nommées s’adaptent automatiquement si le tableau croisé dynamique s’étend, ainsi votre script **how to copy pivot** reste valide sans modifications de code.

## Exemple complet, exécutable

```java
import com.aspose.cells.*;

public class PivotCopyDemo {
    public static void main(String[] args) throws Exception {

        // 1️⃣ Load the source workbook containing the pivot table
        Workbook sourceWorkbook = new Workbook("YOUR_DIRECTORY/source.xlsx");
        Worksheet sourceWorksheet = sourceWorkbook.getWorksheets().get(0);

        // 2️⃣ Define the range that includes the pivot table (define pivot table range)
        Range pivotRange = sourceWorksheet.getCells().createRange("A1:G20");

        // 3️⃣ Create a fresh destination workbook
        Workbook destinationWorkbook = new Workbook();
        Worksheet destinationWorksheet = destinationWorkbook.getWorksheets().get(0);

        // 4️⃣ Copy the defined range – this is the core of copy range between workbooks
        destinationWorksheet.getCells().copyRange(
                pivotRange,
                destinationWorksheet.getCells().createRange("A1")
        );

        // 5️⃣ Save the result
        destinationWorkbook.save("YOUR_DIRECTORY/dest.xlsx");

        System.out.println("Pivot table successfully duplicated!");
    }
}
```

L’exécution du programme affiche *« Pivot table successfully duplicated! »* et génère `dest.xlsx` avec une copie exacte du tableau croisé dynamique original. Cet extrait complet satisfait la exigence **how to copy pivot** sans nécessiter de scripts externes.

## Conclusion

Vous savez maintenant **how to copy pivot** tables entre des classeurs Excel en Java. En **defining the pivot table range**, en utilisant **copy range between workbooks**, et en enregistrant le résultat, vous obtenez un flux de travail fiable pour **duplicate pivot table**. À partir d’ici, vous pouvez :

- Étendre le script pour gérer plusieurs tableaux croisés dynamiques ou feuilles de calcul.  
- Incorporer la copie des slicers pour une interactivité plus riche.  
- Automatiser le processus dans un job batch qui consolide des dizaines de rapports.

N’hésitez pas à expérimenter les variantes présentées, et partagez vos réussites dans les commentaires. Bon codage !

## Que devriez‑vous apprendre ensuite ?

Les tutoriels suivants couvrent des sujets étroitement liés qui s’appuient sur les techniques démontrées dans ce guide. Chaque ressource comprend des exemples de code complets et fonctionnels avec des explications étape par étape pour vous aider à maîtriser des fonctionnalités API supplémentaires et explorer des approches d’implémentation alternatives dans vos propres projets.

- [Copy Pivot Table Between Workbooks – Step‑by‑Step Java Guide](/cells/english/java/excel-pivot-tables/copy-pivot-table-between-workbooks-step-by-step-java-guide/)
- [How to duplicate pivot tables using Aspose.Cells Java](/cells/english/java/excel-pivot-tables/how-to-duplicate-pivot-tables-using-aspose-cells-java/)
- [How to copy a pivot table between worksheets in Java](/cells/english/java/excel-pivot-tables/how-to-copy-a-pivot-table-between-worksheets-in-java/)