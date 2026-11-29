---
category: general
date: 2026-11-28
description: Intégrez des polices dans les SVG avec Aspose.Cells pour .NET et apprenez
  à exporter Excel vers PowerPoint, enregistrer le classeur au format SVG et remplir
  Excel à partir de JSON en C#.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- embed fonts in svg
- export excel to powerpoint
- save workbook as svg
- populate excel from json
language: fr
lastmod: 2026-11-28
og_description: Intégrez des polices dans SVG avec Aspose.Cells pour .NET, puis exportez
  Excel vers PowerPoint, enregistrez le classeur au format SVG et remplissez Excel
  à partir de JSON en utilisant C#.
og_image_alt: Screenshot showing an SVG file with embedded fonts generated from a
  C# workbook
og_title: Intégrer des polices dans SVG et exporter Excel vers PowerPoint – guide
  C#
schemas:
- author: Aspose
  dateModified: '2026-11-28'
  description: Embed fonts in SVG using Aspose.Cells for .NET and learn how to export
    Excel to PowerPoint, save workbook as SVG, and populate Excel from JSON in C#.
  headline: Embed fonts in SVG and export Excel to PowerPoint with C#
  type: TechArticle
- description: Embed fonts in SVG using Aspose.Cells for .NET and learn how to export
    Excel to PowerPoint, save workbook as SVG, and populate Excel from JSON in C#.
  name: Embed fonts in SVG and export Excel to PowerPoint with C#
  steps:
  - name: Step‑by‑step implementation
    text: '```csharp using Aspose.Cells; using Aspose.Cells.Rendering;'
  - name: Code example
    text: '```csharp using Aspose.Cells;'
  - name: Step‑by‑step implementation
    text: '```csharp using Aspose.Cells; using Aspose.Cells.Export;'
  - name: Full walkthrough
    text: '```csharp using Aspose.Cells; using Aspose.Cells.SmartMarkers;'
  type: HowTo
tags:
- Aspose.Cells
- C#
- Excel automation
title: Intégrer les polices dans SVG et exporter Excel vers PowerPoint avec C#
url: /fr/net/converting-excel-files-to-other-formats/embed-fonts-in-svg-and-export-excel-to-powerpoint-with-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Intégrer des polices dans SVG et exporter Excel vers PowerPoint avec C#

Si vous devez **intégrer des polices dans SVG** lors de la manipulation de fichiers Excel en C#, ce guide vous présente une solution complète, de bout en bout. Vous apprendrez également à **exporter Excel vers PowerPoint**, **enregistrer le classeur au format SVG**, et **remplir Excel à partir de JSON** en utilisant Aspose.Cells pour .NET.

Ces scénarios sont courants lors de la création de tableaux de bord de reporting, de la génération de graphiques imprimables ou de l'automatisation de présentations basées sur les données. À la fin du tutoriel, vous disposerez de quatre exemples de code exécutables que vous pourrez intégrer dans n'importe quel projet .NET.

## Prérequis

- .NET 6.0 ou supérieur (le code fonctionne également avec .NET Framework 4.7+)
- Package NuGet Aspose.Cells pour .NET (`Install-Package Aspose.Cells`)
- Familiarité de base avec la syntaxe C# et JSON
- Un IDE tel que Visual Studio 2022 (tout éditeur supportant les fichiers .cs fonctionne)

---

