# 自动点击器 · AutoClicker

**无需 Root 的 Android 自动点击 / 滑动录制与回放工具。**

![Android](https://img.shields.io/badge/Android-8.0%2B-3DDC84?logo=android&logoColor=white&style=flat-square)
![Kotlin](https://img.shields.io/badge/Kotlin-2.0-7F52FF?logo=kotlin&logoColor=white&style=flat-square)
![Version](https://img.shields.io/badge/version-1.7.0-4F46E5?style=flat-square)
![Tests](https://img.shields.io/badge/tests-90%20passed-2EA043?style=flat-square)

录制 → 保存 → 回放。支持点击、长按、单指滑动（保留轨迹与间隔），循环方式、速度和额外间隔可调，运行中可随时暂停、继续或停止；界面支持中文 / English 即时切换。

## 功能特性

- **录制**：点「开始录制」后由顶部胶囊确认，立即在当前界面记录点击、长按与单指滑动；停止后自动弹出保存框。
- **回放**：严格按录制顺序执行，进度按“已完成步数”推进；支持无限 / 指定次数循环、倍速与额外间隔；完成后停留在当前页面，不跳回本应用。
- **顶部胶囊**：纯图标悬浮胶囊，回放完成后驻留屏幕顶部（可再次回放或收起）；自动化手势与胶囊重叠时临时穿透，不拦截底层点击。
- **脚本管理**：保存、加载、编辑、重命名、删除；同时显示创建于 / 更新于；支持按创建时间或更新时间正序 / 倒序排列。
- **位置编辑**：在真实界面上拖动透明小锚点（极细红圈 + 小号编号）调整坐标，可拖到屏幕最上方；内嵌 ▶ 执行沿用首页循环 / 速度 / 间隔设置，执行中可暂停、拖动重试、保存、停止。
- **中英双语**：设置页顶部「语言 / Language」一键切换 中文 / English，立即生效并自动保存；首页、底部导航、已保存脚本、编辑器、悬浮胶囊、通知与状态文案同步更新。
- **体验与安全**：回放触摸轨迹、音量键快捷键、浅色 / 深色主题、前台服务常驻通知、结果与异常通知；脚本仅保存在本机，支持 SAF 目录自动备份。

## 界面预览

<p align="center">
  <img src="docs/screenshots/main_top.png" width="23%" />
  <img src="docs/screenshots/main_playing.png" width="23%" />
  <img src="docs/screenshots/scripts.png" width="23%" />
  <img src="docs/screenshots/editor.png" width="23%" />
</p>
<p align="center"><sub>首页 · 回放中 · 已保存脚本 · 脚本编辑</sub></p>

<p align="center">
  <img src="docs/screenshots/position_marker.png" width="62%" />
</p>
<p align="center"><sub>位置编辑锚点：透明主体 + 极细红圈 + 小号编号（2× 预览）</sub></p>

<p align="center">
  <img src="docs/screenshots/capsule_states.png" width="26%" />
  &nbsp;&nbsp;&nbsp;&nbsp;
  <img src="docs/screenshots/playback_trail.png" width="26%" />
</p>
<p align="center"><sub>悬浮胶囊各状态 · 回放触摸轨迹</sub></p>

<p align="center">
  <img src="docs/screenshots/main_top_en.png" width="23%" />
  <img src="docs/screenshots/scripts_en.png" width="23%" />
  <img src="docs/screenshots/settings_en.png" width="23%" />
</p>
<p align="center"><sub>English · 首页 · 已保存脚本 · 设置（语言切换）</sub></p>

## 安装

1. 下载 APK：[`dist/AutoClicker-v1.7.0-debug.apk`](dist/AutoClicker-v1.7.0-debug.apk)（约 6.1 MB）

   ```bash
   adb install -r dist/AutoClicker-v1.7.0-debug.apk
   ```

2. 打开应用 → 首页展开「权限与后台」→ **无障碍服务 · 去开启** → 找到「自动点击器 · 手势录制与回放」并开启。
3. Android 13+ 建议允许通知（用于前台服务控制与结果提示）；部分机型建议将本应用加入电池白名单，避免后台被清理。

| 项目 | 说明 |
| --- | --- |
| 包名 | `com.autoclicker.app` |
| 版本 | 1.7.0（versionCode 11） |
| 系统要求 | Android 8.0+（API 26），目标 API 35 |
| 签名 | Debug 签名，可直接覆盖旧版 Debug 安装 |
| SHA-256 | `5fc63b2d62085db62fad1074c13268923c76e3abb8788c2debe4daaf39eb85b4` |

## 使用指南

| 场景 | 操作 |
| --- | --- |
| 录制 | 首页「开始录制」→ 顶部胶囊出现确认按钮 → 点录制确认 → 在当前界面操作 → 点胶囊停止 → 自动弹出保存框 |
| 回放 | 首页「开始回放」或脚本页「回放」→ 切到目标页面 → 点胶囊 ▶（启动缓冲默认 350 ms）→ 胶囊上暂停 / 停止 |
| 回放完成 | 停留在当前页面，胶囊驻留顶部：▶ 再次回放，✕ 收起 |
| 脚本 | 底部右侧按钮进入「已保存脚本」：排序切换、回放、重命名、编辑、删除 |
| 位置编辑 | 脚本「编辑」→「在屏幕上拖动标记调整位置」→ 拖动锚点 → 胶囊 ✓ 保存；▶ 按当前锚点直接执行 |
| 参数设置 | 首页「回放设置」调整循环方式 / 次数 / 速度 / 额外间隔；右上角「设置」调整录制、胶囊、快捷键、外观、备份、提示 |
| 切换语言 | 「设置」→ 顶部「语言 / Language」→ 选择 中文 或 English；所有页面立即切换，下次启动保持上次选择 |

## 构建与测试

环境：JDK 17 · Android SDK Platform 35 / Build-Tools 35.0.0 · Gradle 8.9（自带 Wrapper）

```bash
./gradlew assembleDebug        # Debug APK → app/build/outputs/apk/debug/app-debug.apk
./gradlew testDebugUnitTest    # 25 个测试类、90 项单元测试（含 Robolectric）
./gradlew lintDebug            # Android Lint
```

首次构建前请确保 `local.properties` 或环境变量 `ANDROID_HOME` 指向本机 Android SDK（`local.properties` 已加入 `.gitignore`，用 Android Studio 打开项目会自动生成）。Gradle Wrapper 默认使用腾讯云镜像分发，可按需改回官方地址。

## 项目结构

```text
app/src/main/java/com/autoclicker/app/
├── core/       # AutomationManager 状态机、回放引擎
├── service/    # 无障碍服务、前台服务、手势工厂
├── overlay/    # 悬浮胶囊、锚点、触摸轨迹、几何计算
├── model/      # 脚本、动作事件、设置、排序
├── data/       # ScriptStore / SettingsStore / 备份
├── util/       # AppLocale 语言切换、格式化等
└── ui/         # 首页、脚本编辑、设置、液态玻璃底部导航
docs/screenshots/   # 界面预览截图
dist/               # 可安装的 APK 与源码包
```

## 注意事项

- 仅用于学习、个人效率与合法的自动化测试，请遵守目标应用的服务条款与当地法律法规。
- 请保持无障碍服务开启；部分机型清理后台会关闭服务，建议将本应用加入电池白名单。
- 坐标按当前屏幕全屏像素保存；更换分辨率、屏幕旋转或分屏后请重新校准锚点。
- 悬浮窗能否覆盖状态栏 / 挖孔区域、音量键快捷键是否生效因厂商 ROM 而异；快捷键不生效时可在系统设置中关闭再重开无障碍服务。
- 脚本保存在应用私有目录 `files/scripts.json`，卸载应用会一并清除；可在「设置 → 保存路径与备份」指定目录自动备份（`autoclicker-backup.json`）。
- 应用内语言只影响应用界面、悬浮胶囊与通知；系统「无障碍服务」列表里的服务名称与系统设置页语言由系统语言决定。
- 部分系统界面、游戏反作弊或禁止无障碍注入的应用可能无法操作；Debug APK 使用公共调试签名，仅适合自用与测试，公开分发请自行生成 Release 签名。

## 最近更新（v1.7.0）

- 设置页新增「语言 / Language」：中文与 English 一键切换，立即生效并持久化，默认中文。
- 全量文案双语化：首页、底部导航、已保存脚本、编辑器、设置、弹窗与轻提示、状态卡、悬浮胶囊无障碍描述、锚点编号、通知渠道与通知内容。
- 运行时切换无需重启：当前设置页与后台首页自动重建；状态机文案、通知渠道与悬浮胶囊描述同步刷新。
- 已保存脚本、选中脚本、回放设置与脚本排序选择不受语言切换影响；「恢复默认设置」会回到中文。
- 新增英文界面渲染截图与语言切换相关测试（共 25 个测试类、90 项全部通过）。

更早的版本说明、实现细节与完整测试清单见 [docs/DEVELOPMENT.md](docs/DEVELOPMENT.md)。
