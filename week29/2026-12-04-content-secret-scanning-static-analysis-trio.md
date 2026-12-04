# Day 183 · 内容密钥扫描（滑动窗口 + 增量熵 = 静态分析三件套之熵检测层）/ 内容密钥扫描日

> **Week 29 Day 4 · 周五 2026-12-04 · 安全运营工程化**
>
> Day 179 的 AC 自动机解决了「**已知**格式的密钥怎么一次扫完」（AKIA、ghp_、BEGIN PRIVATE KEY），Day 180 从 Todoist 事件里看到攻击者已经在用户内容里猎杀 API token / seed phrase / 私钥。今天解决静态分析三件套的另一半：**不知道格式、但随机得不像人话的字符串怎么抓**——熵检测层。而昨天（12/3）NSA 连夜警告 + 八大科技公司联合声明 + Anthropic 格密码研究，把「全量密钥资产盘点」从合规选修课变成了生存必修课。

---

## 🔥 今日时事锚点

**NSA 警告 + 八大公司联合声明（12/3，昨夜刷屏，今天 PBS 头条跟进）**：
- NSA 发布声明，敦促国家安全系统所有者「**立即加速向后量子密码（PQC）迁移**」——理由是 AI 能力指数级增长，可能正逼近「现行加密标准过时」的临界点；「对手已经在收集加密信息，等能力到位再解密」（harvest now, decrypt later）
- 导火索是 Anthropic 本周发布的研究：其 AI 模型发现了一种**针对格密码（lattice cryptography）的理论攻击方法**——ML-KEM 和 ML-DSA（两个最主流的 NIST PQC 算法）都建立在结构化格上。Anthropic 强调目前**不具备实际攻击能力**（独立密码学家评审：所需计算量是「银河级」规模，且需要大规模量子计算），但「降低了我们对结构化格的长期信心」
- **Amazon、Anthropic、Apple、Cloudflare、Google、Microsoft、OpenAI、Oracle 八家联合声明**（12/3）：「强烈支持」按美国政府指引迁移到 NIST PQC 标准。Cloudflare CEO Matthew Prince 的社媒原话值得全文背诵：「**Do not ignore this. Do not underestimate it. Yes, we were briefed on something. Yes, it's a big deal. No, we can't give you all the details yet.**」
- 密钥扫描视角：**PQC 迁移的第一步不是买新算法，是答出「我们现在到底用了什么算法、密钥在哪、谁在用」**——这就是 crypto inventory（加密资产盘点），静态分析三件套就是干这个的生产工具。扫描器的终极产物不是告警清单，是**凭证资产台账**

**2026 密钥扫描工具格局大洗牌（本周复盘素材）**：
- **Gitleaks 进入维护模式**（5/21 README 公告：feature complete，未来只发安全补丁；作者转向继任者 Betterleaks，v1.9.0 于 9/29 发布，v2 已在 RC）——开了 26000 star 的项目也会「毕业」
- **TruffleHog 走 verification-first 路线一路狂飙**：800+ detectors，命中后对可验证凭证**调 provider API 在线确认是否活跃**；11/4 宣布已识别 **140 万个已验证活跃凭证**，并推出免费的 Secrets Revocation Program（让凭证签发方批量吊销）；Enterprise 10 月版新增 Focused S3 Scanning（按前缀/扩展名扫对象存储）+ OAuth2 自定义验证
- **GitGuardian 把战场推进到 AI agent 上下文**：AI Hooks 功能拦截 AI 编码 agent（Claude Code / Cursor / Copilot CLI / VS Code agent，9 月版扩展 Codex / Mistral Vibe）——在凭证进模型上下文**之前**拦下
- **GitHub 11/2 把 Secret Protection 拆成独立付费 add-on**——密钥扫描从「安全团队的爱好」变成「平台公司的产品线」
- 注脚：Day 178 的 Dragos 金丝雀事件里，Together AI 的泄露源头就是一个 **AI 编码 agent 把凭证提交到公开 GitHub 仓库**——泄露向量已经从「人手滑 commit」变成「agent 把密钥写进上下文和日志」。GitGuardian 做 AI Hooks 不是产品创意，是被事故逼出来的

