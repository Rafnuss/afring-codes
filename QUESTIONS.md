# Questions on the AFRING codes

Written by `build.py` from `questions.csv`: edit that file. When a question is answered,
change the code lists, set `status` to `answered`, write the `answer`, and add the decision to
CHANGELOG.md. A question that will not be pursued is `closed`, with the reason in `answer`.

## Open

### Encounter code

- **Q01** (code `2`): RSEA 2016 still uses 2 for both retraps and resightings. Will RSEA adopt the newer SAFRING/AFRING encounter codes: 4 = resighting, 3 = retrap by a non-ringer, D = destroyed ring?
  The SAFRING 2001 manual had 4 = resighting; the 2002 workbook and RSEA 2016 dropped it. A Rocha Kenya enters its 26 flag resightings as R and exports them as 2. SAFRING/AFRING now use 4 = resighting (visual or photograph) and 2 = retrap by ringer; R means rehabilitated and released, so it cannot be used for resightings (see Q19). AFRING, Upload your data to Afring, column requirements (undated; read 2026-12-18), https://www.ringing.africa/upload_data; SAFRING Excel Rings program v2, 27 Jun 2017, sheet Lookups, https://www.ringing.africa/resources/downloads/upload.xls (code 4 back in Lookups and in the Code validation). The 2017 template still labels 2 'Retrap, resighting'. No RSEA document found.
  *Raised by A Rocha Kenya; Ringing DP.*
- **Q23** (code `R`): How do encounter R (rehabilitated and released) and S (sick, rehab or injured) differ from each other and from Cond 6 (rehabilitated)? Which should a rehabilitated bird get?
  *Raised by Ringing DP.*

### Age

- **Q05** (code `10`): The definition of 10 mixes plumage (more than 95 % adult) and calendar age (a known second-year Palaearctic migrant). Keep both meanings in one code, or split them?
  SAFRING/AFRING age codes stop at 9 (no plumage classes 10-19). AFRING, Upload your data to Afring, column requirements (undated; read 2026-12-18), https://www.ringing.africa/upload_data. No RSEA document newer than 2016 found.
  *Raised by A Rocha Kenya.*

### General

