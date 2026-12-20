# Case 029 事实底稿：FTX/Alameda 客户资金挪用、2022 年 11 月崩塌、SDNY 审判与破产偿付机

> 本卷仅记事实与出处，不含框架裁断。范围按命题限定：FTX 集团结构与治理、客户资金挪用机制（North Dimension 通道与代码级特权）、2022 年 11 月 2–17 日崩塌、*US v. Bankman-Fried*, 22-cr-673（SDNY）审判量刑、守门者（投资者、审计师、律所、推广人）与监管线、Chapter 11 财产追回与 2025–2026 年实际分配、改革余波。
> 主要原始来源：John J. Ray III 首日宣言（Declaration of John J. Ray III, Doc 24, Case No. 22-11068, Bankr. D. Del., 2022-11-17）及债务人中期报告（First/Second Interim Reports, 2023）；SDNY 庭审记录与判决（22-cr-673, Judge Lewis A. Kaplan）；DOJ/SEC/CFTC 新闻稿与诉状（2022-12-13 起）；审查员 Robert J. Cleary 报告（ECF 15545 等，2024）；FTX Recovery Trust 分配公告（PR Newswire, 2025–2026）；确认计划文本（D.I. 26404-1）与 Digital Assets Estimation Order（2024-02-07）。
> 分歧数字一律双列并注明各方口径；未能双源核实者集中列入文末「未能核实清单」。命题（任务简报）中与一手文件不符的前提已在相应条目与文末清单中逐项纠正。

---

## 一、集团结构与治理

### 1.1 创立与迁址

- **Alameda Research** 由 Sam Bankman-Fried（下称 SBF）创立于 **2017 年**（月份三说并列：**October 2017**（起诉相关综述）／**November 2017**（时间线综述）／**Fall 2017**（The Block 时间线））。Alameda Research LLC 股权：SBF 约 **90%**、Gary Wang（Zixiao Wang）约 **10%**（Ray 首日宣言 ¶10、¶22，下称「Ray 宣言」）。
- **FTX** 由 SBF 与 Gary Wang 创立、**2019 年 5 月**开始运营。注：Ray 宣言 ¶33 将创办人列为「Bankman-Fried, Wang **and Singh**」三人，与通行的两人说法不同，双列备查。FTX Trading Ltd. 注册于 **Antigua and Barbuda**，总部 2019–2021 年在 **Hong Kong**，**2021 年 9 月**迁至 **Bahamas（Nassau）**。

### 1.2 集团规模与股权集中

- Ray 宣言将集团分为四个 Silo：**Dotcom Silo**（FTX.com）、**WRS Silo**（FTX US 等，West Realm Shires）、**Alameda Silo**、**Ventures Silo**（¶9）。
- 申请日（2022-11-11，WRS Inc. 为 11-14）一同申请 Chapter 11 的实体数，口径三列：**约 130 家**「additional affiliated companies」（FTX 2022-11-11 新闻稿）；FTX Trading Ltd. + **101 affiliated debtors**（Kroll 案件页转述）；**160-plus business units**（CoinDesk 2022-11-18，口径为业务单元而非债务人）。命题所称「约 130 entities」与新闻稿口径一致。
- 股权集中度（Ray 宣言 ¶10，均为约数）：SBF 直接持 WRS Inc. 约 **53%**、间接持 FTX Trading Ltd. 约 **75%**、直接持 Alameda Research LLC 约 **90%**；除创办人外无单一外部投资者持任一 Silo 超过 **2%**。FTX Trading Ltd. 约 600 名第三方股东合计约 25%。
- 明示**排除**在 Chapter 11 之外者：LedgerX LLC、FTX Digital Markets Ltd.、FTX Australia Pty Ltd.、FTX Express Pay Ltd.（FTX 2022-11-11 公告；详见 §6.1）。

### 1.3 FTT 代币

- FTT 为 FTX 自行发行的交易所代币，2019 年推出（日期双列：**May 5, 2019**（Wikipedia 表）／**May 8, 2019**（The Block 时间线））。
- 2022-06-30 Alameda 资产负债表（CoinDesk 2022-11-02 公布，见 §3.1）：总资产 **$14.6B**，最大单项为 **$3.66B「unlocked FTT」**，另有 **$2.16B「FTT collateral」**与 **$292M「locked FTT」**；同期流通中 FTT 总市值约 **$5.1B**。FTT 相关合计口径双列：$3.66B + $2.16B = **约 $5.8B**（多家通行表述）；加 locked 部分则约 **$6.1B**。
- Alameda/FTX 钱包控制 FTT 供应量的比例：仅有二手转引的 Nansen 链上分析称约 **90%**，未直读 Nansen 原报告，列入未能核实清单。

### 1.4 Ray 首日宣言的治理发现（2022-11-17，原文照录大意）

- 总定性（¶5）："**Never in my career have I seen such a complete failure of corporate controls and such a complete absence of trustworthy financial information as occurred here.**"并称控制权集中于「a very small group of inexperienced, unsophisticated and potentially compromised individuals」。
- Ray 自述资历（¶4）：40 余年法律与重整经验，曾任多家「largest corporate failures」的 CRO/CEO，监督过涉及 criminal activity 指控的情形，括注 **(Enron)**。Ray 与 Enron 的关联经多源核实：其曾任 Enron 破产后 chairman/CEO 及 Enron Creditors Recovery Corp. 主席，负责债权人追偿；追偿金额按口径四列——**逾 $25B**（Wilmington University 简介）／**$23B 清算、回收逾 50 cents**（Reuters 转述）／**逾 $20B**（CoinDesk）／**$828.9M**（Wikipedia 引其本人说法，仅指该 litigation 实体分配额，范围不同）。
- **董事会**（¶46）：集团多家公司「did not have appropriate corporate governance. I understand that **many entities, for example, never had board meetings**.」（宣言重点提及 Antigua/Bahamas 实体；命题所称逐一点名 FTX、Alameda、WRS「从未开董事会」未在一手文件中找到，见未能核实清单。）¶48 称新任董事的任命使集团「for the first time」获得适当的公司治理。
- **现金管理**（¶50）：无集中现金控制，无准确的银行账户及签字人清单；申请日可近似核实的现金合计 **$564,406,305**（¶52 表）。
- **会计**（¶58）："The Debtors **do not have an accounting department and outsource this function**."（命题所引「auditing whatsoever」短语不在首日宣言中；「lacked any **internal audit function whatsoever**」出自 2023-04-09 的 First Interim Report，见 §1.5。）
- **人事**（¶59）：无法编制申请日完整员工名单及雇佣条款。
- **支出审批**（¶62）：员工经在线 chat 平台提交付款请求，由一组主管「**approved disbursements by responding with personalized emojis**」。
- **巴哈马房产**（¶63）：「corporate funds of the FTX Group were used to purchase homes and other personal items for employees and advisors」，部分交易无贷款文件，部分房产登记于员工与顾问**个人名下**。宣言此处**未给出金额**（金额各口径见 §2.4(iv)）。
- **数字资产托管与特权**（¶65）：SBF 与 Wang 控制主要业务的数字资产访问；不可接受做法包括以 unsecured group email account 作 root user 存取 private keys、无链上头寸的每日对账、「**the use of software to conceal the misuse of customer funds**」、「**the secret exemption of Alameda from certain aspects of FTX.com's auto-liquidation protocol**」。
- **记录留存**（¶71）：SBF 经常使用设定为短期 auto-delete 的通讯应用并鼓励员工照做，FTX.com 存在「absence of lasting records of decision-making」。
- **申请日异常转移**（¶66）：申请日发生至少 **$372M** 未授权转移，另有约 **$300M** FTT 于申请日后被未授权来源 dilutive minting（详见 §3.7 的分项记录）。

### 1.5 内部人贷款（Ray 宣言引 2022-09-30 未审计报表）

- Alameda Silo 2022-09-30 合并报表：总资产 **$13.46B**，其中 Loans Receivable, Related Party 约 **$4.1B**（¶23–¶24）。主要构成（宣言脚注）：Euclid Way Ltd. 贷予 Paper Bird Inc. **$2.3B**；Alameda Research Ltd. 贷予 **Bankman-Fried $1B**、贷予 **Nishad Singh $543M**、贷予 **Ryan Salame $55M**。四笔合计 $3.898B，宣言原文为「consisted **primarily** of」——差额未逐项列明。
- Ray 同时声明该 9-30 报表系 SBF 控制期间编制的未审计报表，「I do not have confidence in it」（¶23）。
- 另一口径：Ray 2022-12-13 国会证词被转述为集团对内部人的贷款与付款「exceeded **$1.5 billion**」——与 $4.1B 关联方应收口径不同，并列。

### 1.6 后续 Ray 报告的治理补充（非首日宣言）

- **First Interim Report（2023-04-09）**：集团缺乏独立或有经验的财务、会计、人力、信息安全人员，「**lacked any internal audit function whatsoever**」，董事会监督「effectively non-existent」；**56** 个实体从未编制财务报表，**35** 个实体以 QuickBooks 为主要会计系统，约 **80,000** 笔交易滞留在 QuickBooks「Ask My Accountant」账户；CFO、chief risk officer、global controller、chief internal auditor 在部分或全部关键实体缺位。
- 同报告引 SBF 内部通讯自述：「Alameda is unauditable… we are only able to ballpark what its balances are… We sometimes find **$50m** of assets lying around that we lost track of」。

---

## 二、挪用机制

### 2.1 通道一：客户法币存入 Alameda 控制账户（North Dimension）

- SEC 诉状（¶36, 1:22-cv-10501）将转移路径归纳为二：(1) 指示 FTX 客户将法币存入 **Alameda 控制的银行账户**；(2) 使 Alameda 动用以客户资产供资的 virtually limitless「line of credit」。
- **North Dimension Inc.** 为 Alameda 子公司，其网站未披露与 Alameda 的关联；SEC 诉 Ellison & Wang 案（¶39）指 Ellison 知悉 SBF 指示 FTX 让客户汇款至 North Dimension，以掩盖资金进入 Alameda 控制账户。自 FTX 运营之初（约 2019 年 5 月）至至少 2021 年，客户法币存入 Alameda 控制账户（同诉状 ¶38）。
- 为何如此（庭审证词）：开发人员 Adam Yedidia 作证，他起初以为客户存款进入 FTX 银行账户，后得知 **FTX 开立银行账户有困难**，存款改入 North Dimension 名下、由 Alameda 控制的账户，客户被指示汇往该账户且不知其与 Alameda 的关系；约 2021 年末 FTX 才开成自有银行账户，此后仍有部分客户存款继续流入 Alameda 控制账户（Yedidia testimony, 2023-10-05）。
- 银行为 **Silvergate**：Silvergate 于 2018、2019 年为 Alameda 开户，**2021 年 4 月**为 North Dimension Inc. 开立 non-custodial 及 SEN 账户；其记录中逾 **1,400** 笔 incoming wires 明确标注「FTX」而收款账户为 Alameda/North Dimension（FTX Recovery Trust v. Silvergate 诉讼文件，Case 24-12157-KBO Doc 67, filed 2026-09-01——诉讼主张方文件）。单笔示例：2021-09-08，**$73M** 客户存款进入 North Dimension 在 Silvergate 的账户，同日经多层账户转入 Alameda（GDA Complaint ¶59）。
- Second Interim Report（2023-06-26）对 North Dimension 的定性：SBF 向金融机构虚假称 North Dimension 经营「a cryptocurrency trading business」，实际无业务运营、无员工。
- 金额口径：SEC 称存入 Alameda 控制账户的客户资产达「**more than $8 billion**」，该负债在 FTX 内部被记于「**fiat@ftx.com**」账户以隐藏。命题所给「~$8.3B 经 North Dimension」未能以任何一手或权威二手来源核实——$8B+ 为 Alameda 控制账户的总额口径，非 North Dimension 单独数，见未能核实清单。另一通道：集团另以 FTX Digital Markets 账户作 pass-through，将至少 **$5.4B** 客户存款 funnel 至 FTX Trading（Second Interim Report 经 Legal500 转述）——与 North Dimension 通道为不同路径，不可混加。
- fiat@ 负债的再隐藏（CFTC 诉状）：SBF 指示将 Alameda 约 **$8B** 负债转至一个不带 @alameda-research.com 标识的客户账户，SBF 称之为「our Korean friend's account」，系统备注为「FTX fiat old」。
- Yedidia 证词的佐证细节：其参与的自动化代码有 bug 使 Alameda 负债被夸大 $500M，约六个月后（2022 年 6 月中）修复；修复时 fiat@ftx.com 记录的 Alameda 负债为 **$16 billion**。

