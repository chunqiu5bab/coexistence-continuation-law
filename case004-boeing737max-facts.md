# 案例 004 事实文件：波音 737 MAX（两次空难、MCAS 系统、认证与生产问题）

> 本文件仅为事实汇编，不含伦理判定与结论。所有数字均来自下列实际查阅的来源；来源之间不一致的，两数并列并标注「分歧」。诉讼文书中的指控性陈述标注为「诉状称」或「指控称」，并注明证据等级。汇编日期：2026-11-14；汇编截止时点：2026-11-14（2026 年 3 月 31 日第五巡回法院裁定等个别 2026 年进展已纳入者，另行注明日期）。
>
> 范围：本表覆盖 2011 年 MAX 项目启动至 2025 年 11 月 6 日刑事指控被驳回，及 2024 年 1 月阿拉斯加航空 1282 舱门塞事件与 2025 年 6 月 NTSB 最终报告（法则文件登记中的「后局」导火索）。2026 年 3 月第五巡回法院维持驳回的裁定作为「后局之后」单列，不属法则文件登记原范围。

## 范围与来源说明

优先一手与准一手文件：印尼 KNKT（Komite Nasional Keselamatan Transportasi，国家运输安全委员会）狮航 610 最终报告（2019-10）；埃塞俄比亚 EAIB（Ethiopian Aircraft Accident Investigation Bureau）埃航 302 最终报告（2022-12-23）；美国 NTSB 2019-09-19 安全建议报告（Assumptions Used in the Safety Assessment Process and the Effects of Multiple Alerts and Indications on Pilot Performance）与 2025-06-24 阿拉斯加 1282 最终报告 AIR-25-04；美国众议院交通与基础设施委员会多数党工作人员最终报告《The Design, Development & Certification of the Boeing 737 MAX》（2020-09-16，238 页，一说 245–250 页，见分歧）；美国司法部（DOJ）2021-01-07 延期起诉协议（DPA）新闻稿与刑事起诉书（United States v. The Boeing Company, No. 4:21-cr-00005-O, N.D. Tex.）、2021-10-14 对 Mark Forkner 的起诉新闻稿、2024-05-14 违反 DPA 的认定、2025-05-29 不起诉协议（NPA）；美国证券交易委员会（SEC）2022-09-22 和解新闻稿；FAA 适航指令与复飞指令。新闻报道一律标「报道级」；诉状／刑事起诉书中的指控标「指控口径」；DPA 的「事实陈述」（Statement of Facts）为波音承认的事实，标「DPA 承认事实」；NTSB／KNKT／EAIB 的「可能原因」（probable cause）为安全调查结论，不等同于法律责任认定。

**对法则文件登记前提的核对与更正**（照系列惯例，记更正不抹平；法则文件本身不动）：

1. **TARAM 预测的口径须补全**：法则文件作「预测缺陷不纠正则机队寿命内可再发生多达 15 起致命坠机」。众议院委员会的表述确为「if left uncorrected, the MCAS design flaw … could result in as many as 15 future fatal crashes over the life of the fleet」；但 FAA 内部分析的完整口径是 **15.4 起**、**45 年**、机队 **4,800 架**、死亡 **2,921 人**（众议院转述作「约 2,900 人」）。另有关键分歧：FAA 官员称该分析假设「未采取任何行动」、即未计入已发布的紧急适航指令；委员会工作人员称向委员会作简报的 FAA 技术专家表示分析已计入 FAA 初步行动、仍预测继续坠机。两说并列，见第四节。
2. **「全球停飞约 20 个月」须限定口径**：美国 FAA 的停飞期为 2019-03-13 至 2020-11-18，共 **619 天**、约 20 个月；但各国民航当局复飞时间不同——中国民航局的停飞令直至 2023-01-13 才解除（部分口径作 2022 年底复飞许可），故「全球停飞 20 个月」仅指美国口径／多数市场口径，不可作全球统一口径。见第七节。
3. **2025 年 NPA 的金额须拆开「新增」与「累计」**：法则文件作「再付约 11 亿美元」。NPA 的构成是：刑事罚金总额 **$487.2M**（其中 $243.6M 为 2021 年 DPA 已付，新增 $243.6M）＋遇难者受益人基金新增 **$444.5M**＋合规／安全／质量投入至少 **$455M**，新增合计约 **$1.143B**（一说「约 $1.1B」）。只写「约 $1.1B」会掩盖 $487.2M 是累计口径。见第十节。
4. **Forkner 案的罪名数与评议时长有分歧**：起诉书共 6 项罪名（2 项航空部件欺诈＋4 项电信欺诈）；审判时陪审团就 4 项电信欺诈罪裁定无罪（2022-03-23）。评议时长一说「不足 2 小时」，一说「90 分钟」。见第九节。
5. **2012 年模拟测试的细节须精确化**：法则文件作「2012 年模拟测试曾出现试飞员反应逾 10 秒」。众议院报告的准确表述是：2012-11-01 两名波音雇员之间的邮件显示，一名试飞员在模拟机上对非指令 MCAS 激活的诊断与反应耗时逾 10 秒，该试飞员称该情形为「catastrophic」；该信息至少见于 6 份内部文件，未告知 FAA 与客户；波音最终认定的飞行员反应时间为 4 秒或更短，据此将相关失效定为「major」而非「catastrophic」等级。见第三节。
6. **MCAS 权限扩大的时间与幅度**：法则文件作「权限于 2016 年显著扩大」。准确表述：原设计权限约 **0.6°** 水平安定面偏转、仅高速；飞行测试中扩大至 **2.5°**、扩展至低马赫数；提交 FAA 的系统安全分析未随之更新。见第二节。
7. **阿拉斯加 1282 的高度与受伤人数有分歧**：舱门塞脱落高度一说约 **14,830 英尺**，一说约 **16,000 英尺**；机上 177 人（171 名乘客＋6 名机组），无死亡；受伤人数一说 8 人轻伤（NTSB 报告摘要口径），另有报道作 3 人。见第十一节。
8. **KNKT 报告编号与发布日期有分歧**：报告编号一说 KNKT.18.10.35.04，一说 KNKT.18.10.33.04（KNKT 官网 PDF 文件名用后者）；发布日期一说 2019-10-24，一说 2019-10-25。见未核实清单第 1 项。
9. **法则文件登记之外的后续**：2024-07，波音一度同意认罪（认罪协议）；2024-12，O'Connor 法官驳回该认罪协议；2025-05 改签 NPA；2025-11-06 驳回指控；**2026-03-31**，第五巡回法院三人合议庭一致驳回遇难者家属的撤销 NPA 申请，维持驳回。法则文件登记只写到 2025 年 11 月驳回，本表补至 2026 年 3 月并注明日期。见第十节。
10. **「唯一被刑事起诉的个人」确认无误，但须补一句**：DPA 承认事实称两名技术飞行员欺骗了 FAA AEG，其中一人为时任首席技术飞行员 Forkner，另一人（后任首席技术飞行员）未被起诉、姓名未在 DPA 新闻稿中公布；Forkner 是唯一被刑事起诉的个人。见第九节。

---

## 一、机型与项目背景

- **机型**：波音 737 MAX（737-8 为主力型号；两起空难机型均为 737-8／737 MAX 8；阿拉斯加 1282 为 737-9／737 MAX 9）。737 系列的原始型号合格证可追溯至 1967-12-15；MAX 以修订型号合格证（amended type certificate）方式取证，而非全新设计取证。（https://www.whothatplane.com/v/boeing-737-max.html ；https://archive.org/download/gov.uscourts.ilnd.363476/gov.uscourts.ilnd.363476.486.0.pdf ）
- **竞争背景**：空中客车 A320neo 于 2010-12-01 推出；波音董事会于 2011-08-30 批准 737 MAX 项目，作为对 A320neo 的回应。MAX 换装更大的 CFM LEAP-1B 发动机，为保证地面间隙，发动机位置更高、更靠前，改变了飞机的俯仰特性。（https://www.theasteriskhq.com/investigations/buried/boeing-737-max-132-days/ ；https://en.wikipedia.org/wiki/Maneuvering_Characteristics_Augmentation_System ）
- **商业承诺**：波音向最大 737 客户西南航空（Southwest Airlines）承诺，若 FAA 要求 MAX 飞行员接受模拟机训练，波音按每架飞机折价／赔偿 **100 万美元**。该条款的签署年份一说 2011 年（随 2011-12 西南航空订购 150 架 MAX 的合同），一说合同文本作「每架至少 100 万美元折价」。按订单规模估算的总敞口一说约 **2–4 亿美元**（报道级估算，未核实，见未核实清单第 2 项）。众议院报告与多家报道均将该条款记为压低培训等级的财务激励；波音前工程师 Rick Ludtke 对《华尔街日报》称「我们从未见过这样的承诺」。（https://www.newsangle.co/episode/885e29c0-7c59-426a-80c5-79a812378a71/transcript ；https://www.solutioninn.com/study-help/questions/boeing-case-study-boeing-737-max-dethroned-by-competitive-rivalry1-13919683 ；https://fyd-product.vercel.app/blog/the-sensor-that-voted-alone ）
- **取证与首飞**：FAA 于 **2017-03-08** 授予 737 MAX 8 型号合格证（修订型号合格证）；欧洲航空安全局（EASA）于 2017-03-27 批准；2017 年春投入商业运营，首家运营商为马印航空（Malindo Air）。（https://www.whothatplane.com/v/boeing-737-max.html ）
- **交付规模（停飞前）**：至 2019 年 3 月停飞时，全球已交付约 **387 架** MAX（该数字为事后统计的常用口径，本轮未以波音交付报表逐项核对，见未核实清单第 3 项）；停飞时全球在役 MAX 约 387 架，另有约 400 架已生产待交付（2019 年 12 月口径，见第八节）。

