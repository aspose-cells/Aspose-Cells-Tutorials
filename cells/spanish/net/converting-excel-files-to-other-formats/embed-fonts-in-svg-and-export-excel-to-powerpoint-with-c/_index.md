---
category: general
date: 2026-11-28
description: Incruste fuentes en SVG usando Aspose.Cells para .NET y aprenda cómo
  exportar Excel a PowerPoint, guardar el libro de trabajo como SVG y poblar Excel
  desde JSON en C#.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- embed fonts in svg
- export excel to powerpoint
- save workbook as svg
- populate excel from json
language: es
lastmod: 2026-11-28
og_description: Incruste fuentes en SVG con Aspose.Cells para .NET, luego exporte
  Excel a PowerPoint, guarde el libro de trabajo como SVG y rellene Excel desde JSON
  usando C#.
og_image_alt: Screenshot showing an SVG file with embedded fonts generated from a
  C# workbook
og_title: Incrustar fuentes en SVG y exportar Excel a PowerPoint – Guía de C#
schemas:
- author: Aspose
  dateModified: '2026-11-28'
  description: Embed fonts in SVG using Aspose.Cells for .NET and learn how to export
    Excel to PowerPoint, save workbook as SVG, and populate Excel from JSON in C#.
  headline: Embed fonts in SVG and export Excel to PowerPoint with C#
  type: TechArticle
- description: Embed fonts in SVG using Aspose.Cells for .NET and learn how to export
    Excel to PowerPoint, save workbook as SVG, and populate Excel from JSON in C#.
  name: Embed fonts in SVG and export Excel to PowerPoint with C#
  steps:
  - name: Step‑by‑step implementation
    text: '```csharp using Aspose.Cells; using Aspose.Cells.Rendering;'
  - name: Code example
    text: '```csharp using Aspose.Cells;'
  - name: Step‑by‑step implementation
    text: '```csharp using Aspose.Cells; using Aspose.Cells.Export;'
  - name: Full walkthrough
    text: '```csharp using Aspose.Cells; using Aspose.Cells.SmartMarkers;'
  type: HowTo
tags:
- Aspose.Cells
- C#
- Excel automation
title: Incrustar fuentes en SVG y exportar Excel a PowerPoint con C#
url: /es/net/converting-excel-files-to-other-formats/embed-fonts-in-svg-and-export-excel-to-powerpoint-with-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Incrustar fuentes en SVG y exportar Excel a PowerPoint con C#

Si necesitas **incrustar fuentes en SVG** mientras trabajas con archivos Excel en C#, esta guía te muestra una solución completa, de extremo a extremo. También aprenderás a **exportar Excel a PowerPoint**, **guardar el libro como SVG** y **poblar Excel desde JSON** usando Aspose.Cells para .NET.

Estos escenarios son comunes al crear paneles de informes, generar gráficos imprimibles o automatizar presentaciones basadas en datos. Al final del tutorial tendrás cuatro ejemplos de código ejecutables que podrás incorporar a cualquier proyecto .NET.

## Requisitos previos

- .NET 6.0 o posterior (el código también funciona con .NET Framework 4.7+)
- Paquete NuGet Aspose.Cells for .NET (`Install-Package Aspose.Cells`)
- Familiaridad básica con C# y la sintaxis JSON
- Un IDE como Visual Studio 2022 (cualquier editor que soporte archivos .cs funciona)

---

![Ejemplo de incrustar fuentes en SVG](/images/embed-fonts-svg.png){: .align-center }

*La imagen anterior muestra un archivo SVG que contiene datos de fuentes incrustadas, garantizando que el texto se renderice correctamente en cualquier dispositivo.*

## 1. Incrustar fuentes en SVG con Aspose.Cells

Incrustar fuentes garantiza que el SVG que generes se vea idéntico en todos los navegadores, incluso cuando la máquina de destino no tenga la tipografía original. Aspose.Cells ofrece dos propiedades en `SvgSaveOptions` para lograrlo:

- `EmbedFonts` – incluye los archivos de fuente dentro del SVG.
- `FontVariationSelectors` – añade soporte para selectores de variación Unicode (útil para scripts complejos).

### Implementación paso a paso

```csharp
using Aspose.Cells;
using Aspose.Cells.Rendering;

// 1️⃣ Create a workbook (or load an existing one)
Workbook workbook = new Workbook();               // starts with a blank workbook
Worksheet sheet = workbook.Worksheets[0];
sheet.Cells["A1"].PutValue("Hello, world!");

// 2️⃣ Configure SVG save options to embed fonts
SvgSaveOptions svgOptions = new SvgSaveOptions
{
    EmbedFonts = true,                     // embed the font data
    FontVariationSelectors = true         // enable variation selector support (v25.9)
};

// 3️⃣ Save the workbook as an SVG file
string svgPath = @"C:\Temp\EmbeddedFont.svg";
workbook.Save(svgPath, svgOptions);
```

**Por qué funciona:**  
`EmbedFonts` copia los archivos de fuente referenciados por el libro de trabajo dentro de la sección `<defs>` del SVG. Cuando un navegador carga el archivo, lee las definiciones `<font-face>` incrustadas y renderiza el texto exactamente como aparece en Excel. `FontVariationSelectors` asegura que los caracteres que requieren selectores de variación Unicode (p. ej., emojis o ciertos scripts asiáticos) se conserven.

**Problemas comunes**

- El libro de trabajo de origen debe usar una fuente que esté instalada en la máquina que ejecuta el código; de lo contrario Aspose no podrá incrustarla.
- Los archivos de fuente grandes aumentan el tamaño del SVG. Usa solo las fuentes que realmente necesites.

---

## 2. Guardar el libro como SVG (sin incrustar fuentes)

A veces solo necesitas un SVG ligero y estás dispuesto a depender de las fuentes instaladas en el visor. La misma clase `SvgSaveOptions` te permite desactivar la incrustación.

### Ejemplo de código

```csharp
using Aspose.Cells;

Workbook wb = new Workbook(@"C:\Data\Sample.xlsx");

// Disable font embedding for a smaller file
SvgSaveOptions opts = new SvgSaveOptions
{
    EmbedFonts = false,
    FontVariationSelectors = false
};

wb.Save(@"C:\Output\Sample.svg", opts);
```

**Resultado:** El `Sample.svg` generado contiene elementos de texto simples que hacen referencia a los nombres de familia de fuentes originales. Si el visor no tiene esas fuentes, el texto se sustituirá por la fuente predeterminada del sistema.

---

## 3. Exportar Excel a PowerPoint manteniendo los objetos OLE editables

Las presentaciones de PowerPoint a menudo necesitan incrustar gráficos, tablas u otros objetos OLE que permanezcan editables después de la exportación. `PresentationExportOptions` de Aspose.Cells proporciona un único interruptor para preservar el contenido OLE.

### Implementación paso a paso

```csharp
using Aspose.Cells;
using Aspose.Cells.Export;

// Load a workbook that contains an OLE object (e.g., an embedded Word document)
Workbook wb = new Workbook(@"C:\Data\OleObject.xlsx");

// Configure export options to retain OLE objects
PresentationExportOptions pptOptions = new PresentationExportOptions
{
    ExportOleObjects = true   // keep OLE objects editable in the PPTX
};

// Save as PowerPoint presentation
wb.Save(@"C:\Output\ExcelToPpt.pptx", SaveFormat.Pptx, pptOptions);
```

**Explicación:**  
Cuando `ExportOleObjects` es `true`, cada objeto OLE de la hoja de cálculo se convierte en una forma nativa de PowerPoint que conserva el archivo incrustado original. Los usuarios pueden hacer doble clic en la forma dentro de PowerPoint para abrir el contenido OLE en su aplicación de origen (Word, Excel, etc.) y editarlo directamente.

**Consejos**

