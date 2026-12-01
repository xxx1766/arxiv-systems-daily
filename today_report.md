## arXiv 系统方向日报 · 2026-12-01

### 今日概览

> **数据源**：cs.DC（41 篇）/ cs.OS（5 篇）/ cs.PF（5 篇）新提交与交叉列表 + cs/new 关键词回捞，去重后共收集 73 篇候选论文。
> **入选深读**：12 篇（从高相关度论文中精选 Top 12 展开精读），其余 61 篇列入「其他论文」。

**今日必读**：
1. **Ambar**：UT Austin 与 Meta 提出面向 Agentic AI 沙箱的分层内存与硬件卸载压缩管理器，解决工具等待期内存空转困局，单机 Agent 并发密度提升 5.9 倍、CPU 利用率提升 5.0 倍。
2. **SOMA**：Clusy Inc. 实现跨异构运行时的有状态 Python 会话事务级实时迁移，无须周期性 Checkpoint，生产 Spot 实例作业平均降本超 41%，双会话共享 GPU 利用率从 50% 升至 90%。
3. **Synthesized OS-Level Scheduling**：基于 Linux `sched_ext` 与强化学习自动合成 Serverless CPU 调度策略，可在部署期灵活调节延迟与运行时成本的 Pareto 最优权衡，论文已录用 ACM SoCC '26。
4. **Pacemaker**：面向长程 Agentic RL 的进度驱动训练-推理协同编排框架，以完整采样组交付率为核心闭环调控准入、状态保护与 GPU 切分，64 卡 H200 实测吞吐提升 1.30–1.84 倍。
5. **Unimatch**：Tencent 与上海交通大学 IPADS 等通过结构与算术消除重构并行归约，让 LLM RL 训练与推理引擎在各自最优并行配置下实现按位一致，消除训练崩塌且零吞吐损失。

---

### 逐篇解读

#### [1]. Ambar: Memory Management for Agentic AI Sandboxes at Scale

- 中文译名：Ambar：面向大规模 Agentic AI 沙箱的内存管理
- 链接：https://arxiv.org/abs/2611.35212
- 作者：Yigit Kemal Can, Pratyush Patel, Neha Gholkar, Hasan Maruf, Apostolos Kokolis, Jovan Stojkovic
- 单位：The University of Texas at Austin, Meta【工业界】
- 分类：cs.OS, cs.AI, cs.AR
- 方向标签：容器与运行时 · Agent 沙箱 · 内存分层与超卖 · 混部密度
- 相关度：⭐⭐⭐⭐⭐（5/5）

1. **核心贡献**
   针对大规模 Agentic AI 工具执行沙箱中“CPU 短时突发、内存长期占坑”导致整机算力利用率被内存容量锁死的痛点，提出感知 Agent 行为的内存管理器 Ambar，联合调度内存分层（CXL/SSD）与压缩，在几乎不增加尾延迟的前提下大幅提升单机沙箱混部密度。
2. **原理解析**
   - **问题根源**：AI Agent 在沙箱里跑代码/工具往往只有短短一瞬间的 CPU 突发，随后便陷入等待 LLM 推理或用户输入的空闲期，但容器/沙箱的内存却像“占着茅坑不拉屎”的 Pod 一样死锁在 DRAM 里，导致宿主机 CPU 闲置却塞不下更多沙箱。
   - **空闲预测 + 收益权衡**：Ambar 在内存承压时动态预测每个沙箱的空闲窗口，对比“腾出的本地内存收益”与“未来工具恢复执行前的换回/解压开销”，再决定对哪些沙箱做冷分层、压缩或双管齐下。
   - **三大工程优化**：（i）高效快照机制；（ii）热页追踪（hot-page tracking），减少状态保存量并在下次工具恢复时按需急切恢复（eager restore）真正要用的内存页；（iii）将数据搬运与压缩卸载到硬件加速器，避免抢占新 Agent 的 CPU 周期。
3. **关键结论**
   与传统框架相比，Ambar 将单台服务器支持的并发 Agent 数量提升了 5.9 倍，CPU 利用率提升了 5.0 倍，同时将 Agent 的 P99 延迟增幅控制在 6.3% 以内。
4. **背景地位**
   随着代码 Agent 与工具调用工作流爆发，沙箱底座的内存容量墙已成云厂商最头疼的成本瓶颈。Meta 与 UT Austin 联合给出了从 OS 内存管理层而非单纯静态缩容切入的系统解法，与近年 CXL 分层内存及硬件压缩趋势高度契合。
5. **落地相关性**
   对构建 Agent 代码沙箱（Kata/Firecracker/gVisor/容器池）与负责 K8s 节点超卖的团队极有参考价值。即便暂无 CXL 硬件，其“空闲时长预测 + 热页增量恢复”思路也可直接借鉴于容器内存 cgroup 回收与 zswap/zram 调优。

---

#### [2]. SOMA: Transactional Migration of Live Python Sessions Across Heterogeneous Runtimes

- 中文译名：SOMA：跨异构运行时的活跃 Python 会话事务级实时迁移
- 链接：https://arxiv.org/abs/2611.35142
- 作者：Eldar Hasanov, Ju Lin, Mohamed Fouzil Ali Syed Ali
- 单位：Clusy Inc.【工业界】
- 分类：cs.DC
- 方向标签：容器与运行时 · 实时迁移 · 异构调度 · Spot 容错 · GPU 共享
- 相关度：⭐⭐⭐⭐⭐（5/5）

1. **核心贡献**
   提出 SOMA——一种面向有状态 Python 工作负载（如 Notebook、长时作业）的会话级迁移抽象，无需周期性 Checkpoint 或从头重算，即可将内存状态与执行权在异构运行时/硬件之间按事务语义安全搬迁。
2. **原理解析**
   - **传统痛点**：跑了几个小时的 Python 训练或交互会话深度绑定在当前容器进程里；一旦节点要被 Spot 回收、显存 OOM 或硬件规格不匹配，要么靠定时写大体积 Checkpoint 拖慢性能，要么重头再来。
   - **Capsule 封装 + 事务提交**：就像把一个正在运行中的 Pod 的内存命名空间、打开的文件、环境变量以及对象和存储依赖关系打包成一个可移植“胶囊（Capsule）”，再以事务方式把执行权移交到目标运行时。对于计划内迁移，已确认的工作零丢失；一旦迁移中途失败回滚，源端仍继续无缝提供服务。
3. **关键结论**
   该底层胶囊机制已在 Clusy 生产环境支撑超过 1.5 万个 Notebook 会话和 2,000 多个 Python 作业：生产 Spot 作业相比同等按需实例平均节省超过 41% 的计算成本；按作业阶段动态匹配异构硬件可削减高达 70% 的实测成本；两个会话共享同一张 GPU 时训练利用率从 50% 提升至 90%，遇到 OOM 时还可直接迁移到更大显存的 GPU 继续运行。