## 二、MCAS 系统：设计、权限扩大与安全分析

- **MCAS 全称与用途**：Maneuvering Characteristics Augmentation System（机动特性增强系统），为 737 MAX 引入的飞控软件功能，目的为在特定高迎角、襟翼收上、手动飞行条件下自动指令水平安定面低头配平，以抵消大发动机前移带来的抬头趋势，使 MAX 的操纵感受与上一代 737 NG 接近，从而维持同一型别等级、无需模拟机差异训练。（https://en.wikipedia.org/wiki/Maneuvering_Characteristics_Augmentation_System ；https://www.justice.gov/opa/pr/boeing-charged-737-max-fraud-conspiracy-and-agrees-pay-over-25-billion ）
- **单传感器输入**：MCAS 每次激活只取两只迎角（AoA）传感器中的一只（按飞行航段轮换左右），不比较两只传感器的读数；一只传感器故障即可触发 MCAS 错误激活。这是 KNKT、EAIB、众议院报告与 NTSB 一致认定的核心设计缺陷。（https://knkt.go.id/Repo/Files/Laporan/Penerbangan/2018/KNKT.18.10.33.04-Final-Report.pdf ；https://en.wikipedia.org/wiki/Ethiopian_Airlines_Flight_302 ）
- **权限扩大**：MCAS 最初设计的安定面权限约 **0.6°**、仅在高速条件下激活；2016 年飞行测试期间，波音工程师发现 0.6° 在低迎角的特定机动（飞行员诱导的 wind-up turn）中不足，遂将权限扩大至 **2.5°**、扩展至低马赫数。众议院报告称，权限扩大后未作相应的系统安全案例更新；提交 FAA 的系统安全分析（System Safety Analysis）仍描述 0.6°、高速限定的系统。（https://www.theasteriskhq.com/investigations/buried/boeing-737-max-132-days/ ；https://airinsight.com/house-committee-max-report-a-troubling-pattern-of-problems/ ）
- **重复激活**：原始 MCAS 设计在同一错误输入下可反复激活——每次飞行员以驾驶盘配平抵消后，系统在 5 秒后可再次指令低头配平，无次数上限。KNKT 报告记录狮航 610 在最后约 6.5 分钟内 MCAS 激活 25 次（另有 1 次 8 秒自动低头配平未归因于 MCAS，见第三节）。（https://epicuae.org/papers/cockpit-authority.pdf ；https://en.wikipedia.org/wiki/Maneuvering_Characteristics_Augmentation_System ）
- **危险等级低报**：波音最初将 MCAS 非指令激活的失效定为「hazardous」等级，后降为「major」等级；降级的依据之一是假设飞行员能在 4 秒内识别并处置（见第三节）。「major」等级意味着该失效不需要冗余设计与更高审查。众议院报告称，波音未将 MCAS 列为安全攸关系统，从而规避了更严格的 FAA 审查。（https://airinsight.com/house-committee-max-report-a-troubling-pattern-of-problems/ ；https://ngstage.aviationweek.com/air-transport/aircraft-propulsion/boeing-aware-pilot-response-issues-during-max-certification ）
- **未写入手册与培训材料**：MCAS 未写入飞行机组操作手册（FCOM）与飞行机组训练手册，飞行员不知其存在；2016 年 FAA 同意波音从飞行手册中删除 MCAS 的提述（众议院报告与 DOJ DPA 均有记载；DPA 承认事实：FAA AEG 于 2017 年 7 月发布的最终版 FSB 报告删除了全部 MCAS 信息）。（https://www.justice.gov/opa/pr/boeing-charged-737-max-fraud-conspiracy-and-agrees-pay-over-25-billion ；https://en.wikipedia.org/wiki/2019_Boeing_737_MAX_groundings ）
- **AoA DISAGREE 提示失效**：737 MAX 设计有 AoA DISAGREE 提示（两只传感器读数不一致时向机组提示）。2017 年 11 月，波音在交付数月后发现该提示因软件依赖关系而未按设计工作：它被关联到需另行购买的选装 AoA 指示器（angle-of-attack indicator），只有购买了该选装显示的飞机上提示才起作用。约 **20%** 的 MAX 客户购买了该选装件（报道口径）；狮航与埃航均未购买，两起失事飞机上该提示均不工作。波音内部安全评审委员会认定该缺陷对安全不关键，计划 2020 年修复；波音直至狮航坠毁后（2018 年 11 月）才向 FAA 披露该缺陷。波音 2019-05-05 声明称该提示「本应为标准独立功能」，但「未按预期激活」，并称「AoA 指示器与 AoA DISAGREE 提示均非安全操作所必需」。（https://en.wikipedia.org/wiki/Maneuvering_Characteristics_Augmentation_System ；https://www.propertycasualty360.com/2019/04/30/boeing-says-it-didnt-intentionally-deactivate-737-max-alert ；https://boeing.mediaroom.com/news-releases-statements?_gl=1%2A1txq74o%2A_ga%2AMjA5MzQ4NzMxNS4xNjkzMzUwNzU2%2A_ga_3N2PEGZ4HD%2AMTY5ODQyMjQ3My4xNjMuMS4xNjk4NDQxMDY2LjAuMC4w&item=130426&asPDF=1 ）
- **内部对单传感器风险的关切**：众议院报告记录，2015 年一名以 FAA 名义行事的波音雇员（Boeing Authorized Representative）曾对 MCAS 单传感器脆弱性提出关切，但「无需模拟机训练」的指令未变；该关切未导致设计更改。（https://www.instagram.com/reel/DfMM0Ubje48/ ；众议院报告经 https://www.globalair.com/articles/house-report-faults-boeing-and-faa-failures-for-deadly-737-max-crashes/1695 转述——该条为二手转述，见未核实清单第 4 项）

## 三、飞行员反应时间假设：4 秒 vs 逾 10 秒

- **联邦指引假设**：联邦适航指引假设飞行员对非指令安定面配平的反应时间为 **4 秒**。波音据此将 MCAS 相关失效定为「major」等级。（https://airinsight.com/house-committee-max-report-a-troubling-pattern-of-problems/ ；https://epicuae.org/papers/cockpit-authority.pdf ）
- **2012 年模拟机测试**：2012-11-01，两名波音雇员之间的邮件显示，一名波音试飞员在模拟机上对非指令 MCAS 激活的诊断与反应耗时**逾 10 秒**，该试飞员称该情形为「catastrophic」。众议院报告称，该信息至少见于 6 份内部文件，但未告知 FAA 与客户；委员会未找到证据表明知悉此事的 4 名波音授权代表（Authorized Representatives, ARs）中任何一人向 FAA 通报了该信息。众议院报告原文措辞：「it is inconceivable and inexcusable that Boeing withheld this information」。（https://airinsight.com/house-committee-max-report-a-troubling-pattern-of-problems/ ；https://ngstage.aviationweek.com/air-transport/aircraft-propulsion/boeing-aware-pilot-response-issues-during-max-certification ）
- **NTSB 的独立结论**：NTSB 于 2019-09-19 发布安全建议报告，结论为：波音在 MCAS 非指令功能的功能危险评估中使用的假设，未充分考虑多重驾驶舱告警与指示对飞行员反应的影响；波音的系统安全评估与模拟机测试均未评估多重告警叠加对飞行员识别优先程序的影响。NTSB 共提出 **7 项**安全建议（A-19-10 至 A-19-16，一说编号 A-19-10 起，见未核实清单第 5 项），要求 FAA 责成波音重新评估假设、并将该要求推广至所有美国型号合格证运输类飞机。NTSB 主席 Robert Sumwalt 称，两起事故的机组「没有按波音与 FAA 假设的方式反应」。（https://skybrary.aero/articles/ntsb-safety-recommendations-report-arising-boeing-737-max-8-fatal-accidents-2018-and-2019 ；https://www.nprillinois.org/generationlisten/2019-09-26/boeing-assumed-737-max-pilots-could-quickly-respond-to-cockpit-warnings-ntsb-says ）
- **多重告警的事实**：两起事故中，单一 AoA 传感器故障同时触发了失速警告（抖杆器）、指示空速不一致、高度不一致、感觉压差灯等多个告警；NTSB 称这造成机组「任务饱和」（task saturation）。（同上）

## 四、狮航 610：2018-10-29，189 人遇难

