---
name: ca-disability-rights
description: >
  Use this skill for California disability-rights matters layered on
  the federal ADA, for claimants and for defendants such as small
  businesses facing access suits. Covers the Unruh Civil Rights Act
  (Civ. Code 51, 52; ADA violation is an Unruh violation; $4,000
  minimum), the Disabled Persons Act (Civ. Code 54-55; $1,000 minimum;
  election of remedies), construction-related accessibility claims
  (Civ. Code 55.3-55.57, CASp, stay and early evaluation conference,
  reduced damages; CCP 425.50 / 425.55 high-frequency litigants),
  FEHA employment and housing (Gov. Code 12926, 12940, 12955; CRD
  complaints and right-to-sue), Gov. Code 11135, court accommodations
  (CRC 1.100, MC-410), and Alameda County resources. Triggers include
  "ADA California", "Unruh Act", "Disabled Persons Act", "disability
  discrimination California", "reasonable accommodation", "FEHA
  disability", "CRD complaint", "accessibility lawsuit", "CASp",
  "construction-related accessibility claim", "service animal
  California", "court ADA accommodation MC-410".
version: 0.1.0
---

# California Disability Rights

> **NOT LEGAL ADVICE.** This skill produces drafting aids, checklists, and research pointers. It
> does not create an attorney-client relationship. Verify every deadline, dollar figure, form number,
> and citation against current law before relying on or filing anything. Items marked **[verify]** in
> the reference files were not confirmed against a primary source.

