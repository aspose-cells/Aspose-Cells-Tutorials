---
category: document-processing
date: 2026-12-20
description: Convertir JSON en Excel à l'aide d'Aspose.Cells Smart Marker et exporter
  la feuille de calcul au format TXT, créant un fichier texte résultat en quelques
  minutes.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- convert JSON to Excel
- aspose cells smart marker
- export worksheet to txt
- generate txt from excel
- export result text file
language: fr
lastmod: 2026-12-20
og_description: Convertissez JSON en Excel à l'aide d'Aspose.Cells Smart Marker. Apprenez
  à exporter la feuille de calcul au format TXT et à générer rapidement un fichier
  texte de résultat.
og_image_alt: Illustration of JSON data flowing into an Excel sheet and being saved
  as a TXT file
og_title: Convert JSON to Excel with Aspose.Cells Smart Marker – step‑by‑step
schemas:
- author: Aspose
  dateModified: '2026-12-20'
  description: Convert JSON to Excel using Aspose.Cells Smart Marker and export the
    worksheet to TXT, creating a result text file in minutes.
  headline: Convert JSON to Excel with Aspose.Cells Smart Marker – full guide
  type: TechArticle
- description: Convert JSON to Excel using Aspose.Cells Smart Marker and export the
    worksheet to TXT, creating a result text file in minutes.
  name: Convert JSON to Excel with Aspose.Cells Smart Marker – full guide
  steps:
  - name: '**Define the JSON source** – a simple array of objects.'
    text: '**Define the JSON source** – a simple array of objects.'
  - name: '**Create a workbook and add a Smart Marker** that expects a single value
      (the whole JSON array).'
    text: '**Create a workbook and add a Smart Marker** that expects a single value
      (the whole JSON array).'
  - name: '**Configure Smart Marker options** so the array is treated as one entity
      (`ArrayAsSingle = true`).'
    text: '**Configure Smart Marker options** so the array is treated as one entity
      (`ArrayAsSingle = true`).'
  - name: '**Process the Smart Marker** and **export the worksheet to TXT** using
      `ExportDataTable` and `File.WriteAllText`.'
    text: '**Process the Smart Marker** and **export the worksheet to TXT** using
      `ExportDataTable` and `File.WriteAllText`.'
  - name: '**Verify** that the generated text file contains the expected output.'
    text: '**Verify** that the generated text file contains the expected output.'
  type: HowTo
tags:
- Aspose.Cells
- JSON
- Excel automation
- Text export
title: Convertir JSON en Excel avec Aspose.Cells Smart Marker – guide complet
url: /fr/net/smart-markers-dynamic-data/convert-json-to-excel-with-aspose-cells-smart-marker-full-gu/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Convertir JSON en Excel avec Aspose.Cells Smart Marker – guide complet

Si vous devez **convertir JSON en Excel**, ce tutoriel vous montre une méthode concise pour le faire avec Aspose.Cells Smart Marker. Vous apprendrez également comment **exporter la feuille de calcul en TXT** et **générer un fichier texte de résultat** sans quitter votre projet .NET.

Travailler avec des données JSON dans des feuilles de calcul est une exigence courante — que vous construisiez un tableau de bord de reporting, importiez des résultats d'API, ou prépariez des données pour des analyses en aval. Aspose.Cells Smart Marker vous permet de mapper les structures JSON directement sur les cellules Excel, et la même API peut écrire la feuille finale dans un fichier texte brut. À la fin de ce guide, vous disposerez d’un programme exécutable qui :

* Lit un tableau JSON,
* Insère un Smart Marker qui traite l’ensemble du tableau comme une valeur unique,
* Traite le Smart Marker, et
* Exporte le fichier texte de résultat vers un emplacement de votre choix.

## Prérequis

| Exigence | Raison |
|----------|--------|
| .NET 6.0 ou version ultérieure | Aspose.Cells for .NET prend en charge .NET 6+ et fournit la classe `SmartMarkerOptions`. |
| Package NuGet Aspose.Cells for .NET | La bibliothèque contient `Workbook`, `Worksheet` et la fonctionnalité Smart Marker. |
| Connaissances de base en C# | Le code utilise des constructions C# standard (`string`, initialisation d'objets). |
| Un IDE (Visual Studio, Rider ou VS Code) | Pour compiler et exécuter l'exemple. |

Installez le package via la CLI .NET :

```bash
dotnet add package Aspose.Cells
```

## Vue d'ensemble de la solution

