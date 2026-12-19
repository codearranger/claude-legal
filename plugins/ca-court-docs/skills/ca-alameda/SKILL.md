---
name: ca-alameda
description: >
  Use when drafting or filing in the Superior Court of California,
  County of Alameda. Triggers include "Alameda County Superior
  Court", "Alameda Superior Court", "René C. Davidson Courthouse",
  "1225 Fallon Street", "Oakland courthouse", "Hayward Hall of
  Justice", "Berkeley Courthouse probate", "Wiley W. Manuel",
  "Department 511", "Dept. 511 reservation", "Alameda eCourt
  Public Portal", "Alameda tentative ruling", "contest tentative
  Alameda", "Alameda local rules", "Alameda e-filing", "Oakland
  eviction case", "Hayward unlawful detainer", "Alameda small
  claims", "Alameda appellate division", or an Alameda case number
  (25CV154211, legacy RG21012345 / HG19012345). Covers courthouses,
  departments, Local Rules (Title 3 civil, Rule 1.90 remote
  proceedings), portal hearing reservations, tentative rulings,
  mandatory e-filing through approved EFSPs, assigned-judge caption
  block, UD / small claims / collections notes, ADA requests, and
  self-help. Layer on `ca-statewide-format`.
version: 0.1.0
---

# Superior Court of California, County of Alameda

> **NOT LEGAL ADVICE.** Generated content is a drafting aid; verify
> against current rules and case law before filing. Department
> assignments, phone numbers, and portal steps change; re-check the
> court website before relying on any detail below.

Use this skill in addition to `ca-statewide-format` (CRC
2.100-2.119 pleading-paper rules) whenever the case is pending in,
or will be filed in, Alameda County Superior Court. Alameda is one
unified superior court with ten facilities; civil work is
concentrated in **Oakland** (René C. Davidson Courthouse plus the
Administration Building next door) and **Hayward** (Hayward Hall of
Justice).

Sibling skills:

- `ca-statewide-format` - pleading paper, caption, footer (always)
- `ca-landlord-tenant` - substantive eviction / habitability law
- `ca-appeals` - appellate procedure (Appellate Division and Court
  of Appeal, First District)
- `ca-disability-rights` - ADA / Unruh / FEHA disability claims and
  court accommodation requests
- `ca-cand-pro-se` - federal court (N.D. Cal. sits in Oakland and
  San Francisco); do not confuse with this state court
- `ca-county-courts` - other California counties
- `ca-draft-motion`, `ca-schedule-hearing`, `ca-file-packet`,
  `ca-hearings`, `ca-deadlines` - procedural scaffolders

## 1. Courthouses (what is heard where)

Source: https://www.alameda.courts.ca.gov/locations and each
location page (verified 2026-12-19). Full table with hours and
department lists: `references/alameda-courthouses.md`.

| Facility | Address | Depts. | Civil-relevant case types |
|---|---|---|---|
| **René C. Davidson Courthouse** (Oakland) | 1225 Fallon St., Oakland 94612 | 1-13, 1A-1C | Civil clerk (Room 109), Appeals Unit (G-4), civil writs / CEQA (Dept. 1), collections (Dept. 5), Appellate Division, criminal |
| **Oakland Administration Building** | 1221 Oak St., Oakland 94612 | 14-25 | Civil Direct Calendar, Complex Civil (Depts. 18, 21); clerk's office is in René C. Davidson |
| **Hayward Hall of Justice** | 24405 Amador St., Hayward 94544 | 502-522 (501 = Self-Help Center) | **Dept. 511 civil master calendar (UD, civil harassment, small claims, small claims appeals)**, more Civil Direct Calendar depts., **all family law**, DV restraining orders, small claims trials |
| **Berkeley Courthouse** | 2120 Martin Luther King Jr. Way, Berkeley 94704 | 201-202 | **Probate**, conservatorships, guardianships (Dept. 201 also civil settlements) |
| **George E. McDonald Hall of Justice** (Alameda) | 2233 Shore Line Dr., Alameda 94501 | 301-303 | Civil settlement conferences; Records Management |
| **Wiley W. Manuel Courthouse** (Oakland) | 661 Washington St., Oakland 94607 | 101-115 | Criminal, traffic, collaborative courts; probate trials / CARE Act (Dept. 103) |
| **Fremont Hall of Justice** | 39439 Paseo Padre Pkwy., Fremont 94538 | 601-608 | Criminal and traffic only |
| **East County Hall of Justice** (Dublin) | 5151 Gleason Dr., Dublin 94568 | 701-713 | Criminal and traffic only |
| **Juvenile Justice Center** (San Leandro) | 2500 Fairmont Dr., San Leandro 94578 | 401-405 | Juvenile delinquency and dependency |
| **John George Psychiatric Pavilion** (San Leandro) | 2060 Fairmont Dr., San Leandro 94578 | - | Mental health |

