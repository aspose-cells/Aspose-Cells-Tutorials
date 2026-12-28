---
category: general
date: 2026-12-28
description: Eliminar el autofiltro de Excel usando C# y Aspose.Cells. Aprende cómo
  borrar el autofiltro, desactivar el autofiltro y eliminar el filtro de tabla de
  Excel en unos simples pasos.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- remove autofilter from excel
- how to delete autofilter
- turn off autofilter
- delete excel table filter
language: es
lastmod: 2026-12-28
og_description: Elimina el autofiltro de Excel al instante. Sigue esta guía para borrar
  el autofiltro, desactivar el autofiltro y limpiar tablas de Excel usando Aspose.Cells.
og_image_alt: Screenshot showing Excel worksheet after remove autofilter from excel
og_title: Eliminar el autofiltro de Excel con Aspose.Cells – guía rápida en C#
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
title: Cómo eliminar el autofiltro de Excel con Aspose.Cells
url: /es/net/excel-autofilter-validation/how-to-remove-autofilter-from-excel-with-aspose-cells/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Cómo eliminar el autofiltro de Excel con Aspose.Cells

Si necesitas **eliminar el autofiltro de Excel**, esta guía te muestra una solución completa y lista para ejecutar. Ya sea que estés limpiando un informe, preparando datos para importación, o simplemente quieras un libro de trabajo ordenado, aprenderás cómo borrar el autofiltro, desactivar el autofiltro y eliminar el filtro de tabla de Excel usando la API de Aspose.Cells.

El tutorial cubre todo lo que necesitas: los paquetes NuGet requeridos, una guía paso a paso del código y consejos para manejar casos extremos como múltiples tablas en la misma hoja. Al final tendrás un método reutilizable en C# que elimina la interfaz de AutoFilter mientras preserva los datos subyacentes de la tabla.

## Eliminar autofiltro de Excel – visión general

Esta sección resume brevemente el problema y la solución a alto nivel. Cargarás el libro de trabajo, localizarás la tabla objetivo, limpiarás su AutoFilter y guardarás el archivo de nuevo en disco. El mismo patrón se puede aplicar a cualquier libro que contenga un filtro a nivel de tabla.

## Requisitos previos

Antes de comenzar, asegúrate de tener:

* .NET 6.0 o posterior (el código también funciona con .NET Core 3.1 y .NET Framework 4.7+)
* Visual Studio 2022 o cualquier IDE de C# que prefieras
* Una licencia de Aspose.Cells (la evaluación gratuita funciona para pruebas)
* Un libro de trabajo que ya contenga un AutoFilter (el archivo de ejemplo `TableWithAutoFilter.xlsx` se usa en el ejemplo)

## Instalar Aspose.Cells

Agrega el paquete Aspose.Cells a tu proyecto:

```bash
dotnet add package Aspose.Cells
```

O usa la interfaz de NuGet Package Manager en Visual Studio. El paquete proporciona las clases `Workbook`, `Worksheet` y `Table` necesarias para manipular archivos Excel.

## Paso 1: Cargar el libro de trabajo que contiene la tabla con un AutoFilter

```csharp
using Aspose.Cells;

// Provide the full path to the source workbook
string sourcePath = @"C:\Data\TableWithAutoFilter.xlsx";

Workbook workbook = new Workbook(sourcePath);
```

*Por qué este paso es importante*: Cargar el libro de trabajo crea una representación en memoria del archivo Excel, lo que te permite inspeccionar y modificar su contenido sin abrir Excel.

## Paso 2: Acceder a la hoja que contiene la tabla

```csharp
// Index 0 refers to the first worksheet; adjust if your table is elsewhere
Worksheet worksheet = workbook.Worksheets[0];
```

Si tienes varias hojas, puedes localizar la correcta por su nombre:

```csharp
Worksheet worksheet = workbook.Worksheets["DataSheet"];
```

## Paso 3: Recuperar la tabla (ListObject) que deseas limpiar

```csharp
// The first ListObject on the sheet is accessed with index 0
Table table = worksheet.ListObjects[0];
```

*Consejo*: Cuando una hoja contiene varias tablas, itera a través de `worksheet.ListObjects` y elige la que tenga un `DisplayName` que coincida con tu objetivo.

## Paso 4: Eliminar el AutoFilter manteniendo la tabla intacta

```csharp
// Clear any filter criteria applied to the table
if (table.AutoFilter != null)
{
    // Remove all filter columns – this effectively turns off the AutoFilter UI
    table.AutoFilter.FilterColumns.Clear();
}
```

El código anterior **desactiva el autofiltro** para la tabla seleccionada sin eliminar la tabla en sí. Todas las filas permanecen visibles y las fórmulas que hacen referencia a la tabla continúan funcionando.

### Cómo eliminar el autofiltro de múltiples tablas

```csharp
foreach (Table tbl in worksheet.ListObjects)
{
    if (tbl.AutoFilter != null)
    {
        tbl.AutoFilter.FilterColumns.Clear(); // delete autofilter for each table
    }
}
```

El bucle garantiza que **cómo eliminar el autofiltro** de cada tabla en la hoja se maneje en una sola pasada.

## Paso 5: Guardar el libro de trabajo sin la interfaz de AutoFilter

```csharp
// Choose a new file name to avoid overwriting the original
string outputPath = @"C:\Data\Output_NoAutoFilter.xlsx";
workbook.Save(outputPath);
```

Después de guardar, al abrir `Output_NoAutoFilter.xlsx` en Excel se muestra la tabla sin ningún menú desplegable de filtro, exactamente lo que esperas al **eliminar el autofiltro de Excel**.

## Ejemplo completo y ejecutable

A continuación tienes el programa completo que reúne todos los pasos. Cópialo en una aplicación de consola y ejecútalo.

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

**Salida esperada**  
Al ejecutar el programa, la consola muestra:

```
AutoFilter removed. Saved file: C:\Data\Output_NoAutoFilter.xlsx
```

Al abrir el archivo Excel resultante se muestra la tabla sin flechas de filtro, confirmando que la operación **delete excel table filter** se completó con éxito.

## Preguntas frecuentes y

## ¿Qué deberías aprender a continuación?

Los siguientes tutoriales cubren temas estrechamente relacionados que amplían las técnicas demostradas en esta guía. Cada recurso incluye ejemplos de código completos y funcionales con explicaciones paso a paso para ayudarte a dominar características adicionales de la API y explorar enfoques de implementación alternativos en tus propios proyectos.

- [Cómo eliminar el autofiltro de tablas de Excel usando C#](/cells/english/net/excel-autofilter-validation/how-to-remove-autofilter-from-excel-tables-using-c/)
- [Eliminar AutoFilter de Excel – Guía completa en C#](/cells/english/net/excel-autofilter-validation/remove-autofilter-from-excel-complete-c-guide/)
- [Limpiar la UI de filtro en Excel con C# – Botón Eliminar AutoFilter](/cells/english/net/excel-autofilter-validation/clear-filter-ui-in-excel-with-c-remove-autofilter-button/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}