4. **背景地位**
   相比容器通用的 CRIU 进程级整包 Checkpoint/Restore（常因 GPU 上下文、挂载路径和异构环境差异而失败），SOMA 在 Python 会话与对象层构造轻量化可移植边界，是云原生 AI 开发环境与 Spot 弹性算力调度的重要演进方向。
5. **落地相关性**
   对维护云上 Jupyter/Notebook 平台、K8s Spot GPU 节点池以及需要应对动态混部抢占的工程团队非常实用，可直接用于支撑“小卡起跑、OOM 切大卡”或“低谷共享 GPU、高峰独占迁移”的弹性调度策略。

---

#### [3]. (Near-)Pareto-Optimal Synthesized OS-Level Scheduling for Serverless Systems

- 中文译名：面向 Serverless 系统的（近）Pareto 最优合成操作系统级调度
- 链接：https://arxiv.org/abs/2611.35986
- 作者：Yuxuan Zhao, Zhao Yang, Weikang Weng, Vincent François-Lavet, Rob van Nieuwpoort, Alexandru Uta
- 单位：Leiden University, VU Amsterdam（已录用 ACM SoCC '26）
- 分类：cs.DC, cs.OS, cs.LG
- 方向标签：容器与运行时 · Serverless/FaaS · Linux 内核 · sched_ext · CPU 调度
- 相关度：⭐⭐⭐⭐⭐（5/5）

1. **核心贡献**
   摆脱传统内核调度器（CFS/EEVDF）或手工启发式在“函数延迟”与“运行时资源效率”之间只能二选一的固定僵局，提出用强化学习自动合成 OS 级 CPU 调度策略，并借助 Linux `sched_ext` 框架落地到真实内核中，允许运维在部署期按需滑动选择不同的 Pareto 最优工作点。
2. **原理解析**
   - **困境**：Serverless 平台往往直接沿用 Linux 通用的 CFS 或 EEVDF 调度器，但在高密短函数混跑时，要么过度抢占保了低延迟却把 CPU 缓存和切换成本打穿，要么保了吞吐却让短函数在就绪队列里饿出长尾。
   - **RL 合成 + sched_ext 挂载**：作者把核心分配（core assignment）、抢占时机（preemption）和负载均衡（load balancing）抽象为可学习策略，在不同的延迟-成本奖励函数下训练多套策略，并编译成 eBPF 调度器通过 Linux `sched_ext` 热插拔进内核运行，无需重编内核即可在运行时切换“偏向极低延迟”或“偏向极致省核”的调度风格。
3. **关键结论**
   在多核服务器及代表性 Serverless 工作负载上的实测表明，合成调度器与通用 Linux 调度器（CFS、EEVDF、FIFO）及现有 Serverless 感知调度器相比极具竞争力，且能覆盖近乎连续的延迟-效率权衡曲线；其中多个工作点能够**同时**降低函数执行延迟与运行时成本。
4. **背景地位**
   Linux 6.12 正式合入 `sched_ext` 后，将 AI/RL 合成的定制调度策略安全注入生产内核正成为 OS 与云原生交叉领域最火热的方向之一，本文是将其推向 Serverless 多目标权衡并在 SoCC '26 落地的代表作。
5. **落地相关性**
   如果你在维护高密度 FaaS 容器节点、网关或对延迟敏感的微服务混部集群，可以直接关注 `sched_ext` 生态——无需侵入业务代码或重启节点，就能按节点池 SLA（在线延迟敏感池 vs 离线高密池）下发不同 eBPF CPU 调度器。

---

#### [4]. Pacemaker: Keeping Training Fed in Long-Horizon Agentic RL via Progress-Driven Training-Rollout Co-Orchestration

- 中文译名：Pacemaker：通过进度驱动的训练-推理协同编排保障长程 Agentic RL 持续供料
- 链接：https://arxiv.org/abs/2611.37166
- 作者：Songyun Qu, Yongzhi Xu, Tao Wu, Yijie Chen, Xiaowei Zhu, Zhenxuan Pan
- 单位：论文未直接注明单位（第一作者联系邮箱为 antgroup.com，推测与蚂蚁集团相关【工业界】）
- 分类：cs.DC
- 方向标签：AI Infra · 训练系统 · Agentic RL · GRPO · 训推共置编排
- 相关度：⭐⭐⭐⭐⭐（5/5）

1. **核心贡献**
   针对长程多轮工具交互的 Agentic 强化学习（如 GRPO）中由交互深度和工具耗时差异引发的“双层长尾”问题，提出以“完整采样组交付速率（Groups/s）”为闭环控制信号的训练-Rollout 协同编排框架 Pacemaker，消灭 Rollout 尾延迟空等与训练侧饥饿气泡。
2. **原理解析**
   - **双层长尾困局**：GRPO 需要同组采样全部完成才能做组内相对计算，组内只要有一个慢请求（straggler）就会卡死整组；跨组完成时间参差不齐又会让下游 Trainer 间歇性“断粮”。现有框架只看推理负载指标做回填或腾挪 GPU，容易造成低 batch 尾解码空转、状态重算和全局栅栏卡顿。
   - **三层联动闭环（L1–L3）**：
     - **L1 水位门控动态准入**：腾出槽位时按水位线回填新请求防止 KV Cache 抖动（thrashing），并在回收 Rollout GPU 时有选择地把“快跑完的组”迁移走，保住已累积的多轮进度；
     - **L2 组优先级时空调度**：优先推进离组屏障最近的请求，并协同保护 KV Cache 与 Mamba 状态，配合自适应 Prefill 批处理；
     - **L3 覆盖度驱动的资源切分**：只要预测分段训练阶段能够掩盖剩余尾部 Rollout 耗时，就提前拉起初始训练分片，把 GPU 空泡填满。
3. **关键结论**
   在 64 张 NVIDIA H200 GPU 上对 124B 参数量的混合线性注意力（KDA/Mamba）-MoE 大模型进行评测，Pacemaker 相比 QwenGyre、AReaL 和 veRL 实现了 1.30 倍至 1.84 倍的端到端吞吐加速，且模型收敛精度无任何退化。
4. **背景地位**
   随着大模型后训练从单轮问答转向多轮代码/工具 Agentic RL，Rollout 与 Training 之间的资源抢占和长尾同步已成为集群 GPU 利用率的最大杀手，本文是针对混合注意力 MoE 大模型在百卡级集群上解决该瓶颈的代表性系统工作。
5. **落地相关性**
   对正在 K8s / Ray 上搭建 GRPO/RLHF 训推一体集群的 AI Infra 团队极具参考价值——传统“Rollout 全跑完再切给 Trainer”的粗粒度编排必须升级为“以完整 Group 交付率驱动的细粒度抢占与分段重叠”。

