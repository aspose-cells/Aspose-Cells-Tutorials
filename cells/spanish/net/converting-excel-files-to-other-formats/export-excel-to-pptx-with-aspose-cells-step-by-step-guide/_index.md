---
category: general
date: 2026-12-28
description: Exportar Excel a PPTX usando Aspose.Cells en C#. Aprende cómo convertir
  una hoja de Excel a PowerPoint con formas editables en minutos.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- export excel to pptx
- convert excel worksheet to powerpoint
- how to export excel as powerpoint
- generate pptx from excel
language: es
lastmod: 2026-12-28
og_description: Exportar Excel a PPTX con Aspose.Cells en C#. Este tutorial le guía
  paso a paso en la conversión de una hoja de cálculo de Excel a PowerPoint, preservando
  las formas editables y el diseño.
og_image_alt: Screenshot of a PowerPoint slide generated from an Excel sheet using
  Aspose.Cells
og_title: Exportar Excel a PPTX – tutorial completo de C# para desarrolladores
schemas:
- author: Aspose
  dateModified: '2026-12-28'
  description: Export Excel to PPTX using Aspose.Cells in C#. Learn how to convert
    an Excel worksheet to PowerPoint with editable shapes in minutes.
  headline: Export Excel to PPTX with Aspose.Cells – step‑by‑step guide
  type: TechArticle
- description: Export Excel to PPTX using Aspose.Cells in C#. Learn how to convert
    an Excel worksheet to PowerPoint with editable shapes in minutes.
  name: Export Excel to PPTX with Aspose.Cells – step‑by‑step guide
  steps:
  - name: '**Create a new console project**'
    text: '**Create a new console project**'
  - name: '**Add the required NuGet packages**'
    text: '**Add the required NuGet packages**'
  - name: '**Copy `input.xlsx`** into the project root or a dedicated `data` folder.'
    text: '**Copy `input.xlsx`** into the project root or a dedicated `data` folder.'
  - name: '**Check shape editability** – Right‑click a shape in PowerPoint and choose
      **Edit Text**. If the option is available, the export succeeded.'
    text: '**Check shape editability** – Right‑click a shape in PowerPoint and choose
      **Edit Text**. If the option is available, the export succeeded.'
  - name: '**Missing shapes** – Ensure the original Excel shapes are not grouped with
      images; grouped objects may be rendered as a single image.'
    text: '**Missing shapes** – Ensure the original Excel shapes are not grouped with
      images; grouped objects may be rendered as a single image.'
  - name: '**Large ranges** – If the content looks cramped, increase the print area
      or adjust `FitToPages` to `(2,1)` to spread across two slides horizontally.'
    text: '**Large ranges** – If the content looks cramped, increase the print area
      or adjust `FitToPages` to `(2,1)` to spread across two slides horizontally.'
  type: HowTo
tags:
- Aspose.Cells
- C#
- PowerPoint automation
title: Exportar Excel a PPTX con Aspose.Cells – guía paso a paso
url: /es/net/converting-excel-files-to-other-formats/export-excel-to-pptx-with-aspose-cells-step-by-step-guide/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Exportar Excel a PPTX con Aspose.Cells – guía paso a paso

Si necesita **exportar Excel a PPTX**, esta guía le muestra cómo hacerlo con Aspose.Cells en C#. Ya sea que quiera *convertir una hoja de cálculo de Excel a PowerPoint* para una presentación de ventas o incrustar datos en tiempo real en una presentación, los siguientes pasos le permiten generar un archivo PPTX que conserva los cuadros de texto y formas editables.

Aprenderá cómo configurar las opciones de exportación, definir el área de la hoja de cálculo y producir una diapositiva que se vea exactamente como el rango de origen. El tutorial también cubre problemas comunes, como preservar la editabilidad de las formas y ajustar rangos grandes a una sola diapositiva. Al final, podrá **generar PPTX desde Excel** en cualquier aplicación .NET.

## Requisitos previos

* .NET 6.0 (or .NET Framework 4.7.2+) instalado  
* Una copia con licencia de **Aspose.Cells** y **Aspose.Slides** (la evaluación gratuita funciona para pruebas)  
* Un IDE como Visual Studio 2022 o VS Code con la extensión C#  
* Un archivo Excel (`input.xlsx`) que contiene los datos y formas que desea exportar  

> **Consejo profesional:** Mantenga su libro de Excel en la misma carpeta que el proyecto para evitar problemas de resolución de rutas durante el desarrollo.

## Exportar Excel a PPTX – configuración del proyecto

1. **Crear un nuevo proyecto de consola**  

   ```bash
   dotnet new console -n ExcelToPptxDemo
   cd ExcelToPptxDemo
   ```

2. **Agregar los paquetes NuGet requeridos**  

   ```bash
   dotnet add package Aspose.Cells
   dotnet add package Aspose.Slides
   ```

3. **Copiar `input.xlsx`** al directorio raíz del proyecto o a una carpeta `data` dedicada.  

   La estructura de archivos debería verse así:

   ```
   ExcelToPptxDemo/
   ├─ Program.cs
   ├─ input.xlsx
   └─ ExcelToPptxDemo.csproj
   ```

## Paso 1: Cargar el libro de Excel que contiene formas

La primera línea de código abre el libro. Aspose.Cells lee el archivo sin requerir que Microsoft Office esté instalado.

