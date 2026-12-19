---
name: ca-appeals
description: >
  Use when a California state-court ruling is being appealed or
  challenged by writ above the superior court. Triggers include
  "appeal", "notice of appeal", "cross-appeal", "Court of Appeal",
  "First District", "First Appellate District", "Appellate Division",
  "limited civil appeal", "unlawful detainer appeal", "small claims
  appeal", "petition for review", "California Supreme Court", "writ of
  mandate", "writ of supersedeas", "stay pending appeal", "appeal
  bond", "opening brief", "respondent's brief", "reply brief",
  "designating the record", "appendix", "settled statement",
  "APP-002", "APP-004", "TrueFiling", "CCP 904.1", "rule 8.104". Covers the Appellate Division (CRC
  8.800-8.936), Court of Appeal (CRC 8.100-8.278, 8.485-8.493),
  Supreme Court review (CRC 8.500-8.552), transfer (CRC 8.1000-8.1018),
  publication (CRC 8.1105-8.1125), jurisdictional deadlines, brief
  format and word limits, fees and waivers, stays (CCP 916-923), and an
  Alameda County worked example. Federal appeals go to ca-cand-pro-se.
version: 0.1.0
---

# California Appeals and Writs (state upper courts)

Use this skill when a party wants a higher California court to review
a superior court ruling: the Appellate Division of the superior
court, a Court of Appeal (worked example: the First Appellate
District, which hears Alameda County appeals), or the California
Supreme Court. Layer on `ca-statewide-format` only for documents
filed in the trial court (the notice of appeal, record designations,
stay motions). Briefs and writ petitions filed in a reviewing court
follow the appellate format rules below, NOT the pleading-paper rules
of CRC 2.100-2.119.

> **NOT LEGAL ADVICE.** Generated content is a drafting aid; verify
> against current rules and case law before filing. Appellate
> deadlines are jurisdictional: a late notice of appeal or late
> petition for review cannot be cured. Appeals are technical and
> expensive; consider consulting a certified appellate specialist
> or the self-help resources listed below before filing.

Related skills: `ca-alameda` (Alameda Superior Court trial-level
practice), `ca-landlord-tenant` (UD judgments and the UD appeal stay
rule), `ca-disability-rights`, `ca-post-judgment` (enforcement while
an appeal is pending), `ca-deadlines` (CCP §§ 12-13 computation),
`ca-pro-se`, `ca-cand-pro-se` (federal N.D. Cal. and Ninth Circuit),
and `ca-law-references` (verbatim corpora).

## Reference files

| File | Contents |
|---|---|
| `references/appellate-deadlines.md` | Every deadline with rule cite, trigger, and jurisdictional flag |
| `references/appellate-division.md` | Limited civil, UD, and small-claims routes; Appellate Division briefs, writs, transfer |
| `references/court-of-appeal-first-district.md` | First District address, divisions, local rules, fees, TrueFiling, record, briefs, writs, oral argument |
| `references/supreme-court-review.md` | Petition for review, original writs, depublication, U.S. Supreme Court cert |
| `references/brief-templates.md` | Synthetic templates: notice of appeal cover, opening-brief skeleton, word-count certificate, petition for review skeleton |

Verbatim sources in the repo:

- CRC Title 8: `ca-law-references/references/court-rules/CRC-Title-8-Appellate-Rules.md`
- CCP §§ 901, 902, 904, 904.1, 904.2, 904.5, 906, 916, 917.1, 917.4, 918, 923: `ca-law-references/references/ca-statutes-debt/CCP-Appeals.md`
- Writ statutes (CCP §§ 1085-1097): `ca-law-references/references/ca-statutes-debt/CCP-Writs.md`
- New trial / JNOV / vacate (post-trial motions that extend appeal time): `ca-law-references/references/ca-statutes-debt/CCP-Trial-New-JNOV.md`

## Step 0: route picker (which court hears it?)

