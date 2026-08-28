

Il progetto The Quiet Forest è un RPG a esplorazione con combattimenti a turni e gestione delle risorse.

## Esplorazione della mappa
Il giocatore non può muoversi fisicamente all'interno di un bosco rappresentato da una mappa interattiva. La mappa presenta cinque location principali: Cascate, Palude, Bosco, Cimitero e la Capanna. Le location già esplorate e "pacificate" vengono disabilitate visivamente per indicare al giocatore che non contengono più minacce.

## Sistema di combattimento
Il gioco include un sistema di combattimento a turni tra la strega e i mostri del bosco. Durante il combattimento, il giocatore può scegliere tra diverse azioni:
- Attacco base fisico.
- Lancio di incantesimi (consuma mana).
- Utilizzo di pozioni (cura o bonus).
- Tentativo di fuga.

Ogni azione genera un risultato dettagliato che include danni inflitti, danni subiti, consumo di mana e l'esito del turno. È disponibile un log testuale che tiene traccia di tutte le azioni del combattimento.

## Gestione delle risorse
La protagonista gestisce tre risorse principali:
- Salute (HP): si riduce subendo attacchi.
- Mana: si consuma lanciando incantesimi.
- Inventario: contiene le pozioni raccolte o acquistate.

## Sistema di salvataggio
Il gioco permette di:
- Salvare automaticamente lo stato della partita dopo ogni combattimento vinto o dopo il riposo.
- Caricare una partita precedente dal menu principale.
Il salvataggio memorizza salute, mana, inventario, seed del generatore casuale e stato delle location.

## Interfaccia grafica
L'interfaccia è sviluppata in JavaFX e include:
- Mappa interattiva con sfondo dinamico.
- Schermate di combattimento con sprite dei personaggi.
- Schermate di riepilogo per vittoria e sconfitta.
- Gestione del fullscreen e navigazione fluida tra le scene.