# Questions on the AFRING codes

Written by `build.py` from `questions.csv`: edit that file. When a question is answered,
change the code lists, set `status` to `answered`, write the `answer`, and add the decision to
CHANGELOG.md.

## Open

### Encounter code

- **Q01** (code `2`): Retraps and resightings share code 2. Should resightings get their own code again: reinstate SAFRING 4, or adopt R?
  The SAFRING 2001 manual had 4 = resighting; the 2002 workbook and RSEA 2016 dropped it. A Rocha Kenya enters its 26 flag resightings as R and exports them as 2.
  *Raised by A Rocha Kenya; Ringing DP.*
- **Q02** (code `4`): Is 4 (resighting) still a valid SAFRING code?
  In the 2001 manual; the 2002 workbook drops it and adds 0 and S.
  *Raised by Ringing DP.*
- **Q03** (code `S`): S (sick) describes the bird, not the encounter. Is it a retrap of a sick bird, or can it be a new bird too? Is it still used? Could it become a condition code?
  *Raised by A Rocha Kenya; Ringing DP.*
- **Q04** (code `L`): 0 (ring issued) and L (lost ring) are ring-stock records, not birds, but share the Code column of the bird schedule. Should ring stock be reported separately?
  RSEA asks for species number 9999 on a lost ring.
  *Raised by A Rocha Kenya; Ringing DP.*

### Age

- **Q05** (code `10`): The definition of 10 mixes plumage (more than 95 % adult) and calendar age (a known second-year Palaearctic migrant). Keep both meanings in one code, or split them?
  *Raised by A Rocha Kenya.*

### Condition

- **Q06**: Cond mixes treatment (5, 6, 9, 10), origin (7) and place of release (8). One code per record cannot say, for example, that a rehabilitated bird was released elsewhere. Split it, or allow several codes?
  *Raised by Ringing DP.*
- **Q07** (code `10`): A blood sample says nothing about the condition of the bird. Can a bird be both rehabilitated (6) and sampled (10)? Should sampling be recorded in its own column?
  *Raised by A Rocha Kenya.*

### Marks

- **Q08** (code `11`): There is no code for geolocators or GPS loggers; 5 (harness) describes the attachment, not the device. Add 11 = geolocator, or a code per device type?
  A Rocha Kenya uses 11 for geolocators and exports it as 5.
  *Raised by A Rocha Kenya; Ringing DP.*
- **Q09** (code `1`): SAFRING and RSEA write colour-ring combinations differently. Agree on one notation?
  RSEA: left leg # right leg, top to bottom, * for the knee, x for an empty position. SAFRING: legs separated by a comma and rings by /.
  *Raised by Ringing DP.*

### Brood patch

- **Q10**: RSEA defines 0-2, but older data use 3 and 4. Was there an older 0-5 scale (e.g. BTO: 3 = vascularised, 4 = feathers regrowing)? Should the scale be extended, and how should 3 and 4 be read?
  A Rocha Kenya data have 3 and 4 from 1997 to 2023, mostly on females (46 of the 48 sexed birds with 3), weavers, bulbuls and Marsh Warbler.
  *Raised by A Rocha Kenya.*

### Tarsus method

- **Q11**: SAFRING recommends the ESF method (foot bent at 90 degrees), which is not one of the four RSEA methods. Add it as 5?
  *Raised by Ringing DP.*

### Feather moult score

- **Q12**: For nine-primaried species the RSEA template says to enter 555554310 'if P1 is reduced or absent'. The reduced primary is the outermost (P10), so the instruction would shift every score by one feather. Are the nine digits P1-P9?
  *Raised by Ringing DP.*
- **Q13** (code `8`): Are 8 (full-grown, age uncertain) and X (absent) still valid?
  Both are in the SAFRING 2001 manual; not checked in the 2002 workbook; not in RSEA 2016.
  *Raised by Ringing DP.*

### Country

- **Q14** (code `bu`): bu for Burundi is not the ISO 3166-1 code (BI). Use ISO codes throughout?
  The other RSEA country codes are lower-case ISO codes.
  *Raised by Ringing DP.*

### Fat score

- **Q15**: Add a fat column with the Kaiser (1993) 0-8 scale? Which EURING fat method code matches it?
  The SAFRING 2001 manual describes the Kaiser scale but neither schedule collects it. A Rocha Kenya records Kaiser fat on 5 % of captures; Ngulia used a 0-4 scale before 2008. EURING names three fat methods, not Kaiser.
  *Raised by A Rocha Kenya; Ringing DP.*

### Pectoral muscle score

- **Q16**: Add a pectoral muscle column? Is the 0-3 scale used in Kenya the EURING one (0 sternum sharp ... 3 muscle fully rounded)?
  *Raised by A Rocha Kenya.*

### General

- **Q17**: Which biometrics should every schedule carry, and which are optional?
  A Rocha Kenya measures tail on 16 % of captures, bill on 8 % and fat on 5 %. RSEA 2016 has Tail and Bill columns; SAFRING has Culmen without a method.
  *Raised by A Rocha Kenya.*
- **Q18**: Which template version is current, and can each version be published with its columns and code lists? Which lists does the AFRING portal check uploads against?
  The current RSEA file is named Ring eSchedule template RSEA_Ver_23.01.xls; its changes since 2016 are not documented.
  *Raised by Ringing DP.*
