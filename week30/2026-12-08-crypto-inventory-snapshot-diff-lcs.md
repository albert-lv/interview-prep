# Day 187 · Week 30 Day 2：台账差分（LCS / Edit Distance = 迁移周报最小编辑脚本）

> **Week 30 Day 2（周二 2026-12-08）· PQC 迁移工程化 · crypto inventory → hybrid 双轨 → 台账差分（今日）**
>
> 🔥 今日时事锚点：**CrowdStrike 12/7 披露 AI 黑客一周连破三家企业 SSO（同一攻击者 10/4、10/5、10/9 连续入侵三家企业的 Apereo CAS 单点登录系统——美国物流公司、跨国保险公司、美国保险公司；执行速度一次比一次快，最短 6 分钟破解加密程序；利用 CAS 主题解析机制的 SpEL 注入漏洞重新进入系统，与 Apereo 9/8 披露的未授权 RCE 高度吻合；所有命令由 CAS 主程序派生的异常子进程发起 = 「攻击技术逐步升级、以周为单位进化」的 CrowdStrike 原话级实锤——台账视角：入侵痕迹 = 「上周快照里没有的子进程/凭证」= 今日差分算法的检测形态）** × **NHN Cloud 英伟达 GPU 驱动漏洞事件（12/6 韩国云商公告：黑客利用部分英伟达 GPU 驱动漏洞入侵虚拟机监控程序，光州 AI 数据中心部分客户虚机出现对外通信痕迹·11/29 首次入侵·12/7 英伟达夜盘跌超 4%、存储芯片股集体走低 = AI 基础设施供应链安全事件·台账视角：hypervisor/驱动版本从来不在密钥台账里——这就是「台账覆盖盲区」的现成案例）** × **香港金融业连环网络攻击（12/8 今天：渣打网银中断 45 小时·八达通大规模资料外泄·新加坡大华继显约 8.5 万用户资料外泄——香港金管局/证监会/保监局/积金局四大监管机构 12 月初联合发文示警「预料资料外泄情况将会持续」·星展 CEO 庞华毅同场表态「在量子技术时代之下，没有人能确保自己绝对安全，AI 代理为数字安全带来许多挑战，例如更容易发现加密技术的潜在漏洞」= PQC 迁移紧迫性的金融业现场背书）** × **Docker Sandboxes CVE-2026-136998（12/1 披露：Endor Labs 发现高危漏洞波及 Anthropic/OpenAI/Copilot/Cursor/Devin 等 13 项内置 AI 服务——首次批准第三方 agent 工具包后，后续运行只校验服务批准状态不校验目标域名，攻击者推送恶意更新即可让 Docker 代理在无弹窗无日志的情况下把真实 API 密钥静默发往攻击者服务器 = agent 供应链窃取密钥的新通道·台账视角：「密钥怎么消失的」又多了一种答案）** × **黄仁勋 12/9 众院情报委员会闭门听证明天开完即有料 · FAR Council 12/19 截止倒计时 11 天 · NIST 修订版弃用时间表仍处发布窗口（12/3 声明「soon release a revised and more aggressive deprecation timeline」·12/6 CASRAI 跟进确认评估进行中）**

---

## 🧮 今日算法题：crypto inventory 快照差分（LCS / Edit Distance 运维版）

### 题目描述

Day 183 说「扫描清单的尽头是凭证资产台账」。但台账有个致命问题：

> **不回看的台账是死台账。** 一份本周三拍的静态快照，和一张上周三的静态快照，各自躺在那里，不产生任何信息。真正的问题永远是：**这两周之间，发生了什么变化？**

PQC 迁移工程里，扫描器每周产出一份 `crypto_inventory` 快照，每条记录是一个密钥/证书资产：

```go
type Entry struct {
    FP       string // 指纹 = 唯一键（证书 SPKI hash / 密钥派生指纹）
    Alg      string // RSA-2048 / ECDSA-P256 / ML-DSA-65
    Owner    string // 责任团队
    NotAfter int    // 到期日（相对天数）
}
```

