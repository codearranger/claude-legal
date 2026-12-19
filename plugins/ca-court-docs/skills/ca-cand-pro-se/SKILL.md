---
name: ca-cand-pro-se
description: >
  Use when a self-represented litigant is filing, defending, removing, or
  appealing a civil case in FEDERAL court for Alameda County and the Bay
  Area: the U.S. District Court for the Northern District of California
  (N.D. Cal. / CAND; Oakland and San Francisco divisions) and the Ninth
  Circuit. Triggers: "federal court Oakland", "Northern District of
  California", "N.D. Cal.", "CAND", "Dellums federal building", "Ninth
  Circuit", "appeal to the Ninth Circuit", "federal civil rights lawsuit
  California", "section 1983", "ADA lawsuit federal court", "General Order
  56", "remove to federal court", "motion to remand", "federal in forma
  pauperis", "Legal Help Center", "certiorari". CRITICAL: the FRCP, FRAP,
  and N.D. Cal. Civil Local Rules govern, NOT CRC 2.100-2.119 or the CCP;
  do not apply ca-statewide-format or ca-deadlines here. Covers forum
  triage, Civil L.R. 3-2 assignment, IFP / section 1915 screening, service,
  ECF, Civil L.R. 7 motions (35/14/7 days), GO 56, ADR, Ninth Circuit
  appeals, and cert timing.
version: 0.1.0
---

# N.D. California Federal Court + Ninth Circuit: Pro Se (CAND)

> **NOT LEGAL ADVICE.** This skill produces drafting aids and procedural information drawn
> from the courts' own public guidance. It is not legal advice and does not create an
> attorney-client relationship. Under Civil L.R. 3-9(a) a pro se party "is bound by the
> Federal Rules, as well as by all applicable local rules," and sanctions up to dismissal or
> default are possible. Verify every rule, deadline, and fee against the current FRCP, FRAP,
> N.D. Cal. Civil Local Rules, Ninth Circuit Rules, and the court websites before filing.

## This is federal court: a different rule universe from the rest of this plugin

Everything else in `ca-court-docs` is California **state** practice (CRC, CCP, Judicial
Council forms, Alameda Superior Court via `ca-alameda`). This skill covers:

- **U.S. District Court, Northern District of California (N.D. Cal. / CAND).** Governed by the
  **Federal Rules of Civil Procedure (FRCP)**, the **Civil Local Rules (Civil L.R.)** (current
  PDF footer: "Effective October 2, 2026"), the **ADR Local Rules**, the court's **General
  Orders**, and each judge's **Standing Orders** (`cand.uscourts.gov/judges/standing-orders`).
- **U.S. Court of Appeals for the Ninth Circuit.** Governed by the **Federal Rules of Appellate
  Procedure (FRAP)** and the **Ninth Circuit Rules** (Circuit Rules).
- **U.S. Supreme Court** certiorari, pointer only.

Do NOT apply CRC 2.100-2.119 formatting, Judicial Council forms, CCP § 12 time computation, or
California court holidays to a federal filing. Time is computed under **FRCP 6(a)** /
**FRAP 26(a)** using **federal** legal holidays. Detail lives in the references:

- [`references/cand-pro-se-guide.md`](references/cand-pro-se-guide.md): forum triage, opening a
  case, IFP, service, ECF, magistrate consent, Legal Help Centers.
- [`references/cand-local-rules-summary.md`](references/cand-local-rules-summary.md): verified
  Civil L.R. highlights (format, motions, discovery, CMC/ADR) plus General Order 56.
- [`references/ninth-circuit-appeals.md`](references/ninth-circuit-appeals.md): notice of
  appeal, fees, IFP, informal brief, ACMS, rehearing, certiorari.
- [`references/cand-forms-and-resources.md`](references/cand-forms-and-resources.md): form
  catalog, addresses, phone numbers, URLs.

## Step 0: Is federal court the right forum?

Federal courts have **limited jurisdiction**. Triage before drafting anything.

