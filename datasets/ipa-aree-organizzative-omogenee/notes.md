# Note tecniche — ipa_aree_organizzative_omogenee

## Fonte

- AGID — IndicePA, dataset “Aree Organizzative Omogenee”
- URL: <https://indicepa.gov.it/ipa-dati/dataset/15c8cc52-749a-4f64-9bd1-9c3bb4f6f3df/resource/cdaded04-f84e-4193-a720-47d6d5f422aa/download/aree-organizzative-omogenee.xlsx>
- Formato: **XLSX** (6,2 MB), un foglio `Sheet1`, header presente
- Licenza: dati pubblici IPA (AGID)
- Aggiornamento: continuo; `freshness: probe` su `ETag`/`Last-Modified`

## Struttura raw e clean

| | |
|---|---|
| Raw | 39.446 righe × 26 colonne (XLSX) |
| Clean | 39.443 righe × 26 colonne |
| Righe scartate | 3 (clean.sql filtra le righe senza chiave/denominazione) |

Il file è già long: una riga per AOO. Il CLEAN fa `SELECT DISTINCT` con
`normalize_string` (trim + stringa vuota → NULL) su tutte le colonne e scarta
le righe con `codice_uni_aoo` o `denominazione_aoo` nulli/vuoti. Non tipizza le
date: `data_istituzione` e `data_aggiornamento` restano `VARCHAR` (scelta
conservativa, il formato della fonte non è garantito).

## Grano e chiave

Una riga = **un'AOO**.
`primary_key = [codice_uni_aoo]` — 39.443 chiavi distinte, 0 duplicati.

**Attenzione:** `codice_ipa` **non è unico** (21.864 enti, 1.004 con più di
un'AOO). Un join su `codice_ipa` produce fan-out: usare `codice_uni_aoo` per
l'AOO e aggregare per ente solo nei mart.

## Qualità (run 2026-12-15)

- `min_rows: 30000` (attese ~39.380; osservate 39.443).
- Colonne obbligatorie senza null: `codice_ipa`, `codice_uni_aoo`,
  `denominazione_aoo`, `denominazione_ente`, `codice_fiscale_ente`, `cod_aoo`.
- Colonne opzionali con null legittimi: `mail_responsabile` (14.258),
  `telefono_responsabile` (18.894), `fax` (27.298), `mail2`/`mail3`
  (38.406/39.211), `protocollo_informatico` (28.570), `data_aggiornamento`
  (1.046).
- `required_columns` copre tutte le 26 colonne (contratto di schema);
  `not_null` solo sulle obbligatorie. Il readiness `validation_rules_coverage`
  passa da 4/26 a 26/26 senza dichiarare nulli i campi opzionali.

## Mart

| Tabella | Grano | Righe |
|---|---|---:|
| `ipa_aree_organizzative_omogenee` | AOO × ente | 39.443 |
| `ipa_aree_organizzative_omogenee_riepilogo` | ente (conteggio AOO) | 21.864 |

## Cross-reference

- `codice_ipa` → `ipa_enti` (anagrafica enti) e `bdap_anagrafe_enti`
- `codice_uni_aoo` → `ipa_unita_organizzative` (le UO afferiscono a un'AOO)

## Quirk e limiti

- **XLSX, non CSV**: il reader usa `source=excel`, foglio 0, header. Se AGID
  aggiunge un foglio, va specificato `sheet_name`.
- **Ente → AOO** è 1:N: non trattare `codice_ipa` come chiave dell'AOO.
- I contatti sono spesso nulli (è un'anagrafe, non un registro contatti
  completo): non usarli come filtro di completezza.
- `data_aggiornamento` può essere nulla: non è la data di pubblicazione del
  file.

## Deroghe

Nessuna: chiave AOO dichiarata e verificata; i campi opzionali sono documentati
come nulli per costruzione, non come errore.
