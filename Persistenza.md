# Persistenza

## Come sono organizzati i dati

L'entità che viene resa persistente è il sopravvissuto del giocatore. Ho scelto però di non serializzare direttamente l'oggetto `PlayerCharacter` "vivo", ma una sua fotografia di soli dati: il record `CharacterSnapshot`, che contiene il nome, la classe, l'esperienza totale (da cui si ricava il livello), i punti vita correnti, l'eventuale equipaggiamento e l'intero contenuto dell'inventario.

Il motivo di questa scelta è che le abilità del personaggio sono modellate come funzioni (lambda), che non si prestano a essere salvate. Separando lo stato salvabile dal comportamento ottengo due vantaggi: la fotografia è fatta solo di dati semplici, e al caricamento le abilità vengono ricostruite a partire dalla classe del personaggio, risultando sempre coerenti con la versione corrente del gioco. La conversione nei due sensi sta in `PlayerCharacter`: il metodo `toSnapshot()` produce la fotografia, mentre `fromSnapshot(...)` ricostruisce il personaggio ricreandolo dalla classe, riequipaggiandolo, ripopolando lo zaino, riapplicando l'esperienza (e quindi il livello) e ripristinando i punti vita.

Perché tutto questo funzioni, la gerarchia `Item` estende `Serializable`: essendo sealed e quindi chiusa, ogni oggetto del gioco è salvabile per costruzione, senza doverlo ricordare in ciascun sottotipo.

## Come è garantita la persistenza

L'accesso ai dati passa da un'astrazione generica, l'interfaccia `Repository<T>`, che espone le quattro operazioni fondamentali: salvare un'entità con un identificativo, caricarla, elencare gli identificativi presenti ed eliminarne una. La logica di gioco e l'interfaccia grafica dipendono soltanto da questa interfaccia e non sanno nulla del modo concreto in cui i dati vengono scritti.

Di questa interfaccia esistono **due implementazioni**, che ho scritto proprio per verificare sul campo che l'astrazione regga.

La prima, `FileRepository<T extends Serializable>`, usa la **serializzazione binaria di Java**: ogni entità viene scritta come file `<id>.dat`. Il vincolo generico garantisce già in compilazione che nel repository possano finire solo entità serializzabili. È la soluzione più immediata, ma ha un difetto: il file è illeggibile e dipende dalla forma esatta delle classi Java, tanto che modificare un campo del record rende inutilizzabili i salvataggi precedenti.

La seconda, `JsonRepository<T>`, usa la libreria **Gson** e salva ogni entità come file `<id>.json` indentato e leggibile. Qui si è presentato un problema interessante: l'inventario è dichiarato come lista di `Item`, un'interfaccia sealed, e dal solo JSON non si potrebbe sapere quale dei tre tipi ricostruire in lettura. L'ho risolto con `ItemJsonAdapter`, che in scrittura aggiunge un campo `type` come discriminante e in lettura lo usa per scegliere il tipo giusto. Il campo compare solo dentro l'inventario e non sull'arma o sull'armatura equipaggiate, perché quelle sono dichiarate con il loro tipo concreto e non c'è ambiguità da sciogliere.

L'applicazione usa `JsonRepository`; `FileRepository` resta disponibile come implementazione alternativa ed è coperta dai propri test. Passare dall'una all'altra significa cambiare una sola riga, quella in cui il repository viene costruito in `GameApplication`: nessun'altra parte del programma si accorge del cambio di formato. Gli errori di input/output, in entrambi i casi, vengono incapsulati in una `PersistenceException`.

## Il flusso nell'applicazione

Durante il combattimento il pulsante di salvataggio fa sì che l'applicazione chiami `repository.save(id, player.toSnapshot())`, usando come identificativo il nome del personaggio ripulito dai caratteri non validi per un nome di file. Nella schermata iniziale, invece, l'elenco dei salvataggi viene popolato con `repository.listIds()`; alla scelta di uno di essi, `repository.load(id)` restituisce la fotografia da cui viene ricostruito il sopravvissuto, pronto per un nuovo duello.

In questo modo la persistenza non è una funzione isolata ma dà valore alla progressione: un personaggio salvato dopo qualche vittoria si ricarica con il suo livello, il suo equipaggiamento e il bottino accumulato, e si può continuare a farlo crescere in sessioni diverse.
