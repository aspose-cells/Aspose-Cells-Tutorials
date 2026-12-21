---
category: general
date: 2026-12-20
description: Exportar Excel para HTML usando Java e Grid.js para uma página web interativa.
  Siga este guia passo a passo com código completo e explicações.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- export excel to html
- Grid.js rendering
- collaborative mode
- Aspose.Cells
- interactive HTML table
language: pt
lastmod: 2026-12-20
og_description: Exportar Excel para HTML usando Java e Grid.js. Aprenda como criar
  uma tabela HTML interativa com modo colaborativo em apenas alguns passos.
og_image_alt: Screenshot of an Excel file rendered as an interactive Grid.js HTML
  table
og_title: Exportar Excel para HTML com Grid.js em Java – guia completo
schemas:
- author: Aspose
  dateModified: '2026-12-20'
  description: Export Excel to HTML using Java and Grid.js for an interactive web
    page. Follow this step‑by‑step guide with complete code and explanations.
  headline: How to export Excel to HTML with Grid.js in Java
  type: TechArticle
- description: Export Excel to HTML using Java and Grid.js for an interactive web
    page. Follow this step‑by‑step guide with complete code and explanations.
  name: How to export Excel to HTML with Grid.js in Java
  steps:
  - name: Open a terminal and navigate to the project root.
    text: Open a terminal and navigate to the project root.
  - name: Execute `mvn compile exec:java -Dexec.mainClass="com.example.excelhtml.ExcelToHtmlExporter"`.
    text: Execute `mvn compile exec:java -Dexec.mainClass="com.example.excelhtml.ExcelToHtmlExporter"`.
  - name: After the console prints “Export complete…”, open `gridjs.html` in a browser.
    text: After the console prints “Export complete…”, open `gridjs.html` in a browser.
  - name: '**Memory consumption** – Aspose.Cells streams data, but enabling `setPageSize`
      reduces the amount of HTML generated at once.'
    text: '**Memory consumption** – Aspose.Cells streams data, but enabling `setPageSize`
      reduces the amount of HTML generated at once.'
  - name: '**Formula evaluation** – By default, formulas are calculated before export.
      If you want the raw formula text, call `workbook.calculateFormula()` **after**
      loading, then set `renderOptions.setShowFormulas(true)`.'
    text: '**Formula evaluation** – By default, formulas are calculated before export.
      If you want the raw formula text, call `workbook.calculateFormula()` **after**
      loading, then set `renderOptions.setShowFormulas(true)`.'
  - name: '**Images and charts** – Grid.js does not render embedded images or charts.
      If you need them, export the workbook to a static HTML page (`HtmlSaveOptions`)
      as a fallback.'
    text: '**Images and charts** – Grid.js does not render embedded images or charts.
      If you need them, export the workbook to a static HTML page (`HtmlSaveOptions`)
      as a fallback.'
  type: HowTo
tags:
- excel
- html
- java
- gridjs
- file conversion
title: How to export Excel to HTML with Grid.js in Java
url: /pt/java/excel-import-export/how-to-export-excel-to-html-with-grid-js-in-java/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Como exportar Excel para HTML com Grid.js em Java

Se você precisa **exportar Excel para HTML** para uma visualização web interativa, este guia mostra exatamente como fazer isso com Java. Usando a biblioteca Aspose.Cells juntamente com as opções de renderização do Grid.js, você pode transformar uma planilha padrão `.xlsx` em uma página HTML totalmente funcional que suporta ordenação, paginação e edição colaborativa.

Exportar Excel para HTML é uma necessidade comum quando você deseja compartilhar relatórios, dashboards ou tabelas de dados sem forçar os usuários a instalar o Microsoft Excel. A solução abaixo funciona imediatamente, requer apenas uma dependência Maven e produz um arquivo HTML que pode ser colocado em qualquer servidor web.

Neste tutorial você aprenderá:

* Como carregar uma pasta de trabalho Excel a partir do disco.
* Como configurar a **renderização Grid.js** e habilitar o **modo colaborativo**.
* Como salvar a pasta de trabalho como uma **tabela HTML interativa**.
* Dicas para personalizar a saída e lidar com pastas de trabalho grandes.

## Pré‑requisitos

Antes de começar, certifique‑se de que você tem:

* JDK 17 ou mais recente instalado.
* Maven 3.6+ para gerenciamento de dependências.
* Um entendimento básico de programação Java.
* Um arquivo Excel (`Data.xlsx`) que você deseja converter.

> **Dica profissional:** A biblioteca Aspose.Cells for Java é comercial, mas oferece um modo de avaliação gratuito que adiciona uma marca d’água ao HTML gerado. Para uso em produção, obtenha uma licença para remover a marca d’água.

