# 案例 066 事实文件 — CrowdStrike Falcon 故障，2024-07-19

状态：案例 066（2026-11-29，Kaiyu 选定「Crowdstrike」）。事实底建于
2026-11-29 核实的备件 candidate-prep-crowdstrike-2026-11-29.md。
分歧双列、未核实照录；模型估计（Parametrix）永不作计数害。

## 范围说明

只锁 2024-07-19 这一次内容更新的推出链：模板不匹配、验证失效、
无分阶段推出、78 分钟窗口、逐机人工修复与各行业恢复时长。不扩及
CrowdStrike 的整体产品安全、不扩及内核访问的存废之争。医疗下游
延误的入账边界在本案定：中断层入账（取消/延误手术与程序有文书），
结局层不入账（患者级死亡/伤害无文书——未核实，非为零；见第八节）。
金额分三层入账：一手计数（Delta SEC 文件）、模型估计
（Parametrix）、二手估计（「逾 $10B」类）——只有第一层可作计数害。
Delta 案在 discovery、乘客案最高法院请愿待决（No. 26-355）——
判决可能在成案期间落地，个人/公司账按待决处理。

## 一、机制

**推出了什么。** 2024-07-19（周五）04:09 UTC，CrowdStrike 向运行
Falcon 传感器 7.11 及以上版本的 Windows 主机发布快速响应内容
（Rapid Response Content）更新（Channel File 291 中的新模板实例）。
缺陷于 05:27 UTC 撤销——78 分钟暴露窗口。窗口内在线并收到更新的
系统在范围内；Mac 与 Linux 主机不受影响 [S1][S2]。（Microsoft
博客作「July 18」——美国本地时间；UTC 时间戳为 7 月 19 日
04:09 [S3]。）

**缺陷（CrowdStrike 自家记述）。** 传感器 7.11（2024 年 2 月）引入
新的 IPC 模板类型（命名管道/进程间通信检测）。模板类型定义文件
声明 **21 个输入字段**，但传感器集成代码只向内容解释器供给
**20 个输入值**。不匹配存续数月，因为 7 月 19 日之前的每个模板
实例对第 21 字段都用通配符匹配准则，该字段从未被读取。7 月 19 日
两个新模板实例部署；其一首次对第 21 字段用非通配符准则。内容
验证器放行，因为它按声明的 21 字段验证。下一次 IPC 通知时，
内容解释器试图从 20 元素数组读第 21 个值——内核级代码的越界读
——在 `csagent.sys` 中产生 `PAGE_FAULT_IN_NONPAGED_AREA (50)`
错误检查 [S2]。传感器在启动早期加载，受影响机器每次重启再次
崩溃（启动循环），无法下载已撤销的文件；修复须人工干预（启动
至安全模式/WinRE，删除 `C-00000291*.sys`，常须 BitLocker 恢复
密钥）[S1][S2]。

**非网络攻击。** CrowdStrike（Kurtz，7 月 19 日；Meyers 证词）与
CISA 均称此非安全事件或网络攻击，而是缺陷内容更新 [S6]。所查
来源中无数据外泄指控。

**无分阶段推出。** 更新一次推至全部在线 Windows 传感器。Meyers
向小组委员会确认，本次事件中更新同时发给全部客户，流程其后已
改 [S6]。RCA 认定 6 以前瞻语气陈述原则：「Each Template
Instance should be deployed in a staged rollout」[S2]。**分歧：**
CEO George Kurtz 7 月 19 日对 CNBC 称软件更新「traditionally
goes out in a phased approach … it initially went out and we
started to see some issues and then pulled it back」（报道引语）。
RCA 与 Meyers 证词记当时快速响应内容无分阶段部署；两说并录
（见第七节）。

## 二、规模

Microsoft 估计（2024-07-20）：「We currently estimate that
CrowdStrike's update affected **8.5 million Windows devices, or
less than one percent of all Windows machines**. While the
percentage was small, the broad economic and societal impacts
reflect the use of CrowdStrike by enterprises that run many
critical services」[S3]。Microsoft 未说明此占装有 CrowdStrike 的
Windows 设备之比。所查来源中无竞争性一手计数；二手分析称该数
（建于崩溃遥测） plausibly 为下限——该推理为二手，照标。
CrowdStrike 的恢复指标：截至 2024-07-29 下午 5 时 PT，约 99% 的
Windows 传感器周环比在线，典型周环比方差约 1% [S2][S6]。

