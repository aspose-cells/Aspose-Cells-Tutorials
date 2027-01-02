---
category: general
date: 2027-01-01
description: Cómo copiar tablas dinámicas en Java usando Aspose.Cells. Aprende a duplicar
  tablas dinámicas, definir el rango de la tabla dinámica y copiar el rango entre
  libros de trabajo.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to copy pivot
- duplicate pivot table
- duplicate excel pivot
- define pivot table range
- copy range between workbooks
language: es
lastmod: 2027-01-01
og_description: Cómo copiar tablas dinámicas en Java con Aspose.Cells. Esta guía le
  muestra cómo duplicar tablas dinámicas, definir el rango de la tabla dinámica y
  copiar el rango entre libros de trabajo.
og_image_alt: Screenshot showing how to copy pivot tables between Excel workbooks
  in Java
og_title: Cómo copiar tablas dinámicas entre libros de Excel en Java
schemas:
- author: Aspose
  dateModified: '2027-01-01'
  description: How to copy pivot tables in Java using Aspose.Cells. Learn to duplicate
    pivot tables, define pivot table range, and copy range between workbooks.
  headline: How to copy pivot tables between Excel workbooks in Java
  type: TechArticle
- description: How to copy pivot tables in Java using Aspose.Cells. Learn to duplicate
    pivot tables, define pivot table range, and copy range between workbooks.
  name: How to copy pivot tables between Excel workbooks in Java
  steps:
  - name: '**Loads** the source file (`source.xlsx`).'
    text: '**Loads** the source file (`source.xlsx`).'
  - name: '**Defines** the exact area that holds the pivot (`A1:G20`).'
    text: '**Defines** the exact area that holds the pivot (`A1:G20`).'
  - name: '**Creates** a brand‑new workbook to avoid cache collisions.'
    text: '**Creates** a brand‑new workbook to avoid cache collisions.'
  - name: '**Copies** the range from source to destination, preserving the pivot definition.'
    text: '**Copies** the range from source to destination, preserving the pivot definition.'
  - name: '**Saves** the result as `dest.xlsx`.'
    text: '**Saves** the result as `dest.xlsx`.'
  type: HowTo
tags:
- Java
- Aspose.Cells
- Excel automation
- Pivot tables
title: Cómo copiar tablas dinámicas entre libros de Excel en Java
url: /es/java/excel-pivot-tables/how-to-copy-pivot-tables-between-excel-workbooks-in-java/
---

# Cómo copiar pivot tables entre libros de Excel en Java

Si necesitas **how to copy pivot** tables de un libro a otro, esta guía te ofrece una solución completa y lista para ejecutar. Ya sea que estés construyendo un motor de informes o automatizando la consolidación de datos, verás exactamente cómo duplicar una pivot table sin perder su definición o formato.

Copiar una pivot table es más que mover celdas sin procesar; debes preservar la pivot cache y el rango subyacente. En los pasos siguientes **duplicate pivot table** objects, **define pivot table range**, y **copy range between workbooks** usando la biblioteca Aspose.Cells for Java.

## Lo que necesitarás

- Java 17 o superior (el código también se compila con JDK 8+)
- Aspose.Cells for Java (versión 23.10 o posterior) – agrega la dependencia Maven mostrada en el primer bloque de código
- Dos archivos Excel: un libro de origen que contiene la pivot table y un libro de destino vacío (el tutorial crea el destino automáticamente)

## Paso 1: Añadir Aspose.Cells a tu proyecto

```xml
<!-- pom.xml -->
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-cells</artifactId>
    <version>23.10</version>
</dependency>
```

Agregar la dependencia pone a disposición las clases `Workbook`, `Worksheet` y `Range`. Después de que la compilación termine, puedes comenzar a escribir código Java que **how to copy pivot** data.

## Paso 2: Cargar el libro de origen y localizar el rango de la pivot table

```java
import com.aspose.cells.*;

public class PivotCopyDemo {
    public static void main(String[] args) throws Exception {

        // Load the source workbook that already contains a pivot table
        Workbook sourceWorkbook = new Workbook("YOUR_DIRECTORY/source.xlsx");

        // Get the first worksheet (adjust the index if your pivot lives elsewhere)
        Worksheet sourceWorksheet = sourceWorkbook.getWorksheets().get(0);

        // Define the range that encloses the entire pivot table.
        // This is the essential part of "define pivot table range".
        Range pivotRange = sourceWorksheet.getCells().createRange("A1:G20");

        // -------------------------------------------------------------
        // From here we will duplicate the pivot table into a new workbook.
        // -------------------------------------------------------------
```

**Why we define the range**: Aspose.Cells trata una pivot table como un conjunto agrupado de celdas. Al crear explícitamente un `Range` que cubra la pivot, garantizamos que la cache y la configuración de campos viajen con los datos. Omitir este paso a menudo resulta en una copia simple de valores, lo que anula el propósito de las operaciones **duplicate excel pivot**.

## Paso 3: Crear el libro de destino

```java
        // Create an empty workbook that will receive the copied pivot
        Workbook destinationWorkbook = new Workbook();
        Worksheet destinationWorksheet = destinationWorkbook.getWorksheets().get(0);
```

Crear un libro nuevo asegura que el destino no contenga ya una pivot cache conflictiva. Este enfoque es la forma más segura de **duplicate pivot table** objects.

## Paso 4: Copiar el rango definido – el núcleo de "copy range between workbooks"

```java
        // Perform the actual copy. The source range includes the pivot definition.
        destinationWorksheet.getCells().copyRange(
                pivotRange,
                destinationWorksheet.getCells().createRange("A1")
        );

        // Save the new workbook
        destinationWorkbook.save("YOUR_DIRECTORY/dest.xlsx");
    }
}
```

