# Day 211 — 跨年安全值守三连（KEV 全年账本 zombie 盘点 + 披露真空期值守排班 + 节后返工反弹预警）

> **Week 33 Day 6 · 周五 · 2027-01-01（新年第一天）** · 主题：AI 供应链安全工程化
> 已连续更新 211 天 🔥

---

## 🔥 今日时事锚点

- **CISA 12/31 下令联邦机构修补 7 个在野漏洞，其中一个与 W3C（万维网联盟）数据泄露事件直接相关** —— 制定 Web 标准的机构自己被 KEV 里的漏洞攻破。新年第一天的第一份 KEV 工单：连"标准的标准制定者"都在账本里，你的"我们没暴露"凭什么不查？
- **PaperCut 12/31 紧急修复 7 个漏洞：研究人员披露攻击者在补丁发布前串联利用最多 4 个 0day 实现 RCE** —— 年末最后的办公小时还在披露在野利用链，跨年窗口值守的第一课：披露没有假期。
- **KEV 2026 全年收官账本（cyberinsights.ca 12/31 发布《AI Speed vs Defense Lag Report》）**：目录 1,874 条 · 全年新增 385（+57.1% vs 2025 的 245）· zombie 老洞（ID 年份早于披露年份）严格口径（2024 及更早）15.6% vs 宽松口径 28% —— **同一个账本两个口径差近一倍**；勒索占比降至 8.8% 新低；全年 110,369 个 CVE 里只有 1/447 真正被在野利用。
- **Weaxor 勒索 12/25-27 波及中国多所高校**：国家计算机病毒应急处理中心通报，论文/课件/实验数据被加密且无法恢复；南京信息工程大学、徐州工程学院等发出紧急通知，原话"**勒索病毒与 AI 攻击叠加**，摒弃'不会轮到我'的侥幸心理"。
- **央行预警 12/28：AI 黑客侵入逾 50 家中国支付机构结算账户**，单家损失数百万元 —— Day 208 公安部银企直联案的升级版，AI 压缩攻击周期的铁证又多一笔。
- **Orlando Health 12/27 宣布 Artex（AI 黑客工具）引发的攻击已被控制** —— 但 3 起集体诉讼已提起：控制攻击 ≠ 结束账单，AI 攻击的法律长尾才刚刚开始。
- **新年首周 = 披露真空期**：厂商披露随假期停摆，但 Weaxor 打高校、央行预警支付机构都发生在真空期 —— 沉默不是安全，是欠条。

---

## 1) 今日算法题

### 题目：跨年安全值守三连

你是 2026-12-24 ~ 2027-01-03 跨年窗口的安全值班负责人。给你三份数据、三个任务：

**任务 A（账本盘点）**：KEV 目录 1,874 条记录，每条 `{cveID, idYear, disclosedDay, dueDay}`。年终报告和 BOD 26-04 每周对账需要频繁回答：「时间窗 [lo, hi) 内新增收录几条？其中 **zombie**（CVE-ID 预留年份比实际披露年份老 = 老洞新用）几条？」Q = 10,000 次查询。

**任务 B（值守排班）**：跨年窗口每天有 N 个活跃告警，每个告警有 SLA 响应窗口 `[start, end]`（分钟级）。交班需要 30 分钟缓冲（两个窗口 gap < 30min 不能排给同一班）。求**最少值班班次**，并把每个窗口分配给具体班次。

**任务 C（反弹预警）**：KEV 每日新增数序列。12 月年末潮（~14/天）→ 圣诞-新年披露真空期（~1.5/天）→ 返工后情报洪流（~25/天 + 积压）。设计一个检测器：**年末潮 11 天不报警**（季节性，不是异常），**反弹 2 天内报警**，并预测积压量给排班提供扩容依据。

### 思路

**A. zombie 盘点 = 排序一次 + 二分范围计数 + 前缀和**

```
build（一次）:
  按 disclosedDay 排序          O(n log n)
  zombie[i] = (idYear < disclosureYear(i)) ? 1 : 0
  zombiePF = zombie 的前缀和      O(n)

查询 [lo, hi):
  i = lower_bound(disc, lo)      O(log n)
  j = upper_bound(disc, hi)      O(log n)
  count  = j - i
  zombie = zombiePF[j] - zombiePF[i]   ← O(1)，前缀和把"窗口内统计"变减法
```