- **航班与飞机**：狮航（PT Lion Mentari Airlines）JT610，波音 737-8（MAX），注册号 **PK-LQP**，机身编号 c/n 43000（一说 43000，见未核实清单第 6 项），2018-10-29 当地时间约 06:32（UTC 2018-10-28 23:32）自雅加达苏加诺-哈达机场起飞，目的地邦加槟港，机上 **189 人**（181 名乘客＋8 名机组，含 2 名飞行员与 6 名客舱机组）。飞机起飞后约 11–13 分钟坠入爪哇海 Tanjung Karawang 附近，机上人员全部遇难，飞机损毁。（https://knkt.go.id/Repo/Files/Laporan/Penerbangan/2018/KNKT.18.10.33.04-Final-Report.pdf ；https://en.wikipedia.org/wiki/Lion_Air_Flight_610 ；https://www.key.aero/article/max-grounded-confounded ）
- **飞行时长口径分歧**：KNKT 报告记录起飞 23:20:40 UTC、记录结束 23:31:54 UTC（约 11 分钟）；另有报道作「12 分钟飞行」「13 分钟后坠毁」。三数并列，口径为起飞时刻起算点不同所致，未核实统一口径。
- **AoA 传感器故障链**：2018-10-26，飞机在天津—万鸦老航段首次出现速度与高度旗标；2018-10-28 在登巴萨更换左侧 AoA 传感器，换上的二手传感器由美国 Xtra Aerospace 供应，存在约 **+21°** 的偏差（误校准），在登巴萨的安装测试中未被发现。2018-10-28 晚登巴萨—雅加达航班（LNI043／JT043）上，该传感器已导致 IAS DISAGREE、ALT DISAGREE、FEEL DIFF PRESS 灯、MCAS 激活与左侧抖杆器持续工作；该航班机组通过将安定面配平切断（stabilizer trim cutout）停止了 MCAS 的重复激活，飞机安全降落。次日 JT610 机组未识别出安定面失控，未执行切断程序。（https://knkt.go.id/Repo/Files/Laporan/Penerbangan/2018/KNKT.18.10.33.04-Final-Report.pdf ；https://en.wikipedia.org/wiki/Lion_Air_Flight_610 ）
- **MCAS 激活次数**：KNKT 报告的飞行记录器叙述显示，JT610 在 23:25:27 至 23:31:53 UTC 之间 MCAS 自动低头配平 **25 次**（每次约 1–8 秒）；另有一次 23:31:00 的 8 秒自动低头配平未归因于 MCAS；另有报道作「26 次」（将未归因的一次计入）。机长曾 20 次以驾驶盘配平抬头对抗（报道口径，引 https://www.laranews.net/final-report-on-lion-air-flight-610-highlights-concerns-with-boeing-faa-and-crew-communication/ ）。（https://epicuae.org/papers/cockpit-authority.pdf ；https://www.key.aero/article/max-grounded-confounded ）
- **维修记录问题**：KNKT 报告记录，JT610 的维修日志缺失 **31 页**，包括更换 AoA 传感器后测试的记录；Xtra Aerospace 的维修程序缺乏书面程序（KNKT 称这「表明 FAA 监管不足」）。（https://www.data-safety.tech/accident_details/127H-H0007-boeing-737-max-8-crashes ；https://www.laranews.net/final-report-on-lion-air-flight-610-highlights-concerns-with-boeing-faa-and-crew-communication/ ）
- **KNKT 最终报告**：2019-10-24／25 发布（日期分歧，见卷首更正 8），报告号 KNKT.18.10.35.04（一说 33.04）。报告列出 **9 项**促成因素，包括：AoA 传感器因不当维修安装而故障；MCAS 设计依赖单一传感器且基于对机组纠正反应的不正确假设；多重驾驶舱效应的全部范围未被充分评估；机组反应；航空公司与监管监督失效。报告称「设计与认证不足」（design and certification of this feature was inadequate），并称 FCOM 与培训中缺乏 MCAS 信息使机组更难诊断问题。报告共 **89 项**结论（报道口径）。（https://knkt.go.id/Repo/Files/Laporan/Penerbangan/2018/KNKT.18.10.33.04-Final-Report.pdf ；https://airinsight.com/what-to-learn-from-the-lion-air-ln610-max-disaster/ ；https://www.ministryofdoubt.com/cases/boeing-737-max ）
- **机组**：机长 31 岁，印度籍；副驾驶 41 岁，印尼籍（报道口径）。（https://airinsight.com/what-to-learn-from-the-lion-air-ln610-max-disaster/ ）

## 五、狮航坠毁后至埃航坠毁前：2018-11 至 2019-03

- **波音操作公报与 FAA 紧急适航指令**：2018-11-06，波音发布操作手册公报（Operations Manual Bulletin），指示飞行员在 AoA 数据错误时采取纠正措施；2018-11-07，FAA 发布紧急适航指令 **EAD 2018-23-51**，要求修订操作限制与程序，内容为安定面失控检查单，未点名 MCAS（众议院报告与多家报道的表述；EAD 原文未在本轮全文核对，见未核实清单第 7 项）。机队继续飞行。（https://en.wikipedia.org/wiki/Lion_Air_Flight_610 ；https://en.wikipedia.org/wiki/2019_Boeing_737_MAX_groundings ）
- **FAA 的 TARAM 风险评估**：2018-12-03，FAA 西雅图认证办公室完成一份以「运输类飞机风险评估方法」（Transport Airplane Risk Assessment Methodology, TARAM）作出的定量风险评估。众议院交通委员会于 2019-12-11 公开该文件。评估结论（众议院表述）：若不纠正，MCAS 设计缺陷在机队寿命内可导致多达 **15 起**未来致命坠机；完整数字口径为 **15.4 起**、**45 年**、机队 **4,800 架**、死亡 **2,921 人**（众议院转述作「约 2,900 人」）。关于该分析是否计入已发布的紧急适航指令，FAA 与委员会说法相反（见卷首更正 1）：FAA 官员称分析假设「未采取任何行动」；委员会工作人员称向委员会作简报的 FAA 技术专家表示分析已计入 FAA 初步行动、仍预测继续坠机。FAA 局长 Stephen Dickson 在 2019-12-11 听证会上称他此前不知该分析的存在；众议院主席 Peter DeFazio 称他不了解有任何其他已取证运输类飞机有过此类分析。（https://en.wikipedia.org/wiki/2019_Boeing_737_MAX_groundings ；https://www.ajot.com/news/faaas-oversight-of-boeing-737-max-jet-slammed-by-lawmakers ；https://7d53629b-cbbf-40a1-9516-a3f91b08fe10.p.creative-connect-beta.gannettdigital.com/story/news/nation/2019/12/11/faa-boeing-737-max-fly-again/4394926002/ ）
- **波音的回应**：2018-12-17，波音向 FAA 作简报，继续主张机组正确操作即可挽救飞机、将责任引向机组（众议院报告经维基转述）。（https://en.wikipedia.org/wiki/2019_Boeing_737_MAX_groundings ）
- **MCAS 修复的拖延**：波音在狮航坠毁后开始研制 MCAS 软件修复，但修复未在埃航坠毁前完成并取证；修复的原定时间表在本轮未核实到官方文件，见未核实清单第 8 项。
- **Forkner 在此期间的行为（DPA 承认事实）**：狮航坠毁后，FAA AEG 首次得知 MCAS 在该航班上激活并可能起了作用，也首次得知 MCAS 的变更信息；两名技术飞行员在此后继续向波音内部与 FAA 误导其先前对 MCAS 变更的知情情况。（https://www.justice.gov/opa/pr/boeing-charged-737-max-fraud-conspiracy-and-agrees-pay-over-25-billion ）

## 六、埃航 302：2019-03-10，157 人遇难

- **航班与飞机**：埃塞俄比亚航空 ET302，波音 737-8（MAX），注册号 **ET-AVJ**，2019-03-10 当地时间 08:38:44（UTC 05:38:44）自亚的斯亚贝巴博莱机场 07R 跑道起飞，目的地内罗毕，机上 **157 人**（149 名乘客＋8 名机组）。飞机起飞后约 6 分钟坠毁于 Bishoftu 附近 Ejere 镇，机上人员全部遇难。遇难者来自 **35 个**国家／地区（报道口径，未核实分国籍明细，见未核实清单第 9 项）。（https://en.wikipedia.org/wiki/Ethiopian_Airlines_Flight_302 ；https://theaviator.co.ug/ethiopian-airlines-crash-et302-final-report-missing-details/ ）
- **飞行过程**：起飞后数秒，左右 AoA 传感器读数即开始不一致；左侧抖杆器立即激活并持续至记录结束。初步报告（2019-04-04）与中期报告（2020-03-09）记录：左右 AoA 偏差达 **59°**，左侧 AoA 最高达 **74.5°**、右侧最高 **15.3°**；AoA DISAGREE 信息未出现。襟翼收上、自动驾驶断开后，MCAS 共激活 **4 次**（每次低头配平约 9 秒，第一次 9 秒），飞机在第 4 次 MCAS 结束后 18 秒撞地；撞地时计算空速达 **500 节**（575 英里／小时）、俯仰角逾 **40°** 低头、下降率逾 **33,000 英尺／分钟**。两部记录器于 05:43:44 左右停止记录。（https://en.wikipedia.org/wiki/Ethiopian_Airlines_Flight_302 ；https://insights.globalspec.com/article/13689/faulty-sensors-blamed-in-ethiopian-boeing-737-max-crash ；https://theaviator.co.ug/ethiopian-airlines-crash-et302-final-report-missing-details/ ）
- **机组处置**：机组执行了狮航坠毁后发布的安定面失控程序（包括安定面配平切断），但未能恢复控制；EAIB 最终报告称机组面临「前所未有的事件变化」，工作负荷显著增加。NTSB 与法国 BEA 在评论中认为 EAIB 报告对机组人为因素着墨不足、图景不完整（见下）。（https://aviationweek.com/air-transport/safety-ops-regulation/ethiopian-led-737-max-probe-ignores-human-factors-issues ；https://airinsight.com/ntsb-disagrees-with-final-report-on-ethiopian-et302/ ）
- **EAIB 最终报告**：2022-12-23 发布（330 页，一说约 330 页）。最可能原因：「因错误 AoA 输入导致的重复、非指令的飞机低头 MCAS 输入，及其不可恢复的激活系统，使飞机以约 -33,000 英尺／分钟的速率俯冲撞地」。报告列出 10 项促成因素，均指向 MCAS 设计缺陷与波音关于飞行员反应的错误结论。报告另称：MCAS 与飞行员培训不足并非事故的触发因素，触发因素是传感器因生产质量缺陷而失效；「若间歇性缺陷未导致事故航班上的 AoA 传感器失效，MCAS 不会激活，事故不会发生；MCAS 将作为隐藏威胁继续存在，直至其真实性质被其他有效或错误原因暴露。」报告称左侧 AoA 传感器故障最可能源于迎角叶片加热的电气／电子问题。（https://en.wikipedia.org/wiki/Ethiopian_Airlines_Flight_302 ；https://theaviator.co.ug/ethiopian-airlines-crash-et302-final-report-missing-details/ ；https://airinsight.com/ntsb-disagrees-with-final-report-on-ethiopian-et302/ ）
- **NTSB 与 BEA 的异议**：NTSB 于 2022-12-27 单独发布评论，称埃塞俄比亚当局未将其评论纳入或附于最终报告；NTSB 总体同意 EAIB 关于 MCAS 及其作用的分析，但认为报告未充分解释为何 ET302 机组在狮航坠毁后已获大量 MCAS 相关信息的情况下仍未能更好处置。BEA 亦提交评论，不同意报告关于机组表现的若干方面。EAIB 最终报告正文未收录两机构的评论，仅以网络链接方式附上。（https://en.wikipedia.org/wiki/Ethiopian_Airlines_Flight_302 ；https://aviationweek.com/air-transport/safety-ops-regulation/ethiopian-led-737-max-probe-ignores-human-factors-issues ；https://airinsight.com/ntsb-disagrees-with-final-report-on-ethiopian-et302/ ）
- **合计死亡**：两起空难合计 **346 人**（189＋157），其中包括 8 名美国人（众议院报告口径）。（https://www.globalair.com/articles/house-report-faults-boeing-and-faa-failures-for-deadly-737-max-crashes/1695 ）

