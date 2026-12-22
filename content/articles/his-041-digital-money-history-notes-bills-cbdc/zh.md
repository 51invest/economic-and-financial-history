---
lang: zh-CN
title: 数字货币的历史回声：从票据到 CBDC
slug: digital-money-history-notes-bills-cbdc
summary: >-
  数字货币不是全新发明：票据、银行券、存款和信用卡都在做同一件事——把货币从实物变成可转让的记账债权。CBDC
  的差别在于发行人是央行、负债是央行负债，且可编程。
---


## 问题与范围

**数字货币**是以电子记账形式存在的货币债权。它不是“没有实物”的新事物：银行券是纸质的可转让债权，票据是信用的可转让凭证，存款是银行的记账负债，信用卡是支付指令的载体。

**CBDC** 是央行发行的数字形式负债，分为零售型（面向公众）和批发型（面向金融机构）。它与商业银行货币的关键区别是**发行人**：CBDC 是央行负债，存款是商业银行负债。

历史回声：从商票到银行券，再到存款和卡支付，货币演化一直在解决三个问题：**信任**、**结算速度**和**跨境可用性**。CBDC 只是把发行人和技术换成了央行和分布式账本[1][2]。

## 算例

假设一国 M2 为 100 亿元，其中现金 10 亿元、活期存款 40 亿元、定期和储蓄 50 亿元。若发行 5 亿元零售 CBDC，家庭把 5 亿元活期存款换成 CBDC，M2 总量不变，但负债结构变化：央行负债增加、商业银行负债减少。

若 CBDC 不计息，家庭可能只在支付时持有；若计息，可能大规模替代存款，影响银行资金来源。若 CBDC 可编程，可以用于定向补贴，但也带来隐私和监控问题。

CBDC 不改变货币总量，但改变货币结构、银行中介和支付格局。以上数字均为教学假设。

## 背景

票据和银行券在地中海和早期现代欧洲已承担跨地支付；1694 年英格兰银行把政府债务、银行券和贴现连成体系；19 世纪美国自由银行时代出现多种银行券；20 世纪信用卡和电子转账把支付指令数字化；2007 年肯尼亚 M-Pesa 让手机货币在缺乏网点的地方普及；2014 年后各国央行开始研究 CBDC。

## 原始材料与版本

材料包括英格兰银行和各国央行档案、银行券和票据样本、19 世纪美国银行法、信用卡网络规则、M-Pesa 交易数据，以及 BIS 的 CBDC 调查和各国央行白皮书（巴哈马 Sand Dollar、中国 e-CNY、东加勒比 DCash）。读 CBDC 白皮书要区分设计目标和营销语言：隐私、限额、计息和离线能力都是选择，不是技术必然。

## 变化与权衡

**权衡一：支付效率 vs 隐私。** CBDC 可以降低结算成本、提升普惠金融，但交易数据集中在央行或中介，隐私保护需要设计。

**权衡二：金融稳定 vs 脱媒。** 计息 CBDC 可能在压力下吸引存款外流，削弱银行；需要限额、不计息或分级设计。

**权衡三：跨境效率 vs 监管。** 多边 CBDC 可以降低跨境成本，但也带来资本流动、外汇管制和反洗钱挑战。

CBDC 不是“数字现金”那么简单；它是货币主权、银行结构和支付网络的重新设计[3][4]。

## 图表

