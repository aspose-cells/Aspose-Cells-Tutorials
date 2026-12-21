---
category: general
date: 2026-12-20
description: Utiliza la función EXPAND en Excel con Java para crear fórmulas de matrices
  dinámicas—guía paso a paso para la automatización de Excel.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- use expand function in excel
- Aspose.Cells Java
- Excel dynamic array
- Java Excel automation
- EXPAND formula example
- calculate formulas programmatically
language: es
lastmod: 2026-12-20
og_description: Utiliza la función EXPAND en Excel con Java para crear matrices dinámicas.
  Aprende todo el flujo de trabajo, desde la creación del libro hasta la evaluación
  de fórmulas.
og_image_alt: Screenshot of Java code creating an Excel workbook that uses the EXPAND
  function
og_title: Utiliza la función expand en Excel con Java – guía completa de programación
schemas:
- author: Aspose
  dateModified: '2026-12-20'
  description: Use expand function in Excel with Java to build dynamic array formulas—step‑by‑step
    guide for Excel automation.
  headline: How to use expand function in Excel with Java and Aspose.Cells
  type: TechArticle
tags:
- Excel
- Java
- Aspose.Cells
title: Cómo usar la función EXPAND en Excel con Java y Aspose.Cells
url: /es/java/formulas-functions/how-to-use-expand-function-in-excel-with-java-and-aspose-cel/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Cómo usar la función EXPAND en Excel con Java y Aspose.Cells

Si necesitas **usar la función expand en Excel** mientras generas hojas de cálculo desde Java, esta guía te muestra los pasos exactos. Verás cómo crear un libro de trabajo, insertar una fórmula de matriz dinámica `EXPAND`, forzar el cálculo y leer el resultado, todo con Aspose.Cells para Java.

El tutorial cubre todo lo necesario para automatizar fórmulas de Excel, de modo que puedas incrustar matrices dinámicas en informes, paneles de control o flujos de procesamiento de datos sin intervención manual.

## Requisitos previos

Antes de comenzar, asegúrate de tener:

* Java 17 o posterior instalado.  
* Maven o Gradle para gestionar dependencias.  
* Una licencia válida de Aspose.Cells para Java (o la versión de evaluación para pruebas).  
* Familiaridad básica con la sintaxis de Java y las fórmulas de Excel.  

Las siguientes secciones asumen un proyecto Maven estándar.

## Paso 1: Añadir Aspose.Cells a tu proyecto

Añade la dependencia de Aspose.Cells a tu `pom.xml` (o la entrada equivalente en Gradle). Esta biblioteca proporciona las clases `Workbook` y `Worksheet` que se usarán más adelante.

```xml
<!-- pom.xml -->
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-cells</artifactId>
    <version>24.9</version> <!-- Use the latest stable version -->
</dependency>
```

> **Consejo profesional:** Mantén la biblioteca actualizada; las versiones más recientes añaden soporte para las últimas funciones de Excel, incluida `EXPAND`.

## Paso 2: Crear un nuevo libro de trabajo y seleccionar la primera hoja

La primera línea de código crea un libro de trabajo vacío. Aspose.Cells agrega automáticamente una hoja predeterminada, que puedes obtener con el índice 0.

```java
import com.aspose.cells.*;

public class ExpandFunctionDemo {
    public static void main(String[] args) throws Exception {
        // Step 2: Create a new workbook and get the first worksheet
        Workbook workbook = new Workbook();               // creates an empty .xlsx file in memory
        Worksheet worksheet = workbook.getWorksheets().get(0);
```

Crear el libro de trabajo en memoria significa que nunca tocas el sistema de archivos hasta que lo guardas explícitamente, lo que acelera las pruebas unitarias y el procesamiento del lado del servidor.

## Paso 3: Poblar la celda de origen (B1) que la función EXPAND referenciará

`EXPAND` necesita un valor de origen. En este ejemplo, colocamos el número **42** en la celda **B1**. Puedes reemplazar el valor con una referencia a otro rango, una fórmula o un rango con nombre.

```java
        // Populate source cell B1 with a sample value
        worksheet.getCells().get("B1").putValue(42);
```

> **Por qué es importante:** La función `EXPAND` expande el *valor* de B1 a una matriz más grande; si B1 contiene una fórmula que devuelve un rango, `EXPAND` propagará ese rango en su lugar.

## Paso 4: Establecer la fórmula EXPAND en A1

Ahora inserta la fórmula de matriz dinámica `EXPAND`. La sintaxis `=EXPAND(B1,5,3)` indica a Excel que cree una matriz de **5 filas por 3 columnas** que repite el valor de B1.

```java
        // Step 4: Set a formula that expands the range of B1 to a 5‑row by 3‑column array
        worksheet.getCells().get("A1").setFormula("=EXPAND(B1,5,3)");
```

La función `EXPAND` forma parte de la familia de matrices dinámicas de Excel introducida en Office 365. Aspose.Cells versión 24.9+ la analiza y evalúa sin requerir una instancia activa de Excel.

## Paso 5: Forzar el cálculo de todas las fórmulas

Aspose.Cells **no** calcula las fórmulas automáticamente cuando las estableces. Debes invocar explícitamente el motor de cálculo.

```java
        // Step 5: Force calculation of all formulas in the workbook
        workbook.calculateFormula();
```

Llamar a `calculateFormula()` garantiza que el resultado de `EXPAND` se materialice en las celdas de la hoja, haciéndolo accesible a través de la API.

## Paso 6: Recuperar los valores de la matriz expandida

