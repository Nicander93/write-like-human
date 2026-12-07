# write-like-human-zh

用于日常中文 Agent 回复和技术写作。它帮助 Agent 说清动作、条件和理由，保留必要的技术细节，减少读者反复阅读的地方。

## 适用场景

- 回答技术问题，说明开发进度、执行结果和错误原因。
- 去掉中文技术文档里的 AI 味、营销腔、论文腔和套话。
- 改写代码注释，在保留项目注释规范和技术事实的前提下，去掉 AI 味、空话和机械复述。
- 改写架构说明，把“高可用、可扩展、灵活”落到具体机制、约束和取舍。
- 起草 README、接口文档、设计说明和 PR 描述。

## 安装

### 用 npx skills 安装

推荐用 `skills` CLI 安装。它会从 GitHub 仓库中发现 `SKILL.md`，并安装到目标 agent 的 skills 目录。


```bash
npx skills add Nicander93/write-like-human
```

全局安装到指定 agent：

```bash
npx skills add Nicander93/write-like-human --skill write-like-human-zh --agent <agent> --global --yes
```

安装到当前项目的指定 agent skills 目录：

```bash
npx skills add Nicander93/write-like-human --skill write-like-human-zh --agent <agent> --yes
```

也可以直接指定仓库里的 skill 路径：

```bash
npx skills add https://github.com/Nicander93/write-like-human --agent <agent> --global --yes
```

安装后重启对应 agent。


### 手动安装

也可以直接把仓库目录复制到目标 agent 的 skills 目录：

```bash
git clone https://github.com/Nicander93/write-like-human.git
cp -a write-like-human <skills-dir>/write-like-human-zh
```

Codex 示例：

```bash
git clone https://github.com/Nicander93/write-like-human.git
cp -a write-like-human ~/.codex/skills/write-like-human-zh
```

安装后重启对应 agent。

## 使用

如果希望 Agent 在日常对话中默认使用，可以将下面这段加入它支持的全局指令文件，例如 `AGENTS.md`。

```markdown
向用户输出中文回复时，遵循 write-like-human-zh Skill 的表达原则。
发送前快速检查有没有影响理解的用词、句子或省略。
保留读者理解所需的动作、对象和条件。
简单且清楚的回复可以直接发出，检查过程无需展示。
```

先安装 Skill。具体加载方式取决于 Agent 设置，日常使用只需读取 `SKILL.md`。

显式调用：

```text
$write-like-human-zh 帮我把这段 README 去 AI 味：

在当今快速发展的技术环境中，本项目致力于打造一套开箱即用、灵活高效的内容处理解决方案，帮助开发者显著提升工作效率。
```

也可以用于审核：

```text
$write-like-human-zh 审核下面这段架构说明，指出哪里像 AI 写的，并给出改写稿。
```

## 目录

```text
.
├── SKILL.md
├── README.md
├── LICENSE
├── evals/
│   ├── cases.jsonl
│   └── rubric.md
└── references/
    ├── examples.md
    ├── maintenance.md
    └── research.md
```

## 设计原则

- 删除重复和空泛的表述，用已有事实说明必要细节。
- 不默认扩写，不制造不存在的收益、性能或实现细节。
- 保留必要术语、代码名、接口名、配置名和错误信息。
- 篇幅随任务而定，保留读者理解和操作所需的信息。

## License

MIT
