# 案例 067 事实文件 — Hertz / Cleo 供应商数据泄露，利用于 2024-10 与 12 月，发现 2025-02-10，通知 2025-04-11

状态：案例 067（2026-11-29，Kaiyu 选定「Herz」）。事实底建于
2026-11-29 核实的备件 candidate-prep-hertz-cleo-2026-11-29.md。
分歧双列、未核实照录；总数两说（1,222,756 / 1,000,175）并列，
真实总数未核实；工伤赔偿细节只记类别。

## 范围说明

只锁这一次供应商泄露事件：Cleo 零日利用（2024-10 与 12 月）、发现、
分析、通知、监测回应与后续诉讼状态。不扩及 Hertz 的整体数据实践、
不扩及 Cleo 全部客户的泄露（同批受害者另案）。供应商与 Hertz 的
责任切分：泄露在供应商平台、Hertz 自身网络无取证证据受影响——
供应商选择/监督在本案范围之内，但记录内关于 Hertz 监督行为的
材料稀薄（Hertz 通知称 Cleo 已采取调查与处置步骤；「Hertz 已停用
该服务」为二手说法，未核实），故监督一格只按记录所能支持的记，
完备节点的落点（AH）停放（见登记册问题）。害的入账边界在本案定：
暴露本身（标识符落入未授权第三方）入账，身份盗窃的已实现损失
不入账（通知时无已确认滥用，其后无文书——未核实，非为零）。

## 一、事件如 Hertz 所述

**供应商与机制。** Cleo Communications US LLC 是「a vendor that
provides a file transfer platform used by Hertz for limited
purposes」。2025-02-10 Hertz 确认其数据被未授权第三方获取，该
第三方据 Hertz 理解于 2024 年 10 月与 12 月利用了 Cleo 平台的零日
漏洞。「Importantly, there is no forensic evidence to date that
Hertz's own network was impacted by the Event」[S1]。受影响品牌为
Hertz、Dollar 与 Thrifty [S1]。

**时间线（Hertz 自家日期 [S1]）。** 利用于 2024 年 10 月与 12 月；
2025-02-10 确认获取；2025-04-02 数据分析完成；通知信自
2025-04-11 起寄发，电邮通知、网站通知与 USA Today 法律通告定于
2025-04-14 [S1]。俄勒冈清单记泄露日为 10/27/2024、发现日为
2/10/2025 [S3]；印第安纳报告记泄露发生 10/27/2024、通知发送
4/11/2025 [S2]。2024 年 12 月的利用在所读一手来源中无日级日期。

**CVE 关联（Hertz 自家脚注）。** Hertz 的内布拉斯加函正文不点名
CVE，脚注 1 写道：「Hertz understands that it was one of many
companies that was impacted by the zero-day vulnerabilities in the
Cleo platform. For more information about these vulnerabilities,
please see https://nvd.nist.gov/vuln/detail/CVE-2024-50623 and
https://nvd.nist.gov/vuln/detail/CVE-2024-55956」[S1]。Hertz 未说明
哪一漏洞被用于其文件、10 月与 12 月是否用了不同漏洞。

**威胁行为者。** Hertz 通知未点名任何团伙 [S1]。报道将 2024 年
12 月的 Cleo 攻击归因于 Cl0p 勒索团伙（The Register，2025-04-15，
引 Cleo 对 Harmony、VLTrader、LexiCom 针对 CVE-2024-50623 的修补、
其后 CVE-2024-55956 绕过初始补丁；Malwarebytes 报道将 Hertz 泄露
与 Cl0p 相连）。Cl0p 归因为报道级，非官方记录；CISA 目录不点名
受害者 [S6]。

**英国个人。** Hertz 另发布了面向英国个人的「Notice of Data
Incident」（hertz.com）：英国个人所涉信息可能含姓名、联系方式、
出生日期、驾照信息与支付卡信息。所读来源未给英国计数；下述州
清单计数为美国申报，不量化任何英国人群。

## 二、计数（按监管者，分歧双列）

Hertz 自家通知未给数字 [S1]。两份州记录给出总数，相差 222,581。
两者同列同一通知（发送 2025-04-11、泄露日 2024-10-27、申报人
「The Hertz Corporation obo Hertz Dollar and Thrifty」）。所读
来源无一解释差异；真实总数标未核实。

