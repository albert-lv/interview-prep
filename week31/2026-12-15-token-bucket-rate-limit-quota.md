# Day 194 · Week 31 Day 3：令牌桶 + 滑动窗口限流（机器速度配额版 = 机器速度防御的第三块标准件）

> **Week 31 Day 3（周二 2026-12-15）· AI 攻防工程化 · 画像揪出 Top-K 之后，今天上「流量宪法」——单源配额管不住分布式僵尸网络，但全局预算可以；突发是调用方的自由，速率是服务的底线。今日主题：令牌桶 + 滑动窗口的四种经典形态、边界突刺的数学、以及为什么 agentic AI 时代限流器是「agent 的自动刹车」。**
>
> 🔥 今日时事锚点：**今天 12/15 就是首个「活不过 Chrome 死线窗口」日**——从今天起，仍用 P-256 的中间 CA 签发的证书将在自然到期**之前**就被 Chrome 137+ 拒信（ZeroSSL 昨天 12/14 刚完成 P-384 迁移）——这是固定窗口边界问题在真实 PKI 里上演：**有效期（fixed window）≠ 信任窗口（sliding window），边界两侧的信任不再叠加**（Day 186-191 PQC 工程线的时间线兑现）× **NemesIIS（CVE-2026-142748，CVSS 9.8）补丁满一周观察期（12/8 → 12/15）**——TrendMicro KA-0025508 已发狩猎指南，补丁后第 3-7 天通常是扫描复扫的第二波窗口；13 小时 928 个任务的攻击密度翻译过来就是：**只要任何一层配额生效，AI agent 在攻击开始的第一分钟就会被压回人类速度** × **Salt Security《State of Agentic AI and API Security 2H 2026》（10 月报告本周持续被引用）：只有 17.5% 的组织能自动阻止行为异常的 agent——限流器就是那个「自动刹车」，而 82.5% 的公司刹车踏板还没装** × **HUMAN Security 2026 基准：自动化流量增速已超过人类流量，agentic AI 被列为独立攻击类别；Fastly 2026 僵尸网络趋势：高强度攻击以秒-分钟计，在人工响应完成前就已结束——防御必须机器速度，限流判定必须 O(1)** × **ipthreat.net 本周《Rate Limiting Myths》：一万节点的僵尸网络每个节点每 100 分钟 1 个请求，永远撞不翻 100 req/min 的单 IP 限流——单维度配额分布式必瞎，全局预算是唯一兜底；攻击者已经开始用 AI 自动化探测限流阈值** × **ARTEX 僵尸网络（Langflow CVE-2026-33017 → NATS 组网偷 AWS Bedrock 配额 = LLM jacking）**：昂贵端点要按**成本**配额不按**次数** × **倒计时：FAR Council 12/19 截止 4 天 · 12/17 Lutnick 作证 2 天 · 富士康 12/19 赎金死线**。
>
> 📌 昨日回顾：Day 193 用 Misra-Gries + Count-Min Sketch 在百万事件流里实时揪 Top-K 攻击源——黑名单是静态防御，画像是动态防御。今天回答画像之后的下一步：**揪出来之后怎么办？答案是限流：不是封死（误伤合法突发），而是把每个身份钉在它的配额上。**

---

## 🧮 今日算法题：设计限流器（令牌桶 + 滑动窗口的机器速度配额版）

**题目（系统设计 + 算法合体）**：设计一个限流器，支撑每秒百万级请求，满足：

1. **突发容忍**：合法客户端允许短时突发（比如应用启动时批量拉配置），但不能持续超速率；
2. **边界平滑**：任意 60 秒滑动窗口内，请求数不能超过限额（不允许「窗口末尾打满 + 窗口开头打满」的 2 倍突刺）；
3. **多维度配额**：per-IP / per-凭证 / per-端点 / 全局，四层各自独立限流；
4. **分布式一致**：多台网关实例对同一 key 的判定一致。

**这是 LeetCode「设计题」家族的经典原题**（无官方题号，但 `Rate Limiter` / `Design Hit Counter` / `Logger Rate Limiter` LC 359 都是它的子集），也是系统设计面试的常驻嘉宾。

