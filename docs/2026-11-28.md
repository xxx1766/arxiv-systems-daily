## arXiv 系统方向日报 · 2026-11-28

### 今日概览

> **数据源**：cs.DC / cs.OS / cs.PF 新提交 + 交叉列表 + 关键词回捞，共收集 31 篇候选论文。
> **入选深读**：12 篇（相关度 ≥3），其余 19 篇列入「其他论文」。

**今日必读**：
1. **RankCast**：MoE 推理中按 Prefill/Decode 阶段分别做 EP rank 负载均衡，在 SGLang + DeepEP 上实测 Qwen3-235B 吞吐提升 19%。
2. **PipeAxes**：流水线并行 LLM 推理中解耦计算粒度与通信粒度，在 vLLM 基础上将 p95 TTFT 从 129.8s 降至 512ms。
3. **Libtt**：为 Tenstorrent 加速器构建编译器+运行时，通过 PJRT 接口直接跑 JAX/PyTorch，已实跑 SGLang 推理与 TorchTitan 训练。

---

### 逐篇解读

#### [1]. RankCast: Phase-Aware Rank Balancing in MoE Serving

- 中文译名：RankCast：MoE 推理中的阶段感知 Rank 负载均衡
- 链接：https://arxiv.org/abs/2611.33542
- 作者：Kaidi Fu, Xu-Hao Lu, Pingwei Sun, Jianchao Tan, Yuchen Xie, Xunliang Cai
- 单位：论文未注明（从作者背景推测可能为工业界团队）
- 分类：cs.DC, cs.AI, cs.LG
- 方向标签：AI Infra · 推理系统 · MoE · 专家并行 · PD 分离
- 相关度：⭐⭐⭐⭐⭐（5/5）

1. **核心贡献**
   提出 RankCast，一个统一框架，分别解决 PD 分离架构下 MoE 推理在 Prefill（计算密集）和 Decode（访存密集）阶段的 EP rank 负载不均问题。核心思想是：每个 token 保留 Top-p 个确定要路由的专家，剩下的 k−p 个从 Top-L 候选（L > k）中灵活选择，让"可选专家"流向负载较轻的 rank。

2. **原理解析**
   - **Prefill 阶段**：瓶颈在于"最忙 rank 的 token 数"。RankCast 为每个 rank 计算一个"价格"，价格高的 rank 吸引力低，可选专家倾向分配到便宜 rank——类似 K8s Scheduler 里按资源利用率打分选节点。
   - **Decode 阶段**：瓶颈在于"最忙 rank 的活跃专家数"（要加载的权重多）。RankCast 在最忙 rank 上关闭部分专家，同时保证每个 token 仍拿到 k 个专家。类似"Pod 驱逐"——把超载节点上的非关键 Sidecar 关掉。
   - 实现层面：kernel 与模型执行重叠，元数据复用 DeepEP 通信通道，不引入额外通信开销。

3. **关键结论**
   在 Qwen3-235B-A22B（EP=8）和 Qwen3.5-397B-A17B（EP=16）上测试：Prefill 阶段最忙 rank 的超额负载减少 >75%，输入吞吐提升最高 19%；Decode 阶段 TPOT 最高降低 10%。质量损失 <1 个百分点。

4. **背景地位**
   EP 负载不均是 MoE 推理的老问题，已有的 token dropping、辅助 loss 等方法主要在训练侧。RankCast 是少见的在推理侧、且区分 P/D 阶段的系统优化，直接集成进 SGLang + DeepEP 这两个当前最活跃的推理框架。

5. **落地相关性**
   对在 K8s 上跑 MoE 推理集群的团队直接相关。如果你在用 SGLang 或基于 DeepEP 做专家并行，这套方案可以作为推理 Scheduler 的一层"rack-aware rebalance"来理解。

---

#### [2]. PipeAxes: Decoupling Compute and Communication Granularities for Pipeline-Parallel LLM Serving

