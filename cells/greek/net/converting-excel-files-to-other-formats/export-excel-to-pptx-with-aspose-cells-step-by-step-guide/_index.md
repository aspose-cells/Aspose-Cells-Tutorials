---
category: general
date: 2026-12-28
description: Εξαγωγή Excel σε PPTX χρησιμοποιώντας το Aspose.Cells σε C#. Μάθετε πώς
  να μετατρέψετε ένα φύλλο εργασίας Excel σε PowerPoint με επεξεργάσιμα σχήματα σε
  λίγα λεπτά.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- export excel to pptx
- convert excel worksheet to powerpoint
- how to export excel as powerpoint
- generate pptx from excel
language: el
lastmod: 2026-12-28
og_description: Εξαγωγή Excel σε PPTX με το Aspose.Cells σε C#. Αυτό το σεμινάριο
  σας καθοδηγεί στη μετατροπή ενός φύλλου εργασίας Excel σε PowerPoint, διατηρώντας
  επεξεργάσιμα σχήματα και διάταξη.
og_image_alt: Screenshot of a PowerPoint slide generated from an Excel sheet using
  Aspose.Cells
og_title: Εξαγωγή Excel σε PPTX – πλήρες σεμινάριο C# για προγραμματιστές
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
title: Εξαγωγή Excel σε PPTX με το Aspose.Cells – οδηγός βήμα‑προς‑βήμα
url: /el/net/converting-excel-files-to-other-formats/export-excel-to-pptx-with-aspose-cells-step-by-step-guide/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Εξαγωγή Excel σε PPTX με Aspose.Cells – βήμα‑βήμα οδηγός

Αν χρειάζεστε **εξαγωγή Excel σε PPTX**, αυτός ο οδηγός σας δείχνει πώς να το κάνετε με το Aspose.Cells σε C#. Είτε θέλετε να *μετατρέψετε ένα φύλλο εργασίας Excel σε PowerPoint* για μια παρουσίαση πωλήσεων είτε να ενσωματώσετε ζωντανά δεδομένα σε μια παρουσίαση, τα παρακάτω βήματα σας επιτρέπουν να δημιουργήσετε ένα αρχείο PPTX που διατηρεί επεξεργάσιμα πλαίσια κειμένου και σχήματα.

Θα μάθετε πώς να ρυθμίσετε τις επιλογές εξαγωγής, να ορίσετε την περιοχή του φύλλου εργασίας και να παράγετε μια διαφάνεια που φαίνεται ακριβώς όπως η πηγαία περιοχή. Το tutorial καλύπτει επίσης κοινά προβλήματα, όπως η διατήρηση της επεξεργασιμότητας των σχημάτων και η προσαρμογή μεγάλων περιοχών σε μία μόνο διαφάνεια. Στο τέλος, θα μπορείτε να **δημιουργήσετε PPTX από Excel** σε οποιαδήποτε εφαρμογή .NET.

## Προαπαιτούμενα

* .NET 6.0 (ή .NET Framework 4.7.2+) εγκατεστημένο  
* Αντίγραφο με άδεια του **Aspose.Cells** και **Aspose.Slides** (η δωρεάν αξιολόγηση λειτουργεί για δοκιμές)  
* IDE όπως το Visual Studio 2022 ή VS Code με την επέκταση C#  
* Αρχείο Excel (`input.xlsx`) που περιέχει τα δεδομένα και τα σχήματα που θέλετε να εξάγετε  

> **Συμβουλή:** Κρατήστε το βιβλίο εργασίας Excel στον ίδιο φάκελο με το έργο για να αποφύγετε προβλήματα επίλυσης διαδρομών κατά την ανάπτυξη.

## Εξαγωγή Excel σε PPTX – ρύθμιση του έργου

1. **Δημιουργήστε ένα νέο έργο console**  

   ```bash
   dotnet new console -n ExcelToPptxDemo
   cd ExcelToPptxDemo
   ```

2. **Προσθέστε τα απαιτούμενα πακέτα NuGet**  

   ```bash
   dotnet add package Aspose.Cells
   dotnet add package Aspose.Slides
   ```

