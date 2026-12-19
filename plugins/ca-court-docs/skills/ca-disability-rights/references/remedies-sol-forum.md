# Remedies, limitations periods, and forum selection (California disability rights)

> **NOT LEGAL ADVICE.** Drafting aid only. Every number below is quoted from the statute file
> it cites; re-read the verbatim text before relying on it. Items marked **[verify]** were not
> confirmed against a primary source when this file was written (last verified 2026-12-19).

Verbatim statute files (this plugin):

- `../../ca-law-references/references/ca-statutes-debt/CivCode-Unruh-DPA.md` (Civ. Code §§ 51-55.57)
- `../../ca-law-references/references/ca-statutes-debt/CCP-Accessibility-Pleading.md` (CCP §§ 425.50, 425.55)
- `../../ca-law-references/references/ca-statutes-debt/GovCode-FEHA.md` (Gov. Code §§ 11135, 12926-12965)

Federal ADA text lives in the `claude-legal-federal-laws` plugin (`references/ada-laws/`); route
federal-only questions to its `ada-rights` skill.

## 1. Remedies comparison

| Claim | Who can be sued | Money damages | Injunction | Fees | Key text |
|---|---|---|---|---|---|
| **ADA Title III** (private suit) | Private public accommodations | **None** for a private plaintiff | Yes | Yes | `ada-rights` skill (federal) |
| **ADA Title II** | State and local government | Compensatory (no punitive) per `ada-rights` | Yes | Yes | `ada-rights` skill (federal) |
| **Unruh Act**, Civ. Code § 51, remedy § 52(a) | "All business establishments of every kind whatsoever" (§ 51(b)) | Actual damages, up to 3x actual, **"in no case less than four thousand dollars ($4,000)"** per offense | Yes (§ 52(c) pattern-or-practice; equitable relief generally) | Yes, § 52(a) | § 51(f): ADA violation "shall also constitute a violation of this section" |
| **Disabled Persons Act (DPA)**, Civ. Code §§ 54, 54.1, 54.2, remedy § 54.3(a) | Public places, accommodations, conveyances, housing offered for rent (§ 54.1(a)-(b)) | Actual damages, up to 3x actual, **"in no case less than one thousand dollars ($1,000)"** per offense | Yes, § 55 (injunction) | Yes; § 55 awards fees to the **prevailing party** (two-way risk) | §§ 54(c), 54.1(d), 54.2(c): ADA violation also violates the DPA |
| **Election of remedies** | | § 54.3(c): no damages "pursuant to both this section and Section 52 for the same act or failure to act" | | | Plead both; elect before judgment |
| **Construction-related accessibility claim** (any of the above based on a physical barrier) | Places of public accommodation (§ 55.52(a)(1), (7)) | Statutory damages only if denied full and equal access **"on a particular occasion"** (§ 55.56(a)); per occasion, not per violation (§ 55.56(f)); reduced minimums $1,000 / $2,000 (§ 55.56(g)(1)-(2)) | Unaffected (§ 55.56(h)) | Court may consider rejected written settlement offers (§ 55.55) | §§ 55.51-55.57 |
| **FEHA employment**, Gov. Code § 12940(a), (k), (m), (n) | Employers of 5+ (§ 12926(d)); harassment: 1+ (§ 12940(j)(4)(A)) | Compensatory and punitive available in a civil action **[verify remedies scope; not in the pulled sections]** | Yes | Prevailing party, but prevailing defendant only if action "frivolous, unreasonable, or groundless" (§ 12965(c)(6)) | CRD right-to-sue required |
| **FEHA housing**, Gov. Code § 12955 | Owners, lenders, real-estate businesses, land-use actors | Actual and punitive **[verify, Gov. Code § 12989.2; not pulled]** | Yes | **[verify]** | Civil action may be filed whether or not a CRD complaint was filed (§ 12989.1(b), quoted below) |
| **Gov. Code § 11135** (state-run or state-funded programs) | State agencies and any program receiving state financial assistance | **[verify]**: private right of action is by Gov. Code § 11139 (not pulled) | Yes | **[verify]** | § 11135(b): must meet ADA Title II, or stronger state law |

### Unruh: no intent requirement for ADA-based claims

