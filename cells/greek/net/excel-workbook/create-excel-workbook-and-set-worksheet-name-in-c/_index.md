---
category: general
date: 2026-12-28
description: Δημιουργήστε βιβλίο εργασίας Excel σε C# και ονομάστε το φύλλο εργασίας
  Excel ενώ γράφετε προσαρμοσμένα μεταδεδομένα. Ακολουθήστε αυτόν τον οδηγό βήμα‑προς‑βήμα
  για να δημιουργήσετε ένα αρχείο XLSB.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create excel workbook
- set worksheet name
- name excel worksheet
- create worksheet with name
- write custom metadata
language: el
lastmod: 2026-12-28
og_description: Δημιουργήστε βιβλίο εργασίας Excel σε C# και ονομάστε το φύλλο εργασίας
  Excel ενώ γράφετε προσαρμοσμένα μεταδεδομένα. Αυτό το σεμινάριο δείχνει μια πλήρη,
  εκτελέσιμη λύση.
og_image_alt: Create excel workbook illustration showing a saved XLSB file with custom
  metadata
og_title: Δημιουργία βιβλίου εργασίας Excel και ορισμός ονόματος φύλλου εργασίας σε
  C# – πλήρης οδηγός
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
title: Δημιουργία βιβλίου εργασίας Excel και ορισμός ονόματος φύλλου εργασίας σε C#
url: /el/net/excel-workbook/create-excel-workbook-and-set-worksheet-name-in-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Δημιουργία βιβλίου εργασίας Excel και ορισμός ονόματος φύλλου εργασίας σε C#

Αν χρειάζεστε να **δημιουργήσετε βιβλίο εργασίας excel** προγραμματιστικά, αυτός ο οδηγός σας δείχνει ακριβώς πώς. Θα μάθετε να ορίζετε το όνομα του φύλλου εργασίας, να προσθέτετε προσαρμοσμένα μεταδεδομένα και να αποθηκεύετε το αρχείο ως δυαδικό βιβλίο εργασίας XLSB—όλα σε λίγα σύντομα βήματα.

Η εργασία με αρχεία Excel είναι συχνή απαίτηση για αναφορές, εξαγωγή δεδομένων ή αυτοματοποιημένη δημιουργία εγγράφων. Αυτό το tutorial καλύπτει όλα όσα χρειάζεστε, από τη ρύθμιση του έργου μέχρι το τελικό αποθηκευμένο αρχείο, και χρησιμοποιεί τη βιβλιοθήκη Aspose.Cells επειδή διαχειρίζεται τη μορφή XLSB χωρίς να απαιτείται Microsoft Office στο μηχάνημα φιλοξενίας.

## Προαπαιτούμενα

Πριν ξεκινήσετε, βεβαιωθείτε ότι έχετε:

* .NET 6.0 SDK ή νεότερο (ο κώδικας λειτουργεί επίσης με .NET Framework 4.6+).  
* Περιβάλλον ανάπτυξης όπως Visual Studio 2022 ή VS Code.  
* Το **Aspose.Cells for .NET** NuGet πακέτο (`Install-Package Aspose.Cells`).  
* Δικαίωμα εγγραφής στον φάκελο εξόδου που θα ορίσετε.

Δεν απαιτείται πρόσθετη διαμόρφωση· η βιβλιοθήκη περιλαμβάνει όλους τους κωδικοποιητές που χρειάζονται για XLSB.

## Βήμα 1: Δημιουργία βιβλίου εργασίας excel με Aspose.Cells

Η πρώτη ενέργεια είναι η δημιουργία ενός αντικειμένου **Workbook**. Αυτό το αντικείμενο αντιπροσωπεύει ολόκληρο το αρχείο Excel και σας δίνει πρόσβαση στη συλλογή των φύλλων εργασίας του.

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

Δημιουργώντας το βιβλίο εργασίας με αυτόν τον τρόπο εξασφαλίζετε ότι το αρχείο είναι **στη μνήμη** και έτοιμο για περαιτέρω τροποποιήσεις πριν το γράψετε στο δίσκο.

## Βήμα 2: Ορισμός ονόματος φύλλου εργασίας (set worksheet name)

Τώρα που έχετε μια αναφορά σε φύλλο εργασίας, μπορείτε να **ορίσετε το όνομα του φύλλου εργασίας**. Η παροχή ενός περιγραφικού ονόματος βελτιώνει την αναγνωσιμότητα όταν οι χρήστες ανοίγουν το αρχείο αργότερα.

