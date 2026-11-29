---
category: general
date: 2026-11-28
description: Como exportar txt do Excel com Aspose.Cells. Aprenda a definir dígitos
  significativos, manter dígitos significativos e salvar a pasta de trabalho como
  txt em poucos passos.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to export txt
- set significant digits
- keep significant digits
- export excel to txt
- save workbook as txt
language: pt
lastmod: 2026-11-28
og_description: Como exportar txt do Excel usando Aspose.Cells. Este guia mostra como
  definir dígitos significativos, manter dígitos significativos e salvar a pasta de
  trabalho como txt de forma eficiente.
og_image_alt: Screenshot of Java code that demonstrates how to export txt from Excel
  while preserving significant digits
og_title: Como exportar txt do Excel com Java – guia completo passo a passo
schemas:
- author: Aspose
  dateModified: '2026-11-28'
  description: How to export txt from Excel with Aspose.Cells. Learn to set significant
    digits, keep significant digits, and save workbook as txt in a few steps.
  headline: How to export txt from Excel using Java and Aspose.Cells
  type: TechArticle
- description: How to export txt from Excel with Aspose.Cells. Learn to set significant
    digits, keep significant digits, and save workbook as txt in a few steps.
  name: How to export txt from Excel using Java and Aspose.Cells
  steps:
  - name: Expected output
    text: 'After execution, open `output/SigDigits.txt`. You should see:'
  - name: Exporting an entire range
    text: If you need to **export excel to txt** for a specific range rather than
      the whole sheet, set the `setRange` property on `TxtSaveOptions`.
  - name: Using a custom delimiter
    text: 'By default Aspose.Cells separates columns with a tab character. To change
      the delimiter (e.g., to a comma), use:'
  - name: Handling empty cells
    text: 'Empty cells are written as empty strings. If you prefer a placeholder such
      as `NULL`, configure:'
  - name: Large workbooks
    text: 'When dealing with worksheets that contain millions of rows, enable streaming
      to reduce memory consumption:'
  type: HowTo
tags:
- Aspose.Cells
- Java
- TXT export
- Excel automation
title: Como exportar txt do Excel usando Java e Aspose.Cells
url: /pt/java/excel-import-export/how-to-export-txt-from-excel-using-java-and-aspose-cells/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Como exportar txt do Excel usando Java e Aspose.Cells

Se você precisa **como exportar txt** de uma pasta de trabalho Excel, este guia oferece uma solução completa. Você verá como definir dígitos significativos, manter dígitos significativos e, finalmente, salvar a pasta de trabalho como txt com apenas algumas linhas de código Java.

Exportar dados para arquivos de texto simples é uma necessidade comum para pipelines de dados, sistemas legados ou relatórios simples. O exemplo abaixo usa a biblioteca Aspose.Cells para Java, que oferece controle granular sobre o processo de conversão para TXT. Ao final deste tutorial você terá um programa executável que cria um arquivo Excel, formata valores numéricos com um número específico de dígitos significativos e grava o resultado em um arquivo TXT.

## Pré-requisitos

Antes de começar, certifique‑se de que você tem:

* Java Development Kit 17 (ou superior) instalado.
* Maven ou Gradle para gerenciar dependências.
* Uma licença ativa do Aspose.Cells para Java (uma avaliação gratuita funciona para testes).
* Familiaridade básica com a sintaxe Java e a estrutura de projetos Maven.

## Etapa 1: Configurar o projeto Maven

Crie um novo projeto Maven ou adicione a dependência Aspose.Cells a um projeto existente.

```xml
<!-- pom.xml snippet -->
<dependencies>
    <dependency>
        <groupId>com.aspose</groupId>
        <artifactId>aspose-cells</artifactId>
        <version>24.10</version> <!-- Use the latest stable version -->
    </dependency>
</dependencies>
```