| Ruling being challenged | Reviewing court | Governing rules | Notice / petition filed in |
|---|---|---|---|
| Judgment or appealable order in a **limited civil** case (amount in controversy $35,000 or less; includes most limited UD cases) | **Appellate Division** of the same superior court | CCP § 904.2; CRC 8.800-8.891 | Trial court (CRC 8.821) |
| **Small claims** judgment | **Not** the Appellate Division: a new hearing (trial de novo) before a different superior court judicial officer | CCP §§ 904.5, 116.710-116.798 | Small claims clerk (CCP § 116.750) |
| Writ against a limited civil ruling | Appellate Division (original writ jurisdiction) | CRC 8.930-8.936 | Appellate Division |
| Appellate Division decision you think is wrong on an important legal question | Court of Appeal by **certification / transfer** only (no petition for review) | CRC 8.1000-8.1018 | Application in Appellate Division first, then petition in Court of Appeal |
| Judgment or appealable order in an **unlimited civil**, family, or probate case | **Court of Appeal** for the district (Alameda: **First District**) | CCP § 904.1; CRC 8.100-8.278 | Trial court (CRC 8.100(a)) |
| Non-appealable interim order in an unlimited case (discovery, denial of summary judgment, disqualification, venue, motion to quash) | Court of Appeal by **writ petition** | CCP §§ 1085-1103; CRC 8.485-8.493 | Court of Appeal |
| Court of Appeal decision (opinion or order, including summary writ denial) | **California Supreme Court** by **petition for review** (discretionary) | CRC 8.500-8.552 | Supreme Court |
| Federal question decided by the highest state court able to rule | **U.S. Supreme Court** by certiorari | 28 U.S.C. § 1257; S. Ct. R. 13 | U.S. Supreme Court |
| Federal-court judgment (N.D. Cal. etc.) | Ninth Circuit | FRAP | Use `ca-cand-pro-se` |

"Limited civil" is defined in CCP §§ 85-86. The $35,000 ceiling took
effect January 1, 2024 (SB 71); verify the case's classification on
the trial-court caption before choosing a route.

**Is it appealable?** California follows the one-final-judgment rule:
only a final judgment and the orders listed in CCP § 904.1 (unlimited)
or § 904.2 (limited) are appealable. Key § 904.1(a) orders: post-
judgment orders; orders granting a motion to quash or forum non
conveniens stay/dismissal; orders granting a new trial or denying
JNOV; attachment orders; orders granting, dissolving, or refusing an
injunction; receivership orders; Probate/Family Code orders; sanctions
over $5,000; anti-SLAPP orders (§§ 425.16, 425.19); and final
bifurcated custody orders. Sanctions of $5,000 or less are reviewed
after final judgment or by discretionary writ (§ 904.1(b)). An order
not on the list is reviewed only on appeal from the final judgment
(CCP § 906) or by writ.

## Deadlines (summary; full table in `references/appellate-deadlines.md`)

**J** = jurisdictional: no court may extend it; a late filing is
dismissed. Compute calendar days under CCP §§ 12-12a (see
`ca-deadlines`). Service-by-mail extensions of CCP § 1013 do **not**
extend the time to file a notice of appeal.

| Step | Unlimited civil (Court of Appeal) | Limited civil (Appellate Division) |
|---|---|---|
| Notice of appeal **J** | Earliest of 60 days after clerk or party serves "Notice of Entry" or file-endorsed judgment, or 180 days after entry (CRC 8.104(a), (b)) | Earliest of 30 days after such service, or 90 days after entry (CRC 8.822(a), (d)) |
| Cross-appeal **J** | 20 days after superior court clerk serves notification of the first appeal, if later than normal time (CRC 8.108(g)) | 10 days after trial court clerk serves notification of the first appeal, if later than normal time (CRC 8.823(g)) |
| Post-trial motion extension | New trial / JNOV denied: 30 days after service of denial order or denial by operation of law, max 180 days after entry; motion to vacate or CCP § 1008 reconsideration: 30 days after service of denial, max 90 days after first motion filed, max 180 days (CRC 8.108(b)-(e)) | CRC 8.823 |
| Designate record | 10 days after notice of appeal (CRC 8.121(a)) | 10 days after notice of appeal (CRC 8.831(a)) |
| Civil Case Information Statement (APP-004) | 15 days after Court of Appeal assigns case number (CRC 8.100(g)) | None |
| Opening brief | 40 days after record filed, or 70 days after a CRC 8.124 appendix election if no reporter's transcript (CRC 8.212(a)) | 30 days after record filed, or 60 days after a CRC 8.845 election (CRC 8.882(a)) |
| Respondent's brief / reply | 30 days / 20 days (CRC 8.212(a)) | 30 days / 20 days (CRC 8.882(a)) |
| Stipulated brief extensions | Up to 60 days per brief (CRC 8.212(b)) | Up to 30 days per brief (CRC 8.882(b)) |
| Missed brief | Clerk notice gives 15 more days (CRC 8.220(a)) | Clerk notice gives 15 more days (CRC 8.882) |
| Rehearing petition | 15 days after decision filed (CRC 8.268(b)) | 15 days after decision sent (CRC 8.889(b)) |
| Decision final in that court | 30 days after filing (CRC 8.264(b)) | 30 days after decision sent (CRC 8.888(a)) |
| Next step **J** | Petition for review: 10 days after Court of Appeal decision is final (CRC 8.500(e)) | Certification application: 15 days after decision sent (CRC 8.1005(b)); then petition for transfer: 15 days after decision final (CRC 8.1006(b)) |

