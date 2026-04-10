# Agent Evolution

AI 自迭代经验积累系统 — 让 AI 记录任务过程、提炼经验模式、定期反思更新配置。

## 核心概念

三层数据结构：

| 层级 | 文件 | 作用 |
|------|------|------|
| Episode | `.evolution/episodes/YYYY-MM-DD.md` | 原始任务记录 |
| Knowledge | `.evolution/knowledge.md` | 提炼出的可复用经验模式 |
| Reflection | `.evolution/reflection.md` | 定期反思总结 + 配置更新建议 |

## 安装

### OpenClaw

```bash
# 直接使用 .skill 文件
openclaw skill install agent-evolution.skill

# 或克隆后安装
git clone https://github.com/mandydudubye-design/agent-evolution.git
openclaw skill install agent-evolution
```

### 其他 Agent

将 `SKILL.md` 内容添加到你的 agent 配置文件，并创建 `.evolution/` 目录。

## 使用方式

AI 会自动判断：
- 完成重要任务后 → 记录 Episode
- 发现可复用模式 → 提炼 Knowledge
- 心跳触发 → 反思并更新配置

你可以随时查看 `.evolution/` 目录里的内容。

## 设计原则

1. **轻量优先** — Markdown 文件，人类也能直接看
2. **自动触发** — AI 自己判断，不用用户操心
3. **渐进提炼** — Episode → Knowledge → Reflection → Config
4. **可追溯** — 每条 Knowledge 都有 Derived From

## 许可证

MIT