Key corrections to older secondary sources: Fremont and Dublin no
longer take civil filings; family law is filed only in Hayward
(Local Rule 1.9(c)); probate is filed only in Berkeley (Local Rule
1.9(d)); unlawful detainers are **not** heard in Oakland but in
Dept. 511, Hayward.

## 2. Where to file paper (Local Rule 1.9)

Local Rule 1.9 (eff. Jan. 1, 2026) controls paper filing (it does
not apply to e-filed documents):

- **Civil**: René C. Davidson Courthouse, Room 109, Oakland, or the
  civil clerk at the Hayward Hall of Justice (Rule 1.9(b)).
- **Family**: Hayward only; DVPA restraining-order papers may also
  be filed in Oakland Room 109 (Rule 1.9(c)).
- **Probate**: Berkeley Courthouse (Rule 1.9(d)).
- **Civil harassment / elder abuse / workplace violence / school
  violence restraining orders**: Oakland Room 109 or Hayward
  (Rule 1.9(f)).
- Clerk windows: generally Mon-Thu 8:30 a.m.-3:00 p.m., Fri 8:30
  a.m.-2:00 p.m.; drop boxes until 4:00 p.m. Fax filing was repealed
  (former Rule 1.8, repealed Nov. 15, 2024).

## 3. Case numbers

The civil eCourt case management system (Journal Technologies)
went live **October 12, 2021**. Current civil numbers use
**two-digit year + type code + sequence**, e.g. **`25CV154211`**
(general civil). Older civil cases carry legacy prefixes such as
**`RG`** (Oakland-filed) and **`HG`** (Hayward-filed) followed by
year and sequence (e.g., `RG21012345`). Copy the number exactly from
the eCourt Public Portal or the Notice of Assignment; do not
reconstruct it. Type codes other than `CV` (UD, small claims,
family, probate) were not confirmed for this skill: verify on the
portal at https://eportal.alameda.courts.ca.gov/.

## 4. Caption - Alameda variant

Layer on the `ca-statewide-format` caption (CRC 2.111). Two
Alameda-specific points:

1. Court title line: `SUPERIOR COURT OF CALIFORNIA` /
   `COUNTY OF ALAMEDA`.
2. **Local Rule 3.140** (and 3.260(d) for complex): once a case is
   assigned to a Direct Calendar Judge, every later document must
   state on the face page, **under the case number**:

```
              SUPERIOR COURT OF CALIFORNIA
                   COUNTY OF ALAMEDA

[PLAINTIFF NAME],                     )  Case No. 25CV154211
                                      )
              Plaintiff,              )  ASSIGNED FOR ALL PURPOSES TO:
                                      )  JUDGE [insert name]
     v.                               )  DEPARTMENT [insert number]
                                      )
[DEFENDANT NAME],                     )  NOTICE OF MOTION AND MOTION
                                      )  TO COMPEL FURTHER RESPONSES
              Defendant.              )  TO FORM INTERROGATORIES
                                      )
                                      )  Date:  [reserved date]
                                      )  Time:  [reserved time]
                                      )  Dept.: [number]
                                      )  Reservation No.: [from portal]
```

UD, small claims, and other Dept. 511 master-calendar cases are not
"assigned for all purposes"; omit the Rule 3.140 block there and
show `Dept.: 511`.

## 5. Departments and calendars (civil)

Source: Judicial Directory and Assignments, effective Aug. 10, 2026,
and https://www.alameda.courts.ca.gov/divisions/civil. Judges
rotate; always confirm the department on the Notice of Assignment.

