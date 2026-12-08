# 方法库（验过的好方法，下次同类问题直接调）

规则（Arue 2026-12-06 18:11 立）：
1. 遇到技术问题，不许凭记忆瞎答，先上 GitHub 找现成方案，验过再用。
2. 找到的好方法，存进本库，下次同类问题直接调，不用重找。
3. 同一个方法用满 5 次后，自动沉淀成技能（写 `skills/<slug>/SKILL.md`，本库标注已沉淀）。

计数方法：每次用一个方法解决实际问题，计数 +1，并记下用在哪（任务/日期）。计数到 5 即沉淀，不用等 Arue 催。

---

## M-001 独立 UIWindow 装不了 UIVisualEffectView blur

- 适用问题：悬浮面板/遮罩里 UIVisualEffectView 渲成实心白、透不出宿主内容；换 blur 材质（SystemMaterial → ultraThin）也不管用。
- 方法：
  1. 面板放进宿主 key window（同窗口）再用 blur——blur 只采宿主窗口内的内容，独立窗口里没有宿主内容可采，只能渲出材质底色（白）。
  2. 圆角只加在 UIVisualEffectView 自身的 layer 上（`layer.cornerRadius` + 自身 `masksToBounds`）；不要在祖先容器上加 cornerRadius + clipsToBounds（祖先 mask 会让 effect 失效；直接加在 effectView 自身的 mask 会被转发，是允许的）。
  3. 兜底：同窗口走不通时，去掉 UIVisualEffectView，改纯半透明 tint（白 30% 左右）——普通 alpha 合成跨窗口是通的，保证至少是透的。
  4. 另：effectView 或其 superview 的 alpha < 1 会让效果不正确，保持 alpha = 1。
- 来源：Apple UIVisualEffectView 文档；slavins-co/keep-in-touch `tasks/lessons.md`（独立 UIWindow 盖得住系统弹窗但装不了 blur，要真模糊就放同一窗口）。
- 验证：已验——父侧审计 BHOverlay.m（1063 行）确认遮罩层级无白底；061 两轮换材质均失败，机理与文档一致；**062 真机验证失败**：面板彻底打不开（点小球后小球消失、面板始终不出现，2026-12-06 19:49 录屏 9.5 秒）——同窗口 blur 的机理没错，但 062 的窗口搬家本身把打开路径弄坏了，待任务 063 排查（key window 解析 / z-order / 打开失败无恢复）。
- 用了 2 次（任务 062，2026-12-06）。
- 状态：真机验证失败，待任务 063 结论。
- 后续（2026-12-06 21:31，任务 065 真机）：宿主窗口修好了，三次点按全是 `branch=host glass=UIGlassEffect`，机理证实；但大圆盘照样发白——发白的是圆盘本身的填充/描边，不是 blur 的问题。结论：M-001 机理有效，065 的玻璃已修好；面板不透明的问题已转由任务 066（去掉大圆盘）解决。

## M-002 iOS 26 液态玻璃（UIGlassEffect）+ 低系统降级

- 适用问题：给插件面板/宿主界面加液态玻璃效果。
- 方法：iOS 26+ 用 UIGlassEffect（Regular/Clear 两档 + interactive 按压动效 + capsule 圆角），低系统用 DKGlassGuard 守卫（灰显开关、清掉已存键值、降级普通磨砂）；玻璃垫在内容下方（UIVisualEffectView，userInteractionEnabled=NO）；每个面单独开关 + Clear 变体；深浅色取 UIWindowScene trait。
- 来源：GitHub HierarchThurs/DYKiller（抖音插件，已读源码）。
- 验证：已读源码，未真机验证。
- 用了 1 次（液态玻璃风决策，2026-12-06）。
- 状态：待真机验证。

## M-003 无头浏览器逐帧验动画：--virtual-time-budget 下 rAF 只有个位数帧

