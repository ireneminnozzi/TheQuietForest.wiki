
Il progetto è stato progettato per essere facilmente estendibile senza modificare la struttura esistente.

## Aggiunta di nuovi nemici
È possibile introdurre nuovi tipi di nemici estendendo la gerarchia sealed di Monster. Non è necessario modificare il GameEngine o l'UI, ma solo aggiungere la nuova classe e aggiornare l'Enum LocationType se si vuole associarla a una nuova mappa.

## Espansione della mappa
La struttura ForestMap permette:
- Aumento del numero di location.
- Aggiunta di nuovi tipi di zone (es. caverne, montagne).
- Introduzione di nuove meccaniche ambientali (es. zone che consumano mana a ogni turno).

## Estensione del sistema di combattimento
Il sistema è progettato per supportare:
- Nuovi tipi di attacchi e incantesimi con effetti diversi (es. veleno, stordimento).
- Nuove logiche di danno e difesa.
- Abilità speciali o combo.

## Sistema di crafting e oggetti
Si potrebbe estendere il sistema di inventario per permettere alla strega di raccogliere ingredienti durante l'esplorazione e combinarli nella Capanna per creare nuove pozioni o potenziamenti.

## Estensione grafica
Il sistema di navigazione (SceneNavigator) e l'uso di FXML permettono di:
- Aggiungere nuove schermate (es. inventario dettagliato, libro degli incantesimi).
- Modificare il layout esistente senza toccare il codice Java dei Controller.