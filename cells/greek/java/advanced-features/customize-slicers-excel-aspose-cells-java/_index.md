---
date: '2026-12-05'
description: Μάθετε πώς να προσθέσετε slicer στο Excel και να το ανανεώσετε χρησιμοποιώντας
  το Aspose.Cells for Java, καλύπτοντας τη ρύθμιση του Maven, την προσαρμογή του slicer
  και τη δυναμική ανανέωση.
keywords:
- how to add slicer
- customize excel slicer
- maven aspose cells
- refresh excel slicer
- dynamic excel slicer
lastmod: '2026-12-05'
og_description: Μάθετε πώς να προσθέσετε slicer στο Excel και να το ανανεώσετε χρησιμοποιώντας
  το Aspose.Cells for Java. Ο οδηγός περιλαμβάνει τη ρύθμιση των εξαρτήσεων του Maven,
  την προσαρμογή του slicer και τα βήματα της δυναμικής ανανέωσης.
og_image_alt: Step‑by‑step guide for adding and refreshing Excel slicers with Aspose.Cells
  Java SDK
og_title: Πώς να προσθέσετε slicer στο Excel με το Aspose.Cells for Java
schemas:
- author: Aspose
  dateModified: '2026-12-05'
  description: Learn how to add slicer to Excel and refresh it using Aspose.Cells
    for Java, covering Maven setup, slicer customization, and dynamic refresh.
  headline: How to add slicer to Excel with Aspose.Cells for Java
  type: TechArticle
- description: Learn how to add slicer to Excel and refresh it using Aspose.Cells
    for Java, covering Maven setup, slicer customization, and dynamic refresh.
  name: How to add slicer to Excel with Aspose.Cells for Java
  steps:
  - name: '**Java Development Kit** – JDK 8 or newer installed.'
    text: '**Java Development Kit** – JDK 8 or newer installed.'
  - name: '**Maven** – for dependency management (or Gradle if you prefer).'
    text: '**Maven** – for dependency management (or Gradle if you prefer).'
  - name: '**Aspose.Cells for Java** – either a free trial or a licensed version.'
    text: '**Aspose.Cells for Java** – either a free trial or a licensed version.'
  - name: '**Basic Java knowledge** – you should be comfortable creating Maven projects
      and running Java applications.'
    text: '**Basic Java knowledge** – you should be comfortable creating Maven projects
      and running Java applications.'
  - name: Retrieve the `Worksheet` that contains the table.
    text: Retrieve the `Worksheet` that contains the table.
  - name: Call `worksheet.getSlicers().add()` with the table name and column you want
      to filter.
    text: Call `worksheet.getSlicers().add()` with the table name and column you want
      to filter.
  - name: Adjust properties such as `setTop`, `setLeft`, `setHeight`, `setWidth`,
      and `setTitle`.
    text: Adjust properties such as `setTop`, `setLeft`, `setHeight`, `setWidth`,
      and `setTitle`.
  - name: '**Data analysis portals** – Provide analysts with one‑click filters that
      mirror the underlying data model.'
    text: '**Data analysis portals** – Provide analysts with one‑click filters that
      mirror the underlying data model.'
  - name: '**Automated reporting pipelines** – Generate daily dashboards where slicers
      are pre‑positioned and titled for executive consumption.'
    text: '**Automated reporting pipelines** – Generate daily dashboards where slicers
      are pre‑positioned and titled for executive consumption.'
  - name: '**Embedded Excel dashboards** – When Excel files are embedded in SharePoint
      or Teams, slicers let users explore data without leaving the host application.'
    text: '**Embedded Excel dashboards** – When Excel files are embedded in SharePoint
      or Teams, slicers let users explore data without leaving the host application.'
  type: HowTo
- questions:
  - answer: Add a slicer to Excel and refresh its view programmatically.
    question: What is the main goal?
  - answer: Aspose.Cells for Java (available via Maven).
    question: Which library provides the API?
  - answer: Yes—a commercial license is required; a free trial works for evaluation.
    question: Do I need a license for production?
  - answer: JDK 8 or higher.
    question: Which Java versions are supported?
  - answer: Absolutely—just add the Aspose.Cells dependency shown below.
    question: Can I use this in a Maven project?
  type: FAQPage
tags:
- add slicer to excel
- aspose.cells
- java excel automation
title: Πώς να προσθέσετε slicer στο Excel με το Aspose.Cells for Java
url: /el/java/advanced-features/customize-slicers-excel-aspose-cells-java/
weight: 1
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Απόκτηση προσαρμογής slicer του Excel με το Aspose.Cells για Java