- 适用问题：用 headless shell + `--virtual-time-budget` 截图验证带 rAF 驱动的动画（本例：面板 mockup 的球飞出/收回）。
- 方法：
  1. 定时器（setTimeout/click）在虚拟时间下会按时触发，但 rAF 极度饥饿——实测 3000ms 预算只跑了 8 帧（计数器 f:8 t:3158），动画根本走不完，别误判成代码 bug。
  2. 验动画终态：测试副本里把帧循环改由 `setInterval(function(){frame(performance.now())},16)` 驱动（定时器在虚拟时间下会足额触发）；**必须传时间戳**——frame(now) 取 now 做参数，直接 `setInterval(frame,16)` 会传 undefined，dt 变 NaN，动画直接冻住（2026-12-06 22:48 亲手踩中）。
  3. 截图仍用 `--virtual-time-budget`，终态（收回完成、入口球回来）能验到；中间帧看 200/450/900ms 几个预算点。
- 验证：已验——收回动画终态（入口球回来、提示文案恢复）用该法验过。
- 用了 1 次（面板 mockup 收回动画，2026-12-06）。
- 状态：可用。


## M-004 Altare 沙箱回传大文件会被静默截断/污染

- 适用问题：把沙箱上的成品（deb/dylib/日志，>100KB）取回手机会话。
- 方法：
  1. 不要用 `echo '<base64>' > file` 单条传（SSH 命令长度限制，超了会截断/混入别的输出）。
  2. 沙箱侧先 `tar -czf /root/x.tar.gz <files>`，本地 `ssh ... 'cat /root/x.tar.gz' > x.tar.gz`（先 `2>/dev/null` 丢掉警告行）。
  3. 两端 `sha256sum` 对齐再解开，本地解开后再 `sha256sum` 一次三个文件。
- 来源：本方法论（074 REV13，2026-12-08，第一次尝试 base64 传 152KB 直接坏掉）。
- 验证：已验——REV13 三件套 `af597c55952b` 对齐，解开后 deb/dylib/plist 三个 SHA 与沙箱一致。
- 用了 1 次（074 REV13，2026-12-08）。
- 状态：可用。

## M-005 编译脚本禁止写死绝对路径

- 适用问题：复用上一轮 build 脚本做「干净检出编译」验证。
- 方法：脚本里不要写 `cd /root/blob074r12`，改 `D=$(pwd)` 由调用方 `cd` 决定；
  每个工作副本（`/root/base13`、`/root/clean13`）单独进去 `sh /root/build.sh`。
  判据：两次编出的 dylib SHA 不同 = 真的在各自的树里编。
- 来源：本方法论（074 REV13，2026-12-08，第一版脚本导致 clean13 的输出与 base13 完全相同，露馅）。
- 验证：已验——改后 clean13 编出 `c5238747a02d`，base13 是 `1f559284dd3d`，确实不同。
- 用了 1 次（074 REV13，2026-12-08）。
- 状态：可用。


## M-006 replacement 里取 orig 不能用 class_getMethodImplementation

- 适用问题：自己写的 replacement 想调原实现（orig）。
- 方法：
  1. 安装前用 `method_getImplementation(m)` 抓一份原 IMP，存到全局（如 `gR14OrigEnable`）。
  2. replacement 里只调这份存下来的 IMP；判断「是不是我方」用 `if (o != (IMP)我的函数)`。
  3. **绝不要**在 replacement 里写 `class_getMethodImplementation(object_getClass(self), _cmd)`——
     装完之后它会查到我们自己刚装上去的 IMP，一调就自递归（074 REV14 中途踩中）。
- 来源：本方法论（074 REV14，2026-12-08）。
- 验证：已验——改成存槽后编译通过、@finally 成对、开关关走 orig 的日志路径正确。
- 用了 1 次（074 REV14，2026-12-08）。
- 状态：可用。


## M-007 给 @implementation 插方法要按带 ivar 花括号的完整串定位

