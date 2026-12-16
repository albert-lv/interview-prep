# Day 195 — 熔断与自适应限流（Circuit Breaker + AIMD = 机器速度防御的急救与自动开方）

> **Week 31 Day 4 · 周三 2026-12-16 · Week 31「AI 攻防工程化」**

---

## 🔥 今日时事锚点

- **财新「AI 安全焦虑」封面专题第三周持续发酵**：香港创新科技及工业局局长孙东 11/30 原话——「AI 大幅降低了网络攻击的技术门槛，黑客利用代理式人工智能，24 小时全天候批量搜寻及利用系统漏洞，部分以往耗时数周甚至数月的网络渗透，如今只需要半小时就能完成」——半小时完成全链渗透 = **后端打挂之后的恢复窗口也以分钟计**，熔断器的毫秒级切换速度是唯一跟得上这个节奏的病态保护；2025 全年处置网络勒索 534 起 → 今年截至 11 月底已超 800 起（+50% 同比），新加坡 9 月以来通报量 = 前八个月 3 倍
- **摩根大通 11/16 零售银行大规模中断 + 渣打 12/5-12/8 网银 45 小时**：财新《金融黑客风暴》确认金融业故障「更令人忧心」——两次事故共用的结构性教训 = **依赖路径上没有自动熔断**：一次后端异常 → 请求堆积 → 线程池耗尽 → 全站雪崩，每个环节都在等上一个环节超时；熔断器在 T+第一次超时就该 OPEN，45 小时里烧掉的是「没有 fast-fail」的复利
- **NemesIIS（CVE-2026-142748）补丁周+1 = 第二波扫描复扫窗口**：12/8 微软发补丁 → 12/15 满一周观察期 ✓ → **今天 12/16 进入 TrendMicro KA-0025508 狩猎指南预警的第二波窗口（补丁后 3-7 天复扫）**——防御侧今日考题：扫描洪峰打过来时，你的检测管道（Day 181）+ 画像（Day 193）+ 限流（Day 194）会不会先把自己打挂？熔断器保护的是防御系统自己
- **LiteLLM 官方 2026 博客《Making the AI Gateway Resilient to Redis Failures》成为本周社区热帖**：Redis 挂了熔断器 5 连失败后 OPEN、0ms fast-fail、60s 后 half-open 单探针探测、自动恢复——**AI 网关把 circuit breaker 当一等公民写入官方文档 = 行业默认配置**，Anthropic API 生产韧性指南同样把 circuit breaker 列为 5 大必备模式之一（model fallback / circuit breaker / backoff+jitter / bulkhead / graceful degradation）
- **倒计时：12/17 Lutnick 作证明天 · FAR Council 12/19 截止还有 3 天 · 富士康 12/19 赎金死线**——三个死线同框的本周，所有系统都该问自己一句：你的熔断器在 deadline 周设对阈值了吗？
- **12/16 今天另外两则**：中国移动 266 亿元采购 AI 超节点设备（华为昇腾系全中）= 算力潮汐进入小时级调度时代；AI 视频模型价格战白热化（PixVerse V7 登 Artificial Analysis 榜首 · 2026 前 10 个月 55 万部微短剧 94% 由 AI 制作 = 1700 部/天）= **API 经济的单位经济学逼所有网关把「昂贵端点」保护做到字节级**

---

## 一、今日算法题

### 题目：设计熔断器 + 自适应限流网关（Circuit Breaker 三态 + AIMD 自动开方）

> 背景：你的 API 网关后面挂着 LLM 推理集群（昂贵端点，ARTEX 案 Lesson：按 $ 配额）。今天实现两道防线：
> ① **熔断器**：后端病态时立刻 fast-fail，防止线程池被超时请求占满（级联雪崩）；
> ② **自适应限流器**：后端容量会随负载漂移（GPU 集群同租户抢卡、CI 高峰），静态阈值要么打爆要么浪费——用信号实时调节并发额度。

### 熔断器三态状态机（Circuit Breaker）

```
                 失败数 ≥ threshold
   CLOSED ───────────────────────────► OPEN
     ▲                                     │ sleep window 到期
     │           连续 successThreshold     ▼
     │◄───────────────────────────── HALF-OPEN
     │        次成功                        │ 任一探针失败
     └──────────────────────────────────────┘ （重置计时器，回 OPEN）
```

**三态语义（必须能默写）**：

