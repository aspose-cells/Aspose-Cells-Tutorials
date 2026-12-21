---
category: general
date: 2026-12-20
description: Learn how to create Excel workbook Python, insert dates, format cells
  with mm/dd/yyyy, color cells based on date, and save workbook as XLSX.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create excel workbook python
- color cells based on date
- save workbook as xlsx
- insert dates into excel cells
- format cells with mm/dd/yyyy
language: fr
lastmod: 2026-12-20
og_description: Créer un classeur Excel avec Python, insérer des dates, appliquer
  le format mm/jj/aaaa, colorer les cellules selon la date et enregistrer en XLSX
  – guide complet étape par étape.
og_image_alt: Screenshot of an Excel sheet where rows are colored pink for dates that
  fall on yesterday
og_title: Créer un classeur Excel en Python – ajouter des dates, formater et colorer
  les cellules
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
title: Comment créer un classeur Excel en Python et formater les dates
url: /fr/python/formatting/how-to-create-excel-workbook-in-python-and-format-dates/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Comment créer un classeur Excel en Python et formater les dates

Si vous devez **create Excel workbook Python** et appliquer des repères visuels basés sur les dates, ce guide vous montre les étapes exactes. Vous verrez comment insérer des dates dans des cellules Excel, formater ces cellules avec `mm/dd/yyyy`, colorer les cellules en fonction de la date, et enfin **save workbook as XLSX**.

Travailler avec des dates dans les feuilles de calcul est une exigence courante pour les rapports, les tableaux de bord et la validation des données. À la fin de ce tutoriel, vous disposerez d’un script prêt à l’exécution qui génère un classeur où les dates d’hier sont mises en évidence en rose, rendant les tendances immédiatement visibles.

## Prérequis

* Python 3.8+ installé  
* `aspose-cells` Python package (la bibliothèque commerciale utilisée dans l’exemple)  
* Familiarité de base avec les fonctions Python et le code orienté objet  

Vous pouvez installer le package Aspose.Cells avec pip:

```bash
pip install aspose-cells
```

> **Note :** Aspose.Cells propose un mode d’évaluation gratuit qui fonctionne sans licence à des fins de test.

## Étape 1 : Configurer la structure du projet

Créez un nouveau dossier pour le tutoriel, par ex. `excel_date_demo`. À l’intérieur de ce dossier, ajoutez un fichier nommé `main.py`. Garder le script isolé le rend facile à exécuter et à réutiliser.

```text
excel_date_demo/
├── main.py
└── README.md   # optional documentation
```

## Étape 2 : Créer un classeur Excel en Python

La première étape concrète consiste à **create Excel workbook Python** en utilisant Aspose.Cells. Un objet `Workbook` représente le fichier complet, et la première feuille de calcul est prête pour la saisie de données.

```python
# main.py
from aspose.cells import Workbook, FormatConditionType, BackgroundType, TimePeriodType, SaveFormat
from aspose.pydrawing import Color
from datetime import datetime

# Create a new workbook and get the first worksheet
workbook = Workbook()
worksheet = workbook.worksheets[0]
```

Créer le classeur de cette manière vous donne un contrôle total sur les feuilles, les cellules et le formatage sans lancer Excel lui‑même.

## Étape 3 : Insérer des dates dans les cellules Excel

Ensuite, **insert dates into Excel cells**. L’exemple écrit deux dates d’exemple — 30 juillet 2008 et 3 août 2008 — dans les cellules `I19` et `K20`. Vous pouvez étendre le dictionnaire avec n’importe quelle date dont vous avez besoin.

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

La ligne `style.number = 30` implémente l’exigence **format cells with mm/dd/yyyy**, garantissant qu’Excel affiche la date exactement comme souhaité.

## Étape 4 : Définir un format conditionnel pour colorer les cellules en fonction de la date

Nous abordons maintenant l’exigence **color cells based on date**. Aspose.Cells prend en charge les types de mise en forme conditionnelle, y compris `TIME_PERIOD`. Nous mettrons en évidence toute cellule contenant une date correspondant à « Yesterday ».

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

La ligne `condition.time_period = TimePeriodType.YESTERDAY` indique à Excel d’évaluer chaque cellule de la plage et d’appliquer le fond rose lorsque la date correspond à la date d’hier.

### Étiquette optionnelle pour plus de clarté

Ajouter une étiquette aide les lecteurs à comprendre pourquoi une cellule est colorée.

```python
# Optional: add a label indicating the condition
worksheet.cells["I20"].put_value("Yesterday")
```

## Étape 5 : Ajuster automatiquement les colonnes afin que les cellules formatées soient entièrement visibles

Excel peut tronquer le contenu des cellules si la largeur des colonnes est trop étroite. L’ajustement automatique garantit que les dates et le fond rose sont entièrement visibles.

```python
# Auto‑fit column L (index 12) to show the formatted cells
worksheet.auto_fit_column(12)
```

