---
category: general
date: 2026-11-28
description: Πώς να εξάγετε txt από το Excel με το Aspose.Cells. Μάθετε πώς να ορίζετε
  σημαντικά ψηφία, να διατηρείτε τα σημαντικά ψηφία και να αποθηκεύετε το βιβλίο εργασίας
  ως txt σε λίγα βήματα.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to export txt
- set significant digits
- keep significant digits
- export excel to txt
- save workbook as txt
language: el
lastmod: 2026-11-28
og_description: Πώς να εξάγετε txt από το Excel χρησιμοποιώντας το Aspose.Cells. Αυτός
  ο οδηγός σας δείχνει πώς να ορίσετε σημαντικά ψηφία, να διατηρήσετε τα σημαντικά
  ψηφία και να αποθηκεύσετε το βιβλίο εργασίας ως txt αποδοτικά.
og_image_alt: Screenshot of Java code that demonstrates how to export txt from Excel
  while preserving significant digits
og_title: Πώς να εξάγετε txt από το Excel με Java – πλήρης οδηγός βήμα‑βήμα
schemas:
- author: Aspose
  dateModified: '2026-11-28'
  description: How to export txt from Excel with Aspose.Cells. Learn to set significant
    digits, keep significant digits, and save workbook as txt in a few steps.
  headline: How to export txt from Excel using Java and Aspose.Cells
  type: TechArticle
- description: How to export txt from Excel with Aspose.Cells. Learn to set significant
    digits, keep significant digits, and save workbook as txt in a few steps.
  name: How to export txt from Excel using Java and Aspose.Cells
  steps:
  - name: Expected output
    text: 'After execution, open `output/SigDigits.txt`. You should see:'
  - name: Exporting an entire range
    text: If you need to **export excel to txt** for a specific range rather than
      the whole sheet, set the `setRange` property on `TxtSaveOptions`.
  - name: Using a custom delimiter
    text: 'By default Aspose.Cells separates columns with a tab character. To change
      the delimiter (e.g., to a comma), use:'
  - name: Handling empty cells
    text: 'Empty cells are written as empty strings. If you prefer a placeholder such
      as `NULL`, configure:'
  - name: Large workbooks
    text: 'When dealing with worksheets that contain millions of rows, enable streaming
      to reduce memory consumption:'
  type: HowTo
tags:
- Aspose.Cells
- Java
- TXT export
- Excel automation
title: Πώς να εξάγετε txt από το Excel χρησιμοποιώντας Java και Aspose.Cells
url: /el/java/excel-import-export/how-to-export-txt-from-excel-using-java-and-aspose-cells/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Πώς να εξάγετε txt από το Excel χρησιμοποιώντας Java και Aspose.Cells

Αν χρειάζεστε **πώς να εξάγετε txt** από ένα βιβλίο εργασίας Excel, αυτός ο οδηγός παρέχει μια πλήρη λύση. Θα δείτε πώς να ορίσετε σημαντικά ψηφία, να διατηρήσετε τα σημαντικά ψηφία και, τέλος, να αποθηκεύσετε το βιβλίο εργασίας ως txt με λίγες μόνο γραμμές κώδικα Java.

Η εξαγωγή δεδομένων σε αρχεία απλού κειμένου είναι συχνή απαίτηση για pipelines δεδομένων, παλαιά συστήματα ή απλές αναφορές. Το παρακάτω παράδειγμα χρησιμοποιεί τη βιβλιοθήκη Aspose.Cells for Java, η οποία προσφέρει λεπτομερή έλεγχο της διαδικασίας μετατροπής σε TXT. Στο τέλος αυτού του tutorial θα έχετε ένα εκτελέσιμο πρόγραμμα που δημιουργεί ένα αρχείο Excel, μορφοποιεί αριθμητικές τιμές με συγκεκριμένο αριθμό σημαντικών ψηφίων και γράφει το αποτέλεσμα σε αρχείο TXT.

