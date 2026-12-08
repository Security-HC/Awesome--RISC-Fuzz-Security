# Fuzzing Open-Source GPU Hardware with SIMT Program Generation

## 基本信息

- 作者：Zibo Gao、Jie Wang、Qihang Zhou、Lixiao Shan、Junjie Hu、Xiaoqi Jia、Zhiqiang Lv
- 发表日期：2026-08-12
- 会议/期刊：USENIX Security Symposium
- 主分类：微架构安全自动测试
- 相关性：A·直接相关（score=5）
- 证据等级：全文核验
- 全文状态：已完成
- 标签：Microarchitectural Security Testing、RTL & SoC Hardware Fuzzing、Coverage, Oracles & Fuzzing Methodology
- 纳入依据：hardware/processor object: processor, cpu, microarchitectural, rtl；verification/fuzzing method: fuzz, differential testing；security relevance: vulnerability
- 论文页面：[https://openalex.org/W7242653152](https://openalex.org/W7242653152)
- PDF：[https://www.usenix.org/system/files/usenixsecurity26-gao-zibo.pdf](https://www.usenix.org/system/files/usenixsecurity26-gao-zibo.pdf)
- 分析模式：DeepSeek 全文分析：deepseek-v4-flash；PDF 全文共 21 页，提取 100000 字符

## 摘要

GPUs have become critical components in computing systems. In the post-Moore's Law era, the demand for performance is driving increasing GPU microarchitectural complexity, which in turn gives rise to new vulnerabilities. In this paper, we present the first framework for fuzzing GPU hardware designs at the Register Transfer Level (RTL) to automatically discover vulnerabilities. At the core of FuzzGPU is a novel generator that randomly constructs valid SIMT test programs with complex data and control flow, explicitly exercising the GPU execution model and thereby triggering diverse hardware behaviors. This bridges a key gap: prior processor fuzzers predominantly target CPUs and largely ignore GPU hardware. FuzzGPU further implements a GPU-specific differential testing harness. It tackles microarchitectural non-determinism (e.g., caches and memory timing) and enables trace-driven differential testing against an ISA-level oracle. This technique unlocks vulnerability detection and localization with instruction-level precision. We evaluated FuzzGPU on two real-world open-source GPUs, Vortex and Ventus OpenGPGPU, uncovering 20 previously unknown bugs, including 17 RTL bugs and 3 ISS bugs, 10 of which were assigned CVE identifiers.

## 研究问题

如何自动发现GPU硬件设计（RTL级）中的漏洞，特别是针对遵循SIMT执行模型的GPU。现有处理器fuzzer主要面向CPU，无法有效生成GPU程序或检测GPU硬件bug；GPU软件fuzzing则聚焦驱动和库，不涉及硬件。核心挑战包括：SIMT执行模型导致程序完成率低、GPU内存非确定性及同步/乱序写回使传统差分测试失效。

## Introduction 梳理

研究缺口：现有处理器验证方法（如DiveFuzz、Cascade等fuzzer和形式化方法）主要针对CPU，无法捕获GPU执行模型，不能生成GPU专用测试程序或定位GPU硬件bug；GPU测试研究多关注软件层（驱动、库），硬件威胁未被充分探索。作者声称这是首个针对GPU RTL的fuzzing框架。既有方法不足：CPU fuzzer直接移植到GPU后程序完成率极低（中位数仅5%~45%），且传统锁步差分测试无法处理GPU的内存非确定性和乱序写回。本文贡献：提出FuzzGPU，包含ISA仿真引导的SIMT程序生成器（生成栈、屏障规划器、交错warp生成、taint传播）和GPU感知的差分测试harness（指令级跟踪重排序、同步感知调度、内存一致性验证器），在Vortex和OpenGPGPU上发现20个新bug（17个RTL、3个ISS），其中10个获CVE。

## 方法

输入生成：ISA仿真引导的SIMT程序生成器，采用两级循环。底层循环使用生成栈跟踪线程分歧与重汇聚，以ISS解析分支结果并发射两条路径，避免死代码和路径爆炸；顶层循环用屏障规划器预构造全局屏障序列以保证无死锁，并交错warp生成以跟踪跨线程内存冲突；随机选择指令，对内存操作使用地址分配器和重放机制，对WMMA等约束用拒绝采样；taint传播标记可能因微架构时序而合法的差异值。反馈/coverage：生成过程未使用覆盖率反馈，而是依赖ISS模拟引导、taint传播和屏障规划来提升程序有效性和多样性；评估中测量覆盖作为指标。Oracle：差分测试，DUT与ISA级黄金参考模型（GRM，即ISS）比较。对未污染指令，通过指令ID重排序乱序写回事件，按每warp完成队列和同步感知调度器逐指令比较；对污染的内存加载，延迟到基于公理模型（SC-per-Location、Main Model、Atomic）的内存一致性验证器检查。DUT/平台：Vortex-64bit（commit 2189194）和OpenGPGPU（ventus-env，commit 7e97907），使用Verilator 5.034进行RTL仿真。是否需要golden model：需要，使用ISS作为ISA级GRM，并辅以公理内存模型验证器。

## 实验与评估

Baseline：作者手动移植两个CPU fuzzer（Cascade和DiveFuzz）到GPU作为基线（Ported-Cascade、Ported-DiveFuzz），遵循最小移植原则；另在附录中报告全随机基线。实验预算：bug发现20核心小时，10个不同初始种子，指令长度100~10000均匀采样；覆盖评估12核心小时；消融研究5000个程序、固定长度10000指令。统计：指令完成率（FuzzGPU中位数100%、均值99.8%；DiveFuzz中位数5.0%、Cascade中位数45.4%）；表达式覆盖率达Ported-Cascade的2倍（约80% vs 40%）；生成吞吐量约53,970 IPS（5K~50K指令范围），有效吞吐量约3,815 IPS，为Ported-DiveFuzz的28倍，与Ported-Cascade相当；时间到bug发现多数在1000核心秒内，FuzzGPU触发14个bug，Ported-Cascade和DiveFuzz分别触发7和8个。Bug/CVE：发现20个新bug（14个在OpenGPGPU、3个在Vortex、3个在ISS），17个RTL bug和3个ISS bug，10个CVE，详细列表见表3。开销：生成时间占比较小（OpenGPGPU约28%，Vortex约11%），仿真占主导（OpenGPGPU约66%，Vortex约88%），内存检查约0.9%。Artifact：提供Zenodo链接，包含完整实现、基线移植、种子参数和实验脚本。

## 核心贡献

1）首个GPU硬件fuzzer，生成有效且复杂的SIMT程序以提高指令吞吐并触发GPU硬件bug；2）提出GPU感知的差分测试harness，通过指令ID重排序乱序写回、同步感知调度和taint感知检查（将模糊内存依赖案例延迟到内存一致性验证器），在GPU非确定性下实现指令级bug检测和定位；3）在Vortex和OpenGPGPU两个真实开源GPU上评估，发现20个新bug（10个CVE），并手动移植两个CPU fuzzer作为基线进行对比。

## 与本仓库研究主线的关系

直接相关。FuzzGPU虽针对GPU，但其内存一致性验证器（基于公理模型验证多线程内存行为）和差分测试harness中处理同步、乱序写回、taint传播的机制，与多hart/内存一致性路径研究强相关。屏障规划器和同步感知调度器可借鉴于多hart同步场景的测试生成；其将模糊内存依赖延迟到公理模型验证的思路，可为多核一致性fuzzing的Oracle设计提供参考。但它是GPU专用，并非CPU多hart，因此属于强邻近而非完全相同方向，方法可迁移。

## 结论

作者结论：FuzzGPU是首个RTL级GPU硬件fuzzing框架，通过生成符合SIMT执行模型的有效程序并采用GPU感知差分测试，解决了现有处理器fuzzer无法有效测试GPU的问题。在Vortex和OpenGPGPU上发现20个以前未知的bug（17个RTL、3个ISS），10个获CVE，且覆盖率和吞吐量优于移植的CPU fuzzer基线。

## 局限性

作者讨论的限制：仅评估两个开源GPU，规模相对商业设计较小；聚焦高完成率可能错过仅通过故障处理路径（如非法指令、非法CSR、异常SIMT状态、非对齐访问）触发的bug；扩展到更大设计受RTL仿真时间瓶颈；移植到其他ISA（如AMD、NVIDIA）需修改ISS、差分测试harness和生成器，闭源GPU还需厂商合作暴露DPI-C接口；缺乏公开GPU硬件fuzzer作为直接基线，只能移植CPU fuzzer比较。

## 详细阅读分析

建议深入阅读：第4.2.2节生成栈的线性化顺序及其性质；第4.2.3节屏障规划器的死锁自由形式化证明（附录A）；第4.3节差分测试harness中完成队列、同步感知调度和基于公理模型的内存一致性验证细节；第4.2.3节taint传播规则；第5.6节bug分析（表3及具体bug根因）；附录D和E中Cascade和DiveFuzz的GPU移植细节，以理解基线公平性；附录B中目标配置和补丁说明。

## 后续核验问题

- 1）FuzzGPU的taint传播和公理内存验证器能否适配到CPU多hart一致性fuzzing？需要哪些修改？2）生成栈和屏障规划器思想能否用于生成多线程CPU程序以测试缓存一致性协议？3）如何将覆盖率反馈引入FuzzGPU以指导SIMT程序生成？4）能否用硬件加速仿真（如Palladium/ZeBu）降低RTL仿真开销以扩展到更大GPU？5）对于闭源GPU，如何在不修改RTL的情况下实现必要的DPI-C插桩？6）如何生成非法/异常程序以覆盖故障处理路径的bug？
