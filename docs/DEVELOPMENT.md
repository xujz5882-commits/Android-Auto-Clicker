# 自动点击器（AutoClicker）v1.6.0

> 本文档为截至 v1.6.0 的开发记录与详细说明（面向维护者）；项目概览与快速上手请见根目录 [README.md](../README.md)，v1.7.0 的中英双语支持见 README 的「最近更新」。

无需 Root 的 Android 自动点击 / 滑动录制与回放应用：通过无障碍服务显示纯图标小胶囊并执行录制与回放。录制确认后立即在当前界面记录点击、长按与单指滑动；回放严格按录制顺序逐步执行，进度只按“已完成步数”推进；正常回放完成后顶部小胶囊继续驻留在屏幕最上方；已保存脚本支持按创建/更新时间正序或倒序排列并重命名；位置编辑锚点改为透明主体 + 极细红色小圆圈，拖动更跟手、坐标与回放触发位置严格一致，且可以拖到屏幕最上方。

本次 **1.6.0** 变更：

- **折叠卡片点击只展开内容，不再出现阴影/遮罩/弹层**：「回放设置」「权限与后台」标题行改为透明背景，移除点击水波纹（`selectableItemBackground`）、焦点高亮、状态动画与卡片按压缩放；图标箭头保留旋转反馈，点击后只展开或折叠对应内容。
- **已保存脚本页新增排序切换**：列表上方提供「创建正序 / 创建倒序 / 更新正序 / 更新倒序」四个分段按钮与当前排序说明（如“当前排序：按创建时间正序 · 创建越早越靠上”），点击即时重排并持久化，重开应用后保持上次选择；默认仍为创建正序。
- **删除回放相关状态的无用展示图标**：普通回放中/暂停、位置编辑内嵌执行中/暂停、回放完成驻留胶囊都不再显示左侧仅作展示、没有点击功能的播放/暂停/对勾状态图标，只保留可点击按钮：回放中/暂停/驻留胶囊缩至约 103×44 dp，位置编辑执行/暂停胶囊缩至约 137×44 dp，更紧凑、更少遮挡。
- **位置编辑锚点重做（透明主体 + 极细红圈）**：
  - 锚点主体完全透明，不再绘制大面积彩色圆牌、十字靶心与光晕；
  - 窗口由 64dp 缩小为 48dp（保留 48dp 可点击区域，视觉内容仅约 32dp 高）；
  - 点击位置用**极细的红色小圆圈（半径 7dp、线宽 0.95dp）+ 圆心小红点**精确标出，圆心严格位于窗口正中；
  - 编号缩小为顶部小号圆角标签（单字符 9sp / 多字符 7.5sp，高 13dp），不遮挡红圈与目标位置；选中时仅加一圈 1dp 靛蓝细环，执行中为 1.2dp 绿色细脉冲环，已完成时编号标签变绿。
- **锚点点击精度与“拖不到屏幕最上方”修复**（排查结论与修复）：
  1. **系统窗口夹取（主因）**：旧版锚点窗口只有 `FLAG_LAYOUT_IN_SCREEN`，未设置 `FLAG_LAYOUT_NO_LIMITS`、挖孔模式与 `fitInsetsTypes=0`，在状态栏/刘海/挖孔区域会被系统把窗口框夹回装饰区域下方。窗口以“圆心 = 窗口正中”定位时，负的 `x/y` 被夹取 → 屏幕上方/边缘处**看到的锚点位置 ≠ 写入的坐标 ≠ 回放落点**，同时圆心最低只能到状态栏/挖孔下方再加半个窗口高度，无法到达屏幕最上方。修复：`MarkerGeometry` 统一生成窗口参数，加入 `FLAG_LAYOUT_NO_LIMITS`、API 28+ `SHORT_EDGES` / API 30+ `ALWAYS` 进入挖孔区域、API 30+ `fitInsetsTypes = 0`，允许窗口坐标为负并越出屏幕边界，圆心可精确落在 y=0（屏幕最上方）与 x=0 / width / height。
  2. **拖动锚点与抖动**：旧版按下即进入拖动且任何 `ACTION_MOVE` 都改写坐标（点选手抖会造成位置漂移），并以“逻辑坐标”而非窗口真实显示位置作为拖动基准。修复：引入系统 `touchSlop`（超过阈值才开始拖动，单纯点选不改坐标）；以锚点窗口实际显示的圆心计算抓取偏移并在拖动全程保持，窗口跟随手指 1:1 移动、无跳动无漂移。
  3. **坐标映射统一**：`MarkerGeometry.screenX/screenY` 与 `GestureFactory.toScreen` 共用 `norm * displayWidth/Height` 全屏映射（顶部/左侧边缘由 `1px` 夹取改为 `0` 起），锚点窗口中心、保存的归一化坐标、回放 `dispatchGesture` 落点三者一致（测试断言误差 ≤ 1px）；写入窗口位置统一经 `MarkerGeometry.windowX/windowY` 四舍五入，误差 ≤ 0.5px。
  4. **更小占用**：64dp → 48dp 透明窗口减少相邻锚点互相遮挡与误触，提高点选与拖动命中率。

1.5.0 及更早能力全部保留：回放完成后胶囊驻留顶部（可再次回放/收起）、首页精简与可折叠卡片、脚本创建于/更新于显示与重命名、液态玻璃双图标底部导航、回放触摸轨迹、位置编辑内嵌执行沿用首页循环/速度/额外间隔等。

可直接安装的 APK：

**`dist/AutoClicker-v1.6.0-debug.apk`**（约 5.9 MB，6,189,590 字节）

- 包名：`com.autoclicker.app`
- 版本：`1.6.0 (versionCode 10)`，可直接覆盖 v1.0.0–v1.5.0 安装，已保存脚本、排序选择、选中脚本与有效设置继续保留
- 最低系统：Android 8.0（API 26），目标 / 编译 SDK：Android 15（API 35）
- Debug 签名（APK Signature Scheme v2、zipalign 校验通过）
- SHA-256：`18f9ccf1d482e6e93c26461ffb3eb19ca82aa8cb9e3e7c6ee61cfbcda8827cbd`

---

## 界面预览

截图由项目内的 Robolectric 原生图形渲染测试在 JVM 上生成，已归档在 `docs/screenshots/`；首页/设置/编辑器截图不包含系统状态栏、导航栏与无障碍悬浮层。

### 位置编辑锚点（2 倍放大预览：浅色 / 深色背景 × 默认 / 滑动终点 / 选中 / 执行中 / 已完成）

![位置编辑锚点](screenshots/position_marker.png)

> 实际每个锚点窗口为 48×48 dp，主体完全透明：顶部小号编号标签 + 极细红色小圆圈（半径 7dp、线宽 0.95dp）+ 圆心小红点；红圈圆心即精确点击坐标，可贴到屏幕最上方 / 四边。

### 悬浮胶囊各状态（真实布局渲染）

![悬浮胶囊各状态](screenshots/capsule_states.png)

> 预览图左侧标签为测试标注，实际胶囊内不包含任何文字。本次移除回放中/暂停/位置编辑执行中与暂停/回放完成驻留态左侧的无功能状态图标：`PLAYING`、`PAUSED`、`PLAYBACK_FINISHED` 约 103×44 dp，`POSITION_EDIT_RUNNING`、`POSITION_EDIT_PAUSED` 约 137×44 dp。

### 回放触摸轨迹预览（深色背景便于查看白色描边与绿色轨迹）

![回放触摸轨迹](screenshots/playback_trail.png)

> 上方为滑动进行中的轨迹示例（白色描边 + 绿色轨迹 + 带光环的当前触点），点击时在落点显示按压点与扩散波纹；实际背景为任意目标应用，浮层完全透明且不拦截触摸。

| 首页（默认折叠 · 液态玻璃双图标导航） | 回放中（进度为已完成步数） |
| --- | --- |
| ![首页](screenshots/main_top.png) | ![回放中](screenshots/main_playing.png) |

| 首页 · 展开回放设置（位于权限与后台之上） | 首页 · 展开权限与后台 |
| --- | --- |
| ![首页回放设置](screenshots/main_settings.png) | ![首页权限与后台](screenshots/main_permissions.png) |

| 已保存脚本（四种排序切换 · 创建于/更新于 · 重命名） | 脚本编辑器（位置编辑入口） |
| --- | --- |
| ![已保存脚本](screenshots/scripts.png) | ![动作编辑器](screenshots/editor.png) |

| 设置 · 录制与回放 / 胶囊 | 设置 · 胶囊 / 快捷键 / 外观 |
| --- | --- |
| ![设置页顶部](screenshots/settings.png) | ![设置页中部](screenshots/settings_mid.png) |

| 设置 · 外观 / 备份 / 提示 |
| --- |
| ![设置页底部](screenshots/settings_bottom.png) |

---

## 本次修改对照

