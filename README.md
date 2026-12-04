# 🎯 Interview Prep - 每天一道题,六周拿下大厂 Offer

[![Progress](https://img.shields.io/badge/进度-Week%2029%20Day%20183-blue)](./memory/interview-prep.md)
[![Daily Update](https://img.shields.io/badge/🔥%20每日更新-已连续%20183%20天-success)](https://github.com/albert-lv/interview-prep/commits/main)
[![Last Commit](https://img.shields.io/github/last-commit/albert-lv/interview-prep/main?label=上次更新)](https://github.com/albert-lv/interview-prep/commits/main)
[![Topics](https://img.shields.io/badge/覆盖-算法%20%7C%20OS%20%7C%20网络%20%7C%20系统设计-orange)]()

> **不是收藏夹吃灰,是真的每天都在更新。**
>
> 每天 20:42 自动推送:一道算法题 + 一页面试速查。跟着走,6 周后你会感谢自己。
>
> 🎉 **连续更新 183 天，从未中断！**

---

## 📌 这是什么?

一个 **每天更新、结构清晰、直接可用** 的面试准备仓库。

| 特性 | 说明 |
|---|---|
| 🔄 **每日双更** | 早上 Agent 工具技巧，晚上算法 + 面试考点，**已经连续更新 183 天** |
| 📅 **6 周系统计划** | 不是零散刷题,按主题递进(DP → 数据结构 → 网络 → 系统设计) |
| 🎤 **面试导向** | 每道题带「面试官会怎么问」+「一句话速答」 |
| ✅ **可运行代码** | 不是伪代码,是能直接 `gcc` 或 `go run` 的 |

### 今日更新（Day 183 · 2026-12-04 · Week 29 Day 4 🔑 内容密钥扫描日）— 内容密钥扫描（滑动窗口 + 增量熵 = 静态分析三件套之熵检测层：字符集分桶 tokenize·熵公式变形 H = log2(L) − Σc·log2c/L·O(1) 增量·极大段合并·O(m)）/ 内容密钥扫描日 × 🔥 **NSA 连夜警告 + 八大公司联合声明（12/3：NSA 敦促立即加速 PQC 迁移「对手已在囤密文」·Anthropic 格密码理论研究动摇 ML-KEM/ML-DSA 结构格信心·Amazon/Anthropic/Apple/Cloudflare/Google/Microsoft/OpenAI/Oracle 联合声明·Cloudflare CEO「Do not ignore this. Yes, we were briefed on something. It's a big deal.」）** × **2026 密钥扫描工具大洗牌（Gitleaks 进维护模式转向 Betterleaks·TruffleHog verification-first 狂飙：800+ detectors + 11/4 已验证 140 万活跃凭证 + 免费吊销计划 + Enterprise 10 月版 Focused S3 Scanning·GitGuardian AI Hooks 拦截 AI 编码 agent 上下文[Claude Code/Cursor/Codex/Mistral Vibe]·GitHub 11/2 Secret Protection 拆独立付费 add-on·Together AI 泄露源头 = AI agent 提交凭证到公开仓库）** × **re:Invent 2026 收官日（12/4：Matt Wood keynote 余波·agent 越多上下文凭证越多 = 扫描输入端机器速度化）** = 「已知密钥用 AC 抓形状，未知密钥用熵抓随机性，真假用验证定生死——扫描清单的尽头是资产台账：你的台账答得出『我们用了多少 ML-KEM』吗？」 - 🔥 [内容密钥扫描（滑动窗口 + 增量熵）/ 内容密钥扫描日](week29/2026-12-04-content-secret-scanning-static-analysis-trio.md) — 算法题「密钥扫描器熵检测层：候选提取 → 定长滑窗熵扫描 → 极大段合并」= **熵公式变形 H = log2(L) − (1/L)·Σc·log2(c) → T=Σc·log2c 每步只动两项 → O(1)/步·全程 O(m)**（Go 实测五样本教学：随机 32 字符 token H=5.00 命中 / AKIAIOSFODNN7EXAMPLE 模式层命中但熵仅 3.68 漏检 = 两层互补铁证 / UUID 被连字符拆碎 tokenize 淘汰 / 40 位 hex SHA 熵≈3.9 天然免疫 = 字符集免费白名单 / 英文句子天然低熵·三坑：0×log0=NaN 静默清零/熵上限 = log2(L) 不是 log2|Σ| = 阈值天花板联合设计/log2 vs ln 差 1.4427 倍·进阶六连：多窗口 L∈{20,32,40,64,96} 变长密钥/字符集归一化 H/log2|Σ| 分桶阈值表/结构白名单前置[UUID semver] 先正则放再统计/与 AC 串联 = BM 提名-验票凭证版[AC=P0 直推·熵=P1 验证队列·在线验证限速+缓存]/对抗规避 = 拼接拆分需污点分析 = 说出工具边界/SIMD 字节分类 + clTerm 查表 + mmap 流式）·工程映射 = **三件套分层串联漏斗**（模式层抓已知[快准窄]·熵层抓未知[广噪 O(m)]·验证层定生死[--only-verified]·每层为下一层降负·NSA 警告意义 = 扫描清单尽头是凭证资产台账[crypto inventory] = PQC 迁移第一步）·热点：**NSA PQC 警告 + Anthropic 格密码研究 + 八大公司联合声明（12/3·PBS 12/4 头条：迁移第一步 = 答出我们到底用了什么算法）**·**工具大洗牌（Gitleaks 维护模式→Betterleaks/TruffleHog 140 万已验证活跃凭证/GitGuardian AI Hooks = AI agent 上下文新泄露面/Together AI = agent 提交凭证公开仓库）** / 面试技巧：crypto inventory 设计题五层骨架（扫描层三件套盘点[代码/CI 日志/镜像/S3/KMS] → 依赖层拓扑序 → 优先级[敏感度×暴露面] → hybrid 双轨 → 台账差分监控）+ 工具选型三连问（维护状态？/命中之后做什么？/威胁模型更新了吗？）+ 密钥泄露五步流程（发现→验证[活跃？]→吊销轮换[Day 180 拓扑序]→历史清除[卫生≠安全]→暴露面评估[明天 Day 184 主场]）+ 误报治理三层话术（数学：log2(L) 天花板 + 字符集归一化/结构：正则白名单先放/系统：分层漏斗 ≠ 烧 API 配额在 UUID 上）·金句「**扫描清单的尽头是资产台账——因为连加密算法本身都会过期。**」**想看今天的内容?直接点上面 👆**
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
> 🔥 **当前状态**：Week 29「安全运营工程化」**Day 4 进行中 🔑**（Day 180 凭证轮换拓扑排序 ✓ → Day 181 检测工程与信号关联 ✓ → Day 182 事件响应编排 = 多战役并行响应调度 ✓ → Day 183 内容密钥扫描 = 滑动窗口 + 增量熵 ✓ → Day 184 待开始：披露与合规）。上一周：Week 28「Multi-Agent 系统架构实战」已收官 🏁（Day 174 秘密传播 ✓ → Day 175 消息协议与安全通信 ✓ → Day 176 拜占庭容错与群体决策 ✓ → Day 177 信任金字塔全图 + 混合模拟面试 ✓ → Day 178 关键连接 Tarjan 割边 + 混沌测试 ✓ → Day 179 Aho-Corasick 攻击行为序列检测 + 评测规模化收官 ✓）。上上周：Week 27「推理成本与容量工程实战」已收官 🏁（LC 621 排队论·LC 1235 加权区间调度·成本-容量-路由一体化控制台 ✓）。**每日更新从未中断，连续 183 天。**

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
agent-tips/   # 每日 Agent 工具技巧(Claude Code / Kimi Code / Windsurf)
memory/       # 进度追踪 & 学习笔记
```

**最新内容**（倒序）：
- 🔑 [Day 183 — 内容密钥扫描（滑动窗口 + 增量熵 = 静态分析三件套之熵检测层：字符集分桶·H = log2(L) − Σc·log2c/L·O(1) 增量·极大段合并·O(m)）/ 内容密钥扫描日](week29/2026-12-04-content-secret-scanning-static-analysis-trio.md)（**熵公式变形 + 滑动窗口增量维护：T=Σc·log2c 每步只动两项 → O(1)/步·O(m) 全程**（Go 实测五样本：随机 32 字符 token H=5.00 命中 / AKIA 示例密钥模式层命中但熵仅 3.68 漏检 = 两层互补铁证 / UUID 拆碎淘汰 / hex SHA 熵上限 4.0 天然免疫 / 英文低熵免疫·三坑：0×log0=NaN/熵上限=log2(L) 阈值天花板/log2 vs ln 差 1.4427 倍·进阶：多窗口变长密钥/字符集归一化/结构白名单前置/AC 串联 = BM 提名-验票凭证版/拼接拆分 = 污点分析边界/SIMD + 查表 + mmap） / 工程映射：**三件套分层串联漏斗**（模式层[快准窄] → 熵层[广噪 O(m)] → 验证层[--only-verified 定生死]·每层为下一层降负） / 热点：**NSA 连夜警告 + 八大公司联合声明（12/3：立即加速 PQC 迁移·Anthropic 格密码研究动摇 ML-KEM/ML-DSA·Cloudflare CEO「Do not ignore this. Yes, it's a big deal.」）**·**2026 工具大洗牌（Gitleaks 维护模式→Betterleaks·TruffleHog 11/4 已验证 140 万活跃凭证·GitGuardian AI Hooks 拦 AI agent 上下文·GitHub 拆 Secret Protection 独立付费）**·**re:Invent 收官日（agent 上下文凭证 = 机器速度泄露面）** / 面试技巧：crypto inventory 五层设计（三件套盘点 → 拓扑序依赖 → 优先级 → hybrid 双轨 → 台账差分）+ 工具选型三连问 + 密钥泄露五步（发现→验证活跃→拓扑序轮换→历史清除 = 卫生→暴露面评估）+ 误报治理三层话术（数学天花板/结构白名单/分层漏斗）·金句「**扫描清单的尽头是资产台账——因为连加密算法本身都会过期。**」）
- 🚨 [Day 182 — 多战役并行响应调度（时间线扫描 + 双堆 = 事件响应编排的算法内核：severity 大顶堆分诊·忙碌小顶堆跳表·离散事件模拟·抢占 = 调度版 escalation·aging 防饿死·O(n log n)）/ 事件响应编排日](week29/2026-12-03-incident-response-orchestration-parallel-scheduling.md)（**时间线扫描 + 双堆：就绪大顶堆（severity）+ 忙碌小顶堆（完工时刻）+ free 计数·释放先于派活·空转跳表 = 离散事件模拟精髓·O(n log n)**（Go 实测 SOC 一天 6 事件 2 小组：GT13 HFS 沦陷 95 > KEV TYPO3 90 > AI 撞库 85 > 扫描 20·FIFO 会把战役级排在工单后面·三坑：释放入列顺序写反/空转不跳表/ties 忘 tiebreaker·进阶六连：抢占 + minSlice 防抖 = Linux CFS 共同难题/aging = 懂 MLFQ/SLA 违约预测/小组异构 = SOAR 分派内核/依赖 = Day 180 拓扑客串/10⁷ = 桶排 + severity 分桶） / 工程映射：**事件响应编排 = 机器速度的调度器**（severity 堆 = triage 队列·忙碌堆 = 小组看板·抢占 = 战役打断常规·老化 = 工单兜底·异构路由 = playbook 技能标签） / 热点：**黄仁勋参院听证今天现场（12/3：开场「我当时没有看清」vs 两党「蓄意视而不见」·辞职 → 白宫介入 → 复职 = 五周五个响应节点·时间线失守：加密消息消失 + 频繁「不记得」= 危机沟通反面教材）**·**Perplexity 披露被自主 AI 黑客攻击（12/3：LLM agent 代理池 + SSRF·13 分钟 48,000 次请求·自家 Computer agent 平台检出 = agent 打 agent·agent 抓 agent）**·**re:Invent Day 2 Swami keynote（12/2：Gartner 用例涨 4 倍成功率没动·agent 机器速度 → 基础设施 = 瓶颈）**·**GT13 双线作战（扫描 + 在野利用并行 = 同一攻击者多战役抢响应带宽）** / 面试技巧：调度器视角答「你怎么理解事件响应」+ 危机沟通三件套（可验证时间线·不消失记录·可执行整改时间表）+ 多任务并行 STAR 升级版（软技能讲成算法问题）+ SOC 调度四件套·金句「**响应编排的终极产物不是工单，是时间线。人类指挥官的价值，是给 severity 打分，和决定什么时候打破规则。**」）
- 🔐 [Day 181 — 多信号关联检测（滑动窗口 + 变点检测 = 检测工程的算法内核：双指针哈希计数·种类/广度双阈值·跨源关联 BFS·变点二分·O(n)）/ 检测工程日](week29/2026-12-02-multi-signal-correlation-detection-engineering.md)（**双指针滑动窗口 + 哈希计数：超窗收缩·计数归零 delete（len = 种类数 = 题眼）·按 srcIp 分桶·O(n)**（Go 实测 GT13 式攻击链关联命中 + 扫描器不误报·三坑：收缩方向/删除键时机/全局窗口混源·进阶六连：跨源 BFS 中继链/变点 = 二分 + 前缀和 + CUSUM/severity 加权/告警预算 + 冷却期/流式双端队列/时间无序桶内堆） / 工程映射：**检测工程 = 规则即代码的关联引擎**（W = Sigma timeframe·K = kill chain TTP·M = 横向广度·告警预算 = 分析师容量） / 热点：**re:Invent 首日 IAM for Agents + Greenlight（agent 身份 = 新边界·trust/cost/security 三拦路虎）**·**CISA KEV 12 月首更 GT13 上目录（弱信号 10 月出现 12 月入 = 检测窗口期）**·**黄仁勋双重听证（12/1 众议院 → 12/3 参议院·芯片流向 = 检测关联）**·**BOD 26-04（3 天死线 + 取证分诊 = 先检测后修复成政策）** / 面试技巧：re:Invent 三句话模板（身份 = 入场券·行为检测 = 裁判）+ 告警疲劳 STAR + 数十亿 agent 安全四层（身份/规则/检测/响应）·金句「**单事件合规、序列恶意的时代，检测不是设阈值，而是做关联。身份决定谁可以进来，行为决定谁应该留下。**」）
- 🔐 [Day 180 — 凭证轮换的依赖图排序（拓扑排序 = 事件响应的收敛引擎：Kahn BFS·入度 0 剥离·成环 = break-glass·关键路径 = DAG 最长路径·O(V+E)）/ 安全运营工程化开营日](week29/2026-12-01-credential-rotation-topological-sort-security-ops.md)（**Kahn BFS：建图 A→B（先换 A 再换 B）→ 入度 0 入队 → 逐层剥离·成环返回空 = break-glass·O(V+E)**（Go 实测 Todoist 攻击链 7 凭证轮换 + 成环熔断·三坑：边方向建反/环检测只写一半/忽略并行轮换·进阶六连：关键路径 = DAG 最长路径/增量轮换 = 反向 BFS 爆炸半径/break-glass 带外打破环/优先级队列关键凭证先换/失败断点续传 = 幂等轮换/动态依赖图增量重排） / 工程映射：**事件响应收敛引擎**（先换 A 再换 B 的必要性 = 攻击者用未失效 A 重读新 B = 白换·拓扑序 = 单调收敛·完成度 dashboards = 可度量） / 热点：**Todoist 泄露全解剖（27h 攻击窗口 vs 9min 遏制 = runbook 预定义的胜利·攻击者搜用户内容找密钥 = 内容级密钥猎杀·遗留 SHA-1 = 技术债一次性结清）**·**1Password GitHub→CI/CD→后端（供应链教科书）**·**Chainalysis agentic 攻击（检测工程新品类）**·**Drupal CVE-2026-136716 在野利用**·**Nvidia 12/3 听证前夜（出口管制·中企远程访问收紧·芯片租赁价跌 30-40%）** / 面试技巧：Todoist 式 30 分钟应急五层 + 遗留哈希迁移三层 + 内容密钥扫描四步 + 检测工程攻击链告警表 + 安全运营工程化三层电梯演讲·金句「**先换钥匙，再换锁，最后换门。技术债的利息在安全事件发生时一次性结清。**」）


1. 点右上角 ⭐ **Star** 本仓库(给自己一点仪式感)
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

当前进度：**Week 29 Day 183 🔑 内容密钥扫描日 · 内容密钥扫描（滑动窗口 + 增量熵 = 静态分析三件套之熵检测层）**（✅ 熵公式变形 H = log2(L) − Σc·log2c/L·T 每步只动两项 O(1)/步·O(m) 全程·Go 实测五样本教学[随机 token 5.00 命中/AKIA 3.68 漏检模式层兜底/UUID 拆碎/hex SHA 免疫/英文免疫]·三坑[0×log0=NaN/上限 log2(L)/log2 vs ln]·进阶六连[多窗口/字符集归一化/结构白名单/AC+BM 提名验票串联/拼接拆分污点边界/SIMD 查表 mmap] + NSA 12/3 连夜警告八大公司联合声明[Anthropic 格密码研究动摇 ML-KEM/ML-DSA·PQC 迁移第一步 = crypto inventory 资产台账] + 2026 工具大洗牌[Gitleaks→Betterleaks 维护模式/TruffleHog 140 万已验证活跃凭证/GitGuardian AI Hooks 拦 AI agent 上下文/Together AI = agent 提交凭证] + crypto inventory 五层设计 + 工具选型三连问 + 密钥泄露五步流程 + 误报治理三层话术）·**Day 184（Week 29 Day 5）周六 2026-12-05 待开始**（披露与合规：Todoist 17:11 披露决策 10 分钟窗口 × NSA 声明的「立即」措辞尺度 = 披露时限与合规框架日）

**更新记录**：已连续更新 **183** 天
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
