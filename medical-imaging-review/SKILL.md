---
name: medical-imaging-review
description: 医学影像AI文献综述写作技能。用于撰写CT、MRI、X射线成像领域的分割、检测、分类等主题的综述论文、系统评价或文献分析。触发关键词："review paper", "survey", "literature review", "综述", "医学影像综述", "深度学习综述"。
allowed-tools:
  - Read
  - Write
  - Edit
  - Glob
  - Grep
  - Bash
  - WebSearch
  - WebFetch
  - TodoWrite
---

# 医学影像AI文献综述写作技能

用于撰写医学影像人工智能领域综合性文献综述的系统化工作流程。

## 快速开始（3步）

### 1. 初始化项目

创建三个核心文件：
- `CLAUDE.md` - 写作指南和术语规范
- `IMPLEMENTATION_PLAN.md` - 分阶段执行计划
- `manuscript_draft.md` - 主手稿文档

模板位置：`assets/templates/`

### 2. 遵循7阶段工作流

| 阶段 | 说明 | 详情 |
|------|------|------|
| 1 | 项目初始化 | 创建核心文件 |
| 2 | 文献收集 | ArXiv + PubMed + Zotero |
| 3 | 大纲开发 | 定义论文结构 |
| 4 | 逐节写作 | 使用标准模板 |
| 5 | 表格图表 | 创建必需表格 |
| 6 | 质量保证 | 检查清单验证 |
| 7 | 增量更新 | 新文献整合 |

→ **详细工作流**：见 [references/workflow.md](references/workflow.md)

### 3. 使用标准模板

- CLAUDE.md 模板：`assets/templates/CLAUDE.md.template`
- 实施计划模板：`assets/templates/IMPLEMENTATION_PLAN.md.template`

## 核心写作原则

### 写作风格
- 使用**模糊限制语**："可能"、"表明"、"似乎"
- 避免绝对化表述：绝不说"X是最好的方法"
- 每个论断都需要引用支持

### 必需元素
- **要点框**（Key Points，3-5个要点）
- **对比表格**（每个主要章节）
- **性能指标**（统一格式：Dice: 0.XXX, HD95: X.XX mm）
- **主题分类的参考文献**（通常80-120篇）

### 段落结构
1. 主题句（核心论点）
2. 支持证据（引用 + 数据）
3. 分析（批判性评价）
4. 过渡到下一段落

## 文献来源配置

**ArXiv MCP**（最新深度学习方法）
- 搜索：cs.CV, eess.IV, cs.LG
- 日期范围：最近2-3年
- 详见 [references/sources.md](references/sources.md)

**PubMed MCP**（临床与生物医学文献）
- 使用 MeSH 主题词
- 过滤：综述、临床研究
- 详见 [references/sources.md](references/sources.md)

**Zotero**（文献管理）
- API：http://localhost:23119/api/users/[USER_ID]/
- 详见 [references/sources.md](references/sources.md)

## 标准综述结构

```markdown
# [标题]: 研究现状与未来方向

## 要点
- [3-5个总结主要发现的要点]

## 摘要

## 1. 引言
### 1.1 临床背景
### 1.2 技术挑战
### 1.3 范围与贡献

## 2. 数据集与评估指标
### 2.1 公开数据集（表1）
### 2.2 评估指标

## 3. 深度学习方法
### 3.1 [类别1]
### 3.2 [类别2]
...（表2：方法对比）

## 4. 下游应用

## 5. 商业产品与临床转化
（表3：商业产品，如适用）

## 6. 讨论
### 6.1 当前局限性
### 6.2 未来方向

## 7. 结论

## 参考文献
```

## 参考资料导航

| 文件 | 内容 | 使用场景 |
|------|------|----------|
| [references/workflow.md](references/workflow.md) | 7阶段详细工作流 | 需要完整流程说明时 |
| [references/domains.md](references/domains.md) | 领域特定方法分类 | 按医学领域查找方法时 |
| [references/sources.md](references/sources.md) | 文献来源配置详情 | 配置ArXiv/PubMed/Zotero时 |

## 质量检查清单

完成前验证：
- [ ] 要点框存在（3-5个要点）
- [ ] 每个主要章节都有表格
- [ ] 每个方法类别都有局限性分析
- [ ] 全文术语统一
- [ ] 适当使用模糊限制语
- [ ] 80-120篇参考文献，按主题组织
- [ ] 图表占位符带有说明文字

## 使用方式

当用户请求撰写文献综述时：
1. 识别触发词："review paper", "survey", "literature review", "综述"
2. 确认医学影像领域：CT, MRI, X射线等
3. 按照7阶段工作流执行
4. 使用 assets/templates/ 中的模板