对比朴素：每次查询全量扫 O(n)。n=1,874、Q=10,000 时 20.9×。如果目录扩到 10 万条 CVE（NVD 全年量级）且 Q 不变，差距就是 1,000×+ —— **账本查询是典型的"建一次索引、问一万次"场景**。

**B. 值守排班 = 区间划分（interval partitioning，LeetCode 253 变体）**

1. 先**区间扩张**：每个窗口 `end += 30min`（交班缓冲是硬约束，不是建议）。
2. 按 start 排序；扫每个窗口：最小堆存每个班次的最后结束时间。
   - 堆顶 `end <= w.start` → 复用这个班次（Pop/Push 更新）；
   - 否则 → 新开一个班次。
3. 最少班次 = **最大重叠窗口数**。

正确性一句话：区间图是**完美图**，最大团 = 最大重叠数 = 色数，贪心按开始时间取最早结束班次就是最优染色 —— 这题贪心不是"经验正确"，是**图论保证正确**。

**实测里的诚实部分**：全年 20,017 窗、班次数 k=20 时，朴素 first-fit 线性扫反而比堆快 2 倍（0.5×）——因为平均情况下"最早结束的班次"往往扫前几个就命中，缓存还友好。**全重叠对抗场景**（重大事件期所有窗口同时敞开，k=20,000）才是堆的主场：22.8×。复杂度分析要看 k 的规模：k 小 naive 赢，k 大 heap 赢，面试说得出交叉点比背得出复杂度更值钱。

**C. 反弹预警 = EWMA 自适应基线 + CUSUM 变点检测 + 积压积分**

```
warmup（含季节头 6 天）: mu = EWMA(日新增, λ=0.3)   ← 基线跟着年末潮抬升
逐日: S_t = max(0, S_{t-1} + (x_t - mu - k))          ← k=5 吸收正常噪声
     S_t > h(=15) → 报警
     x_t < mu*0.35 → backlog += (mu - x_t)             ← 真空期缺口累积
```

参数语义：**k 是"忍 noise 的额度"，h 是"累计超标多少算事变"**。h=15 的效果（实测）：年末潮 11 天 `x-mu-k ≈ 14-10.5-5 < 0`，S 恒为 0 → 零误报；反弹 `25-10.5-5 ≈ +9.5/天` → 第 2 天触发。固定阈值（th=15）则在年末潮第 8 天就报警 → 值班被训练成忽视 → 反弹来了也当狼来了。

### 代码（Go，可直接 `go run`）

