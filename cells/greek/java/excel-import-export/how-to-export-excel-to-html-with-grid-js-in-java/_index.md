---
category: general
date: 2026-12-20
description: Εξαγωγή Excel σε HTML χρησιμοποιώντας Java και Grid.js για μια διαδραστική
  ιστοσελίδα. Ακολουθήστε αυτόν τον βήμα‑βήμα οδηγό με πλήρη κώδικα και εξηγήσεις.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- export excel to html
- Grid.js rendering
- collaborative mode
- Aspose.Cells
- interactive HTML table
language: el
lastmod: 2026-12-20
og_description: Εξαγωγή Excel σε HTML χρησιμοποιώντας Java και Grid.js. Μάθετε πώς
  να δημιουργήσετε έναν διαδραστικό πίνακα HTML με λειτουργία συνεργασίας σε λίγα
  μόνο βήματα.
og_image_alt: Screenshot of an Excel file rendered as an interactive Grid.js HTML
  table
og_title: Εξαγωγή Excel σε HTML με το Grid.js στη Java – πλήρης οδηγός
schemas:
- author: Aspose
  dateModified: '2026-12-20'
  description: Export Excel to HTML using Java and Grid.js for an interactive web
    page. Follow this step‑by‑step guide with complete code and explanations.
  headline: How to export Excel to HTML with Grid.js in Java
  type: TechArticle
- description: Export Excel to HTML using Java and Grid.js for an interactive web
    page. Follow this step‑by‑step guide with complete code and explanations.
  name: How to export Excel to HTML with Grid.js in Java
  steps:
  - name: Open a terminal and navigate to the project root.
    text: Open a terminal and navigate to the project root.
  - name: Execute `mvn compile exec:java -Dexec.mainClass="com.example.excelhtml.ExcelToHtmlExporter"`.
    text: Execute `mvn compile exec:java -Dexec.mainClass="com.example.excelhtml.ExcelToHtmlExporter"`.
  - name: After the console prints “Export complete…”, open `gridjs.html` in a browser.
    text: After the console prints “Export complete…”, open `gridjs.html` in a browser.
  - name: '**Memory consumption** – Aspose.Cells streams data, but enabling `setPageSize`
      reduces the amount of HTML generated at once.'
    text: '**Memory consumption** – Aspose.Cells streams data, but enabling `setPageSize`
      reduces the amount of HTML generated at once.'
  - name: '**Formula evaluation** – By default, formulas are calculated before export.
      If you want the raw formula text, call `workbook.calculateFormula()` **after**
      loading, then set `renderOptions.setShowFormulas(true)`.'
    text: '**Formula evaluation** – By default, formulas are calculated before export.
      If you want the raw formula text, call `workbook.calculateFormula()` **after**
      loading, then set `renderOptions.setShowFormulas(true)`.'
  - name: '**Images and charts** – Grid.js does not render embedded images or charts.
      If you need them, export the workbook to a static HTML page (`HtmlSaveOptions`)
      as a fallback.'
    text: '**Images and charts** – Grid.js does not render embedded images or charts.
      If you need them, export the workbook to a static HTML page (`HtmlSaveOptions`)
      as a fallback.'
  type: HowTo
tags:
- excel
- html
- java
- gridjs
- file conversion
title: How to export Excel to HTML with Grid.js in Java
url: /el/java/excel-import-export/how-to-export-excel-to-html-with-grid-js-in-java/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Πώς να εξάγετε το Excel σε HTML με το Grid.js σε Java

Αν χρειάζεστε **εξαγωγή Excel σε HTML** για μια έτοιμη στο web, διαδραστική προβολή, αυτός ο οδηγός σας δείχνει ακριβώς πώς να το κάνετε με Java. Χρησιμοποιώντας τη βιβλιοθήκη Aspose.Cells μαζί με τις επιλογές απόδοσης του Grid.js, μπορείτε να μετατρέψετε ένα τυπικό αρχείο `.xlsx` σε μια πλήρως λειτουργική σελίδα HTML που υποστηρίζει ταξινόμηση, σελιδοποίηση και συνεργατική επεξεργασία.

Η εξαγωγή Excel σε HTML είναι μια συχνή απαίτηση όταν θέλετε να μοιραστείτε αναφορές, πίνακες ελέγχου ή πίνακες δεδομένων χωρίς να απαιτείται από τους χρήστες να εγκαταστήσουν το Microsoft Excel. Η παρακάτω λύση λειτουργεί αμέσως, απαιτεί μόνο μία εξάρτηση Maven και παράγει ένα αρχείο HTML που μπορεί να τοποθετηθεί σε οποιονδήποτε web server.

Σε αυτό το tutorial θα μάθετε:

* Πώς να φορτώσετε ένα βιβλίο εργασίας Excel από το δίσκο.
* Πώς να διαμορφώσετε **την απόδοση Grid.js** και να ενεργοποιήσετε τη **συνεργατική λειτουργία**.
* Πώς να αποθηκεύσετε το βιβλίο εργασίας ως **διαδραστικό πίνακα HTML**.
* Συμβουλές για προσαρμογή της εξόδου και διαχείριση μεγάλων βιβλίων εργασίας.

## Προαπαιτούμενα

Πριν ξεκινήσετε, βεβαιωθείτε ότι έχετε:

* JDK 17 ή νεότερο εγκατεστημένο.
* Maven 3.6+ για διαχείριση εξαρτήσεων.
* Βασική κατανόηση του προγραμματισμού σε Java.
* Ένα αρχείο Excel (`Data.xlsx`) που θέλετε να μετατρέψετε.

> **Pro tip:** Η βιβλιοθήκη Aspose.Cells for Java είναι εμπορική, αλλά παρέχει μια δωρεάν λειτουργία αξιολόγησης που προσθέτει υδατογράφημα στο παραγόμενο HTML. Για παραγωγική χρήση, αποκτήστε άδεια ώστε να αφαιρέσετε το υδατογράφημα.

## Βήμα 1: Προσθέστε την εξάρτηση Aspose.Cells

Προσθέστε την παρακάτω καταχώρηση στο `pom.xml` σας. Αυτό φέρνει το **Aspose.Cells** API, το οποίο περιλαμβάνει την κλάση `GridJsRenderOptions` που χρησιμοποιείται για **την απόδοση Grid.js**.

```xml
<dependencies>
    <!-- Aspose.Cells for Java -->
    <dependency>
        <groupId>com.aspose</groupId>
        <artifactId>aspose-cells</artifactId>
        <version>24.10</version>
        <classifier>jdk17</classifier>
    </dependency>
</dependencies>
```

> **Γιατί είναι σημαντικό αυτό το βήμα:** Χωρίς τη βιβλιοθήκη δεν μπορείτε να έχετε πρόσβαση στην κλάση `Workbook` ή στις επιλογές απόδοσης που ενεργοποιούν την έξοδο **διαδραστικού πίνακα HTML**.

## Βήμα 2: Δημιουργήστε μια κλάση Java για την εκτέλεση της μετατροπής

Παρακάτω υπάρχει ένα πλήρες, εκτελέσιμο πρόγραμμα Java με όνομα `ExcelToHtmlExporter`. Δείχνει τη διαδικασία τριών βημάτων για **εξαγωγή Excel σε HTML** χρησιμοποιώντας Grid.js.

```java
package com.example.excelhtml;

import com.aspose.cells.*;

import java.io.IOException;

/**
 * Demonstrates how to export Excel to HTML with Grid.js rendering and collaborative mode.
 */
public class ExcelToHtmlExporter {

    /**
     * Main entry point.
     *
     * @param args command‑line arguments (not used)
     * @throws IOException if the output file cannot be written
     */
    public static void main(String[] args) throws IOException {
        // --------------------------------------------------------------------
        // Step 1: Load the workbook from a file
        // --------------------------------------------------------------------
        // Replace YOUR_DIRECTORY with the absolute or relative path where Data.xlsx resides.
        String inputPath = "YOUR_DIRECTORY/Data.xlsx";
        Workbook workbook = new Workbook(inputPath);
        System.out.println("Workbook loaded successfully.");

        // --------------------------------------------------------------------
        // Step 2: Configure Grid.js rendering options
        // --------------------------------------------------------------------
        GridJsRenderOptions renderOptions = new GridJsRenderOptions();

        // Enable collaborative mode so multiple users can edit the table simultaneously.
        renderOptions.setCollaborativeMode(true);

        // Optional: customize the theme (default is "light")
        // renderOptions.setTheme(GridJsRenderOptions.Theme.DARK);

        // Optional: limit the number of rows per page for better performance on large files.
        // renderOptions.setPageSize(500);

        System.out.println("Render options configured (collaborative mode enabled).");

        // --------------------------------------------------------------------
        // Step 3: Save the workbook as an interactive Grid.js HTML page
        // --------------------------------------------------------------------
        // The output HTML will include all necessary CSS/JS to render the table in a browser.
        String outputPath = "YOUR_DIRECTORY/gridjs.html";
        workbook.save(outputPath, renderOptions);
        System.out.println("Export complete. HTML saved to: " + outputPath);
    }
}
```

### Εξήγηση του κώδικα

