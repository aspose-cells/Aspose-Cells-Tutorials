---
category: general
date: 2026-12-28
description: Αφαιρέστε το autofilter από το Excel χρησιμοποιώντας C# και Aspose.Cells.
  Μάθετε πώς να διαγράψετε το autofilter, να το απενεργοποιήσετε και να διαγράψετε
  το φίλτρο πίνακα Excel σε λίγα απλά βήματα.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- remove autofilter from excel
- how to delete autofilter
- turn off autofilter
- delete excel table filter
language: el
lastmod: 2026-12-28
og_description: Αφαιρέστε το autofilter από το Excel αμέσως. Ακολουθήστε αυτόν τον
  οδηγό για να διαγράψετε το autofilter, να το απενεργοποιήσετε και να καθαρίσετε
  τους πίνακες Excel χρησιμοποιώντας το Aspose.Cells.
og_image_alt: Screenshot showing Excel worksheet after remove autofilter from excel
og_title: Αφαίρεση του αυτόματου φίλτρου από το Excel με το Aspose.Cells – γρήγορος
  οδηγός C#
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
title: Πώς να αφαιρέσετε το autofilter από το Excel με το Aspose.Cells
url: /el/net/excel-autofilter-validation/how-to-remove-autofilter-from-excel-with-aspose-cells/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Πώς να αφαιρέσετε το autofilter από το Excel με το Aspose.Cells

Αν χρειάζεστε να **remove autofilter from Excel**, αυτός ο οδηγός σας δείχνει μια πλήρη, έτοιμη‑για‑εκτέλεση λύση. Είτε καθαρίζετε μια αναφορά, προετοιμάζετε δεδομένα για εισαγωγή, ή απλώς θέλετε ένα τακτοποιημένο βιβλίο εργασίας, θα μάθετε πώς να διαγράψετε το autofilter, να απενεργοποιήσετε το autofilter και να διαγράψετε το excel table filter χρησιμοποιώντας το Aspose.Cells API.

Το tutorial καλύπτει όλα όσα χρειάζεστε: τα απαιτούμενα πακέτα NuGet, έναν βήμα‑βήμα οδηγό κώδικα, και συμβουλές για τη διαχείριση ειδικών περιπτώσεων όπως πολλαπλοί πίνακες στο ίδιο φύλλο. Στο τέλος θα έχετε μια επαναχρησιμοποιήσιμη μέθοδο C# που αφαιρεί το AutoFilter UI διατηρώντας τα υποκείμενα δεδομένα του πίνακα.

## Αφαίρεση autofilter από το Excel – επισκόπηση

Αυτή η ενότητα επαναλαμβάνει συνοπτικά το πρόβλημα και τη λύση υψηλού επιπέδου. Θα φορτώσετε το βιβλίο εργασίας, θα εντοπίσετε τον στόχο πίνακα, θα καθαρίσετε το AutoFilter του και θα αποθηκεύσετε το αρχείο ξανά στο δίσκο. Το ίδιο μοτίβο μπορεί να εφαρμοστεί σε οποιοδήποτε βιβλίο εργασίας που περιέχει φίλτρο σε επίπεδο πίνακα.

## Προαπαιτούμενα

* .NET 6.0 ή νεότερο (ο κώδικας λειτουργεί επίσης με .NET Core 3.1 και .NET Framework 4.7+)
* Visual Studio 2022 ή οποιοδήποτε IDE C# προτιμάτε
* Μια άδεια Aspose.Cells (η δωρεάν αξιολόγηση λειτουργεί για δοκιμές)
* Ένα βιβλίο εργασίας που ήδη περιέχει AutoFilter (το δείγμα αρχείο `TableWithAutoFilter.xlsx` χρησιμοποιείται στο παράδειγμα)

## Εγκατάσταση Aspose.Cells

Προσθέστε το πακέτο Aspose.Cells στο πρόγραμμά σας:

```bash
dotnet add package Aspose.Cells
```

Ή χρησιμοποιήστε το UI του NuGet Package Manager στο Visual Studio. Το πακέτο παρέχει τις κλάσεις `Workbook`, `Worksheet` και `Table` που απαιτούνται για τη διαχείριση αρχείων Excel.

## Βήμα 1: Φορτώστε το βιβλίο εργασίας που περιέχει τον πίνακα με AutoFilter

```csharp
using Aspose.Cells;

// Provide the full path to the source workbook
string sourcePath = @"C:\Data\TableWithAutoFilter.xlsx";

Workbook workbook = new Workbook(sourcePath);
```

*Γιατί είναι σημαντικό αυτό το βήμα*: Η φόρτωση του βιβλίου εργασίας δημιουργεί μια αναπαράσταση στη μνήμη του αρχείου Excel, επιτρέποντάς σας να επιθεωρήσετε και να τροποποιήσετε το περιεχόμενό του χωρίς να ανοίξετε το Excel.

