---
category: general
date: 2026-12-20
description: Μάθετε πώς να δημιουργείτε ένα βιβλίο εργασίας Excel με Python, να εισάγετε
  ημερομηνίες, να μορφοποιείτε τα κελιά με μορφή mm/dd/yyyy, να χρωματίζετε τα κελιά
  βάσει της ημερομηνίας και να αποθηκεύετε το βιβλίο εργασίας ως XLSX.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create excel workbook python
- color cells based on date
- save workbook as xlsx
- insert dates into excel cells
- format cells with mm/dd/yyyy
language: el
lastmod: 2026-12-20
og_description: Create Excel workbook Python, insert dates, apply mm/dd/yyyy format,
  color cells based on date and save as XLSX – complete step‑by‑step guide.
og_image_alt: Screenshot of an Excel sheet where rows are colored pink for dates that
  fall on yesterday
og_title: Δημιουργία βιβλίου εργασίας Excel σε Python – προσθήκη ημερομηνιών, μορφοποίηση
  και χρωματισμός κελιών
schemas:
- author: Aspose
  dateModified: '2026-12-20'
  description: Learn how to create Excel workbook Python, insert dates, format cells
    with mm/dd/yyyy, color cells based on date, and save workbook as XLSX.
  headline: How to create Excel workbook in Python and format dates
  type: TechArticle
- description: Learn how to create Excel workbook Python, insert dates, format cells
    with mm/dd/yyyy, color cells based on date, and save workbook as XLSX.
  name: How to create Excel workbook in Python and format dates
  steps:
  - name: Open `TimePeriodExample.xlsx` in Microsoft Excel or LibreOffice Calc.
    text: Open `TimePeriodExample.xlsx` in Microsoft Excel or LibreOffice Calc.
  - name: Check that cells `I19` and `K20` display dates in the `mm/dd/yyyy` format.
    text: Check that cells `I19` and `K20` display dates in the `mm/dd/yyyy` format.
  - name: If one of the dates equals yesterday’s date, the cell background should
      be pink.
    text: If one of the dates equals yesterday’s date, the cell background should
      be pink.
  - name: The label “Yesterday” appears in cell `I20`.
    text: The label “Yesterday” appears in cell `I20`.
  type: HowTo
tags:
- Python
- Excel automation
- Aspose.Cells
- Date formatting
title: Πώς να δημιουργήσετε βιβλίο εργασίας Excel σε Python και να μορφοποιήσετε ημερομηνίες
url: /el/python/formatting/how-to-create-excel-workbook-in-python-and-format-dates/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Πώς να δημιουργήσετε βιβλίο εργασίας Excel σε Python και να μορφοποιήσετε ημερομηνίες

Αν χρειάζεστε **create Excel workbook Python** και να εφαρμόσετε οπτικές ενδείξεις βάσει ημερομηνιών, αυτός ο οδηγός σας δείχνει τα ακριβή βήματα. Θα δείτε πώς να εισάγετε ημερομηνίες σε κελιά Excel, να μορφοποιήσετε αυτά τα κελιά με `mm/dd/yyyy`, να χρωματίσετε κελιά βάσει ημερομηνίας, και τελικά **save workbook as XLSX**.

Η εργασία με ημερομηνίες σε λογιστικά φύλλα είναι μια κοινή απαίτηση για αναφορές, πίνακες ελέγχου και επικύρωση δεδομένων. Στο τέλος αυτού του οδηγού θα έχετε ένα έτοιμο‑για‑εκτέλεση script που παράγει ένα βιβλίο εργασίας όπου οι ημερομηνίες του χθες επισημαίνονται με ροζ, κάνοντας τις τάσεις άμεσα ορατές.

## Προαπαιτούμενα

* Python 3.8+ εγκατεστημένο  
* `aspose-cells` Python package (η εμπορική βιβλιοθήκη που χρησιμοποιείται στο παράδειγμα)  
* Βασική εξοικείωση με συναρτήσεις Python και αντικειμενοστραφή κώδικα  

