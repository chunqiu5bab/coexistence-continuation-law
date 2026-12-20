# 案例 021 事实表：Space Shuttle Challenger 灾难（STS-51-L，1986 年 1 月 28 日）

> 用途：供《共生续存法则》案例分析使用的事实底稿。本表只记事实，不作伦理判断。
> 规则：每条附来源 URL；数字分歧双列并标注；争议说法标注「有争议」；引文优先取 Rogers Commission 报告／证词原文；未能核实者列入文末清单，不猜测。
> 说明：Rogers Commission 全称 Presidential Commission on the Space Shuttle Challenger Accident，报告 Vol. I Ch. V（决策过程）与 Ch. VI（技术前史）为本表最主要一手来源，其 NASA 在线版 URL 为 https://www.nasa.gov/history/rogersrep/v1ch5.htm 与 https://www.nasa.gov/history/rogersrep/v1ch6.htm 。

## 一、技术前史

### 1.1 SRB 与 field joint 设计（Morton Thiokol）

- Morton Thiokol 于 1973 年 11 月 20 日获选设计、建造 Solid Rocket Booster（SRB）；Rogers Commission Ch. VI 记其设计主要基于 Air Force 的 Titan III，但有重大差别：Titan 接头靠绝缘层紧密贴合形成气密，O-ring 不承受燃烧压力的主冲击；Thiokol 设计中 O-ring 须承受燃烧压力，除绝缘 putty 外无其他气体屏障。来源：https://www.nasa.gov/history/rogersrep/v1ch6.htm
- 每台 SRM 由四个钢制壳段叠装，壳段间以 circumferential tang-and-clevis 接头连接；field joint（在 Kennedy 现场组装的接头）由 tang 插入 clevis、以 177 根 clevis pins 固定，每接头两道 Viton 橡胶 O-ring（primary 与 secondary），内侧填 zinc chromate putty（早期为 asbestos-filled putty）作热屏障。来源：https://egr.msu.edu/classes/ece390/goodman/ChallengerDisasterSynopsis.pdf ；另见 https://en.wikibooks.org/wiki/Professionalism/Roger_Boisjoly%2C_Morton_Thiokol%2C_and_NASA
- 原始提案为 face seal + bore seal 组合，后在生产前改为 double bore seal（两道 bore O-ring）；Rogers Ch. VI 记改动理由包括水平组装的公差问题与 tapered pins 可能弹出等。来源：https://www.nasa.gov/history/rogersrep/v1ch6.htm
- 设计原理为「pressure actuation」：点火压力推动 putty、压缩 putty 与 primary O-ring 之间的空气，把 O-ring 挤入 tang/clevis 间隙完成密封；若 actuation 延迟而间隙已张开，热气可 blow-by 并损伤或摧毁密封。来源：https://www.americaspace.com/2012/02/07/a-catastrophe-of-the-highest-order-the-tragic-legacy-of-roger-boisjoly/
- O-ring 尺寸说法分歧：一说横截面直径 0.280 inch（7.1 mm）；另一教学材料说 0.250 inch。来源：https://www.deviantart.com/spacetelescope/art/Space-Shuttle-Challenger-disaster-987284476 （转述 Wikipedia）；https://www.academia.edu/3307504/Space_Shuttle_Challenger_Disaster 。本表不取舍，正式分析引用时应回 Rogers 报告图 14 原文核对。

### 1.2 Joint rotation：1977 年即已发现

- 1977 年 hydroburst test（以水加压至约 1,500 psi，约 1.5 倍点火压力）显示：与设计预期相反，点火加压的最初数毫秒内 tang 与内侧 clevis 互相张开而非合拢，降低 O-ring 压力，此现象称 joint rotation。Thiokol 结构主管 Arnold Thompson 证词：「We discovered that the joint was opening rather than closing as our original analysis had indicated, and in fact it was quite a bit. I think it was up to 52 one-thousandths of an inch at that time, to the primary O-ring.」来源：https://www.nasa.gov/history/rogersrep/v1ch6.htm
- Marshall 工程师 Leon Ray 1977 年 10 月 21 日报告称「no change」为 unacceptable 并建议 redesign；Marshall 首席工程师 Glenn Eudy 1977 年 9 月备忘录亦要求纠正设计。Thiokol 当时不认为 test 结果证明 joint rotation 会造成重大问题，未安排专门确认试验。来源：https://www.nasa.gov/history/rogersrep/v1ch6.htm
- Rogers Ch. VI 总评原话要点：问题始于 faulty design；NASA 与承包商管理层先是未认其为问题，继而未修复，最终将其当作 acceptable flight risk；双方都不断扩大被视为「acceptable」的损伤程度；任何时点管理层都未建议 redesign 或停飞待决。来源：https://www.nasa.gov/history/rogersrep/v1ch6.htm

### 1.3 O-ring erosion / blow-by 飞行史

- 首次飞行中 erosion：STS-2（1981 年 11 月）回收后发现 right SRB primary O-ring 受热气 erosion，深度一说 0.053 inch（right aft field joint，当时 field joint 最严重）；secondary seal 完好。该异常未在 STS-3 的 Level I Flight Readiness Review（1982 年 3 月 9 日）报告，亦未在 Marshall 问题追踪系统编号。来源：https://aitimeline.in/challenger-disaster-o-ring-warnings-timeline-17538/ ；https://www.americaspace.com/2018/01/29/missed-warnings-the-fatal-flaws-which-doomed-challenger-32-years-ago-part-1/
- 1977 年 9 月 hydroburst test 中接头密封曾泄漏（见 1.2），故「首次观察到问题」若计地面试验则为 1977 年；若计飞行中 erosion 则为 STS-2（1981）。两说并存系口径不同，非数字冲突。来源：https://www.academia.edu/3307504/Space_Shuttle_Challenger_Disaster
- STS-41-B（1984 年 2 月）：多个接头 primary O-ring erosion。此前 erosion/blow-by 仅见于 STS-2、STS-6 与一次 Thiokol 试验电机。来源：https://aitimeline.in/challenger-disaster-o-ring-warnings-timeline-17538/
- STS-51-C（1985 年 1 月 24 日，SRM-15）：此前最严重的 blow-by。两道 field joint primary O-ring erosion，两个 field joint 与两个 nozzle joint 的 primary O-ring 有 soot blow-by，且一只 field joint 的 secondary O-ring 首次出现热损伤。来源：https://www.academia.edu/3307504/Space_Shuttle_Challenger_Disaster
- STS-51-B（1985 年 4 月，SRM-16A nozzle joint）：primary O-ring 未密封，热气 erode 了 secondary O-ring。Boisjoly 1985 年 7 月 31 日备忘录即以此为触发（见 1.4）。其后对 51-F 及后续飞行施加 launch constraint（见 1.6）。来源：https://www.nasa.gov/history/rogersrep/v1ch5.htm ；https://www.americaspace.com/2014/01/26/missed-warnings-the-fatal-flaws-which-doomed-challenger-part-2/

### 1.4 「53 °F」的来源与口径分歧

- 任务简报称 51-C 为「此前最冷发射 53 °F」。核查：53 °F 在 Rogers 记录中是 Thiokol 计算的 **O-ring 温度**，非简单的发射时刻环境温度。McDonald 的 1986 年 1 月 27 日手写笔记（Rogers Vol. IV 收录）记：SRM-15「had the coldest O-rings of any of the flight motors」，建议发射须待 O-ring 温度达 53 °F 或以上，且该温度须按当地环境温度与风况计算。来源：https://www.nasa.gov/history/rogersrep/v4p740.htm
- 另一二手研究（Tufte 讲义转述）称 51-C 发射时环境温度为 66 °F，Boisjoly 计算 Viton O-ring 仅暖至 53 °F。来源：https://onlineethics.org/print/pdf/node/38206
- Rogers Ch. V 中 Mulloy 证词亦明确区分：53 °F 是 Thiokol 对 1985 年 1 月那次发射 O-ring 温度的专门计算，「It is not the bulk temperature of the propellant, nor is it the ambient temperature of the air.」来源：https://www.nasa.gov/history/rogersrep/v1ch5.htm
- 结论性事实标注：引用「53 °F」时应注明其为 O-ring 温度口径；把它直接写成「环境温度 53 °F」与部分来源冲突。

### 1.5 Boisjoly 1985 年 7 月 31 日备忘录

