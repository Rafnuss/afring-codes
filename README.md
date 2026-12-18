# AFRING codes

The codes that bird ringers in Africa write on their ringing schedules (age, sex,
condition, marks, moult and so on) and what each code means, in one place. The codes of
SAFRING (southern Africa) and of the Ringing Scheme of Eastern Africa (RSEA) are shown side
by side, so you can see where they agree and where they differ.

**This is a draft.** It was put together from the published scheme documents and has not
yet been reviewed or endorsed by AFRING, SAFRING or RSEA.

## The code lists

Click a list to see it as a table.

| List | Column on the schedule |
|---|---|
| [Encounter code](codes/encounter.csv) | Code |
| [Age](codes/age.csv) | Age |
| [Sex](codes/sex.csv) | Sex |
| [Condition](codes/condition.csv) | Cond |
| [Marks](codes/marks.csv) | Mark |
| [Brood patch](codes/brood_patch.csv) | Brood |
| [Tarsus method](codes/tarsus_method.csv) | TM |
| [Bill method](codes/bill_method.csv) | BM |
| [Feather moult score](codes/feather_moult.csv) | Moult (primaries); RSEA Secondaries, Tertials, Tail Moult |
| [Body moult score](codes/body_moult.csv) | Body Moult |
| [Country](codes/country.csv) | Country |
| [Fat score](codes/fat.csv) | (proposed, no column yet) |
| [Pectoral muscle score](codes/pectoral_muscle.csv) | (proposed, no column yet) |

## How to read a list

Each row is one code.

| Column | What it means |
|---|---|
| `code` | the code you write on the schedule |
| `label` | a short name |
| `definition` | what the code means |
| `note` | warnings and differences between the schemes |
| `status` | `accepted`: in a scheme document; `proposed`: suggested by a ringing group, not in any document yet; `deprecated`: no longer to be used |
| `proposed_by` | for a proposed code, who suggested it |
| one column per scheme document | the wording in that document; empty means the code is not in it |

The scheme documents:

| Column | Document |
|---|---|
| `safring_2001` | [SAFRING Bird Ringing Manual (de Beer et al. 2001), chapter 9 Ringing administration](https://www.ringing.africa/resources/manuals/ring-manual-09.pdf) |
| `safring_2002` | [SAFRING Excel Rings program, version 1, sheets Methods and Lookups](https://birds4africa.org/wp-content/uploads/2022/11/Safring-form-for-data-upload.xls) |
| `rsea_2016` | [RSEA Electronic Ring Schedule, sheets Introduction and Lookups (copy in the Ngulia workbooks)](https://github.com/A-Rocha-Kenya/ngulia-dataset) |
| `safring_2017` | [SAFRING Excel Rings program, version 2, sheets Introduction, Methods and Lookups (also in the interim 2026 template)](https://www.ringing.africa/resources/downloads/upload.xls) |
| `afring_2026` | [AFRING, Upload your data to Afring: column requirements (undated; read 2026-12-18)](https://www.ringing.africa/upload_data) |

**Watch out:** the same digit can mean different things in different schemes. An RSEA or
SAFRING age 2 is a juvenile, but a EURING age 2 is a full-grown bird of unknown age.

## Questions and decisions

Questions about what a code means, or what it should mean, are kept as
[issues](https://github.com/Rafnuss/afring-codes/issues?q=is%3Aissue+label%3Aquestion).
Anyone can read them; to comment or ask a new question you need a free GitHub account.
When a question is decided, the list is changed and the issue is closed with the answer.
Each set of changes is summarised under
[Releases](https://github.com/Rafnuss/afring-codes/releases).

## For software and data managers

- `datapackage.json` describes the CSV files as a [Frictionless](https://frictionlessdata.io)
  data package; `skos/afring-codes.ttl` has the same lists as
  [SKOS](https://www.w3.org/TR/skos-reference/) concept schemes (`code` becomes
  `skos:notation`, `label` `skos:prefLabel`, `note` `skos:scopeNote`; each document's codes
  form a `skos:Collection`).
- `lists.csv` lists the code lists, `documents.csv` the scheme documents, `vocabulary.json`
  the repository.
- After editing a list, run `python build.py`: it checks the files and rewrites
  `datapackage.json` and the SKOS file. The GitHub check runs `python build.py --check`.
- [Ringing DP](https://github.com/Rafnuss/Ringing-DP) reads these lists and gives the
  Ringing DP value of each code in its translation tables. The A Rocha Kenya ringing database
  builds its code tables from them.
- Not here: species and ringer numbers (on the [AFRING portal](https://www.ringing.africa)),
  translations to other standards (in Ringing DP), and questions about one group's records.
- [euring-codes](https://github.com/Rafnuss/euring-codes) has the EURING code tables in the
  same layout.

## Licence

To be agreed with AFRING, SAFRING and RSEA, whose documents the wording comes from.
