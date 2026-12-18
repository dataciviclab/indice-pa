# ipa_domicili_digitali — note

## Fonte

- AGID — IndicePA, package `domicili-digitali` (file `domicili-digitali.xlsx`, aggiornamento giornaliero): domicili digitali PEC/SERC di enti e AOO (art. 1 comma 1 lett. n-ter CAD).

- Snapshot di riferimento: run del 2026-12-02 (registry); dati pubblicati su GCS.

## Struttura

- Clean: 40647 righe, 10 colonne (`domicilio_digitale`, `tipo_domicilio_digitale`, `data_pubblicazione`, `codice_ipa`, `denominazione_ente`, `codice_fiscale_ente`, `nome_categoria`, `codice_uni_aoo`, `descrizione_aoo`, `data_aggiornamento`).
- Mart: `ipa_domicili_digitali` (40647 righe, 10 colonne), `ipa_domicili_digitali_riepilogo` (21828 righe, 10 colonne).

## Grano e chiave

- Clean: chiave `[codice_ipa, codice_uni_aoo, domicilio_digitale]` unica nello snapshot; `not_null`: `[domicilio_digitale, codice_ipa]`.
  - `ipa_domicili_digitali`: chiave `[codice_ipa, codice_uni_aoo, domicilio_digitale]`, `not_null`: `[domicilio_digitale, codice_ipa]`.
  - `ipa_domicili_digitali_riepilogo`: chiave `[codice_ipa]`, `not_null`: `[codice_ipa, n_domicili]`.

## Qualità

- Null nel clean: `descrizione_aoo` 3, `data_aggiornamento` 1049.
- Null in `ipa_domicili_digitali`: `descrizione_aoo` 3, `data_aggiornamento` 1049.
- Null in `ipa_domicili_digitali_riepilogo`: `ultimo_aggiornamento` 664.

## Cautele

- `tipo_domicilio_digitale` è normalizzato in maiuscolo (valori PEC/SERC).
- `codice_uni_aoo` è `COALESCE(..., '')`: stringa vuota quando il domicilio è dell'ente e non di una AOO; non è NULL.
- Un ente può avere più domicili/indirizzi distinti: `codice_ipa` da solo non è chiave; la chiave è `[codice_ipa, codice_uni_aoo, domicilio_digitale]`.
- `descrizione_aoo` e `data_aggiornamento` possono essere NULL (assenza nella fonte); non usare `data_aggiornamento` come filtro di completezza.
- `ipa_domicili_digitali_riepilogo` aggrega per ente, denominazione e categoria: `ultimo_aggiornamento` è NULL per gli enti senza date valorizzate.
