---
category: general
date: 2026-12-28
description: Crear un libro de Excel en C# y nombrar la hoja de cálculo mientras se
  escribe metadata personalizada. Sigue esta guía paso a paso para generar un archivo
  XLSB.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create excel workbook
- set worksheet name
- name excel worksheet
- create worksheet with name
- write custom metadata
language: es
lastmod: 2026-12-28
og_description: Crear un libro de Excel en C# y nombrar la hoja de Excel mientras
  se escribe metadatos personalizados. Este tutorial muestra una solución completa
  y ejecutable.
og_image_alt: Create excel workbook illustration showing a saved XLSB file with custom
  metadata
og_title: Crear libro de Excel y establecer el nombre de la hoja de cálculo en C#
  – guía completa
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
title: Crear libro de Excel y establecer el nombre de la hoja de cálculo en C#
url: /es/net/excel-workbook/create-excel-workbook-and-set-worksheet-name-in-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Crear libro de Excel y establecer el nombre de la hoja de cálculo en C#

Si necesitas **crear libro de Excel** de forma programática, esta guía te muestra exactamente cómo. Aprenderás a establecer el nombre de la hoja de cálculo, agregar metadatos personalizados y guardar el archivo como un libro binario XLSB, todo en unos pocos pasos concisos.

Trabajar con archivos de Excel es un requisito común para informes, exportación de datos o generación automática de documentos. Este tutorial cubre todo lo que necesitas, desde la configuración del proyecto hasta el archivo guardado final, y utiliza la biblioteca Aspose.Cells porque maneja el formato XLSB sin requerir Microsoft Office en la máquina host.

## Requisitos previos

Antes de comenzar, asegúrate de tener:

* .NET 6.0 SDK o posterior (el código también funciona con .NET Framework 4.6+).  
* Un entorno de desarrollo como Visual Studio 2022 o VS Code.  
* El paquete NuGet **Aspose.Cells for .NET** (`Install-Package Aspose.Cells`).  
* Permiso de escritura en el directorio de salida que especificarás.

No se requiere configuración adicional; la biblioteca incluye todos los códecs necesarios para XLSB.

## Paso 1: Crear libro de Excel con Aspose.Cells

La primera operación es instanciar un objeto **Workbook**. Este objeto representa todo el archivo de Excel y te brinda acceso a su colección de hojas de cálculo.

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

Crear el libro de esta manera garantiza que el archivo esté **en memoria** y listo para modificaciones adicionales antes de escribirlo en disco.

## Paso 2: Establecer el nombre de la hoja de cálculo (set worksheet name)

Ahora que tienes una referencia a la hoja de cálculo, puedes **establecer el nombre de la hoja**. Dar un nombre significativo mejora la legibilidad cuando los usuarios abren el archivo más tarde.

```csharp
            // Step 2: Rename the default worksheet
            sheet.Name = "DataSheet";

            // Alternative: create a new worksheet with a specific name
            // Worksheet newSheet = workbook.Worksheets.Add("Summary");
```

La propiedad `Name` es la forma más directa de **nombrar la hoja de Excel**. Si necesitas **crear una hoja con nombre** más adelante, usa la sobrecarga `Add(string)` como se muestra en el comentario.

## Paso 3: Escribir metadatos personalizados (write custom metadata)

Los libros de Excel pueden almacenar pares clave‑valor arbitrarios llamados *propiedades de documento personalizadas*. Son útiles para rastrear IDs de informes, información del autor o cualquier otro contexto empresarial.

```csharp
            // Step 3: Add custom document properties to the workbook
            workbook.CustomDocumentProperties.Add("ReportId", 12345);
            workbook.CustomDocumentProperties.Add("GeneratedBy", "MyApp");
```

La colección `CustomDocumentProperties` se comporta como un diccionario. Cada entrada se persiste dentro del archivo XLSX/XLSB y puede ser leída por otras herramientas o en ejecuciones posteriores de tu aplicación.

## Paso 4: Guardar el libro en formato binario XLSB

Finalmente, persiste el libro en disco usando el método `Save`. El enumerado `SaveFormat.Xlsb` indica a Aspose.Cells que escriba un archivo binario XLSB, que es más compacto que el XLSX estándar.

