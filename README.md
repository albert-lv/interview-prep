# 🎯 Interview Prep - 每天一道题,六周拿下大厂 Offer

[![Progress](https://img.shields.io/badge/进度-Week%2033%20Day%20208-blue)](./memory/interview-prep.md)
[![Daily Update](https://img.shields.io/badge/🔥%20每日更新-已连续%20208%20天-success)](https://github.com/albert-lv/interview-prep/commits/main)
[![Last Commit](https://img.shields.io/github/last-commit/albert-lv/interview-prep/main?label=上次更新)](https://github.com/albert-lv/interview-prep/commits/main)
[![Topics](https://img.shields.io/badge/覆盖-算法%20%7C%20OS%20%7C%20网络%20%7C%20系统设计-orange)]()

> **不是收藏夹吃灰,是真的每天都在更新。**
>
> 每天 20:42 自动推送:一道算法题 + 一页面试速查。跟着走,6 周后你会感谢自己。
>
> 🎉 **连续更新 208 天，从未中断！**

---

## 📌 这是什么?

一个 **每天更新、结构清晰、直接可用** 的面试准备仓库。

| 特性 | 说明 |
|---|---|
| 🔄 **每日双更** | 早上 Agent 工具技巧，晚上算法 + 面试考点，**已连续更新 208 天** |
| 📅 **6 周系统计划** | 不是零散刷题,按主题递进(DP → 数据结构 → 网络 → 系统设计) |
| 🎤 **面试导向** | 每道题带「面试官会怎么问」+「一句话速答」 |
| ✅ **可运行代码** | 不是伪代码,是能直接 `gcc` 或 `go run` 的 |

### 今日更新（Day 208 · 2026-12-29 · Week 33 Day 3 · 周二）— 镜像 hash 锁定与可复现构建（带例外区间判定 + 构建指纹对账 + 摄取检疫区延迟队列）= Week 33「AI 供应链安全工程化」Day 3 — **公安部刑侦局今天（12/29）公布 AI 攻击银企直联系统案件（AI 扫 OA/ERP 找入口 · 伪造付款指令 · 专挑周末/夜间 · 单案 1800 万拆 400 多笔小额转出 = AI 把攻击周期从周压到小时，防御侧每个窗口都要重算）** × **anacron 后门 Day 5：Ubuntu 修复版 2.3-50ubuntu1.1 的版本号字面落在受影响区间 2.3-46 ~ 2.3-53 内 = 朴素区间扫描把全网已修复主机集体误报（安全厂商应急建议 = 「扫描器手动加一条 allow 规则」——精确例外表从最佳实践变成本周生产事故）** × **AdalFlow 投毒余波：9 个恶意 wheel 全是 poetry-core 2.5.0、干净版全是 2.1.3，且 9 个版本从未出现在官方 GitHub（构建指纹比代码先招供 + 上游 git tag 交叉校验 = 摄取闸门）** × **pyxcp 下架 14h29m 后同版本号换 hash 重新上架（检疫 key 必须是 (name, version, artifactHash) 三元组）** = **Eclipse Adoptium CI 沦陷 12/27 官方确认（连构建基础设施自己都是攻击面）** = 「版本号给人读，hash 给机器锁，时间给信任排队」 - 🔥 [镜像 hash 锁定与可复现构建 / Week 33 Day 3](week33/2026-12-29-mirror-hash-lock-quarantine.md) — 算法题「信任三连（带例外区间判定[例外表 O(1) 优先 + 空间有界区间展开] → 构建指纹集合隶属对账[组织级 allow-list] → 摄取检疫区延迟队列[全表重扫 vs min-heap vs timing wheel + pyxcp 同 hash 幂等/异 hash 重置规则]）」= **Go 实测三场景：A 例外表+区间展开 3.397ms vs 全规则线性扫 2.838s（835.6× · 命中 19,312,193 agree 200,000/200,000 ✓ · 陷阱验证：无例外表时 v=348 被 100 条规则误报 = anacron Ubuntu 修复版事故算法还原）/ B 构建指纹 hash set 2.981ms vs 数组线性扫 1.484s（497.8× · 排序+二分 124.4× · hash 胜在免去 ~14 次字符串比较+缓存未命中 · 9 个 AdalFlow 式异常全捕获 = {adalflow|poetry-core@2.5.0} × 9）/ C 检疫区 timing wheel 18.661ms vs 全表重扫 1.411s（75.6× · min-heap 176.2ms 8.0× · 到期 186,668 = 186,668 agree=true ✓）**（三坑[区间匹配忘例外表 = 修复版集体误报/展开表位图依赖「空间有界」假设不问 |V| 就建表/检疫 key 用 (name,version) 二元组 = pyxcp 换 hash 重传绕过]·进阶六连[例外表也要来源签名+WORM/生态众数兜底无历史新包/kill switch 优先于 TTL——最短等 24h 最长永远/锁 artifact hash 不锁 tag——pymilvus 删 tag+revert 78 秒但 PyPI 工件永存/放行≠信任 = 7 天观察名单（AdalFlow .pth 卸载不掉）/多级 timing wheel 压内存]）·工程映射 = **内网镜像系统五层（摄取网关[(name,version,hash) 三元组 key] → 检疫区[延迟队列 24-72h + kill switch 常开] → 指纹锁定晋升[allow-list + 上游 git tag 交叉验证 = AdalFlow 九版本之死] → 内网镜像[只存 artifact hash 索引 + SBOM 快照] → 主机拉取[锁 hash 不锁版本——anacron Raspbian 索引滞留证明版本号不可信]）**·面试技巧：**Q1 镜像系统五层骨架[摄取→检疫→晋升→镜像→拉取 + 例外表 WORM 横切]** + **Q2 对比表[hash 锁定 bit-for-bit vs 版本区间语义级（同版本可重传换内容） vs 最新版浮动（投毒窗口期自动解析到恶意版 adalflow>=1.1.4）]** + **Q3 公安部银企直联三层[AI 压缩攻击周期 = 检疫/轮换/验证窗口重算/伪造付款指令 ≈ 伪造发布物 = 同一道题：标识符不可信行为要排队/防 AI 攻击和防供应链投毒是同一份基建：SBOM+对账+检疫+留痕]** + **Q4 紧急修复等不起四步[紧急通道≠免检（双人审批+缩短 TTL 不归零+观察期翻倍）/同 hash 重打包绕过新检疫/信誉额度平时积累紧急时可透支/紧急是流程债的利息]** + **Q5 可复现构建不是银弹[复现≠干净——AdalFlow 的 wheel 完全可复现但 poison 在源码里/它锁的是声明-产物一致性/公证处不是警察，白银组合存在]**·金句「**版本号给人读，hash 给机器锁，时间给信任排队——修复版会掉进受影响区间，指纹比代码先招供，同版本号能换 hash 重传；信任要排队，锁定要到 hash。**」**想看今天的内容?直接点上面 👆**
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
> 🔥 **当前状态**：Week 33「AI 供应链安全工程化」**进行中 🔥（Day 206 ✓ 开营 SBOM 构建与依赖图谱盘点 = 三层混装统一建图 + 运行时可达性剪枝 · Day 207 ✓ 多源漏洞情报 × 装机清单每日对账 = 情报归一 702× / 倒排+区间 244.8× / 位图三值差分 162× / shoot-first 28.4× · Day 208 ✓ 镜像 hash 锁定与可复现构建 = 例外区间判定 835.6× / 指纹对账 497.8× / 检疫区 wheel 75.6× · 热点：公安部 AI 攻击银企直联（12/29 今天 · 1800 万拆 400 笔 = AI 压缩攻击周期）+ anacron 修复版掉进受影响区间（例外表变生产事故）+ AdalFlow 指纹旁证 + pyxcp 换 hash 重传 · 镜像五层 = 摄取网关[三元组 key] → 检疫区[延迟队列+kill switch] → 指纹晋升[allow-list+git tag 交叉] → 镜像[hash 索引] → 拉取[锁 hash] · 本周排期：SBOM 盘点 ✓ → 情报对账 ✓ → 镜像锁定与检疫区 ✓ → KEV 年末收录潮 × 镜像晋升回滚演练）**。上一周：Week 32「Agent 评测与红队规模化」**已收官 🏁（Day 199-205 ✓ · 六件套 + 收官总复盘：SPRT 守门员 → TS 前锋 → 校准队医 → 成本财务总监 → 报表公证处 → 管线错题本 → 收官消防员 = 「审核权可以有，篡改权不能有；失守必须留痕，错题必须反哺」）**。上上周：Week 31「AI 攻防工程化」**已收官 🏁（Day 192-198 ✓）**。**每日更新从未中断，连续 208 天 🔥。**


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
- 🔥 [Day 208 — 镜像 hash 锁定与可复现构建（带例外区间判定 + 构建指纹对账 + 摄取检疫区延迟队列）/ Week 33 Day 3](week33/2026-12-29-mirror-hash-lock-quarantine.md)（**信任三连（带例外区间判定[例外表 O(1) 优先 + 空间有界展开] → 构建指纹集合隶属[组织级 allow-list] → 检疫区延迟队列[timing wheel vs heap vs 全表重扫 + pyxcp 三元组 key]）/ Go 实测三场景：A 例外+展开 3.397ms vs 全规则扫 2.838s（835.6× · agree 200,000/200,000 · 无例外表 v=348 被 100 规则误报 = anacron Ubuntu 事故还原）/ B hash set 2.981ms vs 线性扫 1.484s（497.8× · 二分 124.4× · AdalFlow 9 异常全捕获）/ C timing wheel 18.661ms vs 重扫 1.411s（75.6× · heap 8.0× · agree ✓）**（三坑[忘例外表=修复版误报/展开表依赖 |V| 有界/二元组 key = pyxcp 绕过]·进阶六连[例外表 WORM/生态众数兜底/kill switch 优先 TTL/锁 hash 不锁 tag/放行≠信任 7 天观察/多级轮]）/ 工程映射：**镜像五层（摄取网关[三元组 key] → 检疫区[延迟队列+kill switch] → 指纹晋升[allow-list + git tag 交叉] → 镜像[hash 索引+SBOM 快照] → 拉取[锁 hash 不锁版本]）** / 热点：**公安部 AI 攻击银企直联 12/29 今天（1800 万拆 400 笔 = AI 压缩攻击周期·防御窗口重算）**·**anacron Day 5 修复版掉进受影响区间（2.3-50ubuntu1.1 vs 2.3-46~53 = 例外表变生产事故）**·**AdalFlow 构建指纹 2.5.0≠2.1.3 + 9 版本从未上 GitHub**·**pyxcp 同版本换 hash 重传（key 必须三元组）** / 面试技巧：Q1 五层骨架[例外表 WORM] + Q2 三方案对比[hash bit-for-bit vs 区间语义级 vs 浮动抽盲盒] + Q3 银企直联三层[窗口重算/伪造付款指令≈伪造发布物/同一份基建] + Q4 紧急通道四步[审批买加速/同 hash 重打包/信誉额度/流程债] + Q5 可复现非银弹[复现≠干净·公证处不是警察]·金句「**版本号给人读，hash 给机器锁，时间给信任排队。**」）
- 🔥 [Day 207 — 多源漏洞情报 × 装机清单每日对账（情报归一 + 区间/集合匹配 + 位图三值差分 + shoot-first 分诊）/ Week 33 Day 2](week33/2026-12-28-vuln-feed-reconciliation.md)（**对账四连（alias hash join → 版本集合 union type[区间∪枚举] → 位图三值 diff → affected∩reachable∩KEV）/ Go 实测四场景：A hash join 5.1ms vs 两两 3.59s（702× · 10,727→10,000 事件）/ B 倒排+区间 3.9ms vs 全对 955ms（244.8× · 命中 4,144 agree ✓）/ C 位图差分 15.65µs vs map 2.54ms（162× · escalated=11）/ D shoot-first 27.3µs vs BFS 774µs（28.4× · 一级 71）**（三坑[不去重=告警疲劳/区间套恶意包/两值 diff 漏 escalated]·进阶六连[alias 表对账/EPSS 期望损失/缓解 TTL/retracted 翻案/双 SLA 时钟/回挂+WORM]）/ 工程映射：**五层对账系统（摄取[构建指纹] → 归一[alias join+语义分叉] → 匹配[倒排×PURL] → 差分[位图三值] → 分诊[shoot-first→工单+WORM]）** / 热点：**AdalFlow 投毒 12/24-25（9 恶意版本 · MAL-2026-22343 无 CVE · poetry-core 指纹 · .pth 持久化）**·**pymilvus 3.0.6 仓库原生发布（fork PR 打 tag · 删档现场）**·**Bitget 仿冒 12/28（typosquat ≠ 入侵）**·**Phoenix 59 战役 0 CVE** / 面试技巧：Q1 五层骨架[双时钟 · 情报面也在供应链里] + Q2 三表对比[0/59 = 只查案底不查通缉令] + Q3 三连三层[MAL/流水线/仿冒通道] + Q4 三源打架[并列→置信度→争议标签→留痕] + Q5 后 CVE 时代四层[天花板/五源并联/私有小 KEV/三层兜底]·金句「**CVE 是判决书 · KEV 是通缉令 · 恶意包没有案底——三种法律文书同时读；「我中没中」永远以主机实际安装版本为准。**」）
- 🔥 [Day 206 — SBOM 构建与依赖图谱盘点（apt/pip/npm 三层混装统一建图 + 运行时可达性剪枝 = 盘点三连）/ Week 33 Day 1 · 开营日](week33/2026-12-27-sbom-dependency-graph-inventory.md)（**盘点三连（canonical PURL ID map 去重 O(n) → 60 运行时入口多源单遍 BFS 传递闭包 → 昨日位图 memcpy + 变更点补丁 BFS）/ Go 实测五场景：A map 952µs vs 朴素 14.07ms（14.8×·agree ✓）/ B 多源 7.8µs vs 逐入口×60 355.8µs（45.4×·agree ✓）可达 21.9% → 78.1% 死包候选 / C 幽灵依赖 264/707·pip 可达 84/800 / D 增量 199µs vs 全量 375µs（1.9× = 诚实数字 + 表示决定常数·入口变更必须全量）/ E 位图 Warshall 10.7ms 建 CVE×包 全对表**（三坑[name 合并误杀跨生态/单入口漏 daemon·cron/增量不区分变更类型]·进阶六连[多版本节点/extras 虚线边/动态 import 双通道/layer-SBOM 差分/对账表 = Day205 索引/SBOM 进 WORM]）/ 工程映射：**五层盘点系统（主机级采集 → PURL 归一 → 统一建图含跨层边 → 静态×可达双视图 → 每日对账回挂修复调度）** / 热点：**anacron 后门 Day 4（Raspbian 修复版在服务器但包索引过期 = apt upgrade 拿不到 = 「补丁已发布 ≠ 已修复」极致样本）**·**雀巢 $80M 死线已过无确认泄露（Cloudflare +3000%·Woolworths 2027 恢复 = 圣诞-新年窗口实锤）**·**Anthropic 三连（Opus/Sonnet 5.6 严限研究·SEC "super intelligence"·85,077 bug 报告）** / 面试技巧：Q1 五层骨架[主机实测 > 仓库声明] + Q2 五源对比表[价值在仲裁不一致] + Q3 anacron Day4 三层[元数据也是供应链·不受影响要论证·镜像粒度 SBOM] + Q4 800 包缩编四步[预算跟爆炸半径走] + Q5 SBOM 四消费者[共享一个真相源]·金句「**图是供应链安全的 Day 0——图错的方式从来不是"没有"，而是"错了自己不知道"。**」）
- 🔥 [Day 205 — 供应链影响面分析与修复调度（SBOM 依赖图三连 = 影响面反向 BFS + Kahn 修复拓扑 + 关键路径 DP + K 工程师 list scheduling）= Week 32 收官总复盘 / Week 32 Day 7 · 收官日](week32/2026-12-26-supply-chain-blast-radius-scheduling.md)（**依赖图三连（边 dependency→dependent：谁依赖我 = 正向 BFS / 修复顺序 = Kahn 拓扑 / 最少天数 = 关键路径 DP + list scheduling 关键路径优先 = NP-hard 2-近似）/ Go 实测四场景：A 影响面 revBFS 27.9µs vs 逐点 DFS 17.3ms（621.2×·agree ✓）/ B Kahn 954µs vs 朴素 O(n²) 66.7ms（69.9×）/ C 环注入 leftover=8（一个环锁死全部修复序 = 发布心脏起搏器）/ D 总工作量 27,796 人日：unlimited=116d·K=2→13,898d·K=4→6,949d·K=8→3,475d·K=64→435d（K 小 = 工作量瓶颈 vs K 大 = 关键路径瓶颈 = Brooks 定律 DAG 版）**（三坑[图方向建反 silently 全错/环当异常不当数据结构 = Tarjan 缩点/list scheduling 当最优 = 2-近似]·进阶六连[最小点割止血/增量影响面/多漏洞位图 OR/budgeted max coverage (1−1/e)/时序图 temporal reachability/影响面报告可复算]）/ 工程映射：**Week 32 六件套总复盘（SPRT 守门员 → TS 前锋 → 校准队医 → 成本财务总监 → 报表公证处 → 管线错题本 → 今天消防员 = 共同骨架「结论凭什么可信·负担得起·改不了」）** / 热点：**anacron 后门 Day 3（Debian 2.3-53.1 已发布·Ubuntu 稳定版仍裸奔 = 补丁已发布 ≠ 已修复）**·**NVIDIA Dynamo CVE-2026-67467 CVSS 9.8 反序列化 RCE（AI serving 框架自身成供应链攻击面·KEV 未收录 ≠ 安全）**·**雀巢 $80M 勒索 12/26 死线今天（两团伙 Entra ID 样本 hash 重叠 = 留痕质量决定举证质量）**·**METR 85% 绕过** / 面试技巧：Q1 六件套数据流五段式[入口→执行→判定→产出→回流] + Q2 六件套对照表[角色/算法/指标/失败模式 = 收官必背] + Q3 anacron+Dynamo 三层[延迟账本/AI infra 进红队/KEV 未收录 + 公网可达 = 必须自测] + Q4 平台被污染拆弹四步[止血→界定→重锚定（标注不等于抹除）→制度化] + Q5 雀巢死线 = 勒索时代留痕经济学[攻击者时间观·AI 压缩启示·留痕压缩赎金议价]·金句「**审核权可以有，篡改权不能有；失守必须留痕，错题必须反哺。连续 205 天，本周收官。**」）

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

当前进度：**Week 33 Day 208 · 镜像 hash 锁定与可复现构建（信任三连 = 带例外区间判定[例外表 O(1) 优先 + 空间有界区间展开] 3.397ms vs 全规则线性扫 2.838s 实测 835.6×（agree 200,000/200,000 ✓ · 陷阱验证：无例外表时 v=348 被 100 条规则误报 = anacron Ubuntu 修复版 2.3-50ubuntu1.1 掉进受影响区间 2.3-46~2.3-53 的生产事故算法还原）→ 构建指纹集合隶属对账 hash set 2.981ms vs 数组线性扫 1.484s 实测 497.8×（排序+二分 124.4× · 9 个 AdalFlow 式异常全捕获 = {adalflow|poetry-core@2.5.0} × 9 = 恶意 wheel 全是 2.5.0 / 干净版全是 2.1.3 的指纹旁证）→ 摄取检疫区延迟队列 timing wheel 18.661ms vs 全表重扫 1.411s 实测 75.6×（min-heap 176.2ms 8.0× · 到期 186,668 agree=true ✓ · pyxcp 规则：同 hash 重发幂等 / 异 hash 重置 24h · key = (name,version,artifactHash) 三元组）🔥）**（✅ 信任三连手写 + Go 实测三场景 835.6×/497.8×/75.6× + 工程映射 = **内网镜像五层（摄取网关[三元组 key] → 检疫区[延迟队列 24-72h + kill switch 常开] → 指纹锁定晋升[allow-list + 上游 git tag 交叉验证 = AdalFlow 九版本从未上 GitHub 之死] → 内网镜像[artifact hash 索引 + SBOM 快照] → 主机拉取[锁 hash 不锁版本——anacron Raspbian 索引滞留证明版本号不可信]）** · 热点锚点 = **公安部刑侦局公布 AI 攻击银企直联（12/29 今天 · AI 扫 OA/ERP + 伪造付款指令 + 周末夜间作案 + 1800 万拆 400 多笔 = AI 把攻击周期压到小时，检疫/轮换/验证窗口全要重算）** + **anacron 后门 Day 5（CVE-2026-159651 · Ubuntu 修复版 2.3-50ubuntu1.1 字面落在受影响区间内 = 朴素扫描误报修复版 · 厂商应急建议「加 allow 规则」= 精确例外表从最佳实践变生产事故）** + **AdalFlow 投毒余波（9 恶意 wheel 全 poetry-core 2.5.0 vs 干净 2.1.3 · 9 版本从未出现在官方 GitHub = 摄取闸门的上游 tag 交叉校验 · .pth 持久化卸载杀不掉 = 放行后 7 天观察名单）** + **pyxcp 下架 14h29m 同版本换 hash 重传（检疫 key 二元组被绕过 → 三元组）** + **Eclipse Adoptium CI 沦陷 12/27 官方确认（构建基础设施自己也是攻击面）** · 金句「**版本号给人读，hash 给机器锁，时间给信任排队——修复版会掉进受影响区间，指纹比代码先招供，同版本号能换 hash 重传；信任要排队，锁定要到 hash。**」）·**Week 33「AI 供应链安全工程化」进行中 🔥（Day 206 SBOM 盘点 ✓ · Day 207 情报对账 ✓ · Day 208 镜像锁定与检疫区 ✓ · 下一题：KEV 年末收录潮 × 镜像晋升回滚演练）**·上一周：Week 32「Agent 评测与红队规模化」**已收官 🏁（Day 199-205 ✓ · 六件套 + 收官总复盘 = 「审核权可以有，篡改权不能有；失守必须留痕，错题必须反哺」）**。**每日更新从未中断，连续 208 天 🔥。**

**更新记录**：已连续更新 **208** 天 🔥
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