```csharp
using Aspose.Cells;
using Aspose.Slides;   // required for PPTX output

// Load the workbook
Workbook workbook = new Workbook("input.xlsx");
```

*Por qué es importante:* Cargar el libro le brinda acceso a hojas de cálculo, gráficos y cualquier objeto de dibujo (formas, cuadros de texto) que luego desee mantener editables en PowerPoint.

## Paso 2: Configurar las opciones de exportación para mantener las formas editables

Al convertir Excel a PowerPoint, normalmente se desea que las formas permanezcan editables; de lo contrario se convierten en imágenes estáticas. La clase `ImageOrPrintOptions` le permite controlar este comportamiento.

```csharp
// Configure export options
ImageOrPrintOptions exportOptions = new ImageOrPrintOptions
{
    SaveFormat = SaveFormat.Pptx,          // Target format
    ExportEditableShapes = true            // Preserve TextBox/Shape editability
};
```

*Por qué es importante:* Establecer `ExportEditableShapes = true` garantiza que la diapositiva PPTX resultante contenga formas nativas de PowerPoint, no imágenes aplanadas. Esto es esencial para quien planee ajustar la diapositiva después de la exportación.

## Paso 3: Definir el área de la hoja a exportar y ajustarla a una sola diapositiva

Puede exportar la hoja completa o un rango específico. Aquí establecemos un área de impresión (`A1:G20`) y forzamos que el contenido quepa en una sola diapositiva.

```csharp
// Choose the first worksheet
Worksheet sheet = workbook.Worksheets[0];

// Define the printable area (adjust as needed)
sheet.PageSetup.PrintArea = "A1:G20";

// Fit the range to a single slide (1 page wide, 1 page tall)
sheet.PageSetup.FitToPages(1, 1);
```

*Por qué es importante:* `PrintArea` limita la exportación a las celdas que le interesan, mientras que `FitToPages(1, 1)` escala el contenido para que no se desborde a diapositivas adicionales. Este es un requisito común cuando *cómo exportar Excel como PowerPoint* para una presentación concisa.

## Paso 4: Exportar el rango como una diapositiva PPTX

Ahora llamamos al método `ExportToImage` en la colección `Cells` de la hoja. Aunque el nombre del método menciona “image”, respeta el `SaveFormat` que configuramos y puede generar un archivo PPTX.

```csharp
// Export the defined range to PPTX
sheet.Cells.ExportToImage(
    startRow: 0,
    startColumn: 0,
    totalRows: sheet.Cells.MaxDataRow + 1,
    totalColumns: sheet.Cells.MaxDataColumn + 1,
    exportOptions,
    "output.pptx");
```

*Por qué es importante:* `ExportToImage` lee la matriz de celdas, la renderiza usando las opciones configuradas y escribe una diapositiva PowerPoint totalmente editable en `output.pptx`. El método crea automáticamente una diapositiva por configuración de configuración de página, por lo que con `FitToPages(1,1)` obtiene exactamente una diapositiva.

### Resultado esperado

Abra `output.pptx` en Microsoft PowerPoint:

* La diapositiva refleja el diseño de `A1:G20` del archivo Excel original.  
* Todos los cuadros de texto, formas y gráficos aparecen como objetos nativos de PowerPoint, listos para una mayor edición.  
* Sin pérdida de formato: fuentes, colores y bordes se conservan.

## Paso 5: Verificar la editabilidad y solucionar problemas comunes

1. **Comprobar la editabilidad de la forma** – Haga clic derecho en una forma en PowerPoint y elija **Edit Text**. Si la opción está disponible, la exportación tuvo éxito.  
2. **Formas faltantes** – Asegúrese de que las formas originales de Excel no estén agrupadas con imágenes; los objetos agrupados pueden renderizarse como una sola imagen.  
3. **Rangos grandes** – Si el contenido se ve apretado, aumente el área de impresión o ajuste `FitToPages` a `(2,1)` para distribuirlo en dos diapositivas horizontalmente.  

> **Consejo profesional:** Cuando *genere PPTX desde Excel* para una plantilla corporativa, configure los márgenes de página de la hoja para que coincidan con los ajustes de margen de la diapositiva. Esto reduce la necesidad de reposicionar manualmente más tarde.

## Ejemplo completo en funcionamiento

A continuación se muestra el archivo `Program.cs` completo que puede copiar, pegar y ejecutar directamente.

```csharp
using System;
using Aspose.Cells;
using Aspose.Slides;   // required for PPTX output

namespace ExcelTo


## ¿Qué deberías aprender a continuación?


Los siguientes tutoriales cubren temas estrechamente relacionados que amplían las técnicas demostradas en esta guía. Cada recurso incluye ejemplos de código completos con explicaciones paso a paso para ayudarle a dominar funciones adicionales de la API y explorar enfoques de implementación alternativos en sus propios proyectos.

- [Copiar tabla dinámica y exportar Excel a PPTX con Aspose.Cells](/cells/english/net/converting-excel-files-to-other-formats/copy-pivot-table-and-export-excel-to-pptx-with-aspose-cells/)
- [Exportar propiedades del libro y hoja de Excel a HTML usando Aspose.Cells para .NET](/cells/english/net/workbook-operations/export-excel-properties-to-html-aspose-cells-net/)
- [Cómo exportar Excel a HTML con líneas de cuadrícula usando Aspose.Cells para .NET](/cells/english/net/workbook-operations/export-excel-to-html-grid-lines-aspose-cells-net/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}