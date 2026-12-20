# Candidate prep — CrowdStrike Falcon 故障，2024-07-19（NOT a case, NOT registered）

Status: preparation only, created 2026-11-29 (America/Toronto) from the
four-group candidate screening (candidate-screening-2026-11-29.md, Group 2,
entry 2). Do NOT write this into
~/workspace/philosophy/coexistence-continuation-law-v1.md, do NOT change
v1.0, its version, or its counterexample register, and do NOT present
this as a numbered case unless Kaiyu explicitly picks it.

**2026-11-29 fact-check:** the screening-level notes below have been
verified and extended against primary sources (CrowdStrike Preliminary
Post Incident Review 2024-07-24 and External Technical Root Cause
Analysis 2024-08-06; Microsoft blog 2024-07-20; Delta Air Lines Form 8-K
2024-08-08 and Q3 2024 results; Meyers testimony to the House Homeland
Security cybersecurity subcommittee 2024-09-24; Delta's Fulton County
complaint 2024-10-25; CrowdStrike SEC filings). The "Sourced fact base"
section is new; the original screening notes, scope lock and exam
questions are retained at the end. Divergent figures/accounts are
double-listed with attribution; unverified items are marked as such. No
case analysis has been run.

## Why this candidate

比例分流（proportionality fast track）026 规则下界的考试。026 规则的积是
「人数 × 害型」：下界在 044 Flagstaff（约 42,400 人、微害光污染、不升格）
与 026 Wells Fargo（约 350 万同意侵犯、升格）之间。本案人数逾上界
（约 850 万台设备 > 350 万），但单位害多为短暂（数小时停机，未指控
数据外泄）。测 026 之积究竟是人数 × 害*型*，还是原始规模本身即升格，
哪怕人均害只是不便/延误。

## Scope lock（开案前须经 Kaiyu 确认）

- 只锁 2024-07-19 这一次内容更新的推出链：模板不匹配、验证失效、
  无分阶段推出、78 分钟窗口、逐机人工修复与各行业恢复时长。不扩及
  CrowdStrike 的整体产品安全、不扩及内核访问的存废之争。
- 医疗下游延误是否计入害账，须在开案时先定（筛选注意事项）：医院
  取消了手术，但患者层面的结局（死亡/伤害）在一手记录中未见确立——
  不得假设为零，也不得虚构。
- 金额须分三层入账：一手计数（Delta SEC 文件）、模型估计（Parametrix）、
  二手估计（「逾 $10B」类）——只有第一层可作计数害。

---

# Sourced fact base (verified 2026-11-29)

Primary sources used: CrowdStrike Preliminary Post Incident Review
(2024-07-24) [S1]; CrowdStrike External Technical Root Cause Analysis —
Channel File 291 (2024-08-06) [S2]; Microsoft blog, "Helping our
customers through the CrowdStrike outage" (2024-07-20, David Weston)
[S3]; Delta Air Lines Form 8-K (2024-08-08) [S4] and September-quarter
2024 results (2024-10-10) [S5]; Adam Meyers written testimony to the
House Homeland Security Subcommittee on Cybersecurity and Infrastructure
Protection (2024-09-24) [S6]; Delta's complaint, Fulton County Superior
Court No. 24CV013621 (filed 2024-10-25) [S7]; CrowdStrike SEC filings
(10-K/10-Q legal-proceedings notes) [S8]. Peer-reviewed measurement:
Tully et al., JAMA Network Open (2025) [S9]. Industry counts: Cirium /
FlightAware flight data [S10]; Parametrix loss model (2024-07-24)
[S11] — a model, not audited loss. Reporting (AP, Reuters, HFMA, AHA
advisory summaries) is cited as reporting, not as official record.

## 1. The mechanism

**What shipped.** On Friday 2024-07-19 at 04:09 UTC, CrowdStrike
released a Rapid Response Content update (new Template Instances in
Channel File 291) to Windows hosts running Falcon sensor version 7.11
and above. The defect was reverted at 05:27 UTC — a 78-minute exposure
window. Systems online in that window that received the update were in
scope; Mac and Linux hosts were not impacted [S1][S2]. (Microsoft's blog
dates the release "July 18" — US local time; the UTC timestamp is
04:09 on July 19 [S3].)

