# Architettura

Il progetto segue una struttura basata sulla separazione tra logica di gioco, persistenza e interfaccia grafica, rispettando il pattern MVC.

## Architettura generale
Il sistema è organizzato in tre livelli principali:
- Model: contiene tutta la logica del gioco, indipendente dalla UI.
- View: definita tramite file FXML per la separazione visiva.
- Controller: classi Java che gestiscono l'interazione utente e collegano View e Model.

Questa separazione garantisce modularità e facilità di manutenzione.

## GameEngine e GameSession
### GameEngine
Gestisce lo stato corrente della partita:
- Mappa e location.
- Stato della strega.
- Logica di esplorazione e combattimento.
Agisce come una Facade per il Model.

### GameSession
Funge da singleton globale per mantenere la partita attiva tra le scene JavaFX. Permette di:
- Accedere al GameEngine da qualsiasi controller.
- Mantenere lo stato senza reinizializzazioni durante i cambi di schermata.

## Sistema di persistenza
La persistenza è gestita tramite GamePersistence e SaveData.
Funzionalità:
- Salvataggio della partita su file JSON utilizzando la libreria GSON.
- Caricamento di una partita esistente tramite GameFactory.
Ogni salvataggio utilizza un DTO (Data Transfer Object) per evitare di serializzare direttamente gli oggetti complessi del Model.

## Flusso dei dati
1. Il GameEngine contiene lo stato del gioco.
2. GameSession lo rende accessibile globalmente ai Controller.
3. I Controller invocano i metodi del GameEngine in base alle azioni dell'utente.
4. Il GameEngine restituisce eventi (GameEvent) che i Controller traducono in aggiornamenti della View.
5. SceneNavigator gestisce centralmente il caricamento delle scene FXML.

## Obiettivo architetturale
L'obiettivo è mantenere:
- Separazione tra logica e UI.
- Bassa dipendenza tra componenti.
- Facilità di estensione del sistema.