| 需求 | 1.6.0 实现 |
| --- | --- |
| 1. 点击「回放设置」「权限与后台」不要显示阴影、遮罩或额外弹层，只展开对应内容 | `activity_main.xml`：`headerSettings` / `headerPermissions` 的 `android:background` 由 `?attr/selectableItemBackground` 改为 `@android:color/transparent`，增加 `android:foreground="@null"`、`android:stateListAnimator="@null"`、`android:defaultFocusHighlightEnabled="false"`；两张 `MaterialCardView` 增加 `android:stateListAnimator="@null"`、`app:rippleColor="@android:color/transparent"`，保持 `cardElevation=0dp`；`MainActivity.setSettingsExpanded()/setPermissionsExpanded()` 只切换内容容器可见性与箭头旋转，不弹任何层、不改变高度以外的东西 |
| 2. 「已保存脚本」页上方增加排序功能：创建时间正/倒序、更新时间正/倒序，清晰切换入口 | 新增 `ScriptSortOrder` 枚举（`CREATED_ASC / CREATED_DESC / UPDATED_ASC / UPDATED_DESC`，含稳定兜底比较器与 `sort()`）；`activity_main.xml` 脚本页头部新增 `toggleScriptSort`（4 个分段按钮：创建正序 / 创建倒序 / 更新正序 / 更新倒序）与 `tvScriptsSortHint` 当前排序说明；`MainActivity.setupScriptSortControls()` 绑定切换、`renderScriptList()` 按当前排序渲染、`tvScriptsCount` 仅显示“N 个脚本”；`SettingsStore.loadScriptSortOrder()/saveScriptSortOrder()` 持久化（键 `script_sort_order`，默认 `CREATED_ASC`，恢复默认设置不重置排序） |
| 3. 删除「回放开始」按钮左侧无用图标：正常回放与位置编辑锚点回放都不再显示 | `OverlayPresentation.kt`：`PLAYING`、`PAUSED`、`positionEditRunning()`、`positionEditPaused()`、`playbackFinished()` 的 `statusIconRes/statusColor` 全部移除（0），胶囊只保留可点击按钮；录制中保留红色录制状态点；`AutoClickAccessibilityService.refreshOverlay()` 在 `statusIconRes==0` 时隐藏 `ivPanelStatus`；`CapsulePreviewTest` 预览图与 `OverlayPresentationTest` 同步更新 |
| 4. 编辑脚本点「在屏幕上拖动标记调整位置」后：锚点主体透明、数字与整体标志更小、占用空间更小、点击位置用极细红色小圆圈标出 | `PositionMarkerView` 重做：透明背景，移除 64dp 彩色圆牌/十字靶心/粗光晕；窗口尺寸 `MarkerGeometry.SIZE_DP = 48dp`；红圈半径 7dp、线宽 0.95dp + 0.95dp 圆心红点 + 1.9dp 半透明白色衬底；顶部编号标签高 13dp、文字 9sp/7.5sp；选中为 1dp 靛蓝细环、执行中 1.2dp 绿色细脉冲环、已完成标签变绿、滑动终点标签为青色；`PositionMarkerViewTest` 验证透明主体、48dp 尺寸、红圈像素与可见像素占比 <25%，并输出 `position_marker.png` |
| 5. 排查并修复锚点点击准确率不高、位置误差；确保点击位置、锚点显示位置、回放触发位置一致 | 根因与修复见上方 1.6.0 说明：新增 `MarkerGeometry`（全屏坐标、窗口中心、归一化互逆、窗口标志/挖孔模式/insets、`FLAG_LAYOUT_NO_LIMITS`）；服务 `markerWindowLp()` / `syncMarkersForAction()` / `repositionAllMarkers()` 统一经 `MarkerGeometry` 定位；`handleMarkerTouch()` 以窗口真实圆心计算抓取偏移、增加 `touchSlop` 防点选手抖漂移；`GestureFactory.toScreen()` 与锚点共用 `norm * width/height` 映射并把边缘夹取下限从 1px 改为 0；`MarkerGeometryTest` 断言锚点中心与回放手势逐点误差 ≤1px、四边/顶部可达与窗口标志正确 |
| 6. 锚点无法到达屏幕最上方 | `MarkerGeometry.buildWindowLayoutParams()` 为锚点窗口加入 `FLAG_LAYOUT_IN_SCREEN | FLAG_LAYOUT_NO_LIMITS`，API 28+ 设置 `layoutInDisplayCutoutMode`（API 30+ `ALWAYS`、28–29 `SHORT_EDGES`），API 30+ `fitInsetsTypes = 0`；允许窗口左上角为负（y=0 时 `lp.y = -size/2`，圆心恰在屏幕最上沿），可拖到 y=0 / x=0 / 最右 / 最下；`MarkerGeometryTest` 断言顶部窗口 y 为负、圆心为 0 且回放落点 y=0 |
| 7. 回归 | `testDebugUnitTest` **23 个测试类、83 项全部通过**；新增 `ScriptSortOrderTest`（2）、`MarkerGeometryTest`（4）、`PositionMarkerViewTest`（1），`SettingsStoreTest`（+1 排序持久化）、`MainActivityFlowTest`（+1 排序切换与重开保留）并更新胶囊与脚本页断言；`lintDebug` **0 errors** |

---

## 悬浮胶囊状态与操作

悬浮胶囊由无障碍服务通过 `TYPE_ACCESSIBILITY_OVERLAY` 显示，无需悬浮窗权限；内容全部为图标/按钮，无文字标签。

| 状态 | 外观（图标） | 交互行为 |
| --- | --- | --- |
| `PREPARING_RECORD` 准备录制（约 103×44 dp） | 拖动柄 + 红色圆形录制圆点 + 关闭（×） | 点红色圆点 = 立即在当前界面开始录制；点 × = 取消准备（不记录任何手势） |
| `RECORDING` 录制中（约 87×44 dp） | 拖动柄 + 红色状态点 + 绿色对勾按钮（完成） | 当前界面点击/长按/滑动实时记录并代理；点对勾结束并回首页弹出保存弹窗 |
| `PREPARING_PLAYBACK` 准备回放（约 103×44 dp） | 拖动柄 + 靛蓝播放三角 + 关闭（×） | 切到要操作的页面后点播放开始；点 × 取消 |
| `PLAYING` 回放执行中（约 103×44 dp，v1.6.0 去除状态图标） | 拖动柄 + **靛蓝暂停按钮** + **灰色停止按钮** | 点暂停 → `PAUSED`；点停止 → 终止回放。与胶囊重叠的自动化手势分发前临时穿透 40 ms 生效，手势结束立即恢复可点击 |
| `PAUSED` 回放已暂停（约 103×44 dp，v1.6.0 去除状态图标） | 拖动柄 + 靛蓝继续（播放）+ 灰色停止方块 | 点继续 = 恢复回放；点停止 = 结束回放 |
| `POSITION_EDIT`（NONE）位置编辑中（约 200×44 dp） | 拖动柄 + `‹` 上一步 + `›` 下一步 + **▶ 启动执行脚本** + 绿色 ✓（完成并退出）+ 关闭 × | 配合屏幕编号锚点：拖动/点选锚点；`‹ ›` 切换选中步骤并把该动作标记置顶；**点 ▶ 立即按当前锚点执行脚本，循环方式/次数沿用首页「回放设置」**（锚点保持可见）；✓ 保存并返回编辑器；× 取消退出 |
| `POSITION_EDIT`（RUNNING）位置编辑执行中（约 137×44 dp，v1.6.0 去除状态图标） | 拖动柄 + **保存按钮**（无修改时置灰）+ **靛蓝暂停** + **灰色停止** | 锚点持续可见但只读穿透（当前步骤红圈外绿色细脉冲环、已完成编号标签变绿）；点暂停 → 暂停执行；点停止 → 停止执行并保留编辑；有未保存修改时点保存 → 写回脚本且执行继续 |
| `POSITION_EDIT`（PAUSED）位置编辑执行暂停（约 137×44 dp，v1.6.0 去除状态图标） | 拖动柄 + **保存按钮** + **靛蓝继续** + **灰色停止** | 锚点恢复可拖动；拖动修改会同步到当前待执行步骤，点继续按新坐标执行；也可保存、停止（保留锚点与编辑态）或等待后重新 ▶ |
| `IDLE` + `playbackCapsuleVisible` 回放完成驻留（约 103×44 dp，v1.6.0 去除状态图标） | 拖动柄 + **靛蓝播放（再次回放）** + **灰色关闭（收起胶囊）** | 普通回放全部轮次正常完成后自动回到屏幕最上方居中显示且不消失；点播放 = `startPlaybackPreparation()` 重新进入准备回放；点关闭 = `dismissPlaybackCapsule()` 收起胶囊；开始录制/再次回放/无障碍断开后自动清除 |

> **点击穿透与按钮可用的边界**：回放中 / 位置编辑执行中胶囊默认保持可点击，普通步骤执行时随时可点暂停/停止/保存。若当前这一步自动化手势（点击点或滑动轨迹范围外扩 6 dp）与胶囊相交，会在分发前 40 ms 起临时穿透并在该手势结束后恢复；只有这段短暂窗口内胶囊按钮不可点，此时可用通知栏按钮或音量键快捷键。手势结束后按钮立即恢复。

---

## 设置项说明（按减法精简后）

首页「操作控制」标题右侧可见「设置」按钮；空闲时可用，录制/准备/回放/位置编辑期间禁用并变淡。所有修改即时保存，下一次操作生效；「恢复默认设置」不会删除脚本与当前选中脚本。

**已移除项**：
- `通知显示步骤进度` 开关及底层 `show_step_progress` 配置：胶囊已纯图标，通知栏统一显示步骤进度，该开关属于旧版残留，不再保留。
- 设置页的「回放速度」「额外间隔」滑块：与首页「回放设置」重复，统一只在首页配置（底层字段仍由首页与位置编辑内嵌执行使用）。

**保留项（全部实际生效）**：

