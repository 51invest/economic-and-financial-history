---
lang: zh-CN
title: "央行、最后贷款人与金融监管的兴起"
slug: central-bank-lender-of-last-resort-regulation-history-2026
summary: "央行的最初职能、最后贷款人角色和监管体系并非同时出现，而是在银行恐慌、货币稳定与财政融资的交织中逐步形成。"
---

## 定义

央行的最初职能、最后贷款人角色和监管体系并非同时出现，而是在银行恐慌、货币稳定与财政融资的交织中逐步形成。本文梳理英格兰银行等早期央行的经验，比较规则、裁量和抵押品要求的不同传统。

本文重点考察「央行制度」「最后贷款人」与「金融监管」展开之间的相互牵动。早期央行多从政府融资和发行银行演变，随着票据清算和银行间支付集中，逐渐承担流动性支持与货币管理； lender of last resort 角色在多次危机中从争议走向常规职能。 [1][2]

## 直觉

中央银行最初只是发行钞票、提供清算服务的机构，后来才逐渐学会在危机中充当最后贷款人。紧急时刻，央行愿意接受哪些抵押品、按什么折扣放款，决定了救助的范围和道德风险；若规则写得太死，危机中可能来不及，全靠官员自由裁量又会让市场难以预期。央行制度的成熟，体现在发钞、清算、抵押品规则与监管之间的配合。

## 正式表达

把本文关系写成条件函数可记为：金融监管 = F（发钞与清算，最后贷款人，抵押品规则；其他条件）。比较静态取决于各环节的边际变化；下文「例子与计算」中的 仅发钞/基准/规则+抵押品/裁量救助（60/76/96/54 央行制度成熟度指数点）只用于演示这一关系，不是实测数据。

## 适用条件

早期央行制度、政治环境和银行结构差异很大；金融监管的定义随时代变化，不能把现代监管指标直接套用到十九世纪央行，或把一次危机后的立法视为稳定均衡。

“自由放贷、有担保品、惩罚性利率”的经典原则试图防止道德风险，但实际操作需要判定抵押品价值、区分流动性与偿付性危机，并协调银行间清算，规则与裁量始终并存。 [2][3]

## 例子与计算

央行制度不是一次设计完成的。早期央行仅承担政府融资与发钞时，成熟度指数为 60；基准为 76；当最后贷款按公开规则、合格抵押品和惩罚性利率提供，并与微观审慎监管配合时达到 96；若救助高度裁量、抵押品标准模糊，道德风险使指数降到 54。最后贷款人角色是在多次银行恐慌中逐步制度化的。

| 情景 | 数值（央行制度成熟度指数点） | 相对基准差值 | 相对基准百分比 |
| --- | --- | --- | --- |
| 仅发钞 | 60 | -16 | -21.1% |
| 基准 | 76 | 0 | 0.0% |
| 规则+抵押品 | 96 | +20 | 26.3% |
| 裁量救助 | 54 | -22 | -28.9% |

以基准（76 央行制度成熟度指数点）为参照，规则+抵押品为 96，差值为 96 − 76 = +20（央行制度成熟度指数点），相对变化为 (+20 ÷ 76) × 100% = 26.3%；裁量救助为 54，相对基准差值为 54 − 76 = -22（央行制度成熟度指数点），相对变化为 (-22 ÷ 76) × 100% = -28.9%。比较央行史要区分财政融资、货币管理与危机救助三种职能；规则与裁量的边界、抵押品质量和道德风险决定最后贷款人是否稳定金融体系。

《央行、最后贷款人与金融监管的兴起》表中的数值和百分比是在央行制度成熟度指数点口径下按教学假设做的复算，用来演示定义、单位与基准如何影响比较，不是实测数据、官方统计或预测。

## 常见误解

认为央行自诞生就具有现代宏观调控使命，或把最后贷款人支持视为不附带条件的免费救助。

现代监管扩展到资本、风险、披露、消费者保护和宏观审慎，反映金融体系连接性提高；历史显示监管常在危机后扩张，但也可能滞后于创新和监管套利。 [4][5]

## 关联

- 先修：HIS-001（如何读经济史与思想史）；关联阅读：HIS-018（银行与中央银行史）、HIS-033（从铸币到央行：银行、保险与支付的历史）。

## 图解

