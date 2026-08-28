

Il progetto è stato sviluppato applicando i principi SOLID per garantire un codice robusto, manutenibile e facilmente estendibile. Di seguito sono riportati esempi concreti di come ogni principio è stato applicato nel progetto.

---

## S - Single Responsibility Principle (Principio di Responsabilità Singola)

**Definizione:** Una classe deve avere una sola responsabilità, ovvero un solo motivo per cambiare.

### Esempio 1: Separazione tra CombatSystem e CombatSession

Il sistema di combattimento è stato diviso in due classi con responsabilità distinte:

- **CombatSystem** (stateless): si occupa esclusivamente dei calcoli matematici (danno inflitto, probabilità di colpo critico, calcolo della fuga). Non mantiene alcuno stato.
- **CombatSession** (stateful): gestisce lo stato del combattimento (turno corrente, mostro attivo, strega attiva, log delle azioni).

```java
// CombatSystem: solo calcoli, nessuna memoria di stato
public class CombatSystem {
    public CombatResult calculateAttack(Entity attacker, Entity defender) {
        int damage = attacker.getPower() - defender.getDefense();
        return new CombatResult(damage, false);
    }
}

// CombatSession: solo gestione dello stato del combattimento
public class CombatSession {
    private Monster currentMonster;
    private Witch witch;
    private List<CombatEntry> log;
    
    public void performTurn(CombatAction action) {
        // delega i calcoli a CombatSystem
    }
}