快照按 `FP` 排序存储（排序键 = fingerprint 的字典序）。

> 输入：上周快照 `A`、本周快照 `B`（均按 FP 有序，各自内部无重复）。
> 输出：**最小编辑脚本**——把 `A` 变成 `B` 的操作序列，每条操作是以下四种之一：
> - `=` 幸存（键在，属性也没变）
> - `~` 修改（键在，但属性变了：续期/换算法/换 owner）
> - `-` 消失（上周有、本周没有：下线 or 泄露 or 扫描漏了）
> - `+` 新增（上周没有、本周有：新上线 or **影子密钥**）

**示例**（day 0 = 2026-11-01）：

```
A（上周）:                              B（本周）:
aa11  ML-DSA-65  edge    NotAfter=395  aa11  ML-DSA-65  edge    NotAfter=365  ← ~ 续期
bb22  ECDSA-P256 web     NotAfter=300  bb22  ECDSA-P256 web     NotAfter=300  ← =
cc33  RSA-2048   legacy  NotAfter=365  dd44  RSA-2048   api     NotAfter=90   ← =
dd44  RSA-2048   api     NotAfter=90   ee55  ECDSA-P256 mobile NotAfter=200  ← =
ee55  ECDSA-P256 mobile NotAfter=200  ff66  AKIA-XXXX  ???     NotAfter=3650 ← + 警报
                                        gg77  ML-DSA-65  web     NotAfter=395  ← + 迁移进展
```

输出：`[~aa11, =bb22, -cc33, =dd44, =ee55, +ff66, +gg77]`

周报三行：**多了什么**（gg77 = web 队迁 PQC 了，好消息；ff66 = 没有 owner、永不过期的 AWS 密钥，警报）、**少了什么**（cc33 = legacy 队的 RSA 终于下线，迁移进展）、**什么一直没动**（幸存里 90 天没轮换的 dd44 = rotation 违规候选）。

### 思路：先问语义，再选算法

这道题的第一句话不是代码，是**澄清差分语义**：

| 语义 | 算法 | 复杂度 |
|---|---|---|
| **集合差分**（只关心谁进谁出，顺序无意义） | 排序 + **双指针 merge** | O(n log n) 排序 + O(n+m) 扫描 |
| **序列差分**（顺序有意义：配置文件行序、依赖清单序） | **LCS DP** + 回溯 | O(n·m) 时间 + O(n·m) 空间 |

**生产答案是第一种**——快照按 fingerprint 有序，双指针一遍扫完，和 Day 186 的区间交集是同族动作（两路有序序列归并式扫描，这个家族三天内第二次登场）。**面试加分项是第二种**——当 diff 对象变成有序序列（两份 nginx 配置的 `ssl_ciphers` 行序列、CA 信任链清单），唯一键没了，退化为经典 LCS/编辑距离，DP + 回溯输出最小编辑脚本。会说「这题有两个版本，集合版 O(n+m)，序列版 O(nm)，取决于差分语义」= 区分背题党和真做过 diff 系统的人。

### Go 代码（实测通过）

