---
category: general
date: 2026-11-28
description: Cómo exportar txt desde Excel con Aspose.Cells. Aprende a establecer
  dígitos significativos, mantener los dígitos significativos y guardar el libro de
  trabajo como txt en unos pocos pasos.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to export txt
- set significant digits
- keep significant digits
- export excel to txt
- save workbook as txt
language: es
lastmod: 2026-11-28
og_description: Cómo exportar txt desde Excel usando Aspose.Cells. Esta guía le muestra
  cómo establecer dígitos significativos, conservarlos y guardar el libro de trabajo
  como txt de manera eficiente.
og_image_alt: Screenshot of Java code that demonstrates how to export txt from Excel
  while preserving significant digits
og_title: Cómo exportar txt de Excel con Java – guía completa paso a paso
schemas:
- author: Aspose
  dateModified: '2026-11-28'
  description: How to export txt from Excel with Aspose.Cells. Learn to set significant
    digits, keep significant digits, and save workbook as txt in a few steps.
  headline: How to export txt from Excel using Java and Aspose.Cells
  type: TechArticle
- description: How to export txt from Excel with Aspose.Cells. Learn to set significant
    digits, keep significant digits, and save workbook as txt in a few steps.
  name: How to export txt from Excel using Java and Aspose.Cells
  steps:
  - name: Expected output
    text: 'After execution, open `output/SigDigits.txt`. You should see:'
  - name: Exporting an entire range
    text: If you need to **export excel to txt** for a specific range rather than
      the whole sheet, set the `setRange` property on `TxtSaveOptions`.
  - name: Using a custom delimiter
    text: 'By default Aspose.Cells separates columns with a tab character. To change
      the delimiter (e.g., to a comma), use:'
  - name: Handling empty cells
    text: 'Empty cells are written as empty strings. If you prefer a placeholder such
      as `NULL`, configure:'
  - name: Large workbooks
    text: 'When dealing with worksheets that contain millions of rows, enable streaming
      to reduce memory consumption:'
  type: HowTo
tags:
- Aspose.Cells
- Java
- TXT export
- Excel automation
title: Cómo exportar txt desde Excel usando Java y Aspose.Cells
url: /es/java/excel-import-export/how-to-export-txt-from-excel-using-java-and-aspose-cells/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Cómo exportar txt desde Excel usando Java y Aspose.Cells

Si necesitas **cómo exportar txt** desde un libro de Excel, esta guía ofrece una solución completa. Verás cómo establecer dígitos significativos, mantener dígitos significativos y, finalmente, guardar el libro como txt con solo unas pocas líneas de código Java.

Exportar datos a archivos de texto plano es un requisito común para canalizaciones de datos, sistemas heredados o informes simples. El ejemplo a continuación utiliza la biblioteca Aspose.Cells for Java, que ofrece un control fino sobre el proceso de conversión a TXT. Al final de este tutorial tendrás un programa ejecutable que crea un archivo de Excel, formatea valores numéricos con un número específico de dígitos significativos y escribe el resultado en un archivo TXT.

## Prerrequisitos

Antes de comenzar, asegúrate de tener:

* Java Development Kit 17 (o posterior) instalado.
* Maven o Gradle para gestionar dependencias.
* Una licencia activa de Aspose.Cells for Java (una prueba gratuita funciona para evaluación).
* Familiaridad básica con la sintaxis de Java y la estructura de proyectos Maven.

## Paso 1: Configurar el proyecto Maven

Crea un nuevo proyecto Maven o agrega la dependencia de Aspose.Cells a uno existente.

```xml
<!-- pom.xml snippet -->
<dependencies>
    <dependency>
        <groupId>com.aspose</groupId>
        <artifactId>aspose-cells</artifactId>
        <version>24.10</version> <!-- Use the latest stable version -->
    </dependency>
</dependencies>
```

Agregar la dependencia descarga la biblioteca y sus JARs transitivos, de modo que puedas usar la API sin manejar manualmente los JAR.

