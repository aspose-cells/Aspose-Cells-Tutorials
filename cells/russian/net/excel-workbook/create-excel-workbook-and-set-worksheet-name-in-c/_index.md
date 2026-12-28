---
category: general
date: 2026-12-28
description: Создайте рабочую книгу Excel на C# и назовите лист Excel, записывая пользовательские
  метаданные. Следуйте этому пошаговому руководству, чтобы создать файл XLSB.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create excel workbook
- set worksheet name
- name excel worksheet
- create worksheet with name
- write custom metadata
language: ru
lastmod: 2026-12-28
og_description: Создайте книгу Excel в C# и назовите лист Excel при записи пользовательских
  метаданных. Этот учебник демонстрирует полное, готовое к запуску решение.
og_image_alt: Create excel workbook illustration showing a saved XLSB file with custom
  metadata
og_title: Создание Excel‑книги и установка имени листа в C# – полное руководство
schemas:
- author: Aspose
  dateModified: '2026-12-28'
  description: Create excel workbook in C# and name excel worksheet while writing
    custom metadata. Follow this step‑by‑step guide to generate an XLSB file.
  headline: Create excel workbook and set worksheet name in C#
  type: TechArticle
- description: Create excel workbook in C# and name excel worksheet while writing
    custom metadata. Follow this step‑by‑step guide to generate an XLSB file.
  name: Create excel workbook and set worksheet name in C#
  steps:
  - name: Expected result
    text: '* A file named `output.xlsb` appears in the specified directory. * Opening
      the file in Excel shows a single sheet titled **DataSheet**. * In **File → Info
      → Properties → Advanced Properties → Custom**, you’ll find the two custom properties
      (`ReportId` = 12345, `GeneratedBy` = MyApp).'
  - name: Adding multiple worksheets with specific names
    text: 'If your report needs several sheets, repeat the `Add` method:'
  - name: Handling existing files
    text: Attempting to overwrite a file that is open in Excel throws an `IOException`.
      Wrap the `Save` call in a `try/catch` block and either close the file or choose
      a new name.
  - name: Setting worksheet‑level data
    text: 'To populate cells, use the `Cells` collection of a worksheet:'
  - name: Setting workbook‑level custom properties
    text: If you need metadata that applies to the whole workbook (as shown in Step
      3), keep using `workbook.CustomDocumentProperties`. There is no separate worksheet‑level
      custom‑property collection in Aspose.Cells.
  type: HowTo
tags:
- C#
- Aspose.Cells
- Excel automation
title: Создать книгу Excel и задать имя листа в C#
url: /ru/net/excel-workbook/create-excel-workbook-and-set-worksheet-name-in-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Создание Excel‑рабочей книги и задание имени листа в C#

Если вам нужно **программно создать Excel‑рабочую книгу**, это руководство покажет, как это сделать. Вы узнаете, как задать имя листа, добавить пользовательские метаданные и сохранить файл в бинарном формате XLSB — всё в нескольких лаконичных шагах.

Работа с Excel‑файлами часто требуется для отчётности, экспорта данных или автоматической генерации документов. В этом учебнике рассматривается всё необходимое: от настройки проекта до финального сохранённого файла, используя библиотеку Aspose.Cells, которая поддерживает формат XLSB без необходимости установки Microsoft Office на хост‑машине.

## Prerequisites

Перед началом убедитесь, что у вас есть:

* .NET 6.0 SDK или новее (код также работает с .NET Framework 4.6+).  
* Среда разработки, например Visual Studio 2022 или VS Code.  
* NuGet‑пакет **Aspose.Cells for .NET** (`Install-Package Aspose.Cells`).  
* Права записи в каталог вывода, который вы укажете.

Дополнительная конфигурация не требуется; библиотека поставляется со всеми кодеками, необходимыми для XLSB.

## Step 1: Create excel workbook with Aspose.Cells

Первая операция — создать объект **Workbook**. Этот объект представляет всю Excel‑книгу и даёт доступ к коллекции листов.

```csharp
using System;
using Aspose.Cells;

namespace ExcelDemo
{
    class Program
    {
        static void Main()
        {
            // Step 1: Create a new workbook instance
            Workbook workbook = new Workbook();

            // The workbook automatically contains one default worksheet at index 0
            Worksheet sheet = workbook.Worksheets[0];
```

Создание книги таким способом гарантирует, что файл находится **в памяти** и готов к дальнейшим изменениям до записи на диск.

## Step 2: Set worksheet name (set worksheet name)

Получив ссылку на лист, вы можете **задать имя листа**. Осмысленное имя улучшает читаемость, когда пользователи открывают файл позже.

```csharp
            // Step 2: Rename the default worksheet
            sheet.Name = "DataSheet";

            // Alternative: create a new worksheet with a specific name
            // Worksheet newSheet = workbook.Worksheets.Add("Summary");
```

Свойство `Name` — самый прямой способ **именовать лист Excel**. Если позже понадобится **создать лист с именем**, используйте перегрузку `Add(string)`, как показано в комментарии.

## Step 3: Write custom metadata (write custom metadata)

Excel‑книги могут хранить произвольные пары «ключ‑значение», называемые *пользовательскими свойствами документа*. Они полезны для отслеживания идентификаторов отчётов, информации об авторе или любой другой бизнес‑контекст.

