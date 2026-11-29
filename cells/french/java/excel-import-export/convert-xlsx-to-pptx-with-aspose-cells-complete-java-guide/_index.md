---
category: general
date: 2026-11-28
description: Convertir xlsx en pptx avec Aspose.Cells en Java. Apprenez comment enregistrer
  Excel en PowerPoint, exporter un graphique vers PowerPoint et garder les graphiques
  modifiables.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- convert xlsx to pptx
- save excel as powerpoint
- export chart to powerpoint
- how to export excel to pptx
- save workbook as pptx
language: fr
lastmod: 2026-11-28
og_description: Convertir xlsx en pptx avec Aspose.Cells. Ce guide vous montre comment
  enregistrer Excel en PowerPoint, exporter un graphique vers PowerPoint et garder
  le graphique modifiable.
og_image_alt: Diagram illustrating the convert xlsx to pptx workflow in a Java IDE
og_title: Convertir xlsx en pptx avec Aspose.Cells – tutoriel Java étape par étape
schemas:
- author: Aspose
  dateModified: '2026-11-28'
  description: Convert xlsx to pptx using Aspose.Cells in Java. Learn how to save
    Excel as PowerPoint, export chart to PowerPoint, and keep charts editable.
  headline: Convert xlsx to pptx with Aspose.Cells – complete Java guide
  type: TechArticle
- description: Convert xlsx to pptx using Aspose.Cells in Java. Learn how to save
    Excel as PowerPoint, export chart to PowerPoint, and keep charts editable.
  name: Convert xlsx to pptx with Aspose.Cells – complete Java guide
  steps:
  - name: Maven
    text: '```xml <dependency> <groupId>com.aspose</groupId> <artifactId>aspose-cells</artifactId>
      <version>24.9</version> <!-- Use the latest stable version --> </dependency>
      ```'
  - name: Gradle
    text: '```groovy implementation ''com.aspose:aspose-cells:24.9'' ```'
  - name: Can I convert a workbook with multiple worksheets?
    text: Yes. Each worksheet becomes a separate slide. If a sheet has no chart, Aspose.Cells
      adds a blank slide, which you can later delete manually or programmatically.
  - name: What about password‑protected workbooks?
    text: 'Load the workbook with a password:'
  - name: Do I need a license for large files?
    text: The evaluation version works for files up to 5 MB. For production workloads,
      obtain a commercial license to remove size limits and watermarks.
  - name: How to keep original column widths in PowerPoint?
    text: Use `PptxSaveOptions.setPreserveColumnWidths(true)`. This ensures that any
      data tables embedded in the slide keep the same visual layout as in Excel.
  type: HowTo
tags:
- Aspose.Cells
- Java
- Excel‑to‑PowerPoint
- chart export
title: Convertir xlsx en pptx avec Aspose.Cells – guide complet Java
url: /fr/java/excel-import-export/convert-xlsx-to-pptx-with-aspose-cells-complete-java-guide/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Convertir xlsx en pptx avec Aspose.Cells – guide complet Java

Si vous devez **convertir xlsx en pptx** tout en conservant les graphiques modifiables, ce tutoriel vous montre exactement comment faire. En utilisant Aspose.Cells for Java, vous pouvez **enregistrer Excel en PowerPoint** en une seule ligne de code, rendant le graphique et tout objet OLE intégré entièrement modifiable dans PowerPoint.

Nous parcourrons l'ensemble du processus — de l'ajout de la bibliothèque à votre projet, au chargement du classeur, jusqu'à son exportation en fichier PPTX. À la fin, vous pourrez **exporter un graphique vers PowerPoint** et conserver l'interactivité originale.

## Ce dont vous avez besoin

- Java 17 ou version ultérieure (le code fonctionne également avec Java 8+)  
- Maven ou Gradle pour la gestion des dépendances (optionnel mais recommandé)  
- Un fichier Excel (`.xlsx`) contenant au moins un graphique ou un objet OLE  
- Une licence Aspose.Cells for Java (l'évaluation gratuite fonctionne pour les tests)  

> **Astuce :** Si vous prévoyez d'exécuter cela sur un serveur CI, stockez le fichier de licence dans un emplacement sécurisé et chargez‑le programmaticalement pour éviter les filigranes d'évaluation.

## Étape 1 : Ajouter Aspose.Cells à votre projet

### Maven

```xml
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-cells</artifactId>
    <version>24.9</version> <!-- Use the latest stable version -->
