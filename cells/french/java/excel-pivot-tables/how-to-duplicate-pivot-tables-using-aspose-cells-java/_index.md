---
category: general
date: 2026-12-02
description: Comment dupliquer les tableaux croisés dynamiques dans Excel avec Aspose.Cells
  Java. Apprenez à copier des lignes, à préserver les tableaux croisés dynamiques
  et à enregistrer le classeur efficacement.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to duplicate pivot
- how to copy rows
- copy rows excel workbook
- copy rows with pivot
- aspose.cells copy rows
language: fr
lastmod: 2026-12-02
og_description: Comment dupliquer des tableaux croisés dynamiques avec Aspose.Cells
  Java. Suivez ce guide étape par étape pour copier des lignes, conserver le tableau
  croisé intact et enregistrer le classeur.
og_image_alt: Screenshot showing how to duplicate pivot tables by copying rows in
  an Excel workbook
og_title: Dupliquer des tableaux croisés dynamiques dans Excel avec Aspose.Cells Java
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
title: Comment dupliquer des tableaux croisés dynamiques en utilisant Aspose.Cells
  Java
url: /fr/java/excel-pivot-tables/how-to-duplicate-pivot-tables-using-aspose-cells-java/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Comment dupliquer des tableaux croisés dynamiques avec Aspose.Cells Java

Si vous devez **comment dupliquer un tableau croisé dynamique** dans un classeur Excel, ce guide vous montre une solution complète, prête à l’emploi. En copiant les lignes contenant le tableau croisé dynamique d’origine, Aspose.Cells crée automatiquement un tableau croisé dynamique dupliqué à la nouvelle position, en conservant toutes les connexions de données et le formatage.

Copier des lignes dans Excel peut être délicat lorsqu’un tableau croisé dynamique est impliqué, mais Aspose.Cells gère la logique de plage sous‑jacent pour vous. Dans les sections ci‑dessous, vous verrez comment **comment copier des lignes**, garder le tableau croisé dynamique intact, et enregistrer le fichier modifié — le tout avec du code Java simple.

## Prérequis

Avant de commencer, assurez‑vous d’avoir :

