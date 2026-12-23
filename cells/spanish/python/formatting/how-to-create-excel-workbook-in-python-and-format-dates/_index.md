---
category: general
date: 2026-12-20
description: Aprende cómo crear un libro de Excel con Python, insertar fechas, dar
  formato a las celdas con mm/dd/yyyy, colorear celdas según la fecha y guardar el
  libro como XLSX.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create excel workbook python
- color cells based on date
- save workbook as xlsx
- insert dates into excel cells
- format cells with mm/dd/yyyy
language: es
lastmod: 2026-12-20
og_description: Crear libro de Excel con Python, insertar fechas, aplicar formato
  mm/dd/yyyy, colorear celdas según la fecha y guardar como XLSX – guía completa paso
  a paso.
og_image_alt: Screenshot of an Excel sheet where rows are colored pink for dates that
  fall on yesterday
og_title: Create Excel workbook in Python – add dates, format, and color cells
schemas:
- author: Aspose
  dateModified: '2026-12-20'
  description: Learn how to create Excel workbook Python, insert dates, format cells
    with mm/dd/yyyy, color cells based on date, and save workbook as XLSX.
  headline: How to create Excel workbook in Python and format dates
  type: TechArticle
- description: Learn how to create Excel workbook Python, insert dates, format cells
    with mm/dd/yyyy, color cells based on date, and save workbook as XLSX.
  name: How to create Excel workbook in Python and format dates
  steps:
  - name: Open `TimePeriodExample.xlsx` in Microsoft Excel or LibreOffice Calc.
    text: Open `TimePeriodExample.xlsx` in Microsoft Excel or LibreOffice Calc.
  - name: Check that cells `I19` and `K20` display dates in the `mm/dd/yyyy` format.
    text: Check that cells `I19` and `K20` display dates in the `mm/dd/yyyy` format.
  - name: If one of the dates equals yesterday’s date, the cell background should
      be pink.
    text: If one of the dates equals yesterday’s date, the cell background should
      be pink.
  - name: The label “Yesterday” appears in cell `I20`.
    text: The label “Yesterday” appears in cell `I20`.
  type: HowTo
tags:
- Python
- Excel automation
- Aspose.Cells
- Date formatting
title: Cómo crear un libro de Excel en Python y formatear fechas
url: /es/python/formatting/how-to-create-excel-workbook-in-python-and-format-dates/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Cómo crear un libro de Excel en Python y dar formato a fechas

Si necesitas **crear un libro de Excel con Python** y aplicar indicaciones visuales basadas en fechas, esta guía muestra los pasos exactos. Verás cómo insertar fechas en celdas de Excel, dar formato a esas celdas con `mm/dd/yyyy`, colorear celdas según la fecha y, finalmente, **guardar el libro como XLSX**.

Trabajar con fechas en hojas de cálculo es un requisito común para informes, paneles y validación de datos. Al final de este tutorial tendrás un script listo‑para‑ejecutar que produce un libro donde las fechas de ayer están resaltadas en rosa, haciendo que las tendencias sean visibles al instante.

## Requisitos previos

Antes de comenzar, asegúrate de tener:

* Python 3.8+ instalado  
* Paquete Python `aspose-cells` (la biblioteca comercial usada en el ejemplo)  
* Familiaridad básica con funciones de Python y código orientado a objetos  

Puedes instalar el paquete Aspose.Cells con pip:

```bash
pip install aspose-cells
```

> **Nota:** Aspose.Cells ofrece un modo de evaluación gratuito que funciona sin licencia para propósitos de prueba.

## Paso 1: Configurar la estructura del proyecto

Crea una nueva carpeta para el tutorial, por ejemplo `excel_date_demo`. Dentro de esa carpeta, añade un archivo llamado `main.py`. Mantener el script aislado facilita su ejecución y reutilización.

```text
excel_date_demo/
├── main.py
└── README.md   # optional documentation
```