### 2.2 通道二：代码级特权（allow_negative 与 $65B 额度）

- **Gary Wang 证词**（2023-10-05/06）：Alameda 获特殊特权——巨额信用额度、无限提款、可持负余额；「unlimited funds」来自 FTX 客户。**allow_negative** 标记于 **2019 年 7 月**（FTX 上线后数月）由 Nishad Singh 按 SBF 指示、与 Wang 一同写入代码，使 Alameda 可在余额为负时继续交易而不触发 auto-liquidation；其他客户受 liquidation engine 约束。Alameda 亦被豁免于自动清算风险引擎（与 Ray 宣言 ¶65「secret exemption」互证）。
- 额度终值双列：**$65 billion**（TechCrunch 庭审报道）／**$65.3 billion**（The Block 庭审报道，并称额度经多次上调「from a few million, to a few hundred million, then one billion」，且 Alameda 免付该额度利息）。对照组：FTX margin lending 系统全体用户合计约 **$2B**，无其他客户额度达 $1B（Wang 证词）。
- Wang 称 2020 年初一次数据库查询显示 Alameda 余额为负 **$200M**，而当时 FTX 收入为 $150M。至破产时 Alameda 已提取 **$8 billion**（Wang 证词）。Wang 的复盘口径：Alameda 共欠 FTX 约 **$11B**（主账户约 $3B borrows + fiat@ 负债 $8B）（The Block 庭审报道）。
- SEC 定性（2022-12-13）：Alameda 获「virtually unlimited 'line of credit'」，由平台客户供资，且被 exempt from certain key FTX risk mitigation measures。CFTC 定性：代码含「allow negative flag」，使 Alameda 可提取约 **$8B** 客户存款。

### 2.3 缺口规模（按来源与时点分列，不可混用）

| 数字 | 口径 | 来源 |
|---|---|---|
| ~$10B transferred；at least $1B missing | 2022-11 早期报道的 FTX→Alameda 转移估计 | Reuters, 2022-11-12 |
| **over $8B** misappropriated（客户）；投资人 $1.7B；贷款人 $1.3B | 刑事案件量刑损失认定（Judge Kaplan） | DOJ 量刑新闻稿, 2024-03-28 |
| **~$8.7B** misappropriated as of petition date，其中逾 $6.4B 为 cash/stablecoins | 破产财产方截至申请日的客户资产缺口 | Second Interim Report, 2023-06-26 |
| **$8.9B**；估计区间 $8.9B–$10B | 「Korean friend」账户应付额；高管 2022-08 私下估计的 fiat 缺口 | Second Interim Report / CFTC 诉状 |
| **$13B–$14B**（2022 年 6 月约 $13.25B、9 月 $13.7B、其后 $14B） | Alameda 自 FTX 的**总借款额（gross borrows）**，非净缺口 | Ellison 证词, 2023-10-10/11 |

### 2.4 资金用途

**(i) 风险投资**：Ray 国会证词预备稿（2022-12-13）：集团在 2021 年末至 2022 年的「spending binge」中约 **$5 billion** 用于收购业务与投资。FT 公布的 Alameda venture portfolio 表格（2022-11 SBF 求援时用作抵押物）：近 **500** 项非流动投资、分属 10 家控股公司、总值逾 **$5.4B**。另：Alameda 借 FTX 资金 **$2.1B** 完成回购 Binance 所持 FTX 股权（Ellison 证词）。

**(ii) 内部人贷款（用途口径，与 §1.5 报表口径分开）**：Ellison 证词：至 2022 年年中，她得知 Alameda 有 **$5 billion** 贷予 SBF 及其他 FTX 内部人/关联实体，用途包括 venture investments 与政治捐款。另一庭审展品（2022-09「intercompany stuff」表）追踪的关联方贷款合计 **$8.2 billion**，含贷予 Salame $35M、贷予 Gabriel Bankman-Fried 的非营利组织 Guarding Against Pandemics $20M。三口径（$4.1B/$5B/$8.2B）时点与范围不同，并列。

**(iii) 政治捐款**：见 §4.6。

**(iv) 巴哈马房地产（口径分歧显著，全列）**：**$256.3M / 35 处**（巴哈马清算人向特拉华法院提交文件，2022-12）；约 **$255M / 52 处**（PwC 合伙人 affidavit, 2023-02-08，含以员工个人或 SBF 亲属名义登记者）；至少 **19 处 / 近 $121M**（Reuters 对房产记录的独立盘点，范围最小）；「**$300 million**」（FTX 律师陈述口径）。

**(v) 偿还 Alameda 第三方贷款人（2022 年 6 月起）**：Alameda 大部分第三方借款为 open-term（贷款人可随时 recall）。2022 年 6 月，Genesis 要求归还的数额先后为 **$250M → $400M → $500M**（Ellison 证词展示的 Telegram 记录；为不同时点的请求，不可相加）。Ellison 证词：当时 Alameda 自 FTX 借款约 $13B，另有逾 **$1.3B** open-term loans 自 Genesis 等第三方；SBF 指示以 Alameda 在 FTX 的信用额度（即客户资金）偿还被 recall 的贷款。Ellison 概括：「Alameda took **several billion dollars** from FTX customers and used it for its own investments」及偿还贷款人。2022 年 9 月时 Alameda 的贷款人名单包括 BlockFi、Voyager Digital、Celsius（三者其后均破产）。

### 2.5 Ellison 的七份替代资产负债表（Genesis 事件，2022-06-19）

- 起因：Genesis 借贷主管 Matthew Ballensweig 要求更新的 Alameda 资产负债表。Ellison 证词称 SBF 说「don't send the balance sheet to Genesis」，理由是「We were borrowing **$10 billion** from FTX, and we had **$5 billion** in loans to our own executives and affiliated entities」。
- Ellison 原话（庭审记录转引）：「He told me to come up with alternative ways to present the information. He wanted me to conceal things on our balance sheet. So **I prepared seven different balance sheets**.」
- 内部真实版数字（转述略有出入，全列）：内部表显示 Alameda 借自 FTX 客户 **$9.9 billion**、另有贷予高管 **$4.6 billion**（Unchained 转述庭审）；Ellison 当时计算的借自 FTX 客户总额 **$13.25 billion**（内部标注「FTX borrows」）；另一庭审综述作内部负债约 $12B（open-term $1.8B + fixed-term $2.9B），liquid assets 约 $3B。
- 实际发送版：SBF 选定第 **7** 个版本发送 Genesis；该版**删去「FTX borrows」行项**，未披露 **$9.9 billion** owed to FTX customers，目的为使 Alameda 显得杠杆更低、风险更小（The Block、Unchained 一致）。一说发送版列示 total liabilities $10.3B 而实际约 $15B（单一二手来源，待核级）。命题所给「隐藏 ~$7B」未找到任何来源支持——庭审来源一致指向 **$9.9B**（Ellison 口头概括为「$10 billion」），见未能核实清单。

### 2.6 2021 年审计

- 分工：**Armanino LLP** 审计 WRS Silo（FTX US）；**Prager Metis CPAs** 审计 Dotcom Silo（FTX Trading Ltd.）；审计年度含 2020 与 2021 年，两家 2021 年度报告均于 **2022 年 3 月末**签发。意见类型据二手分析一致口径为两家均出具 **unqualified opinions**（本轮未直读审计报告原件，见未能核实清单；审计师执法见 §5.2）。
- 内控意见缺失：两份 2021 报告均未对 internal controls over financial reporting 发表意见，均载明理解内控仅为设计审计程序之目的（CoinDesk 2022-11-18 引报告原文）。
- 被审计财务数据（一说）：FTX Trading 2021 GAAP net income **$386.5M**（2020：$17.7M）；FTX US 2021 GAAP loss **$66.7M**；两实体 2021 年合计收入 **$1.08B**（per audit）。
- Ray 宣言 ¶55–¶57：其对该等经审计报表「have substantial concerns」，「I do not believe it appropriate for stakeholders or the Court to rely on the audited financial statements」；未找到 Alameda Silo 与 Ventures Silo 的**任何**经审计财务报表。


---

## 三、崩塌两周（2022 年 11 月 2–17 日）

### 3.1 CoinDesk 公布 Alameda 资产负债表（11-02）

- CoinDesk（Ian Allison）公布 Alameda 私人资产负债表（时点 2022-06-30）：资产 **$14.6B**、负债约 **$8B**（其中贷款 **$7.4B**）；最大单项资产 **$3.66B「unlocked FTT」**、第三大项 **$2.16B「FTT collateral」**、负债侧另有 **$292M「locked FTT」**（CoinDesk, 2022-11-02）。
- Ellison 11-06 回应：该表仅为部分法人子集，未反映逾 **$10B** 的其他资产（Ellison tweet，经 The Block 转述）。

### 3.2 CZ 宣布清仓 FTT（11-06）与价格崩落

- Changpeng Zhao（CZ）11-06 推文：Binance 退出 FTX 股权时收到约 **$2.1B** 等值（BUSD + FTT）；「due to recent revelations」，决定清仓账上剩余全部 FTT，预计需数月、力求最小市场冲击。Binance 所持 FTT 规模双列：**23M FTT、约 $529M**（Bloomberg，经 Decrypt 转述，2022-11-07，主流口径）／**$580M**（一则二手综述）。
- Ellison 曾提出以 **$22/FTT** 场外买下 Binance 持仓，CZ 拒绝（InvestorPlace/CoinDesk, 2022-11-08）。
- FTT 价格口径（盘中低点与收盘不可混用）：11-07 约 **$22** → 11-08 跌至 **<$5、单日约 −78%**（Decrypt）；一周口径 **$24.83 → $1.99、−92%**（CoinGecko 经 Flitpay 转述）。

### 3.3 挤兑与暂停提现（11-06 – 11-08）

- 提现规模双列（口径不同）：**周日 11-06 单日约 $5B**（SBF 11-10 推文串；SEC 起诉书口径同为「约 $5B in a single day」）／**截至 11-08 上午 72 小时内约 $6B 净提现**，日常净流量仅数千万美元（SBF 致员工信息，Reuters, 2022-11-08）。
- **2022-11-08：FTX 暂停客户提现**（Reuters；SEC 起诉书）。链上口径：FTX 总余额 11-05 **$8.4B** → 11-10 **$1.1B**，五日 −87%（Arkham 口径，CoinDesk 注明可能低估）。

### 3.4 SBF 的公开陈述（挤兑期间）

- **2022-11-07** 推文（后删除）：「**FTX is fine. Assets are fine.**」并称「FTX has enough to cover all client holdings. We don't invest client assets (even in treasuries). We have been processing all withdrawals.」（CoinDesk, 2022-11-07）。SBF 庭上称其当时认为属实、**次日（11-08）删除**；Ellison、Wang、Singh 均作证称该推文具误导性（Reuters, 2023-11-02）。
- 同日凌晨内部 Signal 群中，SBF 给出客户资金约 **$12B**、一周内可动用现金约 **$3.9B** 的估算（Ellison 证词转述庭审证据）。
- **2022-11-10** 道歉推文串（22 条）：「I'm sorry. That's the biggest thing. I fucked up, and should have done better.」自称因内部银行账户标注错误误判用户保证金；称 FTX US「100% liquid」。

