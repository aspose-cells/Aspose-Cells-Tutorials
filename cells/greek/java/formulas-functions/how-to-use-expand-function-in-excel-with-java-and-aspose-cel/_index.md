---
category: general
date: 2026-12-20
description: Χρησιμοποιήστε τη συνάρτηση expand στο Excel με Java για να δημιουργήσετε
  δυναμικούς τύπους πίνακα—βήμα‑βήμα οδηγός για αυτοματοποίηση του Excel.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- use expand function in excel
- Aspose.Cells Java
- Excel dynamic array
- Java Excel automation
- EXPAND formula example
- calculate formulas programmatically
language: el
lastmod: 2026-12-20
og_description: Χρησιμοποιήστε τη συνάρτηση expand στο Excel με Java για να δημιουργήσετε
  δυναμικούς πίνακες. Μάθετε τη πλήρη ροή εργασίας, από τη δημιουργία του βιβλίου
  εργασίας μέχρι την αξιολόγηση του τύπου.
og_image_alt: Screenshot of Java code creating an Excel workbook that uses the EXPAND
  function
og_title: Use expand function in Excel with Java – complete programming guide
schemas:
- author: Aspose
  dateModified: '2026-12-20'
  description: Use expand function in Excel with Java to build dynamic array formulas—step‑by‑step
    guide for Excel automation.
  headline: How to use expand function in Excel with Java and Aspose.Cells
  type: TechArticle
tags:
- Excel
- Java
- Aspose.Cells
title: Πώς να χρησιμοποιήσετε τη λειτουργία Expand στο Excel με Java και Aspose.Cells
url: /el/java/formulas-functions/how-to-use-expand-function-in-excel-with-java-and-aspose-cel/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Πώς να χρησιμοποιήσετε τη συνάρτηση EXPAND στο Excel με Java και Aspose.Cells

Αν χρειάζεται να **χρησιμοποιήσετε τη συνάρτηση EXPAND στο Excel** ενώ δημιουργείτε λογιστικά φύλλα από Java, αυτός ο οδηγός σας δείχνει τα ακριβή βήματα. Θα δείτε πώς να δημιουργήσετε ένα βιβλίο εργασίας, να εισάγετε έναν τύπο `EXPAND` δυναμικού‑πίνακα, να εξαναγκάσετε τον υπολογισμό και να διαβάσετε το αποτέλεσμα—όλα με το Aspose.Cells για Java.

Το tutorial καλύπτει όλα όσα απαιτούνται για την αυτοματοποίηση των τύπων του Excel, ώστε να μπορείτε να ενσωματώσετε δυναμικούς πίνακες σε αναφορές, πίνακες ελέγχου ή pipelines επεξεργασίας δεδομένων χωρίς χειροκίνητη παρέμβαση.

## Προαπαιτούμενα

* Εγκατεστημένο Java 17 ή νεότερο.
* Maven ή Gradle για διαχείριση εξαρτήσεων.
* Ένα έγκυρο άδεια Aspose.Cells for Java (ή η δοκιμαστική έκδοση για δοκιμές).
* Βασική εξοικείωση με τη σύνταξη της Java και τους τύπους του Excel.

Οι παρακάτω ενότητες υποθέτουν ένα τυπικό έργο Maven.

## Βήμα 1: Προσθέστε το Aspose.Cells στο έργο σας

Προσθέστε την εξάρτηση Aspose.Cells στο `pom.xml` σας (ή την αντίστοιχη εγγραφή Gradle). Αυτή η βιβλιοθήκη παρέχει τις κλάσεις `Workbook` και `Worksheet` που χρησιμοποιούνται αργότερα.

```xml
<!-- pom.xml -->
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-cells</artifactId>
    <version>24.9</version> <!-- Use the latest stable version -->
</dependency>
```

> **Συμβουλή:** Διατηρήστε τη βιβλιοθήκη ενημερωμένη· οι νεότερες εκδόσεις προσθέτουν υποστήριξη για τις πιο πρόσφατες λειτουργίες του Excel, συμπεριλαμβανομένου του `EXPAND`.