> **Federal corpora.** This skill composes with the federal ADA layer in the
> `claude-legal-federal-laws` dependency (its `ada-rights` skill and `references/ada-laws/`). If a
> federal file is missing or a dangling link (some install methods copy only this plugin's folder),
> read the same file from `claude-legal-federal-laws` via its `federal-law-references` skill; file
> names are identical.

This is the **subject-matter bundle** for California disability-rights law. It does not repeat federal
ADA law: Title I / II / III mechanics, the EEOC charge, DOJ complaints, and the federal definition of
disability live in `ada-rights`. This skill adds what California layers on top: damages, a broader
disability definition, the construction-related accessibility claim regime, the Civil Rights Department
(CRD), and local Alameda County pointers.

## Reference files

| File | Contents |
|---|---|
| [`references/remedies-sol-forum.md`](references/remedies-sol-forum.md) | Remedies comparison table (ADA vs. Unruh vs. DPA vs. FEHA vs. § 11135), limitations and CRD deadlines, state vs. federal forum (*Arroyo v. Rosas*, *Vo v. Choi*) |
| [`references/construction-accessibility-claims.md`](references/construction-accessibility-claims.md) | Claimant workflow; defense workflow for businesses (CASp, § 55.54 stay, DAL forms, reduced damages) |
| [`references/feha-employment-housing-government.md`](references/feha-employment-housing-government.md) | FEHA "limits" definition, § 12940(m)/(n), CRD process, housing accommodations and assistance animals, § 11135, Government Claims Act |
| [`references/court-accommodations-alameda.md`](references/court-accommodations-alameda.md) | CRC 1.100 / MC-410; Alameda Superior Court ADA contact; Oakland, Berkeley, and referral organizations |
| [`references/templates.md`](references/templates.md) | Fictional templates: employment and housing accommodation requests, business response to a demand letter, CRD intake checklist |

Verbatim statutes (in `ca-law-references`):

- `../ca-law-references/references/ca-statutes-debt/CivCode-Unruh-DPA.md`: Civ. Code §§ 51, 51.5, 52,
  54, 54.1, 54.2, 54.3, 55, 55.3, 55.31, 55.32, 55.51-55.57
- `../ca-law-references/references/ca-statutes-debt/CCP-Accessibility-Pleading.md`: CCP §§ 425.50, 425.55
- `../ca-law-references/references/ca-statutes-debt/GovCode-FEHA.md`: Gov. Code §§ 11135, 12926,
  12926.1, 12940, 12955, 12960, 12965

Quote from those files. Do not paraphrase a statute from memory.

## Step 1: Triage by setting

| Setting | California law | Federal layer | Go to |
|---|---|---|---|
| **Business open to the public** (store, restaurant, clinic, hotel, website of a business) | Unruh § 51 / § 52; DPA §§ 54-54.3; if a physical barrier, the construction-related accessibility regime (§§ 55.3-55.57, CCP § 425.50) | ADA Title III (injunction only for private plaintiffs) | `construction-accessibility-claims.md` |
| **Job** (applicant or employee) | FEHA, Gov. Code § 12940(a), (h), (k), (m), (n); 5+ employees | ADA Title I (15+ employees), EEOC | `feha-employment-housing-government.md` § 2 |
| **Housing** (rental, sale, HOA, lender) | FEHA § 12955; DPA § 54.1(b) (accommodations, modifications, service dogs) | Fair Housing Act | `feha-employment-housing-government.md` § 3; eviction defense: `ca-landlord-tenant` |
| **Government** (city, county, school, transit, state program) | Gov. Code § 11135; DPA § 54 (sidewalks, public buildings); Government Claims Act for damages | ADA Title II | `feha-employment-housing-government.md` § 4 |
| **Court** (party, witness, juror, lawyer) | CRC 1.100; form MC-410 | ADA Title II | `court-accommodations-alameda.md` § 1 |

Then ask: **claimant or respondent?** Respondents (employers, landlords, businesses) use the defense
workflows below. Both sides start with the deadline table.

## Step 2: Deadlines first

Calendar these before drafting anything (details and sources in `remedies-sol-forum.md` § 2; arithmetic
with `ca-deadlines`):

- CRD complaint: **1 year** for Unruh / DPA (Gov. Code § 12960(e)(1)); **3 years** for FEHA employment
  (§ 12960(e)(5)) and § 11135 (§ 12960(e)(3)).
- FEHA employment suit: **1 year from the right-to-sue notice** (§ 12965(c)(1)(D)).
- FEHA housing suit: **2 years** (Gov. Code § 12989.1(a)).
- Unruh / DPA civil action: limitations period **unsettled** (CCP § 335.1 vs. § 338(a)); plan on 2 years.
- Public-entity damages: Government Claims Act claim, 6 months for injury to person **[verify]**.
- Served with a complaint: **30 days** to respond, and the § 55.54 stay application must be filed no
  later than the first responsive pleading or appearance.

## Step 3: Remedies at a glance

| | ADA Title III | Unruh (§ 52(a)) | DPA (§ 54.3(a)) | FEHA |
|---|---|---|---|---|
| Damages | None (private) | Actual, up to 3x, **minimum $4,000** per offense | Actual, up to 3x, **minimum $1,000** per offense | Compensatory (and punitive, **[verify]**) |
| Intent needed? | No | Not for ADA-based claims (*Munson v. Del Taco* (2009) 46 Cal.4th 661) | No intent element in text | Depends on claim |
| Fees | Yes | Yes | Yes; § 55 injunction fees to **prevailing party** | Prevailing defendant only if frivolous (§ 12965(c)(6)) |
| Notes | | Cannot recover both § 52 and § 54.3 for the same act (§ 54.3(c)) | | Requires CRD right-to-sue |

For barrier claims, statutory damages are per **particular occasion**, not per violation, and require a
personal encounter or a statutory "deterrence" showing (§ 55.56(a)-(d), (f)).

## Step 4: Claimant workflows

### A. Business / public accommodation

1. Record each occasion: date, place, barrier, effect (difficulty, discomfort, embarrassment).
2. Send a factual request to the business (barrier removal or policy change). Template ideas:
   `ada-rights` Title III letter plus California citations (§§ 51(f), 54.1(d)).
3. If unresolved, choose a path: CRD complaint (within 1 year), state-court suit (verified complaint,
   CCP § 425.50), or federal ADA suit (`ca-cand-pro-se`; expect the court may decline the Unruh claim).
4. Elect Unruh or DPA damages before judgment.

### B. Employment

1. Send the accommodation request (`templates.md`, Template 1). Keep an interactive-process log.
2. Request a functional (not diagnostic) provider note if asked.
3. If denied, ignored, or followed by adverse action: CRD intake (Template 4) within 3 years; consider
   EEOC dual-filing (300 days, `ada-rights`).
4. After the right-to-sue notice, calendar 1 year and draft with `ca-first-30-days` / `ca-draft-*`.

### C. Housing

1. Send the accommodation / modification request (Template 2). For service dogs, no extra deposit
   (§ 54.2(a)); support animals are a reasonable-accommodation request (2 CCR § 12185).
2. If refused or retaliated against: CRD complaint or civil action within 2 years (§ 12989.1).
3. If an eviction notice follows: `ca-landlord-tenant` (retaliation, § 12955(f)).

### D. Government

1. Grievance to the entity's ADA coordinator (Oakland, Berkeley, and others in
   `court-accommodations-alameda.md` § 3).