## Etapa 1: Adicionar a dependência Aspose.Cells

Adicione a seguinte entrada ao seu `pom.xml`. Isso traz a API **Aspose.Cells**, que inclui a classe `GridJsRenderOptions` usada para a **renderização Grid.js**.

```xml
<dependencies>
    <!-- Aspose.Cells for Java -->
    <dependency>
        <groupId>com.aspose</groupId>
        <artifactId>aspose-cells</artifactId>
        <version>24.10</version>
        <classifier>jdk17</classifier>
    </dependency>
</dependencies>
```

> **Por que esta etapa é importante:** Sem a biblioteca você não pode acessar a classe `Workbook` ou as opções de renderização que habilitam a saída da **tabela HTML interativa**.

## Etapa 2: Criar uma classe Java para realizar a conversão

Abaixo está um programa Java completo e executável chamado `ExcelToHtmlExporter`. Ele demonstra o processo de três etapas para **exportar Excel para HTML** usando Grid.js.

```java
package com.example.excelhtml;

import com.aspose.cells.*;

import java.io.IOException;

/**
 * Demonstrates how to export Excel to HTML with Grid.js rendering and collaborative mode.
 */
public class ExcelToHtmlExporter {

    /**
     * Main entry point.
     *
     * @param args command‑line arguments (not used)
     * @throws IOException if the output file cannot be written
     */
    public static void main(String[] args) throws IOException {
        // --------------------------------------------------------------------
        // Step 1: Load the workbook from a file
        // --------------------------------------------------------------------
        // Replace YOUR_DIRECTORY with the absolute or relative path where Data.xlsx resides.
        String inputPath = "YOUR_DIRECTORY/Data.xlsx";
        Workbook workbook = new Workbook(inputPath);
        System.out.println("Workbook loaded successfully.");

        // --------------------------------------------------------------------
        // Step 2: Configure Grid.js rendering options
        // --------------------------------------------------------------------
        GridJsRenderOptions renderOptions = new GridJsRenderOptions();

        // Enable collaborative mode so multiple users can edit the table simultaneously.
        renderOptions.setCollaborativeMode(true);

        // Optional: customize the theme (default is "light")
        // renderOptions.setTheme(GridJsRenderOptions.Theme.DARK);

        // Optional: limit the number of rows per page for better performance on large files.
        // renderOptions.setPageSize(500);

        System.out.println("Render options configured (collaborative mode enabled).");

        // --------------------------------------------------------------------
        // Step 3: Save the workbook as an interactive Grid.js HTML page
        // --------------------------------------------------------------------
        // The output HTML will include all necessary CSS/JS to render the table in a browser.
        String outputPath = "YOUR_DIRECTORY/gridjs.html";
        workbook.save(outputPath, renderOptions);
        System.out.println("Export complete. HTML saved to: " + outputPath);
    }
}
```

### Explicação do código

| Seção | O que faz | Por que importa |
|-------|-----------|-----------------|
| **Carregar a pasta de trabalho** | `new Workbook(inputPath)` lê o arquivo `.xlsx` para a memória. | Esta é a primeira etapa em qualquer conversão **Excel para HTML**; a biblioteca analisa fórmulas, estilos e dados. |
| **Configurar a renderização Grid.js** | `GridJsRenderOptions` indica ao Aspose.Cells que gere marcação compatível com **Grid.js**. Habilitar `setCollaborativeMode(true)` adiciona scripts de colaboração em tempo real. | Sem essas opções você obteria uma tabela HTML estática. O modo colaborativo transforma a página em uma superfície de edição ao vivo, útil para dashboards compartilhados entre equipes. |
| **Salvar como HTML** | `workbook.save(outputPath, renderOptions)` grava a página interativa. | Esta única chamada substitui dezenas de linhas de geração manual de HTML e garante que a saída reflita o layout original do Excel. |

## Etapa 3: Executar o programa e verificar o resultado

1. Abra um terminal e navegue até a raiz do projeto.  
2. Execute `mvn compile exec:java -Dexec.mainClass="com.example.excelhtml.ExcelToHtmlExporter"`.  
3. Após o console imprimir “Export complete…”, abra `gridjs.html` em um navegador.

Você deverá ver uma tabela interativa que:

* Permite ordenar colunas ao clicar no cabeçalho.  
* Suporta paginação se você habilitou `setPageSize`.  
* Permite que múltiplos usuários editem células simultaneamente quando a página é servida a partir de um servidor web (modo colaborativo).

**Captura de tela da saída esperada** (apenas ilustrativa):

![Tabela interativa do Grid.js gerada a partir do Excel](/images/gridjs-screenshot.png){alt="Tabela interativa do Grid.js gerada a partir do Excel"}

