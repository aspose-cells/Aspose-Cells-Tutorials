---
date: 2026-12-28
description: Μάθετε πώς να προσθέσετε tooltips, data labels και να αλλάξετε chart
  type σε Excel charts χρησιμοποιώντας Aspose.Cells for Java – οδηγός βήμα‑βήμα με
  interactive examples.
images:
- /java/advanced-excel-charts/chart-interactivity/og-image.png
keywords:
- how to add tooltips
- how to change chart
- add data labels excel
- how to add labels
- export chart to html
lastmod: 2026-12-28
linktitle: Αλλαγή τύπου Excel Chart
og_description: Μάθετε πώς να προσθέσετε tooltips, data labels και να αλλάξετε chart
  type σε Excel charts χρησιμοποιώντας Aspose.Cells for Java – ένας λεπτομερής, βήμα‑βήμα
  οδηγός που σας δείχνει πώς να δημιουργήσετε interactive, export‑ready charts για
  web dashboards.
og_image_alt: 'Developer guide: Adding tooltips and data labels to Excel charts with
  Aspose.Cells for Java'
og_title: Πώς να προσθέσετε tooltips και data labels σε Excel charts με Java
schemas:
- author: Aspose
  dateModified: '2026-12-28'
  description: Learn how to add tooltips, data labels, and change chart type in Excel
    charts using Aspose.Cells for Java – step‑by‑step guide with interactive examples.
  headline: How to add tooltips and data labels to Excel charts in Java
  type: TechArticle