| 分组 | 设置项 | 默认值 | 实际生效位置 |
| --- | --- | --- | --- |
| 录制与回放 | 滑动识别灵敏度 | 8 dp（4–24 dp） | 捕获层传给 `GestureCaptureTracker`，决定多长位移/路径识别为滑动 |
| | 录制时显示触摸轨迹 | 开 | 捕获层是否绘制实时触摸轨迹 |
| | **回放时显示触摸轨迹**（1.4.0 新增） | 开 | 普通回放与位置编辑内嵌执行时，由服务在不可触摸的透明浮层 `PlaybackTrailView` 上绘制点击波纹与滑动轨迹（按缩放后手势时长推进，完成后淡出，暂停/停止/结束时移除）；关闭后不创建该浮层 |
| | 回放启动缓冲 | 350 ms（100–2000 ms，步进 50） | 普通回放点击胶囊播放图标后等待多久分发第 1 步，避免手指尚未离开胶囊（位置编辑内嵌执行使用固定 120 ms 短缓冲） |
| | （回放速度 / 额外间隔 / 循环方式与次数） | 1.0× / +0 ms / 无限 | **仅在首页「回放设置」调整**；普通回放与位置编辑内嵌执行共用同一套循环方式/次数、速度与额外间隔（无限循环时内嵌执行同样持续循环，直到暂停/停止/退出） |
| 悬浮胶囊 | 悬浮胶囊不透明度 | 100%（55%–100%，步进 5%） | 胶囊根视图 alpha |
| | 记住悬浮胶囊拖动后的位置 | 开 | 拖动结束后保存位置；下次准备回放/进程重启后恢复。准备录制时仍强制回到屏幕顶部居中 |
| | 录制 / 回放期间保持屏幕常亮 | 开 | 控制胶囊、捕获层与锚点窗口的 `FLAG_KEEP_SCREEN_ON` |
| 快捷键 | 音量上键 | 关闭 | 关闭 / 暂停或继续回放 / 停止当前操作（含完成录制） |
| | 音量下键 | 关闭 | 同上；仅在录制、准备、回放、暂停、位置编辑期间拦截，空闲时恢复系统音量键功能。位置编辑仅在内嵌执行/暂停时响应暂停继续键，停止键执行中=停止执行、仅编辑=取消编辑 |
| 界面外观与布局 | 主题模式 | 浅色 | 浅色 / 深色 / 跟随系统（`AppCompatDelegate` + `values-night` 配色） |
| | 首页紧凑布局 | 关 | 缩小首页内边距、上下留白与卡片间距 |
| 保存路径与备份 | 当前备份目录 | 未设置 | 系统文件夹选择器（SAF）授权并持久保存目录 URI |
| | 每次保存或删除脚本后自动备份 | 开 | 主数据落盘后异步镜像写入备份目录 `autoclicker-backup.json` |
| | 选择目录 / 清除 / 立即备份 | — | 选择后立即同步备份；清除释放持久 URI 权限；手动备份同步写入并反馈 |
| 提示与反馈 | 显示界面 Toast 轻提示 | 开 | 统一经 `Feedback.toast` 控制首页、编辑器、设置页与无障碍引导（开始录制/开始回放不再弹 Toast） |
| | 回放完成 / 异常时发送结果通知 | 开 | 控制 `NotificationHelper.notifyResult`；不影响前台服务常驻控制通知 |
| | 每完成一步动作震动反馈 | 关 | 录制每记录一步、普通回放每完成一步、内嵌执行完成触发短震动（`VIBRATE` 普通权限） |

> **保存路径说明**：脚本主数据固定保存在应用私有目录 `files/scripts.json`（原子写入、`fsync`）；设置页“备份目录”是系统授权目录中的镜像备份（`autoclicker-backup.json`，与主数据同格式），不改变主数据位置，当前版本不提供一键恢复界面。
>
> **快捷键说明**：无障碍配置声明 `canRequestFilterKeyEvents=true` 与 `flagRequestFilterKeyEvents`。部分系统/机型更新配置后需到系统设置把本应用无障碍服务**关闭再重新开启**一次，按键过滤才会生效。

---

## 功能清单

| 需求 | 实现 |
| --- | --- |
| 录制前确认 | 首页「开始录制」→ `PREPARING_RECORD` → 顶部纯图标小胶囊（无底部 Toast 提示）；点红色录制圆点立即进入 `RECORDING` 并挂载捕获层；点关闭图标取消且不产生记录 |
| 当前界面直接录制 | 按包名过滤已移除：本应用、桌面、系统界面或任意第三方应用上的手势都会被记录并代理注入到下层窗口 |
| 捕获点击、长按、滑动、坐标、轨迹和间隔 | `GestureCaptureTracker` 对单指 `DOWN/MOVE/UP` 识别：路径长度或首尾位移达到阈值即 `SWIPE`（归一化轨迹点 + 相对时间戳 + 起终点 + 时长），否则 `TAP`；间隔为本次按下与上一次抬起的差值 |
| 结束自动保存 | 点胶囊绿色对勾（或通知「完成录制」）后回收浮层与捕获层，回到首页自动弹出保存弹窗；保存后成为当前回放脚本，点「不保存」丢弃 |
| 严格按原顺序回放 | 严格按下标顺序逐个分发 `GestureDescription`；下一步只在上一步 `onCompleted` 并更新进度后按间隔等待分发 |
| 进度与步骤一一对应 | `completedActions` 仅在完成回调中递增；共 5 步时开始 `0/5`，第 1 步完成 `1/5`…第 5 步完成结束；分发下一步等待期间不提前显示 |
| 回放完成停留当前页 + 胶囊驻留顶部（v1.5.0，v1.6.0 去除状态图标） | 有限/无限循环正常执行完成后停止前台服务并发送结果通知，**顶部胶囊不消失**：回到屏幕最上方居中切换为“回放完成”驻留态（▶ 再次回放 + ✕ 收起，不再显示无功能的 ✓ 状态图标），不自动回到本应用；循环 2 次全部完成同样停留与驻留 |
| 回放中暂停/停止 | `PLAYING` 胶囊只显示并启用暂停/停止图标按钮（约 103×44 dp，不再有左侧播放状态图标），调用真实 `pausePlayback` / `stopActiveOperation`；通知栏与音量快捷键同样可用；首页不再重复放置暂停/停止按钮 |
| 重叠手势自动穿透 | `OverlayGeometry` 判断手势范围（点击点/滑动外接矩形，外扩 6 dp）是否与胶囊相交；相交时服务临时 `FLAG_NOT_TOUCHABLE` 并等待 40 ms 再分发，结束后恢复按钮可点击；不相交步骤不增加延迟、按钮始终可用 |
| 无限循环 / 指定次数 | 无限循环或 1–9999 次；首页状态卡、进度条、通知实时显示轮次与已完成步数 |
| 可调速度 / 间隔 | 0.25×–4× 缩放动作时长与录制间隔；额外间隔 0–2000 ms；启动缓冲 100–2000 ms（速度/额外间隔/循环只在首页设置） |
| 暂停 / 继续 / 停止 | 胶囊按钮、通知栏、音量键快捷键；暂停冻结剩余等待；手势中暂停等当前完成并计入进度后再暂停；被取消手势不计完成，继续后重试当前步；停止立即取消在途手势并收起胶囊 |
| 液态玻璃底部导航与脚本管理（v1.5.0，排序 v1.6.0） | 底部为自绘 `LiquidGlassNavBar`：悬浮玻璃胶囊内仅两枚图标按钮（无文字标签），选中透镜滑动/过冲/拉伸、斜向高光、按压回弹与光晕；脚本条目同时显示“创建于 … / 更新于 …”，可「回放」「重命名」「编辑」「删除」；顶部「创建正序 / 创建倒序 / 更新正序 / 更新倒序」四种排序一键切换并持久化；当前脚本带「当前」徽章；删除当前脚本自动选择剩余脚本中创建最早的一个 |
| 首页折叠卡片（v1.5.0，v1.6.0 去遮罩） | 「回放设置」在「权限与后台」之上，均默认折叠；点击标题行只展开/折叠内容并旋转箭头，无点击水波纹、无阴影/遮罩/弹层 |
| 锚点透明小红圈与精度修复（v1.6.0） | 锚点窗口 48dp、主体透明，只在小窗口顶部绘制小号编号标签、中心绘制极细红色小圆圈（半径 7dp、线宽 0.95dp）与圆心红点；窗口带 `FLAG_LAYOUT_NO_LIMITS` + 挖孔模式 + `fitInsetsTypes=0`，圆心可到屏幕最上方 y=0 与四边；拖动带 `touchSlop` 且以真实圆心保持抓取偏移；锚点显示中心、保存坐标、回放落点统一为 `norm * 全屏宽高`（误差 ≤1px） |
| 编号标记位置编辑 | 真实界面上的锚点拖动：滑动起点整体平移、终点重建轨迹；胶囊 `‹ ›` 切换选中步骤并把重叠标记置顶；对勾写回保存并退出 |
| **回放时显示触摸轨迹（v1.4.0）** | 设置 → 录制与回放 →「回放时显示触摸轨迹」默认开启：普通回放与位置编辑内嵌执行时，点击显示按压点与扩散波纹、滑动沿轨迹推进并显示当前触点与渐隐尾迹；透明浮层 `FLAG_NOT_TOUCHABLE` 不拦截任何点击与自动化手势，完成后自动淡出，暂停/停止/断开时清除 |
| **位置编辑内嵌执行（v1.3.0，循环设置 1.3.1 修复）** | 编辑态胶囊点 ▶ 立即按当前锚点执行，**循环方式/次数、速度、额外间隔沿用首页「回放设置」**（无限循环持续执行；指定轮次全部完成后回到编辑态）；锚点持续可见且执行中穿透只读；当前步骤绿色脉冲、已完成变绿；支持随时暂停/继续/停止/保存；暂停拖动锚点后继续按新坐标重试当前步骤；停止/完成后留在编辑界面可重开/保存；外部触摸中断自动暂停 |
| 时间参数编辑 | 弹窗只修改时长（20–60000 ms）与间隔（0–600000 ms）；添加点击、删除、上移/下移、未保存返回确认、至少保留 1 个动作 |
| 状态与异常处理 | 状态徽章/文案、进度条、通知；手势取消宽限 700 ms、超时 `时长+3000 ms`、分发失败、浮层失败回滚、无障碍断开、晚到回调 generation 丢弃 |
| 静默启动提示（v1.3.0） | 开始录制、开始回放（含脚本页「回放」）不再弹出底部 Toast，由顶部胶囊与状态卡反馈 |

---

## 安装与首次配置

1. 安装 `dist/AutoClicker-v1.6.0-debug.apk`（或 `adb install -r dist/AutoClicker-v1.6.0-debug.apk`）。
2. 打开应用，点击首页「权限与后台」卡片标题展开（默认折叠），点击 **无障碍服务 · 去开启**，找到 **自动点击器 · 手势录制与回放** 并开启：
   - Android 13+ 侧载若提示「受限设置」，到 系统设置 → 应用信息 → 自动点击器 → 右上角菜单 → 选择「允许受限设置」后重试；
   - 返回应用，权限卡片显示 **已开启并连接** 即可。
3. 点击 **通知权限 · 去授权**（Android 13+ 建议：回放完成后结果通知、暂停/停止备用入口都依赖通知权限）。
4. 建议在「电池优化 · 去设置」中设为不限制；MIUI、ColorOS、OriginOS 等还需在系统管家中允许「自启动」「后台运行」。
5. 如需音量键快捷键，进入首页 **设置 → 快捷键** 绑定；如未生效，按上文说明重新开关一次无障碍服务。
6. 回放触摸轨迹默认开启，可在 **设置 → 录制与回放 → 回放时显示触摸轨迹** 中关闭（即时保存，下次回放生效）。

