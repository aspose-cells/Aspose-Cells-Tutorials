---
category: general
date: 2026-12-28
description: Exporter Excel vers PPTX avec Aspose.Cells en C#. Découvrez comment convertir
  une feuille Excel en PowerPoint avec des formes éditables en quelques minutes.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- export excel to pptx
- convert excel worksheet to powerpoint
- how to export excel as powerpoint
- generate pptx from excel
language: fr
lastmod: 2026-12-28
og_description: Exportez Excel vers PPTX avec Aspose.Cells en C#. Ce tutoriel vous
  guide dans la conversion d’une feuille de calcul Excel en PowerPoint, en conservant
  les formes modifiables et la mise en page.
og_image_alt: Screenshot of a PowerPoint slide generated from an Excel sheet using
  Aspose.Cells
og_title: Exporter Excel vers PPTX – tutoriel complet C# pour les développeurs
schemas:
- author: Aspose
  dateModified: '2026-12-28'
  description: Export Excel to PPTX using Aspose.Cells in C#. Learn how to convert
    an Excel worksheet to PowerPoint with editable shapes in minutes.
  headline: Export Excel to PPTX with Aspose.Cells – step‑by‑step guide
  type: TechArticle
- description: Export Excel to PPTX using Aspose.Cells in C#. Learn how to convert
    an Excel worksheet to PowerPoint with editable shapes in minutes.
  name: Export Excel to PPTX with Aspose.Cells – step‑by‑step guide
  steps:
  - name: '**Create a new console project**'
    text: '**Create a new console project**'
  - name: '**Add the required NuGet packages**'
    text: '**Add the required NuGet packages**'
  - name: '**Copy `input.xlsx`** into the project root or a dedicated `data` folder.'
    text: '**Copy `input.xlsx`** into the project root or a dedicated `data` folder.'
  - name: '**Check shape editability** – Right‑click a shape in PowerPoint and choose
      **Edit Text**. If the option is available, the export succeeded.'
    text: '**Check shape editability** – Right‑click a shape in PowerPoint and choose
      **Edit Text**. If the option is available, the export succeeded.'
  - name: '**Missing shapes** – Ensure the original Excel shapes are not grouped with
      images; grouped objects may be rendered as a single image.'
    text: '**Missing shapes** – Ensure the original Excel shapes are not grouped with
      images; grouped objects may be rendered as a single image.'
  - name: '**Large ranges** – If the content looks cramped, increase the print area
      or adjust `FitToPages` to `(2,1)` to spread across two slides horizontally.'
    text: '**Large ranges** – If the content looks cramped, increase the print area
      or adjust `FitToPages` to `(2,1)` to spread across two slides horizontally.'
  type: HowTo
tags:
- Aspose.Cells
- C#
- PowerPoint automation
title: Exporter Excel vers PPTX avec Aspose.Cells – guide étape par étape
url: /fr/net/converting-excel-files-to-other-formats/export-excel-to-pptx-with-aspose-cells-step-by-step-guide/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Exporter Excel vers PPTX avec Aspose.Cells – guide étape par étape

Si vous devez **exporter Excel vers PPTX**, ce guide vous montre comment le faire avec Aspose.Cells en C#. Que vous souhaitiez *convertir une feuille de calcul Excel en PowerPoint* pour une présentation commerciale ou intégrer des données en direct dans une présentation, les étapes suivantes vous permettent de générer un fichier PPTX qui conserve les zones de texte et les formes éditables.

Vous apprendrez à configurer les options d'exportation, définir la zone de la feuille de calcul et produire une diapositive qui ressemble exactement à la plage source. Le tutoriel couvre également les pièges courants, comme la préservation de l'éditabilité des formes et l'ajustement de grandes plages sur une seule diapositive. À la fin, vous serez capable de **générer PPTX à partir d'Excel** dans n'importe quelle application .NET.

## Prérequis

