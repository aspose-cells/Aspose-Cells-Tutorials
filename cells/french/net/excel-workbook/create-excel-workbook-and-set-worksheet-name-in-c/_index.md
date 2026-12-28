---
category: general
date: 2026-12-28
description: Créez un classeur Excel en C# et nommez la feuille de calcul Excel tout
  en écrivant des métadonnées personnalisées. Suivez ce guide étape par étape pour
  générer un fichier XLSB.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create excel workbook
- set worksheet name
- name excel worksheet
- create worksheet with name
- write custom metadata
language: fr
lastmod: 2026-12-28
og_description: Créez un classeur Excel en C# et nommez la feuille Excel tout en écrivant
  des métadonnées personnalisées. Ce tutoriel présente une solution complète et exécutable.
og_image_alt: Create excel workbook illustration showing a saved XLSB file with custom
  metadata
og_title: Créer un classeur Excel et définir le nom de la feuille de calcul en C#
  – guide complet
schemas:
- author: Aspose
  dateModified: '2026-12-28'
  description: Create excel workbook in C# and name excel worksheet while writing
    custom metadata. Follow this step‑by‑step guide to generate an XLSB file.
  headline: Create excel workbook and set worksheet name in C#
  type: TechArticle
- description: Create excel workbook in C# and name excel worksheet while writing
    custom metadata. Follow this step‑by‑step guide to generate an XLSB file.
  name: Create excel workbook and set worksheet name in C#
  steps:
  - name: Expected result
    text: '* A file named `output.xlsb` appears in the specified directory. * Opening
      the file in Excel shows a single sheet titled **DataSheet**. * In **File → Info
      → Properties → Advanced Properties → Custom**, you’ll find the two custom properties
      (`ReportId` = 12345, `GeneratedBy` = MyApp).'
  - name: Adding multiple worksheets with specific names
    text: 'If your report needs several sheets, repeat the `Add` method:'
  - name: Handling existing files
    text: Attempting to overwrite a file that is open in Excel throws an `IOException`.
      Wrap the `Save` call in a `try/catch` block and either close the file or choose
      a new name.
  - name: Setting worksheet‑level data
    text: 'To populate cells, use the `Cells` collection of a worksheet:'
  - name: Setting workbook‑level custom properties
    text: If you need metadata that applies to the whole workbook (as shown in Step
      3), keep using `workbook.CustomDocumentProperties`. There is no separate worksheet‑level
      custom‑property collection in Aspose.Cells.
  type: HowTo
tags:
- C#
- Aspose.Cells
- Excel automation
title: Créer un classeur Excel et définir le nom de la feuille de calcul en C#
url: /fr/net/excel-workbook/create-excel-workbook-and-set-worksheet-name-in-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Créer un classeur Excel et définir le nom de la feuille de calcul en C#

Si vous devez **créer un classeur Excel** de manière programmatique, ce guide vous montre exactement comment procéder. Vous apprendrez à définir le nom de la feuille de calcul, à ajouter des métadonnées personnalisées et à enregistrer le fichier sous forme de classeur binaire XLSB — le tout en quelques étapes concises.

Travailler avec des fichiers Excel est une exigence courante pour le reporting, l'exportation de données ou la génération automatisée de documents. Ce tutoriel couvre tout ce dont vous avez besoin, de la configuration du projet au fichier final enregistré, et il utilise la bibliothèque Aspose.Cells car elle gère le format XLSB sans nécessiter Microsoft Office sur la machine hôte.

## Prérequis

* SDK .NET 6.0 ou ultérieur (le code fonctionne également avec .NET Framework 4.6+).  
* Un environnement de développement tel que Visual Studio 2022 ou VS Code.  
* Le package NuGet **Aspose.Cells for .NET** (`Install-Package Aspose.Cells`).  
* Permission d'écriture sur le répertoire de sortie que vous spécifierez.

Aucune configuration supplémentaire n'est requise ; la bibliothèque inclut tous les codecs nécessaires pour le XLSB.

## Étape 1 : Créer un classeur Excel avec Aspose.Cells

La première opération consiste à instancier un objet **Workbook**. Cet objet représente l'intégralité du fichier Excel et vous donne accès à sa collection de feuilles de calcul.

```csharp
using System;
using Aspose.Cells;

namespace ExcelDemo
{
    class Program
    {
        static void Main()
        {
            // Step 1: Create a new workbook instance
            Workbook workbook = new Workbook();

            // The workbook automatically contains one default worksheet at index 0
            Worksheet sheet = workbook.Worksheets[0];
```

Créer le classeur de cette manière garantit que le fichier est **en mémoire** et prêt pour d'autres modifications avant de l'écrire sur le disque.

## Étape 2 : Définir le nom de la feuille de calcul (set worksheet name)

Maintenant que vous avez une référence à une feuille de calcul, vous pouvez **définir le nom de la feuille**. Donner un nom significatif améliore la lisibilité lorsque les utilisateurs ouvrent le fichier plus tard.

```csharp
            // Step 2: Rename the default worksheet
            sheet.Name = "DataSheet";

            // Alternative: create a new worksheet with a specific name
            // Worksheet newSheet = workbook.Worksheets.Add("Summary");
```

La propriété `Name` est le moyen le plus direct de **nommer une feuille Excel**. Si vous devez **créer une feuille avec un nom** ultérieurement, utilisez la surcharge `Add(string)` comme indiqué dans le commentaire.

## Étape 3 : Écrire des métadonnées personnalisées (write custom metadata)

Les classeurs Excel peuvent stocker des paires clé‑valeur arbitraires appelées *propriétés de document personnalisées*. Elles sont utiles pour suivre les identifiants de rapport, les informations d'auteur ou tout autre contexte métier.