- 日期与编号：1985 年 7 月 31 日，Morton Thiokol Interoffice Memo 2870:FY86:073，TO: R. K. Lund（Vice President, Engineering），FROM: R. M. Boisjoly（Applied Mechanics），SUBJECT: “SRM O-Ring Erosion/Potential Failure Criticality”，由其主管 J. R. Kapp 会签。备忘录被其主管盖「COMPANY PRIVATE」，分发范围很小，直至 Boisjoly 于 1986 年 2 月 25 日向 Presidential Commission 宣读才公开。来源：https://onlineethics.org/print/pdf/node/42671
- 原文关键句（逐字）：
- “This letter is written to insure that management is fully aware of the seriousness of the current O-ring erosion problem in the SRM joints from an engineering standpoint.”
- “The mistakenly accepted position on the joint problem was to fly without fear of failure and to run a series of design evaluations which would ultimately lead to a solution or at least a significant reduction of the erosion problem.”
- “If the same scenario should occur in a field joint (and it could), then it is a jump ball as to the success or failure of the joint because the secondary O-ring cannot respond to the clevis opening rate and may not be capable of pressurization.”
- “The result would be a catastrophe of the highest order—loss of human life.”
- 结尾：“It is my honest and very real fear that if we do not take immediate action to dedicate a team to solve the problem, with the field joint having the number one priority, then we stand in jeopardy of losing a flight along with all the launch pad facilities.”
来源：https://onlineethics.org/print/pdf/node/42671 ；节录另见 https://www.transtutors.com/questions/nasa-and-the-space-shuttle-booster-rockets-morton-thiokol-inc-an-aerospace-company-m-1888049.htm
- 注意：该备忘录本身未提温度效应；其警告对象是 erosion／secondary O-ring 失效机理本身。二手评述亦指出这一点。来源：https://www.slideshare.net/slideshow/the-challenger-disaster-a-casestudy-in-engineering-ethicsdocx-255503184/255503184
- 相关前件：1985 年 7 月 22 日 Boisjoly 另有一份文字，称若不及时解决，NASA 可能把电机合同转给竞争者，或发生飞行失败。来源：https://aitimeline.in/challenger-disaster-o-ring-warnings-timeline-17538/
- 1985 年 10 月：Robert Ebeling 写过题为 “Help!” 的备忘录表达对低温与 O-ring 的担忧（此为二手转述，原文未在本轮核查中取得，标注为已报道未核原文）。来源：https://80sblog.all80s.co.uk/nasa-space-shuttle-disaster-1986/

### 1.6 1985 年 8 月 19 日 NASA HQ 简报与 task force

- 1985 年 8 月 19 日，Thiokol 与 Marshall 共同向 NASA Headquarters（Level I）简报 seal erosion 问题。结论双面并存：问题被定为 “critical”，但结论是只要每个接头以 200 psi 稳定压力做 leak check、无污染且满足 O-ring “squeeze” 要求，existing design 继续飞行是安全的（“it is safe to continue flying existing design”）。来源：https://aitimeline.in/challenger-disaster-o-ring-warnings-timeline-17538/ ；https://www.americaspace.com/2014/01/26/missed-warnings-the-fatal-flaws-which-doomed-challenger-part-2/
- Allan McDonald 自述其 8 月 19 日 presentation 的一页结论称：“the lack of a good secondary seal in the field-joint is most critical, and ways to reduce joint rotation should be incorporated as soon as possible to reduce criticality”；另一结论页称 primary O-ring 不应 erode through，但若因 erosion 或未就位而泄漏，secondary seal 可能无法密封电机。此为当事人专著的转述，非 Rogers 原文，标注为 McDonald 记述。来源：https://challenger-o-ring.com/truth_lies_and%20_orings.php
- 1985 年 8 月 20 日，Lund 宣布成立 Thiokol O-ring task force（Seal Erosion Task Team）；团队仅约 8–10 人。Boisjoly 1985 年 10 月 4 日活动报告称团队受管理层阻挠：“Even NASA perceives that the team is being blocked in its engineering efforts to accomplish its task.” 来源：https://www.americaspace.com/2014/01/26/missed-warnings-the-fatal-flaws-which-doomed-challenger-part-2/
- 1985 年 9 月 task force 曾建议在 field joint 引入 capture feature；据 McDonald 记述，Marshall 其后正式拒绝，理由是未证明可延长 SRB case joint 寿命且会增加成本。此为 McDonald 单方记述，标注为当事人记述。来源：https://challenger-o-ring.com/truth_lies_and%20_orings.php
- 该简报没有建议停飞，也没有建议设定温度下限；继续飞行的建议以 leak check 等程序条件为前提。来源同上 AmericaSpace Part 2。

### 1.7 Criticality 分类与 waiver 史

- 分类沿革：
- 一说：1980 年 9 月 15 日 SRB 接头列为 Criticality 1R（“R” 表示 secondary O-ring 提供冗余）。来源：https://www.yumpu.com/en/document/view/5101213/space-reporters-handbook-mission-supplement-cbs-news/119
- Rogers Ch. V 原文：「Since December, 1982, the O-rings had been designated a “Criticality 1” feature … a term denoting a failure point—without back-up—that could cause a loss of life or vehicle if the component fails.」来源：https://www.nasa.gov/history/rogersrep/v1ch5.htm
- 变更日期一说为 1982 年 12 月 17 日 Marshall 将 field joint seal 由 Criticality 1R 改为 Criticality 1；触发因素包括改用 non-asbestos putty，以及 1982 年 5 月试验使 Marshall 相信 secondary O-ring 在电机加压后不能起作用。来源：https://aitimeline.in/challenger-disaster-o-ring-warnings-timeline-17538/ ；https://www.yumpu.com/en/document/view/5101213/space-reporters-handbook-mission-supplement-cbs-news/119
- Waiver：1983 年 3 月 28 日，Associate Administrator（Space Flight, technical）L. Michael Weeks 签署 waiver，允许在接头问题未决下继续飞行；时间在 STS-6（1983 年 4 月 4 日）发射前不到一周。Weeks 称当时 booster 被认为是项目中「最不令人担心的东西之一」。来源：https://aitimeline.in/challenger-disaster-o-ring-warnings-timeline-17538/ ；https://www.yumpu.com/en/document/view/5101213/space-reporters-handbook-mission-supplement-cbs-news/119
- Launch constraint 与连续 waiver：1985 年 7 月（51-B nozzle joint secondary erosion 后），对 51-F 及后续飞行施加 launch constraint；该 constraint 由 Marshall 的 SRB Project Manager Lawrence B. Mulloy 施加并被其逐次 waive。Rogers Ch. V：「These constraints had been imposed and regularly waived by … Lawrence B. Mulloy」；且 constraint、其理由与 51-L 前六次连续 waiver，Level I 的 Jesse Moore、Level II 的 Arnold Aldrich 与 Kennedy 的 Gene Thomas 在 51-L Flight Readiness Review 时均不知情。来源：https://www.nasa.gov/history/rogersrep/v1ch5.htm
- 二手汇总称 Mulloy 连续签 waiver 六次（含 51-L 前的飞行序列）；Rogers 原文措辞为 “the six consecutive waivers prior to 51-L”。两处口径一致到「六次」，但是否含 51-L 本身表述不同，双列保留。来源：https://www.yumpu.com/en/document/view/5101213/space-reporters-handbook-mission-supplement-cbs-news/119 ；https://www.nasa.gov/history/rogersrep/v1ch5.htm

### 1.8 Diane Vaughan “normalization of deviance” 命题（学术分析，非 Rogers 结论）

- Diane Vaughan（社会学家，后任 Columbia University 教授）1996 年出版 *The Challenger Launch Decision: Risky Technology, Culture, and Deviance at NASA*（University of Chicago Press），基于 Rogers 记录、Commission 的 160 次访谈、她自己的访谈与约 122,000 页 NASA 记录，提出 “normalization of deviance”：组织成员在组织文化与规则内，逐步把偏离原安全预期的信号重新定义为可接受，偏离遂成为常规。来源：https://www.supersummary.com/the-challenger-launch-decision/summary/
- 其核心主张与流行叙事的差别：Vaughan 认为发射决定并非管理者明知违规、蓄意赌博（calculated deviance）；在 NASA 内部人看来，那些决定是 normative 的——遵循了既有程序与工作组文化。她另提两个配套概念：“culture of production”（成本／进度／安全权衡被常态化）与 “structural secrecy”（组织分工与层级阻碍信息跨组、向上流动）。来源：https://www.supersummary.com/the-challenger-launch-decision/summary/ ；https://study.sagepub.com/system/files/Vaughan,_Diane_-_The_Normalization_of_Deviance.pdf
- 其名言式概括（转引）：“No fundamental decision was made at NASA to do evil; rather, a series of seemingly harmless decisions were made that incrementally moved the space agency toward a catastrophic outcome” (1996, p. 410)；结论是「不是 deviance，而是 conformity」导致灾难。来源：https://study.sagepub.com/system/files/Vaughan,_Diane_-_The_Normalization_of_Deviance.pdf
- 与 Rogers Commission 记述的差别（须分开引用）：Rogers 报告把 1 月 27 日 teleconference 写成 flawed decision——决策者不知情、信息被 Marshall 项目层截留，并批评管理判断压过工程数据；Vaughan 则重新解释同一记录，强调违规行为在组织内部已被规则与先例「去违规化」，故参与者主观上并非在违规。书评界称其为对 Commission／国会／媒体通行解释的 “revisionist history”。来源：https://rmtrain.h-net.org/reviews/showrev.php?id=364 ；https://www.nasa.gov/history/rogersrep/v1ch5.htm
- 方法自述：Vaughan 称其方法为 “historical ethnography”／“an archaeological revisit”。来源：https://www.supersummary.com/the-challenger-launch-decision/summary/

## 二、发射前夜（1986 年 1 月 27 日）

### 2.1 Teleconference 的构成与时序

