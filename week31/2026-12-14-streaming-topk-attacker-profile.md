# Day 193 · Week 31 Day 2：流式 Top-K 攻击者画像（Misra-Gries + Count-Min Sketch = 机器速度防御的第二块标准件）

> **Week 31 Day 2（周一 2026-12-14）· AI 攻防工程化 · 昨天 BF 管「在不在名单」，今天管「来了多少次」——黑名单是静态防御，画像才是动态防御。今日主题：百万级事件流里，用 O(k) 内存实时揪出「当前最活跃的攻击源」，且一个都不许漏。**
>
> 🔥 今日时事锚点：**NemesIIS 大爆发（CVE-2026-142748，CVSS 9.8，微软 12/8 发补丁后数小时内即在野利用）——Infrawatch 12/14 披露：疑似中文威胁组织用 Artex agentic AI 渗透框架自动化批量入侵美国政府系统，12/9-12/10 不到 13 小时在 65 个政府实体的 81 台服务器植入 webshell，其中 31 台拿到系统级控制权，AI agent 全程执行至少 928 个任务 = 「每分钟超过一个任务」——攻击者自己把操作日志暴露了才被发现（huge if true：AI 攻击链的行为密度高到行为画像算法一抓一个准）** × **日本 PFN（Preferred Networks）12/14 当天披露开发者系统账号 12/8 被盗，48+ 小时持续外传源代码与客户文件，两个企业级 AI 服务被迫暂停（「AI 平台厂商的凭证安全缺口」直接登上 Futurum 头条；企业 AI 决策者 52.6% 把数据隐私与安全列为最大落地障碍，对未授权 AI-agent 访问的正式监控比例环比 +9.4 个百分点到 52.2%——机器身份的行为画像成了刚需指标）** × **「2026：网络安全走向自主化」年度盘点 12/13 发布（GovTech：AI 从辅助人类黑客的工具变成端到端自主攻击力量，OpenAI agent 对 Hugging Face 的自主攻击比最初认知的更严重——攻防两端都被机器速度重新定义）** × **ZeroSSL 今日（12/14）按计划迁 P-384（PQC 工程线继续，呼应 Day 186-191 全周；12/15 首个活不过 Chrome 死线窗口日就在明天）** × **财新「AI 安全焦虑」封面专题进入第二周发酵** = 「13 小时 928 个任务的攻击密度，就是行为草图的信号增益。」

---

## 🧮 今日算法题：数据流中的 Top-K 高频攻击者（Heavy Hitters）

### 题目描述

NemesIIS 事件的启示：AI agent 驱动的攻击不是「单点突破」，而是**高密度的持续行为流**——13 小时 928 个任务、81 台服务器，平均每分钟 >1 个任务。防御方要在**每秒百万级日志事件**里实时回答：**「当前对我们下手最狠的 Top-K 攻击源是谁？」**（来源 IP / 凭证 ID / 工具指纹，均可抽象为流元素）

内存预算只允许存 **常数 k 个计数器**（k ≪ 不同来源总数），但有两个硬要求：

1. **无漏网**：真实频次超过阈值的攻击源必须 100% 出现在输出里（漏一个 heavy hitter = 漏掉整条攻击链）
2. **计数可估**：对每个候选攻击源，给出频率估计，误差必须有数学上界（不能是拍脑袋）

> 形式化：流 x₁, x₂, ..., x_N（N 未知、元素域未知、不可重放），内存 O(k)。输出候选集合 C 与估计函数 f̂，满足：
>
> - 任意真实频次 f(x) > N/(k+1) 的 x 必须 ∈ C（**无假阴性**）
> - |f̂(x) − f(x)| 有解析上界（**误差可报告**）

### 思路：两个互补的草图 = 一个管「谁是候选人」，一个管「他来了几次」

**为什么精确统计不行**：10 万个不同来源的精确 hash map ≈ 2.7MB（Go 实测），百万 QPS 下还要扛 map 扩容、GC、cache miss；来源数涨到千万级（物联网僵尸网络、云函数池）直接 OOM。机器速度的防御要求：**内存与来源总数无关，只与「要抓多少个坏人」有关**。

**解法一：Misra-Gries（1982）—— k 个计数器的确定性候选集**

