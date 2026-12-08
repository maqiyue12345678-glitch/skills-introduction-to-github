# Language Learning Materials Skill

面向 DeepSeek Harness（DSH）的轻量级英语/德语学习材料生成 Skill。

## 工作方式

用户提供当次学习内容，Skill 分析后生成记忆材料、主动提取练习、答案与解析。用户对生成质量提出反馈后，可以迭代 Skill 的生成规则。

## 明确不包含

- 词汇知识库
- 学习者档案
- 复习数据库或学习记录
- 自动存储用户每次提供的学习内容

## 安装到 DSH

将整个 `language-learning-materials` 文件夹放入任一 DSH 可扫描的 Skill 根目录，例如：

- 项目级：`<projectRoot>/.dsh/skills/`
- 用户级：`~/.dsh/skills/`
- 或已配置的自定义 Skill 目录

保持目录结构：

```text
language-learning-materials/
├── SKILL.md
├── README.md
└── CHANGELOG.md
```

不要再额外套一层同名目录。DSH 本地文件系统 Skill Provider 会发现扫描根目录下一层目录中的 `SKILL.md`。

## Front Matter

`SKILL.md` 使用 DSH 支持的 YAML Front Matter：
- 必填：`name`、`description`
- 可选：`whenToUse`、`metadata`
- `name` 使用 kebab-case
- 未设置 `disable-model-invocation` 和 `user-invocable`，保留 DSH 默认允许模型调用和用户调用的行为

## 如何迭代

当你明确希望某条反馈成为长期规则时，对 Agent 说：“把这条反馈沉淀到 Skill 规则里。”

Agent 应修改 `SKILL.md`，并在 `CHANGELOG.md` 记录修改。建议把目录放进 Git 仓库，用 `git diff` 查看变化、用提交记录追踪版本。

注意：Skill 文件不会自动赋予 Agent 文件写入或 Git 权限。实际修改能力取决于 DSH 当前配置的工具和授权。
