---
category: general
date: 2026-12-20
description: Αποθήκευση αρχείου Excel σε C# και εφαρμογή εναλλασσόμενων χρωμάτων γραμμών
  με εισαγωγή DataTable και στυλιζάρισμα των γραμμών σε λίγα μόνο βήματα.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- save excel file c#
- apply alternating row colors
- import datatable to excel
- generate excel with alternating colors
- how to set row background color
language: el
lastmod: 2026-12-20
og_description: Save excel file c# and instantly add alternating row colors. Learn
  to import a DataTable, style rows, and generate a styled workbook.
og_image_alt: C# console app saving an Excel workbook with alternating row colors
og_title: Αποθήκευση αρχείου Excel C# – γρήγορος οδηγός για εναλλασσόμενα χρώματα
  γραμμών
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
title: Αποθήκευση αρχείου Excel C# με εναλλασσόμενα χρώματα γραμμών
url: /el/net/excel-colors-and-background-settings/save-excel-file-c-with-alternating-row-colors/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Αποθήκευση αρχείου excel c# με εναλλασσόμενα χρώματα γραμμών

Αν χρειάζεστε να **αποθηκεύσετε αρχείο excel c#** και να κάνετε τις γραμμές πιο ευανάγνωστες, αυτός ο οδηγός σας δείχνει πώς να εισάγετε ένα `DataTable`, να εφαρμόσετε εναλλασσόμενα χρώματα φόντου και να γράψετε το βιβλίο εργασίας στο δίσκο. Θα δείτε ένα πλήρες, εκτελέσιμο παράδειγμα που χρησιμοποιεί μόνο το Aspose.Cells και τις βασικές .NET APIs.

Η εξαγωγή πινάκων δεδομένων σε Excel είναι μια συχνή εργασία για αναφορές, αναλύσεις και δυνατότητες λήψης από χρήστες. Στο τέλος αυτού του σεμιναρίου θα μπορείτε να **εισάγετε datatable σε excel**, **εφαρμόσετε εναλλασσόμενα χρώματα γραμμών**, και **αποθηκεύσετε αρχείο excel c#** με μία μόνο κλήση μεθόδου.

## Απαιτήσεις

Βεβαιωθείτε ότι έχετε:

* .NET 6.0 ή νεότερη έκδοση εγκατεστημένη.
* Άδεια Aspose.Cells for .NET (η δωρεάν δοκιμή λειτουργεί για ανάπτυξη).
* Βασική γνώση του `DataTable`.
* Visual Studio 2022 ή οποιοδήποτε IDE συμβατό με C#.

## Βήμα 1: Ρύθμιση του έργου και προσθήκη του Aspose.Cells

Δημιουργήστε ένα κονσολικό έργο και προσθέστε το πακέτο NuGet Aspose.Cells:

```bash
dotnet new console -n ExcelStyler
cd ExcelStyler
dotnet add package Aspose.Cells
```

Το πακέτο παρέχει `Workbook`, `Style` και σχετικούς τύπους που απαιτούνται για **αποθήκευση αρχείου excel c#** με προσαρμοσμένη μορφοποίηση.

## Βήμα 2: Προετοιμασία ενός δείγματος DataTable

Για επίδειξη δημιουργούμε ένα μικρό `DataTable`. Αντικαταστήστε το με τη δική σας πηγή δεδομένων όταν χρειάζεται.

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

## Βήμα 3: Δημιουργία του βιβλίου εργασίας και ορισμός στυλ γραμμών

Ο πυρήνας του **πώς να ορίσετε χρώμα φόντου γραμμής** είναι η δημιουργία ενός `Style[]` που εναλλάσσεται μεταξύ δύο αποχρώσεων. Το Aspose.Cells σας επιτρέπει να δημιουργήσετε ένα νέο αντικείμενο `Style` για κάθε γραμμή και να προσαρμόσετε τη γέμιση.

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

**Γιατί αυτό λειτουργεί**

