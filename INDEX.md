# 总索引（只写当前有效的，每条带日期）

> 新会话开工前必读本页 + 对应 `projects/<项目>.md` + `lessons.md`。
> 细节按需读单个文件，不许全量读。已作废的条目不在这里，只在 `decisions.md` 里标状态。

## 当前有效的决定

- 2026-12-06：旧逆向暂停封存，在 Ai-TuTu 从老师起步源码新搭建插件。
  详见 [decisions.md](decisions.md)。
- 2026-12-06：v1 只做 fkj 起步源码的 12 组 hook；不要激活码锁；开关默认全开；
  宿主 Blued 7.50.3；包名 com.aitu.bluedhush 1.0.0；只交两个版本（测试版 bluedhush-beta、
  正式版 bluedhush），新版直接覆盖。详见 [decisions.md](decisions.md)。
- 2026-12-06：所有 UI/面板先做可互动的（widget + 截图），慢慢调。
  详见 [decisions.md](decisions.md)。
- 2026-12-06：GPT 只在做到那个阶段、遇到那个阶段的问题时再讨论，不提前抛问题。
  详见 [decisions.md](decisions.md)。
- 2026-12-06：面板走无大圈自由漂浮（入口球弹出 4 个分类球，全屏漂，无圆盘无区域限制）。
  详见 [decisions.md](decisions.md)。
- 2026-12-06：主动性学习——技术问题先上 GitHub 找现成方案验过再用；
  好方法进方法库；同一方法用满 5 次自动沉淀成技能。详见 [decisions.md](decisions.md)。
- 2026-12-06：构建方法——父侧出方案推 GitHub，Minis 沙盒编译交付。
  详见 [decisions.md](decisions.md)。

## 方法库（已验过，可直接调）

- M-001：独立 UIWindow 装不了 UIVisualEffectView blur —— 面板放进宿主窗口再用 blur。
  详见 [lessons.md](lessons.md)。
- M-002：iOS 26 液态玻璃 UIGlassEffect + 低系统降级。
  详见 [lessons.md](lessons.md)。
- M-003：无头浏览器逐帧验动画——`--virtual-time-budget` 下 rAF 只有个位数帧，
  终态改用 `setInterval` 驱动帧循环（必须传时间戳）。
  详见 [lessons.md](lessons.md)。

- M-004：沙箱回传大文件（>100KB base64）会被静默截断/污染 —— 改沙箱侧 `tar -czf` 后
  `ssh 'cat file'` 重定向下载，两端 sha256 对齐。详见 [lessons.md](lessons.md)。
- M-005：编译脚本禁止写死绝对路径（`cd /root/blobXXX`），一律 `D=$(pwd)`，
  否则「干净检出编译」会悄悄编别的目录，靠 dylib 哈希对比才发现。详见 [lessons.md](lessons.md)。

## 技能

- session-memory：本仓库的使用方法（开工读什么、做完写什么、怎么写回去）。
  详见 [skills/session-memory/SKILL.md](skills/session-memory/SKILL.md)。

## 项目

- BluedHush（Ai-TuTu `projects/bluedhush/`）：当前任务 **074 REV13** 代码侧完成、真机未测。
  详见 [projects/bluedhush.md](projects/bluedhush.md)。

## 进行中的任务

- 任务 076 class-dump-7.50.3（2026-12-08 23:18–23:35）：**成功**。用 Arue 传的 7.50.3 IPA（未加密 cryptid=0）
  自写 ObjC 元数据解析器 dump 出整份类表：**14,839 类 / 281,128 方法 / 295,967 行**，
  已推 TanTa `bluedhush-exchange/tables/objc_meta-7.50.3.txt`（SHA `85a518768df1…`）。
  **`setAllSessions:` = `v24@0:8@16`（void）**，REV16 闪退根因坐实；`p_topHeight` = `d`；`synchronizeTopHeaderWithHeight:` = `v@:d`。
  记录见 [sessions/2026-12-08-task-076-class-dump.md](sessions/2026-12-08-task-076-class-dump.md)。
  下一步：REV19 —— 宏改 1 恢复取样、p_topHeight 直调定 277 来源、三个高度方法查父类/分类。
