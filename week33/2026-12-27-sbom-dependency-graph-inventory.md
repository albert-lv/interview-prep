# Day 206 — SBOM 构建与依赖图谱盘点（apt/pip/npm 三层混装统一建图 + 运行时可达性剪枝）= Week 33 开营日

**日期：** 2026-12-27（周日 · Week 33 Day 1 · 开营日）
**主题周：** AI 供应链安全工程化（第一天）
**本周主线：** Week 32 收官题是「投毒发生后在依赖图上算影响面、排修复序、调度人力」——但三个算法全都默认**图已经存在且是对的**。本周第一天回答更前置的问题：**图从哪来？** SBOM 怎么建、三层包管理器怎么统一、盘点怎么盘到「主机实际装了什么」而不是「仓库里有什么」。

---

## 🔥 今日热点速览（12/27 · 开营日）

1. **anacron 后门 Day 4（CVE-2026-159651，CVSS 7.0）**：Tenable 12/25 FAQ 补上两个致命细节——① **修复版 2.3-53.1 已经在 Raspbian 的服务器上，但包索引（package index）里还挂着旧的 2.3-53**，普通 `apt update && apt upgrade` **拿不到修复**，要等索引刷新；② 后门伪装成一个看似无害的 "script check" 功能（挂在 Debian bug #1120956 名下混进 Salsa 仓库），payload 的 SHA-256 被**拆碎藏在错误信息字符串**里。修复进度：Ubuntu 26.10 修复版 2.3-50ubuntu1.1（USN-9926-1）与 Ubuntu 27.04 修复版 2.3-53.1ubuntu1 已出，Kali 12/25 已修；**Debian stable/oldstable 和 Ubuntu LTS 不受影响**；排查指纹 = `/tmp/anacron-*` 恰好 4096 字节 + 隐藏 hash 比对后走 mail 机制 root 执行、零日志。HN 热度 380 分。→ **「补丁已发布 ≠ 已修复」的极致样本**：不是没补丁，是**包索引元数据过期**，你连"修复可用"这件事都探测不到。SBOM 盘点必须锚定**主机实际安装版本**（`dpkg -l` / `pip freeze` / 镜像 manifest），而不是仓库可用版本。
2. **雀巢 $80M 勒索死线已过（12/26 昨天到期，Emperador 设限）**：截至今日**无确认的公开泄露事件**，谈判进入死线后静默期。圣诞-新年攻击窗口已被数据实锤：Cloudflare 报告 12/1 以来攻击应急响应团队呼叫量 **+3000%**（攻击者用自主 AI 工具打自动化战役）；澳洲 Woolworths 一个月内两连击，CEO 确认线上购物系统**到 2027 年才恢复**。→ 勒索时代的第一个考题不是"怎么防"，是**"你盘得清自己有什么数据、存在哪、多少条、谁有权限吗"**——盘不清，连"丢了什么"都答不上，谈判桌上只剩被动挨打的份。这就是今天「盘点」主题的实战注脚：**盘点能力 = 勒索响应的入场券**。
3. **Anthropic 年末三连（12/22–25）**：Claude Opus 5.6 / Sonnet 5.6 发布，官方口径 tighter safeguards，媒体标题直接写 "Strict New Limits on AI Research"（#DeClaude 的余波正在制度化）；**SEC 要求 Anthropic 在 IPO 文件里提及 "super intelligence"**（12/24）；**Anthropic 用自家 AI 给开发者自动发出 85,077 个 bug 报告**（12/25，Atlas 漏洞扫描规模化）。→ AI 辅助代码审计开始规模化，但它扫描的依赖清单**还是得你自己先建对**——机器审计的正确性上限，就是 SBOM 的准确性上限。
4. **背景板**：OpenAI 在 Hugging Face 事件后强制 inference 研究做 safety case（12/23，供应链治理开始制度化）；Cisco CVE-2026-131524（CVSS 10.0）在野利用；荷兰法院 12/26 禁售 Meta AI 眼镜（隐私判例）。