| Situation | Forum |
|---|---|
| Claim arises under federal law: 42 U.S.C. § 1983 (constitutional violations by state/local officials), ADA Titles I/II/III, Fair Housing Act, FDCPA, FCRA, FLSA, Title VII | Federal question, 28 U.S.C. § 1331. N.D. Cal. likely proper (state court is usually also available: concurrent jurisdiction) |
| United States or a federal agency is a party (SSA, VA, IRS, USPS) | Federal, usually required |
| Citizens of different states AND more than $75,000 in controversy | Diversity, 28 U.S.C. § 1332(a). Possible |
| Unlawful detainer (eviction), divorce/custody, probate, small claims, state-law-only disputes between Californians | **State court.** Route to `ca-alameda`, `ca-landlord-tenant`, `ca-pro-se` |

**Unlawful detainer removal trap.** A federal defense (for example, an FHA or due-process
argument) does not create federal-question jurisdiction over a state-law eviction complaint.
UD cases removed to N.D. Cal. on that theory are routinely remanded, and 28 U.S.C. § 1447(c)
allows the court to order payment of the other side's costs and fees caused by removal. Do not
use removal to delay an eviction; raise defenses in the UD case (`ca-landlord-tenant`) or bring
a separate affirmative federal suit if a real federal claim exists.

**Removal and remand basics** (defendant sued in Alameda Superior Court): notice of removal
within **30 days** after receipt of the initial pleading (28 U.S.C. § 1446(b)(1)); all
properly joined and served defendants must join or consent (§ 1446(b)(2)(A)); file a copy in
state court promptly (§ 1446(d)); diversity removal is barred if any properly joined and
served defendant is a California citizen (§ 1441(b)(2)) and generally capped at one year after
commencement (§ 1446(c)(1)). A motion to remand on any ground other than lack of subject-matter
jurisdiction must be made within **30 days** after the notice of removal is filed
(§ 1447(c)). On removal, the Court issues the Order Setting Initial CMC to the removing party,
who must serve it (Civil L.R. 16-2(b)).

**Screen also for:** the statute of limitations (for example § 1983 in California borrows the
2-year personal-injury period, CCP § 335.1; FDCPA 1 year, 15 U.S.C. § 1692k(d); FCRA 2 years
from discovery / 5 years, § 1681p; FHA 2 years, 42 U.S.C. § 3613(a)(1)(A); ADA Title I requires
an EEOC charge and suit within 90 days of the right-to-sue notice), FRCP 11(b) sanctions, and
cost-shifting (FRCP 54(d); Civil L.R. 54). Use `case-law-research` for limitations and
jurisdiction case law; never cite a case from memory.

## Division and courthouse (Civil L.R. 3-2)

- A civil action "arises" in the county where a substantial part of the events or omissions
  occurred or the property sits (Civil L.R. 3-2(c)). Actions arising in **Alameda, Contra Costa,
  Marin, Napa, San Francisco, San Mateo, or Sonoma** are assigned to the **San Francisco or
  Oakland Division** (Civil L.R. 3-2(d)); the Clerk assigns under **General Order 44**
  (Assignment Plan). An Alameda County case may land with a judge in either courthouse.
- Every complaint needs separate paragraphs titled **"Jurisdiction"** and **"Divisional
  Assignment"** (Civil L.R. 3-5).
- **Oakland:** Ronald V. Dellums Federal Building & U.S. Courthouse, 1301 Clay Street, Clerk's
  Office Suite 400 S, Oakland, CA 94612. **San Francisco:** Phillip Burton Federal Building,
  450 Golden Gate Avenue, 16th floor, San Francisco, CA 94102. Court phone (833) 635-3372;
  front desk 9:00 a.m.-4:00 p.m. A pro se complaint may be filed at any Clerk's Office except
  Eureka-McKinleyville (Civil L.R. 3-2(b)).

## Filing steps (new case)

1. **Get free help first.** The court's Legal Help Centers (run by the Justice & Diversity
   Center of the Bar Association of San Francisco for SF and Oakland): Oakland, 1301 Clay St.,
   4th Floor, Room 470S, Mondays and Wednesdays 9-5; SF, 450 Golden Gate, 15th Floor, Room 2796,
   Thursdays 9-5:30; appointments `fedpro@sfbar.org` / 415-782-8982 (Zoom/phone available; not
   available to incarcerated litigants in SF/Oakland). Read the court's **Pro Se Handbook**.
2. **Draft the complaint.** Use the Legal Help Center "Complaint (packet)" or a national form
   (Pro Se 1 general civil; Pro Se 7 employment discrimination; Pro Se 15 civil rights
   non-prisoner) or the CAND employment-discrimination complaint. Include the Civil L.R. 3-5
   paragraphs, a jury demand if wanted (see below), and FRCP 5.2 redactions.
