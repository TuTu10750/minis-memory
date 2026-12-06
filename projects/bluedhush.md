# BluedHush — 项目记忆页

适用范围：仅 BluedHush 新搭建插件（Ai-TuTu `projects/bluedhush/`）。
旧 1:1 逆向已暂停封存，不在本页范围内；LiveContainer 是另一个项目，不碰、不报。

## 当前状态（2026-12-06 23:11）

- 任务 066 进行中：无大圈自由漂浮面板 + 弹出/收回全套动画。
  任务书已推 TanTa，Minis 执行中；三件套未回。
- 任务 065 已交付并真机验证（2026-12-06 21:24，三件套 deb 39,274 B、
  dylib 127,584 B、plist 76 B）；真机反馈 6 指出大圆盘仍发白且对不齐，
  由任务 066 解决。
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

- 066（进行中）：无大圈自由漂浮面板。记录见
  [sessions/2026-12-06-task-066-panel-free.md](../sessions/2026-12-06-task-066-panel-free.md)。
  任务书 commit：`df8f67c9d85a60685f956ce3288052e05d3d1ba7`。

## 关键数字

- 065 三件套：deb 39,274 B、dylib 127,584 B、plist 76 B。
- 12 开关 key 前缀 `BHSwitch_`，默认全开；Tweak.xm 31 处门控，SHA 前 12 `5393c47c8f78`。
- 066 build tag：`066-20261206`；日志：沙盒 `Documents/BHOverlay.log`。

## 边界（红线）

- 原版 dylib、宿主 IPA、老师的材料、任何真实激活码值，绝不复制、绝不推任何公开仓库。
- 不做授权绕过；激活是 Arue 自己在他手机上做的事。
- 不碰 `projects/livecontainer-autopip/` 与其他 AI 的项目文件夹。
- 新 UI 代码只用公开 UIKit API；不猜宿主私有 API。
