---
category: general
date: 2026-11-28
description: Μάθετε πώς να αφαιρέσετε το autofilter από τον πίνακα, να αντιγράψετε
  την περιοχή σε βιβλίο εργασίας, να εξάγετε γραφήματα στο PowerPoint και να αποθηκεύσετε
  το βιβλίο εργασίας ως pptx με πλήρη παραδείγματα κώδικα.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- remove autofilter from table
- copy range to workbook
- export charts to powerpoint
- save workbook as pptx
language: el
lastmod: 2026-11-28
og_description: Αφαιρέστε το αυτόματο φίλτρο από τον πίνακα, αντιγράψτε την περιοχή
  σε βιβλίο εργασίας, εξάγετε τα διαγράμματα στο PowerPoint και αποθηκεύστε το βιβλίο
  εργασίας ως pptx με σαφή, εκτελέσιμο κώδικα C#.
og_image_alt: Code editor showing removal of autofilter from table in a C# Aspose.Cells
  project
og_title: Αφαίρεση του αυτόματου φίλτρου από τον πίνακα και τις εξαγωγές του κύριου
  βιβλίου εργασίας σε C#
schemas:
- author: Aspose
  dateModified: '2026-11-28'
  description: Learn how to remove autofilter from table, copy range to workbook,
    export charts to Powerpoint, and save workbook as pptx with full code examples.
  headline: How to remove autofilter from table and handle advanced workbook tasks
    in C#
  type: TechArticle
tags:
- Aspose.Cells
- C#
- Excel automation
title: Πώς να αφαιρέσετε το autofilter από τον πίνακα και να διαχειριστείτε προχωρημένες
  εργασίες βιβλίου εργασίας σε C#
url: /el/net/advanced-features/how-to-remove-autofilter-from-table-and-handle-advanced-work/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Πώς να αφαιρέσετε το autofilter από πίνακα και να διαχειριστείτε προχωρημένες εργασίες βιβλίου εργασίας σε C#

Αν χρειάζεστε **να αφαιρέσετε το autofilter από πίνακα** σε ένα αρχείο Excel, αυτός ο οδηγός δείχνει τα ακριβή βήματα χρησιμοποιώντας το Aspose.Cells for .NET. Θα δείτε επίσης πώς να **αντιγράψετε περιοχή σε βιβλίο εργασίας**, **εξάγετε διαγράμματα σε PowerPoint**, και **αποθηκεύσετε το βιβλίο εργασίας ως pptx** διατηρώντας τα σχήματα επεξεργάσιμα. Ο πλήρης, εκτελέσιμος κώδικας περιλαμβάνεται ώστε να τον ενσωματώσετε στο έργο σας και να δείτε τα αποτελέσματα αμέσως.

Η προγραμματιστική εργασία με το Excel συχνά περιλαμβάνει πολλαπλές σχετικές ενέργειες—συγκεντρωτικούς πίνακες, διαγράμματα και επεξεργασία SmartMarker. Αυτό το εκπαιδευτικό υλικό καλύπτει τέσσερα κοινά σενάρια, εξηγεί γιατί κάθε βήμα είναι σημαντικό και αναδεικνύει ειδικές περιπτώσεις που μπορεί να συναντήσετε σε πραγματικές γραμμές αυτοματοποίησης.

## Προαπαιτούμενα

- .NET 6.0 ή νεότερο (ο κώδικας λειτουργεί επίσης με .NET Framework 4.7+)
- Aspose.Cells for .NET (έκδοση 25.11 ή νεότερη για χρήση του `ExportEditableTextBoxes`)
- Βασική εξοικείωση με C# και Visual Studio ή το προτιμώμενο IDE σας
- Δείγμα βιβλίων εργασίας τοποθετημένα σε φάκελο που ελέγχετε (αντικαταστήστε το `YOUR_DIRECTORY` με την πραγματική διαδρομή σας)

---

## Πώς να αφαιρέσετε το autofilter από πίνακα

Η πρώτη εργασία είναι να καθαρίσετε το AutoFilter που ένας χρήστης μπορεί να έχει εφαρμόσει σε έναν πίνακα Excel. Η αφαίρεσή του διασφαλίζει ότι οι επόμενες διαδικασίες (π.χ., εξαγωγή δεδομένων ή SmartMarker) λειτουργούν με το πλήρες σύνολο δεδομένων.