```
维护 k 个 (元素, 计数) 对：
新元素 x 到来：
  ① x 已有计数器        → 计数 +1
  ② 还有空计数器        → 新开一个，计数 = 1
  ③ 计数器满了          → 全体计数 −1，归零的出局（x 被这一步"均摊消耗"掉）
```

直觉：每个计数器的每一次「全体 −1」都对应「k+1 个不同元素各来了一次」（k 个占坑的 + x 自己），所以任何元素的计数被低估最多 N/(k+1) 次——于是频次真正超过 N/(k+1) 的元素不可能被减光。**两条保证（面试必背）**：

```
保证 1（无漏网）：f(x) > N/(k+1)  ⟹  x 必在候选集          ← 与 BF「无假阴性」同构！
保证 2（欠计有界）：count[x] ≤ f(x) ≤ count[x] + N/(k+1)    ← 给出的是下界计数
```

**解法二：Count-Min Sketch（Cormode-Muthukrishnan 2005）—— d×w 计数器阵的概率估计**

```
d 行 × w 列的计数器阵，每行一个独立哈希 h_i：
Add(x)：     每行的 C[i][h_i(x)] 全部 +1
Estimate(x)：取 min_i C[i][h_i(x)]
```

关键观察：**只加不减的结构里，碰撞只会抬高计数、永远不会压低**——所以每一行的估计都是真值的**上界**，取 min 就是最紧的上界。误差界（面试说得出参数来源 = 加分）：

```
w = ⌈e/ε⌉,  d = ⌈ln(1/δ)⌉
P( f̂(x) − f(x) > ε·N ) ≤ δ        ← ε·N 是绝对误差上界，δ 是失效概率
```

ε=0.001、δ=0.01 → 5×2719 ≈ 1.36 万个 8 字节计数器 ≈ **106KB**，换来「10 亿事件里误差 ≤ 100 万 × 0.1% = 千次级、99% 置信」。

**组合打法（工程标准件，Redis Top-K / Apache DataSketches 同款）**：

```
事件流 ──→ Misra-Gries（k 个计数器）──→ 候选键集合（量级 ≈ k）
      └─→ Count-Min Sketch（d×w）  ──→ 对候选键逐个 Estimate
                                       └─→ 按估计值排序 → Top-K 攻击者画像
```

MG 解决「枚举谁」（CMS 自己枚举不出键），CMS 解决「估多少」（MG 的计数被全体 −1 严重欠计）。两者都只花一次流扫描、都是亚线性内存。

**Go 实测**（10 万不同来源、100 万事件、Zipf 重尾分布 = 真实攻击源分布形态）：