下面三幅图依次给出《央行、最后贷款人与金融监管的兴起》的机制链、教学算例情景对照与数值复核；图 2、图 3 使用同一组央行制度成熟度指数点教学假设，不是实测数据。

<figure>
  <svg role="img" aria-labelledby="his-085-zh-1-title his-085-zh-1-desc" viewBox="0 0 460 280" width="100%">
    <title id="his-085-zh-1-title">央行、最后贷款人与金融监管的兴起 图 1</title>
    <desc id="his-085-zh-1-desc">图 1 展示《央行、最后贷款人与金融监管的兴起》的机制链：发钞与清算、最后贷款人、抵押品规则、金融监管；仅为概念示意，不含数值。</desc>
    <rect x="8" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.23"/>
    <text x="58" y="120" font-size="9.2" text-anchor="middle" fill="var(--text)" font-family="inherit">发钞与清算</text>
    <text x="58" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">条件</text>
    <line x1="108" y1="123" x2="120" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="120" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.40"/>
    <text x="170" y="120" font-size="9.2" text-anchor="middle" fill="var(--text)" font-family="inherit">最后贷款人</text>
    <text x="170" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">机制</text>
    <line x1="220" y1="123" x2="232" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="232" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.58"/>
    <text x="282" y="120" font-size="9.2" text-anchor="middle" fill="var(--text)" font-family="inherit">抵押品规则</text>
    <text x="282" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">约束</text>
    <line x1="332" y1="123" x2="344" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="344" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.55"/>
    <text x="394" y="120" font-size="9.2" text-anchor="middle" fill="var(--text)" font-family="inherit">金融监管</text>
    <text x="394" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">结果</text>
    <text x="230" y="198" font-size="9.5" text-anchor="middle" fill="var(--muted)" font-family="inherit">发钞与清算 → 最后贷款人 → 抵押品规则 → 金融监管</text>
    <text x="230" y="232" font-size="9.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">示意：本文机制分析，不含实测数值</text>
  </svg>
  <figcaption>图 1：本文机制链示意（从「发钞与清算」出发的四环节）。单位：概念示意；样本：本文机制分析；来源：登记来源清单；不含实测数值。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="his-085-zh-2-title his-085-zh-2-desc" viewBox="0 0 460 280" width="100%">
    <title id="his-085-zh-2-title">央行、最后贷款人与金融监管的兴起 图 2</title>
    <desc id="his-085-zh-2-desc">图 2 为《央行、最后贷款人与金融监管的兴起》教学算例的情景对照：仅发钞 60、基准 76、规则+抵押品 96、裁量救助 54，单位 央行制度成熟度指数点；数值为教学假设。</desc>
    <text x="12" y="81" font-size="9" fill="var(--text)" font-family="inherit">仅发钞</text>
    <rect x="180" y="68" width="106" height="18" rx="4" fill="var(--accent)" opacity="0.35"/>
    <text x="292" y="81" font-size="8.5" fill="var(--muted)" font-family="inherit">60</text>
    <text x="12" y="125" font-size="9" fill="var(--text)" font-family="inherit">基准</text>
    <rect x="180" y="112" width="135" height="18" rx="4" fill="var(--accent)" opacity="0.49"/>
    <text x="321" y="125" font-size="8.5" fill="var(--muted)" font-family="inherit">76</text>
    <text x="12" y="169" font-size="9" fill="var(--text)" font-family="inherit">规则+抵押品</text>
    <rect x="180" y="156" width="170" height="18" rx="4" fill="var(--accent)" opacity="0.63"/>
    <text x="356" y="169" font-size="8.5" fill="var(--muted)" font-family="inherit">96</text>
    <text x="12" y="213" font-size="9" fill="var(--text)" font-family="inherit">裁量救助</text>
    <rect x="180" y="200" width="96" height="18" rx="4" fill="var(--accent)" opacity="0.77"/>
    <text x="282" y="213" font-size="8.5" fill="var(--muted)" font-family="inherit">54</text>
    <text x="230" y="258" font-size="9" text-anchor="middle" fill="var(--muted)" font-family="inherit">读图顺序：先看基准，再看偏离与压力</text>
  </svg>
  <figcaption>图 2：教学算例情景对照（60 / 76 / 96 / 54）。单位：央行制度成熟度指数点；样本：教学假设，非实测数据；来源：本文算例。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="his-085-zh-3-title his-085-zh-3-desc" viewBox="0 0 460 280" width="100%">
    <title id="his-085-zh-3-title">央行、最后贷款人与金融监管的兴起 图 3</title>
    <desc id="his-085-zh-3-desc">图 3 复核《央行、最后贷款人与金融监管的兴起》教学算例的四个情景数值：仅发钞 60、基准 76、规则+抵押品 96、裁量救助 54，基准 76，单位 央行制度成熟度指数点。</desc>
    <line x1="28" y1="220" x2="438" y2="220" stroke="var(--border)" stroke-width="1"/>
    <rect x="40" y="163" width="56" height="57" rx="4" fill="var(--accent)" opacity="0.5"/>
    <text x="68" y="156" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">60</text>
    <text x="68" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">仅发钞</text>
    <rect x="145" y="117" width="56" height="103" rx="4" fill="var(--accent)" opacity="0.62"/>
    <text x="173" y="110" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">76</text>
    <text x="173" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">基准</text>
    <rect x="250" y="60" width="56" height="160" rx="4" fill="var(--accent)" opacity="0.74"/>
    <text x="278" y="53" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">96</text>
    <text x="278" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">规则+抵押</text>
    <text x="278" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">品</text>
    <rect x="355" y="180" width="56" height="40" rx="4" fill="var(--accent)" opacity="0.86"/>
    <text x="383" y="173" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">54</text>
    <text x="383" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">裁量救助</text>
    <text x="230" y="270" font-size="8.8" text-anchor="middle" fill="var(--muted)" font-family="inherit">基准 76；仅用于复核，不是预测</text>
  </svg>
  <figcaption>图 3：教学算例数值复核（基准 76）。单位：央行制度成熟度指数点；样本：教学假设，非实测数据；来源：本文算例。</figcaption>
