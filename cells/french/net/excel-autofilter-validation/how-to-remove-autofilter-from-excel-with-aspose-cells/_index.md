---
category: general
date: 2026-12-28
description: Supprimez le filtre automatique d’Excel en utilisant C# et Aspose.Cells.
  Apprenez comment supprimer le filtre automatique, désactiver le filtre automatique
  et supprimer le filtre d’un tableau Excel en quelques étapes simples.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- remove autofilter from excel
- how to delete autofilter
- turn off autofilter
- delete excel table filter
language: fr
lastmod: 2026-12-28
og_description: Supprimez le filtre automatique d’Excel instantanément. Suivez ce
  guide pour supprimer le filtre automatique, désactiver le filtre automatique et
  nettoyer les tableaux Excel à l’aide d’Aspose.Cells.
og_image_alt: Screenshot showing Excel worksheet after remove autofilter from excel
og_title: Supprimer le filtre automatique d’Excel avec Aspose.Cells – guide rapide
  C#
schemas:
- author: Aspose
  dateModified: '2026-12-28'
  description: remove autofilter from excel using C# and Aspose.Cells. Learn how to
    delete autofilter, turn off autofilter, and delete excel table filter in a few
    simple steps.
  headline: How to remove autofilter from Excel with Aspose.Cells
  type: TechArticle
tags:
- Aspose.Cells
- C#
- Excel automation
title: Comment supprimer le filtre automatique d'Excel avec Aspose.Cells
url: /fr/net/excel-autofilter-validation/how-to-remove-autofilter-from-excel-with-aspose-cells/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Comment supprimer le filtre automatique d'Excel avec Aspose.Cells

Si vous devez **supprimer le filtre automatique d'Excel**, ce guide vous présente une solution complète, prête à l'emploi. Que vous nettoyiez un rapport, prépariez des données pour l'importation, ou que vous souhaitiez simplement un classeur bien ordonné, vous apprendrez comment supprimer le filtre automatique, désactiver le filtre automatique et supprimer le filtre de tableau Excel à l'aide de l'API Aspose.Cells.

Le tutoriel couvre tout ce dont vous avez besoin : les packages NuGet requis, une explication du code pas à pas, et des conseils pour gérer les cas particuliers tels que plusieurs tableaux sur la même feuille. À la fin, vous disposerez d’une méthode C# réutilisable qui supprime l'interface du filtre automatique tout en préservant les données du tableau sous-jacent.

## Supprimer le filtre automatique d'Excel – aperçu

Cette section résume brièvement le problème et la solution de haut niveau. Vous chargerez le classeur, localiserez le tableau cible, effacerez son filtre automatique, puis enregistrerez le fichier sur le disque. Le même modèle peut être appliqué à tout classeur contenant un filtre au niveau du tableau.

## Prérequis

Avant de commencer, assurez‑vous d’avoir :