Adicionar a dependência baixa a biblioteca e seus JARs transitivos, permitindo que você use a API sem manipular JARs manualmente.

## Etapa 2: Criar uma pasta de trabalho e gravar um pequeno valor numérico

O primeiro bloco de código cria um novo objeto `Workbook`, acessa a planilha padrão e coloca um número diminuto na célula **A1**. Esse valor demonstrará como a opção **set significant digits** influencia a saída.

```java
import com.aspose.cells.*;

public class TxtExportDemo {
    public static void main(String[] args) throws Exception {
        // Create a new workbook and get the first worksheet
        Workbook workbook = new Workbook();
        Worksheet sheet = workbook.getWorksheets().get(0);

        // Put a small numeric value into cell A1
        Cell cell = sheet.getCells().get("A1");
        cell.putValue(0.000123456789);
```

O método `putValue` armazena o número de ponto flutuante bruto. Neste ponto a pasta de trabalho ainda reside apenas na memória.

## Etapa 3: Configurar as opções de salvamento TXT para manter dígitos significativos

Aspose.Cells fornece a classe `TxtSaveOptions`, que permite controlar como os números são gravados em um arquivo de texto simples. O método `setSignificantDigitsCount` indica ao exportador para **keep significant digits** em vez de usar um formato decimal fixo.

```java
        // Configure TXT save options
        TxtSaveOptions txtOptions = new TxtSaveOptions();
        // Retain 5 significant digits when exporting
        txtOptions.setSignificantDigitsCount(5); // keep significant digits
```

Definir a contagem para `5` significa que a saída conterá os primeiros cinco dígitos não‑zero do valor original, independentemente de sua magnitude. Este é o cerne do requisito **export excel to txt** quando a precisão é importante.

## Etapa 4: Salvar a pasta de trabalho como txt usando as opções configuradas

Agora você invoca o método `save`, passando o caminho de arquivo desejado e a instância `TxtSaveOptions`. Esta etapa completa a operação **save workbook as txt**.

```java
        // Save the workbook as a TXT file
        String outputPath = "output/SigDigits.txt";
        workbook.save(outputPath, txtOptions);
    }
}
```

Executar o programa produz um arquivo chamado `SigDigits.txt` na pasta `output`. O arquivo contém uma única linha:

```
0.00012346
```

Observe que o número foi arredondado para cinco dígitos significativos (`12346`), que corresponde à configuração da **etapa 3**. Se você mudar `setSignificantDigitsCount` para `3`, o arquivo conterá `0.000123`.

## Exemplo completo em funcionamento

Abaixo está o arquivo fonte Java completo, pronto para compilar e executar. Nenhum código adicional é necessário.

```java
import com.aspose.cells.*;

public class TxtExportDemo {
    public static void main(String[] args) throws Exception {
        // Step 1: Create a new workbook and access the first worksheet
        Workbook workbook = new Workbook();
        Worksheet sheet = workbook.getWorksheets().get(0);

        // Step 2: Put a small numeric value into cell A1
        Cell cell = sheet.getCells().get("A1");
        cell.putValue(0.000123456789);

        // Step 3: Configure TXT save options to keep a specific number of significant digits
        TxtSaveOptions txtOptions = new TxtSaveOptions();
        txtOptions.setSignificantDigitsCount(5); // retain 5 significant digits

        // Step 4: Save the workbook as a TXT file using the configured options
        workbook.save("output/SigDigits.txt", txtOptions);
    }
}
```

### Saída esperada

Após a execução, abra `output/SigDigits.txt`. Você deverá ver:

```
0.00012346
```

O arquivo contém o valor numérico formatado com exatamente cinco dígitos significativos, demonstrando que o recurso **set significant digits** funciona como esperado.

## Por que usar dígitos significativos em vez de decimais fixos?