- **Civil Direct Calendar** (unlimited and certain limited cases,
  Local Rule 3.120): Depts. 15, 16, 17, 19, 20, 22, 23, 24 (Oakland
  Admin. Bldg.) and 512, 517, 518, 520 (Hayward). The assigned
  department hears all law and motion and ex parte for the case.
  A Notice of Assignment and Notice of Initial CMC issue within two
  court days of filing (Rule 3.130); plaintiff must serve them with
  the summons (Rule 3.135).
- **Complex Civil**: Depts. 18 and 21 (Rule 3.250 / 3.260; complex
  CMC statements due 5 court days before the complex CMC).
- **Dept. 511 (Hayward)**: general civil **master calendar** for
  unlawful detainers, civil harassment, small claims, and small
  claims appeals, plus any civil case not assigned to a direct
  calendar judge (Local Rules 3.30(a), 3.120, 3.600). Depts. 514,
  519, 521 also carry CH / SC / UD calendars.
- **Collections (limited and unlimited)**: Dept. 5 (Rule 3.20(g)
  defines a collection case as a sum-certain claim of not more than
  $25,000; Rule 3.131 lets a temporary judge or commissioner hear
  limited civil and collection cases, with deemed stipulation if no
  Notice of Non-Stipulation is filed within 30 days).
- **Writs / CEQA**: Dept. 1 per the 2026 directory, with overflow
  to Depts. 24 and 25. (The court's civil web pages also name Dept.
  14 and Depts. 24/25/303; these pages conflict, so verify.)
- **Settlement conferences**: Depts. 301-303 (Alameda) and 201
  (Berkeley).

## 6. Reserving a hearing (Local Rule 3.30(b); eCourt CRS)

Every motion requires (1) a reserved date, (2) filing, (3) service
with statutory notice (CCP 1005(b): 16 court days plus service
extensions).

- **Direct calendar cases**: reserve through the **Court
  Reservation System (CRS)** on the eCourt Public Portal when the
  department offers slots; otherwise contact the department clerk
  (Rule 3.30(b)). Department schedules:
  https://eportal.alameda.courts.ca.gov/?q=node/409
- **Dept. 511 (UD and unassigned civil)**: eCourt Public Portal ->
  Court Reservations -> Make a Reservation -> accept Calendar User
  Agreement -> enter case number -> complete required fields -> pick
  date/time -> contact information -> **card information** (the
  portal collects payment at booking) -> Submit. A reservation number and confirmation email
  issue. Dept. 511 law and motion: Mon and Tue 9:30 a.m., Wed 1:30
  p.m.
- **Ex parte**: reservations come **from the courtroom, not the
  portal**. Dept. 511 ex parte: Mon and Tue 9:15 a.m., Wed 1:30 p.m.
  CRC 3.1200-3.1207 notice (10:00 a.m. the court day before) applies.
- **Courtesy copies (Rule 3.30(c))**: an identical courtesy copy of
  every paper filed in connection with a motion must reach the
  courtroom clerk **by noon the court day after filing** (same day
  if the hearing is two court days or fewer away). This applies to
  e-filed papers too (Rule 3.27(c)).

## 7. Tentative rulings (CRC 3.1308(a)(1); Local Rule 3.30(d))

- **Posting**: "generally be available by 4:00 p.m. two court days
  prior to the scheduled hearing and no later than 3:00 p.m. the
  court day before the hearing" (Rule 3.30(d)). Online on the eCourt
  Public Portal (Case Search -> case -> Tentative Rulings tab), or by
  phone at (866) 223-2244 per the rule text. Some recent UD
  tentatives are phone-only.
- **Contest**: notify the court **and all other parties** no later
  than **4:00 p.m. one court day before** the hearing, briefly
  identifying the issues, using **"Click to Contest this Ruling"**
  on the portal's Tentative Rulings tab. Contesting by email to
  the department was discontinued with eCourt (Oct. 2021).
- **No contest**: the tentative becomes the order; no hearing.
- **No tentative issued**: appear, unless otherwise ordered (Rule
  3.30(d); for CMCs, OSCs and compliance hearings, if none by 3:00
  p.m. the court day before, appear: Rule 3.170(b)).

