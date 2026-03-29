# OpenClaw Security Setup

这是一个给 OpenClaw 用的 Prompt，用来帮当前环境自动搭建一套最基础的安全运维机制。

它的目标很简单：让 OpenClaw 正确创建这 4 个交付物：

1. `~/.openclaw/scripts/backup-config.sh`
2. `~/.openclaw/scripts/nightly-audit.sh`
3. `OpenClaw配置备份` 定时任务
4. `OpenClaw夜间安全审计` 定时任务

灵感参考：
https://github.com/slowmist/openclaw-security-practice-guide

## 你该怎么用

把下面这段话直接发给你的 OpenClaw：

```text
请为当前 OpenClaw 环境搭建一套基础安全运维机制，目标是完成这 4 个交付物：

1. `~/.openclaw/scripts/backup-config.sh`
2. `~/.openclaw/scripts/nightly-audit.sh`
3. `OpenClaw配置备份` 定时任务
4. `OpenClaw夜间安全审计` 定时任务

请先读取这份详细操作文档，再严格按里面的步骤执行，不要自己省略、改写或跳步：
https://gitee.com/cqjtu_rory/openclaw-security-setup/raw/main/install.md

执行要求：
- 先检查当前环境是否已有同类脚本或定时任务
- 已有实现优先复用或修正，不要重复创建
- 每完成一个关键步骤，先汇报当前进度和结果，再继续下一步
- 完成后必须实际验证，不要只说“已创建”
```

如果它没有按要求做，就再补一句：

```text
不要只讲方案。先读取 install.md，再按“检查现状 → 汇报 → 执行下一步”的节奏推进；已有同类实现优先复用或修正；完成后必须实际验证。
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