## Προαπαιτούμενα

Πριν ξεκινήσετε, βεβαιωθείτε ότι έχετε:

* Java Development Kit 17 (ή νεότερο) εγκατεστημένο.
* Maven ή Gradle για διαχείριση εξαρτήσεων.
* Ένα ενεργό license του Aspose.Cells for Java (μια δωρεάν δοκιμή λειτουργεί για αξιολόγηση).
* Βασική εξοικείωση με τη σύνταξη της Java και τη δομή έργου Maven.

## Βήμα 1: Ρύθμιση του έργου Maven

Δημιουργήστε ένα νέο έργο Maven ή προσθέστε την εξάρτηση Aspose.Cells σε ένα υπάρχον.

```xml
<!-- pom.xml snippet -->
<dependencies>
    <dependency>
        <groupId>com.aspose</groupId>
        <artifactId>aspose-cells</artifactId>
        <version>24.10</version> <!-- Use the latest stable version -->
    </dependency>
</dependencies>
```

Η προσθήκη της εξάρτησης κατεβάζει τη βιβλιοθήκη και τα μεταβατικά JAR, ώστε να μπορείτε να χρησιμοποιήσετε το API χωρίς χειροκίνητη διαχείριση αρχείων JAR.

## Βήμα 2: Δημιουργία βιβλίου εργασίας και εγγραφή μικρής αριθμητικής τιμής

Το πρώτο μπλοκ κώδικα δημιουργεί ένα νέο αντικείμενο `Workbook`, προσπελαύνει το προεπιλεγμένο φύλλο εργασίας και τοποθετεί έναν μικρό αριθμό στο κελί **A1**. Αυτή η τιμή θα δείξει πώς η επιλογή **set significant digits** επηρεάζει την έξοδο.

```java
import com.aspose.cells.*;

public class TxtExportDemo {
    public static void main(String[] args) throws Exception {
        // Create a new workbook and get the first worksheet
        Workbook workbook = new Workbook();
        Worksheet sheet = workbook.getWorksheets().get(0);

        // Put a small numeric value into cell A1
        Cell cell = sheet.getCells().get("A1");
        cell.putValue(0.000123456789);
```

Η μέθοδος `putValue` αποθηκεύει τον ακατέργαστο αριθμό double‑precision. Σε αυτό το σημείο το βιβλίο εργασίας βρίσκεται μόνο στη μνήμη.

## Βήμα 3: Διαμόρφωση επιλογών αποθήκευσης TXT για διατήρηση σημαντικών ψηφίων

Το Aspose.Cells παρέχει την κλάση `TxtSaveOptions`, η οποία σας επιτρέπει να ελέγχετε πώς γράφονται οι αριθμοί σε αρχείο απλού κειμένου. Η μέθοδος `setSignificantDigitsCount` λέει στον εξαγωγέα να **keep significant digits** αντί να χρησιμοποιεί σταθερή μορφή δεκαδικού.

```java
        // Configure TXT save options
        TxtSaveOptions txtOptions = new TxtSaveOptions();
        // Retain 5 significant digits when exporting
        txtOptions.setSignificantDigitsCount(5); // keep significant digits
```

Ορίζοντας την τιμή σε `5` σημαίνει ότι η έξοδος θα περιέχει τα πρώτα πέντε μη‑μηδενικά ψηφία της αρχικής τιμής, ανεξάρτητα από το μέγεθός της. Αυτό αποτελεί τον πυρήνα της απαίτησης **export excel to txt** όταν η ακρίβεια είναι σημαντική.

## Βήμα 4: Αποθήκευση του βιβλίου εργασίας ως txt με τις ρυθμισμένες επιλογές

Τώρα καλείτε τη μέθοδο `save`, περνώντας το επιθυμητό μονοπάτι αρχείου και το αντικείμενο `TxtSaveOptions`. Αυτό το βήμα ολοκληρώνει τη λειτουργία **save workbook as txt**.