## Paso 2: Crear un libro y escribir un valor numérico pequeño

El primer bloque de código crea un nuevo objeto `Workbook`, accede a la hoja de cálculo predeterminada y coloca un número diminuto en la celda **A1**. Este valor demostrará cómo la opción **establecer dígitos significativos** influye en la salida.

```java
import com.aspose.cells.*;

public class TxtExportDemo {
    public static void main(String[] args) throws Exception {
        // Create a new workbook and get the first worksheet
        Workbook workbook = new Workbook();
        Worksheet sheet = workbook.getWorksheets().get(0);

        // Put a small numeric value into cell A1
        Cell cell = sheet.getCells().get("A1");
        cell.putValue(0.000123456789);
```

El método `putValue` almacena el número de precisión doble sin procesar. En este punto el libro sigue residiendo solo en memoria.

## Paso 3: Configurar las opciones de guardado TXT para mantener dígitos significativos

Aspose.Cells proporciona la clase `TxtSaveOptions`, que permite controlar cómo se escriben los números en un archivo de texto plano. El método `setSignificantDigitsCount` indica al exportador que **mantenga dígitos significativos** en lugar de usar un formato decimal fijo.

```java
        // Configure TXT save options
        TxtSaveOptions txtOptions = new TxtSaveOptions();
        // Retain 5 significant digits when exporting
        txtOptions.setSignificantDigitsCount(5); // keep significant digits
```

Establecer el recuento en `5` significa que la salida contendrá los primeros cinco dígitos no nulos del valor original, sin importar su magnitud. Este es el núcleo del requisito **exportar excel a txt** cuando la precisión es importante.

## Paso 4: Guardar el libro como txt usando las opciones configuradas

Ahora invocas el método `save`, pasando la ruta de archivo deseada y la instancia de `TxtSaveOptions`. Este paso completa la operación **guardar libro como txt**.

```java
        // Save the workbook as a TXT file
        String outputPath = "output/SigDigits.txt";
        workbook.save(outputPath, txtOptions);
    }
}
```

Al ejecutar el programa se genera un archivo llamado `SigDigits.txt` en la carpeta `output`. El archivo contiene una sola línea:

```
0.00012346
```

Observa que el número se redondea a cinco dígitos significativos (`12346`), lo que coincide con la configuración del **paso 3**. Si cambias `setSignificantDigitsCount` a `3`, el archivo contendría `0.000123`.

## Ejemplo completo funcionando

A continuación se muestra el archivo fuente Java completo, listo para compilar y ejecutar. No se requiere código adicional.

```java
import com.aspose.cells.*;

public class TxtExportDemo {
    public static void main(String[] args) throws Exception {
        // Step 1: Create a new workbook and access the first worksheet
        Workbook workbook = new Workbook();
        Worksheet sheet = workbook.getWorksheets().get(0);

        // Step 2: Put a small numeric value into cell A1
        Cell cell = sheet.getCells().get("A1");
        cell.putValue(0.000123456789);

        // Step 3: Configure TXT save options to keep a specific number of significant digits
        TxtSaveOptions txtOptions = new TxtSaveOptions();
        txtOptions.setSignificantDigitsCount(5); // retain 5 significant digits

        // Step 4: Save the workbook as a TXT file using the configured options
        workbook.save("output/SigDigits.txt", txtOptions);
    }
}
```

### Salida esperada

Después de la ejecución, abre `output/SigDigits.txt`. Deberías ver:

```
0.00012346
```

El archivo contiene el valor numérico formateado con exactamente cinco dígitos significativos, demostrando que la función **establecer dígitos significativos** funciona como se espera.

## ¿Por qué usar dígitos significativos en lugar de decimales fijos?

