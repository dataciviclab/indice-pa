# ipa_rtd — note

## Fonte

- AGID — IndicePA, file `responsabili-della-transizione-al-digitale.xlsx`: Responsabili della Transizione al Digitale (RTD, art. 17 CAD).

- Snapshot di riferimento: run del 2026-12-02 (registry); dati pubblicati su GCS.

## Struttura

- Clean: 21011 righe, 26 colonne (`codice_ipa`, `denominazione_ente`, `codice_fiscale_ente`, `nome_categoria`, `codice_uni_uo`, `descrizione_uo`, `data_istituzione`, `nome_responsabile`, `cognome_responsabile`, `mail_responsabile`, `telefono_responsabile`, `mail1`, `tipo_mail1`, `mail2`, `tipo_mail2`, `mail3`, `tipo_mail3`, `codice_comune_istat`, `codice_catastale_comune`, `cap`, `indirizzo`, `telefono`, `fax`, `data_aggiornamento`, `tipologia`, `codice_categoria`).
- Mart: `ipa_rtd` (21011 righe, 26 colonne), `ipa_rtd_riepilogo` (21011 righe, 8 colonne).

## Grano e chiave

- Clean: chiave `[codice_uni_uo]` unica nello snapshot; `not_null`: `[codice_ipa, codice_uni_uo]`.
  - `ipa_rtd`: chiave `[codice_uni_uo]`, `not_null`: `[codice_ipa, codice_uni_uo, nome_responsabile]`.
  - `ipa_rtd_riepilogo`: chiave `[codice_ipa]`, `not_null`: `[codice_ipa, n_rtd]`.

## Qualità

- Null nel clean: `mail_responsabile` 100, `telefono_responsabile` 4151, `mail1` 749, `tipo_mail1` 749, `mail2` 17529, `tipo_mail2` 17529, `mail3` 20276, `tipo_mail3` 20276, `telefono` 4974, `fax` 9426, `data_aggiornamento` 562.
- Null in `ipa_rtd`: `mail_responsabile` 100, `telefono_responsabile` 4151, `mail1` 749, `tipo_mail1` 749, `mail2` 17529, `tipo_mail2` 17529, `mail3` 20276, `tipo_mail3` 20276, `telefono` 4974, `fax` 9426, `data_aggiornamento` 562.

## Cautele

- Una riga per UO con RTD assegnato (`codice_uni_uo` è chiave): le UO senza RTD non compaiono; il clean filtra `Nome_responsabile IS NOT NULL`.
- I placeholder del responsabile (`da indicare`, `da compilare`, `non indicato`, `non assegnato`, `n.d.`, ecc.) sono convertiti a NULL nel clean per nome e cognome.
- `mail_responsabile`, `telefono_responsabile`, `mail1`/`mail2`/`mail3` e altri contatti sono opzionali e possono essere NULL; non usarli come filtro di completezza.
- `ipa_rtd_riepilogo` conta per ente le UO con RTD (`n_rtd`) e le persone distinte (`n_persone`, concatenazione nome+cognome).
