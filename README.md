# Soul Memory System

Claude Code 记忆治理框架 — 让 AI 助手拥有可靠、可追溯、防幻觉的记忆系统。

## 问题

Claude Code 每次会话都是全新的。没有记忆系统时：
- 上次的决策和规则无法延续
- 重复犯同样的错误
- 环境配置信息丢失
- 子智能体不会读取历史规则

## 方案

Soul Memory System 提供一套完整的记忆治理框架：

- **7 种记忆类型**：project / rule / env / workflow / lesson / user / reference
- **冲突检测机制**：发现新指令与旧规则矛盾时，自动暂停并提示用户
- **任务链阻塞**：前置环节失败时禁止自主降级，必须等待用户决策
- **通用委派规则**：向子智能体派发任务时，自动指示读取记忆
- **失败经验标记**：`❌ 失败：` 前缀，可 grep 检索所有教训
- **主动确认机制**：关键节点主动询问是否保存到记忆

## 安装

### 方式一：使用 Claude Code Skill（推荐）

1. 将 `.claude/skills/soul-memory-system/` 目录复制到你的项目中：

```bash
cp -r .claude/skills/soul-memory-system/ <你的项目>/.claude/skills/
```

2. 在 Claude Code 中运行 `/soul-memory-system` 即可初始化记忆系统

### 方式二：手动安装

1. 将 `templates/` 目录下的模板文件复制到你的记忆目录：
```bash
cp templates/MEMORY.md.template ~/.claude/projects/<项目路径编码>/memory/MEMORY.md
cp templates/governance.md.template ~/.claude/projects/<项目路径编码>/memory/governance.md
cp templates/role.md.template ~/.claude/projects/<项目路径编码>/memory/role.md
```

2. 按模板中的注释填写你的项目信息

## 记忆目录结构

初始化后的记忆目录：

```
memory/
├── MEMORY.md              # 索引文件（会话启动时读取）
├── governance.md          # 治理规则（本框架的核心）
├── role.md                # 智能体角色定义
├── project_<name>.md      # 任务记录
├── rule_<name>.md         # 强制行为约束
├── env_<name>.md          # 环境/模型限制
├── workflow_<name>.md     # 流程规范
└── lesson_<name>.md       # 失败教训
```

## 记忆类型说明

| 类型 | 用途 | 示例 |
|------|------|------|
| project | 一次性任务记录 | "5月周报生成"、"原型开发" |
| rule | 强制行为约束 | "文件版本管理"、"日志审计" |
| env | 环境/模型限制 | "CLI 需加载 PATH"、"模型不支持图片" |
| workflow | 流程规范 | "周报委派流程"、"PRD 撰写规范" |
| lesson | 失败教训 | "搜索失败后自主降级" |
| user | 角色身份 | "本智能体负责 XX" |
| reference | 环境信息 | "GitHub 账号配置" |

## 许可证

MIT License