**The defect (CrowdStrike's own account).** Sensor 7.11 (February 2024)
introduced a new IPC Template Type (named-pipe / interprocess
communication detections). The Template Type Definitions file declared
**21 input fields**, but the sensor integration code supplied only
**20 input values** to the Content Interpreter. The mismatch survived
for months because every Template Instance until July 19 used a
wildcard matching criterion for the 21st field, so it was never read.
On July 19, two new Template Instances deployed; one used a
non-wildcard criterion on the 21st field for the first time. The
Content Validator passed it because it validated against the declared
21 fields. On the next IPC notification, the Content Interpreter tried
to read the 21st value from a 20-element array — an out-of-bounds read
in kernel-level code — producing a `PAGE_FAULT_IN_NONPAGED_AREA (50)`
bugcheck in `csagent.sys` [S2]. Because the sensor loads early at boot,
affected machines crashed again on every restart (boot loop) and could
not download the reverted file; repair required manual intervention
(boot to Safe Mode/WinRE, delete `C-00000291*.sys`, often with BitLocker
recovery keys) [S1][S2].

**Not a cyberattack.** CrowdStrike (Kurtz, July 19; Meyers testimony)
and CISA both state this was not a security incident or cyberattack;
it was a defective content update [S6]. No data exfiltration is alleged
in any source reviewed.

**No staged rollout.** The update went to all online Windows sensors
at once. Meyers confirmed to the subcommittee that the updates were
sent to all customers at once during this incident, and that the
process has since changed [S6]. RCA Finding 6 states the principle
prospectively: "Each Template Instance should be deployed in a staged
rollout" [S2]. **Divergence:** CEO George Kurtz told CNBC on July 19
that a software update "traditionally goes out in a phased approach …
it initially went out and we started to see some issues and then
pulled it back" (reported quote). The RCA and Meyers' testimony
describe no phased deployment for Rapid Response Content at the time;
both accounts are recorded (see §7).

## 2. Scale

Microsoft's estimate (2024-07-20): "We currently estimate that
CrowdStrike's update affected **8.5 million Windows devices, or less
than one percent of all Windows machines**. While the percentage was
small, the broad economic and societal impacts reflect the use of
CrowdStrike by enterprises that run many critical services" [S3].
Microsoft did not state what share of CrowdStrike-equipped Windows
devices this represents. No competing primary count exists in sources
reviewed; secondary analyses argue the figure (built from crash
telemetry) is plausibly a floor — that reasoning is secondary, marked
as such. CrowdStrike's recovery metric: as of 2024-07-29 5 p.m. PT,
~99% of Windows sensors were online week-over-week, against a typical
~1% week-over-week variance [S2][S6].

## 3. Harm by sector

### 3.1 Aviation (primary-grade counts)

- **Global, July 19:** Cirium counted **5,078 cancellations (4.6% of
  scheduled flights)** by that evening; FlightAware counted 5,168
  cancellations and 45,812 delays the same day [S10] — double-listed.
- **Global, 72 hours:** Cirium counted **~16,896 cancellations** out of
  411,009 scheduled passenger flights (just over 4%) [S10].
- **Delta Air Lines (SEC filings):** approximately **7,000 flight
  cancellations over five days**; September-quarter direct revenue
  impact estimated at **$380 million** (refunds and customer
  compensation in cash and SkyMiles); non-fuel expense impact
  **$170 million** (customer reimbursements, crew costs); fuel expense
  $50 million lower as a result of the cancellations; capacity growth
  impacted ~1.5 points [S4]. The Q3 2024 results (2024-10-10) confirmed
  the same figures and added: operating margin reduced 2.3 points,
  EPS reduced 45 cents [S5]. Delta stated it was pursuing legal claims
  against CrowdStrike and Microsoft "which total at least $500
  million" [S4]. **Customers affected: 1.3 million** (Delta's complaint
  and contemporaneous reporting [S7]) vs **1.4 million** (Delta's 10-Q /
  10-K summaries) — double-listed. Cirium (via reporting) put Delta and
  its affiliates at two-thirds of all worldwide cancellations during
  July 19–21; Delta recovered more slowly than United/American, which
  resumed some flights on July 19 [S10].

### 3.2 Healthcare (documented disruption; outcomes not documented)

- Hospitals cancelled non-urgent surgeries, procedures and visits on
  July 19 (e.g., Mass General Brigham cancelled all scheduled
  non-urgent surgeries/procedures/medical visits that day; Banner
  Health closed nonhospital locations; northern German hospitals
  cancelled Friday elective surgery; NHS England reported appointment
  and patient-record systems affected at most GP practices) — reported
  contemporaneously (AP and trade press).
