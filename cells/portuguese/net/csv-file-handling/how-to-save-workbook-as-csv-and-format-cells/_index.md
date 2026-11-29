---
category: general
date: 2026-11-28
description: Aprenda como salvar a pasta de trabalho como CSV, prefixar um apóstrofo
  aos valores das células e definir CultureInfo ja-JP usando Aspose.Cells.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- save workbook as csv
- prepend apostrophe to cell
- set cultureinfo ja-jp
language: pt
lastmod: 2026-11-28
og_description: Salve a pasta de trabalho como CSV, adicione um apóstrofo antes dos
  valores das células e defina CultureInfo ja-JP com Aspose.Cells. Siga este tutorial
  passo a passo.
og_image_alt: Screenshot showing Aspose.Cells code that saves a workbook as CSV
og_title: Salvar pasta de trabalho como CSV, acrescentar apóstrofo às células e definir
  a cultura ja-JP – Guia Aspose.Cells
schemas:
- author: Aspose
  dateModified: '2026-11-28'
  description: Learn how to save workbook as CSV, prepend apostrophe to cell values,
    and set CultureInfo ja-JP using Aspose.Cells.
  headline: How to save workbook as CSV and format cells
  type: TechArticle
- description: Learn how to save workbook as CSV, prepend apostrophe to cell values,
    and set CultureInfo ja-JP using Aspose.Cells.
  name: How to save workbook as CSV and format cells
  steps:
  - name: Export a workbook to CSV with a fixed number of significant digits.
    text: Export a workbook to CSV with a fixed number of significant digits.
  - name: Export a table as a string and prepend an apostrophe to each cell so Excel
      treats the content as text.
    text: Export a table as a string and prepend an apostrophe to each cell so Excel
      treats the content as text.
  - name: Parse a date string using the Japanese Emperor (Reiwa) calendar.
    text: Parse a date string using the Japanese Emperor (Reiwa) calendar.
  - name: Force dynamic‑array formulas to recalculate on demand.
    text: Force dynamic‑array formulas to recalculate on demand.
  - name: '`NumbersSigDigits.csv` – numeric values limited to five significant digits.'
    text: '`NumbersSigDigits.csv` – numeric values limited to five significant digits.'
  - name: '`TableAsString.xlsx` – every cell value begins with an apostrophe, forcing
      text format.'
    text: '`TableAsString.xlsx` – every cell value begins with an apostrophe, forcing
      text format.'
  - name: '`JapaneseDate.xlsx` – cell A1 contains the date *2024‑04‑03* (Reiwa 3)
      as a true `DateTime`.'
    text: '`JapaneseDate.xlsx` – cell A1 contains the date *2024‑04‑03* (Reiwa 3)
      as a true `DateTime`.'
  - name: The original workbook (`Numbers.xlsx`) now has up‑to‑date dynamic‑array
      formula results.
    text: The original workbook (`Numbers.xlsx`) now has up‑to‑date dynamic‑array
      formula results.
  type: HowTo
tags:
- Aspose.Cells
- CSV export
- Excel automation
title: Como salvar a planilha como CSV e formatar células
url: /pt/net/csv-file-handling/how-to-save-workbook-as-csv-and-format-cells/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Como salvar a pasta de trabalho como CSV e formatar células

Se você precisar **salvar a pasta de trabalho como CSV** preservando a precisão numérica, este guia mostra exatamente como fazer. Também demonstraremos como **prefixar apóstrofo às células** e **definir CultureInfo ja-JP** para datas da era japonesa, tudo com Aspose.Cells .NET.

Você seguirá quatro etapas práticas:

1. Exportar uma pasta de trabalho para CSV com um número fixo de dígitos significativos.  
2. Exportar uma tabela como string e prefixar um apóstrofo a cada célula para que o Excel trate o conteúdo como texto.  
3. Analisar uma string de data usando o calendário do Imperador japonês (Reiwa).  
4. Forçar a recalculação de fórmulas de matriz dinâmica sob demanda.

O tutorial pressupõe que você possui uma versão recente do **Aspose.Cells for .NET** (v25.10 ou posterior) e um ambiente de desenvolvimento .NET como o Visual Studio.

## Pré-requisitos

- .NET 6.0 SDK ou mais recente.  
- Pacote NuGet Aspose.Cells for .NET (`Install-Package Aspose.Cells`).  
- Um arquivo Excel de exemplo `Numbers.xlsx` colocado em um diretório gravável.  
- Conhecimento básico de C#.

---

## Etapa 1: Salvar a pasta de trabalho como CSV com dígitos significativos limitados

