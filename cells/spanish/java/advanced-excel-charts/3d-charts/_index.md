---
date: 2026-12-22
description: Aprenda a guardar un gráfico de Excel como imagen y crear gráficos de
  pastel 3D en Java con Aspose.Cells. Genere gráficos de barras 3D, expórtelos como
  PNG/JPEG y guarde los libros de trabajo como XLSX.
images:
- /java/advanced-excel-charts/3d-charts/og-image.png
keywords:
- how to save excel chart as image
- export excel chart as image
- 3d pie chart java
- 3d bar chart java
- add 3d chart excel
lastmod: 2026-12-22
linktitle: Crear gráfico de pastel 3D Java
og_description: Cómo guardar un gráfico de Excel como imagen usando Aspose.Cells para
  Java. Aprenda a crear gráficos de pastel y de barras 3D, exportarlos como PNG o
  JPEG y guardar el libro de trabajo como XLSX.
og_image_alt: Developer guide showing how to export a 3D chart as an image with Aspose.Cells
  for Java
og_title: Cómo guardar un gráfico de Excel como imagen en Java con Aspose.Cells
schemas:
- author: Aspose
  dateModified: '2026-12-22'
  description: Learn how to save Excel chart as image and create 3D pie charts in
    Java with Aspose.Cells. Generate 3D bar charts, add 3D charts to Excel, and save
    workbooks as XLSX.
  headline: How to save Excel chart as image and create 3D pie chart in Java
  type: TechArticle
