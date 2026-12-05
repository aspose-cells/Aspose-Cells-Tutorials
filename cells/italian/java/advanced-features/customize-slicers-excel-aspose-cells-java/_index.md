---
date: '2026-12-05'
description: Scopri come aggiungere uno slicer a Excel e aggiornarlo utilizzando Aspose.Cells
  for Java, coprendo la configurazione di Maven, la personalizzazione del slicer e
  il dynamic refresh.
keywords:
- how to add slicer
- customize excel slicer
- maven aspose cells
- refresh excel slicer
- dynamic excel slicer
lastmod: '2026-12-05'
og_description: Scopri come aggiungere uno slicer a Excel e aggiornarlo utilizzando
  Aspose.Cells for Java. La guida include la configurazione della dipendenza Maven,
  la personalizzazione del slicer e i passaggi per il dynamic refresh.
og_image_alt: Step‑by‑step guide for adding and refreshing Excel slicers with Aspose.Cells
  Java SDK
og_title: Come aggiungere uno slicer a Excel con Aspose.Cells for Java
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
title: Come aggiungere uno slicer a Excel con Aspose.Cells for Java
url: /it/java/advanced-features/customize-slicers-excel-aspose-cells-java/
weight: 1
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Padroneggiare la personalizzazione dei slicer di Excel con Aspose.Cells per Java

## Introduzione

Quando è necessario fornire agli utenti finali un modo intuitivo per filtrare grandi tabelle di dati, **l'aggiunta di un slicer a Excel** è la soluzione più visuale. In molti report aziendali il slicer deve essere creato, posizionato e aggiornato automaticamente affinché la cartella di lavoro rifletta sempre i dati più recenti. Questo tutorial ti mostra **come aggiungere un slicer a Excel** e mantenerlo sincronizzato usando Aspose.Cells per Java. Vedrai tutto, dall'installazione della dipendenza Maven al salvataggio della cartella di lavoro, con consigli pratici per scenari di reporting reali.

**Cosa imparerai**

- Installare e configurare il pacchetto Maven Aspose.Cells  
- Creare un slicer, impostarne dimensioni, titolo e posizionamento  
- Aggiornare programmaticamente il slicer dopo le modifiche ai dati  
- Ottimizzare le prestazioni per cartelle di lavoro di grandi dimensioni  

Pronto a rendere interattivi i tuoi dashboard Excel? Immergiamoci.

## Risposte rapide
- **Qual è l'obiettivo principale?** Aggiungere un slicer a Excel e aggiornare la sua visualizzazione programmaticamente.  
- **Quale libreria fornisce l'API?** Aspose.Cells per Java (disponibile via Maven).  
- **È necessaria una licenza per la produzione?** Sì—è richiesta una licenza commerciale; una prova gratuita è sufficiente per la valutazione.  
- **Quali versioni di Java sono supportate?** JDK 8 o superiore.  
- **Posso usarlo in un progetto Maven?** Assolutamente—basta aggiungere la dipendenza Aspose.Cells mostrata di seguito.

## Cos'è “aggiungere un slicer a Excel”?

Un slicer è un controllo interattivo in stile pulsante che consente agli utenti di filtrare i dati di una tabella con un solo clic. Aggiungere un slicer a Excel offre agli utenti finali un modo visuale per suddividere i dati senza aprire la finestra di dialogo del filtro. **Aspose.Cells ti permette di creare e stilizzare i slicer interamente dal codice Java**, il che è perfetto per la generazione automatizzata di report e l'elaborazione batch.

## Perché personalizzare i slicer con Aspose.Cells?

Dovresti personalizzare i slicer quando hai bisogno di **controllo programmatico completo**, coerenza di branding e **aggiornamenti dinamici**. Aspose.Cells supporta **oltre 50 formati di file** e può elaborare cartelle di lavoro con **oltre 1 milione di righe** senza caricare l'intero file in memoria, rendendolo ideale per pipeline di reporting su larga scala. I slicer personalizzati ti consentono anche di:

- Allineare colori e caratteri alle linee guida aziendali  
- Posizionare i slicer con precisione sul foglio di lavoro per layout curati  
- Aggiornare automaticamente i slicer dopo il refresh dei dati, mantenendo i dashboard accurati  

## Prerequisiti

1. **Java Development Kit** – JDK 8 o più recente installato.  
2. **Maven** – per la gestione delle dipendenze (o Gradle se preferisci).  
3. **Aspose.Cells per Java** – sia una prova gratuita sia una versione con licenza.  
4. **Conoscenza di base di Java** – dovresti sentirti a tuo agio nella creazione di progetti Maven ed esecuzione di applicazioni Java.

## Configurare Aspose.Cells per Java

