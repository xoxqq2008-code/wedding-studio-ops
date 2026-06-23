# 后台运行 Claude Code 指南

为了让定时任务（A股8:30 / 美股20:30）能在你关闭终端后继续触发，我们使用 **tmux** 让 Claude Code 在后台运行。

## 启动脚本

位置：`~/.claude/tmux-claude-studio.sh`

使用方法：

```bash
# 启动或连接到后台 Claude Code
~/.claude/tmux-claude-studio.sh
```

## 常用 tmux 命令

```bash
# 查看所有 tmux 会话
tmux ls

# 连接到 claude-studio 会话
tmux attach -t claude-studio

# 从 tmux 会话中分离（后台继续运行）
按 Ctrl+b，然后按 d

# 杀死 tmux 会话
tmux kill-session -t claude-studio

# 查看后台 Claude Code 的屏幕内容
tmux capture-pane -t claude-studio:main -p | tail -30
```

## 注意事项

1. **tmux 会话需要手动启动**：电脑重启后，需要重新运行 `~/.claude/tmux-claude-studio.sh`
2. **定时任务依赖 Claude Code 运行**：如果 tmux 会话不存在，定时任务不会触发
3. **分离 vs 关闭**：从 tmux 中按 `Ctrl+b d` 是分离（后台继续运行），直接关闭终端如果 tmux 会话还在运行，则后台仍然运行
4. **多个 Claude Code 实例**：避免同时运行多个 Claude Code 实例，以免造成混乱

## 自动启动（可选）

可以配置开机自动启动 tmux + Claude Code：

### macOS 方案
1. 打开「系统设置」→「通用」→「登录项」
2. 添加 `~/.claude/tmux-claude-studio.sh`

或创建 LaunchAgent（更稳定）。

## 更新日志

- 2026-06-24：创建 tmux 启动脚本和说明文档
