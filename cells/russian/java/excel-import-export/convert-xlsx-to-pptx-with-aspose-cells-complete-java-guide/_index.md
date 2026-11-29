---
category: general
date: 2026-11-28
description: Преобразуйте xlsx в pptx с помощью Aspose.Cells на Java. Узнайте, как
  сохранить Excel как PowerPoint, экспортировать диаграмму в PowerPoint и оставить
  диаграммы редактируемыми.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- convert xlsx to pptx
- save excel as powerpoint
- export chart to powerpoint
- how to export excel to pptx
- save workbook as pptx
language: ru
lastmod: 2026-11-28
og_description: Конвертировать xlsx в pptx с помощью Aspose.Cells. Это руководство
  показывает, как сохранить Excel в PowerPoint, экспортировать диаграмму в PowerPoint
  и сохранить её редактируемой.
og_image_alt: Diagram illustrating the convert xlsx to pptx workflow in a Java IDE
og_title: Конвертировать xlsx в pptx с помощью Aspose.Cells – пошаговое руководство
  по Java
schemas:
- author: Aspose
  dateModified: '2026-11-28'
  description: Convert xlsx to pptx using Aspose.Cells in Java. Learn how to save
    Excel as PowerPoint, export chart to PowerPoint, and keep charts editable.
  headline: Convert xlsx to pptx with Aspose.Cells – complete Java guide
  type: TechArticle
- description: Convert xlsx to pptx using Aspose.Cells in Java. Learn how to save
    Excel as PowerPoint, export chart to PowerPoint, and keep charts editable.
  name: Convert xlsx to pptx with Aspose.Cells – complete Java guide
  steps:
  - name: Maven
    text: '```xml <dependency> <groupId>com.aspose</groupId> <artifactId>aspose-cells</artifactId>
      <version>24.9</version> <!-- Use the latest stable version --> </dependency>
      ```'
  - name: Gradle
    text: '```groovy implementation ''com.aspose:aspose-cells:24.9'' ```'
  - name: Can I convert a workbook with multiple worksheets?
    text: Yes. Each worksheet becomes a separate slide. If a sheet has no chart, Aspose.Cells
      adds a blank slide, which you can later delete manually or programmatically.
  - name: What about password‑protected workbooks?
    text: 'Load the workbook with a password:'
  - name: Do I need a license for large files?
    text: The evaluation version works for files up to 5 MB. For production workloads,
      obtain a commercial license to remove size limits and watermarks.
  - name: How to keep original column widths in PowerPoint?
    text: Use `PptxSaveOptions.setPreserveColumnWidths(true)`. This ensures that any
      data tables embedded in the slide keep the same visual layout as in Excel.
  type: HowTo
tags:
- Aspose.Cells
- Java
- Excel‑to‑PowerPoint
- chart export
title: Конвертировать xlsx в pptx с помощью Aspose.Cells – полное руководство по Java
url: /ru/java/excel-import-export/convert-xlsx-to-pptx-with-aspose-cells-complete-java-guide/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Конвертация xlsx в pptx с помощью Aspose.Cells – полное руководство на Java

Если вам нужно **convert xlsx to pptx** с сохранением редактируемых диаграмм, это руководство покажет вам точно как. С помощью Aspose.Cells for Java вы можете **save Excel as PowerPoint** одной строкой кода, делая диаграмму и любые встроенные OLE‑объекты полностью редактируемыми в PowerPoint.

Мы пройдем весь процесс — от добавления библиотеки в ваш проект, загрузки рабочей книги и до экспорта её в файл PPTX. К концу вы сможете **export chart to PowerPoint** и сохранить исходную интерактивность.

## Что понадобится

- Java 17 или новее (код также работает с Java 8+)  
- Maven или Gradle для управления зависимостями (необязательно, но рекомендуется)  
- Файл Excel (`.xlsx`), содержащий как минимум одну диаграмму или OLE‑объект  
- Лицензия Aspose.Cells for Java (бесплатная оценочная версия подходит для тестирования)  

> **Pro tip:** Если вы планируете запускать это на CI‑сервере, храните файл лицензии в безопасном месте и загружайте его программно, чтобы избежать водяных знаков оценки.

## Шаг 1: Добавьте Aspose.Cells в ваш проект

### Maven

```xml
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-cells</artifactId>
    <version>24.9</version> <!-- Use the latest stable version -->
</dependency>
```

### Gradle

```groovy
implementation 'com.aspose:aspose-cells:24.9'
```

Добавление зависимости делает доступными классы `Workbook` и `SaveFormat`, которые необходимы для операции **convert xlsx to pptx**.

## Шаг 2: Загрузите рабочую книгу Excel, содержащую диаграмму

```java
import com.aspose.cells.*;

