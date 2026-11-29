---
category: general
date: 2026-11-28
description: Aprende cómo eliminar el autofiltro de una tabla, copiar un rango a un
  libro de trabajo, exportar gráficos a PowerPoint y guardar el libro de trabajo como
  pptx con ejemplos de código completos.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- remove autofilter from table
- copy range to workbook
- export charts to powerpoint
- save workbook as pptx
language: es
lastmod: 2026-11-28
og_description: Eliminar el autofiltro de la tabla, copiar el rango al libro de trabajo,
  exportar los gráficos a PowerPoint y guardar el libro de trabajo como pptx con código
  C# claro y ejecutable.
og_image_alt: Code editor showing removal of autofilter from table in a C# Aspose.Cells
  project
og_title: Eliminar el autofiltro de la tabla y de las exportaciones del libro maestro
  en C#
schemas:
- author: Aspose
  dateModified: '2026-11-28'
  description: Learn how to remove autofilter from table, copy range to workbook,
    export charts to Powerpoint, and save workbook as pptx with full code examples.
  headline: How to remove autofilter from table and handle advanced workbook tasks
    in C#
  type: TechArticle
tags:
- Aspose.Cells
- C#
- Excel automation
title: Cómo eliminar el autofiltro de una tabla y manejar tareas avanzadas de libro
  de trabajo en C#
url: /es/net/advanced-features/how-to-remove-autofilter-from-table-and-handle-advanced-work/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Cómo eliminar el autofiltro de una tabla y manejar tareas avanzadas de libros de trabajo en C#

Si necesita **eliminar autofiltro de tabla** en un archivo de Excel, esta guía muestra los pasos exactos usando Aspose.Cells para .NET. También verá cómo **copiar rango a libro de trabajo**, **exportar gráficos a PowerPoint** y **guardar el libro de trabajo como pptx** manteniendo las formas editables. El código completo y ejecutable está incluido para que pueda insertarlo en su proyecto y ver los resultados de inmediato.

Trabajar con Excel programáticamente a menudo implica múltiples acciones relacionadas: tablas dinámicas, gráficos y procesamiento de SmartMarker. Este tutorial cubre cuatro escenarios comunes, explica por qué cada paso es importante y destaca casos límite que podría encontrar en flujos de automatización del mundo real.

## Requisitos previos

- .NET 6.0 o posterior (el código también funciona con .NET Framework 4.7+)
- Aspose.Cells para .NET (versión 25.11 o más reciente para usar `ExportEditableTextBoxes`)
- Familiaridad básica con C# y Visual Studio o su IDE preferido
- Libros de trabajo de ejemplo ubicados en una carpeta que controle (reemplazar `YOUR_DIRECTORY` con su ruta real)

---

## Cómo eliminar el autofiltro de una tabla

La primera tarea es borrar el AutoFilter que un usuario pudo haber aplicado a una tabla de Excel. Eliminarlo garantiza que los procesos posteriores (p. ej., exportación de datos o SmartMarker) trabajen con el conjunto de datos completo.

```csharp
using Aspose.Cells;

// Load the workbook that contains the table
Workbook wb = new Workbook("YOUR_DIRECTORY/ChartAndShapes.xlsx");

// Access the first worksheet and its first table
Worksheet ws = wb.Worksheets[0];
Table table = ws.Tables[0];

// Clear the AutoFilter by setting the property to null
table.AutoFilter = null;

// Save the workbook (optional, to verify the change)
wb.Save("YOUR_DIRECTORY/NoAutoFilter.xlsx");
```

**Por qué esto funciona:**  
`Table.AutoFilter` contiene la definición del filtro. Asignarle `null` elimina el filtro por completo, no solo las filas visibles. La estructura de la tabla permanece intacta, por lo que cualquier fórmula o referencia sigue funcionando.

**Trampa común:**  
Si llama a `table.AutoFilter.Clear()` en lugar de asignar la propiedad a `null`, la interfaz del filtro desaparece pero el objeto de filtro subyacente persiste, lo que aún puede afectar operaciones posteriores. Siempre asigne `null` para eliminarlo completamente.

---

## Cómo copiar un rango a un libro de trabajo manteniendo una tabla dinámica

