---
category: general
date: 2026-12-20
description: Salvar arquivo Excel em C# e aplicar cores alternadas nas linhas importando
  um DataTable e estilizando as linhas em apenas alguns passos.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- save excel file c#
- apply alternating row colors
- import datatable to excel
- generate excel with alternating colors
- how to set row background color
language: pt
lastmod: 2026-12-20
og_description: Salve arquivo Excel em C# e adicione instantaneamente cores alternadas
  nas linhas. Aprenda a importar um DataTable, estilizar linhas e gerar uma planilha
  estilizada.
og_image_alt: C# console app saving an Excel workbook with alternating row colors
og_title: Save excel file c# – quick guide to alternating row colors
schemas:
- author: Aspose
  dateModified: '2026-12-20'
  description: Save excel file c# and apply alternating row colors by importing a
    DataTable and styling rows in just a few steps.
  headline: Save excel file c# with alternating row colors
  type: TechArticle
tags:
- C#
- Excel automation
- Aspose.Cells
title: Salvar arquivo Excel em C# com linhas de cores alternadas
url: /pt/net/excel-colors-and-background-settings/save-excel-file-c-with-alternating-row-colors/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Salvar arquivo excel c# com cores de linhas alternadas

Se você precisa **save excel file c#** e tornar as linhas mais fáceis de ler, este guia mostra como importar um `DataTable`, aplicar cores de fundo alternadas e gravar a pasta de trabalho no disco. Você verá um exemplo completo e executável que usa apenas Aspose.Cells e APIs core do .NET.

Exportar dados tabulares para Excel é uma tarefa frequente para relatórios, análises e recursos de download pelo usuário. Ao final deste tutorial você será capaz de **import datatable to excel**, **apply alternating row colors** e **save excel file c#** com uma única chamada de método.

## Pré-requisitos

Certifique-se de que você tem:

* .NET 6.0 ou posterior instalado.
* Uma licença do Aspose.Cells for .NET (a versão de avaliação gratuita funciona para desenvolvimento).
* Conhecimento básico de `DataTable`.
* Visual Studio 2022 ou qualquer IDE compatível com C#.

## Passo 1: Configurar o projeto e adicionar Aspose.Cells

Crie um projeto de console e adicione o pacote NuGet Aspose.Cells:

```bash
dotnet new console -n ExcelStyler
cd ExcelStyler
dotnet add package Aspose.Cells
```

O pacote fornece `Workbook`, `Style` e tipos relacionados necessários para **save excel file c#** com formatação personalizada.

## Passo 2: Preparar um DataTable de exemplo

Para demonstração, construímos um pequeno `DataTable`. Substitua isso pela sua própria fonte de dados quando necessário.

```csharp
using System;
using System.Data;

DataTable GetSampleData()
{
    var table = new DataTable("Report");
    table.Columns.Add("Id", typeof(int));
    table.Columns.Add("Name", typeof(string));
    table.Columns.Add("Score", typeof(double));

    table.Rows.Add(1, "Alice", 85.5);
    table.Rows.Add(2, "Bob", 92.0);
    table.Rows.Add(3, "Charlie", 78.3);
    table.Rows.Add(4, "Diana", 88.8);
    table.Rows.Add(5, "Ethan", 91.2);

    return table;
}
```

## Passo 3: Criar a pasta de trabalho e definir estilos de linha

O núcleo de **how to set row background color** é construir um `Style[]` que alterna entre duas tonalidades. Aspose.Cells permite criar um novo objeto `Style` para cada linha e personalizar seu preenchimento.

```csharp
using Aspose.Cells;
using System.Drawing;

// Create a new workbook
var workbook = new Workbook();

// Retrieve the source data
DataTable dataTable = GetSampleData();

// Build a style array – one style per data row
Style[] rowStyles = new Style[dataTable.Rows.Count];
for (int i = 0; i < rowStyles.Length; i++)
{
    // Create a new style instance
    rowStyles[i] = workbook.CreateStyle();

    // Alternate between LightYellow and LightCyan
    rowStyles[i].ForegroundColor = (i % 2 == 0) ? Color.LightYellow : Color.LightCyan;
    rowStyles[i].Pattern = BackgroundType.Solid;
}
```

**Por que isso funciona**

* `CreateStyle()` retorna um estilo isolado que não afetará outras células.  
* Definir `ForegroundColor` junto com `Pattern = BackgroundType.Solid` preenche o fundo da célula.  
* A operação módulo (`i % 2`) cria o efeito alternado necessário para **apply alternating row colors**.

## Passo 4: Importar o DataTable com o array de estilos

Agora importe os dados para a primeira planilha enquanto anexa o array de estilos pré‑construído. A sobrecarga `ImportDataTable` que aceita `Style[]` aplica cada estilo à linha correspondente.

```csharp
// Import the DataTable into the first worksheet, applying the style array
Worksheet sheet = workbook.Worksheets[0];
sheet.Cells.ImportDataTable(dataTable, true, "A1", rowStyles);
```

Pontos principais:

* `true` indica ao Aspose.Cells que escreva os cabeçalhos das colunas.  
* `"A1"` marca a célula superior‑esquerda onde os dados começam.  
* Fornecer `rowStyles` garante que cada linha importada receba a cor de fundo correta.

## Passo 5: Salvar a pasta de trabalho estilizada em disco

Por fim, persista a pasta de trabalho. Esta etapa cumpre o objetivo de **save excel file c#**.

```csharp
using System.IO;

// Define the output path – adjust as needed
string outputPath = Path.Combine(
    Environment.GetFolderPath(Environment.SpecialFolder.Desktop),
    "StyledReport.xlsx");

// Save the workbook
workbook.Save(outputPath);

Console.WriteLine($"Workbook saved to: {outputPath}");
```

Ao abrir `StyledReport.xlsx` você verá a linha de cabeçalho com estilo padrão e cada linha de dados colorida alternadamente em LightYellow e LightCyan.

## Exemplo completo em funcionamento

Copie, cole e execute o programa autônomo a seguir:



## O que você deve aprender a seguir?

Os tutoriais a seguir abordam tópicos intimamente relacionados que expandem as técnicas demonstradas neste guia. Cada recurso inclui exemplos de código completos e funcionais com explicações passo a passo para ajudá‑lo a dominar recursos adicionais da API e explorar abordagens de implementação alternativas em seus próprios projetos.

- [Aplicar cores de linhas alternadas no Excel com C# – Guia completo](/cells/english/net/excel-colors-and-background-settings/apply-alternating-row-colors-in-excel-with-c-complete-guide/)
- [Adicionar cor de fundo ao Excel – Estilos de linhas alternadas em C#](/cells/english/net/excel-colors-and-background-settings/add-background-color-excel-alternating-row-styles-in-c/)
- [Como adicionar cores de colunas alternadas no Excel usando C#](/cells/english/net/excel-colors-and-background-settings/how-to-add-alternating-column-colors-in-excel-using-c/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}