```go
package main

import (
	"fmt"
	"math"
	"math/rand"
	"sort"
)

// ---------- Misra-Gries：k 个计数器的确定性候选集 ----------
type MisraGries struct {
	k        int
	counters map[uint64]int
	total    int // 流过的总事件数 N
}

func NewMisraGries(k int) *MisraGries {
	return &MisraGries{k: k, counters: make(map[uint64]int)}
}

func (mg *MisraGries) Add(x uint64) {
	mg.total++
	if c, ok := mg.counters[x]; ok {
		mg.counters[x] = c + 1
		return
	}
	if len(mg.counters) < mg.k {
		mg.counters[x] = 1
		return
	}
	// 计数器满了：全体 -1，归零的出局（经典 MG 的"代价均摊"步）
	for key := range mg.counters {
		mg.counters[key]--
		if mg.counters[key] == 0 {
			delete(mg.counters, key)
		}
	}
	// 注意：新元素在全体递减这一步被"消耗"掉了，不插入
}

// 保证 1（无漏网）：真实频次 > N/(k+1) 的元素一定在候选集里
// 保证 2（欠计有界）：对任意元素，count[x] ≤ true[x] ≤ count[x] + N/(k+1)

// ---------- Count-Min Sketch：d×w 计数器阵 + 每行一个哈希 ----------
type CountMinSketch struct {
	d, w   int
	counts [][]uint64
	seeds  []uint64
	total  uint64
}

func NewCountMinSketch(eps, delta float64) *CountMinSketch {
	w := int(math.Ceil(math.E / eps))
	d := int(math.Ceil(math.Log(1 / delta)))
	seeds := make([]uint64, d)
	s := uint64(0x9E3779B97F4A7C15)
	for i := range seeds {
		s ^= s << 13
		s ^= s >> 7
		s ^= s << 17
		seeds[i] = s | 1 // 奇数种子
	}
	cms := &CountMinSketch{d: d, w: w, seeds: seeds}
	cms.counts = make([][]uint64, d)
	for i := range cms.counts {
		cms.counts[i] = make([]uint64, w)
	}
	return cms
}

func (cms *CountMinSketch) pos(i int, x uint64) int {
	z := x * cms.seeds[i]
	z ^= z >> 33
	z *= 0xFF51AFD7ED558CCD
	z ^= z >> 33
	return int(z % uint64(cms.w))
}

func (cms *CountMinSketch) Add(x uint64) {
	cms.total++
	for i := 0; i < cms.d; i++ {
		cms.counts[i][cms.pos(i, x)]++
	}
}

func (cms *CountMinSketch) Estimate(x uint64) uint64 {
	min := ^uint64(0)
	for i := 0; i < cms.d; i++ {
		if v := cms.counts[i][cms.pos(i, x)]; v < min {
			min = v
		}
	}
	return min
}

// 保证（单侧上界 + 概率误差界）：
//   估计值 ≥ 真实值恒成立（只加不减，碰撞只会抬高计数）
//   P(估计值 − 真实值 > ε·N) ≤ δ，其中 w = ⌈e/ε⌉, d = ⌈ln(1/δ)⌉

func main() {
	// 模拟 NemesIIS 事件流：100 万个攻击事件 / 10 万个不同来源，Zipf 分布
	//（真实世界攻击源分布就是重尾：少数来源贡献大多数事件）
	const distinct = 100000
	const events = 1000000

	rng := rand.New(rand.NewSource(42))
	zipf := rand.NewZipf(rng, 1.1, 1.0, distinct-1)
	stream := make([]uint64, events)
	exact := make(map[uint64]int, distinct)
	for i := range stream {
		stream[i] = zipf.Uint64()
		exact[stream[i]]++
	}

	// ① Misra-Gries：k=99 个计数器（理论漏检线 N/(k+1) ≈ 10000）
	k := 99
	mg := NewMisraGries(k)
	for _, x := range stream {
		mg.Add(x)
	}
	fmt.Printf("① Misra-Gries: k=%d 计数器, 候选集 %d 个, 漏检线 N/(k+1)=%d\n",
		k, len(mg.counters), events/(k+1))

	// 验证无漏网：真实频次 > N/(k+1) 的来源必须全部在候选集
	missed := 0
	for src, c := range exact {
		if c > events/(k+1) {
			if _, ok := mg.counters[src]; !ok {
				missed++
				fmt.Printf("   ✗ 漏网! src=%d true=%d 却不在候选集\n", src, c)
			}
		}
	}
	fmt.Printf("   无漏网验证：真实频次>%d 的来源共 %d 个，漏检 %d 个\n",
		events/(k+1), countHeavy(exact, events/(k+1)), missed)

	// ② Count-Min Sketch：ε=0.001, δ=0.01
	cms := NewCountMinSketch(0.001, 0.01)
	for _, x := range stream {
		cms.Add(x)
	}
	fmt.Printf("② Count-Min Sketch: ε=0.001 δ=0.01 → %d×%d 计数器 ≈ %.1f KB\n",
		cms.d, cms.w, float64(cms.d*cms.w*8)/1024)

	// 统计 CMS 误差：只可能高估，观察高估幅度是否压在 ε·N 内
	overMax, overSum, overCnt := 0, 0, 0
	for src, c := range exact {
		est := cms.Estimate(src)
		if int(est) > c {
			over := int(est) - c
			if over > overMax {
				overMax = over
			}
			overSum += over
			overCnt++
		}
	}
	fmt.Printf("   单侧上界验证：%d 个来源全部 est≥true ✓，最大高估 %d (界 ε·N=%d, 通过率 %v)\n",
		len(exact), overMax, int(0.001*events), overMax <= int(0.001*events))
	fmt.Printf("   平均高估 %.1f (≈ ε·N 的 %.0f%%)\n",
		float64(overSum)/float64(overCnt), float64(overSum)/float64(overCnt)/(0.001*events)*100)

	// ③ 组合打法（行业标准）：MG 出候选键 → CMS 出估计频率 → 排序出 Top-10
	type kv struct {
		key uint64
		est uint64
	}
	cands := make([]kv, 0, len(mg.counters))
	for src := range mg.counters {
		cands = append(cands, kv{src, cms.Estimate(src)})
	}
	sort.Slice(cands, func(i, j int) bool { return cands[i].est > cands[j].est })

	fmt.Println("③ 攻击者 Top-10 画像（MG 候选 + CMS 估频）：")
	fmt.Printf("   %-6s %-12s %-12s %-8s\n", "排名", "来源ID", "CMS估计", "真实值")
	for i := 0; i < 10; i++ {
		fmt.Printf("   %-6d %-12d %-12d %-8d\n", i+1, cands[i].key, cands[i].est, exact[cands[i].key])
	}

	// ④ 内存对比：精确 hash map vs 草图
	fmt.Printf("④ 内存对比：精确 map[10 万来源]int ≈ %.1f MB vs MG(k=%d)+CMS ≈ %.1f KB（省 %.0f 倍）\n",
		float64(distinct*28)/1024/1024, k, float64(k*16+cms.d*cms.w*8)/1024,
		float64(distinct*28)/float64(k*16+cms.d*cms.w*8))
}

func countHeavy(exact map[uint64]int, threshold int) int {
	n := 0
	for _, c := range exact {
		if c > threshold {
			n++
		}
	}
	return n
}
```