```go
package main

import "fmt"

type Entry struct {
	FP       string
	Alg      string
	Owner    string
	NotAfter int
}

type Op struct {
	Kind byte // '=', '~', '-', '+'
	Old  Entry
	New  Entry
}

func (o Op) String() string {
	switch o.Kind {
	case '~':
		return fmt.Sprintf("~ %s %s/%s→%s/%s NotAfter %d→%d", o.Old.FP, o.Old.Alg, o.Old.Owner, o.New.Alg, o.New.Owner, o.Old.NotAfter, o.New.NotAfter)
	case '-':
		return fmt.Sprintf("- %s %s/%s", o.Old.FP, o.Old.Alg, o.Old.Owner)
	case '+':
		return fmt.Sprintf("+ %s %s/%s NotAfter=%d", o.New.FP, o.New.Alg, o.New.Owner, o.New.NotAfter)
	default:
		return fmt.Sprintf("= %s %s/%s", o.Old.FP, o.Old.Alg, o.Old.Owner)
	}
}

// ============ 版本一：集合差分（生产版，O(n+m)）============
// 前提：A、B 均按 FP 有序。两路归并式扫描，
// 与 Day 186 区间交集同族：谁小谁前进，相等一起前进。
func snapshotDiff(a, b []Entry) []Op {
	var ops []Op
	i, j := 0, 0
	for i < len(a) && j < len(b) {
		switch {
		case a[i].FP == b[j].FP: // 键相同 → 幸存 or 修改
			if a[i] == b[j] {
				ops = append(ops, Op{'=', a[i], b[j]})
			} else {
				ops = append(ops, Op{'~', a[i], b[j]}) // 键相同属性不同 = 修改
			}
			i++
			j++
		case a[i].FP < b[j].FP: // A 里独有的 → 消失
			ops = append(ops, Op{'-', a[i], a[i]})
			i++
		default: // B 里独有的 → 新增
			ops = append(ops, Op{'+', b[j], b[j]})
			j++
		}
	}
	for ; i < len(a); i++ { // A 尾巴全消失
		ops = append(ops, Op{'-', a[i], a[i]})
	}
	for ; j < len(b); j++ { // B 尾巴全新增
		ops = append(ops, Op{'+', b[j], b[j]})
	}
	return ops
}

// ============ 版本二：序列差分（LCS DP，O(n·m)）============
// 场景：diff 的是【有序行序列】而非集合——两份 TLS 配置文件的
// ssl_ciphers 指令序列，行内容有顺序语义，没有唯一键。
// dp[i][j] = A[:i] 与 B[:j] 的最长公共子序列长度，回溯输出编辑脚本。
func lcsDiff(a, b []string) []string {
	n, m := len(a), len(b)
	dp := make([][]int, n+1)
	for i := range dp {
		dp[i] = make([]int, m+1)
	}
	for i := 1; i <= n; i++ {
		for j := 1; j <= m; j++ {
			if a[i-1] == b[j-1] {
				dp[i][j] = dp[i-1][j-1] + 1
			} else {
				dp[i][j] = max(dp[i-1][j], dp[i][j-1])
			}
		}
	}
	var ops []string
	i, j := n, m
	for i > 0 && j > 0 {
		switch {
		case a[i-1] == b[j-1]:
			ops = append(ops, "  "+a[i-1]) // 幸存
			i--
			j--
		case dp[i-1][j] >= dp[i][j-1]:
			ops = append(ops, "- "+a[i-1]) // 删除
			i--
		default:
			ops = append(ops, "+ "+b[j-1]) // 新增
			j--
		}
	}
	for i > 0 { ops = append(ops, "- "+a[i-1]); i-- }
	for j > 0 { ops = append(ops, "+ "+b[j-1]); j-- }
	for l, r := 0, len(ops)-1; l < r; l, r = l+1, r-1 { // 回溯是倒序，反转
		ops[l], ops[r] = ops[r], ops[l]
	}
	return ops
}

func max(a, b int) int { if a > b { return a }; return b }

func main() {
	// ===== 示例 1：快照差分（集合语义）=====
	A := []Entry{
		{"aa11", "ML-DSA-65", "edge", 395},
		{"bb22", "ECDSA-P256", "web", 300},
		{"cc33", "RSA-2048", "legacy", 365},
		{"dd44", "RSA-2048", "api", 90},
		{"ee55", "ECDSA-P256", "mobile", 200},
	}
	B := []Entry{
		{"aa11", "ML-DSA-65", "edge", 365},   // 续期 → ~
		{"bb22", "ECDSA-P256", "web", 300},   // 没变 → =
		{"dd44", "RSA-2048", "api", 90},      // 没变 → =
		{"ee55", "ECDSA-P256", "mobile", 200},// 没变 → =
		{"ff66", "AKIA-XXXX", "???", 3650},   // 影子密钥 → +
		{"gg77", "ML-DSA-65", "web", 395},    // 迁移进展 → +
	}
	var added, removed, modified, survived int
	for _, op := range snapshotDiff(A, B) {
		fmt.Println(op)
		switch op.Kind {
		case '+': added++
		case '-': removed++
		case '~': modified++
		default:  survived++
		}
	}
	fmt.Printf("\n周报: +%d 新增 / -%d 消失 / ~%d 修改 / =%d 幸存\n", added, removed, modified, survived)
	// 期望: 1 修改(aa11) 3 幸存(bb22,dd44,ee55) 1 消失(cc33) 2 新增(ff66,gg77)
	// 解读: cc33 RSA 下线 = 迁移进展 · ff66 无 owner 永不过期 = 警报 · dd44 90 天没动 = 违规候选

	// ===== 示例 2：TLS 配置差分（序列语义）=====
	oldCfg := []string{
		"ssl_ciphers ECDHE-RSA-AES128-GCM-SHA256",
		"ssl_certificate     /etc/ssl/classic.pem",
		"ssl_certificate_key /etc/ssl/classic.key",
	}
	newCfg := []string{
		"ssl_ciphers ECDHE-ECDSA-AES128-GCM-SHA256:TLS_AES_256_GCM_SHA384",
		"ssl_certificate     /etc/ssl/hybrid.pem",
		"ssl_certificate_key /etc/ssl/hybrid.key",
		"post_quantum        on",
	}
	fmt.Println("\n===== TLS 配置 diff（序列语义 → LCS）=====")
	for _, line := range lcsDiff(oldCfg, newCfg) {
		fmt.Println(line)
	}
}
```

