## arXiv 系统方向日报 · 2026-12-17

### 今日概览

- **抓取范围**：`cs.DC`（36 篇）、`cs.OS`（8 篇）、`cs.PF`（13 篇）及 `cs/new` 关键词补充（14 篇），跨分类去重后共 66 篇候选（已排除 Replacements）。
- **入选深读**：12 篇（6 篇 5 分、6 篇 4 分，覆盖 Kubernetes DRA 分配器语义安全、MoE 推理 PD/AFD 架构演进、Context Parallelism KV 分片与解码 Rank 调度、OverlayFS 编码 Agent 检查点、eBPF 驱动内核策略演化、vLLM/SGLang 多租户推理安全以及 Linux 内核大页内存整理）。
- **今日必读**：
  1. **No Capacity Resurrection (DRACheck)**: 直击 Kubernetes DRA（`ResourceSlice` 与 `ResourceClaim`）分配器重解释可变设备库存引发的“容量复活/超卖”隐患，在 1,000 条对抗追踪中复现 999 次计数器超卖并给出分配期持久化记账修复方向。
  2. **PD Next**: 针对长上下文稀疏注意力 MoE 推理的 HBM 容量倒挂问题，提出全局统一 KV 池与 CUDA Graph 边界的协议级抢占式专家共享，744B GLM-5.3 与 1.6T DeepSeek-V4-Pro 有效吞吐较 1P1D/DP8 提升 1.73–5.77 倍。
  3. **CP-KV Sharding**: 以页面正交的无共识块条带化消除 Context Parallelism 在 GPU HBM、Host HiCache 与 P→D 传输的三级 KV 冗余，单节点 HBM 有效容量扩增最高 6.68 倍，多轮 SLA 并发提升 3.5 倍。
  4. **EvoDP**: 面向 PD 分离下数据并行注意力（DPA）解码集群的 Rank 级调度器，通过容量安全准入、前缀亲和评分与跨 Rank 溢出保护，在 40 卡 H200 生产回放上削减 45.6% 逻辑 KV 流量并大幅压降 TTFT P99。
  5. **PruneFS**: 将编码 Agent 沙箱工作区的 OverlayFS 拆分为“受版本化检查点栈 + 同命名空间非版本化 Sidecar”，借内核钩子自动识别工具链可再生构建产物，平均削减 77.1% 检查点存储开销。
  6. **zapOS**: UT Austin 与 UW-Madison 提出面向 Agent 驱动内核策略演化的 OS 设计范式，借助 `OQueues` 与基于 eBPF 的可替换函数在 Linux 与 Asterinas 上实现数十纳秒级低开销动态调优，RocksDB 吞吐最高提升 3.1 倍。

---

### 逐篇解读

#### [1]. No Capacity Resurrection: Stateful Testing and Durable Allocation Semantics for Kubernetes Dynamic Resource Allocation
- 中文译名：拒绝“容量复活”：Kubernetes 动态资源分配（DRA）的有状态测试与持久化分配语义
- 链接：https://arxiv.org/abs/2612.26410
- 作者：Hsiu-Chi Tsai
- 单位：国立阳明交通大学（National Yang Ming Chiao Tung University）
- 分类：cs.DC, cs.OS
- 方向标签：Kubernetes 编排与调度 / DRA 设备管理 / 集群可靠性
- 相关度：⭐⭐⭐⭐⭐ (5/5)
1. **核心贡献**
   形式化定义了 Kubernetes Dynamic Resource Allocation（DRA）分配器的两条安全不变量——**分配不可重解释性（allocation non-reinterpretation）**与**信息丢失单调性（information-loss monotonicity）**，并构建了直接驱动上游 DRA 分配器代码的有状态测试框架 DRACheck，揭露并复现了因设备库存动态更新导致已提交配额“复活”进而引发资源超卖的系统性缺陷。
2. **原理解析**
   在 K8s 演进到 DRA 以精细化管理 GPU、RDMA 网卡、可切分加速器等设备时，设计上将“集群当前的设备清单”（可变的 `ResourceSlice` 对象）与“已经分配出去的凭证”（写入 `ResourceClaim.status` 的已提交分配）解耦。问题在于，上游分配器的多条代码路径在核算当前剩余容量、设备独占性或兼容性时，并没有锁死当初分配时的扣减快照，而是回过头去对照**最新变更后的 `ResourceSlice` 库存**重新推导老分配占用了多少资源。打个比方，这就像 K8s 调度器在 Pod 已经跑起来后，因为节点上报的设备标签或驱动库存表改版，重新算账时把已经占坑的 GPU 显存/计数器误判为“空闲”，让已经被占用的物理容量“起死回生”并二次分配给新 Pod。DRACheck 通过独立维护一份分配时刻的“总账（allocation-time ledger）”实时核对计数器守恒，同时作者提出了一个分配路径占用原型（allocator-path footprint prototype），让分配器直接从分配期持久化状态读取扣减量，而不是反查易变库存。
3. **关键结论**
   在针对上游固定版本 DRA 分配器代码的 1,000 条刻意构造的对抗式状态追踪测试中，基线分配器在 **999 条追踪**中触发了计数器超卖（counter over-commit）。采用决策保持重放（decision-preserving replay）验证原型修复时，**876 起**失败实现了同类对比下的确定性修复，另有 123 条在对比点前路径分叉而暂不可定论；另一组意图保持测试同样报告了极高的故障检出率。作者同时诚实指出，该原型尚非生产级完整 DRA 实现（校验器与修复原型共享历史表示，部分兼容性与引用闭包场景仍待完善，且尚未评估内置版本化分配状态 API）。
4. **背景地位**
   随着 K8s 社区将 DRA 确立为替代传统 Device Plugin 的下一代异构 GPU/NPU 管理基石，这篇工作精准踩中了声明式控制面中“可变状态对象 vs. 已提交租约语义”的经典并发一致性雷区，为上游 `k8s.io/dynamic-resource-allocation` 的安全契约补齐了可复现的形式化标尺。
5. **落地相关性**
   极高。正在落地或自研 K8s DRA Driver（如动态切分 GPU、MIG/vGPU、CXL/NVLink 拓扑资源池）的平台团队，可直接借鉴其“分配期记账与可变 `ResourceSlice` 解耦”的设计红线，并在 CI 中引入类似 DRACheck 的有状态模糊测试，防止驱动热升级或库存刷新时发生隐蔽的 GPU 超卖事故。

#### [2]. PD Next: Reconciling Prefill and Decode for High-Goodput Sparse-Attention MoE Serving
- 中文译名：PD Next：面向高有效吞吐稀疏注意力 MoE 推理的 Prefill 与 Decode 协同架构
- 链接：https://arxiv.org/abs/2612.26609
- 作者：Hao Yin, Yichen Wang, Hanrui Zhang, Fangyong Jin, Junping Zhao
- 单位：Rank Computing（SiFlow）【工业界】
- 分类：cs.DC
- 方向标签：AI Infra / LLM 推理系统 / PD 分离与 MoE 架构
- 相关度：⭐⭐⭐⭐⭐ (5/5)
1. **核心贡献**
   针对长上下文多轮 Agent 场景下超大参数 MoE 模型面临的“静态专家权重与持久化 KV Cache 争抢 HBM”核心矛盾，给出硬件与模型无关的容量倒挂定量定律与性能解析模型，并提出全新推理服务架构 **PD Next**，通过全局统一 KV 池与 CUDA Graph 边界的协议级抢占式专家共享，一举打破 PD 分离、传统混部与非池化 AFD 的架构僵局。
2. **原理解析**
   在超大规模 MoE（如 744B–1.6T 规模、FP4 量化）长上下文推理里，真正的吞吐瓶颈已经不是算力 FLOPs，而是有效 KV Cache 容量。目前三种主流做法各有硬伤：传统 **PD 分离** 必须在 P 节点和 D 节点各存一份庞大的专家权重，还把 KV 池割裂开；**传统混部（Colocation）** 则会让耗时的 Prefill 阻塞 Decode，打爆 TPOT 尾延迟；而**非池化注意力-FFN 分离（AFD）** 在高 HBM 容量、低精度（如 NVFP4）的新一代卡上会出现“**HBM 容量倒挂**”——论文导出无量纲判据 $N_F M_{\mathrm{gpu}}/W_F > 2 + M_{\mathrm{res},F}/W_F$，即 FFN 节点上空转浪费掉的显存甚至超过省下来的权重，而且强绑定定制持久化算子难以维护。PD Next 就像给集群装了一套“内存池化 + 可抢占共享微服务”的统一底座：第一，构建横跨所有 Attention 与 FFN GPU 的**全局统一 KV 池（Global Unified KV Pool）**并支持稀疏访问及可选独占 Host DRAM 分层，彻底盘活所有卡的剩余显存；第二，在 **CUDA Graph 边界**实现**协议级抢占式专家共享**（结合分块让出式 Tile-Yielding Prefill、双门控前瞻、双微批次 Prefill 与 `cudaStreamGraphTailLaunch`），完全复用未修改的原生 MoE 算子库，一旦 Decode 到来就能在 Graph 边界优雅插队而不被 Prefill 拖死。
