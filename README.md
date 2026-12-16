# 🎯 Interview Prep - 每天一道题,六周拿下大厂 Offer

[![Progress](https://img.shields.io/badge/进度-Week%2031%20Day%20195-blue)](./memory/interview-prep.md)
[![Daily Update](https://img.shields.io/badge/🔥%20每日更新-已连续%20195%20天-success)](https://github.com/albert-lv/interview-prep/commits/main)
[![Last Commit](https://img.shields.io/github/last-commit/albert-lv/interview-prep/main?label=上次更新)](https://github.com/albert-lv/interview-prep/commits/main)
[![Topics](https://img.shields.io/badge/覆盖-算法%20%7C%20OS%20%7C%20网络%20%7C%20系统设计-orange)]()

> **不是收藏夹吃灰,是真的每天都在更新。**
>
> 每天 20:42 自动推送:一道算法题 + 一页面试速查。跟着走,6 周后你会感谢自己。
>
> 🎉 **连续更新 195 天，从未中断！**

---

## 📌 这是什么?

一个 **每天更新、结构清晰、直接可用** 的面试准备仓库。

| 特性 | 说明 |
|---|---|
| 🔄 **每日双更** | 早上 Agent 工具技巧，晚上算法 + 面试考点，**已连续更新 195 天** |
| 📅 **6 周系统计划** | 不是零散刷题,按主题递进(DP → 数据结构 → 网络 → 系统设计) |
| 🎤 **面试导向** | 每道题带「面试官会怎么问」+「一句话速答」 |
| ✅ **可运行代码** | 不是伪代码,是能直接 `gcc` 或 `go run` 的 |

### 今日更新（Day 195 · 2026-12-16 · Week 31 Day 4）— 熔断与自适应限流（Circuit Breaker 三态 + AIMD = 机器速度防御的急救与自动开方）— 🔥 **财新「AI 安全焦虑」第三周**：孙东「AI 让渗透从数周变半小时，恢复也必须按分钟计」** × **摩根大通 11/16 中断 + 渣打 45h = 任一路径上有熔断器，第一次超时就该 OPEN，45 小时烧掉的是「没有 fast-fail」的复利** × **NemesIIS 补丁周+1 = 第二波复扫窗口：防御管道自己也要装熔断（LiteLLM 官方案例：Redis 熔断降级 Postgres 计数 = 有损可用 > 无损全挂）** × **LiteLLM + Anthropic 韧性指南 = circuit breaker 成 AI 网关标配** × **倒计时：12/17 Lutnick 作证明天 · FAR 12/19 截止 3 天 · 富士康赎金死线 3 天** = 「fast-fail 不是认输，是把抢救时间留给还治得好的部分。」 - 🔥 [熔断与自适应限流 / Week 31 Day 4](week31/2026-12-16-circuit-breaker-adaptive-limiting.md) — 算法题「设计熔断器 + 自适应限流网关」= **三态状态机[CLOSED→OPEN 失败触线｜OPEN→HALF-OPEN sleep window 到期·惰性迁移｜HALF-OPEN 限量探针 inFlight<successThreshold] + AIMD[epoch 无错 +α(1-2)·出错 ×β(0.5-0.7)] + Netflix 梯度算法[gradient=RTT_noload/RTT_actual·滑动最小值+queueSize] / Go 实测虚拟时钟四场景：A 5 连失败 OPEN + 10 次 503 零阻塞 + 61s 后 2 探针自动恢复 · B AIMD sawtooth 围绕容量 50 收敛 · C 容量 150→50 骤降 3 epoch 从 115 收敛到 ~50 · D sleep 到期 1000 请求惊羊群只放行 2 探针**（三坑[half-open 不限量惊羊群/4xx 误计失败/定时器迁移 → 惰性迁移]·进阶六连[滑窗错误率 vs 连续失败/per-backend vs per-tenant 粒度/熔断先于重试·retry budget 20%/梯度算法细节/多级熔断串联 = LiteLLM 案例/混沌三指标 MTTR·误熔断率·应熔未熔]）·工程映射 = **限流管正常、熔断管异常、自适应管「正常在漂移」——超时是最贵的失败，fast-fail 把慢死换成快败**·面试技巧：**Q1 五层骨架[入口自适应闸门 → 依赖熔断差异化 → 模型路由热更新 → 重试编排 budget → 观测三指标]** + **Q2 四模式对比[限流=门卫·熔断=急救员·重试=乐观主义者·降级=备胎]** + **Q3 渣打/摩根大通熔断三层** + **Q4 惊羊群四步[限量探针/jitter/Retry-After/全局兜底]** + **Q5 agent 流量与人类流量分开调[统计特性/故障语义/bulkhead 2026 落地]·金句「fast-fail 不是认输，是把抢救时间留给还治得好的部分。」**想看今天的内容?直接点上面 👆**
---

## 🗓 周计划(穿插式,不累死)

| 周 | 周一 | 周三 | 周五 | 周末 |
|---|---|---|---|---|
| **Week 1** | DP 入门 | 数组/字符串 | DP 进阶 | 复盘 |
| **Week 2** | 线性 DP | 链表/栈/队列 | 线性 DP 进阶 | 复盘 |
| **Week 3** | 树形 DP | 树/BFS/DFS | 区间 DP | 复盘 |
| **Week 4** | 状态压缩 DP | 图论/二分/滑动窗口 | DP 优化 | 复盘 |
| **Week 5** | DP 高频 | 贪心/回溯 | 模拟实战 | 复盘 |
| **Week 6** | 综合真题 | 系统设计/场景题 | 模拟面试 | 🎉 毕业 |
| **Week 7+** | 操作系统 | 网络协议 | 网络安全 | ...**持续更新中** |

> 💡 **节奏设计**:周一/周五主菜(重难点),周三换口味(数据结构/算法),周六复盘,周日彻底休息。
>
> 🔥 **当前状态**：Week 30「PQC 迁移工程化」**已收官 🏁（Day 186 双轨证书覆盖时间线 = LC 986 区间列表交集 ✓ → Day 187 台账差分 = LCS / Edit Distance 运维版 ✓ → Day 188 排期覆盖 = 贪心区间覆盖 LC 1024 同族 ✓ → Day 189 覆盖监控 = 双堆流式监控 + 裸奔分钟数仪表盘 ✓ → Day 190 crypto-agility = 积图 Dijkstra 状态扩展 ✓ → Day 191 收官 = 并查集共享依赖分组 + 爆炸半径 + 混合模拟面试六站串讲 ✓ → 一句话主线：台账[有什么] → 时间线[何时裸奔] → 排期[先干什么] → 监控[现在裸奔吗] → 切换[从哪切到哪] → 分组[谁跟谁连坐]）**。本周：Week 31「AI 攻防工程化」**开营第 4 天 🔥（Day 192 布隆过滤器 = 机器速度防御的内存闸门 ✓ → Day 193 流式 Top-K 攻击者画像 = Misra-Gries + Count-Min Sketch ✓ → Day 194 令牌桶 + 滑动窗口限流 = 机器速度配额版 ✓ → Day 195 熔断与自适应限流 = circuit breaker 三态 + AIMD ✓ · agentic attack & machine-speed defense · 黑名单是静态防御、画像才是动态防御、限流是执行段、熔断是病态急救 · 呼应财新 12/12 封面「AI 安全焦虑」+ FBI「以机器速度组织防御」+ NemesIIS CVE-2026-142748 Artex 13 小时 81 台服务器 + PFN 12/14 凭证泄露 + Salt Security 17.5% 自动刹车缺口 + 12/15 首个活不过 Chrome 死线窗口日 + 渣打 45h/摩根大通中断 = fast-fail 缺位的代价）**。上一周：Week 29「安全运营工程化」**已收官 🏁（Day 180 凭证轮换拓扑排序 ✓ → Day 181 检测工程与信号关联 ✓ → Day 182 事件响应编排 ✓ → Day 183 内容密钥扫描 ✓ → Day 184 披露与合规 ✓ → Day 185 复盘收官 = 关键路径 + 混合模拟面试 ✓）**。上上周：Week 28「Multi-Agent 系统架构实战」已收官 🏁（Day 174 秘密传播 ✓ → Day 175 消息协议与安全通信 ✓ → Day 176 拜占庭容错与群体决策 ✓ → Day 177 信任金字塔全图 + 混合模拟面试 ✓ → Day 178 关键连接 Tarjan 割边 + 混沌测试 ✓ → Day 179 Aho-Corasick 攻击行为序列检测 + 评测规模化收官 ✓）。上上周：Week 27「推理成本与容量工程实战」已收官 🏁（LC 621 排队论·LC 1235 加权区间调度·成本-容量-路由一体化控制台 ✓）。**每日更新从未中断，连续 195 天。**

---

---

## 📂 内容目录

```
week01/   # 动态规划基础
week02/   # 线性 DP
week03/   # 树形 & 区间 DP
week04/   # 状态压缩 & 优化
week05/   # DP 高频 & 模拟
week06/   # 综合真题 & 系统设计
week07/   # 操作系统(进程/线程/内存/IO)
week08/   # 操作系统进阶(锁/调度/文件系统)
week09/   # 网络基础(TCP/IP/HTTP/DNS)
week10/   # 网络进阶(IO 模型/TCP 拥塞/HTTPS/TLS)
week19/   # Agentic 系统与智能体工程(Agent 架构/Context Eng/Tool Use/记忆/多智能体/评估)
week20/   # Agent 安全与对齐工程(攻击面/注入家族/纵深防御/对齐三件套/红队与评估)
week21/   # Agentic RL 规模化实战(异步解耦/坍缩检测/奖励服务/训练安全/容错与混沌)
week22/   # Inference 系统工程(serving 架构/KV cache 与 prefix caching/模型路由与语义缓存/网关预算护栏/推理成本工程)
week23/   # Multi-Agent 工程实战(协调协议与共识/agent 间消息与黑板/多 agent 预算与结算/群体容错与拜占庭行为/评测与红队规模化)
week24/   # 长时程 Agent 工程(状态持久化与 checkpoint/心跳与健康检查/可观测性/容错分类与自动恢复/混沌测试与故障注入)
week25/   # Agentic RL 训练基础设施实战(rollout 与异步解耦/权重同步与一致性/奖励服务与容错/训练安全与成本/收官复盘)
week26/   # 推理成本与容量工程实战(负载均衡调度/排队论与容量水位线/电力成本与潮汐调度/容量规划与成本归因/一体化控制台)
week28/   # Multi-Agent 系统架构实战(秘密传播/消息协议与安全通信/拜占庭容错/信任金字塔/混沌测试/Aho-Corasick 攻击序列检测)
week29/   # 安全运营工程化(凭证轮换拓扑排序/检测工程/事件响应/内容密钥扫描/披露与合规)
week30/   # PQC 迁移工程化(双轨覆盖/台账差分/排期覆盖/覆盖监控/crypto-agility/依赖分组收官)
agent-tips/   # 每日 Agent 工具技巧(Claude Code / Kimi Code / Windsurf)
memory/       # 进度追踪 & 学习笔记
```

**最新内容**（倒序）：
- 🔥 [Day 195 — 熔断与自适应限流（Circuit Breaker 三态 + AIMD = 机器速度防御的急救与自动开方）/ Week 31 Day 4](week31/2026-12-16-circuit-breaker-adaptive-limiting.md)（**三态状态机[CLOSED→OPEN 失败触线｜OPEN→HALF-OPEN sleep window 到期惰性迁移｜HALF-OPEN 限量探针 inFlight<successThreshold] + AIMD[每 epoch +α(1-2)·出错 ×β(0.5-0.7)] + Netflix 梯度算法[gradient=RTT_noload/RTT_actual·滑动最小值·+queueSize] / Go 实测虚拟时钟四场景：A 5 连失败 OPEN + 10 次 503 零阻塞 + 61s 后 2 探针恢复 CLOSED · B AIMD sawtooth 围绕容量 50 收敛 · C 容量 150→50 骤降 3 epoch 从 115 收敛到 ~50 vs 静态等人改配置 · D sleep 到期 1000 请求惊羊群只放行 2 探针**（三坑[half-open 不限量惊羊群/4xx 误计失败/定时器迁移 → 惰性迁移]·进阶六连[滑窗错误率 vs 连续失败双模式/per-backend vs per-tenant 粒度/熔断先于重试·retry budget 20%/梯度算法两工程细节/多级熔断串联 = LiteLLM Redis 熔断降级 Postgres/混沌三指标 MTTR·误熔断率·应熔未熔]）/ 工程映射：**限流管正常、熔断管异常、自适应管「正常在漂移」——超时是最贵的失败，fast-fail 把慢死换成快败** / 热点：**财新 AI 安全焦虑第三周（孙东：AI 让渗透从数周变半小时 = 恢复也必须按分钟计）**·**摩根大通 11/16 中断 + 渣打 45h = fast-fail 缺位的代价**·**NemesIIS 补丁周+1 = 第二波复扫窗口 = 防御系统自保护考题**·**LiteLLM 官方 Redis 熔断博客 + Anthropic 韧性指南 = 行业标配**·**倒计时：12/17 Lutnick 作证 · FAR 12/19 · 富士康赎金死线** / 面试技巧：Q1 五层骨架[入口自适应闸门 → 依赖熔断差异化 → 模型路由热更新 → 重试编排 budget 20% → 观测三指标] + Q2 四模式对比表[限流=门卫·熔断=急救员·重试=乐观主义者·降级=备胎] + Q3 渣打/摩根大通熔断三层[任一环节熔断影响面收敛 / 账务 fail-closed vs 查询降级缓存 / 半小时渗透 = 恢复按分钟计] + Q4 惊羊群四步[限量探针/jitter 打散/Retry-After 纪律/全局 SWC 兜底] + Q5 agent 流量与人类流量分开调[统计特性/故障语义/2026 落地 = bulkhead]·金句「**fast-fail 不是认输，是把抢救时间留给还治得好的部分。**」）
- 🔥 [Day 194 — 令牌桶 + 滑动窗口限流（机器速度配额版 = 机器速度防御的第三块标准件）/ Week 31 Day 3](week31/2026-12-15-token-bucket-rate-limit-quota.md)（**四种经典形态对比表[固定窗口 O(1) 边界 2× 突刺｜滑动窗口日志 O(log n) 精确｜加权滑动窗口计数器 O(1) 近似 est=prev×(1−elapsed/w)+curr｜令牌桶 C=突发上限 r=持续速率] / Go 实测虚拟时钟四场景：A 突发 30 放 10 · B 边界攻击固定窗口 200 失明 vs 滑窗 102 · C 1000 IP per-IP 放行 1000 失明 vs 全局 SWC 800 · D 凭证桶 10 放 3**（三坑[判定扣减原子性/单请求单 now/固定窗冒充滑窗]·进阶六连[分层判定顺序/热点 key 二次分桶/Redis+Lua/响应头三件套/自适应限流 AIMD/配额 = budget]）/ 工程映射：**限流器 = agent 的自动刹车——画像（检测段）+ 限流（执行段）+ SOAR = 毫秒级闭环** / 热点：**12/15 首个活不过 Chrome 死线窗口日（P-256 证书到期前被拒 = fixed ≠ sliding window 现实版）**·**NemesIIS CVE-2026-142748 补丁满一周（928 任务攻击密度 = 配额生效就被压回人类速度）**·**Salt Security 2H 2026：仅 17.5% 组织能自动阻止异常 agent = 刹车缺口**·**ipthreat.net 万节点算术（单维度配额分布式必瞎 · 全局预算唯一兜底）**·**ARTEX 僵尸网络 LLM jacking（昂贵端点按成本配额）** / 面试技巧：Q1 四层骨架[per-IP → per-凭证[PFN] → 全局 SWC[botnet] → 端点成本] + Q2 选型表 + 令牌桶 vs 漏桶 + Q3 17.5% 刹车缺口 + Q4 Redis 失败矩阵[fail-open/closed · 热点 key · Redis TIME] + Q5 限流管正常/熔断管异常/配额管总量·金句「**单点配额可以被一万个节点绕过，全局预算不行。**」）
- 🔥 [Day 193（Misra-Gries + Count-Min Sketch = 机器速度防御的第二块标准件）/ Week 31 Day 2](week31/2026-12-14-streaming-topk-attacker-profile.md)（**MG 三步 update[命中+1/空位开新=1/满表全体−1 归零出局] + 双保证[f(x)>N/(k+1)⟹必在候选集｜count≤f≤count+N/(k+1)] + CMS d×w 计数阵取 min 单侧上界[w=⌈e/ε⌉ d=⌈ln(1/δ)⌉·P(高估>εN)≤δ] / Go 实测：10 万来源 100 万事件 k=99 → 漏检线 10000 实测漏检 0；CMS ε=0.001 δ=0.01 → 106KB 最大高估 358≤界 1000 全 est≥true；内存省 25 倍（2.7MB→107.8KB）**（MG 欠计证明骨架[每次全体−1 ↔ k+1 元素各一次] / 组合打法 = MG 出候选键 + CMS 出估计值 = Redis Top-K·DataSketches 同款 / 三坑[CMS 枚举不出键不能直接答 Top-K/MG 新元素忘丢弃/turnstile 崩 → Count Sketch]·进阶六连[Space-Saving 超计直出排名/滑动窗口 5 分钟分片快照/分布式逐格相加/Count Sketch 无偏支持删除/HLL 补全基数四件套/HeavyKeeper 交换机级]）/ 工程映射：**黑名单回答认不认识你，画像回答你现在多活跃——AI agent 928 任务行为密度 = 把自己钉进草图候选集的速度** / 热点：**NemesIIS CVE-2026-142748（CVSS 9.8）Artex agentic AI 13 小时 65 政府实体 81 台美国政府服务器 webshell · 31 台系统级 · ≥928 任务 >1/分钟**·**PFN 12/14 开发者凭证被盗 48h 外传源码（AI 平台凭证缺口 · 未授权 AI-agent 监控 52.2% +9.4pt = 机器身份画像刚需）**·**「2026 网络安全走向自主化」盘点（OpenAI agent 自主攻击 Hugging Face）**·**ZeroSSL 12/14 迁 P-384** / 面试技巧：Q1 五层骨架[复合键防 AI 轮换] + Q2 选型表[MG=保守面试官/CMS=夸张内鬼/SS=直接给排名的裁判] + Q3 PFN 机器身份画像[CMS 只高估不低估 = 对律师可说的保证] + Q4 分辨率认知[N/(k+1) 以下不承诺，换键逼攻击者进分辨率] + Q5 近似四件套[BF/CMS/HLL/Theta]·金句「**攻击者 13 小时打 928 个任务的速度，恰恰是把他们自己钉进草图候选集的速度。**」）
- 🔥 [Day 192 — 布隆过滤器（Bloom Filter = 机器速度防御的内存闸门 = Week 31「AI 攻防工程化」开营）/ Week 31 Day 1](week31/2026-12-13-bloom-filter-machine-speed-gate.md)（**位数组 + k 哈希 + 双哈希技巧 g_i = h1+i·h2（Kirsch-Mitzenmacher）+ 无假阴性保证 / O(k) 增查·Go 实测：n=1 万 p=1% → m=95851 bits≈12KB k=7，实测假阳性 1.01% vs 理论 1.00%**（两公式 m=⌈−n·ln p/(ln2)²⌉·k=⌈(m/n)·ln2⌉ + 假阳性率推导骨架 / 三坑[BF 直接拒流量要验票层/哈希不独立/定容不留余量 → Scalable BF]·进阶六连[Counting BF 删除/Cuckoo 95% 负载+取回元素/Scalable BF 位或扩容/Chrome Safe Browsing 两段式/集合 OR-AND 情报合并/agent 调用毫秒闸门]）/ 工程映射：**漏拦是事故、误拦是事故率 = 提名-验票哲学的内存极限形态** / 热点：**财新封面拦截 +800% + 360 AI 钓鱼站 7000+/周（黑名单规模三数量级跳变 = BF 扩容动机）**·**FBI ARTEX <3h + CISA 五框架点名（决策段不能成瓶颈）**·**2026 昇腾开源大会 12/12：DeepSeek/Kimi/MiniMax + verl 原生共建（agent-arena 底座进国产算力生态）**·**马斯克 12/11：agent token 消耗 2-3 年内 = 人类 1000 倍（机器间流量判定成本趋零）** / 面试技巧：边缘网关四层骨架 + 不对称性论证 + 机器速度三段图 + 扩容三策 + 选型表·金句「**能在 12KB 里装下整个黑名单的指纹，才是机器速度防御的起点。**」）
2. 点 👁️ **Watch** 接收每日更新通知(推荐选 "Releases only" 或 "All Activity")
3. 每天 20:42 来看当日更新,或等 GitHub 通知推送
4. 按周推进,周六复盘这周的内容
5. 面试前一周,快速过一遍 `memory/interview-prep.md` 的进度索引

> 💬 **真实的每日更新** - 不是一次性写完的题库,是真的每天都在 push 新内容。你可以看 [commit 历史](https://github.com/albert-lv/interview-prep/commits/main) 验证。

### 方式二:按需查阅

| 你想找 | 去哪看 |
|---|---|
| 某道算法题 | `weekXX/YYYY-MM-DD-topic.md` |
| 某个面试考点速查 | 当日的「面试技巧」章节 |
| 系统学习某主题 | 按周顺序阅读,主题集中 |
| 学习进度追踪 | `memory/interview-prep.md` |
| Agent 工具技巧 | `agent-tips/2026/MM/YYYY-MM-DD-agent-tips.md` |

### 方式三:本地跑代码

```bash
git clone https://github.com/albert-lv/interview-prep.git
cd interview-prep/week10
gcc 2026-08-10-io-models.c -o io_demo && ./io_demo
```

---

## 💡 内容特色

### 1. 算法题 = 面试现场复刻

不只是 LeetCode 题解,而是:
- **题目变种** - 面试官常问的 follow-up
- **边界 case** - 那些你面试时会漏掉的 corner case
- **复杂度分析** - 时间 + 空间,还要能说清楚为什么

示例(Day 66 - 滑动窗口最大值):
> 💬 **面试官**:单调队列还能优化吗?
>
> 🎯 **你**:可以,如果数据流是无限的,用双端队列维护窗口内递减序列,均摊 O(1)。如果要求第 k 大而不是最大,可以改用两个堆......

### 2. 面试技巧 = 话术模板

不是背书,是可复用的「回答框架」:

- **epoll 为什么比 select 快?** → 三层回答模板(数据结构 + 触发机制 + 无遍历)
- **TCP 为什么三次握手?** → 「信道可靠性 + 防止旧连接初始化」双角度
- **Redis 单线程为什么快?** → 「纯内存 + IO 多路复用 + 避免上下文切换」三件套

### 3. 代码 = 可运行 + 有注释

```c
// 边缘触发(ET)模式下必须循环读到 EAGAIN
while ((n = read(fd, buf, sizeof(buf))) > 0) {
    // 处理数据...
}
if (n == -1 && errno == EAGAIN) {
    // 正常读完,等待下一次 epoll_wait
}
// ❌ 常见坑:ET 模式只读一次,数据会粘在内核缓冲区!
```

---

## 📊 进度追踪

当前进度：**Week 31 Day 195 · 熔断与自适应限流（Circuit Breaker 三态 + AIMD = 机器速度防御的急救与自动开方 🔥）**（✅ 三态状态机[CLOSED→OPEN 失败触线｜OPEN→HALF-OPEN sleep window 到期·惰性迁移｜HALF-OPEN 限量探针 inFlight<successThreshold] / AIMD[epoch 无错 +α(1-2)·出错 ×β(0.5-0.7)] + Netflix 梯度算法[gradient=RTT_noload/RTT_actual·滑动最小值+queueSize] / Go 实测虚拟时钟四场景：A 5 连失败 OPEN + 10 次 503 零阻塞 + 61s 后 2 探针自动恢复 CLOSED · B AIMD sawtooth 围绕容量 50 收敛 · C 容量 150→50 骤降 3 epoch 从 115 收敛 ~50 vs 静态等人改配置 · D sleep 到期 1000 请求惊羊群只放行 2 探针 / 三坑[half-open 不限量惊羊群/4xx 误计失败/定时器迁移 → 惰性迁移]·进阶六连[滑窗错误率 vs 连续失败双模式/per-backend vs per-tenant 粒度/熔断先于重试·retry budget 20%/梯度算法细节/多级熔断串联 = LiteLLM Redis 熔断降级 Postgres/混沌三指标 MTTR·误熔断率·应熔未熔] + 财新 AI 安全焦虑第三周[孙东：AI 让渗透从数周变半小时 = 恢复也必须按分钟计 · 今年勒索超 800 起 vs 去年 534 起] + 摩根大通 11/16 中断 + 渣打 45h = fast-fail 缺位的代价[任一路径熔断第一次超时就 OPEN，45 小时烧的是「没有 fast-fail」的复利] + NemesIIS CVE-2026-142748 补丁周+1 = 第二波复扫窗口[防御系统自保护：检测管道也要装熔断] + LiteLLM 官方 Redis 熔断博客 + Anthropic 韧性指南 = circuit breaker 成 AI 网关标配 + 「限流管正常、熔断管异常、自适应管『正常在漂移』」）·**Day 196（Week 31 Day 5）周四 2026-12-17 待开始**（机器速度防御第五课[候选：混沌工程与故障注入 / API 安全网关 WAF 层 / LLM 网关成本熔断]·时事前瞻：12/17 Lutnick 作证今天到 · FAR 12/19 截止倒计时 2 天 · 富士康 12/19 赎金死线 2 天 · NemesIIS 第二波复扫窗口进行中 · 英伟达 PwC 去留是否落定）

**更新记录**：已连续更新 **195** 天
详细进度见 [`memory/interview-prep.md`](memory/interview-prep.md)。

---

---

## 🤝 欢迎加入 / 一起打卡

这个仓库最初是个人学习笔记,但好东西值得分享。

- ⭐ **Star = 组队信号** - 每天来看新内容的人不止你一个
- 🐛 **发现错误?** 提 Issue 或 PR
- 📝 **有面试真题想补充?** 欢迎贡献
- 👀 **想看看是不是真的每天更新?** [查看 commit 历史](https://github.com/albert-lv/interview-prep/commits/main)

> 由 [albert-lv](https://github.com/albert-lv) 维护,**每日自动推送** + 不定期手动加餐。
>
> **不是一次性项目,是每天都在长的活文档。** 🔥

---

## 📜 License

MIT - 内容可自由使用,转载请注明出处。