## 七、停飞与复飞：2019-03 至 2020-11（美国口径）

- **停飞顺序**：2019-03-10 埃航坠毁当日，埃塞俄比亚航空先行停飞本公司 MAX；2019-03-11，中国民航局（CAAC）率先发布停飞令；其后 24–72 小时内多国民航当局跟进；美国 FAA 于 **2019-03-13** 最后发布停飞令（FAA 停飞令当日由总统宣布）。全球停飞自此开始。（https://en.wikipedia.org/wiki/2019_Boeing_737_MAX_groundings ；https://aerocorner.com/blog/boeing-737-max/ ）
- **停飞时长（分歧）**：美国 FAA 停飞期 2019-03-13 至 2020-11-18，共 **619 天**，约 20 个月，为美国历史上最长的机型停飞；中国民航局的停飞令直至 **2023-01-13** 才解除（维基口径；另有口径称中国于 2022 年底批准复飞，见未核实清单第 10 项）。「停飞约 20 个月」仅为美国口径。（https://www.midhafin.com/boeing-737-max-crisis-operational-risk-case-study ；https://en.wikipedia.org/wiki/2019_Boeing_737_MAX_groundings ；https://www.whothatplane.com/v/boeing-737-max.html ）
- **MCAS 重新设计（FAA 2020-11-18 适航指令）**：MCAS 改为同时读取两只 AoA 传感器；若两只传感器读数相差逾 **5.5°** 达规定时间，MCAS 不激活；每次高迎角事件 MCAS 至多激活一次，且不再因飞行员配平输入而重置；单次 MCAS 指令的权限受到限制，机组仅以驾驶盘输入即可超控。AoA DISAGREE 提示改为所有 MAX 飞机的标准配置。所有 MAX 飞行员在复飞前须完成 Level D 模拟机差异训练（此前仅要求计算机培训）。（https://aerocorner.com/blog/boeing-737-max/ ；https://jettly.com/post/boeing-737-max8 ；https://en.wikipedia.org/wiki/Maneuvering_Characteristics_Augmentation_System ）
- **复飞**：FAA 于 **2020-11-18** 撤销停飞令；FAA 局长 Stephen Dickson 于 2020-09-30 亲自驾驶 MAX 进行约 2 小时评估飞行。巴西 Gol 航空于 2020-12-09 率先恢复商业航班，美国航空于 2020-12-29 恢复；加拿大与 EASA 于 2021 年 1 月下旬批准复飞；中国于 2021 年 12 月批准复飞（口径见上）。（https://jettly.com/post/boeing-737-max8 ；https://www.whothatplane.com/v/boeing-737-max.html ；https://medium.com/@ish1442006/boeing-737-max-mcas-design-failure-and-fatal-crashes-2018-2020-af86eab7ff42 ）
- **FAA 的复飞审查结论**：FAA 2020 年 11 月的审查摘要确认 MCAS 重新设计、飞行员培训与相关改装；FAA、加拿大交通部与 EASA 在 2020 年评估了关闭 MCAS 后的飞行测试结果，并提出 MAX 可能本不需要 MCAS 即可符合取证标准（维基转述 FAA 评估，见未核实清单第 11 项）。
- **2024 年 1 月 MAX 9 短暂停飞**：阿拉斯加 1282 事件后，FAA 于 2024-01-06 发布紧急适航指令，停飞装有舱门塞的 737 MAX 9（见第十一节）。

## 八、认证体系：ODA 与 FAA 监管

- **ODA（Organization Designation Authorization，组织指定授权）**：FAA 将部分取证工作委托给制造商雇用的工程师（授权代表 ARs／ODA 单位成员）执行。众议院报告称，波音员工获准代表 FAA 利益行事，FAA 对 MAX 取证的监督「严重不足」（grossly insufficient）；FAA 未将 MCAS 作为完整集成系统进行充分独立评估。（https://aerocorner.com/blog/boeing-737-max/ ；https://airinsight.com/house-committee-max-report-a-troubling-pattern-of-problems/ ）
- **众议院报告的五大主题**：2020-09-16 发布的众议院交通与基础设施委员会多数党工作人员最终报告（238 页；一说 245–250 页，页数分歧源于是否计入附件）基于 18 个月调查、约 600,000 页文件、5 场调查听证会与对波音及 FAA 高官的访谈，提出五大主题：(1) 错误的设计与性能假设；(2) 缺乏透明度（隐瞒文化）；(3) FAA 监督严重不足；(4) 波音内部对 MCAS 安全的关切未获处理或被驳回；(5) 商业激励压倒安全考量。报告结论：「波音在 MAX 的设计与研制上失败，FAA 在监督波音与取证上失败」；「MAX 坠机不是单一故障、技术失误或管理不善事件的结果」，而是「一系列错误技术假设、波音管理层缺乏透明度与 FAA 严重不足的监督的可怕累积」。（https://www.globalair.com/articles/house-report-faults-boeing-and-faa-failures-for-deadly-737-max-crashes/1695 ；https://airinsight.com/house-committee-max-report-a-troubling-pattern-of-problems/ ；https://985theriver.com/2020/09/16/u-s-house-report-blasts-failures-of-boeing-faa-in-737-max-certification/ ）
- **JATR（Joint Authorities Technical Review，联合当局技术评审）**：2019 年，FAA 牵头多国民航当局组成 JATR，评审 MAX 取证；JATR 发现 FAA 与 ODA 单位成员之间缺乏沟通与互动，妨碍了 FAA 对制造商的监督与对 MAX 安全问题的知晓（参议院法案说明转述 JATR 结论）。（https://www.cantwell.senate.gov/news/press-releases/cantwells-comprehensive-bipartisan-bicameral-aircraft-safety-and-certification-reforms-signed-into-law ）
- **FAA 内部对波音的处罚（2015 年先例）**：DOJ 在 DPA 中将波音 2015 年与 FAA 的民事和解协议列为「前科」考量因素——该和解涉及波音商用飞机业务的安全与质量问题。（https://www.justice.gov/opa/pr/boeing-charged-737-max-fraud-conspiracy-and-agrees-pay-over-25-billion ）
- **《航空器认证、安全与问责法》（Aircraft Certification, Safety, and Accountability Act）**：2020-12-27／28 签署成为法律（作为综合拨款法案的一部分）。主要条款：FAA 恢复对 ODA 单位成员的批准与免职权（2021–2023 财年每年拨款 $3,000,000 用于相关人员配置）；FAA 向制造商的授权代表派驻安全顾问，实现直接监督与沟通；要求对新设计与衍生型号进行集成系统安全分析；要求制造商披露飞机技术变更；加强举报人保护；要求 FAA 在取证中重新评估人为因素假设（特别是多重驾驶舱告警情形）。（https://www.cantwell.senate.gov/news/press-releases/cantwells-comprehensive-bipartisan-bicameral-aircraft-safety-and-certification-reforms-signed-into-law ；https://www.commerce.senate.gov/press/rep/release/committee-advances-bipartisan-aircraft-safety-and-certification-bill-2020-11/ ）
## 九、内部信息、DPA 与 Forkner 案

### 9.1 Forkner 的信息与言论（DPA 承认事实＋公开信息）

