---
category: general
date: 2026-12-02
description: Cómo duplicar tablas dinámicas en Excel con Aspose.Cells Java. Aprende
  a copiar filas, preservar las tablas dinámicas y guardar el libro de trabajo de
  manera eficiente.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to duplicate pivot
- how to copy rows
- copy rows excel workbook
- copy rows with pivot
- aspose.cells copy rows
language: es
lastmod: 2026-12-02
og_description: Cómo duplicar tablas dinámicas usando Aspose.Cells Java. Sigue esta
  guía paso a paso para copiar filas, mantener la tabla dinámica intacta y guardar
  el libro de trabajo.
og_image_alt: Screenshot showing how to duplicate pivot tables by copying rows in
  an Excel workbook
og_title: Duplicar tablas dinámicas en Excel con Aspose.Cells Java
schemas:
- author: Aspose
  dateModified: '2026-12-02'
  description: How to duplicate pivot tables in Excel with Aspose.Cells Java. Learn
    how to copy rows, preserve pivots, and save the workbook efficiently.
  headline: How to duplicate pivot tables using Aspose.Cells Java
  type: TechArticle
- description: How to duplicate pivot tables in Excel with Aspose.Cells Java. Learn
    how to copy rows, preserve pivots, and save the workbook efficiently.
  name: How to duplicate pivot tables using Aspose.Cells Java
  steps:
  - name: Common variations
    text: '| Variation | Code snippet | When to use | |-----------|--------------|-------------|
      | Copy a different range | `worksheet.getCells().copyRows(5, 10, 50);` | When
      the pivot starts at a later row. | | Preserve original formatting only | `CopyOptions
      options = new CopyOptions(); options.setPasteType('
  - name: 1. Multiple pivot tables on the same sheet
    text: 'If the source range includes more than one pivot, `copyRows` duplicates
      **all** pivots in that range. To copy a single pivot, isolate its range first:'
  - name: 2. Large workbooks
    text: Copying thousands of rows can consume memory. Use `Workbook.setMemorySetting(MemorySetting.MEMORY_PREFERENCE)`
      to let Aspose.Cells work in a low‑memory mode.
  - name: 3. Preserving formulas that reference the original pivot
    text: 'Formulas that point to the original pivot remain unchanged. If you need
      them to reference the new pivot, adjust the formulas after copying:'
  - name: 4. When the pivot uses an external data source
    text: The duplicated pivot continues to use the same external connection. Ensure
      the connection is still valid, or recreate it using `PivotTable.setDataSource()`.
  - name: 5. Copying rows without a pivot
    text: If the source range does **not** contain a pivot, `copyRows` behaves like
      a normal row copy. This is useful when you want to **copy rows excel workbook**
      for other purposes, such as moving header rows.
  type: HowTo
- questions:
  - answer: Yes. By default Aspose.Cells copies values, formulas, formats, and merged
      cells. Use `CopyOptions` to change this behavior.
    question: Does `copyRows` also copy cell styles?
  - answer: Not directly with `copyRows`. Instead, copy the range to a `Range` object
      and then use `range.copy(anotherWorksheet.getCells())`.
    question: Can I copy rows to a different worksheet?
  - answer: 'The method overwrites existing rows starting at the destination index.
      Clear the target rows first if you need to preserve them. ## Conclusion You
      now know **how to duplicate pivot** tables in an Excel workbook by using Aspose.Cells
      Java’s `copyRows` method {{< /blocks/products/pf/tutorial-page-sect'
    question: What if the destination row already contains data?
  type: FAQPage
tags:
- Aspose.Cells
- Java
- Excel automation
- Pivot tables
title: Cómo duplicar tablas dinámicas usando Aspose.Cells Java
url: /es/java/excel-pivot-tables/how-to-duplicate-pivot-tables-using-aspose-cells-java/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Cómo duplicar tablas dinámicas usando Aspose.Cells Java

Si necesitas **cómo duplicar tablas dinámicas** en un libro de Excel, esta guía te muestra una solución completa y lista para ejecutar. Al copiar filas que contienen la tabla dinámica original, Aspose.Cells crea automáticamente una tabla dinámica duplicada en la nueva ubicación, conservando todas las conexiones de datos y el formato.

Copiar filas en Excel puede ser complicado cuando interviene una tabla dinámica, pero Aspose.Cells gestiona la lógica subyacente del rango por ti. En las secciones siguientes verás cómo **cómo copiar filas**, mantener la tabla dinámica intacta y guardar el archivo modificado, todo con código Java sencillo.

## Requisitos previos

Antes de comenzar, asegúrate de tener:

- Java 17 (o posterior) instalado y configurado en tu IDE.  
- Aspose.Cells for Java 23.9 o más reciente. Puedes obtenerlo desde el [sitio web de Aspose](https://purchase.aspose.com/).  
- Un libro de Excel (`input.xlsx`) que contenga al menos una tabla dinámica en la primera hoja.  
- Familiaridad básica con la estructura de proyectos Java y la gestión de dependencias con Maven/Gradle.

## Paso 1: Cargar el libro que contiene la tabla dinámica

La primera operación es abrir el libro de origen. Aspose.Cells lee el archivo en un objeto `Workbook`, dándote acceso a cada hoja, celda y tabla dinámica.

```java
import com.aspose.cells.*;

