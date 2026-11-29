---
category: general
date: 2026-11-28
description: Изучите, как удалить автофильтр из таблицы, скопировать диапазон в книгу,
  экспортировать диаграммы в PowerPoint и сохранить книгу как pptx, с полными примерами
  кода.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- remove autofilter from table
- copy range to workbook
- export charts to powerpoint
- save workbook as pptx
language: ru
lastmod: 2026-11-28
og_description: Удалить автофильтр из таблицы, скопировать диапазон в книгу, экспортировать
  диаграммы в PowerPoint и сохранить книгу как pptx с чистым, исполняемым кодом C#.
og_image_alt: Code editor showing removal of autofilter from table in a C# Aspose.Cells
  project
og_title: Удалить автофильтр из таблицы и экспорта основной книги в C#
schemas:
- author: Aspose
  dateModified: '2026-11-28'
  description: Learn how to remove autofilter from table, copy range to workbook,
    export charts to Powerpoint, and save workbook as pptx with full code examples.
  headline: How to remove autofilter from table and handle advanced workbook tasks
    in C#
  type: TechArticle
tags:
- Aspose.Cells
- C#
- Excel automation
title: Как удалить автофильтр из таблицы и выполнять расширенные задачи с рабочей
  книгой в C#
url: /ru/net/advanced-features/how-to-remove-autofilter-from-table-and-handle-advanced-work/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Как удалить автофильтр из таблицы и выполнять продвинутые задачи с книгой в C#

Если вам нужно **удалить автофильтр из таблицы** в файле Excel, это руководство показывает точные шаги с использованием Aspose.Cells for .NET. Вы также увидите, как **скопировать диапазон в книгу**, **экспортировать диаграммы в PowerPoint** и **сохранить книгу как pptx**, при этом оставив фигуры редактируемыми. Полный, исполняемый код включён, так что вы можете вставить его в свой проект и сразу увидеть результаты.

Программная работа с Excel часто включает несколько связанных действий — сводные таблицы, диаграммы и обработку SmartMarker. В этом руководстве рассматриваются четыре типичных сценария, объясняется, почему каждый шаг важен, и выделяются граничные случаи, с которыми вы можете столкнуться в реальных автоматизационных конвейерах.

## Необходимые условия

- .NET 6.0 или новее (код также работает с .NET Framework 4.7+)
- Aspose.Cells for .NET (версия 25.11 или новее для использования `ExportEditableTextBoxes`)
- Базовое знакомство с C# и Visual Studio или вашей предпочтительной IDE
- Примерные книги размещены в папке, которой вы управляете (замените `YOUR_DIRECTORY` на ваш реальный путь)

---

## Как удалить автофильтр из таблицы

Первая задача — очистить AutoFilter, который пользователь мог применить к таблице Excel. Его удаление гарантирует, что последующие процессы (например, экспорт данных или SmartMarker) работают с полным набором данных.

```csharp
using Aspose.Cells;

// Load the workbook that contains the table
Workbook wb = new Workbook("YOUR_DIRECTORY/ChartAndShapes.xlsx");

// Access the first worksheet and its first table
Worksheet ws = wb.Worksheets[0];
Table table = ws.Tables[0];

// Clear the AutoFilter by setting the property to null
table.AutoFilter = null;

// Save the workbook (optional, to verify the change)
wb.Save("YOUR_DIRECTORY/NoAutoFilter.xlsx");
```

**Почему это работает:**  
`Table.AutoFilter` хранит определение фильтра. Установка его в `null` полностью удаляет фильтр, а не только видимые строки. Структура таблицы остаётся неизменной, поэтому все формулы и ссылки продолжают работать.

**Распространённая ошибка:**  
Если вызвать `table.AutoFilter.Clear()` вместо установки свойства в `null`, пользовательский интерфейс фильтра исчезнет, но базовый объект фильтра останется, что может продолжать влиять на последующие операции. Всегда присваивайте `null`, чтобы полностью очистить его.

---

## Как скопировать диапазон в книгу, сохранив сводную таблицу

Копирование диапазона, содержащего сводную таблицу, может быть сложным, поскольку кэш сводной таблицы должен оставаться связанным с исходными данными. Aspose.Cells решает это одним вызовом `CopyRange`, который сохраняет целостность сводной таблицы.

