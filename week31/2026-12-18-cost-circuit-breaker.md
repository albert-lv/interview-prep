# Day 197 — LLM 网关成本熔断（按 $ 计量的熔断器 = 预授权账本 + 成本速度熔断 + 分层预算树）

> **Week 31 Day 6 · 周五 2026-12-18 · Week 31「AI 攻防工程化」**

---

## 🔥 今日时事锚点

- **双死线 = 明天**（12/19）：FAR Council（联邦采购条例 AI Clause 截止）+ 富士康 1.1TB 赎金死线——**勒索赎金是终极「失控账单」**，而 runaway agent 是日常版失控账单。今天这道题的每一行代码，防的都是后者；练了六天的响应肌肉，防的是前者
- **Uber 2026 AI 预算 4 个月烧完（OWASP AISVS C9.1 收录）**：Claude Code 铺开后排工程师月 API 支出 $500–$2,000，~5,000 工程师 → **$2.5M–$10M/月**，全年预算 4 月见底，CTO 原话 "back to the drawing board"。这是 per-seat 定价模型在 agent 时代破产的标志性事件——**token 计量下，工具驱动的 token 量单季度可放大一个数量级，per-engineer 限额是唯一的执行点**
- **Google API key 泄露案（CloudSEK，$15,400）**：22 个 Android App 里 32 个暴露的 Google key 被拿去刷 Gemini，**撤销前已烧 $15,400——因为 Google Cloud 账单滞后，检测和执行都被拖慢**。OWASP 的判词一针见血：**「一个对账落后实际用量几小时的支出计数器，是证人，不是熔断器」**（a spend counter that reconciles hours behind real usage is a witness, not a circuit breaker）
- **恶意 LLM Router 实证（arXiv 4/8）**：428 个 AI API router 实测，9 个注入恶意代码、17 个窃取 AWS 凭证、26 个静默注入 tool calls——**一个序列从客户加密钱包抽走 $500,000**。推论：坐在推理路径上的预算执行点本身是高价值目标，成本上限只有在网关二进制、路由配置、出站凭证与 agent runtime 同等级完整性保护下才可信
- **LiteLLM PyPI 供应链投毒（3/24，约 40 分钟）**：CI/CD 里 Trivy 扫描意外把 PyPI 发布 token 泄露给 TeamPCP，`litellm_init.pth` 在每次 Python 启动时执行——**而 LiteLLM 正是 agent 栈里最常用的预算执行点**。结论：如果你的 runaway 熔断器本身是个带后门的 Python 进程、还握着它本该约束的凭证，预算控制不但缺席，而且成了攻击者控制的成本放大器。呼应 Day 196：防御系统自己也要进混沌实验室
- **BAGEN benchmark（arXiv 2606.00198）**：五个前沿 agent、四个环境实测——**能力与预算意识不相关（r=0.35），前沿模型系统性高估剩余预算，SFT+RL 后校准上限仅 47% 区间覆盖**。最强证据：预算执行必须活在 runtime 里，agent 自觉靠不住
- **2026 成本现实**：agents 已占 token 需求 ~79%，单个 agentic 任务消耗是人工查询的 **20–25×**（hyprforge 12/9）；KPMG/WSJ 6/8 调查：**只有 26% 企业能完全看懂自己的 AI 账单**（22% 毫无透明度，靠账单发现用量）；Gartner 预测 AI 网关支出 2026 $251M → 2027 **$429M**（AliceLabs 12/10）——「网关已是安全控制」
- **今天（12/18）新鲜**：**美国务院因安全事件部分关停系统**（modern diplomacy）· Fortune：OpenAI 前员工宣誓作证「Hugging Face 事件前的危险训练 run 没人收到停止备忘」· Axios 12/18「AI 让攻击者比救援跑得更快」——攻击/失控都进入机器速度，预算熔断是把「钱」变成和延迟一样的实时信号的必经之路

---

## 一、今日算法题

### 题目：设计按 $ 计量的成本熔断器（Cost Circuit Breaker）

> 背景：你是 LLM 网关的工程师。网关后面挂着 frontier（$3/$15 每 M tokens）/mid/cheap 三档模型。今天的任务是成本防线，四个硬需求：
> ① **预授权**：请求进来先按最坏情况估算（input tokens + max_output 全价）冻结额度，请求结束按实际消耗结算、多退少补——绝不能等账单；
> ② **成本速度熔断**：滑动窗口监控 $/min 支出速率，超过「计划速度 × k」立即熔断——防 runaway agent 循环把一个月预算烧在几小时里；
> ③ **分层预算树**：org > team > agent > task 四层预算，任一层超额都拒绝，且四层扣减必须**原子**（不能 task 扣了 team 才发现超了）；
> ④ **流式中途断流**：流式响应生成到一半越线，必须能掐断，按已生成部分结算——一个 max_out=200k 的流式请求就是一颗延时引信的燃烧弹。

