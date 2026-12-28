---
category: general
date: 2026-12-28
description: Πώς να αντιγράψετε περιοχή σε Java με το Aspose.Cells. Μάθετε πώς να
  εξάγετε επιλεγμένα κελιά, να αντιγράψετε κελιά Excel και να αντιγράψετε δεδομένα
  φύλλου εργασίας μεταξύ βιβλίων εργασίας.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to copy range
- export selected cells
- copy excel cells
- copy range between workbooks
- duplicate worksheet data
language: el
lastmod: 2026-12-28
og_description: Πώς να αντιγράψετε περιοχή σε Java με το Aspose.Cells. Αυτός ο οδηγός
  σας δείχνει πώς να εξάγετε επιλεγμένα κελιά, να αντιγράψετε κελιά Excel και να αντιγράψετε
  δεδομένα φύλλων εργασίας μεταξύ βιβλίων εργασίας.
og_image_alt: Screenshot of Java code that copies a range of cells between Excel workbooks
og_title: Πώς να αντιγράψετε περιοχή σε Java – πλήρες σεμινάριο Aspose.Cells
schemas:
- author: Aspose
  dateModified: '2026-12-28'
  description: How to copy range in Java with Aspose.Cells. Learn to export selected
    cells, copy excel cells, and duplicate worksheet data between workbooks.
  headline: How to copy range in Java using Aspose.Cells – step‑by‑step guide
  type: TechArticle