3. **关键结论**
   在 8 卡 NVLink 单节点上实测（结合 Gamma-Poisson 路由专家 Roofline 与耦合 P/D/F 稳态模型，在 6 组 SLA/负载配置下无需重拟合即可准确预测）：
   - 在 KV 受限的 **744B GLM-5.3 NVFP4**（TTFT ≤10 s、TPOT ≤20 ms）下，PD Next 在 AgentX 负载上超越最强缓存感知 1P1D 基线 **1.73 倍**（较 DP8 高达 **3.63 倍**），在纯 HBM 128K 稳态/冷突发扫描中领先 **1.85 倍 / 1.80 倍**（较 1P1D+HiSparse 高达 **5.46 倍**）。
   - 在权重受限的 **1.6T DeepSeek-V4-Pro NVFP4**（无 L2 卸载、传统 1P1D 根本装不下）下，在 TPOT ≤20 ms 时达到 DP8+EP8 的 **5.77 倍**（Local-KV AFD 的 **1.83 倍**）；在 TPOT ≤33 ms 时达到 DP8+EP8 的 **5.14–5.20 倍**（Local-KV AFD 的 **2.12–2.14 倍**、DP8 的 **6.67–6.74 倍**），且无统计学显著精度损失。
4. **背景地位**
   精准捕捉了 2026 年超万亿稀疏注意力 MoE + NVFP4 硬件时代推理架构的新拐点——当单卡 HBM 容量暴涨与低精度量化普及后，早期的简单 PD 分离和静态 AFD 正在触及显存利用率天花板，PD Next 给出了极具说服力的下一代单机/多机统一显存与抢占调度范式。
5. **落地相关性**
   极高。其核心设计坚持“复用未修改的 MoE 算子库 + CUDA Graph 边界协议级抢占”，大幅降低了工业界推理引擎（如 vLLM/SGLang 演进方向）的内核维护负担，对规划超大规模 MoE 集群拓扑与 K8s GPU 节点部署形态（单节点内如何切分/复用 Attention 与 FFN 资源）有极强指导意义。

#### [3]. CP-KV Sharding: Breaking the KV Capacity Wall in Context Parallelism for Long-Context LLM Serving
- 中文译名：CP-KV Sharding：打破长上下文大模型推理中上下文并行的 KV 容量墙
- 链接：https://arxiv.org/abs/2612.26616
- 作者：Hao Yin, Yichen Wang, Fangyong Jin, Hanrui Zhang, Junping Zhao
- 单位：Rank Computing【工业界】
- 分类：cs.DC
- 方向标签：AI Infra / KV Cache 管理 / 上下文并行与长文本推理
- 相关度：⭐⭐⭐⭐⭐ (5/5)
1. **核心贡献**
   提出与网络层完全正交的持久化 KV 分片架构 **CP-KV Sharding**，在不改动 Radix 前缀树与全局层索引的前提下，彻底消除上下文并行（Context Parallelism, CP）在 GPU HBM（L1）、主机内存 HiCache（L2）和 P→D 传输链路上的三级 KV 冗余，并原生兼容流水线并行（PP）与 HiCache+MTP（多 Token 预测）。
2. **原理解析**
   对于采用 MoE + MLA + 动态稀疏注意力（DSA）的长上下文大模型，Prefill 阶段引入 CP（把 `O(S^2)` 复杂度的 Indexer 查询切分到多张卡上）可在 128K 上下文提速 2.26 倍。但原生 CP 有个致命浪费：它把持久化 KV Cache 在所有 `N_cp` 个 Rank 上各自完整复制一份，就像 K8s 里为了并行算请求开了 8 个 Pod，却让每个 Pod 的内存和本地磁盘都全量存一份相同的冷热数据，导致 HBM 容量直接缩水 `N_cp` 倍、Host HiCache 内存膨胀 `N_cp` 倍、P→D 传输也变得极其混乱。现有 SGLang Layer-split 虽然按层切分，但无论序列长短都会广播整层已分配 KV 池，且无法与 PP 及 HiCache+MTP 同时共存。CP-KV Sharding 改为**页面正交的无共识块条带化（consensus-free block striping, B=16）**，将 MLA 潜在 KV、DSA 的 `index_k` 以及 MTP 草稿状态统一按块打散到各个 Rank，无需各 Rank 协商元数据，也不破坏上层前缀缓存的 Radix 树结构；读取时，通过 Rank 规整化零置换组装（zero-permute assembly）、动态暂存区和双流跨层预取（dual-stream layer-ahead prefetching），使卡间通信量严格正比于当前活跃前缀长度，并在 128K 长度内将 AllGather 延迟完美掩藏在机内 NVLink 计算背后。因为切分与层解耦，L2 Host HiCache 自然折叠为 `1/N_cp`，且分阶段 P→D 传输精准对齐本地归属块。
3. **关键结论**
   在生产级 **GLM-5.3** 部署上实测：
   - 显存容量方面，HBM 有效容量在 TP8+CP8 下扩增 **6.68 倍**，在 TP4×PP2+CP4 下扩增 **3.30 倍**，CP4 下标称 L1+L2 总容量翻至 **4 倍**。
   - 长上下文首字延迟方面，在 256K–512K NIAH 基准上，相比 SGLang Layer-split 将 L1 TTFT 压降 **2.28–2.43 倍**，L2 TTFT 最高压降 **42.3%**，且在所有冷未命中场景下全面胜出。
   - 多轮会话吞吐方面，相比全 CP 的 P→D Native+HiCache 基线，SLA 并发度提升 **3.5 倍**，峰值输出吞吐提升 **2.14 倍**，同时维持 **98.66%** 的高热缓存命中率。
4. **背景地位**
   与同日发布的 PD Next 师出同门，系统性地补齐了现代推理引擎在“长上下文 CP 加速”与“多层分级缓存（HBM+DRAM+PD 传输）容量效率”之间长期割裂的工程拼图，比 SGLang 现有 Layer-split 更通用且具备更强的并行组合能力。
5. **落地相关性**
   极高。对于在 K8s 上部署超长上下文（128K–512K）MoE/MLA 推理服务、同时开启前缀缓存（HiCache/LMCache）与 MTP 加速的团队，这种无需重构 Radix 树、天然兼容 PP 与 P→D 分阶段传输的块条带化分片方案可直接作为推理引擎改造蓝图。

#### [4]. EvoDP: Capacity- and Prefix-Aware Decode Rank Scheduling for Disaggregated LLM Serving
- 中文译名：EvoDP：面向分离式大模型推理的容量与前缀感知 Decode Rank 调度器
- 链接：https://arxiv.org/abs/2612.26085
- 作者：Zuxi Chen, Yuhuan Zhao, Mo Zhou, Jiawei Liang, Yiting Chen, ..., Chen Tian 等
- 单位：南京大学计算机软件新技术国家重点实验室（State Key Laboratory for Novel Software Technology, Nanjing University）【知名实验室】
- 分类：cs.DC, cs.LG
- 方向标签：AI Infra / 推理调度 / PD 分离与 KV 亲和路由
- 相关度：⭐⭐⭐⭐⭐ (5/5)
1. **核心贡献**
   针对 PD 分离架构下采用数据并行注意力（DPA）的 Decode 实例内部多 Rank 调度难题，提出容量安全且前缀感知的实例内调度器 **EvoDP**，在避免热门 Rank 显存打满卡死请求的同时最大化前缀 KV 复用并保持多 Rank 负载均衡。
2. **原理解析**
   在 PD 分离部署超大模型时，一个 Decode 实例内部往往由多张卡以 DPA 方式组成多个 Rank，每个 Rank 独立管着自己那块有限的 KV Cache。此时流量分发面临类似 K8s 有状态服务路由的经典两难：如果一味按**贪心前缀亲和（Cache-Aware Routing）**把共享系统提示词或热门工具上下文的请求全往同一张卡上送，热门 Rank 很快就会显存爆仓，把后续请求死死堵在本地分配队列里；反之，如果只按 **Token 数量做纯负载均衡**，又会白白丢掉现成的热前缀缓存，逼着 Prefill 节点反复重传海量 KV 状态。EvoDP 相当于在 Decode 实例入口装了一个“懂水位、懂缓存、会泄洪”的精细化二层调度器：首先在控制器层针对异步 Worker 显存水位执行**容量安全准入（capacity-safe admission）**，防止明知放不下还往里塞；其次在有界候选集合内，综合前缀局部性与多维资源负载给首选 Rank 打分；最后当局部热点突发时，协同触发**跨 Rank 溢出（cross-rank spill）**并辅以**队头定向保护（targeted queue-head protection）**，防止排队头部的老请求被新请求饥饿或活锁。