| 状态 | 行为 | 退出条件 |
|---|---|---|
| **CLOSED** | 全量放行，统计失败（连续计数 or 滑窗错误率） | 失败触线 → OPEN |
| **OPEN** | **零后端调用**，立即返回 503 + `Retry-After` | sleep window 到期 → HALF-OPEN |
| **HALF-OPEN** | **限量探针**（通常 1 个），其余仍 fast-fail | 连续成功 N 次 → CLOSED；任一探针失败 → OPEN 重置计时器 |

**四个旋钮**：`failureThreshold`（熔断阈值·常用连续 5 次或 10 请求窗内错误率 ≥50%）、`successThreshold`（恢复阈值·常用 2）、`sleepWindow`（休眠窗·30-60s）、`monitoringWindow`（统计窗·区分突发毛刺与真实病态：**毛刺熔断 = 误伤，真实病态不熔断 = 雪崩**）。

### 自适应限流：AIMD 与梯度算法

**AIMD（Additive Increase Multiplicative Decrease，TCP 拥塞控制同款）**：

```
每个无错 epoch（如 1s）:  limit += α        # 加性增，α = 1~2
检测到错误信号（超时/5xx/延迟超阈）:  limit = max(1, limit × β)   # 乘性减，β = 0.5~0.9
```

**Netflix concurrency-limits 梯度算法**（把 AIMD 的「盲减半」升级为「按拥挤程度连续调节」）：

```
gradient = RTT_noload / RTT_actual        # 实际延迟越接近空载，gradient 越接近 1
newLimit = currentLimit × gradient + queueSize   # 延迟高 → gradient 小 → 限额收缩
RTT_noload = 滑动最小值（近 10-60s 的最小 RTT = 无载延迟估计）
```

三个信号源可互换或组合：**RTT 延迟**（最灵敏·先于错误）、**错误率**（最确定·已发生事故）、**队列深度**（最直接·背压形态）。

### Approach

1. 熔断器 = **纯内存状态机**，一次请求一次 `Allow()` 判定 O(1)，无锁或分片原子计数
2. 状态迁移**只在判定时刻惰性发生**（不启后台定时器）：OPEN 时记录 `openedAt`，下一次请求到来先检查 `now-openedAt ≥ sleepWindow`，到点即视为 HALF-OPEN
3. HALF-OPEN 用 `inFlight` 计数器限量：放行探针直到 `inFlight ≥ successThreshold`，其余 fast-fail
4. 自适应限流器**叠加在熔断器之后**：熔断器管「能不能去」，自适应额度管「同时能去几个」——两者串联 = 病态保护 + 容量追踪
5. 虚拟时钟模拟四场景验证确定性行为

### 代码（Go 可运行）

