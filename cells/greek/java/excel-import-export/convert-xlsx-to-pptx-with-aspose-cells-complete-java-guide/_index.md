---
category: general
date: 2026-11-28
description: Μετατρέψτε xlsx σε pptx χρησιμοποιώντας το Aspose.Cells σε Java. Μάθετε
  πώς να αποθηκεύετε το Excel ως PowerPoint, να εξάγετε γράφημα σε PowerPoint και
  να διατηρείτε τα γραφήματα επεξεργάσιμα.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- convert xlsx to pptx
- save excel as powerpoint
- export chart to powerpoint
- how to export excel to pptx
- save workbook as pptx
language: el
lastmod: 2026-11-28
og_description: Μετατρέψτε xlsx σε pptx χρησιμοποιώντας το Aspose.Cells. Αυτός ο οδηγός
  σας δείχνει πώς να αποθηκεύσετε το Excel ως PowerPoint, να εξάγετε το γράφημα στο
  PowerPoint και να διατηρήσετε το γράφημα επεξεργάσιμο.
og_image_alt: Diagram illustrating the convert xlsx to pptx workflow in a Java IDE
og_title: Μετατροπή xlsx σε pptx με το Aspose.Cells – βήμα‑βήμα Java οδηγός
schemas:
- author: Aspose
  dateModified: '2026-11-28'
  description: Convert xlsx to pptx using Aspose.Cells in Java. Learn how to save
    Excel as PowerPoint, export chart to PowerPoint, and keep charts editable.
  headline: Convert xlsx to pptx with Aspose.Cells – complete Java guide
  type: TechArticle
- description: Convert xlsx to pptx using Aspose.Cells in Java. Learn how to save
    Excel as PowerPoint, export chart to PowerPoint, and keep charts editable.
  name: Convert xlsx to pptx with Aspose.Cells – complete Java guide
  steps:
  - name: Maven
    text: '```xml <dependency> <groupId>com.aspose</groupId> <artifactId>aspose-cells</artifactId>
      <version>24.9</version> <!-- Use the latest stable version --> </dependency>
      ```'
  - name: Gradle
    text: '```groovy implementation ''com.aspose:aspose-cells:24.9'' ```'
  - name: Can I convert a workbook with multiple worksheets?
    text: Yes. Each worksheet becomes a separate slide. If a sheet has no chart, Aspose.Cells
      adds a blank slide, which you can later delete manually or programmatically.
  - name: What about password‑protected workbooks?
    text: 'Load the workbook with a password:'
  - name: Do I need a license for large files?
    text: The evaluation version works for files up to 5 MB. For production workloads,
      obtain a commercial license to remove size limits and watermarks.
  - name: How to keep original column widths in PowerPoint?
    text: Use `PptxSaveOptions.setPreserveColumnWidths(true)`. This ensures that any
      data tables embedded in the slide keep the same visual layout as in Excel.
  type: HowTo
tags:
- Aspose.Cells
- Java
- Excel‑to‑PowerPoint
- chart export
title: Μετατροπή xlsx σε pptx με το Aspose.Cells – πλήρης οδηγός Java
url: /el/java/excel-import-export/convert-xlsx-to-pptx-with-aspose-cells-complete-java-guide/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Μετατροπή xlsx σε pptx με Aspose.Cells – πλήρης οδηγός Java

Αν χρειάζεστε **μετατροπή xlsx σε pptx** διατηρώντας επεξεργάσιμα γραφήματα, αυτό το tutorial σας δείχνει ακριβώς πώς. Χρησιμοποιώντας το Aspose.Cells for Java μπορείτε να **αποθηκεύσετε το Excel ως PowerPoint** με μία μόνο γραμμή κώδικα, κάνοντας το γράφημα και τυχόν ενσωματωμένα αντικείμενα OLE πλήρως επεξεργάσιμα στο PowerPoint.

Θα περάσουμε από όλη τη διαδικασία — από την προσθήκη της βιβλιοθήκης στο έργο σας, τη φόρτωση του βιβλίου εργασίας, και τέλος την εξαγωγή του ως αρχείο PPTX. Στο τέλος θα μπορείτε να **εξάγετε γράφημα στο PowerPoint** και να διατηρήσετε την αρχική διαδραστικότητα.

## Τι θα χρειαστείτε

- Java 17 ή νεότερη (ο κώδικας λειτουργεί και με Java 8+)  
- Maven ή Gradle για διαχείριση εξαρτήσεων (προαιρετικό αλλά συνιστάται)  
- Ένα αρχείο Excel (`.xlsx`) που περιέχει τουλάχιστον ένα γράφημα ή αντικείμενο OLE  
- Άδεια Aspose.Cells for Java (η δωρεάν αξιολόγηση λειτουργεί για δοκιμές)  

> **Pro tip:** Αν σκοπεύετε να τρέξετε αυτό σε διακομιστή CI, αποθηκεύστε το αρχείο άδειας σε ασφαλή θέση και φορτώστε το προγραμματιστικά για να αποφύγετε τα υδατογραφήματα αξιολόγησης.

## Βήμα 1: Προσθέστε το Aspose.Cells στο έργο σας

### Maven

```xml
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-cells</artifactId>
    <version>24.9</version> <!-- Use the latest stable version -->