| Ενότητα | Τι κάνει | Γιατί είναι σημαντικό |
|---------|----------|------------------------|
| **Φόρτωση του βιβλίου εργασίας** | `new Workbook(inputPath)` διαβάζει το αρχείο `.xlsx` στη μνήμη. | Αυτό είναι το πρώτο βήμα σε κάθε **μετατροπή Excel σε HTML**· η βιβλιοθήκη αναλύει τύπους, στυλ και δεδομένα. |
| **Διαμόρφωση απόδοσης Grid.js** | `GridJsRenderOptions` λέει στο Aspose.Cells να δημιουργήσει markup συμβατό με **Grid.js**. Η ενεργοποίηση `setCollaborativeMode(true)` προσθέτει σενάρια συνεργατικής επεξεργασίας σε πραγματικό χρόνο. | Χωρίς αυτές τις επιλογές θα λαμβάνατε έναν στατικό πίνακα HTML. Η συνεργατική λειτουργία μετατρέπει τη σελίδα σε επιφάνεια ζωντανής επεξεργασίας, χρήσιμη για πίνακες ελέγχου που μοιράζονται ομάδες. |
| **Αποθήκευση ως HTML** | `workbook.save(outputPath, renderOptions)` γράφει τη διαδραστική σελίδα. | Αυτή η ενιαία κλήση αντικαθιστά δεκάδες γραμμές χειροκίνητης δημιουργίας HTML και εγγυάται ότι η έξοδος αντικατοπτρίζει την αρχική διάταξη του Excel. |

## Βήμα 3: Εκτελέστε το πρόγραμμα και επαληθεύστε το αποτέλεσμα

1. Ανοίξτε ένα τερματικό και μεταβείτε στη ρίζα του έργου.
2. Εκτελέστε `mvn compile exec:java -Dexec.mainClass="com.example.excelhtml.ExcelToHtmlExporter"`.
3. Αφού η κονσόλα εμφανίσει “Export complete…”, ανοίξτε το `gridjs.html` σε έναν περιηγητή.

Θα πρέπει να δείτε έναν διαδραστικό πίνακα που:

* Επιτρέπει την ταξινόμηση στηλών κάνοντας κλικ στην κεφαλίδα.
* Υποστηρίζει σελιδοποίηση εάν ενεργοποιήσατε το `setPageSize`.
* Επιτρέπει σε πολλούς χρήστες να επεξεργάζονται κελιά ταυτόχρονα όταν η σελίδα εξυπηρετείται από web server (συνεργατική λειτουργία).

**Αναμενόμενη λήψη στιγμιότυπου** (εικονογραφική μόνο):

![Διαδραστικός πίνακας Grid.js που δημιουργήθηκε από Excel](/images/gridjs-screenshot.png){alt="Διαδραστικός πίνακας Grid.js που δημιουργήθηκε από Excel"}

*Αν το στιγμιότυπο δεν φορτώνει, ανοίξτε απλώς το παραγόμενο αρχείο HTML για να δείτε τον ζωντανό πίνακα.*

## Προσαρμογή της εξόδου HTML

Παρόλο που οι προεπιλεγμένες ρυθμίσεις παράγουν ήδη έναν καθαρό, ανταποκρινόμενο πίνακα, ίσως θέλετε να προσαρμόσετε την εμφάνιση ή τη συμπεριφορά:

| Προσαρμογή | Απόσπασμα κώδικα | Αποτέλεσμα |
|-----------|------------------|------------|
| Αλλαγή θέματος σε σκοτεινό | `renderOptions.setTheme(GridJsRenderOptions.Theme.DARK);` | Εφαρμόζει σκοτεινό χρωματικό σχήμα που ταιριάζει σε ιστοσελίδες night‑mode. |
| Προσθήκη προσαρμοσμένου CSS | `renderOptions.setCustomCss(".gridjs-table {font-size:14px;}");` | Σας επιτρέπει να ρυθμίσετε γραμματοσειρές, περιθώρια ή αποστάσεις. |
| Περιορισμός στηλών | `renderOptions.setColumns(new int[]{0, 2, 4});` | Εξάγει μόνο την πρώτη, τρίτη και πέμπτη στήλη, χρήσιμο για προστασία προσωπικών δεδομένων. |
| Ενεργοποίηση σελιδοποίησης από τον server | `renderOptions.setServerSidePaging(true);` | Αναθέτει τη σελιδοποίηση στο backend για τεράστιες βάσεις δεδομένων. |

> **Γιατί είναι χρήσιμες αυτές οι επιλογές:** Στα πραγματικά έργα συχνά χρειάζεται να εναρμονίσετε την εμφάνιση του πίνακα με ένα υπάρχον UI framework (π.χ., Bootstrap) ή να περιορίσετε την έκθεση δεδομένων για λόγους ασφαλείας. Το API **Grid.js rendering** σας δίνει αυτόν τον έλεγχο χωρίς επιπλέον JavaScript.

## Διαχείριση μεγάλων βιβλίων εργασίας και ειδικών περιπτώσεων

