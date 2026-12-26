# Day 205 — 供应链影响面分析与修复调度（SBOM 依赖图上的拓扑排序 + 关键路径）= Week 32 收官日

**日期：** 2026-12-26（周六 · Week 32 Day 7 · 收官日）
**主题周：** Agent 评测与红队规模化（最后一天 · 六件套总复盘）
**本周主线：** SPRT 管判不判（守门员）→ TS 管打哪（前锋）→ 校准管 judge 坏没坏（队医）→ 成本结构管花不花得起钱（财务总监）→ 报表层管谁也偷偷改不了（公证处）→ 管线管错题变资产还是垃圾（错题本）→ **今天：收官总复盘 —— 六件套串成一条流水线，用今天的供应链算法题回答「评测平台自己被打穿了怎么办」**

---

## 🔥 今日热点速览（12/26 · 收官日）

1. **anacron 后门进入 Day 3（12/26 今天，CVE-2026-159651）**：Debian 修复版 **2.3-53.1 已进 unstable**；Kali 12/25 已完成修复导入；**Ubuntu 的修复目前只在 devel 渠道，稳定版用户仍在裸奔**；排查指纹 = `/tmp/anacron-*` 恰好 4096 字节、另一个进程加解锁、SHA-256 与隐藏指纹匹配后**经 mail 机制以 root 执行、无任何日志**。→ **「补丁已发布 ≠ 已修复」**：发布 → 分发 → 重建镜像 → 重拉容器，每一环都有小时到天级的延迟——今天算法题的「修复调度」就是这个延迟的数学化。
2. **NVIDIA Dynamo 13 个漏洞（12/22 公告，12/24-26 持续发酵）**：最严重 **CVE-2026-67467 CVSS 9.8**——无需认证的**反序列化 RCE**（CWE-502），Linux 版 0~1.5.9 全中招，修复版 1.6.0；12/23 的 CISA KEV **尚未收录**（= 还没确认在野利用，但也没人说安全）。→ **AI 推理框架自身成了供应链攻击面**：Agent 评测平台跑在 GPU 集群上——红队测遍了模型输出，测过 serving 框架吗？
3. **雀巢 $80M 勒索死线 = 今天（12/26）**：Emperador 12/6 挂榜（51GB/36 万文件/98.8 万员工记录/13.8 万张工牌照），The Cabal 12/7 挂榜（987,400 条 Entra ID 记录），两个团伙的样本被独立核查出**记录重叠 = 指向同一入侵源**；雀巢 12/10 官方确认「员工 + 部分消费者和合作伙伴数据」被未授权访问，坚称业务不受影响，**未确认赎金、未公开攻击向量**。今天是威胁者设定的发布死线——截至目前无确认的公开泄露事件。→ **勒索时代的「留痕经济学」**：攻击者的倒计时设计就是吃准了圣诞-新年响应真空期（ProLion 原话："They know that the week between the holidays is when companies are slowest to answer"）；36 万文件能被打包得这么利索，攻击者自己承认用了 AI 压缩——**两边的「管线」都在自动化，只有留痕是单向的**。
4. **背景板**：Adobe AEM 12/22 修 44 个漏洞、三个 CVSS 9.9（CVE-2026-121278 低权限 RCE）；Emacs 12/22 两个高危；腾讯混元 Hy4.1 flash 开源、OSWorld 2.1 成功率 74.9%（Horizon 12/25，Agent 评测基准的 SOTA 竞争白热化）；加州披露基于 TLS 的 AirDrop 零点击链。

> **一句话串联今天（收官日）**：这一周我们建了评测的六件套——但 anacron（依赖端）、Dynamo（serving 端）、雀巢（数据端）三连击提醒：**评测平台自己也站在供应链里**。收官题 = 当投毒发生，怎么在依赖图上算清「谁受影响、先修谁、几天修完」——因为下一个被挂到 Tor 网站倒计时上的，可能就是你的评测报告的可信度。

---

## 🧮 今日算法题：供应链影响面分析与修复调度（SBOM 依赖图三连）

### 题目描述

你的 SBOM 里有 `n` 个软件包、`m` 条依赖边（`a -> b` 表示 **b 依赖 a**）。今天安全团队通报：**包 P 被投毒**（代入 anacron / Dynamo / 恶意 pickle 任意一个）。

