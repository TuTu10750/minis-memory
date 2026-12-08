# BluedHush — 项目记忆页

适用范围：仅 BluedHush 新搭建插件（Ai-TuTu `projects/bluedhush/`）。
旧 1:1 逆向已暂停封存，不在本页范围内；LiveContainer 是另一个项目，不碰、不报。

## 当前状态（2026-12-08 21:35）

- 任务 074 REV17 **代码侧完成、干净检出 0 error 编过、真机未测**。
  Ai-TuTu 代码 `6f86694`；三件套 deb 78,034 B `c0e7c734684d`、dylib 261,696 B `f9a78313d776`、plist 76 B；tag `074R17-20261208`。
- REV17 修：REV16 致命闪退（P-A 取样器 `NSArray *` 声明 vs 真实 void → 默认下线 + void 签名 + definesSelf/编码比对）、
  白块 (a) 约束级修法（top 约束 constant 109→0）、contentH<=1 拆早返、backtrace 改 BHLog。
- **REV16 / REV14 / REV12 / REV10 / REV9 禁装**；设备从 REV15 升级装 REV17；闪退回滚 **REV15**。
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

- 074 REV17（代码完成、真机待测）。记录见
  [sessions/2026-12-08-task-074-rev17.md](../sessions/2026-12-08-task-074-rev17.md)。
- 待补：真机第一关（启动 10 秒 + 聊天列表 3 次不崩）、`setAllSessions:` 编码实证、白块 dump 验收、
  contentH<=1 的 (i)/(ii)/(iii) 判定、我的页三假说、8 项开关恢复。

## 关键数字

- REV17 三件套：deb 78,034 B `c0e7c734684d`、dylib 261,696 B `f9a78313d776`、plist 76 B `8c97ffce1adc`。
- REV15（当前设备版本，回滚位）：deb 76,180 B `e72a583945da`、dylib 261,648 B `f00800382f5c`。
- **REV16 禁装**（启动 3 秒闪退）：deb 78,524 B `79665ba52470`。
- 计数：replacement 18（12 r12_ + 6 r14_）、guard 25（19+6）、`cellForRowAtIndexPath:` 4 处 0 调用、reloadData 1 处(:765)。
- `BH_ENABLE_PA_SAMPLER 0`（P-A 取样器默认下线，编码未确认）。
- 沙箱 sg-sgp04；build 脚本 `D=$(pwd)`；大文件回传走 tar.gz + scp。

## 边界（红线）

- 原版 dylib、宿主 IPA、老师的材料、任何真实激活码值，绝不复制、绝不推任何公开仓库。
- 不做授权绕过；激活是 Arue 自己在他手机上做的事。
- 不碰 `projects/livecontainer-autopip/` 与其他 AI 的项目文件夹。
- 新 UI 代码只用公开 UIKit API；不猜宿主私有 API。