### 3.5 Binance 意向书与退出（11-08 / 11-09）

- **11-08 14:57 GMT**：双方签署 **non-binding LOI**，Binance 拟全额收购 FTX.com（不含 FTX US）以「cover the liquidity crunch」，以完成尽调为条件（CZ tweet；Binance 致英国议会时间线）。
- **11-09 21:00 GMT**：Binance 宣布放弃，原文理由：「As a result of corporate due diligence, as well as the latest news reports regarding **mishandled customer funds and alleged US agency investigations**, we have decided that we will not pursue the potential acquisition of FTX.com.」
- **11-09 晚**：SBF 向投资人称 FTX 面临 **up to $8B** 缺口、需紧急融资（WSJ，经 Reuters 转述）。

### 3.6 巴哈马冻结与 Chapter 11（11-10 / 11-11）

- **11-10**：Securities Commission of The Bahamas（SCB）冻结 FTX Digital Markets Ltd.（FDM）及关联方资产、暂停其注册、申请临时清算；**Brian Simms, K.C.**（Lennox Paton）获任 provisional liquidator（注：CoinDesk 初报将其误拼为「Sims」）。**11-14** 巴哈马最高法院另任 Kevin Cambridge、Peter Greaves（PwC）为 joint provisional liquidators（JPLs）。
- **11-11**：FTX Trading Ltd.、West Realm Shires Services Inc.、Alameda Research 及关联公司在 District of Delaware 申请 Chapter 11（案件号 22-11068）；SBF 辞任 CEO，**John J. Ray III** 接任（其于 11-11 凌晨约 4:30 EST 就任，Ray 宣言 ¶1、¶44）。
- **11-17**：Ray 首日宣言入卷（治理发现见 §1.4–1.5）。

### 3.7 申请当夜的两笔性质不同的转移（必须分开记录）

**(i) 未授权转出（被盗），11-11 晚至 11-12 凌晨**：FTX 总法律顾问 Ryne Miller 11-12 称已加速将数字资产移入 cold storage 以「mitigate damage upon observing unauthorized transactions」，Ray 同日确认未授权交易（Reuters, 2022-11-12）。金额口径多列：**约 $473M**「moved out of FTX wallets in suspicious circumstances」（Elliptic, 2022-11-12）；Elliptic 后续更新总转出 **>$663M**、其中估计 **$477M 被盗**、余为 FTX 自行转入安全存储；Nansen 口径 24 小时流出 **$659M/$662M**（含 FTX 自行转移）；FTX 后来自行将失窃额定为 **$415M–$432M**（FTX，2024-02）。Ray 宣言 ¶66 的口径为至少 $372M 未授权转移（较早时点）。

**(ii) SIM-swap 起诉与 (i) 的关联（DOJ, D.D.C., 2024-02 解封）**：被告为 **Robert Powell**（网名「R$」/「ElSwapo1」）、**Carter Rohn**、**Emily Hernandez**。指控：2022-11-11 晚至 11-12，Hernandez 在 Texas 一家 AT&T 门店以伪造证件冒充某公司员工完成 SIM 转移，Powell 用取得的 MFA 代码转走逾 **$400M** 虚拟货币；起诉书仅称受害者为「Victim Company-1」、**未点名 FTX**。Elliptic 称除 FTX 外不知同期同规模失窃、「appears likely」Company-1 即 FTX；Bloomberg 引两名知情人士确认（Elliptic blog, 2024-02；Bloomberg 经 WIRED 转述）。即：**身份认定来自知情人士与 Elliptic 推断，非 DOJ 文件明示**。命题所给「Schorlemer/Powell/Regnier」姓名组合经检索无 FTX 相关结果，无法核实，见文末清单。

**(iii) SCB 指令转移，11-12（监管托管，与被盗事件无关）**：SCB 2022-12-29 声明：11-12 依巴哈马最高法院命令，指令将 FDM 托管/控制的全部数字资产转入 SCB 控制的 Fireblocks 钱包，按转移时市价 **逾 $3.5B**；该行动 11-16 获 sealing order。金额争议：FTX（Ray）12-30 反驳称 SCB 实际仅持一个 Fireblocks 钱包、约 195M FTT（$166M）+ 1,938 ETH（$2.35M）等，按 12-30 现价合计约 **$167M**（另有约 $296M 口径）；SCB 回应称 FTX 数字「based on incomplete information」（Blockworks, 2023-01-03）。

### 3.8 逮捕与引渡

- **2022-12-12**：SBF 在巴哈马被捕（美方通知巴方刑事指控后），羁押于 Fox Hill。SDNY 起诉书 12-13 解封，原为 **8 项**指控。
- **2022-12-21**：SBF 放弃抗辩引渡、被引渡至美国。12-22 在纽约获 **$250M** 保释、居家羁押于 Palo Alto 父母家中。

---

## 四、审判与量刑（US v. Bankman-Fried, 22-cr-673, SDNY）

### 4.1 合作者认罪

| 人 | 认罪 | 内容与法定最高刑（认罪时口径） |
|---|---|---|
| **Caroline Ellison**（Alameda CEO） | 2022-12-21 公告（协议 12-19 签署） | **7 项**：对 FTX 客户与 Alameda 贷款人的 wire fraud 及 conspiracy to commit wire/securities/commodities fraud、money laundering；最高 **110 年** |
| **Zixiao "Gary" Wang**（FTX 联合创办人/CTO） | 2022-12-21 公告 | **4 项**：wire fraud（FTX 客户）及三项 conspiracy；最高 **50 年** |
| **Nishad Singh**（工程总监） | 2023-02-28 当庭 | **6 项**：含 conspiracy to defraud the US by violating campaign finance laws；当庭承认以 Alameda 资金、以本人名义作政治捐献（straw donor）；最高 **75 年** |
| **Ryan Salame**（FTX Digital Markets 联席 CEO） | 2023-09-07（**非合作**认罪，无 cooperation agreement） | **2 项**：conspiracy to make unlawful political contributions and defraud the FEC；conspiracy to operate an unlicensed money transmitting business |

### 4.2 指控的拆分与撤销（SBF 案）

- 原始起诉 8 项（2022-12）→ superseding indictments 增至 13 项口径，新增含 bank fraud、unlicensed money transmitting、FCPA conspiracy（指控以 **$40M** 加密货币贿赂中国官员以解冻 Alameda 约 **$1B** 账户）（2023-02/03）。
- **2023-06**：Kaplan 法官批准检方请求，将引渡后新增的 **5 项**分案至第二审判（原定 2024-03-11）。
- **2023-07-26**：检方致函表示不再就 **campaign contributions count** 推进审判，原因为巴哈马通知美方其「did not intend to extradite the defendant on the campaign contributions count」，美方须遵守引渡条约义务。注：2023-08 的 superseding indictment 仍将非法竞选财务行为作为 fraud/money laundering scheme 的组成部分指控。
- **2023-12-29**：检方致函**放弃第二审判**（全部剩余 5 项），理由：证据多已在第一审出示、可于量刑时考虑；巴哈马尚未同意就新增指控受审；及时量刑符合「strong public interest」；第二审不会改变 guidelines 量刑区间。

### 4.3 保释撤销（2023-08-11）

- Kaplan 法官撤销 $250M 保释、即时收押至 MDC Brooklyn，原话认定：「probable cause to believe that the defendant has **attempted to tamper with witnesses at least twice**」。
- 两次所指：(1) 2023-01 以加密通讯联系 FTX US 前总法律顾问 Ryne Miller；(2) 2023-07 向 New York Times 记者出示 Ellison 私人日记/文稿，NYT 于 **2023-07-20** 发表相关报道；检方称意在 intimidate Ellison、污染陪审团池。辩方承认提供文稿、否认为 tampering。

### 4.4 第一审判与判决（2023-10-03 – 11-02）

- 10-03 jury selection 开庭、10-04 opening statements；SBF 对全部 7 项 not guilty。
- **2023-11-02：7 项全部 guilty**（DOJ SDNY 声明）。七项为：(1) Wire fraud on FTX customers；(2) Conspiracy to commit wire fraud on FTX customers；(3) Wire fraud on Alameda Research lenders；(4) Conspiracy to commit wire fraud on Alameda lenders；(5) Conspiracy to commit securities fraud on FTX investors；(6) Conspiracy to commit commodities fraud on FTX customers；(7) Conspiracy to commit money laundering（政府量刑备忘录 Doc 410 所列 S6 起诉书口径）。
- 陪审团 deliberation：11-02 15:15 收到案件、约 18:00 晚餐休会、19:37 宣布已有 verdict，报道通称 **about 4 hours**（含晚餐间隔的日历时长约 4.5 小时）。
- 法定最高刑双列：判决当日多家称 **115 年**（AP/CoinDesk）；量刑阶段政府与法庭口径为 **1,320 个月 = 110 年**（政府量刑备忘录）。

### 4.5 SBF 量刑（2024-03-28）

- **25 年（300 个月）**：Kaplan 宣布「240 months then consecutive 60 for a total of 300 months」；另 3 年 supervised release。政府求刑 **40–50 年**（量刑备忘录主张总损失 low end 至少 $10B）；辩方求刑约 5–6.5 年（报道口径不一）。
- **Forfeiture：$11,020,000,000（$11.02B）**（判决书，第二巡回意见 24-961-cr 引述）；DOJ 新闻稿通称 $11B，并称没收所得将用于补偿受害人。
- Kaplan 损失认定：FTX 客户 **$8B**、FTX 股权投资人 **$1.7B**、Alameda 贷款人 **$1.3B**；明确拒绝辩方「no actual loss」主张。
- Obstruction 与 perjury 认定：Kaplan 认定 (a) 2023-01 对前总法律顾问的联系构成 witness tampering；(b) **三项 perjury**（庭上虚假陈述）：① 称直至 2022 年秋才知道 Alameda 花费了 FTX 客户存款；② 称 2022-10 才首次得知 Alameda 对 FTX 的 **$8B** 负债；③ 称不知道 2022-06 偿还 Alameda 贷款将迫使 Alameda 再向 FTX 客户借款。Kaplan 明言此三项**并非穷尽清单**。据此 offense level 定为 60（guidelines 上限 43 = life，以法定上限 1,320 个月封顶）。

### 4.6 其他人量刑

| 人 | 日期 | 结果 |
|---|---|---|
| **Caroline Ellison** | 2024-09-24 | **24 个月**监禁 + 3 年 supervised release；forfeiture 报道通称约 **$11B**（精确分位数字未见报道，见未能核实清单）；Probation Department 曾建议零监禁、仅 3 年 supervised release，Kaplan 未采纳 |
| **Nishad Singh** | 2024-10-30 | **Time served** + 3 年 supervised release；Kaplan 称其角色「much more limited」 |
| **Gary Wang** | 2024-11-20 | **Time served** + 3 年 supervised release（五名已判高管中最后一人） |
| **Ryan Salame** | 2024-05-28 | **90 个月（7.5 年）** + 3 年 supervised release + 逾 **$6M** forfeiture + 逾 **$5M** restitution；检方曾求刑 5–7 年，判决高于该区间 |

- **Salame 撤回认罪动议的实际进程**（与「motion denied」简写不同）：2024-08-21 其律师 petition to vacate plea，称检方曾承诺若其认罪则停止调查其伴侣 **Michelle Bond**；检方称该主张「demonstrably false」；08-22 Bond 的竞选财务起诉书解封；**08-29 Salame 本人撤回该 petition**；Kaplan 仍令其 09-12 出庭、质疑其认罪 allocution 中「无其他协议」陈述是否构成 false testimony，称将 under advisement 并提及可能 sanctions；Salame 于 2024-10 月向 FCI Cumberland（Maryland）报到服刑。未找到 Kaplan 对该 petition 作出 denied 裁决的记录（Bond 本人另案的 dismissal 动议被 Judge Daniels 否决，系另一案件，勿混）。