<figure>
<svg role="img" aria-labelledby="fig-digital-money-history-notes-bills-cbdc-1-title fig-digital-money-history-notes-bills-cbdc-1-desc" viewBox="0 0 640 320" xmlns="http://www.w3.org/2000/svg">
<title id="fig-digital-money-history-notes-bills-cbdc-1-title">从票据到 CBDC</title>
<desc id="fig-digital-money-history-notes-bills-cbdc-1-desc">四步：票据、银行券、存款、CBDC。</desc>
<g fill="currentColor">
<text x="24" y="30" font-size="16" text-anchor="start">货币演化的回声</text>
<text x="24" y="54" font-size="11" text-anchor="start">票据、银行券、存款、CBDC 四步。</text>
<rect x="14" y="116" width="110" height="88" rx="10" fill="currentColor" opacity=".08" stroke="currentColor" stroke-width="1.2"/>
<text x="69" y="140" font-size="12" text-anchor="middle">票据</text>
<text x="69" y="184" font-size="12" text-anchor="middle" font-weight="700">信用</text>
<rect x="136" y="116" width="110" height="88" rx="10" fill="currentColor" opacity=".08" stroke="currentColor" stroke-width="1.2"/>
<text x="191" y="140" font-size="12" text-anchor="middle">银行券</text>
<text x="191" y="184" font-size="12" text-anchor="middle" font-weight="700">纸质债权</text>
<rect x="258" y="116" width="110" height="88" rx="10" fill="currentColor" opacity=".08" stroke="currentColor" stroke-width="1.2"/>
<text x="313" y="140" font-size="12" text-anchor="middle">存款</text>
<text x="313" y="184" font-size="12" text-anchor="middle" font-weight="700">银行负债</text>
<rect x="380" y="116" width="110" height="88" rx="10" fill="currentColor" opacity=".08" stroke="currentColor" stroke-width="1.2"/>
<text x="435" y="140" font-size="12" text-anchor="middle">CBDC</text>
<text x="435" y="184" font-size="12" text-anchor="middle" font-weight="700">央行负债</text>
<line x1="125" y1="160" x2="135" y2="160" stroke="currentColor" stroke-width="1.4" opacity=".55"/>
<line x1="247" y1="160" x2="257" y2="160" stroke="currentColor" stroke-width="1.4" opacity=".55"/>
<line x1="369" y1="160" x2="379" y2="160" stroke="currentColor" stroke-width="1.4" opacity=".55"/>
<text x="24" y="246" font-size="11" text-anchor="start">教学示意，不含统计数据。</text>
</g>
</svg>
<figcaption>图 1：从票据到 CBDC；传导机制示意。</figcaption>
</figure>

<figure>
<svg role="img" aria-labelledby="fig-digital-money-history-notes-bills-cbdc-2-title fig-digital-money-history-notes-bills-cbdc-2-desc" viewBox="0 0 640 320" xmlns="http://www.w3.org/2000/svg">
<title id="fig-digital-money-history-notes-bills-cbdc-2-title">发行人对比</title>
<desc id="fig-digital-money-history-notes-bills-cbdc-2-desc">三种货币形态的发行人类型。</desc>
<g fill="currentColor">
<text x="24" y="30" font-size="16" text-anchor="start">现金、存款与 CBDC 的发行人</text>
<text x="24" y="54" font-size="11" text-anchor="start">现金和 CBDC 是央行；存款是商业银行。用 0/1 表示。</text>
<line x1="178" y1="64" x2="178" y2="270" stroke="currentColor" stroke-width="1" opacity=".45"/>
<text x="20" y="97" font-size="12">现金</text>
<rect x="178" y="78" width="360" height="24" rx="5" fill="currentColor" opacity=".22" stroke="currentColor" stroke-width="1"/>
<text x="554" y="95" font-size="12" font-weight="700">央行</text>
<text x="20" y="145" font-size="12">存款</text>
<rect x="178" y="126" width="8" height="24" rx="5" fill="currentColor" opacity=".22" stroke="currentColor" stroke-width="1"/>
<text x="554" y="143" font-size="12" font-weight="700">银行</text>
<text x="20" y="193" font-size="12">CBDC</text>
<rect x="178" y="174" width="360" height="24" rx="5" fill="currentColor" opacity=".22" stroke="currentColor" stroke-width="1"/>
<text x="554" y="191" font-size="12" font-weight="700">央行</text>
<text x="24" y="292" font-size="11" text-anchor="start">教学示意；单位：发行人类型。</text>
</g>
</svg>
<figcaption>图 2：3 类发行人的算例；教学示意。</figcaption>
</figure>