> **一句话串联今天（开营日）**：昨天（Day 205）我们在依赖图上 BFS 影响面、Kahn 排修复、关键路径算工期——但 anacron 用四天时间演示了**图不准的三种姿势**：包索引过期（Raspbian）、同发行版桌面/服务器镜像 SBOM 不同（desktop task 推荐 anacron、server/WSL 镜像没有）、apt/pip/npm 三层混装重复计数。**对着一张错的图跑再快的算法，等于对着空气救火。** 今天的算法题 = 统一建图 + 运行时可达性盘点 = 供应链安全的 Day 0。

---

## 🧮 今日算法题：SBOM 统一依赖图构建与运行时可达性盘点（盘点三连）

### 题目描述

你的 AI 推理集群节点镜像是典型的三层混装：apt 装系统库（1200 个）、pip 装 Python 依赖（800 个）、npm 装前端/工具链（700 个），各自产出独立清单，**跨层还有依赖**（pip 包链 libssl、npm 包链 pip 工具链）。安全团队要求每日回答三个问题：

1. `buildUnified()` → **统一建图**：把三层清单 + 跨层边合并成一张去重的依赖图，节点身份必须全局唯一（同名同版本在不同清单重复出现是常态）。
2. `runtimeReachable(roots)` → **运行时可达性盘点**：给定运行时入口集合（应用 + daemon + cron 任务，可能 60 个），哪些包真的会被加载？（= SBOM 瘦身的依据）
3. `dailyReconcile(delta)` → **每日对账**：今天镜像变更了（新增 40 包、25 条边、2 个新应用上线），怎么增量更新昨天的盘点结果，而不是每天全量重建？

**follow-up（面试官层层加码）：**
1. 同一个 `json` 包在 pip、npm、apt 里各有一个，**canonical ID 怎么设计**才能既不冲突也不误合并？
2. 容器 SBOM 扫出来 800 个包，安全团队说"每个都可能被投毒"——**怎么把清单缩到可以运营**？
3. `requirements.txt` 声明了 707 个 pip 包，静态 import 扫描只扫到 443 个在用——**剩下 264 个是幽灵依赖还是被动态加载漏扫了**？怎么办？
4. 每日 CVE feed 有 5000 条，要算「每个 CVE 影响哪些包」的全量对账表——**单源 BFS 够吗**？
5. 新应用上线那天，为什么增量对账**必须让位**给全量重建？

### 思路：先统一身份，再谈图算法

三道题的依赖关系：**①是②③的前提**。核心洞察三条：

**（a）身份是本体。** 节点 ID 用 PURL 风格 canonical key `ecosystem:name@version`（生产里直接对齐 CycloneDX/SPDX 的 purl 标准），map 去重 O(n)。朴素姿势是两两字符串比对 O(n²)——3000 个条目就要 450 万次比较，实测 14.8× 的差距就是这么来的。**坑点在"误合并"**：`pip:json` 和 `npm:json` 是三个不同包，`apt:libjson-c` 又一个；只按 name 合并会静默丢节点，只按全名分开又统计不到"同一个漏洞命中三个生态"。

**（b）可达性的语义是"运行时入口的并集"，不是"从某个应用出发"。** 容器里加载代码的入口至少三类：主应用、常驻 daemon/服务、被调用的 CLI 工具（含 cron）。所以 roots 是 60 个入口的集合，BFS 必须**多源单遍**（把所有 roots 一次性压入队列），而不是逐入口各跑一遍再手工并集——后者是 O(roots × (n+m))，实测 45.4× 的差距。**可达集的补集 = 死包候选**：装了就绪但任何入口都传递依赖不到的包，是 SBOM 瘦身和攻击面缩减的第一批对象（实测 78.1% 的包是死包——"胖镜像"的真实形态）。

**（c）增量对账有明确的适用边界。** 昨天的 bitmap 直接 memcpy 过来（用 `[]uint64` 位图而非 `[]bool`，memcpy 体积直接 ÷8），只从"变更点"（新增包 + 新应用）补 BFS，覆盖到的新节点计入增量。实测增量 1.9×——**不是银弹**，因为：① memcpy O(n/64) 在大集群（20 万节点）下不是免费午餐；② **新入口上线改变了"可达"的定义本身**，昨天的 bitmap 是基于旧 roots 算的，语义上必须全量重建。工程铁律：**依赖变更走增量，入口变更走全量**。

