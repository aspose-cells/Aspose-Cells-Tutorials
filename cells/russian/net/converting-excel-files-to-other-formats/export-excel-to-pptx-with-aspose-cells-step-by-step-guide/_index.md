---
category: general
date: 2026-12-28
description: Экспорт Excel в PPTX с помощью Aspose.Cells на C#. Узнайте, как за считанные
  минуты преобразовать лист Excel в PowerPoint с редактируемыми фигурами.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- export excel to pptx
- convert excel worksheet to powerpoint
- how to export excel as powerpoint
- generate pptx from excel
language: ru
lastmod: 2026-12-28
og_description: Экспорт Excel в PPTX с помощью Aspose.Cells на C#. Этот учебник проведёт
  вас через процесс преобразования листа Excel в PowerPoint, сохраняя редактируемые
  фигуры и макет.
og_image_alt: Screenshot of a PowerPoint slide generated from an Excel sheet using
  Aspose.Cells
og_title: Экспорт Excel в PPTX — полный учебник C# для разработчиков
schemas:
- author: Aspose
  dateModified: '2026-12-28'
  description: Export Excel to PPTX using Aspose.Cells in C#. Learn how to convert
    an Excel worksheet to PowerPoint with editable shapes in minutes.
  headline: Export Excel to PPTX with Aspose.Cells – step‑by‑step guide
  type: TechArticle
- description: Export Excel to PPTX using Aspose.Cells in C#. Learn how to convert
    an Excel worksheet to PowerPoint with editable shapes in minutes.
  name: Export Excel to PPTX with Aspose.Cells – step‑by‑step guide
  steps:
  - name: '**Create a new console project**'
    text: '**Create a new console project**'
  - name: '**Add the required NuGet packages**'
    text: '**Add the required NuGet packages**'
  - name: '**Copy `input.xlsx`** into the project root or a dedicated `data` folder.'
    text: '**Copy `input.xlsx`** into the project root or a dedicated `data` folder.'
  - name: '**Check shape editability** – Right‑click a shape in PowerPoint and choose
      **Edit Text**. If the option is available, the export succeeded.'
    text: '**Check shape editability** – Right‑click a shape in PowerPoint and choose
      **Edit Text**. If the option is available, the export succeeded.'
  - name: '**Missing shapes** – Ensure the original Excel shapes are not grouped with
      images; grouped objects may be rendered as a single image.'
    text: '**Missing shapes** – Ensure the original Excel shapes are not grouped with
      images; grouped objects may be rendered as a single image.'
  - name: '**Large ranges** – If the content looks cramped, increase the print area
      or adjust `FitToPages` to `(2,1)` to spread across two slides horizontally.'
    text: '**Large ranges** – If the content looks cramped, increase the print area
      or adjust `FitToPages` to `(2,1)` to spread across two slides horizontally.'
  type: HowTo
tags:
- Aspose.Cells
- C#
- PowerPoint automation
title: Экспорт Excel в PPTX с помощью Aspose.Cells – пошаговое руководство
url: /ru/net/converting-excel-files-to-other-formats/export-excel-to-pptx-with-aspose-cells-step-by-step-guide/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Экспорт Excel в PPTX с Aspose.Cells – пошаговое руководство

Если вам нужно **export Excel to PPTX**, это руководство покажет, как сделать это с помощью Aspose.Cells на C#. Независимо от того, хотите ли вы *convert an Excel worksheet to PowerPoint* для презентации продаж или внедрить живые данные в презентацию, следующие шаги позволят вам создать файл PPTX, сохраняющий редактируемые текстовые поля и фигуры.

Вы узнаете, как настроить параметры экспорта, определить область листа и создать слайд, точно соответствующий исходному диапазону. Руководство также охватывает распространённые подводные камни, такие как сохранение редактируемости фигур и размещение больших диапазонов на одном слайде. К концу вы сможете **generate PPTX from Excel** в любом приложении .NET.

## Требования

* .NET 6.0 (or .NET Framework 4.7.2+) установлен  
* Лицензированная копия **Aspose.Cells** и **Aspose.Slides** (бесплатная оценочная версия подходит для тестирования)  
* IDE, например Visual Studio 2022 или VS Code с расширением C#  
* Файл Excel (`input.xlsx`), содержащий данные и фигуры, которые вы хотите экспортировать  

> **Подсказка:** Держите книгу Excel в той же папке, что и проект, чтобы избежать проблем с разрешением путей во время разработки.

## Экспорт Excel в PPTX – настройка проекта

1. **Создайте новый консольный проект**  

   ```bash
   dotnet new console -n ExcelToPptxDemo
   cd ExcelToPptxDemo
   ```

2. **Добавьте необходимые пакеты NuGet**  

   ```bash
   dotnet add package Aspose.Cells
   dotnet add package Aspose.Slides
   ```

3. **Скопируйте `input.xlsx`** в корень проекта или в отдельную папку `data`.  

   Структура файлов должна выглядеть так:

   ```
   ExcelToPptxDemo/
   ├─ Program.cs
   ├─ input.xlsx
   └─ ExcelToPptxDemo.csproj
   ```

## Шаг 1: Загрузка рабочей книги Excel, содержащей фигуры

Первая строка кода открывает рабочую книгу. Aspose.Cells читает файл без необходимости установки Microsoft Office.

