---
date: 2026-12-22
description: Узнайте, как сохранить диаграмму Excel как изображение и создать 3D круговые
  диаграммы в Java с Aspose.Cells. Генерируйте 3D столбчатые диаграммы, экспортируйте
  их в PNG/JPEG и сохраняйте книги в формате XLSX.
images:
- /java/advanced-excel-charts/3d-charts/og-image.png
keywords:
- how to save excel chart as image
- export excel chart as image
- 3d pie chart java
- 3d bar chart java
- add 3d chart excel
lastmod: 2026-12-22
linktitle: Создать 3D круговую диаграмму в Java
og_description: Как сохранить диаграмму Excel как изображение с помощью Aspose.Cells
  для Java. Узнайте, как создавать 3D круговые и столбчатые диаграммы, экспортировать
  их в PNG или JPEG и сохранять книгу в формате XLSX.
og_image_alt: Developer guide showing how to export a 3D chart as an image with Aspose.Cells
  for Java
og_title: Как сохранить диаграмму Excel как изображение в Java с Aspose.Cells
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
title: Как сохранить диаграмму Excel как изображение и создать 3D круговые диаграммы
  в Java
url: /ru/java/advanced-excel-charts/3d-charts/
weight: 13
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Как сохранить диаграмму Excel как изображение и создать 3D круговые диаграммы в Java

## Введение в 3D диаграммы

