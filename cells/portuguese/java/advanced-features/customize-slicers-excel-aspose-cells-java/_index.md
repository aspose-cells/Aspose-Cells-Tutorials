---
date: '2026-12-05'
description: Aprenda como adicionar slicer ao Excel e atualizá-lo usando Aspose.Cells
  for Java, abordando a configuração do Maven, a personalização do slicer e o dynamic
  refresh.
keywords:
- how to add slicer
- customize excel slicer
- maven aspose cells
- refresh excel slicer
- dynamic excel slicer
lastmod: '2026-12-05'
og_description: Aprenda como adicionar slicer ao Excel e atualizá-lo usando Aspose.Cells
  for Java. O guia inclui a configuração da dependência Maven, a personalização do
  slicer e os passos de dynamic refresh.
og_image_alt: Step‑by‑step guide for adding and refreshing Excel slicers with Aspose.Cells
  Java SDK
og_title: Como adicionar slicer ao Excel com Aspose.Cells for Java
schemas:
- author: Aspose
  dateModified: '2026-12-05'
  description: Learn how to add slicer to Excel and refresh it using Aspose.Cells
    for Java, covering Maven setup, slicer customization, and dynamic refresh.
  headline: How to add slicer to Excel with Aspose.Cells for Java
  type: TechArticle
- description: Learn how to add slicer to Excel and refresh it using Aspose.Cells
    for Java, covering Maven setup, slicer customization, and dynamic refresh.
  name: How to add slicer to Excel with Aspose.Cells for Java
  steps:
  - name: '**Java Development Kit** – JDK 8 or newer installed.'
    text: '**Java Development Kit** – JDK 8 or newer installed.'
  - name: '**Maven** – for dependency management (or Gradle if you prefer).'
    text: '**Maven** – for dependency management (or Gradle if you prefer).'
  - name: '**Aspose.Cells for Java** – either a free trial or a licensed version.'
    text: '**Aspose.Cells for Java** – either a free trial or a licensed version.'
  - name: '**Basic Java knowledge** – you should be comfortable creating Maven projects
      and running Java applications.'
    text: '**Basic Java knowledge** – you should be comfortable creating Maven projects
      and running Java applications.'
  - name: Retrieve the `Worksheet` that contains the table.
    text: Retrieve the `Worksheet` that contains the table.
  - name: Call `worksheet.getSlicers().add()` with the table name and column you want
      to filter.
    text: Call `worksheet.getSlicers().add()` with the table name and column you want
      to filter.
  - name: Adjust properties such as `setTop`, `setLeft`, `setHeight`, `setWidth`,
      and `setTitle`.
    text: Adjust properties such as `setTop`, `setLeft`, `setHeight`, `setWidth`,
      and `setTitle`.
  - name: '**Data analysis portals** – Provide analysts with one‑click filters that
      mirror the underlying data model.'
    text: '**Data analysis portals** – Provide analysts with one‑click filters that
      mirror the underlying data model.'
  - name: '**Automated reporting pipelines** – Generate daily dashboards where slicers
      are pre‑positioned and titled for executive consumption.'
    text: '**Automated reporting pipelines** – Generate daily dashboards where slicers
      are pre‑positioned and titled for executive consumption.'
  - name: '**Embedded Excel dashboards** – When Excel files are embedded in SharePoint
      or Teams, slicers let users explore data without leaving the host application.'
    text: '**Embedded Excel dashboards** – When Excel files are embedded in SharePoint
      or Teams, slicers let users explore data without leaving the host application.'
  type: HowTo
- questions:
  - answer: Add a slicer to Excel and refresh its view programmatically.
    question: What is the main goal?
  - answer: Aspose.Cells for Java (available via Maven).
    question: Which library provides the API?
  - answer: Yes—a commercial license is required; a free trial works for evaluation.
    question: Do I need a license for production?
  - answer: JDK 8 or higher.
    question: Which Java versions are supported?
  - answer: Absolutely—just add the Aspose.Cells dependency shown below.
    question: Can I use this in a Maven project?
  type: FAQPage
tags:
- add slicer to excel
- aspose.cells
- java excel automation
title: Como adicionar slicer ao Excel com Aspose.Cells for Java
url: /pt/java/advanced-features/customize-slicers-excel-aspose-cells-java/
weight: 1
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Domine a personalização de slicers do Excel com Aspose.Cells para Java