- The American Hospital Association's national advisor for
  cybersecurity (John Riggi) stated the disruptions were "resulting in
  some clinical procedure delays, diversions or cancellations," with
  indirect impact from local emergency call centers being down (AHA
  advisory, via HFMA/ACM summaries).
- **Measured duration (peer-reviewed):** Tully et al. (JAMA Network
  Open, 2025) scanned 2,232 US hospitals' IP space and Epic FHIR
  endpoints: **759 hospitals (34.0%)** showed detectable disruption;
  1,098 distinct services down, of which **239 (21.8%) were direct
  patient-facing services**; most services recovered **within 6 hours**
  (321 services, 58.1%), while **43 services (7.8%) were down more
  than 48 hours**. The authors note network measurement is a surrogate
  for clinical impact [S9]. **CrowdStrike disputes this study's
  methodology** (statement via trade press: researchers did not
  validate Windows/CrowdStrike presence and did not account for a
  concurrent Azure outage) — double-listed.
- **Patient-level outcomes:** no deaths or injuries attributed to the
  outage are documented in any source reviewed; Tully et al. could not
  confirm patient outcomes. Per the screening caution, health harm at
  the outcome level is **unverified — not assumed zero** (see §8).
- By Monday July 22, hospital operations were "largely reported as
  being back to normal" with scattered exceptions (HFMA).

### 3.3 Banking and finance (operational reports; losses modelled only)

- Staff at JPMorgan Chase, Nomura and Bank of America were unable to
  log on for part of Friday; thousands of JPMorgan ATMs were down, with
  the majority operational by late Friday (Bloomberg reporting); the
  London Stock Exchange Group resolved an issue that had stopped it
  publishing news via RNS; Haitong Securities' trading desk was out
  for about three hours (reported).
- No primary counted loss figure for the banking sector was found.
  Parametrix modelled banking direct losses at **~$1.15 billion**
  (Fortune 500) [S11] — a model, marked unverified as counted harm.

### 3.4 Emergency services (911)

- 911 centers in multiple US states were disrupted in the predawn
  hours of July 19: Alaska and Ohio systems down completely in places
  (police published alternative numbers); Phoenix AZ and Portland OR
  dispatch went offline/manual (Portland's mayor issued an emergency
  declaration; calls taken manually); New Hampshire dispatchers could
  see calls arriving but not answer them; Columbus OH police lost
  access to law-enforcement databases and license-plate readers
  (CIS/MS-ISAC case study; CNN timeline).
- Alaska State Troopers and Phoenix Police reported 911 service
  operational again by roughly 9 a.m. ET Friday (CNN timeline) —
  hours-scale for those jurisdictions. CIS reports several states
  restored core operations within 24 hours, with full endpoint
  recovery taking up to a week (e.g., Oklahoma: 819 servers and
  10,000 endpoints resolved by end of first week). Exact per-
  jurisdiction durations are only partially on record (see §8).

### 3.5 Other sectors (for the record)

Broadcasters went off air (e.g., Sky News), supermarkets/retail
payment systems failed, transit customer-information systems went
offline (NYC MTA, WMATA delays), courthouses closed or delayed
proceedings (contemporaneous reporting). A concurrent, separate
Microsoft Azure/Microsoft 365 issue on July 18–19 complicated the
picture and is a confound in some measurements (noted in [S9]'s
dispute).

## 4. Duration summary

- Faulty content live: **78 minutes** (04:09–05:27 UTC, July 19) [S1].
- Most hospital network services: back **within 6 hours**; 43 of 1,098
  measured services **>48 hours** [S9].
- 911 centers: hours in the jurisdictions with timelines (Alaska,
  Phoenix restored same morning); core state operations ~24 hours,
  full endpoint recovery up to a week (CIS).
- Banks: hours (majority of JPMorgan ATMs operational late Friday).
- Aviation: global cancellations concentrated July 19–21; **Delta
  five days** (July 19–24), an outlier driven by cascading crew and
  aircraft misalignment after the initial systems failure [S4][S5].
- Fleet-wide: ~99% of Windows sensors online by **July 29** (ten days)
  [S2] — the long tail is manual per-machine repair.

## 5. CrowdStrike's own account and changes (for the record)

RCA (2024-08-06) six findings, in CrowdStrike's words [S2]:

1. The number of fields in the IPC Template Type was not validated at
   sensor compile time (21 declared vs 20 supplied). Fix: compile-time
   validation in production July 27, 2024.
