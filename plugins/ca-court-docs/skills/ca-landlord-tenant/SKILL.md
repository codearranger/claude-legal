---
name: ca-landlord-tenant
description: >
  Use for California residential (and briefly commercial) landlord-tenant
  matters, for tenants or landlords: eviction / unlawful detainer
  defense or prosecution, 3-day / 30-day / 60-day / 90-day notices, Tenant
  Protection Act (AB 1482) just cause and rent cap, local rent control and
  just-cause ordinances, habitability, repair and deduct, retaliation,
  harassment, lockouts and utility shutoffs, security deposits, screening
  fees, landlord entry, DV lease termination, and eviction-record masking.
  Includes an Alameda County layer (Oakland RAP, Berkeley Rent Board, City
  of Alameda, Hayward, San Leandro, Fremont, Union City, Emeryville,
  unincorporated county). Triggers include "eviction", "unlawful
  detainer", "3-day notice", "notice to pay rent or quit", "security
  deposit", "rent increase", "just cause", "AB 1482", "Tenant Protection
  Act", "habitability", "repair and deduct", "Oakland rent", "Berkeley
  rent board", "Costa-Hawkins", "Ellis Act", "UD-105", "lockout".
version: 0.1.0
---

# California Landlord-Tenant (Subject-Matter Bundle)

> **NOT LEGAL ADVICE.** California landlord-tenant law changes
> every year (statewide bills take effect each January 1, and
> local rent boards publish new allowable increases every
> year). This skill is a drafting and issue-spotting aid. Verify
> every notice period, percentage, and ordinance section
> against the verbatim statute files and the official agency
> page before serving a notice or filing anything. Eviction
> deadlines are short and a missed answer deadline usually
> means a default judgment for possession.

This bundle plugs into the matter-neutral `ca-*` procedural
skills. It supplies the substantive landlord-tenant law; the
procedural skills supply formatting, discovery mechanics,
deadlines arithmetic, and filing.

## Primary sources (read these, not memory)

| Corpus | Path |
|---|---|
| Civil Code landlord-tenant (verbatim): §§ 789.3, 1940.2, 1941, 1941.1, 1942, 1942.4, 1942.5, 1946, 1946.1, 1946.2, 1946.7, 1947.12, 1950.5, 1950.6, 1954, 1954.52, 1954.53 | `../ca-law-references/references/ca-statutes-debt/CivCode-Landlord-Tenant.md` |
| Unlawful detainer (verbatim): CCP §§ 1159, 1161, 1161.1, 1161.2, 1162, 1167, 1170, 1170.5, 1170.7, 1171, 1174, 1179 | `../ca-law-references/references/ca-statutes-debt/CCP-Unlawful-Detainer.md` |
| UD supplement (verbatim): CCP §§ 715.020, 1161.3, 1174.2, 1174.21 | `../ca-law-references/references/ca-statutes-debt/CCP-Unlawful-Detainer-Supplement.md` |
| FEHA housing (Gov. Code § 12955) and Unruh / Disabled Persons Act (Civ. Code §§ 51, 54.1), maintained with `ca-disability-rights` | `../ca-law-references/references/ca-statutes-debt/GovCode-FEHA.md`, `CivCode-Unruh-DPA.md` |
| Notices and UD timeline | `references/notices-and-timelines.md` |
| Defenses and affirmative claims | `references/ud-defenses.md` |
| Alameda County local ordinances | `references/alameda-local-ordinances.md` |
| Judicial Council forms | `references/forms.md` |
| Synthetic example answer | `references/example-answer.md` |

Note: CCP § 1166 (complaint contents) shows "empty extraction"
in the UD file because leginfo serves more than one version of
that section; read it directly on leginfo before relying on it.

## Step 1: Triage

Answer these before drafting anything.

1. **Who is the user?** Tenant (defending or bringing a claim)
   or landlord (serving notice, filing UD, returning a deposit).
   Write for the side you represent; the defenses list doubles
   as a landlord's compliance checklist.
