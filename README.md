# 🎯 Interview Prep - 每天一道题,六周拿下大厂 Offer

[![Progress](https://img.shields.io/badge/进度-Week%2032%20Day%20199-blue)](./memory/interview-prep.md)
[![Daily Update](https://img.shields.io/badge/🔥%20每日更新-已连续%20199%20天-success)](https://github.com/albert-lv/interview-prep/commits/main)
[![Last Commit](https://img.shields.io/github/last-commit/albert-lv/interview-prep/main?label=上次更新)](https://github.com/albert-lv/interview-prep/commits/main)
[![Topics](https://img.shields.io/badge/覆盖-算法%20%7C%20OS%20%7C%20网络%20%7C%20系统设计-orange)]()

> **不是收藏夹吃灰,是真的每天都在更新。**
>
> 每天 20:42 自动推送:一道算法题 + 一页面试速查。跟着走,6 周后你会感谢自己。
>
> 🎉 **连续更新 199 天，从未中断！**

---

## 📌 这是什么?

一个 **每天更新、结构清晰、直接可用** 的面试准备仓库。

| 特性 | 说明 |
|---|---|
| 🔄 **每日双更** | 早上 Agent 工具技巧，晚上算法 + 面试考点，**已连续更新 199 天** |
| 📅 **6 周系统计划** | 不是零散刷题,按主题递进(DP → 数据结构 → 网络 → 系统设计) |
| 🎤 **面试导向** | 每道题带「面试官会怎么问」+「一句话速答」 |
| ✅ **可运行代码** | 不是伪代码,是能直接 `gcc` 或 `go run` 的 |

### 今日更新（Day 199 · 2026-12-20 · Week 32 Day 1 · 开营 🔥）— 序贯概率比检验（SPRT = Wald Sequential Probability Ratio Test，Agent 评测的早停引擎）+ Week 32「Agent 评测与红队规模化」开营 — **AgentOrdeal（arXiv 2612.25601，12/15）：可复现 Agent 安全评测基准 = 红队报告变可复跑工程对象** × **《SoK: Security Benchmarking for Autonomous AI Agents》（12/4）：benchmark 分数 ≠ 上线安全性** × **Evaluation Cards（arXiv 2612.25066，12/16）：模型/prompt/judge 版本 + 种子 + 预算全锁 = 没有 eval card 的分数约等于朋友圈截图** × **雀巢 $8000 万勒索案：攻击者公布死线 = 12/26（下周六）——每份 eval 记录都是「合理注意义务」的法庭举证** × **德勤 12/11 确认工资系统事件：9/21 入侵潜伏 81 天 = 「评测频率」本身是安全指标（AI 检测组织 51 天发现 vs 无 241 天）** × **NIST CAISI：定制攻击任务劫持成功率 81% vs 基线 11%，同任务试 25 次成功率 57%→80% = 单轮评测的安全感是幻觉** × **Anthropic 工程指南：单试 75% 的 agent 3/3 全过仅 42%（=0.75³=0.422）· tau-bench pass^8 < 25%** × **Reuters 12/11「AI 债务狂欢震动信贷市场」$7000 亿资本开支 = 评测预算第一个被问：能不能少跑几次？** = 「每一分钱都花在改变结论概率上。」 - 🔥 [SPRT 序贯检验器 / Week 32 开营](week32/2026-12-20-sprt-sequential-evaluation.md) — 算法题「设计 Agent 评测的序贯判定器」= **Wald SPRT[LLR 增量更新：成功 +log(p₁/p₀) · 失败 +log((1−p₁)/(1−p₀))] + 预注册阈值[A=log((1−β)/α) 上轨 · B=log(β/(1−α)) 下轨] + 无差异区诚实烧钱 + MaxN 截断 / Go 实测四场景：A 真实 p=0.80 达标率 96.2% @平均 n=31.3（中位 24）· 边界 p=0.60 误判 4.3% ≤ 5% · 无差异区 p=0.70 平均 n=49.2 最烧样本 · B 固定 n=54 vs SPRT 省 10–48%（成本 $2.70 → $1.40–1.55/判定）· C naive peeking 假阳性 0.225 = 4.5× 膨胀 vs SPRT 0.048 贴脸 · D pass³ 池化估计 Jensen 低估 7.3% + CI 覆盖率 95%→84% 塌陷 vs 任务级无偏 + 95.7%**（三坑[peeking 用固定 n 阈值 = 假阳性 ×4.5 / attempt 当 i.i.d. = 覆盖率塌陷 + 乐观偏 / 事后挪判定线 = garden of forking paths]·进阶六连[mSPRT·α-spending 连续监控合法化 / Thompson sampling 红队预算分配 = SPRT 守门员 bandit 前锋 / pass^k delta 方差放大 k²p^(2k−2) 倍 / 与成本熔断联动 = 统计早停 × 预算早停 / eval card = 评测的混沌工程 / SPRT 天花板 = 单假设+流式+预算敏感的最优解]）·工程映射 = **评测规模化 = 统计纪律 × 预算纪律 × 可复现纪律（SPRT 是把「每分钱花在改变结论概率上」写成代码）**·面试技巧：**Q1 五层骨架[任务集资产(git 快照+难度元数据) → 执行沙箱(run provenance 四元组) → 判定双层(judge 锁版+5% 人类抽检 SLO 90%) → 统计决策(SPRT 唯一结论入口 · pass^k 任务级 CI · BH-FDR) → 报告审计(eval card + WORM) · 金句「评测平台第一性原理不是打分，是举证」]** + **Q2 五概念对比[benchmark=高考 · eval=体检 · red team=实战演习 · chaos=消防演练 · 统计纪律=成绩单防伪水印 · 微软 AIRT lesson 3「red teaming is not safety benchmarking」]** + **Q3 NIST 81%/57%→80% 三层[静态题库防不住进化攻击 = 红队产出反哺任务集 / 非平稳输出报分布不报一次跑分 / 重试成功率单列 = 无脑重试是攻击放大器]** + **Q4 老板「跑 3 次就上线」四步[摆 42% 数字 / 降配截断 SPRT 30 行 / $0.10 vs 一次事故 ≥$10k 期望值 / 快速通道可以但没有记录不行]** + **Q5 judge 循环依赖四层[承认同族盲区 → 异族 judge + 锁版校准(漂移>2pt 双报) + 人类锚定 / judge 评 k=3 取多数纳入 CI / judge 是 speedup 不是 source of truth ·「错的是让 LLM 拥有终审权」]**·金句「**评测规模化的敌人不是算力，是统计学债务。**」**想看今天的内容?直接点上面 👆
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
> 🔥 **当前状态**：Week 32「Agent 评测与红队规模化」**开营 🔥（Day 199 序贯概率比检验 SPRT = Agent 评测的早停引擎 ✓ · Wald 序贯检验 + LLR 增量 O(1) + 预注册阈值 A/B + 无差异区诚实烧钱 · Go 实测：固定 n=54 → SPRT 平均 27.9–48.7 省 10–48% · naive peeking 假阳性 0.225 = 4.5× 膨胀 vs SPRT 0.048 · pass³ 池化 Jensen 低估 7.3% + CI 覆盖率 95%→84% 塌陷 = 「任务才是最小 i.i.d. 单元」· 一句话主线：统计学债务是评测规模化的头号敌人——peeking 偷来的显著性、judge 同族的默契、attempt 冒充的样本量，每一笔都连本带利还在线上事故里 · 呼应 AgentOrdeal 可复现基准（12/15）+ Evaluation Cards 锁版纪律（12/16）+ SoK「benchmark 分数 ≠ 上线安全性」（12/4）+ NIST 定制攻击 81% vs 11% · 试 25 次 57%→80% + Anthropic 75%→42% + tau-bench pass^8<25% + 雀巢 $80M 勒索 12/26 死线 = 每份 eval card 都是法庭举证 + 德勤 81 天潜伏 = 评测频率本身是安全指标 + Reuters「AI 债务震动信贷市场」= 评测预算之争）**。上一周：Week 31「AI 攻防工程化」**已收官 🏁（Day 192-198 ✓ · 六道防线：BF 闸门 → 画像 → 限流 → 熔断 → 混沌 → 成本熔断 → 共享时间底座 = 「六道防线，一本账」）**。上上周：Week 30「PQC 迁移工程化」**已收官 🏁（Day 186-191 ✓）**。**每日更新从未中断，连续 199 天。**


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
- 🔥 [Day 199 — 序贯概率比检验（SPRT = Wald Sequential Probability Ratio Test，Agent 评测的早停引擎）+ Week 32「Agent 评测与红队规模化」开营 / Week 32 Day 1](week32/2026-12-20-sprt-sequential-evaluation.md)（**Wald SPRT[LLR 增量更新：成功 +log(p₁/p₀) · 失败 +log((1−p₁)/(1−p₀))] + 预注册阈值[A=log((1−β)/α) 上轨 · B=log(β/(1−α)) 下轨] + 无差异区诚实烧钱 + MaxN 截断 / Go 实测四场景：A 真实 p=0.80 达标率 96.2% @平均 n=31.3（中位 24）· 边界 p=0.60 误判 4.3% ≤ 5% · 无差异区 p=0.70 平均 n=49.2 最烧样本 / B 固定 n=54 vs SPRT 省 10–48%（$2.70 → $1.40–1.55/判定）/ C naive peeking 假阳性 0.225 = 4.5× 膨胀 vs SPRT 0.048 贴脸 / D pass³ 池化 Jensen 低估 7.3% + CI 覆盖率 95%→84% 塌陷 vs 任务级无偏 + 95.7%**（三坑[peeking 假阳性 ×4.5/attempt 当样本 = 覆盖率塌陷/事后挪线]·进阶六连[mSPRT·α-spending/Thompson sampling 红队预算/pass^k 方差放大/成本熔断联动/eval card = 评测混沌工程/SPRT 天花板]）/ 工程映射：**评测规模化 = 统计纪律 × 预算纪律 × 可复现纪律** / 热点：**AgentOrdeal 可复现基准（arXiv 12/15）**·**SoK：benchmark 分数 ≠ 上线安全性（12/4）**·**Evaluation Cards：无 eval card 的分数 = 朋友圈截图（12/16）**·**雀巢 $80M 勒索公布死线 12/26 + 德勤潜伏 81 天**·**NIST：定制攻击劫持率 81% vs 基线 11%·试 25 次 57%→80%**·**Anthropic：单试 75% → 3/3 全过仅 42% · tau-bench pass^8<25%**·**AI 债务震动信贷市场（Reuters 12/11）= 评测预算之争** / 面试技巧：Q1 五层骨架[任务资产→沙箱 provenance→判定双层→SPRT 唯一结论入口→eval card WORM·「评测平台第一性原理是举证」] + Q2 五概念对比[高考/体检/实战演习/消防演练/防伪水印·「red teaming is not safety benchmarking」] + Q3 NIST 三层[静态题库失效→报分布不报一次跑分→重试成功率单列] + Q4 老板「跑 3 次就上线」四步[42% 数字/降配 SPRT/$0.10 vs ≥$10k/通道可以没记录不行] + Q5 judge 循环依赖四层[异族 judge/锁版校准/人类锚定/judge 是 speedup 不是 source of truth]·金句「**评测规模化的敌人不是算力，是统计学债务。**」Week 32 🔥 开营（199 SPRT 序贯判定 → 明天 Day 200 🎉 里程碑））
- 🔥 [Day 198 — 分层滑动窗口聚合器（Hierarchical Window Aggregator = 六道防线共享的时间底座）+ Week 31 收官混合模拟面试 / Week 31 Day 7](week31/2026-12-19-hierarchical-window-aggregator-finale.md)（**分层环形桶[秒 60×1s→分 60×1m→时 24×1h] + 惰性旋转[格子复用·无后台线程] + 每层独立视图 / Go 实测：A q(10s)=10·q(60s)=60·q(90s混合)=120 vs 真实 90（精度边界：误差 ≤1 分桶）·守恒 131 零丢失 / B 内存恒定 1152B vs 滑窗日志 1.6GB（138 万倍）/ C 1e7 Add 旋转 ≈1.017/Add（均摊 O(1) 实测）/ D 全链路 127 ns/请求·路**（三坑[精度边界当 bug/多次取 now/后台旋转线程]·进阶六连[Timing Wheel 同构/可合并性一票否决/处理时间+高估保守/内存换精度/快照合并喂混沌/全局底座无热点]）/ 工程映射：**六件盔甲共用底座：BF 口径/CMS 窗/SWC 精确版/熔断错误率/混沌配额/成本速度+存量——4 份冗余 map → 1.2KB 常量** / 热点：**富士康赎金死线 = 今天（12/19 · $15M · 55GB）**·**四州起诉 9 家 AI 公司（12/18）：10% 算力安全研究 = 合规进司法时代**·**OpenAI×Anthropic 密码学弱点声明 → PQC 提前 2027H1（Week 30 现实兑现）**·**FBI <3 小时入侵 + 马里兰紧急状态 + 樟宜 170 万护照** / 面试技巧：Q1 五层骨架[规格→底座→挂载（禁自建窗口）→合并→审计] + Q2 四结构对比[打卡机/会计/打折会计/大楼水表] + Q3 勒索响应 = 窗口语言[先开窗口看数据 → 窗口定动作粒度 → 快照种子重放复盘] + Q4 单点质疑四步[承认 → 底座三件套 → 失效矩阵在挂载层 → 混沌自验证] + Q5 防御数学本质[攻击是流防御是窗 · 三参数 · 2026 不对称在窗口外]·金句「**六道防线，一本账。**」Week 31 🏁 毕业（192 BF 闸门 → 193 画像 → 194 限流 → 195 熔断 → 196 混沌 → 197 成本熔断 → 198 时间底座））
- 🔥 [Day 197 — LLM 网关成本熔断（按 $ 计量的熔断器 = 预授权账本 + 成本速度熔断 + 分层预算树 = 机器速度防御的财务防线）/ Week 31 Day 6](week31/2026-12-18-cost-circuit-breaker.md)（**预授权-结算对账[est=in×price+max_out×price→held 冻结→settle finally 返还] + 成本速度熔断[$/min 滑窗 vs 计划速度×k · latch 人工复位] + 分层预算树原子扣减[两段式全查全扣] + mid-stream cancellation[chunk 级计费越线即断] / Go 实测：A 不结算 125/200 假拒·held $4.95 锁死 $5 / B runaway $2/min → 熔断 t=20s 烧 $0.70 vs 日预算 $100（143×）vs 账单滞后 $240（343×）/ C 四层树原子校验 held 零变化 / D 流式 $3.01 → t=3s 断流 $0.40（省 87%）**（三坑[post-pay 账单滞后 $15,400/不结算 held 假死/成本熔断自动半开=批准烧钱]·进阶六连[TrueFoundry mid-stream/Runyard tokens-per-task-completion/BAGEN 47%/预算树按财务分层+三策略/Lua·单 writer·claim-based/熔断器信任根 = LiteLLM 投毒]）/ 工程映射：**账单是证人（T+1），熔断器是警察（20s）；成本信号 = 唯一 CFO+SRE 双关心的安全指标** / 热点：**双死线明天（FAR+富士康）**·**Uber 4 个月烧完全年 AI 预算 $2.5M–$10M/月**·**Google key $15,400 = 「对账滞后 = 证人不是熔断器」**·**恶意 router 抽 $500k · LiteLLM 投毒 = 执行点自身攻击面**·**BAGEN 47% 模型自觉不可信**·**agents 79% token 需求 · 26% 企业看懂账单** / 面试技巧：Q1 五层[定价估算→账本(finally)→预算树(Lua)→速度熔断(latch)→对账] + Q2 预扣 vs 事后扣 + OWASP 判词 + Q3 Uber 三层兜底 + Q4 CEO 四步[独立池→降级链→签字→天花板] + Q5 单价降账单涨 = Jevons 四层归因·金句「**账单是证人，熔断器是警察。**」）
- 🔥 [Day 196 — 混沌工程与故障注入（Reservoir Sampling 蓄水池抽样 + 爆炸半径控制 = 机器速度防御的定期消防演习）/ Week 31 Day 5](week31/2026-12-17-chaos-engineering-fault-injection.md)（**Algorithm R[流式未知总量·一遍扫描·O(m) 内存·归纳证明 P(入选)=m/n] + 分层爆炸半径[AZ 配额 cap=1·依赖组禁双杀 = Day 191 并查集分组反向用] + A-Res 加权[key=u^(1/w)·P(i)=w_i/Σw] / Go 四场景实测：A 均匀性 n=1 万·m=3·2 万次重复 → 频次 ≈ Poisson(6)·卡方/自由度 0.99 · B 5AZ×cap1 万次实验 0 次同 AZ 双杀 · C 快照采样 0.5% 选中已终止实例（TOCTOU）vs 流式 0 · D 核心实例 w=0.01 被抽中占比 0.00667% vs 理论 0.01010%**（三坑[快照独立随机三连错(重复/竞态/全量内存)/忘排除 opt-out 保护名单 = Day 192 BF 反向用法/种子不可复现无法审计]·进阶六连[工程升级版 = seed hash 分位采样·可复现可分布式可预告/A-Res 证明骨架/分层抽样降方差/稳态假设五步循环 = 假设必须可证伪/AgentChaos 四维故障矩阵[crash·omission·value × content·tool_calls]·依赖组当 stratum 禁双杀]）/ 工程映射：**攻击侧已工业化 → 混沌实验是唯一对称武器；防御系统自己也要进实验室（kill 限流器 → 熔断器兜底吗）** / 热点：**Lutnick 作证=今天（12/17 参议院银行委员会）**·**DoorDash 12/3 AI 攻击 + HIBP 2.739 亿邮箱 + FBI PSA I-120526-PSA 点名 ARTEX = 攻击机器速度化**·**Cloudflare 12/8-12/10 谣言案 = 假 CVE 条目 + AI 复读 1600 帖/h = 情报层故障注入现实版**·**CrowdStrike 12/7：human-guided LLM agent 用 Apereo CAS RCE 三天打穿三家偷 TOTP seeds/Kerberos keytabs**·**AgentChaos（ASE 2026）：65 配置 pass@1 −50pp·截断误诊率 4.3% · ReliabilityBench：限流 = agent 最大故障源** / 面试技巧：Q1 混沌猴五层[库存流→BF opt-out 过滤→分层蓄水池抽样→护栏五件套(时间窗/并发1/abort/SLO 自动停止/审计)→稳态验证] + Q2 五概念对比[混沌工程=假设驱动学科 ⊃ 故障注入=工具·压测=容量·监控=被动·GameDay=组织仪式] + Q3 Apereo/DoorDash/ARTEX = 混沌从可选变必选 + Q4 PM 拆招四步[承认→护栏五件套→收益账本(渣打 45h vs 几百次演习)→渐进路线+否决权] + Q5 agent 混沌三差异[认知层故障(content 截断 HTTP 200 最毒)/pipeline 最脆·iterative 最韧·韧性是工程属性非模型属性/防御自混沌闭环]·金句「**监控告诉你系统活着，混沌工程告诉你系统死的时候什么样。**」）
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

当前进度：**Week 32 Day 199 · 序贯概率比检验（SPRT = Agent 评测的早停引擎 · Wald 序贯检验 · LLR 增量 O(1) · 预注册阈值 A/B · 越确定停越早 · 固定 n=54 → SPRT 平均 27.9–48.7 省 10–48% · naive peeking 假阳性 4.5× 膨胀实测 · pass^k 任务级 i.i.d. = 池化 Jensen 低估 7.3% + CI 覆盖率 95%→84% 塌陷 🔥）**（✅ Wald SPRT[LLR 增量更新：成功 +log(p₁/p₀) · 失败 +log((1−p₁)/(1−p₀))] + 预注册阈值[A=log((1−β)/α) 上轨 · B=log(β/(1−α)) 下轨] + 无差异区诚实烧钱 + MaxN 截断 / Go 实测四场景：A 真实 p=0.80 达标率 96.2% @平均 n=31.3（中位 24）· 边界 p=0.60 误判 4.3% ≤ 5% · 无差异区 p=0.70 平均 n=49.2 最烧样本 · B 固定 n=54 vs SPRT 省 10–48%（成本 $2.70 → $1.40–1.55/判定）· C naive peeking 假阳性 0.225 = 4.5× 膨胀 vs SPRT 0.048 贴脸 · D pass³ 池化估计 Jensen 低估 7.3% + CI 覆盖率 95%→84% 塌陷 vs 任务级无偏 + 95.7% / 三坑[peeking 用固定 n 阈值/attempt 当 i.i.d. 样本/事后挪判定线]·进阶六连[mSPRT·α-spending 连续监控合法化/Thompson sampling 红队预算分配/pass^k delta 方差放大/与成本熔断联动 = 统计早停 × 预算早停/eval card = 评测的混沌工程/SPRT 天花板] + 工程映射 = 评测规模化 = 统计纪律 × 预算纪律 × 可复现纪律·「每一分钱都花在改变结论概率上」）·**Week 32「Agent 评测与红队规模化」开营 🔥（Day 199 SPRT 序贯判定 ✓ · 本周主题：评测规模化 = 统计 × 预算 × 可复现三条纪律 · 呼应 AgentOrdeal 12/15 可复现基准 + Evaluation Cards 12/16 + NIST 81% vs 11% + Anthropic 75%→42% + 雀巢 12/26 死线举证 + 德勤 81 天潜伏）**·上一周：Week 31「AI 攻防工程化」**已收官 🏁（Day 192-198 ✓ · 六道防线：BF 闸门 → 画像 → 限流 → 熔断 → 混沌 → 成本熔断 → 共享时间底座）**。**每日更新从未中断，连续 199 天。**

**更新记录**：已连续更新 **199** 天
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