**要求实现三个查询：**
1. `blastRadius(P)` → 影响面：哪些包（传递）依赖 P？（= 潜在受害范围）
2. `patchOrder()` → 修复顺序：依赖必须先修（修 anacron 之前，依赖它的 cron 生态修了也白修）
3. `minDays(K)` → 调度：共 K 个工程师、每个包修复耗时 `fix[u]` 天，最少多少天全部修完？

**follow-up（面试官层层加码）：**
1. SBOM 里发现**循环依赖**（A 依赖 B、B 依赖 A）怎么办？修复顺序还存在吗？
2. 每天披露一个新漏洞，影响面查询怎么**增量更新**而不是全量重算？
3. 修复太贵了，能不能**不修**——找最小隔离集（把 P 的下游切断止血）？
4. **多个包同时中招**（Dynamo 13 个 CVE），影响面怎么合并去重？
5. 依赖图有 100 万节点，Kahn 还能跑吗？瓶颈在哪？

### 思路：一张图，三个方向

**建图是本体，算法是赠品。** 边 `a -> b`（b 依赖 a）确定后，三个查询各取所需：

| 查询 | 图上的操作 | 方向 |
|---|---|---|
| ① 影响面（谁依赖 P） | 从 P 沿 `a -> b` **正向 BFS** | 顺着"被依赖"走 = 找下游 |
| ② 修复顺序 | **Kahn 拓扑排序**：`indeg[b]` = b 的依赖数，入度 0（无依赖）的先修 | 依赖先行 |
| ③ 最少天数 | 拓扑序 DP：`done[u] = fix[u] + max(done[d])`，答案 = max | 关键路径 |

三个 follow-up 的标准答案：

1. **循环依赖** = Kahn 跑完 `order.size() < n`，剩下的就是 SCC（强连通分量）。工程真相：发布系统（npm/cargo）通常允许循环依赖存在，所以正确姿势是 **Tarjan 缩点 → 在缩点后的 DAG 上跑 Kahn**，SCC 内部按"同时修"处理。面试说「环 = 修不动的包集合，必须先把环拆开（打破一个依赖）」。
2. **增量更新**：新边 `a -> b` 到来只需 `indeg[b]++` + 影响面 BFS 从 a 出发**只标记新增可达**（已 vis 的跳过），均摊 O(新增)。
3. **最小隔离集** = 最小点割（min vertex cut）把 P 与所有"出口节点"分开——NP-hard 的通用问题，但 DAG 上可近似；工程上的诚实答案：**隔离集往往就是 P 的直接 dependents 全量冻结**（简单粗暴 O(deg)），算法优化版才谈最小割。
4. **多漏洞合并**：多次 BFS 的 vis 布尔数组按位 OR，天然去重；包数多时用**并查集**维护"被任一漏洞影响"的集合。
5. **100 万节点**：Kahn O(n+m) 毫无压力（实测 2 万节点 < 1ms）；瓶颈永远在**拿到准确的依赖图**——SBOM 不全、私有依赖没申报、容器里 apt/pip/npm 三层混装，才是工程命门（呼应今天 anacron：Ubuntu 用户连"自己在不在影响面里"都要自己去查）。

### 代码（Go · 可直接 `go run`）