3. **关键结论**
   在 3 台 Prefill 节点 + 2 台 Decode 节点（共 **40 张 H200 GPU**）上部署 **GLM-5.3** 并回放真实生产流量轨迹：
   - 常规生产回放下，EvoDP 相比纯 Token 数均衡削减 **45.6%** 的逻辑 KV 传输流量，4 秒 TTFT 有效吞吐（goodput）提升 **3.9%**；相比纯缓存感知路由将 TTFT P99 尾延迟暴降 **44.6%**。
   - 在 Decode 显存高压场景下，EvoDP 将 4 秒 TTFT 达标率拉升至 **92.0%**（Token 均衡仅 84.3%，纯缓存感知路由跌至 61.5%），同时将 TTFT P99 分别降低 **44.9%** 与 **89.8%**。
4. **背景地位**
   南京大学系统与网络团队在真实 40 卡 H200 大规模 PD 分离生产级环境上给出了清晰痛点与扎实解法，将传统“实例间网关路由”的缓存亲和研究进一步下沉到了 DPA Decode 实例内部的 Rank 细粒度协同调度。
5. **落地相关性**
   极高。目前使用 vLLM/SGLang/Mooncake 搭建大规模 PD 分离集群、并在 K8s Gateway / Envoy / 推理路由层做前缀路由的工程师，常常遇到“开了前缀亲和，热点 Pod/Rank 反而 P99 炸掉”的尴尬，EvoDP 的异步水位准入 + 有界溢出 + 队头保护机制非常容易移植到现有推理路由层。

#### [5]. PruneFS: Regeneration-Aware Filesystem Checkpointing for Coding Agents
- 中文译名：PruneFS：面向编码智能体的可再生感知文件系统检查点机制
- 链接：https://arxiv.org/abs/2612.26545
- 作者：Qi Hu, Yifeng Tang, Lin Zhang, Pengji Zhang, Xin Yao, ..., Heming Cui 等
- 单位：香港大学（HKU）、香港科技大学（HKUST）、卡内基梅隆大学（CMU）、新加坡国立大学（NUS）、山东大学
- 分类：cs.OS
- 方向标签：容器与运行时 / OverlayFS 与存储 / AI Agent 沙箱
- 相关度：⭐⭐⭐⭐⭐ (5/5)
1. **核心贡献**
   针对长程编码 Agent（Coding Agents）频繁执行沙箱文件快照与回滚导致的存储爆炸难题，提出**可再生感知文件系统 PruneFS**，扩展容器最核心的 **OverlayFS**，在统一命名空间内引入非版本化 Sidecar 与内核级写溯源路由，自动将编译产物等可再生文件剥离出快照链路，大幅压缩存储占用且保持工具完全透明。
2. **原理解析**
   在容器化的 Coding Agent 平台（如 SWE-bench 评测池、云端 AI IDE 沙箱）里，Agent 每跑几步就要打一次文件系统检查点，以便试错失败后秒级回滚。但现有做法（整层 OverlayFS 快照或 Btrfs/ZFS 快照）不分青红皂白把每一次改写的文件全存下来，结果编译器反复吐出的 `.o`、依赖缓存、构建中间目录把磁盘撑爆。难点在于：你既不能把构建目录直接删掉（工具还得在同一路径读写它们），又不能靠文件名/路径硬编码猜哪些文件能重算，更不可能每次打快照都问一次 LLM（太慢太贵）。PruneFS 给容器工程师提供了一个极其亲切的解法——直接在 **OverlayFS** 上做手术，在同一个容器挂载命名空间里并排维护两套分支：一套是常规的**受版本化检查点栈（checkpointed stack）**，另一套是**非版本化 Sidecar（unversioned Sidecar）**，选中的文件照常在原路径可读写，但绕开快照历史。为了自动识别“谁是可再生构建产物”，PruneFS 利用**内核钩子（kernel hooks）追踪写溯源（write provenance）**，识别已注册工具链生成的产物并动态更新 Sidecar 路由；同时考虑到路由表膨胀会拖慢文件查找，PruneFS 限制了路由表容量上限，并采用成本感知置换算法，优先把改写最频繁的“脏大户”挡在检查点之外。
3. **关键结论**
   在真实编码 Agent 任务负载上评估：与现有最先进检查点方案相比，PruneFS 平均减少 **77.1%** 的保留存储空间，同时检查点等待耗时略有缩短（仅占总运行时间的 **1.2%**）；发生回滚时极少需要额外触发重建步骤，即便需要重建，其耗时也低于总任务时间的 **1%**。
4. **背景地位**
   港大崔鹤鸣团队联合多所名校，精准抓住当前企业级 Agent 容器沙箱的“高频快照存储放大”痛点，从 Linux OverlayFS 内核原语切入而非在用户态打补丁，对容器存储驱动演进极具启发性。
5. **落地相关性**
   极高。对于基于 containerd/OverlayFS 构建大规模 AI 编程沙箱、强化学习代码执行环境（RL Environment Pool）的基础设施团队，PruneFS 的“受版本化层 + 同命名空间非版本化 Sidecar + 写溯源动态路由”架构几乎可以直接对标容器 snapshotter 插件化改造。

#### [6]. zapOS: A Framework for OS Evolution
- 中文译名：zapOS：面向智能体驱动操作系统策略演化的内核框架
- 链接：https://arxiv.org/abs/2612.26896
- 作者：Aneesh Durg, Yingqi Cao, Arthur Michener Peters, Sujay Yadalam, Aanya Singh, ..., Christopher J. Rossbach 等
- 单位：得克萨斯大学奥斯汀分校（University of Texas at Austin）【知名实验室】、威斯康星大学麦迪逊分校（University of Wisconsin–Madison）【知名实验室】
- 分类：cs.OS
- 方向标签：容器与运行时 / eBPF 与内核扩展 / 操作系统
- 相关度：⭐⭐⭐⭐⭐ (5/5)
1. **核心贡献**
   提出面向 LLM 智能体驱动“策略搜索（policy search）”与运行时策略演化的操作系统设计框架 **zapOS**，围绕“观测—自适应—撤销恢复”闭环，借助 **OQueues（可观测队列）** 与基于安全验证 **eBPF** 的**可替换函数（replaceable functions）**，让内核资源管理策略能针对特定应用与硬件进行安全、低开销的自动化定制与热回滚。
2. **原理解析**
   Linux 等通用内核里埋藏着数百个资源调度、页缓存置换、I/O 预取、锁竞争等启发式策略。学术界早就证明，针对具体应用和硬件特化的策略能吊打通用默认策略，但靠人类内核专家逐个手写和调优根本铺不开。现在 LLM Agent 具备了高速生成、压测并迭代策略代码的能力，但现有内核并不配合：很多策略与底层机制焊死在一起、缺少运行时观测点，而传统的 eBPF 扩展机制（比如 `sched_ext` 等零散钩子）也并非为“高频试错 + 故障秒级回退”的自动化策略搜索而设计。zapOS 在操作系统架构层面抽象出三个一等公民原语：（1）**观测（Observation）**：利用函数边界通过 `OQueues` 跨子系统低开销暴露内核事件与状态；（2）**自适应（Adaptation）**：通过 `replaceable functions` 允许 Agent 用经过验证器校验的 eBPF 程序或受信任内核模块，在运行时热替换指定决策逻辑；（3）**恢复（Recovery）**：结合开发者注解与静态分析，明确界定哪些函数允许被 eBPF 替换，以及当某个实验性策略表现不佳被撤销（revocation）时，哪些内核状态必须被保留或重建，防止内核被 Agent 玩崩。这套机制就像给宿主机内核装上了类似 K8s 控制器式的“金丝雀灰度 + 状态回滚”护栏。
3. **关键结论**
   作者同时在 **Linux** 与 Rust 编写的现代微内核风格操作系统 **Asterinas** 中实现了 zapOS：
   - 基础开销极低：`OQueues` 与可替换函数每次调用仅引入**数十纳秒**开销，对未观测的函数保持**零开销**。
   - 端到端收益显著：借助 zapOS 框架，LLM Agent 自动演化出的特化策略在 Linux 上将 **RocksDB 吞吐量最高提升 3.1 倍**，在 Asterinas 上将 **SQLite P99 尾延迟降低 27%**。