</dependency>
```

### Gradle

```groovy
implementation 'com.aspose:aspose-cells:24.9'
```

Η προσθήκη της εξάρτησης καθιστά διαθέσιμες τις κλάσεις `Workbook` και `SaveFormat`, οι οποίες είναι απαραίτητες για τη λειτουργία **convert xlsx to pptx**.

## Βήμα 2: Φορτώστε το βιβλίο εργασίας Excel που περιέχει το γράφημα

```java
import com.aspose.cells.*;

public class EditableChartToPptx {
    public static void main(String[] args) throws Exception {
        // Load the .xlsx file that holds the chart and any embedded OLE objects
        Workbook workbook = new Workbook("YOUR_DIRECTORY/ChartWithOle.xlsx");
```

*Γιατί είναι σημαντικό:*  
Το αντικείμενο `Workbook` αντιπροσωπεύει ολόκληρο το αρχείο Excel στη μνήμη. Όταν το αρχείο περιλαμβάνει γράφημα, το Aspose.Cells το αντιμετωπίζει ως εγγενές αντικείμενο σχεδίασης, το οποίο μπορεί αργότερα να χαρτογραφηθεί σε σχήμα διαφάνειας του PowerPoint.

## Βήμα 3: (Προαιρετικά) Διαμορφώστε τις επιλογές αποθήκευσης

Για τις περισσότερες περιπτώσεις δεν χρειάζονται ειδικές επιλογές — το Aspose.Cells διατηρεί αυτόματα το γράφημα επεξεργάσιμο. Αν θέλετε να ελέγξετε την ποιότητα εικόνας ή το μέγεθος της διαφάνειας, μπορείτε να χρησιμοποιήσετε το `PptxSaveOptions`:

```java
        // Optional: fine‑tune the PPTX output
        PptxSaveOptions options = new PptxSaveOptions();
        options.setSlideSize(PptxSaveOptions.SlideSize.A4); // example: set slide size to A4
        // No need to set anything else for editability
```

Αφήνοντας τις επιλογές εκτός λειτουργεί τέλεια για μια απλή μετατροπή **save workbook as pptx**.

## Βήμα 4: Αποθηκεύστε το βιβλίο εργασίας ως αρχείο PPTX

```java
        // Save the workbook as PowerPoint; charts and OLE objects stay editable
        workbook.save("YOUR_DIRECTORY/ChartEditable.pptx", SaveFormat.PPTX);
    }
}
```

*Επεξήγηση:*  
`SaveFormat.PPTX` λέει στο Aspose.Cells να δημιουργήσει μια παρουσίαση PowerPoint. Εσωτερικά η βιβλιοθήκη μετατρέπει κάθε φύλλο εργασίας Excel σε μια διαφάνεια και χαρτογραφεί τα γραφήματα σε αντικείμενα γραφήματος του PowerPoint, διατηρώντας την επεξεργασιμότητά τους. Αυτό είναι το βασικό στοιχείο του **how to export excel to pptx**.

## Βήμα 5: Επαληθεύστε το αποτέλεσμα

1. Ανοίξτε το `ChartEditable.pptx` στο Microsoft PowerPoint.  
2. Κάντε κλικ στο γράφημα — θα πρέπει να δείτε το εγγενές UI επεξεργασίας γραφήματος του PowerPoint (σειρές δεδομένων, άξονες κ.λπ.).  
3. Αν το βιβλίο εργασίας περιείχε ενσωματωμένο αντικείμενο OLE (π.χ. άλλο αρχείο Excel), κάντε διπλό κλικ· το PowerPoint θα εκκινήσει τον ενσωματωμένο επεξεργαστή.

Αν το γράφημα εμφανίζεται ως στατική εικόνα, ελέγξτε ξανά ότι χρησιμοποιήσατε την πιο πρόσφατη έκδοση του Aspose.Cells και ότι το πηγαίο αρχείο Excel περιέχει πραγματικό αντικείμενο γραφήματος, όχι εικόνα.

## Συχνές ερωτήσεις και ειδικές περιπτώσεις

### Μπορώ να μετατρέψω ένα βιβλίο εργασίας με πολλαπλά φύλλα;
Ναι. Κάθε φύλλο γίνεται ξεχωριστή διαφάνεια. Αν ένα φύλλο δεν έχει γράφημα, το Aspose.Cells προσθέτει μια κενή διαφάνεια, την οποία μπορείτε να διαγράψετε χειροκίνητα ή προγραμματιστικά.

### Τι γίνεται με βιβλία εργασίας προστατευμένα με κωδικό;
Φορτώστε το βιβλίο εργασίας με κωδικό:

```java
LoadOptions loadOptions = new LoadOptions(LoadFormat.XLSX);
loadOptions.setPassword("mySecret");
Workbook protectedWb = new Workbook("Protected.xlsx", loadOptions);
```

Στη συνέχεια αποθηκεύστε ως PPTX όπως φαίνεται παραπάνω. Ο κωδικός **δεν** επηρεάζει την επεξεργασιμότητα των γραφημάτων στο τελικό αρχείο PowerPoint.

### Χρειάζομαι άδεια για μεγάλα αρχεία;
Η έκδοση αξιολόγησης λειτουργεί για αρχεία έως 5 MB. Για παραγωγικά φορτία, αποκτήστε εμπορική άδεια ώστε να αφαιρεθούν τα όρια μεγέθους και τα υδατογραφήματα.

### Πώς να διατηρήσω το αρχικό πλάτος των στηλών στο PowerPoint;
Χρησιμοποιήστε `PptxSaveOptions.setPreserveColumnWidths(true)`. Αυτό εξασφαλίζει ότι τυχόν πίνακες δεδομένων ενσωματωμένοι στη διαφάνεια διατηρούν την ίδια οπτική διάταξη όπως στο Excel.

## Πλήρες λειτουργικό παράδειγμα

```java
import com.aspose.cells.*;