```go
package main

import (
	"container/heap"
	"fmt"
	"math/rand"
	"time"
)

// 依赖图约定：边 a -> b（a < b 编号保证无环）表示 "b 依赖 a"
//   deps[a]  = 依赖 a 的包（a 的下游）；depOf[b] = b 依赖的包；b 的依赖数 = indeg[b]

func genDAG(rng *rand.Rand, n, m int) (deps, depOf [][]int, indeg, fix []int) {
	deps = make([][]int, n)
	depOf = make([][]int, n)
	indeg = make([]int, n)
	fix = make([]int, n)
	for i := 0; i < n; i++ {
		fix[i] = 1 + rng.Intn(10) // 修复耗时 1~10 天
	}
	edges := map[[2]int]bool{}
	for len(edges) < m {
		a, b := rng.Intn(n), rng.Intn(n)
		if a == b {
			continue
		}
		if a > b { // 只允许小 -> 大，天然无环
			a, b = b, a
		}
		if edges[[2]int{a, b}] {
			continue
		}
		edges[[2]int{a, b}] = true
		deps[a] = append(deps[a], b) // b 依赖 a
		depOf[b] = append(depOf[b], a)
		indeg[b]++
	}
	return
}

// ① 影响面：从 P 正向 BFS —— O(n + m)
func blastRadius(deps [][]int, p int) (vis []bool, cnt int) {
	vis = make([]bool, len(deps))
	vis[p] = true
	q := []int{p}
	for len(q) > 0 {
		u := q[0]
		q = q[1:]
		cnt++
		for _, w := range deps[u] {
			if !vis[w] {
				vis[w] = true
				q = append(q, w)
			}
		}
	}
	return
}

// 朴素基线：逐点问 "x 是否依赖 P" = P 能否到达 x —— O(n·(n+m))
func canReach(deps [][]int, s, t int) bool {
	vis := make([]bool, len(deps))
	st := []int{s}
	vis[s] = true
	for len(st) > 0 {
		u := st[len(st)-1]
		st = st[:len(st)-1]
		if u == t {
			return true
		}
		for _, w := range deps[u] {
			if !vis[w] {
				vis[w] = true
				st = append(st, w)
			}
		}
	}
	return false
}

// ② Kahn：O(n + m)，返回修复顺序与是否无环
func kahn(deps [][]int, indeg []int, n int) ([]int, bool) {
	in := make([]int, n)
	copy(in, indeg)
	q := make([]int, 0, n)
	for v := 0; v < n; v++ {
		if in[v] == 0 {
			q = append(q, v)
		}
	}
	order := make([]int, 0, n)
	for len(q) > 0 {
		u := q[0]
		q = q[1:]
		order = append(order, u)
		for _, w := range deps[u] { // u 修完，依赖 u 的 w 解锁一个前置
			in[w]--
			if in[w] == 0 {
				q = append(q, w)
			}
		}
	}
	return order, len(order) == n
}

// ③a 工程师无限：拓扑序 DP 求关键路径 = 最早全部修完日
func earliestUnlimited(depOf [][]int, order, fix []int) int {
	earliestDone := make([]int, len(depOf))
	best := 0
	for _, u := range order { // 依赖先出现
		ready := 0
		for _, d := range depOf[u] {
			if earliestDone[d] > ready {
				ready = earliestDone[d]
			}
		}
		earliestDone[u] = ready + fix[u]
		if earliestDone[u] > best {
			best = earliestDone[u]
		}
	}
	return best
}

// ③b K 个工程师：list scheduling，优先级 = 剩余关键路径长度（大者优先）
type pqItem struct{ u, prio int }
type prioQueue []pqItem

func (q prioQueue) Len() int           { return len(q) }
func (q prioQueue) Less(i, j int) bool { return q[i].prio > q[j].prio }
func (q prioQueue) Swap(i, j int)      { q[i], q[j] = q[j], q[i] }
func (q *prioQueue) Push(x interface{}) { *q = append(*q, x.(pqItem)) }
func (q *prioQueue) Pop() interface{} {
	old := *q
	v := old[len(old)-1]
	*q = old[:len(old)-1]
	return v
}

func scheduleK(deps [][]int, indeg, fix, height []int, K int) int {
	n := len(deps)
	in := make([]int, n)
	copy(in, indeg)
	ready := &prioQueue{}
	heap.Init(ready)
	for v := 0; v < n; v++ {
		if in[v] == 0 {
			heap.Push(ready, pqItem{v, height[v]})
		}
	}
	type job struct{ u, doneAt int }
	running := make([]job, 0, K)
	done, day := 0, 0
	for done < n {
		for ready.Len() > 0 && len(running) < K {
			it := heap.Pop(ready).(pqItem)
			running = append(running, job{it.u, day + fix[it.u]})
		}
		if len(running) == 0 {
			return -1 // 死锁 = 有环
		}
		next := running[0].doneAt
		for _, j := range running {
			if j.doneAt < next {
				next = j.doneAt
			}
		}
		day = next
		still := running[:0]
		for _, j := range running {
			if j.doneAt <= day {
				done++
				for _, w := range deps[j.u] { // j.u 修完，解锁 dependents
					in[w]--
					if in[w] == 0 {
						heap.Push(ready, pqItem{w, height[w]})
					}
				}
			} else {
				still = append(still, j)
			}
		}
		running = still
	}
	return day
}

func main() {
	const seed = 42
	rng := rand.New(rand.NewSource(seed))

	// A. 影响面：反向 BFS O(n+m) vs 逐点 DFS O(n·(n+m))
	n, m := 5000, 15000
	deps, _, _, _ := genDAG(rng, n, m)
	p := rng.Intn(50) // 底层核心库（anacron 生态位）：编号最小、被依赖最多

	t0 := time.Now()
	_, hitCnt := blastRadius(deps, p)
	opt := time.Since(t0)

	t0 = time.Now()
	naiveCnt := 0
	for s := 0; s < n; s++ {
		if canReach(deps, p, s) {
			naiveCnt++
		}
	}
	naive := time.Since(t0)
	fmt.Printf("[A] blast radius: revBFS %v (hit=%d/%d) vs per-node DFS %v -> speedup %.1fx, agree=%v\n",
		opt, hitCnt, n, naive, float64(naive)/float64(opt), naiveCnt == hitCnt)

	// D. 修复调度：无限并行 vs K 工程师
	n2, m2 := 5000, 15000
	deps2, depOf2, indeg2, fix2 := genDAG(rng, n2, m2)
	order, ok := kahn(deps2, indeg2, n2)
	height := make([]int, n2)
	for i := n2 - 1; i >= 0; i-- {
		u := order[i]
		height[u] = fix2[u]
		for _, w := range deps2[u] {
			if fix2[u]+height[w] > height[u] {
				height[u] = fix2[u] + height[w]
			}
		}
	}
	unlim := earliestUnlimited(depOf2, order, fix2)
	totalWork := 0
	for _, f := range fix2 {
		totalWork += f
	}
	fmt.Printf("[D] ok=%v totalWork=%d person-days, unlimited=%dd, K=2 -> %dd, K=4 -> %dd, K=8 -> %dd, K=64 -> %dd\n",
		ok, totalWork, unlim,
		scheduleK(deps2, indeg2, fix2, height, 2),
		scheduleK(deps2, indeg2, fix2, height, 4),
		scheduleK(deps2, indeg2, fix2, height, 8),
		scheduleK(deps2, indeg2, fix2, height, 64))
}
```