- 中文译名：PipeAxes：流水线并行 LLM 推理中计算与通信粒度的解耦
- 链接：https://arxiv.org/abs/2611.34615
- 作者：Xiaoqiang Guo, Yifan Lin, Yang Liu, Jianan Zhang, Yingqi Peng 等
- 单位：论文未注明
- 分类：cs.DC, cs.PF
- 方向标签：AI Infra · 推理系统 · 流水线并行 · 激活压缩 · vLLM
- 相关度：⭐⭐⭐⭐⭐（5/5）

1. **核心贡献**
   针对 PCIe 服务器和异构 GPU 集群上的流水线并行 LLM 推理，提出 PipeAxes——将 Prefill 以"宽批次 × 少层"方式切分（而非传统的"全层 × 少 token"），使得 Decode 请求可以在切片间插入执行，解决了 chunk size 同时绑定 GPU 计算粒度和激活传输粒度的矛盾。

2. **原理解析**
   - **传统做法**：chunk size 一旦定了，既是 GPU 一次处理的 batch 宽度，也是 stage 间传输的激活大小。太小→频繁重载权重；太大→Decode 请求饿死。
   - **PipeAxes 的做法**：Prefill 一次跑很宽的 batch，但只跑几层（slice depth），然后让 Decode 插进来跑。激活传输用独立的 row group 大小，通过 fused Triton Hadamard-INT4 codec 压缩后走多条 TCP socket 并行传输。调度器根据延迟 slack 动态选择 batch width、slice depth 和 row-group size——就像 K8s HPA 根据 latency target 调整副本数。
   - 在 MoE 场景四阶段流水线上验证。

3. **关键结论**
   97 组回放实验（5016 请求，A800/RTX 4090/RTX 3090）：所有 74 个请求在带宽波动 10 倍的情况下均满足延迟目标。MoE 四阶段流水线中，PipeAxes 的服务速率是 Revisit-PP 的 23.3×，Fixed-4096+Express 的 4.44×。混合 64K 上下文负载中，短请求 p95 TTFT 从 vLLM 原生的 129.8s 降到 512ms。INT4 传输几乎无精度损失。

4. **背景地位**
   在 PCIe 互联（非 NVLink）的集群上做 LLM 推理是许多实际部署的场景。PipeAxes 解决了流水线并行中"计算粒度 = 通信粒度"的刚性约束，是对 vLLM 等引擎的重要补充。

5. **落地相关性**
   如果你的集群是 PCIe 互联的异构 GPU（比如混用 A800 和 4090），或者需要在长上下文场景下保证交互延迟，这篇直接可参考。INT4 激活压缩也是一个值得关注的通信优化思路。

---

#### [3]. Libtt: A Compiler and Runtime for Tenstorrent Processors

- 中文译名：Libtt：面向 Tenstorrent 处理器的编译器与运行时
- 链接：https://arxiv.org/abs/2611.34273
- 作者：Philipp Moritz, Sarah Dong
- 单位：论文未注明（Tenstorrent 生态相关，可能为工业界）
- 分类：cs.DC, cs.LG
- 方向标签：AI Infra · 编译与算子优化 · 加速器运行时 · PJRT
- 相关度：⭐⭐⭐⭐⭐（5/5）

1. **核心贡献**
   Libtt 通过实现 PJRT 接口（Google TPU 的标准化加速器接口），使 JAX 和 PyTorch（通过 TorchTPU）原生跑在 Tenstorrent 硬件上。将从编译器到多芯片运行时的整个栈打包成一个 shared library。已通过大部分 JAX 和 TorchTPU 测试套件，实跑了 SGLang（推理）、TorchTitan（训练）和 Miles（RLHF）。

2. **原理解析**
   - **PJRT 接口**：这是 XLA 框架驱动加速器的标准接口，之前主要服务 TPU。Libtt 把 Tenstorrent 的开源编译器和运行时接入 PJRT，相当于给 Tenstorrent 芯片装上了"TPU 兼容层"。
   - **工程量大**：包含对上游 Tenstorrent 软件的大量修复（让现有 PyTorch/JAX 代码开箱即用）和大量编译器优化（让它跑得快）。
   - 类比：就像为一个新的 GPU 写 CUDA driver + cuDNN，但这里是通过 PJRT 一层抽象做到框架无关。

