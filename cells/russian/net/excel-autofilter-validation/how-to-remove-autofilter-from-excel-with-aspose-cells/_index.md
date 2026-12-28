---
category: general
date: 2026-12-28
description: Удалить автофильтр из Excel с помощью C# и Aspose.Cells. Узнайте, как
  удалить автофильтр, отключить автофильтр и удалить фильтр таблицы Excel за несколько
  простых шагов.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- remove autofilter from excel
- how to delete autofilter
- turn off autofilter
- delete excel table filter
language: ru
lastmod: 2026-12-28
og_description: Удалите автофильтр из Excel мгновенно. Следуйте этому руководству,
  чтобы удалить автофильтр, отключить автофильтр и очистить таблицы Excel с помощью
  Aspose.Cells.
og_image_alt: Screenshot showing Excel worksheet after remove autofilter from excel
og_title: Удалить автофильтр в Excel с помощью Aspose.Cells — быстрое руководство
  по C#
schemas:
- author: Aspose
  dateModified: '2026-12-28'
  description: remove autofilter from excel using C# and Aspose.Cells. Learn how to
    delete autofilter, turn off autofilter, and delete excel table filter in a few
    simple steps.
  headline: How to remove autofilter from Excel with Aspose.Cells
  type: TechArticle
tags:
- Aspose.Cells
- C#
- Excel automation
title: Как удалить автофильтр из Excel с помощью Aspose.Cells
url: /ru/net/excel-autofilter-validation/how-to-remove-autofilter-from-excel-with-aspose-cells/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Как удалить автофильтр из Excel с помощью Aspose.Cells

Если вам нужно **удалить автофильтр из Excel**, это руководство покажет готовое решение, готовое к запуску. Будь то очистка отчёта, подготовка данных к импорту или просто желание привести книгу к порядку — вы узнаете, как удалить автофильтр, отключить автофильтр и удалить фильтр таблицы Excel с помощью API Aspose.Cells.

В руководстве покрыты все необходимые детали: требуемые пакеты NuGet, пошаговый разбор кода и рекомендации по обработке особых случаев, таких как несколько таблиц на одном листе. К концу вы получите переиспользуемый метод C#, который удаляет пользовательский интерфейс AutoFilter, сохраняя при этом данные таблицы.

## Удаление автофильтра из Excel – обзор

В этом разделе кратко сформулирована задача и предложено высокоуровневое решение. Вы загрузите книгу, найдёте целевую таблицу, очистите её AutoFilter и сохраните файл обратно на диск. Та же схема применима к любой книге, содержащей фильтр уровня таблицы.

## Предварительные требования

Прежде чем начать, убедитесь, что у вас есть:

* .NET 6.0 или новее (код также работает с .NET Core 3.1 и .NET Framework 4.7+)
* Visual Studio 2022 или любая другая IDE для C#
* Лицензия Aspose.Cells (бесплатная оценочная версия подходит для тестирования)
* Книга, уже содержащая AutoFilter (в примере используется файл `TableWithAutoFilter.xlsx`)

## Установка Aspose.Cells

Добавьте пакет Aspose.Cells в ваш проект:

```bash
dotnet add package Aspose.Cells
```

Или используйте UI NuGet Package Manager в Visual Studio. Пакет предоставляет классы `Workbook`, `Worksheet` и `Table`, необходимые для работы с файлами Excel.

## Шаг 1: Загрузить книгу, содержащую таблицу с AutoFilter

```csharp
using Aspose.Cells;

// Provide the full path to the source workbook
string sourcePath = @"C:\Data\TableWithAutoFilter.xlsx";

Workbook workbook = new Workbook(sourcePath);
```

*Почему этот шаг важен*: загрузка книги создаёт представление Excel‑файла в памяти, позволяя исследовать и изменять его содержимое без открытия самого Excel.

## Шаг 2: Получить лист, на котором находится таблица

```csharp
// Index 0 refers to the first worksheet; adjust if your table is elsewhere
Worksheet worksheet = workbook.Worksheets[0];
```

Если у вас несколько листов, нужный можно найти по имени:

```csharp
Worksheet worksheet = workbook.Worksheets["DataSheet"];
```

## Шаг 3: Получить таблицу (ListObject), которую нужно очистить

```csharp
// The first ListObject on the sheet is accessed with index 0
Table table = worksheet.ListObjects[0];
```