4. **背景地位**
   由 Emmett Witchel、Michael Swift、Aditya Akella、Christopher J. Rossbach 等操作系统顶会（SOSP/OSDI）殿堂级学者联手推出，标志着“AI 自主演化内核（Self-Evolving OS）”从零散的 eBPF Demo 迈向具备系统化安全边界与状态恢复语义的通用 OS 设计模式。
5. **落地相关性**
   高。对于在生产 K8s 宿主机上广泛使用 eBPF（如 Cilium、`sched_ext`、内存/IO 调优）的内核与云原生平台团队，zapOS 在“如何划定安全可替换边界”以及“策略撤销时的内核状态一致性恢复”上的设计，是未来将自主调优 Agent 引入生产节点前必不可少的工程安全底座。

#### [7]. SafeServe: Securing LLM Agents via Introspective Serving
- 中文译名：SafeServe：基于内省式推理服务的大模型智能体安全防护引擎
- 链接：https://arxiv.org/abs/2612.25579
- 作者：Yibo Zhao, Yunze Zhao, Nengneng Yu, Sixian Xiong, Zaoxing Liu
- 单位：马里兰大学帕克分校（University of Maryland, College Park）
- 分类：cs.CR, cs.DC, cs.LG
- 方向标签：AI Infra / LLM 推理安全 / vLLM 与 CUDA Graph 优化
- 相关度：⭐⭐⭐⭐ (4/5)
1. **核心贡献**
   提出内省式大模型推理运行时 **SafeServe**，在不破坏静态 CUDA Graph 捕获和融合注意力算子高性能路径的前提下，将模型内部隐藏状态（hidden states）与页级注意力权重（page-level attention）暴露为一等公民安全信号，并构建出可复用 KV Cache 极速回滚的间接提示词注入防火墙。开源代码：`https://github.com/ProjectDMX/SafeServe`。
2. **原理解析**
   当企业部署能调用外部工具的 LLM Agent 时，外挂的文本级护栏（类似给推理 Pod 挂一个文本审查 Sidecar）面对隐蔽的间接提示词注入（Indirect Prompt Injection）既慢又容易被绕过。其实模型内部激活值早就“察觉”到了异常指令并出现早期抵抗信号，只是到了长上下文多轮推理后半段被恶意上下文带偏了。但在现代推理引擎（vLLM 等）里，想在线读取这些内部信号极难——静态 CUDA Graph 和 FlashAttention 类融合内核为了省显存带宽，算完 Token 就把中间状态直接扔了。SafeServe 直接把安全能力下沉进推理引擎内核：（1）在静态 CUDA Graph 内部运行角色限定（role-scoped）的轻量探针；（2）在融合稠密与稀疏注意力算子内部**按位一致（bitwise-identical）**地捕获页级注意力，并与 KV 前缀块一起跨轮缓存；（3）基于这些原语搭建防火墙：Prefill 阶段标记可疑工具输入，Decode 阶段通过注意力链路把待执行动作精准溯源到早先被标记的 KV 页，滤除模型正常拒绝后再隔离复核，一旦拦截则直接从**最长干净前缀**重放，无需把整个长上下文推倒重算。
3. **关键结论**
   作者在 **vLLM** 与稀疏注意力推理引擎 **BigRabbit** 上实现 SafeServe，并在 27B 与 125B 推理模型上评测：
   - 安全性：将 Agent Security Bench 攻击成功率从无防护时的 **82.5% / 43.1%**（全历史裁判基线为 15.0%–18.1%）大幅压低至 **6.3% / 5.0%**，授权任务的误拦截率控制在 **1.4%** 以内。
   - 性能与开销：正常顺序请求延迟开销控制在 **1.05 倍以内**，压测下保留 **94%–98%** 的峰值吞吐；在 32K 上下文触发拦截恢复时，凭借 **86%** 的 KV 块复用率实现 **3.7 倍**加速恢复。
4. **背景地位**
   开创性地将“模型可解释性安全探测”与“现代推理引擎底层系统机制（CUDA Graph、PagedAttention、Prefix Caching）”深度融合，避免了传统外置护栏模型翻倍烧卡、拉爆 TTFT 的死胡同。
5. **落地相关性**
   高。由于其直接在 vLLM 上开源实现且几乎不损吞吐（保留 94%–98% 峰值），非常值得搭建企业级 Agent 推理网关与多租户安全推理平台的 AI Infra 团队关注和试点。

#### [8]. Beyond KV Isolation: Cross-Tenant Leakage from Shared Speculative Corpora in LLM Serving
- 中文译名：超越 KV 隔离：大模型推理服务中共享投机解码语料库引发的跨租户信息泄露
- 链接：https://arxiv.org/abs/2612.26615
- 作者：Yunlong Lyu, Peng Chen, Hao Chen
- 单位：香港大学（The University of Hong Kong）、独立研究者（Independent Researcher）
- 分类：cs.CR（关键词补充）
- 方向标签：AI Infra / 多租户隔离与安全 / SGLang 与 vLLM 投机解码
- 相关度：⭐⭐⭐⭐ (4/5)
1. **核心贡献**
   首次揭示并实证了多租户大模型推理服务中的一个高危隐蔽泄密通道：即便平台已经严格实现了租户级 KV Cache 隔离，只要开启了基于历史请求的在线投机解码（如 SGLang 的 NGRAM 或 vLLM 的 suffix 模式），共享草稿语料库就能通过**直接返回的投机接受计数器**成为无噪声的跨租户数据泄露信道。
2. **原理解析**
   在多租户 K8s AI 推理集群里，安全工程师通常以为把 Prefix Caching / KV Cache 按 `tenant_id` 隔离开就高枕无忧了。然而为了降低解码延迟，许多推理服务开启了免额外草稿模型的**历史检索式投机解码（history-based speculative decoding）**——引擎在线把实时请求里出现过的 Token 序列存进一个全局共享语料库（如 N-gram 表或后缀树），下次遇到相似前缀就直接猜接下来的草稿 Token。问题在于，这个语料库的更新与检索默认是跨租户共享的！更致命的是，不同于传统需要高精度测延迟、抗噪声极难的时序侧信道攻击，推理引擎往往直接把“本次投机接受了多少个草稿 Token”的计数统计暴露在攻击者自己的响应中。攻击者只需发送精心构造的探针前缀，观察接受率是否异常跃升，就能稳稳反推出隔壁租户刚刚发过的私密内容。
3. **关键结论**
   - 在 **SGLang** 的 NGRAM 投机解码受控实验中，仅凭受害者的**单次请求**（无需管理员重置，也无需受害者重复发请求），攻击者在已知候选集场景下 **30 次连续实验全部（30/30）**精准猜出受害者机密。
   - 在无候选集的盲猜重建场景下，攻击者完整还原出 **7/18（38.9%）** 的合成机密字符串，平均最长公共子串覆盖率高达 **84.6%**。
   - 作者同时在 **vLLM** 的 suffix 投机解码变体中复现了跨租户共享语料影响，证明这是跨主流推理引擎的共性架构隐患。
4. **背景地位**
   为当前火热的多租户推理加速优化敲响了响亮的安全警钟——过去安全研究紧盯 KV Cache 共享与显存残留，本文把攻击面精准拓展到了推理引擎内部各类“在线自适应加速数据结构”（投机语料库、草稿索引等）。
5. **落地相关性**
   极高。运维多租户 SGLang/vLLM 服务的平台团队应立即排查线上配置：要么在多租户池中禁用全局共享历史投机语料或强制按租户/命名空间分片隔离，要么屏蔽面向外部客户端暴露的细粒度投机接受统计字段。

#### [9]. RetroInferV2: A Faster and More Accurate Sparse Attention Engine via Second-Order Estimation and GPU-Centric Fused Execution
- 中文译名：RetroInferV2：基于二阶估计与 GPU 中心融合执行的更快更准稀疏注意力引擎
- 链接：https://arxiv.org/abs/2612.25912
- 作者：Yaoqi Chen, Baotong Lu, Qianxi Zhang, Qi Chen
- 单位：微软（Microsoft）【工业界】、中国科学技术大学（USTC）
- 分类：cs.DC
- 方向标签：AI Infra / 稀疏注意力与 KV 卸载 / CUDA 算子与执行引擎
- 相关度：⭐⭐⭐⭐ (4/5)
1. **核心贡献**
   在微软开源的免训练聚类稀疏注意力引擎 RetroInfer 基础上推出 **RetroInferV2**，算法侧引入不增加额外 Token 拉取的二阶方差修正估计，系统侧打造**全路径可捕获 CUDA Graph 的 GPU 侧并行 CLOCK 缓存管理内核**与**融合稀疏注意力算子**，大幅突破 CPU 侧元数据管理与 HBM 冗余访存瓶颈。开源代码：`https://github.com/microsoft/RetrievalAttention`。