- Java 17 (ou version ultérieure) installé et configuré dans votre IDE.  
- Aspose.Cells for Java 23.9 ou plus récent. Vous pouvez l’obtenir sur le [site Aspose](https://purchase.aspose.com/).  
- Un classeur Excel (`input.xlsx`) contenant au moins un tableau croisé dynamique sur la première feuille.  
- Une connaissance de base de la structure d’un projet Java et de la gestion des dépendances Maven/Gradle.

## Étape 1 : Charger le classeur qui contient le tableau croisé dynamique

La première opération consiste à ouvrir le classeur source. Aspose.Cells lit le fichier dans un objet `Workbook`, vous donnant accès à chaque feuille, cellule et tableau croisé dynamique.

```java
import com.aspose.cells.*;

public class CopyPivotTableTutorial {
    public static void main(String[] args) throws Exception {
        // Load the workbook that contains the pivot table
        Workbook workbook = new Workbook("YOUR_DIRECTORY/input.xlsx");
```

**Pourquoi c’est important :** Le chargement du fichier crée une représentation en mémoire, de sorte que les opérations suivantes comme **copier des lignes avec tableau croisé dynamique** sont exécutées sans modifier le fichier original sur le disque.

## Étape 2 : Accéder à la feuille où réside le tableau croisé dynamique

La plupart des classeurs placent le tableau croisé dynamique sur la première feuille, mais vous pouvez sélectionner n’importe quelle feuille par index ou par nom. Ici nous récupérons la première feuille (`0`‑based index).

```java
        // Access the first worksheet where the pivot table resides
        Worksheet worksheet = workbook.getWorksheets().get(0);
```

**Astuce :** Si vous avez plusieurs tableaux croisés dynamiques, utilisez `worksheet.getPivotTables().get(index)` pour cibler un tableau spécifique avant de copier les lignes.

## Étape 3 : Copier les lignes 0‑20 pour commencer à la ligne 30 (dupliquer le tableau croisé dynamique)

La méthode `copyRows` copie un bloc complet de lignes, y compris les tableaux croisés dynamiques intégrés. L’appel ci‑dessous copie les lignes 0‑20 et insère le duplicata à partir de la ligne 30.

```java
        // Copy rows 0‑20 to start at row 30.
        // This range copy also duplicates the pivot table within the new area.
        worksheet.getCells().copyRows(0, 20, 30);
```

**Comment cela fonctionne :**  
- `firstRow` = 0 – l’index de la première ligne à copier (zéro‑based).  
- `totalRows` = 20 – nombre de lignes à copier.  
- `newRowIndex` = 30 – la ligne de destination de départ.  

Comme la plage source contient un tableau croisé dynamique, Aspose.Cells crée automatiquement une nouvelle définition de tableau croisé dynamique dans la plage de destination. C’est le cœur du **comment dupliquer un tableau croisé dynamique** sans recréer manuellement le cache du tableau.

### Variations courantes

| Variation | Extrait de code | Quand l'utiliser |
|-----------|-----------------|------------------|
| Copie d’une plage différente | `worksheet.getCells().copyRows(5, 10, 50);` | Lorsque le tableau croisé dynamique commence à une ligne plus tardive. |
| Conserver uniquement le formatage original | `CopyOptions options = new CopyOptions(); options.setPasteType(PasteType.ALL); worksheet.getCells().copyRows(0, 20, 30, options);` | Si vous avez besoin d’un contrôle fin sur ce qui est copié. |
| Dupliquer plusieurs tableaux croisés dynamiques | Boucler sur `worksheet.getPivotTables()` et appeler `copyRows` pour chaque plage de tableau. | Classeurs contenant plusieurs tableaux croisés dynamiques sur la même feuille. |

## Étape 4 : Enregistrer le classeur modifié

Après l’opération de copie, écrivez le classeur sur le disque. Vous pouvez écraser le fichier original ou en créer un nouveau.

```java
        // Save the modified workbook with the copied pivot table
        workbook.save("YOUR_DIRECTORY/output.xlsx");
    }
}
```

**Vérification du résultat :** Ouvrez `output.xlsx` dans Excel. Vous verrez le tableau croisé dynamique original inchangé, plus un second tableau commençant à la ligne 31 (puisque les lignes sont zéro‑based, la ligne 30 correspond à la 31ᵉ ligne). Tous les champs de données, filtres et éléments calculés sont conservés.

## Exemple complet, exécutable

En assemblant les morceaux, voici le programme complet que vous pouvez coller dans une classe Java et exécuter immédiatement :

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

**Sortie attendue :**  
- `output.xlsx` contient le tableau croisé dynamique original à son emplacement initial.  
- Un second tableau apparaît à partir de la ligne 31, reproduisant la mise en page et la source de données d’origine.  

Vous pouvez maintenant utiliser le tableau dupliqué pour des analyses comparatives, des rapports sur des périodes différentes, ou simplement comme copie de sauvegarde.

## Cas limites et conseils de bonnes pratiques

### 1. Plusieurs tableaux croisés dynamiques sur la même feuille
Si la plage source comprend plus d’un tableau croisé dynamique, `copyRows` duplique **tous** les tableaux de cette plage. Pour ne copier qu’un seul tableau, isolez d’abord sa plage :

```java
int pivotStart = worksheet.getPivotTables().get(0).getRow();
int pivotRows = worksheet.getPivotTables().get(0).getRowCount();
worksheet.getCells().copyRows(pivotStart, pivotRows, newRow);
```

### 2. Classeurs volumineux
Copier des milliers de lignes peut consommer beaucoup de mémoire. Utilisez `Workbook.setMemorySetting(MemorySetting.MEMORY_PREFERENCE)` pour que Aspose.Cells fonctionne en mode basse consommation.

### 3. Conserver les formules qui référencent le tableau original
Les formules pointant vers le tableau original restent inchangées. Si vous avez besoin qu’elles référencent le nouveau tableau, ajustez les formules après la copie :

```java
worksheet.getCells().replace("\\$A\\$1", "$A$31", new ReplaceOptions(ReplaceOptions.REGEX));
```

### 4. Lorsque le tableau utilise une source de données externe
Le tableau dupliqué continue d’utiliser la même connexion externe. Vérifiez que la connexion est toujours valide, ou recréez‑la avec `PivotTable.setDataSource()`.

### 5. Copier des lignes sans tableau croisé dynamique
Si la plage source **ne** contient **pas** de tableau croisé dynamique, `copyRows` se comporte comme une copie de lignes classique. Cela est utile lorsque vous voulez **copier des lignes dans un classeur Excel** à d’autres fins, comme déplacer des lignes d’en‑tête.

## Questions fréquentes

**Q : `copyRows` copie‑t‑il également les styles de cellule ?**  
R : Oui. Par défaut, Aspose.Cells copie les valeurs, formules, formats et cellules fusionnées. Utilisez `CopyOptions` pour modifier ce comportement.

**Q : Puis‑je copier des lignes vers une autre feuille ?**  
R : Pas directement avec `copyRows`. À la place, copiez la plage dans un objet `Range` puis utilisez `range.copy(anotherWorksheet.getCells())`.

**Q : Que se passe‑t‑il si la ligne de destination contient déjà des données ?**  
R : La méthode écrase les lignes existantes à partir de l’index de destination. Effacez d’abord les lignes cibles si vous devez les conserver.

## Conclusion

Vous savez maintenant **comment dupliquer un tableau croisé dynamique** dans un classeur Excel en utilisant la méthode `copyRows` d’Aspose.Cells Java.

## Que devriez‑vous apprendre ensuite ?

Les tutoriels suivants couvrent des sujets étroitement liés qui s’appuient sur les techniques démontrées dans ce guide. Chaque ressource inclut des exemples de code complets avec des explications pas à pas pour vous aider à maîtriser d’autres fonctionnalités de l’API et explorer des approches alternatives dans vos propres projets.

- [Comment copier un tableau croisé dynamique en Java avec Aspose.Cells – guide pas‑à‑pas](/cells/english/java/excel-pivot-tables/how-to-copy-pivot-table-in-java-with-aspose-cells-step-by-st/)
- [Comment copier des tableaux croisés dynamiques entre classeurs Excel en Java](/cells/english/java/excel-pivot-tables/how-to-copy-pivot-tables-between-excel-workbooks-in-java/)
- [Comment créer des tableaux croisés dynamiques dans Excel avec Aspose.Cells for Java : guide complet](/cells/english/java/data-analysis/create-pivot-tables-excel-aspose-cells-java/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}