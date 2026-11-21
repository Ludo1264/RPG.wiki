La Torre dei Tre Sigilli — Documentazione di Progetto
Descrizione generale
La Torre dei Tre Sigilli è un gioco di ruolo a turni realizzato in Java 25 con interfaccia grafica JavaFX. Il giocatore crea un eroe scegliendo un nome e una classe, Guerriero o Mago, poi affronta in sequenza Goblin, Scheletro e il boss finale.

Durante i combattimenti l’eroe attacca per primo. Se il nemico sopravvive, contrattacca. Sconfiggere un nemico assegna punti esperienza e, raggiunta la soglia prevista, l’eroe sale di livello. Alcune vittorie assegnano anche una ricompensa.

Il gioco permette di salvare e caricare una partita usando un file JSON. La logica di gioco, l’interfaccia e la persistenza sono organizzate in classi distinte, così da rendere più semplice mantenere ed estendere il progetto.
Funzionalità implementate
- Avvio partita e creazione eroe: possibilità di avviare una nuova avventura scegliendo il nome dell’eroe e la classe, Guerriero o Mago, oppure di caricare una partita precedentemente salvata.
- Progressione nella Torre: avanzamento sequenziale attraverso gli incontri previsti nella Torre fino allo scontro con il boss finale, con gestione dello stato dell’avventura: in corso, completata con vittoria o sconfitta.
- Combattimento a turni: l’eroe attacca per primo; se il nemico sopravvive, contrattacca. Il gioco aggiorna i punti vita e determina l’esito dello scontro.
- Esperienza, livelli e ricompense: sconfiggere i nemici assegna punti esperienza. Ogni 50 XP l’eroe sale di livello, aumentando di 10 i punti vita massimi e attuali e di 2 il danno base.
- Ricompense dopo gli incontri: dopo il Goblin, il Guerriero riceve un’Ascia da Guerra che aumenta l’attacco di 6 punti, mentre il Mago riceve una Sfera di Fuoco che lo aumenta di 8 punti. Dopo lo Scheletro, entrambi ricevono una Pozione Curativa che recupera fino a 40 punti vita, senza superare il massimo.
- Conclusione della partita: la vittoria si ottiene superando i tre incontri; la sconfitta si verifica quando l’eroe raggiunge zero punti vita.
- Salvataggio e caricamento: la partita salva le statistiche dell’eroe e l’indice dell’incontro corrente. Se si salva durante un combattimento, gli HP persi dal nemico non vengono conservati e, al caricamento, il nemico riparte dai suoi punti vita massimi.
Il Guerriero inizia con 100 punti vita e 15 punti di attacco; il Mago con 70 punti vita e 20 punti di attacco. I nemici hanno le seguenti statistiche:
- Goblin: 45 punti vita, 8 danni e 50 XP.
- Scheletro: 75 punti vita, 13 danni e 70 XP.
- Boss: 130 punti vita, 18 danni e 100 XP.
Organizzazione e responsabilità delle classi
Le classi Java appartengono al package principale it.unicam.cs.mpgc.rpg126415 e ai suoi sottopackage.
Package it.unicam.cs.mpgc.rpg126415
- Main è il punto di ingresso dell’applicazione JavaFX. Inizializza la scena principale e avvia l’interfaccia grafica.
Package it.unicam.cs.mpgc.rpg126415.domain.model
- Eroe è una classe astratta che rappresenta il protagonista e contiene i dati e i comportamenti comuni, come nome, punti vita, statistiche, XP, livello, stato di vita, avanzamento di livello e azioni base di combattimento.
- Guerriero è una specializzazione di Eroe con le statistiche iniziali del combattente.
- Mago è una specializzazione di Eroe con le statistiche iniziali dell’incantatore.
- Nemico rappresenta gli avversari affrontati nella Torre con nome, punti vita, danno base e XP assegnati alla sconfitta.
- Incontro associa un nemico all’eventuale ricompensa prevista. L’indice dell’incontro corrente è gestito da Avventura.
- Ricompensa è un’interfaccia che definisce le operazioni comuni per descrivere e applicare un beneficio all’eroe.
- RicompensaAttacco incrementa il valore di attacco dell’eroe.
- RicompensaCura ripristina punti vita all’eroe entro il suo limite massimo.
Package it.unicam.cs.mpgc.rpg126415.domain.service
- Avventura coordina la sequenza degli incontri, i turni, l’applicazione delle ricompense e lo stato complessivo della partita.
- Combattimento gestisce gli attacchi dell’eroe e del nemico e l’ordine delle azioni durante un turno.
- ArchivioPartita è un’interfaccia che definisce le operazioni per salvare e caricare una partita, separando la logica di gioco dalla tecnologia di persistenza.
Package it.unicam.cs.mpgc.rpg126415.persistence
- SalvataggioDati raccoglie i dati dell’eroe e l’indice dell’incontro corrente da scrivere o leggere nel file JSON.
- ArchivioPartitaJson implementa ArchivioPartita e gestisce la lettura e la scrittura dei file di salvataggio in formato JSON.
Package it.unicam.cs.mpgc.rpg126415.ui
- GiocoController coordina le azioni richieste dall’utente con i servizi di gioco e le operazioni di salvataggio e caricamento.
- VistaPrincipale costruisce e aggiorna le schermate JavaFX, mostra le informazioni della partita e collega i pulsanti alle azioni del controller.
Avvio dell’applicazione
Main è il punto di avvio dell’applicazione. Crea l’archivio JSON, il controller e la vista principale, quindi mostra la finestra JavaFX.
Avvio del progetto
Il progetto richiede Java 21 e include Gradle Wrapper.