- 适用问题：往已有 `@implementation` 里补一个方法。
- 方法：用 `@implementation <类名> {`（带 `{`）定位 ivar 块，或先确认 `@implementation <类名>\n` 后面**不是**
  另一个类（例如 `@implementation BHOverlay` 会先命中 `@implementation BHOverlayWindow`，一刀切下去把类声明切断）。
  插完必检查 `@end` 数量与 `@implementation` 配对。
- 来源：本方法论（074 REV15，2026-12-08，切断了 BHOverlayWindow 的声明，回退重建）。
- 验证：已验——按 `{` 定位后 structure 正常、编过。
- 用了 1 次（074 REV15）。
- 状态：可用。

## M-008 Objective-C 两个类之间转调静态实例：加类方法

- 适用问题：A 类（BHPanel）里想用 B 类（BHOverlay）实例的状态做判定。
- 方法：在 B 加 `+ (BOOL)xxx:(id)a { return gB ? [gB xxx:a] : NO; }`，并在 B 的 `.h` 声明
  `+ (BOOL)xxx:(id)a;`（不声明会报 "no known class method for selector"）。
- 来源：本方法论（074 REV15 防抖统一入口）。
- 验证：已验。
- 用了 1 次（074 REV15）。
- 状态：可用。


## M-009 别拿“宿主刚恢复的值”当基准做幂等判断

- 适用问题：sweep 之类的校验循环要判断“我算出来的目标值”和“当前值”是否已一致。
- 方法：基准必须取**目标值**（按规则算出来的，如藏行后求和），不能取“当前 frame / 当前 state”。
  否则宿主把状态恢复成旧值后，目标值恰好等于当前值，函数判定“已正确”静默返回，永远改不回来。
  判据：真正改之前先想“如果宿主刚刚把值重置了，我这条判断还成立吗”。
- 来源：本方法论（074 REV16，2026-12-08，白块根因：contentH 用嵌套表当前 frame.maxY，
  宿主恢复成 y=109/高168 后 contentH=277 恰好等于 header 现高 → 静默返回）。
- 验证：已改成目标值基准并编过；真机待验。
- 用了 1 次（074 REV16）。
- 状态：可用（真机待验）。

## M-010 在函数内部取 callStackSymbols 永远只能看到自己

- 适用问题：想在 replacement / 探针里判断“是谁调我进来的”。
- 方法：不能在被调用的那个函数里取栈（第 1 帧必是自己）。要么在**入口之前**（walk 层）取，
  要么改成记「上次写入值 / 本次读到值」的前后值对比 + 在真正发生改写的那一侧取栈。
  NSMapTable 做 per-instance 状态时用 `setObject:forKey:` / `objectForKey:`，**不支持下标赋值**。
- 来源：本方法论（REV15 遗留缺陷 M-1，REV16 修复）。
- 验证：已改并编过。
- 用了 1 次（074 REV16）。
- 状态：可用。

## M-011 ARC 下把 ObjC 指针塞进 %p 要 __bridge

- 适用问题：日志里想打 collection / view 的实例地址。
- 方法：`(__bridge void *)obj`，否则 clang 报 "cast of Objective-C pointer type to C pointer type requires a bridged cast"。
- 来源：本方法论（074 REV16）。
- 验证：已验。
- 用了 1 次（074 REV16）。
- 状态：可用。


## M-012 replacement 返回类型错配在 ARC 下会直接致崩

- 适用问题：给返回 void 的方法装 replacement，却声明成了 `id` / `NSArray *`。
- 方法：装之前 `method_getTypeEncoding(m)` 取首字符，**必须比对**（`v` 才是 void）。只记日志不比对 = 没核对。
  签名错了的危害：ARC 会对 void 调用后 x0 里残留的垃圾做 `objc_retainAutoreleasedReturnValue`，
  直接读坏 class bits → EXC_BAD_ACCESS。“纯透传所以签名无所谓”是错的。
- 来源：本方法论（074 REV16 启动 3 秒闪退，.ips 崩溃帧 `objc_retain` 在 `r16_setAllSessions` 内；REV17 修复）。
- 验证：已验——REV17 加了比对 + 下线取样器，干净检出 0 error。
- 用了 1 次（074 REV17）。
- 状态：可用（真机待验）。