```csharp
using Aspose.Cells;
using Aspose.Slides;   // required for PPTX output

// Load the workbook
Workbook workbook = new Workbook("input.xlsx");
```

*Почему это важно:* Загрузка рабочей книги дает вам доступ к листам, диаграммам и любым объектам рисования (фигурам, текстовым полям), которые вы позже захотите оставить редактируемыми в PowerPoint.

## Шаг 2: Настройка параметров экспорта для сохранения редактируемости фигур

При конвертации Excel в PowerPoint обычно требуется, чтобы фигуры оставались редактируемыми; иначе они становятся статическими изображениями. Класс `ImageOrPrintOptions` позволяет управлять этим поведением.

```csharp
// Configure export options
ImageOrPrintOptions exportOptions = new ImageOrPrintOptions
{
    SaveFormat = SaveFormat.Pptx,          // Target format
    ExportEditableShapes = true            // Preserve TextBox/Shape editability
};
```

*Почему это важно:* Установка `ExportEditableShapes = true` гарантирует, что полученный слайд PPTX будет содержать нативные фигуры PowerPoint, а не сплющенные изображения. Это необходимо для тех, кто планирует дорабатывать слайд после экспорта.

## Шаг 3: Определение области листа для экспорта и размещение её на одном слайде

Можно экспортировать весь лист или конкретный диапазон. Здесь мы задаём область печати (`A1:G20`) и принудительно помещаем содержимое на один слайд.

```csharp
// Choose the first worksheet
Worksheet sheet = workbook.Worksheets[0];

// Define the printable area (adjust as needed)
sheet.PageSetup.PrintArea = "A1:G20";

// Fit the range to a single slide (1 page wide, 1 page tall)
sheet.PageSetup.FitToPages(1, 1);
```

*Почему это важно:* `PrintArea` ограничивает экспорт только нужными ячейками, а `FitToPages(1, 1)` масштабирует содержимое так, чтобы оно не распространялось на дополнительные слайды. Это распространённое требование, когда вы *how to export Excel as PowerPoint* для лаконичной презентации.

## Шаг 4: Экспорт диапазона как слайда PPTX

Теперь мы вызываем метод `ExportToImage` у коллекции `Cells` листа. Хотя название метода подразумевает «image», он учитывает установленный `SaveFormat` и может создавать файл PPTX.

```csharp
// Export the defined range to PPTX
sheet.Cells.ExportToImage(
    startRow: 0,
    startColumn: 0,
    totalRows: sheet.Cells.MaxDataRow + 1,
    totalColumns: sheet.Cells.MaxDataColumn + 1,
    exportOptions,
    "output.pptx");
```

*Почему это важно:* `ExportToImage` считывает матрицу ячеек, рендерит её с использованием настроенных параметров и записывает полностью редактируемый слайд PowerPoint в `output.pptx`. Метод автоматически создаёт слайд для каждой конфигурации разметки страницы, поэтому при `FitToPages(1,1)` вы получаете ровно один слайд.

### Ожидаемый результат

Откройте `output.pptx` в Microsoft PowerPoint:

* Слайд отражает макет `A1:G20` из исходного файла Excel.  
* Все текстовые поля, фигуры и диаграммы отображаются как нативные объекты PowerPoint, готовые к дальнейшему редактированию.  
* Нет потери форматирования — шрифты, цвета и границы сохраняются.

## Шаг 5: Проверка редактируемости и устранение распространённых проблем

1. **Check shape editability** – Щелкните правой кнопкой мыши по фигуре в PowerPoint и выберите **Edit Text**. Если опция доступна, экспорт прошёл успешно.  
2. **Missing shapes** – Убедитесь, что оригинальные фигуры Excel не сгруппированы с изображениями; сгруппированные объекты могут быть отрисованы как одно изображение.  
3. **Large ranges** – Если содержимое выглядит тесным, увеличьте область печати или измените `FitToPages` на `(2,1)`, чтобы распределить его по двум слайдам по горизонтали.  

> **Подсказка:** Когда вы *generate PPTX from Excel* для корпоративного шаблона, установите поля страницы листа так, чтобы они соответствовали настройкам полей слайда. Это уменьшит необходимость ручного перемещения позже.

## Полный рабочий пример

Ниже приведён полный файл `Program.cs`, который вы можете скопировать, вставить и запустить напрямую.



## Что следует изучить дальше?

Следующие руководства охватывают тесно связанные темы, которые развивают техники, продемонстрированные в этом руководстве. Каждый ресурс включает полные рабочие примеры кода с пошаговыми объяснениями, чтобы помочь вам освоить дополнительные возможности API и исследовать альтернативные подходы к реализации в ваших проектах.

- [Копировать сводную таблицу и экспортировать Excel в PPTX с Aspose.Cells](/cells/english/net/converting-excel-files-to-other-formats/copy-pivot-table-and-export-excel-to-pptx-with-aspose-cells/)
- [Экспорт свойств рабочей книги и листа Excel в HTML с помощью Aspose.Cells для .NET](/cells/english/net/workbook-operations/export-excel-properties-to-html-aspose-cells-net/)
- [Как экспортировать Excel в HTML с линиями сетки с помощью Aspose.Cells для .NET](/cells/english/net/workbook-operations/export-excel-to-html-grid-lines-aspose-cells-net/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}