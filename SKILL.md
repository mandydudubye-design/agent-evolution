---
name: agent-evolution
description: AI 自迭代经验积累系统。让 AI 记录任务过程、提炼经验模式、定期反思更新配置。触发场景：(1) 完成重要任务后记录 Episode；(2) 任务失败/部分成功时分析原因；(3) 用户纠正 AI 时记录修正；(4) 发现可复用模式时提炼 Knowledge；(5) 心跳时触发 Reflection 检查是否需要更新配置。
---

# Agent Evolution — AI 自迭代系统

让 AI 从每次任务中学习，把经验变成"肌肉记忆"。

## 核心概念

三层数据结构：

| 层级 | 文件 | 作用 |
|------|------|------|
| Episode | `.evolution/episodes/YYYY-MM-DD.md` | 原始任务记录（做什么、怎么做、结果如何） |
| Knowledge | `.evolution/knowledge.md` | 提炼出的可复用经验模式 |
| Reflection | `.evolution/reflection.md` | 定期反思总结 + 配置更新建议 |

## 工作流程

```
任务完成 → 判断是否值得记录 → 写入 Episode
    ↓
失败/修正 → 记录原因 → 写入 Episode（标记 outcome=failure）
    ↓
发现模式 → 提炼规则 → 写入 Knowledge（关联 Episode）
    ↓
心跳触发 → 检查 Episode/Knowledge → 写入 Reflection → 更新配置
```

---

## 1. Episode 记录

### 什么时候记录

**必须记录：**
- 任务失败或部分成功（有教训）
- 用户纠正了 AI（`"不对，应该是..."`）
- 复杂任务成功完成（有可复用流程）
- 发现了新的/更好的方法

**可选记录：**
- 简单任务成功完成（没有新经验）
- 用户主动要求记录

### 记录格式

追加到 `.evolution/episodes/YYYY-MM-DD.md`：

```markdown
## [EP-时间戳-序号] 任务简述

**Outcome**: success | failure | partial | corrected
**Task**: 用户请求的原始内容
**Context**: 关键背景（环境、工具、依赖）
**Actions**: 
  1. 第一步做了什么
  2. 第二步做了什么
  ...
**Result**: 最终输出/产物
**Lessons**: 
  - 学到什么（失败写教训，成功写经验）
**Related Knowledge**: KN-xxx（如有）
---
```

### 示例

```markdown
## [EP-20260410-001] 创建 agent-evolution skill

**Outcome**: success
**Task**: 用户参考图片设计，创建让 AI 自迭代积累经验的 skill
**Context**: OpenClaw 环境，用户不了解技术细节
**Actions**:
  1. 读取图片理解需求
  2. 对比现有 self-improvement skill
  3. 设计三层数据结构（Episode/Knowledge/Reflection）
  4. 用简单语言解释方案
  5. 创建 skill 目录和文件
**Result**: skills/agent-evolution/SKILL.md 已完成
**Lessons**:
  - 用户不懂技术时，用类比解释（错题本 → 肌肉记忆）
  - 先问确认再动手，避免返工
---
```

---

## 2. Knowledge 提炼

### 什么时候提炼

**必须提炼：**
- 同类 Episode 出现 ≥2 次（模式反复出现）
- 用户说"记住这个"/"下次要这样"
- Lessons 中有明确可复用规则

### 记录格式

追加到 `.evolution/knowledge.md`：

```markdown
## [KN-时间戳-序号] 模式名称

**Rule**: 具体规则（简短可执行）
**Derived From**: EP-xxx, EP-yyy（来源 Episodes）
**Confidence**: 1-5（基于重复次数）
**Examples**: 
  - 场景 A → 应用规则 A
  - 场景 B → 应用规则 B
**Status**: pending | promoted | deprecated
---
```

### 示例

```markdown
## [KN-20260410-001] 先解释再动手

**Rule**: 非技术用户提出需求时，先用类比/简单语言解释方案，确认后再执行
**Derived From**: EP-20260410-001
**Confidence**: 2
**Examples**:
  - 用户要"自迭代系统" → 用"错题本"类比 → 确认后创建
**Status**: pending
---
```

### 状态说明

| Status | 含义 |
|--------|------|
| `pending` | 新发现的模式，等待验证 |
| `promoted` | 已晋升到配置文件（AGENTS.md 等） |
| `deprecated` | 模式已过时/不再适用 |

---

## 3. Reflection 反思

### 什么时候反思

**自动触发（心跳）：**
- 检查 `.evolution/` 目录是否存在
- 检查是否有 ≥3 条 pending Knowledge
- 检查是否有 ≥5 条未反思的 Episode

**手动触发：**
- 用户说"反思一下"/"总结经验"
- 完成重要项目后

### 反思格式

追加到 `.evolution/reflection.md`：

```markdown
## [RF-时间戳] 反思范围

**Period**: YYYY-MM-DD ~ YYYY-MM-DD
**Episodes Reviewed**: EP-xxx, EP-yyy, ...
**Knowledge Reviewed**: KN-xxx, KN-yyy, ...

### Insights
  1. 发现什么模式
  2. 哪些经验值得晋升

### Config Updates
  - [ ] target: AGENTS.md | SOUL.md | TOOLS.md
      change: 具体修改内容
  - [ ] target: ...
      change: ...

### Actions Taken
  - 已更新 AGENTS.md（添加"先解释再动手"规则）
  - 已标记 KN-xxx 为 promoted
---
```

### 晋升规则

**什么时候晋升到配置：**
- Knowledge Confidence ≥3（反复验证）
- Lessons 适用范围广（不是特定项目）
- 用户反馈正面（说"这个方法好"）

**晋升目标：**

| 目标文件 | 适合的内容 |
|----------|------------|
| `AGENTS.md` | 工作流程、工具使用模式 |
| `SOUL.md` | 行为准则、沟通风格 |
| `TOOLS.md` | 工具细节、环境配置 |

---

## 快速参考

```bash
# 初始化目录
mkdir -p ~/.openclaw/workspace/.evolution/episodes

# 创建文件
touch ~/.openclaw/workspace/.evolution/knowledge.md
touch ~/.openclaw/workspace/.evolution/reflection.md

# 查看最近的 Episode
cat ~/.openclaw/workspace/.evolution/episodes/$(date +%Y-%m-%d).md

# 查看待晋升的 Knowledge
grep "Status: pending" ~/.openclaw/workspace/.evolution/knowledge.md
```

---

## 设计原则

1. **轻量优先** — Markdown 文件，人类也能直接看
2. **自动触发** — AI 自己判断，不用用户操心
3. **渐进提炼** — Episode → Knowledge → Reflection → Config，层层抽象
4. **可追溯** — 每条 Knowledge 都有 Derived From，能找到原始 Episode