<figure>
<svg role="img" aria-labelledby="fig-digital-money-history-notes-bills-cbdc-3-title fig-digital-money-history-notes-bills-cbdc-3-desc" viewBox="0 0 640 330" xmlns="http://www.w3.org/2000/svg">
<title id="fig-digital-money-history-notes-bills-cbdc-3-title">数字货币的二维矩阵</title>
<desc id="fig-digital-money-history-notes-bills-cbdc-3-desc">两轴：发行主体、可编程性；四象限对应 CBDC、代币化存款、加密货币和现金。</desc>
<g fill="currentColor">
<text x="24" y="30" font-size="16" text-anchor="start">发行主体与可编程性的四类数字货币</text>
<text x="24" y="54" font-size="11" text-anchor="start">央行发行、可编程是 CBDC；私人发行、不可编程是加密资产。</text>
<text x="40" y="68" font-size="11">央行发行</text>
<text x="40" y="286" font-size="11">私人发行</text>
<text x="110" y="314" font-size="11" text-anchor="middle">不可编程</text>
<text x="500" y="314" font-size="11" text-anchor="middle">可编程</text>
<rect x="96" y="76" width="226" height="104" rx="8" fill="currentColor" opacity=".06" stroke="currentColor" stroke-width="1"/>
<text x="108" y="100" font-size="12" text-anchor="start">CBDC</text>
<text x="108" y="130" font-size="11" text-anchor="start">央行、可编程</text>
<text x="108" y="170" font-size="11" font-weight="700">零售/批发</text>
<rect x="338" y="76" width="226" height="104" rx="8" fill="currentColor" opacity=".06" stroke="currentColor" stroke-width="1"/>
<text x="350" y="100" font-size="12" text-anchor="start">现金</text>
<text x="350" y="130" font-size="11" text-anchor="start">央行、不可编程</text>
<text x="350" y="170" font-size="11" font-weight="700">实物</text>
<rect x="96" y="190" width="226" height="104" rx="8" fill="currentColor" opacity=".06" stroke="currentColor" stroke-width="1"/>
<text x="108" y="214" font-size="12" text-anchor="start">加密货币</text>
<text x="108" y="244" font-size="11" text-anchor="start">私人、可编程</text>
<text x="108" y="284" font-size="11" font-weight="700">波动</text>
<rect x="338" y="190" width="226" height="104" rx="8" fill="currentColor" opacity=".06" stroke="currentColor" stroke-width="1"/>
<text x="350" y="214" font-size="12" text-anchor="start">存款</text>
<text x="350" y="244" font-size="11" text-anchor="start">私人、不可编程</text>
<text x="350" y="284" font-size="11" font-weight="700">银行负债</text>
</g>
</svg>
<figcaption>图 3：数字货币的二维矩阵；对比分类示意。</figcaption>
</figure>

图 1 把票据、银行券、存款和 CBDC 串成货币演化链；图 2 比较现金、存款和 CBDC 的发行人；图 3 用“发行主体—可编程性”两轴划出四类数字货币。图中数字均为教学假设。

## 边界与误解

**边界一：CBDC 不是加密货币。** CBDC 是央行负债，价格稳定、法偿；加密货币是私人资产，价格波动、无主权背书。

**边界二：CBDC 不是移动支付。** 支付宝和微信支付是商业银行货币的支付接口；CBDC 是央行货币本身。

**边界三：技术不是唯一变量。** 账户制、代币制、隐私设计和法律框架决定 CBDC 的可用性；分布式账本只是工具。

**误解一：CBDC 会消灭现金。** 多数设计保留现金；CBDC 是补充，不是替代。

**误解二：CBDC 能解决所有支付问题。** 它提升国内结算和普惠，但跨境、隐私和金融稳定仍需制度设计。

## 史学争论

争论集中在四点：CBDC 是账户型还是代币型；是否计息、是否限额；隐私由央行还是中介保护；跨境支付会不会削弱资本管制。支持者强调普惠和结算效率，反对者担心银行脱媒、监控和挤兑速度。历史经验显示，支付工具的成功不只靠技术，还靠网络、信任和监管边界。

## 影响与遗产：从票据到央行数字货币

**纸币不是突然出现的**。中国宋代交子、元代纸币、欧洲银行券和国库券，都是“可转让的债权凭证”。它们的共同基础是信任：发行者能否兑现、法律是否承认、网络是否接受。

**银行券时代**：19 世纪美国“自由银行”时期，多家银行发行银行券，折扣随距离和信誉变化；清算所和中央银行逐渐统一货币。中央银行垄断发行，是为了解决挤兑、清算和货币政策传导。

