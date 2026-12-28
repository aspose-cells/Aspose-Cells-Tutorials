---
category: general
date: 2026-12-28
description: Définir une formule Excel en Java avec Aspose.Cells, lire la valeur d’une
  cellule et afficher le résultat de la cellule Excel. Apprenez à écrire une formule
  matricielle et à développer des exemples de tableaux Excel.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- set excel formula
- read cell value
- print excel cell
- write array formula
- expand array excel
language: fr
lastmod: 2026-12-28
og_description: Définir une formule Excel en Java, lire la valeur d’une cellule et
  afficher les résultats des cellules Excel. Ce tutoriel montre comment écrire une
  formule matricielle et étendre une matrice Excel avec Aspose.Cells.
og_image_alt: Screenshot showing set Excel formula result in Java console
og_title: Définir une formule Excel en Java – guide complet pour lire et imprimer
  les cellules
schemas:
- author: Aspose
  dateModified: '2026-12-28'
  description: Set Excel formula in Java with Aspose.Cells, read cell value, and print
    Excel cell output. Learn to write array formula and expand array Excel examples.
  headline: How to set Excel formula and read cell value in Java
  type: TechArticle
- description: Set Excel formula in Java with Aspose.Cells, read cell value, and print
    Excel cell output. Learn to write array formula and expand array Excel examples.
  name: How to set Excel formula and read cell value in Java
  steps:
  - name: Create a workbook.
    text: Create a workbook.
  - name: '**Set Excel formula** (`EXPAND`) in a target cell.'
    text: '**Set Excel formula** (`EXPAND`) in a target cell.'
  - name: Recalculate the worksheet.
    text: Recalculate the worksheet.
  - name: '**Read cell value** and display it.'
    text: '**Read cell value** and display it.'
  type: HowTo
tags:
- Java
- Aspose.Cells
- Excel automation
title: Comment définir une formule Excel et lire la valeur d’une cellule en Java
url: /fr/java/formulas-functions/how-to-set-excel-formula-and-read-cell-value-in-java/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Comment définir une formule Excel et lire la valeur d'une cellule en Java

Si vous devez **set Excel formula** depuis du code Java, ce guide vous montre exactement comment le faire en utilisant Aspose.Cells. Vous apprendrez également à **read cell value**, **print Excel cell** le contenu, et **write array formula** avec la fonction `EXPAND` – une méthode courante pour **expand array Excel** les calculs.

Dans les sections suivantes, nous couvrons chaque étape, de la création d'un classeur à l'affichage du résultat final, afin que vous puissiez copier‑coller un programme complet et exécutable dans votre projet.

## Prérequis