Other jurisdictional or near-jurisdictional clocks: small claims
appeal 30 days after the clerk delivers or mails notice of entry
(CCP § 116.750(b), "ineffective for any purpose" if late); petition
for review answer 20 days, reply 10 days (CRC 8.500(e)(4)-(5));
summary denial of a writ petition is final **on filing** (CRC
8.490(b)(1)), so the 10-day petition-for-review clock starts the day
the denial is filed; U.S. Supreme Court certiorari 90 days after the
state judgment or denial of discretionary review (S. Ct. R. 13.1).

## Court-by-court steps

### A. Appellate Division (limited civil, including limited UD)

1. Confirm the case is limited (caption says "Limited Civil Case").
2. File **APP-102** (Notice of Appeal/Cross-Appeal (Limited Civil
   Case)) in the trial court within the CRC 8.822 window, with the
   Gov. Code § 70621 fee ($330; $205 if the amount demanded is
   $10,000 or less) or a fee-waiver request (CRC 8.818).
3. Within 10 days, file **APP-103** (Appellant's Notice Designating
   Record on Appeal (Limited Civil Case)), choosing the form of the
   record: clerk's transcript, trial court file, or appendix (CRC
   8.845); and reporter's transcript, official electronic recording
   (CRC 8.835), agreed statement (8.836), or statement on appeal
   (8.837, form APP-104).
4. Briefs: CRC 8.882 timing; CRC 8.883 form; 6,800-word cap for a
   computer-produced brief, with a word-count certificate.
5. Oral argument (CRC 8.885), decision (8.887), finality (8.888),
   rehearing (8.889).
6. If the case presents an important or conflicting legal question,
   apply for **certification for transfer** (CRC 8.1005); if denied,
   petition the Court of Appeal for **transfer** (CRC 8.1006, 5,600
   words). There is no petition for review from the Appellate
   Division to the Supreme Court (CRC 8.500(a)(1)).
7. UD-specific: a defendant's appeal does **not** automatically stay a
   UD judgment. Ask the trial judge first; the court must find extreme
   hardship to the tenant and no irreparable injury to the landlord,
   and must require monthly payment of reasonable rental value into
   court. If denied, the defendant may petition the appellate court
   for an extraordinary writ (CCP § 1176(a)). See `ca-landlord-tenant`.