**电子货币**：信用卡、借记卡和移动支付把银行存款变成可转让的支付指令；背后仍是商业银行负债和中央行结算。移动支付改变了体验，没有改变货币层级。

**央行数字货币（CBDC）** 是央行负债的直接数字化，面向零售或批发。零售 CBDC 可能改变银行脱媒、隐私和跨境支付；批发 CBDC 主要用于结算和证券交易。设计选择包括计息、限额、匿名和离线能力。

**稳定币**是私人负债的数字化，和银行券类似，但没有存款保险和最后贷款人；它的稳定性取决于储备和赎回机制。

**历史教训**：货币形式会变，货币层级（央行—银行—私人）和信任基础不会自动消失；创新常先出现在私人部门，再由公共部门整合。

**常见误用**：把 CBDC 当成“数字现金”而忽略账户设计；把稳定币当成“新货币”而忽略其负债属性；把货币数字化当成“去中心化”。

## 案例：自由银行、移动支付与 CBDC 试点

**美国自由银行时期（1837—1863）**：州特许银行自行发钞，钞票折扣随银行信誉和距离变化；清算所和 1863 年国民银行法逐步统一。教训是：分散发行降低信任、增加清算成本。

**肯尼亚 M-Pesa**：移动网络运营商提供支付，覆盖没有银行账户的人群；它成功是因为代理网络、监管容忍和手机普及，不是“货币创新”本身。

**中国移动支付**：支付宝和微信支付把银行账户与支付指令连接，改变了零售体验；央行数字货币（DC/EP）试点则尝试央行负债的数字化，强调可控匿名和双离线。

**瑞典 e-krona**：现金使用下降，央行探索零售 CBDC；设计关注离线、隐私和商业银行角色。

**比较**：私人创新先解决场景，公共部门再解决清算、监管和货币主权；CBDC 的成功取决于场景、隐私和银行体系配合，不是技术本身。

## 事后偏差

把 CBDC 说成“史无前例”是事后偏差。票据、银行券、存款和移动货币都在做“可转让记账债权”；失败案例（如 DigiCash）说明隐私和商户网络同样重要。反过来，把 CBDC 直接类比银行券也会漏掉央行负债、可编程性和数据集中这三个新特征。历史回声用来提问题，不用来断言结果。

## 货币史判读清单

比较票据、银行券、存款、移动货币和 CBDC，先问五项：

1. **发行人是谁、负债是什么？** 商业银行券、央行券、存款和 CBDC 的信用基础不同；危机时谁兜底决定信任边界。
2. **支付最终性在哪一层？** 转账是双边记账、净额结算还是实时全额；最终性越强，流动性要求越高。
3. **隐私由谁保护？** 交易数据留在银行、平台还是央行；可见性和可追溯性决定监控与排斥风险。
4. **网络如何启动？** 商户、银行和用户的多边采用是支付工具成败关键；技术先进但网络小的案例很多。
5. **失败时谁承担损失？** 冻结、黑客、脱锚和破产的处理规则，比白皮书里的日常流程更能说明制度质量。

把“发行—结算—隐私—网络—失败处置”五层拆开，才能判断一个新货币是旧功能的新技术，还是真的改变了权力结构。

## 反证条件

数字货币历史回声的结论依赖三个新特征：

1. **隐私技术突破。** 若零知识证明和离线支付能同时满足隐私与合规，CBDC 的监控担忧会下降。
2. **银行脱媒可控。** 若限额、不计息和分级钱包能抑制存款外流，CBDC 对银行体系的冲击会小于预期。
3. **跨境协调失败。** 若各国 CBDC 标准不兼容，跨境效率提升有限，历史类比中的“网络效应”难以形成。
4. **可编程性被限制。** 若政治和法律禁止定向编程，CBDC 更接近数字现金而非政策工具。

## 练习