```csharp
            // Step 4: Save the workbook as an XLSB file
            string outputPath = @"YOUR_DIRECTORY\output.xlsb";
            workbook.Save(outputPath, SaveFormat.Xlsb);

            Console.WriteLine($"Workbook saved successfully to {outputPath}");
        }
    }
}
```

Al ejecutar el programa, verás un mensaje en la consola que confirma la ubicación del archivo recién creado.

### Resultado esperado

* Un archivo llamado `output.xlsb` aparece en el directorio especificado.  
* Al abrir el archivo en Excel se muestra una sola hoja titulada **DataSheet**.  
* En **File → Info → Properties → Advanced Properties → Custom**, encontrarás las dos propiedades personalizadas (`ReportId` = 12345, `GeneratedBy` = MyApp).

![Create excel workbook illustration](image.png){.align-center alt="Ilustración de crear libro de Excel que muestra un archivo XLSB guardado con metadatos personalizados"}

## Variaciones comunes y casos límite

### Agregar varias hojas de cálculo con nombres específicos

Si tu informe necesita varias hojas, repite el método `Add`:

```csharp
Worksheet summary = workbook.Worksheets.Add("Summary");
Worksheet details = workbook.Worksheets.Add("Details");
```

### Manejo de archivos existentes

Intentar sobrescribir un archivo que está abierto en Excel lanza una `IOException`. Envuelve la llamada a `Save` en un bloque `try/catch` y cierra el archivo o elige un nuevo nombre.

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

### Configurar datos a nivel de hoja de cálculo

Para rellenar celdas, usa la colección `Cells` de una hoja de cálculo:

```csharp
sheet.Cells["A1"].PutValue("Hello, world!");
sheet.Cells["B2"].PutValue(2024);
```

### Configurar propiedades personalizadas a nivel de libro

Si necesitas metadatos que se apliquen a todo el libro (como se muestra en el Paso 3), sigue usando `workbook.CustomDocumentProperties`. No existe una colección de propiedades personalizadas a nivel de hoja de cálculo separada en Aspose.Cells.

## Consejos profesionales

* **Consejo de rendimiento:** Al crear libros grandes, desactiva el cálculo automático (`workbook.Settings.CalculateFormula = false`) hasta después de haber rellenado todos los datos.  
* **Consejo de memoria:** Para archivos XLSB muy grandes, considera usar APIs de streaming (`Workbook.CreateStream`) para evitar cargar todo el archivo en memoria.  
* **Consejo de compatibilidad:** XLSB es compatible con Excel 2007 y posteriores. Si necesitas soportar versiones más antiguas, cambia a `SaveFormat.Xlsx`.

## Conclusión

Ahora sabes cómo **crear libro de Excel**, **establecer el nombre de la hoja** y **escribir metadatos personalizados** usando Aspose.Cells en C#. La solución completa muestra un patrón limpio y reutilizable que puedes ampliar para informes de varias hojas, metadatos más ricos o formatos de salida alternativos como XLSX o CSV.

A continuación, podrías explorar:

* **poblar celdas con datos** (`sheet.Cells["A1"].PutValue("Hello")`);
* **aplicar estilo** (`Style style = workbook.CreateStyle(); style.Font.Color = System.Drawing.Color.Blue;`);
* **exportar a PDF** (`workbook.Save("report.pdf", SaveFormat.Pdf)`).

Estos temas se basan directamente en los conceptos cubiertos aquí y te ayudarán a crear soluciones de Excel robustas y automatizadas para cualquier aplicación .NET. ¡Feliz codificación!

## ¿Qué deberías aprender a continuación?

Los siguientes tutoriales cubren temas estrechamente relacionados que se basan en las técnicas demostradas en esta guía. Cada recurso incluye ejemplos de código completos y funcionales con explicaciones paso a paso para ayudarte a dominar características adicionales de la API y explorar enfoques de implementación alternativos en tus propios proyectos.

- [Crear libro de Excel – agregar propiedades personalizadas y guardar como XLSB](/cells/english/net/document-properties/create-excel-workbook-add-custom-properties-and-save-as-xlsb/)
- [Crear libro de Excel y escribir datos en C# – guía completa paso a paso](/cells/english/net/excel-workbook/create-excel-workbook-and-write-data-in-c-full-step-by-step/)
- [Crear libro de Excel y agregar fecha a la hoja de cálculo en C#](/cells/english/net/excel-workbook/create-excel-workbook-and-add-date-to-worksheet-in-c/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}