### 四种经典形态，一张表

| 算法 | 单次判定 | 内存 | 突发行为 | 精度 | 一句话 |
|---|---|---|---|---|---|
| 固定窗口计数器 | O(1) | O(keys) | **边界 2× 突刺**（定义性缺陷） | 窗口内精确 | 最便宜的假滑窗 |
| 滑动窗口日志 | O(log n) | O(窗口内请求数) | 无 | **精确** | 准但贵，内存随流量涨 |
| 滑动窗口计数器（加权双窗） | O(1) | O(keys) | 平滑 | **近似**（Cloudflare 在用） | 工程甜区 |
| 令牌桶 | O(1) | O(keys) | **有界突发 = 桶容量 C** | 按令牌语义精确 | 突发 + 速率双旋钮 |

**固定窗口的边界突刺（必须能现场推导）**：限 100 次/60 秒。t=59 打 100 发（窗口 0 打满），t=61 再打 100 发（落在窗口 1）——固定窗口全部放行，但滑动 60 秒窗口 [1, 61] 内实际有 **200** 发 = 2× 限额。**这不是实现 bug，是算法的定义性缺陷**：它回答的是「这个整数分钟窗口内多少发」，不是「任意 60 秒内多少发」。

**滑动窗口计数器（加权双窗）的近似公式**：

```
est = prevCount × (1 − elapsed/window) + currCount
放行条件：est < limit
```

- `prevCount`：上一窗口总次数；`currCount`：本窗口已发生次数；`elapsed`：本窗口已过去的时间比例。
- 思想：把上一窗口的次数按时间衰减线性加权，**平滑掉固定窗口的边界悬崖**。
- 误差方向要诚实：它是**近似**，极端分布下估计值会略低于真实滑动窗口计数（放行略多）——对「绝不超额」的场景要换令牌桶或滑动日志。

**令牌桶**：

```
每次 Allow(t)：
  tokens = min(C, tokens + r·(t − last))   // 惰性补充
  last = t
  if tokens ≥ 1: tokens−−, 放行
  else: 拒绝
```

- 两个旋钮语义清晰：**C（capacity）= 允许的瞬时突发上限，r（rate）= 长期可持续速率**。
- 与漏桶（Leaky Bucket）的区别是面试必考：**令牌桶允许突发**（桶里有存货就能打），**漏桶平滑输出**（FIFO 队列恒定速率漏出，突发被排队摊平）。要突发选令牌桶，要严格平滑选漏桶。

### 思路：分层 = 每层防一种绕过

单维度限流必然被绕过，这是 ipthreat.net 那篇文章的核心数字：

- **per-IP 限流**：1 万台肉鸡 × 每 100 分钟 1 发 → 单 IP 视角岁月静好，服务端实际收到 100 req/min → **分布式必瞎**。
- **全局预算**：所有维度加总一个总闸门——1 万节点也共享 800 req/min 的池子，** botnet 终结者**。
- **per-凭证配额**（不是 per-IP）：PFN 12/14 那种凭证被盗场景，攻击者换 IP 换设备都无所谓，**凭证维度的桶让「合法但超速」立刻现形**。
- **昂贵端点成本配额**：ARTEX 偷 AWS Bedrock 配额那种 LLM jacking——按**美元预算**限不按次数（一次 embedding 调用和一次长文生成本差 1000 倍）。

### Go 实测：虚拟时钟，四个场景确定性复现

