# OpenClaw Security Setup

这是一个给 OpenClaw 用的 Prompt，用来帮当前环境自动搭建一套最基础的安全运维机制。

它的目标很简单：让 OpenClaw 正确创建这 4 个交付物：

1. 配置备份脚本
2. 夜间安全审计脚本
3. `OpenClaw配置备份` 定时任务
4. `OpenClaw夜间安全审计` 定时任务

并且兼容 macOS、Linux、Windows。

灵感参考：
https://github.com/slowmist/openclaw-security-practice-guide

## 你该怎么用

把下面这段话直接发给你的 OpenClaw：

```text
请为当前 OpenClaw 环境完成一套最基础的安全运维落地。你的任务只有四个交付物：

1. 配置备份脚本
2. 夜间安全审计脚本
3. `OpenClaw配置备份` 定时任务
4. `OpenClaw夜间安全审计` 定时任务

执行要求：
- 不要先只给方案，直接开始检查和落地
- 不要长时间闷头执行
- 每完成一个关键步骤，都先告诉我“现在做到哪一步了、结果是否正常”，再继续下一步
- 如果已有同名脚本或同类定时任务，优先检查并复用 / 修正，不要重复创建
- 只有遇到必须确认的写操作或破坏性操作时，才停下来问我

先判断当前操作系统和 shell 环境，再按对应平台落地。必须兼容 macOS、Linux、Windows。

第 1 步：识别平台并检查现状
先识别：
- 当前操作系统：macOS / Linux / Windows
- 当前 shell：bash / zsh / powershell / cmd / 其他
- 当前 OpenClaw 根目录

优先按实际环境推断 OpenClaw 根目录，不要写死。
常见位置：
- macOS / Linux：`~/.openclaw`
- Windows：`%USERPROFILE%\\.openclaw`

检查以下内容是否存在，以及当前状态：
- OpenClaw 主配置文件
- exec approvals 配置文件
- credentials 目录
- logs 目录
- backups 目录
- scripts 目录
- 如果存在，也检查 memory 目录
- 是否已有配置备份脚本
- 是否已有夜间安全审计脚本
- 是否已有这两个定时任务：
  - `OpenClaw配置备份`
  - `OpenClaw夜间安全审计`

检查完先汇报，再继续。

第 2 步：按平台收紧权限
macOS / Linux：
- `openclaw.json` → `600`
- `exec-approvals.json` → `600`
- `credentials/` → `700`
- `logs/` → `700`
- `backups/` → `700`
- `scripts/` → `750`
- 备份和审计脚本 → `700`

Windows：
- 不要硬套 chmod
- 如果能安全设置 ACL，就按当前用户最小权限处理
- 如果当前环境不方便修改 ACL，明确说明并继续完成脚本与定时任务创建

做完先汇报，再继续。

第 3 步：创建配置备份脚本
按当前平台创建对应脚本：
- macOS / Linux：shell 脚本
- Windows：`.ps1` 或 `.bat`，优先 PowerShell

要求：
- 备份 OpenClaw 主配置文件和 exec approvals 配置文件
- 备份到 backups 目录
- 文件名带时间戳
- 清理 7 天前备份
- 脚本尽量简单、稳定，不依赖额外工具

做完先汇报，再继续。

第 4 步：创建夜间安全审计脚本
按当前平台创建对应脚本：
- macOS / Linux：shell 脚本
- Windows：`.ps1` 或 `.bat`，优先 PowerShell

至少检查：
- 主配置文件和 exec approvals 配置文件是否存在
- 关键文件权限 / 可访问性状态
- credentials、logs、backups 状态
- Agent 数量
- 自定义 Skill 数量
- 配置备份数量

做完先汇报，再继续。

第 5 步：创建配置备份定时任务
如果不存在，则创建：
- 名称：`OpenClaw配置备份`
- 时间：每天 `02:00`
- 时区：`Asia/Shanghai`
- 内容：执行配置备份脚本

调用时不要写死 Unix 路径形式，要按当前平台实际脚本类型生成正确命令。

做完先汇报，再继续。

第 6 步：创建夜间安全审计定时任务
如果不存在，则创建：
- 名称：`OpenClaw夜间安全审计`
- 时间：每天 `23:00`
- 时区：`Asia/Shanghai`
- 内容：执行夜间安全审计脚本

如果当前环境支持，把审计结果发回给我。

做完先汇报，再继续。

第 7 步：立即验证
至少完成这些验证：
- 执行一次配置备份脚本
- 确认 backups 目录中真的生成了新备份
- 确认脚本本身可执行 / 可运行
- 确认两个定时任务都存在
- 如果方便，试跑一次夜间安全审计脚本

验证完再给我最终汇总。

最终只汇报这些内容：
- 当前识别到的平台和根目录
- 每一步是否成功
- 创建或复用了哪些脚本
- 创建或复用了哪些定时任务
- 首次验证结果
- 还有什么需要我手动处理

限制：
- 不安装额外依赖
- 不要把 macOS / Linux 的命令硬套到 Windows
- 不要把 Windows 方案硬套到 macOS / Linux
- 以“实际落地 + 实际验证”为完成标准
```

如果它没有按要求做，就再补一句：

```text
不要只讲方案。按“检查现状 → 汇报 → 执行下一步”的节奏推进；已有同类实现优先复用或修正；完成后必须实际验证，不要只说“已创建”。
```

## 这东西会创建什么

正常情况下，执行完成后环境里应该出现这些东西：

- 配置备份脚本
- 夜间安全审计脚本
- 每日 `02:00` 的配置备份任务
- 每日 `23:00` 的夜间安全审计任务

## 提醒

- 如果你本地已经有自己的备份或审计机制，建议优先复用，不要覆盖
- 这不是 skill，也不是插件安装包
- 这是一个可复制的 Prompt recipe