1. 列出票据、银行券、存款和 CBDC 的连续演化。
2. M2 100 亿元，发行 5 亿元 CBDC 并替代存款，M2 变吗？
3. CBDC 与银行存款的发行人差异是什么？
4. 计息 CBDC 为什么会脱媒？
5. CBDC 的隐私权衡是什么？
6. CBDC 与加密货币有何不同？
7. 判断：CBDC 会消灭现金吗？说明理由。
8. 银行券和稳定币在信任基础上有什么相似与不同？
9. 零售 CBDC 与批发 CBDC 的设计目标有什么差别？
10. 美国自由银行时期的分散发钞为什么提高清算成本？
11. M-Pesa 成功的关键条件是什么？
12. **概念迁移。** 把《数字货币的历史回声：从票据到 CBDC》中“货币演化”的核心机制迁移到一个你熟悉的新情境：写出前提条件、传导步骤，以及一个会使该机制失效的反例。
13. **来源对比。** 比较来源[1]《Central bank digital currencies: foundational principles and core features》与来源[2]对同一事件的处理：它们的口径、时间范围或侧重点有何差异？哪一项差异会改变你的判断？
14. **来源复核（高阶）。** 在《数字货币的历史回声：从票据到 CBDC》中，核心来源[1]《Central bank digital currencies: foundational principles and core features》（Bank for International Settlements）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
15. **跨文综合（高阶）。** 本文「关联」指出：先修 HIS-012；对照 FIN-034；相邻 FIN-049、ECO-051。请结合《数字货币的历史回声：从票据到 CBDC》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。

<details>
<summary>参考答案</summary>

**14.** 参考答案：来源[1]为 Bank for International Settlements 的《Central bank digital currencies: foundational principles and core features》（https://www.bis.org/publ/othp33.htm，访问日期 2026-11-05），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**15.** 参考答案：先修 HIS-012；对照 FIN-034；相邻 FIN-049、ECO-051。结合本文的核心内容：数字货币不是全新发明：票据、银行券、存款和信用卡都在做同一件事——把货币从实物变成可转让的记账债权。 作答时还应写出边界或反例：边界一：CBDC 不是加密货币。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

</details>

## 本章要点

- 纸币、银行券、电子货币和 CBDC 都是不同层级的债权凭证。
- 货币形式会变，央行—银行—私人的层级和信任基础不会自动消失。
- 自由银行教训：分散发行降低信任、提高清算成本。
- 稳定币是私人负债，缺少存款保险和最后贷款人。
- CBDC 成败取决于场景、隐私和银行体系配合，不是技术本身。

<figure>
  <svg role="img" aria-labelledby="his-041-zh-fig4-title his-041-zh-fig4-desc" viewBox="0 0 460 300" width="100%">
    <title id="his-041-zh-fig4-title">边界条件判断卡</title>
    <desc id="his-041-zh-fig4-desc">四个条件分别检查货币演化、CBDC、数据口径一致、时间窗口足够；四项中至少三项成立，才把本文结论外推到新场景。</desc>
    <rect x="14" y="8" width="432" height="34" rx="7" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="230" y="30" text-anchor="middle" font-size="12" font-weight="700" fill="var(--text)">四项条件至少三项成立，才外推</text>
  <rect x="14" y="54" width="202" height="88" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="24" y="74" font-size="10" font-weight="700" fill="var(--accent)">条件 1</text>
    <foreignObject x="24" y="82" width="182" height="50"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 12px/1.35 inherit; color: var(--text);">货币演化</div></foreignObject>
  <rect x="244" y="54" width="202" height="88" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="254" y="74" font-size="10" font-weight="700" fill="var(--accent)">条件 2</text>
    <foreignObject x="254" y="82" width="182" height="50"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 12px/1.35 inherit; color: var(--text);">CBDC</div></foreignObject>
  <rect x="14" y="174" width="202" height="88" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="24" y="194" font-size="10" font-weight="700" fill="var(--accent)">条件 3</text>
    <foreignObject x="24" y="202" width="182" height="50"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 12px/1.35 inherit; color: var(--text);">数据口径一致</div></foreignObject>
  <rect x="244" y="174" width="202" height="88" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="254" y="194" font-size="10" font-weight="700" fill="var(--accent)">条件 4</text>
    <foreignObject x="254" y="202" width="182" height="50"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 12px/1.35 inherit; color: var(--text);">时间窗口足够</div></foreignObject>
  </svg>
  <figcaption>图 4：边界条件判断卡。 四个条件分别检查货币演化、CBDC、数据口径一致、时间窗口足够；四项中至少三项成立，才把本文结论外推到新场景。 教学判断图。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="wbf-his-041-mobile-subs-5-zh-t wbf-his-041-mobile-subs-5-zh-d" viewBox="0 0 460 280" width="100%">
