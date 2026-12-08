# ReFuzzRTL: Fuzzing RISC-V RTL with Reinforcement Learning and Mined Assertions

## 基本信息

- 作者：Mohammad Reza Heidari Iman、Oscar Francisco Lopez Carrasco、Giorgio Di Natale
- 发表日期：2026-12-07
- 会议/期刊：arXiv
- 主分类：RISC-V 处理器 Fuzzing
- 相关性：A·直接相关（score=9）
- 证据等级：全文核验
- 全文状态：已完成
- 标签：RISC-V Processor Fuzzing、RTL & SoC Hardware Fuzzing、Coverage, Oracles & Fuzzing Methodology、Formal & Directed Processor Verification
- 纳入依据：strong phrase in title: rtl fuzzing；hardware/processor object: risc-v, processor, rtl；verification/fuzzing method: fuzz, random testing, verification, validation
- 论文页面：[http://arxiv.org/abs/2612.11070v1](http://arxiv.org/abs/2612.11070v1)
- PDF：[https://arxiv.org/pdf/2612.11070v1](https://arxiv.org/pdf/2612.11070v1)
- 分析模式：DeepSeek 全文分析：deepseek-v4-flash；PDF 全文共 12 页，提取 68655 字符

## 摘要

Modern hardware verification faces escalating challenges as processor designs grow increasingly complex, with traditional verification approaches struggling to provide adequate design behavior coverage while maintaining efficiency. Random testing fails to systematically explore critical corner cases, whereas formal verification suffers from scalability limitations and requires significant manual effort. Furthermore, emerging machine learning-guided verification techniques are limited by the lack of high-quality assertion datasets and intelligent stimulus generation strategies. This paper presents ReFuzzRTL, a reinforcement learning-based RTL fuzzing framework that combines intelligent mutation selection with adaptive assertion processing and validation. Our framework introduces two key innovations: (i) a Multi-Armed Bandit mutation engine (UCB1, $\varepsilon$-greedy) that dynamically optimizes stimulus generation, and (ii) a systematic assertion fault-tagging and filtering procedure that identifies potentially unreliable mined assertions. Together, these components enable adaptive mutation selection and provide complementary property-level validation during fuzzing. Evaluation on three RISC-V processor architectures (Boom, Rocket, and CVA6) demonstrates improvements in coverage and differential-mismatch detection efficiency, together with successful detection of all nine injected Hardware Trojans. In addition to immediate verification gains, ReFuzzRTL establishes an open research platform with automated reporting and standardized datasets to support future ML-assisted verification. ReFuzzRTL thus advances RTL verification by delivering both practical improvements in fuzzing effectiveness and a long-term foundation for intelligent, data-driven hardware verification.

## 研究问题

作者针对的问题是：处理器RTL规模与复杂度上升后，传统UVM依赖人工、形式化受状态爆炸限制、随机测试难以系统触及角落；ML引导的硬件验证又受高质量断言数据集缺乏和自适应刺激生成能力不足限制；差分fuzzing还依赖ISA参考模型正确性，mismatch难以自动判定RTL还是ISA模型有错，且难以覆盖ISA模型范围外的语义或性质违反。作者据此研究在RISC-V RTL上，如何用轻量多臂老虎机强化学习选择变异策略，并把自动挖掘断言经故障标记与过滤后作为补充性质级Oracle集成进fuzzing循环。以上为作者明确的问题陈述，不是本文实验已证明的普遍结论。

## Introduction 梳理

研究缺口在于：既有RTL fuzzing如RFUZZ的mux-toggle覆盖对时序/时钟相关行为不敏感；DiFuzzRTL引入寄存器敏感差分检查但依赖静态变异策略和软件模型可靠性；TheHuzz扩展指令级生成和覆盖但覆盖水平仍低于工业预期；RLFuzz、HFL、ChatFuzz、MABFuzz等分别用深度RL、LSTM/PPO、LLM/PPO或MAB改进反馈或输入选择，但多依赖单一覆盖信号或差分Oracle，仍需人工mismatch分诊，性质级检查不足；ABV效果又高度依赖断言质量，自动断言挖掘需要过滤。作者贡献可概括为：提出MAB驱动的变异策略选择器（UCB1与ε-greedy，六种变异策略，覆盖增益与差分mismatch加权奖励）；提出断言挖掘、故障标记、过滤与运行时ABV集成流程，并用ISA-RTL签名一致性标记潜在不可靠断言；在Boom、Rocket、CVA6三核上做跨架构覆盖、mismatch效率与注入木马检测评估；提供开源框架、自动报告、CSV分析与标准化数据导出。需要区分：作者声称“among the first”将断言挖掘/故障标记/ABV直接集成进RTL fuzzing循环，这是作者定位，需独立比较确认；实验实际证明的是其设定下的定量结果。

## 方法

输入生成：先随机生成RISC-V指令作为初始探索，随后MAB控制器从六个变异策略中选择：Bit Flip、Byte Swap、Insert Constants、Delete Instructions、Duplicate Instructions、Random Insert；生成RISC-V汇编并转为可执行测试。反馈/coverage：沿用寄存器敏感覆盖引导；奖励为R1(s,t)=α·ΔC(s,t)+β·B(s,t)，其中ΔC为覆盖增量，B为是否观察到ISA-RTL差分mismatch的二值量，实现中α=1、β=10；记录每个策略的选择次数n_j和平均奖励，供UCB1或ε-greedy选择；UCB1含探索系数C=1.41，ε-greedy按ε随机探索否则选平均奖励最高策略。Oracle：双Oracle，一是ISA-RTL寄存器签名差分，Spike作为ISA参考模型，cocotb Python testbench驱动RTL仿真并比较签名；二是挖掘断言运行时监控，ARTmine从RTL仿真trace生成SystemVerilog属性，解析为cocotb断言文件；故障标记规则为：在ISA与RTL签名完全匹配的迭代中发生违反的断言被标为potentially unreliable并过滤，在签名不匹配迭代中发生违反的断言被保留为可能与错误处理器行为相关；验证阶段使用与挖掘相同seed以保持可复现。DUT/平台：Boom、Rocket、CVA6三个RISC-V核，Spike ISA仿真与cocotb RTL仿真并行执行；断言层可选，作者称没有ARTmine断言框架也能工作，但评估使用了断言。Golden model：差分检查需要Spike作为golden/reference model；断言过滤又以ISA-RTL签名一致作为可靠性参照。比较分析将结果分类为成功、差分mismatch、timeout、非法内存访问，并把覆盖增长和mismatch结果回馈MAB。未确认项：正文未给出覆盖率指标的完整形式化定义、签名具体范围、超时阈值、变异实现细节和MAB每决策开销的量化值。

## 实验与评估

Baseline为DiFuzz-RTL。实验预算：MAB参数优化探索12种配置，正文详细展示7种（V1、V6至V11）；每个配置在每个DUT上跑20个随机seed、每次1500次fuzzing迭代，即每配置每DUT 30000次迭代；表II/III每DUT展示4个代表性配置并给“Avg. of Versions”。统计：报告多次运行的均值和标准差，但未报告显著性检验、置信区间或效应量；Rocket的mismatch均值很小且标准差很大（如baseline 1.75±1.76，V6 2.45±2.84），因此+52.67%等提升需谨慎解读。覆盖结果：相对DiFuzz-RTL最佳覆盖效率提升为Boom +5.77%、Rocket +8.64%、CVA6 +5.60%；表II的版本平均提升分别为Boom +4.67%、Rocket +6.16%、CVA6 +0.51%。Mismatch效率最佳提升为Boom +16.5%、Rocket +52.67%、CVA6 +70.83%；版本平均为Boom +14.14%、Rocket +18.33%、CVA6 +26.43%。Bug/CVE：未报告真实CVE或硅后/工业新bug；使用注入mutant和9个注入硬件木马。断言数据：ARTmine在三个核上生成383574条原始断言（Rocket 162601、Boom 70562、CVA6 150411），故障标记并过滤81640条（21.3%），保留301934条。Mutant实验：每核100次RTL变异campaign，每次注入5个mutant、1000次fuzzing迭代，即每核100000次、三核300000次；Boom/Rocket/CVA6分别有55/53/32次campaign出现至少一次断言违反；成功迭代均值>991/1000；平均运行时间分别约2208.0s、1210.8s、1351.7s。木马实验：每核注入3类trigger-payload木马，共9个，表VII称9个均被检测，且每个案例同时观察到断言违反和ISA-RTL mismatch；但正文未明确每个木马实验的seed数、迭代预算是否与主实验一致，也未给出检测时延和误报率。开销：用cov/sec和mismatch/1000s以及平均执行时间间接反映效率；作者声称MAB每决策计算开销小，但未给出相对DiFuzz-RTL的CPU/内存/仿真资源量化开销。Artifact：提供GitHub开源框架链接、自动报告、CSV详细分析、标准化数据导出；未确认是否通过独立artifact评审、是否含Docker/一键复现脚本、数据许可和完整实验脚本。

## 核心贡献

贡献一：MAB变异策略选择器，用UCB1和ε-greedy在六种变异策略间自适应选择，奖励联合覆盖增量和ISA-RTL差分mismatch，作者实验显示在三个RISC-V核上覆盖效率和mismatch效率相对DiFuzz-RTL有提升。贡献二：将ARTmine挖掘断言经解析、故障标记和过滤后集成进RTL fuzzing循环，以签名匹配迭代中的断言违反标记潜在不可靠断言，报告过滤383574条中的21.3%，保留301934条用于运行时监控，提供差分检查之外的补充性质级Oracle。贡献三：跨Boom、Rocket、CVA6的评估，包括覆盖、mismatch效率、注入mutant的断言违反统计和9个注入硬件木马检测。贡献四：开源框架与自动报告、CSV分析、标准化数据导出，作者定位为研究平台。需注意：这些是作者声称并由其设定实验部分支持；真实CVE发现、工业覆盖和通用性未被证明。

## 与本仓库研究主线的关系

与仓库主题直接相关的是RISC-V处理器Fuzzing和RTL/SoC硬件Fuzzing；强邻近的是覆盖反馈、差分Oracle、断言Oracle、故障注入与Artifact；方法可借鉴到多hart/一致性路径研究，但它本身不是多hart或内存一致性论文：DUT为单核Boom/Rocket/CVA6，正文未讨论多hart并发、一致性协议、内存模型、litmus或race检查。对多hart一致性路径的关系是：其MAB变异策略选择框架可扩展为并发刺激/调度策略选择；其“差分签名+断言监控”的双Oracle思路可借鉴为一致性检查器组合；其断言故障标记/过滤流程提示在多hart场景中必须重新定义ground truth，不能简单用单核ISA-RTL签名一致来过滤并发性质违反。因此定位为直接相关于RISC-V RTL fuzzing、强邻近于Oracle/故障注入方法，但对多hart一致性仅为方法借鉴而非直接证据。

## 结论

作者结论是：ReFuzzRTL通过MAB变异选择与断言故障标记/过滤，在Boom、Rocket、CVA6上相对DiFuzz-RTL提升覆盖效率和差分mismatch检测效率，并检测全部9个注入硬件木马；同时提供可扩展、可复现的研究平台。作为审稿判断：该文在设定实验内提供了跨三核的定量证据和开源意图，支持“MAB变异选择可改善差分mismatch发现效率”的有限结论；但不能据此证明通用真实处理器bug/CVE发现能力、工业级覆盖充分性、多hart/一致性验证能力或断言过滤的普遍正确性。覆盖提升幅度中等且配置依赖，mismatch提升在低计数高方差下需统计复核。

## 局限性

作者明确承认：评估仅覆盖三个RISC-V架构，其他ISA的泛化性待验证；未来工作可探索实时自适应验证。审稿推断的局限包括：DUT为单核Boom/Rocket/CVA6，未涉及多hart、缓存一致性、内存模型或litmus测试，因此不能直接外推到多hart一致性验证；差分Oracle依赖Spike正确性，mismatch不能自动区分RTL与ISA模型责任；断言故障标记以ISA-RTL签名一致作为可靠性参照，若二者共同错误、规范未定义或签名覆盖不足，可能错误过滤真实RTL bug触发的断言违反；mismatch计数在Rocket/CVA6上很小且标准差大，未报告显著性检验；奖励中β=10使差分mismatch权重远高于覆盖增量，可能改变探索偏好；真实CVE/工业bug缺失，注入mutant和9个木马的类型与触发模式有限；MAB计算开销和仿真资源开销未量化；artifact可复现性未独立确认。以上均为谨慎推断或正文未覆盖项，不应写成已被实验证明的结论。

## 详细阅读分析

建议细读III-B的奖励函数、UCB1/ε-greedy公式、六种变异策略与α/β取值，核对奖励是否可能过度偏向mismatch；细读III-C的断言解析、同seed验证、fault-tag规则和“signature_match=True时违反即潜在不可靠”的假设，评估漏报风险；细读IV-A实验预算与表II/III的标准差，重点复核Rocket/CVA6低mismatch计数下的提升是否统计显著；细读IV-C mutant与Trojan实验的campaign预算、触发模式、检测判定和误报/漏报；检查GitHub artifact是否包含表II/III、断言过滤和9个木马的可复现脚本。还需核对正文未明确的覆盖指标定义、签名范围、timeout/非法内存访问处理、MAB开销量化。

## 后续核验问题

- 1）若扩展到多hart/内存一致性，MAB的arms应定义为指令变异、并发调度还是litmus模式选择，reward如何同时编码覆盖、一致性违反和断言违反？2）断言fault-tag以ISA-RTL签名一致为可靠性参照，在RTL与ISA共同错误、规范未定义或签名不覆盖内存序时是否会错误过滤真实违反？3）Rocket/CVA6的mismatch均值小且方差大，+52.67%和+70.83%的提升是否通过显著性检验，需要多少seed和迭代才有稳定结论？4）9个木马检测中断言违反与差分mismatch同时出现，断言层相对于差分检查的独立贡献和误报率分别是多少？5）开源artifact能否一键复现表II/III、383574条断言的过滤比例和9个木马检测，是否提供Docker、脚本和数据许可？6）是否有真实CVE或工业bug发现案例，而非仅注入mutant/Trojan？7）MAB每决策开销、仿真并行资源和扩展到多hart后的可扩展性如何量化？