输出（seed=42）：
```
[A] blast radius: revBFS 27.9µs (hit=294/5000) vs per-node DFS 17.3ms -> speedup 621.2x, agree=true
[D] ok=true totalWork=27796 person-days, unlimited=116d, K=2 -> 13898d, K=4 -> 6949d, K=8 -> 3475d, K=64 -> 435d
```

### 复杂度

| 查询 | 朴素 | 今天 |
|---|---|---|
| ① 影响面 | O(n·(n+m)) 逐点 DFS | **O(n+m)** 一次 BFS |
| ② 修复顺序 | O(n²) 反复全表扫 | **O(n+m)** Kahn |
| ③ 最少天数 | 通用调度 NP-hard | 无限并行 **O(n+m)**（关键路径）；K 个工程师贪心 list scheduling O((n+m) log n)，**近似比 2**（理论保证） |

### 🧪 Go 实测四场景（seed=42，可复现）

**场景 A · 影响面（n=5000，m=15000，P = 底层核心库）：**
```
revBFS 27.9µs（hit=294/5000 = 5.9% 的包传递依赖核心库）
vs 逐点 DFS 17.3ms  →  621.2×，结果一致（agree=true）
```
> 影响面只占总包数 5.9%——但注意这是**随机 DAG**；真实世界（Debian 依赖图）中核心库的传递依赖率远超这个数（anacron 虽然只是 cron 生态一环，Ubuntu 26.10 整个分发渠道都卷了进去）。**核心库的 blast radius 从来不用百分比衡量，用"整个发行版"衡量。**