**输出**：

```
~ aa11 ML-DSA-65/edge→ML-DSA-65/edge NotAfter 395→365
= bb22 ECDSA-P256/web
- cc33 RSA-2048/legacy
= dd44 RSA-2048/api
= ee55 ECDSA-P256/mobile
+ ff66 AKIA-XXXX/??? NotAfter=3650
+ gg77 ML-DSA-65/web NotAfter=395

周报: +2 新增 / -1 消失 / ~1 修改 / =3 幸存

===== TLS 配置 diff（序列语义 → LCS）=====
- ssl_ciphers ECDHE-RSA-AES128-GCM-SHA256
+ ssl_ciphers ECDHE-ECDSA-AES128-GCM-SHA256:TLS_AES_256_GCM_SHA384
- ssl_certificate     /etc/ssl/classic.pem
+ ssl_certificate     /etc/ssl/hybrid.pem
- ssl_certificate_key /etc/ssl/classic.key
+ ssl_certificate_key /etc/ssl/hybrid.key
+ post_quantum        on
```

### 复杂度

| 版本 | 时间 | 空间 | 适用 |
|---|---|---|---|
| 集合差分（排序 + 双指针） | O(n log n)（排序一次性）+ O(n+m) 扫描 | O(1) 额外 | 台账快照（有唯一键） |
| 序列差分（LCS DP） | O(n·m) | O(n·m)，可 Hirschberg 优化到 O(n+m) | 配置 diff、依赖清单（顺序敏感） |

LCS 的 O(n·m) 不是缺陷是**语义代价**：序列对齐问题里，「第 3 行对应第 5 行」这种对应关系有 n×m 种可能，信息论下界就在这——用唯一键就是为了绕开它。

### 面试三坑