3. **Αντιγράψτε το `input.xlsx`** στο ριζικό φάκελο του έργου ή σε έναν αφιερωμένο φάκελο `data`.  

   Η δομή των αρχείων σας θα πρέπει να είναι ως εξής:

   ```
   ExcelToPptxDemo/
   ├─ Program.cs
   ├─ input.xlsx
   └─ ExcelToPptxDemo.csproj
   ```

## Βήμα 1: Φόρτωση του βιβλίου εργασίας Excel που περιέχει σχήματα

Η πρώτη γραμμή κώδικα ανοίγει το βιβλίο εργασίας. Το Aspose.Cells διαβάζει το αρχείο χωρίς να απαιτείται η εγκατάσταση του Microsoft Office.

```csharp
using Aspose.Cells;
using Aspose.Slides;   // required for PPTX output

// Load the workbook
Workbook workbook = new Workbook("input.xlsx");
```

*Γιατί είναι σημαντικό:* Η φόρτωση του βιβλίου εργασίας σας δίνει πρόσβαση σε φύλλα εργασίας, γραφήματα και οποιαδήποτε αντικείμενα σχεδίασης (σχήματα, πλαίσια κειμένου) που θέλετε αργότερα να διατηρήσετε επεξεργάσιμα στο PowerPoint.

## Βήμα 2: Διαμόρφωση επιλογών εξαγωγής για διατήρηση επεξεργάσιμων σχημάτων

Κατά τη μετατροπή Excel σε PowerPoint, συνήθως θέλετε τα σχήματα να παραμείνουν επεξεργάσιμα· διαφορετικά γίνονται στατικές εικόνες. Η κλάση `ImageOrPrintOptions` σας επιτρέπει να ελέγξετε αυτή τη συμπεριφορά.

```csharp
// Configure export options
ImageOrPrintOptions exportOptions = new ImageOrPrintOptions
{
    SaveFormat = SaveFormat.Pptx,          // Target format
    ExportEditableShapes = true            // Preserve TextBox/Shape editability
};
```

*Γιατί είναι σημαντικό:* Ορίζοντας `ExportEditableShapes = true` εξασφαλίζει ότι η προκύπτουσα διαφάνεια PPTX περιέχει εγγενή σχήματα PowerPoint, όχι επίπεδες εικόνες. Αυτό είναι ουσιώδες για όποιον σχεδιάζει να τροποποιήσει τη διαφάνεια μετά την εξαγωγή.

## Βήμα 3: Ορισμός της περιοχής του φύλλου εργασίας για εξαγωγή και προσαρμογή σε μία διαφάνεια

Μπορείτε να εξάγετε ολόκληρο το φύλλο ή μια συγκεκριμένη περιοχή. Εδώ ορίζουμε μια περιοχή εκτύπωσης (`A1:G20`) και αναγκάζουμε το περιεχόμενο να χωρέσει σε μία διαφάνεια.

```csharp
// Choose the first worksheet
Worksheet sheet = workbook.Worksheets[0];

// Define the printable area (adjust as needed)
sheet.PageSetup.PrintArea = "A1:G20";

// Fit the range to a single slide (1 page wide, 1 page tall)
sheet.PageSetup.FitToPages(1, 1);
```

*Γιατί είναι σημαντικό:* Η `PrintArea` περιορίζει την εξαγωγή στα κελιά που σας ενδιαφέρουν, ενώ το `FitToPages(1, 1)` κλιμακώνει το περιεχόμενο ώστε να μην εξαπλωθεί σε επιπλέον διαφάνειες. Αυτό είναι συχνή απαίτηση όταν *πώς να εξάγετε Excel ως PowerPoint* για μια συνοπτική παρουσίαση.

## Βήμα 4: Εξαγωγή της περιοχής ως διαφάνειας PPTX

Τώρα καλούμε τη μέθοδο `ExportToImage` στη συλλογή `Cells` του φύλλου εργασίας. Παρόλο που το όνομα της μεθόδου αναφέρει “image”, σέβεται το `SaveFormat` που ορίσαμε και μπορεί να παράγει αρχείο PPTX.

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