3. **Civil cover sheet.** Pro se plaintiffs (except prisoners) must file the court's cover
   sheet (form **CAND-44**) with the complaint (Civil L.R. 3-2(a)).
4. **Fee or IFP.** Civil filing fee **$411.00** ($350 + $61 administrative fee; fee schedule
   effective December 1, 2026). The Pro Se Handbook's "$402" figure is stale. Or file an **Ex
   Parte Motion to Proceed In Forma Pauperis** with the complaint: a request, the court's
   non-prisoner IFP application (declaration under penalty of perjury), and a proposed order
   (Civil L.R. 3-10). IFP complaints are screened under **28 U.S.C. § 1915(e)(2)(B)** and must
   be dismissed if frivolous or malicious, failing to state a claim, or seeking money from an
   immune defendant; expect an order and often leave to amend.
5. **File on paper.** Pro se case-initiating documents must be filed manually (Civil L.R.
   5-1(b)): in person, by mail, or by drop box (check the location page for drop-box hours).
   Bring the signed original plus copies (the Handbook asks for a copy marked "CHAMBERS";
   check the assigned judge's standing order for current chambers-copy rules).
6. **After filing:** you receive the case number with judge initials, the **Order Setting
   Initial Case Management Conference and ADR Deadlines** (Civil L.R. 16-2(a)), and
   magistrate-judge notices. Plaintiff must serve the order and the Civil L.R. 4-2
   supplementary materials with the summons and complaint.
7. **Optional e-filing.** Once the case exists, a pro se party may register for ECF without a
   judge's permission (policy effective May 1, 2020): PACER account, then "Non-Attorney E-File
   Registration", court "California Northern District Court", role "Party", enter the case
   number. ECF Help Desk `ecfhelpdesk@cand.uscourts.gov`, (866) 638-7829. E-filing deadline is
   midnight; paper filings are due by Clerk's Office close.

**Magistrate judge consent (28 U.S.C. § 636(c); FRCP 73; Civil L.R. 73-1).** Many cases are
initially assigned to a magistrate judge; each party must file the consent/declination form by
the deadline set. Declining has no penalty; it sends the case to a district judge. Eureka
cases go only to the Eureka magistrate judge and require consent (Civil L.R. 3-2(g)).

## Service (FRCP 4)

- Serve every defendant within **90 days** after filing the complaint (FRCP 4(m)); a non-party
  adult serves, never the plaintiff. Serve summons (AO 440), complaint, the Order Setting
  Initial CMC, and Civil L.R. 4-2 materials.
- IFP plaintiffs: officers of the court serve (28 U.S.C. § 1915(d); FRCP 4(c)(3)), typically
  after screening and an order directing service.
- **Waiver** (FRCP 4(d), AO 398/399) gives the defendant 60 days to answer; otherwise answer is
  due 21 days after service (FRCP 12(a)(1)(A)(i)). United States/agencies: FRCP 4(i); 60 days
  to answer (FRCP 12(a)(2)).
- File proof of service (FRCP 4(l)). Keep your address current or face dismissal (Civil
  L.R. 3-11: dismissal possible if mail is returned and no new address within 60 days).

## Deadlines at a glance (verify each against the current rule)

| Event | Deadline | Source |
|---|---|---|
| Notice of removal | 30 days from receipt of initial pleading | 28 U.S.C. § 1446(b)(1) |
| Motion to remand (non-jurisdictional defect) | 30 days after notice of removal filed | 28 U.S.C. § 1447(c) |
| Serve defendants | 90 days after complaint filed | FRCP 4(m) |
| Answer / Rule 12 motion | 21 days after service (60 if waiver; 60 for U.S.) | FRCP 12(a) |
| Jury demand | Within 14 days after service of last pleading on the issue | FRCP 38(b) |
| Motion hearing date | Noticed not less than **35 days** after filing | Civil L.R. 7-2(a) |
| Opposition | Not more than **14 days** after motion filed | Civil L.R. 7-3(a) |
| Reply | Not more than **7 days** after opposition due | Civil L.R. 7-3(c) |
| Administrative motion opposition | 4 days after filing | Civil L.R. 7-11(b) |
| ADR Certification | Per CMC order (presumptively 21 days before initial CMC) | Civil L.R. 16-8(b) |
| Request to appear remotely at CMC | At least 7 days before CMC (or per standing order) | Civil L.R. 16-10(a) |
| Discovery motions | No later than 7 days after the applicable discovery cut-off | Civil L.R. 37-3 |
| Objection to magistrate judge non-dispositive order | 14 days (FRCP 72(a)); motion deemed denied if no order within 14 days of filing | FRCP 72(a); Civil L.R. 72-2(d) |
| Rule 59(e) motion | 28 days after judgment | FRCP 59(e) |
| Notice of appeal | 30 days after judgment; 60 if U.S. party | FRAP 4(a)(1) |
| Cert petition | 90 days after judgment or denial of rehearing | Sup. Ct. R. 13 |

**FRCP 6(d) does NOT add 3 days** to the Civil L.R. 7-2 / 7-3 motion deadlines; the local rules
say so expressly because those deadlines run from filing, not service.

## Paper format (Civil L.R. 3-4): the federal counterpart to CRC 2.100

- Upper-left block on page 1: name, address, telephone, **email**, and status ("Plaintiff, pro
  se"). Court title (with division), case title, case number **followed by the judge's
  initials**, and document title start on **line 8**.
- 8½ x 11 white paper **with numbered lines**; one side; double-spaced; **no more than 28 lines
  per page**; standard proportional font (Times New Roman or Century Schoolbook) **12-point or
  larger**; no more than 10 characters per inch (unless a standing order says otherwise).
- **Footer on every page** with the document title (and, once assigned, the case number).
- Jury demand: at the end of the pleading AND "DEMAND FOR JURY TRIAL" right after the title in
  the caption (Civil L.R. 3-6). Checking the cover-sheet box alone is not enough.
- Citations per Civil L.R. 3-4(d) (U.S.C. parallel cites; official/regional reporters).
- The Legal Help Center "Pleading Paper (template)" and "Caption Page (template)" meet these
  requirements; prefer them.

## Motion practice (Civil L.R. 7)

- **Regular noticed motion** (Civil L.R. 7-2): one document, **25 pages max**, with the hearing
  date/time on page 1 under the case number; first paragraph = notice; second = concise relief
  requested; then points and authorities (statement of issues, facts, argument; TOC/TOA if over
  10 pages, Civil L.R. 7-4). Attach declarations (facts only, Civil L.R. 7-5) and a proposed
  order. Check the judge's calendar/standing order for available hearing days. Reply limit 15
  pages; no sur-replies without leave except a 5-page Objection to Reply Evidence (7-3(d)).
- **Not opposing?** File a Statement of Nonopposition by the opposition deadline (7-3(b)).
- **Administrative motions** (Civil L.R. 7-11): 5 pages, proposed order, plus stipulation or a
  declaration explaining why none; for page extensions, sealing, and similar.
- **Reconsideration** of interlocutory orders requires **leave first** (Civil L.R. 7-9).
- **Summary judgment:** noticed under 7-2/7-3; **no separate statement of undisputed facts
  unless the judge orders one** (Civil L.R. 56-2), the opposite of California CCP § 437c.
- **TROs / preliminary injunctions:** Civil L.R. 65-1 / 65-2.
- **Sealing:** Civil L.R. 79-5. **Stalled motion:** after 120 days under submission a party
  may file a notice (Civil L.R. 7-13).
- **AI tools:** the court's "Using AI Tools in Your Case" page allows AI use but the filer is
  responsible under FRCP 11; some judges require disclosure, so read the standing order.

## Case management, ADR, and discovery

- **Initial CMC** under Civil L.R. 16; parties must confer under FRCP 26(f) and file a case
  management statement per the **Standing Order for All Judges** (pro se parties may file
  separate statements, Civil L.R. 16-9(a)). The Legal Help Center has a CMC Statement packet.
- **ADR Multi-Option Program** (ADR L.R. 3): most cases are assigned at filing and presumptively
  must do one process: **Early Neutral Evaluation, Mediation, or a Magistrate Judge Settlement
  Conference** (or private ADR with permission). File the **ADR Certification** (Civil L.R.
  16-8(b)). Under the Fourth Amended Notice (April 20, 2026), ENE and mediation sessions are
  by videoconference unless all participants agree to in-person.
- **Discovery:** FRCP 26-37 (initial disclosures FRCP 26(a)(1); 25-interrogatory cap FRCP
  33(a)(1); 10 depositions / 7 hours FRCP 30). N.D. Cal. adds: confer on deposition scheduling
  (30-1); responses must restate each request in full (33-1, 34-1, 36-1); meet and confer before
  any discovery motion (37-1); a motion to compel must quote each request and response and show
  proportionality (37-2); many judges route discovery disputes through joint letters per their
  standing orders. Compose with `ca-discovery` for drafting mechanics only, applying FRCP
  numbers and limits, not CCP § 2030 rules.

## General Order 56: ADA Title II/III access cases

GO 56 (last amended **January 1, 2020**) applies to any action asserting denial of access under
**ADA Title II or III** (it also expressly covers websites and mobile apps). Key steps:

1. **Service** promptly; if not done in 60 days, seek more time by Civil L.R. 7-11 motion.
2. **Stay:** all discovery, motions (except Rule 12(b) and pro hac vice), and other
   proceedings are **stayed** unless the judge orders otherwise.
3. **Initial disclosures** due **7 days before the joint site inspection** (plaintiff lists
   every visit date and barrier; defendant discloses construction/alteration history and
   readily-achievable defenses).
4. **Joint site inspection** within **60 days after service** of the complaint.
5. **In-person settlement meeting** no later than **35 days after the inspection** (Fourth
   Amended Notice permits videoconference; never phone or email).
6. Within **42 days** of the inspection or meeting, file **Notice of Settlement** or **Notice of
   Need for Mediation and Certification of Counsel**; mediation follows (within 90 days).
7. If mediation fails, plaintiff files the **Notice Requesting Case Management Conference**
   within 7 days of the mediator's certification.

Title III gives only injunctive relief (plus fees) in federal court; damages for California
plaintiffs usually come from the Unruh Act (Civ. Code § 52) or the Disabled Persons Act
(Civ. Code § 54.3), and federal judges may decline supplemental jurisdiction over those
state claims. Research current authority with `case-law-research`. Defendants: the Legal Help
Center has an **"Answer - ADA Denial of Access (packet)."** Substantive ADA law: `ada-rights`
(federal) and `ca-disability-rights` (California).

## Ninth Circuit appeal (summary; detail in references)

- **Notice of appeal** filed **in the district court** (Ninth Circuit Form 1 or the CAND
  "Notice - Appeal" form) within **30 days** of the judgment (60 if the U.S. is a party),
  FRAP 3-4. A timely FRCP 50/52/59 motion, or a Rule 60 motion filed within 28 days, tolls the
  time (FRAP 4(a)(4)); FRAP 4(a)(5) allows a motion to extend within 30 days after the deadline.
- **Fee $670**, paid to the district court; or IFP (district-court IFP status carries over
  unless revoked or certified not in good faith, FRAP 24(a)(3); otherwise Ninth Circuit Form 4).
  Unpaid fee: 21 days after the appeal opens to pay or move for IFP.
- Pro se appellants: **no Mediation Questionnaire required** (Circuit Rule 3-4(b)(1)); **no
  excerpts of record required** (Circuit Rule 30-1.3); may file the **Informal Opening Brief**
  form instead of a formal FRAP 28 brief (Circuit Rule 28-1(d)), up to 50 double-spaced pages
  total; reply within 21 days after service of the answering brief; one **streamlined
  extension** up to 30 days (Form 13).
- **E-filing via ACMS** (Appellate Case Management System) with a PACER login is voluntary for
  pro se parties (Circuit Rule 25-5(a)); non-registrants may upload PDFs through the
  Electronic Document Submission System (EDSS) or mail paper.
- **Rehearing:** 14 days after the decision (45 days in civil cases with a federal party),
  15 pages max (FRAP 40).
- Clerk: (415) 355-8000, `questions@ca9.uscourts.gov`; mail Office of the Clerk, P.O. Box
  193939, San Francisco, CA 94119-3939; courier/in person James R. Browning Courthouse,
  95 Seventh Street, San Francisco, CA 94103.

## U.S. Supreme Court certiorari (pointer)

Petition filed directly with the Supreme Court within **90 days** after entry of the Ninth
Circuit judgment, or after denial of a timely rehearing petition (Sup. Ct. R. 13.1, 13.3).
Docket fee **$300** (Sup. Ct. R. 38(a)) or a motion for leave to proceed in forma pauperis
(Sup. Ct. R. 39; see the Court's "Guide to Filing In Forma Pauperis Cases"). Review is
discretionary and rare. Current rules: Rules of the Supreme Court effective March 16, 2026.

## Pre-filing checklist

- [ ] Federal jurisdiction confirmed (federal question / U.S. party / diversity) and claim timely
- [ ] Not an unlawful detainer or other state-only matter (else route to state skills)
- [ ] Complaint has "Jurisdiction" and "Divisional Assignment" paragraphs (Civil L.R. 3-5)
- [ ] Civil L.R. 3-4 format: contact block with email, line-8 caption, numbered lines, 12-pt,
      28 lines/page max, footer with title (and case number once assigned)
- [ ] FRCP 5.2 redactions (SSN/TIN last 4, birth year only, minors' initials, account last 4)
- [ ] CAND-44 cover sheet; $411 fee or IFP motion + application + proposed order
- [ ] Civil L.R. 3-15 "Conflicts, Interested Entities and Persons, and Citizenship"
      certification filed as a separate document with the first filing
- [ ] Jury demand at end of pleading and in caption, if wanted
- [ ] Summonses (AO 440) prepared; 90-day service calendared; CMC order and L.R. 4-2 materials served
- [ ] Magistrate consent/declination filed by deadline
- [ ] Assigned judge's standing orders read (hearing days, chambers copies, discovery letters, AI)
- [ ] Every motion: 35-day hearing notice, 25-page cap, proposed order, declarations
- [ ] ADA access case: GO 56 timeline calendared (60-day inspection, 35-day meeting, 42-day notice)
- [ ] Appeal: notice in district court within 30 days; fee or IFP; informal brief form

## Composition

- State-court matters: `ca-pro-se`, `ca-alameda`, `ca-landlord-tenant`, `ca-consumer-debt`;
  state appeals: `ca-appeals`.
- Substantive law that can support a federal claim: `ada-rights` (federal ADA),
  `ca-disability-rights` (Unruh / DPA / FEHA), `ca-consumer-debt` (FDCPA/Rosenthal), and the
  FCRA self-help skills in `claude-legal-federal-laws`.
- Case law: `case-law-research` (CourtListener court ids `cand` for N.D. Cal., `ca9` for the
  Ninth Circuit). Never cite a case from memory.
- **Federal corpora:** statutes cited here (ADA, FDCPA, FCRA) live in `claude-legal-federal-laws`;
  if this plugin's federal symlinks do not resolve, use the `federal-law-references` skill.
- `ca-draft-*` scaffolders may be reused for structure only: strip CRC 2.100 assumptions,
  California hearing-notice rules (CCP § 1005), and Judicial Council forms, and apply the
  Civil L.R. 3-4 / 7-2 rules above. `ca-deadlines` does NOT apply.

## Verify (last verified 2026-12-19)

- Representing Yourself: `https://cand.uscourts.gov/representing-yourself`
- Pro Se Handbook (2020 ed., file dated 9-2024): `https://cand.uscourts.gov/representing-yourself/pro-se-handbook`
- Free Legal Help / Legal Help Centers: `https://cand.uscourts.gov/representing-yourself/free-legal-help-people-without-lawyers`
- Civil Local Rules: `https://cand.uscourts.gov/rules-forms-fees/local-rules/civil-local-rules`
- ADR Local Rules: `https://cand.uscourts.gov/rules-forms-fees/local-rules/adr-local-rules`
- General Orders (GO 44, GO 56): `https://cand.uscourts.gov/rules-forms-fees/general-orders`
- Fee schedule: `https://cand.uscourts.gov/rules-forms-fees/court-fee-schedule`
- Forms: `https://cand.uscourts.gov/rules-forms-fees/forms`
- Judges' standing orders: `https://cand.uscourts.gov/judges/standing-orders`
- Ninth Circuit pro se page: `https://www.ca9.uscourts.gov/filing/people-without-attorneys/`
- Ninth Circuit rules: `https://www.ca9.uscourts.gov/rules/` · ACMS: `https://www.ca9.uscourts.gov/filing/efiling/acms/`
- Supreme Court rules and guides: `https://www.supremecourt.gov/filingandrules/rules_guidance.aspx`
- FRCP: `https://www.law.cornell.edu/rules/frcp` · FRAP: `https://www.law.cornell.edu/rules/frap`