## 三、害的分布

### 3.1 航空（一手级计数）

- **全球，7 月 19 日：** Cirium 计 **5,078 班取消（占计划航班
  4.6%）**（至当晚）；FlightAware 计 5,168 班取消、45,812 班
  延误（同日）[S10]——双列。
- **全球，72 小时：** Cirium 计 **约 16,896 班取消**，占 411,009
  班计划客运航班（略逾 4%）[S10]。
- **Delta 航空（SEC 文件）：** 五日内约 **7,000 班取消**；9 月季
  直接收入影响估计 **$380 million**（退款与现金/SkyMiles 客户
  补偿）；非燃油成本影响 **$170 million**（客户报销、机组
  成本）；燃油成本因取消低 $50 million；运力增长受影响约
  1.5 个百分点 [S4]。2024 年第三季度业绩（2024-10-10）确认
  同数并增：营业利润率降 2.3 个百分点，EPS 降 45 美分 [S5]。
  Delta 称正向 CrowdStrike 与 Microsoft 追索「which total at
  least $500 million」[S4]。**受影响客户：1.3 million**（Delta
  诉状与同期报道 [S7]）对 **1.4 million**（Delta 10-Q/10-K
  摘要）——双列。Cirium（经报道）称 Delta 及其关联方占
  7 月 19–21 日全球取消的三分之二；Delta 恢复慢于 United/
  American（后者 7 月 19 日已恢复部分航班）[S10]。

### 3.2 医疗（中断有文书；结局无文书）

- 医院 7 月 19 日取消非紧急手术、程序与就诊（如 Mass General
  Brigham 当日取消全部计划非紧急手术/程序/医疗就诊；Banner
  Health 关闭非医院场所；德国北部医院取消周五择期手术；NHS
  England 报告多数全科诊所的预约与患者记录系统受影响）——
  同期报道（AP 与行业媒体）。
- 美国医院协会网络安全全国顾问（John Riggi）称中断「resulting
  in some clinical procedure delays, diversions or
  cancellations」，并有地方急救呼叫中心停摆的间接影响（AHA
  通告，经 HFMA/ACM 摘要）。
- **测得的持续时间（同行评议）：** Tully 等（JAMA Network Open,
  2025）扫描 2,232 家美国医院的 IP 空间与 Epic FHIR 端点：
  **759 家医院（34.0%）**显示可检出中断；1,098 项不同服务
  停摆，其中 **239 项（21.8%）为直接面向患者的服务**；多数
  服务**6 小时内**恢复（321 项，58.1%），**43 项服务（7.8%）
  停摆逾 48 小时**。作者注明网络测量为临床影响的替代指标
  [S9]。**CrowdStrike 争议该研究的方法**（经行业媒体声明：
  研究者未验证 Windows/CrowdStrike 的存在、未计同期 Azure
  中断）——双列。
- **患者级结局：** 所查来源中无归因于本次中断的死亡或伤害
  文书；Tully 等无法确认患者结局。按筛选注意事项，结局层面的
  健康害**未核实——不假设为零**（见第八节）。
- 至 7 月 22 日（周一），医院运营「largely reported as being
  back to normal」，有零星例外（HFMA）。

### 3.3 银行与金融（运营报道；损失仅模型）

- JPMorgan Chase、Nomura 与 Bank of America 员工周五部分时段
  无法登录；数千台 JPMorgan ATM 停摆，多数于周五晚前恢复
  （Bloomberg 报道）；伦敦证券交易所集团解决一问题（该问题曾
  使其停止经 RNS 发布新闻）；海通证券交易台停摆约三小时
  （报道）。
- 未见银行业一手计数损失数字。Parametrix 模型计银行直接损失
  约 **$1.15 billion**（《财富》500 强）[S11]——模型，作计数害
  标未核实。

