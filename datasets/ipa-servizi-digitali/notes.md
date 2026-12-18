# ipa_servizi_digitali — note

## Fonte

- AGID — IndicePA, file `servizi-digitali.xlsx`: servizi digitali erogati in rete dagli enti (art. 1 CAD), con URL e tipologia.

- Snapshot di riferimento: run del 2026-12-02 (registry); dati pubblicati su GCS.

## Struttura

- Clean: 10217 righe, 9 colonne (`codice_ipa`, `denominazione_ente`, `codice_fiscale_ente`, `nome_categoria`, `id_servizio`, `tipologia_servizio`, `descrizione_servizio`, `url_servizio`, `data_aggiornamento`).
- Mart: `ipa_servizi_digitali` (10217 righe, 9 colonne), `ipa_servizi_digitali_riepilogo` (3445 righe, 6 colonne).

## Grano e chiave

- Clean: chiave `[codice_ipa, id_servizio]` unica nello snapshot; `not_null`: `[codice_ipa, id_servizio]`.
  - `ipa_servizi_digitali`: chiave `[codice_ipa, id_servizio]`, `not_null`: `[codice_ipa, id_servizio]`.
  - `ipa_servizi_digitali_riepilogo`: chiave `[codice_ipa]`, `not_null`: `[codice_ipa, n_servizi_digitali]`.

## Qualità

- Null nel clean: `tipologia_servizio` 2586.
- Null in `ipa_servizi_digitali`: `tipologia_servizio` 2586.

## Cautele

- Una riga per servizio dell'ente (`[codice_ipa, id_servizio]` è la chiave): `id_servizio` è l'identificativo del servizio nella fonte.
- `tipologia_servizio` può essere NULL; `url_servizio` è la URL dichiarata nella fonte e non è validata come raggiungibile.
- `ipa_servizi_digitali_riepilogo` aggrega per ente: `pct_con_url` è la quota di servizi con URL valorizzata.
