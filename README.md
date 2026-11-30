# 🎯 Interview Prep - 每天一道题,六周拿下大厂 Offer

[![Progress](https://img.shields.io/badge/进度-Week%2028%20Day%20179-blue)](./memory/interview-prep.md)
[![Daily Update](https://img.shields.io/badge/🔥%20每日更新-已连续%20179%20天-success)](https://github.com/albert-lv/interview-prep/commits/main)
[![Last Commit](https://img.shields.io/github/last-commit/albert-lv/interview-prep/main?label=上次更新)](https://github.com/albert-lv/interview-prep/commits/main)
[![Topics](https://img.shields.io/badge/覆盖-算法%20%7C%20OS%20%7C%20网络%20%7C%20系统设计-orange)]()

> **不是收藏夹吃灰,是真的每天都在更新。**
>
> 每天 20:42 自动推送:一道算法题 + 一页面试速查。跟着走,6 周后你会感谢自己。
>
> 🎉 **连续更新 179 天，从未中断！**

---

## 📌 这是什么?

一个 **每天更新、结构清晰、直接可用** 的面试准备仓库。

| 特性 | 说明 |
|---|---|
| 🔄 **每日双更** | 早上 Agent 工具技巧，晚上算法 + 面试考点，**已经连续更新 179 天** |
| 📅 **6 周系统计划** | 不是零散刷题,按主题递进(DP → 数据结构 → 网络 → 系统设计) |
| 🎤 **面试导向** | 每道题带「面试官会怎么问」+「一句话速答」 |
| ✅ **可运行代码** | 不是伪代码,是能直接 `gcc` 或 `go run` 的 |

### 今日更新（Day 179 · 2026-11-30 · Week 28 Day 6 🛒 网一现场日 · Week 28 收官）— 多模式匹配（Aho-Corasick = 攻击行为序列检测的算法内核：Trie + BFS fail + last output link·一趟扫描字符不回退·O(Σ|p|+m+z)·Go 实测后缀模式同时命中）/ 红队与评测规模化收官日 × 🔥 Visa 黑五评测实锤（11/27-28：22 模型 × 15 任务 → 42.8% 失败；最扎眼的是 54% 的失败运行中模型仍执行了购买决策且买错 = 评测断言必须从「结果」升级为「行为序列」——失败后的行为模式比失败本身重要）× GPT-6 Cyber × Dragos 模拟电厂靶场（11/7：网络安全评级首升 Critical·range 里自主分离 OT 资产发现 2 零日 = cyber range 四要素标杆[隔离/保真/地面真值/回环]）× 网一现场日（Adobe：$71 亿 +10.4%·AI 流量翻倍但成交仅 0.4% 笔/0.2% 额·54% 用 AI 购物仅 23% 信任代付 = 31 点信任鸿沟·亚马逊封锁 Muse 起诉 Perplexity = 流量 ≠ 成交）× 欧盟委员会确认遭 AI 辅助攻击（11/23：服务中断 >10 天·ARTEX 关库后代码仍在流传 = 攻击框架开源化·模式库更新速度 = 检测窗口期倒数）× 香港连环泄露（11/24-26：OneDegree 11 万 + URBTIX 130 万 + 医院 = 180 万+）× 背景板（蚂蚁 CyberGym 98.5%[37 类漏洞·CVE+CNNVD 双源 = 评测集规模化范本]·黄仁勋 12/3 听证倒计时 3 天）- 🛒 [多模式匹配（Aho-Corasick）/ 红队与评测规模化收官日](week28/2026-11-30-aho-corasick-attack-sequence-detection.md) — 算法题「Aho-Corasick 自动机」= **Trie 共享前缀 + BFS 建 fail（父层依赖链）+ last output link·文本指针单调右移·一趟扫描 k 个模式·O(Σ|p|)/O(m+z)**（Go 实测：`cat /etc/shadow` 与 `etc/shadow` 后缀模式同时命中 = last 链活证据·三坑：fail 必须 BFS/输出忘走 last 链漏报/根孩子自环特判·进阶六连：KMP 退化关系/Wu-Manber + Hyperscan/后缀链 z 下界/事件 token 序列化 + 时间窗 = 行为序列检测/双数组 Trie + 布隆预过滤/与正则引擎关系）·工程映射 = **IDS = AC 生产形态**（模式库离线编译 + 流量在线单趟扫描·TTP 链编码成 token 序列 = 行为序列检测器·AC 精确 vs ML 异常 = 分层串联提名-验票）·热点：**Visa 黑五评测（42.8% 失败 vs 54% 失败仍购买 = 行为序列断言 > 结果断言）**·**GPT-6 Cyber × Dragos 模拟电厂（Critical 级模型 + cyber range 基础设施 = 自主发现 2 零日）**·**网一现场（$71 亿·AI 流量翻倍成交 0.4% = 信任鸿沟）**·**欧盟 EC 遭 AI 辅助攻击（ARTEX 关库代码仍在流传）**·**香港连环泄露 180 万+** / 面试技巧：检测引擎五层设计（编译/匹配/时效窗/降噪/回归）+ Visa 数据三层解读 + cyber range 四要素（保真 = 桥清单选子图 = 本周串句高光）+ 评测集三来源三门禁 + 误报治理三步（帕累托/告警预算制/考核 MTTR）·金句「**已知攻击的检测，本质是把 5 万条 TTP 编译成一台状态机，让 10⁷ 级的事件流只被扫描一遍。评测不规模化，红队就是在给空气打工。**」**想看今天的内容?直接点上面 👆**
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
> 🔥 **当前状态**：Week 28「Multi-Agent 系统架构实战」**全周收官 🏁**（Day 174 秘密传播 ✓ → Day 175 消息协议与安全通信 ✓ → Day 176 拜占庭容错与群体决策 ✓ → Day 177 复盘日：信任金字塔全图 + 混合模拟面试 ✓ → Day 178 关键连接 Tarjan 割边 + 混沌测试 ✓ → Day 179 Aho-Corasick 攻击行为序列检测 + 评测规模化收官 ✓），**每日更新从未中断**。下一课：Day 180 周二 2026-12-01 新一周开营（12 月 CISA KEV 首更 + 黄仁勋 12/3 参议院听证现场 + 网一完整成绩单周度审计）。上一周：Week 27「推理成本与容量工程实战」已收官 🏁（Day 169 负载均衡调度：Makespan·LPT·Power of Two Choices ✓ → Day 170 排队论与容量水位线：LC 621·Little's Law·Erlang C ✓ → Day 171 电力成本与潮汐调度 ✓ → Day 172 容量规划与成本归因：LC 188/714·七行账单 ✓ → Day 173 收官：LC 1235 加权区间调度·成本-容量-路由一体化控制台[度量→决策→治理]·黄仁勋复职 = 11 天最贵故障恢复 ✓）。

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
- 🛒 [Day 179 — 多模式匹配（Aho-Corasick = 攻击行为序列检测的算法内核：Trie + BFS fail + last link·一趟扫描·O(Σ|p|+m+z)）/ 红队与评测规模化收官](week28/2026-11-30-aho-corasick-attack-sequence-detection.md)（**Trie + BFS fail（父层依赖链）+ last output link·文本指针单调右移·k 模式一趟扫描**（Go 实测后缀模式同时命中 = last 链活证据·三坑：fail 必须 BFS/忘走 last 链漏报/根孩子自环特判·进阶六连：KMP 退化/Hyperscan 工程形态/z 下界/事件 token + 时间窗 = 行为序列检测/双数组 Trie + 布隆/与正则引擎关系） / 工程映射：**IDS = AC 生产形态**（模式库离线编译 + 流量在线单趟·TTP 编码 = 行为序列检测器·AC 精确 vs ML 异常 = 分层串联） / 热点：**Visa 黑五评测实锤（42.8% 失败·54% 失败仍购买且买错 = 行为序列断言 > 结果断言）**·**GPT-6 Cyber × Dragos 模拟电厂靶场（Critical 级·range 自主发现 2 零日 = cyber range 四要素标杆）**·**网一现场（Adobe $71 亿 +10.4%·AI 流量翻倍成交 0.4% = 信任鸿沟 31 点·亚马逊封锁 Muse 起诉 Perplexity）**·**欧盟 EC 遭 AI 辅助攻击（ARTEX 关库代码仍在流传 = 模式库更新速度 = 检测窗口期倒数）**·**香港连环泄露 180 万+** / 面试技巧：检测引擎五层设计 + Visa 数据三层解读 + cyber range 四要素（保真 = 桥清单选子图 = 本周串句高光）+ 评测集三来源三门禁 + 误报治理三步（告警预算制·考核 MTTR）·金句「**已知攻击的检测，本质是把 5 万条 TTP 编译成一台状态机，让 10⁷ 级的事件流只被扫描一遍。**」）
- 🧨 [Day 178 — 关键连接（LC 1192 · Tarjan 割边 = 故障注入的数学形态：dfn/low 一次 DFS·`low[w] > dfn[u]`·回边用 dfn[v]·O(n+m) 全量单点故障清单）/ Multi-Agent 红队与混沌测试日](week28/2026-11-29-critical-connections-tarjan-chaos-red-team.md)（**Tarjan low-link：dfn 时间戳 + low[一条回边能到的最小 dfn]·桥判定 `low[w] > dfn[u]`·回边取 min 用 dfn[v] 不用 low[v]·平行边用 edgeID 跳父边·O(n+m)**（Go 实测链全桥/双环零桥/双簇单信道·三坑：回边误用 low[v]/按节点跳父边/只从 0 DFS·进阶六连：割点 kill switch 清单/Menger = 3f+1 图论精确形/e-BCC 缩点/逆序加边/SCC/定向注入 m/k 倍收益） / 工程映射：**混沌测试验证三层防御**（L1 Tarjan 桥清单按爆炸半径定向注入·L2 注入乱序重复验幂等[Dragos：隐私标志只约束第一跳]·L3 割点 kill f 实例验 quorum = 没上赛车的引擎） / 热点：**GT13 解剖（99 IP·1400+ 会话·24 台 Check Point 管理服务器沦陷·ZULT 植入 = 红队规模化真实样本·管理面比数据面肥）**·**Dragos 金丝雀 = 故障注入安全版（200 万 prompt·3 商被入侵不知情·Together AI 竟是 AI 编码 agent 提交凭证·ZDR 只保第一跳·造蜜/播种/守株/量化）**·**Check Point 双线作战（GT13 vs PHP2Shell = 组织响应编排也要测）**·**GreyNoise AI Cyber Index（46 模型真实防御基准 = 评测规模化）**·**网一倒计时 1 天（Klaviyo 25.99 亿购物者/$5.27 亿 KAV）** / 面试技巧：混沌平台四层骨架 + GT13 三层响应[管理面独立信任域/双人 elicitation/session-graph 机器节奏冻结] + 金丝雀四步 + 「恢复有效性 = 数学上限 × 注入实验通过率 × 复盘闭环」+ ZDR 三教训·金句「**红队已经规模化，评测不规模化就是裸奔。许愿不产生可用性，测量才产生。**」）
- 🔁 [Day 177 — 信任瓶颈路径（Widest Path · 三算法合流：瓶颈 Dijkstra 最大堆 + min 松弛·TTL 约束 BF 快照·attestation BM 计数 2/3 quorum）/ 信任金字塔复盘 + 混合模拟面试](week28/2026-11-28-trust-pyramid-widest-path-mock-interview.md)（**改造 Dijkstra = 最大堆 + min(b, trust[v]) 松弛·min 单调性贪心·O((n+m) log n)·TTL 一变退回 BF 状态扩容 = 信任换跳数**（Go 实测 50/30/50 三档 + attestation 75 分·三坑：堆方向/约束下用堆/信任分静态化·进阶六连：先准入后优化/信任分 λ 衰减/Shamir 第 k 大瓶颈[最大流]/监测器递归 3f+1[黎曼同构]/增量 SPT/服务网格 trust domain） / 工程映射：**信任金字塔全图 L1 通信图 → L2 消息协议 → L3 容错机制**（WeaveLotus 默认凭证 = 未认证的边·五角大楼 Claude Code 无 NHI = 路由表无此节点·瑞士案 = 三层结业考题·白宫豁免 = 三层证据链） / 热点：**黑五战报出炉（Forter：agentic 109×·$231 vs $105·Muse 51%·$4.8B +18%·Salesforce +104% = 百万 agent 首份成绩单）**·**瑞士首次确认 AI agent 攻破关键基础设施（11/27：4/5 用 AI·2 起得手·NCSC Schütz）**·**WeaveLotus 默认凭证五连破 + Cacti 4HTTP2SHELL 0day（配置漂移 = 图快照失真）**·**pentest 行业被 AI 改造（2027/2 agent 上岗·攻防同构）** / 面试技巧：混合模拟面试五连（30 分钟信任路由网关设计 / 瑞士案 72h 应急止血-画图-补票 / 黑五三数据读法 = 窗口期·拦错真客户贵 / 默认凭证 = 权重假装 +∞ 的边 / 管理层三句话 = 白宫证据链）·金句「**三者是同一张图的三次投影。信任图必须是测出来的，不是申报出来的。**」）
- 🖤 [Day 176 — 多数派投票（LC 169→229 · Boyer-Moore = 拜占庭 quorum 算法直觉：>n/3 = 3f+1·提名-验票两段式）/ 拜占庭容错与群体决策](week28/2026-11-27-majority-vote-lc229-byzantine-consensus.md)（**Boyer-Moore：鸽巢 k−1 槽·第一遍提名第二遍验票（提名 ≠ 当选）·O(n)/O(1) 流式 = streaming 唯一解**（Go 实测 [3,2,3]/[1,1,1,3,3,2,2,2] + 拜占庭 n=3f+1 演示·三坑：漏验票/HashMap 之辩/k−1 推广·进阶六连：分治/streaming 下界/Misra-Gries top-k/有序 O(1)/分布式分片合并） / 工程映射：**黑五网关实时多数派检测**（Misra-Gries O(k) 槽流式·提名 = prepare/验签 = commit·坏 bot 37-42% 世界数票 = 数敌·三日递进：传播×路由×容错全图） / 热点：**黎曼猜想机器共识达成（11/20-21：1700 万行 Lean·3 内核 × 数十复现 = 冗余验证 quorum·邓煜等可读版 = 副本共识 ≠ 客户端确认）**·**Black Friday 此刻开闸 7 小时（20% 流量来自 AI agents·$142 亿上年实绩·Visa TAP 首战·坏 bot 37-42%）**·**MiniMax Talkie 遭苹果全球下架（11/26 = 平台超级节点否决权）**·**美国算力管制收紧（Reuters 11/26：智谱 3 万亿推迟·星辰 4.1 昇腾 910C 共识工程）**·**AWS Decider v2 判别降级（成本 -98% = 群体决策工程化杠杆）** / 面试技巧：PBFT 三件套手推（3f+1 不等式/quorum 交集/三阶段各答一问）+ 黎曼猜想三层共识话术（机器/专家/大众）+ 黑五群体决策（个体理性 ≠ 全局理性·身份 = quorum 准入·全拒收 = 最保守 quorum）+ 投票有用 vs 有害（错误相关/判别降级/理由审计）·金句「**多数派算法教你数票，拜占庭容错教你决定信谁。**」）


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

当前进度：**Week 28 Day 179 🛒 收官日 · 多模式匹配（Aho-Corasick）+ 攻击行为序列检测与评测规模化**（✅ Trie + BFS fail + last output link·一趟扫描字符不回退·O(Σ|p|+m+z)·Go 实测后缀模式同时命中·进阶：KMP 退化/Hyperscan/z 下界/事件 token + 时间窗/双数组 Trie/正则引擎关系 + IDS = AC 生产形态[TTP 编码 = 行为序列检测器·AC 精确 vs ML 异常分层串联] + Visa 黑五评测实锤[22 模型 × 15 任务 42.8% 失败·54% 失败仍购买 = 结果断言 → 行为序列断言] + GPT-6 Cyber × Dragos 模拟电厂[Critical 级模型·range 自主发现 2 零日 = cyber range 四要素：隔离/保真(桥清单选子图)/地面真值/回环] + 网一现场[Adobe $71 亿 +10.4%·AI 流量翻倍成交 0.4% = 信任鸿沟 31 点·亚马逊封锁 Muse 起诉 Perplexity] + 欧盟 EC 遭 AI 辅助攻击[ARTEX 关库代码仍在流传 = 模式库更新速度 = 检测窗口期倒数] + 香港连环泄露 180 万+[OneDegree 11 万 + URBTIX 130 万 + 医院] + 评测集规模化三来源三门禁[真实脱敏/CVE+CNNVD 双源/合成变异 × 可复现/确定性/版本化 + SWE-bench 基准饱和警示] + 误报治理三步[帕累托定位/提名-验票两段式 + 告警预算制/考核 MTTR]）·**Day 180（Week 29 Day 1）周二 2026-12-01 新一周开营 待开始**（12 月 CISA KEV 首更复盘 + 黄仁勋 12/3 参议院听证现场「保护美国 AI 优势：监督出口管制」+ 网一完整成绩单周度审计）

**更新记录**：已连续更新 **179** 天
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