Copiar un rango que contiene una tabla dinámica puede ser complicado porque la caché de la tabla dinámica debe permanecer vinculada a los datos de origen. Aspose.Cells lo gestiona con una única llamada a `CopyRange` que mantiene la integridad de la tabla dinámica.

```csharp
using Aspose.Cells;

// Load the source workbook that holds the pivot table
Workbook srcWb = new Workbook("YOUR_DIRECTORY/Source.xlsx");

// Define the range that includes the pivot table (e.g., A1:G20)
Worksheet srcSheet = srcWb.Worksheets[0];
Range srcRange = srcSheet.Cells.CreateRange("A1:G20");

// Create a fresh workbook for the destination
Workbook dstWb = new Workbook();
Worksheet dstSheet = dstWb.Worksheets[0];

// Copy the range; the last parameter 'true' copies all objects, including the pivot
dstSheet.Cells.CopyRange(srcRange, 0, 0, true);

// Save the destination workbook
dstWb.Save("YOUR_DIRECTORY/CopyWithPivot.xlsx");
```

**Por qué el indicador `true` es importante:**  
Cuando `CopyRange` recibe `true` para `copyStyle`, también copia objetos incrustados como tablas dinámicas, gráficos e imágenes. Omitirlo crearía una copia estática sin la funcionalidad de tabla dinámica.

**Caso límite:**  
Si el libro de trabajo de origen utiliza conexiones de datos externas para la tabla dinámica, asegúrese de que el destino tenga acceso a la misma fuente de datos; de lo contrario la tabla dinámica mostrará errores `#REF!`.

---

## Cómo exportar gráficos a PowerPoint y mantener las formas editables

Exportar una hoja de cálculo que contiene gráficos, cuadros de texto u otras formas a PowerPoint se puede hacer en una sola llamada. Configurar `ExportEditableTextBoxes` hace que el PPTX resultante sea editable, lo cual es esencial para ajustes de diseño posteriores.

```csharp
using Aspose.Cells;
using Aspose.Cells.Rendering;

// Load the workbook with charts and shapes
Workbook wb = new Workbook("YOUR_DIRECTORY/ChartAndShapes.xlsx");

// Configure export options to keep text boxes editable (available from v25.11)
PresentationExportOptions pptOptions = new PresentationExportOptions
{
    ExportEditableTextBoxes = true
};

// Export the first worksheet as an editable PowerPoint file
wb.Save("YOUR_DIRECTORY/EditableShapes.pptx", SaveFormat.Pptx, pptOptions);
```

**Por qué necesita `ExportEditableTextBoxes`:**  
Por defecto, Aspose.Cells convierte los cuadros de texto en imágenes, lo que bloquea el contenido. Habilitar la bandera preserva los objetos de dibujo originales de Office, permitiendo que los usuarios finales editen el texto directamente en PowerPoint.

**Consejo:**  
Si tiene varias hojas de cálculo para exportar, recorra `wb.Worksheets` y llame a `Save` con un nombre de archivo único para cada hoja.

---

## Cómo guardar un libro de trabajo como pptx con fidelidad completa

Guardar un libro de trabajo completo como archivo PPTX es útil para presentaciones rápidas. El mismo objeto `PresentationExportOptions` usado para formas editables también controla la fidelidad general de la conversión.

```csharp
using Aspose.Cells;
using Aspose.Cells.Rendering;

// Load the source workbook
Workbook wb = new Workbook("YOUR_DIRECTORY/ChartAndShapes.xlsx");

// Use the same options to keep shapes editable
PresentationExportOptions options = new PresentationExportOptions
{
    ExportEditableTextBoxes = true
};

// Save the workbook as PPTX (each worksheet becomes a slide)
wb.Save("YOUR_DIRECTORY/WorkbookAsPresentation.pptx", SaveFormat.Pptx, options);
```

**Resultado:**  
Cada hoja de cálculo aparece como una diapositiva individual. Los gráficos, tablas y formas conservan su formato original, y cualquier cuadro de texto sigue siendo editable gracias a `ExportEditableTextBoxes`.

**Cuándo usar esto:**  
- Crear presentaciones de diapositivas a partir de modelos financieros automáticamente  
- Generar presentaciones de informes sin copiar‑pegar manualmente  

---

## Bonus: Smart Marker – exportar una matriz JSON como valor de una sola celda

