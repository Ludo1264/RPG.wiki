# La Torre dei Tre Sigilli — Documentazione di Progetto

Documentazione tecnica dell'applicativo **La Torre dei Tre Sigilli**, realizzato in Java 21 con interfaccia grafica JavaFX, gestione build tramite Gradle e persistenza su file JSON, nell'ambito del corso di **Metodologie di Programmazione** (matricola `126415`, package `it.unicam.cs.mpgc.rpg126415`).

---

## 1. Funzionalità implementate
- **Avvio partita e creazione eroe**: possibilità di avviare una nuova avventura scegliendo il nome dell'eroe e la classe (**Guerriero** o **Mago**), oppure di caricare una partita precedentemente salvata.
- **Progressione nella Torre**: avanzamento sequenziale attraverso gli incontri previsti nella Torre fino allo scontro con il boss finale, con gestione dello stato dell'avventura (in corso, completata con vittoria, sconfitta).
- **Combattimento a turni**: esecuzione dei turni tra l'eroe e il nemico corrente con aggiornamento dei punti vita, gestione della sconfitta e calcolo dell'esito dello scontro.
- **Esperienza, livelli e ricompense**: acquisizione di punti esperienza (XP) e avanzamento di livello dell'eroe al superamento degli incontri, con applicazione di ricompense (come potenziamento dell'attacco o cura).
- **Persistenza della partita**: salvataggio su disco dello stato corrente della partita e caricamento successivo per riprendere da dove ci si era fermati.

---

## 2. Responsabilità individuate e architettura
Il progetto adotta un'organizzazione a strati (con approccio orientato a MVC / separazione delle responsabilità) per isolare la logica di gioco dagli aspetti tecnici di presentazione e persistenza:

- **Dominio (`model` e `service`)**: contiene le entità del gioco, le regole del combattimento, la progressione dell'avventura e le astrazioni di servizio. Non dipende da JavaFX né dal formato di salvataggio su disco.
- **Persistenza (`persistence`)**: incapsula la serializzazione e deserializzazione dei dati di partita verso/da file JSON, implementando le astrazioni definite dal dominio.
- **Interfaccia utente (`ui`)**: gestisce la finestra grafica JavaFX, l'interazione con l'utente e il coordinamento tra vista e logica applicativa tramite il controller.

Questa separazione permette di sostituire o affiancare l'interfaccia JavaFX con interfacce desktop alternative, web o mobile, oppure cambiare il meccanismo di salvataggio, senza riscrivere le regole del gioco.

---

## 3. Classi e interfacce sviluppate

### Package `it.unicam.cs.mpgc.rpg126415`
- **`Main`**: punto di ingresso dell'applicazione JavaFX, inizializza la scena principale e avvia l'interfaccia grafica.

### Package `it.unicam.cs.mpgc.rpg126415.domain.model`
- **`Eroe`** *(classe astratta)*: rappresenta il protagonista con attributi e comportamenti comuni (nome, punti vita, statistiche, XP, livello, stato di vita, avanzamento di livello e azioni base di combattimento).
- **`Guerriero`**: specializzazione di `Eroe` con caratteristiche e bilanciamento propri del combattente corpo a corpo.
- **`Mago`**: specializzazione di `Eroe` con caratteristiche e bilanciamento propri dell'incantatore.
- **`Nemico`**: rappresenta gli avversari affrontati nella Torre (come Goblin, Scheletro e Boss finale) con relative statistiche, punti vita e ricompense/XP offerte.
- **`Incontro`**: modella una singola tappa/sfida della Torre associando l'avversario e lo stato dell'incontro.
- **`Ricompensa`** *(interfaccia)*: definisce il contratto per applicare un beneficio all'eroe al termine di un incontro o avanzamento.
- **`RicompensaAttacco`**: implementazione di `Ricompensa` che incrementa il valore di attacco dell'eroe.
- **`RicompensaCura`**: implementazione di `Ricompensa` che ripristina punti vita all'eroe.