## M-013 取样读输入参数，不读返回值

- 适用问题：给 `setAllSessions:` 这类「过滤后再转发」的方法写取样器。
- 方法：只读传入的数组参数（`sessions.count` / 遍历输入），**不调 orig 拿返回值再读**；
  多个返回值依赖就会多一个致崩点。原版 M-1 也是过滤输入数组、从不用返回值。
- 来源：本方法论（REV16 才凭空加「调 orig 拿原数组」，直接撞上 void 返回）。
- 验证：已按此写 `r17_setAllSessions`。
- 用了 1 次（074 REV17）。
- 状态：可用。

## M-014 幂等判断的基准要取目标值，不是当前值

- 适用问题：校验循环里判断「当前状态是否已等于我要的值」。
- 方法：基准用**按规则算出的目标值**；用「当前 frame / 当前 state」当基准时，宿主一旦恢复旧值，
  目标恰好等于当前，函数就静默返回、永远改不回来（REV16 白块根因：contentH 用嵌套表当前 frame.maxY，
  宿主恢复 y=109/高168 后 contentH=277 恰好等于 header 现高 → 静默 return）。
- 来源：本方法论（REV16 白块，REV17 修为目标值基准 + 约束级修法）。
- 验证：已改；真机待验。
- 用了 1 次（074 REV17）。
- 状态：可用（真机待验）。

## M-015 约束驱动的 frame 改写一定被推回来，要改 constant

- 适用问题：每次写 frame.y=0，下一轮布局又变回 109。
- 方法：先看 `translatesAutoresizingMaskIntoConstraints` 与 `constraints` 清单，
  找到那条把值钉住的约束（按「类 + firstAttribute/secondAttribute + isActive + constant 值」定位，**不要用数组下标**），
  改它的 `constant`（或 `isActive=NO`）。frame 写值只作兜底并记日志，不能当修法。
- 来源：本方法论（REV15/REV16 两轮 frame 修法均失败；REV16 真机 y109 probe 给出 `topFix.constraint top const=109 active=1`）。
- 验证：REV17 已改 constant→0；真机待验。
- 用了 1 次（074 REV17）。
- 状态：可用（真机待验）。

## M-016 backtrace 必须走 BHLog 才进真机文件日志

- 适用问题：想看调用栈，结果真机 `BHOverlay.log` 里一行都没有。
- 方法：项目里 `NSLog` 只到系统日志，`BHLog` 才同时写 `Documents/BHOverlay.log`。栈输出的每一行都要用 `BHLog`。
- 来源：本方法论（REV16 M-2）。
- 验证：REV17 已全改 `BHLog`。
- 用了 1 次（074 REV17）。
- 状态：可用。


## M-017 rowHeight 的 -1.0 是自动高度哨兵，不许参与求和

- 适用问题：逐行累加 UITableView 行高来算内容高。
- 方法：`tableView.rowHeight` 在自动高度（estimatedRowHeight/self-sizing）下返回 **-1.0**（= UITableViewAutomaticDimension），
  它是哨兵不是高度。求和时只计 `cell.frame.size.height > 1.0` 的真实帧高；塌陷帧（≤1.0）与未建好的行一律不计。
  求和算不出来时回落到 `contentSize.height`（宿主自己算的内容高，通常才是真的）。
- 来源：本方法论（074 REV17/REV18 白块：rowH=-1.0 + 4 个塌到 1pt 的 cell → sumH=-4.0，目标值被算成 1.0）。
- 验证：已改（选 (b)）；真机待验。
- 用了 1 次（074 REV18）。
- 状态：可用（真机待验）。

## M-018 兜底/幂等守卫的方向要用真机实测值反推

