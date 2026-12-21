---
category: general
date: 2026-12-20
description: Δημιουργήστε πολλαπλά φύλλα στο Excel χρησιμοποιώντας C# με ένα κύριο
  φύλλο, ονόματα φιλικά προς τα διπλότυπα και αποθηκεύστε το βιβλίο εργασίας XLSX
  προγραμματιστικά.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create multiple sheets in Excel using C#
- create master sheet
- save workbook xlsx
- allow duplicate sheet names
- generate excel sheets programmatically
language: el
lastmod: 2026-12-20
og_description: Δημιουργήστε πολλαπλά φύλλα στο Excel χρησιμοποιώντας C#. Μάθετε πώς
  να δημιουργήσετε ένα κύριο φύλλο, να επιτρέψετε διπλά ονόματα φύλλων και να αποθηκεύσετε
  το βιβλίο εργασίας XLSX προγραμματιστικά.
og_image_alt: Diagram illustrating how to create multiple sheets in an Excel workbook
  with a master sheet
og_title: Δημιουργήστε πολλαπλά φύλλα στο Excel με C# – βήμα‑βήμα οδηγός
schemas:
- author: Aspose
  dateModified: '2026-12-20'
  description: Create multiple sheets in Excel using C# with a master sheet, duplicate‑friendly
    names, and save the workbook XLSX programmatically.
  headline: How to create multiple sheets in Excel using C# and Smart Markers
  type: TechArticle
