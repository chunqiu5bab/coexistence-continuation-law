# 案例 034 事实基础：Abacus 2007-AC1 合成 CDO（SEC v. Goldman Sachs & Fabrice Tourre）

## 范围与来源说明

本表只处理一单交易——Goldman, Sachs & Co.（下称 GS&Co 或 Goldman）于 2007 年初结构并营销的合成 CDO「ABACUS 2007-AC1」（下称 AC1）——的事实链：交易结构与当事人、参考组合的选择过程、营销材料的表述与未披露事项、成交后组合的表现与损失分配、以及其后的 SEC 执法（对 Goldman 的和解、对 Fabrice Tourre 的审判）。链条之外的 2008 年危机全景不在范围内；Goldman 全行头寸与国会调查仅在第十二节以「时代标准」所需的最小篇幅记录。时间范围 2006 年末至 2014 年（Tourre 不上诉），个别沿革下延至当事人其后状态。

来源说明：优先一手与准一手文件——SEC 起诉书（*SEC v. Goldman, Sachs & Co. and Fabrice Tourre*, 10 Civ. 3229, S.D.N.Y., 2010-04-16，下称「SEC 起诉书」，引段号¶）；SEC Litigation Release No. 21489（2010-04-16）与 No. 21592（2010-07-15）；Goldman 最终判决书文本（Final Judgment as to Defendant Goldman, Sachs & Co.，经 Goldman 8-K 附件 EX-99.2 公开）；英国 FSA 对 Goldman Sachs International 的 Final Notice（2010-09-09）；Forrest 法官 2014-01-07 意见（Doc. 499，驳回 Tourre 审后动议）与 2014-03-12 救济意见（*SEC v. Tourre*, F. Supp. 3d, 2014-03-12 签署）及 2012-11-19 意见（Doc. 164）；欧盟委员会 IKB 国家援助决定（C 10/2008）与 IKB 2007/08 财年一季度报告；ACA Capital Holdings 2008-08-08 重组公告与 ACA Financial Guaranty 2022 年法院文件；参议院常设调查小组委员会（PSI）报告（Levin–Coburn,2011-04-13）——本次未能调取报告 PDF 全文，PSI 内容经 AP、WSWS 同日报道与 William D. Cohan《Money and Power》（2011）转引，均按二手标注（见第十八节第 7 项）。两个数字口径并存时双列，不取舍。无法核实的条目集中列于第十八节。内部邮件均标注其文件出处（SEC 起诉书引述 / Goldman 于 2010-04-24 公开的邮件集经报道转引 / 审判证词报道），不混同证据等级。

**对任务简报前提的核对与更正**（照系列惯例，记更正不抹平）：
1. **和解金分配方向**：简报猜测「$250M 归国库 / $300M 归投资者」——方向相反且构成不同。实际（最终判决书，一手）：吐赃 $15,000,000 ＋民事罚款 $535,000,000；其中 $150M 付 IKB、$100M 付 Royal Bank of Scotland N.V.（原 ABN AMRO Bank N.V.）、$300M 付 SEC（入国库）。SEC Litigation Release 21592 的表述为「$250M 经 Fair Fund 返还受害投资者、$300M 入国库」（详见第十四节）。
2. **ACA 的评级**：简报称 ACA Capital 经其「Aaa?/金融担保结构」卖出保护——ACA Financial Guaranty 的 S&P 财务实力评级当时为 **'A'**（非 Aaa），2007-12-19 被 S&P 降至 'CCC'（详见第九节）。ACA 在交易中的信用地位恰是 ABN AMRO 居间的原因之一（见第一节）。
3. **$15M 的性质**：起诉书¶5 称该款是 **Paulson 支付予 GS&Co** 的结构与营销对价（约 $15M）；起诉书¶40 另称 GS&Co 预期本交易赚 $15–20M；和解吐赃额同为 $15M。三数相关而不同，并列记录（见第十一、十四节）。
4. **Paulson 在 AC1 的利润**：三口径并存——约 $1B（SEC 起诉书）／约 $900M（股东衍生诉讼转述）／$1.1B（Duffie 学术重构）。不得并为一数（见第七、十一节）。
5. **RBS 付款确数**：简报「约 $840M」核实为 **$840,909,090**（2008-08-07，SEC 起诉书¶66）。
6. **Tourre 救济确数**：罚款 $650,000 ＋吐赃 $175,463（另加判决前利息）；另有一家法律博客作吐赃 $185,463，列为异数（见第十七节）。
7. **Abacus 系列笔数**：23 笔（股东衍生诉讼，2004–2007，票据至少 $7.8B）与 25 笔（Bloomberg/NYT，2004–2008，合计 $10.9B）两说并存（见第一节）。
8. **ACA 终止的 CDS 名义额**：约 $69B（SEC 起诉书¶65，经衍生诉讼引文互证）与 $65B（Bloomberg 2008-08-08 标题）双列（见第九节）。

---

## 一、交易结构与当事人