* **Integridad de datos** – Algunos conjuntos de datos científicos o financieros requieren la misma precisión relativa a través de muchos órdenes de magnitud. Los decimales fijos pueden truncar información importante o añadir ceros innecesarios.
* **Compatibilidad** – Los sistemas heredados que consumen texto plano a menudo esperan números en notación científica o con una precisión específica. Controlar los dígitos significativos te permite cumplir esas expectativas sin procesamiento posterior.
* **Legibilidad** – Al presentar datos a usuarios finales, menos dígitos pero significativos mejoran la claridad.

## Variaciones comunes y casos límite

### Exportar un rango completo

Si necesitas **exportar excel a txt** para un rango específico en lugar de toda la hoja, establece la propiedad `setRange` en `TxtSaveOptions`.

```java
txtOptions.setRange("A1:B10"); // only export cells A1 through B10
```

### Usar un delimitador personalizado

Por defecto Aspose.Cells separa columnas con un carácter de tabulación. Para cambiar el delimitador (p. ej., a una coma), usa:

```java
txtOptions.setSeparator(',');
```

### Manejar celdas vacías

Las celdas vacías se escriben como cadenas vacías. Si prefieres un marcador como `NULL`, configura:

```java
txtOptions.setEmptyCellString("NULL");
```

### Libros de gran tamaño

Al trabajar con hojas que contienen millones de filas, habilita el streaming para reducir el consumo de memoria:

```java
txtOptions.setEnableMemoryOptimization(true);
```

## Consejos profesionales

* **Reutiliza el mismo objeto `TxtSaveOptions`** para múltiples guardados si las reglas de formato permanecen constantes. Esto evita la creación repetida de objetos.
* **Valida la salida** leyendo el archivo TXT generado con un `BufferedReader` y verificando el número de dígitos. Las pruebas automatizadas ayudan a garantizar que la configuración **mantener dígitos significativos** nunca retroceda.
* **Ubicación de la licencia** – Coloca tu archivo de licencia de Aspose.Cells (`Aspose.Total.lic`) en la raíz del classpath. Llama a `License license = new License(); license.setLicense("Aspose.Total.lic");` antes de crear el libro para evitar marcas de agua de evaluación.

## Conclusión

Ahora sabes **cómo exportar txt** desde un libro de Excel usando Java y Aspose.Cells, cómo **establecer dígitos significativos**, cómo **mantener dígitos significativos** en el archivo exportado y cómo **guardar libro como txt** con control total sobre el formato de salida. Este enfoque funciona tanto para ejemplos de una sola celda como para conjuntos de datos grandes, y te brinda la flexibilidad para adaptar el proceso de exportación a una variedad de sistemas posteriores.

A continuación, explora temas relacionados como **export excel to csv**, **convert Excel to JSON with Aspose.Cells**, o **apply custom number formats before export**. Cada uno de estos se basa en la misma superficie de API y puede optimizar aún más tus flujos de intercambio de datos.

Siéntete libre de experimentar con diferentes recuentos de dígitos, delimitadores y selecciones de rango para ajustarlos a los requisitos exactos de tu proyecto. ¡Feliz codificación!

## ¿Qué deberías aprender a continuación?

Los siguientes tutoriales cubren temas estrechamente relacionados que amplían las técnicas demostradas en esta guía. Cada recurso incluye ejemplos de código completos con explicaciones paso a paso para ayudarte a dominar funciones adicionales de la API y explorar enfoques de implementación alternativos en tus propios proyectos.

- [Guardar Excel como txt – Guía completa en C# para exportar números con dígitos significativos](/cells/english/net/converting-excel-files-to-other-formats/save-excel-as-txt-complete-c-guide-to-export-numbers-with-si/)
- [Cómo exportar Excel a TXT con dígitos significativos limitados usando Java](/cells/english/java/excel-import-export/how-to-export-excel-to-txt-with-limited-significant-digits-u/)
- [Establecer separador de celda personalizado – Exportar tabla de Excel a TXT](/cells/english/java/excel-import-export/set-custom-cell-separator-export-excel-table-to-txt/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}