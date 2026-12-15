# answer-me-with-html

把回答做成一页可视化 HTML 说明页的 Muse Skill：模型写一份短 Markdown 草稿，本地 CLI（scripts/am.mjs，零依赖 Node）生成一页排版好的 HTML——讲原理、流程/架构、对比取舍、诊断排查、表格清单都比纯文字清楚。还支持生成讲解视频（可选配音）。

## 安装（给 Muse / Agent）

把本仓库克隆到你的 custom-skills 目录即可：

```bash
git clone https://github.com/oeaf/answer-me-with-html ~/workspace/custom-skills/local-answer-me-with-html
```

或手动下载 SKILL.md、skill.yaml、scripts/am.mjs 放到 `~/workspace/custom-skills/local-answer-me-with-html/`（保持 scripts 子目录）。

验收：`node ~/workspace/custom-skills/local-answer-me-with-html/scripts/am.mjs --help` 能输出用法即装好。

## 用法

见 SKILL.md。触发场景：解释原理/流程/架构、对比决策、诊断排查、带表格或分段的回答，或用户说「画个图/讲讲原理/没看懂」。
