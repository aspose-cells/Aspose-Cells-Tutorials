---
category: general
date: 2026-12-02
description: Πώς να αντιγράψετε πίνακες Pivot στο Excel με το Aspose.Cells Java. Μάθετε
  πώς να αντιγράψετε γραμμές, να διατηρήσετε τους πίνακες Pivot και να αποθηκεύσετε
  το βιβλίο εργασίας αποδοτικά.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to duplicate pivot
- how to copy rows
- copy rows excel workbook
- copy rows with pivot
- aspose.cells copy rows
language: el
lastmod: 2026-12-02
og_description: Πώς να αντιγράψετε πίνακες Pivot χρησιμοποιώντας το Aspose.Cells Java.
  Ακολουθήστε αυτόν τον οδηγό βήμα‑βήμα για να αντιγράψετε γραμμές, να διατηρήσετε
  τον πίνακα Pivot αμετάβλητο και να αποθηκεύσετε το βιβλίο εργασίας.
og_image_alt: Screenshot showing how to duplicate pivot tables by copying rows in
  an Excel workbook
og_title: Δημιουργία διπλότυπων πινάκων Pivot στο Excel με το Aspose.Cells Java
schemas:
- author: Aspose
  dateModified: '2026-12-02'
  description: How to duplicate pivot tables in Excel with Aspose.Cells Java. Learn
    how to copy rows, preserve pivots, and save the workbook efficiently.
  headline: How to duplicate pivot tables using Aspose.Cells Java
  type: TechArticle
- description: How to duplicate pivot tables in Excel with Aspose.Cells Java. Learn
    how to copy rows, preserve pivots, and save the workbook efficiently.
  name: How to duplicate pivot tables using Aspose.Cells Java
  steps:
  - name: Common variations
    text: '| Variation | Code snippet | When to use | |-----------|--------------|-------------|
      | Copy a different range | `worksheet.getCells().copyRows(5, 10, 50);` | When
      the pivot starts at a later row. | | Preserve original formatting only | `CopyOptions
      options = new CopyOptions(); options.setPasteType('
  - name: 1. Multiple pivot tables on the same sheet
    text: 'If the source range includes more than one pivot, `copyRows` duplicates
      **all** pivots in that range. To copy a single pivot, isolate its range first:'
  - name: 2. Large workbooks
    text: Copying thousands of rows can consume memory. Use `Workbook.setMemorySetting(MemorySetting.MEMORY_PREFERENCE)`
      to let Aspose.Cells work in a low‑memory mode.
  - name: 3. Preserving formulas that reference the original pivot
    text: 'Formulas that point to the original pivot remain unchanged. If you need
      them to reference the new pivot, adjust the formulas after copying:'
  - name: 4. When the pivot uses an external data source
    text: The duplicated pivot continues to use the same external connection. Ensure
      the connection is still valid, or recreate it using `PivotTable.setDataSource()`.
  - name: 5. Copying rows without a pivot
    text: If the source range does **not** contain a pivot, `copyRows` behaves like
      a normal row copy. This is useful when you want to **copy rows excel workbook**
      for other purposes, such as moving header rows.
  type: HowTo
- questions:
  - answer: Yes. By default Aspose.Cells copies values, formulas, formats, and merged
      cells. Use `CopyOptions` to change this behavior.
    question: Does `copyRows` also copy cell styles?
  - answer: Not directly with `copyRows`. Instead, copy the range to a `Range` object
      and then use `range.copy(anotherWorksheet.getCells())`.
    question: Can I copy rows to a different worksheet?
  - answer: 'The method overwrites existing rows starting at the destination index.
      Clear the target rows first if you need to preserve them. ## Conclusion You
      now know **how to duplicate pivot** tables in an Excel workbook by using Aspose.Cells
      Java’s `copyRows` method {{< /blocks/products/pf/tutorial-page-sect'
    question: What if the destination row already contains data?
  type: FAQPage
tags:
- Aspose.Cells
- Java
- Excel automation
- Pivot tables
title: Πώς να αντιγράψετε πίνακες Pivot χρησιμοποιώντας το Aspose.Cells Java
url: /el/java/excel-pivot-tables/how-to-duplicate-pivot-tables-using-aspose-cells-java/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Πώς να αντιγράψετε πίνακες pivot χρησιμοποιώντας το Aspose.Cells Java

Αν χρειάζεστε **how to duplicate pivot** πίνακες σε ένα βιβλίο εργασίας Excel, αυτός ο οδηγός σας δείχνει μια πλήρη, έτοιμη‑για‑εκτέλεση λύση. Αντιγράφοντας τις γραμμές που περιέχουν το αρχικό pivot, το Aspose.Cells δημιουργεί αυτόματα ένα αντίγραφο pivot στη νέα θέση, διατηρώντας όλες τις συνδέσεις δεδομένων και τη μορφοποίηση.

Η αντιγραφή γραμμών στο Excel μπορεί να είναι δύσκολη όταν εμπλέκεται ένας πίνακας pivot, αλλά το Aspose.Cells διαχειρίζεται τη λογική του εύρους για εσάς. Στις παρακάτω ενότητες θα δείτε πώς να **how to copy rows**, διατηρήσετε το pivot αμετάβλητο και αποθηκεύσετε το τροποποιημένο αρχείο—όλα με απλό κώδικα Java.

## Προαπαιτούμενα

- Java 17 (ή νεότερη) εγκατεστημένη και ρυθμισμένη στο IDE σας.
- Aspose.Cells for Java 23.9 ή νεότερη. Μπορείτε να την αποκτήσετε από το [Aspose website](https://purchase.aspose.com/).
- Ένα βιβλίο εργασίας Excel (`input.xlsx`) που περιέχει τουλάχιστον έναν πίνακα pivot στο πρώτο φύλλο εργασίας.
- Βασική εξοικείωση με τη δομή έργου Java και τη διαχείριση εξαρτήσεων Maven/Gradle.

## Βήμα 1: Φόρτωση του βιβλίου εργασίας που περιέχει τον πίνακα pivot

Η πρώτη ενέργεια είναι το άνοιγμα του πηγαίου βιβλίου εργασίας. Το Aspose.Cells διαβάζει το αρχείο σε ένα αντικείμενο `Workbook`, παρέχοντάς σας πρόσβαση σε κάθε φύλλο εργασίας, κελί και πίνακα pivot.

```java
import com.aspose.cells.*;