---

#### [5]. Different Parallelism, Same Bits: Bitwise-Consistent LLM Reinforcement Learning with Unimatch

- 中文译名：不同并行度，相同比特位：基于 Unimatch 的按位一致 LLM 强化学习
- 链接：https://arxiv.org/abs/2611.37869
- 作者：Honglin Zhu, Tong Xin, Jingsheng Yan, Yingming Mao, Jiaping Cao, ..., Haibo Chen 等
- 单位：Tencent【工业界】, Institute of Parallel and Distributed Systems (IPADS), Shanghai Jiao Tong University【知名实验室】, Xi'an Jiaotong University, Shanghai Innovation Institute
- 分类：cs.DC
- 方向标签：AI Infra · 训练系统 · RL 一致性 · 并行策略 · 数值确定性
- 相关度：⭐⭐⭐⭐⭐（5/5）

1. **核心贡献**
   揭示大模型强化学习中“训练-推理不一致（TIM）”的真正元凶并非并行本身，而是并行中的**非结合性浮点加法归约**；提出 Unimatch，在不强迫 Rollout 引擎和 Trainer 妥协采用相同 batch size 或相同并行度（DP/TP 等）的前提下，实现跨引擎按位完全一致的概率计算。
2. **原理解析**
   - **传统两难**：LLM RL 会在 Rollout 推理和 Trainer 训练阶段各算一遍 token 概率；因为浮点数加法不满足结合律，两套引擎并行切分和归约顺序不同就会算成不同的 bit，进而引发训练崩塌。以前要么硬绑死两边配置和归约顺序（吞吐最高暴跌 91%），要么靠算法侧硬抗（每步慢 47% 且仍有误差）。
   - **Unimatch 的两招破局**：（i）**结构消除**：改变计算切分方式，让每张 GPU 直接算出完整输出元素，跨卡归约退化为纯粹的 `gather` 拼接而完全不需要加法；（ii）**算术消除**：必须做累加的归约场景，将归约运算转化为满足结合律的定点数/整数加法（integer addition）。这样两边各自跑自己最快的并行策略，算出来的 bit 却一模一样。
3. **关键结论**
   在保持推理和训练引擎各自独立最优配置的同时，Unimatch 取得了与未修改原生引擎几乎持平的步长性能（0.98–1.04 倍 step time）并实现按位完全一致。在 Qwen3-30B-A3B 的 300 步 RL 训练中，原生引擎无论是否开启常见算法缓解均发生训练崩塌，而 Unimatch 全程稳定持续提升。
4. **背景地位**
   RL 训练-推理数值偏移（TIM）是近几个月大模型后训练稳定性讨论的焦点（如 MoE 路由漂移、低精度不一致等）。Unimatch 从系统并行与数值归约根因入手，彻底打破了“要吞吐还是要确定性”的死结。
5. **落地相关性**
   在异构或独立扩缩容的训推分离 RL 集群中，Rollout 池（偏低延迟/小 TP）与 Training 池（偏高吞吐/大 DP+PP+EP）往往无法使用相同并行配置；Unimatch 提供了系统层无痛消除数值偏差的新思路。

---

#### [6]. Mind the Gap: Minimizing Bubbles in Pipeline-Parallel LLM Serving

- 中文译名：消除气泡间隙：最小化流水线并行 LLM 推理中的流水线气泡
- 链接：https://arxiv.org/abs/2611.36722
- 作者：Youhe Jiang, Yi Xu, Haoran Wu, Zhan Shu, Ehsan K. Ardestani, Adnan Aziz
- 单位：论文未注明
- 分类：cs.DC
- 方向标签：AI Infra · 推理系统 · 流水线并行 · PD 分离 · 投机解码
- 相关度：⭐⭐⭐⭐⭐（5/5）

1. **核心贡献**
   针对大模型超出单机紧耦合 GPU 组（PCIe 或跨机 NVLink）不得不启用流水线并行（PP）推理时吞吐被各类气泡吞噬的问题，系统梳理了跨 stage、微批次、显存以及 Prefill/Decode（P/D）交接处的四类气泡，并提出协同调度系统 Headway 进行联合优化。
2. **原理解析**
   - **核心洞察**：现有推理引擎虽然暴露了层切分（layer partitioning）、prefill chunk size、投机解码草稿长度（draft length）、请求准入与 prefill 微批等旋钮，但这些参数会同时撬动多种气泡且相互耦合，孤立调参必然留下大量未榨干的算力间隙。
   - **离线+在线协同**：由于重新切分模型层权重成本极高，Headway 将层划分放在离线阶段求解；在线阶段则把 chunk size 和投机草稿长度联合调度，守住 TTFT 和 TPOT 的 SLA 护栏；在 P/D 分离部署模式下，进一步协同调控请求准入与 Prefill 微批次以消除 P/D 交接气泡。
3. **关键结论**
   在真实回放的编程 Agent 会话与两款模型上评测：在同置部署（co-located）模式下，Headway 相比当前最优流水线并行推理系统平均提升 token 吞吐 17.5%（最高达 32.6%）；在 P/D 分离模式下吞吐提升 19.2%；同时在相近首字延迟（TTFT）下将平均输出 token 间隔（TPOT）降低 17.6%。
4. **背景地位**
   随着超大参数模型部署走向多机扩展以及 PCIe/跨节点 PP 场景的普及，PP 推理正从简单的“能跑起来”迈向对多维调度控制面的精细联合调优，本文将 chunked prefill、speculative decoding 与 PP 调度正式纳入统一优化框架。
5. **落地相关性**
   如果你在 K8s 上部署跨机 PP 推理服务或混合使用 P/D 分离节点池，这篇论文清晰指出了哪些引擎参数存在跨气泡耦合，可作为构建自动调参 Controller 或推理网关 SLA 护栏的理论依据。

---

#### [7]. JANUS: Permission-Guided Intrusion Detection in Kubernetes via Cross-Modal Association

- 中文译名：JANUS：基于跨模态关联的 Kubernetes 权限引导入侵检测
- 链接：https://arxiv.org/abs/2611.36899
- 作者：Yongqiang Li, Tao Luo, Guohua Xin, Cong Wang, Xinke Zhang, ..., Guangquan Xu 等
- 单位：Tianjin University, Tianjin University of Science & Technology, Nanyang Technological University
- 分类：cs.CR（关键词回捞：kubernetes）
- 方向标签：编排与调度 · Kubernetes 安全 · RBAC · 运行时入侵检测 · 系统调用溯源图
- 相关度：⭐⭐⭐⭐（4/5）