- 当日下午的触发：约 14:30 EST，Thiokol Wasatch 工厂的 Robert Ebeling 得知预报低温后启动内部讨论；McDonald 在 Kennedy 得知预报可能低至 18 °F，要求工程师准备低温对 booster 性能影响的 presentation。来源：https://www.nasa.gov/history/rogersrep/v1ch5.htm ；https://mobile.engineering.com/amp/170.html
- 正式 teleconference 为三方连线：Kennedy Space Center、Marshall Space Flight Center（Huntsville）与 Morton Thiokol Wasatch（Utah）。参与总人数一说 34 人（Wasatch 14、Marshall 15、Kennedy 5 的分项见一教学案例转述）。来源：https://www.slideshare.net/slideshow/whistleblowing-case-study-the-challenger-disaster-on-january-24-19pdf/257026137
- 开始时间分歧：原定 20:15 EST；Mulloy 证词称实际 20:45 开始；McDonald 证词称接近 21:00 开始。来源：https://www.nasa.gov/history/rogersrep/v1ch5.htm
- 主要参与者（Rogers Ch. V 证词可证）：
- Thiokol 工程师：Roger Boisjoly、Arnold Thompson、Robert Ebeling 等（负责 erosion/blow-by 史、低温 timing function、subscale test 的 charts 由各制作者本人讲）；
- Thiokol 管理层：Jerald (Jerry) Mason（Senior Vice President, Wasatch Operations）、Robert K. Lund（Vice President, Engineering）、Joe C. Kilminster（Vice President, Space Booster Programs）、Calvin Wiggins（Vice President / General Manager, Space Flight Division）、Allan J. McDonald（Director, SRM Project，在 Kennedy 一端）；
- NASA Marshall：Lawrence B. Mulloy（SRB Project Manager，在 Kennedy 一端）、George Hardy（Deputy Director, Science and Engineering，在 Marshall 一端）、Stanley Reinartz（Shuttle Projects Office manager）。
来源：https://www.nasa.gov/history/rogersrep/v1ch5.htm

### 2.2 工程建议：不低于 53 °F 不发射

- Lund 宣读 conclusions/recommendations chart：engineering 不建议在 O-ring 温度低于 53 °F 时发射。Boisjoly 证词原话：“The conclusion was we should not fly outside of our data base, which was 53 degrees.” McDonald 证词：“the engineering people would not recommend a launch below 53 degrees Fahrenheit. The basis for that recommendation was primarily our concern with the launch that had occurred about a year earlier, in January of 1985, I believe it was 51-C.” 来源：https://www.nasa.gov/history/rogersrep/v1ch5.htm
- McDonald 当晚手写笔记记 Thiokol 数据要点：低温使 O-ring timing function 变慢；最严重 blow-by 出现在 SRM-15（STS-51-C），O-ring 53 °F；建议「not to fly STS 51-L (SRM-25) until the temperature of the O-ring reached 53 degrees Fahrenheit … based upon local ambient temperature and wind conditions … basically made on our successful experience base」。来源：https://www.nasa.gov/history/rogersrep/v4p740.htm
- NASA 方的反驳要点（McDonald 笔记与 Rogers 记述）：SRM-22（STS-61-A，1985 年 10 月，75 °F）是第二严重 blow-by，故温度相关性被称 inconclusive；另有 static test motor DM-4 在更低温度（笔记记 36 °F）无 blow-by/erosion。Thiokol 回应：SRM-22 的 soot 远不如 SRM-15 黑、面积小。来源：https://www.nasa.gov/history/rogersrep/v4p740.htm
- 当晚预报的 SRM-25 O-ring 温度估计：一教学来源记 Kilminster 传真中承认 Challenger 的 O-ring 将比 51-C 那次低约 20 °F；McDonald 笔记中亦有相应计算（“SRM-25 O-rings will be 20°F colder than SRM-15 O-rings” 的转述）。来源：https://forum.nasaspaceflight.com/index.php?topic=28412.85;wap2 ；https://www.transtutors.com/questions/nasa-and-the-space-shuttle-booster-rockets-morton-thiokol-inc-an-aerospace-company-m-1888049.htm

### 2.3 三句被反复引用的话（逐字与出处、附当事人异议）

- Hardy “appalled”：Boisjoly 证词：Hardy 被问对 MTI 建议的看法时「said he was appalled at the MTI decision」；同时 Hardy 表示若承包商建议不发射，他不会违背承包商而发射。Lund 证词：“Mr. Mulloy said he did not accept that, and Mr. Hardy said he was appalled that we would make such a recommendation.” Mason 的 staff interview：“Hardy said that, ‘I'm appalled at your recommendation.’” Hardy 本人后称其原话是 “somewhat appalled”，且指的是另一语境（Rogers Ch. V 后段其本人证词转述）。三种措辞双列，语义一致（对不发射建议表示震惊），逐字形式以 Mason 转述的 “I'm appalled at your recommendation” 流传最广。来源：https://www.nasa.gov/history/rogersrep/v1ch5.htm
- Mulloy “next April”：流传逐字为 “My God, Thiokol, when do you want me to launch, next April?”。Mulloy 在 Commission 作证时承认见过该引文，但称其「out of context」，并称他不认为这些话经 teleconference 网络传到其他站点——只有 Kennedy 现场的人听到；其自述原意是：当时并无 joint temperature 的 Launch Commit Criteria，Thiokol 等于在发射前夜新设 LCC，若定 53 °F 下限「we may not be able to launch until next April. We need to consider this carefully before we jump to any conclusions.」故该句的「存在」有当事人部分确认，「是否在全网说出」与「语气性质」有争议，标注。来源：https://www.nasa.gov/history/rogersrep/v1ch5.htm
- Mason 对 Lund “management hat”：Boisjoly 证词逐字：“Mr. Mason said we have to make a management decision. He turned to Bob Lund and asked him to take off his engineering hat and put on his management hat.” Kilminster 亦证实此句（多个二手来源称 Boisjoly 与 Kilminster 均作此证词）。Mason 后解释其意为工程数据不足以定案、须由负责人作判断（二手转述）。来源：https://www.nasa.gov/history/rogersrep/v1ch5.htm ；https://maketecheasier.com/challenger-disaster-changed-nasa-dissent/

### 2.4 Off-line caucus：工程师在场，但最终投票只有四名管理者

- Kilminster 要求五分钟 off-line caucus（Lund 证词称提出者为 Kilminster；Boisjoly 称记不清谁提出）；teleconference 约 22:30 EST 休会，caucus 实际持续约 30 分钟。来源：https://www.nasa.gov/history/rogersrep/v1ch5.htm
- 工程师并非被逐出 caucus：Rogers 原文记「Approximately 10 engineers participated in the caucus, along with Mason, Kilminster, C. G. Wiggins … and Lund」，且 Thompson 与 Boisjoly 在 caucus 中「voiced very strong objections to launch」——Thompson 走到桌前用 pad 画图重述，Boisjoly 再度展示损伤照片，二人均在感到无人听取后停下。Boisjoly 证词：“There was never one comment in favor … of launching by any engineer or other nonmanagement person in the room before or after the caucus. I was not even asked to participate in giving any input to the final decision charts … I was never asked nor polled.” 来源：https://www.nasa.gov/history/rogersrep/v1ch5.htm
- 最终决定程序：Rogers 原文记 caucus 后「a final management review was conducted by Mason, Lund, Kilminster, and Wiggins」——即仅四名 senior managers 作最终 review／投票；一教学转述记四人中先三人赞成发射、Lund 犹豫，经 Mason「management hat」语后 Lund 转为赞成，结果 unanimous。工程师未被征询投票。准确表述应为：工程师在 caucus 现场并陈述反对，但被排除在最终管理层投票与最终 rationale chart 的制定之外；「工程师被赶出房间」之说与 Rogers 原文不符。来源：https://www.nasa.gov/history/rogersrep/v1ch5.htm ；https://pdhonline.com/courses/r143/Challenger.pdf
- 负担反转的当事人记述：Boisjoly 总结同事语：「This was a meeting where the determination was to launch, and it was up to us to prove beyond a shadow of a doubt that it was not safe to do so. This is in total reverse to what the position usually is…」Lund 亦向 Commission 承认当晚的思维模式变成「We had to prove to them that we weren't ready」。来源：https://www.nasa.gov/history/rogersrep/v1ch5.htm

### 2.5 反转后的传真与 McDonald 拒签

- 约 23:00 EST teleconference 恢复：Kilminster 宣读 launch rationale，称温度效应仍是 concern，但数据 “admittedly inconclusive”，并称此为 Morton Thiokol 的建议；Hardy 要求以 telefax 书面发送至 Kennedy 与 Marshall，传真约 23:45 发出（时间一说约 23:00 恢复、传真在会后不久；Rogers 图注收录传真件影印本）。来源：https://www.nasa.gov/history/rogersrep/v1ch5.htm ；https://aitimeline.in/challenger-disaster-o-ring-warnings-timeline-17538/
- McDonald 的位置与行动：McDonald 是 Thiokol 在 Kennedy 现场的高级代表（Director, SRM Project）。他在 caucus 期间在 Kennedy 一端继续与 Mulloy 争论，主张电机 qualification 温度问题，并说若出事「I wouldn't want to have to be the person to stand up in front of board of inquiry and say that I went ahead and told them to go ahead and fly this thing outside what the motor was qualified to.」来源：https://www.nasa.gov/history/rogersrep/v1ch5.htm
- 拒签：McDonald 拒绝签署 launch 授权／建议文件；其自述名言（回顾访谈）：“I did the smartest thing I ever did in my lifetime. I refused to sign it.” 文件改由 Kilminster 在 Utah 签署传真。注意 Mulloy 证词称 Kilminster 本来就签所有 flight readiness 文件、他不知 McDonald 被要求签署一事——「谁要求 McDonald 签」这一点当事人记述有出入，双列。来源：https://retroreport.org/transcript/transcript-lessons-from-the-challenger-disaster/ ；https://www.nasa.gov/history/rogersrep/v1ch5.htm ；https://en.wikipedia.org/wiki/Allan_J._McDonald

### 2.6 反转未上达 Level I / II：Rogers 的信息失败认定

