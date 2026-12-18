# ipa_servizi_uo — note

## Fonte

- AGID — IndicePA, file `servizi-delle-unita-organizzative.xlsx`: servizi erogati dalle Unità Organizzative.

- Snapshot di riferimento: run del 2026-12-02 (registry); dati pubblicati su GCS.

## Struttura

- Clean: 6234 righe, 10 colonne (`codice_ipa`, `denominazione_ente`, `codice_fiscale_ente`, `nome_categoria`, `codice_uni_uo`, `descrizione_uo`, `id_servizio`, `categoria_servizio`, `descrizione_servizio`, `data_aggiornamento`).
- Mart: `ipa_servizi_uo` (6234 righe, 10 colonne), `ipa_servizi_uo_riepilogo` (1346 righe, 6 colonne).

## Grano e chiave

- Clean: chiave `[codice_uni_uo, id_servizio]` unica nello snapshot; `not_null`: `[codice_ipa, codice_uni_uo, id_servizio]`.
  - `ipa_servizi_uo`: chiave `[codice_uni_uo, id_servizio]`, `not_null`: `[codice_ipa, codice_uni_uo, id_servizio]`.
  - `ipa_servizi_uo_riepilogo`: chiave `[codice_ipa]`, `not_null`: `[codice_ipa, n_servizi]`.

## Qualità

- Null nel clean: `categoria_servizio` 322, `descrizione_servizio` 1.
- Null in `ipa_servizi_uo`: `categoria_servizio` 322, `descrizione_servizio` 1.

## Cautele

- Una riga per coppia UO-servizio (`[codice_uni_uo, id_servizio]` è la chiave); lo stesso `id_servizio` può comparire su UO diverse.
- `categoria_servizio` e `descrizione_servizio` possono essere NULL nella fonte.
- `ipa_servizi_uo_riepilogo` aggrega per ente contando servizi, UO con servizi, servizi unici e categorie.