*Munson v. Del Taco, Inc.* (2009) 46 Cal.4th 661 (Cal. Supreme Ct., No. S162818, filed June 11, 2009;
existence and citation verified on CourtListener 2026-12-19) held that a plaintiff seeking Unruh
damages for a violation of the ADA under § 51(f) need not prove intentional discrimination. Read the
opinion before quoting it; for non-ADA Unruh theories, intent remains relevant.

### Statutory damages in construction-related accessibility claims (Civ. Code § 55.56)

- **Particular occasion**: damages "only if a violation or violations ... denied the plaintiff full and
  equal access to the place of public accommodation on a particular occasion" (§ 55.56(a)).
- **Personal encounter or deterrence** (§ 55.56(b)). Encounter counts if the plaintiff "experienced
  difficulty, discomfort, or embarrassment" (§ 55.56(c)).
- **Deterrence** requires both (1) "actual knowledge of a violation ... that prevented or reasonably
  dissuaded the plaintiff from accessing a place ... that the plaintiff intended to use on a particular
  occasion" and (2) the violation "would have actually denied the plaintiff full and equal access"
  (§ 55.56(d)).
- **Technical-violation presumption** for a small business that corrects within 15 days (signage,
  striping color, faded paint, etc.): § 55.56(e).
- **$1,000 minimum** if corrected within 60 days of service and the site was CASp-inspected / meets
  applicable standards, or approved by a CASp building inspector (§ 55.56(g)(1)).
- **$2,000 minimum** if corrected within 30 days of service **and** the defendant is a small business
  (25 or fewer employees on average over 3 years, average annual gross receipts under $3,500,000 as
  adjusted by DGS) (§ 55.56(g)(2)). Check the DGS-adjusted figure **[verify current amount at dgs.ca.gov]**.
- **120-day CASp safe harbor** for businesses of 50 or fewer employees inspected **before** any claim
  or demand letter (§ 55.56(g)(3)-(5)).
- None of the reductions apply to intentional violations (§ 55.56(g)(6)); actual and treble actual
  damages unaffected (§ 55.56(g)(7)).
- Note a cross-reference quirk: the § 55.54(a) advisory text and § 55.54(b)(2)(C) refer to "subdivision (f)
  of Section 55.56" for the small-business reduction, but in the current § 55.56 that reduction sits in
  subdivision (g)(2). Quote the statute accurately and cite (g)(2) for the operative rule.

## 2. Limitations and administrative deadlines

| Track | Deadline | Source |
|---|---|---|
| **CRD complaint, Unruh / DPA** (Civ. Code §§ 51, 51.5, 51.7, 54, 54.1, 54.2) | **1 year** from the unlawful practice | Gov. Code § 12960(e)(1) |
| **CRD complaint, Gov. Code § 11135** | **3 years** | Gov. Code § 12960(e)(3) |
| **CRD complaint, FEHA employment** (Art. 1, § 12940 et seq.) | **3 years** | Gov. Code § 12960(e)(5) |
| Delayed-discovery extension | up to 90 days after the deadline if facts first learned in that window | Gov. Code § 12960(e)(6)(A) |
| Tolling of civil-action SOL while CRD complaint pending | until CRD sues, or 1 year after closure notice | Gov. Code § 12960(f) |
| **FEHA employment civil action** | **1 year from the right-to-sue notice** | Gov. Code § 12965(c)(1)(D) |
| CRD must issue right-to-sue (individual employment complaint) | on request after 150 days, or not later than 1 year after filing | Gov. Code § 12965(c)(1)(A) |
| EEOC dual-filing tolling | later of federal right-to-sue period or 1 year | Gov. Code § 12965(e), (f) |
| **CRD complaint, FEHA housing** | **[verify] 1 year**, Gov. Code § 12980 (not pulled) | Gov. Code § 12980 |
| **FEHA housing civil action** | "not later than two years after the occurrence or the termination of an alleged discriminatory housing practice"; time a CRD administrative proceeding is pending is excluded | Gov. Code § 12989.1(a) (verified on leginfo 2026-12-19) |
| **Unruh / DPA civil action** | **Unsettled.** California and federal courts have applied different periods to Unruh and DPA damages claims (for example, the 2-year personal-injury period of CCP § 335.1 and the 3-year statutory-liability period of CCP § 338(a)). *Gatto v. County of Sonoma* (2002) 98 Cal.App.4th 744 is commonly cited on this question **[verify holding before citing]**. Plan conservatively: file suit within 2 years of the particular occasion and file any CRD complaint within 1 year. | CCP §§ 335.1, 338 (`CCP-SOL.md`) |
| **Damages claim against a public entity** (city, county, transit district, school district, state) | Present a written claim under the Government Claims Act before suing; claims "relating to a cause of action for death or for injury to person" within **6 months** of accrual **[verify text of Gov. Code § 911.2; not pulled]**. Claims for injunctive relief only are generally not subject to claim presentation **[verify]**. | Gov. Code § 911.2 et seq. |
| **EEOC charge (ADA Title I)** | 300 days in California (dual-filing state) | `ada-rights` skill |

