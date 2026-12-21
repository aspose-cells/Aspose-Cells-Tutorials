---
category: document-processing
date: 2026-12-20
description: Преобразуйте JSON в Excel с помощью Aspose.Cells Smart Marker и экспортируйте
  лист в TXT, создав результирующий текстовый файл за считанные минуты.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- convert JSON to Excel
- aspose cells smart marker
- export worksheet to txt
- generate txt from excel
- export result text file
language: ru
lastmod: 2026-12-20
og_description: Преобразуйте JSON в Excel с помощью Aspose.Cells Smart Marker. Узнайте,
  как экспортировать лист в TXT и быстро создать результирующий текстовый файл.
og_image_alt: Illustration of JSON data flowing into an Excel sheet and being saved
  as a TXT file
og_title: Convert JSON to Excel with Aspose.Cells Smart Marker – step‑by‑step
schemas:
- author: Aspose
  dateModified: '2026-12-20'
  description: Convert JSON to Excel using Aspose.Cells Smart Marker and export the
    worksheet to TXT, creating a result text file in minutes.
  headline: Convert JSON to Excel with Aspose.Cells Smart Marker – full guide
  type: TechArticle
- description: Convert JSON to Excel using Aspose.Cells Smart Marker and export the
    worksheet to TXT, creating a result text file in minutes.
  name: Convert JSON to Excel with Aspose.Cells Smart Marker – full guide
  steps:
  - name: '**Define the JSON source** – a simple array of objects.'
    text: '**Define the JSON source** – a simple array of objects.'
  - name: '**Create a workbook and add a Smart Marker** that expects a single value
      (the whole JSON array).'
    text: '**Create a workbook and add a Smart Marker** that expects a single value
      (the whole JSON array).'
  - name: '**Configure Smart Marker options** so the array is treated as one entity
      (`ArrayAsSingle = true`).'
    text: '**Configure Smart Marker options** so the array is treated as one entity
      (`ArrayAsSingle = true`).'
  - name: '**Process the Smart Marker** and **export the worksheet to TXT** using
      `ExportDataTable` and `File.WriteAllText`.'
    text: '**Process the Smart Marker** and **export the worksheet to TXT** using
      `ExportDataTable` and `File.WriteAllText`.'
  - name: '**Verify** that the generated text file contains the expected output.'
    text: '**Verify** that the generated text file contains the expected output.'
  type: HowTo
tags:
- Aspose.Cells
- JSON
- Excel automation
- Text export
title: Конвертировать JSON в Excel с помощью Aspose.Cells Smart Marker — полное руководство
url: /ru/net/smart-markers-dynamic-data/convert-json-to-excel-with-aspose-cells-smart-marker-full-gu/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Конвертация JSON в Excel с помощью Aspose.Cells Smart Marker – полное руководство

Если вам нужно **конвертировать JSON в Excel**, этот учебник покажет вам краткий способ сделать это с помощью Aspose.Cells Smart Marker. Вы также узнаете, как **экспортировать лист в TXT** и **создать результирующий текстовый файл** без выхода из вашего проекта .NET.

Работа с данными JSON в электронных таблицах — распространённая задача, будь то создание аналитической панели, импорт результатов API или подготовка данных для последующего анализа. Aspose.Cells Smart Marker позволяет напрямую сопоставлять структуры JSON ячейкам Excel, а тот же API может записать конечный лист в обычный текстовый файл. К концу этого руководства у вас будет исполняемая программа, которая:

* Считывает массив JSON,
* Вставляет Smart Marker, который рассматривает весь массив как единое значение,
* Обрабатывает Smart Marker и
* Экспортирует результирующий текстовый файл в выбранное вами место.

## Требования

| Требование | Причина |
|-------------|--------|
| .NET 6.0 or later | Aspose.Cells for .NET поддерживает .NET 6+ и предоставляет класс `SmartMarkerOptions`. |
| Aspose.Cells for .NET NuGet package | Библиотека содержит `Workbook`, `Worksheet` и функциональность Smart Marker. |
| Basic C# knowledge | Код использует стандартные конструкции C# (`string`, инициализацию объектов). |
| An IDE (Visual Studio, Rider, or VS Code) | Для компиляции и запуска примера. |

Установите пакет через .NET CLI:

```bash
dotnet add package Aspose.Cells
```

## Обзор решения

1. **Определите источник JSON** – простой массив объектов.  
2. **Создайте книгу и добавьте Smart Marker**, который ожидает единственное значение (весь массив JSON).  
3. **Настройте параметры Smart Marker**, чтобы массив рассматривался как единый объект (`ArrayAsSingle = true`).  
4. **Обработайте Smart Marker** и **экспортируйте лист в TXT** с помощью `ExportDataTable` и `File.WriteAllText`.  
5. **Проверьте**, что сгенерированный текстовый файл содержит ожидаемый результат.