- description: Create multiple sheets in Excel using C# with a master sheet, duplicate‑friendly
    names, and save the workbook XLSX programmatically.
  name: How to create multiple sheets in Excel using C# and Smart Markers
  steps:
  - name: Prerequisites
    text: '* .NET 6.0 or later installed. * A valid Aspose.Cells for .NET license
      (the free trial works for development). * Basic familiarity with C# and Excel
      concepts.'
  - name: Set up the project and add Aspose.Cells
    text: '1. Create a new console project:'
  - name: Create a master sheet that contains the Smart Marker
    text: The master sheet holds a Smart Marker expression that references the data
      source. When the engine processes the workbook, it creates a new detail sheet
      for each record in the source collection.
  - name: Prepare the data source
    text: Smart Markers read from any object that implements `IEnumerable`. Here we
      use a simple list of anonymous objects.
  - name: Allow duplicate sheet names with SmartMarkerOptions
    text: By default the engine creates unique sheet names (`OrderDetail1`, `OrderDetail2`,
      …). To reuse the same name for every generated sheet you must enable the `IsSameNameAllowed`
      flag and optionally set a base name with `DetailSheetNewName`.
  - name: Process the Smart Marker and generate the sheets
    text: Instead of the non‑existent `CalculateFormula` method, the correct approach
      uses `WorkbookDesigner`.
  - name: Save the workbook XLSX file
    text: '```csharp // 6: Save the workbook as an XLSX file string outputPath = "./DuplicatedSheets.xlsx";
      workbook.Save(outputPath, SaveFormat.Xlsx); System.Console.WriteLine($"Workbook
      saved to {outputPath}"); } } ```'
  type: HowTo
tags:
- C#
- Aspose.Cells
- Excel automation
title: How to create multiple sheets in Excel using C# and Smart Markers
url: /el/net/excel-worksheet-csharp-tutorials/how-to-create-multiple-sheets-in-excel-using-c-and-smart-mar/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Πώς να δημιουργήσετε πολλαπλά φύλλα στο Excel χρησιμοποιώντας C# και Smart Markers

Αν χρειάζεστε **δημιουργία πολλαπλών φύλλων στο Excel χρησιμοποιώντας C#**, αυτός ο οδηγός σας δείχνει πώς να το κάνετε με ένα κύριο φύλλο, ονόματα φύλλων φιλικά προς την αντιγραφή και ένα τελικό βήμα **αποθήκευσης βιβλίου εργασίας XLSX**. Θα δείτε ένα πλήρες, εκτελέσιμο παράδειγμα που χρησιμοποιεί το Aspose.Cells .NET API, εξηγεί γιατί κάθε ρύθμιση είναι σημαντική και καλύπτει συνήθεις περιπτώσεις άκρων.

Στο τέλος αυτού του tutorial θα μπορείτε να δημιουργείτε φύλλα Excel προγραμματιστικά, να ελέγχετε την ονομασία των φύλλων και να παράγετε ένα καθαρό αρχείο XLSX έτοιμο για επεξεργασία downstream.

## Τι θα μάθετε

* Πώς να **δημιουργήσετε ένα κύριο φύλλο** που οδηγεί τη δημιουργία των φύλλων λεπτομερειών.  
* Πώς να ρυθμίσετε το **SmartMarkerOptions** ώστε να επιτρέπονται διπλότυπα ονόματα φύλλων.  
* Πώς να **αποθηκεύσετε το βιβλίο εργασίας XLSX** στο δίσκο με μία μόνο κλήση μεθόδου.  
* Συμβουλές για τη διαχείριση μεγάλων συνόλων δεδομένων και την αποφυγή συγκρούσεων ονομάτων όταν **επιτρέπετε διπλότυπα ονόματα φύλλων**.  

### Προαπαιτούμενα

* .NET 6.0 ή νεότερη έκδοση εγκατεστημένη.  
* Έγκυρη άδεια Aspose.Cells for .NET (η δωρεάν δοκιμαστική έκδοση λειτουργεί για ανάπτυξη).  
* Βασική εξοικείωση με C# και έννοιες του Excel.  

> **Σημείωση:** Όλα τα αποσπάσματα κώδικα μεταγλωττίζονται όπως είναι· δεν απαιτούνται επιπλέον πακέτα NuGet πέρα από το `Aspose.Cells`.

![Διάγραμμα που δείχνει τη ροή δημιουργίας πολλαπλών φύλλων](/images/create-multiple-sheets-workflow.png){.align-center alt="Διάγραμμα που απεικονίζει πώς να δημιουργήσετε πολλαπλά φύλλα σε ένα βιβλίο εργασίας Excel με ένα κύριο φύλλο"}

## Δημιουργία πολλαπλών φύλλων στο Excel χρησιμοποιώντας C#

Οι παρακάτω ενότητες περπατούν βήμα-βήμα τη διαδικασία δημιουργίας του βιβλίου εργασίας.

### Βήμα 1: Ρύθμιση του έργου και προσθήκη Aspose.Cells

1. Δημιουργήστε ένα νέο έργο κονσόλας:

   ```bash
   dotnet new console -n ExcelSmartMarkerDemo
   cd ExcelSmartMarkerDemo
   ```

2. Προσθέστε το πακέτο Aspose.Cells:

   ```bash
   dotnet add package Aspose.Cells
   ```

3. Ανοίξτε το `Program.cs`. Όλος ο επόμενος κώδικας βρίσκεται σε αυτό το αρχείο.

### Βήμα 2: Δημιουργία κύριου φύλλου που περιέχει το Smart Marker

Το κύριο φύλλο περιέχει μια έκφραση Smart Marker που αναφέρεται στην πηγή δεδομένων. Όταν η μηχανή επεξεργάζεται το βιβλίο εργασίας, δημιουργεί ένα νέο φύλλο λεπτομερειών για κάθε εγγραφή στη συλλογή πηγής.

```csharp
using Aspose.Cells;
using Aspose.Cells.SmartMarkers;
using System.Collections.Generic;

class Program
{
    static void Main()
    {
        // 2.1: Create a new workbook and get the first worksheet (master sheet)
        Workbook workbook = new Workbook();
        Worksheet masterSheet = workbook.Worksheets[0];
        masterSheet.Name = "Master";

        // 2.2: Insert a Smart Marker that will generate detail sheets for each order
        // The marker uses the syntax &=SmartMarker:Orders to repeat the block for each item.
        masterSheet.Cells["A1"].PutValue("&=SmartMarker:Orders");
        masterSheet.Cells["A2"].PutValue("Order ID:");
        masterSheet.Cells["B2"].PutValue("&=Orders.OrderID");
        masterSheet.Cells["A3"].PutValue("Customer:");
        masterSheet.Cells["B3"].PutValue("&=Orders.CustomerName");
        masterSheet.Cells["A4"].PutValue("Total:");
        masterSheet.Cells["B4"].PutValue("&=Orders.Total");
```

**Γιατί λειτουργεί αυτό:**  
Το `Workbook` δημιουργεί ένα αρχείο Excel στη μνήμη. Η μετονομασία του πρώτου φύλλου σε **Master** κάνει την πρόθεση σαφή. Η συμβολοσειρά Smart Marker `&=SmartMarker:Orders` λέει στο Aspose.Cells να επαναλάβει πάνω σε μια συλλογή με όνομα `Orders` και να δημιουργήσει ξεχωριστό φύλλο για κάθε στοιχείο.

### Βήμα 3: Προετοιμασία της πηγής δεδομένων

Τα Smart Markers διαβάζουν από οποιοδήποτε αντικείμενο που υλοποιεί το `IEnumerable`. Εδώ χρησιμοποιούμε μια απλή λίστα ανώνυμων αντικειμένων.

```csharp
        // 3: Build a sample data source
        var orders = new List<object>
        {
            new { OrderID = 1001, CustomerName = "Alice",   Total = 250.75 },
            new { OrderID = 1002, CustomerName = "Bob",     Total = 120.00 },
            new { OrderID = 1003, CustomerName = "Charlie", Total = 560.40 }
        };
```

**Γιατί λειτουργεί αυτό:**  
Το Aspose.Cells εξετάζει τις δημόσιες ιδιότητες κάθε αντικειμένου. Τα ονόματα ιδιοτήτων (`OrderID`, `CustomerName`, `Total`) ταιριάζουν με τα placeholders που ορίστηκαν στο κύριο φύλλο, ώστε η μηχανή να μπορεί να τα αντικαταστήσει αυτόματα.

### Βήμα 4: Επίτρεψη διπλότυπων ονομάτων φύλλων με SmartMarkerOptions

Από προεπιλογή η μηχανή δημιουργεί μοναδικά ονόματα φύλλων (`OrderDetail1`, `OrderDetail2`, …). Για να επαναχρησιμοποιήσετε το ίδιο όνομα σε κάθε παραγόμενο φύλλο πρέπει να ενεργοποιήσετε τη σημαία `IsSameNameAllowed` και προαιρετικά να ορίσετε ένα βασικό όνομα με το `DetailSheetNewName`.

```csharp
        // 4: Configure SmartMarkerOptions to allow duplicate detail sheet names
        SmartMarkerOptions options = new SmartMarkerOptions
        {
            // Allow the same name for every generated sheet
            IsSameNameAllowed = true,
            // Base name for each detail sheet (all will be "OrderDetail")
            DetailSheetNewName = "OrderDetail"
        };
```

**Γιατί λειτουργεί αυτό:**  
`IsSameNameAllowed = true` λέει στη μηχανή να μην μετονομάζει αυτόματα τα διπλότυπα φύλλα. Το `DetailSheetNewName` ορίζει το ακριβές όνομα που θα επαναχρησιμοποιηθεί.

### Βήμα 5: Επεξεργασία του Smart Marker και δημιουργία των φύλλων

Αντί της ανύπαρκτης μεθόδου `CalculateFormula`, η σωστή προσέγγιση χρησιμοποιεί το `WorkbookDesigner`.

```csharp
        // 5: Process the Smart Marker using the configured options and data source
        WorkbookDesigner designer = new WorkbookDesigner(workbook);
        designer.SetDataSource(new { Orders = orders });
        designer.Process(options);
```

**Γιατί λειτουργεί αυτό:**  
Το `WorkbookDesigner` είναι το σημείο εισόδου για την επεξεργασία Smart Marker. Η `SetDataSource` παρέχει το πλαίσιο δεδομένων (`Orders`). Η `Process(options)` αξιολογεί όλα τα markers, σέβεται τις `options` που ορίσαμε και δημιουργεί τα φύλλα **OrderDetail** με διπλότυπα ονόματα.

### Βήμα 6: Αποθήκευση του αρχείου XLSX του βιβλίου εργασίας

```csharp
        // 6: Save the workbook as an XLSX file
        string outputPath = "./DuplicatedSheets.xlsx";
        workbook.Save(outputPath, SaveFormat.Xlsx);
        System.Console.WriteLine($"Workbook saved to {outputPath}");
    }
}
```

**Γιατί λειτουργεί αυτό:**  
Η υπερφόρτωση `Save` που δέχεται διαδρομή αρχείου και `SaveFormat.Xlsx` γράφει ένα σύμφωνο με τα πρότυπα πακέτο XLSX. Το αρχείο μπορεί να ανοιχθεί στο Excel, Google Sheets ή οποιαδήποτε βιβλιοθήκη που υποστηρίζει τη μορφή OpenXML.

#### Αναμενόμενο αποτέλεσμα

Η εκτέλεση του `dotnet run` δημιουργεί το `DuplicatedSheets.xlsx` που περιέχει:

* Ένα φύλλο με όνομα **Master** που περιέχει το αρχικό πρότυπο Smart Marker.  
* Τρία φύλλα όλα με όνομα **OrderDetail**, το καθένα γεμάτο με τα δεδομένα μιας παραγγελίας.

Ανοίξτε το αρχείο στο Excel για να επαληθεύσετε ότι κάθε φύλλο **OrderDetail** εμφανίζει το σωστό `Order ID`, `Customer` και `Total`.

## Συνηθισμένα προβλήματα και βέλτιστες πρακτικές

| Πρόβλημα | Γιατί συμβαίνει | Πώς να το αποφύγετε |
|----------|----------------|---------------------|
| Τα διπλότυπα ονόματα φύλλων αντικαθιστούν το ένα το άλλο | Το Excel δεν επιτρέπει δύο φύλλα με το ίδιο όνομα σε ένα βιβλίο εργασίας. | Χρησιμοποιήστε `IsSameNameAllowed = true` μόνο όταν σκοπεύετε να αντικαταστήσετε το προηγούμενο φύλλο (π.χ., δημιουργείτε το βιβλίο εργασίας, το επεξεργάζεστε αλλού, και μετά απορρίπτετε την παλιά έκδοση). Αν χρειάζεστε όλα τα φύλλα να παραμείνουν, αφήστε το Aspose να δημιουργήσει μοναδικά ονόματα ή προσθέστε έναν δείκτη χειροκίνητα. |
| Μεγάλα σύνολα δεδομένων προκαλούν πίεση μνήμης | Η μηχανή Smart Marker φορτώνει ολόκληρο το βιβλίο εργασίας στη μνήμη πριν την επεξεργασία. | Επεξεργαστείτε τα δεδομένα σε παρτίδες ή αυξήστε το όριο μνήμης της διεργασίας. Σκεφτείτε τη χρήση του `WorkbookDesigner` με επιλογές streaming για πολύ μεγάλα αρχεία. |
| Τα placeholders του Smart Marker είναι γραμμένα λανθασμένα | Η μηχανή δεν μπορεί να ταιριάξει ένα placeholder με ιδιότητα, αφήνοντας το κελί κενό. | Επαληθεύστε ότι τα ονόματα των placeholders ταιριάζουν ακριβώς με τις ιδιότητες. |

## Τι πρέπει να μάθετε στη συνέχεια;

Τα παρακάτω tutorials καλύπτουν στενά σχετιζόμενα θέματα που επεκτείνουν τις τεχνικές που παρουσιάστηκαν σε αυτόν τον οδηγό. Κάθε πόρος περιλαμβάνει πλήρη λειτουργικό κώδικα με βήμα‑βήμα εξηγήσεις για να σας βοηθήσει να κατακτήσετε πρόσθετα χαρακτηριστικά του API και να εξερευνήσετε εναλλακτικές προσεγγίσεις στα δικά σας έργα.

- [Master Excel Sheet Manipulation: Copy & Move Sheets Using Aspose.Cells .NET](/cells/english/net/worksheet-management/excel-manipulation-aspose-cells-dotnet/)
- [Create duplicated detail sheets in Excel using C#](/cells/english/net/excel-copy-worksheet/create-duplicated-detail-sheets-in-excel-using-c/)
- [Create Excel workbook programmatically using Smart Markers](/cells/english/net/smart-markers-dynamic-data/create-excel-workbook-programmatically-using-smart-markers/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}