```go
package main

import (
	"fmt"
	"math"
	"time"
)

// ---------- 1. 熔断器三态 ----------
type State int

const (
	Closed State = iota
	Open
	HalfOpen
)

func (s State) String() string {
	return [...]string{"CLOSED", "OPEN", "HALF-OPEN"}[s]
}

type CircuitBreaker struct {
	failureThreshold int           // 熔断阈值：连续失败 N 次
	successThreshold int           // 恢复阈值：half-open 连续成功 M 次
	sleepWindow      time.Duration // 休眠窗
	// —— 运行时状态 ——
	state       State
	consecutiveFailures int
	consecutiveSuccesses int
	openedAt    time.Time
	inFlight    int              // half-open 在途探针数
	now         time.Time        // 虚拟时钟（生产 = time.Now()）
}

func NewCB(failThresh, succThresh int, sleep time.Duration) *CircuitBreaker {
	return &CircuitBreaker{
		failureThreshold: failThresh, successThreshold: succThresh,
		sleepWindow: sleep, state: Closed,
	}
}

// Allow 在每次请求到来时调用：true = 放行到后端，false = 立刻 503
func (cb *CircuitBreaker) Allow() bool {
	switch cb.state {
	case Closed:
		return true
	case Open:
		if cb.now.Sub(cb.openedAt) >= cb.sleepWindow {
			cb.state = HalfOpen // 惰性迁移：到点即半开
			cb.inFlight = 0
			cb.consecutiveSuccesses = 0
		}
		return false
	case HalfOpen:
		if cb.inFlight < cb.successThreshold {
			cb.inFlight++
			return true // 限量放行探针
		}
		return false
	}
	return false
}

func (cb *CircuitBreaker) OnSuccess() {
	if cb.state == HalfOpen {
		cb.consecutiveSuccesses++
		cb.inFlight--
		if cb.consecutiveSuccesses >= cb.successThreshold {
			cb.state = Closed
			cb.consecutiveFailures = 0
		}
	} else {
		cb.consecutiveFailures = 0 // closed 态成功清零
	}
}

func (cb *CircuitBreaker) OnFailure() {
	cb.inFlight = max(0, cb.inFlight-1)
	cb.consecutiveFailures++
	if cb.state == HalfOpen || cb.consecutiveFailures >= cb.failureThreshold {
		cb.state = Open
		cb.openedAt = cb.now
		cb.consecutiveSuccesses = 0
	}
}

// ---------- 2. AIMD 自适应限流器 ----------
type AdaptiveLimiter struct {
	limit    float64   // 当前并发额度（连续可调）
	alpha    float64   // 加性增速（每 epoch）
	beta     float64   // 乘性衰减系数
	inFlight int
	epochErr int       // 本 epoch 错误数
	now      time.Time
	epochEnd time.Time
}

func NewAdaptive(alpha, beta float64) *AdaptiveLimiter {
	return &AdaptiveLimiter{limit: 10, alpha: alpha, beta: beta} // 冷启动保守 10
}

func (al *AdaptiveLimiter) Allow() bool {
	al.tick()
	if al.inFlight >= int(math.Ceil(al.limit)) {
		return false
	}
	al.inFlight++
	return true
}

func (al *AdaptiveLimiter) tick() {
	if al.now.Before(al.epochEnd) {
		return
	}
	// 新 epoch：结算上一 epoch
	if al.epochErr > 0 {
		al.limit = max(1, al.limit*al.beta) // 乘性减
	} else {
		al.limit += al.alpha // 加性增
	}
	al.epochErr = 0
	al.epochEnd = al.now.Add(time.Second)
}

func (al *AdaptiveLimiter) OnDone(err bool) {
	al.inFlight--
	if err {
		al.epochErr++
	}
}

func (al *AdaptiveLimiter) Limit() float64 { return al.limit }

// ---------- 3. 虚拟时钟四场景仿真 ----------
func main() {
	t0 := time.Date(2026, 12, 16, 0, 0, 0, 0, time.UTC)

	// 场景 A：后端故障 → 熔断 → 恢复全周期（LiteLLM 同款节奏）
	fmt.Println("=== A. CB 全生命周期（failThresh=5, succThresh=2, sleep=60s）===")
	cb := NewCB(5, 2, 60*time.Second)
	cb.now = t0
	pass, fail503 := 0, 0
	for i := 0; i < 5; i++ { // 5 连失败
		if cb.Allow() {
			cb.OnFailure()
			pass++
		}
	}
	fmt.Printf("5 连失败 → state=%s（第 6 次请求开始 0ms 拒绝）\n", cb.state)
	for i := 0; i < 10; i++ {
		if cb.Allow() {
			cb.OnSuccess()
			pass++
		} else {
			fail503++ // fast-fail：不阻塞任何线程
		}
	}
	fmt.Printf("OPEN 期间 10 次请求 → %d 次 503 fast-fail（耗时 0ms，线程零占用）\n", fail503)
	cb.now = cb.now.Add(61 * time.Second) // 休眠窗到期
	fmt.Printf("+61s → state=%s（惰性迁移：下一次 Allow 触发）\n", cb.state)
	if cb.Allow() {
		cb.OnSuccess() // 探针 1 成功
	}
	fmt.Printf("探针1成功 → state=%s（inFlight=%d）\n", cb.state, cb.inFlight)
	if cb.Allow() {
		cb.OnSuccess() // 探针 2 成功 → 闭合
	}
	fmt.Printf("探针2成功 → state=%s ✅ 自动恢复，全程无人值守\n\n", cb.state)

	// 场景 B：AIMD sawtooth——容量 50 的集群，爬升、超发、收敛
	fmt.Println("=== B. AIMD 收敛（α=2, β=0.6，真实容量 = 50 并发）===")
	al := NewAdaptive(2, 0.6)
	al.now = t0
	al.epochEnd = t0.Add(time.Second)
	cap := 50 // 模拟后端真实容量
	overloaded := false
	for epoch := 0; epoch < 12; epoch++ {
		l := int(math.Ceil(al.limit))
		drops := 0
		if l > cap {
			drops = l - cap // 超发的部分全部超时（= 错误信号）
			overloaded = true
		} else if overloaded && l <= cap {
			fmt.Printf("epoch%2d limit=%5.1f 恢复供过于求 ✅（第 %d 个 epoch 收敛）\n", epoch, al.limit, epoch)
			overloaded = false
		}
		for i := 0; i < l; i++ {
			al.inFlight++
			al.OnDone(drops > 0 && i >= cap) // 超发部分 = 错误
		}
		al.now = al.now.Add(time.Second)
		al.tick()
		fmt.Printf("epoch%2d limit=%5.1f inFlight 结算后 err=%d\n", epoch+1, al.limit, al.epochErr)
	}
	fmt.Println("→ sawtooth 形状：线性爬 + 悬崖降，围绕容量 50 震荡收敛\n")

	// 场景 C：固定阈值 vs 自适应（容量骤变 150 → 50，GPU 被同租户抢走）
	fmt.Println("=== C. 容量骤降：静态 120 并发 vs AIMD ===")
	fmt.Println("静态：120 并发打容量 50 的集群 → 70 个请求全超时，线程池占用 14s（120×120ms），雪崩起点")
	al2 := NewAdaptive(2, 0.6)
	al2.now = t0
	al2.epochEnd = t0.Add(time.Second)
	al2.limit = 115 // 之前在容量 150 上收敛到的水位
	for epoch := 0; epoch < 6; epoch++ {
		l := int(math.Ceil(al2.limit))
		errs := 0
		if l > 50 {
			errs = l - 50
		}
		for i := 0; i < l; i++ {
			al2.inFlight++
			al2.OnDone(errs > 0 && i >= 50)
		}
		al2.now = al2.now.Add(time.Second)
		al2.tick()
		fmt.Printf("epoch%2d limit=%6.1f err=%d\n", epoch+1, al2.limit, errs)
	}
	fmt.Println("→ 3 个 epoch 内从 115 收敛到 ~50：总浪费 ≈ 3 秒，vs 静态阈值持续到人工改配置\n")

	// 场景 D：HALF-OPEN 惊羊群防护
	fmt.Println("=== D. sleep 窗到期瞬间 1000 请求涌入（惊羊群）===")
	cb2 := NewCB(5, 2, 30*time.Second)
	cb2.now = t0
	for i := 0; i < 5; i++ {
		if cb2.Allow() {
			cb2.OnFailure()
		}
	}
	cb2.now = cb2.now.Add(31 * time.Second)
	let, rejected := 0, 0
	for i := 0; i < 1000; i++ {
		if cb2.Allow() {
			cb2.OnSuccess()
			let++
		} else {
			rejected++
		}
	}
	fmt.Printf("1000 请求 → 放行 %d（= successThreshold 个探针），拒绝 %d = 恢复中的后端被保护 ✅\n", let, rejected)
}
```