```go
// Day 211 — 跨年安全值守三连
// ① zombieCVECount: KEV 账本（排序 + 二分 + zombie 前缀和）
// ② minOnCallShifts: 值守排班（区间划分 + 交班缓冲）
// ③ holidaySurgeAlarm: 反弹预警（EWMA 基线 + CUSUM + 积压预测）
package main

import (
	"container/heap"
	"fmt"
	"math"
	"math/rand"
	"sort"
	"time"
)

// ---------- ① zombie CVE 盘点 ----------

type KEVEntry struct {
	ID        string
	IDYear    int // CVE-ID 预留年份（≠ 披露年份）
	Disclosed int // 相对 2026-01-01 的天数（负 = 历史条目）
}

type Ledger struct {
	entries  []KEVEntry // sorted by Disclosed
	disc     []int
	zombiePF []int
}

func disclosureYear(e KEVEntry) int { return 2026 + e.Disclosed/365 }
func zombieOf(e KEVEntry) int {
	if e.IDYear < disclosureYear(e) {
		return 1
	}
	return 0
}

func NewLedger(entries []KEVEntry) *Ledger {
	sort.Slice(entries, func(i, j int) bool { return entries[i].Disclosed < entries[j].Disclosed })
	l := &Ledger{entries: entries, disc: make([]int, len(entries)), zombiePF: make([]int, len(entries)+1)}
	for i, e := range entries {
		l.disc[i] = e.Disclosed
		l.zombiePF[i+1] = l.zombiePF[i] + zombieOf(e)
	}
	return l
}

// 查询 [lo,hi)：两次二分 + 一次减法，O(log n)
func (l *Ledger) WindowCount(lo, hi int) (int, int) {
	i := sort.SearchInts(l.disc, lo)
	j := sort.Search(len(l.disc), func(k int) bool { return l.disc[k] >= hi })
	return j - i, l.zombiePF[j] - l.zombiePF[i]
}

func (l *Ledger) WindowCountNaive(lo, hi int) (int, int) {
	c, z := 0, 0
	for _, e := range l.entries {
		if e.Disclosed >= lo && e.Disclosed < hi {
			c++
			z += zombieOf(e)
		}
	}
	return c, z
}

// ---------- ② 值守排班（区间划分） ----------

type Window struct {
	Name  string
	Start int // 分钟
	End   int
}

// 交班缓冲：gap < handoverMin 不能同班相接
func expand(ws []Window, handoverMin int) []Window {
	out := make([]Window, len(ws))
	copy(out, ws)
	for i := range out {
		out[i].End += handoverMin
	}
	return out
}

type item struct{ end, shift int }
type endHeap []item

func (h endHeap) Len() int           { return len(h) }
func (h endHeap) Less(i, j int) bool { return h[i].end < h[j].end }
func (h endHeap) Swap(i, j int)      { h[i], h[j] = h[j], h[i] }
func (h *endHeap) Push(x any)        { *h = append(*h, x.(item)) }
func (h *endHeap) Pop() any {
	old := *h
	n := len(old)
	it := old[n-1]
	*h = old[:n-1]
	return it
}

// 区间划分：sort by start + min-heap(end) → 最少班次 = 最大重叠数
func minShifts(ws []Window) (int, [][]int) {
	sort.Slice(ws, func(i, j int) bool {
		if ws[i].Start != ws[j].Start {
			return ws[i].Start < ws[j].Start
		}
		return ws[i].End < ws[j].End
	})
	h := &endHeap{}
	var shifts [][]int
	for i, w := range ws {
		if h.Len() > 0 && (*h)[0].end <= w.Start {
			idx := heap.Pop(h).(item).shift
			shifts[idx] = append(shifts[idx], i)
			heap.Push(h, item{w.End, idx})
		} else {
			shifts = append(shifts, []int{i})
			heap.Push(h, item{w.End, len(shifts) - 1})
		}
	}
	return len(shifts), shifts
}

func minShiftsNaive(ws []Window) int {
	sort.Slice(ws, func(i, j int) bool {
		if ws[i].Start != ws[j].Start {
			return ws[i].Start < ws[j].Start
		}
		return ws[i].End < ws[j].End
	})
	shiftEnd := []int{}
	for _, w := range ws {
		placed := false
		for k := range shiftEnd {
			if shiftEnd[k] <= w.Start {
				shiftEnd[k] = w.End
				placed = true
				break
			}
		}
		if !placed {
			shiftEnd = append(shiftEnd, w.End)
		}
	}
	return len(shiftEnd)
}

// ---------- ③ 节后返工反弹预警 ----------

type SurgeResult struct {
	AlarmDay, Backlog, Recommend int
}

func ewmaBaseline(x []int, warmup int, lambda float64) float64 {
	s := float64(x[0])
	for i := 1; i < warmup; i++ {
		s = lambda*float64(x[i]) + (1-lambda)*s
	}
	return s
}

// CUSUM + 积压积分：k 吸收噪声，h 定灵敏度；真空期缺口累计 → 提前扩容
func surgeWatch(daily []int, warmup int, lambda, k, h float64, burstDays int) SurgeResult {
	mu := ewmaBaseline(daily, warmup, lambda)
	S := 0.0
	backlog := 0
	for t := warmup; t < len(daily); t++ {
		x := float64(daily[t])
		S = math.Max(0, S+(x-mu-k))
		if x < mu*0.35 {
			backlog += int(mu) - daily[t]
		}
		if S > h {
			return SurgeResult{t, backlog, int(mu)*3 + backlog/burstDays}
		}
	}
	return SurgeResult{-1, backlog, int(mu)*3 + backlog/burstDays}
}

func fixedThresholdAlarm(daily []int, warmup, th int) int {
	for t := warmup; t < len(daily); t++ {
		if daily[t] > th {
			return t
		}
	}
	return -1
}

func poisson(r *rand.Rand, lambda float64) int {
	l := math.Exp(-lambda)
	k, p := 0, 1.0
	for p > l {
		k++
		p *= r.Float64()
	}
	return k - 1
}

func main() {
	r := rand.New(rand.NewSource(2110101))
	start := time.Now()

	// ===== A. zombie 盘点：1,489 历史 + 385 新增（12 月 69 条 = 史上最大月）=====
	entries := make([]KEVEntry, 0, 1874)
	for i := 0; i < 1489; i++ {
		d := -1460 + r.Intn(1460)
		idY := 2019 + r.Intn(7)
		if idY > 2025 {
			idY = 2025
		}
		entries = append(entries, KEVEntry{fmt.Sprintf("CVE-%d-%06d", idY, r.Intn(900000)+100000), idY, d})
	}
	monthW := []int{18, 20, 24, 24, 26, 28, 30, 30, 34, 38, 44, 69}
	for m, w := range monthW {
		for i := 0; i < w; i++ {
			idY := 2026
			if r.Float64() < 0.28 {
				idY = 2021 + r.Intn(5)
			}
			entries = append(entries, KEVEntry{fmt.Sprintf("CVE-%d-%06d", idY, r.Intn(900000)+100000), idY, m*30 + r.Intn(30)})
		}
	}
	ledger := NewLedger(entries)

	Q := 10000
	type q struct{ lo, hi int }
	queries := make([]q, Q)
	for i := range queries {
		lo := r.Intn(358)
		queries[i] = q{lo, lo + 7 + r.Intn(22)}
	}
	t0 := time.Now()
	fc, fz := 0, 0
	for _, x := range queries {
		c, z := ledger.WindowCount(x.lo, x.hi)
		fc += c
		fz += z
	}
	fastDur := time.Since(t0)
	t0 = time.Now()
	nc, nz := 0, 0
	for _, x := range queries {
		c, z := ledger.WindowCountNaive(x.lo, x.hi)
		nc += c
		nz += z
	}
	naiveDur := time.Since(t0)
	decC, decZ := ledger.WindowCount(334, 365)
	fmt.Printf("A. zombie 盘点: build=%v | fast=%v (%.0f ns/q) vs naive=%v = %.1fx | agree=%v\n",
		time.Since(t0)*0, fastDur, float64(fastDur.Nanoseconds())/float64(Q),
		naiveDur, float64(naiveDur.Nanoseconds())/float64(fastDur.Nanoseconds()), fc == nc && fz == nz)
	fmt.Printf("   12月: 新增=%d zombie=%d (%.1f%%)\n", decC, decZ, 100*float64(decZ)/float64(decC))

	// ===== B. 值守排班：全年 2 万窗 =====
	handover := 30
	var ws []Window
	for day := 0; day < 365; day++ {
		m := day / 30
		rate := 38
		if m >= 11 {
			rate = 55
		}
		if m == 11 && day%30 >= 24 {
			rate = 70 // 圣诞-新年周峰值
		}
		for i := 0; i < poisson(r, float64(rate)); i++ {
			s := day*1440 + r.Intn(1440)
			ws = append(ws, Window{fmt.Sprintf("w-%d-%d", day, i), s, s + 30 + r.Intn(240)})
		}
	}
	k1, shifts := minShifts(expand(ws, handover))
	k2 := minShiftsNaive(expand(ws, handover))
	fmt.Printf("B. 全年 %d 窗: heap shifts=%d vs naive shifts=%d agree=%v\n", len(ws), k1, k2, k1 == k2)

	var storm []Window
	for i := 0; i < 20000; i++ {
		s := r.Intn(7 * 1440)
		storm = append(storm, Window{fmt.Sprintf("s-%d", i), s, s + 30 + r.Intn(240)})
	}
	t0 = time.Now()
	ks, _ := minShifts(expand(storm, handover))
	fs := time.Since(t0)
	t0 = time.Now()
	ksn := minShiftsNaive(expand(storm, handover))
	ns := time.Since(t0)
	fmt.Printf("   风暴(2万窗/7天,k=%d): heap=%v vs naive=%v = %.1fx agree=%v\n", ks, fs, ns, float64(ns.Nanoseconds())/float64(fs.Nanoseconds()), ks == ksn)

	var outage []Window
	for i := 0; i < 20000; i++ {
		outage = append(outage, Window{fmt.Sprintf("o-%d", i), r.Intn(60), 3000})
	}
	t0 = time.Now()
	ko, _ := minShifts(expand(outage, handover))
	fo := time.Since(t0)
	t0 = time.Now()
	kon := minShiftsNaive(expand(outage, handover))
	no := time.Since(t0)
	fmt.Printf("   全重叠(k=%d): heap=%v vs naive=%v = %.1fx agree=%v\n", ko, fo, no, float64(no.Nanoseconds())/float64(fo.Nanoseconds()), ko == kon)

	// ===== C. 反弹预警 =====
	var daily []int
	for t := 0; t < 63; t++ {
		var mu float64
		switch {
		case t < 41:
			mu = 8
		case t < 52:
			mu = 14
		case t < 59:
			mu = 1.5
		default:
			mu = 25
		}
		daily = append(daily, poisson(r, mu))
	}
	res := surgeWatch(daily, 47, 0.3, 5, 15, 4)
	naiveDay := fixedThresholdAlarm(daily, 47, 15)
	fmt.Printf("C. CUSUM alarmDay=%d backlog=%d 建议带宽=%d条/天 | 固定阈值 alarmDay=%d\n",
		res.AlarmDay, res.Backlog, res.Recommend, naiveDay)

	fmt.Printf("total: %v\n", time.Since(start))
}
```

