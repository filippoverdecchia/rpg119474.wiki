# Persistenza

## Come sono organizzati i dati

Ciò che viene reso persistente è una **partita**: non soltanto il sopravvissuto, ma anche il punto del percorso a cui è arrivato. I due dati sono tenuti insieme dal record `CampaignSave`, che contiene la fotografia del personaggio e il numero della tappa da affrontare.

Ho scelto di comporli così, e non di aggiungere il progresso dentro la fotografia del personaggio, perché la tappa raggiunta non è una caratteristica del sopravvissuto: lo stesso personaggio potrebbe in futuro affrontare percorsi diversi. Tenendo separate le due cose il modello del personaggio resta indipendente dalla modalità di gioco.

La fotografia del personaggio è il record `CharacterSnapshot`, che contiene il nome, la classe, l'esperienza totale (da cui si ricava il livello), i punti vita correnti, l'eventuale equipaggiamento e l'intero contenuto dell'inventario. Non viene serializzato l'oggetto `PlayerCharacter` "vivo" perché le sue abilità sono modellate come funzioni, che non si prestano a essere salvate. Separando lo stato salvabile dal comportamento ottengo due vantaggi: la fotografia è fatta solo di dati semplici, e al caricamento le abilità vengono ricostruite a partire dalla classe del personaggio, risultando sempre allineate alla versione corrente del gioco.

La conversione nei due sensi non sta dentro `PlayerCharacter` ma nella classe `CharacterSnapshots`, che fa soltanto quello: il personaggio deve sapere come cresce, come si equipaggia e come combatte, non in quale forma venga conservato su disco. Perché tutto funzioni, la gerarchia `Item` estende `Serializable`: essendo sealed e quindi chiusa, ogni oggetto del gioco è salvabile per costruzione, senza doverlo ricordare in ciascun sottotipo.

## Come è garantita la persistenza

L'accesso ai dati passa da un'astrazione generica, l'interfaccia `Repository<T>`, che espone le quattro operazioni fondamentali: salvare un'entità con un identificativo, caricarla, elencare gli identificativi presenti ed eliminarne una. La logica di gioco e l'interfaccia grafica dipendono soltanto da questa interfaccia e non sanno nulla del modo concreto in cui i dati vengono scritti.

Di questa interfaccia esistono **due implementazioni**, che ho scritto proprio per verificare sul campo che l'astrazione regga.

La prima, `FileRepository<T extends Serializable>`, usa la **serializzazione binaria di Java**: ogni entità viene scritta come file `<id>.dat`. Il vincolo generico garantisce già in compilazione che nel repository possano finire solo entità serializzabili. È la soluzione più immediata, ma il file è illeggibile e dipende dalla forma esatta delle classi Java, tanto che modificare un campo di un record rende inutilizzabili i salvataggi precedenti.

La seconda, `JsonRepository<T>`, usa la libreria **Gson** e salva ogni entità come file `<id>.json` indentato e leggibile. Qui si è presentato un problema interessante: l'inventario è dichiarato come lista di `Item`, un'interfaccia sealed, e dal solo JSON non si potrebbe sapere quale dei tre tipi ricostruire in lettura. L'ho risolto con `ItemJsonAdapter`, che in scrittura aggiunge un campo `type` come discriminante e in lettura lo usa per scegliere il tipo giusto. Il campo compare solo dentro l'inventario e non sull'arma o sull'armatura equipaggiate, perché quelle sono dichiarate con il loro tipo concreto e non c'è ambiguità da sciogliere.

L'applicazione usa `JsonRepository`; `FileRepository` resta disponibile come implementazione alternativa ed è coperta dai propri test. Passare dall'una all'altra significa cambiare **una sola riga**, quella in cui il repository viene costruito in `GameApplication`: nessun'altra parte del programma si accorge del cambio di formato. Gli errori di input/output, in entrambi i casi, vengono incapsulati in una `PersistenceException`.

## Il flusso nell'applicazione

Il salvataggio avviene **automaticamente al termine di ogni tappa**, e può essere richiesto in qualsiasi momento dal pulsante nella schermata di combattimento: in entrambi i casi l'applicazione chiede alla sessione la fotografia della partita e la consegna al repository, usando come identificativo il nome del personaggio ripulito dai caratteri non validi per un nome di file.

Nella schermata iniziale l'elenco delle partite salvate viene popolato con `listIds()`; scegliendone una, il salvataggio viene letto e la sessione riprende dal punto esatto in cui era stata lasciata, con il personaggio cresciuto, l'equipaggiamento indossato e lo zaino pieno di quello che aveva raccolto.

La persistenza non è quindi una funzione isolata: è ciò che permette a una campagna di otto tappe di essere affrontata in più sessioni di gioco, ed è la ragione per cui la progressione del personaggio ha valore.