### 3.4 应急服务（911）

- 多个州的 911 中心在 7 月 19 日凌晨受扰：阿拉斯加与俄亥俄
  系统局部完全停摆（警方公布备用号码）；Phoenix AZ 与
  Portland OR 调度离线/转人工（Portland 市长发布紧急声明；
  电话人工接听）；New Hampshire 调度员能看到来电但无法接听；
  Columbus OH 警方失去执法数据库与车牌读取器访问（CIS/
  MS-ISAC 案例研究；CNN 时间线）。
- 阿拉斯加州警与 Phoenix 警方报告 911 服务约于周五上午 9 时
  ET 恢复（CNN 时间线）——该等辖区为数小时量级。CIS 报告
  数州 24 小时内恢复核心运营，全部端点恢复达一周（如
  Oklahoma：首周末解决 819 台服务器与 10,000 个端点）。各
  辖区确切时长仅部分在案（见第八节）。

### 3.5 其他行业（备查）

广播公司停播（如 Sky News），超市/零售支付系统失效，交通
客户信息系统离线（NYC MTA、WMATA 延误），法院关闭或推迟
程序（同期报道）。7 月 18–19 日一并行的、独立的 Microsoft
Azure/Microsoft 365 问题使图景复杂化，为某些测量的混杂因素
（[S9] 争议中注明）。

## 四、持续时间汇总

- 缺陷内容在线：**78 分钟**（04:09–05:27 UTC，7 月 19 日）[S1]。
- 多数医院网络服务：**6 小时内**恢复；1,098 项测得服务中
  43 项 **>48 小时** [S9]。
- 911 中心：有时间线的辖区为数小时（阿拉斯加、Phoenix 当日
  上午恢复）；州核心运营约 24 小时，全部端点恢复达一周
  （CIS）。
- 银行：数小时（多数 JPMorgan ATM 于周五晚前恢复）。
- 航空：全球取消集中于 7 月 19–21 日；**Delta 五日**（7 月
  19–24 日），为离群者，源于初始系统故障后的机组与飞机错位
  级联 [S4][S5]。
- 全舰队：约 99% Windows 传感器于 **7 月 29 日**在线（十日）
  [S2]——长尾为逐机人工修复。

## 五、CrowdStrike 自家记述与整改（备查）

RCA（2024-08-06）六项认定，以 CrowdStrike 自家措辞 [S2]：

1. IPC 模板类型的字段数未在传感器编译时验证（声明 21 对供给
   20）。修复：编译时验证 2024-07-27 投产。
2. 内容解释器缺运行时数组边界检查。修复：边界检查 2024-07-25
   加入；经热修复回移植传感器 7.11+（2024-08-09 前普遍可用）；
   IPC 模板类型更正为供给 21 个输入。
3. 模板类型测试未覆盖非通配符匹配准则（12 个自动化测试用例
   全在字段 21 用通配符）。修复：每个字段的非通配符测试，
   全部模板类型。
4. 内容验证器含逻辑错误（按声明的 21 个输入验证）。修复：
   追加验证器检查（2024-08-19 前）；Channel 291 限字段 21
   通配符。
5. 模板实例验证未含在内容解释器内的测试。修复：每个新模板
   实例现均测试。
6. 模板实例应分阶段部署。修复：分阶段部署环，含金丝雀测试
   与烘焙时间；快速响应内容部署的**客户控制**（何处/何时）。

CrowdStrike 亦聘两家独立第三方软件安全厂商审查传感器代码与
端到端质量流程 [S2]。Meyers 证词（2024-09-24）增：道歉
（「we let our customers down」）；事件记为验证问题的
「perfect storm」；内容更新现按代码对待（与代码更新同等审查）；
部署为「concentric rings」，客户可选择加入/早期采用并可延迟；
内核访问以可见性之需辩护 [S6]。委员会原请 CEO George Kurtz
作证（7 月 22 日）；Meyers 代之作证（8 月 30 日宣布）[S6]。

