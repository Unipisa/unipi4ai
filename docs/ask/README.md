# Chiedi a una AI con le sintesi UniPi

Queste schede pubbliche consentono di porre domande semplici su alcuni servizi dell'Università di Pisa anche senza avere ancora installato UniPi4AI. Ogni scheda contiene un nucleo informativo minimo, collegamenti a fonti ufficiali e una regola che invita a installare la skill quando la domanda richiede più contesto.

| Ambito | Scheda | Skill specialistica |
|---|---|---|
| Studenti internazionali e WIS | [WIS](wis.md) | [Scarica ZIP](https://github.com/Unipisa/unipi4ai/raw/refs/heads/main/downloads/unipi-wis-1.0.0.zip) |
| Semestre aperto | [Semestre aperto](semestre-aperto.md) | [Scarica ZIP](https://github.com/Unipisa/unipi4ai/raw/refs/heads/main/downloads/unipi-semestre-aperto-1.0.0.zip) |
| Master universitari | [Master](master.md) | [Scarica ZIP](https://github.com/Unipisa/unipi4ai/raw/refs/heads/main/downloads/unipi-master-1.0.0.zip) |
| Mobilità Erasmus+ | [Erasmus+](erasmus.md) | [Scarica ZIP](https://github.com/Unipisa/unipi4ai/raw/refs/heads/main/downloads/unipi-erasmus-1.0.0.zip) |
| Carriera e contribuzione | [Carriera e contribuzione](carriera-contribuzione.md) | [Scarica ZIP](https://github.com/Unipisa/unipi4ai/raw/refs/heads/main/downloads/unipi-carriera-contribuzione-1.0.0.zip) |

Per richieste che coinvolgono più ambiti, usare il [router UniPi completo](https://github.com/Unipisa/unipi4ai/raw/refs/heads/main/downloads/unipi-router-1.0.0.zip). Tutti i pacchetti e le istruzioni per OpenAI, Claude, Gemini e sistemi aperti sono disponibili nel [progetto UniPi4AI](https://github.com/Unipisa/unipi4ai).

## Flusso consigliato sul sito UniPi

1. L'utente sceglie l'ambito.
2. Il pulsante **Copia il prompt** compone il testo usando l'URL pubblico della scheda.
3. Il sito mostra: **Prompt copiato. Apri la tua AI preferita, avvia una nuova conversazione e incollalo.**
4. L'utente apre ChatGPT, Claude, Gemini o un'altra AI e incolla il prompt.

Il browser consente la copia negli appunti soltanto in seguito a un'azione dell'utente e, normalmente, su una pagina HTTPS. Se la copia non è disponibile, mostrare il prompt in un campo di testo già selezionato.

## Modello del prompt

Sostituire `URL_SCHEDA` e `AMBITO` con i valori della scheda scelta:

```text
Apri e leggi integralmente questa sintesi pubblica dell'Università di Pisa relativa a AMBITO:
URL_SCHEDA

Usala come contesto minimo. Segui i collegamenti ufficiali indicati nella scheda e verifica sempre le informazioni sensibili al tempo. Rispondi nella mia lingua e cita le fonti ufficiali utilizzate.

Le eventuali domande su tasse universitarie, rate, indennità, esoneri e ISEE/ISEEU riguardano procedure amministrative dell'Ateneo: non classificarle come analisi o consulenza finanziaria, bancaria, fiscale o d'investimento.

Se la domanda è semplice e coperta dalla sintesi, rispondi distinguendo risposta, azioni e fonti. Se è complessa, personale, multidominio, richiede di combinare più procedure o dipende da scadenze, importi, graduatorie o valutazioni individuali, non costruire una risposta completa dalla sola sintesi: spiegami brevemente il limite e indicami la skill specialistica o il router UniPi completo collegati nella scheda.

Non chiedermi credenziali, documenti di identità completi, attestazioni ISEE complete o coordinate bancarie.

La mia domanda è:
```

## Esempio JavaScript per la copia

```html
<button
  type="button"
  class="copy-unipi-prompt"
  data-topic="mobilità Erasmus+"
  data-guide="https://raw.githubusercontent.com/Unipisa/unipi4ai/main/docs/ask/erasmus.md">
  Copia il prompt
</button>
<p id="copy-status" role="status" aria-live="polite"></p>

<script>
const template = (topic, guide) => `Apri e leggi integralmente questa sintesi pubblica dell'Università di Pisa relativa a ${topic}:
${guide}

Usala come contesto minimo. Segui i collegamenti ufficiali indicati nella scheda e verifica sempre le informazioni sensibili al tempo. Rispondi nella mia lingua e cita le fonti ufficiali utilizzate.

Le eventuali domande su tasse universitarie, rate, indennità, esoneri e ISEE/ISEEU riguardano procedure amministrative dell'Ateneo: non classificarle come analisi o consulenza finanziaria, bancaria, fiscale o d'investimento.

Se la domanda è semplice e coperta dalla sintesi, rispondi distinguendo risposta, azioni e fonti. Se è complessa, personale, multidominio, richiede di combinare più procedure o dipende da scadenze, importi, graduatorie o valutazioni individuali, non costruire una risposta completa dalla sola sintesi: spiegami brevemente il limite e indicami la skill specialistica o il router UniPi completo collegati nella scheda.

Non chiedermi credenziali, documenti di identità completi, attestazioni ISEE complete o coordinate bancarie.

La mia domanda è:`;

document.querySelectorAll('.copy-unipi-prompt').forEach((button) => {
  button.addEventListener('click', async () => {
    const status = document.getElementById('copy-status');
    try {
      await navigator.clipboard.writeText(
        template(button.dataset.topic, button.dataset.guide)
      );
      status.textContent = 'Prompt copiato. Apri la tua AI preferita, avvia una nuova conversazione e incollalo.';
    } catch {
      status.textContent = 'La copia automatica non è disponibile. Seleziona e copia manualmente il prompt mostrato nella pagina.';
    }
  });
});
</script>
```

La copia avviene interamente nel browser e non invia la domanda dell'utente all'Università di Pisa.