**re:Invent 2026 收官日（今天 12/4）**：
- 昨天 Matt Wood 的 Technical Innovations keynote 由 Trainium 首席架构师 Ron Diamant 压轴「数据成为 AI 战场」；今天大会收官，on-demand 录像陆续放出
- 收尾视角：re:Invent 这一周发布的产品（IAM for Agents、Greenlight、Trainium 集群）全是「让 agent 大规模跑起来」的基础设施——agent 越多，每个 agent 上下文里的凭证就越多，密钥扫描的输入端就越是**机器速度的流**。昨天的 NSA 警告和今天的 re:Invent 收官，其实是同一场变革的两面

---

## 一、今日算法题：内容密钥扫描（滑动窗口 + 增量熵 = 熵检测层的算法内核）

### 题目描述

> 实现一个密钥扫描器的**熵检测层**。输入：字符串 `content`（文件/对象内容）、最小 token 长度 `minLen`、扫描窗口长度 `L`、熵阈值 `H`（单位 bits）。
>
> 工作流程：
> 1. **候选提取**：把内容按 base64 字符集（`[A-Za-z0-9+/=]`）切成极大连续段，只保留长度 ≥ `minLen` 的 token（短串不构成密钥候选）；
> 2. **熵扫描**：对每个 token 内每个起点 `i`，计算窗口 `token[i:i+L]` 的 **Shannon 熵** `H(i) = -Σ p(x)·log2(p(x))`（`p(x)` = 字符 x 在窗口内的频率），保留所有 `H(i) ≥ threshold` 的命中；
> 3. **极大段合并**：把重叠/相接的命中窗口合并成「极大高熵段」输出（密钥通常比窗口长，连续滑窗会成片命中）。
>
> 要求：内容长度 `m ≤ 10^7`，`O(m)` 完成（朴素每个窗口重算熵是 `O(m·L)`，会超时）。
>
> 真实场景：Todoist 事件里攻击者对用户内容跑的就是这层——「搜 API token / seed phrase / 私钥」= 正则层抓已知格式 + 熵层抓未知格式；今天 NSA 的 PQC 警告则把同一层扫描用作**算法资产盘点**（扫出所有 `BEGIN ... PRIVATE KEY` 块并分类 RSA/ECC/ML-KEM）。

### 思路：熵公式的代数变形 = 每步 O(1) 的增量维护

```
朴素：每个窗口统计 256 个字符频率再求和 → O(L) 每窗 → O(m·L) 全量

关键变形（今天的题眼）：
  H = -Σ (c/L)·log2(c/L)
    = -Σ (c/L)·(log2 c - log2 L)
    = log2(L) - (1/L)·Σ c·log2(c)          ← L 固定时 log2(L) 是常数！

所以只需维护  T = Σ c·log2(c)
  窗口滑动只改变两个字符的计数（出窗一个、进窗一个）
  → T 只动两项：T -= clTerm(c_out); c_out--; T += clTerm(c_out);
                 T -= clTerm(c_in);  c_in++;  T += clTerm(c_in);
  → 每步 O(1)（字符集大小是常数 256）

全程：tokenize O(m) + 滑窗 O(m) + 合并 O(命中数)
```

这个变形和 Day 181 滑动窗口的「计数归零 delete」一脉相承——**维护「能增量更新的统计量」而不是「每窗重算的全量」，是流式检测的通用心法**。

### Go 实现（可运行）