Ниже каждого шага вы увидите точный код и краткое объяснение **почему** этот шаг важен.

## Шаг 1: Определите источник JSON, который будет использоваться Smart Marker

```csharp
// Step 1: Define the JSON source that will be used by the Smart Marker
string jsonString = "[{\"Name\":\"Alice\"},{\"Name\":\"Bob\"}]";
```

**Почему это важно**:  
Smart Marker читает строку JSON во время выполнения. Храня JSON в переменной `string`, вы можете позже заменить её чтением из файла (`File.ReadAllText`) или HTTP‑ответом, не меняя остальной код.

## Шаг 2: Создайте новую книгу и получите первый лист

```csharp
// Step 2: Create a new workbook and get the first worksheet
Workbook workbook = new Workbook();                     // an empty Excel file in memory
Worksheet worksheet = workbook.Worksheets[0];           // the default first sheet
```

**Почему это важно**:  
`Workbook` представляет файл Excel. Обращение к `Worksheets[0]` дает вам доступ к первому листу, где будет размещён Smart Marker.

## Шаг 3: Вставьте Smart Marker, который ожидает единственное значение (весь массив JSON)

```csharp
// Step 3: Insert a Smart Marker that expects a single value (the whole JSON array)
worksheet.Cells["A1"].PutValue("&=SmartMarker:JsonArray");
```

**Почему это важно**:  
Маркер `&=SmartMarker:JsonArray` указывает Aspose.Cells заменить ячейку значением переменной `JsonArray` (строка JSON из шага 1). Поскольку мы установим `ArrayAsSingle = true`, весь массив будет вставлен как единое значение ячейки, а не развернётся в строки.

## Шаг 4: Настройте параметры Smart Marker, чтобы рассматривать весь массив как одно значение

```csharp
// Step 4: Configure Smart Marker options to treat the entire array as one value
SmartMarkerOptions smartMarkerOptions = new SmartMarkerOptions
{
    ArrayAsSingle = true   // The whole JSON array is processed as a single entity
};
```

**Почему это важно**:  
`ArrayAsSingle` — ключевая настройка для **конвертации JSON в Excel**, когда вы хотите, чтобы необработанный текст JSON отображался в ячейке. Без неё Aspose.Cells попытался бы сопоставить каждый элемент массива с отдельными строками, что не требуется для простого экспорта.

## Шаг 5: Обработайте Smart Marker и экспортируйте лист в TXT‑файл

```csharp
// Step 5: Process the Smart Marker and export the worksheet to a TXT file
workbook.CalculateFormula(smartMarkerOptions); // runs the Smart Marker engine

// Export the used range of the worksheet to a DataTable
DataTable dt = worksheet.ExportDataTable(0, 0, true);

// Write the DataTable content to a plain‑text file (tab‑delimited by default)
string outputPath = Path.Combine(Environment.CurrentDirectory, "Result.txt");
File.WriteAllText(outputPath, ConvertDataTableToText(dt));

Console.WriteLine($"Result text file created at: {outputPath}");
```

```csharp
// Helper method that converts a DataTable to a tab‑delimited string
static string ConvertDataTableToText(DataTable table)
{
    var lines = new List<string>();

    // Optional: include column headers
    lines.Add(string.Join("\t", table.Columns.Cast<DataColumn>()
                                          .Select(col => col.ColumnName)));

    foreach (DataRow row in table.Rows)
    {
        lines.Add(string.Join("\t", row.ItemArray));
    }

    return string.Join(Environment.NewLine, lines);
}
```

**Почему это важно**:  

* `Workbook.CalculateFormula` запускает движок Smart Marker с заданными нами параметрами.  
* `Worksheet.ExportDataTable` извлекает используемый диапазон в `DataTable`.  
* `File.WriteAllText` записывает эти данные в `Result.txt`, удовлетворяя требование **экспорта результирующего текстового файла**.  
* Вспомогательный метод форматирует таблицу как текстовый файл с разделителями‑табуляциями, что является макетом по умолчанию при экспорте в TXT.

### Ожидаемый вывод

После запуска программы откройте `Result.txt`. Вы должны увидеть одну строку, содержащую массив JSON:

```
[{"Name":"Alice"},{"Name":"Bob"}]
```

Если вы также сохраните книгу (`workbook.Save("Output.xlsx")`), вы увидите ту же строку JSON в ячейке **A1**.

## Полный, исполняемый пример