2. CRD complaint under § 11135 within 3 years, and / or ADA Title II complaint (`ada-rights`).
3. Before suing for damages: Government Claims Act claim.

### E. Court accommodation

1. MC-410 to the court's ADA coordinator, at least 5 court days ahead (CRC 1.100(c)(3)); keep it out of
   the public file.
2. If denied: review within 10 days (CRC 1.100(g)). Writ drafting: `ca-appeals`.

## Step 5: Defense workflows

### A. Small business or landlord receiving an accessibility demand letter or complaint

Follow `construction-accessibility-claims.md` Part B. In short:

1. **Do not ignore it; do not fix before documenting.** Photograph and measure each alleged barrier.
2. Check the letter: State Bar number, DAL-001 advisory, no money demand (Civ. Code §§ 55.31-55.32).
3. Check the lease: commercial tenants may not control common areas.
4. Hire a CASp; correct within 30 days (small business, $2,000 minimum) or 60 days (CASp-inspected,
   $1,000 minimum) of service (§ 55.56(g)).
5. If served: file **DAL-005** (stay and early evaluation conference) with or before the response
   (§ 55.54(b)); qualifies if CASp-inspected, small business that corrects within 30 days, or sued by a
   high-frequency litigant.
6. Check the complaint for CCP § 425.50 defects: unverified (motion to strike), missing barrier / date /
   manner facts, missing high-frequency-litigant allegations or caption legend.
7. Put settlement offers in writing (§ 55.55; CCP § 998).
8. In federal court, raise § 1367(c)(4) early (*Arroyo*; *Vo*).
9. Respond with Template 3 (letter stage) or route to `ca-first-30-days` (complaint stage).

### B. Employer receiving an accommodation request or CRD complaint

1. Engage promptly and in good faith; document every step (§ 12940(n) is an independent claim).
2. Identify essential functions with the § 12926(f) evidence list; consider all § 12926(p) options,
   including reassignment to a vacant position.
3. Undue hardship is the employer's burden (§ 12940(m)(1); factors at § 12926(u)).
4. Do not retaliate for the request, granted or not (§ 12940(m)(2)).
5. CRD complaint: calendar response dates; consider CRD mediation.

### C. Landlord receiving a housing accommodation request

Evaluate under Civ. Code § 54.1(b)(3) and 2 CCR § 12176 et seq.; a support-animal request is evaluated
like any other accommodation (2 CCR § 12185). Respond in writing; propose alternatives rather than a
flat denial.

## Step 6: Forum selection

See `remedies-sol-forum.md` § 3. Summary:

- **State court** keeps Unruh / DPA damages and FEHA claims together; construction-related claims face
  CCP § 425.50 pleading and verification, and high-frequency litigants pay a $1,000 supplemental fee
  (Gov. Code § 70616.5).