```csharp
            // Step 3: Add custom document properties to the workbook
            workbook.CustomDocumentProperties.Add("ReportId", 12345);
            workbook.CustomDocumentProperties.Add("GeneratedBy", "MyApp");
```

La collection `CustomDocumentProperties` se comporte comme un dictionnaire. Chaque entrée est persistée à l'intérieur du fichier XLSX/XLSB et peut être relue par d'autres outils ou lors d'exécutions ultérieures de votre application.

## Étape 4 : Enregistrer le classeur au format binaire XLSB

Enfin, persistez le classeur sur le disque en utilisant la méthode `Save`. L'énumération `SaveFormat.Xlsb` indique à Aspose.Cells d'écrire un fichier binaire XLSB, qui est plus compact que le XLSX standard.

```csharp
            // Step 4: Save the workbook as an XLSB file
            string outputPath = @"YOUR_DIRECTORY\output.xlsb";
            workbook.Save(outputPath, SaveFormat.Xlsb);

            Console.WriteLine($"Workbook saved successfully to {outputPath}");
        }
    }
}
```

Lorsque vous exécuterez le programme, vous verrez un message dans la console confirmant l'emplacement du fichier nouvellement créé.

### Résultat attendu

* Un fichier nommé `output.xlsb` apparaît dans le répertoire spécifié.  
* L'ouverture du fichier dans Excel affiche une seule feuille intitulée **DataSheet**.  
* Dans **Fichier → Informations → Propriétés → Propriétés avancées → Personnalisées**, vous trouverez les deux propriétés personnalisées (`ReportId` = 12345, `GeneratedBy` = MyApp).

![Create excel workbook illustration](image.png){.align-center alt="Illustration de la création d'un classeur Excel montrant un fichier XLSB enregistré avec des métadonnées personnalisées"}

## Variations courantes et cas limites

### Ajouter plusieurs feuilles de calcul avec des noms spécifiques

Si votre rapport nécessite plusieurs feuilles, répétez la méthode `Add` :

```csharp
Worksheet summary = workbook.Worksheets.Add("Summary");
Worksheet details = workbook.Worksheets.Add("Details");
```

### Gestion des fichiers existants

Tenter d'écraser un fichier ouvert dans Excel génère une `IOException`. Enveloppez l'appel `Save` dans un bloc `try/catch` et fermez le fichier ou choisissez un nouveau nom.

```csharp
try
{
    workbook.Save(outputPath, SaveFormat.Xlsb);
}
catch (IOException ex)
{
    Console.WriteLine("File is in use. Choose a different name or close the file.");
}
```

### Définir des données au niveau de la feuille de calcul

Pour remplir les cellules, utilisez la collection `Cells` d'une feuille de calcul :

```csharp
sheet.Cells["A1"].PutValue("Hello, world!");
sheet.Cells["B2"].PutValue(2024);
```

### Définir des propriétés personnalisées au niveau du classeur

Si vous avez besoin de métadonnées applicables à l'ensemble du classeur (comme montré à l'étape 3), continuez d'utiliser `workbook.CustomDocumentProperties`. Il n'existe pas de collection de propriétés personnalisées distincte au niveau de la feuille dans Aspose.Cells.

## Astuces professionnelles

* **Conseil de performance :** Lors de la création de classeurs volumineux, désactivez le calcul automatique (`workbook.Settings.CalculateFormula = false`) jusqu'après avoir rempli toutes les données.  
* **Conseil mémoire :** Pour des fichiers XLSB très volumineux, envisagez d'utiliser les API de streaming (`Workbook.CreateStream`) afin d'éviter de charger le fichier complet en mémoire.  
* **Conseil de compatibilité :** Le format XLSB est pris en charge par Excel 2007 et versions ultérieures. Si vous devez prendre en charge des versions plus anciennes, passez à `SaveFormat.Xlsx`.

## Conclusion

Vous savez maintenant comment **créer un classeur Excel**, **définir le nom de la feuille de calcul** et **écrire des métadonnées personnalisées** en utilisant Aspose.Cells en C#. La solution complète montre un modèle propre et réutilisable que vous pouvez étendre pour des rapports multi‑feuilles, des métadonnées plus riches ou des formats de sortie alternatifs tels que XLSX ou CSV.

Ensuite, vous pourriez explorer :

* **remplir les cellules avec des données** (`sheet.Cells["A1"].PutValue("Hello")`);
* **appliquer du style** (`Style style = workbook.CreateStyle(); style.Font.Color = System.Drawing.Color.Blue;`);
* **exporter en PDF** (`workbook.Save("report.pdf", SaveFormat.Pdf)`).

Ces sujets s'appuient directement sur les concepts abordés ici et vous aideront à créer des solutions Excel robustes et automatisées pour toute application .NET. Bon codage !

## Que devriez‑vous apprendre ensuite ?

Les tutoriels suivants couvrent des sujets étroitement liés qui s'appuient sur les techniques démontrées dans ce guide. Chaque ressource inclut des exemples de code complets et fonctionnels avec des explications étape par étape pour vous aider à maîtriser des fonctionnalités API supplémentaires et explorer des approches d'implémentation alternatives dans vos propres projets.

- [Créer un classeur Excel – Ajouter des propriétés personnalisées et enregistrer en XLSB](/cells/english/net/document-properties/create-excel-workbook-add-custom-properties-and-save-as-xlsb/)
- [Créer un classeur Excel et écrire des données en C# – Guide complet étape par étape](/cells/english/net/excel-workbook/create-excel-workbook-and-write-data-in-c-full-step-by-step/)
- [Créer un classeur Excel et ajouter une date à la feuille de calcul en C#](/cells/english/net/excel-workbook/create-excel-workbook-and-add-date-to-worksheet-in-c/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}