2. A runtime array bounds check was missing in the Content
   Interpreter. Fix: bounds checks added July 25, 2024; backported to
   sensor 7.11+ via hotfix (generally available by August 9, 2024);
   IPC Template Type corrected to supply 21 inputs.
3. Template Type testing did not cover non-wildcard matching criteria
   (all 12 automated test cases used a wildcard in field 21). Fix:
   non-wildcard tests for every field, all Template Types.
4. The Content Validator contained a logic error (validated against
   the declared 21 inputs). Fix: additional validator checks (by
   August 19, 2024); Channel 291 restricted to wildcard in field 21.
5. Template Instance validation did not include testing within the
   Content Interpreter. Fix: every new Template Instance now tested.
6. Template Instances should have staged deployment. Fix: staged
   deployment rings with canary testing and bake-in time; **customer
   control** over where/when Rapid Response Content is deployed.

CrowdStrike also engaged two independent third-party software-security
vendors to review the sensor code and the end-to-end quality process
[S2]. Meyers' testimony (2024-09-24) added: apology ("we let our
customers down"); the incident described as a "perfect storm" of
validation issues; content updates now treated as code (same scrutiny
as code updates); deployment as "concentric rings" with customer
opt-in/early-adopter and the ability to delay; kernel access defended
as necessary for visibility [S6]. The committee had originally asked
CEO George Kurtz to testify (July 22); Meyers testified instead
(announced August 30) [S6].

CrowdStrike's own incident costs (SEC filings): "July 19 Incident
related costs, net" of $33.9M for the quarter ended Oct 31, 2024 and
$39.1M for the nine months (8-K earnings exhibit, via secondary
summary); incident-related accruals of $17.103M as of April 30, 2026
(10-Q, via secondary summary) [S8]. These are CrowdStrike's costs,
not customer losses.

## 6. Litigation and regulatory record

### 6.1 Delta v. CrowdStrike (the live case)

- Filed **2024-10-25**, Superior Court of Fulton County, Georgia, No.
  24CV013621 [S7]. Counts include computer trespass (O.C.G.A.
  §16-9-93), trespass to personalty, breach of contract, intentional
  misrepresentation/fraud by omission, strict-liability product
  defect, gross negligence, deceptive and unfair business practices,
  attorneys' fees, punitive damages. Delta alleges "over $500 million
  in out-of-pocket losses" plus future revenue and reputational harm,
  and that CrowdStrike "forced untested and faulty updates to its
  customers" [S7].
- CrowdStrike filed its own declaratory-judgment suit the same day in
  the N.D. Ga. (No. 1:24-cv-04904), contending Delta's own response
  and technology caused the slow recovery and that its contractual
  liability is minimal (reported: CrowdStrike argued liability under
  $10 million; the MSA liability-cap argument is described in
  secondary summaries of the federal complaint — the contract text
  itself was not read for this prep). CrowdStrike voluntarily
  dismissed the federal suit (notice Nov 22, terminated Nov 25, 2024).
- **2025-05-16:** Judge Kelly Lee Ellerbe granted CrowdStrike's motion
  to dismiss in part and denied it in part: gross negligence, computer
  trespass and other counts proceed; the fraud count was cut in part
  (pre-contract representations barred by the merger clause, per
  secondary summaries of the order); two counts (strict-liability
  product defect; FBPA) had been voluntarily withdrawn by Delta.
- **Status as of November 2026:** discovery ongoing (CrowdStrike's
  10-Q for the quarter ended July 31, 2026, filed 2026-08-27, per
  secondary summaries of the filing); no trial date made public; no
  settlement; no money awarded [S8]. Any recovery would go to Delta,
  not passengers.

### 6.2 Shareholder securities class action (dismissed)

- *Plymouth County Retirement Association v. CrowdStrike*, W.D. Tex.
  No. 24-00857, filed 2024-07-30. Allegation: false/misleading
  statements about software testing; share price fell **32% over 12
  days, wiping out ~$25 billion of market value** — an allegation in
  the complaint, not a finding. Class period Nov 29, 2023–July 29,
  2024 (later consolidated complaint: Sept 20, 2022–July 30, 2024).
  Lead plaintiff: New York State Common Retirement Fund (Comptroller
  Thomas DiNapoli), appointed Oct 30, 2024; consolidated complaint
  filed Jan 21, 2025.