```bash
pip install aspose-cells
```

> **Σημείωση:** Η Aspose.Cells προσφέρει μια δωρεάν λειτουργία αξιολόγησης που λειτουργεί χωρίς άδεια για σκοπούς δοκιμής.

## Βήμα 1: Ρύθμιση της δομής του έργου

Δημιουργήστε ένα νέο φάκελο για τον οδηγό, π.χ. `excel_date_demo`. Μέσα σε αυτόν τον φάκελο, προσθέστε ένα αρχείο με όνομα `main.py`. Η απομόνωση του script το κάνει εύκολο στην εκτέλεση και επαναχρησιμοποίηση.

```text
excel_date_demo/
├── main.py
└── README.md   # optional documentation
```

## Βήμα 2: Δημιουργία βιβλίου εργασίας Excel σε Python

Το πρώτο πρακτικό βήμα είναι να **create Excel workbook Python** χρησιμοποιώντας Aspose.Cells. Ένα αντικείμενο `Workbook` αντιπροσωπεύει ολόκληρο το αρχείο, και το πρώτο φύλλο εργασίας είναι έτοιμο για εισαγωγή δεδομένων.

```python
# main.py
from aspose.cells import Workbook, FormatConditionType, BackgroundType, TimePeriodType, SaveFormat
from aspose.pydrawing import Color
from datetime import datetime

# Create a new workbook and get the first worksheet
workbook = Workbook()
worksheet = workbook.worksheets[0]
```

Δημιουργώντας το βιβλίο εργασίας με αυτόν τον τρόπο σας δίνει πλήρη έλεγχο πάνω στα φύλλα, τα κελιά και τη μορφοποίηση χωρίς να χρειάζεται να ανοίξετε το Excel.

## Βήμα 3: Εισαγωγή ημερομηνιών σε κελιά Excel

Στη συνέχεια, **insert dates into Excel cells**. Το παράδειγμα γράφει δύο δείγματες ημερομηνίες—30 Ιουλίου 2008 και 3 Αυγούστου 2008—στα κελιά `I19` και `K20`. Μπορείτε να επεκτείνετε το λεξικό με οποιαδήποτε ημερομηνία χρειάζεστε.

```python
# Insert sample dates and apply a standard date number format (mm/dd/yyyy)
sample_dates = {
    "I19": datetime(2008, 7, 30),
    "K20": datetime(2008, 8, 3)
}

for address, date_value in sample_dates.items():
    cell = worksheet.cells[address]
    cell.put_value(date_value)          # place the datetime object
    style = cell.get_style()
    style.number = 30                    # 30 = "mm/dd/yyyy"
    cell.set_style(style)                # apply the mm/dd/yyyy format
```

Η γραμμή `style.number = 30` υλοποιεί την απαίτηση **format cells with mm/dd/yyyy**, διασφαλίζοντας ότι το Excel εμφανίζει την ημερομηνία ακριβώς όπως επιθυμείτε.

## Βήμα 4: Ορισμός υπό συνθήκη μορφοποίησης για χρωματισμό κελιών βάσει ημερομηνίας

Τώρα αντιμετωπίζουμε την απαίτηση **color cells based on date**. Η Aspose.Cells υποστηρίζει τύπους υπό συνθήκη μορφοποίησης, συμπεριλαμβανομένου του `TIME_PERIOD`. Θα επισημάνουμε οποιοδήποτε κελί περιέχει ημερομηνία που ταιριάζει με το “Yesterday”.

```python
# Add a Time‑Period conditional format (Yesterday) to the range I19:K20
cond_range = worksheet.conditional_formattings.add_range("I19:K20")
cond_index = cond_range.add_condition(FormatConditionType.TIME_PERIOD)
condition = cond_range[cond_index]

# Define the visual style applied when the condition matches
condition.style.background_color = Color.pink
condition.style.pattern = BackgroundType.SOLID
condition.time_period = TimePeriodType.YESTERDAY
```