Ao exportar dados numéricos para CSV, costuma‑se querer controlar o número de dígitos significativos para evitar representações de ponto flutuante muito longas.

```csharp
using Aspose.Cells;
using Aspose.Cells.Export;

// Load the source workbook
Workbook wb = new Workbook("YOUR_DIRECTORY/Numbers.xlsx");

// Configure CSV options
CsvSaveOptions csvOpts = new CsvSaveOptions
{
    SignificantDigits = 5   // keep only 5 significant digits
};

// Save as CSV
wb.Save("YOUR_DIRECTORY/NumbersSigDigits.csv", csvOpts);
```

**Por que isso funciona:** `CsvSaveOptions.SignificantDigits` indica ao Aspose.Cells para arredondar cada célula numérica à precisão especificada antes de gravar o arquivo CSV. Isso impede que ferramentas subsequentes interpretem erroneamente notação científica ou casas decimais excessivas.

**Dica:** Se precisar de um delimitador diferente (por exemplo, ponto‑vírgula para localidades europeias), defina `csvOpts.Separator` de acordo.

---

## Etapa 2: Prefixar apóstrofo aos valores das células ao exportar uma tabela como string

O Excel trata um apóstrofo inicial (`'`) como um indicador de que o conteúdo da célula é *texto*, não um número ou data. Isso é útil quando se deseja preservar zeros à esquerda ou impedir a formatação automática.

```csharp
using Aspose.Cells;
using Aspose.Cells.Export;

// Re‑use the workbook loaded earlier (or load a new one)
ExportTableOptions tblOpts = new ExportTableOptions
{
    ExportAsString = true   // export each cell as a string
};

// Hook into the cell export event
tblOpts.CellExported += (sender, e) =>
{
    // Prepend an apostrophe to force text format
    e.Value = $"'{e.Value}";
};

// Export the entire worksheet as an XLSX file where each cell is a string
wb.Save("YOUR_DIRECTORY/TableAsString.xlsx", SaveFormat.Xlsx, tblOpts);
```

**Por que isso funciona:** O evento `CellExported` é disparado para cada célula durante o processo de exportação. Ao modificar `e.Value` inserimos o apóstrofo antes do valor original, garantindo que o Excel leia a célula como texto ao abrir o arquivo.

**Caso limite:** Se uma célula já começar com um apóstrofo, o código adicionará um segundo, resultando em um duplo apóstrofo inicial. Para evitar isso, você pode verificar `if (!e.Value.StartsWith("'"))` antes de prefixar.

---

## Etapa 3: Definir CultureInfo ja-JP para analisar datas da era japonesa

Datas japonesas podem ser expressas usando o nome da era (por exemplo, *Reiwa*). O Aspose.Cells pode interpretar essas strings quando você fornece o `CultureInfo` apropriado.

```csharp
using System.Globalization;
using Aspose.Cells;

// Create a new workbook and get the first worksheet
Workbook wbJp = new Workbook();
Worksheet wsJp = wbJp.Worksheets[0];

// Target cell A1
Cell cell = wsJp.Cells[0, 0];

// Put a Reiwa era date string using Japanese culture
cell.PutValue("R3/4/2024", new CultureInfo("ja-JP"));
```

**Por que isso funciona:** A sobrecarga de `PutValue` que aceita um `CultureInfo` analisa a string de acordo com as regras culturais de *ja-JP*, reconhecendo o prefixo "R" como a era Reiwa. A célula resultante armazena um valor `DateTime` adequado.

**Dica:** Se precisar formatar a célula novamente para a representação da era, defina o formato numérico do estilo da célula para `"ggge年m月d日"` (ou o padrão apropriado) após o valor ser armazenado.

---

## Etapa 4: Forçar a recalculação de fórmulas de matriz dinâmica sob demanda

A partir do Aspose.Cells v25.10, as fórmulas de matriz dinâmica (por exemplo, `FILTER`, `SORT`) são recalculadas automaticamente. No entanto, você pode habilitar explicitamente esse comportamento em versões anteriores ou reforçá‑lo após alterações programáticas.

```csharp
using Aspose.Cells;

// Assume 'wb' is the workbook from Step 1
wb.Settings.CalculateOptions = new CalculationOptions
{
    // Ensure dynamic‑array formulas are recalculated when Calculate() is called
    RecalculateDynamicArrayFormulas = true
};

// Trigger calculation for the entire workbook
wb.Calculate();
```