</dependency>
```

### Gradle

```groovy
implementation 'com.aspose:aspose-cells:24.9'
```

L'ajout de la dépendance rend les classes `Workbook` et `SaveFormat` disponibles, ce qui est essentiel pour l'opération de **convertir xlsx en pptx**.

## Étape 2 : Charger le classeur Excel contenant le graphique

```java
import com.aspose.cells.*;

public class EditableChartToPptx {
    public static void main(String[] args) throws Exception {
        // Load the .xlsx file that holds the chart and any embedded OLE objects
        Workbook workbook = new Workbook("YOUR_DIRECTORY/ChartWithOle.xlsx");
```

*Pourquoi c'est important :*  
L'objet `Workbook` représente l'intégralité du fichier Excel en mémoire. Lorsque le fichier comprend un graphique, Aspose.Cells traite le graphique comme un objet de dessin natif, qui peut ensuite être mappé à la forme d'une diapositive PowerPoint.

## Étape 3 : (Facultatif) Configurer les options d'enregistrement

Dans la plupart des scénarios, vous n'avez pas besoin d'options spéciales — Aspose.Cells conserve automatiquement le graphique modifiable. Si vous souhaitez contrôler la qualité de l'image ou la taille de la diapositive, vous pouvez utiliser `PptxSaveOptions` :

```java
        // Optional: fine‑tune the PPTX output
        PptxSaveOptions options = new PptxSaveOptions();
        options.setSlideSize(PptxSaveOptions.SlideSize.A4); // example: set slide size to A4
        // No need to set anything else for editability
```

Omettre les options fonctionne parfaitement pour une conversion simple de **enregistrement du classeur en pptx**.

## Étape 4 : Enregistrer le classeur en fichier PPTX

```java
        // Save the workbook as PowerPoint; charts and OLE objects stay editable
        workbook.save("YOUR_DIRECTORY/ChartEditable.pptx", SaveFormat.PPTX);
    }
}
```

*Explication :*  
`SaveFormat.PPTX` indique à Aspose.Cells de générer une présentation PowerPoint. En interne, la bibliothèque convertit chaque feuille Excel en une diapositive et mappe les graphiques aux objets graphiques PowerPoint, en préservant leur modifiabilité. C'est le cœur de **comment exporter excel en pptx**.

## Étape 5 : Vérifier le résultat

1. Ouvrez `ChartEditable.pptx` dans Microsoft PowerPoint.  
2. Cliquez sur le graphique — vous devriez voir l'interface native d'édition de graphique PowerPoint (séries de données, axes, etc.).  
3. Si le classeur contenait un objet OLE intégré (par ex., un autre fichier Excel), double‑cliquez dessus ; PowerPoint lancera l'éditeur intégré.

Si le graphique apparaît comme une image statique, vérifiez que vous avez utilisé la dernière version d'Aspose.Cells et que le fichier Excel source contient réellement un objet graphique, et non une image.

## Questions fréquentes et cas particuliers

### Puis-je convertir un classeur avec plusieurs feuilles ?

Oui. Chaque feuille devient une diapositive distincte. Si une feuille ne contient aucun graphique, Aspose.Cells ajoute une diapositive vierge, que vous pouvez ensuite supprimer manuellement ou programmaticalement.

### Qu'en est‑il des classeurs protégés par mot de passe ?

Chargez le classeur avec un mot de passe :

```java
LoadOptions loadOptions = new LoadOptions(LoadFormat.XLSX);
loadOptions.setPassword("mySecret");
Workbook protectedWb = new Workbook("Protected.xlsx", loadOptions);
```

Puis enregistrez en PPTX comme indiqué précédemment. Le mot de passe n'affecte **pas** la modifiabilité des graphiques dans le fichier PowerPoint résultant.

### Ai‑je besoin d'une licence pour les gros fichiers ?

La version d'évaluation fonctionne pour les fichiers jusqu'à 5 Mo. Pour les charges de travail en production, obtenez une licence commerciale afin de supprimer les limites de taille et les filigranes.

### Comment conserver les largeurs de colonnes d'origine dans PowerPoint ?

Utilisez `PptxSaveOptions.setPreserveColumnWidths(true)`. Cela garantit que les tableaux de données intégrés à la diapositive conservent la même mise en page visuelle qu'ils avaient dans Excel.

## Exemple complet fonctionnel

```java
import com.aspose.cells.*;

