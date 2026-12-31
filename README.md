![像素糖小说Skill](banner.jpg)

# PixelCandy Novel Skill

中文网文创作流水线 Skill：平台池先行、黄金三章、去 AI 味手搓感、创作记忆五件套、钩子轮换、连贯性检查。

给 AI Agent（Claude Code / Codex / Muse 等支持 SKILL.md 的工具）用的生产流程，不是「一键写完整本」的魔法。

> 实话：工具不等于签约。签约看平台池、题材、黄金三章和数据。本技能只提高一致性、降低 AI 味、减少断更与前后矛盾，不保证过审、签约或收入。

## 内容

- **平台池先行**：扫榜选池、核投稿与合同规则、对标三本、概率说实话、一稿一投
- **黄金三章**：300 字内出麻烦、金手指有代价、简介封面先审、存稿再建书
- **去 AI 味**：保真改稿、删痕迹清单、补质地方法、五维自评验收
- **创作记忆五件套**：大纲 / 人物档案 / 事实词典 / 章节摘要 / 文风基准
- **钩子轮换**：十三式钩子编排与禁忌
- **连贯性检查**：数字、信息边界、人物、伏笔账、接缝五查 + 章节状态机
- **短篇模式**：导语三行冲突、短弧闭环、双门槛投稿

## 安装

把 `skills/pixelcandy-novel/` 目录复制到你的 Agent 技能目录，例如：

```bash
# Claude Code
cp -r skills/pixelcandy-novel ~/.claude/skills/

# 或克隆后按你的 Agent 文档放置
git clone https://github.com/shanaye990417/pixelcandy-novel-skill.git
```

不支持技能目录的 Agent，可直接把 `skills/pixelcandy-novel/SKILL.md` 全文贴进系统提示或项目说明。

## 使用

对 Agent 说：

- 「按 pixelcandy-novel 技能，先扫榜选池再开新书」
- 「用黄金三章标准审我的前三章」
- 「这章去 AI 味，保真改稿，五维自评」
- 「建创作记忆五件套，续写下一章并做连贯性检查」

每本书建议建项目包：`大纲.md`、`人物档案.md`、`章节摘要.md`、`文风基准.md`，模板见 `examples/`。

## 参考来源

原创整合，方法参考（未照抄原文）：

- [PenglongHuang/chinese-novelist-skill](https://github.com/PenglongHuang/chinese-novelist-skill)（MIT）
- [Yan-W-u/zh-novel-writing-toolkit](https://github.com/Yan-W-u/zh-novel-writing-toolkit)（MIT）

## License

MIT