Aspose.Cells for Java — мощный Java API для работы с файлами Excel, который упрощает **create 3d pie chart** проекты, а также классические 3‑D столбчатые визуализации. В этом руководстве вы увидите, как именно **export chart as image**, создать 3‑D столбчатую диаграмму, адаптировать тот же подход для 3‑D круговой диаграммы, настроить внешний вид и, наконец, **add 3d chart excel** файлы в ваши отчёты. Независимо от того, создаёте ли вы финансовую панель, лист продаж или визуализируете научные данные, нижеописанные шаги дадут вам надёжную основу. Подробную ссылку на API смотрите в [Aspose.Cells for Java Documentation](https://reference.aspose.com/cells/java/).

## Быстрые ответы
- **Какую библиотеку мне нужно?** Aspose.Cells for Java (latest version)  
- **Могу ли я создать 3D столбчатую диаграмму?** Да – use `ChartType.BAR_3_D`  
- **Нужна ли мне лицензия?** Действительная лицензия снимает ограничения оценки  
- **Какие версии Excel поддерживаются?** Все основные версии от 2003 до 2023  
- **Можно ли экспортировать диаграмму как изображение?** Да – вызовите `chart.toImage()` после создания диаграммы  

## Что такое 3D диаграммы?
3D диаграммы добавляют глубину к традиционным 2D визуализациям, помогая зрителям более интуитивно воспринимать многомерные взаимосвязи. Они особенно полезны, когда нужно сравнить несколько категорий рядом, сохраняя чёткую визуальную иерархию. Добавив третье измерение, такие диаграммы могут выделять различия в величине, которые в плоских представлениях могут быть менее заметны, делая сложные данные более понятными для бизнес‑стейкхолдеров.

## Почему стоит использовать Aspose.Cells for Java для создания 3D столбчатой диаграммы?
Aspose.Cells for Java предоставляет более 150 встроенных типов диаграмм и поддерживает более 100 функций Excel, предлагая полностью укомплектованный движок, работающий со всеми версиями Excel от 2003 до 2023 без необходимости Microsoft Office. Это значит, что вы можете **generate 3d bar chart** объекты программно с предсказуемыми результатами и минимальными затратами.

## Настройка Aspose.Cells for Java

### Загрузка и установка
Вы можете скачать библиотеку Aspose.Cells for Java с официального сайта. Следуйте инструкциям Maven/Gradle или добавьте JAR напрямую в classpath вашего проекта.

### Инициализация лицензии
Класс `License` используется для применения вашей лицензии Aspose.Cells и разблокировки полной функциональности.  

## Как сохранить диаграмму Excel как изображение?

`Chart.toImage()` рендерит диаграмму в файл изображения.  
Загрузите свою рабочую книгу, создайте диаграмму и затем вызовите метод `toImage` — этот один вызов записывает визуальное представление диаграммы в файл PNG, JPEG или BMP на диск. Экспортированное изображение сохраняет точную 3‑D перспективу, цвета и легенды, как в Excel, делая его готовым к вставке в отчёты, веб‑страницы или электронные письма.

## Создание базовой 3D диаграммы

### Импорт необходимых библиотек
Сначала импортируйте требуемые классы в область видимости:  

### Инициализация рабочей книги

`Workbook` представляет файл Excel в памяти.  
Создайте новую рабочую книгу, которая будет содержать диаграмму:  

### Добавление данных в диаграмму
Заполните лист образцовыми данными, которые будет использовать диаграмма:  

## Как создать 3D столбчатую диаграмму в Java

`ChartType.BAR_3_D` указывает на трёхмерную столбчатую диаграмму.  
Чтобы создать 3D столбчатую диаграмму, добавьте объект диаграммы на лист, установите его тип в `ChartType.BAR_3_D` и привяжите серии данных к ячейкам, содержащим ваши значения. После настройки внешнего вида диаграммы вы можете отрендерить её или экспортировать по необходимости.  

## Сохранение диаграммы в файл
Наконец, запишите рабочую книгу (которая теперь содержит 3‑D диаграмму) на диск. Это также **save workbook xlsx** в стандартном формате Excel:  

## Как создать 3D круговую диаграмму с помощью Aspose.Cells for Java
Если вам нужна круговая визуализация, процесс почти идентичен — меняется только значение перечисления `ChartType`. Замените `ChartType.BAR_3_D` на `ChartType.PIE_3_D` при добавлении диаграммы и укажите тот же диапазон данных. После создания диаграммы вы можете задать описательный заголовок, настроить цвета секторов и экспортировать результат как изображение. Этот подход позволяет переиспользовать тот же код подготовки данных, получая иной визуальный эффект.  

## Как экспортировать диаграмму как изображение в Java

`ImageFormat.getPng()` возвращает формат PNG для экспорта.  
Метод `toImage` объекта `Chart` сохраняет диаграмму в файл изображения. Вы можете экспортировать любую 3D диаграмму в растровое изображение одним вызовом: `chart.toImage("myChart.png", ImageFormat.getPng())`. Этот метод рендерит диаграмму точно так, как она выглядит в Excel, сохраняет 3‑D глубину, цвета и легенды и записывает результат в указанный путь. Используйте PNG для без потерь качества или JPEG для меньшего размера файла при вставке изображения в веб‑отчёты.

## Разные типы 3D диаграмм
Aspose.Cells for Java поддерживает несколько вариантов 3D диаграмм, которые вы можете **add 3d chart excel** файлы с:

- **Столбчатые диаграммы** – идеальны для сравнения категорий.  
- **Круговые диаграммы** – показывают пропорциональные вклады (включая 3D круг).  
- **Линейные диаграммы** – иллюстрируют тенденции во времени.  
- **Областные диаграммы** – подчеркивают величину изменения.

Вы можете переключить перечисление `ChartType` на любой из перечисленных, сохраняя тот же шаблон создания.

## Расширенная настройка диаграмм

### Добавление заголовков и меток
Придайте диаграмме контекст, задав описательный заголовок и подписи осей.

### Настройка цветов и стилей
Используйте метод `chart.getSeries().get(i).getArea().setForegroundColor(Color.getRGB(...))` для соответствия корпоративному брендингу.

### Работа с осями диаграммы
Точно настройте масштабы осей, интервалы и деления для повышения читаемости.

### Добавление легенд
Включите легенды с помощью `chart.getLegend().setVisible(true)`, чтобы зрители могли идентифицировать каждую серию данных.

### Экспорт диаграмм как изображений
Когда нужен статический образ для веб‑отчёта, вызовите `chart.toImage("chart.png", ImageFormat.getPng())`. Это решает задачу **convert chart png** без выхода из рабочей книги.

## Интеграция данных
Aspose.Cells for Java может извлекать данные из баз данных, CSV‑файлов или живых API. Просто заполните ячейки листа полученными данными перед привязкой диапазона к диаграмме. Это сохраняет ваш **add 3d chart excel** процесс динамичным и актуальным.

## Часто задаваемые вопросы

**В: Как добавить несколько наборов данных к 3D диаграмме?**  
О: Используйте `chart.getNSeries().add()` для каждого диапазона серии и убедитесь, что тип диаграммы остаётся 3‑D (например, `ChartType.BAR_3_D` или `ChartType.PIE_3_D`).

**В: Могу ли я экспортировать 3D диаграммы, созданные с помощью Aspose.Cells for Java, в другие форматы?**  
О: Да, вы можете сохранить диаграмму как PNG, JPEG или PDF, вызвав соответствующий перегруженный метод `chart.toImage()` или `workbook.save()` с форматом изображения или PDF, удовлетворяя требование **convert chart png**.

**В: Возможно ли создать интерактивные 3D диаграммы с помощью Aspose.Cells for Java?**  
О: Aspose.Cells ориентирован на статические диаграммы Excel. Для интерактивных веб‑ориентированных 3‑D визуализаций рассмотрите сочетание данных Excel с JavaScript‑библиотеками, такими как Three.js.

**В: Могу ли я автоматизировать процесс обновления данных в моих 3D диаграммах?**  
О: Абсолютно. Программно загрузите новые данные в лист и обновите диапазон диаграммы; при следующем открытии рабочей книги диаграмма отразит обновлённые значения.

**В: Где я могу найти больше ресурсов и документацию по Aspose.Cells for Java?**  
О: Вы можете найти полную документацию и ресурсы по Aspose.Cells for Java на сайте: [Aspose.Cells for Java Documentation](https://reference.aspose.com/cells/java/).

**В: Как контролировать разрешение изображения при экспорте диаграммы?**  
О: Установите свойство `setResolution` объекта `ImageOrPrintOptions` перед вызовом `chart.toImage()`. Более высокие значения DPI дают более чёткие изображения, что полезно для печатных отчётов.

**В: Могу ли я экспортировать диаграмму напрямую в PDF файл?**  
О: Да. Используйте `chart.toImage("chart.pdf", ImageFormat.getPdf())` или сохраните всю рабочую книгу как PDF с помощью `workbook.save("output.pdf", SaveFormat.Pdf)`; диаграмма будет встроена в PDF.

---

**Последнее обновление:** 2026-12-22  
**Тестировано с:** Aspose.Cells for Java 24.12 (latest)  
**Автор:** Aspose

## Связанные руководства

- [Создание круговых диаграмм в Excel с использованием Aspose.Cells for Java: Полное руководство](/cells/java/charts-graphs/master-pie-chart-creation-excel-aspose-cells-java/)
- [aspose cells java – Создание диаграммы Excel с аннотациями](/cells/java/advanced-excel-charts/chart-annotations/)
- [Добавление меток данных к диаграмме Excel с Aspose.Cells Java](/cells/java/advanced-excel-charts/chart-interactivity/)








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