CrowdStrike 自家事件成本（SEC 文件）：截至 2024-10-31 的季度
「July 19 Incident related costs, net」$33.9M，九个月 $39.1M
（8-K 业绩附件，经二手摘要）；截至 2026-04-30 事件相关计提
$17.103M（10-Q，经二手摘要）[S8]。此为 CrowdStrike 的成本，
非客户损失。

## 六、诉讼与监管记录

### 6.1 Delta v. CrowdStrike（进行中的案件）

- **2024-10-25** 起诉，佐治亚州 Fulton County 高等法院，No.
  24CV013621 [S7]。诉因含计算机侵入（O.C.G.A. §16-9-93)、
  动产侵入、违约、故意虚假陈述/遗漏欺诈、严格责任产品缺陷、
  重大过失、欺骗性与不公平商业行为、律师费、惩罚性赔偿。
  Delta 指控「over $500 million in out-of-pocket losses」加未来
  收入与声誉害，并称 CrowdStrike「forced untested and faulty
  updates to its customers」[S7]。
- CrowdStrike 同日在 N.D. Ga. 提起自家确认判决之诉（No.
  1:24-cv-04904)，称 Delta 自身响应与技术致恢复缓慢、其合同
  责任极小（报道：CrowdStrike 称责任低于 $10 million;MSA
  责任上限论点见于联邦诉状的二手摘要——合同文本本身未为本
  备件读取）。CrowdStrike 自愿撤回联邦之诉（通知 11 月 22 日，
  2024-11-25 终止）。
- **2025-05-16：** Kelly Lee Ellerbe 法官部分批准、部分驳回
  CrowdStrike 的驳回动议：重大过失、计算机侵入等诉因继续；
  欺诈诉因部分被裁（合同前陈述被合并条款阻挡，据该命令的
  二手摘要）；两项诉因（严格责任产品缺陷；FBPA）已由 Delta
  自愿撤回。
- **截至 2026 年 11 月状态：** discovery 进行中（CrowdStrike
  截至 2026-07-31 的季度 10-Q，2026-08-27 提交，据该文件的
  二手摘要）；无公开庭期；无和解；无判赔 [S8]。任何回收归
  Delta，不归旅客。

### 6.2 股东证券集体诉讼（已驳回）

- *Plymouth County Retirement Association v. CrowdStrike*,
  W.D. Tex. No. 24-00857，2024-07-30 起诉。指控：关于软件
  测试的虚假/误导陈述；股价 **12 日内跌 32%，市值蒸发约
  $25 billion**——诉状指控，非认定。集体期间 2023-11-29 至
  2024-07-29（其后合并诉状：2022-09-20 至 2024-07-30）。首席
  原告：纽约州共同退休基金（审计长 Thomas DiNapoli)，2024-10-30
  指定；合并诉状 2025-01-21 提交。
- **2026 年 1 月驳回**（Robert Pitman 法官：原告未 plausibly
  显示欺诈意图/scienter，据报道）；终局判决 2026-01-28 登记；
  无及时上诉 [S8]。

### 6.3 消费者/旅客集体诉讼（已驳回；调卷请愿待决）

- 拟议集体诉讼 2024-08-05 起诉（W.D. Tex.；过失、加州不正当
  竞争法），与 8 月 19 日之诉合并；合并诉状 2024-12-06 [S8]。
- 2025-06-18 驳回（《航空放松管制法》先占，据报道）；第五巡回
  2026-05-20 维持。旅客向美国最高法院请愿（*del Rio v.
  CrowdStrike*, No. 26-355）；法院要求 CrowdStrike 答复
  （2026-10-19）。**答复期限双列**：2026-11-18（一二手来源）
  对 2026-12-18（另一）——未对法院案卷核实。

### 6.4 监管

- **DOT 对 Delta 的调查**（非对 CrowdStrike）：2024 年 7 月在
  Buttigieg 部长任内开启，查 Delta 在其较慢恢复期间的旅客
  处置。**2026 年 6 月无罚关闭**（DOT 2026-06-15–16 确认；
  Reuters 报道关闭决定作于 2025 年 11 月）。DOT 所陈依据：
  旅客获及时退款、充分行李协助与残障旅客适当协助；事项以
  指示 Delta 改善客户服务协助（包括及时退款通知）关闭。