2. **Residential or commercial?** Most protections below are
   residential only. Commercial: CCP § 1161 notices still apply
   (§ 1161.1 allows a reasonable-estimate rent notice for
   commercial property), no AB 1482, no habitability warranty in
   the residential sense, contract terms control. Civ. Code
   § 1946.1 now gives a "qualified commercial tenant"
   (microenterprise, restaurant under 10 employees, nonprofit
   under 20 employees, with the required self-attestation) the
   30/60-day termination notice rules. Beyond that, flag
   commercial matters for counsel.
3. **Which regime governs the unit?** Work down this list:
   - **Local just-cause / rent ordinance?** If the city or county
     has one and the unit is covered, it governs just cause
     (Civ. Code § 1946.2(i)) and may impose a lower rent cap
     (§ 1947.12(d)(3)). Check `references/alameda-local-ordinances.md`
     or the city's rent program.
   - **Costa-Hawkins limits on local rent control** (Civ. Code
     §§ 1954.50-1954.535): local rent caps generally cannot reach
     units with a certificate of occupancy after February 1, 1995,
     single-family homes and condos (separately alienable), or
     vacancy rents. Local just-cause rules can still apply.
   - **AB 1482 / Tenant Protection Act** (Civ. Code §§ 1946.2 and
     1947.12): the statewide floor. Read the exemptions in
     § 1946.2(e) and § 1947.12(d). The most common: housing with
     a certificate of occupancy within the previous 15 years;
     separately alienable single-family homes and condos owned by
     a natural person (not a REIT, corporation, or LLC with a
     corporate member) **and** the tenant received the statutory
     exemption notice; owner-occupied duplex; owner-occupied
     single-family home renting no more than two units or
     bedrooms; deed-restricted affordable housing.
   - **Exempt from all of the above:** only the baseline Civil
     Code and CCP rules apply (§ 1946 / § 1946.1 notices, § 1161
     3-day notices, habitability, retaliation, deposits).
4. **Stage of the matter?** Pre-notice, notice served, UD
   summons served (count the response deadline now), judgment
   entered, writ posted, or post-move-out (deposit).
5. **Disability-related issue?** Reasonable-accommodation
   requests, service or support animals, and disability-based
   housing discrimination are covered in depth by the sibling
   `ca-disability-rights` skill. Here, raise them only as a UD
   defense or a FEHA counterclaim theory and cross-link.

## Step 2: Notices at a glance

Full table with citations and service rules is in
`references/notices-and-timelines.md`.

| Notice | Period | Source |
|---|---|---|
| Pay rent or quit | 3 days, excluding Saturdays, Sundays, and judicial holidays | CCP § 1161(2) |
| Perform covenant or quit (curable breach) | 3 days, same exclusions | CCP § 1161(3); Civ. Code § 1946.2(c) requires the cure opportunity first for AB 1482 units |
| Quit (nuisance, waste, unlawful use, unlawful assignment) | 3 days | CCP § 1161(4) |
| Terminate month-to-month, tenant under 1 year | 30 days | Civ. Code § 1946.1(c) |
| Terminate month-to-month, tenant 1 year or more | 60 days | Civ. Code § 1946.1(b) |
| Sale to owner-occupant buyer (conditions apply) | 30 days | Civ. Code § 1946.1(d) |
| Government-subsidized tenancy terminations | 90 days | Federal law and Civ. Code § 827 / Gov. Code rules for Section 8; verify |
| Tenant's own notice, month-to-month | 30 days (or the period of the tenancy) | Civ. Code §§ 1946, 1946.1(b) |
| DV / crime-victim termination by tenant | Liable for no more than 14 days' rent after notice | Civ. Code § 1946.7(e) |
| Rent increase | Per Civ. Code § 827 (30 days; 90 days for increases over 10%); verify current § 827 text | Civ. Code §§ 827, 1947.12(e) |
| Landlord entry | Reasonable written notice; 24 hours presumed reasonable; 6 days if mailed | Civ. Code § 1954(d) |