Después del cálculo, cada celda del área expandida contiene el valor de origen repetido. Puedes leer cualquier celda; el ejemplo lee la celda superior‑izquierda **A1**.

```java
        // Step 6: Retrieve and display the result of the formula in A1
        String result = worksheet.getCells().get("A1").getStringValue();
        System.out.println("A1 = " + result); // Expected output: A1 = 42

        // Optionally, iterate over the whole 5x3 block to verify the expansion
        for (int row = 0; row < 5; row++) {
            for (int col = 0; col < 3; col++) {
                String cellRef = new CellArea(row, col).format(new Style()));
                // Simpler: use cell name conversion
                String address = CellsHelper.cellIndexToName(row, col);
                String value = worksheet.getCells().get(address).getStringValue();
                System.out.print(value + "\t");
            }
            System.out.println();
        }
    }
}
```

**Salida esperada en la consola**

```
A1 = 42
42	42	42	
42	42	42	
42	42	42	
42	42	42	
42	42	42	
```

El bucle imprime toda la matriz 5 × 3, confirmando que la función `EXPAND` duplicó el valor de origen en las dimensiones solicitadas.

## Paso 7: Guardar el libro de trabajo (opcional)

Si deseas inspeccionar el archivo en Excel, guárdalo en disco. El archivo guardado mostrará la misma matriz expandida al abrirse en una versión reciente de Excel.

```java
        // Save the workbook for manual inspection
        workbook.save("ExpandFunctionDemo.xlsx");
    }
}
```

Guardar es opcional para pipelines automatizados; el libro de trabajo en memoria es suficiente para procesamiento posterior (p. ej., transmisión a un cliente web).

## Variaciones comunes y casos límite

| Escenario | Cómo adaptar el código |
|----------|-----------------------|
| **La celda de origen contiene un rango** | Establece `B1` con una fórmula como `=A10:C12` y mantén la misma llamada a `EXPAND`; la matriz resultante coincidirá con el tamaño del rango de origen antes de la expansión. |
| **Recuento dinámico de filas o columnas** | Sustituye los números codificados por referencias a celdas, por ejemplo `=EXPAND(B1, D1, E1)`, donde `D1` y `E1` contienen las dimensiones deseadas. |
| **Uso de rangos con nombre** | Define un rango con nombre en el libro (`workbook.getNames().add("Source", "Sheet1!B1")`) y refiérelo en la fórmula: `=EXPAND(Source,5,3)`. |
| **Matrices grandes** | Para matrices superiores a 10 000 celdas, incrementa el presupuesto de memoria del motor de cálculo: `workbook.getSettings().setMemorySetting(MemorySetting.MEMORY_PREFERENCE);`. |
| **Errores de fórmula** | Después de `calculateFormula()`, verifica `worksheet.getCells().get("A1").getErrorValue()` para detectar errores `#VALUE!` o `#SPILL!` que pueden surgir por falta de espacio. |

## Consejos para una automatización fiable de Excel con Java

* **Validar la versión de Excel** – `EXPAND` funciona solo en Excel 365/2021 o posterior. Si la audiencia objetivo puede usar versiones más antiguas, considera recurrir a la construcción manual de matrices.  
* **Licenciar temprano** – Aplica tu licencia de Aspose.Cells antes de crear el libro (`License lic = new License(); lic.setLicense("Aspose.Total.Java.lic");`) para evitar marcas de agua de evaluación.  
* **Seguridad en hilos** – Cada instancia de `Workbook` está confinada a un solo hilo. Reutiliza la instancia solo dentro de ese hilo para evitar condiciones de carrera.  
* **Rendimiento** – Al procesar muchos libros, reutiliza un único `CalculationEngine` (`workbook.getSettings().setCalculateFormulaEngine(CalculationEngineType.JAVA);`) para reducir la sobrecarga.  

## Conclusión

Ahora sabes cómo **usar la función expand en Excel** desde Java utilizando Aspose.Cells. El tutorial te guió paso a paso para crear un libro de trabajo, insertar una fórmula de matriz dinámica `EXPAND`, forzar el cálculo y leer los valores expandidos. Siguiendo estos pasos puedes incrustar potentes fórmulas de Excel en cualquier flujo de trabajo de generación de informes o procesamiento de datos basado en Java.

A continuación, explora temas relacionados como técnicas de **matriz dinámica de Excel** (`SEQUENCE`, `FILTER`, `SORT`) y patrones más profundos de **automatización de Excel con Java**, como la transmisión de grandes conjuntos de datos o la integración con Apache POI para formatos heredados. Experimenta con diferentes rangos de origen, dimensiones variables y manejo de errores para dominar la automatización de fórmulas de Excel en Java.

## ¿Qué deberías aprender a continuación?

Los siguientes tutoriales cubren temas estrechamente relacionados que amplían las técnicas demostradas en esta guía. Cada recurso incluye ejemplos de código completos con explicaciones paso a paso para ayudarte a dominar funciones adicionales de la API y explorar enfoques de implementación alternativos en tus propios proyectos.

- [Expandir matriz en Excel con Java – Guía paso a paso](/cells/english/java/spreadsheet-automation/expand-array-in-excel-with-java-step-by-step-guide/)
- [Fórmulas de matriz dinámica en Java: crear libro de Excel y calcular todas las fórmulas](/cells/english/java/calculation-engine/dynamic-array-formulas-in-java-create-excel-workbook-and-cal/)
- [Cómo usar SEQUENCE en un libro de Excel con Java – Guía paso a paso](/cells/english/java/formulas-functions/how-to-use-sequence-in-java-excel-workbook-step-by-step-guid/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}