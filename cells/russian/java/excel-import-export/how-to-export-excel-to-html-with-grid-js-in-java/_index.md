---
category: general
date: 2026-12-20
description: Export Excel to HTML using Java and Grid.js for an interactive web page.
  Follow this step‑by‑step guide with complete code and explanations.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- export excel to html
- Grid.js rendering
- collaborative mode
- Aspose.Cells
- interactive HTML table
language: ru
lastmod: 2026-12-20
og_description: Экспортируйте Excel в HTML с помощью Java и Grid.js. Узнайте, как
  создать интерактивную HTML‑таблицу с режимом совместной работы за несколько простых
  шагов.
og_image_alt: Screenshot of an Excel file rendered as an interactive Grid.js HTML
  table
og_title: Экспорт Excel в HTML с помощью Grid.js в Java – полное руководство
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
url: /ru/java/excel-import-export/how-to-export-excel-to-html-with-grid-js-in-java/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Как экспортировать Excel в HTML с помощью Grid.js на Java

Если вам нужно **экспортировать Excel в HTML** для веб‑готового интерактивного представления, это руководство покажет, как сделать это на Java. С помощью библиотеки Aspose.Cells совместно с параметрами рендеринга Grid.js вы можете превратить обычный файл `.xlsx` в полностью функциональную HTML‑страницу, поддерживающую сортировку, пагинацию и совместное редактирование.

Экспорт Excel в HTML — распространённая задача, когда требуется делиться отчётами, дашбордами или таблицами данных без необходимости установки Microsoft Excel у пользователей. Представленное решение работает «из коробки», требует лишь одной зависимости Maven и генерирует HTML‑файл, который можно разместить на любом веб‑сервере.

В этом руководстве вы узнаете:

* Как загрузить книгу Excel с диска.
* Как настроить **рендеринг Grid.js** и включить **режим совместной работы**.
* Как сохранить книгу как **интерактивную HTML‑таблицу**.
* Советы по настройке вывода и работе с большими книгами.

## Предварительные требования

Прежде чем начать, убедитесь, что у вас есть:

* JDK 17 или новее.
* Maven 3.6+ для управления зависимостями.
* Базовое понимание программирования на Java.
* Файл Excel (`Data.xlsx`), который вы хотите конвертировать.

> **Pro tip:** Библиотека Aspose.Cells for Java является коммерческой, но предоставляет бесплатный режим оценки, который добавляет водяной знак в сгенерированный HTML. Для продакшн‑использования получите лицензию, чтобы убрать водяной знак.

## Шаг 1: Добавьте зависимость Aspose.Cells

Добавьте следующий элемент в ваш `pom.xml`. Это подключит API **Aspose.Cells**, включающее класс `GridJsRenderOptions`, используемый для **рендеринга Grid.js**.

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

> **Почему этот шаг важен:** Без библиотеки вы не сможете получить доступ к классу `Workbook` или к параметрам рендеринга, которые позволяют создавать **интерактивную HTML‑таблицу**.

## Шаг 2: Создайте Java‑класс для выполнения конверсии

Ниже приведена полностью готовая к запуску Java‑программа под названием `ExcelToHtmlExporter`. Она демонстрирует трёхшаговый процесс **экспорта Excel в HTML** с использованием Grid.js.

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

### Пояснение к коду

| Раздел | Что делает | Почему важно |
|--------|------------|--------------|
| **Load the workbook** | `new Workbook(inputPath)` читает файл `.xlsx` в память. | Это первый шаг любой **конверсии Excel в HTML**; библиотека разбирает формулы, стили и данные. |
| **Configure Grid.js rendering** | `GridJsRenderOptions` указывает Aspose.Cells генерировать разметку, совместимую с **Grid.js**. Включение `setCollaborativeMode(true)` добавляет скрипты для совместного редактирования в реальном времени. | Без этих параметров вы получите статическую HTML‑таблицу. Режим совместной работы превращает страницу в живую поверхность редактирования, что полезно для дашбордов, используемых командой. |
| **Save as HTML** | `workbook.save(outputPath, renderOptions)` записывает интерактивную страницу. | Этот один вызов заменяет десятки строк ручного генерирования HTML и гарантирует, что вывод точно соответствует оригинальному макету Excel. |

## Шаг 3: Запустите программу и проверьте результат

1. Откройте терминал и перейдите в корень проекта.  
2. Выполните `mvn compile exec:java -Dexec.mainClass="com.example.excelhtml.ExcelToHtmlExporter"`.  
3. После того как в консоли появится сообщение «Export complete…», откройте `gridjs.html` в браузере.

Вы должны увидеть интерактивную таблицу, которая:

