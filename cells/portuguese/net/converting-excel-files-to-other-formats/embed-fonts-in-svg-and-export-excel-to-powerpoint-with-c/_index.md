---
category: general
date: 2026-11-28
description: Incorpore fontes em SVG usando Aspose.Cells para .NET e aprenda como
  exportar Excel para PowerPoint, salvar a pasta de trabalho como SVG e preencher
  o Excel a partir de JSON em C#.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- embed fonts in svg
- export excel to powerpoint
- save workbook as svg
- populate excel from json
language: pt
lastmod: 2026-11-28
og_description: Incorpore fontes em SVG com Aspose.Cells para .NET, depois exporte
  o Excel para PowerPoint, salve a pasta de trabalho como SVG e preencha o Excel a
  partir de JSON usando C#.
og_image_alt: Screenshot showing an SVG file with embedded fonts generated from a
  C# workbook
og_title: Incorporar fontes em SVG e exportar Excel para PowerPoint – Guia C#
schemas:
- author: Aspose
  dateModified: '2026-11-28'
  description: Embed fonts in SVG using Aspose.Cells for .NET and learn how to export
    Excel to PowerPoint, save workbook as SVG, and populate Excel from JSON in C#.
  headline: Embed fonts in SVG and export Excel to PowerPoint with C#
  type: TechArticle
- description: Embed fonts in SVG using Aspose.Cells for .NET and learn how to export
    Excel to PowerPoint, save workbook as SVG, and populate Excel from JSON in C#.
  name: Embed fonts in SVG and export Excel to PowerPoint with C#
  steps:
  - name: Step‑by‑step implementation
    text: '```csharp using Aspose.Cells; using Aspose.Cells.Rendering;'
  - name: Code example
    text: '```csharp using Aspose.Cells;'
  - name: Step‑by‑step implementation
    text: '```csharp using Aspose.Cells; using Aspose.Cells.Export;'
  - name: Full walkthrough
    text: '```csharp using Aspose.Cells; using Aspose.Cells.SmartMarkers;'
  type: HowTo
tags:
- Aspose.Cells
- C#
- Excel automation
title: Incorporar fontes em SVG e exportar Excel para PowerPoint com C#
url: /pt/net/converting-excel-files-to-other-formats/embed-fonts-in-svg-and-export-excel-to-powerpoint-with-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Incorporar fontes em SVG e exportar Excel para PowerPoint com C#

Se você precisa **incorporar fontes em SVG** ao trabalhar com arquivos Excel em C#, este guia mostra uma solução completa, de ponta a ponta. Você também aprenderá como **exportar Excel para PowerPoint**, **salvar a pasta de trabalho como SVG**, e **preencher Excel a partir de JSON** usando Aspose.Cells para .NET.

Esses cenários são comuns ao criar painéis de relatórios, gerar gráficos imprimíveis ou automatizar apresentações orientadas a dados. Ao final do tutorial você terá quatro exemplos de código executáveis que podem ser inseridos em qualquer projeto .NET.

## Pré-requisitos

- .NET 6.0 ou posterior (o código também funciona com .NET Framework 4.7+)
- Pacote NuGet Aspose.Cells for .NET (`Install-Package Aspose.Cells`)
- Familiaridade básica com C# e sintaxe JSON
- Uma IDE como Visual Studio 2022 (qualquer editor que suporte arquivos .cs funciona)

---

![Exemplo de incorporação de fontes em SVG](/images/embed-fonts-svg.png){: .align-center }

*A imagem acima ilustra um arquivo SVG que contém dados de fonte incorporados, garantindo que o texto seja renderizado corretamente em qualquer dispositivo.*

## 1. Incorporar fontes em SVG com Aspose.Cells

Incorporar fontes garante que o SVG gerado tenha a mesma aparência em todos os navegadores, mesmo quando a máquina de destino não possui a tipografia original. Aspose.Cells oferece duas propriedades em `SvgSaveOptions` para isso:

- `EmbedFonts` – inclui os arquivos de fonte dentro do SVG.
- `FontVariationSelectors` – adiciona suporte a seletores de variação Unicode (útil para scripts complexos).

### Implementação passo a passo

```csharp
using Aspose.Cells;
using Aspose.Cells.Rendering;

// 1️⃣ Create a workbook (or load an existing one)
Workbook workbook = new Workbook();               // starts with a blank workbook
Worksheet sheet = workbook.Worksheets[0];
sheet.Cells["A1"].PutValue("Hello, world!");

// 2️⃣ Configure SVG save options to embed fonts
SvgSaveOptions svgOptions = new SvgSaveOptions
{
    EmbedFonts = true,                     // embed the font data
    FontVariationSelectors = true         // enable variation selector support (v25.9)
};

// 3️⃣ Save the workbook as an SVG file
string svgPath = @"C:\Temp\EmbeddedFont.svg";
workbook.Save(svgPath, svgOptions);
```

**Por que funciona:**  
`EmbedFonts` copia os arquivos de fonte referenciados pela pasta de trabalho para a seção `<defs>` do SVG. Quando um navegador carrega o arquivo, ele lê as definições `<font-face>` incorporadas e renderiza o texto exatamente como aparece no Excel. `FontVariationSelectors` garante que caracteres que exigem seletores de variação Unicode (por exemplo, emojis ou certos scripts asiáticos) sejam preservados.

**Armadilhas comuns**

- A pasta de trabalho de origem deve usar uma fonte que esteja instalada na máquina que executa o código; caso contrário, o Aspose não poderá incorporá‑la.
- Arquivos de fonte grandes aumentam o tamanho do SVG. Use apenas as fontes que realmente precisar.

---

## 2. Salvar pasta de trabalho como SVG (sem incorporação de fontes)

Às vezes você só precisa de um SVG leve e está disposto a depender das fontes instaladas no visualizador. A mesma classe `SvgSaveOptions` permite desativar a incorporação.

### Exemplo de código

```csharp
using Aspose.Cells;

Workbook wb = new Workbook(@"C:\Data\Sample.xlsx");

// Disable font embedding for a smaller file
SvgSaveOptions opts = new SvgSaveOptions
{
    EmbedFonts = false,
    FontVariationSelectors = false
};

wb.Save(@"C:\Output\Sample.svg", opts);
```

**Resultado:** O `Sample.svg` gerado contém elementos de texto simples que referenciam os nomes originais das famílias de fontes. Se o visualizador não possuir essas fontes, o texto será substituído pela fonte padrão do sistema.

---

## 3. Exportar Excel para PowerPoint mantendo objetos OLE editáveis

Apresentações PowerPoint frequentemente precisam incorporar gráficos, tabelas ou outros objetos OLE que permaneçam editáveis após a exportação. `PresentationExportOptions` do Aspose.Cells fornece uma única opção para preservar o conteúdo OLE.

### Implementação passo a passo

```csharp
using Aspose.Cells;
using Aspose.Cells.Export;

// Load a workbook that contains an OLE object (e.g., an embedded Word document)
Workbook wb = new Workbook(@"C:\Data\OleObject.xlsx");

// Configure export options to retain OLE objects
PresentationExportOptions pptOptions = new PresentationExportOptions
{
    ExportOleObjects = true   // keep OLE objects editable in the PPTX
};

// Save as PowerPoint presentation
wb.Save(@"C:\Output\ExcelToPpt.pptx", SaveFormat.Pptx, pptOptions);
```

**Explicação:**  
Quando `ExportOleObjects` está `true`, cada objeto OLE da planilha é convertido em uma forma nativa do PowerPoint que preserva o arquivo incorporado original. Os usuários podem clicar duas vezes na forma no PowerPoint para abrir o conteúdo OLE em seu aplicativo de origem (Word, Excel etc.) e editá‑lo diretamente.

**Dicas**

