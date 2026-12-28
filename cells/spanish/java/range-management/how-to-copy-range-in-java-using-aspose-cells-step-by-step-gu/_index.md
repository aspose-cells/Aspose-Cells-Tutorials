---
category: general
date: 2026-12-28
description: Cómo copiar un rango en Java con Aspose.Cells. Aprende a exportar celdas
  seleccionadas, copiar celdas de Excel y duplicar datos de hoja de cálculo entre
  libros.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to copy range
- export selected cells
- copy excel cells
- copy range between workbooks
- duplicate worksheet data
language: es
lastmod: 2026-12-28
og_description: Cómo copiar un rango en Java con Aspose.Cells. Esta guía le muestra
  cómo exportar celdas seleccionadas, copiar celdas de Excel y duplicar datos de hoja
  de cálculo entre libros.
og_image_alt: Screenshot of Java code that copies a range of cells between Excel workbooks
og_title: Cómo copiar un rango en Java – tutorial completo de Aspose.Cells
schemas:
- author: Aspose
  dateModified: '2026-12-28'
  description: How to copy range in Java with Aspose.Cells. Learn to export selected
    cells, copy excel cells, and duplicate worksheet data between workbooks.
  headline: How to copy range in Java using Aspose.Cells – step‑by‑step guide
  type: TechArticle