1. **核心贡献**
   针对 Kubernetes 环境下“静态 RBAC 配置分析看不见运行时动作、而运行时系统调用/溯源图检测又不懂 K8s 授权语义”的割裂问题，提出跨模态入侵检测框架 JANUS，把控制面权限上下文与内核态运行时行为证据结合起来做节点级异常检测。
2. **原理解析**
   - **静态+动态断层**：一个 Pod 究竟有没有越权，既取决于集群里 RBAC 给了它什么权限，也取决于它在 Linux 宿主机上实际发起了什么 syscall。纯做静态图只能找潜在提权路径，纯看 Falco/eBPF syscall 溯源图又容易把正常的运维 Controller 动作误报成攻击。
   - **跨模态融合**：JANUS 先从 K8s 配置中提取高风险有效权限及其授权子图，通过受控执行与离线 Audit 审计构造“权限-事件”训练对；随后用跨模态模型学习权限语义与运行时行为的对应关系，通过门控残差融合把历史权限证据注入运行时溯源图表示，输出带权限条件约束的节点级异常判定。
3. **关键结论**
   实验表明，JANUS 在节点级检测上取得 0.3697 的 F1 分数和 0.3247 的 MCC（马修斯相关系数）；相比不引入 K8s 权限条件约束的纯运行时检测基线，在保持相近召回率的同时将误报节点数降低了约 14.3%。
4. **背景地位**
   云原生安全长期存在控制面（K8s API/RBAC）与数据面（eBPF/Auditd syscall）两张皮的现象。将 K8s RBAC 图语义结构化引入运行时溯源图检测，是容器安全与可观测性融合的新思路。
5. **落地相关性**
   对负责生产级 K8s 多租户安全与运行时防护（如基于 Tetragon/Falco 做告警降噪）的平台团队具有直接启发意义：把 RBAC/ServiceAccount 权限上下文作为特征拼入运行时告警管线，能有效压低误报疲劳。

---

#### [8]. Resolving an Idle-Time Accounting Hazard in Linux Load Balancing

- 中文译名：消除 Linux 负载均衡中的空闲时间记账隐患
- 链接：https://arxiv.org/abs/2611.35429
- 作者：Shubhang Kaushik
- 单位：Ampere Computing【工业界】
- 分类：cs.OS, cs.DC
- 方向标签：容器与运行时 · Linux 内核调度器 · 负载均衡 · 性能与可靠性
- 相关度：⭐⭐⭐⭐（4/5）

1. **核心贡献**
   以一线内核补丁实战视角，系统复盘 Linux 内核调度器每运行队列平均空闲时间（`avg_idle`）记账机制的两轮上游重构与加固历程，剖析如何修复遗漏空闲退出路径以及无有效起始时间戳导致的估算失真缺陷，并提炼出面向内核调度状态生命周期的通用审计框架。
2. **原理解析**
   - **为什么 `avg_idle` 很关键**：当一个 CPU 核心刚变空（new-idle balance）时，Linux 调度器会查 `rq->avg_idle`——如果历史平均空闲时间太短，跨核心/跨 NUMA 域偷任务的扫描开销反而不划算，就直接放弃搜索。
   - **隐患复盘**：原本只在任务唤醒（wakeup）路径更新空闲记账，漏掉了进程创建、`exec` 放置和负载均衡迁移等合法退出空闲的场景。上游引入 `update_rq_avg_idle()` 并把记账点迁到 idle 任务切出（switch-out）路径，覆盖变全了，却暴露出另一个致命问题：像无配置依赖的 `ttwu_pending` 历史状态会带着“零值起始时间戳”跑进新消费路径，直接拿运行队列时钟减零，瞬间把受限估算器打爆（饱和），反而废掉了新空闲负载均衡的成本门控。此外，Core Scheduling 强制置空和 proxy execution 也证明机械对称打时间戳行不通。
   - **状态生命周期审计法**：作者结合补丁迭代（v1–v8 及 v1–v3）、运行时 trace 与历史案例，归纳出“缺失建立（missing establishment）、过早消费（premature consumption）、过期消费（stale consumption）”三类状态生命周期审计维度。
3. **关键结论**
   通过公开发行档案、多轮补丁审查与上游集成记录，完整刻画了 `avg_idle` 记账语义的正确性边界，并明确区分了正确性语义修复与需要受控三变量实验才能归因的性能影响。
4. **背景地位**
   来自 Ampere Computing（ARM 服务器芯片大厂，核心数极多、NUMA 域复杂）的内核一线工程实录，直接揭示了多核云原生宿主机上新空闲负载均衡门控失效的隐蔽机理。
5. **落地相关性**
   在百核级 EPYC/Ampere 服务器上跑高密微服务容器或 Serverless 突发负载时，内核 new-idle balance 决策直接关系到 CPU 唤醒尾延迟与跨核抖动。升级或回溯 Linux 内核调度器补丁时，本文的状态生命周期检查清单可直接用于排查类似调度器回归。

---

#### [9]. Beyond Throttling: The Case for Dynamic NIC Oversubscription in IaaS Clouds

- 中文译名：超越限流：IaaS 云中动态网卡超卖的立论与方案
- 链接：https://arxiv.org/abs/2611.36366
- 作者：Pierre Jacquet, Camille Coti, Marcos Dias De Assunção
- 单位：École de Technologie Supérieure, Université du Québec（基于 OVHcloud 生产数据实证）
- 分类：cs.DC, cs.NI
- 方向标签：编排与调度 · 资源超卖 · 云原生网络 · 集群调度器 · 生产实测
- 相关度：⭐⭐⭐⭐（4/5）

1. **核心贡献**
   基于 OVHcloud 生产环境下超过 75,000 台虚拟机的网络流量实证剖析，质疑云厂商普遍采用“对用户不透明的积分制网卡限流（credit-based throttling）”的做法，主张把网卡带宽超卖交还给集群调度器，通过放置期动态准入过滤器实现安全且稳定的带宽共享。
2. **原理解析**
   - **生产实测三大发现**：（1）宿主机物理网卡（NIC）容量绝大多数时间处于严重闲置状态；（2）单台 VM 的突发峰值无法仅从其规格属性推断；（3）宿主机整机级别的流量峰值极短促、罕见，且不同宿主机之间差异巨大——这意味着全集群设置任何单一静态超卖比都是不安全的（要么太保守浪费，要么部分热机被打穿）。
   - **调度器动态 NIC 过滤器**：与其事后在宿主机上靠积分桶把用户流量硬掐死（即便物理网卡当时空着），不如在调度器放置 Pod/VM 时加一道准入过滤器——汇聚相似宿主机的历史观测分布来预测目标宿主机未来的峰值需求，从而在物理链路安全共享的前提下，让实例享受稳定不变的带宽分配。