- **2016-11-03 邮件**：Forkner（时任 737 MAX 首席技术飞行员）致 FAA 工作人员，称其一直在对外国监管者「jedi-mind tricking」（绝地控心术式哄骗）以使其接受 FAA 已接受的培训要求。（https://www.theasteriskhq.com/investigations/buried/boeing-737-max-132-days/ ；https://thenational-the-national-staging.web.arc-cdn.net/business/boeing-employees-discussed-deep-unease-with-737-max-1.962439 ）
- **2016-11-16 即时信息**：Forkner 致波音同事，称 MCAS 在模拟机上「running rampant」（横行失控）、「egregious」（极其严重），并写道：「So I basically lied to the regulators (unknowingly).」（「所以我基本上（在不知情下）对监管者撒了谎。」）DPA 将该欺骗记为承认事实；Forkner 在审判中的辩护是工程师未告知他 MCAS 权限扩大。（https://www.theasteriskhq.com/investigations/buried/boeing-737-max-132-days/ ；https://www.jdsupra.com/post/contentViewerEmbed.aspx?fid=86852ca5-fd3d-44c4-ad7a-2477a448ef1b ）
- **2017-01 邮件**：Forkner 写道：「Delete MCAS, recall we decided we weren't going to cover it in the flight crew operating manual or the CBT, since it's way outside the normal operating envelope.」（「删掉 MCAS，记得我们决定不在飞行机组操作手册或计算机培训中提它，因为它远在正常操作包线之外。」）（https://www.newsangle.co/episode/885e29c0-7c59-426a-80c5-79a812378a71/transcript ）
- **2016–2017 年其他信息**：2017 年一封邮件中，Forkner 称「Looks like my jedi mind trick worked again!」「I just Jedi mind tricked this [sic] fools. I should be given $1,000 every time I take one of these calls.」（https://thenational-the-national-staging.web.arc-cdn.net/business/boeing-employees-discussed-deep-unease-with-737-max-1.962439 ）
- **2019-10-18 公开**：波音向国会提交 Forkner 的信息后，《纽约时报》于 2019-10-18 披露上述信息；波音股价当日下跌 6.8%、约 $25（法院文件转述，报道级）。（https://www.ch-aviation.com/news/165052-us-court-grants-investor-class-action-over-b737-max ）
- **2020-01-09 第二批信息**：波音公开 100 余页内部信息、邮件与备忘录（主要为技术飞行员与模拟机开发人员），其中包括 2016 年一名公司飞行员所写「This airplane is designed by clowns, who in turn are supervised by monkeys」（「这架飞机由小丑设计，又由猴子监督」）与「Would you put your family on a Max simulator trained aircraft? I wouldn't」（「你会让家人坐模拟机训练的 MAX 吗？我不会」）。波音就此道歉，称致力于对 FAA「完全透明」；FAA 称已审阅，称其中「没有任何安全风险是复飞审查中尚未识别的」。（https://thenational-the-national-staging.web.arc-cdn.net/business/boeing-employees-discussed-deep-unease-with-737-max-1.962439 ；https://gulftime.ae/boeing-suspends-co-workers-of-pilot-at-centre-of-max-scrutiny/ ）
- **狮航要求模拟机培训**：报道称狮航曾要求模拟机培训，Forkner 在内部信息中贬称该航司「stupid」（报道级，转述自《纽约时报》记者 David Gelles）。（https://www.newsangle.co/episode/885e29c0-7c59-426a-80c5-79a812378a71/transcript ）

### 9.2 DPA（2021-01-07）

- **罪名**：刑事起诉书（2021-01-07，北得州联邦地区法院，案号 4:21-cr-00005-O）指控波音一项罪名：共谋欺诈美国（18 U.S.C. § 371），即自 2016 年 11 月前后至 2018 年 12 月前后，波音通过欺骗 FAA AEG 妨碍其对 737 MAX 的 MCAS 评估，包括 FSB 报告与差异培训决定。（https://www.justice.gov/opa/pr/boeing-charged-737-max-fraud-conspiracy-and-agrees-pay-over-25-billion ）
- **承认事实**：波音承认，通过两名 737 MAX 技术飞行员欺骗 FAA AEG 关于 MCAS 的重要信息；因该欺骗，FAA AEG 发布的 FSB 报告缺乏 MCAS 信息，进而美国航司的飞机手册与飞行员培训材料缺乏 MCAS 信息。DPA 新闻稿称，两名飞行员中一名为时任首席技术飞行员，另一名后来成为首席技术飞行员；两人在 2016 年 11 月前后发现 MCAS 的重要变更，未与 FAA AEG 分享。DOJ 称，波音其他人员曾向负责适航标准的 FAA 人员披露 MCAS 扩大后的运行范围——DOJ 据此认定不需独立合规监察员的因素之一。（同上）
- **金额**：DPA 总额逾 **$2.5B**（精确口径 $2,513.6M）：刑事罚金 **$243.6M**＋航司客户补偿 **$1.77B**＋遇难者受益人基金 **$500M**。DOJ 称 $243.6M 罚金处于量刑指南区间的低端。DPA 期限 3 年，至 2024 年 1 月届满；期满合规则 DOJ 动议驳回指控。波音同意加强合规计划、每季度与 DOJ 欺诈处会面、每年提交合规报告，并报告任何欺诈证据。（同上）
- **DOJ 的考量因素**：DOJ 列举：罪行性质与严重性；波音未及时自愿披露；2015 年 FAA 民事和解的前科；合作延迟（调查前 6 个月波音的回应妨碍了调查，合作仅在其后开始）；事后补救（设立董事会常设航空安全委员会、设立产品与服务安全组织、工程师改向首席工程师汇报、技术飞行员团队改归飞行测试团队并加强监督与培训、高层人事变动）。（同上）
- **遇难者家属的异议（程序事实）**：部分遇难者家属主张 DOJ 在达成 DPA 前未按《犯罪被害人权利法》（CVRA）与其充分协商；2022 年，O'Connor 法官裁定 DOJ 确曾违反 CVRA（该裁定为程序性认定，未撤销 DPA）；家属其后多次寻求救济，见第十节。（该条为法院程序记录的转述，本轮未读到裁定原文，见未核实清单第 13 项）

### 9.3 Forkner 个人刑事案

- **起诉**：2021-10-14，北得州联邦大陪审团起诉前首席技术飞行员 Mark A. Forkner（时年 49 岁），指控其欺骗 FAA AEG 关于 MCAS，并以欺诈手段使波音美国航司客户获利数千万美元。罪名共 6 项：2 项航空部件欺诈＋4 项电信欺诈。起诉书称，Forkner 在 2016 年 11 月前后发现 MCAS 的重要变更，未告知 FAA AEG 与客户；因其欺骗，FAA AEG 发布的关键文件缺乏 MCAS 提述。起诉书本身仅为指控，推定无罪。（https://www.justice.gov/archives/opa/pr/former-boeing-737-max-chief-technical-pilot-indicted-fraud ）
- **审判与无罪**：2022-03-23，得州沃思堡联邦陪审团裁定 Forkner 全部罪名无罪；评议时长一说「不足 2 小时」，一说「90 分钟」。辩护要点：波音工程师未告知 Forkner MCAS 的变更，他所告知的即其所知。检方曾出示 Forkner「基本上撒了谎（不知情下）」的信息。Forkner 是唯一因 MAX 取证被刑事起诉的个人。（https://www.jdsupra.com/post/contentViewerEmbed.aspx?fid=86852ca5-fd3d-44c4-ad7a-2477a448ef1b ；https://airguide.info/former-boeing-737-max-test-pilot-acquitted-on-felony-charges/ ；https://www.jalopnik.com/former-boeing-pilot-acquitted-of-defrauding-regulators-1848698530/ ）
- **Forkner 的同事**：2020 年初，波音将 3 名与 Forkner 共事的员工停行政职（报道级，大陪审团调查期间）。（https://gulftime.ae/boeing-suspends-co-workers-of-pilot-at-centre-of-max-scrutiny/ ）
- **无其他个人被起诉**：截至 2026-11-14，未见任何波音高管因 MAX 事故被刑事起诉的记录；DOJ 的 DPA 亦未指控任何高管个人。（综合 DOJ 新闻稿与上述起诉记录；「无」为截至时点的检索结果，见未核实清单第 14 项）

### 9.4 SEC 和解（2022-09-22）

- **指控与和解**：SEC 指控波音与前 CEO Dennis A. Muilenburg 在两起坠机后作出重大误导性公开陈述；SEC 命令认定两人「过失违反」联邦证券法反欺诈条款。波音与 Muilenburg 在不承认亦不否认 SEC 认定的情况下同意停止令：波音罚金 **$200M**，Muilenburg 罚金 **$1M**；设立 Fair Fund 以补偿受害投资者。SEC 称，波音与 Muilenburg 在明知 MCAS 构成持续安全问题的情况下，仍向公众保证飞机安全。（https://www.sec.gov/newsroom/press-releases/2022-170 ；https://techxplore.com/news/2022-09-boeing-investors-max-safety-fined.html ）
- **投资者集体诉讼（后续）**：In re: Boeing Company Aircraft Securities Litigation, No. 19-cv-02394 (N.D. Ill.)，原告指控波音与 Muilenburg、前 CFO Gregory Smith 违反《交易法》第 10(b) 条。2026-03-18，Valderrama 法官部分认证集体诉讼，集体期间为 2018-11-07 至 2019-10-18（法院缩短了原告主张的期间）；2026-10-15，另一投资者诉讼（Value Recapture Partners）因原告从未购买波音股票而被驳回（报道级）。本表只记程序事实，不记赔偿金额（未核实，见未核实清单第 15 项）。（https://www.ch-aviation.com/news/165052-us-court-grants-investor-class-action-over-b737-max ；https://www.lawcommentary.com/articles/boeing-737-max-fraud-lawsuit-dismissed ）

## 十、后局：违反 DPA、认罪协议被驳回、NPA 与驳回（2024–2026）

