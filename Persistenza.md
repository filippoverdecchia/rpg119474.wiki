# Persistenza

## Come sono organizzati i dati

L'entità che viene resa persistente è il sopravvissuto del giocatore. Ho scelto però di non serializzare direttamente l'oggetto `PlayerCharacter` "vivo", ma una sua fotografia di soli dati: il record `CharacterSnapshot`, che contiene il nome, la classe, l'esperienza totale (da cui si ricava il livello), i punti vita correnti e l'eventuale equipaggiamento (arma e armatura).

Il motivo di questa scelta è che le abilità del personaggio sono modellate come funzioni (lambda), che non si prestano a una serializzazione affidabile. Separando lo stato salvabile dal comportamento ottengo due vantaggi: la fotografia è fatta solo di dati semplici, quindi si serializza senza problemi, e al caricamento le abilità vengono ricostruite a partire dalla classe del personaggio, risultando sempre coerenti con la versione corrente del gioco. La conversione nei due sensi sta in `PlayerCharacter`: il metodo `toSnapshot()` produce la fotografia, mentre `fromSnapshot(...)` ricostruisce il personaggio ricreandolo dalla classe, riequipaggiandolo, riapplicando l'esperienza (e quindi il livello) e ripristinando i punti vita. Perché tutto questo funzioni, i value object presenti nella fotografia (`AttributeModifier`, `Weapon`, `Armor`) implementano `Serializable`, mentre `SurvivorClass`, essendo un enum, lo è già di suo.

## Come è garantita la persistenza

L'accesso ai dati passa da un'astrazione generica, l'interfaccia `Repository<T>`, che espone le quattro operazioni fondamentali: salvare un'entità con un identificativo, caricarla, elencare gli identificativi presenti ed eliminarne una. La logica di gioco e l'interfaccia grafica dipendono solo da questa interfaccia e non sanno nulla del modo concreto in cui i dati vengono scritti.

L'implementazione fornita è `FileRepository<T extends Serializable>`, che usa la serializzazione Java: ogni entità viene scritta come file `<id>.dat` dentro una cartella (l'applicazione usa la cartella `saves/`, esclusa dal versionamento). Il vincolo generico `T extends Serializable` garantisce già in compilazione che nel repository possano finire solo entità serializzabili, mentre gli errori di input/output vengono incapsulati in una `PersistenceException`, un'eccezione non controllata dedicata.

## Il flusso nell'applicazione

Durante il combattimento il pulsante di salvataggio fa sì che l'applicazione chiami `repository.save(id, player.toSnapshot())`, usando come identificativo il nome del personaggio ripulito dai caratteri non validi per un nome di file. Nella schermata iniziale, invece, l'elenco dei salvataggi viene popolato con `repository.listIds()`; alla scelta di uno di essi, `repository.load(id)` restituisce la fotografia da cui viene ricostruito il sopravvissuto, pronto per un nuovo duello.

In questo modo la persistenza non è una funzione isolata ma dà valore alla progressione: un personaggio salvato dopo qualche vittoria si ricarica con il suo livello, la sua esperienza e il suo equipaggiamento, e si può continuare a farlo crescere in sessioni diverse.