- Verifique se o visualizador de PowerPoint de destino suporta edição de OLE (o PowerPoint desktop suporta; alguns visualizadores online podem não suportar).
- Objetos OLE grandes aumentam o tamanho do PPTX; considere comprimir imagens antes de incorporá‑las.

---

## 4. Preencher Excel a partir de JSON usando Smart Marker (master‑detail)

Smart Marker permite mesclar dados JSON, XML ou DataTable em um modelo Excel sem escrever código de loop. A opção `RepeatWorksheet` cria uma nova planilha para cada registro mestre, o que é perfeito para relatórios master‑detail, como pedidos com itens de linha.

### Guia completo

```csharp
using Aspose.Cells;
using Aspose.Cells.SmartMarkers;

// 1️⃣ Sample JSON representing master records with detail lines
string json = @"
[
  {
    ""OrderId"": 1,
    ""Customer"": ""Acme Corp"",
    ""Lines"": [
      { ""Item"": ""Widget A"", ""Qty"": 2, ""Price"": 9.99 },
      { ""Item"": ""Widget B"", ""Qty"": 1, ""Price"": 19.99 }
    ]
  },
  {
    ""OrderId"": 2,
    ""Customer"": ""Beta Ltd"",
    ""Lines"": [
      { ""Item"": ""Gadget C"", ""Qty"": 5, ""Price"": 4.99 }
    ]
  }
]";

// 2️⃣ Load the Excel template that contains Smart Marker tags
// Example tags in TemplateSheet.xlsx:
//   ${OrderId}   ${Customer}
//   ${Lines.Item}   ${Lines.Qty}   ${Lines.Price}
SmartMarkerProcessor sm = new SmartMarkerProcessor(new Workbook(@"C:\Templates\TemplateSheet.xlsx"));

// Enable worksheet repetition for each master record
sm.Options.RepeatWorksheet = true;

// 3️⃣ Process the JSON and generate the result workbook
sm.Process(json);

// 4️⃣ Save the populated workbook
sm.Workbook.Save(@"C:\Output\MasterDetailResult.xlsx");
```

**Como funciona:**  
Smart Marker varre o modelo em busca de marcadores cercados por `${}`. Quando `RepeatWorksheet` está `true`, o processador clona a planilha‑modelo para cada objeto JSON de nível superior (cada pedido). Dentro de cada planilha clonada, o array `Lines` é expandido em uma tabela, criando um layout clássico master‑detail.

**Casos de borda a considerar**

- Se a estrutura JSON contiver valores nulos, Smart Marker grava células vazias; você pode personalizar esse comportamento com `sm.Options.NullValue`.
- Cargas JSON grandes podem causar alto consumo de memória; considere transmitir os dados ou processá‑los em lotes.

---

## 5. Juntando tudo – um projeto de exemplo completo

Abaixo está um aplicativo console mínimo que demonstra todos os quatro cenários em um único executável. Você pode executá‑lo após ajustar os caminhos de arquivo.



## O que você deve aprender a seguir?

Os tutoriais a seguir abordam tópicos intimamente relacionados que ampliam as técnicas demonstradas neste guia. Cada recurso inclui exemplos de código completos e funcionais com explicações passo a passo para ajudá‑lo a dominar recursos adicionais da API e explorar abordagens alternativas de implementação em seus próprios projetos.

- [Como incorporar fontes em SVG ao converter arquivos Excel para SVG e PowerPoint](/cells/english/net/converting-excel-files-to-other-formats/how-to-embed-fonts-in-svg-when-converting-excel-files-to-svg/)
- [Salvar pasta de trabalho Excel como PDF com fontes personalizadas usando Aspose.Cells para .NET](/cells/english/net/workbook-operations/save-excel-workbook-pdf-custom-fonts-aspose-cells-net/)
- [Incorporar fontes em HTML – Exportar pasta de trabalho Excel para HTML com Aspose.Cells](/cells/english/net/exporting-excel-to-html-with-advanced-options/embed-fonts-in-html-export-excel-workbook-to-html-with-aspos/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}