## Εισαγωγή

Όταν χρειάζεται να δώσετε στους τελικούς χρήστες έναν διαισθητικό τρόπο φιλτραρίσματος μεγάλων πινάκων δεδομένων, **η προσθήκη slicer στο Excel** είναι η πιο οπτική λύση. Σε πολλές επιχειρησιακές αναφορές το slicer πρέπει να δημιουργείται, να τοποθετείται και να ανανεώνεται αυτόματα ώστε το βιβλίο εργασίας να αντικατοπτρίζει πάντα τα πιο πρόσφατα δεδομένα. Αυτό το σεμινάριο σας δείχνει **πώς να προσθέσετε slicer στο Excel** και να το διατηρήσετε συγχρονισμένο χρησιμοποιώντας το Aspose.Cells for Java. Θα δείτε τα πάντα, από την εγκατάσταση εξαρτήσεων Maven μέχρι την αποθήκευση του βιβλίου εργασίας, με πρακτικές συμβουλές για πραγματικά σενάρια αναφορών.

**Τι θα μάθετε**

- Εγκατάσταση και διαμόρφωση του πακέτου Aspose.Cells Maven  
- Δημιουργία slicer, ορισμός μεγέθους, τίτλου και τοποθέτησης  
- Προγραμματιστική ανανέωση του slicer μετά από αλλαγές δεδομένων  
- Βελτιστοποίηση απόδοσης για μεγάλα βιβλία εργασίας  

Έτοιμοι να κάνετε τα dashboards του Excel διαδραστικά; Ας ξεκινήσουμε.

## Σύντομες απαντήσεις
- **Ποιος είναι ο κύριος στόχος;** Προσθήκη slicer στο Excel και ανανέωση της προβολής του προγραμματιστικά.  
- **Ποια βιβλιοθήκη παρέχει το API;** Aspose.Cells for Java (διαθέσιμο μέσω Maven).  
- **Χρειάζομαι άδεια για παραγωγή;** Ναι—απαιτείται εμπορική άδεια· μια δωρεάν δοκιμή λειτουργεί για αξιολόγηση.  
- **Ποιες εκδόσεις Java υποστηρίζονται;** JDK 8 ή νεότερη.  
- **Μπορώ να το χρησιμοποιήσω σε έργο Maven;** Απόλυτα—απλώς προσθέστε την εξάρτηση Aspose.Cells που φαίνεται παρακάτω.

## Τι είναι η «προσθήκη slicer στο Excel»;

Ένα slicer είναι ένας διαδραστικός έλεγχος τύπου κουμπιού που επιτρέπει στους χρήστες να φιλτράρουν τα δεδομένα του πίνακα με ένα κλικ. Η προσθήκη slicer στο Excel δίνει στους τελικούς χρήστες έναν οπτικό τρόπο να “κόβουν” και να “διαχωρίζουν” τα δεδομένα χωρίς να ανοίγουν το παράθυρο διαλόγου φίλτρου. **Το Aspose.Cells σας επιτρέπει να δημιουργείτε και να μορφοποιείτε slicers εξ ολοκλήρου από κώδικα Java**, κάτι που είναι ιδανικό για αυτοματοποιημένη δημιουργία αναφορών και επεξεργασία παρτίδων.

## Γιατί να προσαρμόσετε τα slicers με το Aspose.Cells;

Θα πρέπει να προσαρμόζετε τα slicers όταν χρειάζεστε **πλήρη προγραμματιστικό έλεγχο**, συνεπή εταιρική ταυτότητα και **δυναμικές ενημερώσεις**. Το Aspose.Cells υποστηρίζει **πάνω από 50 μορφές αρχείων** και μπορεί να επεξεργαστεί βιβλία εργασίας με **πάνω από 1 εκατομμύριο γραμμές** χωρίς να φορτώνει ολόκληρο το αρχείο στη μνήμη, καθιστώντας το ιδανικό για μεγάλης κλίμακας pipelines αναφορών. Τα προσαρμοσμένα slicers σας επιτρέπουν επίσης:

- Στοίχιση χρωμάτων και γραμματοσειρών με τα εταιρικά στυλ  
- Ακριβής τοποθέτηση των slicers στο φύλλο εργασίας για καλοσχεδιασμένες διατάξεις  
- Αυτόματη ανανέωση των slicers μετά από ανανέωση δεδομένων, διατηρώντας τα dashboards ακριβή  

## Προαπαιτούμενα

Πριν ξεκινήσετε, βεβαιωθείτε ότι έχετε:

1. **Java Development Kit** – Εγκατεστημένο JDK 8 ή νεότερο.  
2. **Maven** – για διαχείριση εξαρτήσεων (ή Gradle αν προτιμάτε).  
3. **Aspose.Cells for Java** – είτε δωρεάν δοκιμή είτε έκδοση με άδεια.  
4. **Βασικές γνώσεις Java** – πρέπει να είστε άνετοι στη δημιουργία έργων Maven και στην εκτέλεση εφαρμογών Java.

## Ρύθμιση Aspose.Cells για Java

### Εξάρτηση Maven Aspose.Cells

Προσθέστε το παρακάτω απόσπασμα στο `pom.xml` σας μέσα στο στοιχείο `<dependencies>`:

```xml
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-cells</artifactId>
    <version>25.3</version>
    <classifier>jdk17</classifier>
</dependency>
```

```xml
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-cells</artifactId>
    <version>25.3</version>
</dependency>
```

### Διαμόρφωση Gradle

Αν χρησιμοποιείτε Gradle, τοποθετήστε αυτή τη γραμμή στο αρχείο `build.gradle` σας:

```groovy
implementation 'com.aspose:aspose-cells:25.3:jdk17'
```

```gradle
compile(group: 'com.aspose', name: 'aspose-cells', version: '25.3')
```

### Απόκτηση άδειας

Ξεκινήστε με μια **δωρεάν δοκιμή** του Aspose.Cells για να εξερευνήσετε τις δυνατότητές του:

