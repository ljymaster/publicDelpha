# 文献来源配置

本文档详细说明如何配置和使用三个主要文献来源：ArXiv MCP、PubMed MCP 和 Zotero。

## ArXiv MCP（预印本与最新研究）

### 用途
获取最新深度学习方法和前沿架构。

### 配置
```json
{
  "mcpServers": {
    "arxiv": {
      "command": "uvx",
      "args": ["arxiv-mcp-server"],
      "env": {
        "ARXIV_STORAGE_PATH": "~/.arxiv-mcp-server/papers"
      }
    }
  }
}
```

### GitHub
https://github.com/blazickjp/arxiv-mcp-server

### 可用工具
- `search_papers` - 按关键词、日期范围和分类搜索
- `download_paper` - 通过 arXiv ID 下载论文
- `list_papers` - 列出所有已下载论文
- `read_paper` - 阅读已下载论文内容

### 搜索策略
```
查询："[主题] AND (segmentation OR detection OR classification)"
分类：cs.CV, eess.IV, cs.LG
日期：最近2-3年的最新方法
最大结果数：每次查询50-100篇
```

### 示例查询
- "medical image segmentation transformer"
- "coronary artery deep learning"
- "CT scan neural network"
- "cardiac MRI deep learning"

### 工作流程
1. 使用 `search_papers` 搜索主题关键词
2. 审查标题和摘要的相关性
3. 使用 `download_paper` 下载关键论文
4. 使用 `read_paper` 提取方法细节

---

## PubMed MCP（生物医学文献）

### 用途
获取临床验证研究和医学背景文献。

### 配置
```json
{
  "mcpServers": {
    "pubmedmcp": {
      "command": "uvx",
      "args": ["pubmedmcp@latest"],
      "env": {
        "UV_PRERELEASE": "allow",
        "UV_PYTHON": "3.12"
      }
    }
  }
}
```

### GitHub
https://github.com/grll/pubmedmcp

### 搜索策略
- 使用 MeSH 主题词获得精确结果
- 按发表类型过滤（综述、临床研究）
- 专注于临床结果和验证

### 示例 MeSH 查询
- "Deep Learning"[MeSH] AND "Coronary Vessels"[MeSH]
- "Image Processing, Computer-Assisted"[MeSH] AND "Tomography, X-Ray Computed"[MeSH]
- "Deep Learning"[MeSH] AND "Diagnostic Imaging"[MeSH]

### 工作流程
1. 构建 MeSH 查询
2. 按发表类型和日期过滤
3. 导出相关研究到 Zotero

---

## Zotero 集成（文献管理）

### 用途
管理现有文献库和组织收集的参考文献。

### API 访问
```bash
# 列出收藏夹
curl -s "http://localhost:23119/api/users/[USER_ID]/collections"

# 获取收藏夹中的项目
curl -s "http://localhost:23119/api/users/[USER_ID]/collections/[KEY]/items"
```

### 提取字段
- title（标题）
- abstractNote（摘要）
- date（日期）
- creators（作者）
- publicationTitle（期刊名）
- DOI（数字对象标识符）

### Zotero-MCP
或者使用 Zotero-MCP，但需要用户提前进行手动配置。

### 工作流程
1. 连接到 Zotero API 或使用 Zotero-MCP
2. 按主题浏览现有收藏
3. 导出元数据用于引文管理

---

## 来源选择指南

| 来源 | 最适用 | 优势 | 典型使用场景 |
|--------|----------|-----------|--------------|
| **ArXiv** | 最新方法、深度学习进展 | 预印本、快速获取、CS/AI 专注 | 寻找最新架构、Transformer方法 |
| **PubMed** | 临床验证、医学背景 | 同行评审、MeSH 索引、临床 | 寻找临床验证研究、医学背景 |
| **Zotero** | 有序收藏、现有文献库 | 本地管理、注释、PDF | 管理已收集文献、现有收藏 |

---

## 推荐收集策略

### 文献收集目标
- **ArXiv 搜索**：50-100篇最新方法和架构
- **PubMed 搜索**：30-50篇临床验证研究
- **Zotero 检查**：现有相关收藏
- **WebSearch 补充**：IEEE、Springer、Google Scholar

### 分类组织
创建文献矩阵：

| 类别 | 子类别 | 关键论文 | 数量 | 来源 |
|----------|-------------|------------|-------|--------|
| 方法  | CNN/U-Net   | [引用]     | N     | ArXiv  |
| 方法  | Transformer | [引用]     | N     | ArXiv  |
| 临床 | 验证  | [引用]     | N     | PubMed |
| 数据集 | 公开      | [引用]     | N     | 综合  |

### 差距分析
1. 识别缺失的主题或时间段
2. 进行定向搜索填补空白
3. 确保覆盖所有重要方法类别