## Βήμα 2: Δημιουργήστε ένα νέο βιβλίο εργασίας και επιλέξτε το πρώτο φύλλο εργασίας

Η πρώτη γραμμή κώδικα δημιουργεί ένα κενό βιβλίο εργασίας. Το Aspose.Cells προσθέτει αυτόματα ένα προεπιλεγμένο φύλλο εργασίας, το οποίο μπορείτε να ανακτήσετε με δείκτη 0.

```java
import com.aspose.cells.*;

public class ExpandFunctionDemo {
    public static void main(String[] args) throws Exception {
        // Step 2: Create a new workbook and get the first worksheet
        Workbook workbook = new Workbook();               // creates an empty .xlsx file in memory
        Worksheet worksheet = workbook.getWorksheets().get(0);
```

Η δημιουργία του βιβλίου εργασίας στη μνήμη σημαίνει ότι δεν αγγίζετε ποτέ το σύστημα αρχείων μέχρι να το αποθηκεύσετε ρητά, κάτι που επιταχύνει τις μονάδες δοκιμών και την επεξεργασία στο διακομιστή.

## Βήμα 3: Συμπληρώστε το κελί προέλευσης (B1) που θα αναφέρεται η συνάρτηση EXPAND

`EXPAND` χρειάζεται μια τιμή προέλευσης. Σε αυτό το παράδειγμα, τοποθετούμε τον αριθμό **42** στο κελί **B1**. Μπορείτε να αντικαταστήσετε την τιμή με μια αναφορά σε άλλη περιοχή, έναν τύπο ή μια ονομαστική περιοχή.

```java
        // Populate source cell B1 with a sample value
        worksheet.getCells().get("B1").putValue(42);
```

> **Γιατί είναι σημαντικό:** Η συνάρτηση `EXPAND` επεκτείνει την *τιμή* του B1 σε έναν μεγαλύτερο πίνακα· εάν το B1 περιέχει τύπο που επιστρέφει περιοχή, το `EXPAND` θα διαδώσει αυτήν την περιοχή αντί αυτού.

## Βήμα 4: Ορίστε τον τύπο EXPAND στο A1

Τώρα εισάγετε τον τύπο `EXPAND` δυναμικού‑πίνακα. Η σύνταξη `=EXPAND(B1,5,3)` λέει στο Excel να δημιουργήσει έναν πίνακα **5 γραμμών επί 3 στηλών** που επαναλαμβάνει την τιμή από το B1.

```java
        // Step 4: Set a formula that expands the range of B1 to a 5‑row by 3‑column array
        worksheet.getCells().get("A1").setFormula("=EXPAND(B1,5,3)");
```

Η συνάρτηση `EXPAND` είναι μέρος της οικογένειας δυναμικών‑πινάκων του Excel που εισήχθη στο Office 365. Η έκδοση Aspose.Cells 24.9+ την αναλύει και την αξιολογεί χωρίς να απαιτείται ενεργή παρουσία του Excel.

## Βήμα 5: Εξαναγκάστε τον υπολογισμό όλων των τύπων

Το Aspose.Cells **δεν** υπολογίζει αυτόματα τους τύπους όταν τους ορίζετε. Πρέπει να καλέσετε ρητά τη μηχανή υπολογισμού.

```java
        // Step 5: Force calculation of all formulas in the workbook
        workbook.calculateFormula();
```

Η κλήση του `calculateFormula()` εξασφαλίζει ότι το αποτέλεσμα του `EXPAND` υλοποιείται στα κελιά του φύλλου εργασίας, καθιστώντας το προσβάσιμο μέσω του API.

## Βήμα 6: Ανακτήστε τις τιμές του επεκταμένου πίνακα

Μετά τον υπολογισμό, κάθε κελί στην επεκταμένη περιοχή περιέχει την επαναλαμβανόμενη τιμή προέλευσης. Μπορείτε να διαβάσετε οποιοδήποτε κελί· το παράδειγμα διαβάζει το πάνω‑αριστερό κελί **A1**.

