# 研究依据

本页供修订规则和设计评测时参考。日常回复只需使用核心规则。

## renwei 的中文知识区口播研究

以提交 `cc0005b13f335bd577abda20f83bee852ce4585d` 为准。作者从 34 个账号采集 102 篇口播，每篇取前 1500 字，配对 Claude Opus 根据同一提纲写出的稿件。两组统一断句，72 对用于分析，30 对留作验证。作者报告，在 50 个题目上使用旧规则后，38 个稳定差异指标中有 22 个离真人口播更远。这些数字来自作者的分析。[统计结论](https://github.com/syydaniel/renwei/blob/cc0005b13f335bd577abda20f83bee852ce4585d/reference/真人对AI数据.md) · [旧规则的反效果](https://github.com/syydaniel/renwei/blob/cc0005b13f335bd577abda20f83bee852ce4585d/reference/改过头.md)

该项目让作者指出具体问题并提供自己的说法，积累足够多的反例后再归纳规则。本 Skill 借鉴这一流程，并把正常表达加入回归对照，检查规则会不会让原先清楚的句子变得生硬。词汇、句长和配音规则服务于原项目的口播场景。其分类器基于特定口播样本和模型，仓库未报告真人盲测结果。[改稿流程](https://github.com/syydaniel/renwei/blob/cc0005b13f335bd577abda20f83bee852ce4585d/SKILL.md) · [表达库模板](https://github.com/syydaniel/renwei/blob/cc0005b13f335bd577abda20f83bee852ce4585d/templates/我的表达库.md) · [分类器说明](https://github.com/syydaniel/renwei/blob/cc0005b13f335bd577abda20f83bee852ce4585d/score/README.md)

## 英文模型文本中的理解难度

Thomas Hikaru Clark、Matias B. Martin 和 Kyle Mahowald，*Why is AI-generated language so hard to understand?*，arXiv v1，2026-10-21。第一项实验考察英文聊天、编程会话和作文中的语言特征，使用人类语料及往返翻译得到的改写作参照。多数前沿模型比往返翻译稿更常使用一些与理解困难相关的结构，模型间也有明显差异。第二项实验对 Qwen2.5-1.5B-Instruct 单独进行强化学习，用结构化事件生成英文句子。加入长度惩罚后，模型更倾向于选择较短的句式，部分偏好也出现在训练未包含的结构中。[论文第 3、4、7 节](https://arxiv.org/pdf/2610.29162v1)

作者提出，训练中的信息密度压力可能促成部分现象。实验展示了这种机制可以发生，前沿模型在实际训练中为何形成这些习惯仍待验证。分析限于英文、部分模型及有限的对话主题和代码仓库，难度主要通过语言特征衡量。本 Skill 据此提出一个待验证的中文假设：说全动作、对象和必要关系，可以减少读者自行补全信息的负担。

这些来源没有验证固定词频、句长或 AI 检测分数能代表中文 Agent 回复的可读性。规则是否有效，仍需用中文任务比较实际回复，并记录读者的判断。[评测说明](../evals/rubric.md)
