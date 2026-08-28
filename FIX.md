# Organizzazione codice e aggiornamenti

Questa sezione documenta come il codice è stato organizzato e i problemi rilevati durante lo sviluppo per ottimizzare la struttura finale.

## Organizzazione del codice
Il codice è stato strutturato in package ben definiti:
- model: diviso in sottopackage per entità, combattimento, gioco, location, persistenza, pozioni e incantesimi.
- controller: contiene le classi che gestiscono la logica delle schermate JavaFX.
- util: contiene classi di supporto trasversale come SceneNavigator.

## Problemi rilevati e soluzioni (Refactoring)

### 1. Rimozione del Dead Code
Durante lo sviluppo, sono stati identificati metodi e variabili non utilizzati, come la lista knownSpells e i relativi metodi learnSpell() e knowsSpell() nella classe Witch. Poiché la strega conosceva tutti gli incantesimi fin dall'inizio e non c'era un sistema di apprendimento progressivo, queste strutture violavano il principio YAGNI (You Ain't Gonna Need It). Sono state rimosse per semplificare il codice.

### 2. Violazione del principio DRY nella navigazione
Inizialmente, ogni Controller (Menu, Map, Combat, ecc.) conteneva un metodo changeScene() duplicato per caricare i file FXML e gestire il fullscreen. Questo violava il principio DRY (Don't Repeat Yourself). 
Soluzione: è stata creata la classe SceneNavigator nel package util, che centralizza la logica di caricamento delle scene e il mantenimento del fullscreen, riducendo la duplicazione e semplificando i Controller.

### 3. Gestione dei "Magic Numbers"
Nel Model erano presenti numeri magici (es. 100 per la salute, 50 per il mana). 
Soluzione: questi valori sono stati estratti in costanti pubbliche (es. MAX_HEALTH, MAX_MANA) all'interno delle classi pertinenti, rendendo il codice più leggibile e facile da mantenere.

### 4. Gestione delle eccezioni nella UI
Inizialmente, alcuni blocchi catch intercettavano eccezioni generiche, nascondendo errori specifici. 
Soluzione: le eccezioni sono state specificate (es. IOException, IllegalArgumentException) per fornire messaggi di errore più precisi all'utente e facilitare il debugging.

## Conclusione
Queste ottimizzazioni hanno portato a un codice più pulito, manutenibile e strettamente aderente ai principi del Clean Code e del design orientato agli oggetti.