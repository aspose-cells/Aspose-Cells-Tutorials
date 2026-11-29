---
category: general
date: 2026-11-28
description: Convierte markdown a Excel con Aspose.Cells y aprende cómo usar la función
  EXPAND en Excel para matrices dinámicas.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- convert markdown to Excel
- use expand function excel
- Aspose.Cells markdown import
- Excel dynamic arrays
- Smart Marker IF condition
- Preserve frozen rows HTML
language: es
lastmod: 2026-11-28
og_description: Convierte markdown a Excel con una guía paso a paso. Aprende a usar
  la función expand en Excel y a preservar el formato al exportar.
og_image_alt: Diagram showing convert markdown to Excel process
og_title: Convierte markdown a Excel y domina la función expandir
schemas:
- author: Aspose
  dateModified: '2026-11-28'
  description: convert markdown to Excel with Aspose.Cells and learn how to use the
    expand function in Excel for dynamic arrays.
  headline: How to convert markdown to Excel and use the expand function
  type: TechArticle
tags:
- Aspose.Cells
- C#
- Excel automation
title: Cómo convertir markdown a Excel y usar la función expandir
url: /es/net/conversion-and-rendering/how-to-convert-markdown-to-excel-and-use-the-expand-function/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Cómo convertir markdown a Excel y usar la función expand

Si necesitas **convertir markdown a Excel**, esta guía te muestra una solución completa y ejecutable usando Aspose.Cells para .NET. Al mismo tiempo verás cómo **usar la función expand en Excel** para generar matrices dinámicas sin VBA. Ambas tareas son comunes al construir canalizaciones de informes que comienzan con documentación markdown ligera y terminan con libros de Excel enriquecidos.

Recorrerás cuatro pasos prácticos: cargar un archivo markdown (incluyendo imágenes codificadas en Base64), exportar un libro de trabajo mientras se conservan las filas congeladas, aplicar un Smart Marker condicional y, finalmente, aprovechar la función `EXPAND` para rangos dinámicos. No se requieren herramientas externas, solo la biblioteca Aspose.Cells y un runtime .NET reciente.

## Requisitos previos