* .NET 6.0 ou version ultérieure (le code fonctionne également avec .NET Core 3.1 et .NET Framework 4.7+)
* Visual Studio 2022 ou tout IDE C# de votre choix
* Une licence Aspose.Cells (l'évaluation gratuite fonctionne pour les tests)
* Un classeur contenant déjà un filtre automatique (le fichier d'exemple `TableWithAutoFilter.xlsx` est utilisé dans l'exemple)

## Installer Aspose.Cells

Ajoutez le package Aspose.Cells à votre projet :

```bash
dotnet add package Aspose.Cells
```

Ou utilisez l'interface du Gestionnaire de packages NuGet dans Visual Studio. Le package fournit les classes `Workbook`, `Worksheet` et `Table` nécessaires pour manipuler les fichiers Excel.

## Étape 1 : Charger le classeur qui contient le tableau avec un filtre automatique

```csharp
using Aspose.Cells;

// Provide the full path to the source workbook
string sourcePath = @"C:\Data\TableWithAutoFilter.xlsx";

Workbook workbook = new Workbook(sourcePath);
```

*Pourquoi cette étape est importante* : charger le classeur crée une représentation en mémoire du fichier Excel, vous permettant d’inspecter et de modifier son contenu sans ouvrir Excel.

## Étape 2 : Accéder à la feuille de calcul qui contient le tableau

```csharp
// Index 0 refers to the first worksheet; adjust if your table is elsewhere
Worksheet worksheet = workbook.Worksheets[0];
```

Si vous avez plusieurs feuilles de calcul, vous pouvez localiser la bonne par son nom :

```csharp
Worksheet worksheet = workbook.Worksheets["DataSheet"];
```

## Étape 3 : Récupérer le tableau (ListObject) que vous souhaitez nettoyer

```csharp
// The first ListObject on the sheet is accessed with index 0
Table table = worksheet.ListObjects[0];
```

*Astuce* : lorsqu’une feuille contient plusieurs tableaux, parcourez `worksheet.ListObjects` et choisissez celui dont le `DisplayName` correspond à votre cible.

## Étape 4 : Supprimer le filtre automatique tout en conservant le tableau intact

```csharp
// Clear any filter criteria applied to the table
if (table.AutoFilter != null)
{
    // Remove all filter columns – this effectively turns off the AutoFilter UI
    table.AutoFilter.FilterColumns.Clear();
}
```

Le code ci‑dessus **désactive le filtre automatique** pour le tableau sélectionné sans supprimer le tableau lui‑-même. Toutes les lignes restent visibles, et les formules qui font référence au tableau continuent de fonctionner.

### Comment supprimer le filtre automatique de plusieurs tableaux

```csharp
foreach (Table tbl in worksheet.ListObjects)
{
    if (tbl.AutoFilter != null)
    {
        tbl.AutoFilter.FilterColumns.Clear(); // delete autofilter for each table
    }
}
```

La boucle garantit que **comment supprimer le filtre automatique** de chaque tableau de la feuille est géré en une seule passe.

## Étape 5 : Enregistrer le classeur sans l'interface du filtre automatique

```csharp
// Choose a new file name to avoid overwriting the original
string outputPath = @"C:\Data\Output_NoAutoFilter.xlsx";
workbook.Save(outputPath);
```

Après l'enregistrement, l'ouverture de `Output_NoAutoFilter.xlsx` dans Excel montre le tableau sans aucune liste déroulante de filtre — exactement ce à quoi vous vous attendez lorsque vous **supprimez le filtre automatique d'Excel**.

## Exemple complet, exécutable

Voici le programme complet qui regroupe toutes les étapes. Copiez‑le dans une application console et exécutez‑le.

```csharp
using System;
using Aspose.Cells;

namespace RemoveAutoFilterDemo
{
    class Program
    {
        static void Main()
        {
            // Paths – adjust to your environment
            string sourcePath = @"C:\Data\TableWithAutoFilter.xlsx";
            string outputPath = @"C:\Data\Output_NoAutoFilter.xlsx";

            // 1. Load workbook
            Workbook workbook = new Workbook(sourcePath);

            // 2. Get the first worksheet
            Worksheet worksheet = workbook.Worksheets[0];

            // 3. Ensure the worksheet contains at least one table
            if (worksheet.ListObjects.Count == 0)
            {
                Console.WriteLine("No tables found on the worksheet.");
                return;
            }

            // 4. Access the first table (ListObject)
            Table table = worksheet.ListObjects[0];

            // 5. Remove the AutoFilter – this **turns off autofilter** for the table
            if (table.AutoFilter != null)
            {
                table.AutoFilter.FilterColumns.Clear();
            }

            // Optional: remove autofilter from all tables on the sheet
            // foreach (Table tbl in worksheet.ListObjects)
            // {
            //     if (tbl.AutoFilter != null) tbl.AutoFilter.FilterColumns.Clear();
            // }

            // 6. Save the modified workbook
            workbook.Save(outputPath);

            Console.WriteLine($"AutoFilter removed. Saved file: {outputPath}");
        }
    }
}
```

**Sortie attendue**  
Lorsque vous exécutez le programme, la console affiche :

```
AutoFilter removed. Saved file: C:\Data\Output_NoAutoFilter.xlsx
```

L'ouverture du fichier Excel résultant montre le tableau sans aucune flèche de filtre, confirmant que l'opération **supprimer le filtre du tableau Excel** a réussi.

## Questions fréquentes et

## Que devriez‑vous apprendre ensuite ?

Les tutoriels suivants couvrent des sujets étroitement liés qui s'appuient sur les techniques démontrées dans ce guide. Chaque ressource comprend des exemples de code complets et fonctionnels avec des explications pas à pas pour vous aider à maîtriser des fonctionnalités supplémentaires de l'API et explorer des approches d'implémentation alternatives dans vos propres projets.

- [Comment supprimer le filtre automatique des tableaux Excel avec C#](/cells/english/net/excel-autofilter-validation/how-to-remove-autofilter-from-excel-tables-using-c/)
- [Supprimer le filtre automatique d'Excel – Guide complet C#](/cells/english/net/excel-autofilter-validation/remove-autofilter-from-excel-complete-c-guide/)
- [Effacer l'interface du filtre dans Excel avec C# – Bouton Supprimer le filtre automatique](/cells/english/net/excel-autofilter-validation/clear-filter-ui-in-excel-with-c-remove-autofilter-button/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}