Κατά τη μετατροπή βιβλίων εργασίας με χιλιάδες γραμμές, λάβετε υπόψη τα εξής:

1. **Κατανάλωση μνήμης** – Το Aspose.Cells κάνει streaming των δεδομένων, αλλά η ενεργοποίηση `setPageSize` μειώνει την ποσότητα HTML που δημιουργείται ταυτόχρονα.
2. **Αξιολόγηση τύπων** – Από προεπιλογή, οι τύποι υπολογίζονται πριν την εξαγωγή. Αν θέλετε το ακατέργαστο κείμενο του τύπου, καλέστε `workbook.calculateFormula()` **μετά** τη φόρτωση, και στη συνέχεια ορίστε `renderOptions.setShowFormulas(true)`.
3. **Εικόνες και διαγράμματα** – Το Grid.js δεν αποδίδει ενσωματωμένες εικόνες ή διαγράμματα. Αν τα χρειάζεστε, εξάγετε το βιβλίο εργασίας σε στατικό HTML (`HtmlSaveOptions`) ως εναλλακτική λύση.

## Ανασκόπηση πλήρους κώδικα

Για γρήγορη αντιγραφή‑επικόλληση, εδώ είναι ολόκληρο το πρόγραμμα ξανά χωρίς σχόλια:

```java
package com.example.excelhtml;

import com.aspose.cells.*;

import java.io.IOException;

public class ExcelToHtmlExporter {
    public static void main(String[] args) throws IOException {
        String inputPath = "YOUR_DIRECTORY/Data.xlsx";
        Workbook workbook = new Workbook(inputPath);

        GridJsRenderOptions renderOptions = new GridJsRenderOptions();
        renderOptions.setCollaborativeMode(true);

        String outputPath = "YOUR_DIRECTORY/gridjs.html";
        workbook.save(outputPath, renderOptions);
    }
}
```

Αποθηκεύστε το ως `ExcelToHtmlExporter.java`, προσαρμόστε τις μεταβλητές `YOUR_DIRECTORY`, και εκτελέστε την εντολή Maven που εμφανίστηκε παραπάνω.

## Συμπέρασμα

Τώρα γνωρίζετε πώς να **εξάγετε Excel σε HTML** χρησιμοποιώντας Java, Aspose.Cells και **την απόδοση Grid.js** με ενεργοποιημένη **συνεργατική λειτουργία**. Η διαδικασία περιορίζεται στη φόρτωση του βιβλίου εργασίας, τη διαμόρφωση των επιλογών απόδοσης και την αποθήκευση του αποτελέσματος ως διαδραστική σελίδα HTML. Από εδώ μπορείτε να εξερευνήσετε περαιτέρω προσαρμογές—όπως σκοτεινά θέματα, σελιδοποίηση από τον server ή εξαγωγή επιλεκτικών στηλών—για να ταιριάξουν ακριβώς στις ανάγκες του έργου σας.

**Επόμενα βήματα** που μπορείτε να δοκιμάσετε:

* Ενσωματώστε το παραγόμενο HTML σε μια εφαρμογή Spring Boot.
* Χρησιμοποιήστε την κλάση `HtmlSaveOptions` για στατική εξαγωγή που περιλαμβάνει εικόνες και διαγράμματα.
* Συνδυάστε τον **διαδραστικό πίνακα HTML** με ένα backend WebSocket για να αποθηκεύετε τις επεξεργασίες πίσω στο αρχικό αρχείο Excel.

Καλή προγραμματιστική δουλειά και απολαύστε τη μετατροπή των υπολογιστικών φύλλων σε έτοιμες για web, συνεργατικές εμπειρίες!

## Τι θα πρέπει να μάθετε στη συνέχεια;

Οι παρακάτω οδηγίες καλύπτουν στενά συναφή θέματα που επεκτείνουν τις τεχνικές που παρουσιάστηκαν σε αυτόν τον οδηγό. Κάθε πόρος περιλαμβάνει πλήρη λειτουργικό κώδικα με βήμα‑βήμα εξηγήσεις για να σας βοηθήσει να κυριαρχήσετε επιπλέον δυνατότητες του API και να εξερευνήσετε εναλλακτικές προσεγγίσεις στα δικά σας έργα.

- [Export Excel to HTML Preserving Border Styles Using Aspose.Cells for Java](/cells/english/java/workbook-operations/aspose-cells-java-export-excel-html-border-styles/)
- [Export Excel to HTML using IStreamProvider & Aspose.Cells for Java: A Comprehensive Guide](/cells/english/java/workbook-operations/export-excel-html-streamprovider-aspose-cells-java/)
- [How to Export Excel Data to HTML5 Using Aspose.Cells Java](/cells/english/java/import-export/aspose-cells-java-export-excel-html5/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}