# BluedHush — 项目记忆页

适用范围：仅 BluedHush 新搭建插件（Ai-TuTu `projects/bluedhush/`）。
旧 1:1 逆向已暂停封存，不在本页范围内；LiveContainer 是另一个项目，不碰、不报。

## 当前状态（2026-12-08 22:50）

- 任务 074 REV18 **代码侧完成、干净检出 0 error 编过、真机未测**。
  Ai-TuTu 代码 `3c3c73d`；三件套 deb 79,742 B `1cfca44a7fc9`、dylib 278,152 B `b45172b17dc5`、plist 76 B；tag `074R18-20261208`。
- REV18 修：目标值 1.0→67（contentSize 兜底 + rowH 哨兵不求和 + 断自强化塌陷）、header 粘住 probe(a/b/c) + 刷新后重写、
  M-1 参数形状 `@:@` 比对、purge 0 次明文日志、恢复 sessionId==-1 禁令注释。
- **REV16 / REV14 / REV12 / REV10 / REV9 禁装**；设备从 REV17 升级装 REV18；闪退回滚 **REV15**。
- v1 只做 fkj 起步源码的 12 组 hook；开关默认全开；宿主 Blued 7.50.3；包名 com.aitu.bluedhush 1.0.0。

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

- 075 objc-meta-dump（2026-12-08）：**表不存在**，如实上报，未推表文件。记录见
  [sessions/2026-12-08-task-075-objc-meta-dump.md](../sessions/2026-12-08-task-075-objc-meta-dump.md)。
- 074 REV18（代码完成、真机待测）：白块目标值 1.0→67 + header 粘住 probe + 参数形状比对。
- 待补：真机白块（+5s 仍 67）、p_topHeight/syncTopHeader 定 (1)/(2)、蓝卡两份 dump、
  **`setAllSessions:` 编码（表路线已断，只剩完整日志或真 dump）**、三假说、开关、面板。

## 关键数字

- REV18 三件套：deb 79,742 B `1cfca44a7fc9`、dylib 278,152 B `b45172b17dc5`、plist 76 B。
- REV17（设备当前版本）：deb 78,034 B `c0e7c734684d`、dylib 261,696 B `f9a78313d776`。
- 白块关键数：目标 67（contentSize）、REV17 算成 1.0（sumH=-4.0, rowH=-1.0）；header 277 = 109+168。
- 计数：replacement 编译态 18 / 源码态 19；guard 25/26；`cellForRowAtIndexPath:` 4 处 0 调用；reloadData 1 处(:765)。
- `BH_ENABLE_PA_SAMPLER 0`（编码仍未确认）。

## 边界（红线）

- 原版 dylib、宿主 IPA、老师的材料、任何真实激活码值，绝不复制、绝不推任何公开仓库。
- 不做授权绕过；激活是 Arue 自己在他手机上做的事。
- 不碰 `projects/livecontainer-autopip/` 与其他 AI 的项目文件夹。
- 新 UI 代码只用公开 UIKit API；不猜宿主私有 API。
