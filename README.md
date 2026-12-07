# 🎯 Interview Prep - 每天一道题,六周拿下大厂 Offer

[![Progress](https://img.shields.io/badge/进度-Week%2030%20Day%20186-blue)](./memory/interview-prep.md)
[![Daily Update](https://img.shields.io/badge/🔥%20每日更新-已连续%20186%20天-success)](https://github.com/albert-lv/interview-prep/commits/main)
[![Last Commit](https://img.shields.io/github/last-commit/albert-lv/interview-prep/main?label=上次更新)](https://github.com/albert-lv/interview-prep/commits/main)
[![Topics](https://img.shields.io/badge/覆盖-算法%20%7C%20OS%20%7C%20网络%20%7C%20系统设计-orange)]()

> **不是收藏夹吃灰,是真的每天都在更新。**
>
> 每天 20:42 自动推送:一道算法题 + 一页面试速查。跟着走,6 周后你会感谢自己。
>
> 🎉 **连续更新 186 天，从未中断！**

---

## 📌 这是什么?

一个 **每天更新、结构清晰、直接可用** 的面试准备仓库。

| 特性 | 说明 |
|---|---|
| 🔄 **每日双更** | 早上 Agent 工具技巧，晚上算法 + 面试考点，**已经连续更新 186 天** |
| 📅 **6 周系统计划** | 不是零散刷题,按主题递进(DP → 数据结构 → 网络 → 系统设计) |
| 🎤 **面试导向** | 每道题带「面试官会怎么问」+「一句话速答」 |
| ✅ **可运行代码** | 不是伪代码,是能直接 `gcc` 或 `go run` 的 |

### 今日更新（Day 186 · 2026-12-07 · Week 30 Day 1 🔥 开营日）— 双轨证书覆盖时间线（LC 986 区间列表交集 = PQC 迁移版：max(lo)/min(hi) 双指针·end 小者前进·O(m+n)·裸奔窗口 = 并集补集）/ PQC 迁移工程化开营 — 🔥 **NSA 拟限制 AI 辅助密码研究（12/6 曝出、12/7 今天发酵：考虑安全许可制 + 限制商业 AI 用户发现弱点能力 + 重大进展通报 NSA·谷歌/Anthropic/OpenAI 已应要求暂停敏感密码研究·Altman 12/7 播客证实 = 90 年代 Crypto Wars 以来最严讨论，而 OpenAI+Anthropic 12/5 刚自证「未发布前沿模型独立发现经典密码学数学弱点」）** × **Cloudflare Project Quantum Leap（12/3：全线 PQC 从 2029 提前至 2027·73% 流量已 PQ·关键供应商 2027 死线写入合同 = 全网第一份公开迁移甘特图）** × **NIST 12/3 声明 + IR 8547 终版（2030 后全强度 RSA/ECC/P-256/Ed25519 deprecated·2035 禁用·EO 14412 联邦 2030/2031 双死线·FAR 规则 12/19 截止 = 12 天后·CBOM 要素 2027/3/19）** × **Chrome 2027/3/15 停信 ECDSA P-256 CA key（全屏 interstitial = 弃用做成用户可见 UI 事件）** × **FBI 12/6 PSA：黑客以机器速度用 AI 对关键基础设施发动多阶段入侵** × **黄仁勋 12/9 众院闭门听证倒计时 2 天** = 「进度不看签发量，看裸奔分钟数。」 - 🔥 [双轨证书覆盖时间线（LC 986 区间交集）/ PQC 迁移工程化开营](week30/2026-12-07-pqc-migration-dual-track-coverage.md) — 算法题「经典证书链 ∩ PQC 混合证书 = 双保险窗口？裸奔窗口？迁移进度看什么指标？」= **max(lo)/min(hi) 双指针·end 小者前进·交集 O(m+n) + 并集归并 + 补集 = 裸奔窗口**（Go 实测：经典第二张续签晚 65 天 × PQC 到期没人续 = 裸奔 [396,429] 34 天·单轨风险期 301 天 = 41% 且横跨 Chrome 断信死线·三坑：闭/半开区间语义/推错指针/脏数据先 merge·进阶六连：≥2 层扫描线/裸奔进 SLA/最少张数贪心覆盖[LC 1024]/lead time 前置/签发依赖拓扑层序/双堆流式监控器）·Week 30 五道工序图：双轨覆盖 → 台账差分 → 排期覆盖 → 日志监控 → crypto-agility·面试技巧：Q1 迁移五层设计（CBOM → Mosca 优先级 → 双轨执行 → 覆盖监控 → 传导）+ Q2 NSA 许可制两面论述（通报机制 = coordinated disclosure AI 版 vs 防守方自废武功 + Crypto Wars 史）+ Q3 Mosca 定理算账（X+Y>Z ⇒ 已晚·医疗数据 2005 年最迟开工·「IR 8547 不是威胁预测是日程表」）+ Q4 hybrid vs PQ-only 三层拆解（回滚设计 = 可逆性前提·Google 把弃用做成 UI 事件）+ Q5 「2030 还早」四步推进（威胁翻译成账目·12 个月低成本计划·别人死线当杠杆·给选择题不给最后通牒）·金句「**迁移不是把 RSA 换成 ML-KEM，而是让任意时刻、任意客户端，至少有一层密码学在站岗。进度不看签发量，看裸奔分钟数。**」**想看今天的内容?直接点上面 👆**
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
> 🔥 **当前状态**：Week 30「PQC 迁移工程化」**进行中 🔥（Day 186 双轨证书覆盖时间线 = LC 986 区间列表交集 ✓ → Day 187 台账差分[LCS 版] 待开始）**。上一周：Week 29「安全运营工程化」**已收官 🏁（Day 180 凭证轮换拓扑排序 ✓ → Day 181 检测工程与信号关联 ✓ → Day 182 事件响应编排 ✓ → Day 183 内容密钥扫描 ✓ → Day 184 披露与合规 ✓ → Day 185 复盘收官 = 关键路径 + 混合模拟面试 ✓）**。上上周：Week 28「Multi-Agent 系统架构实战」已收官 🏁（Day 174 秘密传播 ✓ → Day 175 消息协议与安全通信 ✓ → Day 176 拜占庭容错与群体决策 ✓ → Day 177 信任金字塔全图 + 混合模拟面试 ✓ → Day 178 关键连接 Tarjan 割边 + 混沌测试 ✓ → Day 179 Aho-Corasick 攻击行为序列检测 + 评测规模化收官 ✓）。上上周：Week 27「推理成本与容量工程实战」已收官 🏁（LC 621 排队论·LC 1235 加权区间调度·成本-容量-路由一体化控制台 ✓）。**每日更新从未中断，连续 186 天。**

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
week30/   # PQC 迁移工程化(双轨覆盖/台账差分/排期覆盖/日志监控/crypto-agility)
agent-tips/   # 每日 Agent 工具技巧(Claude Code / Kimi Code / Windsurf)
memory/       # 进度追踪 & 学习笔记
```

**最新内容**（倒序）：
- 🔥 [Day 186 — 双轨证书覆盖时间线（LC 986 区间列表交集 = PQC 迁移版：max(lo)/min(hi) 双指针·end 小者前进·O(m+n)·裸奔窗口 = 并集补集）/ Week 30 PQC 迁移工程化开营](week30/2026-12-07-pqc-migration-dual-track-coverage.md)（**交集双指针 + 并集归并 + 补集 = 裸奔窗口**（Go 实测：经典第二张续签晚 65 天 × PQC 到期没人续 = 裸奔 [396,429] 34 天·单轨风险期 301 天 = 41% 横跨 Chrome 2027/3/15 断信死线·三坑[闭/半开区间语义/推错指针/脏数据先 merge]·进阶六连[≥2 层扫描线/裸奔进 SLA/最少张数贪心覆盖 LC 1024/lead time 前置/签发依赖拓扑层序/双堆流式监控器]）/ 工程映射：**进度不看签发量，看裸奔分钟数** / 热点：**NSA 拟限制 AI 密码研究（12/6 曝出 12/7 发酵：安全许可制·谷歌/Anthropic/OpenAI 已暂停敏感密码研究·Altman 证实·Crypto Wars 2.0）**·**Cloudflare Quantum Leap（12/3：全线 PQC 2029→2027·73% 已 PQ·供应商死线入合同）**·**NIST IR 8547 终版（2030 deprecated 全强度/2035 禁用·FAR 12/19）**·**Chrome 2027/3/15 停信 P-256 CA key**·**FBI 12/6 PSA（AI 机器速度入侵）** / 面试技巧：迁移五层设计 + NSA 许可制两面论述 + Mosca 定理算账（医疗数据 2005 年最迟开工）+ hybrid vs PQ-only（回滚设计）+ 「2030 还早」四步推进·金句「**迁移不是把 RSA 换成 ML-KEM，而是让任意时刻、任意客户端，至少有一层密码学在站岗。**」）
- 🏁 [Day 185 — 事件全链路收敛时间（拓扑排序 + 关键路径 DP：Kahn 剥离·dp[v] = dur[v] + max(dp[u])·O(V+E)·复盘会终极问题「还要多久」）/ Week 29 复盘收官日](week29/2026-12-06-week29-finale-critical-path-security-ops.md)（**Kahn + 关键路径：Go 实测 DoorDash 式 12 任务 DAG = 29h·关键路径 7 节点·执法协调 slack=8h·三坑[dp 初始化/拓扑序当答案/环检测]/进阶六连[parent 回溯/k 有限 = NP-hard + 列表调度 2-1/k/压缩只压关键路径/PERT 三点/共享小组退回双堆/增量拓扑]** / 五课串讲一张图：检测压缩窗口 → 止血单调收敛 → 清点资产 → 分配带宽 → 兑现承诺 → 关键路径保证诚实 / 热点：**DoorDash 周末跟踪（12/6 shattered.io：4 国 0 计数·accessed vs taken 措辞·FBI ARTEX + GTG-1002 80-90% 战术工作）**·**Cloudflare Project Quantum Leap（12/3：PQC 全线 2029→2027·73% 连接已 PQ）**·**NIST 预告更激进时间表（方向已给日期未出）**·**OpenAI + Anthropic 12/5 据报道联合声明** / 面试技巧：全链路系统五层设计 + AI 攻击检测响应 + Cloudflare 速度三层拆解 + 复盘会五步法 + 收官五连自检·金句「**所有『响应快』的故事，拆开都是『准备早』。**」）
- 📋 [Day 184 — 并发披露义务排期（排序 + 最小堆 = 合规团队要几个人：先释放已交稿再派活·最大区间重叠 = 峰值并发·O(n log n)）/ 披露与合规日](week29/2026-12-05-disclosure-compliance-concurrent-obligations.md)（**按 discover 排序 + 小顶堆·for 循环释放 submit <= discover·堆 max = 最少专员**（Go 实测：拖到最后披露峰值 3 vs Todoist 式 10min 披露峰值 2 = 披露速度 = 合规容量管理·三坑：释放派活顺序/<= 无缝衔接/只 peek 不 pop·进阶：专员异构分桶/Moore-Hodgson 迟交数/抢占告警/Merkle 审计/峰值报告/时钟计算器最该单测） / 工程映射：**披露拖延 = 推高自己的并发峰值** / 热点：**DoorDash 披露 AI 工具攻击（12/3-4：负面披露 = 密码支付卡未受影响 + 执法 + 独立 IR 双背书）**·**NSA 双声明结构（别恐慌 × 别拖延·分受众）**·**Matthew Prince「can't give you all the details yet」+ NIST 先方向后死线 = 披露 what/who/when 暂缓 how**·**Tailscale 本周发版 ML-KEM-768（合规以天计）** / 面试技巧：披露时机四约束框架 + GDPR 72h 从「意识到」起算 + 五受众五颗粒度 + 披露流水线五层设计 + 「老板不让上报」升级五步·金句「**披露决策不是即兴创作，而是预演剧本的执行——对监管快，对用户准，对攻击者慢。**」）
- 🔑 [Day 183 — 内容密钥扫描（滑动窗口 + 增量熵 = 静态分析三件套之熵检测层：字符集分桶·H = log2(L) − Σc·log2c/L·O(1) 增量·极大段合并·O(m)）/ 内容密钥扫描日](week29/2026-12-04-content-secret-scanning-static-analysis-trio.md)（**熵公式变形 + 滑动窗口增量维护：T=Σc·log2c 每步只动两项 → O(1)/步·O(m) 全程**（Go 实测五样本：随机 32 字符 token H=5.00 命中 / AKIA 示例密钥模式层命中但熵仅 3.68 漏检 = 两层互补铁证 / UUID 拆碎淘汰 / hex SHA 熵上限 4.0 天然免疫 / 英文低熵免疫·三坑：0×log0=NaN/熵上限=log2(L) 阈值天花板/log2 vs ln 差 1.4427 倍·进阶：多窗口变长密钥/字符集归一化/结构白名单前置/AC 串联 = BM 提名-验票凭证版/拼接拆分 = 污点分析边界/SIMD + 查表 + mmap） / 工程映射：**三件套分层串联漏斗**（模式层[快准窄] → 熵层[广噪 O(m)] → 验证层[--only-verified 定生死]·每层为下一层降负） / 热点：**NSA 连夜警告 + 八大公司联合声明（12/3：立即加速 PQC 迁移·Anthropic 格密码研究动摇 ML-KEM/ML-DSA·Cloudflare CEO「Do not ignore this. Yes, it's a big deal.」）**·**2026 工具大洗牌（Gitleaks 维护模式→Betterleaks·TruffleHog 11/4 已验证 140 万活跃凭证·GitGuardian AI Hooks 拦 AI agent 上下文·GitHub 拆 Secret Protection 独立付费）**·**re:Invent 收官日（agent 上下文凭证 = 机器速度泄露面）** / 面试技巧：crypto inventory 五层设计（三件套盘点 → 拓扑序依赖 → 优先级 → hybrid 双轨 → 台账差分）+ 工具选型三连问 + 密钥泄露五步（发现→验证活跃→拓扑序轮换→历史清除 = 卫生→暴露面评估）+ 误报治理三层话术（数学天花板/结构白名单/分层漏斗）·金句「**扫描清单的尽头是资产台账——因为连加密算法本身都会过期。**」）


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

当前进度：**Week 30 Day 186 🔥 开营日 · 双轨证书覆盖时间线（LC 986 区间列表交集 = PQC 迁移版）**（✅ max(lo)/min(hi) 双指针·end 小者前进·交集 O(m+n)·并集归并 + 补集 = 裸奔窗口·Go 实测：经典第二张续签晚 65 天 × PQC 到期没人续 = 裸奔 [396,429] 34 天·单轨风险期 301 天 = 41% 横跨 Chrome 2027/3/15 断信死线·三坑[闭/半开区间语义/推错指针/脏数据先 merge]·进阶六连[≥2 层扫描线/裸奔进 SLA/最少张数贪心覆盖 LC 1024/lead time 前置/签发依赖拓扑层序/双堆流式监控器] + NSA 拟限制 AI 密码研究 12/6 曝出 12/7 发酵[安全许可制·谷歌/Anthropic/OpenAI 已暂停敏感密码研究·Altman 证实 = Crypto Wars 2.0] + Cloudflare Quantum Leap 12/3[全线 PQC 2029→2027·73% 流量已 PQ·供应商 2027 死线入合同] + NIST IR 8547 终版[2030 deprecated 全强度含 P-256/Ed25519·2035 禁用·EO 14412 联邦 2030/2031·FAR 12/19 截止 = 12 天后·CBOM 2027/3/19] + Chrome 2027/3/15 停信 P-256 CA key + FBI 12/6 PSA[AI 机器速度多阶段入侵] + Mosca 定理算账[X+Y>Z ⇒ 已晚·医疗数据 2005 年最迟开工·IR 8547 = 日程表] + NSA 许可制两面论述 + 「2030 还早」四步推进）·**Day 187（Week 30 Day 2）周二 2026-12-08 待开始**（台账差分：LCS / Edit Distance 的运维版 = 迁移周报最小编辑脚本·时事前瞻：黄仁勋 12/9 众院情报闭门听证·FAR 12/19 倒计时 11 天·NIST 修订时间表发布窗口·NSA 许可制细则·DoorDash 受影响人数）

**更新记录**：已连续更新 **186** 天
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