- **交易本体**：ABACUS 2007-AC1 是合成 CDO（synthetic CDO）——发行载体（SPV）并不持有抵押资产，而是通过 CDS 参照一个由 90 只 RMBS 构成的静态参考组合的表现；组合为 2006 年 vintage、Moody's 评级 Baa2（S&P 对应 BBB）的中级与次级 RMBS，即所谓「Triple B」层（SEC 起诉书¶¶12–14、25、35）。交易总规模约 $2B：flip book 的标题即为《Abacus 2007-AC1 $2 Billion Synthetic CDO Referencing a Static RMBS Portfolio Selected by ACA Management, LLC》（2007-02-26 定稿；经 Kenan Institute 案例研究转引该文件题名）。学术重构口径（Darrell Duffie, Stanford GSB, 2010-05-04 讲座）：90 只 RMBS 每只名义约 $22.22M，合计 $2B；Paulson 的赔付在组合损失超过约 $420M 后方开始（attachment 口径，为重构说法，非一手文件）。
- **资本结构（已核部分）**：顶层为 **$909M 超级优先层**（super senior），未以票据形式出售，而是由 ACA Capital 以 CDS 形式承保（见下）；票据层包括 Class A-1、Class A-2（IKB 买入部分见第六节）及以下各层。各层完整金额表未取得募集说明书原文核对（第十八节第 1 项）。
- **GS&Co（结构与承销）**：Goldman 的结构化产品相关性交易台（structured product correlation trading desk，2004 年末/2005 年初设立）负责 ABACUS 系列合成 CDO 的结构与营销；本交易由副总裁 **Fabrice Tourre** 主要经办（SEC 起诉书¶¶9–10）。交易台负责人为 Jonathan Egol（报道级：NYT 2009-12-24 称 Egol 为 Abacus 系列的创设者）。
- **ACA Management LLC（组合选择代理人，Portfolio Selection Agent）**：第三方 CDO 管理机构，专长为 RMBS 信用分析；截至 2006-12-31 已关闭 22 单 CDO、底层组合资产 $15.7B（SEC 起诉书¶22）。ACA 受邀担任 AC1 的 Portfolio Selection Agent，由其高级董事总经理 **Laura Schwartz** 具体负责资产选择（2013 年审判证词报道，见第十六节）。
- **ACA Capital Holdings, Inc.（ACA Management 的母公司）与 ACA Financial Guaranty Corporation（ACA FG）**：ACA Capital 通过全资子公司 ACA FG 经营金融担保保险；2007-05-31 前后，ACA Capital 就 AC1 的 $909M 超级优先层卖出保护（「wrapped」），以 CDS 形式承担该层信用风险，换取约 **50 个基点/年**的保费（SEC 起诉书¶61）。
- **ABN AMRO Bank N.V.（居间人）**：超级优先层交易由 ABN AMRO 居间——ABN 分别与 Goldman 一方、与 ACA 一方订立背对背 CDS，净得约 **17 个基点/年**保费；其法律效果是：当 ACA Capital 不能付款时，由 ABN 承担超级优先层的信用风险（SEC 起诉书¶63）。即资金链为：Paulson 一方←Goldman 一方←ACA Capital←ABN（Dartmouth Law Journal 2013 对起诉书¶¶61–63 的复述）。
- **Paulson & Co. Inc.（保护买方／事实上的空头）**：对冲基金，1994 年创立；2006 年设立两只 Paulson Credit Opportunity Funds，专事通过 CDS 买保护做空次级按揭（SEC 起诉书¶11）。Paulson 在本交易中与 GS&Co 订立 CDS，买入 AC1 资本结构特定层级的保护（SEC 起诉书¶¶2、5）。Paulson 一方负责该策略的董事总经理为 **Paolo Pellegrini**（审判证词报道作 Paolo Pellegrini；WSJ 2008-01-15 作 Paulo Pelligrini，姓名拼写双列）。
- **IKB Deutsche Industriebank AG（票据投资者）**：总部位于杜塞尔多夫的德国商业银行；其前子公司 IKB Credit Asset Management GmbH 为资产支持商业票据管道 Rhineland programme 提供投资顾问服务（SEC 起诉书¶52）。
- **Royal Bank of Scotland（RBS）**：2007 年末，ABN AMRO 被包括 RBS 在内的银行财团收购，ABN 在 AC1 的超级优先层头寸随之归 RBS（SEC 起诉书¶66）。
- **ABACUS 系列（背景）**：GS&Co 自 2004 年起以「ABACUS」品牌发行一系列合成 CDO。笔数双列：**23 笔**（2004–2007，发行票据至少 $7.8B——股东衍生诉讼状转述 SEC 口径，SEC EDGAR 附件 EX-99.1）；**25 笔**（2004–2008，合计 $10.9B——Bloomberg 数据经 NYT 2009-12-24 与 ProPublica 转引）。SEC 起诉书¶10 仅称其为「a series of synthetic CDOs called ABACUS」，未给笔数。

## 二、Paulson 的策略与交易的发起（2006 年–2007 年初）

- Paulson 的策略判断（SEC 起诉书¶¶12、14、25）：某些中级与次级「Triple B」RMBS 将在近期发生信用事件；以此类 RMBS 为参考资产的合成 CDO 将蒙受重大损失，在特定情形下连所谓夹层（mezzanine）CDO 的 AAA 层也会变得一文不值。Paulson 的选券标准偏好：可调利率按揭占比高、借款人 FICO 分数相对低、且按揭集中于亚利桑那、加利福尼亚、佛罗里达、内华达等近年房价涨幅大的州（起诉书¶25）。
- Paulson 先行分析了近期 vintage 的 Triple B RMBS，识别出 100 余只其预期将发生信用事件的债券，并要求 GS&Co 协助其就这些债券买入 CDS 保护；双方讨论过的交易形式包括：由 Paulson 参与选择参考组合、再通过与 GS&Co 的 CDS 对该组合特定层级买入保护的合成 CDO（SEC 起诉书¶¶15–17）。
- Paulson 员工 2007 年 1 月对该机会的内部表述（SEC 起诉书¶17 引述原文）：「It is true that the market is not pricing the subprime RMBS wipeout scenario. In my opinion this situation is due to the fact that rating agencies, CDO managers and underwriters have all the incentives to keep the game going, while 'real money' investors have neither the analytical tools nor the institutional framework to take action before the losses… are actually realized.」
- GS&Co 一侧对市场时机的同期认知（SEC 起诉书¶18 引述内部邮件）：Tourre 于 2007-01-23 致友人邮件（法英混写，起诉书附英译）：「More and more leverage in the system. The whole building is about to collapse anytime now… Only potential survivor, the fabulous Fab[rice Tourre]… standing in the middle of all these complex, highly leveraged, exotic trades he created without necessarily understanding all of the implications of those monstrosities!!!」相关性交易台负责人于 2007-02-11 致 Tourre 邮件：「the cdo biz is dead we don't have a lot of time left.」（起诉书¶18）

## 三、参考组合的选择过程（2007 年 1–2 月）

以下流程全部据 SEC 起诉书¶¶25–35（指控口径的文件复述；其中邮件与会议的存在与日期未见被告方否认，Tourre 审判中陪审团的认定见第十六、十七节）：

- **2007-01-08**：Tourre 在 Paulson 纽约办公室与 Paulson、ACA 代表开会讨论拟议交易（起诉书¶26）。
- **2007-01-09**：GS&Co 向 ACA 发送主题为「Paulson Portfolio」的邮件，附 **123 只** 2006 年 RMBS（Baa2）清单。ACA 当日做「overlap analysis」，发现其中 **62 只** ACA 此前已以相同或更低评级买入过（起诉书¶27）。同日 GS&Co 告知 ACA：Tourre 对初步组合反馈「very excited」（起诉书¶28）。
- **2007-01-10**：Tourre 向 ACA 发送主题「Transaction Summary」的邮件，开宗称 ACA 的拟议角色是为「由 Paulson 发起（sponsored by Paulson，文中称 Paulson 为 'Transaction Sponsor'）」的交易担任 Portfolio Selection Agent，并称起始组合「ideally what the Transaction Sponsor shared, but there is flexibility around the names」（起诉书¶29；该邮件在第四节另有关键内容）。
- **2007-01-22**：ACA 向 Tourre 等发送工作表，列 **86 个**其建议以合成方式取得敞口的次级按揭头寸，并明言「Of the 123 names that were originally submitted to us for review, we have included only 55」（起诉书¶30）。
- **2007-01-27**：ACA 与一名 Paulson 代表在怀俄明州 Jackson Hole 会面讨论交易与参考组合；次日 ACA 以邮件向 Tourre 汇报，Tourre 回复称这印证其初步印象——Paulson 愿意在与 ACA 就组合与补偿结构达成一致的前提下推进（起诉书¶31）。
- **2007-02-02**：Paulson、Tourre 与 ACA 在 ACA 纽约办公室开会讨论参考组合。会议期间 Tourre 向另一名 GS&Co 员工发邮件：「I am at this aca paulson meeting, this is surreal.」同日会后，ACA 向 Paulson、Tourre 等发送清单：双方一致同意的 **82 只** RMBS，另加 **21 只「replacement」**RMBS，并请 Paulson 确认「Let me know if these work for you at the Baa2 level」（起诉书¶32）。
- **2007-02-05**：Paulson 致函 ACA（抄送 Tourre），删去 ACA 建议的 **8 只**，余者保留，并称 Tourre 已同意 92 只即为足够组合（起诉书¶33）。同日 ACA 内部邮件问：「Attached is the revised portfolio that Paulson would like us to commit to… The final portfolio will have between 80 and these 92 names. Are 'we' ok to say yes on this portfolio?」回复：「Looks good to me. Did [Paulson] give a reason why they kicked out all the Wells [Fargo] deals?」——起诉书注：Wells Fargo 当时被普遍视为质量较高的次级贷款发起人之一（起诉书¶34）。
- **2007-02-26 前后**：经进一步讨论，Paulson 与 ACA 就 **90 只 RMBS** 的参考组合达成一致（起诉书¶35）。
- 计数小结（均据起诉书）：Paulson 初始清单 123 只 → ACA 首轮仅保留其中 55 只、另组 86 个建议头寸 → 双方一致 82 只＋21 只替换 → Paulson 再删 8 只 → 最终 90 只。