3. **关键结论**
   通过大部分 JAX 和 TorchTPU 测试套件；成功运行 SGLang、TorchTitan 和 Miles 三个端到端工作负载，覆盖推理、微调和强化学习。

4. **背景地位**
   Tenstorrent（Jim Keller 创办）是 AI 芯片的有力竞争者。通过 PJRT 接口打通 JAX/PyTorch 生态，是加速器厂商进入 AI Infra 生态的关键一步。这种"通过标准接口复用整个软件栈"的模式对所有非 NVIDIA 加速器都有参考意义。

5. **落地相关性**
   如果你在评估非 NVIDIA 加速器方案（如 Tenstorrent、Groq、Cerebras），或者在 K8s 上做异构加速器编排（device plugin + runtime），了解 PJRT 生态和各厂商的接入方式很重要。

---

#### [4]. Asymmetric Speculative Decoding: Unlocking In-Context Learning in Draft Models

- 中文译名：非对称投机解码：释放 Draft 模型的上下文学习能力
- 链接：https://arxiv.org/abs/2611.34010
- 作者：Guang Huang, Zeyi Wen
- 单位：论文未注明
- 分类：cs.DC
- 方向标签：AI Infra · 推理系统 · 投机解码 · LLM 推理加速
- 相关度：⭐⭐⭐⭐（4/5）

1. **核心贡献**
   发现传统投机解码中 Draft 和 Target 模型共享相同 prompt 是性能不佳的根本原因（"task isomorphism"），提出 AsymSpec：给 Draft 模型提供任务相关的示例解答（而非原始推理题目），将其目标从"推理"降级为"模仿"，从而大幅提升 Draft 接受率。

2. **原理解析**
   - **问题根因**：投机解码要求小模型（Draft）和大模型（Target）处理相同的 prompt。但复杂推理任务超出了小模型的能力，导致高拒绝率。
   - **关键发现**：在生成过程中，Draft 模型的接受率随 token 增加而单调提升——它在"上下文学习"已验证的 token。
   - **AsymSpec 方案**：给 Draft 模型的 prompt 里加入任务相关的 few-shot 例子，让它从第一个 token 就进入"模仿模式"。类比：不让实习生从零解题，而是给他看几个范例答案，让他照着格式填。
   - 数学证明保证了生成结果的精确正确性（与原始 Target 分布一致）。

3. **关键结论**
   在推理、代码生成和摘要任务上，AsymSpec 达到 2.29×–4.95× 加速（相对于自回归解码），超越标准投机解码，无需重新训练模型。

4. **背景地位**
   投机解码是当前 LLM 推理加速的主流方向之一。AsymSpec 的"不对称 prompt"思路是 training-free 的，不需要额外训练 Draft 模型，实用性强。

5. **落地相关性**
   对部署 LLM 推理服务的团队直接有用。如果你在 vLLM/SGLang 中使用投机解码，可以考虑 AsymSpec 的方案来提升 Draft 接受率，尤其是在推理类任务上。

---

#### [5]. CoordRoute: Coordinated Multi-Model Routing for Maximum Compute-Budget Utility

- 中文译名：CoordRoute：面向计算预算最大化效用的协调式多模型路由
- 链接：https://arxiv.org/abs/2611.34161
- 作者：Boning Huangfu, Boxiao Du, Chen Chen
- 单位：论文未注明
- 分类：cs.DC
- 方向标签：AI Infra · 推理系统 · 多模型路由 · 资源调度
- 相关度：⭐⭐⭐⭐（4/5）

1. **核心贡献**
   提出 CoordRoute，一个在固定计算预算（API 花费上限或 GPU 集群容量）下进行多模型路由的框架。核心理念是：不再逐请求独立做最优路由（局部最优 ≠ 全局最优），而是全局协调分配预算，使"总满意度"最大化。

2. **原理解析**
   三步走：Predict → Plan → Rectify。
   - **Predict**（相对需求预测）：通过历史上导致相同路由选择的请求来估计新请求在各模型上的收益——不预测绝对质量，只预测"用大模型比小模型多赚多少"。
   - **Plan**（前瞻求解）：当前请求选大模型的"机会成本"= 这些算力能为后续请求赚到的收益。类似 K8s Scheduler 里的 bin-packing + priority preemption。
   - **Rectify**（运行时修正）：在生成过程中，如果发现某个在途请求的答案质量已经够好/不够好，就降级/升级模型，保持总花费不变。

