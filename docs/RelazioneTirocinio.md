::: center
![image](../images/logo.jpg){width="10cm"}\
**Relazione di tirocinio curricolare**\
**Studente:** Rocco Caliandro\
**Matricola:** 311428\
**Corso di Laurea:** Ingegneria Informatica\
**Tutor Accademico:** Edgar Ernesto Sanchez\
**Tutor Aziendale:** Antonio Giordano\
**Anno Accademico:** 2024/2025\
Politecnico di Torino
:::

# Sommario {#sommario .unnumbered}

Il presente elaborato descrive l'attività di tirocinio curricolare svolto presso l'azienda **Fragments S.r.l.** (**Getapper**) nell'ambito del corso di laurea in **Ingegneria Informatica** presso il Politecnico di Torino. Lo stage, dalla durata di **300 ore** (12 CFU), è stato svolto quasi interamente in modalità remota nel periodo che va dal **9 giugno 2025 al 27 agosto 2025**. L'obiettivo principale è stato l'acquisizione e il consolidamento di competenze nello sviluppo di applicazioni web *full-stack*, mediante l'impiego delle tecnologie **JavaScript/TypeScript**, **React.js**, **Node.js** e **NextJS**. La metodologia di svolgimento ha previsto una prima fase formativa, durante la quale il tirocinante ha studiato il materiale didattico fornito dall'azienda per un periodo pari circa al 25% del monte ore complessivo. La seconda fase, di carattere più pratico, è stata dedicata allo sviluppo di applicativi web. Le attività si sono svolte generalmente in un contesto di lavoro collaborativo, attraverso varie modalità di comunicazione. Tra le piattaforme utilizzate risultano: **Git** e **GitHub**, per la gestione del codice, la piattaforma **BMT**, per la pianificazione e registrazione del calendario presenze e infine **Slack** per la comunicazione sincrona e asincrona con il team. I principali risultati ottenuti comprendono la realizzazione di molteplici moduli front-end e back-end, in aggiunta alla partecipazione ad un team di sviluppo e l'applicazione dei principi di progettazione software, quali organizzazione del lavoro per task, metodologie agili e cura della qualità del codice. In conclusione, il tirocinio ha consentito di consolidare conoscenze teoriche apprese durante il percorso universitario, quindi di applicarle in un contesto lavorativo reale, e di apprendere dunque nuove basi e metodi. Inoltre, questa opportunità ha favorito la crescita personale e professionale, rappresentando sicuramente una base solida per nuove opportunità personali e lavorative.

# Introduzione

## Presentazione dell'azienda

Il tirocinio è stato svolto presso l'azienda **Fragments S.r.l.**, che opera commercialmente con il marchio **Getapper**, realtà specializzata nello sviluppo di applicazioni web e mobile. L'organizzazione interna è articolata in quattro dipartimenti principali:

- **Academy**, dedicato alla formazione tecnica di studenti e professionisti;

- **Lab**, focalizzato su attività di ricerca e sviluppo di soluzioni innovative;

- **Core**, impegnato nello sviluppo di progetti web chiavi in mano per i clienti;

- **Consulting**, che offre servizi di consulenza e body rental per aziende e intermediari.

La fase iniziale ha coinvolto il tirocinante nel dipartimento **Academy**, che propone un ampio programma di formazione rivolto a giovani sviluppatori e sviluppatrici. Tale percorso mette a disposizione materiale didattico in vari formati e un canale di comunicazioni **Slack** per iniziare a interagire e chiarire eventuali dubbi. Il percorso formativo ha previsto dunque lo studio dei seguenti argomenti:

- **JavaScript** e **TypeScript** (\~13 ore)

- **React.js** (\~15 ore)

- **Node.js** - *REST API* (\~5 ore)

- **NextJS** - GeNYG (\~40 ore)

- **Git** (\~2 ore)

- **GitHub** e gestione progetti su GitHub

- Guida sul sistema a Story Points

- Introduzione a **SaleAssistant AI** (progetto di lavoro dello stage)

Per lo studio e l'approfondimento di questi argomenti sono stati utilizzati materiali didattici e presentazioni aziendali, i cui riferimenti sono riportati in bibliografia ([@js_ts], [@react], [@node_rest], [@next_genyg], [@git], [@github], [@storypoints], [@saleassistant]).

Conclusa la fase formativa, l'attività è proseguita nel dipartimento **Lab**, dedicato alla ricerca e allo sviluppo. Questo passaggio ha rappresentato un'importante occasione di crescita, poiché ha consentito di applicare concretamente le competenze acquisite nella prima fase. In tale contesto, l'attività si è concentrata sull'integrazione di strumenti innovativi nel campo dell'intelligenza artificiale, come le API **OpenAI**, che costituiscono la base di modelli di linguaggio come **ChatGPT**. Tali tecnologie sono state impiegate all'interno del nuovo progetto pilota di Getapper: **Sale Assistant**.

## Presentazione del progetto: SaleAssistant

La visione di questo progetto nasce dall'esigenza di sfruttare le più recenti tecnologie dell'intelligenza artificiale nel contesto del business. **Sale Assistant** è un assistente commerciale virtuale sempre attivo: dialoga con i clienti, risponde alle domande, raccoglie dati e li converte in opportunità concrete. Si tratta di un vero e proprio venditore digitale, disponibile 24/7, in oltre 80 lingue tramite il supporto multilingua. La soluzione è interamente personalizzabile e invia in tempo reale i lead qualificati direttamente nella casella di posta del cliente.