- Rogers Ch. V 开篇认定逐字要点：“The decision to launch the Challenger was flawed. Those who made that decision were unaware of the recent history of problems concerning the O-rings and the joint and were unaware of the initial written recommendation of the contractor advising against the launch at temperatures below 53 degrees Fahrenheit and the continuing opposition of the engineers at Thiokol after the management reversed its position. … If the decisionmakers had known all of the facts, it is highly unlikely that they would have decided to launch 51-L on January 28, 1986.” 来源：https://www.nasa.gov/history/rogersrep/v1ch5.htm
- 具体链条：teleconference 后 Mulloy 致电 Level II 的 Arnold Aldrich（Mission Management Team 负责人）讨论发射决定与天气／回收区问题，但未提 O-ring 讨论；二人同意继续发射。Marshall 的 Stanley Reinartz 亦未向 Aldrich 或 Moore 报告 Thiokol 的反对（一批评性记述称 Reinartz 把 Thiokol 的关切视为已「resolved」的例行事项）。来源：https://en.wikipedia.org/wiki/Space_Shuttle_Challenger_Disaster ；https://search.opinionarchives.com/Summary/WM/V18I10P13-1.htm
- Level I 指 Jesse Moore（Associate Administrator for Space Flight）；当时 NASA Administrator James Beggs 自 1985 年 12 月起因与 NASA 无关的联邦起诉而休假，William R. Graham 以 Deputy Administrator 身份任 Acting Administrator（1985 年 12 月 4 日—1986 年 5 月 11 日）。Rogers 记录中无证据显示 Graham 被告知 teleconference 内容；Graham 是否应被传唤作证，事后有批评文章提出，但属批评意见而非 Rogers 认定。来源：https://www.nasa.gov/history/historic-personnel ；https://search.opinionarchives.com/Summary/WM/V18I10P13-1.htm
- 同样未上达的还有 Rockwell 的冰情关切的强度：Rogers 开篇并列认定，决策者亦未清楚理解 Rockwell 认为因发射台结冰而发射不安全。来源：https://www.nasa.gov/history/rogersrep/v1ch5.htm

## 三、决策链与压力背景

### 3.1 该周发射推迟史

- 原定发射日沿革：任务原计划 1 月 22 日下午；因前一任务（STS-61-C Columbia）回收推迟两日，加上 Senegal 紧急着陆场坏天气与 Morocco 备降场问题，推至 1 月 26 日（周日）。来源：https://weather.com/science/space/news/space-shuttle-challenger-weather-role
- 1 月 26 日：Air Force 气象预报悲观，管理层提前一晚决定推迟；次日（周一）早晨实际天气却很好，Launch Director Gene Thomas 留下「Sunday morning, the weather was perfect. We got a bad report.」之语。来源：https://weather.com/science/space/news/space-shuttle-challenger-weather-role
- 1 月 27 日（周一，预定 9:37 发射）：机组已进舱；先出现 hatch「door ajar」信号，关舱后关闭 hatch 的工具／外侧 handle 卡住——一说螺丝冻住／损坏，地面人员用 screwdriver、钻与 hacksaw 处理逾两小时；其间 Shuttle Landing Facility 侧风超过 Return-To-Launch-Site 限制；12:35 宣布 scrub，改至 1 月 28 日 9:38。机组在舱内等待约五小时的说法见一二手叙述。来源：https://arcfieldweather.com/blog/2020/1/28/1035-am-weather-and-the-shuttle-challenger-disaster-on-january-28-1986 ；https://Www.Grunge.com/1572184/challenger-disaster-timeline-explained/
- 1 月 28 日晨：因发射台结冰，发射由 9:38 推迟至 11:38，以待阳光融冰并做最后一次 ice inspection（T-20 分钟完成）。来源：https://weather.com/science/space/news/space-shuttle-challenger-weather-role

### 3.2 发射时温度与结冰（数字分开列）

- 发射时刻环境温度：36 °F（约 2 °C），测于发射台 1,000 英尺外近地面气象塔；比此前任何一次发射低 15 °F。Rogers 报告原文（转述）：“The ambient temperature at time of launch was 36 degrees Fahrenheit, or 15 degrees lower than the next coldest previous launch.” 来源：https://mail.oringsusa.com/o/261-2/ ；https://arcfieldweather.com/blog/2016/1/27/1000-am-weather-and-the-shuttle-challenger-disaster-thirty-years-ago
- 夜间预报与实况：1 月 27 日夜预报黎明前最低约 22 °F（预报区间在各来源记为 18–26 °F 不等，双列）；Melbourne, Florida 当夜录得 26 °F 的破纪录低温。Ebeling 当日下午得知的预报为 overnight 低至 18 °F、6 时约 22 °F、9:38 发射时约 26 °F。来源：https://arcfieldweather.com/blog/2016/1/27/1000-am-weather-and-the-shuttle-challenger-disaster-thirty-years-ago ；https://aitimeline.in/challenger-disaster-o-ring-warnings-timeline-17538/
- 失效接头处的估计温度：right aft field joint 圆周 300° 位置估计 28 °F ± 5 °F，为接头最冷点；朝阳一侧约 50 °F。另有二手记述称 Ice Team 夜间量得 left SRB 25 °F、right SRB 8 °F，该组数字仅见于二手转述且注明当时只作工程数据、未报告（因 SRB 温度不在 Launch Commit Criteria 内），与 Rogers 的 28±5 °F 估计口径不同，双列且后者标注未核 Rogers 原文。来源：https://mail.oringsusa.com/o/261-2/ ；https://www.deviantart.com/spacetelescope/art/Space-Shuttle-Challenger-disaster-987284476
- 结冰经过：夜间多个水系统为防冻保持微开流动，drain 冻结溢流，阵风把水吹散至台架结构形成冰；Ice Team 于 01:35、08:44 等时点多次检查。来源：https://mail.oringsusa.com/o/261-2/
- Rockwell（orbiter 制造商）的冰情异议：Rockwell 人员认为冰在发射时被震落可能损伤 orbiter 热防护或被吸入发动机，其 Downey 团队认为不可支持发射（“Rockwell cannot assure that it is safe to fly” 的记述见 Rockwell 副总裁 Robert Glaysher 证词转述）；Aldrich 咨询 Kennedy 与 Johnson 工程师后得到冰不威胁安全的意见，决定推迟一小时待融冰后发射。此异议的传达强度事后有争议（Aldrich 称若主承包商正式反对他不会批准）。来源：https://www.researchgate.net/publication/40955166_On_the_psychodynamics_of_organizational_disaster_The_case_of_the_space_shuttle_Challenger ；https://www.deviantart.com/spacetelescope/art/Space-Shuttle-Challenger-disaster-987284476

### 3.3 日程背景：flight rate 目标

- Rogers 认定的日程压力（数字双列）：
- Reagan Library 的 Commission 摘要：NASA 1985 年发表的预测为 1990 年达每年 24 次飞行；系统能力在 1985 年仅 9 次的速率下已吃紧，且有证据显示 NASA 完不成 1986 年排定的 15 次飞行。来源：https://www.reaganlibrary.gov/sites/default/files/2026-07/40-439-5730647-071-001-2026.pdf
- NASA Safety and Mission Assurance 的 Challenger 教学页：1986 年目标多达 15 次任务（含首次西海岸 Vandenberg 发射）；24 次／年（每月两次）的目标被指 overly ambitious。来源：https://sma.nasa.gov/sma-disciplines/accllp/challenger
- 一二手教科书汇总的「formal schedule」序列为：1984 年 12 次、1985 年 14 次、1986 与 1987 年各 17 次、1988 年 24 次；实际完成为 1984 年 5 次、1985 年 8／9 次（来源间 8 与 9 并存，双列）。此序列与上两源的「1986 年 15 次」口径不同（排定数随时间修订），并列保留。来源：https://www.transtutors.com/questions/we-discussed-the-2003-columbia-shuttle-disaster-in-chapter-3-there-we-explored-reaso-2408767.htm
- STS-51-L 本身是 Shuttle 项目第 25 次飞行、Challenger 号第 10 次飞行。来源：https://en.wikipedia.org/wiki/STS-51-L

### 3.4 Teacher in Space 与 Christa McAuliffe

- Teacher in Space Project 由 President Reagan 于 1984 年 8 月 27 日宣布；逾 11,000 名教师申请；1985 年 7 月 19 日由 Vice President George H. W. Bush 宣布 New Hampshire Concord 高中社会科教师 Christa McAuliffe 入选，Barbara Morgan 为备份。McAuliffe 计划在轨进行实验并讲授两节课，任务受全国学校直播关注。来源：https://www.americaspace.com/2014/08/28/endearing-and-enthusiastic-30-years-since-nasas-teacher-in-space-program/ ；https://en.wikipedia.org/wiki/Christa_McAuliffe

### 3.5 「White House 为 State of the Union 施压」说