> 悬浮胶囊、捕获层与编号标记均由无障碍服务通过 `TYPE_ACCESSIBILITY_OVERLAY` 直接显示，**不需要** `SYSTEM_ALERT_WINDOW` 悬浮窗权限，也不需要读取屏幕内容。

---

## 使用方式

### 录制（小胶囊确认 → 立即在当前界面录制 → 自动弹保存窗）

1. 首页点击 **开始录制**：静默进入准备态（不弹底部提示），顶部居中弹出小胶囊（拖动柄 + 红色录制圆点 + ×），不立刻录制、不挂载捕获层；状态徽章变「准备录制」，录制按钮变「取消准备」。
2. 点击胶囊上的**红色录制圆点**：立即进入 `RECORDING` 并挂载捕获层；胶囊变为「红色状态点 + 绿色对勾」。可直接在当前界面（本应用、桌面或任意其他应用）上点击、长按、滑动，无需先打开或点击其他软件；捕获后先记录，再临时让捕获层不可触摸并通过 `dispatchGesture` 代理注入到下层窗口。
3. 点击胶囊**绿色对勾**或通知「完成录制」：回首页自动弹出保存弹窗，改名点「保存」并自动设为当前回放脚本，或点「不保存」丢弃；未录到动作时不弹保存窗。

### 回放（按钮可用、重叠自动穿透、完成后停留当前页）

1. 选择脚本（刚保存自动选中 / 脚本页「回放」/ 首页「更换」）；在首页「回放设置」调整循环方式与次数、回放速度、额外间隔、启动缓冲。
2. 首页点 **开始回放** 或脚本页点「回放」→ 静默退到后台并在顶部显示准备回放小胶囊（不再弹底部提示）→ 切到要操作的页面后点**播放三角** → 经过启动缓冲（默认 350 ms）后开始第 1 步。回放完成后可直接点驻留胶囊上的 ▶ 再次回放，或点 ✕ 收起。
3. **回放执行中（`PLAYING`）**：
   - 若设置中「回放时显示触摸轨迹」开启（默认），每一步手势执行时会在目标界面上显示绿色触控轨迹：点击为按压点 + 扩散波纹，滑动为沿轨迹推进的触点与渐隐轨迹线；该浮层透明且不拦截触摸/自动化点击，手势结束后自动淡出；
   - 胶囊只显示「拖动柄 + 靛蓝暂停按钮 + 灰色停止按钮」（约 103×44 dp），不再有左侧纯展示的播放状态图标；
   - 点 **暂停按钮** → 立即进入 `PAUSED`（若当前有手势在途，会等该手势完成并计入进度后再暂停）；点 **停止按钮** → 立即终止回放并移除胶囊；
   - 自动化点击不被打断：若某一步的点击点/滑动轨迹与胶囊窗口相交，服务仅在该手势分发前临时让胶囊穿透（等待 40 ms 生效）并在手势结束瞬间恢复可点击；
   - 通知栏「暂停/停止」与设置好的音量键快捷键也始终可用作备用。
4. 进度语义：开始时 `已完成 0/N 步`；第 k 步被系统确认完成后才显示 `k/N`；等待下一步间隔期间不会提前显示；多轮循环每轮独立从 `0/N` 计数。
5. **回放完成**：所有步骤/指定轮次（例如 2 次循环共两轮）全部完成后，停止前台服务并按设置发送结果通知，**保持停留在当前回放页面**，不自动跳回本应用；顶部小胶囊不消失，回到屏幕最上方居中并切换为“回放完成驻留胶囊”（▶ 再次回放 / ✕ 收起，无左侧状态图标）。点 ✕ 才会收起；点 ▶ 重新进入准备回放；若从结果通知或首页再次开始录制/回放，驻留胶囊自动切换为新状态。
6. 暂停与继续：
   - 暂停冻结等待剩余时间；胶囊切换为带「继续/停止」按钮的暂停样式，点继续恢复剩余等待；
   - 手势执行中通过通知/快捷键暂停：当前手势完成后计入进度再进入暂停；
   - 手指触摸导致当前手势被系统取消：700 ms 宽限内按暂停/停止仍生效；当前步未完成，暂停后继续会重试当前步；超时按异常中断处理（异常会回到首页提示）。

### 已保存脚本页与编辑

- 列表上方提供排序切换：「创建正序」（默认，创建越早越靠上）/「创建倒序」/「更新正序」/「更新倒序」，下方实时显示当前排序说明；选择即时生效并持久化，重启应用后保持。落盘与备份仍固定按创建时间升序；再次保存、编辑或重命名只刷新“更新于”时间，因此在创建排序下位置不变，在更新排序下会按最新更新时间重新排位。
- 每个条目同时显示“N 步 · X 点击 · Y 滑动”“创建于 MM-dd HH:mm”“更新于 MM-dd HH:mm”；当前回放脚本带「当前」徽章；可「回放」「重命名」「编辑」「删除」；删除当前脚本后自动选择剩余脚本中创建最早的一个。
- 点 **重命名** 弹窗会预填当前名称，只修改名称（不改动作、创建时间与排序），空名称会被拦截，保存后首页“回放脚本”同步显示新名称。
- 编辑器顶部「在屏幕上拖动标记调整位置」进入坐标编辑界面；「参数」弹窗只改时长与间隔；支持添加点击、删除、上移/下移，未保存返回会确认。

### 位置编辑内嵌执行脚本（v1.3.0 新增，v1.3.1 按回放设置循环）

1. 已保存脚本 →「编辑」→「在屏幕上拖动标记调整位置」：编辑器退到后台，真实界面上显示透明小锚点（点击为 `1/2/3/4…`，滑动为 `N` 与 `N终` 两个标记）：每个锚点只占 48dp 透明窗口，顶部是小号编号标签，点击位置用极细红色小圆圈（半径 7dp、线宽 0.95dp）+ 圆心小红点精确标出；红圈圆心就是实际点击/回放坐标，可拖到屏幕最上方与四边。按住锚点移动超过系统 touchSlop 才开始拖动，单纯点选不会改变坐标。
2. 编辑态小胶囊保持纯图标：`≡` 拖动 + `‹` / `›` 左右切换选中步骤（重叠锚点选中后置顶）+ **▶ 启动执行脚本** + **✓ 保存并退出** + **✕ 取消**。
3. 拖动锚点调整位置后点击胶囊上的 **▶**：立即按当前锚点坐标（包括还没保存的拖动）从第 1 步开始执行脚本，**循环方式与次数完全沿用首页「回放设置」**（无限循环：持续循环直到暂停/停止/退出；指定次数：完整执行对应轮次后自动结束），并沿用首页的回放速度与额外间隔。开始时同样有 120 ms 短缓冲。首页若打开可见 `执行中 · 第 x/y 轮 · 第 k/N 步 · 已完成 c/N 步`，通知栏同步显示轮次、进度与「暂停/停止执行」。
4. **执行中**：
   - 所有锚点持续可见：当前步骤红圈外显示绿色细脉冲环，已完成步骤编号标签变绿；此时锚点只读穿透（窗口 `FLAG_NOT_TOUCHABLE`），自动化点击会命中底层目标控件，不会被锚点遮挡；
   - 胶囊只显示可点击的「保存 + 暂停 + 停止」（无左侧播放状态图标）；点**暂停**冻结当前进度；点**停止**立即取消在途手势并回到可编辑锚点态；有未保存修改时点**保存**写回脚本且执行继续（没有修改时保存按钮置灰）。
5. **暂停后修改锚点**：锚点恢复可拖动；拖动锚点/滑动起终点会同步到待执行步骤与未保存标记。点 **继续** 会按**新坐标**执行/重试当前步骤（不会跳过，也不会重复已完成步骤）；也可以保存、停止，或停止后重新 ▶ 从头执行。
6. **完成 / 停止 / 退出**：
   - 有限循环（如首页设为 2 次）全部轮次完成后停留编辑界面并提示 `执行完成：已完成 X 轮，共 N 步，锚点保持可见，可继续调整后重新执行或保存`（循环 1 次时为 `执行完成：共 N 步…`），锚点与编辑胶囊继续显示，可直接再点 ▶ 重跑或继续编辑；无限循环不会自动结束，需点暂停/停止或退出编辑；
   - 停止只停止执行，保留锚点、胶囊与所有未保存拖动；
   - 点 **✓** 保存当前锚点并返回脚本编辑器；点 **✕** 退出（若本次会话中曾点过保存按钮，已保存的修改会保留并同步到编辑器，未保存的拖动丢弃）；
   - 执行中若被外部触摸打断手势，宽限 700 ms 后自动进入暂停（不退出编辑、不报错）；若手势分发失败则回到可编辑态并显示错误状态；无障碍服务断开时才中止会话并同步编辑器。
7. 执行中暂停/继续/停止也可通过通知栏按钮或音量键快捷键（若已绑定）操作（首页已不再放置暂停/停止按钮，统一由顶部胶囊控制）。

---

## 状态机与关键实现

### 1. 状态机

```
IDLE → PREPARING_RECORD → RECORDING → IDLE（生成待保存脚本）
IDLE → PREPARING_PLAYBACK → PLAYING ⇄ PAUSED → IDLE
IDLE → POSITION_EDIT（NONE ⇄ RUNNING ⇄ PAUSED）→ IDLE
```

- 位置编辑内嵌执行不新增 `AutomationMode`，而是在 `POSITION_EDIT` 内用 `PositionEditRunState` 区分：
  - `NONE`：仅编辑锚点；
  - `RUNNING`：按当前锚点执行，`playbackTotalLoops = settings.effectiveLoops`（0=无限循环，否则 1–9999），复用普通回放的换轮、等待/手势/超时/取消宽限/重叠穿透机制；
  - `PAUSED`：冻结进度、锚点可拖动、继续按新坐标重试当前步骤。