* Java 17 ou version ultérieure (le code se compile avec n'importe quel JDK récent)
* Aspose.Cells for Java 23.9 ou plus récent – téléchargez depuis le [site web d'Aspose](https://purchase.aspose.com/).
* Un environnement de développement tel qu'IntelliJ IDEA, Eclipse ou VS Code.

Aucune configuration supplémentaire Maven ou Gradle n'est requise pour ce tutoriel ; nous utiliserons une exécution simple avec le `classpath`.

## Étape 1 : Créer un classeur et accéder à sa première feuille de calcul

La première chose à faire est de **set Excel formula** sur un nouveau classeur. Créer un classeur vous fournit une toile vierge où vous pouvez expérimenter en toute sécurité avec les formules sans affecter les fichiers existants.

```java
import com.aspose.cells.*;

public class SetExcelFormulaExample {
    public static void main(String[] args) throws Exception {
        // 1️⃣ Create a new workbook (in‑memory) and get the first worksheet
        Workbook workbook = new Workbook();                 // empty workbook
        Worksheet worksheet = workbook.getWorksheets().get(0);
        Cells cells = worksheet.getCells();
```

*Pourquoi c'est important* : `Workbook` est le point d'entrée pour toutes les opérations Excel. En travaillant avec un classeur en mémoire, vous évitez la surcharge d'E/S lors du test des formules.

## Étape 2 : Écrire une formule de tableau en utilisant la fonction EXPAND

Nous allons maintenant **write array formula** qui étend un tableau statique `{1,2,3}` en une plage de 5 lignes et 1 colonne. La fonction `EXPAND` fait partie du moteur de tableau dynamique d'Excel et est idéale pour générer des données de manière programmatique.

```java
        // 2️⃣ Set the formula that expands an array and place it in cell A1
        cells.get("A1").setFormula("=EXPAND({1,2,3},5,1)"); // write array formula
```

*Explication* :
* `EXPAND(array, rows, columns)` indique à Excel de prendre le tableau fourni et de remplir une grille de la taille demandée.
* `{1,2,3}` est un tableau littéral ; `5` lignes et `1` colonne produisent une liste verticale : 1, 2, 3, 0, 0 (les cellules vides sont affichées comme 0 lorsqu'elles sont lues comme une chaîne).

## Étape 3 : Recalculer la feuille de calcul afin que la formule soit évaluée

Aspose.Cells n'évalue pas automatiquement les formules après les avoir définies. Vous devez déclencher un passage de calcul.

```java
        // 3️⃣ Force calculation so the EXPAND formula is evaluated
        cells.calculate();   // recalculate the worksheet
```

*Pourquoi* : Sans cet appel, la cellule contiendrait encore le texte de la formule, et toute opération ultérieure de **read cell value** renverrait l'expression non évaluée.

## Étape 4 : Lire la valeur de la cellule et afficher la cellule Excel

Enfin, nous **read cell value** depuis `A1` et **print Excel cell** la sortie dans la console. Cela montre que la formule a été évaluée avec succès.

```java
        // 4️⃣ Retrieve the calculated value from A1 and print it
        String result = cells.get("A1").getStringValue(); // read cell value
        System.out.println("Result in A1: " + result);    // print excel cell
    }
}
```

Lorsque vous exécutez le programme, vous devriez voir :

```
Result in A1: 1
```

Seul le premier élément du tableau étendu apparaît dans `A1` ; les lignes restantes (`A2`‑`A5`) contiennent les autres valeurs. Vous pouvez les vérifier en récupérant `A2`‑`A5` de manière similaire.

## Code source complet (prêt à copier)

```java
import com.aspose.cells.*;

public class SetExcelFormulaExample {
    public static void main(String[] args) throws Exception {
        // Step 1 – create workbook and worksheet
        Workbook workbook = new Workbook();
        Worksheet worksheet = workbook.getWorksheets().get(0);
        Cells cells = worksheet.getCells();

        // Step 2 – write array formula that expands {1,2,3} to 5 rows, 1 column
        cells.get("A1").setFormula("=EXPAND({1,2,3},5,1)");

        // Step 3 – calculate the worksheet so the formula takes effect
        cells.calculate();

        // Step 4 – read the evaluated value and print it
        String result = cells.get("A1").getStringValue(); // read cell value
        System.out.println("Result in A1: " + result);    // print excel cell
    }
}
```

### Sortie attendue

```
Result in A1: 1
```

Si vous interrogez `A2` à `A5`, vous recevrez respectivement `2`, `3`, `0` et `0`.

## Pièges courants et conseils de bonnes pratiques

| Problème | Pourquoi cela se produit | Solution |
|----------|--------------------------|----------|
| **Formule non évaluée** | Oublier d'appeler `cells.calculate()` laisse la cellule avec la chaîne de formule brute. | Appelez toujours `calculate()` après avoir défini une formule. |
| **Dimensions de tableau incorrectes** | Fournir un nombre de lignes inférieur au tableau source tronque les données. | Assurez‑vous que l'argument `rows` est ≥ le nombre d'éléments du tableau source. |
| **Lecture du mauvais type de données** | Utiliser `getDoubleValue()` sur une cellule contenant uniquement du texte génère une exception. | Utilisez `getStringValue()` pour les lectures génériques, ou `getDoubleValue()` uniquement lorsque vous savez que la cellule contient un résultat numérique. |
| **JAR Aspose.Cells manquant** | Le programme ne compilera pas si la bibliothèque n’est pas sur le classpath. | Ajoutez `aspose-cells-23.9.jar` au chemin de construction de votre projet ou aux dépendances Maven/Gradle. |

## Extension de l'exemple

Vous pouvez facilement adapter ce modèle à d'autres scénarios :

* **Write a multi‑cell array formula** – définissez la formule sur la cellule en haut à gauche d'une plage et laissez `EXPAND` remplir le reste.
* **Read the entire expanded range** – bouclez sur `cells.getRows().get(i).get("A"+i)` pour collecter toutes les valeurs.
* **Export to an actual .xlsx file** – après le calcul, appelez `workbook.save("output.xlsx");` pour persister les résultats.

Ces extensions vous permettent de créer des pipelines d'automatisation Excel complets tout en conservant les étapes principales—**set Excel formula**, **read cell value**, **print Excel cell**—identiques.

## Conclusion

Vous disposez maintenant d'une solution complète, de bout en bout, pour **set Excel formula** depuis Java, **write array formula** avec `EXPAND`, **read cell value**, et **print Excel cell** en utilisant Aspose.Cells. L'exemple montre le flux de travail essentiel :

1. Créez un classeur.  
2. **Set Excel formula** (`EXPAND`) dans une cellule cible.  
3. Recalculez la feuille de calcul.  
4. **Read cell value** et affichez‑la.

À partir de là, vous pouvez explorer des fonctions plus avancées, des ensembles de données plus volumineux, ou intégrer la logique dans des services web, des tâches batch ou des outils de bureau. Bon codage !

## Que devriez‑vous apprendre ensuite ?

Les tutoriels suivants couvrent des sujets étroitement liés qui s'appuient sur les techniques démontrées dans ce guide. Chaque ressource comprend des exemples de code complets et fonctionnels avec des explications étape par étape pour vous aider à maîtriser des fonctionnalités supplémentaires de l'API et explorer des approches d'implémentation alternatives dans vos propres projets.

- [Lire un fichier Excel Java – Maîtriser la manipulation des cellules de classeur avec Aspose.Cells](/cells/english/java/cell-operations/aspose-cells-java-workbook-cell-manipulation/)
- [Trier les valeurs uniques Excel – Guide complet Java pour définir des formules de tableau](/cells/english/java/formulas-functions/sort-unique-values-excel-complete-java-guide-to-set-array-fo/)
- [Maîtriser Aspose.Cells Java : Comment interrompre le calcul de formule dans Excel](/cells/english/java/calculation-engine/master-aspose-cells-java-interrupt-formula-calculation-workbook/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}