### 4.7 政治捐献（三套口径必须分开）

1. **公开（FEC）记录，2022 周期**：SBF 本人约 **$40M**（对候选人 $990,000 + 对 outside groups $38.8M，其中 $27M 予 Protect Our Future PAC，OpenSecrets 口径）；另一口径称 $36.8M（统计范围不同）。Salame 公开捐款逾 **$24M** 予共和党方面（Reuters 量刑报道；另有约 $20M 的 2020–22 口径）。Singh 口径三列：**$8M**（OpenSecrets，经 Reuters）／**$11.7M**（WSJ 转 OpenSecrets）／约 **$9.7M**（Substack 转引，未经一手核实）。
2. **SBF 本人自述（崩塌后）**：2022-11-29 公布的 Tiffany Fong 访谈中称「I donated to both parties. I donated about the same amount to both parties.」「**All my Republican donations were dark.**」——该访谈**未给出 $100M 总数**；其 2022-05 关于「north of $100 million」的表述是针对**未来** 2024 周期的预计捐款，与已捐金额无关。命题所称「SBF 自称约 $100M」无法核实为其原话，见文末清单。
3. **DOJ 指控/量刑口径**：2023-08 superseding indictment 指控 SBF 以被盗客户资金作出 **逾 $100M** 竞选捐献；政府量刑备忘录（2024-03-15）称其向 **300+** 政客/PAC 作出「in excess of $100 million」非法捐献、「believed to be the largest-ever campaign finance offense」。Superseding Indictment（2023-02）另载：一份 Alameda 内部表记录政治捐款逾 $100M，而 FEC 记录中 Alameda 对 2022 年中期选举候选人/PAC 无捐款。
4. **集团总计（破产人口径）**：FTX Debtors 审查 **2020-03 至 2022-11 共 $93M** 政治捐献（2023-01 法庭文件）。
5. **Straw donor 个案**：Singh 认罪时，检方另指控 SBF 指示另一高管（CC-1）向亲 LGBT 团体捐逾 **$21M**；FEC 记录中 Singh 于 2022-07-07 向 LGBTQ Victory Fund 捐 $1.1M。Bond 案：检方指控 Salame 与 Michelle Bond 以约 **$400,000** FTX 资金非法资助 Bond 2022 年国会竞选。

### 4.8 捐献返还（Clawback）

- **2022-12-19**：FTX Debtors 公布自愿返还程序，警告不返还者将面临诉讼追回加利息，且将款项转捐慈善**不免除**追回。同期 DNC、DSCC、DCCC 表示将返还/留置 SBF 捐款合计逾 **$1M**；Senate Majority PAC 表示返还 SBF 约 $1M + Singh $2M。
- **2023-02-05**：Debtors 向政治人物、PAC 及其他受赠方发出 confidential letters，要求于 **2023-02-28** 前返还（涉估值 up to $93M），逾期保留起诉追回加计息的权利。法律专家当时估计可追回上限约 **$73M**——与债务人 $93M 审查口径不同，双列。


---

## 五、守门者线

### 5.1 风险投资者与尽职调查

- **融资轮次**：FTX 自 2019-05 起共从股权投资者募资逾 **$1.8B**，其中约 $1.1B 来自约 90 名美国投资者（SEC 投诉口径）。**2022-01-31** Series C：融资 **$400M**、投后估值 **$32B**，参与方含 SoftBank Vision Fund 2、Temasek、Paradigm、Tiger Global、Ontario Teachers' 等；同月稍早 FTX US Series A 估值 $8B。
- **Sequoia Capital**：投资额双列——**$150M**（Global Growth Fund III 对 FTX.com + FTX US，占该基金承诺资本 <3%）／总计 **$213.5M**（另加 SCGE Fund 的 $63.5M）。2022-11-09 致 LP 函称将持仓减记至零；函称投资时点（2021）FTX 收入 $1B、经营利润 $250M。Sequoia 网站 2022-09 刊 SBF 人物专访《Sam Bankman-Fried Has a Saviour Complex — And Maybe You Should Too》（Adam Fisher），记载 SBF 在与 Sequoia 合伙人的 Zoom 推介会**全程玩 League of Legends**、合伙人在内部聊天中写「I LOVE THIS FOUNDER」；该专访其后被删除（确切删除日期双列：11-09 说／11-10 报道时原文仍在、11-11 更新称已被删）。
- **Temasek**：**$210M**（FTX International 约 1%）+ **$65M**（FTX US 约 1.5%）= **$275M**，经 2021-10 至 2022-01 两轮投入；2022-11-17 声明全部减记至零。其自述尽调：约 **8 个月（2021 年 2 月–10 月）**（部分 2023 年报道转述为 9 个月，以官方声明 8 个月为准）、审阅了显示盈利的经审计财务报表、聘外部法律与网络安全专家、访谈雇员与同业；声明称对 SBF 领导能力的信任「would appear to have been misplaced」。2023-05-29 主席 Lim Boon Heng 声明：独立团队内部复核结论为投资团队**「no misconduct」**，但投资团队与高级管理层「took collective accountability」、**薪酬被削减**（幅度未披露）；声明称欺诈行为系「intentionally hidden from investors, including Temasek」。
- **Ontario Teachers' Pension Plan**：$75M（2021-10）+ $20M（2022-01）= **$95M**，2022-11-17 减记至零。后续：计划成员拟议集体诉讼于 2025-12 经安大略高等法院批准撤诉和解（Bandola v. OTPPB, 2025 ONSC 7171），OTPP 支付原告律师费等逾 $650,000 并承诺在年报中说明尽调改进。
- **其他（仅核实金额）**：Paradigm 双列 **$278M**（Matt Huang 声明确认减记至零；该数经 NYT 转述）／**$290M**（二手汇总口径）；SoftBank 双列「less than $100M」（Reuters 引知情人士）／「$100M」（其财报电话会 CFO 口径）；Tiger Global **$38M**，减记至零，Bloomberg 称 Bain & Co. 为其做过尽调、曾提示 SBF 对众多关联实体的控制风险。

### 5.2 审计师

- **SEC v. Prager Metis（2024-09-17，Press Release 2024-133）**：两项行动合计支付 **$1.95M**。(1) **FTX 审计行动**：指控其 2021-02 至 2022-04 间签发的两份 FTX 审计报告虚假声称符合 GAAS——未充分评估自身胜任能力与资源、未理解 FTX 与 Alameda 的关系及其风险；诉由为 **negligence-based fraud**。和解（不承认不否认）：永久禁令 + 民事罚款 **$745,000** + 补救措施（聘独立顾问审查审计与质控政策、限制承接新审计客户），待法院批准。(2) **独立性行动**：指控 2017-12 至 2020-10 间在 **200+** 项审计聘约中加入 indemnification 条款违反独立性规则：谴责 + 罚款 $1,000,000 + 吐赃及利息合计 $205,000。后续：2024-11-12 SEC 行政令对 Prager Metis CPAs, LLC 予以 censure。**2026-04-08** SEC 对 FTX 审计签字合伙人 **Francis Decker, CPA** 作出和解令：improper professional conduct，**2 年**不得在 SEC 面前执业。个别二手报道称 Prager 被「permanently barred from future auditing work」——SEC 文件无此内容，不予采信。
- **PCAOB**：本轮检索**未发现** PCAOB 就 FTX 审计对 Prager Metis 或 Armanino 的纪律处分。管辖权事实：PCAOB 向参议院回函称其仅对上市公司与 SEC 注册经纪商的审计有管辖权，「FTX was not a public company」。检查记录（与 FTX 无关）：PCAOB 2020 年检查 Prager Metis，抽查的 **4 项**上市公司审计全部存在缺陷；PCAOB 2021 年检查 Armanino，抽查 2 项发行人审计均列 Part I.A 缺陷。
- **Armanino**：COO Chris Carlberg 2022-12 受访称「We definitely stand by the FTX US work」，并确认停止向加密公司提供财报审计与 proof-of-reserves 服务（归因于「market conditions」）；同期 Mazars、BDO 亦暂停/退出加密客户业务。民事：Armanino 为 MDL Auditor Track 被告，2025-10-22 向法院提交 Notice 称其 MTD 在 Prager 与原告达成拟议和解后**仍在待决**。命题所问「Armanino 2024 年集体诉讼和解」**未核实到**，见文末清单。
- **Prager Metis 的 MDL 和解**（与 SEC 案分开）：2025-10-09 双方通知达成拟议和解；**2026-05-22** 第二批和解动议（ECF 1106）披露 **Prager Metis 支付 $11,750,000**，待 Judge Moore 初步批准。

### 5.3 律所：Sullivan & Cromwell 与审查员 Cleary

- **S&C 破产前角色**：其在留任申请中披露，破产前 16 个月为 FTX 集团处理约 **20 项业务**、收取费用及开支 **$8,564,487.50**，另收 **$12M** 破产工作预付金（两者合计约 $20.56M，与债权人异议所称「逾 $20.5M」口径吻合）；业务含 LedgerX 收购、Voyager 资产竞购、监管咨询等交易性工作（LedgerX 项下收费 $1.5M 仅见二手转述）。S&C 2023-01-10 声明称其「never served as primary outside counsel to any FTX entity」，关系「limited and largely transactional」。
- **Ryne Miller**：S&C 前合伙人，2021-08 离所出任 FTX US 总法律顾问；Miller 此前曾任 CFTC 法律顾问。另一 FTX 内聘律师 Tim Wilson 亦为 S&C 前 associate。
- **留任争议与结果**：美国受托人 Andrew Vara 2023-01-14 以披露不充分为由提出异议；债权人 Warren Winter 异议；前 FTX 首席监管官 Daniel Friedberg 提交 17 页异议并在听证作证。四名参议员（Hickenlooper、Tillis、Warren、Lummis）2023-01-09 联名致函 Dorsey 法官——其请求是**任命独立审查员**，信中提及 S&C 的表面冲突，并非直接反对留任动议。Ray 2023-01-17 申报支持留任。批准日期双列：听证与口头批准 **2023-01-19/20**；Dorsey 法官称「there's no evidence of actual conflict here」，称 Friedberg 的指控为「hearsay, innuendo, speculation, rumors」；美国受托人其后撤回异议。留任期初申报：150+ 人参与、合伙人费率最高 $2,165/小时。
- **S&C 破产期收费**（按时点多列，不存在单一「总计」定论）：第一中期费期（至 2023-01-31）约 **$42M**，为各顾问最高（费用审查员 Stadler 报告）；NYT 统计截至 2023-07-31 已收取逾 **$110M**；2024-06 Reuters 口径：已申请约 **$200M**（168,000+ 小时），法官已批准约 **$171.8M**、$26.8M 待决；2025 年初口径累计账单 **$249M**（Bloomberg 经二手转述）。另有「billed $360M / approved $254M」报道与 Reuters 同期数明显冲突，疑混入全部顾问费用，双列存疑。
- **审查员 Robert J. Cleary 的任命链条**：Dorsey 法官 2023-02-21 拒绝任命审查员 → 第三巡回 **2024-01-19** 推翻（*In re FTX Trading Ltd.*, 91 F.4th 148：§1104(c)(2) 的「shall」为强制性）→ 美国受托人 2024-02-27 提名 Cleary（Patterson Belknap Of Counsel，前联邦检察官）→ Dorsey 法官 **2024-03-20** 批准。
- **第一份报告（2024-05-23 公开未删节版，ECF 15545）**：(i) S&C 留任——未发现 S&C 在破产前代理中知悉欺诈的证据，Dorsey 批准留任「**no basis to challenge**」；同时建议进一步调查 S&C 代理 SBF 个人购买 Robinhood 股份、LedgerX/Ledger Holdings 两项业务。(ii) 举报人——FTX 集团与举报人达成和解协议合计逾 **$25M**（份数双列：报告原文 **7 份**／个别首报作 6 人），指控内容含市场操纵、内幕交易、客户与公司资金混同、AML 缺失、误导监管者与投资者；其中一名 FTX US 高管 2022-09 辞职并获逾 **$16M** 和解；事项主要由 Dan Friedberg 经手，集团未调查相关指控。(iii) 内控——复述集团缺乏董事会、审计委员会等基本治理结构。
- **第二份报告（2024-09-20 成文，主题为 Robinhood 而非 FTX US 偿付能力）**：S&C 代理 SBF 以约 **$500M** 购买 Robinhood 股份（工作主要为 4 项监管申报）；FTX 雇员曾告知 S&C 该投资使用 SBF 本人资金；Cleary 结论：「**S&C did not know and had no reason to believe that the Robinhood shares were actually purchased with customer funds**」；该代理与破产首席律师角色无冲突。
- **FTX US 偿付能力（后续阶段报告，约 230 页）**：结论为 **FTX US 在申请日并不具备偿付能力（was NOT solvent）**，与 SBF 的公开主张相反；依据为 FTX US「bank balance」表合计 $138.5M 而「wallet balance」（客户余额）表合计 $184.7M，且财务控制员 Caroline Papadopoulos 指出该对账错误计入应属 WRS 的现金、称之为「nonsense」。该阶段报告的确切入卷日期本轮未在一手卷宗中核到（仅有 Protos 等通读汇总），列入未能核实清单。
- **民事后续**：MDL 原告 2024-10-09 自愿撤回对 S&C 的拟议集体诉讼；原告首席律师 Adam Moskowitz 对 Reuters 称 Cleary 的 5 月与 9 月报告「provided us with sufficient evidence to determine that there was no claim against them」。

