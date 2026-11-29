---
category: general
date: 2026-11-28
description: Ενσωματώστε γραμματοσειρές σε SVG χρησιμοποιώντας το Aspose.Cells για
  .NET και μάθετε πώς να εξάγετε το Excel σε PowerPoint, να αποθηκεύσετε το βιβλίο
  εργασίας ως SVG και να γεμίσετε το Excel από JSON σε C#.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- embed fonts in svg
- export excel to powerpoint
- save workbook as svg
- populate excel from json
language: el
lastmod: 2026-11-28
og_description: Ενσωματώστε γραμματοσειρές σε SVG με το Aspose.Cells για .NET, στη
  συνέχεια εξάγετε το Excel σε PowerPoint, αποθηκεύστε το βιβλίο εργασίας ως SVG και
  γεμίστε το Excel από JSON χρησιμοποιώντας C#.
og_image_alt: Screenshot showing an SVG file with embedded fonts generated from a
  C# workbook
og_title: Ενσωμάτωση γραμματοσειρών σε SVG και εξαγωγή Excel σε PowerPoint – Οδηγός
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
title: Ενσωμάτωση γραμματοσειρών σε SVG και εξαγωγή Excel σε PowerPoint με C#
url: /el/net/converting-excel-files-to-other-formats/embed-fonts-in-svg-and-export-excel-to-powerpoint-with-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Ενσωμάτωση γραμματοσειρών σε SVG και εξαγωγή Excel σε PowerPoint με C#

Αν χρειάζεστε να **ενσωματώσετε γραμματοσειρές σε SVG** ενώ εργάζεστε με αρχεία Excel σε C#, αυτός ο οδηγός σας παρουσιάζει μια πλήρη, ολοκληρωμένη λύση. Θα μάθετε επίσης πώς να **εξάγετε Excel σε PowerPoint**, **αποθηκεύσετε το βιβλίο εργασίας ως SVG**, και **συμπληρώσετε το Excel από JSON** χρησιμοποιώντας το Aspose.Cells for .NET.

Αυτά τα σενάρια είναι κοινά όταν δημιουργείτε πίνακες ελέγχου αναφορών, παράγετε εκτυπώσιμα γραφικά ή αυτοματοποιείτε παρουσιάσεις βασισμένες σε δεδομένα. Στο τέλος του tutorial θα έχετε τέσσερα εκτελέσιμα δείγματα κώδικα που μπορείτε να ενσωματώσετε σε οποιοδήποτε έργο .NET.

## Προαπαιτούμενα

- .NET 6.0 ή νεότερο (ο κώδικας λειτουργεί επίσης με .NET Framework 4.7+)
- Πακέτο NuGet Aspose.Cells for .NET (`Install-Package Aspose.Cells`)
- Βασική εξοικείωση με C# και σύνταξη JSON
- Ένα IDE όπως το Visual Studio 2022 (οποιοσδήποτε επεξεργαστής που υποστηρίζει αρχεία .cs λειτουργεί)

---

![Παράδειγμα ενσωμάτωσης γραμματοσειρών σε SVG](/images/embed-fonts-svg.png){: .align-center }

*Η παραπάνω εικόνα απεικονίζει ένα αρχείο SVG που περιέχει ενσωματωμένα δεδομένα γραμματοσειράς, εξασφαλίζοντας ότι το κείμενο αποδίδεται σωστά σε οποιαδήποτε συσκευή.*

## 1. Ενσωμάτωση γραμματοσειρών σε SVG με Aspose.Cells

Η ενσωμάτωση γραμματοσειρών εγγυάται ότι το SVG που δημιουργείτε φαίνεται ταυτόσημο σε κάθε πρόγραμμα περιήγησης, ακόμη και όταν η μηχανή-στόχος δεν διαθέτει την αρχική γραμματοσειρά. Το Aspose.Cells παρέχει δύο ιδιότητες στην `SvgSaveOptions` για να το επιτύχετε:

