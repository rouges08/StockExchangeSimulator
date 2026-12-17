# StockExchangeSimulator

Simulatore Console di una piccola borsa valori, scritto in C# con .NET 10, per il progetto "Sviluppo software con C#, programmazione concorrente e AI".

## Obiettivo

Più trader simulati inviano in modo concorrente ordini di acquisto e vendita. Un motore di abbinamento (matching engine) li confronta con il registro degli ordini (order book) di ogni titolo ed esegue gli scambi al prezzo migliore. Alla fine il programma mostra le statistiche degli scambi, i portafogli dei trader e i tempi di elaborazione.

Il progetto serve ad applicare concretamente:

- programmazione concorrente con `Task` e risorse condivise;
- programmazione asincrona con `async`/`await` e `Task.WhenAll`;
- produttori e consumatori con buffer limitati (`Channel<T>`);
- sincronizzazione (`lock`, `Interlocked`, `SemaphoreSlim`) e prevenzione dei deadlock;
- programmazione parallela (`Parallel.ForEach`) con confronto dei tempi.

## Stato

Repository appena creato: c'è solo la struttura. Requisiti e architettura verranno definiti nelle prossime fasi (vedi `prompts/01-project-definition.md`).

## Compilazione ed esecuzione

Serve l'SDK di .NET 10.

```
dotnet build
dotnet run --project src/StockExchangeSimulator
```

## Struttura

| Percorso | Contenuto |
|---|---|
| `src/StockExchangeSimulator/` | codice sorgente |
| `docs/` | requisiti, architettura, esperimenti, uso dell'AI |
| `prompts/` | prompt dati all'agente AI, numerati |
| `CLAUDE.md` | istruzioni di progetto per Claude Code |