Small claims: only the defendant (on the plaintiff's claim) or the
plaintiff (on a defendant's claim) may appeal; a non-appearing
defendant must first move to vacate (CCP § 116.710). The appeal is a
new informal hearing with no discovery or jury (CCP § 116.770).
Details: `references/appellate-division.md`.

### B. Court of Appeal (unlimited civil; Alameda goes to the First District)

1. **Check appealability** (CCP § 904.1) and compute the CRC 8.104
   deadline from the earliest trigger. If unsure whether a notice of
   entry was served, assume the 60-day clock is running.
2. **File APP-002** (Notice of Appeal/Cross-Appeal (Unlimited Civil
   Case)) in the **superior court**, not the Court of Appeal. Serve
   all parties (proof of service APP-009 or APP-009E). Pay the **$775**
   filing fee (payable to the Court of Appeal) plus the **$100**
   superior court deposit (CRC 8.100(b)), or file a fee-waiver request
   (CRC 8.26; APP-015/FW-015-INFO, FW-001). The clerk files the notice
   even without the fee (CRC 8.100(b)(3)); you get 15 days to cure
   after the clerk's notice (8.100(c)).
3. **Designate the record within 10 days** (APP-003; CRC 8.121):
   - written record: clerk's transcript (8.122), appendix (8.124),
     or superior court file by stipulation (8.128);
   - oral proceedings: reporter's transcript (8.130, deposit
     required), agreed statement (8.134), or settled statement
     (8.137; APP-014, APP-025). Without a record of oral
     proceedings, issues depending on what was said or the evidence
     are usually forfeited under the presumption of correctness
     (CRC 8.163).
   - Respondent may designate additional items (APP-010).
4. **File the Civil Case Information Statement (APP-004)** in the
   Court of Appeal within 15 days after the case number is assigned,
   attaching the judgment or order showing its entry date (CRC
   8.100(g)). Do not confuse this with CM-110, which is the trial-court
   Case Management Statement.
5. **Certificate of Interested Entities or Persons** (APP-008; CRC
   8.208) with the first filing in the Court of Appeal.
6. **Briefs** (CRC 8.200-8.220): see formatting below; opening brief
   must state appealability (CRC 8.204(a)(2)(B)) and cite the record
   by volume and page for every fact (8.204(a)(1)(C)).
7. **Settlement conference** on joint request (First District Local
   Rule 9); notify the court promptly of settlement (Local Rule 8;
   CRC 8.244).
8. **Oral argument**: parties may waive; an election must be in
   writing; usually 15 minutes per side; panels may issue focus
   letters or tentative opinions (First District Local Rules 13, 15).
9. **Decision, rehearing, finality**: CRC 8.264, 8.268. Remittitur
   issues after finality (8.272). Costs: memorandum of costs (APP-013;
   CRC 8.278).
10. **Publication**: opinions are published only if they meet CRC
    8.1105(c) standards; unpublished opinions generally may not be
    cited (CRC 8.1115(a)). Any person may request publication within
    20 days after filing (CRC 8.1120(a)(3)) or request depublication from
    the Supreme Court within 30 days after the decision is final in
    the Court of Appeal (CRC 8.1125(a)(4)); a depublication request is
    a separate letter of no more than 10 pages, not part of a petition
    for review.

Full First District detail: `references/court-of-appeal-first-district.md`.

### C. California Supreme Court

1. Decide whether to petition for rehearing in the Court of Appeal
   first; the Supreme Court normally accepts the Court of Appeal's
   statement of facts and issues unless rehearing pointed out
   omissions (CRC 8.500(c)(2)).
2. File the **petition for review** within **10 days after the Court
   of Appeal decision is final** (usually day 40 after filing of a
   civil opinion). Not extendable; only the Chief Justice can grant
   relief, and only while the court's own-motion window is open (CRC
   8.500(e)(2)).
3. Grounds (CRC 8.500(b)): uniformity of decision or important
   question of law; lack of jurisdiction; lack of concurrence; or
   grant-and-transfer.
4. Form (CRC 8.504): issues statement first; explain the ground for
   review; attach the opinion; 8,400 words max (reply 4,200);
   attachments other than the opinion capped at 10 pages.
