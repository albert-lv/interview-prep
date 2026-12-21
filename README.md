# 🎯 Interview Prep - 每天一道题,六周拿下大厂 Offer

[![Progress](https://img.shields.io/badge/进度-Week%2032%20Day%20200-blue)](./memory/interview-prep.md)
[![Daily Update](https://img.shields.io/badge/🔥%20每日更新-已连续%20200%20天-success)](https://github.com/albert-lv/interview-prep/commits/main)
[![Last Commit](https://img.shields.io/github/last-commit/albert-lv/interview-prep/main?label=上次更新)](https://github.com/albert-lv/interview-prep/commits/main)
[![Topics](https://img.shields.io/badge/覆盖-算法%20%7C%20OS%20%7C%20网络%20%7C%20系统设计-orange)]()

> **不是收藏夹吃灰,是真的每天都在更新。**
>
> 每天 20:42 自动推送:一道算法题 + 一页面试速查。跟着走,6 周后你会感谢自己。
>
> 🎉 **连续更新 200 天，从未中断！**

---

## 📌 这是什么?

一个 **每天更新、结构清晰、直接可用** 的面试准备仓库。

| 特性 | 说明 |
|---|---|
| 🔄 **每日双更** | 早上 Agent 工具技巧，晚上算法 + 面试考点，**已连续更新 200 天** |
| 📅 **6 周系统计划** | 不是零散刷题,按主题递进(DP → 数据结构 → 网络 → 系统设计) |
| 🎤 **面试导向** | 每道题带「面试官会怎么问」+「一句话速答」 |
| ✅ **可运行代码** | 不是伪代码,是能直接 `gcc` 或 `go run` 的 |

### 今日更新（Day 200 🎉 里程碑 · 2026-12-21 · Week 32 Day 2）— 生成式红队编排引擎（Thompson Sampling 攻击面调度 + SPRT 攻击成功率序贯监控 = SPRT 守门员 · TS 前锋）— **财新 12/21 头条：Anthropic 拦截预训练研究遭抵制（12/18 Sam McCandlish《扩大我们对AI研究的安全防护》）= 红队自动化的能力扩散治理** × **财新 12/19 ARTEX 解密：新韩银行 15h26min 才发现 + 自动换 IP 打崩人工响应 = 攻击侧编排早已上线** × **AWS：月产 1.8 万 CVE · 攻击拦截 Q1 68万→Q3 620万（+800%）** × **Dreadnode Crucible 21.4 万次攻击：自动化 69.5% vs 手工 47.6% 但仅 5.2% 用自动化 · 手工成功快 5.2× = 自动化赢规模 手工赢创意** × **arXiv 2605.04019 生成式红队：Llama Scout 85% ASR 零人工代码 数周→数小时** × **收购潮四连：OpenAI/Promptfoo · Fortinet/Virtue AI · A10/TrojAI · Vanta/Pillar = 平台化已成共识** = 「你的对手是学习系统，你的红队也必须是。」 - 🔥 [生成式红队编排引擎 / Week 32 Day 2](week32/2026-12-21-generative-red-team-orchestration.md) — 算法题「TS 调度 + SPRT 监控 + 成本感知」= **Beta 后验采样 argmax（成本感知除 cost = ScopeJudge 思想）+ SPRT 逐面早停（H0 p≤0.05 打不动 / H1 p≥0.30 可利用 · 判 H1 转人工复现）+ Discounted TS γ=0.95 修非平稳 / Go 实测四场景：A TS 953.5 vs 轮询 387.5 发现（+146.1% · 91% 预算压 p=0.50 面）· B 朴素 TS 后半场 56.7% 打已修补面（后验翻转 +972 步）vs DTS γ=0.95 后半场 +71% · 数值坑 Gamma(ε) 欠流 NaN 99.2% 粘死 arm0 / C 真 p=0.30 平均 10 次判可利用（漏报 4.60%）· 固定 n=20 省 49% / D 0.829 vs 14.47 发现/$（×17.4）**（三坑[轮询当调度 = 闭眼撒钱/朴素 TS 非平稳粘死 + Gamma 采样 NaN/SPRT 临场挪线]·进阶六连[LLM 变异算子 × TS = 生成式全链路 / Contextual TS 特征先验 / SPRT 判 H1 ≠ 确认需人工签名 / EXP3 对抗 bandit 对手也是学习系统 / held-out 集防编排器过拟合 / campaign 预算树 + 成本熔断 latch 复用]）·工程映射 = **红队规模化 = 调度（TS/EXP3）× 判定（SPRT）× 成本（cost-aware）；瓶颈从来不是算法是编排意识**·面试技巧：**Q1 五层骨架[攻击面资产版本化 → TS/DTS 调度 → SPRT 判定 → 成本预算树 → WORM 审计反哺 ·「红队平台第一性原理不是攻击，是排队」]** + **Q2 三模式对比[手工 pentest / 自动化攻击库 / 生成式 agentic · 自动化 69.5% vs 手工 47.6% 仅 5.2% 用]** + **Q3 ARTEX 三层[对手是学习系统 → EXP3/DTS 写进假设 / TTC 时间线喂检测基线 = SPRT 判定速度即检测目标延迟 / 红队 agent OPSEC + 目标白名单]** + **Q4 误伤质疑四步[承认 → 硬闸门白名单/沙箱/WORM → SPRT 判 H1 转人工 / latch 人工复位 → 对价换可观测性]** + **Q5 红队引擎 vs 评测引擎四层[reward 不同（发现数 vs 置信度）/ 对手模型不同（对抗 vs 平稳）/ 停止条件不同（预算线 vs 判定线）/ campaign card = eval card 另一面]**·金句「**你的对手是一个学习系统，所以你的红队也必须是一个学习系统。**」**想看今天的内容?直接点上面 👆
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
> 🔥 **当前状态**：Week 32「Agent 评测与红队规模化」**开营第 2 天 🔥（Day 199 序贯概率比检验 SPRT = Agent 评测的早停引擎 ✓ → Day 200 🎉 生成式红队编排引擎 TS 调度 + SPRT 监控 + 成本感知 ✓ · Wald 序贯检验 + LLR 增量 O(1) + 预注册阈值 A/B + 无差异区诚实烧钱 · Go 实测：固定 n=54 → SPRT 平均 27.9–48.7 省 10–48% · naive peeking 假阳性 0.225 = 4.5× 膨胀 vs SPRT 0.048 · pass³ 池化 Jensen 低估 7.3% + CI 覆盖率 95%→84% 塌陷 = 「任务才是最小 i.i.d. 单元」· 一句话主线：统计学债务是评测规模化的头号敌人——peeking 偷来的显著性、judge 同族的默契、attempt 冒充的样本量，每一笔都连本带利还在线上事故里 · 呼应 AgentOrdeal 可复现基准（12/15）+ Evaluation Cards 锁版纪律（12/16）+ SoK「benchmark 分数 ≠ 上线安全性」（12/4）+ NIST 定制攻击 81% vs 11% · 试 25 次 57%→80% + Anthropic 75%→42% + tau-bench pass^8<25% + 雀巢 $80M 勒索 12/26 死线 = 每份 eval card 都是法庭举证 + 德勤 81 天潜伏 = 评测频率本身是安全指标 + Reuters「AI 债务震动信贷市场」= 评测预算之争）**。上一周：Week 31「AI 攻防工程化」**已收官 🏁（Day 192-198 ✓ · 六道防线：BF 闸门 → 画像 → 限流 → 熔断 → 混沌 → 成本熔断 → 共享时间底座 = 「六道防线，一本账」）**。上上周：Week 30「PQC 迁移工程化」**已收官 🏁（Day 186-191 ✓）**。**每日更新从未中断，连续 200 天 🎉。**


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
- 🔥 [Day 200 🎉 里程碑 — 生成式红队编排引擎（Thompson Sampling 攻击面调度 + SPRT 攻击成功率序贯监控 = SPRT 守门员 · TS 前锋 · Week 32 Day 2）](week32/2026-12-21-generative-red-team-orchestration.md)（**Beta 后验采样 argmax（成本感知除 cost = ScopeJudge 思想）+ SPRT 逐面早停（H0 p≤0.05 打不动 / H1 p≥0.30 可利用 · 判 H1 转人工复现）+ Discounted TS γ=0.95 修非平稳 / Go 实测四场景：A TS 953.5 vs 轮询 387.5 发现（+146.1% · 91% 预算压 p=0.50 面）/ B 朴素 TS 后半场 56.7% 打已修补面（后验翻转 +972 步）vs DTS γ=0.95 后半场 +71% · 数值坑 Gamma(ε) 欠流 NaN 99.2% 粘死 arm0 / C 真 p=0.30 平均 10 次判可利用（漏报 4.60%）· 固定 n=20 省 49% / D 0.829 vs 14.47 发现/$（×17.4）**（三坑[轮询当调度 = 闭眼撒钱/朴素 TS 非平稳粘死 + Gamma 采样 NaN/SPRT 临场挪线]·进阶六连[LLM 变异算子 × TS = 生成式全链路 / Contextual TS / SPRT 判 H1 ≠ 确认需人工签名 / EXP3 对抗 bandit 对手也是学习系统 / held-out 集防编排器过拟合 / campaign 预算树 + 成本熔断 latch 复用]）/ 工程映射：**红队规模化 = 调度（TS/EXP3）× 判定（SPRT）× 成本（cost-aware）；瓶颈从来不是算法是编排意识** / 热点：**财新 12/21 头条：Anthropic 拦截预训练研究遭抵制（12/18）= 能力扩散治理**·**财新 12/19 ARTEX 解密：新韩银行 15h26min + 自动换 IP = 攻击侧编排实战**·**AWS：月 1.8 万 CVE · 攻击拦截 Q1 68万→Q3 620万**·**Crucible 21.4 万次攻击：自动化 69.5% vs 手工 47.6% 仅 5.2% 用 · 手工快 5.2×**·**arXiv 2605.04019 生成式红队 85% ASR 零人工代码**·**收购潮四连 OpenAI/Fortinet/A10/Vanta** / 面试技巧：Q1 五层骨架[攻击面资产版本化→TS/DTS 调度→SPRT 判定→成本预算树→WORM 审计反哺·「红队平台第一性原理是排队」] + Q2 三模式对比[手工/自动化攻击库/生成式 agentic] + Q3 ARTEX 三层[EXP3/DTS 假设对手学习 / TTC 喂检测基线 / 红队 OPSEC 白名单] + Q4 误伤四步[承认→硬闸门→SPRT 判 H1 转人工→对价可观测性] + Q5 红队引擎 vs 评测引擎四层[reward/对手模型/停止条件/campaign card = eval card 另一面]·金句「**你的对手是一个学习系统，所以你的红队也必须是一个学习系统。**」🎉 连续第 200 天）
- 🔥 [Day 199 — 序贯概率比检验（SPRT = Wald Sequential Probability Ratio Test，Agent 评测的早停引擎）+ Week 32「Agent 评测与红队规模化」开营 / Week 32 Day 1](week32/2026-12-20-sprt-sequential-evaluation.md)（**Wald SPRT[LLR 增量更新：成功 +log(p₁/p₀) · 失败 +log((1−p₁)/(1−p₀))] + 预注册阈值[A=log((1−β)/α) 上轨 · B=log(β/(1−α)) 下轨] + 无差异区诚实烧钱 + MaxN 截断 / Go 实测四场景：A 真实 p=0.80 达标率 96.2% @平均 n=31.3（中位 24）· 边界 p=0.60 误判 4.3% ≤ 5% · 无差异区 p=0.70 平均 n=49.2 最烧样本 / B 固定 n=54 vs SPRT 省 10–48%（$2.70 → $1.40–1.55/判定）/ C naive peeking 假阳性 0.225 = 4.5× 膨胀 vs SPRT 0.048 贴脸 / D pass³ 池化 Jensen 低估 7.3% + CI 覆盖率 95%→84% 塌陷 vs 任务级无偏 + 95.7%**（三坑[peeking 假阳性 ×4.5/attempt 当样本 = 覆盖率塌陷/事后挪线]·进阶六连[mSPRT·α-spending/Thompson sampling 红队预算/pass^k 方差放大/成本熔断联动/eval card = 评测混沌工程/SPRT 天花板]）/ 工程映射：**评测规模化 = 统计纪律 × 预算纪律 × 可复现纪律** / 热点：**AgentOrdeal 可复现基准（arXiv 12/15）**·**SoK：benchmark 分数 ≠ 上线安全性（12/4）**·**Evaluation Cards：无 eval card 的分数 = 朋友圈截图（12/16）**·**雀巢 $80M 勒索公布死线 12/26 + 德勤潜伏 81 天**·**NIST：定制攻击劫持率 81% vs 基线 11%·试 25 次 57%→80%**·**Anthropic：单试 75% → 3/3 全过仅 42% · tau-bench pass^8<25%**·**AI 债务震动信贷市场（Reuters 12/11）= 评测预算之争** / 面试技巧：Q1 五层骨架[任务资产→沙箱 provenance→判定双层→SPRT 唯一结论入口→eval card WORM·「评测平台第一性原理是举证」] + Q2 五概念对比[高考/体检/实战演习/消防演练/防伪水印·「red teaming is not safety benchmarking」] + Q3 NIST 三层[静态题库失效→报分布不报一次跑分→重试成功率单列] + Q4 老板「跑 3 次就上线」四步[42% 数字/降配 SPRT/$0.10 vs ≥$10k/通道可以没记录不行] + Q5 judge 循环依赖四层[异族 judge/锁版校准/人类锚定/judge 是 speedup 不是 source of truth]·金句「**评测规模化的敌人不是算力，是统计学债务。**」Week 32 🔥 开营（199 SPRT 序贯判定 → 明天 Day 200 🎉 里程碑））
- 🔥 [Day 198 — 分层滑动窗口聚合器（Hierarchical Window Aggregator = 六道防线共享的时间底座）+ Week 31 收官混合模拟面试 / Week 31 Day 7](week31/2026-12-19-hierarchical-window-aggregator-finale.md)（**分层环形桶[秒 60×1s→分 60×1m→时 24×1h] + 惰性旋转[格子复用·无后台线程] + 每层独立视图 / Go 实测：A q(10s)=10·q(60s)=60·q(90s混合)=120 vs 真实 90（精度边界：误差 ≤1 分桶）·守恒 131 零丢失 / B 内存恒定 1152B vs 滑窗日志 1.6GB（138 万倍）/ C 1e7 Add 旋转 ≈1.017/Add（均摊 O(1) 实测）/ D 全链路 127 ns/请求·路**（三坑[精度边界当 bug/多次取 now/后台旋转线程]·进阶六连[Timing Wheel 同构/可合并性一票否决/处理时间+高估保守/内存换精度/快照合并喂混沌/全局底座无热点]）/ 工程映射：**六件盔甲共用底座：BF 口径/CMS 窗/SWC 精确版/熔断错误率/混沌配额/成本速度+存量——4 份冗余 map → 1.2KB 常量** / 热点：**富士康赎金死线 = 今天（12/19 · $15M · 55GB）**·**四州起诉 9 家 AI 公司（12/18）：10% 算力安全研究 = 合规进司法时代**·**OpenAI×Anthropic 密码学弱点声明 → PQC 提前 2027H1（Week 30 现实兑现）**·**FBI <3 小时入侵 + 马里兰紧急状态 + 樟宜 170 万护照** / 面试技巧：Q1 五层骨架[规格→底座→挂载（禁自建窗口）→合并→审计] + Q2 四结构对比[打卡机/会计/打折会计/大楼水表] + Q3 勒索响应 = 窗口语言[先开窗口看数据 → 窗口定动作粒度 → 快照种子重放复盘] + Q4 单点质疑四步[承认 → 底座三件套 → 失效矩阵在挂载层 → 混沌自验证] + Q5 防御数学本质[攻击是流防御是窗 · 三参数 · 2026 不对称在窗口外]·金句「**六道防线，一本账。**」Week 31 🏁 毕业（192 BF 闸门 → 193 画像 → 194 限流 → 195 熔断 → 196 混沌 → 197 成本熔断 → 198 时间底座））
- 🔥 [Day 197 — LLM 网关成本熔断（按 $ 计量的熔断器 = 预授权账本 + 成本速度熔断 + 分层预算树 = 机器速度防御的财务防线）/ Week 31 Day 6](week31/2026-12-18-cost-circuit-breaker.md)（**预授权-结算对账[est=in×price+max_out×price→held 冻结→settle finally 返还] + 成本速度熔断[$/min 滑窗 vs 计划速度×k · latch 人工复位] + 分层预算树原子扣减[两段式全查全扣] + mid-stream cancellation[chunk 级计费越线即断] / Go 实测：A 不结算 125/200 假拒·held $4.95 锁死 $5 / B runaway $2/min → 熔断 t=20s 烧 $0.70 vs 日预算 $100（143×）vs 账单滞后 $240（343×）/ C 四层树原子校验 held 零变化 / D 流式 $3.01 → t=3s 断流 $0.40（省 87%）**（三坑[post-pay 账单滞后 $15,400/不结算 held 假死/成本熔断自动半开=批准烧钱]·进阶六连[TrueFoundry mid-stream/Runyard tokens-per-task-completion/BAGEN 47%/预算树按财务分层+三策略/Lua·单 writer·claim-based/熔断器信任根 = LiteLLM 投毒]）/ 工程映射：**账单是证人（T+1），熔断器是警察（20s）；成本信号 = 唯一 CFO+SRE 双关心的安全指标** / 热点：**双死线明天（FAR+富士康）**·**Uber 4 个月烧完全年 AI 预算 $2.5M–$10M/月**·**Google key $15,400 = 「对账滞后 = 证人不是熔断器」**·**恶意 router 抽 $500k · LiteLLM 投毒 = 执行点自身攻击面**·**BAGEN 47% 模型自觉不可信**·**agents 79% token 需求 · 26% 企业看懂账单** / 面试技巧：Q1 五层[定价估算→账本(finally)→预算树(Lua)→速度熔断(latch)→对账] + Q2 预扣 vs 事后扣 + OWASP 判词 + Q3 Uber 三层兜底 + Q4 CEO 四步[独立池→降级链→签字→天花板] + Q5 单价降账单涨 = Jevons 四层归因·金句「**账单是证人，熔断器是警察。**」）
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

当前进度：**Week 32 Day 200 🎉 里程碑 · 生成式红队编排引擎（Thompson Sampling 攻击面调度 + SPRT 攻击成功率序贯监控 · Beta 后验采样 argmax · 成本感知 score=sample/cost = ScopeJudge 思想 · Discounted TS γ=0.95 修非平稳 · 真 p=0.30 平均 10 次判定可利用 · 0.829 vs 14.47 发现/$ ×17.4 · Gamma(ε) 欠流 NaN 数值坑 🔥）**（✅ TS 调度 + SPRT 监控 + 成本感知三层架构 / Go 实测四场景：A TS 953.5 vs 轮询 387.5（+146.1%·91% 预算压 p=0.50 面）/ B 朴素 TS 非平稳粘死（56.7% 打已修补面·后验翻转 +972 步）→ DTS γ=0.95 后半场 +71% / C 真 p=0.30 平均 10 次判可利用（漏报 4.60% ≤ 5%）· 固定 n=20 省 49% / D 0.829 vs 14.47 发现/$（×17.4）= ScopeJudge 成本感知门控价值实测 + 三坑[轮询当调度/朴素 TS 粘死 + Gamma NaN/SPRT 临场挪线]·进阶六连[LLM 变异算子 × TS = 生成式全链路/Contextual TS/SPRT 判 H1 ≠ 确认需人工签名/EXP3 对抗 bandit/held-out 防过拟合/campaign 预算树 + 成本熔断 latch] + 工程映射 = 红队规模化 = 调度 × 判定 × 成本·「对手是学习系统，红队也必须是」）·**Week 32「Agent 评测与红队规模化」开营第 2 天 🔥（Day 199 SPRT 序贯判定 ✓ → Day 200 生成式红队编排 ✓ · 一句话主线：SPRT 管判不判 = 守门员，TS 管打哪 = 前锋，ARTEX 自动换 IP 一个动作打崩新韩银行 15h26min 人工响应 = 攻击侧编排早已上线，防守红队再用手工排期表 = 单方面裸奔 · 呼应 财新 12/21 Anthropic 拦截预训练研究遭抵制 = 能力扩散治理 + 财新 12/19 ARTEX 解密 + Crucible 21.4 万次攻击 69.5% vs 47.6% 仅 5.2% 用自动化 + arXiv 2605.04019 85% ASR 零人工代码 + 收购潮四连 OpenAI/Fortinet/A10/Vanta + 雀巢 12/26 死线倒计时 5 天）**·上一周：Week 31「AI 攻防工程化」**已收官 🏁（Day 192-198 ✓ · 六道防线：BF 闸门 → 画像 → 限流 → 熔断 → 混沌 → 成本熔断 → 共享时间底座）**。**每日更新从未中断，连续 200 天 🎉。**

**更新记录**：已连续更新 **200** 天 🎉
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
