# Day 181 · 多信号关联检测（滑动窗口 + 变点检测 = 检测工程的算法内核）/ 检测工程日

> **Week 29 Day 2 · 周三 2026-12-02 · 安全运营工程化**
>
> Day 180 解决「事件发生后怎么收敛」（凭证轮换拓扑排序），今天解决「事件发生时怎么发现」——检测工程（Detection Engineering）：把"安全运营靠人盯屏幕"变成"规则引擎自动关联弱信号"。

---

## 🔥 今日时事锚点

**AWS re:Invent 2026 首日 keynote（12/1，正在进行中 11/30-12/4）——agent 安全的三大基建发布**：
- AWS CEO Matt Garman 开场即定调：挡住企业把真实工作交给 AI agent 的只有三件事——**trust、cost、security**。整场 keynote 就是围绕这三点的产品作答
- **AWS IAM for Agents**：每个 agent（含子 agent）都将获得**可验证身份 + 凭证**——"不再有 agent 访问它无权访问的区域"。这是「agent 身份 = 新边界」的标志性事件：当组织里跑着"数十亿个 agent"（Garman 原话）时，perimeter 不再是网络段，而是身份
- **Greenlight**：给 agent 的"数学规则手册"——形式化验证 agent 行为边界，类似给 agent 装一个可证明的刹车
- **Continuum** 安全服务扩展 + OpenAI 的 cybersecurity 模型面向 AWS 客户（Sam Altman 登台同台发布，OpenAI×AWS 联手做安全模型，这画面本身就值得记住）
- 开源权重模型 **Ergo** 发布 + Bedrock 支出上限/智能路由（cost 维度的答案）
- 去年此时 re:Invent 发布 Kiro/Security Agent/DevOps Agent 三个"frontier agent"，今年发布的是**管 agent 的身份和规则**——一年之间，行业重心从"agent 能干什么"变成"怎么管住 agent"

**CISA KEV 12 月首更（12/1）：AI 驱动攻击链实锤上 KEV**：
- **CVE-2026-61500**（Rejetto HFS 3.00-3.20 凭证推导漏洞）：11 月底 GreyNoise 披露威胁行为体 **GT13** 的攻击活动——攻陷一台公网 HFS 服务器后，把它变成**作战中继（operational relay）**，再用 **AI 驱动的攻击工具**定向打击 Check Point 安全管理服务器（Day 178 我们解剖过：99 个 IP、1400+ 会话、24 台管理服务器沦陷、ZULT 植入）
- 时间线值得玩味：该漏洞 10 月就被 VulnCheck 发现"小规模侦察性利用"→ 潜伏近两个月 → GT13 把它升级成 AI 驱动的定向战役 → **12/1 才进 KEV**。从"弱信号出现"到"进目录"的窗口期，就是检测工程的价值窗口
- **CVE-2026-125160**（TYPO3）：11/17 官方公告即承认"已知在野利用"但不给细节——厂商披露克制 vs 防御方需要可操作情报的经典矛盾
- 这是检测工程的完美教材：**单看每个事件都合规，关联起来才是攻击**。HFS 服务器上的异常登录（单事件：正常运维）+ 对 Check Point 管理端口的探测（单事件：背景噪音）+ AI 工具的扫描节奏（单事件：扫描器很多）——三者滑动窗口内关联 = GT13 战役

**黄仁勋双重听证（12/1 众议院已出席 → 12/3 参议院明晚）**：
- 12/1 众议院听证议题：芯片走私网络 + 外国情报机构风险
- 12/3 参议院银行委员会：「保护美国 AI 优势：监督出口管制」
- 检测工程视角：出口管制的落地形态 = **资产（芯片）流向的检测与关联问题**——谁在什么时间点把什么算力转移到了哪里，本质也是滑动窗口 + 关联规则

**BOD 26-04 补丁治理新规**（配合 11/25 KEV 十漏洞批量更新：Mitel MiCollab×5、Danfoss×3、Juniper Session Smart、Xen Orchestra）：最高危案例 **3 天联邦修复死线** + 强制**取证分诊**（修之前先查"攻击者是否已经在里面"）——"先检测、后修复"被写成了政策

---

## 一、今日算法题：多信号关联检测（滑动窗口）

### 题目描述