- **DOJ/SEC 对 CrowdStrike 的信息请求：** 首见于 CrowdStrike
  Form 10-Q（**2025-06-04** 提交）：请求「relating to the
  Company's recognition of revenue and reporting of ARR for
  transactions with certain customers, the July 19 Incident and
  related matters」；公司配合。该披露在截至 2026-06-04 提交的
  10-Q 的文件中重复 [S8]。所查来源中无执法行动。一二手来源
  称 DOJ 于 2026 年 7 月无指控关闭调查——**未核实**，且与
  持续披露相抵触；未经文件核查不采。
- **州检察长：** 所查来源中未见州 AG 就本次中断对 CrowdStrike
  的行动（记为「未找到」，非「不存在」）。
- CrowdStrike 文件亦披露其他政府当局的询问与部分客户及第三方
  的索赔/威胁诉讼，及对某些客户的不重大金额和解要约（以保险
  抵销）[S8]——索赔方与总额在所查摘要中未列项。

## 七、分歧（双列，归因）

1. **设备数。** Microsoft：850 万台 Windows 设备，全部 Windows
   机器 <1%（2024-07-20）[S3]。无竞争性一手计数。二手分析称
   850 万为下限（建于崩溃遥测；离线/启动循环机器或不上报）
   ——推理标二手。
2. **发布日期表述。** Microsoft 博客：「On July 18,
   CrowdStrike … released a software update」[S3] 对
   CrowdStrike 的 04:09 UTC 7 月 19 日 [S1]——时区表述，
   同一事件。
3. **7 月 19 日航班取消。** Cirium:5,078（占计划 4.6%）。
   FlightAware:5,168 班取消、45,812 班延误 [S10]。
4. **Delta 受影响客户。** 1.3 million（诉状 [S7] 与同期报道）
   对 1.4 million（Delta 10-Q/10-K 摘要）[S5]。
5. **Delta 损失数字。** $550M 毛额（收入 $380M＋成本 $170M,
   SEC [S4][S5]）对约 $500M 净额（减 $50M 燃油节省）对
   「at least $500 million」法律索赔口径 [S4] 对诉状「over
   $500 million in out-of-pocket losses」[S7]。CrowdStrike 称
   其合同责任低于 $10M（报道）。
6. **分阶段推出。** Kurtz（CNBC，7 月 19 日，报道引语）：更新
   「traditionally go out in a phased approach」。Meyers（证词）：
   本次事件更新同时发给全部客户；分阶段环为新流程 [S6]。
   RCA 认定 6：「Each Template Instance should be deployed in
   a staged rollout」[S2]。
7. **医疗测量。** Tully 等 [S9]:759/2,232 家医院受扰、239 项
   面向患者服务、多数 <6 小时、43 项服务 >48 小时；网络数据
   为临床影响的替代指标。CrowdStrike（经行业媒体声明）：拒绝
   该方法（「junk science」；未验证 Windows/CrowdStrike 存在；
   未计同期 Azure 中断）。
8. **股东 $25B。** 诉状指控（12 日跌 32% ≈ $25B 市值）——非
   认定；该诉已驳回（2026 年 1 月）[S8]。
9. **全球损失总额。** Parametrix 模型：$5.4B 直接损失，125 家
   《财富》500 强公司（除 Microsoft）（医疗 $1.94B、银行
   $1.15B、航空约 $0.86B；投保 $0.54–1.08B）[S11]。二手
   「全球」数字：「>$10 billion」/「tens of billions」(IATA
   背景注引「potentially tens of billions of dollars in
   damage」）——估计，非计数害。所查来源中唯一一手计数损失
   为 Delta 的 [S4][S5]。
10. **最高法院答复期限**（*del Rio*, No. 26-355):2026-11-18 对
    2026-12-18（二手来源）——未核实。
11. **二手摘要中的故障表述。** 部分二手记述将 CrowdStrike 联邦
    诉状转述为「传感器预期 20 字段、更新供给 21」，与 RCA
    表述倒置（模板类型*声明* 21；传感器代码*供给* 20）[S2]。
    以 RCA 为准；该转述记为二手。

