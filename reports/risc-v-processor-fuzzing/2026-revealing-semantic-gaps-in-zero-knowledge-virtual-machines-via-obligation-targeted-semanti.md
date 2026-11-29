# Revealing Semantic Gaps in Zero-Knowledge Virtual Machines via Obligation-Targeted Semantic Fuzzing

## 基本信息

- 作者：Hongbo Wen、Jingyu Ke、Hanzhi Liu、Yanju Chen、Yu Feng
- 发表日期：2026-11-22
- 会议/期刊：arXiv
- 主分类：RISC-V 处理器 Fuzzing
- 相关性：A·直接相关（score=5）
- 证据等级：全文核验
- 全文状态：已完成
- 标签：RISC-V Processor Fuzzing
- 纳入依据：hardware/processor object: risc-v；verification/fuzzing method: fuzz；security relevance: security
- 论文页面：[http://arxiv.org/abs/2611.29260v1](http://arxiv.org/abs/2611.29260v1)
- PDF：[https://arxiv.org/pdf/2611.29260v1](https://arxiv.org/pdf/2611.29260v1)
- 分析模式：DeepSeek 全文分析：deepseek-v4-flash；PDF 全文共 18 页，提取 92138 字符

## 摘要

Zero-knowledge virtual machines (zkVMs) prove correct execution of programs and underpin systems securing billions of dollars in digital assets. Their security depends on alignment between the instruction set architecture (ISA) that programs target, such as RISC-V, and the constraint system, polynomial equations that check the prover's record of every intermediate value (the witness). Mismatches, or semantic gaps, come in two kinds: underconstraint bugs let a malicious prover forge a proof of an execution the ISA forbids (a soundness violation), and divergence bugs make the zkVM itself deviate from the ISA or crash, so an honest prover cannot prove a legitimate execution (a completeness violation). Both cluster at corner cases such as division by zero that conventional fuzzing almost never reaches, and underconstraint bugs leave program output unchanged. Our key insight is that these corner cases correspond to constraint obligations derived from the ISA specification and the proof system's algebraic structure. We build Beak, a reinforcement-learning fuzzer in which obligations replace three random decisions: they supply inputs that trigger each obligation, reward executions that trigger new combinations of obligations, and direct witness tampering to the step where an obligation is triggered. Beak flags divergence bugs by comparing registers against a reference RISC-V emulator, and underconstraint bugs by checking whether the constraints accept a tampered witness. On six leading production RISC-V zkVMs, Beak detects 25 of 37 known bugs (67.6%) versus 5 (13.5%) for the prior state of the art, and discovers 14 previously unknown bugs, all responsibly disclosed and patched.

## 研究问题

如何系统性地发现 RISC-V zkVM 中 ISA 语义与约束系统/执行器之间的语义缺口，尤其是传统 fuzzing 难以触及且输出不可见的 underconstraint（健全性）漏洞，以及执行器偏离 ISA 的 divergence（完备性）漏洞。

## Introduction 梳理

论文指出的研究缺口是：zkVM 必须同时保证执行器与约束系统符合 RISC-V ISA，但语义缺口集中在除零、符号溢出、2^k 表边界、limb 分解等稀有角落；既有静态分析多面向 Circom 等 DSL 电路，符号工具难以扩展到生产级 zkVM 约束规模，已有动态测试器 ARGUZZ 虽同时针对两类缺口，但其输入生成与故障注入未被引导到约束义务所在角落。作者的贡献是提出从 ISA 规范和证明系统代数结构推导约束义务，并将义务三元组嵌入 RL fuzzing 的三个默认随机决策点，配合差分寄存器比较与义务锚定的 witness 注入，形成双检测器。

## 方法

输入生成：以 2,172 条 riscv-tests 序列为基础，用每个义务的 enrichment template μc 将种子增强为触发义务的初始语料；变异采用 8 个 ISA 感知的指令级 bandit arms（splice、寄存器替换、边界常量、插入/删除/复制/交换指令、同格式助记符替换），部分 arm 嵌入义务启发式；输入上限 256 条指令。反馈/coverage：不使用执行器边覆盖，而用 60 个义务谓词 κc 将 trace 投影为义务签名，奖励未见签名组合（权重 1.0）和未见单个义务（每个 0.25），UCB1 选择 arm，α=1.5，ε=0.05。Oracle：divergence 用参考 RV32IM 模拟器 rrs-lib 对比 32 个架构寄存器，崩溃通过 assertion-bypass 继续执行；underconstraint 用 ιc 在 κc 激活步附近窗口 [s-16, s+64] 注入替代 witness，先做本地 CONSTRAINT CHECK（AIR/RAP 边界与转移约束），候选再用完整 proof 生成和未修改 verifier 接受来确认；跨表 lookup/permutation 全局约束不在本地检查中，依赖完整 proof 过滤假阳性。DUT/平台：六个生产 RV32IM zkVM：SP1、Pico、OpenVM、Risc0、Jolt、Nexus，覆盖 STARK/Plonky3、STARK/FRI、Lookup/Lasso、Nova/IVC 四类证明架构；固定 commit 快照。Golden model：需要，且使用经验证的参考 RV32IM 模拟器作为差分 golden model；underconstraint 侧还以约束多项式检查和最终 verifier 作为 oracle。

## 实验与评估

Baseline：ARGUZZ 从公开 artifact 重跑，同硬件、同每后端时间与核心预算；另有 generic fuzzer（均匀随机字节变异+仅差分寄存器比较）。预算：每个（工具, 后端）做 5 次独立 24 小时 campaign，总计 120 小时/配置；硬件为 AMD EPYC 9654，96 核/192 线程，768 GB RAM。统计：报告五次运行并集、每次运行检测数分布、每 bug 发现时间；BEAK 在 37 个已知 bug 上检测 25/37（67.6%），ARGUZZ 5/37（13.5%），Baseline 3/37（8.1%）；BEAK 包含两个 baseline 的所有检测；25 个中 9 个 divergence、16 个 underconstraint；每次运行检测数为 22、23、23、18、24，均值 22，95% CI [19.1,24.9]；25 个中 18 个五次均检出；聚合最早检测在 0.21 小时达到 21 个、0.39 小时达到 25 个；单 bug 中位发现时间 0.03 小时，单次最晚 13.3 小时；ARGUZZ 在 13 小时检出 5 个，Baseline 约 23.6 小时检出 3 个。Ablation：去掉 μc 为 16/37，κc 换边覆盖为 19/37，去掉三 hook 为 9/37，且 9 个恰为 divergence，盲注入未检出 28 个 underconstraint。Bug/CVE：37 个已知 bug 来自 ARGUZZ 报告、专业审计和公开 issue tracker，非 CVE 统计；14 个 zero-day 全部负责任披露、维护者确认并修补，作者未构造端到端部署利用。开销：实现约 12,000 行 Rust + 3,000 行 Python；60 个义务推导约 1 人周，编码与每后端插桩约 10 小时、200–600 行 Rust/后端；fuzzing 时跳过 proof，单输入为 trace 生成+本地约束检查，毫秒级，而完整 proof 为分钟级；未确认吞吐量、能耗和完整 proof 验证总成本的细粒度数据。Artifact：BEAK 源码公开在 GitHub（whbjzzwjxq/beak-fuzz），已知 bug benchmark 来自公开审计与论文，不重分发非公开信息。

## 核心贡献

提出从 ISA 规范与证明系统代数结构推导 60 个约束义务，并将每个义务的 (μc, κc, ιc) 三元组映射到 RL fuzzer 的种子生成、奖励反馈和 witness 注入三个决策点；实现双检测器：参考 RV32IM 模拟器差分检测 divergence，义务锚定 witness 注入加完整 proof/verifier 验证检测 underconstraint；在六个生产 zkVM 上以 artifact 形式评估，报告 25/37 已知 bug 与 14 个已确认修补 zero-day。

## 与本仓库研究主线的关系

与仓库主题的相关性：对“RISC-V/处理器 Fuzzing”和“微架构安全自动测试”是强邻近，论文直接做 RISC-V ISA 语义层面的 fuzzing、差分 oracle 和约束/状态注入；但它不是传统 RTL/SoC 硬件 fuzzing，也不属于多 hart 与内存一致性验证。与多 hart/一致性路径研究的关系较弱：论文不涉及 hart 交错、原子性、store buffer、缓存一致性、内存模型或 litmus；可借鉴的是 obligation 建模、参考模拟器差分、覆盖反馈替代边覆盖、在状态/witness 上做锚定故障注入的方法。若仓库关注处理器验证，应将其归类为“RISC-V ISA 语义/zkVM 约束系统 fuzzing 的直接相关但非多 hart 路径”，方法借鉴价值高于主题覆盖价值。

## 结论

作者结论是：BEAK 能同时发现 zkVM 的 soundness（underconstraint）与 completeness（divergence）语义缺口；在 37 个已知 bug 上以相同预算显著优于 ARGUZZ 和 generic baseline，并发现 14 个已确认修补的 zero-day。实验支持三点：已知 benchmark 中 underconstraint 占多数且输出比较不可见，因此义务锚定 witness 注入是必要的；同一义务模型可跨六个后端和四类证明架构复用；μc 与 κc 的引导也影响检测效果。作者同时明确 12 个漏检 bug 需要跨组件推理，属于未解决限制，而非已证明能力。

## 局限性

仅建模 RV32IM，未覆盖特权态、多 hart、原子指令、缓存一致性或内存模型 litmus 测试；义务是单步谓词，12 个漏检需要多 witness 字段协同或后端特定结构（如 SP1 recursion VM）；本地 CONSTRAINT CHECK 不检查跨表 lookup/permutation 全局约束，依赖完整 proof 验证；注入是单字段启发式扰动，窗口和每义务最多 64 次试验限制空间可达性；差分只比较 32 个架构寄存器而非完整内存，memory-only divergence 仅部分由内存义务注入覆盖；参考模拟器虽经 riscv-tests 验证，但 oracle 正确性没有被形式化证明；37 个已知 bug benchmark 是人工整理且来源有重叠，不是穷尽集合，也未以 CVE 统计；14 个 zero-day 由维护者确认修补，但作者未构造端到端部署利用；ablation 未能干净隔离 injection-only，因为去掉 κc 后 ιc 失去锚点退化为盲注入；未确认与静态/符号工具在同 benchmark 上的系统比较、生产吞吐和 proof 验证总开销。

## 详细阅读分析

['重点读 Section III-B：OpenVM ALU 立即数 limb 缺失范围检查的完整 bug 链，理解 μc/κc/ιc 如何在真实漏洞上闭合。', '读 Section IV 与 Table II/Appendix B：60 个义务的十组分类、谓词形式和 22 个与已检出 bug 的映射，注意单步谓词的覆盖边界。', '读 Section V Algorithm 1 与 V-E：义务签名奖励、UCB1 参数、witness 注入窗口、CONSTRAINT CHECK 的局部性与完整 proof 验证流程。', '读 Section VI-B/VI-C：37 个已知 bug 的构成、per-backend 差异、五次运行统计和 ablation 数值，区分 union 检测与单次运行检测。', '读 Section VI-D 与 Appendix A：14 个 zero-day 的义务映射与三类 x0 overwrite 案例，注意作者只声称确认修补，未做端到端利用。', '读 Limitations 与 Conclusion 末段：12 个漏检需要跨组件推理，dependency-guided injection 和 backend-specific obligations 是作者未来工作，未被实验评估。', '读 Artifact 与 Ethics：公开仓库、benchmark 来源、披露流程和本地实验边界。', '读 Related Work：与 ARGUZZ、ZKAP、Picus、zkFuzz、CircUZZ、MTZK 的定位差异，注意论文未在同一 benchmark 上系统比较静态/符号工具。', '读 Evaluation Setup：同预算重跑 ARGUZZ、五次 24 小时 campaign、硬件与统计口径，判断结果可复现性。', '读 Section II-E 与 IV-C：soundness/completeness 到 underconstraint/divergence 的操作化映射，以及双检测器正交性的形式化边界。']

## 后续核验问题

- 若扩展到多 hart/一致性路径，义务模型应如何表示 hart 交错、原子性、store buffer 与内存模型公理？单步谓词是否必须升级为多步/跨 hart 关系谓词？
- 60 个义务目前由人工一周推导；能否从 ISA 规范或形式化语义自动生成 obligation 谓词、enrichment 和 injection 模板？
- 跨表 lookup/permutation 的全局约束能否用局部累加器摘要或分片检查替代完整 proof，从而在 fuzzing 中更早过滤 underconstraint？
- 如何设计依赖引导的联合 witness 变异，以覆盖作者报告漏检的 12 个跨组件 bug？其搜索空间和假阳性率如何控制？
- 与 ZKAP、Picus、zkFuzz、Coda 等静态/符号/动态方法在同一 37-bug benchmark 上的系统比较尚缺，组合使用能否提高召回并降低 proof 验证成本？
- 37 个已知 bug benchmark 的来源重叠和人工整理是否引入选择偏差？如何构建更独立、可扩展的 zkVM 语义缺口 benchmark？
- 14 个 zero-day 均由维护者确认修补，但未做端到端部署利用；在真实 rollup 场景中，underconstraint 的可利用性和经济影响应如何量化？
- 参考 RV32IM 模拟器的 oracle 正确性如何形式化保证？若 oracle 与后端在未定义/实现定义行为上分歧，如何避免 false positive？
- 该方法对 RV64、压缩指令、浮点、特权态和虚拟内存的移植成本如何？义务数量和插桩复杂度是否可扩展？
- fuzzing 时跳过 proof 使单输入毫秒级，但候选确认需完整 proof；端到端发现一个 underconstraint 的平均 proof 验证成本、CPU 小时和能耗是多少？