- description: How to copy range in Java with Aspose.Cells. Learn to export selected
    cells, copy excel cells, and duplicate worksheet data between workbooks.
  name: How to copy range in Java using Aspose.Cells – step‑by‑step guide
  steps:
  - name: Load the source workbook
    text: '```java import com.aspose.cells.*;'
  - name: Define the range you want to export selected cells
    text: '```java private static Range getSourceRange(Workbook source, String address)
      { // Access the first worksheet (index 0) – adjust if you need a different sheet.
      Worksheet sheet = source.getWorksheets().get(0); // Create a Range object that
      covers the address you specify. return sheet.getCells().create'
  - name: Copy the range to a new workbook
    text: '```java private static Workbook copyRangeToNewWorkbook(Range sourceRange)
      throws Exception { // Create an empty workbook that will receive the copied
      data. Workbook dest = new Workbook(); // Add a new worksheet named "Copy". The
      default sheet can be removed if you prefer. Worksheet destSheet = dest.'
  - name: Save the destination workbook
    text: '```java private static void saveDestination(Workbook dest, String outPath)
      throws Exception { // Saves the workbook in XLSX format. You can change the
      format by using a different extension. dest.save(outPath); } ```'
  - name: Full working example
    text: 'Putting the pieces together yields a concise program that demonstrates
      **copy range between workbooks**:'
  - name: Copying merged cells
    text: Merged cells are part of the range metadata. The `copyRange` call automatically
      reproduces the merge information. If you later need to unmerge them, call `destSheet.getCells().unmerge()`
      on the relevant area.
  - name: Preserving conditional formatting
    text: Conditional formatting rules attached to the source range travel with the
      copy operation. No extra code is required, but be aware that rules referencing
      external ranges may need adjustment after the copy.
  - name: Working with large files
    text: 'When copying ranges from workbooks larger than 100 MB, consider enabling
      **memory‑optimized loading**:'
  - name: Copying between different file formats
    text: Aspose.Cells supports XLS, XLSX, CSV, and ODS. The same code works; just
      change the file extensions in the `save` call. For CSV output, use `dest.save("out.csv",
      SaveFormat.CSV);`.
  type: HowTo
- questions:
  - answer: '`copyRange` works on a single worksheet at a time. To copy across sheets,
      repeat the process for each sheet and adjust the destination address accordingly.'
    question: Can I copy a range that spans multiple worksheets?
  - answer: The `copyRange` method overwrites any existing cells in the target area.
      If you need to preserve existing data, choose a destination address that does
      not intersect with populated cells.
    question: What if the destination workbook already contains data?
  - answer: 'Charts are not copied by `copyRange`. To duplicate charts, you must copy
      the entire worksheet (`sourceWorksheet.copy(destinationWorksheet)`) or recreate
      the chart programmatically. ## Recap You now know **how to copy range** in Java
      with Aspose.Cells, how to **export selected cells**, how to **copy '
    question: Does this approach keep chart objects linked to the copied cells?
  type: FAQPage
tags:
- Aspose.Cells
- Java
- Excel automation
title: Πώς να αντιγράψετε περιοχή σε Java χρησιμοποιώντας το Aspose.Cells – οδηγός
  βήμα‑προς‑βήμα
url: /el/java/range-management/how-to-copy-range-in-java-using-aspose-cells-step-by-step-gu/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Πώς να αντιγράψετε περιοχή σε Java χρησιμοποιώντας Aspose.Cells – οδηγός βήμα‑βήμα

Αν χρειάζεστε **πώς να αντιγράψετε περιοχή** σε μια εφαρμογή Java, αυτό το tutorial παρέχει μια έτοιμη προς εκτέλεση λύση. Θα δείτε πώς να εξάγετε επιλεγμένα κελιά από ένα βιβλίο εργασίας, να αντιγράψετε excel κελιά σε άλλο αρχείο και να διατηρήσετε τους τύπους και τη μορφοποίηση ανέπαφους.

Το παράδειγμα λειτουργεί με Aspose.Cells for Java 23.12, την πιο πρόσφατη σταθερή έκδοση. Δεν απαιτούνται πρόσθετες βιβλιοθήκες τρίτων, και ο κώδικας εκτελείται σε οποιοδήποτε περιβάλλον Java 11+.

## Προαπαιτούμενα

Πριν ξεκινήσετε, βεβαιωθείτε ότι έχετε:

* Java 11 ή νεότερη εγκατεστημένη.
* Maven 3.6+ (ή άλλο εργαλείο κατασκευής) για τη διαχείριση εξαρτήσεων.
* Ένα IDE όπως IntelliJ IDEA ή Eclipse – οποιοσδήποτε επεξεργαστής που μπορεί να μεταγλωττίσει κώδικα Java λειτουργεί.

Προσθέστε την εξάρτηση Aspose.Cells στο `pom.xml` σας:

```xml
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-cells</artifactId>
    <version>23.12</version>
    <classifier>jdk17</classifier> <!-- use jdk11 if you run on Java 11 -->
</dependency>
```

> **Συμβουλή:** Αν προτιμάτε Gradle, η ισοδύναμη εγγραφή είναι `implementation "com.aspose:aspose-cells:23.12"`.

## Πώς να αντιγράψετε περιοχή σε Java (βασικά βήματα)

Η διαδικασία αποτελείται από τρία λογικά στάδια:

1. Φόρτωση του πηγαίου βιβλίου εργασίας.
2. Ορισμός και αντιγραφή της επιθυμητής περιοχής.
3. Αποθήκευση του προορισμού βιβλίου εργασίας.

Κάθε στάδιο είναι ενσωματωμένο σε δική του μέθοδο ώστε να μπορείτε να επαναχρησιμοποιήσετε τη λογική σε μεγαλύτερα έργα.

### Βήμα 1: Φόρτωση του πηγαίου βιβλίου εργασίας

```java
import com.aspose.cells.*;

public class RangeCopyDemo {

    private static Workbook loadSource(String path) throws Exception {
        // Loads the source Excel file from the given file system location.
        return new Workbook(path);
    }
}
```

*Γιατί είναι σημαντικό*: Η φόρτωση του βιβλίου δημιουργεί μια αναπαράσταση στη μνήμη όλων των φύλλων, στυλ και τύπων. Το Aspose.Cells αναλύει το αρχείο μία φορά, έτσι οι επόμενες λειτουργίες είναι γρήγορες.

### Βήμα 2: Ορισμός της περιοχής που θέλετε να εξάγετε επιλεγμένα κελιά

```java
private static Range getSourceRange(Workbook source, String address) {
    // Access the first worksheet (index 0) – adjust if you need a different sheet.
    Worksheet sheet = source.getWorksheets().get(0);
    // Create a Range object that covers the address you specify.
    return sheet.getCells().createRange(address);
}
```

Μπορείτε να περάσετε οποιαδήποτε διεύθυνση στυλ A1, για παράδειγμα `"A1:G20"` ή `"B2:D5"`. Η μέθοδος λειτουργεί για **αντιγράψετε excel κελιά** που περιέχουν τύπους, συγχωνευμένες περιοχές ή πίνακες pivot, διατηρώντας τις υποκείμενες δομές δεδομένων.

### Βήμα 3: Αντιγραφή της περιοχής σε νέο βιβλίο εργασίας

```java
private static Workbook copyRangeToNewWorkbook(Range sourceRange) throws Exception {
    // Create an empty workbook that will receive the copied data.
    Workbook dest = new Workbook();
    // Add a new worksheet named "Copy". The default sheet can be removed if you prefer.
    Worksheet destSheet = dest.getWorksheets().add("Copy");
    // Perform the actual copy. The destination address "A1" marks the top‑left corner.
    destSheet.getCells().copyRange(sourceRange, "A1");
    return dest;
}
```

Η μέθοδος `copyRange` αντιγράφει **duplicate worksheet data** (δεδομένα φύλλου εργασίας αντιγράφου) συμπεριλαμβανομένων των τιμών κελιών, τύπων, μορφοποίησης και σχολίων. Αν η πηγαία περιοχή περιέχει πίνακα pivot, η κρυφή μνήμη του pivot μεταφέρεται επίσης, επιτρέποντας στο προορισμό βιβλίου να επαναϋπολογίσει σωστά.

### Βήμα 4: Αποθήκευση του προορισμού βιβλίου εργασίας

```java
private static void saveDestination(Workbook dest, String outPath) throws Exception {
    // Saves the workbook in XLSX format. You can change the format by using a different extension.
    dest.save(outPath);
}
```

### Πλήρες λειτουργικό παράδειγμα

Συνδυάζοντας όλα τα κομμάτια προκύπτει ένα συνοπτικό πρόγραμμα που δείχνει **copy range between workbooks**:

```java
import com.aspose.cells.*;

public class RangeCopyDemo {

    public static void main(String[] args) throws Exception {
        // Adjust these paths to match your environment.
        String sourcePath = "YOUR_DIRECTORY/source.xlsx";
        String destinationPath = "YOUR_DIRECTORY/copied.xlsx";

        // 1. Load the source workbook.
        Workbook sourceWorkbook = loadSource(sourcePath);

        // 2. Define the range you want to copy (including any pivot tables).
        Range sourceRange = getSourceRange(sourceWorkbook, "A1:G20");

        // 3. Copy the range into a new workbook.
        Workbook destinationWorkbook = copyRangeToNewWorkbook(sourceRange);

        // 4. Save the result.
        saveDestination(destinationWorkbook, destinationPath);

        System.out.println("Range copied successfully to " + destinationPath);
    }

    private static Workbook loadSource(String path) throws Exception {
        return new Workbook(path);
    }

    private static Range getSourceRange(Workbook source, String address) {
        Worksheet sheet = source.getWorksheets().get(0);
        return sheet.getCells().createRange(address);
    }

    private static Workbook copyRangeToNewWorkbook(Range sourceRange) throws Exception {
        Workbook dest = new Workbook();
        Worksheet destSheet = dest.getWorksheets().add("Copy");
        destSheet.getCells().copyRange(sourceRange, "A1");
        return dest;
    }

    private static void saveDestination(Workbook dest, String outPath) throws Exception {
        dest.save(outPath);
    }
}
```

**Αναμενόμενο αποτέλεσμα**

Η εκτέλεση του προγράμματος εμφανίζει:

```
Range copied successfully to YOUR_DIRECTORY/copied.xlsx
```

Το αρχείο `copied.xlsx` περιέχει τώρα ένα φύλλο εργασίας με όνομα **Copy** που έχει τα ακριβή δεδομένα, μορφοποίηση και τύπους που υπήρχαν στο αρχικό τμήμα `"A1:G20"` του `source.xlsx`.

## Διαχείριση κοινών παραλλαγών και ειδικών περιπτώσεων

### Αντιγραφή συγχωνευμένων κελιών

Τα συγχωνευμένα κελιά αποτελούν μέρος των μεταδεδομένων της περιοχής. Η κλήση `copyRange` αναπαράγει αυτόματα τις πληροφορίες συγχώνευσης. Αν αργότερα χρειαστεί να τα αποσυγχωνεύσετε, καλέστε `destSheet.getCells().unmerge()` στην αντίστοιχη περιοχή.

### Διατήρηση υπό συνθήκη μορφοποίησης

Οι κανόνες υπό συνθήκη μορφοποίησης που είναι συνδεδεμένοι με την πηγαία περιοχή μεταφέρονται με την ενέργεια αντιγραφής. Δεν απαιτείται επιπλέον κώδικας, αλλά να έχετε υπόψη ότι κανόνες που αναφέρονται σε εξωτερικές περιοχές μπορεί να χρειαστούν προσαρμογή μετά την αντιγραφή.

### Εργασία με μεγάλα αρχεία

Κατά την αντιγραφή περιοχών από βιβλία εργασίας μεγαλύτερα από 100 MB, σκεφτείτε να ενεργοποιήσετε **memory‑optimized loading**:

```java
LoadOptions opts = new LoadOptions(LoadOptions.XLSX);
opts.setMemorySetting(LoadOptions.MemorySetting.MEMORY_PREFERENCE);
Workbook largeWorkbook = new Workbook("bigfile.xlsx", opts);
```

### Αντιγραφή μεταξύ διαφορετικών μορφών αρχείων

Το Aspose.Cells υποστηρίζει XLS, XLSX, CSV και ODS. Ο ίδιος κώδικας λειτουργεί· απλώς αλλάξτε τις καταλήξεις αρχείων στην κλήση `save`. Για έξοδο CSV, χρησιμοποιήστε `dest.save("out.csv", SaveFormat.CSV);`.

## Συχνές ερωτήσεις

**Ε: Μπορώ να αντιγράψω μια περιοχή που εκτείνεται σε πολλά φύλλα εργασίας;**  
Α: Η `copyRange` λειτουργεί σε ένα μόνο φύλλο εργασίας τη φορά. Για αντιγραφή μεταξύ φύλλων, επαναλάβετε τη διαδικασία για κάθε φύλλο και προσαρμόστε τη διεύθυνση προορισμού αναλόγως.

**Ε: Τι γίνεται αν το προορισμό βιβλίο εργασίας περιέχει ήδη δεδομένα;**  
Α: Η μέθοδος `copyRange` αντικαθιστά τυχόν υπάρχοντα κελιά στην περιοχή στόχο. Αν χρειάζεται να διατηρήσετε τα υπάρχοντα δεδομένα, επιλέξτε μια διεύθυνση προορισμού που δεν διασταυρώνεται με τα γεμάτα κελιά.

**Ε: Διατηρεί αυτή η προσέγγιση τους αντικειμενικούς χάρτες (charts) συνδεδεμένους με τα αντιγραμμένα κελιά;**  
Α: Οι χάρτες δεν αντιγράφονται από τη `copyRange`. Για να αντιγράψετε χάρτες, πρέπει να αντιγράψετε ολόκληρο το φύλλο εργασίας (`sourceWorksheet.copy(destinationWorksheet)`) ή να δημιουργήσετε τον χάρτη προγραμματιστικά.

## Περίληψη

Τώρα γνωρίζετε **πώς να αντιγράψετε περιοχή** σε Java με Aspose.Cells, πώς να **εξάγετε επιλεγμένα κελιά**, πώς να **αντιγράψετε excel κελιά** διατηρώντας τύπους και μορφοποίηση, και πώς να **duplicate worksheet data** μεταξύ βιβλίων εργασίας. Το πλήρες, εκτελέσιμο παράδειγμα μπορεί να ενσωματωθεί σε οποιοδήποτε έργο Java.

## Επόμενα βήματα

* Εξερευνήστε **copy range between workbooks** για ολόκληρα φύλλα χρησιμοποιώντας `sourceWorksheet.copy(destinationWorksheet)`.
* Δοκιμάστε την εξαγωγή της αντιγραμμένης περιοχής σε CSV ή PDF με `SaveFormat.CSV` ή `SaveFormat.PDF`.
* Ενσωματώστε αυτή τη λογική σε μια υπηρεσία web που δέχεται ένα ανεβασμένο αρχείο Excel και επιστρέφει ένα φιλτραρισμένο βιβλίο εργασίας.

Νιώστε ελεύθεροι να πειραματιστείτε με διαφορετικές διευθύνσεις περιοχών, μορφές βιβλίων εργασίας και στρατηγικές διαχείρισης σφαλμάτων. Αν συναντήσετε μια κατάσταση που δεν καλύπτεται εδώ, η αναφορά API του Aspose.Cells παρέχει λεπτομερείς οδηγίες για προχωρημένες επιλογές αντιγραφής. Καλή προγραμματιστική!

## Τι πρέπει να μάθετε στη συνέχεια;

Τα παρακάτω tutorials καλύπτουν στενά σχετικούς θέματα που βασίζονται στις τεχνικές που παρουσιάστηκαν σε αυτόν τον οδηγό. Κάθε πόρος περιλαμβάνει πλήρη παραδείγματα κώδικα με βήμα‑βήμα εξηγήσεις για να κατακτήσετε πρόσθετα χαρακτηριστικά του API και να εξερευνήσετε εναλλακτικές προσεγγίσεις υλοποίησης στα δικά σας έργα.

- [Πώς να αντιγράψετε κελιά μεταξύ βιβλίων Excel σε Java](/cells/english/java/workbook-operations/how-to-copy-cells-between-excel-workbooks-in-java/)
- [Δημιουργία νέου φύλλου και αντιγραφή περιοχής Excel με Aspose.Cells](/cells/english/java/range-management/create-new-worksheet-and-copy-excel-range-with-aspose-cells/)
- [Πώς να εξάγετε περιοχή Excel ως εικόνα σε Java με Aspose.Cells](/cells/english/java/images-shapes/how-to-export-excel-range-as-image-in-java-with-aspose-cells/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}