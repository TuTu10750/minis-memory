# BluedHush — 项目记忆页

适用范围：仅 BluedHush 新搭建插件（Ai-TuTu `projects/bluedhush/`）。
旧 1:1 逆向已暂停封存，不在本页范围内；LiveContainer 是另一个项目，不碰、不报。

## 当前状态（2026-12-08 18:05）

- 任务 074 REV14 **代码侧完成、干净检出 0 error 编过、真机未测**。
  Ai-TuTu 代码 `d27c83a`；三件套 deb 73,156 B `424dd2caf795`、dylib 228,744 B `b565adbf68ba`、plist 76 B；tag `074R14-20261208`。
- REV14 修：M-4 两方法拆独立 replacement/独立 flag（真机 132 次误拦）、爱心 (b) 路径门控改 no_chat_heart、
  通用藏块按类分 key、reloadData 调度挪到 numberOfItems、身边 header 高度恒算 + contentOffset 修正、
  面板删三击仲裁（点按延迟 1.85s → 约 0.45s）、新增独立红色「取证」球（宏 BH_ENABLE_DUMP_BALL）。
- **REV12 / REV10 / REV9 一律禁装**；设备从 REV13 升级装 REV14；REV14 若闪退回滚 **REV13**（不回滚 072）。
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

- 074 REV14（代码完成、真机待测）。记录见
  [sessions/2026-12-08-task-074-rev14.md](../sessions/2026-12-08-task-074-rev14.md)。
- 待补：真机全项验收、聊天列表+聊天窗口 dump（名称旁心形）、M-1 取样、P-H/P-K/P-J 采样。

## 关键数字

- REV14 三件套：deb 73,156 B `424dd2caf795`、dylib 228,744 B `b565adbf68ba`、plist 76 B `8c97ffce1adc`。
- REV13（当前设备版本）：deb 69,362 B `ee802669`、dylib 228,176 B `c5238747`。
- `+vipCardHeight` 基线 **147.4**；我的页 8 个服务 cell 尺寸实测 440.0x258.0。
- `BHSettingsKeys.h` 21 行 / 18 个 key；replacement：r12_ 12 个 + r14_ 3 个；pj[] 11 项、pk[] 10 项。
- 沙箱 sg-sgp04，`make -j1 package DEBUG=0 MODULESFLAGS= ARCHS=arm64`；build 脚本必须 `D=$(pwd)`。

## 边界（红线）

- 原版 dylib、宿主 IPA、老师的材料、任何真实激活码值，绝不复制、绝不推任何公开仓库。
- 不做授权绕过；激活是 Arue 自己在他手机上做的事。
- 不碰 `projects/livecontainer-autopip/` 与其他 AI 的项目文件夹。
- 新 UI 代码只用公开 UIKit API；不猜宿主私有 API。