### 5.4 律所：Fenwick & West

- 角色：FTX US 的主要外部法律顾问之一；Cleary 报告中以「Law Firm-1」指代，并记载其与 FTX 集团关系密切；前 Fenwick 合伙人 Dan Friedberg 后任 FTX 首席合规/监管官。
- MDL 指控（**原告主张，非认定**）：Fenwick 协助设计、设立被用于欺诈的公司结构与实体（含 Alameda 及相关安排）等，构成 aiding & abetting fraud。Fenwick 答辩口径（2025-08-28 文件）：「Fenwick is not liable for aiding and abetting a fraud it knew nothing about, based solely on allegations that Fenwick did what law firms do every day — provide routine and lawful legal services.」
- 程序状态：法院 **2025-11-20** 命令（ECF 1017）批准原告修订诉状，Fenwick 原 MTD 因此 **denied as moot**（部分二手报道误述为「法院驳回 MTD 并允许推进」，准确表述为因获准修订而 moot）；当时 Fenwick 为 Law Firm Track 唯一剩余被告。
- 和解：2026-01-30 双方联合 filing 称已达成拟议和解；**2026-05-22** 第二批和解动议披露 **Fenwick 支付 $54,000,000**，待初步批准；Fenwick 声明否认过错、称不知悉欺诈。另案：Fenwick 另面临一项索赔约 **$525M** 的独立诉讼（约 20 名多国受害人提起，不在本次和解范围内；细节未核一手诉状）。

### 5.5 名人推广诉讼（MDL, S.D. Fla.）

- 案件：*In re FTX Cryptocurrency Exchange Collapse Litigation*, No. **1:23-md-03076-KMM**，主审 Judge K. Michael Moore，设 Promoter / Auditor / Law Firm / Insider 等分轨。
- **核心裁决日期更正：为 2025 年，非 2024 年**。**2025-05-07** Moore 法官 Promoter Order（ECF 890，49 页）：就 Celebrity 与 YouTuber 被告的 MTD，**14 项请求中驳回 12 项**——原告未能合理指控名人被告对 FTX 欺诈具有 knowledge/意图欺骗，收取推广报酬本身不构成 civil conspiracy；**存续 2 项**：Florida 与 Oklahoma 州证券法请求（协助出售未注册证券），并准许原告修订诉状。所涉名人被告含 Thomas Brady、Gisele Bündchen、Kevin O'Leary、David Ortiz、Stephen Curry、Shohei Ohtani、Naomi Osaka、Golden State Warriors、TSM 等；Larry David 亦在被告之列；Shaquille O'Neal 与 William Trevor Lawrence 在命令时已和解退出。
- **已和解推广人**：第一批全球和解经法院于 2024-12-19、2025-06-30、2025-07-22 分阶段初步批准，含 **Shaquille O'Neal（$1,800,000**，和解协议 2025-04-01 完成；个别二手报道将 $1.8M 拆为「$750K 现金 + $1.05M FTX 股权」，法庭动议原文仅载 $1.8M monetary relief，该拆分不予采信）及多名 YouTuber/创作者。第二批（2026-05-22 动议）：Udonis Haslem 支付 **$420,000**；该批与 Prager（$11.75M)、Fenwick（$54M）等同批合计约 $66.17M。内部人轨第一批和解方：SBF、Wang、Singh、Ellison、Friedberg（以合作与资产让渡为主要对价）。2024-03 曾有「前高管与 7 名推广人达成 $1.35M 和解」的早期报道，与上述法庭批准结构不一致，标记为早期口径、不作定论。
- **Kevin O'Leary**：自述受聘为 FTX 发言人/大使，获付约 **$15M**（2022-12-14 参议院证词与 CNBC 访谈口径一致）；其自述损失逾 $10M（FTX 股权约 $1M + 钱包内代币约 $9.7M）；一说 $15M 中含 $3M 用于缴税，仅单一来源。在 MDL 中其联邦请求被驳回、Florida/Oklahoma 州法请求存续，未见其单独和解文件。
- 德州就 FTX 推广人的独立行动：本轮检索未核实到可引用的判决/和解文件，不列为事实。

---

## 六、监管线

### 6.1 美国监管周界（实体分列）

- **FTX.com（FTX Trading Ltd.）**：注册于 Antigua、总部在 Bahamas，不在美国监管周界内（事实陈述；SEC 诉状框架）。
- **FTX US（West Realm Shires Services Inc.）**：在 FinCEN 注册为 Money Services Business（MSB Registration Number 31000195443783）。州 money transmitter 牌照数随文件时点双列：**40 个州 + DC + 波多黎各**（FTX US 向客户提供的 Licensure Information，美国诉 SBF 案政府证据 Doc 466-1) / **31 个州**（DLA Piper 2023-03 据当时在线文件的分析）——牌照为逐州陆续取得，数字随日期变化。
- **LedgerX（FTX US Derivatives）**：CFTC 注册的 **DCM + SEF + DCO** 三牌齐全。FTX US 于 2021-10 收购其母公司 Ledger Holdings Inc.（交割 2021-10-25），收购价后续报道约 **$298M**（一作 $299M/约 $300M）。CFTC 诉状载明其维持独立银行账户、客户资产隔离核算；CFTC 主席 Rostin Behnam 2022-12-01 在参议院农业委员会作证称 LedgerX「healthy, solvent, operational」，客户财产「segregated and secure」，并称据破产申报 LedgerX 所持现金（当时口径约 **$303M**）多于所有其他债务人实体之和。
- **LedgerX 的债务人身份（更正命题假设）：LedgerX 不是债务人**——2022-11-11 公告明示将其排除在 Chapter 11 之外，CFTC 2023 年声明亦称破产法院宣告其为 non-debtor entity。（注：其母公司 Ledger Holdings 交易是 Cleary 第二阶段调查对象，与 LedgerX LLC 本身的非债务人地位是两件事。）出售：债务人 2023-04-25 宣布与 **M7 Holdings, LLC**（Miami International Holdings 关联方）达成出售协议、预计所得约 **$50M**（另有 $48.8M 口径）；Dorsey 法官 2023-05-04 批准、2023-05-19 交割完成。后续：MIH 于 2026-01 将 LedgerX（MIAXdx)90% 售予 Robinhood/Susquehanna 合资，价格未披露。

### 6.2 巴哈马 SCB 与美巴两地程序摩擦

- SCB 行动见 §3.6–3.7(iii)：2022-11-10 冻结 FDM 资产并申请临时清算（全球首个针对 FTX 实体的监管行动）；11-14 PwC 两人加入为 JPLs。
- 摩擦：美国债务人在法庭文件中指控 JPLs/SCB 与 SBF 合作转移资产、质疑 $3.5B 估值，并指 11 月曾有一日对巴哈马居民开放提款窗口（约 **$100M** 被提走）；SCB 2023-01-02 发稿逐项反驳，称债务人陈述为「material misstatements」，并否认曾指示优先处理巴哈马客户提款。
- **合作与衔接**：2023-01-06 双方达成 Cooperation Agreement（共享信息、保全并返还财产、协调第三方诉讼、巴哈马不动产处置由 JPLs 主导）；FTXDM 巴哈马清算于 2023-02-15 在特拉华获 **Chapter 15** 承认；FTXDM 于 2023-11-10 转入正式清算（Official Liquidation），三名 JPLs 转任 Joint Official Liquidators。
- **全球和解（2023-12-19）**：JOLs 与美国 Chapter 11 债务人签订 Global Settlement Agreement——合并两地资产池、FTX.com 客户可择一在美巴程序中申报并获同等比例分配、FTT 按股权处理、美方主导交易所/IP 回收、巴方主导巴哈马不动产与特定诉讼；巴哈马最高法院 2024-01-22、特拉华法院 2024-01-24 批准；2024-08 经修订重述并再获两地批准，两地均无债权人异议、无上诉。

### 6.3 「监管缺口」之争（归属立场并列，不作定论）

- SEC/Gensler 一方：SEC 于 2022-12-13 起诉 SBF 欺诈投资者；SEC 主席 Gensler 2023-06-06 就 Binance 案称存在「extensive web of deception, conflicts of interest, lack of disclosure, and calculated evasion of the law」，并在同日 Bloomberg 访谈中将 Binance 的商业模式与 FTX 并论（sister organization 与客户对赌、混同资金）。注：SEC 并未起诉 FTX 公司本身（CZ 曾公开指出此点）。
- 批评一方（归属）：对 Gensler 的批评包括任内与 SBF 多次会面（2021-03、2022-03 等，会议存在本身经 SEC 公开日程证实）却未阻止欺诈、且未就加密现货市场制定清晰规则——该批评见诸国会听证与多家评论，其具体指控内容各殊，本卷仅记录「批评存在及其指向」，不采任何一方的因果结论。
- 立法回应见 §8.1。


---

## 七、破产处置与赔付

### 7.1 资产追回总盘（随时间）

- **2023-06-26**：债务人第二份中期报告称已回收约 **$7B liquid assets**；被挪用客户资产估计 **$8.7B**（其中约 $6.4B 为 fiat/stablecoin）。2023-09-11 债权人会议材料：marshalled assets 约 $7B（含 SOL $1.16B、BTC $560M、现金 $1.5B，crypto 总计 $3.4B，截至 2023-08-31）。
- **2024-05-07（计划公告）**：预计可供分配财产 **$14.5B–$16.3B**，欠债权人约 $11.2B；来源为变现 Alameda 投资、FTX Ventures 业务与诉讼索赔，并包括 Chapter 11 债务人、FDM 清算人、SCB、FTX Australia 清算人、美国 DOJ 及若干私人方控制的资产。Ray 表述：非政府债权人将获「return of 100% of bankruptcy claim amounts plus interest」。
- **2024-10-07（确认公告）**：上调为 **$14.7B–$16.5B** 可供分配财产。两组数字均为不同日期的**估计区间**，非最终审计总额。
- 主要追回手段（公开记录）：资产变现 + clawback/诉讼和解，包括 BlockFi 和解 **$875M**（法院批准）、Genesis 和解 **$175M**（财产方原索赔约 $4B)、Modulo Capital 回收约 **$460M**、Bybit/Mirana 和解约 **$228M**（2024-10 filing，待法院批准口径）。