Il prodotto è progettato per il mercato **B2B**, con un target di clientela costituito principalmente da aziende e liberi professionisti. La soluzione offerta in modalità *SaaS* (Software as a Service) comprende sito web e piattaforma fruibili tramite abbonamento. L'obiettivo principale è consentire ai clienti di creare assistenti virtuali dedicati e specializzati per i propri processi di vendita. Gli assistenti non sono generici, ma pensati per soddisfare bisogni specifici delle aziende, in particolare nella **lead generation**, cioè la generazione di nuovi potenziali clienti. L'assistente, in breve:

- Risponde a FAQ (ad esempio: orari, costi e servizi);

- Raccoglie contatti (nome, email, telefono, indirizzo);

- Stimola l'azione con offerte e incentivi mirati;

- Invia lead in tempo reale alla casella mail del cliente;

- Si integra con applicazioni esterne come siti web, social network, WhatsApp e Google Maps.

### Tecnologia e architettura applicativa

Il progetto è stato sviluppato principalmente con **Next.js** e si articola in tre principali Single Page Application (SPA):

- **Admin**: portale amministrativo per la gestione di clienti, organizzazioni, assistenti virtuali e degli abbonamenti;

- **App**: dashboard utente, utilizzata dai clienti per configurare assistenti e consultare statistiche;

- **ChatBot**: SPA dedicata alla gestione dello store Redux, utilizzato anche da pagine statiche di Next.js.

### Demo e funzionamento

Sono disponibili demo interattive che permettono di sperimentare direttamente le funzionalità di **Sale Assistant**.

Un esempio concreto è rappresentato dall'assistente virtuale di un ipotetico studio dentistico, *\"Sorriso Brillante\"*. La demo, già integrata nella landing page e accessibile al [link](https://www.saleassistant.ai/assistant/studio-dentistico-sorriso-brillante), offre una simulazione realistica dell'interazione tra un potenziale cliente e il chatbot.

<figure id="fig:sorriso-brillante" data-latex-placement="H">
<img src="../images/image.png" />
<figcaption>Esempio di landing page con chatbot integrato per la demo “Sorriso Brillante”.</figcaption>
</figure>

La demo mette in evidenza alcuni elementi chiave:

- Un'interfaccia semplice e immediata, che invita l'utente ad avviare la conversazione;

- La capacità del chatbot di fornire risposte in tempo reale a domande frequenti e richieste di contatto;

- La prontezza dell'assistente nel raccogliere le informazioni essenziali del potenziale cliente (dati anagrafici e motivo del contatto) e nel proporre la fissazione di un appuntamento.

# Attività e Task svolti

## Task 1 - Miglioramento UI Home Page

### Descrizione Task

L'obiettivo principale del primo task è stato quello di aggiornare e migliorare l'interfaccia utente (UI) della *landing page* del sito `https://www.saleassistant.ai/`, al fine di renderla più moderna, coinvolgente e coerente con gli standard delle migliori SaaS del 2025. L'attività si è articolata nei seguenti passaggi principali:

1.  **Header e *Hero Section***

    - Introduzione di uno sfondo con effetto parallasse sullo *scroll*;

    - Inserimento di uno screenshot rappresentativo della piattaforma e del widget chat;

    - Utilizzo di Call-to-Action (CTA) chiare: "Provalo ora" e "Guarda la demo".

2.  **Pricing Section**

    - Realizzazione di tre card ben distinte per la presentazione dei piani tariffari;

    - Evidenziazione del piano consigliato tramite marcatura visiva;

    - Introduzione di animazioni al passaggio del mouse (*hover*) e all'ingresso in *viewport*, cioè nel momento in cui un elemento della pagina entra nell'area visibile dello schermo utente.

3.  **Feature Section**

    - Presentazione delle funzionalità principali con layout a griglia responsiva;

    - Applicazione di effetti di movimento per aumentare il dinamismo della pagina.

4.  **FAQ Section**

    - Implementazione della sezione domande frequenti (FAQ) con struttura a *accordion*;

    - Gestione di espansione e collasso delle risposte in modo fluido e accessibile.

5.  **Footer**

    - Inserimento delle informazioni di base e dei collegamenti ai principali social network;

    - Uniformità del layout con il resto della pagina.

Nel complesso, gli interventi hanno reso la pagina più chiara, interattiva e coerente con le *best practice* delle applicazioni SaaS moderne.

### Tecnologie e librerie utilizzate

La landing page è stata sviluppata con **Next.js** e **Material-UI (MUI)**, integrando le seguenti librerie per ottimizzare l'esperienza utente:

- **framer-motion**: per animazioni fluide in entrata, al passaggio del mouse e durante lo *scroll*;

- **react-scroll-parallax**: per effetti parallasse semplici;

- **\@mui/icons-material**: per icone standard coerenti con il design system;

- **react-intersection-observer**: per animazioni *on scroll* e attivate all'ingresso in *viewport*;

- **react-accordion**: per la gestione delle FAQ con apertura e chiusura dinamica.

L'integrazione di queste librerie ha garantito un design moderno, responsivo e accessibile, migliorando significativamente l'esperienza dell'utente finale.

### Analisi dello stato iniziale

La versione iniziale della homepage presentava diversi limiti stilistici e funzionali, che sono stati affrontati nel processo di redesign. Tra le principali criticità riscontrate si segnalano:

- Layout statico;

- Gerarchia visiva poco definita;

- Funzionalità esposte tramite semplici blocchi di testo arricchiti da emoji;

- Assenza di animazioni e componenti interattive;

- Mancanza di una sezione FAQ;

- Scarso coinvolgimento dell'utente;

- Uniformità grafica non ottimale tra le varie sezioni.

