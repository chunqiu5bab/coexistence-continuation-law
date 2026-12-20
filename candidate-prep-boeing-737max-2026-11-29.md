# Candidate prep — Boeing 737 MAX，2018–2025（NOT a case, NOT registered）

Status: fact-checking/preparation only, built 2026-11-29 (America/Toronto).
Do NOT write this into ~/workspace/philosophy/coexistence-continuation-law-v1.md,
do NOT change v1.0, its version, or its counterexample register, and do NOT
present this as a numbered case unless Kaiyu explicitly picks it. Cases
001–056 are complete; the next number depends on pick order (057 if picked
next). This file verifies and extends the Boeing entry in
`candidate-screening-2026-11-29.md` （第四组 §1, shortlist #5). Where figures
diverge between sources they are double-listed, never collapsed. Unverified
items are marked as such.

## Why this candidate

双形态候选（筛选原文）：
- **G2 客观翼**：有逐字＋时间戳的公开声明（2018-11-27 新闻稿；2019-04
  Muilenburg 声明），其后被 SEC 命令以内部知情记录矛盾之——本组最干净的
  G2 标本。
- **脱钩（刑事线）**：众议院报告（2020-09）＋DOJ 事实陈述以书面确立
  管理/认证责任；刑事结果仅实体级（DPA→违约→认罪被拒→NPA→撤销），
  唯一个人被诉且无罪。**部分对冲（筛选原文）**：Muilenburg 确付 $1M SEC
  民事罚款，不承认不否认——脱钩是刑事与民事之分，非绝对零个人制裁。
