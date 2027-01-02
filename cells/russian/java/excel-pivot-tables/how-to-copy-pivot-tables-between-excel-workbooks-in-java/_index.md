---
category: general
date: 2027-01-01
description: Как копировать сводные таблицы в Java с помощью Aspose.Cells. Узнайте,
  как дублировать сводные таблицы, определить диапазон сводной таблицы и копировать
  диапазон между рабочими книгами.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to copy pivot
- duplicate pivot table
- duplicate excel pivot
- define pivot table range
- copy range between workbooks
language: ru
lastmod: 2027-01-01
og_description: Как копировать сводные таблицы в Java с помощью Aspose.Cells. Это
  руководство показывает, как дублировать сводные таблицы, определить диапазон сводной
  таблицы и копировать диапазон между рабочими книгами.
og_image_alt: Screenshot showing how to copy pivot tables between Excel workbooks
  in Java
og_title: Как копировать сводные таблицы между рабочими книгами Excel в Java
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
title: Как копировать сводные таблицы между книгами Excel в Java
url: /ru/java/excel-pivot-tables/how-to-copy-pivot-tables-between-excel-workbooks-in-java/
---

# Как копировать сводные таблицы между рабочими книгами Excel на Java

Если вам нужно **how to copy pivot** таблицы из одной рабочей книги в другую, это руководство предоставляет полное готовое решение. Независимо от того, создаёте ли вы движок отчетности или автоматизируете консолидацию данных, вы увидите, как точно дублировать сводную таблицу, не теряя её определения и форматирования.

Копирование сводной таблицы — это больше, чем перемещение сырых ячеек; необходимо сохранить кэш сводной таблицы и базовый диапазон. В следующих шагах мы будем **duplicate pivot table** объекты, **define pivot table range**, и **copy range between workbooks** с использованием библиотеки Aspose.Cells for Java.

## Что вам понадобится

- Java 17 или новее (код также компилируется с JDK 8+)
- Aspose.Cells for Java (версия 23.10 или новее) – добавьте Maven‑зависимость, показанную в первом блоке кода
- Два файла Excel: исходная рабочая книга, содержащая сводную таблицу, и пустая целевая рабочая книга (в руководстве целевая создаётся автоматически)

## Шаг 1: Добавьте Aspose.Cells в ваш проект

```xml
<!-- pom.xml -->
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-cells</artifactId>
    <version>23.10</version>
</dependency>
```

Добавление зависимости делает доступными классы `Workbook`, `Worksheet` и `Range`. После завершения сборки вы можете начать писать Java‑код, который **how to copy pivot** данные.

## Шаг 2: Загрузите исходную рабочую книгу и найдите диапазон сводной таблицы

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

**Why we define the range**: Aspose.Cells рассматривает сводную таблицу как сгруппированный набор ячеек. Явно создавая `Range`, охватывающий сводную таблицу, мы гарантируем, что кэш и настройки полей перемещаются вместе с данными. Пропуск этого шага часто приводит к простому копированию значений, что противоречит цели операций **duplicate excel pivot**.

## Шаг 3: Создайте целевую рабочую книгу

```java
        // Create an empty workbook that will receive the copied pivot
        Workbook destinationWorkbook = new Workbook();
        Worksheet destinationWorksheet = destinationWorkbook.getWorksheets().get(0);
```

Создание новой рабочей книги гарантирует, что в целевой книге не будет конфликтующего кэша сводных таблиц. Этот подход — самый безопасный способ **duplicate pivot table** объектов.

## Шаг 4: Скопируйте определённый диапазон — ядро операции "copy range between workbooks"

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

Метод `copyRange` копирует всё внутри `pivotRange`, включая кэш сводной таблицы, настройки полей и форматирование. После этого вызова целевая рабочая книга содержит **duplicate excel pivot**, который ведёт себя точно так же, как оригинал.

### Что делает код, шаг за шагом