- **DPA 期限与合规义务**：DPA 期限 3 年，至 2024 年 1 月届满。DPA 要求波音设计、实施并执行足以防止与发现违反联邦欺诈法的合规与道德计划（DPA 第 21、22、26(d) 段）。（https://claimandresponse.com/subjects/boeing/737-max-fraud-charge/ ；https://www.ithildin.app/dossiers/erin-nealy-cox/ ）
- **违反 DPA 的认定**：2024-05-14，DOJ 认定波音违反 DPA 义务，未能充分设计、实施并执行合规与道德计划。阿拉斯加 1282 舱门塞事件（2024-01-05，见第十一节）发生在 DPA 期限内，被多家报道列为触发合规审查的因素之一；DOJ 的违反认定本身针对合规计划，未将舱门塞事件定性为 DPA 下的欺诈行为。（https://www.ch-aviation.com/news/165476-us-court-blocks-families-challenge-of-boeing-max-deal ；https://eturbonews.com/trump-boeing-737-max-deal-upheld-victims-appeal-rejected/ ）
- **认罪协议（2024-07 至 2024-12）**：2024 年 7 月，波音原则上同意就共谋欺诈美国罪认罪；2024-12，北得州联邦地区法院法官 Reed O'Connor 驳回该认罪协议（驳回理由包括协议中关于独立监察员遴选与多元化考量的条款，报道口径；裁定原文未在本轮核对，见未核实清单第 16 项）。（https://noethicsinbigtech.com/facts/boeing-defense/ ；https://github.com/pq-cybarg/bubble-map/blob/HEAD/research/spec-boeing-737max.md ）
- **NPA（2025-05-23／29）**：2025 年 5 月，DOJ 与波音达成不起诉协议（Non-Prosecution Agreement, NPA）。协议签署日期一说 2025-05-23，一说 2025-05-29（DOJ 文件日期为 2025-05-29）。NPA 内容：刑事罚金总额 **$487.2M**（其中 $243.6M 为 2021 年 DPA 已付，新增 $243.6M）；遇难者受益人新增基金 **$444.5M**（按 346 名遇难者均分，每名约 **$1.285M**；2021 年 $500M 基金按均分约每名 **$1.45M**，两基金合计约每名 **$2.73M**——该合计为事后算术，不含保密的个人民事和解）；合规／安全／质量投入至少 **$455M**；设独立合规顾问（非法院任命的独立监察员），期限 2 年。新增合计约 **$1.143B**（一说「约 $1.1B」）。波音承认事实陈述且承认该事实构成违反 18 U.S.C. § 371；DOJ 同意动议无偏见驳回（dismiss without prejudice）该一项指控。（https://claimandresponse.com/subjects/boeing/737-max-fraud-charge/ ；https://www.undercover.games/play/case-studies/boeing-737-max ；https://serrarigroup.com/32-kenyan-victims-estates-due-41-1m-from-boeing-fund/ ；https://eturbonews.com/trump-boeing-737-max-deal-upheld-victims-appeal-rejected/ ）
- **驳回指控**：2025-11-06，O'Connor 法官批准 DOJ 依联邦刑事诉讼规则第 48(a) 条提出的驳回动议，驳回对波音的刑事指控。O'Connor 在驳回时称，家属「是对的」，该协议「未能确保必要的问责以保证飞行公众的安全」，但他缺乏否决驳回的权限。波音未被定罪、未认罪（NPA 下的承认事实保留在案）。（https://github.com/pq-cybarg/bubble-map/blob/HEAD/research/spec-boeing-737max.md ；https://claimandresponse.com/subjects/boeing/737-max-fraud-charge/ ；https://eturbonews.com/trump-boeing-737-max-deal-upheld-victims-appeal-rejected/ ）
- **家属的上诉（2025-11 至 2026-03-31）**：2025-11-13，遇难者家属向第五巡回法院提交执行令申请（mandamus petitions），寻求撤销 NPA 与驳回；2026-03-31，第五巡回法院三人合议庭（Southwick、Duncan、Engelhardt 法官）一致驳回申请，认定 DOJ 在 2025 年程序中已履行与家属协商的义务（举行会议并考虑其意见），且《犯罪被害人权利法》未赋予法院审查 DOJ 驳回决定的管辖权；2021 年 DPA 的异议因波音已违反 DPA 而无实际意义（moot）。2026-06-18，第五巡回法院发出最终执行令（mandate）。（https://www.ch-aviation.com/news/165476-us-court-blocks-families-challenge-of-boeing-max-deal ；https://claimandresponse.com/subjects/boeing/737-max-fraud-charge/ ；https://eturbonews.com/trump-boeing-737-max-deal-upheld-victims-appeal-rejected/ ）
- **刑事结果总述**：截至 2026-11-14，波音未因 737 MAX 事故被定罪；Forkner 无罪；无其他个人被刑事起诉。2021 年 DPA 的事实承认保留在案，未被后续程序撤销。（同上）

## 十一、后局导火索：阿拉斯加航空 1282 舱门塞事件（2024-01-05）与 NTSB 最终报告

- **事件**：2024-01-05，阿拉斯加航空 1282 航班（波音 737-9／MAX 9，注册号 **N704AL**，制造商序列号 67501，机身生产线号 8789）自波特兰起飞后爬升中，左侧中部应急出口舱门塞（mid-exit door plug）脱落，机舱失压。脱落高度一说约 **14,830 英尺**，一说约 **16,000 英尺**。机上 **177 人**（171 名乘客＋6 名机组），无死亡；受伤人数一说 8 人轻伤（NTSB 报告摘要口径），另有报道作 3 人。机组返航波特兰安全降落。舱门塞后由一名教师在树下发现。（https://en.wikipedia.org/wiki/Alaska_Airlines_Flight_1282 ；https://shannon.engineeringcommunity.net/p/alaska-1282-door-plug ；https://365alteram.com/blog/alaska-1282-manufacturing-records-physical-evidence ）
- **原因（NTSB 最终报告 AIR-25-04，2025-06-24 通过）**：4 颗固定螺栓在出厂前缺失。舱门塞由 Spirit AeroSystems 于 2023-03-24 在马来西亚制造，2023-05-10 运抵堪萨斯州威奇托 Spirit 工厂组装机身；机身运抵波音伦顿工厂后发现舱门塞附近 5 颗铆钉损坏，波音人员打开舱门塞以便 Spirit 工人返修铆钉；返修后舱门塞被装回，但 4 颗螺栓未装回。波音的制造程序要求任何拆下舱门塞的操作须有拆卸记录，以便装回团队知晓全部硬件须装回；本次操作未创建拆卸记录。2023-09-19 关闭舱门塞时无须记录的检查，事后照片显示 3 处可见螺栓位置硬件缺失（第 4 处被遮挡）；此后绝缘安装签核只检查有记录的工作质量，未检查无记录的舱门塞扰动；无质量保证检查。飞机交付后约飞行 **145 班**，舱门塞在先前航班中已逐步上移，直至脱落。NTSB 的可能原因：波音对零件拆卸过程的培训、指导与监督不足，FAA 的监督无效为促成因素。（https://en.wikipedia.org/wiki/Alaska_Airlines_Flight_1282 ；https://shannon.engineeringcommunity.net/p/alaska-1282-door-plug ；https://365alteram.com/blog/alaska-1282-manufacturing-records-physical-evidence ；https://howitunfolded.com/incidents/alaska-airlines-1282-door-plug/ ）
- **FAA 的后续处罚**：2024-01-06，FAA 发布紧急适航指令，停飞装有舱门塞的 737 MAX 9（短暂停飞，后解除）。2025-09-12，FAA 宣布拟对波音处以民事罚款合计 **$3,139,319**（约 $3.1M），涉及舱门塞事故相关等多项安全违规；2026 年 9 月报道称波音已于 2026 年 1 月全额支付该罚款（报道级，见 https://howitunfolded.com/incidents/alaska-airlines-1282-door-plug/ ；罚款最终处置未以 FAA 文件核对，见未核实清单第 17 项）。
- **与 DPA 的关系**：舱门塞事件发生在 DPA 期限内；DOJ 于 2024-05-14 认定波音违反 DPA 合规义务（见第十节）。NTSB 的调查为安全调查，不认定个人权利或责任；其结论不等同于刑事或民事责任认定。（https://365alteram.com/blog/alaska-1282-manufacturing-records-physical-evidence ）

## 十二、经济代价、公司人事与遇难者补偿

- **总成本口径（分歧）**：波音因 MAX 危机承担的直接成本广泛估计约 **$20B**（一说「逾 $20B」，含航司补偿、停飞、生产停顿、软件修复、复飞培训与家属和解）；《Flying Blind》一书的口径为直接成本 **$21B**，另有逾 600 份 MAX 订单取消、按标价约 **$33B**；分析师对间接成本的估计最高达 **$60B**。各口径的包含范围不同，不得相加或只取其一。（https://www.midhafin.com/boeing-737-max-crisis-operational-risk-case-study ；https://curiousexpeditions.org/how-much-did-boeing-lose-after-737-max/ ；https://www.goodreads.com/book/show/60156990-flying-blind ）
- **生产停顿**：波音于 2019-12-16 宣布自 2020 年 1 月起暂时停产 737 MAX，以优先交付库存飞机；停产时约 **400 架**已生产 MAX 在库待交付。（https://www.aviationtoday.com/2019/12/24/boeings-new-ceo-focus-737-max-return-service/ ；https://skiesmag.com/news/boeing-closes-off-2019-with-leadership-shakeup/?amp ）
- **CEO 更替**：Dennis Muilenburg 于 2019-10 被剥夺董事长头衔；2019-12-23，波音宣布 Muilenburg 即日起卸任 CEO，董事长 David L. Calhoun 于 2020-01-13 接任 CEO 兼总裁，CFO Greg Smith 在过渡期任临时 CEO。Muilenburg 离任待遇口径分歧：波音 2020 年 1 月申报文件称其放弃 $14.6M 股票奖励、无遣散费；众议院主席 DeFazio 于 2021 年 1 月称其「带着逾 $6,000 万离开」。两说并列，前者为申报文件口径，后者为议员言论口径。（https://techxplore.com/news/2019-12-boeing-ousts-muilenburg-chair-david.html?loadCommentsForm=1 ；https://www.mtpr.org/2019-12-23/boeing-ceo-dennis-muilenburg-is-out?_amp=true ；https://www.facebook.com/reel/2050061625653783/ ）
- **遇难者家属补偿（分层，不可混同）**：
  - **$100M 社区与家属基金（2019-07 宣布）**：波音宣布拨款 $100M 用于受 MAX 灾难影响的社区与家属，其中 $50M 为「波音 737 MAX 财务援助基金」（Boeing Financial Assistance Fund），由 Kenneth Feinberg 管理，向 346 名遇难者每家支付 **$144,500**（$50M／346 家），接受该款不丧失起诉权；另 $50M 用于社区项目（报道口径）。（https://techxplore.com/news/2019-09-boeing-1st-lion-air-cases.amp ；https://curiousexpeditions.org/how-much-did-boeing-pay-families/ ）
  - **首批个人民事和解（2019-09）**：波音与 11 户狮航遇难者家属达成首批和解，每名遇难者至少 **$1.2M**（知情人士口径，报道级）；当时波音在芝加哥联邦法院面临逾 100 起诉讼。个人民事和解条款大多保密，无公开总额。（https://techxplore.com/news/2019-09-boeing-1st-lion-air-cases.amp ）
  - **DPA 遇难者基金 $500M（2021）**：按 346 名遇难者均分，约每名 **$1.45M**（事后算术口径，见第十节）。
  - **NPA 新增基金 $444.5M（2025）**：按均分约每名 **$1.285M**（见第十节）；协议明确接受该基金不妨碍受益人另行提起合法索赔。
  - **家属补偿总额无公开定论数字**：个人民事和解保密，上述四层不得相加为「总额」；有报道估计家属获赔总额「可能逾 $10 亿」（含 DPA 基金与个人民事和解，报道级估算，未核实，见未核实清单第 18 项）。
