---
category: general
date: 2026-11-28
description: Как экспортировать txt из Excel с помощью Aspose.Cells. Узнайте, как
  установить значимые цифры, сохранить их и сохранить рабочую книгу в формате txt
  за несколько шагов.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to export txt
- set significant digits
- keep significant digits
- export excel to txt
- save workbook as txt
language: ru
lastmod: 2026-11-28
og_description: Как экспортировать txt из Excel с помощью Aspose.Cells. Это руководство
  показывает, как установить количество значимых цифр, сохранить их и эффективно сохранить
  рабочую книгу в формате txt.
og_image_alt: Screenshot of Java code that demonstrates how to export txt from Excel
  while preserving significant digits
og_title: Как экспортировать txt из Excel с помощью Java – полное пошаговое руководство
schemas:
- author: Aspose
  dateModified: '2026-11-28'
  description: How to export txt from Excel with Aspose.Cells. Learn to set significant
    digits, keep significant digits, and save workbook as txt in a few steps.
  headline: How to export txt from Excel using Java and Aspose.Cells
  type: TechArticle
- description: How to export txt from Excel with Aspose.Cells. Learn to set significant
    digits, keep significant digits, and save workbook as txt in a few steps.
  name: How to export txt from Excel using Java and Aspose.Cells
  steps:
  - name: Expected output
    text: 'After execution, open `output/SigDigits.txt`. You should see:'
  - name: Exporting an entire range
    text: If you need to **export excel to txt** for a specific range rather than
      the whole sheet, set the `setRange` property on `TxtSaveOptions`.
  - name: Using a custom delimiter
    text: 'By default Aspose.Cells separates columns with a tab character. To change
      the delimiter (e.g., to a comma), use:'
  - name: Handling empty cells
    text: 'Empty cells are written as empty strings. If you prefer a placeholder such
      as `NULL`, configure:'
  - name: Large workbooks
    text: 'When dealing with worksheets that contain millions of rows, enable streaming
      to reduce memory consumption:'
  type: HowTo
tags:
- Aspose.Cells
- Java
- TXT export
- Excel automation
title: Как экспортировать txt из Excel с помощью Java и Aspose.Cells
url: /ru/java/excel-import-export/how-to-export-txt-from-excel-using-java-and-aspose-cells/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Как экспортировать txt из Excel с помощью Java и Aspose.Cells

Если вам нужно **how to export txt** из книги Excel, это руководство предоставляет полное решение. Вы увидите, как установить значимые цифры, сохранить значимые цифры и, наконец, сохранить книгу как txt, используя всего несколько строк кода на Java.

Экспорт данных в файлы простого текста — распространённая потребность для конвейеров данных, устаревших систем или простых отчётов. Пример ниже использует библиотеку Aspose.Cells for Java, которая предоставляет детальный контроль над процессом конвертации в TXT. К концу этого руководства у вас будет готовая к запуску программа, которая создаёт файл Excel, форматирует числовые значения с определённым количеством значимых цифр и записывает результат в файл TXT.

## Требования

Прежде чем начать, убедитесь, что у вас есть:

* Java Development Kit 17 (или новее) установлен.
* Maven или Gradle для управления зависимостями.
* Действующая лицензия Aspose.Cells for Java (бесплатная пробная версия подходит для оценки).
* Базовое знакомство с синтаксисом Java и структурой проекта Maven.

## Шаг 1: Настройка проекта Maven

Создайте новый проект Maven или добавьте зависимость Aspose.Cells в существующий.

```xml
<!-- pom.xml snippet -->
<dependencies>
    <dependency>
        <groupId>com.aspose</groupId>
        <artifactId>aspose-cells</artifactId>
        <version>24.10</version> <!-- Use the latest stable version -->
    </dependency>
</dependencies>
```

Добавление зависимости скачивает библиотеку и её транзитивные JAR‑файлы, поэтому вы можете использовать API без ручного управления JAR‑файлами.

## Шаг 2: Создание книги и запись небольшого числового значения

Первый блок кода создаёт новый объект `Workbook`, получает доступ к листу по умолчанию и помещает крошечное число в ячейку **A1**. Это значение продемонстрирует, как опция **set significant digits** влияет на вывод.

```java
import com.aspose.cells.*;

public class TxtExportDemo {
    public static void main(String[] args) throws Exception {
        // Create a new workbook and get the first worksheet
        Workbook workbook = new Workbook();
        Worksheet sheet = workbook.getWorksheets().get(0);

        // Put a small numeric value into cell A1
        Cell cell = sheet.getCells().get("A1");
        cell.putValue(0.000123456789);
```

Метод `putValue` сохраняет исходное число двойной точности. На этом этапе книга существует только в памяти.

## Шаг 3: Настройка параметров сохранения TXT для сохранения значимых цифр

Aspose.Cells предоставляет класс `TxtSaveOptions`, который позволяет контролировать, как числа записываются в файл простого текста. Метод `setSignificantDigitsCount` указывает экспортеру **keep significant digits** вместо использования фиксированного десятичного формата.

```java
        // Configure TXT save options
        TxtSaveOptions txtOptions = new TxtSaveOptions();
        // Retain 5 significant digits when exporting
        txtOptions.setSignificantDigitsCount(5); // keep significant digits
```

Установка значения `5` означает, что в выводе будут первые пять значимых цифр исходного значения, независимо от его масштаба. Это ядро требования **export excel to txt**, когда важна точность.

## Шаг 4: Сохранение книги как txt с использованием настроенных параметров

Теперь вызываете метод `save`, передавая желаемый путь к файлу и экземпляр `TxtSaveOptions`. Этот шаг завершает операцию **save workbook as txt**.