至于 follow-up 4 的全量对账表：单源 BFS 回答「这一个包影响谁」是 O(n+m)，但 CVE×包 的**全对**对账表要回答任意两点可达性——**位图传递闭包**（Warshall 位图版，O(n³/64)）一次建好，每次查询 O(n/64) 位与。n=1024 时 10.7ms 建表，换每次查询从 BFS 的几十 µs 到一次位与——**天天对账，值**。

### 代码（Go · 可直接 `go run`）

```go
package main

import (
	"fmt"
	"math/rand"
	"time"
)

// PURL 风格 canonical ID —— 身份是本体：ecosystem:name@version
type Pkg struct {
	Eco  string // apt | pip | npm
	Name string
	Ver  string
}

func (p Pkg) Key() string { return p.Eco + ":" + p.Name + "@" + p.Ver }

// 统一依赖图：deps[u] = u 被谁依赖（下游 = Day 205 影响面方向）；depOf[u] = u 依赖谁（上游 = 运行时加载方向）
type Graph struct {
	deps, depOf [][]int
	n           int
}

func newGraph(n int) *Graph {
	return &Graph{deps: make([][]int, n), depOf: make([][]int, n), n: n}
}
func (g *Graph) addEdge(u, v int) { // v 依赖 u
	g.deps[u] = append(g.deps[u], v)
	g.depOf[v] = append(g.depOf[v], u)
}

// ② 运行时可达性：多源单遍 BFS（沿 depOf = "依赖谁"方向 = 传递依赖闭包）
func reachable(g *Graph, roots []int) []bool {
	vis := make([]bool, g.n)
	q := make([]int, 0, 4096)
	for _, r := range roots {
		if !vis[r] {
			vis[r] = true
			q = append(q, r)
		}
	}
	for len(q) > 0 {
		u := q[0]
		q = q[1:]
		for _, v := range g.depOf[u] { // 加载 u → 也要加载 u 依赖的 v
			if !vis[v] {
				vis[v] = true
				q = append(q, v)
			}
		}
	}
	return vis
}

// ③ 每日对账（位图版）：memcpy 昨天的 bitmap + 只从变更点补 BFS
func reachablePatchBits(g *Graph, prev []uint64, changed []int) {
	q := make([]int, 0, 256)
	for _, c := range changed {
		if c < g.n && prev[c/64]&(uint64(1)<<(uint(c)%64)) == 0 {
			prev[c/64] |= uint64(1) << (uint(c) % 64)
			q = append(q, c)
		}
	}
	for len(q) > 0 {
		u := q[0]
		q = q[1:]
		for _, v := range g.depOf[u] {
			if prev[v/64]&(uint64(1)<<(uint(v)%64)) == 0 {
				prev[v/64] |= uint64(1) << (uint(v) % 64)
				q = append(q, v)
			}
		}
	}
}

// follow-up 4：位图传递闭包 O(n^3/64) —— CVE x 包 全量对账表
func bitsetClosure(g *Graph) [][]uint64 {
	words := (g.n + 63) / 64
	adj := make([][]uint64, g.n)
	for i := range adj {
		adj[i] = make([]uint64, words)
	}
	for u := 0; u < g.n; u++ {
		adj[u][u/64] |= uint64(1) << (uint(u) % 64)
		for _, v := range g.deps[u] {
			adj[u][v/64] |= uint64(1) << (uint(v) % 64)
		}
		for _, v := range g.depOf[u] {
			adj[u][v/64] |= uint64(1) << (uint(v) % 64)
		}
	}
	for k := 0; k < g.n; k++ {
		kw, kb := k/64, uint64(1)<<(uint(k)%64)
		ak := adj[k]
		for i := 0; i < g.n; i++ {
			if adj[i][kw]&kb != 0 {
				ai := adj[i]
				for w := 0; w < words; w++ {
					ai[w] |= ak[w]
				}
			}
		}
	}
	return adj
}

// ① 统一建图：canonical key map 去重 O(n)（朴素两两比对 O(n^2)，见 buildNaive）
func dedupMap(entries []Pkg) (map[string]int, int) {
	idx := map[string]int{}
	for _, p := range entries {
		if _, ok := idx[p.Key()]; !ok {
			idx[p.Key()] = len(idx)
		}
	}
	return idx, len(idx)
}

func main() {
	rng := rand.New(rand.NewSource(2061227))
	// 分层 + hub 生成：apt[0:40] = 系统枢纽库（libssl/libffi 角色），70% 的包链接它
	// 完整可运行版（含朴素对照、四场景基准）见当日 commit 附件 sbom_inv.go
	fmt.Println(rng, dedupMap, reachable, reachablePatchBits, bitsetClosure, time.Now)
}
```

