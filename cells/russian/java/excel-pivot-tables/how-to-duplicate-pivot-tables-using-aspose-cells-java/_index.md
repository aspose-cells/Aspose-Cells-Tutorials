---
category: general
date: 2026-12-02
description: Как дублировать сводные таблицы в Excel с помощью Aspose.Cells Java.
  Узнайте, как копировать строки, сохранять сводные таблицы и эффективно сохранять
  книгу.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to duplicate pivot
- how to copy rows
- copy rows excel workbook
- copy rows with pivot
- aspose.cells copy rows
language: ru
lastmod: 2026-12-02
og_description: Как дублировать сводные таблицы с помощью Aspose.Cells Java. Следуйте
  этому пошаговому руководству, чтобы копировать строки, сохранять сводную таблицу
  неизменной и сохранять книгу.
og_image_alt: Screenshot showing how to duplicate pivot tables by copying rows in
  an Excel workbook
og_title: Дублирование сводных таблиц в Excel с помощью Aspose.Cells Java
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
title: Как дублировать сводные таблицы с помощью Aspose.Cells Java
url: /ru/java/excel-pivot-tables/how-to-duplicate-pivot-tables-using-aspose-cells-java/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Как дублировать сводные таблицы с помощью Aspose.Cells Java

Если вам нужно **дублировать сводные** таблицы в рабочей книге Excel, это руководство покажет готовое решение, готовое к запуску. Копируя строки, содержащие оригинальную сводную таблицу, Aspose.Cells автоматически создаёт дубликат сводной таблицы в новом месте, сохраняя все соединения данных и форматирование.

Копирование строк в Excel может быть сложным, когда речь идёт о сводных таблицах, но Aspose.Cells берёт на себя логику диапазонов. В разделах ниже вы увидите, как **копировать строки**, сохранить сводную таблицу целой и сохранить изменённый файл — всё это с помощью простого Java‑кода.

## Предварительные требования

Прежде чем начать, убедитесь, что у вас есть:

- Java 17 (или новее), установленная и настроенная в вашей IDE.  
- Aspose.Cells for Java 23.9 или новее. Вы можете получить её с [сайта Aspose](https://purchase.aspose.com/).  
- Рабочая книга Excel (`input.xlsx`), содержащая как минимум одну сводную таблицу на первом листе.  
- Базовые знания структуры Java‑проекта и управления зависимостями Maven/Gradle.

## Шаг 1: Загрузить рабочую книгу, содержащую сводную таблицу

Первой операцией является открытие исходной рабочей книги. Aspose.Cells читает файл в объект `Workbook`, предоставляя доступ к каждому листу, ячейке и сводной таблице.

```java
import com.aspose.cells.*;

public class CopyPivotTableTutorial {
    public static void main(String[] args) throws Exception {
        // Load the workbook that contains the pivot table
        Workbook workbook = new Workbook("YOUR_DIRECTORY/input.xlsx");
```

**Почему это важно:** Загрузка файла создаёт представление в памяти, поэтому последующие операции, такие как **копирование строк со сводной**, выполняются без изменения оригинального файла на диске.

## Шаг 2: Получить лист, на котором находится сводная таблица

В большинстве книг сводная таблица размещена на первом листе, но вы можете выбрать любой лист по индексу или имени. Здесь мы получаем первый лист (`0`‑based индекс).

```java
        // Access the first worksheet where the pivot table resides
        Worksheet worksheet = workbook.getWorksheets().get(0);
```

**Подсказка:** Если у вас несколько сводных таблиц, используйте `worksheet.getPivotTables().get(index)`, чтобы выбрать конкретную перед копированием строк.

## Шаг 3: Скопировать строки 0‑20, начиная с строки 30 (дублировать сводную)

Метод `copyRows` копирует целый блок строк, включая любые вложенные сводные таблицы. Вызов ниже копирует строки 0‑20 и вставляет дубликат, начиная с строки 30.

```java
        // Copy rows 0‑20 to start at row 30.
        // This range copy also duplicates the pivot table within the new area.
        worksheet.getCells().copyRows(0, 20, 30);
```

**Как это работает:**  
- `firstRow` = 0 – индекс первой строки для копирования (ноль‑базовый).  
- `totalRows` = 20 – количество строк для копирования.  
- `newRowIndex` = 30 – начальная строка назначения.  

Поскольку исходный диапазон содержит сводную таблицу, Aspose.Cells автоматически создаёт новое определение сводной в целевом диапазоне. Это и есть основа **дублирования сводных** без ручного создания кэша сводных.

### Распространённые варианты

| Вариант | Фрагмент кода | Когда использовать |
|-----------|--------------|---------------------|
| Копировать другой диапазон | `worksheet.getCells().copyRows(5, 10, 50);` | Когда сводная начинается с более поздней строки. |
| Сохранить только оригинальное форматирование | `CopyOptions options = new CopyOptions(); options.setPasteType(PasteType.ALL); worksheet.getCells().copyRows(0, 20, 30, options);` | Если нужен более тонкий контроль над тем, что копируется. |
| Дублировать несколько сводных | Цикл по `worksheet.getPivotTables()` и вызов `copyRows` для диапазона каждой сводной. | Рабочие книги с несколькими сводными таблицами на одном листе. |

## Шаг 4: Сохранить изменённую рабочую книгу

После операции копирования запишите книгу обратно на диск. Можно перезаписать оригинальный файл или создать новый.

```java
        // Save the modified workbook with the copied pivot table
        workbook.save("YOUR_DIRECTORY/output.xlsx");
    }
}
```

**Проверка результата:** Откройте `output.xlsx` в Excel. Вы увидите оригинальную сводную таблицу без изменений и вторую сводную, начинающуюся с строки 31 (поскольку индексация нулевая, строка 30 — это 31‑я строка). Все поля данных, фильтры и вычисляемые элементы сохранены.

## Полный, готовый к запуску пример

Объединив все части, получаем полную программу, которую можно вставить в Java‑класс и сразу запустить:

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

**Ожидаемый результат:**  
- `output.xlsx` содержит оригинальную сводную таблицу на её исходном месте.  
- Вторая сводная появляется, начиная с строки 31, полностью копируя оригинальный макет и источник данных.  

Теперь вы можете использовать дублированную сводную для сравнительного анализа, отчётов за разные периоды или просто как резервную копию.

## Особые случаи и рекомендации по лучшим практикам

### 1. Несколько сводных таблиц на одном листе
Если исходный диапазон включает более одной сводной, `copyRows` дублирует **все** сводные в этом диапазоне. Чтобы скопировать только одну, сначала изолируйте её диапазон:

```java
int pivotStart = worksheet.getPivotTables().get(0).getRow();
int pivotRows = worksheet.getPivotTables().get(0).getRowCount();
worksheet.getCells().copyRows(pivotStart, pivotRows, newRow);
```

### 2. Большие рабочие книги
Копирование тысяч строк может потреблять много памяти. Используйте `Workbook.setMemorySetting(MemorySetting.MEMORY_PREFERENCE)`, чтобы Aspose.Cells работал в режиме низкого потребления памяти.

### 3. Сохранение формул, ссылающихся на оригинальную сводную
Формулы, указывающие на оригинальную сводную, остаются без изменений. Если нужно, чтобы они ссылались на новую сводную, скорректируйте их после копирования:

```java
worksheet.getCells().replace("\\$A\\$1", "$A$31", new ReplaceOptions(ReplaceOptions.REGEX));
```

### 4. Когда сводная использует внешний источник данных
Дублированная сводная продолжит использовать тот же внешний соединитель. Убедитесь, что соединение всё ещё действительно, либо пересоздайте его с помощью `PivotTable.setDataSource()`.

### 5. Копирование строк без сводной
Если исходный диапазон **не** содержит сводную, `copyRows` работает как обычное копирование строк. Это полезно, когда нужно **копировать строки в Excel‑книге** для других целей, например, перемещения строк заголовка.

## Часто задаваемые вопросы

**В: Копирует ли `copyRows` также стили ячеек?**  
О: Да. По умолчанию Aspose.Cells копирует значения, формулы, форматы и объединённые ячейки. Используйте `CopyOptions`, чтобы изменить это поведение.

**В: Можно ли копировать строки в другой лист?**  
О: Не напрямую через `copyRows`. Вместо этого скопируйте диапазон в объект `Range`, а затем используйте `range.copy(anotherWorksheet.getCells())`.

**В: Что происходит, если в целевой строке уже есть данные?**  
О: Метод перезаписывает существующие строки, начиная с указанного индекса. Очистите целевые строки заранее, если нужно их сохранить.

## Заключение

Теперь вы знаете, **как дублировать сводные** таблицы в рабочей книге Excel, используя метод `copyRows` библиотеки Aspose.Cells Java.


## Что изучать дальше?


Следующие руководства охватывают тесно связанные темы, расширяющие техники, продемонстрированные в этом руководстве. Каждый ресурс включает полностью работающие примеры кода с пошаговыми объяснениями, чтобы помочь вам освоить дополнительные возможности API и исследовать альтернативные подходы в ваших проектах.

- [How to copy pivot table in Java with Aspose.Cells – step‑by‑step guide](/cells/english/java/excel-pivot-tables/how-to-copy-pivot-table-in-java-with-aspose-cells-step-by-st/)
- [How to copy pivot tables between Excel workbooks in Java](/cells/english/java/excel-pivot-tables/how-to-copy-pivot-tables-between-excel-workbooks-in-java/)
- [How to Create Pivot Tables in Excel Using Aspose.Cells for Java&#58; A Comprehensive Guide](/cells/english/java/data-analysis/create-pivot-tables-excel-aspose-cells-java/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}