```java
        // Save the workbook as a TXT file
        String outputPath = "output/SigDigits.txt";
        workbook.save(outputPath, txtOptions);
    }
}
```

Запуск программы создаёт файл `SigDigits.txt` в папке `output`. Файл содержит одну строку:

```
0.00012346
```

Обратите внимание, что число округлено до пяти значимых цифр (`12346`), что соответствует настройке из **шаг 3**. Если изменить `setSignificantDigitsCount` на `3`, файл будет содержать `0.000123`.

## Полный рабочий пример

Ниже приведён полный Java‑файл, готовый к компиляции и запуску. Дополнительный код не требуется.

```java
import com.aspose.cells.*;

public class TxtExportDemo {
    public static void main(String[] args) throws Exception {
        // Step 1: Create a new workbook and access the first worksheet
        Workbook workbook = new Workbook();
        Worksheet sheet = workbook.getWorksheets().get(0);

        // Step 2: Put a small numeric value into cell A1
        Cell cell = sheet.getCells().get("A1");
        cell.putValue(0.000123456789);

        // Step 3: Configure TXT save options to keep a specific number of significant digits
        TxtSaveOptions txtOptions = new TxtSaveOptions();
        txtOptions.setSignificantDigitsCount(5); // retain 5 significant digits

        // Step 4: Save the workbook as a TXT file using the configured options
        workbook.save("output/SigDigits.txt", txtOptions);
    }
}
```

### Ожидаемый вывод

После выполнения откройте `output/SigDigits.txt`. Вы должны увидеть:

```
0.00012346
```

Файл содержит числовое значение, отформатированное ровно пятью значимыми цифрами, демонстрируя, что функция **set significant digits** работает как задумано.

## Почему использовать значимые цифры вместо фиксированных десятичных знаков?

* **Целостность данных** – Некоторые научные или финансовые наборы данных требуют одинаковой относительной точности при работе с разными порядками величин. Фиксированные десятичные знаки могут либо отрезать важную информацию, либо добавить лишние нули.
* **Совместимость** – Устаревшие системы, потребляющие простые тексты, часто ожидают числа в научной нотации или с определённой точностью. Управление значимыми цифрами позволяет удовлетворить эти ожидания без постобработки.
* **Читаемость** – При представлении данных конечным пользователям меньшее, но значимое количество цифр повышает ясность.

## Распространённые варианты и граничные случаи

### Экспорт всего диапазона

Если вам нужно **export excel to txt** для конкретного диапазона, а не всего листа, задайте свойство `setRange` у `TxtSaveOptions`.

```java
txtOptions.setRange("A1:B10"); // only export cells A1 through B10
```

### Использование пользовательского разделителя

По умолчанию Aspose.Cells разделяет столбцы символом табуляции. Чтобы изменить разделитель (например, на запятую), используйте:

```java
txtOptions.setSeparator(',');
```

### Обработка пустых ячеек

Пустые ячейки записываются как пустые строки. Если вы предпочитаете заполнитель, например `NULL`, настройте:

```java
txtOptions.setEmptyCellString("NULL");
```

### Большие книги

При работе с листами, содержащими миллионы строк, включите потоковую передачу, чтобы снизить потребление памяти:

```java
txtOptions.setEnableMemoryOptimization(true);
```

## Профессиональные советы

* **Повторно используйте один объект `TxtSaveOptions`** для нескольких сохранений, если правила форматирования остаются постоянными. Это избавит от повторного создания объектов.
* **Проверяйте вывод**, читая сгенерированный TXT‑файл обратно через `BufferedReader` и проверяя количество цифр. Автоматические тесты помогают гарантировать, что настройка **keep significant digits** никогда не регрессирует.
* **Размещение лицензии** – Поместите файл лицензии Aspose.Cells (`Aspose.Total.lic`) в корень classpath. Вызовите `License license = new License(); license.setLicense("Aspose.Total.lic");` перед созданием книги, чтобы избежать водяных знаков оценки.

## Заключение

Теперь вы знаете, **how to export txt** из книги Excel с помощью Java и Aspose.Cells, как **set significant digits**, как **keep significant digits** в экспортированном файле и как **save workbook as txt** с полным контролем над форматом вывода. Этот подход работает как для примеров с одной ячейкой, так и для больших наборов данных, предоставляя гибкость адаптации процесса экспорта к различным downstream‑системам.

Далее изучайте связанные темы, такие как **export excel to csv**, **convert Excel to JSON with Aspose.Cells** или **apply custom number formats before export**. Каждая из них опирается на тот же API и может ещё больше упростить ваши рабочие процессы обмена данными.

Не стесняйтесь экспериментировать с разными количествами цифр, разделителями и диапазонами, чтобы точно соответствовать требованиям вашего проекта. Приятного кодинга!

## Что вам стоит изучить дальше?

Следующие руководства охватывают тесно связанные темы, построенные на техниках, продемонстрированных в этом руководстве. Каждый ресурс включает полностью работающие примеры кода с пошаговыми объяснениями, помогающими освоить дополнительные возможности API и исследовать альтернативные подходы в ваших проектах.

- [Save Excel as txt – Complete C# Guide to Export Numbers with Significant Digits](/cells/english/net/converting-excel-files-to-other-formats/save-excel-as-txt-complete-c-guide-to-export-numbers-with-si/)
- [How to export Excel to TXT with limited significant digits using Java](/cells/english/java/excel-import-export/how-to-export-excel-to-txt-with-limited-significant-digits-u/)
- [Set Custom Cell Separator – Export Excel Table to TXT](/cells/english/java/excel-import-export/set-custom-cell-separator-export-excel-table-to-txt/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}