### 7.2 Anthropic 股权

- 投入：FTX/Alameda 于 **2022-04-29 Series B**（该轮共 $580M）投入约 **$500M**（经 Alameda 关联方持有）。持股比例双列：投资时约 **13.56%**（Business Insider 引法庭记录）／经后续融资稀释、2024 年出售时约 **7.84%**（CNBC 转述）——通俗报道的「~8%」即后者。
- 出售：Judge Dorsey 于 2024-02 批准。第一批（2024-03）：约 **29.5M 股、约 $884M、约 $30/股**（约占持股 2/3)；最大买家 ATIC Third International Investment Company（Mubadala 关联）约 $500M，其他买家含 Jane Street（约 $100M)、Fidelity 管理基金（约 $50M）等。**命题所称第一批含 G Squared 有误**：G Squared 属第二批。第二批（2024-05 filing、6 月报道）：剩余约 **15M 股、约 $452M、约 $30/股**，G Squared 买 4.5M 股/$135M。合计约 **$1.3B–$1.34B**，较 $500M 投入多约 $800M（未扣费用）。
- 后续估值与「sold too early」数字（均为假设性口径、方法不同、不可直接比较，仅作归属记录）：Anthropic 估值 Series E（2025-03)$61.5B → Series F(2025-09)**$183B** → 2026-02 **$380B** → 2026-05 **$965B**（均为 post-money，公司公告/报道）。按 $183B 估值原 stake 约 **$5B**（估算）；按 $380B×~8% 约 $30.4B（粗算）；独立项目「SBF Index」2026-10-30 估原 stake 现值 $42.8B；按传闻 IPO 估值 $1.5T×7.84%（未稀释）= $117.6B（报道明示为 hypothetical)。
- 另一条线（非财产持股）：Ellison（$10M）与 Singh（$40M）个人 Series B 持股被美国政府没收，US Marshals Service 2025 年出售；Anthropic S-1（2026-10-26 入卷）称公司于 2025-10 从美国政府回购 4,453,900 股 Series B，Business Insider 报道该出售得 **$627M**。

### 7.3 Robinhood 股份（命题表述纠正）

- **不是财产方回购，而是 Robinhood 向 US Marshals Service 回购**被查封股份：2023-09-01 宣布，**55.3M 股 × $10.96 = $605.7M**，股份原属 SBF 的 Emergent Fidelity Technologies（2022-05 购入约 7.6%)，SDNY Judge Kaplan 于 2023-08-28 令批准（Reuters;Robinhood 公告）。股数双列：交易公告 **55.3M 股** / SBF Final Order of Forfeiture(2025-02-18）列 **55.2M 股**。

### 7.4 Grayscale/Bitwise 信托股份与 SOL

- 信托股份：2023-11-29 法院批准出售，filing 估值 **$744M**（2023-10-25 时点），报道时约 **$873M**（Grayscale 约 $807M + Bitwise 约 $66M)，含 GBTC 22M+ 股、ETHE 6.3M 股等六只信托。GBTC 出售双列：(i) Bloomberg(2024-01-22)：转 spot ETF 后三日卖出 2/3 以上、至少得 **$600M**（出售前持 22.28M 股、约 $902M)；(ii) CoinDesk(2024-01-22)：全部 22M 股售清、约 **$1B** outflows——两者时点/口径不同（前三日 vs 累计）。
- SOL：财产方持有约 **41M SOL locked**（四年 vesting，月度解锁至 2028-01；另有约 58M SOL 总敞口的报道，含未锁定部分，口径不同）。主出售（Bloomberg, 2024-04-05)：**25–30M locked SOL × $64 = 约 $1.9B**，当时市价约 $172–176、折价约 **63%**;Galaxy 筹约 $620M 参与、Pantera 筹约 $250M；后续批次价格报道区间 **$64–$102/SOL**（媒体汇总，非一手 filing）。该销售曾获无担保债权人官方委员会与非美客户 Ad Hoc Committee 批准（财产方发言人口径）。
- 巴哈马房地产变现：2023-09-11 filing 载 **38 处**物业，book value $222M、PwC 评估 **$199M**（区间 $185M–$214M)，其中 Albany Marina Residences 15 处约 $151M。「38 处已售得约 $199M」仅见 CoinDesk 2024-05 回顾性一句，$199M 应作**评估值**引用；最终成交总额未核实，见文末清单。
- Venture portfolio：申请时 **438 个 positions、约 $4.5B funded capital**（2023-09 法庭材料）；最大单项 Genesis Digital Assets 约 $1.15B 投入。Mysten Labs 2023-04 回购 equity + SUI token rights 约 **$96M**（财产方原投入约 $101–102M)。

### 7.5 债权估值裁定（Dorsey）

- 时间线（命题所问日期口径在此固定）：债务人 **2023-12-27** filing 主张按申请日定价；estimation hearing **2024-01-25**;**Digital Assets Estimation Order 于 2024-02-07** 以 11 U.S.C. **§502(c)** 作出（供 solicitation/voting/distribution 的 estimation）；Dorsey 书面 opinion **2024-06-26**——其法律依据引 **§502(b)**：「the value of the claims must be determined as of the petition date as if the bankruptcy had never occurred」，并称 crypto claim estimation 为 first impression。
- Conversion Table 价格（Petition Date 2022-11-11):**BTC $16,871.63、ETH $1,258.84、SOL $16.2471144**(D.I. 7090-1;Plan §4.4)。
- 客户方的 in-kind/property 论点（归属）：客户主张 crypto deposits 非 estate property，若然则已升值逾 $5B 的 crypto 须 in-kind 返还、不得用于支付 administrative 等 claims（该段文字本身出自债务人动议转述）；FTX Customers Ad Hoc Committee/Sunil Kavuri 一方律师于 2024-01-12 提出 objection 并称将提起 property rights adversary proceeding。无担保债权人官方委员会则**支持**债务人的集体 estimation（理由：效率与加速 confirmation）。结果：计划采用 USD 现金、申请日定价，in-kind 路径未被采纳。
- 附带估值：FTT 与 FTX equity 被估 **$0**（客户曾抗议其抹去逾 $700M claimed value）；非流动代币折价：MAPS **100%**、OXY **99.9%**、SRM **18.6%**（理由：财产方持逾 95% 供应、市价不可实现）——此三数出自二手法律摘要转述，未直核 opinion 页码。

### 7.6 确认计划