* .NET 6.0 (ou .NET Framework 4.7.2+) installé  
* Une copie sous licence de **Aspose.Cells** et **Aspose.Slides** (l'évaluation gratuite fonctionne pour les tests)  
* Un IDE tel que Visual Studio 2022 ou VS Code avec l'extension C#  
* Un fichier Excel (`input.xlsx`) contenant les données et les formes que vous souhaitez exporter  

> **Astuce :** Conservez votre classeur Excel dans le même dossier que le projet pour éviter les problèmes de résolution de chemin pendant le développement.

## Exporter Excel vers PPTX – configuration du projet

1. **Créer un nouveau projet console**  

   ```bash
   dotnet new console -n ExcelToPptxDemo
   cd ExcelToPptxDemo
   ```

2. **Ajouter les packages NuGet requis**  

   ```bash
   dotnet add package Aspose.Cells
   dotnet add package Aspose.Slides
   ```

3. **Copier `input.xlsx`** dans la racine du projet ou dans un dossier dédié `data`.  

   Votre structure de fichiers devrait ressembler à :

   ```
   ExcelToPptxDemo/
   ├─ Program.cs
   ├─ input.xlsx
   └─ ExcelToPptxDemo.csproj
   ```

## Étape 1 : Charger le classeur Excel contenant des formes

La première ligne de code ouvre le classeur. Aspose.Cells lit le fichier sans nécessiter l'installation de Microsoft Office.

```csharp
using Aspose.Cells;
using Aspose.Slides;   // required for PPTX output

// Load the workbook
Workbook workbook = new Workbook("input.xlsx");
```

*Pourquoi c'est important :* Charger le classeur vous donne accès aux feuilles de calcul, aux graphiques et à tout objet de dessin (formes, zones de texte) que vous souhaitez garder éditables dans PowerPoint.

## Étape 2 : Configurer les options d'exportation pour garder les formes éditables

Lors de la conversion d'Excel en PowerPoint, vous souhaitez généralement que les formes restent éditables ; sinon elles deviennent des images statiques. La classe `ImageOrPrintOptions` vous permet de contrôler ce comportement.

```csharp
// Configure export options
ImageOrPrintOptions exportOptions = new ImageOrPrintOptions
{
    SaveFormat = SaveFormat.Pptx,          // Target format
    ExportEditableShapes = true            // Preserve TextBox/Shape editability
};
```

*Pourquoi c'est important :* Définir `ExportEditableShapes = true` garantit que la diapositive PPTX résultante contient des formes PowerPoint natives, et non des images aplaties. C’est essentiel pour quiconque prévoit de modifier la diapositive après l'exportation.

## Étape 3 : Définir la zone de la feuille de calcul à exporter et l'ajuster à une seule diapositive

Vous pouvez exporter la feuille entière ou une plage spécifique. Ici, nous définissons une zone d'impression (`A1:G20`) et forçons le contenu à tenir sur une seule diapositive.

```csharp
// Choose the first worksheet
Worksheet sheet = workbook.Worksheets[0];

// Define the printable area (adjust as needed)
sheet.PageSetup.PrintArea = "A1:G20";

// Fit the range to a single slide (1 page wide, 1 page tall)
sheet.PageSetup.FitToPages(1, 1);
```

*Pourquoi c'est important :* `PrintArea` limite l'exportation aux cellules qui vous intéressent, tandis que `FitToPages(1, 1)` met à l'échelle le contenu afin qu'il ne déborde pas sur des diapositives supplémentaires. C’est une exigence courante lorsque vous *comment exporter Excel en PowerPoint* pour une présentation concise.

## Étape 4 : Exporter la plage en tant que diapositive PPTX

Nous appelons maintenant la méthode `ExportToImage` sur la collection `Cells` de la feuille de calcul. Bien que le nom de la méthode mentionne « image », elle respecte le `SaveFormat` que nous avons défini et peut produire un fichier PPTX.

```csharp
// Export the defined range to PPTX
sheet.Cells.ExportToImage(
    startRow: 0,
    startColumn: 0,
    totalRows: sheet.Cells.MaxDataRow + 1,
    totalColumns: sheet.Cells.MaxDataColumn + 1,
    exportOptions,
    "output.pptx");
```

*Pourquoi c'est important :* `ExportToImage` lit la matrice de cellules, la rend en utilisant les options que nous avons configurées, et écrit une diapositive PowerPoint entièrement éditable dans `output.pptx`. La méthode crée automatiquement une diapositive par configuration de mise en page, donc avec `FitToPages(1,1)` vous obtenez exactement une diapositive.

### Résultat attendu

Ouvrez `output.pptx` dans Microsoft PowerPoint :

* La diapositive reflète la mise en page de `A1:G20` du fichier Excel original.  
* Toutes les zones de texte, formes et graphiques apparaissent comme des objets PowerPoint natifs, prêts à être modifiés.  
* Aucune perte de mise en forme — les polices, couleurs et bordures sont conservées.

## Étape 5 : Vérifier l'éditabilité et dépanner les problèmes courants

1. **Vérifier l'éditabilité des formes** – Faites un clic droit sur une forme dans PowerPoint et choisissez **Edit Text**. Si l'option est disponible, l'exportation a réussi.  
2. **Formes manquantes** – Assurez‑vous que les formes Excel d'origine ne sont pas groupées avec des images ; les objets groupés peuvent être rendus comme une seule image.  
3. **Plages larges** – Si le contenu semble à l'étroit, augmentez la zone d'impression ou ajustez `FitToPages` à `(2,1)` pour répartir sur deux diapositives horizontalement.  

> **Astuce :** Lorsque vous *générez PPTX à partir d'Excel* pour un modèle d'entreprise, définissez les marges de page de la feuille de calcul pour correspondre aux paramètres de marge de la diapositive. Cela réduit le besoin de repositionnement manuel ultérieur.

## Exemple complet fonctionnel

Voici le fichier complet `Program.cs` que vous pouvez copier, coller et exécuter directement.

```csharp
using System;
using Aspose.Cells;
using Aspose.Slides;   // required for PPTX output

namespace ExcelTo


## Que devriez‑vous apprendre ensuite ?

Les tutoriels suivants couvrent des sujets étroitement liés qui s'appuient sur les techniques démontrées dans ce guide. Chaque ressource comprend des exemples de code complets avec des explications étape par étape pour vous aider à maîtriser des fonctionnalités API supplémentaires et explorer des approches d'implémentation alternatives dans vos propres projets.

- [Copier le tableau croisé dynamique et exporter Excel vers PPTX avec Aspose.Cells](/cells/english/net/converting-excel-files-to-other-formats/copy-pivot-table-and-export-excel-to-pptx-with-aspose-cells/)
- [Exporter le classeur Excel et les propriétés de la feuille de calcul vers HTML avec Aspose.Cells pour .NET](/cells/english/net/workbook-operations/export-excel-properties-to-html-aspose-cells-net/)
- [Comment exporter Excel vers HTML avec des quadrillages en utilisant Aspose.Cells pour .NET](/cells/english/net/workbook-operations/export-excel-to-html-grid-lines-aspose-cells-net/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}