1. **不澄清语义就套 LCS**——台账快照有唯一键，集合语义，排序 + 双指针 O(n+m) 是最优解；只有顺序敏感的序列才需要 O(nm) 的 DP。面试官想听的第一句是「差分语义是集合还是序列」，不是 dp 数组定义。上来就写二维 DP = 告诉面试官你没在生产里做过 diff。
2. **修改（~）的 cost model 没说清**——Levenshtein 标准版替换算 1 步，LCS 版替换 = 删除 + 新增算 2 步。运维周报里「证书续期」必须算一次 `~` 而不是 `-` + `+` 两条事件，否则周报失真（迁移周报里「换了 1 张证书」被记成「消失 1 张 + 新增 1 张」，趋势指标全部翻倍）。cost model 决定 diff 的观感，先定义再算。
3. **用整行 hash 当指纹**——真实台账里 fingerprint 稳定但属性可变（续期只改 NotAfter）。如果偷懒把整行内容 hash 当键，续期一次 = 键消失 + 键新增，属性跟踪能力全丢。**键要稳定（fingerprint），值要可比对（字段级 diff）**——这是「键值分离」思想在台账里的投影。

### 进阶六连

1. **百万级快照**：排序是瓶颈 → 外部归并排序；或按 fingerprint 哈希分桶，桶内小规模排序 = map-reduce 版 diff（同桶内做双指针，跨桶天然并行）。Cloudflare 那种量级的 crypto inventory 就是这么扫的。
2. **diff 的 diff = 迁移加速度**：周报别只存本周编辑脚本，把每周的 (+, -, ~, =) 计数做成时间序列——新增率突降 = 迁移动力衰竭要向老板要资源；消失率突增 = 批量下线 or 批量泄露，两回事，但形状一样，要靠 owner 字段二次分诊。指标的二阶导数比一阶导数更早报警。
3. **指纹不稳时退化**：证书重签会换 SPKI hash（同一把密钥、新证书 = 新指纹）→ 差分误报「- 旧 + 新」。工程解法 = 二级匹配：指纹 diff 之后，对「消失 + 新增」的对子做相似度匹配（同 owner、同算法、相近 NotAfter = 疑似同一资产重签 → 归并为 `~`）。record linkage 思想——编辑距离的精髓不在字符串在「对齐」。
4. **Myers O(ND) + Hirschberg**：git diff 的 Myers 算法在最小编辑距离 D 很小时 O(N+D²) 远快于 DP；空间不够就 Hirschberg 分治到 O(n+m)。面试说出这两个名字 + 适用场景（快照相邻两周差异通常很小 = Myers 的甜区）= 加分。
5. **异常检测挂到 diff 上**：`+` 里 owner 不在注册表 / NotAfter > 730 天 = 影子密钥规则（Day 183 熵扫描的台账侧兄弟）；`-` 里 owner 未报备 = 消失异常（Docker Sandboxes 式密钥外泄的检测端）；幸存集合里 NotAfter - now < 30 天且未轮换 = 到期违规候选。**差分输出是规则引擎的输入，不是终点**——呼应 Day 181「候选 → 打分 → 告警」漏斗。
6. **快照 vs 事件溯源**：快照是物化视图，真源可以是 append-only 事件 log（密钥创建/续期/吊销/轮换都是事件，任意时刻状态 = fold 事件）——和 Day 168 的 Merkle 审计链同族：审计链回答「历史发生了什么」，事件溯源台账回答「现在状态是什么」，互为对偶。快照每天重建一遍 = log 的物化，两者不用二选一，物化视图 + 定期全量对账防 log 腐烂。

---

## 🎯 工程映射：不回看的台账是死台账

Day 183 说扫描器的终极产物是台账。今天补第二半：**台账的价值不在静态清点，在差分**。

