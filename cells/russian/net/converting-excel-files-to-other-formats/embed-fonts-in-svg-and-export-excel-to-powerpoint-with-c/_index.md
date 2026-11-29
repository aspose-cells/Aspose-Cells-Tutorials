---
category: general
date: 2026-11-28
description: Встраивание шрифтов в SVG с помощью Aspose.Cells для .NET и изучение
  того, как экспортировать Excel в PowerPoint, сохранять книгу как SVG и заполнять
  Excel из JSON на C#.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- embed fonts in svg
- export excel to powerpoint
- save workbook as svg
- populate excel from json
language: ru
lastmod: 2026-11-28
og_description: Встраивание шрифтов в SVG с помощью Aspose.Cells для .NET, затем экспорт
  Excel в PowerPoint, сохранение книги в формате SVG и заполнение Excel из JSON с
  использованием C#.
og_image_alt: Screenshot showing an SVG file with embedded fonts generated from a
  C# workbook
og_title: Встраивание шрифтов в SVG и экспорт Excel в PowerPoint – руководство по
  C#
schemas:
- author: Aspose
  dateModified: '2026-11-28'
  description: Embed fonts in SVG using Aspose.Cells for .NET and learn how to export
    Excel to PowerPoint, save workbook as SVG, and populate Excel from JSON in C#.
  headline: Embed fonts in SVG and export Excel to PowerPoint with C#
  type: TechArticle
- description: Embed fonts in SVG using Aspose.Cells for .NET and learn how to export
    Excel to PowerPoint, save workbook as SVG, and populate Excel from JSON in C#.
  name: Embed fonts in SVG and export Excel to PowerPoint with C#
  steps:
  - name: Step‑by‑step implementation
    text: '```csharp using Aspose.Cells; using Aspose.Cells.Rendering;'
  - name: Code example
    text: '```csharp using Aspose.Cells;'
  - name: Step‑by‑step implementation
    text: '```csharp using Aspose.Cells; using Aspose.Cells.Export;'
  - name: Full walkthrough
    text: '```csharp using Aspose.Cells; using Aspose.Cells.SmartMarkers;'
  type: HowTo
tags:
- Aspose.Cells
- C#
- Excel automation
title: Встраивание шрифтов в SVG и экспорт Excel в PowerPoint с помощью C#
url: /ru/net/converting-excel-files-to-other-formats/embed-fonts-in-svg-and-export-excel-to-powerpoint-with-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Встраивание шрифтов в SVG и экспорт Excel в PowerPoint с C#

Если вам нужно **встраивать шрифты в SVG** при работе с файлами Excel в C#, это руководство покажет полное решение от начала до конца. Вы также узнаете, как **экспортировать Excel в PowerPoint**, **сохранять книгу в SVG** и **заполнять Excel из JSON** с помощью Aspose.Cells for .NET.

Эти сценарии часто встречаются при создании аналитических панелей, генерации печатных графиков или автоматизации презентаций, основанных на данных. К концу руководства у вас будет четыре готовых примера кода, которые можно добавить в любой проект .NET.

## Предварительные требования

- .NET 6.0 или новее (код также работает с .NET Framework 4.7+)
- NuGet‑пакет Aspose.Cells for .NET (`Install-Package Aspose.Cells`)
- Базовое знакомство с C# и синтаксисом JSON
- IDE, например Visual Studio 2022 (подойдёт любой редактор, поддерживающий файлы .cs)

---

![Пример встраивания шрифтов в SVG](/images/embed-fonts-svg.png){: .align-center }

*Изображение выше демонстрирует файл SVG, содержащий встроенные данные шрифтов, обеспечивая корректное отображение текста на любом устройстве.*

## 1. Встраивание шрифтов в SVG с помощью Aspose.Cells

Встраивание шрифтов гарантирует, что сгенерированный SVG будет выглядеть одинаково во всех браузерах, даже если на целевой машине отсутствует оригинальный шрифт. Aspose.Cells предоставляет два свойства в `SvgSaveOptions` для этого:

- `EmbedFonts` – включает файлы шрифтов внутрь SVG.
- `FontVariationSelectors` – добавляет поддержку Unicode‑вариантов селекторов (полезно для сложных скриптов).

### Пошаговая реализация

```csharp
using Aspose.Cells;
using Aspose.Cells.Rendering;

// 1️⃣ Create a workbook (or load an existing one)
Workbook workbook = new Workbook();               // starts with a blank workbook
Worksheet sheet = workbook.Worksheets[0];
sheet.Cells["A1"].PutValue("Hello, world!");

// 2️⃣ Configure SVG save options to embed fonts
SvgSaveOptions svgOptions = new SvgSaveOptions
{
    EmbedFonts = true,                     // embed the font data
    FontVariationSelectors = true         // enable variation selector support (v25.9)
};

// 3️⃣ Save the workbook as an SVG file
string svgPath = @"C:\Temp\EmbeddedFont.svg";
workbook.Save(svgPath, svgOptions);
```

**Почему это работает:**  
`EmbedFonts` копирует файлы шрифтов, на которые ссылается книга, в секцию `<defs>` SVG. Когда браузер загружает файл, он читает встроенные определения `<font-face>` и отображает текст точно так же, как в Excel. `FontVariationSelectors` гарантирует сохранение символов, требующих Unicode‑вариантных селекторов (например, эмодзи или некоторые азиатские скрипты).

**Распространённые подводные камни**

- Исходная книга должна использовать шрифт, установленный на машине, где выполняется код; иначе Aspose не сможет его встроить.
- Большие файлы шрифтов увеличивают размер SVG. Используйте только действительно необходимые шрифты.

---

## 2. Сохранение книги в SVG (без встраивания шрифтов)

Иногда нужен лёгкий SVG, и вы готовы полагаться на шрифты, установленные у пользователя. Класс `SvgSaveOptions` позволяет отключить встраивание.

### Пример кода

```csharp
using Aspose.Cells;

Workbook wb = new Workbook(@"C:\Data\Sample.xlsx");

// Disable font embedding for a smaller file
SvgSaveOptions opts = new SvgSaveOptions
{
    EmbedFonts = false,
    FontVariationSelectors = false
};

wb.Save(@"C:\Output\Sample.svg", opts);
```

**Результат:** Сгенерированный `Sample.svg` содержит обычные текстовые элементы, ссылающиеся на оригинальные названия шрифтов. Если у пользователя нет этих шрифтов, текст будет заменён шрифтом по умолчанию системы.

---

## 3. Экспорт Excel в PowerPoint с сохранением редактируемых OLE‑объектов

Презентации PowerPoint часто требуют встраивания диаграмм, таблиц или других OLE‑объектов, которые остаются редактируемыми после экспорта. `PresentationExportOptions` от Aspose.Cells предоставляет один переключатель для сохранения OLE‑контента.

### Пошаговая реализация

```csharp
using Aspose.Cells;
using Aspose.Cells.Export;

// Load a workbook that contains an OLE object (e.g., an embedded Word document)
Workbook wb = new Workbook(@"C:\Data\OleObject.xlsx");

// Configure export options to retain OLE objects
PresentationExportOptions pptOptions = new PresentationExportOptions
{
    ExportOleObjects = true   // keep OLE objects editable in the PPTX
};

// Save as PowerPoint presentation
wb.Save(@"C:\Output\ExcelToPpt.pptx", SaveFormat.Pptx, pptOptions);
```

**Объяснение:**  
Когда `ExportOleObjects` установлено в `true`, каждый OLE‑объект из листа преобразуется в нативную форму PowerPoint, сохраняющую оригинальный встроенный файл. Пользователи могут двойным щелчком по фигуре в PowerPoint открыть OLE‑контент в его исходном приложении (Word, Excel и т.д.) и редактировать его напрямую.

**Советы**