- 适用问题：`if (a < b) x = a;` 这类「谁更可信」的守卫。
- 方法：光看代码觉得对，实际方向写反了（REV17 的 `beforeCS.height < ch`），症状是「日志里看着在跑、值永远错」。
  修的时候必须拿真机实测值代进去走一遍（ch=-4.0、contentSize=67 → 67 < -4 为假 → contentSize 被漏掉）。
- 来源：本方法论（074 REV18 第 1 步）。
- 验证：已改；真机待验。
- 用了 1 次（074 REV18）。
- 状态：可用。

## M-019 自强化塌陷：写回值必须设下限

- 适用问题：每轮 sweep 把某个 frame 高度按「算出来的值」写回。
- 方法：一旦某轮算错把高度写成 1.0，下一轮读到的 frame/帧高也被带坏，逐轮放大变负（自强化塌陷）。
  写回时设下限：若算出的值明显小于宿主给出的 contentSize（>1），用 contentSize 兜底，绝不把 1.0 写进 frame。
- 来源：本方法论（074 REV18 第 3 步，`nearby frameH guard`）。
- 验证：已改；真机待验。
- 用了 1 次（074 REV18）。
- 状态：可用。


## M-020 引用「先核某张表」的铁律前，先确认那张表真的存在

- 适用问题：任务书反复写「写 replacement 前先核 objc_meta.txt」，但每次执行都找不到这个文件。
- 方法：这类「前置材料」引用要当**待验证事实**，不是既定事实。执行第一步就 `ls` + 全盘 `find`，
  并把「历轮是否存在过」从记忆库/历史目录一起查清楚；查不到就如实上报「表不存在 + 找过哪几处」，
  不许编路径、不许临时造一份（会造成下轮误判「已归档」）。
  替代方案：用运行时探测（`class_getInstanceMethod` / `definesSelf` / `method_getTypeEncoding`）得到同等信息。
- 来源：本方法论（075 任务：074 全系列引用的 objc_meta.txt 从未存在；`/root/blued.dylib` 也没有 `__objc_methtype` 段）。
- 验证：已查证（12 处查找位置全部 0 命中，含记忆库三处旧记录）。
- 用了 1 次（075）。
- 状态：可用。


## M-021 链接后的 Mach-O：__objc_methlist 的 entsize=24，name/types 是绝对指针

- 适用问题：自写 ObjC 元数据解析器，从 iOS 二进制的 __objc_methlist 抽方法名与类型编码。
- 方法：
  1. 不要照 iOS 老格式（entsize=12、name/types 为 4 字节相对偏移）解——链接后的最终二进制里 **entsize 常见 24**，
     第一项是 `name(8B 绝对指针) types(8B 绝对指针) imp(8B)` 再加 4B 填充。
  2. 先读 `(entsize,count)` 头，打印前 3 项的原始 hex，看前两个 8 字节是否落在 `__objc_methname`/`__objc_methtype` 段内——
     落在段内就是绝对指针，否则才是相对偏移。
  3. **类方法不在类的 baseMethods 里**：在类的 isa（偏移 0）指向的 meta-class 的 baseMethods。
     两类分开解，类方法输出时加 `+` 前缀。
  4. 判断 ISA/data 指针要注意低位标志：`data_ptr & 0x00007ffffffffff8` 才是 class_ro_t。
- 来源：本方法论（076 任务，7.50.3 宿主 161 MB arm64 二进制，14,839 类 / 281,128 方法）。
- 验证：已验——dump 出 `BDSessionViewController setAllSessions: v24@0:8@16`，与 .ips 崩溃帧吻合。
- 用了 1 次（076）。
- 状态：可用。

## M-022 Linux 沙箱没有 class-dump 时，自写 Python 解析器是正解

- 适用问题：要在 Linux 沙箱 dump iOS 类的 ObjC 元数据。
- 方法：`class-dump` / `class-dump-z` / `jtool2` / `ipsw` / `llvm-objdump` / `llvm-readobj` / `otool`
  通常都没有；`apt-get install class-dump` 找不到包；`llvm` 装了命令也不在 PATH；`macholib` 只解 Mach-O 头不解 ObjC。
  → 直接自写 Python（struct 解析 LC_SEGMENT_64 → __objc_classlist → class_ro_t → baseMethods），
  ~130 行、1.8 秒 dump 完 161 MB 二进制。