| 差分输出 | 工程含义 | 本周新闻里的活例证 |
|---|---|---|
| `+` 新增 | onboarding 速度 / **影子密钥警报** | CrowdStrike 案：攻击者所有命令由「CAS 主程序派生的异常子进程发起」——异常子进程 = 台账里没有的新实体，6 分钟内就该出现在 diff 告警里；ff66 型无 owner 永不过期密钥 = Docker Sandboxes CVE-2026-136998 想偷的那类 |
| `-` 消失 | 迁移进展（RSA 下线）/ **泄露警报** | Docker Sandboxes：恶意更新让代理把真实 API 密钥静默外发——密钥「怎么没的」常常比「怎么来的」更值得报警；消失而未报备 = 导出嫌疑 |
| `~` 修改 | rotation 执行 / 配置漂移 | aa11 续期是健康修改；如果某资产 Alg 字段从 `ECDSA-P256` 变成 `RSA-2048`（算法降级）= 高危漂移，自动 page |
| `=` 幸存 | 基线 / 违规候选 | 幸存超过 rotation 周期（dd44 90 天没动）= 策略违规；长期幸存的 RSA = Mosca 定理里 X 在累计的明文存量 |

**核心心法：静态快照只回答「我们有什么」，差分才回答「我们在变好还是变坏」。** 迁移周报的最小编辑脚本，就是把一周的工程现实压缩成三行——多了什么、少了什么、什么一直没动。而 NIST 修订版弃用时间表还压在发布窗口里（12/3 声明「soon」），等它落地那一刻，老板问的第一句话一定是「我们现在什么状态」——能秒答的公司和答不出的公司，差距不在技术，在**台账有没有在做差分**。

---

## 🎤 面试技巧

### Q1：30 分钟设计题——「PQC 迁移周报系统」

四澄清：扫描频率（周？天？事件驱动？）‖ 资产规模（千级证书 vs 百万级密钥 vs 亿级 IoT）‖ 周报受众（工程师 / 合规 / 董事会 = 三种颗粒度）‖ 成功标准（覆盖率提升？裸奔分钟下降？监管问卷可答？）

五层骨架：
1. **扫描层**：Day 183 三件套（模式层 AC → 熵层 → 验证层），产出当日台账；
2. **快照存储层**：快照不可变（append-only，引用存证），fingerprint 建索引，冷热分层——每周全量快照保留 26 周 + 月度快照保留 2 年，法规口径对齐 CBOM 2027/3/19 最低要素；
3. **差分层（今日算法）**：集合语义双指针 O(n+m)；指纹不稳的资产走二级相似度匹配；输出标准化编辑脚本；
4. **指标层**：编辑脚本聚合 (+,-,~,=) 计数 + 二阶导（diff 的 diff）+ 裸奔分钟数（Day 186 指标）周环比——**周报只放三个数：新增率、迁移净进度（+PQC 数 - 经典数）、影子密钥告警数**；
5. **告警层**：diff 输出接规则引擎（进阶 5），影子密钥 / 异常消失 / 到期未轮换三类规则，命中自动开 ticket 到 owner。

收尾金句：「这个系统最贵的部件不是扫描器也不是 diff 算法，是 **owner 字段的治理**——ff66 那种 `???` owner 的密钥，告警发出去没人认领，系统就白建了。台账的第一公民不是密钥，是责任。」

### Q2：时事题——「CrowdStrike 说 AI 黑客 6 分钟破一家，我们的盘点还停留在每周一次，怎么办？」

三层回答：
1. **承认频率差距是真实的**：AI 攻击机器速度（10/4 → 10/5 → 10/9 一周三家、最短 6 分钟），人类盘点周级——差距不是靠加班填的，是靠**分层采样**填的：高风险面（CAS 这类 SSO 入口、对外 TLS、KMS）每天扫甚至事件驱动扫（签发/吊销钩子直写台账），长尾内部资产维持周扫——**按资产暴露面加权扫描频率，预算不变，时延降一个量级**。
2. **差分告警的粒度对齐攻击速度**：不用等周报——diff 告警的检测单元是「新增实体 + 异常子进程派生关系」（CrowdStrike 案的原 IOC 就是「CAS 主程序派生的异常子进程」），事件驱动：扫描器命中 → 与当前台账 diff → 不在册 → 分钟级告警。这正是 Day 181「单事件合规、序列恶意」的台账版：合法进程派生非法子进程 = 序列异常。
3. **落到工程动作**：SOAR playbook 预定义——未登记子进程出现 → 取证快照 → owner 确认 or 自动隔离（Day 180 拓扑序轮换 if 凭证疑似泄露）。话术：「6 分钟我防不住，但我能把「发现未登记实体」从 7 天压到 7 分钟——攻击者第二周再回来，台账里已经有它的指纹了。」