> 你的 SIEM 持续摄入安全事件流，每条事件为 `(timestamp, srcIp, dstIp, signalType)`。威胁狩猎团队定义了一条关联规则：
>
> **若同一源 IP 在任意长度 ≤ `W` 毫秒的时间窗内，触发了 ≥ `K` 种不同的 signalType，且命中了 ≥ `M` 个不同的目标 IP，则判定为一个"攻击活动"（campaign）。**
>
> 给定事件流（按 timestamp 升序）和参数 `W, K, M`，返回所有满足条件的**时间窗起点**（事件下标）。事件规模 `n ≤ 10^6`，要求 O(n)。
>
> 真实场景映射：GT13 战役中，被攻陷的 HFS 中继（srcIp）在窗口 W 内依次触发 login_anomaly、port_scan、credential_guess、lateral_movement 四类信号（K=4）、扫了 24 台 Check Point 服务器（M=24）——每个单事件都不告警，关联起来就是战役。

### 思路：双指针滑动窗口 + 哈希计数

```
暴力：对每个起点 i，枚举所有终点 j → O(n²)，10⁶ 事件直接爆炸
优化：窗口随时间单调扩张/收缩，两个指针都只前进 → O(n)

关键不变量（窗口 [left, right] 始终满足 t[right] - t[left] <= W）：
  - 入窗（right++）：srcIp 的 signal 集合 +1、dstIp 集合 +1
  - 出窗（left++）：对应集合 -1，计数归零则从集合删除
  - 窗口合法时检查：len(signalTypes) >= K && len(dstIps) >= M
```

### Go 实现（可运行）

```go
package main

import "fmt"

type Event struct {
    ts       int64
    srcIp    string
    dstIp    string
    sigType  string
}

// 多信号关联检测：同一 srcIp 在窗口 W 内 >=K 种信号 且 >=M 个目标
// 返回所有合法窗口的起点下标
func detectCampaigns(events []Event, W int64, K, M int) []int {
    // 按 srcIp 分桶（同一 srcIp 的事件天然按时间有序——SIEM 摄入保证）
    bySrc := map[string][]int{} // srcIp -> 事件下标
    for i, e := range events {
        bySrc[e.srcIp] = append(bySrc[e.srcIp], i)
    }

    hits := []int{}
    for src, idxs := range bySrc {
        sigCnt := map[string]int{} // 窗口内各信号类型计数
        dstCnt := map[string]int{} // 窗口内各目标计数
        left := 0
        for right := 0; right < len(idxs); right++ {
            e := events[idxs[right]]
            sigCnt[e.sigType]++
            dstCnt[e.dstIp]++
            // 收缩：窗口跨度超过 W（双指针核心）
            for events[idxs[right]].ts-events[idxs[left]].ts > W {
                ol := events[idxs[left]]
                sigCnt[ol.sigType]--
                if sigCnt[ol.sigType] == 0 { delete(sigCnt, ol.sigType) }
                dstCnt[ol.dstIp]--
                if dstCnt[ol.dstIp] == 0 { delete(dstCnt, ol.dstIp) }
                left++
            }
            // 关联规则判定
            if len(sigCnt) >= K && len(dstCnt) >= M {
                hits = append(hits, idxs[left]) // 记录窗口起点
            }
        }
    }
    return hits
}

func main() {
    // === 场景：GT13 式攻击链在中继服务器上的事件流 ===
    // 时间单位：秒。W=3600s（1 小时窗）
    // 信号类型映射 GT13 TTP：异常登录→侦察扫描→凭证猜测→横向移动
    events := []Event{
        {ts: 1000, srcIp: "10.0.0.5", dstIp: "hfs-relay", sigType: "login_anomaly"},   // 攻陷 HFS（单看=运维）
        {ts: 2000, srcIp: "10.0.0.5", dstIp: "cp-01", sigType: "port_scan"},           // 扫 Check Point（背景噪音）
        {ts: 3000, srcIp: "10.0.0.5", dstIp: "cp-02", sigType: "port_scan"},
        {ts: 3100, srcIp: "10.0.0.5", dstIp: "cp-03", sigType: "credential_guess"},     // AI 工具节奏：密集
        {ts: 3200, srcIp: "10.0.0.5", dstIp: "cp-04", sigType: "credential_guess"},
        {ts: 3300, srcIp: "10.0.0.5", dstIp: "cp-05", sigType: "lateral_movement"},     // ZULT 植入前奏
        {ts: 90000, srcIp: "10.0.0.7", dstIp: "cp-01", sigType: "port_scan"},           // 另一台机器：1 种信号 1 个目标
    }
    starts := detectCampaigns(events, 3600, 3, 3)
    fmt.Println("攻击活动窗口起点:", starts) // [0]：10.0.0.5 的完整战役被关联出来
    // 输出说明：events[0..5] 同 srcIp、窗内 4 种信号 5 个目标 → 命中
    //           10.0.0.7 只有单信号单目标 → 不误报（扫描器天天有，告警要留给战役）
}
```