3. **关键结论**
   在 Azure Conversation 和 BurstGPT traces 上，CoordRoute 比最强已有路由器提升 18.72% 的总满意度。

4. **背景地位**
   多模型路由（model routing）是 AI gateway 和推理平台的热门话题。CoordRoute 把它从"每请求独立决策"升级到"全局预算感知的协调调度"，思路和 K8s 集群调度器从 per-pod 到 cluster-wide 的演进类似。

5. **落地相关性**
   如果你在运营多模型推理平台（如混用 GPT-4o 和 GPT-4o-mini），需要在固定预算下最大化服务质量，这个框架的 predict-plan-rectify 模式值得参考。

---

#### [6]. MixMoMo: Accelerating Extra-Large MoE Inference with Mixed-Precision GPU-NPU Execution on Mobile Devices

- 中文译名：MixMoMo：移动端异构 GPU-NPU 混合精度超大 MoE 推理加速
- 链接：https://arxiv.org/abs/2611.33981
- 作者：Hailong Zou, Maoliang Li, Taohong Han, Haoze Chi, Zihao Zheng 等
- 单位：论文未注明
- 分类：cs.AR
- 方向标签：AI Infra · 推理系统 · MoE · 混合精度 · 异构计算
- 相关度：⭐⭐⭐⭐（4/5）

1. **核心贡献**
   提出 MixMoMo，一个面向移动 SoC 上异构 GPU+NPU 的混合精度 MoE 推理运行时。核心创新三点：(1) 结合离线量化影响评估与在线激活风险估计做专家级 bitwidth 分配；(2) 按精度结构化分配专家到 GPU 和 NPU；(3) HVX 并行反量化优化 NPU 利用率。

2. **原理解析**
   - **混合精度分配**：现有方法用离线指标或路由分数来决定哪个专家用低精度，但这些指标无法真实反映量化敏感度。MixMoMo 在离线阶段做量化影响 profiling，运行时再结合激活值做"风险评估"——类似 cgroup 的资源限制，不是一刀切，而是按实际负载动态调整。
   - **GPU-NPU 分配**：不同精度的专家计算特性不同（4-bit 更适合 NPU 的向量并行，8-bit 更适合 GPU），MixMoMo 按精度做 structured allocation。
   - **NPU 优化**：在 Hexagon HVX 上做并行 dequantization，解决了 tile-wise dequant 无法充分利用 NPU 向量并行的问题。

3. **关键结论**
   在三个 MoE 模型和两个移动平台上，平均 decode 加速 3.72×（vs 统一 Q4_0）和 1.53×（vs 最强混合精度基线）。

4. **背景地位**
   随着端侧 AI（on-device LLM）需求增长，在移动 SoC 上跑大型 MoE 模型是一个前沿方向。MixMoMo 是少数同时考虑"专家粒度混合精度"和"GPU-NPU 异构调度"的工作。

5. **落地相关性**
   对做端侧 AI 推理或 edge AI 部署的团队有参考价值。异构资源编排的思路（按计算特性分配到不同处理器）可以推广到 K8s 上的 GPU/NPU/DPU 混合调度。

---

#### [7]. SentryWard: Formal Verification of Warp-Specialized GPU Kernels

- 中文译名：SentryWard：Warp 特化 GPU Kernel 的形式化验证
- 链接：https://arxiv.org/abs/2611.33817
- 作者：Mengdi Wu, Sreeram Vennam, Stephen Mell, Ziwei Zhou, Advay Kadam, Xinhao Cheng, Francois Costa, Alex Aiken, Oded Padon, Zhihao Jia
- 单位：论文未注明（Alex Aiken 为 Stanford 教授，Zhihao Jia 为 CMU 教授）【知名实验室】
- 分类：cs.PL
- 方向标签：AI Infra · GPU 编程 · 形式化验证 · Tensor Core · 异步同步
- 相关度：⭐⭐⭐⭐（4/5）