* Позволяет сортировать столбцы щелчком по заголовку.  
* Поддерживает пагинацию, если вы включили `setPageSize`.  
* Позволяет нескольким пользователям одновременно редактировать ячейки, когда страница обслуживается веб‑сервером (режим совместной работы).

**Ожидаемый скриншот** (только для иллюстрации):

![Интерактивная таблица Grid.js, сгенерированная из Excel](/images/gridjs-screenshot.png){alt="Интерактивная таблица Grid.js, сгенерированная из Excel"}

*Если скриншот не загружается, просто откройте сгенерированный HTML‑файл, чтобы увидеть живую таблицу.*

## Настройка HTML‑вывода

Хотя настройки по умолчанию уже дают чистую, адаптивную таблицу, вы можете захотеть изменить внешний вид или поведение:

| Настройка | Фрагмент кода | Эффект |
|----------|----------------|--------|
| Сменить тему на тёмную | `renderOptions.setTheme(GridJsRenderOptions.Theme.DARK);` | Применяет тёмную цветовую схему, подходящую для сайтов в ночном режиме. |
| Добавить пользовательский CSS | `renderOptions.setCustomCss(".gridjs-table {font-size:14px;}");` | Позволяет точно настроить шрифты, границы или отступы. |
| Ограничить столбцы | `renderOptions.setColumns(new int[]{0, 2, 4});` | Экспортирует только первый, третий и пятый столбцы, что полезно для защиты конфиденциальных данных. |
| Включить сервер‑сайд пагинацию | `renderOptions.setServerSidePaging(true);` | Делегирует пагинацию бекенду при работе с огромными наборами данных. |

> **Почему эти параметры полезны:** В реальных проектах часто требуется согласовать внешний вид таблицы с существующим UI‑фреймворком (например, Bootstrap) или ограничить доступ к данным по соображениям безопасности. API **рендеринга Grid.js** даёт такой контроль без дополнительного JavaScript.

## Работа с большими книгами и особые случаи

При конвертации книг, содержащих тысячи строк, учитывайте следующее:

1. **Потребление памяти** – Aspose.Cells потоково обрабатывает данные, но включение `setPageSize` уменьшает объём одновременно генерируемого HTML.  
2. **Вычисление формул** – По умолчанию формулы рассчитываются перед экспортом. Если нужен сырой текст формулы, вызовите `workbook.calculateFormula()` **после** загрузки, затем установите `renderOptions.setShowFormulas(true)`.  
3. **Изображения и диаграммы** – Grid.js не рендерит встроенные изображения и диаграммы. Если они нужны, экспортируйте книгу в статический HTML (`HtmlSaveOptions`) как резервный вариант.

## Полный перечень исходного кода

Для быстрого копирования‑вставки приведён весь код программы без комментариев:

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

Сохраните его как `ExcelToHtmlExporter.java`, замените заполнители `YOUR_DIRECTORY` и выполните Maven‑команду, указанную ранее.

## Заключение

Теперь вы знаете, как **экспортировать Excel в HTML** с помощью Java, Aspose.Cells и **рендеринга Grid.js** с включённым **режимом совместной работы**. Процесс сводится к загрузке книги, настройке параметров рендеринга и сохранению результата как интерактивной HTML‑страницы. Далее вы можете исследовать дополнительные настройки — такие как тёмные темы, сервер‑сайд пагинацию или выборочный экспорт столбцов — чтобы полностью соответствовать требованиям вашего проекта.

**Следующие шаги**, которые стоит попробовать:

* Интегрировать сгенерированный HTML в веб‑приложение Spring Boot.  
* Использовать класс `HtmlSaveOptions` для статического экспорта, включающего изображения и диаграммы.  
* Скомбинировать **интерактивную HTML‑таблицу** с бекендом WebSocket для сохранения правок обратно в исходный файл Excel.

Счастливого кодинга и приятного превращения таблиц в веб‑готовый, совместный опыт!

## Что изучать дальше?

Следующие руководства охватывают тесно связанные темы, расширяющие техники, продемонстрированные в этом руководстве. Каждый ресурс содержит полностью рабочие примеры кода с пошаговыми объяснениями, помогающими освоить дополнительные возможности API и исследовать альтернативные подходы в ваших проектах.

- [Export Excel to HTML Preserving Border Styles Using Aspose.Cells for Java](/cells/english/java/workbook-operations/aspose-cells-java-export-excel-html-border-styles/)
- [Export Excel to HTML using IStreamProvider & Aspose.Cells for Java: A Comprehensive Guide](/cells/english/java/workbook-operations/export-excel-html-streamprovider-aspose-cells-java/)
- [How to Export Excel Data to HTML5 Using Aspose.Cells Java](/cells/english/java/import-export/aspose-cells-java-export-excel-html5/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}