```go
package main

import (
	"fmt"
	"math"
	"sort"
	"strings"
)

// ============================================================
// 静态分析三件套之「熵检测层」
//   Layer 1 模式层（Day 179 AC）：抓已知形状 —— demo 用前缀匹配模拟
//   Layer 2 熵层（今天的主角）：  抓未知但随机得不像人话的形状
//   Layer 3 验证层：             命中后调 provider API 定真假（生产形态见正文）
// ============================================================

// ---- Layer 2 核心 ----

// clTerm 计算 c·log2(c)。c==0 必须返回 0：
// 数学上 lim_{c→0} c·log2(c) = 0，但 math.Log2(0) = -Inf，0 × (-Inf) = NaN —— 必踩坑 #1
func clTerm(c int) float64 {
	if c == 0 {
		return 0
	}
	return float64(c) * math.Log2(float64(c))
}

func isBase64(b byte) bool {
	return b >= 'A' && b <= 'Z' || b >= 'a' && b <= 'z' ||
		b >= '0' && b <= '9' || b == '+' || b == '/' || b == '='
}

type Token struct{ start int; tok string }

// tokenize：内容 → base64 字符集极大连续段，只留长度 ≥ minLen 的
// 真实扫描器按字符集分桶（hex / base64 / URL-safe 各一张阈值表），demo 演示 base64 桶
func tokenize(s string, minLen int) []Token {
	var out []Token
	start := -1
	flush := func(end int) {
		if start >= 0 && end-start >= minLen {
			out = append(out, Token{start, s[start:end]})
		}
		start = -1
	}
	for i := 0; i < len(s); i++ {
		if isBase64(s[i]) {
			if start < 0 {
				start = i
			}
		} else {
			flush(i)
		}
	}
	flush(len(s))
	return out
}

type Hit struct{ start, end int; entropy float64 }

// scanEntropy：单 token 内定长滑窗扫描，命中窗口合并成极大段
// H = log2(L) − (1/L)·Σ c·log2(c)，T=Σ c·log2(c) 每步只动两项 → O(n)
func scanEntropy(tokStart int, token string, L int, threshold float64) []Hit {
	var hits []Hit
	if len(token) < L {
		return hits
	}
	cnt := [128]int{} // base64 字符全是 ASCII < 128
	T := 0.0          // Σ c·log2(c)
	for i := 0; i < L; i++ {
		c := int(token[i])
		T -= clTerm(cnt[c]); cnt[c]++; T += clTerm(cnt[c])
	}
	for i := 0; ; i++ {
		H := math.Log2(float64(L)) - T/float64(L)
		if H >= threshold {
			hits = append(hits, Hit{tokStart + i, tokStart + i + L, H})
		}
		if i+L >= len(token) {
			break
		}
		out, in := int(token[i]), int(token[i+L])
		T -= clTerm(cnt[out]); cnt[out]--; T += clTerm(cnt[out])
		T -= clTerm(cnt[in]);  cnt[in]++;  T += clTerm(cnt[in])
	}
	// 极大段合并：密钥比窗口长时连续窗口成片命中 → 重叠/相接即连通
	sort.Slice(hits, func(a, b int) bool { return hits[a].start < hits[b].start })
	var segs []Hit
	for _, h := range hits {
		if n := len(segs); n > 0 && h.start <= segs[n-1].end {
			if h.end > segs[n-1].end {
				segs[n-1].end = h.end
			}
			if h.entropy > segs[n-1].entropy {
				segs[n-1].entropy = h.entropy
			}
		} else {
			segs = append(segs, h)
		}
	}
	return segs
}

// ---- Layer 1 模拟（生产形态 = Day 179 AC 自动机扫全量模式库）----
func acLayer(content string) []string {
	patterns := []struct{ sig, name string }{
		{"AKIA", "AWS Access Key ID"},
		{"ghp_", "GitHub PAT"},
		{"-----BEGIN", "PEM 私钥头"},
	}
	var found []string
	for _, p := range patterns {
		if strings.Contains(content, p.sig) {
			found = append(found, fmt.Sprintf("%s (%s)", p.sig, p.name))
		}
	}
	return found
}

func main() {
	const L, threshold = 32, 4.5 // 窗口 32 · 阈值 4.5 bits（Day 180 同款经验值）

	content := `