Il processo di redesign ha permesso di introdurre una struttura più chiara e moderna, arricchita da componenti interattive ed elementi visivi accattivanti, rendendo la pagina decisamente più efficace e coinvolgente. Bisogna tuttavia essere consapevoli che il prodotto, per quanto valido, non può ancora considerarsi definitivo. Le principali componenti aggiornate sono documentate nell'Appendice [4](#app:ui-homepage){reference-type="ref" reference="app:ui-homepage"}, che riporta le schermate finali e testimonia in modo diretto il risultato del lavoro svolto.

### Linee generali e workflow Git

Il task è stato avviato tramite l'apertura di una issue dedicata (#554) da parte del tutor aziendale. La repository di progetto è stata clonata localmente e successivamente è stato creato un branch specifico (`feature/improve-homepage-ui`) tramite il comando `git checkout` per lo sviluppo delle nuove funzionalità.

Durante la fase di sviluppo sono stati effettuati commit frequenti e dal messaggio descrittivo, al fine di garantire la tracciabilità delle modifiche e facilitare la revisione del codice.

Al termine dello sviluppo, è stata richiesta una revisione del codice al tutor aziendale (`antoniogiordano`) tramite la creazione di una pull request dedicata (#560). Il feedback ricevuto ha comportato l'aggiornamento dei link ai social nel Footer. Dopo l'integrazione delle modifiche richieste, il branch è stato sottoposto a merge.

Questo workflow ha assicurato una gestione ordinata e collaborativa delle attività di sviluppo, favorendo chiarezza, tracciabilità e qualità del codice prodotto.

### Nota Tecnica sulla Componente `PlanCard` {#nota-tecnica-sulla-componente-plancard .unnumbered}

La componente `PlanCard` è stata estesa rispetto alla versione precedente per supportare futuri ampliamenti, introducendo:

- Props opzionali,`chats` e `contacts`, per mostrare limiti o metriche del piano;

- Prop booleana `recommended` per gestire il badge \"Consigliato\";

- Animazioni di entrata e hover tramite `framer-motion` (scala, fade, movimento verticale);

- Uso del sistema di theming MUI e della funzione `alpha()` per ombre dinamiche;

- Memoization (`React.memo`) per minimizzare re-render inutili.

Il refactoring ha reso dunque la sezione pricing più espressiva e pronta a future estensioni.

### Task 1.1 - Implementazione mobile Home Page

Dopo il primo merge della nuova versione desktop è emerso che la resa su dispositivi mobili non era ancora ottimizzata. In attesa di una nuova assegnazione è stata aperta una nuova issue (#573) e creato un branch dedicato per completare l'adattamento responsive. L'intervento ha riguardato solo l'aspetto grafico e di layout, senza introdurre funzionalità aggiuntive. Sono stati dunque:

- Applicati i breakpoints MUI per tipografia, spaziature e dimensioni;

- Riadattati alcuni layout (da orizzontali a verticali su schermi piccoli);

- Ridimensionati pulsanti ed elementi grafici;

- Riposizionato il badge "Consigliato" della `PlanCard` per evitare sovrapposizioni;

- Sostituiti alcuni valori fissi con unità più fluide.

Il risultato è una versione mobile più leggibile e coerente con quella desktop, migliorando l'esperienza d'uso su smartphone e tablet.

## Task 2 - Aggiunta Grafici Statistici Assistenti (Admin)

### Descrizione Task

L'obiettivo principale del secondo task è stato implementare, per ogni assistente, le statistiche chat e prospect attraverso grafici riutilizzabili, con possibilità di selezionare un intervallo di date, all'interno di una scena dedicata della SPA admin. Nel dettaglio, ogni assistente dispone di una pagina con un grafico a barre (chat e prospect per giorno, mese o anno) e un grafico a calendario per la distribuzione temporale. Infine, i dati si aggiornano dinamicamente al variare dell'intervallo selezionato. L'accesso avviene tramite un pulsante con icona BarChart nella lista `AssistantsList`.

### Tecnologie e librerie utilizzate

Questa sezione è stata sviluppata con **Next.js** e **Material-UI (MUI)**, integrando:

- **nivo.rocks/bar**: per il grafico a barre;

- **nivo.rocks/calendar**: per il calendario;

- **\@mui/x-date-pickers**: per gestire il form date.

### Inizializzazione GeNYG

Per avviare il task relativo ai grafici statistici, è stato fondamentale utilizzare i comandi del generatore **GeNYG**, uno strumento sviluppato internamente da Getapper (basato su Yeoman), che consente di automatizzare la creazione di file, componenti, scene e API in progetti Next.js. Questo approccio ha garantito uno scaffolding rapido e ordinato del codice.

Le principali operazioni svolte tramite GeNYG sono state:

- **Creazione dei componenti grafici BarChart e CalendarChart**\
  Inizialmente, sono stati creati i file `index.tsx` e `index.hooks.tsx` per lavorare su una eventuale soluzione. Tuttavia, secondo le specifiche richieste, la struttura è stata modificata per utilizzare unicamente i file `BarChart.tsx` e `CalendarChart.tsx`.\
  Questi componenti accettano proprietà dinamiche (`data`, `colors`, `labels`, `onClick`, ecc.), favorendo la riusabilità anche in altri moduli o contesti (ad esempio, lato client).\
  Comando utilizzato:

  ``` {.bash language="bash"}
  yo g-next:comp
  ```

  Percorso:

  - `/components/common/charts/BarChart.tsx`

  - `/components/common/charts/CalendarChart.tsx`

- **Creazione della scena admin dedicata all'assistente**\
  È stata generata una scena specifica (`AdminAssistantChartsScene`) che permette la visualizzazione e il filtro delle statistiche per ciascun assistente. Questo è stato fatto tramite il comando:

  ``` {.bash language="bash"}
  yo g-next:scene
  ```

  Percorso:

  - `src/spas/admin/scenes/AdminAssistantChartsScene/index.tsx`

  - `src/spas/admin/scenes/ AdminAssistantChartsScene/index.hooks.tsx`

- **Creazione dell'AJAX call per ottenere le statistiche filtrate**\
  Per la comunicazione tra frontend e backend e il recupero dei dati filtrati, è stato creato un modulo AJAX dedicato. Il comando utilizzato è stato:

  ``` {.bash language="bash"}
  yo g-next:ajax
  ```

  Percorso:

  - `src/spas/admin/redux-store/extra-actions/apis/ get-admin-assistants-stats-by-assistant-id/index.tsx`

  - `src/spas/admin/redux-store/extra-actions/apis/index.tsx`

- **Creazione dell'endpoint API backend per ottenere i dati**\
  Per completare il flusso, è stato generato l'endpoint backend che si occupa di aggregare i dati statistici richiesti. Anche questa operazione è stata effettuata tramite GeNYG:

  ``` {.bash language="bash"}
  yo g-next:api
  ```

  Percorso:

  - `src/pages/api/admin/assistants/[assistantId]/stats/index.ts`

  - `src/endpoints/get-admin-assistants-stats-by-assistant-id`

Questo processo ha permesso di avere una base solida e modulare per la successiva implementazione dei grafici e della logica di filtro, riducendo i tempi di sviluppo e minimizzando gli errori dovuti alla creazione manuale dei file di struttura.

### Componente Grafico a Barre

Nella [Figura [2.1](#fig:bar-chart){reference-type="ref" reference="fig:bar-chart"}](#fig:bar-chart) è illustrata l'implementazione del grafico a barre, realizzato tramite la libreria `@nivo/bar`, già citata tra le tecnologie utilizzate. Questo componente mostra, per ogni assistente, il numero di **prospect** e **chat** aggregati per giorno, mese o anno, in base all'intervallo selezionato tramite *date picker* (data di inizio e data di fine). Sull'asse orizzontale sono rappresentati i periodi temporali scelti, mentre sull'asse verticale viene indicata la quantità di eventi registrati. Le barre richiamano i colori aziendali primari, nelle leggere tonalità di blu, per distinguere chiaramente tra prospect e chat. Il componente è interattivo: al passaggio del mouse su una barra, viene mostrato un *tooltip* dinamico che segue il cursore e dettaglia le informazioni relative alla data selezionata. Questa funzionalità rende più agevole l'analisi puntuale dei dati.

<figure id="fig:bar-chart" data-latex-placement="H">

<figcaption>Grafico a barre: andamento chat e prospect per assistente, filtro periodo.</figcaption>
</figure>

### Componente Grafico a Calendario

Nella [Figura [2.2](#fig:calendar-chart){reference-type="ref" reference="fig:calendar-chart"}](#fig:calendar-chart) è mostrata l'implementazione del grafico a calendario, sviluppato tramite la libreria `@nivo/calendar`. Questo componente consente di analizzare, per ciascun assistente, la distribuzione giornaliera delle chat o dei prospect su un intero anno, offrendo una panoramica immediata dei giorni in cui si è registrata attività, del valore massimo raggiunto e del periodo di riferimento. Questi dati possono essere aggiornati dinamicamente attraverso un filtro intervallo e un menu a tendina che permette di selezionare la tipologia di dato da rappresentare (chat oppure prospect).

La rappresentazione cromatica utilizza diverse tonalità di blu, in linea con il colore aziendale primario: l'intensità della colorazione delle celle varia in funzione della quantità di attività registrata, fornendo così una chiara indicazione visiva dei picchi e delle zone di maggiore interazione. Il design richiama il celebre calendario di GitHub, favorendo così una lettura rapida e intuitiva dei dati.

Il componente è inoltre interattivo: al passaggio del mouse su una cella, viene visualizzato un *tooltip* che segue il cursore e mostra il dettaglio relativo alla data selezionata, facilitando l'analisi puntuale e la consultazione dei dati. Per ulteriori esempi visivi della UI e della scena dei grafici, consultare direttamente l'[Appendice [4](#app:ui-homepage){reference-type="ref" reference="app:ui-homepage"}](#app:ui-homepage).

<figure id="fig:calendar-chart" data-latex-placement="H">

<figcaption>Grafico a calendario: distribuzione giornaliera di chat/prospect, riepilogo periodo e giorni attivi.</figcaption>
</figure>

### Linee generali e workflow Git

Il task è stato avviato tramite l'apertura di una issue dedicata (#561) da parte del tutor aziendale. La repository di progetto è stata clonata localmente e successivamente è stato creato un branch specifico (`feature/561-admin-assistants-charts`) tramite il comando `git checkout` per lo sviluppo delle nuove funzionalità. Durante la fase di sviluppo sono stati effettuati commit frequenti e dal messaggio descrittivo, al fine di garantire la tracciabilità delle modifiche e facilitare la revisione del codice. Al termine dello sviluppo, è stata richiesta una revisione del codice al tutor aziendale (`antoniogiordano`) tramite la creazione di una pull request dedicata (#572).

Questo workflow ha assicurato una gestione ordinata e collaborativa delle attività di sviluppo, favorendo chiarezza, tracciabilità e qualità del codice prodotto.

### Considerazioni finali

Il secondo task ha rappresentato un primo vero approccio di tipo *full-stack*, caratterizzato da una corposa parte backend e da una parte frontend più semplice, già affrontata nel primo task. L'attività ha permesso di comprendere l'importanza delle interconnessioni tra i diversi moduli del backend, in particolare la gestione degli endpoint e l'integrazione di nuovi pacchetti nel `package.json`, elementi fondamentali per il corretto funzionamento dell'applicativo.

Nel contesto del lavoro collaborativo, si è resa necessaria la revisione e il miglioramento di alcuni file chiave, tra cui:

- `src/spas/admin/redux-store/slices/assistant/assistant.selectors.ts`

- `src/models/server/Chat/index.ts`

- `src/models/server/Prospect/index.ts`

Questi interventi hanno contribuito a rafforzare l'efficacia dei test e la qualità complessiva del prodotto, dimostrando l'importanza di una costante attenzione alla manutenzione e all'evoluzione del codice.

### Nota Tecnica sulla Componente di TASK:PopulateTestData {#nota-tecnica-sulla-componente-di-taskpopulatetestdata .unnumbered}

Durante l'implementazione dei grafici statistici è stato necessario disporre di dati fittizi distribuiti su un periodo sufficientemente lungo, per garantire una corretta visualizzazione delle aggregazioni nei grafici. Per questo motivo è stata aggiornata la funzione `populate-test-data` (`src/tasks/populate-test-data/index.ts`) con le seguenti modifiche:

- Generazione di chat e prospect con date di creazione casuali, distribuite su circa un anno, in modo da coprire diversi intervalli temporali (giorno, mese, anno).

- Associazione dei dati generati ai diversi assistenti di test, simulando scenari realistici.

- Inserimento di una base instruction di default laddove necessario, per permettere la corretta creazione degli assistenti mock.

Questa procedura ha consentito di validare efficacemente la logica di aggregazione e la resa visiva dei componenti grafici sviluppati. In particolare, è stato possibile testare il comportamento dei filtri e delle selezioni di intervallo data, assicurando che i grafici rappresentassero i dati in modo corretto e completo.

## Task 3 - Gestione Fatture PDF per Abbondamenti (Admin)

### Descrizione Task

L'obiettivo principale del terzo task è stato consentire, esclusivamente dal pannello **Admin**, il caricamento e la visualizzazione delle fatture PDF associate all'iscrizione e all'abbonamento di un'organizzazione. Per ogni organizzazione con iscrizione attiva è possibile: caricare una o più fatture, visualizzare l'elenco delle fatture caricate e accedere ai PDF tramite link firmato (signed URL).

### Tecnologie Utilizzate

Per la funzione di caricamento e visualizzazione delle fatture PDF lato Admin sono state introdotte alcune tecnologie e strumenti specifici, con l'obiettivo di garantire **sicurezza**, **semplicità d'uso** e **affidabilità** nell'accesso ai documenti.

- **AWS S3**: utilizzato come storage cloud per i file PDF delle fatture. L'integrazione con S3 permette di salvare i documenti in modo sicuro e gestire l'accesso tramite link temporanei.

- **MongoDB**: utilizzato per la persistenza dei dati relativi alle fatture, come identificativi, payment ID e percorso del file.

- **Yup**: adottato per la validazione degli input lato API, in particolare per assicurare che vengano accettati solo file PDF e dati corretti.

- **UUID**: impiegato per la generazione di identificativi unici dei documenti, evitando conflitti o sovrapposizioni.

- **Moment.js e Moment-timezone**: utilizzati per la formattazione delle date di caricamento e visualizzazione delle fatture.

Grazie a queste tecnologie, è stato possibile implementare un flusso sicuro e semplice: l'admin può caricare la fattura PDF tramite link temporaneo, i dettagli vengono salvati su MongoDB e il file può essere aperto in modo protetto tramite signed URL. Il sistema è stato progettato per essere facilmente estendibile e conforme agli standard di sicurezza richiesti nella gestione di documenti sensibili.

### Inizializzazione GeNYG

Per avviare il Task 3 relativo alla gestione delle fatture PDF per le subscription, è stato fondamentale l'utilizzo del generatore **GeNYG**, uno strumento interno che permette di automatizzare la creazione di file, endpoint e scene in progetti Next.js. Questo approccio ha garantito uno scaffolding ordinato del codice e una maggiore coerenza tra le parti frontend e backend.

Le principali operazioni svolte tramite GeNYG sono state:

- **Creazione della scena AdminInvoicesScene**\
  È stata generata una scena specifica all'interno del pannello admin, accessibile dal percorso `/admin/organization/[organizationId]/invoices`, che consente di caricare nuove fatture PDF e visualizzare l'elenco di quelle già presenti. La struttura del componente è stata predisposta tramite i comandi GeNYG, garantendo una suddivisione modulare tra logica, interfaccia e hooks dedicati.

- **Creazione degli endpoint API REST**\
  Mediante GeNYG sono stati generati i seguenti endpoint:

  - ``` {.bash language="bash"}
    POST /api/admin/organizations/:organizationId/invoices
    ```

    Upload della fattura PDF; il file viene salvato su AWS S3, mentre i metadati (UUID, paymentId, filePath, created) sono memorizzati su MongoDB nella subscription attiva dell'organizzazione.

  - ``` {.bash language="bash"}
    GET /api/admin/organizations/:organizationId/invoices
    ```

    Recupero della lista delle fatture caricate, con ordinamento per data.

  - ``` {.bash language="bash"}
    GET /api/admin/organizations/:organizationId/invoices/:invoiceId/url
    ```

    Generazione di signed URL per il download sicuro del PDF tramite AWS S3.

  I file relativi agli handler, alle interfacce e alle validazioni sono stati prodotti e organizzati coerentemente con la struttura del progetto.

- **Integrazione con Redux e azioni asincrone**\
  Sono stati generati gli action creator e le chiamate AJAX dedicate, per gestire il flusso di caricamento, visualizzazione e apertura delle fatture PDF dalla scena admin.

- **Configurazione AWS S3 e modulo S3InvoiceManager**\
  Configurati i parametri AWS (bucket, credenziali, regione) e creato il modulo `S3InvoiceManager`, responsabile della generazione dei signed URL per l'upload e la visualizzazione sicura dei PDF.

- **Definizione delle validazioni**\
  Implementate regole di validazione tramite `yup` (ad esempio controllo che il file sia effettivamente un PDF) e le relative interfacce per garantire robustezza ai dati scambiati tra frontend e backend.

- **Implementazione funzioni di test e popolamento dati**\
  Aggiunti script specifici (`create-test-subscription`, `populate-test-data`) per testare la funzionalità di caricamento e visualizzazione fatture su organizzazioni di prova.

- **Definizione dei modelli e interfacce Invoice**\
  Sono stati creati i modelli `Invoice` (backend), `InvoiceFe` (frontend) e `InvoiceCommon` (condiviso), ciascuno con la tipizzazione dei campi principali (`_id`, `organizationId`, `subscriptionId`, `paymentId`, `filePath`, `created`) e le relative interfacce per la comunicazione tra API e UI.

Questa metodologia ha consentito di ottenere una base solida, scalabile e facilmente manutenibile, riducendo i tempi di sviluppo e minimizzando gli errori legati alla creazione manuale dei file.

### Linee generali e workflow Git

Il task è stato avviato tramite l'apertura di una issue dedicata (#576) da parte del tutor aziendale. La repository di progetto è stata clonata localmente e successivamente è stato creato un branch specifico (`feature/576-gestione-fatture-PDF/admin`) tramite il comando `git checkout` per lo sviluppo delle nuove funzionalità. Durante la fase di sviluppo sono stati effettuati commit frequenti e dal messaggio descrittivo, al fine di garantire la tracciabilità delle modifiche e facilitare la revisione del codice. Al termine dello sviluppo, è stata richiesta una revisione del codice al tutor aziendale (`antoniogiordano`) tramite la creazione di una pull request dedicata (#580). Questo workflow ha assicurato una gestione ordinata e collaborativa delle attività di sviluppo, favorendo chiarezza, tracciabilità e qualità del codice prodotto.

# Conclusioni

Il tirocinio ha rappresentato un'importante occasione di crescita professionale e personale. Ho scelto di inserire il tirocinio nel carico didattico con l'obiettivo di imparare nuovi argomenti e colmare alcune lacune di carattere pratico. Questa scelta, tuttavia, non è stata priva di difficoltà: la prima vera sfida è stata proprio quella di trovare un tirocinio curricolare adatto, processo che mi ha richiesto molto tempo e impegno nella ricerca e nella selezione delle opportunità disponibili. Nonostante le difficoltà iniziali, il percorso svolto si è rivelato molto interessante, permettendomi di applicare concretamente le conoscenze teoriche acquisite durante gli studi e di consolidare competenze nello sviluppo web *full-stack*. Lavorando sui tre task principali ho avuto modo di approfondire diversi ambiti del processo di sviluppo:

- **Task 1**: ho sviluppato e migliorato componenti di interfaccia, occupandomi di design responsive e usabilità. Questo task ha rappresentato un approccio totalmente frontend, dove la richiesta era focalizzata sugli aspetti grafici e sull'esperienza utente.

- **Task 2**: ho realizzato componenti riutilizzabili e integrato le aggregazioni lato backend per fornire dati ai grafici. Qui sono emerse le prime difficoltà nell'intrecciare e gestire la comunicazione tra diversi componenti, API endpoints, modelli e database, ovvero il nucleo della logica backend. Ho imparato molto anche attraverso gli errori e le correzioni.

- **Task 3**: ho implementato un flusso completo per l'upload e la visualizzazione sicura di PDF, occupandomi della gestione dei metadati, dei signed URL su AWS S3 e della persistenza su MongoDB. Questo task mi ha permesso di sperimentare con un approccio pienamente full-stack, lavorando sia su frontend che su backend, acquisendo maggiore confidenza e sicurezza.

Considero questa esperienza una sfida stimolante e formativa, che mi ha permesso di imparare soprattutto attraverso la pratica diretta, adottando concretamente il principio del *learning-by-doing*. Questo mi ha aiutato a padroneggiare competenze di programmazione che, con la pratica e l'esperienza, diventano quasi automatiche. In conclusione, penso che questo tirocinio abbia realmente aperto molte possibilità per il mio futuro lavorativo e per eventuali nuove collaborazioni.

# Appendice A {#app:ui-homepage}

## Componenti principali della landing page

Di seguito sono riportate le schermate delle principali componenti della landing page, come risultano al termine dell'attività di redesign e sviluppo.

<figure id="fig:homepage-final" data-latex-placement="H">

<figcaption>Hero / Landing page aggiornata: CTA evidenti, layout moderno, elementi grafici di sfondo.</figcaption>
</figure>

<figure id="fig:pricing-final" data-latex-placement="H">

<figcaption>Pricing Section: card con badge “Consigliato”, metriche, animazioni e call-to-action.</figcaption>
</figure>

<figure id="fig:features-final" data-latex-placement="H">

<figcaption>Feature Section: griglia iconografica responsiva e animazioni.</figcaption>
</figure>

<figure id="fig:faq-final" data-latex-placement="H">

<figcaption>Sezione FAQ: struttura a accordion per domande frequenti.</figcaption>
</figure>

<figure id="fig:footer-final" data-latex-placement="H">

<figcaption>Footer: link social, riferimenti legali e layout uniforme.</figcaption>
</figure>

## Esempio di codice: PlanCard col badge \"Consigliato\"

Il seguente snippet mostra come viene gestito il badge "Consigliato" nella versione aggiornata della `PlanCard`. Nella versione desktop il badge appare sopra la card, mentre nella versione mobile viene visualizzato all'interno della card stessa. Questo comportamento è gestito tramite la variabile `isMobile`, ottenuta con `useMediaQuery` di Material-UI.

``` {.JavaScript language="JavaScript" caption="Gestione responsive del badge \"Consigliato\" in PlanCard"}
{recommended && !isMobile && (
    <Typography
    variant="caption"
    sx={{
            position: "absolute",
            top: -12,
            left: "50%",
            transform: "translateX(-50%)",
            background: "#1f3340",
            color: "#ffffff",
            px: 2,
            py: 0.5,
            borderRadius: 2,
            fontWeight: "bold",
            fontSize: 15,
            zIndex: 2,
            pointerEvents: "none",
    }}
    >
    Consigliato
    </Typography>
    )}
...
<Stack spacing={2} alignItems="center" sx={{ pt: recommended && isMobile ? 0 : 2 }}>
{recommended && isMobile && (
    <Typography
    variant="caption"
    sx={{
            background: "#1f3340",
            color: "#ffffff",
            px: 2,
            py: 0.5,
            borderRadius: 2,
            fontWeight: "bold",
            fontSize: 15,
    }}
    >
    Consigliato
    </Typography>
    )}
{/* altri elementi */}
</Stack>
```

# Appendice B

## Esempi di visualizzazione della scena assistenti e statistiche

Di seguito sono riportate alcune schermate esemplificative relative all'interfaccia statistica lato amministratore, utili a mostrare la gestione e l'accesso alle funzionalità principali.

<figure data-latex-placement="H">

<figcaption>Pannello amministrativo strumenti admin</figcaption>
</figure>

<figure data-latex-placement="H">

<figcaption>Box riepilogativo delle statistiche generali per assistente: chat totali, prospect totali</figcaption>
</figure>

<figure data-latex-placement="H">

<figcaption>Pulsante aggiuntivo “Visualizza Statistiche” nella lista assistenti, che consente l’accesso diretto ai grafici statistici.</figcaption>
</figure>

<figure data-latex-placement="H">

<figcaption>Menu di controllo dell’assistente: accesso alle funzioni di modifica, visualizzazione statistiche e selezione intervallo temporale.</figcaption>
</figure>

<figure data-latex-placement="H">

<figcaption>Box delle statistiche generali: chat totali, prospect totali, media chat/prospect e periodi attivi.</figcaption>
</figure>

## Correzione del selettore Redux `getAssistantsList`

Nel corso dello sviluppo delle statistiche assistenti è emersa una criticità nel selettore `getAssistantsList`, originariamente implementato da un collega. La versione precedente, riportata di seguito, si limitava a restituire la lista degli assistenti così come presente nello stato Redux, senza garantire alcuna validazione o tipizzazione robusta, esponendo il codice al rischio di valori nulli o non definiti:

``` {.JavaScript language="JavaScript" caption="Selettore originario (versione non robusta)"}
import { RootState } from "@/spas/admin/redux-store";
import { createSelector } from "@reduxjs/toolkit";
import { AssistantFe } from "@/models/client/AssistantFe";
import { stat } from "node:fs";

export const getAssistantsList = createSelector(
(state: RootState) => state?.assistant?.list ?? [],
);
```

A seguito di una revisione, è stato introdotto un nuovo selettore, più articolato, che incorpora un triplice controllo:

- Mappatura esplicita degli elementi della lista come istanze di `AssistantFe`, assicurando la corretta tipizzazione lato frontend.

- Filtro degli assistenti tramite validazione sull'identificativo `_id`, accettando solo quelli che corrispondono a una stringa di 24 caratteri (formato tipico degli ObjectId MongoDB).

- Prevenzione di ritorni di valori nulli o non definiti, evitando errori runtime e rendendo la UI più stabile.

``` {.JavaScript language="JavaScript" caption="Selettore corretto e robusto"}
export const getAssistantsList = createSelector(
(state: RootState) => state?.assistant?.list ?? [],
(assistants) =>
assistants
.filter(
(assistant) =>
typeof assistant._id === "string" && assistant._id.length === 24,
)
.map((assistant) => new AssistantFe(assistant)),
);
```

Questa modifica ha permesso di superare i limiti della versione precedente, garantendo maggiore robustezza e affidabilità nella gestione dei dati. Il selettore aggiornato ha infatti evitato il ritorno di valori nulli e ha permesso una corretta visualizzazione delle informazioni nei componenti grafici e nelle scene dedicate alle statistiche degli assistenti.

*Nota:* Un approccio di questo tipo si è rivelato particolarmente utile in contesti di lavoro collaborativo, dove la qualità e la validazione del codice assumono un ruolo centrale per la stabilità dell'applicativo.

## Implementazione endpoint API: statistiche per assistente {#implementazione-endpoint-api-statistiche-per-assistente .unnumbered}

Gli endpoint API rappresentano il punto di contatto tra frontend e backend, consentendo la comunicazione e lo scambio di dati in modo sicuro e strutturato. In particolare, un endpoint RESTful permette di esporre funzionalità specifiche dell'applicativo, come la raccolta e l'aggregazione di statistiche per ciascun assistente. L'efficacia di un endpoint dipende dalla chiarezza della sua interfaccia, dalla validazione dei parametri di input e dalla corretta gestione dei dati restituiti.

Nel caso in esame, è stato realizzato un endpoint dedicato alla restituzione di statistiche aggregate (chat e prospect) per assistente, con possibilità di filtrare per intervallo temporale e tipologia di aggregazione (giorno, mese, anno). Fondamentali sono stati la validazione dei parametri tramite schema (`yup`), la sicurezza tramite controllo dei permessi admin e l'aggregazione dei dati tramite query ottimizzate su MongoDB.

Di seguito si riporta un estratto semplificato della logica principale:

``` {.JavaScript language="JavaScript" caption="Estratto logica aggregazione statistiche"}
export default async function handler(req, res) {
    // Validazione permessi e parametri
    // ...
    // Query e aggregazione dati
    const chats = await Chat.aggregateStats(chatQuery, interval);
    const prospects = await Prospect.aggregateStats(prospectQuery, interval);
    
    // Formattazione risposta per grafici
    return res.json({
        bar: /* dati per grafico a barre */,
        calendar: /* dati per grafico a calendario */
    });
}
```

L'approccio seguito garantisce robustezza, sicurezza e flessibilità, permettendo al frontend di visualizzare dati sempre aggiornati e corretti.

# Appendice C

## Esempi di visualizzazione della scena fatture e organizzazioni

<figure id="fig:admin-organizations" data-latex-placement="H">
<img src="../images/listaorganizzazione.png" />
<figcaption>Pagina "Organizzazioni" del pannello Admin: elenco delle organizzazioni di test create (utilizzata per accedere alla scena delle fatture).</figcaption>
</figure>

<figure id="fig:organization-details" data-latex-placement="H">
<img src="../images/widgetfattura.png" />
<figcaption>Pagina dettaglio organizzazione: pulsante di accesso rapido alla sezione "Visualizza fatture" dal pannello dell’organizzazione.</figcaption>
</figure>

<figure id="fig:admin-invoices-scene" data-latex-placement="H">
<img src="../images/fatturalista.png" />
<figcaption>AdminInvoicesScene: interfaccia per il caricamento di nuove fatture (inserimento Payment ID e selezione PDF) e lista delle fatture già caricate con pulsante "Apri PDF".</figcaption>
</figure>

## Flusso operativo della gestione Fatture PDF

Di seguito una spiegazione semplificata del funzionamento della gestione delle fatture PDF dal lato Admin.

- **Caricamento PDF:** L'admin inserisce il `paymentId` e seleziona il file PDF. La UI invia una richiesta al backend tramite:

  ``` {.bash language="bash"}
  POST /api/admin/organizations/:organizationId/invoices
  ```

  Il server crea un record preliminare e restituisce un *signed upload URL* (link temporaneo per caricare il file su S3). Tramite questo link, il client esegue una richiesta PUT verso S3 per salvare il PDF.

- **Controlli e validazione:** Prima di generare il link di upload, il backend verifica:

  - la validità dei dati (ad esempio che il file sia effettivamente un PDF, che il `paymentId` sia presente);

  - il ruolo dell'utente, che deve essere admin;

- **Salvataggio file e metadati:**

  - Il PDF viene salvato su **AWS S3**.

  - I metadati (id, percorso, data, paymentId) vengono salvati in **MongoDB**, nel documento dell'organizzazione, campo `subscriptions.$.invoices`.

- **Visualizzazione e apertura PDF:** La UI admin richiama:

  ``` {.bash language="bash"}
  GET /api/admin/organizations/:organizationId/invoices
  GET /api/admin/organizations/:organizationId/invoices/:invoiceId/url
  ```

  - La prima API restituisce l'elenco ordinato delle fatture caricate.

  - La seconda genera un link temporaneo per aprire il PDF in una nuova scheda.

- **Sicurezza e restrizioni d'accesso:**

  - Tutte le API sono accessibili solo agli admin.

  - I link temporanei ai PDF hanno una durata limitata.

  - Il server verifica sempre che la fattura richiesta appartenga davvero all'organizzazione indicata.

In sintesi: il backend gestisce controlli e dati, S3 conserva i file, e l'interfaccia permette all'admin di caricare e consultare facilmente le fatture, in modo sicuro e ordinato.

::: thebibliography
99

Slides: Introduzione a JavaScript e TypeScript.\
[link](https://docs.google.com/presentation/d/1GdWtnTXBZurmDtBCj8OIYxnBs0JQKdddUtVCNT99ww/edit?usp=sharing)

Slides: Introduzione a React.js.\
[link](https://docs.google.com/presentation/d/1foY6sWeCDbQmmcg0U3g_uSfcB5thC879OXuc9vecxhA/edit?usp=sharing)

Slides: Node.js e REST API.\
[link](https://docs.google.com/presentation/d/19a2yF37o0OQ94QMIQ8Lc4HEQzXFaxMgCGfDrvrPvJhA/edit#slide=id.p)

Corso: Fullstack Web Development con NextJS.\
[link](https://academy.getapper.com/p/fullstack-web-development-with-nextjs-github-circleci-sentry-and-aws-amplify?coupon_code=LUCKYBOY&product_id=4966974)

Slides: Introduzione a Git.\
[link](https://docs.google.com/presentation/d/1a6KdrzGwnMGbgCqy302i2_xlKIuyeovWsRJFBmgVsbY/edit?usp=sharing) Video tutorial: Gestione progetti su GitHub.\
[link](https://fragmentssrl.slack.com/files/US6P4LCA0/F0569LLQJCX/github_projects_tutorial.mp4?origin_team=TS9D8LBTQ&origin_channel=GV4SHLUV6)

Guida: Sistema a Story Points.\
[link](https://fragmentssrl.slack.com/files/US6P4LCA0/F08RFFQMQKG/guida_agli_story_points.pdf?origin_team=TS9D8LBTQ&origin_channel=GV4SHLUV6)

Video tutorial: Introduzione a SaleAssistant AI.\
[link](https://fragmentssrl.slack.com/files/US6P4LCA0/F06T3DXL0TY/saleassistant_intro_tutorial.mp4?origin_team=TS9D8LBTQ&origin_channel=GV4SHLUV6)
:::
