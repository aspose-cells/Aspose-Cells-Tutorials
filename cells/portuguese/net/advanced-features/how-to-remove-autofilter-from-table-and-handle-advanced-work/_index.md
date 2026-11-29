---
category: general
date: 2026-11-28
description: Aprenda a remover o autofiltro de uma tabela, copiar um intervalo para
  a pasta de trabalho, exportar gráficos para o PowerPoint e salvar a pasta de trabalho
  como pptx, com exemplos de código completos.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- remove autofilter from table
- copy range to workbook
- export charts to powerpoint
- save workbook as pptx
language: pt
lastmod: 2026-11-28
og_description: Remover o autofiltro da tabela, copiar o intervalo para a pasta de
  trabalho, exportar os gráficos para o PowerPoint e salvar a pasta de trabalho como
  pptx com código C# claro e executável.
og_image_alt: Code editor showing removal of autofilter from table in a C# Aspose.Cells
  project
og_title: Remover autofiltro de tabelas e exportações da planilha mestre em C#
schemas:
- author: Aspose
  dateModified: '2026-11-28'
  description: Learn how to remove autofilter from table, copy range to workbook,
    export charts to Powerpoint, and save workbook as pptx with full code examples.
  headline: How to remove autofilter from table and handle advanced workbook tasks
    in C#
  type: TechArticle
tags:
- Aspose.Cells
- C#
- Excel automation
title: Como remover o autofiltro de uma tabela e lidar com tarefas avançadas de planilha
  em C#
url: /pt/net/advanced-features/how-to-remove-autofilter-from-table-and-handle-advanced-work/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Como remover autofilter de uma tabela e lidar com tarefas avançadas de planilha em C#

Se você precisa **remover autofilter de uma tabela** em um arquivo Excel, este guia mostra os passos exatos usando Aspose.Cells for .NET. Você também verá como **copiar intervalo para a pasta de trabalho**, **exportar gráficos para Powerpoint** e **salvar a pasta de trabalho como pptx** mantendo as formas editáveis. O código completo e executável está incluído para que você possa inseri‑lo em seu projeto e ver os resultados imediatamente.

Trabalhar com Excel programaticamente costuma envolver várias ações relacionadas — tabelas dinâmicas, gráficos e processamento de SmartMarker. Este tutorial cobre quatro cenários comuns, explica por que cada passo é importante e destaca casos extremos que você pode encontrar em pipelines de automação do mundo real.

## Pré‑requisitos

- .NET 6.0 ou posterior (o código também funciona com .NET Framework 4.7+)
- Aspose.Cells for .NET (versão 25.11 ou mais recente para usar `ExportEditableTextBoxes`)
- Familiaridade básica com C# e Visual Studio ou sua IDE preferida
- Pastas de amostra de planilhas colocadas em um diretório que você controla (substitua `YOUR_DIRECTORY` pelo seu caminho real)

---

## Como remover autofilter de uma tabela

A primeira tarefa é limpar o AutoFilter que um usuário pode ter aplicado a uma tabela Excel. Removê‑lo garante que processos subsequentes (por exemplo, exportação de dados ou SmartMarker) trabalhem com o conjunto de dados completo.

```csharp
using Aspose.Cells;

// Load the workbook that contains the table
Workbook wb = new Workbook("YOUR_DIRECTORY/ChartAndShapes.xlsx");

// Access the first worksheet and its first table
Worksheet ws = wb.Worksheets[0];
Table table = ws.Tables[0];

// Clear the AutoFilter by setting the property to null
table.AutoFilter = null;

// Save the workbook (optional, to verify the change)
wb.Save("YOUR_DIRECTORY/NoAutoFilter.xlsx");
```

**Por que isso funciona:**  
`Table.AutoFilter` contém a definição do filtro. Definir como `null` remove o filtro completamente, não apenas as linhas visíveis. A estrutura da tabela permanece intacta, portanto quaisquer fórmulas ou referências continuam a funcionar.

**Armadilha comum:**  
Se você chamar `table.AutoFilter.Clear()` em vez de definir a propriedade como `null`, a interface do filtro desaparece, mas o objeto de filtro subjacente persiste, o que ainda pode afetar operações posteriores. Sempre atribua `null` para limpar completamente.

---

## Como copiar intervalo para a pasta de trabalho preservando uma tabela dinâmica

