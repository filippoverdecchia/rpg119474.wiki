# Funzionalità implementate

L'applicazione fa giocare una **campagna**: un percorso di otto tappe che si spingono sempre più a fondo nella Zona, ciascuna con il suo luogo e il suo avversario, dal predone dei margini fino al Signore della Zona che attende nell'ultima. Non si tratta quindi di scontri slegati fra loro, ma di un cammino con un inizio e una fine, in cui quello che si guadagna in una tappa serve ad affrontare la successiva.

Si comincia **creando un sopravvissuto**: si sceglie un nome e una delle quattro classi disponibili (Bruto, Cecchino, Tecnico e Medico). Ogni classe parte con attributi base diversi, un proprio set di abilità e un'arma adatta al suo stile: il Bruto combatte in mischia, il Cecchino con le armi da fuoco, il Tecnico con le armi a energia e il Medico alterna attacco e cura. In alternativa si può riprendere una partita salvata e ricominciare dalla tappa a cui si era arrivati.

Il cuore del gioco è il **combattimento a turni** uno contro uno. L'ordine dei turni dipende dall'iniziativa, che deriva dall'Agilità: il combattente più agile agisce per primo. Nel proprio turno ciascuno dei due dispone di un certo numero di Punti Azione (anch'essi derivati dall'Agilità) e può compiere più azioni finché i punti bastano, dopodiché passa la mano. La regola vale allo stesso modo per il giocatore e per il nemico, e ogni abilità costa almeno un Punto Azione: nessuno dei due può quindi agire indefinitamente, ed è il costo delle azioni a scandire il ritmo dello scontro.

Il danno di un'abilità dipende dall'attributo di riferimento, dall'arma equipaggiata e da un tiro di dado, e viene poi ridotto dalla difesa del bersaglio in misura diversa a seconda del tipo: i colpi in mischia e quelli balistici subiscono la difesa piena, energia e radiazioni ne ignorano metà, il veleno la ignora del tutto. La Fortuna determina la probabilità di mettere a segno un colpo critico.

Questa distinzione rende le scelte tattiche significative, e il caso del Cecchino lo mostra bene. La sua Raffica spara tre colpi che l'armatura assorbe uno per uno, mentre il Colpo Mirato ne concentra uno solo: contro un avversario scoperto la raffica rende molto di più, contro uno corazzato conviene il colpo mirato. Non esiste quindi un pulsante sempre giusto da premere, e distinguere i bersagli è parte del gioco.

Il nemico non è passivo: le sue mosse sono decise da una strategia di intelligenza artificiale, che nel proprio turno continua a scegliere azioni finché ha Punti Azione da spendere.

Durante lo scontro il giocatore può anche **usare una scorta** presa dallo zaino, per esempio un medikit o un siero rigenerante: costa Punti Azione come qualsiasi altra azione, ripristina punti vita e l'oggetto viene consumato. È una scelta che toglie tempo all'attacco, e proprio per questo ha un peso.

Tutto quello che accade (inizio del combattimento, inizio di un turno, uso di un'abilità, uso di un oggetto, sconfitta di un combattente, fine dello scontro) viene comunicato dal motore sotto forma di **eventi**. L'interfaccia si limita ad ascoltarli e li mostra in un diario aggiornato in tempo reale.

Superando una tappa il sopravvissuto **guadagna esperienza** e, superate le soglie previste, sale di livello: gli attributi aumentano e con loro punti vita, danni e le altre statistiche. Recupera inoltre una parte dei punti vita, non tutti: in una campagna il riposo fra uno scontro e l'altro è breve, e arrivare all'ultima tappa in forze dipende da come si sono amministrate le risorse lungo la strada.

Il nemico sconfitto lascia un **bottino**, deciso da una tabella in cui ogni oggetto ha una probabilità di caduta e un requisito minimo di difficoltà: dagli avversari più deboli si recuperano medicine e protezioni leggere, mentre le armi migliori e le corazze pesanti si trovano solo addosso ai più temibili. Nessun oggetto è però riservato all'ultimo nemico, perché con quella vittoria la campagna si chiude e non ci sarebbe modo di usarlo. Il bottino finisce nello zaino, e a scontro concluso si può **equipaggiare** quello che si è trovato: l'oggetto sostituito rientra nell'inventario, così nulla va perduto.

Perdere una tappa non interrompe la campagna: il sopravvissuto si rimette in piedi e può **ritentare**, ma lascia sul campo tutte le scorte. L'equipaggiamento e l'esperienza restano, a essere colpito è il materiale di consumo, cioè proprio la risorsa che permette di reggere gli scontri più lunghi.

La partita viene **salvata** automaticamente al termine di ogni tappa, e può essere salvata a mano in qualsiasi momento: si conservano nome, classe, esperienza e livello, punti vita, equipaggiamento, contenuto dello zaino e il punto del percorso raggiunto. Chiudendo il gioco e riaprendolo si riprende esattamente da lì. Portata a termine l'ultima tappa, una schermata conclusiva riepiloga il sopravvissuto e ciò che ha riportato indietro dalla Zona.

L'**interfaccia grafica** è realizzata con JavaFX. La schermata iniziale serve a creare o riprendere una partita; quella di combattimento mostra il titolo della tappa in corso ("Tappa 3 di 8 – Il posto di blocco"), le barre dei punti vita dei due contendenti, i Punti Azione rimanenti, l'equipaggiamento indossato, il diario degli eventi e i comandi: le abilità, l'uso delle scorte, la fine del turno, la gestione dello zaino, il salvataggio e il proseguimento verso la tappa successiva.

Come previsto dalla specifica, non tutte le funzionalità immaginabili sono presenti: l'architettura è però pensata perché le estensioni future si possano aggiungere senza modificare il codice esistente, come descritto nella pagina [[Estendibilità]].
