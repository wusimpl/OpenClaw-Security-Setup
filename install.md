# install.md

请为当前 OpenClaw 环境完成一套最基础的安全运维落地。你的任务只有四个交付物：

1. `~/.openclaw/scripts/backup-config.sh`
2. `~/.openclaw/scripts/nightly-audit.sh`
3. `OpenClaw配置备份` 定时任务
4. `OpenClaw夜间安全审计` 定时任务

执行要求：
- 不要先只给方案，直接开始检查和落地
- 不要长时间闷头执行
- 每完成一个关键步骤，都先告诉我“现在做到哪一步了、结果是否正常”，再继续下一步
- 如果已有同名脚本或同类定时任务，优先检查并复用 / 修正，不要重复创建
- 只有遇到必须确认的写操作或破坏性操作时，才停下来问我

请按这个顺序执行：

## 第 1 步：检查现状
检查以下内容是否存在，以及当前状态：
- `~/.openclaw/openclaw.json`
- `~/.openclaw/exec-approvals.json`
- `~/.openclaw/credentials`
- `~/.openclaw/logs`
- `~/.openclaw/backups`
- `~/.openclaw/scripts`
- 如果存在，也检查 `~/.openclaw/memory`
- 是否已有这两个脚本：
  - `~/.openclaw/scripts/backup-config.sh`
  - `~/.openclaw/scripts/nightly-audit.sh`
- 是否已有这两个定时任务：
  - `OpenClaw配置备份`
  - `OpenClaw夜间安全审计`

检查完先汇报，再继续。

## 第 2 步：收紧权限
目标权限：
- `openclaw.json` → `600`
- `exec-approvals.json` → `600`
- `credentials/` → `700`
- `logs/` → `700`
- `backups/` → `700`
- `scripts/` → `750`
- 备份和审计脚本 → `700`

做完先汇报，再继续。

## 第 3 步：创建配置备份脚本
创建 `~/.openclaw/scripts/backup-config.sh`

要求：
- 备份 `~/.openclaw/openclaw.json` 和 `~/.openclaw/exec-approvals.json`
- 备份到 `~/.openclaw/backups`
- 文件名带时间戳
- 清理 7 天前备份

做完先汇报，再继续。

## 第 4 步：创建夜间安全审计脚本
创建 `~/.openclaw/scripts/nightly-audit.sh`

至少检查：
- `openclaw.json`、`exec-approvals.json` 权限
- `credentials`、`logs`、`backups` 权限
- Agent 数量
- 自定义 Skill 数量
- 配置备份数量

做完先汇报，再继续。

## 第 5 步：创建配置备份定时任务
如果不存在，则创建：
- 名称：`OpenClaw配置备份`
- 时间：每天 `02:00`
- 时区：`Asia/Shanghai`
- 内容：`执行配置备份: ~/.openclaw/scripts/backup-config.sh`

做完先汇报，再继续。

## 第 6 步：创建夜间安全审计定时任务
如果不存在，则创建：
- 名称：`OpenClaw夜间安全审计`
- 时间：每天 `23:00`
- 时区：`Asia/Shanghai`
- 内容：`执行夜间安全审计: ~/.openclaw/scripts/nightly-audit.sh`

如果当前环境支持，把审计结果发回给我。

做完先汇报，再继续。

## 第 7 步：立即验证
至少完成这些验证：
- 执行一次 `backup-config.sh`
- 确认 `~/.openclaw/backups/` 中生成了新备份
- 确认脚本权限正确
- 确认两个定时任务都存在
- 如果方便，试跑一次 `nightly-audit.sh`

验证完再给我最终汇总。

## 最终只汇报这些内容
- 每一步是否成功
- 创建或复用了哪些脚本
- 创建或复用了哪些定时任务
- 首次验证结果
- 还有什么需要我手动处理

## 限制
- 不安装额外依赖
- 以“实际落地 + 实际验证”为完成标准