public class CopyPivotTableTutorial {
    public static void main(String[] args) throws Exception {
        // Load the workbook that contains the pivot table
        Workbook workbook = new Workbook("YOUR_DIRECTORY/input.xlsx");
```

**Γιατί είναι σημαντικό:** Η φόρτωση του αρχείου δημιουργεί μια αναπαράσταση στη μνήμη, ώστε οι επόμενες λειτουργίες όπως **copy rows with pivot** να εκτελούνται χωρίς να τροποποιείται το αρχικό αρχείο στο δίσκο.

## Βήμα 2: Πρόσβαση στο φύλλο εργασίας όπου βρίσκεται το pivot

Τα περισσότερα βιβλία εργασίας τοποθετούν το pivot στο πρώτο φύλλο, αλλά μπορείτε να επιλέξετε οποιοδήποτε φύλλο με βάση το δείκτη ή το όνομα. Εδώ παίρνουμε το πρώτο φύλλο εργασίας (`0`‑based index).

```java
        // Access the first worksheet where the pivot table resides
        Worksheet worksheet = workbook.getWorksheets().get(0);
```

**Συμβουλή:** Εάν έχετε πολλαπλά pivots, χρησιμοποιήστε `worksheet.getPivotTables().get(index)` για να στοχεύσετε ένα συγκεκριμένο πριν την αντιγραφή γραμμών.

## Βήμα 3: Αντιγραφή γραμμών 0‑20 για εκκίνηση στη γραμμή 30 (αντιγραφή του pivot)

Η μέθοδος `copyRows` αντιγράφει ένα ολόκληρο μπλοκ γραμμών, συμπεριλαμβανομένων τυχόν ενσωματωμένων πινάκων pivot. Η κλήση παρακάτω αντιγράφει τις γραμμές 0‑20 και εισάγει το αντίγραφο αρχίζοντας από τη γραμμή 30.

```java
        // Copy rows 0‑20 to start at row 30.
        // This range copy also duplicates the pivot table within the new area.
        worksheet.getCells().copyRows(0, 20, 30);
```

**Πώς λειτουργεί:**  
- `firstRow` = 0 – ο δείκτης της πρώτης γραμμής προς αντιγραφή (μηδενική βάση).  
- `totalRows` = 20 – αριθμός γραμμών προς αντιγραφή.  
- `newRowIndex` = 30 – η αρχική γραμμή προορισμού.  

Επειδή το εύρος προέλευσης περιέχει ένα pivot, το Aspose.Cells δημιουργεί αυτόματα έναν νέο ορισμό pivot στην περιοχή προορισμού. Αυτό είναι το βασικό στοιχείο του **how to duplicate pivot** χωρίς να χρειάζεται να δημιουργήσετε ξανά το cache του pivot.

### Συνηθισμένες παραλλαγές

| Παραλλαγή | Κώδικας | Πότε να χρησιμοποιηθεί |
|-----------|---------|------------------------|
| Αντιγραφή διαφορετικού εύρους | `worksheet.getCells().copyRows(5, 10, 50);` | Όταν το pivot ξεκινά σε πιο χαμηλή γραμμή. |
| Διατήρηση μόνο της αρχικής μορφοποίησης | `CopyOptions options = new CopyOptions(); options.setPasteType(PasteType.ALL); worksheet.getCells().copyRows(0, 20, 30, options);` | Αν χρειάζεστε λεπτομερή έλεγχο του τι αντιγράφεται. |
| Αντιγραφή πολλαπλών pivots | Loop over `worksheet.getPivotTables()` and call `copyRows` for each pivot’s range. | Βιβλία εργασίας με πολλούς πίνακες pivot στο ίδιο φύλλο. |

## Βήμα 4: Αποθήκευση του τροποποιημένου βιβλίου εργασίας

Μετά την ενέργεια αντιγραφής, γράψτε το βιβλίο εργασίας πίσω στο δίσκο. Μπορείτε να αντικαταστήσετε το αρχικό αρχείο ή να δημιουργήσετε ένα νέο.

```java
        // Save the modified workbook with the copied pivot table
        workbook.save("YOUR_DIRECTORY/output.xlsx");
    }
}
```

**Επαλήθευση αποτελέσματος:** Ανοίξτε το `output.xlsx` στο Excel. Θα δείτε τον αρχικό πίνακα pivot αμετάβλητο, καθώς και ένα δεύτερο pivot που ξεκινά στη γραμμή 31 (επειδή οι γραμμές είναι μηδενικής βάσης, η γραμμή 30 είναι η 31η). Όλα τα πεδία δεδομένων, τα φίλτρα και τα υπολογιζόμενα στοιχεία διατηρούνται.

## Πλήρες, εκτελέσιμο παράδειγμα

Συνδυάζοντας τα κομμάτια, εδώ είναι το πλήρες πρόγραμμα που μπορείτε να επικολλήσετε σε μια κλάση Java και να το εκτελέσετε αμέσως:

```java
import com.aspose.cells.*;