- Убедитесь, что целевой просмотрщик PowerPoint поддерживает редактирование OLE (десктопный PowerPoint поддерживает; некоторые онлайн‑просмотрщики — нет).
- Большие OLE‑объекты увеличивают размер PPTX; рассмотрите сжатие изображений перед встраиванием.

---

## 4. Заполнение Excel из JSON с помощью Smart Marker (master‑detail)

Smart Marker позволяет объединять данные из JSON, XML или DataTable в шаблон Excel без написания циклического кода. Параметр `RepeatWorksheet` создаёт новый лист для каждой основной записи, что идеально подходит для master‑detail отчётов, например заказов с позициями.

### Полный пример

```csharp
using Aspose.Cells;
using Aspose.Cells.SmartMarkers;

// 1️⃣ Sample JSON representing master records with detail lines
string json = @"
[
  {
    ""OrderId"": 1,
    ""Customer"": ""Acme Corp"",
    ""Lines"": [
      { ""Item"": ""Widget A"", ""Qty"": 2, ""Price"": 9.99 },
      { ""Item"": ""Widget B"", ""Qty"": 1, ""Price"": 19.99 }
    ]
  },
  {
    ""OrderId"": 2,
    ""Customer"": ""Beta Ltd"",
    ""Lines"": [
      { ""Item"": ""Gadget C"", ""Qty"": 5, ""Price"": 4.99 }
    ]
  }
]";

// 2️⃣ Load the Excel template that contains Smart Marker tags
// Example tags in TemplateSheet.xlsx:
//   ${OrderId}   ${Customer}
//   ${Lines.Item}   ${Lines.Qty}   ${Lines.Price}
SmartMarkerProcessor sm = new SmartMarkerProcessor(new Workbook(@"C:\Templates\TemplateSheet.xlsx"));

// Enable worksheet repetition for each master record
sm.Options.RepeatWorksheet = true;

// 3️⃣ Process the JSON and generate the result workbook
sm.Process(json);

// 4️⃣ Save the populated workbook
sm.Workbook.Save(@"C:\Output\MasterDetailResult.xlsx");
```

**Как это работает:**  
Smart Marker сканирует шаблон в поиске заполнителей, окружённых `${}`. Когда `RepeatWorksheet` равно `true`, процессор клонирует лист шаблона для каждого верхнего уровня объекта JSON (каждого заказа). Внутри каждого клонированного листа массив `Lines` разворачивается в таблицу, создавая классическую структуру master‑detail.

**Особые случаи, которые следует учитывать**

- Если в структуре JSON присутствуют null‑значения, Smart Marker записывает пустые ячейки; это поведение можно настроить через `sm.Options.NullValue`.
- Большие JSON‑нагрузки могут вызвать высокое потребление памяти; рассмотрите потоковую передачу данных или обработку пакетами.

---

## 5. Объединение всего — полный пример проекта

Ниже приведено минимальное консольное приложение, демонстрирующее все четыре сценария в одном исполняемом файле. Вы можете запустить его после настройки путей к файлам.



## Что следует изучить дальше?

Следующие руководства охватывают тесно связанные темы, которые развивают техники, продемонстрированные в этом руководстве. Каждый ресурс включает полностью работающие примеры кода с пошаговыми объяснениями, чтобы помочь вам освоить дополнительные возможности API и изучить альтернативные подходы к реализации в ваших проектах.

- [Как встраивать шрифты в SVG при конвертации файлов Excel в SVG и PowerPoint](/cells/english/net/converting-excel-files-to-other-formats/how-to-embed-fonts-in-svg-when-converting-excel-files-to-svg/)
- [Сохранить книгу Excel в PDF с пользовательскими шрифтами с помощью Aspose.Cells for .NET](/cells/english/net/workbook-operations/save-excel-workbook-pdf-custom-fonts-aspose-cells-net/)
- [Встраивание шрифтов в HTML – экспорт книги Excel в HTML с Aspose.Cells](/cells/english/net/exporting-excel-to-html-with-advanced-options/embed-fonts-in-html-export-excel-workbook-to-html-with-aspos/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}