```java
        // Save the workbook as a TXT file
        String outputPath = "output/SigDigits.txt";
        workbook.save(outputPath, txtOptions);
    }
}
```

Η εκτέλεση του προγράμματος δημιουργεί ένα αρχείο με όνομα `SigDigits.txt` στον φάκελο `output`. Το αρχείο περιέχει μία μόνο γραμμή:

```
0.00012346
```

Παρατηρήστε ότι ο αριθμός στρογγυλοποιείται σε πέντε σημαντικά ψηφία (`12346`), που ταιριάζει με τη ρύθμιση του **βήματος 3**. Αν αλλάξετε το `setSignificantDigitsCount` σε `3`, το αρχείο θα περιείχε `0.000123`.

## Πλήρες λειτουργικό παράδειγμα

Παρακάτω βρίσκεται το πλήρες αρχείο πηγαίου κώδικα Java, έτοιμο για μεταγλώττιση και εκτέλεση. Δεν απαιτείται επιπλέον κώδικας.

```java
import com.aspose.cells.*;

public class TxtExportDemo {
    public static void main(String[] args) throws Exception {
        // Step 1: Create a new workbook and access the first worksheet
        Workbook workbook = new Workbook();
        Worksheet sheet = workbook.getWorksheets().get(0);

        // Step 2: Put a small numeric value into cell A1
        Cell cell = sheet.getCells().get("A1");
        cell.putValue(0.000123456789);

        // Step 3: Configure TXT save options to keep a specific number of significant digits
        TxtSaveOptions txtOptions = new TxtSaveOptions();
        txtOptions.setSignificantDigitsCount(5); // retain 5 significant digits

        // Step 4: Save the workbook as a TXT file using the configured options
        workbook.save("output/SigDigits.txt", txtOptions);
    }
}
```

### Αναμενόμενη έξοδος

Μετά την εκτέλεση, ανοίξτε το `output/SigDigits.txt`. Θα πρέπει να δείτε:

```
0.00012346
```

Το αρχείο περιέχει την αριθμητική τιμή μορφοποιημένη με ακριβώς πέντε σημαντικά ψηφία, αποδεικνύοντας ότι η λειτουργία **set significant digits** λειτουργεί όπως προβλέπεται.

## Γιατί να χρησιμοποιείτε σημαντικά ψηφία αντί για σταθερά δεκαδικά;

* **Ακεραιότητα δεδομένων** – Ορισμένα επιστημονικά ή χρηματοοικονομικά σύνολα δεδομένων απαιτούν την ίδια σχετική ακρίβεια σε πολλές τάξεις μεγέθους. Τα σταθερά δεκαδικά μπορούν είτε να κόψουν σημαντικές πληροφορίες είτε να προσθέσουν περιττά μηδενικά.
* **Συμβατότητα** – Τα παλαιά συστήματα που καταναλώνουν απλό κείμενο συχνά αναμένουν αριθμούς σε επιστημονική σημειογραφία ή με συγκεκριμένη ακρίβεια. Ο έλεγχος των σημαντικών ψηφίων σας επιτρέπει να ικανοποιήσετε αυτές τις απαιτήσεις χωρίς μετα-επεξεργασία.
* **Αναγνωσιμότητα** – Όταν παρουσιάζετε δεδομένα σε τελικούς χρήστες, λιγότερα αλλά ουσιαστικά ψηφία βελτιώνουν την σαφήνεια.

## Συνηθισμένες παραλλαγές και ειδικές περιπτώσεις

### Εξαγωγή ολόκληρης περιοχής

Αν χρειάζεστε **export excel to txt** για συγκεκριμένη περιοχή αντί για ολόκληρο το φύλλο, ορίστε την ιδιότητα `setRange` στο `TxtSaveOptions`.

```java
txtOptions.setRange("A1:B10"); // only export cells A1 through B10
```

### Χρήση προσαρμοσμένου διαχωριστικού