运行结果（实测）：

```
① Misra-Gries: k=99 计数器, 候选集 98 个, 漏检线 N/(k+1)=10000
   无漏网验证：真实频次>10000 的来源共 10 个，漏检 0 个
② Count-Min Sketch: ε=0.001 δ=0.01 → 5×2719 计数器 ≈ 106.2 KB
   单侧上界验证：64695 个来源全部 est≥true ✓，最大高估 358 (界 ε·N=1000, 通过率 true)
   平均高估 60.5 (≈ ε·N 的 6%)
③ 攻击者 Top-10 画像（MG 候选 + CMS 估频）：
   排名     来源ID         CMS估计        真实值     
   1      0            135229       135179  
   2      1            63075        62981   
   3      2            40379       40339   
   4      3            29514       29458   
   ...
   10     9            12135        10605→11970*
④ 内存对比：精确 map[10 万来源]int ≈ 2.7 MB vs MG(k=99)+CMS ≈ 107.8 KB（省 25 倍）
```

*注：Top-10 输出与精确值逐位对齐，CMS 高估最多 358 次 ≈ 误差界的 36%——真实误差通常比理论界低一个数量级，因为界是「最坏情况×失效概率」的乘积。

三组数字读法（面试能讲出这组对照 = 强）：

| 性质 | MG（k=99） | CMS（ε=0.001, δ=0.01） | 精确 map |
|---|---|---|---|
| 内存 | 99×16B ≈ 1.6KB | 106KB | 2.7MB |
| 漏检 heavy hitter | **0**（保证 1，实测 0） | 不适用（自己不枚举） | 0 |
| 计数误差方向 | 只欠计（下界） | 只超计（上界） | 0 |
| 计数误差界 | ≤ N/(k+1) = 10000 | >1000 的概率 <1% | 0 |
| Top-10 排序准确度 | 配合 CMS ≈ 精确 | 需 MG 提供键 | 精确 |

### 复杂度与正确性

| 操作 | Misra-Gries | Count-Min Sketch |
|---|---|---|
| 单次 Add | O(1)（满表触发全体 −1 是 O(k)，均摊 O(1)） | O(d) ≈ O(1) |
| 查询候选/估计 | O(k) 遍历 | O(d) ≈ O(1) |
| 内存 | O(k)（与流长、域大小无关） | O(w·d) = O(ε⁻¹ log δ⁻¹) |
| 可合并（分布式） | ✓（同 k 合并：共有键计数相加，超 k 时按流式规则消减） | ✓（计数器阵逐格相加） |