- 指控内容：灾后有 Democratic 政界人士称 White House 官员（包括 Chief of Staff Donald Regan 与 Communications Director Pat Buchanan）施压 NASA 在 1 月 28 日 State of the Union 演说前发射，因 Reagan 计划在演说中提及此次发射；更流行的版本称 Reagan 希望 McAuliffe 在国情咨文当晚自轨道连线。此流行版本无文件支持，见下。来源：https://en.wikipedia.org/wiki/Challenger_Disaster
- White House 1986 年 3 月公布的原定国情咨文讲稿显示：Reagan 原计划提及的是 Challenger 搭载的一项 X-ray 实验（由一位受邀出席演说的嘉宾设计），并未进一步讨论 Challenger 发射本身，更无 McAuliffe 连线安排的记载。2 月 4 日改期后的国情咨文把该实验改为 “launched and lost”，并提及遇难机组。来源：https://en.wikipedia.org/wiki/Challenger_Disaster
- 调查结论：White House 1986 年 4 月发布报告，结论为不存在 White House 为国情咨文而向 NASA 施压发射之事；Rogers Commission 亦调查此事而未发现 White House 就发射时间与 NASA 接触的证据。历史记者 Adam Higginbotham（2024 年 Challenger 专著作者）在 40 周年访谈中称该说为「thoroughly investigated」而不成立的 conspiracy theory。来源：https://en.wikipedia.org/wiki/Challenger_Disaster ；https://www.wnycstudios.org/podcasts/all-of-it/articles/marking-the-40th-anniversary-of-the-challenger-disaster
- 批评面双列：Richard Cook（NASA 预算分析师、whistleblower）批评 Rogers Commission 从未访谈任何 White House 人员，故其「无证据」结论的调查基础受质疑。此为批评者意见，与 Commission 结论并列，不取舍。来源：https://search.opinionarchives.com/Summary/WM/V18I10P13-1.htm
- 可与上述分开的事实：Rogers Commission 确实认定 NASA 自设的 flight rate 日程本身构成系统性压力环境（见 3.3），此认定不依赖 White House 施压说。来源：https://www.reaganlibrary.gov/sites/default/files/2026-07/40-439-5730647-071-001-2026.pdf

### 3.6 机组是否被告知 O-ring 关切

- 事实：七名机组成员从未被告知 Thiokol 工程师对 O-ring／低温的关切。证词报道转述：「The seven Challenger crew members were never told of the Thiokol engineers' concerns.」来源：https://multinationalmonitor.org/hyper/issues/1987/05/clark.html
- 相关事实：机组在发射晨简报中被告知发射台结冰情况，但未被告知温度对 O-ring 影响的关切。来源：https://Www.Grunge.com/197368/the-worst-part-of-the-space-shuttle-challenger-disaster-isnt-what-you-think/
- 更广口径：航天员群体此前亦从未被咨询或告知 O-ring seal 系统的危险；Rogers 九项建议之一即扩大航天员与工程师在发射批准中的角色（见第六节）。来源：https://www.encyclopedia.com/science/encyclopedias-almanacs-transcripts-and-maps/challenger-crew

## 四、事故与调查

### 4.1 解体时序（T+73 秒）

- 发射：1986 年 1 月 28 日 11:38:00 EST，Kennedy Space Center Launch Complex 39B。来源：https://mail.oringsusa.com/o/261-2/
- T+0.678 秒：发射台附近摄像机拍到 right SRB aft field joint 附近喷出「a strong puff of gray smoke」。来源：https://www.americaspace.com/2017/01/29/go-at-throttle-up-remembering-the-sacrifice-of-the-challenger-seven-part-2/
- 其后一段泄漏一度似被 aluminum oxide 沉积暂时封堵（此机理为事后分析记述）。约 T+58.788 秒，right SRB aft joint 附近出现第一帧 flickering flame，约半秒内成形为 well-defined plume；约 T+60 秒遥测显示左右 booster chamber pressure 出现差（右低约 11.8 psi）；约 T+64.66 秒火焰形状／颜色突变，显示已烧穿 External Tank 底部、与泄漏的 liquid hydrogen 混合。来源：https://www.americaspace.com/2017/01/29/go-at-throttle-up-remembering-the-sacrifice-of-the-challenger-seven-part-2/ ；https://www.theregister.com/offbeat/2026/01/28/challenger-at-40-the-disaster-that-changed-nasa/4402747
- 约 T+72 秒：连接 right SRB 与 External Tank 的 lower strut 失效，SRB 绕 upper strut 转动并撞向 tank；hydrogen tank 结构失效。T+73.124 秒（另一记述作约 73 秒）intertank／oxygen tank 破裂，大量氢氧混合燃烧形成火球；orbiter 在 Mach 1.92、约 46,000–48,000 英尺（高度数字双列）被气动力量撕毁。注意：通行技术记述称这不是 orbiter 本身的爆炸，而是 External Tank 结构失效后 orbiter 被气动力解体。来源：https://www.theregister.com/offbeat/2026/01/28/challenger-at-40-the-disaster-that-changed-nasa/4402747 ；https://www.thefreelibrary.com/The+Challenger+Launch+Decision%3A+Risky+Technology%2C+Culture%2C+and...-a020034968
- 两台 SRB 脱离后继续失控飞行，后由 range safety officer 遥控摧毁（T+ 约 110 秒的记述见二手大纲）。来源：https://wiki.quanticle.net/Main/TheChallengerLaunchDecisionOutline?action=source
- 机组名单（七人）：Commander Francis R. “Dick” Scobee；Pilot Michael J. Smith；Mission Specialists Ellison S. Onizuka、Judith A. Resnik、Ronald E. McNair；Payload Specialists Gregory B. Jarvis（Hughes Aircraft）与 S. Christa McAuliffe（Teacher in Space）。来源：https://en.wikipedia.org/wiki/STS-51-L ；https://spacenews.com/challenger-center-remembers-crew-on-32nd-anniversary-of-space-shuttle-tragedy/

### 4.2 机组死亡与可生存性（只记调查结论，避免细节渲染）

- Crew compartment 在解体中整体分离、保持结构完整，沿弹道弧线继续上升后坠海；回收分析显示其内部构件无热／火损伤证据，窗框等随舱回收。来源：https://forum.nasaspaceflight.com/index.php?topic=28412.180
- Joseph Kerwin（Johnson Space Center 生命科学主任）1986 年调查结论三点逐字转录：“The cause of death of the Challenger astronauts cannot be positively determined; The forces to which the crew were exposed during orbiter breakup were probably not sufficient to cause death or serious injury; and The crew possibly, but not certainly, lost consciousness in the seconds following orbiter breakup due to in-flight loss of crew module pressure.” 来源：https://forum.nasaspaceflight.com/index.php?topic=28412.180
- Personal Egress Air Packs（PEAPs）：回收发现 Smith、Onizuka、Resnik 三人的 PEAP 已启动，Scobee 的未启动，其余未寻回；1986 年 6 月 4 日调查认定 PEAP 启动非海面撞击所致。是否据此推断机组在坠落期间有意识，调查本身未下确定结论，Kerwin 结论以「possibly, but not certainly lost consciousness」为准。来源：https://forum.nasaspaceflight.com/index.php?topic=28412.180 ；https://contactproject.org/precognition-of-the-space-shuttle-challenger-disaster/
- 撞击参数：crew compartment 以约 200 mph 以上（约 207 mph 的估计见二手汇总）撞击海面，减速远超可生存限度（「well over 200 g」的估计见二手转述）；撞击本身不可生存，此点各源一致。Shuttle 按设计无 escape system。来源：https://en.wikipedia.org/wiki/Space_Shuttle_Challenger_disaster?oldid=1026159301 ；https://media.fandom.com/wiki/Space_Shuttle_Challenger_disaster
- Rogers Commission 报告正文对机组命运着墨极少；死亡原因的权威表述以 Kerwin 报告为准（上列三点），「机组在撞击前一直清醒」之类说法超出调查结论，标注为无结论事项。来源：https://forum.nasaspaceflight.com/index.php?topic=28412.180

### 4.3 Rogers Commission 的设立、构成与报告

- 设立：President Reagan 以 Executive Order 12546 于 1986 年 2 月 3 日设立，限期 120 天；主席 William P. Rogers（前 Secretary of State），副主席 Neil Armstrong，成员 13 人，包括 Sally Ride、Richard Feynman、Donald Kutyna、Chuck Yeager、David Acheson、Eugene Covert、Robert Hotz、Robert Rummel、Joseph Sutter、Arthur Walker、Albert Wheelon。来源：https://terriblyinteresting.com/feynman-ice-water-challenger-o-rings/ ；https://en.wikipedia.org/wiki/Space_Shuttle_Challenger_disaster?oldid=1026159301
- 报告日期分歧：报告本身日期为 1986 年 6 月 6 日，NASA 的教学 booklet 亦记「published and delivered to the President on June 6, 1986」；Wikipedia 及多家二手记为 6 月 9 日「released and submitted」。两种日期并存，引用时应注明口径（报告落款日 vs 公开发布日）。来源：https://ntrs.nasa.gov/api/citations/20040075650/downloads/20040075650.pdf?attachment=true ；https://en.wikipedia.org/wiki/Rogers_Commission_Report ；https://aitimeline.in/challenger-disaster-o-ring-warnings-timeline-17538/
- 报告篇幅一说 256 页（Vol. I）；另一旧版 Wikipedia 记 225 页，双列。来源：https://www.Encyclopedia.Com/science/encyclopedias-almanacs-transcripts-and-maps/challenger ；https://en.wikipedia.org/wiki/Rogers_Commission_Report?oldid=303669126
- 技术原因认定：right SRB 两段下段之间 joint 的压力密封失效——seals 被摧毁，热气泄漏；设计对温度等因素「unacceptably sensitive」（此措辞见时间线转述 Rogers 原文）。来源：https://en.wikibooks.org/wiki/Professionalism/Roger_Boisjoly%2C_Morton_Thiokol%2C_and_NASA ；https://aitimeline.in/challenger-disaster-o-ring-warnings-timeline-17538/
- 促成原因认定（Ch. V）：见 2.6 引文——决策有缺陷、决策者不知情、沟通失败使安全问题绕过 key Shuttle managers；Ch. VI 标题即 “An Accident Rooted in History”，认定 NASA 与 Thiokol 均未对设计缺陷作出充分回应（见 1.2）。来源：https://www.nasa.gov/history/rogersrep/v1ch5.htm ；https://www.nasa.gov/history/rogersrep/v1ch6.htm
- 温度—resiliency 的 Commission 试验结论：多项 O-ring 试验显示 resiliency 随温度下降而变差；其转述称在最小初始间隙的试验中，55 °F 以下不能稳定实现无 blow-by 的密封；报告另记压缩 O-ring 在 75 °F 的响应约为 30 °F 时的五倍（转述口径双列保留）。来源：https://terriblyinteresting.com/feynman-ice-water-challenger-o-rings/ ；https://en.wikibooks.org/wiki/Professionalism/Roger_Boisjoly%2C_Morton_Thiokol%2C_and_NASA