```go
package main

import (
	"fmt"
	"hash/fnv"
	"sync"
)

// ---------- 虚拟时钟：所有场景确定性可复现 ----------
var now float64 // 全局虚拟时刻（秒）

// ============ 1. 令牌桶：突发容忍 + 持续速率 ============
// 桶容量 C = 瞬时突发上限；补充速率 r = 长期可持续速率
type TokenBucket struct {
	cap, rate float64
	tokens    float64
	last      float64
}

func NewTokenBucket(cap, rate float64) *TokenBucket {
	return &TokenBucket{cap: cap, rate: rate, tokens: cap, last: now}
}

func (b *TokenBucket) Allow() bool {
	if now > b.last { // 惰性补充：min(C, tokens + r·Δt)
		b.tokens = min(b.cap, b.tokens+(now-b.last)*b.rate)
		b.last = now
	}
	if b.tokens >= 1 {
		b.tokens--
		return true
	}
	return false
}

// ============ 2. 固定窗口（对照组：展示边界突刺） ============
type FixedWindow struct {
	limit, count int
	idx          int64
}

func (w *FixedWindow) Allow(winSeconds float64) bool {
	idx := int64(now / winSeconds)
	if idx != w.idx {
		w.idx, w.count = idx, 0
	}
	if w.count < w.limit {
		w.count++
		return true
	}
	return false
}

// ============ 3. 加权滑动窗口计数器（Cloudflare 系近似滑窗） ============
type SWC struct {
	limit, prev, curr int
	idx               int64
}

func (w *SWC) Allow(winSeconds float64) bool {
	idx := int64(now / winSeconds)
	if idx != w.idx {
		if idx == w.idx+1 {
			w.prev = w.curr
		} else {
			w.prev = 0
		}
		w.curr, w.idx = 0, idx
	}
	elapsed := now - float64(idx)*winSeconds
	weighted := float64(w.prev)*(1-elapsed/winSeconds) + float64(w.curr)
	if int(weighted) < w.limit {
		w.curr++
		return true
	}
	return false
}

// ============ 4. 分片 per-key 令牌桶（机器速度下 100 万 key 单锁 = 灾难） ============
type shard struct {
	mu sync.Mutex
	m  map[string]*TokenBucket
}

type Limiter struct {
	shards [64]*shard
	cap    float64
	rate   float64
}

func NewLimiter(cap, rate float64) *Limiter {
	l := &Limiter{cap: cap, rate: rate}
	for i := range l.shards {
		l.shards[i] = &shard{m: make(map[string]*TokenBucket)}
	}
	return l
}

func (l *Limiter) Allow(key string) bool {
	h := fnv.New32a()
	h.Write([]byte(key))
	s := l.shards[h.Sum32()&63]
	s.mu.Lock()
	b, ok := s.m[key]
	if !ok {
		b = NewTokenBucket(l.cap, l.rate)
		s.m[key] = b
	}
	s.mu.Unlock()
	return b.Allow()
}

func main() {
	// 场景 A：合法突发 —— C=10 r=2/s，t=0 连发 30 个
	now = 0
	b := NewTokenBucket(10, 2)
	passA := 0
	for i := 0; i < 30; i++ {
		if b.Allow() {
			passA++
		}
	}
	fmt.Printf("A) t=0 突发 30 个（桶 C=10 r=2/s）：放行 %d 拒绝 %d —— 突发被桶顶兜住\n", passA, 30-passA)
	now = 2
	passA2 := 0
	for i := 0; i < 10; i++ {
		if b.Allow() {
			passA2++
		}
	}
	fmt.Printf("   t=2s 再来 10 个：放行 %d —— 2 秒只攒回 4 个令牌，持续速率才是宪法\n", passA2)

	// 场景 B：边界突刺 —— 限 100/60s，t=59 打 100 发，t=61 再打 100 发
	limit := 100
	fw, swc := &FixedWindow{limit: limit}, &SWC{limit: limit}
	passFW, passSWC := 0, 0
	now = 59
	for i := 0; i < 100; i++ {
		if fw.Allow(60) {
			passFW++
		}
		if swc.Allow(60) {
			passSWC++
		}
	}
	now = 61
	for i := 0; i < 100; i++ {
		if fw.Allow(60) {
			passFW++
		}
		if swc.Allow(60) {
			passSWC++
		}
	}
	fmt.Printf("B) 边界攻击 100@t=59 + 100@t=61（限 100/60s）：固定窗口放行 %d（完全失明），滑窗放行 %d（≈100）\n", passFW, passSWC)

	// 场景 C：分布式僵尸网络 —— 1000 IP 各 1 发；per-IP 桶 C=5 r=1 全放行；全局 SWC 限 800/60s
	now = 0
	ipLim := NewLimiter(5, 1)
	global := &SWC{limit: 800}
	passIP, passGlobal := 0, 0
	for i := 0; i < 1000; i++ {
		key := fmt.Sprintf("10.0.%d.%d", i/256, i%256)
		if ipLim.Allow(key) {
			passIP++
		}
		if global.Allow(60) {
			passGlobal++
		}
	}
	fmt.Printf("C) 1000 IP × 1 发：per-IP 桶放行 %d/1000（失明），全局 SWC 放行 %d/1000（预算兜底）\n", passIP, passGlobal)

	// 场景 D：撞库 —— 同一凭证 1 秒试 10 次，per-IP 视角来源分散看不出，凭证桶立刻抓
	now = 0
	credLim := NewLimiter(3, 0.1) // 每凭证：突发 3 次，之后 10 秒 1 次
	passCred := 0
	for i := 0; i < 10; i++ {
		if credLim.Allow("cred:admin@corp") {
			passCred++
		}
	}
	fmt.Printf("D) 同一凭证 1s 试 10 次：凭证桶放行 %d/10 —— 维度换对，撞库现形\n", passCred)
}
```