- 投票（Kroll solicitation 结果，2024-09-30 filing):Class 5A Dotcom Customer Entitlement **94.48%** 赞成（约 $6.83B claims);Class 5B US Customer Entitlement **89.1%** 赞成；Dotcom Convenience **95.88%** 赞成；几乎所有 classes 接受。
- 确认：confirmation hearing **2024-10-07**、Judge Dorsey 确认；confirmation order 于 **2024-10-08** entered(D.I. 26404）——日期双列源于 hearing 日与 order entered 日之别。**Effective Date:2025-01-03**。
- 头条数字演变（不可混用）：2024-05 提案——98% creditors 得 **118%**、法院批准后 60 日内现金支付，其他非政府债权人 100% + up to 9% interest，部分 creditors 最高可达 **142%**(Bloomberg 口径）；2024-10 确认公告——98% creditors **by number** 得约 **119%** of allowed claims、effective date 后 60 日内。命题所给「Dotcom 119% / US 120%」的分项未在确认公告中找到对应，实际分项以各轮分配公告的 cumulative 表为准（§7.7);Convenience 类最终 cumulative 为 **120%**。
- Post-petition interest:**Consensus Rate 9.0% p.a.**(Plan §2.1.39；披露声明称对应申请日时 Delaware pre-judgment interest rate)。
- Convenience Class：allowed claim **≤ $50,000**，或较大 claim 经 ballot election 自愿降至 $50,000(Classes 7A/7B/7C)。
- 顺位：非政府债权人先获 100% + interest，政府/次级索赔在其后；普通股与内部人股权在计划下得 **nothing**。
- **IRS 和解**：IRS 原 filed claims 约 **$44B**(2023-04,45 项），后降为 **$24B** claim;2024-06-03 filing 和解：**$200M** priority tax claim（计划生效后 60 日内支付）+ **$685M** subordinated claim（在客户与其他债权人之后、视资金可用支付），覆盖至 2022-10-31 的税项。命题所给「$24B claim settled for $200M + $685M」与此一致（注意 $24B 为降额后的申报额，原申报约 $44B)。
- **CFTC**：2024-08-08 SDNY consent judgment **$12.7B** 对 FTX Trading/Alameda（构成据报道为 $8.7B restitution + $4B disgorgement，未逐项核对判决原文）。
- **DOJ 没收与破产的分轨**：(i) SBF 刑事没收 $11.02B（§4.5)；(ii) preferred equity 的 DOJ remission 轨：拟将没收所得至多 **$230M**（约 18%）分配予 preferred shareholders，由 DOJ 裁决财产方与 preferred holders 的 competing claims(2024-09 FTX 声明）；(iii) 该轨后由 Preferred Shareholder Remission Fund Trust(PSRFT）执行，preferred holders 首个 payment date **2026-05-29**，PSRFT 累计付 **$95M**（二手汇总，未见一手报表核对）。

### 7.7 实际分配（FTX Recovery Trust,John J. Ray III 为 Plan Administrator）

支付渠道：BitGo、Kraken（自第一轮）；Payoneer 自第三轮加入。每轮须先完成 KYC、税表、onboarding 等 pre-distribution requirements，资金于 distribution date 后 1–3 个工作日到账。各轮资金释放与 disputed claims reserve 下调挂钩：第三轮前 reserve $6.5B → $4.3B;2026-06-22 法院令再将 reserve 由 $2.4B 降至 **$1.78B**。

| 轮次 | 日期 | 公告金额 | Cumulative %(5A Dotcom / 5B US / 6A+6B General & Digital Asset Loan / 7 Convenience） |
|---|---|---|---|
| 1st | 2025-02-18 | 见下方口径分歧 | Convenience 约 119%（公告）；最终 120% |
| 2nd | 2025-05-30 | **> $5B** | **72% / 54% / 61% / 120%** |
| 3rd | 2025-09-30 | **约 $1.6B** | **78% / 95% / 85% / 120%**（本轮增量 6% / 40% / 24% / —） |
| 4th | 2026-03-31 | **约 $2.2B** | **96% / 100% / 100% / 120%** |
| 5th | 2026-07-31 | **约 $900M** | **105% / 105% / 103% / 120%** |

来源：2nd（Trust PR Newswire, 2025-05-15)；3rd（Trust PR Newswire, 2025-09-19，逐项原文）；4th（Trust PR Newswire, 2026-03-18;C oinDesk/The Block)；5th（Trust release, 2026-07-17,record date 2026-06-16）。

- **第一轮金额口径分歧（重要，双列）**：(i) 公告/报道口径 **约 $1.2B** 付 Convenience Classes、约 162,000 名 <$50,000 债权人（FTX 2025-02 公告，经加密媒体转述）；(ii) Trust Q1 2025 Financial Report(D.I. 30424）记实际支付 allowed convenience claims **$454M**。两数分别为「公告分配额/含预留」与「报表实付额」口径，引用时必须注明。
- 累计：Trust Q2 2026 Report(D.I. 36154,filed 2026-08-17）称截至 **2026-06-30 已分配 $10.312B**（此时点在第五轮之前）。第五轮后媒体仅作「more than $10B」表述；将各轮公告约数相加（≈10.9）不是 Trust 官方累计数，不得作审计总额引用。第五轮公告称：所有 allowed & estimated allowed 附息索赔已获付或预留 **≥100%** cumulative。
- 后续：截至 2026-10 末的公开 release 复核，**无第六轮日期公告**；「分配将延续至 2027」为追踪站预期，非 Trust 承诺时间表。

### 7.8 债权交易市场

- 价格轨迹（均为报道/报价，非统一成交价）：2022-11-15 Cherokee Acquisition 对 >$100,000 存款索赔的 guide price **8–12 cents**;Thomas Braziel(507 Capital）称当时 best market price 仅 **3–5 cents**(Bloomberg 回顾亦称索赔曾以约 **3 cents** 交易）；2023-10-20 一笔 >$20M 索赔以 **52–53 cents** 拍卖售出，较小索赔约 high-30s 至 low-40s cents;2024-01（estimation hearing 前）>$3M 索赔升至约 **80 cents**(Cherokee/Claims Market 数据）／另一报道作 >$1M 索赔约 **73 cents**(2024-01-28）——日期/样本不同，双列；2024-05 部分索赔交易价 **>100 cents**(Bloomberg)。六家机构曾合计买入约 **$1.265B** 面值索赔：Attestor $394M、Farallon $259M、Baupost $239M、Oaktree $143M、Diameter $128M、Silver Point $102M(Bloomberg, 2024-03)。Claims Market(Cherokee）自报经其平台售出索赔 $891,937,431/748 笔（平台自报，未独立审计）。

### 7.9 偿付争议（归属立场并列，不作定论）

- **批评方**：Sunil Kavuri（债权人活动人士，自称在 FTX 有逾 $2M）：「Crypto holders are not whole at petition date prices」；按其 2024-09 披露，申请日口径下实际 crypto 回收仅为当时市值的 **10–25%**（其后随市价更新至 9–46% 区间）；并批评资产出售（尤其 Solana）称管理方「have lost over $10 billion」。FTX Customers Ad Hoc Committee（人数报道不一：逾 1,000–1,700 名前客户）：称计划侵犯客户 property rights、将客户资产售予支付包括美国政府在内的第三方债权人，其立场转述为「We never gave FTX our coins」；该 committee 2024-06-05 曾动议阻止计划付诸投票，称其「unconfirmable as a matter of law」。
- **财产方/法院方**：债务人主张申请日定价为美国破产法所要求且为唯一可行方法，并引 Celsius、BlockFi、Voyager 先例；Ray/财产方强调非政府债权人获 100% + interest、98% 债权人得约 119%（申请日口径）为破产中罕见结果；Dorsey 法院：§502(b）要求申请日估值（§7.5）。
- **对照事实**：Genesis Global 在其破产中采用 in-kind 返还、债权人得享后续升值（FinanceFeeds 2026-07 分析——媒体对比，非法院认定）。

---

## 八、改革余波（仅记可核实者）

### 8.1 美国立法

- **GENIUS Act**（Guiding and Establishing National Innovation for U.S. Stablecoins Act, S.1582)：参议院 2025-06-17 以 **68–30** 通过、众议院 2025-07-17 以 **308–122** 通过、**2025-07-18 签署成为法律（Public Law 119-27)**。要点：仅规管 payment stablecoins、限 permitted issuers 发行、禁止发行人向持有人付 interest/yield；生效日为 enactment 后 18 个月（**2027-01-18**）或监管细则后 120 日之较早者；截至 2026-09 细则仍在 proposal 阶段。
- **CLARITY Act**（Digital Asset Market Clarity Act, H.R.3633)：众议院 2025-07-17 以 **294–134** 通过；参议院 Banking Committee 2026-05-14 以 **15–9** 推进参院版本；**2026-09-15 参院 cloture(motion to proceed）以 49–50 失败**（需 60 票），motion to reconsider 已 entered，截至 2026-11-01 无新投票排期——**尚未成为法律**。2026 年中部分报道仅作「stuck in Senate」，以 2026-09-15 cloture 结果为最新状态。

### 8.2 Proof of Reserves（行业实践，归属各交易所自报）

- 2022-11 FTX 倒闭后，Binance CEO 呼吁各交易所发布 PoR，九家交易所在数周内承诺 Merkle-tree reserve certificates。Mazars 于 2022-12 为 Binance、Crypto.com、KuCoin 出具 PoR 后**暂停全部 crypto PoR 业务**；Armanino 亦退出（§5.2）。
- 现行实践（各所自报，2026-11-03 复核）：OKX 月度 PoR(zk-STARK + Merkle sum tree,47+ 期，Hacken 审计合作）；Binance 月度（Merkle + zk-SNARK)；Kraken 季度；Bybit、Bitget、Gate、KuCoin 亦发布，最新报告 BTC reserves 均 ≥100% of customer balances。Coinbase 与 Gemini **不发布** cryptographic PoR：Coinbase 以 SEC filings + Deloitte 审计财报为据，Gemini 以 NYDFS 监管 + SOC audits 为据。
- 公开讨论中反复指出的局限（归属）：多数 PoR 仅证明单一时点 assets、不含 off-chain liabilities;Vitalik Buterin 2022-11 框架要求 proof of assets 与 proof of liabilities 并行。

### 8.3 Bahamas DARE Act 2024

- **Digital Assets and Registered Exchanges Act, 2024(Act No. 40 of 2024)**:**2024-07-26 assented、2024-07-29 生效**，repeal and replace 2020 年 DARE Act，监管者为 SCB；既有 registrants 有 90 日过渡申请期。
- 主要变化：扩大须注册活动至 custody、staking、payment services、derivatives、stablecoin issuance 等；专设 stablecoin regime(**禁止 algorithmic stablecoins**、要求 full reserve backing、reserves segregation、quarterly proof of reserves、1:1 redemption）；强化 client asset safeguarding/segregation 与书面 custody agreements；禁止 privacy tokens offering；交易所须在 Bahamas 维持至少 12 个月 operating expenses 的资产；penalties 至 BSD100,000 per contravention。多家律所/指南将此 rewrite 置于 FTX 倒闭后的背景（「由 FTX 直接促成」为评论性归因，法案文本本身未作此声明）。

### 8.4 执法引用 FTX 者（仅 firmly sourced)

- SEC v. Binance（2023-06-05)：13 项指控，含 customer funds 混同至 CZ 控制的 Merit Peak 等（SEC 新闻稿原文，见 §6.3）。
- SEC v. Coinbase（2023-06-06)：指其未经注册兼营 exchange/broker/clearing agency，**无** fraud 或 misuse of customer funds 指控。


---

## 九、时代标准小结（仅记规则文本与公开认定，不作裁断）

### 9.1 当时法律明确覆盖者

- **Wire fraud 等联邦欺诈罪名**：SBF 的定罪（§4.4）全部基于长期既有的联邦成文法（wire fraud、securities/commodities fraud conspiracy、money laundering），非事后新设罪名。SEC 2022-12-13 起诉援引的亦为既有的证券反欺诈条款。
- **受监管子公司的客户资产隔离预期**：LedgerX 作为 CFTC 注册 DCM/SEF/DCO，其客户资产隔离是既存监管要求，且事实上维持至崩塌后（§6.1);FTX US 的州 money transmitter 牌照制度与 FinCEN MSB 注册亦为既存框架。
- **竞选财务法**：straw donor 安排违反既存联邦竞选财务法（Singh、Salame 认罪所据）；Salame 的 unlicensed money transmitting 亦然。

### 9.2 当时确实未受规管或属灰区者（按来源记录）

- **离岸现货交易所的客户加密资产托管**：FTX.com 在 Antigua 注册、于 Bahamas 运营，美国法下无针对离岸现货加密交易所客户资产隔离的联邦制度；PCAOB 亦自述对非上市公司审计无管辖权（§5.2）——审计监督的周界止于上市公司与注册经纪商。
- **自发代币作抵押品**：FTT 由交易所关联方发行、被关联交易台大量持有并用作贷款抵押（§1.3、§3.1），当时无规则直接禁止此结构；Bahamas 2020 年 DARE Act 下 FDM 为注册的 digital asset exchange，但其客户资产 safeguarding 的细则强度与执行如 §8.3 的 2024 年 rewrite 所示，系事后补强。
- **关联方额度与内部人贷款的披露**：FTX 非上市公司，无上市公司式的关联交易披露义务；内部人贷款（§1.5、§2.4(ii)）的存在系由破产宣言与庭审证据事后揭露。

### 9.3 后见之明与当时认知的分界（事实记录）

- CFTC 主席 Behnam 2022-12-01 证词记录了一个当时事实：受全面监管的 LedgerX 是集团内**唯一**客户资产被隔离且在崩塌中保持偿付能力的实体（§6.1）。
- 2021 年审计意见（§2.6）由两家小型会计师事务所出具；PCAOB 对二者的既有检查记录（§5.2）在投资时点已公开存在。

---

## 十、决策时间线（谁在何时知道什么）

| 时间 | 事件 / 知识状态 |
|---|---|
| 2017 年秋 | SBF 创立 Alameda Research（月份三说并列，见 §1.1） |
| 2019-05 | FTX 开始运营；客户法币自始经 North Dimension 等 Alameda 控制账户入金（SEC 诉状） |
| 2019-07 | Singh 按 SBF 指示、与 Wang 将 **allow_negative** 写入代码，Alameda 自此可持负余额而不被清算（Wang 证词） |
| 2020 年初 | Wang 查询得 Alameda 余额为负 **$200M**，同期 FTX 收入 $150M（Wang 证词） |
| 2021-03 / 2022-03 | SEC 公开日程所载 Gensler 与 SBF 的会面（批评者所引，见 §6.3） |
| 2021-08 | Ryne Miller 自 S&C 转任 FTX US 总法律顾问 |
| 2021-09 | FTX 总部由 Hong Kong 迁 Bahamas |
| 2021-10 | FTX US 收购 LedgerX（交割 2021-10-25)；OTPP 首笔 $75M 投入 |
| 2021-10 – 2022-01 | Temasek 两轮投入共 $275M（其自述尽调为 2021 年 2–10 月，见 §5.1） |
| 2022 年 3 月末 | Armanino（FTX US）与 Prager Metis(FTX Trading）签发 2021 年度审计报告（unqualified，二手一致口径） |
| 2022-04-29 | FTX/Alameda 以约 $500M 入股 Anthropic Series B |
| 2022 年 5 月 | Emergent Fidelity 以约 $500M 量级购入 Robinhood 约 7.6% 股份（S&C 代理申报，Cleary 第二报告） |
| 2022 年 6 月中 | Genesis 等贷款人 recall 贷款（$250M→$400M→$500M 请求序列）；SBF 指示以客户资金额度偿还（Ellison 证词） |
| **2022-06-19** | Ellison 制 **七份**替代资产负债表，SBF 选第 7 版（删去「FTX borrows」$9.9B）发送 Genesis |
| 2022 年 8 月 | 高管私下估计 fiat 缺口 $8.9B–$10B(Second Interim Report / CFTC 诉状） |
| 2022 年 9 月 | 一名 FTX US 高管辞职并获逾 $16M 举报人和解（Cleary 第一报告）；FTX 审计签字等事项外，Sequoia 网站刊 SBF 专访（玩 League of Legends 的推介会记载） |
| 2022-09-30 | Alameda 未审计报表：关联方应收 $4.1B（SBF $1B、Singh $543M、Salame $55M 等） |
| **2022-11-02** | CoinDesk 公布 Alameda 资产负债表（$14.6B 资产、FTT 集中） |
| 2022-11-06 | CZ 宣布清仓 FTT；Ellison 提出 $22 场外回购被拒；单日提现约 $5B |
| 2022-11-07 | SBF 发「FTX is fine. Assets are fine.」（次日删除） |
| 2022-11-08 | FTX 暂停提现；Binance 签署 non-binding LOI |
| 2022-11-09 | Binance 退出收购；SBF 向投资人称缺口 up to $8B;Sequoia 致函 LP 减记至零 |
| 2022-11-10 | SBF 道歉推文串；SCB 冻结 FDM 资产、任 Simms 为临时清算人 |
| 2022-11-11 | Chapter 11 申请（22-11068)；SBF 辞职、Ray 接任（凌晨约 4:30);LedgerX 等四实体明示排除在外 |
| 2022-11-11 晚 – 11-12 | 未授权转出（被盗，FTX 后定 $415M–$432M)；11-12 SCB 指令转移逾 $3.5B（转移时市价）至其托管钱包——两事性质不同 |
| 2022-11-14 | WRS Inc. 申请；巴哈马最高法院任 Cambridge、Greaves 为 JPLs |
| 2022-11-17 | Ray 首日宣言入卷；Temasek、OTPP 同日声明减记至零 |
| 2022-12-12 / 12-21 | SBF 在巴哈马被捕（12-12）；Ellison、Wang 认罪公告与 SBF 引渡（12-21) |
| 2022-12-19 / 2023-02-05 | Debtors 启动政治捐款自愿返还程序 / 发出 confidential letters（up to $93M) |
| 2023-01-06 | 美巴 Cooperation Agreement |
| 2023-01-19/20 | Dorsey 法官批准 S&C 留任（日期双列） |
| 2023-02-28 | Singh 认罪（承认 straw donor) |
| 2023-04-25 / 05-19 | LedgerX 出售协议（约 $50M）/ 交割（MIAX) |
| 2023-06-26 | Second Interim Report：缺口约 $8.7B、已回收约 $7B liquid assets |
| 2023-07-26 | 检方因引渡条约放弃 campaign contributions count |
| 2023-08-11 | SBF 保释被撤销（Ellison 日记泄露等） |
| 2023-09-01 | Robinhood 向 USMS 回购 55.3M 股（$605.7M) |
| 2023-09-07 | Salame 非合作认罪 |
| 2023-10-03 – 11-02 | SDNY 审判；11-02 七项全部 guilty（陪审团约 4 小时） |
| 2023-11-10 | FTXDM 转入正式清算 |
| 2023-12-19 | 美巴 Global Settlement Agreement |
| 2023-12-29 | 检方放弃第二审判 |
| 2024-01-19 | 第三巡回裁定审查员为强制任命（91 F.4th 148) |
| 2024-02-07 | Digital Assets Estimation Order：客户索赔按申请日 USD 定价（§502(c)；后续 opinion 2024-06-26 引 §502(b)) |
| 2024-03 | Anthropic 第一批出售约 $884M |
| 2024-03-28 | SBF 判 25 年、没收 $11.02B;Kaplan 认定三项 perjury |
| 2024-04 | SOL 主出售：25–30M locked SOL × $64 ≈ $1.9B |
| 2024-05-23 | Cleary 第一报告公开：S&C 留任无可挑战、举报人和解逾 $25M |
| 2024-05-28 | Salame 判 90 个月 |
| 2024-06-03 | IRS 和解 filing($200M priority + $685M subordinated) |
| 2024-07-29 | Bahamas DARE Act 2024 生效 |
| 2024-09-17 | SEC 诉 Prager Metis 和解公布（合计 $1.95M) |
| 2024-09-20 | Cleary 第二报告（Robinhood)：S&C 不知悉股份以客户资金购买 |
| 2024-09-24 / 10-30 / 11-20 | Ellison 判 24 个月 / Singh time served / Wang time served |
| 2024-10-07/08 | 计划确认（hearing 10-07、order entered 10-08) |
| 2025-01-03 | 计划 Effective Date |
| 2025-02-18 | 第一轮分配（Convenience 类；$1.2B 公告口径 / $454M 报表实付口径） |
| 2025-05-07 | MDL Promoter Order：14 项请求驳回 12 项，FL/OK 州证券法请求存续 |
| 2025-05-30 | 第二轮分配 >$5B |
| 2025-07-18 | GENIUS Act 签署成为法律 |
| 2025-09-30 | 第三轮分配约 $1.6B |
| 2026-03-31 | 第四轮分配约 $2.2B(5B US 类与 General 类达 100%) |
| 2026-05-22 | MDL 第二批和解动议：Fenwick $54M、Prager Metis $11.75M 等 |
| 2026-07-31 | 第五轮分配约 $900M（各主要类别 cumulative 103–120%) |