```csharp
using Aspose.Cells;

// Load the workbook that contains the table
Workbook wb = new Workbook("YOUR_DIRECTORY/ChartAndShapes.xlsx");

// Access the first worksheet and its first table
Worksheet ws = wb.Worksheets[0];
Table table = ws.Tables[0];

// Clear the AutoFilter by setting the property to null
table.AutoFilter = null;

// Save the workbook (optional, to verify the change)
wb.Save("YOUR_DIRECTORY/NoAutoFilter.xlsx");
```

**Γιατί αυτό λειτουργεί:**  
`Table.AutoFilter` περιέχει τον ορισμό του φίλτρου. Ορίζοντάς το σε `null` αφαιρεί το φίλτρο εντελώς, όχι μόνο τις ορατές γραμμές. Η δομή του πίνακα παραμένει αμετάβλητη, ώστε τυχόν τύποι ή αναφορές να συνεχίσουν να λειτουργούν.

**Κοινό λάθος:**  
Αν καλέσετε `table.AutoFilter.Clear()` αντί να ορίσετε την ιδιότητα σε `null`, η διεπαφή του φίλτρου εξαφανίζεται αλλά το υποκείμενο αντικείμενο φίλτρου παραμένει, κάτι που μπορεί ακόμη να επηρεάσει μεταγενέστερες λειτουργίες. Πάντα να αναθέτετε `null` για πλήρη εκκαθάριση.

---

## Πώς να αντιγράψετε περιοχή σε βιβλίο εργασίας διατηρώντας έναν συγκεντρωτικό πίνακα

Η αντιγραφή μιας περιοχής που περιέχει συγκεντρωτικό πίνακα μπορεί να είναι δύσκολη επειδή η κρυφή μνήμη του pivot πρέπει να παραμείνει συνδεδεμένη με τα δεδομένα προέλευσης. Το Aspose.Cells το διαχειρίζεται με μία κλήση `CopyRange` που διατηρεί την ακεραιότητα του συγκεντρωτικού πίνακα.

```csharp
using Aspose.Cells;

// Load the source workbook that holds the pivot table
Workbook srcWb = new Workbook("YOUR_DIRECTORY/Source.xlsx");

// Define the range that includes the pivot table (e.g., A1:G20)
Worksheet srcSheet = srcWb.Worksheets[0];
Range srcRange = srcSheet.Cells.CreateRange("A1:G20");

// Create a fresh workbook for the destination
Workbook dstWb = new Workbook();
Worksheet dstSheet = dstWb.Worksheets[0];

// Copy the range; the last parameter 'true' copies all objects, including the pivot
dstSheet.Cells.CopyRange(srcRange, 0, 0, true);

// Save the destination workbook
dstWb.Save("YOUR_DIRECTORY/CopyWithPivot.xlsx");
```

**Γιατί η σημαία `true` είναι σημαντική:**  
Όταν το `CopyRange` λαμβάνει `true` για το `copyStyle`, αντιγράφει επίσης ενσωματωμένα αντικείμενα όπως συγκεντρωτικούς πίνακες, διαγράμματα και εικόνες. Η παράλειψή του θα δημιουργούσε μια στατική αντιγραφή χωρίς τη λειτουργικότητα του pivot.

**Περίπτωση άκρης:**  
Αν το βιβλίο εργασίας προέλευσης χρησιμοποιεί εξωτερικές συνδέσεις δεδομένων για το pivot, βεβαιωθείτε ότι ο προορισμός έχει πρόσβαση στην ίδια πηγή δεδομένων· διαφορετικά το pivot θα εμφανίσει σφάλματα `#REF!`.

---

## Πώς να εξάγετε διαγράμματα σε PowerPoint και να διατηρήσετε τα σχήματα επεξεργάσιμα

Η εξαγωγή ενός φύλλου εργασίας που περιέχει διαγράμματα, πλαίσια κειμένου ή άλλα σχήματα σε PowerPoint μπορεί να γίνει με μία κλήση. Ορίζοντας το `ExportEditableTextBoxes` κάνει το παραγόμενο PPTX επεξεργάσιμο, κάτι που είναι απαραίτητο για μετέπειτα προσαρμογές σχεδίου.

```csharp
using Aspose.Cells;
using Aspose.Cells.Rendering;

// Load the workbook with charts and shapes
Workbook wb = new Workbook("YOUR_DIRECTORY/ChartAndShapes.xlsx");

// Configure export options to keep text boxes editable (available from v25.11)
PresentationExportOptions pptOptions = new PresentationExportOptions
{
    ExportEditableTextBoxes = true
};

// Export the first worksheet as an editable PowerPoint file
wb.Save("YOUR_DIRECTORY/EditableShapes.pptx", SaveFormat.Pptx, pptOptions);
```

