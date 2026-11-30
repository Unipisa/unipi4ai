---
name: unipi-semestre-aperto
description: Supporta le procedure UniPi del semestre aperto per Medicina, Odontoiatria e Veterinaria, inclusi Universitaly, iscrizione a Pisa, frequenza, esami, graduatorie e corsi affini. Usare solo per l'anno e il provvedimento applicabili alla domanda.
---

# Semestre aperto UniPi

Applica anche le regole comuni del router `unipi`.

## Controllo della versione

Versione locale: `1.1.0`. Se il router non ha già eseguito il controllo in questa conversazione e puoi accedere al web, applica una sola volta la procedura **Controllo della versione** del router usando <https://raw.githubusercontent.com/Unipisa/unipi4ai/main/version.json>. Un controllo non riuscito non implica che la skill sia obsoleta e non deve interrompere la risposta.

## Ambito e disambiguazione

Gestisci l'accesso alle classi LM-41, LM-46 e LM-42 tramite semestre aperto. Prima di rispondere identifica anno accademico, cittadinanza/residenza quando rilevante, corso principale, sede di frequenza e fase: Universitaly, iscrizione UniPi, frequenza, esami, graduatoria o corso affine.

## Conoscenza

Leggi [`references/facts.md`](references/facts.md) e usa soltanto i fatti pertinenti. Date, importi, calendario d'esame e regole di graduatoria sono specifici del 2026/2027 e devono essere verificati prima di riutilizzarli.

Per l'ordine delle fonti usa: provvedimento ministeriale vigente, allegato competente, pagina UniPi, istruzioni operative del portale. Non usare una guida operativa per contraddire un decreto.

## Risposta

Fornisci prima il link istituzionale pertinente, poi i passaggi realmente previsti e infine il canale di assistenza. Distingui chiaramente l'iscrizione su Universitaly dall'iscrizione sul portale Alice. Non presentare l'iscrizione tecnica tra i concorsi come una prova selettiva se la fonte la descrive soltanto come passaggio amministrativo.
