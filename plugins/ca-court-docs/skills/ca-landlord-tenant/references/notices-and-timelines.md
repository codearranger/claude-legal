# Notices and Unlawful Detainer Timelines (California)

> **NOT LEGAL ADVICE.** Verify every period against the verbatim
> statute files before serving or responding. Local ordinances can
> add requirements on top of everything below.

Verbatim sources:

- `../../ca-law-references/references/ca-statutes-debt/CivCode-Landlord-Tenant.md`
- `../../ca-law-references/references/ca-statutes-debt/CCP-Unlawful-Detainer.md`
- `../../ca-law-references/references/ca-statutes-debt/CCP-Unlawful-Detainer-Supplement.md`

Last verified: 2026-12-19.

## 1. Termination and demand notices

| Notice | Period | Required contents / conditions | Source |
|---|---|---|---|
| 3-day notice to pay rent or quit | 3 days excluding Saturdays, Sundays, and judicial holidays | Amount due; name, phone, and address of the person to pay; usual days and hours for in-person payment if allowed, or a bank account (institution within 5 miles) or established EFT procedure; may be served within one year after rent is due | CCP § 1161(2) |
| 3-day notice to perform covenant or quit | 3 days, same exclusions | Identify the covenant; tenant may cure within the period | CCP § 1161(3) |
| AB 1482 curable violation | Warning notice with opportunity to cure first, then 3-day notice to quit | Applies to at-fault just cause that is curable | Civ. Code § 1946.2(c) |
| 3-day notice to quit (incurable) | 3 days | Nuisance, waste, unlawful use, unlawful assignment or subletting | CCP § 1161(4) |
| 30-day notice (periodic tenancy, under 1 year) | 30 days | Abandoned-property statement in substantially the statutory form | Civ. Code § 1946.1(c), (h) |
| 60-day notice (periodic tenancy, 1 year or more) | 60 days | Same statement | Civ. Code § 1946.1(b), (h) |
| 30-day notice on sale to owner-occupant | 30 days | All six conditions of § 1946.1(d) (escrow opened, natural-person buyer, notice within 120 days of escrow, first notice, buyer intends to reside 1 year, separately alienable unit) | Civ. Code § 1946.1(d) |
| AB 1482 just-cause notice | Underlying period above | State the cause; for owner move-in, name and relationship of the intended occupant and right to request proof; for substantial remodel, the statutory paragraph plus permit or contract; for no-fault, relocation assistance or rent waiver notice | Civ. Code § 1946.2(a), (b)(2)(A)(iv), (b)(2)(D)(iv), (d)(2) |
| Tenant's notice | 30 days for month-to-month (or the period of the tenancy) | Written | Civ. Code §§ 1946, 1946.1(b) |
| DV / crime-victim termination by tenant | Rent owed for no more than 14 days after notice | Written notice plus one of the § 1946.7(b) documents; within 180 days of the order, report, or act, or the § 1946 period | Civ. Code § 1946.7 |
| Rent increase | 30 days; 90 days if over 10% in 12 months (verify § 827 text) | Local ordinances may require a city-specific notice attachment (Oakland RAP notice) | Civ. Code §§ 827, 1947.12(e) |
| Entry | Reasonable written notice; 24 hours presumed; 6 days if mailed | Date, approximate time, purpose; business hours only | Civ. Code § 1954(d) |

No fee may be charged for serving, posting, or delivering a
termination notice (Civ. Code §§ 1946(b), 1946.1(i)).

**Service methods** (CCP § 1162): personal delivery; if absent,
substituted service at residence or business plus mailing; if
neither can be found, post-and-mail. Read the verbatim section for
the current text before computing the expiration date.

**Counting 3-day notices:** exclude Saturdays, Sundays, and judicial
holidays (CCP § 1161(2)-(3)). Use `ca-deadlines` / `case-calendar.py`
for holiday arithmetic.

## 2. AB 1482 relocation and voidness rules

- No-fault cause: owner chooses direct payment equal to one month's
  rent (paid within 15 calendar days of service) or a written waiver
  of the final month's rent before it is due (§ 1946.2(d)(1), (3)).
- Notice must tell the tenant of that right (§ 1946.2(d)(2)).
- Failure to strictly comply with (d) voids the notice
  (§ 1946.2(d)(4)); failure to comply with any provision voids the
  notice (§ 1946.2(g)).
- Waivers of § 1946.2 rights are void (§ 1946.2(j)).

## 3. Unlawful detainer timeline

| Step | Clock | Source | Form |
|---|---|---|---|
| Notice expires | Per table above | CCP § 1161 | n/a |
| Complaint filed | After expiration | CCP § 1166 (read on leginfo) | UD-100, UD-101, CM-010 if required by court |
| Record masking | Not public unless plaintiff wins within 60 days (with exceptions) | CCP § 1161.2 | n/a |
| Summons served | Service under CCP § 415.10 et seq.; posting by court order possible | CCP § 1167(c) | SUM-130; optional CP10.5 under CCP § 415.46 |
| Response due | 10 days excluding Saturdays, Sundays, judicial holidays; plus 5 court days for Secretary of State confidential-address service | CCP § 1167(a), (b) | UD-105 answer, demurrer, or motion to strike |
| Demurrer / motion to strike hearing | 5 to 7 court days after notice of motion | CCP § 1170(b) | Pleading paper motion |
| Default | Plaintiff may request after deadline passes | CCP § 585 / § 1169 (verify) | CIV-100; UD-116 for court judgment |
| Request to set trial | Trial within 20 days of request | CCP § 1170.5(a) | UD-150 |
| Summary judgment | 5 days' notice | CCP § 1170.7 | n/a |
| Jury trial | Available on request | CCP § 1171 | n/a |
| Habitability defense ruling | Tenant pays reduced rent within 5 days of judgment (or § 1013 extension if served by mail) | CCP § 1174.2(a) | n/a |
| Judgment | Possession; forfeiture only if notice elected it | CCP § 1174(a) | UD-110 |
| Relief from forfeiture | Application by tenant after judgment | CCP § 1179 | Pleading paper application |
| Writ of possession | Levying officer serves or posts; removal after 5 days | CCP § 715.020 | EJ-130 |
| Post-judgment occupant claim | If CP10.5 was not served | CCP § 1174.3 (verify) | CP10 |
| Vacate default | Within 6 months for mistake / excusable neglect | CCP § 473(b); § 473.5 | See `ca-post-judgment` |

Note: § 1167 now gives 10 court days to respond (AB 2347), and § 1171 addresses jury trial.

## 4. Commercial tenancies (brief)

- 3-day notices under CCP § 1161 apply; § 1161.1 allows a
  reasonable estimate of rent in a commercial notice if the notice
  says it is an estimate (read the section for the tolerance rules).
- Civ. Code § 1946.1 now extends 30/60-day notice rules to a
  "qualified commercial tenant" with a current self-attestation
  (§ 1946.1(k)(4)), and requires the landlord's notice to explain
  the section (§ 1946.1(j)).
- No AB 1482, no Costa-Hawkins issues, no statutory habitability
  defense. Lease terms and commercial-lease case law control.