</figure>

## 练习

1. **辨析：条件与结论。** 本文把从「发钞与清算」到「金融监管」的关系写成条件链。若只看到「发钞与清算」改善就断言「金融监管」会上升，忽略了哪两个中间环节？请结合本文定义说明。
2. **机制链：情景对比。** 比较「仅发钞」与「规则+抵押品」两种情景：最后贷款人和抵押品规则分别如何变化，进而把金融监管推向不同结果？请按四节点顺序作答，并给出一个会让该链条中断的条件。
3. **数值复算（规则+抵押品）。** 本文算例给出仅发钞 60、基准 76、规则+抵押品 96、裁量救助 54（单位：央行制度成熟度指数点）。计算规则+抵押品相对基准的差值与百分比变化（保留一位小数），并说明这组数字的证据性质。
4. **数值复算（裁量救助）。** 计算裁量救助 54 与仅发钞 60 的差值和倍数（倍数保留两位小数），再计算裁量救助相对基准 76 的百分比变化（保留一位小数），指出四个情景中数值最低与最高的情景，并说明情景名称与数值排序为何不能混同。
5. **来源职责。** 来源[1]是Bank of England的《The Bank of England: history》。它能为本文关于「发钞与清算」或「最后贷款人」的哪类主张提供核对，为什么不能单独证明本文的完整因果链？
6. **图表核对。** 图 2 与图 3 都出现 60、76、96、54（仅发钞、基准、规则+抵押品、裁量救助；单位：央行制度成熟度指数点）。这些数字属于什么证据类型？如果一份报告写“裁量救助情景将是未来的预测值”，应如何修正？
7. **口径清单。** 如果有人要用新数据复现本文表 1 的四个情景，至少要记录哪四项口径信息？再写出一条本文已经明示的证据限制。
8. **替代解释。** 本文的核心判断是：“比较央行史要区分财政融资、货币管理与危机救助三种职能；规则与裁量的边界、抵押品质量和道德风险决定最后贷款人是否稳定金融体系。” 请提出两个可能削弱或反转这一判断的替代解释，并各写一条可检验含义。
9. **关联对读。** 本文的关联阅读包括 HIS-018《银行与中央银行史》。若要把两文放在一起比较，必须先统一哪两项口径？并指出本文的「最后贷款人→抵押品规则」链条在对方主题中可能缺少哪一环。
10. **迁移边界。** 把本文关于「金融监管」的结论迁移到另一个国家、行业或时期前，需要核对哪三项条件？请把核心判断“比较央行史要区分财政融资、货币管理与危机救助三种职能；规则与裁量的边界、抵押品质量和道德风险决定最后贷款人是否稳定金融体系。”改写成一条带条件的待检验假设。
11. **复核流程。** 假设同事要把本文图 2 与表 1 的数字写进一份研究备忘录，请设计四步复核流程，并指出哪一步最容易把教学情景裁量救助（54 央行制度成熟度指数点）误写成实测数据。

