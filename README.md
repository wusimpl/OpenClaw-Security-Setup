# OpenClaw Security Setup

这是一个给 OpenClaw 用的 Prompt。

把下面这段话直接发给你的 OpenClaw，它会尽量帮你完成：

- 配置备份脚本
- 夜间安全审计脚本
- 对应的 OpenClaw cron 定时任务
- 基础权限加固
- 落地后的实际验证

灵感参考：
https://github.com/slowmist/openclaw-security-practice-guide

## 你该怎么用

把下面这段话直接发给你的 OpenClaw：

```text
请为当前 OpenClaw 环境搭建一套最基础的安全运维机制，目标是：配置可恢复、权限可检查、异常可发现。

不要先给建议，请先直接检查当前环境，再尽量实际落地；只有遇到必须确认的写操作或破坏性操作时，才停下来问我。

要求：
1. 先检查现有配置，不要重复创建已有脚本或 cron
2. 再收紧关键文件和敏感目录权限
3. 再创建配置备份脚本
4. 再创建夜间安全审计脚本
5. 再创建对应的 OpenClaw cron 定时任务
6. 再立即做一次实际验证
7. 最后用简洁的话告诉我结果

请处理这些对象：
- `~/.openclaw/openclaw.json`
- `~/.openclaw/exec-approvals.json`
- `~/.openclaw/credentials`
- `~/.openclaw/logs`
- `~/.openclaw/backups`
- `~/.openclaw/scripts`
- 如果存在，也检查 `~/.openclaw/memory`

具体要求如下：

一、先检查现状
- 检查关键配置文件和目录是否存在
- 检查当前权限状态
- 检查是否已存在这两个脚本：
  - `~/.openclaw/scripts/backup-config.sh`
  - `~/.openclaw/scripts/nightly-audit.sh`
- 检查是否已存在这两类 cron：
  - 配置备份
  - 夜间安全审计
- 如果已存在同类实现，优先复用或修正，不要机械覆盖

二、权限目标
- `openclaw.json` → `600`
- `exec-approvals.json` → `600`
- `credentials/` → `700`
- `logs/` → `700`
- `backups/` → `700`
- `scripts/` → `750`
- 备份和审计脚本 → `700`

三、创建配置备份脚本
创建：`~/.openclaw/scripts/backup-config.sh`
要求：
- 备份 `~/.openclaw/openclaw.json` 和 `~/.openclaw/exec-approvals.json`
- 备份目录是 `~/.openclaw/backups`
- 文件名带时间戳，如 `openclaw.json.YYYYMMDD_HHmmss`
- 自动清理 7 天前备份
- 输出清晰完成提示
- 脚本尽量简单、稳定、不依赖额外工具

四、创建夜间安全审计脚本
创建：`~/.openclaw/scripts/nightly-audit.sh`
至少检查：
- `openclaw.json`、`exec-approvals.json` 权限是否为 `600`
- `credentials`、`logs`、`backups` 权限是否为 `700`
- 当前 Agent 数量
- 当前自定义 Skill 数量
- 当前配置备份数量
- 最后输出一段适合直接转发给用户阅读的汇总

五、创建 OpenClaw cron
如果不存在同类任务，则创建：

1）配置备份任务
- 名称：`OpenClaw配置备份`
- 时间：每天 `02:00`
- 时区：`Asia/Shanghai`
- 内容：`执行配置备份: ~/.openclaw/scripts/backup-config.sh`

2）夜间安全审计任务
- 名称：`OpenClaw夜间安全审计`
- 时间：每天 `23:00`
- 时区：`Asia/Shanghai`
- 内容：`执行夜间安全审计: ~/.openclaw/scripts/nightly-audit.sh`
- 如果当前环境支持，把审计结果发回给我

六、完成后立即验证
- 立刻执行一次 `backup-config.sh`
- 确认 `~/.openclaw/backups/` 里真的生成了新备份
- 确认脚本权限正确
- 确认 cron 确实存在
- 如果方便，也试跑一次 `nightly-audit.sh`

七、最后汇报
只告诉我这些：
- 权限加固结果
- 创建或复用了哪些脚本
- 创建或复用了哪些 cron
- 首次备份验证结果
- 还有什么需要我后续手动处理

要求整体风格：
- 简洁
- 直接
- 不要长篇解释
- 以“实际落地 + 实际验证”为完成标准
```

如果它没有按要求做，就再补一句：

```text
不要只给方案。先检查现状，再直接落地；如果已有同类实现，优先复用或修正；完成后必须实际验证，不要只说“已创建”。
```

## 这东西会创建什么

正常情况下，执行完成后环境里应该出现这些东西：

- `~/.openclaw/scripts/backup-config.sh`
- `~/.openclaw/scripts/nightly-audit.sh`
- `~/.openclaw/backups/`
- 每日 `02:00` 的配置备份任务
- 每日 `23:00` 的夜间安全审计任务

## 提醒

- 如果你本地已经有自己的备份或审计机制，建议优先复用，不要覆盖
- 这不是 skill，也不是插件安装包
- 这是一个可复制的 Prompt recipe