### 4.4 Feynman：冰水演示与 Appendix F

- 1986 年 2 月 11 日电视公开听证：Feynman 用 C-clamp 夹住一块 O-ring 橡胶材料、浸入冰水后展示其不回弹，并说（逐字转录）：“I discovered that when you put some pressure on it for a while and then undo it, it does not stretch back. It stays the same dimension. In other words, for a few seconds at least and more seconds than that, there is no resilience in this particular material when it is at a temperature of 32 degrees.” 来源：https://en.wikipedia.org/wiki/Rogers_Commission_Report?oldid=303669126 ；https://terriblyinteresting.com/feynman-ice-water-challenger-o-rings/
- 演示的线索来源（2012 年后才公开）：Commission 成员 Sally Ride 将一份记有温度与 O-ring resiliency 两列数据的 NASA 内部文件私下交给成员 Donald Kutyna；Kutyna 以修车时 carburetor O-ring 遇冷泄漏为引子，把问题转给 Feynman，全程未暴露 Ride；Kutyna 在 Ride 2012 年去世后才公开此事。Feynman 本人在其记述中称 Kutyna 的车库谈话给了他启发。来源：https://lithub.com/how-legendary-physicist-richard-feynman-helped-crack-the-case-on-the-challenger-disaster/ ；https://alchetron.com/Donald-J-Kutyna
- Sally Ride 的其他可证角色：她是 Commission 中质询 Criticality 1 问题的成员之一——一二手记述引其指出 Criticality 1 部件按规不得依赖 backup（“it is forbidden to rely on a backup for a ‘Criticality 1’ component”，转述）；Boisjoly 作证后在 Thiokol 被孤立时，Ride 是唯一公开拥抱以示支持的公众人物（Boisjoly 记述转引）。来源：https://80sblog.all80s.co.uk/nasa-space-shuttle-disaster-1986/ ；https://www.weeklywilson.com/sally-marlee-matlin-screen-at-sundance-2025/
- Appendix F：Feynman 的 “Personal Observations on the Reliability of the Shuttle” 以附录形式收入报告；他曾以拒绝在报告上签名／要求撤下签名相胁，要求附录不作修改地刊出（其致 Rogers 的 telegram 条件包括附录原文刊出）。附录记管理层与工程师对失败概率的估计相差悬殊（约 1 in 100,000 vs 约 1 in 100），结尾逐字：“For a successful technology, reality must take precedence over public relations, for nature cannot be fooled.” 来源：https://terriblyinteresting.com/feynman-ice-water-challenger-o-rings/ ；https://phys.libretexts.org/Bookshelves/Classical_Mechanics/Classical_Mechanics_(Dourmashkin)/12%3A_Momentum_and_the_Flow_of_Mass/12.01%3A_Introduction_to_Momentum_and_the_Flow_of_Mass
- Rogers 对 Feynman 的态度有轶事性记述（休会時对 Armstrong 说 “Feynman is becoming a real pain in the ass”），属 Feynman 本人记述系统的二手流传，标注为轶事。来源：https://validatedmind.substack.com/p/take-off-your-engineering-hat

### 4.5 NASA 事故初期的公开姿态

- Rogers 报告 Preface 原文：“For the first several days after the accident—possibly because of the trauma resulting from the accident—NASA appeared to be withholding information about the accident from the public. After the Commission began its work, and at its suggestion, NASA began releasing a great deal of information…” 来源：http://www.panix.com/%7Ekingdon/space/rogers1.html
- 当代与回顾报道称事故后 NASA 实施了被媒体称为 news “blackout”的信息管控、公开信息多靠泄漏；Commission 成员 David Acheson 后称 Rogers 调查花了两周才从 NASA 取得 timeline（对比 Columbia 时代一天）。此为报道与成员回顾口径，与上条 Rogers 原文并列。来源：https://premium.globalsecurity.org/org/news/2003/030209-shuttle02.htm ；https://educheer.top/term-paper/space-shuttle-challenger-explosion/
- 内部调查的转折点记述：McDonald 在 Commission 闭门听证中起身打断 NASA 官员证词、陈述 Thiokol 曾建议不发射并拒签，使调查焦点转向决策过程；此为 NPR／McDonald 记述系统的叙述。来源：https://www.whro.org/national-news/2021-03-07/remembering-allan-mcdonald-he-refused-to-approve-challenger-launch-exposed-cover-up

## 五、后果与追责

### 5.1 刑事追责：无

- 明确核查结论：无人因 Challenger 灾难被刑事起诉（“No one was ever criminally charged for the Challenger disaster”；“No criminal charges were ever filed”）。追责通过民事和解与组织改革进行。来源：https://legalclarity.org/was-anyone-charged-for-the-challenger-disaster/ ；http://theclassicmachines.com/2023/07/22/space-shuttle-chapter-3-the-challenger-disaster/
- 附带事实：Boisjoly 1987 年 1 月提起的民事诉讼中指控 Thiokol “criminal homicide”，其律师公开建议检察官考虑刑事追责；该指控是民事诉状中的主张，未导致任何刑事案件。其针对 Thiokol 与 NASA 的诉讼后被联邦法院驳回（1988 年 9 月一记述称两起索赔 30 亿美元的诉讼被驳回，系指 Boisjoly 诉讼）。来源：https://www.quora.com/Was-anyone-on-the-ground-harmed-when-either-of-the-space-shuttles-disintegrated （转录 1987 年 1 月报刊报道）；https://en.wikipedia.org/wiki/Space_Shuttle_Challenger

### 5.2 家属民事和解

- 四户联合和解：Scobee、Onizuka、McAuliffe、Jarvis 四家（四名配偶与六名子女）在未聘律师、仅靠 McAuliffe 丈夫 Steve 的律所合伙人非正式协助下，与联邦政府及 Morton Thiokol 谈判，1988 年 3 月经 Justice Department 文件公开：现金与年金合计 $7,735,000（通行约数作 $7.7 million），政府付 40%（$3,094,000），Thiokol 付 60%（$4,641,000）。Justice Department 当时称每户至少 $750,000。来源：https://legalclarity.org/was-anyone-charged-for-the-challenger-disaster/ ；https://en.wikipedia.org/wiki/Space_Shuttle_Challenger ；https://receivinghelpdesk.com/ask/who-were-christa-mcauliffe-parents （转述 DOJ 公布）
- $7.7M 是上述四户合计，并非七户总和，更非 McAuliffe 一户的数额；McAuliffe 家庭的单独数额未在公开文件逐户列明，本表未能核实（见文末清单）。另有二手称 McAuliffe 另有一份由卫星保险公司赠送的 $1 million 人寿保单，此为二手转述、未核一手，标注为已报道未核实。来源：https://receivinghelpdesk.com/ask/who-were-christa-mcauliffe-parents
- 其余三户分别和解：Resnik 家与 McNair 家分别与 Thiokol 和解（Resnik 之父称其与 Thiokol 的和解在 $2 million 与 $3.5 million 之间，政府未出资——此为家属自述数字，标注为 reported）；Pilot Michael Smith 遗孀 Jane Smith 起诉政府与 Thiokol，政府部分依 Feres doctrine（军职人员服役相关伤害不得诉联邦政府，Feres v. United States, 1950）被驳回，其后与 Thiokol 单独和解。来源：https://legalclarity.org/was-anyone-charged-for-the-challenger-disaster/

### 5.3 Thiokol 的合同后果

- 合同条款：NASA 与 Thiokol 的合同含条款——若失败导致 “loss of life or mission”，Thiokol 须放弃 $10 million incentive fee 并正式承担法律责任。事故后 Thiokol 同意 “voluntarily accept” $10 million 罚款，以换取不被迫承认 liability。来源：http://rc135.com/0008/SPACE_SH.HTM ；https://www.liquisearch.com/space_shuttle_challenger_disaster/nasa_response
- GAO 1988 年报告（NSIAD-88-203）核查口径：重组后合同（1988 年 5 月 9 日修改）估计成本由 $594.1 million 升至 $1,367 million（增加 $772.9 million，主要为 redesign 等工作）；Thiokol 自愿 $10 million fee reduction 的条件是 NASA 不同时正式认定承包商对事故负责／有责；重组后最高可得 fee 反由 $84.4 million 升至约 $86 million，其后估计将升至 $109.2 million。来源：https://www.gao.gov/assets/220/210361.pdf
- 二手财务汇总（标注为二手估算，非官方认定）：除 $4.641M 家属和解与 $10M incentive 返还外，有汇总称 Thiokol 另以成本价完成约 $409 million 工作（折合约 $41.7M 利润损失），并退出下一轮约 $1.5 billion SRB 合同竞争；其合计约 $209M 的估算恰与事故当日 Thiokol 市值跌幅相近。此组数字来自财经专栏的推算，引用时须标明为估算。来源：https://www.begintoinvest.com/stock-market-reaction-challenger/
- Thiokol 并未失去 SRM 合同本身：它继续承担 redesign 后的 SRM 生产（见 GAO 重组合同），此点与「被踢出项目」的流行印象不符。来源：https://www.gao.gov/assets/220/210361.pdf