- `EmbedFonts` – περιλαμβάνει τα αρχεία γραμματοσειρών μέσα στο SVG.
- `FontVariationSelectors` – προσθέτει υποστήριξη επιλογέα παραλλαγής Unicode (χρήσιμο για σύνθετα σενάρια).

### Υλοποίηση βήμα‑βήμα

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

**Γιατί λειτουργεί:**  
`EmbedFonts` αντιγράφει τα αρχεία γραμματοσειρών που αναφέρονται από το βιβλίο εργασίας στην ενότητα `<defs>` του SVG. Όταν ένα πρόγραμμα περιήγησης φορτώνει το αρχείο, διαβάζει τις ενσωματωμένες ορισμούς `<font-face>` και αποδίδει το κείμενο ακριβώς όπως εμφανίζεται στο Excel. `FontVariationSelectors` εξασφαλίζει ότι οι χαρακτήρες που απαιτούν επιλογείς παραλλαγής Unicode (π.χ., emoji ή ορισμένα ασιατικά σενάρια) διατηρούνται.

**Κοινά προβλήματα**

- Το πηγαίο βιβλίο εργασίας πρέπει να χρησιμοποιεί μια γραμματοσειρά που είναι εγκατεστημένη στη μηχανή που εκτελεί τον κώδικα· διαφορετικά το Aspose δεν μπορεί να την ενσωματώσει.
- Τα μεγάλα αρχεία γραμματοσειρών αυξάνουν το μέγεθος του SVG. Χρησιμοποιήστε μόνο τις γραμματοσειρές που πραγματικά χρειάζεστε.

---

## 2. Αποθήκευση βιβλίου εργασίας ως SVG (χωρίς ενσωμάτωση γραμματοσειρών)

Μερικές φορές χρειάζεστε μόνο ένα ελαφρύ SVG και είστε πρόθυμοι να βασιστείτε στις εγκατεστημένες γραμματοσειρές του θεατή. Η ίδια κλάση `SvgSaveOptions` σας επιτρέπει να απενεργοποιήσετε την ενσωμάτωση.

### Παράδειγμα κώδικα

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

**Αποτέλεσμα:** Το παραγόμενο `Sample.svg` περιέχει απλά στοιχεία κειμένου που αναφέρονται στα αρχικά ονόματα οικογενειών γραμματοσειρών. Εάν ο θεατής δεν διαθέτει αυτές τις γραμματοσειρές, το κείμενο θα επιστρέψει στην προεπιλογή του συστήματος.

---

## 3. Εξαγωγή Excel σε PowerPoint διατηρώντας τα αντικείμενα OLE επεξεργάσιμα

Οι παρουσιάσεις PowerPoint συχνά χρειάζονται ενσωμάτωση γραφημάτων, πινάκων ή άλλων αντικειμένων OLE που παραμένουν επεξεργάσιμα μετά την εξαγωγή. Το `PresentationExportOptions` του Aspose.Cells παρέχει έναν μοναδικό διακόπτη για τη διατήρηση του περιεχομένου OLE.

### Υλοποίηση βήμα‑βήμα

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

**Εξήγηση:**  
Όταν το `ExportOleObjects` είναι `true`, κάθε αντικείμενο OLE από το φύλλο εργασίας μετατρέπεται σε ένα εγγενές σχήμα PowerPoint που διατηρεί το αρχικό ενσωματωμένο αρχείο. Οι χρήστες μπορούν να κάνουν διπλό κλικ στο σχήμα στο PowerPoint για να ανοίξουν το περιεχόμενο OLE στην εφαρμογή προέλευσής του (Word, Excel κ.λπ.) και να το επεξεργαστούν άμεσα.

**Συμβουλές**