## 四、ACA 对 Paulson 仓位的理解（「多头股权」印象）

SEC 指控的核心事实之一是 ACA 自始至终误以为 Paulson 将买入 AC1 的股权层（多头），而 GS&Co/Tourre 造成并放任了这一误解。文件链如下（SEC 起诉书¶¶44–51）：

- 股权层（equity tranche）位于资本结构最底层、最先吸收损失；股权投资者与 CDO 的多头投资者利益一致。2007 年初，ACA 此前参与过多单对冲基金买入股权层的 CDO 交易（起诉书¶44）。
- **2007-01-10** Tourre 的「Transaction Summary」邮件将 Paulson 描述为「Transaction Sponsor」，并在「Contemplated Capital Structure」中列有「[0]% – [9]%: pre-committed first loss」一层——起诉书称，该表述与股权层的描述一致，ACA 据此合理相信其指股权层；而 GS&Co 事实上从未打算向任何人营销这一 0–9% 第一损失股权层（起诉书¶47）。
- **2007-01-12** Tourre 与 ACA 电话沟通；**2007-01-14** ACA 致 GS&Co 销售代表邮件（主题「Call with Fabrice [Tourre] on Friday」）写道：「I can understand Paulson's equity perspective but for us to put our name on something, we have to be sure it enhances our reputation.」该邮件于 01-16 被转发予 Tourre；起诉书称 Tourre 至迟于此时已知或有重大过失未知 ACA 已被误导（起诉书¶¶48–49）。
- **2007-02-12** ACA 的 Commitments Committee 批准 ACA 担任组合选择代理人；其书面批准备忘录如此描述 Paulson 的角色：「the hedge fund equity investor wanted to invest in the 0–9% tranche of a static mezzanine ABS CDO backed 100% by subprime residential mortgage securities」，会议手写笔记亦载有「portfolio selection work with the equity investor」的讨论（起诉书¶51）。
- 起诉书¶¶45、50 的指控性陈述（指控口径，非独立认定）：若 ACA 知悉 Paulson 做空，将不愿让其在选择过程中居影响地位；ACA 在整个交易过程中持续相信 Paulson 是股权投资者；Tourre 与 GS&Co 对 ACA 的这一错误印象负有责任。ACA 一侧在 2013 年审判中的对应证词见第十六节（与 Paulson 一方证词存在冲突，并列记录）。

## 五、营销材料与未披露事项

- **Term sheet**：9 页，2007-02-26 前后定稿；第一页顶部以粗体称参考组合「selected by ACA」，并将 ACA 描述为「Portfolio Selection Agent」；全文未提 Paulson、其经济利益或其在选择过程中的角色（SEC 起诉书¶37）。
- **Flip book**：65 页，2007-02-26 前后定稿；封面称组合「Selected by ACA Management, LLC」；内含 28 页 ACA 概览（业务战略、管理团队、投资哲学、专长、业绩与信用选择流程）及 7 页 ACA 高管与雇员简历；材料向投资者保证选择组合的一方与投资者存在「alignment of economic interest」；全文未提 Paulson（SEC 起诉书¶38）。Tourre 对 term sheet 与 flip book 的制作负主要责任（起诉书¶39）。
- **Offering memorandum**：178 页，2007-04-26 定稿；封面、Transaction Overview、Summary 与 Portfolio Selection Agent 各节均称组合由 ACA 选择；全文未提 Paulson（SEC 起诉书¶41）。Tourre 至少审阅了其中的 Summary 部分（起诉书¶42）。
- **对 IKB 的发送与陈述**：2007 年 2–4 月，GS&Co 向 IKB 发送上述三份材料。第一批书面营销材料于 2007-02-15 由 GS&Co 电邮送达覆盖 IKB 的销售代表，02-19 由该销售代表转发 IKB 并附言「Attached are details of the ACA trade we spoke about with Fabrice [Tourre] in which you thought the AAAs would be interesting」（起诉书¶¶55–56）。Tourre 于 2007-03-06 致该销售代表邮件称「This is a portfolio selected by ACA…」；而其在一封 GS&Co 内部邮件中将该组合描述为「selected by ACA/Paulson」（起诉书¶57）。
- **对 ABN 的陈述**：GS&Co 向 ABN 发送了同样的三份材料；Tourre 另以邮件告诉 ABN 组合由 ACA 选择（起诉书¶64）。
- **GS&Co 内部文件对同一事实的表述**：2007-03-12 Goldman Mortgage Capital Committee（MCC）备忘录明言「Goldman is effectively working an order for Paulson to buy protection on specific layers of the [ABACUS 2007-]AC1 capital structure」（起诉书¶43）；同日 MCC 批准本交易（起诉书¶40）。Tourre 于 2007-02-07 的内部邮件谈及 ACA 的营销价值：「we want their name on this transaction… it will be important that we can use ACA's branding to help distribute the bonds」（起诉书¶23）；2007-03-12 MCC 备忘录称预期 ACA 的「strong brand-name」与「credibility」带来成功发行，并称「We intend to target suitable structured product investors who have previously participated in prior ABACUS transactions」「We expect to leverage ACA's credibility and franchise to help distribute this Transaction」（起诉书¶¶10、24）。

## 六、成交与各方头寸（2007 年 4–5 月）

- **IKB 买入票据**：IKB 以面值买入 Class A-1 票据 **$50M**（浮动利率 LIBOR＋85bp，Moody's 评级 Aaa、S&P 评级 AAA）与 Class A-2 票据 **$100M**（LIBOR＋110bp，Aaa/AAA），合计 $150M（SEC 起诉书¶58）。法院意见另载明购买的执行细节：IKB 于 **2007-04-10** 买入该 $150M 票据，系为其担任顾问的两家 Loreley Financing (Jersey) 投资载体买入（Forrest 法官 2012-11-19 意见，Doc. 164，一手文书）。
- **交易关闭**：AC1 于 **2007-04-26** 关闭（closing 地点为纽约 One Battery Park Plaza——Forrest 2012 意见；日期与 SEC 起诉书¶5 一致）。
- **ACA 的超级优先层承保**：2007-05-31 前后，ACA Capital 就 $909M 超级优先层卖出保护（CDS），保费约 50bp/年；经 ABN AMRO 居间，ABN 净得约 17bp/年并承担 ACA 不能付款时的风险（SEC 起诉书¶¶61、63）。
- **Paulson 的头寸**：Paulson 与 GS&Co 订立 CDS，买入 AC1 资本结构特定层级的保护，即对参考组合做空（SEC 起诉书¶¶2、5）。据 Duffie 的学术重构，ACA 与 IKB 合计承担约 95% 的潜在损失、Goldman 自担约 5%，Paulson 的赔付自组合损失逾约 $420M 后开始（重构口径，见第一节）。
- **GS&Co 的收费**：Paulson 向 GS&Co 支付约 **$15M**，作为结构与营销 AC1 的对价（SEC 起诉书¶5）。