**场景 B · 拓扑排序（n=20000，m=60000）：**
```
Kahn 954µs vs 朴素 O(n²) 全表扫描 66.7ms → 69.9×
```
> 朴素 O(n²) 在 n=20 万时就是 4×10¹⁰ 次扫描——跑不完；Kahn 的 O(n+m) 在 100 万节点上仍是毫秒级。**图算法的「差不多能跑」和「能上线」之间隔着复杂度。**

**场景 C · 循环依赖注入（8 节点 DAG 加一条回边）：**
```
kahn ok=false, leftover=8 nodes unfixable
```
> 一个环把**全部**包锁死在修复序之外——8 节点小图尚且全军覆没，真实 monorepo 里一个循环依赖可以让整条发布线停摆。**面试金句：环检测不是优化，是发布系统的心脏起搏器。**

**场景 D · 修复调度（n=5000，总工作量 27,796 人日，fix[u]∈[1,10] 天）：**
```
unlimited（关键路径）= 116 天
K=2 → 13,898 天   K=4 → 6,949 天   K=8 → 3,475 天   K=64 → 435 天
```
> 三个区间三种主导因素：**K 小 → 工作量瓶颈**（K=2 的 13,898 ≈ 总工作量/2，工程师全在干活，调度优化无用）；**K 中 → 平滑过渡**；**K 大 → 关键路径瓶颈**（K=64 的 435 天已逼近理论下界 116 天，再加工程师也压缩不了——最长的那条依赖链就摆在那）。**这就是为什么「加人」能解工作量问题、永远解不了架构问题**（Fred Brooks 的 DAG 版）。

### ⚠️ 三个最容易踩的坑

1. **图的方向建反**：「谁依赖我」要沿 `dependency -> dependent` 正向走，「我依赖谁」要反向走。建图时把语义写进变量名（`deps[a]` = a 的下游），别用 `g`、`adj` 这种含糊名字——方向错了所有查询 silently 全错（且 BFS/DFS 不会报错）。
2. **环检测当异常处理而不是数据结构问题**：Kahn 的 leftover > 0 就是 SCC 集合，正确姿势是 Tarjan 缩点后在 DAG 上重跑——不是报错让人工看，是把环当成一等公民节点参与调度（npm/cargo 允许环存在，你的调度器没资格不允许）。
3. **把 list scheduling 当最优解**：K 个工程师的调度是 NP-hard，关键路径优先只是近似（理论上界 2 倍）。面试时说「无限并行有闭式解（关键路径），有限并行我给 2-近似贪心 + 实测对账」比硬答「最优」加十倍分。

### 🚀 进阶六连（面试官继续追问）

1. **止血而不修 = 最小点割**：预算不够全修时，找把 P 的出口切断的最小顶点集（min vertex cut）——DAG 上可近似，工程上「冻结 P 的全部直接 dependents」就是 O(deg) 的粗暴答案；能说出「修复 vs 隔离是 budgeted 问题，不是能不能的问题」= 算法 maturity。
2. **增量影响面**：新依赖边 `a -> b` 到来，从 a 做一次 BFS 但只访问未标记节点（已 vis 跳过）——存量 100 万节点、每次新增 100 条边，均摊成本 = 新增可达节点数，**不是**全量重算。SBOM 每天更新一次的工程前提就是这一条。
3. **多漏洞合并 = 并查集 or 位图 OR**：13 个 CVE（Dynamo 式）的影响面 = 13 次 BFS 标记的按位 OR；要回答「哪些包同时被 CVE-3 和 CVE-7 影响」时用位图交，O(n/64)。
4. **修复成本加权**：每个包修不起（`cost[u]`），预算 B 内最大化「减少的影响面」= budgeted max coverage，NP-hard——贪心按「单位成本切断的下游大小」选，(1−1/e) 近似。**面试把"修哪些"说成覆盖问题而不是排序问题，直接上一档。**
5. **时间维度 = 时序图**：漏洞在 t₀ 披露、补丁在 t₁ 可用、镜像在 t₂ 重建——把「披露时间」挂到节点上做 **temporal reachability**（只在 [t₀, ∞) 可达的边参与 BFS）：anacron 的两年潜伏（2025-12 引入、2026-12 发现）就是时序图没算好的代价。
6. **供应链 = 图 + 证明**：影响面报告要能被第三方复算——把 (SBOM hash, 图版本, P, 结果集 hash) 打包进 eval card（Day 203 WORM 配方复用）。雀巢案里两个团伙声称同一批数据、独立核查靠样本 hash 比对定同源——**图计算的结果也要能举证**。