## Βήμα 2: Πρόσβαση στο φύλλο εργασίας που περιέχει τον πίνακα

```csharp
// Index 0 refers to the first worksheet; adjust if your table is elsewhere
Worksheet worksheet = workbook.Worksheets[0];
```

Αν έχετε πολλαπλά φύλλα εργασίας, μπορείτε να εντοπίσετε το σωστό με το όνομα:

```csharp
Worksheet worksheet = workbook.Worksheets["DataSheet"];
```

## Βήμα 3: Ανακτήστε τον πίνακα (ListObject) που θέλετε να καθαρίσετε

```csharp
// The first ListObject on the sheet is accessed with index 0
Table table = worksheet.ListObjects[0];
```

*Συμβουλή*: Όταν ένα φύλλο περιέχει πολλούς πίνακες, επαναλάβετε μέσω του `worksheet.ListObjects` και επιλέξτε αυτόν του οποίου το `DisplayName` ταιριάζει με τον στόχο σας.

## Βήμα 4: Αφαιρέστε το AutoFilter διατηρώντας τον πίνακα αμετάβλητο

```csharp
// Clear any filter criteria applied to the table
if (table.AutoFilter != null)
{
    // Remove all filter columns – this effectively turns off the AutoFilter UI
    table.AutoFilter.FilterColumns.Clear();
}
```

Ο παραπάνω κώδικας **απενεργοποιεί το autofilter** για τον επιλεγμένο πίνακα χωρίς να διαγράψει τον ίδιο τον πίνακα. Όλες οι γραμμές παραμένουν ορατές και οι τύποι που αναφέρονται στον πίνακα συνεχίζουν να λειτουργούν.

### Πώς να διαγράψετε το autofilter από πολλαπλούς πίνακες

```csharp
foreach (Table tbl in worksheet.ListObjects)
{
    if (tbl.AutoFilter != null)
    {
        tbl.AutoFilter.FilterColumns.Clear(); // delete autofilter for each table
    }
}
```

Ο βρόχος εξασφαλίζει ότι **how to delete autofilter** από κάθε πίνακα στο φύλλο γίνεται σε μία μόνο διαδρομή.

## Βήμα 5: Αποθηκεύστε το βιβλίο εργασίας χωρίς το AutoFilter UI

```csharp
// Choose a new file name to avoid overwriting the original
string outputPath = @"C:\Data\Output_NoAutoFilter.xlsx";
workbook.Save(outputPath);
```

Μετά την αποθήκευση, το άνοιγμα του `Output_NoAutoFilter.xlsx` στο Excel εμφανίζει τον πίνακα χωρίς κανένα αναπτυσσόμενο φίλτρο—ακριβώς αυτό που περιμένετε όταν **remove autofilter from excel**.

## Πλήρες, εκτελέσιμο παράδειγμα

Παρακάτω βρίσκεται το πλήρες πρόγραμμα που συνδυάζει όλα τα βήματα. Αντιγράψτε το σε μια εφαρμογή κονσόλας και εκτελέστε το.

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

**Αναμενόμενο αποτέλεσμα**  
Όταν εκτελέσετε το πρόγραμμα, η κονσόλα εκτυπώνει:

```
AutoFilter removed. Saved file: C:\Data\Output_NoAutoFilter.xlsx
```

Το άνοιγμα του παραγόμενου αρχείου Excel εμφανίζει τον πίνακα χωρίς βέλη φίλτρου, επιβεβαιώνοντας ότι η λειτουργία **delete excel table filter** πέτυχε.

## Συχνές ερωτήσεις και

## Τι θα πρέπει να μάθετε στη συνέχεια;

Τα παρακάτω tutorials καλύπτουν στενά σχετιζόμενα θέματα που βασίζονται στις τεχνικές που παρουσιάζονται σε αυτόν τον οδηγό. Κάθε πόρος περιλαμβάνει πλήρη παραδείγματα κώδικα με βήμα‑βήμα εξηγήσεις για να σας βοηθήσει να κατακτήσετε πρόσθετα χαρακτηριστικά του API και να εξερευνήσετε εναλλακτικές προσεγγίσεις υλοποίησης στα δικά σας έργα.

- [Πώς να αφαιρέσετε το autofilter από πίνακες Excel χρησιμοποιώντας C#](/cells/english/net/excel-autofilter-validation/how-to-remove-autofilter-from-excel-tables-using-c/)
- [Αφαίρεση AutoFilter από το Excel – Πλήρης Οδηγός C#](/cells/english/net/excel-autofilter-validation/remove-autofilter-from-excel-complete-c-guide/)
- [Καθαρισμός UI φίλτρου στο Excel με C# – Κουμπί Αφαίρεσης AutoFilter](/cells/english/net/excel-autofilter-validation/clear-filter-ui-in-excel-with-c-remove-autofilter-button/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}