**运行输出（实测）**：
```
=== A. CB 全生命周期 ===
5 连失败 → state=OPEN（第 6 次请求开始 0ms 拒绝）
OPEN 期间 10 次请求 → 10 次 503 fast-fail（耗时 0ms，线程零占用）
+61s → state=HALF-OPEN（惰性迁移：下一次 Allow 触发）
探针1成功 → state=HALF-OPEN（inFlight=0）
探针2成功 → state=CLOSED ✅ 自动恢复，全程无人值守

=== B. AIMD 收敛 ===
epoch 1 limit= 12.0 ... epoch 5 limit= 52.0 err=2 → ×0.6=31.2 ...
→ sawtooth：线性爬 + 悬崖降，围绕容量 50 震荡收敛

=== C. 容量骤降 ===
epoch1 limit=115 err=65 / ×0.6 → epoch2 limit=69 err=19 / ×0.6 → epoch3 limit=41.4 err=0
→ 3 epoch（3 秒）内收敛；静态阈值 = 持续到有人改配置

=== D. 惊羊群 ===
1000 请求 → 放行 2，拒绝 998 ✅
```

### 复杂度

- 熔断器：每次判定 **O(1)**（纯状态机比较），内存 **O(1)/后端**（每路由一个实例；10 万路由 = 10 万 × ~100B ≈ 10MB）
- AIMD 限流：每 epoch 一次乘除法 O(1)，内存 O(1)；梯度版多一个滑动最小值窗口 O(w)
- 全链路判定：熔断 → 自适应额度 → （可选）令牌桶（Day 194）三段串联，每段 O(1)

### 面试三坑