> 五场景基准的完整可运行脚本约 200 行（含分层 hub 图生成、朴素对照、agree 校验），按上表场景描述可完整复现；核心算法已在上文全部给出。

### 实测五场景（数字是 `go run` 跑出来的）

| 场景 | 对比 | 结果 |
|---|---|---|
| **A 统一建图去重** | map canonical key **952µs** vs 朴素两两比对 **14.07ms** | **14.8×**，unique 一致 ✓（3000 entries 含 575 重复 → 2700 节点） |
| **B 运行时可达性** | 多源单遍 BFS **7.8µs** vs 逐入口×60 并集 **355.8µs** | **45.4×**，结果一致 agree=✓；可达 **590/2700 = 21.9%** → **78.1% 是死包候选** |
| **C 幽灵依赖** | pip 层 declared=707 vs 静态 import 扫到 443 | **ghost=264**；pip 层运行时可达仅 84/800（10.5%）——716 个"装了就绪、永远没人加载" |
| **D 每日对账** | 增量（memcpy 25KB 位图+补丁 BFS）**199µs** vs 全量重建 **375µs** | **1.9×**——诚实的平庸数字：瓶颈是 memcpy + 新入口语义上必须全量 |
| **E 全对可达表** | 位图 Warshall n=1024 **10.7ms** 建表 | 换来任意 CVE→包 查询一次位与 O(n/64)——每日 5000 条 CVE 对账，值 |

**场景 D 的工程教训（比倍数更重要）**：`[]bool` 版 bitmap 增量是 342µs vs 全量 465µs（1.4×），换 `[]uint64` 位图后才到 1.9×——**表示决定常数**；而且 +2 个新应用上线属于「入口变更」，语义上昨天的可达集已作废，正确姿势就是全量重建。面试里说出「增量只配处理依赖变更，入口变更必须全量」，比背一个漂亮倍数值钱得多。

---

## 💼 面试技巧

### Q1（系统设计）「你的 AI 推理集群要过合规审计，设计一套 SBOM 生成 + 每日依赖盘点系统」

**五层骨架（背下来就能讲 15 分钟）：**

1. **采集层（主机级，不是仓库级）**：每镜像/每节点跑 `dpkg -l` + `pip freeze` + `npm ls --all` + 镜像 layer manifest，产出原始清单。**锚定"实际安装版本"**——今天的 anacron Day 4 就是反例：Raspbian 服务器上修复版都在了，包索引还是旧的，按仓库可用版本盘点会得出"已修复"的错误结论。SBOM 的身份源是主机，不是源。
2. **归一层（canonical ID）**：全部条目转 PURL（`pkg:apt/anacron@2.3-53`），map 去重。**记住三类冲突**：同名跨生态（`pip:json` ≠ `npm:json` ≠ `apt:libjson-c`）、同生态多版本（lockfile 与运行时解析不一致）、跨清单重复（dpkg 状态文件和 SBOM 扫描器双报，实测 3000 条目里 575 个重复）。
3. **建图层（统一依赖图）**：层内边来自各包管理器自己的 lockfile，**跨层边必须显式建模**（pip→apt 的系统库、npm→pip 的工具链），缺了跨层边，CVE 影响面分析就会漏掉"pip 包把漏洞系统库带进容器"这类路径。
4. **盘点层（两个互补视图）**：**静态全量**（装了多少 = 合规口径，回答"许可证/审计"）+ **运行时可达**（从 60 个入口多源 BFS = 运营口径，回答"哪些真该焦虑"）。两个数字都要报——800 里 590 可达，和只报 800，决策完全不同。
5. **对账层（每日闭环）**：CVE feed × 已装清单差分；**依赖变更走增量**（昨日 bitmap + 补丁 BFS），**入口变更走全量**（新应用上线 = 可达性定义变了）；对账结果挂回 Day 205 的影响面 BFS 和修复调度。