## 八、未核实——未经进一步核查不得带入事实底

- Microsoft 850 万估计之外的真实全球设备数，及受影响的装有
  CrowdStrike 的 Windows 设备之比（Microsoft 未说明）。
- 患者级健康结局：所查来源中无死亡/伤害文书，Tully 等无法
  确认结局 [S9]。**健康害未核实，非为零。** 本案已定下游医疗
  延误的入账边界（中断层入账、结局层不入账），见范围说明。
- Delta SEC 数字之外的计数（审计）损失总额。Parametrix $5.4B
  为模型 [S11];「$10B+」全球数字为估计。银行业计数损失：
  未见。
- 各辖区 911 中断的确切时长（仅阿拉斯加/Phoenix 当日上午恢复
  与 CIS 州级摘要在案）。
- Delta–CrowdStrike 合同文本（责任上限/惩罚性排除）——仅见于
  二手摘要；入账任何上限数字前须读 MSA 附件。
- DOJ/SEC 询问的状态与结局；DOJ 于 2026 年 7 月关闭的二手
  说法未对文件核实。
- 州 AG 行动：所查来源中未见——证据缺席，非缺席之证。
- Delta 案庭期、和解或判决：截至 2026 年 11 月无（discovery
  进行中，据 [S8] 摘要）。
- No. 26-355 的最高法院案卷细节（答复期限；是否受理）。
- 是否有受影响客户遭受数据丢失/外泄：未见指控；事件非网络
  攻击 [S6]。记为「所查来源中无指控」。

## 九、决策时间线

- **2024 年 2 月**：传感器 7.11 发布，引入 IPC 模板类型——
  声明 21 字段、代码供给 20 的不匹配埋下；12 个自动化测试
  用例全在字段 21 用通配符。
- **2024-07-19 04:09 UTC**：快速响应内容更新（Channel File
  291 新模板实例）一次推至全部在线 Windows 传感器（7.11+)；
  一模板实例首次对字段 21 用非通配符准则，触发内核越界读与
  启动循环。
- **2024-07-19 05:27 UTC**：缺陷内容撤销（78 分钟窗口关闭）；
  已崩溃机器因启动循环无法自下载修复，须逐机人工干预。
- **2024-07-19（当日）**：Kurtz 对 CNBC 称更新「traditionally
  goes out in a phased approach」（报道引语）。
- **2024-07-20**：Microsoft 估计 850 万台设备受影响（<1%）。
- **2024-07-24**：CrowdStrike 初步事件后审查（PIR）发布；
  Parametrix 模型发布（$5.4B，模型）。
- **2024-07-25 / 07-27**：边界检查加入；编译时验证投产。
- **2024-07-29**：约 99% Windows 传感器周环比在线。
- **2024-08-06**：CrowdStrike 外部技术根因分析（RCA）发布，
  六项认定。
- **2024-08-08**：Delta Form 8-K 披露约 7,000 班取消、收入
  $380M＋成本 $170M、索赔至少 $500M。
- **2024-09-24**：Meyers 向众议院国土安全小组委员会作证
  （更新同时发给全部客户；分阶段环为新流程）。
- **2024-10-25**：Delta 起诉（Fulton County, No. 24CV013621);
  CrowdStrike 同日提起联邦确认判决之诉（其后自愿撤回）。
- **2025-05-16**：Delta 案驳回动议部分批准、部分驳回（重大
  过失、计算机侵入继续）。
- **2025-06-04**：CrowdStrike 10-Q 首度披露 DOJ/SEC 信息请求。
- **2025-06-18**：旅客集体诉讼驳回（第五巡回 2026-05-20
  维持；最高法院请愿 No. 26-355 待决）。
- **2026 年 1 月**：股东集体诉讼终局驳回（2026-01-28 登记）。
- **2026 年 6 月**：DOT 对 Delta 的调查无罚关闭。
- **2026-08-27**：CrowdStrike 10-Q（季度截至 2026-07-31）载
  Delta 案 discovery 进行中（据二手摘要）；DOJ/SEC 请求仍在
  披露。