**输出（确定性）**：

```
A) t=0 突发 30 个（桶 C=10 r=2/s）：放行 10 拒绝 20 —— 突发被桶顶兜住
   t=2s 再来 10 个：放行 4 —— 2 秒只攒回 4 个令牌，持续速率才是宪法
B) 边界攻击 100@t=59 + 100@t=61（限 100/60s）：固定窗口放行 200（完全失明），滑窗放行 102（≈100）
C) 1000 IP × 1 发：per-IP 桶放行 1000/1000（失明），全局 SWC 放行 800/1000（预算兜底）
D) 同一凭证 1s 试 10 次：凭证桶放行 3/10 —— 维度换对，撞库现形
```

四个场景各讲一件事：**A）令牌桶的突发语义；B）固定窗口的定义性缺陷 = 滑窗的工程动机；C）单维度配额对分布式失明 = 全局预算存在的理由；D）配额维度 = 画像维度**（Day 193 的 Top-K 输出什么键，今天就按什么键限流——画像和限流是同一根管线的检测段和执行段）。

### 复杂度

- **令牌桶 / 滑窗计数器 / 固定窗口**：单次判定 **O(1)**，内存 **O(keys)**；100 万 key × 每 key 32 字节状态 + map 开销 ≈ **60–100 MB**——所以分片（64 把锁）+ 冷 key 定期淘汰（LRU 或 Redis 卸载）。
- **滑动窗口日志**：O(log n) 每次，内存 O(窗口内请求数)——只有「绝不超额」的金融级场景付得起这个钱。

### 面试三坑（实现层）

1. **判定与扣减非原子** → 高并发下集体超发。单机要在**同一把锁**内完成「检查 + 扣减」；Redis 里必须 **Lua 脚本原子执行**（或直接用 Redis Cell 的 `CL.THROTTLE`），`GET` 完再 `SET` 的两步写法 = 每并发窗口必超发。
2. **惰性补充的时间基准漂移** → 一次请求内多次取 wall clock、或不同实例时钟不一致，产生负 Δt 或重复补充。**一个请求一个 `now`**，分布式用 `Redis TIME` 统一时钟。
3. **把固定窗口当滑动窗口讲** → 被追问「你的滑窗什么形状」要答得出加权公式；诚实交代 SWC 是**近似**（可能略超发），「绝不超额」场景换令牌桶/滑动日志——误差方向是限流器选型的一票否决项，和 Day 192 BF 的「假阴性假阳性谁贵」同一族问题。

### 进阶阶梯六连

① **分层限流的判定顺序**：全局预算 → per-IP → per-凭证 → per-端点，**先便宜后昂贵、先宽后严**——全局桶拦掉 botnet 的 80%，后面每层只在剩余流量上花 CPU。顺序反了 = 每个请求都付四层哈希 + 锁。
② **热点 key**：某大客户的凭证合法打满桶 → 分片内再按 `key#i` 二次分桶（Google Guava RateLimiter 的 spread 技巧），或换 SWC 无锁计数（CAS 数组分片，如 LongAdder）。
③ **Redis + Lua 原子令牌桶**（生产标配）：

