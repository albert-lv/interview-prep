# 🎯 Interview Prep - 每天一道题,六周拿下大厂 Offer

[![Progress](https://img.shields.io/badge/进度-Week%2030%20Day%20187-blue)](./memory/interview-prep.md)
[![Daily Update](https://img.shields.io/badge/🔥%20每日更新-已连续%20187%20天-success)](https://github.com/albert-lv/interview-prep/commits/main)
[![Last Commit](https://img.shields.io/github/last-commit/albert-lv/interview-prep/main?label=上次更新)](https://github.com/albert-lv/interview-prep/commits/main)
[![Topics](https://img.shields.io/badge/覆盖-算法%20%7C%20OS%20%7C%20网络%20%7C%20系统设计-orange)]()

> **不是收藏夹吃灰,是真的每天都在更新。**
>
> 每天 20:42 自动推送:一道算法题 + 一页面试速查。跟着走,6 周后你会感谢自己。
>
> 🎉 **连续更新 187 天，从未中断！**

---

## 📌 这是什么?

一个 **每天更新、结构清晰、直接可用** 的面试准备仓库。

| 特性 | 说明 |
|---|---|
| 🔄 **每日双更** | 早上 Agent 工具技巧，晚上算法 + 面试考点，**已经连续更新 187 天** |
| 📅 **6 周系统计划** | 不是零散刷题,按主题递进(DP → 数据结构 → 网络 → 系统设计) |
| 🎤 **面试导向** | 每道题带「面试官会怎么问」+「一句话速答」 |
| ✅ **可运行代码** | 不是伪代码,是能直接 `gcc` 或 `go run` 的 |

### 今日更新（Day 187 · 2026-12-08 · Week 30 Day 2）— 台账差分（LCS / Edit Distance 运维版 = 迁移周报最小编辑脚本：集合语义双指针 O(n+m) + 序列语义 LCS DP O(n·m) + 回溯·= 幸存 / ~ 修改 / - 消失 / + 新增）/ PQC 迁移工程化 Day 2 — 🔥 **CrowdStrike 披露 AI 黑客一周三连击破企业 SSO（12/7：同一攻击者 10/4、10/5、10/9 连续入侵三家企业 Apereo CAS 单点登录——美国物流、跨国保险、美国保险·执行速度一次比一次快·最短 6 分钟破解加密程序·SpEL 注入漏洞与 Apereo 9/8 披露的未授权 RCE 吻合·所有命令由 CAS 主程序派生的异常子进程发起 = 「攻击者已经在做差分了——异常子进程就是台账里没有的新实体」的现成案例）** × **NHN Cloud 英伟达 GPU 驱动漏洞（12/6：黑客利用 GPU 驱动漏洞入侵 hypervisor·光州 AI 数据中心·11/29 首次入侵·12/7 英伟达夜盘跌超 4% = AI 基础设施供应链事件·「hypervisor/驱动版本不在密钥台账里」正是台账覆盖盲区）** × **香港金融业连环网络攻击（12/8 今天：渣打网银中断 45 小时·八达通大规模资料外泄·新加坡大华继显约 8.5 万用户——金管局/证监会/保监局/积金局四大监管机构联合示警「预料资料外泄情况将会持续」·星展 CEO 同场表态「量子技术时代没有人能确保绝对安全，AI 代理更容易发现加密技术潜在漏洞」= PQC 迁移紧迫性金融业现场背书）** × **Docker Sandboxes CVE-2026-136998（12/1：Endor Labs 披露高危漏洞波及 13 项内置 AI 服务·恶意更新让 Docker 代理无弹窗无日志把真实 API 密钥静默外发 = 密钥「怎么没的」又多一种答案）** × **黄仁勋 12/9 众院情报闭门听证 = 明天 · FAR Council 12/19 截止倒计时 11 天 · NIST 修订版弃用时间表发布窗口（12/3「soon」）** = 「不回看的台账是死台账——新增是速度，消失是警报，幸存超过阈值是违规。」 - 🔥 [台账差分（LCS / Edit Distance 运维版）/ PQC 迁移工程化 Day 2](week30/2026-12-08-crypto-inventory-snapshot-diff-lcs.md) — 算法题「上周快照 vs 本周快照 = 最小编辑脚本（= 幸存 / ~ 修改 / - 消失 / + 新增）」= **集合语义排序 + 双指针 merge O(n+m) + 序列语义 LCS DP O(n·m) + 回溯**（Go 实测：~ 续期 / - RSA 下线 = 迁移进展 / + 无 owner 永不过期密钥 = 影子警报 / + ML-DSA = 好消息·三坑：语义澄清先于算法/cost model 决定周报观感[~ = 1 次变更不是 - + 两条]/fingerprint 稳定 + 字段级 diff·进阶六连：map-reduce 分桶 diff / diff 的 diff = 迁移加速度二阶导报警 / 指纹不稳 → record linkage 二级匹配 / Myers O(ND) 甜区 / diff 接规则引擎 = 影子密钥·异常消失·到期未轮换三规则 / 快照 vs 事件溯源 = Merkle 审计链对偶）·面试技巧：Q1 周报系统五层设计（扫描 → 快照 → 差分 → 指标 → 告警·「台账第一公民是责任不是密钥」）+ Q2 CrowdStrike 6 分钟攻击 vs 周级盘点三层应对（按暴露面加权分层采样 / 事件驱动 diff 分钟级告警 / SOAR 预定义）+ Q3 NHN GPU 漏洞台账三层扩圈（载体入台账 / 版本漂移进 ~ 通道 / HSM-TEE 让载体被控 ≠ 密钥泄露）+ Q4 周报没人看四步（诊断三宗罪 / 翻译成账目·速度缺口一个数字 / 定向告警替代群发 / 借外部死线做杠杆）+ Q5 「量子时代没人绝对安全」两面框架（HNDL 账本 / AI 近忧量子远忧同一张药方 / 落点 = 裸奔分钟数）·金句「**台账不是快照，是差分。攻击者已经在做差分了——它比你更清楚你的系统这周多了什么。**」**想看今天的内容?直接点上面 👆**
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
> 🔥 **当前状态**：Week 30「PQC 迁移工程化」**进行中 🔥（Day 186 双轨证书覆盖时间线 = LC 986 区间列表交集 ✓ → Day 187 台账差分 = LCS / Edit Distance 运维版 ✓ → Day 188 排期覆盖[贪心区间覆盖 LC 1024 同族] 待开始）**。上一周：Week 29「安全运营工程化」**已收官 🏁（Day 180 凭证轮换拓扑排序 ✓ → Day 181 检测工程与信号关联 ✓ → Day 182 事件响应编排 ✓ → Day 183 内容密钥扫描 ✓ → Day 184 披露与合规 ✓ → Day 185 复盘收官 = 关键路径 + 混合模拟面试 ✓）**。上上周：Week 28「Multi-Agent 系统架构实战」已收官 🏁（Day 174 秘密传播 ✓ → Day 175 消息协议与安全通信 ✓ → Day 176 拜占庭容错与群体决策 ✓ → Day 177 信任金字塔全图 + 混合模拟面试 ✓ → Day 178 关键连接 Tarjan 割边 + 混沌测试 ✓ → Day 179 Aho-Corasick 攻击行为序列检测 + 评测规模化收官 ✓）。上上周：Week 27「推理成本与容量工程实战」已收官 🏁（LC 621 排队论·LC 1235 加权区间调度·成本-容量-路由一体化控制台 ✓）。**每日更新从未中断，连续 187 天。**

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
- 🔥 [Day 187 — 台账差分（LCS / Edit Distance 运维版 = 迁移周报最小编辑脚本：集合语义双指针 O(n+m) + 序列语义 LCS DP O(n·m) + 回溯·= 幸存 / ~ 修改 / - 消失 / + 新增）/ Week 30 PQC 迁移工程化 Day 2](week30/2026-12-08-crypto-inventory-snapshot-diff-lcs.md)（**排序 + 双指针 merge + LCS DP 回溯**（Go 实测：~ 续期 / - RSA 下线 = 迁移进展 / + 无 owner 永不过期 = 影子警报·三坑：语义先于算法/cost model/fingerprint 稳定·进阶六连：map-reduce 分桶 / diff 的 diff 二阶导 / record linkage 二级匹配 / Myers O(ND) / diff 接规则引擎三规则 / 快照 vs 事件溯源 = Merkle 对偶）/ 工程映射：**不回看的台账是死台账——新增是速度，消失是警报，幸存超阈值是违规** / 热点：**CrowdStrike AI 黑客一周三连击破 CAS SSO（12/7：10/4-10/9 三家·最短 6 分钟·SpEL 注入·异常子进程 = 差分检测形态）**·**NHN Cloud 英伟达 GPU 驱动漏洞（12/6：hypervisor 被入侵·英伟达跌 4%·台账盲区案例）**·**香港金融业连环攻击（12/8：渣打 45h·八达通·大华继显 8.5 万·四机构联合示警 + 星展 CEO 量子表态）**·**Docker Sandboxes CVE-2026-136998（13 项 AI 服务密钥静默外发）** / 面试技巧：周报系统五层设计 + 6 分钟攻击 vs 周级盘点三层应对 + GPU 漏洞台账三层扩圈 + 周报没人看四步 + 「没人绝对安全」两面框架·金句「**攻击者已经在做差分了——它比你更清楚你的系统这周多了什么。**」）
- 🔥 [Day 186 — 双轨证书覆盖时间线（LC 986 区间列表交集 = PQC 迁移版：max(lo)/min(hi) 双指针·end 小者前进·O(m+n)·裸奔窗口 = 并集补集）/ Week 30 PQC 迁移工程化开营](week30/2026-12-07-pqc-migration-dual-track-coverage.md)（**交集双指针 + 并集归并 + 补集 = 裸奔窗口**（Go 实测：经典第二张续签晚 65 天 × PQC 到期没人续 = 裸奔 [396,429] 34 天·单轨风险期 301 天 = 41% 横跨 Chrome 2027/3/15 断信死线·三坑[闭/半开区间语义/推错指针/脏数据先 merge]·进阶六连[≥2 层扫描线/裸奔进 SLA/最少张数贪心覆盖 LC 1024/lead time 前置/签发依赖拓扑层序/双堆流式监控器]）/ 工程映射：**进度不看签发量，看裸奔分钟数** / 热点：**NSA 拟限制 AI 密码研究（12/6 曝出 12/7 发酵：安全许可制·谷歌/Anthropic/OpenAI 已暂停敏感密码研究·Altman 证实·Crypto Wars 2.0）**·**Cloudflare Quantum Leap（12/3：全线 PQC 2029→2027·73% 已 PQ·供应商死线入合同）**·**NIST IR 8547 终版（2030 deprecated 全强度/2035 禁用·FAR 12/19）**·**Chrome 2027/3/15 停信 P-256 CA key**·**FBI 12/6 PSA（AI 机器速度入侵）** / 面试技巧：迁移五层设计 + NSA 许可制两面论述 + Mosca 定理算账（医疗数据 2005 年最迟开工）+ hybrid vs PQ-only（回滚设计）+ 「2030 还早」四步推进·金句「**迁移不是把 RSA 换成 ML-KEM，而是让任意时刻、任意客户端，至少有一层密码学在站岗。**」）
- 🏁 [Day 185 — 事件全链路收敛时间（拓扑排序 + 关键路径 DP：Kahn 剥离·dp[v] = dur[v] + max(dp[u])·O(V+E)·复盘会终极问题「还要多久」）/ Week 29 复盘收官日](week29/2026-12-06-week29-finale-critical-path-security-ops.md)（**Kahn + 关键路径：Go 实测 DoorDash 式 12 任务 DAG = 29h·关键路径 7 节点·执法协调 slack=8h·三坑[dp 初始化/拓扑序当答案/环检测]/进阶六连[parent 回溯/k 有限 = NP-hard + 列表调度 2-1/k/压缩只压关键路径/PERT 三点/共享小组退回双堆/增量拓扑]** / 五课串讲一张图：检测压缩窗口 → 止血单调收敛 → 清点资产 → 分配带宽 → 兑现承诺 → 关键路径保证诚实 / 热点：**DoorDash 周末跟踪（12/6 shattered.io：4 国 0 计数·accessed vs taken 措辞·FBI ARTEX + GTG-1002 80-90% 战术工作）**·**Cloudflare Project Quantum Leap（12/3：PQC 全线 2029→2027·73% 连接已 PQ）**·**NIST 预告更激进时间表（方向已给日期未出）**·**OpenAI + Anthropic 12/5 据报道联合声明** / 面试技巧：全链路系统五层设计 + AI 攻击检测响应 + Cloudflare 速度三层拆解 + 复盘会五步法 + 收官五连自检·金句「**所有『响应快』的故事，拆开都是『准备早』。**」）
- 📋 [Day 184 — 并发披露义务排期（排序 + 最小堆 = 合规团队要几个人：先释放已交稿再派活·最大区间重叠 = 峰值并发·O(n log n)）/ 披露与合规日](week29/2026-12-05-disclosure-compliance-concurrent-obligations.md)（**按 discover 排序 + 小顶堆·for 循环释放 submit <= discover·堆 max = 最少专员**（Go 实测：拖到最后披露峰值 3 vs Todoist 式 10min 披露峰值 2 = 披露速度 = 合规容量管理·三坑：释放派活顺序/<= 无缝衔接/只 peek 不 pop·进阶：专员异构分桶/Moore-Hodgson 迟交数/抢占告警/Merkle 审计/峰值报告/时钟计算器最该单测） / 工程映射：**披露拖延 = 推高自己的并发峰值** / 热点：**DoorDash 披露 AI 工具攻击（12/3-4：负面披露 = 密码支付卡未受影响 + 执法 + 独立 IR 双背书）**·**NSA 双声明结构（别恐慌 × 别拖延·分受众）**·**Matthew Prince「can't give you all the details yet」+ NIST 先方向后死线 = 披露 what/who/when 暂缓 how**·**Tailscale 本周发版 ML-KEM-768（合规以天计）** / 面试技巧：披露时机四约束框架 + GDPR 72h 从「意识到」起算 + 五受众五颗粒度 + 披露流水线五层设计 + 「老板不让上报」升级五步·金句「**披露决策不是即兴创作，而是预演剧本的执行——对监管快，对用户准，对攻击者慢。**」）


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

当前进度：**Week 30 Day 187 · 台账差分（LCS / Edit Distance 运维版 = 迁移周报最小编辑脚本）**（✅ 集合语义排序 + 双指针 merge O(n+m) + 序列语义 LCS DP O(n·m) + 回溯·Go 实测：~ 续期 / - RSA 下线 = 迁移进展 / + 无 owner 永不过期 = 影子警报·三坑[语义澄清先于算法/cost model 决定周报观感/fingerprint 稳定 + 字段级 diff]·进阶六连[map-reduce 分桶 diff / diff 的 diff 二阶导报警 / record linkage 二级匹配 / Myers O(ND) 甜区 / diff 接规则引擎三规则 / 快照 vs 事件溯源 = Merkle 对偶] + CrowdStrike AI 黑客一周三连击破 CAS SSO 12/7 披露[10/4-10/9 三家·最短 6 分钟·SpEL 注入·异常子进程 = 差分检测形态] + NHN Cloud 英伟达 GPU 驱动漏洞 12/6[hypervisor 被入侵·英伟达跌 4%·台账盲区案例] + 香港金融业连环攻击 12/8[渣打 45h·八达通·大华继显 8.5 万·四机构联合示警 + 星展 CEO「量子时代没人绝对安全」] + Docker Sandboxes CVE-2026-136998[13 项 AI 服务密钥静默外发] + 「不回看的台账是死台账」+ 周报系统五层设计 + 6 分钟攻击三层应对 + GPU 漏洞台账三层扩圈 + 周报没人看四步 + 「没人绝对安全」两面框架[HNDL 账本·落点 = 裸奔分钟数]）·**Day 188（Week 30 Day 3）周三 2026-12-09 待开始**（排期覆盖：最少证书张数覆盖 [T0, T1] = 贪心区间覆盖 LC 1024 同族 = 采购续期排期标准形·时事前瞻：黄仁勋众院情报闭门听证 12/9 今天开完即有料 · FAR 12/19 倒计时 10 天 · NIST 修订时间表发布窗口 · 香港金融攻击后续[八达通人数·渣打根因] · CrowdStrike 案受害者是否公开点名）

**更新记录**：已连续更新 **187** 天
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
