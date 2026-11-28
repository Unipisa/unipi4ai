# Schema dei fatti indicizzati

Ogni skill specialistica usa il proprio `references/facts.md` come indice fattuale locale.

Ogni fatto deve contenere:

- **ID**: stabile e univoco nel dominio, nel formato `<DOMINIO>-F-<NNN>`;
- **Fatto**: un solo enunciato autosufficiente;
- **Validità**: anno accademico, bando, data o `generale`;
- **Stato**: `Verificato`, `Da riverificare`, `Sostituito` o `Ritirato`;
- **Fonte documentale**: titolo della fonte ufficiale pubblica e, quando disponibile, pagina, articolo o sezione; non contiene mai nomi di file locali;
- **Riferimento pubblico**: URL ufficiale del documento o della risorsa corrispondente.

Una risposta può usare un fatto `Verificato`. Se è sensibile al tempo, deve prima controllare che l'anno o la data richiesti coincidano con la sua validità e verificare l'eventuale pubblicazione di una fonte ufficiale più recente.

Quando usa un fatto, la risposta cita la fonte ufficiale indicata in `Fonte documentale` e collega il `Riferimento pubblico`. Non mostra mai fonti o percorsi locali. Un fatto privo di riferimento ufficiale univoco non è utilizzabile nella proiezione runtime.

Non riutilizzare gli ID. Se un fatto cambia, conserva il precedente con stato `Sostituito` e indica l'ID del nuovo fatto.
