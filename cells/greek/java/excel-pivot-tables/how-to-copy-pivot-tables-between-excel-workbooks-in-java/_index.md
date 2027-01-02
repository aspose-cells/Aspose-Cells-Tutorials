---
category: general
date: 2027-01-01
description: Πώς να αντιγράψετε πίνακες Pivot σε Java χρησιμοποιώντας το Aspose.Cells.
  Μάθετε πώς να διπλασιάζετε πίνακες Pivot, να ορίζετε την περιοχή του πίνακα Pivot
  και να αντιγράφετε την περιοχή μεταξύ βιβλίων εργασίας.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to copy pivot
- duplicate pivot table
- duplicate excel pivot
- define pivot table range
- copy range between workbooks
language: el
lastmod: 2027-01-01
og_description: Πώς να αντιγράψετε πίνακες Pivot σε Java με το Aspose.Cells. Αυτός
  ο οδηγός σας δείχνει πώς να διπλασιάσετε πίνακες Pivot, να ορίσετε την περιοχή του
  πίνακα Pivot και να αντιγράψετε την περιοχή μεταξύ βιβλίων εργασίας.
og_image_alt: Screenshot showing how to copy pivot tables between Excel workbooks
  in Java
og_title: Πώς να αντιγράψετε πίνακες Pivot μεταξύ βιβλίων εργασίας Excel σε Java
schemas:
- author: Aspose
  dateModified: '2027-01-01'
  description: How to copy pivot tables in Java using Aspose.Cells. Learn to duplicate
    pivot tables, define pivot table range, and copy range between workbooks.
  headline: How to copy pivot tables between Excel workbooks in Java
  type: TechArticle
- description: How to copy pivot tables in Java using Aspose.Cells. Learn to duplicate
    pivot tables, define pivot table range, and copy range between workbooks.
  name: How to copy pivot tables between Excel workbooks in Java
  steps:
  - name: '**Loads** the source file (`source.xlsx`).'
    text: '**Loads** the source file (`source.xlsx`).'
  - name: '**Defines** the exact area that holds the pivot (`A1:G20`).'
    text: '**Defines** the exact area that holds the pivot (`A1:G20`).'
  - name: '**Creates** a brand‑new workbook to avoid cache collisions.'
    text: '**Creates** a brand‑new workbook to avoid cache collisions.'
  - name: '**Copies** the range from source to destination, preserving the pivot definition.'
    text: '**Copies** the range from source to destination, preserving the pivot definition.'
  - name: '**Saves** the result as `dest.xlsx`.'
    text: '**Saves** the result as `dest.xlsx`.'
  type: HowTo
tags:
- Java
- Aspose.Cells
- Excel automation
- Pivot tables
title: Πώς να αντιγράψετε πίνακες Pivot μεταξύ βιβλίων εργασίας Excel με Java
url: /el/java/excel-pivot-tables/how-to-copy-pivot-tables-between-excel-workbooks-in-java/
---

# Πώς να αντιγράψετε pivot tables μεταξύ βιβλίων εργασίας Excel σε Java

Αν χρειάζεστε να **αντιγράψετε pivot** tables από ένα βιβλίο εργασίας σε άλλο, αυτός ο οδηγός σας παρέχει μια πλήρη, έτοιμη προς εκτέλεση λύση. Είτε δημιουργείτε μια μηχανή αναφορών είτε αυτοματοποιείτε τη συγκέντρωση δεδομένων, θα δείτε ακριβώς πώς να αντιγράψετε έναν pivot table χωρίς να χάσετε τον ορισμό ή τη μορφοποίηση του.

Η αντιγραφή ενός pivot table είναι κάτι περισσότερο από τη μετακίνηση ακατέργαστων κελιών· πρέπει να διατηρήσετε την cache του pivot και το υποκείμενο εύρος. Στα παρακάτω βήματα θα **αντιγράψουμε αντικείμενα pivot table**, **ορίσουμε το εύρος του pivot table** και **αντιγράψουμε το εύρος μεταξύ βιβλίων εργασίας** χρησιμοποιώντας τη βιβλιοθήκη Aspose.Cells for Java.