3. **关键结论**
   通过对 7.5 万+ 生产 VM 的系统性刻画，论证了从“数据面不透明限流”转向“控制面调度器动态准入超卖”在提升物理网卡利用率与保障租户确定性体验上的可行性。
4. **背景地位**
   CPU 和内存超卖在 K8s 与 IaaS 中早已成熟，而网络带宽一直是超卖盲区。本文提供了稀缺的数万规模欧洲公有云真实数据，为云原生 CNI/网络调度插件设计提供了实证基石。
5. **落地相关性**
   对构建云原生多租户网络 QoS 与 K8s 自定义调度器（如配合 Cilium/OVN-Kubernetes 做节点级带宽感知调度）很有启发：可将网络带宽作为一等可超卖资源纳入 kube-scheduler Filter/Score 插件，替代一刀切的宿主机 TC 限速。

---

#### [10]. cuDNN Linear Attention: Optimized Mamba-2, GDN, GDP, KDA, and GDN-2 Kernels for NVIDIA GPUs

- 中文译名：cuDNN 线性注意力：面向 NVIDIA GPU 的 Mamba-2、GDN、GDP、KDA 与 GDN-2 优化算子
- 链接：https://arxiv.org/abs/2611.36424
- 作者：Joshua Park, Jingze Cui, Sherry Jiang, Mengyu Guo, Anerudhan Gopal, ..., Yang Xu 等
- 单位：NVIDIA【工业界】
- 分类：cs.CL（关键词回捞：gpu）
- 方向标签：AI Infra · 编译与算子优化 · Blackwell · 线性注意力 · 混合架构
- 相关度：⭐⭐⭐⭐（4/5）

1. **核心贡献**
   系统阐述 NVIDIA 已正式开源并合入 cuDNN 的五种主流线性注意力变体（Mamba-2、Gated DeltaNet [GDN]、Gated DeltaProduct [GDP]、Kimi Delta Attention [KDA] 及 GDN-2）在 Blackwell 架构（SM100、SM103）上的前后向融合算子设计与极致性能拆解。
2. **原理解析**
   - **背景需求**：越来越多大模型采用“Softmax 注意力 + 线性注意力”混合架构（用固定大小循环状态把 Prefill 降成线性复杂度、Decode 变成常数复杂度），但通用 Triton 实现在 Blackwell 上远未吃满硬件。
   - **核心算子技巧**：
     - 每次前向/后向仅启动单一持久化 Kernel（persistent kernel），减少调度与访存往返；
     - 当 `batch × heads`（$B \cdot H$）较小、一个 CTA 映射一对 `(batch, head)` 塞不满 SM 时，采用卡内上下文并行（intra-card CP）或切分 Value 维度（split-$d_v$）把 SM 喂饱；
     - 将周围组件——包括 Q/K 的 L2 归一化、门控及写入强度变换——全部融合进前后向主 Kernel 中，彻底省掉中间显存读写。
3. **关键结论**
   在 NVIDIA GB200 上实测：四种 Delta-rule 变体的融合算子前向比参考 Triton 实现最高快 7.1 倍、后向最高快 8.1 倍；比 FlashQLA 最高快 3.2 倍，比 FlashKDA 最高快 6.1 倍。Mamba-2 算子前向比 FLA 快达 15.9 倍、比 `mamba_ssm` 快达 4.2 倍，后向分别快达 6.9 倍与 5.5 倍。所有算子均已随 cuDNN 开源发布。
4. **背景地位**
   KDA（Kimi 生态）、GDN（Qwen3-Next/混合模型生态）和 Mamba-2 正快速成为新一代长上下文模型的标配组件，NVIDIA 官方将它们下沉进 cuDNN 并公开 Blackwell 优化细节，标志着混合线性注意力正式获得一线底层算子库背书。
5. **落地相关性**
   在 GB200/Blackwell 集群上训练或部署 KDA/GDN/Mamba-2 混合模型时，应优先升级并接入最新版开源 cuDNN 算子，可立竿见影消减训练前后向算子瓶颈，无需自行魔改 Triton Kernel。

---

#### [11]. ROSS: Dual-Plane Simulation for Efficient and Accurate LLM Serving Systems

- 中文译名：ROSS：面向高效高精度 LLM 推理系统的双平面仿真器
- 链接：https://arxiv.org/abs/2611.34978
- 作者：Ye Cao, Bohan Zhao, Yongchao He
- 单位：Fudan University, Unaffiliated
- 分类：cs.NI, cs.DC
- 方向标签：AI Infra · 推理系统 · 性能建模与仿真 · vLLM · SGLang
- 相关度：⭐⭐⭐⭐（4/5）

1. **核心贡献**
   针对大模型推理调优与容量规划必须反复烧卡做实测的痛点，提出双平面推理仿真器 ROSS：将“重计算但可预测的数据面”与“轻量但高度依赖状态的控制面”解耦，直接调用真实推理框架（vLLM/SGLang）的原生调度和显存管理代码来驱动仿真，兼顾极高保真度与 11 倍以上加速。
2. **原理解析**
   - **为什么老仿真器两头不讨好**：纯抽象仿真器自己重写一套调度器逻辑，根本跟不上 vLLM/SGLang 每周都在变的调度与 KV 复用策略；而全量运行时回放（full-runtime replay）又太慢且还得占真卡。
   - **计算-控制不对称性解耦**：ROSS 把模型执行抽象为**数据面**，用分段回归模型预测单步迭代耗时，直接捕获异步 CPU-GPU 重叠的最终效果而无需重建细粒度依赖图；**控制面**则直接挂接运行 vLLM 或 SGLang 真实的负载均衡、批处理调度和显存管理模块，只是把底层张量执行替换成模拟状态推进。
3. **关键结论**
   横跨 NVIDIA H200 与 B200 GPU、7 款模型（最高达 671B 参数）以及 vLLM 与 SGLang 两大框架实测：ROSS 对端到端工作负载耗时和 TPOT 的预测中位误差低于 6%，单实例仿真比真机运行快 11 倍以上。在案例研究中，ROSS 仅用 CPU 服务器在 70 分钟内搜完了 228 组候选配置（省下 262.4 个 B200 GPU 小时），并精准定位出 SGLang 的一个生成后处理瓶颈——修复后高并发下端到端耗时大降 35.8%。
4. **背景地位**
   随着推理参数空间呈指数爆炸，借助高保真 CPU 仿真器替代昂贵 H200/B200 试错正成为 AI Infra 平台标配（同日还有面向 Agentic/GB300 的 TokenSimV3）。直接复用真实引擎控制面代码的思路，大大延长了仿真器的工程生命力。
5. **落地相关性**
   在 K8s 上搭建 LLM 推理自动调优或容量规划平台（如自动推荐 TP/PP/DP 与 max-num-seqs）时，可以将 ROSS 集成进 CI/CD 或配置推荐流水线，在零 GPU 消耗下快速预筛选出最优部署方案。