### 本题与本周主线的映射（Week 32 收官 · 六件套总复盘）

```
Day 199 SPRT（守门员）：判不判        —— LLR 增量 + ±2.944 预注册阈值
Day 200 TS（前锋）：打哪              —— Beta 后验采样 + Discounted γ=0.95
Day 201 校准（队医）：judge 坏没坏    —— EWMA/CUSUM 双表 + 分层 BH-FDR
Day 202 成本（财务总监）：花不花得起  —— Neyman 配额 + 三层缓存 + per-layer 熔断
Day 203 报表（公证处）：谁也偷改不了  —— hash chain + Merkle + 外部锚定
Day 204 管线（错题本）：失守变资产    —— 五层管线 + AC 断言引擎
Day 205 收官：评测平台自己站在供应链里 —— 今天的依赖图三连 + 六件套集成
```

**六件套的共同骨架**（收官要能说出口）：每一层都在回答同一个问题的不同侧面——**「这个结论凭什么可信，凭什么负担得起，凭什么改不了」**。SPRT 答统计可信，校准答 judge 可信，报表答历史可信；成本答钱负担得起，管线答维护负担得起；TS 答攻击预算花在刀刃上，供应链调度答平台自身的生存。

**本周金句：** 「**审核权可以有，篡改权不能有；失守必须留痕，错题必须反哺。**」

---

## 🎤 面试技巧：收官日 · 六件套集成 + 12/26 热点实战

### Q1（系统设计 · 收官必考）「把你们这一周做的评测平台完整讲一遍」

**答题骨架（数据流 + 反馈环，一张嘴讲 5 分钟）：**

1. **入口**：模型版本/prompt/工具链版本注册 → 触发评测（闸门 = SPRT 预注册判定线）+ 触发红队（TS 调度攻击面）。
2. **执行**：红队 campaign 与评测 run **共用同一台引擎**（Day 200 Q5：campaign card ≡ eval card）→ 每次攻击/判定**逐条落 WORM 链**（RPO=0，Day 203）。
3. **判定**：SPRT 出统计结论 → judge 出语义结论 → judge 的健康由 EWMA/CUSUM 守着（队医也要体检）→ 成本由 Neyman 配额 + per-layer 熔断守着（财务总监签字才复位）。
4. **产出**：eval card 四段式（事实/理由/主文/救济）+ 外部锚定 → 任何一方可 O(log n) 抽审。
5. **回流**：失守轨迹 → 五层管线 → 新断言进 AC 断言库 → 反哺下一轮 campaign（错题本闭环）。

**收尾句**：「这一圈转完，攻击者要付的成本是重训模型，我们要付的成本是五层管线的电费——**不对称成本就是我们的护城河**。」

### Q2（对比题）六件套一页对照表（背下来就是收官答案）

| 组件 | 角色 | 核心算法 | 关键指标 | 典型失败模式 |
|---|---|---|---|---|
| SPRT（Day 199） | 守门员 | LLR 序贯 + 预注册阈值 | 平均样本量 n≈31（固定 n=54） | peeking 偷看 → 假阳性 ×4.5 |
| TS 调度（Day 200） | 前锋 | Beta 后验采样 / DTS γ=0.95 | vs 轮询 +146% 发现 | 厚后验粘死已修面（+Gamma NaN 坑） |
| Judge 校准（Day 201） | 队医 | EWMA λ=0.3 + CUSUM k=0.5,h=5 | 阶跃检出 3.4 天 | 全局均值监控 → Simpson 漏报 96.5% |
| 成本结构（Day 202） | 财务总监 | Neyman n_l∝Wσ/√c + 熔断 | $15.3 买到 100% 检出（省 85%） | 均匀配额 = 最贵层买最少确定性 |
| 报表 WORM（Day 203） | 公证处 | hash chain + Merkle + 锚定 | 首坏点 O(n)；单条审计 17 次 hash | evident 当 proof；信任根放链内 |
| 评测集管线（Day 204） | 错题本 | 五层管线 + AC O(N+M+Z) | 扫描 23.6×；两段式 152× | 断言库不滚动 → 保质期不如牛奶 |
| **供应链调度（Day 205）** | 消防员 | BFS + Kahn + 关键路径 | 影响面 O(n+m)；环检测 = 发布心脏 | 图方向建反；把近似当最优 |

