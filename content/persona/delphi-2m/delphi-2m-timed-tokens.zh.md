---
title: "Delphi-2M 笔记：当疾病史变成一串带时间的 Token"
subtitle: "六个问题，理解疾病轨迹生成、连续时间风险与病历中的观察偏差。"
description: "六个问题，理解疾病轨迹生成、连续时间风险与病历中的观察偏差。"
date: "2026-12-04"
draft: false
personaKicker: "研究阅读 · Delphi-2M"
url: "/zh/persona/delphi-2m-timed-tokens/"
translationUrl: "/persona/delphi-2m-timed-tokens/"
translationLabel: "English"
translationCta: "Read in English"
series: ["Persona", "Delphi-2M"]
tags: ["Medical AI", "Disease Trajectories", "Reading Notes"]
provenanceStatus: "verified"
provenanceSources: ["https://doi.org/10.1038/s41586-025-09529-3", "https://doi.org/10.1038/s41586-025-09879-y", "https://github.com/gerstung-lab/Delphi"]
provenanceNote: "Checked against the paper, its loss-sign correction, and official generation code. Examples are illustrative; proposed extensions and uses are identified as interpretation."
personaAudio:
  src: "/audio/persona/delphi-2m/delphi-2m.zh.m4a"
  duration: "15:33"
build:
  list: never
  render: always
---

ChatGPT 做的事情，是读完前文的文字 token，去预测下一个 token。2025 年发表在 *Nature* 上的 Delphi-2M，把这套思路搬到了电子病历里：它把一个人的每种疾病首次被记录的诊断连同当时的年龄——比如 45.3 岁高血压、51.7 岁糖尿病——打包成带时间戳的“疾病事件 token”，由 Transformer 读取输入的过往记录，进而预测下一件健康事件是什么、大约多久后发生。

## 1. 普通的医学模型也能算得病风险，这套做法新在哪？

许多常见的风险评分更像拍一张静态照片，把此刻的年龄、体检指标、吸烟史压成表格里的一行，去算未来五年会不会心梗。Delphi-2M 保留了一整段有先后顺序的时间线，同时动态估算一千多种疾病与死亡的发生率。哪怕两个人眼下都查出了慢性肾病，一个从高血压、糖尿病一路走来，另一个源于自身免疫病叠加感染，后续风险也可能不同。往底层看，它用 Transformer 把漫长的病史压缩成当下的风险状态，补上了经典一阶马尔可夫模型“只看当前状态、丢掉过去路径”的短板。

## 2. 模型能一路往后“生成”几十年的病史，是在给个人算命吗？

单看一条生成轨迹，其实没什么“命运”意义——同一个人多跑几遍，完全可能走出截然不同的结局。可以想象面前同时走着很多个闹钟，心梗、卒中、癌症、死亡都在竞争：谁先响，就把谁作为新事件放回历史，重新调速继续往下跑；一旦抽到死亡，程序就按终止规则停下来，这只是工程设定，不代表 AI 理解了生死。因为每一步都在随机抽样，反复进行 Monte Carlo 模拟，能让我们考察多种可能未来的分布，而不是把一条轨迹当成命运。估算群体疾病负担和支持医疗规划是潜在用途；能复现既有疾病记录的分布，并不等于已经验证了医疗资源需求预测。

## 3. 模型用指数分布来算等待时间，它明明“无记忆”，怎么又能利用过往病史？

这是一个很容易让人卡壳的细节，拆开看其实处在两个不同层级。第一层是 Transformer 读取一个人输入模型的过往记录，算出此刻每种疾病的风险率，也就是决定每个“闹钟”走多快。到了第二层，速度一旦定下来，在这个局部区间里等待时间服从指数分布，闹钟本身确实没有记忆——已经等了多久，不会改变剩下还要等多久的分布。所以两者并不打架：历史决定了时钟的转速，时钟自己只管按当前转速往前走。

## 4. 在两次诊断之间假设风险不变，生物学上站得住脚吗？

工程上很省事、算起来稳定，但从生物学看确实偏粗。它本质上是一种分段常数风险（piecewise constant hazard）近似：现实里很多疾病的风险并不会在事件间隙保持水平，即使没有新诊断，风险也可能随上一次事件后的时间或年龄增长而改变。论文以平均每五年一个的速率加入“无事件 token”，让预测能随时间推进而更新。它们是人工加入的时间标记，并不是证明一个人健康的观测。我会想进一步探索的思路，是把人群随年龄连续变化的基础风险曲线和个人病史修正项拆开建模，但真要做下去，还会撞上罕见病数据稀疏、年龄效应重复计算等老难题。

## 5. 病历里的年龄都能精确到“天”了，说明它对发病时间刻画得很准？

这里藏着一个很现实的错位：病历上写的，是“诊断被记录的年龄”，和生物学上真正的“发病年龄”不是一回事。举个假想例子：一种疾病在 41 岁时已经开始，却到 45 岁体检时才第一次进入系统。这两个年龄只是示意，并非论文中的研究结果。日期精确到某年某月某日，只能说明测量颗粒度很细（precision），不代表测到了疾病的真实起点（validity）。中间这几年的检出延迟，哪怕把模型结构改得再精细也抹不平。

## 6. 平时健康的人本来就不怎么去医院，拿病历训出来的模型靠谱吗？

电子病历从来不是人体的全程录像，里面混杂着真实病情、就医频率、医生开不开检查、怎么编码，以及不同医院和基层数据源的覆盖差异。常跑医院的人之后更容易多出新诊断，既可能真的病得重，也可能只是更容易被医疗系统观察到（ascertainment bias 与 informative observation）。再加上 UK Biobank 本身带有健康志愿者选择偏差，即便模型把预测指标做得很漂亮，它也可能在学习疾病规律的同时，学到“谁更容易被系统看见”。论文自身也报告了数据来源和缺失模式带来的影响，但这并不意味着所有预测信号都只是在预测就医。

把历史轨迹、连续时间、多事件竞争和群体模拟装进同一个框架，Delphi-2M 在方法整合上做得相当扎实。但回到数据本身，它刻画的终究不是纯粹的人体疾病自然史，而是人体与医疗系统共同留下的观察史。看这类研究时，高准确率往往只是起点，真正决定它能不能落地的，还是那个更朴素的问题：模型实际在预测的，到底是不是我们以为的那个东西。

## 来源

- Shmatko A, Jung AW, Gaurav K, et al. [Learning the natural history of human disease with generative transformers](https://doi.org/10.1038/s41586-025-09529-3). *Nature* 647, 248–256 (2025).
- [Author Correction](https://doi.org/10.1038/s41586-025-09879-y).
- [Delphi: official code repository](https://github.com/gerstung-lab/Delphi).
