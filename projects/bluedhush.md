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

- 076 class-dump-7.50.3（2026-12-08）：**成功**。整份类表已归档 TanTa `tables/objc_meta-7.50.3.txt`
  （14,839 类 / 281,128 方法，SHA `85a518768df1…`）。`setAllSessions:` = `v24@0:8@16`（void）。
  记录见 [sessions/2026-12-08-task-076-class-dump.md](../sessions/2026-12-08-task-076-class-dump.md)。
- 074 REV18（代码完成、真机待测）：白块目标值 1.0→67 + header 粘住 probe + 参数形状比对。
- 待补（REV19）：宏改 1 恢复取样、`p_topHeight`（`d`）直调定 277 来源、
  `synchronizeTopHeaderWithHeight:`（`v@:d`）装定位钩子、三个高度方法查父类/分类、真机白块/蓝卡/开关/面板。

## 关键数字

- 7.50.3 类表：14,839 类 / 281,128 方法 / 295,967 行 / 15,486,647 B / SHA `85a518768df1718326f9bf9545ade6c7f8ed970dbfd6902d0a5f6247d58fa1fd`；`BD*` 类 3,759。
- 已归档三处：TanTa `tables/objc_meta-7.50.3.txt`、本机 `/var/minis/shared/bluedhush/tables/`、`/var/minis/workspace/tables/`。
- IPA：`/root/blued7503.ipa` 247,569,909 B，SHA `0f77a03789eda578…`，版本 7.50.3，cryptid=0。
- 关键编码：`BDSessionViewController setAllSessions: v24@0:8@16`；`BDNearbyTopFixView p_topHeight d16@0:8`；
  `synchronizeTopHeaderWithHeight: v24@0:8d16`；`+/-vipCardHeight d16@0:8`；`updateVipCardHidden: v20@0:8B16`。
- 沙箱 dump 脚本：`/root/dump76b.py`；原表 `/root/dump76/table.txt`。

## 边界（红线）

- 原版 dylib、宿主 IPA、老师的材料、任何真实激活码值，绝不复制、绝不推任何公开仓库。
- 不做授权绕过；激活是 Arue 自己在他手机上做的事。
- 不碰 `projects/livecontainer-autopip/` 与其他 AI 的项目文件夹。
- 新 UI 代码只用公开 UIKit API；不猜宿主私有 API。