- **Federal court (N.D. Cal.)** gives an ADA Title III injunction, but the Ninth Circuit permits district
  courts to decline supplemental jurisdiction over Unruh claims in this setting (*Arroyo v. Rosas*,
  19 F.4th 1202 (9th Cir. 2021); *Vo v. Choi*, 49 F.4th 1167 (9th Cir. 2022)). General Order 56
  procedure: `ca-cand-pro-se`.
- **CRD** is required for FEHA employment suits and optional for Unruh / DPA.

## Alameda County pointers

- Superior Court ADA requests: `https://www.alameda.courts.ca.gov/general-information/ada-accommodations`
  (contact details in `court-accommodations-alameda.md`, verify before use).
- Oakland ADA Programs Division; Berkeley Disability Compliance Program; Disability Rights California;
  DREDF (Berkeley); The Center for Independent Living (Berkeley): see
  `court-accommodations-alameda.md` §§ 3-4.
- Venue for Alameda County state-court filings, local rules, and e-filing: `ca-alameda`.

## Composition

| Need | Skill |
|---|---|
| Federal ADA titles, EEOC charge, DOJ complaint, ADA definitions | `ada-rights` (claude-legal-federal-laws) |
| Federal ADA text, 28 CFR 35/36, 2010 Standards | `federal-law-references` (claude-legal-federal-laws) |
| Case-law research (Ninth Circuit, California appellate) | `case-law-research` (claude-legal-federal-laws) |
| N.D. Cal. filing, General Order 56 ADA Title III procedure | `ca-cand-pro-se` |
| Eviction, unlawful detainer, retaliation defense | `ca-landlord-tenant` |
| Alameda Superior Court filing and local rules | `ca-alameda` |
| Answering a complaint (30 days), demurrer, motion to strike | `ca-first-30-days` |
| Deadline arithmetic | `ca-deadlines` |
| Writ review of a court accommodation denial; appeals | `ca-appeals` |
| Pleading format, declarations, motions | `ca-statewide-format`, `ca-draft-declaration`, `ca-draft-motion` |
| Citation checking | `ca-fact-check` |

## Verify before relying (last verified 2026-12-19)

Verified on that date against primary sources:

- All statute text in the three verbatim files (leginfo.legislature.ca.gov via scrape), plus Gov. Code
  §§ 70616.5 and 12989.1.
- CRC 1.100 (courts.ca.gov, 2026 rules).
- Judicial Council forms MC-410, DAL-001, DAL-005, DAL-010, DAL-012 exist with the titles given
  (selfhelp.courts.ca.gov).
- Case existence and citations: *Munson v. Del Taco, Inc.* (2009) 46 Cal.4th 661; *Arroyo v. Rosas*,
  19 F.4th 1202 (9th Cir. 2021); *Vo v. Choi*, 49 F.4th 1167 (9th Cir. 2022) (CourtListener).

Not verified (flagged **[verify]** in the reference files):

- Unruh / DPA civil limitations period (unsettled); *Gatto v. County of Sonoma* (2002) 98 Cal.App.4th 744
  holding.
- Gov. Code § 911.2 (claims), § 945.6, § 11139, § 12980 (housing CRD deadline), § 12989.2 (housing
  remedies), § 12945.2 (CFRA): not pulled.
- 2 CCR employment-regulation section range beyond §§ 11068-11069, and housing range beyond §§ 12176,
  12185.
- The verified answer form number under Civ. Code § 55.3(b)(2).
- Current DGS-adjusted small-business gross-receipts threshold under § 55.56(g)(2)(B).
- Local contact details (Alameda court ADA email and phone, Oakland, Berkeley, Alameda County ADA
  coordinator, Disability Rights California intake number).
- Merits of *Munson*, *Arroyo*, and *Vo* beyond the summaries given: read the opinions before quoting.
