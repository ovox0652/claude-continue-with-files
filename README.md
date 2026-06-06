# continue-with-files

一个 Claude Code Skill，让你可以将当前会话中已读取的文件带到新对话中继续讨论，无需重复读取。

## 功能

- **fork 模式**：在同一会话中创建独立子代理，共享已读文件上下文
- **save/load 模式**：将文件上下文保存到磁盘，跨会话加载使用

## 安装

### 方式 1：克隆到 skills 目录（推荐）

```bash
# 全局安装（所有项目可用）
git clone https://github.com/ovox0652/claude-continue-with-files.git ~/.claude/skills/continue-with-files

# 或项目级安装
git clone https://github.com/ovox0652/claude-continue-with-files.git YOUR_PROJECT/.claude/skills/continue-with-files
```

### 方式 2：手动复制

将 `skills/continue-with-files/SKILL.md` 复制到：
- 全局：`~/.claude/skills/continue-with-files/SKILL.md`
- 项目：`YOUR_PROJECT/.claude/skills/continue-with-files/SKILL.md`

## 使用方法

```
/continue-with-files          # 交互式选择模式
/continue-with-files fork     # 创建子代理继续讨论
/continue-with-files save     # 保存文件上下文到磁盘
/continue-with-files load     # 在新会话中加载保存的上下文
```

## 工作原理

### fork 模式（推荐）

利用 Claude Code 的 `context: fork` 功能，创建一个独立的子代理。子代理共享主会话的上下文窗口，因此可以访问所有已读取的文件内容，无需重新读取。

### save/load 模式

1. `save`：读取当前会话中的文件内容，保存到 `~/.claude/session-context/pending-context.md`
2. `load`：在新会话中读取该文件，恢复文件上下文

## 限制

- fork 模式在同一会话内运行，不是完全独立的新窗口
- save/load 模式只保存文件内容，不保存对话历史
- save/load 模式需要文件仍然存在于磁盘上

## 许可证

MIT
