---
name: write-like-human-zh
description: Use this skill for Chinese technical writing that should sound like an engineer, including removing AI-like tone, reviewing, rewriting, or drafting Chinese code comments, architecture documents, technical docs, README sections, design notes, API docs, and PR descriptions.
---

# 中文技术写作去 AI 味

把中文技术内容改成工程师写给工程师的文本。重点是删空话、保准确、补主体、写清约束和取舍，不做营销化扩写。

## 工作模式

- **审核**：指出 AI 味、空泛表达、结构问题和技术信息缺口。用户只要求 review、审核、检查时使用。
- **改写**：保留原意和技术事实，输出更短、更自然、更具体的版本。用户要求润色、去 AI 味、改自然时使用。
- **起草**：根据用户给出的事实写出首稿。缺少事实时不要编造，用占位或明确说明需要补充的信息。

用户未指定模式时，默认输出“问题摘要 + 改写稿”。如果文本很短，可以只给改写稿。

## 核心流程

1. 判断文本类型：代码注释、架构文档、接口文档、README、设计说明、PR 描述或其他技术说明。
2. 删空话：删除宏大背景、套话、口号、伪总结、无信息量形容词。
3. 补主体：把“系统、方案、能力”这类泛称替换为具体组件、接口、数据、约束、失败条件或影响范围。
4. 保留技术信息：不删除版本、边界、异常、兼容性、性能数据、操作步骤和风险说明。
5. 改自然中文：用短句和主动表达，少用论文腔、营销腔、翻译腔。
6. 最终检查：确认没有新增不存在的技术细节，信息密度高于原文，结构足够克制。

## 评分门槛

输出前按 5 分制自检：

- 准确性：是否只基于已知事实。
- 密度：每句话是否提供技术信息或决策信息。
- 自然度：是否像工程师正常表达。
- 工程可读性：是否方便定位问题、方案、影响和风险。
- 结构克制：是否没有过度小标题、排比和总结升华。

任一项低于 4 分，继续删改。

## 按需加载参考

- 高频 AI 味短语和替换原则：读 `references/phrases.md`。
- 结构问题和技术文档骨架：读 `references/structures.md`。
- 文体准则，尤其是注释、架构文档、接口文档、README 和 PR 描述：读 `references/technical-docs.md`。
- 需要示例或校准风格时：读 `references/examples.md`。

## 输出要求

- 先给结论，再给改写或步骤。
- 不默认扩写，不制造不存在的收益、性能或实现细节。
- 能删则删，不能删则换成具体事实。
- 保留必要术语、代码名、接口名、配置名和错误信息。
- 对原文事实不足的位置，用“需要补充：...”说明，不替用户编。
