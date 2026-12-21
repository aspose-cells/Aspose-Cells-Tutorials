---
category: general
date: 2026-12-20
description: Guardar archivo Excel en C# y aplicar colores alternados a las filas
  importando una DataTable y estilizando las filas en solo unos pocos pasos.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- save excel file c#
- apply alternating row colors
- import datatable to excel
- generate excel with alternating colors
- how to set row background color
language: es
lastmod: 2026-12-20
og_description: Save excel file c# and instantly add alternating row colors. Learn
  to import a DataTable, style rows, and generate a styled workbook.
og_image_alt: C# console app saving an Excel workbook with alternating row colors
og_title: Guardar archivo Excel en C# – guía rápida para alternar colores de filas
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
title: Guardar archivo Excel en C# con filas de colores alternados
url: /es/net/excel-colors-and-background-settings/save-excel-file-c-with-alternating-row-colors/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Guardar archivo excel c# con colores de fila alternados

Si necesitas **guardar archivo excel c#** y que las filas sean más fáciles de leer, esta guía te muestra cómo importar un `DataTable`, aplicar colores de fondo alternados y escribir el libro de trabajo en disco. Verás un ejemplo completo y ejecutable que usa solo Aspose.Cells y las API centrales de .NET.

Exportar datos tabulares a Excel es una tarea frecuente para informes, análisis y funciones de descarga por parte del usuario. Al final de este tutorial podrás **importar datatable a excel**, **aplicar colores de fila alternados** y **guardar archivo excel c#** con una única llamada a método.

## Requisitos previos

Asegúrate de tener:

* .NET 6.0 o posterior instalado.
* Una licencia de Aspose.Cells para .NET (la prueba gratuita funciona para desarrollo).
* Conocimientos básicos de `DataTable`.
* Visual Studio 2022 o cualquier IDE compatible con C#.

## Paso 1: Configurar el proyecto y agregar Aspose.Cells

Crea un proyecto de consola y agrega el paquete NuGet Aspose.Cells:

```bash
dotnet new console -n ExcelStyler
cd ExcelStyler
dotnet add package Aspose.Cells
```

El paquete proporciona `Workbook`, `Style` y tipos relacionados necesarios para **guardar archivo excel c#** con formato personalizado.

## Paso 2: Preparar un DataTable de ejemplo

Para la demostración construimos un pequeño `DataTable`. Sustituye esto por tu propia fuente de datos cuando sea necesario.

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

## Paso 3: Crear el libro de trabajo y definir estilos de fila

El núcleo de **cómo establecer el color de fondo de la fila** es construir un `Style[]` que alterna entre dos tonos. Aspose.Cells te permite crear un nuevo objeto `Style` para cada fila y personalizar su relleno.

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

**Por qué funciona**

* `CreateStyle()` devuelve un estilo aislado que no afectará a otras celdas.  
* Establecer `ForegroundColor` junto con `Pattern = BackgroundType.Solid` rellena el fondo de la celda.  
* La operación módulo (`i % 2`) crea el efecto alternado necesario para **aplicar colores de fila alternados**.

## Paso 4: Importar el DataTable con la matriz de estilos

Ahora importa los datos en la primera hoja mientras adjuntas la matriz de estilos preconstruida. La sobrecarga `ImportDataTable` que acepta `Style[]` aplica cada estilo a la fila correspondiente.

```csharp
// Import the DataTable into the first worksheet, applying the style array
Worksheet sheet = workbook.Worksheets[0];
sheet.Cells.ImportDataTable(dataTable, true, "A1", rowStyles);
```

Puntos clave:

* `true` indica a Aspose.Cells que escriba los encabezados de columna.  
* `"A1"` marca la celda superior‑izquierda donde comienzan los datos.  
* Proveer `rowStyles` garantiza que cada fila importada reciba el color de fondo correcto.

## Paso 5: Guardar el libro de trabajo con estilo en disco

Finalmente persiste el libro de trabajo. Este paso cumple el objetivo de **guardar archivo excel c#**.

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

Cuando abras `StyledReport.xlsx` verás la fila de encabezado con el estilo predeterminado y cada fila de datos coloreada alternadamente en LightYellow y LightCyan.

## Ejemplo completo en funcionamiento

Copia, pega y ejecuta el siguiente programa autónomo:



## ¿Qué deberías aprender a continuación?

Los siguientes tutoriales cubren temas estrechamente relacionados que amplían las técnicas demostradas en esta guía. Cada recurso incluye ejemplos de código completos y explicaciones paso a paso para ayudarte a dominar funciones adicionales de la API y explorar enfoques de implementación alternativos en tus propios proyectos.

- [Apply Alternating Row Colors in Excel with C# – Complete Guide](/cells/english/net/excel-colors-and-background-settings/apply-alternating-row-colors-in-excel-with-c-complete-guide/)
- [Add background color excel – Alternating Row Styles in C#](/cells/english/net/excel-colors-and-background-settings/add-background-color-excel-alternating-row-styles-in-c/)
- [How to add alternating column colors in Excel using C#](/cells/english/net/excel-colors-and-background-settings/how-to-add-alternating-column-colors-in-excel-using-c/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}