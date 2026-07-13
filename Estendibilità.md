# Estendibilità

Uno degli obiettivi della specifica è che sia chiaro come integrare in futuro nuove funzionalità senza stravolgere il progetto. In questa pagina descrivo i punti di estensione previsti, che derivano direttamente dalle scelte di architettura.

Per aggiungere una **nuova abilità** basta definire un nuovo effetto: `AbilityEffect` è un'interfaccia funzionale, quindi l'effetto si scrive come lambda, tipicamente aggiungendo un metodo factory in `Abilities`. Nessun'altra parte del codice va toccata, perché motore e interfaccia lavorano su `Ability` in modo del tutto generico.

Un **nuovo tipo di danno** si aggiunge come valore dell'enum `DamageType`. Il calcolo del danno usa uno switch esaustivo, quindi è il compilatore stesso a segnalare il punto in cui va definito il comportamento del nuovo tipo: non c'è il rischio di dimenticarselo.

Una **nuova classe giocabile** è un nuovo valore dell'enum `SurvivorClass`, con i suoi attributi base e le sue abilità iniziali; il motore non va modificato. Allo stesso modo, **nuovi nemici e nuovi oggetti** si aggiungono con un metodo nelle rispettive factory (`EnemyFactory`, `ItemFactory`), che tengono in un posto solo la "ricetta" dei contenuti del gioco.

Per un **comportamento diverso del nemico** è sufficiente una nuova `EnemyStrategy`: essendo il pattern Strategy realizzato con un'interfaccia funzionale, un nemico più prudente (per esempio capace di curarsi quando è in difficoltà) è una lambda diversa passata al servizio di gioco, senza alcuna modifica al motore.

Per **cambiare il modo di salvare i dati** basta una nuova implementazione di `Repository<T>`: passare dalla serializzazione Java a un formato JSON o a un database non richiede modifiche al resto del codice, che dipende solo dall'astrazione.

Il punto di estensione più importante riguarda però **nuove interfacce e nuove piattaforme**. Il motore comunica esclusivamente tramite gli eventi `CombatEvent` e l'interfaccia grafica parla con il gioco solo attraverso la facciata `GameService`: nella `ui` non c'è logica di gioco. Per portare Wasteland su un'altra piattaforma (mobile, web) o realizzare un'interfaccia diversa si riutilizzano core, engine e persistence e si sostituisce soltanto lo strato di presentazione, che è esattamente l'estensibilità multi-dispositivo richiesta dalla specifica. Anche il motore stesso è sostituibile, dato che `CombatEngine` è un'interfaccia: una modalità di combattimento diversa dal duello a Punti Azione sarebbe un'altra implementazione che riusa personaggi, abilità ed eventi.

Come esempi concreti di sviluppi futuri, su questi punti di estensione si potrebbero costruire una campagna a ondate di difficoltà crescente, la persistenza dell'intero inventario, abilità con effetti prolungati nel tempo o nemici con strategie più elaborate, sempre senza riscrivere le parti esistenti.