| 记录 | 所计 | 数字 | 核实 |
| --- | --- | --- | --- |
| 印第安纳 AG，2025 数据泄露年报 [S2] | 受影响总人数 | 1,222,756 | 一手行直读：「The Hertz Corporation obo Hertz Dollar and Thrifty 4/11/2025 10/27/2024 12307 1222756」 |
| 印第安纳 AG [S2] | 印第安纳居民 | 12,307 | 同行 |
| 俄勒冈 DOJ，消费者数据泄露清单 [S3] | Number Affected | 1,000,175 | 一手行直读：报告 04/11/2025、泄露 10/27/2024、发现 2/10/2025、通知发送 4/11/2025 |
| 华盛顿 AG，数据泄露通知目录 [S4] | 华盛顿居民 | 19,297 | 一手目录条目（报告 04/11/2025） |
| 特拉华 DOJ，数据安全泄露数据库 [S5] | 特拉华居民 | 3,118 | 一手数据库条目（报告 04/11/2025 – 04/21/2025；泄露日字段空白） |

**俄勒冈自家但书。** 俄勒冈清单写明：「These reports represent the
information given by an entity in their initial breach report to
the Oregon DOJ. Supplemental notices are processed internally, but
updates to the affected numbers, etc. are not reflected in this
public database」[S3]。故俄勒冈数字是 Hertz 初报中的数字，非维持
更新的总数。222,581 之差是初报与更新之差、计数人群之别还是
错误，所读来源无一说明——不以裁断调和。

**二手印证（非一手）。** 两家读取州清单的聚合站（cisonews.net，
2026-11-11 据公开记录汇编；claimmoney.com，2026-11-19 更新）精确
复现上列印第安纳与俄勒冈数字。claimmoney 另称 Hertz「reported
1,222,756 affected people to Delaware and Indiana」——即特拉华
申报亦载 1,222,756 全州总数。特拉华公开数据库本身只显示 3,118
居民数 [S5]；特拉华申报中的全州总数未对特拉华 PDF 核实。

**其他州通知（存在据二手聚合；计数未对一手清单核实）。** 样本信/
通知亦申报于加利福尼亚 AG（样本信日期 4-11-25，oag.ca.gov）、
爱荷华 AG、佛蒙特 AG、蒙大拿 AG、马萨诸塞 AG、新罕布什尔 AG 与
罗得岛 AG（据 acidpeak.com / claimdepot 对州门户的汇编）。该等
汇编中的二手居民计数：德克萨斯 96,665；马萨诸塞 34,452；
新罕布什尔 4,657；缅因 3,409；蒙大拿 1,822；加利福尼亚「at least
500」。本轮核查未对任一对其一手清单核实；按未核实处理（见
第八节）。

**泄露清单主张（未核实，不载入）。** databreach.com 声称一份与本
事件相连的 5,333,838 行清单（2025-04-30 加入，「estimated attack
date」2025-04-10）含字段计数（电邮地址 5,333,838；姓名
1,493,761 等）。此为第三方泄露站主张，非监管者或 Hertz 数字；
记录于此仅为免被误作计数。

## 三、数据类型