public class CopyPivotTableTutorial {
    public static void main(String[] args) throws Exception {
        // Load the workbook that contains the pivot table
        Workbook workbook = new Workbook("YOUR_DIRECTORY/input.xlsx");
```

**Por qué es importante:** Cargar el archivo crea una representación en memoria, de modo que operaciones posteriores como **copiar filas con tabla dinámica** se realizan sin alterar el archivo original en disco.

## Paso 2: Acceder a la hoja donde reside la tabla dinámica

La mayoría de los libros colocan la tabla dinámica en la primera hoja, pero puedes seleccionar cualquier hoja por índice o nombre. Aquí obtenemos la primera hoja (`índice basado en 0`).

```java
        // Access the first worksheet where the pivot table resides
        Worksheet worksheet = workbook.getWorksheets().get(0);
```

**Consejo:** Si tienes varias tablas dinámicas, usa `worksheet.getPivotTables().get(index)` para apuntar a una específica antes de copiar filas.

## Paso 3: Copiar filas 0‑20 para iniciar en la fila 30 (duplicar la tabla dinámica)

El método `copyRows` copia un bloque completo de filas, incluidas las tablas dinámicas incrustadas. La llamada a continuación copia las filas 0‑20 e inserta el duplicado a partir de la fila 30.

```java
        // Copy rows 0‑20 to start at row 30.
        // This range copy also duplicates the pivot table within the new area.
        worksheet.getCells().copyRows(0, 20, 30);
```

**Cómo funciona:**  
- `firstRow` = 0 – índice de la primera fila a copiar (base cero).  
- `totalRows` = 20 – número de filas a copiar.  
- `newRowIndex` = 30 – fila de inicio del destino.  

Como el rango de origen contiene una tabla dinámica, Aspose.Cells crea automáticamente una nueva definición de tabla dinámica en el rango de destino. Este es el núcleo de **cómo duplicar tablas dinámicas** sin recrear manualmente la caché de la tabla.

### Variaciones comunes

| Variación | Fragmento de código | Cuándo usarlo |
|-----------|---------------------|---------------|
| Copiar un rango diferente | `worksheet.getCells().copyRows(5, 10, 50);` | Cuando la tabla dinámica comienza en una fila posterior. |
| Conservar solo el formato original | `CopyOptions options = new CopyOptions(); options.setPasteType(PasteType.ALL); worksheet.getCells().copyRows(0, 20, 30, options);` | Si necesitas un control granular sobre lo que se copia. |
| Duplicar varias tablas dinámicas | Recorrer `worksheet.getPivotTables()` y llamar a `copyRows` para cada rango de tabla dinámica. | Libros con varias tablas dinámicas en la misma hoja. |

## Paso 4: Guardar el libro modificado

Después de la operación de copia, escribe el libro de nuevo en disco. Puedes sobrescribir el archivo original o crear uno nuevo.

```java
        // Save the modified workbook with the copied pivot table
        workbook.save("YOUR_DIRECTORY/output.xlsx");
    }
}
```

**Verificación del resultado:** Abre `output.xlsx` en Excel. Verás la tabla dinámica original sin cambios, más una segunda tabla dinámica que comienza en la fila 31 (pues las filas son base cero, la fila 30 es la fila 31). Todos los campos de datos, filtros y elementos calculados se conservan.

## Ejemplo completo y ejecutable

Uniendo todas las piezas, aquí tienes el programa completo que puedes pegar en una clase Java y ejecutar de inmediato:

```java
import com.aspose.cells.*;