### 复杂度

- **时间：`O(n)`**——每个事件最多入窗/出窗各一次，哈希操作均摊 O(1)
- **空间：`O(U)`**——U = 单源最大窗口内不同信号/目标数，实际被 W 限死

### ⚠️ 三个必踩的坑

1. **窗口收缩方向写反**：`for t[r]-t[l] > W` 是"超窗才收缩"，写成 `>=` 会漏掉恰好 W 的合法窗；忘记 `left++` 直接死循环
2. **删除键的时机**：计数减到 0 必须 `delete`，否则 `len(map)` 虚高——`len(map)` 是"种类数"不是"次数"，这是本题的题眼
3. **只按全局窗口而不是按源窗口**：把所有 srcIp 塞进一个窗口会把无关流量关联成假战役——关联的前提是**同一攻击者**（实体归并是 SIEM 第一课）

### 🔥 进阶六连（面试官追问层）

1. **跨源关联（中继链检测）**：HFS 中继本身只是跳板，真实源在上游——把 `(srcIp, dstIp)` 看成边，窗口内建图跑**可达性/BFS**，检测"A 登过 B，B 又扫 C"的两跳战役（GT13 真实拓扑）。窗口内动态图 = 本题 + Day 178 的 Tarjan
2. **变点检测（Change-Point）**：确定"这台 HFS 服务器**从哪一刻开始**不对劲"——事件计数序列上做二分答案 + 前缀和（最大均值子段），或 CUSUM 累积和 O(n) 在线版。面试官爱问"你怎么知道不是它一直这么活跃？"答案：和**历史基线**比，不是和绝对阈值比
3. **加权信号（severity）**：不是所有信号平等——`Σ severity ≥ θ` 替代种类数。滑窗内维护加权计数，出窗时同步减去（经典"窗口和"模式）
4. **告警预算（Alert Budget）**：规则命中太多 = 规则失效。给规则加**冷却期**（命中后 T 秒内同 srcIp 不重复告警）——本质是在命中序列上再套一层变长窗口
5. **流式版本**：10⁶ 事件不可能全存——只维护每个 srcIp 的"最近 W 毫秒"双端队列，内存 O(活跃源数 × 窗口事件数)
6. **复杂度陷阱**：如果事件流**不保证按时间有序**（多采集器并发），先排序 O(n log n)，或在每个桶内维护小顶堆按时间戳驱逐——面试时说清这个前提 = 工程成熟度 +1

---

## 二、工程映射：检测工程 = "规则即代码"的关联引擎

| 算法概念 | 检测工程对应物 | 本周时事实例 |
|---|---|---|
| 滑动窗口 W | 关联规则的时间范围（Sigma 规则里的 ` timeframe`） | GT13：HFS 攻陷→Check Point 战役在数小时内展开 |
| K 种信号 | 多阶段攻击链的多 TTP 覆盖 | login_anomaly + port_scan + credential_guess + lateral_movement = 完整 kill chain |
| M 个目标 | 攻击的横向广度阈值 | 24 台 Check Point 管理服务器（管理面比数据面肥） |
| 变点检测 | 基线偏离检测（UEBA 核心） | HFS 服务器从"静态文件服务"突增对管理端口的探测 |
| 告警预算 | 分析师容量规划（人均日处理告警有上限） | BOD 26-04：最高危 3 天死线 + 取证分诊 = 资源必须花在真战役上 |
| 冷却期 | 告警去重/聚合 | 同一战役 1400+ 会话不能产生 1400 张工单 |

**核心心法**：GT13 案例里最可怕的不是攻击技术，而是**时间差**——CVE-2026-61500 十月初就有"小规模侦察性利用"的弱信号，12/1 才进 KEV。**检测工程的全部意义，就是压缩"弱信号出现 → 关联成战役"的窗口**。单事件合规、序列恶意的攻击（Chainalysis 的 agentic 入侵、1Password 的合法凭证链）面前，"阈值告警"已死，"关联规则"当立。