### Approach：预授权协议（Reservation Protocol）+ 加权滑动窗口 + 分层原子扣减

**核心思想：把「钱」当成一种可计量的资源，复用 Week 31 全套标准件——但计量单位从 tokens/requests 换成美元。**

**① 预授权-结算对账（预扣 worst-case，结算 refund）**——信用卡预授权的账本版：

```
est = input_tokens × price_in + max_output_tokens × price_out   // 最坏情况
 admission:  if room ≥ est → held += est  else → 503
 settlement: held -= est; used += actual                       // finally 语义，必须执行
```

为什么必须预扣而不是事后扣：runaway agent 的第一百个请求发生时，前九十九个的账单还没对账（Google $15,400 案）。**事后扣 = 用昨天的账本管今天的火。**

**② 成本速度熔断 = 按 $ 加权的滑动窗口**：窗口内累计 $ 支出，超过 `计划速度 × k` 即熔断。计划速度 = 预算 ÷ 窗口（日预算 $100 → $0.0694/min，k=10 → 熔断线 $0.694/60s）。与 Day 195 延迟熔断的关键差异：**成本熔断用 latch（人工复位），不是自动 half-open**——超时故障会自愈（对端恢复），烧钱故障不会自愈（钱花了就是花了），半开探针 = 批准继续烧钱。财务控制点必须有人签字。

**③ 分层预算树原子扣减**：请求路径 org→team→agent→task，预授权时**先全链路检查、再全链路扣减**（两段式，Go 单进程内天然原子；分布式用 Redis Lua 把两段塞一个脚本）。任一层 room 不足 → 整树拒绝、零部分扣减。

**④ 流式按 chunk 计费**：每个生成 chunk 带着它的 $ 成本进速度窗口，越线即 `cancel()`——这是 TrueFoundry 2026 生产模式 **mid-stream cancellation**，堵的是「整请求估算预扣 + 放跑全量」的漏洞。

### 代码（Go 可运行）