**Γιατί χρειάζεστε το `ExportEditableTextBoxes`:**  
Από προεπιλογή, το Aspose.Cells μετατρέπει τα πλαίσια κειμένου σε εικόνες, κλειδώνοντας το περιεχόμενο. Η ενεργοποίηση της σημαίας διατηρεί τα αρχικά αντικείμενα σχεδίασης του Office, επιτρέποντας στους τελικούς χρήστες να επεξεργαστούν το κείμενο απευθείας στο PowerPoint.

**Συμβουλή:**  
Αν έχετε πολλά φύλλα εργασίας για εξαγωγή, επαναλάβετε πάνω από το `wb.Worksheets` και καλέστε το `Save` με μοναδικό όνομα αρχείου για κάθε φύλλο.

---

## Πώς να αποθηκεύσετε βιβλίο εργασίας ως pptx με πλήρη πιστότητα

Η αποθήκευση ολόκληρου βιβλίου εργασίας ως αρχείο PPTX είναι χρήσιμη για γρήγορες παρουσιάσεις. Το ίδιο αντικείμενο `PresentationExportOptions` που χρησιμοποιείται για επεξεργάσιμα σχήματα ελέγχει επίσης τη συνολική πιστότητα της μετατροπής.

```csharp
using Aspose.Cells;
using Aspose.Cells.Rendering;

// Load the source workbook
Workbook wb = new Workbook("YOUR_DIRECTORY/ChartAndShapes.xlsx");

// Use the same options to keep shapes editable
PresentationExportOptions options = new PresentationExportOptions
{
    ExportEditableTextBoxes = true
};

// Save the workbook as PPTX (each worksheet becomes a slide)
wb.Save("YOUR_DIRECTORY/WorkbookAsPresentation.pptx", SaveFormat.Pptx, options);
```

**Αποτέλεσμα:**  
Κάθε φύλλο εργασίας εμφανίζεται ως ξεχωριστή διαφάνεια. Διαγράμματα, πίνακες και σχήματα διατηρούν την αρχική μορφοποίηση, και τυχόν πλαίσια κειμένου παραμένουν επεξεργάσιμα χάρη στο `ExportEditableTextBoxes`.

**Πότε να το χρησιμοποιήσετε:**  
- Δημιουργία παρουσιάσεων από χρηματοοικονομικά μοντέλα αυτόματα  
- Δημιουργία παρουσιάσεων αναφορών χωρίς χειροκίνητη αντιγραφή‑επικόλληση  

---

## Bonus: Smart Marker – εξαγωγή πίνακα JSON ως τιμή ενός μόνο κελιού

Μερικές φορές χρειάζεται να ενσωματώσετε ένα JSON payload απευθείας σε ένα κελί για επεξεργασία σε επόμενο στάδιο. Η νέα σημαία `ArrayAsSingle` αντιμετωπίζει ολόκληρο τον πίνακα JSON ως τιμή ενός κελιού αντί να τον επεκτείνει σε πολλές γραμμές.

```csharp
using Aspose.Cells;
using Aspose.Cells.SmartMarker;

// Prepare JSON data (array of objects)
string json = "[{'Name':'John','Age':30},{'Name':'Anna','Age':28}]";

// Create a new workbook that will host the result
Workbook smartWb = new Workbook();
Worksheet smartSheet = smartWb.Worksheets[0];

// Initialise the SmartMarker processor
SmartMarkerProcessor smProcessor = new SmartMarkerProcessor(smartWb)
{
    Options = { ArrayAsSingle = true }   // Treat the whole array as one cell
};

// Process a template workbook (you can create a template with a Smart Marker placeholder)
smProcessor.Process("YOUR_DIRECTORY/Template.xlsx", json);

// Save the processed workbook
smartWb.Save("YOUR_DIRECTORY/SmartMarkerResult.xlsx");
```

**Γιατί το `ArrayAsSingle` είναι χρήσιμο:**  
Χωρίς αυτή τη σημαία, το Aspose.Cells θα επεκτείνει τον πίνακα JSON σε πολλές γραμμές, κάτι που μπορεί να μην είναι επιθυμητό όταν χρειάζεστε μόνο τη γυμνή συμβολοσειρά JSON για κλήσεις API ή καταγραφή.