```csharp
using Aspose.Cells;

// Load the source workbook that holds the pivot table
Workbook srcWb = new Workbook("YOUR_DIRECTORY/Source.xlsx");

// Define the range that includes the pivot table (e.g., A1:G20)
Worksheet srcSheet = srcWb.Worksheets[0];
Range srcRange = srcSheet.Cells.CreateRange("A1:G20");

// Create a fresh workbook for the destination
Workbook dstWb = new Workbook();
Worksheet dstSheet = dstWb.Worksheets[0];

// Copy the range; the last parameter 'true' copies all objects, including the pivot
dstSheet.Cells.CopyRange(srcRange, 0, 0, true);

// Save the destination workbook
dstWb.Save("YOUR_DIRECTORY/CopyWithPivot.xlsx");
```

**Почему важен флаг `true`:**  
Когда `CopyRange` получает `true` для `copyStyle`, он также копирует встроенные объекты, такие как сводные таблицы, диаграммы и изображения. Если опустить его, будет создана статическая копия без функциональности сводной таблицы.

**Граничный случай:**  
Если исходная книга использует внешние соединения данных для сводной таблицы, убедитесь, что у назначения есть доступ к тому же источнику данных; иначе сводная таблица покажет ошибки `#REF!`.

---

## Как экспортировать диаграммы в PowerPoint и сохранить фигуры редактируемыми

Экспорт листа, содержащего диаграммы, текстовые поля или другие фигуры, в PowerPoint можно выполнить одним вызовом. Установка `ExportEditableTextBoxes` делает полученный PPTX редактируемым, что необходимо для последующих правок дизайна.

```csharp
using Aspose.Cells;
using Aspose.Cells.Rendering;

// Load the workbook with charts and shapes
Workbook wb = new Workbook("YOUR_DIRECTORY/ChartAndShapes.xlsx");

// Configure export options to keep text boxes editable (available from v25.11)
PresentationExportOptions pptOptions = new PresentationExportOptions
{
    ExportEditableTextBoxes = true
};

// Export the first worksheet as an editable PowerPoint file
wb.Save("YOUR_DIRECTORY/EditableShapes.pptx", SaveFormat.Pptx, pptOptions);
```

**Почему нужен `ExportEditableTextBoxes`:**  
По умолчанию Aspose.Cells преобразует текстовые поля в изображения, что блокирует содержимое. Включение флага сохраняет оригинальные объекты Office Drawing, позволяя конечным пользователям редактировать текст непосредственно в PowerPoint.

**Совет:**  
Если у вас несколько листов для экспорта, пройдитесь по `wb.Worksheets` в цикле и вызывайте `Save` с уникальным именем файла для каждого листа.

---

## Как сохранить книгу как pptx с полной точностью

Сохранение всей книги в файл PPTX полезно для быстрых презентаций. Тот же объект `PresentationExportOptions`, используемый для редактируемых фигур, также управляет общей точностью конвертации.

```csharp
using Aspose.Cells;
using Aspose.Cells.Rendering;

// Load the source workbook
Workbook wb = new Workbook("YOUR_DIRECTORY/ChartAndShapes.xlsx");

// Use the same options to keep shapes editable
PresentationExportOptions options = new PresentationExportOptions
{
    ExportEditableTextBoxes = true
};

// Save the workbook as PPTX (each worksheet becomes a slide)
wb.Save("YOUR_DIRECTORY/WorkbookAsPresentation.pptx", SaveFormat.Pptx, options);
```

**Результат:**  
Каждый лист отображается как отдельный слайд. Диаграммы, таблицы и фигуры сохраняют своё оригинальное форматирование, а любые текстовые поля остаются редактируемыми благодаря `ExportEditableTextBoxes`.

**Когда использовать:**  
- Автоматическое создание наборов слайдов из финансовых моделей  
- Генерация презентаций отчётов без ручного копирования‑вставки  

---

## Бонус: Smart Marker — экспорт массива JSON как единого значения ячейки

Иногда необходимо встроить JSON‑полезную нагрузку непосредственно в ячейку для последующей обработки. Новый флаг `ArrayAsSingle` рассматривает весь массив JSON как одно значение ячейки, а не разворачивает его в несколько строк.