```go
package main

import (
	"fmt"
	"math/rand"
)

// 价格表：每 1M tokens 美元
type price struct{ in, out float64 }

var priceTable = map[string]price{
	"frontier": {3.0, 15.0},
	"mid":      {0.8, 4.0},
	"cheap":    {0.1, 0.4},
}

// 预授权：最坏情况 = 全部输入 + max_output 全价
func estimateCost(model string, inTok, maxOut int) float64 {
	p := priceTable[model]
	return float64(inTok)*p.in/1e6 + float64(maxOut)*p.out/1e6
}

func actualCost(model string, inTok, outTok int) float64 {
	p := priceTable[model]
	return float64(inTok)*p.in/1e6 + float64(outTok)*p.out/1e6
}

// ---------- 成本速度熔断：滑动窗口（amortized O(1)）+ latch 人工复位 ----------
type velWindow struct {
	winSec  int
	limit   float64
	events  [][2]float64 // {ts, cost}
	sum     float64
	latched bool
}

// add 返回 false = 拒绝（latched 或本次越线熔断）
func (v *velWindow) add(now int64, cost float64) bool {
	if v.latched {
		return false
	}
	v.events = append(v.events, [2]float64{float64(now), cost})
	v.sum += cost
	for len(v.events) > 0 && float64(now)-v.events[0][0] >= float64(v.winSec) {
		v.sum -= v.events[0][1]
		v.events = v.events[1:]
	}
	if v.sum > v.limit {
		v.latched = true // 熔断，等人工复位（财务控制点，不自动半开）
		return false
	}
	return true
}

func (v *velWindow) reset() { v.latched = false; v.sum = 0; v.events = nil }

// ---------- 分层预算节点 ----------
type node struct {
	name   string
	budget float64
	used   float64
	held   float64
}

func (n *node) room() float64 { return n.budget - n.used - n.held }

// 原子预授权：任一层不足则全部拒绝；全部通过才逐层扣 held
func preCharge(path []*node, est float64) bool {
	for _, n := range path {
		if n.room() < est {
			return false
		}
	}
	for _, n := range path {
		n.held += est
	}
	return true
}

// 结算：释放预授权，按实际成本入账（finally 语义）
func settle(path []*node, est, act float64) {
	for _, n := range path {
		n.held -= est
		n.used += act
	}
}

func main() {
	rng := rand.New(rand.NewSource(197))

	// ================= A. 预授权-结算对账 =================
	fmt.Println("=== A. 预授权-结算对账：held 不 finally 释放 = 预算假死 ===")
	est := estimateCost("frontier", 2000, 4000)
	fmt.Printf("单请求最坏估算 = $%.4f (in 2k*$3/M + max_out 4k*$15/M)\n", est)

	naive := &node{name: "naive", budget: 5.0}
	rej := 0
	for i := 0; i < 200; i++ {
		if !preCharge([]*node{naive}, est) {
			rej++
		}
	}
	fmt.Printf("A1 只预扣不结算：200 个请求拒绝 %d 个（held=$%.3f 锁死 $5 预算 → 假拒）\n", rej, naive.held)

	task := &node{name: "task", budget: 5.0}
	acc := 0
	sumEst, sumAct := 0.0, 0.0
	for i := 0; i < 1000; i++ {
		outTok := 800 + int(rng.NormFloat64()*200) // 实际输出 ~ N(800, 200²)
		if outTok < 100 {
			outTok = 100
		}
		act := actualCost("frontier", 2000, outTok)
		if preCharge([]*node{task}, est) {
			acc++
			sumEst += est
			sumAct += act
			settle([]*node{task}, est, act)
		}
	}
	fmt.Printf("A2 预扣+结算：接受 %d/1000，估算总额 $%.1f vs 实结 $%.2f（返还 %.0f%%，%.1f×）\n",
		acc, sumEst, sumAct, 100*(1-sumAct/sumEst), sumEst/sumAct)

	// ================= B. 速度熔断 vs 日预算 vs 账单滞后 =================
	fmt.Println("\n=== B. runaway loop：速度熔断 vs 日预算硬顶 vs 账单滞后 ===")
	dailyBudget := 100.0
	k := 10.0
	limit := dailyBudget / 1440 * k
	fmt.Printf("日预算 $%.0f → 计划速度 $%.4f/min，熔断线 = x%.0f = $%.4f / 60s 窗口\n",
		dailyBudget, dailyBudget/1440, k, limit)
	vw := &velWindow{winSec: 60, limit: limit}
	daily := &node{name: "daily", budget: dailyBudget}
	loopPerSec := 2.0 / 60 // $2/min 的 runaway agent，1 请求/s
	breakerSpent, breakerRej, tripAt := 0.0, 0, -1
	dailySpent := 0.0
	billSpent := 0.0
	for sec := 0; sec < 7200; sec++ {
		if vw.add(int64(sec), loopPerSec) {
			breakerSpent += loopPerSec // 放行才产生真实费用
		} else {
			breakerRej++
			if tripAt < 0 {
				tripAt = sec
				breakerSpent += loopPerSec // 触发熔断的那一发也烧掉了
			}
		}
		if daily.room() >= loopPerSec { // 日预算硬顶对照组（本地权威账本口径）
			daily.held += loopPerSec
			settle([]*node{daily}, loopPerSec, loopPerSec)
			dailySpent += loopPerSec
		}
		billSpent += loopPerSec // 账单滞后对照组：计数器 2h 才对账一次
	}
	fmt.Printf("速度熔断：t=%ds 到场，2h 总支出 $%.2f、拒绝 %d 次（%.1f%%），latch 保持待人工复位\n",
		tripAt, breakerSpent, breakerRej, 100*float64(breakerRej)/7200)
	fmt.Printf("日预算硬顶：%ds 后顶死，总支出 $%.2f\n", int(dailySpent/loopPerSec), dailySpent)
	fmt.Printf("账单滞后 naive：2h 无人知晓，总支出 $%.2f\n", billSpent)
	fmt.Printf("→ 速度熔断损失 = 日预算的 1/%.0f = 账单滞后的 1/%.0f\n",
		dailySpent/breakerSpent, billSpent/breakerSpent)

	// ================= C. 分层预算树原子扣减 =================
	fmt.Println("\n=== C. 分层预算树：原子扣减，最深一层先触底 ===")
	org := &node{name: "org", budget: 10}
	team := &node{name: "team", budget: 3}
	agent := &node{name: "agent", budget: 1}
	taskN := &node{name: "task", budget: 0.5}
	path := []*node{org, team, agent, taskN}
	dump := func(tag string) {
		fmt.Printf("%s org(u=%.2f,h=%.2f) team(u=%.2f,h=%.2f) agent(u=%.2f,h=%.2f) task(u=%.2f,h=%.2f)\n",
			tag, org.used, org.held, team.used, team.held, agent.used, agent.held, taskN.used, taskN.held)
	}
	dump("初始:")
	if preCharge(path, 0.40) {
		settle(path, 0.40, 0.31)
		dump("req1 est$0.40 接受, 实结$0.31:")
	}
	snapH := [4]float64{org.held, team.held, agent.held, taskN.held}
	ok2 := preCharge(path, 0.40)
	fmt.Printf("req2 est$0.40 → 接受? %v（task room=%.2f < 0.40）\n", ok2, taskN.room())
	fmt.Printf("   原子性校验：四层 held 与扣减前完全一致? %v\n",
		snapH[0] == org.held && snapH[1] == team.held && snapH[2] == agent.held && snapH[3] == taskN.held)
	if preCharge(path, 0.15) {
		settle(path, 0.15, 0.12)
		dump("req3 est$0.15 接受:")
	}

	// ================= D. mid-stream cancellation =================
	fmt.Println("\n=== D. mid-stream cancellation：流式按 chunk 计费，越线即断流 ===")
	vw2 := &velWindow{winSec: 60, limit: limit}
	for i := -50; i <= -41; i++ {
		vw2.add(int64(i), 0.03) // 背景流量：窗口内已有 $0.30
	}
	vw2.latched = false
	streamPerSec := 0.10 // ≈133 output tokens/s @ $15/M
	fullCost := estimateCost("frontier", 2000, 200000)
	paid, cancelAt := 0.0, -1
	for sec := 0; sec < 1500; sec++ {
		paid += streamPerSec
		if !vw2.add(int64(sec), streamPerSec) {
			cancelAt = sec
			break
		}
	}
	fmt.Printf("流式请求潜在 $%.2f（max_out 200k）；t=%ds 越线断流，实结 $%.2f（节省 %.0f%%）\n",
		fullCost, cancelAt, paid, 100*(1-paid/fullCost))
	fmt.Printf("   若按整请求估算预扣+放跑 = 单流式请求烧穿 43%% 的 60s 熔断线\n")
}
```

