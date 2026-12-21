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
- 全部 skill 同步仓（2026-12-12）：私有仓库 `TuTu10750/minis-skills`，319 个 skill 文本全量（含 huashu-art-motion、mv-director、architecture-audit、acting-performance、character-asset-card、realistic-scene-asset、defect-audit-loop、canvas_node_dispatch、affectui、irodori-cpu、better-ui、better-motion、better-writing、reading-micro-interactions、motion-canvas、gifenc、x-thread-reader、camera_rehearsal_blocking、tool_fit_audit、ui-detector、premortem-iterate、grill-retro、hyperframes）。
  用法：先读该仓 `INDEX.md` 总目录找技能，再读对应 `<skill名>/SKILL.md` 全文；不要全仓加载。
  二进制素材（字体/图片/音频）未同步。Muse 侧新装或更新 skill 后同步推送到该仓。

## 技能自动调用硬规矩（2026-12-16，Arue 批准）

接到任务动手前，先查技能仓，不许凭自己想直接干：

1. 先读私有仓库 `TuTu10750/minis-skills` 的 `INDEX.md` 总目录，按任务关键词匹配技能
   （技能名和描述首句都在 INDEX 里，一行一个）。
2. 有匹配的，先读该技能 `<skill名>/SKILL.md` 全文，再按技能流程干活；
   技能里写的规矩和数值优先于自己的习惯。
3. INDEX 查不到匹配、或私有仓读不到（token 没勾选该仓等）时，在回报里明说
   「技能仓未查/读不到」并写清原因，不许装查过、不许跳过不提。
4. 新装/更新技能由 Muse 侧同步推送，Minis 只读技能仓，不改技能仓内容。

## 项目

- BluedHush（Ai-TuTu `projects/bluedhush/`）：当前任务 **074 REV13** 代码侧完成、真机未测。
  详见 [projects/bluedhush.md](projects/bluedhush.md)。

## 进行中的任务

- 任务 074 REV20（2026-12-09 00:37–00:55）：修 REV19 的 F-1 致命（:459 格式串 8 占位符 7 实参 → 补 owner 实参 + BHLog 加 NS_FORMAT_FUNCTION）
  + M-1（三条直调 sweepNow 路径接 cell 构建期守卫）+ L-1~L-5 清低危（计数 20/29、删死代码、嵌套表唯一性、清注释）。
  Ai-TuTu `c3851e2`，三件套 deb 80,698 B `0ddbb798eb60`、dylib 278,664 B `f3844a602a08`；TanTa 推送 `7550572`。
  记录见 [sessions/2026-12-09-task-074-rev20.md](sessions/2026-12-09-task-074-rev20.md)。
  下一步：真机第一关（启动+进身边页一次 F-1 回归+刷新5次+聊天列表3次不崩）、白块落哪态、P0-2/P0-3、p_baseHeaderHeight 归属。