**Επαλήθευση:**  
Ανοίξτε το `SmartMarkerResult.xlsx` και θα δείτε τη συμβολοσειρά JSON να εμφανίζεται στο κελί όπου τοποθετήθηκε ο placeholder του Smart Marker.

---

## Αναμενόμενο αποτέλεσμα και επαλήθευση

| Βήμα | Αναμενόμενο αρχείο | Τι να επαληθεύσετε |
|------|--------------------|---------------------|
| Αφαίρεση autofilter | `NoAutoFilter.xlsx` | Χωρίς αναπτυσσόμενα μενού φίλτρου στον πίνακα· όλες οι γραμμές ορατές |
| Αντιγραφή περιοχής | `CopyWithPivot.xlsx` | Ο συγκεντρωτικός πίνακας λειτουργεί και αντανακλά τα ίδια δεδομένα προέλευσης |
| Εξαγωγή διαγραμμάτων | `EditableShapes.pptx` | Ανοίξτε στο PowerPoint → τα πλαίσια κειμένου είναι επιλέξιμα και επεξεργάσιμα |
| Αποθήκευση ως PPTX | `WorkbookAsPresentation.pptx` | Κάθε φύλλο εργασίας εμφανίζεται ως διαφάνεια· τα διαγράμματα διατηρούν τη μορφοποίηση |
| Smart Marker | `SmartMarkerResult.xlsx` | Το κελί περιέχει ολόκληρη τη συμβολοσειρά του πίνακα JSON |

---

## Συμπέρασμα

Τώρα ξέρετε πώς να **αφαιρέσετε το autofilter από πίνακα**, **αντιγράψετε περιοχή σε βιβλίο εργασίας**, **εξάγετε διαγράμματα σε PowerPoint**, και **αποθηκεύσετε το βιβλίο εργασίας ως pptx** χρησιμοποιώντας το Aspose.Cells for .NET. Αυτά τα αποσπάσματα καλύπτουν τις πιο συνηθισμένες ειδικές περιπτώσεις—διατήρηση συγκεντρωτικών πινάκων, διατήρηση επεξεργάσιμων πλαισίων κειμένου, και διαχείριση πινάκων JSON ως τιμές ενός κελιού—ώστε να τα ενσωματώσετε σε μεγαλύτερες ροές αυτοματοποίησης με σιγουριά.

**Επόμενα βήματα**

- Εξερευνήστε πρόσθετες επιλογές `PresentationExportOptions` όπως `ExportChartAsImage` εάν χρειάζεστε ραστερισμένα διαγράμματα.  
- Συνδυάστε τη λογική `copy range` με το `SmartMarker` για να δημιουργήσετε προτύπωση αναφορών που περιλαμβάνουν συγκεντρωτικούς πίνακες.  
- Πειραματιστείτε με τις υπερφορτώσεις `Workbook.Save` για άμεση εξαγωγή σε PDF ή HTML για αναφορές πολλαπλών μορφών.

Μη διστάσετε να προσαρμόσετε τις διαδρομές, τους δείκτες φύλλων εργασίας και τα JSON payloads ώστε να ταιριάζουν με το περιβάλλον σας. Καλή προγραμματιστική!

## Τι Θα Πρέπει Να Μάθετε Στη Σύντομη Μελλοντική

Τα παρακάτω εκπαιδευτικά υλικά καλύπτουν στενά συναφή θέματα που επεκτείνουν τις τεχνικές που παρουσιάστηκαν σε αυτόν τον οδηγό. Κάθε πόρος περιλαμβάνει πλήρη παραδείγματα κώδικα με βήμα‑βήμα εξηγήσεις για να σας βοηθήσει να κυριαρχήσετε σε πρόσθετες δυνατότητες API και να εξερευνήσετε εναλλακτικές προσεγγίσεις υλοποίησης στα δικά σας έργα.

- [Πώς να αφαιρέσετε το autofilter από πίνακα στο Excel χρησιμοποιώντας Java](/cells/english/java/spreadsheet-automation/how-to-remove-autofilter-from-table-in-excel-using-java/)
- [Πώς να αντιγράψετε περιοχή από Excel και να την εξάγετε σε PowerPoint χρησιμοποιώντας Java](/cells/english/java/integration-interoperability/how-to-copy-range-from-excel-and-export-it-to-powerpoint-usi/)
- [Πώς να αποθηκεύσετε PPTX από Excel – Πλήρης Οδηγός για Εξαγωγή Φύλλου Excel σε PowerPoint](/cells/english/java/integration-interoperability/how-to-save-pptx-from-excel-complete-guide-to-export-excel-s/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}