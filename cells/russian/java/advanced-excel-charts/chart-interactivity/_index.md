---
date: 2026-12-28
description: Узнайте, как добавить tooltips, data labels и изменить тип диаграммы
  в Excel charts с помощью Aspose.Cells for Java – пошаговое руководство с интерактивными
  примерами.
images:
- /java/advanced-excel-charts/chart-interactivity/og-image.png
keywords:
- how to add tooltips
- how to change chart
- add data labels excel
- how to add labels
- export chart to html
lastmod: 2026-12-28
linktitle: Изменить тип диаграммы Excel
og_description: Узнайте, как добавить tooltips, data labels и изменить тип диаграммы
  в Excel charts с помощью Aspose.Cells for Java – подробное пошаговое руководство,
  показывающее, как создавать интерактивные, готовые к экспорту диаграммы для веб‑дашбордов.
og_image_alt: 'Developer guide: Adding tooltips and data labels to Excel charts with
  Aspose.Cells for Java'
og_title: Как добавить tooltips и data labels к диаграммам Excel в Java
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
title: Как добавить tooltips и data labels к диаграммам Excel в Java
url: /ru/java/advanced-excel-charts/chart-interactivity/
weight: 19
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Добавить подписи данных к диаграмме Excel и изменить тип диаграммы – Aspose.Cells Java

Интерактивные диаграммы придают вашим отчетам Excel новый уровень аналитики, а **how to add tooltips** делает информацию мгновенно читаемой. В этом руководстве вы узнаете, как **add data labels to Excel chart**, **change the chart type**, и создать интерактивные Java‑решения с Aspose.Cells. Мы также покажем, как добавить подсказки и простую гиперссылку drill‑down, чтобы ваша аудитория могла глубже исследовать данные.

## Быстрые ответы
- **Какая библиотека используется?** Aspose.Cells for Java  
- **Могу ли я изменить тип диаграммы?** Yes – just modify the `ChartType` enum when you create the chart.  
- **Как добавить подсказки к диаграмме?** Use the data‑label API (`setHasDataLabels(true)`) and enable value display.  
- **Поддерживается ли drill‑down?** You can attach hyperlinks to data points for basic drill‑down behavior.  
- **Требования?** Java IDE, Aspose.Cells JAR, and an Excel file with sample data.

## Что такое how to add tooltips?
**How to add tooltips** — это процесс включения текста подсказки при наведении, который отображает значение точки данных или пользовательскую информацию на диаграмме Excel. В Aspose.Cells это достигается через настройки подписи данных диаграммы. Подсказки помогают пользователям быстро понять данные без захламления диаграммы, их можно настроить по шрифту, цвету и формату.

## Почему использовать интерактивные диаграммы с Aspose.Cells?
Aspose.Cells поддерживает **более 50 форматов ввода и вывода** — включая XLSX, CSV, PDF и HTML — и может обрабатывать книги с **более 1 000 листами** без загрузки всего файла в память, обеспечивая быструю серверную генерацию диаграмм для корпоративных отчетов. Интерактивные диаграммы также позволяют встраивать гиперссылки, динамически обновлять данные и экспортировать в веб‑дружественные форматы, что делает их идеальными для панелей мониторинга и порталов отчетности.

## Требования

Before we get started, make sure you have the following:

