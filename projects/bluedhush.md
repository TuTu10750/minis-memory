# BluedHush — 项目记忆页

适用范围：仅 BluedHush 新搭建插件（Ai-TuTu `projects/bluedhush/`）。
旧 1:1 逆向已暂停封存，不在本页范围内；LiveContainer 是另一个项目，不碰、不报。

## 当前状态（2026-12-08 20:05）

- 任务 074 REV16 **代码侧完成、干净检出 0 error 编过、真机未测**。
  Ai-TuTu 代码 `4345955`；三件套 deb 78,524 B `79665ba52470`、dylib 261,752 B `f8386a20f808`、plist 76 B；tag `074R16-20261208`。
- REV16 修：白块三处根因（contentH 目标值基准 / caller 探针改前后值+背调 / 早返全程留痕）、
  我的页服务 cell 三路 key 统一到 no_mine_service、purgeResidual 接进 sweep walk、
  新 key no_official_acct + P-A setAllSessions 取样钩子（**过滤器未写，谓词待取样定**）、soulmate 日志节流。
- **REV14 / REV12 / REV10 / REV9 禁装**；设备从 REV15 升级装 REV16；闪退回滚 **REV15**。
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

- 074 REV16（代码完成、真机待测）。记录见
  [sessions/2026-12-08-task-074-rev16.md](../sessions/2026-12-08-task-074-rev16.md)。
- 待补：白块 dump 验收、P-A 取样行 → 定谓词 → 写过滤器、我的页三假设判定、(a)/(b) 约束选择。

## 关键数字

- REV16 三件套：deb 78,524 B `79665ba52470`、dylib 261,752 B `f8386a20f808`、plist 76 B `8c97ffce1adc`。
- REV15（当前设备版本）：deb 76,180 B `e72a583945da`、dylib 261,648 B `f00800382f5c`。
- 白块根因数字：嵌套表 y=109 + 高 168 = 277 = 主表 header 高；`nearby header fixed` 65 秒 0 条。
- `BHSettingsKeys.h` **22 行** / 19 个 key（新增 no_official_acct）。
- replacement 18 个、guard 25 个（+1 P-A）、reloadData 1 处（DelegatePatch:765）。
- 沙箱 sg-sgp04；build 脚本 `D=$(pwd)`；大文件回传走 tar.gz + ssh cat。

## 边界（红线）

- 原版 dylib、宿主 IPA、老师的材料、任何真实激活码值，绝不复制、绝不推任何公开仓库。
- 不做授权绕过；激活是 Arue 自己在他手机上做的事。
- 不碰 `projects/livecontainer-autopip/` 与其他 AI 的项目文件夹。
- 新 UI 代码只用公开 UIKit API；不猜宿主私有 API。