- **Q17**: Which biometrics should RSEA schedules carry, and which are optional? In particular, add fat (Kaiser 0-8) and pectoral muscle (0-3) columns?
  A Rocha Kenya measures tail on 16 % of captures, bill on 8 % and fat on 5 %. RSEA 2016 has Tail and Bill columns; SAFRING has Culmen without a method. SAFRING requires mass, wing and primary moult (SAFRING Bird Ringing Manual (2001) ch. 9, s. 9.1, p. 70). AFRING marks Mass, Wing, Tail, Brood and Moult as required (blank if not taken), Head, Culmen and Tarsus as optional, and bill depth/width, tarsus width, claw and method fields as recommended (AFRING, Upload your data to Afring, column requirements (undated; read 2026-12-18), https://www.ringing.africa/upload_data). ESF level 1 includes fat and muscle (Bairlein (1995) Manual of Field Methods, European-African Songbird Migration Network, rev. ed., https://www.aranzadi.eus/assets/files/manual-for-ringing.pdf, p. 19). No RSEA document found.
  *Raised by A Rocha Kenya.*
- **Q18**: Can RSEA publish its current template (Ring eSchedule template RSEA_Ver_23.01.xls) with its columns and code lists, and say what changed since 2016?
  The current RSEA file is named Ring eSchedule template RSEA_Ver_23.01.xls; its changes since 2016 are not documented. SAFRING/AFRING: the current file is the interim 2026 template (SAFRING_data_upload_interim_template_2026.xlsx (2026-01-21), https://www.ringing.africa/resources/downloads/SAFRING_data_upload_interim_template_2026.xlsx), whose Introduction and Lookups are still 'Version 2, 27 Jun 2017'; earlier versions: v1 21 Jun 2002 (sked.xls), v2 27 Jan 2014, v2 27 Jun 2017. The AFRING page checks column names, the Rings sheet, YYYY-MM-DD dates, at most 500 records and the Coords format (AFRING, Upload your data to Afring, column requirements (undated; read 2026-12-18), https://www.ringing.africa/upload_data); its code lists are listed there but the upload itself is behind a login. No RSEA template newer than 2016 is published.
  *Raised by Ringing DP.*
- **Q20**: The AFRING upload page lists Mark 11 (geolocator) and Cond 10 (blood sample), but the SAFRING 2017 and 2026 templates validate Mark as 0-10 and Cond as 0 and 5-9. Which list does the portal enforce, and will the template be updated?
  AFRING, Upload your data to Afring, column requirements (undated; read 2026-12-18), https://www.ringing.africa/upload_data; SAFRING_data_upload_interim_template_2026.xlsx (2026-01-21), https://www.ringing.africa/resources/downloads/SAFRING_data_upload_interim_template_2026.xlsx.
  *Raised by Ringing DP.*

## Answered

### Encounter code

- **Q02** (code `4`): Is 4 (resighting) still a valid SAFRING code?
  In the 2001 manual; the 2002 workbook drops it and adds 0 and S. Valid again: 4 is in the 2017 SAFRING template (Lookups and the Code validation; absent from the 2014 v2 and 2002 v1 files) and on the AFRING upload page. SAFRING Excel Rings program v2, 27 Jun 2017, sheet Lookups, https://www.ringing.africa/resources/downloads/upload.xls; AFRING, Upload your data to Afring, column requirements (undated; read 2026-12-18), https://www.ringing.africa/upload_data. Used in the SAFRING 2017 ringing report (Paijmans et al. 2019, Biodiversity Observations 10.11, Tables 3-4).
  *Raised by Ringing DP.*
  **Answer:** Yes. 4 = resighting (visual or photograph) is a current SAFRING/AFRING code: back in the 2017 template and on the AFRING upload page.
- **Q04** (code `L`): 0 (ring issued) and L (lost ring) are ring-stock records, not birds, but share the Code column of the bird schedule. Should ring stock be reported separately?
  RSEA asks for species number 9999 on a lost ring. AFRING keeps 0 (ring issued) and L (lost or destroyed ring) and adds D (destroyed ring, no records); the SAFRING template Methods sheet has ring stock entered in the same Rings sheet. AFRING, Upload your data to Afring, column requirements (undated; read 2026-12-18), https://www.ringing.africa/upload_data; SAFRING_data_upload_interim_template_2026.xlsx (2026-01-21), https://www.ringing.africa/resources/downloads/SAFRING_data_upload_interim_template_2026.xlsx. No RSEA document found.
  *Raised by A Rocha Kenya; Ringing DP.*
  **Answer:** Ring-stock records stay in the schedule: the current AFRING upload page and the 2026 SAFRING template keep 0 and L, and add D, in the same Rings sheet.
- **Q19** (code `R`): The AFRING upload page uses R = rehabilitated and released, which clashes with the A Rocha Kenya proposal R = resighting. Withdraw the proposal in favour of 4? How does R differ from S and from Cond 6? Does RSEA use 3 (retrap by a non-ringer) and D (destroyed ring)?
  3 and D were added from the AFRING upload page; R keeps the proposed meaning, so the AFRING R is not in the list. AFRING, Upload your data to Afring, column requirements (undated; read 2026-12-18), https://www.ringing.africa/upload_data.
  *Raised by Ringing DP.*
  **Answer:** A Rocha Kenya withdraws its proposal R = resighting (2026-12-18): R keeps the AFRING meaning, rehabilitated and released, and resightings use 4. Still open, as new questions: how R differs from S and Cond 6, and whether RSEA uses 3 and D.

### Marks

- **Q08** (code `11`): There is no code for geolocators or GPS loggers; 5 (harness) describes the attachment, not the device. Add 11 = geolocator, or a code per device type?
  A Rocha Kenya uses 11 for geolocators and exports it as 5. AFRING lists 11 = Geolocator (and 10 = colour ring with inscription); the 2017/2026 template Lookups stop at 10 and its validation rejects 11. AFRING, Upload your data to Afring, column requirements (undated; read 2026-12-18), https://www.ringing.africa/upload_data; SAFRING_data_upload_interim_template_2026.xlsx (2026-01-21), https://www.ringing.africa/resources/downloads/SAFRING_data_upload_interim_template_2026.xlsx.
  *Raised by A Rocha Kenya; Ringing DP.*
  **Answer:** AFRING added 11 = geolocator to the Mark list (AFRING upload page). The SAFRING template validation does not accept it yet (Q20).
- **Q09** (code `1`): SAFRING and RSEA write colour-ring combinations differently. Agree on one notation?
  RSEA: left leg # right leg, top to bottom, * for the knee, x for an empty position. SAFRING: legs separated by a comma and rings by /. The SAFRING templates keep the 2001 notation (legs separated by a comma, rings by /); the AFRING page says the Colours field has no set format. SAFRING Bird Ringing Manual (2001) ch. 9 p. 72; AFRING, Upload your data to Afring, column requirements (undated; read 2026-12-18), https://www.ringing.africa/upload_data. No RSEA document found.
  *Raised by Ringing DP.*
  **Answer:** There is no common notation: the AFRING upload page says the colour field has no set format. Each scheme document keeps its own (RSEA: left # right with *; SAFRING: comma between legs, / between rings).

### Tarsus method

- **Q11**: SAFRING recommends the ESF method (foot bent at 90 degrees), which is not one of the four RSEA methods. Add it as 5?
  The SAFRING manual describes the foot bent to about 90 degrees and measured from the notch, as the ESF/Songbird Migration Network method it recommends (SAFRING Bird Ringing Manual (de Beer et al. 2001) ch. 6, https://www.ringing.africa/resources/manuals/ring-manual-06.pdf, s. 6.3.8, p. 51). Its end points (notch to folded foot) match RSEA 4; the ESF manual adds the leg positions (Bairlein (1995) Manual of Field Methods, European-African Songbird Migration Network, rev. ed., https://www.aranzadi.eus/assets/files/manual-for-ringing.pdf, p. 19). AFRING now has a free-text Tarsus_method field ('full' or 'notch'; AFRING, Upload your data to Afring, column requirements (undated; read 2026-12-18), https://www.ringing.africa/upload_data). EURING 2020 has M, S, T, none named ESF (EURING Exchange Code 2020 v202 (13 Nov 2024), p. 29).
  *Raised by Ringing DP.*
  **Answer:** No new code needed: the ESF method SAFRING recommends measures from the notch to the folded foot, the same end points as RSEA 4.

### Feather moult score

- **Q12**: For nine-primaried species the RSEA template says to enter 555554310 'if P1 is reduced or absent'. The reduced primary is the outermost (P10), so the instruction would shift every score by one feather. Are the nine digits P1-P9?
  SAFRING says to drop the last digit if P10 is reduced or absent (SAFRING Bird Ringing Manual (2001) ch. 9 p. 72; SAFRING Excel Rings program v2, 27 Jun 2017, sheet Lookups, https://www.ringing.africa/resources/downloads/upload.xls Introduction), which supports reading the nine digits as P1-P9. The ngulia-dataset data dictionary leaves p10 empty for nine-digit scores (https://github.com/A-Rocha-Kenya/ngulia-dataset, exports/zenodo/DATA_DICTIONARY.md). No RSEA statement found.
  *Raised by Ringing DP.*
  **Answer:** The nine digits are P1-P9: SAFRING says to drop the last digit when P10 is reduced or absent. 'P1' in the RSEA template is read as a slip for P10.
- **Q13** (code `8`): Are 8 (full-grown, age uncertain) and X (absent) still valid?
  Both are in the SAFRING 2001 manual; not checked in the 2002 workbook; not in RSEA 2016. 8 is defined in the moult codes of SAFRING Bird Ringing Manual (de Beer et al. 2001) ch. 6, https://www.ringing.africa/resources/manuals/ring-manual-06.pdf (s. 6.6, pp. 60-61), not in ch. 9, and is listed on the AFRING upload page (AFRING, Upload your data to Afring, column requirements (undated; read 2026-12-18), https://www.ringing.africa/upload_data). X is not a defined code: it appears only on the example moult card (ch. 6, Fig. 6.12); the 2002, 2014 and 2017 workbooks have neither 8 nor X and ask for nine digits when P10 is reduced or absent.
  *Raised by Ringing DP.*
  **Answer:** 8 is valid (2001 manual ch. 6 and the AFRING upload page). X was never a defined code: it is only drawn on an example card; write nine digits when P10 is reduced or absent.

### Country

- **Q14** (code `bu`): bu for Burundi is not the ISO 3166-1 code (BI). Use ISO codes throughout?
  The other RSEA country codes are lower-case ISO codes. The 2017 and 2026 SAFRING Lookups add ISO alpha-2 codes, including BI for Burundi, next to the old lower-case codes. SAFRING Excel Rings program v2, 27 Jun 2017, sheet Lookups, https://www.ringing.africa/resources/downloads/upload.xls. No RSEA document found.
  *Raised by Ringing DP.*
  **Answer:** Use ISO 3166-1 codes: SAFRING added them from 2017, including BI for Burundi; bu is kept only to read old RSEA records.

### Fat score

- **Q15**: Add a fat column with the Kaiser (1993) 0-8 scale? Which EURING fat method code matches it?
  The SAFRING 2001 manual describes the Kaiser scale but neither schedule collects it. A Rocha Kenya records Kaiser fat on 5 % of captures; Ngulia used a 0-4 scale before 2008. EURING names three fat methods, not Kaiser. EURING fat method E (ESF) is the Kaiser (1993) 0-8 scale: the ESF manual uses Kaiser's scale (Bairlein (1995) Manual of Field Methods, European-African Songbird Migration Network, rev. ed., https://www.aranzadi.eus/assets/files/manual-for-ringing.pdf, p. 15) and EURING Exchange Code 2020 v202 (13 Nov 2024) (pp. 29-31) defines E as ESF, with Kaiser (1993) in its bibliography. SAFRING manual introduces the Kaiser scale (SAFRING Bird Ringing Manual (de Beer et al. 2001) ch. 6, https://www.ringing.africa/resources/manuals/ring-manual-06.pdf, s. 6.8, p. 66); no SAFRING/AFRING field collects fat (AFRING, Upload your data to Afring, column requirements (undated; read 2026-12-18), https://www.ringing.africa/upload_data). The pre-2008 Ngulia scale was published as 1-4 by tracheal pit (Nikolaus 2001, Scopus 21: 15-18, p. 16, after Pearson & Backhurst 1976).
  *Raised by A Rocha Kenya; Ringing DP.*
  **Answer:** The Kaiser (1993) 0-8 scale is EURING fat method E (ESF), per the ESF manual. Whether schedules should carry a fat column is part of Q17.

### Pectoral muscle score

- **Q16**: Add a pectoral muscle column? Is the 0-3 scale used in Kenya the EURING one (0 sternum sharp ... 3 muscle fully rounded)?
  The EURING 0-3 pectoral muscle scale (0 sternum sharp ... 3 muscle fully rounded; EURING Exchange Code 2020 v202 (13 Nov 2024), p. 32) is the ESF scale (Bairlein (1995) Manual of Field Methods, European-African Songbird Migration Network, rev. ed., https://www.aranzadi.eus/assets/files/manual-for-ringing.pdf, p. 18) and the BTO one (BTO Fat score sheet, after Bairlein 1995, https://weblive.bto.org/sites/default/files/u17/downloads/about/resources/Fat%20score.pdf). No SAFRING/AFRING field for it (AFRING, Upload your data to Afring, column requirements (undated; read 2026-12-18), https://www.ringing.africa/upload_data).
  *Raised by A Rocha Kenya.*
  **Answer:** Yes: EURING, ESF and BTO share the same 0-3 pectoral muscle scale. Whether schedules should carry it is part of Q17.

## Closed without a decision

### Encounter code

- **Q03** (code `S`): S (sick) describes the bird, not the encounter. Is it a retrap of a sick bird, or can it be a new bird too? Is it still used? Could it become a condition code?
  AFRING defines S as 'Sick, Rehab or injured', next to a new R = rehabilitated and released; no rule on whether S can be a new bird. AFRING, Upload your data to Afring, column requirements (undated; read 2026-12-18), https://www.ringing.africa/upload_data. SAFRING ringing reports list sick or injured birds among retrap/resighting conditions (Paijmans et al. 2019, Biodiversity Observations 10.11, Table 5, p. 8). Nothing found for RSEA.
  *Raised by A Rocha Kenya; Ringing DP.*
  **Why closed:** Merged into Q23: AFRING now defines S as sick, rehab or injured, so the open point is how S, R and Cond 6 differ.
- **Q24** (code `3`): Does RSEA use 3 (retrap by a non-ringer) and D (destroyed ring), added on the AFRING upload page?
  *Raised by Ringing DP.*
  **Why closed:** Merged into Q01.

### Condition

- **Q06**: Cond mixes treatment (5, 6, 9, 10), origin (7) and place of release (8). One code per record cannot say, for example, that a rehabilitated bird was released elsewhere. Split it, or allow several codes?
  AFRING still allows one Cond code per record and gives no rule for combining codes. AFRING, Upload your data to Afring, column requirements (undated; read 2026-12-18), https://www.ringing.africa/upload_data.
  *Raised by Ringing DP.*
  **Why closed:** Not likely to change: AFRING still allows one Cond per record. Ringing DP keeps the verbatim code and splits it into manipulation and released.
- **Q07** (code `10`): A blood sample says nothing about the condition of the bird. Can a bird be both rehabilitated (6) and sampled (10)? Should sampling be recorded in its own column?
  AFRING lists 10 = blood sample taken as a Cond code, but the 2017/2026 SAFRING template validation accepts only 0 and 5-9. AFRING, Upload your data to Afring, column requirements (undated; read 2026-12-18), https://www.ringing.africa/upload_data; SAFRING_data_upload_interim_template_2026.xlsx (2026-01-21), https://www.ringing.africa/resources/downloads/SAFRING_data_upload_interim_template_2026.xlsx.
  *Raised by A Rocha Kenya.*
  **Why closed:** Merged into Q20, which asks whether the portal accepts Cond 10 at all.

### Brood patch

- **Q10**: RSEA defines 0-2, but older data use 3 and 4. Was there an older 0-5 scale (e.g. BTO: 3 = vascularised, 4 = feathers regrowing)? Should the scale be extended, and how should 3 and 4 be read?
  A Rocha Kenya data have 3 and 4 from 1997 to 2023, mostly on females (46 of the 48 sexed birds with 3), weavers, bulbuls and Marsh Warbler. SAFRING/AFRING Brood is binary: 0 or n = none, 1 or y = present, blank = not checked (AFRING, Upload your data to Afring, column requirements (undated; read 2026-12-18), https://www.ringing.africa/upload_data). The 0-5 scale exists in BTO and EURING: 3 = veined and red, 4 = wrinkled (patch regressing), 5 = feathering over (EURING Exchange Code 2020 v202 (13 Nov 2024), Brood Patch, p. 32; BTO Brood patch codes sheet (Redfern & Clark 2001), https://web.archive.org/web/2016id_/http://www.bto.org/sites/default/files/u17/downloads/about/resources/brood-patch-rb08_0.pdf). So older 3 and 4 fall within RSEA 2; 4 is not regrowth.
  *Raised by A Rocha Kenya.*
  **Why closed:** Not a scheme question: RSEA defines 0-2 and SAFRING/AFRING only present or absent. The old 3 and 4 in A Rocha Kenya data match the BTO/EURING 0-5 scale and are handled as a data question in that database.

### Country

- **Q22**: SAFRING has no country list but a Prov field: upper-case codes for South African provinces, the old lower-case codes for neighbouring countries and, from 2017, ISO codes for all countries, so EC is both Eastern Cape and Ecuador. AFRING asks for the full country name in Country. Should the SAFRING Prov list be added here, and should EC be resolved?
  SAFRING Excel Rings program v2, 27 Jun 2017, sheet Lookups (Prov), https://www.ringing.africa/resources/downloads/upload.xls; AFRING upload page, https://www.ringing.africa/upload_data. Only mz (Mozambique) is in both lists.
  *Raised by Ringing DP.*
  **Why closed:** Out of scope: provinces are not a code list here, and AFRING asks for the full country name.

### General

- **Q21**: The safring_2002 document (birds4africa copy) has a version 1 (2002) Introduction but a later Rings sheet (Country, Brood, Ring_time, Trainee columns; example dated 2013). Should the column cite sked.xls (v1, 21 June 2002) instead?
  The 2017 template and the AFRING upload page were added as documents safring_2017 and afring_2026 on 2026-12-18. sked.xls v1 21 Jun 2002: https://www.ringing.africa/resources/downloads/sked.xls; SAFRING Excel Rings program v2, 27 Jun 2017, sheet Lookups, https://www.ringing.africa/resources/downloads/upload.xls; AFRING, Upload your data to Afring, column requirements (undated; read 2026-12-18), https://www.ringing.africa/upload_data.
  *Raised by Ringing DP.*
  **Why closed:** Housekeeping only: the safring_2002 column keeps the birds4africa copy, whose code lists are those of version 1; the later columns of its Rings sheet are not used here.