```csharp
            // Step 3: Add custom document properties to the workbook
            workbook.CustomDocumentProperties.Add("ReportId", 12345);
            workbook.CustomDocumentProperties.Add("GeneratedBy", "MyApp");
```

Коллекция `CustomDocumentProperties` ведёт себя как словарь. Каждая запись сохраняется внутри файла XLSX/XLSB и может быть считана другими инструментами или последующими запусками вашего приложения.

## Step 4: Save the workbook in binary XLSB format

Наконец, сохраняем книгу на диск с помощью метода `Save`. Перечисление `SaveFormat.Xlsb` указывает Aspose.Cells записать бинарный файл XLSB, который более компактен, чем стандартный XLSX.

```csharp
            // Step 4: Save the workbook as an XLSB file
            string outputPath = @"YOUR_DIRECTORY\output.xlsb";
            workbook.Save(outputPath, SaveFormat.Xlsb);

            Console.WriteLine($"Workbook saved successfully to {outputPath}");
        }
    }
}
```

При запуске программы в консоли появится сообщение, подтверждающее расположение только что созданного файла.

### Expected result

* В указанном каталоге появляется файл `output.xlsb`.  
* При открытии в Excel отображается единственный лист с названием **DataSheet**.  
* В **File → Info → Properties → Advanced Properties → Custom** вы увидите два пользовательских свойства (`ReportId` = 12345, `GeneratedBy` = MyApp).

![Создание Excel‑рабочей книги иллюстрация](image.png){.align-center alt="Иллюстрация создания Excel‑рабочей книги, показывающая сохранённый файл XLSB с пользовательскими метаданными"}

## Common variations and edge cases

### Adding multiple worksheets with specific names

Если вашему отчёту требуется несколько листов, повторите вызов метода `Add`:

```csharp
Worksheet summary = workbook.Worksheets.Add("Summary");
Worksheet details = workbook.Worksheets.Add("Details");
```

### Handling existing files

Попытка перезаписать файл, открытый в Excel, приводит к `IOException`. Оберните вызов `Save` в блок `try/catch` и либо закройте файл, либо выберите новое имя.

```csharp
try
{
    workbook.Save(outputPath, SaveFormat.Xlsb);
}
catch (IOException ex)
{
    Console.WriteLine("File is in use. Choose a different name or close the file.");
}
```

### Setting worksheet‑level data

Чтобы заполнить ячейки, используйте коллекцию `Cells` листа:

```csharp
sheet.Cells["A1"].PutValue("Hello, world!");
sheet.Cells["B2"].PutValue(2024);
```

### Setting workbook‑level custom properties

Если нужны метаданные, применимые ко всей книге (как в Шаге 3), продолжайте использовать `workbook.CustomDocumentProperties`. В Aspose.Cells нет отдельной коллекции пользовательских свойств на уровне листа.

## Pro tips

* **Performance tip:** При создании больших книг отключайте автоматический расчёт (`workbook.Settings.CalculateFormula = false`) до тех пор, пока не заполните все данные.  
* **Memory tip:** Для очень больших XLSB‑файлов рассмотрите потоковые API (`Workbook.CreateStream`), чтобы избежать загрузки всего файла в память.  
* **Compatibility tip:** XLSB поддерживается в Excel 2007 и новее. Если требуется поддержка более старых версий, переключитесь на `SaveFormat.Xlsx`.

## Conclusion

Теперь вы знаете, как **создать Excel‑рабочую книгу**, **задать имя листа** и **записать пользовательские метаданные** с помощью Aspose.Cells в C#. Полное решение демонстрирует чистый, переиспользуемый шаблон, который можно расширять для многолистовых отчётов, более богатых метаданных или альтернативных форматов вывода, таких как XLSX или CSV.

Далее вы можете изучить:

* **заполнение ячеек данными** (`sheet.Cells["A1"].PutValue("Hello")`);
* **применение стилей** (`Style style = workbook.CreateStyle(); style.Font.Color = System.Drawing.Color.Blue;`);
* **экспорт в PDF** (`workbook.Save("report.pdf", SaveFormat.Pdf)`).

Эти темы напрямую опираются на рассмотренные здесь концепции и помогут вам создавать надёжные, автоматизированные решения Excel для любого .NET‑приложения. Приятного кодинга!

## What Should You Learn Next?

Следующие учебники охватывают тесно связанные темы, расширяющие техники, продемонстрированные в этом руководстве. Каждый ресурс включает полностью работающие примеры кода с пошаговыми объяснениями, чтобы помочь вам освоить дополнительные возможности API и исследовать альтернативные подходы в собственных проектах.

- [Create Excel Workbook – Add Custom Properties and Save as XLSB](/cells/english/net/document-properties/create-excel-workbook-add-custom-properties-and-save-as-xlsb/)
- [Create Excel Workbook and Write Data in C# – Full Step‑by‑Step Guide](/cells/english/net/excel-workbook/create-excel-workbook-and-write-data-in-c-full-step-by-step/)
- [Create excel workbook and add date to worksheet in C#](/cells/english/net/excel-workbook/create-excel-workbook-and-add-date-to-worksheet-in-c/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}