- **Dismissed January 2026** (Judge Robert Pitman: plaintiffs did not
  plausibly show intent to defraud/scienter, per reporting); final
  judgment entered Jan 28, 2026; no timely appeal [S8].

### 6.3 Consumer / passenger class action (dismissed; certiorari pending)

- Putative class action filed 2024-08-05 (W.D. Tex.; negligence,
  California Unfair Competition Law), consolidated with an Aug 19,
  2024 suit; consolidated complaint Dec 6, 2024 [S8].
- Dismissed June 18, 2025 (Airline Deregulation Act preemption, per
  reporting); Fifth Circuit affirmed May 20, 2026. Passengers
  petitioned the US Supreme Court (*del Rio v. CrowdStrike*, No.
  26-355); the Court requested a response from CrowdStrike (Oct 19,
  2026). **Response due date is double-listed**: Nov 18, 2026 (one
  secondary source) vs Dec 18, 2026 (another) — unverified against the
  Court's docket for this prep.

### 6.4 Regulatory

- **DOT investigation of Delta** (not of CrowdStrike): opened July
  2024 under Secretary Buttigieg into Delta's handling of passengers
  during its slower recovery. **Closed June 2026 without penalties**
  (DOT confirmed June 15–16, 2026; Reuters reported the closure
  decision was made in November 2025). DOT's stated basis: passengers
  received prompt refunds, adequate baggage assistance and
  appropriate assistance for passengers with disabilities; matter
  closed with direction to Delta on customer-service assistance
  including timely refund notification.
- **DOJ/SEC information requests to CrowdStrike:** first disclosed in
  CrowdStrike's Form 10-Q filed **2025-06-04**: requests "relating to
  the Company's recognition of revenue and reporting of ARR for
  transactions with certain customers, the July 19 Incident and
  related matters"; company cooperating. The disclosure was repeated
  in filings through the 10-Q filed 2026-06-04 [S8]. No enforcement
  action is on record in sources reviewed. One secondary source
  claims the DOJ closed its investigation in July 2026 without
  charges — **unverified** and in tension with the continued
  disclosure; do not carry without checking the filing.
