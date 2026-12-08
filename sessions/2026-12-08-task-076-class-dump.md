# 2026-12-08 · 任务 076 class-dump 7.50.3（成功，表已归档）

- 状态：**成功**。整份类表 dump 出来了，推到 TanTa；`setAllSessions:` 编码拿到实证。
- 任务书：TanTa `instructions.md`（`f627947`，076 任务书，73 行）。
- 结果：TanTa `results/task-076-class-dump.md`（提交 `f7504b4`）。
- 表：TanTa `tables/objc_meta-7.50.3.txt`（提交 `dddea8e`）。

## 关键数字

- 包：`/root/blued7503.ipa` **247,569,909 B**，SHA `0f77a03789eda578…`；版本 **7.50.3**（`com.danlan.xiaolan`）；
  宿主二进制 `Payload/Blued.app/Blued` **161,699,808 B**，cputype `0x100000C`（arm64）；**cryptid=0（未加密）**。
- 表：**14,839 类 / 281,128 方法**（实例 264,012 + 类 17,116）/ **295,967 行** / **15,486,647 B** /
  SHA **`85a518768df1718326f9bf9545ade6c7f8ed970dbfd6902d0a5f6247d58fa1fd`**；`BD*` 类 **3,759** 个。
- 11 个关键类 **11/11 全在**。

## 关键 Encoding（实证）

```
BDSessionViewController setAllSessions: v24@0:8@16        ← 返回 v(void)！REV16 闪退根因坐实
BDNearbyTopFixView p_topHeight d16@0:8                    ← 返回 d  ✅ REV18 probe(c) 可安全直调
BDNearbyMakeFriendsSubPageController synchronizeTopHeaderWithHeight: v24@0:8d16   ← v@:d 全对
BDMineHeaderView3 vipCardHeight d16@0:8 / +vipCardHeight d16@0:8
BDMineHeaderView3 updateVipCardHidden: v20@0:8B16
BDMineHeaderView3 updateVipCard v16@0:8
BDSessionViewController p_sessionCallLiveHeaderIfNeeded @16@0:8
```
- **`p_baseHeaderHeight` / `preferredHeight` / `p_contentHeight` 在 `BDSessionViewController` 自己的方法表里没有**——
  可能定义在父类或分类里；REV19 要用得先从运行时 `class_getInstanceMethod` 再核（历史上探头报过 `p_baseHeaderHeight` 存在）。

## 方法与坑（写入方法库）

- 工具链：沙箱**没有** class-dump / class-dump-z / jtool2 / ipsw / llvm-objdump / llvm-readobj / otool；
  `apt-get install class-dump` 无可定位包；`llvm` 装上了但命令不在 PATH；`macholib` 只解头不解 ObjC。
  → **自写 Python 解析器**（`/root/dump76b.py`，~130 行）才是正解。
- **关键结构发现**：这份链接后的二进制里，`__objc_methlist` 的 `entsize = 24`（不是 12），
  且 method 项里的 name/types 是**已被链接器修正的绝对指针**（8 字节），不是相对偏移——
  按 iOS 老格式的 `name(rel)/types(rel)/imp` 12 字节去解会**全部念错**。
- 类方法要去 **meta-class（类的 isa，偏移 0）** 的 `baseMethods` 解，不能只在类的 baseMethods 里找。
- `__objc_methtype` 段**存在**（`/root/blued.dylib` 那份 2.8MB 的没有，所以 075 那张表当年抽不出来，53 条零散编码反查不到方法）。

## 下一步（REV19）

1. `setAllSessions:` = `v24@0:8@16` → **恢复取样只需把 `BH_ENABLE_PA_SAMPLER` 改 1**（REV17 的 void 签名 + REV18 的参数形状 `@:@` 校验都对得上，不用再等设备日志）。
2. `p_topHeight` 是 `d` → REV18 probe (c) 可以直接调出真值，判 277 是不是它给的。
3. `synchronizeTopHeaderWithHeight:` 是 `v@:d` → 定位钩子可以装。
4. 三个「表里没有」的高度方法：查父类/分类后再定，别按老假设硬装。