5. Fee: the Supreme Court's e-filing page lists **$710** for a civil
   petition for review and **$390** for an answer (Gov. Code § 68927
   itself states $540 / $390; the difference is not explained on the
   page, so confirm with the Clerk's Office at (415) 865-7000).
6. The court rules within 60 days after the last petition, extendable
   to 90; silence is a denial (CRC 8.512(b)).

Details, original writs, and U.S. Supreme Court cert:
`references/supreme-court-review.md`.

## Appellate brief formatting

| Item | Court of Appeal (CRC 8.204) | Appellate Division (CRC 8.883) | Supreme Court petition (CRC 8.504) |
|---|---|---|---|
| Page | 8.5 x 11 | 8.5 x 11 | per 8.204 |
| Font | any conventional font, roman style, at least 13-point including footnotes | at least 13-point | per 8.204 |
| Spacing | at least 1.5, lines **unnumbered**; headings, footnotes, block quotes may be single-spaced | at least 1.5 | per 8.204 |
| Margins | at least 1.5 in. left and right, 1 in. top and bottom | same | per 8.204 |
| Page numbers | consecutive Arabic numerals starting with the cover as page 1 | consecutive | per 8.204 |
| Length (computer) | 14,000 words incl. footnotes; rehearing petition 7,000 | 6,800 words (form brief: 25 pages) | 8,400 words; reply 4,200 |
| Word-count certificate | required (8.204(c)(1)) | required | required (8.504(d)(1)) |
| Excluded from count | tables, cover, Certificate of Interested Entities, word certificate, signature block, attachments under 8.204(d) | per 8.883 | tables, cover, Court of Appeal opinion, certificate, signature block, (e)(1) attachments |
| Required parts | table of contents; table of authorities; headings that state each point; record cites; opening brief: nature of action, relief sought, judgment appealed, statement of appealability, summary of facts limited to the record | similar (8.883(a)) | issues presented first; how case meets 8.500(b); whether rehearing was sought; opinion attached |

E-filed PDFs must also meet CRC 8.74 (text-searchable PDF, electronic
bookmarks to each heading and to the table of contents). The Supreme
Court states that everything in the table of contents, including the
words "Table of Contents", must be bookmarked. Pleading paper with
line numbers is **wrong** for appellate briefs.

## Forms (Judicial Council)

Unlimited civil (Court of Appeal): APP-001-INFO (procedures), APP-002
(notice of appeal/cross-appeal), APP-003 (appellant's record
designation), APP-004 (Civil Case Information Statement), APP-005
(abandonment), APP-006 (application for extension to file brief),
APP-007 (request for dismissal), APP-008 (Certificate of Interested
Entities or Persons), APP-009 / APP-009E / APP-009-INFO (proof of
service), APP-010 (respondent's record designation), APP-012
(stipulation to extend brief time), APP-013 (memorandum of costs on
appeal), APP-014 / APP-014A / APP-014-INFO / APP-020 / APP-022 /
APP-025 (settled statement), APP-015/FW-015-INFO (appellate fee-waiver
information), APP-016/FW-016 (order on fee waiver), FW-001 (request to
waive fees), MC-410 (disability accommodation).

Limited civil (Appellate Division): APP-102 (notice of appeal), APP-103
(appellant's record designation), APP-104 (statement on appeal),
APP-107 (abandonment), APP-109-INFO (proof of service information),
APP-110 (respondent's record designation), APP-150-INFO and APP-151
(writ information and petition). The general information sheet for
limited civil appeals is believed to be APP-101-INFO; verify.

Small claims appeal: SC-140 (Notice of Appeal) is the customary form;
verify the current number and fee on the Statewide Civil Fee Schedule.

## Fees and fee waivers

| Filing | Fee | Source |
|---|---|---|
| Notice of appeal, unlimited civil (each notice and cross-notice) | $775 + $100 superior court deposit | CRC 8.100(b); First District fee page |
| First document by another party in Court of Appeal (civil) | $390 | First District fee page |
| Writ petition (mandate, prohibition, certiorari), Court of Appeal | $775 | Gov. Code § 68926; First District fee page |
| Supersedeas petition (with notice of appeal on file); CRC 8.1006 transfer petition | No fee | First District fee page |
| Notice of appeal or writ, Appellate Division | $330, or $205 if amount demanded is $10,000 or less | Gov. Code § 70621 |
| Petition for review (civil) / answer | $710 / $390 per Supreme Court page ($540 / $390 per Gov. Code § 68927) | supreme.courts.ca.gov; flag discrepancy |
| Reporter's transcript | per-page statutory rate plus deposit; varies | CRC 8.130; verify with Alameda Appeals Unit |
| TrueFiling convenience fees | vendor schedule; waived for fee-waiver holders who e-file | First District Local Rule 12(k) |

Fee waivers: CRC 8.26 (Supreme Court and Court of Appeal) and CRC
8.818 (Appellate Division) incorporate the trial-court standards. A
waiver granted in the trial court does not automatically cover the
appeal; file a new request (FW-001) with the notice of appeal and read
APP-015/FW-015-INFO.

## Stays pending appeal (CCP §§ 916-923)

- **Automatic stay** (§ 916): perfecting the appeal stays trial-court
  proceedings on the judgment and matters "embraced therein or
  affected thereby," except as provided in §§ 917.1-917.10 and
  § 116.810.
- **Money judgments** (§ 917.1): no stay unless an undertaking is
  posted: **2x** the judgment, or **1.5x** if by an admitted surety
  insurer. Costs under § 1021 et seq. count toward the amount but do
  not alone require a bond.
- **Real property possession or sale** (§ 917.4): no stay unless an
  undertaking in an amount set by the trial court is posted.
- **UD judgments**: no automatic stay; § 1176 procedure (above).
- **Trial-court discretionary stay** (§ 918): may stay enforcement
  of any judgment; where a bond would be required, no more than 10
  days beyond the last day to file a notice of appeal without consent.
- **Reviewing court** (§ 923; CRC 8.112, 8.116; Appellate Division CRC
  8.824): petition for writ of supersedeas or temporary stay when the
  trial court will not stay and irreparable harm is shown.

## Writs (extraordinary relief)

- Mandate (CCP § 1085), prohibition (§ 1102-1103), certiorari/review
  (§ 1067-1068). Writ relief requires no plain, speedy, and adequate
  remedy at law (§ 1086), which is why appealable orders are normally
  not reviewable by writ.
- Court of Appeal procedure: CRC 8.485-8.493. Petition must be
  verified, explain why the reviewing court should act as an original
  matter if the petition could have been filed in a lower court, name
  the real party in interest, and include an "adequate record"
  (ruling, all papers filed for and against, transcript or a
  declaration explaining its absence) (CRC 8.486). Requests for a
  stay need "STAY REQUESTED" on the cover. 14,000-word limit applies
  (8.486 comment).
- Most writ petitions are summarily denied; a summary denial is final
  on filing (CRC 8.490(b)(1)).
- Statutory writ deadlines are short and some are jurisdictional (for
  example summary-judgment denial under CCP § 437c(m)(1), motion to
  quash denial under CCP § 418.10(c), venue rulings under CCP § 400,
  disqualification under CCP § 170.3(d)). Verify each in the
  statute before relying on it. Common-law writ petitions without a
  statutory deadline are generally expected within about 60 days by
  analogy to the appeal period (case law; verify current authority).
- Appellate Division writs: CRC 8.930-8.936; forms APP-150-INFO and
  APP-151.

## Alameda County worked example

Facts (synthetic): Tenant T loses a **limited** UD case and Customer C
loses a **$90,000 unlimited** consumer-credit case, both in the
Superior Court of California, County of Alameda (René C. Davidson
Courthouse, 1225 Fallon Street, Oakland).

**T (limited UD):**
1. Judgment entered March 2; the clerk serves notice of entry March 3.
   Notice of appeal (APP-102) is due 30 days after March 3, that is
   **April 2** (CRC 8.822(a)(1)(A)); never later than 90 days after
   entry.
2. File with the Alameda **Appeals Unit**, 1225 Fallon Street, Room
   G-4, Oakland (phone (510) 891-6001). Self-represented parties may
   file by mail, in person, or by e-filing; the drop box at the René
   C. Davidson Courthouse takes self-represented filings only between
   3:00 and 4:00 p.m.
3. Same day: move the trial judge for a stay under CCP § 1176 (extreme
   hardship, monthly rent into court). If denied, petition the
   Appellate Division for a writ of supersedeas (CRC 8.824).
4. Designate the record (APP-103) within 10 days; briefs per CRC
   8.882. Hand off to `ca-landlord-tenant` for UD merits.

**C (unlimited civil):**
1. Judgment entered June 10; the plaintiff serves notice of entry by
   e-service June 12. Notice of appeal (APP-002) due 60 days after
   June 12 = **August 11** (CRC 8.104(a)(1)(B)); compute exact days
   with `ca-deadlines` and roll forward only if the last day is a
   weekend or judicial holiday (CCP §§ 12a, 135).
2. File APP-002 in Alameda Superior Court (Appeals Unit). Represented
   parties must e-file through an approved EFSP; pay $775 + $100 or
   file FW-001.
3. Within 10 days: APP-003 (choose appendix under CRC 8.124 and order
   a reporter's transcript of the trial).
4. The First District (350 McAllister Street, San Francisco) assigns
   an "A" case number and a division (One through Five). File APP-004
   within 15 days and APP-008 with it, through TrueFiling (optional
   for self-represented litigants, mandatory for attorneys; Local
   Rule 12).
5. To stop collection: post a § 917.1 undertaking (1.5x by admitted
   surety) or seek a § 918 stay from the trial court; otherwise the
   creditor may enforce despite the appeal.
6. Opening brief due 40 days after the record is filed (CRC 8.212);
   stipulate to up to 60 more days if needed.
7. If the First District affirms in an unpublished opinion filed
   November 2: rehearing petition due November 17 (15 days); decision
   final December 2 (30 days); petition for review due **December
   12** (10 days after finality) in the Supreme Court.

Self-help: monthly Zoom **Civil Appellate Self-Help Workshop (CASHW-
First)**, a collaboration of the Bar Association of San Francisco's
Justice & Diversity Center, the First District, and BASF's Appellate
Law Section (first Wednesday, 4-6 p.m.; register at sfbar.org). The
Courts of Appeal self-help site (selfhelp.appellate.courts.ca.gov)
and the statewide appeals pages (selfhelp.courts.ca.gov/appeals) have
step-by-step guides and a chat feature. The First District Appellate
Project (FDAP) handles appointed criminal, juvenile, and civil-
commitment appeals, not ordinary civil appeals.

## Pre-filing checklist

- [ ] Appealable judgment or order identified (CCP § 904.1 / 904.2), or writ route chosen
- [ ] Correct court chosen (limited vs. unlimited vs. small claims)
- [ ] Earliest trigger date found (notice of entry service vs. entry date); jurisdictional deadline calendared with a safety margin
- [ ] Post-trial motions checked for CRC 8.108 / 8.823 extension (and that they were "valid")
- [ ] Notice of appeal on the correct form, signed, served, proof of service attached
- [ ] Fee + deposit paid, or fee-waiver request filed with the notice
- [ ] Record designated within 10 days; reporter's transcript deposit paid or settled/agreed statement chosen
- [ ] APP-004 (Court of Appeal) and APP-008 filed
- [ ] Stay strategy decided (bond, § 918, supersedeas, § 1176 for UD)
- [ ] Brief: TOC, TOA, appealability statement, record cites for every fact, 13-point, 1.5-spaced, unnumbered lines, word-count certificate, bookmarks
- [ ] Service on superior court clerk for the trial judge (CRC 8.212(c)(1))
- [ ] Rehearing / petition-for-review / transfer clocks calendared as soon as a decision is filed

## Verify (last verified 2026-12-19)

- CRC Title 8: https://courts.ca.gov/cms/rules/index/eight (repo corpus pulled 2026-05-14; spot-checked rules cited above)
- CCP appellate statutes: https://leginfo.legislature.ca.gov/faces/codes_displaySection.xhtml?lawCode=CCP&sectionNum=904.1 (and siblings; verbatim copy in `CCP-Appeals.md`, pulled 2026-12-19)
- First District home: https://appellate.courts.ca.gov/district-courts/1dca
- First District local rules: https://appellate.courts.ca.gov/district-courts/1dca/rules-forms-filing/local-rules-orders
- First District fees: https://appellate.courts.ca.gov/district-courts/1dca/rules-forms-filing/fees
- First District contacts: https://appellate.courts.ca.gov/district-courts/1dca/about/contact-us
- Supreme Court e-filing and fees: https://supreme.courts.ca.gov/e-filing-procedures/e-filing
- Supreme Court location: https://supreme.courts.ca.gov/about-court/court-locations-and-contacts
- Appeals forms: https://selfhelp.courts.ca.gov/appeals/forms
- Courts of Appeal self-help: https://selfhelp.appellate.courts.ca.gov/
- Alameda Appeals Unit: https://www.alameda.courts.ca.gov/general-information/appeals-and-exhibits
- CASHW-First workshop: https://www.sfbar.org/jdc/jdc-civil-appellate-self-help-workshop/
- TrueFiling: https://tf3.truefiling.com/
- Gov. Code § 70621 (Appellate Division fee) and § 68927 (Supreme Court fee) on leginfo

**Unverified / flagged:** APP-101-INFO and SC-140 form numbers; the
$710 vs. $540 petition-for-review fee discrepancy; exact deadlines in CCP §§ 437c(m)(1), 418.10(c),
400, and 170.3(d); the 60-day common-law writ guideline; the $35,000
limited-civil ceiling (CCP § 85 as amended by SB 71). Re-check before
relying.
