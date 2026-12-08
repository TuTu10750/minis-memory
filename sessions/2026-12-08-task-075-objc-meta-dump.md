# 2026-12-08 · 任务 075 objc-meta-dump（表不存在，如实上报）

- 状态：**未完成预期交付——表不存在**。已如实上报，未伪造、未重新 dump。
- 任务书：TanTa `instructions.md`（`029dfa2`，075 任务书，59 行）。
- 结果：TanTa `results/task-075-objc-meta-dump.md`（TanTa 提交 `f0ec379`）。

## 结论

- `/root/blued/objc_meta.txt` **不存在**；连上级目录 `/root/blued/` 本身都不在。
- 全盘 `find / -iname 'objc_meta*' -o -iname '*objc*meta*'` = **0 命中**（排除 /proc）。
- `/root` 下只有 `/root/blued.dylib`（2,826,832 B，SHA `7ac5c1fff765ab12b34c1c0a2c0005c60a28b709d52302a383377fb07df1a711`），
  与本地 `/var/minis/shared/bluedhush/BluedHush_unlocked.dylib` **同一个文件**。
- TanTa `bluedhush-exchange/tables/` 目录**从未存在**（历史上没推过任何表）。
- 记忆库 074 主任务（2026-12-07 17:50）/ REV6 / 069 三处均记为「objc_meta 不存在」→ **这张表历史上从未生成过**。

## 12 处查找位置（逐处 0 命中）

taskbook 路径、目录本身、目录内按名、全盘深度 4、全盘不限深度、`/root/blued*`、`/root` 历史工作目录
（blob070–blob074r12 / base13–base18 / bh070–bh18.tgz / Ai-TuTu）、`/root/workspace`、本机会话挂载
（`/var/minis/shared/bluedhush/`、`find /var/minis`）、minis-memory 全仓 `rg`、memory_get 检索、TanTa 全仓 `rg`。

## 为什么没重新生成

任务书 §2 明令「表要是不在，写明不在，**不许擅自对 7.50.3 二进制跑 class-dump**」。遵守。

补了一条辅助观察（不冒充表）：`/root/blued.dylib` **没有 `__objc_methtype` 段**，全文件仅 59 条零散类型编码串，
无法反查具体方法——**就算破例 dump 这份 Mach-O 也给不出方法级编码表**。这也解释了历史上为什么要专门造 objc_meta.txt。

## setAllSessions: 编码

**仍无实证。** 维持 C 级推理（`.ips` 崩溃帧 `objc_retain` + 原版 `hooo:6830+` 不用返回值）→ 按 void 处置。
`BH_ENABLE_PA_SAMPLER` **保持 0**，取样器继续下线。

## 三条出路（待父侧定，我不擅自选）

1. 降级铁律：「写 replacement 前先核 objc_meta.txt」→ 改为「运行时探测优先」（`class_getInstanceMethod` / `definesSelf` / `method_getTypeEncoding`）。
2. 另派真 dump 任务：用带符号的二进制或换工具/环境（本沙箱这份 dylib 没有 methtype 段）。
3. 最便宜：等 Arue 导一份**从启动开始不截断**的 `BHOverlay.log`，`P-A install: typeEncoding=… ret=…` 一行直接给出返回码。

## 边界遵守

未改代码、未编译、未碰 Ai-TuTu、未碰 LiveContainer、未动 instructions.md（仍为 REV18 任务书，REV19 由父侧推）。