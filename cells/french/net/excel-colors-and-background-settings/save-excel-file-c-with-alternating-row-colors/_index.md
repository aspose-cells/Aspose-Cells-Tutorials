---
category: general
date: 2026-12-20
description: Enregistrez un fichier Excel en C# et appliquez des couleurs alternées
  aux lignes en important un DataTable et en stylisant les lignes en quelques étapes
  seulement.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- save excel file c#
- apply alternating row colors
- import datatable to excel
- generate excel with alternating colors
- how to set row background color
language: fr
lastmod: 2026-12-20
og_description: Enregistrez un fichier Excel en C# et ajoutez instantanément des couleurs
  alternées aux lignes. Apprenez à importer un DataTable, à styliser les lignes et
  à générer un classeur stylisé.
og_image_alt: C# console app saving an Excel workbook with alternating row colors
og_title: Save excel file c# – quick guide to alternating row colors
schemas:
- author: Aspose
  dateModified: '2026-12-20'
  description: Save excel file c# and apply alternating row colors by importing a
    DataTable and styling rows in just a few steps.
  headline: Save excel file c# with alternating row colors
  type: TechArticle
tags:
- C#
- Excel automation
- Aspose.Cells
title: Save excel file c# with alternating row colors
url: /fr/net/excel-colors-and-background-settings/save-excel-file-c-with-alternating-row-colors/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Enregistrer un fichier Excel c# avec des couleurs de lignes alternées

Si vous devez **save excel file c#** et rendre les lignes plus faciles à lire, ce guide vous montre comment importer un `DataTable`, appliquer des couleurs d'arrière‑plan alternées, et écrire le classeur sur le disque. Vous verrez un exemple complet et exécutable qui utilise uniquement Aspose.Cells et les API .NET de base.

Exporter des données tabulaires vers Excel est une tâche fréquente pour les rapports, l'analyse et les fonctionnalités de téléchargement par l'utilisateur. À la fin de ce tutoriel, vous serez capable d'**import datatable to excel**, **apply alternating row colors**, et **save excel file c#** avec un seul appel de méthode.

## Prérequis

* .NET 6.0 ou version ultérieure installé.  
* Une licence Aspose.Cells pour .NET (l'essai gratuit fonctionne pour le développement).  
* Connaissances de base du `DataTable`.  
* Visual Studio 2022 ou tout IDE compatible C#.

## Étape 1 : Configurer le projet et ajouter Aspose.Cells

Créez un projet console et ajoutez le package NuGet Aspose.Cells :

```bash
dotnet new console -n ExcelStyler
cd ExcelStyler
dotnet add package Aspose.Cells
```

Le package fournit `Workbook`, `Style` et les types associés nécessaires pour **save excel file c#** avec un formatage personnalisé.

## Étape 2 : Préparer un DataTable d'exemple

Pour la démonstration, nous construisons un petit `DataTable`. Remplacez-le par votre propre source de données si nécessaire.

```csharp
using System;
using System.Data;

DataTable GetSampleData()
{
    var table = new DataTable("Report");
    table.Columns.Add("Id", typeof(int));
    table.Columns.Add("Name", typeof(string));
    table.Columns.Add("Score", typeof(double));

    table.Rows.Add(1, "Alice", 85.5);
    table.Rows.Add(2, "Bob", 92.0);
    table.Rows.Add(3, "Charlie", 78.3);
    table.Rows.Add(4, "Diana", 88.8);
    table.Rows.Add(5, "Ethan", 91.2);

    return table;
}
```

## Étape 3 : Créer le classeur et définir les styles de lignes

L'essentiel de **how to set row background color** consiste à créer un `Style[]` qui alterne entre deux teintes. Aspose.Cells vous permet de créer un nouvel objet `Style` pour chaque ligne et de personnaliser son remplissage.

```csharp
using Aspose.Cells;
using System.Drawing;

// Create a new workbook
var workbook = new Workbook();

// Retrieve the source data
DataTable dataTable = GetSampleData();

// Build a style array – one style per data row
Style[] rowStyles = new Style[dataTable.Rows.Count];
for (int i = 0; i < rowStyles.Length; i++)
{
    // Create a new style instance
    rowStyles[i] = workbook.CreateStyle();

    // Alternate between LightYellow and LightCyan
    rowStyles[i].ForegroundColor = (i % 2 == 0) ? Color.LightYellow : Color.LightCyan;
    rowStyles[i].Pattern = BackgroundType.Solid;
}
```

**Pourquoi cela fonctionne**

* `CreateStyle()` renvoie un style isolé qui n'affectera pas les autres cellules.  
* Définir `ForegroundColor` avec `Pattern = BackgroundType.Solid` remplit l'arrière‑plan de la cellule.  
* L'opération modulo (`i % 2`) crée l'effet d'alternance requis pour **apply alternating row colors**.

## Étape 4 : Importer le DataTable avec le tableau de styles

Importez maintenant les données dans la première feuille tout en attachant le tableau de styles pré‑construit. La surcharge `ImportDataTable` qui accepte `Style[]` applique chaque style à la ligne correspondante.

```csharp
// Import the DataTable into the first worksheet, applying the style array
Worksheet sheet = workbook.Worksheets[0];
sheet.Cells.ImportDataTable(dataTable, true, "A1", rowStyles);
```

Points clés :

* `true` indique à Aspose.Cells d'écrire les en‑têtes de colonne.  
* `"A1"` marque la cellule en haut à gauche où les données commencent.  
* Fournir `rowStyles` garantit que chaque ligne importée reçoit la couleur d'arrière‑plan correcte.

## Étape 5 : Enregistrer le classeur stylisé sur le disque

Enfin, persistez le classeur. Cette étape réalise l'objectif **save excel file c#**.

```csharp
using System.IO;

// Define the output path – adjust as needed
string outputPath = Path.Combine(
    Environment.GetFolderPath(Environment.SpecialFolder.Desktop),
    "StyledReport.xlsx");

// Save the workbook
workbook.Save(outputPath);

Console.WriteLine($"Workbook saved to: {outputPath}");
```

Lorsque vous ouvrez `StyledReport.xlsx`, vous verrez la ligne d'en‑tête avec le style par défaut et chaque ligne de données colorée alternativement en LightYellow et LightCyan.

## Exemple complet fonctionnel

Copiez, collez et exécutez le programme autonome suivant :



## Que devriez‑vous apprendre ensuite ?

Les tutoriels suivants couvrent des sujets étroitement liés qui s'appuient sur les techniques démontrées dans ce guide. Chaque ressource comprend des exemples de code complets et fonctionnels avec des explications étape par étape pour vous aider à maîtriser des fonctionnalités API supplémentaires et explorer des approches d'implémentation alternatives dans vos propres projets.

- [Appliquer des couleurs de lignes alternées dans Excel avec C# – Guide complet](/cells/english/net/excel-colors-and-background-settings/apply-alternating-row-colors-in-excel-with-c-complete-guide/)
- [Ajouter une couleur d'arrière‑plan Excel – Styles de lignes alternées en C#](/cells/english/net/excel-colors-and-background-settings/add-background-color-excel-alternating-row-styles-in-c/)
- [Comment ajouter des couleurs de colonnes alternées dans Excel avec C#](/cells/english/net/excel-colors-and-background-settings/how-to-add-alternating-column-colors-in-excel-using-c/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}