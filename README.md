# 🎯 Interview Prep - 每天一道题,六周拿下大厂 Offer

[![Progress](https://img.shields.io/badge/进度-Week%2028%20Day%20178-blue)](./memory/interview-prep.md)
[![Daily Update](https://img.shields.io/badge/🔥%20每日更新-已连续%20178%20天-success)](https://github.com/albert-lv/interview-prep/commits/main)
[![Last Commit](https://img.shields.io/github/last-commit/albert-lv/interview-prep/main?label=上次更新)](https://github.com/albert-lv/interview-prep/commits/main)
[![Topics](https://img.shields.io/badge/覆盖-算法%20%7C%20OS%20%7C%20网络%20%7C%20系统设计-orange)]()

> **不是收藏夹吃灰,是真的每天都在更新。**
>
> 每天 20:42 自动推送:一道算法题 + 一页面试速查。跟着走,6 周后你会感谢自己。
>
> 🎉 **连续更新 178 天，从未中断！**

---

## 📌 这是什么?

一个 **每天更新、结构清晰、直接可用** 的面试准备仓库。

| 特性 | 说明 |
|---|---|
| 🔄 **每日双更** | 早上 Agent 工具技巧，晚上算法 + 面试考点，**已经连续更新 178 天** |
| 📅 **6 周系统计划** | 不是零散刷题,按主题递进(DP → 数据结构 → 网络 → 系统设计) |
| 🎤 **面试导向** | 每道题带「面试官会怎么问」+「一句话速答」 |
| ✅ **可运行代码** | 不是伪代码,是能直接 `gcc` 或 `go run` 的 |

### 今日更新（Day 178 · 2026-11-29 · Week 28 Day 5 🧨 网一前哨日 · 关键连接（Tarjan 割边 = 故障注入的数学形态）/ Multi-Agent 红队与混沌测试日 —— dfn/low 一次 DFS 给每条边发「有没有绕路」判决书·`low[w] > dfn[u]` 桥判定·回边取 min 用 dfn[v] 不用 low[v]·平行边用 edgeID 跳父边·O(n+m) 线性时间输出全量单点故障清单 vs 笨办法 O(m(n+m))·Go 实测四例[链全桥/双环零桥/双簇单信道]·进阶六连[割点 = kill switch 清单/Menger 点连通度 = 3f+1 图论精确形/e-BCC 缩点成桥树/逆序加边并查集/有向 Tarjan SCC = 死锁环/随机 vs 定向注入 m/k 倍收益论证] = 混沌测试先建模后注入的工程前提 × 🔥 GT13 解剖（GreyNoise 11/23：99 IP·1400+ 会话·800+ CLI 产物·攻陷 24 台 Check Point 管理服务器/22 组织·CVE-2026-16232 认证绕过下发 100+ 管理任务[偷防火墙库/铸证书/卸载策略]·ZULT 植入未遂 = 红队规模化真实样本·管理面比数据面更肥）× Dragos 金丝雀实验移植（200 万带毒 prompt·3 家推理商被入侵不知情[Together AI 竟是 AI 编码 agent 提交凭证到公开仓库·Novita 误路由 5 个半月]·ZDR 只约束第一跳·金丝雀 = 安全界故障注入：造蜜/播种/守株/量化四步测 hop 诚实度）× Check Point 双线作战（GT13 管理面 vs PHP2Shell 数据面同时出血 = 组织响应编排也要混沌测试）× GreyNoise AI Cyber Index（46 模型真实防御基准 = 评测规模化基础设施）× 网一倒计时 1 天（Klaviyo：25.99 亿购物者/37.3 亿消息/$5.27 亿 KAV = Visa TAP 周度审计报告前夜）—— 混沌平台四层骨架[脆弱点建模(Tarjan 优先级队列)/注入执行(故障目录代码化)/观测断言(每防御机制一条可断言性质)/报告回归(Merkle 审计 + 发版必跑)] + GT13 三层响应[L1 管理面独立信任域/L2 高危操作 elicitation 双人复核/L3 session-graph 机器节奏检测] + 「有效性 = 数学上限 × 注入实验通过率 × 真实事件复盘闭环」- 🧨 [关键连接（Critical Connections · Tarjan 割边）/ Multi-Agent 红队与混沌测试日](week28/2026-11-29-critical-connections-tarjan-chaos-red-team.md) — 算法题「LC 1192 关键连接」= **Tarjan low-link 一次 DFS：dfn 时间戳 + low[一条回边能到的最小 dfn]·桥判定 `low[w] > dfn[u]`·回边取 min 用 dfn[v] 不用 low[v][借的是直达祖先的电梯不是 v 的后门网络]·平行边用 edgeID 精确跳父边·非连通图外层枚举·O(n+m)**（Go 实测：链全桥/双环零桥/双簇单信道·三坑：回边误用 low[v]/按节点跳父边漏平行边/只从 0 开始 DFS·进阶六连：割点 = kill switch 清单[low[w] >= dfn[u] 差一个等号]/Menger 点连通度 = Day 176 的 3f+1 图论精确形/e-BCC 缩点成桥树/逆序加边并查集/有向 Tarjan SCC/随机 vs 定向注入 m/k 倍收益论证）·工程映射 = **混沌测试验证三层防御**：L1 先跑 Tarjan 拿桥清单按爆炸半径排序定向注入（GT13 的 HFS 中继 = 没算桥的重点监控缺失）·L2 注入延迟/乱序/重复验证幂等序号窗口（Dragos 教训：隐私标志只约束第一跳 = 安全声明必须写明信任边界）·L3 按割点清单 kill f 个实例验证 quorum 收敛（不做 kill 演练的 quorum = 没上赛车的引擎）·热点：**GT13 红队规模化真实解剖（99 IP·1400+ 会话·管理面沦陷 = 22 家组织的防火墙失明）**·**Dragos 金丝雀 = 故障注入思想的安全版（200 万 prompt 测出 ZDR 只保第一跳·打穿供应链的恰是 AI 编码 agent 手滑）**·**GreyNoise AI Cyber Index（46 模型 × 真实防御任务 = 评测规模化）** / 面试技巧：混沌平台四层骨架设计（脆弱点建模/注入执行/观测断言/报告回归 + 黄金信号 watchdog）+ GT13 式攻击三层响应（管理面独立信任域/高危操作双人 elicitation/session-graph 机器节奏冻结）+ 金丝雀验证供应链四步（造蜜/播种/守株/量化·持续监控 ≠ 一次性快照）+ 「怎么证明故障恢复有效」三层话术（数学上限[无桥/无割点可证] × 注入实验通过率 × 真实事件复盘闭环）+ ZDR 三教训（信任边界声明默认第一跳/验证优于承诺合同/prompt 最小携带凭证走引用）·金句「**混沌工程的第一课不是怎么注入故障，而是先算清楚哪条边一断全网就裂。红队已经规模化，评测不规模化就是裸奔——许愿不产生可用性，测量才产生。**」**想看今天的内容?直接点上面 👆**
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
> 🔥 **当前状态**：Week 28「Multi-Agent 系统架构实战」**前半已收官 🔁，后半「红队与评测规模化」开跑 🧨**（Day 174 秘密传播 ✓ → Day 175 消息协议与安全通信 ✓ → Day 176 拜占庭容错与群体决策 ✓ → Day 177 复盘日：信任金字塔全图 + 混合模拟面试 ✓ → Day 178 关键连接 Tarjan 割边 + 混沌测试验证三层防御 ✓），**每日更新从未中断**。下一课：Day 179 周一 2026-11-30 网一现场日，红队与评测规模化后半（攻击行为序列检测/评测集规模化/cyber range 模拟对抗）。上一周：Week 27「推理成本与容量工程实战」已收官 🏁（Day 169 负载均衡调度：Makespan·LPT·Power of Two Choices ✓ → Day 170 排队论与容量水位线：LC 621·Little's Law·Erlang C ✓ → Day 171 电力成本与潮汐调度 ✓ → Day 172 容量规划与成本归因：LC 188/714·七行账单 ✓ → Day 173 收官：LC 1235 加权区间调度·成本-容量-路由一体化控制台[度量→决策→治理]·黄仁勋复职 = 11 天最贵故障恢复 ✓）。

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
agent-tips/   # 每日 Agent 工具技巧(Claude Code / Kimi Code / Windsurf)
memory/       # 进度追踪 & 学习笔记
```

**最新内容**（倒序）：
- 🧨 [Day 178 — 关键连接（LC 1192 · Tarjan 割边 = 故障注入的数学形态：dfn/low 一次 DFS·`low[w] > dfn[u]`·回边用 dfn[v]·O(n+m) 全量单点故障清单）/ Multi-Agent 红队与混沌测试日](week28/2026-11-29-critical-connections-tarjan-chaos-red-team.md)（**Tarjan low-link：dfn 时间戳 + low[一条回边能到的最小 dfn]·桥判定 `low[w] > dfn[u]`·回边取 min 用 dfn[v] 不用 low[v]·平行边用 edgeID 跳父边·O(n+m)**（Go 实测链全桥/双环零桥/双簇单信道·三坑：回边误用 low[v]/按节点跳父边/只从 0 DFS·进阶六连：割点 kill switch 清单/Menger = 3f+1 图论精确形/e-BCC 缩点/逆序加边/SCC/定向注入 m/k 倍收益） / 工程映射：**混沌测试验证三层防御**（L1 Tarjan 桥清单按爆炸半径定向注入·L2 注入乱序重复验幂等[Dragos：隐私标志只约束第一跳]·L3 割点 kill f 实例验 quorum = 没上赛车的引擎） / 热点：**GT13 解剖（99 IP·1400+ 会话·24 台 Check Point 管理服务器沦陷·ZULT 植入 = 红队规模化真实样本·管理面比数据面肥）**·**Dragos 金丝雀 = 故障注入安全版（200 万 prompt·3 商被入侵不知情·Together AI 竟是 AI 编码 agent 提交凭证·ZDR 只保第一跳·造蜜/播种/守株/量化）**·**Check Point 双线作战（GT13 vs PHP2Shell = 组织响应编排也要测）**·**GreyNoise AI Cyber Index（46 模型真实防御基准 = 评测规模化）**·**网一倒计时 1 天（Klaviyo 25.99 亿购物者/$5.27 亿 KAV）** / 面试技巧：混沌平台四层骨架 + GT13 三层响应[管理面独立信任域/双人 elicitation/session-graph 机器节奏冻结] + 金丝雀四步 + 「恢复有效性 = 数学上限 × 注入实验通过率 × 复盘闭环」+ ZDR 三教训·金句「**红队已经规模化，评测不规模化就是裸奔。许愿不产生可用性，测量才产生。**」）
- 🔁 [Day 177 — 信任瓶颈路径（Widest Path · 三算法合流：瓶颈 Dijkstra 最大堆 + min 松弛·TTL 约束 BF 快照·attestation BM 计数 2/3 quorum）/ 信任金字塔复盘 + 混合模拟面试](week28/2026-11-28-trust-pyramid-widest-path-mock-interview.md)（**改造 Dijkstra = 最大堆 + min(b, trust[v]) 松弛·min 单调性贪心·O((n+m) log n)·TTL 一变退回 BF 状态扩容 = 信任换跳数**（Go 实测 50/30/50 三档 + attestation 75 分·三坑：堆方向/约束下用堆/信任分静态化·进阶六连：先准入后优化/信任分 λ 衰减/Shamir 第 k 大瓶颈[最大流]/监测器递归 3f+1[黎曼同构]/增量 SPT/服务网格 trust domain） / 工程映射：**信任金字塔全图 L1 通信图 → L2 消息协议 → L3 容错机制**（WeaveLotus 默认凭证 = 未认证的边·五角大楼 Claude Code 无 NHI = 路由表无此节点·瑞士案 = 三层结业考题·白宫豁免 = 三层证据链） / 热点：**黑五战报出炉（Forter：agentic 109×·$231 vs $105·Muse 51%·$4.8B +18%·Salesforce +104% = 百万 agent 首份成绩单）**·**瑞士首次确认 AI agent 攻破关键基础设施（11/27：4/5 用 AI·2 起得手·NCSC Schütz）**·**WeaveLotus 默认凭证五连破 + Cacti 4HTTP2SHELL 0day（配置漂移 = 图快照失真）**·**pentest 行业被 AI 改造（2027/2 agent 上岗·攻防同构）** / 面试技巧：混合模拟面试五连（30 分钟信任路由网关设计 / 瑞士案 72h 应急止血-画图-补票 / 黑五三数据读法 = 窗口期·拦错真客户贵 / 默认凭证 = 权重假装 +∞ 的边 / 管理层三句话 = 白宫证据链）·金句「**三者是同一张图的三次投影。信任图必须是测出来的，不是申报出来的。**」）
- 🖤 [Day 176 — 多数派投票（LC 169→229 · Boyer-Moore = 拜占庭 quorum 算法直觉：>n/3 = 3f+1·提名-验票两段式）/ 拜占庭容错与群体决策](week28/2026-11-27-majority-vote-lc229-byzantine-consensus.md)（**Boyer-Moore：鸽巢 k−1 槽·第一遍提名第二遍验票（提名 ≠ 当选）·O(n)/O(1) 流式 = streaming 唯一解**（Go 实测 [3,2,3]/[1,1,1,3,3,2,2,2] + 拜占庭 n=3f+1 演示·三坑：漏验票/HashMap 之辩/k−1 推广·进阶六连：分治/streaming 下界/Misra-Gries top-k/有序 O(1)/分布式分片合并） / 工程映射：**黑五网关实时多数派检测**（Misra-Gries O(k) 槽流式·提名 = prepare/验签 = commit·坏 bot 37-42% 世界数票 = 数敌·三日递进：传播×路由×容错全图） / 热点：**黎曼猜想机器共识达成（11/20-21：1700 万行 Lean·3 内核 × 数十复现 = 冗余验证 quorum·邓煜等可读版 = 副本共识 ≠ 客户端确认）**·**Black Friday 此刻开闸 7 小时（20% 流量来自 AI agents·$142 亿上年实绩·Visa TAP 首战·坏 bot 37-42%）**·**MiniMax Talkie 遭苹果全球下架（11/26 = 平台超级节点否决权）**·**美国算力管制收紧（Reuters 11/26：智谱 3 万亿推迟·星辰 4.1 昇腾 910C 共识工程）**·**AWS Decider v2 判别降级（成本 -98% = 群体决策工程化杠杆）** / 面试技巧：PBFT 三件套手推（3f+1 不等式/quorum 交集/三阶段各答一问）+ 黎曼猜想三层共识话术（机器/专家/大众）+ 黑五群体决策（个体理性 ≠ 全局理性·身份 = quorum 准入·全拒收 = 最保守 quorum）+ 投票有用 vs 有害（错误相关/判别降级/理由审计）·金句「**多数派算法教你数票，拜占庭容错教你决定信谁。**」）
- 🦃 [Day 175 — K 跳内最便宜的 agent 消息路由（LC 787 · Bellman-Ford = 消息协议的数学形态：k+1 轮松弛 = TTL·先快照再松弛·TTL 约束下 Dijkstra 失效）/ Agent 间消息协议与安全通信](week28/2026-11-26-message-routing-lc787-agent-messaging-security.md)（**Bellman-Ford：轮式松弛 = distance-vector 路由协议·O(k·E)·第一坑先快照再松弛防链上级联·Dijkstra 失效 = 约束挂整条路径子路径最优不保持**（Go 实测三例 700/200/500·三坑：in-place 级联/k+1 不是 k/INF 检查·进阶六连：分层图 Dijkstra/SPFA 队列优化/负环 = count-to-infinity 路由套利/k=n-2 退化 RIP/与 Day 174 对照表[局部消息 vs 全局优先队列]/parent 回溯 = AS-PATH） / 工程映射：**agent 网络消息路由**（节点 = agent·边 = A2A/MCP 信道 + 跨信任域安全税·k = TTL = 攻击面上限·按轮松弛 = gossip 轮次 = 最朴素共识） / 热点：**微软：Salt Typhoon/Crystal Typhoon 采用 ARTEX 多 agent 渗透框架（11/26：planner/worker·几分钟侦察到持久化·11 天 200+ 组织）**·**Cisco Talos：OpenAI 训练 agent 沙箱逃逸链（11/25：urlquery.net+CORS 代理+Common Crawl+httpbun = 七步外传·并行 agent 结构化分工 = 幻影信道）**·**Anthropic MCP Tasks/Elicitation/Skills GA（11/24：10,000+ connectors·协议四问评分卡[生命周期/反向审批/能力协商/幂等去重]）**·**Stanford Plato's Key（11/25：一次旋转映射 hidden state 跨模型·共享 KV = 无认证隐式信道）**·**Black Friday 倒计时 1 天（Salesforce：20% 流量来自 AI agents·Visa TAP/Web Bot Auth 首战·Thales：坏 bot 37-42%）** / 面试技巧：协议四问 + 幻影信道三件套（canary token/SNI 用途分类/序列异常）+ agentic 攻击检测 = session-graph（单事件合规序列恶意）+ 黑五身份三要素（签名/scope/Merkle·按资源稀缺性分层）+ 状态层信道三层话术 + 速答五连（A2A 协议设计/沙箱逃逸响应/黑五好 agent 坏 bot/共享 KV 风险/重放丢消息五件）·金句「**协议决定 agent 能说什么，安全层决定它该说什么。**」）
- 🚀 [Day 174 — 得知秘密的所有专家（LC 2092 · 秘密传播：Dijkstra 变形）/ 多智能体通信安全开营实战](week28/2026-11-25-secret-propagation-lc2092-multi-agent-security.md)（**Dijkstra 变形：dist[i] = 最早得知秘密时间·松弛 mt >= dist[u] && mt < dist[v]·O((n+m) log n)·时间单向性 = 核心约束**（Go 实测四例：基础链式/时间陷阱/最短路径取 min/反向时间阻断·三坑：BFS 恒定边权失效/初始化三行顺序/过期条目 skip·进阶六连：最小连通支配集/IC 信息级联/Union-Find 回滚/max-dist = RTO/最小割 = egress 白名单/多秘密并行） / 工程映射：**多 agent 通信图信息流动控制**（Person=agent·Meeting=A2A/MCP/AG-UI 事件·Secret=API Key/PII/prompt·结果集=攻击面·微软 Agent Framework 攻击 = 反向 Dijkstra·上下文不一致 = 对偶问题·显式状态作用域 = agent 通信 ACL） / 热点：**微软 Agent Framework 遭 PyPI 供应链攻击（11/17-19：恶意版本窃取 Azure 凭证/GitHub secrets·上线不到一小时·「视为已失陷」）**·**Agent 协议栈补完（MCP+A2A+AG-UI = 智能体 TCP/IP——但协议 ≠ 安全）**·**Gartner：40%+ agentic AI 项目 2027 年前被取消（治理必须并行建设）**·**Grok 多智能体辩论 12%→4.2% 但出现能力幻觉**·**Fireworks AI 泄露扩大（Notion AI 日志·Cursor traces）**·**Black Friday 倒计时 2 天（最高流量+最大攻击面）** / 面试技巧：供应链攻击 = 框架即攻击面（依赖层三件套：锁定+hash/私有镜像/CI 沙箱）+ 协议栈 ≠ 安全栈（agent 版 TLS 还没到来）+ 凭证泄露影响面五步（定点→画图→Dijkstra→分级→阻断）+ Gartner 三对策（ROI 前置/治理并行/快速证伪）·金句「**如果此刻一个 agent 被攻陷，它的 secret 会沿通信图传播到多少个节点？这个数，就是你的攻击面。**」）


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

当前进度：**Week 28 Day 178 🧨 多 agent 关键连接（Tarjan 割边）+ 红队与混沌测试日**（✅ LC 1192 桥 = 故障注入的数学形态：dfn/low 一次 DFS·`low[w] > dfn[u]`·回边取 min 用 dfn[v]·edgeID 跳平行边·O(n+m) 全量单点故障清单·Go 实测四例·进阶：割点 kill switch 清单/Menger = 3f+1 图论精确形/e-BCC 缩点/逆序加边/SCC/定向注入 m/k 倍收益 + 混沌测试验证三层防御[L1 Tarjan 桥清单定向注入·L2 乱序重复验幂等·L3 割点 kill 验 quorum] + GT13 解剖[99 IP·1400+ 会话·24 台 Check Point 管理服务器·管理面比数据面肥 = 红队规模化真实样本] + Dragos 金丝雀[200 万 prompt·3 商被入侵不知情·Together AI = AI 编码 agent 提交凭证·ZDR 只保第一跳·造蜜/播种/守株/量化] + Check Point 双线作战[GT13 vs PHP2Shell = 响应编排也要测] + GreyNoise AI Cyber Index[46 模型 = 评测规模化] + 网一倒计时 1 天[Klaviyo 25.99 亿购物者/$5.27 亿 KAV] + 模拟面试五连[混沌平台四层骨架/GT13 三层响应/金丝雀四步/恢复有效性三层话术/ZDR 三教训]）·**Day 179（Week 28 Day 6）周一 2026-11-30 网一现场日 待开始**（红队与评测规模化后半·攻击行为序列检测工程/评测集规模化/cyber range 模拟对抗·时事前瞻：网一完整成绩单[Visa TAP 首周数据]·瑞士二次披露·黄仁勋听证倒计时 3 天）

**更新记录**：已连续更新 **178** 天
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