### Dipendenza Maven Aspose.Cells

Aggiungi il seguente snippet al tuo `pom.xml` all'interno dell'elemento `<dependencies>`:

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

### Configurazione Gradle

Se usi Gradle, inserisci questa riga nel tuo file `build.gradle`:

```groovy
implementation 'com.aspose:aspose-cells:25.3:jdk17'
```

```gradle
compile(group: 'com.aspose', name: 'aspose-cells', version: '25.3')
```

### Acquisizione della licenza

Inizia con una **prova gratuita** di Aspose.Cells per esplorare le sue funzionalità:

- [Prova gratuita](https://releases.aspose.com/cells/java/)  

Per l'uso in produzione, acquista una licenza o richiedi una temporanea:

- [Acquista](https://purchase.aspose.com/buy)  
- [Licenza temporanea](https://purchase.aspose.com/temporary-license/)

### Inizializzazione di base

Dopo aver aggiunto la dipendenza, puoi iniziare a lavorare con le cartelle di lavoro. Il primo passo è creare un oggetto `License` (se possiedi un file di licenza) e poi caricare una cartella di lavoro:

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

## Come aggiungere un slicer a Excel con Aspose.Cells per Java

Carica la cartella di lavoro, individua la tabella che desideri filtrare, quindi chiama l'API di creazione del slicer. Questa risposta diretta spiega i passaggi fondamentali in due righe di codice: istanziare l'oggetto `Slicer` con il nome della colonna target e aggiungerlo al foglio di lavoro. Dopo di ciò puoi regolare le sue proprietà visive.

### Caricamento e accesso alla tua cartella di lavoro

`Workbook` è l'oggetto di livello superiore di Aspose.Cells che rappresenta un singolo file Excel in memoria. Una volta ottenuta un'istanza di `Workbook`, puoi lavorare con i suoi fogli di lavoro, tabelle e slicer.

```java
// Load sample Excel file containing a table.
Workbook workbook = new Workbook("sampleCreateSlicerToExcelTable.xlsx");

// Access first worksheet.
Worksheet worksheet = workbook.getWorksheets().get(0);
```

### Aggiunta e personalizzazione dei slicer

La classe `Slicer` fornisce metodi per creare un slicer, impostarne posizione, dimensioni, titolo e visibilità. Di seguito il flusso di lavoro tipico:

1. Recupera il `Worksheet` che contiene la tabella.  
2. Chiama `worksheet.getSlicers().add()` con il nome della tabella e la colonna da filtrare.  
3. Regola le proprietà come `setTop`, `setLeft`, `setHeight`, `setWidth` e `setTitle`.  

```java
// Access the first table in the worksheet.
ListObject table = worksheet.getListObjects().get(0);

// Add a slicer for the first column.
int idx = worksheet.getSlicers().add(table, 0, "H5");
Slicer slicer = worksheet.getSlicers().get(idx);
```

#### Posizionamento

Puoi controllare dove appare il slicer impostando le coordinate in alto‑sinistra (in punti). Per esempio, `slicer.setTop(50); slicer.setLeft(300);` posiziona il slicer a 50 punti dal bordo superiore e a 300 punti dal bordo sinistro del foglio di lavoro.

```java
slicer.setPlacement(PlacementType.FREE_FLOATING); // Free-floating placement
```

#### Dimensioni e titolo

L'impronta visiva del slicer è definita da altezza e larghezza. Usa `slicer.setHeight(150); slicer.setWidth(200);` per renderlo sufficientemente grande per un facile clic. Il titolo, mostrato sopra i pulsanti, può essere impostato con `slicer.setTitle("Region");` per fornire agli utenti un'indicazione chiara di cosa controlla il slicer.

```java
slicer.setRowHeightPixel(50);
slicer.setWidthPixel(500);
slicer.setTitle("Aspose");
slicer.setAlternativeText("Alternate Text");
```

#### Visibilità e blocco

Se devi nascondere temporaneamente il slicer o impedire agli utenti di spostarlo, chiama rispettivamente `slicer.setVisible(false);` o `slicer.setLocked(true);`. Queste proprietà sono utili quando si generano report che poi vengono distribuiti come file di sola lettura.

```java
slicer.setPrintable(false); // Do not include slicer in prints
slicer.setLocked(false);    // Allow edits to the slicer
```

## Come aggiornare il slicer di Excel

Dopo aver modificato i dati o cambiato le proprietà del slicer, devi **aggiornare il slicer di Excel** affinché la visualizzazione rifletta lo stato più recente. Chiama `slicer.refresh();` su ogni slicer modificato. Questo unico metodo ricalcola i pulsanti di filtro e aggiorna la tabella collegata senza richiedere all'utente di aprire Excel.

```java
slicer.refresh();
```

## Salvataggio della tua cartella di lavoro

Quando tutte le personalizzazioni sono complete, salva la cartella di lavoro nel formato desiderato. Aspose.Cells può scrivere in XLSX, XLS, CSV, PDF e altro. Usa `workbook.save("output.xlsx", SaveFormat.XLSX);` per generare un file Excel standard che conserva la funzionalità del slicer.

```java
workbook.save("outputChangeSlicerProperties.xlsx", SaveFormat.XLSX);
```

## Applicazioni pratiche

Personalizzare i slicer è vantaggioso in diversi scenari reali:

1. **Portali di analisi dei dati** – Fornire agli analisti filtri a un clic che rispecchiano il modello di dati sottostante.  
2. **Pipeline di reporting automatizzate** – Generare dashboard giornalieri in cui i slicer sono pre‑posizionati e titolati per il consumo da parte dei dirigenti.  
3. **Dashboard Excel incorporati** – Quando i file Excel sono incorporati in SharePoint o Teams, i slicer consentono agli utenti di esplorare i dati senza lasciare l'applicazione host.  

## Considerazioni sulle prestazioni

Quando si gestiscono cartelle di lavoro di grandi dimensioni o molti slicer, tieni presente queste migliori pratiche:

- **Gestione della memoria** – Rilascia gli oggetti della cartella di lavoro (`workbook.dispose();`) non appena hai finito per liberare la memoria nativa.  
- **Aggiornamenti di proprietà in batch** – Modifica prima tutte le proprietà del slicer, poi chiama `refresh()` una sola volta per evitare ricalcoli ripetuti.  
- **Aggiornamento selettivo** – Aggiorna solo i slicer i cui dati sottostanti sono cambiati; questo riduce l'uso della CPU fino al 40 % in scenari di carico intenso.  

## Domande frequenti

**Q:** Cosa succede se incontro errori aggiungendo un slicer?  
**A:** Verifica che il foglio di lavoro contenga una tabella Excel valida (ListObject). L'API slicer funziona solo con le tabelle, non con intervalli grezzi.

**Q:** Posso cambiare i slicer dinamicamente in base all'input dell'utente?  
**A:** Sì—esponi una semplice UI (ad esempio, una finestra di dialogo Java Swing) che raccoglie i valori di filtro, quindi chiama `slicer.setSelectedItems(...)` seguito da `slicer.refresh();`.

**Q:** Quali sono gli errori comuni nella personalizzazione dei slicer?  
**A:** Dimenticare di chiamare `slicer.refresh()` dopo le modifiche alle proprietà porta a una visualizzazione obsoleta. Inoltre, l'uso di nomi di colonna con caratteri speciali può richiedere l'escape.

**Q:** Come gestire file Excel di grandi dimensioni con più slicer?  
**A:** Usa l'API di streaming di Aspose.Cells (`WorkbookFactory.create(InputStream, LoadOptions)`) per caricare solo le parti necessarie e aggiorna i slicer selettivamente.

**Q:** È disponibile supporto se ho bisogno di aiuto?  
**A:** Assolutamente—visita i [Forum di supporto Aspose](https://forum.aspose.com/c/cells/9) per assistenza dal team di prodotto e dalla community.

## Risorse
- **Documentazione:** [Aspose.Cells Java Documentation](https://reference.aspose.com/cells/java/)  
- **Download:** [Aspose.Cells Java Releases](https://releases.aspose.com/cells/java/)  
- **Acquisto e licenze:** [Buy Aspose Cells](https://purchase.aspose.com/buy)  
- **Prova gratuita & licenza:** [Prova gratuita](https://releases.aspose.com/cells/java/) | [Licenza temporanea](https://purchase.aspose.com/temporary-license/)

Intraprendi il tuo percorso per padroneggiare la personalizzazione dei slicer di Excel con Aspose.Cells per Java e porta le tue presentazioni dati al livello successivo!

---

**Last Updated:** 2026-12-05  
**Tested With:** Aspose.Cells 25.3 for Java  
**Author:** Aspose

## Tutorial correlati

- [Salva file Excel Java & Aggiorna i slicer usando Aspose.Cells per Java](/cells/java/advanced-features/update-slicers-java-excel-aspose-cells/)
- [Come aggiornare le cartelle di lavoro Excel in Java usando Aspose Cells](/cells/java/calculation-engine/how-to-refresh-excel-workbooks-in-java-using-aspose-cells/)
- [Come usare Aspose.Cells per Java – Aggiungi un pulsante a Excel](/cells/java/automation-batch-processing/create-excel-workbook-button-aspose-cells-java/)


{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}