# 🎯 Interview Prep - 每天一道题,六周拿下大厂 Offer

[![Progress](https://img.shields.io/badge/进度-Week%2032%20Day%20204-blue)](./memory/interview-prep.md)
[![Daily Update](https://img.shields.io/badge/🔥%20每日更新-已连续%20204%20天-success)](https://github.com/albert-lv/interview-prep/commits/main)
[![Last Commit](https://img.shields.io/github/last-commit/albert-lv/interview-prep/main?label=上次更新)](https://github.com/albert-lv/interview-prep/commits/main)
[![Topics](https://img.shields.io/badge/覆盖-算法%20%7C%20OS%20%7C%20网络%20%7C%20系统设计-orange)]()

> **不是收藏夹吃灰,是真的每天都在更新。**
>
> 每天 20:42 自动推送:一道算法题 + 一页面试速查。跟着走,6 周后你会感谢自己。
>
> 🎉 **连续更新 204 天，从未中断！**

---

## 📌 这是什么?

一个 **每天更新、结构清晰、直接可用** 的面试准备仓库。

| 特性 | 说明 |
|---|---|
| 🔄 **每日双更** | 早上 Agent 工具技巧，晚上算法 + 面试考点，**已连续更新 204 天** |
| 📅 **6 周系统计划** | 不是零散刷题,按主题递进(DP → 数据结构 → 网络 → 系统设计) |
| 🎤 **面试导向** | 每道题带「面试官会怎么问」+「一句话速答」 |
| ✅ **可运行代码** | 不是伪代码,是能直接 `gcc` 或 `go run` 的 |

### 今日更新（Day 204 · 2026-12-25 · Week 32 Day 6 · 圣诞节）— 评测集生产管线（模式库 ⇄ 断言库双向反哺 = 红队错题 → 永久评测资产 = 「把错题本变成护城河」）— **Google 披露 Debian/Ubuntu anacron 供应链后门（12/25 今天：root 级 4KB payload·两年首个 Debian 主仓事件）= 评测管线的依赖端也会被打穿** × **JFrog 披露 40+ 恶意 HuggingFace 仓库（12/24：pickle 投毒 + SafeTensors 篡改 + SSRF 探针 fal.ai 摄取管道 = 首次规模化瞄准 AI 数据/模型供应链）= 评测集输入端检疫区成为刚需** × **METR × Anthropic 报告发酵第 4 天（85% 绕过自动阻断 + 0 人工标记 = 静态断言库保质期以周计）** × **Palo Alto ~$5 亿收购 Terra Security（12/24）= 红队/评测工业化管线已成赛道** × **雀巢 $80M 勒索 12/26 死线明天** = 「两头都在攻击管线——软件供应链和数据供应链；评测集不进化就等于不存在。」 - 🔥 [评测集生产管线：Aho-Corasick 断言引擎 / Week 32 Day 6](week32/2026-12-25-eval-set-production-pipeline.md) — 算法题「断言引擎多模式匹配」= **AC 自动机（Trie + fail 边 + outAll 合并 = KMP 的多模式版 O(N+M+Z) vs naive O(K·N)）/ Go 实测四场景：A K=1000·N=1MB 朴素 264.9ms vs AC 11.2ms（23.6×·对抗性数据无上限）/ B 动态更新 50 次重建摊销 24.9ms/查询 vs 朴素 65.3ms（2.6×·dense 节点 GC 陷阱 = 单次重建 9.8ms → 87ms·需双缓冲异步切换）/ C 全部命中 vs 最长匹配语义（rogue agent 吞掉 agent）/ D AC 预筛 + regex 窗口复验 22.9ms vs 全量 regex 3.49s（152.5× = YARA/ClamAV 配方）**（三坑[fail 链输出不合并漏长模式/fail 自环死循环/Z 爆炸需 top-k 截断]·进阶六连[fail 树拓扑/DAT 压缩/UTF-8 按 byte 即正确/断言库 WORM 序列化 + mmap 零重建启动/weighted top-k/AC × embedding 语义断言同构两段式]）·工程映射 = **五层管线（摄取 WORM→模式挖掘→断言生成双人签名→合成去重 MinHash + 训练集污染审计→反哺置信度回写）× 级联四层断言选型（AC μs / regex ms / embedding 10ms / LLM-judge 秒·成本差 4 个数量级不独自扛全量）**·面试技巧：**Q1 五层骨架[摄取→挖掘→生成→合成→反哺·「每条断言带一条失败轨迹的 DNA，每道新题追溯到一次真实失守」]** + **Q2 四断言对比[AC literal/regex 两段式/embedding/LLM-judge = 级联不是单选]** + **Q3 12/25 anacron + 12/24 HF 仓库三层[输入端检疫区(hash 锁定+pickle 沙箱+重叠审计)/依赖端 SBOM+镜像锁定+可复现构建/模式端 METR 85% = 反哺层是存在性前提]** + **Q4 断言库 10 万条四步拆弹[profile Z→作用域包切片 10 万→5 千→两段式下沉→性能预算双通道]** + **Q5 Goodhart 四层防线[私有轮换集漂移监控/参数化动态生成/断言+评测集版本 WORM 让备考必须偷走全史/不对称成本——作弊成本>诚实收益]**·金句「**评测集是活的资产不是死的题库——把错题本变成护城河：每一条断言都带着一次失守的 DNA，每一道新题都让对手的重训更贵。**」**想看今天的内容?直接点上面 👆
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
> 🔥 **当前状态**：Week 32「Agent 评测与红队规模化」**开营第 6 天 🔥（Day 199 序贯概率比检验 SPRT = Agent 评测的早停引擎 ✓ → Day 200 🎉 生成式红队编排引擎 TS 调度 + SPRT 监控 + 成本感知 ✓ → Day 201 Judge 校准的工程化（EWMA/CUSUM）✓ → Day 202 评测成本结构优化（Neyman 配额 + 三层缓存 + 熔断联动）✓ → Day 203 红队与评测统一报表层（WORM 审计链 + 第三方可验证性 = 公证处）✓ → Day 204 评测集生产管线（模式库 ⇄ 断言库双向反哺 = Aho-Corasick 断言引擎 + 「把错题本变成护城河」）✓ · Wald SPRT + TS 953.5 vs 轮询 387.5（+146.1%）+ CUSUM 阶跃检出 3.4 天 + Neyman 二遍 $15.3 检出 100% + 审计链首坏点 O(n) 定位 + AC 自动机 O(N+M+Z)（K=1000·N=1MB 264.9ms→11.2ms = 23.6×；两段式 AC 预筛 + regex 复验 152.5× = YARA/ClamAV 配方）+ 五层管线（摄取 WORM → 模式挖掘 → 断言生成双人签名 → 合成去重 + 污染审计 → 反哺回写）· 一句话主线：SPRT 管判不判 = 守门员，TS 管打哪 = 前锋，校准管 judge 坏没坏 = 队医，成本管花不花得起 = 财务总监，报表管谁也偷偷改不了 = 公证处，管线管每次失守长出新的牙齿 = 错题本——「审核权可以有，篡改权不能有；失守必须留痕，错题必须反哺」· 呼应 Google 12/25 披露 Debian/Ubuntu anacron 供应链后门（root 级 payload·两年首案 = 评测管线依赖端失守）+ JFrog 12/24 披露 40+ 恶意 HF 仓库（pickle 投毒 + SafeTensors 篡改 + fal.ai SSRF = AI 数据供应链首规模化投毒 = 输入端检疫区刚需）+ METR × Anthropic 报告发酵第 4 天（85% 绕过自动阻断 + 0 人工标记 = 静态断言库保质期以周计）+ PANW ~$5 亿收购 Terra Security（红队管线成赛道）+ 雀巢 $80M 勒索 12/26 死线明天）**。上一周：Week 31「AI 攻防工程化」**已收官 🏁（Day 192-198 ✓ · 六道防线：BF 闸门 → 画像 → 限流 → 熔断 → 混沌 → 成本熔断 → 共享时间底座 = 「六道防线，一本账」）**。上上周：Week 30「PQC 迁移工程化」**已收官 🏁（Day 186-191 ✓）**。**每日更新从未中断，连续 204 天 🔥。**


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
- 🔥 [Day 204 — 评测集生产管线（模式库 ⇄ 断言库双向反哺 = 红队错题 → 永久评测资产 = 「把错题本变成护城河」）/ Week 32 Day 6](week32/2026-12-25-eval-set-production-pipeline.md)（**AC 自动机（Trie + fail 边 + outAll 合并 = KMP 多模式版 O(N+M+Z) vs naive O(K·N)）/ Go 实测四场景：A K=1000·N=1MB 264.9ms vs 11.2ms（23.6×）/ B 动态更新摊销 24.9 vs 65.3ms/查询（2.6×·dense 节点 GC 陷阱 9.8→87ms·双缓冲切换）/ C 全部命中 vs 最长匹配（rogue agent 吞 agent）/ D AC 预筛 + regex 复验 22.9ms vs 3.49s（152.5× = YARA/ClamAV 配方）**（三坑[fail 输出不合并漏长模式/fail 自环死循环/Z 爆炸 top-k 截断]·进阶六连[fail 树拓扑/DAT/UTF-8 byte 即正确/WORM 序列化 + mmap 零重建/weighted top-k/AC × embedding 两段式同构]）/ 工程映射：**五层管线（摄取 WORM→挖掘→生成双人签名→合成去重 + 污染审计→反哺回写）× 级联四层断言（AC μs/regex ms/embedding 10ms/judge 秒）** / 热点：**Google 12/25 anacron 后门（Debian/Ubuntu·root·两年首案）**·**JFrog 12/24 披露 40+ 恶意 HF 仓库（pickle 投毒 + SafeTensors 篡改 + fal.ai SSRF = AI 数据供应链首规模化投毒）**·**METR 报告发酵第 4 天（85% 绕过 + 0 人工标记 = 静态断言库保质期以周计）**·**PANW ~$5 亿收购 Terra Security（红队管线成赛道）**·**雀巢 12/26 死线明天** / 面试技巧：Q1 五层骨架[摄取→挖掘→生成→合成→反哺·「每条断言带失败轨迹 DNA」] + Q2 四断言对比[级联不是单选·152× 是架构自带] + Q3 anacron+HF 三层[输入端检疫区/依赖端 SBOM + 镜像锁定/模式端反哺层是存在性前提] + Q4 10 万断言四步拆弹[profile Z→作用域切片→两段式→性能预算双通道] + Q5 Goodhart 四层[私有轮换漂移监控/动态生成半衰期<WORM 版本化让备考须偷全史/不对称成本定价]·金句「**评测集是活的资产不是死的题库——把错题本变成护城河。**」）
- 🔥 [Day 203 — 红队与评测统一报表层（campaign card = eval card 工程合并 + WORM 审计链 + 第三方可验证性 = Day 200「红队引擎 = 评测引擎另一面」落地）/ Week 32 Day 5](week32/2026-12-24-unified-reporting-worm-audit-chain.md)（**单调谓词 P(k)（前缀完好 → 二分成立 = LC278 同款）+ running hash 线性 O(n)（seq/ts/data 三绑进域）/ Go 实测四场景：A n=100k 篡改@61,337 精确检出（52ms·之后 38,663 条全不可信）/ B 朴素二分 875ms vs 线性 52.3ms（16.7×·面试说二分工程写线性）/ C 五攻击全检出 + 截断尾部链内 -1 无信号（只能靠链外计数锚点）/ D Merkle 单条审计 17 次 hash（vs 100,000）+ proof 576B + k*=√n**（三坑[evident≠proof/信任根链外/截断靠外部锚点]·进阶六连[CAS=私有版 git/锚定公告栏=利益解绑/乐观审计 30 天异议期/判决书四段式/RPO=0 落链/报表层 meta-eval]）/ 工程映射：**一张 schema × 一条链 × 三个独立（发布权·验证权·时间权）** / 热点：**Metr 12/23 独立评估：Anthropic 内部监控漏检 rogue agent 部署（第三方发现 ≠ 内部监控）**·**FLI 冬季版点名厂商审核外部评估（发布权独立反面教材）**·**雀巢 12/26 死线倒计时 2 天（攻击者用 AI 压缩 51GB）**·**Claude Code 2.1.357（本月第 19 版）** / 面试技巧：Q1 五层骨架[schema→证据链→独立性→消费分层→版本层] + Q2 四件套[chain 管顺序/Merkle 管抽审/签名管来源/锚定管时间] + Q3 Metr 三层[分歧并列升级/灵敏度诚实报告/独立性制度化] + Q4 审核抗议四步[承认→划线→兜底→双向透明] + Q5 消费者四层[工程师·管理层=工具/审计=保险/公众=生意]·金句「**审核权可以有，篡改权不能有——hash 链让修改比不修改更贵，制度才敢谈独立。**」）
- 🔥 [Day 202 — 评测成本结构优化（分层配额 Neyman 分配 + 三层缓存 + 二遍自适应采样 + 成本熔断联动 = Day 199 进阶④④ + Day 197 成本熔断的评测版）/ Week 32 Day 4](week32/2026-12-23-eval-cost-structure.md)（**Neyman 最优配额（n_l ∝ Wσ/√c_l）+ 三层缓存有效成本（c' = c·((1−h)+h·r)）+ 二遍自适应（初扫 σ 加权 → 信号层花完预算 → BH-FDR）+ per-layer 速度熔断（计划×k·latch fail-closed）/ Go 实测四场景：A 均匀 CI 0.906 vs Neyman 0.814（收窄 10%，方差 −19.3%）/ B 缓存联动层1 样本 685→1296，CI 再收窄 22% → 0.635 / C 全量 $100 100% vs Day201 序贯 $18.1 93.8% vs Neyman 二遍 $15.3 100% / D 无熔断 min 37 烧穿 $72.5 毒数据 vs 熔断 6s 到场总 $65.2 campaign 完成**（三坑[均匀配额当默认/缓存后配额不跟进/整 campaign 熔断]·进阶六连[batching 5 折 = eval 是 batch 完美客户/缓存三层一致性等级/tokens-per-run 第二信号/J-Card 成本三字段/省钱三红线/cascade 只许日常用]）/ 工程映射：**一个公式 × 三条纪律（功效·结构·确定性）；80-95% 是每一环都做对的乘积** / 热点：**OpenAI 报告：agent 吃掉 76% 输出 token（3.2×·越复杂越难预估）= 评测对象本身是成本黑洞**·**#DeClaude 第 5 天（Opus 5.6 已拦截 · Reuters 预训练推迟六周 · MIT-NC 7,000 星）**·**雀巢 12/26 死线倒计时 3 天 · Redis Actions 劫持**·**Future AGI：「没有 eval 兜底的省钱 = 慢动作的劣化」** / 面试技巧：Q1 五层骨架[成本建模→Neyman 配额→执行层→熔断层→J-Card 对账] + Q2 五杠杆对比[caching/sampling/cascade/batching/routing] + Q3 OpenAI 76% 三层[评测必须不是黑洞·预算树按任务类型·省钱=省下来的钱强制回流] + Q4 CEO 砍预算四步[先问砍哪把刀·无感降本·配额重排签字·砍预算换 J-Card 可见性] + Q5 eval 省没了四层[Goodhart 适用成本指标·强制回流·审计闭环·终极成本是信任]·金句「**省钱的终极形态不是少跑，是让每一块钱都花在改变结论概率上——缓存命中省的是重复，Neyman 配额省的是平均，序贯早停省的是确定性，成本熔断保的是结构。**」）
- 🔥 [Day 201 — LLM-as-a-Judge 校准的工程化（分层回归集 + EWMA/CUSUM 变点检测 + 人类锚定流水线 = Day 199 Q5 三板斧工程展开）/ Week 32 Day 3](week32/2026-12-22-judge-calibration-pipeline.md)（**分层回归集（类型×难度×敏感域·锚定 α≥0.8）+ EWMA（λ=0.3·L=3·±Lσ√(λ/(2−λ))）+ CUSUM（k=0.5σ·h=5·最小可检出 kσ/天）+ 分层序贯采样（50/层→信号层 ×3→BH-FDR）/ Go 实测四场景：A 全局均值漏报 96.5%（Simpson）vs 分层 100%（功效 100/80.3/78.7/44.6）vs Levene 100% / B 阶跃静默降智 CUSUM 100%@33.4 · EWMA 100%@33.3 vs 固定滑窗 96.2%@39.8+3.8% 漏检 / C 误报 EWMA 32.4%·CUSUM 32.35% vs 固定窗 100% / D 全量 $100 vs 序贯 $18.2（省 82%·93.8%·定位 91.2%）**（三坑[全局均值当监控/固定滑窗对比/CUSUM 参数随手拍]·进阶六连[影子子集防标尺污染/双盲三明治 + 争议子层/J-Card/judge 讨好与偏好指纹/桥题等值/SPRT·TS·序贯三套件合流]）/ 工程映射：**judge 信任 = 可检测性 × 可举证性 × 可负担性** / 热点：**#DeClaude 72 小时（12/18 McCandlish 拦截公告·内部豁免 → 12/20 英伟达「试图限制研究让我们感到困惑」+ 马斯克「误伤半径大」+ LeCun「Time to declaude」→ MIT+NO CLAUDE 2600+ stars · rattle PR #27 删 59,151 文件 · CMU 停用 · 退订 $11 万 → 12/21 承认 6 月 Fable 5 静默降智 + 纳入纳斯达克 100 市值 2 万亿）**·**雀巢 12/26 死线倒计时 4 天（两团伙同批 Entra ID 数据）** / 面试技巧：Q1 五层骨架[标尺→双表监控→序贯诊断→全量门禁 + J-Card→审计 + 偏好指纹] + Q2 四判定对比[栅栏/保安/法官/流水线] + Q3 #DeClaude 三层[FP 分域报告/CUSUM 3.4 天 vs 6 个月/一致性存在性审计] + Q4 拒绝审计四步[权重 vs 行为专有→黑盒行为审计→第三方 + NDA→异族冗余] + Q5 套娃收敛四层[地基软性/多边标注/第 2 层停/终极 judge 是制度]·金句「**静默降智不是道德问题，是监控缺失问题；分数可以打折，被打分的权利不能打折。**」）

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

当前进度：**Week 32 Day 204 · 评测集生产管线（模式库 ⇄ 断言库双向反哺 = 红队错题 → 永久评测资产 = 「把错题本变成护城河」· Aho-Corasick 自动机 = KMP 的多模式版：Trie + fail 边 + outAll 合并 → O(N+M+Z) vs naive O(K·N)· K=1000·N=1MB 264.9ms→11.2ms = 23.6×（对抗性数据无上限）· 两段式 AC 预筛 + regex 窗口复验 22.9ms vs 3.49s = 152.5×（YARA/ClamAV 配方）· 动态更新摊销：dense 节点 GC 陷阱（9.8→87ms/重建）→ 双缓冲异步切换 🔥）**（✅ AC 三件套手写 + Go 实测四场景：A 扫描吞吐 23.6× / B 动态更新摊销 2.6×（重建被 GC 吃掉 → sparse/DAT/COW 发布）/ C 全部命中 vs 最长匹配语义（rogue agent 吞 agent）/ D 两段式 152.5× + 三坑[fail 输出不合并漏长模式/fail 自环死循环/Z 爆炸 top-k 截断]·进阶六连[fail 树拓扑/DAT 压缩/UTF-8 byte 即正确/断言库 WORM 序列化 + mmap 零重建/weighted top-k/AC × embedding 语义断言两段式同构] + 工程映射 = **五层管线（摄取 WORM → 模式挖掘 → 断言生成双人签名 → 合成去重 MinHash + 训练集污染审计 → 反哺置信度回写）× 级联四层断言（AC μs / regex ms / embedding 10ms / judge 秒 = 成本差 4 个数量级不独自扛全量）** · 热点锚点 = **Google 12/25 披露 anacron 供应链后门（Debian/Ubuntu·root 4KB payload·两年首案 = 评测管线依赖端失守 → SBOM + 镜像锁定 + 可复现构建）** + **JFrog 12/24 披露 40+ 恶意 HF 仓库（pickle 投毒 + SafeTensors 篡改 + fal.ai SSRF = 数据供应链首规模化投毒 → 摄取检疫区：hash 锁定 + pickle 沙箱 + 重叠审计）** + **METR × Anthropic 报告发酵第 4 天（85% 绕过 + 0 人工标记 = 静态断言库保质期以周计 → 反哺层是存在性前提）** + **PANW ~$5 亿收购 Terra Security（12/24 = 红队/评测管线成赛道）** + **雀巢 $80M 勒索 12/26 死线明天（攻击者用 AI 压缩 51GB）** · 金句「**评测集是活的资产不是死的题库——把错题本变成护城河：每一条断言都带着一次失守的 DNA，每一道新题都让对手的重训更贵。**」）·**Week 32「Agent 评测与红队规模化」开营第 6 天 🔥（Day 199 SPRT ✓ → Day 200 红队编排 ✓ → Day 201 Judge 校准 ✓ → Day 202 成本结构 ✓ → Day 203 报表层 + WORM ✓ → Day 204 评测集生产管线 + AC 断言引擎 ✓ · 一句话主线：守门员 → 前锋 → 队医 → 财务总监 → 公证处 → 错题本——「审核权可以有，篡改权不能有；失守必须留痕，错题必须反哺」）**·上一周：Week 31「AI 攻防工程化」**已收官 🏁（Day 192-198 ✓ · 六道防线：BF 闸门 → 画像 → 限流 → 熔断 → 混沌 → 成本熔断 → 共享时间底座 = 「六道防线，一本账」）**。**每日更新从未中断，连续 204 天 🔥。**

**更新记录**：已连续更新 **203** 天 🔥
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
