---
category: general
date: 2026-12-28
description: Как копировать диапазон в Java с помощью Aspose.Cells. Узнайте, как экспортировать
  выбранные ячейки, копировать ячейки Excel и дублировать данные листа между рабочими
  книгами.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to copy range
- export selected cells
- copy excel cells
- copy range between workbooks
- duplicate worksheet data
language: ru
lastmod: 2026-12-28
og_description: Как копировать диапазон в Java с помощью Aspose.Cells. Это руководство
  показывает, как экспортировать выбранные ячейки, копировать ячейки Excel и дублировать
  данные листа в разных рабочих книгах.
og_image_alt: Screenshot of Java code that copies a range of cells between Excel workbooks
og_title: Как скопировать диапазон в Java – полный учебник по Aspose.Cells
schemas:
- author: Aspose
  dateModified: '2026-12-28'
  description: How to copy range in Java with Aspose.Cells. Learn to export selected
    cells, copy excel cells, and duplicate worksheet data between workbooks.
  headline: How to copy range in Java using Aspose.Cells – step‑by‑step guide
  type: TechArticle
- description: How to copy range in Java with Aspose.Cells. Learn to export selected
    cells, copy excel cells, and duplicate worksheet data between workbooks.
  name: How to copy range in Java using Aspose.Cells – step‑by‑step guide
  steps:
  - name: Load the source workbook
    text: '```java import com.aspose.cells.*;'
  - name: Define the range you want to export selected cells
    text: '```java private static Range getSourceRange(Workbook source, String address)
      { // Access the first worksheet (index 0) – adjust if you need a different sheet.
      Worksheet sheet = source.getWorksheets().get(0); // Create a Range object that
      covers the address you specify. return sheet.getCells().create'
  - name: Copy the range to a new workbook
    text: '```java private static Workbook copyRangeToNewWorkbook(Range sourceRange)
      throws Exception { // Create an empty workbook that will receive the copied
      data. Workbook dest = new Workbook(); // Add a new worksheet named "Copy". The
      default sheet can be removed if you prefer. Worksheet destSheet = dest.'
  - name: Save the destination workbook
    text: '```java private static void saveDestination(Workbook dest, String outPath)
      throws Exception { // Saves the workbook in XLSX format. You can change the
      format by using a different extension. dest.save(outPath); } ```'
  - name: Full working example
    text: 'Putting the pieces together yields a concise program that demonstrates
      **copy range between workbooks**:'
  - name: Copying merged cells
    text: Merged cells are part of the range metadata. The `copyRange` call automatically
      reproduces the merge information. If you later need to unmerge them, call `destSheet.getCells().unmerge()`
      on the relevant area.
  - name: Preserving conditional formatting
    text: Conditional formatting rules attached to the source range travel with the
      copy operation. No extra code is required, but be aware that rules referencing
      external ranges may need adjustment after the copy.
  - name: Working with large files
    text: 'When copying ranges from workbooks larger than 100 MB, consider enabling
      **memory‑optimized loading**:'
  - name: Copying between different file formats
    text: Aspose.Cells supports XLS, XLSX, CSV, and ODS. The same code works; just
      change the file extensions in the `save` call. For CSV output, use `dest.save("out.csv",
      SaveFormat.CSV);`.
  type: HowTo
- questions:
  - answer: '`copyRange` works on a single worksheet at a time. To copy across sheets,
      repeat the process for each sheet and adjust the destination address accordingly.'
    question: Can I copy a range that spans multiple worksheets?
  - answer: The `copyRange` method overwrites any existing cells in the target area.
      If you need to preserve existing data, choose a destination address that does
      not intersect with populated cells.
    question: What if the destination workbook already contains data?
  - answer: 'Charts are not copied by `copyRange`. To duplicate charts, you must copy
      the entire worksheet (`sourceWorksheet.copy(destinationWorksheet)`) or recreate
      the chart programmatically. ## Recap You now know **how to copy range** in Java
      with Aspose.Cells, how to **export selected cells**, how to **copy '
    question: Does this approach keep chart objects linked to the copied cells?
  type: FAQPage
tags:
- Aspose.Cells
- Java
- Excel automation
title: Как скопировать диапазон в Java с помощью Aspose.Cells – пошаговое руководство
url: /ru/java/range-management/how-to-copy-range-in-java-using-aspose-cells-step-by-step-gu/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Как копировать диапазон в Java с помощью Aspose.Cells – пошаговое руководство

Если вам нужно **how to copy range** в Java‑приложении, этот учебник предоставляет готовое решение. Вы увидите, как экспортировать выбранные ячейки из одной книги, copy excel cells в другой файл и сохранить формулы и форматирование без изменений.

Пример работает с Aspose.Cells for Java 23.12, последним стабильным выпуском. Дополнительные сторонние библиотеки не требуются, и код работает на любой среде выполнения Java 11+.

## Предварительные требования

* Установлен Java 11 или новее.
* Maven 3.6+ (или другой инструмент сборки) для управления зависимостями.
* IDE, например IntelliJ IDEA или Eclipse – любой редактор, способный компилировать Java‑код, подойдет.

Добавьте зависимость Aspose.Cells в ваш `pom.xml`:

```xml
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-cells</artifactId>
    <version>23.12</version>
    <classifier>jdk17</classifier> <!-- use jdk11 if you run on Java 11 -->
</dependency>
```

> **Совет:** Если вы предпочитаете Gradle, эквивалентная запись выглядит так: `implementation "com.aspose:aspose-cells:23.12"`.

## Как копировать диапазон в Java (основные шаги)

Процесс состоит из трёх логических фаз:

1. Загрузить исходную книгу.
2. Определить и скопировать нужный диапазон.
3. Сохранить целевую книгу.

Каждая фаза инкапсулирована в отдельном методе, чтобы вы могли переиспользовать логику в более крупных проектах.

### Шаг 1: Загрузить исходную книгу

```java
import com.aspose.cells.*;

public class RangeCopyDemo {

    private static Workbook loadSource(String path) throws Exception {
        // Loads the source Excel file from the given file system location.
        return new Workbook(path);
    }
}
```

*Почему это важно*: загрузка книги создаёт представление в памяти всех листов, стилей и формул. Aspose.Cells парсит файл один раз, поэтому последующие операции выполняются быстро.

### Шаг 2: Определить диапазон, который вы хотите экспортировать

```java
private static Range getSourceRange(Workbook source, String address) {
    // Access the first worksheet (index 0) – adjust if you need a different sheet.
    Worksheet sheet = source.getWorksheets().get(0);
    // Create a Range object that covers the address you specify.
    return sheet.getCells().createRange(address);
}
```

Вы можете передать любой адрес в стиле A1, например `"A1:G20"` или `"B2:D5"`. Метод работает для **copy excel cells**, содержащих формулы, объединённые области или сводные таблицы, сохраняя базовые структуры данных.

### Шаг 3: Скопировать диапазон в новую книгу

```java
private static Workbook copyRangeToNewWorkbook(Range sourceRange) throws Exception {
    // Create an empty workbook that will receive the copied data.
    Workbook dest = new Workbook();
    // Add a new worksheet named "Copy". The default sheet can be removed if you prefer.
    Worksheet destSheet = dest.getWorksheets().add("Copy");
    // Perform the actual copy. The destination address "A1" marks the top‑left corner.
    destSheet.getCells().copyRange(sourceRange, "A1");
    return dest;
}
```

Метод `copyRange` копирует **duplicate worksheet data**, включая значения ячеек, формулы, форматирование и комментарии. Если исходный диапазон содержит сводную таблицу, кэш сводных данных также переносится, позволяя целевой книге корректно пересчитываться.

### Шаг 4: Сохранить целевую книгу

```java
private static void saveDestination(Workbook dest, String outPath) throws Exception {
    // Saves the workbook in XLSX format. You can change the format by using a different extension.
    dest.save(outPath);
}
```

### Полный рабочий пример

Собрав все части вместе, получаем лаконичную программу, демонстрирующую **copy range between workbooks**:

```java
import com.aspose.cells.*;

public class RangeCopyDemo {

    public static void main(String[] args) throws Exception {
        // Adjust these paths to match your environment.
        String sourcePath = "YOUR_DIRECTORY/source.xlsx";
        String destinationPath = "YOUR_DIRECTORY/copied.xlsx";

        // 1. Load the source workbook.
        Workbook sourceWorkbook = loadSource(sourcePath);

        // 2. Define the range you want to copy (including any pivot tables).
        Range sourceRange = getSourceRange(sourceWorkbook, "A1:G20");

        // 3. Copy the range into a new workbook.
        Workbook destinationWorkbook = copyRangeToNewWorkbook(sourceRange);

        // 4. Save the result.
        saveDestination(destinationWorkbook, destinationPath);

        System.out.println("Range copied successfully to " + destinationPath);
    }

    private static Workbook loadSource(String path) throws Exception {
        return new Workbook(path);
    }

    private static Range getSourceRange(Workbook source, String address) {
        Worksheet sheet = source.getWorksheets().get(0);
        return sheet.getCells().createRange(address);
    }

    private static Workbook copyRangeToNewWorkbook(Range sourceRange) throws Exception {
        Workbook dest = new Workbook();
        Worksheet destSheet = dest.getWorksheets().add("Copy");
        destSheet.getCells().copyRange(sourceRange, "A1");
        return dest;
    }

    private static void saveDestination(Workbook dest, String outPath) throws Exception {
        dest.save(outPath);
    }
}
```

**Ожидаемый вывод**

Запуск программы выводит:

```
Range copied successfully to YOUR_DIRECTORY/copied.xlsx
```

Файл `copied.xlsx` теперь содержит лист с именем **Copy**, в котором находятся точные данные, форматирование и формулы, присутствовавшие в оригинальном блоке `"A1:G20"` книги `source.xlsx`.

## Обработка распространённых вариантов и граничных случаев

### Копирование объединённых ячеек

Объединённые ячейки являются частью метаданных диапазона. Вызов `copyRange` автоматически воспроизводит информацию об объединении. Если позже понадобится разъединить их, вызовите `destSheet.getCells().unmerge()` для соответствующей области.

### Сохранение условного форматирования

Правила условного форматирования, привязанные к исходному диапазону, переносятся вместе с операцией копирования. Дополнительный код не требуется, но имейте в виду, что правила, ссылающиеся на внешние диапазоны, могут потребовать корректировки после копирования.

### Работа с большими файлами

При копировании диапазонов из книг размером более 100 МБ рекомендуется включить **memory‑optimized loading**:

```java
LoadOptions opts = new LoadOptions(LoadOptions.XLSX);
opts.setMemorySetting(LoadOptions.MemorySetting.MEMORY_PREFERENCE);
Workbook largeWorkbook = new Workbook("bigfile.xlsx", opts);
```

### Копирование между разными форматами файлов

Aspose.Cells поддерживает XLS, XLSX, CSV и ODS. Тот же код работает; просто измените расширения файлов в вызове `save`. Для вывода в CSV используйте `dest.save("out.csv", SaveFormat.CSV);`.

## Часто задаваемые вопросы

**Q: Можно ли скопировать диапазон, охватывающий несколько листов?**  
A: `copyRange` работает с одним листом за раз. Чтобы копировать между листами, повторите процесс для каждого листа и соответственно скорректируйте адрес назначения.

**Q: Что делать, если целевая книга уже содержит данные?**  
A: Метод `copyRange` перезаписывает любые существующие ячейки в целевой области. Если нужно сохранить существующие данные, выберите адрес назначения, который не пересекается с заполненными ячейками.

**Q: Сохраняет ли этот подход объекты диаграмм, связанные с копируемыми ячейками?**  
A: Диаграммы не копируются методом `copyRange`. Чтобы дублировать диаграммы, необходимо копировать весь лист (`sourceWorksheet.copy(destinationWorksheet)`) или воссоздать диаграмму программно.

## Итоги

Теперь вы знаете **how to copy range** в Java с Aspose.Cells, как **export selected cells**, как **copy excel cells** с сохранением формул и форматирования, а также как **duplicate worksheet data** между книгами. Полный, исполняемый пример можно добавить в любой Java‑проект.

## Следующие шаги

* Исследуйте **copy range between workbooks** для целых листов, используя `sourceWorksheet.copy(destinationWorksheet)`.
* Попробуйте экспортировать скопированный диапазон в CSV или PDF с помощью `SaveFormat.CSV` или `SaveFormat.PDF`.
* Интегрируйте эту логику в веб‑сервис, принимающий загруженный Excel‑файл и возвращающий отфильтрованную книгу.

Не стесняйтесь экспериментировать с различными адресами диапазонов, форматами книг и стратегиями обработки ошибок. Если вы столкнётесь со сценарием, не описанным здесь, справочник Aspose.Cells API предоставляет подробные рекомендации по расширенным вариантам копирования. Приятного кодинга!

## Что изучать дальше?

Следующие учебники охватывают тесно связанные темы, построенные на техниках, продемонстрированных в этом руководстве. Каждый ресурс содержит полные рабочие примеры кода с пошаговыми объяснениями, помогающими освоить дополнительные возможности API и исследовать альтернативные подходы к реализации в ваших проектах.

- [Как копировать ячейки между Excel‑книгами в Java](/cells/english/java/workbook-operations/how-to-copy-cells-between-excel-workbooks-in-java/)
- [Создать новый лист и скопировать диапазон Excel с Aspose.Cells](/cells/english/java/range-management/create-new-worksheet-and-copy-excel-range-with-aspose-cells/)
- [Как экспортировать диапазон Excel как изображение в Java с Aspose.Cells](/cells/english/java/images-shapes/how-to-export-excel-range-as-image-in-java-with-aspose-cells/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}