2. **原理解析**
   在超长上下文推理里，把海量 KV Cache 卸载到宿主机 CPU 内存、在 GPU 上按需用向量检索拉回重要 KV 块，是缓解 HBM 焦虑的常用手段。但第一代 RetroInfer 有两个短板：算法上仅靠聚类质心做一阶注意力分数估计，存在残差偏差；系统上则沿用了 **CPU 端管理的 LRU 缓存**来调度 GPU KV 槽位——在高速解码循环中，频繁让 CPU 介入维护链表与换页不仅拖慢节奏，还打断了 **CUDA Graph** 的全路径捕获（就像每次 Pod 调度都得等跨网络 RPC 同步一样）。RetroInferV2 在算法上借泰勒展开利用聚类对角方差做**二阶修正**，无需经 PCIe 多拷一个 Token 就能显著拉高注意力精度；系统上彻底把控制流收归 GPU，实现**并行 GPU 侧 CLOCK 置换内核**替代串行 CPU LRU，打通全路径 CUDA Graph 捕获，再配合**融合稀疏注意力算子**消除中间结果在 HBM 里的来回折腾。
3. **关键结论**
   - 系统底层加速：GPU 侧并行 CLOCK 缓存管理内核提速高达 **7.3 倍**，融合稀疏注意力内核削减注意力计算延迟高达 **81.7%**。
   - 端到端效果：在 RULER 与 LongBench 长文本基准上将与全量注意力的精度差距分别收窄超 **30%** 与 **80%**，同时峰值推理吞吐较初代 RetroInfer 提升最高 **67%**。
4. **背景地位**
   微软研究院系统团队持续打磨“CPU-GPU 异构 KV 卸载 + 稀疏注意力”赛道的最新力作，生动展示了在推理热路径上“消灭 CPU 同步点、把缓存元数据管理搬进 GPU 以换取全路径 CUDA Graph”的系统工程红利。
5. **落地相关性**
   较高。对依赖 CPU 内存承接百万级超长上下文 KV Cache、并受困于 PCIe 带宽与 CPU 调度开销的私有化推理平台，其开源仓库与 GPU 侧 CLOCK 缓存管理设计具备很强的直接参考价值。

#### [10]. Hybrid Inference: Serving LLMs on Local GPUs with SLO-Aware Remote Offloading
- 中文译名：混合推理：面向本地 GPU 与 SLO 感知远程卸载的大模型服务路由
- 链接：https://arxiv.org/abs/2612.26123
- 作者：Glen Liu, Muxin Tian, Yiyu Liu, Zhaoyuan Su, Juncheng Yang
- 单位：哈佛大学（Harvard University）、多伦多大学（University of Toronto）、Snowflake AI Research【工业界】
- 分类：cs.DC
- 方向标签：AI Infra / 混合云推理调度 / SLO 保障与成本优化
- 相关度：⭐⭐⭐⭐ (4/5)
1. **核心贡献**
   正式建模面向“本地自建 GPU 集群 + 远程商业 API 弹性溢出”的**混合推理（Hybrid Inference）**成本最小化与 SLO 保障问题并证明其 NP-Hard 性，随后提出基于校准耗时模型的 SLO 感知路由器 **Nimbus**，并在真实生产编码系统上完成在线验证。
2. **原理解析**
   随着开源权重模型与本地 GPU 性价比大涨，越来越多企业在 K8s 私有集群里自建本地推理池以省下高昂 API 账单。但 Agent 流量极度潮汐化：固定本地 GPU 一遇到突发高峰就疯狂排队、尾延迟炸裂；如果干脆全部切去云端 API 又贵得肉痛；而简单的启发式策略（如队列一满就提前卸载的 Eager，或等超时才踢走的 Lazy）要么误伤成本，要么守不住 SLO。Nimbus 相当于在 K8s 推理网关前部署了一个具备精确排队预测能力的“智能分流阀”：它通过**校准后的耗时模型（calibrated timing model）**实时推算每个新请求如果留在本地 GPU 排队并完成推理是否还能赶上 SLO 截止时间——只要本地算力消化得掉，就死死喂饱本地卡；一旦预测无法按时交付，就精准挑选合适请求提前卸载给远程云端提供商，做到既不浪费一分本地算力，又不让尾延迟雪崩。
3. **关键结论**
   在多组硬件配置、生产流量轨迹回放及真实线上生产流量中评测：
   - 离线与轨迹评测：相比全本地推理，Nimbus 将 SLO 违约率从 **50.3%** 骤降至 **0.23%**；相比全远程调用，节省 **87.3%** 的云端 API 成本；相比最优启发式基线 Eager，远程成本再降 **55.3%** 且 SLO 违约数减少 **5.4 倍**。
   - 真实生产上线：落地生产系统后，SLO 违约率下降 **7.5 倍**，在仅卸载约 **2%** 请求的极低云端开销下，用户端到端编码任务完成速度提升 **2.1 倍**。
4. **背景地位**
   由知名系统/缓存学者 Juncheng Yang 与 Snowflake AI Research 合作完成，切中了当下绝大多数企业“私有化 GPU 打底 + 公有云 API 削峰”的混合 AI Infra 真实部署形态，且少见地给出了真实生产上线数据。
5. **落地相关性**
   极高。这种思路非常契合 K8s Gateway API Inference Extension / 自研 LLM Router 的混合云弹缩改造——与其在突发流量来临时苦等数分钟拉起新 GPU 节点和加载数十 GB 权重，不如用 Nimbus 式准入预测路由器毫秒级把 2% 的波峰精准导流至外部 API。

#### [11]. Jenga: Cheap Memory Compaction, Wherever the Blocks May Fall
- 中文译名：Jenga：无惧物理分布的低成本 Linux 内存整理机制
- 链接：https://arxiv.org/abs/2612.26051
- 作者：Konstantinos Mores, Stratos Psomadakis, Chloe Alverti, Georgios Goumas, Nectarios Koziris
- 单位：雅典国立技术大学（National Technical University of Athens）
- 分类：cs.OS
- 方向标签：操作系统 / 内存管理与 THP / 性能与尾延迟
- 相关度：⭐⭐⭐⭐ (4/5)
1. **核心贡献**
   深入剖析 Linux 内核物理内存整理（memory compaction）在高碎片化宿主机上的性能根因，揭示除块占用率（occupancy）外，页表映射计数（`mapcount`）是决定迁移延迟的关键元凶，并基于 **Linux v6.18** 实现元数据驱动的成本感知内存整理扩展 **Jenga**，让同步缺页期的 2 MiB 透明大页（THP）直接整理真正实用化。
2. **原理解析**
   在长期运行大量容器 Pod、数据库、KV 缓存或虚拟机的高密度 Linux 宿主机上，物理内存很快会碎成“瑞士奶酪”，导致内核无法分配连续的 2 MiB 透明大页（THP），引发严重的 TLB 缺失和尾延迟抖动。传统 Linux 内存整理像两个从内存两端相向而行的盲人扫描器（migration scanner 和 free scanner），顺着物理地址一个个块硬扫，根本不管当前块搬迁起来有多贵。作者发现，搬迁一个 2 MiB 内存块的真实代价不仅取决于里面有多少个已分配页（`occupancy`），更强烈受制于这些页被多少个进程/容器页表共享映射（聚合 `mapcount`，映射越多，反查修改 PTE 与 TLB shootdown 代价越恐怖）。Jenga 像玩“抽积木”一样优先抽最松、最便宜的块：它在页面分配、释放和映射时增量维护一个**按预估整理成本（occupancy + 聚合 mapcount）分桶的索引**，同时彻底**解耦源块选择与目标块放置**，无需线性扫描物理地址空间就能 O(1) 挑出全局最低成本的迁移源块，极大提升了单位时间回收大页连续空间的有效吞吐（compaction goodput）。
3. **关键结论**
   在 **Linux v6.18** 内核中实现并在受控内存碎片化场景下使用内存密集型与延迟敏感型应用评测：Jenga 在碎片化系统上将内存整理有效吞吐（compaction goodput）平均提升 **2.58 倍**，使 TLB 敏感型应用在缺页同步路径上即可持续获得 2 MiB 连续大页，维持稳定高性能。
4. **背景地位**
   直击困扰 Linux 内核十余年的“一开 THP 同步整理就卡死尾延迟，关了 THP 又吃满 TLB Miss”的经典运维痛点，且直接在最新 Linux v6.18 主线内核上落地验证，具备极高的工程说服力。