- 回放引擎判断是否继续运行统一改为 `snapshot.isPlaybackEngineRunning`（`PLAYING` 或 `POSITION_EDIT + RUNNING`），因此等待、分发、完成回调、暂停、继续、失败路径对内嵌执行完全一致；差别集中在 `enterPaused/resumePlayback/completePlayback/failPlayback` 的分支：
  - 进入暂停保持 `POSITION_EDIT` 并把 `actionIndex/positionEditRunStep` 指向待执行步骤；
  - 换轮复用 `onGestureCompleted()` 通用分支：一轮最后一步完成后 `playbackLoop++ / playbackIndex=0 / playbackCompleted=0`，按第 1 步间隔等待后进入下一轮（与普通回放一致），状态更新为 `第 x/y 轮`；
  - 有限轮次全部完成调用 `completePositionEditRun()`：清回调、`runState=NONE`、恢复选中锚点、**不隐藏浮层、不停止前台服务、不调用 `bringEditorToFront()`**；
  - 失败调用 `failPositionEditRun()`：锚点保留并回到 `NONE` 报错状态（host 为空即服务断开时退出会话并同步编辑器）；
  - 停止调用 `stopPositionEditRun()`：取消在途手势与等待、回到 `NONE` 保留编辑态与未保存修改。
- 内嵌执行固定 120 ms 启动/继续短缓冲（`POSITION_EDIT_RUN_SETTLE_MS`）：覆盖手指离开胶囊与锚点/胶囊穿透标志生效时间；循环方式/次数由首页回放设置决定；步骤间与轮次间等待沿用 `round(录制间隔/倍速) + 额外间隔`，动作时长沿用 `round(录制时长/倍速)`。
- 取消准备（录制/回放）统一走 `cancelPreparing`；普通回放正常完成保持停留在当前页面，不调用 `bringMainToFront()`，并调用 `showPlaybackCompletedOverlay()` 让顶部胶囊驻留（`AutomationSnapshot.playbackCapsuleVisible=true`）；异常中止/手动停止仍 `hideOverlays()` 收起并回首页提示错误。

### 2. 胶囊渲染与动态穿透

- `OverlayPresentation` 新增第三个按钮字段（`extraIconRes/extraDescription/extraBackgroundRes/showExtra`），对应布局 `btnPanelExtra`（位于 `‹ ›` 与主按钮之间）：
  - 位置编辑 `NONE`：`primary = ✓`（完成位置调整）、`secondary = ✕`、`extra = ▶`（启动执行脚本，靛蓝底）、显示 `‹ ›` 与拖动柄；
  - `RUNNING`：`primary = ⏸`（暂停执行）、`secondary = ⏹`（停止执行并保留锚点编辑）、`extra = 💾`（保存锚点修改）；隐藏 `‹ ›`；
  - `PAUSED`：`primary = ▶`（继续执行）、`secondary = ⏹`、`extra = 💾`；隐藏 `‹ ›`；
  - 普通回放 `PLAYING`：`primary = ⏸`、`secondary = ⏹`；`PAUSED`：`primary = ▶`、`secondary = ⏹`；`playbackFinished()`：`primary = ▶`（再次回放）、`secondary = ✕`（收起胶囊）——以上回放相关状态均不再设置 `statusIconRes`（0），胶囊只保留真正可点击的按钮；录制状态保留红色录制状态点，准备态保持不变。
- `OverlayPresentations.of(snapshot)` 按完整快照解析位置编辑三态；`refreshOverlay()` 按快照设置按钮可见性、图标、背景，并在执行/暂停态当 `positionEditDirty == false` 时把保存按钮置灰禁用（`alpha=0.4`）。
- **锚点状态与穿透**：`applyPositionMarkerStates(snapshot)` 遍历所有 `MarkerHandle`：
  - `highlighted`：编辑/暂停态跟随选中步骤（`actionIndex`）；执行中跟随当前执行步骤（`positionEditRunStep`）；
  - `executing`：仅 `RUNNING` 且步骤为当前执行步骤 → 红圈外绿色细脉冲环 + 绿色编号标签；
  - `completed`：执行/暂停中步骤下标小于当前步骤 → 编号标签变绿（红圈保持红色以标示真实点击位置）；
  - `setMarkerTouchable(handle, touchable = !running)`：执行中给锚点窗口加 `FLAG_NOT_TOUCHABLE`（锚点仍绘制可见，但触摸与自动化手势穿透到下层应用），暂停/编辑态移除该标志恢复拖动。`handleMarkerTouch` 在 `RUNNING` 时直接忽略触摸兜底。
- 点击处理：
  - 主按钮：`POSITION_EDIT` 下 `NONE → completePositionEdit()`、`RUNNING → pausePlayback()`、`PAUSED → resumePlayback()`；
  - 次按钮：`POSITION_EDIT` 下 `NONE → cancelPositionEdit()`、`RUNNING/PAUSED → stopPositionEditRun()`；
  - 第三个按钮：`NONE → startPositionEditRun()`、`RUNNING/PAUSED → savePositionEditChanges()`。
- 胶囊与重叠手势：`prepareAutomationPassthrough()` 的条件由 `mode == PLAYING` 放宽为 `snapshot.isPlaybackEngineRunning`，因此位置编辑执行中若某步落在胶囊上，同样在分发前临时 40 ms 穿透并在手势结束后恢复按钮可点击。

### 3. 位置编辑状态同步与保存

- 新增快照字段：`positionEditRunState`、`positionEditRunStep`（1-based 当前执行/待执行步骤）、`positionEditDirty`（当前锚点相对已保存脚本是否有修改）；`AutomationSnapshot` 新增派生属性 `isPlaybackEngineRunning`、`isPositionEditRunActive`。
- `positionEditSelected`（用户选中锚点）与执行步骤分离：执行中不允许切换选中；暂停时点击锚点可选中其他步骤，继续时自动把高亮/下标切回待执行步骤；完成/停止/失败恢复为用户选中步骤。
- `movePositionEditHandle()`：`RUNNING` 时直接忽略（锚点只读）；`PAUSED` 时除更新 `positionEditActions[index]` 外同步 `playbackEvents[index]`，使继续执行直接使用新坐标；每次拖动更新 `positionEditDirty`，`onPositionEditHandleDragEnd()` 刷新胶囊保存按钮可用态与状态文案。
- `savePositionEditChanges()`：将当前 `positionEditActions` 写回 `ScriptStore`、更新 `positionEditOriginal` 与 `positionEditOutcome(completed=true, script=saved)`、`positionEditSavedAny=true`、`positionEditDirty=false`，按 `RUNNING/PAUSED/NONE` 给出不同状态文案；不打断执行、不退出会话。
- `completePositionEdit()`：若在运行/暂停中先调用 `stopPositionEditRunEngineOnly()` 终止引擎并取消在途手势，再保存并退出（返回编辑器）。
- `cancelPositionEdit()`：若本次会话中保存过（`positionEditSavedAny`），outcome 返回 `completed=true` + 最后保存的脚本，状态提示「已退出位置调整，已保留之前保存的修改」；否则 `completed=false` 丢弃全部修改。
- 编辑器中未保存的时长/间隔修改在做位置编辑时仍会一并带入并在保存/完成时写回；位置编辑期间编辑器被回收后返回，仍通过 `EXTRA_SCRIPT_ID` 与 outcome 恢复。

### 4. 确认后立即录制当前界面（v1.2.1 保留）

- `prepareRecording()` 仅启动前台服务并显示纯图标准备胶囊，不挂载捕获层；点红色录制圆点 → 先置 `RECORDING`，服务执行「移除胶囊 → 添加捕获层 → 重新添加胶囊」；已删除包名门控、`recordingArmed`、5 秒自动武装与 Manifest 桌面 `<queries>`；`onGestureCaptured()` 在录制模式下无条件记录并代理当前界面手势。
- 开始录制/回放不再弹 Toast：`MainActivity` 的 `startRecordingPreparation()` 与 `startPlaybackPreparation()` 只驱动状态机与界面渲染。

### 5. 回放进度、顺序与动态穿透（v1.2.0 / v1.2.2 保留）

- 快照字段：`actionIndex` 仅表示当前正在执行/即将执行的步骤；`completedActions` 表示当前轮次内已确认完成数，首页/通知/进度条只读该字段。
- `completedActions` 只在 `GestureResultCallback.onCompleted` 中递增，`generation` 校验丢弃迟到/旧回调；完成第 k 步后先刷新为 `k/N`，再等待第 k+1 步间隔并分发；等待中暂停保持下标与完成数；手势中暂停先计完成再暂停；取消的手势不计完成，继续后重试当前步；循环边界完成后进入下一轮或结束。
- 时序：动作时长 = `round(录制时长 / 倍速)`（20–60000 ms）；等待 = `round(录制间隔 / 倍速) + 额外间隔`；普通回放首轮第 1 步使用启动缓冲（默认 350 ms），位置编辑内嵌执行使用固定 120 ms 短缓冲；重叠手势额外增加 40 ms 穿透生效等待（仅该步，不改变保存的脚本间隔）。
- 异常处理：取消宽限 700 ms、看门狗超时 `动作时长 + 3000 ms`、分发失败、浮层失败回滚、无障碍断开、晚到回调丢弃；位置编辑内嵌执行遇到手势被外部触摸取消时自动暂停而不是中止。

### 6. 回放触摸轨迹（v1.4.0）

- 设置模型新增 `showPlaybackTrail: Boolean = true`，`SettingsStore` 使用键 `show_playback_trail` 读写；设置页「录制与回放」分组新增 `switchShowPlaybackTrail`（文案「回放时显示触摸轨迹」）及说明文案。
- 回放引擎（普通回放与位置编辑内嵌执行共用 `dispatchGestureNow()`）：
  - 分发手势前若 `playbackSettings.showPlaybackTrail` 为 true，调用 `host.beginPlaybackTrail(event, durationMs)`，`durationMs` 为按倍速缩放后的实际手势时长；
  - `GestureResultCallback.onCompleted/onCancelled` 调用 `host.endPlaybackTrail()` 触发淡出；
  - `clearAllPlaybackCallbacks()` 与 `enterPaused()` 调用 `host.hidePlaybackTrail()` 立即清除并移除浮层（覆盖停止、完成、失败、暂停、切换准备/位置编辑、无障碍断开等路径）。
