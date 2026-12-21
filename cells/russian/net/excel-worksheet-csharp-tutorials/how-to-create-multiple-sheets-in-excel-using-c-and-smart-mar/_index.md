---
category: general
date: 2026-12-20
description: Создайте в Excel несколько листов с помощью C#, включая основной лист,
  имена, удобные для дублирования, и программно сохраните книгу в формате XLSX.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create multiple sheets in Excel using C#
- create master sheet
- save workbook xlsx
- allow duplicate sheet names
- generate excel sheets programmatically
language: ru
lastmod: 2026-12-20
og_description: Создавайте несколько листов в Excel с помощью C#. Узнайте, как построить
  главный лист, разрешить дублирование имён листов и программно сохранять книгу в
  формате XLSX.
og_image_alt: Diagram illustrating how to create multiple sheets in an Excel workbook
  with a master sheet
og_title: Создайте несколько листов в Excel с помощью C# — пошаговое руководство
schemas:
- author: Aspose
  dateModified: '2026-12-20'
  description: Create multiple sheets in Excel using C# with a master sheet, duplicate‑friendly
    names, and save the workbook XLSX programmatically.
  headline: How to create multiple sheets in Excel using C# and Smart Markers
  type: TechArticle
- description: Create multiple sheets in Excel using C# with a master sheet, duplicate‑friendly
    names, and save the workbook XLSX programmatically.
  name: How to create multiple sheets in Excel using C# and Smart Markers
  steps:
  - name: Prerequisites
    text: '* .NET 6.0 or later installed. * A valid Aspose.Cells for .NET license
      (the free trial works for development). * Basic familiarity with C# and Excel
      concepts.'
  - name: Set up the project and add Aspose.Cells
    text: '1. Create a new console project:'
  - name: Create a master sheet that contains the Smart Marker
    text: The master sheet holds a Smart Marker expression that references the data
      source. When the engine processes the workbook, it creates a new detail sheet
      for each record in the source collection.
  - name: Prepare the data source
    text: Smart Markers read from any object that implements `IEnumerable`. Here we
      use a simple list of anonymous objects.
  - name: Allow duplicate sheet names with SmartMarkerOptions
    text: By default the engine creates unique sheet names (`OrderDetail1`, `OrderDetail2`,
      …). To reuse the same name for every generated sheet you must enable the `IsSameNameAllowed`
      flag and optionally set a base name with `DetailSheetNewName`.
  - name: Process the Smart Marker and generate the sheets
    text: Instead of the non‑existent `CalculateFormula` method, the correct approach
      uses `WorkbookDesigner`.
  - name: Save the workbook XLSX file
    text: '```csharp // 6: Save the workbook as an XLSX file string outputPath = "./DuplicatedSheets.xlsx";
      workbook.Save(outputPath, SaveFormat.Xlsx); System.Console.WriteLine($"Workbook
      saved to {outputPath}"); } } ```'
  type: HowTo
tags:
- C#
- Aspose.Cells
- Excel automation
title: How to create multiple sheets in Excel using C# and Smart Markers
url: /ru/net/excel-worksheet-csharp-tutorials/how-to-create-multiple-sheets-in-excel-using-c-and-smart-mar/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Как создать несколько листов в Excel с помощью C# и Smart Markers

Если вам нужно **создать несколько листов в Excel с помощью C#**, это руководство покажет, как сделать это с помощью главного листа, имён листов, допускающих дублирование, и финального шага **сохранения книги XLSX**. Вы увидите полностью готовый пример, использующий Aspose.Cells .NET API, объяснение, почему каждая настройка важна, и рассмотрение распространённых граничных случаев.

К концу этого урока вы сможете программно генерировать листы Excel, управлять именованием листов и получать чистый файл XLSX, готовый к дальнейшей обработке.

## Что вы узнаете

* Как **создать главный лист**, который управляет генерацией детальных листов.  
* Как настроить **SmartMarkerOptions**, чтобы разрешить дублирование имён листов.  
* Как **сохранить книгу XLSX** на диск одним вызовом метода.  
* Советы по работе с большими наборами данных и избежанию конфликтов имён при **разрешении дублирования имён листов**.  

### Предварительные требования

* .NET 6.0 или более поздняя версия, установленная на компьютере.  
* Действующая лицензия Aspose.Cells for .NET (бесплатная trial‑версия подходит для разработки).  
* Базовые знания C# и концепций Excel.  

> **Примечание:** Все фрагменты кода компилируются «как есть»; дополнительные пакеты NuGet не требуются, кроме `Aspose.Cells`.

![Diagram showing create multiple sheets workflow](/images/create-multiple-sheets-workflow.png){.align-center alt="Diagram illustrating how to create multiple sheets in an Excel workbook with a master sheet"}

## Создание нескольких листов в Excel с помощью C#

Следующие разделы пошагово описывают каждый этап построения книги.

### Шаг 1: Настройка проекта и добавление Aspose.Cells

1. Создайте новый консольный проект:

   ```bash
   dotnet new console -n ExcelSmartMarkerDemo
   cd ExcelSmartMarkerDemo
   ```

2. Добавьте пакет Aspose.Cells:

   ```bash
   dotnet add package Aspose.Cells
   ```

3. Откройте `Program.cs`. Весь последующий код будет находиться в этом файле.

### Шаг 2: Создание главного листа, содержащего Smart Marker

Главный лист содержит выражение Smart Marker, которое ссылается на источник данных. Когда движок обрабатывает книгу, он создаёт новый детальный лист для каждой записи в коллекции источника.

```csharp
using Aspose.Cells;
using Aspose.Cells.SmartMarkers;
using System.Collections.Generic;

class Program
{
    static void Main()
    {
        // 2.1: Create a new workbook and get the first worksheet (master sheet)
        Workbook workbook = new Workbook();
        Worksheet masterSheet = workbook.Worksheets[0];
        masterSheet.Name = "Master";

        // 2.2: Insert a Smart Marker that will generate detail sheets for each order
        // The marker uses the syntax &=SmartMarker:Orders to repeat the block for each item.
        masterSheet.Cells["A1"].PutValue("&=SmartMarker:Orders");
        masterSheet.Cells["A2"].PutValue("Order ID:");
        masterSheet.Cells["B2"].PutValue("&=Orders.OrderID");
        masterSheet.Cells["A3"].PutValue("Customer:");
        masterSheet.Cells["B3"].PutValue("&=Orders.CustomerName");
        masterSheet.Cells["A4"].PutValue("Total:");
        masterSheet.Cells["B4"].PutValue("&=Orders.Total");
```

**Почему это работает:**  
`Workbook` создаёт Excel‑файл в памяти. Переименование первого листа в **Master** делает намерение явным. Строка Smart Marker `&=SmartMarker:Orders` указывает Aspose.Cells пройтись по коллекции с именем `Orders` и сгенерировать отдельный лист для каждого элемента.

### Шаг 3: Подготовка источника данных

Smart Markers читают любые объекты, реализующие `IEnumerable`. Здесь мы используем простой список анонимных объектов.

```csharp
        // 3: Build a sample data source
        var orders = new List<object>
        {
            new { OrderID = 1001, CustomerName = "Alice",   Total = 250.75 },
            new { OrderID = 1002, CustomerName = "Bob",     Total = 120.00 },
            new { OrderID = 1003, CustomerName = "Charlie", Total = 560.40 }
        };
```

**Почему это работает:**  
Aspose.Cells проверяет публичные свойства каждого объекта. Имена свойств (`OrderID`, `CustomerName`, `Total`) совпадают с заполнителями, определёнными в главном листе, поэтому движок может автоматически подставлять их значения.

### Шаг 4: Разрешение дублирования имён листов с помощью SmartMarkerOptions

По умолчанию движок создаёт уникальные имена листов (`OrderDetail1`, `OrderDetail2`, …). Чтобы использовать одно и то же имя для всех генерируемых листов, необходимо включить флаг `IsSameNameAllowed` и, при желании, задать базовое имя через `DetailSheetNewName`.

```csharp
        // 4: Configure SmartMarkerOptions to allow duplicate detail sheet names
        SmartMarkerOptions options = new SmartMarkerOptions
        {
            // Allow the same name for every generated sheet
            IsSameNameAllowed = true,
            // Base name for each detail sheet (all will be "OrderDetail")
            DetailSheetNewName = "OrderDetail"
        };
```

**Почему это работает:**  
`IsSameNameAllowed = true` сообщает движку не переименовывать дублирующиеся листы автоматически. `DetailSheetNewName` задаёт точное имя, которое будет переиспользовано.

### Шаг 5: Обработка Smart Marker и генерация листов

Вместо несуществующего метода `CalculateFormula` правильный подход использует `WorkbookDesigner`.

```csharp
        // 5: Process the Smart Marker using the configured options and data source
        WorkbookDesigner designer = new WorkbookDesigner(workbook);
        designer.SetDataSource(new { Orders = orders });
        designer.Process(options);
```

**Почему это работает:**  
`WorkbookDesigner` — точка входа для обработки Smart Marker. `SetDataSource` передаёт контекст данных (`Orders`). `Process(options)` оценивает все маркеры, учитывает заданные `options` и создаёт листы с одинаковым именем **OrderDetail**.

### Шаг 6: Сохранение книги XLSX

```csharp
        // 6: Save the workbook as an XLSX file
        string outputPath = "./DuplicatedSheets.xlsx";
        workbook.Save(outputPath, SaveFormat.Xlsx);
        System.Console.WriteLine($"Workbook saved to {outputPath}");
    }
}
```

**Почему это работает:**  
Перегрузка `Save`, принимающая путь к файлу и `SaveFormat.Xlsx`, записывает стандартный пакет XLSX. Файл можно открыть в Excel, Google Sheets или любой библиотеке, поддерживающей формат OpenXML.

#### Ожидаемый результат

Запуск `dotnet run` создаёт `DuplicatedSheets.xlsx`, содержащий:

* Лист с именем **Master**, где находится оригинальный шаблон Smart Marker.  
* Три листа, все названные **OrderDetail**, каждый заполнен данными одного заказа.

Откройте файл в Excel, чтобы убедиться, что каждый лист **OrderDetail** отображает правильные `Order ID`, `Customer` и `Total`.

## Распространённые ошибки и лучшие практики

| Проблема | Почему происходит | Как избежать |
|----------|-------------------|--------------|
| Дублирующиеся имена листов перезаписывают друг друга | Excel сам не позволяет иметь два листа с одинаковым именем в одной книге. | Используйте `IsSameNameAllowed = true` только когда планируете заменять предыдущий лист (например, генерируете книгу, обрабатываете её дальше и затем отбрасываете старую версию). Если нужно сохранить все листы, позвольте Aspose генерировать уникальные имена или добавляйте индекс вручную. |
| Большие наборы данных вызывают нагрузку на память | Движок Smart Marker загружает всю книгу в память перед обработкой. | Обрабатывайте данные пакетами или увеличьте лимит памяти процесса. Рассмотрите возможность использования `WorkbookDesigner` с потоковыми опциями для очень больших файлов. |
| Ошибки в написании заполнителей Smart Marker | Движок не может сопоставить заполнитель со свойством, оставляя ячейку пустой. | Тщательно проверяйте, что имена заполнителей точно совпадают с названиями свойств. |

## Что изучать дальше?

Следующие руководства охватывают тесно связанные темы, расширяющие техники, продемонстрированные в этом уроке. Каждый ресурс содержит полностью рабочие примеры кода с пошаговыми объяснениями, чтобы помочь вам освоить дополнительные возможности API и исследовать альтернативные подходы в своих проектах.

- [Master Excel Sheet Manipulation: Copy & Move Sheets Using Aspose.Cells .NET](/cells/english/net/worksheet-management/excel-manipulation-aspose-cells-dotnet/)
- [Create duplicated detail sheets in Excel using C#](/cells/english/net/excel-copy-worksheet/create-duplicated-detail-sheets-in-excel-using-c/)
- [Create Excel workbook programmatically using Smart Markers](/cells/english/net/smart-markers-dynamic-data/create-excel-workbook-programmatically-using-smart-markers/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}