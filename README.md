# Daggerheart 翻译工具集

[![License: MITNC-1.0](https://img.shields.io/badge/License-MITNC--1.0-red.svg)](https://github.com/the-shop/mitnc/blob/main/LICENSE)

Daggerheart TTRPG 内容的翻译技能合集。英文 PDF/DOCX 输入，中文 Markdown + 结构化 JSON 输出。

## 目录

```
skills/                           # 技能源码
  daggerheart-translation-pipeline/  # 12 步翻译管线（主入口）
  daggerheart-md-converter/          # PDF/DOCX → 原始 Markdown
  daggerheart-md-format-fixer/       # 原始 Markdown → 标准原文 Markdown
  daggerheart-chinese-writing/      # 中文行文规范
  daggerheart-glossary-extractor/   # 文档术语提取
  daggerheart-term-checker/         # 术语审阅报告与清标记
  daggerheart-json-formatter/      # 译文 → 结构化 JSON
project/
  example/                        # 翻译项目模板（复制以新建项目）
```

## 安装

直接 clone，让你的 AI 助手完成安装（详见 `AGENTS.md`）：

```bash
git clone https://github.com/ZZZZzzzzac/Daggerheart-translator.git
```

然后告诉 AI："安装 Daggerheart-translator skills"。

## 使用

1. 复制 `project/example/` 为 `project/<你的项目名>/`
2. 将待翻译的 PDF/MD 文件放入项目的 `source/` 子目录
3. 在项目目录下告诉 AI："加载 daggerheart-translation-pipeline skill，翻译这个文件"

当前管线会在分块翻译后保留术语标记，先生成术语审阅报告，再批量清除标记并继续合并、校验、JSON 提取。

## 两阶段翻译与交付检查

两阶段翻译、中文交付门禁、PBRES 原名表和可选名称/数量检查已纳入 main。入口与操作见 [两阶段翻译说明](experiments/context_contract/README.md)。这些工具仍须显式调用；默认 skill 仍执行上述 12 步管线，安装范围仍为 `skills/`。`experiments/` 保留现有路径以兼容调用，`recovery/` 仅为历史归档，不安装或执行。

两阶段候选精修终稿不经 makeup 改写。门禁和合成回归只验证程序及基础交付约束，不证明语义、自然度或真实翻译质量优于旧流程；交付前仍需独立审阅。

## 通用译文审阅

加载 [daggerheart-translation-audit](skills/daggerheart-translation-audit/SKILL.md)：对已经取得的原文与译文规范配对、逐段语义抓虫，再生成精准高亮、可保存进度的HTML供人审阅。这个skill不负责取得文本。Daggerheart内容必须调用 `daggerheart-chinese-writing` 指导语言与术语。

脚本只校验本地审阅记录和证据、生成报告，不自动宣称完成语义审阅；报告勾选也不修改原译文。见[输入格式与合成示例](skills/daggerheart-translation-audit/references/paired-inputs.md)。

## 中文资源排版

加载 [daggerheart-resource-layout](skills/daggerheart-resource-layout/SKILL.md)：将已取得的中文 TRPG 正文与素材排成读者资源。默认双栏，按完整卡片组织内容，处理选项列表、局部强调和插图，并分别核验内容覆盖与实际导出页面。它不替代翻译管线，也不改写规则。

## 术语表分层

- `terms-core.json`：以原人工清洗表为基线，维护跨项目复用的游戏性与规则机制术语；不是 ParaTranz 的自动同步导出。
- `resources/term-groups.json`：按清单顺序加载 `default: true` 的分组；世界设定、玩家资源、敌人、环境和装备分别维护。
- `glossary/_glossary.json`：当前项目独有的人名、地名、组织及概念。官方战役框架名称统一使用默认分组 `worldbuilding.json`。
- `resources/scoped/`：按框架分别保存专属机制，保留原译名供对应项目选用，不默认加载。

详见 [术语范围与迁移说明](skills/daggerheart-translation-pipeline/resources/README.md)。

## 注意事项

1. 尽可能使用claude code或cli工具，codex会导致管线约束失效。
2. 运行前可以自行检查需要的Python库是否安装，运行过程中安装可能会导致下载慢或者额外的token消耗
3. 安装第一步所需的marker-pdf等ocr库时, 如果下载太慢或者总是出错. 建议换用线上的许多pdf转md工具, 比如paddle-ocr

## 适配其他 TTRPG

替换以下文件即可适配其他规则书：

- `skills/daggerheart-translation-pipeline/resources/terms-core.json` — 人工维护的规则核心术语表
- `skills/daggerheart-chinese-writing/REFERENCE.md` — 术语规范
- `skills/daggerheart-chinese-writing/匕语/` — 行文规范
- `skills/daggerheart-json-formatter/examples/template.md` — 输出模板

其余脚本通用，无需修改。

## License

本项目采用 [MIT + NO CLAUDE License (MITNC-1.0)](LICENSE)：以 MIT 风格条款授予使用、复制、修改、合并、发布、分发、再许可和出售的权利，但明确排除 Anthropic, PBC 及其关联方、代表其行事的个人，以及由其拥有、运营或控制的爬虫、训练与评测管线、产品、服务和模型；对这些排除方不授予任何许可，并保留全部权利（含文本与数据挖掘权）。该许可属于 source-available，不是 OSI 认证的开源许可。完整条款见 [LICENSE](LICENSE)，许可说明见 [the-shop/mitnc](https://github.com/the-shop/mitnc)。