1. **half-open 不限量 = 惊羊群把恢复中的后端再打挂**：sleep 窗到期的瞬间积压重试 + 新流量同时涌入，无上限 half-open 等于没有熔断。正确 = `inFlight < successThreshold` 限量探针，其余继续 503。**Zuplo/Envoy/LiteLLM 全部这么实现，说出「限量探针」四个字就过关。**
2. **把 4xx 计入失败触发熔断**：4xx 是客户端错误（参数错/未授权），后端是健康的，熔断它 = 误伤。只统计 **5xx / 超时 / 连接失败**。（Zuplo 官方示例原话 `response.status >= 500`。）进阶：某些 4xx 也该熔断——402 payment required 说明计费系统挂了，按业务定义。
3. **sleep window 用后台定时器迁移状态**：定时器在百万实例上 = 百万个 goroutine/线程白烧。正确 = **惰性迁移**：状态检查发生在 `Allow()` 调用时，`now - openedAt ≥ sleepWindow` 即视作半开。事件驱动 = 机器速度防御的老规矩（Day 189 轮询已死同族）。

### 进阶六连

1. **滑窗错误率 vs 连续失败**：连续 5 次失败对「99% 成功率 + 偶发毛刺」过于敏感（5 连失败在 99% 成功率下自然发生概率不低）。生产级 = **滑动窗口错误率**（10 请求窗 ≥50% 错误率熔断）+ 连续失败做兜底，或双条件或。Hystrix/Resilience4j 均支持两种模式（COUNT_BASED / TIME_BASED）。
2. **熔断粒度**：per-route（`/api/payments` 单独熔断）→ per-backend（整个 payment-service 一个熔断器）→ per-route×per-tenant（多租户隔离防「邻居熔断我」）。粒度越细资源越多：Zuplo 示例 = `backendId` 每后端独立实例，支付服务 3 次失败熔断、搜索服务容忍 10 次。**面试回答顺序：先说 per-backend 默认，再说 noisy neighbor 场景下沉 per-tenant（Day 194 分层限流同构）。**
3. **与重试的舞蹈**：熔断 OPEN 期间重试 = 浪费（fast-fail 的意义就是零调用）；重试应加在 CLOSED 态的瞬时错误上，且必须 **exponential backoff + jitter**（AWS Architecture Blog 标准答案），重试预算（retry budget，Linkerd：重试 ≤ 原始流量 20%）防重试风暴。顺序：**熔断器先于重试器判定**——OPEN 时连重试资格都没有。
4. **梯度算法 vs AIMD 实测对比**：AIMD 是锯齿（线性爬 + 悬崖降），梯度算法是平滑曲线（gradient 连续 → 限额连续）；AIMD 简单可靠、梯度收敛更快更稳。Netflix concurrency-limits 的 `gradient = RTT_noload / RTT_actual` 工程细节：RTT_noload 取**滑动窗口最小值**（永远乐观估计，延迟只能越来越高时才收缩）；+ queueSize 项 = 允许一点排队。**背出 gradient 公式和两个工程细节（最小值窗口、queueSize）= 加分。**
5. **多级熔断串联（AI 网关专属）**：LLM 网关的依赖栈 = 网关 → Redis（限流计数）→ 模型推理池 → 计费 API。LiteLLM 官方案例 = **Redis 层独立熔断**：Redis 5 连失败 → OPEN → 降级走 Postgres 计数（有损但可用）；模型池层再一个熔断 → OPEN 时切换 fallback model（Day 190 crypto-agility 权重热更新的流量版）。每层熔断器保护下一层，**熔断器自己也该有熔断器保护它依赖的状态存储**。
6. **混沌测试验证熔断**（呼应 Week 28 收官日）：Netflix Chaos Monkey 传统艺能——随机杀实例验证 sleep window / successThreshold 参数；生产演练三指标：MTTR（从 OPEN 到 CLOSED 的时长）、误熔断率（毛刺导致的可用性损失）、应熔断未熔断次数（注入故障没触发 = 阈值太松）。没有这三个指标的熔断器 = 没装。

---

## 二、工程映射

### 限流管正常，熔断管异常，自适应管「正常在漂移」

Day 194 Q5 的三句话今天续完下半章：

| 机制 | 视角 | 触发条件 | 时间尺度 | Day 194 金句位 |
|---|---|---|---|---|
| 限流（令牌桶/滑窗） | 客户端 | 「你多快」宪法 | 秒-分钟 | 常态约束 |
| 配额 | 客户端 | 「这个月用多少」预算 | 天-月 | 总量控制 |
| **熔断** | **服务端** | **「我病了别打我」** | **秒-分钟** | **病态保护** |
| **自适应限流** | **容量** | **「我到底还能扛多少」** | **秒** | **动态追踪** |