![Exemple d'intégration de polices dans SVG](/images/embed-fonts-svg.png){: .align-center }

*L'image ci‑dessus illustre un fichier SVG contenant des données de police intégrées, garantissant que le texte s'affiche correctement sur n'importe quel appareil.*

## 1. Intégrer des polices dans SVG avec Aspose.Cells

L'intégration des polices garantit que le SVG que vous générez apparaît identique sur chaque navigateur, même si la machine cible ne possède pas la police d'origine. Aspose.Cells fournit deux propriétés sur `SvgSaveOptions` pour y parvenir :

- `EmbedFonts` – inclut les fichiers de police à l'intérieur du SVG.
- `FontVariationSelectors` – ajoute la prise en charge des sélecteurs de variation Unicode (utile pour les scripts complexes).

### Implémentation étape par étape

```csharp
using Aspose.Cells;
using Aspose.Cells.Rendering;

// 1️⃣ Create a workbook (or load an existing one)
Workbook workbook = new Workbook();               // starts with a blank workbook
Worksheet sheet = workbook.Worksheets[0];
sheet.Cells["A1"].PutValue("Hello, world!");

// 2️⃣ Configure SVG save options to embed fonts
SvgSaveOptions svgOptions = new SvgSaveOptions
{
    EmbedFonts = true,                     // embed the font data
    FontVariationSelectors = true         // enable variation selector support (v25.9)
};

// 3️⃣ Save the workbook as an SVG file
string svgPath = @"C:\Temp\EmbeddedFont.svg";
workbook.Save(svgPath, svgOptions);
```

**Pourquoi cela fonctionne :**  
`EmbedFonts` copie les fichiers de police référencés par le classeur dans la section `<defs>` du SVG. Lorsqu'un navigateur charge le fichier, il lit les définitions `<font-face>` intégrées et rend le texte exactement comme il apparaît dans Excel. `FontVariationSelectors` garantit que les caractères nécessitant des sélecteurs de variation Unicode (par ex., les emoji ou certains scripts asiatiques) sont conservés.

**Écueils courants**

- Le classeur source doit utiliser une police installée sur la machine exécutant le code ; sinon Aspose ne peut pas l'intégrer.
- Les gros fichiers de police augmentent la taille du SVG. N'utilisez que les polices dont vous avez réellement besoin.

---

## 2. Enregistrer le classeur au format SVG (sans intégration de police)

Parfois, vous avez seulement besoin d'un SVG léger et êtes prêt à vous appuyer sur les polices installées chez le visualiseur. La même classe `SvgSaveOptions` vous permet de désactiver l'intégration.

### Exemple de code

```csharp
using Aspose.Cells;

Workbook wb = new Workbook(@"C:\Data\Sample.xlsx");

// Disable font embedding for a smaller file
SvgSaveOptions opts = new SvgSaveOptions
{
    EmbedFonts = false,
    FontVariationSelectors = false
};

wb.Save(@"C:\Output\Sample.svg", opts);
```

**Résultat :** Le `Sample.svg` généré contient des éléments de texte simples qui font référence aux noms de famille de police d'origine. Si le visualiseur ne possède pas ces polices, le texte reviendra à la police par défaut du système.

---

## 3. Exporter Excel vers PowerPoint tout en conservant les objets OLE éditables

Les présentations PowerPoint nécessitent souvent d'intégrer des graphiques, tableaux ou autres objets OLE qui restent éditables après l'exportation. `PresentationExportOptions` d'Aspose.Cells offre un interrupteur unique pour préserver le contenu OLE.

### Implémentation étape par étape

```csharp
using Aspose.Cells;
using Aspose.Cells.Export;

// Load a workbook that contains an OLE object (e.g., an embedded Word document)
Workbook wb = new Workbook(@"C:\Data\OleObject.xlsx");

// Configure export options to retain OLE objects
PresentationExportOptions pptOptions = new PresentationExportOptions
{
    ExportOleObjects = true   // keep OLE objects editable in the PPTX
};

// Save as PowerPoint presentation
wb.Save(@"C:\Output\ExcelToPpt.pptx", SaveFormat.Pptx, pptOptions);
```

**Explication :**  
Lorsque `ExportOleObjects` est `true`, chaque objet OLE de la feuille de calcul est converti en une forme native PowerPoint qui préserve le fichier intégré d'origine. Les utilisateurs peuvent double‑cliquer sur la forme dans PowerPoint pour ouvrir le contenu OLE dans son application source (Word, Excel, etc.) et le modifier directement.

**Conseils**

- Vérifiez que le visualiseur PowerPoint cible prend en charge l'édition OLE (PowerPoint de bureau le fait ; certains visualiseurs en ligne ne le supportent pas).
- Les gros objets OLE augmentent la taille du PPTX ; envisagez de compresser les images avant de les intégrer.

---

## 4. Remplir Excel à partir de JSON avec Smart Marker (maître‑détail)

Smart Marker vous permet de fusionner des données JSON, XML ou DataTable dans un modèle Excel sans écrire de code de boucle. L'option `RepeatWorksheet` crée une nouvelle feuille de calcul pour chaque enregistrement maître, ce qui est idéal pour les rapports maître‑détail tels que les commandes avec lignes d'articles.

### Guide complet

```csharp
using Aspose.Cells;
using Aspose.Cells.SmartMarkers;

// 1️⃣ Sample JSON representing master records with detail lines
string json = @"
[
  {
    ""OrderId"": 1,
    ""Customer"": ""Acme Corp"",
    ""Lines"": [
      { ""Item"": ""Widget A"", ""Qty"": 2, ""Price"": 9.99 },
      { ""Item"": ""Widget B"", ""Qty"": 1, ""Price"": 19.99 }
    ]
  },
  {
    ""OrderId"": 2,
    ""Customer"": ""Beta Ltd"",
    ""Lines"": [
      { ""Item"": ""Gadget C"", ""Qty"": 5, ""Price"": 4.99 }
    ]
  }
]";

// 2️⃣ Load the Excel template that contains Smart Marker tags
// Example tags in TemplateSheet.xlsx:
//   ${OrderId}   ${Customer}
//   ${Lines.Item}   ${Lines.Qty}   ${Lines.Price}
SmartMarkerProcessor sm = new SmartMarkerProcessor(new Workbook(@"C:\Templates\TemplateSheet.xlsx"));

// Enable worksheet repetition for each master record
sm.Options.RepeatWorksheet = true;

// 3️⃣ Process the JSON and generate the result workbook
sm.Process(json);

// 4️⃣ Save the populated workbook
sm.Workbook.Save(@"C:\Output\MasterDetailResult.xlsx");
```

**Comment cela fonctionne :**  
Smart Marker analyse le modèle à la recherche d'espaces réservés entourés de `${}`. Lorsque `RepeatWorksheet` est `true`, le processeur clone la feuille de modèle pour chaque objet JSON de niveau supérieur (chaque commande). Dans chaque feuille clonée, le tableau `Lines` est développé en une table, créant une mise en page maître‑détail classique.

**Cas limites à considérer**

- Si la structure JSON contient des valeurs null, Smart Marker écrit des cellules vides ; vous pouvez personnaliser ce comportement avec `sm.Options.NullValue`.
- De gros volumes JSON peuvent entraîner une forte utilisation de la mémoire ; envisagez de diffuser les données ou de les traiter par lots.

---

## 5. Assembler le tout – un projet d'exemple complet

Voici une application console minimale qui démontre les quatre scénarios dans un seul exécutable. Vous pouvez l'exécuter après avoir ajusté les chemins de fichiers.



## Que devriez‑vous apprendre ensuite ?

Les tutoriels suivants couvrent des sujets étroitement liés qui s'appuient sur les techniques démontrées dans ce guide. Chaque ressource comprend des exemples de code complets avec des explications étape par étape pour vous aider à maîtriser des fonctionnalités API supplémentaires et explorer des approches d'implémentation alternatives dans vos propres projets.

- [Comment intégrer des polices dans SVG lors de la conversion de fichiers Excel en SVG et PowerPoint](/cells/english/net/converting-excel-files-to-other-formats/how-to-embed-fonts-in-svg-when-converting-excel-files-to-svg/)
- [Enregistrer le classeur Excel au format PDF avec des polices personnalisées en utilisant Aspose.Cells pour .NET](/cells/english/net/workbook-operations/save-excel-workbook-pdf-custom-fonts-aspose-cells-net/)
- [Intégrer des polices dans HTML – Exporter le classeur Excel vers HTML avec Aspose.Cells](/cells/english/net/exporting-excel-to-html-with-advanced-options/embed-fonts-in-html-export-excel-workbook-to-html-with-aspos/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}