- Verifica que el visor de PowerPoint de destino admita la edición de OLE (PowerPoint de escritorio lo hace; algunos visores en línea pueden no hacerlo).
- Los objetos OLE grandes aumentan el tamaño del PPTX; considera comprimir las imágenes antes de incrustarlas.

---

## 4. Poblar Excel desde JSON usando Smart Marker (maestro‑detalle)

Smart Marker te permite combinar datos JSON, XML o DataTable en una plantilla Excel sin escribir código de bucle. La opción `RepeatWorksheet` crea una nueva hoja de cálculo para cada registro maestro, lo que es perfecto para informes maestro‑detalle como pedidos con líneas de artículo.

### Recorrido completo

```csharp
using Aspose.Cells;
using Aspose.Cells.SmartMarkers;

// 1️⃣ Sample JSON representing master records with detail lines
string json = @"
[
  {
    ""OrderId"": 1,
    ""Customer"": ""Acme Corp"",
    ""Lines"": [
      { ""Item"": ""Widget A"", ""Qty"": 2, ""Price"": 9.99 },
      { ""Item"": ""Widget B"", ""Qty"": 1, ""Price"": 19.99 }
    ]
  },
  {
    ""OrderId"": 2,
    ""Customer"": ""Beta Ltd"",
    ""Lines"": [
      { ""Item"": ""Gadget C"", ""Qty"": 5, ""Price"": 4.99 }
    ]
  }
]";

// 2️⃣ Load the Excel template that contains Smart Marker tags
// Example tags in TemplateSheet.xlsx:
//   ${OrderId}   ${Customer}
//   ${Lines.Item}   ${Lines.Qty}   ${Lines.Price}
SmartMarkerProcessor sm = new SmartMarkerProcessor(new Workbook(@"C:\Templates\TemplateSheet.xlsx"));

// Enable worksheet repetition for each master record
sm.Options.RepeatWorksheet = true;

// 3️⃣ Process the JSON and generate the result workbook
sm.Process(json);

// 4️⃣ Save the populated workbook
sm.Workbook.Save(@"C:\Output\MasterDetailResult.xlsx");
```

**Cómo funciona:**  
Smart Marker escanea la plantilla en busca de marcadores rodeados por `${}`. Cuando `RepeatWorksheet` es `true`, el procesador clona la hoja de plantilla para cada objeto JSON de nivel superior (cada pedido). Dentro de cada hoja clonada, el arreglo `Lines` se expande en una tabla, creando un diseño clásico maestro‑detalle.

**Casos límite a considerar**

- Si la estructura JSON contiene valores nulos, Smart Marker escribe celdas vacías; puedes personalizar este comportamiento con `sm.Options.NullValue`.
- Las cargas JSON grandes pueden generar un alto consumo de memoria; considera transmitir los datos o procesarlos por lotes.

---

## 5. Integrar todo – un proyecto de ejemplo completo

A continuación se muestra una aplicación de consola mínima que demuestra los cuatro escenarios en un solo ejecutable. Puedes ejecutarla después de ajustar las rutas de archivo.



## ¿Qué deberías aprender a continuación?

Los siguientes tutoriales cubren temas estrechamente relacionados que amplían las técnicas demostradas en esta guía. Cada recurso incluye ejemplos de código completos y explicaciones paso a paso para ayudarte a dominar funciones adicionales de la API y explorar enfoques de implementación alternativos en tus propios proyectos.

- [Cómo incrustar fuentes en SVG al convertir archivos Excel a SVG y PowerPoint](/cells/english/net/converting-excel-files-to-other-formats/how-to-embed-fonts-in-svg-when-converting-excel-files-to-svg/)
- [Guardar libro de Excel como PDF con fuentes personalizadas usando Aspose.Cells para .NET](/cells/english/net/workbook-operations/save-excel-workbook-pdf-custom-fonts-aspose-cells-net/)
- [Incrustar fuentes en HTML – Exportar libro de Excel a HTML con Aspose.Cells](/cells/english/net/exporting-excel-to-html-with-advanced-options/embed-fonts-in-html-export-excel-workbook-to-html-with-aspos/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}