## 七、组合表现与损失分配（2007–2008）

- **降级速度**（SEC 起诉书¶5 及 Litigation Release 21489）：至 **2007-10-24**，AC1 参考组合中 **83%** 的 RMBS 已被降级、17% 列入负面观察；至 **2008-01-29**，**99%** 已被降级。
- **票据价值**：关闭后数月内，Class A-1 与 A-2 票据已近乎一文不值；IKB 损失了其 $150M 投资的几乎全部，其中大部分资金最终经 GS&Co 与 Paulson 之间的一系列交易付予 Paulson（SEC 起诉书¶60）。
- **总损失与总收益（指控口径）**：SEC 起诉书¶5 称 AC1 票据投资者合计损失 **逾 $1B**，Paulson 的反向 CDS 头寸获利 **约 $1B**。PSI 报告的对应表述（经 WSWS 2011-04-15 转引报告原文）：三名多头投资者在 Abacus 投资上合计损失约 $1B，Paulson 获利约略相当，「Today, the Abacus securities are worthless.」
- **ACA 一格的损失额**：ACA Capital 在超级优先层的敞口为 $909M 名义额（起诉书¶61）；其因 AC1 的实际最终损失额未见一手文件单列（其 2008 年重组为全组合一揽子处理，见第九节）——教学案例汇编（Seven Pillars Institute）作「ACA 损失约 $900M」，仅为汇编口径，不作认定。

## 八、IKB 的危机与救助（2007 年 7–8 月）

本节为 AC1 多头投资者 IKB 在交易关闭后三个月内的机构命运，与 AC1 本身是同一风险敞口的一部分，但救助的直接触发因素是 Rhineland 管道的流动性，而非 AC1 单笔（事实分列，不作因果认定）：

- IKB 通过 Rhineland Funding 管道持有大量结构化证券；IKB 自估其美国次级相关总敞口约 **€7.7B**（欧盟委员会 IKB 国家援助决定 C 10/2008，一手文书）。2007 年 7 月，IKB 仍对外安抚投资者，称按揭证券降级对其影响有限（FCIC 报告第十三章；该章 OCR 文本日期数字残缺，仅记月份）。
- **2007-07-27**：一家为 IKB 提供流动性的银行通知 BaFin 将撤回授信额度；BaFin 随即召集 KfW、财政部等，表明若各方不接手 IKB 的 Rhineland 风险，将于周一（07-30）对 IKB 实施 moratorium（欧盟委员会决定¶¶7–8）。
- **2007-07-29**：BaFin、财政部、KfW 与三大银行协会达成一致，由 KfW 出面提供风险屏障（risk shield）；IKB 首席执行官 Stefan Ortseifen 于同日离职（欧盟委员会决定¶8；IKB 2007/08 财年一季度报告）。
- **2007-07-30**：KfW 承担 IKB 对 Rhineland Funding 的流动性便利义务（便利额度 €8.1B），并与银行协会共同屏障 IKB 其他结构化证券投资的潜在损失（首层 €1B 口径）；银行池估计整个风险屏障的潜在损失约 €3.5B（IKB 一季度报告；欧盟委员会决定）。其后救助多轮加码：2007-11-30 再覆盖约 €350M 风险，2008-02-13 德国联邦政府责成 KfW 再注资 €2.3B（欧盟委员会程序文件经 Lexology 转述）。

## 九、ACA Capital 的降级与重组（2007 年 12 月–2008 年 8 月）

- **2007-12-19**：S&P 将 ACA FG 的财务实力评级自 **'A'（CreditWatch Negative）下调至 'CCC'（Developing Outlook）**。同日，ACA Capital 及其子公司与结构化信用等交易对手达成 forbearance agreement（对手方放弃抵押品追缴与终止权，初始有效期至 2008-01-18）；ACA FG 此前已与马里兰州保险专员订立 Letter of Representations and Agreements 及 Consent Order（ACA Capital 2007-12-26 Form 8-K，经 Troubled Company Reporter 2008-01-02 转述；评级动作日期另见 Kamakura 危机年表引 Reuters）。
- **2008 年初的整体和解（起诉书口径）**：SEC 起诉书¶65 称，ACA Capital 于 2008 年初与交易对手达成 global settlement，实质解除约 **$69B** 名义 CDS，其中约 $26B 与 2005–06 vintage 次级 RMBS 相关；ACA Capital 此后以 run-off（停办新业务、存量出清）方式经营金融担保保险（该 $69B 数字另经股东衍生诉讼状引文互证，SEC EDGAR EX-99.1）。
- **2008-08-08 重组（公司公告，一手）**：ACA FG 与其结构化信用及其他同类交易对手达成全球和解协议：对手方终止与 ACA FG 的全部 CDS 交易，换取一笔现金付款及 ACA FG 发行的 surplus notes（盈余票据）；surplus notes 持有人按比例分享 ACA FG 未来最多 **$1B** 的股息与分配，其中 **95%** 发予交易对手、**5%** 发予 ACA Capital；surplus notes 赋予持有人提名 ACA FG 全部董事的投票权。马里兰州保险管理局（MIA）同日批准该重组计划。ACA FG 转入 runoff，不再签发新保单；ACA Capital Holdings 改名为 Manifold Capital Corp.；ACA 的 CDO 管理业务于 2008 年作为重组的一部分售予第三方（ACA Capital 2008-08-08 公告；SEC 2013 年 UBS 行政命令 33-9438 对 ACA 其后状态的复述）。媒体口径另有：Bloomberg 2008-08-08 标题称 ACA「Terminates $65 Billion of Credit-Default Swaps」——与起诉书 $69B 口径双列（见范围说明更正 8）；重组中现金付款的确切金额未核实（第十八节第 5 项）。
- **其后状态**：ACA FG 自 2008 年起在马里兰州保险管理局监督下 runoff；至 2022 年其法院文件称其管理约 700 余张以市政债券为主的存续保单（ACA FG 2022 年法院 Verified Petition，一手文书）。

## 十、ABN AMRO／RBS 一格：$840,909,090 的终止付款

- 2007 年末，ABN AMRO 被包括 RBS 在内的银行财团收购（SEC 起诉书¶66）。
- **2008-08-07 前后**，RBS 以 **$840,909,090** 向 GS&Co 付款，解除 ABN 在 AC1 超级优先层的头寸；该款大部分随后由 GS&Co 付予 Paulson（SEC 起诉书¶66，一手文书）。二手著作口径：Cohan《Money and Power》称 ABN 在本交易多方一侧承担的敞口为 **$951M**，并称 2008-08-07 RBS 付 Goldman $840.9M、「much of which Goldman paid over to Paulson」——$951M 与起诉书 $909M 超级优先层名义额的关系未核实（第十八节第 6 项）。
- RBS 后来在本案和解中收回 $100M（见第十四节），与其 $840.9M 的敞口损失相比仅为一小部分（Business Insider 转述苏格兰媒体报道，报道级）。

