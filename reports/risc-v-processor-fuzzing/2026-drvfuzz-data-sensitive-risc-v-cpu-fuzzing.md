# DRVFuzz: Data-Sensitive RISC-V CPU Fuzzing

## 基本信息

- 作者：Zehong Yu、Yuanliang Chen、Zhen Yan、Xudong Zhang、Zhensheng Xian、Yu Jiang
- 发表日期：2026-08-12
- 会议/期刊：USENIX Security Symposium
- 主分类：RISC-V 处理器 Fuzzing
- 相关性：A·直接相关（score=10）
- 证据等级：全文核验
- 全文状态：已完成
- 标签：RISC-V Processor Fuzzing、Microarchitectural Security Testing
- 纳入依据：strong phrase in title: cpu fuzzing；hardware/processor object: risc-v, cpu, microarchitectural；verification/fuzzing method: fuzz；security relevance: security
- 论文页面：[https://openalex.org/W7242658894](https://openalex.org/W7242658894)
- PDF：[https://www.usenix.org/system/files/usenixsecurity26-yu-zehong.pdf](https://www.usenix.org/system/files/usenixsecurity26-yu-zehong.pdf)
- 分析模式：DeepSeek 全文分析：deepseek-v4-flash；PDF 全文共 18 页，提取 89769 字符

## 摘要

The rapid adoption of RISC-V across modern computing systems has made the security integrity of its implementations a paramount concern. Logic bugs in RISC-V cores can lead to critical failures, such as faulty privilege transitions and architectural state corruption. While hardware fuzzing has emerged as a powerful technique for automated bug discovery, existing frameworks remain largely data-agnostic. By prioritizing instruction sequence diversity while treating operands as incidental random values, these tools often fail to trigger guarded microarchitectural states that manifest only under precise, data-dependent conditions. In this work, we present DRVFuzz, a data-sensitive fuzzing framework designed to expose hardware vulnerabilities by explicitly modeling and navigating the data-sensitive semantics. First, DRVFuzz introduces a sensitive data model (SDModel) that hierarchically codifies ISA semantics to synthesize tailored operands, including boundary values and exception triggers. Second, to effectively exploring data-dependent paths, DRVFuzz employs transition-guided fuzzing, prioritizing testcases that trigger previously unseen state transitions as labeled by the SDModel. We evaluated DRVFuzz on six real-world RISC-V CPUs with varying microarchitectural complexity, uncovering 22 previously unknown bugs (19 new CVEs).

## 研究问题

如何自动触发并检测 RISC-V CPU 中仅在精确操作数、特权/CSR/异常上下文等数据敏感条件下才会激活的受保护微架构状态，而现有硬件 fuzzer 主要优化指令序列多样性、把操作数当作随机附带值，因而容易停留在常见路径。

## Introduction 梳理

作者指出，RISC-V 已从嵌入式扩展到高性能处理器，但实现中的逻辑 bug 可导致特权转换错误、架构状态破坏和拒绝服务。既有硬件 fuzzing 以 DUT 与 golden model（如 Spike）的差分测试为核心，Cascade 强调复杂指令流和数据/控制流纠缠，DiveFuzz 强调多样化写回行为的反馈；作者认为这些方法仍基本是 data-agnostic：操作数随机生成，难以命中 NaN、次正规数、非对齐地址、非法 CSR 访问、异常触发等数据相关微架构路径。论文贡献是提出 SDModel 分层编码 ISA 数据敏感语义并合成定制操作数，提出 transition-guided fuzzing 以 SDModel 标注执行状态、优先保留触发未见状态转移的测试用例，并在六个真实 RISC-V CPU 上报告 22 个新 bug（19 个新 CVE）。

## 方法

输入生成：DRVFuzz 先从 RISC-V UnifiedDB 解析 opcode 类别、操作数类型/位宽、编码字段和 ISA 合法性约束，再结合目标 CPU 配置（XLEN、扩展、特权级、可访问物理内存范围）裁剪和参数化模板。SDModel 把数据敏感行为表示为谓词 p(op,⟨oi⟩,ctx)，覆盖边界值（整数 0/±1/MIN/MAX/掩码、FP ±0/±∞/qNaN/sNaN/次正规数、对齐/非对齐地址、CSR 权限模式）和异常触发器（内存非对齐/页错误、特权级不允许的 CSR 访问、非法指令/非法编码/算术异常）。模板分三层：操作数原语、类特定模板、opcode 精化模板；SDModel 同时用于操作数合成和执行状态标注。测试用例生成采用 seed 选择和变异：要么按 SDModel 采样目标 opcode 与谓词并实例化敏感操作数，要么做轻量随机扰动；生成时保持跨指令操作数数据依赖，使敏感值传播到后续使用。反馈/coverage：执行后对每条退休指令构造状态 σk=⟨opk,Sk⟩，Sk 为满足的 SDModel 谓词集合；相邻指令形成转移 τk=(σk→σk+1)，未见转移 N 非空则把该 testcase 加入种子池并更新 visited。Oracle：DUT 与 ISS（正文以 Spike 为 RISC-V 参考模型）执行同一指令序列，比较退休时架构状态、寄存器更新、内存写、trap cause 等；差异即 bug candidate。DUT/平台：六个开源 RTL CPU（BOOM-V3、BOOM-V4、Rocket、CVA6、Kronos、Srv32），在本地 RTL/仿真环境运行；正文称适配新 CPU 主要需要 trace 提取接口、仿真/testbench 和 CPU 配置描述。是否需要 golden model：需要，采用 ISA 级差分测试，依赖 ISS 作为参考；不是形式化属性验证，也不是多 hart 内存一致性 oracle。诊断与复现：定位最早出现架构差异的退休指令，按 trap、数据损坏、内存侧等分类；用确定性重跑和 delta-debugging 最小化，并保留触发数据流切片和必要 setup；按 mismatch 类型、指令和行为生成 bug signature 去重。

## 实验与评估

Baseline：Cascade 与 DiveFuzz；目标为 BOOM-V3、BOOM-V4、Rocket、CVA6、Kronos、Srv32，使用默认配置。预算：每个 CPU 每个工具 24 小时；每个实验重复 10 次并报告平均值；机器为 Intel i9-10900、32 GiB、Ubuntu 20.04。统计：正文报告平均值，但未给出方差、置信区间或显著性检验，随机种子/完整实验脚本是否公开未确认。Bug/CVE：作者报告 DRVFuzz 在 24 小时内发现 22 个此前未知 bug，并称 19 个新 CVE；Table 2 列出 20 个带 CVE 的条目，其中 #12 与 #13 共用 CVE-2025-70487，因此唯一 CVE 数为 19，#21/#22 为配置/连线问题且无 CVE；作者称所有 bug 已报告并被维护者确认。对比结果：Cascade 报告 3 个（#3、#21、#22），DiveFuzz 报告 4 个（#3、#9、#21、#22）。覆盖：报告 branch/toggle coverage 随时间曲线，DRVFuzz 在六个 CPU 上最终覆盖最高，复杂乱序核上持续增长更明显；Kronos/Srv32 图截断到前 30 分钟。转移数：Table 4 报告每 1000 条指令平均唯一转移数，DRVFuzz 相对 DiveFuzz 提升约 37.8%–43.1%（大核）和 42.1%/42.4%（Kronos/Srv32），相对 Cascade 提升 104.7%–203.5%。消融：完整版 22 bug；去掉 SDModel 的 DRVFuzzm− 8 bug；去掉 transition-guided 的 DRVFuzzg− 15 bug；仅用 mode-guided 的 DRVFuzzmode 18 bug；平均每 bug 检测时间报告为 43 min，对比 120/55/50 min，作者称分别快 2.80×/1.27×/1.16×。开销：正文未报告 fuzzing 吞吐、运行时开销、RTL 仿真开销或硬件面积开销；只报告检测时间和覆盖。Artifact：作者称 artifact 在 Zenodo 和 GitHub 开源，但正文未提供 artifact evaluation 结果；是否可直接复现全部实验未确认。

## 核心贡献

提出 SDModel：从 RISC-V UnifiedDB 和 CPU 配置分层构造数据敏感谓词与操作数合成模板，覆盖边界值、异常触发、特权/CSR 和内存上下文；提出 transition-guided fuzzing：用 SDModel 标注每条退休指令的数据敏感状态，以相邻状态转移作为反馈优先保留新转移 testcase；实现完整差分 fuzzing 流程，包括 trace 分析、bug 诊断、delta-debugging 最小化和 bug signature 去重；在六个真实 RISC-V CPU 上报告 22 个新 bug（19 个唯一新 CVE），并与 Cascade、DiveFuzz 做覆盖、转移数和消融对比；提供开源 artifact 计划。

## 与本仓库研究主线的关系

对 RISC-V/处理器 Fuzzing 是直接相关：它给出数据敏感操作数生成、转移级反馈、差分 Oracle、trace 诊断和最小化复现的完整方法，可直接借鉴到仓库中的 RISC-V CPU fuzzing 与自动测试路径。对多 hart 与内存一致性验证则是强邻近而非直接相关：正文没有多 hart 并发、共享内存 litmus、内存模型或一致性 Oracle，也没有讨论 hart 间竞争和缓存一致性；因此不能把其 22 个 bug 或覆盖结果当作多 hart/一致性路径有效的证据。可谨慎推断的借鉴点是：把 SDModel 的 per-hart 数据敏感谓词用于构造各 hart 的操作数/异常/CSR 状态，把转移反馈扩展到 hart 间事件或一致性相关状态，但需要新增并发调度、内存模型 Oracle 和 litmus/多 hart 平台，论文本身未实现。

## 结论

作者结论是：SDModel 能显式合成数据敏感操作数，transition-guided fuzzing 能把探索导向数据相关路径；在六个 RISC-V CPU 上 DRVFuzz 发现 22 个新 bug（19 个新 CVE），并在微架构覆盖和唯一转移数上优于 Cascade 与 DiveFuzz；消融表明 SDModel 与转移反馈均有贡献。上述为作者报告和实验展示的结论，其中部分安全影响与泛化性属于作者解释，尚未由独立复现或形式化证明确认。

## 局限性

第一，SDModel 只覆盖 ISA 定义的数据敏感条件，不编码核心特定内部策略（预测器更新、替换启发式、实现相关 fast path），作者承认可通过微架构感知谓词扩展；V/K 等扩展尚未完整集成。第二，Oracle 是 ISA 级差分测试，擅长功能、CSR/特权、异常处理 bug，但作者承认可能漏掉架构静默问题，如侧信道和瞬态行为；正文未实现侧效应检查或 trace-consistency oracle。第三，论文没有多 hart、并发 litmus、内存一致性模型或缓存一致性 oracle；所有测试程序按正文描述是单核顺序执行，不能直接证明对多 hart/一致性路径有效。第四，评估仅六个开源 CPU、24 小时预算、10 次重复取平均，未报告统计显著性和方差；消融的检测时间也不是传统运行时开销。第五，22 个 bug 中 #21/#22 是配置/连线/覆盖率选项问题，不是 CPU 安全逻辑漏洞；CVE 计数存在表述差异（19 个唯一 CVE 对 20 个带 CVE 条目）。第六，golden model 为 Spike，差分 mismatch 是否均为 DUT bug 而非 ISS 或平台差异，正文依赖维护者确认，未展示独立根因验证细节。第七，作者声称将开源，但 artifact evaluation 状态未确认，复现性证据为中等偏上而非已确认。

## 详细阅读分析

重点读 Section 4.2（SDModel 的谓词抽象、边界值与异常触发分类、三层模板、UnifiedDB/CPU 配置输入）；Section 4.3（状态 σ=⟨op,S⟩、转移 τ、Algorithm 1 的 seed 选择和反馈逻辑）；Section 6.2 与 Table 2（22 个 bug 的根因、CVE 对应、哪些是数据敏感/特权/配置问题）；Section 6.2.1（BOOM BTB 误预测 + 连续异常污染 mepc 的案例，理解“脆弱序列+敏感操作数”如何组合）；Section 6.3 与 Table 4/Figure 8（branch/toggle coverage 和唯一转移数对比）；Section 6.4（四个消融变体与检测时间）；Section 7（作者自述 SDModel 范围、V/K 未覆盖、侧信道/瞬态 oracle 缺失）；Appendix A（支持的指令类别）。阅读时区分“作者声称维护者确认”与“正文实际展示的复现/统计证据”。

## 后续核验问题

- DRVFuzz 是否支持多 hart 并发执行？若支持，hart 间调度、共享内存和一致性事件如何进入 SDModel 状态与转移反馈？
- 是否计划加入内存一致性模型 Oracle（如 litmus 测试、axi/CHI 事务检查、缓存一致性断言）？目前差分 Oracle 能否发现多 hart 顺序/可见性 bug？
- SDModel 谓词的完备性如何评估？是否存在未建模但实际重要的数据敏感条件，导致覆盖偏差？
- 转移反馈只基于 opcode+谓词集合，是否会过度粗粒度或产生状态爆炸？对乱序/推测执行内部状态的可观测性如何？
- 19 个唯一 CVE 与 Table 2 中 20 个带 CVE 条目的差异如何解释？#21/#22 是否应计入“CPU 安全 bug”统计？
- 24 小时、10 次重复的实验是否公开随机种子、方差和显著性检验？与 Cascade/DiveFuzz 的对比是否在同一仿真器和同一 trace 接口下公平？
- 差分 mismatch 如何排除 Spike/ISS 或平台适配错误？维护者确认之外，是否有独立根因定位和补丁验证？
- 平均每 bug 检测时间 43 min 是如何定义的？是否包含最小化、诊断和复现时间？fuzzing 吞吐/仿真开销是多少？
- artifact 是否通过 Artifact Evaluation？在无商业 CPU 或闭源 RTL 上，方法可迁移性如何？
- 能否把 SDModel 扩展到 V/K 扩展，并与侧信道/瞬态执行 oracle 结合，而不显著增加误报？