Η γραμμή `condition.time_period = TimePeriodType.YESTERDAY` λέει στο Excel να αξιολογεί κάθε κελί στην περιοχή και να εφαρμόζει το ροζ φόντο όταν η ημερομηνία ισούται με την ημερομηνία του χθες.

### Προαιρετική ετικέτα για σαφήνεια

Η προσθήκη ετικέτας βοηθά τους αναγνώστες να καταλάβουν γιατί ένα κελί είναι χρωματισμένο.

```python
# Optional: add a label indicating the condition
worksheet.cells["I20"].put_value("Yesterday")
```

## Βήμα 5: Αυτόματη προσαρμογή στηλών ώστε τα μορφοποιημένα κελιά να είναι πλήρως ορατά

Το Excel μπορεί να περικόψει το περιεχόμενο των κελιών αν το πλάτος των στηλών είναι πολύ στενό. Η αυτόματη προσαρμογή εξασφαλίζει ότι οι ημερομηνίες και το ροζ φόντο είναι πλήρως ορατά.

```python
# Auto‑fit column L (index 12) to show the formatted cells
worksheet.auto_fit_column(12)
```

## Βήμα 6: Αποθήκευση βιβλίου εργασίας ως XLSX

Τέλος, **save workbook as XLSX**. Επιλέξτε έναν φάκελο στον οποίο έχετε δικαίωμα εγγραφής· το script εκτυπώνει τη πλήρη διαδρομή μόλις αποθηκευτεί.

```python
# Save the workbook
output_path = "TimePeriodExample.xlsx"   # adjust path as needed
workbook.save(output_path, SaveFormat.XLSX)

print(f"Workbook saved to: {output_path}")
```

Η εκτέλεση του `main.py` δημιουργεί το `TimePeriodExample.xlsx` στον ίδιο φάκελο. Το άνοιγμα του αρχείου στο Excel εμφανίζει τις δύο ημερομηνίες, και οι δύο μορφοποιημένες ως `mm/dd/yyyy`. Αν κάποια από τις ημερομηνίες είναι η χθεσινή, το φόντο του κελιού εμφανίζεται ροζ.

## Βήμα 7: Επαλήθευση του αποτελέσματος

Για να επιβεβαιώσετε ότι όλα λειτούργησαν:

1. Ανοίξτε το `TimePeriodExample.xlsx` στο Microsoft Excel ή στο LibreOffice Calc.  
2. Ελέγξτε ότι τα κελιά `I19` και `K20` εμφανίζουν ημερομηνίες στη μορφή `mm/dd/yyyy`.  
3. Αν μία από τις ημερομηνίες ισούται με την ημερομηνία του χθες, το φόντο του κελιού πρέπει να είναι ροζ.  
4. Η ετικέτα “Yesterday” εμφανίζεται στο κελί `I20`.

Αν τα χρώματα δεν εμφανιστούν, βεβαιωθείτε ότι η περιοχή υπό συνθήκη μορφοποίησης (`I19:K20`) καλύπτει τα επιθυμητά κελιά και ότι η σταθερά `TimePeriodType.YESTERDAY` έχει οριστεί σωστά.

## Κοινές παραλλαγές και ειδικές περιπτώσεις