Copiar um intervalo que contém uma tabela dinâmica pode ser complicado porque o cache da tabela dinâmica deve permanecer vinculado aos dados de origem. Aspose.Cells lida com isso com uma única chamada `CopyRange` que mantém a integridade da tabela dinâmica.

```csharp
using Aspose.Cells;

// Load the source workbook that holds the pivot table
Workbook srcWb = new Workbook("YOUR_DIRECTORY/Source.xlsx");

// Define the range that includes the pivot table (e.g., A1:G20)
Worksheet srcSheet = srcWb.Worksheets[0];
Range srcRange = srcSheet.Cells.CreateRange("A1:G20");

// Create a fresh workbook for the destination
Workbook dstWb = new Workbook();
Worksheet dstSheet = dstWb.Worksheets[0];

// Copy the range; the last parameter 'true' copies all objects, including the pivot
dstSheet.Cells.CopyRange(srcRange, 0, 0, true);

// Save the destination workbook
dstWb.Save("YOUR_DIRECTORY/CopyWithPivot.xlsx");
```

**Por que o parâmetro `true` importa:**  
Quando `CopyRange` recebe `true` para `copyStyle`, ele também copia objetos incorporados como tabelas dinâmicas, gráficos e imagens. Omiti‑lo criaria uma cópia estática sem a funcionalidade da tabela dinâmica.

**Caso extremo:**  
Se a pasta de trabalho de origem usar conexões de dados externas para a tabela dinâmica, garanta que o destino tenha acesso à mesma fonte de dados; caso contrário, a tabela dinâmica exibirá erros `#REF!`.

---

## Como exportar gráficos para Powerpoint e manter as formas editáveis

Exportar uma planilha que contém gráficos, caixas de texto ou outras formas para PowerPoint pode ser feito em uma única chamada. Definir `ExportEditableTextBoxes` torna o PPTX resultante editável, o que é essencial para ajustes de design posteriores.

```csharp
using Aspose.Cells;
using Aspose.Cells.Rendering;

// Load the workbook with charts and shapes
Workbook wb = new Workbook("YOUR_DIRECTORY/ChartAndShapes.xlsx");

// Configure export options to keep text boxes editable (available from v25.11)
PresentationExportOptions pptOptions = new PresentationExportOptions
{
    ExportEditableTextBoxes = true
};

// Export the first worksheet as an editable PowerPoint file
wb.Save("YOUR_DIRECTORY/EditableShapes.pptx", SaveFormat.Pptx, pptOptions);
```

**Por que você precisa de `ExportEditableTextBoxes`:**  
Por padrão, Aspose.Cells converte caixas de texto em imagens, o que bloqueia o conteúdo. Habilitar a opção preserva os objetos de desenho originais do Office, permitindo que os usuários finais editem o texto diretamente no PowerPoint.

**Dica:**  
Se você tiver várias planilhas para exportar, itere sobre `wb.Worksheets` e chame `Save` com um nome de arquivo exclusivo para cada planilha.

---

## Como salvar a pasta de trabalho como pptx com fidelidade total

Salvar uma pasta de trabalho inteira como um arquivo PPTX é útil para apresentações rápidas. O mesmo objeto `PresentationExportOptions` usado para formas editáveis também controla a fidelidade geral da conversão.

```csharp
using Aspose.Cells;
using Aspose.Cells.Rendering;

// Load the source workbook
Workbook wb = new Workbook("YOUR_DIRECTORY/ChartAndShapes.xlsx");

// Use the same options to keep shapes editable
PresentationExportOptions options = new PresentationExportOptions
{
    ExportEditableTextBoxes = true
};

// Save the workbook as PPTX (each worksheet becomes a slide)
wb.Save("YOUR_DIRECTORY/WorkbookAsPresentation.pptx", SaveFormat.Pptx, options);
```

**Resultado:**  
Cada planilha aparece como um slide individual. Gráficos, tabelas e formas mantêm sua formatação original, e quaisquer caixas de texto permanecem editáveis graças a `ExportEditableTextBoxes`.

**Quando usar isso:**  
- Criar decks de slides a partir de modelos financeiros automaticamente  
- Gerar apresentações de relatórios sem copiar‑colar manualmente  

---

## Bônus: Smart Marker – exportar um array JSON como valor de célula única

