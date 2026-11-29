---
category: general
date: 2026-11-28
description: Converter xlsx para pptx usando Aspose.Cells em Java. Aprenda como salvar
  Excel como PowerPoint, exportar gráfico para PowerPoint e manter os gráficos editáveis.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- convert xlsx to pptx
- save excel as powerpoint
- export chart to powerpoint
- how to export excel to pptx
- save workbook as pptx
language: pt
lastmod: 2026-11-28
og_description: Converta xlsx para pptx usando Aspose.Cells. Este guia mostra como
  salvar o Excel como PowerPoint, exportar gráficos para PowerPoint e manter o gráfico
  editável.
og_image_alt: Diagram illustrating the convert xlsx to pptx workflow in a Java IDE
og_title: Converter xlsx para pptx com Aspose.Cells – tutorial Java passo a passo
schemas:
- author: Aspose
  dateModified: '2026-11-28'
  description: Convert xlsx to pptx using Aspose.Cells in Java. Learn how to save
    Excel as PowerPoint, export chart to PowerPoint, and keep charts editable.
  headline: Convert xlsx to pptx with Aspose.Cells – complete Java guide
  type: TechArticle
- description: Convert xlsx to pptx using Aspose.Cells in Java. Learn how to save
    Excel as PowerPoint, export chart to PowerPoint, and keep charts editable.
  name: Convert xlsx to pptx with Aspose.Cells – complete Java guide
  steps:
  - name: Maven
    text: '```xml <dependency> <groupId>com.aspose</groupId> <artifactId>aspose-cells</artifactId>
      <version>24.9</version> <!-- Use the latest stable version --> </dependency>
      ```'
  - name: Gradle
    text: '```groovy implementation ''com.aspose:aspose-cells:24.9'' ```'
  - name: Can I convert a workbook with multiple worksheets?
    text: Yes. Each worksheet becomes a separate slide. If a sheet has no chart, Aspose.Cells
      adds a blank slide, which you can later delete manually or programmatically.
  - name: What about password‑protected workbooks?
    text: 'Load the workbook with a password:'
  - name: Do I need a license for large files?
    text: The evaluation version works for files up to 5 MB. For production workloads,
      obtain a commercial license to remove size limits and watermarks.
  - name: How to keep original column widths in PowerPoint?
    text: Use `PptxSaveOptions.setPreserveColumnWidths(true)`. This ensures that any
      data tables embedded in the slide keep the same visual layout as in Excel.
  type: HowTo
tags:
- Aspose.Cells
- Java
- Excel‑to‑PowerPoint
- chart export
title: Converter xlsx para pptx com Aspose.Cells – guia completo em Java
url: /pt/java/excel-import-export/convert-xlsx-to-pptx-with-aspose-cells-complete-java-guide/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Converter xlsx para pptx com Aspose.Cells – guia completo em Java

Se você precisa **converter xlsx para pptx** preservando gráficos editáveis, este tutorial mostra exatamente como fazer. Usando Aspose.Cells para Java, você pode **salvar Excel como PowerPoint** em uma única linha de código, tornando o gráfico e quaisquer objetos OLE incorporados totalmente editáveis no PowerPoint.

Percorreremos todo o processo — desde a adição da biblioteca ao seu projeto, carregamento da pasta de trabalho, até a exportação final como um arquivo PPTX. Ao final, você será capaz de **exportar gráfico para PowerPoint** e manter a interatividade original intacta.

## O que você precisará

- Java 17 ou superior (o código também funciona com Java 8+)  
- Maven ou Gradle para gerenciamento de dependências (opcional, mas recomendado)  
- Um arquivo Excel (`.xlsx`) que contenha ao menos um gráfico ou objeto OLE  
- Uma licença do Aspose.Cells para Java (a avaliação gratuita serve para testes)  

> **Dica profissional:** Se você pretende executar isso em um servidor de CI, armazene o arquivo de licença em um local seguro e carregue‑o programaticamente para evitar marcas d'água de avaliação.

## Etapa 1: Adicionar Aspose.Cells ao seu projeto

### Maven

```xml
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-cells</artifactId>
    <version>24.9</version> <!-- Use the latest stable version -->
</dependency>
```

### Gradle

```groovy
implementation 'com.aspose:aspose-cells:24.9'
```

Adicionar a dependência torna as classes `Workbook` e `SaveFormat` disponíveis, essenciais para a operação de **converter xlsx para pptx**.

## Etapa 2: Carregar a pasta de trabalho Excel que contém o gráfico

```java
import com.aspose.cells.*;