*Γιατί είναι σημαντικό:* Η `ExportToImage` διαβάζει το πλέγμα των κελιών, το αποδίδει χρησιμοποιώντας τις επιλογές που διαμορφώσαμε και γράφει μια πλήρως επεξεργάσιμη διαφάνεια PowerPoint στο `output.pptx`. Η μέθοδος δημιουργεί αυτόματα μια διαφάνεια ανά ρύθμιση σελίδας, έτσι με `FitToPages(1,1)` λαμβάνετε ακριβώς μία διαφάνεια.

### Αναμενόμενο αποτέλεσμα

Ανοίξτε το `output.pptx` στο Microsoft PowerPoint:

* Η διαφάνεια αντικατοπτρίζει τη διάταξη του `A1:G20` από το αρχικό αρχείο Excel.  
* Όλα τα πλαίσια κειμένου, τα σχήματα και τα γραφήματα εμφανίζονται ως εγγενή αντικείμενα PowerPoint, έτοιμα για περαιτέρω επεξεργασία.  
* Δεν υπάρχει απώλεια μορφοποίησης — οι γραμματοσειρές, τα χρώματα και τα περιγράμματα διατηρούνται.

## Βήμα 5: Επαλήθευση επεξεργασιμότητας και αντιμετώπιση κοινών προβλημάτων

1. **Ελέγξτε την επεξεργασιμότητα του σχήματος** – Κάντε δεξί κλικ σε ένα σχήμα στο PowerPoint και επιλέξτε **Edit Text**. Εάν η επιλογή είναι διαθέσιμη, η εξαγωγή ήταν επιτυχής.  
2. **Λείπουν σχήματα** – Βεβαιωθείτε ότι τα αρχικά σχήματα Excel δεν είναι ομαδοποιημένα με εικόνες· τα ομαδοποιημένα αντικείμενα μπορεί να αποδοθούν ως μία ενιαία εικόνα.  
3. **Μεγάλες περιοχές** – Εάν το περιεχόμενο φαίνεται σφιχτό, αυξήστε την περιοχή εκτύπωσης ή προσαρμόστε το `FitToPages` σε `(2,1)` ώστε να διανεμηθεί σε δύο διαφάνειες οριζόντια.  

> **Συμβουλή:** Όταν *δημιουργείτε PPTX από Excel* για εταιρικό πρότυπο, ορίστε τα περιθώρια σελίδας του φύλλου εργασίας ώστε να ταιριάζουν με τις ρυθμίσεις περιθωρίων της διαφάνειας. Αυτό μειώνει την ανάγκη για χειροκίνητη επανατοποθέτηση αργότερα.

## Πλήρες λειτουργικό παράδειγμα

Παρακάτω βρίσκεται το πλήρες αρχείο `Program.cs` που μπορείτε να αντιγράψετε, επικολλήσετε και να εκτελέσετε άμεσα.



## Τι Θα Μάθετε Στη Σειρά;

Τα παρακάτω tutorials καλύπτουν στενά συναφή θέματα που βασίζονται στις τεχνικές που παρουσιάζονται σε αυτόν τον οδηγό. Κάθε πόρος περιλαμβάνει πλήρη παραδείγματα κώδικα με βήμα‑βήμα εξηγήσεις για να σας βοηθήσει να κυριαρχήσετε σε πρόσθετα χαρακτηριστικά του API και να εξερευνήσετε εναλλακτικές προσεγγίσεις υλοποίησης στα δικά σας έργα.

- [Αντιγραφή πίνακα pivot και εξαγωγή Excel σε PPTX με Aspose.Cells](/cells/english/net/converting-excel-files-to-other-formats/copy-pivot-table-and-export-excel-to-pptx-with-aspose-cells/)
- [Εξαγωγή ιδιοτήτων βιβλίου εργασίας Excel και φύλλου εργασίας σε HTML χρησιμοποιώντας Aspose.Cells για .NET](/cells/english/net/workbook-operations/export-excel-properties-to-html-aspose-cells-net/)
- [Πώς να εξάγετε Excel σε HTML με γραμμές πλέγματος χρησιμοποιώντας Aspose.Cells για .NET](/cells/english/net/workbook-operations/export-excel-to-html-grid-lines-aspose-cells-net/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}