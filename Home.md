# Wasteland — Gioco di Ruolo a turni

Questo è il progetto che ho sviluppato per il corso di **Metodologie di Programmazione — Modellazione e Gestione della Conoscenza** (UNICAM, A.A. 2025/26).

Wasteland è un gioco di ruolo scritto in Java e ambientato in un mondo post-apocalittico. Il giocatore crea un sopravvissuto scegliendo nome e classe, lo equipaggia e affronta i nemici della Zona in duelli a turni uno contro uno. Vincendo si guadagna esperienza, si sale di livello e si può proseguire contro nemici nuovi; il proprio personaggio può essere salvato su file e ripreso in una sessione successiva.

Tutte le classi appartengono al package `it.unicam.cs.mpgc.rpg119474`, come richiesto dalla consegna.

## Pagine della Wiki

- [[Funzionalità implementate]]
- [[Architettura e responsabilità]]
- [[Classi e interfacce]]
- [[Persistenza]]
- [[Estendibilità]]
- [[Uso di strumenti di AI]]

## Come compilare ed eseguire

Il progetto usa Gradle e richiede il JDK 21. Bastano due comandi dalla cartella del progetto:

```
./gradlew build
./gradlew run
```

Su Windows si usano `.\gradlew build` e `.\gradlew run`. Il primo comando compila ed esegue i test automatici, il secondo avvia l'applicazione con l'interfaccia grafica JavaFX. Alla prima esecuzione Gradle scarica le dipendenze, quindi serve una connessione a Internet.