Από προεπιλογή, το Aspose.Cells διαχωρίζει τις στήλες με χαρακτήρα tab. Για να αλλάξετε το διαχωριστικό (π.χ., σε κόμμα), χρησιμοποιήστε:

```java
txtOptions.setSeparator(',');
```

### Διαχείριση κενών κελιών

Τα κενά κελιά γράφονται ως κενές συμβολοσειρές. Αν προτιμάτε έναν placeholder όπως `NULL`, διαμορφώστε:

```java
txtOptions.setEmptyCellString("NULL");
```

### Μεγάλα βιβλία εργασίας

Όταν εργάζεστε με φύλλα που περιέχουν εκατομμύρια γραμμές, ενεργοποιήστε το streaming για μείωση της κατανάλωσης μνήμης:

```java
txtOptions.setEnableMemoryOptimization(true);
```

## Pro tips

* **Reuse the same `TxtSaveOptions`** object for multiple saves if the formatting rules stay constant. This avoids repeated object creation.
* **Validate the output** by reading the generated TXT file back into a `BufferedReader` and checking the number of digits. Automated tests help guarantee that the **keep significant digits** setting never regresses.
* **License placement** – Put your Aspose.Cells license file (`Aspose.Total.lic`) in the classpath root. Call `License license = new License(); license.setLicense("Aspose.Total.lic");` before creating the workbook to avoid evaluation watermarks.

## Συμπέρασμα

Τώρα γνωρίζετε **πώς να εξάγετε txt** από ένα βιβλίο εργασίας Excel χρησιμοποιώντας Java και Aspose.Cells, πώς να **set significant digits**, πώς να **keep significant digits** στο εξαγόμενο αρχείο, και πώς να **save workbook as txt** με πλήρη έλεγχο της μορφής εξόδου. Αυτή η προσέγγιση λειτουργεί τόσο για παραδείγματα ενός κελιού όσο και για μεγάλα σύνολα δεδομένων, και σας δίνει την ευελιξία να προσαρμόσετε τη διαδικασία εξαγωγής σε ποικίλα downstream συστήματα.

Στη συνέχεια, εξερευνήστε σχετικά θέματα όπως **export excel to csv**, **convert Excel to JSON with Aspose.Cells**, ή **apply custom number formats before export**. Κάθε ένα από αυτά βασίζεται στην ίδια επιφάνεια API και μπορεί να βελτιώσει περαιτέρω τις ροές ανταλλαγής δεδομένων σας.

Μη διστάσετε να πειραματιστείτε με διαφορετικούς αριθμούς ψηφίων, διαχωριστικά και επιλογές περιοχής για να ταιριάξετε ακριβώς τις απαιτήσεις του έργου σας. Καλή προγραμματιστική εμπειρία!

## Τι πρέπει να μάθετε στη συνέχεια;

Τα παρακάτω tutorials καλύπτουν στενά σχετιζόμενα θέματα που επεκτείνουν τις τεχνικές που παρουσιάστηκαν σε αυτόν τον οδηγό. Κάθε πόρος περιλαμβάνει πλήρη παραδείγματα κώδικα με βήμα‑βήμα εξηγήσεις για να σας βοηθήσουν να κυριαρχήσετε επιπλέον δυνατότητες του API και να εξερευνήσετε εναλλακτικές προσεγγίσεις υλοποίησης στα δικά σας έργα.

- [Save Excel as txt – Complete C# Guide to Export Numbers with Significant Digits](/cells/english/net/converting-excel-files-to-other-formats/save-excel-as-txt-complete-c-guide-to-export-numbers-with-si/)
- [How to export Excel to TXT with limited significant digits using Java](/cells/english/java/excel-import-export/how-to-export-excel-to-txt-with-limited-significant-digits-u/)
- [Set Custom Cell Separator – Export Excel Table to TXT](/cells/english/java/excel-import-export/set-custom-cell-separator-export-excel-table-to-txt/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}