- **State attorneys general:** no state AG action against CrowdStrike
  over the outage was found in sources reviewed (recorded as "not
  found," not as "none exists").
- CrowdStrike's filings also disclose inquiries from other
  governmental authorities and claims/threatened litigation from some
  customers and third parties, plus an immaterial amount of settlement
  offers to certain customers (offset by insurance) [S8] — claimants
  and totals not itemized in the summaries reviewed.

## 7. Divergences (double-listed, attributed)

1. **Device count.** Microsoft: 8.5 million Windows devices, <1% of
   all Windows machines (2024-07-20) [S3]. No competing primary
   count. Secondary analyses argue 8.5M is a floor (crash-telemetry
   based; offline/boot-looped machines may not report) — reasoning
   marked secondary.
2. **Release date framing.** Microsoft blog: "On July 18, CrowdStrike
   … released a software update" [S3] vs CrowdStrike's 04:09 UTC
   July 19 [S1] — timezone framing, same event.
3. **Flight cancellations, July 19.** Cirium: 5,078 (4.6% of
   scheduled). FlightAware: 5,168 cancellations, 45,812 delays [S10].
4. **Delta customers affected.** 1.3 million (complaint [S7] and
   contemporaneous reporting) vs 1.4 million (Delta 10-Q/10-K
   summaries) [S5].
5. **Delta loss figure.** $550M gross ($380M revenue + $170M expense,
   SEC [S4][S5]) vs ~$500M net of the $50M fuel saving vs "at least
   $500 million" as the legal-claims figure [S4] vs "over $500
   million in out-of-pocket losses" in the complaint [S7]. CrowdStrike
   contends its contractual liability is under $10M (reported).
6. **Staged rollout.** Kurtz (CNBC, July 19, reported quote): updates
   "traditionally go out in a phased approach." Meyers (testimony):
   updates in this incident were sent to all customers at once;
   phased rings are the new process [S6]. RCA Finding 6: "Each
   Template Instance should be deployed in a staged rollout" [S2].
7. **Healthcare measurement.** Tully et al. [S9]: 759/2,232 hospitals
   disrupted, 239 patient-facing services, most <6h, 43 services
   >48h; network data is a surrogate for clinical impact.
   CrowdStrike (statement via trade press): rejects the methodology
   ("junk science"; no validation of Windows/CrowdStrike presence;
   concurrent Azure outage not accounted for).
8. **Shareholder $25B.** Complaint allegation (32% fall over 12 days
   ≈ $25B market value) — not a finding; the suit was dismissed
   (Jan 2026) [S8].
9. **Global loss totals.** Parametrix model: $5.4B direct losses,
   125 Fortune 500 companies excl. Microsoft (healthcare $1.94B,
   banking $1.15B, airlines ~$0.86B; insured $0.54–1.08B) [S11].
   Secondary "global" figures: ">$10 billion" / "tens of billions"
   (IATA background note cites "potentially tens of billions of
   dollars in damage") — estimates, not counted harm. The only
   primary counted loss in sources reviewed is Delta's [S4][S5].
10. **Supreme Court response deadline** (*del Rio*, No. 26-355):
    Nov 18, 2026 vs Dec 18, 2026 in secondary sources — unverified.
11. **Fault framing in secondary summaries.** Some secondary accounts
    paraphrase CrowdStrike's federal complaint as "the sensor
    expected 20 fields, the update supplied 21," inverting the RCA's
    formulation (Template Type *defined* 21; sensor code *supplied*
    20) [S2]. The RCA governs; the paraphrase is recorded as
    secondary.

## 8. Unverified — do not carry into a fact base without further checking

- True global device count beyond Microsoft's 8.5M estimate, and the
  share of CrowdStrike-equipped Windows devices affected (Microsoft
  did not state it).
- Patient-level health outcomes: no deaths/injuries documented in
  sources reviewed, and Tully et al. could not confirm outcomes [S9].
  **Health harm is unverified, not zero.** Any run must decide
  explicitly whether downstream medical delay enters the harm account
  and on what evidence.
- Counted (audited) loss totals beyond Delta's SEC figures. Parametrix
  $5.4B is a model [S11]; "$10B+" global figures are estimates.
  Banking-sector counted losses: none found.
- Exact 911 outage durations by jurisdiction (only Alaska/Phoenix
  same-morning restoration and CIS state-level summaries are on
  record).
- The Delta–CrowdStrike contract text (liability cap / punitive
  exclusion) — described only in secondary summaries; read the MSA
  exhibits before booking any cap figure.
- DOJ/SEC inquiry status and outcome; the secondary claim of a DOJ
  closure in July 2026 is unverified against filings.
- State AG actions: none found in sources reviewed — absence of
  evidence, not evidence of absence.
- Delta case trial date, settlement, or judgment: none as of
  November 2026 (discovery ongoing per [S8] summaries).
- The Supreme Court docket details for No. 26-355 (response deadline;
  whether certiorari will be granted).
- Whether any affected customer suffered data loss/exfiltration: no
  allegation found; the incident was not a cyberattack [S6]. Recorded
  as "none alleged in sources reviewed."

## Sources

- [S1] CrowdStrike, "Falcon Content Update Preliminary Post Incident
  Report," 24 July 2024:
  https://www.crowdstrike.com/en-us/blog/falcon-content-update-preliminary-post-incident-report/
- [S2] CrowdStrike, "External Technical Root Cause Analysis — Channel
  File 291," 6 August 2024 (PDF):
  https://www.crowdstrike.com/wp-content/uploads/2024/08/Channel-File-291-Incident-Root-Cause-Analysis-08.06.2024.pdf
  (executive summary: https://www.crowdstrike.com/wp-content/uploads/2024/08/Executive-Summary_Root-Cause-Analysis_Channel-File-291.pdf)
- [S3] Microsoft (David Weston), "Helping our customers through the
  CrowdStrike outage," 20 July 2024:
  https://blogs.microsoft.com/blog/2024/07/20/helping-our-customers-through-the-crowdstrike-outage/
- [S4] Delta Air Lines, Form 8-K (Item 7.01), 8 August 2024:
  https://www.sec.gov/Archives/edgar/data/27904/000168316824005369/delta_8k.htm
- [S5] Delta Air Lines, "Delta Air Lines Announces September Quarter
  2024 Financial Results," 10 October 2024:
  https://ir.delta.com/news/news-details/2024/Delta-Air-Lines-Announces-September-Quarter-2024-Financial-Results/default.aspx
  (10-Q Q3 2024 and 10-K FY2024 carry the same figures; originals on
  SEC EDGAR, CIK 27904.)
- [S6] Adam Meyers, written testimony, House Committee on Homeland
  Security, Subcommittee on Cybersecurity and Infrastructure
  Protection, hearing "An Outage Strikes: Assessing the Global Impact
  of CrowdStrike's Faulty Software Update," 24 September 2024:
  https://homeland.house.gov/wp-content/uploads/2024/09/2024-09-24-HRG-CIP-Testimony-Meyers.pdf
- [S7] Delta Air Lines, Inc. v. CrowdStrike, Inc., Complaint, Superior
  Court of Fulton County, Georgia, No. 24CV013621, filed 25 October
  2024 (copy consulted):
  https://johnbandler.com/wp-content/uploads/2024/12/2024-10-25-Complaint-Delta-v-CrowdStrike-GA-Fulton-Co.pdf
- [S8] CrowdStrike Holdings, SEC filings (legal-proceedings notes):
  Form 10-K FY2025 (filed 2025-03-05) and FY2026 (filed 2026-03-05);
  Form 10-Q for quarters ended 2025-04-30 (filed 2025-06-04, first
  DOJ/SEC disclosure), 2026-04-30 (filed 2026-06-04) and 2026-07-31
  (filed 2026-08-27), via SEC EDGAR (CIK 1535527). Litigation-status
  summaries cross-checked against: The Lawsuit Watch (updated
  2026-11-15) https://thelawsuitwatch.org/data-privacy-tech/crowdstrike-outage-lawsuit ;
  How It Unfolded timeline (status 2026-11-02)
  https://howitunfolded.com/incidents/crowdstrike-outage-2024/
- [S9] Tully JL et al., "Patient Care Technology Disruptions
  Associated With the CrowdStrike Outage," JAMA Network Open.
  2025;8(7):e2530226 (corrected 2025-08-13):
  https://pmc.ncbi.nlm.nih.gov:443/articles/PMC12276631/
- [S10] Cirium, "The CrowdStrike Outage: What Does It Mean for
  Airlines?" (72-hour count 16,896):
  https://www.cirium.com/thoughtcloud/crowdstrike-it-outage-what-does-it-mean-for-airline-industry/ ;
  IATA, "Global IT Outage" note (2024-07-26, Cirium 5,078 / 4.6%):
  https://www-ade.iata.org/contentassets/7eca924ee98c4b0c997cfb2f8d77b5c1/global-it-outage-20240726.pdf?csf=1&web=1&e=cXFyMd ;
  Business Travel News live updates (FlightAware figures):
  https://www.businesstravelnews.com/Global/Severe-Technical-Issue-Disrupts-Flights-Globally?utm_source=newsletter&utm_medium=email&utm_campaign=eltrdaily&oly_enc_id=7354G2967723E9B
- [S11] Parametrix Insurance, "CrowdStrike to Cost Fortune 500 $5.4b,"
  24 July 2024 (model; via Cybersecurity Dive / CIO Dive coverage):
  https://www.cybersecuritydive.com/news/crowdstrike-outage-fortune-500-companies-losses/722396/
- CIS / MS-ISAC, "Monitoring and Support During the CrowdStrike Falcon
  Outage" (911 centers, state recovery):
  https://www.cisecurity.org/insights/case-study/monitoring-and-support-during-the-crowdstrike-falcon-outage
- HFMA, "Massive CrowdStrike crash poses big issues for hospital and
  clinic operations" (AHA advisory; July 22 status):
  https://www.hfma.org/technology/cybersecurity/massive-crowdstrike-crash-poses-big-issues-for-hospital-and-healthcare-operations/
- DOT closure (June 2026): Travel Weekly
  https://www.travelweekly.com/Travel-News/Airline-News/DOT-ends-inquiry-of-CrowdStrike-crash-that-plagued-Delta ;
  Business Travel News
  https://www.businesstravelnews.com/Transportation/Air/dot-closes-delta-it-outage-investigation
- Shareholder suit: Insurance Journal (Reuters), 2024-08-01
  https://www.insurancejournal.com/news/national/2024/08/01/786457.htm ;
  BLB&G case page (lead plaintiff, consolidated complaint)
  https://www.blbglaw.com/cases-investigations/crowdstrike/_pdfx/crowdstrike.pdf
- DOJ/SEC disclosure: SiliconANGLE, 2025-06-04
  https://siliconangle.com/2025/06/04/crowdstrike-faces-federal-scrutiny-following-global-windows-outage/

---

## Facts grounded in the screening (verify against primary documents before running)

- 2024-07-19 04:09 UTC：错误的 Falcon 传感器配置更新使全球约 850 万台
  Microsoft Windows 设备崩溃（Microsoft 估计，占全部 Windows 机器
  <1%），扰动航空、医院、银行与应急服务。
- Delta 航空在 SEC 文件中披露五日取消逾 7,000 班次，收入损失 $380M
  ＋成本 $170M（合计约 $550M）。Parametrix 建模《财富》500 强
  （除 Microsoft）直接损失 $5.4B（医疗 $1.94B、银行 $1.15B、航空
  $0.86B）——**模型估计，非审计损失；作害数字标未核实**。
- CrowdStrike 自身根因分析（2024-08-06）承认内容更新无分阶段推出；
  高级副总裁 2024-09 向众议院国土安全委员会作证。Delta 2024-10
  起诉索赔逾 $500M——诉讼未决（截至 2026-11 仍在 discovery，
  见 §6.1）。

Primary sources to read in full at run time (do not run from the screening):
- CrowdStrike Preliminary Post Incident Review (2024-07-24) and Root
  Cause Analysis (2024-08-06) — [S1][S2] above.
- Microsoft blog (2024-07-20) — [S3].
- Delta Form 8-K (2024-08-08) and Q3 2024 results — [S4][S5].
- Meyers testimony (2024-09-24) — [S6].
- Delta complaint (2024-10-25) and the 2025-05-16 MTD order (order
  itself not yet read; summaries only) — [S7].
- Tully et al., JAMA Network Open (2025) — [S9].

## Exam questions a run would need to answer (not yet answered)

1. **026 规则下界的定位**：人数（约 850 万设备；受影响自然人数无
   一手计数，须先定以设备数还是以可数受影响者计）逾 026 上界，
   单位害多为数小时停机——积是人数 × 害型还是原始规模？须把害型
   分层（纯延误/不便、取消手术、911 中断、五日航空瘫痪）逐层计，
   不平均成一格。
2. **医疗害的入账边界**：取消/延误的手术与程序有文书，患者结局
   无文书——下游医疗延误计入害账还是切出，须先定；若计入，证据
   等级（网络测量为替代指标 [S9]）如何标注。
3. **持续时间的加权**：78 分钟推出窗口 vs 10 日长尾（99% 传感器
   7-29 在线）vs Delta 五日——026 之积是否含时长维度，或只含
   人数 × 害型。
4. **金额的三层纪律**：只有 Delta SEC 数字是一手计数；Parametrix
   $5.4B 为模型、「逾 $10B」为估计——害账只入第一层，模型层作
   旁证并标注（BD 分级纪律）。
5. **决策分段**：(i) 模板类型设计与测试段（2024-02 埋下 21/20
   不匹配，测试全用通配符）；(ii) 验证段（Content Validator 按
   声明值而非实际值验证）；(iii) 推出段（无分阶段、无客户控制，
   一次推全舰队）；(iv) 恢复段（逐机人工修复、Delta 的五日级联
   与其自身 IT 现代化争议——CrowdStrike 称 Delta 拒绝协助，Delta
   称更新未经测试；双列不裁）。每段分别裁。
6. **责账与制账的分工**：公司自查（RCA 六项认定）＋国会证词＋
   整改（分阶段环、客户控制、内容按代码审查）——自认与整改是否
   构成承认线交付；诉讼中（Delta 案 discovery）与股东案已驳回、
   乘客案上诉至最高法院待决，制裁线现状如何记（不预判判决）。

## Unverified — do not carry into a fact base

- 850 万为 Microsoft 估计，无第二一手计数；受影响自然人数无一手
  计数（Delta 1.3M/1.4M 为其客户数，双列）。
- 医疗结局（死亡/伤害）无文书——不得假设为零，亦不得虚构。
- 全球损失总额无审计计数；Parametrix 为模型，「逾 $10B」为估计。
- Delta–CrowdStrike 合同责任上限（MSA 条款）未读原文。

## Run cost note

机制文书优秀（一手 RCA＋SEC 文件＋国会证词），金额分层干净；单案
可跑。两个活程序须在开案时标注：Delta 案在 discovery（无庭期）、
乘客案最高法院请愿待决（No. 26-355）——判决可能在成案期间落地，
个人/公司账按待决处理。DOJ/SEC 信息请求仍在披露中（2026-06 10-Q
仍载），结局未明。与 Hertz/Cleo（同组下界中段探针，人数恰在两界
之间、文书最弱）互补：本案测害型加权，Hertz 测下界位置。