For AB 1482 units: the termination notice must state the just
cause (§ 1946.2(a)); a no-fault notice must offer one month's
rent relocation assistance (paid within 15 calendar days of
service) or a written last-month rent waiver (§ 1946.2(d)); and
"failure to comply with any provision" voids the notice
(§ 1946.2(g)). Local ordinances often add more: required
contents, filing a copy with the rent program, larger
relocation payments, and longer notice for protected tenants.

A landlord may not charge a fee for serving a notice
(Civ. Code §§ 1946(b), 1946.1(i)).

## Step 3: Unlawful detainer timeline

Details and per-step forms in `references/notices-and-timelines.md`.

1. **Notice served** (CCP § 1162 service methods). Wait out
   the full period. Filing before it expires is a defense.
2. **Complaint filed** (UD-100 plus, in many cases, UD-101 and
   any local cover sheet). The case is masked from public view
   under CCP § 1161.2 unless the landlord wins within 60 days.
3. **Summons served** (SUM-130). Optional Prejudgment Claim of
   Right to Possession (CP10.5) served under CCP § 415.46.
4. **Response due within 10 days, excluding Saturdays, Sundays,
   and judicial holidays** after service (CCP § 1167(a), as
   amended by AB 2347, Stats. 2024, ch. 512, eff. Jan. 1, 2025).
   Add 5 court days if service was by mail or in person through
   the Secretary of State's address confidentiality program
   (§ 1167(b)).
5. **Demurrer or motion to strike** hearing set 5 to 7 court
   days after filing the notice of motion (CCP § 1170(b)); oral
   opposition allowed (§ 1170(c)).
6. **Request to set trial** (UD-150). Trial within 20 days of
   the request (CCP § 1170.5(a)). Summary judgment on 5 days'
   notice (§ 1170.7). Jury trial available (§ 1171).
7. **Judgment** (UD-110 after trial; default judgment by clerk
   or court). Forfeiture of the lease only if the notice
   elected forfeiture (§ 1174(a)). Relief from forfeiture:
   CCP § 1179.
8. **Writ of possession**; the levying officer serves or posts
   it and removes occupants if they have not vacated **within
   five days** (CCP § 715.020(c)). The § 684.120 mail extension
   does not apply. Post-judgment occupant claims: CCP § 1174.3
   (CP10) unless CP10.5 was properly served.
9. **Post-judgment:** motion to vacate a default (CCP § 473(b)
   six-month window; § 473.5), stays, and appeal (limited civil
   UD appeals go to the superior court appellate division;
   see `ca-appeals`).

## Step 4: Defenses checklist (tenant) / compliance checklist (landlord)

Full analysis, elements, and evidence in `references/ud-defenses.md`.
On Judicial Council form UD-105 most of these are check-boxes in
item 3; each one checked needs supporting facts stated briefly.

- **Defective notice:** wrong period, wrong amount (a 3-day notice
  demanding more than the rent actually due, or including late
  fees, utilities, or other non-rent charges, is a common
  defect), missing payee name / address / phone / payment hours
  or account info (§ 1161(2)), improper service, filed before
  expiry, AB 1482 cause not stated, relocation offer missing,
  local-ordinance content missing.
- **Habitability** (Civ. Code §§ 1941, 1941.1; *Green v. Superior
  Court* (1974) 10 Cal.3d 616; CCP § 1174.2): in a nonpayment case
  the court sets the reasonable rental value and the tenant keeps
  possession by paying the reduced amount within 5 days of
  judgment.
- **Cited, unabated conditions** (Civ. Code § 1942.4): no rent
  demand or 3-day notice if an inspector's written notice has
  gone unabated 35 days; fees under CCP § 1174.21.
- **Retaliation** (Civ. Code § 1942.5): presumption window of 180
  days after protected activity; available once per 12 months
  under (a); (d) covers organizing and exercising legal rights;
  threats to report immigration status are retaliation (c), (e).