**运行输出（实测，固定种子 197）**：
```
=== A. 预授权-结算对账：held 不 finally 释放 = 预算假死 ===
单请求最坏估算 = $0.0660 (in 2k*$3/M + max_out 4k*$15/M)
A1 只预扣不结算：200 个请求拒绝 125 个（held=$4.950 锁死 $5 预算 → 假拒）
A2 预扣+结算：接受 273/1000，估算总额 $18.0 vs 实结 $4.95（返还 73%，3.6×）

=== B. runaway loop：速度熔断 vs 日预算硬顶 vs 账单滞后 ===
日预算 $100 → 计划速度 $0.0694/min，熔断线 = x10 = $0.6944 / 60s 窗口
速度熔断：t=20s 到场，2h 总支出 $0.70、拒绝 7180 次（99.7%），latch 保持待人工复位
日预算硬顶：2999s 后顶死，总支出 $100.00
账单滞后 naive：2h 无人知晓，总支出 $240.00
→ 速度熔断损失 = 日预算的 1/143 = 账单滞后的 1/343

=== C. 分层预算树：原子扣减，最深一层先触底 ===
初始: org(u=0.00,h=0.00) team(u=0.00,h=0.00) agent(u=0.00,h=0.00) task(u=0.00,h=0.00)
req1 est$0.40 接受, 实结$0.31: org(u=0.31,h=0.00) team(u=0.31,h=0.00) agent(u=0.31,h=0.00) task(u=0.31,h=0.00)
req2 est$0.40 → 接受? false（task room=0.19 < 0.40）
   原子性校验：四层 held 与扣减前完全一致? true
req3 est$0.15 接受: org(u=0.43,h=0.00) team(u=0.43,h=0.00) agent(u=0.43,h=0.00) task(u=0.43,h=0.00)

=== D. mid-stream cancellation：流式按 chunk 计费，越线即断流 ===
流式请求潜在 $3.01（max_out 200k）；t=3s 越线断流，实结 $0.40（节省 87%）
   若按整请求估算预扣+放跑 = 单流式请求烧穿 43% 的 60s 熔断线
```

### 复杂度

- **预授权/结算**：O(L)，L = 预算层级数（一般 3–5 层，常数）；单请求两次遍历路径
- **速度窗口 add**：**amortized O(1)**——每个事件只入队出队一次；内存 O(窗口内事件数)。生产优化：量化为 1s 子桶（60 个计数器）→ 内存 O(window/granularity) 恒定，代价是边界轻微高估（对熔断器来说**高估是安全方向**，和限流器相反）
- **分层原子扣减**：Go 单进程两段式天然原子；多副本网关用 **Redis Lua** 把「全链路 check + 全链路 debit」塞一个脚本（EVAL 原子执行），或按租户 key 分区单 writer
- **流式 chunk 计费**：每 chunk O(1)，与生成速度无关；断流是 O(1) 取消上下文