## 十一、Goldman 在本交易的盈亏（各方口径双列）

- **SEC 口径**：Paulson 向 GS&Co 支付约 $15M 结构与营销费（起诉书¶5）；GS&Co 内部预期本交易赚 **$15–20M**（起诉书¶40 引 MCC 文件）；和解中 Goldman 吐赃额恰为 $15M（最终判决书，见第十四节）。
- **Goldman 自述口径（2010 年 4 月，公司说明与一季度电话会，总法律顾问 Gregory Palm）**：Goldman 在本交易「overall losses exceeded $100 million」，其中保留的长期头寸（retained long position，即超级优先层的一部分，公司澄清其保留的是 super senior 而非 equity 层）损失 $83M；公司称其净损失为该数（经学界博客对电话会的逐项记录与路透/《泰晤士报》系报道转引，公司口径原文未单独调取）。
- **学术重构口径（Duffie, 2010）**：Goldman 在交易本身亏损约 $90M，计入 $15M 费用后净亏约 **$75M**；同期其客户（多头投资者）损失约 $1B，Paulson 获利 **$1.1B**。
- 三个口径的差异在于「损失」的计算范围（含不含保留头寸的市值损失、含不含费用收入），本表并列不裁断。另注意：SEC 起诉书本身未主张 Goldman 在本交易中净获利，其指控限于陈述与遗漏（见第十三节）。

## 十二、时代背景：Goldman 全行净空头与 PSI 调查（仅记与本案相关部分）

- **Goldman 全行头寸的摆动（PSI 报告，经 AP 同日报道转引）**：2006 年 12 月，Goldman 在次级资产上约有 $6B 的多头押注；到 2007 年 2 月，其按揭交易员已有约 $10B 的空头押注；到 2007 年 6 月，全行对次级借款人的**净空头达 $13.9B**（峰值）。PSI 报告原文（经 WSWS 转引）：「Throughout 2007, Goldman twice built up and cashed in sizable mortgage related short positions. At its peak, Goldman's net short position totaled $13.9 billion.」
- **PSI 报告对 Goldman 的总评与对 Abacus 的专节结论（报告原文经报道转引）**：报告认定 Goldman「used net short positions to benefit from the downturn in the mortgage market, and designed, marketed, and sold CDOs in ways that created conflicts of interest with the firm's clients and at times led to the bank's profiting from the same products that caused substantial losses for its clients」；就 Abacus 而言：「In the case of Abacus, Goldman did not take the short position, but allowed a hedge fund, Paulson & Co. Inc., that planned on shorting the CDO to play a major but hidden role in selecting its assets… Goldman marketed Abacus securities to its clients, knowing the CDO was designed to lose value and without disclosing the hedge fund's asset selection role or investment objective to potential investors.」
- **Goldman 一侧的同期回应（报道级）**：公司在 2010-04-27 PSI 听证及书面材料中称其 2007 年间「intermittently net short」，否认存在「massive short」或「bet against our clients」；Blankfein 在听证中对 Levin 的「did you bet big time in 2007 against the housing mortgage business」答「No, we did not」（听证问答经 Cohan 著作转引）。公司另于 2010-04-24 公开《Goldman Sachs: Risk Management and the Residential Mortgage Market》说明文件及一批高管邮件，并自行公开了 Tourre 的私人邮件集（见下）。
- **Tourre 私人邮件集（Goldman 于 2010-04-24 公开，经 AP/Reuters/WSJ 转引）**：除起诉书已引的 2007-01-23 邮件外，尚有——2007-01-29 邮件称 ABX 指数是「the type of thing which you invent telling yourself: 'Well, what if we created a 'thing,' which has no purpose, which is absolutely conceptual and highly theoretical and which nobody knows how to price?'」（Bloomberg 转引）；2007-03-07 邮件转述按揭部门负责人 Dan Sparks 的说法：「that business is totally dead, and the poor little subprime borrowers will not last so long!!!」；2007-06-13 邮件（致 Marine Serres）:「I've managed to sell a few abacus bonds to widows and orphans that I ran into at the airport, apparently these Belgians adore synthetic abs cdo2」（Reuters 转引；AP 稿对该玩笑的月份表述略有出入）。收件人 Marine Serres 为 Tourre 的女友，邮件为法英混写，Goldman 提供了译文。
- **听证与转介（报道级）**：PSI 于 2010-04-27 就 Goldman 举行听证，Blankfein 与 Tourre 均出席作证；PSI 报告于 2011-04-13 发布（639 页，一说 635 页，双列）；报告发布时 Levin 表示将建议把 Goldman 高管在听证中的证词转介司法部评估是否构成伪证（AP 2011-04-13）。转介后的处理结果未找到公开一手记录（第十八节第 9 项）。
- **Paulson 全局收益（与 AC1 分列）**：WSJ 2008-01-15（Zuckerman）报道，Paulson 旗下基金 2007 年全年盈利 **$15B**，John Paulson 个人当年收入估计 **$30–40 亿**（常用转引作 $3.7B）。此为其全部次级做空策略的年度总量，与 AC1 单笔的约 $1B（第七节）不得混同。

## 十三、SEC 起诉（2010-04-16）