- **Discrimination** (FEHA, Gov. Code § 12955 et seq., including
  source of income; Unruh Act, Civ. Code § 51; federal FHA).
  Disability accommodation details: `ca-disability-rights`.
- **No just cause / AB 1482 noncompliance** (Civ. Code § 1946.2).
- **Local ordinance noncompliance:** unit not registered, notice
  not filed with the rent program, cause not allowed, relocation
  not paid (see the Alameda table).
- **Rent-cap overcharge** (Civ. Code § 1947.12(k); local
  ordinance overcharge remedies): rent demanded includes an
  unlawful increase, so the 3-day notice overstates rent due.
- **DV / abuse or violence** (CCP § 1161.3): complete defense if
  the eviction is based on abuse against the tenant and the
  perpetrator is not a tenant in residence of the same unit.
- **Waiver / acceptance of rent after notice; landlord's breach;
  tender refused; rent paid within the notice period.**
- **Self-help** (lockout, utility shutoff, property removal) is
  not a UD defense as such, but is an affirmative claim under
  Civ. Code § 789.3 and may support a cross-claim theory or a
  separate action.

Because a UD is a summary proceeding, claims that would defeat its
summary character (most tenant damages claims) generally cannot be
joined as cross-complaints (see *Vella v. Hudgins* (1977) 20 Cal.3d
251; verify current authority). File them as a separate civil or
small claims action and raise the same facts as defenses or offsets
in the answer.

## Step 5: Affirmative claims (tenant as plaintiff)

| Claim | Remedy | Source |
|---|---|---|
| Lockout / utility shutoff / property removal | Actual damages + up to $100 per day (minimum $250 per cause of action) + fees to prevailing party | Civ. Code § 789.3 |
| Harassment to force move-out | Civil penalty up to $2,000 per violation | Civ. Code § 1940.2 |
| Retaliation | Actual damages + punitive $100-$2,000 per act (fraud, oppression, malice) + fees | Civ. Code § 1942.5(h), (i) |
| Rent demanded with cited conditions unabated | Actual damages + $100-$5,000 + fees | Civ. Code § 1942.4(b) |
| Wrongful eviction under AB 1482 | Actual damages, discretionary fees, up to 3x if willful, punitive | Civ. Code § 1946.2(h) |
| Rent-cap overcharge | Injunction, overcharge damages, discretionary fees, up to 3x if willful; 3-year SOL | Civ. Code § 1947.12(k) |
| Deposit withheld in bad faith | Statutory damages up to twice the deposit + actual damages | Civ. Code § 1950.5(m) |
| DV termination rights violated | Actual damages + $100-$5,000 | Civ. Code § 1946.7(k) |
| Breach of habitability | Rent abatement, damages, injunction; small claims for smaller sums | Civ. Code §§ 1941-1942.4; common law |
| Local ordinance violations | Often treble damages, fees, and rent-board petitions | City ordinance; see Alameda table |

## Step 6: Security deposits and fees

- **Cap:** one month's rent for security collected on or after
  July 1, 2024 (Civ. Code § 1950.5(c)(1), (c)(6), AB 12). Small
  landlord exception: two months if the landlord is a natural
  person (or LLC of natural persons) owning no more than two
  residential rental properties with no more than four units
  total, unless the tenant is a service member (§ 1950.5(c)(5)).
- **Photos:** before or at move-in for tenancies beginning on or
  after July 1, 2025; at move-out and after repairs beginning
  April 1, 2025 (§ 1950.5(g)).
- **Initial pre-move-out inspection** on tenant request
  (§ 1950.5(f)).
- **Return:** itemized statement plus any refund within 21
  calendar days after the tenant vacates (§ 1950.5(h)(1)), with
  receipts and photos when deductions exceed $125
  (§ 1950.5(h)(2), (h)(4)). Return electronically if the tenant
  paid electronically, unless otherwise agreed (§ 1950.5(h)(1)(A)(ii)).
- **No "nonrefundable" deposits** (§ 1950.5(n)); small claims
  available (§ 1950.5(o)).