* **Integridade dos dados** – Alguns conjuntos de dados científicos ou financeiros exigem a mesma precisão relativa em várias ordens de magnitude. Decimais fixos podem truncar informações importantes ou adicionar zeros desnecessários.
* **Compatibilidade** – Sistemas legados que consomem texto simples frequentemente esperam números em notação científica ou com precisão específica. Controlar dígitos significativos permite atender a essas expectativas sem pós‑processamento.
* **Legibilidade** – Ao apresentar dados ao usuário final, menos dígitos, porém significativos, melhoram a clareza.

## Variações comuns e casos de borda

### Exportar um intervalo inteiro

Se você precisar **export excel to txt** para um intervalo específico em vez da planilha inteira, defina a propriedade `setRange` em `TxtSaveOptions`.

```java
txtOptions.setRange("A1:B10"); // only export cells A1 through B10
```

### Usar um delimitador personalizado

Por padrão o Aspose.Cells separa colunas com um caractere de tabulação. Para mudar o delimitador (por exemplo, para vírgula), use:

```java
txtOptions.setSeparator(',');
```

### Manipular células vazias

Células vazias são gravadas como strings vazias. Se preferir um placeholder como `NULL`, configure:

```java
txtOptions.setEmptyCellString("NULL");
```

### Pastas de trabalho grandes

Ao lidar com planilhas que contêm milhões de linhas, habilite streaming para reduzir o consumo de memória:

```java
txtOptions.setEnableMemoryOptimization(true);
```

## Dicas avançadas

* **Reutilize o mesmo objeto `TxtSaveOptions`** para múltiplas gravações se as regras de formatação permanecerem constantes. Isso evita a criação repetida de objetos.
* **Valide a saída** lendo o arquivo TXT gerado de volta em um `BufferedReader` e verificando o número de dígitos. Testes automatizados ajudam a garantir que a configuração **keep significant digits** nunca regresse.
* **Posicionamento da licença** – Coloque seu arquivo de licença Aspose.Cells (`Aspose.Total.lic`) na raiz do classpath. Chame `License license = new License(); license.setLicense("Aspose.Total.lic");` antes de criar a pasta de trabalho para evitar marcas d'água de avaliação.

## Conclusão

Agora você sabe **como exportar txt** de uma pasta de trabalho Excel usando Java e Aspose.Cells, como **definir dígitos significativos**, como **manter dígitos significativos** no arquivo exportado e como **salvar a pasta de trabalho como txt** com controle total sobre o formato de saída. Essa abordagem funciona tanto para exemplos de célula única quanto para grandes conjuntos de dados, oferecendo flexibilidade para adaptar o processo de exportação a diversos sistemas downstream.

Em seguida, explore tópicos relacionados como **export excel to csv**, **convert Excel to JSON with Aspose.Cells**, ou **apply custom number formats before export**. Cada um desses se baseia na mesma superfície de API e pode otimizar ainda mais seus fluxos de troca de dados.

Sinta‑se à vontade para experimentar diferentes contagens de dígitos, delimitadores e seleções de intervalo para atender exatamente aos requisitos do seu projeto. Boa codificação!

## O que você deve aprender a seguir?

Os tutoriais a seguir cobrem tópicos intimamente relacionados que se baseiam nas técnicas demonstradas neste guia. Cada recurso inclui exemplos de código completos com explicações passo a passo para ajudá‑lo a dominar recursos adicionais da API e explorar abordagens de implementação alternativas em seus próprios projetos.

- [Save Excel as txt – Complete C# Guide to Export Numbers with Significant Digits](/cells/english/net/converting-excel-files-to-other-formats/save-excel-as-txt-complete-c-guide-to-export-numbers-with-si/)
- [How to export Excel to TXT with limited significant digits using Java](/cells/english/java/excel-import-export/how-to-export-excel-to-txt-with-limited-significant-digits-u/)
- [Set Custom Cell Separator – Export Excel Table to TXT](/cells/english/java/excel-import-export/set-custom-cell-separator-export-excel-table-to-txt/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}