```lua
-- KEYS[1]=tokens_key KEYS[2]=last_key ARGV=rate capacity now
local tokens = tonumber(redis.call("GET", KEYS[1]) or ARGV[3])
local last   = tonumber(redis.call("GET", KEYS[2]) or ARGV[4])
tokens = math.min(ARGV[3], tokens + (ARGV[4]-last)*ARGV[1])
local allowed = 0
if tokens >= 1 then tokens = tokens - 1; allowed = 1 end
redis.call("SET", KEYS[1], tokens); redis.call("SET", KEYS[2], ARGV[4])
return allowed
```

Lua 在 Redis 单线程模型里原子执行 = 分布式环境下「检查+扣减」不出 race。

④ **响应头工程**：`X-RateLimit-Limit / Remaining / Reset` 三件套 + 429 + `Retry-After`——限流器是 API 的产品功能不只是防御件，客户端需要可预期的退避信息。
⑤ **自适应限流（明日预告的引子）**：静态阈值跟不上流量形态变化 → 用 TCP 拥塞控制思想（RTT/错误率做信号，AIMD 加减窗口）或 Netflix concurrency-limits 的梯度算法动态调阈值——熔断器（Day 156 三态）是它的状态机形态。
⑥ **配额的长窗口版本 = budget**：令牌桶管秒级突发，**月度美元预算**管 agent 总账（ARTEX 偷 Bedrock 配额的防御 = per-credential 每日 $ 上限 + 异常消费速率熔断）——rate limit 和 budget 是同一族函数在不同时间尺度上的实例化，和 Chrome 死线窗口的「有效期 ≠ 信任窗口」同构。

---

## 🎤 面试技巧：限流器的机器速度版

### Q1 系统设计：「设计一个 API 限流器」（30 分钟五层骨架）

**五澄清**：限流维度（IP/用户/凭证/端点？）→ 单机还是多实例（一致性要求）→ 限额量级（单 key QPS / 全局 QPS / 是否分端点）→ 突发语义（要不要容忍突发？要 → 令牌桶）→ 超限行为（硬拒 / 降级 / 排队）。

**四层架构**：

1. **边缘层（per-IP 令牌桶，本地内存）**：抗扫射、抗 L3 DDoS，O(1) 本地判定，99% 流量在这一层出结果；单机桶允许近似，网关重启即重置（容错设计：重启期间流量打到下一层）。
2. **身份层（per-凭证/会话令牌桶，本地 + Redis 双写）**：PFN 凭证被盗场景的标准答案——攻击者换 IP 无所谓，**凭证维度的「合法但超速」立刻现形**。NemesIIS 的 Artex 框架 13 小时 928 任务：假如每台受害服务器的维护凭证挂了 per-credential 桶（哪怕 C=10 r=0.2/s），AI agent 第一分钟就会被压到人类速度，13 小时变成 13 天，行为画像（Day 193）就有时间收口。
3. **全局层（全局 SWC，Redis 聚合计数）**：**botnet 终结者**——ipthreat.net 的算术：1 万节点 × 1 req/100min 永远撞不翻 100 rpm 的 per-IP 限流，但 100 req/min 全聚到全局池立刻触线。这一层必须存在，不存在 = 限流器对分布式攻击结构性失明。
4. **端点层（昂贵端点成本配额）**：登录 / 支付 / LLM 推理端点单独设桶，且**按成本不按次数**——一次 embedding 和一次 128K 长文生成价格差 1000 倍，ARTEX 的 LLM jacking 偷的就是「次数没超但账单爆了」的口子。AWS Bedrock AgentCore 已支持 per-session 消费上限（Day 150 预算网关同构）。

**加分细节**：Lua 原子脚本；响应头三件套 + Retry-After；429 与 503 的语义区分（429 = 你超配额了带 Retry-After，503 = 我过载了）；拒绝路径自身要限流（retry storm 防护，呼应 Day 156 重试四件套）；**限流判定日志喂给画像系统**——和 Day 193 的 MG/CMS 组成闭环：限流器产生的高频拒绝事件本身就是最强的攻击信号。