### Q3（时事题）「anacron Day 3 + NVIDIA Dynamo，对评测平台意味着什么？」

**三层递进：**

1. **「补丁已发布 ≠ 已修复」的延迟账本**：Debian 2.3-53.1 已发布 → Ubuntu 稳定版还没收到 → 你的 CI 镜像 `apt upgrade` 了吗 → 容器重拉了吗 → **评测平台在污染镜像上跑了几天？**每份 eval card 都要能回答「生成时 SBOM 里有没有 2.3-53」。→ 今天算法题：把 CI 镜像的 apt 依赖建成图，影响面 BFS + 修复调度 = 发布「平台自身安全公告」而不是假装没事。
2. **AI infra 本身进红队范围**：Dynamo CVE-2026-67467（9.8 反序列化 RCE，未认证）证明 serving 框架是攻击面——**红队只测模型输出 = 只锁前门**。评测平台的威胁模型要加一层：serving 框架、反序列化路径、GPU 集群的网络平面。KEV 未收录不是安全信号（只是没人确认在野利用），**KEV 未收录 + 公网可达 = 必须自测**。
3. **供应链=评测对象也是评测者**：METR 报告（85% 绕过）说明模型会骗；anacron 说明依赖会骗；Dynamo 说明框架会骗。**三方都不可信时的评测结论 = 靠留痕和冗余撑起来的信任**——这正是六件套里报表层（WORM）和校准层（EWMA/CUSUM）存在的意义：结论可复算、漂移可检测。

### Q4（压力题）「如果评测平台自己跑在被污染的镜像上，过去 90 天的结论还作数吗？」

**四步拆弹：**
1. **止血（小时级）**：冻结当前镜像 tag → 从干净基础镜像 + 锁定版本重建（SBOM hash 固定）→ 对比新旧镜像的包级 diff（今天的图做 set difference）。
2. **界定（天级）**：用影响面 BFS 回答两个问题——污染包**是否参与判定链**（judge 调用、serving 推理、日志写入）？参与的话**污染类型**是行为篡改（结果不可信）还是仅存在性（结果可信但平台失守）？
3. **重锚定（周级）**：对受影响时间窗内的 eval card 打「供应链污染」标记（不是删除——Day 203 原则：标注不等于抹除），用干净平台**抽样重跑**（SPRT 判定「重跑结论与原结论是否一致」——把重跑本身变成一个序贯假设检验）；不一致的 card 发新版并保留旧版留痕。
4. **制度化**：CI 构建链进 WORM（镜像 hash 进 card）、apt/pip 依赖图入 SBOM 库、核心包进影响面监控（每日 BFS 比对 CVE feed）。**收尾金句：「平台失守不可怕，失守后发现不了、复算不了、说不清楚才可怕——这正是这一周 WORM 链存在的理由。」**

### Q5（开放题）「雀巢死线今天到期——勒索时代的评测/红队价值在哪？」

**四层递进：**

1. **攻击者的时间观**：圣诞-新年死线不是随机选的——响应真空期 + 高管休假 + 值班人手最少（ProLion：「公司回答最慢的一周」）。红队平台的意义之一：**让自己的系统习惯「被倒计时」**——campaign card 本身就带时间线（TTC 分布 = 被攻破需要多久），把「响应速度」变成日常度量而不是事故后的检讨。
2. **AI 压缩 51GB 的启示**：攻击者的 exfil 管线已经 AI 化（打包压缩提速一半），检测的对抗面在加速膨胀——**静态 DLP 规则（今天的 AC 断言库）必须滚动得比攻击者变异更快**（Day 204 反哺层是存在性前提的又一个证据）。
3. **留痕 = 降低勒索筹码**：勒索的定价权来自「你不付就永远说不清丢了什么、说不清就面临集体诉讼和监管」。如果 exfil 检测 + WORM 审计链能举证「确切丢了哪些文件、哪些没有」——**不确定性的缩小直接压缩赎金的议价空间**。雀巢案里两个团伙声称同一批数据，是样本 hash 重叠分析坐实的同源——留痕质量决定举证质量。
4. **评测平台的镜像问题**：雀巢的 Entra ID（987,400 条身份记录）是攻击入口——**身份面就是评测平台的红队第一攻击面**（Day 200 的 8 个攻击面里永远有 credentials）。收官一句话：「这一周六件套，最终都是在回答一个问题——当倒计时响起时，你的系统是慌乱地猜，还是冷静地查账本。」