1. **核心贡献**
   针对现代 GPU kernel 中 warp specialization（让不同 warp 分别负责数据搬运、CUDA core 计算和 Tensor core 计算，三者异步重叠）引入的复杂同步问题，提出 SentryWard 形式化验证框架，能验证同步正确性、数据竞争/资源生命周期安全和功能等价性。

2. **原理解析**
   - **问题**：warp specialization 让 GPU kernel 像一个微型流水线——搬运工人、计算工人和 Tensor core 工人异步工作，通过 barrier 协调。同步出错 = 数据竞争或提前复用 buffer，但这些 bug 是不确定性的，测试几乎抓不到。
   - **方法**：证明同步操作在所有可能的执行调度下产生相同的顺序约束（well-synchronization），然后从中导出 schedule-independent 的 happens-before 图。在此图上做内存安全和功能等价性检查。
   - 类比：就像用 K8s admission webhook 在 Pod 创建前验证资源冲突，SentryWard 在编译期验证 kernel 的并发安全性。

3. **关键结论**
   已开源（github.com/gpu-verifier/sentryward），能验证实际的 warp-specialized kernel。

4. **背景地位**
   随着 FlashAttention、CUTLASS 等高性能 kernel 大量使用 warp specialization，这类异步 kernel 的正确性验证变得越来越重要。作者团队来自 Stanford/CMU 的顶级系统/PL 实验室。

5. **落地相关性**
   对编写或维护高性能 GPU kernel 的团队直接有用。如果你在写 CUDA kernel 给 AI 训练/推理用，这个工具可以帮助在开发阶段发现并发 bug。

---

#### [8]. A Differential Computing Accelerator for LLM Inference Leveraging Bit-Slice Transition Sparsity (ISTS)

- 中文译名：ISTS：利用 Bit-Slice 转换稀疏性的 LLM 推理差分计算加速器
- 链接：https://arxiv.org/abs/2611.34630
- 作者：Yifan Wang, Zetao Guo, You Xiao, Wendi Sun, Song Chen
- 单位：论文未注明
- 分类：cs.AR
- 方向标签：AI Infra · 推理系统 · 加速器硬件 · GEMM 优化
- 相关度：⭐⭐⭐（3/5）

1. **核心贡献**
   观察到 LLM 推理中量化后的 bit-slice 向量（BSV）在 Hamming 空间高度聚簇，提出 ISTS 加速器：用少量代表性 BSV（Steiner points）的部分和来重建大量目标 BSV 的部分和，只需少量加减法修正，大幅减少 GEMM 计算量。

2. **原理解析**
   - **Bit-slice 架构**：将量化后的权重/激活按 bit 维度分解，高位 slice 往往稀疏，但低位 slice 很密。现有方法只利用高位稀疏性。
   - **ISTS 的思路**：发现很多 BSV 只差几个 bit flip，就像容器镜像的分层复用——共享基础层（Steiner point），只传差异（bit flip）。
   - 算法侧：SATC 选择紧凑的 Steiner point 集合；FlipPrune 剪枝 flip 以扩大可复用群体。
   - 硬件侧：设计轻量加速器，支持静态线性层权重和运行时 K/V 张量。

3. **关键结论**
   平均加速：vs ANT 3.09×、vs BBS 2.41×、vs LUT Tensor Core 2.18×、vs Transitive Array 1.27×、vs MCBP-BRCR 1.41×。

4. **背景地位**
   属于 AI 加速器硬件研究前沿，对 GEMM 的 bit-level 优化做得很细。

5. **落地相关性**
   对硬件团队有参考价值。对软件工程师而言更多是了解未来加速器可能的优化方向。

---

#### [9]. Reproducer Synthesis for AI-Reported Bugs in the Linux Kernel (ReproCue)

- 中文译名：ReproCue：为 AI 生成的 Linux 内核 Bug 报告自动合成 PoC
- 链接：https://arxiv.org/abs/2611.34142
- 作者：Xiao Wu, Yunbo Ni, Hao Sun, Yuanyuan Yuan, Shaohua Li
- 单位：论文未注明
- 分类：cs.OS, cs.AI, cs.SE
- 方向标签：操作系统 · Linux 内核 · AI 辅助调试 · 自动化测试
- 相关度：⭐⭐⭐（3/5）