- 来源：本方法论（076）。
- 验证：已验（14,839 类 / 281,128 方法 / 1.8s）。
- 用了 1 次（076）。
- 状态：可用。


## M-023 UIKit 回调里同步跑遍历会重入建 cell 致 SIGABRT

- 适用问题：在 `-didAddSubview:` 之类的 UIKit 回调里同步跑「遍历视图树 + 读 UITableView 状态」的清理逻辑。
- 方法：
  1. 回调里**只标 dirty + 合并调度**（`dispatch_async` 到主线程下一轮），绝不同步跑遍历。
  2. 遍历里**禁调** `visibleCells` / `indexPathsForVisibleRows` / `cellForRowAtIndexPath:`——这些在表更新中途会触发
     `_updateVisibleCellsNow` → 重入 `_createPreparedCell` → UIKit 抛内部一致性异常 → `abort()`（EXC_BAD_ACCESS/SIGABRT）。
  3. 独立 `sweepRunning` 守卫 + cell 构建期深度计数守卫（不与 cellForRow 的守卫共用）；defer once 不许变无限重试。
  4. 只读视图层级遍历定位目标，认不出就安全跳过，不退回 visibleCells。
- 来源：本方法论（074 REV18 真机 16.2 秒 SIGABRT，REV19 P0-0 修复）。
- 验证：已改并编过；真机待验。
- 用了 1 次（REV19）。
- 状态：可用（真机待验）。

## M-024 ObjC type encoding 比较要按类型结构，不能全局删数字

- 适用问题：replacement 安装前校验方法签名，`method_getTypeEncoding` 返回带 ABI 偏移的串（`v24@0:8d16`）。
- 方法：写一个按 type encoding 语法逐字符解析的归一化器——只剥**顶层**类型之间的 frame size/offset 数字；
  嵌套类型（`[4d]`、`{...}`、`(...)`）整段保留；限定符（`r/n/N/o/O/R/V`）保留；`@` 与 `@?` 区分；未知编码 fail-closed。
  再用 `method_getNumberOfArguments` / `method_copyReturnType` / `method_copyArgumentType` 做 runtime 二次验证。
  **不许用 `[0-9]` 全删再比字符串**（会把 `[4d]` 和 `[8d]` 当成一样）。
- 来源：本方法论（074 REV18 钩子因写死 `v@:d` 四字符被 `v24@0:8d16` 判 mismatch 跳过；REV19 P0-2 修复）。
- 验证：已改并编过；真机待验。
- 用了 1 次（REV19）。
- 状态：可用（真机待验）。


## M-025 BHLog 这类无 NS_FORMAT_FUNCTION 的日志函数，格式串错位编译器拦不住

- 适用问题：自定义 `void BHLog(NSString *fmt, ...)` 用 `initWithFormat:arguments:`，格式串占位符数与实参数不一致时，
  编译 0 error，但 `%@` 吃到整数会 `EXC_BAD_ACCESS`（对 (id)8 发 description）。
- 方法：
  1. 声明处加 `NS_FORMAT_FUNCTION(1, 2)`（定义处也加双保险），让编译器做格式检查——错位会报 `-Werror,-Wformat-insufficient-args`。
  2. 每处 BHLog 调用逐项数占位符与实参；注意三元表达式里的逗号会被粗糙脚本误切，手工复核。
  3. 验证方法：故意写一个错位调用，确认编译器报错，再删掉。
- 来源：本方法论（074 REV19 的 :459 #5 约束日志 8 占位符 7 实参，首次进身边页即闪退；REV20 修复）。
- 验证：已验——加 NS_FORMAT_FUNCTION 后故意错位调用被编译器拦住。
- 用了 1 次（REV20）。
- 状态：可用。