<title id="wbf-his-041-mobile-subs-5-zh-t">移动蜂窝订阅数：五国（1984—2023）</title>
<desc id="wbf-his-041-mobile-subs-5-zh-d">世界银行每百人移动蜂窝订阅数，1984—2023 年五国完整年度序列，共 40 个年度观测。</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,215.3 51.7,215.3 61.5,215.3 71.2,215.3 81.0,215.3 90.7,215.3 100.5,215.3 110.2,215.3 119.9,215.3 129.7,215.3 139.4,215.2 149.2,215.0 158.9,214.8 168.7,214.4 178.4,213.6 188.2,212.3 197.9,209.3 207.6,205.2 217.4,201.1 227.1,196.8 236.9,192.5 246.6,188.6 256.4,184.2 266.1,178.6 275.8,172.6 285.6,165.8 295.3,158.8 305.1,150.9 314.8,143.1 324.6,136.1 334.3,132.9 344.1,133.0 353.8,128.9 363.5,122.8 373.3,112.0 383.0,106.3 392.8,108.2 402.5,107.3 412.3,104.9 422.0,101.3"/>
<polyline fill="none" stroke="#2f6f8f" stroke-width="1.6" points="42.0,215.3 51.7,215.2 61.5,215.1 71.2,214.9 81.0,214.6 90.7,214.0 100.5,213.5 110.2,212.7 119.9,211.5 129.7,209.9 139.4,207.2 149.2,204.1 158.9,200.9 168.7,197.3 178.4,193.0 188.2,187.9 197.9,180.7 207.6,175.1 217.4,171.4 227.1,166.1 236.9,159.2 246.6,154.1 256.4,147.0 266.1,141.9 275.8,139.1 285.6,136.2 295.3,133.8 305.1,131.1 314.8,129.9 324.6,129.0 334.3,126.6 344.1,124.8 353.8,124.0 363.5,124.3 373.3,122.9 383.0,121.7 392.8,123.0 402.5,120.8 412.3,118.6 422.0,115.4"/>
<polyline fill="none" stroke="#8a6f2d" stroke-width="1.6" points="42.0,215.3 51.7,215.3 61.5,215.2 71.2,215.2 81.0,215.1 90.7,215.0 100.5,214.7 110.2,214.3 119.9,214.1 129.7,213.8 139.4,212.2 149.2,207.0 158.9,196.3 168.7,188.4 178.4,182.1 188.2,175.5 197.9,168.6 207.6,163.0 217.4,158.7 227.1,155.0 236.9,151.7 246.6,148.3 256.4,146.0 266.1,140.8 275.8,138.7 285.6,134.7 295.3,129.8 305.1,123.2 314.8,117.2 324.6,112.4 334.3,105.2 344.1,103.2 353.8,98.7 363.5,94.4 373.3,89.3 383.0,84.4 392.8,78.0 402.5,73.5 412.3,65.4 422.0,56.7"/>
<polyline fill="none" stroke="#6b4c9a" stroke-width="1.6" points="42.0,215.3 51.7,215.3 61.5,215.3 71.2,215.3 81.0,215.2 90.7,215.1 100.5,215.0 110.2,214.7 119.9,214.2 129.7,213.4 139.4,212.6 149.2,211.3 158.9,209.4 168.7,206.4 178.4,200.2 188.2,189.8 197.9,162.9 207.6,154.4 217.4,151.3 227.1,145.2 236.9,138.1 246.6,129.4 256.4,122.1 266.1,110.1 275.8,99.7 285.6,100.0 295.3,118.1 305.1,115.4 314.8,113.8 324.6,105.6 334.3,106.6 344.1,110.9 353.8,104.2 363.5,98.0 373.3,100.7 383.0,101.3 392.8,101.1 402.5,102.3 412.3,104.9 422.0,104.5"/>
<polyline fill="none" stroke="#3f7d4f" stroke-width="1.6" points="42.0,215.3 51.7,215.3 61.5,215.3 71.2,215.3 81.0,215.3 90.7,215.3 100.5,215.3 110.2,215.3 119.9,215.3 129.7,215.3 139.4,215.3 149.2,215.3 158.9,215.3 168.7,215.2 178.4,215.2 188.2,215.1 197.9,215.0 207.6,214.8 217.4,214.3 227.1,212.6 236.9,211.2 246.6,208.4 256.4,202.7 266.1,197.9 275.8,189.8 285.6,177.2 295.3,161.5 305.1,152.3 314.8,155.2 324.6,154.5 334.3,151.4 344.1,148.3 353.8,140.7 363.5,138.9 373.3,139.3 383.0,141.6 392.8,142.2 402.5,142.8 412.3,144.0 422.0,143.7"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">192.7 每百人订阅数</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">-14.3 每百人订阅数</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">1984</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2023</text>
<text x="48" y="42" font-size="8.5" fill="var(--accent)" font-family="inherit">中国</text>
<text x="120" y="42" font-size="8.5" fill="#2f6f8f" font-family="inherit">美国</text>
<text x="192" y="42" font-size="8.5" fill="#8a6f2d" font-family="inherit">日本</text>
<text x="264" y="42" font-size="8.5" fill="#6b4c9a" font-family="inherit">德国</text>
<text x="336" y="42" font-size="8.5" fill="#3f7d4f" font-family="inherit">印度</text>
</svg>
  <figcaption>图 5：移动蜂窝订阅数：五国（1984—2023）。单位：每 100 人订阅数；样本：1984—2023 年5国完整年度序列，共 40 个年度观测（中国、美国、日本、德国、印度）；数据来源：World Bank Open Data（IT.CEL.SETS.P2），见来源[12]；可复算数据表：docs/data-verification/wb-his-041-mobile-subs.csv。</figcaption>