## 来源索引

- [S1] CrowdStrike, "Falcon Content Update Preliminary Post
  Incident Report," 24 July 2024:
  https://www.crowdstrike.com/en-us/blog/falcon-content-update-preliminary-post-incident-report/
- [S2] CrowdStrike, "External Technical Root Cause Analysis —
  Channel File 291," 6 August 2024 (PDF):
  https://www.crowdstrike.com/wp-content/uploads/2024/08/Channel-File-291-Incident-Root-Cause-Analysis-08.06.2024.pdf
- [S3] Microsoft (David Weston), "Helping our customers through
  the CrowdStrike outage," 20 July 2024:
  https://blogs.microsoft.com/blog/2024/07/20/helping-our-customers-through-the-crowdstrike-outage/
- [S4] Delta Air Lines, Form 8-K (Item 7.01), 8 August 2024:
  https://www.sec.gov/Archives/edgar/data/27904/000168316824005369/delta_8k.htm
- [S5] Delta Air Lines, September Quarter 2024 Financial Results,
  10 October 2024:
  https://ir.delta.com/news/news-details/2024/Delta-Air-Lines-Announces-September-Quarter-2024-Financial-Results/default.aspx
- [S6] Adam Meyers, written testimony, House Homeland Security
  Subcommittee on Cybersecurity and Infrastructure Protection,
  24 September 2024:
  https://homeland.house.gov/wp-content/uploads/2024/09/2024-09-24-HRG-CIP-Testimony-Meyers.pdf
- [S7] Delta Air Lines, Inc. v. CrowdStrike, Inc., Complaint,
  Superior Court of Fulton County, Georgia, No. 24CV013621,
  filed 25 October 2024:
  https://johnbandler.com/wp-content/uploads/2024/12/2024-10-25-Complaint-Delta-v-CrowdStrike-GA-Fulton-Co.pdf
- [S8] CrowdStrike Holdings, SEC filings (10-K FY2025/FY2026;
  10-Q 2025-06-04, 2026-06-04, 2026-08-27), via SEC EDGAR
  (CIK 1535527)；诉讼状态摘要经 The Lawsuit Watch（2026-11-15
  更新）与 How It Unfolded 时间线（状态 2026-11-02）核对：
  https://thelawsuitwatch.org/data-privacy-tech/crowdstrike-outage-lawsuit ;
  https://howitunfolded.com/incidents/crowdstrike-outage-2024/
- [S9] Tully JL et al., "Patient Care Technology Disruptions
  Associated With the CrowdStrike Outage," JAMA Network Open.
  2025;8(7):e2530226:
  https://pmc.ncbi.nlm.nih.gov:443/articles/PMC12276631/
- [S10] Cirium, "The CrowdStrike Outage: What Does It Mean for
  Airlines?":
  https://www.cirium.com/thoughtcloud/crowdstrike-it-outage-what-does-it-mean-for-airline-industry/ ;
  IATA, "Global IT Outage" note (2024-07-26):
  https://www-ade.iata.org/contentassets/7eca924ee98c4b0c997cfb2f8d77b5c1/global-it-outage-20240726.pdf?csf=1&web=1&e=cXFyMd
- [S11] Parametrix Insurance, "CrowdStrike to Cost Fortune 500
  $5.4b," 24 July 2024 (model):
  https://www.cybersecuritydive.com/news/crowdstrike-outage-fortune-500-companies-losses/722396/
- CIS / MS-ISAC, "Monitoring and Support During the CrowdStrike
  Falcon Outage":
  https://www.cisecurity.org/insights/case-study/monitoring-and-support-during-the-crowdstrike-falcon-outage
- HFMA, "Massive CrowdStrike crash poses big issues for hospital
  and clinic operations":
  https://www.hfma.org/technology/cybersecurity/massive-crowdstrike-crash-poses-big-issues-for-hospital-and-healthcare-operations/
- DOT closure (June 2026): Travel Weekly
  https://www.travelweekly.com/Travel-News/Airline-News/DOT-ends-inquiry-of-CrowdStrike-crash-that-plagued-Delta