- [Δωρεάν Δοκιμή](https://releases.aspose.com/cells/java/)  

Για παραγωγική χρήση, αγοράστε άδεια ή ζητήστε προσωρινή:

- [Αγορά](https://purchase.aspose.com/buy)  
- [Προσωρινή Άδεια](https://purchase.aspose.com/temporary-license/)

### Βασική αρχικοποίηση

Αφού προσθέσετε την εξάρτηση, μπορείτε να αρχίσετε να εργάζεστε με βιβλία εργασίας. Το πρώτο βήμα είναι η δημιουργία ενός αντικειμένου `License` (αν έχετε αρχείο άδειας) και στη συνέχεια η φόρτωση ενός βιβλίου εργασίας:

```java
import com.aspose.cells.*;

public class SlicerDemo {
    public static void main(String[] args) throws Exception {
        // Apply license if you have one
        License license = new License();
        license.setLicense("Aspose.Cells.lic");

        // Load an existing workbook
        Workbook workbook = new Workbook("input.xlsx");
        // Your code will continue here...
    }
}
```

```java
import com.aspose.cells.Workbook;
```

## Πώς να προσθέσετε slicer στο Excel με το Aspose.Cells για Java

Φορτώστε το βιβλίο εργασίας, εντοπίστε τον πίνακα που θέλετε να φιλτράρετε και, στη συνέχεια, καλέστε το API δημιουργίας slicer. Αυτή η άμεση απάντηση εξηγεί τα βασικά βήματα σε δύο γραμμές κώδικα: δημιουργήστε το αντικείμενο `Slicer` με το όνομα της στήλης-στόχου και προσθέστε το στο φύλλο εργασίας. Στη συνέχεια μπορείτε να προσαρμόσετε τις οπτικές του ιδιότητες.

### Φόρτωση και πρόσβαση στο βιβλίο εργασίας σας

`Workbook` είναι το κορυφαίο αντικείμενο του Aspose.Cells που αντιπροσωπεύει ένα μόνο αρχείο Excel στη μνήμη. Μόλις έχετε μια παρουσία `Workbook`, μπορείτε να εργάζεστε με τα φύλλα εργασίας, τους πίνακες και τα slicers του.

```java
// Load sample Excel file containing a table.
Workbook workbook = new Workbook("sampleCreateSlicerToExcelTable.xlsx");

// Access first worksheet.
Worksheet worksheet = workbook.getWorksheets().get(0);
```

### Προσθήκη και προσαρμογή slicers

Η κλάση `Slicer` παρέχει μεθόδους για δημιουργία slicer, ορισμό θέσης, μεγέθους, τίτλου και ορατότητας. Παρακάτω είναι η τυπική ροή εργασίας:

1. Ανάκτηση του `Worksheet` που περιέχει τον πίνακα.  
2. Κλήση του `worksheet.getSlicers().add()` με το όνομα του πίνακα και τη στήλη που θέλετε να φιλτράρετε.  
3. Προσαρμογή ιδιοτήτων όπως `setTop`, `setLeft`, `setHeight`, `setWidth` και `setTitle`.  

```java
// Access the first table in the worksheet.
ListObject table = worksheet.getListObjects().get(0);

// Add a slicer for the first column.
int idx = worksheet.getSlicers().add(table, 0, "H5");
Slicer slicer = worksheet.getSlicers().get(idx);
```

#### Τοποθέτηση

Μπορείτε να ελέγξετε πού εμφανίζεται το slicer ορίζοντας τις συντεταγμένες πάνω‑αριστερά (σε points). Για παράδειγμα, `slicer.setTop(50); slicer.setLeft(300);` τοποθετεί το slicer 50 points από την άνω άκρη και 300 points από την αριστερή άκρη του φύλλου εργασίας.

```java
slicer.setPlacement(PlacementType.FREE_FLOATING); // Free-floating placement
```

#### Μέγεθος και τίτλος

Το οπτικό αποτύπωμα του slicer ορίζεται από το ύψος και το πλάτος. Χρησιμοποιήστε `slicer.setHeight(150); slicer.setWidth(200);` για να το κάνετε αρκετά μεγάλο ώστε να είναι εύκολο το κλικ. Ο τίτλος, που εμφανίζεται πάνω από τα κουμπιά, μπορεί να οριστεί με `slicer.setTitle("Region");` για να δώσει στους χρήστες σαφή ένδειξη του τι ελέγχει το slicer.

```java
slicer.setRowHeightPixel(50);
slicer.setWidthPixel(500);
slicer.setTitle("Aspose");
slicer.setAlternativeText("Alternate Text");
```

#### Ορατότητα και κλείδωμα

Αν χρειάζεται να κρύψετε προσωρινά το slicer ή να αποτρέψετε τους χρήστες από το να το μετακινήσουν, καλέστε αντίστοιχα `slicer.setVisible(false);` ή `slicer.setLocked(true);`. Αυτές οι ιδιότητες είναι χρήσιμες όταν δημιουργείτε αναφορές που αργότερα διανέμονται ως αρχεία μόνο για ανάγνωση.

```java
slicer.setPrintable(false); // Do not include slicer in prints
slicer.setLocked(false);    // Allow edits to the slicer
```

## Πώς να ανανεώσετε το slicer του Excel

Αφού τροποποιήσετε δεδομένα ή αλλάξετε ιδιότητες του slicer, πρέπει **να ανανεώσετε το slicer του Excel** ώστε η οπτική να αντικατοπτρίζει την τελευταία κατάσταση. Καλέστε `slicer.refresh();` σε κάθε slicer που τροποποιήσατε. Αυτή η μοναδική μέθοδος επανυπολογίζει τα κουμπιά φίλτρου και ενημερώνει τον συνδεδεμένο πίνακα χωρίς να απαιτείται ο χρήστης να ανοίξει το Excel.

```java
slicer.refresh();
```

## Αποθήκευση του βιβλίου εργασίας σας

Όταν ολοκληρωθούν όλες οι προσαρμογές, αποθηκεύστε το βιβλίο εργασίας στην επιθυμητή μορφή. Το Aspose.Cells μπορεί να γράψει σε XLSX, XLS, CSV, PDF και άλλα. Χρησιμοποιήστε `workbook.save("output.xlsx", SaveFormat.XLSX);` για να δημιουργήσετε ένα τυπικό αρχείο Excel που διατηρεί τη λειτουργικότητα του slicer.

```java
workbook.save("outputChangeSlicerProperties.xlsx", SaveFormat.XLSX);
```

## Πρακτικές εφαρμογές

Η προσαρμογή slicers ξεχωρίζει σε πολλά πραγματικά σενάρια:

1. **Πύλες ανάλυσης δεδομένων** – Παρέχουν στους αναλυτές φίλτρα με ένα κλικ που αντικατοπτρίζουν το υποκείμενο μοντέλο δεδομένων.  
2. **Αυτοματοποιημένες γραμμές αναφοράς** – Δημιουργούν καθημερινά dashboards όπου τα slicers είναι προ‑τοποθετημένα και με τίτλο για την εκτελεστική κατανάλωση.  
3. **Ενσωματωμένα dashboards Excel** – Όταν τα αρχεία Excel είναι ενσωματωμένα σε SharePoint ή Teams, τα slicers επιτρέπουν στους χρήστες να εξερευνούν τα δεδομένα χωρίς να αφήσουν την εφαρμογή φιλοξενίας.  

## Σκέψεις απόδοσης

Κατά τη διαχείριση μεγάλων βιβλίων εργασίας ή πολλών slicers, τηρήστε τις ακόλουθες βέλτιστες πρακτικές:

- **Διαχείριση μνήμης** – Απελευθερώστε τα αντικείμενα βιβλίου εργασίας (`workbook.dispose();`) μόλις τελειώσετε για να ελευθερώσετε τη φυσική μνήμη.  
- **Ενημερώσεις ιδιοτήτων σε παρτίδες** – Αλλάξτε πρώτα όλες τις ιδιότητες του slicer, στη συνέχεια καλέστε `refresh()` μία φορά για να αποφύγετε επαναλαμβανόμενους υπολογισμούς.  
- **Επιλεκτική ανανέωση** – Ανανεώστε μόνο τα slicers των οποίων τα υποκείμενα δεδομένα άλλαξαν· αυτό μειώνει τη χρήση CPU έως και 40 % σε σενάρια υψηλού φορτίου.  

## Συχνές ερωτήσεις

**Q:** Τι κάνω αν αντιμετωπίσω σφάλματα κατά την προσθήκη slicer;  
**A:** Επαληθεύστε ότι το φύλλο εργασίας περιέχει έναν έγκυρο πίνακα Excel (ListObject). Το API slicer λειτουργεί μόνο με πίνακες, όχι με ακατέργαστες περιοχές.

**Q:** Μπορώ να αλλάξω τα slicers δυναμικά βάσει εισόδου χρήστη;  
**A:** Ναι—δημιουργήστε ένα απλό UI (π.χ., ένα διάλογο Java Swing) που συλλέγει τις τιμές φίλτρου, στη συνέχεια καλέστε `slicer.setSelectedItems(...)` ακολουθούμενο από `slicer.refresh();`.

**Q:** Ποια είναι τα κοινά προβλήματα κατά την προσαρμογή slicers;  
**A:** Η παράλειψη κλήσης του `slicer.refresh()` μετά από αλλαγές ιδιοτήτων οδηγεί σε παλαιωμένη οπτική. Επίσης, η χρήση ονομάτων στηλών με ειδικούς χαρακτήρες μπορεί να απαιτεί διαφυγή.

**Q:** Πώς να διαχειριστώ μεγάλα αρχεία Excel με πολλαπλά slicers;  
**A:** Χρησιμοποιήστε το streaming API του Aspose.Cells (`WorkbookFactory.create(InputStream, LoadOptions)`) για να φορτώσετε μόνο τα απαραίτητα τμήματα και ανανεώστε τα slicers επιλεκτικά.

**Q:** Υπάρχει υποστήριξη αν χρειαστώ βοήθεια;  
**A:** Απόλυτα—επισκεφθείτε τα [Φόρουμ Υποστήριξης Aspose](https://forum.aspose.com/c/cells/9) για βοήθεια από την ομάδα προϊόντος και την κοινότητα.

## Πόροι
- **Τεκμηρίωση:** [Τεκμηρίωση Aspose.Cells Java](https://reference.aspose.com/cells/java/)  
- **Λήψη:** [Αποκτήσεις Aspose.Cells Java](https://releases.aspose.com/cells/java/)  
- **Αγορά και άδειες:** [Αγορά Aspose Cells](https://purchase.aspose.com/buy)  
- **Δοκιμή & άδεια:** [Δωρεάν Δοκιμή](https://releases.aspose.com/cells/java/) | [Προσωρινή Άδεια](https://purchase.aspose.com/temporary-license/)

Ξεκινήστε το ταξίδι σας για την απόκτηση προσαρμογής slicer του Excel με το Aspose.Cells for Java και ανεβάστε τις παρουσιάσεις δεδομένων σας στο επόμενο επίπεδο!

---

**Τελευταία ενημέρωση:** 2026-12-05  
**Δοκιμάστηκε με:** Aspose.Cells 25.3 for Java  
**Συγγραφέας:** Aspose

## Σχετικά Μαθήματα

- [Αποθήκευση αρχείου Excel Java & Ενημέρωση slicers χρησιμοποιώντας Aspose.Cells for Java](/cells/java/advanced-features/update-slicers-java-excel-aspose-cells/)
- [Πώς να ανανεώσετε βιβλία εργασίας Excel σε Java χρησιμοποιώντας Aspose Cells](/cells/java/calculation-engine/how-to-refresh-excel-workbooks-in-java-using-aspose-cells/)
- [Πώς να χρησιμοποιήσετε Aspose.Cells for Java – Προσθήκη κουμπιού στο Excel](/cells/java/automation-batch-processing/create-excel-workbook-button-aspose-cells-java/)


{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}