## 参考答案与评分要点

1. **参考答案：** 不能直接断言。本文链条是「发钞与清算」→「最后贷款人」→「抵押品规则」→「金融监管」；若「最后贷款人」或「抵押品规则」没有相应变化，首端改善不会自动传到结果。 **评分要点：** 概念与链条完整（2 分）；指出缺失环节（1 分）；表述准确、措辞严谨（1 分）。 **常见错误：** 把首端指标改善直接当成结果改善，跳过中间环节。
2. **参考答案：** 在「仅发钞」情景下，最后贷款人与抵押品规则的组合使金融监管为 60（央行制度成熟度指数点）；在「规则+抵押品」情景下二者改善，金融监管升至 96。若最后贷款人被外部制度或价格因素抵消，或抵押品规则无法调整，链条就会中断。 **评分要点：** 四节点传导完整（2 分）；比较两种情景（1 分）；给出合理中断条件（1 分）。 **常见错误：** 只写“前者差、后者好”，没有说明中间环节如何传递。
3. **参考答案：** 差值 96 − 76 = +20（央行制度成熟度指数点）；相对变化 (+20 ÷ 76) × 100% = 26.3%。这是按教学假设做的复算，不是实测增长或预测。 **评分要点：** 差值正确（1 分）；百分比与分母正确（1 分）；说明教学假设性质（1 分）；单位和基准清楚（1 分）。 **常见错误：** 百分比用了错误的分母，或把复算值说成实测结果。
4. **参考答案：** 差值 54 − 60 = -6（央行制度成熟度指数点）；倍数 54 ÷ 60 ≈ 0.90；相对基准 (54 − 76) ÷ 76 × 100% = -28.9%。四个情景中最低的是裁量救助（54），最高的是规则+抵押品（96）；情景标签描述假设方向，实际高低须由数值决定，不能把“压力情景”直接等同于最低值。 **评分要点：** 差值与倍数正确（2 分）；相对基准百分比正确（1 分）；解释情景标签与数值关系（1 分）。 **常见错误：** 把“压力情景”误当成必然最低值，或把倍数写成百分比。
5. **参考答案：** 来源[1]可用于核对与「发钞与清算」「最后贷款人」相关的定义、统计口径或制度背景；它是登记来源而非本文全部推论的担保，不能单独证明「抵押品规则」到「金融监管」的因果链，教学算例 76 等数值也不归因于该来源。 **评分要点：** 说明来源的具体核对功能（2 分）；指出不能单独证明因果链（1 分）；区分来源与教学算例（1 分）。 **常见错误：** 把来源说成全文所有结论的依据，或把教学算例归到来源名下。
6. **参考答案：** 它们属于同一组教学假设下的数值复算，图 2 用于情景对照、图 3 用于核对基准 76 与偏离，不是官方统计或预测。应改为“按央行制度成熟度指数点口径构造的教学情景：裁量救助取 54”，并注明非实测数据。 **评分要点：** 识别教学假设类型（2 分）；正确纠正预测说法（1 分）；写出单位或基准（1 分）。 **常见错误：** 把图 2、图 3 的示意数值说成官方统计或未来预测。
7. **参考答案：** 至少记录：①指标定义（金融监管）；②单位（央行制度成熟度指数点）与基准情景（基准，基准值 76）；③四个情景标签及取值（仅发钞、基准、规则+抵押品、裁量救助）；④数据性质（教学假设，非实测或官方统计）。证据限制是这些数值只用于演示定义、单位与比较，不代表真实结果。 **评分要点：** 四项口径齐全且含单位/基准（3 分）；准确说明证据限制（1 分）。 **常见错误：** 只抄四个数字，不记录单位、基准和情景定义。
8. **参考答案：** 可提出的替代解释：一是「发钞与清算」之外的外部冲击同时改变了「最后贷款人」与「金融监管」，使表面相关被误读为因果；二是样本覆盖或统计口径变化导致「抵押品规则」的度量失真。可检验含义：控制外部冲击或更换数据口径后，金融监管的差异应缩小；在独立样本中重复观察应得到方向一致的结果。 **评分要点：** 提出两个具体替代解释（2 分）；各配一条可检验含义（2 分）。 **常见错误：** 只是复述原文结论，没有给出能被数据反驳的替代机制。
9. **参考答案：** 先统一概念定义与统计口径，再统一时间期间（同时核对名义/实际、币种与单位）。对读时要检查对方主题是否真的存在「最后贷款人」和「抵押品规则」这两个传导环节；若缺失或定义不同，只能并列讨论，不能直接套用本文的央行制度成熟度指数点数值。 **评分要点：** 指出两项口径（2 分）；说明缺环或机制差异（2 分）。 **常见错误：** 拿两文数字直接比较，不核对定义、期间和单位。
10. **参考答案：** 核对：①目标环境中「最后贷款人」的运作方式是否相同；②「抵押品规则」的约束、成本或制度条件是否可比；③央行制度成熟度指数点等统计口径与基准（76）是否一致。条件假设示例：若上述三项条件成立，则“比较央行史要区分财政融资、货币管理与危机救助三种职能；规则与裁量的边界、抵押品质量和道德风险决定最后贷款人是否稳定金融体系。”；若任一项不成立，原结论需重新检验。 **评分要点：** 列出三项具体条件（2 分）；正确改写为条件假设（2 分）。 **常见错误：** 把原结论说成无条件规律，或只写“环境不同”而不说明哪一环。
11. **参考答案：** 流程：①核对来源表[1]—[5]与正文主张的对应关系；②确认单位（央行制度成熟度指数点）、基准（基准，基准值 76）与四个情景标签；③独立复算差值和百分比（如 96 − 76 = +20，26.3%）；④检查图注、摘要和来源限制声明并记录版本。最容易出错的是第④步：把示意图与教学算例改写成了实测数据或预测。 **评分要点：** 四步流程完整（3 分）；指出最易出错环节及理由（1 分）。 **常见错误：** 跳过复算或最后才补图注与来源限制，导致教学数字被当成实测。

