# UniPi4AI

Sorgente del plugin informativo dell'Università di Pisa per ChatGPT e Codex.

Aiuta a orientarsi tra informazioni, procedure e servizi pubblici dell'Ateneo usando fonti istituzionali verificabili. Il plugin risponde nella lingua dell'utente, segnala i dati mancanti e rimanda all'ufficio competente quando una richiesta richiede una valutazione individuale.

## Ambiti coperti

- studenti internazionali e procedure WIS;
- semestre aperto;
- Master universitari;
- mobilità Erasmus+;
- carriera studentesca e contribuzione;
- altri servizi UniPi, tramite il router generale e le fonti pubbliche ufficiali.

## Struttura

```text
unipi4ai/
├── plugin.json
├── README.md
├── assets/
│   └── cherubino.png
└── skills/
    └── unipi/
        ├── SKILL.md
        ├── references/
        └── skills/
```

`plugin.json` descrive il plugin e la sua presentazione. `skills/unipi/SKILL.md` è il router principale; le skill specialistiche e i fatti utilizzabili durante le risposte sono contenuti nelle sue sottodirectory.

La cartella è autosufficiente: non dipende dai materiali di lavorazione, dagli archivi locali o dalla documentazione interna usata per mantenere il progetto.

## Fonti e affidabilità

Il plugin:

- privilegia fonti pubbliche ufficiali dell'Università di Pisa;
- collega le affermazioni fattuali alla fonte istituzionale pertinente;
- verifica l'ambito temporale di bandi, scadenze e procedure;
- non inventa requisiti, importi, contatti, eccezioni o collegamenti;
- non sostituisce gli uffici competenti nelle decisioni su casi individuali.

## Utilizzo come plugin

La radice del plugin è questa directory. Per creare un archivio da caricare su OpenAI, includere direttamente `plugin.json`, `README.md`, `assets/` e `skills/` nella radice dello ZIP.

La versione dichiarata nel manifest è `1.0.0`. Il repository del progetto è [Unipisa/unipi4ai](https://github.com/Unipisa/unipi4ai); problemi e proposte possono essere segnalati tramite [GitHub Issues](https://github.com/Unipisa/unipi4ai/issues).

Prima della presentazione nella directory pubblica di OpenAI devono essere completati e verificati nel manifest anche i collegamenti applicabili per privacy e condizioni d'uso.

## Marchio

Il marchio dell'Università di Pisa incluso in `assets/cherubino.png` deve essere utilizzato senza alterarne disegno, proporzioni o colori e nel rispetto delle linee guida di identità visiva dell'Ateneo.

## Stato

Il sorgente del plugin è pubblico. La pubblicazione nella directory OpenAI è ancora in preparazione. I contenuti informativi devono essere riesaminati periodicamente rispetto alle fonti ufficiali vigenti.