## 8. E-filing (Local Rule 3.27)

- **Mandatory** for represented parties in all civil case types
  (including UD, small claims, civil harassment, civil appeals)
  since Jan. 1, 2022; family, probate, mental health, adoption since
  Oct. 23, 2023. Self-represented parties may opt in by filing and
  serving a notice of consent (Rule 3.27(b)) and then must e-serve.
- **Platform**: the court's **eCourt** system (Journal
  Technologies). File only through a **court-approved EFSP** listed
  at https://www.alameda.courts.ca.gov/e-filing-service-providers
  (the list includes One Legal, First Legal, InfoTrack, Green
  Filing, Journal Technologies' own EFSP, and many attorney
  services). **File & ServeXpress is not on the Alameda list**;
  older notes saying Alameda uses File & ServeXpress are wrong.
- Searchable PDF, one lead document per envelope, ~25 MB per
  document / ~60 MB per envelope guideline, bookmarked exhibits (CRC
  3.1110(f)(4)). Exemption: form EFS-007 (Rule 3.27(a)).
- Not e-fileable (Rule 3.27(d)): bench warrants, subpoenaed
  documents, bonds, undertakings, certified judgments, out-of-state
  and out-of-county abstracts and commissions, sister-state
  judgments, subpoenas for out-of-state actions, payee data records,
  and anything requiring a self-addressed stamped envelope.
- Filings received before midnight on a court day are filed that
  day (CCP 1010.6(b)(3); CRC 2.253(b)(6)). Planned outage: civil
  e-filing is down from midnight on the 4th Friday of each month
  until noon Saturday.

## 9. Remote appearances (Local Rule 1.90)

Alameda's rule is distinctive: for civil (non-family) matters,
**non-criminal trials and evidentiary hearings are remote by
default** (Rule 1.90(b)(1)(B)) unless the court orders otherwise or
a party emails a showing to the department and all parties 5 court
days before; **non-evidentiary hearings (motions, CMCs, settlement
and pretrial conferences, civil and UD appeals) are in person**
unless a remote appearance is permitted under CCP 367.75 (Rule
1.90(b)(2)(A)). Request a remote appearance by emailing the
department at least 5 court days before (Rule 1.90(b)(2)(B)).
Platform: ZoomGov; links come from the department, not the website.
Family law uses Local Rule 5.11 and form RA-010.

## 10. Unlawful detainer (eviction) notes

Route substantive eviction law to `ca-landlord-tenant`. Alameda
procedure:

- All UDs go to the **Dept. 511 master calendar, Hayward**
  (Local Rule 3.600).
- Plaintiff must file a **request for trial no later than 25 days
  after filing** the complaint (Rule 3.620); the court sets a
  **status conference 45 days after filing** unless trial is set or
  the case is redesignated (Rule 3.640).
- If all defendants vacate before trial, plaintiff must notify the
  court and the case is redesignated as limited or unlimited civil
  (Rule 3.630).
- Undertaking for immediate possession: at least 10x monthly rent,
  minimum $500 (Rule 3.610).
- **Stays of execution / ex parte relief** (Rule 3.650): declaration
  showing 24-hour telephone or in-person notice to opposing counsel,
  the facts requiring ex parte relief, and good cause; stays usually
  conditioned on paying reasonable rental value into court.
  Applications to stay eviction may be filed in Oakland or Hayward
  and are decided without a hearing.
- Shorter notice periods for some UD motions (CCP 1167.5, 1170.7,
  1170.8).