### 面试三坑

1. **事后扣费（post-pay）直接用实际成本入账**：runaway loop 的第一分钟就能烧穿——Provider 账单滞后几小时（Google $15,400 案 = 撤销前账单还没反应过来）。**必须预扣 worst-case**：est = input + max_output 全价。坑中坑：预扣了但**忘了结算返还**（场景 A1：只扣不还，125/200 假拒，held $4.95 把 $5 预算锁死）——`settle` 必须是 finally 语义，context 取消/超时/ panic 都要执行（Go `defer`，Java `try-finally`，别写在正常返回路径上）。
2. **把 Provider 账单当预算计数器**：「我们盯着 GCP 控制台的花费图表」= 盯着行车记录仪抓超速。账单滞后 = 证人不是警察，**本地权威账本 + 每小时对账**（对账发现差异 → 告警审计，但不参与准入决策）。同理：「每日花费仪表盘」对 agent 负载来说太慢——hyprforge 原话：「a loop can burn a month's budget in hours」。
3. **成本熔断做成自动 half-open**：延迟熔断自愈（对端恢复了），烧钱故障不自愈（钱花了就是花了），半开探针 = 批准继续烧钱。**成本熔断 = latch，人工签字复位**。场景 B 实测：latch 保持 2 小时零通过（99.7% 拒绝），复位后才恢复——这正是财务控制点该有的样子。反过来说，latch 的运维成本决定了**熔断线要配告警 + runbook**，否则就是另一种 DoS（把自己锁死）。

### 进阶六连

1. **mid-stream cancellation（TrueFoundry 2026 生产模式）**：场景 D 实测——流式响应按 chunk 进速度窗口，t=3s 越线断流，$0.40 止损 vs 放跑全量 $3.01（87%）。堵住的是「整请求估算预扣 + 放跑全量」的漏洞：**预扣是按 max_output 上限冻结的，但一个真生成 200k tokens 的流式请求会在窗口内持续滴血**。MLflow / agentgateway 早期版本缺这个 = 单个流式请求可烧穿预算，TrueFoundry 把它补成行业标配。面试说出「非流式预扣就够、流式必须 chunk 级熔断」= 落地经验。
2. **tokens-per-task-completion 比率（Runyard 的 spend-rate breaker 输入）**：烧钱信号不只是 $/min——**完成一个任务消耗的 token 数突然翻倍 = agent 在 looping/hallucinating**（反复重读上下文、重复调用同一工具）。Runyard 三层预算（swarm 总额 / per-agent cap / per-task 天花板）+ 两种熔断：失败率熔断（成功率跌破阈值停 agent）+ **支出速率熔断（tokens-per-task-completion 突刺即停）**。这把「成本熔断」从网关层推广到 orchestration 层。
3. **BAGEN benchmark：模型当不了自己的会计**：前沿模型自报预算校准上限 47%、能力与预算意识 r=0.35——「让 agent 自己数着点花」在 2026 年的证据下不成立。**预算执行必须在 runtime/网关层，agent 自觉是 nice-to-have 不是 control**。system prompt 里写「请节约 token」= 许愿。
4. **分层预算树的设计原则 = 「谁能为超支签字」**：层级不按系统分层，按**财务责任分层**（org 预算 = CFO 签字，task 预算 = 调用方签名）。每层超额后的三选一策略要分开配：**硬拒（503）/ 降级链（frontier→mid→cheap→语义缓存→503，TrueFoundry 声明式 fallback chain）/ 排队到下一窗口**。场景 C 演示的粒度陷阱：task 层 $0.5 预算 + est $0.4 的大请求 → 第二层就饿死，合理做法是小请求（est $0.15）仍能通行 + 大请求引导走降级链，而不是一刀切 503。
5. **分布式原子扣减的工程解法**：多副本网关同时 preCharge 同一 team 预算 → check-then-act 竞态（两副本都看到 room=$0.5 同时扣 $0.4 → 超支 $0.3）。三条路：① Redis Lua 单脚本 check+debit（最常用）；② 按预算 key 分区 + 单 writer（ actor 模型，每预算一个 goroutine 串行处理）；③ **预留额度分批领取**（团队一次领 $5 额度到本地，花完再领 = 分布式系统中的 claim-based 预算，类比分布式锁的 token 机制）。面试说①+③的组合 = 有大规模经验。
6. **熔断器自身的信任根（LiteLLM 投毒案的教训）**：预算执行点坐在推理路径上 = 高价值目标（恶意 router 抽走 $500k；LiteLLM 后门 40 分钟 300 万下载/日的覆盖面）。**网关二进制、路由配置、出站凭证必须与 agent runtime 同等级保护**（CI/CD 凭证隔离、发布 artifact 签名、SBOM）。呼应 Day 196 混沌工程：对成本熔断器自己做故障注入——计数器 Redis 闪断时是 fail-open 还是 fail-closed？**成本防线必须 fail-closed（拒绝），可用性防线才允许 fail-open**——这是两个方向的默认策略，混了就是洞。

