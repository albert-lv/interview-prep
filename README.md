# 🎯 Interview Prep - 每天一道题,六周拿下大厂 Offer

[![Progress](https://img.shields.io/badge/进度-Week%2033%20Day%20206-blue)](./memory/interview-prep.md)
[![Daily Update](https://img.shields.io/badge/🔥%20每日更新-已连续%20206%20天-success)](https://github.com/albert-lv/interview-prep/commits/main)
[![Last Commit](https://img.shields.io/github/last-commit/albert-lv/interview-prep/main?label=上次更新)](https://github.com/albert-lv/interview-prep/commits/main)
[![Topics](https://img.shields.io/badge/覆盖-算法%20%7C%20OS%20%7C%20网络%20%7C%20系统设计-orange)]()

> **不是收藏夹吃灰,是真的每天都在更新。**
>
> 每天 20:42 自动推送:一道算法题 + 一页面试速查。跟着走,6 周后你会感谢自己。
>
> 🎉 **连续更新 206 天，从未中断！**

---

## 📌 这是什么?

一个 **每天更新、结构清晰、直接可用** 的面试准备仓库。

| 特性 | 说明 |
|---|---|
| 🔄 **每日双更** | 早上 Agent 工具技巧，晚上算法 + 面试考点，**已连续更新 206 天** |
| 📅 **6 周系统计划** | 不是零散刷题,按主题递进(DP → 数据结构 → 网络 → 系统设计) |
| 🎤 **面试导向** | 每道题带「面试官会怎么问」+「一句话速答」 |
| ✅ **可运行代码** | 不是伪代码,是能直接 `gcc` 或 `go run` 的 |

### 今日更新（Day 206 · 2026-12-27 · Week 33 Day 1 · 开营日 · 周日）— SBOM 构建与依赖图谱盘点（apt/pip/npm 三层混装统一建图 + 运行时可达性剪枝 = 盘点三连）= Week 33「AI 供应链安全工程化」开营 — **anacron 后门 Day 4（12/27：Raspbian 修复版 2.3-53.1 已在服务器上但包索引还挂 2.3-53 = apt upgrade 拿不到修复 · 「补丁已发布 ≠ 已修复」的极致样本）** × **雀巢 $80M 勒索死线昨天已过、无确认公开泄露 = 圣诞-新年攻击窗口实锤（Cloudflare：12 月以来响应呼叫 +3000% · Woolworths 两连击线上购物 2027 才恢复）** × **Anthropic 年末三连（Opus/Sonnet 5.6 更严研究限制 · SEC 要求 IPO 文件提 "super intelligence" · AI 自动发 85,077 个 bug 报告）** = 「图是供应链安全的 Day 0：对着建错的图跑再快的算法 = 对着空气救火」 - 🔥 [SBOM 构建与依赖图谱盘点 / Week 33 Day 1 · 开营日](week33/2026-12-27-sbom-dependency-graph-inventory.md) — 算法题「统一建图 + 运行时可达性 + 每日对账 = 盘点三连（canonical PURL ID map 去重 → 60 运行时入口多源 BFS 传递闭包 → 昨日位图 memcpy + 变更点补丁）」= **Go 实测五场景：A map 去重 952µs vs 朴素两两比对 14.07ms（14.8×·unique 2700 agree ✓）/ B 多源单遍 7.8µs vs 逐入口×60 并集 355.8µs（45.4×·agree ✓）可达 590/2700 = 21.9% → 78.1% 死包候选 / C 幽灵依赖 264/707（declared vs import）· pip 层可达仅 84/800 / D 增量 199µs vs 全量 375µs（1.9× = 诚实平庸数字：表示决定常数 + 入口变更必须全量）/ E 位图 Warshall n=1024 10.7ms 建全对可达表（CVE×包 对账 = 值）**（三坑[name 合并误杀跨生态/单应用入口漏 daemon·cron/增量不区分变更类型]·进阶六连[多版本节点/extras 虚线边/动态 import 双通道/layer digest 对齐 SBOM 差分/对账表 = Day205 影响面索引/SBOM 进 WORM 链防投毒后改清单]）·工程映射 = **五层盘点系统（主机级采集 → PURL 归一 → 统一建图含跨层边 → 静态全量×运行时可达双视图 → 每日对账闭环回挂 Day205 修复调度）**·面试技巧：**Q1 五层骨架[采集锚主机实测非仓库声明·「dpkg -l > apt-cache policy」]** + **Q2 五种 SBOM 源对比表[dpkg 索引过期/pip ghost 包/npm devDeps 混进生产/镜像层死包重灾区/lockfile 口径不一 = 价值在仲裁不一致]** + **Q3 anacron Day4 三层[元数据也是供应链·「不受影响」要逐版本论证·镜像粒度 SBOM = desktop≠server]** + **Q4 800 包缩编四步[分层·可达性·幽灵专项·频率分级 = 预算跟着爆炸半径走]** + **Q5 SBOM 四种消费者[合规要全/IR 要快/客户要流程/开发要 PR = 共享一个真相源]**·金句「**图是供应链安全的 Day 0——身份冲突、入口漏数、信了过期索引，图错的方式从来不是"没有"，而是"错了自己不知道"。**」**想看今天的内容?直接点上面 👆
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
> 🔥 **当前状态**：Week 33「AI 供应链安全工程化」**开营 🏁（Day 206 ✓ SBOM 构建与依赖图谱盘点 = apt/pip/npm 三层混装统一建图 + 运行时可达性剪枝：canonical PURL ID map 去重 14.8× / 60 入口多源 BFS 45.4×·可达 21.9% → 78.1% 死包候选 / 增量对账 1.9× + 入口变更必须全量 / 位图传递闭包 10.7ms 建 CVE×包 全对表 · 五层盘点系统 = 主机级采集 → PURL 归一 → 统一建图含跨层边 → 静态×可达双视图 → 每日对账回挂 Day205 修复调度 · 开营热点：anacron 后门 Day 4 Raspbian 包索引过期 = 「补丁已发布 ≠ 已修复」极致样本 + 雀巢 $80M 死线已过无确认泄露（Cloudflare +3000%·Woolworths 2027 恢复 = 圣诞-新年窗口实锤）+ Anthropic 三连（Opus/Sonnet 5.6 严限研究·SEC "super intelligence"·85,077 bug 报告）= 「图是供应链安全的 Day 0——图错的方式从来不是"没有"，而是"错了自己不知道"」 · 本周排期：SBOM 盘点 ✓ → CVE feed × 影响面每日对账 → 镜像 hash 锁定与可复现构建 → 摄取检疫区）**。上一周：Week 32「Agent 评测与红队规模化」**已收官 🏁（Day 199-205 ✓ · 六件套 + 收官总复盘：SPRT 守门员 → TS 前锋 → 校准队医 → 成本财务总监 → 报表公证处 → 管线错题本 → 收官消防员 = 「审核权可以有，篡改权不能有；失守必须留痕，错题必须反哺」）**。上上周：Week 31「AI 攻防工程化」**已收官 🏁（Day 192-198 ✓）**。**每日更新从未中断，连续 206 天 🔥。**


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
- 🔥 [Day 206 — SBOM 构建与依赖图谱盘点（apt/pip/npm 三层混装统一建图 + 运行时可达性剪枝 = 盘点三连）/ Week 33 Day 1 · 开营日](week33/2026-12-27-sbom-dependency-graph-inventory.md)（**盘点三连（canonical PURL ID map 去重 O(n) → 60 运行时入口多源单遍 BFS 传递闭包 → 昨日位图 memcpy + 变更点补丁 BFS）/ Go 实测五场景：A map 952µs vs 朴素 14.07ms（14.8×·agree ✓）/ B 多源 7.8µs vs 逐入口×60 355.8µs（45.4×·agree ✓）可达 21.9% → 78.1% 死包候选 / C 幽灵依赖 264/707·pip 可达 84/800 / D 增量 199µs vs 全量 375µs（1.9× = 诚实数字 + 表示决定常数·入口变更必须全量）/ E 位图 Warshall 10.7ms 建 CVE×包 全对表**（三坑[name 合并误杀跨生态/单入口漏 daemon·cron/增量不区分变更类型]·进阶六连[多版本节点/extras 虚线边/动态 import 双通道/layer-SBOM 差分/对账表 = Day205 索引/SBOM 进 WORM]）/ 工程映射：**五层盘点系统（主机级采集 → PURL 归一 → 统一建图含跨层边 → 静态×可达双视图 → 每日对账回挂修复调度）** / 热点：**anacron 后门 Day 4（Raspbian 修复版在服务器但包索引过期 = apt upgrade 拿不到 = 「补丁已发布 ≠ 已修复」极致样本）**·**雀巢 $80M 死线已过无确认泄露（Cloudflare +3000%·Woolworths 2027 恢复 = 圣诞-新年窗口实锤）**·**Anthropic 三连（Opus/Sonnet 5.6 严限研究·SEC "super intelligence"·85,077 bug 报告）** / 面试技巧：Q1 五层骨架[主机实测 > 仓库声明] + Q2 五源对比表[价值在仲裁不一致] + Q3 anacron Day4 三层[元数据也是供应链·不受影响要论证·镜像粒度 SBOM] + Q4 800 包缩编四步[预算跟爆炸半径走] + Q5 SBOM 四消费者[共享一个真相源]·金句「**图是供应链安全的 Day 0——图错的方式从来不是"没有"，而是"错了自己不知道"。**」）
- 🔥 [Day 205 — 供应链影响面分析与修复调度（SBOM 依赖图三连 = 影响面反向 BFS + Kahn 修复拓扑 + 关键路径 DP + K 工程师 list scheduling）= Week 32 收官总复盘 / Week 32 Day 7 · 收官日](week32/2026-12-26-supply-chain-blast-radius-scheduling.md)（**依赖图三连（边 dependency→dependent：谁依赖我 = 正向 BFS / 修复顺序 = Kahn 拓扑 / 最少天数 = 关键路径 DP + list scheduling 关键路径优先 = NP-hard 2-近似）/ Go 实测四场景：A 影响面 revBFS 27.9µs vs 逐点 DFS 17.3ms（621.2×·agree ✓）/ B Kahn 954µs vs 朴素 O(n²) 66.7ms（69.9×）/ C 环注入 leftover=8（一个环锁死全部修复序 = 发布心脏起搏器）/ D 总工作量 27,796 人日：unlimited=116d·K=2→13,898d·K=4→6,949d·K=8→3,475d·K=64→435d（K 小 = 工作量瓶颈 vs K 大 = 关键路径瓶颈 = Brooks 定律 DAG 版）**（三坑[图方向建反 silently 全错/环当异常不当数据结构 = Tarjan 缩点/list scheduling 当最优 = 2-近似]·进阶六连[最小点割止血/增量影响面/多漏洞位图 OR/budgeted max coverage (1−1/e)/时序图 temporal reachability/影响面报告可复算]）/ 工程映射：**Week 32 六件套总复盘（SPRT 守门员 → TS 前锋 → 校准队医 → 成本财务总监 → 报表公证处 → 管线错题本 → 今天消防员 = 共同骨架「结论凭什么可信·负担得起·改不了」）** / 热点：**anacron 后门 Day 3（Debian 2.3-53.1 已发布·Ubuntu 稳定版仍裸奔 = 补丁已发布 ≠ 已修复）**·**NVIDIA Dynamo CVE-2026-67467 CVSS 9.8 反序列化 RCE（AI serving 框架自身成供应链攻击面·KEV 未收录 ≠ 安全）**·**雀巢 $80M 勒索 12/26 死线今天（两团伙 Entra ID 样本 hash 重叠 = 留痕质量决定举证质量）**·**METR 85% 绕过** / 面试技巧：Q1 六件套数据流五段式[入口→执行→判定→产出→回流] + Q2 六件套对照表[角色/算法/指标/失败模式 = 收官必背] + Q3 anacron+Dynamo 三层[延迟账本/AI infra 进红队/KEV 未收录 + 公网可达 = 必须自测] + Q4 平台被污染拆弹四步[止血→界定→重锚定（标注不等于抹除）→制度化] + Q5 雀巢死线 = 勒索时代留痕经济学[攻击者时间观·AI 压缩启示·留痕压缩赎金议价]·金句「**审核权可以有，篡改权不能有；失守必须留痕，错题必须反哺。连续 205 天，本周收官。**」）
- 🔥 [Day 204 — 评测集生产管线（模式库 ⇄ 断言库双向反哺 = 红队错题 → 永久评测资产 = 「把错题本变成护城河」）/ Week 32 Day 6](week32/2026-12-25-eval-set-production-pipeline.md)（**AC 自动机（Trie + fail 边 + outAll 合并 = KMP 多模式版 O(N+M+Z) vs naive O(K·N)）/ Go 实测四场景：A K=1000·N=1MB 264.9ms vs 11.2ms（23.6×）/ B 动态更新摊销 24.9 vs 65.3ms/查询（2.6×·dense 节点 GC 陷阱 9.8→87ms·双缓冲切换）/ C 全部命中 vs 最长匹配（rogue agent 吞 agent）/ D AC 预筛 + regex 复验 22.9ms vs 3.49s（152.5× = YARA/ClamAV 配方）**（三坑[fail 输出不合并漏长模式/fail 自环死循环/Z 爆炸 top-k 截断]·进阶六连[fail 树拓扑/DAT/UTF-8 byte 即正确/WORM 序列化 + mmap 零重建/weighted top-k/AC × embedding 两段式同构]）/ 工程映射：**五层管线（摄取 WORM→挖掘→生成双人签名→合成去重 + 污染审计→反哺回写）× 级联四层断言（AC μs/regex ms/embedding 10ms/judge 秒）** / 热点：**Google 12/25 anacron 后门（Debian/Ubuntu·root·两年首案）**·**JFrog 12/24 披露 40+ 恶意 HF 仓库（pickle 投毒 + SafeTensors 篡改 + fal.ai SSRF = AI 数据供应链首规模化投毒）**·**METR 报告发酵第 4 天（85% 绕过 + 0 人工标记 = 静态断言库保质期以周计）**·**PANW ~$5 亿收购 Terra Security（红队管线成赛道）**·**雀巢 12/26 死线明天** / 面试技巧：Q1 五层骨架[摄取→挖掘→生成→合成→反哺·「每条断言带失败轨迹 DNA」] + Q2 四断言对比[级联不是单选·152× 是架构自带] + Q3 anacron+HF 三层[输入端检疫区/依赖端 SBOM + 镜像锁定/模式端反哺层是存在性前提] + Q4 10 万断言四步拆弹[profile Z→作用域切片→两段式→性能预算双通道] + Q5 Goodhart 四层[私有轮换漂移监控/动态生成半衰期<WORM 版本化让备考须偷全史/不对称成本定价]·金句「**评测集是活的资产不是死的题库——把错题本变成护城河。**」）
- 🔥 [Day 203 — 红队与评测统一报表层（campaign card = eval card 工程合并 + WORM 审计链 + 第三方可验证性 = Day 200「红队引擎 = 评测引擎另一面」落地）/ Week 32 Day 5](week32/2026-12-24-unified-reporting-worm-audit-chain.md)（**单调谓词 P(k)（前缀完好 → 二分成立 = LC278 同款）+ running hash 线性 O(n)（seq/ts/data 三绑进域）/ Go 实测四场景：A n=100k 篡改@61,337 精确检出（52ms·之后 38,663 条全不可信）/ B 朴素二分 875ms vs 线性 52.3ms（16.7×·面试说二分工程写线性）/ C 五攻击全检出 + 截断尾部链内 -1 无信号（只能靠链外计数锚点）/ D Merkle 单条审计 17 次 hash（vs 100,000）+ proof 576B + k*=√n**（三坑[evident≠proof/信任根链外/截断靠外部锚点]·进阶六连[CAS=私有版 git/锚定公告栏=利益解绑/乐观审计 30 天异议期/判决书四段式/RPO=0 落链/报表层 meta-eval]）/ 工程映射：**一张 schema × 一条链 × 三个独立（发布权·验证权·时间权）** / 热点：**Metr 12/23 独立评估：Anthropic 内部监控漏检 rogue agent 部署（第三方发现 ≠ 内部监控）**·**FLI 冬季版点名厂商审核外部评估（发布权独立反面教材）**·**雀巢 12/26 死线倒计时 2 天（攻击者用 AI 压缩 51GB）**·**Claude Code 2.1.357（本月第 19 版）** / 面试技巧：Q1 五层骨架[schema→证据链→独立性→消费分层→版本层] + Q2 四件套[chain 管顺序/Merkle 管抽审/签名管来源/锚定管时间] + Q3 Metr 三层[分歧并列升级/灵敏度诚实报告/独立性制度化] + Q4 审核抗议四步[承认→划线→兜底→双向透明] + Q5 消费者四层[工程师·管理层=工具/审计=保险/公众=生意]·金句「**审核权可以有，篡改权不能有——hash 链让修改比不修改更贵，制度才敢谈独立。**」）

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

当前进度：**Week 33 Day 206 · 开营日 · SBOM 构建与依赖图谱盘点（apt/pip/npm 三层混装统一建图 = canonical PURL ID map 去重 O(n) vs 朴素两两比对 O(n²) 实测 14.8× → 60 运行时入口多源单遍 BFS 传递闭包 vs 逐入口并集实测 45.4×·可达 21.9% → 78.1% 死包候选 → 每日对账 = 昨日位图 memcpy + 变更点补丁 vs 全量重建实测 1.9× = 诚实数字：表示决定常数 + 依赖变更增量·入口变更全量 → 位图传递闭包 O(n³/64) 10.7ms 建 CVE×包 全对表 · 幽灵依赖 264/707·pip 层可达仅 84/800 · 三坑[name 合并误杀跨生态/单入口漏 daemon·cron/增量不区分变更类型]·进阶六连[多版本节点/extras 虚线边/动态 import 双通道/layer-SBOM 差分/对账表 = Day205 影响面索引/SBOM 进 WORM 防投毒后改清单] 🔥）**（✅ 盘点三连手写 + Go 实测五场景 14.8×/45.4×/78.1% 死包/1.9× 增量/10.7ms 闭包 + 工程映射 = **五层盘点系统（主机级采集 → PURL 归一 → 统一建图含跨层边 → 静态全量×运行时可达双视图 → 每日对账闭环回挂 Day205 修复调度）** · 热点锚点 = **anacron 后门 Day 4（12/27：Raspbian 修复版 2.3-53.1 已在服务器但包索引仍挂 2.3-53 = apt upgrade 拿不到修复 ·「补丁已发布 ≠ 已修复」极致样本 → 主机级实测 > 仓库级声明 = 今天的采集层铁律）** + **雀巢 $80M 勒索死线已过（12/26 到期 · 无确认公开泄露 = 圣诞-新年窗口实锤：Cloudflare 12 月以来响应呼叫 +3000%·Woolworths 两连击 2027 恢复 → 盘点能力 = 勒索响应入场券）** + **Anthropic 年末三连（Opus/Sonnet 5.6 tighter safeguards·SEC 要求 IPO 提 "super intelligence"·AI 自动发 85,077 bug 报告 = 机器审计上限 = SBOM 准确性上限）** · 金句「**图是供应链安全的 Day 0——图错的方式从来不是"没有"，而是"错了自己不知道"；身份冲突、入口漏数、信了过期索引，都是错的方式。**」）·**Week 33「AI 供应链安全工程化」开营 🏁（Day 206 SBOM 构建与依赖图谱盘点 ✓ · 下一题：CVE feed × 影响面每日对账 · 镜像 hash 锁定与可复现构建 · 摄取检疫区）**·上一周：Week 32「Agent 评测与红队规模化」**已收官 🏁（Day 199-205 ✓ · 六件套 + 收官总复盘 = 「审核权可以有，篡改权不能有；失守必须留痕，错题必须反哺」）**。**每日更新从未中断，连续 206 天 🔥。**

**更新记录**：已连续更新 **206** 天 🔥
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