public class EditableChartToPptx {
    public static void main(String[] args) throws Exception {
        // 1️⃣ Load the workbook that contains the chart and any OLE objects
        Workbook workbook = new Workbook("YOUR_DIRECTORY/ChartWithOle.xlsx");

        // 2️⃣ (Optional) Set PPTX-specific options – not required for editability
        PptxSaveOptions options = new PptxSaveOptions();
        options.setPreserveColumnWidths(true); // keep table layout if needed

        // 3️⃣ Save the workbook as a PowerPoint presentation
        workbook.save("YOUR_DIRECTORY/ChartEditable.pptx", SaveFormat.PPTX);
        // The resulting PPTX keeps the chart fully editable
    }
}
```

**Αναμενόμενο αποτέλεσμα:** Ένα αρχείο με όνομα `ChartEditable.pptx` εμφανίζεται στο `YOUR_DIRECTORY`. Ανοίγοντάς το στο PowerPoint, κάθε φύλλο εργασίας εμφανίζεται ως διαφάνεια, με τυχόν γράφημα να αποδίδεται ως επεξεργάσιμο αντικείμενο γραφήματος του PowerPoint.

## Συμπέρασμα

Τώρα ξέρετε πώς να **μετατρέψετε xlsx σε pptx** χρησιμοποιώντας το Aspose.Cells for Java, διατηρώντας τα γραφήματα και τα αντικείμενα OLE πλήρως επεξεργάσιμα. Αυτή η προσέγγιση είναι ο πιο αξιόπιστος τρόπος για **save Excel as PowerPoint**, και απαντά επίσης στην κοινή ερώτηση **how to export excel to pptx**.  

Στη συνέχεια, εξερευνήστε σχετικά θέματα όπως **export chart to PowerPoint** με προσαρμοσμένα θέματα, ή αυτοματοποιήστε μαζικές μετατροπές πολλαπλών βιβλίων εργασίας χρησιμοποιώντας το ίδιο μοτίβο. Πειραματιστείτε με το `PptxSaveOptions` για να ρυθμίσετε το μέγεθος διαφάνειας, την ποιότητα εικόνας και τη διάταξη, και θα έχετε μια παραγωγική γραμμή εργασίας έτοιμη για μετατροπές Excel‑to‑PowerPoint.

## Τι πρέπει να μάθετε στη συνέχεια;

Τα παρακάτω tutorials καλύπτουν στενά συναφή θέματα που επεκτείνουν τις τεχνικές που παρουσιάστηκαν σε αυτόν τον οδηγό. Κάθε πόρος περιλαμβάνει πλήρη παραδείγματα κώδικα με βήμα‑βήμα εξηγήσεις για να σας βοηθήσει να κυριαρχήσετε επιπλέον δυνατότητες API και να εξερευνήσετε εναλλακτικές προσεγγίσεις υλοποίησης στα δικά σας έργα.

- [How to Save PPTX from Excel – Complete Guide to Export Excel Sheet PowerPoint](/cells/english/java/integration-interoperability/how-to-save-pptx-from-excel-complete-guide-to-export-excel-s/)
- [How to convert Excel to PowerPoint with Aspose.Cells for Java](/cells/english/java/integration-interoperability/how-to-convert-excel-to-powerpoint-with-aspose-cells-for-jav/)
- [How to export Excel sheet to PowerPoint with Aspose.Cells in Java](/cells/english/java/excel-import-export/how-to-export-excel-sheet-to-powerpoint-with-aspose-cells-in/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}