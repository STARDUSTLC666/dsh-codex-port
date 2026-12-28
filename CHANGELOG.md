# 更新记录

## 0.4.28 (2026-12-29)

- 升级共享更新组件至 0.2.14。在支持按包名筛选的 DSH 上，周期检查只读取受管插件，减少空闲时的主线程停顿。见 [dsh-suite#3](https://github.com/STARDUSTLC666/dsh-suite/issues/3)。
- Limit periodic update scans to managed bundles on hosts that support filtering by name.

## 0.4.27 (2026-12-27)

- 修复 DSH 0.3.0-rc.3 启动时更新组件读取未注入的 root 导致的崩溃。服务端和网页端均兼容 Cordis 4.1 和 4.2。
- Update the host and browser hooks to @stardustlc/dsh-updates 0.2.13 to avoid reading an undeclared root service on Cordis 4.2.

## 0.4.26 (2026-12-12)

- 关闭本插件的自动检查时，同时取消排队与进行中的后台检查，忽略迟到结果。手动检查和其他插件不受影响；重启时保留完整的插件更新缓存并跳过损坏记录。
- Cancel queued and in-flight background checks per plugin without interrupting manual checks or other plugins. Keep the complete update cache across restarts and skip malformed records.

## 0.4.25 (2026-11-28)

- 更新详情页现在会保留较新检查的结果，慢轮询返回时不再把版本或任务状态退回旧值。
- Keep newer update-check results and job status when an older background request finishes later.

## 0.4.24 (2026-11-25)

- 技能安装限制为 4096 个文件、64 MiB，超限或复制失败时保留已有安装。
- Limit skill installation to 4096 files and 64 MiB while preserving the prior installation on failure.


## 0.4.23 (2026-11-25)

- 为技能发现的 `SKILL.md` frontmatter 增加 64 KiB 读取上限；缺少结束标记或元数据超限时保留目录名回退，避免大文件阻塞发现或造成无界分配。
- 验证：完整构建与 75 项测试通过，覆盖跨块 UTF-8、元数据解析和超限读取边界。
- Bound skill frontmatter discovery to 64 KiB, retain directory-name fallback for oversized headers, and pass all 75 tests.

## 0.4.22 (2026-11-23)

- 修复 `portSkill` 在 `overwrite: true` 替换已有标准目录技能时因路径比较口径错误误报“原同名文件保留，新安装可能遮蔽它”的问题，平铺 `.md` 与异名目录碰撞仍保留提醒。
- 修复 `codex_port` 在配置 `config.overwrite: true` 时单次显式传入 `overwrite: false` 未生效的问题。
- 清理未使用的 `asRecord` 与过期源码注释，补齐 `docs/USAGE` 中的 `codex_health`、`dryRun` 与英文版跨平台章节，并修正 `docs/REFERENCE` 语言链接与更新策略文案。
- Fix false shadowing warnings when overwriting standard directory skills, honor explicit `overwrite: false` over `config.overwrite: true`, remove dead code/stale comments, and align bilingual `USAGE` and `REFERENCE` docs.

## 0.4.21 (2026-11-20)

- 升级共享更新组件至 0.2.10，移除跨插件右下角浮动提醒，保留工作台及插件详情页更新控制。

- 列举技能时只读取 YAML frontmatter，避免把大正文完整读入；支持跨块 UTF-8 与长元数据，保留现有解析与发现结果。

## 0.4.20 (2026-11-20)

- 缓存插件先去重再读取最终版本技能，消除无效旧版本的技能扫描和重复优先级查找，保持原有版本选择行为。
- 更新共享更新组件至 0.2.9，修复取消与响应资源清理。

## 0.4.19 (2026-11-20)

- 升级共享更新组件至 `@stardustlc/dsh-updates@0.2.7`：对话页「有新版本」提醒浮卡支持无交互 15 秒自动收起（悬停、聚焦、查看记录或确认弹窗时自动暂停，安装成功提示 6 秒收起，安装中/失败/需要重启仍保持常驻不隐藏）。
- Upgrade `@stardustlc/dsh-updates` to `0.2.7`: auto-dismiss idle update reminder cards after 15s and silent complete cards after 6s while pausing on hover/focus/notes/dialogs and keeping active, failed, or restart-required cards pinned.

## 0.4.18 (2026-11-20)

- 升级共享更新组件至 `@stardustlc/dsh-updates@0.2.6`：端到端验收修复浮卡与日历按钮重叠、详情页/工作台挂载时瞬时让位及 `package-moved` / 包管理器报错诊断文案，继续保持过期检查自动刷新与 `bundle-in-use` 指导。
- Upgrade `@stardustlc/dsh-updates` to `0.2.6`: E2E-verified fixes for floating Calendar FAB clearance, immediate reminder yield on native detail/workbench mount, and clearer `package-moved` / package-manager error messages, alongside auto-refresh and `bundle-in-use` guidance.

## 0.4.17 (2026-11-18)

- 升级共享更新组件至 `@stardustlc/dsh-updates@0.2.5`：独立安装插件详情页底栏去重（保留组合包组件委派与对话页热更新卡片），补齐 `bundle-in-use` 组合包占用提示说明，并在检查结果过期或远端版本变更时自动刷新元数据，彻底消除 `check-first` 卡顿。
- Upgrade `@stardustlc/dsh-updates` to `0.2.5`: deduplicate standalone native plugin detail footers while keeping Suite delegation and in-chat reminder cards, surface clear `bundle-in-use` guidance, and automatically refresh expired update checks without `check-first` stalls.

## 0.4.16 (2026-11-18)

- 升级共享更新组件至 `@stardustlc/dsh-updates@0.2.4`：对话页新增一键热更新提醒卡片，自动检查周期缩短至 6 小时，手动热更新后可顺手开启包含兼容功能小版本的空闲自动更新。
- Upgrade `@stardustlc/dsh-updates` to `0.2.4`: add an actionable in-chat hot-update reminder card, 6-hour background update checks, compatible minor+patch idle auto-updates, and a post-update opt-in prompt.

## 0.4.15 (2026-11-18)

- 同步 `@stardustlc/dsh-updates` 0.2.3：侧边栏工作台平时默认隐藏底部更新栏（零高度占用），仅在检测到兼容新版本或执行更新时浮现单行精简提示条；完整更新设置与检查入口统一保留在 DSH「插件」详情页底部。
- Sync `@stardustlc/dsh-updates` 0.2.3: keep the sidebar workbench update footer hidden by default when up-to-date, surfacing a single-line compact strip only for actionable updates or active jobs while retaining full controls in native Plugin Details.

## 0.4.14 (2026-11-18)

- 更新区底部新增克制、无打扰的 GitHub 点赞与问题反馈快捷链接，并完善中英文检索关键词。
- Add subtle, non-intrusive GitHub Star and issue feedback links in the update footer, and expand search keywords.

## 0.4.13 (2026-11-18)

- 同步 `@stardustlc/dsh-updates` 0.2.1：恢复 Suite 整包统一更新（移除独立拆包迁移），保留整包与独立插件的原地热更新与失败自动回滚。
- Sync `@stardustlc/dsh-updates` 0.2.1: restore unified Suite bundle updates (removing standalone conversion) while retaining in-place hot reload and automatic rollback.

## 0.4.12 (2026-11-18)

- 深度适配 DSH 0.2.2：补齐 manifestVersion 1 与双语元数据；改用 Cordis 4 `ctx.effect` 释放生命周期资源，修复 Windows 插件目录路径拼接并为只读工具声明并发安全。
- Deeply adapt to DSH 0.2.2: add manifestVersion 1 and bilingual locale metadata; migrate lifecycle cleanup to Cordis 4 `ctx.effect`, fix Windows plugin path joining, and mark read-only tools concurrency-safe.

## 0.4.11 (2026-11-17)

- 在原生插件详情页单独检查和安装兼容版本。自动安装默认关闭，可为该插件开启空闲时的稳定补丁更新。
- Check and install compatible versions separately from the native plugin details. Automatic installation is off by default. Enable it for this plugin to apply stable patches while idle.

## 0.4.10 (2026-11-14)

- 适配 DSH 0.2.2-rc.3：最低 Harness 版本声明提升至 0.2.2-rc.3，运行时代码未变。
- Support DSH 0.2.2-rc.3: raise the minimum Harness declaration to 0.2.2-rc.3; runtime code is unchanged.

## 0.4.9 (2026-11-04)

- 同步共享界面：嵌入设置时继承宿主底色，输入框跟随主题，空状态保持可读宽度；新版 DSH 可显示插件设置图标。
- Align embedded surfaces, themed inputs, readable empty states and optional native settings icons.


## 0.4.8 (2026-11-03)

- 渲染 skipped/failed 原因与下一步；health 检查目标目录可写性与可发现技能数。
- Renders skipped/failed reasons with next steps; health checks target writability and discoverable skills.

## 0.4.7 (2026-10-30)

- 重整中英文首页：用途、三步流程图、安装入口与操作示例；详细配置与边界集中到完整说明。
- 保留下载统计、独立更新选择、问题反馈和贡献入口；原封面与运行功能保留。
- Refresh bilingual landing pages, workflow artwork, quick starts and reference navigation.


## 0.4.6 (2026-10-30)

- 原生插件列表与详情新增专门生成的鲸鱼娘图标：大头像、独立功能符号、透明留白，适合 30 / 36 px 显示；原封面保留。
- Add purpose-made whale-girl artwork with a distinct function emblem, transparent padding and small-size readability; preserve the original cover.


[返回简介](README.md) · [使用说明](docs/USAGE.md) · [验证记录](docs/VALIDATION.md)

[历史英文记录](docs/CHANGELOG.en.md)

## 0.4.5 (2026-10-29)

- 补齐中英文使用流程：准备、入口、具体操作与结果核对；新增累计 npm 下载徽章并保留月统计。
- Add practical getting-started workflows and lifetime npm download badges alongside monthly counts.

## 0.4.4 (2026-10-29)

- 同步仓库与 npm 的简明介绍、中英文 README 和反馈入口；本次为文档与包元数据更新。
- Sync npm descriptions and both README guides with the repository, including issue and pull-request links.

## 0.4.3 (2026-10-27)

- 修复分批更新时的新旧更新控件混用：保留原页面、草稿与安装保护，空闲后接管旧控制器，兼容旧入口。

## 0.4.2 (2026-10-27)

- 更新控件移至原有工作台或原生插件详情页底部；更新记录与选项原地展开，移除独立更新菜单与页面。
- 保留原页面操作与草稿，自动安装默认关闭；安装前确认，遇到未保存修改或运行任务时暂停。

## 0.4.1 (2026-10-27)

- Keep this component's own update entry visible when installed transitively through Suite. Confirm whole-Suite update scope before opening its controls.
- Keep automatic installation off by default and preserve independent installation behavior.

## 0.4.0 (2026-10-26)

- Add this plugin’s own update controls and independent preferences. Automatic installation stays off until explicitly enabled.
- Confirm manual installs, preserve local sources and disabled state, pause for tasks or unsaved changes, and use native DSH recovery without forced restarts.
- Require the public DSH 0.2.1-rc.3 update APIs; Suite components remain managed through Suite.

## 0.3.1（2026-10-26）

- 移植保留 Codex 仅显式调用策略、技能自身许可证与 DSH 调用限制；预览说明保留的策略。检查平铺文件、别名目录和宿主其他根目录的同名技能，默认避免遮蔽。
- Windows 回归 61 项通过、0 项跳过；宿主与未验收范围见[本次记录](docs/validation-0.3.1.md)。

## 0.3.0 (2026-10-05)

- 增加 dryRun 预览，先验证并显示安装、替换、跳过清单，不创建目标目录；完整解析 YAML 多行描述，相对目标按会话工作区解析，取消前不写入。

## 0.2.4 (2026-09-28)

- 更新官方 Harness 0.2.0-rc.1 的兼容声明和共同加载验证；运行时代码未变。验证范围见[验证记录](docs/VALIDATION.md)。

## 0.2.3 (2026-09-27)

Codex 目录按显式 codexHome、CODEX_HOME、默认 ~/.codex 的顺序解析，修复自定义或隔离目录无法发现插件技能的问题。

## 更早的改动

完整历史可查阅 [GitHub 提交记录](https://github.com/STARDUSTLC666/dsh-codex-port/commits/master)。