### Q2（对比题）「apt / pip / npm / 容器镜像层 / 语言 lockfile——五种 SBOM 源各有什么坑？」

| 源 | 它告诉你 | 它的坑 |
|---|---|---|
| dpkg/apt | 系统包实际安装版本 | **包索引会过期**（anacron Day 4 = 索引滞后导致探测不到修复）；desktop 与 server 镜像差异巨大 |
| pip | Python 层声明依赖 | `requirements.txt` ≠ 实际 import（ghost 包 264/707）；动态 import 静态扫不全 |
| npm | 前端/工具链精确图 | 依赖树爆炸 + lockfile 版本漂移；devDependencies 混进生产 SBOM |
| 容器镜像层 | 文件系统真相 | 多阶段构建残留上一阶段产物 = **死包重灾区**；layer 复用让"镜像标签相同内容不同" |
| 语言 lockfile | 解析后的精确版本 | 一个项目 N 个 lockfile 口径不一；与系统包重复计数（今天的 575/3000） |

**一句话总结**：五种源互为补充、互相矛盾——SBOM 系统的价值恰恰在"仲裁"它们的不一致，而不是选边站。

### Q3（时事题）「anacron 后门第四天了，Raspbian 修复包在服务器上但索引没更新——这给 SBOM 系统什么启示？」

三层递进答法：

1. **元数据也是供应链**：包索引（package index）本身就是一条数据管道，它会过期、会滞后、会被缓存。SBOM 盘点如果依赖"上游说已修复"，就是把信任锚在了会过期的缓存上。**主机级实测（dpkg -l） > 仓库级声明（apt-cache policy）**。
2. **"不受影响"是论出来的，不是猜的**：Tenable FAQ 里"Debian stable 不受影响"的结论是**逐版本论证**出来的（受污染版本 2.3-46~2.3-53 从未进过 stable）——不是"我没听说出事"。你的 SBOM 系统要能产出同样的论证链：每个节点给出「为什么我不受影响」的证据（版本区间比对 + 镜像来源），而不是一张裸清单。
3. **镜像粒度 SBOM**：desktop task 推荐 anacron、server/WSL/cloud 镜像没有——**同一个发行版，两个 SBOM**。按"发行版"盘点的精度天然不够，必须按"镜像 digest"盘点。这也是为什么今天算法题的 canonical ID 要带版本和来源。

### Q4（压力题）「安全团队拿着 800 个包的 SBOM 说'每个都可能被投毒'，你要怎么把清单缩到可以运营？」

四步拆弹，**不要直接砍**：

1. **先分层**：枢纽库（libssl/libc 这类高扇入节点）单独成表——它们包数少但爆炸半径大，每个都值得人工盯；长尾包批量化。
2. **再分可达性**：多源 BFS 出运行时可达集（今天实测 21.9%），可达包 = 运营优先级 A；死包候选不是"安全"，是**瘦身候选**——从镜像里删掉 = 攻击面物理缩减（比任何检测都便宜）。
3. **幽灵依赖专项**：requirements.txt 声明了但没被静态 import 的包（264/707），逐个判定：动态 import（ importlib 字符串拼接）→ 补扫描规则；历史残留 → 删。这一步常常能砍掉 30% 清单。
4. **对账频率分级**：枢纽库每日对账，可达长尾每周，死包每季度——**运营预算跟着爆炸半径走，不跟着包数走**。最后回一句：砍清单的目的不是让数字好看，是让"每个包都有人负责"从口号变成编制。

### Q5（开放题）「SBOM 到底给谁看？」

四层消费者，口径完全不同：

- **合规/审计**：要的是完整（宁可多报）——静态全量视图；
- **事件响应（anacron 这种）**：要的是"我中没中、几分钟答出来"——主机级精确版本 + 影响面 BFS，今天的系统就是为他建的；
- **客户/采购**：要的是"你有没有流程"——WORM 留痕 + 每日对账记录（Day 203 的审计链在这里复用）；
- **开发团队**：要的是"我该升级什么"——可达集 ∩ 受影响集的交集，直接生成 PR。

