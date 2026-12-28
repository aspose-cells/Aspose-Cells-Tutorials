---
category: general
date: 2026-12-28
description: Crie uma pasta de trabalho do Excel em C# e nomeie a planilha do Excel
  ao gravar metadados personalizados. Siga este guia passo a passo para gerar um arquivo
  XLSB.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create excel workbook
- set worksheet name
- name excel worksheet
- create worksheet with name
- write custom metadata
language: pt
lastmod: 2026-12-28
og_description: Crie uma pasta de trabalho Excel em C# e nomeie a planilha Excel ao
  escrever metadados personalizados. Este tutorial mostra uma solução completa e executável.
og_image_alt: Create excel workbook illustration showing a saved XLSB file with custom
  metadata
og_title: Criar pasta de trabalho Excel e definir o nome da planilha em C# – guia
  completo
schemas:
- author: Aspose
  dateModified: '2026-12-28'
  description: Create excel workbook in C# and name excel worksheet while writing
    custom metadata. Follow this step‑by‑step guide to generate an XLSB file.
  headline: Create excel workbook and set worksheet name in C#
  type: TechArticle
- description: Create excel workbook in C# and name excel worksheet while writing
    custom metadata. Follow this step‑by‑step guide to generate an XLSB file.
  name: Create excel workbook and set worksheet name in C#
  steps:
  - name: Expected result
    text: '* A file named `output.xlsb` appears in the specified directory. * Opening
      the file in Excel shows a single sheet titled **DataSheet**. * In **File → Info
      → Properties → Advanced Properties → Custom**, you’ll find the two custom properties
      (`ReportId` = 12345, `GeneratedBy` = MyApp).'
  - name: Adding multiple worksheets with specific names
    text: 'If your report needs several sheets, repeat the `Add` method:'
  - name: Handling existing files
    text: Attempting to overwrite a file that is open in Excel throws an `IOException`.
      Wrap the `Save` call in a `try/catch` block and either close the file or choose
      a new name.
  - name: Setting worksheet‑level data
    text: 'To populate cells, use the `Cells` collection of a worksheet:'
  - name: Setting workbook‑level custom properties
    text: If you need metadata that applies to the whole workbook (as shown in Step
      3), keep using `workbook.CustomDocumentProperties`. There is no separate worksheet‑level
      custom‑property collection in Aspose.Cells.
  type: HowTo
tags:
- C#
- Aspose.Cells
- Excel automation
title: Criar pasta de trabalho do Excel e definir o nome da planilha em C#
url: /pt/net/excel-workbook/create-excel-workbook-and-set-worksheet-name-in-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Criar pasta de trabalho Excel e definir nome da planilha em C#

Se você precisa **criar pasta de trabalho excel** programaticamente, este guia mostra exatamente como. Você aprenderá a definir o nome da planilha, adicionar metadados personalizados e salvar o arquivo como uma pasta de trabalho binária XLSB — tudo em alguns passos concisos.

Trabalhar com arquivos Excel é uma necessidade comum para relatórios, exportação de dados ou geração automática de documentos. Este tutorial cobre tudo o que você precisa, desde a configuração do projeto até o arquivo final salvo, e utiliza a biblioteca Aspose.Cells porque ela lida com o formato XLSB sem exigir o Microsoft Office na máquina host.

## Pré-requisitos

Antes de começar, certifique‑se de que você tem:

* .NET 6.0 SDK ou posterior (o código também funciona com .NET Framework 4.6+).  
* Um ambiente de desenvolvimento como Visual Studio 2022 ou VS Code.  
* O pacote NuGet **Aspose.Cells for .NET** (`Install-Package Aspose.Cells`).  
* Permissão de gravação no diretório de saída que você especificará.

Nenhuma configuração adicional é necessária; a biblioteca já inclui todos os codecs necessários para XLSB.

## Etapa 1: Criar pasta de trabalho excel com Aspose.Cells

A primeira operação é instanciar um objeto **Workbook**. Esse objeto representa o arquivo Excel completo e fornece acesso à sua coleção de planilhas.

```csharp
using System;
using Aspose.Cells;

namespace ExcelDemo
{
    class Program
    {
        static void Main()
        {
            // Step 1: Create a new workbook instance
            Workbook workbook = new Workbook();

            // The workbook automatically contains one default worksheet at index 0
            Worksheet sheet = workbook.Worksheets[0];
```

Criar a pasta de trabalho dessa forma garante que o arquivo esteja **na memória** e pronto para modificações adicionais antes de gravá‑lo no disco.

## Etapa 2: Definir nome da planilha (set worksheet name)

Agora que você tem uma referência à planilha, pode **definir o nome da planilha**. Dar um nome significativo melhora a legibilidade quando os usuários abrirem o arquivo mais tarde.

```csharp
            // Step 2: Rename the default worksheet
            sheet.Name = "DataSheet";

            // Alternative: create a new worksheet with a specific name
            // Worksheet newSheet = workbook.Worksheets.Add("Summary");
```

A propriedade `Name` é a maneira mais direta de **nomear planilha excel**. Se precisar **criar planilha com nome** posteriormente, use a sobrecarga `Add(string)` conforme mostrado no comentário.

## Etapa 3: Gravar metadados personalizados (write custom metadata)

Pastas de trabalho Excel podem armazenar pares chave‑valor arbitrários chamados *propriedades de documento personalizadas*. Elas são úteis para rastrear IDs de relatório, informações do autor ou qualquer outro contexto de negócio.