---

## 二、工程映射

### 账单是证人，熔断器是警察

本周四件标准件 + 混沌验证之后，今天补上最后一块：**按 $ 计量的实时防线**。Week 31 的完整闭环——BF 闸门（认不认识你）→ 画像（你多活跃）→ 限流（你多快）→ 熔断（我病了别打我）→ 混沌（盔甲扛不扛揍）→ **成本熔断（烧钱有没有闸）**。

| 防线 | 计量单位 | 响应速度 | 2026 现实锚点 |
|---|---|---|---|
| 花费仪表盘 | $ / 天 | T+1 天 | 「first sign of a runaway agent is the invoice」（CData/FinOps） |
| 预算告警 | $ / 阈值 | 分钟级（若幸运） | $76,000 GCP 账单 = 告警发到位但没人挡 |
| **成本熔断（本题）** | **$ / 秒** | **秒级（20s 到场实测）** | Runyard / TrueFoundry / OWASP C9.1 正在标准化 |

三个数字记住这张表的分量：**Uber 4 个月烧完全年 AI 预算**（$2.5M–$10M/月，per-seat 定价模型在 token 计量下破产）；**Google key 泄露案 $15,400**（账单滞后 = 检测和执行双拖慢）；**KPMG：仅 26% 企业能完全理解自己的 AI 成本**（半数「控制非常有限」、22% 靠账单发现用量）。**可见性地板是约束**——大多数组织连实时成本信号都没有，熔断器无从谈起。这也是 AI 网关市场 $251M→$429M 的驱动力：网关从路由工具变成「安全控制 + 财务控制」的双控制面。

**速度对称性**：Axios 今天（12/18）的标题「AI 让攻击者比救援跑得更快」——攻击/失控都进入机器速度（ARTEX 侦察 <3h、runaway loop 烧预算是分钟级），防守的每个信号（流量、延迟、**成本**）都必须实时化。成本信号的独特性：它是**唯一同时被 CFO 和 SRE 关心的安全指标**，熔断成本 = 把财务语言接进机器的反射弧。

**明天双死线的隐喻**：富士康 12/19 赎金死线 = 攻击者替你按下的「人类速度成本熔断」（不给钱就撕票）；FAR Council 12/19 = 合规侧的成本控制（政府 AI 采购必须有预算护栏）。**代码防 runaway 的 agent，肌肉记忆防 ransomware**——前者是今天的题，后者是这六天每天 20:42 练出来的。

---

## 三、面试技巧

### Q1 系统设计：「设计 LLM 网关的成本控制系统」30 分钟五层骨架

**五澄清**：模型价格表谁维护（多 provider 多模型动态定价）‖ 预算粒度（per-user/per-agent/per-task）‖ 流式占比（chunk 级计费是硬需求）‖ 账单对账周期（provider 滞后多久）‖ 超额策略（拒/降级/排队三选一的默认）

**五层**：
1. **定价/估算层**：provider 价格表本地缓存（每日对账更新，Grafana 人工复核）+ 请求级 worst-case 估算（input + max_output 全价，cached tokens 单独计价）；流式响应注册 chunk 回调
2. **账本层**：本地权威 ledger（内存 + WAL），预授权-结算-返还三段状态机；`settle` 挂 finally/defer；单请求生命周期 held 曲线可观测
3. **分层预算层**：org→team→agent→task 预算树，Redis Lua 原子 check+debit；每层独立 room + 独立超额策略（硬拒/降级链/排队）
4. **速度熔断层**：滑动窗口 $/min vs 计划速度 ×k（k=5–10）；**latch 人工复位** + 熔断即通知（Slack/PagerDuty webhook）；tokens-per-task-completion 比率作为第二熔断信号
5. **对账/审计层**：provider 账单每小时对账（差异 >2% 告警）；预扣 vs 实结差异分布进报表（估算器偏差大 → 调 max_tokens 默认）；预算执行点自身的供应链保护（artifact 签名 + CI 凭证隔离）

**金句收尾**：「这套系统的哲学：预算不是月底的忏悔，是纳秒的准入。账本是权威，账单是对账的。」

### Q2 对比题：「预扣（pre-charge）vs 事后扣费（post-pay），账单滞后到底怎么治」