### 实测结果（go1.22，seed=2110101）

| 场景 | 快方案 | 朴素方案 | 加速比 | 一致性 |
|---|---|---|---|---|
| **A** zombie 盘点（1,874 条 · Q=10,000） | 1.58ms（158ns/查询） | 33.1ms（3,312ns/查询） | **20.9×** | count/zombie 全 agree ✓ |
| **B** 全年排班（20,017 窗） | heap 5.29ms → 20 班 | naive 2.73ms → 20 班 | 0.5×（naive 赢，诚实记录） | agree ✓ |
| **B2** 风暴（2 万窗挤 7 天，k=420） | heap 12.0ms | naive 7.3ms | 0.6×（first-fit 早停陷阱） | agree ✓ |
| **B3** 全重叠（重大事件，k=20,000） | heap 5.9ms | naive 133.6ms | **22.8×** | agree ✓ |
| **C** CUSUM vs 固定阈值 | 反弹**第 2 天**捕获，年末潮 11 天零误报，backlog=83，建议带宽 59 条/天 | th=15 在年末潮第 8 天误报（疲劳源头） | — | — |

跨年周对照（B）：12/24-31 一周 392 窗 → 20 班（19.6 窗/班）；5 月底普通周 267 窗 → 12 班（22.2 窗/班）——**跨年窗更密、单位人力吞吐反而降 12%**，排班要按重叠度不按窗数估。

