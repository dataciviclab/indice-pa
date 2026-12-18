# ipa_domicili_digitali_uo — note

## Fonte

- AGID — IndicePA, package `domicili-digitali-delle-unita-organizzative` (file `domicili-digitali-delle-unita-organizzative.xlsx`, aggiornamento giornaliero): domicili digitali PEC/SERC delle UO.

- Snapshot di riferimento: run del 2026-12-02 (registry); dati pubblicati su GCS.

## Struttura

- Clean: 103543 righe, 9 colonne (`domicilio_digitale`, `tipo_domicilio_digitale`, `data_pubblicazione`, `codice_ipa`, `denominazione_ente`, `codice_uni_uo`, `descrizione_uo`, `codice_uni_aoo`, `descrizione_aoo`).
- Mart: `ipa_domicili_digitali_uo` (103543 righe, 9 colonne), `ipa_domicili_digitali_uo_riepilogo` (20207 righe, 7 colonne).

## Grano e chiave

- Clean: chiave `[codice_uni_uo, domicilio_digitale]` unica nello snapshot; `not_null`: `[domicilio_digitale, codice_uni_uo]`.
  - `ipa_domicili_digitali_uo`: chiave `[codice_uni_uo, domicilio_digitale]`, `not_null`: `[domicilio_digitale, codice_uni_uo]`.
  - `ipa_domicili_digitali_uo_riepilogo`: chiave `[codice_ipa]`, `not_null`: `[codice_ipa, n_domicili_uo]`.

## Qualità

- Null nel clean: `descrizione_aoo` 1.
- Null in `ipa_domicili_digitali_uo`: `descrizione_aoo` 1.

## Cautele

- La fonte copre solo le UO associate a una AOO (il domicilio UO è ereditato dall'AOO di appartenenza): il dataset non rappresenta tutte le UO IPA.
- `tipo_domicilio_digitale` è normalizzato in maiuscolo (PEC/SERC).
- `codice_uni_aoo` è `COALESCE(..., '')`: stringa vuota se assente, non NULL.
- Chiave `[codice_uni_uo, domicilio_digitale]`: una UO può avere più domicili distinti; il mart di riepilogo aggrega per ente.