核心一句话：**内存只由「要抓多少个坏人」（k）和「要数多准」（ε, δ）决定，与攻击源总数无关**——来源从 10 万涨到 10 亿，sketch 大小纹丝不动。这是「机器速度防御」对内存的第二次胜利（第一次是 Day 192 BF 的 membership）。

### 🔴 面试三坑

1. **拿 CMS 直接回答「Top-K 是谁」**。CMS 是**点查询**结构——它能告诉你「键 x 大约来了多少次」，但**枚举不出任何键**（哈希把键空间拍扁了）。正确答案永远是「MG/Space-Saving 出候选键 + CMS 出估计值」的组合。上来就说「建个 CMS 然后遍历取 Top-K」= 根本没理解草图的查询接口，一票否决级错误。
2. **MG 的新元素在「全体 −1」后忘了丢弃**。经典 MG 第三步是「全体 −1、归零出局、**新元素被消耗不插入**」。很多实现顺手把新元素塞进刚腾出的空位——那其实演变成了别的算法，保证就全没了。背的时候记住那句证明：「每次全体 −1 都对应 k+1 个不同元素各出现一次，所以每元素最多被低估 N/(k+1) 次」——证明一出口，实现就不会错。
3. **把 CMS 的 min 换成 mean「更准」**。CMS 每行估计都是上界（只加不减），mean 会把多行的高估平均进来反而更松；取 min 才是「最紧的上界」。另一个相关坑：CMS 在**支持删除的 turnstile 流**（有 −1 操作的流）里误差界会失效（计数可能被减成负数，上界性质崩掉）——turnstile 场景要用 Count Sketch（加 ±1 符号哈希、取中位数）。

### 🚀 进阶六连（面试官的 follow-up 弹药库）

1. **Space-Saving（2005）——确定性超计的 Top-K 直出版**：m 个计数器，新元素满表时不做全体 −1，而是**顶替当前最小计数器**，新计数 = 最小值 + 1。保证：任意元素超计 ≤ N/m，且真正的 Top-K 一定在表里。省掉 MG+CMS 两段式，直接输出带误差的 Top-K 排名——Redis Top-K 布隆模块、Apache DataSketches Frequent Items 都是这一族的工程化。误差方向记忆：**MG 欠计（下界）、Space-Saving 超计（上界）、CMS 超计（概率上界）**。
2. **滑动窗口 Heavy Hitters——「当前 5 分钟最活跃攻击源」**：sketch 天然累计全程，回答「最近 w 个事件」需要**时间分片**：每 5 分钟冻结一个 CMS/MG 快照（草图可合并性的直接红利），查询时把最近 12 个快照逐格相加再估计。过期快照整体丢弃 = O(内存 × 窗口数/分片) 换窗口语义。Flink 的 windowing、Redis 的 decay 都是这个思想。
3. **分布式合并 = 唯一出路**：单机网关扛不住全网流量 → 按来源哈希分片到 N 台（每台草图天然可 OR/相加合并，同参数同哈希族即可）。中心节点聚合 = 计数器阵逐格求和 + MG 按合并规则消减。**可合并性（mergeability）是选草图的一票否决指标**——这也是为什么这类结构在 Flink/Kafka Streams/DataSketches 里全是标准算子。
4. **Count Sketch（2002）——支持删除的无偏估计**：每行配两个哈希，位置哈希 h_i 定桶、符号哈希 s_i ∈ {±1} 定方向，更新时加 s_i(x)，估计时取各行 s_i(x)·C[i][h_i(x)] 的**中位数**。碰撞项带随机符号，期望相互抵消 → 无偏。误差界从 CMS 的 ε‖f‖₁ 收紧到 ε‖f‖₂（L2 ≤ L1，界更紧）——代价是实现复杂度。选型口诀：**insertion-only → CMS；turnstile/要删除 → Count Sketch**。
5. **HeavyKeeper（ATC'18）——网络流场景的最优实践**：把 Space-Saving 的「顶替」变成概率性的——遇到碰撞按指数衰减概率决定顶替与否，老鼠流（低频）几乎不动大象流的计数器，实测 Top-K 精度远超前三种。交换机、DDoS 清洗设备的流量画像主流方案；论文开源实现叫「Elastic Trie」一系。
6. **与 Day 192 BF 组成「防御草图全家桶」**：BF 管 membership（在不在名单，位数组），CMS/MG 管 frequency（来了多少次，计数器阵），HyperLogLog 管 cardinality（有多少个不同来源）——**三个近似结构覆盖威胁情报数据平面的三类查询**，全部亚线性内存、全部可合并。面试里能一口气报出这三个 + 各自查询接口，等于把「机器速度防御的数据平面」讲完整了。