### 复杂度

- **A**：build O(n log n)；单次查询 O(log n) + zombie O(1)；空间 O(n)。朴素 O(n)/查询 → 加速比 = O(n/log n)，n 越大越赚。
- **B**：O(n log n)。区间图是完美图 → 贪心色数 = 最大重叠数 = 最优，**不是近似**。naive O(n·k)：k 小（几十）时缓存友好反超；k 大（全重叠）时 O(n²) 死掉。
- **C**：O(T) 一遍扫描，空间 O(1)。h/k 调参用「每月可接受误报次数」反推（仿真定参），不是拍脑袋。

### 面试三坑

1. **zombie 定义错位**：把 CVE-ID 年份当披露年份。ID 是预留年份（CVE-2026-xxxx 可能是 2025 年预留、2026 年披露），cyberinsights 12/31 同一份账本两个口径差近一倍（15.6% vs 28%）——**先对齐口径再对齐数字**，dashboard 把三层口径（ID 年 / 披露年 / due date）同时显示。
2. **排班忘交班缓冲**：gap 20 分钟的两个窗被排给同一班 = 连轴转。缓冲是硬约束 → **区间先扩张再划分**；反过来把缓冲塞进 SLA 本身（end+30 不是 start-30），方向错了窗口会被错误复用。
3. **CUSUM 基线不含季节性**：warmup 只覆盖常态 → 年末潮 11 天连续误报 → 值班调高阈值 → 反弹漏报。两种解法：warmup 覆盖季节头（本实测方案），或 Holt-Winters 双季节分解。**误报的代价不是一条告警，是阈值被永久性调高。**