- **Screening fee:** capped at actual cost, not more than $30
  adjusted annually by CPI; receipt and copy of the credit
  report required (Civ. Code § 1950.6). Do not state a current
  CPI-adjusted dollar figure without a source.

## Step 7: Rent increases

- **AB 1482 cap:** in any 12-month period, the lower of 5% plus
  the percentage change in the cost of living, or 10%, measured
  from the lowest gross rent in the prior 12 months; at most two
  increments per 12 months (Civ. Code § 1947.12(a)). Alameda
  County uses the CPI-U for San Francisco-Oakland-Hayward
  (§ 1947.12(g)(1)(A)(iv)); the April-to-April change applies to
  increases effective on or after August 1 (§ 1947.12(g)(3)(B)).
  The City of Oakland's RAP page states the state cap as 6.3% for
  Aug. 1, 2025-July 31, 2026 and 8.8% from Aug. 1, 2026 (checked
  2026-12-19); confirm against the California Department of
  Justice or HCD guidance before relying on it.
- **Local caps** are usually lower and run on their own
  calendars. See `references/alameda-local-ordinances.md`.
- **Notice of increase:** Civ. Code § 827 (not in the verbatim
  file yet; read on leginfo).

## Step 8: Other recurring topics

- **Entry:** Civ. Code § 1954. Significant and intentional
  violations are harassment under § 1940.2(a)(4).
- **DV / crime-victim lease termination:** Civ. Code § 1946.7
  (documentation options, 180-day window, 14-day rent limit,
  no deposit forfeiture).
- **Eviction-record masking:** CCP § 1161.2 keeps UD records
  non-public unless the landlord obtains judgment within 60 days
  of filing (and in some other situations); settlements can
  stipulate to keep records masked. Read the full section.
- **Ellis Act** (Gov. Code § 7060 et seq.): owner withdrawal of
  all units from the rental market; local ordinances add notice,
  relocation, and re-rental controls. Withdrawal is also a
  no-fault cause under § 1946.2(b)(2)(B).
- **COVID-19 Tenant Relief Act (CCP § 1179.01 et seq.):**
  historical only. Its protections for rent that came due from
  March 1, 2020 through September 30, 2021 matter now only in
  older small-claims or civil collection suits for that rent;
  check the current text before citing it.
- **Habitability standards include stove and refrigerator** for
  leases entered into, amended, or extended on or after January
  1, 2026 (Civ. Code § 1941.1(a)(10)-(11), AB 628), with listed
  exceptions.

## Step 9: Forms