1. **核心贡献**
   AI 代码审查系统越来越多地对 Linux 内核补丁生成 bug 报告，但纯文本报告没有可运行的 PoC，导致大量报告被忽略。ReproCue 通过学习历史 bug 的复现状态机（FSM），自动为新的 AI 生成报告编写可运行的 PoC。

2. **原理解析**
   - **问题**：AI 审查器（如 Sashimi/Sashiko）能发现潜在 bug 并生成文字报告，但内核维护者需要可运行的 PoC 来验证。手动写 PoC 需要深入理解子系统。
   - **方法**：回放历史 bug，为每个内核子系统学习一个"复现 FSM"，记录成功复现经历的步骤和每步的前置条件。对新报告，按对应子系统的 FSM 逐步执行，根据执行反馈调整 PoC 和环境。类似 CI/CD pipeline 的 retry with fix 机制。

3. **关键结论**
   在 100 个最近的 AI 生成报告上，ReproCue 为 49 个写出了 PoC（现有 agent 只能做 10 个，定向 fuzzing 只有 9 个）。用 ReproCue 的 PoC，维护者确认率达 69.4%，远高于纯文本报告的 9.3%。

4. **背景地位**
   随着 AI 代码审查进入 Linux 内核社区，如何让 AI 报告"可操作"成为关键问题。ReproCue 是这个方向的重要进展。

5. **落地相关性**
   对内核/系统开发者有直接参考价值。对做容器运行时开发的团队来说，内核 bug 验证工具的进步意味着上游内核质量的提升。

---

#### [10]. Learning to Be Truncated: Preparing LLM Checkpoints for SVD Compression (LLift)

- 中文译名：LLift：为 SVD 压缩准备 LLM 检查点
- 链接：https://arxiv.org/abs/2611.34667
- 作者：Chenyue Fang, Danila Mishin, Babak Falsafi
- 单位：论文未注明（Babak Falsafi 为 EPFL 教授）【知名实验室】
- 分类：cs.LG
- 方向标签：AI Infra · 模型压缩 · SVD · 显存优化
- 相关度：⭐⭐⭐（3/5）

1. **核心贡献**
   提出 LLift：在一个压缩比上微调低秩近似（用原始模型做 teacher），然后将学到的更新合并回原始权重。这样准备好的模型可以在多个不同截断秩下直接 SVD 压缩，无需为每个压缩比单独微调。

2. **原理解析**
   - **传统做法**：SVD 压缩后质量下降 → 需要在每个目标压缩比上单独 fine-tune → 部署 N 个压缩比就要训练 N 次。
   - **LLift**：只训练一次（在一个压缩比上），但训练时保留被排除的高秩分量（"互补成分"），合并回去后，模型在多个截断秩上都表现更好。类似"给容器镜像做一次优化，不同 layer 的 squash 策略都能受益"。

3. **关键结论**
   在 LLaMA-7B 上，单个 prepared model 在三个压缩比上都有精度提升。效果跨模型族、模型大小和 SVD 算子。

4. **背景地位**
   模型压缩是将大模型部署到资源受限环境的关键技术。LLift 的"一次准备，多比例压缩"模式提高了部署效率。

5. **落地相关性**
   对需要在不同 GPU 配置上部署同一模型不同压缩版本的团队有价值。可以减少显存占用，降低 K8s 上 GPU 资源请求。

---

#### [11]. Cross-Layer Characterization and AI-Assisted Diagnosis of C-to-Rust Performance (FerroScope)

- 中文译名：C 到 Rust 迁移的跨层性能分析与 AI 辅助诊断
- 链接：https://arxiv.org/abs/2611.33490
- 作者：Dalton Davis, Kunal Pai, Tapti Palit
- 单位：论文未注明
- 分类：cs.PF, cs.PL, cs.SE
- 方向标签：性能与可靠性 · 性能建模 · 编译器优化 · Rust
- 相关度：⭐⭐⭐（3/5）