### 5.4 人事变动（逐人核查；含对任务简报名单的纠正）

- NASA Administrator 线：Beggs 于 1985 年 12 月 4 日休假（与 NASA 无关的起诉）；Graham 任 Acting Administrator 至 1986 年 5 月 11 日，其后转任 Deputy Administrator 至 1986 年 10 月 1 日；James C. Fletcher 于 1986 年 5 月 12 日再度出任 Administrator，主持 return to flight。故 Graham 不是「因发射决定被撤职」，而是任期届满式交棒，标注以正流行叙事。来源：https://www.nasa.gov/history/historic-personnel
- Jesse Moore（Level I，Associate Administrator for Space Flight）：1986 年 1 月 23 日（发射前数日）已被任命转任 Johnson Space Center 主任；事故后由 Richard Truly 于 1986 年 2 月 20 日接任 Associate Administrator for Space Flight；Moore 在 JSC 任至 1986 年 10 月返回 Washington，其辞职日期一二手记为 1987 年 2 月 8 日，其后赴业界（Bell Aerospace）。「Moore 立即被撤」的说法不准确。来源：https://www.nasa.gov/history/SP-4219/Chapter15.html ；https://permanent.fdlp.gov/lps69814/lps69814/www.jsc.nasa.gov/history/suddenly_tomorrow/chapters/Chpt16.pdf ；https://forum.nasaspaceflight.com/index.php?topic=28412.165;wap2
- Arnold Aldrich（Level II，NSTS Program Manager）：未被撤职；被提升／转任为整个 Space Shuttle 系统的高级管理者、调往 Headquarters，但不再参与具体发射／着陆的关键决定；1986 年底重组中任 NSTS Director（Headquarters）。来源：https://forum.nasaspaceflight.com/index.php?topic=28412.165;wap2 ；https://permanent.fdlp.gov/websites/history.nasa.gov/SP-4012/vol5/vol_v_ch_2.pdf
- Marshall（Level III）——实际的人事落点集中于此：
- William Lucas（Marshall Center Director）：辞职于 1986 年 7 月 3 日获准，时在 Rogers 报告发表后数周；报告对其管理风格多有批评。
- Lawrence Mulloy（SRB Project Manager）：先被调任（Deputy Director of Science and Engineering），其后于 1986 年 7 月辞职。
- George Hardy（Marshall Deputy Director, Science and Engineering）：1986 年 5 月 2 日自愿离职（一说「left of his own free will」）。
- Stanley Reinartz（Shuttle Projects Office）：以健康理由申请调职。
来源（整组）：https://forum.nasaspaceflight.com/index.php?topic=28412.165;wap2
- Thiokol 管理层：Jerald Mason 获提前退休；Kilminster 被调往公司另一部门；Lund 被调任他职。来源：https://forum.nasaspaceflight.com/index.php?topic=28412.165;wap2
- 简报所列「Ullian」：本轮核查在 Rogers 记录、NASA 人事记述与主要二手叙述中均未找到名为 Ullian 的 Challenger 决策链人物或其去职记录（相近的真实人物是 Rockwell 一方的 Rocco Petrone 与 Robert Glaysher，处理的是冰情异议而非 O-ring）。此人列入文末「未能核实」清单，不臆测其身份。

### 5.5 Boisjoly 的后续

- 作证后处境：Boisjoly 与 McDonald 作证后被 Thiokol 撤出 SRB 调查／太空工作、被边缘化；Boisjoly 自述公司把他「cut off from space work」，同事孤立，公司内外均受敌意（包括其自述的路边逼车与邮箱死兔事件，属其个人记述）。他于 1986 年 7 月起长期病假，被诊断 PTSD；离职时点分歧：一记述称 Thiokol 于 1987 年 1 月终止其雇佣；其本人及多家讣闻记为 1987 年离开／退休。来源：https://www.parentadvocates.org/index.cfm?fuseaction=article&articleID=8258 ；https://palouseMindfulness.com/docs/ChallengerShuttle.pdf ；https://en.wikipedia.org/wiki/Roger_Boisjoly
- 诉讼：他提起针对 Thiokol 的诉讼与针对 NASA 的 $10 million Federal Tort Claims 索赔及 qui tam（False Claims）诉讼；Justice Department 拒绝加入 qui tam，诉讼被驳回（见 5.1）。来源：https://www.parentadvocates.org/index.cfm?fuseaction=article&articleID=8258 ；https://en.wikipedia.org/wiki/Space_Shuttle_Challenger
- 荣誉与讲学：1988 年获 American Association for the Advancement of Science 的 Award for Scientific Freedom and Responsibility（任务简报所称「1988 Ethics award」即此奖，正式名称如上）；1990 年另获 Cavallo Foundation 奖（一二手记述）。其后以 forensic engineer 执业，并在 400 多所大学与工程组织讲授伦理（讲学场次为其生平记述数字）。来源：https://en.wikipedia.org/wiki/Roger_Boisjoly ；https://palouseMindfulness.com/docs/ChallengerShuttle.pdf
- 逝世：2012 年 1 月 6 日在 Utah 州 Nephi 去世，73 岁，死因为结肠／肾／肝癌（诊断后不久）。2010 年 5 月 13 日他向 Chapman University 捐赠六箱个人文件。来源：https://en.wikipedia.org/wiki/Roger_Boisjoly

### 5.6 Ebeling 的后续与 2016 年 NPR 报道

- Robert (Bob) Ebeling 是 1986 年事发时率先向 McDonald 报警低温预报的人之一；此后 30 年自责未能阻止发射，长期抑郁并退休。1986 年他与 Boisjoly 曾是 NPR 最早详细报道的匿名消息源。来源：https://www.wamc.org/2016-03-22/challenger-engineer-who-warned-of-shuttle-disaster-dies?_amp=true
- 2016 年 1 月（30 周年），89 岁的 Ebeling 接受 NPR（Howard Berkes）实名访谈，逐字：“I think that was one of the mistakes God made. He shouldn't have picked me for that job.” 另有版本续句：“But next time I talk to him, I'm gonna ask him, ‘Why me. You picked a loser.’” 来源：https://www.wamc.org/2016-03-22/challenger-engineer-who-warned-of-shuttle-disaster-dies?_amp=true ；https://www.fellowshipofreason.com/newsletters/eudaimonist-12-2016.pdf
- 报道后数百名听众致信致电安慰；来信者包括当年的 George Hardy（写道决定是 NASA 与 Thiokol 多人的 collective decision，Ebeling 不应自责）与 Robert Lund。其家人称他临终前获得释然。来源：https://silvermanleadership.com/tribute-robert-ebeling-engineer-faced-brutal-facts-reality-warning-challenger-disaster/ ；https://gephardtdaily.com/local/bob-ebeling-brigham-city-man-tried-warn-nasa-challenger-disaster-dies/
- 逝世：2016 年 3 月 21 日在 Utah 州 Brigham City 去世，89 岁，长期患病。来源：https://www.wamc.org/2016-03-22/challenger-engineer-who-warned-of-shuttle-disaster-dies?_amp=true

### 5.7 McDonald 的后续与专著

- 作证后 McDonald 被 Thiokol 实质降职（调回 Utah 给「non-job」）；Boisjoly 向 Commission 报告此事后，国会众议员 Edward Markey 等提出联合决议，威胁禁止 Thiokol 取得联邦合同，除非撤销对 McDonald 等人的处分；Thiokol 遂让步，McDonald 被提升为 Vice President 并主持 SRB 接头 redesign。Mississippi State 大学记述称他为「美国历史上唯一因国会行动而复职的人」（校方讲稿措辞，标注为该校记述）。来源：https://www.whro.org/national-news/2021-03-07/remembering-allan-mcdonald-he-refused-to-approve-challenger-launch-exposed-cover-up ；https://www.newsarchive.msstate.edu/newsroom/article/2017/04/space-shuttle-engineer-encourages-strong-ethics-sound-decision-making
- 他在 Thiokol 工作至 2001 年退休（42 年）；2009 年与 James R. Hansen 合著 *Truth, Lies, and O-Rings: Inside the Space Shuttle Challenger Disaster*（University Press of Florida，ISBN 978-0-8130-3326-6），基于其约 1,400 页手写笔记。来源：https://en.wikipedia.org/wiki/Allan_J._McDonald ；https://honoraryunsubscribe.com/allan-mcdonald/
- 逝世：2021 年 3 月 6 日因跌倒致头部受伤去世，83 岁。来源：https://honoraryunsubscribe.com/allan-mcdonald/

## 六、改革与长尾

### 6.1 Rogers 九项建议（逐项）