| Κατάσταση | Προσαρμογή |
|-----------|------------|
| **Διαφορετικό εύρος ημερομηνιών** | Αλλάξτε τη συμβολοσειρά εύρους στην `add_range("I19:K20")` ώστε να ταιριάζει με τα δεδομένα σας. |
| **Άλλες χρονικές περιόδους** | Αντικαταστήστε το `TimePeriodType.YESTERDAY` με `TODAY`, `LAST_WEEK`, `NEXT_MONTH`, κ.λπ. |
| **Πολλαπλά χρώματα** | Προσθέστε επιπλέον συνθήκες στην ίδια `cond_range` με διαφορετικές τιμές `background_color`. |
| **Μεγάλα σύνολα δεδομένων** | Κάντε βρόχο στις γραμμές προγραμματιστικά και εφαρμόστε υπό συνθήκη μορφοποίηση σε ολόκληρη τη στήλη (π.χ., `"A2:A1000"`). |
| **Χωρίς άδεια Aspose** | Η λειτουργία αξιολόγησης λειτουργεί, αλλά θα εμφανιστεί υδατογράφημα στο αποθηκευμένο αρχείο. Αποκτήστε άδεια για χρήση σε παραγωγή. |

## Συμβουλή επαγγελματία: επαναχρησιμοποίηση της λογικής μορφοποίησης

Αν χρειάζεται να εφαρμόσετε τον ίδιο κανόνα **color cells based on date** σε πολλά φύλλα εργασίας, ενσωματώστε τη λογική σε μια συνάρτηση:

```python
def apply_yesterday_highlight(worksheet, address_range):
    cond_range = worksheet.conditional_formattings.add_range(address_range)
    cond_index = cond_range.add_condition(FormatConditionType.TIME_PERIOD)
    condition = cond_range[cond_index]
    condition.style.background_color = Color.pink
    condition.style.pattern = BackgroundType.SOLID
    condition.time_period = TimePeriodType.YESTERDAY
```

Καλέστε τη `apply_yesterday_highlight(worksheet, "I19:K20")` όπου χρειάζεστε τον κανόνα.

## Συμπέρασμα

Τώρα γνωρίζετε πώς να **create Excel workbook Python**, **insert dates into Excel cells**, **format cells with mm/dd/yyyy**, **color cells based on date**, και **save workbook as XLSX** χρησιμοποιώντας Aspose.Cells. Το πλήρες script εκτελείται χωρίς εξωτερικές εγκαταστάσεις του Excel και παράγει ένα επαγγελματικό αρχείο έτοιμο για αναφορές ή περαιτέρω αυτοματοποίηση.

Στη συνέχεια, εξερευνήστε σχετικά θέματα όπως:

* Προσθήκη διαγραμμάτων που αντιδρούν σε υπό συνθήκη μορφοποίηση  
* Εξαγωγή του βιβλίου εργασίας σε PDF με `SaveFormat.PDF`  
* Χρήση ανοιχτού κώδικα εναλλακτικών όπως `openpyxl` για βασική μορφοποίηση  

Πειραματιστείτε με διαφορετικά εύρη ημερομηνιών, χρώματα και υπό συνθήκη κανόνες για να ταιριάζουν στην ειδική σας περίπτωση χρήσης. Καλή προγραμματιστική!

## Τι πρέπει να μάθετε στη συνέχεια;

Τα παρακάτω tutorials καλύπτουν στενά σχετικά θέματα που βασίζονται στις τεχνικές που παρουσιάζονται σε αυτόν τον οδηγό. Κάθε πόρος περιλαμβάνει πλήρη παραδείγματα κώδικα με βήμα‑βήμα εξηγήσεις για να σας βοηθήσει να κατακτήσετε πρόσθετες δυνατότητες API και να εξερευνήσετε εναλλακτικές προσεγγίσεις υλοποίησης στα δικά σας έργα.

- [Δημιουργία βιβλίου εργασίας Excel Python με Aspose.Cells](/cells/english/python/workbook-operations/create-excel-workbook-python-with-aspose-cells/)
- [Δημιουργία βιβλίου εργασίας Excel Python – Οδηγός βήμα‑βήμα με Aspose.Cells](/cells/english/python/workbook-operations/create-excel-workbook-python-step-by-step-guide-with-aspose/)
- [Δημιουργία βιβλίου εργασίας Excel Python – Πλήρης οδηγός με Aspose.Cells](/cells/english/python/formatting/create-excel-workbook-python-full-guide-with-aspose-cells/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}