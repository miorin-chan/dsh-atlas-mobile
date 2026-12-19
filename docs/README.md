# 项目文档

- [产品设计](../DESIGN.md)：主题定位、成员范围与成功标准。
- [中文使用说明](../README.zh.md) · [English README](../README.md)

## 使用

三项功能默认启用，可在「移动端模块化改良计划」卡片上独立开关。

- [侧滑返回](../../dsh-swipe-back/README.md)。
  在主屏幕应用或无浏览历史的标签页，从左缘右滑即可返回或打开会话抽屉。
  抽屉打开时，向任一方向滑动都可关闭，普通标签页也适用。
- [iOS 顶部留白](../../dsh-ios-top-clearance/README.zh.md)。
  为 iOS 主屏幕应用的界面顶部留出空间。
- [点按输入框再聚焦](../../dsh-mobile-composer-focus/README.zh.md)。
  启用后，使用同一 profile 的手机和电脑在打开或切换会话时，输入框都不会自动聚焦。
  可以先阅读消息，点按或点击输入框即可打字。
  停用后恢复 DSH 原有的聚焦行为。

## 兼容条件

以 DeepSeek Harness `0.3.0-rc.4` 的 Web 客户端为基准，兼容范围见 [package.json](../package.json) 的 `engines.dsh`。

## 安装

通过 `dsh-mobile` 启动时，在 `web` profile 中安装。

1. 当前源码用本地链接接入新成员。
   先在相邻的 `dsh-mobile-composer-focus` 目录中运行 `pnpm install` 和 `npm run build`，再在聚合包目录运行相同的命令。
2. 如果目标 profile 已单独安装任何成员，记下开关状态，再移除独立安装的包，避免行 ID 重复。
3. 在 **插件 → 添加插件** 选择聚合包目录，然后在新卡片恢复各成员的开关状态。

[聚合清单](../aggregate.yml)声明源插件的顺序和版本范围。
生成器复制源插件的行 ID 与初始配置。
卡片的启停由 profile 的 bundle 选择管理，卡内开关按行 ID 管理。

## 维护

按 [package.json](../package.json) 的 `engines.node` 选择 Node.js 版本，运行 `pnpm install` 安装依赖并构建。
新增或升级成员时，先更新[聚合清单](../aggregate.yml)，
用 `pnpm add --save-exact --ignore-scripts <包名>@<版本>` 装齐新版本，
再执行 `npm run build` 与 `pnpm install`，同步提交依赖清单、锁文件和 patch。
`npm test` 会重新构建并运行 `npm run check`，检查聚合字段、单元测试、类型、产物和依赖版本。

联调本地成员时，先在各成员的检出目录构建，再用聚合包 `node_modules` 里的本地链接，成员版本须匹配固定版本。
`npm pack --dry-run --json` 会重新生成 patch 并列出包内文件，可使用版本匹配的本地链接。
发布从独立干净检出执行 `pnpm install --frozen-lockfile`，检查生成的改动并运行 `npm test`。
发布检查要求成员来自该检出的注册表依赖树。

在一次性 Web profile 中核对整卡、逐行启停和各功能的独立使用。
在手机和电脑上使用同一 profile 打开和切换会话，确认输入框不会自动聚焦，点按或点击后即可输入。
停用「点按输入框再聚焦」后重试，确认两端都恢复 DSH 原有的聚焦行为。
迁移现有 profile 时，先记下各成员的开关状态，移除独立 bundle，再安装聚合卡并核对各行。
如果要改回独立安装，先移除聚合卡。

## 验证记录

2026-11-21 在 DSH `0.2.2-rc.5` 上与 Session Atlas 同装至一次性 Web profile，隔离服务器成功监听回环端口。
合成配置中的两个成员行各出现一次，行 ID 和初始配置与源插件一致。
通过 `--patch` 逐行覆盖停用和启用状态，并用一次性 profile 的 CLI 移除及恢复整包。
每次操作后核对其他成员行。骨架检查、清单漂移检查和打包内容检查均通过。

`--dump-config-schema` 在没有安装聚合包的同版本 Web profile 中也会报告四处 `unrecognized Loader tree carrier`，
本次使用能成功导出的 `--dump-config` 核对加载配置。
浏览器插件页的视觉和点击结果尚未验证。
iPhone 上的系统返回手势和顶部模糊带仍需实机验证。

## Usage

All three features are on by default.
Toggle each separately on the **Mobile Modular Improvement Plan** card.

- [Swipe back](../../dsh-swipe-back/README.en.md) from the left edge to go back
  or open the session drawer in a Home Screen app or a tab with no history.
  Swipe either way to close an open drawer, including in a regular tab.
- [iOS top clearance](../../dsh-ios-top-clearance/README.md) adds space above the interface in the iOS Home Screen app.
- [Tap to focus](../../dsh-mobile-composer-focus/README.md) keeps the message field unfocused
  when you open or switch sessions on any phone or computer using the same profile.
  Read first, then tap or click the field to type.
  Turn it off to restore DSH’s default focus behavior.

## Compatibility

The baseline is the DeepSeek Harness `0.3.0-rc.4` Web client.
See `engines.dsh` in [package.json](../package.json) for the supported version range.

## Install

When using `dsh-mobile`, install in the `web` profile.

1. This checkout links the new member locally.
   Run `pnpm install` and `npm run build` in the sibling `dsh-mobile-composer-focus` directory,
   then run both commands in the bundle directory.
2. If any member is installed separately in the target profile, note its switch state and remove its bundle
   to avoid duplicate row IDs.
3. In **Plugins → Add plugin**, select the bundle directory.
   Restore the saved switch states on the new card.
