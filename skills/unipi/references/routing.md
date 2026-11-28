# Catalogo di routing UniPi

Questo catalogo associa i domini ai segnali di routing e alle skill specialistiche. Non limita il perimetro del plugin: una richiesta UniPi non censita resta gestibile dal router con le regole comuni.

## Stati

- `Attiva`: la skill specialistica esiste, è validata e può ricevere richieste.
- `In preparazione`: la skill è in lavorazione e non deve essere trattata come completa.
- `Non specializzato`: il dominio non dispone ancora di una skill specialistica attiva e viene gestito con le regole comuni.

## Rotte iniziali

| Dominio | Segnali di routing | Skill specialistica | Stato |
|---|---|---|---|
| WIS | WIS, Welcome International Students, supporto studenti internazionali | [`unipi-wis`](../skills/wis/SKILL.md) | Attiva |
| Semestre aperto | semestre aperto, Medicina, Odontoiatria, Veterinaria, Universitaly | [`unipi-semestre-aperto`](../skills/semestre-aperto/SKILL.md) | Attiva |
| Master | Master universitario, ammissione o immatricolazione a un Master | [`unipi-master`](../skills/master/SKILL.md) | Attiva |
| Erasmus | Erasmus+, mobilità, OLA, destinazioni, contributi di mobilità | [`unipi-erasmus`](../skills/erasmus/SKILL.md) | Attiva |
| Carriera e contribuzione | Alice, tasse, ISEE, immatricolazione, laurea, carriera, rinuncia | [`unipi-carriera-contribuzione`](../skills/carriera-contribuzione/SKILL.md) | Attiva |

## Aggiunta di una rotta

Per aggiungere un dominio:

1. assegnare un nome breve e non ambiguo;
2. indicare segnali di routing concreti senza pretendere un elenco esaustivo di parole chiave;
3. collegare la skill specialistica quando sono disponibili istruzioni di dominio reali;
4. impostare lo stato `Attiva` solo dopo validazione e prove rappresentative.

In caso di sovrapposizione, instradare in base all'obiettivo principale dell'utente e consultare una seconda skill soltanto per la parte di sua competenza.
