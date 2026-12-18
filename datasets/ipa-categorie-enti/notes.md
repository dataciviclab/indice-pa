# ipa_categorie_enti — note

## Fonte

- AGID — IndicePA, file `categorie-enti.xlsx` (tabella di lookup delle categorie di ente).

- Snapshot di riferimento: run del 2026-12-02 (registry); dati pubblicati su GCS.

## Struttura

- Clean: 53 righe, 8 colonne (`codice_categoria`, `nome_categoria`, `tipologia_categoria`, `sfe`, `utd`, `nso`, `aoo`, `uo`).
- Mart: `ipa_categorie_enti` (53 righe, 8 colonne).

## Grano e chiave

- Clean: chiave `[codice_categoria]` unica nello snapshot; `not_null`: `[codice_categoria, nome_categoria]`.
  - `ipa_categorie_enti`: chiave `[codice_categoria]`, `not_null`: `[codice_categoria, nome_categoria, tipologia_categoria]`.

## Qualità

- Null nel clean: nessuno.
- Nessun valore null nei mart.

## Cautele

- Tabella di lookup piccola (53 categorie): usarla per join su `codice_categoria` con `ipa_enti`.
- I flag `sfe`, `utd`, `nso`, `aoo`, `uo` indicano le funzioni ammesse per la categoria nella fonte IPA.
- I valori sono letti come stringhe e normalizzati (`normalize_string`); nessun filtro oltre a `codice_categoria IS NOT NULL`.