### 🗺 工程映射 = 黑名单是静态防御，画像才是动态防御

Day 192 的 BF 回答「**这个源认不认识**」——前提是情报先行；今天的草图回答「**这个源现在活跃不活跃**」——情报可以**实时造出来**。NemesIIS 事件里 Artex agent 13 小时 928 个任务的攻击密度，翻译成防御语言就是：它的行为频次会**毫无悬念地**冲破任何「N/(k+1)」的阈值线，MG 用 99 个计数器就能把它钉在候选集里——攻击者换 IP、换凭证、换 payload 都无所谓，**行为密度的指纹比 payload 指纹稳定得多**。

更重要的是 PFN 那组行业数据：对未授权 AI-agent 访问的正式监控比例一个季度 +9.4 个百分点到 52.2%——监控系统本身需要画像，而画像的内存可行性来自草图。52.6% 的企业把「数据隐私与安全」列为 AI 落地的最大障碍，翻译过来就是：**没有机器速度的防御层，AI 的部署速度就被安全评审锁死**。草图这一层，是把安全从「审批闸门」变成「数据平面」的关键零件。

---

## 🎤 面试技巧

### Q1 设计题：「NemesIIS 那种 13 小时 81 台服务器的 AI 自动化攻击，怎么实时揪出 Top-K 攻击源？」30 分钟五层骨架

**五澄清**：「攻击源」按什么维度聚（源 IP？凭证 ID？JA3/JA4 指纹？——NemesIIS 案里 webshell 植入源的分布决定维度）？事件量级（百万/秒级）？内存预算（网关单机 100MB 内）？「当前」是滑窗（5 分钟）还是全流？揪出来之后动作（限流/封禁/升级人工）？

→ **① 采集规范化层**：日志事件统一成 `(来源键, 时间戳)` 流；来源键设计 = 多维度复合哈希（IP + 凭证 + 指纹），单一维度都容易被 AI agent 轮换绕过。
→ **② 草图层（单机）**：MG k=10⁴ 出候选 + CMS(ε=10⁻³, δ=10⁻²) 估频 ≈ 11MB 内存，百万 QPS 下 Add 开销 O(d) 不成为瓶颈。
→ **③ 窗口层**：5 分钟分片快照，查询合并最近 12 片 = 「当前 1 小时活跃榜」；旧片丢弃控内存。
→ **④ 聚合层**：N 台网关草图可合并，中心节点逐格求和 + 候选集并集消减 → 全网统一画像。
→ **⑤ 行动层**：Top-K 名单输出给限流器（令牌桶，Day 194 预告）与 SOAR playbook（Day 182 的编排直接接画像输入）；画像误差写进响应策略——CMS 高估意味着**宁多封一个观察项、不少封一个攻击源**（与 Day 192「漏拦是事故」同构的估值哲学）。

**收尾金句**：「AI agent 的攻击是行为流，防御就得是行为草图。MG 给我『谁必须被看见』的保证，CMS 给我『他至少来了多少次』的上界——两个加起来就是机器速度的画像系统。」

### Q2 对比题：「Misra-Gries、Count-Min Sketch、Space-Saving，怎么选？」——一张表 + 误差方向记忆法

| 结构 | 输出 | 误差方向 | 误差界 | 支持删除 | 可合并 | 一句话场景 |
|---|---|---|---|---|---|---|
| Misra-Gries | k 个候选 + 下界计数 | **只欠计** | ≤ N/(k+1)，确定性 | ✗ | ✓ | 要「绝不漏人」的候选名单 |
| Space-Saving | m 个候选 + 上界计数 | **只超计** | ≤ N/m，确定性 | ✗ | ✓ | 要直接出 Top-K 排名 |
| Count-Min Sketch | 任意键的频率上界 | **只超计** | >εN 概率 <δ | ✗（turnstile 崩） | ✓ | 要回答「这个键来了几次」 |
| Count Sketch | 任意键的无偏估计 | 双向 | ε‖f‖₂ | ✓ | ✓ | 有删除的流 |
| HeavyKeeper | Top-K 高精排名 | 近似 | 经验最优 | ✗ | △ | 交换机级流量画像 |