- 建议清单（以 Rogers 报告 Chapter “Recommendations” 的通行编号）：
- I. Design（接头与密封 redesign）+ Independent Oversight（由 National Research Council 组建独立设计监督组）；
- II. Shuttle Management Structure、Astronauts in Management、Shuttle Safety Panel；
- III. Criticality Review and Hazard Analysis（复查全部 Criticality 1/1R/2/2R 条目）；
- IV. Safety Organization（新设 Office of Safety, Reliability and Quality Assurance，由向 Administrator 直接汇报的 Associate Administrator 主持，独立于项目）；
- V. Improved Communications（包括 launch constraint 的施加／解除须有政策、Flight Readiness Review 与 Mission Management Team 会议须记录、机组指挥官或代表出席 readiness review 等）；
- VI. Landing Safety；
- VII. Launch Abort and Crew Escape；
- VIII. Flight Rate（飞行速率须与资源相称）；
- IX. Maintenance Safeguards。
来源：https://www.questionai.com/knowledge/kKcrVHuedx-rogers-commission-report ；https://maketecheasier.com/challenger-disaster-changed-nasa-dissent/
- 执行机制：President Reagan 要求 NASA 在 30 天内报告实施方案；报告另要求一年后（1987 年 6 月）向总统提交实施进度报告，该报告已如期提交。来源：https://docslib.org/download/8736920/space-shuttle-the-renewed-promise-institution-national-aeronautics-and-space-administration-washington-d-c
- 落实要点：新安全办公室首任负责人为 George Martin（原 Martin Marietta）；建议 VII 落实为受控滑翔时可用的 telescoping pole 逃逸系统等（非弹射座椅式全程逃逸）。来源：https://www.liquisearch.com/space_shuttle_challenger_disaster/nasa_response ；https://createdigital.org.au/challenger-disaster-known-vulnerability/
- 关于温度 Launch Commit Criteria：建议 V 本身未逐字设定数值温度下限；redesign 后项目对接头温度约束严格执行（二手记述称其后 87 次任务均严格执行温度约束且无低温接头异常——「87 次」为二手汇总数字，见 6.3）。

### 6.2 停飞 32 个月与 redesign 接头

- 停飞时长：1986 年 1 月 28 日至 1988 年 9 月 29 日，Shuttle 停飞 32 个月；return to flight 为 Discovery 执行 STS-26（1988 年 9 月 29 日 11:37 发射）。来源：https://www.nasa.gov/history/SP-4219/Chapter15.html ；https://newspaceeconomy.ca/2026/05/31/how-have-space-accidents-shaped-spacecraft-design-and-operations/
- Redesigned joint（RSRM）的构成：capture feature（tang 上的金属唇，机械限制 joint rotation，二手记述称可把 rotation 潜力降至事故时的约 15%）；第三道 O-ring；以 bonded insulation／J-seal 取代原 putty 的部分功能（各来源表述略异）；更长的 pins；接头 heaters 使密封保持温暖（一二手记述称维持 24 °C 以上／约 75 °F 的口径并存，双列）。来源：https://maketecheasier.com/challenger-disaster-changed-nasa-dissent/ ；https://tech.webnet17.com/how-the-challenger-o-ring-failure-led-to-disaster-and-what-we-learned/ ；https://forum.nasaspaceflight.com/index.php?topic=28914.80
- 测试：redesign 经一系列全尺寸 static firings 认证，其中一次刻意在 25 °F 条件下进行（MakeTechEasier 记述）；RSRM 首次试车日期一说 1987 年 8 月 30 日（Wikipedia 转述），另一当时广播记述称首次全尺寸 redesign 试车在 1987 年 8 月 27 日进行，双列。来源：https://maketecheasier.com/challenger-disaster-changed-nasa-dissent/ ；https://www.deviantart.com/spacetelescope/art/Space-Shuttle-Challenger-disaster-987284476 ；https://forum.nasaspaceflight.com/index.php?topic=28914.80

### 6.3 Redesign 后的飞行史

- Redesigned SRM 自 STS-26 起用于其后全部 Shuttle 飞行直至 2011 年项目退役，未再发生 field joint O-ring 失效事故；一二手汇总称其后 87 次任务无接头异常（「87」与「其后全部任务」口径并存：1988–2011 共飞行 110 次量级，故 87 之数可能为某一统计时点，引用时标注为二手汇总、未核 NASA 逐次清单）。来源：https://tech.webnet17.com/how-the-challenger-o-ring-failure-led-to-disaster-and-what-we-learned/

### 6.4 Columbia（2003）与 CAIB 的 Challenger 平行论（仅作背景，两源）

- Columbia Accident Investigation Board（CAIB，2003）结论名句：“In our view, the NASA organizational culture had as much to do with this accident as the foam.” CAIB 明确追问：Columbia 的文化模式哪些与 Challenger 后首次指认的相同、为何 17 年后仍在；其讨论直接使用 “normalization of deviance” 概念分析 foam shedding 被常态化的过程。来源：https://ccps.aiche.org/self-evaluation-tool-key-lessons-columbia-shuttle-disaster
- CAIB 的平行结构（二手概括）：两次事故都有被压低的工程师异议、日程压力与 deviance 常态化；一记述引 CAIB 立场为「the causes of the institutional failure responsible for Challenger have not been fixed」。Vaughan 本人曾任 CAIB 顾问／作证（多源记述，其证词并非一致受欢迎）。来源：https://tech.webnet17.com/how-nasa-changed-its-rules-for-engineering-dissent/ ；https://timobrien.substack.com/p/ai-go-fever-and-normalization-of

### 6.5 “Normalization of deviance” 在安全科学中的后世使用

- 该概念已成为安全科学／组织安全的标准分析工具，广泛用于航空、医疗与护理、流程工业等领域：护理学概念分析（Advances in Nursing Science, 2021）定义其为「在无负面结果的时期后，安全标准逐渐降低为新常态」，并指出其源于 NASA／Challenger 研究、在手术室等高风险医疗环境同样存在。来源：https://www.ovid.com/jnls/advancesinnursingscience/abstract/10.1097/ans.0000000000000356~normalization-of-deviance-concept-analysis
- 航空安全写作中，该词被用作「冒险做法因一直未出事而成为标准操作程序」的通称（如 2025 年一篇航空安全评论）。来源：https://www.jurisproexpertwitnessdirectory.com/files/articles/tombstonemethodologyandthenormalizationofdeviance_9442.pdf
- 概念归属的通行表述：由 Vaughan 在 1996 年 *The Challenger Launch Decision* 中提出／系统化；部分二手文献写作 “normalization of deviation”，以 Vaughan 本书用词 “deviance” 为准。来源：https://www.thieme-connect.com/products/ejournals/html/10.1055/s-0041-1741093

## 未能核实清单（could not verify）

1. 「Ullian」其人：任务简报人事名单中的 Ullian，在 Rogers 报告、NASA 人事页与主要二手叙述中均未查得对应人物、职务或去职记录；不臆测（可能与 Rockwell 冰情线人物或他案人物混淆）。
2. McAuliffe 家庭单独和解金额：公开文件只给出四户合计 $7,735,000 与「每户至少 $750,000」；逐户数字未公开，本轮未核得可靠逐户数。另「$1 million 赠送人寿保单」仅见二手转述，未核保单文件。
3. Resnik 家庭和解的确切金额：仅有其父自述区间 $2–3.5 million（与 Thiokol 部分），无官方文件核对；McNair、Smith 两家与 Thiokol 和解金额未公开核得。
4. Ice Team 夜间量得 right SRB 8 °F／left SRB 25 °F 一组数字：仅见二手转述，未在 Rogers 原文中定位到对应页；与 Rogers 的接头最冷点估计 28±5 °F 口径不同，暂列未核。
5. Rogers 报告 Vol. I 的确切页数（225 页 vs 256 页）与发布日（6 月 6 日 vs 6 月 9 日）：来源分歧已双列，未回国家档案馆藏本核定。
6. Ebeling 1985 年 10 月 “Help!” 备忘录原文：多处二手提及，本轮未取得原文影印或 Rogers 卷册页码。
7. Thiokol「以成本价完成 $409 million 工作」「退出 $1.5 billion 合同竞争」两项：仅见财经专栏推算，GAO 报告未作此认定；GAO 可证者仅为 $10M fee reduction 的条件与重组合同金额变化。
8. 51-C 发射时刻环境温度的单一权威数字：二手在 53 °F（O-ring 温度口径）与 66 °F（环境口径）之间分歧；已按口径双列，未找到统一口径的一手气象记录页。
9. Mulloy「next April」一句是否经 teleconference 全网播出：Mulloy 本人证词称只有 Kennedy 现场听到、且属语境摘引；其他参与者的听取范围未逐人核对，列为有争议未定。
10. Boisjoly 离职的法律形式（被终止雇佣 vs 长期伤残假后离开）：来源记述不一（1987 年 1 月终止说与 1987 年离开说并存），未核其人事／诉讼文件原文。
11. Feynman 冰水演示所用 O-ring 材料的具体来源（取自 SRB seal 实物的一段）：各记述措辞不一，未核听证逐字记录中关于材料来源的完整问答。
12. Redesigned joint 其后「87 次任务无异常」的统计口径与截止时点：二手汇总与 1988–2011 总飞行次数不合，未核 NASA 逐次飞行异常清单。

---

*编制说明：本表引文优先顺序为 Rogers Commission 报告／证词（NASA 在线版）＞ GAO 等官方文件 ＞ 当事人专著与讣闻 ＞ 严肃二手叙述。标注「转述」「记述」「二手」者为低一档证据。流行叙事与一手记录冲突处，已在条内直接标注纠正。*