## Paso 2: Crear un libro de Excel en Python

El primer paso práctico es **crear un libro de Excel con Python** usando Aspose.Cells. Un objeto `Workbook` representa todo el archivo, y la primera hoja de cálculo está lista para la inserción de datos.

```python
# main.py
from aspose.cells import Workbook, FormatConditionType, BackgroundType, TimePeriodType, SaveFormat
from aspose.pydrawing import Color
from datetime import datetime

# Create a new workbook and get the first worksheet
workbook = Workbook()
worksheet = workbook.worksheets[0]
```

Crear el libro de esta manera te brinda control total sobre hojas, celdas y formato sin lanzar Excel.

## Paso 3: Insertar fechas en celdas de Excel

A continuación, **inserta fechas en celdas de Excel**. El ejemplo escribe dos fechas de muestra —30 de julio 2008 y 3 de agosto 2008— en las celdas `I19` y `K20`. Puedes ampliar el diccionario con cualquier fecha que necesites.

```python
# Insert sample dates and apply a standard date number format (mm/dd/yyyy)
sample_dates = {
    "I19": datetime(2008, 7, 30),
    "K20": datetime(2008, 8, 3)
}

for address, date_value in sample_dates.items():
    cell = worksheet.cells[address]
    cell.put_value(date_value)          # place the datetime object
    style = cell.get_style()
    style.number = 30                    # 30 = "mm/dd/yyyy"
    cell.set_style(style)                # apply the mm/dd/yyyy format
```

La línea `style.number = 30` implementa el requisito de **dar formato a celdas con mm/dd/yyyy**, asegurando que Excel muestre la fecha exactamente como se desea.

## Paso 4: Definir un formato condicional para colorear celdas según la fecha

Ahora abordamos el requisito de **colorear celdas según la fecha**. Aspose.Cells soporta tipos de formato condicional, incluido `TIME_PERIOD`. Resaltaremos cualquier celda que contenga una fecha que coincida con “Yesterday”.

```python
# Add a Time‑Period conditional format (Yesterday) to the range I19:K20
cond_range = worksheet.conditional_formattings.add_range("I19:K20")
cond_index = cond_range.add_condition(FormatConditionType.TIME_PERIOD)
condition = cond_range[cond_index]

# Define the visual style applied when the condition matches
condition.style.background_color = Color.pink
condition.style.pattern = BackgroundType.SOLID
condition.time_period = TimePeriodType.YESTERDAY
```

La línea `condition.time_period = TimePeriodType.YESTERDAY` indica a Excel que evalúe cada celda del rango y aplique el fondo rosa cuando la fecha sea la de ayer.

### Etiqueta opcional para mayor claridad

Agregar una etiqueta ayuda a los lectores a entender por qué una celda está coloreada.

```python
# Optional: add a label indicating the condition
worksheet.cells["I20"].put_value("Yesterday")
```

## Paso 5: Auto‑ajustar columnas para que las celdas con formato sean totalmente visibles

Excel puede truncar el contenido de una celda si el ancho de la columna es demasiado estrecho. El auto‑ajuste garantiza que las fechas y el fondo rosa sean completamente visibles.

```python
# Auto‑fit column L (index 12) to show the formatted cells
worksheet.auto_fit_column(12)
```

## Paso 6: Guardar el libro como XLSX

Finalmente, **guardamos el libro como XLSX**. Elige un directorio donde tengas permiso de escritura; el script imprimirá la ruta completa una vez guardado.

```python
# Save the workbook
output_path = "TimePeriodExample.xlsx"   # adjust path as needed
workbook.save(output_path, SaveFormat.XLSX)

print(f"Workbook saved to: {output_path}")
```

Ejecutar `main.py` crea `TimePeriodExample.xlsx` en la misma carpeta. Al abrir el archivo en Excel se muestran las dos fechas, ambas con formato `mm/dd/yyyy`. Si alguna de las fechas corresponde a ayer, el fondo de la celda aparecerá rosa.