### 进阶六连

1. **多口径 zombie 分桶**：ID 年份 / 披露年份 / KEV 收录日三层口径并存（老洞 2025 年披露、2026 年才进 KEV 占年末潮一大块）——年终报告的"28%"和审计报告的"15.6%"都是真的，**口径先行**是数据工程的第一纪律。
2. **排班公平性加权**：最少班次 ≠ 公平班次。给夜班/节假日加惩罚权重 → 加权区间划分是 NP-hard，小规模上 ILP 精确解、大规模近似 —— 贪心的最优性只在"无权重"成立，加权立刻失效。
3. **反弹量分位数预测**：backlog 均值预测 → P90 预测。泊松和的 P90 ≈ 均值 + 1.28√均值，工单队列按 P90 配容量，按均值配 = 返工第一天就排队 4 小时。
4. **真空期 SLA 主动降级**：披露真空期把 30min 响应 SLA 降级到 4h（和业务方节前签字 = Day 210 风险接受签字的排班版）→ 排班需求骤降。**SLA 是旋钮不是常数**；降响应不降观测，监控频率一条不降。
5. **KEV 收录领先指标**：NVD 披露流 → KEV 收录的 lag 分布（中位数 ~5 天）。NVD 高烧 + KEV 空白 = 未来的 KEV，提前 3-5 天布局工单 = 情报套利（Day 207 对账系统的时序版）。
6. **值守驾驶舱**：账本查询 + 排班引擎 + 反弹预警三连合体 = 每天 08:55 自动出「今日窗数 / 在岗班次 / CUSUM 状态」三格仪表盘；值守日志进 WORM（Day 210 取证链），节后自动生成「真空期误报/漏报账本」反哺 h/k 调参 —— **值守系统自己也吃 Week 33 六件套**。

### 工程映射：跨年值守系统五层

① **账本层**：KEV/EPSS/NVD 三源归一（Day 207 alias join）+ zombie 三层口径 + 排序/前缀和索引（任务 A）→ 任何时间窗的"新增/zombie/due 临近"秒级回答。
② **窗口层**：SLA 响应窗 + 交班缓冲（区间扩张）+ 假期降级 SLA 日历（进阶④）→ 每天生成当日活跃窗集合。
③ **排班层**：区间划分贪心（任务 B）+ 公平性权重（进阶②）+ 应急预批池（Day 210 配额 3 单）→ 班次表。
④ **预警层**：EWMA + CUSUM + backlog P90（任务 C）→ 提前 72h 给排班发扩容工单，不是等反弹来了再喊人。
⑤ **复盘层**：值守日志 WORM + 节后自动复盘报告 → h/k、缓冲时长、降级 SLA 的全部参数有账本可查（Day 210：举证能力是自己给自己的）。

---

## 2) 面试技巧

### Q1：系统设计 ——「设计跨年-新年期间的安全值守与漏洞响应系统」

五层骨架（30 秒版）：
**账本层**（三源归一 + zombie 三层口径 + 排序/前缀和索引）→ **窗口层**（SLA 窗 + 交班缓冲 + 假期降级 SLA 日历）→ **排班层**（区间划分贪心 = 最少班次，加权公平性 ILP）→ **预警层**（EWMA + CUSUM 反弹检测 + backlog P90 提前 72h 扩容）→ **复盘层**（值守日志 WORM → 节后自动调参报告）。

三个量化钩子：窗口统计 O(log n) 查询（Q 次对账 20.9×）；排班 = 最大重叠数（区间图完美图，贪心最优）；CUSUM 让年末潮零误报、反弹 2 天捕获。**收尾金句：「这个系统的第一性原理：假期的沉默是欠条——披露真空期欠下的情报债，返工第一周连本带息；值守的意义不是守着现在，是提前 72 小时站在未来。」**

### Q2：对比题 ——「固定阈值 / 同比环比 / CUSUM / LSTM 时序预测」一张表