- 附带可测（筛选语境，非本件判定）：MCAS 作为手段害在 G1(c）分层审查
  （计划/方法/操作）下的位置；FAA ODA 认证委托周界。

## Scope lock（开案前须经 Kaiyu 确认）

- 范围锁 MCAS 设计/认证/披露链与刑事-民事制裁轨，不扩及 2024 年
  Alaska 1282 门塞事件本身（该事件只作为 DPA 违约认定的背景事实入账，
  其自身成因不在本案范围）。
- 不得在 DPA 事实陈述/SEC 过失认定之外断言个人刑事罪责（SEC 诉*过失*
  反欺诈违法，§§17(a)(2)–(3)；筛选注意事项原文）。
- 害的日期在 2023 年前；2024–25 违约/解决尾段是近的（筛选原文）。

---

# Sourced fact base (verified 2026-11-29)

## 1. The two crashes and MCAS's role per official reports

- **Lion Air JT610, 2018-10-29**：Boeing 737 MAX 8 (PK-LQP)，雅加达起飞后
  约 13 分钟坠入爪哇海，机上 **189 人**全部死亡。
- **Ethiopian ET302, 2019-03-10**：737 MAX 8 (ET-AVJ)，亚的斯亚贝巴起飞后
  约 6 分钟坠毁，**157 人**（149 乘客＋8 机组）全部死亡。两起合计 **346**。
- **KNKT（印度尼西亚国家运输安全委员会）最终报告，2019-10-25**：不设单一
  可能原因，列 **九项促成因素**（明示顺序不表示贡献程度），包括：MCAS
  设计与安全评估、机组反应假设、FAA 认证过程、错校的更换 AOA 传感器、
  狮航维护/文书/培训问题。报告原文（经 NPR 转引）：「The design and
  certification of the MCAS … did not adequately consider the likelihood of
  loss of control of the aircraft. A fail-safe design concept and redundant
  system should have been necessary for the MCAS.」更换的 AOA 传感器在佛州
  Xtra Aerospace 维修后**错校 21 度**，安装时据报告很可能未经测试；前一
  航班已出现同类故障。
- **EAIB（埃塞俄比亚飞机事故调查局）最终报告，2022-12-23**：可能原因原文：
  「Repetitive and uncommanded airplane-nose-down inputs from the MCAS due
  to erroneous AOA input, and its unrecoverable activation system which made
  the airplane dive with the rate of -33,000 ft/min close to the ground was
  the most probable cause of the accident.」促成因素集中于 MCAS 设计、
  737 MAX 设计与认证、Boeing 培训/运行材料；**未论及人为因素/机组行为**。
- **NTSB 与 BEA 的异议（2022-12-27 起）**：EAIB 既未采纳也未附录 NTSB/BEA
  意见（ICAO Annex 13 第 6.3 章程序问题）。两家均同意 MCAS 的促成作用，
  但认为可能原因还应包括机组处置：NTSB 提出两项附加因果因素（MCAS
  非指令低头输入；机组未能充分使用人工电动配平与推力管理）与两项促成
  因素（运营人未确保机组按 Boeing FCOM 公告与 FAA 紧急 AD 处置；外物撞击
  损坏 AOA 传感器）。**分歧双列：EAIB「MCAS 单独致不可恢复」vs NTSB「按
  当时程序适当处置本可恢复」。**
- **停飞**：FAA 2019-03-13 停飞全部 737 MAX（SEC 命令 ¶6）；2020-11-18
  解除（适航指令，附设计更改与新培训要求），共 **619 天**。

## 2. Certification/design record

- **MCAS 原始设计**（SEC 命令 ¶20）：仅在高速（Mach 0.6–0.8）＋高 AOA
  条件下工作，「outside the normal flight envelope」，正常商业飞行不应触发。
- **MCAS 扩张（MCAS Expansion）**（SEC ¶¶21, 26）：2016-03 前后，Boeing
  将工作速度范围扩至 Mach 0.2–0.8（覆盖正常飞行速度，包括初始爬升与最终
  下降），并**显著增大低速下的指令权限**（压低机头的程度）。
- **权限数字 0.6°→2.5°**：KNKT 最终报告认定 Boeing 将 MCAS 移动水平安定面
  的最大限值自 0.6 度增至 2.5 度，且「the higher limit caused a much
  greater movement of the stabilizer than was specified in the original
  safety assessment document」；改后提交 FAA 的 Stabilizer System Safety
  Assessment 未及时更新，致「FAA would not be able to reassess the safety
  of the design change」。Seattle Times（2019-03-17）另报：入役时 MCAS
  移动尾翼幅度为初始安全分析所载的四倍以上。**0.6°→2.5° 为 KNKT 认定，
  「四倍以上」为新闻报道口径，分列。**
- **单传感器设计**：MCAS 仅取一只 AOA 传感器输入（两起事故均由错误 AOA
  数据反复触发，SEC ¶5；KNKT/EAIB 同）。修复后设计（2020 AD）：双 AOA
  传感器读数比对（差逾 5.5 度则禁用）、取消反复激活、飞行员可接管。
- **危害分级**：Boeing 的 System Safety Analysis 将 MCAS 故障评为
  「hazardous」——**低于「catastrophic」一级**；但按 Seattle Times 报道，
  即便「hazardous」级（概率要求 1/10⁷）通常也要求至少双输入通道，而设计
  仍为单传感器。**来源等级：Seattle Times 对 SSA 的报道（经 Pulitzer 奖
  页面转引），SSA 原文未打开——开案时须以众议院报告/DPA 事实陈述核一手。**
- **向 FAA-AEG 的陈述（SEC 命令 ¶¶25–31）**：
  - 自 2015-06 前后，负责与 FAA-AEG 沟通的 Boeing 雇员（Employee-1/2，
    737 MAX Flight Technical Group 高级成员）向 AEG 将 MCAS 表述为仅在
    正常包线外、极特定高速场景下才可能激活、商业飞行员几乎不会遇到的
    功能。
  - 2016-08 前后 AEG 临时决定接受仅计算机培训（CBT-only）并在差异培训
    与手册中略去 MCAS；**当时 AEG 不知 MCAS 扩张**（¶27）。
  - 2016-11-15 模拟机试飞中 Employee-1 发现 MCAS 在低速工作，当日聊天
    记录原文（¶29）：「Oh shocker alerT! / MCAS is now active down to
    M[ach] .2 / It's running rampant in the sim[ulator] on me… / so I
    basically lied to the regulators (unknowingly)」；Employee-2 回复：
    「[I]t wasn't a lie, no one told us that was the case」。
  - 其后未向 AEG 通报扩张；2017-01-17 Employee-1 致 AEG 邮件原文（¶30）：
    「Flight Controls: Delete MCAS, recall we decided we weren't going to
    cover it in the [manuals] or the CBT … since it's way outside the
    normal operating envelope.」
  - 2017-07-05 AEG 发布 FSB Report，未含 MCAS 任何信息；MAX 于 2017 年中
    入役时 MCAS 不在飞行手册、培训材料与差异培训之内（¶31）。
  - **注（SEC 命令脚注 2）**：MCAS 扩张曾反映在提交 FAA *另一部门*
    （适航认证标准组）的文件中，但该组不负责培训/手册审批——「向 FAA
    披露」一格须按部门分列，不得合并表述。
- **培训的经济约束**（SEC ¶24）：Boeing 在认证前即向航空公司宣传、并在
  某些合同中保证仅需 CBT；一份与大航空公司的购机协议约定若 FAA 要求
  超出 CBT 的培训，Boeing 每机退款最高 $1M。
- **众议院交通与基础设施委员会最终报告，2020-09-16**（18 个月调查；页数
  分歧双列：委员会新闻稿称 238 页，Al Jazeera 报道称 246 页）：五大主题
  ——生产压力；错误的设计与性能假设（MCAS；且预期不知 MCAS 存在的飞行员
  能处置其故障）；**隐瞒文化**（向 FAA、客户、飞行员隐瞒关键信息，包括
  内部测试数据：一名 Boeing 试飞员在模拟机中用时逾 10 秒才诊断并响应
  非指令 MCAS 激活，该飞行员称该状态为「catastrophic」）；**利益冲突的
  代表**（FAA 对 Boeing 的监督结构固有利益冲突）；FAA 管理层对自身专家
  的压制（经二手摘要）。报告结论原文（新闻稿引）：「The MAX crashes
  were… a horrific culmination of a series of faulty technical assumptions
  by Boeing's engineers, a lack of transparency on the part of Boeing's
  management, and grossly insufficient oversight by the FAA」。ODA 委托：
  MCAS 安全分析由 Boeing 雇员（经 FAA 授权）完成，FAA 未独立核实即接受
  （经二手摘要；开案时核报告原文）。
- **FAA 认证时间线**（SEC ¶17）：Boeing 2011 年开始设计 MAX，2012 年提交
  补充型号合格证（ATC）申请，FAA 于 2017-03 颁发 ATC。

## 3. The verbatim statements and the SEC order's contrary findings

（本项对应任务第 3 点。筛选所引「一手核实逐字声明」实为两组*公开*声明；
向 FAA-AEG 的陈述属 §2 的 SEC ¶¶25–31/DPA 事实陈述一格，两格分列。）

**声明一（2018-11-27 新闻稿）**——SEC 命令 ¶¶8, 48, 50 逐字引：
> 「As our customers and their passengers continue to fly the 737 MAX to
> hundreds of destinations around the world every day, they have our
> assurance that the 737 MAX is as safe as any airplane that has ever flown
> the skies.」

- Muilenburg 主导起草并批准（¶8）；2018-11-27 下午以邮件批准，原文
  （¶49）：「Looks great – factual, and sticks to the report while making
  our key points. Good to go here …」。
- 草稿演变（¶¶41–48）：早期版本曾提及与 FAA 合作「expedite the
  development and certification of a flight control software update」；
  2018-11-21 Muilenburg 指示加入狮航初步报告的事实讨论并**建议删去 MCAS
  软件重新设计的内容**；此后草稿不再提及 MCAS 软件更新，并加入上述
  「as safe as any airplane」保证。
- **SEC 的相反认定**（¶¶34, 37, 39, 53）：Boeing 安全审查委员会（SRB）
  于 2018-11-04/06/15 会议认定错误 AOA 数据反复触发 MCAS 所需的高机组
  工作负荷构成须整改的「airplane safety issue」；2018-11-15 前后安全
  工程师决定须重新设计 MCAS 软件（Boeing 自评约 27 个月内完成；FAA
  自行分析约 8 个月、后缩至约 7 个月，¶¶37–38）；Muilenburg 于
  2018-11-15 前后已知 SRB 认定与重新设计工作。新闻稿**只字未提 MCAS**
  （¶50）。SEC 认定（¶53）：该保证在未披露上述事实的情况下「was
  misleading under the circumstances」；Muilenburg 未尽合理注意（¶¶12,
  53）。次日（2018-11-28）Boeing 股价收涨 4.8%（¶52）。
- 附带事实（¶¶35–36）：Boeing 于 2018-11-06 向运营人发公告（未点名
  MCAS，指示按「runaway stabilizer」程序处置）；FAA 于 2018-11-07 发紧急
  适航指令，称该问题为「unsafe condition」。

**声明二（2019-04 Muilenburg 公开声明）**——SEC 命令 ¶9 逐字引（2019-04-24
一季度业绩电话会及 2019-04-29 股东会后对记者）：
> 「there was no surprise or gap or unknown … that somehow slipped through
> [the] certification process」；Boeing had「gone back and confirmed …
> that we followed exactly the steps in our design and certification
> processes that consistently produce safe airplanes」。

- **SEC 的相反认定**（¶10）：在此之前，Boeing 在回应 DOJ 刑事调查传票时
  已发现文件，显示 MCAS 运行范围的关键事实**未向 FAA-AEG 披露**；内部
  合规审查另行认定 MCAS 与认证过程存在文书缺口与不一致；Muilenburg
  已听取上述文件与合规审查核心结论的简报；其 2019-04 声明时公众不知
  这些事实。
- 合规审查细节（¶¶56–58）：MCAS Certification Compliance Review 于
  2018-11-21 前后组建，2018-12-17 前后向 Boeing 高层与 FAA 代表汇报
  初始结论（Muilenburg 同时听取核心结论简报）；审查结论为认证过程符合
  FAA 规章，但指出文书缺口，包括对「反复非指令 MCAS 激活不比单次更
  危险」这一贯穿设计/测试的假设缺乏充分支持文件——该假设其后被 SRB
  质疑。

## 4. The DOJ track: DPA (2021) → breach (2024) → plea rejected → NPA (2025)

- **延期起诉协议（DPA），2021-01-07**（N.D. Tex. 4:21-cr-00005-O）：Boeing
  被控一项共谋欺诈美国罪（18 U.S.C. §371，针对 FAA AEG 的评估）。总刑事
  金额 **$2,513.6M**，构成为：刑事罚款 **$243.6M**；航空公司客户赔偿
  **$1.77B**（其中大部分已在先前季度计提为客户考虑金——Boeing SEC 文件
  口径，经 Leeham News 转引）；**$500M** 坠机受害者受益人基金。期限三年，
  期满合规则撤销指控。Boeing 同意在任何被延期的起诉中不争议事实陈述。
- **违约认定，2024-05-14**：DOJ 致 O'Connor 法官函（Dkt. No. 199）认定
  Boeing 违反 DPA——原文（经多家转引）：「The Government has determined
  that Boeing breached its obligations … by failing to design, implement,
  and enforce a compliance and ethics program to prevent and detect
  violations of the U.S. fraud laws」。函件未提 2024-01-05 Alaska 1282
  门塞事件（该事件在 DPA 期满前数日发生，DOJ 另行调查）。Boeing 公开
  表示不同意违约结论（「We believe that we have honored the terms of that
  agreement」）。
- **认罪协议（2024-07 达成）与被拒（2024-12-05）**：Boeing 同意就同一项
  共谋罪认罪、支付逾 $240M 罚款、三年缓刑并接受独立合规监察员（DOJ
  选任、Boeing 有输入）。O'Connor 法官于 2024-12-05 下令拒绝（ECF 282），
  两项理由原文：「the plea agreement requires the parties to consider race
  when hiring the independent monitor. Additionally, the plea agreement
  marginalizes the Court in the selection and monitoring of the independent
  monitor. These provisions are inappropriate and against the public
  interest.」法院未就金额裁决；命令双方 30 日内商议后续。受害者家属曾
  反对该协议（要求最高 $24.8B 及更严监察——经 ch-aviation 转引，家属
  主张口径）。
- **不起诉协议（NPA），2025-05-29**（DOJ 案件页一手）：DOJ 依 Rule 48(a)
  动议**无偏见撤销**（dismiss without prejudice）刑事指控，不再就事实陈述
  所涉行为起诉 Boeing（刑事税务除外）。Boeing 同意对「conspiracy to
  obstruct and impede the lawful operation of the Federal Aviation
  Administration Aircraft Evaluation Group」的指控基础作承认（**非认罪**，
  经 Insurance Journal 转引 NPA 条款）。金额（约 $1.1B）：刑事罚款
  **$487.2M**（其中半数 $243.6M 已在 DPA 阶段支付）；新设受害者基金
  **$444.5M**（按受害者均分）；合规/安全投入约 **$455M**；由 Boeing
  自选合规顾问（Independent Compliance Consultant）而非独立监察员。
  **分歧注：一二手汇总（talli.ai）将「$455M」记为新增受害者赔偿，与
  Insurance Journal/ObserverID 的 $444.5M 基金＋$455M 合规投入口径冲突；
  以 DOJ 案件页所附 NPA 原文为准，开案时核。**
- **撤销与上诉终局**：2025-11-06 O'Connor 法官批准 DOJ 撤销动议，书面裁定
  称新协议「fails to secure the necessary accountability to ensure the
  safety of the flying public」，但法院无权仅因不同意政府的公共利益判断
  而拒绝，且政府未恶意行事、已履行《犯罪受害者权利法》义务。家属向第五
  巡回法院申请强制令（2025-11-13）；DOJ 案件页记口头辩论定于 2026-02-05。
  **第五巡回法院裁决日期分歧双列（均为二手）**：ch-aviation 称 2026-03-31
  三法官一致驳回（DPA 挑战因 Boeing 已违约而无实际意义；NPA 方面认定
  检察官已履行与家属协商义务）；undercover.games 称 2026-06-18 驳回
  「final appeals」。开案时以第五巡回法院案卷（25-11253）核一手。
- **受害者基金合计**：$500M（2021 DPA）＋$444.5M（2025 NPA）＝ **$944.5M**，
  按 346 名受害者均分约 **$2.73M/人**（Ribbeck Law 2026-08 公布口径，
  经 ObserverID/Daily Nation 转引；首批 $500M 已于 2021 年起发放，约
  $1.45M/人）。两刑事解决总价值约 $3.64B（$2.5B＋$1.14B，二手汇总口径）。
- **民事轨（与刑事分列）**：逾 90% 的 150+ 非正常死亡诉讼已和解（经
  Simple Flying 2026-05 转引）；民事和解总额约 $2B 为**估计**（多数个案
  金额保密，ObserverID 口径）；已知个案：Shika Garg 家属 2025-11 和解
  逾 $28M；Samya Rose Stumo 家属 2026-05-13 陪审团裁决 $49.5M（均经
  Seattle Times/Simple Flying 转引）。另有 Boeing 自设 $50M 737 MAX
  Victim Fund（Feinberg 管理，每户 $144,500，经二手汇总）——与 DOJ
  基金分列。

## 5. Individual liability

- **Mark A. Forkner**（前 737 MAX 首席技术飞行员）：2021-10 被大陪审团起诉
  （欺骗 FAA AEG、图谋欺诈美国航空公司客户）；**2022-03-23 联邦陪审团
  全部无罪**（DOJ 新闻稿更新一手确认）。审判时为四项电汇欺诈罪名（原六项，
  两项庭前撤销）；陪审团商议不足两小时。其辩护要点：工程师从未告知其
  MCAS 范围已扩张，他向 FAA 所言即其所知。
- **唯一被刑事起诉的个人**：Forkner 是唯一因两起坠机被刑事起诉（并受审）
  的个人（Law360/IndustryWeek 均如此记；筛选原文同）。
- **无高级管理人员被诉**：筛选载 DOJ 致 Warren 参议员函（2024-10 往来）
  确认对 Boeing 的重罪指控、拟认罪、Forkner 起诉以无罪终结，未述其他
  个人指控——**本件未按一手核该函，开案时核（见未核实清单）**。本件所搜
  记录未见其他个人被指控。
- **Muilenburg**：2019-12 被 Boeing 免职。SEC 民事罚款 **$1M**（见 §6）。
  离职补偿 $62.2M、放弃 $14.6M 未归属股票——**二手（undercover.games），
  未核一手（见未核实清单）**。
- **实体级刑事结果**：刑事轨终点为 NPA＋指控撤销（无偏见），Boeing 对
  指控基础作承认但非认罪（§4）。筛选的对冲注成立：脱钩是刑事与民事之分
  ——Muilenburg 有 $1M SEC 民事罚款（不承认不否认）。

## 6. SEC settlement (2022)

- **2022-09-22**：SEC 对 Boeing（Rel. No. 11105）与 Muilenburg（Rel. No.
  11106）发布停止令。认定两者**过失**违反《证券法》§§17(a)(2)–(3)
  （未尽合理注意致 2018-11-27 新闻稿与 2019-04 声明对投资者构成实质
  误导）。罚款：Boeing **$200M**、Muilenburg **$1M**，**不承认不否认**
  认定；设 Fair Fund 赔付受损投资者（2024-02-05 命令确认 $201M 已全额
  支付并存入财政部指定账户，Epiq 任基金管理人）。
- SEC 新闻稿（2022-170）要点：两人在得知 MCAS 构成持续安全问题后仍向
  公众保证 MAX「as safe as any airplane that has ever flown the skies」；
  第二起坠机后又在知悉相反信息的情况下保证认证过程无疏漏。
- **2019-02 Boeing 在新闻稿后发行并出售 $1.5B 债务证券**，当时未撤回或
  修改该误导性声明（SEC ¶55）。

## 7. Divergences (double-listed, attributed)

1. **总成本**：直接成本约 **$20B**（银行估值，2020-11 时点）vs Boeing
   自行分项约 $20B（含客户赔偿 $8.6B）vs Bank of America 估 **逾 $25B**
   （不含失单与折扣）；间接成本 **逾 $60B**（失单约 1,200 架，可能以优惠
   价格收回）。均为估计，非审计数。Boeing 2019 年估计损失 $18.4B
   （2020-01 公司估计口径）。
2. **MCAS 权限增幅**：KNKT 认定 0.6°→2.5° vs Seattle Times「四倍以上」
   （以初始安全分析所载为基）——口径不同，分列。
3. **ET302 恢复可能性**：EAIB 可能原因（MCAS「unrecoverable」）vs NTSB
   意见（按当时程序处置本可恢复）——官方记录内分歧，分列。
4. **向 FAA 披露**：MCAS 扩张在适航组文件中有载（SEC 脚注 2）vs AEG
   不知扩张（SEC ¶27）——按部门分列，不得合并。
5. **众议院报告页数**：238 页（委员会新闻稿）vs 246 页（Al Jazeera）。
6. **2025 NPA 金额切分**：$444.5M 受害者基金＋约 $455M 合规投入
   （Insurance Journal/ObserverID）vs 一汇总将 $455M 记为受害者赔偿
   （talli.ai）——以 NPA 原文为准。
7. **第五巡回法院裁决日期**：2026-03-31（ch-aviation）vs 2026-06-18
   （undercover.games）——均为二手，以案卷为准。
8. **民事和解总额**：约 $2B 为估计（个案多保密）；刑事轨受害者基金
   $944.5M 为文书数。两数口径不同，分列。

## 8. Unverified — do not carry into a fact base without further checking

- DOJ 致 Warren 参议员函（2024-10）内容——筛选转引，本件未开一手。
- Muilenburg 离职补偿 $62.2M／放弃股票 $14.6M——二手，未核 Boeing
  委托书/SEC 文件。
- System Safety Analysis「hazardous」分级——Seattle Times 报道口径，
  SSA 原文未打开；众议院报告原文中的 ODA 委托细节本件经二手摘要。
- KNKT 九项促成因素的完整原文措辞（本件经 NPR/汇总转引，未开 KNKT
  报告 PDF 原文）。
- EAIB 最终报告全文（本件经 Flightradar24/Wikipedia 转引可能原因句；
  促成因素清单未逐条核原文）。
- 2025 NPA 的合规顾问人选、期限与报告条款细节（DOJ 案件页附 NPA 原文，
  本件未逐条读）。
- 第五巡回法院裁决（25-11253）的确切日期与理由——以案卷核。
- 民事和解总额（约 $2B）为估计；剩余未决民事案件数（约 10 件，二手）。
- 是否有其他个人曾被调查而未被指控——所搜公开记录未见，属「未见」而非
  「确无」。
- FAA 2025-09 对 Boeing 的 $3M 质量罚款（Simple Flying 表内一行）——
  未核 FAA 一手。

## Sources

- SEC Order (Muilenburg), Rel. No. 11106, 2022-09-22:
  https://www.sec.gov/litigation/admin/2022/33-11106.pdf （已打开核实
  ¶¶1–58）
- SEC press release 2022-170, 2022-09-22:
  https://www.sec.gov/newsroom/press-releases/2022-170
- SEC Fair Fund order, Rel. No. 99467, 2024-02-05:
  https://www.sec.gov/files/litigation/admin/2024/34-99467.pdf
- DOJ press release, DPA, 2021-01-07:
  https://www.justice.gov/archives/opa/pr/boeing-charged-737-max-fraud-conspiracy-and-agrees-pay-over-25-billion?source=content_type:react|first_level_url:news|section:main_content|button:body_link
- DPA text (N.D. Tex. 4:21-CR-005-O):
  https://www.justice.gov/opa/press-release/file/1351326/dl?inline=
- DOJ case page, United States v. The Boeing Company (NPA 2025-05-29,
  dismissal order 2025-11-06, Fifth Circuit schedule):
  https://akamai-staging.justice.gov/criminal/criminal-fraud/case/united-states-v-boeing-company
- DOJ press release, Forkner indictment (updated with 2022-03-23 acquittal):
  https://www.justice.gov/archives/opa/pr/former-boeing-737-max-chief-technical-pilot-indicted-fraud
- House Transportation & Infrastructure Committee final report release,
  2020-09-16:
  https://larsen.house.gov/news/documentsingle.aspx?DocumentID=2416
- KNKT final report coverage (NPR/WHRO, 2019-10-25):
  https://www.whro.org/news/2019-10-25/pilots-ground-crew-share-blame-for-lion-air-737-max-crash-indonesian-report-says
- EAIB final report coverage (Flightradar24, 2022-12-23 report; NTSB/BEA
  comments): https://www.flightradar24.com/blog/aviation-news/aviation-safety/ethiopian-302-final-report/
- NTSB comments on EAIB report (AVweb, 2022-12-27):
  https://avweb.com/aviation-news/ntsb-challenges-ethiopian-aviation-authority-on-max-crash-final-report/?fbclid=PAAaYHvKagQ9U_GaPMq0FUIcNblPACrghnXvvftSC6NI2DM7goxryU1FXSl60
- DOJ breach letter coverage (WAMC/AP, 2024-05-14):
  https://www.wamc.org/2024-05-14/doj-says-boeing-broke-deal-that-avoided-prosecution-after-2-fatal-737-max-crashes?_amp=true
- Plea rejection order coverage (AP via WTAP, 2024-12-05; order text via
  DOJ FOIA release):
  https://gray-wtap-prod.cdn.arcpublishing.com/2024/12/05/us-judge-rejects-boeings-plea-deal-conspiracy-case-stemming-fatal-plane-crashes/
  ；https://www.justice.gov/oip/media/1471986/dl?inline
- Dismissal/NPA approval coverage (AP via WCBE, 2025-11-07):
  https://www.wcbe.org/npr-news/2025-11-07/boeing-wont-face-criminal-charge-over-737-max-crashes-that-killed-hundreds-of-people
- Fifth Circuit denial coverage (ch-aviation, 2026-03-31 ruling):
  https://www.ch-aviation.com/news/165476-us-court-blocks-families-challenge-of-boeing-max-deal
- Forkner acquittal coverage (Bloomberg Law, 2022-03-23):
  https://news.bloomberglaw.com/white-collar-and-criminal-law/ex-boeing-pilot-acquitted-in-criminal-case-tied-to-737-max-1
- Seattle Times SSA reporting (Pulitzer page, 2019-03-17):
  https://www.pulitzer.org/winners/dominic-gates-steve-miletich-mike-baker-and-lewis-kamb-seattle-times
- Victim fund totals (ObserverID/Ribbeck Law, 2026-08):
  https://observerid.com/boeing-737-max-crash-victims-to-receive-us944-5-million-in-criminal-compensation
- Screening entry: `candidate-screening-2026-11-29.md` 第四组 §1.

## Exam questions a run would need to answer (not yet answered)

1. **G2 客观翼**：2018-11-27 与 2019-04 两组声明（逐字在 §3）对 SEC 的
   相反认定（¶¶8/10 及 ¶¶34–58 的内部知情记录）——客观翼的「重大遗漏」
   是否成立、主观意图只进责账的定级如何。
2. **脱钩（刑事线）**：书面确立的责任（众议院报告＋DPA 事实陈述）→
   实体级 DPA→违约→认罪被拒→NPA＋撤销，唯一个人无罪，Muilenburg $1M
   SEC 民事罚款——刑事/民事之分是否构成脱钩标本，还是部分对冲使其
   不构成。
3. **G1(c）分层**：MCAS 扩张（2016-03）作为方法层决定、单传感器设计、
   「hazardous」分级、向 AEG 的陈述与隐瞒——计划/方法/操作三层各过
   哪几门。
4. **ODA 委托周界**：安全分析由被监管方雇员完成且 FAA 未独立核实——
   周界家族的哪一形态（与已毕业的核实独立性 Y/P/R 如何对位）。
5. **赔偿线**：刑事轨 $944.5M（均分）与民事轨（个案差异极大、约 $2B
   估计）双通道——J 的两通道覆盖与 AZ 同害不同价标注如何入账。

## Run cost note

一手文书在手（SEC 命令已打开核实、DOJ 案件页含 NPA 与撤销令、DPA 原文、
众议院报告新闻稿）；开案时须补读：KNKT/EAIB 报告原文、众议院报告原文
（ODA 部分）、DOJ-Warren 函、第五巡回法院案卷。刑事轨已于 2025-11-06
撤销、2026 年上诉驳回（日期待核），记录闭合。
