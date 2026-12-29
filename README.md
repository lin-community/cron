# cron

Pure-Lin, zero-dependency Sans-IO cron expression parser and lightweight coroutine scheduler with an explicit handler whitelist.

纯 Lin 零依赖 Sans-IO Cron 表达式解析器与带显式处理器白名单的轻量协程调度器。

[English](#english) | [简体中文](README.zh-CN.md)

---

## English

### Features

- **5-field and optional 6-field expressions**: `min hour dom mon dow` and `sec min hour dom mon dow` (detected by field count; 5-field schedules require second `0`).
- **Full classic cron syntax**: `*`, comma lists `1,3,5`, inclusive ranges `5-10`, positive steps `*/15` and `5-55/10`, combined lists/ranges/steps.
- **Named months and weekdays**: `JAN..DEC` and `SUN..SAT`, case-insensitive (`SUN = 0 ... SAT = 6`, numeric `7` also maps to Sunday).
- **Macros**: `@hourly`, `@daily`, `@midnight`, `@weekly`, `@monthly`, `@yearly` (and the `@annually` alias).
- **Standard `dom`/`dow` OR semantics**: when both day-of-month and day-of-week are restricted, a date matches if **either** matches; when only one is restricted only that field applies; when neither is restricted every day matches.
- **Deterministic Sans-IO evaluation**: `NextAfter(unixSec) -> I64 ! CronError`, `NextN(unixSec, count) -> List[I64] ! CronError`, zero-allocation `NextNInto(unixSec, count, dst) -> I64 ! CronError`, and `MatchesAt(unixSec) -> Bool` are pure functions of Unix seconds with no global clock or OS timezone access.
- **Zero-allocation parsing & O(1) bitmask stepping**: `Parse` / `ParseSlice` / `ParseSliceWithOffset` scan fields directly from UTF-8 bytes without intermediate token strings, and `NextAfter` / `NextN` / `NextNInto` jump across seconds, minutes, hours, days, and months via `core.bits.TrailingZeros64`.
- **Fixed-offset timezones**: `ParseWith(expr, offsetSec)` / `ParseSliceWithOffset(bytes, offsetSec)` (for example `+28800` for UTC+8 Beijing time) evaluate local calendar fields with a constant offset and returns UTC instants.
- **Bounded search, never infinite loops**: `NextAfter` caps its search horizon at `8 * 366 + 2` days (covering leap years and `Feb 29` across 4/8-year century gaps such as `2096 -> 2104`). Impossible dates such as `0 0 30 2 *` return `.Err(.Unreachable)` deterministically.
- **Explicit whitelist scheduler**: `Scheduler` runs a lightweight background coroutine and dispatches only handler names present in the caller's `Map[String, JobFn]`; there is no string reflection, dynamic evaluation, or code loading. Duplicate task IDs and unknown handlers are rejected with structured errors.
- **Overlap control and lifecycle**: `OverlapPolicy.Skip` / `OverlapPolicy.Allow`, global `Pause`/`Resume`, per-task `PauseTask`/`ResumeTask`, asynchronous `RunNow`, and idempotent `Stop` that exits the loop in well under 500 ms.
- **Structured errors**: `CronError { kind; message }` with `CronErrorKind` (`Syntax`, `OutOfRange`, `Unreachable`, `DuplicateJob`, `UnknownJob`, `Closed`) and `ToString()` prefixed with `"cron: "`.
- **Pure Lin, zero dependencies, zero unsafe**: only `core.bits` / `core.math` / `std.time` on the implementation side; no FFI, no `@Extern`/`@Link`, no `unsafe`, no global mutable state, no filesystem or network calls.

### Quick Start

```lin
import cron

fun Example() {
	// Parse a 5-field expression and compute deterministic UTC instants.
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

	// Fixed offset timezone: 09:00 Beijing time (UTC+8) is 01:00 UTC.
	match cron.ParseWith("0 9 * * *", 28800) {
		.Ok(schedule) => {
			match schedule.NextAfter(1735689600) {
				.Ok(next) => Println("09:00 Beijing at UTC=" + next.ToString()) // 1735693200
				.Err(e) => Println(e.ToString())
			}
		}
		.Err(e) => Println(e.ToString())
	}
}
```

Scheduler quick start (whitelist registry; handlers are ordinary Lin closures):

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
	// Later: sched.Pause(); sched.Resume(); sched.RunNow("job-tick"); sched.Stop()
}
```

### Public API

- `errors.lin`: `CronErrorKind`, `CronError` (`New`, kind constructors, `ToString` with `"cron: "` prefix).
- `parser.lin`: `Parse(expr)`, `ParseWith(expr, offsetSec)`, `ParseWithOffset(expr, offsetSec)`, `ParseSlice(expr)`, `ParseSliceWithOffset(expr, offsetSec)`. `MAX_EXPR_BYTES = 512`.
- `cron.lin`: `CronSchedule` (`OffsetSec`, `HasSeconds`, `MatchesAt`, `NextAfter`, `NextN`, `NextNInto`) and `Cron` namespace (`Cron.Parse`, `Cron.ParseSlice`, `Cron.ParseSliceWithOffset`, `Cron.ParseWith`, `Cron.ParseWithOffset`, `Cron.NextAfter`, `Cron.NextN`, `Cron.MatchesAt`).
- `scheduler.lin`: `JobFn = () -> Unit`, `OverlapPolicy { Skip; Allow }`, `SchedulerOptions { offsetSec = 0; overlap = .Skip; pollMs = 20 }`, `TaskStats { runs; skips; inFlight; paused }`, `Scheduler` (`New`, `NewWithClock`, `Schedule`, `Start`, `RunNow`, `Pause`, `Resume`, `PauseTask`, `ResumeTask`, `Stop`, `Stats`, `IsStopped`, `IsStarted`), and `NewScheduler` convenience.
- `calendar.lin`: pure proleptic Gregorian civil-date helpers used by the evaluator.

### Cron Semantics

**Fields and domains**

| Field | 5-field position | 6-field position | Domain |
|---|---:|---:|---|
| second | — | 0 | `0..59` |
| minute | 0 | 1 | `0..59` |
| hour | 1 | 2 | `0..23` |
| day-of-month | 2 | 3 | `1..31` |
| month | 3 | 4 | `1..12` or `JAN..DEC` |
| day-of-week | 4 | 5 | `0..7` or `SUN..SAT` (`0` and `7` are Sunday) |

**`dom`/`dow` OR semantics (explicit contract)**: a field is *restricted* when it does not cover its full domain (for example `*` is unrestricted; `13`, `*/2`, `MON-FRI` are restricted). If **both** `dom` and `dow` are restricted, a date matches when `dom` matches **OR** `dow` matches (standard cron behavior). If only one is restricted, that field alone decides. If neither is restricted, every calendar date matches. Example: `0 0 13 * 5` fires at midnight on every Friday **and** on every 13th.

**Macros**: `@hourly` = `0 * * * *`; `@daily` / `@midnight` = `0 0 * * *`; `@weekly` = `0 0 * * 0`; `@monthly` = `0 0 1 * *`; `@yearly` / `@annually` = `0 0 1 1 *`. A macro must be the only non-whitespace token.

**Timezone and calendar**: `offsetSec` is a fixed UTC offset in seconds (no DST rules or tzdata). `NextAfter` is strictly greater than `unixSec`, searches day-by-day up to `2930` days (`8 * 366 + 2`), and returns `.Unreachable` when no matching date exists in that horizon. `MatchesAt` checks the exact second and calendar date under the same offset. The calendar math implements the full proleptic Gregorian calendar with negative-day floor arithmetic.

**Scheduler semantics**:

- `AddJob(taskId, expr, handler, policy)` / `Schedule(taskId, expr, handler)` validates syntax, checks `taskId` is not already registered (`.DuplicateJob`), checks `handler` exists in the explicit whitelist map (`.UnknownJob`), computes the first `NextAfter(now)`, and stores the task. After `Stop`, scheduling returns `.Closed`. Forward wall-clock jumps coalesce missed ticks into a single run anchored at `NextAfter(now)`; backward jumps guard `lastFiredSec` to prevent re-triggering.
- `Start()` launches one background coroutine that polls every `pollMs` (minimum 1 ms), reads `clock()` (wall clock by default, injectable via `NewWithClock` for tests), dispatches due tasks, and advances each task's `nextDue` with `NextAfter(now)` (missed ticks while paused/suspended are coalesced into one dispatch, never a burst).
- `OverlapPolicy.Skip` (default) counts a skip and does not launch a new handler while the previous run is in flight; `OverlapPolicy.Allow` permits concurrent dispatches. Handler panics are caught with `recover`, and the in-flight counter is always decremented.
- `RunNow(taskId)` dispatches asynchronously under the same overlap policy. `Pause`/`Resume` are global; `PauseTask`/`ResumeTask` are per task; `Resume` recomputes next runs from the current clock. `Stop()` is idempotent, closes the stop channel to wake the polling loop immediately, and joins the loop (observed well under 500 ms).

### Verification

- Layer 1: all syntax forms, step/range/list, named months/weekdays, macros, cross-year/month/leap transitions (`2024-02-29 -> 2028-02-29 -> 2032-02-29`), fixed UTC+8/UTC-5 offsets, and `dom`/`dow` OR behavior.
- Layer 2: impossible dates (`.Unreachable`), out-of-range values in every field, `*/0`, malformed ranges/lists/names, overlong expressions (`.Syntax`), unknown macros, duplicate task IDs (`.DuplicateJob`), unknown handlers/tasks (`.UnknownJob`), invalid `NextN` counts (`.OutOfRange`).
- Layer 3: `NextN` 10,000 strictly increasing matching occurrences; 1,000 parse/next/match cycles across 10 samples; leap-day sequences; FakeClock 4-job scheduler with slow `Skip` overlap guard, `Allow` overlap, Pause/Resume/PauseTask/ResumeTask/RunNow/Stop, and 4-coroutine concurrent `RunNow`/`Stats`/`Stop` passing `--race`.
- Layer 4: four `@Bench` cases below.

### Performance Baselines

Measured with the official `Lin 0.22.0-rc.1` toolchain (`--opt speed`) on `aarch64-macos`:

```bash
lin bench --opt speed --samples 5 --time 200ms
```

| Benchmark | `0.1.3` Median | `0.1.4` Median | Speedup | `0.1.4` B/op | `0.1.4` allocs/op |
|---|---:|---:|---:|---:|---:|
| `BenchParse5Field` | 1.4 µs (323 B / 8a) | 411.6 ns | **3.40×** | 0 B | 0 |
| `BenchParseSlice5Field` | — | 408.2 ns | — | 0 B | 0 |
| `BenchNextAfterComplex` | 8.1 µs (0 B / 0a) | 179.9 ns | **45.0×** | 0 B | 0 |
| `BenchNext100Occurrences` | 11.8 µs (957 B / 2a) | 1.9 µs | **6.21×** | 948 B | 2 |
| `BenchNext100Into` | — | 1.8 µs | **6.56× vs `NextN`** | 0 B | 0 |
| `BenchMatchesAt` | 25.8 ns (0 B / 0a) | 18.1 ns | **1.43×** | 0 B | 0 |

Baseline notes (honest measurements, 100% safe pure Lin with zero `unsafe`, no benchmark-only shortcuts):

- `BenchParse5Field` / `BenchParseSlice5Field` rotate across 8 five-field expressions; the stack-span slice tokenizer eliminates intermediate token string allocations (`8 -> 0 allocs/op`).
- `BenchNextAfterComplex` rotates across 4 schedules including `0 0 29 2 *`; O(1) bitmask `TrailingZeros64` jumps across time, day-of-month, day-of-week, and month replace day-by-day scanning while keeping the exact 8-year horizon and leap-year semantics.
- `BenchNext100Occurrences` / `BenchNext100Into` rotate 4 start instants and compute 100 occurrences with warm calendar state; `NextNInto` reuses a caller-supplied `List[I64]` with `0 B / 0 allocs` and atomic rollback on error.
- `BenchMatchesAt` rotates 8 timestamps and skips civil-date conversion when the schedule matches all months without day-of-month restrictions.
- All benchmarks consume their results with `b.Keep(...)`; numeric values are host-load dependent.

### Known Limitations

- Fixed `offsetSec` only: no IANA tzdata, DST transition handling, or local-time ambiguity resolution.
- Classic cron syntax only: no Quartz-only `L`, `W`, `#`, year field, or `?` tokens; expressions are capped at 512 bytes and `NextN` counts are capped at 1,000,000.
- `NextAfter` horizon is 8 years (`2930` days); schedules that never match within that horizon return `.Unreachable`.
- The scheduler is in-process and best-effort: no distributed locks, persistence, cluster leader election, or guaranteed execution across process restarts.
- `Stop()` stops dispatching and joins the polling loop quickly but does not forcibly cancel handlers already running in coroutine tasks; in-flight jobs drain on their own (the loop no longer waits on them).
- Handlers live in an explicit `Map[String, JobFn]`; there is no reflection, dynamic source loading, or remote handler registry by design.
- Missed ticks while paused/suspended are coalesced into a single dispatch when resumed (the next run is computed from the current clock rather than replaying every missed instant).
- Because Lin's `Map` of handlers is stored by the scheduler at construction, callers should build the handler map completely before creating the `Scheduler` and not rely on post-construction mutation of the original map.