5. **落地相关性**
   较高。对运维大规模内存密集型 K8s 节点（尤其是混部 Redis、大数据引擎、容器镜像缓存及大模型 Host KV Cache 的节点）的内核研发团队，Jenga 的成本分桶索引与源/目标解耦思路具有直接的上游追踪和定制参考价值。

#### [12]. A Roofline Analysis of Communication in Distributed LLM Inference
- 中文译名：分布式大模型推理通信的 Roofline 性能建模分析
- 链接：https://arxiv.org/abs/2612.26201
- 作者：Quanfeng Lv, He Kong, Kefan Ruan, Kai Ma, Jingguo Ge, Bowei Dai
- 单位：中国科学院信息工程研究所（网络空间安全防御全国重点实验室）、中国科学院大学、北京大学、中国科学院微电子研究所
- 分类：cs.PF, cs.DC
- 方向标签：AI Infra / 性能建模与 Roofline / 集合通信与 MoE 优化
- 相关度：⭐⭐⭐⭐ (4/5)
1. **核心贡献**
   将经典的“计算-访存”二维 Roofline 模型扩展为联合刻画**计算、HBM 访存与网络集合通信**的三维分布式 Roofline 模型，从张量切分、通信模式与数据依赖出发量化分布式大模型推理的真实性能上限，揭示传统单卡 Roofline 严重高估局部算子优化空间的误区，并从理论上证明了 MoE 分发阶段同步栅栏带来的成倍带宽浪费。
2. **原理解析**
   在做推理性能优化时，工程师习惯用单卡 Roofline 看一个算子是算力受限还是 HBM 带宽受限，然后费劲去融合局部算子（比如把 SiLU 和乘法融合成一个 Kernel）。但放到多卡分布式推理（TP 张量并行、EP 专家并行）里，往往折腾半天端到端吞吐却纹丝不动。原因就像微服务链路里拼命压降一个非关键路径节点的 CPU，却没看见后面卡着一条跨机房同步 RPC：当局部算子后面紧跟着跨卡 `AllReduce` 或 `All-to-All` 集合通信时，真正的瓶颈上限早就从 HBM 切到了互联带宽。本文把张量切分方式、通信原语与阶段数据依赖统一纳入 Roofline，精准刻画瓶颈切换拐点；特别针对 MoE 显式打包与重排的 Dispatch 阶段，推导出如果存在**阶段栅栏（stage barriers）**而无法实现通信与内存单趟完全重叠，打满上限所需的网络带宽至少暴涨 3 倍。
3. **关键结论**
   - 在 **Llama-8B** 投影层分析中，计入集合通信后理论性能上限收紧 **5.1–10.4 倍**，实测利用率占真实上限的比例从传统模型误判的 7%–15% 修正为约 **74%**，避免了盲目优化伪瓶颈。
   - 在 **Kimi-K3** 分析中，模型证明“在网络发送前先合并专家输出”能使接收端口理论上限翻倍，且实测吞吐确实超越了独立返回专家的理论极限。
   - 在 MoE 分发阶段，理论证明同步栅栏至少使饱和所需带宽翻 **3 倍**；基于 **GLM** 与 **DeepSeek** 真实路由轨迹回放，中位带宽放大因子分别达到 **5.07 倍**与 **4.56 倍**。
4. **背景地位**
   为分布式大模型推理系统提供了一套严谨且可落地的跨维度性能诊断理论工具，有力解释了为何“通信-计算重叠（overlap）”与“发送前聚合（pre-transmission combine）”在超大规模 MoE 推理中的收益远超孤立的局部算子融合。
5. **落地相关性**
   较高。对负责 AI 集群容量规划、推理框架性能剖析（Profiling）和集合通信调优的工程师，可直接用这套联合 Roofline 思路快速判定当前推理部署究竟卡在 HBM、NVLink/RDMA 还是同步栅栏，避免把研发人力浪费在收益微薄的局部内核微调上。

---

### 其他论文（相关度 ≤2）

> 注：受每日精读上限（12 篇）所限，以下按来源分类归档其余 54 篇候选论文，其中包括若干相关度 3–4 分但未展开精读的高价值候补（已在条目末尾标注）。