---

#### [12]. Anatomy of a Data Pipeline in Deep Learning Training

- 中文译名：深度学习训练中数据管线的全链路解剖
- 链接：https://arxiv.org/abs/2611.37532
- 作者：Jens Birk Andersen, Vivek Shah, Javier González, Pinar Tözün
- 单位：Samsung【工业界】, IT University of Copenhagen
- 分类：cs.DC
- 方向标签：AI Infra · 训练系统 · 存储与数据加载 · Checkpoint · 性能剖析
- 相关度：⭐⭐⭐⭐（4/5）

1. **核心贡献**
   打破“训练慢就是存储 I/O 慢”的刻板印象：在配备 NVIDIA H100 GPU 和高速 NVMe SSD 的机器上，横跨 NLP、CV、医学影像与语音四大领域 11 个开源权重模型，全链路解剖了 PyTorch 数据加载与 Checkpoint 开销，揭示真正的系统瓶颈所在。
2. **原理解析**
   - **存储真不是瓶颈**：实验测得存储读取最多只占单步 batch 延迟的 7%；原始 NVMe 吞吐比非 NLP 端到端训练吞吐高出 30–203 倍，在 NLP 中更是高出几个数量级（如 Llama-3.2-3B 跑满一张 H100 只需从磁盘读不到 50 KiB/s 的数据）。
   - **真正的吞吐刺客**：瓶颈高度依赖模态与框架工程实现——例如在医学影像训练中，CPU 侧数据解码耗时高达单步延迟的 83%；而在开源 PyTorch 生态里，开 48 个多进程 DataLoader worker 会让宿主机内存（Host RAM）暴涨 137 GiB，并且每逢 epoch 边界都会导致训练整整卡死停顿长达 65 秒！
   - **Checkpoint 落盘代价**：在 NVMe SSD 上，小模型（0.05 GiB）每步存盘仅损耗不到 9% 吞吐；而 Llama-3.2-3B 的 18 GiB Checkpoint 每 100 步写一次时，异步写入能保住 89% 吞吐，同步写入则跌至 70%。
3. **关键结论**
   针对不同领域给出清晰的部署与排障指南：盲目堆更贵的并行文件系统并不能解决医学/视觉类的解码 CPU 瓶颈，反而需要警惕多进程 DataLoader 引发的 Host 内存泄漏式膨胀与 epoch 边界同步气泡，并对大模型坚持启用异步 Checkpoint。
4. **背景地位**
   许多 GPU 集群团队习惯把训练卡的利用率不高一概归咎于底层 Ceph/Lustre 存储带宽不够，Samsung 与哥本哈根 IT 大学的这份 H100 实测“排雷报告”用扎实数据纠正了跨模态数据管线的调优方向。
5. **落地相关性**
   在 K8s 上调度 PyTorch 训练 Pod 时，务必根据模态合理配比 CPU 与 Host 内存 Limit（防 48 worker 吃爆 137 GiB 触发 Pod OOMKilled），排查周期性 GPU 利用率掉零时重点核查 epoch 边界与同步 Checkpoint 动作。

---

### 其他论文（相关度 ≤2）

> 注：今日候选池共 73 篇，除上述 Top 12 入选深读外，其余 61 篇（含部分相关度为 3 分但因篇幅上限未入前 12 的 AI Infra 论文，以及相关度 ≤2 的论文）均汇总如下：