public class CopyPivotTableTutorial {
    public static void main(String[] args) throws Exception {
        // 1️⃣ Load the workbook that contains the pivot table
        Workbook workbook = new Workbook("YOUR_DIRECTORY/input.xlsx");

        // 2️⃣ Access the first worksheet where the pivot table resides
        Worksheet worksheet = workbook.getWorksheets().get(0);

        // 3️⃣ Copy rows 0‑20 to start at row 30.
        //    This duplicates the pivot table together with its data.
        worksheet.getCells().copyRows(0, 20, 30);

        // 4️⃣ Save the modified workbook with the copied pivot table
        workbook.save("YOUR_DIRECTORY/output.xlsx");
    }
}
```

**Αναμενόμενο αποτέλεσμα:**  
- `output.xlsx` περιέχει τον αρχικό pivot στην αρχική του θέση.  
- Ένα δεύτερο pivot εμφανίζεται αρχίζοντας από τη γραμμή 31, αντικατοπτρίζοντας την αρχική διάταξη και πηγή δεδομένων.  

Τώρα μπορείτε να χρησιμοποιήσετε το αντίγραφο του pivot για συγκριτική ανάλυση, αναφορά διαφορετικών χρονικών περιόδων ή απλώς ως εφεδρικό αντίγραφο.

## Περιπτώσεις άκρων και συμβουλές βέλτιστων πρακτικών

### 1. Πολλαπλοί πίνακες pivot στο ίδιο φύλλο
Εάν το εύρος προέλευσης περιλαμβάνει περισσότερα από ένα pivots, το `copyRows` αντιγράφει **όλα** τα pivots σε αυτό το εύρος. Για να αντιγράψετε ένα μόνο pivot, απομονώστε πρώτα το εύρος του:

```java
int pivotStart = worksheet.getPivotTables().get(0).getRow();
int pivotRows = worksheet.getPivotTables().get(0).getRowCount();
worksheet.getCells().copyRows(pivotStart, pivotRows, newRow);
```

### 2. Μεγάλα βιβλία εργασίας
Η αντιγραφή χιλιάδων γραμμών μπορεί να καταναλώσει μνήμη. Χρησιμοποιήστε `Workbook.setMemorySetting(MemorySetting.MEMORY_PREFERENCE)` για να επιτρέψετε στο Aspose.Cells να λειτουργεί σε λειτουργία χαμηλής μνήμης.

### 3. Διατήρηση τύπων που αναφέρονται στο αρχικό pivot
Οι τύποι που δείχνουν στο αρχικό pivot παραμένουν αμετάβλητοι. Εάν χρειάζεται να δείχνουν στο νέο pivot, προσαρμόστε τους τύπους μετά την αντιγραφή:

```java
worksheet.getCells().replace("\\$A\\$1", "$A$31", new ReplaceOptions(ReplaceOptions.REGEX));
```

### 4. Όταν το pivot χρησιμοποιεί εξωτερική πηγή δεδομένων
Το αντίγραφο του pivot συνεχίζει να χρησιμοποιεί την ίδια εξωτερική σύνδεση. Βεβαιωθείτε ότι η σύνδεση είναι ακόμη έγκυρη, ή δημιουργήστε την ξανά χρησιμοποιώντας `PivotTable.setDataSource()`.

### 5. Αντιγραφή γραμμών χωρίς pivot
Εάν το εύρος προέλευσης **δεν** περιέχει pivot, το `copyRows` λειτουργεί όπως μια κανονική αντιγραφή γραμμών. Αυτό είναι χρήσιμο όταν θέλετε να **copy rows excel workbook** για άλλους σκοπούς, όπως η μετακίνηση γραμμών κεφαλίδας.

## Συχνές ερωτήσεις

**Ε: Αντιγράφει το `copyRows` επίσης και τα στυλ των κελιών;**  
Α: Ναι. Από προεπιλογή το Aspose.Cells αντιγράφει τιμές, τύπους, μορφοποιήσεις και συγχωνευμένα κελιά. Χρησιμοποιήστε `CopyOptions` για να αλλάξετε αυτή τη συμπεριφορά.

**Ε: Μπορώ να αντιγράψω γραμμές σε διαφορετικό φύλλο εργασίας;**  
Α: Δεν είναι άμεσα δυνατό με το `copyRows`. Αντ' αυτού, αντιγράψτε το εύρος σε ένα αντικείμενο `Range` και στη συνέχεια χρησιμοποιήστε `range.copy(anotherWorksheet.getCells())`.

**Ε: Τι γίνεται αν η γραμμή προορισμού περιέχει ήδη δεδομένα;**  
Α: Η μέθοδος αντικαθιστά τις υπάρχουσες γραμμές ξεκινώντας από το δείκτη προορισμού. Καθαρίστε πρώτα τις γραμμές-στόχο εάν χρειάζεται να τις διατηρήσετε.

## Συμπέρασμα

Τώρα γνωρίζετε **how to duplicate pivot** πίνακες σε ένα βιβλίο εργασίας Excel χρησιμοποιώντας τη μέθοδο `copyRows` του Aspose.Cells Java.

## Τι θα πρέπει να μάθετε στη συνέχεια;

Τα παρακάτω tutorials καλύπτουν στενά σχετιζόμενα θέματα που βασίζονται στις τεχνικές που παρουσιάζονται σε αυτόν τον οδηγό. Κάθε πόρος περιλαμβάνει πλήρη παραδείγματα κώδικα με βήμα‑βήμα εξηγήσεις για να σας βοηθήσουν να κατακτήσετε πρόσθετες δυνατότητες του API και να εξερευνήσετε εναλλακτικές προσεγγίσεις υλοποίησης στα δικά σας έργα.

- [How to copy pivot table in Java with Aspose.Cells – step‑by‑step guide](/cells/english/java/excel-pivot-tables/how-to-copy-pivot-table-in-java-with-aspose-cells-step-by-st/)
- [How to copy pivot tables between Excel workbooks in Java](/cells/english/java/excel-pivot-tables/how-to-copy-pivot-tables-between-excel-workbooks-in-java/)
- [How to Create Pivot Tables in Excel Using Aspose.Cells for Java&#58; A Comprehensive Guide](/cells/english/java/data-analysis/create-pivot-tables-excel-aspose-cells-java/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}