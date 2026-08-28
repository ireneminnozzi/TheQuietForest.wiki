# Principi SOLID 

Il progetto è stato sviluppato applicando i principi SOLID per garantire un codice robusto e manutenibile.

## Single Responsibility Principle (SRP)
Ogni classe ha una singola responsabilità. Ad esempio, il sistema di combattimento è diviso in CombatSystem (che si occupa solo dei calcoli matematici dei danni, stateless) e CombatSession (che gestisce lo stato e i turni del combattimento, stateful). Anche la persistenza è separata: SaveData contiene i dati, GamePersistence gestisce il file I/O.

## Open/Closed Principle (OCP)
Il sistema è aperto alle estensioni ma chiuso alle modifiche. L'uso di Factory (come PotionFactory) permette di cambiare le logiche di generazione delle ricompense senza toccare il GameEngine. L'uso di Enum per gli incantesimi e le pozioni permette di aggiungere nuovi tipi modificando solo la definizione dell'Enum.

## Liskov Substitution Principle (LSP)
La gerarchia delle entità rispetta la sostituibilità. La classe base Entity definisce il contratto per salute e nome, e le sottoclassi Witch e Monster possono essere scambiate in contesti polimorfici senza rompere la logica del gioco.

## Interface Segregation Principle (ISP)
Le interfacce sono piccole e specifiche. L'interfaccia Spell è implementata dall'Enum SpellType, garantendo che solo i metodi necessari per gli incantesimi siano esposti.

## Dependency Inversion Principle (DIP)
I moduli di alto livello non dipendono da quelli di basso livello. Il GameEngine non dipende direttamente da java.util.Random, ma da una nostra astrazione GameRandom, permettendo di controllare il seed per test deterministici e persistenza.