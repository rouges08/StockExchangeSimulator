# CLAUDE.md — Istruzioni di progetto per l'agente

Questo file contiene le regole persistenti del progetto. Leggilo per intero all'inizio di ogni sessione e non contraddirlo. Se una richiesta dello studente è in conflitto con queste regole, segnalalo prima di procedere.

## Progetto

**StockExchangeSimulator** è un'applicazione Console in C# che simula una piccola borsa valori. Più trader simulati inviano in modo concorrente ordini di acquisto e vendita; un motore di abbinamento (matching engine) li confronta con il registro degli ordini (order book) di ogni titolo ed esegue gli scambi al prezzo migliore. Alla fine il programma mostra statistiche sugli scambi, sui portafogli dei trader e sui tempi di elaborazione.

Il progetto nasce dalla consegna "Progetto di sviluppo software con C#, programmazione concorrente e AI" (repository del docente `ITT-Blaise-Pascal-2627-4E/Concurrent_Parallel_Programming`). È un'evoluzione della proposta n. 4 "Financial Data Analyzer" (oppure un progetto autonomo): **va concordato con il docente**.

La documentazione di riferimento è in `docs/REQUIREMENTS.md` e `docs/ARCHITECTURE.md`. Quando cambi qualcosa che le riguarda, aggiornale nello stesso passo.

## Vincoli del docente (non negoziabili)

| Elemento | Requisito |
|---|---|
| Linguaggio | C# |
| Framework | .NET 10 (`net10.0`) |
| Tipologia | Applicazione Console, avviabile da terminale |
| Interfaccia | Menu e output testuale (niente GUI, web o mobile) |
| Versionamento | Git + GitHub, compresi i prompt |
| Database / servizi esterni | Facoltativi: in questo progetto **non** si usano |

L'applicazione deve avere: un menu iniziale, la possibilità di avviare una simulazione, la configurazione di alcuni parametri, la possibilità di interrompere le operazioni in corso e una schermata finale con i risultati.

Bisogna coprire almeno tre aree tra: A concorrenza con Task e risorse condivise, B async/await con `Task.WhenAll` e gestione errori asincroni, C produttori-consumatori con buffer limitati, D sincronizzazione con `SemaphoreSlim`, mutua esclusione e prevenzione dei deadlock, E (facoltativa) programmazione parallela con confronto dei tempi.

Valutazione (100 punti): correttezza funzionale 10, concorrenza/asincronia/parallelismo 20, sincronizzazione e risorse 10, architettura e qualità del codice 10, uso consapevole dell'AI e versionamento dei prompt 10, **dimostrazione e discussione orale 40**. Lo studente deve saper spiegare ogni parte del codice.

## Struttura del repository

```
FinancialDataAnalyzer/                (cartella locale; il progetto si chiama StockExchangeSimulator)
├── src/StockExchangeSimulator/       codice (Program.cs, Models/, Services/, Workers/, Utilities/)
├── docs/                             REQUIREMENTS.md, ARCHITECTURE.md, AI_USAGE.md, EXPERIMENTS.md
├── prompts/                          un file .md numerato per ogni prompt significativo
├── CLAUDE.md                         questo file
├── README.md
├── .gitignore
└── StockExchangeSimulator.slnx
```

Non creare file fuori da questa cartella e non modificare file fuori dal repository.

## Regola fondamentale: sviluppo per fasi

Il progetto procede per fasi, nell'ordine: **Analisi → Architettura → MVP → Estensione → Ottimizzazione → Documentazione**. Non anticipare le fasi successive. In particolare:

1. Nelle fasi di Analisi e Architettura non si scrive logica applicativa in C#.
2. Ogni richiesta di implementazione riguarda una porzione piccola e ben delimitata (una funzione, una classe, un modulo), rispettando i principi SOLID.
3. Prima di modificare più di un file, presenta un piano e attendi conferma.
4. Al termine di ogni passo mostra il riepilogo dei file creati o modificati e il risultato della compilazione (`dotnet build`) e, quando previsti, dei test.

Fase attuale: **Analisi** (repository appena creato, solo struttura). Prossimo passo: eseguire il prompt `prompts/01-project-definition.md`.

## Versionamento dei prompt

Ogni prompt significativo dello studente va salvato in `prompts/` come file Markdown numerato in modo progressivo (`02-architecture.md`, `03-first-implementation.md`, …), con il testo del prompt e, in fondo, una breve nota su cosa ha prodotto e quali decisioni ha preso lo studente. Se lo studente ti dà un prompt significativo e non l'ha ancora salvato, proponi di salvarlo prima di eseguirlo. Tieni aggiornato `docs/AI_USAGE.md` con il registro delle fasi.

## Git

Non fare commit né push senza autorizzazione esplicita dello studente. Quando ti viene chiesto un commit, usa messaggi brevi in italiano che dicano la fase e cosa cambia (es. `MVP: motore di abbinamento degli ordini`).

## Regole tecniche di concorrenza

Valgono da subito come linee guida; in fase di Architettura vanno confermate o adattate in `docs/ARCHITECTURE.md`. Ogni deroga va discussa e documentata.

1. **Async fino in fondo**: mai `.Result`, `.Wait()` o `GetAwaiter().GetResult()` su un `Task`; `Main` è `async Task Main`.
2. **Cancellazione**: ogni metodo asincrono o di lunga durata riceve un `CancellationToken` e lo propaga. L'interruzione da tastiera e i timeout passano da `CancellationTokenSource`.
3. **SemaphoreSlim**: `WaitAsync(token)` seguito da `try { … } finally { Release(); }`. Mai acquisire un semaforo tenendone già un altro.
4. **lock**: solo per sezioni critiche brevi e sincrone; mai un `await` dentro un `lock`. Se servono più lock insieme (es. due portafogli in uno scambio), si acquisiscono sempre nello stesso ordine globale per evitare deadlock. Per i contatori usare `Interlocked`.
5. **Channel**: canali `Bounded` con capacità configurabile e `FullMode = Wait` (backpressure). Chi produce chiama `Writer.Complete(ex)` in un `finally`.
6. **Stato condiviso**: preferire dati immutabili (`record`) e passaggio di messaggi tramite canale; le collezioni condivise sono `ConcurrentDictionary` o protette da un unico lock.
7. **Errori**: nessuna eccezione deve essere persa; le eccezioni dei task vengono raccolte (`Task.WhenAll`, `AggregateException`) e mostrate nella schermata finale. Un ordine non valido non deve fermare la simulazione.
8. **Benchmark onesti**: non inventare mai risultati. I tempi si misurano con `Stopwatch` eseguendo davvero il programma (build `Release`), con un giro di riscaldamento, e si riportano con parametri e caratteristiche della macchina in `docs/EXPERIMENTS.md`.

## Stile del codice

Codice pulito, nomi in inglese, commenti in italiano solo dove la logica non è ovvia (in particolare sui punti di sincronizzazione). `Nullable` e `ImplicitUsings` abilitati. Nessuna dipendenza NuGet esterna senza chiedere allo studente.

## Comandi

```
dotnet build
dotnet run --project src/StockExchangeSimulator
dotnet run --project src/StockExchangeSimulator -c Release   # per i benchmark
```
