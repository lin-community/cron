# cron

纯 Lin 零依赖 Sans-IO Cron 表达式解析器与带显式处理器白名单的轻量协程调度器。

Pure-Lin, zero-dependency Sans-IO cron expression parser and lightweight coroutine scheduler with an explicit handler whitelist.

[English](README.md) | [简体中文](#简体中文)

---

## 简体中文

### 特性

- **5 段与可选 6 段表达式**：`min hour dom mon dow` 与 `sec min hour dom mon dow`（按字段数自动识别；5 段表达式只匹配秒 `0`）。
- **完整经典 Cron 语法**：`*`、逗号列表 `1,3,5`、闭区间 `5-10`、正步长 `*/15` 与 `5-55/10`，以及列表/区间/步长组合。
- **月份与星期名称**：`JAN..DEC`、`SUN..SAT`（大小写不敏感；`SUN = 0 ... SAT = 6`，数字 `7` 也映射为周日）。
- **宏**：`@hourly`、`@daily`、`@midnight`、`@weekly`、`@monthly`、`@yearly`（另支持 `@annually` 别名）。
- **标准 `dom`/`dow` OR 语义**：当“月内日”和“星期”两个字段均受限时，日期满足**任一**即匹配；仅一个受限时只看该字段；两者均不受限时每天都匹配。
- **确定性 Sans-IO 计算**：`NextAfter(unixSec) -> I64 ! CronError`、`NextN(unixSec, count) -> List[I64] ! CronError`、零分配 `NextNInto(unixSec, count, dst) -> I64 ! CronError` 与 `MatchesAt(unixSec) -> Bool` 均为仅依赖 Unix 秒的纯函数，不读取系统时钟或 OS 时区库。
- **零分配解析与 O(1) 位图跳转**：`Parse` / `ParseSlice` / `ParseSliceWithOffset` 直接基于 UTF-8 字节切片扫描字段，零中间字符串分配；`NextAfter` / `NextN` / `NextNInto` 通过 `core.bits.TrailingZeros64` 按秒、分、时、日、月直接跳转。
- **固定偏移时区**：`ParseWith(expr, offsetSec)` / `ParseSliceWithOffset(bytes, offsetSec)`（例如北京时间 UTC+8 使用 `+28800`）按固定偏移解释本地日历字段并返回 UTC 时间戳。
- **搜索有界、永不死循环**：`NextAfter` 搜索上限固定为 `8 * 366 + 2` 天（覆盖闰年与跨 4/8 年世纪间隔如 `2096 -> 2104` 的 `Feb 29`）。`0 0 30 2 *` 等不可能日期确定性返回 `.Err(.Unreachable)`。
- **显式白名单调度器**：`Scheduler` 使用轻量后台协程，只调度调用方 `Map[String, JobFn]` 白名单中已存在的处理器名；无字符串反射、动态求值或代码加载。重复任务 ID 与未知处理器均返回结构化错误。
- **重叠控制与生命周期**：`OverlapPolicy.Skip` / `OverlapPolicy.Allow`、全局 `Pause`/`Resume`、按任务 `PauseTask`/`ResumeTask`、异步 `RunNow`，以及幂等且远低于 500ms 退出的 `Stop`。
- **结构化错误**：`CronError { kind; message }` 与 `CronErrorKind`（`Syntax`、`OutOfRange`、`Unreachable`、`DuplicateJob`、`UnknownJob`、`Closed`），`ToString()` 以 `"cron: "` 为前缀。
- **纯 Lin、零依赖、零 unsafe**：实现侧仅使用 `core.bits` / `core.math` / `std.time`；无 FFI、无 `@Extern`/`@Link`、无 `unsafe`、无全局可变状态、无文件系统/网络调用。

### 快速开始

```lin
import cron

fun Example() {
	// 解析 5 段表达式并计算确定性 UTC 时刻。
	match cron.Parse("*/5 9-17 * * MON-FRI") {
		.Ok(schedule) => {
			match schedule.NextAfter(1735689600) {
				.Ok(next) => Println("next=" + next.ToString())
				.Err(e) => Println(e.ToString())
			}
			match schedule.NextN(1735689600, 3) {
				.Ok(occ) => Println("first=" + occ[0].ToString() + " count=" + occ.Len().ToString())
				.Err(e) => Println(e.ToString())
			}
			Println("matches=" + schedule.MatchesAt(1735690200).ToString())
		}
		.Err(e) => Println(e.ToString())
	}

	// 固定偏移时区：北京时间 09:00（UTC+8）对应 01:00 UTC。
	match cron.ParseWith("0 9 * * *", 28800) {
		.Ok(schedule) => {
			match schedule.NextAfter(1735689600) {
				.Ok(next) => Println("北京时间 09:00 的 UTC 时间戳=" + next.ToString()) // 1735693200
				.Err(e) => Println(e.ToString())
			}
		}
		.Err(e) => Println(e.ToString())
	}
}
```

调度器快速开始（白名单注册表；处理器即普通 Lin 闭包）：

```lin
import cron

fun SchedulerExample() {
	var handlers: Map[String, cron.JobFn] = [:]
	handlers.Set("tick", () => {
		Println("tick")
	})
	handlers.Set("cleanup", () => {
		Println("cleanup")
	})
	let sched = cron.Scheduler.New(handlers, cron.SchedulerOptions{
		offsetSec: 0
		overlap: .Skip
		pollMs: 20
	})
	match sched.Schedule("job-tick", "* * * * *", "tick") {
		.Ok(_) => {}
		.Err(e) => Println(e.ToString())
	}
	match sched.Schedule("job-cleanup", "0 3 * * *", "cleanup") {
		.Ok(_) => {}
		.Err(e) => Println(e.ToString())
	}
	match sched.Start() {
		.Ok(_) => {}
		.Err(e) => Println(e.ToString())
	}
	// 之后可调用：sched.Pause(); sched.Resume(); sched.RunNow("job-tick"); sched.Stop()
}
```

### 公开 API

- `errors.lin`：`CronErrorKind`、`CronError`（`New`、各 kind 构造器、`ToString` 前缀 `"cron: "`）。
- `parser.lin`：`Parse(expr)`、`ParseWith(expr, offsetSec)`、`ParseWithOffset(expr, offsetSec)`、`ParseSlice(expr)`、`ParseSliceWithOffset(expr, offsetSec)`，表达式字节上限 `MAX_EXPR_BYTES = 512`。
- `cron.lin`：`CronSchedule`（`OffsetSec`、`HasSeconds`、`MatchesAt`、`NextAfter`、`NextN`、`NextNInto`）与 `Cron` 命名空间（`Cron.Parse`、`Cron.ParseSlice`、`Cron.ParseSliceWithOffset`、`Cron.ParseWith`、`Cron.ParseWithOffset`、`Cron.NextAfter`、`Cron.NextN`、`Cron.MatchesAt`）。
- `scheduler.lin`：`JobFn = () -> Unit`、`OverlapPolicy { Skip; Allow }`、`SchedulerOptions { offsetSec = 0; overlap = .Skip; pollMs = 20 }`、`TaskStats { runs; skips; inFlight; paused }`、`Scheduler`（`New`、`NewWithClock`、`Schedule`、`Start`、`RunNow`、`Pause`、`Resume`、`PauseTask`、`ResumeTask`、`Stop`、`Stats`、`IsStopped`、`IsStarted`）及 `NewScheduler` 便捷入口。
- `calendar.lin`：求值器使用的纯前推格里高利历日期辅助函数。

### Cron 语义

**字段与取值域**

| 字段 | 5 段位置 | 6 段位置 | 取值域 |
|---|---:|---:|---|
| 秒 | — | 0 | `0..59` |
| 分 | 0 | 1 | `0..59` |
| 时 | 1 | 2 | `0..23` |
| 月内日 | 2 | 3 | `1..31` |
| 月 | 3 | 4 | `1..12` 或 `JAN..DEC` |
| 星期 | 4 | 5 | `0..7` 或 `SUN..SAT`（`0` 与 `7` 均为周日） |

**`dom`/`dow` OR 语义（明确约定）**：字段未覆盖其完整取值域时称为“受限”（例如 `*` 不受限；`13`、`*/2`、`MON-FRI` 受限）。当 `dom` 与 `dow` **均受限**时，日期满足 `dom` **或**满足 `dow` 即匹配（标准 Cron 语义）；仅一个受限时由该字段单独决定；两者均不受限时每个日期都匹配。例如 `0 0 13 * 5` 会在每个周五的 00:00 **以及**每个 13 日的 00:00 触发。

**宏**：`@hourly` = `0 * * * *`；`@daily` / `@midnight` = `0 0 * * *`；`@weekly` = `0 0 * * 0`；`@monthly` = `0 0 1 * *`；`@yearly` / `@annually` = `0 0 1 1 *`。宏必须作为表达式中唯一的非空白 token。

**时区与日历**：`offsetSec` 是固定 UTC 偏移秒数（不支持 DST 规则或 tzdata）。`NextAfter` 严格大于 `unixSec`，按天最多扫描 `2930` 天（`8 * 366 + 2`），搜索期内无匹配日期返回 `.Unreachable`。`MatchesAt` 在同一偏移下精确检查秒与日历日期。日历计算实现完整前推格里高利历，并对负天数使用 floor 除法/取模。

**调度器语义**：

- `AddJob(taskId, expr, handler, policy)` / `Schedule(taskId, expr, handler)` 校验语法、检查 `taskId` 未重复（`.DuplicateJob`）、检查 `handler` 存在于显式白名单 Map（`.UnknownJob`）、计算首个 `NextAfter(now)` 并保存任务。`Stop` 后注册返回 `.Closed`。墙钟前跳/休眠会把错过 tick 合并为单次执行并推进到 `NextAfter(now)`（避免风暴补跑）；墙钟回拨通过 `lastFiredSec` 防止重复触发。
- `Start()` 启动一个后台协程，每 `pollMs`（最小 1ms）读取 `clock()`（默认系统墙钟，测试可用 `NewWithClock` 注入），分派到期任务，并用 `NextAfter(now)` 推进各任务 `nextDue`（暂停/挂起期间错过的触发会合并为一次，不会突发补跑）。
- `OverlapPolicy.Skip`（默认）在上一次运行仍 `inFlight` 时记一次跳过且不启动新处理器；`OverlapPolicy.Allow` 允许并发分派。处理器 panic 会被 `recover` 捕获，`inFlight` 计数始终会递减。
- `RunNow(taskId)` 在相同重叠策略下异步分派。`Pause`/`Resume` 为全局；`PauseTask`/`ResumeTask` 为单任务；`Resume` 从当前时钟重新计算下次运行。`Stop()` 幂等，关闭停止通道立即唤醒轮询循环并等待循环退出（实测远低于 500ms）。

### 验证覆盖

- 第 1 层：全部语法形式、步长/区间/列表、月份/星期名、宏、跨年/跨月/闰年转换（`2024-02-29 -> 2028-02-29 -> 2032-02-29`）、UTC+8/UTC-5 固定偏移、`dom`/`dow` OR 语义。
- 第 2 层：不可能日期（`.Unreachable`）、各字段越界值、`*/0`、畸形区间/列表/名称、超长表达式（`.Syntax`）、未知宏、重复任务 ID（`.DuplicateJob`）、未知处理器/任务（`.UnknownJob`）、非法 `NextN` 计数（`.OutOfRange`）。
- 第 3 层：`NextN` 10,000 次严格递增且全部匹配；10 组样本 1,000 次解析/下一时刻/匹配循环；闰日序列；FakeClock 4 任务调度含慢任务 `Skip` 重叠保护、`Allow` 并发、Pause/Resume/PauseTask/ResumeTask/RunNow/Stop，以及 4 协程并发 `RunNow`/`Stats`/`Stop` 通过 `--race`。
- 第 4 层：下述 4 个 `@Bench` 基准。

### 性能基线

在官方 `Lin 0.22.0-rc.1`（`--opt speed`，`aarch64-macos`）下实测：

```bash
lin bench --opt speed --samples 5 --time 200ms
```

| 基准 | `0.1.3` 中位数 | `0.1.4` 中位数 | 加速比 | `0.1.4` B/op | `0.1.4` allocs/op |
|---|---:|---:|---:|---:|---:|
| `BenchParse5Field` | 1.4 µs (323 B / 8a) | 411.6 ns | **3.40×** | 0 B | 0 |
| `BenchParseSlice5Field` | — | 408.2 ns | — | 0 B | 0 |
| `BenchNextAfterComplex` | 8.1 µs (0 B / 0a) | 179.9 ns | **45.0×** | 0 B | 0 |
| `BenchNext100Occurrences` | 11.8 µs (957 B / 2a) | 1.9 µs | **6.21×** | 948 B | 2 |
| `BenchNext100Into` | — | 1.8 µs | **6.56× vs `NextN`** | 0 B | 0 |
| `BenchMatchesAt` | 25.8 ns (0 B / 0a) | 18.1 ns | **1.43×** | 0 B | 0 |

基线说明（如实测量，100% 安全纯 Lin、零 `unsafe`，无 benchmark 专用捷径）：

- `BenchParse5Field` / `BenchParseSlice5Field` 在 8 个 5 段表达式间轮转；栈上区间切片扫描消除了解析期的中间字符串分配（`8 -> 0 allocs/op`）。
- `BenchNextAfterComplex` 在 4 个调度（含 `0 0 29 2 *`）间轮转；通过 `TrailingZeros64` 对时分秒、月内日、星期与月份执行 O(1) 位图跳转，替代逐日扫描并保持完全一致的 8 年搜索上限与闰年语义。
- `BenchNext100Occurrences` / `BenchNext100Into` 轮转 4 个起始时刻计算 100 次触发并复用日历状态；`NextNInto` 写入调用方复用的 `List[I64]`，达到 `0 B / 0 allocs` 且出错时原子回滚。
- `BenchMatchesAt` 轮转 8 个时间戳，在全月且无月内日限制的常见调度上跳过公历日期换算。
- 所有基准均通过 `b.Keep(...)` 消费返回值；具体数值受宿主负载影响。

### 已知限制

- 仅支持固定 `offsetSec`：不包含 IANA tzdata、DST 切换或本地时间歧义消解。
- 仅支持经典 Cron 语法：不支持 Quartz 专属 `L`、`W`、`#`、年份字段或 `?`；表达式上限 512 字节，`NextN` 计数上限 1,000,000。
- `NextAfter` 搜索上限为 8 年（`2930` 天）；在此范围内永不匹配的调度返回 `.Unreachable`。
- 调度器为进程内 best-effort 实现：不支持分布式锁、持久化、集群选主或跨进程重启保证。
- `Stop()` 会快速停止分派并等待轮询协程退出，但不会强制取消已在协程任务中运行的处理器；在途任务自行完成（轮询循环不再等待它们）。
- 处理器仅来自显式 `Map[String, JobFn]`，按设计不支持反射、动态源码加载或远程处理器注册。
- 暂停/挂起期间错过的触发在恢复时合并为一次（从当前时钟重新计算下次运行，而非回放每个错过时刻）。
- 由于 Lin 的 `Map` 由调度器在构造时持有，调用方应在创建 `Scheduler` 前构建完整处理器 Map，不要依赖构造后修改原 Map。