Su Linux o macOS, per compilare ed eseguire:
./gradlew build
./gradlew run
Su Windows PowerShell:
.\gradlew.bat build
.\gradlew.bat run
Organizzazione dei dati e persistenza
La persistenza è gestita dall’interfaccia ArchivioPartita e dalla sua implementazione ArchivioPartitaJson. Il file viene salvato nel percorso salvataggi/partita.json, relativo alla directory da cui viene eseguita l’applicazione.

SalvataggioDati contiene il tipo e il nome dell’eroe, i suoi punti vita massimi e attuali, il danno base, il livello, gli XP e l’indice dell’incontro corrente. Quando si carica il file, ArchivioPartitaJson ricrea l’eroe e l’avventura a partire da questi dati.

Il salvataggio non memorizza i punti vita correnti del nemico. Di conseguenza, se si salva durante un combattimento e poi si carica la partita, l’eroe mantiene le proprie statistiche, ma il nemico dell’incontro riparte dai suoi punti vita massimi.

L’interfaccia ArchivioPartita separa le operazioni di salvataggio dalla loro implementazione. In futuro si potrebbe realizzare un’altra implementazione, per esempio per usare un database.
Estendibilità e possibili sviluppi
La separazione tra interfaccia, servizi, entità e persistenza offre punti distinti in cui introdurre nuove funzionalità:
- Nuovi eroi: si possono creare nuove classi estendendo Eroe e riutilizzare la logica comune di Combattimento. Per integrarli completamente occorre aggiornare anche la selezione dell’eroe e la ricostruzione dal salvataggio. La scelta della prima ricompensa è attualmente gestita da Avventura in base al tipo di eroe.
- Nuovi nemici o incontri: la sequenza e le statistiche attuali sono definite in Avventura; per aggiungere o modificare gli incontri occorre quindi intervenire in quella classe.
- Nuove ricompense: si possono introdurre altri benefici creando nuove classi che implementano Ricompensa.
- Nuovi sistemi di persistenza: si può creare un’altra implementazione di ArchivioPartita per usare un formato o una destinazione di salvataggio diversi, come un database.
- Nuove interfacce: Avventura e Combattimento non dipendono da JavaFX e possono essere riutilizzati come nucleo della logica di gioco. Per supportare altri dispositivi occorre realizzare e collegare una nuova interfaccia.
Dichiarazione dettagliata sull’uso di strumenti di AI
Durante lo sviluppo del progetto sono stati utilizzati strumenti di Intelligenza Artificiale generativa come supporto per confrontare idee sulle meccaniche di gioco, sui personaggi e sull’interfaccia, oltre che per chiarire concetti di Java e JavaFX e risolvere problemi.

In particolare, l’uso dell’AI ha riguardato:
Durante lo sviluppo del progetto ho utilizzato ChatGPT come strumento di supporto per progettare il gioco e approfondire gli argomenti affrontati durante le lezioni, in particolare la programmazione a oggetti in Java, la separazione delle responsabilità, l’interfaccia JavaFX e la gestione dei dati in formato JSON.

ChatGPT è stato utilizzato per chiarire concetti, confrontare possibili soluzioni progettuali e ricevere suggerimenti sull’organizzazione delle classi e sull’implementazione di metodi e funzionalità. È stato inoltre utile per comprendere errori e valutare possibili soluzioni durante lo sviluppo. I suggerimenti di codice sono stati esaminati e integrati nel progetto dall’autrice.

Le decisioni finali sulle funzionalità e sull’organizzazione del progetto sono state prese dall’autrice.
