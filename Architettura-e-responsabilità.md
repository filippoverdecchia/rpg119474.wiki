# Architettura e responsabilità

## L'organizzazione a strati

Ho organizzato il codice in quattro strati, con le dipendenze rivolte sempre verso l'interno: la `ui` conosce l'`engine` e la `persistence`, l'`engine` conosce solo il `core`, e il `core` non dipende da nessuno.

```
ui  ->  engine  ->  core
    ->  persistence
```

Il `core` contiene il dominio del gioco: attributi, statistiche, oggetti, abilità e personaggi. L'`engine` contiene la logica di gioco vera e propria: il motore di combattimento a turni, gli eventi, l'intelligenza artificiale dei nemici, le factory dei contenuti e il servizio di alto livello usato dall'interfaccia. La `persistence` si occupa di salvare e caricare i dati dietro un'astrazione, e la `ui` realizza l'interfaccia JavaFX senza contenere logica di gioco.

Questa separazione risponde direttamente alla richiesta della specifica di predisporre l'applicazione all'uso su più dispositivi: per una versione mobile o web basterebbe riscrivere lo strato `ui`, riutilizzando core, engine e persistence così come sono.

## Le responsabilità individuate

Nel progettare il sistema ho cercato di dare a ogni componente una responsabilità sola e chiara. I dati di gioco (attributi, statistiche, oggetti) sono rappresentati da value object immutabili. Il calcolo delle statistiche di combattimento a partire dagli attributi è una funzione pura, isolata in `DerivedStats`. Il comportamento delle abilità è descritto da effetti scritti come funzioni. I combattenti condividono l'astrazione `GameCharacter`, con due realizzazioni concrete per il giocatore e per il nemico. Lo svolgimento del combattimento è responsabilità del motore, mentre le decisioni del nemico spettano a una strategia intercambiabile. Ciò che accade viene comunicato tramite eventi pubblicati a degli osservatori. La creazione dei contenuti è affidata a factory dedicate, l'accesso dell'interfaccia al gioco passa da un unico servizio di facciata e il salvataggio dei dati sta dietro l'interfaccia `Repository`.

## I principi SOLID nel progetto

Ho cercato di applicare i principi SOLID in modo concreto e non di facciata. Ogni classe ha una responsabilità singola: per fare qualche esempio, `TurnOrder` si occupa soltanto dell'ordine dei turni, `DamageCalculator` soltanto del calcolo del danno, `FileRepository` soltanto del salvataggio su file. Il progetto è aperto alle estensioni ma chiuso alle modifiche: nuove abilità, oggetti, nemici, classi giocabili o strategie si aggiungono senza toccare il codice esistente, come mostro nella pagina dedicata. Le due implementazioni di `GameCharacter` sono sostituibili ovunque sia richiesto un combattente generico. Le interfacce sono piccole e mirate (`Observer`, `EnemyStrategy`, `Repository`, `CombatEngine`, `GameService`), così chi le implementa non è costretto a dipendere da metodi che non gli servono. Infine ho invertito le dipendenze scomode: la casualità (`RandomSource`), la curva di esperienza (`ExperienceCurve`), il motore e la persistenza sono astrazioni che vengono iniettate, il che rende il codice testabile (nei test uso una sorgente di casualità deterministica) e l'interfaccia dipende dal contratto `GameService` e non dall'implementazione.

## I design pattern utilizzati

Nel progetto compaiono alcuni design pattern visti nel corso, usati dove risolvevano un problema reale. Il pattern **Observer** disaccoppia il motore da chi lo osserva: il motore pubblica gli eventi di combattimento tramite `EventPublisher` senza sapere chi li riceve, e infatti oggi li ascolta la GUI ma potrebbe farlo qualunque altro componente. Il pattern **Strategy** governa l'intelligenza artificiale del nemico: `EnemyStrategy` è un'interfaccia funzionale e il comportamento si sceglie a runtime. Le classi `CharacterFactory`, `EnemyFactory` e `ItemFactory` applicano il pattern **Factory** per centralizzare la creazione dei contenuti. `GameService` è una **facciata** che offre all'interfaccia un punto d'accesso semplice nascondendo motore e IA. Infine `CharacterSnapshot` riprende l'idea del pattern **Memento** in forma semplificata: cattura lo stato salvabile del personaggio separandolo dall'oggetto a runtime.

## Gli strumenti del linguaggio

Ho usato le funzionalità di Java viste a lezione dove risultavano utili: i record per i value object immutabili, le gerarchie sealed con il pattern matching per gli oggetti e per gli eventi di combattimento (così gli switch sono esaustivi e controllati dal compilatore), i generici per inventario, repository e pubblicazione degli eventi, le interfacce funzionali con lambda e method reference per effetti, osservatori, strategie e sorgenti di casualità, e gli stream dove semplificavano il codice.
