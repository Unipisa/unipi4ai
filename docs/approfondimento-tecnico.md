# Approfondimento tecnico

## Architettura

UniPi4AI separa la selezione dell'ambito dalle istruzioni specialistiche:

- `skills/unipi/SKILL.md` è il router principale e contiene le regole comuni;
- `skills/unipi/references/routing.md` descrive i domini riconosciuti;
- `skills/unipi/skills/<dominio>/SKILL.md` contiene le istruzioni specifiche;
- `skills/unipi/skills/<dominio>/references/facts.md` contiene i fatti utilizzabili durante le risposte.

Il router determina dominio, lingua e riferimenti temporali rilevanti. Quando la piattaforma non supporta il routing dinamico, la configurazione dell'agente può caricare direttamente una singola skill specialistica insieme alle regole comuni.

## Struttura del repository

```text
unipi4ai/
├── plugin.json
├── gemini-extension.json
├── GEMINI.md
├── .agents/plugins/marketplace.json
├── .claude-plugin/
│   ├── marketplace.json
│   └── plugin.json
├── assets/
├── downloads/
├── docs/
└── skills/
    └── unipi/
        ├── SKILL.md
        ├── references/
        └── skills/
```

`plugin.json` è il manifest portabile con i metadati OpenAI. Gli altri manifest sono adattatori di installazione: non duplicano i contenuti informativi delle skill.

## Portabilità

- **OpenAI:** usa il manifest portabile `plugin.json` e scopre le skill sotto `skills/`.
- **Claude Code:** usa il manifest e il marketplace sotto `.claude-plugin/`.
- **Claude.ai:** può ricevere il router UniPi come skill ZIP.
- **Gemini CLI:** usa `gemini-extension.json` e carica `GEMINI.md` come contesto dell'estensione.
- **Sistemi aperti:** possono usare direttamente le cartelle contenenti `SKILL.md`, secondo il meccanismo previsto dall'agente.

## Pacchetti scaricabili

Il pacchetto `unipi-router` contiene il router e tutte le skill specialistiche. I cinque pacchetti di dominio contengono soltanto la skill e i fatti runtime del dominio corrispondente.

Le skill specialistiche riutilizzano le regole comuni del router. In un agente senza routing, tali regole devono essere caricate come istruzioni di base e la skill di dominio deve essere selezionata esplicitamente nella configurazione.

Il pacchetto OpenAI contiene soltanto i componenti necessari al plugin: manifest, skill, asset e licenza. Non contiene la documentazione del repository, gli adattatori per altri host né gli archivi presenti in `downloads/`.

## Fonti e affidabilità

La distribuzione runtime:

- privilegia fonti pubbliche ufficiali dell'Università di Pisa;
- associa i fatti alle risorse istituzionali pertinenti;
- conserva l'ambito temporale di bandi, scadenze e procedure;
- non include archivi di lavorazione, fonti locali o materiali di migrazione;
- non sostituisce gli uffici competenti nelle decisioni su casi individuali.

I file `references/facts.md` sono proiezioni runtime: contengono soltanto i fatti pubblicabili e i riferimenti ufficiali necessari alla risposta.

## Versione

La versione corrente del plugin e dei pacchetti è `1.1.0`. Il file pubblico [`version.json`](../version.json) è il descrittore canonico usato dal router e dalle skill installate per rilevare una versione SemVer più recente. Il controllo avviene al massimo una volta per conversazione, non interrompe la risposta e resta silenzioso se l'accesso web o il descrittore non sono disponibili.

Quando cambiano manifest, skill o fatti distribuiti, occorre incrementare la versione, aggiornare `version.json` e rigenerare gli archivi e `SHA256SUMS.txt`.