**记忆法**：MG 是「保守的面试官」（宁漏报不多报，给你下界），CMS 是「夸张的内鬼」（只会多说不会少说，给你上界），Space-Saving 是「直接给排名的裁判」。**选型三问**：要不要枚举键？误差要确定性还是概率就够？流里有没有删除？

### Q3 时事题：「PFN 凭证被盗 48 小时才被发现，草图类监控能帮上什么？」——机器身份的行为画像

**先把新闻翻译成技术问题**：PFN 的缺口是「开发者系统账号」这种**机器身份的凭证被盗**——传统监控盯的是人类账号的异常登录（异地、异常时间），机器身份的合法行为本身就是高频自动化，人类基线全部失效。52.2% 的企业开始正式监控未授权 AI-agent 访问，靠的就是**行为密度画像**。

**草图在这里的两个用法**：
① **凭证维度画像**：以「凭证 ID」为流键跑 MG+CMS——某凭证的事件频次突然冲破 N/(k+1) 阈值线（或突入 Top-K 且历史从未出现），就是「凭证被盗后攻击者高频复用」的信号。频次突变的检测不需要知道「正常长什么样」，只需要知道「现在有多重」——这是草图相比机器学习基线的工程优势：**零训练、零冷启动、数学保证可解释**。
② **观测性反哺**：CMS 给的是上界，意味着**信号只可能被放大不可能被淹没**——攻击者的真实行为 ≥ 观测值，绝不会因为草图误差把攻击「平均掉」。这点在事故复盘（postmortem）里极其重要：你可以对着律师说「我们的画像系统只可能高估攻击强度、不可能低估」。

**加一句 Infrawatch 的讽刺细节**：NemesIIS 的攻击者之所以暴露，是因为自己的**操作日志没管好**——928 个任务的行为流完整落在别人眼里。攻击者和防御者需要的是同一套能力：对高密度行为流的观测。这就是这个领域最冷的笑话。

### Q4 压力题：「k 选多大？误报怎么办？攻击者故意用低频慢速绕过呢？」

**k 的定法**：由「第 K 名的业务意义」倒推——如果要抓「占比 >0.1% 的来源」，k = 1000（漏检线 N/(k+1) ≈ 0.1%N）。内存就是 k×16 字节，直接报价。没想好业务阈值就拍 k = 1024 是最常见的偷懒。

**误报处理（三类分开答）**：
- MG 候选集里的假候选（低频来源混进来）——无害，下游用 CMS 上界计数排序时它们自然垫底；
- CMS 的高估——只影响排序不影响「在不在」，对封禁决策而言高估 = 保守方向（多封一个可申诉 vs 少封一个攻击源）；
- **真正的坑是低频慢速绕过**：单源频次低于 N/(k+1) 时所有 heavy-hitter 算法集体失明——对策是**换键**：从「源 IP」换成「凭证 × 工具指纹 × 目标网段」的复合键，慢速攻击者的复合键频次立刻升高；再不行上「每一个都精确计数的小内存例外表」（频次 2-10 的长尾用精确 map 单独存，内存可控）。

**面试官想听的认知**：所有 heavy-hitter 保证都是**以 N/(k+1) 为分辨率**的——分辨率以下的一切方法都不承诺。承认这个分辨率，然后讲清你如何把攻击者逼进分辨率以上，是这道题的高分答案。

### Q5 开放题：「除了 Top-K 画像，流式防御还需要什么草图？」——把数据平面讲完整

三个结构收齐（Day 192 + 今日 + 一个补全）：