### Q2 对比题：「四种限流算法怎么选？」

一张表背下来（上面算法题的表），加两个必考追问：

- **令牌桶 vs 漏桶**：令牌桶**允许突发**（存货一次打出）、漏桶**平滑输出**（突发排队摊平）。API 限流要突发容忍 → 令牌桶；出口流量整形（比如防止压垮下游）→ 漏桶。
- **SWC 的近似会不会出事**：诚实答方向——估计值可能略低于真实滑动窗口计数（略超发），「绝不超额」场景（金融扣款）换滑动日志或令牌桶；一般 API 配额近似可接受，**误差方向必须能说出口，说不出口 = 没真懂**（和 Day 192 BF 假阳性、Day 193 CMS 上界同一条纪律）。

**记忆法**：固定窗口 = 每 60 秒清零的打卡机（59 分和 01 分是两班保安）；滑窗日志 = 记小本的严谨会计；SWC = 按时间打折估算的老会计（便宜 99%、偶尔差 2%）；令牌桶 = 存代币的电话亭——桶里有币随便打，没币等充值。

### Q3 时事题：「Salt Security 说只有 17.5% 的组织能自动阻止异常 agent，限流器在这里是什么角色？」

- **限流器 = agent 的自动刹车**。Salt Security 2H 2026 的数字翻译：82.5% 的组织的 agent 异常检测**仍然依赖人工响应**——而 HUMAN Security 2026 基准显示自动化流量增速已超人类、Fastly 显示机器速度攻击在人工响应完成前就结束了。检测画像是眼睛，限流器是刹车：**没有刹车的检测 = 眼看着撞上去**。
- **刹车必须是多维度联动的**：单 agent 异常 → per-credential 桶收紧；agent 群体异常（僵尸网络苏醒）→ 全局预算触线；昂贵工具调用异常 → 成本配额熔断。NemesIIS 的 928 任务说明 agentic 攻击的形态是「高密度多步骤」——**步骤之间天然有速率，速率就是限流器的检测面**，AI agent 的攻击链无法伪装成低频（除非慢到失去攻击意义，那就是防御胜利）。
- **17.5% 的反面是治理债**：这些组织大多有日志（能看）、有告警（能响），缺的是**毫秒级自动执行段**——SOAR playbook（Day 182）接画像（Day 193）接限流（今天），三段拼起来才是闭环。

### Q4 压力题：「Redis 挂了限流器怎么办？热点 key 怎么扛？时钟不同步呢？」

**Redis 挂了 = fail-open 还是 fail-closed，按端点分类决策**（这是 duskolicanin 2026 限流模式的失败矩阵，直接背）：

| 端点类型 | Redis 失联策略 | 理由 |
|---|---|---|
| 读路径 / 低风险 | **fail-open + 本地桶兜底**（按最后已知速率继续） | 可用性优先，本地桶防最坏 |
| 写路径 / 昂贵端点（LLM、支付） | **fail-closed**（宁可拒不可超支） | ARTEX 教训：超支的账单比短时可用来得贵 |
| 登录 / 认证 | **fail-closed + 本地紧急模式**（放宽配额但全量审计） | 撞库窗口期安全 > 体验 |

**热点 key**：单 key 打满 64 分片之一 → 分片内再二次分桶 `key#0..key#7`（Guava spread）、或该 key 换无锁 CAS 计数（LongAdder 式分片计数）、或单 key 提权到专用实例。面试要点：**先说出「热点 key 是分片限流器的定义性弱点」再谈解法**。

**时钟漂移**：分布式判定统一用 `Redis TIME`；纯本地桶各自时钟漂移可容忍（桶是近似设施，漂移 100ms 对 r=2/s 的补充误差 = 0.2 token，无害）；**跨实例强一致场景别用本地时钟做令牌补充**，这是把分布式问题伪装成本地问题的经典错误。

### Q5 开放题：「限流、配额、熔断是什么关系？」（把机器速度防御讲成体系）