#### cs.DC（Distributed, Parallel, and Cluster Computing）
- [2612.25800](https://arxiv.org/abs/2612.25800) **Which vLLM? Baseline Identity and Version Sensitivity in Multi-LoRA Serving Evaluations**（cs.DC/cs.PF，独立研究者）：实测剖析多篇知名论文中多 LoRA 推理的 vLLM 基线配置陷阱与版本敏感性，发现单靠 slot 配置、流式/非流式计时差异及 MPS 守护进程就能把有效吞吐拉出 1.4–7 倍以上差距，并开源复现协议（高价值推理评测候补）。
- [2612.25255](https://arxiv.org/abs/2612.25255) **Auto-KForge: Agentic Kernel Generation for Heterogeneous AI Accelerators**（Gimlet Labs【工业界】）：面向异构加速器的自主编码 Agent 算子生成系统，结合硬件文档技能蒸馏与远端真机验证，在 NVIDIA Blackwell 上生成融合注意力算子达调优 Triton 约 3 倍速度，在 AMD MI350X 上生成 HIP PagedAttention 提升端到端 Prefill 吞吐 35%（高价值算子生成候补）。
- [2612.25179](https://arxiv.org/abs/2612.25179) **AlignDiag: Stage-Aware Multi-Source Diagnosis for Cross-Hardware Training Migration**：面向跨厂商 GPU/NPU 迁移大模型训练时的数值漂移与隐蔽故障定位框架，区分允许漂移与真实故障准确率达 98.61%，多源定位扫描减少 36.0%（高价值跨硬件训练容错候补）。
- [2612.25206](https://arxiv.org/abs/2612.25206) **AscendArena: Can Coding Agents Optimize Production-Grade NPU Kernels?**：发布包含 101 个官方 CANN 库生产级 AscendC 算子的仓库级基准，在昇腾 910B 真机上以综合加速 >1.05 且单用例不退化 ≥0.95 评测 6 套编码 Agent 方案，联合覆盖 59 个算子（高价值 NPU 算子基准候补）。
- [2612.26679](https://arxiv.org/abs/2612.26679) **From Selection to Synthesis: LLM-Guided Tuning of MPI Collectives**（cs.DC/cs.PF）：探索用 LLM 编码 Agent 直接合成面向目标集群的定制 MPI 集合通信实现（SynColl），在 32 节点集群 18 个用例全面超越库最优配置（1.16–17.28 倍，大消息 Allreduce 达 3.96 倍），并在 LUMI 128 节点验证迁移边界（高价值集合通信候补）。
- [2612.25258](https://arxiv.org/abs/2612.25258) **FlowMatch-Parallel: Low-Latency Multi-GPU Temporal Parallelism for Flow Matching Inference**：结合精确度门控 Parareal 流水线（EGPP）与离线异构求解器重平衡规划器加速 Flow Matching 多卡推理，8 卡依赖停顿从 40.04% 降至 0.41%，SD3.5 Large 获 3.19 倍加速（高价值多卡推理并行候补）。
- [2612.25381](https://arxiv.org/abs/2612.25381) **Tailor: Compiling Triton and PyTorch for a Configurable Open GPU**：扩展 VOLT 编译栈以在可配置开源 GPU Vortex 上原生运行未修改 Triton 与 PyTorch（含 5 个 LLM），Triton 算子几何平均提速 3.7 倍、LLM 解码提速 1.19–1.34 倍（高价值编译器候补）。
- [2612.25264](https://arxiv.org/abs/2612.25264) **Waking a Harness-Invoked Agent: A Blocking Receive in a Child Process and the Token Cost of Polling Instead**（cs.SE/cs.DC）：剖析 CLI Harness 多智能体轮询共享日志每小时浪费巨额上下文缓存读取 Token 的成本黑洞，提出不足千行 C99 代码基于 Linux `inotify` 的阻塞子进程唤醒原语，2 ms 唤醒且零空闲模型调用（高价值 Agent 运行时候补）。
- [2612.25183](https://arxiv.org/abs/2612.25183) **SIRCL: Systematic Prompt Design for Single-Inference Root Cause Localization in Microservices**：系统化搜索单次冻结模型推理的微服务根因定位提示词设计，9B 开源模型在 4 个测试集上以 0.596 MRR 超越强基线且大幅省去多轮 Agent Token 开销（高价值微服务 AIOps 候补）。
- [2612.27045](https://arxiv.org/abs/2612.27045) **Scheduler-Aware Evaluation of Job Duration Prediction in HPC Scheduling**：系统揭示 HPC 作业时长预测精度与实际集群调度收益脱节的根因在于高负载下的局部队列重排连锁效应，提出两项调度器感知评估指标（高价值集群调度候补）。
- [2612.26474](https://arxiv.org/abs/2612.26474) **Evolve: An Agentic Framework for Cache Optimization**：利用带确定性正确性门控、多维适应度评分与跨轮知识账本的 LLM Agent 框架自动进化缓存中间件实现与置换策略（高价值缓存优化候补）。
- [2612.25954](https://arxiv.org/abs/2612.25954) **Resource Accounting for AI Verification: A Model of Memory and Link Exhaustion**（cs.CR/cs.DC）：形式化建模用于审计云端 GPU 算力诚实性的内存耗尽与链路耗尽计时挑战机制，在 H100 上本卡计时可检出低至 1% 的数据偷偷卸载至主机内存。
- [2612.25435](https://arxiv.org/abs/2612.25435) **Agent Identity Fabric (AIF): A Distributed Trust Architecture for Agentic AI**（cs.CR/cs.DC）：面向工具调用型 Agent 的分布式信任网关，串联 mTLS、DPoP、Hyperledger 账本委托链校验与参数级策略控制，实测中介延迟 7.2–8.0 ms。
- [2612.25237](https://arxiv.org/abs/2612.25237) **Dynamic LLM Routing: When to Admit a New Model?**：针对动态 LLM 路由盲目接入新模型导致系统整体准确率倒退的问题，提出结合历史池与自仿真双重证据的准入过滤器 $E^2$-Filter。
- [2612.25465](https://arxiv.org/abs/2612.25465) **From Code to Weights: LLM-Assisted Synthesis of Programmable Neural Circuits for Cloud Resource Management**：探索由 LLM Agent 无需训练直接合成定权神经电路来复现确定性云负载放置算法，并分析 GPU 驻留加速与显存压缩效果。
- [2612.25551](https://arxiv.org/abs/2612.25551) **Observability for Federated Systems of Systems: Lessons from a Space Domain Awareness Experiment**：总结美国太空军百余机构参与的联邦事件驱动系统可观测性一年运维经验（Arc Twin/Compliance/Tracer/Monitor）与五条通用架构教训。
- [2612.25885](https://arxiv.org/abs/2612.25885) **Foundations of State Replication Without a Change Log**（cs.DB/cs.DC）：研究无变更日志（CDC）前提下仅靠分页普通读查询实现副本状态复制、并发修正与防止删除记录复活的理论边界与工程指南。
- [2612.25200](https://arxiv.org/abs/2612.25200) **Text Editing with Character IDs: Collaboration Made Simple**（cs.DB/cs.DC）：主张用不可变字符 ID 替代数组下标作为文本编辑器数据模型，以极简服务端调和实现协同编辑（去中心化变体等价于 RGA CRDT）并开源 TypeScript 库 Articulated。
- [2612.25218](https://arxiv.org/abs/2612.25218) **Orbital AI over Space Computing: Opportunities, Challenges, and Sustainable Architectures**：提出面向低轨巨型星座与未来 6G 的轨道原生 AI 与辐射自适应星地协同计算连续体架构愿景。
- [2612.25876](https://arxiv.org/abs/2612.25876) **WOS+: Wait-for-Optimal-Set for Wireless Federated Learning**：针对无线无人机联邦学习动态优化每轮聚合截断时间与通信资源块/功率联合分配，缓解掉队者与陈旧梯度矛盾。
- [2612.26614](https://arxiv.org/abs/2612.26614) **Federated Learning Beyond Training: From Keeping Data Local to Keeping Decisions Private**（cs.LG/cs.DC）：将联邦学习视角从训练期数据本地化拓展至基础模型时代的数据源调度覆盖及推理期决策隐私泄露刻画。
- [2612.26067](https://arxiv.org/abs/2612.26067) **Equilibrium-Aware Orchestration of Shared XR State over Programmable In-Network and Edge Computing**（cs.NI/cs.DC）：利用势博弈均衡协调与异步 MARL 联合编排多用户 XR 的可编程网内聚合与边缘计算资源，降低下行能耗 41.6%。
- [2612.25959](https://arxiv.org/abs/2612.25959) **Scalable Parallel Branch-and-Cut for Combinatorial Optimization with Linear Side Constraints via Decision Diagrams**（math.OC/cs.DC）：面向带一般线性边约束组合优化的并行决策图分支定界框架，32 核上实现近线性扩展并大幅领先 FiberSCIP。
- [2612.26766](https://arxiv.org/abs/2612.26766) **gncSolids4Foam: A Zero-Dependency, Bitwise-Verified GPU-Native Finite Volume Solid Mechanics and Incompressible FSI Suite**（cs.CE/cs.DC）：零外部依赖、0-ULP 按位对齐上游 OpenFOAM 的原生 CUDA 固体力学与流固耦合求解套件。
- [2612.26621](https://arxiv.org/abs/2612.26621) **Dependency-based framework for assessing the partitionability of dynamic agent-based economic models**：构建面向动态随机交互经济体仿真的依赖可分区性评估框架。
- [2612.25460](https://arxiv.org/abs/2612.25460) **Wait-Free Solvability of General Tasks and a New Proof of the Renaming Dichotomy**：给出一般有色分布式任务无等待可解性的拓扑分段线性映射充要刻画，并统一证明重命名二分定理。
- [2612.26606](https://arxiv.org/abs/2612.26606) **Matrix-based information spreading over the binary field: Applications to self-stabilizing ranking and leader election**：在群体协议模型下提出二元域矩阵行变换信息传播技术，改进自稳定领导者选举的高概率时间与状态数界。
- [2612.26328](https://arxiv.org/abs/2612.26328) **The exact optimum for 2-coloring cycles in one round**：给出有向环上一轮随机 2 着色最小单色边期望比例的精确解析最优解及机器检验下界证明。

#### cs.OS（Operating Systems）
- [2401.10582](https://arxiv.org/abs/2401.10582) **Exploiting Kubernetes' Image Pull Implementation to Deny Node Availability**（cs.CR/cs.OS，注：2024 年论文今日跨类至 cs.OS；FBK & 特伦托大学）：揭露 K8s 与 CRI-API 解耦导致控制面无法监控镜像拉取资源消耗的 DoS 漏洞（可打满工作节点 95% CPU 并阻断新镜像拉取），提出基于 **eBPF** 的缓解原型 MAGI（高价值 K8s CRI/eBPF 候补）。
- [2612.26400](https://arxiv.org/abs/2612.26400) **Benchmarking the Energy of Successful AI Goals on the NVIDIA GB10: Readings, Trust and a Public Leaderboard**（cs.PF/cs.OS）：推出 A-LEMS 与 GB10Bench（1,655 项 AI 目标），实测发现 Agent 达成单个成功目标耗电为单次调用的 3.6–5.1 倍，且 DCGM GPU 读数与整板输入功耗存在 3 倍以上鸿沟（高价值能耗评测候补）。
- [2010.06356](https://arxiv.org/abs/2010.06356) **Automated Reasoning and Detection of Specious Configuration in Large Systems with Symbolic Execution**（cs.SE/cs.OS，注：2020 年论文今日跨类至 cs.OS）：提出利用选择性符号执行自动识别合法却触发慢路径的“似是而非性能误配置（specious configuration）”的工具 Violet。
- [2612.27088](https://arxiv.org/abs/2612.27088) **Exploring Natural Language Interfaces for Storage Systems**：提出包含 200 个 CRUD 用例的自然语言存储接口基准 NLSB，评估生成式 AI 充当存储前端时的语义准确性短板。

#### cs.PF（Performance）
- [2612.25224](https://arxiv.org/abs/2612.25224) **Wenbo: Scaling Agent Reasoning via Dynamic DAG Scheduling**（上海交通大学 & 纽约大学）：针对 Agent 推理任务固定绑定 GPU/CPU 引发的资源碎片问题，提出将推理图转为可执行 DAG 并在共享异构算力上动态调度的开源系统 Wenbo（`github.com/wenbo-project/wenbo`），真实负载吞吐超 Flash-Searcher 2–4 倍（高价值 Agent 调度候补）。
- [2612.27039](https://arxiv.org/abs/2612.27039) **ExpertFetch: An Autonomous Engine for Predictive Prefetching and Deterministic Caching in LLMs**（cs.AR/cs.PF）：在 GPU L2 旁设计自治专家预测与确定性驻留缓存硬件单元，BurstGPT 轨迹仿真显示平均 TTFT、TPOT 和端到端延迟分别降 29.4%、40.2% 和 37.5%（高价值 MoE 体系结构候补）。
- [2612.25546](https://arxiv.org/abs/2612.25546) **Joint Routing and Reasoning-Budget Optimization for Heterogeneous LLM Services**（cs.NI/cs.PF）：将异构推理服务器建模为 M/G/1 队列，提出交替全局优化算法联合求解静态/队列感知路由概率与每类任务的思考 Token 预算。
- [2612.22965](https://arxiv.org/abs/2612.22965) **Client-Side Measurement of Free-Tier LLM Inference: Server-Side TTFT Tails and Reasoning Overhead across Three Providers**（cs.DC/cs.PF）：基于 6,604 条客户端探测样本剖析 Groq/Gemini/Mistral 免费推理层 429 限流归因、思考前缀延迟与长尾 TTFT，给出剥离自触发配额耗尽的实测取证方法论。
- [2612.26647](https://arxiv.org/abs/2612.26647) **Performance Evaluation of VibeCodeHPC with a Supervisor LLM**：评测在多智能体 HPC 代码自动调优系统 VibeCodeHPC 中引入监督 LLM 规划搜索轮次对 GEMM/NAS-CG/Himeno 基准的加速效果。
- [2612.25188](https://arxiv.org/abs/2612.25188) **Virtualized Multicore RISC-V-on-RISC-V Parallel Simulation with SystemC-TLM 2.0**：结合轻量 Hypervisor HypeRS 实现同构 RISC-V 宿主机虚拟化原生仿真，比低主频 3.3 倍条件下仍超 x86 QEMU 仿真 10.8 倍。
- [2612.26721](https://arxiv.org/abs/2612.26721) **Remask to Repair: Efficient Test-Gated Edit-First Code Repair for Diffusion and Autoregressive Models**（cs.CL/cs.PF）：提出测试门控的“先局部编辑、失败再重写”代码修复级联策略 RtR，显著压降扩散与自回归模型单 Bug 修复前向步数与耗时。
- [2612.25227](https://arxiv.org/abs/2612.25227) **Maven Build Processes of the Model-Driven IIoT Platform oktoflow - A Performance Analysis**：剖析开源工业物联网平台 oktoflow 的 Maven 持续集成构建瓶颈并提速 22%–70%。
- [2612.25157](https://arxiv.org/abs/2612.25157) **Code-Aware Interleaver Metrics for Burst-Error Channels: Taxonomy and Validation on a Provenance-Governed Benchmark**：在 102 万条突发错误信道试次上验证并分类 19 种交织器设计指标，提出高相关性的 `giniLoad`。

#### cs/new 关键词补充（非 cs.DC/OS/PF 主类）
- [2612.26063](https://arxiv.org/abs/2612.26063) **LeakChain: Detecting Sensitive Data Leakage Across Distributed Serverless Applications**（cs.CR）：结合 IaC 模板触发语义与 CodeQL 污点分析追踪 AWS Lambda 跨函数/跨云服务的密钥与敏感数据泄露，实测真实 GitHub 项目中 44.2% 的泄露跨越了函数或服务边界（高价值 Serverless 安全候补）。
- [2612.25364](https://arxiv.org/abs/2612.25364) **Testing Agent Updates Against Saved Checkpoints: Detecting and Repairing Misassigned Results**（cs.SE）：揭露 LangGraph 工作流更新调整派发顺序后在断点恢复时引发子任务结果错配的静默 Bug，并利用既有检查点主题溯源实现零重算修复（高价值 Agent 容错候补）。
- [2612.27041](https://arxiv.org/abs/2612.27041) **GXSplat: High performance GPU accelerated 3DGS-based X-ray imaging**（cs.CV）：面向透射 X 射线 CBCT 的 3D 高斯泼溅 CUDA 前向渲染重构，移除深度排序并结合 AccuTile 剔除提速 3–4.5 倍。
- [2612.25334](https://arxiv.org/abs/2612.25334) **GPU Multigrid Preconditioning for Mixed Variational FEM with Frictional Contact**（cs.GR）：面向带摩擦接触混合有限元仿真的 GPU 多重网格预条件求解器 MixedMG。
- [2612.25430](https://arxiv.org/abs/2612.25430) **ReCache-GPIS: Realization Caching for Fast GPU Path Tracing of Stochastic Geometry**（cs.GR）：面向随机隐式表面路径追踪的 GPU 共享样本实现缓存与自适应切片渲染。
- [2612.25612](https://arxiv.org/abs/2612.25612) **Inferred Shading: GPU-Guided Neural Rendering**（cs.GR）：利用 GPU 光栅化可见性缓冲驱动神经网络实时推断复杂 3D 纹理与光影。
- [2612.26494](https://arxiv.org/abs/2612.26494) **Q-MORBO-Mix: A Hybrid Quantum-Classical, GPU-Accelerated Framework for High-Dimensional, Low-Data, Mixed-Variable Multi-Objective Bayesian Optimization**（cs.LG）：面向高维混合变量多目标贝叶斯优化的 PyTorch CUDA 混合量子-经典求解框架。
- [2612.25595](https://arxiv.org/abs/2612.25595) **Solving Large-Scale Production Scheduling Tasks with a Coherent Ising Machine**（cs.ET）：利用 50,256 自旋相干伊辛机求解大规模生产分配与作业调度问题并与 Gurobi 对比。
- [2612.26156](https://arxiv.org/abs/2612.26156) **DiffuSchEd: Encoder-only Diffusion for Job Shop Scheduling in Latent Solution Space**（cs.LG）：基于隐空间离散扩散的仅编码器车间作业调度（JSSP）求解框架。
- [2612.26977](https://arxiv.org/abs/2612.26977) **PAWM+: A Policy-Agnostic Plug-in World Model for Generalist Production Scheduling via Latent Action Imagination**（cs.LG）：通过广义析取图与潜在动作想象构建可跨 JSSP/FJSP/FFSP/PFSP 通用的插件式生产调度世界模型。
- [2612.25262](https://arxiv.org/abs/2612.25262) **Decodable Is Not Clusterable: Lessons from Self-Supervised Spike Sorting**（cs.NE）：面向未知神经元数量神经尖峰分类的自监督防坍塌表征与在线聚类方法。
- [2612.26906](https://arxiv.org/abs/2612.26906) **Density Gradient-Guided Clustering (DGGC): Learning Reusable Neural Potentials for Mode Seeking in High Dimensions**（cs.LG）：通过对比密度比估计重建标量对数密度势函数以实现高维无预设簇数模态寻优聚类。
- [2612.27002](https://arxiv.org/abs/2612.27002) **The Blessing of Low Dimensionality for $(k, z)$-Clustering**（cs.CG）：给出固定低维欧氏空间下连续 $(k, z)$-聚类的确定性亚指数时间精确分治算法。

---

### 今日趋势小结

1. **超大规模稀疏 MoE 推理正从“粗放 PD 分离”迈向“全局统一 KV 池 + 细粒度 Rank/分片协同”**：今日四篇高分论文（**PD Next**、**CP-KV Sharding**、**EvoDP**、**Distributed Inference Roofline**）形成极强共振——在 700B–1.6T 级稀疏注意力 MoE + 长上下文时代，简单照搬静态 PD 分离或 CP 全量复制都会撞上 HBM 容量墙与热点 Rank 队头阻塞。前沿实践正迅速收拢到三条工程主线：机内通过 CUDA Graph 边界协议级抢占复用专家权重、跨层正交条带化折叠 L1/L2 KV 冗余、以及基于实时水位感知的 DPA Decode Rank 溢出调度。
2. **多租户与 Agent 推理安全正式深入引擎内核与微架构数据结构**：仅靠外挂网关和 KV 隔离已守不住生产防线。**Beyond KV Isolation** 揭示了 SGLang/vLLM 共享投机解码语料库带来的零噪声跨租户数据泄露；**SafeServe** 则反向演示了把安全探针与页级注意力审计塞进静态 CUDA Graph 与融合算子，既能将间接提示词注入压降十倍，又能复用 86% KV 块实现极速回滚。
3. **从容器存储到内核策略，底层基础设施全面适配“AI Agent 一等公民”与声明式状态安全**：面对高频试错的编码 Agent，**PruneFS** 直接改造 OverlayFS 引入非版本化 Sidecar 与写溯源，把检查点磁盘账单砍掉 77.1%；**zapOS** 用 `OQueues` + eBPF 可替换函数为 LLM 自主演化 Linux/Asterinas 内核策略立下安全与回滚规矩；而 **DRACheck（No Capacity Resurrection）** 则为 Kubernetes 下一代异构设备基石 DRA 补上了最关键的“可变库存 vs. 持久化分配语义”防超卖防线。