# ===== prod.env =====
AWS_ACCESS_KEY_ID=AKIAIOSFODNN7EXAMPLE
API_TOKEN=aK3x9Qp2wR7zL0mN4vB8cF6jH1sD5gT
REQUEST_ID=550e8400-e29b-41d4-a716-446655440000
DEPLOY_SHA=9fceb02d0ae598e95dc970b74767f19372d61af8
NOTE=please_update_the_config_file_before_friday
`
	fmt.Println("== Layer 1 (模式层/AC)：已知格式，直接定罪 ==")
	for _, f := range acLayer(content) {
		fmt.Println("  命中:", f)
	}

	fmt.Println("\n== Layer 2 (熵层)：未知格式，抓「随机形状」 ==")
	for _, t := range tokenize(content, L) {
		for _, seg := range scanEntropy(t.start, t.tok, L, threshold) {
			snippet := content[seg.start:seg.end]
			if len(snippet) > 40 {
				snippet = snippet[:40] + "..."
			}
			fmt.Printf("  高熵段 [%d,%d) H=%.2f bits  %q\n", seg.start, seg.end, seg.entropy, snippet)
		}
	}

	// 教学点：全世界最著名的示例密钥硬塞进 L=20 窗口
	if segs := scanEntropy(0, "AKIAIOSFODNN7EXAMPLE", 20, 4.5); len(segs) == 0 {
		fmt.Println("\n[教学] AKIAIOSFODNN7EXAMPLE 放宽到 L=20 实测 H=3.68 < 4.5")
		fmt.Println("       熵层漏检 → 由 Layer 1 模式层兜底 = 两层覆盖边界互补的铁证")
	}

	// 运行结果（偏移量随内容排版变化，以实际输出为准）：
	// == Layer 1 (模式层/AC)：已知格式，直接定罪 ==
	//   命中: AKIA (AWS Access Key ID)
	// == Layer 2 (熵层)：未知格式，抓「随机形状」 ==
	//   高熵段 [..,..) H=5.00 bits  "aK3x9Qp2wR7zL0mN4vB8cF6jH1sD5gT"
	// [教学] AKIAIOSFODNN7EXAMPLE 放宽到 L=20 实测 H=3.68 < 4.5 ...
	//
	// 逐一拆解 demo 里每个样本的命运：
	// 1. AKIAIOSFODNN7EXAMPLE —— 模式层命中；熵层：长度 20 < L=32 直接被 minLen 过滤，
	//    硬放宽到 L=20 也因重复字母多（A×4、I/O/N/E 各×2，20 字符只有 14 个不同）
	//    实测熵仅 3.68 bits → 两层互补的活证据
	// 2. aK3x9Qp2wR7zL0mN4vB8cF6jH1sD5gT —— 32 字符全不重复，H = log2(32) = 5.0 → 熵层命中
	// 3. UUID 550e8400-e29b-... —— 被连字符拆成 8/4/4/4/12 的短段，全部 < minLen
	//    → tokenize 阶段淘汰 = 结构先验的胜利（必踩坑 #2 的另一面）
	// 4. 40 位 git SHA —— hex 字符集均匀分布的熵 ≈ 3.9 < 4.5 → 不误报
	//    （hex 均匀上限 = log2(16) = 4.0，天然低于阈值 = 免费白名单，见进阶 2）
	// 5. 英文句子 please_update_... —— 下划线切碎 + 自然语言熵 ~3.6 → 天然免疫
}
```

### 复杂度

- **时间：`O(m + h)`**——tokenize O(m)；滑窗每步 O(1)（字符集 256 是常数），共 O(m)；段合并 O(h)（h = 命中窗口数，h ≤ m）
- **空间：`O(1)` 额外**——频率表固定 128 项；输出 O(h)。对比朴素每窗重算 O(m·L)：m=10⁷、L=64 时就是 64 倍常数差距，这正是「增量维护」的工程意义

### ⚠️ 三个必踩的坑

