# AFRING codes

The code lists used to record bird ringing in Africa under AFRING: those of SAFRING
(southern Africa) and of the Ringing Scheme of Eastern Africa (RSEA), side by side, with
the wording of each scheme document, codes proposed by ringing groups, and the open
questions about them.

**Status: draft.** Compiled from the published scheme documents (see [Sources](#sources))
to have one machine-readable reference and one place to settle what each code means. Not
yet reviewed or endorsed by AFRING, SAFRING or RSEA.

## What is here

| File | Content |
|---|---|
| [`codes/<list>.csv`](codes) | one code list per file, one row per code |
| [`lists.csv`](lists.csv) | the lists, with the schedule column each one fills |
| [`documents.csv`](documents.csv) | the scheme documents the codes come from |
| [`questions.csv`](questions.csv), read as [`QUESTIONS.md`](QUESTIONS.md) | open and answered questions on the codes |
| [`CHANGELOG.md`](CHANGELOG.md) | decisions taken |
| [`skos/afring-codes.ttl`](skos) | the same lists as SKOS concept schemes, for software |
| `datapackage.json` | Frictionless description of the CSV files |

The lists:

| List | Schedule column | Used by |
|---|---|---|
| `encounter` | `Code`: new, retrap, recovery, ring-stock record | SAFRING, RSEA |
| `age` | `Age` | SAFRING (0-9), RSEA (0-4, 10-19) |
| `sex` | `Sex` | SAFRING, RSEA |
| `condition` | `Cond` | SAFRING, RSEA |
| `marks` | `Mark` | SAFRING, RSEA |
| `brood_patch` | `Brood` | RSEA |
| `tarsus_method` | `TM` | RSEA |
| `bill_method` | `BM` | RSEA |
| `feather_moult` | one digit per feather in `Moult` and the RSEA secondary, tertial and tail columns | SAFRING, RSEA |
| `body_moult` | each digit of `Body Moult` | RSEA |
| `country` | `Country` | RSEA |
| `fat`, `pectoral_muscle` | none yet: proposed columns | proposed |

## Columns of a code list

The column names are the [SKOS](https://www.w3.org/TR/skos-reference/) properties they
become in `skos/afring-codes.ttl`.

| Column | Content |
|---|---|
| `notation` | the code as written in the schedule |
| `prefLabel` | short name |
| `definition` | what the code means, common to the schemes that use it |
| `scopeNote` | differences between schemes, warnings (e.g. not the EURING meaning) |
| `status` | `accepted` (in a scheme document), `proposed` (suggested, in no document yet), `deprecated` (retired by a decision) |
| `proposed_by` | for a proposed code, who proposed it |
| `safring_2001`, `safring_2002`, `rsea_2016`, `safring_2017`, `afring_2026` | the wording in that document (see `documents.csv`); empty = not in it |

In SKOS each list is a `skos:ConceptScheme` and each code a `skos:Concept`. The codes of
one document form a `skos:Collection` (e.g. `age/rsea_2016`), and its wording is kept as a
`skos:altLabel`.

## How to change something

1. Raise a question: add a row to `questions.csv` (once the repository is public, open an
   issue).
2. When it is decided, change the code lists, set the question to `answered` with the answer,
   and add the decision to `CHANGELOG.md`.
3. Run `python build.py` to check the files and rewrite `datapackage.json`,
   `skos/afring-codes.ttl` and `QUESTIONS.md`. The GitHub check runs `python build.py --check`.

## Who uses it

- [Ringing DP](https://github.com/Rafnuss/Ringing-DP) reads the labels and questions from
  here, and its translation tables (`translations/rsea_2016`, `translations/safring_2001`)
  give the Ringing DP value of each code. Its tests fail when a code here has no translation.
- The A Rocha Kenya ringing database builds its code tables from here and adds only its own
  entry rules and data questions.

Not here: translations to other standards (in Ringing DP), species and ringer numbers
(on the AFRING portal), and questions about one group's records (in that group's database).

[euring-codes](https://github.com/Rafnuss/euring-codes) has the EURING code tables in the
same layout.

## Sources

Accessed 2026-12-17 (the 2017 and 2026 documents 2026-12-18). See `documents.csv`.

| Column | Document |
|---|---|
| `safring_2001` | SAFRING Bird Ringing Manual (de Beer et al. 2001), chapter 9 *Ringing administration*: <https://www.ringing.africa/resources/manuals/ring-manual-09.pdf> |
| `safring_2002` | SAFRING Excel Rings program, Version 1 (21 June 2002), sheets Methods and Lookups: <https://birds4africa.org/wp-content/uploads/2022/11/Safring-form-for-data-upload.xls> |
| `rsea_2016` | RSEA Electronic Ring Schedule, March 2016 (sheets Introduction and Lookups), copy in the Ngulia workbooks: <https://github.com/A-Rocha-Kenya/ngulia-dataset> |
| `safring_2017` | SAFRING Excel Rings program, Version 2 (27 June 2017), sheets Introduction, Methods and Lookups; the interim 2026 template keeps these sheets: <https://www.ringing.africa/resources/downloads/upload.xls> |
| `afring_2026` | AFRING, *Upload your data to Afring*, column requirements (undated, read 2026-12-18): <https://www.ringing.africa/upload_data> |

The AFRING upload page lists the codes, but the 2017 template's validation is older (Q20); whether the portal checks uploads against either list is not published.

## Licence

To be agreed with AFRING, SAFRING and RSEA, whose documents the wording comes from.
