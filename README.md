# cn-doc-delivery-spec

[![CI](https://github.com/SJLH2004/cn-doc-delivery-spec/actions/workflows/ci.yml/badge.svg)](https://github.com/SJLH2004/cn-doc-delivery-spec/actions/workflows/ci.yml)
![CI coverage](https://img.shields.io/badge/CI-Linux%20%2B%20Windows-informational)
![License](https://img.shields.io/badge/license-MIT-green)

**中文正式文书 / 数据整理的交付规范：忠实原文、格式保真、可二次编辑。**

### English overview

A delivery spec for Chinese formal documents and data cleanup: stay faithful to the source,
preserve formatting, third-person voice, fixed category order, and always deliver editable
artifacts (`.docx` / `.xlsx` / scripts) — plus a pre-delivery checklist.

写给「让 AI 帮忙处理正式材料」的场景。它约束的不是文采，而是**不出错**：
不改写事实、不擅自改格式、不臆测空缺、交付物必须能继续编辑。

可当作 agent skill 使用，也可以直接当人工检查清单。

---

## 六条核心原则

1. **先解析，后生成。** 先输出要点/结构/格式要求/不确定处，确认后再产出成品。
2. **忠实原文。** 允许提炼、摘要、结构重排、纠错别字；禁止改写措辞、增删事实、补原文没有的论述。
3. **格式保真。** 用户给的参数 > 官方规范 > 源文件既有格式 > 通用惯例。字体、字号、边距、配色（含色值）、色彩模式、页面尺寸、文件名，未经允许一律不动。
4. **数据整理固定格式。** 类别顺序不合并、不新增、不调层级；一律第三人称；空值不臆测。
5. **结构化产物优先。** 文书给 `.docx`、表格给带公式的 `.xlsx`、流程给可运行脚本；不要用截图或「复制这段文字」凑数。
6. **不确定就标出来。** 拿不准的事实宁可留空标注，也不要自己填。

## 适用 / 不适用

| 适用 | 不适用 |
|---|---|
| 党建 / 行政文书、考察材料、党员档案纠错 | 创意写作、文案润色、需要「更好看」的表达 |
| 按大赛 / 官方规范产出参赛文件 | 没有规范可依、可以自由发挥的设计稿 |
| 数据整理、名单迁移、字段一致性核对 | 需要推断缺失信息的场景（应当先问） |
| 需要 Word / Excel / 脚本等可编辑交付物 | 只要一张效果图的任务 |

## 使用方式

**方式一：作为 agent skill**

把本目录放到 SKILL.md 兼容的技能目录（如 `~/.dsh/skills/` 或 `~/.workbuddy/skills/`），
agent 在文书/数据任务里会按需加载。

**方式二：人工检查清单**

直接看 [`SKILL.md`](SKILL.md) 末尾的「交付前自检清单」，逐条打勾。

## 交付前自检（节选）

- [ ] 事实与原文逐句对得上，无新增论断
- [ ] 分类顺序、人称、称谓全部符合要求
- [ ] 字体 / 字号 / 边距 / 配色 / 色彩模式与规范一致
- [ ] 版面：对齐、出血、安全区、页眉页脚、页码
- [ ] 文件能正常打开、公式能算、脚本能跑
- [ ] 文件名与目录未被擅自改动

## 自测

```bash
python selftest.py
```

检查 frontmatter 完整性、必备章节、README 链接、以及是否混入个人路径/身份信息。

## 许可

MIT —— 见 [LICENSE](LICENSE)。规范本身可自由引用与修改。