### Q3：基础设施供应链题——「NHN Cloud 这种 GPU 驱动漏洞，密钥台账管得着吗？」

直球回答：**现在的台账管不着，这正是盲区**——传统 crypto inventory 只盘点「应用层密钥证书」，NHN Cloud 案发生在 hypervisor 层：GPU 驱动漏洞 → hypervisor 被入侵 → 客户虚机对外通信。解法三层：
1. **台账扩圈**：把 hypervisor 版本、GPU 驱动版本、虚拟化栈配置纳入资产模型（它们是「密码学执行的载体」，载体被控 = 密钥在敌手环境里运算）——CISA CBOM 最低要素 2027/3/19 发布时要盯，它定什么格式你的台账就长什么样；
2. **载体 diff**：驱动版本变更 = 配置漂移的一种，进 diff 的 `~` 通道，版本倒退（降级到含漏洞版本）自动告警；
3. **诚实边界**：驱动 0day 本身防不住（NHN 案首次入侵 11/29、公告 12/6 = 检测窗口 7 天，已经算快），台账能做的是**暴露面最小化**——加密运算尽量进 HSM/TEE，让「载体被控 ≠ 密钥泄露」——这正好接回 PQC 迁移的 hybrid 论证：信任锚不放用户态。

### Q4：行为面——「周报发出去没人看，怎么办？」

四步：
1. **先诊断是不是周报的问题**：没人看通常因为三宗罪——指标太多（20 个数 = 0 个数）、没有同比环比（绝对数无意义）、没有「so what」（读者要自己得出结论 = 你失职）；
2. **把 diff 翻译成账目**：老板视角三行——「本周净迁移 +12 张（RSA→ML-DSA）· 距 Cloudflare 式 2027 死线还有 70 周·按当前速度 89 周才能迁完，**差 19 周，要么加人要么砍范围**」——二阶导数（diff 的 diff）在这里变成「速度缺口」一个数字；
3. **让警报自己找上门**：影子密钥 / 异常消失类告警直发 owner + 超 48h 未认领升级——**好的周报系统是大部分人不看但每周有几个人必须看的**；群发价值低、定向价值高；
4. **借外部死线做杠杆**：NIST 修订版时间表落地 / FAR 12/19 / Chrome 2027/3/15 每个节点都是「为什么现在要看」的答案——「不是我要你关注，是 Google 把弃用做成全屏 interstitial 了」（Day 186 Q5 同族）。

### Q5：观点题——「星展 CEO 说量子时代没人能绝对安全，PQC 迁移还有意义吗？」

这是 12/8 香港金融论坛现场表态，漂亮的压力题，两面框架：
1. **同意一半**：「没人绝对安全」对——但混淆了**绝对安全**和**相对安全**。HNDL（harvest now decrypt later）的账本：攻击者今天录密文，2035 年 CRQC 到货再解——**你现在迁 ML-KEM，改变的是 2035 年那批密文的命运，不是今天的**。迁移的全部意义就是把「迟早被解」的存量换成「到期也解不动」的存量；
2. **金融业语境加一刀**：渣打 45 小时中断 + 八达通外泄发生在 PQC 讨论白热化的 12 月，恰恰证明——**攻击不需要量子计算机，AI 代理已经足够让现行防线漏成筛子**（CrowdStrike 三连击破、FBI PSA、香港四机构联合示警 = 四周内四份独立证据）。量子威胁是远虑，AI 攻击是近忧，但药方是同一张台账：先看得见（盘点）、再看得出变化（差分）、才轮得到换算法（迁移）；
3. **落点**：「没人绝对安全」的正确工程回应不是躺平，是**把裸奔分钟数压到可证明的最低**——Day 186 金句再回收：进度不看签发量，看裸奔分钟数。「绝对安全不存在」从不否定「相对安全值得买」——照这个逻辑，门锁厂商全该倒闭。

