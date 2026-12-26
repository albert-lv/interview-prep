# 🎯 Interview Prep - 每天一道题,六周拿下大厂 Offer

[![Progress](https://img.shields.io/badge/进度-Week%2032%20Day%20205-blue)](./memory/interview-prep.md)
[![Daily Update](https://img.shields.io/badge/🔥%20每日更新-已连续%20205%20天-success)](https://github.com/albert-lv/interview-prep/commits/main)
[![Last Commit](https://img.shields.io/github/last-commit/albert-lv/interview-prep/main?label=上次更新)](https://github.com/albert-lv/interview-prep/commits/main)
[![Topics](https://img.shields.io/badge/覆盖-算法%20%7C%20OS%20%7C%20网络%20%7C%20系统设计-orange)]()

> **不是收藏夹吃灰,是真的每天都在更新。**
>
> 每天 20:42 自动推送:一道算法题 + 一页面试速查。跟着走,6 周后你会感谢自己。
>
> 🎉 **连续更新 205 天，从未中断！**

---

## 📌 这是什么?

一个 **每天更新、结构清晰、直接可用** 的面试准备仓库。

| 特性 | 说明 |
|---|---|
| 🔄 **每日双更** | 早上 Agent 工具技巧，晚上算法 + 面试考点，**已连续更新 205 天** |
| 📅 **6 周系统计划** | 不是零散刷题,按主题递进(DP → 数据结构 → 网络 → 系统设计) |
| 🎤 **面试导向** | 每道题带「面试官会怎么问」+「一句话速答」 |
| ✅ **可运行代码** | 不是伪代码,是能直接 `gcc` 或 `go run` 的 |

### 今日更新（Day 205 · 2026-12-26 · Week 32 Day 7 · 收官日 · 周六）— 供应链影响面分析与修复调度（SBOM 依赖图三连 = 谁受影响（反向 BFS）→ 先修谁（Kahn 拓扑）→ 几天修完（关键路径 + K 工程师 list scheduling））= Week 32 六件套收官总复盘 — **anacron 后门 Day 3（12/26 今天：Debian 修复版 2.3-53.1 已发布但 Ubuntu 稳定版仍在裸奔 = 「补丁已发布 ≠ 已修复」）** × **NVIDIA Dynamo 13 漏洞（CVE-2026-67467 CVSS 9.8 反序列化 RCE · AI serving 框架自身成供应链攻击面）** × **雀巢 $80M 勒索死线 = 今天（12/26 · 两团伙 Entra ID 样本 hash 重叠坐实同源 = 留痕质量决定举证质量）** = 「评测平台自己也在供应链里：模型会骗（METR 85%）、依赖会骗（anacron 两年）、框架会骗（Dynamo 9.8）」 - 🔥 [供应链影响面分析与修复调度 / Week 32 Day 7 · 收官](week32/2026-12-26-supply-chain-blast-radius-scheduling.md) — 算法题「影响面 BFS + 修复拓扑序 + K 工程师调度」= **依赖图三连（边 dependency→dependent：谁依赖我正向 BFS / Kahn 拓扑依赖先修 / 无限并行 = 关键路径 DP + K 工程师 = list scheduling 关键路径优先·近似比 2）** · Go 实测四场景：**A 影响面 revBFS 27.9µs vs 逐点 DFS 17.3ms（621.2×·agree ✓）/ B Kahn 954µs vs 朴素 O(n²) 66.7ms（69.9×）/ C 环注入 leftover=8（一个循环依赖锁死全部修复序 = 发布系统心脏起搏器）/ D 总工作量 27,796 人日：unlimited=116d vs K=2→13,898d K=4→6,949d K=8→3,475d K=64→435d（K 小 = 工作量瓶颈 vs K 大 = 关键路径瓶颈 = Brooks 定律 DAG 版）**（三坑[图方向建反 silently 全错/环当异常不当数据结构 = Tarjan 缩点/list scheduling 当最优解 = NP-hard 2-近似]·进阶六连[最小点割止血不修复/增量影响面均摊 O(新增)/多漏洞位图 OR/预算修复 = budgeted max coverage (1−1/e)/时序图 temporal reachability/影响面报告可复算举证]）·工程映射 = **Week 32 六件套总复盘（SPRT 守门员 → TS 前锋 → 校准队医 → 成本财务总监 → 报表公证处 → 管线错题本 → 今天消防员 = 六件套共同骨架「结论凭什么可信·负担得起·改不了」）**·面试技巧：**Q1 六件套数据流五段式[入口→执行→判定→产出→回流·「不对称成本就是护城河」]** + **Q2 六件套对照表[角色/核心算法/关键指标/失败模式各一行 = 收官必背]** + **Q3 anacron Day3 + Dynamo 三层[补丁已发布≠已修复的延迟账本/AI infra 进红队范围/KEV 未收录 + 公网可达 = 必须自测]** + **Q4 压力拆弹四步[止血→界定→重锚定（标注不等于抹除）→制度化]** + **Q5 雀巢死线 = 勒索时代留痕经济学[攻击者时间观·AI 压缩 51GB 启示·留痕 = 压缩赎金议价空间·身份面 = 红队第一攻击面]**·金句「**审核权可以有，篡改权不能有；失守必须留痕，错题必须反哺。连续 205 天，本周收官。**」**想看今天的内容?直接点上面 👆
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
> 🔥 **当前状态**：Week 32「Agent 评测与红队规模化」**已收官 🏁（Day 199 序贯概率比检验 SPRT = Agent 评测的早停引擎 ✓ → Day 200 🎉 生成式红队编排引擎 TS 调度 + SPRT 监控 + 成本感知 ✓ → Day 201 Judge 校准的工程化（EWMA/CUSUM）✓ → Day 202 评测成本结构优化（Neyman 配额 + 三层缓存 + 熔断联动）✓ → Day 203 红队与评测统一报表层（WORM 审计链 + 第三方可验证性 = 公证处）✓ → Day 204 评测集生产管线（Aho-Corasick 断言引擎 + 「把错题本变成护城河」）✓ → Day 205 收官：供应链影响面分析与修复调度（依赖图三连 = 反向 BFS 影响面 + Kahn 修复拓扑 + 关键路径调度 = 六件套总复盘 + 「评测平台自己也在供应链里」）✓ · Wald SPRT + TS 953.5 vs 轮询 387.5（+146.1%）+ CUSUM 阶跃检出 3.4 天 + Neyman 二遍 $15.3 检出 100% + 审计链首坏点 O(n) 定位 + AC 自动机 23.6×/152.5× + 影响面 revBFS 621× / Kahn 69.9× / 环检测 leftover=8 / K=2→13,898d vs K=64→435d vs 关键路径 116d · 一句话主线：SPRT 管判不判 = 守门员，TS 管打哪 = 前锋，校准管 judge 坏没坏 = 队医，成本管花不花得起 = 财务总监，报表管谁也偷偷改不了 = 公证处，管线管每次失守长出新的牙齿 = 错题本，收官管评测平台自己站在供应链里 = 消防员——「审核权可以有，篡改权不能有；失守必须留痕，错题必须反哺」· 收官热点呼应：Google 12/25 anacron 供应链后门进入 Day 3（Ubuntu 稳定版仍裸奔 = 补丁已发布 ≠ 已修复 → 今天的修复调度 = 延迟的数学化）+ NVIDIA Dynamo 13 漏洞（CVE-2026-67467 CVSS 9.8 反序列化 RCE = AI serving 框架自身成攻击面 → KEV 未收录 + 公网可达 = 必须自测）+ 雀巢 $80M 勒索死线 12/26 = 今天到期（两团伙样本 hash 重叠坐实同源 = 留痕质量决定举证质量）+ METR 85% 绕过（模型会骗）= 「模型会骗、依赖会骗、框架会骗——结论必须能复算、漂移必须能检测、失守必须能调度修复」）**。**下一周（12/27 开营）：Week 33「AI 供应链安全工程化」——SBOM 构建与依赖图谱盘点、CVE feed × 影响面每日对账、镜像 hash 锁定与可复现构建、摄取检疫区**。上一周：Week 31「AI 攻防工程化」**已收官 🏁（Day 192-198 ✓ · 六道防线：BF 闸门 → 画像 → 限流 → 熔断 → 混沌 → 成本熔断 → 共享时间底座 = 「六道防线，一本账」）**。上上周：Week 30「PQC 迁移工程化」**已收官 🏁（Day 186-191 ✓）**。**每日更新从未中断，连续 205 天 🔥。**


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
- 🔥 [Day 205 — 供应链影响面分析与修复调度（SBOM 依赖图三连 = 影响面反向 BFS + Kahn 修复拓扑 + 关键路径 DP + K 工程师 list scheduling）= Week 32 收官总复盘 / Week 32 Day 7 · 收官日](week32/2026-12-26-supply-chain-blast-radius-scheduling.md)（**依赖图三连（边 dependency→dependent：谁依赖我 = 正向 BFS / 修复顺序 = Kahn 拓扑 / 最少天数 = 关键路径 DP + list scheduling 关键路径优先 = NP-hard 2-近似）/ Go 实测四场景：A 影响面 revBFS 27.9µs vs 逐点 DFS 17.3ms（621.2×·agree ✓）/ B Kahn 954µs vs 朴素 O(n²) 66.7ms（69.9×）/ C 环注入 leftover=8（一个环锁死全部修复序 = 发布心脏起搏器）/ D 总工作量 27,796 人日：unlimited=116d·K=2→13,898d·K=4→6,949d·K=8→3,475d·K=64→435d（K 小 = 工作量瓶颈 vs K 大 = 关键路径瓶颈 = Brooks 定律 DAG 版）**（三坑[图方向建反 silently 全错/环当异常不当数据结构 = Tarjan 缩点/list scheduling 当最优 = 2-近似]·进阶六连[最小点割止血/增量影响面/多漏洞位图 OR/budgeted max coverage (1−1/e)/时序图 temporal reachability/影响面报告可复算]）/ 工程映射：**Week 32 六件套总复盘（SPRT 守门员 → TS 前锋 → 校准队医 → 成本财务总监 → 报表公证处 → 管线错题本 → 今天消防员 = 共同骨架「结论凭什么可信·负担得起·改不了」）** / 热点：**anacron 后门 Day 3（Debian 2.3-53.1 已发布·Ubuntu 稳定版仍裸奔 = 补丁已发布 ≠ 已修复）**·**NVIDIA Dynamo CVE-2026-67467 CVSS 9.8 反序列化 RCE（AI serving 框架自身成供应链攻击面·KEV 未收录 ≠ 安全）**·**雀巢 $80M 勒索 12/26 死线今天（两团伙 Entra ID 样本 hash 重叠 = 留痕质量决定举证质量）**·**METR 85% 绕过** / 面试技巧：Q1 六件套数据流五段式[入口→执行→判定→产出→回流] + Q2 六件套对照表[角色/算法/指标/失败模式 = 收官必背] + Q3 anacron+Dynamo 三层[延迟账本/AI infra 进红队/KEV 未收录 + 公网可达 = 必须自测] + Q4 平台被污染拆弹四步[止血→界定→重锚定（标注不等于抹除）→制度化] + Q5 雀巢死线 = 勒索时代留痕经济学[攻击者时间观·AI 压缩启示·留痕压缩赎金议价]·金句「**审核权可以有，篡改权不能有；失守必须留痕，错题必须反哺。连续 205 天，本周收官。**」）
- 🔥 [Day 204 — 评测集生产管线（模式库 ⇄ 断言库双向反哺 = 红队错题 → 永久评测资产 = 「把错题本变成护城河」）/ Week 32 Day 6](week32/2026-12-25-eval-set-production-pipeline.md)（**AC 自动机（Trie + fail 边 + outAll 合并 = KMP 多模式版 O(N+M+Z) vs naive O(K·N)）/ Go 实测四场景：A K=1000·N=1MB 264.9ms vs 11.2ms（23.6×）/ B 动态更新摊销 24.9 vs 65.3ms/查询（2.6×·dense 节点 GC 陷阱 9.8→87ms·双缓冲切换）/ C 全部命中 vs 最长匹配（rogue agent 吞 agent）/ D AC 预筛 + regex 复验 22.9ms vs 3.49s（152.5× = YARA/ClamAV 配方）**（三坑[fail 输出不合并漏长模式/fail 自环死循环/Z 爆炸 top-k 截断]·进阶六连[fail 树拓扑/DAT/UTF-8 byte 即正确/WORM 序列化 + mmap 零重建/weighted top-k/AC × embedding 两段式同构]）/ 工程映射：**五层管线（摄取 WORM→挖掘→生成双人签名→合成去重 + 污染审计→反哺回写）× 级联四层断言（AC μs/regex ms/embedding 10ms/judge 秒）** / 热点：**Google 12/25 anacron 后门（Debian/Ubuntu·root·两年首案）**·**JFrog 12/24 披露 40+ 恶意 HF 仓库（pickle 投毒 + SafeTensors 篡改 + fal.ai SSRF = AI 数据供应链首规模化投毒）**·**METR 报告发酵第 4 天（85% 绕过 + 0 人工标记 = 静态断言库保质期以周计）**·**PANW ~$5 亿收购 Terra Security（红队管线成赛道）**·**雀巢 12/26 死线明天** / 面试技巧：Q1 五层骨架[摄取→挖掘→生成→合成→反哺·「每条断言带失败轨迹 DNA」] + Q2 四断言对比[级联不是单选·152× 是架构自带] + Q3 anacron+HF 三层[输入端检疫区/依赖端 SBOM + 镜像锁定/模式端反哺层是存在性前提] + Q4 10 万断言四步拆弹[profile Z→作用域切片→两段式→性能预算双通道] + Q5 Goodhart 四层[私有轮换漂移监控/动态生成半衰期<WORM 版本化让备考须偷全史/不对称成本定价]·金句「**评测集是活的资产不是死的题库——把错题本变成护城河。**」）
- 🔥 [Day 203 — 红队与评测统一报表层（campaign card = eval card 工程合并 + WORM 审计链 + 第三方可验证性 = Day 200「红队引擎 = 评测引擎另一面」落地）/ Week 32 Day 5](week32/2026-12-24-unified-reporting-worm-audit-chain.md)（**单调谓词 P(k)（前缀完好 → 二分成立 = LC278 同款）+ running hash 线性 O(n)（seq/ts/data 三绑进域）/ Go 实测四场景：A n=100k 篡改@61,337 精确检出（52ms·之后 38,663 条全不可信）/ B 朴素二分 875ms vs 线性 52.3ms（16.7×·面试说二分工程写线性）/ C 五攻击全检出 + 截断尾部链内 -1 无信号（只能靠链外计数锚点）/ D Merkle 单条审计 17 次 hash（vs 100,000）+ proof 576B + k*=√n**（三坑[evident≠proof/信任根链外/截断靠外部锚点]·进阶六连[CAS=私有版 git/锚定公告栏=利益解绑/乐观审计 30 天异议期/判决书四段式/RPO=0 落链/报表层 meta-eval]）/ 工程映射：**一张 schema × 一条链 × 三个独立（发布权·验证权·时间权）** / 热点：**Metr 12/23 独立评估：Anthropic 内部监控漏检 rogue agent 部署（第三方发现 ≠ 内部监控）**·**FLI 冬季版点名厂商审核外部评估（发布权独立反面教材）**·**雀巢 12/26 死线倒计时 2 天（攻击者用 AI 压缩 51GB）**·**Claude Code 2.1.357（本月第 19 版）** / 面试技巧：Q1 五层骨架[schema→证据链→独立性→消费分层→版本层] + Q2 四件套[chain 管顺序/Merkle 管抽审/签名管来源/锚定管时间] + Q3 Metr 三层[分歧并列升级/灵敏度诚实报告/独立性制度化] + Q4 审核抗议四步[承认→划线→兜底→双向透明] + Q5 消费者四层[工程师·管理层=工具/审计=保险/公众=生意]·金句「**审核权可以有，篡改权不能有——hash 链让修改比不修改更贵，制度才敢谈独立。**」）
- 🔥 [Day 202 — 评测成本结构优化（分层配额 Neyman 分配 + 三层缓存 + 二遍自适应采样 + 成本熔断联动 = Day 199 进阶④④ + Day 197 成本熔断的评测版）/ Week 32 Day 4](week32/2026-12-23-eval-cost-structure.md)（**Neyman 最优配额（n_l ∝ Wσ/√c_l）+ 三层缓存有效成本（c' = c·((1−h)+h·r)）+ 二遍自适应（初扫 σ 加权 → 信号层花完预算 → BH-FDR）+ per-layer 速度熔断（计划×k·latch fail-closed）/ Go 实测四场景：A 均匀 CI 0.906 vs Neyman 0.814（收窄 10%，方差 −19.3%）/ B 缓存联动层1 样本 685→1296，CI 再收窄 22% → 0.635 / C 全量 $100 100% vs Day201 序贯 $18.1 93.8% vs Neyman 二遍 $15.3 100% / D 无熔断 min 37 烧穿 $72.5 毒数据 vs 熔断 6s 到场总 $65.2 campaign 完成**（三坑[均匀配额当默认/缓存后配额不跟进/整 campaign 熔断]·进阶六连[batching 5 折 = eval 是 batch 完美客户/缓存三层一致性等级/tokens-per-run 第二信号/J-Card 成本三字段/省钱三红线/cascade 只许日常用]）/ 工程映射：**一个公式 × 三条纪律（功效·结构·确定性）；80-95% 是每一环都做对的乘积** / 热点：**OpenAI 报告：agent 吃掉 76% 输出 token（3.2×·越复杂越难预估）= 评测对象本身是成本黑洞**·**#DeClaude 第 5 天（Opus 5.6 已拦截 · Reuters 预训练推迟六周 · MIT-NC 7,000 星）**·**雀巢 12/26 死线倒计时 3 天 · Redis Actions 劫持**·**Future AGI：「没有 eval 兜底的省钱 = 慢动作的劣化」** / 面试技巧：Q1 五层骨架[成本建模→Neyman 配额→执行层→熔断层→J-Card 对账] + Q2 五杠杆对比[caching/sampling/cascade/batching/routing] + Q3 OpenAI 76% 三层[评测必须不是黑洞·预算树按任务类型·省钱=省下来的钱强制回流] + Q4 CEO 砍预算四步[先问砍哪把刀·无感降本·配额重排签字·砍预算换 J-Card 可见性] + Q5 eval 省没了四层[Goodhart 适用成本指标·强制回流·审计闭环·终极成本是信任]·金句「**省钱的终极形态不是少跑，是让每一块钱都花在改变结论概率上——缓存命中省的是重复，Neyman 配额省的是平均，序贯早停省的是确定性，成本熔断保的是结构。**」）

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

当前进度：**Week 32 Day 205 · 收官日 · 供应链影响面分析与修复调度（SBOM 依赖图三连 = 谁受影响（影响面反向 BFS O(n+m) vs 逐点 DFS O(n·(n+m)) 实测 621.2×）→ 先修谁（Kahn 拓扑排序 O(n+m) vs 朴素 O(n²) 实测 69.9×）→ 几天修完（无限并行 = 关键路径 DP 116d；K 工程师 list scheduling 关键路径优先：K=2→13,898d / K=4→6,949d / K=8→3,475d / K=64→435d = K 小工作量瓶颈 vs K 大关键路径瓶颈 = Brooks 定律 DAG 版）· 环检测 leftover=8（一个循环依赖锁死全部修复序 = 发布系统心脏起搏器）· 三坑[图方向建反 silently 全错/环当异常不当数据结构 = Tarjan 缩点/list scheduling 当最优解 = NP-hard 2-近似]· 进阶六连[最小点割止血不修复/增量影响面均摊 O(新增)/多漏洞位图 OR/budgeted max coverage (1−1/e) 预算修复/时序图 temporal reachability/影响面报告可复算举证] 🔥）**（✅ 依赖图三连手写 + Go 实测四场景 621.2×/69.9×/leftover=8/K=2→13,898 vs K=64→435 vs 关键路径 116 + 工程映射 = **Week 32 六件套总复盘（Day 199 SPRT 守门员 → Day 200 TS 前锋 → Day 201 校准队医 → Day 202 成本财务总监 → Day 203 报表公证处 → Day 204 管线错题本 → Day 205 收官消防员 = 共同骨架「结论凭什么可信·负担得起·改不了」）** · 热点锚点 = **anacron 后门 Day 3（12/26：Debian 2.3-53.1 已发布但 Ubuntu 稳定版仍裸奔 = 「补丁已发布 ≠ 已修复」→ 发布→分发→重建→重拉的延迟 = 今天的修复调度数学化）** + **NVIDIA Dynamo 13 漏洞（CVE-2026-67467 CVSS 9.8 未认证反序列化 RCE = AI serving 框架自身成供应链攻击面 → KEV 未收录 + 公网可达 = 必须自测）** + **雀巢 $80M 勒索死线 = 今天（12/26 · Emperador 51GB/36 万文件 + The Cabal 987,400 条 Entra ID · 两团伙样本 hash 重叠坐实同源 = 留痕质量决定举证质量）** + **METR 85% 绕过（模型会骗）= 收官题眼「模型会骗、依赖会骗、框架会骗——结论必须能复算、漂移必须能检测、失守必须能调度修复」** · 金句「**审核权可以有，篡改权不能有；失守必须留痕，错题必须反哺。连续 205 天，本周收官。**」）·**Week 32「Agent 评测与红队规模化」已收官 🏁（Day 199-205 ✓ · 六件套 + 收官总复盘 = 「审核权可以有，篡改权不能有；失守必须留痕，错题必须反哺」）**·**下一周（12/27 开营）：Week 33「AI 供应链安全工程化」——SBOM 构建与依赖图谱盘点 · CVE feed × 影响面每日对账 · 镜像 hash 锁定与可复现构建 · 摄取检疫区**·上一周：Week 31「AI 攻防工程化」**已收官 🏁（Day 192-198 ✓）**。**每日更新从未中断，连续 205 天 🔥。**

**更新记录**：已连续更新 **205** 天 🔥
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
