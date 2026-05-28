# Hermes Coding Discipline

**coding-discipline** — 一套编码行为准则，适用于 [Hermes Agent](https://github.com/NousResearch/hermes-agent) 的 Skill 系统。源自 [Andrej Karpathy 对 LLM 编码陷阱的观察](https://x.com/karpathy/status/2015883857489522876)（由 [multica-ai/andrej-karpathy-skills](https://github.com/multica-ai/andrej-karpathy-skills) 整理），适配为 Hermes Agent 原生 SKILL.md 格式。

## 原则

| # | 原则 | 一句话 |
|---|------|--------|
| 1 | **Think Before Coding** | 不要假设，不要隐藏困惑，呈现权衡 |
| 2 | **Simplicity First** | 最小代码解决问题，不多写一行 speculative 代码 |
| 3 | **Surgical Changes** | 只碰必须碰的，只清理自己造成的混乱 |
| 4 | **Goal-Driven Execution** | 定义成功标准，循环验证直到达成 |

## 安装

```bash
# 方式一：复制 skill 到 Hermes skills 目录
cp -r coding-discipline ~/.hermes/skills/software-development/

# 方式二：单次加载
hermes -s coding-discipline

# 方式三：会话中加载
/skill coding-discipline

# 方式四：永久常驻
hermes config set agent.skills coding-discipline
```

## 与原始版本的区别

原始 [CLAUDE.md](https://github.com/multica-ai/andrej-karpathy-skills) 是为 Claude Code 设计的纯文本行为指引。本 Hermes Skill 在此之上做了三点增强：

- **工具绑定** — 每条规则映射到 Hermes 具体工具（`clarify`、`read_file`、`patch`、`todo`、`terminal` 等）
- **结构化** — 统一框架：触发 → 规则 → 自检
- **多平台** — 可在 Hermes Agent 的所有平台使用（CLI、Telegram、Discord 等）

## 文件结构

```
coding-discipline/
├── SKILL.md              ← Hermes Agent Skill 文件（核心）
└── docs/
    ├── design.md         ← 设计文档
    └── references/       ← 原始材料存档
        ├── original_claude.md
        └── original_examples.md
```

## License

MIT