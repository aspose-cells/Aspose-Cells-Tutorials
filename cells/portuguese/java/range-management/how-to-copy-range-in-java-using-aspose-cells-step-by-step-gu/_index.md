---
category: general
date: 2026-12-28
description: Como copiar intervalo em Java com Aspose.Cells. Aprenda a exportar células
  selecionadas, copiar células do Excel e duplicar dados de planilhas entre pastas
  de trabalho.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to copy range
- export selected cells
- copy excel cells
- copy range between workbooks
- duplicate worksheet data
language: pt
lastmod: 2026-12-28
og_description: Como copiar intervalo em Java com Aspose.Cells. Este guia mostra como
  exportar células selecionadas, copiar células do Excel e duplicar dados de planilha
  entre pastas de trabalho.
og_image_alt: Screenshot of Java code that copies a range of cells between Excel workbooks
og_title: Como copiar intervalo em Java – tutorial completo do Aspose.Cells
schemas:
- author: Aspose
  dateModified: '2026-12-28'
  description: How to copy range in Java with Aspose.Cells. Learn to export selected
    cells, copy excel cells, and duplicate worksheet data between workbooks.
  headline: How to copy range in Java using Aspose.Cells – step‑by‑step guide
  type: TechArticle
- description: How to copy range in Java with Aspose.Cells. Learn to export selected
    cells, copy excel cells, and duplicate worksheet data between workbooks.
  name: How to copy range in Java using Aspose.Cells – step‑by‑step guide
  steps:
  - name: Load the source workbook
    text: '```java import com.aspose.cells.*;'
  - name: Define the range you want to export selected cells
    text: '```java private static Range getSourceRange(Workbook source, String address)
      { // Access the first worksheet (index 0) – adjust if you need a different sheet.
      Worksheet sheet = source.getWorksheets().get(0); // Create a Range object that
      covers the address you specify. return sheet.getCells().create'
  - name: Copy the range to a new workbook
    text: '```java private static Workbook copyRangeToNewWorkbook(Range sourceRange)
      throws Exception { // Create an empty workbook that will receive the copied
      data. Workbook dest = new Workbook(); // Add a new worksheet named "Copy". The
      default sheet can be removed if you prefer. Worksheet destSheet = dest.'
  - name: Save the destination workbook
    text: '```java private static void saveDestination(Workbook dest, String outPath)
      throws Exception { // Saves the workbook in XLSX format. You can change the
      format by using a different extension. dest.save(outPath); } ```'
  - name: Full working example
    text: 'Putting the pieces together yields a concise program that demonstrates
      **copy range between workbooks**:'
  - name: Copying merged cells
    text: Merged cells are part of the range metadata. The `copyRange` call automatically
      reproduces the merge information. If you later need to unmerge them, call `destSheet.getCells().unmerge()`
      on the relevant area.
  - name: Preserving conditional formatting
    text: Conditional formatting rules attached to the source range travel with the
      copy operation. No extra code is required, but be aware that rules referencing
      external ranges may need adjustment after the copy.
  - name: Working with large files
    text: 'When copying ranges from workbooks larger than 100 MB, consider enabling
      **memory‑optimized loading**:'
  - name: Copying between different file formats
    text: Aspose.Cells supports XLS, XLSX, CSV, and ODS. The same code works; just
      change the file extensions in the `save` call. For CSV output, use `dest.save("out.csv",
      SaveFormat.CSV);`.
  type: HowTo
- questions:
  - answer: '`copyRange` works on a single worksheet at a time. To copy across sheets,
      repeat the process for each sheet and adjust the destination address accordingly.'
    question: Can I copy a range that spans multiple worksheets?
  - answer: The `copyRange` method overwrites any existing cells in the target area.
      If you need to preserve existing data, choose a destination address that does
      not intersect with populated cells.
    question: What if the destination workbook already contains data?
  - answer: 'Charts are not copied by `copyRange`. To duplicate charts, you must copy
      the entire worksheet (`sourceWorksheet.copy(destinationWorksheet)`) or recreate
      the chart programmatically. ## Recap You now know **how to copy range** in Java
      with Aspose.Cells, how to **export selected cells**, how to **copy '
    question: Does this approach keep chart objects linked to the copied cells?
  type: FAQPage
tags:
- Aspose.Cells
- Java
- Excel automation
title: Como copiar intervalo em Java usando Aspose.Cells – guia passo a passo
url: /pt/java/range-management/how-to-copy-range-in-java-using-aspose-cells-step-by-step-gu/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Como copiar intervalo em Java usando Aspose.Cells – guia passo a passo

Se você precisa de **how to copy range** em uma aplicação Java, este tutorial fornece uma solução pronta‑para‑executar. Você verá como exportar células selecionadas de uma planilha, **copy excel cells** para outro arquivo e manter fórmulas e formatação intactas.

O exemplo funciona com Aspose.Cells for Java 23.12, a versão estável mais recente. Nenhuma biblioteca de terceiros adicional é necessária, e o código é executado em qualquer runtime Java 11+.

## Pré-requisitos

* Java 11 ou superior instalado.
* Maven 3.6+ (ou outra ferramenta de build) para gerenciar dependências.
* Uma IDE como IntelliJ IDEA ou Eclipse – qualquer editor que possa compilar código Java funciona.

Adicione a dependência Aspose.Cells ao seu `pom.xml`:

```xml
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-cells</artifactId>
    <version>23.12</version>
    <classifier>jdk17</classifier> <!-- use jdk11 if you run on Java 11 -->
</dependency>
```

> **Dica:** Se você prefere Gradle, a entrada equivalente é `implementation "com.aspose:aspose-cells:23.12"`.

## Como copiar intervalo em Java (passos principais)

O processo consiste em três fases lógicas:

1. Carregar a planilha de origem.
2. Definir e copiar o intervalo desejado.
3. Salvar a planilha de destino.

Cada fase está encapsulada em seu próprio método para que você possa reutilizar a lógica em projetos maiores.

### Etapa 1: Carregar a planilha de origem

```java
import com.aspose.cells.*;

public class RangeCopyDemo {

    private static Workbook loadSource(String path) throws Exception {
        // Loads the source Excel file from the given file system location.
        return new Workbook(path);
    }
}
```

*Por que isso importa*: Carregar a planilha cria uma representação em memória de todas as planilhas, estilos e fórmulas. Aspose.Cells analisa o arquivo uma vez, portanto as operações subsequentes são rápidas.

### Etapa 2: Definir o intervalo que você deseja exportar células selecionadas

```java
private static Range getSourceRange(Workbook source, String address) {
    // Access the first worksheet (index 0) – adjust if you need a different sheet.
    Worksheet sheet = source.getWorksheets().get(0);
    // Create a Range object that covers the address you specify.
    return sheet.getCells().createRange(address);
}
```

Você pode passar qualquer endereço no estilo A1, por exemplo "A1:G20" ou "B2:D5". O método funciona para **copy excel cells** que contêm fórmulas, regiões mescladas ou tabelas dinâmicas, preservando as estruturas de dados subjacentes.

### Etapa 3: Copiar o intervalo para uma nova planilha

```java
private static Workbook copyRangeToNewWorkbook(Range sourceRange) throws Exception {
    // Create an empty workbook that will receive the copied data.
    Workbook dest = new Workbook();
    // Add a new worksheet named "Copy". The default sheet can be removed if you prefer.
    Worksheet destSheet = dest.getWorksheets().add("Copy");
    // Perform the actual copy. The destination address "A1" marks the top‑left corner.
    destSheet.getCells().copyRange(sourceRange, "A1");
    return dest;
}
```

O método `copyRange` copia **duplicate worksheet data** incluindo valores de células, fórmulas, formatação e comentários. Se o intervalo de origem contiver uma tabela dinâmica, o cache da pivot também é transferido, permitindo que a planilha de destino recalcule corretamente.

### Etapa 4: Salvar a planilha de destino

```java
private static void saveDestination(Workbook dest, String outPath) throws Exception {
    // Saves the workbook in XLSX format. You can change the format by using a different extension.
    dest.save(outPath);
}
```

### Exemplo completo em funcionamento

Juntando as peças, obtém-se um programa conciso que demonstra **copy range between workbooks**:

```java
import com.aspose.cells.*;

public class RangeCopyDemo {

    public static void main(String[] args) throws Exception {
        // Adjust these paths to match your environment.
        String sourcePath = "YOUR_DIRECTORY/source.xlsx";
        String destinationPath = "YOUR_DIRECTORY/copied.xlsx";

        // 1. Load the source workbook.
        Workbook sourceWorkbook = loadSource(sourcePath);

        // 2. Define the range you want to copy (including any pivot tables).
        Range sourceRange = getSourceRange(sourceWorkbook, "A1:G20");

        // 3. Copy the range into a new workbook.
        Workbook destinationWorkbook = copyRangeToNewWorkbook(sourceRange);

        // 4. Save the result.
        saveDestination(destinationWorkbook, destinationPath);

        System.out.println("Range copied successfully to " + destinationPath);
    }

    private static Workbook loadSource(String path) throws Exception {
        return new Workbook(path);
    }

    private static Range getSourceRange(Workbook source, String address) {
        Worksheet sheet = source.getWorksheets().get(0);
        return sheet.getCells().createRange(address);
    }

    private static Workbook copyRangeToNewWorkbook(Range sourceRange) throws Exception {
        Workbook dest = new Workbook();
        Worksheet destSheet = dest.getWorksheets().add("Copy");
        destSheet.getCells().copyRange(sourceRange, "A1");
        return dest;
    }

    private static void saveDestination(Workbook dest, String outPath) throws Exception {
        dest.save(outPath);
    }
}
```

**Saída esperada**

Executar o programa imprime:

```
Range copied successfully to YOUR_DIRECTORY/copied.xlsx
```

O arquivo `copied.xlsx` agora contém uma planilha chamada **Copy** com os dados, formatação e fórmulas exatos que estavam presentes no bloco original "A1:G20" de `source.xlsx`.

## Lidando com variações comuns e casos extremos

### Copiando células mescladas

Células mescladas fazem parte dos metadados do intervalo. A chamada `copyRange` reproduz automaticamente as informações de mesclagem. Se mais tarde precisar desfazer a mesclagem, chame `destSheet.getCells().unmerge()` na área relevante.

### Preservando formatação condicional

As regras de formatação condicional anexadas ao intervalo de origem acompanham a operação de cópia. Nenhum código extra é necessário, mas esteja ciente de que regras que referenciam intervalos externos podem precisar de ajuste após a cópia.

### Trabalhando com arquivos grandes

Ao copiar intervalos de planilhas maiores que 100 MB, considere habilitar **memory‑optimized loading**:

```java
LoadOptions opts = new LoadOptions(LoadOptions.XLSX);
opts.setMemorySetting(LoadOptions.MemorySetting.MEMORY_PREFERENCE);
Workbook largeWorkbook = new Workbook("bigfile.xlsx", opts);
```

### Copiando entre diferentes formatos de arquivo

Aspose.Cells suporta XLS, XLSX, CSV e ODS. O mesmo código funciona; basta alterar as extensões de arquivo na chamada `save`. Para saída CSV, use `dest.save("out.csv", SaveFormat.CSV);`.

## Perguntas frequentes

**Q: Posso copiar um intervalo que abrange várias planilhas?**  
A: `copyRange` funciona em uma única planilha por vez. Para copiar entre planilhas, repita o processo para cada planilha e ajuste o endereço de destino conforme necessário.

**Q: E se a planilha de destino já contiver dados?**  
A: O método `copyRange` sobrescreve quaisquer células existentes na área alvo. Se precisar preservar os dados existentes, escolha um endereço de destino que não intersecte com células preenchidas.

**Q: Esta abordagem mantém objetos de gráfico vinculados às células copiadas?**  
A: Gráficos não são copiados pelo `copyRange`. Para duplicar gráficos, você deve copiar a planilha inteira (`sourceWorksheet.copy(destinationWorksheet)`) ou recriar o gráfico programaticamente.

## Recapitulação

Agora você sabe **how to copy range** em Java com Aspose.Cells, como **export selected cells**, como **copy excel cells** preservando fórmulas e formatação, e como **duplicate worksheet data** entre planilhas. O exemplo completo e executável pode ser inserido em qualquer projeto Java.

## Próximos passos

* Explore **copy range between workbooks** para planilhas inteiras usando `sourceWorksheet.copy(destinationWorksheet)`.
* Tente exportar o intervalo copiado para CSV ou PDF com `SaveFormat.CSV` ou `SaveFormat.PDF`.
* Integre essa lógica em um serviço web que aceita um arquivo Excel enviado e retorna uma planilha filtrada.

Sinta-se à vontade para experimentar diferentes endereços de intervalo, formatos de planilha e estratégias de tratamento de erros. Se você encontrar um cenário não coberto aqui, a referência da API Aspose.Cells fornece orientações detalhadas para opções avançadas de cópia. Feliz codificação!

## O que você deve aprender a seguir?

Os tutoriais a seguir abordam tópicos estreitamente relacionados que se baseiam nas técnicas demonstradas neste guia. Cada recurso inclui exemplos de código completos e funcionais com explicações passo a passo para ajudá-lo a dominar recursos adicionais da API e explorar abordagens alternativas de implementação em seus próprios projetos.

- [How to copy cells between Excel workbooks in Java](/cells/english/java/workbook-operations/how-to-copy-cells-between-excel-workbooks-in-java/)
- [Create new worksheet and copy Excel range with Aspose.Cells](/cells/english/java/range-management/create-new-worksheet-and-copy-excel-range-with-aspose-cells/)
- [How to export Excel range as image in Java with Aspose.Cells](/cells/english/java/images-shapes/how-to-export-excel-range-as-image-in-java-with-aspose-cells/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}