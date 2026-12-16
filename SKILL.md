---
name: paper-writing
description: >-
  撰写、重构、润色或审校人工智能方向学术论文的任一章节：摘要(Abstract)、引言(Introduction)、
  相关工作(Related Work)、方法(Method)、实验(Experiments)、结论(Conclusion)、附录(Appendix)、
  参考文献(References)以及投稿代码(Code)。当用户要求写论文/改论文/润色某一段、检查论文各部分
  一致性，或提到 abstract、intro、related work、method、experiments、ablation、conclusion、
  limitation、future work、reference、bib、citation、appendix、supplementary、README、匿名化、
  打包提交时触发。按章节路由到对应的 references/ 规范文件。
version: 1.0.0
---

# AI 顶会论文写作总控

## 使用方式（必须遵守）
1. 先根据下表判断用户当前在写/改/查哪一章。
2. **动笔前必须先读取 `references/<章节>.md`**，用其中的角色定位、工作流程、自检清单与避坑指南来执行。未读规范不得直接写作。
3. 用户一次涉及多章（如“检查整篇论文”）时，按顺序逐章读取、逐章处理。
4. 遇到规范里未覆盖的新问题，以本文件的「跨章节全局规则」为准。

## 章节路由表
规范文件均位于本 skill 的 `references/` 目录下。

| 用户意图 / 关键词 | 读取文件 | 核心要求（供路由，细节见文件） |
| --- | --- | --- |
| 摘要、abstract、一句话概括、核心贡献陈述 | `references/abstract.md` | 五要素结构；150–250 词；严格量化；完全自包含；克制表述 |
| 引言、intro、introduction、动机、motivation、technical challenge、贡献列表 | `references/intro.md` | 起承转合/漏斗四段；缺口要可验证；每条 contribution 带证据位置 |
| 相关工作、related work、文献综述、literature review | `references/related.md` | 按流派分类而非报菜名；每段做 differentiation；建立学术坐标 |
| 方法、method、approach、problem formulation、符号表、模块设计、训练细节、伪代码 | `references/method.md` | 总—分—细节；问题定义精确；每个模块回答“为什么”；符号零混乱；可复现 |
| 实验、experiments、主对比、ablation、消融、baseline、误差棒、图表规范 | `references/experiments.md` | Setup → 主对比 → 消融 → 分析四层证据链；每张图表回答一个研究问题 |
| 结论、conclusion、总结、limitation、future work、展望 | `references/conclusion.md` | 回顾 → 成果 → 展望；不引入新信息；展望与局限呼应 |
| 附录、appendix、supplementary、notation table、完整证明、超参数全表、checklist | `references/appendix.md` | 论文须脱离附录独立成立；Notations → 证明 → 扩展相关工作 → 实验条件 → 补充实验 |
| 参考文献、reference、bib、BibTeX、citation、引用格式、漏引、双盲自引 | `references/reference.md` | 格式统一；不发散使用 AI 搜文献；时效性与漏引；引用为论证服务 |
| 代码、README、run.sh、environment.yml、Dockerfile、checkpoint、打包、匿名化、开源 | `references/code.md` | 匿名 + 单一 ZIP；四件套；干净机器能跑通并复现论文数字 |

## 跨章节全局规则
- **数字口径一致**：Abstract、Intro 的贡献句、Experiments 正文、Conclusion 中出现的同一数字与对比基线必须完全一致；以实验主表为唯一真相来源。
- **不过度拔高（overclaim）**：任何 claim 都要能在正文找到证据；Method 不下 Results 的结论，Conclusion 不引入新主张。
- **分工不重复**：Abstract 讲“做了什么”，Intro 讲“为什么非做不可”，Method 讲“怎么做”，Experiments 讲“凭什么成立”，Conclusion 做收束定调——不得互相复述。
- **核心证据留在正文**：支撑核心主张的实验必须在正文，附录只放破坏主线流畅性但影响可复现性的内容。
- **AI 辅助边界**：可以让模型润色句式、压缩、检查逻辑衔接；但数字、基线、引用条目、公式推导与超参数必须人工核对——模型容易“圆”数字、补出不存在的方法或文献。
- **工作顺序**：正文定稿后再写 Abstract 与 Conclusion；引用在调研阶段就边读边记。

## 输出格式
- 每章的具体输出格式以对应 `references/*.md` 的「输出格式」一节为准。
- 结束时给一段简短的“审稿人视角”点评，指出当前版本最容易被打回的地方。
- 信息不足时列出待补充项，**不要臆测数字、基线或文献**。
