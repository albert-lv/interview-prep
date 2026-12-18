# 🎯 Interview Prep - 每天一道题,六周拿下大厂 Offer

[![Progress](https://img.shields.io/badge/进度-Week%2031%20Day%20197-blue)](./memory/interview-prep.md)
[![Daily Update](https://img.shields.io/badge/🔥%20每日更新-已连续%20197%20天-success)](https://github.com/albert-lv/interview-prep/commits/main)
[![Last Commit](https://img.shields.io/github/last-commit/albert-lv/interview-prep/main?label=上次更新)](https://github.com/albert-lv/interview-prep/commits/main)
[![Topics](https://img.shields.io/badge/覆盖-算法%20%7C%20OS%20%7C%20网络%20%7C%20系统设计-orange)]()

> **不是收藏夹吃灰,是真的每天都在更新。**
>
> 每天 20:42 自动推送:一道算法题 + 一页面试速查。跟着走,6 周后你会感谢自己。
>
> 🎉 **连续更新 197 天，从未中断！**

---

## 📌 这是什么?

一个 **每天更新、结构清晰、直接可用** 的面试准备仓库。

| 特性 | 说明 |
|---|---|
| 🔄 **每日双更** | 早上 Agent 工具技巧，晚上算法 + 面试考点，**已连续更新 197 天** |
| 📅 **6 周系统计划** | 不是零散刷题,按主题递进(DP → 数据结构 → 网络 → 系统设计) |
| 🎤 **面试导向** | 每道题带「面试官会怎么问」+「一句话速答」 |
| ✅ **可运行代码** | 不是伪代码,是能直接 `gcc` 或 `go run` 的 |

### 今日更新（Day 197 · 2026-12-18 · Week 31 Day 6）— LLM 网关成本熔断（按 $ 计量的熔断器 = 预授权账本 + 成本速度熔断 + 分层预算树 = 机器速度防御的财务防线）— 🔥 **双死线=明天**（FAR Council 12/19 截止 + 富士康赎金死线：勒索 = 终极失控账单，runaway agent = 日常版）** × **Uber 2026 AI 预算 4 个月烧完（$2.5M–$10M/月 · per-seat 定价在 token 计量下破产）+ Google key 泄露 $15,400（账单滞后拖慢检测与执行 → 「对账落后几小时的支出计数器是证人，不是熔断器」· OWASP AISVS C9.1）+ 恶意 LLM router 一单抽走 $500k + LiteLLM PyPI 投毒 40min（预算执行点自身 = 攻击面）= 成本防线必须是 runtime 标配** × **BAGEN benchmark：前沿模型预算自校准上限仅 47%（r=0.35）→ 「agent 自觉」靠不住，执行必须在 runtime** × **2026 现实：agents 占 token 需求 79% · 单任务 20-25× · 仅 26% 企业看懂 AI 账单（KPMG）** = 「账单是证人，熔断器是警察。」 - 🔥 [LLM 网关成本熔断 / Week 31 Day 6](week31/2026-12-18-cost-circuit-breaker.md) — 算法题「设计按 $ 计量的成本熔断器」= **预授权-结算对账[最坏情况估算 est=in×price+max_out×price → held 冻结 → settle finally 返还] + 成本速度熔断[滑动窗口 $/min vs 计划速度×k · latch 人工复位 = 财务签字点] + 分层预算树原子扣减[org→team→agent→task 两段式：先全查后全扣] + mid-stream cancellation[流式按 chunk 计费越线即断] / Go 实测四场景：A 只扣不结 → held $4.95 锁死 $5 预算 125/200 假拒 · 预扣+结算返还 73%（3.6×）· B runaway loop $2/min：速度熔断 t=20s 到场烧 $0.70 vs 日预算 $100（143×）vs 账单滞后 $240（343×）· C 四层树 req2 被 task 层拒 → 原子性校验 held 零变化 · D 流式潜在 $3.01 → t=3s 断流实结 $0.40（省 87%）**（三坑[post-pay 账单滞后（$15,400）/不结算返还 held 假死/成本熔断做成自动半开 = 批准继续烧钱]·进阶六连[TrueFoundry mid-stream cancellation 堵流式漏洞/Runyard tokens-per-task-completion 第二熔断信号/BAGEN 47% 模型自觉不可信/预算树按财务责任分层+每层三策略[硬拒/降级链/排队]/分布式原子扣减 Lua·单 writer·claim-based/熔断器自身信任根 = LiteLLM 投毒教训]）·工程映射 = **账单是证人（T+1 忏悔），熔断器是警察（20s 到场）；成本信号是唯一 CFO 和 SRE 都关心的安全指标；速度对称性：攻击/失控进入机器速度 → 防线全信号实时化**·面试技巧：**Q1 成本控制系统五层[定价估算层 → 账本层(finally settle) → 分层预算树(Lua 原子) → 速度熔断层(latch+webhook) → 对账审计层]** + **Q2 预扣 vs 事后扣对比表 + OWASP 判词背诵** + **Q3 Uber 三层兜底[定价模型失效 → 速度错配 → agent 行为层] + 26% 可见性地板** + **Q4 CEO agent 不拦四步[独立预算池 → 降级链 → latch=签字动作 → 天花板不换]** + **Q5 单价降 2.17× 账单反涨 = Jevons paradox 四层归因[需求弹性/上下文复利/缓存盲区/组织盲区]·金句「**账单是证人，熔断器是警察；预算不是月底的忏悔，是纳秒的准入。**」**想看今天的内容?直接点上面 👆**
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
> 🔥 **当前状态**：Week 30「PQC 迁移工程化」**已收官 🏁（Day 186 双轨证书覆盖时间线 = LC 986 区间列表交集 ✓ → Day 187 台账差分 = LCS / Edit Distance 运维版 ✓ → Day 188 排期覆盖 = 贪心区间覆盖 LC 1024 同族 ✓ → Day 189 覆盖监控 = 双堆流式监控 + 裸奔分钟数仪表盘 ✓ → Day 190 crypto-agility = 积图 Dijkstra 状态扩展 ✓ → Day 191 收官 = 并查集共享依赖分组 + 爆炸半径 + 混合模拟面试六站串讲 ✓ → 一句话主线：台账[有什么] → 时间线[何时裸奔] → 排期[先干什么] → 监控[现在裸奔吗] → 切换[从哪切到哪] → 分组[谁跟谁连坐]）**。本周：Week 31「AI 攻防工程化」**开营第 5 天 🔥（Day 192 布隆过滤器 = 机器速度防御的内存闸门 ✓ → Day 193 流式 Top-K 攻击者画像 = Misra-Gries + Count-Min Sketch ✓ → Day 194 令牌桶 + 滑动窗口限流 = 机器速度配额版 ✓ → Day 195 熔断与自适应限流 = circuit breaker 三态 + AIMD ✓ → Day 196 混沌工程与故障注入 = Reservoir Sampling 蓄水池抽样 + 分层爆炸半径控制 ✓ · agentic attack & machine-speed defense · 黑名单是静态防御、画像才是动态防御、限流是执行段、熔断是病态急救、混沌是定期消防演习 · 呼应财新 12/12 封面「AI 安全焦虑」+ FBI「以机器速度组织防御」+ NemesIIS CVE-2026-142748 Artex 13 小时 81 台服务器 + PFN 12/14 凭证泄露 + Salt Security 17.5% 自动刹车缺口 + 渣打 45h/摩根大通中断 = fast-fail 缺位的代价 + 12/17 Lutnick 作证 + DoorDash AI 攻击 2.739 亿邮箱 + Cloudflare 谣言案 = 情报层故障注入 + CrowdStrike human-guided LLM agent 打 Apereo + AgentChaos pass@1 −50pp = 杀死 agent 最多的故障叫限流 + Uber 4 个月烧完全年 AI 预算 + Google key $15,400 账单滞后 = 证人不是熔断器 + BAGEN 47% = 预算执行必须在 runtime）**。上一周：Week 29「安全运营工程化」**已收官 🏁（Day 180 凭证轮换拓扑排序 ✓ → Day 181 检测工程与信号关联 ✓ → Day 182 事件响应编排 ✓ → Day 183 内容密钥扫描 ✓ → Day 184 披露与合规 ✓ → Day 185 复盘收官 = 关键路径 + 混合模拟面试 ✓）**。上上周：Week 28「Multi-Agent 系统架构实战」已收官 🏁（Day 174 秘密传播 ✓ → Day 175 消息协议与安全通信 ✓ → Day 176 拜占庭容错与群体决策 ✓ → Day 177 信任金字塔全图 + 混合模拟面试 ✓ → Day 178 关键连接 Tarjan 割边 + 混沌测试 ✓ → Day 179 Aho-Corasick 攻击行为序列检测 + 评测规模化收官 ✓）。上上周：Week 27「推理成本与容量工程实战」已收官 🏁（LC 621 排队论·LC 1235 加权区间调度·成本-容量-路由一体化控制台 ✓）。**每日更新从未中断，连续 196 天。**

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
- 🔥 [Day 197 — LLM 网关成本熔断（按 $ 计量的熔断器 = 预授权账本 + 成本速度熔断 + 分层预算树 = 机器速度防御的财务防线）/ Week 31 Day 6](week31/2026-12-18-cost-circuit-breaker.md)（**预授权-结算对账[est=in×price+max_out×price→held 冻结→settle finally 返还] + 成本速度熔断[$/min 滑窗 vs 计划速度×k · latch 人工复位] + 分层预算树原子扣减[两段式全查全扣] + mid-stream cancellation[chunk 级计费越线即断] / Go 实测：A 不结算 125/200 假拒·held $4.95 锁死 $5 / B runaway $2/min → 熔断 t=20s 烧 $0.70 vs 日预算 $100（143×）vs 账单滞后 $240（343×）/ C 四层树原子校验 held 零变化 / D 流式 $3.01 → t=3s 断流 $0.40（省 87%）**（三坑[post-pay 账单滞后 $15,400/不结算 held 假死/成本熔断自动半开=批准烧钱]·进阶六连[TrueFoundry mid-stream/Runyard tokens-per-task-completion/BAGEN 47%/预算树按财务分层+三策略/Lua·单 writer·claim-based/熔断器信任根 = LiteLLM 投毒]）/ 工程映射：**账单是证人（T+1），熔断器是警察（20s）；成本信号 = 唯一 CFO+SRE 双关心的安全指标** / 热点：**双死线明天（FAR+富士康）**·**Uber 4 个月烧完全年 AI 预算 $2.5M–$10M/月**·**Google key $15,400 = 「对账滞后 = 证人不是熔断器」**·**恶意 router 抽 $500k · LiteLLM 投毒 = 执行点自身攻击面**·**BAGEN 47% 模型自觉不可信**·**agents 79% token 需求 · 26% 企业看懂账单** / 面试技巧：Q1 五层[定价估算→账本(finally)→预算树(Lua)→速度熔断(latch)→对账] + Q2 预扣 vs 事后扣 + OWASP 判词 + Q3 Uber 三层兜底 + Q4 CEO 四步[独立池→降级链→签字→天花板] + Q5 单价降账单涨 = Jevons 四层归因·金句「**账单是证人，熔断器是警察。**」）
- 🔥 [Day 196 — 混沌工程与故障注入（Reservoir Sampling 蓄水池抽样 + 爆炸半径控制 = 机器速度防御的定期消防演习）/ Week 31 Day 5](week31/2026-12-17-chaos-engineering-fault-injection.md)（**Algorithm R[流式未知总量·一遍扫描·O(m) 内存·归纳证明 P(入选)=m/n] + 分层爆炸半径[AZ 配额 cap=1·依赖组禁双杀 = Day 191 并查集分组反向用] + A-Res 加权[key=u^(1/w)·P(i)=w_i/Σw] / Go 四场景实测：A 均匀性 n=1 万·m=3·2 万次重复 → 频次 ≈ Poisson(6)·卡方/自由度 0.99 · B 5AZ×cap1 万次实验 0 次同 AZ 双杀 · C 快照采样 0.5% 选中已终止实例（TOCTOU）vs 流式 0 · D 核心实例 w=0.01 被抽中占比 0.00667% vs 理论 0.01010%**（三坑[快照独立随机三连错(重复/竞态/全量内存)/忘排除 opt-out 保护名单 = Day 192 BF 反向用法/种子不可复现无法审计]·进阶六连[工程升级版 = seed hash 分位采样·可复现可分布式可预告/A-Res 证明骨架/分层抽样降方差/稳态假设五步循环 = 假设必须可证伪/AgentChaos 四维故障矩阵[crash·omission·value × content·tool_calls]·依赖组当 stratum 禁双杀]）/ 工程映射：**攻击侧已工业化 → 混沌实验是唯一对称武器；防御系统自己也要进实验室（kill 限流器 → 熔断器兜底吗）** / 热点：**Lutnick 作证=今天（12/17 参议院银行委员会）**·**DoorDash 12/3 AI 攻击 + HIBP 2.739 亿邮箱 + FBI PSA I-120526-PSA 点名 ARTEX = 攻击机器速度化**·**Cloudflare 12/8-12/10 谣言案 = 假 CVE 条目 + AI 复读 1600 帖/h = 情报层故障注入现实版**·**CrowdStrike 12/7：human-guided LLM agent 用 Apereo CAS RCE 三天打穿三家偷 TOTP seeds/Kerberos keytabs**·**AgentChaos（ASE 2026）：65 配置 pass@1 −50pp·截断误诊率 4.3% · ReliabilityBench：限流 = agent 最大故障源** / 面试技巧：Q1 混沌猴五层[库存流→BF opt-out 过滤→分层蓄水池抽样→护栏五件套(时间窗/并发1/abort/SLO 自动停止/审计)→稳态验证] + Q2 五概念对比[混沌工程=假设驱动学科 ⊃ 故障注入=工具·压测=容量·监控=被动·GameDay=组织仪式] + Q3 Apereo/DoorDash/ARTEX = 混沌从可选变必选 + Q4 PM 拆招四步[承认→护栏五件套→收益账本(渣打 45h vs 几百次演习)→渐进路线+否决权] + Q5 agent 混沌三差异[认知层故障(content 截断 HTTP 200 最毒)/pipeline 最脆·iterative 最韧·韧性是工程属性非模型属性/防御自混沌闭环]·金句「**监控告诉你系统活着，混沌工程告诉你系统死的时候什么样。**」）
- 🔥 [Day 195 — 熔断与自适应限流（Circuit Breaker 三态 + AIMD = 机器速度防御的急救与自动开方）/ Week 31 Day 4](week31/2026-12-16-circuit-breaker-adaptive-limiting.md)（**三态状态机[CLOSED→OPEN 失败触线｜OPEN→HALF-OPEN sleep window 到期惰性迁移｜HALF-OPEN 限量探针 inFlight<successThreshold] + AIMD[每 epoch +α(1-2)·出错 ×β(0.5-0.7)] + Netflix 梯度算法[gradient=RTT_noload/RTT_actual·滑动最小值·+queueSize] / Go 实测虚拟时钟四场景：A 5 连失败 OPEN + 10 次 503 零阻塞 + 61s 后 2 探针恢复 CLOSED · B AIMD sawtooth 围绕容量 50 收敛 · C 容量 150→50 骤降 3 epoch 从 115 收敛到 ~50 vs 静态等人改配置 · D sleep 到期 1000 请求惊羊群只放行 2 探针**（三坑[half-open 不限量惊羊群/4xx 误计失败/定时器迁移 → 惰性迁移]·进阶六连[滑窗错误率 vs 连续失败双模式/per-backend vs per-tenant 粒度/熔断先于重试·retry budget 20%/梯度算法两工程细节/多级熔断串联 = LiteLLM Redis 熔断降级 Postgres/混沌三指标 MTTR·误熔断率·应熔未熔]）/ 工程映射：**限流管正常、熔断管异常、自适应管「正常在漂移」——超时是最贵的失败，fast-fail 把慢死换成快败** / 热点：**财新 AI 安全焦虑第三周（孙东：AI 让渗透从数周变半小时 = 恢复也必须按分钟计）**·**摩根大通 11/16 中断 + 渣打 45h = fast-fail 缺位的代价**·**NemesIIS 补丁周+1 = 第二波复扫窗口 = 防御系统自保护考题**·**LiteLLM 官方 Redis 熔断博客 + Anthropic 韧性指南 = 行业标配**·**倒计时：12/17 Lutnick 作证 · FAR 12/19 · 富士康赎金死线** / 面试技巧：Q1 五层骨架[入口自适应闸门 → 依赖熔断差异化 → 模型路由热更新 → 重试编排 budget 20% → 观测三指标] + Q2 四模式对比表[限流=门卫·熔断=急救员·重试=乐观主义者·降级=备胎] + Q3 渣打/摩根大通熔断三层[任一环节熔断影响面收敛 / 账务 fail-closed vs 查询降级缓存 / 半小时渗透 = 恢复按分钟计] + Q4 惊羊群四步[限量探针/jitter 打散/Retry-After 纪律/全局 SWC 兜底] + Q5 agent 流量与人类流量分开调[统计特性/故障语义/2026 落地 = bulkhead]·金句「**fast-fail 不是认输，是把抢救时间留给还治得好的部分。**」）
- 🔥 [Day 194 — 令牌桶 + 滑动窗口限流（机器速度配额版 = 机器速度防御的第三块标准件）/ Week 31 Day 3](week31/2026-12-15-token-bucket-rate-limit-quota.md)（**四种经典形态对比表[固定窗口 O(1) 边界 2× 突刺｜滑动窗口日志 O(log n) 精确｜加权滑动窗口计数器 O(1) 近似 est=prev×(1−elapsed/w)+curr｜令牌桶 C=突发上限 r=持续速率] / Go 实测虚拟时钟四场景：A 突发 30 放 10 · B 边界攻击固定窗口 200 失明 vs 滑窗 102 · C 1000 IP per-IP 放行 1000 失明 vs 全局 SWC 800 · D 凭证桶 10 放 3**（三坑[判定扣减原子性/单请求单 now/固定窗冒充滑窗]·进阶六连[分层判定顺序/热点 key 二次分桶/Redis+Lua/响应头三件套/自适应限流 AIMD/配额 = budget]）/ 工程映射：**限流器 = agent 的自动刹车——画像（检测段）+ 限流（执行段）+ SOAR = 毫秒级闭环** / 热点：**12/15 首个活不过 Chrome 死线窗口日（P-256 证书到期前被拒 = fixed ≠ sliding window 现实版）**·**NemesIIS CVE-2026-142748 补丁满一周（928 任务攻击密度 = 配额生效就被压回人类速度）**·**Salt Security 2H 2026：仅 17.5% 组织能自动阻止异常 agent = 刹车缺口**·**ipthreat.net 万节点算术（单维度配额分布式必瞎 · 全局预算唯一兜底）**·**ARTEX 僵尸网络 LLM jacking（昂贵端点按成本配额）** / 面试技巧：Q1 四层骨架[per-IP → per-凭证[PFN] → 全局 SWC[botnet] → 端点成本] + Q2 选型表 + 令牌桶 vs 漏桶 + Q3 17.5% 刹车缺口 + Q4 Redis 失败矩阵[fail-open/closed · 热点 key · Redis TIME] + Q5 限流管正常/熔断管异常/配额管总量·金句「**单点配额可以被一万个节点绕过，全局预算不行。**」）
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

当前进度：**Week 31 Day 197 · LLM 网关成本熔断（按 $ 计量的熔断器 = 预授权账本 + 成本速度熔断 + 分层预算树 🔥）**（✅ 预授权-结算对账[est=in×price+max_out×price→held 冻结→settle finally 返还] / 成本速度熔断[$/min 滑窗 vs 计划速度×k·latch 人工复位 = 财务签字点] + 分层预算树原子扣减[org→team→agent→task 两段式全查全扣] + mid-stream cancellation[流式按 chunk 计费越线即断] / Go 实测四场景：A 只扣不结 → held $4.95 锁死 $5 · 125/200 假拒 vs 结算返还 73%（3.6×）· B runaway $2/min → 熔断 t=20s 烧 $0.70 vs 日预算 $100（143×）vs 账单滞后 $240（343×）· C 四层树 req2 拒绝原子性校验 held 零变化 · D 流式潜在 $3.01 → t=3s 断流 $0.40（省 87%）/ 三坑[post-pay 账单滞后 = Google key $15,400/不结算返还 held 假死/成本熔断做成自动半开 = 批准继续烧钱]·进阶六连[TrueFoundry mid-stream cancellation 堵流式漏洞/Runyard tokens-per-task-completion 第二熔断信号/BAGEN 47% 模型自觉不可信 → runtime 执行/预算树按财务责任分层 + 每层三策略[硬拒/降级链/排队]/分布式原子扣减 Lua·单 writer·claim-based/熔断器自身信任根 = LiteLLM PyPI 投毒 40min] + 双死线明天[12/19 FAR Council + 富士康赎金死线] + Uber 2026 AI 预算 4 个月烧完[$2.5M–$10M/月 · per-seat 定价破产] + Google key $15,400 = 「对账滞后 = 证人不是熔断器」+ 恶意 LLM router 抽 $500k + BAGEN 预算校准 47% + agents 79% token 需求 · 仅 26% 企业看懂 AI 账单[KPMG] + 「账单是证人，熔断器是警察」）·**Day 198（Week 31 收官）周六 2026-12-19 待开始**（六标准件串讲 + 混合模拟面试 · 收官日恰逢双死线：FAR 12/19 + 富士康 12/19 赎金死线 = 勒索响应 = 收官案例 · Week 32 主题前瞻[AI 网关工程化深水区 / Agent 评测与红队规模化 / 推理成本优化第二季]）

**更新记录**：已连续更新 **197** 天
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