| 序号 | 论文 ID | 标题 | 相关度 | 简评 |
|:---:|:---:|:---|:---:|:---|
| 1 | 2611.35704 | TokenSimV3: Full-Stack Simulation for Agentic LLM Serving and Hardware-Software Co-Design | 3（Top12外） | 北大开源全栈仿真器，面向 GB200/GB300 三级 KV 缓存、PD/AFD 分离与 HBF 协同设计，精度误差 <10% |
| 2 | 2611.36233 | Barter: Trading KV Retention for Workflow Progress in Tool-Interleaved LLM Serving | 3（Top12外） | 中山大学等针对工具调用交织的 Agent 推理联合调度请求与 KV 回收，P90 JCT 降 3.8%-19.5% |
| 3 | 2611.36086 | Chase: Arbitrage-Aware Scheduling for Geo-Distributed AI Infrastructure | 3（Top12外） | 爱丁堡大学面向跨区算力集群（GH200 实测）的电价套利调度器，能耗成本降 27%-35% |
| 4 | 2611.35172 | When, Which, and What to Fork: The Launch-Policy Design Space for LLM Agents | 3（Top12外） | 提出客户端侧多副本 Agent Leader-Follower 里程碑 Fork 启动策略，防打爆推理引擎 KV 墙 |
| 5 | 2611.36851 | Presage: Server-Aware Configuration and Predictive Scheduling for LLM Agent Serving | 3（Top12外） | 结合服务器负载感知配置选择与阶段耗时预测调度，指导 Agent 工作流 GPU 分配与切模 |
| 6 | 2611.35587 | Tree Speculative Decoding with In-Call KV Repair on a Commercial Static-Graph NPU | 3（Top12外） | 在 Rebellions ATOM+ 静态图 NPU 上实现树状投机解码与调用内 KV 修复，提速 12.2%-13.2% |
| 7 | 2611.35534 | SpecZip: Efficient Speculative Drafter Training on Compressed Hidden-State Caches | 3（Top12外） | 用 PCA 压缩 16 倍隐藏层状态缓存至单机本地盘，加速投机草稿模型离线训练 1.95-3.25 倍 |
| 8 | 2611.37708 | ServeCast: Predicting LLM Serving Throughput and Latency Across Models from Microbenchmarks | 3（Top12外） | 基于微基准校准且支持跨模型迁移的 LLM 连续批处理解析性能模型，精度优于 Vidur |
| 9 | 2611.35270 | How Are Multi-Adapter LLM Serving Systems Evaluated? An Empirical Study of Baselines, Workloads and Artifacts in 62 Multi-LoRA Serving Papers | 3（Top12外） | 审计 62 篇 Multi-LoRA 推理系统论文，揭露 vLLM 基线混乱与缺少真实 Trace 等评测盲区 |
| 10 | 2611.35236 | CephMaestro: A Safety-Gated AI Agent for Natural-Language Ceph Storage Management | 3（Top12外） | 面向 Ceph 集群的安全门控自然语言运维 Agent，分离 LLM 规划与确定性高危操作审批 |
| 11 | 2611.35772 | SURE-VM: Secure Over-the-Air Continuous Deployment of Tiny Wasm Virtual Machines Embedded in Rust on Microcontrollers | 3（Top12外） | 面向嵌入式微控制器的 Rust/Wasm 安全 OTA 部署与系统调用权限隔离框架，偏 IoT 端侧 |
| 12 | 2611.36831 | A2Optimizer: Accelerating Time-to-Efficiency of LLM Serving with Agents | 3（Top12外） | 将编码 Agent 与 CPU 模拟器 A2Sim 结合自动搜索推理栈配置，减少实机 GPU 占用 |
| 13 | 2611.36848 | Accelerating Token-and-Duration Transducer ASR Inference: A Production Case Study of Parakeet TDT 0.6B | 3（Top12外） | H100 上采用持久 Megakernel 解码与 FP8 行打包加速语音 ASR 推理，吞吐达 TensorRT 14 倍 |
| 14 | 2611.36304 | Memory-Aware Scheduling of Large Task Graphs | 3（Top12外） | 多项式时间内存感知任务图调度，在 MindSpore 大模型训练图上最高省内存 18%、提速 1.10 倍 |
| 15 | 2611.36649 | EviCastKV: Query-Conditioned Multimodal KV Cache Compression | 3（Top12外） | 面向多模态大模型的无训练查询条件 KV 缓存压缩与共享容量分配，缩短请求延迟 |
| 16 | 2611.34954 | Tool-Relevance-Aware Cache Eviction with Conformal Guarantees for Agentic Inference | 3（Top12外） | 针对 Agentic 推理在 Prefill 阶段安全驱逐无关工具 Schema KV 缓存，带保形风险保证 |
| 17 | 2611.37397 | BudgetGT: Distributed Full-Graph Transformer on Large Graphs with Budgeted Attention and Memory | 3（Top12外） | 分布式全图 Transformer 训练系统，结合阶段峰值显存建模实现 2.2-5.6 倍加速 |
| 18 | 2611.37426 | GPUFREELINSCALELLM: Architecting Memory Hierarchy for Scalable LLM Inference on SIMD Multicores | 3（Top12外） | 面向无 GPU 多核 SIMD 架构的 LLM 推理缓存层次与 L2 预取优化，64 核达 114 倍加速 |
| 19 | 2611.36441 | CEFIRA: Modular Correlation-Aware Ensemble for VNF Performance Forecasting in Computing Continuum | 3（Top12外） | 容器化 SFC 环境下带崩溃门控的虚拟网络功能（VNF）资源需求预测模型 |
| 20 | 2611.36850 | Checkpoint-Aware Coordination of LLM Training Loads for Power Grid Flexibility | 3（Top12外） | 联合调度 LLM 训练、Checkpoint 落盘与电网电力调峰，偏电力系统与博弈调度 |
| 21 | 2611.35064 | Interactive Compiler Scheduling by Navigation | 3（Top12外） | 交互式编译器调度综合工具 Voya，支持 Halide 与稀疏深度学习加速器 FuseFlow |
| 22 | 2611.35215 | MoSAIC-X: Architecture-Aware Scheduling of Tiled Neural-Network Kernels on GPUs via Solver-Calibrated Priority Search | 3（Top12外） | 通过 CP-SAT 求解器校准 GPU 分块神经网络 Kernel DAG 调度优先级 |
| 23 | 2611.34950 | Geolocation-Based User Clustering for Microservices: A Decoupled Gateway Approach to Hybrid Edge Orchestration | 2 | 基于地理位置聚类的边缘微服务去中心化 API 网关与弹性扩缩容 |
| 24 | 2611.35599 | AsterMind V1: Exploring Space Intelligence | 2 | 低轨卫星（LEO）星座星载大模型推理仿真框架，偏太空计算与轨道通信 |
| 25 | 2611.35314 | ZenAttention: 4-bit Attention Directly on a Quantized KV Cache for Streaming Video Diffusion | 2 | 面向流式视频扩散模型的 4-bit 量化 KV 注意力核，偏视觉生成算子 |
| 26 | 2611.35568 | TaRo: Temporal Reuse of Top-Ranked KV Cache Entries for Efficient Streaming Video-Language Models | 2 | 流式视频语言模型跨帧复用 Top-K KV 缓存候选池，偏多模态模型算法 |
| 27 | 2611.36349 | KVFocus: A Perturbation-Theoretic Token-Risk Score for Selective KV Cache Reuse in RAG | 2 | RAG 场景基于一阶微扰分析的选择性 KV 重算策略，偏算法/RAG 精度权衡 |
| 28 | 2611.37541 | Collaborative Forcing: eRank-Guided Burst Scheduling for Autoregressive Video Generation | 2 | 大小模型协同加速自回归视频生成并复用 Draft KV，偏视频生成推理 |
| 29 | 2611.37651 | A Comparative Formal Verification Framework for General-Purpose CPU Scheduling in Rocq | 2 | 使用 Rocq 定理证明器形式化验证 FIFO/MLFQ/CFS 等 CPU 调度策略，偏形式化验证 |
| 30 | 2611.37623 | Online Scheduling with Predicted Order of Processing Times | 2 | 带预测处理顺序的并行机在线调度竞争比理论分析，偏组合优化理论 |
| 31 | 2611.35372 | Adaptive Overlay for Fast Peer-to-Peer Dissemination | 2 | 自适应 P2P 覆盖网络构建以加速消息传播，偏分布式账本/P2P 网络 |
| 32 | 2611.36952 | Towards Decentralized Trust and Governance for SSI-Compliant EUDI Wallets using Trusted Execution Environments and Zero-Knowledge Proofs | 2 | 结合 TEE 与零知识证明实现去中心化数字身份钱包治理，偏安全协议 |
| 33 | 2611.37489 | On the Completion Time of Broadcast | 2 | 任意图上确定性路由与网络编码广播完成时间界限，偏理论算法 |
| 34 | 2611.35202 | An Edge-Computing Reference Architecture for Real-Time Structural Health Monitoring: Design and Validation on Three In-Service Bridges | 2 | 桥梁结构健康监测边缘计算参考架构，偏物联网行业应用 |
| 35 | 2611.36199 | Network-Enhanced Search: Restructuring Combinatorial Search to Exploit Communication | 2 | 利用数据中心网络汇聚候选集加速大规模组合搜索，偏科学计算/网络协同 |
| 36 | 2611.36685 | Evaluating a GPU-Enabled Solver for Scalable Unit Commitment in Large Power Grids | 2 | 大规模电网机组组合问题的 GPU 并行求解器评测，偏运筹与电力 |
| 37 | 2611.37101 | FedRCA: Rank-Conjugate Adaptation for Heterogeneous-Rank Federated LoRA | 2 | 异构秩联邦 LoRA 微调协议，偏联邦学习算法 |
| 38 | 2611.37581 | Parallel Block Jacobi SVD with Variable Column Partitioning | 2 | H200 上基于可变列划分的并行分块 Jacobi SVD 求解器，偏数值线性代数 |
| 39 | 2611.37221 | MKC: Exact k-mer Counting into a Compact Cache-Line Cuckoo Index | 2 | 缓存行对齐紧凑布谷鸟哈希用于基因组 k-mer 计数，偏生物信息学数据结构 |
| 40 | 2611.35069 | After 15 Years of a Sleeping Beauty: Revitalizing and Extending the GPU Planner | 2 | 经典规划 GPU 求解器 CuDPlan 复活与启发式扩展，偏经典 AI 规划 |
| 41 | 2611.37501 | CoptV2X: Coupling-Aware Bilevel Optimization for V2X Perception Model Compression and Backend Scheduling | 2 | 车路协同（V2X）感知模型压缩与端侧执行调度双层优化，偏自动驾驶边缘 |
| 42 | 2611.35431 | Investigating Decentralized Management of Wearable Device Data for Health | 1 | 基于 UPOD 的可穿戴医疗数据去中心化管理应用 |
| 43 | 2611.35495 | Device-Tier Heterogeneity in Federated Health-Risk Scoring: A Measured Study on Consumer Edge Nodes | 1 | 消费级边缘设备健康风险联邦学习的设备层级特征异构研究 |
| 44 | 2611.36914 | Dynamically Reconfigurable MIMO-OFDM-LFM RFSoC Transceiver for Multifunctional Radars | 1 | 基于 RFSoC 的多功能雷达动态可重构收发器，偏无线电/雷达硬件 |
| 45 | 2611.37095 | Almost Optimal Deterministic Rendezvous in Anonymous Graphs | 1 | 匿名图中双移动智能体确定性会合的理论上下界 |
| 46 | 2611.37760 | Exploration of Infinite Triangular and Hexagonal Grids by Synchronous Robots without Chirality | 1 | 无手性同步机器人群探索无限网格的分布式理论 |
| 47 | 2611.35078 | HDH: A Python Library for Hypergraph-Based Distributed Quantum Computing Partitioning | 1 | 分布式量子计算超图划分 Python 库，偏量子计算 |
| 48 | 2611.25542 | Technology-Enabled Fuel Supply Chain Resilience: An Integrated Information System for Real-Time Monitoring and Decision Support | 1 | 燃料供应链监控信息系统，非计算机系统核心 |
| 49 | 2611.35163 | Clustering-Based Stateful Defences Won't Prevent Iterative Jailbreaking | 1 | 大模型越狱攻击与基于聚类的有状态防御，偏模型安全 |
| 50 | 2611.35533 | Information Value-Driven Neurosymbolic Scheduling for Wireless Physical AI Inference | 1 | 6G 无线物理 AI 上行链路神经符号调度，偏无线通信 |
| 51 | 2611.35716 | HICA: Hierarchical Temporal Clustering with Scene-Dynamic Compatibility for Consistent Video Anomaly Detection | 1 | 视频异常检测，关键词 clustering 误命中 |
| 52 | 2611.35895 | Where They Appear Tells Who They Are: Book-Level Character Clustering in Manga | 1 | 漫画人物聚类，关键词 clustering 误命中 |
| 53 | 2611.36003 | Bayesian Active Clustering with Oracle Noise | 1 | 贝叶斯主动聚类，关键词 clustering 误命中 |
| 54 | 2611.36791 | Geometric Decomposition of Generative Feature Shift with an Application to Classifier-Free Guidance Scheduling | 1 | 图像生成 CFG 调度几何分解，偏生成模型算法 |
| 55 | 2611.36860 | FlashRFCL: Demonstration-Efficient Sparse Reward RL via Reverse-Forward Curriculum Learning in High-Throughput GPU Simulation | 1 | 机器人稀疏奖励课程学习，偏具身智能 RL |
| 56 | 2611.36894 | MAS4BE: An LLM-Driven Multi-Agent Sandbox for B2B Ecosystem Simulation | 1 | B2B 电商销售决策多智能体沙盒模拟，关键词 sandbox 误命中 |
| 57 | 2611.37187 | Clustering-Free End-to-End Spoof Diarization with Encoder-Decoder Attractors | 1 | 音频伪造说话人分离，关键词 clustering 误命中 |
| 58 | 2611.37291 | Resilient Coalition Formation with Proactive Scheduling and Outage Management for Energy Management | 1 | 建筑微电网弹性联盟调度，偏能源控制 |
| 59 | 2611.37421 | ISIC - Incremental Clustering Software Based on Stochastic Inexact Nonsmooth Optimization | 1 | 大规模增量聚类优化软件，关键词 clustering 误命中 |
| 60 | 2611.06533 | Exploiting floating point emulation in tensor contractions in relativistic coupled cluster theory | 1 | 相对论耦合簇理论中的张量缩并浮点模拟，偏量子化学计算 |
| 61 | 2611.37124 | Clustered Rewiring in Production Networks | 1 | 企业供应链网络重连实证分析，偏经济学 |