```java
        // Step 6: Retrieve and display the result of the formula in A1
        String result = worksheet.getCells().get("A1").getStringValue();
        System.out.println("A1 = " + result); // Expected output: A1 = 42

        // Optionally, iterate over the whole 5x3 block to verify the expansion
        for (int row = 0; row < 5; row++) {
            for (int col = 0; col < 3; col++) {
                String cellRef = new CellArea(row, col).format(new Style()));
                // Simpler: use cell name conversion
                String address = CellsHelper.cellIndexToName(row, col);
                String value = worksheet.getCells().get(address).getStringValue();
                System.out.print(value + "\t");
            }
            System.out.println();
        }
    }
}
```

**Αναμενόμενη έξοδος κονσόλας**

```
A1 = 42
42	42	42	
42	42	42	
42	42	42	
42	42	42	
42	42	42	
```

Ο βρόχος εκτυπώνει ολόκληρο τον πίνακα 5 × 3, επιβεβαιώνοντας ότι η συνάρτηση `EXPAND` διπλότυπη την τιμή προέλευσης στις ζητούμενες διαστάσεις.

## Βήμα 7: Αποθηκεύστε το βιβλίο εργασίας (προαιρετικό)

Αν θέλετε να ελέγξετε το αρχείο στο Excel, αποθηκεύστε το στο δίσκο. Το αποθηκευμένο αρχείο θα εμφανίζει τον ίδιο επεκταμένο πίνακα όταν ανοίξει σε πρόσφατη έκδοση του Excel.

```java
        // Save the workbook for manual inspection
        workbook.save("ExpandFunctionDemo.xlsx");
    }
}
```

Η αποθήκευση είναι προαιρετική για αυτοματοποιημένα pipelines· το βιβλίο εργασίας στη μνήμη είναι επαρκές για περαιτέρω επεξεργασία (π.χ., ροή σε πελάτη web).

## Συνηθισμένες παραλλαγές και ειδικές περιπτώσεις

| Σενάριο | Πώς να προσαρμόσετε τον κώδικα |
|----------|-----------------------|
| **Το κελί προέλευσης περιέχει μια περιοχή** | Ορίστε το `B1` σε τύπο όπως `=A10:C12` και διατηρήστε την ίδια κλήση `EXPAND`; ο resulting πίνακας θα ταιριάζει με το μέγεθος της περιοχής προέλευσης πριν την επέκταση. |
| **Δυναμικός αριθμός γραμμών ή στηλών** | Αντικαταστήστε τους σκληρά κωδικοποιημένους αριθμούς με αναφορές κελιών, π.χ., `=EXPAND(B1, D1, E1)`, όπου τα `D1` και `E1` περιέχουν τις επιθυμητές διαστάσεις. |
| **Χρήση ονομαστικών περιοχών** | Ορίστε μια ονομαστική περιοχή στο βιβλίο εργασίας (`workbook.getNames().add("Source", "Sheet1!B1")`) και αναφερθείτε σε αυτήν στον τύπο: `=EXPAND(Source,5,3)`. |
| **Μεγάλοι πίνακες** | Για πίνακες μεγαλύτερους από 10 000 κελιά, αυξήστε τον προϋπολογισμό μνήμης της μηχανής υπολογισμού: `workbook.getSettings().setMemorySetting(MemorySetting.MEMORY_PREFERENCE);`. |
| **Σφάλματα τύπου** | Μετά το `calculateFormula()`, ελέγξτε το `worksheet.getCells().get("A1").getErrorValue()` για να εντοπίσετε σφάλματα `#VALUE!` ή `#SPILL!` που μπορεί να προκύψουν από ανεπαρκή χώρο. |

## Συμβουλές για αξιόπιστη αυτοματοποίηση Excel με Java