### Package `it.unicam.cs.mpgc.rpg126415.domain.service`
- **`Avventura`**: orchestra il flusso complessivo della partita (sequenza degli incontri, avanzamento, esecuzione dei turni, vittoria/sconfitta e stato generale dell'avventura).
- **`Combattimento`**: gestisce la logica del singolo scontro a turni tra l'eroe e il nemico.
- **`ArchivioPartita`** *(interfaccia)*: definisce le operazioni astratte per salvare e caricare una partita, disaccoppiando il dominio dalla tecnologia di persistenza.

### Package `it.unicam.cs.mpgc.rpg126415.persistence`
- **`SalvataggioDati`**: struttura/modello dati pensato per rappresentare in modo serializzabile lo stato essenziale della partita da scrivere o leggere in JSON.
- **`ArchivioPartitaJson`**: implementazione di `ArchivioPartita` che gestisce la lettura e scrittura dei file di salvataggio in formato JSON.

### Package `it.unicam.cs.mpgc.rpg126415.ui`
- **`GiocoController`**: coordina le azioni dell'utente provenienti dalla vista con i servizi di dominio (`Avventura`, combattimento) e di persistenza (`ArchivioPartita`), aggiornando lo stato visualizzato.
- **`VistaPrincipale`**: costruisce e aggiorna i componenti grafici JavaFX (schermata iniziale/creazione eroe, pannelli di stato, log di combattimento, pulsanti azione e salvataggio/caricamento).

---

## 4. Organizzazione dei dati e persistenza
Lo stato dinamico del gioco risiede nelle entità di dominio (`Eroe`, `Avventura`, `Incontro`, `Nemico`). Per garantire la persistenza senza appesantire o vincolare il dominio al formato su disco:

1. Il dominio espone l'interfaccia **`ArchivioPartita`**, definendo cosa serve per salvare e caricare una partita.
2. **`SalvataggioDati`** raccoglie le informazioni rilevanti della partita (ad esempio tipo e statistiche dell'eroe, livello, XP, avanzamento nella Torre/incontro corrente) in una forma adatta alla serializzazione.
3. **`ArchivioPartitaJson`** si occupa di scrivere su file JSON in fase di salvataggio e di ricostruire lo stato della partita in fase di caricamento, gestendo eventuali errori di I/O o file non validi.

---

## 5. Meccanismi per l'estendibilità futura
Il progetto è strutturato per facilitare future evoluzioni (nuovi contenuti e supporto multi-dispositivo):

- **Nuove classi di personaggi**: è possibile aggiungere nuovi archetipi estendendo `Eroe` senza modificare `Combattimento` o `Avventura`.
- **Nuovi tipi di ricompense o effetti**: implementando l'interfaccia `Ricompensa` si possono introdurre nuovi bonus o meccaniche post-combattimento in modo modulare.
- **Nuovi formati o destinazioni di salvataggio**: implementando `ArchivioPartita` (es. database, cloud o altro formato) si può sostituire o affiancare `ArchivioPartitaJson` senza impattare la logica di gioco.
- **Estensione a Web, Mobile o altre UI**: poiché `Avventura`, `Combattimento` e `ArchivioPartita` sono indipendenti da JavaFX, la logica di dominio può essere riutilizzata come backend/core per altre interfacce o client.

---

## 6. Dichiarazione dettagliata sull'uso di strumenti di AI
Durante lo sviluppo del progetto sono stati utilizzati strumenti di Intelligenza Artificiale generativa come supporto per confrontare idee sulle meccaniche di gioco, sui personaggi e sull'interfaccia, oltre che per chiarire concetti di Java e JavaFX e risolvere problemi.

In particolare, l'uso dell'AI ha riguardato:
- **Ideazione e progettazione**: confronto su struttura a turni, progressione degli incontri nella Torre, separazione tra dominio, persistenza e interfaccia grafica e impostazione della documentazione.
- **Supporto tecnico su Java e JavaFX**: chiarimenti su sintassi, gestione degli eventi/schermate in JavaFX, configurazione Gradle e serializzazione/gestione file.
- **Debugging e revisione**: aiuto nell'individuare cause di errori di compilazione o comportamento e nel rifinire l'organizzazione delle classi.

Le decisioni finali sul gioco, sulle regole adottate, sulle modifiche al codice e sulle verifiche pratiche di esecuzione e funzionamento sono state prese e validate dall'autore.