- `AutoClickAccessibilityService` 实现轨迹浮层：
  - `PlaybackTrailView` 以 `TYPE_ACCESSIBILITY_OVERLAY` 添加在可用显示区域，flags 固定包含 `FLAG_NOT_TOUCHABLE | FLAG_NOT_FOCUSABLE | FLAG_NOT_TOUCH_MODAL | FLAG_LAYOUT_IN_SCREEN`（按设置附加 `FLAG_KEEP_SCREEN_ON`），不接收也不拦截任何触摸、不参与自动化手势命中；
  - 首次添加时先临时移除胶囊与编号锚点窗口，添加轨迹层后再按原顺序加回，保证胶囊按钮与锚点编号始终显示在轨迹之上；`hideOverlays()`、`handleDisconnect()`、`onConfigurationChanged()` 与 `showPositionEditOverlay()` 均正确移除/更新轨迹层；
  - 视图按归一化坐标映射到窗口局部坐标（点击 = 落点；滑动 = 采样轨迹/起终点连线），`onDraw` 使用 `SystemClock.uptimeMillis` 计算进度：点击绘制扩散波纹 + 中心点，滑动沿累计长度插值当前触点并绘制白色描边、逐段渐隐的绿色轨迹与当前触点光环；释放后 260 ms 淡出并清空，另有 900 ms 无回调兜底淡出；`clear()` 立即清空并停止动画。

### 7. 设置精简与存储

- `AutomationSettings` 保留 20 个设置字段：回放参数（循环方式/次数、速度、额外间隔）、滑动阈值、录制触摸轨迹、**回放触摸轨迹**、启动缓冲、胶囊不透明度、位置记忆、常亮、音量上/下快捷键、主题、紧凑布局、备份目录、自动备份、Toast、结果通知、震动反馈。每一项均在 `app/src/main/java` 中有实际读取路径。
- 已删除 `showStepProgress` 字段及界面/通知/存储逻辑；`SettingsStore.load()` 检测到旧版 `show_step_progress` 键时自动移除。
- 设置页仅保留：录制行为（阈值/轨迹/启动缓冲）、悬浮胶囊（不透明度/位置记忆/常亮）、快捷键、外观布局、备份、提示反馈；回放速度/额外间隔/循环设置只在首页「回放设置」出现。
- 主数据 `files/scripts.json` 使用临时文件 + 重命名 + `fsync` 原子写入；备份失败不影响主数据；损坏 JSON 回退空列表。

---

## 权限与后台稳定性

| 权限 / 能力 | 是否必需 | 用途与说明 |
| --- | --- | --- |
| 无障碍服务（`BIND_ACCESSIBILITY_SERVICE`） | 必需 | `dispatchGesture` 手势注入；显示 `TYPE_ACCESSIBILITY_OVERLAY` 胶囊、捕获层、编号标记；`canRetrieveWindowContent=false`，不读取屏幕文字/节点；声明按键过滤以支持可选音量键快捷键 |
| `POST_NOTIFICATIONS`（Android 13+） | 建议 | 常驻控制通知、回放完成/异常结果通知与暂停/停止备用入口；未授权仍可运行 |
| 前台服务 `FOREGROUND_SERVICE` + `FOREGROUND_SERVICE_SPECIAL_USE` | 自动授予 | 准备录制、录制、准备回放、回放、位置编辑（含内嵌执行）全程常驻通知并提升进程优先级；普通回放完成、位置编辑退出后自动停止 |
| `VIBRATE` | 自动授予 | 仅用于设置项「每完成一步动作震动反馈」与内嵌执行完成反馈 |
| 电池优化忽略 | 可选 | 只打开系统电池优化列表，不申请强制忽略弹窗权限 |
| 悬浮窗（`SYSTEM_ALERT_WINDOW`） | 不需要 | 胶囊与锚点均由无障碍服务直接提供 |
| 存储权限 | 不需要 | 主数据在应用私有目录；备份目录通过 SAF 授权访问 |

**稳定性设计**：

- 准备、录制、回放、位置编辑（含内嵌执行）开始时启动前台服务，通知栏提供对应状态的取消/完成/暂停/继续/停止动作；回到空闲自动停止服务并移除通知。
- 无障碍服务断开时立即清理捕获层、锚点、胶囊、按键拦截记录与计时任务，并按阶段保留数据/上报错误；位置编辑中若已保存过则编辑器结果保留已保存版本。
- 胶囊与锚点的临时穿透只作用于自动化手势相关窗口；完成/取消/超时/停止/断开/状态切换全部路径都会恢复或移除对应标志，避免残留 `FLAG_NOT_TOUCHABLE`。
- 自动备份异步执行，不阻塞脚本保存；备份失败不影响主数据。
- 编辑器在位置编辑期间被系统回收时，服务唤起编辑器携带 `scriptId`，可从已保存结果恢复。

---

## 工程结构

```
AutoClicker/
├── app/
│   ├── build.gradle.kts
│   ├── proguard-rules.pro
│   └── src/
│       ├── main/
│       │   ├── AndroidManifest.xml
│       │   ├── java/com/autoclicker/app/
│       │   │   ├── AutoClickApp.kt
│       │   │   ├── core/
│       │   │   │   ├── AutomationHost.kt              # 新增 showPlaybackCompletedOverlay()
│       │   │   │   └── AutomationManager.kt         # 回放引擎复用、位置编辑内嵌执行、回放完成驻留胶囊、重命名脚本
│       │   │   ├── data/
│       │   │   │   ├── ScriptStore.kt               # 固定按创建时间升序落盘、renameScript()
│       │   │   │   ├── SettingsStore.kt             # 持久化 20 项设置、旧键清理、脚本排序 script_sort_order
│       │   │   │   ├── BackupStore.kt
│       │   │   │   └── OverlayPositionStore.kt
│       │   │   ├── model/
│       │   │   │   ├── ActionEvent.kt / Script.kt
│       │   │   │   ├── AutomationSettings.kt        # 含 showPlaybackTrail、ShortcutRouter（位置编辑执行态支持暂停键）
│       │   │   │   ├── AutomationSnapshot.kt        # 含 PositionEditRunState / positionEditDirty / playbackCapsuleVisible
│       │   │   │   ├── ScriptSortOrder.kt           # v1.6.0：创建/更新 × 正序/倒序 四种排序
│       │   │   │   ├── GestureCaptureTracker.kt
│       │   │   │   ├── ScriptCodec.kt
│       │   │   │   └── PlaybackTiming.kt
│       │   │   ├── overlay/
│       │   │   │   ├── OverlayPresentation.kt       # 位置编辑三态：▶ 执行 / 保存+暂停+停止 / 保存+继续+停止
│       │   │   │   ├── OverlayGeometry.kt           # 手势与胶囊相交判断（纯逻辑）
│       │   │   │   ├── MarkerGeometry.kt            # v1.6.0：锚点全屏坐标/窗口中心/NO_LIMITS/挖孔/insets 参数
│       │   │   │   ├── RecordingCaptureView.kt
│       │   │   │   ├── PlaybackTrailView.kt         # v1.4.0：回放点击波纹/滑动轨迹（不可触摸透明浮层）
│       │   │   │   └── PositionMarkerView.kt        # v1.6.0：48dp 透明主体 + 小号编号 + 极细红圈 / 绿色细脉冲
│       │   │   ├── service/
│       │   │   │   ├── AutoClickAccessibilityService.kt  # 锚点全屏窗口参数、touchSlop 拖动、执行态穿透、快捷键
│       │   │   │   ├── AutomationForegroundService.kt
│       │   │   │   ├── GestureFactory.kt
│       │   │   │   └── NotificationHelper.kt        # 位置编辑编辑/执行/暂停通知与动作
│       │   │   ├── ui/
│       │   │   │   ├── MainActivity.kt              # 首页折叠卡片（无遮罩）、脚本排序切换、重命名、移除暂停/停止按钮
│       │   │   │   ├── LiquidGlassNavBar.kt         # v1.5.0：液态玻璃双图标底部导航（自绘玻璃/透镜动效）
│       │   │   │   ├── SettingsActivity.kt
│       │   │   │   ├── ScriptEditorActivity.kt
│       │   │   │   ├── ScriptListAdapter.kt / ActionEditAdapter.kt
│       │   │   └── util/
│       │   │       ├── AccessibilityGuide.kt / Feedback.kt / Haptics.kt
│       │   │       ├── ThemeController.kt / DisplayUtils.kt / Formatters.kt
│       │   └── res/
│       │       ├── layout/ (activity_main（折叠卡片 + LiquidGlassNavBar）、activity_settings、activity_script_editor、view_control_panel、dialog_*、item_script（创建于/更新于 + 重命名）)
│       │       ├── drawable/（含 ic_expand_more.xml、ic_save.xml 等）、values/（含 ids.xml 定义 nav_home/nav_scripts）、values-night/colors.xml、values-v27/、color/、xml/、mipmap-anydpi-v26/
│       └── test/java/com/autoclicker/app/           # 23 个测试类、83 项测试
├── docs/screenshots/                                # 12 张 v1.6.0 预览（含 position_marker.png）
├── dist/AutoClicker-v1.6.0-debug.apk
├── dist/AutoClicker-v1.6.0-source.zip
├── gradle/wrapper/
├── build.gradle.kts / settings.gradle.kts / gradle.properties
└── README.md
```

---

## 构建与测试

### 环境要求

- JDK 17
- Android SDK：Platform `android-35`、Build-Tools `35.0.0`
- Gradle 8.9（已带 Wrapper）
- Android Studio Ladybug / Meerkat 或更新版本可直接打开

### 命令行

```bash
# Windows 使用 gradlew.bat
./gradlew testDebugUnitTest     # 全部单元测试 + Robolectric 状态机/界面/胶囊测试
./gradlew assembleDebug         # 可安装 Debug APK
./gradlew lintDebug             # Android Lint
./gradlew assembleRelease       # 未签名 Release APK
```

产物路径：

- Debug：`app/build/outputs/apk/debug/app-debug.apk`（交付副本 `dist/AutoClicker-v1.6.0-debug.apk`，6,189,590 字节）
- Release 未签名：`app/build/outputs/apk/release/app-release-unsigned.apk`（4,945,637 字节）
- Lint 报告：`app/build/reports/lint-results-debug.html`
- 测试报告：`app/build/reports/tests/testDebugUnitTest/index.html`
- 界面截图与胶囊预览：`docs/screenshots/*.png`（运行 `ScreenshotCaptureTest` / `CapsulePreviewTest` 时同时输出到 `app/build/screenshots/`）

