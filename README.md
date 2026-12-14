# 🎯 Interview Prep - 每天一道题,六周拿下大厂 Offer

[![Progress](https://img.shields.io/badge/进度-Week%2031%20Day%20193-blue)](./memory/interview-prep.md)
[![Daily Update](https://img.shields.io/badge/🔥%20每日更新-已连续%20193%20天-success)](https://github.com/albert-lv/interview-prep/commits/main)
[![Last Commit](https://img.shields.io/github/last-commit/albert-lv/interview-prep/main?label=上次更新)](https://github.com/albert-lv/interview-prep/commits/main)
[![Topics](https://img.shields.io/badge/覆盖-算法%20%7C%20OS%20%7C%20网络%20%7C%20系统设计-orange)]()

> **不是收藏夹吃灰,是真的每天都在更新。**
>
> 每天 20:42 自动推送:一道算法题 + 一页面试速查。跟着走,6 周后你会感谢自己。
>
> 🎉 **连续更新 193 天，从未中断！**

---

## 📌 这是什么?

一个 **每天更新、结构清晰、直接可用** 的面试准备仓库。

| 特性 | 说明 |
|---|---|
| 🔄 **每日双更** | 早上 Agent 工具技巧，晚上算法 + 面试考点，**已经连续更新 193 天** |
| 📅 **6 周系统计划** | 不是零散刷题,按主题递进(DP → 数据结构 → 网络 → 系统设计) |
| 🎤 **面试导向** | 每道题带「面试官会怎么问」+「一句话速答」 |
| ✅ **可运行代码** | 不是伪代码,是能直接 `gcc` 或 `go run` 的 |

### 今日更新（Day 193 · 2026-12-14 · Week 31 Day 2）— 流式 Top-K 攻击者画像（Misra-Gries + Count-Min Sketch = 机器速度防御的第二块标准件）— 🔥 **NemesIIS 大爆发（CVE-2026-142748，CVSS 9.8，微软 12/8 发补丁后数小时内即在野利用）：Infrawatch 12/14 披露疑似中文威胁组织用 Artex agentic AI 渗透框架自动化批量入侵美国政府系统，12/9-12/10 不到 13 小时在 65 个政府实体的 81 台服务器植入 webshell、31 台拿到系统级控制权、AI agent 全程执行 ≥928 个任务 = 「每分钟超过一个任务」——攻击链行为密度高到行为画像算法一抓一个准（攻击者因自己操作日志暴露才被抓）** × **PFN（Preferred Networks）12/14 当天披露开发者系统账号 12/8 被盗，48+ 小时持续外传源代码与客户文件，两个企业级 AI 服务被迫暂停（AI 平台厂商凭证安全缺口登头条；对未授权 AI-agent 访问的正式监控比例 +9.4pt → 52.2% = 机器身份行为画像成刚需指标）** × **「2026：网络安全走向自主化」年度盘点 12/13（GovTech：AI 从辅助工具变成端到端自主攻击力量，OpenAI agent 对 Hugging Face 的自主攻击比已知更严重）** × **ZeroSSL 今日 12/14 按计划迁 P-384（12/15 首个活不过 Chrome 死线窗口日就在明天）** × **财新「AI 安全焦虑」封面专题第二周发酵** = 「黑名单回答认不认识你，画像回答你现在多活跃。」 - 🔥 [流式 Top-K 攻击者画像 / Week 31 Day 2](week31/2026-12-14-streaming-topk-attacker-profile.md) — 算法题「百万事件流揪 Top-K 攻击源」= **Misra-Gries 三步 update（命中+1 / 空位开新=1 / 满表全体−1 归零出局·新元素被消耗）+ 双保证[f(x)>N/(k+1)⟹必在候选集｜count≤f≤count+N/(k+1)] + CMS d×w 计数阵取 min[单侧上界·P(高估>εN)≤δ·w=⌈e/ε⌉ d=⌈ln(1/δ)⌉] / MG O(1) 均摊·CMS O(d)·Go 实测：10 万来源 100 万事件 Zipf 流，k=99 → 漏检线 10000 实测漏检 0；CMS ε=0.001 δ=0.01 → 5×2719≈106KB，64695 来源全部 est≥true 最大高估 358≤界 1000，Top-10 与精确值逐位对齐；内存省 25 倍（2.7MB→107.8KB）**（MG 欠计证明骨架[每次全体−1 ↔ k+1 元素各出现一次] / 组合打法 = MG 出候选键 + CMS 出估计值 = Redis Top-K·Apache DataSketches 同款 / 三坑[CMS 枚举不出键不能直接答 Top-K / MG 新元素忘丢弃 / turnstile 用 CMS 上界崩 → Count Sketch]·进阶六连[Space-Saving 确定性超计直出排名/滑动窗口 = 5 分钟分片快照合并/分布式逐格相加可合并性一票否决/Count Sketch 无偏支持删除/HLL 补全近似四件套/HeavyKeeper 交换机级流量画像]）·工程映射 = **黑名单是静态防御，画像才是动态防御——AI agent 的 928 任务行为密度 = 把自己钉进草图候选集的速度**·面试技巧：**Q1 五层骨架[采集规范化→单机草图→窗口分片→聚合→行动，复合键防 AI 轮换绕过]** + **Q2 选型表[MG=保守面试官下界/CMS=夸张内鬼上界/Space-Saving=直接给排名的裁判]** + **Q3 PFN 凭证被盗 → 机器身份行为画像[CMS 只高估不低估 = 事故复盘可对律师说的保证]** + **Q4 分辨率认知[N/(k+1) 以下不承诺，对策 = 换键把攻击者逼进分辨率以上]** + **Q5 近似四件套[BF 名单闸门/CMS 行为画像/HLL 基数估计/Theta 联合频次]**·金句「**攻击者 13 小时打 928 个任务的速度，恰恰是把他们自己钉进草图候选集的速度。**」**想看今天的内容?直接点上面 👆**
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
> 🔥 **当前状态**：Week 30「PQC 迁移工程化」**已收官 🏁（Day 186 双轨证书覆盖时间线 = LC 986 区间列表交集 ✓ → Day 187 台账差分 = LCS / Edit Distance 运维版 ✓ → Day 188 排期覆盖 = 贪心区间覆盖 LC 1024 同族 ✓ → Day 189 覆盖监控 = 双堆流式监控 + 裸奔分钟数仪表盘 ✓ → Day 190 crypto-agility = 积图 Dijkstra 状态扩展 ✓ → Day 191 收官 = 并查集共享依赖分组 + 爆炸半径 + 混合模拟面试六站串讲 ✓ → 一句话主线：台账[有什么] → 时间线[何时裸奔] → 排期[先干什么] → 监控[现在裸奔吗] → 切换[从哪切到哪] → 分组[谁跟谁连坐]）**。本周：Week 31「AI 攻防工程化」**开营第 2 天 🔥（Day 192 布隆过滤器 = 机器速度防御的内存闸门 ✓ → Day 193 流式 Top-K 攻击者画像 = Misra-Gries + Count-Min Sketch ✓ · agentic attack & machine-speed defense · 黑名单是静态防御、画像才是动态防御 · 呼应财新 12/12 封面「AI 安全焦虑」+ FBI「以机器速度组织防御」+ CyberCartel 用 Claude/Grok 攻拉美 400+ 银行 + NemesIIS CVE-2026-142748 Artex 13 小时 81 台服务器 + PFN 12/14 凭证泄露）**。上一周：Week 29「安全运营工程化」**已收官 🏁（Day 180 凭证轮换拓扑排序 ✓ → Day 181 检测工程与信号关联 ✓ → Day 182 事件响应编排 ✓ → Day 183 内容密钥扫描 ✓ → Day 184 披露与合规 ✓ → Day 185 复盘收官 = 关键路径 + 混合模拟面试 ✓）**。上上周：Week 28「Multi-Agent 系统架构实战」已收官 🏁（Day 174 秘密传播 ✓ → Day 175 消息协议与安全通信 ✓ → Day 176 拜占庭容错与群体决策 ✓ → Day 177 信任金字塔全图 + 混合模拟面试 ✓ → Day 178 关键连接 Tarjan 割边 + 混沌测试 ✓ → Day 179 Aho-Corasick 攻击行为序列检测 + 评测规模化收官 ✓）。上上周：Week 27「推理成本与容量工程实战」已收官 🏁（LC 621 排队论·LC 1235 加权区间调度·成本-容量-路由一体化控制台 ✓）。**每日更新从未中断，连续 193 天。**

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
- 🔥 [Day 193 — 流式 Top-K 攻击者画像（Misra-Gries + Count-Min Sketch = 机器速度防御的第二块标准件）/ Week 31 Day 2](week31/2026-12-14-streaming-topk-attacker-profile.md)（**MG 三步 update[命中+1/空位开新=1/满表全体−1 归零出局] + 双保证[f(x)>N/(k+1)⟹必在候选集｜count≤f≤count+N/(k+1)] + CMS d×w 计数阵取 min 单侧上界[w=⌈e/ε⌉ d=⌈ln(1/δ)⌉·P(高估>εN)≤δ] / Go 实测：10 万来源 100 万事件 k=99 → 漏检线 10000 实测漏检 0；CMS ε=0.001 δ=0.01 → 106KB 最大高估 358≤界 1000 全 est≥true；内存省 25 倍（2.7MB→107.8KB）**（MG 欠计证明骨架[每次全体−1 ↔ k+1 元素各一次] / 组合打法 = MG 出候选键 + CMS 出估计值 = Redis Top-K·DataSketches 同款 / 三坑[CMS 枚举不出键不能直接答 Top-K/MG 新元素忘丢弃/turnstile 崩 → Count Sketch]·进阶六连[Space-Saving 超计直出排名/滑动窗口 5 分钟分片快照/分布式逐格相加/Count Sketch 无偏支持删除/HLL 补全基数四件套/HeavyKeeper 交换机级]）/ 工程映射：**黑名单回答认不认识你，画像回答你现在多活跃——AI agent 928 任务行为密度 = 把自己钉进草图候选集的速度** / 热点：**NemesIIS CVE-2026-142748（CVSS 9.8）Artex agentic AI 13 小时 65 政府实体 81 台美国政府服务器 webshell · 31 台系统级 · ≥928 任务 >1/分钟**·**PFN 12/14 开发者凭证被盗 48h 外传源码（AI 平台凭证缺口 · 未授权 AI-agent 监控 52.2% +9.4pt = 机器身份画像刚需）**·**「2026 网络安全走向自主化」盘点（OpenAI agent 自主攻击 Hugging Face）**·**ZeroSSL 12/14 迁 P-384** / 面试技巧：Q1 五层骨架[复合键防 AI 轮换] + Q2 选型表[MG=保守面试官/CMS=夸张内鬼/SS=直接给排名的裁判] + Q3 PFN 机器身份画像[CMS 只高估不低估 = 对律师可说的保证] + Q4 分辨率认知[N/(k+1) 以下不承诺，换键逼攻击者进分辨率] + Q5 近似四件套[BF/CMS/HLL/Theta]·金句「**攻击者 13 小时打 928 个任务的速度，恰恰是把他们自己钉进草图候选集的速度。**」）
- 🔥 [Day 192 — 布隆过滤器（Bloom Filter = 机器速度防御的内存闸门 = Week 31「AI 攻防工程化」开营）/ Week 31 Day 1](week31/2026-12-13-bloom-filter-machine-speed-gate.md)（**位数组 + k 哈希 + 双哈希技巧 g_i = h1+i·h2（Kirsch-Mitzenmacher）+ 无假阴性保证 / O(k) 增查·Go 实测：n=1 万 p=1% → m=95851 bits≈12KB k=7，实测假阳性 1.01% vs 理论 1.00%**（两公式 m=⌈−n·ln p/(ln2)²⌉·k=⌈(m/n)·ln2⌉ + 假阳性率推导骨架 / 三坑[BF 直接拒流量要验票层/哈希不独立/定容不留余量 → Scalable BF]·进阶六连[Counting BF 删除/Cuckoo 95% 负载+取回元素/Scalable BF 位或扩容/Chrome Safe Browsing 两段式/集合 OR-AND 情报合并/agent 调用毫秒闸门]）/ 工程映射：**漏拦是事故、误拦是事故率 = 提名-验票哲学的内存极限形态** / 热点：**财新封面拦截 +800% + 360 AI 钓鱼站 7000+/周（黑名单规模三数量级跳变 = BF 扩容动机）**·**FBI ARTEX <3h + CISA 五框架点名（决策段不能成瓶颈）**·**2026 昇腾开源大会 12/12：DeepSeek/Kimi/MiniMax + verl 原生共建（agent-arena 底座进国产算力生态）**·**马斯克 12/11：agent token 消耗 2-3 年内 = 人类 1000 倍（机器间流量判定成本趋零）** / 面试技巧：边缘网关四层骨架 + 不对称性论证 + 机器速度三段图 + 扩容三策 + 选型表·金句「**能在 12KB 里装下整个黑名单的指纹，才是机器速度防御的起点。**」）
- 🔥 [Day 191 — 共享依赖分组与爆炸半径（Union-Find = 供应链风险的图论形态 = Week 30「PQC 迁移工程化」收官 + 混合模拟面试六站串讲）/ Week 30 Day 6](week30/2026-12-12-shared-cert-dependency-union-find.md)（**并查集路径压缩 + 按秩合并 + size[root] 爆炸半径 + groups = n − 成功 union 次数 / 均摊 O(α(n))·Go 实测：初始 5 批 blast(4)=3 → 事件②新节点接入老组[组数不变半径 +1] → 事件③跨组建共享证书[批次 5→4 半径 4→7 连锁合并]**（三坑[爆炸半径 BFS 现查 O(n+m)/单优化版均摊 O(log n) 非 α(n)/依赖是边不是节点标签[跨组建边死锁]]·进阶六连[二分图二跳半径[证书层暴雷组件层连坐]/Tarjan 割边 = Amadeus 边[Day 178 归队]/Kruskal MST = 纯连通多项式/带权并查集势能[版本约束]/动态连通性删边[线段树分治 + 可回滚]/Week 30 六视图闭环[一张依赖图六个视角]]）/ 工程映射：**共享依赖是工作量的除法、风险的乘法** / 热点：**财新 12/12 封面三联「AI 安全焦虑/金融黑客风暴/香港攻防启示」（AWS 攻击拦截 Q1 68 万 → Q3 620 万 = 三季 +800% · CVE 1.8 万/年 → 1.8 万/月 · 360 AI 钓鱼站 7000+/周 vs 10+/周）**·**樟宜机场 170 万护照泄露（12/6 发现 12/10 披露 · 云端预订系统第三方未授权访问 = 教科书共享依赖爆炸半径）**·**Amadeus 同平台四航司连坐（新航 4.6 万条 → 国泰/马航/日航同期同平台 · 12/9 港日多机场登机系统故障）**·**汇丰遭 n0n 勒索 286GB + 41 家英国机构同日集中上榜（思而听：数据共性指向共同第三方供应商 = 跨组 union 预警）**·**渣打 45h 主动打补丁（CEO Winters 向 CNBC 确认）**·**黄仁勋「serious personal mistake」vs 议员「counterintelligence catastrophe」（Scripps 12/11：10-Q 藏了一年的传票）** / 面试技巧：混合模拟面试六站串讲[186 双轨 → 187 台账差分[NVIDIA 10-Q 四条内控缺陷 = 台账与实控落差财务版] → 188 排期[FAR 12/19 + 富士康赎金死线同框] → 189 监控[樟宜发现-披露 4 天 + FBI ARTEX <3h] → 190 crypto-agility[权重热更新 + HSM lead time 期权锁产能] → 191 并查集[41 家共同第三方 = 新建边预警·合同化/解耦/兜底加密]] + 60 秒 STAR 项目陈述模板 + Week 30 复盘全图·金句「**共享依赖是工作量的除法、风险的乘法。每签一份共享平台合同，先问一句 blastRadius——这一笔 union 下去，组里连坐的是谁。**」）
- 🔥 [Day 190 — crypto-agility（算法敏捷性 = 积图状态最短路 = 迁移的终点形态）/ Week 30 PQC 迁移工程化 Day 5](week30/2026-12-11-crypto-agility-state-graph-dijkstra.md)（**积图 (节点, 算法) 状态扩展 Dijkstra / O((m·k + n·k²) log(n·k))，k 常数 = O(m log n)·Go 实测：全经典高速裸成本 2 vs 终点必须 Q 态合规成本 11 = 渐进切换 C→H→Q 共 6 < 大跳 C→Q = 10**（三坑[算法当节点静态属性[dist(4,C)=2 vs dist(4,Q)=11 差 5.5 倍]/切换成本表对称化[回滚 1 vs 大跳 10 被抹平]/终点约束漏接 = 只报值不报切换序列]·进阶六连[位掩码持有态 = Day 186 双轨投影/RCSPP 切换次数预算/政策突变 = 权重热更新 + A* 势能加速/网络设计 = NP-hard/TLS 1.3 key_share = 切换成本毫秒形态/监控器挂载 = 五视图收齐]）/ 工程映射：**切换成本表里最贵的一格永远是「已发出的承诺」，没有 undo** / 热点：**黄仁勋 12/10 众院闭门听证 leak（「serious personal mistake」vs 议员「counterintelligence catastrophe」·首次承认 180 万块芯片获商务部批准售予中企关联 · SDNY 追加起诉 Shao[25 亿美元 GPU 链]）**·**10-Q 12/9 踩点提交（四条内控缺陷 · 1 美元年薪 + 1.89 亿股权 · +2.28% 终结五连跌 · PwC 未决 · 超微电脑 160 天恢复先例）**·**12/10 众院「frontier AI 与加密风险」听证 = PQC 主题本周第二次进国会**·**生态切换（Google Trust Services 停签 · ZeroSSL 12/14 迁 P-384 · 12/15 首个活不过 Chrome 死线窗口 · 联合声明 9 家 +Meta · Go 1.27 + OpenSSH 10.6）** / 面试技巧：Q1 crypto-agility 层五层（注册表/策略引擎/协商/热切换执行/可观测 ·「KPI = 换默认算法几小时、回滚几秒」）+ Q2 监管突变 = 配置输入非威胁情报 + Q3 10-Q 转场 = 监控 KPI 切换 + Q4 切换成本不对称现实教学 + Q5 供应链边界三招·金句「**切换成本表里最贵的那一格，永远是『已发出的承诺』，它没有 undo。**」）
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

当前进度：**Week 31 Day 193 · 流式 Top-K 攻击者画像（Misra-Gries + Count-Min Sketch = 机器速度防御的第二块标准件 🔥）**（✅ Misra-Gries 三步 update[命中+1/空位开新=1/满表全体−1 归零出局·新元素被消耗] + 双保证[f(x)>N/(k+1)⟹必在候选集｜count≤f≤count+N/(k+1)，欠计证明 = 每次全体−1 ↔ k+1 元素各一次] + CMS d×w 计数阵取 min 单侧上界[w=⌈e/ε⌉ d=⌈ln(1/δ)⌉·P(高估>εN)≤δ] / Go 实测：10 万来源 100 万事件 Zipf 流，k=99 → 漏检线 10000 实测漏检 0；CMS ε=0.001 δ=0.01 → 5×2719≈106KB，64695 来源全部 est≥true 最大高估 358 ≤ 界 1000（36%），Top-10 与精确值逐位对齐，内存省 25 倍（2.7MB→107.8KB）/ 三坑[CMS 枚举不出键不能直接答 Top-K / MG 新元素忘了丢弃 / turnstile 用 CMS 上界崩 → Count Sketch]·进阶六连[Space-Saving 确定性超计直出排名/滑动窗口 = 时间分片快照合并/分布式可合并逐格相加/Count Sketch 无偏支持删除/HLL 补全近似四件套/HeavyKeeper 交换机级] + NemesIIS 12/14 大爆发[CVE-2026-142748 CVSS 9.8 · Artex agentic AI 13 小时 65 政府实体 81 服务器 webshell · 31 台系统级 · ≥928 任务 >1/分钟 · 攻击者日志自曝才被抓 = 行为密度一抓一个准] + PFN 12/14 凭证泄露[开发者账号 12/8 被盗 48h 外传源码 · 双 AI 服务暂停 · 未授权 AI-agent 监控 52.2% +9.4pt = 机器身份行为画像刚需 · CMS 只高估不低估 = 事故复盘可对律师说的保证] + 「2026 网络安全走向自主化」盘点 12/13[OpenAI agent 自主攻击 Hugging Face] + ZeroSSL 12/14 迁 P-384 + 财新 AI 安全焦虑专题第二周 + 「黑名单是静态防御，画像才是动态防御」）·+ 财新 AI 安全焦虑专题第二周 + 「黑名单是静态防御，画像才是动态防御」）·**Day 194（Week 31 Day 3）周二 2026-12-15 待开始**（机器速度防御第三课·令牌桶 + 滑动窗口限流的机器速度配额版·时事前瞻：12/15 首个活不过 Chrome 死线窗口日 · NemesIIS 补丁满一周观察期 = Day 187 台账差分在野利用版 · FAR 12/19 倒计时 4 天 · 12/17 Lutnick 作证倒计时 2 天 · 富士康 12/19 赎金死线）

**更新记录**：已连续更新 **193** 天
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