```csharp
            // Step 3: Add custom document properties to the workbook
            workbook.CustomDocumentProperties.Add("ReportId", 12345);
            workbook.CustomDocumentProperties.Add("GeneratedBy", "MyApp");
```

A coleção `CustomDocumentProperties` se comporta como um dicionário. Cada entrada é persistida dentro do arquivo XLSX/XLSB e pode ser lida por outras ferramentas ou por execuções posteriores da sua aplicação.

## Etapa 4: Salvar a pasta de trabalho no formato binário XLSB

Por fim, persista a pasta de trabalho no disco usando o método `Save`. O enum `SaveFormat.Xlsb` indica ao Aspose.Cells que ele deve escrever um arquivo binário XLSB, que é mais compacto que o padrão XLSX.

```csharp
            // Step 4: Save the workbook as an XLSB file
            string outputPath = @"YOUR_DIRECTORY\output.xlsb";
            workbook.Save(outputPath, SaveFormat.Xlsb);

            Console.WriteLine($"Workbook saved successfully to {outputPath}");
        }
    }
}
```

Ao executar o programa, você verá uma mensagem no console confirmando a localização do arquivo recém‑criado.

### Resultado esperado

* Um arquivo chamado `output.xlsb` aparece no diretório especificado.  
* Abrir o arquivo no Excel mostra uma única planilha intitulada **DataSheet**.  
* Em **Arquivo → Informações → Propriedades → Propriedades avançadas → Personalizado**, você encontrará as duas propriedades personalizadas (`ReportId` = 12345, `GeneratedBy` = MyApp).

![Create excel workbook illustration](image.png){.align-center alt="Ilustração de criação de pasta de trabalho Excel mostrando um arquivo XLSB salvo com metadados personalizados"}

## Variações comuns e casos de borda

### Adicionar várias planilhas com nomes específicos

Se o seu relatório precisar de várias planilhas, repita o método `Add`:

```csharp
Worksheet summary = workbook.Worksheets.Add("Summary");
Worksheet details = workbook.Worksheets.Add("Details");
```

### Manipular arquivos existentes

Tentar sobrescrever um arquivo que está aberto no Excel lança uma `IOException`. Envolva a chamada `Save` em um bloco `try/catch` e feche o arquivo ou escolha um novo nome.

```csharp
try
{
    workbook.Save(outputPath, SaveFormat.Xlsb);
}
catch (IOException ex)
{
    Console.WriteLine("File is in use. Choose a different name or close the file.");
}
```

### Definir dados a nível de planilha

Para preencher células, use a coleção `Cells` de uma planilha:

```csharp
sheet.Cells["A1"].PutValue("Hello, world!");
sheet.Cells["B2"].PutValue(2024);
```

### Definir propriedades personalizadas a nível de pasta de trabalho

Se precisar de metadados que se apliquem a toda a pasta de trabalho (como mostrado na Etapa 3), continue usando `workbook.CustomDocumentProperties`. Não existe uma coleção separada de propriedades personalizadas a nível de planilha no Aspose.Cells.

## Dicas profissionais

* **Dica de desempenho:** Ao criar pastas de trabalho grandes, desative o cálculo automático (`workbook.Settings.CalculateFormula = false`) até que todos os dados estejam preenchidos.  
* **Dica de memória:** Para arquivos XLSB muito grandes, considere as APIs de streaming (`Workbook.CreateStream`) para evitar carregar o arquivo inteiro na memória.  
* **Dica de compatibilidade:** XLSB é suportado pelo Excel 2007 e versões posteriores. Se precisar suportar versões mais antigas, troque para `SaveFormat.Xlsx`.

## Conclusão

Agora você sabe como **criar pasta de trabalho excel**, **definir nome da planilha** e **gravar metadados personalizados** usando Aspose.Cells em C#. A solução completa demonstra um padrão limpo e reutilizável que pode ser estendido para relatórios com várias planilhas, metadados mais ricos ou formatos de saída alternativos como XLSX ou CSV.

Em seguida, você pode explorar:

* **preencher células com dados** (`sheet.Cells["A1"].PutValue("Hello")`);
* **aplicar estilos** (`Style style = workbook.CreateStyle(); style.Font.Color = System.Drawing.Color.Blue;`);
* **exportar para PDF** (`workbook.Save("report.pdf", SaveFormat.Pdf)`).

Esses tópicos se baseiam diretamente nos conceitos abordados aqui e ajudarão você a criar soluções Excel robustas e automatizadas para qualquer aplicação .NET. Feliz codificação!

## O que você deve aprender a seguir?

Os tutoriais a seguir abordam tópicos intimamente relacionados que ampliam as técnicas demonstradas neste guia. Cada recurso inclui exemplos de código completos e explicações passo a passo para ajudá‑lo a dominar recursos adicionais da API e explorar abordagens de implementação alternativas em seus próprios projetos.

- [Create Excel Workbook – Add Custom Properties and Save as XLSB](/cells/english/net/document-properties/create-excel-workbook-add-custom-properties-and-save-as-xlsb/)
- [Create Excel Workbook and Write Data in C# – Full Step‑by‑Step Guide](/cells/english/net/excel-workbook/create-excel-workbook-and-write-data-in-c-full-step-by-step/)
- [Create excel workbook and add date to worksheet in C#](/cells/english/net/excel-workbook/create-excel-workbook-and-add-date-to-worksheet-in-c/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}