See `references/forms.md`. Core set: UD-100 (complaint), UD-101
(plaintiff's mandatory cover sheet and supplemental allegations),
SUM-130 (summons, eviction), CP10.5 (prejudgment claim of right
to possession), UD-105 (answer), UD-150 (request to set trial),
UD-110 (judgment), CP10 (post-judgment claim of right to
possession), EJ-130 (writ), MC-012 (memorandum of costs after
judgment), FW-001 / FW-003 (fee waiver). Always download the
current revision from the Judicial Council forms site.

## Alameda County layer

The Superior Court of California, County of Alameda hears UDs as
limited or unlimited civil cases; venue, e-filing, department
assignments, and local rules are in the sibling `ca-alameda`
skill. Local substantive rules are summarized in
`references/alameda-local-ordinances.md`:

| Jurisdiction | Program / ordinance (verify section numbers) | Snapshot (checked 2026-12-19) |
|---|---|---|
| Oakland | Rent Adjustment Program; Rent Adjustment Ordinance; Just Cause for Eviction Ordinance (Measure EE); Tenant Protection Ordinance | Allowable annual CPI increase 2.3% effective Aug. 1, 2026 (60% of CPI or 3%, whichever is lower); 0.8% for Aug. 1, 2025-July 31, 2026. Unit must be registered with RAP and the RAP notice attached to increases. |
| Berkeley | Rent Stabilization Board; Rent Stabilization and Eviction for Good Cause Ordinance | AGA for 2027 is 2.5% (65% of Bay Area CPI-U, July-June), effective January 1. |
| City of Alameda | Rent Program; AMC Chapter VI, Article XV (§ 6-58 series) | AGA 2.7% for Sept. 1, 2026-Aug. 31, 2027 (AMC § 6-58.60(B)). |
| Hayward | Residential Rent Stabilization and Tenant Protection Ordinance (RRSO) | Just cause, noticing, and source-of-income protections reach most units; rent limits reach about half. Cap percentage not verified on an official page. |
| San Leandro | Residential Rent Stabilization Ordinance (Ordinance 2026-001 per secondary sources) | Rent limits effective January 1, 2027; cap is 3% or 65% of CPI (city page wording); verify. |
| Fremont | Rent Review Program | Review / mediation of increases, not a hard cap. |
| Union City | Rent Review Ordinance (Ch. 5.55, eff. Oct. 2, 2017) and eviction-protection ordinance | Mediation of qualifying increases; just cause. |
| Emeryville | Residential Landlord and Tenant Relations Ordinance (2017); Eviction and Harassment Protection Ordinance (EMC Title 5, Ch. 40) | Just cause and harassment protections; verify any rent limits. |
| Unincorporated Alameda County | Just Cause for Eviction ordinance (effective March 6, 2025) and Rental Housing Dispute Resolution process | Just cause after 12 months; 2 months' rent relocation for no-fault; notices copied to the Community Development Agency; 90 days' notice for protected households. |

## Composition with other ca- skills

- `ca-alameda`: Alameda Superior Court venue, local rules,
  self-help center, e-filing for UDs filed there.
- `ca-first-30-days`: the general answer / demurrer framework;
  in a UD, use the 10-court-day clock above instead of 30 days.
- `ca-discovery`: UD discovery runs on shortened timelines
  (5-day response periods under the Discovery Act's UD
  provisions); verify before serving.
- `ca-deadlines`: court-day arithmetic for § 1161 and § 1167.
- `ca-post-judgment`: motions to vacate, stays, deposit and
  money-judgment enforcement.
- `ca-appeals`: appellate division appeals in limited civil UDs.
- `ca-disability-rights`: reasonable accommodation and FEHA /
  FHA disability claims.
- `ca-pro-se`, `ca-statewide-format`, `ca-draft-*`,
  `ca-quality-check`: drafting and filing mechanics.
- `ca-consumer-debt`: when a former landlord's assignee sues
  for unpaid rent as a debt collector (Rosenthal Act / FDCPA).

> **Federal corpora.** If federal law is needed (federal FHA,
> CARES Act 30-day notice for covered properties, HUD rules),
> the shared corpus lives in `claude-legal-federal-laws`; use the
> `federal-law-references` skill if the symlinked paths under
> `ca-law-references/references/` do not resolve.

## Verify

Last verified: **2026-12-19**.

- Verbatim Civil Code and CCP sections were pulled from
  leginfo.legislature.ca.gov on 2026-12-19, including the AB 1529
  (Stats. 2025, ch. 203) version of § 1946.2 and the AB 414
  (Stats. 2025, ch. 340) version of § 1950.5. §§ 1946.2 and 1947.12
  are repealed as of January 1, 2030 by their own terms.
- Local percentages change every year. Re-check the city page
  before using any figure in the Alameda table.
- Not yet in the verbatim corpus: Civ. Code § 827, § 1954.535,
  § 1962; CCP §§ 415.46, 1166, 1174.3, 1179.01 et seq.;
  Gov. Code § 7060 et seq.; Health & Saf. Code § 17920.3.
  (Gov. Code § 12955 and Civ. Code § 51 are in `GovCode-FEHA.md`
  and `CivCode-Unruh-DPA.md`.)
  Read them on leginfo before quoting.
- Form numbers and revision dates: check the Judicial Council
  forms page.

**NOT LEGAL ADVICE.** Generated content is a drafting aid; verify
against current rules and case law before filing.