</figure>

### 决策单：货币演化、CBDC、制度边界 怎么放进同一张表

这张证据卡先分清“发生了什么”和“说明了什么”。读《数字货币的历史回声：从票据到 CBDC》时，把“货币演化”“CBDC”“制度边界”各写成一列：它们分别来自档案、统计还是后人叙述？这是历史文，先分清史料、统计口径和事后叙述。

先写货币演化的史料口径：记录者是谁、什么时候写、统计边界是否覆盖同一批人。“把相关关系当成因果关系”常把后来的总量数据套回更早的年代；先确认这份材料能不能回答眼前的问题，再谈解释。

接着写CBDC与制度边界的机制关系：哪一组制度或技术变化先发生，通过什么渠道影响收入、价格或权利，再用哪条证据链闭合。没有中间环节，就只是把两件事放在同一页。

HIS-041｜然后把正文里可核对的数字放回同一张表：先抄下原始数值、单位和年份，按同一口径复算一次，再与同一时期的另一份材料对照。孤证只能提出假设，不能直接当结论；数字对不上时，先查统计边界，不要先挑对自己有利的那份。

HIS-041｜最后写反证：如果同一时期另一地区没有出现制度边界，或者算例里的量级与档案矛盾，原来的因果就要降级。历史解释的强度来自反例和对照，不来自故事讲得顺。

HIS-041｜再把叙述者放回来。胜利者、官员、商人和后来编史者的语气不同，同一个事件会有不同的“事实”；把引文和作者判断分开，把当时人的话和后来学者的估算分开，才能避免把叙述当成数据。

HIS-041｜如果只能保留一行，就保留制度边界的时间、地点和证据来源：它在哪一年、哪一份材料里第一次出现，哪一份材料能反驳它。其余解释可以压缩，这一行不能省。

HIS-041｜这张单子不是一次性作业。每读到一个新数字，就回到“货币演化”或“制度边界”那一格，确认它改变的是口径、机制还是边界；如果只改变叙事，不改变可观察结果，就不要把它塞进结论。

HIS-041｜存档时把《数字货币的历史回声：从票据到 CBDC》的“货币演化”与“制度边界”表头写全：日期、数据版本、来源链接各占一行；下一次出现新数据时，先改哪一格、先删哪一句，按这张表逐项核对。没有这一行，复盘会变成重新讲一遍故事；有了它，下一次判断才有起点。