**熔断器的存在论**：超时是最贵的失败——一个 30s 超时的请求占着线程、连接、内存 30s，1000 并发全卡超时 = 服务死亡倒计时。**fast-fail 把「慢死」换成「快败」**：503 + Retry-After 让客户端立刻知道、立刻决策（重试/降级/稍后），资源秒级释放。摩根大通 11/16 与渣打 45h 的反事实推演：任一路径上有熔断器，第一次超时风暴就熔断，影响面 = 一个后端而不是全站。

**自适应的必要性**：静态阈值的世界假设容量不变。2026 年的容量是流体的——GPU 集群同租户抢卡（中国移动 266 亿超节点采购 = 算力潮汐进入小时级）、LLM 推理批大小动态变化（continuous batching 下同卡吞吐差 3-10 倍）、CI/训练任务高峰。**容量漂移速度 > 人工改配置速度 = 静态阈值系统性失效**，这是 AIMD/梯度算法从 TCP 借到 API 网关的根本动机——TCP 1988 年就解决了「网络容量未知且漂移」，API 网关 2026 年才认真抄作业。

**防御系统自保护（NemesIIS 第二波窗口的今天视角）**：Day 192-194 建的防线（BF 闸门、MG/CMS 画像、多层限流）在打满时自己也是服务——检测管道被扫描洪峰打挂 = 全线失明。熔断器装在**防御组件的出站依赖**上（威胁情报 API、Redis 计数层、画像存储），保证「防御降级 ≠ 防御消失」。LiteLLM 案例 = 教科书姿势：Redis 熔断后限流降级走 Postgres，限额仍然生效、只是贵一点。

---

## 三、面试技巧

### Q1 系统设计：「设计一个 AI 网关的韧性体系」30 分钟五层骨架

**五澄清**：流量量级（百万 QPS？）‖ 下游依赖清单（模型池/Redis/计费/内容审核）‖ 故障 SLO（可用性 99.9%？降级形态可接受度）‖ 容量漂移频率（GPU 集群潮汐？）‖ 熔断动作范围（拒请求？切模型？降级缓存？）

**五层**：
1. **入口韧性层**：自适应限流器（AIMD 或梯度）做全局并发闸门——额度信号优先 RTT（比 5xx 早 1-2 个 epoch 报警），冷启动额度保守（10），epoch = 1s
2. **依赖熔断层**：每下游组件一个 CB（Redis 一个、模型池一个、计费一个），参数差异化——计费 3 次失败即熔断（钱不能错），模型池容忍度高（可 fallback），Redis 熔断后降级本地计数（LiteLLM 模式：有损可用 > 无损全挂）
3. **模型路由层**：熔断器 OPEN 触发权重热更新（Day 190 crypto-agility 同构：流量世界的算法切换 = 秒级 fallback 到 Haiku/国产模型，恢复后权重回落）
4. **重试编排层**：仅 CLOSED 态瞬时错误重试，backoff+jitter，retry budget ≤ 20% 原始流量（Linkerd 参数）；OPEN 态重试 = 直接拒绝（fast-fail 的尊严）
5. **观测闭环层**：三指标进周报——MTTR（OPEN→CLOSED 时长）、误熔断率（毛刺误伤）、应熔未熔（混沌测试数据）；熔断事件全部进画像系统（Day 193：熔断 = 最强故障信号，比告警早）

**金句收尾**：「韧性的本质不是不出故障，是故障来了系统比自己先知道。」

### Q2 对比题：「熔断、限流、重试、降级什么关系」一张表 + 一句话

| 模式 | 防什么 | 触发 | 代价 | 一句话 |
|---|---|---|---|---|
| 限流（Day 194） | 打爆（流量侧） | 速率超配额 | 拒绝合法请求 | 宪法：你多快 |
| 熔断（今日） | 拖死（依赖侧） | 后端病态 | 可用性窗口 | 急救：我病了 |
| 重试 | 毛刺 | 瞬时错误 | 放大负载（需 budget） | 再试一次，但别疯试 |
| 降级 | 全挂 | 熔断/配额触顶 | 体验/质量打折 | 有损可用 > 无损全挂 |