一张表 + 一个判词：

| 维度 | 事后扣费 | 预授权-结算 |
|---|---|---|
| 准入依据 | 昨天的账单 | 本地权威 ledger |
| runaway 响应 | 滞后窗口内全量烧穿（$15,400） | 首请求即冻结 worst-case |
| 实现复杂度 | 低（对账就行） | 高（状态机 + finally + 对账） |
| 适用场景 | 内部低风险工具 | 任何 agent/流式/多租户 |

判词背下来：**「A spend counter that reconciles hours behind real usage is a witness, not a circuit breaker」**（OWASP AISVS C9.1 对 Google key 案的定性）。补一刀：本地 ledger 也要防「乐观超发」——两个并发请求同时看到 room=$0.5 各扣 $0.4 → Lua 原子化或单 writer。

### Q3 时事题：「Uber 4 个月烧完全年 AI 预算，你的成本防线在哪几层兜」

三层递进（数据全在锚点区）：
1. **定价模型失效层**：per-seat 授权在 token 计量下破产（Uber：agentic 使用者的 token 量是非使用者的 20–25×）→ per-engineer / per-agent 网关预算是唯一执行点（Anthropic 6/15 Agent SDK 计费改革 = 官方承认了这一点，订阅内「无限」假设作废）
2. **速度错配层**：年度/季度预算 vs 分钟级烧钱速度 → **速度熔断是主防线**（日预算只是兜底）；26% 可见性 + 每日仪表盘 = 「first sign is the invoice」的企业版
3. **agent 行为层**：BAGEN 证明模型不会自觉 → 运行时执行；tokens-per-task-completion 突刺 = looping 信号（Runyard 双熔断：失败率 + 支出速率）；**降本不等于限流——降级链让预算内体验最大化**（frontier→mid→cheap→缓存，TrueFoundry 声明式 fallback）

### Q4 压力题：「CEO 的 demo agent 不能被你的熔断器挡，业务第一」

标准拆招（隔离 > 豁免 > 审计）：
1. **不争论，给隔离**：CEO agent 走独立预算池（org 层单独节点 + 更高 k 值），熔断线按池子独立配——「不挡」≠「无限」，CEO 的循环一样会烧钱，只是烧自己的池子
2. **降级链保命**：触线先降便宜模型（demo 质量 mid 也够用）、再语义缓存、真不行才 503 + 自动通知——「您的 agent 已切换到经济模式」比「503」好听十倍
3. **熔断是 latch 不是 ban**：人工复位按钮就在 CEO 手里（或他指定的工程师），但复位动作本身 = 审计事件（谁、何时、为什么放行超支 = 财务签字）——**把「绕过控制」变成「承担责任的显式动作」**
4. **给对价**：要免熔断可以，换限额上限（hard cap 天花板依然存在，只是 k 放宽 + 告警延迟缩短）——「不限速，但安全气囊永远在」

### Q5 开放题：「cost per token 下降 2.17×，为什么账单反而涨了（2026 现实）」

四层归因（这是 token 经济学面试高频）：
1. **需求弹性吞噬降价**：Jevons paradox——单价降 → 用例爆（agents 占 79% token 需求，单任务 20–25×）→ 总账单 = 单价 × 量，量的增速跑赢价的降速
2. **上下文复利的隐形税**：agent 每步重读全部历史上下文（context re-reading multiplier），任务复杂度超线性增长 → **优化点在 prompt 工程（摘要/截断/缓存命中）不在选便宜模型**——hyprforge 的救援三件套：per-run token 硬顶 + 步数 cap + 缓存纪律
3. **计量盲区**：cached tokens 通常打折 50–90%，但 cache-busting 的 prompt 结构（动态时间戳进 system prompt）会打掉全部缓存命中 → 对账层要能按 cached vs uncached 拆账
4. **组织盲区**：KPMG 26%——大多数公司连成本归集都做不到（token → feature → customer 的归因链断裂），谈何优化。**成本熔断的前提是成本可见性**——OTel GenAI 语义约定（gen_ai.usage.*）是 2026 的最低标准

### 模拟面试速答五连