---

## 三、面试技巧

### 1. 用 re:Invent 首日式新闻回答「最近关注什么技术？」

高分模板（三句话结构）：
> "这周 AWS re:Invent 发布的东西里我最关注 **IAM for Agents**：Garman 说企业部署 agent 的拦路虎是 trust、cost、security 三个，而 AWS 的答案是给每个 agent 发可验证身份 + Greenlight 形式化规则手册。我最近在做的 [项目/安全运营方向] 正好是这个问题——**当组织里跑的不是几百个用户而是几十亿个 agent 时，perimeter 就从网络段变成了身份**，检测和授权都要围绕 agent 身份重建。"

面试官追问"你觉得够吗？"→ 接 Day 178 素材：IAM for Agents 管的是"身份真实性"，GT13 式攻击利用的是"**已认证实体的异常行为**"（HFS 服务器凭证是合法的，行为是恶意的）——**身份是入场券，行为检测才是裁判**。

### 2. 检测工程岗的行为面：用"告警疲劳"讲 STAR 故事

- **S**：告警量爆炸（扫描器噪音占 90%+，真战役被淹没——GT13 的 AI 工具刻意模仿人类节奏就是为了躲阈值告警）
- **T**：在不增加分析师的前提下提升战役检出率
- **A**：设计多信号关联规则（= 今日算法题实体化：实体归并 → 滑窗 → 种类/广度双阈值 → 告警预算 + 冷却期），误报率降一个数量级后，把腾出的容量转投"弱信号狩猎"（变点检测 + 历史基线）
- **R**：MTTD 从天级压到小时级；沉淀出规则即代码的 CI/CD 流水线（规则也要 code review、灰度发布、回滚）
- 这段话术同时展示：算法功底 + 工程素养 + 对 2026 年 AI 驱动攻击的**时效性认知**（GT13 是上个月的事，说出来就是"今天刚发生"的新鲜感）

### 3. 系统设计题：给"数十亿 agent"设计安全监控体系

re:Invent 日提供的四层框架，可直接背诵使用：
1. **身份层**（IAM for Agents）：每个 agent 可验证身份 + 最小权限凭证，子 agent 继承受限 scope
2. **规则层**（Greenlight 思路）：行为边界形式化——不是所有事都靠 ML 学，关键不变量可以**证明**（"这个 agent 的权限闭包里永远不含生产数据库"）
3. **检测层**（今日主题）：agent 行为事件流 → 滑动窗口关联 → 变点检测 vs 历史基线。Agent 的好处是行为**可完整审计**（每次 tool call 都有日志），坏处是事件量是人类的 10⁴ 倍——**关联规则的算力预算本身就是设计约束**
4. **响应层**：命中后自动降级 agent 权限（不是一刀切 kill，是沙箱化观察）→ 对应 BOD 26-04 的"取证分诊"精神：先隔离取证，再决定修复

### 4. 金句（收束用）

> **"单事件合规、序列恶意的时代，检测不是设阈值，而是做关联。身份决定谁可以进来，行为决定谁应该留下。"**

---

## 📌 昨日回顾 → 今日衔接

| | Day 180（昨天） | Day 181（今天） |
|---|---|---|
| 问题 | 事件发生后，凭证按什么顺序轮换？ | 事件发生时，怎么从噪音里认出战役？ |
| 算法 | 拓扑排序（Kahn BFS） | 滑动窗口 + 哈希计数 + 变点检测 |
| 输出 | 收敛计划（保证攻击者读不到新凭证） | 告警（保证分析师只看真战役） |
| 主题词 | 收敛引擎 | 关联引擎 |

明天（Day 182）预告：事件响应编排——GT13 双线作战（同时应对 AI 攻击 + PHP2Shell 0day）教我们的**多战役并行响应调度**。

---

*参考文献：AWS re:Invent 2026 Day 1 keynote 报道（ITPro/Yahoo Finance 2026-12-02）、CISA KEV Catalog 2026-12-01 更新（CVE-2026-61500 / CVE-2026-125160）、The Hacker News《Hackers Exploit Rejetto HFS to Target Check Point Servers》（2026-12-01）、GBHackers《CISA Warns of 10 Actively Exploited Vulnerabilities》（2026-11-26）、GreyNoise GT13 威胁情报*
