# Cocos Game iOS Demo

iOS 宿主接入 `CocosGameSDK` 的示例工程，演示登录、创建会话、在宿主页面容器中打开牛牛、全屏切换、迷你条、竖屏 SDK 热更新自绘弹窗（下注、记录与规则、离座确认）、竖屏提示、游客观战。工程只包含宿主示例代码，SDK 通过 Swift Package Manager 远程依赖 [cocos-game-ios-sdk](https://github.com/eathwinster-jk/cocos-game-ios-sdk) 0.8.3（产品 `CocosGameSDK` 与 `CocosGameHotUpdate`）。

0.7.0 起 SDK 不再内置游戏，必须接入游戏模块热更新：应用启动时调用 `[CocosGameHotUpdate installWithCatalogURL:catalogPublicKey:]`，清单地址为 `https://cocos-game-modules.pages.dev/ios/catalog.json`，清单签名公钥为 `MFkwEwYHKoZIzj0CAQYIKoZIzj0DAQcDQgAErTdV8F92qHswr8ysK3qdPAlCSlOGceiYNZu02CJbHkGYFCbrUg/+TNJDPQNt+nSyS6oM9KIkh7o3+t2DcsyQuA==`（校验清单未被篡改，不通过时回调错误码 7 且不安装）；建议启动后调用 `preloadGameId:` 预下载，用户进入游戏时无需等待；首次打开游戏时下载模块（约 2 MB），新版本在后台下载、下次打开生效。本 Demo 见 `AppDelegate.m` 与 `DemoConfig.h`。

iOS 27 起系统会终止未采用 UIScene 生命周期的 App，宿主须在 `SceneDelegate` 中创建窗口并调用 `initializeWithWindow:`，本 Demo 见 `SceneDelegate.m`。

- 接入文档：https://eathwinster-jk.github.io/cocos-game-ios-docs/

## 环境要求

- Xcode 16 及以上
- iOS 16.0 及以上
- 真机 arm64；模拟器 arm64 与 x86_64（SDK 0.6.0 起，Apple Silicon Mac 模拟器原生运行，无需 Rosetta）

## 运行

1. 用 Xcode 打开 `CocosGameDemo.xcodeproj`，等待 Swift Package 解析完成。
2. 选择 `CocosGameDemo` scheme 与模拟器或真机（真机需在 Signing & Capabilities 中选择自己的 Team）。
3. 运行后输入测试账号、密码、Scene Type（1 直播间，2 IM 群）与 Scene ID，点击进入游戏；或点击「游客观战」免登录进入直播间。

命令行构建：

```bash
xcodebuild -project CocosGameDemo.xcodeproj -scheme CocosGameDemo \
  -sdk iphonesimulator -configuration Debug CODE_SIGNING_ALLOWED=NO build
```

## 目录

| 文件 | 说明 |
| --- | --- |
| `AppDelegate.m` | 开启游戏模块热更新（校验清单签名）并预下载牛牛，指定场景代理，按 SDK 返回的方向掩码控制旋转 |
| `SceneDelegate.m` | 场景连接时创建窗口并初始化 SDK |
| `MainViewController.m` | 登录页：账号密码登录后创建 `CocosGameSessionConfig`；游客入口用 `initGuestWithWebsocketURL:apiBaseURL:deviceId:sceneId:...` 创建游客会话 |
| `DemoViewController.m` | 游戏页：游戏容器、宿主内容示意、钱包余额、迷你条切换、SDK 回调处理 |
| `DemoLoginClient.m` | 测试登录接口，换取 UID、IM UID 与 Token |
| `DemoConfig.h` | 测试环境地址、游客观战直播间 ID |

## 说明

- 账号密码登录仅用于 Demo，正式客户端必须复用自身登录体系，UID、Token、Scene Type、Scene ID 由宿主传入 SDK。
- 迷你条：点击「缩小为迷你条」先把容器约束切换为 362:50 横条，再调用 `setMiniMode:YES backgroundColorHex:`；玩家点击迷你条展开按钮时在 `gameSDKDidRequestExpand` 中恢复约束并调用 `setMiniMode:NO`。
- 返回与收起（SDK 0.6.0）：牌桌点击返回时回调 `gameSDKDidClickBack:`，`CocosGameBackInfo` 带 `isPlaying`、`isInGame`、`canLeave` 等牌局参数，Demo 据此弹框：调用 `exitGame` 离座后关闭，调用 `close` 保留座位关闭，本局未结束（`isInGame`）时只能保留座位离开；关闭完成后返回上一页。「显示/隐藏返回按钮」演示 `setBackButtonVisible:`；Demo 打开了竖屏收起按钮（`setCollapseButtonVisible:YES`），点击后在 `gameSDKDidRequestCollapse` 中切换为迷你条。
- 竖屏下注、记录与规则（SDK 0.7.4）：竖屏统一由 SDK 展示游戏随热更新下发的自绘弹窗（底部下注抽屉、记录与规则面板），样式与游戏一致、随热更新调整，宿主无需任何代码；全屏时由游戏内弹窗展示。下注、记录相关代理方法与 `submitBet` / `queryRecords` / `setBetPanelContainer` 等已废弃，不再回调。
- 热更新清单地址（SDK 0.8.3）：打开游戏时传入 `[sessionConfig configWithGameCode:@"bull_banker"]`，SDK 先请求游戏大厅 `POST {apiBaseURL}/api/lobby/game/categories`，取该游戏的 `cocosIosCatalogUrl` 作为本次热更新清单地址，后台切换热更新环境或渠道无需宿主发版；请求 3 秒超时，失败、未返回地址或游客身份时沿用上次成功拿到的地址，再没有则使用 `installWithCatalogURL:` 的默认地址；有更新任务进行中时不切换。见 `DemoViewController.openNiuNiu`。
- 通用热更新弹窗（SDK 0.8.0）：游戏可以打开任意热更新自绘弹窗并与之通信，之后新增弹窗种类、调整交互或提示只需游戏热更新，宿主无需改动。
- 离座确认（SDK 0.7.3）：竖屏由 SDK 展示热更新自绘弹窗，全屏与迷你条由游戏内确认，确认后只离座转观战；`gameSDKDidRequestExitWithCompletion:` 已废弃、不再回调，迷你条离座图标也不再回调宿主。
- 钱包余额：在 `gameSDKDidReceiveEvent:payloadJSON:gameId:` 中处理 `wallet.balance_changed` 事件（`balanceCent` 单位分）。
- 竖屏提示（SDK 0.8.1）：竖屏提示由 SDK 直接展示游戏随热更新下发的自绘提示（屏幕居中、黑色半透明，2 秒后自动消失），游戏不再发送 `CocosGameEventGameToast`，宿主无需处理；全屏横屏仍由游戏内展示。Demo 中的 `showGameToast:` 只在搭配 0.8.1 之前的 SDK 时生效。`setGameToastVisible:` 已废弃。
- 游客观战：直播间与 IM 群均支持游客（群聊游客 SDK 0.2.4 起，使用带 `sceneType` 的 `initGuestWithWebsocketURL:apiBaseURL:deviceId:sceneType:…` 初始化），以设备标识 `deviceId` 代替 UID/Token，只能观战、不显示余额。入座、查看记录、全屏时 SDK 发出 `auth.login_required` 事件（`payloadJSON` 中 `action` 为 `join` / `records` / `fullscreen`），游戏内不弹任何提示，由宿主提示登录；事件名可直接用 SDK 0.2.2 起提供的常量 `CocosGameEventLoginRequired`、`CocosGameEventWalletBalanceChanged`，`action` 取值对应 `CocosGameLoginActionJoin` / `CocosGameLoginActionRecords` / `CocosGameLoginActionFullscreen`。Demo 留在游戏页只弹提示框；正式接入可拉起登录页，登录成功后再 `[CocosGameSDK.shared close]` 并用登录态重新打开，不要在事件回调里直接关闭牌桌。
- `DemoConfig.h` 为测试环境地址，接入正式环境时替换为宿主自己的配置。