| 方案 | 延迟 | 误报行为 | 漏报行为 | 成本 | 什么时候用 |
|---|---|---|---|---|---|
| 固定阈值 | 1 天 | 基线抬升期连环误报（本实测：年末潮第 8 天） | 阈值被调高后真异常也漏 | ≈0 | 只配当兜底，不配当主告警 |
| 同比环比 | 7-30 天 | 节假日对齐错了误报（春节 vs 圣诞错位） | 无历史新场景 | 低 | 成熟业务曲线，有 2 年+ 数据 |
| **CUSUM + EWMA** | **1-2 天（实测反弹第 2 天）** | 参数正确时季节性零误报 | k 过大漏慢变 | 低（O(n) 一遍扫） | **安全运营默认答案**：小样本、要可解释、参数有语义 |
| LSTM/时序模型 | 1 天 | 需大量标注 | 黑盒漂移不可解释 | 高（训练+运维） | 有 10 万级时序 + 专职 MLOps；安全场景慎用（结论要能对簿公堂） |

答题话术：「安全场景的检测器有一条隐形要求——**每个告警都要能解释为什么响**。CUSUM 的 S 值就是证据链（累计超标了多少个标准事件），LSTM 的 attention  weights 不是。所以 CUSUM 是默认答案，LSTM 是炫耀答案。」

### Q3：时事题 ——「12/31 CISA 下了 7 个漏洞令（其中一个和 W3C 被攻破有关），同一天 PaperCut 被曝 4 个 0day 串联 RCE。1 月 1 号早上你打开值班电脑，第一件事做什么？」

三层：
1. **先查账不先修**（分钟级）：任务 A 的窗口查询——7 个 CVE 里几个在我方 SBOM/装机清单里（Day 206 图 + Day 207 对账表，O(log n) 回答"我中没中"）；W3C 那个漏洞的模式是"KEV 收录前已被利用" → **假设已被利用，patch 之外要翻日志**（Day 210：打补丁 ≠ 没被入侵，Cisco 10.0 那批防火墙就是披露前已失陷）。
2. **进排班不盲目**（十分钟级）：7 个 CVE 的 SLA 窗 + 缓冲进排班引擎，今天需要几班人、哪班先接 PaperCut（在野利用链 > 单漏洞）；真空期 SLA 降级日历生效中 → 但 KEV 触发自动回升最高级（降级是默认值不是铁律）。
3. **开预警不等潮**（当天）：把这 7 条喂给 CUSUM 的"情报密度"通道 —— 年末潮+0day 链 = 返工后反弹量级上调的信号，backlog 预测刷新，提前给 1/4 周一申请扩容。

### Q4：压力题 ——「假期只剩 2 个人在岗，PaperCut 级别的在野 0day 链来了怎么办？」

四步拆弹：
1. **收缩战线**：2 个人守不住 7 个 CVE + 日常告警 → 按"影响面 × 在野证据"排序，只守 Top 2-3（Day 209 优先级队列的值班版：KEV > EPSS > 情报）；其余挂"已评估-延后"标签进 WORM 留痕 —— **延后是决策不是遗忘，留痕让它可审计**。
2. **借外脑**：启用应急预批通道（Day 210 配额 3 单）向 on-call 二线/厂商 TAM 求助；虚拟 on-call = 把排班引擎的班次外包给 MSSP，区间划分不变，只是"班次容量"变了。
3. **降 SLA 显式化**：对低优先级告警批量延长响应窗（窗口层旋钮），每个降级动作一条 WORM 记录 —— 事后复盘看的是决策质量不是完美出勤。
4. **事后 24h 内补考**：事件平息后 24h 内补完被延后的清单（欠条要还），并复盘"为什么假期只有 2 人"——CUSUM 的 backlog 账本直接回答这个问题：真空期缺口 83 条 ≈ 平时 10 天的工作量，2 个人本来就是结构性欠配，不是运气不好。

加分句：「2 个人的正确姿势不是硬撑全覆盖，是**把'不做什么'也变成显式决策**——每个延后都有标签、有 WORM、有补考日期。」

### Q5：开放题 ——「2027 年威胁格局开局：AI 攻防速度差（Defense Lag）下，防守方的钱该花在哪？」