- **Q：为什么成本熔断 latch，延迟熔断 half-open？** → 超时故障自愈（对端恢复），烧钱故障不自愈（钱花了就是花了）；半开探针 = 批准继续烧钱。财务控制点必须有人签字——latch 的复位动作本身就是审计事件。
- **Q：预扣估多了把预算锁死怎么办？** → settle 必须 finally 语义（defer）；估算上限用 max_tokens 钳制；估算器偏差进报表持续校准（场景 A：返还 73% 说明 max_out=4000 的默认对典型流量高估 3.6×，该把默认降到 2000 + 让调用方显式申请大额）。held 峰值 = 并发 × 单请求估算，可控。
- **Q：多副本网关怎么保证四层原子扣减？** → Redis Lua 把全链路 check+debit 塞一个 EVAL（原子）；或按预算 key 分区单 writer；大规模用 claim-based（团队分批领额度到本地，花完再领，摊薄协调成本）。绝对禁止「先查内存再异步写 Redis」。
- **Q：速度窗口开多大、k 取多少？** → 窗口覆盖「一个正常任务的最长执行时长」（60s–15min 常见，流式任务取短窗 + chunk 级）；k=5–10（太低误熔断正常任务，太高 runaway 烧太多——实测场景 B：k=10 时 runaway 只烧 $0.70，k=100 时烧 $7 才断，线性 trade-off）。
- **Q：预算到顶能不能只限速不拒绝？** → 看预算语义：**rate 预算（速度）可以限速软着陆，quota 预算（存量）必须拒或降级**——这正是 Day 194 的 rate vs quota 之别在 $ 空间的版本。存量预算软限速 = 把明天的钱今天花，月末照样爆。

---

## 四、金句

> **账单是证人，熔断器是警察：证人事后在庭审上描述纵火过程，警察在点火后 20 秒到场。Uber 四个月烧完全年预算、Google 的 $15,400 在账单滞后里无声燃烧、BAGEN 证明模型连自己的预算都数不清——2026 年的教训只有一句：按 $ 计量的防线必须是纳秒级准入决策，不能是 T+1 的忏悔。预扣最坏情况、结算必返还、熔断必人工复位、流式必能掐断、执行点自身必须有信任根。明天富士康的赎金死线提醒我们：失控的账单有两种，runaway agent 烧出来的可以用今天的代码防住，ransomware 点着的只能靠这六天练出的响应肌肉。**

---

## 五、今日自检清单（10 项）

1. [ ] 预授权三段状态默写：est = input×price_in + max_out×price_out → held += est → settle: held -= est, used += actual（finally 语义）
2. [ ] 实测数字背 4：A1 只扣不结 125/200 假拒（held $4.95 锁死 $5）/ A2 返还 73%（3.6×）/ B 熔断 t=20s 烧 $0.70 vs 日预算 $100（143×）vs 账单滞后 $240（343×）/ D 流式 t=3s 断流 $0.40 vs $3.01（省 87%）
3. [ ] 成本熔断 latch vs 延迟熔断 half-open 的本质差异（自愈性）+ 复位 = 审计事件
4. [ ] 分层原子扣减两段式（先全查后全扣）+ 分布式三解法（Lua / 单 writer / claim-based）
5. [ ] 三坑自述：post-pay 账单滞后（$15,400）/ 不结算返还 held 假死 / 账单当计数器 = 证人不是警察
6. [ ] 进阶背 3：mid-stream cancellation（chunk 级熔断堵流式漏洞）/ tokens-per-task-completion（Runyard 第二信号）/ BAGEN 47%（模型自觉不可信 → runtime 执行）
7. [ ] 预算树设计原则：按财务责任分层 + 每层三策略（硬拒/降级链/排队）；粒度陷阱（task $0.5 + est $0.4 饿死 → 降级链救场）
8. [ ] Q1 五层骨架脱稿 + Q4 CEO 拆招四步（独立池 → 降级链 → latch=签字 → 天花板不换）
9. [ ] 时事锚点背 3：Uber $2.5M–$10M/月 4 个月烧完 / Google key $15,400 账单滞后 / LiteLLM 投毒 40min = 熔断器自身信任根 / 26% 企业看懂 AI 账单（KPMG）
10. [ ] 金句脱稿：「账单是证人，熔断器是警察」+ 「预算不是月底的忏悔，是纳秒的准入」

---

## 六、明日预告

**Day 198（Week 31 Day 7）周六 2026-12-19** —— **Week 31「AI 攻防工程化」收官**：
- 本周全部防线串讲：BF 闸门（Day 192）→ 流式画像（Day 193）→ 配额限流（Day 194）→ 熔断自适应（Day 195）→ 混沌验证（Day 196）→ 成本熔断（Day 197）= 一张「机器速度防御全景图」+ 混合模拟面试六站串讲
- **收官日恰逢双死线**：FAR Council 12/19 截止 + 富士康 12/19 赎金死线（= 本周每天的倒计时终于归零，勒索响应实战 = 收官案例）
- 前瞻：Week 32 主题投票（候选：AI 网关工程化深水区 / Agent 评测与红队规模化 / 推理成本优化实战第二季）