*Подсказка*: когда на листе несколько таблиц, пройдитесь по `worksheet.ListObjects` и выберите ту, у которой `DisplayName` соответствует вашей цели.

## Шаг 4: Удалить AutoFilter, оставив таблицу нетронутой

```csharp
// Clear any filter criteria applied to the table
if (table.AutoFilter != null)
{
    // Remove all filter columns – this effectively turns off the AutoFilter UI
    table.AutoFilter.FilterColumns.Clear();
}
```

Приведённый код **выключает автофильтр** для выбранной таблицы, не удаляя саму таблицу. Все строки остаются видимыми, а формулы, ссылающиеся на таблицу, продолжают работать.

### Как удалить автофильтр из нескольких таблиц

```csharp
foreach (Table tbl in worksheet.ListObjects)
{
    if (tbl.AutoFilter != null)
    {
        tbl.AutoFilter.FilterColumns.Clear(); // delete autofilter for each table
    }
}
```

Цикл обеспечивает **удаление автофильтра** из каждой таблицы на листе за один проход.

## Шаг 5: Сохранить книгу без пользовательского интерфейса AutoFilter

```csharp
// Choose a new file name to avoid overwriting the original
string outputPath = @"C:\Data\Output_NoAutoFilter.xlsx";
workbook.Save(outputPath);
```

После сохранения открытие `Output_NoAutoFilter.xlsx` в Excel покажет таблицу без выпадающих списков фильтра — именно то, что вы ожидаете, когда **удаляете автофильтр из Excel**.

## Полный, готовый к запуску пример

Ниже представлена полная программа, объединяющая все шаги. Скопируйте её в консольное приложение и запустите.

```csharp
using System;
using Aspose.Cells;

namespace RemoveAutoFilterDemo
{
    class Program
    {
        static void Main()
        {
            // Paths – adjust to your environment
            string sourcePath = @"C:\Data\TableWithAutoFilter.xlsx";
            string outputPath = @"C:\Data\Output_NoAutoFilter.xlsx";

            // 1. Load workbook
            Workbook workbook = new Workbook(sourcePath);

            // 2. Get the first worksheet
            Worksheet worksheet = workbook.Worksheets[0];

            // 3. Ensure the worksheet contains at least one table
            if (worksheet.ListObjects.Count == 0)
            {
                Console.WriteLine("No tables found on the worksheet.");
                return;
            }

            // 4. Access the first table (ListObject)
            Table table = worksheet.ListObjects[0];

            // 5. Remove the AutoFilter – this **turns off autofilter** for the table
            if (table.AutoFilter != null)
            {
                table.AutoFilter.FilterColumns.Clear();
            }

            // Optional: remove autofilter from all tables on the sheet
            // foreach (Table tbl in worksheet.ListObjects)
            // {
            //     if (tbl.AutoFilter != null) tbl.AutoFilter.FilterColumns.Clear();
            // }

            // 6. Save the modified workbook
            workbook.Save(outputPath);

            Console.WriteLine($"AutoFilter removed. Saved file: {outputPath}");
        }
    }
}
```

**Ожидаемый вывод**  
При запуске программы в консоли будет выведено:

```
AutoFilter removed. Saved file: C:\Data\Output_NoAutoFilter.xlsx
```

Открытие полученного Excel‑файла показывает таблицу без стрелок фильтра, подтверждая, что операция **удаления фильтра таблицы Excel** выполнена успешно.

## Часто задаваемые вопросы и


## Что стоит изучить дальше?


Следующие руководства охватывают смежные темы, расширяющие техники, продемонстрированные в этом руководстве. Каждый ресурс содержит полностью работающие примеры кода с пошаговыми объяснениями, чтобы помочь вам освоить дополнительные возможности API и исследовать альтернативные подходы в ваших проектах.

- [Как удалить автофильтр из таблиц Excel с помощью C#](/cells/english/net/excel-autofilter-validation/how-to-remove-autofilter-from-excel-tables-using-c/)
- [Удалить AutoFilter из Excel – Полное руководство на C#](/cells/english/net/excel-autofilter-validation/remove-autofilter-from-excel-complete-c-guide/)
- [Очистить UI фильтра в Excel с C# – Кнопка Remove AutoFilter](/cells/english/net/excel-autofilter-validation/clear-filter-ui-in-excel-with-c-remove-autofilter-button/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}