- Local tenant-protection overlays (pointers only, verify current
  text before relying): statewide Tenant Protection Act (Civ. Code
  1946.2, 1947.12); Oakland Just Cause for Eviction and Rent
  Adjustment Program
  (https://www.oaklandca.gov/Community/Housing-Programs-Support/Rent-Adjustment-Program-RAP);
  Berkeley Rent Stabilization Board (https://rentboard.berkeleyca.gov/);
  other Alameda County cities (Hayward, Alameda, Fremont, San
  Leandro, Emeryville) have their own rent or eviction ordinances
  of varying scope. Many local ordinances require specific notice
  language and pleading allegations; `ca-landlord-tenant` covers
  how to check.

## 11. Small claims and limited civil

- Small claims limits: $12,500 (natural person), $6,250 (business);
  claims filed in Hayward or Oakland or e-filed; **hearings are in
  person at Hayward**. Digital Evidence Portal for trial exhibits.
  Since Oct. 1, 2025, COVID-19 rental debt above $12,500 cannot be
  sued in small claims.
- Small claims appeals (trial de novo, CCP 116.710 et seq.) are on
  the Dept. 511 calendar ("SC Appeals").
- **Local Rule 3.70**: no costs or attorney fees to a prevailing
  plaintiff whose recovery is within small claims jurisdiction and
  who could have sued in small claims, absent unusual
  circumstances; a declaration and the CCP 1033(b)(2) notice are
  required to claim them.
- Limited civil (up to $35,000, CCP 85) may be assigned to a
  direct calendar department or heard by a temporary judge (Rule
  3.131).
- **Substituted service diligence (Rule 3.50)**: three good-faith
  personal-service attempts on at least two different days of the
  week; at a dwelling, one before 8:00 a.m. and one after 7:00 p.m.
  (A proposed amendment to Rule 3.50 is pending, proposed effective
  Jan. 1, 2027; check the Pending Rules page.)

## 12. Appellate Division (limited civil, misdemeanor, infraction appeals)

Appeals from limited civil judgments and orders (including UD
judgments in limited cases) go to the **Appellate Division of the
Alameda Superior Court**, which sits in Dept. 1, René C. Davidson
Courthouse (per the 2026 directory). Appeals Unit: 1225 Fallon St.,
Room G-4, Oakland; (510) 891-6001. Local Title 8 adds: two extra
copies of every original brief (Rule 8.120); all motions go to the
Appellate Division presiding judge (Rule 8.140); sessions are not
reported unless a reporter is requested a week ahead (Rule 8.150);
missing opening brief leads to a Notice of Impending Dismissal (Rule
8.100). Represented parties must e-file appellate papers; self-
represented parties may mail, file in person, or e-file. Unlimited
civil appeals go to the Court of Appeal, First Appellate District.
**Use `ca-appeals` for deadlines, record designation, and briefing.**

## 13. ADA accommodations at court

- Request under **CRC 1.100** using Judicial Council form **MC-410**
  (Disability Accommodation Request), as far in advance as possible
  and **no fewer than five court days** before the date needed (the
  court may waive).
- Submit to **ADA_Request@alameda.courts.ca.gov** or voicemail
  (510) 891-6211. ADA Coordinator designated by General Directive
  2026-15; the court posts an ADA Grievance Procedure.
- Requests are confidential and decided by the court (CRC
  1.100(c)-(e)); a denial can be reviewed under CRC 1.100(g).
- For ADA / Unruh / FEHA claims as the subject of a lawsuit, use
  `ca-disability-rights`.

## 14. Self-help and other services

- **Self-Help Center**: (510) 272-1393 (phone Mon-Thu 2:00-4:00
  p.m.; LiveChat Mon-Thu 9:00 a.m.-noon). Drop-in suspended;
  screening for in-person or remote appointments. Dept. 501 at
  Hayward houses the Self-Help Center. Workshops for divorce, UD,
  small claims, restraining orders, and limited conservatorships.
  https://www.alameda.courts.ca.gov/self-help
- **Family Court Services** (child custody recommending counseling,
  Local Rule 5.75; Alameda is a "recommending" county): intake form
  and scheduling instructions at
  https://www.alameda.courts.ca.gov/divisions/family-law/family-court-services
- **ADR**: Local Rules 3.700-3.760; parties may choose any provider
  (Rule 3.710(a)); court mediator list on the eCourt portal ADR page.
- **Court reporters**: the court does not provide an official
  reporter in civil, family, or probate cases except as required by
  law (Rule 3.95, amended July 1, 2026). Arrange a private reporter
  if you need a record.
- **Fees**: statewide civil fee schedule plus an Alameda-specific
  schedule (eff. July 1, 2026) at
  https://www.alameda.courts.ca.gov/forms-filing/fee-and-bail-schedules.
  Fee waiver: FW-001 (clerk may approve per General Directive 2026-11).
- **Clerk phone lines**: Civil (direct calendar, complex,
  asbestos; also UD, small claims, civil restraining orders) (510)
  267-6911; Family (510) 267-6923; Probate (510) 647-4439; main
  (510) 891-6000.

## 15. Holidays

Alameda follows the statewide judicial holiday list (CCP 135; Gov.
Code 6700). The court's 2026-2027 calendar includes Lincoln's
Birthday, Native American Day, the day after Thanksgiving, March 31
(CCP 135, Cesar Chavez Day observed), and Juneteenth; 2027 lists
"Farmworkers Day" Fri. Apr. 9, 2027 and observes Christmas on Fri.
Dec. 24, 2027 and New Year's 2028 on Fri. Dec. 31, 2027. Use
`ca-deadlines` for arithmetic; confirm at
https://www.alameda.courts.ca.gov/general-information/holidays.

## 16. Pre-filing checklist (Alameda)

- [ ] Case number copied from portal / Notice of Assignment
      (`YYCV######` or legacy `RG`/`HG`)
- [ ] Rule 3.140 "ASSIGNED FOR ALL PURPOSES TO" block under the case
      number (direct calendar and complex cases)
- [ ] Hearing reserved (CRS reservation number on notice) or ex
      parte slot obtained from the courtroom
- [ ] CCP 1005(b) notice counted in court days (`ca-deadlines`)
- [ ] E-filed through an approved EFSP as searchable PDF (if
      represented); exhibits bookmarked
- [ ] Courtesy copy to the department by noon next court day (Rule
      3.30(c))
- [ ] Tentative checked; contest via portal by 4:00 p.m. court day
      before, with notice to all parties
- [ ] Remote vs. in-person appearance decided under Rule 1.90 (email
      department 5 court days ahead)
- [ ] UD: request for trial within 25 days of filing (Rule 3.620)
- [ ] ADA: MC-410 at least 5 court days ahead if needed
- [ ] Private court reporter arranged if a record matters (Rule 3.95)

## 17. References

- `references/alameda-courthouses.md` - all ten facilities,
  departments, hours, clerk phone lines, parking/transit
- `references/alameda-civil-procedures.md` - reservations,
  tentative rulings, e-filing, UD, small claims, appellate,
  ADA, self-help (step-by-step)
- `references/alameda-local-rules-summary.md` - quick index of the
  Local Rules (eff. July 1, 2026) most used in civil practice
- `../ca-law-references/references/court-rules/Alameda-Local-Rules.md`
  - verbatim excerpts of Title 1 / Title 3 / Title 8 civil rules

## Verify (last verified 2026-12-19)

- Court home: https://www.alameda.courts.ca.gov/
- Locations: https://www.alameda.courts.ca.gov/locations
- Civil division: https://www.alameda.courts.ca.gov/divisions/civil
- Rulings on motions / reservations:
  https://www.alameda.courts.ca.gov/divisions/civil/rulings-motions
- Tentative rulings:
  https://www.alameda.courts.ca.gov/divisions/civil/tentative-rulings
- Local Rules (eff. July 1, 2026):
  https://www.alameda.courts.ca.gov/general-information/local-rules-forms
- Pending rules: https://www.alameda.courts.ca.gov/general-information/local-rules/pending-rules
- Civil e-filing: https://www.alameda.courts.ca.gov/online-services/e-filing/civil-e-filing
- Approved EFSPs: https://www.alameda.courts.ca.gov/e-filing-service-providers
- eCourt Public Portal (account required): https://eportal.alameda.courts.ca.gov/
- Judicial directory: https://www.alameda.courts.ca.gov/general-information/judicial-directory-and-assignments
- Remote appearances: https://www.alameda.courts.ca.gov/general-information/remote-appearances
- ADA: https://www.alameda.courts.ca.gov/general-information/ada-accommodations
- Appeals: https://www.alameda.courts.ca.gov/general-information/appeals-and-exhibits
- Small claims: https://www.alameda.courts.ca.gov/divisions/small-claims
- Self-help: https://www.alameda.courts.ca.gov/self-help
- Holidays: https://www.alameda.courts.ca.gov/general-information/holidays

**NOT LEGAL ADVICE.** Generated content is a drafting aid; verify
against current rules and case law before filing.
