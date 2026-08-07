# Classi e interfacce

In questa pagina descrivo le classi e le interfacce del progetto con le rispettive responsabilità, seguendo l'organizzazione in package.

## Il dominio (core)

Nel package `core.attribute` il record **`Attributes`** rappresenta i cinque attributi primari del personaggio (Forza, Percezione, Resistenza, Agilità e Fortuna), controlla che siano positivi e sa combinarsi con un modificatore; **`AttributeModifier`** è appunto la variazione applicabile agli attributi, per esempio il bonus di un oggetto, ed è sommabile con altri modificatori.

In `core.stats` il record **`DerivedStats`** calcola con una funzione pura le statistiche di combattimento a partire dagli attributi: punti vita massimi, difesa, iniziativa, Punti Azione e probabilità di critico. L'enum **`DamageType`** elenca i tipi di danno del gioco, che determinano quanta parte della difesa viene applicata.

In `core.dice` ho astratto la casualità: **`RandomSource`** è un'interfaccia funzionale che fornisce numeri casuali e permette una versione deterministica per i test, mentre **`Dice`** e **`RollResult`** rappresentano un tiro di dadi e il suo esito.

Il package `core.item` contiene la gerarchia sealed **`Item`**, che ammette solo tre tipi concreti: **`Weapon`** (danno base, tipo di danno ed eventuale bonus agli attributi), **`Armor`** (bonus agli attributi) e **`Consumable`** (oggetto che ripristina punti vita). L'interfaccia estende `Serializable`, così ogni oggetto del gioco è per costruzione salvabile, e offre un metodo `equippable()` che, con uno switch esaustivo sulla gerarchia, distingue ciò che si indossa da ciò che si consuma: è il dominio a saperlo, non l'interfaccia grafica. Completano il package l'enum **`Rarity`** e il contenitore generico **`Inventory<T extends Item>`**.

In `core.ability` un'abilità è il record **`Ability`** (nome, costo in Punti Azione, effetto), che impone come invariante un costo di almeno un Punto Azione: un'azione gratuita permetterebbe di agire indefinitamente e annullerebbe l'economia dei turni. L'effetto è l'interfaccia funzionale **`AbilityEffect`**, che data la situazione produce un **`EffectResult`** (variazione di salute, messaggio, eventuale critico). **`DamageCalculator`** calcola il danno effettivo dopo la difesa in base al tipo, e **`Abilities`** è la factory delle abilità predefinite, che condividono uno schema comune per gli attacchi.

Infine `core.character`: l'interfaccia **`GameCharacter`** è il contratto comune di chi combatte (attributi, statistiche derivate, salute, abilità, subire danno e curarsi); **`AbstractCharacter`** raccoglie l'implementazione comune; **`PlayerCharacter`** è il sopravvissuto del giocatore, con classe, equipaggiamento, inventario, esperienza e livello, sa equipaggiare un oggetto preso dallo zaino restituendovi quello sostituito, e sa convertirsi da e verso la propria fotografia salvabile; **`Enemy`** è l'avversario guidato dall'IA, con un danno naturale e l'esperienza che fornisce alla sconfitta; **`SurvivorClass`** è l'enum delle quattro classi giocabili con attributi base e abilità iniziali; **`ExperienceCurve`** è l'interfaccia funzionale che lega esperienza e livello; **`CharacterSnapshot`** è il record serializzabile che fotografa lo stato del personaggio.

## La logica di gioco (engine)

In `engine.event` ci sono i due pezzi del pattern Observer: l'interfaccia funzionale **`Observer<E>`** e la sorgente osservabile **`EventPublisher<E>`**, che registra gli osservatori e notifica loro gli eventi.

