---
category: general
date: 2026-12-20
description: Save excel file c# and apply alternating row colors by importing a DataTable
  and styling rows in just a few steps.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- save excel file c#
- apply alternating row colors
- import datatable to excel
- generate excel with alternating colors
- how to set row background color
language: ru
lastmod: 2026-12-20
og_description: Save excel file c# and instantly add alternating row colors. Learn
  to import a DataTable, style rows, and generate a styled workbook.
og_image_alt: C# console app saving an Excel workbook with alternating row colors
og_title: Сохранить файл Excel в C# – быстрый гид по чередованию цветов строк
schemas:
- author: Aspose
  dateModified: '2026-12-20'
  description: Save excel file c# and apply alternating row colors by importing a
    DataTable and styling rows in just a few steps.
  headline: Save excel file c# with alternating row colors
  type: TechArticle
tags:
- C#
- Excel automation
- Aspose.Cells
title: Сохранить файл Excel в C# с чередующимися цветами строк
url: /ru/net/excel-colors-and-background-settings/save-excel-file-c-with-alternating-row-colors/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Сохранить файл Excel c# с чередующимися цветами строк

Если вам нужно **save excel file c#** и сделать строки более читаемыми, это руководство покажет, как импортировать `DataTable`, применить чередующиеся цвета фона и записать книгу на диск. Вы увидите полный, исполняемый пример, использующий только Aspose.Cells и базовые .NET API.

Экспорт табличных данных в Excel — частая задача для отчетов, аналитики и функций загрузки пользователями. К концу этого руководства вы сможете **import datatable to excel**, **apply alternating row colors**, и **save excel file c#** одним вызовом метода.

## Требования

* .NET 6.0 или более поздняя версия установленa.  
* Лицензия Aspose.Cells for .NET (бесплатная пробная версия подходит для разработки).  
* Базовые знания `DataTable`.  
* Visual Studio 2022 или любой совместимый с C# IDE.

## Шаг 1: Настройте проект и добавьте Aspose.Cells

Создайте консольный проект и добавьте пакет Aspose.Cells через NuGet:

```bash
dotnet new console -n ExcelStyler
cd ExcelStyler
dotnet add package Aspose.Cells
```

Пакет предоставляет `Workbook`, `Style` и связанные типы, необходимые для **save excel file c#** с пользовательским форматированием.

## Шаг 2: Подготовьте пример DataTable

Для демонстрации мы создаём небольшой `DataTable`. При необходимости замените его своим источником данных.

```csharp
using System;
using System.Data;

DataTable GetSampleData()
{
    var table = new DataTable("Report");
    table.Columns.Add("Id", typeof(int));
    table.Columns.Add("Name", typeof(string));
    table.Columns.Add("Score", typeof(double));

    table.Rows.Add(1, "Alice", 85.5);
    table.Rows.Add(2, "Bob", 92.0);
    table.Rows.Add(3, "Charlie", 78.3);
    table.Rows.Add(4, "Diana", 88.8);
    table.Rows.Add(5, "Ethan", 91.2);

    return table;
}
```

## Шаг 3: Создайте книгу и определите стили строк

Суть **how to set row background color** заключается в построении `Style[]`, чередующегося между двумя оттенками. Aspose.Cells позволяет создать новый объект `Style` для каждой строки и настроить его заливку.

```csharp
using Aspose.Cells;
using System.Drawing;

// Create a new workbook
var workbook = new Workbook();

// Retrieve the source data
DataTable dataTable = GetSampleData();

// Build a style array – one style per data row
Style[] rowStyles = new Style[dataTable.Rows.Count];
for (int i = 0; i < rowStyles.Length; i++)
{
    // Create a new style instance
    rowStyles[i] = workbook.CreateStyle();

    // Alternate between LightYellow and LightCyan
    rowStyles[i].ForegroundColor = (i % 2 == 0) ? Color.LightYellow : Color.LightCyan;
    rowStyles[i].Pattern = BackgroundType.Solid;
}
```

**Почему это работает**

* `CreateStyle()` возвращает изолированный стиль, который не повлияет на другие ячейки.  
* Установка `ForegroundColor` вместе с `Pattern = BackgroundType.Solid` заполняет фон ячейки.  
* Операция взятия остатка (`i % 2`) создаёт чередующийся эффект, необходимый для **apply alternating row colors**.

## Шаг 4: Импортируйте DataTable с массивом стилей

Теперь импортируйте данные в первый лист, прикрепив предварительно построенный массив стилей. Перегрузка `ImportDataTable`, принимающая `Style[]`, применяет каждый стиль к соответствующей строке.

```csharp
// Import the DataTable into the first worksheet, applying the style array
Worksheet sheet = workbook.Worksheets[0];
sheet.Cells.ImportDataTable(dataTable, true, "A1", rowStyles);
```

* `true` указывает Aspose.Cells записать заголовки столбцов.  
* `"A1"` обозначает верхнюю‑левую ячейку, с которой начинаются данные.  
* Передача `rowStyles` гарантирует, что каждая импортированная строка получит правильный цвет фона.

## Шаг 5: Сохраните стилизованную книгу на диск

Наконец, сохраните книгу. Этот шаг реализует цель **save excel file c#**.

```csharp
using System.IO;

// Define the output path – adjust as needed
string outputPath = Path.Combine(
    Environment.GetFolderPath(Environment.SpecialFolder.Desktop),
    "StyledReport.xlsx");

// Save the workbook
workbook.Save(outputPath);

Console.WriteLine($"Workbook saved to: {outputPath}");
```

Когда вы откроете `StyledReport.xlsx`, вы увидите строку заголовка с оформлением по умолчанию и каждую строку данных, окрашенную чередующимися цветами LightYellow и LightCyan.

## Полный рабочий пример

Скопируйте, вставьте и запустите следующую автономную программу:



## Что изучать дальше?

Следующие руководства охватывают тесно связанные темы, основанные на техниках, продемонстрированных в этом руководстве. Каждый ресурс включает полные рабочие примеры кода с пошаговыми объяснениями, чтобы помочь вам освоить дополнительные возможности API и исследовать альтернативные подходы к реализации в ваших проектах.

- [Применение чередующихся цветов строк в Excel с C# – Полное руководство](/cells/english/net/excel-colors-and-background-settings/apply-alternating-row-colors-in-excel-with-c-complete-guide/)
- [Добавление цвета фона в Excel – Чередующиеся стили строк в C#](/cells/english/net/excel-colors-and-background-settings/add-background-color-excel-alternating-row-styles-in-c/)
- [Как добавить чередующиеся цвета столбцов в Excel с использованием C#](/cells/english/net/excel-colors-and-background-settings/how-to-add-alternating-column-colors-in-excel-using-c/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}