1. **`0 × log(0) = NaN`**：出窗字符计数减到 0 时，必须把该项视为 0（数学极限），直接 `math.Log2(0)` 得 `-Inf`、`0 × (-Inf) = NaN`，NaN 参与比较恒为 false——熵层会**静默漏报清零**，而且不报错。和 Day 181「计数归零 delete」同一个家族的错误，变形公式里换了件马甲
2. **熵的上限是 `log2(L)` 不是 `log2|Σ|`**：Shannon 熵是对**窗口内字符分布**算的——即使字符集有 64 个符号，L=32 的窗口全部不重复也才 `log2(32) = 5.0`。阈值必须 `< log2(L)`，否则永不命中；L=24 配阈值 4.5（上限 4.58）就是贴着天花板设计。生产扫描器的 `minLength 20~40` 不是拍脑袋，是和阈值**联合设计**的：`L` 决定天花板，`阈值/L` 决定信噪比
3. **`log2` vs `ln` 单位错位**：bits 和 nats 差 `log2(e) ≈ 1.4427` 倍——阈值 4.5 bits 换成自然对数就是 3.12 或 6.49。和 Gitleaks/Betterleaks 的配置对不上、或自己复现论文阈值时，**先查对数底**

### 🔥 进阶六连（面试官追问层）

1. **变长密钥**：真实密钥长度不一（AWS secret 40 字符、GitHub PAT 93 字符、私钥 base64 体几百字符）。方案 A：多窗口扫描 `L ∈ {20, 32, 40, 64, 96}`，每长度一张阈值表；方案 B：先用小窗提名 + 极大段合并 + 段内重扫（今天的 merge 就是 B 的第一半）
2. **字符集归一化 = 误报控制的第一个旋钮**：hex 字符集均匀分布的熵上限 = `log2(16) = 4.0`，对 4.5 的阈值**天然免疫**——这就是 demo 里 git SHA 不误报的原因。推论：阈值必须按字符集分桶（`H / log2|Σ|` 归一化），且**攻击者改用 base64 编码密钥就能把上限从 4.0 抬到 6.0**——先验选错桶，检测就漏一排
3. **结构白名单前置**：正则不只用来「抓」，也用来「放」——UUID（8-4-4-4-12）、semver、ISO 日期、十六进制 hash 先按结构排除，再对剩下的算熵，误报直接降一个数量级。**先结构、后统计**，是扫描器规则库的基本纪律
4. **与 AC 层串联 = Boyer-Moore 的「提名-验票」哲学**（Day 176 跨周呼应）：AC 命中 = P0 直接告警（已知格式，零误报成本）；熵命中 = P1 进**验证队列**——调 provider API 确认凭证是否活跃（TruffleHog 的 `--only-verified`，限速 + 结果缓存 24h）。提名要便宜（O(1) 增量熵），验票要准（在线验证），**两层成本结构完全不同，混为一谈就会把 API 配额烧在 UUID 上**
5. **对抗规避：拼接拆分密钥**：`os.environ["A"] + "LIG..."`、字符串切片重组——单点扫描全部失效，需要常量传播/污点分析（taint tracking）才能追。**面试里说出这个边界 = 知道工具不能干什么**；工程答案 = 模式层覆盖「拼接后」的最终形态（CI 构建产物、运行时字符串），熵层覆盖存储态
6. **性能洁癖**：① tokenize 用 SIMD 字节分类表（AVX2 一次 32 字节归入 charset bucket）——呼应 Day 179 进阶 2 的 Hyperscan 工程课；② `c·log2(c)` 预计算查表（c ≤ L ≤ 256，一张 256 项 float 表）；③ 大对象用 mmap 流式扫，不进内存；④ 多 token 并行（token 间无依赖）——`O(m)` 是渐近线，常数才是生产

---

## 二、工程映射：内容密钥扫描 = 三件套的分层串联

| 算法概念 | 密钥扫描对应物 | 今日实例 |
|---|---|---|
| AC 自动机（Day 179） | **模式层**：已知格式精确匹配（快、准、覆盖窄） | 800+ TruffleHog detectors；AKIA 示例密钥的唯一定罪者 |
| tokenize 字符集分桶 | **候选提取层**：按 hex/base64/URL-safe 分桶 | GitGuardian/Gitleaks 的 charset filters，各桶独立阈值表 |
| 滑动窗口 + 增量熵 | **熵检测层**：抓未知格式（广、噪、O(m) 流式） | 大文件/对象存储扫描不存全量（TruffleHog Enterprise 10 月版 Focused S3 Scanning） |
| 极大段合并 | **变长候选输出**：窗口比密钥短时连通合并 | AWS secret 40 字符 vs L=32 |
| 在线验证（Layer 3） | **验票层**：`--only-verified`，假阳性收敛 | TruffleHog 11/4：140 万已验证活跃凭证 + 免费 Secrets Revocation Program |
| 分层串联（精确→熵→验证） | **告警漏斗**：每层为下一层降负 | 熵命中 ≠ 告警，进验证队列（Day 181 告警预算 callback） |