```csharp
using System;
using System.Collections.Generic;
using System.Data;
using System.IO;
using Aspose.Cells;

class JsonToExcelDemo
{
    static void Main()
    {
        // 1. JSON source
        string jsonString = "[{\"Name\":\"Alice\"},{\"Name\":\"Bob\"}]";

        // 2. Create workbook and worksheet
        Workbook workbook = new Workbook();
        Worksheet worksheet = workbook.Worksheets[0];

        // 3. Insert Smart Marker that expects the whole JSON array
        worksheet.Cells["A1"].PutValue("&=SmartMarker:JsonArray");

        // 4. Configure Smart Marker to treat the array as a single value
        SmartMarkerOptions options = new SmartMarkerOptions
        {
            ArrayAsSingle = true
        };

        // 5. Process Smart Marker
        workbook.CalculateFormula(options);

        // 6. Export worksheet content to a TXT file
        DataTable dt = worksheet.ExportDataTable(0, 0, true);
        string txtPath = Path.Combine(Environment.CurrentDirectory, "Result.txt");
        File.WriteAllText(txtPath, ConvertDataTableToText(dt));

        Console.WriteLine($"JSON has been converted to Excel and exported to: {txtPath}");
    }

    // Helper: convert DataTable to tab‑delimited text
    static string ConvertDataTableToText(DataTable table)
    {
        var lines = new List<string>();
        lines.Add(string.Join("\t", table.Columns.Cast<DataColumn>()
                                                .Select(col => col.ColumnName)));
        foreach (DataRow row in table.Rows)
        {
            lines.Add(string.Join("\t", row.ItemArray));
        }
        return string.Join(Environment.NewLine, lines);
    }
}
```

Скопируйте код в новый консольный проект, восстановите пакет Aspose.Cells NuGet и запустите. Программа **конвертирует JSON в Excel**, поместит строку JSON в ячейку **A1** и **создаст TXT из Excel** с именем `Result.txt`.

## Распространённые варианты и граничные случаи

| Сценарий | Корректировка |
|----------|------------|
| **Большой JSON‑payload** (мегабайты) | Увеличьте `Workbook.Settings.MaxRows`, если необходимо расширять строки, или запишите JSON напрямую в текстовый файл без использования Excel. |
| **Вложенные объекты** (например, `[{ "User": {"Name":"Alice"}}]`) | Используйте более специфичный Smart Marker, например `&=SmartMarker:User.Name`, и установите `ArrayAsSingle = false`, чтобы развернуть строки. |
| **Необходимы заголовки столбцов** | Запишите строку заголовка перед маркером (`worksheet.Cells["A1"].PutValue("UserData");`) и начните маркер с `A2`. |
| **Экспорт в CSV вместо TXT** | Замените вспомогательный метод на `workbook.Save("Result.csv", SaveFormat.CSV);`. |
| **Несколько массивов JSON** | Определите дополнительные маркеры (`&=SmartMarker:AnotherArray`) и обрабатывайте их отдельными `SmartMarkerOptions`, если требуется различная обработка. |

### Профессиональный совет

При **экспорте листа в TXT** разделителем по умолчанию является символ табуляции. Если нужен файл с разделителями‑запятыми, измените вспомогательный метод, чтобы использовать `,` в качестве разделителя:

```csharp
lines.Add(string.Join(",", row.ItemArray));
```

## Заключение

Теперь у вас есть полностью готовый к продакшн шаблон для **конвертации JSON в Excel** с использованием Aspose.Cells Smart Marker, и вы знаете, как **экспортировать лист в TXT**, чтобы **создать результирующий текстовый файл**. Этот подход делает ваш код коротким, избегает ручного парсинга и работает с любым JSON, который можно представить в виде строки.

Далее рассмотрите изучение:

* Расширенные возможности **Aspose.Cells Smart Marker**, такие как перебор коллекций,
* Запись файла Excel в другие форматы (`XLSX`, `CSV`) для более широкой совместимости,
* Использование сгенерированного **результирующего текстового файла** как промежуточного шага в конвейерах данных, которые потребляют plain‑text ввод.

Не стесняйтесь экспериментировать с различными структурами JSON, добавлять стилизацию в лист Excel или объединять несколько Smart Marker вместе. Приятного кодинга!

## Что стоит изучить дальше?

Следующие учебники охватывают тесно связанные темы, которые развивают техники, продемонстрированные в этом руководстве. Каждый ресурс включает полные работающие примеры кода с пошаговыми объяснениями, чтобы помочь вам освоить дополнительные возможности API и изучить альтернативные подходы к реализации в ваших проектах.

- [Создать Excel из данных JSON с помощью Aspose.Cells Smart Marker в .NET](/cells/english/net/smart-markers-dynamic-data/how-to-create-excel-from-json-data-with-aspose-cells-and-sma/)
- [Как конвертировать JSON в Excel и заполнить Excel из JSON с использованием Aspose.Cells](/cells/english/java/excel-import-export/how-to-convert-json-to-excel-and-populate-excel-from-json-us/)
- [Как экспортировать txt из Excel с помощью Java и Aspose.Cells](/cells/english/java/excel-import-export/how-to-export-txt-from-excel-using-java-and-aspose-cells/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}