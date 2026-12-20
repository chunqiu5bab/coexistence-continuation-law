# Candidate prep — Hertz / Cleo 供应商数据泄露，利用于 2024-10 与 12 月，发现 2025-02-10，通知 2025-04-11（NOT a case, NOT registered）

Status: preparation only, created 2026-11-29 (America/Toronto) after the
024–037 pending list (63 items) was fully decided and the four-group
candidate screening (candidate-screening-2026-11-29.md) listed this case
as Group 2, entry 3 (比例分流阈值 — 026 规则下界，数据泄露变体）. Do
NOT write this into
~/workspace/philosophy/coexistence-continuation-law-v1.md, do NOT change
v1.0, its version, or its counterexample register, and do NOT present
this as a numbered case unless Kaiyu explicitly picks it. Cases 001–065
are complete; the next number, if he picks this one next, is 066.

**2026-11-29 fact-check:** the screening-level notes below have been
verified and extended against primary sources (Hertz's notice letter to
the Nebraska Attorney General, 2025-04-11, with sample individual
letter; Indiana Attorney General data breach year-to-date report 2025;
Oregon Department of Justice consumer data breach list; Washington
Attorney General data breach notifications list; Delaware Department of
Justice Data Security Breach Database; CISA Known Exploited
Vulnerabilities catalog; Hertz Global Holdings Form 10-Q for the quarter
ended 2026-09-30, filed 2026-11-05). The "Sourced fact base" section
is new; the original screening notes, scope lock and exam questions are
retained unchanged. Divergent figures/accounts are double-listed with
attribution; unverified items are marked as such. No case analysis has
been run.

## Why this candidate

比例分流（proportionality fast track）的 026 规则下界——数据泄露变体。
四条升格触发均有标本，但无一阈值校准：026 规则（人数×害型）的下界
在 044 Flagstaff（约 42,400 人、微害、不升格）与 026 Wells Fargo
（约 350 万同意侵犯、升格）之间。本案是唯一人数恰在两界之间的候选：
约 100–122 万人，单位害（身份盗窃风险，通知中无已确认滥用）可辩低于
同意侵犯、高于 Flagstaff 的微害光污染。干净的下界中间探针。

## Scope lock（开案前须经 Kaiyu 确认）

- 只锁这一次供应商泄露事件：Cleo 零日利用（2024-10 与 12 月）、发现、
  分析、通知、监测回应与后续诉讼状态。不扩及 Hertz 的整体数据实践、
  不扩及 Cleo 全部客户的泄露（同批受害者另案）。
- 工伤赔偿索赔细节属健康邻近信息——只记类别，不展开内容。
- 供应商与 Hertz 的责任切分（Cleo 零日）映射 AH 完备节点问题；开案
  时须声明供应商选择/监督在内或在外。

---

# Sourced fact base (verified 2026-11-29)

Primary sources used: Hertz notice letter to the Nebraska Attorney
General (Winston & Strawn LLP on behalf of The Hertz Corporation,
2025-04-11, with Exhibit 1 sample individual notification letter) [S1];
Indiana Attorney General, data breach year-to-date report 2025 (PDF,
51 pp., 1,704 rows) [S2]; Oregon Department of Justice, consumer data
breach list [S3]; Washington State Office of the Attorney General, data
breach notifications list [S4]; Delaware Department of Justice, Data
Security Breach Database [S5]; CISA Known Exploited Vulnerabilities
catalog [S6]; Hertz Global Holdings, Inc. Form 10-Q for the quarterly
period ended 2026-09-30 (filed 2026-11-05, accession
0001657853-26-000086), Note 12 "Data Breach Claims" [S7]. Reporting
(The Register, TechRadar, Malwarebytes via summaries) and breach-list
aggregators (cisonews.net, claimmoney.com, breachrecords.org) are cited
as reporting/aggregation, not as official record.

## 1. The event as Hertz states it

**The vendor and the mechanism.** Cleo Communications US LLC is "a
vendor that provides a file transfer platform used by Hertz for limited
purposes." On 2025-02-10 Hertz confirmed that its data was acquired by
an unauthorized third party that Hertz understands exploited zero-day
vulnerabilities within Cleo's platform in October 2024 and December
2024. "Importantly, there is no forensic evidence to date that Hertz's
own network was impacted by the Event" [S1]. The affected brands are
Hertz, Dollar and Thrifty [S1].

**Timeline (Hertz's own dates [S1]).** Exploitation in October 2024
and December 2024; confirmation of acquisition 2025-02-10; data
analysis completed 2025-04-02; notification letters mailed beginning
2025-04-11, with email notice, website notice and a legal notice in
USA Today scheduled 2025-04-14 [S1]. Oregon's list records the breach
date as 10/27/2024 and the discovery date as 2/10/2025 [S3]; Indiana's
report records breach occurred 10/27/2024, notification sent 4/11/2025
[S2]. The December 2024 exploitation has no day-level date in any
primary source read.

**CVE linkage (Hertz's own footnote).** Hertz's Nebraska letter does
not name CVEs in the body, but footnote 1 reads: "Hertz understands
that it was one of many companies that was impacted by the zero-day
vulnerabilities in the Cleo platform. For more information about these
vulnerabilities, please see https://nvd.nist.gov/vuln/detail/CVE-2024-50623
and https://nvd.nist.gov/vuln/detail/CVE-2024-55956" [S1]. Hertz does
not state which flaw was used against its files, or whether the October
and December exploitations used different flaws.

**Threat actor.** Hertz's notice does not name a group [S1]. Reporting
attributes the December 2024 Cleo campaign to the Cl0p ransomware
group (The Register, 2025-04-15, citing Cleo's patching of Harmony,
VLTrader and LexiCom against CVE-2024-50623, then CVE-2024-55956 which
bypassed the initial patch; Malwarebytes reporting linked the Hertz
breach to Cl0p). Attribution to Cl0p is reporting, not official record;
CISA's catalog names no victims [S6].

**UK individuals.** Hertz also published a "Notice of Data Incident"
for UK individuals (hertz.com): for UK individuals the information
involved may include name, contact information, date of birth,
driver's licence information and payment card information. No UK count
is given in the sources read; the state-list counts below are US
filings and do not quantify any UK population.

## 2. The counts by regulator (divergent — double-listed)

Hertz's own notice gives no number [S1]. Two state records give a
total; they disagree by 222,581. Both list the same notice (sent
2025-04-11, breach dated 2024-10-27, filer "The Hertz Corporation obo
Hertz Dollar and Thrifty"). Nothing in the sources read explains the
difference; the true total is marked unverified.

| Record | What it counts | Number | Verified |
| --- | --- | --- | --- |
| Indiana AG, data breach year-to-date report 2025 [S2] | People affected in total | 1,222,756 | Primary row read: "The Hertz Corporation obo Hertz Dollar and Thrifty 4/11/2025 10/27/2024 12307 1222756" |
| Indiana AG [S2] | Indiana residents | 12,307 | Same row |
| Oregon DOJ, consumer data breach list [S3] | Number Affected | 1,000,175 | Primary row read: reported 04/11/2025, breach 10/27/2024, discovery 2/10/2025, notice sent 4/11/2025 |
| Washington AG, data breach notifications list [S4] | Washington residents | 19,297 | Primary list entry (reported 04/11/2025) |
| Delaware DOJ, Data Security Breach Database [S5] | Delaware residents | 3,118 | Primary database entry (reported 04/11/2025 – 04/21/2025; breach-date field blank) |

**Oregon's own caveat.** The Oregon list states: "These reports
represent the information given by an entity in their initial breach
report to the Oregon DOJ. Supplemental notices are processed
internally, but updates to the affected numbers, etc. are not reflected
in this public database" [S3]. The Oregon figure is therefore the
number in Hertz's initial report to Oregon, not a maintained total.
Whether the 222,581 gap reflects an initial-vs-updated count, a
different counting population, or error is not explained in any source
read — do not reconcile by fiat.

**Secondary corroboration (not primary).** Two aggregators that read
the state lists (cisonews.net, compiled 2026-11-11 from public records;
claimmoney.com, updated 2026-11-19) reproduce the Indiana and Oregon
figures above exactly. claimmoney additionally states Hertz "reported
1,222,756 affected people to Delaware and Indiana" — i.e., that the
Delaware filing also carried the 1,222,756 all-states total. The
Delaware public database itself shows only the 3,118 resident count
[S5]; the all-states figure in the Delaware filing was not verified
against the Delaware PDF in this check.

**Other state notices (existence from secondary aggregators; counts
not verified against primary lists in this check).** Sample letters /
notices were also filed with the California AG (sample letter dated
4-11-25 on oag.ca.gov), Iowa AG, Vermont AG, Montana AG, Massachusetts
AG, New Hampshire AG and Rhode Island AG (per acidpeak.com / claimdepot
compilations of the state portals). Secondary resident counts in those
compilations: Texas 96,665; Massachusetts 34,452; New Hampshire 4,657;
Maine 3,409; Montana 1,822; California "at least 500". None of these
was verified against its primary list in this check; treat as
unverified (see §7).

**Leak-listing claim (unverified, do not carry).** databreach.com
claims a listing of 5,333,838 rows tied to the incident (added
2025-04-30, "estimated attack date" 2025-04-10) with field counts
(email addresses 5,333,838; names 1,493,761; etc.). This is a
third-party leak-site claim, not a regulator or Hertz figure; it is
recorded here only so it is not mistaken for a count.

## 3. Data types

Per Hertz's Nebraska letter [S1]: "the personal information involved
in the Event may include name, contact information, date of birth,
payment card information, driver's license information and information
related to workers' compensation claims. In addition, a very small
number of individuals may have had their Social Security number or
other government identification numbers, passport information,
Medicare or Medicaid ID (associated with workers' compensation claims)
or injury-related information associated with vehicle accident claims
impacted by the Event." The sample individual letter gives each person
"name, contact information + Data Elements" varying by recipient [S1].

The Washington AG list entry names: Name; Social Security Number;
Driver's License or Washington ID Card Number; Full Date of Birth;
Military ID Number; Passport Number; Health Insurance Policy or ID
Number; Other [S4]. The Delaware filing's categories (per secondary
read of the DE portal) add financial account/card number with security
code. Category lists differ by filing because each state's form asks
for its own statutory categories; the Hertz letter's own wording above
is the controlling description.

Workers' compensation claim details (and, for a very small number,
Medicare/Medicaid ID and injury-related information) are
health-adjacent — recorded here at category level only. How many
people had SSN/passport/government-ID data involved is not stated in
any primary source read ("a very small number" is Hertz's only
quantification [S1]).

## 4. Response

**Monitoring.** Hertz secured Kroll to provide two years of identity
monitoring services at no cost to potentially impacted individuals
(single-bureau credit monitoring, fraud consultation, identity theft
restoration per the sample letter) [S1]. The UK notice offers the same
two years of Kroll monitoring.

**Misuse wording (exact).** Hertz's Nebraska letter: "while Hertz is
not aware of any misuse of personal information for fraudulent
purposes in connection with the Event, out of an abundance of caution,
Hertz has secured the services of Kroll..." [S1]. The sample individual
letter: "While Hertz is not aware of any misuse of your personal
information for fraudulent purposes, we encourage you... to remain
vigilant..." [S1]. No confirmed misuse is on record in the sources
read as of this check; the statement is Hertz's, dated 2025-04-11.

**Other steps as stated.** Hertz confirmed Cleo took steps to
investigate and address the vulnerabilities; Hertz reported the event
to law enforcement and was reporting to regulators [S1]. One secondary
source (leakdata.io) states Hertz stopped using the affected Cleo
service; this was not verified against a Hertz primary statement in
this check.

## 5. The Cleo zero-days (CISA KEV, primary)

CISA's Known Exploited Vulnerabilities catalog lists both flaws, both
in Cleo Harmony, VLTrader and LexiCom (managed file transfer
products), both marked "Known" for use in ransomware campaigns [S6]:

- **CVE-2024-50623** — "Cleo Multiple Products Unrestricted File Upload
  Vulnerability": unrestricted file upload and download that can lead
  to remote code execution with elevated privileges. Added to KEV
  2024-12-13; due date 2025-01-03 [S6]. NVD published 2024-10-28
  (secondary: kev.5sn.com / stack.watch); affects versions before
  5.8.0.21; Cleo's October 2024 patch (5.8.0.21) addressed it.
- **CVE-2024-55956** — "Cleo Multiple Products Unauthenticated File
  Upload Vulnerability": unrestricted file upload allowing an
  unauthenticated user to import and execute arbitrary bash or
  PowerShell commands by leveraging the default settings of the
  Autorun directory. Added to KEV 2024-12-17; due date 2025-01-07
  [S6]. Affects versions before 5.8.0.24; it bypassed the 5.8.0.21
  patch for CVE-2024-50623 (secondary: The Register 2025-04-15;
  Huntress via Bitsight KB: exploitation from 2024-12-03 against
  systems already patched to 5.8.0.21; Cleo shipped 5.8.0.24).

Hertz's breach maps to the pair, not to one flaw on this record:
Hertz's own footnote cites both CVEs [S1], and Hertz describes
exploitation in both October 2024 (consistent with CVE-2024-50623's
window) and December 2024 (consistent with the CVE-2024-55956
bypass wave). Which flaw took which Hertz files is not stated by
Hertz or CISA. Cleo's own advisory texts were not read in this check
(Cleo publishes advisories via its support portal); the CISA/NVD
entries and Hertz's footnote are the primary record relied on.

## 6. Litigation and regulator-action status (as of late 2026)

**Class actions (primary: Hertz 10-Q [S7]).** Hertz Global Holdings'
Form 10-Q for the quarter ended 2026-09-30 (filed 2026-11-05), Note
12, "Data Breach Claims": on 2025-04-15 Zain Jiwani filed a class
action complaint against Cleo Communications U.S., LLC and the Company
in the U.S. District Court for the Northern District of Illinois,
Western Division (Rockford, IL), alleging negligence in failing to
secure the data, breach of implied contracts and unjust enrichment.
Ten similar class action complaints were filed shortly thereafter and
eventually transferred to the same court. The defendants' responses
were stayed until the conclusion of a mediation between the plaintiffs
and Cleo on 2026-06-30. "The plaintiffs and Cleo conditionally settled
all claims against all defendants at the mediation." Plaintiffs filed
a consolidated complaint on 2026-07-31 that dropped the Company
(Hertz) as a defendant. "Plaintiffs' motion for preliminary approval
of the classwide settlement agreement was granted on September 28,
2026." The 10-Q gives no settlement amount, claim deadline or
settlement website [S7].

**Secondary discrepancy on the approval date.** claimmoney.com's
timeline lists "class settlement preliminarily approved on Jul 10,
2026" for Jiwani and four sibling cases (Jonte, Anderson, Bowers,
Sheth), citing CourtListener dockets. That date precedes the
2026-07-31 consolidated complaint in the 10-Q and cannot be the same
event as the 10-Q's 2026-09-28 preliminary approval. The 10-Q is the
primary source; the Jul 10, 2026 date is recorded as unverified
secondary (see §7). (Do not confuse with Hertz's separate securities
class action, Doller v. Hertz Global, settled in principle
2026-03-12 and preliminarily approved 2026-10-02 per the same 10-Q —
a different case, not this breach [S7].)

**Regulator enforcement.** No attorney-general enforcement action,
consent order or regulatory settlement concerning this breach was
found in the sources consulted as of 2026-11-29. Hertz's 10-Q
discloses the class actions under "Data Breach Claims" and mentions
no regulator proceeding for this event [S7]. (Law-firm "investigation
open" pages concerning the Iowa filing are attorney advertising, not
regulator actions.) This is a not-found result, recorded as such, not
proof that no inquiry exists.

## 7. Divergences (double-listed, attributed)

1. **Total affected: 1,222,756 (Indiana AG [S2]) vs 1,000,175
   (Oregon DOJ [S3])** — same notice, same breach date (2024-10-27),
   same notice date (2025-04-11); gap 222,581 unexplained in sources
   read. Oregon's list carries only the initial report's number and
   is not updated for supplements [S3]. True total unverified.
2. **Breach dates: October 2024 (day-level 10/27/2024 in IN/OR
   records) and December 2024 (no day-level date)** — Hertz describes
   two exploitation months [S1]; state lists record a single breach
   date of 10/27/2024 [S2][S3]. Whether October and December took the
   same files is not stated.
3. **Preliminary-approval date: 2026-09-28 (Hertz 10-Q [S7]) vs
   2026-07-10 (claimmoney, citing CourtListener)** — see §6.
4. **Data-category lists differ by state form** (WA lists SSN/military
   ID/health-insurance ID as categories [S4]; Hertz's letter confines
   SSN/government-ID/passport/Medicare-Medicaid/injury data to "a very
   small number" [S1]) — form-driven, not necessarily contradictory.
5. **Leak-listing row count 5,333,838 (databreach.com)** vs regulator
   totals ~1.0–1.22M — the former is an unverified third-party claim;
   not carried.

## 8. Unverified — do not carry into a fact base without further checking

- The true total number of people affected (222,581 gap unexplained;
  Hertz's notice gives no number).
- Whether the Delaware filing itself states 1,222,756 as the
  all-states total (secondary: claimmoney/breachedvia; DE public
  database shows residents only).
- Resident counts for states other than IN/WA/DE (TX 96,665; MA
  34,452; NH 4,657; ME 3,409; MT 1,822; CA ≥500 — all secondary,
  from claimdepot/acidpeak compilations, not read from primary lists).
- How many people had SSN, passport, government-ID, Medicare/Medicaid
  ID or injury-related data involved ("a very small number" only).
- Which CVE was used in October vs December against Hertz's files;
  whether the same files were taken twice.
- Threat-actor attribution (Cl0p per reporting; Hertz names no group).
- Whether Hertz stopped using Cleo's platform (secondary only).
- The class settlement amount, class definition, claim deadline and
  final-approval status (10-Q gives none; preliminary approval only).
- The claimmoney "Jul 10, 2026" preliminary-approval date.
- Any confirmed misuse after 2025-04-11 (Hertz's no-misuse statement
  is dated 2025-04-11; no later Hertz statement read).
- UK affected count (UK notice exists; no number in sources read).
- Cleo's own advisory texts (not read; CISA/NVD relied on instead).

## Sources

- [S1] Winston & Strawn LLP (Alessandra Swanson) on behalf of The Hertz
  Corporation, "Notice of Privacy Event" to the Nebraska Attorney
  General, 11 April 2025, with Exhibit 1 sample notification letter:
  https://nebraska.gov/ago/data-breach/documents/4c978aeb-b375-4b9a-882d-c08efad69a2e.pdf
- [S2] Indiana Attorney General, Data Breach Year-to-Date Report 2025
  (51 pp.; Hertz row: "The Hertz Corporation obo Hertz Dollar and
  Thrifty 4/11/2025 10/27/2024 12307 1222756"):
  https://www.in.gov/attorneygeneral/consumer-protection-division/id-theft-prevention/files/DB-Year-to-Date-Report-2025.pdf
- [S3] Oregon Department of Justice, Consumer Protection — Data
  Security Breaches list (Hertz row: reported 04/11/2025, breach
  10/27/2024, discovery 2/10/2025, notice sent 4/11/2025, number
  affected 1000175):
  https://justice.oregon.gov/consumer/DataBreach/
- [S4] Washington State Office of the Attorney General, Data Breach
  Notifications Directory (Hertz entry 04/11/2025, 19,297 WA
  residents; categories: Name; Social Security Number; Driver's
  License or Washington ID Card Number; Full Date of Birth; Military
  ID Number; Passport Number; Health Insurance Policy or ID Number;
  Other):
  https://www.atg.wa.gov/data-breach-notifications
- [S5] Delaware Department of Justice, Data Security Breach Database
  (Hertz entry: reported 04/11/2025 – 04/21/2025, 3,118 Delaware
  residents):
  https://attorneygeneral.delaware.gov/fraud/cpu/securitybreachnotification/database/
- [S6] CISA, Known Exploited Vulnerabilities Catalog — CVE-2024-50623
  (added 2024-12-13) and CVE-2024-55956 (added 2024-12-17), both Cleo
  Harmony/VLTrader/LexiCom, both "Known" ransomware use:
  https://www.cisa.gov/known-exploited-vulnerabilities-catalog
- [S7] Hertz Global Holdings, Inc., Form 10-Q for the quarterly period
  ended September 30, 2026 (filed 2026-11-05), Note 12 — "Data Breach
  Claims" (Jiwani, N.D. Ill. Western Division; mediation 2026-06-30;
  consolidated complaint 2026-07-31 dropping Hertz; preliminary
  approval granted 2026-09-28):
  https://www.sec.gov/Archives/edgar/data/1657853/000165785326000086/htzz-20260930.htm
- Hertz, "Notice of Data Incident" (UK individuals):
  https://www.hertz.com/content/dam/hertz/global/resources/Notice_of_Data_Incident-UK.pdf
- California Attorney General, sample Hertz notification letter
  (4-11-25): https://oag.ca.gov/system/files/PDF%20-%20CA%20Notice%20Letter%20-%204-11-25.pdf
- cisonews.net, "Hertz data breach (Cleo): 1.2 million people, what was
  taken" (compiled 2026-11-11 from public records; row-by-row read of
  Indiana's 2025 report): https://www.cisonews.net/incidents/hertz-cleo-2024-10
- claimmoney.com, "Hertz data breach" (updated 2026-11-19; state-list
  compilation and litigation timeline):
  https://claimmoney.com/data-breach/hertz-2025/
- The Register, "Hertz says personal, sensitive data stolen in Cleo
  attacks," 15 April 2025 (reporting; Cl0p attribution, patch-bypass
  sequence): https://www.theregister.com/security/2025/04/15/hertz-says-personal-sensitive-data-stolen-in-cleo-attacks/956958
- TechRadar, "Potentially huge Hertz data breach sees customer
  personal info and driver licenses stolen" (reporting):
  https://www.techradar.com/pro/security/potentially-huge-hertz-data-breach-sees-customer-personal-info-and-driver-licenses-stolen
- databreach.com, Hertz listing (5,333,838-row claim — unverified, do
  not carry): https://www.databreach.com/breach/hertz-2025
- breachrecords.org, Indiana-filed notice record (provenance: Indiana
  AG PDF p.44 row 1485):
  https://breachrecords.org/incident/the-hertz-corporation-obo-hertz-dollar-and-thrifty-2025-04

---

## Facts grounded in the screening (verify against primary documents before running)

- 未授权第三方利用供应商 Cleo 文件传输平台的零日漏洞；数据并非取自
  Hertz 自身系统。受影响 Hertz、Dollar、Thrifty 客户。
- 计数按监管者分歧：印第安纳州总检察长 2025 年报告记总人数
  1,222,756（印第安纳居民 12,307）；俄勒冈州司法部清单对同日
  （2025-04-11）通知记 1,000,175（泄露日 2024-10-27）。222,581 之差
  在所取来源中无解释——真实总数标未核实，两数双列。
- 所涉数据因人而异：姓名、联系方式、出生日期、信用卡与驾照信息、
  工伤赔偿索赔细节。Hertz 提供两年 Kroll 监测。

Primary sources to read in full at run time (do not run from the screening):
- Hertz notice letter (Nebraska AG filing, 2025-04-11) [S1] and the
  California sample letter — mechanism, dates, data types, no-misuse
  wording.
- Indiana AG 2025 report [S2] and Oregon DOJ list [S3] — the two
  divergent totals, read from the rows themselves.
- CISA KEV entries [S6] and the NVD pages Hertz's footnote cites —
  the two CVEs, patch sequence, KEV dates.
- Hertz 10-Q [S7] "Data Breach Claims" — litigation status as of
  2026-09-30; check for any later filing (10-K for FY2026) at run time
  for final-approval status.

## Exam questions a run would need to answer (not yet answered)

1. **026 规则下界（数据泄露变体）**：人数约 100–122 万（两数双列、
   真实总数未核实）介于 044 的约 42,400 与 026 的约 350 万之间；
   单位害为身份盗窃风险（通知时无已确认滥用）——026 之积
   （人数×害型）在此点升格还是留在快速通道？人数本身在两界之间
   分歧（100 万 vs 122 万）时，裁决须对分歧稳健还是须先定数？
2. **害型的分层**：大多数人（姓名/联系方式/出生日期/支付卡/驾照/
   工伤索赔细节）与「极少数人」（SSN/护照/政府 ID/Medicare-Medicaid
   ID/事故伤害信息）的单位害不同——026 之积按主层算还是按最高层
   算？「极少数」无数字时如何记？
3. **供应商切分与 AH**：泄露在供应商平台、Hertz 自身网络无取证
   证据受影响——完备节点在 Cleo（补丁被绕过：5.8.0.21 → 55956 →
   5.8.0.24）还是在 Hertz 的供应商选择/监督？范围须先声明（见
   Scope lock）。
4. **回应段**：两年 Kroll 监测＋无滥用声明（2025-04-11 的措辞）——
   回应段是否自成一段裁？60 天（确认至通知）与 166 天（泄露日至
   通知）的时滞记哪一账？
5. **诉讼与制裁线**：集体诉讼以 Cleo 和解、Hertz 被撤出被告（2026-07-31
   合并诉状）、初步批准 2026-09-28；无监管执法见于记录——制裁线
   记法与 049/050 的「书面确立而无个人制裁」形态分读：本案责任
   未经书面确立（和解无认定），问题在通道形态。

## Unverified — do not carry into a fact base

- 真实受影响总人数（222,581 之差无解释；开案时以一手文书为准，
  两数双列）。
- SSN/护照/政府 ID 等「极少数」一层的具体人数（无一手数字）。
- 威胁行为者归因（Cl0p 仅报道级；Hertz 通知未点名）。
- 和解金额与最终批准状态（10-Q 未给；开案时查后续 SEC 文件）。
- databreach.com 的 5,333,838 行泄露清单主张（第三方未核实，不入账）。

## Run cost note

文书中：机制与日期有一手通知信，计数有两州一手清单（分歧双列），
诉讼状态有 SEC 一手披露；无法院判决、无监管认定。单案可跑；若开案
时和解已最终批准，须先调结算文件与 2026 年度 10-K 更新诉讼状态。
同组替代探针：CrowdStrike（人数逾上界、单位害短暂）测 026 之积的
另一侧；两案对读可夹逼下界。
