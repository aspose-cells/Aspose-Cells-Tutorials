---
date: 2026-12-22
description: Μάθετε πώς να αποθηκεύσετε διάγραμμα Excel ως εικόνα και να δημιουργήσετε
  3D διαγράμματα πίτας σε Java με το Aspose.Cells. Δημιουργήστε 3D ραβδικά διαγράμματα,
  εξάγετε τα ως PNG/JPEG και αποθηκεύστε τα βιβλία εργασίας ως XLSX.
images:
- /java/advanced-excel-charts/3d-charts/og-image.png
keywords:
- how to save excel chart as image
- export excel chart as image
- 3d pie chart java
- 3d bar chart java
- add 3d chart excel
lastmod: 2026-12-22
linktitle: Δημιουργία 3D διαγράμματος πίτας σε Java
og_description: Πώς να αποθηκεύσετε διάγραμμα Excel ως εικόνα χρησιμοποιώντας το Aspose.Cells
  για Java. Μάθετε να δημιουργείτε 3D διαγράμματα πίτας και ραβδικά, να τα εξάγετε
  ως PNG ή JPEG και να αποθηκεύετε το βιβλίο εργασίας ως XLSX.
og_image_alt: Developer guide showing how to export a 3D chart as an image with Aspose.Cells
  for Java
og_title: Πώς να αποθηκεύσετε διάγραμμα Excel ως εικόνα σε Java με το Aspose.Cells
schemas:
- author: Aspose
  dateModified: '2026-12-22'
  description: Learn how to save Excel chart as image and create 3D pie charts in
    Java with Aspose.Cells. Generate 3D bar charts, add 3D charts to Excel, and save
    workbooks as XLSX.
  headline: How to save Excel chart as image and create 3D pie chart in Java
  type: TechArticle