- description: How to copy range in Java with Aspose.Cells. Learn to export selected
    cells, copy excel cells, and duplicate worksheet data between workbooks.
  name: How to copy range in Java using Aspose.Cells – step‑by‑step guide
  steps:
  - name: Load the source workbook
    text: '```java import com.aspose.cells.*;'
  - name: Define the range you want to export selected cells
    text: '```java private static Range getSourceRange(Workbook source, String address)
      { // Access the first worksheet (index 0) – adjust if you need a different sheet.
      Worksheet sheet = source.getWorksheets().get(0); // Create a Range object that
      covers the address you specify. return sheet.getCells().create'
  - name: Copy the range to a new workbook
    text: '```java private static Workbook copyRangeToNewWorkbook(Range sourceRange)
      throws Exception { // Create an empty workbook that will receive the copied
      data. Workbook dest = new Workbook(); // Add a new worksheet named "Copy". The
      default sheet can be removed if you prefer. Worksheet destSheet = dest.'
  - name: Save the destination workbook
    text: '```java private static void saveDestination(Workbook dest, String outPath)
      throws Exception { // Saves the workbook in XLSX format. You can change the
      format by using a different extension. dest.save(outPath); } ```'
  - name: Full working example
    text: 'Putting the pieces together yields a concise program that demonstrates
      **copy range between workbooks**:'
  - name: Copying merged cells
    text: Merged cells are part of the range metadata. The `copyRange` call automatically
      reproduces the merge information. If you later need to unmerge them, call `destSheet.getCells().unmerge()`
      on the relevant area.
  - name: Preserving conditional formatting
    text: Conditional formatting rules attached to the source range travel with the
      copy operation. No extra code is required, but be aware that rules referencing
      external ranges may need adjustment after the copy.
  - name: Working with large files
    text: 'When copying ranges from workbooks larger than 100 MB, consider enabling
      **memory‑optimized loading**:'
  - name: Copying between different file formats
    text: Aspose.Cells supports XLS, XLSX, CSV, and ODS. The same code works; just
      change the file extensions in the `save` call. For CSV output, use `dest.save("out.csv",
      SaveFormat.CSV);`.
  type: HowTo
- questions:
  - answer: '`copyRange` works on a single worksheet at a time. To copy across sheets,
      repeat the process for each sheet and adjust the destination address accordingly.'
    question: Can I copy a range that spans multiple worksheets?
  - answer: The `copyRange` method overwrites any existing cells in the target area.
      If you need to preserve existing data, choose a destination address that does
      not intersect with populated cells.
    question: What if the destination workbook already contains data?
  - answer: 'Charts are not copied by `copyRange`. To duplicate charts, you must copy
      the entire worksheet (`sourceWorksheet.copy(destinationWorksheet)`) or recreate
      the chart programmatically. ## Recap You now know **how to copy range** in Java
      with Aspose.Cells, how to **export selected cells**, how to **copy '
    question: Does this approach keep chart objects linked to the copied cells?
  type: FAQPage
tags:
- Aspose.Cells
- Java
- Excel automation
title: Cómo copiar un rango en Java usando Aspose.Cells – guía paso a paso
url: /es/java/range-management/how-to-copy-range-in-java-using-aspose-cells-step-by-step-gu/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Cómo copiar un rango en Java usando Aspose.Cells – guía paso a paso

Si necesita **cómo copiar un rango** en una aplicación Java, este tutorial le ofrece una solución lista para ejecutar. Verá cómo exportar celdas seleccionadas de un libro de trabajo, copiar celdas de Excel a otro archivo y mantener fórmulas y formato intactos.

El ejemplo funciona con Aspose.Cells for Java 23.12, la última versión estable. No se requieren bibliotecas de terceros adicionales, y el código se ejecuta en cualquier entorno Java 11+.

## Requisitos previos

* Java 11 o superior instalado.
* Maven 3.6+ (u otra herramienta de compilación) para gestionar dependencias.
* Un IDE como IntelliJ IDEA o Eclipse – cualquier editor que pueda compilar código Java funciona.

Agregue la dependencia de Aspose.Cells a su `pom.xml`:

```xml
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-cells</artifactId>
    <version>23.12</version>
    <classifier>jdk17</classifier> <!-- use jdk11 if you run on Java 11 -->
</dependency>
```

> **Consejo profesional:** Si prefiere Gradle, la entrada equivalente es `implementation "com.aspose:aspose-cells:23.12"`.

## Cómo copiar un rango en Java (pasos principales)

El proceso consta de tres fases lógicas:

1. Cargar el libro de trabajo origen.
2. Definir y copiar el rango deseado.
3. Guardar el libro de trabajo de destino.

Cada fase está encapsulada en su propio método para que pueda reutilizar la lógica en proyectos más grandes.

### Paso 1: Cargar el libro de trabajo origen

```java
import com.aspose.cells.*;

public class RangeCopyDemo {

    private static Workbook loadSource(String path) throws Exception {
        // Loads the source Excel file from the given file system location.
        return new Workbook(path);
    }
}
```

*Por qué es importante*: Cargar el libro de trabajo crea una representación en memoria de todas las hojas, estilos y fórmulas. Aspose.Cells analiza el archivo una sola vez, por lo que las operaciones posteriores son rápidas.

### Paso 2: Definir el rango que desea exportar celdas seleccionadas

```java
private static Range getSourceRange(Workbook source, String address) {
    // Access the first worksheet (index 0) – adjust if you need a different sheet.
    Worksheet sheet = source.getWorksheets().get(0);
    // Create a Range object that covers the address you specify.
    return sheet.getCells().createRange(address);
}
```

Puede pasar cualquier dirección en estilo A1, por ejemplo `"A1:G20"` o `"B2:D5"`. El método funciona para **copiar celdas de Excel** que contienen fórmulas, regiones combinadas o tablas dinámicas, preservando las estructuras de datos subyacentes.

### Paso 3: Copiar el rango a un nuevo libro de trabajo

```java
private static Workbook copyRangeToNewWorkbook(Range sourceRange) throws Exception {
    // Create an empty workbook that will receive the copied data.
    Workbook dest = new Workbook();
    // Add a new worksheet named "Copy". The default sheet can be removed if you prefer.
    Worksheet destSheet = dest.getWorksheets().add("Copy");
    // Perform the actual copy. The destination address "A1" marks the top‑left corner.
    destSheet.getCells().copyRange(sourceRange, "A1");
    return dest;
}
```

El método `copyRange` copia **datos duplicados de la hoja** incluyendo valores de celdas, fórmulas, formato y comentarios. Si el rango origen contiene una tabla dinámica, la caché de la tabla también se transfiere, lo que permite que el libro de trabajo de destino recalcule correctamente.

### Paso 4: Guardar el libro de trabajo de destino

```java
private static void saveDestination(Workbook dest, String outPath) throws Exception {
    // Saves the workbook in XLSX format. You can change the format by using a different extension.
    dest.save(outPath);
}
```

### Ejemplo completo funcional

Unir las piezas produce un programa conciso que demuestra **copiar rango entre libros de trabajo**:

```java
import com.aspose.cells.*;

public class RangeCopyDemo {

    public static void main(String[] args) throws Exception {
        // Adjust these paths to match your environment.
        String sourcePath = "YOUR_DIRECTORY/source.xlsx";
        String destinationPath = "YOUR_DIRECTORY/copied.xlsx";

        // 1. Load the source workbook.
        Workbook sourceWorkbook = loadSource(sourcePath);

        // 2. Define the range you want to copy (including any pivot tables).
        Range sourceRange = getSourceRange(sourceWorkbook, "A1:G20");

        // 3. Copy the range into a new workbook.
        Workbook destinationWorkbook = copyRangeToNewWorkbook(sourceRange);

        // 4. Save the result.
        saveDestination(destinationWorkbook, destinationPath);

        System.out.println("Range copied successfully to " + destinationPath);
    }

    private static Workbook loadSource(String path) throws Exception {
        return new Workbook(path);
    }

    private static Range getSourceRange(Workbook source, String address) {
        Worksheet sheet = source.getWorksheets().get(0);
        return sheet.getCells().createRange(address);
    }

    private static Workbook copyRangeToNewWorkbook(Range sourceRange) throws Exception {
        Workbook dest = new Workbook();
        Worksheet destSheet = dest.getWorksheets().add("Copy");
        destSheet.getCells().copyRange(sourceRange, "A1");
        return dest;
    }

    private static void saveDestination(Workbook dest, String outPath) throws Exception {
        dest.save(outPath);
    }
}
```

**Salida esperada**

Running the program prints:

```
Range copied successfully to YOUR_DIRECTORY/copied.xlsx
```

El archivo `copied.xlsx` ahora contiene una hoja de cálculo llamada **Copy** con los datos, formato y fórmulas exactos que estaban presentes en el bloque original `"A1:G20"` de `source.xlsx`.

## Manejo de variaciones comunes y casos límite

### Copiar celdas combinadas

Las celdas combinadas forman parte de los metadatos del rango. La llamada `copyRange` reproduce automáticamente la información de combinación. Si más adelante necesita descombinar, llame a `destSheet.getCells().unmerge()` en el área correspondiente.

### Preservar formato condicional

Las reglas de formato condicional adjuntas al rango origen viajan con la operación de copia. No se requiere código adicional, pero tenga en cuenta que las reglas que hacen referencia a rangos externos pueden necesitar ajustes después de la copia.

### Trabajar con archivos grandes

Al copiar rangos de libros de trabajo mayores de 100 MB, considere habilitar **carga optimizada en memoria**:

```java
LoadOptions opts = new LoadOptions(LoadOptions.XLSX);
opts.setMemorySetting(LoadOptions.MemorySetting.MEMORY_PREFERENCE);
Workbook largeWorkbook = new Workbook("bigfile.xlsx", opts);
```

### Copiar entre diferentes formatos de archivo

Aspose.Cells admite XLS, XLSX, CSV y ODS. El mismo código funciona; solo cambie las extensiones de archivo en la llamada `save`. Para salida CSV, use `dest.save("out.csv", SaveFormat.CSV);`.

## Preguntas frecuentes

**Q: ¿Puedo copiar un rango que abarque varias hojas de cálculo?**  
A: `copyRange` funciona en una sola hoja a la vez. Para copiar entre hojas, repita el proceso para cada hoja y ajuste la dirección de destino en consecuencia.

**Q: ¿Qué pasa si el libro de trabajo de destino ya contiene datos?**  
A: El método `copyRange` sobrescribe cualquier celda existente en el área objetivo. Si necesita preservar los datos existentes, elija una dirección de destino que no intersecte con celdas pobladas.

**Q: ¿Este método mantiene los objetos de gráfico vinculados a las celdas copiadas?**  
A: Los gráficos no se copian con `copyRange`. Para duplicar gráficos, debe copiar toda la hoja (`sourceWorksheet.copy(destinationWorksheet)`) o recrear el gráfico programáticamente.

## Resumen

Ahora sabe **cómo copiar un rango** en Java con Aspose.Cells, cómo **exportar celdas seleccionadas**, cómo **copiar celdas de Excel** preservando fórmulas y formato, y cómo **duplicar datos de hoja** entre libros de trabajo. El ejemplo completo y ejecutable puede insertarse en cualquier proyecto Java.

## Próximos pasos

* Explore **copiar rango entre libros de trabajo** para hojas completas usando `sourceWorksheet.copy(destinationWorksheet)`.
* Intente exportar el rango copiado a CSV o PDF con `SaveFormat.CSV` o `SaveFormat.PDF`.
* Integre esta lógica en un servicio web que acepte un archivo Excel cargado y devuelva un libro de trabajo filtrado.

Siéntase libre de experimentar con diferentes direcciones de rango, formatos de libro de trabajo y estrategias de manejo de errores. Si encuentra un escenario no cubierto aquí, la referencia de la API de Aspose.Cells ofrece una guía detallada para opciones avanzadas de copia. ¡Feliz codificación!

## ¿Qué deberías aprender a continuación?

Los siguientes tutoriales cubren temas estrechamente relacionados que se basan en las técnicas demostradas en esta guía. Cada recurso incluye ejemplos de código completos y funcionales con explicaciones paso a paso para ayudarle a dominar funciones adicionales de la API y explorar enfoques de implementación alternativos en sus propios proyectos.

- [Cómo copiar celdas entre libros de Excel en Java](/cells/english/java/workbook-operations/how-to-copy-cells-between-excel-workbooks-in-java/)
- [Crear nueva hoja de cálculo y copiar rango de Excel con Aspose.Cells](/cells/english/java/range-management/create-new-worksheet-and-copy-excel-range-with-aspose-cells/)
- [Cómo exportar rango de Excel como imagen en Java con Aspose.Cells](/cells/english/java/images-shapes/how-to-export-excel-range-as-image-in-java-with-aspose-cells/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}