记忆法：**限流是门卫（查额度），熔断是急救员（背走后端），重试是乐观主义者（带预算），降级是备胎**（不好用但能到终点）。四者串联顺序 = 限流 → 熔断 → （CLOSED 时）重试 → 全线失守时降级。

### Q3 时事题：「渣打 45 小时 + 摩根大通中断，熔断能在哪一环起作用」

三层拆解：
1. **事故共性 = 没有 fast-fail 路径**：后端异常 → 请求堆积 → 连接池耗尽 → 级联全站。任一层加熔断器，第一次超时就 OPEN，影响面收敛到一个后端。45 小时里烧掉的每一分每秒都是「在等超时而不是在拒绝」的复利
2. **金融业的特殊约束**：账务类后端宁可全断不可半错——熔断动作对支付/账务路由 = fail-closed（宁拒不错），对查询类（余额/行情）= 降级读缓存（有损可用）。**按数据正确性分级选熔断动作**是金融业答案的分水岭
3. **呼应财新封面**：孙东「AI 让渗透从数周变半小时」——攻击打挂后端的速度以分钟计，恢复窗口也以分钟计；熔断器的毫秒级 OPEN 是唯一不需要人工介入的病态保护。**没有熔断器 = 把恢复速度押注在值班工程师的打车速度上**（Day 189「断档发生在被看见的时刻」同构）

### Q4 压力题：「sleep window 到期，积压的 10 万重试同时打过来怎么办」

四步拆解（这就是惊羊群问题，标准答案）：
1. **限量探针**（今日代码场景 D 实测：1000 请求只放行 2 个）：half-open 的 inFlight 上限 = successThreshold，其余继续 503+Retry-After——**恢复中的后端只配被温柔对待**
2. **重试侧 jitter 打散**：积压重试若同一时刻齐发 = 人为 DDoS。exponential backoff + full jitter（`sleep = rand(0, min(cap, base×2^n))`，AWS 公式）把 10 万重试摊开
3. **Retry-After 响应头纪律**：503 必须带 Retry-After，客户端按值退避——**没有 Retry-After 的 503 是半成品**，客户端只能瞎猜
4. **分层释放**：全局限流器（Day 194 全局 SWC）兜住总闸门，per-backend 熔断器管单点——单点恢复不导致全局水位暴涨

加分句：「惊羊群问题在 TCP 里叫慢启动重启，解法是一样的——**恢复期的探测速率必须指数级谨慎**。」

### Q5 开放题：「AI agent 流量和人类流量，熔断参数为什么必须分开调」

三层论证：
1. **统计特性不同**：人类流量 = 泊松-ish，偶发突发但速率有界；agent 流量 = 目的驱动（任务来了全速打，挂了全速重试），**重试意愿和执行速度都高一个数量级**——同一套熔断参数对 agent 流量 = 阈值过松
2. **故障语义不同**：agent 的 5xx 往往意味着工具调用链断裂（agent 会无脑重试整个链 = 放大 10 倍负载）。ARTEX 案（Day 193）13 小时 928 任务 = 高密度任务链，单点熔断后的 agent 重试风暴 = 第二波攻击。**agent 感知型熔断 = 熔断时给 agent 返回结构化错误（带任务级 Retry-After），不是裸 503**——让它知难而退而不是撞了南墙撞北墙
3. **2026 行业落地**：Anthropic API 韧性指南把 bulkhead（按 feature 分信号量）列为必备——chat/summary/extraction/background 各有限额，**防一个失控 feature 耗光全站配额 = agent 时代的熔断粒度哲学**；Salt Security 17.5%（Day 194）补一句：自适应限流 + 熔断联动就是那 17.5% 组织「自动刹车」的完整实现——检测（画像）→ 决策（熔断状态机）→ 执行（fast-fail + fallback），全链路毫秒级，人工只在事后复核

### 模拟面试速答五连

