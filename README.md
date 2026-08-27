# 巾神言语理解 Skill

这是一个用于 Codex 的行测言语理解 Skill。它可以从题目截图中识别题型，并输出答案、决定性信号、解题路径、选项排除、易错点和迁移规则。

## 安装

在 Codex 中发送：

```text
请从下面的 GitHub 仓库安装 jinshen-verbal Skill：
https://github.com/dekern7979/jinshen-verbal-skill
```

安装后调用：

```text
$jinshen-verbal 请分析这道言语理解题。
```

也可以直接上传题目截图并说：

```text
请使用巾神言语理解 Skill，先识别题型，再给出答案、最短解法、选项排除和易错点。
```

## 内容结构

```text
jinshen-verbal/
├── SKILL.md
├── agents/openai.yaml
└── references/
    ├── verbal-methods.md
    ├── decision-trees.md
    ├── error-patterns.md
    ├── evidence-levels.md
    └── validation-cases.md
```

本仓库只包含二次整理后的方法规则和验证协议，不包含原始课程、PDF、视频、整套题本、私人网盘目录或账号授权信息。

## 调用名

- 展示名：巾神言语理解 Skill
- 内部名：`jinshen-verbal`
- Codex调用：`$jinshen-verbal`