* **Επικυρώστε την έκδοση του Excel** – το `EXPAND` λειτουργεί μόνο σε Excel 365/2021 ή νεότερο. Εάν το κοινό-στόχος μπορεί να χρησιμοποιεί παλαιότερες εκδόσεις, εξετάστε την επιστροφή σε χειροκίνητη δημιουργία πίνακα.
* **Αποκτήστε την άδεια νωρίς** – Εφαρμόστε την άδεια Aspose.Cells πριν δημιουργήσετε το βιβλίο εργασίας (`License lic = new License(); lic.setLicense("Aspose.Total.Java.lic");`) για να αποφύγετε υδατογραφήματα αξιολόγησης.
* **Ασφάλεια νήματος** – Κάθε αντικείμενο `Workbook` περιορίζεται σε ένα μόνο νήμα. Επαναχρησιμοποιήστε το αντικείμενο μόνο εντός αυτού του νήματος για να αποφύγετε συνθήκες αγώνα.
* **Απόδοση** – Όταν επεξεργάζεστε πολλά βιβλία εργασίας, επαναχρησιμοποιήστε μια ενιαία `CalculationEngine` (`workbook.getSettings().setCalculateFormulaEngine(CalculationEngineType.JAVA);`) για να μειώσετε το κόστος.

## Συμπέρασμα

Τώρα γνωρίζετε πώς να **χρησιμοποιήσετε τη συνάρτηση EXPAND στο Excel** από τη Java χρησιμοποιώντας το Aspose.Cells. Ο οδηγός σας οδήγησε στη δημιουργία ενός βιβλίου εργασίας, στην εισαγωγή ενός τύπου `EXPAND` δυναμικού‑πίνακα, στην εξαναγκασμένη εκτέλεση υπολογισμού και στην ανάγνωση των επεκταμένων τιμών. Ακολουθώντας αυτά τα βήματα, μπορείτε να ενσωματώσετε ισχυρούς τύπους Excel σε οποιαδήποτε ροή εργασίας αναφορών ή επεξεργασίας δεδομένων βασισμένη στη Java.

Στη συνέχεια, εξερευνήστε συναφή θέματα όπως τεχνικές **δυναμικού πίνακα Excel** (`SEQUENCE`, `FILTER`, `SORT`) και πιο προχωρημένα μοτίβα **αυτοματοποίησης Excel με Java** όπως η ροή μεγάλων συνόλων δεδομένων ή η ενσωμάτωση με Apache POI για παλαιότερες μορφές. Πειραματιστείτε με διαφορετικές περιοχές προέλευσης, μεταβλητές διαστάσεις και διαχείριση σφαλμάτων για να κυριαρχήσετε στην αυτοματοποίηση τύπων Excel με Java.

## Τι Θα Πρέπει Να Μάθετε Στη Σύντομη Μελλοντική

Τα παρακάτω tutorials καλύπτουν στενά συναφή θέματα που βασίζονται στις τεχνικές που παρουσιάστηκαν σε αυτόν τον οδηγό. Κάθε πόρος περιλαμβάνει πλήρη παραδείγματα κώδικα με βήμα‑βήμα εξηγήσεις για να σας βοηθήσουν να κατακτήσετε πρόσθετα χαρακτηριστικά του API και να εξερευνήσετε εναλλακτικές προσεγγίσεις υλοποίησης στα δικά σας έργα.

- [Επέκταση Πίνακα στο Excel με Java – Οδηγός Βήμα‑βήμα](/cells/english/java/spreadsheet-automation/expand-array-in-excel-with-java-step-by-step-guide/)
- [Δυναμικοί Τύποι Πίνακα σε Java: Δημιουργία Βιβλίου Εργασίας Excel και Υπολογισμός Όλων των Τύπων](/cells/english/java/calculation-engine/dynamic-array-formulas-in-java-create-excel-workbook-and-cal/)
- [Πώς να Χρησιμοποιήσετε τη SEQUENCE σε Βιβλίο Εργασίας Excel με Java – Οδηγός Βήμα‑βήμα](/cells/english/java/formulas-functions/how-to-use-sequence-in-java-excel-workbook-step-by-step-guid/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}