1. **核心贡献**
   对 12 个 C→Rust 迁移的 benchmark 做系统性跨层（源码→编译器→微架构）性能分析，发现运行时安全检查并不一定是性能开销主因。提出 FerroScope：一个 AI 辅助性能调试器，整合源码分析、编译器优化备注、动态指令 trace 和硬件性能计数器。

2. **原理解析**
   - **发现**：8/12 个 benchmark 中，至少一个 Rust 实现性能在 C 的 10% 以内或更优。Rust 的 bounds check 看起来是开销，但编译器和微架构优化往往能消化。
   - **FerroScope**：用 LLM 做跨层分析——把源码、编译器 remark、指令 trace、PMU counter 喂给 AI，让它诊断"C 比 Rust 快在哪里"。
   - **LLVM pass**：根据诊断结果，实现一个编译器 pass，通过 guarded loop versioning 把冗余 bounds check 提升出循环，同时保留 Rust 的 panic 语义。Selection Sort 开销从 2.95× 降到 1.00×，Merge Sort 从 1.43× 降到 0.91×。

3. **关键结论**
   Rust 的安全检查开销可以通过编译器优化大幅消除。AI 辅助的跨层诊断比纯手动分析更精确。

4. **背景地位**
   C→Rust 迁移是系统软件（如 Linux 内核模块、容器运行时）的趋势。理解性能影响对迁移决策至关重要。

5. **落地相关性**
   如果你的团队在考虑将 C/C++ 系统组件（如运行时、网络插件）迁移到 Rust，这篇的性能分析方法和编译器优化方案直接可参考。

---

#### [12]. Same Seed, Different Top Prediction: Cross-Platform Reproducibility of AlphaFold 3 Inference on TPUs, GPUs, and CPUs

- 中文译名：同种子不同预测：AlphaFold 3 在 TPU/GPU/CPU 跨平台推理的可复现性
- 链接：https://arxiv.org/abs/2611.34462
- 作者：Lorenzo Pazienza
- 单位：论文未注明
- 分类：cs.DC, cs.PF
- 方向标签：性能与可靠性 · 跨平台可复现性 · TPU/GPU/CPU · 浮点数值精度
- 相关度：⭐⭐⭐（3/5）

1. **核心贡献**
   系统性度量了 AlphaFold 3 在两代 TPU（v5e、v6e）、三款 NVIDIA GPU（L4、A100、H100）和 Intel Xeon CPU 上的推理可复现性。发现相同输入和随机种子，仅因设备不同就会改变最终返回的结构（top-ranked sample），比例高达 18%。

2. **原理解析**
   - **原因**：浮点运算在不同硬件上的精度差异导致"近似并列"的候选结构排名翻转。就像两个 Pod 在不同节点上跑同一个 AI 推理任务，因为浮点精度的微小差异，返回了不同的"最优结果"。
   - **影响**：3.3%–3.7% 的情况下，top prediction 在"正确"和"错误"之间翻转。
   - **解决方案**：使用 float32 trunk + 全精度矩阵乘法后，五种加速器几乎完全一致。

3. **关键结论**
   建议报告推理设备并保留所有近似并列的候选。float32 精度可以消除跨平台差异。

4. **背景地位**
   跨平台数值可复现性是 AI 推理可靠性的基础问题，尤其在科学计算和医疗领域。这篇以 AlphaFold 3 为例，揭示了一个被广泛忽略的问题。

5. **落地相关性**
   对在异构 GPU/TPU 集群上运行 AI 推理服务的团队是个警示：如果你的业务对推理结果的确定性有要求（如金融、医疗），需要关注浮点精度和设备一致性。

---

### 其他论文（相关度 ≤2）