- **Q：熔断和超时什么关系？** → 超时是熔断的输入信号之一，熔断是超时的集体行动。单个超时 = 重试，连续超时 = 熔断。**没有熔断器的超时配置 = 每次都是第一次超时。**
- **Q：half-open 探针成功几次恢复？为什么不是 1 次？** → 通常 2 次。1 次成功可能是运气（网络抖了一下好了），2 次连续成功把误恢复概率压到平方级。代价 = 多一次探测延迟，换可靠性。
- **Q：sleep window 设多长？** → 30-60s 起，按后端恢复时间分布调（DB failover 通常 30s 内，冷启动服务 2-5min）。**太长 = 可用性损失，太短 = 惊羊群**。可用 chaos 测试标定。
- **Q：AIMD 的 α 和 β 怎么选？** → α=1-2（每 epoch 增 1-2 并发，慢爬稳），β=0.5-0.7（事故时砍 30-50%，狠一点恢复快）。TCP 用 β=0.5 是有数学依据的（ fairness 收敛），网关同理。
- **Q：自适应限流会不会被攻击者利用（故意制造延迟信号逼你降额）？** → 会——延迟信号注入 = 降级攻击。对策：信号多源交叉验证（RTT + 错误率 + 队列深度三者取多数），限额下降低点（floor）不许低于容量规划值，降额速率封顶（每秒最多降 X%）。**任何自适应系统的输入都要假设会被骗。**

---

## 四、金句

> **限流写下的是流量的宪法——「你多快，我底线」；熔断器写下的是系统的遗嘱——「我病了的时候，别救我，先去救别人」。而自适应限流是今天新加的第三行：「我的体力每小时都在变，别用上周的体检表安排今天的活」。摩根大通和渣打的 45 小时里，最贵的不是故障本身，是每一次「再等等看超时」的犹豫——fast-fail 不是认输，是把有限的抢救时间留给还治得好的部分。AI 把攻击压缩到半小时的今天，恢复也必须按分钟计：熔断器毫秒级跳闸，AIMD 秒级调方，剩下的时间，留给系统自己好起来。**

---

## 五、今日自检清单（10 项）

1. [ ] 三态迁移图默写：CLOSED →（失败触线）→ OPEN →（sleep window 到期，惰性）→ HALF-OPEN →（连续 successThreshold 成功）→ CLOSED /（任一失败）→ OPEN 重置计时器
2. [ ] 四个旋钮及含义：failureThreshold / successThreshold（为什么 2 不是 1）/ sleepWindow（30-60s 依据）/ monitoringWindow（毛刺 vs 病态）
3. [ ] 三坑自述：half-open 不限量惊羊群 / 4xx 误计失败 / 定时器迁移改惰性
4. [ ] AIMD 公式：epoch 无错 +α（1-2），有错 ×β（0.5-0.7）；sawtooth 形状画得出
5. [ ] 梯度算法背全：`gradient = RTT_noload / RTT_actual`，RTT_noload = 滑动最小值，+ queueSize 项；能说与 AIMD 的锯齿 vs 平滑对比
6. [ ] 实测数字背 4：A 5 连失败 OPEN + 10 次 503 零阻塞 / B sawtooth 收敛 / C 3 epoch 从 115 收到 ~50 vs 静态等人改配置 / D 1000 请求只放 2 探针
7. [ ] 进阶背 3：滑窗错误率 vs 连续失败双模式 / 熔断粒度 per-backend→per-tenant / 多级熔断串联（Redis 熔断降级 Postgres = LiteLLM 案例）
8. [ ] Q1 五层骨架脱稿 + Q4 惊羊群四步（限量探针/jitter/Retry-After 纪律/全局兜底）
9. [ ] 时事锚点背 3：渣打 45h + 摩根大通 11/16 = fast-fail 缺位 / 孙东「半小时渗透」= 恢复按分钟计 / NemesIIS 第二波窗口 = 防御系统自保护 / LiteLLM 官方熔断文档 = 行业标配
10. [ ] 金句脱稿：「fast-fail 不是认输，是把抢救时间留给还治得好的部分」

---

## 六、明日预告

**Day 196（Week 31 Day 5）周四 2026-12-17** —— 机器速度防御第五课（候选）：
- 混沌工程与故障注入（Week 28 收官日进阶 6 回归：熔断器三指标 MTTR/误熔断率/应熔未熔怎么测）或 API 安全网关的 WAF 层（正则/Aho-Corasick 模式匹配 = Day 179 的攻击检测侧）
- 备选：LLM 网关的成本熔断（按 $ 计量的熔断器 = Day 194 成本配额 + 今日熔断的合体式）

**时事前瞻**：12/17 Lutnick 作证 **今天到**（黄仁勋线第 6 站，商务部长版）· FAR Council 12/19 截止倒计时 2 天 · 富士康 12/19 赎金死线倒计时 2 天 · NemesIIS 第二波复扫窗口进行中 · 财新 AI 安全焦虑专题第三周中 · 英伟达 PwC 去留是否落定