- **航司客户补偿**：DPA 项下 $1.77B 为航司客户补偿（2021 年口径）；此外波音与各航司另有保密的停飞补偿协议，无公开总额。不得将 $1.77B 与保密协议金额相加。（https://www.justice.gov/opa/pr/boeing-charged-737-max-fraud-conspiracy-and-agrees-pay-over-25-billion ）
- **股价**：波音股价于 2019 年 3 月创历史高点约 **$440.62**（报道口径）；2019-10-18 Forkner 信息公开当日下跌 6.8%、约 $25（法院文件转述）。（https://www.facebook.com/reel/2050061625653783/ ；https://www.ch-aviation.com/news/165052-us-court-grants-investor-class-action-over-b737-max ）

## 十三、决策时间线

| 日期 | 事件 |
|---|---|
| 2010-12-01 | 空中客车推出 A320neo |
| 2011-08-30 | 波音董事会批准 737 MAX 项目 |
| 2011-12 | 西南航空订购 150 架 MAX；合同含每架 100 万美元模拟机训练条款（口径见第一节） |
| 2012-11-01 | 波音内部邮件：试飞员在模拟机上对非指令 MCAS 激活反应逾 10 秒，称「catastrophic」 |
| 2013 | 波音内部备忘录建议将 MCAS 描述为速度配平的附加功能、而非新功能（报道口径，见未核实清单第 19 项） |
| 2015 | 波音授权代表对 MCAS 单传感器脆弱性提出关切，未导致设计更改（转述口径，见第二节） |
| 2016 | MCAS 权限自约 0.6° 扩大至 2.5°、扩展至低马赫数；系统安全分析未更新 |
| 2016-11-03 | Forkner 致 FAA 工作人员邮件，称对外国监管者「jedi-mind tricking」 |
| 2016-11-16 | Forkner 即时信息：MCAS「running rampant」，「基本上（不知情下）对监管者撒了谎」 |
| 2017-01 | Forkner 邮件：「删掉 MCAS」，不在手册与计算机培训中提及 |
| 2017-03-08 | FAA 授予 737 MAX 8 型号合格证（修订型号合格证） |
| 2017-03-27 | EASA 批准 737 MAX 8 |
| 2017-07 | FAA AEG 发布最终版 FSB 报告，删除全部 MCAS 信息 |
| 2017-11 | 波音发现 AoA DISAGREE 提示因软件依赖而未按设计工作；内部认定不关键，计划 2020 年修复，未告知 FAA 与航司 |
| 2018-10-26 | PK-LQP 在天津—万鸦老航段首次出现速度／高度旗标 |
| 2018-10-28 | 登巴萨更换左侧 AoA 传感器（Xtra Aerospace 供应，+21° 偏差未被发现）；当晚 LNI043 航班出现 MCAS 激活，机组以配平切断处置并安全降落 |
| 2018-10-29 | 狮航 JT610 坠毁，189 人遇难 |
| 2018-11-06 | 波音发布操作手册公报 |
| 2018-11-07 | FAA 发布紧急适航指令 EAD 2018-23-51 |
| 2018-12-03 | FAA 完成 TARAM 风险评估（15.4 起／45 年／4,800 架／2,921 人） |
| 2018-12-17 | 波音向 FAA 简报，继续主张机组正确操作可挽救飞机 |
| 2019-03-10 | 埃航 ET302 坠毁，157 人遇难 |
| 2019-03-11 | 中国民航局率先停飞 MAX |
| 2019-03-13 | FAA 发布停飞令；美国停飞开始 |
| 2019-04-04 | 埃航 302 初步报告发布 |
| 2019-05-05 | 波音声明 AoA DISAGREE 提示事宜 |
| 2019-07 | 波音宣布 $100M 社区与家属基金 |
| 2019-09-19 | NTSB 发布 7 项安全建议 |
| 2019-09-25 | 首批狮航家属和解（11 户，每名至少 $1.2M，报道口径） |
| 2019-10-18 | Forkner 信息公开 |
| 2019-10-24／25 | KNKT 发布狮航 610 最终报告（日期分歧） |
| 2019-12-11 | 众议院委员会公开 TARAM 评估；FAA 局长 Dickson 听证 |
| 2019-12-16 | 波音宣布自 2020 年 1 月起暂时停产 MAX |
| 2019-12-23 | Muilenburg 卸任 CEO；Calhoun 定于 2020-01-13 接任 |
| 2020-01-09 | 波音公开第二批内部信息（「小丑／猴子」等） |
| 2020-03-09 | 埃航 302 中期报告发布 |
| 2020-09-16 | 众议院交通委员会发布最终报告 |
| 2020-09-30 | FAA 局长 Dickson 亲自驾驶 MAX 评估飞行 |
| 2020-11-18 | FAA 撤销停飞令（美国停飞 619 天结束） |
| 2020-12-09 | Gol 航空率先恢复 MAX 商业航班 |
| 2020-12-27／28 | 《航空器认证、安全与问责法》签署成为法律 |
| 2020-12-29 | 美国航空恢复 MAX 商业航班 |
| 2021-01-07 | DOJ 刑事起诉波音并达成 DPA（总额逾 $2.5B） |
| 2021-10-14 | DOJ 起诉 Forkner（6 项罪名） |
| 2022-03-23 | Forkner 被陪审团裁定全部罪名无罪 |
| 2022-09-22 | SEC 与波音、Muilenburg 和解（$200M＋$1M） |
| 2022-12-23 | EAIB 发布埃航 302 最终报告 |
| 2022-12-27 | NTSB 单独发布对 EAIB 最终报告的评论 |
| 2023-01-13 | 中国民航局解除 MAX 停飞令（口径见第七节） |
| 2024-01-05 | 阿拉斯加航空 1282 舱门塞脱落 |
| 2024-01-06 | FAA 发布紧急适航指令，停飞装有舱门塞的 MAX 9 |
| 2024-05-14 | DOJ 认定波音违反 DPA |
| 2024-07 | 波音原则上同意认罪 |
| 2024-12 | O'Connor 法官驳回认罪协议 |
| 2025-05-23／29 | DOJ 与波音达成 NPA（日期分歧） |
| 2025-06-24 | NTSB 通过阿拉斯加 1282 最终报告 AIR-25-04 |
| 2025-09-12 | FAA 拟对波音处以民事罚款 $3,139,319 |
| 2025-11-06 | O'Connor 法官驳回对波音的刑事指控 |
| 2025-11-13 | 遇难者家属向第五巡回法院提交执行令申请 |
| 2026-03-31 | 第五巡回法院一致驳回家属申请，维持驳回 |

## 未核实清单