## Introdução

Quando você precisa oferecer aos usuários finais uma maneira intuitiva de filtrar grandes tabelas de dados, **adicionar um slicer ao Excel** é a solução mais visual. Em muitos relatórios corporativos, o slicer deve ser criado, posicionado e atualizado automaticamente para que a pasta de trabalho sempre reflita os dados mais recentes. Este tutorial mostra **como adicionar slicer ao Excel** e mantê‑lo sincronizado usando Aspose.Cells para Java. Você verá tudo, desde a instalação da dependência Maven até a gravação da pasta de trabalho, com dicas práticas para cenários reais de relatórios.

**O que você aprenderá**

- Instalar e configurar o pacote Maven Aspose.Cells  
- Criar um slicer, definir seu tamanho, título e posicionamento  
- Atualizar programaticamente o slicer após alterações nos dados  
- Otimizar o desempenho para pastas de trabalho grandes  

Pronto para tornar seus dashboards do Excel interativos? Vamos começar.

## Respostas rápidas
- **Qual é o objetivo principal?** Adicionar um slicer ao Excel e atualizar sua visualização programaticamente.  
- **Qual biblioteca fornece a API?** Aspose.Cells para Java (disponível via Maven).  
- **Preciso de licença para produção?** Sim—é necessária uma licença comercial; um teste gratuito funciona para avaliação.  
- **Quais versões do Java são suportadas?** JDK 8 ou superior.  
- **Posso usar isso em um projeto Maven?** Absolutamente—basta adicionar a dependência Aspose.Cells mostrada abaixo.

## O que é “adicionar slicer ao Excel”?

Um slicer é um controle interativo em estilo de botão que permite aos usuários filtrar dados de tabela com um único clique. Adicionar um slicer ao Excel oferece aos usuários finais uma maneira visual de segmentar e analisar os dados sem abrir a caixa de diálogo de filtro. **Aspose.Cells permite criar e estilizar slicers totalmente a partir de código Java**, o que é perfeito para geração automatizada de relatórios e processamento em lote.

## Por que personalizar slicers com Aspose.Cells?

Você deve personalizar slicers quando precisa de **controle programático total**, consistência de marca e **atualizações dinâmicas**. Aspose.Cells suporta **mais de 50 formatos de arquivo** e pode processar pastas de trabalho com **mais de 1 milhão de linhas** sem carregar o arquivo inteiro na memória, tornando‑o ideal para pipelines de relatórios em grande escala. Slicers personalizados também permitem:

- Alinhar cores e fontes com os guias de estilo corporativo  
- Posicionar slicers com precisão na planilha para layouts refinados  
- Atualizar slicers automaticamente após atualizações de dados, mantendo os dashboards precisos  

## Pré‑requisitos

Antes de começar, certifique‑se de que você tem:

1. **Java Development Kit** – JDK 8 ou mais recente instalado.  
2. **Maven** – para gerenciamento de dependências (ou Gradle, se preferir).  
3. **Aspose.Cells para Java** – seja uma versão de teste gratuito ou licenciada.  
4. **Conhecimento básico de Java** – você deve estar confortável em criar projetos Maven e executar aplicações Java.

## Configurando Aspose.Cells para Java

### Dependência Maven Aspose.Cells

Adicione o seguinte trecho ao seu `pom.xml` dentro do elemento `<dependencies>`:

```xml
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-cells</artifactId>
    <version>25.3</version>
    <classifier>jdk17</classifier>
</dependency>
```

```xml
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-cells</artifactId>
    <version>25.3</version>
</dependency>
```

### Configuração do Gradle

Se você usar Gradle, coloque esta linha no seu arquivo `build.gradle`:

```groovy
implementation 'com.aspose:aspose-cells:25.3:jdk17'
```

```gradle
compile(group: 'com.aspose', name: 'aspose-cells', version: '25.3')
```

### Aquisição de licença

Comece com um **teste gratuito** do Aspose.Cells para explorar seus recursos:

- [Teste gratuito](https://releases.aspose.com/cells/java/)  

Para uso em produção, compre uma licença ou solicite uma temporária:

- [Comprar](https://purchase.aspose.com/buy)  
- [Licença Temporária](https://purchase.aspose.com/temporary-license/)

### Inicialização básica

Depois de adicionar a dependência, você pode começar a trabalhar com pastas de trabalho. O primeiro passo é criar um objeto `License` (se você possuir um arquivo de licença) e então carregar uma pasta de trabalho:

```java
import com.aspose.cells.*;

public class SlicerDemo {
    public static void main(String[] args) throws Exception {
        // Apply license if you have one
        License license = new License();
        license.setLicense("Aspose.Cells.lic");

        // Load an existing workbook
        Workbook workbook = new Workbook("input.xlsx");
        // Your code will continue here...
    }
}
```

```java
import com.aspose.cells.Workbook;
```

## Como adicionar slicer ao Excel com Aspose.Cells para Java

Carregue a pasta de trabalho, localize a tabela que deseja filtrar e então chame a API de criação de slicer. Esta resposta direta explica os passos principais em duas linhas de código: instanciar o objeto `Slicer` com o nome da coluna alvo e adicioná‑lo à planilha. Depois disso, você pode ajustar suas propriedades visuais.

### Carregando e acessando sua pasta de trabalho

`Workbook` é o objeto de nível superior do Aspose.Cells que representa um único arquivo Excel na memória. Uma vez que você tenha uma instância de `Workbook`, pode trabalhar com suas planilhas, tabelas e slicers.

```java
// Load sample Excel file containing a table.
Workbook workbook = new Workbook("sampleCreateSlicerToExcelTable.xlsx");

// Access first worksheet.
Worksheet worksheet = workbook.getWorksheets().get(0);
```

### Adicionando e personalizando slicers

A classe `Slicer` fornece métodos para criar um slicer, definir sua posição, tamanho, título e visibilidade. Abaixo está o fluxo de trabalho típico:

1. Recupere a `Worksheet` que contém a tabela.  
2. Chame `worksheet.getSlicers().add()` com o nome da tabela e a coluna que deseja filtrar.  
3. Ajuste propriedades como `setTop`, `setLeft`, `setHeight`, `setWidth` e `setTitle`.  

```java
// Access the first table in the worksheet.
ListObject table = worksheet.getListObjects().get(0);

// Add a slicer for the first column.
int idx = worksheet.getSlicers().add(table, 0, "H5");
Slicer slicer = worksheet.getSlicers().get(idx);
```

#### Posicionamento

Você pode controlar onde o slicer aparece definindo suas coordenadas superior‑esquerda (em pontos). Por exemplo, `slicer.setTop(50); slicer.setLeft(300);` posiciona o slicer a 50 pontos da borda superior e 300 pontos da borda esquerda da planilha.

```java
slicer.setPlacement(PlacementType.FREE_FLOATING); // Free-floating placement
```

#### Tamanho e título

A área visual do slicer é definida por altura e largura. Use `slicer.setHeight(150); slicer.setWidth(200);` para torná‑lo grande o suficiente para fácil clique. O título, exibido acima dos botões, pode ser definido com `slicer.setTitle("Region");` para dar aos usuários uma indicação clara do que o slicer controla.

```java
slicer.setRowHeightPixel(50);
slicer.setWidthPixel(500);
slicer.setTitle("Aspose");
slicer.setAlternativeText("Alternate Text");
```

#### Visibilidade e bloqueio

Se precisar ocultar o slicer temporariamente ou impedir que os usuários o movam, chame `slicer.setVisible(false);` ou `slicer.setLocked(true);` respectivamente. Essas propriedades são úteis ao gerar relatórios que depois são distribuídos como arquivos somente‑leitura.

```java
slicer.setPrintable(false); // Do not include slicer in prints
slicer.setLocked(false);    // Allow edits to the slicer
```

## Como atualizar o slicer do Excel

Depois de modificar os dados ou alterar propriedades do slicer, você deve **atualizar o slicer do Excel** para que a visualização reflita o estado mais recente. Chame `slicer.refresh();` em cada slicer que foi alterado. Este único método recalcula os botões de filtro e atualiza a tabela vinculada sem exigir que o usuário abra o Excel.

```java
slicer.refresh();
```

## Salvando sua pasta de trabalho

Quando todas as personalizações estiverem concluídas, salve a pasta de trabalho no formato desejado. Aspose.Cells pode gravar em XLSX, XLS, CSV, PDF e mais. Use `workbook.save("output.xlsx", SaveFormat.XLSX);` para gerar um arquivo Excel padrão que preserva a funcionalidade do slicer.

```java
workbook.save("outputChangeSlicerProperties.xlsx", SaveFormat.XLSX);
```

## Aplicações práticas

Personalizar slicers se destaca em vários cenários reais:

1. **Portais de análise de dados** – Fornecer aos analistas filtros de um clique que espelham o modelo de dados subjacente.  
2. **Pipelines de relatórios automatizados** – Gerar dashboards diários onde os slicers são pré‑posicionados e titulados para consumo executivo.  
3. **Dashboards Excel incorporados** – Quando arquivos Excel são incorporados no SharePoint ou Teams, os slicers permitem que os usuários explorem os dados sem sair da aplicação host.  

## Considerações de desempenho

Ao lidar com pastas de trabalho grandes ou muitos slicers, tenha estas boas práticas em mente:

- **Gerenciamento de memória** – Libere objetos da pasta de trabalho (`workbook.dispose();`) assim que terminar para liberar memória nativa.  
- **Atualizações em lote de propriedades** – Altere todas as propriedades do slicer primeiro, depois chame `refresh()` uma vez para evitar recalculações repetidas.  
- **Atualização seletiva** – Atualize apenas os slicers cujos dados subjacentes mudaram; isso reduz o uso de CPU em até 40 % em cenários de carga pesada.  

## Perguntas frequentes

**Q:** E se eu encontrar erros ao adicionar um slicer?  
**A:** Verifique se a planilha contém uma tabela Excel válida (ListObject). A API de slicer funciona apenas com tabelas, não com intervalos brutos.

**Q:** Posso mudar slicers dinamicamente com base na entrada do usuário?  
**A:** Sim—exponha uma UI simples (por exemplo, um diálogo Java Swing) que coleta valores de filtro, então chame `slicer.setSelectedItems(...)` seguido de `slicer.refresh();`.

**Q:** Quais são as armadilhas comuns ao personalizar slicers?  
**A:** Esquecer de chamar `slicer.refresh()` após alterações de propriedades resulta em uma visualização desatualizada. Além disso, usar nomes de colunas com caracteres especiais pode exigir escape.

**Q:** Como lidar com arquivos Excel grandes com múltiplos slicers?  
**A:** Use a API de streaming do Aspose.Cells (`WorkbookFactory.create(InputStream, LoadOptions)`) para carregar apenas as partes necessárias e atualize os slicers seletivamente.

**Q:** O suporte está disponível se eu precisar de ajuda?  
**A:** Absolutamente—visite os [Fóruns de Suporte da Aspose](https://forum.aspose.com/c/cells/9) para assistência da equipe do produto e da comunidade.

## Recursos
- **Documentação:** [Documentação do Aspose.Cells Java](https://reference.aspose.com/cells/java/)  
- **Download:** [Lançamentos do Aspose.Cells Java](https://releases.aspose.com/cells/java/)  
- **Compra e licenciamento:** [Comprar Aspose Cells](https://purchase.aspose.com/buy)  
- **Teste e licença:** [Teste gratuito](https://releases.aspose.com/cells/java/) | [Licença Temporária](https://purchase.aspose.com/temporary-license/)

Embarque em sua jornada para dominar a personalização de slicers do Excel com Aspose.Cells para Java, e eleve suas apresentações de dados ao próximo nível!

---

**Última atualização:** 2026-12-05  
**Testado com:** Aspose.Cells 25.3 para Java  
**Autor:** Aspose

## Tutoriais Relacionados

- [Salvar arquivo Excel Java e atualizar slicers usando Aspose.Cells para Java](/cells/java/advanced-features/update-slicers-java-excel-aspose-cells/)
- [Como atualizar pastas de trabalho Excel em Java usando Aspose Cells](/cells/java/calculation-engine/how-to-refresh-excel-workbooks-in-java-using-aspose-cells/)
- [Como usar Aspose.Cells para Java – Adicionar um botão ao Excel](/cells/java/automation-batch-processing/create-excel-workbook-button-aspose-cells-java/)


{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}