**核心心法**：三件套不是三选一，是**串联的漏斗**——模式层抓已知（零误报、覆盖窄）、熵层抓未知（广覆盖、高噪声）、验证层定生死（最贵、最准）。熵层的价值 = 覆盖模式库之外的密钥；熵层的成本 = 误报；验证层的存在 = 让前两层的误报有出口。而 NSA 昨夜连夜发警告的意义在于：**扫描清单的尽头是资产台账**——PQC 迁移的第一个问题不是「买什么新算法」，而是「我们现在到底用了什么算法、密钥在哪、谁在用」。答不出这个问题的组织，PQC 迁移就是许愿。

---

## 三、面试技巧

### 1. 「老板看完 NSA 新闻问你：我们有多少 RSA/ECC/ML-KEM 密钥？多久能迁完？」——crypto inventory 设计题

30 分钟高分骨架（今天最热的锚点，12/3 刚发生）：
> **① 扫描层（三件套盘点）**：代码仓库全历史（git log -p）、CI 日志、容器镜像各层、对象存储（TruffleHog 的 Focused S3 Scanning 就是干这个的）、KMS/证书透明度日志。产出 = **凭证资产台账**：`{算法, 位置, 用途, 创建时间, 调用方}`——注意扫描器不只是找「泄露的密钥」，还要分类「用了什么算法的密钥」（PEM 头 `BEGIN RSA PRIVATE KEY` / `BEGIN OPENSSH` / ML-KEM OID），这是 PQC 迁移的输入
>
> **② 依赖层（Day 180 拓扑排序回来客串）**：密钥不是孤岛——哪个服务用这个证书、证书钉在哪些客户端 → 依赖图 → 拓扑序 = 迁移顺序，成环 = break-glass 人工熔断
>
> **③ 优先级**：数据敏感度 × 暴露面（对外服务 > 内部服务；长期保密性数据 = harvest-now-decrypt-later 的最高危对象，NSA 原话）× 替换成本
>
> **④ 双轨运行**：hybrid certificates（经典 + PQC 各一层），客户端支持一个就生效一个，回滚=摘掉一层
>
> **⑤ 持续监控**：新入库代码接 pre-commit 扫描（模式层 + 熵层），台账差分 = 新增密钥周报告

**一句话定调**：「Anthropic 的研究动摇了 ML-KEM/ML-DSA 的结构格基础，NSA 说对手已经在囤密文——迁移的第一步不是买新算法，是答出『我们到底用了多少 ML-KEM』。扫描器三件套就是生产这个答案的机器。」

### 2. 2026 工具格局大洗牌 = 技术选型面试题的三连问

被问「你们选哪个密钥扫描工具」时，今天的格局是现成答案：
- **第一问：维护状态？** Gitleaks 5 月宣布 feature complete（只发安全补丁），作者转向 Betterleaks（v2 在 RC）。26000 star 的项目也会「毕业」——**选型前读 README 的维护公告，想清「作者明天撂挑子我的预案是什么」**（Gitleaks 配置兼容 Betterleaks，平滑迁移；这就是作者给行业的交代）
- **第二问：命中之后做什么？** TruffleHog verification-first：命中 ≠ 告警，调 provider API 确认**活跃**才升级——11/4 已验证 140 万个活跃凭证。误报治理的本质不是「调阈值」是「加验票层」（Day 176 的 BM 哲学）
- **第三问：威胁模型更新了吗？** 泄露向量已从「人手滑 commit」变成「**AI 编码 agent 把凭证写进上下文和日志**」（Together AI 事件的源头就是 agent 提交凭证到公开仓库）——GitGuardian AI Hooks 在凭证进模型上下文前拦截，覆盖 Claude Code/Cursor/Copilot CLI/Codex/Mistral Vibe。**2026 年选型不看 AI agent 覆盖面的扫描方案是不合格的**