- **限流（rate limiting）**：客户端视角的宪法——「你可以多快」= 令牌桶/滑窗，秒级~分钟级窗口，**常态约束**。
- **配额（quota/budget）**：限流的长窗口版本——「你这个月可以用多少」= 成本或次数预算，Day 150 的预算网关（x402 消费上限、Bedrock per-session cap）就是这个尺度。**Chrome 死线窗口是真实世界的配额事故**：P-256 中间 CA 的「信任配额」在 12/15 被 Chrome 清零，今天起签发的 90 天证书**活不到自己的过期日**——有效期（fixed window）和信任窗口（sliding window）错位，和固定窗口边界突刺同一个数学形状。
- **熔断（circuit breaking）**：服务端视角的急救——「我病了别再打我了」= Day 156 三态状态机，异常时触发，**病态保护**。
- 三者的时间尺度与触发条件：**限流管正常、熔断管异常、配额管总量**。NemesIIS 补丁满一周的今天，防御复盘的三问正好是这三件：扫描复扫流量有没有超限流（管正常）？在野利用特征有没有触熔断（管异常）？应急补丁窗口的总成本有没有吃配额（管总量）？——FAR 12/19 倒计时 4 天、富士康赎金死线 12/19，都是「配额 + 死线」混合体，懂限流体系的人才看得懂这种新闻里的工程结构。

---

## ✅ Day 194 自检清单

1. 四种限流算法对比表脱稿（O(1)/O(log n)、内存、突发、精度各是什么）
2. 固定窗口边界 2× 突刺现场推导（100@t=59 + 100@t=61 = 滑窗内 200）
3. SWC 加权公式默写：`est = prev×(1−elapsed/window) + curr`，并说清近似误差方向（可能略超发）
4. 令牌桶两旋钮语义：C = 突发上限、r = 持续速率；与漏桶的区别一句话（突发 vs 平滑）
5. 惰性补充实现三坑：判定扣减原子性 / 单请求单 now / 固定窗口冒充滑窗
6. 实测数字背 4：A 突发 30 放 10 / B 固定窗 200 vs 滑窗 102 / C 1000 IP per-IP 失明、全局 800 / D 凭证桶 10 放 3
7. 分层限流四层 + 判定顺序（先便宜后昂贵、先宽后严）+ 每层防哪种绕过
8. Redis 失败矩阵背 2：读路径 fail-open + 本地桶 / 昂贵端点 fail-closed（ARTEX 账单教训）
9. 面试 Q1 骨架 + Q4 三件套（fail-open/closed、热点 key、Redis TIME）
10. 时事锚点背 3：12/15 首个活不过 Chrome 死线窗口日（fixed ≠ sliding window 现实版）· Salt Security 17.5% 自动刹车缺口 · ipthreat.net 万节点算术（单维度分布式必瞎）

## 🔜 明日预告

**Day 195（Week 31 Day 4 · 周三 2026-12-16）：机器速度防御第四课——熔断与自适应限流**（限流管常态、熔断管病态：circuit breaker 三态在 API 网关的落地；用 TCP 拥塞控制 AIMD 思想做自适应阈值——信号（延迟/错误率）→ 窗口加减 → 机器速度闭环；Netflix concurrency-limits 梯度算法；和 Day 156 熔断器重逢在网关侧）。时事前瞻：12/17 Lutnick 作证倒计时 1 天（黄仁勋线第 6 站）· FAR 12/19 截止倒计时 3 天 · 富士康 12/19 赎金死线 · NemesIIS 补丁周+1 观察（第二波扫描窗口）· 财新「AI 安全焦虑」专题第三周。

---

> **金句**：「画像负责认出攻击者，限流负责让攻击者无论多快都只能以配额说话——令牌桶写下的是流量世界的宪法：突发是你的自由，速率是我的底线。但分布式时代必须在宪法里加一行小字：单点配额可以被一万个节点绕过，全局预算不行。Salt Security 那 17.5% 的差距，差的从来不是检测——是刹车；而 NemesIIS 的 928 个任务提醒我们：AI agent 的攻击链天然有速率，速率就是它的指纹，也是它的牢笼。今天 P-256 证书在 Chrome 里活不过自己的过期日，不过是同一句话的 PKI 版本——窗口的边界，从来不站在不设防的人那边。」