## Τι θα χρειαστείτε

- Java 17 ή νεότερη (ο κώδικας συντάσσεται επίσης με JDK 8+)
- Aspose.Cells for Java (έκδοση 23.10 ή νεότερη) – προσθέστε την εξάρτηση Maven που φαίνεται στο πρώτο μπλοκ κώδικα
- Δύο αρχεία Excel: ένα βιβλίο εργασίας προέλευσης που περιέχει τον pivot table και ένα κενό βιβλίο εργασίας προορισμού (το tutorial δημιουργεί αυτόματα το προορισμό)

## Βήμα 1: Προσθέστε το Aspose.Cells στο έργο σας

```xml
<!-- pom.xml -->
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-cells</artifactId>
    <version>23.10</version>
</dependency>
```

Η προσθήκη της εξάρτησης καθιστά διαθέσιμες τις κλάσεις `Workbook`, `Worksheet` και `Range`. Μετά την ολοκλήρωση της κατασκευής, μπορείτε να αρχίσετε να γράφετε κώδικα Java που **αντιγράφει δεδομένα pivot**.

## Βήμα 2: Φορτώστε το βιβλίο εργασίας προέλευσης και εντοπίστε το εύρος του pivot table

```java
import com.aspose.cells.*;

public class PivotCopyDemo {
    public static void main(String[] args) throws Exception {

        // Load the source workbook that already contains a pivot table
        Workbook sourceWorkbook = new Workbook("YOUR_DIRECTORY/source.xlsx");

        // Get the first worksheet (adjust the index if your pivot lives elsewhere)
        Worksheet sourceWorksheet = sourceWorkbook.getWorksheets().get(0);

        // Define the range that encloses the entire pivot table.
        // This is the essential part of "define pivot table range".
        Range pivotRange = sourceWorksheet.getCells().createRange("A1:G20");

        // -------------------------------------------------------------
        // From here we will duplicate the pivot table into a new workbook.
        // -------------------------------------------------------------
```

**Γιατί ορίζουμε το εύρος**: Το Aspose.Cells αντιμετωπίζει έναν pivot table ως μια ομαδοποιημένη ομάδα κελιών. Δημιουργώντας ρητά ένα `Range` που καλύπτει τον pivot, εγγυόμαστε ότι η cache και οι ρυθμίσεις πεδίων μεταφέρονται μαζί με τα δεδομένα. Η παράλειψη αυτού του βήματος συχνά οδηγεί σε απλή αντιγραφή τιμών, κάτι που αναιρεί το σκοπό των λειτουργιών **αντιγραφής excel pivot**.

## Βήμα 3: Δημιουργήστε το βιβλίο εργασίας προορισμού

```java
        // Create an empty workbook that will receive the copied pivot
        Workbook destinationWorkbook = new Workbook();
        Worksheet destinationWorksheet = destinationWorkbook.getWorksheets().get(0);
```

Η δημιουργία ενός νέου βιβλίου εργασίας εξασφαλίζει ότι ο προορισμός δεν περιέχει ήδη μια συγκρουόμενη cache pivot. Αυτή η προσέγγιση είναι ο πιο ασφαλής τρόπος για **αντιγραφή αντικειμένων pivot table**.

## Βήμα 4: Αντιγράψτε το ορισμένο εύρος – ο πυρήνας του «αντιγράψτε εύρος μεταξύ βιβλίων εργασίας»

```java
        // Perform the actual copy. The source range includes the pivot definition.
        destinationWorksheet.getCells().copyRange(
                pivotRange,
                destinationWorksheet.getCells().createRange("A1")
        );

        // Save the new workbook
        destinationWorkbook.save("YOUR_DIRECTORY/dest.xlsx");
    }
}
```