| 序号 | 论文 ID | 标题 | 相关度 | 简评 |
|:---:|:---:|:---|:---:|:---|
| 1 | 2611.33159 | Conditional Work Bounds and Timing Evidence for an Industrial NDT Scan Matcher | 2 | 自动驾驶定位算法的 Rust vs C++ 性能对比，非 AI Infra 核心 |
| 2 | 2611.34185 | A Local-Counting Approach for Distributed Induced Path Detection | 1 | 分布式图算法理论，与系统/AI Infra 无关 |
| 3 | 2611.34473 | High-performance metapopulation models for epidemic emergencies | 2 | GPU 加速流行病模型，HPC 应用但非系统方向核心 |
| 4 | 2611.34534 | DéjàVu: Plurality Consensus by First Repetition | 1 | 分布式共识理论协议，与工程系统无关 |
| 5 | 2611.33172 | On the Tragedy of the Commons in Heterogeneous Distributed Resource Allocation | 2 | 分布式资源分配博弈论，理论性强 |
| 6 | 2611.33829 | VoroPlex: A Python Framework for Multi-Threaded Voronoi Tessellation | 1 | 计算几何并行化工具，与系统方向无关 |
| 7 | 2611.33890 | Privacy-Aware Adaptive Client Selection for Federated RAG | 2 | 联邦学习 + RAG 的客户端选择，偏 ML 应用 |
| 8 | 2611.34818 | Deep RL for Multi-UAV Data Harvesting | 1 | 多无人机强化学习，与系统方向无关 |
| 9 | 2611.33406 | WADJET: Whole-Job Authorization for FPGA SoC Accelerators | 2 | FPGA 加速器安全，偏硬件安全 |
| 10 | 2611.34012 | CARROT: Competitive Adaptive Graph Clustering | 1 | 图聚类算法，与系统方向无关 |
| 11 | 2611.34049 | Decentralized Clustered Federated Learning over LEO Constellations | 1 | LEO 卫星联邦学习，偏通信 |
| 12 | 2611.34063 | Near-Tight Robust Coresets for Clustering | 1 | 聚类理论，与系统方向无关 |
| 13 | 2611.34597 | μMPC: Microsecond-Scale MPC from Edge to GPU | 1 | 机器人控制，与系统方向无关 |
| 14 | 2611.34684 | BridgeHammer: DNN Backdoor Attack via Rowhammer | 2 | CPU-iGPU 共享内存攻击，偏安全 |
| 15 | 2611.34859 | Model Weights, Airlocks and Sandboxes (EDPB Anonymisation) | 1 | AI 隐私法规，与系统方向无关 |
| 16 | 2611.34869 | Pinwheel Scheduling is PSPACE-Complete | 2 | 经典调度理论复杂度证明，偏理论 |
| 17 | 2611.33743 | OrbACE: Orbital and Atomic Cluster Expansion | 1 | 计算化学 ML，与系统方向无关 |
| 18 | 2611.34419 | Decision-Focused Learning for Multistage Stochastic Programs | 1 | 电网调度优化，与系统方向无关 |
| 19 | 2611.34481 | High-Throughput GPU Decoding of Quantum BB Codes | 2 | 量子纠错 GPU 解码器，偏量子计算 |

---

### 今日趋势小结

1. **MoE 推理优化成热点**：RankCast（EP rank 均衡）和 MixMoMo（移动端异构混合精度）都针对 MoE 模型的推理瓶颈。随着 Qwen3-235B、DeepSeek-V3 等 MoE 模型大规模部署，EP 负载均衡和端侧推理将是持续关注点。

2. **LLM 推理系统全面深入**：投机解码（AsymSpec）、流水线并行（PipeAxes）、多模型路由（CoordRoute）三个不同角度的优化同日出现，说明 LLM 推理系统已经进入"精耕细作"阶段，每个环节都有专门的优化工作。

3. **非 NVIDIA 加速器生态在追赶**：Libtt 为 Tenstorrent 打通了 JAX/PyTorch 生态，AlphaFold 3 可复现性研究横跨 TPU/GPU/CPU。加速器多元化趋势下，PJRT 等标准化接口和跨平台一致性将越来越重要。

4. **GPU Kernel 正确性受关注**：SentryWard 对 warp-specialized kernel 的形式化验证，反映了高性能 AI kernel 越来越复杂后，业界对正确性保证的需求。FlashAttention、CUTLASS 等 kernel 的异步优化带来的同步 bug 是实际痛点。

5. **系统语言迁移持续推进**：C→Rust 性能分析（FerroScope）和 Linux 内核 AI 审查 PoC 生成（ReproCue）都指向操作系统/运行时层面的工程化改进。Rust 在系统软件中的采用有望加速。
