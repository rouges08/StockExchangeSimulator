# Prompt 01 - Definizione del progetto

Voglio sviluppare un'applicazione Console in C# con .NET 10.

Il progetto si chiama StockExchangeSimulator.

L'obiettivo è simulare una piccola borsa valori nella quale più trader inviano ordini di acquisto e vendita su alcuni titoli, e un motore di abbinamento li esegue al prezzo migliore.

Il sistema deve gestire:
- Generazione di ordini da parte di trader simulati concorrenti.
- Una coda di ingresso degli ordini con capacità limitata.
- Un registro degli ordini (order book) per ogni titolo.
- Il motore di abbinamento che esegue gli scambi.
- I portafogli dei trader (liquidità e titoli posseduti), aggiornati a ogni scambio.
- La possibilità di interrompere la simulazione.
- Statistiche finali (scambi eseguiti, prezzi, portafogli, tempi).

Prima di scrivere codice:
1. Analizza il problema.
2. Individua i requisiti funzionali.
3. Individua i requisiti non funzionali.
4. Proponi un'architettura.
5. Individua le problematiche di concorrenza (race condition sulle risorse condivise).
6. Evidenzia i possibili deadlock (per esempio nell'aggiornamento di due portafogli durante uno scambio).
7. Indica come coprire le aree A-E dei requisiti di programmazione.

Per ora non scrivere codice.
Voglio prima discutere la soluzione.

---

**Esito:** da eseguire.