1. **KNKT 报告编号与发布日期**：报告编号 KNKT.18.10.35.04（报告封面）与 KNKT.18.10.33.04（KNKT 官网 PDF 文件名）并存；发布日期 2019-10-24（AirInsight）与 2019-10-25（多家报道）并存。未读到 KNKT 官网的发布公告原文以定谳。
2. **西南航空条款的总敞口**：每架 100 万美元的条款本身已核实；按订单规模估算的总敞口约 $200–400M 为报道级估算，未见合同原文；条款签署年份 2011 年亦为报道口径，未见合同原文。
3. **停飞前已交付 MAX 数量**：约 387 架为事后统计常用口径，未以波音逐月交付报表核对；另有口径作约 390 架。未定谳。
4. **2015 年授权代表对单传感器风险的关切**：该情节见于二手转述（众议院报告经社交媒体／短视频转述），未在本轮读到众议院报告原文的相关段落；关切人的姓名与具体措辞未核实。
5. **NTSB 七项建议的编号**：建议总数 7 项已核实；编号 A-19-10 至 A-19-16 为按顺序推断，未以 NTSB 报告原文逐项核对。
6. **PK-LQP 机身编号**：c/n 43000 为 Key.Aero 口径，未以 KNKT 报告原文核对；另有来源作 43000／LN 7057 等不同字段，未定谳。
7. **EAD 2018-23-51 原文**：「未点名 MCAS」为众议院报告与多家报道的表述，本轮未读到 EAD 原文；EAD 的完整适用范围与修订内容未核实。
8. **MCAS 软件修复的原定时间表**：波音在狮航坠毁后研制修复、但未在埃航坠毁前完成并取证，这一事实已核实；修复原定交付日期（有报道作 2019 年 1 月、4 月等）口径不一，未以波音或 FAA 文件核对。
9. **埃航 302 遇难者国籍明细**：35 个国家／地区为报道常用口径，分国籍人数明细未在本轮核实；肯尼亚遇难者 32 人为 2025–2026 年 NPA 基金分配报道的口径，未以官方名单核对。
10. **中国复飞时间口径**：中国民航局停飞令解除日期 2023-01-13 为维基口径；另有口径称中国于 2021 年 12 月批准复飞、2023 年 1 月恢复商业航班。解除令、批准复飞与恢复商业航班为三个不同节点，未以民航局文件逐项核对。
11. **「MAX 可能本不需要 MCAS」**：FAA、加拿大交通部与 EASA 在 2020 年评估关闭 MCAS 后的飞行测试结果并提出该可能性的表述，见于维基 MCAS 条目转述，未读到三国评估文件原文；该表述的准确措辞与条件未核实。
12. **2024 年《FAA 再授权法》的 ODA 条款**：未读到法案文本逐条核对。
13. **DOJ 违反 CVRA 的 2022 年裁定原文**：O'Connor 法官裁定 DOJ 违反《犯罪被害人权利法》的程序性认定见于多家报道转述，未读到裁定原文；裁定的具体理由与救济未核实。
14. **「无其他个人被起诉」的检索边界**：截至 2026-11-14 的公开检索未见其他个人被刑事起诉；该「无」为检索结果，非 DOJ 的正式声明；州级或外国的个人追责（如有）未逐一排查。
15. **投资者集体诉讼的赔偿金额**：In re: Boeing Company Aircraft Securities Litigation 的集体认证已核实（2026-03-18）；该案的赔偿金额、和解状态未核实；Value Recapture 案的驳回为 2026-10-15 报道口径，未读到裁定原文。
16. **2024-12 认罪协议被驳回的裁定原文**：O'Connor 法官驳回认罪协议的事实已核实；驳回理由（监察员遴选与多元化条款）为报道口径，未读到裁定原文。
17. **FAA 2025-09-12 拟处罚款的最终处置**：拟处罚款 $3,139,319 已核实（FAA 宣布）；2026 年 9 月报道称波音已于 2026 年 1 月全额支付，为报道口径，未以 FAA 文件核对。
18. **家属补偿总额**：个人民事和解保密，无公开总额；「可能逾 $10 亿」为报道级估算，未核实其包含范围（是否含 DPA／NPA 基金、是否含 $50M 援助基金）。
19. **2013 年将 MCAS 描述为速度配平附加功能的备忘录**：该情节见于二手转述，未读到备忘录原文；作者与收件人未核实。
20. **狮航 610 机长 20 次抬头对抗**：「机长 20 次以驾驶盘配平抬头对抗」为报道口径（LaraNews 转述 KNKT 报告），未以 KNKT 报告的飞行记录器叙述逐次核对。
21. **停飞时在役 MAX 数量与库存飞机数量**：约 387 架在役、约 400 架库存为 2019 年 12 月口径的报道数字，未以波音交付与库存报表逐项核对。
22. **DPA 项下 $1.77B 航司补偿的支付进度**：DPA 称 $1.77B 为航司客户补偿（部分为已付补偿的抵扣口径），其实际支付进度与最终结算金额未在本轮核实；不得将 $1.77B 与波音另行达成的保密航司和解金额相加。

## 来源索引

- KNKT 最终报告：*Final Aircraft Accident Investigation Report, PT. Lion Mentari Airlines, Boeing 737-8 (MAX) PK-LQP, Tanjung Karawang, West Java, 29 October 2018*, KNKT, 2019-10. https://knkt.go.id/Repo/Files/Laporan/Penerbangan/2018/KNKT.18.10.33.04-Final-Report.pdf
- EAIB 最终报告：*Aircraft Accident Investigation Report, Ethiopian Airlines Flight 302, Boeing 737-8 (MAX) ET-AVJ*, Ethiopian Aircraft Accident Investigation Bureau, 2022-12-23（经维基 ET302 条目、Aviator Africa 与 Aviation Week 转述；报告 PDF 原文未在本轮直接打开）
- NTSB 安全建议报告：*Assumptions Used in the Safety Assessment Process and the Effects of Multiple Alerts and Indications on Pilot Performance*, NTSB, 2019-09-19（经 https://skybrary.aero/articles/ntsb-safety-recommendations-report-arising-boeing-737-max-8-fatal-accidents-2018-and-2019 ；https://www.nprillinois.org/generationlisten/2019-09-26/boeing-assumed-737-max-pilots-could-quickly-respond-to-cockpit-warnings-ntsb-says 转述）
- NTSB 阿拉斯加 1282 最终报告：*In-Flight Separation of Left Mid Exit Door Plug, Alaska Airlines Flight 1282, Boeing 737-9, N704AL, Portland, Oregon, January 5, 2024*, Aircraft Accident Report AIR-25-04, adopted 2025-06-24（经 https://en.wikipedia.org/wiki/Alaska_Airlines_Flight_1282 ；https://shannon.engineeringcommunity.net/p/alaska-1282-door-plug ；https://365alteram.com/blog/alaska-1282-manufacturing-records-physical-evidence ；https://howitunfolded.com/incidents/alaska-airlines-1282-door-plug/ 转述）
- 众议院交通与基础设施委员会最终报告：*The Design, Development & Certification of the Boeing 737 MAX*, Majority Staff Final Report, 2020-09-16（经 https://www.globalair.com/articles/house-report-faults-boeing-and-faa-failures-for-deadly-737-max-crashes/1695 ；https://airinsight.com/house-committee-max-report-a-troubling-pattern-of-problems/ ；https://985theriver.com/2020/09/16/u-s-house-report-blasts-failures-of-boeing-faa-in-737-max-certification/ 转述；报告 PDF 原文未在本轮直接打开）
- DOJ DPA 新闻稿（2021-01-07）：https://www.justice.gov/opa/pr/boeing-charged-737-max-fraud-conspiracy-and-agrees-pay-over-25-billion （本轮已全文阅读）
- DOJ Forkner 起诉新闻稿（2021-10-14）：https://www.justice.gov/archives/opa/pr/former-boeing-737-max-chief-technical-pilot-indicted-fraud
- DOJ NPA（2025-05-29）与驳回、上诉：https://claimandresponse.com/subjects/boeing/737-max-fraud-charge/ ；https://www.ch-aviation.com/news/165476-us-court-blocks-families-challenge-of-boeing-max-deal ；https://eturbonews.com/trump-boeing-737-max-deal-upheld-victims-appeal-rejected/ ；https://www.undercover.games/play/case-studies/boeing-737-max
- SEC 和解新闻稿（2022-09-22）：https://www.sec.gov/newsroom/press-releases/2022-170
- FAA TARAM 评估（2018-12-03，2019-12-11 公开）：经 https://www.ajot.com/news/faaas-oversight-of-boeing-737-max-jet-slammed-by-lawmakers ；https://en.wikipedia.org/wiki/2019_Boeing_737_MAX_groundings 转述
- 波音 AoA DISAGREE 声明（2019-05-05）：https://www.propertycasualty360.com/2019/04/30/boeing-says-it-didnt-intentionally-deactivate-737-max-alert ；波音新闻稿索引：https://boeing.mediaroom.com/news-releases-statements?_gl=1%2A1txq74o%2A_ga%2AMjA5MzQ4NzMxNS4xNjkzMzUwNzU2%2A_ga_3N2PEGZ4HD%2AMTY5ODQyMjQ3My4xNjMuMS4xNjk4NDQxMDY2LjAuMC4w&item=130426&asPDF=1
- MCAS 技术条目：https://en.wikipedia.org/wiki/Maneuvering_Characteristics_Augmentation_System
- 狮航 610 条目：https://en.wikipedia.org/wiki/Lion_Air_Flight_610 ；埃航 302 条目：https://en.wikipedia.org/wiki/Ethiopian_Airlines_Flight_302 ；停飞条目：https://en.wikipedia.org/wiki/2019_Boeing_737_MAX_groundings
- 《航空器认证、安全与问责法》：https://www.cantwell.senate.gov/news/press-releases/cantwells-comprehensive-bipartisan-bicameral-aircraft-safety-and-certification-reforms-signed-into-law ；https://www.commerce.senate.gov/press/rep/release/committee-advances-bipartisan-aircraft-safety-and-certification-bill-2020-11/
- 内部信息与 Forkner 无罪：https://www.jdsupra.com/post/contentViewerEmbed.aspx?fid=86852ca5-fd3d-44c4-ad7a-2477a448ef1b ；https://airguide.info/former-boeing-737-max-test-pilot-acquitted-on-felony-charges/ ；https://thenational-the-national-staging.web.arc-cdn.net/business/boeing-employees-discussed-deep-unease-with-737-max-1.962439 ；https://www.theasteriskhq.com/investigations/buried/boeing-737-max-132-days/
- 家属补偿与首批和解：https://techxplore.com/news/2019-09-boeing-1st-lion-air-cases.amp ；https://curiousexpeditions.org/how-much-did-boeing-pay-families/ ；https://serrarigroup.com/32-kenyan-victims-estates-due-41-1m-from-boeing-fund/
- 总成本与停飞时长：https://www.midhafin.com/boeing-737-max-crisis-operational-risk-case-study ；https://aerocorner.com/blog/boeing-737-max/ ；https://jettly.com/post/boeing-737-max8
- CEO 更替与停产：https://www.mtpr.org/2019-12-23/boeing-ceo-dennis-muilenburg-is-out?_amp=true ；https://techxplore.com/news/2019-12-boeing-ousts-muilenburg-chair-david.html?loadCommentsForm=1 ；https://www.aviationtoday.com/2019/12/24/boeings-new-ceo-focus-737-max-return-service/
- 投资者诉讼：https://www.ch-aviation.com/news/165052-us-court-grants-investor-class-action-over-b737-max ；https://www.lawcommentary.com/articles/boeing-737-max-fraud-lawsuit-dismissed