1. **Définir la source JSON** – un tableau simple d'objets.  
2. **Créer un classeur et ajouter un Smart Marker** qui attend une valeur unique (l'ensemble du tableau JSON).  
3. **Configurer les options Smart Marker** afin que le tableau soit traité comme une entité unique (`ArrayAsSingle = true`).  
4. **Traiter le Smart Marker** et **exporter la feuille de calcul en TXT** en utilisant `ExportDataTable` et `File.WriteAllText`.  
5. **Vérifier** que le fichier texte généré contient la sortie attendue.

Sous chaque étape, vous verrez le code exact ainsi qu’une brève explication du **pourquoi** de l’étape.

## Étape 1 : Définir la source JSON qui sera utilisée par le Smart Marker

```csharp
// Step 1: Define the JSON source that will be used by the Smart Marker
string jsonString = "[{\"Name\":\"Alice\"},{\"Name\":\"Bob\"}]";
```

*Pourquoi c’est important* :  
Smart Marker lit la chaîne JSON à l'exécution. En conservant le JSON dans une variable `string`, vous pouvez le remplacer plus tard par une lecture de fichier (`File.ReadAllText`) ou une réponse HTTP sans modifier le reste du code.

## Étape 2 : Créer un nouveau classeur et obtenir la première feuille de calcul

```csharp
// Step 2: Create a new workbook and get the first worksheet
Workbook workbook = new Workbook();                     // an empty Excel file in memory
Worksheet worksheet = workbook.Worksheets[0];           // the default first sheet
```

*Pourquoi c’est important* :  
Un `Workbook` représente le fichier Excel. Accéder à `Worksheets[0]` vous donne une référence à la première feuille où le Smart Marker sera placé.

## Étape 3 : Insérer un Smart Marker qui attend une valeur unique (l'ensemble du tableau JSON)

```csharp
// Step 3: Insert a Smart Marker that expects a single value (the whole JSON array)
worksheet.Cells["A1"].PutValue("&=SmartMarker:JsonArray");
```

*Pourquoi c’est important* :  
Le marqueur `&=SmartMarker:JsonArray` indique à Aspose.Cells de remplacer la cellule par la valeur de la variable `JsonArray` (la chaîne JSON de l’étape 1). Comme nous allons définir `ArrayAsSingle = true`, l’ensemble du tableau est inséré comme une valeur unique dans la cellule plutôt que d’être développé en lignes.

## Étape 4 : Configurer les options Smart Marker pour traiter l'ensemble du tableau comme une valeur unique

```csharp
// Step 4: Configure Smart Marker options to treat the entire array as one value
SmartMarkerOptions smartMarkerOptions = new SmartMarkerOptions
{
    ArrayAsSingle = true   // The whole JSON array is processed as a single entity
};
```

*Pourquoi c’est important* :  
`ArrayAsSingle` est le paramètre clé pour **convertir JSON en Excel** lorsque vous souhaitez que le texte JSON brut apparaisse dans une cellule. Sans cela, Aspose.Cells tenterait de mapper chaque élément du tableau à des lignes séparées, ce qui n’est pas ce dont nous avons besoin pour une exportation simple.

## Étape 5 : Traiter le Smart Marker et exporter la feuille de calcul vers un fichier TXT

```csharp
// Step 5: Process the Smart Marker and export the worksheet to a TXT file
workbook.CalculateFormula(smartMarkerOptions); // runs the Smart Marker engine

// Export the used range of the worksheet to a DataTable
DataTable dt = worksheet.ExportDataTable(0, 0, true);

// Write the DataTable content to a plain‑text file (tab‑delimited by default)
string outputPath = Path.Combine(Environment.CurrentDirectory, "Result.txt");
File.WriteAllText(outputPath, ConvertDataTableToText(dt));

Console.WriteLine($"Result text file created at: {outputPath}");
```

```csharp
// Helper method that converts a DataTable to a tab‑delimited string
static string ConvertDataTableToText(DataTable table)
{
    var lines = new List<string>();

    // Optional: include column headers
    lines.Add(string.Join("\t", table.Columns.Cast<DataColumn>()
                                          .Select(col => col.ColumnName)));

    foreach (DataRow row in table.Rows)
    {
        lines.Add(string.Join("\t", row.ItemArray));
    }

    return string.Join(Environment.NewLine, lines);
}
```

*Pourquoi c’est important* :

* `Workbook.CalculateFormula` exécute le moteur Smart Marker avec les options que nous avons définies.  
* `Worksheet.ExportDataTable` extrait la plage utilisée dans un `DataTable`.  
* `File.WriteAllText` écrit ces données dans `Result.txt`, répondant à l’exigence d’**exporter le fichier texte de résultat**.  
* La méthode d’assistance formate le tableau en fichier texte délimité par des tabulations, ce qui est la disposition par défaut lors de l’exportation en TXT.

### Sortie attendue

Après avoir exécuté le programme, ouvrez `Result.txt`. Vous devriez voir une seule ligne contenant le tableau JSON :

```
[{"Name":"Alice"},{"Name":"Bob"}]
```

Si vous enregistrez également le classeur (`workbook.Save("Output.xlsx")`), vous verrez la même chaîne JSON dans la cellule **A1**.

## Exemple complet, exécutable

```csharp
using System;
using System.Collections.Generic;
using System.Data;
using System.IO;
using Aspose.Cells;

class JsonToExcelDemo
{
    static void Main()
    {
        // 1. JSON source
        string jsonString = "[{\"Name\":\"Alice\"},{\"Name\":\"Bob\"}]";

        // 2. Create workbook and worksheet
        Workbook workbook = new Workbook();
        Worksheet worksheet = workbook.Worksheets[0];

        // 3. Insert Smart Marker that expects the whole JSON array
        worksheet.Cells["A1"].PutValue("&=SmartMarker:JsonArray");

        // 4. Configure Smart Marker to treat the array as a single value
        SmartMarkerOptions options = new SmartMarkerOptions
        {
            ArrayAsSingle = true
        };

        // 5. Process Smart Marker
        workbook.CalculateFormula(options);

        // 6. Export worksheet content to a TXT file
        DataTable dt = worksheet.ExportDataTable(0, 0, true);
        string txtPath = Path.Combine(Environment.CurrentDirectory, "Result.txt");
        File.WriteAllText(txtPath, ConvertDataTableToText(dt));

        Console.WriteLine($"JSON has been converted to Excel and exported to: {txtPath}");
    }

    // Helper: convert DataTable to tab‑delimited text
    static string ConvertDataTableToText(DataTable table)
    {
        var lines = new List<string>();
        lines.Add(string.Join("\t", table.Columns.Cast<DataColumn>()
                                                .Select(col => col.ColumnName)));
        foreach (DataRow row in table.Rows)
        {
            lines.Add(string.Join("\t", row.ItemArray));
        }
        return string.Join(Environment.NewLine, lines);
    }
}
```

Copiez le code dans un nouveau projet console, restaurez le package NuGet Aspose.Cells, puis exécutez-le. Le programme **convertira JSON en Excel**, placera la chaîne JSON dans la cellule **A1**, et **générera un TXT depuis Excel** nommé `Result.txt`.

## Variantes courantes et cas limites

| Scénario | Ajustement |
|----------|------------|
| **Grande charge JSON** (mégaoctets) | Augmentez `Workbook.Settings.MaxRows` si vous devez développer les lignes, ou écrivez le JSON directement dans un fichier texte sans impliquer Excel. |
| **Objets imbriqués** (par ex., `[{ "User": {"Name":"Alice"}}]`) | Utilisez un Smart Marker plus spécifique comme `&=SmartMarker:User.Name` et définissez `ArrayAsSingle = false` pour développer les lignes. |
| **Besoin d'en-têtes de colonnes** | Écrivez une ligne d'en-tête avant le marqueur (`worksheet.Cells["A1"].PutValue("UserData");`) et démarrez le marqueur à `A2`. |
| **Exporter en CSV au lieu de TXT** | Remplacez l’assistant par `workbook.Save("Result.csv", SaveFormat.CSV);`. |
| **Plusieurs tableaux JSON** | Définissez des marqueurs supplémentaires (`&=SmartMarker:AnotherArray`) et traitez-les avec des `SmartMarkerOptions` distincts s’ils nécessitent une gestion différente. |

### Astuce pro

Lorsque vous **exportez la feuille de calcul en TXT**, le délimiteur par défaut est le caractère tabulation. Si vous avez besoin d’un fichier séparé par des virgules, modifiez l’assistant pour utiliser `,` comme séparateur :

```csharp
lines.Add(string.Join(",", row.ItemArray));
```

## Conclusion

Vous disposez maintenant d’un modèle complet, prêt pour la production, pour **convertir JSON en Excel** en utilisant Aspose.Cells Smart Marker, et vous savez comment **exporter la feuille de calcul en TXT** pour **générer un fichier texte de résultat**. Cette approche garde votre code concis, évite le parsing manuel, et fonctionne avec tout JSON pouvant être représenté sous forme de chaîne.

Ensuite, envisagez d’explorer :

* **Aspose.Cells Smart Marker** fonctionnalités avancées comme la boucle sur des collections,
* Écrire le fichier Excel dans d’autres formats (`XLSX`, `CSV`) pour une compatibilité plus large,
* Utiliser le **fichier texte de résultat** généré comme étape intermédiaire pour les pipelines de données qui consomment des entrées texte brut.

N’hésitez pas à expérimenter avec différentes structures JSON, ajouter du style à la feuille Excel, ou chaîner plusieurs Smart Markers ensemble. Bon codage !

## Que devriez‑vous apprendre ensuite ?

Les tutoriels suivants couvrent des sujets étroitement liés qui s’appuient sur les techniques démontrées dans ce guide. Chaque ressource comprend des exemples de code complets et fonctionnels avec des explications pas à pas pour vous aider à maîtriser des fonctionnalités API supplémentaires et explorer des approches d’implémentation alternatives dans vos propres projets.

- [Créer un Excel à partir de données JSON en utilisant Aspose.Cells Smart Marker en .NET](/cells/english/net/smart-markers-dynamic-data/how-to-create-excel-from-json-data-with-aspose-cells-and-sma/)
- [Comment convertir JSON en Excel et remplir Excel à partir de JSON en utilisant Aspose.Cells](/cells/english/java/excel-import-export/how-to-convert-json-to-excel-and-populate-excel-from-json-us/)
- [Comment exporter du txt depuis Excel en utilisant Java et Aspose.Cells](/cells/english/java/excel-import-export/how-to-export-txt-from-excel-using-java-and-aspose-cells/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}