`gradle/wrapper/gradle-wrapper.properties` 使用带 SHA-256 校验的镜像分发包（可替换为官方地址）：

```properties
distributionUrl=https\://mirrors.cloud.tencent.com/gradle/gradle-8.9-bin.zip
distributionSha256Sum=d725d707bfabd4dfdc958c624003b3c80accc03f7037b5122c4b1d0ef15cecab
```

`local.properties` 当前指向本机 `D:\AndroidDev\sdk`，迁移到其他电脑时请改为自己的 SDK 路径（Android Studio 会自动提示/生成）。

### 本次实际验证结果（v1.6.0）

| 验证项 | 结果 |
| --- | --- |
| `assembleDebug` | 成功；Debug APK 6,189,590 字节（约 5.9 MB）；`apksigner verify` v2 通过、`zipalign -c` 通过 |
| `assembleRelease` | 成功；未签名 Release APK 4,945,637 字节（约 4.7 MB，`minifyEnabled=false`） |
| `lintDebug` | **0 errors**；剩余为硬编码中文、`SetTextI18n`、`TooManyViews`、`Overdraw`、`InlinedApi` 等风格提示 |
| `testDebugUnitTest` | **83 项测试全部通过，0 失败 / 0 跳过**（23 个测试类） |
| APK 配置核验 | `versionCode=10 / versionName=1.6.0 / minSdk=26 / targetSdk=35`；无障碍配置 `canPerformGestures=true`、`canRequestFilterKeyEvents=true`、`accessibilityFlags=0x21` |
| 源码包 | 解压到全新目录后 `./gradlew assembleDebug` 独立构建通过 |

测试分布（共 83 项）：

- `ScriptCodecTest`（5）：JSON 往返、字段清洗、损坏 JSON、名称清洗。
- `PlaybackTimingTest`（4）：倍速时长、启动缓冲、间隔/额外间隔、进度边界。
- `ActionTransformsTest`（6）：点击/滑动参数编辑、轨迹重建、整体平移保持形状、边界约束。
- `GestureCaptureTrackerTest`（6）：点击、滑动轨迹/起终点/时长、下滑与下一次间隔、快速轻扫、曲线折返、取消手势不影响间隔。
- `GestureFactoryTest`（4）：点击单点路径与倍速时长、滑动路径包围盒、仅起终点滑动、代理时长压缩。
- `ShortcutRouterTest`（4）：关闭快捷键不拦截、暂停/继续仅在回放态或位置编辑内嵌执行时生效、停止当前操作覆盖全部运行态、主题模式映射。
- `SettingsStoreTest`（7，+1）：全部设置字段往返、越界归一化、恢复默认保留选中脚本、旧 `show_step_progress` 键清除、回放触摸轨迹默认开启、**脚本排序默认创建正序且持久化、恢复默认设置不重置排序**、备份目录描述与位置持久化。
- `ScriptStoreTest`（2）：乱序创建后按创建时间升序返回；再次保存最早创建的脚本后位置仍在最上；重载后顺序与时间戳一致；`renameScript()` 只改名称、保留 `createdAt`、刷新 `updatedAt`。
- **`ScriptSortOrderTest`（2，新增）**：四种排序（创建/更新 × 正序/倒序）结果、不修改原列表；时间戳相同按创建时间与 id 稳定兜底。
- `OverlayGeometryTest`（4）：点击在胶囊内/边缘相交、点击远离不相交、滑动穿越胶囊相交与远离不相交、轨迹外接矩形与越界归一化。
- **`MarkerGeometryTest`（4，新增）**：
  1. 锚点窗口中心（红圈圆心）与 `norm * width/height` 逐点一致、与 `GestureFactory.toScreen` 回放落点误差 ≤1px（含 `(0,0)` 最左上、`(1,1)` 最右下）；
  2. 顶部 `y=0` 时窗口 `lp.y = -size/2` 为负、圆心恰为 0（可到屏幕最上方），四边允许越出屏幕；顶部手势落点为 0；
  3. 窗口标志含 `FLAG_LAYOUT_NO_LIMITS | FLAG_LAYOUT_IN_SCREEN | FLAG_NOT_FOCUSABLE | FLAG_NOT_TOUCH_MODAL | FLAG_KEEP_SCREEN_ON`，cutout 模式 API 30+/28–29/26 分别为 `ALWAYS` / `SHORT_EDGES` / `null`，`fitInsetsTypes == 0`，窗口 48dp；
  4. 拖动归一化与窗口坐标无损互逆（误差 ≤0.51px），越界夹取到 0/1。
- **`PositionMarkerViewTest`（1，新增）**：原生图形渲染 48dp 锚点——四角与主体透明、顶部小号编号标签可见、半径 7dp 四向采样为红色、圆心为红点、可见像素 <25%、红色标记像素极少；并输出 `position_marker.png` 预览（浅/深 × 5 状态）。
- `OverlayPresentationTest`（9）：真实布局无文字控件、含第三个图标按钮；准备录制/录制/空闲图标映射；**回放中/暂停/位置编辑执行中与暂停/回放完成驻留态均不再有 `statusIconRes`**；回放完成驻留态为 ▶ 再次回放 + ✕ 收起胶囊。
- `CapsulePreviewTest`（1）：按 9 种状态渲染并输出 `capsule_states.png`（回放中 103dp、位置编辑执行/暂停 137dp、完成驻留 103dp，均 ≤ 对应上限且高度 ≤48dp）。
- `AutomationManagerPlaybackTest`（5 个方法）：主状态机 9 个场景（含 2 轮循环完成后 `bringToFrontCount == 0`、不调用 `hideOverlays`、驻留标记与收起/再次回放）；5 步脚本 `0/5 → … → 5/5` 严格顺序；重叠手势临时穿透 + 40 ms；启动缓冲；回放触摸轨迹生命周期。
- `AutomationManagerRecordingTest`（1 个方法 8 个场景）：准备态不记录、取消、确认后录制、点击+滑动记录、停止/保存/丢弃、零动作、失败回滚、断开与中断保留。
- `AutomationManagerPositionEditTest`（2）：进入标记编辑、切换/越界、拖动点击、滑动起点平移、终点重建、完成保存、取消/失败/断开不改脚本。
- `AutomationManagerPositionEditRunTest`（6）：循环 1 次/2 次/无限循环、暂停拖动继续重试、保存与丢弃、失败/触摸自动暂停/断开。
- `PlaybackTrailViewTest`（1）：点击波纹与滑动轨迹渲染、清空、淡出，并输出 `playback_trail.png`。
- `MainActivityFlowTest`（3，+1）：主流程端到端（默认折叠态/顺序/展开收起/无暂停停止按钮、准备/取消/录制+滑动/自动保存、回放进度 `0/2 → 1/2`、脚本页显示创建于/更新于与重命名入口、编辑/位置编辑/添加/删除/不保存/设置入口）；`savedScripts_sortByCreationAscendingShowBothTimesAndRename`（默认创建升序、更新最早脚本不改变位置、重命名校验与刷新）；**`savedScripts_sortSwitchingByCreatedAndUpdatedOrders_andPersists`（新增：切换创建倒序/更新正序/更新倒序后列表顺序与说明同步更新并持久化，重开应用保持选择）**。
- `LiquidGlassNavBarTest`（2）：仅 2 个无文字图标按钮、点击/重选/拒绝/程序化选择。
- `SettingsActivityTest`（3）：设置默认值、开关与快捷键持久化、主题切换、恢复默认保留选中脚本。
- `ScreenshotCaptureTest`（1）：渲染首页初始折叠态/展开回放设置/展开权限与后台/回放中/脚本页（含排序切换条与 3 个脚本）/编辑器/设置页三张共 9 张 PNG（连同 `CapsulePreviewTest`、`PlaybackTrailViewTest`、`PositionMarkerViewTest` 共 12 张）。

### 验证边界（请知悉）