- questions:
  - answer: Use `chart.getNSeries().add()` for each series range and ensure the chart
      type remains 3‑D (e.g., `ChartType.BAR_3_D` or `ChartType.PIE_3_D`).
    question: How can I add multiple data series to a 3D chart?
  - answer: Yes, you can save the chart as PNG, JPEG, or PDF by calling the appropriate
      `chart.toImage()` overload or `workbook.save()` with an image or PDF format,
      satisfying the **convert chart png** requirement.
    question: Can I export 3D charts created with Aspose.Cells for Java to other formats?
  - answer: Aspose.Cells focuses on static Excel charts. For interactive web‑based
      3‑D visualizations, consider coupling Excel data with JavaScript libraries such
      as Three.js.
    question: Is it possible to create interactive 3D charts with Aspose.Cells for
      Java?
  - answer: Absolutely. Load new data into the worksheet programmatically and refresh
      the chart range; the next time the workbook is opened, the chart reflects the
      updated values.
    question: Can I automate the process of updating data in my 3D charts?
  - answer: 'You can find comprehensive documentation and resources for Aspose.Cells
      for Java at the website: [Aspose.Cells for Java Documentation](https://reference.aspose.com/cells/java/).'
    question: Where can I find more resources and documentation for Aspose.Cells for
      Java?
  type: FAQPage
second_title: Aspose.Cells Java Excel Processing API
tags:
- how to save excel chart as image
- export excel chart as image
- 3d pie chart
- Aspose.Cells Java
- Excel chart automation
title: Πώς να αποθηκεύσετε διάγραμμα Excel ως εικόνα και να δημιουργήσετε 3D διαγράμματα
  πίτας σε Java
url: /el/java/advanced-excel-charts/3d-charts/
weight: 13
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Πώς να αποθηκεύσετε ένα γράφημα Excel ως εικόνα και να δημιουργήσετε 3D διαγράμματα πίτας σε Java

## Εισαγωγή στα 3D διαγράμματα

Aspose.Cells for Java είναι ένα ισχυρό Java API για εργασία με αρχεία Excel και καθιστά εύκολο να **create 3d pie chart** έργα καθώς και κλασικές 3‑D γραμμές ράβδων. Σε αυτό το tutorial θα δείτε ακριβώς πώς να **export chart as image**, να δημιουργήσετε ένα 3‑D γράφημα ράβδων, να προσαρμόσετε την ίδια προσέγγιση για ένα 3‑D γράφημα πίτας, να προσαρμόσετε την εμφάνιση, και τελικά να **add 3d chart excel** αρχεία στις αναφορές σας. Είτε δημιουργείτε ένα οικονομικό dashboard, ένα φύλλο απόδοσης πωλήσεων, είτε οπτικοποιείτε επιστημονικά δεδομένα, τα παρακάτω βήματα θα σας δώσουν μια σταθερή βάση. Για λεπτομερή αναφορά API, δείτε το [Aspose.Cells for Java Documentation](https://reference.aspose.com/cells/java/).

## Γρήγορες απαντήσεις
- **Ποια βιβλιοθήκη χρειάζομαι;** Aspose.Cells for Java (latest version)  
- **Μπορώ να δημιουργήσω ένα 3D γράφημα ράβδων;** Yes – use `ChartType.BAR_3_D`  
- **Χρειάζομαι άδεια;** A valid license removes evaluation limits  
- **Ποιες εκδόσεις του Excel υποστηρίζονται;** All major versions from 2003 to 2023  
- **Μπορεί να εξαχθεί το γράφημα ως εικόνα;** Yes – call `chart.toImage()` after the chart is created  

## Τι είναι τα 3D διαγράμματα;

Τα 3D διαγράμματα προσθέτουν βάθος στις παραδοσιακές 2D απεικονίσεις, βοηθώντας τους θεατές να κατανοήσουν πιο διαισθητικά τις πολυ‑διάστατες σχέσεις. Είναι ιδιαίτερα χρήσιμα όταν χρειάζεται να συγκρίνετε πολλές κατηγορίες πλάι‑πλάι διατηρώντας μια σαφή οπτική ιεραρχία. Προσθέτοντας μια τρίτη διάσταση, αυτά τα διαγράμματα μπορούν να επισημάνουν διαφορές στο μέγεθος που μπορεί να είναι λιγότερο εμφανείς σε επίπεδες αναπαραστάσεις, καθιστώντας τα σύνθετα δεδομένα πιο εύκολα στην ερμηνεία για τα επιχειρηματικά ενδιαφερόμενα μέρη.

## Γιατί να χρησιμοποιήσετε το Aspose.Cells for Java για τη δημιουργία 3D γραφήματος ράβδων;

Το Aspose.Cells for Java παρέχει πάνω από 150 ενσωματωμένους τύπους διαγραμμάτων και υποστηρίζει πάνω από 100 συναρτήσεις Excel, προσφέροντάς σας μια πλήρως εξοπλισμένη μηχανή που λειτουργεί σε όλες τις εκδόσεις του Excel από το 2003 έως το 2023 χωρίς την ανάγκη του Microsoft Office. Αυτό σημαίνει ότι μπορείτε να **generate 3d bar chart** αντικείμενα προγραμματιστικά με προβλέψιμα αποτελέσματα και ελάχιστο κόστος.

## Ρύθμιση του Aspose.Cells for Java

### Λήψη και εγκατάσταση
Μπορείτε να κατεβάσετε τη βιβλιοθήκη Aspose.Cells for Java από την επίσημη ιστοσελίδα. Ακολουθήστε τις παρεχόμενες οδηγίες Maven/Gradle ή προσθέστε το JAR απευθείας στο classpath του έργου σας.

### Αρχικοποίηση άδειας
Η κλάση `License` χρησιμοποιείται για την εφαρμογή της άδειας Aspose.Cells και την ενεργοποίηση της πλήρους λειτουργικότητας.  

## Πώς να αποθηκεύσετε ένα γράφημα Excel ως εικόνα;

`Chart.toImage()` αποδίδει το γράφημα σε αρχείο εικόνας.  
Φορτώστε το βιβλίο εργασίας σας, δημιουργήστε ένα γράφημα, και στη συνέχεια καλέστε τη μέθοδο `toImage` – αυτή η ενιαία κλήση γράφει την οπτική αναπαράσταση του γραφήματος σε αρχείο PNG, JPEG ή BMP στον δίσκο. Η εξαγόμενη εικόνα διατηρεί την ακριβή 3‑D προοπτική, τα χρώματα και τις υπομνήματα που βλέπετε στο Excel, καθιστώντας την έτοιμη για ενσωμάτωση σε αναφορές, ιστοσελίδες ή περιλήψεις email.

## Δημιουργία βασικού 3D διαγράμματος

### Εισαγωγή απαραίτητων βιβλιοθηκών
Πρώτα, φέρετε τις απαιτούμενες κλάσεις στο πεδίο εφαρμογής:  

### Αρχικοποίηση βιβλίου εργασίας

`Workbook` αντιπροσωπεύει ένα αρχείο Excel στη μνήμη.  
Δημιουργήστε ένα νέο βιβλίο εργασίας που θα φιλοξενήσει το γράφημα:  

### Προσθήκη δεδομένων στο γράφημα
Συμπληρώστε το φύλλο εργασίας με δείγμα δεδομένων που θα αναφερθεί το γράφημα:  

## Πώς να δημιουργήσετε 3D γράφημα ράβδων σε Java

`ChartType.BAR_3_D` καθορίζει ένα τρισδιάστατο γράφημα ράβδων.  
Για να δημιουργήσετε ένα 3D γράφημα ράβδων, προσθέτετε ένα αντικείμενο γραφήματος στο φύλλο εργασίας, ορίζετε τον τύπο του σε `ChartType.BAR_3_D`, και στη συνέχεια συνδέετε τις σειρές δεδομένων στα κελιά που περιέχουν τις τιμές σας. Αφού διαμορφώσετε την εμφάνιση του γραφήματος, μπορείτε να το αποδώσετε ή να το εξάγετε όπως χρειάζεται.  

## Αποθήκευση του γραφήματος σε αρχείο
Τέλος, γράψτε το βιβλίο εργασίας (που τώρα περιέχει το 3‑D γράφημα) στον δίσκο. Αυτό επίσης **save workbook xlsx** σε τυπική μορφή Excel:  

## Πώς να δημιουργήσετε 3D γράφημα πίτας με το Aspose.Cells for Java
Εάν χρειάζεστε μια οπτικοποίηση τύπου πίτας, η ροή εργασίας είναι σχεδόν ταυτόσημη—αλλά αλλάζει το enum `ChartType`. Αντικαταστήστε το `ChartType.BAR_3_D` με `ChartType.PIE_3_D` όταν προσθέτετε το γράφημα, και κατευθύνετε τις σειρές στο ίδιο εύρος δεδομένων. Μετά τη δημιουργία του γραφήματος μπορείτε να ορίσετε έναν περιγραφικό τίτλο, να προσαρμόσετε τα χρώματα των φέτων, και να εξάγετε το αποτέλεσμα ως εικόνα. Αυτή η προσέγγιση σας επιτρέπει να επαναχρησιμοποιήσετε τον ίδιο κώδικα προετοιμασίας δεδομένων ενώ παρέχετε διαφορετική οπτική προοπτική.  

## Πώς να εξάγετε το γράφημα ως εικόνα σε Java

`ImageFormat.getPng()` επιστρέφει τη μορφή εικόνας PNG για εξαγωγή.  
Η μέθοδος `toImage` του αντικειμένου `Chart` αποθηκεύει το γράφημα ως αρχείο εικόνας. Μπορείτε να εξάγετε οποιοδήποτε 3D γράφημα σε ραστερ εικόνα με μία κλήση: `chart.toImage("myChart.png", ImageFormat.getPng())`. Αυτή η μέθοδος αποδίδει το γράφημα ακριβώς όπως εμφανίζεται στο Excel, διατηρώντας το 3‑D βάθος, τα χρώματα και τις υπομνήματα, και γράφει το αποτέλεσμα στη συγκεκριμένη διαδρομή αρχείου. Χρησιμοποιήστε PNG για ποιότητα χωρίς απώλειες ή JPEG για μικρότερα μεγέθη αρχείου όταν ενσωματώνετε την εικόνα σε διαδικτυακές αναφορές.

## Διαφορετικοί τύποι 3D διαγραμμάτων
Το Aspose.Cells for Java υποστηρίζει διάφορες παραλλαγές 3D διαγραμμάτων που μπορείτε να **add 3d chart excel** αρχεία με:

- **Bar charts** – ιδανικά για σύγκριση κατηγοριών.  
- **Pie charts** – δείχνουν τις ποσοστιαίες συνεισφορές (συμπεριλαμβανομένου του 3D pie).  
- **Line charts** – απεικονίζουν τάσεις με την πάροδο του χρόνου.  
- **Area charts** – τονίζουν το μέγεθος της αλλαγής.  

Μπορείτε να αλλάξετε το enum `ChartType` σε οποιονδήποτε από τους παραπάνω ενώ διατηρείτε το ίδιο πρότυπο δημιουργίας.

## Προηγμένη προσαρμογή γραφήματος

### Προσθήκη τίτλων και ετικετών
Δώστε στο γράφημα σας πλαίσιο ορίζοντας έναν περιγραφικό τίτλο και ετικέτες αξόνων.

### Προσαρμογή χρωμάτων και στυλ
Χρησιμοποιήστε τη μέθοδο `chart.getSeries().get(i).getArea().setForegroundColor(Color.getRGB(...))` για να ταιριάξετε την εταιρική ταυτότητα.

### Εργασία με άξονες γραφήματος
Ρυθμίστε προσεκτικά τις κλίμακες, τα διαστήματα και τα σημεία σήμανσης των αξόνων για να βελτιώσετε την αναγνωσιμότητα.

### Προσθήκη υπομνημάτων
Ενεργοποιήστε τα υπομνήματα με `chart.getLegend().setVisible(true)` ώστε οι θεατές να μπορούν να αναγνωρίσουν κάθε σειρά δεδομένων.

### Εξαγωγή διαγραμμάτων ως εικόνες
Όταν χρειάζεστε μια στατική εικόνα για μια διαδικτυακή αναφορά, καλέστε `chart.toImage("chart.png", ImageFormat.getPng())`. Αυτό καλύπτει την περίπτωση χρήσης **convert chart png** χωρίς να αφήσετε το βιβλίο εργασίας.

## Ενσωμάτωση δεδομένων
Το Aspose.Cells for Java μπορεί να αντλήσει δεδομένα από βάσεις δεδομένων, αρχεία CSV ή ζωντανά APIs. Απλώς συμπληρώστε τα κελιά του φύλλου εργασίας με τα ληφθέντα δεδομένα πριν συνδέσετε το εύρος στο γράφημα. Αυτό διατηρεί τη ροή εργασίας **add 3d chart excel** δυναμική και ενημερωμένη.

## Συχνές ερωτήσεις

**Q: Πώς μπορώ να προσθέσω πολλαπλές σειρές δεδομένων σε ένα 3D γράφημα;**  
A: Use `chart.getNSeries().add()` for each series range and ensure the chart type remains 3‑D (e.g., `ChartType.BAR_3_D` or `ChartType.PIE_3_D`).

**Q: Μπορώ να εξάγω 3D διαγράμματα που δημιουργήθηκαν με το Aspose.Cells for Java σε άλλες μορφές;**  
A: Yes, you can save the chart as PNG, JPEG, or PDF by calling the appropriate `chart.toImage()` overload or `workbook.save()` with an image or PDF format, satisfying the **convert chart png** requirement.

**Q: Είναι δυνατόν να δημιουργήσετε διαδραστικά 3D διαγράμματα με το Aspose.Cells for Java;**  
A: Aspose.Cells focuses on static Excel charts. For interactive web‑based 3‑D visualizations, consider coupling Excel data with JavaScript libraries such as Three.js.

**Q: Μπορώ να αυτοματοποιήσω τη διαδικασία ενημέρωσης των δεδομένων στα 3D διαγράμματά μου;**  
A: Absolutely. Load new data into the worksheet programmatically and refresh the chart range; the next time the workbook is opened, the chart reflects the updated values.

**Q: Πού μπορώ να βρω περισσότερους πόρους και τεκμηρίωση για το Aspose.Cells for Java;**  
A: You can find comprehensive documentation and resources for Aspose.Cells for Java at the website: [Aspose.Cells for Java Documentation](https://reference.aspose.com/cells/java/).

**Q: Πώς ελέγχω την ανάλυση της εικόνας κατά την εξαγωγή ενός γραφήματος;**  
A: Set the `ImageOrPrintOptions` object's `setResolution` property before calling `chart.toImage()`. Higher DPI values produce sharper images, which is useful for print‑ready reports.

**Q: Μπορώ να εξάγω ένα γράφημα απευθείας σε αρχείο PDF;**  
A: Yes. Use `chart.toImage("chart.pdf", ImageFormat.getPdf())` or save the entire workbook as PDF with `workbook.save("output.pdf", SaveFormat.Pdf)`; the chart will be embedded in the PDF.

**Τελευταία ενημέρωση:** 2026-12-22  
**Δοκιμή με:** Aspose.Cells for Java 24.12 (latest)  
**Συγγραφέας:** Aspose

## Σχετικά tutorials

- [Δημιουργία διαγραμμάτων πίτας στο Excel χρησιμοποιώντας Aspose.Cells for Java: Ένας ολοκληρωμένος οδηγός](/cells/java/charts-graphs/master-pie-chart-creation-excel-aspose-cells-java/)
- [aspose cells java – Δημιουργία γραφήματος Excel με Σχόλια](/cells/java/advanced-excel-charts/chart-annotations/)
- [Προσθήκη ετικετών δεδομένων σε γράφημα Excel με Aspose.Cells Java](/cells/java/advanced-excel-charts/chart-interactivity/)

```java
// Initialize Aspose.Cells license
License license = new License();
license.setLicense("path_to_license_file.xml");
```

```java
import com.aspose.cells.*;
```

```java
Workbook workbook = new Workbook();
```

```java
Worksheet worksheet = workbook.getWorksheets().get(0);

// Adding data to cells
worksheet.getCells().get("A1").putValue("Category");
worksheet.getCells().get("A2").putValue("A");
worksheet.getCells().get("A3").putValue("B");
worksheet.getCells().get("A4").putValue("C");

worksheet.getCells().get("B1").putValue("Value");
worksheet.getCells().get("B2").putValue(10);
worksheet.getCells().get("B3").putValue(20);
worksheet.getCells().get("B4").putValue(30);
```

```java
int chartIndex = worksheet.getCharts().add(ChartType.BAR_3_D, 5, 0, 15, 5);
Chart chart = worksheet.getCharts().get(chartIndex);

// Setting the data range for the chart
chart.getNSeries().add("A2:B4", true);

// Customizing chart attributes
chart.getChartArea().getBorder().setVisible(false);
chart.getChartTitle().setText("3D Bar Chart");
```

```java
workbook.save("3D_Chart.xlsx");
```

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}