public class EditableChartToPptx {
    public static void main(String[] args) throws Exception {
        // 1️⃣ Load the workbook that contains the chart and any OLE objects
        Workbook workbook = new Workbook("YOUR_DIRECTORY/ChartWithOle.xlsx");

        // 2️⃣ (Optional) Set PPTX-specific options – not required for editability
        PptxSaveOptions options = new PptxSaveOptions();
        options.setPreserveColumnWidths(true); // keep table layout if needed

        // 3️⃣ Save the workbook as a PowerPoint presentation
        workbook.save("YOUR_DIRECTORY/ChartEditable.pptx", SaveFormat.PPTX);
        // The resulting PPTX keeps the chart fully editable
    }
}
```

**Résultat attendu :** Un fichier nommé `ChartEditable.pptx` apparaît dans `YOUR_DIRECTORY`. L'ouvrir dans PowerPoint montre chaque feuille comme une diapositive, avec tout graphique rendu comme un objet graphique PowerPoint modifiable.

## Conclusion

Vous savez maintenant comment **convertir xlsx en pptx** en utilisant Aspose.Cells for Java, en conservant les graphiques et les objets OLE entièrement modifiables. Cette approche est la méthode la plus fiable pour **enregistrer Excel en PowerPoint**, et elle répond également à la question courante **comment exporter excel en pptx**.  

Ensuite, explorez des sujets connexes tels que **exporter un graphique vers PowerPoint** avec des thèmes personnalisés, ou automatisez la conversion en masse de plusieurs classeurs en utilisant le même modèle. Expérimentez avec `PptxSaveOptions` pour ajuster finement la taille des diapositives, la qualité des images et la mise en page, et vous disposerez d'un pipeline prêt pour la production pour les transformations Excel‑vers‑PowerPoint.

## Que devriez‑vous apprendre ensuite ?

Les tutoriels suivants couvrent des sujets étroitement liés qui s'appuient sur les techniques démontrées dans ce guide. Chaque ressource comprend des exemples de code complets et fonctionnels avec des explications étape par étape pour vous aider à maîtriser des fonctionnalités API supplémentaires et explorer des approches d'implémentation alternatives dans vos propres projets.

- [Comment enregistrer un PPTX depuis Excel – Guide complet pour exporter une feuille Excel vers PowerPoint](/cells/english/java/integration-interoperability/how-to-save-pptx-from-excel-complete-guide-to-export-excel-s/)
- [Comment convertir Excel en PowerPoint avec Aspose.Cells for Java](/cells/english/java/integration-interoperability/how-to-convert-excel-to-powerpoint-with-aspose-cells-for-jav/)
- [Comment exporter une feuille Excel vers PowerPoint avec Aspose.Cells en Java](/cells/english/java/excel-import-export/how-to-export-excel-sheet-to-powerpoint-with-aspose-cells-in/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}