HIS-041｜来源怎么用：完整出处见文末来源。这条来自Bank of England，只支撑对应的史料或背景，不替代正文的因果论证。引用时把作者、标题、年份和访问日期写全，别把教科书概述当成档案原文。

## 关联

先修 HIS-012；对照 FIN-034；相邻 FIN-049、ECO-051。
- 背景入口：[5][6] 只用于查找同主题的官方数据与规则，不替代正文证据。

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-HIS-041-01"></div>

<div data-photo="PH-HIS-041-02"></div>

<div data-photo="PH-HIS-041-03"></div>

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] Bank for International Settlements | 支持 CBDC 的基础原则、核心特征与设计取舍。 |
| [2] European Central Bank | 支持货币定义、央行货币与商业银行货币。 |
| [3] Board of Governors of the Federal Reserve System | 支持美国货币存量 M1、M2 的统计口径。 |
| [4] OpenStax | 支持货币的交换媒介、计价单位和价值储藏功能。 |
| [5] Bank of England | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [6] FRED | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [7] World Bank | 世界银行世界发展指标（WDI）“Monetary Sector credit to private sector (% GDP)”提供该主题的跨国统计口径，可作为正文宏观与制度背景的数据入口；文中带日期的具体数字与判断仍以原有来源为准。 |
| [8] World Bank | 世界银行公开指标“Coordinating agency of Local Education Group (1=text in notes)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [9] World Bank | 世界银行公开指标“Donor members in Local Education Group (1=text in notes)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“Starting year of current Education Sector Plan period (year=full period in notes)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [11] World Bank | 世界银行公开指标“Ending year of current Education Sector Plan period (year=full period in notes)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [12] 世界银行 | 用于展示五国移动通信与数字支付基础设施的普及轨迹；订阅数按 SIM 卡计，可能超过人口数，不等于独立用户数或实际支付使用率。 |

## 来源

1. Bank for International Settlements, *Central bank digital currencies: foundational principles and core features*. Bank for International Settlements, accessed 2026-11-05. <https://www.bis.org/publ/othp33.htm>
2. European Central Bank, *What is money?*. European Central Bank, accessed 2026-10-30. <https://www.ecb.europa.eu/explainers/tell-me-more/html/what_is_money.en.html>
3. Board of Governors of the Federal Reserve System, *Money Stock Measures (H.6)*. Board of Governors of the Federal Reserve System, accessed 2026-10-30. <https://www.federalreserve.gov/releases/h6/current/default.htm>
4. Steven A. Greenlaw; David Shapiro; Daniel MacDonald, *Principles of Economics 3e, 27.1 Defining Money by Its Functions*. OpenStax, accessed 2026-10-30. <https://openstax.org/books/principles-economics-3e/pages/27-1-defining-money-by-its-functions>
5. Bank of England. *The Bank of England: history*. Bank of England. <https://www.bankofengland.co.uk/about/history>（访问日期：2026-11-25）
6. Federal Reserve Bank of St. Louis. *FRED historical data*. FRED. <https://fred.stlouisfed.org/>（访问日期：2026-11-25）
7. World Bank. *Monetary Sector credit to private sector (% GDP) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/FM.AST.PRVT.GD.ZS>（访问日期：2026-12-19）
8. World Bank. *Coordinating agency of Local Education Group (1=text in notes) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/6.1_LEG.CA>（访问日期：2026-12-19）
9. World Bank. *Donor members in Local Education Group (1=text in notes) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/6.2_LEG.OTHER.DONORS>（访问日期：2026-12-19）
10. World Bank. *Starting year of current Education Sector Plan period (year=full period in notes) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/7.1.1_ESP.PERIOD.START>（访问日期：2026-12-19）
11. World Bank. *Ending year of current Education Sector Plan period (year=full period in notes) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/7.1.2_ESP.PERIOD.END>（访问日期：2026-12-19）
12. World Bank. *World Bank Open Data indicator IT.CEL.SETS.P2: Mobile cellular subscriptions (per 100 people)*. World Bank. <https://data.worldbank.org/indicator/IT.CEL.SETS.P2>（访问日期：2026-12-21）