El método `copyRange` copia todo lo que está dentro de `pivotRange`, incluida la pivot cache, la configuración de campos y el formato. Después de esta llamada, el libro de destino contiene una **duplicate excel pivot** que se comporta exactamente como la original.

### Qué hace el código, paso a paso

1. **Loads** el archivo de origen (`source.xlsx`).  
2. **Defines** el área exacta que contiene la pivot (`A1:G20`).  
3. **Creates** un libro totalmente nuevo para evitar colisiones de cache.  
4. **Copies** el rango del origen al destino, preservando la definición de la pivot.  
5. **Saves** el resultado como `dest.xlsx`.

## Paso 5: Verificar la pivot duplicada

Abre `dest.xlsx` en Excel:

- La pivot table aparece en la celda `A1` de la primera hoja.  
- Actualizar la pivot muestra la misma fuente de datos que la original.  
- El formato (anchos de columnas, formatos numéricos) está intacto.

Si necesitas copiar múltiples pivots, repite el **Step 2** con las direcciones de rango apropiadas y llama a `copyRange` para cada una.

## Manejo de casos límite comunes

| Situación | Cómo abordarlo |
|-----------|-------------------|
| **Pivot uses an external data source** | Después de copiar, llama a `pivotTable.refresh()` para restablecer el vínculo, o establece manualmente la fuente de datos con `pivotTable.setDataSource("Sheet1!A1:D100")`. |
| **Multiple worksheets contain related pivots** | Crea una hoja de destino para cada hoja de origen, luego copia el rango a la hoja correspondiente. |
| **Preserving slicers or timelines** | Los slicers son objetos separados; cópialos con `destinationWorksheet.getShapes().addCopy(sourceWorksheet.getShapes().get(i))`. |
| **Large workbooks ( > 10 MB )** | Usa `WorkbookSettings.setMemorySetting(MemorySetting.MEMORY_PREFERENCE)` antes de cargar para reducir la presión de memoria. |

These variations keep your **duplicate excel pivot** logic robust across real‑world scenarios.

## Consejo profesional: Usa rangos con nombre para una copia a prueba de futuro

En lugar de codificar directamente `"A1:G20"`, define un rango con nombre en el libro de origen (p.ej., `PivotArea`). Luego recupéralo con:

```java
Name pivotName = sourceWorkbook.getWorksheets().getNames().get("PivotArea");
Range pivotRange = pivotName.getRange();
```

Los rangos con nombre se adaptan automáticamente si la pivot se expande, por lo que tu script **how to copy pivot** sigue siendo válido sin cambios de código.

## Ejemplo completo y ejecutable

```java
import com.aspose.cells.*;

public class PivotCopyDemo {
    public static void main(String[] args) throws Exception {

        // 1️⃣ Load the source workbook containing the pivot table
        Workbook sourceWorkbook = new Workbook("YOUR_DIRECTORY/source.xlsx");
        Worksheet sourceWorksheet = sourceWorkbook.getWorksheets().get(0);

        // 2️⃣ Define the range that includes the pivot table (define pivot table range)
        Range pivotRange = sourceWorksheet.getCells().createRange("A1:G20");

        // 3️⃣ Create a fresh destination workbook
        Workbook destinationWorkbook = new Workbook();
        Worksheet destinationWorksheet = destinationWorkbook.getWorksheets().get(0);

        // 4️⃣ Copy the defined range – this is the core of copy range between workbooks
        destinationWorksheet.getCells().copyRange(
                pivotRange,
                destinationWorksheet.getCells().createRange("A1")
        );

        // 5️⃣ Save the result
        destinationWorkbook.save("YOUR_DIRECTORY/dest.xlsx");

        System.out.println("Pivot table successfully duplicated!");
    }
}
```

Ejecutar el programa imprime *“Pivot table successfully duplicated!”* y produce `dest.xlsx` con una copia exacta de la pivot original. Este fragmento completo satisface el requisito **how to copy pivot** sin necesidad de scripts externos.

## Conclusión

Ahora sabes **how to copy pivot** tables entre libros de Excel en Java. Al **definir el rango de la pivot table**, usar **copy range between workbooks** y guardar el resultado, logras un flujo de trabajo fiable de **duplicate pivot table**. A partir de aquí puedes:

- Extender el script para manejar múltiples pivots o hojas de cálculo.  
- Incorporar la copia de slicers para una interactividad más rica.  
- Automatizar el proceso en un trabajo por lotes que consolide decenas de informes.

¡Siéntete libre de experimentar con las variaciones discutidas y comparte tus historias de éxito en los comentarios! ¡Feliz codificación!

## ¿Qué deberías aprender a continuación?

Los siguientes tutoriales cubren temas estrechamente relacionados que amplían las técnicas demostradas en esta guía. Cada recurso incluye ejemplos de código completos y funcionales con explicaciones paso a paso para ayudarte a dominar características adicionales de la API y explorar enfoques de implementación alternativos en tus propios proyectos.

- [Copy Pivot Table Between Workbooks – Step‑by‑Step Java Guide](/cells/english/java/excel-pivot-tables/copy-pivot-table-between-workbooks-step-by-step-java-guide/)
- [How to duplicate pivot tables using Aspose.Cells Java](/cells/english/java/excel-pivot-tables/how-to-duplicate-pivot-tables-using-aspose-cells-java/)
- [How to copy a pivot table between worksheets in Java](/cells/english/java/excel-pivot-tables/how-to-copy-a-pivot-table-between-worksheets-in-java/)