```csharp
            // Step 2: Rename the default worksheet
            sheet.Name = "DataSheet";

            // Alternative: create a new worksheet with a specific name
            // Worksheet newSheet = workbook.Worksheets.Add("Summary");
```

Η ιδιότητα `Name` είναι ο πιο άμεσος τρόπος για **να ονομάσετε ένα φύλλο εργασίας excel**. Αν χρειαστεί να **δημιουργήσετε φύλλο εργασίας με όνομα** αργότερα, χρησιμοποιήστε την υπερφόρτωση `Add(string)` όπως φαίνεται στο σχόλιο.

## Βήμα 3: Εγγραφή προσαρμοσμένων μεταδεδομένων (write custom metadata)

Τα βιβλία εργασίας Excel μπορούν να αποθηκεύουν αυθαίρετα ζεύγη κλειδιού‑τιμής που ονομάζονται *προσαρμοσμένες ιδιότητες εγγράφου*. Αυτά είναι χρήσιμα για την παρακολούθηση αναγνωριστικών αναφορών, πληροφοριών συγγραφέα ή οποιουδήποτε άλλου επιχειρηματικού πλαισίου.

```csharp
            // Step 3: Add custom document properties to the workbook
            workbook.CustomDocumentProperties.Add("ReportId", 12345);
            workbook.CustomDocumentProperties.Add("GeneratedBy", "MyApp");
```

Η συλλογή `CustomDocumentProperties` λειτουργεί όπως ένα λεξικό. Κάθε καταχώρηση αποθηκεύεται μέσα στο αρχείο XLSX/XLSB και μπορεί να ανακτηθεί από άλλα εργαλεία ή από μετέπειτα εκτελέσεις της εφαρμογής σας.

## Βήμα 4: Αποθήκευση του βιβλίου εργασίας σε δυαδική μορφή XLSB

Τέλος, αποθηκεύστε το βιβλίο εργασίας στο δίσκο χρησιμοποιώντας τη μέθοδο `Save`. Η παράμετρος `SaveFormat.Xlsb` του enum λέει στη Aspose.Cells να γράψει ένα δυαδικό αρχείο XLSB, το οποίο είναι πιο συμπαγές από το τυπικό XLSX.

```csharp
            // Step 4: Save the workbook as an XLSB file
            string outputPath = @"YOUR_DIRECTORY\output.xlsb";
            workbook.Save(outputPath, SaveFormat.Xlsb);

            Console.WriteLine($"Workbook saved successfully to {outputPath}");
        }
    }
}
```

Όταν εκτελέσετε το πρόγραμμα, θα δείτε ένα μήνυμα στην κονσόλα που επιβεβαιώνει τη θέση του νεοδημιουργημένου αρχείου.

### Αναμενόμενο αποτέλεσμα

* Ένα αρχείο με όνομα `output.xlsb` εμφανίζεται στον καθορισμένο φάκελο.  
* Το άνοιγμα του αρχείου στο Excel δείχνει ένα μόνο φύλλο με τίτλο **DataSheet**.  
* Στο **File → Info → Properties → Advanced Properties → Custom**, θα βρείτε τις δύο προσαρμοσμένες ιδιότητες (`ReportId` = 12345, `GeneratedBy` = MyApp).

![Create excel workbook illustration](image.png){.align-center alt="Εικονογράφηση δημιουργίας βιβλίου εργασίας excel που δείχνει ένα αποθηκευμένο αρχείο XLSB με προσαρμοσμένα μεταδεδομένα"}

## Συνηθισμένες παραλλαγές και ειδικές περιπτώσεις

### Προσθήκη πολλαπλών φύλλων εργασίας με συγκεκριμένα ονόματα

Αν η αναφορά σας χρειάζεται αρκετά φύλλα, επαναλάβετε τη μέθοδο `Add`:

```csharp
Worksheet summary = workbook.Worksheets.Add("Summary");
Worksheet details = workbook.Worksheets.Add("Details");
```

### Διαχείριση υπαρχόντων αρχείων

Η προσπάθεια αντικατάστασης ενός αρχείου που είναι ανοιχτό στο Excel προκαλεί `IOException`. Τυλίξτε την κλήση `Save` σε μπλοκ `try/catch` και είτε κλείστε το αρχείο είτε επιλέξτε νέο όνομα.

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

### Ορισμός δεδομένων σε επίπεδο φύλλου εργασίας

Για να γεμίσετε κελιά, χρησιμοποιήστε τη συλλογή `Cells` ενός φύλλου εργασίας:

```csharp
sheet.Cells["A1"].PutValue("Hello, world!");
sheet.Cells["B2"].PutValue(2024);
```

### Ορισμός προσαρμοσμένων ιδιοτήτων σε επίπεδο βιβλίου εργασίας

Αν χρειάζεστε μεταδεδομένα που ισχύουν για ολόκληρο το βιβλίο εργασίας (όπως φαίνεται στο Βήμα 3), συνεχίστε να χρησιμοποιείτε `workbook.CustomDocumentProperties`. Δεν υπάρχει ξεχωριστή συλλογή προσαρμοσμένων ιδιοτήτων σε επίπεδο φύλλου εργασίας στη Aspose.Cells.

## Συμβουλές επαγγελματιών

* **Performance tip:** Όταν δημιουργείτε μεγάλα βιβλία εργασίας, απενεργοποιήστε τον αυτόματο υπολογισμό (`workbook.Settings.CalculateFormula = false`) μέχρι να έχετε γεμίσει όλα τα δεδομένα.  
* **Memory tip:** Για πολύ μεγάλα αρχεία XLSB, εξετάστε τις streaming APIs (`Workbook.CreateStream`) ώστε να αποφύγετε τη φόρτωση ολόκληρου του αρχείου στη μνήμη.  
* **Compatibility tip:** Το XLSB υποστηρίζεται από Excel 2007 και μεταγενέστερες εκδόσεις. Αν χρειάζεται να υποστηρίξετε παλαιότερες εκδόσεις, μεταβείτε σε `SaveFormat.Xlsx`.

## Συμπέρασμα

Τώρα γνωρίζετε πώς να **δημιουργήσετε βιβλίο εργασίας excel**, **ορίσετε το όνομα του φύλλου εργασίας** και **εγγράψετε προσαρμοσμένα μεταδεδομένα** χρησιμοποιώντας την Aspose.Cells σε C#. Η πλήρης λύση δείχνει ένα καθαρό, επαναχρησιμοποιήσιμο μοτίβο που μπορείτε να επεκτείνετε για αναφορές πολλαπλών φύλλων, πλουσιότερα μεταδεδομένα ή εναλλακτικές μορφές εξόδου όπως XLSX ή CSV.

Στη συνέχεια, μπορείτε να εξερευνήσετε:

* **συμπλήρωση κελιών με δεδομένα** (`sheet.Cells["A1"].PutValue("Hello")`);
* **εφαρμογή στυλ** (`Style style = workbook.CreateStyle(); style.Font.Color = System.Drawing.Color.Blue;`);
* **εξαγωγή σε PDF** (`workbook.Save("report.pdf", SaveFormat.Pdf)`).

Αυτά τα θέματα βασίζονται άμεσα στις έννοιες που καλύφθηκαν εδώ και θα σας βοηθήσουν να δημιουργήσετε αξιόπιστες, αυτοματοποιημένες λύσεις Excel για οποιαδήποτε .NET εφαρμογή. Καλή προγραμματιστική!

## Τι Θα Πρέπει Να Μάθετε Στη Σύντομη Μελλοντική;

Τα παρακάτω tutorials καλύπτουν στενά σχετιζόμενα θέματα που επεκτείνουν τις τεχνικές που παρουσιάστηκαν σε αυτόν τον οδηγό. Κάθε πόρος περιλαμβάνει πλήρη λειτουργικά παραδείγματα κώδικα με βήμα‑βήμα εξηγήσεις για να σας βοηθήσουν να κατακτήσετε πρόσθετες λειτουργίες του API και να εξερευνήσετε εναλλακτικές προσεγγίσεις υλοποίησης στα δικά σας έργα.

- [Δημιουργία βιβλίου εργασίας Excel – Προσθήκη προσαρμοσμένων ιδιοτήτων και αποθήκευση ως XLSB](/cells/english/net/document-properties/create-excel-workbook-add-custom-properties-and-save-as-xlsb/)
- [Δημιουργία βιβλίου εργασίας Excel και εγγραφή δεδομένων σε C# – Πλήρης οδηγός βήμα‑βήμα](/cells/english/net/excel-workbook/create-excel-workbook-and-write-data-in-c-full-step-by-step/)
- [Δημιουργία βιβλίου εργασίας excel και προσθήκη ημερομηνίας στο φύλλο εργασίας σε C#](/cells/english/net/excel-workbook/create-excel-workbook-and-add-date-to-worksheet-in-c/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}