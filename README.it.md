# UniPi4AI

**Italiano** | [English](README.md)

Skill e plugin multi-AI dell'Università di Pisa per orientarsi tra informazioni, procedure e servizi pubblici dell'Ateneo usando fonti istituzionali verificabili.

## Installazione

### OpenAI: ChatGPT e Codex

Per installare il plugin dal repository con Codex:

```text
codex plugin marketplace add Unipisa/unipi4ai
```

Aprire quindi `/plugins`, scegliere il marketplace **UniPi4AI** e installare **Università di Pisa**. Riavviare il client se il plugin non compare subito.

Chi gestisce un'organizzazione OpenAI può anche scaricare [il pacchetto completo](downloads/unipi4ai-openai-plugin-1.0.0.zip) e caricarlo dalla sezione **Plugins**. Il caricamento non equivale alla pubblicazione nella directory pubblica: sono comunque necessari verifica dell'editore e revisione OpenAI.

[Documentazione ufficiale OpenAI sui plugin](https://developers.openai.com/plugins/build/plugins)

### Claude

In Claude Code aggiungere il repository come marketplace e installare il plugin:

```text
/plugin marketplace add Unipisa/unipi4ai
/plugin install unipi4ai@unipi4ai
```

In Claude.ai scaricare [la skill completa UniPi](downloads/unipi-router-1.0.0.zip), aprire la gestione delle skill, scegliere **Add skill** e caricare lo ZIP. La disponibilità delle skill personalizzate dipende dal piano e dalle impostazioni dell'organizzazione.

[Documentazione e raccolta ufficiale Anthropic Agent Skills](https://github.com/anthropics/skills)

### Gemini

Con Gemini CLI installare direttamente il repository come estensione:

```text
gemini extensions install https://github.com/Unipisa/unipi4ai
```

Riavviare le sessioni Gemini CLI già aperte. L'estensione carica le istruzioni UniPi e usa il router per scegliere l'ambito pertinente.

[Documentazione ufficiale Gemini CLI Extensions](https://google-gemini.github.io/gemini-cli/docs/extensions/)

### Sistemi aperti e modelli locali

Se l'agente supporta il formato Agent Skills, installare [la skill completa UniPi](downloads/unipi-router-1.0.0.zip) nella directory delle skill prevista dal sistema.

Se il modello o l'agente non supporta il routing dinamico:

1. scaricare la skill specialistica dalla tabella seguente;
2. estrarre lo ZIP nella directory delle skill dell'agente;
3. caricare `SKILL.md` come istruzione della skill;
4. rendere disponibile `references/facts.md` come contesto;
5. applicare anche le regole comuni del router `unipi/SKILL.md` contenuto nel pacchetto completo.

In questa modalità il dominio viene scelto nella configurazione dell'agente, non durante la conversazione.

## Download

| Pacchetto | Uso consigliato | Download |
|---|---|---|
| Plugin completo OpenAI | ChatGPT, Codex e caricamento nel portale OpenAI | [ZIP](downloads/unipi4ai-openai-plugin-1.0.0.zip) |
| Router UniPi completo | Claude, sistemi Agent Skills e routing multidominio | [ZIP](downloads/unipi-router-1.0.0.zip) |
| WIS | Studenti internazionali, preiscrizione, visto e titoli esteri | [ZIP](downloads/unipi-wis-1.0.0.zip) |
| Semestre aperto | Medicina, Odontoiatria, Veterinaria e corsi affini | [ZIP](downloads/unipi-semestre-aperto-1.0.0.zip) |
| Master | Master universitari di I e II livello | [ZIP](downloads/unipi-master-1.0.0.zip) |
| Erasmus+ | Mobilità Erasmus+ UE | [ZIP](downloads/unipi-erasmus-1.0.0.zip) |
| Carriera e contribuzione | Carriera, laurea, trasferimenti, tasse e portale Alice | [ZIP](downloads/unipi-carriera-contribuzione-1.0.0.zip) |

Le impronte SHA-256 degli archivi sono disponibili in [downloads/SHA256SUMS.txt](downloads/SHA256SUMS.txt).

## Cosa copre

- studenti internazionali e procedure WIS;
- semestre aperto;
- Master universitari;
- mobilità Erasmus+;
- carriera studentesca e contribuzione;
- altri servizi UniPi, tramite il router generale e fonti pubbliche ufficiali.

Il plugin non sostituisce gli uffici dell'Ateneo nelle valutazioni individuali e non deve inventare procedure, scadenze, importi, requisiti o contatti.

## Chiedere senza installazione

Le [sintesi pubbliche per AI](docs/ask/README.md) permettono di copiare un prompt e porre domande semplici a ChatGPT, Claude, Gemini o un altro sistema. Quando la richiesta è complessa, personale o coinvolge più ambiti, la sintesi indirizza alla skill specialistica o al router UniPi completo.

## Approfondimento tecnico

Architettura, struttura dei pacchetti, routing, fonti e modalità di manutenzione sono descritti in [docs/approfondimento-tecnico.md](docs/approfondimento-tecnico.md).

## Supporto e licenza

Problemi e proposte possono essere segnalati tramite [GitHub Issues](https://github.com/Unipisa/unipi4ai/issues).

L'uso della skill è regolato dalle [Condizioni d'uso di UniPi4AI](docs/terms-of-use.md). L'[Informativa privacy di UniPi4AI](docs/privacy-policy.md) chiarisce che la skill non raccoglie dati personali e non invia conversazioni all'Università di Pisa; i dati inseriti in una piattaforma AI sono trattati secondo le condizioni e l'informativa del relativo fornitore.

Il codice e le skill sono distribuiti secondo la [licenza MIT](LICENSE). Il marchio dell'Università di Pisa incluso nel repository deve essere usato senza alterarne disegno, proporzioni o colori e nel rispetto delle linee guida di identità visiva dell'Ateneo.
