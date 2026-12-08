# BluedHush — 项目记忆页

适用范围：仅 BluedHush 新搭建插件（Ai-TuTu `projects/bluedhush/`）。
旧 1:1 逆向已暂停封存，不在本页范围内；LiveContainer 是另一个项目，不碰、不报。

## 当前状态（2026-12-08 16:12）

- 任务 074 REV13 **代码侧完成、干净检出 0 error 编过、真机未测**。
  Ai-TuTu 代码 `cfe32df`、产物 `e330254`；三件套 deb 69,362 B `ee802669589a`、
  dylib 228,176 B `c5238747a02d`、plist 76 B `8c97ffce1adc`；tag `074R13-20261208`。
- REV13 修了 REV12 的三致命：F-1（新 key 没 `#define`，源码编不过）、F-2（sizeForItem 双 patch
  导致我的页 cell 塌成 1×1pt）、F-3（M-2 开关关直接返 0 且标志永不清零）。
- **REV12 / REV10 / REV9 一律禁装**；设备从 REV11 升级装 REV13；REV13 若闪退回滚 072。
- v1 只做 fkj 起步源码的 12 组 hook；开关默认全开；不要激活码锁；
  宿主 Blued 7.50.3；包名 com.aitu.bluedhush 1.0.0。

## 仓库链接

- 新搭建源码：`TuTu10750/Ai-TuTu`，`projects/bluedhush/`
- 任务往来（Minis 通道）：`TuTu10750/TanTa`，`bluedhush-exchange/`
  （`instructions.md` 发任务，`results/` 收结果，`builds/` 收三件套）
- 本记忆仓库：`TuTu10750/minis-memory`

## 关键决定（全文见 `decisions.md`）

- 2026-12-06 13:45：旧逆向暂停封存，改在 Ai-TuTu 新搭建。
- 2026-12-06 14:49：v1 只做 fkj 12 组 hook。
- 2026-12-06 16:01：开关默认全开，不要激活码锁；只交两个版本（测试版 bluedhush-beta、
  正式版 bluedhush），新版直接覆盖。
- 2026-12-06 14:58：所有 UI 先做可互动的（widget + 截图），慢慢调。
- 2026-12-06 13:54：GPT 只在做到那个阶段再讨论。
- 2026-12-06 21:34：面板走无大圈自由漂浮（反馈 6 新想法）。
- 2026-12-06 22:46：收回也要有动画，然后出任务 066。
- 2026-12-06 16:46：构建方法——父侧出方案推 GitHub，Minis 沙盒编译交付。

## 最新任务

- 074 REV13（代码完成、真机待测）：修 REV12 三致命 + 四中危 + mine probe 改登记通道。
  记录见 [sessions/2026-12-08-task-074-rev13.md](../sessions/2026-12-08-task-074-rev13.md)。
- 待补：真机全项验收、我的页 dump（连续 3 轮缺）、P-A `p_insertRecommendUserModelsIfNeeded` 取样、
  第三处爱心 PAG 资源名、身边 12 行身份确认。

## 关键数字

- REV13 三件套：deb 69,362 B `ee802669589a`、dylib 228,176 B `c5238747a02d`、plist 76 B `8c97ffce1adc`。
- REV11（当前设备版本）：deb 64,364 B `306b6c0a`、dylib 211,456 B `e3dc7c7a`；回滚底线 072 deb 46,096 B `b9ffd749`。
- `+vipCardHeight` 基线 **147.4**（P-B 实测），开关开应为 0。
- 12 开关 key 前缀 `BHSwitch_`，默认全开；REV13 后 `BHSettingsKeys.h` 21 行 / 18 个 key。
- 沙箱：sg-sgp04，`make -j1 package DEBUG=0 MODULESFLAGS= ARCHS=arm64`；build 脚本必须 `D=$(pwd)`。

## 边界（红线）

- 原版 dylib、宿主 IPA、老师的材料、任何真实激活码值，绝不复制、绝不推任何公开仓库。
- 不做授权绕过；激活是 Arue 自己在他手机上做的事。
- 不碰 `projects/livecontainer-autopip/` 与其他 AI 的项目文件夹。
- 新 UI 代码只用公开 UIKit API；不猜宿主私有 API。