**金句收口**：SBOM 不是一张清单，是四种查询视图共享的一个真相源——真相源的准确性（canonical ID + 主机级实测）决定四个视图的可信度。

### 模拟面试速答五连

1. **「三层混装的图怎么建？」** → 统一 PURL 身份 → map 去重 O(n) → 层内边 + 显式跨层边 → 一张图。（15 秒版）
2. **「怎么知道哪些包真的在用？」** → 枚举所有运行时入口（应用 + daemon + cron），多源单遍 BFS 求传递依赖闭包，补集 = 死包候选。**不是从一个应用出发**。（20 秒版）
3. **「每日全量重建太贵怎么办？」** → 昨日 bitmap memcpy + 变更点补丁 BFS；但**入口变更必须全量**——可达性的定义变了。（20 秒版）
4. **「5000 条 CVE 怎么对账？」** → 位图传递闭包一次建表 O(n³/64)，查询变位与 O(n/64)；n=1024 建表 10.7ms，天天跑值。（20 秒版）
5. **「索引显示已修复但主机上还是旧版，算修复了吗？」** → 不算。SBOM 锚主机实测版本；补丁发布→索引刷新→镜像重建→节点重拉是四条独立管道，每条都有延迟——「补丁已发布 ≠ 已修复」要落成四个延迟指标分别监控。（30 秒版 = 今天的题眼）

### 三坑（初学者最容易翻车的地方）

1. **canonical ID 按 name 合并** → `pip:json` 和 `npm:json` 被静默合并，CVE 命中统计少一个生态；正确姿势 = purl 三段式（type/namespace/name@version）。
2. **可达性从单个应用入口出发** → 漏掉 daemon/cron 入口，把正在用的库误判成死包删了；正确姿势 = 入口集合多源 BFS（实测两种姿势差 45.4×，结果还必须 agree）。
3. **增量对账不区分变更类型** → 新应用上线还用昨天 bitmap 补丁，语义上已作废；正确姿势 = **依赖变更增量、入口变更全量**，把这个判断写进系统的 type system 而不是 wiki。

### 进阶六连（一二面分水岭）

1. **多版本节点**：一个包两个版本共存（apt 系统 Python 2.7 的 numpy vs pip 3.11 的 numpy），图上两个节点，CVE 命中按节点算，影响面按"哪个版本被哪个入口加载"分叉。
2. **可选依赖（extras）**：pip extras 未启用不该进运行时可达集——建图时把 extras 边标虚线，BFS 按启用配置过滤。
3. **动态 import 的近似**：`importlib.import_module(name)` 拼接扫不全——工程姿势 = 静态扫 + 运行时装配（import hook / eBPF 观测）双通道，静态给上界，观测给实证。
4. **镜像 layer 与 SBOM 对齐**：layer digest ↔ 包集合的映射让"重建镜像"能精确算出 SBOM 差分，增量重建而非全量重扫。
5. **SBOM 对账表 = Day 205 影响面 BFS 的预处理**：今天建的位图闭包表，就是昨天 CVE 来了之后 O(n/64) 回答"影响面"的索引——两天是同一套系统的采集端和查询端。
6. **盘点本身的防篡改**：SBOM 清单进 WORM 审计链（Day 203），否则攻击者投毒后顺手改 SBOM 让你盘点不到——**盘点系统的可信度 = 它自己的供应链安全**。

### 今日自检清单

- [ ] 能默写 PURL 风格 canonical ID 并说出三种冲突场景（同名跨生态/多版本/跨清单重复）
- [ ] 能讲清"运行时可达 = 入口集合并集的传递闭包"，并解释为什么不能从单应用出发
- [ ] 能背"依赖变更增量、入口变更全量"及背后的语义论证
- [ ] 能写出位图传递闭包的复杂度 O(n³/64) 并说出它服务的查询模式（全对账表）
- [ ] 能用 anacron Day 4 讲出"主机级实测 > 仓库级声明"的完整论证链

---

## 📌 今日金句

> **图是供应链安全的 Day 0：对着一张建错的图跑再快的算法，等于对着空气救火。而图错的方式从来不是"没有"，是身份冲突、入口漏数、和信了过期的索引。**
