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

- 任务 074 REV19（2026-12-09 00:06–00:25）：断重入路（P0-0：didAddSubview 只标 dirty + 合并调度 + 独立 sweepRunning
  + cell 构建期守卫 + 删 visibleCells）+ 白块三态目标（P0-1：176/322.5/277/423.5，改 #5 约束，删 persist 重写）
  + 编码归一化（P0-2：规则 A–E + runtime 二次验证）+ 恢复取样（编码已由 076 表证实）。
  Ai-TuTu `326a2ea`，三件套 deb 80,942 B `7f51194744b1`、dylib 278,680 B `1ed916f9ef7d`。
  记录见 [sessions/2026-12-09-task-074-rev19.md](sessions/2026-12-09-task-074-rev19.md)。
  下一步：真机第一关（启动+刷新5次+聊天列表3次不崩）、白块落哪态、P0-2 归一化日志、找卡片行数据层来源。
