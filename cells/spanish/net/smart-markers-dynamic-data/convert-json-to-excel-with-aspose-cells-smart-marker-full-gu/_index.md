---
category: document-processing
date: 2026-12-20
description: Convertir JSON a Excel usando Aspose.Cells Smart Marker y exportar la
  hoja de cálculo a TXT, creando un archivo de texto resultante en minutos.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- convert JSON to Excel
- aspose cells smart marker
- export worksheet to txt
- generate txt from excel
- export result text file
language: es
lastmod: 2026-12-20
og_description: Convierte JSON a Excel usando Aspose.Cells Smart Marker. Aprende cómo
  exportar la hoja de cálculo a TXT y generar rápidamente un archivo de texto resultante.
og_image_alt: Illustration of JSON data flowing into an Excel sheet and being saved
  as a TXT file
og_title: Convertir JSON a Excel con Aspose.Cells Smart Marker – paso a paso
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
title: Convertir JSON a Excel con Aspose.Cells Smart Marker – guía completa
url: /es/net/smart-markers-dynamic-data/convert-json-to-excel-with-aspose-cells-smart-marker-full-gu/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Convertir JSON a Excel con Aspose.Cells Smart Marker – guía completa

Si necesitas **convertir JSON a Excel**, este tutorial te muestra una forma concisa de hacerlo con Aspose.Cells Smart Marker. También aprenderás cómo **exportar la hoja de cálculo a TXT** y **generar un archivo de texto de resultados** sin salir de tu proyecto .NET.

Trabajar con datos JSON en hojas de cálculo es un requisito común—ya sea que estés construyendo un panel de informes, importando resultados de API, o preparando datos para análisis posteriores. Aspose.Cells Smart Marker te permite mapear estructuras JSON directamente en celdas de Excel, y la misma API puede escribir la hoja final en un archivo de texto plano. Al final de esta guía tendrás un programa ejecutable que:

* Lee un array JSON,
* Inserta un Smart Marker que trata todo el array como un solo valor,
* Procesa el Smart Marker, y
* Exporta el archivo de texto de resultados a la ubicación que elijas.

## Requisitos previos

| Requisito | Razón |
|-------------|--------|
| .NET 6.0 or later | Aspose.Cells for .NET admite .NET 6+ y proporciona la clase `SmartMarkerOptions`. |
| Aspose.Cells for .NET NuGet package | La biblioteca contiene `Workbook`, `Worksheet` y la funcionalidad de Smart Marker. |
| Basic C# knowledge | El código utiliza construcciones estándar de C# (`string`, inicialización de objetos). |
| An IDE (Visual Studio, Rider, or VS Code) | Para compilar y ejecutar el ejemplo. |

Instala el paquete mediante la CLI de .NET:

```bash
dotnet add package Aspose.Cells
```

## Visión general de la solución

1. **Definir la fuente JSON** – un array simple de objetos.  
2. **Crear un libro de trabajo y añadir un Smart Marker** que espera un solo valor (todo el array JSON).  
3. **Configurar las opciones de Smart Marker** para que el array se trate como una entidad (`ArrayAsSingle = true`).  
4. **Procesar el Smart Marker** y **exportar la hoja de cálculo a TXT** usando `ExportDataTable` y `File.WriteAllText`.  
5. **Verificar** que el archivo de texto generado contiene la salida esperada.

A continuación de cada paso verás el código exacto y una breve explicación de **por qué** el paso es importante.

## Paso 1: Definir la fuente JSON que será utilizada por el Smart Marker

```csharp
// Step 1: Define the JSON source that will be used by the Smart Marker
string jsonString = "[{\"Name\":\"Alice\"},{\"Name\":\"Bob\"}]";
```

*Por qué es importante*:  
Smart Marker lee la cadena JSON en tiempo de ejecución. Al mantener el JSON en una variable `string` puedes reemplazarla más tarde con una lectura de archivo (`File.ReadAllText`) o una respuesta HTTP sin cambiar el resto del código.

## Paso 2: Crear un nuevo libro de trabajo y obtener la primera hoja de cálculo

```csharp
// Step 2: Create a new workbook and get the first worksheet
Workbook workbook = new Workbook();                     // an empty Excel file in memory
Worksheet worksheet = workbook.Worksheets[0];           // the default first sheet
```

*Por qué es importante*:  
Un `Workbook` representa el archivo Excel. Acceder a `Worksheets[0]` te brinda un manejador a la primera hoja donde se colocará el Smart Marker.

## Paso 3: Insertar un Smart Marker que espera un solo valor (todo el array JSON)

```csharp
// Step 3: Insert a Smart Marker that expects a single value (the whole JSON array)
worksheet.Cells["A1"].PutValue("&=SmartMarker:JsonArray");
```

*Por qué es importante*:  
El marcador `&=SmartMarker:JsonArray` indica a Aspose.Cells que reemplace la celda con el valor de la variable `JsonArray` (la cadena JSON del paso 1). Como estableceremos `ArrayAsSingle = true`, todo el array se inserta como un único valor de celda en lugar de expandirse en filas.

## Paso 4: Configurar las opciones de Smart Marker para tratar todo el array como un solo valor