## 3. Forum selection

### State court (Superior Court)

- Unruh, DPA, FEHA, and § 11135 claims are all state-law claims; the Superior Court has jurisdiction
  (FEHA venue: Gov. Code § 12965(c)(3)).
- Construction-related accessibility complaints must meet **CCP § 425.50**: plain-language description
  of each barrier, how it denied access or deterred, and the date of each occasion (§ 425.50(a)(1)-(3));
  the complaint **must be verified** or it is subject to a motion to strike (§ 425.50(b)(1)).
- **High-frequency litigants** (10+ construction-related accessibility complaints in the prior 12 months;
  or an attorney who represented 10+ high-frequency litigant plaintiffs in actions resolved in that window,
  with exclusions) (CCP § 425.55(b)) must plead the number of prior complaints, why they were in the area,
  and why they wanted to use the business (§ 425.50(a)(4)), caption the complaint "ACTION SUBJECT TO THE
  SUPPLEMENTAL FEE IN GOVERNMENT CODE SECTION 70616.5" (§ 425.50(b)(2)), and pay a **$1,000**
  supplemental fee (Gov. Code § 70616.5(b), verified on leginfo 2026-12-19). Qualified legal services
  projects are exempt (CCP § 425.55(b)(3)).
- A business served by a high-frequency litigant may request the **§ 55.54 stay and early evaluation
  conference** (§ 55.54(b)(2)(D)).
- Unlimited vs. limited civil depends on the amount in controversy; injunctive relief in a limited case
  has constraints. Route to `ca-first-30-days` / `ca-statewide-format`.
- In Alameda County, see the `ca-alameda` skill for filing, e-filing, and department assignment.

### Federal court (N.D. Cal. for Alameda County)

- An ADA Title III claim gives federal-question jurisdiction; the Unruh claim rides on **supplemental
  jurisdiction** (28 U.S.C. § 1367).
- *Arroyo v. Rosas*, 19 F.4th 1202 (9th Cir. 2021) (No. 19-55974, filed Dec. 10, 2021; verified on
  CourtListener): the Ninth Circuit recognized that California's heightened requirements for
  construction-related accessibility claims can be "exceptional circumstances" under § 1367(c)(4) that
  justify declining supplemental jurisdiction over the Unruh claim, but held the district court abused its
  discretion by declining only after the ADA claim had been resolved on summary judgment. Read the
  opinion for the exact standard.
- *Vo v. Choi*, 49 F.4th 1167 (9th Cir. 2022) (No. 20-55737, filed Sept. 21, 2022; verified on
  CourtListener): affirmed a district court's early-stage decision declining supplemental jurisdiction over
  an Unruh claim, citing the "distinctive configuration of California-law rules" (quoted from the
  partial dissent's summary of the majority holding; confirm against the majority opinion before quoting).
- Practical effect: a federal ADA + Unruh complaint by a high-frequency litigant is likely to lose the Unruh
  claim at the outset, leaving injunctive relief only. A defendant can raise § 1367(c)(4) early.
- Federal ADA Title III cases in N.D. Cal. follow General Order 56 procedure; see the `ca-cand-pro-se`
  skill. Do not restate General Order 56 here.

### Administrative (CRD)

- The CRD accepts complaints for Unruh, DPA, § 11135, FEHA employment, and FEHA housing (Civ. Code
  §§ 52(f), 54.3(b); Gov. Code § 12960). For FEHA **employment**, a CRD right-to-sue notice is a prerequisite to suit
  (Gov. Code § 12965(c)). For Unruh and DPA, the CRD route is optional (§ 52(f): "may also file").
