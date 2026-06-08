# write-like-human-zh

面向中文技术写作的 Codex skill。它用于审核、改写或起草中文代码注释、架构文档、技术文档、README、设计说明、接口文档和 PR 描述，让文本更像工程师写给工程师。

## 适用场景

- 去掉中文技术文档里的 AI 味、营销腔、论文腔和套话。
- 改写代码注释，让注释解释原因、边界和副作用，而不是复述代码。
- 改写架构说明，把“高可用、可扩展、灵活”落到具体机制、约束和取舍。
- 起草 README、接口文档、设计说明和 PR 描述。

## 安装

### 用 npx skills 安装

推荐用 `skills` CLI 安装。它会从 GitHub 仓库中发现 `SKILL.md`，并安装到目标 agent 的 skills 目录。

全局安装到 Codex：

```bash
npx skills add <owner>/<repo> --skill write-like-human-zh --agent codex --global --yes
```

安装到当前项目的 Codex skills 目录：

```bash
npx skills add <owner>/<repo> --skill write-like-human-zh --agent codex --yes
```

也可以直接指定仓库里的 skill 路径：

```bash
npx skills add https://github.com/<owner>/<repo>/tree/main/write-like-human-zh --agent codex --global --yes
```

安装后重启 Codex。

### 用 Codex skill installer 安装

如果你的 Codex 环境支持从 GitHub 安装 skill，可以使用仓库路径安装：

```bash
python "${CODEX_HOME:-$HOME/.codex}/skills/.system/skill-installer/scripts/install-skill-from-github.py" \
  --repo <owner>/<repo> \
  --path write-like-human-zh
```

安装后重启 Codex。

### 手动安装

也可以直接把 `write-like-human-zh` 目录复制到本地 Codex skills 目录：

```bash
git clone https://github.com/<owner>/<repo>.git
cp -a <repo>/write-like-human-zh ~/.codex/skills/write-like-human-zh
```

安装后重启 Codex。

## 使用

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
write-like-human-zh/
├── SKILL.md
├── agents/
│   └── openai.yaml
└── references/
    ├── examples.md
    ├── phrases.md
    ├── structures.md
    └── technical-docs.md
```

## 设计原则

- 能删就删，不能删就换成具体技术事实。
- 不默认扩写，不制造不存在的收益、性能或实现细节。
- 保留必要术语、代码名、接口名、配置名和错误信息。
- 优先输出短、直接、可执行的中文。

## License

MIT
