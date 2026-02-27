# Notion 同步指南

本文档介绍如何将 Obsidian 格式的高频做市知识库同步到 Notion。

## 为什么需要同步到 Notion？

| Obsidian | Notion |
|---------|--------|
| 本地优先，速度快 | 云端同步，随处访问 |
| 知识图谱可视化 | 团队协作友好 |
- 双向链接构建知识网络 | 数据库视图方便管理 |
| 适合深度编辑 | 适合分享和展示 |
| LaTeX 公式渲染优秀 | 移动端体验更好 |

**推荐工作流**：
- **日常使用**：在 Obsidian 中编辑、思考、整理
- **分享协作**：同步到 Notion，与团队共享或在移动端查看

## 同步方式

### 方式一：Notion Enhanced 插件（推荐）

**优点**：自动化程度高，保留格式
**缺点**：需要配置，可能有格式损失

#### 安装步骤

1. **安装插件**
   - 在 Obsidian 中：Settings -> Community Plugins
   - 搜索 "Notion Enhanced"
   - 安装并启用

2. **获取 Notion Integration Token**
   - 访问 [Notion Developers](https://www.notion.so/my-integrations)
   - 创建新的 Integration
   - 复制 Internal Integration Token

3. **配置插件**
   - 在 Obsidian 中粘贴 Token
   - 选择要同步的文件夹（如 `docs/`）

4. **执行同步**
   - 右键文件或文件夹
   - 选择 "Upload to Notion"

#### 格式转换注意事项

| Obsidian | Notion | 备注 |
|----------|--------|------|
| `[[链接]]` | Notion 链接 | 需要配置转换规则 |
| `$...$` 公式 | LaTeX 块 | Notion 支持 LaTeX |
| `#标签` | 无直接对应 | 可转换为属性 |
| 嵌入代码 | 代码块 | 保留格式 |
| 本地图片 | 上传到 Notion | 自动转换 |

**建议**：
- 定期同步（如每周一次）
- 重要更新后手动同步
- 首次同步前先测试小部分内容

### 方式二：手动复制粘贴

**优点**：简单直接，完全控制
**缺点**：效率低，不适合大量内容

#### 适用场景
- 只需同步少量文档
- 对格式要求很高
- 不经常同步

#### 操作步骤

1. **复制 Obsidian 内容**
   - 使用阅读模式（Ctrl/Cmd + R）查看渲染效果
   - 选择并复制内容

2. **粘贴到 Notion**
   - 创建新页面
   - 粘贴内容（Notion 会自动识别格式）

3. **手动调整**
   - 修复公式格式
   - 调整链接
   - 上传图片

#### 快速复制技巧

- **复制 Markdown 源码**：
  - Obsidian：View -> Source Mode
  - 使用 [Marktext](https://marktext.cc/) 或 [Typora](https://typora.io/) 粘贴
  - 导出为 Notion 格式

- **保留公式**：
  - 行内公式：Notion 使用 `/math` 输入
  - 块级公式：复制 LaTeX 代码，在 Notion 中创建数学块

### 方式三：自动化脚本

**优点**：可定制，批量处理
**缺点**：需要编程，维护成本

#### Python 脚本示例

```python
import os
import re
from pathlib import Path

def convert_obsidian_to_notion(content):
    """转换 Obsidian 格式到 Notion 兼容格式"""
    # 转换双向链接 [[...]] 为普通文本
    content = re.sub(r'\[\[(.*?)\]\]', r'\1', content)

    # 转换标签 #... 为无格式
    content = re.sub(r'#(\S+)', r'\1', content)

    # 保留 LaTeX 公式（Notion 支持）
    # 行内公式 $...$ 和块级公式 $$...$$ 保持不变

    return content

def process_folder(obsidian_path, notion_path):
    """批量处理文件夹"""
    obsidian_dir = Path(obsidian_path)
    notion_dir = Path(notion_path)

    for md_file in obsidian_dir.rglob('*.md'):
        # 读取 Obsidian 文件
        with open(md_file, 'r', encoding='utf-8') as f:
            content = f.read()

        # 转换格式
        notion_content = convert_obsidian_to_notion(content)

        # 保存到 Notion 目录
        relative_path = md_file.relative_to(obsidian_dir)
        output_file = notion_dir / relative_path

        output_file.parent.mkdir(parents=True, exist_ok=True)
        with open(output_file, 'w', encoding='utf-8') as f:
            f.write(notion_content)

# 使用示例
process_folder('docs/', 'notion_export/')
```

**注意**：
- 此脚本只做基础转换
- 实际使用需要结合 Notion API
- 复杂格式可能需要手动调整

## 格式转换指南

### 链接转换

| Obsidian | Notion | 转换方法 |
|----------|--------|----------|
| `[[文档名]]` | `[文档名]()` | 使用 Notion Enhanced 插件自动转换 |
| `[[文档名\|别名]]` | `[别名]()` | 插件自动处理 |

### 公式转换

Obsidian 和 Notion 都支持 LaTeX，语法略有不同：

#### 行内公式
- **Obsidian**：`$E[r] = \mu$`
- **Notion**：在文本中输入 `/math`，然后输入公式

#### 块级公式
- **Obsidian**：
  ```
  $$
  E[r] = \sum_{i} p_i r_i
  $$
  ```
- **Notion**：输入 `/math` 块，粘贴 LaTeX 代码

**建议**：在 Obsidian 中使用标准 LaTeX 语法，同步到 Notion 时只需复制粘贴。

### 代码块

两者都支持标准 Markdown 代码块：

````markdown
```python
def market_making():
    pass
```
````

Notion 会自动识别并高亮语法。

### 表格

标准 Markdown 表格语法在两者中通用：

```markdown
| 参数 | 含义 | 典型值 |
|-----|------|-------|
| γ | 风险厌恶系数 | 0.1-1.0 |
| σ | 波动率 | 0.02 |
```

### 标签

Obsidian 的标签系统（`#标签`）在 Notion 中无直接对应。替代方案：

1. **转换为页面属性**：使用 Notion Enhanced 插件
2. **手动添加属性**：在 Notion 中添加 Properties
3. **转换为普通文本**：使用脚本去除 `#` 符号

## 同步策略建议

### 选择性同步

不同内容类型使用不同同步策略：

| 内容类型 | 同步方式 | 频率 |
|---------|---------|------|
| 01-基础概念 | 完整同步 | 更新时同步 |
| 02-策略与算法 | 完整同步 | 更新时同步 |
| 03-风险管理 | 完整同步 | 更新时同步 |
| 05-实践案例 | 选择性同步 | 重要案例同步 |
| 06-研究论文 | 摘要同步 | 仅同步总结 |
| 08-临时思考 | 不同步 | - |

### 同步时机

- **定期同步**：每周一次，同步本周更新
- **即时同步**：重要文档完成后立即同步
- **版本控制**：在 Git commit 之前检查是否需要同步

### 冲突处理

如果在 Obsidian 和 Notion 中都修改了同一文档：

1. **以 Obsidian 为主**：Obsidian 是主编辑器，Notion 仅用于展示
2. **时间戳比较**：比较修改时间，保留最新版本
3. **手动合并**：对于重要文档，手动比较并合并

## Notion 页面组织建议

### 数据库结构

在 Notion 中创建知识库数据库：

| 属性 | 类型 | 说明 |
|-----|------|------|
| Name | Title | 文档标题 |
| Category | Select | 对应 Obsidian 的目录分类 |
| Tags | Multi-select | 标签 |
| Difficulty | Select | 难度等级 |
| Status | Select | 完成状态 |
| Created | Date | 创建日期 |
| Modified | Date | 修改日期 |

### 视图设置

- **表格视图**：按 Category 分组
- **看板视图**：按 Status 分组
- **日历视图**：按 Modified 排序
- **画廊视图**：展示重要概念

### 模板使用

为不同类型的内容创建 Notion 模板：

1. **概念模板**：包含定义、公式、示例
2. **策略模板**：包含原理、实现、参数、优缺点
3. **案例模板**：包含背景、过程、结果、经验

## 常见问题

### Q: 同步后公式显示不正确怎么办？
A: Notion 支持完整的 LaTeX，但需要手动创建 math 块。复制 LaTeX 代码，在 Notion 中输入 `/math`，粘贴代码。

### Q: 双向链接会失效吗？
A: Notion 不支持 Obsidian 的 `[[链接]]` 语法，需要使用插件自动转换为 Notion 内部链接，或转换为普通文本。

### Q: 如何处理本地图片？
A: Notion Enhanced 插件会自动上传图片到 Notion。手动同步时，需要逐个上传图片。

### Q: 同步后格式混乱怎么办？
A:
1. 使用 Obsidian 的阅读模式预览
2. 检查 Markdown 语法是否标准
3. 尝试使用 Notion Enhanced 插件的格式保持选项
4. 必要时手动调整 Notion 中的格式

### Q: 如何保持 Obsidian 和 Notion 同步？
A:
- **单向同步**（推荐）：Obsidian → Notion，只在 Obsidian 编辑
- **插件同步**：使用 Notion Enhanced 定期同步
- **版本控制**：使用 Git 追踪 Obsidian 的修改历史

### Q: Notion 中可以像 Obsidian 一样使用知识图谱吗？
A: Notion 没有原生知识图谱功能，但可以使用：
- Notion Relations + Rollup 构建关系
- 第三方工具（如 Whimsical）集成
- 保持 Obsidian 用于图谱分析

## 最佳实践

1. **Obsidian 为主，Notion 为辅**
   - 在 Obsidian 中完成所有编辑
   - Notion 用于展示、分享、移动查看

2. **定期同步，而非实时同步**
   - 每周同步一次本周更新
   - 重要内容完成后立即同步

3. **使用标准 Markdown 语法**
   - 避免使用 Obsidian 特有语法
   - 使用标准 LaTeX，确保兼容性

4. **保持简单**
   - 不要过度依赖自动化
   - 对于少量内容，手动复制粘贴可能更可靠

5. **版本控制**
   - 使用 Git 管理 Obsidian 内容
   - Notion 作为快照展示

6. **团队协作场景**
   - 核心成员在 Obsidian 编辑
   - 团队其他成员在 Notion 查看
   - 评论和讨论在 Notion 进行

---

**推荐工作流总结**：

```
日常使用：Obsidian（编辑、思考、整理）
    ↓
定期同步：Notion Enhanced 插件（每周）
    ↓
团队协作：Notion（分享、讨论、移动查看）
```

**下一步**：配置 Notion Enhanced 插件，开始第一次同步！