public class CopyPivotTableTutorial {
    public static void main(String[] args) throws Exception {
        // 1️⃣ Load the workbook that contains the pivot table
        Workbook workbook = new Workbook("YOUR_DIRECTORY/input.xlsx");

        // 2️⃣ Access the first worksheet where the pivot table resides
        Worksheet worksheet = workbook.getWorksheets().get(0);

        // 3️⃣ Copy rows 0‑20 to start at row 30.
        //    This duplicates the pivot table together with its data.
        worksheet.getCells().copyRows(0, 20, 30);

        // 4️⃣ Save the modified workbook with the copied pivot table
        workbook.save("YOUR_DIRECTORY/output.xlsx");
    }
}
```

**Salida esperada:**  
- `output.xlsx` contiene la tabla dinámica original en su ubicación inicial.  
- Aparece una segunda tabla dinámica comenzando en la fila 31, replicando el diseño y la fuente de datos originales.  

Ahora puedes usar la tabla dinámica duplicada para análisis comparativos, informes de diferentes periodos o simplemente como copia de seguridad.

## Casos límite y consejos de buenas prácticas

### 1. Múltiples tablas dinámicas en la misma hoja
Si el rango de origen incluye más de una tabla dinámica, `copyRows` duplica **todas** las tablas dinámicas en ese rango. Para copiar solo una tabla, aísla su rango primero:

```java
int pivotStart = worksheet.getPivotTables().get(0).getRow();
int pivotRows = worksheet.getPivotTables().get(0).getRowCount();
worksheet.getCells().copyRows(pivotStart, pivotRows, newRow);
```

### 2. Libros grandes
Copiar miles de filas puede consumir mucha memoria. Usa `Workbook.setMemorySetting(MemorySetting.MEMORY_PREFERENCE)` para que Aspose.Cells trabaje en modo de bajo consumo de memoria.

### 3. Preservar fórmulas que hacen referencia a la tabla dinámica original
Las fórmulas que apuntan a la tabla dinámica original permanecen sin cambios. Si necesitas que referencien la nueva tabla, ajusta las fórmulas después de copiar:

```java
worksheet.getCells().replace("\\$A\\$1", "$A$31", new ReplaceOptions(ReplaceOptions.REGEX));
```

### 4. Cuando la tabla dinámica usa una fuente de datos externa
La tabla dinámica duplicada sigue usando la misma conexión externa. Asegúrate de que la conexión siga siendo válida, o recréala usando `PivotTable.setDataSource()`.

### 5. Copiar filas sin una tabla dinámica
Si el rango de origen **no** contiene una tabla dinámica, `copyRows` se comporta como una copia normal de filas. Esto es útil cuando deseas **copiar filas libro de Excel** para otros propósitos, como mover filas de encabezado.

## Preguntas frecuentes

**P: ¿`copyRows` también copia estilos de celda?**  
R: Sí. Por defecto Aspose.Cells copia valores, fórmulas, formatos y celdas combinadas. Usa `CopyOptions` para cambiar este comportamiento.

**P: ¿Puedo copiar filas a otra hoja de cálculo?**  
R: No directamente con `copyRows`. En su lugar, copia el rango a un objeto `Range` y luego usa `range.copy(anotherWorksheet.getCells())`.

**P: ¿Qué ocurre si la fila de destino ya contiene datos?**  
R: El método sobrescribe las filas existentes a partir del índice de destino. Borra las filas objetivo primero si necesitas conservarlas.

## Conclusión

Ahora sabes **cómo duplicar tablas dinámicas** en un libro de Excel usando el método `copyRows` de Aspose.Cells Java.

## ¿Qué deberías aprender a continuación?

Los tutoriales siguientes cubren temas estrechamente relacionados que amplían las técnicas demostradas en esta guía. Cada recurso incluye ejemplos de código completos con explicaciones paso a paso para ayudarte a dominar funciones adicionales de la API y explorar enfoques de implementación alternativos en tus propios proyectos.

- [Cómo copiar tabla dinámica en Java con Aspose.Cells – guía paso a paso](/cells/english/java/excel-pivot-tables/how-to-copy-pivot-table-in-java-with-aspose-cells-step-by-st/)
- [Cómo copiar tablas dinámicas entre libros de Excel en Java](/cells/english/java/excel-pivot-tables/how-to-copy-pivot-tables-between-excel-workbooks-in-java/)
- [Cómo crear tablas dinámicas en Excel usando Aspose.Cells para Java: Una guía completa](/cells/english/java/data-analysis/create-pivot-tables-excel-aspose-cells-java/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}