- Επαληθεύστε ότι ο προορισμός προβολής PowerPoint υποστηρίζει επεξεργασία OLE (η επιτραπέζια έκδοση του PowerPoint το κάνει· ορισμένοι διαδικτυακοί προβολείς μπορεί να μην το υποστηρίζουν).
- Τα μεγάλα αντικείμενα OLE αυξάνουν το μέγεθος του PPTX· σκεφτείτε τη συμπίεση των εικόνων πριν την ενσωμάτωση.

---

## 4. Συμπλήρωση Excel από JSON χρησιμοποιώντας Smart Marker (master‑detail)

Το Smart Marker σας επιτρέπει να συγχωνεύσετε δεδομένα JSON, XML ή DataTable σε ένα πρότυπο Excel χωρίς να γράψετε κώδικα βρόχου. Η επιλογή `RepeatWorksheet` δημιουργεί ένα νέο φύλλο εργασίας για κάθε κύρια εγγραφή, κάτι που είναι ιδανικό για αναφορές master‑detail όπως παραγγελίες με γραμμές προϊόντων.

### Πλήρης περιγραφή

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

**Πώς λειτουργεί:**  
Το Smart Marker σαρώει το πρότυπο για σύμβολα κράτησης θέσης περικλεισμένα από `${}`. Όταν το `RepeatWorksheet` είναι `true`, ο επεξεργαστής κλωνοποιεί το φύλλο προτύπου για κάθε αντικείμενο JSON ανώτερου επιπέδου (κάθε παραγγελία). Μέσα σε κάθε κλωνοποιημένο φύλλο, ο πίνακας `Lines` επεκτείνεται σε έναν πίνακα, δημιουργώντας μια κλασική διάταξη master‑detail.

**Περιπτώσεις άκρων που πρέπει να ληφθούν υπόψη**

- Εάν η δομή JSON περιέχει τιμές null, το Smart Marker γράφει κενά κελιά· μπορείτε να προσαρμόσετε αυτή τη συμπεριφορά με το `sm.Options.NullValue`.
- Τα μεγάλα φορτία JSON μπορεί να προκαλέσουν υψηλή χρήση μνήμης· σκεφτείτε τη ροή δεδομένων ή την επεξεργασία σε παρτίδες.

---

## 5. Συνδυάζοντας όλα – ένα πλήρες παράδειγμα έργου

Παρακάτω υπάρχει μια ελάχιστη εφαρμογή κονσόλας που δείχνει όλα τα τέσσερα σενάρια σε ένα εκτελέσιμο. Μπορείτε να την εκτελέσετε αφού προσαρμόσετε τις διαδρομές αρχείων.



## Τι πρέπει να μάθετε στη συνέχεια;

Τα παρακάτω tutorials καλύπτουν στενά σχετιζόμενα θέματα που βασίζονται στις τεχνικές που παρουσιάζονται σε αυτόν τον οδηγό. Κάθε πόρος περιλαμβάνει πλήρη παραδείγματα κώδικα με βήμα‑βήμα εξηγήσεις για να σας βοηθήσει να κυριαρχήσετε σε πρόσθετες δυνατότητες API και να εξερευνήσετε εναλλακτικές προσεγγίσεις υλοποίησης στα δικά σας έργα.

- [Πώς να ενσωματώσετε γραμματοσειρές σε SVG κατά τη μετατροπή αρχείων Excel σε SVG και PowerPoint](/cells/english/net/converting-excel-files-to-other-formats/how-to-embed-fonts-in-svg-when-converting-excel-files-to-svg/)
- [Αποθήκευση βιβλίου εργασίας Excel ως PDF με προσαρμοσμένες γραμματοσειρές χρησιμοποιώντας Aspose.Cells for .NET](/cells/english/net/workbook-operations/save-excel-workbook-pdf-custom-fonts-aspose-cells-net/)
- [Ενσωμάτωση γραμματοσειρών σε HTML – Εξαγωγή βιβλίου εργασίας Excel σε HTML με Aspose.Cells](/cells/english/net/exporting-excel-to-html-with-advanced-options/embed-fonts-in-html-export-excel-workbook-to-html-with-aspos/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}