## Étape 6 : Enregistrer le classeur au format XLSX

Enfin, nous **save workbook as XLSX**. Choisissez un répertoire où vous avez les droits d’écriture ; le script affiche le chemin complet une fois enregistré.

```python
# Save the workbook
output_path = "TimePeriodExample.xlsx"   # adjust path as needed
workbook.save(output_path, SaveFormat.XLSX)

print(f"Workbook saved to: {output_path}")
```

L’exécution de `main.py` crée `TimePeriodExample.xlsx` dans le même dossier. L’ouverture du fichier dans Excel affiche les deux dates, toutes deux formatées en `mm/dd/yyyy`. Si l’une des dates correspond à hier, le fond de la cellule apparaît en rose.

## Étape 7 : Vérifier le résultat

Pour confirmer que tout a fonctionné :

1. Ouvrez `TimePeriodExample.xlsx` dans Microsoft Excel ou LibreOffice Calc.  
2. Vérifiez que les cellules `I19` et `K20` affichent les dates au format `mm/dd/yyyy`.  
3. Si l’une des dates correspond à la date d’hier, le fond de la cellule doit être rose.  
4. L’étiquette « Yesterday » apparaît dans la cellule `I20`.

Si les couleurs n’apparaissent pas, assurez‑vous que la plage de mise en forme conditionnelle (`I19:K20`) couvre les cellules cibles et que la constante `TimePeriodType.YESTERDAY` est correctement définie.

## Variations courantes et cas limites

| Situation | Ajustement |
|-----------|------------|
| **Plage de dates différente** | Modifiez la chaîne de plage dans `add_range("I19:K20")` pour correspondre à vos données. |
| **Autres périodes** | Remplacez `TimePeriodType.YESTERDAY` par `TODAY`, `LAST_WEEK`, `NEXT_MONTH`, etc. |
| **Couleurs multiples** | Ajoutez des conditions supplémentaires au même `cond_range` avec des valeurs `background_color` différentes. |
| **Grands ensembles de données** | Parcourez les lignes de manière programmatique et appliquez la mise en forme conditionnelle à toute la colonne (par ex., `"A2:A1000"`). |
| **Pas de licence Aspose** | Le mode d’évaluation fonctionne, mais un filigrane apparaîtra dans le fichier enregistré. Obtenez une licence pour une utilisation en production. |

## Astuce pro : réutiliser la logique de formatage

Si vous devez appliquer la même règle **color cells based on date** sur plusieurs feuilles de calcul, encapsulez la logique dans une fonction :

```python
def apply_yesterday_highlight(worksheet, address_range):
    cond_range = worksheet.conditional_formattings.add_range(address_range)
    cond_index = cond_range.add_condition(FormatConditionType.TIME_PERIOD)
    condition = cond_range[cond_index]
    condition.style.background_color = Color.pink
    condition.style.pattern = BackgroundType.SOLID
    condition.time_period = TimePeriodType.YESTERDAY
```

Appelez `apply_yesterday_highlight(worksheet, "I19:K20")` partout où vous avez besoin de la règle.

## Conclusion

Vous savez maintenant comment **create Excel workbook Python**, **insert dates into Excel cells**, **format cells with mm/dd/yyyy**, **color cells based on date**, et **save workbook as XLSX** en utilisant Aspose.Cells. Le script complet s’exécute sans installation d’Excel externe et produit un fichier d’aspect professionnel prêt pour le reporting ou une automatisation supplémentaire.

Ensuite, explorez des sujets connexes tels que :

* Ajouter des graphiques qui réagissent à la mise en forme conditionnelle  
* Exporter le classeur en PDF avec `SaveFormat.PDF`  
* Utiliser des alternatives open‑source comme `openpyxl` pour le style de base  

Expérimentez avec différentes plages de dates, couleurs et règles conditionnelles pour répondre à votre cas d’utilisation spécifique. Bon codage !

## Que devriez‑vous apprendre ensuite ?

Les tutoriels suivants couvrent des sujets étroitement liés qui s’appuient sur les techniques démontrées dans ce guide. Chaque ressource comprend des exemples de code complets et fonctionnels avec des explications étape par étape pour vous aider à maîtriser des fonctionnalités API supplémentaires et à explorer des approches d’implémentation alternatives dans vos propres projets.

- [Créer un classeur Excel Python avec Aspose.Cells](/cells/english/python/workbook-operations/create-excel-workbook-python-with-aspose-cells/)
- [Créer un classeur Excel Python – Guide étape par étape avec Aspose.Cells](/cells/english/python/workbook-operations/create-excel-workbook-python-step-by-step-guide-with-aspose/)
- [Créer un classeur Excel Python – Guide complet avec Aspose.Cells](/cells/english/python/formatting/create-excel-workbook-python-full-guide-with-aspose-cells/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}