In `engine.combat` la gerarchia sealed **`CombatEvent`** elenca gli eventi possibili (inizio scontro, inizio turno, abilità usata, oggetto usato, combattente sconfitto, fine scontro), gestibili con switch esaustivi. **`CombatEngine`** è il contratto del motore — avviare, sapere a chi tocca, usare un'abilità o un consumabile, chiudere il turno, conoscere esito e vincitore — e dichiara come costante il costo in Punti Azione dell'uso di un oggetto. **`TurnOrder`** ordina i combattenti per iniziativa e li scorre ciclicamente, e **`TurnBasedCombatEngine`** è l'implementazione a Punti Azione che applica le azioni e pubblica gli eventi.

In `engine.ai` l'interfaccia funzionale **`EnemyStrategy`** decide la mossa del nemico, il record **`EnemyAction`** rappresenta l'azione scelta e **`EnemyStrategies`** offre le strategie pronte, quella aggressiva e quella casuale.

In `engine.progression` sta la ricompensa della vittoria: **`ProgressionService`** è l'interfaccia funzionale che definisce la regola, **`DefaultProgressionService`** la applica assegnando esperienza, gestendo il passaggio di livello, ripristinando i punti vita e raccogliendo il bottino nell'inventario, e il record **`VictoryOutcome`** ne riporta l'esito — esperienza guadagnata, livello prima e dopo, oggetti recuperati — come dato puro, senza testo per l'utente.

In `engine.loot` vive la regola del bottino: **`LootService`** è l'interfaccia funzionale che decide cosa lascia un nemico sconfitto, il record **`LootEntry`** è una riga della tabella (quale oggetto, con quale probabilità, da quali nemici) e **`DefaultLootService`** estrae il bottino applicando la tabella.

In `engine.factory` le classi **`CharacterFactory`**, **`EnemyFactory`** e **`ItemFactory`** creano rispettivamente i sopravvissuti già equipaggiati, i nemici predefiniti e gli oggetti; `EnemyFactory` mantiene anche il catalogo dei nemici disponibili e sa estrarne uno a caso.

Al livello superiore, **`GameService`** è l'interfaccia che l'interfaccia grafica usa per giocare: avviare un duello, far agire il giocatore con un'abilità o un consumabile, terminare il turno, riscuotere la ricompensa della vittoria. **`DefaultGameService`** la implementa collegando motore, strategia del nemico e servizio di progressione, e guida automaticamente i turni dell'avversario.

## Persistenza e interfaccia (persistence, ui)

In `persistence` l'interfaccia generica **`Repository<T>`** definisce salvataggio, caricamento, elenco ed eliminazione di entità identificate da un id. Ne esistono due realizzazioni: **`JsonRepository<T>`**, che usa la libreria Gson e produce salvataggi leggibili, e **`FileRepository<T extends Serializable>`**, basata sulla serializzazione binaria di Java. **`ItemJsonAdapter`** insegna a Gson a trattare la gerarchia sealed degli oggetti, aggiungendo il campo che distingue armi, armature e consumabili, e **`PersistenceException`** incapsula gli errori di input/output.

In `ui`, **`Launcher`** avvia l'applicazione, **`GameApplication`** gestisce le schermate e collega gioco e persistenza senza contenere regole di gioco, **`SetupView`** è la schermata iniziale per creare o caricare il sopravvissuto e **`CombatView`** è la schermata di combattimento con log, comandi, zaino e salvataggio. **`CombatEventFormatter`** traduce in frasi gli eventi e l'esito della vittoria: sta nella presentazione perché è formattazione, non logica, ed è in un posto solo perché la stessa traduzione non venga duplicata in più schermate.

## Test

Il progetto è accompagnato da una cinquantina di test JUnit che coprono il calcolo delle statistiche, il danno per tipo, la progressione e il bottino, le regole del motore a turni (costo e ricarica dei Punti Azione, rifiuto delle azioni troppo costose, eventi pubblicati, fine del combattimento), le strategie dell'intelligenza artificiale, l'equipaggiamento dallo zaino e il salvataggio con ricarica. Sono resi possibili dalle astrazioni iniettate: nei test la casualità diventa deterministica, la regola del bottino si sostituisce con una lambda di una riga e le abilità si costruiscono su misura, senza librerie di mock.