public class EditableChartToPptx {
    public static void main(String[] args) throws Exception {
        // Load the .xlsx file that holds the chart and any embedded OLE objects
        Workbook workbook = new Workbook("YOUR_DIRECTORY/ChartWithOle.xlsx");
```

*Почему это важно:*  
Объект `Workbook` представляет весь файл Excel в памяти. Когда файл содержит диаграмму, Aspose.Cells рассматривает её как нативный объект рисования, который позже может быть сопоставлен с фигурой слайда PowerPoint.

## Шаг 3: (Опционально) Настройте параметры сохранения

Для большинства сценариев специальные параметры не нужны — Aspose.Cells автоматически сохраняет диаграмму редактируемой. Если вы хотите контролировать качество изображения или размер слайда, можете использовать `PptxSaveOptions`:

```java
        // Optional: fine‑tune the PPTX output
        PptxSaveOptions options = new PptxSaveOptions();
        options.setSlideSize(PptxSaveOptions.SlideSize.A4); // example: set slide size to A4
        // No need to set anything else for editability
```

Отсутствие параметров работает отлично для простой конверсии **save workbook as pptx**.

## Шаг 4: Сохраните рабочую книгу как файл PPTX

```java
        // Save the workbook as PowerPoint; charts and OLE objects stay editable
        workbook.save("YOUR_DIRECTORY/ChartEditable.pptx", SaveFormat.PPTX);
    }
}
```

*Объяснение:*  
`SaveFormat.PPTX` указывает Aspose.Cells генерировать презентацию PowerPoint. Внутри библиотека преобразует каждый лист Excel в слайд и сопоставляет диаграммы с объектами диаграмм PowerPoint, сохраняя их редактируемость. Это суть **how to export excel to pptx**.

## Шаг 5: Проверьте результат

1. Откройте `ChartEditable.pptx` в Microsoft PowerPoint.  
2. Щелкните по диаграмме — вы должны увидеть нативный интерфейс редактирования диаграммы PowerPoint (серии данных, оси и т.д.).  
3. Если в рабочей книге был встроенный OLE‑объект (например, другой файл Excel), дважды щелкните его; PowerPoint запустит встроенный редактор.

Если диаграмма отображается как статическое изображение, дважды проверьте, что вы используете последнюю версию Aspose.Cells и что исходный файл Excel действительно содержит объект диаграммы, а не картинку.

## Часто задаваемые вопросы и особые случаи

### Могу ли я конвертировать рабочую книгу с несколькими листами?
Да. Каждый лист становится отдельным слайдом. Если лист не содержит диаграмму, Aspose.Cells добавляет пустой слайд, который вы можете позже удалить вручную или программно.

### Что насчёт защищённых паролем рабочих книг?
```java
LoadOptions loadOptions = new LoadOptions(LoadFormat.XLSX);
loadOptions.setPassword("mySecret");
Workbook protectedWb = new Workbook("Protected.xlsx", loadOptions);
```

Затем сохраните как PPTX, как показано выше. Пароль **не** влияет на редактируемость диаграмм в полученном файле PowerPoint.

### Нужна ли лицензия для больших файлов?
Оценочная версия работает с файлами до 5 МБ. Для производственных нагрузок получите коммерческую лицензию, чтобы убрать ограничения по размеру и водяные знаки.

### Как сохранить оригинальные ширины столбцов в PowerPoint?
Используйте `PptxSaveOptions.setPreserveColumnWidths(true)`. Это гарантирует, что любые таблицы данных, встроенные в слайд, сохранят тот же визуальный макет, что и в Excel.

## Полный рабочий пример

```java
import com.aspose.cells.*;

public class EditableChartToPptx {
    public static void main(String[] args) throws Exception {
        // 1️⃣ Load the workbook that contains the chart and any OLE objects
        Workbook workbook = new Workbook("YOUR_DIRECTORY/ChartWithOle.xlsx");

        // 2️⃣ (Optional) Set PPTX-specific options – not required for editability
        PptxSaveOptions options = new PptxSaveOptions();
        options.setPreserveColumnWidths(true); // keep table layout if needed

        // 3️⃣ Save the workbook as a PowerPoint presentation
        workbook.save("YOUR_DIRECTORY/ChartEditable.pptx", SaveFormat.PPTX);
        // The resulting PPTX keeps the chart fully editable
    }
}
```

**Ожидаемый результат:** Файл с именем `ChartEditable.pptx` появляется в `YOUR_DIRECTORY`. При открытии его в PowerPoint каждый лист отображается как слайд, а любая диаграмма отображается как редактируемый объект диаграммы PowerPoint.

## Заключение

Теперь вы знаете, как **convert xlsx to pptx** с помощью Aspose.Cells for Java, сохраняя диаграммы и OLE‑объекты полностью редактируемыми. Этот подход — самый надёжный способ **save Excel as PowerPoint**, и он также отвечает на распространённый вопрос **how to export excel to pptx**.  

Далее изучайте связанные темы, такие как **export chart to PowerPoint** с пользовательскими темами, или автоматизируйте массовую конверсию нескольких рабочих книг, используя тот же шаблон. Экспериментируйте с `PptxSaveOptions` для тонкой настройки размера слайда, качества изображения и макета, и у вас будет готовый к производству конвейер преобразования Excel в PowerPoint.

## Что стоит изучить дальше?

Следующие руководства охватывают тесно связанные темы, построенные на техниках, продемонстрированных в этом руководстве. Каждый ресурс включает полные рабочие примеры кода с пошаговыми объяснениями, чтобы помочь вам освоить дополнительные возможности API и исследовать альтернативные подходы к реализации в ваших проектах.

- [How to Save PPTX from Excel – Complete Guide to Export Excel Sheet PowerPoint](/cells/english/java/integration-interoperability/how-to-save-pptx-from-excel-complete-guide-to-export-excel-s/)
- [How to convert Excel to PowerPoint with Aspose.Cells for Java](/cells/english/java/integration-interoperability/how-to-convert-excel-to-powerpoint-with-aspose-cells-for-jav/)
- [How to export Excel sheet to PowerPoint with Aspose.Cells in Java](/cells/english/java/excel-import-export/how-to-export-excel-sheet-to-powerpoint-with-aspose-cells-in/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}