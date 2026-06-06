# Impiccato Multiplayer 🎮

Un gioco dell'impiccato in tempo reale sviluppato in **Java** che utilizza un'architettura Client-Server basata su connessioni **Socket TCP**. 

Il progetto è stato realizzato come lavoro di gruppo scolastico (Capolavoro del 4° anno), collaborando in team attraverso **Git** e **GitHub**.

## 🚀 Funzionalità
* **Multiplayer in tempo reale:** Supporta due giocatori connessi contemporaneamente che si sfidano sulla stessa parola.
* **Architettura Client-Server:** Divisione netta tra la logica di gioco (Server) e la visualizzazione dell'utente (Client).
* **Interfaccia Grafica (GUI):** Schermate dinamiche realizzate con la libreria Java Swing.
* **Input immediato:** Lettura dei tentativi direttamente da tastiera tramite `KeyListener`.

## 📂 Struttura del Progetto
Il codice è organizzato nel package `impiccats` ed è diviso nei seguenti file:
* `LogicaServer.java`: Gestisce l'avvio del server, la rete e le regole del gioco.
* `Partita.java`: Memorizza lo stato della partita, i punteggi e i caratteri indovinati.
* `GestoreClient.java`: Gestisce i Thread per l'ascolto asincrono dei giocatori.
* `ServerGUI.java`: Finestra del server per l'inserimento della parola segreta e il controllo della partita.
* `Client.java`: Gestisce la connessione di rete lato utente.
* `ClientGUI.java`: Schermata di gioco e rendering grafico dell'omino.

## 🛠️ Tecnologie Utilizzate
* **Linguaggio:** Java SE
* **Networking:** Socket TCP (I/O Streams)
* **Concorrenza:** Multithreading (Thread dedicati per client)
* **Grafica:** Java Swing & AWT
* **Controllo Versione:** Git / GitHub