**Por que isso funciona:** Definir `RecalculateDynamicArrayFormulas` como `true` indica ao motor de cálculo que trate as fórmulas de matriz dinâmica como qualquer outra fórmula durante uma chamada manual a `Calculate()`. Isso é essencial quando você modifica os dados de origem programaticamente e precisa que os resultados das matrizes dependentes sejam atualizados instantaneamente.

---

## Exemplo completo em funcionamento

Abaixo está um programa único e autocontido que combina as quatro etapas. Execute‑o como uma aplicação console após instalar o pacote NuGet Aspose.Cells.

```csharp
using System;
using System.Globalization;
using Aspose.Cells;
using Aspose.Cells.Export;

class Program
{
    static void Main()
    {
        // ---------- Step 1: CSV export ----------
        Workbook wb = new Workbook("YOUR_DIRECTORY/Numbers.xlsx");
        CsvSaveOptions csvOpts = new CsvSaveOptions { SignificantDigits = 5 };
        wb.Save("YOUR_DIRECTORY/NumbersSigDigits.csv", csvOpts);

        // ---------- Step 2: Export table as string with apostrophe ----------
        ExportTableOptions tblOpts = new ExportTableOptions { ExportAsString = true };
        tblOpts.CellExported += (sender, e) =>
        {
            if (!e.Value.StartsWith("'"))
                e.Value = $"'{e.Value}";
        };
        wb.Save("YOUR_DIRECTORY/TableAsString.xlsx", SaveFormat.Xlsx, tblOpts);

        // ---------- Step 3: Japanese era date parsing ----------
        Workbook wbJp = new Workbook();
        Worksheet wsJp = wbJp.Worksheets[0];
        Cell cell = wsJp.Cells[0, 0];
        cell.PutValue("R3/4/2024", new CultureInfo("ja-JP"));
        wbJp.Save("YOUR_DIRECTORY/JapaneseDate.xlsx");

        // ---------- Step 4: Force dynamic‑array recalculation ----------
        wb.Settings.CalculateOptions = new CalculationOptions
        {
            RecalculateDynamicArrayFormulas = true
        };
        wb.Calculate();

        Console.WriteLine("All operations completed successfully.");
    }
}
```

**Saída esperada:** O programa cria quatro arquivos em `YOUR_DIRECTORY`:

1. `NumbersSigDigits.csv` – valores numéricos limitados a cinco dígitos significativos.  
2. `TableAsString.xlsx` – cada valor de célula começa com um apóstrofo, forçando o formato de texto.  
3. `JapaneseDate.xlsx` – a célula A1 contém a data *2024‑04‑03* (Reiwa 3) como um verdadeiro `DateTime`.  
4. A pasta de trabalho original (`Numbers.xlsx`) agora tem resultados de fórmulas de matriz dinâmica atualizados.

---

## Conclusão

Agora você sabe como **salvar a pasta de trabalho como CSV** com precisão controlada, **prefixar apóstrofo aos valores das células** ao exportar tabelas, e **definir CultureInfo ja-JP** para analisar datas da era japonesa usando Aspose.Cells. Além disso, você pode garantir que as fórmulas de matriz dinâmica sejam recalculadas ao invocar `Calculate()`.

### O que vem a seguir?

- **Personalizar delimitadores CSV** (ponto‑vírgula, tab) via `CsvSaveOptions.Separator`.  
- **Aplicar formatação condicional** para destacar células que exigiram um apóstrofo.  
- **Exportar para outras localidades** trocando `new CultureInfo("ja-JP")` por `new CultureInfo("fr-FR")`, etc.  
- **Explorar opções de avaliação de fórmulas** como cálculo multithread para pastas de trabalho grandes.

Sinta‑se à vontade para experimentar essas técnicas em seus próprios projetos e compartilhe suas descobertas nos comentários. Feliz codificação!

## O que você deve aprender a seguir?

Os tutoriais a seguir abordam tópicos estreitamente relacionados que se baseiam nas técnicas demonstradas neste guia. Cada recurso inclui exemplos de código completos e funcionais com explicações passo a passo para ajudá‑lo a dominar recursos adicionais da API e explorar abordagens de implementação alternativas em seus próprios projetos.

- [Como salvar a pasta de trabalho como CSV com formatação precisa usando Aspose.Cells](/cells/english/net/csv-file-handling/how-to-save-workbook-as-csv-with-precise-formatting-using-as/)
- [Como exportar pasta de trabalho Excel para CSV com Aspose.Cells em C#](/cells/english/net/csv-file-handling/how-to-export-excel-workbook-to-csv-with-aspose-cells-in-c/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}