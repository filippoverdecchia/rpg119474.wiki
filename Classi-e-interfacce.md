# Classi e interfacce

In questa pagina descrivo le classi e le interfacce del progetto con le rispettive responsabilità, seguendo l'organizzazione in package.

## Il dominio (core)

Nel package `core.attribute` il record **`Attributes`** rappresenta i cinque attributi primari del personaggio (Forza, Percezione, Resistenza, Agilità e Fortuna), controlla che siano positivi e sa combinarsi con un modificatore; **`AttributeModifier`** è appunto la variazione applicabile agli attributi, per esempio il bonus di un oggetto, ed è sommabile con altri modificatori.

In `core.stats` il record **`DerivedStats`** calcola con una funzione pura le statistiche di combattimento a partire dagli attributi: punti vita massimi, difesa, iniziativa, Punti Azione e probabilità di critico. L'enum **`DamageType`** elenca i tipi di danno del gioco, che determinano quanta parte della difesa viene applicata.

In `core.dice` ho astratto la casualità: **`RandomSource`** è un'interfaccia funzionale che fornisce numeri casuali e permette una versione deterministica per i test, mentre **`Dice`** e **`RollResult`** rappresentano un tiro di dadi e il suo esito.

Il package `core.item` contiene la gerarchia sealed **`Item`**, che ammette solo i tre tipi concreti: **`Weapon`** (l'arma, con danno base, tipo di danno ed eventuale bonus agli attributi), **`Armor`** (l'armatura, con il suo bonus) e **`Consumable`** (un oggetto consumabile che ripristina punti vita). Completano il package l'enum **`Rarity`** e il contenitore generico **`Inventory<T extends Item>`**.

In `core.ability` un'abilità è il record **`Ability`** (nome, costo in Punti Azione, effetto); l'effetto è l'interfaccia funzionale **`AbilityEffect`**, che data la situazione produce un **`EffectResult`** (variazione di salute, messaggio, eventuale critico). **`DamageCalculator`** calcola il danno effettivo dopo la difesa in base al tipo, e **`Abilities`** è la factory delle abilità predefinite, che condividono uno schema comune per gli attacchi.

Infine `core.character`: l'interfaccia **`GameCharacter`** è il contratto comune di chi combatte (attributi, statistiche derivate, salute, abilità, subire danno e curarsi); **`AbstractCharacter`** raccoglie l'implementazione comune; **`PlayerCharacter`** è il sopravvissuto del giocatore, con classe, equipaggiamento, inventario, esperienza e livello, e sa convertirsi da e verso la propria fotografia salvabile; **`Enemy`** è l'avversario guidato dall'IA, con un danno naturale e l'esperienza che fornisce alla sconfitta; **`SurvivorClass`** è l'enum delle quattro classi giocabili con attributi base e abilità iniziali; **`ExperienceCurve`** è l'interfaccia funzionale che lega esperienza e livello; **`CharacterSnapshot`** è il record serializzabile che fotografa lo stato del personaggio.

## La logica di gioco (engine)

In `engine.event` ci sono i due pezzi del pattern Observer: l'interfaccia funzionale **`Observer<E>`** e la sorgente osservabile **`EventPublisher<E>`**, che registra gli osservatori e notifica loro gli eventi.

In `engine.combat` la gerarchia sealed **`CombatEvent`** elenca gli eventi possibili (inizio scontro, inizio turno, abilità usata, combattente sconfitto, fine scontro), gestibili con switch esaustivi. **`CombatEngine`** è il contratto del motore (avviare, sapere a chi tocca, usare un'abilità, chiudere il turno, conoscere esito e vincitore), **`TurnOrder`** ordina i combattenti per iniziativa e li scorre ciclicamente, e **`TurnBasedCombatEngine`** è l'implementazione a Punti Azione che applica le abilità e pubblica gli eventi.

In `engine.ai` l'interfaccia funzionale **`EnemyStrategy`** decide la mossa del nemico, il record **`EnemyAction`** rappresenta l'azione scelta e **`EnemyStrategies`** offre le strategie pronte (aggressiva e casuale).

In `engine.factory` le classi **`CharacterFactory`**, **`EnemyFactory`** e **`ItemFactory`** creano rispettivamente i sopravvissuti già equipaggiati, i nemici predefiniti e gli oggetti.

Al livello superiore, **`GameService`** è l'interfaccia che l'interfaccia grafica usa per giocare: avviare un duello, far agire il giocatore, terminare il turno; **`DefaultGameService`** la implementa collegando il motore e la strategia del nemico, che guida automaticamente nel suo turno.

## Persistenza e interfaccia (persistence, ui)

In `persistence` l'interfaccia generica **`Repository<T>`** definisce salvataggio, caricamento, elenco ed eliminazione di entità identificate da un id; **`FileRepository<T extends Serializable>`** la implementa con la serializzazione Java su file, e **`PersistenceException`** incapsula gli errori di input/output.

In `ui`, **`Launcher`** avvia l'applicazione, **`GameApplication`** gestisce le schermate e collega gioco, progressione e persistenza, **`SetupView`** è la schermata iniziale per creare o caricare il sopravvissuto e **`CombatView`** è la schermata di combattimento con log, comandi e salvataggio.