A veces necesita incrustar una carga JSON directamente en una celda para procesamiento posterior. La nueva bandera `ArrayAsSingle` trata una matriz JSON completa como un solo valor de celda en lugar de expandirla en varias filas.

```csharp
using Aspose.Cells;
using Aspose.Cells.SmartMarker;

// Prepare JSON data (array of objects)
string json = "[{'Name':'John','Age':30},{'Name':'Anna','Age':28}]";

// Create a new workbook that will host the result
Workbook smartWb = new Workbook();
Worksheet smartSheet = smartWb.Worksheets[0];

// Initialise the SmartMarker processor
SmartMarkerProcessor smProcessor = new SmartMarkerProcessor(smartWb)
{
    Options = { ArrayAsSingle = true }   // Treat the whole array as one cell
};

// Process a template workbook (you can create a template with a Smart Marker placeholder)
smProcessor.Process("YOUR_DIRECTORY/Template.xlsx", json);

// Save the processed workbook
smartWb.Save("YOUR_DIRECTORY/SmartMarkerResult.xlsx");
```

**Por qué `ArrayAsSingle` es útil:**  
Sin esta bandera, Aspose.Cells expandiría la matriz JSON en varias filas, lo que puede no ser deseado cuando solo necesita la cadena JSON cruda para llamadas a API o registro.

**Verificación:**  
Abra `SmartMarkerResult.xlsx` y verá la cadena JSON mostrada en la celda donde se colocó el marcador de posición de Smart Marker.

---

## Resultado esperado y verificación

| Paso | Archivo esperado | Qué verificar |
|------|------------------|----------------|
| Eliminar autofiltro | `NoAutoFilter.xlsx` | No hay menús desplegables de filtro en la tabla; todas las filas visibles |
| Copiar rango | `CopyWithPivot.xlsx` | La tabla dinámica funciona y refleja los mismos datos de origen |
| Exportar gráficos | `EditableShapes.pptx` | Abrir en PowerPoint → los cuadros de texto son seleccionables y editables |
| Guardar como PPTX | `WorkbookAsPresentation.pptx` | Cada hoja aparece como una diapositiva; los gráficos conservan el formato |
| Smart Marker | `SmartMarkerResult.xlsx` | La celda contiene la cadena completa de la matriz JSON |

---

## Conclusión

Ahora sabe cómo **eliminar autofiltro de tabla**, **copiar rango a libro de trabajo**, **exportar gráficos a PowerPoint** y **guardar el libro de trabajo como pptx** usando Aspose.Cells para .NET. Estos fragmentos cubren los casos límite más comunes—preservar tablas dinámicas, mantener los cuadros de texto editables y manejar matrices JSON como valores de una sola celda—para que pueda integrarlos en flujos de automatización más grandes con confianza.

**Próximos pasos**

- Explore opciones adicionales de `PresentationExportOptions` como `ExportChartAsImage` si necesita gráficos rasterizados.  
- Combine la lógica de `copy range` con `SmartMarker` para generar informes con plantillas que incluyan tablas dinámicas.  
- Experimente con las sobrecargas de `Workbook.Save` para exportar directamente a PDF o HTML para informes multi‑formato.  

¡Siéntase libre de adaptar las rutas, índices de hojas y cargas JSON para que coincidan con su entorno. ¡Feliz codificación!

## ¿Qué deberías aprender a continuación?

Los siguientes tutoriales cubren temas estrechamente relacionados que amplían las técnicas demostradas en esta guía. Cada recurso incluye ejemplos de código completos y funcionales con explicaciones paso a paso para ayudarle a dominar funciones adicionales de la API y explorar enfoques de implementación alternativos en sus propios proyectos.

- [Cómo eliminar autofiltro de tabla en Excel usando Java](/cells/english/java/spreadsheet-automation/how-to-remove-autofilter-from-table-in-excel-using-java/)
- [Cómo copiar rango de Excel y exportarlo a PowerPoint usando Java](/cells/english/java/integration-interoperability/how-to-copy-range-from-excel-and-export-it-to-powerpoint-usi/)
- [Cómo guardar PPTX desde Excel – Guía completa para exportar hoja de Excel a PowerPoint](/cells/english/java/integration-interoperability/how-to-save-pptx-from-excel-complete-guide-to-export-excel-s/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}