```csharp
using Aspose.Cells;
using Aspose.Cells.SmartMarker;

// Prepare JSON data (array of objects)
string json = "[{'Name':'John','Age':30},{'Name':'Anna','Age':28}]";

// Create a new workbook that will host the result
Workbook smartWb = new Workbook();
Worksheet smartSheet = smartWb.Worksheets[0];

// Initialise the SmartMarker processor
SmartMarkerProcessor smProcessor = new SmartMarkerProcessor(smartWb)
{
    Options = { ArrayAsSingle = true }   // Treat the whole array as one cell
};

// Process a template workbook (you can create a template with a Smart Marker placeholder)
smProcessor.Process("YOUR_DIRECTORY/Template.xlsx", json);

// Save the processed workbook
smartWb.Save("YOUR_DIRECTORY/SmartMarkerResult.xlsx");
```

**Почему `ArrayAsSingle` полезен:**  
Без этого флага Aspose.Cells развернёт массив JSON в несколько строк, что может быть нежелательно, когда вам нужен только сырой JSON‑строка для вызовов API или логирования.

**Проверка:**  
Откройте `SmartMarkerResult.xlsx`, и вы увидите строку JSON, отображённую в ячейке, где был размещён плейсхолдер Smart Marker.

---

## Ожидаемый результат и проверка

| Шаг | Ожидаемый файл | Что проверить |
|------|----------------|----------------|
| Удалить автофильтр | `NoAutoFilter.xlsx` | Нет выпадающих списков фильтра в таблице; все строки видимы |
| Копировать диапазон | `CopyWithPivot.xlsx` | Сводная таблица работает и отражает те же исходные данные |
| Экспортировать диаграммы | `EditableShapes.pptx` | Откройте в PowerPoint → текстовые поля можно выделять и редактировать |
| Сохранить как PPTX | `WorkbookAsPresentation.pptx` | Каждый лист отображается как слайд; диаграммы сохраняют форматирование |
| Smart Marker | `SmartMarkerResult.xlsx` | Ячейка содержит полную строку массива JSON |

---

## Заключение

Теперь вы знаете, как **удалить автофильтр из таблицы**, **скопировать диапазон в книгу**, **экспортировать диаграммы в PowerPoint** и **сохранить книгу как pptx** с помощью Aspose.Cells for .NET. Эти фрагменты кода охватывают наиболее распространённые граничные случаи — сохранение сводных таблиц, редактируемость текстовых полей и обработку массивов JSON как единственных значений ячеек — так что вы можете уверенно интегрировать их в более крупные автоматизированные рабочие процессы.

**Следующие шаги**

- Изучите дополнительные параметры `PresentationExportOptions`, такие как `ExportChartAsImage`, если вам нужны растровые диаграммы.  
- Сочетайте логику `copy range` с `SmartMarker` для создания шаблонных отчётов, включающих сводные таблицы.  
- Экспериментируйте с перегрузками `Workbook.Save` для экспорта напрямую в PDF или HTML для многоформатной отчётности.

Не стесняйтесь адаптировать пути, индексы листов и JSON‑полезные нагрузки под вашу среду. Приятного кодинга!

## Что вам следует изучить дальше?

Следующие руководства охватывают тесно связанные темы, которые развивают техники, продемонстрированные в этом руководстве. Каждый ресурс включает полностью работающие примеры кода с пошаговыми объяснениями, чтобы помочь вам освоить дополнительные возможности API и исследовать альтернативные подходы к реализации в ваших проектах.

- [Как удалить автофильтр из таблицы в Excel с помощью Java](/cells/english/java/spreadsheet-automation/how-to-remove-autofilter-from-table-in-excel-using-java/)
- [Как скопировать диапазон из Excel и экспортировать его в PowerPoint с помощью Java](/cells/english/java/integration-interoperability/how-to-copy-range-from-excel-and-export-it-to-powerpoint-usi/)
- [Как сохранить PPTX из Excel – Полное руководство по экспорту листа Excel в PowerPoint](/cells/english/java/integration-interoperability/how-to-save-pptx-from-excel-complete-guide-to-export-excel-s/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}