---

### 今日趋势小结

1. **Agentic AI 正式倒逼操作系统与沙箱运行时重构**：今日多篇重磅工作聚焦“Agent 等待期资源空转”——从宿主机沙箱层的 **Ambar**（内存分层与硬件卸载压缩实现 5.9 倍并发密度），到有状态运行时的 **SOMA**（Python 会话事务级跨节点热迁移），再到推理侧的 **Barter** 与 **Launch-Policy**，核心矛盾高度一致：**如何不让等待工具/LLM 返回的空窗期锁死昂贵的 DRAM 与显存**。
2. **RL 后训练系统进入“训推深水区”**：**Pacemaker** 攻克长程 Agentic RL 中 GRPO 组内长尾阻塞导致的 Trainer 饥饿，**Unimatch** 从硬件数值归约根因彻底消除训练与推理不同并行度下的比特级偏差。两篇均已指向混合 MoE / 线性注意力百卡集群，反映出工业界对 Agentic RL 集群利用率和训练稳定性的极度迫切。
3. **Linux 内核 `sched_ext` 与调度器精细化加速落地**：**Synthesized OS-Level Scheduling**（SoCC '26）用 RL 合成 eBPF 调度器让 Serverless 自由滑移于延迟-效率权衡曲线；Ampere 对 **Linux `avg_idle` 记账重构** 的复盘以及 **JANUS** 把 K8s RBAC 融合进系统调用检测，都表明云原生底座仍在向内核可控性与控制面/数据面联合治理持续演进。
4. **仿真器替代真机烧卡试错成推理架构刚需**：同日涌现 **ROSS**（复用 vLLM/SGLang 原生控制面）与 **TokenSimV3**（面向 GB200/GB300 三级 KV 与 HBF），加上 **ServeCast** 和 **A2Optimizer**，用高保真 CPU 仿真驱动集群配置搜索和瓶颈定位，正在成为大规模 GPU 集群部署的标准前哨。