public class EditableChartToPptx {
    public static void main(String[] args) throws Exception {
        // Load the .xlsx file that holds the chart and any embedded OLE objects
        Workbook workbook = new Workbook("YOUR_DIRECTORY/ChartWithOle.xlsx");
```

*Por que isso importa:*  
O objeto `Workbook` representa todo o arquivo Excel na memória. Quando o arquivo inclui um gráfico, o Aspose.Cells trata o gráfico como um objeto de desenho nativo, que pode ser posteriormente mapeado para a forma de slide do PowerPoint.

## Etapa 3: (Opcional) Configurar opções de salvamento

Na maioria dos cenários você não precisa de opções especiais — o Aspose.Cells mantém o gráfico editável automaticamente. Se quiser controlar a qualidade da imagem ou o tamanho do slide, pode usar `PptxSaveOptions`:

```java
        // Optional: fine‑tune the PPTX output
        PptxSaveOptions options = new PptxSaveOptions();
        options.setSlideSize(PptxSaveOptions.SlideSize.A4); // example: set slide size to A4
        // No need to set anything else for editability
```

Omitir as opções funciona perfeitamente para uma conversão direta de **salvar pasta de trabalho como pptx**.

## Etapa 4: Salvar a pasta de trabalho como um arquivo PPTX

```java
        // Save the workbook as PowerPoint; charts and OLE objects stay editable
        workbook.save("YOUR_DIRECTORY/ChartEditable.pptx", SaveFormat.PPTX);
    }
}
```

*Explicação:*  
`SaveFormat.PPTX` indica ao Aspose.Cells que deve gerar uma apresentação PowerPoint. Internamente a biblioteca converte cada planilha Excel em um slide e mapeia os gráficos para objetos de gráfico do PowerPoint, preservando sua editabilidade. Esse é o núcleo de **como exportar excel para pptx**.

## Etapa 5: Verificar o resultado

1. Abra `ChartEditable.pptx` no Microsoft PowerPoint.  
2. Clique no gráfico — você deverá ver a interface nativa de edição de gráficos do PowerPoint (séries de dados, eixos, etc.).  
3. Se a pasta de trabalho continha um objeto OLE incorporado (por exemplo, outro arquivo Excel), dê um duplo‑clique nele; o PowerPoint abrirá o editor incorporado.

Se o gráfico aparecer como uma imagem estática, verifique se você está usando a versão mais recente do Aspose.Cells e se o arquivo Excel original realmente contém um objeto de gráfico, não uma foto.

## Perguntas comuns e casos de borda

### Posso converter uma pasta de trabalho com várias planilhas?
Sim. Cada planilha se torna um slide separado. Se uma planilha não possuir gráfico, o Aspose.Cells adiciona um slide em branco, que pode ser excluído manualmente ou programaticamente.

### E quanto a pastas de trabalho protegidas por senha?
Carregue a pasta de trabalho com uma senha:

```java
LoadOptions loadOptions = new LoadOptions(LoadFormat.XLSX);
loadOptions.setPassword("mySecret");
Workbook protectedWb = new Workbook("Protected.xlsx", loadOptions);
```

Em seguida, salve como PPTX conforme mostrado anteriormente. A senha **não** afeta a editabilidade dos gráficos no arquivo PowerPoint resultante.

### Preciso de licença para arquivos grandes?
A versão de avaliação funciona para arquivos de até 5 MB. Para cargas de produção, adquira uma licença comercial para remover limites de tamanho e marcas d'água.

### Como manter as larguras de coluna originais no PowerPoint?
Use `PptxSaveOptions.setPreserveColumnWidths(true)`. Isso garante que quaisquer tabelas de dados incorporadas no slide mantenham o mesmo layout visual do Excel.

## Exemplo completo em funcionamento

```java
import com.aspose.cells.*;

public class EditableChartToPptx {
    public static void main(String[] args) throws Exception {
        // 1️⃣ Load the workbook that contains the chart and any OLE objects
        Workbook workbook = new Workbook("YOUR_DIRECTORY/ChartWithOle.xlsx");

        // 2️⃣ (Optional) Set PPTX-specific options – not required for editability
        PptxSaveOptions options = new PptxSaveOptions();
        options.setPreserveColumnWidths(true); // keep table layout if needed

        // 3️⃣ Save the workbook as a PowerPoint presentation
        workbook.save("YOUR_DIRECTORY/ChartEditable.pptx", SaveFormat.PPTX);
        // The resulting PPTX keeps the chart fully editable
    }
}
```

**Saída esperada:** Um arquivo chamado `ChartEditable.pptx` aparece em `YOUR_DIRECTORY`. Ao abri‑lo no PowerPoint, cada planilha será exibida como um slide, com qualquer gráfico renderizado como um objeto de gráfico editável do PowerPoint.

## Conclusão

Agora você sabe como **converter xlsx para pptx** usando Aspose.Cells para Java, mantendo gráficos e objetos OLE totalmente editáveis. Essa abordagem é a maneira mais confiável de **salvar Excel como PowerPoint**, e também responde à pergunta comum **como exportar excel para pptx**.  

Em seguida, explore tópicos relacionados como **exportar gráfico para PowerPoint** com temas personalizados, ou automatize conversões em lote de múltiplas pastas de trabalho usando o mesmo padrão. Experimente `PptxSaveOptions` para ajustar tamanho do slide, qualidade da imagem e layout, e você terá um pipeline pronto para produção de transformações de Excel para PowerPoint.

## O que você deve aprender a seguir?

Os tutoriais a seguir cobrem tópicos intimamente relacionados que ampliam as técnicas demonstradas neste guia. Cada recurso inclui exemplos de código completos com explicações passo a passo para ajudá‑lo a dominar recursos adicionais da API e explorar abordagens alternativas em seus próprios projetos.

- [How to Save PPTX from Excel – Complete Guide to Export Excel Sheet PowerPoint](/cells/english/java/integration-interoperability/how-to-save-pptx-from-excel-complete-guide-to-export-excel-s/)
- [How to convert Excel to PowerPoint with Aspose.Cells for Java](/cells/english/java/integration-interoperability/how-to-convert-excel-to-powerpoint-with-aspose-cells-for-jav/)
- [How to export Excel sheet to PowerPoint with Aspose.Cells in Java](/cells/english/java/excel-import-export/how-to-export-excel-sheet-to-powerpoint-with-aspose-cells-in/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}