*Se a captura de tela não carregar, basta abrir o arquivo HTML gerado para visualizar a tabela ao vivo.*

## Personalizando a saída HTML

Embora as configurações padrão já produzam uma tabela limpa e responsiva, você pode querer ajustar a aparência ou o comportamento:

| Personalização | Trecho de código | Efeito |
|----------------|------------------|--------|
| Alterar tema para escuro | `renderOptions.setTheme(GridJsRenderOptions.Theme.DARK);` | Aplica um esquema de cores escuro que combina com sites em modo noturno. |
| Adicionar CSS customizado | `renderOptions.setCustomCss(".gridjs-table {font-size:14px;}");` | Permite ajustar fontes, bordas ou espaçamentos. |
| Restringir colunas | `renderOptions.setColumns(new int[]{0, 2, 4});` | Exporta apenas a primeira, terceira e quinta colunas, útil para privacidade. |
| Habilitar paginação no lado do servidor | `renderOptions.setServerSidePaging(true);` | Delegua a paginação ao backend para conjuntos de dados massivos. |

> **Por que essas opções são úteis:** Projetos reais frequentemente precisam alinhar a aparência da tabela com um framework UI existente (por exemplo, Bootstrap) ou limitar a exposição de dados por razões de segurança. A API de **renderização Grid.js** oferece esse controle sem JavaScript adicional.

## Lidando com pastas de trabalho grandes e casos extremos

Ao converter pastas de trabalho com milhares de linhas, considere o seguinte:

1. **Consumo de memória** – Aspose.Cells faz streaming dos dados, mas habilitar `setPageSize` reduz a quantidade de HTML gerada de uma vez.  
2. **Avaliação de fórmulas** – Por padrão, as fórmulas são calculadas antes da exportação. Se você quiser o texto bruto da fórmula, chame `workbook.calculateFormula()` **depois** de carregar, então defina `renderOptions.setShowFormulas(true)`.  
3. **Imagens e gráficos** – Grid.js não renderiza imagens ou gráficos incorporados. Se precisar deles, exporte a pasta de trabalho para uma página HTML estática (`HtmlSaveOptions`) como alternativa.

## Recapitulação do código-fonte completo

Para copiar e colar rapidamente, aqui está o programa inteiro novamente sem comentários:

```java
package com.example.excelhtml;

import com.aspose.cells.*;

import java.io.IOException;

public class ExcelToHtmlExporter {
    public static void main(String[] args) throws IOException {
        String inputPath = "YOUR_DIRECTORY/Data.xlsx";
        Workbook workbook = new Workbook(inputPath);

        GridJsRenderOptions renderOptions = new GridJsRenderOptions();
        renderOptions.setCollaborativeMode(true);

        String outputPath = "YOUR_DIRECTORY/gridjs.html";
        workbook.save(outputPath, renderOptions);
    }
}
```

Salve este arquivo como `ExcelToHtmlExporter.java`, ajuste os placeholders `YOUR_DIRECTORY` e execute o comando Maven mostrado anteriormente.

## Conclusão

Agora você sabe como **exportar Excel para HTML** usando Java, Aspose.Cells e **renderização Grid.js** com **modo colaborativo** habilitado. O processo resume‑se a carregar a pasta de trabalho, configurar as opções de renderização e salvar o resultado como uma página HTML interativa. A partir daqui você pode explorar personalizações adicionais — como temas escuros, paginação no lado do servidor ou exportação seletiva de colunas — para atender exatamente às necessidades do seu projeto.

**Próximos passos** que você pode tentar:

* Integrar o HTML gerado em uma aplicação web Spring Boot.  
* Usar a classe `HtmlSaveOptions` para uma exportação estática que inclua imagens e gráficos.  
* Combinar a **tabela HTML interativa** com um backend WebSocket para persistir edições de volta ao arquivo Excel original.

Bom código e aproveite transformar planilhas em experiências web prontas e colaborativas!

## O que você deve aprender a seguir?

Os tutoriais a seguir cobrem tópicos intimamente relacionados que ampliam as técnicas demonstradas neste guia. Cada recurso inclui exemplos de código completos e funcionais com explicações passo a passo para ajudá‑lo a dominar recursos adicionais da API e explorar abordagens alternativas em seus próprios projetos.

- [Export Excel to HTML Preserving Border Styles Using Aspose.Cells for Java](/cells/english/java/workbook-operations/aspose-cells-java-export-excel-html-border-styles/)
- [Export Excel to HTML using IStreamProvider & Aspose.Cells for Java: A Comprehensive Guide](/cells/english/java/workbook-operations/export-excel-html-streamprovider-aspose-cells-java/)
- [How to Export Excel Data to HTML5 Using Aspose.Cells Java](/cells/english/java/import-export/aspose-cells-java-export-excel-html5/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}