- 当前构建环境无可用硬件虚拟化，Android 模拟器无法启动，因此**未在真机/模拟器上实际执行无障碍胶囊/锚点窗口的层级与 `FLAG_NOT_TOUCHABLE` 切换、`dispatchGesture` 穿透、当前界面录制代理、音量键过滤与 SAF 备份写入**；这些链路由状态机测试、几何/呈现模型测试、配置核验与 Robolectric 界面测试覆盖，真实窗口层级与系统手势路由仍依赖设备验证。
- 建议首次真机走查清单：
  1. **折叠卡片无遮罩（v1.6.0）**：首页点击「回放设置」「权限与后台」标题行，确认只展开/折叠对应内容、箭头旋转，过程中**没有**水波纹、灰色遮罩、额外阴影、弹窗或浮层；再点一次收起。
  2. **脚本排序切换（v1.6.0）**：已保存脚本页确认顶部有「创建正序 / 创建倒序 / 更新正序 / 更新倒序」四个按钮和“当前排序”说明；依次点击验证列表顺序变化；编辑保存某个脚本后切到更新倒序确认它排到最上；杀掉应用重开确认排序选择保留。
  3. **回放胶囊无状态图标（v1.6.0）**：普通回放中/暂停、位置编辑锚点执行中/暂停、回放完成驻留时，确认胶囊只显示可点击按钮，左侧不再出现绿色 ▶ 或琥珀 ⏸ 等纯展示图标；按钮仍可正常暂停/继续/停止/再次回放/收起。
  4. **锚点新外观（v1.6.0）**：已保存脚本 → 编辑 →「在屏幕上拖动标记调整位置」：确认锚点主体透明、只剩顶部小号编号标签与极细红色小圆圈 + 圆心红点（滑动终点为 `N终`）；选中为靛蓝细环、执行中为绿色细脉冲环、已完成为绿色小标签；对照底下的真实界面确认红圈圆心就是目标点击位置。
  5. **锚点精度与顶部可达（v1.6.0）**：把点击锚点拖到屏幕最上方（进入状态栏/刘海区域，圆心贴到 y≈0）、最左、最右、最下；点「▶」或保存后正常回放，确认自动化点击落在红圈圆心位置（与标记显示位置一致，不再有纵向偏移或只能到状态栏下方的问题）；轻点锚点不拖动时确认坐标不漂移。
  6. **回放完成后胶囊驻留**：正常回放一个脚本（含无限循环手动停止与指定次数自动完成）：完成后确认停留在目标页面、顶部居中出现 ▶ 再次回放 + ✕ 收起胶囊且不消失；点 ▶ 能再次进入准备回放并开始；点 ✕ 能收起胶囊；回放失败/手动停止时胶囊仍按原逻辑收起。
  7. **首页折叠与精简**：冷启动确认标题下无小字、操作控制卡片无暂停/停止按钮、「回放设置」在「权限与后台」之上且两张卡片均折叠；杀掉应用重新打开仍默认折叠。
  8. **已保存脚本**：创建 3 个脚本（间隔数秒），确认每条同时显示“创建于/更新于”；重命名验证空名校验、合法重命名后首页“回放脚本”同步、重启后新名称保留。
  9. **液态玻璃底部导航**：确认底部只有两个图标按钮无文字；浅色/深色主题下观察玻璃胶囊、选中透镜滑动/回弹、按压光晕与高光扫过；点击两个按钮切换页面、选中态清晰、无障碍朗读“首页/已保存脚本”；真机上关注软件图层阴影的流畅度。
  10. **位置编辑内嵌执行**：执行中/暂停时锚点持续可见、胶囊显示保存/暂停（继续）/停止；暂停拖动锚点后继续按新坐标重试；停止保留编辑态；保存写回正常；循环方式/次数/速度/额外间隔与首页回放设置一致。
  11. 回放一个循环 2 次的短脚本：两轮完成后确认页面停留在目标应用且胶囊驻留；回放执行期间胶囊暂停/停止按钮可用；录制一个点击胶囊所在位置的脚本确认点击仍命中底层按钮。
  12. 首页点击「开始录制」「开始回放」、脚本页点「回放」：确认底部不再弹出 Toast；顶部胶囊与状态卡正常。
  13. 打开设置页确认「回放时显示触摸轨迹」默认开启；分别用点击/滑动脚本回放（含位置编辑内嵌执行）观察绿色触控轨迹与波纹显示、不遮挡胶囊按钮/锚点编号、不拦截自动化点击；关闭开关后回放不再显示轨迹，重启应用后开关状态保留。
  14. 设置项、脚本编辑/删除、无障碍关闭/强停清理与提示；旧版本覆盖安装后脚本、排序选择、创建/更新时间与有效设置保留。

---

## 已知限制与适配提示

- **锚点窗口覆盖全屏（v1.6.0）**：位置编辑锚点窗口使用 `FLAG_LAYOUT_NO_LIMITS` 与挖孔模式设置，已允许圆心到达 y=0（屏幕最上方）及四边越界；但不同厂商 ROM 对无障碍悬浮窗能否覆盖状态栏/挖孔区域、以及状态栏区域触摸分发的处理可能不同——若个别机型上最顶部仍被系统拦截，可把锚点放在状态栏下方一点点，其余位置精度不受影响；这是系统窗口策略限制，不是坐标换算误差。
- **锚点窗口 48dp 透明触控区域（v1.6.0）**：视觉上只有极细红圈与小号编号，但窗口仍是 48×48 dp 的透明可点击区域（用于选中/拖动并满足最小点击尺寸）；多个锚点非常接近时仍会由上方窗口优先接收触摸，可用胶囊 `‹ ›` 切换选中步骤把目标锚点置顶。
- **脚本排序与落盘顺序（v1.6.0）**：界面排序只影响显示顺序（创建正序/倒序、更新正序/倒序），`files/scripts.json` 与备份文件仍固定按创建时间升序保存；恢复默认设置不会重置脚本页排序选择。
- **回放完成后的驻留胶囊（v1.5.0）**：普通回放正常完成后胶囊固定回到屏幕顶部居中并继续显示，直至点 ✕ 收起、重新开始录制/回放或无障碍服务断开；在顶部可能遮挡目标应用的小范围控件，可拖动 `≡` 手柄暂时移开（是否记住位置遵循「记住悬浮胶囊位置」设置）或点 ✕ 收起。异常中止与手动停止不会驻留。
- **液态玻璃底部导航（v1.5.0）**：为纯 Canvas 自绘（Glass/透镜渐变、阴影、高光、折射色与动效），不依赖系统模糊 API，因此不会真实模糊底部导航背后的页面内容，而是以高透明度渐变与镜面高光模拟“液态玻璃”质感；在低端机上若软件图层阴影影响流畅度，可反馈以便改用无阴影绘制。两个按钮没有文字标签，仅通过图标、选中透镜与无障碍朗读区分。
- **回放触摸轨迹浮层**：仅当设置「回放时显示触摸轨迹」开启时创建，窗口 `FLAG_NOT_TOUCHABLE` 不接收也不拦截任何触摸与自动化手势，层级位于胶囊与编号锚点之下；动画按缩放后手势时长推进（倍速越快轨迹越快），手势完成/取消后约 260 ms 淡出，暂停/停止/结束/断开立即移除；绘制区域为可用屏幕区域（不含状态栏/导航栏），因此系统栏区域的手势不会显示轨迹。
- **内嵌执行沿用首页回放设置**：位置编辑里的 ▶ 与普通回放共用循环方式/次数、回放速度、额外间隔（首页「回放设置」）。设为无限循环时会持续执行，直到点胶囊暂停/停止、退出编辑或无障碍断开；设为指定次数时全部轮次完成后自动结束并回到锚点编辑态。若希望只执行一遍，把首页循环次数设为 1 即可。首页「回放启动缓冲」只作用于普通回放，内嵌执行首步/继续使用固定 120 ms 短缓冲。
- **执行中锚点只读**：为保证自动化点击命中底层控件，`RUNNING` 时锚点窗口设为 `FLAG_NOT_TOUCHABLE`（视觉上持续可见但不可拖动/点选）；需要改锚点请先点胶囊 **暂停**（或停止/完成），锚点立即恢复可拖动。
- **重叠手势的短暂不可点窗口**：回放中与位置编辑执行中胶囊默认可点击（暂停/停止可用）。当某一步自动化手势与胶囊相交时，胶囊在分发前 40 ms 起至该手势结束期间临时穿透，此窗口内点胶囊位置会穿透到下层（可能取消手势）。不相交步骤不受影响；可改用通知栏按钮或音量键快捷键。
- **外部触摸中断**：普通回放被用户触摸打断手势时，除 700 ms 宽限内按暂停/停止外按异常中止处理；位置编辑内嵌执行被外部触摸打断手势时宽限 700 ms 后自动暂停（不退出编辑、不丢锚点），继续时重试当前步骤。
- **内嵌执行固定 120 ms 短缓冲**：点击 ▶ 或继续后至少等待 120 ms 再分发/重试手势，确保手指离开胶囊且穿透标志生效；不读取「回放启动缓冲」设置（步骤间/轮次间间隔仍按倍速与额外间隔计算）。
- **录制代理盲窗**：每次手势结束后捕获层会短暂置为不可触摸并代理注入（40 ms 延迟 + 普通点击 40 ms / 长按 550–700 ms / 滑动 40–180 ms）。盲窗内的新触摸直达下层应用但不会录制；建议手势间隔约 0.1–0.3 秒。
- **当前界面录制的代理行为**：确认开始后立即录制捕获层覆盖区域内的所有手势（含本应用自身界面）；录制期间若点击本应用内会改变页面的控件，代理手势同样会触发它；胶囊本身在捕获层之上，不会被录为步骤；状态栏、导航栏与刘海区域不在捕获层范围内。
- **胶囊与锚点定位**：准备录制时强制回到屏幕顶部居中；其余状态可拖动 `≡` 手柄，拖动位置是否记住由设置决定。锚点按整屏比例定位，横竖屏/分辨率变化会按比例重排。
- **音量键快捷键**：默认关闭；仅在运行态拦截已绑定按键；部分系统需重新开关无障碍服务后按键过滤才生效。位置编辑仅在内嵌执行/暂停时响应暂停继续键，停止键执行中=停止执行、仅编辑=取消编辑。
- **自动备份**：依赖 SAF 授权目录与提供方；权限撤销/云盘离线时自动备份会静默失败（主数据不受影响），可重新选择目录并点「立即备份」；当前版本不提供从备份恢复的界面。
- **主题切换**：切换浅色/深色/跟随系统时 Activity 按 Android 标准流程重建；极少数定制系统若未即时刷新，重新进入应用即可。
- **长按代理**：按压 ≥450 ms 的长按以 550–700 ms 代理注入；超过 700 ms 的持续按压在代理时被截短，但脚本保存的原始时长完整保留，回放按原时长执行。
- **单指限制**：不支持双指缩放/多指手势；第二根手指出现时放弃当前手势。
- **位置标记重叠**：可点选最上层标记，或用胶囊 `‹ ›` 切换选中步骤（选中后把该动作标记临时置顶）再拖动；标记浮窗会遮挡小范围触摸（执行中因穿透不会遮挡自动化点击）。
- **系统栏与特殊界面**：部分系统界面、游戏反作弊、安全键盘、`FLAG_SECURE` 页面或禁止无障碍注入的应用可能无法操作；不保证绕过任何应用的安全检测。
- **坐标映射**：脚本按整屏归一化保存；横竖屏/分辨率变化按比例回放，界面布局变化时位置可能偏移；分屏/小窗模式下可能不准确。
- **输入法**：只记录触摸，不记录输入文本；键盘区域能否录制取决于输入法窗口层级与机型。
- **进程被强杀**：尚未在保存弹窗点「保存」的录制结果只保存在内存中，若此时强杀进程或清除后台会丢失本次未保存录制；已保存脚本不受影响。位置编辑中的未保存锚点修改同样仅保存在内存与当前会话中。
- **Debug 签名**：交付 APK 使用 Android Debug 证书，适合侧载测试；正式分发请使用自己的发布证书构建 Release 包。

---

## 合规提示

本项目用于学习、个人效率与合法的自动化测试场景。请遵守目标应用的服务条款、相关平台规则及当地法律法规，不要用于抢购外挂、刷量、绕过风控、干扰他人或任何未经授权的自动化操作。
