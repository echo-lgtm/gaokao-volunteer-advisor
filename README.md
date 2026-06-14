# 高考志愿填报顾问 Skill

这是一个面向中国高考志愿填报场景的 Codex Skill，用于辅助分析考生画像、院校专业选择、招生数据核验、位次解读和“冲稳保兜底”风险分层。

它适合用于：

- 高考志愿填报初筛。
- 根据省份、分数、位次和选科生成候选院校专业组。
- 审核已有志愿草稿，排查选科、调剂、校区、学费、招生章程等风险。
- 对比院校、专业、城市、就业方向和录取风险。

## 安装到 Codex

将 skill 目录复制到 Codex skills 目录：

```bash
mkdir -p ~/.codex/skills
cp -R gaokao-volunteer-advisor ~/.codex/skills/
```

然后在 Codex 中使用：

```text
使用 $gaokao-volunteer-advisor 帮我做一份高考志愿方案。
我是江苏考生，2026 年，物理类，分数 620，位次 13000，想学计算机/电子信息/人工智能，能接受省外，风险偏好均衡。
```

## 安装到兼容 Skill 的工具

如果你的工具支持 `SKILL.md` 格式，可以把 `gaokao-volunteer-advisor/` 目录复制到对应的 skills 目录。例如：

```bash
mkdir -p ~/.workbuddy/skills
cp -R gaokao-volunteer-advisor ~/.workbuddy/skills/
```

不同工具可能只读取 `SKILL.md` 和 `references/`，而忽略 `agents/openai.yaml`。这不会影响 skill 的核心使用。

## 目录结构

```text
gaokao-volunteer-advisor/
├── SKILL.md
├── agents/
│   └── openai.yaml
└── references/
    ├── data-sources.md
    └── output-templates.md
```

## 核心原则

这个 skill 不把高考志愿填报当作“确定性录取预测”，而是作为高风险决策辅助处理：

- 优先使用省教育考试院、阳光高考、院校招生办等官方来源。
- 优先用位次进行跨年比较，不只看裸分。
- 明确区分已核验事实、估算判断和待核验事项。
- 不承诺“一定录取”或“稳上”。
- 对选科要求、招生章程、专业组构成、调剂、校区、学费和中外合作办学保持审慎。

## 示例输出

skill 通常会输出：

- 考生画像摘要。
- 院校/专业组候选表。
- 冲、稳、保、兜底风险分层。
- 已核验来源。
- 待核验数据。
- 主要风险。
- 下一步官方核验清单。

## 免责声明

高考招生政策、招生计划、投档线、录取规则和院校专业组每年都可能变化。该 skill 只能作为志愿填报辅助工具，不能替代省教育考试院、高校招生章程、招生计划书和正式志愿填报系统中的官方信息。