Às vezes você precisa incorporar uma carga JSON diretamente em uma célula para processamento posterior. A nova flag `ArrayAsSingle` trata um array JSON inteiro como um único valor de célula, em vez de expandi‑lo em várias linhas.

```csharp
using Aspose.Cells;
using Aspose.Cells.SmartMarker;

// Prepare JSON data (array of objects)
string json = "[{'Name':'John','Age':30},{'Name':'Anna','Age':28}]";

// Create a new workbook that will host the result
Workbook smartWb = new Workbook();
Worksheet smartSheet = smartWb.Worksheets[0];

// Initialise the SmartMarker processor
SmartMarkerProcessor smProcessor = new SmartMarkerProcessor(smartWb)
{
    Options = { ArrayAsSingle = true }   // Treat the whole array as one cell
};

// Process a template workbook (you can create a template with a Smart Marker placeholder)
smProcessor.Process("YOUR_DIRECTORY/Template.xlsx", json);

// Save the processed workbook
smartWb.Save("YOUR_DIRECTORY/SmartMarkerResult.xlsx");
```

**Por que `ArrayAsSingle` é útil:**  
Sem essa flag, Aspose.Cells expandiria o array JSON em várias linhas, o que pode não ser desejado quando você só precisa da string JSON bruta para chamadas de API ou registro de logs.

**Verificação:**  
Abra `SmartMarkerResult.xlsx` e você verá a string JSON exibida na célula onde o placeholder do Smart Marker foi inserido.

---

## Saída esperada e verificação

| Etapa | Arquivo esperado | O que verificar |
|------|------------------|-----------------|
| Remover autofilter | `NoAutoFilter.xlsx` | Nenhum dropdown de filtro na tabela; todas as linhas visíveis |
| Copiar intervalo | `CopyWithPivot.xlsx` | A tabela dinâmica funciona e reflete os mesmos dados de origem |
| Exportar gráficos | `EditableShapes.pptx` | Abra no PowerPoint → caixas de texto são selecionáveis e editáveis |
| Salvar como PPTX | `WorkbookAsPresentation.pptx` | Cada planilha aparece como um slide; gráficos mantêm a formatação |
| Smart Marker | `SmartMarkerResult.xlsx` | A célula contém a string completa do array JSON |

---

## Conclusão

Agora você sabe como **remover autofilter de uma tabela**, **copiar intervalo para a pasta de trabalho**, **exportar gráficos para Powerpoint** e **salvar a pasta de trabalho como pptx** usando Aspose.Cells for .NET. Esses trechos cobrem os casos extremos mais comuns — preservando tabelas dinâmicas, mantendo caixas de texto editáveis e lidando com arrays JSON como valores de célula única — para que você possa integrá‑los em fluxos de automação maiores com confiança.

**Próximos passos**

- Explore opções adicionais de `PresentationExportOptions` como `ExportChartAsImage` se precisar de gráficos rasterizados.  
- Combine a lógica de `copy range` com `SmartMarker` para gerar relatórios baseados em modelo que incluam tabelas dinâmicas.  
- Experimente as sobrecargas de `Workbook.Save` para exportar diretamente para PDF ou HTML para relatórios multiformato.  

Sinta‑se à vontade para adaptar os caminhos, índices de planilhas e cargas JSON ao seu ambiente. Feliz codificação!

## O que você deve aprender a seguir?

Os tutoriais a seguir abordam tópicos estreitamente relacionados que se baseiam nas técnicas demonstradas neste guia. Cada recurso inclui exemplos de código completos e funcionais com explicações passo a passo para ajudá‑lo a dominar recursos adicionais da API e explorar abordagens de implementação alternativas em seus próprios projetos.

- [Como remover autofilter de uma tabela no Excel usando Java](/cells/english/java/spreadsheet-automation/how-to-remove-autofilter-from-table-in-excel-using-java/)
- [Como copiar intervalo do Excel e exportá‑lo para PowerPoint usando Java](/cells/english/java/integration-interoperability/how-to-copy-range-from-excel-and-export-it-to-powerpoint-usi/)
- [Como salvar PPTX a partir do Excel – Guia completo para exportar planilha Excel para PowerPoint](/cells/english/java/integration-interoperability/how-to-save-pptx-from-excel-complete-guide-to-export-excel-s/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}