---
category: general
date: 2026-12-28
description: Exportar Excel para PPTX usando Aspose.Cells em C#. Aprenda como converter
  uma planilha do Excel para PowerPoint com formas editáveis em minutos.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- export excel to pptx
- convert excel worksheet to powerpoint
- how to export excel as powerpoint
- generate pptx from excel
language: pt
lastmod: 2026-12-28
og_description: Exportar Excel para PPTX com Aspose.Cells em C#. Este tutorial orienta
  você na conversão de uma planilha do Excel para PowerPoint, preservando formas editáveis
  e o layout.
og_image_alt: Screenshot of a PowerPoint slide generated from an Excel sheet using
  Aspose.Cells
og_title: Exportar Excel para PPTX – tutorial completo de C# para desenvolvedores
schemas:
- author: Aspose
  dateModified: '2026-12-28'
  description: Export Excel to PPTX using Aspose.Cells in C#. Learn how to convert
    an Excel worksheet to PowerPoint with editable shapes in minutes.
  headline: Export Excel to PPTX with Aspose.Cells – step‑by‑step guide
  type: TechArticle
- description: Export Excel to PPTX using Aspose.Cells in C#. Learn how to convert
    an Excel worksheet to PowerPoint with editable shapes in minutes.
  name: Export Excel to PPTX with Aspose.Cells – step‑by‑step guide
  steps:
  - name: '**Create a new console project**'
    text: '**Create a new console project**'
  - name: '**Add the required NuGet packages**'
    text: '**Add the required NuGet packages**'
  - name: '**Copy `input.xlsx`** into the project root or a dedicated `data` folder.'
    text: '**Copy `input.xlsx`** into the project root or a dedicated `data` folder.'
  - name: '**Check shape editability** – Right‑click a shape in PowerPoint and choose
      **Edit Text**. If the option is available, the export succeeded.'
    text: '**Check shape editability** – Right‑click a shape in PowerPoint and choose
      **Edit Text**. If the option is available, the export succeeded.'
  - name: '**Missing shapes** – Ensure the original Excel shapes are not grouped with
      images; grouped objects may be rendered as a single image.'
    text: '**Missing shapes** – Ensure the original Excel shapes are not grouped with
      images; grouped objects may be rendered as a single image.'
  - name: '**Large ranges** – If the content looks cramped, increase the print area
      or adjust `FitToPages` to `(2,1)` to spread across two slides horizontally.'
    text: '**Large ranges** – If the content looks cramped, increase the print area
      or adjust `FitToPages` to `(2,1)` to spread across two slides horizontally.'
  type: HowTo
tags:
- Aspose.Cells
- C#
- PowerPoint automation
title: Exportar Excel para PPTX com Aspose.Cells – guia passo a passo
url: /pt/net/converting-excel-files-to-other-formats/export-excel-to-pptx-with-aspose-cells-step-by-step-guide/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Exportar Excel para PPTX com Aspose.Cells – guia passo a passo

Se você precisa **exportar Excel para PPTX**, este guia mostra como fazer isso com Aspose.Cells em C#. Seja para *converter uma planilha do Excel para PowerPoint* para uma apresentação de vendas ou incorporar dados ao vivo em uma apresentação, os passos a seguir permitem gerar um arquivo PPTX que mantém caixas de texto e formas editáveis.

Você aprenderá a configurar as opções de exportação, definir a área da planilha e produzir um slide que parece exatamente com a faixa de origem. O tutorial também aborda armadilhas comuns, como preservar a editabilidade das formas e ajustar grandes intervalos em um único slide. Ao final, você será capaz de **gerar PPTX a partir do Excel** em qualquer aplicação .NET.

## Pré-requisitos

* .NET 6.0 (ou .NET Framework 4.7.2+) instalado  
* Uma cópia licenciada de **Aspose.Cells** e **Aspose.Slides** (a avaliação gratuita funciona para testes)  
* Um IDE como Visual Studio 2022 ou VS Code com a extensão C#  
* Um arquivo Excel (`input.xlsx`) que contém os dados e formas que você deseja exportar  

> **Pro tip:** Mantenha sua pasta de trabalho Excel na mesma pasta do projeto para evitar problemas de resolução de caminhos durante o desenvolvimento.

## Exportar Excel para PPTX – configurando o projeto

1. **Criar um novo projeto de console**  

   ```bash
   dotnet new console -n ExcelToPptxDemo
   cd ExcelToPptxDemo
   ```

2. **Adicionar os pacotes NuGet necessários**  

   ```bash
   dotnet add package Aspose.Cells
   dotnet add package Aspose.Slides
   ```

3. **Copiar `input.xlsx`** para a raiz do projeto ou para uma pasta `data` dedicada.  

   Sua estrutura de arquivos deve ficar assim:

   ```
   ExcelToPptxDemo/
   ├─ Program.cs
   ├─ input.xlsx
   └─ ExcelToPptxDemo.csproj
   ```

## Etapa 1: Carregar a pasta de trabalho Excel que contém formas

A primeira linha de código abre a pasta de trabalho. Aspose.Cells lê o arquivo sem precisar que o Microsoft Office esteja instalado.