* .NET 6.0 SDK o posterior instalado  
* Visual Studio 2022 (o cualquier IDE compatible con C#)  
* Paquete NuGet **Aspose.Cells** (versión 23.10 o más reciente)  

Los fragmentos de código a continuación se compilan como una aplicación de consola, pero puedes adaptarlos a cualquier tipo de proyecto C#.

## Paso 1: Cargar un archivo markdown que contiene una imagen codificada en Base64

Los archivos markdown son fáciles de crear, pero Excel no puede leerlos directamente. Aspose.Cells proporciona `MarkdownLoadOptions` para analizar markdown y convertir automáticamente imágenes data‑uri en imágenes del libro de trabajo.

```csharp
using Aspose.Cells;
using Aspose.Cells.Loading;

// Enable loading of Base64 images from markdown
MarkdownLoadOptions mdOpts = new MarkdownLoadOptions
{
    LoadBase64Images = true // imports data‑uri images as Excel pictures
};

// Load the markdown document located in YOUR_DIRECTORY
Workbook mdWorkbook = new Workbook("YOUR_DIRECTORY/DocWithImage.md", mdOpts);

// Save as an Excel file to verify the import
mdWorkbook.Save("YOUR_DIRECTORY/FromMarkdown.xlsx");
```

**Por qué funciona:** `MarkdownLoadOptions.LoadBase64Images` indica al analizador que decodifique cualquier cadena `![alt](data:image/png;base64,…)` y embeba el bitmap resultante en el libro de trabajo. El archivo `.xlsx` resultante contiene el texto markdown original en las celdas y la imagen como una forma flotante, preservando el diseño visual.

**Salida esperada:** Abre `FromMarkdown.xlsx`. Verás los encabezados markdown en la columna A y la imagen decodificada colocada junto a la celda correspondiente.

## Paso 2: Conservar filas congeladas al exportar el libro de trabajo a HTML

Cuando compartes un libro de trabajo como HTML, los paneles congelados a menudo se pierden, rompiendo la vista prevista. Configurar `HtmlSaveOptions.PreserveFrozenRows` conserva el estado congelado en la página HTML generada.

```csharp
using Aspose.Cells;
using Aspose.Cells.Saving;

// Load an existing workbook that already has frozen rows
Workbook wbFrozen = new Workbook("YOUR_DIRECTORY/FrozenRows.xlsx");

// Configure HTML export options
HtmlSaveOptions htmlOpts = new HtmlSaveOptions
{
    PreserveFrozenRows = true // retains frozen rows in the HTML output
};

// Export to HTML
wbFrozen.Save("YOUR_DIRECTORY/FrozenRows.html", htmlOpts);
```

**Por qué es importante:** Los usuarios que abran el archivo HTML en un navegador verán las filas superiores bloqueadas, imitando la experiencia de Excel. Esto es crucial para paneles donde las filas de encabezado deben permanecer visibles al desplazarse.

**Verificación:** Abre `FrozenRows.html` en un navegador y desplázate hacia abajo; las primeras filas deberían permanecer fijas.

## Paso 3: Aplicar un Smart Marker con una condición IF

Los Smart Markers te permiten rellenar plantillas con objetos de datos. Habilitar el procesador `IF` agrega lógica condicional directamente dentro de la cadena de la plantilla.

```csharp
using Aspose.Cells;
using Aspose.Cells.SmartMarkers;

// Define a Smart Marker template that evaluates a boolean property
string template = "${if:Condition='${IsVip}' then='VIP Customer' else='Regular'}";

// Create a new workbook to receive the processed marker
Workbook smWorkbook = new Workbook();
SmartMarkerProcessor processor = new SmartMarkerProcessor(smWorkbook);

// Turn on IF processing
processor.Options.EnableIf = true;

// Process the template with a sample data object
processor.Process(template, new { IsVip = true });

// Save the result
smWorkbook.Save("YOUR_DIRECTORY/IfSmartMarker.xlsx");
```

**Explicación:** La sintaxis `${if:Condition='${IsVip}' …}` verifica la propiedad `IsVip`. Si es `true`, la celda recibe “VIP Customer”; de lo contrario, recibe “Regular”. Esto elimina el código de post‑procesamiento y mantiene la plantilla declarativa.

**Resultado:** Al abrir `IfSmartMarker.xlsx` se muestra la celda poblada con “VIP Customer”.

## Paso 4: Usar la función expand en Excel para matrices dinámicas

Las matrices dinámicas simplifican fórmulas que necesitan expandir resultados a celdas adyacentes. La función `EXPAND` puede convertir una referencia de una sola celda en un rango rectangular de un tamaño especificado.

```csharp
using Aspose.Cells;

// Create a fresh workbook and access the first worksheet
Workbook wb = new Workbook();
Worksheet ws = wb.Worksheets[0];

// Populate source data in A1:A3
ws.Cells["A1"].PutValue(10);
ws.Cells["A2"].PutValue(20);
ws.Cells["A3"].PutValue(30);

// Apply the EXPAND function: expand A1:A3 to 5 rows, 1 column
ws.Cells["B1"].Formula = "=EXPAND(A1:A3,5,1)"; // results spill into B1:B5

// Demonstrate a second formula: cotangent of 45°
ws.Cells["C1"].Formula = "=COT(PI()/4)";

// Calculate all formulas
wb.Calculate();

// Save the workbook
wb.Save("YOUR_DIRECTORY/ExpandFunctionDemo.xlsx");
```

**Cómo funciona:** `EXPAND(source, rows, columns)` toma el rango `source` (`A1:A3`) y lo expande a una matriz de 5 × 1. Excel rellena automáticamente las filas adicionales con `#N/A` a menos que proporciones datos adicionales, pero la función es útil para rellenar o alinear rangos para cálculos posteriores.

**Verificación del resultado:** Después de abrir `ExpandFunctionDemo.xlsx`, las celdas **B1:B5** muestran los tres valores originales seguidos de marcadores de posición `#N/A`, confirmando que la función `EXPAND` se ejecutó correctamente. La celda **C1** muestra `1`, la cotangente de 45°.

## Ejemplo completo en funcionamiento

A continuación se muestra el programa completo que combina los cuatro pasos. Puedes copiar‑pegarlo en `Program.cs` y ejecutarlo como una aplicación de consola.

```csharp
using System;
using Aspose.Cells;
using Aspose.Cells.Loading;
using Aspose.Cells.Saving;
using Aspose.Cells.SmartMarkers;

namespace AsposeCellsDemo
{
    class Program
    {
        static void Main()
        {
            // ---------- Step 1: Markdown → Excel ----------
            var mdOpts = new MarkdownLoadOptions { LoadBase64Images = true };
            var mdWorkbook = new Workbook("YOUR_DIRECTORY/DocWithImage.md", mdOpts);
            mdWorkbook.Save("YOUR_DIRECTORY/FromMarkdown.xlsx");

            // ---------- Step 2: Preserve frozen rows ----------
            var wbFrozen = new Workbook("YOUR_DIRECTORY/FrozenRows.xlsx");
            var htmlOpts = new HtmlSaveOptions { PreserveFrozenRows = true };
            wbFrozen.Save("YOUR_DIRECTORY/FrozenRows.html", htmlOpts);

            // ---------- Step 3: Smart Marker IF ----------
            string template = "${if:Condition='${IsVip}' then='VIP Customer' else='Regular'}";
            var smWorkbook = new Workbook();
            var processor = new SmartMarkerProcessor(smWorkbook);
            processor.Options.EnableIf = true;
            processor.Process(template, new { IsVip = true });
            smWorkbook.Save("YOUR_DIRECTORY/IfSmartMarker.xlsx");

            // ---------- Step 4: Use EXPAND function ----------
            var wb = new Workbook();
            var ws = wb.Worksheets[0];
            ws.Cells["A1"].PutValue(10);
            ws.Cells["A2"].PutValue(20);
            ws.Cells["A3"].PutValue(30);
            ws.Cells["B1"].Formula = "=EXPAND(A1:A3,5,1)";
            ws.Cells["C1"].Formula = "=COT(PI()/4)";
            wb.Calculate();
            wb.Save("YOUR_DIRECTORY/ExpandFunctionDemo.xlsx");

            Console.WriteLine("All operations completed successfully.");
        }
    }
}
```

Ejecuta el programa y luego inspecciona los archivos generados en `YOUR_DIRECTORY`. Cada archivo demuestra una capacidad distinta que, en conjunto, forma un flujo de trabajo robusto para **convertir markdown a Excel** mientras también dominas el **uso de la función expand en Excel**.

## Preguntas frecuentes

- **¿Funciona la función `EXPAND` en versiones anteriores de Excel?**  
  `EXPAND` está disponible a partir de Excel 365 (motor de matrices dinámicas). Para versiones heredadas debes copiar manualmente el rango de origen o usar VBA.

- **¿Puedo cargar markdown desde un stream en lugar de una ruta de archivo?**  
  Sí. Usa el constructor `Workbook(Stream, LoadOptions)` y pasa un `MemoryStream` que contenga el texto markdown.

- **¿Qué formatos de imagen son compatibles cuando `LoadBase64Images` es true?**  
  Todos los formatos que .NET `System.Drawing.Image` puede decodificar (PNG, JPEG, GIF, BMP, etc.) son compatibles.

- **¿Se conservarán las filas congeladas al exportar a PDF?**  
  La clase `PdfSaveOptions` no tiene una bandera `PreserveFrozenRows` porque la renderización a PDF ya respeta la vista en el momento de la exportación.

## ¿Qué deberías aprender a continuación?

Los siguientes tutoriales cubren temas estrechamente relacionados que se basan en las técnicas demostradas en esta guía. Cada recurso incluye ejemplos de código completos y funcionales con explicaciones paso a paso para ayudarte a dominar funciones adicionales de la API y explorar enfoques de implementación alternativos en tus propios proyectos.

- [Cómo usar Aspose.Cells ImportFromMarkdown para crear Excel a partir de Markdown en C# – guía paso a paso](/cells/english/net/conversion-and-rendering/how-to-create-excel-from-markdown-in-c-step-by-step-guide/)
- [Convertir Markdown a Excel – Guía completa usando Aspose.Cells](/cells/english/java/excel-import-export/convert-markdown-to-excel-complete-guide-using-aspose-cells/)
- [Cómo cargar Markdown y convertirlo a Excel – Guía paso a paso](/cells/english/net/conversion-and-rendering/how-to-load-markdown-and-convert-it-to-excel-step-by-step-gu/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}