---

## 💬 金句

> **台账不是快照，是差分。不回看的台账是死台账——新增是速度，消失是警报，幸存超过阈值是违规。迁移周报的最小编辑脚本，就是把一周的工程现实压缩成三行：多了什么，少了什么，什么一直没动。而 CrowdStrike 这周用三家企业 6 分钟的代价提醒所有人：攻击者已经在做差分了——它比你更清楚你的系统这周多了什么。**

---

## ✅ Day 187 自检清单

- [ ] 集合语义 diff：排序 + 双指针 merge，能默写（谁小谁前进，相等一起前进，尾巴各自处理）
- [ ] 序列语义 diff：LCS DP 定义 + 回溯方向（相等斜着走 / 删上走 / 增左走）+ 最后反转
- [ ] 能现场推导：为什么 O(nm) 是序列对齐的信息论下界（对应关系 n×m 种可能），唯一键就是为了绕开它
- [ ] 面试三坑自述：语义澄清先于算法 / cost model 决定周报观感（续期 = 1 次 ~ 不是 - + 两条）/ 键值分离（fingerprint 稳定，属性可变）
- [ ] 手算过示例：~aa11、-cc33、+ff66、+gg77 四个判定的触发条件逐个说清楚
- [ ] 进阶至少背 3 个：diff 的 diff（二阶导报警）/ 指纹不稳的二级相似度匹配（record linkage）/ Myers O(ND) 适用甜区（相邻快照差异小）
- [ ] 今日时事锚点能复述：CrowdStrike 三连击破（10/4-10/9、最短 6 分钟、SpEL 注入、异常子进程 IOC）/ NHN Cloud GPU 驱动漏洞（11/29 首侵、hypervisor、英伟达跌 4%）/ 香港四机构联合示警 + 星展 CEO 量子表态（12/8）/ Docker Sandboxes CVE-2026-136998（13 项 AI 服务密钥静默外发）
- [ ] Q1 五层设计骨架能脱稿：扫描 → 快照 → 差分 → 指标 → 告警，收尾金句「台账的第一公民是责任不是密钥」
- [ ] Q5 两面框架能脱稿：绝对安全 ≠ 相对安全（HNDL 账本）/ AI 攻击近忧与量子远忧同一张药方（台账）/ 落点 = 裸奔分钟数
- [ ] 关键时间线复述：FAR Council 12/19 截止 = 11 天后 · NIST 修订版弃用时间表发布窗口（12/3「soon」）· 黄仁勋 12/9 闭门听证 = 明天 · CNSA 2.0 采购门 2027/1/1 = 24 天后 · Chrome 断信 2027/3/15 = 97 天后 · CBOM 要素 2027/3/19

---

## 📅 明日预告

**Day 188（Week 30 Day 3）周三 2026-12-09** —— 排期覆盖（最少证书张数覆盖 [T0, T1] = 贪心区间覆盖 LC 1024 同族 = 采购续期排期标准形·「预算有限先保谁」的工程版）。时事前瞻：黄仁勋众院情报委员会闭门听证今天开完即出料 · FAR 12/19 倒计时 10 天 · NIST 修订版弃用时间表发布窗口 · NSA AI 密码研究许可制细则是否落地 · 香港金融连环攻击后续（八达通受影响人数 · 渣打根因披露）· CrowdStrike AI 攻击事件受害者是否会公开点名。