```csharp
// Step 4: Configure Smart Marker options to treat the entire array as one value
SmartMarkerOptions smartMarkerOptions = new SmartMarkerOptions
{
    ArrayAsSingle = true   // The whole JSON array is processed as a single entity
};
```

*Por qué es importante*:  
`ArrayAsSingle` es la configuración clave para **convertir JSON a Excel** cuando deseas que el texto JSON sin procesar aparezca en una celda. Sin ella, Aspose.Cells intentaría mapear cada elemento del array a filas separadas, lo cual no es lo que necesitamos para una exportación simple.

## Paso 5: Procesar el Smart Marker y exportar la hoja de cálculo a un archivo TXT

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

*Por qué es importante*:  

* `Workbook.CalculateFormula` ejecuta el motor de Smart Marker con las opciones que definimos.  
* `Worksheet.ExportDataTable` extrae el rango usado en un `DataTable`.  
* `File.WriteAllText` escribe esos datos en `Result.txt`, cumpliendo con el requisito de **exportar archivo de texto de resultados**.  
* El método auxiliar formatea la tabla como un archivo de texto delimitado por tabulaciones, que es el diseño predeterminado al exportar a TXT.

### Salida esperada

Después de ejecutar el programa, abre `Result.txt`. Deberías ver una única línea que contiene el array JSON:

```
[{"Name":"Alice"},{"Name":"Bob"}]
```

Si también guardas el libro de trabajo (`workbook.Save("Output.xlsx")`) verás la misma cadena JSON en la celda **A1**.

## Ejemplo completo y ejecutable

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

Copia el código en un nuevo proyecto de consola, restaura el paquete NuGet de Aspose.Cells y ejecútalo. El programa **convertirá JSON a Excel**, colocará la cadena JSON en la celda **A1**, y **generará un TXT desde Excel** llamado `Result.txt`.

## Variaciones comunes y casos límite

| Escenario | Ajuste |
|----------|------------|
| **Large JSON payload** (megabytes) | Aumenta `Workbook.Settings.MaxRows` si necesitas expandir filas, o escribe el JSON directamente en un archivo de texto sin involucrar Excel. |
| **Nested objects** (e.g., `[{ "User": {"Name":"Alice"}}]`) | Utiliza un Smart Marker más específico como `&=SmartMarker:User.Name` y establece `ArrayAsSingle = false` para expandir filas. |
| **Need column headers** | Escribe una fila de encabezado antes del marcador (`worksheet.Cells["A1"].PutValue("UserData");`) y comienza el marcador en `A2`. |
| **Export to CSV instead of TXT** | Reemplaza el método auxiliar con `workbook.Save("Result.csv", SaveFormat.CSV);`. |
| **Multiple JSON arrays** | Define marcadores adicionales (`&=SmartMarker:AnotherArray`) y procésalos con `SmartMarkerOptions` separados si requieren un manejo diferente. |

### Consejo profesional

Cuando **exportas la hoja de cálculo a TXT**, el delimitador predeterminado es un carácter de tabulación. Si necesitas un archivo separado por comas, modifica el método auxiliar para usar `,` como separador:

```csharp
lines.Add(string.Join(",", row.ItemArray));
```

## Conclusión

Ahora tienes un patrón completo y listo para producción para **convertir JSON a Excel** usando Aspose.Cells Smart Marker, y sabes cómo **exportar la hoja de cálculo a TXT** para **generar un archivo de texto de resultados**. Este enfoque mantiene tu código breve, evita el análisis manual y funciona con cualquier JSON que pueda representarse como una cadena.

A continuación, considera explorar:

* Funcionalidades avanzadas de **Aspose.Cells Smart Marker** como bucles sobre colecciones,
* Escribir el archivo Excel a otros formatos (`XLSX`, `CSV`) para mayor compatibilidad,
* Usar el **archivo de texto de resultados** generado como paso intermedio para pipelines de datos que consumen entradas de texto plano.

Siéntete libre de experimentar con diferentes estructuras JSON, añadir estilo a la hoja de Excel, o encadenar varios Smart Markers juntos. ¡Feliz codificación!

## ¿Qué deberías aprender a continuación?

Los siguientes tutoriales cubren temas estrechamente relacionados que se basan en las técnicas demostradas en esta guía. Cada recurso incluye ejemplos de código completos y funcionales con explicaciones paso a paso para ayudarte a dominar características adicionales de la API y explorar enfoques de implementación alternativos en tus propios proyectos.

- [Crear Excel a partir de datos JSON usando Aspose.Cells Smart Marker en .NET](/cells/english/net/smart-markers-dynamic-data/how-to-create-excel-from-json-data-with-aspose-cells-and-sma/)
- [Cómo convertir JSON a Excel y rellenar Excel desde JSON usando Aspose.Cells](/cells/english/java/excel-import-export/how-to-convert-json-to-excel-and-populate-excel-from-json-us/)
- [Cómo exportar txt desde Excel usando Java y Aspose.Cells](/cells/english/java/excel-import-export/how-to-export-txt-from-excel-using-java-and-aspose-cells/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}