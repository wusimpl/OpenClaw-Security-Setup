# OpenClaw Security Bootstrap Prompt

一段给 OpenClaw 使用的 Prompt，让它自动为当前环境构建一套最基础、但非常实用的安全运维机制：

- 配置备份
- 夜间安全审计
- OpenClaw cron 定时任务
- 基础权限加固
- 落地后的实际验证

## Why

很多人装完 OpenClaw 后，会马上开始折腾模型、技能、自动化和多渠道接入。

但最基础的一层安全运维，往往反而没补上：

- 配置改坏了，没有备份
- 关键文件权限被改松了，没人发现
- skills / agents 越装越多，缺少最基本的夜间巡检
- 真出问题时，才想起来应该先做一层“可恢复 + 可检查”的底座

这个仓库不提供插件，也不提供复杂框架。

它只提供一段高质量 Prompt，让你自己的 OpenClaw 直接帮你把这套底座搭起来。

## What it sets up

把下面这段 Prompt 丢给你自己的 OpenClaw 后，它会尽量自动完成这些事情：

- 创建 `~/.openclaw/scripts/backup-config.sh`
- 创建 `~/.openclaw/scripts/nightly-audit.sh`
- 创建每日 `02:00` 的配置备份任务
- 创建每日 `23:00` 的夜间安全审计任务
- 收紧关键配置和敏感目录权限
- 立即执行一次备份做验证
- 输出最终结果汇总

## Inspiration

灵感参考自 SlowMist 的 OpenClaw 安全实践指南：

https://github.com/slowmist/openclaw-security-practice-guide

这个仓库不是对它的复刻，也不是插件封装。
更准确地说，这是一个把安全思路转换成可执行 Prompt 的最小实现。

## Usage

把下面这段 Prompt 原样复制给你自己的 OpenClaw。

建议在执行前，让它先检查现有环境，避免重复创建已有脚本或 cron。

## Prompt

```text
你是我的 OpenClaw 安全加固助手。请为当前 OpenClaw 环境构建一套“基础安全运维机制”，目标是：配置可恢复、权限可检查、异常可发现。

请严格按下面步骤执行，不要跳步，不要只给建议，要尽量直接完成实际落地。如果某一步需要用户确认或权限，请先明确说明原因再继续。

【目标】
为当前 OpenClaw 环境自动完成以下事项：
1. 收紧关键配置与敏感目录权限
2. 创建配置备份脚本
3. 创建夜间安全审计脚本
4. 创建对应的 OpenClaw cron 定时任务
5. 立即执行一次备份做验证
6. 输出最终结果汇总

【需要处理的对象】
关键配置文件：
- ~/.openclaw/openclaw.json
- ~/.openclaw/exec-approvals.json

敏感目录：
- ~/.openclaw/credentials
- ~/.openclaw/logs
- ~/.openclaw/backups
- 如存在，也检查 ~/.openclaw/memory

脚本目录：
- ~/.openclaw/scripts

【执行要求】

第一步：先检查现状
先检查并汇报以下信息：
1. 关键配置文件是否存在
2. 敏感目录是否存在
3. 当前权限状态
4. 当前 OpenClaw 是否已经存在以下 cron 任务：
   - 配置备份
   - 夜间安全审计
5. 当前是否已经存在以下脚本：
   - ~/.openclaw/scripts/backup-config.sh
   - ~/.openclaw/scripts/nightly-audit.sh

如果已经存在同名脚本或同类 cron，不要盲目覆盖，先说明现状，再决定是复用、更新还是跳过。

第二步：执行基础权限加固
如果相关文件/目录存在，请按以下目标权限处理：
- openclaw.json → 600
- exec-approvals.json → 600
- credentials/ → 700
- logs/ → 700
- backups/ → 700
- scripts/ → 750
- 审计和备份脚本 → 700

如果某个目录不存在，就按需要创建。

第三步：创建配置备份脚本
创建文件：
~/.openclaw/scripts/backup-config.sh

脚本要求：
1. 备份以下两个文件：
   - ~/.openclaw/openclaw.json
   - ~/.openclaw/exec-approvals.json
2. 备份目录为：
   - ~/.openclaw/backups
3. 备份文件名包含时间戳，格式类似：
   - openclaw.json.YYYYMMDD_HHmmss
   - exec-approvals.json.YYYYMMDD_HHmmss
4. 自动清理 7 天前的旧备份
5. 执行结束后输出一行清晰的完成提示

脚本要尽量简单、可读、稳定，不依赖额外工具。

第四步：创建夜间安全审计脚本
创建文件：
~/.openclaw/scripts/nightly-audit.sh

脚本要求至少检查以下内容：
1. openclaw.json、exec-approvals.json 权限是否为 600
2. credentials、logs、backups 权限是否为 700
3. 当前 Agent 数量
4. 当前自定义 Skill 数量
5. 当前配置备份数量
6. 最后输出一段清晰的汇总：
   - 全部正常 / 发现异常项数量

脚本输出应当适合被 OpenClaw 直接转发给用户阅读。
同样要求：简单、可读、稳定，不依赖额外工具。

第五步：创建 OpenClaw cron 定时任务
如果不存在同类任务，则创建：

1）配置备份任务
- 名称：OpenClaw配置备份
- 调度：每天 02:00
- 时区：Asia/Shanghai
- 执行内容：执行配置备份: ~/.openclaw/scripts/backup-config.sh
- sessionTarget 使用适合当前环境的稳定模式

2）夜间安全审计任务
- 名称：OpenClaw夜间安全审计
- 调度：每天 23:00
- 时区：Asia/Shanghai
- 执行内容：执行夜间安全审计: ~/.openclaw/scripts/nightly-audit.sh
- 如果当前环境支持可读的结果通知，请配置为能把审计结果发回用户

如果已存在同名或同类 cron，请不要重复创建；应改为检查其配置是否正确，并在必要时修正。

第六步：立即验证
完成创建后，必须立即做验证：
1. 执行一次 backup-config.sh
2. 检查 ~/.openclaw/backups/ 中是否真的生成了新备份
3. 检查脚本权限是否正确
4. 检查 cron 任务是否确实存在
5. 如果方便，也可以试跑一次 nightly-audit.sh

不要只说“已创建”，必须验证“真的可用”。

第七步：最终输出
最后请输出一个清晰的结果报告，包含：
1. 权限加固结果
2. 创建了哪些脚本
3. 创建或复用了哪些 cron
4. 首次备份验证结果
5. 如果有未完成项、风险项或需要用户后续手动处理的地方，单独列出来

输出风格要求：
- 简洁
- 直接
- 面向最终用户
- 不要太多废话

【约束】
1. 优先复用已有配置，避免重复创建
2. 不要安装额外依赖
3. 不要假设 Linux 专属命令一定可用，要兼容 OpenClaw 常见本地环境
4. 如果发现已有实现更好，不要机械覆盖
5. 必须以“实际落地 + 实际验证”为完成标准，而不是“给出建议”

【背景说明】
这套流程的灵感参考来自：
https://github.com/slowmist/openclaw-security-practice-guide

但你不需要照搬它，请以“在当前机器上实际可落地”为优先。
```

## Notes

- 这不是官方项目
- 这不是 OpenClaw skill
- 这不是插件安装包
- 这是一个可复制的 Prompt recipe

如果你已经有自己的备份或审计机制，建议让 OpenClaw 先检查现状，再决定复用、更新还是跳过。