- Среда разработки Java (рекомендовано JDK 8+)
- Библиотека Aspose.Cells for Java (скачать со страницы [Aspose.Cells for Java download page](https://releases.aspose.com/cells/java/))
- Пример рабочей книги (`data.xlsx`), содержащей данные, которые вы хотите визуализировать

## Шаг 1: настройка вашего Java‑проекта

1. Создайте новый Java‑проект в вашей любимой IDE (IntelliJ IDEA, Eclipse и т.д.).
2. Добавьте Aspose.Cells JAR в путь сборки вашего проекта или в зависимости Maven/Gradle.

## Шаг 2: загрузка данных

Чтобы работать с диаграммами, вам сначала нужна рабочая книга, загруженная в память.

Класс `Workbook` представляет файл Excel, а `Worksheet` представляет отдельный лист в этом файле.

```java
// Load the Excel file
Workbook workbook = new Workbook("data.xlsx");
Worksheet worksheet = workbook.getWorksheets().get(0);
```

## Как изменить тип диаграммы в Aspose.Cells?

Создайте новую диаграмму с нужным перечислением `ChartType`; Aspose.Cells не изменяет тип существующей диаграммы на месте, поэтому необходимо добавить новую диаграмму нужного типа и при желании удалить старую. Такой подход гарантирует правильную перестройку всех рядов и осей для нового визуального представления.

## Шаг 3: создание диаграммы (и изменение её типа)

Вы можете выбрать любой тип диаграммы, подходящий для вашего анализа. Ниже мы создаём **column chart**, но вы легко можете переключиться на линейную, круговую или столбчатую диаграмму, изменив перечисление `ChartType`.

Объект `Chart` предоставляет методы для настройки визуального представления данных в листе.

```java
// Create a column chart
int chartIndex = worksheet.getCharts().add(ChartType.COLUMN, 5, 0, 15, 5);
Chart chart = worksheet.getCharts().get(chartIndex);
```

> **Совет:** Чтобы **change Excel chart type**, замените `ChartType.COLUMN` на `ChartType.LINE`, `ChartType.PIE`, и т.д.

## Как добавить подсказки к диаграмме Excel?

Загрузите вашу диаграмму, включите подписи данных и установите флаг `showValue`. Подсказка будет отображать значение соответствующей ячейки каждый раз, когда пользователь наводит курсор на точку данных в отображаемом файле Excel или в представлении HTML. Вы также можете настроить шрифт, цвет и фон подсказки, чтобы они соответствовали стилю вашего отчёта.

Класс `DataLabel` управляет внешним видом и содержимым подписей данных, которые также служат подсказками.

```java
// Enable tooltips for data points
chart.getNSeries().get(0).getPoints().setHasDataLabels(true);
chart.getNSeries().get(0).getPoints().getDataLabels().setShowValue(true);
```

## Шаг 4: добавление интерактивности

### 4.1. Добавление подсказок (add tooltips to chart)

Подсказки появляются, когда пользователь наводит курсор на точку данных. Следующий код включает подписи данных и отображает значение в виде подсказки.

```java
// Enable data labels for data points
chart.getNSeries().get(0).getPoints().setHasDataLabels(true);
chart.getNSeries().get(0).getPoints().getDataLabels().setShowLabelAsDataCallout(true);
```

### 4.2. Добавление подписей данных – **add data labels to excel chart**

Подписи данных предоставляют постоянный визуальный индикатор непосредственно на диаграмме. Вы можете отображать их в виде выноски для лучшей читаемости.

Класс `DataLabel` управляет внешним видом подписей на каждом ряду. Вызвав `setHasDataLabels(true)` и настроив свойства, такие как `setShowValue(true)`, вы встраиваете числовое значение непосредственно в диаграмму, делая его мгновенно видимым без какого‑либо взаимодействия. Дополнительные параметры позволяют отображать имена рядов, проценты или пользовательский текст для более богатого контекста.

> **Why add data labels?** Включение подписей данных непосредственно на диаграмму устраняет необходимость наведения курсора или угадывания значений, улучшая ясность отчёта.

### 4.3. Реализация drill‑down (гиперссылка на точку данных)

Простой способ добавить возможность drill‑down — прикрепить гиперссылку к конкретной точке. При щелчке по точке открывается веб‑страница с подробной информацией.

Класс `Hyperlink` прикрепляет кликабельную ссылку к элементу диаграммы, позволяя выполнять навигацию drill‑down.

```java
// Add a hyperlink to a data point
String url = "https://example.com/data-details";
chart.getNSeries().get(0).getPoints().get(0).getHyperlinks().add(url);
```

## Как добавить подписи данных к диаграмме Excel?

Класс `DataLabel` управляет внешним видом подписей на каждом ряду. Вызвав `setHasDataLabels(true)` и настроив свойства, такие как `setShowValue(true)`, вы встраиваете числовое значение непосредственно в диаграмму, делая его мгновенно видимым без какого‑либо взаимодействия. Дополнительные параметры позволяют отображать имена рядов, проценты или пользовательский текст для более богатого контекста.

## Шаг 5: сохранение рабочей книги

После настройки диаграммы сохраните рабочую книгу, чтобы интерактивные функции были записаны в выходной файл.

Вызов `workbook.save` записывает изменённую рабочую книгу в файл выбранного формата.

```java
// Save the workbook
workbook.save("interactive_chart_output.xlsx");
```

## Распространённые проблемы и решения

| Проблема | Решение |
|----------|----------|
| **Подсказки не отображаются** | Убедитесь, что `setHasDataLabels(true)` вызывается до настройки `setShowValue(true)`. |
| **Гиперссылка не кликабельна** | Проверьте, поддерживает ли формат вывода гиперссылки (например, XLSX, а не CSV). |
| **Тип диаграммы не меняется** | Дважды проверьте, что вы изменили правильное перечисление `ChartType` при добавлении диаграммы. |

## Часто задаваемые вопросы

**Q: Как я могу изменить тип диаграммы после её создания?**  
A: Вам нужно создать новую диаграмму с нужным `ChartType`. Aspose.Cells не предоставляет преобразование типа на месте, поэтому удалите старую диаграмму и добавьте новую.

**Q: Могу ли я настроить внешний вид подсказок?**  
A: Да. Используйте свойства `DataLabel`, такие как `setFontSize`, `setFontColor` и `setBackgroundColor`, чтобы оформить текст подсказки.

**Q: Как обрабатывать взаимодействия пользователя в веб‑приложении?**  
A: Экспортируйте рабочую книгу в файл HTML или XLSX и используйте JavaScript на клиенте для захвата событий клика по элементам диаграммы.

**Q: Где я могу найти больше примеров и документацию?**  
A: Посетите [Aspose.Cells Java API Reference](https://reference.aspose.com/cells/java/) для полного списка классов и методов, связанных с диаграммами.

## Заключение

Теперь вы знаете, как **add data labels to Excel chart**, **change Excel chart type**, **create interactive chart Java** решения, а также обогатить их подсказками, подписями данных и гиперссылками drill‑down с помощью Aspose.Cells for Java. Эти улучшения делают ваши отчёты Excel гораздо более привлекательными и информативными для конечных пользователей.

---

**Последнее обновление:** 2026-12-28  
**Тестировано с:** Aspose.Cells for Java 24.12  
**Автор:** Aspose

## Связанные руководства

- [Как изменить диаграммы Excel и подписи данных с помощью Aspose.Cells for Java](/cells/java/charts-graphs/aspose-cells-java-modify-excel-charts-data-labels/)
- [Извлечение подписей осей диаграммы Excel с помощью Aspose.Cells Java: Полное руководство](/cells/java/charts-graphs/aspose-cells-java-excel-chart-axis-labels/)
- [Создание пузырьковых диаграмм в Excel с помощью Aspose.Cells for Java: Пошаговое руководство](/cells/java/charts-graphs/aspose-cells-java-create-bubble-charts/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}

{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}