1. **Loads** исходный файл (`source.xlsx`).  
2. **Defines** точную область, содержащую сводную таблицу (`A1:G20`).  
3. **Creates** новую рабочую книгу, чтобы избежать конфликтов кэша.  
4. **Copies** диапазон из исходного в целевой, сохраняя определение сводной таблицы.  
5. **Saves** результат как `dest.xlsx`.

## Шаг 5: Проверьте дублированную сводную таблицу

Откройте `dest.xlsx` в Excel:

- Сводная таблица появляется в ячейке `A1` первого листа.  
- Обновление сводной таблицы показывает тот же источник данных, что и у оригинала.  
- Форматирование (ширина столбцов, числовые форматы) сохранено.

Если нужно скопировать несколько сводных таблиц, повторите **Step 2** с соответствующими адресами диапазонов и вызовите `copyRange` для каждой.

## Обработка распространённых граничных случаев

| Situation | How to address it |
|-----------|-------------------|
| **Pivot uses an external data source** | После копирования вызовите `pivotTable.refresh()`, чтобы восстановить связь, или вручную задайте источник данных с помощью `pivotTable.setDataSource("Sheet1!A1:D100")`. |
| **Multiple worksheets contain related pivots** | Создайте целевой лист для каждого исходного листа, затем скопируйте диапазон в соответствующий лист. |
| **Preserving slicers or timelines** | Слайсеры — отдельные объекты; копируйте их с помощью `destinationWorksheet.getShapes().addCopy(sourceWorksheet.getShapes().get(i))`. |
| **Large workbooks ( > 10 MB )** | Используйте `WorkbookSettings.setMemorySetting(MemorySetting.MEMORY_PREFERENCE)` перед загрузкой, чтобы снизить нагрузку на память. |

Эти варианты сохраняют вашу логику **duplicate excel pivot** надёжной в реальных сценариях.

## Совет: используйте именованные диапазоны для надёжного копирования в будущем

Вместо жёсткого указания "A1:G20" определите именованный диапазон в исходной рабочей книге (например, `PivotArea`). Затем получите его с помощью:

```java
Name pivotName = sourceWorkbook.getWorksheets().getNames().get("PivotArea");
Range pivotRange = pivotName.getRange();
```

Именованные диапазоны автоматически адаптируются, если сводная таблица расширяется, поэтому ваш скрипт **how to copy pivot** остаётся действительным без изменений кода.

## Полный, исполняемый пример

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

Запуск программы выводит *“Pivot table successfully duplicated!”* и создаёт `dest.xlsx` с точной копией оригинальной сводной таблицы. Этот полный фрагмент удовлетворяет требованию **how to copy pivot** без необходимости внешних скриптов.

## Заключение

Теперь вы знаете **how to copy pivot** таблицы между рабочими книгами Excel на Java. Определяя **pivot table range**, используя **copy range between workbooks** и сохраняя результат, вы получаете надёжный рабочий процесс **duplicate pivot table**. Далее вы можете:

- Расширить скрипт для обработки нескольких сводных таблиц или листов.  
- Включить копирование слайсеров для более интерактивного опыта.  
- Автоматизировать процесс в пакетной задаче, консолидирующей десятки отчётов.

Не стесняйтесь экспериментировать с обсуждаемыми вариантами и делиться своими историями успеха в комментариях. Приятного кодинга!

## Что стоит изучить дальше?

Следующие руководства охватывают тесно связанные темы, которые развивают техники, продемонстрированные в этом руководстве. Каждый ресурс включает полные работающие примеры кода с пошаговыми объяснениями, чтобы помочь вам освоить дополнительные возможности API и исследовать альтернативные подходы к реализации в ваших проектах.

- [Копировать сводную таблицу между рабочими книгами – пошаговое руководство Java](/cells/english/java/excel-pivot-tables/copy-pivot-table-between-workbooks-step-by-step-java-guide/)
- [Как дублировать сводные таблицы с помощью Aspose.Cells Java](/cells/english/java/excel-pivot-tables/how-to-duplicate-pivot-tables-using-aspose-cells-java/)
- [Как копировать сводную таблицу между листами в Java](/cells/english/java/excel-pivot-tables/how-to-copy-a-pivot-table-between-worksheets-in-java/)