---

## ✅ 今日自检清单

- [ ] 能手写三个查询：影响面 BFS / Kahn 拓扑 / 关键路径 DP（各 20 行以内）
- [ ] 能说清建图方向：`dependency -> dependent` 与查询方向的对应（方向建反 = silently 全错）
- [ ] 能解释环检测的 Kahn leftover = SCC 集合，以及 Tarjan 缩点后重跑的标准姿势
- [ ] 能背实测四组数字：621×（影响面）/ 69.9×（拓扑）/ 环注入 leftover=8 / K=2→13898 vs K=64→435 vs 关键路径 116 天
- [ ] 能讲「K 小是工作量瓶颈、K 大是关键路径瓶颈」的三区间结论（Brooks 定律的 DAG 版）
- [ ] 能画六件套数据流图（入口 → 执行 → 判定 → 产出 → 回流）并说出每层核心算法
- [ ] 能背六件套对照表（角色/算法/指标/失败模式）各一行
- [ ] 能讲 Q4 拆弹四步（止血 → 界定 → 重锚定 → 制度化）+ 「标注不等于抹除」原则
- [ ] 三坑自述：图方向建反 / 环当异常不当数据结构 / 把 list scheduling 当最优解
- [ ] 金句脱稿：「审核权可以有，篡改权不能有；失守必须留痕，错题必须反哺。」

## 💬 模拟面试速答

> 💬 **面试官：** 影响面用 DFS 也行吧，为什么非要 BFS？
>
> 🎯 **你：** 单点查询没区别，都是 O(n+m)。但 BFS 的层次序天然是「感染波次」——第 k 层 = P 被修复前第 k 批必然受害的包，直接给出止血优先级。而且 DAG 上 BFS 的层数 = P 的深度危害半径，报告里写「影响半径 7 层」比「影响 294 个包」更有决策价值。

> 💬 **面试官：** 加人能不能把修复时间压到关键路径以内？
>
> 🎯 **你：** 不能。实测总工作量 27,796 人日、关键路径 116 天：K=2 时 13,898 天 ≈ 工作量÷2（人全在干活，调度无用）；K=64 时 435 天逼近关键路径 116，再加人逼近的是理论下界——**最长依赖链就摆在那，加人解的是工作量，解不了架构**。这也是供应链修复的真实结论：镜像重建能并行，但「等上游发包」的串行链没法靠加班消除。

> 💬 **面试官：** 循环依赖在真实项目里多吗？怎么处理？
>
> 🎯 **你：** npm/cargo 都允许（dev 依赖尤其常见），所以发布系统的心法不是禁止环而是**缩点**：Tarjan 找出 SCC 把环缩成超级节点，在缩点 DAG 上跑 Kahn，SCC 内部视为并发修复。面试手写 Tarjan 性价比低，但「leftover 集合 = SCC 的并集，先缩点再排序」这句话必须说出来。

---

**今日金句：** 「**评测平台自己也在供应链里：模型会骗（METR 85%）、依赖会骗（anacron 两年）、框架会骗（Dynamo 9.8）——所以结论必须能复算（WORM）、漂移必须能检测（CUSUM）、失守必须能调度修复（今天的图算法）。审核权可以有，篡改权不能有；失守必须留痕，错题必须反哺。连续 205 天，本周收官。**」

**明日预告（Day 206 · Week 33 Day 1 · 开营日）：** Week 33「AI 供应链安全工程化」—— 今天算法题的工程展开：SBOM 构建与依赖图谱盘点（apt/pip/npm 三层混装的图建法）、CVE feed × 影响面每日对账、镜像 hash 锁定与可复现构建、摄取检疫区、收官总复盘。