---

## 十一、未能核实清单

1. **「~$8.3B 经 North Dimension」**：无一手或权威二手来源支持此单独数字。可核实者仅为 SEC 口径「存入 Alameda 控制账户（含 North Dimension）的客户资产 more than $8 billion」（总额）与诉讼文件所举单笔 $73M 示例。
2. **Ellison 替代报表「隐藏 ~$7B」说**：无来源支持；庭审来源一致指向删去「FTX borrows」行项 **$9.9B**（其口头概括「$10 billion」）。发送版 total liabilities $10.3B vs 实际约 $15B 一说仅单一二手来源，待核级。
3. **审计 unqualified opinions**：由律所/财经媒体二手分析一致陈述，本轮未直读 Armanino/Prager Metis 审计报告原件 PDF;Ray 宣言仅确认收到 audit opinions 并表示不可 reliance。
4. **FTT 的 Alameda 持仓份额（约 90%）**：仅二手转引 Nansen 链上分析，未直读 Nansen 原报告。
5. **董事会「从未开会」的逐一点名版本**：Ray 宣言 ¶46 仅称「many entities… never had board meetings」（重点为 Antigua/Bahamas 实体），未逐一点名 FTX、Alameda、WRS。
6. **「107 debtors」**：未找到任何来源支持；已核实口径为新闻稿「约 130 家」、Kroll 转述 101 affiliated debtors、名单 134 家实体三说，该数勿用。
7. **SIM-swap 被告姓名「Schorlemer/Regnier」**：检索无 FTX 相关结果；已核实的 DOJ 起诉被告为 **Powell / Hernandez / Rohn**（D.D.C., 2024-02 解封）。且该起诉书未点名 FTX，受害者身份认定来自知情人士与 Elliptic 推断。
8. **「SBF 自称总捐约 $100M（含 dark money）」**：无法核实为其原话。其原话仅为两党金额大致相同、共和党部分全为 dark；**$100M+ 为 DOJ 指控/量刑备忘录口径**（2023-08 起诉与 2024-03 备忘录），不可合并表述。其 2022-05 的「north of $100M」系对 2024 周期的预计。
9. **Ellison/Wang/Singh 的 $11B forfeiture 精确数**：SBF 的精确数为 $11,020,000,000（判决书）；其余三人的「约 $11B」仅见报道通称/币圈媒体转述，未见 DOJ 新闻稿原文给出精确分位数。
10. **Salame 撤回认罪动议「motion denied」**：无此裁决记录；实际为其本人 2024-08-29 撤回 petition，Kaplan 表示 under advisement（§4.6）。
11. **Anthropic 第二批出售的准确月份**（2024-05 filing vs 2024-06 报道）与个别「late 2024」误传并存；第一批买家构成中 G Squared 属第二批（命题前提纠正）。
12. **Robinhood 股份「由财产方回购」**：与事实相反——回购方为 Robinhood、卖方为 US Marshals Service，财产方不是交易方（§7.3）。股数 55.3M（公告）/55.2M（没收令）双列。
13. **GBTC 出售总额**：$600M+（转 ETF 后三日口径）vs 约 $1B（全部售清口径）时点不同，未见财产方一手对账。
14. **第一轮分配金额**：$1.2B（公告口径）vs $454M（Trust Q1 2025 报表实付口径），Trust 未公开对齐解释。
15. **第五轮后官方累计分配总额**：Trust 未发布统一审计累计数；$10.312B 为 2026-06-30 时点数（第五轮之前）。
16. **巴哈马物业最终成交总额**：仅有 $199M 评估值，无一手成交汇总。
17. **PSRFT preferred equity 累计 $95M** 与 Anthropic 政府没收股出售得 $627M：均出自二手汇总/S-1 转述，未核一手报表。
18. **Cleary 关于 FTX US 偿付能力的阶段报告确切入卷日期**：未在一手卷宗核到，仅有通读汇总。
19. **S&C 破产期收费总额**：各时点口径并存（$42M/$110M/$200M 申请/$249M)，另有 $360M 说与 Reuters 冲突，不存在可定论的单一总额。
20. **Sequoia 专访确切删除日期**（11-09 vs 11-11 两说）；Paradigm 金额（$278M vs $290M）；Singh 捐款额（$8M/$11.7M/$9.7M 三列）；SBF 最高刑（110 vs 115 年两说，量刑阶段官方口径为 110 年）。
21. **Armanino 的 FTX 相关和解**：未核实到；截至 2025-10 其 MDL MTD 仍待决。**PCAOB 对两家所的 FTX 专项执法**：未发现（以「未发现」记录，非断言不存在）。
22. **德州就 FTX 推广人的独立行动**：未核实到可引用的判决/和解文件。

---

## 主要来源索引

- Declaration of John J. Ray III in Support of Chapter 11 Petitions and First Day Pleadings, Doc 24, *In re FTX Trading Ltd.*, Case No. 22-11068 (JTD), Bankr. D. Del.（2022-11-17）；FTX Debtors' First Interim Report（2023-04-09）与 Second Interim Report（Doc 1704-1, 2023-06-26）。
- *US v. Bankman-Fried*, 22-cr-673 (LAK), S.D.N.Y.：判决与 forfeiture（$11,020,000,000，第二巡回意见 24-961-cr 引述）；Gov't Sentencing Memorandum, Doc 410（2024-03-15）；DOJ 量刑新闻稿（2024-03-28）。
- SEC v. Bankman-Fried Complaint, 1:22-cv-10501（2022-12-13）；SEC v. Ellison & Wang Complaint, 1:22-cv-10794（2022-12-21）；SEC Press Release 2022-219；CFTC Complaint 与 Press Release 8638-22（2022-12-13）；SEC Press Release 2024-133（Prager Metis, 2024-09-17）及行政令 Rel. 34-101579、Rel. 34-105184。
- Report of Examiner Robert J. Cleary, ECF 15545（2024-05-23）与 Second Report（2024-09-20）；*In re FTX Trading Ltd.*, 91 F.4th 148 (3d Cir. 2024)。
- Confirmed Plan, D.I. 26404-1（含 §2.1.39 Consensus Rate、§2.1.67 Convenience Class、§4.4 Conversion Table, D.I. 7090-1)；Digital Assets Estimation Order（2024-02-07）与 Memorandum Opinion（2024-06-26）；Kroll solicitation 结果（2024-09-30 filing）。
- FTX Recovery Trust 分配公告（PR Newswire, 2025-02 / 2025-05-15 / 2025-09-19 / 2026-03-18 / 2026-07-17）与 Trust 财务报告（D.I. 30424；D.I. 36154, filed 2026-08-17）。
- SCB Media Releases（2022-11-10；2022-12-29；2023-01-02）；FTX Debtors / JPLs Cooperation Agreement 与 Global Settlement Agreement 公告（2023-01-06；2023-12-19）。
- *In re FTX Cryptocurrency Exchange Collapse Litigation*, 1:23-md-03076-KMM, S.D. Fla.：Promoter Order, ECF 890（2025-05-07）；第二批和解动议, ECF 1106（2026-05-22）；Armanino Notice, ECF 1003（2025-10-22）；Fenwick 命令, ECF 1017（2025-11-20）。
- Temasek 声明（2022-11-17）与主席声明（2023-05-29）；Sequoia 致 LP 函（2022-11-09，经 TechCrunch 全文转载）；OTPP 声明（2022-11-17）与 Bandola v. OTPPB, 2025 ONSC 7171。
- Congress.gov 立法记录：GENIUS Act, S.1582 / Public Law 119-27；CLARITY Act, H.R.3633（含 2026-09-15 Senate cloture 记录）；Digital Assets and Registered Exchanges Act, 2024 (Bahamas, Act No. 40 of 2024)。
- 庭审与事件报道：Reuters、AP、Bloomberg、CoinDesk、The Block、CNBC、Inner City Press（庭审逐日记录）——仅用于一手文件未覆盖的庭审证词与程序节点，承重数字均已尽量回溯至上述文件类来源。