- questions:
  - answer: You need to create a new chart with the desired `ChartType`. Aspose.Cells
      does not provide an in‑place type conversion, so remove the old chart and add
      a new one.
    question: How can I change the chart type after it’s created?
  - answer: Yes. Use the `DataLabel` properties such as `setFontSize`, `setFontColor`,
      and `setBackgroundColor` to style the tooltip text.
    question: Can I customize the appearance of tooltips?
  - answer: Export the workbook to an HTML or XLSX file and use JavaScript on the
      client side to capture click events on chart elements.
    question: How do I handle user interactions in a web application?
  - answer: Visit the [Aspose.Cells Java API Reference](https://reference.aspose.com/cells/java/)
      for a full list of chart‑related classes and methods.
    question: Where can I find more examples and documentation?
  type: FAQPage
second_title: Aspose.Cells Java Excel Processing API
tags:
- Aspose.Cells
- Java chart
- Excel interactivity
- tooltips
- data labels
title: Πώς να προσθέσετε tooltips και data labels σε Excel charts με Java
url: /el/java/advanced-excel-charts/chart-interactivity/
weight: 19
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Προσθήκη ετικετών δεδομένων σε γράφημα Excel και αλλαγή τύπου γραφήματος – Aspose.Cells Java

Τα διαδραστικά γραφήματα δίνουν στις αναφορές Excel σας ένα νέο επίπεδο κατανόησης, και **πώς να προσθέσετε tooltips** κάνει τις πληροφορίες άμεσα αναγνώσιμες. Σε αυτό το tutorial θα μάθετε πώς να **προσθέσετε ετικέτες δεδομένων σε γράφημα Excel**, **αλλάξετε τον τύπο γραφήματος**, και να δημιουργήσετε διαδραστικές λύσεις Java με Aspose.Cells. Θα σας δείξουμε επίσης πώς να προσθέσετε tooltips και έναν απλό σύνδεσμο drill‑down ώστε το κοινό σας να μπορεί να εξερευνήσει τα δεδομένα σε βάθος.

## Γρήγορες απαντήσεις
- **Ποια βιβλιοθήκη χρησιμοποιείται;** Aspose.Cells for Java  
- **Μπορώ να αλλάξω τον τύπο του γραφήματος;** Ναι – απλώς τροποποιήστε το enum `ChartType` όταν δημιουργείτε το γράφημα.  
- **Πώς να προσθέσω tooltips σε ένα γράφημα;** Χρησιμοποιήστε το data‑label API (`setHasDataLabels(true)`) και ενεργοποιήστε την εμφάνιση τιμής.  
- **Υποστηρίζεται drill‑down;** Μπορείτε να συνδέσετε υπερσυνδέσμους σε σημεία δεδομένων για βασική συμπεριφορά drill‑down.  
- **Προαπαιτήσεις;** Java IDE, Aspose.Cells JAR, και ένα αρχείο Excel με δείγμα δεδομένων.

## Τι είναι η προσθήκη tooltips;
**How to add tooltips** είναι η διαδικασία ενεργοποίησης κειμένου κατά το hover που εμφανίζει την τιμή ή προσαρμοσμένες πληροφορίες ενός σημείου δεδομένων σε γράφημα Excel. Στο Aspose.Cells αυτό επιτυγχάνεται μέσω των ρυθμίσεων ετικετών δεδομένων του γραφήματος. Τα tooltips βοηθούν τους χρήστες να κατανοούν γρήγορα τα δεδομένα χωρίς να γεμίζουν το γράφημα, και μπορούν να προσαρμοστούν για γραμματοσειρά, χρώμα και μορφή.

## Γιατί να χρησιμοποιήσετε διαδραστικά γραφήματα με Aspose.Cells;
Το Aspose.Cells υποστηρίζει **50+ input and output formats**—συμπεριλαμβανομένων των XLSX, CSV, PDF, και HTML—και μπορεί να επεξεργαστεί βιβλία εργασίας με **πάνω από 1 000 φύλλα** χωρίς να φορτώνει ολόκληρο το αρχείο στη μνήμη, παρέχοντας γρήγορη δημιουργία γραφημάτων από τον διακομιστή για επιχειρηματικές αναφορές. Τα διαδραστικά γραφήματα επιτρέπουν επίσης την ενσωμάτωση υπερσυνδέσμων, δυναμικές ενημερώσεις δεδομένων, και εξαγωγή σε web‑φιλικές μορφές, καθιστώντας τα ιδανικά για πίνακες ελέγχου και πύλες αναφορών.

## Προαπαιτήσεις

Πριν ξεκινήσουμε, βεβαιωθείτε ότι έχετε τα εξής:

- Περιβάλλον ανάπτυξης Java (συνιστάται JDK 8+)  
- Βιβλιοθήκη Aspose.Cells for Java (λήψη από τη [Aspose.Cells for Java download page](https://releases.aspose.com/cells/java/))  
- Ένα δείγμα βιβλίου εργασίας (`data.xlsx`) που περιέχει τα δεδομένα που θέλετε να οπτικοποιήσετε  

## Βήμα 1: ρύθμιση του έργου Java

1. Δημιουργήστε ένα νέο έργο Java στο αγαπημένο σας IDE (IntelliJ IDEA, Eclipse, κλπ.).  
2. Προσθέστε το Aspose.Cells JAR στο build path του έργου ή στις εξαρτήσεις Maven/Gradle.

## Βήμα 2: φόρτωση δεδομένων

Για να εργαστείτε με γραφήματα, πρώτα χρειάζεστε ένα βιβλίο εργασίας φορτωμένο στη μνήμη.

Η κλάση `Workbook` αντιπροσωπεύει ένα αρχείο Excel, και η `Worksheet` αντιπροσωπεύει ένα φύλλο μέσα σε αυτό το αρχείο.

```java
// Load the Excel file
Workbook workbook = new Workbook("data.xlsx");
Worksheet worksheet = workbook.getWorksheets().get(0);
```

## Πώς να αλλάξετε τον τύπο γραφήματος στο Aspose.Cells;

Δημιουργήστε ένα νέο γράφημα με το επιθυμητό enum `ChartType`; το Aspose.Cells δεν τροποποιεί τον τύπο υπάρχοντος γραφήματος επί τόπου, έτσι πρέπει να προσθέσετε ένα νέο γράφημα του σωστού τύπου και προαιρετικά να αφαιρέσετε το παλιό. Αυτή η προσέγγιση εγγυάται ότι όλες οι σειρές και οι άξονες θα ξαναχτιστούν σωστά για τη νέα οπτική αναπαράσταση.

## Βήμα 3: δημιουργία γραφήματος (και αλλαγή του τύπου του)

Μπορείτε να επιλέξετε οποιονδήποτε τύπο γραφήματος ταιριάζει στην ανάλυσή σας. Παρακάτω δημιουργούμε ένα **column chart**, αλλά μπορείτε εύκολα να μεταβείτε σε line, pie ή bar chart αλλάζοντας το enum `ChartType`.

Το αντικείμενο `Chart` παρέχει μεθόδους για τη διαμόρφωση της οπτικής αναπαράστασης των δεδομένων στο φύλλο εργασίας.

```java
// Create a column chart
int chartIndex = worksheet.getCharts().add(ChartType.COLUMN, 5, 0, 15, 5);
Chart chart = worksheet.getCharts().get(chartIndex);
```

> **Συμβουλή:** Για **αλλαγή τύπου γραφήματος Excel**, αντικαταστήστε το `ChartType.COLUMN` με `ChartType.LINE`, `ChartType.PIE`, κλπ.

## Πώς να προσθέσετε tooltips σε γράφημα Excel;

Φορτώστε το γράφημα, ενεργοποιήστε τις ετικέτες δεδομένων και ορίστε τη σημαία `showValue`. Το tooltip θα εμφανίζει τότε την υποκείμενη τιμή κελιού όποτε ο χρήστης περάσει το ποντίκι πάνω από ένα σημείο δεδομένων στο παραγόμενο αρχείο Excel ή στην προβολή HTML. Μπορείτε επίσης να προσαρμόσετε τη γραμματοσειρά, το χρώμα και το φόντο του tooltip ώστε να ταιριάζει με το στυλ της αναφοράς σας.

Η κλάση `DataLabel` ελέγχει την εμφάνιση και το περιεχόμενο των ετικετών δεδομένων, που λειτουργούν επίσης ως tooltips.

```java
// Enable tooltips for data points
chart.getNSeries().get(0).getPoints().setHasDataLabels(true);
chart.getNSeries().get(0).getPoints().getDataLabels().setShowValue(true);
```

## Βήμα 4: προσθήκη διαδραστικότητας

### 4.1. Προσθήκη tooltips (προσθήκη tooltips στο γράφημα)

Τα tooltips εμφανίζονται όταν ο χρήστης περνά το ποντίκι πάνω από ένα σημείο δεδομένων. Ο παρακάτω κώδικας ενεργοποιεί τις ετικέτες δεδομένων και εμφανίζει την τιμή ως tooltip.

```java
// Enable data labels for data points
chart.getNSeries().get(0).getPoints().setHasDataLabels(true);
chart.getNSeries().get(0).getPoints().getDataLabels().setShowLabelAsDataCallout(true);
```

### 4.2. Προσθήκη ετικετών δεδομένων – **add data labels to excel chart**

Η κλάση `DataLabel` ελέγχει την εμφάνιση των ετικετών σε κάθε σειρά. Καλώντας το `setHasDataLabels(true)` και ρυθμίζοντας ιδιότητες όπως `setShowValue(true)`, ενσωματώνετε την αριθμητική τιμή απευθείας στο γράφημα, κάνοντάς την άμεσα ορατή χωρίς καμία αλληλεπίδραση. Επιπλέον επιλογές σας επιτρέπουν να εμφανίζετε ονόματα σειρών, ποσοστά ή προσαρμοσμένο κείμενο για πιο πλούσιο περιεχόμενο.

> **Γιατί να προσθέσετε ετικέτες δεδομένων;** Η ένταξη ετικετών δεδομένων απευθείας στο γράφημα εξαλείφει την ανάγκη για hover ή εικασία τιμών, βελτιώνοντας την σαφήνεια της αναφοράς.

### 4.3. Υλοποίηση drill‑down (υπερσύνδεσμος σε σημείο δεδομένων)

Ένας απλός τρόπος για να προσθέσετε δυνατότητα drill‑down είναι να συνδέσετε έναν υπερσύνδεσμο σε ένα συγκεκριμένο σημείο. Κάνοντας κλικ στο σημείο ανοίγει μια ιστοσελίδα με λεπτομερείς πληροφορίες.

Η κλάση `Hyperlink` προσθέτει έναν κλικ-δυνατό σύνδεσμο σε στοιχείο γραφήματος, ενεργοποιώντας την πλοήγηση drill‑down.

```java
// Add a hyperlink to a data point
String url = "https://example.com/data-details";
chart.getNSeries().get(0).getPoints().get(0).getHyperlinks().add(url);
```

## Πώς να προσθέσετε ετικέτες δεδομένων σε γράφημα Excel;

Η κλάση `DataLabel` ελέγχει την εμφάνιση των ετικετών σε κάθε σειρά. Καλώντας το `setHasDataLabels(true)` και ρυθμίζοντας ιδιότητες όπως `setShowValue(true)`, ενσωματώνετε την αριθμητική τιμή απευθείας στο γράφημα, κάνοντάς την άμεσα ορατή χωρίς καμία αλληλεπίδραση. Επιπλέον επιλογές σας επιτρέπουν να εμφανίζετε ονόματα σειρών, ποσοστά ή προσαρμοσμένο κείμενο για πιο πλούσιο περιεχόμενο.

## Βήμα 5: αποθήκευση του βιβλίου εργασίας

Μετά τη διαμόρφωση του γραφήματος, αποθηκεύστε το βιβλίο εργασίας ώστε τα διαδραστικά χαρακτηριστικά να αποθηκευτούν στο αρχείο εξόδου.

Η κλήση `workbook.save` γράφει το τροποποιημένο βιβλίο εργασίας σε αρχείο στην επιλεγμένη μορφή.

```java
// Save the workbook
workbook.save("interactive_chart_output.xlsx");
```

## Συχνά προβλήματα & λύσεις

| Πρόβλημα | Λύση |
|----------|------|
| **Τα tooltips δεν εμφανίζονται** | Βεβαιωθείτε ότι καλείται το `setHasDataLabels(true)` πριν ρυθμίσετε το `setShowValue(true)`. |
| **Ο υπερσύνδεσμος δεν είναι κλικ-ακόλουθος** | Επαληθεύστε ότι η μορφή εξόδου υποστηρίζει υπερσυνδέσμους (π.χ., XLSX, όχι CSV). |
| **Ο τύπος γραφήματος δεν αλλάζει** | Ελέγξτε ξανά ότι τροποποιήσατε το σωστό enum `ChartType` κατά την προσθήκη του γραφήματος. |

## Συχνές ερωτήσεις

**Q: Πώς μπορώ να αλλάξω τον τύπο του γραφήματος μετά τη δημιουργία του;**  
A: Πρέπει να δημιουργήσετε ένα νέο γράφημα με το επιθυμητό `ChartType`. Το Aspose.Cells δεν παρέχει μετατροπή τύπου επί τόπου, οπότε αφαιρέστε το παλιό γράφημα και προσθέστε ένα νέο.

**Q: Μπορώ να προσαρμόσω την εμφάνιση των tooltips;**  
A: Ναι. Χρησιμοποιήστε τις ιδιότητες της `DataLabel` όπως `setFontSize`, `setFontColor` και `setBackgroundColor` για να μορφοποιήσετε το κείμενο του tooltip.

**Q: Πώς διαχειρίζομαι τις αλληλεπιδράσεις του χρήστη σε μια web εφαρμογή;**  
A: Εξάγετε το βιβλίο εργασίας σε αρχείο HTML ή XLSX και χρησιμοποιήστε JavaScript στην πλευρά του πελάτη για να καταγράψετε τα κλικ σε στοιχεία γραφήματος.

**Q: Πού μπορώ να βρω περισσότερα παραδείγματα και τεκμηρίωση;**  
A: Επισκεφθείτε το [Aspose.Cells Java API Reference](https://reference.aspose.com/cells/java/) για πλήρη λίστα των κλάσεων και μεθόδων που σχετίζονται με γραφήματα.

## Συμπέρασμα

Τώρα ξέρετε πώς να **προσθέσετε ετικέτες δεδομένων σε γράφημα Excel**, **αλλάξετε τον τύπο γραφήματος Excel**, **δημιουργήσετε διαδραστικές λύσεις Java για γραφήματα**, και να τα εμπλουτίσετε με tooltips, ετικέτες δεδομένων, και συνδέσμους drill‑down χρησιμοποιώντας το Aspose.Cells for Java. Αυτές οι βελτιώσεις κάνουν τις αναφορές Excel σας πολύ πιο ελκυστικές και περιεκτικές για τους τελικούς χρήστες.

---

**Τελευταία ενημέρωση:** 2026-12-28  
**Δοκιμή με:** Aspose.Cells for Java 24.12  
**Συγγραφέας:** Aspose

## Σχετικά μαθήματα

- [How to Modify Excel Charts and Data Labels Using Aspose.Cells for Java](/cells/java/charts-graphs/aspose-cells-java-modify-excel-charts-data-labels/)
- [Extract Excel Chart Axis Labels Using Aspose.Cells Java: A Comprehensive Guide](/cells/java/charts-graphs/aspose-cells-java-excel-chart-axis-labels/)
- [Create Bubble Charts in Excel Using Aspose.Cells for Java: A Step‑By‑Step Guide](/cells/java/charts-graphs/aspose-cells-java-create-bubble-charts/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}

{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}