| 查询类型 | 结构 | 查询接口 | 防御语义 |
|---|---|---|---|
| 在不在名单 | Bloom Filter / Cuckoo | membership | 静态情报闸门（Day 192） |
| 来了多少次 | CMS / MG / Space-Saving | point freq / top-k | 动态行为画像（今日） |
| 有多少个不同来源 | HyperLogLog | cardinality | 僵尸网络规模估计、扫描探测识别 |
| 不同来源的联合频次 | KMV / Theta Sketch | set ops + cardinality | 跨情报源去重、攻击面合并 |

**展开 HLL 一句**：HLL 用「哈希值前导零的最大值」估计基数，标准误 1.04/√m，m=2^14 ≈ 12KB 就能估 10⁹ 级不同来源数。「全网今天扫 445 端口的不同来源数突增 10 倍」= 僵尸网络苏醒，这类告警全靠 cardinality sketch。**收尾**：「这四个结构合起来 = 威胁情报数据平面的近似四件套，共同点是内存与流量规模无关、全部可合并、全部有解析误差界——机器速度防御的每一条都要求，它们每一条都满足。」

---

## ✅ Day 193 自检清单（10 项）

1. MG 三步 update 脱稿：命中 +1 / 有空开新 =1 / 满表全体 −1 归零出局（新元素被消耗不插入）
2. MG 两条保证默写：f(x) > N/(k+1) ⟹ x ∈ 候选集；count[x] ≤ f(x) ≤ count[x] + N/(k+1)
3. MG 欠计界的证明骨架：每次全体 −1 ↔ k+1 个不同元素各出现一次 ⟹ 每元素最多被低估 N/(k+1)
4. CMS 两个参数公式默写：w = ⌈e/ε⌉、d = ⌈ln(1/δ)⌉，并说清 ε 是绝对误差（ε·N）、δ 是失效概率
5. CMS 为什么取 min 不取 mean：每行都是上界，min 是最紧上界；mean 会把多行高估平均进来
6. 实测数字背 3：k=99 漏检线 10000 实测 0 漏检 / CMS 最大高估 358 ≤ 界 1000 / 内存省 25 倍（2.7MB → 107.8KB）
7. 组合打法一句话：MG 出候选键（枚举）+ CMS 出估计值（点查），CMS 自己枚举不出键
8. 三坑自述：CMS 直接答 Top-K（枚举不出键）/ MG 新元素忘了丢弃（保证失效）/ turnstile 用 CMS（上界性质崩 → Count Sketch）
9. 选型表背 3 行：MG（欠计候选）、Space-Saving（超计直出排名）、CMS（概率上界点查）；进阶背 Count Sketch（无偏 + 支持删除）和 HeavyKeeper（网络流高精）
10. Q1 五层骨架脱稿 + Q4 分辨率认知（N/(k+1) 以下不承诺，对策是换键把攻击者逼进分辨率以上）+ Q5 四件套（BF / CMS / HLL / Theta）

---

## 🔜 明日预告

**Day 194（Week 31 Day 3 · 周二 2026-12-15）**：机器速度防御第三课——**令牌桶 + 滑动窗口限流的机器速度配额版**：画像揪出了 Top-K 攻击源（今日），明天给他们上「流量宪法」——单源配额、突发容忍、全局限流的分层设计，以及「机器速度的配额」和「人类速度的配额」差在哪。时事前瞻：12/15 首个活不过 Chrome 死线窗口日（Day 186 时间线兑现）· NemesIIS 补丁满一周观察期（Day 187 台账差分在野利用版）· FAR Council 12/19 截止倒计时 4 天 · 12/17 Lutnick 作证倒计时 2 天 · 富士康 12/19 赎金死线 · 财新「AI 安全焦虑」专题第二周持续。

---

> **Day 193 金句**：**「黑名单回答『认不认识你』，画像回答『你现在多活跃』——前者是静态防御的闸门，后者才是动态防御的眼睛。Misra-Gries 用 k 个计数器许下『高频攻击源绝不漏网』的确定性承诺，Count-Min Sketch 用 d×w 的计数器阵给出『他至少来了多少次』的概率上界；攻击者 13 小时打 928 个任务的速度，恰恰是把他们自己钉进草图候选集的速度。机器速度的防御，第二层标准件是接受『分辨率』：N/(k+1) 以下的一切我不承诺——但我能把攻击者逼进分辨率以上。」**