Η μέθοδος `copyRange` αντιγράφει όλα τα περιεχόμενα του `pivotRange`, συμπεριλαμβανομένης της cache του pivot, των ρυθμίσεων πεδίων και της μορφοποίησης. Μετά από αυτή την κλήση, το βιβλίο εργασίας προορισμού περιέχει ένα **αντιγραμμένο excel pivot** που συμπεριφέρεται ακριβώς όπως το αρχικό.

### Τι κάνει ο κώδικας, βήμα προς βήμα

1. **Φορτώνει** το αρχείο προέλευσης (`source.xlsx`).  
2. **Ορίζει** την ακριβή περιοχή που περιέχει τον pivot (`A1:G20`).  
3. **Δημιουργεί** ένα ολοκαίνουργιο βιβλίο εργασίας για να αποφύγει συγκρούσεις cache.  
4. **Αντιγράφει** το εύρος από την προέλευση στον προορισμό, διατηρώντας τον ορισμό του pivot.  
5. **Αποθηκεύει** το αποτέλεσμα ως `dest.xlsx`.

## Βήμα 5: Επαληθεύστε τον αντιγραμμένο pivot

Ανοίξτε το `dest.xlsx` στο Excel:

- Ο pivot table εμφανίζεται στο κελί `A1` του πρώτου φύλλου.  
- Η ανανέωση του pivot δείχνει την ίδια πηγή δεδομένων με το αρχικό.  
- Η μορφοποίηση (πλάτη στηλών, μορφές αριθμών) παραμένει αμετάβλητη.

Αν χρειάζεται να αντιγράψετε πολλαπλούς pivots, επαναλάβετε το **Βήμα 2** με τις κατάλληλες διευθύνσεις εύρους και καλέστε `copyRange` για καθέναν.

## Διαχείριση κοινών ειδικών περιπτώσεων

| Κατάσταση | Πώς να το αντιμετωπίσετε |
|-----------|--------------------------|
| **Ο pivot χρησιμοποιεί εξωτερική πηγή δεδομένων** | Μετά την αντιγραφή, καλέστε `pivotTable.refresh()` για να επανασυνδέσετε, ή ορίστε χειροκίνητα την πηγή δεδομένων με `pivotTable.setDataSource("Sheet1!A1:D100")`. |
| **Πολλαπλά φύλλα εργασίας περιέχουν σχετικούς pivots** | Δημιουργήστε ένα φύλλο εργασίας προορισμού για κάθε φύλλο προέλευσης, στη συνέχεια αντιγράψτε το εύρος στο αντίστοιχο φύλλο. |
| **Διατήρηση slicers ή timelines** | Τα slicers είναι ξεχωριστά αντικείμενα· αντιγράψτε τα με `destinationWorksheet.getShapes().addCopy(sourceWorksheet.getShapes().get(i))`. |
| **Μεγάλα βιβλία εργασίας (> 10 MB)** | Χρησιμοποιήστε `WorkbookSettings.setMemorySetting(MemorySetting.MEMORY_PREFERENCE)` πριν τη φόρτωση για να μειώσετε την πίεση μνήμης. |

Αυτές οι παραλλαγές διατηρούν τη λογική **αντιγραφής excel pivot** σας ανθεκτική σε πραγματικά σενάρια.

## Συμβουλή επαγγελματία: Χρησιμοποιήστε ονομασμένα εύρη για αντιγραφή με προοπτική στο μέλλον

Αντί να κωδικοποιείτε σκληρά το `"A1:G20"`, ορίστε ένα ονομασμένο εύρος στο βιβλίο εργασίας προέλευσης (π.χ., `PivotArea`). Στη συνέχεια ανακτήστε το με:

```java
Name pivotName = sourceWorkbook.getWorksheets().getNames().get("PivotArea");
Range pivotRange = pivotName.getRange();
```

Τα ονομασμένα εύρη προσαρμόζονται αυτόματα αν ο pivot επεκταθεί, έτσι το σενάριό σας **για αντιγραφή pivot** παραμένει έγκυρο χωρίς αλλαγές κώδικα.