- questions:
  - answer: Use `chart.getNSeries().add()` for each series range and ensure the chart
      type remains 3‑D (e.g., `ChartType.BAR_3_D` or `ChartType.PIE_3_D`).
    question: How can I add multiple data series to a 3D chart?
  - answer: Yes, you can save the chart as PNG, JPEG, or PDF by calling the appropriate
      `chart.toImage()` overload or `workbook.save()` with an image or PDF format,
      satisfying the **convert chart png** requirement.
    question: Can I export 3D charts created with Aspose.Cells for Java to other formats?
  - answer: Aspose.Cells focuses on static Excel charts. For interactive web‑based
      3‑D visualizations, consider coupling Excel data with JavaScript libraries such
      as Three.js.
    question: Is it possible to create interactive 3D charts with Aspose.Cells for
      Java?
  - answer: Absolutely. Load new data into the worksheet programmatically and refresh
      the chart range; the next time the workbook is opened, the chart reflects the
      updated values.
    question: Can I automate the process of updating data in my 3D charts?
  - answer: 'You can find comprehensive documentation and resources for Aspose.Cells
      for Java at the website: [Aspose.Cells for Java Documentation](https://reference.aspose.com/cells/java/).'
    question: Where can I find more resources and documentation for Aspose.Cells for
      Java?
  type: FAQPage
second_title: Aspose.Cells Java Excel Processing API
tags:
- how to save excel chart as image
- export excel chart as image
- 3d pie chart
- Aspose.Cells Java
- Excel chart automation
title: Cómo guardar un gráfico de Excel como imagen y crear gráficos de pastel 3D
  en Java
url: /es/java/advanced-excel-charts/3d-charts/
weight: 13
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Cómo guardar un gráfico de Excel como imagen y crear gráficos circulares 3D en Java

## Introducción a los gráficos 3D

Aspose.Cells for Java es una poderosa API Java para trabajar con archivos Excel, y facilita **create 3d pie chart** proyectos así como visualizaciones clásicas de barras 3‑D. En este tutorial verás exactamente cómo **export chart as image**, generar un gráfico de barras 3‑D, adaptar el mismo enfoque para un gráfico circular 3‑D, personalizar apariencias y, finalmente, **add 3d chart excel** archivos a tus informes. Ya sea que estés construyendo un panel financiero, una hoja de rendimiento de ventas o visualizando datos científicos, los pasos a continuación te proporcionarán una base sólida. Para una referencia detallada de la API, consulta la [Documentación de Aspose.Cells for Java](https://reference.aspose.com/cells/java/).

## Respuestas rápidas
- **¿Qué biblioteca necesito?** Aspose.Cells for Java (última versión)  
- **¿Puedo generar un gráfico de barras 3D?** Sí – use `ChartType.BAR_3_D`  
- **¿Necesito una licencia?** Una licencia válida elimina los límites de evaluación  
- **¿Qué versiones de Excel son compatibles?** Todas las versiones principales desde 2003 hasta 2023  
- **¿Es posible exportar el gráfico como imagen?** Sí – llame a `chart.toImage()` después de crear el gráfico  

## ¿Qué son los gráficos 3D?
Los gráficos 3D añaden profundidad a las visualizaciones 2D tradicionales, ayudando a los espectadores a comprender relaciones multidimensionales de forma más intuitiva. Son especialmente útiles cuando necesitas comparar varias categorías lado a lado manteniendo una jerarquía visual clara. Al agregar una tercera dimensión, estos gráficos pueden resaltar diferencias de magnitud que podrían pasar desapercibidas en representaciones planas, facilitando la interpretación de datos complejos para los interesados del negocio.

## ¿Por qué usar Aspose.Cells for Java para generar gráficos de barras 3D?
Aspose.Cells for Java ofrece más de 150 tipos de gráficos incorporados y soporta más de 100 funciones de Excel, brindándote un motor completo que funciona en todas las versiones de Excel desde 2003 hasta 2023 sin requerir Microsoft Office. Esto significa que puedes **generate 3d bar chart** objetos programáticamente con resultados predecibles y una sobrecarga mínima.

## Configuración de Aspose.Cells for Java

### Descarga e instalación
Puedes descargar la biblioteca Aspose.Cells for Java desde el sitio web oficial. Sigue las instrucciones proporcionadas para Maven/Gradle o agrega el JAR directamente al classpath de tu proyecto.

### Inicialización de la licencia
La clase `License` se utiliza para aplicar tu licencia de Aspose.Cells y desbloquear la funcionalidad completa.  

## ¿Cómo guardar un gráfico de Excel como imagen?

`Chart.toImage()` renderiza el gráfico a un archivo de imagen.  
Carga tu libro de trabajo, crea un gráfico y luego llama al método `toImage` – esta única llamada escribe la representación visual del gráfico en un archivo PNG, JPEG o BMP en disco. La imagen exportada conserva la perspectiva 3‑D exacta, colores y leyendas que ves en Excel, dejándola lista para incrustarse en informes, páginas web o resúmenes por correo electrónico.

## Crear un gráfico 3D básico

### Importar bibliotecas necesarias
Primero, trae las clases requeridas al ámbito:  

### Inicializar un libro de trabajo

`Workbook` representa un archivo Excel en memoria.  
Crea un libro de trabajo nuevo que alojará el gráfico:  

### Agregar datos al gráfico
Puebla la hoja de cálculo con datos de ejemplo que el gráfico referenciará:  

## Cómo generar un gráfico de barras 3D en Java

`ChartType.BAR_3_D` especifica un gráfico de barras tridimensional.  
Para crear un gráfico de barras 3D, añades un objeto de gráfico a la hoja, estableces su tipo a `ChartType.BAR_3_D` y luego enlazas la serie de datos a las celdas que contienen tus valores. Después de configurar la apariencia del gráfico, puedes renderizarlo o exportarlo según sea necesario.  

## Guardar el gráfico en un archivo
Finalmente, escribe el libro de trabajo (que ahora contiene el gráfico 3‑D) en disco. Esto también **save workbook xlsx** en el formato estándar de Excel:  

## Cómo crear un gráfico circular 3D con Aspose.Cells for Java
Si necesitas una visualización estilo pastel, el flujo de trabajo es casi idéntico—solo cambia el enum `ChartType`. Sustituye `ChartType.BAR_3_D` por `ChartType.PIE_3_D` al añadir el gráfico, y apunta la serie al mismo rango de datos. Después de crear el gráfico puedes establecer un título descriptivo, ajustar los colores de las porciones y exportar el resultado como imagen. Este enfoque te permite reutilizar el mismo código de preparación de datos mientras entregas una perspectiva visual diferente.  

## Cómo exportar el gráfico como imagen en Java

`ImageFormat.getPng()` devuelve el formato de imagen PNG para la exportación.  
El método `toImage` del objeto `Chart` guarda el gráfico como archivo de imagen. Puedes exportar cualquier gráfico 3D a una imagen raster con una sola llamada: `chart.toImage("myChart.png", ImageFormat.getPng())`. Este método renderiza el gráfico exactamente como aparece en Excel, preservando la profundidad 3‑D, colores y leyendas, y escribe la salida en la ruta de archivo especificada. Usa PNG para calidad sin pérdidas o JPEG para tamaños de archivo menores al incrustar la imagen en informes web.

## Diferentes tipos de gráficos 3D
Aspose.Cells for Java soporta varias variedades de gráficos 3D que puedes **add 3d chart excel** archivos con:

- **Gráficos de barras** – ideal para comparar categorías.  
- **Gráficos circulares** – muestran contribuciones proporcionales (incluyendo circular 3D).  
- **Gráficos de líneas** – ilustran tendencias a lo largo del tiempo.  
- **Gráficos de áreas** – enfatizan la magnitud del cambio.

Puedes cambiar el enum `ChartType` a cualquiera de los anteriores manteniendo el mismo patrón de creación.

## Personalización avanzada de gráficos

### Agregar títulos y etiquetas
Da contexto a tu gráfico estableciendo un título descriptivo y etiquetas de ejes.

### Ajustar colores y estilos
Utiliza el método `chart.getSeries().get(i).getArea().setForegroundColor(Color.getRGB(...))` para que coincida con la identidad corporativa.

### Trabajar con ejes del gráfico
Afina las escalas, intervalos y marcas de los ejes para mejorar la legibilidad.

### Agregar leyendas
Habilita leyendas con `chart.getLegend().setVisible(true)` para que los espectadores puedan identificar cada serie de datos.

### Exportar gráficos como imágenes
Cuando necesites una imagen estática para un informe web, llama a `chart.toImage("chart.png", ImageFormat.getPng())`. Esto satisface el caso de uso **convert chart png** sin salir del libro de trabajo.

## Integración de datos
Aspose.Cells for Java puede extraer datos de bases de datos, archivos CSV o APIs en vivo. Simplemente pobla las celdas de la hoja de cálculo con los datos obtenidos antes de enlazar el rango al gráfico. Esto mantiene tu flujo de trabajo **add 3d chart excel** dinámico y actualizado.

## Preguntas frecuentes

**Q: ¿Cómo puedo agregar múltiples series de datos a un gráfico 3D?**  
A: Usa `chart.getNSeries().add()` para cada rango de serie y asegura que el tipo de gráfico siga siendo 3‑D (p. ej., `ChartType.BAR_3_D` o `ChartType.PIE_3_D`).  

**Q: ¿Puedo exportar los gráficos 3D creados con Aspose.Cells for Java a otros formatos?**  
A: Sí, puedes guardar el gráfico como PNG, JPEG o PDF llamando a la sobrecarga adecuada de `chart.toImage()` o a `workbook.save()` con un formato de imagen o PDF, cumpliendo el requisito **convert chart png**.  

**Q: ¿Es posible crear gráficos 3D interactivos con Aspose.Cells for Java?**  
A: Aspose.Cells se centra en gráficos estáticos de Excel. Para visualizaciones 3‑D interactivas basadas en web, considera combinar los datos de Excel con bibliotecas JavaScript como Three.js.  

**Q: ¿Puedo automatizar el proceso de actualización de datos en mis gráficos 3D?**  
A: Absolutamente. Carga nuevos datos en la hoja de cálculo programáticamente y refresca el rango del gráfico; la próxima vez que se abra el libro, el gráfico reflejará los valores actualizados.  

**Q: ¿Dónde puedo encontrar más recursos y documentación para Aspose.Cells for Java?**  
A: Puedes encontrar documentación y recursos completos para Aspose.Cells for Java en el sitio web: [Documentación de Aspose.Cells for Java](https://reference.aspose.com/cells/java/).  

**Q: ¿Cómo controlo la resolución de la imagen al exportar un gráfico?**  
A: Configura la propiedad `setResolution` del objeto `ImageOrPrintOptions` antes de llamar a `chart.toImage()`. Valores DPI más altos producen imágenes más nítidas, lo que es útil para informes listos para impresión.  

**Q: ¿Puedo exportar un gráfico directamente a un archivo PDF?**  
A: Sí. Usa `chart.toImage("chart.pdf", ImageFormat.getPdf())` o guarda todo el libro de trabajo como PDF con `workbook.save("output.pdf", SaveFormat.Pdf)`; el gráfico se incrustará en el PDF.  

---

**Última actualización:** 2026-12-22  
**Probado con:** Aspose.Cells for Java 24.12 (última)  
**Autor:** Aspose

## Tutoriales relacionados

- [Crear gráficos circulares en Excel usando Aspose.Cells for Java: Guía completa](/cells/java/charts-graphs/master-pie-chart-creation-excel-aspose-cells-java/)
- [aspose cells java – Crear gráfico de Excel con anotaciones](/cells/java/advanced-excel-charts/chart-annotations/)
- [Agregar etiquetas de datos a un gráfico de Excel con Aspose.Cells Java](/cells/java/advanced-excel-charts/chart-interactivity/)








```java
// Initialize Aspose.Cells license
License license = new License();
license.setLicense("path_to_license_file.xml");
```

```java
import com.aspose.cells.*;
```

```java
Workbook workbook = new Workbook();
```

```java
Worksheet worksheet = workbook.getWorksheets().get(0);

// Adding data to cells
worksheet.getCells().get("A1").putValue("Category");
worksheet.getCells().get("A2").putValue("A");
worksheet.getCells().get("A3").putValue("B");
worksheet.getCells().get("A4").putValue("C");

worksheet.getCells().get("B1").putValue("Value");
worksheet.getCells().get("B2").putValue(10);
worksheet.getCells().get("B3").putValue(20);
worksheet.getCells().get("B4").putValue(30);
```

```java
int chartIndex = worksheet.getCharts().add(ChartType.BAR_3_D, 5, 0, 15, 5);
Chart chart = worksheet.getCharts().get(chartIndex);

// Setting the data range for the chart
chart.getNSeries().add("A2:B4", true);

// Customizing chart attributes
chart.getChartArea().getBorder().setVisible(false);
chart.getChartTitle().setText("3D Bar Chart");
```

```java
workbook.save("3D_Chart.xlsx");
```

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}