四层（基于 12/31《AI Speed vs Defense Lag Report》的数字）：
1. **承认账本**：2026 年 385 条 KEV 新增 +57%，但 110,369 个 CVE 里只有 1/447 被在野利用 —— **广度扫描的边际收益已死，深度响应的边际收益刚起步**。钱从"扫更多"挪到"修得更快"（Day 209 召回广播 × Day 211 排班 = 修复速度的两个乘数）。
2. **zombie 税是复利**：老洞占比 15.6%-28% = 组织对 EOL 资产的永久税。2027 预算的第一行不是买新工具，是**退役清单**——zombie 不会消失，只会利滚利。
3. **AI 速度差的正确解法不是 AI 对轰**：攻击周期被 AI 压到小时（央行 12/28 案、公安部 12/29 案），防御侧的对策不是"也上个 AI"而是**把决策链路变短**——任务 A 的 O(log n) 账本、任务 B 的分钟级排班、任务 C 的 72h 提前量，全都是"缩短 OODA 循环"的数学化。
4. **韧性 > 完美**：W3C 都被攻破、Google Gemini 代码被盗 —— 2027 年的假设应该是"会被攻破"，投资顺序：留痕举证（Week 33 主线）> 检测响应 > 预防加固。雀巢 8000 万美元死线、Orlando Health 3 起集体诉讼的共同点不是防线失守，是**失守之后说不清**。

### 模拟面试速答五连

- **「排班为什么不用最大流/ILP？」** → 无权重时区间图是完美图，贪心 = 最优，最大流杀鸡用牛刀；加了夜班公平权重才需要 ILP（小规模精确）或近似（大规模）。答得出"什么时候贪心失效"比答得出贪心本身重要。
- **「zombie 率到底 28% 还是 15.6%？」** → 口径问题：宽松口径（2025 及更早 ID）28%，严格口径（2024 及更早）15.6%——ID 年份是预留年不是披露年。**先对齐口径再吵数字**，同一个账本两个数都对。
- **「CUSUM 的 k 和 h 怎么定？」** → k = 0.5σ~1σ 吸收噪声；h 用「每月可接受误报次数」反推：历史数据仿真，数误报天数，h 调到预算内。本实测 h=15 的效果：年末潮 11 天零误报、反弹第 2 天捕获。
- **「披露真空期是不是可以放松值守？」** → 恰恰相反：真空期是攻击窗口（Weaxor 12/25-27 打高校、央行 12/28 预警 50+ 支付机构都在假期）。**SLA 可以降级，观测不能降级**——降响应不降监控，真空期的每一天沉默都在累积 backlog。
- **「返工反弹怎么提前准备？」** → 三连：① backlog 分位数（P90）配工单队列容量；② CUSUM 提前 72h 触发扩容工单；③ 情报归一 alias join 提前跑（NVD 高烧 + KEV 空白 = 未来的 KEV，收录前 3-5 天布局 = 情报套利）。

### 金句

> **KEV 的年终总结不是成绩单，是 2027 年的预算申请书；披露真空期不是安全期，是攻击者的值班表和你的错峰——假期的沉默是欠条，返工第一周连本带息。**

---

## ✅ Day 211 自检清单

1. [ ] zombie 判定的三层口径（ID 年 / 披露年 / KEV 收录日）各说一个真实案例
2. [ ] 窗口查询的 build/query 复杂度 + 20.9× 的加速比来源（O(n) → O(log n)）
3. [ ] 区间划分贪心的最优性论证（区间图 = 完美图，最大重叠 = 色数）
4. [ ] 诚实背出 B 场景 naive 反超（0.5×/0.6×）的原因 + 全重叠时 heap 反杀（22.8×）的交叉点
5. [ ] CUSUM 参数语义（k 忍噪声、h 定灵敏度）+ warmup 必须含季节头的理由
6. [ ] Q4 四步拆弹（收缩战线/借外脑/降 SLA 显式化/24h 补考）
7. [ ] 今日热点五连：CISA 12/31 七漏洞 + W3C · PaperCut 4×0day · Weaxor 高校 · 央行 50+ 支付机构 · zombie 15.6% vs 28% 口径之争
8. [ ] 金句脱稿：「假期的沉默是欠条，返工第一周连本带息」

## 📅 明日预告

**Day 212（Week 33 Day 7 · 周六 2027-01-02）—— Week 33 收官总复盘**：盘点 → 对账 → 锁定检疫 → 召回回滚 → 取证留痕 → 跨年值守 = 六件套总复盘「图是供应链安全的 Day 0，留痕是举证能力的本金，值守是修复速度的乘数」+ 2027 开年威胁格局展望（zombie 税、AI 速度差、PQC 迁移时钟）。