据 Hertz 内布拉斯加函 [S1]：「the personal information involved
in the Event may include name, contact information, date of birth,
payment card information, driver's license information and
information related to workers' compensation claims. In addition,
a very small number of individuals may have had their Social
Security number or other government identification numbers,
passport information, Medicare or Medicaid ID (associated with
workers' compensation claims) or injury-related information
associated with vehicle accident claims impacted by the Event。」
样本个人信对每人给「name, contact information + Data Elements」，
因收信人而异 [S1]。

华盛顿 AG 目录条目列：Name; Social Security Number; Driver's
License or Washington ID Card Number; Full Date of Birth; Military
ID Number; Passport Number; Health Insurance Policy or ID Number;
Other [S4]。特拉华申报的类别（据对 DE 门户的二手读取）另含带安全
码的金融账户/卡号。类别清单因各州表格索取其自家法定类别而异；
Hertz 函自家措辞（上）为控制性描述。

工伤赔偿索赔细节（及对极少数人，Medicare/Medicaid ID 与事故伤害
信息）为健康邻近信息——此处只记类别。多少人涉 SSN/护照/政府 ID
数据，所读一手来源无一陈述（「a very small number」为 Hertz 唯一
量化 [S1]）。

## 四、回应

**监测。** Hertz 已聘 Kroll 为可能受影响者免费提供两年身份监测
服务（单机构信用监测、欺诈咨询、身份盗窃修复，据样本信）[S1]。
英国通知提供同样的两年 Kroll 监测。

**无滥用措辞（原文）。** Hertz 内布拉斯加函：「while Hertz is not
aware of any misuse of personal information for fraudulent purposes
in connection with the Event, out of an abundance of caution, Hertz
has secured the services of Kroll...」[S1]。样本个人信：「While
Hertz is not aware of any misuse of your personal information for
fraudulent purposes, we encourage you... to remain vigilant...」
[S1]。截至本核查，所读来源中无已确认滥用在案；该陈述为 Hertz
所作，日期 2025-04-11。

**其他已述步骤。** Hertz 确认 Cleo 已采取步骤调查并处置漏洞；
Hertz 已向执法机关报告事件并向监管者报告 [S1]。一家二手来源
（leakdata.io）称 Hertz 已停用受影响的 Cleo 服务；本核查未对
Hertz 一手陈述核实。

## 五、Cleo 零日（CISA KEV，一手）

CISA 已知被利用漏洞目录列两漏洞，均在 Cleo Harmony、VLTrader 与
LexiCom（托管文件传输产品），均标「Known」用于勒索活动 [S6]：

- **CVE-2024-50623** —「Cleo Multiple Products Unrestricted File
  Upload Vulnerability」：不受限文件上传与下载，可致以提升权限
  远程代码执行。2024-12-13 入 KEV；到期日 2025-01-03 [S6]。NVD
  发布 2024-10-28（二手：kev.5sn.com / stack.watch）；影响 5.8.0.21
  之前版本；Cleo 2024 年 10 月补丁（5.8.0.21）处置之。
- **CVE-2024-55956** —「Cleo Multiple Products Unauthenticated File
  Upload Vulnerability」：不受限文件上传，未认证用户可利用
  Autorun 目录默认设置导入并执行任意 bash 或 PowerShell 命令。
  2024-12-17 入 KEV；到期日 2025-01-07 [S6]。影响 5.8.0.24 之前
  版本；其绕过了针对 CVE-2024-50623 的 5.8.0.21 补丁（二手：
  The Register 2025-04-15；Huntress 经 Bitsight KB：自 2024-12-03
  起对已修补至 5.8.0.21 的系统利用；Cleo 推出 5.8.0.24）。

Hertz 的泄露在此记录上映射两漏洞之对、非单一漏洞：Hertz 自家
脚注引两 CVE [S1]，Hertz 描述利用在 2024 年 10 月（与
CVE-2024-50623 窗口一致）与 2024 年 12 月（与 CVE-2024-55956
绕过波一致）。哪一漏洞取了哪些 Hertz 文件，Hertz 与 CISA 均未
陈述。Cleo 自家通告文本本核查未读（Cleo 经其支持门户发布通告）；
CISA/NVD 条目与 Hertz 脚注为所据一手记录。

## 六、诉讼与监管行动状态（截至 2026 年末）

**集体诉讼（一手：Hertz 10-Q [S7]）。** Hertz Global Holdings
截至 2026-09-30 季度 10-Q（2026-11-05 申报），注 12「Data
Breach Claims」：2025-04-15 Zain Jiwani 向美国伊利诺伊北区
西区（Rockford, IL）对 Cleo Communications U.S., LLC 与本公司
提起集体诉讼，指控未妥善保护数据的过失、默示合同违反与不当
得利。其后十宗同类集体诉讼短期内提起并最终移送同一法院。
被告回应被中止至原告与 Cleo 于 2026-06-30 调解结束。「The
plaintiffs and Cleo conditionally settled all claims against all
defendants at the mediation。」原告于 2026-07-31 提出合并诉状，
将本公司（Hertz）撤出被告。「Plaintiffs' motion for preliminary
approval of the classwide settlement agreement was granted on
September 28, 2026。」10-Q 未给和解金额、索赔截止日或和解网站
[S7]。

**初步批准日期的二手分歧。** claimmoney.com 的时间线列 Jiwani 及
四宗同案（Jonte、Anderson、Bowers、Sheth）「class settlement
preliminarily approved on Jul 10, 2026」，引 CourtListener 案卷。
该日期早于 10-Q 中的 2026-07-31 合并诉状，不可能与 10-Q 的
2026-09-28 初步批准为同一事件。10-Q 为一手来源；2026-07-10
日期记为未核实二手（见第七节）。（勿与 Hertz 另一证券集体诉讼
Doller v. Hertz Global 混淆——该案 2026-03-12 原则和解、
2026-10-02 初步批准，据同一 10-Q——与本泄露无关 [S7]。）

**监管执法。** 截至 2026-11-29，所查来源中未见就本泄露的任何
总检察长执法行动、同意令或监管和解。Hertz 10-Q 在「Data Breach
Claims」下披露集体诉讼，未提本事件的任何监管程序 [S7]。（就
爱荷华申报的律所「investigation open」页为律师广告，非监管
行动。）此为未见结果，照此记录，非无调查存在的证明。

**成案时补查（2026-11-29）。** 就「Jiwani Cleo Hertz class action
settlement final approval 2026」检索：最新一手仍为 2026-11-05
申报的 Q3 10-Q（初步批准 2026-09-28）；未见终局批准、和解金额
或索赔截止日的后续披露。另见 Hertz 第二起供应商泄露（IDScan.net，
2026-09，报道级）——不在本案范围锁内，只作活观察点。

## 七、分歧（双列，归因）

1. **受影响总数：1,222,756（印第安纳 AG [S2]）vs 1,000,175
   （俄勒冈 DOJ [S3]）**——同一通知、同一泄露日（2024-10-27）、
   同一通知日（2025-04-11）；差 222,581 在所读来源中无解释。
   俄勒冈清单只载初报数字、不随补充更新 [S3]。真实总数未核实。
2. **泄露日期：2024 年 10 月（IN/OR 记录日级 10/27/2024）与 2024
   年 12 月（无日级日期）**——Hertz 描述两个利用月份 [S1]；州
   清单记单一泄露日 10/27/2024 [S2][S3]。10 月与 12 月是否取了
   同一批文件未陈述。
3. **初步批准日期：2026-09-28（Hertz 10-Q [S7]）vs 2026-07-10
   （claimmoney，引 CourtListener）**——见第六节。
4. **数据类别清单因州表格而异**（WA 列 SSN/军人 ID/健康保险 ID 为
   类别 [S4]；Hertz 函将 SSN/政府 ID/护照/Medicare-Medicaid/伤害
   数据限于「a very small number」[S1]）——表格驱动，不必然矛盾。
5. **泄露清单行数 5,333,838（databreach.com）** vs 监管总数约
   1.0–1.22M——前者为未核实第三方主张；不载入。

## 八、未核实——未经进一步核查不得带入事实底

- 受影响真实总人数（222,581 之差无解释；Hertz 通知未给数字）。
- 特拉华申报本身是否陈述 1,222,756 为全州总数（二手：
  claimmoney/breachedvia；DE 公开数据库只显示居民数）。
- IN/WA/DE 以外各州居民数（TX 96,665；MA 34,452；NH 4,657；ME
  3,409；MT 1,822；CA ≥500——皆二手，出自 claimdepot/acidpeak
  汇编，未对一手清单读）。
- 多少人涉 SSN、护照、政府 ID、Medicare/Medicaid ID 或事故伤害
  数据（仅「a very small number」）。
- 10 月与 12 月各用哪一 CVE 对 Hertz 文件；同一批文件是否被取
  两次。
- 威胁行为者归因（Cl0p 据报道；Hertz 未点名任何团伙）。
- Hertz 是否停用 Cleo 平台（仅二手）。
- 集体和解金额、类别定义、索赔截止日与终局批准状态（10-Q 均未
  给；仅初步批准）。
- claimmoney 的「Jul 10, 2026」初步批准日期。
- 2025-04-11 之后任何已确认滥用（Hertz 无滥用陈述日期为
  2025-04-11；未读其后 Hertz 陈述）。
- 英国受影响计数（英国通知存在；所读来源无数字）。
- Cleo 自家通告文本（未读；以 CISA/NVD 为据）。

## 九、决策时间线

| 日期 | 事件 | 来源 |
| --- | --- | --- |
| 2024-10（州记录 10/27） | 第一波利用（CVE-2024-50623 窗口） | [S1][S2][S3] |
| 2024-10-28 | CVE-2024-50623 NVD 发布；Cleo 补丁 5.8.0.21 | [S6]（NVD 日二手） |
| 2024-12-03 起 | 第二波利用：CVE-2024-55956 绕过 5.8.0.21 补丁（二手：Huntress 经 Bitsight KB） | [S6] 及二手 |
| 2024-12-13 / 12-17 | 两 CVE 先后入 CISA KEV | [S6] |
| 2024-12-（无日级） | Hertz 文件第二波被利用 | [S1] |
| 2025-02-10 | Hertz 确认数据被未授权第三方获取 | [S1][S3] |
| 2025-04-02 | Hertz 数据分析完成 | [S1] |
| 2025-04-11 | 通知信寄发；州 AG 申报（IN/OR/WA/DE） | [S1]–[S5] |
| 2025-04-14 | 电邮/网站通知与 USA Today 法律通告（定于） | [S1] |
| 2025-04-15 | Jiwani 集体诉讼（N.D. Ill. 西区） | [S7] |
| 2026-06-30 | 原告与 Cleo 调解：附条件和解全部索赔 | [S7] |
| 2026-07-31 | 合并诉状将 Hertz 撤出被告 | [S7] |
| 2026-09-28 | 集体和解初步批准 | [S7] |
| 2026-11-05 | Hertz Q3 10-Q 申报（最新一手；无终局批准/金额） | [S7] |

## 来源索引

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