## 主张与来源核对表

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] The Bank of England: history（Bank of England） | 核对「发钞与清算」与「最后贷款人」的定义、口径或制度背景；具体支持范围以来源原文为限，不对全文结论背书。 |
| [2] Stock Market Crash of 1929（Federal Reserve Bank of St. Louis） | 核对「最后贷款人」相关制度事实和统计口径，限定机制成立的环境；具体支持范围以来源原文为限，不对全文结论背书。 |
| [3] The Great Recession（Federal Reserve Bank of St. Louis） | 核对「抵押品规则」到「金融监管」的机制证据或度量口径；具体支持范围以来源原文为限，不对全文结论背书。 |
| [4] Commercial paper markets and short-term funding（BIS） | 提供「金融监管」的替代解释、跨地区对照或背景；具体支持范围以来源原文为限，不对全文结论背书。 |
| [5] Net acquisition of financial assets (% of GDP) — World Development Indicators（World Bank） | 补充「发钞与清算」相关研究背景与延伸线索；具体支持范围以来源原文为限，不对全文结论背书。 |

《央行、最后贷款人与金融监管的兴起》的来源仅用于其覆盖的定义、口径与背景核对；教学算例与作者推演已在正文中标明，不归因于任何来源。

## 资料照片与档案图像

以下资料照片用于补充文中讨论的对象、机构或历史背景，均来自允许商业复用与改编的开放许可来源；照片只作辅助说明，不替代正文解释与数据图。

<div data-photo="PH-HIS-033-03"></div>

## 来源

1. Bank of England. *The Bank of England: history*. Bank of England. <https://www.bankofengland.co.uk/about/history>（访问日期：2026-12-22）
2. Federal Reserve History. *Stock Market Crash of 1929*. Federal Reserve Bank of St. Louis. <https://www.federalreservehistory.org/essays/stock-market-crash-of-1929>（访问日期：2026-12-22）
3. Federal Reserve History. *The Great Recession*. Federal Reserve Bank of St. Louis. <https://www.federalreservehistory.org/essays/great-recession-of-200709>（访问日期：2026-12-22）
4. Bank for International Settlements. *Commercial paper markets and short-term funding*. BIS. <https://www.bis.org/>（访问日期：2026-12-22）
5. World Bank. *Net acquisition of financial assets (% of GDP) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/GC.AST.TOTL.GD.ZS>（访问日期：2026-12-22）