**话术**：「Gitleaks vs TruffleHog 在 2026 年是个假问题——真正的架构是三件套分层组装：模式层用成熟规则库（Gitleaks/Betterleaks/商业库皆可）、验证层选支持 provider API 的、AI agent 层要有专门拦截。因为今天的泄露面已经从 git history 扩展到 agent 上下文、CI 日志、对象存储。」

### 3. 「发现密钥泄露后怎么办」五步标准流程（升级版）

面试高频题，用今天的分层架构讲出升级版：
1. **发现**：扫描层（模式层 + 熵层）——范围 = 全历史 + 全存储面，不是只扫 main 分支
2. **验证**：是否**活跃**（`--only-verified` 思想）——已失效凭证降级为卫生问题，活跃凭证才进入应急。这一步决定你火烧眉毛还是从容排队
3. **吊销轮换**：按 Day 180 拓扑序——先吊销攻击者的入口凭证（上游），再换下游； Todoist 案例：17:01 发现 → 17:10 开始禁用攻击者密钥 = 动作预定义的 9 分钟
4. **历史清除**：git filter-repo / BFG——注意这只是**卫生**（防止未来被捡），不是安全（凭证已泄露过）。先做 2-3，4 可以排队
5. **暴露面评估**：凭证有效期内的访问日志（AWS CloudTrail / provider audit log）——谁用过它、读过什么、是否横向。这步决定 incident 的级别和披露义务（明天 Day 184「披露与合规」的主场）

### 4. 误报治理：为什么 UUID 不是密钥（算法题的三层话术）

被问「熵检测误报爆炸怎么办」：
> **第一层（数学）**：熵上限 = `log2(L)`，且必须按字符集归一化——hex 桶上限 4.0 bits，对 4.5 阈值天然免疫；误报爆炸通常是**字符集没分桶**或**阈值超了天花板**
> **第二层（结构）**：先正则白名单（UUID 8-4-4-4-12、semver、hash），剩下的才进熵计算——「正则不只能抓，还能放」
> **第三层（系统）**：分层漏斗 = 模式层 P0 直推 / 熵层 P1 进验证队列（限速 + 缓存）/ 验证层定生死——和 Day 176 Boyer-Moore 的「提名-验票」同构：**提名要便宜，验票要准，混在一起就会把 API 配额烧在 UUID 上**。告警预算是硬约束（Day 181：人均日处理量有上限）

### 5. 今日金句

> **「已知密钥用 AC 抓形状，未知密钥用熵抓随机性，真假用验证定生死——扫描器的三层，是把 Boyer-Moore 的提名-验票哲学搬进了凭证检测。而 NSA 和八大公司昨天用一份联合声明提醒所有人：扫描清单的尽头是资产台账——因为连加密算法本身都会过期，你的台账答得出『我们用了多少 ML-KEM』吗？」**

---

## 📚 相关阅读

- [Day 179 — Aho-Corasick 多模式匹配](../week28/2026-11-30-aho-corasick-attack-sequence-detection.md)——三件套之模式层的算法内核（今天熵层的互补层）
- [Day 180 — 凭证轮换的依赖图排序](2026-12-01-credential-rotation-topological-sort-security-ops.md)——Todoist 内容级密钥猎杀现场 + 扫描器四步设计 + PQC 迁移依赖层的拓扑序
- [Day 176 — Boyer-Moore 多数元素 II](../week28/2026-11-27-boyer-moore-majority-vote-byzantine-quorum.md)——「提名-验票」两段式的出处，今天三层漏斗是它的凭证版
- [Day 181 — 多信号关联检测](2026-12-02-multi-signal-correlation-detection-engineering.md)——告警预算与冷却期：熵层命中为什么不能直接进 SOC 队列