* `CreateStyle()` επιστρέφει ένα απομονωμένο στυλ που δεν θα επηρεάσει άλλα κελιά.  
* Ο καθορισμός του `ForegroundColor` μαζί με `Pattern = BackgroundType.Solid` γεμίζει το φόντο του κελιού.  
* Η λειτουργία modulo (`i % 2`) δημιουργεί το εναλλασσόμενο αποτέλεσμα που απαιτείται για **εφαρμογή εναλλασσόμενων χρωμάτων γραμμών**.

## Βήμα 4: Εισαγωγή του DataTable με τον πίνακα στυλ

Τώρα εισάγετε τα δεδομένα στο πρώτο φύλλο εργασίας ενώ συνδέετε τον προ‑δημιουργημένο πίνακα στυλ. Η υπερφόρτωση `ImportDataTable` που δέχεται `Style[]` εφαρμόζει κάθε στυλ στην αντίστοιχη γραμμή.

```csharp
// Import the DataTable into the first worksheet, applying the style array
Worksheet sheet = workbook.Worksheets[0];
sheet.Cells.ImportDataTable(dataTable, true, "A1", rowStyles);
```

Κύρια σημεία:

* `true` λέει στο Aspose.Cells να γράψει τις επικεφαλίδες των στηλών.  
* `"A1"` σηματοδοτεί το πάνω‑αριστερό κελί όπου ξεκινούν τα δεδομένα.  
* Η παροχή του `rowStyles` εγγυάται ότι κάθε εισαχθείσα γραμμή λαμβάνει το σωστό χρώμα φόντου.

## Βήμα 5: Αποθήκευση του μορφοποιημένου βιβλίου εργασίας στο δίσκο

Τέλος, αποθηκεύστε το βιβλίο εργασίας. Αυτό το βήμα εκπληρώνει τον στόχο **αποθήκευσης αρχείου excel c#**.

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

Όταν ανοίξετε το `StyledReport.xlsx` θα δείτε τη γραμμή επικεφαλίδας με προεπιλεγμένη μορφοποίηση και κάθε γραμμή δεδομένων χρωματισμένη εναλλάξ σε LightYellow και LightCyan.

## Πλήρες λειτουργικό παράδειγμα

Αντιγράψτε, επικολλήστε και εκτελέστε το παρακάτω αυτόνομο πρόγραμμα:

```csharp
using System;
using System.Data;
using System.Drawing;
using System.IO;
using Aspose.Cells;

class Program
{
    static void Main()
    {
        // Step 1: Create sample data
        DataTable dataTable = GetSampleData();

        // Step 2: Initialize workbook
        var workbook = new Workbook();

        // Step 3: Build alternating row styles
        Style[] rowStyles = new Style[dataTable.Rows.Count];
        for (int i = 0; i < rowStyles.Length; i++)


## Τι πρέπει να μάθετε στη συνέχεια;

Οι παρακάτω οδηγοί καλύπτουν στενά σχετιζόμενα θέματα που επεκτείνουν τις τεχνικές που παρουσιάζονται σε αυτόν τον οδηγό. Κάθε πόρος περιλαμβάνει πλήρη λειτουργικό κώδικα με βήμα‑βήμα εξηγήσεις για να σας βοηθήσει να κατακτήσετε πρόσθετες δυνατότητες του API και να εξερευνήσετε εναλλακτικές προσεγγίσεις υλοποίησης στα δικά σας έργα.

- [Εφαρμογή εναλλασσόμενων χρωμάτων γραμμών στο Excel με C# – Πλήρης Οδηγός](/cells/english/net/excel-colors-and-background-settings/apply-alternating-row-colors-in-excel-with-c-complete-guide/)
- [Προσθήκη χρώματος φόντου στο excel – Εναλλασσόμενα στυλ γραμμών σε C#](/cells/english/net/excel-colors-and-background-settings/add-background-color-excel-alternating-row-styles-in-c/)
- [Πώς να προσθέσετε εναλλασσόμενα χρώματα στηλών στο Excel χρησιμοποιώντας C#](/cells/english/net/excel-colors-and-background-settings/how-to-add-alternating-column-colors-in-excel-using-c/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}