```csharp
using Aspose.Cells;
using Aspose.Slides;   // required for PPTX output

// Load the workbook
Workbook workbook = new Workbook("input.xlsx");
```

*Por que isso importa:* Carregar a pasta de trabalho dá acesso a planilhas, gráficos e quaisquer objetos de desenho (formas, caixas de texto) que você deseja manter editáveis no PowerPoint.

## Etapa 2: Configurar opções de exportação para manter formas editáveis

Ao converter Excel para PowerPoint, normalmente você deseja que as formas permaneçam editáveis; caso contrário, elas se tornam imagens estáticas. A classe `ImageOrPrintOptions` permite controlar esse comportamento.

```csharp
// Configure export options
ImageOrPrintOptions exportOptions = new ImageOrPrintOptions
{
    SaveFormat = SaveFormat.Pptx,          // Target format
    ExportEditableShapes = true            // Preserve TextBox/Shape editability
};
```

*Por que isso importa:* Definir `ExportEditableShapes = true` garante que o slide PPTX resultante contenha formas nativas do PowerPoint, não imagens achatadas. Isso é essencial para quem pretende ajustar o slide após a exportação.

## Etapa 3: Definir a área da planilha a ser exportada e ajustá‑la a um único slide

Você pode exportar a planilha inteira ou um intervalo específico. Aqui definimos uma área de impressão (`A1:G20`) e forçamos o conteúdo a caber em um slide.

```csharp
// Choose the first worksheet
Worksheet sheet = workbook.Worksheets[0];

// Define the printable area (adjust as needed)
sheet.PageSetup.PrintArea = "A1:G20";

// Fit the range to a single slide (1 page wide, 1 page tall)
sheet.PageSetup.FitToPages(1, 1);
```

*Por que isso importa:* O `PrintArea` limita a exportação às células de interesse, enquanto `FitToPages(1, 1)` escala o conteúdo para que não transborde para slides adicionais. Isso é um requisito comum ao *como exportar Excel como PowerPoint* para uma apresentação concisa.

## Etapa 4: Exportar o intervalo como um slide PPTX

Agora chamamos o método `ExportToImage` na coleção `Cells` da planilha. Embora o nome do método mencione “image”, ele respeita o `SaveFormat` que definimos e pode gerar um arquivo PPTX.

```csharp
// Export the defined range to PPTX
sheet.Cells.ExportToImage(
    startRow: 0,
    startColumn: 0,
    totalRows: sheet.Cells.MaxDataRow + 1,
    totalColumns: sheet.Cells.MaxDataColumn + 1,
    exportOptions,
    "output.pptx");
```

*Por que isso importa:* `ExportToImage` lê a matriz de células, renderiza-a usando as opções configuradas e grava um slide do PowerPoint totalmente editável em `output.pptx`. O método cria automaticamente um slide por configuração de layout de página, portanto, com `FitToPages(1,1)` você obtém exatamente um slide.

### Saída esperada

Abra `output.pptx` no Microsoft PowerPoint:

* O slide reflete o layout de `A1:G20` do arquivo Excel original.  
* Todas as caixas de texto, formas e gráficos aparecem como objetos nativos do PowerPoint, prontos para edição adicional.  
* Nenhuma perda de formatação — fontes, cores e bordas são preservadas.

## Etapa 5: Verificar editabilidade e solucionar problemas comuns

1. **Verificar a editabilidade da forma** – Clique com o botão direito em uma forma no PowerPoint e escolha **Edit Text**. Se a opção estiver disponível, a exportação foi bem‑sucedida.  
2. **Formas ausentes** – Certifique‑se de que as formas originais do Excel não estejam agrupadas com imagens; objetos agrupados podem ser renderizados como uma única imagem.  
3. **Intervalos grandes** – Se o conteúdo parecer apertado, aumente a área de impressão ou ajuste `FitToPages` para `(2,1)` para distribuir em dois slides horizontalmente.  

> **Pro tip:** Ao *gerar PPTX a partir do Excel* para um modelo corporativo, defina as margens de página da planilha para corresponder às configurações de margem do slide. Isso reduz a necessidade de reposicionamento manual posteriormente.

## Exemplo completo em funcionamento

Abaixo está o arquivo completo `Program.cs` que você pode copiar, colar e executar diretamente.



## O que você deve aprender a seguir?

Os tutoriais a seguir abordam tópicos intimamente relacionados que se baseiam nas técnicas demonstradas neste guia. Cada recurso inclui exemplos de código completos e funcionais com explicações passo a passo para ajudá‑lo a dominar recursos adicionais da API e explorar abordagens de implementação alternativas em seus próprios projetos.

- [Copy pivot table and export Excel to PPTX with Aspose.Cells](/cells/english/net/converting-excel-files-to-other-formats/copy-pivot-table-and-export-excel-to-pptx-with-aspose-cells/)
- [Export Excel Workbook and Worksheet Properties to HTML Using Aspose.Cells for .NET](/cells/english/net/workbook-operations/export-excel-properties-to-html-aspose-cells-net/)
- [How to Export Excel to HTML with Grid Lines Using Aspose.Cells for .NET](/cells/english/net/workbook-operations/export-excel-to-html-grid-lines-aspose-cells-net/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}