- **程序起点**：SEC 执法人员于 2009-09-28 以电话（Wells call）预告、09-29 正式向 Tourre 发出 Wells Notice，表明拟建议对 Tourre 提起执法行动（FSA Final Notice¶2.1，一手文书）。
- **起诉**：SEC 于 **2010-04-16** 在纽约南区联邦法院起诉 GS&Co 与 Tourre（案号 10 Civ. 3229 (BJ)），案由为在 AC1 的结构与营销中作重大虚假陈述与遗漏（Litigation Release 21489）。起诉书含**两项**请求（claims for relief）：其一，《证券法》第 17(a)(1)、(2)、(3) 条；其二，《交易法》第 10(b）条及 Rule 10b-5（SEC 起诉书¶¶67–74）。起诉书寻求禁令、吐赃加判决前利息及民事罚款。被告为 GS&Co 与 Tourre 两名；Paulson 未被起诉（起诉书全文）。
- **指控结构（起诉书自述）**：(i) 营销材料称组合由 ACA 选择，却隐瞒与投资者利益直接对立的 Paulson 在选择中起了重大作用且其后对该组合做空；(ii) Tourre 与 GS&Co 误导 ACA 相信 Paulson 买入约 **$200M** 股权（多头），使其以为 Paulson 与 ACA 利益一致，而实际上利益尖锐冲突（Litigation Release 21489 对起诉书的官方摘要；$200M 数字另见起诉书¶4）。注：SEC 在 2013 年审判结案陈词中亦以「10 percent on $2 billion, is $200 million」表述该股权层的量级（SEC 行政文件 3-15574 转引审判记录）。

## 十四、Goldman 和解与最终判决（2010 年 7 月）及 FSA 罚款

- **和解宣布**：2010-07-15，SEC 宣布 Goldman 将支付 **$550M** 并改革业务实践以和解指控，为当时 SEC 对华尔街公司的最大罚没（Litigation Release 21592，一手）。Goldman 在不承认也不否认指控（without admitting or denying）的基础上同意受《证券法》第 17(a）条的永久禁令约束。
- **Goldman 的确认声明（和解文件原文，Litigation Release 21592 全文引录）**：「Goldman acknowledges that the marketing materials for the ABACUS 2007-AC1 transaction contained incomplete information. In particular, it was a mistake for the Goldman marketing materials to state that the reference portfolio was "selected by" ACA Management LLC without disclosing the role of Paulson & Co. Inc. in the portfolio selection process and that Paulson's economic interests were adverse to CDO investors. Goldman regrets that the marketing materials did not contain that disclosure.」——注意其措辞：确认的是营销材料「信息不完整」与「a mistake」，**不是**承认违反法律；和解同时载明不构成对指控的承认（Litigation Release 21592；最终判决书）。
- **金额构成与去向（最终判决书，一手）**：Goldman 承担吐赃 **$15,000,000**＋民事罚款 **$535,000,000**，依《Sarbanes-Oxley 法》第 308(a）条 Fair Fund 条款支付：(a) 电汇 **$150,000,000** 予 IKB 一方（判决书作「Deutsche Industriebank AG」，即 IKB）；(b) 电汇 **$100,000,000** 予 **Royal Bank of Scotland N.V.（原名 ABN AMRO Bank N.V.）**；(c) **$300,000,000** 付予 SEC。NYT 2010-07-15 的同期表述相同：$150M 予 IKB、$100M 予 RBS、$300M 入美国国库。
- **判决生效日期**：和解宣布时称须经法院批准（法官 Barbara S. Jones）；据 FSA Final Notice¶4.9（英国监管机构文件），批准和解的最终判决由法院于 **2010-07-20** 作出（entered）。
- **业务改革承诺**：和解要求 Goldman 改革其对特定按揭证券发行的审查与批准流程，包括内部法律顾问、合规人员与外部律师在营销材料书面审查中的角色与责任，并加强相关员工教育与培训；Goldman 在和解中确认其正进行全行范围的业务标准审查，SEC 在和解时已将此纳入考量（Litigation Release 21592）。
- **FSA 罚款（平行执法）**：英国 FSA 于 2010-09-09 对 Goldman Sachs International 发出 Final Notice，罚款 **£17.5M**，事由为 GSI 未及时告知 FSA 其雇员 Tourre 已于 2009 年 9 月收到 SEC 的 Wells Notice，违反 FSA Principles 2、3、11；GSI 在调查早期和解（FSA Final Notice，一手文书）。
- SEC 对 Tourre 的诉讼在 Goldman 和解后单独继续（Litigation Release 21592）。

## 十五、Tourre 诉讼程序（2010–2012）

- Tourre 于 2010-07-19 提交答辩，否认指控（FSA Final Notice¶4.10）。
- SEC 其后就 Tourre 提出修正起诉书（amended complaint），共**七项**请求。Jones 法官于 **2011-06-10** 就驳回动议作出意见（*SEC v. Tourre*, 790 F. Supp. 2d 147），部分准许、部分驳回：其中援引 *Morrison* 的域外适用规则，驳回了与 IKB 票据购买相关的第 10(b）条请求（Forrest 法官 2012-11-19 意见对 2011 年命令的复述，Doc. 164，一手文书）。
- 案件于 **2012-10-03** 由 Jones 法官移交 Forrest 法官（Doc. 164）。Forrest 法官于 **2012-11-19** 驳回 SEC 依 Rule 54(b）请求部分撤销 2011 年命令的动议。

## 十六、Tourre 审判（2013 年 7–8 月，纽约南区，Forrest 法官）

- 审判于 **2013-07-15** 开庭，为期约三周（Reuters、NYT 报道级）。主要证词（均据庭审报道，证据等级为报道级转引证词）：
  - **Laura Schwartz（ACA 前高级董事总经理，SEC 证人，2013-07-23 出庭）**：作证称「I believed Paulson would be the equity investor in that transaction」；她未被告知协助结构交易的 Paulson 实际上在做空；若 ACA 知悉 Paulson 是预定的空头投资者，ACA 不会推进该交易。同时她作证称自己「未被直接撒谎」，并未明确指 Tourre 本人对她撒谎；其对交易结构的早期理解来自与 Goldman 销售人员 **Gail Kreitman** 的会面（Law360 2013-07-23 庭审报道）。Kreitman 本人亦出庭作证称她当时相信 Paulson 做多（同上）。
  - **Alan Roseman（ACA 前首席执行官，SEC 证人）**：作证称若知悉 Paulson 意图做空，交易当场就会停下（Law360 转引）。
  - **Paolo Pellegrini（Paulson 前董事总经理，SEC 证人，2013-07-17 前后出庭）**：作证称他认为自己曾向 ACA 表明 Paulson 意图做空——「As I told all collateral selection agents, we were interested in shorting a CDO, shorting subprime securities in a CDO」；并称他相信曾在一次社交场合（「shindig」）的饮酒交谈中与 Schwartz 谈及组合与 Paulson 做空市场的意图（Reuters 2013-07-17 经 Dealbreaker 转引）。**此证词与 Schwartz 的证词直接冲突，并列记录。**
  - **Tourre 本人（2013-07-24–25 出庭）**：作证否认意图误导投资者；承认其一封邮件中的一处表述「not accurate」；对是否更正过 Schwartz 邮件中「equity perspective」的说法，称不记得（庭审报道：AFP 系 investsmart 转引；Reuters）。
- **陪审团裁决（2013-08-01）**：陪审团认定 Tourre 对七项请求中的**六项**负有责任——《证券法》第 17(a)(1)、17(a)(2)、17(a)(3）条，《交易法》第 10(b）条及 Rule 10b-5(a)、10b-5(c)，以及《交易法》第 20(e）条（帮助教唆）；对**第五项**（第 10(b）条及 Rule **10b-5(b)**，即虚假陈述/遗漏请求本身）认定**不负责任**（Forrest 法官 2014-01-07 意见 Doc. 499，一手文书，含逐项裁决清单）。
- **审后动议**：Tourre 于 2013-09-30 提出 Rule 50(b)/59 动议（请求法律判决或重审），主张包括：六项责任请求均以被判不负责任的 10b-5(b）请求为前提。Forrest 法官于 **2014-01-07** 全部驳回，理由包括该前提不成立，并写道陪审团可合理推断：「informing the long investors that ACA had selected the portfolio — while leaving out that Paulson was a short and had also selected the portfolio — was a necessary part of making the fraudulent scheme a success」（Doc. 499）。

## 十七、裁决后救济与不上诉（2014 年）

- **救济意见（2014-03-12，Forrest 法官签署意见）**：Tourre 须支付民事罚款 **$650,000**，并吐赃 **$175,463**——该数是其 2007 年奖金中「可公平归属于」其 AC1 工作的部分——另加判决前利息（按 3% 计，法院意见文本）。合计约 $825,463 加利息。法院同时裁定 Goldman 不得为 Tourre 偿付该民事罚款；SEC 曾请求总额约 $1.15M（含罚款 $910,000），未获全额支持；法院未发出禁令，理由是 Tourre 已表明目前无意重返证券业（Reuters 2014-03-12；Bloomberg 2014-03-13；法院意见文本经 case.law 转录）。异数一则：一家投资者律师博客（investorlawyers.com, 2014-03-14）作吐赃 $185,463，与 Reuters/Bloomberg 的 $175,463 并列，以前者为正、后者存疑待核（第十八节第 11 项相关）。
- **Tourre 的其后状态**：(i) 离职时间双列——Tourre 个人网站声明称其于 Goldman 任职至 **2011 年 9 月**辞职入读博士；Reuters 2014 年报道称其 **2012 年 12 月**辞职 Goldman。(ii) 其于 2011 年 8 月入读芝加哥大学经济学博士项目（法院意见载其自述预计 2016 年 6 月完成、计划从事学术）；2014 年 3 月，芝加哥大学撤下其原定教授的本科课程，改授研究生课程（WSJ 经 Inside Higher Ed 2014-03-05 转引）。(iii) **不上诉**：NYT 2014-05-27 报道 Tourre 宣布不上诉；Tourre 个人网站声明称其于 2014 年 6 月决定不提起上诉（其律师称上诉理由强劲，但成功亦只换来全案重审），并称已全额支付约 **$850,000**（罚款、吐赃与判决前利息合计），且「there is no other legal consequence to this verdict」（当事人自述，一手但为利害关系人陈述）。

## 十八、未核实清单

以下条目在本轮核查中未能从足够等级的来源核实，或来源彼此冲突而无法取舍，**不写入正文认定**：

1. AC1 完整分层表：除超级优先层 $909M 与 IKB 买入的 A-1 $50M／A-2 $100M 外，Class A-1、A-2 的总发行额及 Class B、C、D 等下层票据的金额、利差与评级，未取得 178 页募集说明书原文核对（有二手材料称票据层合计约 $1.1B，未核实）。
2. Class A-1／A-2 以外票据层的买家身份（如比利时方面的机构买家——Tourre 邮件仅以玩笑提及「Belgians」）未核实。
3. ACA Management 担任 Portfolio Selection Agent 收取的费用金额：SEC 起诉书未载，未核实。
4. Paulson 就 AC1 的 CDS 保护向 GS&Co 支付的保费总额：坊间「约 $10M」一类说法未找到一手出处，未核实（起诉书仅载其支付约 $15M 的结构与营销对价）。
5. ACA 2008-08-08 重组中交易对手收到的**现金付款确切金额**（有「$188M」的转述）未核实；公司公告仅作「a cash payment and surplus notes」。连同终止 CDS 名义额 $69B（起诉书）／$65B（Bloomberg 标题）之差，一并存疑。
6. ABN AMRO 在 AC1 的总敞口 $951M（Cohan 著作）与超级优先层名义额 $909M（起诉书）的关系与口径差未核实。
7. PSI 报告正文关于 Abacus 的专节页码与完整原文：本次未能调取参议院官网报告 PDF（旧链接已失效），第十二节的 PSI 引文均经 AP／WSWS／Cohan 转引，未与报告原文逐字核对。
8. FCIC 报告中专论 Abacus／Goldman 的段落未单独核实（本表仅用了 FCIC 第十三章关于 IKB 的叙述，且该章可得文本的日期数字有残缺）。
9. Levin 将 Goldman 高管听证证词转介司法部（2011-04）之后的处理结果，未找到公开一手记录；未见 DOJ 就此提起公开指控的报道。
10. SEC 是否在法院判决之外另行对 Tourre 提起行政程序（如行业禁入令）：未核实。Tourre 自述判决「无其他法律后果」，为利害关系人陈述。
11. Tourre 2007 年度总薪酬：一说奖金「$1.5M 以上」（legalnews 2014-03-14），一说其 2007 年收入 $1.7M（academe blog 转引），未核对一手；与其吐赃额异数（$175,463／$185,463）一并存疑。
12. Tourre 完成博士后的学术职位与 2016 年之后的公开记录，本轮未核实。
13. IKB 为 Loreley 载体买入的 $150M 票据，其损失在 IKB 本行与 Loreley 载体之间的最终划分未核实。
14. Goldman 在 AC1 中保留的超级优先层多头头寸的**名义金额**未核实（公司自述的是该头寸的损失额 $83M，而非头寸名义额）。
15. Goldman 2010-04-27 PSI 听证中就 AC1 的具体问答（如对「是否告知 IKB」的回答）未调取听证记录原文，未核实。
16. 2007-01-27 Jackson Hole 会面中「a Paulson representative」的姓名未核实（起诉书未具名）。

## 附：来源索引

一手／准一手：
- SEC 起诉书，*SEC v. Goldman, Sachs & Co. and Fabrice Tourre*, 10 Civ. 3229 (S.D.N.Y. 2010-04-16)，全文¶¶1–74（sec.gov, comp21489.pdf）。
- SEC Litigation Release No. 21489（2010-04-16）；No. 21592（2010-07-15）（sec.gov）。
- Final Judgment as to Defendant Goldman, Sachs & Co.（表格文本，经 Goldman Sachs Group 8-K 附件 EX-99.2 于 SEC EDGAR 公开）。
- FSA Final Notice to Goldman Sachs International（2010-09-09，fca.org.uk）。
- Forrest 法官意见：2012-11-19 Doc. 164；2014-01-07 Doc. 499（驳回审后动议）；2014-03-12 救济意见（*SEC v. Tourre*, F. Supp. 3d，经 case.law 转录）。
- 欧盟委员会 IKB 国家援助决定 C 10/2008（ec.europa.eu）；IKB 2007/08 财年一季度报告（eqs-news 公告文本）。
- ACA Capital Holdings 2008-08-08 全球和解公告（Business Wire，公司一手）；ACA Financial Guaranty 2022 年 Verified Petition（emma.msrb.org 法院文件）；ACA FG 2008-09-03 重组公告（aca.com）。
- SEC 行政命令 Release No. 33-9438（2013-08-06，UBS／ACA ABS 2007-2，仅用于 ACA 其后状态旁证）；SEC 行政文件 3-15574（Harding Advisory 案卷中转引 Tourre 审判记录与 ACA 证词）。

官方报告（经转引，见第十八节第 7、8 项）：
- PSI 报告《Wall Street and the Financial Crisis: Anatomy of a Financial Collapse》（Levin–Coburn, 2011-04-13）——经 AP 2011-04-13、WSWS 2011-04-15 对报告原文的转引。
- FCIC《The Financial Crisis Inquiry Report》（2011-01）第十三章（IKB 部分，经 Stanford Law 托管的 FCIC 文本）。

二手与报道（均在正文标注等级）：
- NYT 2010-07-15（Chan & Story，和解分配）；NYT 2009-12-24（Morgenson & Story，Abacus 系列与 Egol）；NYT 2014-05-27（Protess，Tourre 不上诉，经 webstonne 转录）。
- Reuters 2013-07-17（Pellegrini 证词）、2014-01-07（驳回重审）、2014-03-12（救济金额）；Bloomberg 2014-03-13；Law360 2013-07-23（Schwartz 证词）。
- AP 2010-04-24（PSI 公开邮件与 Tourre 邮件集）；WSJ 2008-01-15（Zuckerman，Paulson 年度收益）；WSJ 2010-04-26（Kate Kelly，邮件集）。
- William D. Cohan, *Money and Power: How Goldman Sachs Came to Rule the World*（2011）（ABN $951M、RBS 付款与 Goldman 损失的著作口径）。
- Darrell Duffie 于 Stanford GSB 讲座（2010-05-04，经 Stanford GSB 与 phys.org 报道）的交易重构数字。
- 股东衍生诉讼状两份（SEC EDGAR EX-99.1、EX-99.6，2010）——仅用于 Abacus 笔数与起诉书段落的互证。
- Tourre 个人网站声明（fabricetourre.com/disclaimer，当事人自述）。

## 附二：时间线（仅由本表已核事实构成）

- 2006 年：Paulson 设立两只 Credit Opportunity Funds，专事做空次级按揭；年底 Goldman 全行在次级资产上约 $6B 净多头（PSI 口径）。
- 2006 年末–2007 年初：Paulson 识别 100 余只预期发生信用事件的 Triple B RMBS，与 GS&Co 商讨由其参与选券的合成 CDO。
- 2007-01-08：Tourre、Paulson、ACA 在 Paulson 办公室开会；同日 ACA 邮件表示不清楚 Paulson 的参与方式。
- 2007-01-09：GS&Co 向 ACA 发送 123 只「Paulson Portfolio」清单；ACA 重叠分析发现 62 只为其既有持仓。
- 2007-01-10：Tourre 发送「Transaction Summary」，称 Paulson 为 Transaction Sponsor 并列 [0]%–[9]%「pre-committed first loss」层。
- 2007-01-14／01-16：ACA 邮件提及「Paulson's equity perspective」，并被转发予 Tourre。
- 2007-01-22：ACA 回复 86 个建议头寸（原 123 只中仅保留 55 只）。
- 2007-01-23：Tourre 写下「fabulous Fab」邮件。
- 2007-01-27／28：ACA 与 Paulson 代表在 Jackson Hole 会面并向 Tourre 汇报。
- 2007-01-29：Tourre 邮件以「Frankenstein」形容 ABX 指数（报道转引）。
- 2007-02-02：三方在 ACA 办公室开会；Tourre 席间发邮件称「this is surreal」；会后 ACA 发出 82 只一致清单＋21 只替换清单。
- 2007-02-05：Paulson 删去 8 只，称 92 只足够；ACA 内部邮件议及 Wells Fargo 交易被剔除。
- 2007-02-07：Tourre 内部邮件强调要用 ACA 的品牌帮助分销。
- 2007-02-11：相关性交易台负责人致 Tourre：「the cdo biz is dead we don't have a lot of time left.」
- 2007-02-12：ACA Commitments Committee 批准参选，备忘录称 Paulson 为「hedge fund equity investor」。
- 2007-02-15／02-19：首批营销材料经 GS&Co 内部送达并转发 IKB。
- 2007-02-26 前后：参考组合定稿为 90 只 RMBS；term sheet（9 页）与 flip book（65 页）定稿，均称组合「selected by ACA」。
- 2007-03-06：Tourre 致 IKB 销售代表邮件称「This is a portfolio selected by ACA…」；其内部表述为「selected by ACA/Paulson」。
- 2007-03-07：Tourre 邮件转述 Sparks「that business is totally dead…」。
- 2007-03-12：Goldman MCC 批准交易；备忘录明言 Goldman 在为 Paulson 执行买入保护的订单，并称预期赚 $15–20M。
- 2007-04-10：IKB 为 Loreley 载体买入 $150M 票据（A-1 $50M＋A-2 $100M）。
- 2007-04-26：AC1 关闭；178 页募集说明书定稿，全文未提 Paulson；Paulson 向 GS&Co 支付约 $15M。
- 2007-05-31 前后：ACA Capital 就 $909M 超级优先层卖出保护（约 50bp/年），ABN AMRO 居间（净约 17bp/年）。
- 2007-06-13：Tourre 邮件开玩笑称向机场遇到的「widows and orphans」卖出 abacus 债券。
- 2007 年 6 月：Goldman 全行次级净空头达峰值 $13.9B（PSI 口径）。
- 2007-07-27／29／30：IKB 流动性危机；BaFin 召集；KfW 于 07-30 承担 Rhineland 流动性义务并设立风险屏障；IKB 首席执行官离职。
- 2007-10-24：参考组合 83% 已被降级、17% 负面观察；A-1／A-2 票据近乎一文不值，IKB $150M 几乎全损。
- 2007 年末：ABN AMRO 被 RBS 参与的财团收购。
- 2007-12-19：S&P 将 ACA FG 自 'A' 降至 'CCC'；ACA 与交易对手达成 forbearance 协议。
- 2008-01-29：参考组合 99% 已被降级。
- 2008 年初：ACA Capital 整体和解，解除约 $69B 名义 CDS（起诉书口径），转入 runoff。
- 2008-08-07：RBS 向 GS&Co 支付 $840,909,090 解除 ABN 的超级优先层头寸，大部分随后转付 Paulson。
- 2008-08-08：ACA FG 重组协议获马里兰州保险管理局批准：对手方终止全部 CDS，换取现金＋$1B surplus notes（95% 归对手方）；ACA FG 转入 runoff，母公司改名 Manifold Capital。
- 2009-09-28／29：SEC 向 Tourre 发出 Wells 预告与 Wells Notice（FSA 文件）。
- 2010-04-16：SEC 起诉 GS&Co 与 Tourre（10 Civ. 3229）。
- 2010-04-24：Goldman 公开高管邮件集与 Tourre 私人邮件集。
- 2010-04-27：PSI 就 Goldman 举行听证，Blankfein 与 Tourre 作证。
- 2010-07-15：SEC 宣布 Goldman $550M 和解；同日 NYT 公布分配明细（IKB $150M／RBS $100M／国库 $300M）。
- 2010-07-19：Tourre 提交答辩否认指控。
- 2010-07-20：法院作出批准 Goldman 和解的最终判决（FSA 文件）。
- 2010-09-09：FSA 对 Goldman Sachs International 罚款 £17.5M（未通报 Wells Notice）。
- 2011-04-13：PSI 报告发布；Levin 表示建议将 Goldman 高管证词转介 DOJ。
- 2011-06-10：Jones 法官就 Tourre 驳回动议部分准许（*Morrison* 驳回涉 IKB 票据的 10(b）请求）。
- 2012-10-03／11-19：案件移交 Forrest 法官；SEC 的 Rule 54(b）动议被驳回。
- 2013-07-15：Tourre 审判开庭。
- 2013-07-17 前后：Pellegrini 出庭，称曾向 ACA 表明 Paulson 做空。
- 2013-07-23：Schwartz 出庭，称 ACA 相信 Paulson 是股权投资者、若知其做空不会推进交易。
- 2013-07-24／25：Tourre 本人出庭作证。
- 2013-08-01：陪审团裁决：七项请求六项有责；Rule 10b-5(b）一项无责。
- 2014-01-07：Forrest 法官驳回 Tourre 的审后动议。
- 2014-03-12：救济意见：罚款 $650,000＋吐赃 $175,463＋判决前利息；禁止 Goldman 代付罚款；不发禁令。
- 2014-05-27／06：Tourre 宣布不上诉（NYT）；其自述于 6 月作出决定并已全额支付约 $850,000。