## Paso 7: Verificar el resultado

Para confirmar que todo funcionó:

1. Abre `TimePeriodExample.xlsx` en Microsoft Excel o LibreOffice Calc.  
2. Verifica que las celdas `I19` y `K20` muestren fechas en el formato `mm/dd/yyyy`.  
3. Si una de las fechas es la de ayer, el fondo de la celda debe ser rosa.  
4. La etiqueta “Yesterday” aparece en la celda `I20`.

Si los colores no aparecen, asegúrate de que el rango de formato condicional (`I19:K20`) cubra las celdas objetivo y de que la constante `TimePeriodType.YESTERDAY` esté configurada correctamente.

## Variaciones comunes y casos límite

| Situación | Ajuste |
|-----------|--------|
| **Rango de fechas diferente** | Cambia la cadena del rango en `add_range("I19:K20")` para que coincida con tus datos. |
| **Otros periodos de tiempo** | Sustituye `TimePeriodType.YESTERDAY` por `TODAY`, `LAST_WEEK`, `NEXT_MONTH`, etc. |
| **Múltiples colores** | Añade condiciones adicionales al mismo `cond_range` con diferentes valores de `background_color`. |
| **Conjuntos de datos grandes** | Recorre filas programáticamente y aplica formato condicional a toda la columna (p. ej., `"A2:A1000"`). |
| **Sin licencia de Aspose** | El modo de evaluación funciona, pero aparecerá una marca de agua en el archivo guardado. Obtén una licencia para uso en producción. |

## Consejo profesional: reutilizar la lógica de formato

Si necesitas aplicar la misma regla de **colorear celdas según la fecha** en muchas hojas, encapsula la lógica en una función:

```python
def apply_yesterday_highlight(worksheet, address_range):
    cond_range = worksheet.conditional_formattings.add_range(address_range)
    cond_index = cond_range.add_condition(FormatConditionType.TIME_PERIOD)
    condition = cond_range[cond_index]
    condition.style.background_color = Color.pink
    condition.style.pattern = BackgroundType.SOLID
    condition.time_period = TimePeriodType.YESTERDAY
```

Llama a `apply_yesterday_highlight(worksheet, "I19:K20")` donde necesites la regla.

## Conclusión

Ahora sabes cómo **crear un libro de Excel con Python**, **insertar fechas en celdas de Excel**, **dar formato a celdas con mm/dd/yyyy**, **colorear celdas según la fecha** y **guardar el libro como XLSX** usando Aspose.Cells. El script completo se ejecuta sin instalaciones externas de Excel y produce un archivo de aspecto profesional listo para informes o automatizaciones adicionales.

A continuación, explora temas relacionados como:

* Añadir gráficos que reaccionen al formato condicional  
* Exportar el libro a PDF con `SaveFormat.PDF`  
* Usar alternativas de código abierto como `openpyxl` para estilos básicos  

Experimenta con diferentes rangos de fechas, colores y reglas condicionales para adaptarlos a tu caso de uso específico. ¡Feliz codificación!

## ¿Qué deberías aprender a continuación?

Los tutoriales siguientes cubren temas estrechamente relacionados que amplían las técnicas demostradas en esta guía. Cada recurso incluye ejemplos de código completos y explicaciones paso a paso para ayudarte a dominar características adicionales de la API y explorar enfoques de implementación alternativos en tus propios proyectos.

- [Create Excel Workbook Python with Aspose.Cells](/cells/english/python/workbook-operations/create-excel-workbook-python-with-aspose-cells/)
- [Create Excel Workbook Python – Step‑by‑Step Guide with Aspose.Cells](/cells/english/python/workbook-operations/create-excel-workbook-python-step-by-step-guide-with-aspose/)
- [Create Excel Workbook Python – Full Guide with Aspose.Cells](/cells/english/python/formatting/create-excel-workbook-python-full-guide-with-aspose-cells/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}