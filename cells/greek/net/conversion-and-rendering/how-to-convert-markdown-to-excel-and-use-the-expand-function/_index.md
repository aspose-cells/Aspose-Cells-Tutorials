---
category: general
date: 2026-11-28
description: Μετατρέψτε το markdown σε Excel με το Aspose.Cells και μάθετε πώς να
  χρησιμοποιείτε τη λειτουργία EXPAND στο Excel για δυναμικούς πίνακες.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- convert markdown to Excel
- use expand function excel
- Aspose.Cells markdown import
- Excel dynamic arrays
- Smart Marker IF condition
- Preserve frozen rows HTML
language: el
lastmod: 2026-11-28
og_description: Μετατρέψτε το markdown σε Excel με έναν οδηγό βήμα‑βήμα. Μάθετε πώς
  να χρησιμοποιείτε τη λειτουργία expand στο Excel και να διατηρείτε τη μορφοποίηση
  κατά την εξαγωγή.
og_image_alt: Diagram showing convert markdown to Excel process
og_title: Μετατρέψτε το markdown σε Excel και κατακτήστε τη λειτουργία expand
schemas:
- author: Aspose
  dateModified: '2026-11-28'
  description: convert markdown to Excel with Aspose.Cells and learn how to use the
    expand function in Excel for dynamic arrays.
  headline: How to convert markdown to Excel and use the expand function
  type: TechArticle
tags:
- Aspose.Cells
- C#
- Excel automation
title: Πώς να μετατρέψετε το markdown σε Excel και να χρησιμοποιήσετε τη λειτουργία
  expand
url: /el/net/conversion-and-rendering/how-to-convert-markdown-to-excel-and-use-the-expand-function/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Πώς να μετατρέψετε markdown σε Excel και να χρησιμοποιήσετε τη λειτουργία expand

Αν χρειάζεστε **μετατροπή markdown σε Excel**, αυτός ο οδηγός σας δείχνει μια πλήρη, εκτελέσιμη λύση χρησιμοποιώντας το Aspose.Cells για .NET. Ταυτόχρονα θα δείτε πώς να **χρησιμοποιήσετε τη λειτουργία expand στο Excel** για τη δημιουργία δυναμικών πινάκων χωρίς VBA. Και οι δύο εργασίες είναι κοινές όταν δημιουργείτε pipelines αναφοράς που ξεκινούν από ελαφριά τεκμηρίωση markdown και καταλήγουν σε πλούσια βιβλία εργασίας Excel.

Θα περάσετε από τέσσερα πρακτικά βήματα: φόρτωση αρχείου markdown (συμπεριλαμβανομένων εικόνων κωδικοποιημένων σε Base64), εξαγωγή βιβλίου εργασίας διατηρώντας τις παγωμένες γραμμές, εφαρμογή ενός conditional Smart Marker, και τέλος αξιοποίηση της λειτουργίας `EXPAND` για δυναμικές περιοχές. Δεν απαιτούνται εξωτερικά εργαλεία — μόνο η βιβλιοθήκη Aspose.Cells και ένα πρόσφατο runtime .NET.

## Προαπαιτούμενα

Πριν ξεκινήσετε, βεβαιωθείτε ότι έχετε:

* .NET 6.0 SDK ή νεότερο εγκατεστημένο  
* Visual Studio 2022 (ή οποιοδήποτε IDE συμβατό με C#)  
* Πακέτο NuGet **Aspose.Cells** (έκδοση 23.10 ή νεότερη)  

Τα παρακάτω αποσπάσματα κώδικα μεταγλωττίζονται ως εφαρμογή κονσόλας, αλλά μπορείτε να τα προσαρμόσετε σε οποιονδήποτε τύπο έργου C#.

## Βήμα 1: Φόρτωση αρχείου markdown που περιέχει εικόνα κωδικοποιημένη σε Base64

Τα αρχεία markdown είναι εύκολα στη συγγραφή, αλλά το Excel δεν μπορεί να τα διαβάσει άμεσα. Το Aspose.Cells παρέχει `MarkdownLoadOptions` για την ανάλυση markdown και την αυτόματη μετατροπή εικόνων data‑uri σε εικόνες βιβλίου εργασίας.

```csharp
using Aspose.Cells;
using Aspose.Cells.Loading;

// Enable loading of Base64 images from markdown
MarkdownLoadOptions mdOpts = new MarkdownLoadOptions
{
    LoadBase64Images = true // imports data‑uri images as Excel pictures
};

// Load the markdown document located in YOUR_DIRECTORY
Workbook mdWorkbook = new Workbook("YOUR_DIRECTORY/DocWithImage.md", mdOpts);

// Save as an Excel file to verify the import
mdWorkbook.Save("YOUR_DIRECTORY/FromMarkdown.xlsx");
```

**Γιατί λειτουργεί:** `MarkdownLoadOptions.LoadBase64Images` λέει στον αναλυτή να αποκωδικοποιεί οποιεσδήποτε αλφαριθμητικές ακολουθίες `![alt](data:image/png;base64,…)` και να ενσωματώνει το προκύπτον bitmap στο βιβλίο εργασίας. Το παραγόμενο αρχείο `.xlsx` περιέχει το αρχικό κείμενο markdown στα κελιά και την εικόνα ως αιωρούμενο σχήμα, διατηρώντας τη οπτική διάταξη.

**Αναμενόμενο αποτέλεσμα:** Ανοίξτε το `FromMarkdown.xlsx`. Θα δείτε τις επικεφαλίδες markdown στη στήλη A και την αποκωδικοποιημένη εικόνα τοποθετημένη δίπλα στο αντίστοιχο κελί.

## Βήμα 2: Διατήρηση παγωμένων γραμμών κατά την εξαγωγή του βιβλίου εργασίας σε HTML

Όταν μοιράζεστε ένα βιβλίο εργασίας ως HTML, οι παγωμένες περιοχές συχνά χάνονται, διαταράσσοντας την προβλεπόμενη προβολή. Ορίζοντας `HtmlSaveOptions.PreserveFrozenRows` διατηρεί την κατάσταση παγώματος στη δημιουργημένη σελίδα HTML.

```csharp
using Aspose.Cells;
using Aspose.Cells.Saving;

// Load an existing workbook that already has frozen rows
Workbook wbFrozen = new Workbook("YOUR_DIRECTORY/FrozenRows.xlsx");

// Configure HTML export options
HtmlSaveOptions htmlOpts = new HtmlSaveOptions
{
    PreserveFrozenRows = true // retains frozen rows in the HTML output
};

// Export to HTML
wbFrozen.Save("YOUR_DIRECTORY/FrozenRows.html", htmlOpts);
```

**Γιατί είναι σημαντικό:** Οι χρήστες που ανοίγουν το αρχείο HTML σε πρόγραμμα περιήγησης θα δουν τις κορυφαίες γραμμές κλειδωμένες, μιμούμενες την εμπειρία του Excel. Αυτό είναι κρίσιμο για πίνακες ελέγχου όπου οι γραμμές κεφαλίδας πρέπει να παραμένουν ορατές κατά την κύλιση.

**Επαλήθευση:** Ανοίξτε το `FrozenRows.html` σε πρόγραμμα περιήγησης και κυλήστε προς τα κάτω· οι πρώτες γραμμές πρέπει να παραμένουν σταθερές.

## Βήμα 3: Εφαρμογή Smart Marker με συνθήκη IF

Τα Smart Markers σας επιτρέπουν να γεμίζετε πρότυπα με αντικείμενα δεδομένων. Η ενεργοποίηση του επεξεργαστή `IF` προσθέτει λογική υπό συνθήκη απευθείας μέσα στη συμβολοσειρά του προτύπου.

```csharp
using Aspose.Cells;
using Aspose.Cells.SmartMarkers;

// Define a Smart Marker template that evaluates a boolean property
string template = "${if:Condition='${IsVip}' then='VIP Customer' else='Regular'}";

// Create a new workbook to receive the processed marker
Workbook smWorkbook = new Workbook();
SmartMarkerProcessor processor = new SmartMarkerProcessor(smWorkbook);

// Turn on IF processing
processor.Options.EnableIf = true;

// Process the template with a sample data object
processor.Process(template, new { IsVip = true });

// Save the result
smWorkbook.Save("YOUR_DIRECTORY/IfSmartMarker.xlsx");
```

**Εξήγηση:** Η σύνταξη `${if:Condition='${IsVip}' …}` ελέγχει την ιδιότητα `IsVip`. Αν είναι `true`, το κελί λαμβάνει το κείμενο “VIP Customer”; διαφορετικά, λαμβάνει το “Regular”. Αυτό εξαλείφει τον κώδικα μετα-επεξεργασίας και διατηρεί το πρότυπο δηλωτικό.

**Αποτέλεσμα:** Ανοίγοντας το `IfSmartMarker.xlsx` το κελί εμφανίζει το “VIP Customer”.

## Βήμα 4: Χρήση της λειτουργίας expand στο Excel για δυναμικούς πίνακες

Οι δυναμικοί πίνακες απλοποιούν τύπους που χρειάζεται να «χύνονται» σε γειτονικά κελιά. Η λειτουργία `EXPAND` μπορεί να μετατρέψει μια αναφορά ενός μόνο κελιού σε ορθογώνια περιοχή συγκεκριμένου μεγέθους.

```csharp
using Aspose.Cells;

// Create a fresh workbook and access the first worksheet
Workbook wb = new Workbook();
Worksheet ws = wb.Worksheets[0];

// Populate source data in A1:A3
ws.Cells["A1"].PutValue(10);
ws.Cells["A2"].PutValue(20);
ws.Cells["A3"].PutValue(30);

// Apply the EXPAND function: expand A1:A3 to 5 rows, 1 column
ws.Cells["B1"].Formula = "=EXPAND(A1:A3,5,1)"; // results spill into B1:B5

// Demonstrate a second formula: cotangent of 45°
ws.Cells["C1"].Formula = "=COT(PI()/4)";

// Calculate all formulas
wb.Calculate();

// Save the workbook
wb.Save("YOUR_DIRECTORY/ExpandFunctionDemo.xlsx");
```

**Πώς λειτουργεί:** `EXPAND(source, rows, columns)` παίρνει την περιοχή `source` (`A1:A3`) και την επεκτείνει σε πίνακα 5 × 1. Το Excel αυτόματα γεμίζει τις επιπλέον γραμμές με `#N/A` εκτός αν παρέχετε επιπλέον δεδομένα, αλλά η λειτουργία είναι χρήσιμη για συμπλήρωση ή ευθυγράμμιση περιοχών για μετέπειτα υπολογισμούς.

**Επαλήθευση αποτελέσματος:** Μετά το άνοιγμα του `ExpandFunctionDemo.xlsx`, τα κελιά **B1:B5** εμφανίζουν τις αρχικές τρεις τιμές ακολουθούμενες από placeholders `#N/A`, επιβεβαιώνοντας ότι η λειτουργία `EXPAND` εκτελέστηκε σωστά. Το κελί **C1** δείχνει `1`, το συνημίτονο του 45°.

## Πλήρες λειτουργικό παράδειγμα

Παρακάτω βρίσκεται το πλήρες πρόγραμμα που συνδυάζει και τα τέσσερα βήματα. Μπορείτε να το αντιγράψετε‑και‑επικολλήσετε στο `Program.cs` και να το εκτελέσετε ως εφαρμογή κονσόλας.

```csharp
using System;
using Aspose.Cells;
using Aspose.Cells.Loading;
using Aspose.Cells.Saving;
using Aspose.Cells.SmartMarkers;

namespace AsposeCellsDemo
{
    class Program
    {
        static void Main()
        {
            // ---------- Step 1: Markdown → Excel ----------
            var mdOpts = new MarkdownLoadOptions { LoadBase64Images = true };
            var mdWorkbook = new Workbook("YOUR_DIRECTORY/DocWithImage.md", mdOpts);
            mdWorkbook.Save("YOUR_DIRECTORY/FromMarkdown.xlsx");

            // ---------- Step 2: Preserve frozen rows ----------
            var wbFrozen = new Workbook("YOUR_DIRECTORY/FrozenRows.xlsx");
            var htmlOpts = new HtmlSaveOptions { PreserveFrozenRows = true };
            wbFrozen.Save("YOUR_DIRECTORY/FrozenRows.html", htmlOpts);

            // ---------- Step 3: Smart Marker IF ----------
            string template = "${if:Condition='${IsVip}' then='VIP Customer' else='Regular'}";
            var smWorkbook = new Workbook();
            var processor = new SmartMarkerProcessor(smWorkbook);
            processor.Options.EnableIf = true;
            processor.Process(template, new { IsVip = true });
            smWorkbook.Save("YOUR_DIRECTORY/IfSmartMarker.xlsx");

            // ---------- Step 4: Use EXPAND function ----------
            var wb = new Workbook();
            var ws = wb.Worksheets[0];
            ws.Cells["A1"].PutValue(10);
            ws.Cells["A2"].PutValue(20);
            ws.Cells["A3"].PutValue(30);
            ws.Cells["B1"].Formula = "=EXPAND(A1:A3,5,1)";
            ws.Cells["C1"].Formula = "=COT(PI()/4)";
            wb.Calculate();
            wb.Save("YOUR_DIRECTORY/ExpandFunctionDemo.xlsx");

            Console.WriteLine("All operations completed successfully.");
        }
    }
}
```

Τρέξτε το πρόγραμμα, έπειτα ελέγξτε τα παραγόμενα αρχεία στο `YOUR_DIRECTORY`. Κάθε αρχείο επιδεικνύει μια ξεχωριστή δυνατότητα που μαζί σχηματίζουν μια ισχυρή ροή εργασίας για **convert markdown to Excel** ενώ ταυτόχρονα κυριαρχείτε στη **use expand function in Excel**.

## Συχνές ερωτήσεις

* **Λειτουργεί η λειτουργία `EXPAND` σε παλαιότερες εκδόσεις του Excel;**  
  Η `EXPAND` είναι διαθέσιμη ξεκινώντας από το Excel 365 (μηχανή δυναμικών πινάκων). Για παλαιότερες εκδόσεις πρέπει να αντιγράψετε χειροκίνητα την πηγή ή να χρησιμοποιήσετε VBA.

* **Μπορώ να φορτώσω markdown από ροή (stream) αντί για διαδρομή αρχείου;**  
  Ναι. Χρησιμοποιήστε τον κατασκευαστή `Workbook(Stream, LoadOptions)` και περάστε ένα `MemoryStream` που περιέχει το κείμενο markdown.

* **Ποιοι τύποι εικόνας υποστηρίζονται όταν το `LoadBase64Images` είναι true;**  
  Όλοι οι τύποι που μπορεί να αποκωδικοποιήσει το .NET `System.Drawing.Image` (PNG, JPEG, GIF, BMP κ.λπ.) υποστηρίζονται.

* **Θα διατηρηθούν οι παγωμένες γραμμές κατά την εξαγωγή σε PDF;**  
  Η κλάση `PdfSaveOptions` δεν διαθέτει σημαία `PreserveFrozenRows` επειδή η απόδοση PDF ήδη σέβεται την προβολή τη στιγμή της εξαγωγής.

## Τι πρέπει να μάθετε στη συνέχεια;

Τα παρακάτω tutorials καλύπτουν στενά σχετιζόμενα θέματα που επεκτείνουν τις τεχνικές που παρουσιάζονται σε αυτόν τον οδηγό. Κάθε πόρος περιλαμβάνει πλήρη παραδείγματα κώδικα με βήμα‑βήμα εξηγήσεις για να σας βοηθήσουν να κυριαρχήσετε επιπλέον δυνατότητες του API και να εξερευνήσετε εναλλακτικές προσεγγίσεις υλοποίησης στα δικά σας έργα.

- [How to use Aspose.Cells ImportFromMarkdown to create Excel from Markdown in C# – step‑by‑step guide](/cells/english/net/conversion-and-rendering/how-to-create-excel-from-markdown-in-c-step-by-step-guide/)
- [Convert Markdown to Excel – Complete Guide Using Aspose.Cells](/cells/english/java/excel-import-export/convert-markdown-to-excel-complete-guide-using-aspose-cells/)
- [How to Load Markdown and Convert It to Excel – Step‑by‑Step Guide](/cells/english/net/conversion-and-rendering/how-to-load-markdown-and-convert-it-to-excel-step-by-step-gu/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}