## Πλήρες, εκτελέσιμο παράδειγμα

```java
import com.aspose.cells.*;

public class PivotCopyDemo {
    public static void main(String[] args) throws Exception {

        // 1️⃣ Load the source workbook containing the pivot table
        Workbook sourceWorkbook = new Workbook("YOUR_DIRECTORY/source.xlsx");
        Worksheet sourceWorksheet = sourceWorkbook.getWorksheets().get(0);

        // 2️⃣ Define the range that includes the pivot table (define pivot table range)
        Range pivotRange = sourceWorksheet.getCells().createRange("A1:G20");

        // 3️⃣ Create a fresh destination workbook
        Workbook destinationWorkbook = new Workbook();
        Worksheet destinationWorksheet = destinationWorkbook.getWorksheets().get(0);

        // 4️⃣ Copy the defined range – this is the core of copy range between workbooks
        destinationWorksheet.getCells().copyRange(
                pivotRange,
                destinationWorksheet.getCells().createRange("A1")
        );

        // 5️⃣ Save the result
        destinationWorkbook.save("YOUR_DIRECTORY/dest.xlsx");

        System.out.println("Pivot table successfully duplicated!");
    }
}
```

Η εκτέλεση του προγράμματος εκτυπώνει *«Ο pivot table αντιγράφηκε επιτυχώς!»* και παράγει το `dest.xlsx` με ακριβή αντίγραφο του αρχικού pivot. Αυτό το πλήρες απόσπασμα ικανοποιεί την απαίτηση **για αντιγραφή pivot** χωρίς την ανάγκη εξωτερικών σεναρίων.

## Συμπέρασμα

Τώρα γνωρίζετε **πώς να αντιγράψετε pivot** tables μεταξύ βιβλίων εργασίας Excel σε Java. Με το **ορισμό του εύρους του pivot table**, τη χρήση του **copy range between workbooks** και την αποθήκευση του αποτελέσματος, επιτυγχάνετε μια αξιόπιστη ροή εργασίας **αντιγραφής pivot table**. Από εδώ μπορείτε:

- Να επεκτείνετε το σενάριο για να διαχειριστεί πολλαπλούς pivots ή φύλλα εργασίας.  
- Να ενσωματώσετε την αντιγραφή slicer για πιο πλούσια αλληλεπίδραση.  
- Να αυτοματοποιήσετε τη διαδικασία σε εργασία batch που ενοποιεί δεκάδες αναφορές.

Νιώστε ελεύθεροι να πειραματιστείτε με τις παραπάνω παραλλαγές και να μοιραστείτε τις επιτυχίες σας στα σχόλια. Καλή προγραμματιστική!

## Τι θα πρέπει να μάθετε στη συνέχεια;

Τα παρακάτω tutorials καλύπτουν στενά σχετικές θεματικές που βασίζονται στις τεχνικές που παρουσιάζονται σε αυτόν τον οδηγό. Κάθε πόρος περιλαμβάνει πλήρη παραδείγματα κώδικα με βήμα‑βήμα εξηγήσεις για να σας βοηθήσουν να κατακτήσετε πρόσθετες δυνατότητες API και να εξερευνήσετε εναλλακτικές προσεγγίσεις υλοποίησης στα δικά σας έργα.

- [Αντιγραφή Pivot Table μεταξύ βιβλίων εργασίας – Οδηγός βήμα‑βήμα Java](/cells/english/java/excel-pivot-tables/copy-pivot-table-between-workbooks-step-by-step-java-guide/)
- [Πώς να αντιγράψετε pivot tables χρησιμοποιώντας Aspose.Cells Java](/cells/english/java/excel-pivot-tables/how-to-duplicate-pivot-tables-using-aspose-cells-java/)
- [Πώς να αντιγράψετε έναν pivot table μεταξύ φύλλων εργασίας σε Java](/cells/english/java/excel-pivot-tables/how-to-copy-a-pivot-table-between-worksheets-in-java/)