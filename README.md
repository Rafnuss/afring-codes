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
| [Active Body Moult Progression](codes/body_moult_progression.csv) | ARK Body MLT (suffix) |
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
| one column per source document | a short rendering of the definition in that source, where recorded |

The scheme documents:

| Column | Document |
|---|---|
| `safring_2001` | [SAFRING Bird Ringing Manual (de Beer et al. 2001), chapter 9 Ringing administration](https://www.ringing.africa/resources/manuals/ring-manual-09.pdf) |
| `safring_2002` | [SAFRING Excel Rings program, version 1, sheets Methods and Lookups](https://birds4africa.org/wp-content/uploads/2022/11/Safring-form-for-data-upload.xls) |
| `rsea_2016` | [RSEA Electronic Ring Schedule, sheets Introduction and Lookups (copy in the Ngulia workbooks)](https://github.com/A-Rocha-Kenya/ngulia-dataset) |
| `safring_2017` | [SAFRING Excel Rings program, version 2, sheets Introduction, Methods and Lookups (also in the interim 2026 template)](https://www.ringing.africa/resources/downloads/upload.xls) |
| `afring_2026` | [AFRING, Upload your data to Afring: column requirements (undated; read 2026-12-18)](https://www.ringing.africa/upload_data) |
| `ark_body_moult_2010` | [Colin Jackson, A Rocha Kenya, The bird in the hand: Body moult codes (2010, version 16.5)](#ark-body-moult-source) |

**Watch out:** the same digit can mean different things in different schemes. An RSEA or
SAFRING age 2 is a juvenile, but a EURING age 2 is a full-grown bird of unknown age.

## Questions and decisions

Questions about what a code means, or what it should mean, are kept as
[issues](https://github.com/Rafnuss/afring-codes/issues?q=is%3Aissue+label%3Aquestion).
Anyone can read them; to comment or ask a new question you need a free GitHub account.
When a question is decided, the list is changed and the issue is closed with the answer.
Each set of changes is summarised under
[Releases](https://github.com/Rafnuss/afring-codes/releases).

### A Rocha Kenya body-moult progression

In A Rocha Kenya (ARK) field notebooks, a `Body MLT` entry such as `221/1` combines the [regional body-moult intensity scores](codes/body_moult.csv) `221` (head 2, upperparts 2, underparts 1) with the [Active Body Moult Progression score](codes/body_moult_progression.csv) `1` (mostly worn feathers, with some new growth). The suffix describes overall body plumage. The [flight-feather moult scale](codes/feather_moult.csv) scores individual feathers.

The correspondence between the legacy Access field `BodyMltCondition` and the notebook suffix remains unconfirmed. One legacy row contains `6`, whose meaning in that field remains unresolved.

#### ARK body moult source

Colin Jackson, A Rocha Kenya and Ringing Scheme of East Africa. *The bird in the hand. Body moult codes*, version 16.5, signed Timau, 2010. The list follows the section “Active Body Moult Progression” in the ARK-Birds Word copy.

## For software and data managers

The lists are plain CSV files. `build.py` also writes two files from them:

- `datapackage.json` describes the CSV files as a [Frictionless](https://frictionlessdata.io)
  data package, so tools can read and validate them.
- `skos/afring-codes.ttl` has the same lists as [SKOS](https://www.w3.org/TR/skos-reference/),
  the W3C standard for publishing code lists and vocabularies as linked data, so each code
  has a stable web address (IRI) other datasets can point to. Each list is a
  `skos:ConceptScheme` and each row a `skos:Concept`: `code` becomes `skos:notation`, `label`
  `skos:prefLabel`, `definition` `skos:definition`, `note` `skos:scopeNote`, and the wording
  in each scheme document a `skos:altLabel`. The codes found in one document form a `skos:Collection`.

What you edit: the files in `codes/`, `lists.csv` (one row per list: label, definition, the
column on the schedule it belongs to) `datapackage.json` (name, title, description and `id`, the base IRI of the SKOS file; the build
rewrites only its resources) and this README (the table of scheme documents is read by the build). After editing, run `python build.py`. It checks the CSV files (required
columns, no repeated code, valid `status`), rewrites `datapackage.json`, the SKOS file and the
table of lists above, and stops with a message if something is wrong. The GitHub check
runs `python build.py --check`, which fails if a written file is out of date, then validates
the data package and the SKOS file.

- [Ringing DP](https://github.com/Rafnuss/Ringing-DP) reads these lists and gives the
  Ringing DP value of each code in its translation tables. The A Rocha Kenya ringing database
  builds its code tables from them.
- Not here: species and ringer numbers (on the [AFRING portal](https://www.ringing.africa)),
  translations to other standards (in Ringing DP), and questions about one group's records.
- [euring-codes](https://github.com/Rafnuss/euring-codes) has the EURING code tables in the
  same layout.

## Licence

To be agreed with AFRING, SAFRING and RSEA, whose documents the wording comes from.
