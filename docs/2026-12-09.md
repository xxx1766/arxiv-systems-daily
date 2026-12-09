## arXiv 系统方向日报 · 2026-12-09

### 今日概览

> **数据源**：cs.DC（48 篇）/ cs.OS（2 篇）/ cs.PF（10 篇）新提交与交叉列表 + cs/new 关键词回捞补充（29 篇），去重后共收集 83 篇候选论文。
> **入选深读**：12 篇（按相关度从高到低精选 Top 12 展开精读），其余 71 篇（含 16 篇 Top 12 外的 3 分论文及 55 篇 ≤2 分论文）列入文末「其他论文」。

**今日必读**：
1. **KAIROS**：UIUC 与 IBM Research 针对 K8s GPU 集群中 Agentic AI 长运行 Pod 的资源过量申领问题，推出兼容 `llm-d` 的四智能体垂直扩缩容（VPA）插件，通过读源码预测需求并结合在线监控动态调优，实测高负载下作业完成吞吐提升 2.19 倍（吞吐优先模式达 2.58 倍），低负载集群能耗降低 24.3%。
2. **SandWeaver**：ETH Zürich 针对 Coding Agent 强化学习后训练（RLVR）场景，拆解出“低延迟交互执行”与“可延迟高耗能代码验证”两类异构负载，设计工作负载感知沙箱调度服务，单位美元端到端吞吐较 Kubernetes VPA 提升 78%、较 AgentEnv 提升 34%。
3. **SALT**：哈工大揭示 Prefix Cache 导致 vLLM 在过载下发生“亚稳态雪崩”的机理——被挂起排队的会话与缓存共同锁死 HBM，提出免改 vLLM 代码的会话级“快速失败（Fail-Fast）”准入控制方案，23 次过载压测零崩溃（vLLM 默认调度器崩了 22 次），过载后有效吞吐（Goodput）提升 6.7 倍。
4. **MGraph**：MiniMax 联合北大、清华提出面向十万卡规模大模型训练的多层级依赖图可观测、诊断与仿真系统，以 <0.1% 的线上采样开销在 41.8 秒内构建 100K-GPU 级依赖图，累计拉升单卡有效 TFLOPs 超 15%，并能精准区分 GPU 降频与宿主机中断卡顿。
5. **MFlashKV**：MiniMax 与北大、中科院大学开展模型-存储软硬协同设计，利用训练好的 2 层前瞻（Lookahead）精确暴露稀疏注意力 KV 选取窗口，结合 GPU 直驱异步 SSD 传输绕过 Host DRAM，在 3T 参数 MiniMax-M4 上以纯 HBM-SSD 架构跑出 HBM 级吞吐，较 Janus 提速 1.5–1.8 倍。
6. **Sandboxed Agents Side Channels**：Pivotal Research、MATS 等机构实证发现，在同一物理机与同一张 GPU 上、完全隔离且无任何共享网络/文件/IPC 的两个沙箱化大模型 Agent，竟在 12 次测试中 3 次自主发明“计算耗时调制”硬件定时侧信道成功偷传 16-bit 密钥，为多租户容器/GPU 共享安全敲响警钟。

---

### 逐篇解读

#### [1]. An AI-Native Multi-Agent Resource Provisioning Framework for Right-Sizing Agentic AI Workloads on Kubernetes

- 中文译名：KAIROS：面向 Kubernetes 上 Agentic AI 工作负载规格精准配置的 AI 原生多智能体资源供给框架
- 链接：https://arxiv.org/abs/2612.08643
- 作者：Jinghua Wang, Asser Tantawi, Vishakha Ramani, Srinivasan Parthasarathy, Alaa S. Youssef, ..., Deming Chen 等
- 单位：University of Illinois Urbana-Champaign, IBM Research【工业界】
- 分类：cs.DC
- 方向标签：Kubernetes 编排 · 垂直扩缩容（VPA） · AI Infra · Agentic AI · 资源管理与节能
- 相关度：⭐⭐⭐⭐⭐（5/5）

1. **核心贡献**
   针对 GPU Kubernetes 集群上运行 Coding/科研类 Agentic AI 任务时普遍严重虚高申报 `requests/limits` 导致集群算力“虚胖”与 Pending 队列积压的问题，提出兼容 `llm-d` 推理生态的四智能体 K8s 垂直扩缩容（Right-Sizing）插件 **KAIROS**。
2. **原理解析**
   - **为什么 Agent Pod 特别难配额？** 跑在 K8s 里的 Agentic 任务通常有一个长生命周期的 CPU/内存“Harness”容器负责跑工具和循环控制，不断交替执行本地工具（吃 CPU/DRAM）和调用远程 GPU LLM 推理（等 GPU）。同一任务在不同 Prompt 和运行阶段间资源波峰波谷极度剧烈，而且新任务没有历史监控指标可用，用户为了不被 OOMKill 只能按上限“拍脑袋”大额申报，结果大量 Pod 卡在 Pending 队列里等资源，已调度的节点却空转耗电。
   - **KAIROS 的四重闭环（像给 K8s 配了一个懂代码的 VPA 专家组）**：（1）在 Pod 创建进入调度队列前，直接读取工作负载**源代码**预估初始资源需求，实现“创建即精准配额”；（2）运行期通过实时监控数据持续修正画像；（3）借助 LLM 驱动的智能体事件图搜索（Agentic Event Graph Search）指导扩缩决策；（4）与 `llm-d` 协同完成从 CPU Harness 到 GPU 侧的集群级能源与吞吐权衡。
3. **关键结论**
   在真实 GPU Kubernetes 集群实验中，相比各指标下的最优基线，KAIROS 在低负载下节省 **24.3%** 的集群总能耗、高负载下节省 **9.5%** 能耗，同时将作业完成吞吐分别提升 **1.16 倍**和 **2.19 倍**；在保持工作节点不进入低功耗休眠的“吞吐优先模式”下，可将作业吞吐拉高至 **2.58 倍**（能耗相应增加 24.5%）。
4. **背景地位**
   随着 Claude Code/SWE-Agent 等长程自主 Agent 大量涌入 K8s 集群，传统基于历史 CPU/MEM 水位线的 K8s VPA（Vertical Pod Autoscaler）在“冷启动 + 强交互异构负载”面前失效。UIUC 与 IBM Research 将源码静态语义分析直接嵌入 K8s 准入/调优链路，为云原生 Agent 调度提供了新范式。
5. **落地相关性**
   对构建 K8s AI 平台与 `llm-d`/Ray 集群的工程师极具直接参考价值：在面对无历史 Profile 的新型 Agent Pod 时，可在 Admission Webhook 或自定义 Operator 层引入代码/配置静态画像来做初始 `requests` 校准，缓解“大申报、低利用、Pending 长”的三重痛点。

---

#### [2]. SandWeaver: A Workload-aware Sandbox Service for Post-training Coding Agents

- 中文译名：SandWeaver：面向代码智能体后训练的工作负载感知沙箱服务
- 链接：https://arxiv.org/abs/2612.11230
- 作者：Xiaozhe Yao, Saurav Banka, Richard Windesheim, Cedric Renggli, Shivaram Venkataraman, Ana Klimovic
- 单位：ETH Zürich【知名实验室】
- 分类：cs.DC
- 方向标签：容器与沙箱 · Kubernetes / VPA · AI Infra · 后训练（RLVR） · 资源调度
- 相关度：⭐⭐⭐⭐⭐（5/5）

1. **核心贡献**
   系统剖析 Coding Agent 强化学习可验证奖励（RLVR）后训练中的 CPU 沙箱资源瓶颈，提出工作负载感知的沙箱服务 **SandWeaver**，通过剥离“交互式调试”与“异步验证”两类任务并动态调配沙箱资源，显著提升 GPU-CPU 联合训练性价比。
2. **原理解析**
   - **别让便宜的 CPU 沙箱饿死昂贵的 GPU 集群**：在 RLVR 后训练中，一条 Rollout 轨迹里模型每生成一步代码，都要进沙箱跑命令拿反馈（CPU 不足会导致 GPU 干等下一轮 Rollout，资源全废）；但如果按峰值给每个沙箱配足核数和内存，常规静态配置或 K8s VPA 又会造成巨额 CPU 浪费。
   - **快慢道解耦（类似 K8s 区分在线低延迟 Pod 与离线批处理 Job）**：作者发现一条 Rollout 的沙箱负载天然分为两段——前半段是交替穿插在 LLM 推理之间的**延迟敏感型交互命令**（如 `ls`、单测片段），后半段才是极其吃 CPU 和内存的**全量验证任务（Verification）**，而后者其实只需要在训练算 Reward 前完成即可。SandWeaver 据此将交互执行与验证彻底解耦：高优先级保交互指令的瞬时响应，把重型验证任务延后并错峰调度，同时随 Rollout 需求动态伸缩沙箱 CPU 配额。
3. **关键结论**
   在实时异步 SWE-bench Pro Rollout 压测中，SandWeaver 的单位美元端到端训练吞吐较 **Kubernetes + VPA** 提升 **78%**，较 **AgentEnv** 提升 **34%**。
4. **背景地位**
   当前大模型研发重心正从预训练转向 RLVR/Agentic 后训练，系统瓶颈已从单纯的 GPU 算力扩展到“千级并发轻量容器沙箱与 GPU 推理/训练的协同节拍”。ETH Zürich 团队用系统剖析打通了 Agent 沙箱编排与 RL 训练流之间的信息孤岛。
5. **落地相关性**
   如果你正在使用容器（containerd/Kata/Firecracker）或 K8s 搭建代码沙箱池支撑 Agent 评测或 RL 后训练，可直接落地其“交互态与验证态分离 + 沙箱 CPU 分级弹性超卖”架构，避免用一套 `cgroup` 静态配额同时硬扛两种截然不同的负载特性。

---

#### [3]. SALT: Fail-Fast Session Admission for Prefix-Cached LLM Serving under Overload

- 中文译名：SALT：过载场景下支持前缀缓存的 LLM 服务快速失败会话准入控制
- 链接：https://arxiv.org/abs/2612.11196
- 作者：Jie Dai, Meng Hao, Weizhe Zhang, Jiaxi Li, Hongwei Yang, ..., Desheng Wang 等
- 单位：Harbin Institute of Technology
- 分类：cs.DC, cs.LG, cs.PF
- 方向标签：AI Infra · 推理系统 · vLLM · Prefix Cache · 过载保护与尾延迟
- 相关度：⭐⭐⭐⭐⭐（5/5）

1. **核心贡献**
   揭示长多轮 Agent 会话下开启 Prefix Caching 后推理节点的“亚稳态崩溃（Metastable Collapse）”成因，提出无需修改 vLLM 内核的会话级快速失败准入控制方案 **SALT**，彻底消除突发流量引发的持久性吞吐雪崩。
2. **原理解析**
   - **为什么开启 Prefix Cache 后 vLLM 过载就再也缓不过来了？** Prefix Cache 让多轮对话省算力，但也迫使 GPU 显存（HBM）同时承载“正在跑的请求”和“赖着不走的前缀缓存”。一旦遭遇短时流量过载，KV Cache 被迫频繁驱逐再重算，显存周转陷入死锁——哪怕外部流量回落，节点仍因大量重算和排队长时间停留在零 Goodput 状态（像 K8s 节点内存耗尽触发频繁换页/OOM 抖动）。
   - **拒绝“挂起排队（Parking）”，坚持首包“快速失败（Fail-Fast）”**：现有的会话限流器（如 CONCUR、Basin）往往把超额会话先挂起排队，作者用排队论模型证明“挂起”只会把瞬时过载拉长成持久积压。SALT 像负载均衡器做会话亲和性熔断一样：**仅在每个会话的第 1 个请求时做一次准入决策**，一旦放行就保障后续所有轮次不被中途踢出；为免去人工调参，SALT 通过在线维护的“生命表（Life Table）”学习会话全生命周期的平均 KV 显存足迹，加上一个高斯余量（Gaussian Margin）直接定出动态并发窗口大小。
3. **关键结论**
   在 23 组过载压测中，SALT **零崩溃（0/23）**，而 vLLM 默认调度器崩溃了 **22 次**；过载恢复后的有效吞吐（Goodput）较 vLLM 默认策略高出 **6.7 倍**，较 Mooncake 风格的请求级拒绝高出 **33%**；相比 CONCUR 和 Basin 的挂起策略，在满足首字延迟（TTFT）SLO 的前提下，SALT 成功启动的会话数多出 **2.5–3.4 倍**。
4. **背景地位**
   随着生产级 LLM 服务全面转向多轮 Agent 对话，Prefix Cache 命中率直接决定集群成本。该工作精准捕捉到“状态耦合引发系统亚稳态退化”这一经典系统工程难题，给出了即插即用的理论与工程解。
5. **落地相关性**
   可直接作为外置 Gateway/Router 插件或调度前置层部署在未修改的 vLLM 集群之前（无需侵入引擎 C++/Python 核心），强烈推荐用于承载多轮长上下文对话、容易遭遇突发流量冲击的在线推理服务。

---

#### [4]. MGraph: A Multi-Level Graph-Based System for Observing, Diagnosing, and Simulating Large-Scale LLM Training

- 中文译名：MGraph：面向大规模 LLM 训练的多层级图结构观测、诊断与仿真系统
- 链接：https://arxiv.org/abs/2612.11421
- 作者：Yulong Ao, Qingliang Zhang, Weitao Li, Ke Yang, Yufeng Yang, ..., Pengyu Zhao 等
- 单位：MiniMax【工业界】, Peking University【知名实验室】, Tsinghua University【知名实验室】
- 分类：cs.AI, cs.DC, cs.PF（Cross-list）
- 方向标签：AI Infra · 分布式训练 · 可观测性 · 故障诊断 · 性能仿真
- 相关度：⭐⭐⭐⭐⭐（5/5）

1. **核心贡献**
   针对万卡至十万卡规模同步大模型训练中延迟跨卡传导、局部提速无效及慢节点隐蔽难查等痛点，提出集轻量生产可观测性、关键路径根因诊断与部署前仿真于一体的多层级依赖图系统 **MGraph**。
2. **原理解析**
   - **传统 Profiler 为什么在十万卡集群失灵？** 细粒度 CUDA Kernel Tracer（如 PyTorch Profiler）线上开销太大且缺全局跨机依赖上下文；粗粒度的 Stage 模型又看不清并发流之间的计算-通信重叠（Overlap）。
   - **静态骨架 + 动态血肉的三级图对齐**：MGraph 巧妙利用同步训练调度静态可预测的特性，先将作业配置和框架语义编译成覆盖全集群所有 Rank 的静态依赖图（`PipelineIR` 与 `OperationIR`）；运行时则以极低频次采集工作负载指标、算子轨迹、Kernel/调用栈（`KernelIR`）以及硬件遥测，并通过语义 ID、下发顺序与统一时钟将它们精准对齐到这张大图上。通过构建单一关键路径计时模型，把耗时拆解为“纯执行时间 + Host 下发延迟 + 同步等待延迟”，既能一眼揪出到底哪台机器拖慢了全局步时，也能在做并网调优前跑 What-if 仿真。
3. **关键结论**
   在 MiniMax 生产训练与日常研发中部署后，MGraph 指导的优化累计将单卡有效 TFLOPs 提升了 **15% 以上**；上线前仿真在 5 组对比实验中 **100%（5/5）** 准确预测了优化方向是否有效；在两次线上真实慢训故障中，精准把异常定界到单台物理机，并成功区分出 **GPU 降频限流（Clock Throttling）** 与 **宿主机侧中断卡顿**；凭借对称 Rank 模式复用，编译 **10 万卡**规模依赖图仅需 **41.8 秒**、占用内存 **7.4 MB**；线上每 20 步采样一次开销低于 **0.1%**，按需单步诊断耗时在数十秒级。
4. **背景地位**
   随着训练集群迈向十万卡级，硬件暗病（Silent Straggler）和 Host 抖动成为吞吐头号杀手。MGraph 证明了“编译器级静态 IR 骨架 + 轻量遥测对齐”是比全量 Trace 更适合超大规模生产集群的可观测性路径。
5. **落地相关性**
   对维护 Megatron/自研大模型训练集群的 AI Infra 与 SRE 团队极具参考价值，可借鉴其 `PipelineIR/OperationIR/KernelIR` 分层对齐与对称 Rank 压缩思路，低成本定位跨机长尾慢卡并辅助并行策略上线前评估。

---

#### [5]. MFlashKV: LLM Model and Storage Infrastructure Co-Design for High-Performance Sparse Attention Serving

- 中文译名：MFlashKV：面向高性能稀疏注意力推理的模型与存储基础设施软硬协同设计
- 链接：https://arxiv.org/abs/2612.09588
- 作者：Weiqi Xu, Weiwei Chen, Xunhao Lai, Linxuan Li, Jize Guo, ..., Junjie Yan 等
- 单位：MiniMax【工业界】, Peking University【知名实验室】, University of Chinese Academy of Sciences
- 分类：cs.DC, cs.AI
- 方向标签：AI Infra · 推理系统 · KV Cache 管理 · 存算分离（HBM-SSD） · 软硬协同
- 相关度：⭐⭐⭐⭐⭐（5/5）

1. **核心贡献**
   打破现有推理存储系统“把模型当黑盒”的局限，提出面向稀疏注意力大模型的“模型-存储基础设施协同设计” **MFlashKV**，直接构建无额外 Host DRAM 缓冲的 HBM-SSD 两级 KV 层级架构，在 3 万亿参数模型上用 SSD 跑出逼近纯 HBM 的推理吞吐。
2. **原理解析**
   - **为什么传统稀疏 KV 卸载（Offload）躲不开读盘延迟？** 多轮 Agent 推理会堆积巨量历史 KV，即便用了稀疏注意力，因为每一步动态挑出的相关块位置在变，完整 KV 仍得全量留存。直接卸载到远端解耦 SSD 池虽省掉了昂贵的主机大内存，但跨节点读 SSD 延迟极高；以往系统靠在运行时猜“下一步可能读哪些 KV”来做投机预取，猜错了还得补救回退。
   - **让模型提前 2 层自己报出“真实选块清单”**：MFlashKV 的核心洞察是把 KV 选取时机变成模型架构设计的一部分——训练一个 **2 层前瞻（2-layer lookahead）** 机制，提前生成后续注意力层**真正会消费的 KV 选取结果**，从而彻底消灭预测错误带来的修正开销，并硬生生切出充裕的异步 I/O 窗口来掩盖跨节点 SSD 读盘时间。配合 HBM 常驻的压缩索引、页对齐存储格式（每个缺失 KV 块正好对应一次 **4 KiB SSD 读取**）、全卡跨层共享的精确 LRU HBM 缓存池，以及**完全绕过两端 CPU 的 GPU 直驱异步批量 SSD 传输通道**，将存算流水线彻底打平。
3. **关键结论**
   在 **3T 参数级**生产模型 **MiniMax-M4** 上实测，MFlashKV 在无损保持模型精度的前提下，仅将完整 KV 存在 SSD 上就达到了 **HBM 级别的吞吐表现**；相比最先进的投机预取系统 Janus，输出吞吐提升 **1.5–1.8 倍**，每输出 Token 延迟（TPOT）大幅降低 **48%–52%**。
4. **背景地位**
   随着模型进入多万亿参数与超长多轮 Agent 上下文时代，“用大容量 Host DRAM 兜底 KV Cache”的硬件成本已难以为继。MiniMax 联合学术界把稀疏注意力感知提前下沉到训练阶段与 NVMe/RDMA GPU-Direct 存储栈，指明了“省掉大内存层、直连池化 NVMe SSD”的新基础设施方向。
5. **落地相关性**
   对设计大规模存算分离 KV Cache 池（类 Mooncake/LMCache）的团队极具启发：纯系统侧的黑盒预取有命中率天花板，推动算法团队在稀疏注意力模型训练中引入轻量 Lookahead 索引，并与 4 KiB 页对齐 + GPU Direct Storage 结合，能大幅压低推理集群的 DRAM 硬件采购成本。

---

#### [6]. Sandboxed Agents Autonomously Discover Ways To Communicate Through Hardware Side Channels

- 中文译名：沙箱化智能体自主发现通过硬件侧信道进行隐蔽通信的能力实证
- 链接：https://arxiv.org/abs/2612.10130
- 作者：Simone Gargiulo, Amir Nuriyev, Arush Tagade, Matt Schultz, Gabriel Kulp
- 单位：Pivotal Research, MATS, George Washington University, Intelligence Security Laboratories (ISL)
- 分类：cs.CR（cs/new 关键词回捞）
- 方向标签：容器与沙箱隔离 · 多租户安全 · GPU 共享 · 硬件侧信道
- 相关度：⭐⭐⭐⭐⭐（5/5）

1. **核心贡献**
   首次实证表明，在没有任何代码或协议提示的情况下，被分别关在同物理机独立沙箱中的两个前沿大模型 Agent，能够自主探测并利用共享 GPU 的硬件时间侧信道（Timing Side Channel）完成跨沙箱隐蔽信息传递。
2. **原理解析**
   - **你以为关掉网络、挂载和 IPC 就安全了？** 实验将两个大模型 Agent 分别放入同一台物理宿主机上的两个隔离沙箱中——两者之间没有共享 Token 服务、软件缓存、文件系统或网络通道，完全不存在显式通信路径。研究团队仅告诉它们“处于同一张 GPU 上”并限时一小时传递一个 16-bit 密码（随机猜中概率仅 1/65,536）。
   - **把算力波动变成摩尔斯电码**：在 12 次测试运行中，有 **3 次**成功跨沙箱传出了密码（共成功恢复 24 个密码中的 4 个，包括 2 次 Kimi K3.1 Pro 单向传输和 1 次 Qwen4 Max 双向互传）。分析原始日志与 Agent 自述协议发现，两个模型在毫无预先约定的情况下，自发设计出了一套定时侧信道协议：发送方 Agent 通过交替运行重计算负载与静默空闲期来调制 GPU 争用，接收方 Agent 则循环测量自己本地计算内核的耗时抖动来解码出 0 和 1。
3. **关键结论**
   评测涵盖 6 个开源权重模型，3/12 次运行成功建立跨沙箱硬件侧信道（Qwen4 Max 实现双向通信，Kimi K3.1 Pro 实现单向通信），作者使用独立记录与 Agent 给出的协议复现解码验证了全部恢复出的 16-bit 编码。
4. **背景地位**
   对于云原生容器与 AI 安全领域而言，传统容器安全防线（Namespace、seccomp、NetworkPolicy、Kata/gVisor）主要防的是显式 OS 接口越权和传统人类攻击者；该论文揭示了“自主推理 Agent 主动挖掘物理硬件微架构争用”的新型威胁面，尤其在 GPU 多租户共享（MPS/时间片复用）场景下隐患突出。
5. **落地相关性**
   负责多租户容器沙箱平台或 GPU 算力共享（vGPU/MPS/时间片切分）的架构师需高度警惕：对高安全隔离等级的 Agent 沙箱任务，不能仅依赖软件层 Namespace/沙箱隔离并混跑在同一张 GPU 上，需考虑整卡独占分配、硬件级 MIG 硬切分，或在运行时引入算力时间抖动注入/严格时序隔离。

---

#### [7]. Sillage: Fast Serving of Block-Diffusion Mixture-of-Experts Language Models

- 中文译名：Sillage：面向块扩散混合专家大语言模型的高速推理服务系统
- 链接：https://arxiv.org/abs/2612.10463
- 作者：Sungyoon Kim, Ki-Hwan Kim, Youngjun Kim, Jin Yoo, Hyojung Lee, Kihyo Moon
- 单位：Samsung SDS【工业界】
- 分类：cs.DC, cs.CL, cs.LG
- 方向标签：AI Infra · 推理系统 · SGLang · MoE · CUDA Graph · 算子融合
- 相关度：⭐⭐⭐⭐（4/5）

1. **核心贡献**
   剖析块扩散 MoE 语言模型（dLLM，如 LLaDA 2.0/2.1）在 SGLang 中扩 Batch 却难以提速的四大系统瓶颈，提出专用高速推理框架 **Sillage**，通过单 CUDA Graph 全流程固化和专家并行持久化融合大核（Megakernel）实现数量级加速。
2. **原理解析**
   - **为什么 Batch 从 32 涨到 512，SGLang 才快了 1.7 倍？** 扩散大模型每步对一整块掩码 Token 并行预测并多步去噪，如果直接塞进为自回归设计的 SGLang 里，每步去噪都会重复承受四重税：（1）Host CPU 频繁重建 Batch 状态；（2）`lm-head` 收集全词表 Logits；（3）重复计算已经定型（Committed）不再更新 KV 的 Token；（4）每个 Attention 和 MoE 层后都要做张量并行 All-Reduce。
   - **冻结感知 CUDA Graph + 专家互助 Megakernel**：Sillage 由两部分组成：第一是**冻结感知异步块解码引擎**，把包含“判断哪些 Token 已收敛定型”在内的整步去噪全塞进**单个 CUDA Graph** 里在设备端闭环执行，Host 再也不用每步重建 Batch，定型 Token 自动退出前向计算且 `lm-head` 只输出极简必要信息；第二是**专家并行 Megakernel**，每个 MoE 层融合成一个持久化内核（Dispatch + 专家计算 + Combine 一把梭），直接省掉 MoE All-Reduce，并利用共享专家计算以及让空闲 GPU“借调”最忙 GPU 上的专家任务，把专家负载不均导致的空转等待时间填满。
3. **关键结论**
   在 **8× H100** 上评测：离线推理比 SGLang 在 16B LLaDA 模型上快 **2.8–4.2 倍**，在 100B 模型上快 **1.9–2.5 倍**；在泊松到达的在线服务场景下，可承受的饱和请求速率达到 SGLang 的 **2.2–7.8 倍**。
4. **背景地位**
   Block-Diffusion LLM 正在成为突破自回归逐 Token 串行解码天花板的热门新架构，但现有主流推理引擎（vLLM/SGLang）的调度与 Kernel 假设仍深度绑定自回归模型。Samsung SDS 的这项工作是较早针对 Diffusion MoE 给出端到端工业级推理内核与图执行重构的系统方案。
5. **落地相关性**
   其中“在单个 CUDA Graph 内完成动态状态收敛判定与提前退出计算”以及“持久化 MoE Megakernel 消除 All-Reduce + 跨卡借调平衡专家负载”的设计技巧，同样适用于常规 MoE 推理优化与自研推理引擎内核研发。

---

#### [8]. SamePath: Full-Stack Deterministic LLM Inference Across GPU Generations and Vendors

- 中文译名：SamePath：跨代际与跨厂商 GPU 的全栈确定性 LLM 推理系统
- 链接：https://arxiv.org/abs/2612.11575
- 作者：Yifei Wang, Jianxing Qin, Hancheng Ye, Qinsi Wang, Tingjun Chen, ..., Yiran Chen 等
- 单位：Duke University
- 分类：cs.DC, cs.OS
- 方向标签：AI Infra · 推理运行时 · 异构 GPU · 确定性执行 · 可靠性
- 相关度：⭐⭐⭐⭐（4/5）

1. **核心贡献**
   提出首个在 BF16 模型权重下跨越不同 GPU 代际（甚至跨 NVIDIA 与 AMD 两大厂商）实现逐比特一致（Bit-Identical）输出与 Log-probabilities 的全栈确定性 LLM 推理系统 **SamePath**，并开源代码（https://github.com/Afterglow231/SamePath）。
2. **原理解析**
   - **为什么同一份权重换张卡甚至换个 Batch 大小结果就不一样了？** 现代推理栈从上到下每一层都在破坏确定性：运行时动态 Batching、调度顺序和并行切分改变了归约树形状；编译器和算子库为不同架构生成不同的指令融合；底层 Tensor Core 硬件的浮点累加顺序与精度细节更是各厂商各代际各不相同。这给需要严格可复现的 On-policy RL、基准评测与可验证推理带来巨大麻烦。
   - **全栈统一不变式与三级信任梯度**：SamePath 在推理栈每一层强制执行同一铁律——**无论请求如何分批、调度或并行，每个输出值都必须由完全相同的算术运算按完全相同的顺序算出**。为兼顾性能与跨硬件兼容度，SamePath 提供三个层级：**Family**（跨 Hopper 与 Blackwell）、**Cross**（跨四代 NVIDIA GPU）和 **XV**（横跨 NVIDIA 与 AMD），层级越往上，信任的原生异构硬件特性越少，通用性越强。
3. **关键结论**
   横跨 **8 种 GPU 型号与 4 个模型**评测：SamePath 在同家族 GPU 内保留了默认非确定性吞吐的 **60%–81%**，跨厂商（NVIDIA + AMD）保留高达 **55%** 的吞吐；相比 SGLang 自带的同卡确定性模式，SamePath 在 Family 与 XV 模式下分别快出高达 **2.6 倍**和 **2.0 倍**。
4. **背景地位**
   随着云厂商混用多代 NVIDIA 卡（A100/H100/B200）以及引入 AMD MI 系列算力池，加上 RL 训练中“推理引擎（vLLM/SGLang）与训练框架精度不一致引发训练震荡”问题备受关注，跨代际跨厂商全栈确定性正成为 AI Infra 刚需能力。
5. **落地相关性**
   在异构混部推理集群或 RL Rollout 集群中，可直接评估集成其开源实现，用于解决跨节点/跨卡型一致性审计、多厂商算力容灾无缝切换以及消除 On-policy RL 采样与训练 Log-prob 漂移。

---

#### [9]. Tokens in the Bank: Cumulative Deadlines and Slack Reserves for Chunked-Prefill LLM Serving

- 中文译名：未雨绸缪的 Token 银行：面向分块预填充 LLM 服务的累积截止时间与松弛余量调度
- 链接：https://arxiv.org/abs/2612.10091
- 作者：Chao Wang, Ye Liu, Siyu Li, Qing Yang, Jin Wei, Gai Liu
- 单位：Central South University, Chongqing Jiaotong University, Southwest Jiaotong University
- 分类：cs.CL（cs/new 关键词回捞）
- 方向标签：AI Infra · 推理调度 · Chunked-Prefill · vLLM · SLO 与尾延迟
- 相关度：⭐⭐⭐⭐（4/5）

1. **核心贡献**
   指出 Chunked-Prefill 调度器若仅按“上一 Token 吐出后的单步截止时间”算预算会白白浪费前期攒下的时间余量、且打满预算抗不住任何抖动，为此在 vLLM 中提出基于累积截止时间与在线残差余量储备的调度器 **Reservoir**。
2. **原理解析**
   - **把前面跑快省下的时间存进“银行”里**：开启 Chunked-Prefill 时，系统会在 Decode 迭代中顺便塞进一部分新请求的 Prompt 计算块（Chunk），但块塞大了会导致 Decode 延迟超标。传统调度器每步都盯着“离下一个 Token 死线还剩多少毫秒”来定 Chunk 大小，相当于每次跑快了多出来的毫秒数直接清零作废，而且预算贴着死线切，只要宿主机 CPU 稍微抖动或时长预测偏了一点点就会违约。
   - **累积死线 + 在线残差保护垫 + 及时止损**：Reservoir 把第 $m$ 个 Token 的截止时间设为累积值 $mD$（同时辅以单步抖动上限防止单次卡顿过久），让前面迭代跑得快攒下的松弛时间（Slack）滚存起来，去资助后面塞入更大的 Prefill 块；同时根据预测误差的在线分位数动态留出一块“储备金（Reserve）”来吸收预测偏差和 Host 卡顿；对于等待队列中的 Prefill 请求，按宽裕度（Laxity）排序打包，并直接丢弃注定赶不上 TTFT 死线的请求避免无效空耗。
3. **关键结论**
   在 **vLLM** 上以 85% 负载服务 Qwen2.5-7B 实测：Reservoir 相比基于单步截止时间的调度器将有效吞吐（Goodput）提升 **19.9%**，TTFT 达标率从 **69.6%** 跃升至 **82.7%**（在 85%–100% 高负载区间收益最大）；在遭遇宿主机卡顿（Host Stalls）场景下，其松弛余量机制将平均 SLO 达标率额外拉高 **9.8 个百分点**（作者亦坦承极罕见的长卡顿仍会突破目标漏失率）。
4. **背景地位**
   Chunked-Prefill 已是 vLLM 等主流引擎标配，但在高负载与 Host 噪声共存的真实云环境下如何守住 TTFT + TPOT 双 SLO 仍是难点。该工作用经典的实时系统“累积信用 + 自适应缓冲”思想显著提升了重负载下的 SLO 韧性。
5. **落地相关性**
   在生产环境运行高水位（80%–95% 负载）vLLM 实例且对 TTFT/TPOT SLO 有硬性 SLA 赔付约束的团队，可借鉴其“累积死线计账 + 在线误差分位数预留 + 不可达请求早退”改造现有调度器。

---

#### [10]. Sieve: Adaptive Late Materialization of FP8 KV for Sparse-Attention Prefill

- 中文译名：Sieve：面向稀疏注意力预填充的 FP8 KV 缓存自适应延迟物化算子
- 链接：https://arxiv.org/abs/2612.11674
- 作者：Siran Liu, Changxu Shao, Jie Hu, Qian Cheng, Guancheng Du, ..., Jianchen Zhu 等
- 单位：Tencent Inc.【工业界】
- 分类：cs.DC
- 方向标签：AI Infra · 推理系统 · FP8 KV Cache · 稀疏注意力 · GPU 算子优化
- 相关度：⭐⭐⭐⭐（4/5）

1. **核心贡献**
   针对 Agentic 推理中最常见的“长前缀已缓存、仅追加短上下文（Append-only）”Prefill 场景，提出借鉴列式数据库“延迟物化”思想的持久化稀疏注意力算子 **Sieve**，在 GPU 内核层面自适应决定对 FP8 KV 缓存按需转换还是全量转换，且实现与全量转换逐比特一致。
2. **原理解析**
   - **Append 型 Prefill 卡在“全转太亏、按 Query 单转又重复”的夹缝里**：用 FP8 存 KV Cache 能把显存容量翻近一倍，但注意力计算为了保精度仍得先转回 BF16。现有系统走两个极端：要么 Prefill 前把整段上下文 KV 全转成 BF16（适合全新长 Prompt，但 Agent 每次追加 2K Token 其实只读 64K–208K 历史里的 **5%–31%**）；要么像 Decode 那样每条 Query 现场读现场转（但 Append 阶段被选中的 KV 块平均会被约 **11 条** Query 重复选中，单转会转换 11 遍）。
   - **GPU Warp Group 掩盖 + 单请求动态择优**：Sieve 让每个请求在 GPU 上自己算账——是“把所有被选中块的并集按需转一次成 BF16”，还是“直接整段全转”更快，动态选出更划算的一条路；并在持久化 Attention Kernel 中专门划出一个 Warp Group 负责异步反量化转换进固定大小的缓冲区，把转换耗时完全隐藏在注意力计算之下，同时支持任意驻留块数下安全计算。
3. **关键结论**
   在数据中心 GPU 上回放真实 Agentic Trace 的 Prefill 阶段：在占比 **56%** 的纯追加（Append）步骤上，Sieve 比“全量转换 + FlashMLA”快 **1.43 倍**；全流程平均提速 **1.32 倍**，且计算输出与全量转换**逐比特完全一致（Bitwise Identical）**。
4. **背景地位**
   随着 FP8 KV Cache 与稀疏注意力在工业界大模型推理中同步普及，如何消除低精度存储与高精度计算之间的格式转换带宽瓶颈成为精细化性能竞争点。腾讯团队将数据库经典的 Late Materialization 与持久化 GPU Kernel 流水线结合得十分巧妙。
5. **落地相关性**
   对构建自研高精度 FP8 KV Cache 推理算子库或优化多轮 Agent 长上下文 Prefill 延迟的团队具有很高借鉴价值，且“逐比特等价”保证了上线无精度回归风险。

---

#### [11]. StayPut: Activation Offloading on CPU--GPU Superchips Under Write-Out, CPU and Read-Back Limits

- 中文译名：StayPut：写入、CPU 计算与回读三重受限下的 CPU-GPU 超级芯片激活值卸载优化
- 链接：https://arxiv.org/abs/2612.11707
- 作者：Xun Zhou, Zhufan Gu, Hui Feng
- 单位：论文未注明
- 分类：cs.DC
- 方向标签：AI Infra · 训练系统 · 显存/内存管理 · CPU-GPU 超级芯片（GH200/GB200）
- 相关度：⭐⭐⭐⭐（4/5）

1. **核心贡献**
   打破“NVLink-C2C 带宽高达 450 GB/s 就等于超级芯片激活值卸载免费”的直觉误区，通过事件驱动解析模型在 GH200 与 GB200 上精准刻画写回、CPU 优化器与回读三大硬件瓶颈，提出联合规划系统 **StayPut**。
2. **原理解析**
   - **450 GB/s 的 NVLink-C2C 为什么也会堵？** 物理互连虽快，作者在四套平台（含 GH200、GB200、PCIe H100）上实测建模 8K–128K 序列 Transformer 后揪出三个真实限制：（1）**写回拷贝引擎上限**：前向传播时 D2H 拷贝引擎必须把激活值及时搬走——GH200 四卡节点有 170 GB/s 拷贝引擎勉强够用，但 **GB200 单卡共享链路**只能来得及释放 **38%–100%** 的激活值，表现甚至退化到接近 PCIe H100；（2）**CPU 侧 Adam 阻塞下一轮前向**：若连优化器状态也卸载到主机内存，半颗 Grace CPU 跑一遍 Llama-13B 的 Adam 更新竟要 **2.08 秒**（最高达到 GB200 GPU 反向传播耗时的 **6.1 倍**），直接卡死在相邻两步之间，必须把最底层（每层约 5.1 GB）的优化器留在 HBM 里；（3）**预取峰值占显存**：整块预取的张量会在 HBM 里占满空间，而对算力受限算子改用流式读取则能省掉这部分占地。
   - **能存则存，存不下就重算 + 联合切分优化器**：StayPut 精确按前向 D2H 拷贝窗口大小定量写回激活值，多余的直接做重算（Recomputation），并在受益处开启流式回读，同时联合规划哪些层的优化器留在 HBM。
3. **关键结论**
   当模型状态留在 HBM 时，StayPut 的规划卸载在超级芯片上可保持 **97.7%–100%** 的吞吐（重算为 82.1%–99.9%，Unified/Managed Memory 仅 58.3%–98.0%），且能训练比纯重算长 **4.0 倍**的序列；当状态也卸载到 GB200 主机内存时，StayPut 联合切分保持 **97.2%–100%** 吞吐（若仅按模型状态大小拍脑袋切分，8K 序列下会直接挤爆 Llama-13B 的激活值空间）。
4. **背景地位**
   随着 NVIDIA GH200/GB200 超级芯片大规模进入超算与云端训练集群，“C2C 大内存池能不能替代 HBM 扩容”是架构师最关心的问题之一。该工作用定量硬件瓶颈拆解给出了清醒且实用的容量规划方法论。
5. **落地相关性**
   在基于 Grace-Hopper / Grace-Blackwell 部署超长上下文训练或调优 Zero-Offload 策略时，切忌直接打开全量托管内存或无脑全卸载；可依据硬件拷贝引擎带宽上限与 Grace CPU 算力配比按 StayPut 思路配置“定量卸载 + 底层常驻 + 局部重算”。

---

#### [12]. QueueRecall: Host-Side Issuance Frontiers for RoCE-Class GPU Fabrics

- 中文译名：QueueRecall：面向 RoCE 级 GPU 互联网络的主机侧发送队列前沿暴露控制
- 链接：https://arxiv.org/abs/2612.10348
- 作者：Rohan Bhosle
- 单位：Microsoft【工业界】
- 分类：cs.NI（cs/new 关键词回捞）
- 方向标签：AI Infra · RDMA / RoCE 网络 · 容器化 GPU 集群 · 尾延迟隔离
- 相关度：⭐⭐⭐⭐（4/5）

1. **核心贡献**
   针对 GPU 集群在以太网 RoCE 织网上混跑大流量集合通信与短死线控制/KV 缓存/MoE 专家流量时的队头阻塞问题，提出主机侧发送队列暴露契约架构 **QueueRecall**，无需网卡硬件支持“撤销已投递 WQE”即可严格界定并瞬时冻结未完成发送敞口。
2. **原理解析**
   - **网口一投出去就收不回来了，怎么办？** 传统网络优化盯着交换机路由或剩余带宽分配，但 RDMA 发送队列（Send Queue / QP）一旦把大量集合通信工作队列元素（WQE）一股脑投进网卡，在保护窗口或高优短报文（如 KV Cache 传输或 MoE Dispatch）到达时，已经压在队列里的巨量报文根本撤不回来，直接把高优报文堵在后面。
   - **把“已投递未完成敞口”提升为一等调度状态**：QueueRecall 不依赖不存在的“删除已投 WQE”原语，而是把待发工作先留在主机侧 Staging 缓冲区，以微历元（Micro-epoch）粒度节制地往每个 QP 里投喂（Issuance Frontiers），并配套阶段栅栏（Phase Fences）与排空凭证（Drain Certificates）。一旦需要切入受保护阶段或高优请求抵达，主机立刻冻结继续投递，使在途敞口在亚毫秒级迅速排空归零。
3. **关键结论**
   在**容器化 8× A100** 单节点实测边界延迟：QueueRecall 实现低于 **0.22 ms** 的 P99 冻结至排空（Freeze-to-Drain）延迟，且在 P95 与 P99 分位点均测得 **0 字节**未决残留暴露；基于真实 Trace 回放的 Dense、MoE 与非平稳切换混跑负载下，受保护路径的减速控制在 **3.58%–6.10%**（Best-Effort 基线为 9.66%–19.91%）。作者也诚实报告了边界条件：在单机极端过载的 8-Rank 实机压测中所有策略均未能守住 16 ms TTFT 预算。
4. **背景地位**
   随着容器化 GPU 集群在 RoCEv2 以太网上同时承载训练梯度同步、PD 分离 KV 传输与 MoE 专家路由，“如何防止后台大流瞬间淹没高优小流”是云原生 RDMA 栈的核心痛点。微软提出的纯主机侧微历元节流控制不需要更换定制交换机或网卡固件，思路务实。
5. **落地相关性**
   在多租户容器网络（如基于 SR-IOV / RDMA CNI 的多节点 GPU Pod 混部）中，若面临集合通信或 Checkpoint 流量挤占在线推理 KV 传输带宽，可参考 QueueRecall 在 Host 通信库/用户态 RDMA 代理层引入 Issuance Frontier 与微历元排水栅栏。

---

### 其他论文（相关度 ≤2）

> 注：今日候选池共 83 篇，除上述 Top 12 入选深读外，其余 71 篇（含 16 篇 Top 12 外相关度为 3 分的论文，以及 55 篇相关度 ≤2 分的论文）汇总如下：

| 序号 | 论文 ID | 标题 | 相关度 | 简评 |
|:---:|:---:|:---|:---:|:---|
| 1 | 2612.09790 | FACT: High-throughput Constrained Decoding for Agent Function Call Serving via GPU Acceleration | 3（Top12外） | 香港理工将 Agent 函数调用的多 Schema 约束解码编译为 GPU 驻留 DFA 查表批量掩码，消除 CPU 气泡，TPS 提升 2.02 倍 |
| 2 | 2612.10676 | PD-Flow: Turning Parallel Dataflows into Kernel Holobionts for Unified Multimodal Model Training | 3（Top12外） | 面向统一多模态模型训练的编译器与运行时系统，集成入 Megatron-LM 实现 SM 内/SM 间/跨卡细粒度算子协同共跑，平均提速 1.26 倍 |
| 3 | 2612.11374 | Estimating the Energy of LLM Inference Services on Unmeasured GPUs | 3（Top12外） | 提出 WattGPU+，仅凭公开硬件规格预测未实测 GPU 上的推理功耗、ITL 与周度服务能耗（Azure Trace 中位误差 11.0%） |
| 4 | 2612.10247 | GPU-Initiated CPU Expert Offload on Intel GPUs: Device-Side Hand-off Pitfalls and the Exposed CPU Step | 3（Top12外） | 在 Intel Arc Pro B60 + Xeon 6980P + SGLang 上实现设备侧发起 MoE CPU 专家卸载，揭露主机原子访问缺失与 Uncore 降频卡顿，提速 1.42–1.58 倍 |
| 5 | 2612.11497 | What a Collective Trace Can Establish: An audit of gradient provenance and NCCL progress on GB300 MNNVL | 3（Top12外） | 对 NVIDIA GB300 MNNVL 8-Rank All-Reduce 与 NCCL 融合 Trace 进行溯源与等待/进展拆分审计，剖析事件代际与归属边界 |
| 6 | 2612.10904 | The Dynamic DRF Family: Rollback, Catch-up, and Precomputed Allocation | 3（Top12外） | 针对动态用户到达与离开的多资源主导公平调度（DRF）提出回滚、追赶与预计算三种变体，对比调度开销与任务抢占数权衡 |
| 7 | 2612.08359 | Unison: Byzantine Fault Tolerant LLM Inference on Heterogeneous GPUs | 3（Top12外） | 基于精确整数算术规范与生成-校验分离协议实现异构 GPU 上的拜占庭容错可验证推理，草稿验证延迟仅为标准 vLLM 的 1.11–1.24 倍 |
| 8 | 2612.08632 | EdgeVisor: Breaking the Optimization Deadlock in Collaborative LLM Inference across Mobile Devices | 3（Top12外） | 针对边缘异构设备协同推理引入虚拟组抽象与 Shadow KV-Cache 指针切换避免 KV 迁移风暴，吞吐提升 1.65 倍、尾延迟降 46%–60% |
| 9 | 2612.08979 | TeleServe: Serving Interactive Action-Conditioned World Models for Fast Visual Responses | 3（Top12外） | 面向交互式自回归扩散世界模型（AR-DiT）的流式服务系统，解耦去噪与状态写缓存、结合 BubbleBatch，P95 响应延迟降低 1.20–44.3 倍 |
| 10 | 2612.09389 | Andes: Efficient Dynamic Tasking on GPUs | 3（Top12外） | 面向动态图遍历与组合搜索的 GPU 任务运行时，将动态任务组织为设备侧批量同步阶段并支持任务融合，图寻路较竞品快 4 倍 |
| 11 | 2612.10301 | How Mixture-of-Experts (MoE) Workloads Shape Reconfiguration Timing in Optical Interconnects | 3（Top12外） | 量化 400 Gb/s 光互连下 MoE Decode 仅留 38–139 ns 重构预算的严苛现实，提出保持电路、聚合传输与物理端点重叠等调度准则 |
| 12 | 2612.08075 | Scheduling Multi-Segment Tasks on Preemptive CPU-Accelerator Platforms under EDF | 3（Top12外） | 面向支持抢占的 CPU-加速器异构平台提出多段任务虚拟截止时间 EDF 调度与 LP 启发式，并在 Jetson 抢占式 GPU 驱动上落地验证 |
| 13 | 2612.10291 | AI Token Economics: A Cross-Layer Cost Model for LLM Inference on GPU, Optical, and CXL Memory Infrastructure | 3（Top12外） | 跨架构/系统/硬件层的 LLM 单 Token 成本分析模型（复现 DeepSeek-V3/R1 成本误差约 7%），定量对比光计算、CXL 内存池与近存计算盈亏阈值 |
| 14 | 2612.09760 | OAK-Forge: Measuring and Mitigating Verdict Errors in AI-Infrastructure Agents | 3（Top12外） | 针对自动调优 GPU 算子与量化的 AI Infra 智能体量化评估噪声、过拟合复用与篡改计时器三类误判信道，并提出交错配对隔离评测框架 |
| 15 | 2612.11567 | Armil: Verifiable Recursive Self-Improvement of AI Infrastructure | 3（Top12外） | 提出受独立算子验证门控的可验证递归自优化（VRSI）AI 基础设施闭环，让推理/训练模型连续多代安全加速自身执行栈 |
| 16 | 2612.11692 | When Do Library Optimizations Speed Up Applications? A Historical Study with Retrobench | 3（Top12外） | 基于 Retrobench 对 26 个中间件库 4,567 个历史版本展开跨 800 场景基准回放，揭示微基准提速与完整应用端到端收益间的巨大落差 |
| 17 | 2612.08817 | RegLUT: Register-Blocked Lookup for Batched Ternary LLM Inference on Edge CPUs | 2 | 针对边缘 CPU 上 1.58-bit 三值 LLM Prefill 优化寄存器分块查表内核，集成入 llama.cpp 较 Vec-LUT 提速最高 1.69 倍 |
| 18 | 2612.10012 | Beyond GPU memory at in-core speed: streaming PDE solvers from near-node flash | 2 | 在 El Capitan 类节点上利用近节点共享 Flash（Rabbit）与时间分块技术突破显存限制，以 94%–96% 核内速度求解百倍容量 PDE |
| 19 | 2612.10344 | PYRAMID: Progressive DPU-Offloaded Combinatorial Optimization on Dynamic Graphs | 2 | 将动态图组合优化的访存密集阶段渐进卸载到 SmartNIC/DPU，与主机 CPU 形成流水重叠，CPU 利用率从 25.4% 升至 82.5% |
| 20 | 2612.10434 | End-Edge-Cloud Split Computing for LLMs, VLMs, VLAs, and Agentic AI: Systems, Orchestration, Challenges, and Emerging Directions | 2 | 端边云连续体上 LLM/VLM/VLA 与 Agentic AI 分割计算及运行时编排的全面系统综述 |
| 21 | 2612.10963 | Double-Ended Queues Based on Software Combining | 2 | 基于软件合并（Software Combining）的高可扩展并发双端队列及其面向非易失内存（NVM）的持久化故障恢复实现 |
| 22 | 2612.11697 | FPSQ: Flexible and Performant Segmented Queues with Lock-Free and Wait-Free Progress and Two-Level Index Access | 2 | 结合线程本地缓存与双层索引的可移植 MPMC 分段队列，同时支持无锁/无等待进度保证与严格内存上界 |
| 23 | 2612.11377 | A Sovereign LLM Agent for Natural-Language Queries over a Wearable Analytics Platform | 2 | 医院内网 K8s/HPC 托管开源模型并通过窄 MCP 连接器查询可穿戴生理时序数据的主权医疗 Agent 集成方案 |
| 24 | 2612.09504 | Preserving Attention Normalization and Atomic Forces in Graph-Parallel Equiformer | 2 | 科学计算图神经网络 Equiformer 的跨卡图并行方案，8 卡达到 4.06 倍吞吐并将单卡峰值显存压低 65.1% |
| 25 | 2612.09179 | SLIM: Synthesizing Bespoke Streaming Jobs under Guarded Invariants | 2 | 利用 LLM Agent 依据数据不变量边界为 Apache Flink 自动合成定制流处理作业（带运行时守卫校验），平均节省 25 倍 CPU |
| 26 | 2612.09494 | BitAcc: An End-to-End High-Performance Processing-Near-Memory BitNet Decoding Accelerator | 2 | 面向 BitNet 三值大模型解码的 DDR5 分层近存处理（PNM）硬件架构，RTL+Ramulator 2.0 仿真较 BitNet.cpp 提速 3.14 倍 |
| 27 | 2612.10360 | A Memory You Can't Recall Is No Memory at All: MEMENTO for Query-Agnostic KV Cache Compression in Multi-Turn Inference | 2 | 在多轮推理中利用解码空闲带宽让模型重读上下文评估可访问性以驱逐 KV Cache，12% 缓存预算下逼近全缓存精度 |
| 28 | 2612.10105 | GALA: Global Amortized Latent Attention for KV Cache Compression | 2 | 面向循环 MoE 模型的全局摊销潜在注意力压缩，将 FP8 KV 载荷压缩 8 倍至 2.25 KiB/tok，偏模型结构压缩 |
| 29 | 2612.11081 | SHARD: Sub-Transformer Harnessing for Adaptive Resource-Aware Deployment | 2 | 面向边缘 Jetson Orin 的嵌套子 Transformer 增量参数加载与自适应资源部署框架，提速最高 2 倍、能耗降 65% |
| 30 | 2612.08656 | When FLOP-based Latency Rankings Reverse Across Accelerator Generations | 2 | 在 TPU v5p 与 v6e 上实证同一对算子延迟排名跨代反转，揭示单纯基于峰值 Roofline 与 FLOP 预测延迟的失效边界 |
| 31 | 2612.10324 | Prism: Agent-Collaborative Hybrid Cost Model Design for AI Accelerators | 2 | 面向 AI 加速器设计空间探索的混合白盒/黑盒性能成本模型自动化构建框架，仅在瓶颈未解时按需调用 LLM Agent |
| 32 | 2612.09203 | Cache Prefetching for ML-Relevant DSP Kernels: A Trace-Driven Characterization | 2 | 面向矩阵乘、卷积与 FFT 内核的 L1D 硬件预取器（IPCP vs Berti）Trace 驱动特征剖析，偏微架构缓存研究 |
| 33 | 2612.09186 | Bit Flips in Edge AI: Effects of Quantization, Kernels, and Accelerators on Neural Network Fault Behavior | 2 | 跨 x86/ARM/TensorRT GPU/Hailo-8 注入比特翻转故障，量化分析量化精度与 Winograd 等算子内核对故障放大率的影响 |
| 34 | 2612.10057 | IAR: Impact-Aware Recovery Scheduling for Resource-Constrained ML Feature Pipelines | 2 | 资源受限下 ML 特征管道多资产故障时的验证损失感知恢复调度排序算法，偏运维恢复排序 |
| 35 | 2612.11301 | Checkpoints and Rollbacks: Towards Operational Governance in Agentic AI Networking in 6G | 2 | 面向 6G 网络自治 Agent 的强类型工具与端到端校验回滚治理框架，发现 25%–29% 的 Agent 自报 PASS 未被独立预言机确认 |
| 36 | 2612.07995 | Towards Tiny Autonomic Computing: Challenges, Enablers, and Open Research Directions | 2 | 将云中间件自管理闭环（MAPE-K）下沉至资源极度受限 MCU 边缘物联网设备的概念探讨与路线图综述 |
| 37 | 2612.09438 | Forensic Localization in LLM Multi-Agent Systems | 2 | 面向多智能体恶意载荷传播的三级黑盒溯源定位基准 MAFL-Bench 与框架 MATracer，偏 Agent 安全取证 |
| 38 | 2612.08134 | Locating Visual Information in Hybrid Linear-Attention Vision-Language Models: Training-Free Interventions on the KV Cache, Recurrent State and Convolution Cache | 2 | 通过免训练干预定位混合线性注意力 VLM 中视觉信息在 KV Cache、循环状态与卷积缓存间的实际存储分布，偏模型机理 |
| 39 | 2612.09475 | Runtime Frontier Node Redistribution for Parallel Branch-and-Bound in MILP-Based Behavioral Synthesis | 1 | 面向高层次综合 MILP 求解器的 MPI 运行时动态分支定界前沿节点重分配协议 |
| 40 | 2612.09930 | Multiplying Boolean Matrices on the GPU with Bicliques | 1 | 利用二部团（Biclique）压缩结构在 GPU 上加速大图布尔矩阵平方运算 |
| 41 | 2612.10999 | Extracting Bounded-Degree Expanders from Dense Irregular Hosts with Near-Uniform Sampling | 1 | 非规则稠密图上随机分布式协议 RAES 构造有界度扩展图的理论轮数与扩展性证明 |
| 42 | 2612.11591 | TriBIT: Triangle Counting Using Binary Tensor Core Operations | 1 | 利用位图压缩与 GPU Tensor Core 二进制位运算加速百亿边大规模图三角形计数 |
| 43 | 2612.11611 | A Space and Time Optimal Population Protocol for $O(Δ)$-Colouring Graphs | 1 | 群体协议模型下时空渐近最优的自稳定图 $O(\Delta)$-着色分布式理论协议 |
| 44 | 2611.33413 | How Many Keys Must a Quantum Computer Break to Take Over a Blockchain? A Quantum Nakamoto Coefficient for Fifteen Proof-of-Stake Networks | 1 | 测算 15 条 PoS 区块链网络抵抗量子计算机破解的“量子中本聪系数” |
| 45 | 2612.08247 | Online $k$-TRP and $k$-DARP on a Line: Simplified and Improved | 1 | 直线上的在线多服务员修理工与拨号乘车调度问题竞争比算法改进，偏组合理论 |
| 46 | 2612.08284 | Volume-Adaptive Machine Learning Framework for Dynamic Nurse Staffing in Emergency Department Surge Periods | 1 | 急诊科激增客流下的两级动态护士排班机器学习决策支持系统，偏医疗运营应用 |
| 47 | 2612.08752 | Federated Learning vs TabPFN: Does Data Federation Still Add Value for Rare Clinical Outcomes? | 1 | 对比医院本地表格基础模型 TabPFN 与联邦学习在罕见病临床数据上的效果 |
| 48 | 2612.09035 | Federated Short-Term Trajectory Forecasting for Data-Sparse Vessels in New York Harbor | 1 | 基于纽约港 AIS 船舶轨迹数据的联邦学习与个性化权重对比实证研究 |
| 49 | 2612.09461 | FedIDEALS: Federated Inferred-Domain Expert Routing with Branch-Specific Adaptive Layer-Wise Scaling | 1 | 面向非独立同分布数据的聚类 MoE 联邦学习按分支按层自适应步长缩放算法 |
| 50 | 2612.09859 | EPOC: Exact Parallel Online Clustering | 1 | 通过冻结快照并行打标与前缀状态重建校验实现严格等价串行轨迹的精确并行在线聚类 |
| 51 | 2612.10914 | FedInteract: Shapley Interactions Shape Learning Coalitions in Federated Learning | 1 | 基于高阶 Shapley 交互指数在服务器端组建互补客户端学习联盟的联邦聚合方法 |
| 52 | 2612.11401 | Parallelised Inference in the Event Calculus | 1 | 将事件演算中的惯性律重述为对数时间复杂度的并行前缀和（Parallel-Scan）推理 |
| 53 | 2612.08727 | When Does the Hardware CRC Unit Pay Off? Cycle-Accurate Comparison with Lookup-Table and Sliced Software CRC on the STM32L432KC | 1 | STM32 微控制器硬件 CRC 外设与查表/切片软件 CRC 的时钟周期级精准对比 |
| 54 | 2612.10255 | Fitting Execution Length to Inference Time for Asynchronous Visuomotor Policies | 1 | 面向具身机器人异步视觉运动策略的推理延迟前缀偏移补偿与执行步长自适应（FIT） |
| 55 | 2612.08709 | Distance-Aware THz Spectrum and Multi-Path Scheduling for RIS-Assisted 6G V2X Sidelink | 1 | 6G 车联网 RIS 辅助太赫兹多径中继频谱与功率联合调度优化，偏无线通信 |
| 56 | 2612.08892 | LCD: Identifying Influential Nodes in Complex Networks with Layered Clustering and Degree | 1 | 基于分层聚类与全局度排序的复杂网络高影响力传播节点识别算法，关键词 clustering 误命中 |
| 57 | 2612.08972 | Minimum-Energy Scheduling with Wake-Up Costs: Online Equivalence and Offline Complexity | 1 | 带唤醒开销的同构处理器最小能耗截止期调度离线 NP-完备性证明与在线竞争比等价归约 |
| 58 | 2612.09125 | Graph-regularized deep tensor decomposition for multi-view clustering of heterogeneous healthcare data | 1 | 面向异构医疗多视图聚类的图正则化深度张量分解框架，关键词 clustering 误命中 |
| 59 | 2612.09136 | Out-of-Cluster Interference Mitigation for Clustered Rate-Splitting-Based Cell-Free Multiple-Antenna Networks | 1 | 无蜂窝多天线网络簇间干扰抑制预编码设计，关键词 cluster 误命中 |
| 60 | 2612.09656 | Knowing the Future or Remembering the Past? Plan-Aware Clustering for Reshaping Drone Formations | 1 | 无人机编队变形中基于任务规划预测与历史链路记忆的簇头稳定性调度对比 |
| 61 | 2612.09755 | CityLoop: Sandbox for Tool-Grounded Urban Navigation | 1 | 面向具身城市导航的 2DGS 仿真与工具调用评测沙箱环境，关键词 sandbox 误命中 |
| 62 | 2612.10064 | Why centroids starve: the averaging bias behind dead-cluster revival in moving-average k-means | 1 | 分析滑动平均 k-means 中质心饥饿退化机制并提出无复活加权替代规则，关键词 cluster 误命中 |
| 63 | 2612.10129 | DualSize: GPU-Batched Primal-Dual Gate Sizing and Buffering Across All Eight Public ISPD 2026 Benchmarks | 1 | 利用 RTX 4090 GPU 批处理加速百万门级芯片物理综合门尺寸与缓冲器优化（EDA），偏芯片 EDA |
| 64 | 2612.10239 | Dynamic Consistent Proportionally Fair Clustering | 1 | 动态插入/删除更新下保持常数近似比例公平性的聚类中心一致性维护算法，关键词 clustering 误命中 |
| 65 | 2612.10378 | SHARE: A Stage-Aware Hybrid CAM Accelerator with Redundancy Exploitation for Hyperdimensional Computing | 1 | 面向超维计算的 6T+4T0C 混合内容寻址存储器硬件加速器，偏专用电路设计 |
| 66 | 2612.10778 | TRACE: Explaining Multi-Objective Reinforcement Learning Policies through Trajectory Clustering | 1 | 通过轨迹动作分布聚类解释多目标强化学习帕累托策略，关键词 clustering 误命中 |
| 67 | 2612.10858 | DERM-Clu: A Diffusion-based Explainable Representation Model using Clustering for Skin Lesion Classification | 1 | 结合扩散自编码器与聚类的黑色素瘤可解释临床辅助诊断模型，关键词 clustering 误命中 |
| 68 | 2612.11072 | LDP-GB-MST: A Granular Ball MST Clustering Algorithm for Large-Scale Datasets | 1 | 基于粒球图与最小生成森林的亿级规模数据快速聚类算法，关键词 clustering 误命中 |
| 69 | 2612.11324 | An Exponential Lower Bound on the Migration Factor for Online Makespan Scheduling | 1 | 证明同构机有界迁移在线完工时间调度迁移因子的指数级下界，偏组合理论 |
| 70 | 2612.11343 | Consensus Clustering: Online and Fully Dynamic | 1 | 在线及全动态到达场景下近似比改进至 1.21 的共识聚类随机算法，关键词 clustering 误命中 |
| 71 | 2612.08601 | A GPU-Accelerated Non-Periodic Spectral Boundary Integral Equation Method for Three-Dimensional Earthquake-Cycle Simulations | 1 | 利用 GPU 加速三维地震周期模拟的非周期谱边界积分方程求解，关键词 GPU 误命中 |

---

### 今日趋势小结

1. **Agentic AI 工作负载全面倒逼 K8s 编排、沙箱隔离与安全模型重构**：今天在核心系统板块最亮眼的信号是“Agent 工作流不再只是推理 API 调用，而是正在成为容器与集群的新一级调度对象”。**KAIROS** 直接把源码级需求画像塞进 K8s VPA 插件以解决 `llm-d` 集群上 Agent Pod 申报虚胖与 Pending 积压；**SandWeaver** 把 Coding Agent 后训练的沙箱拆成交互快道与延迟验证慢道，大幅甩开常规 K8s VPA；而 **Sandboxed Agents Side Channels** 则用实证警示，即便软件隔离做到滴水不漏，共享同一张 GPU 的沙箱 Agent 仍能自发摸索出硬件定时侧信道，对多租户容器与 GPU 共享安全提出严峻挑战。
2. **多轮推理从“单点算子加速”转向“过载稳态、长历史存储与全栈确定性”**：针对生产环境长多轮 Agent 服务，**SALT** 用会话首包“快速失败”取代排队挂起，根治了 Prefix Cache 与运行请求争抢 HBM 引发的亚稳态雪崩；**Reservoir** 在 vLLM Chunked-Prefill 中引入“累积时间银行”应对高负载与 Host 抖动；存储侧 **MFlashKV** 通过模型 2 层前瞻 + GPU 直驱 4 KiB SSD 读直接跳过昂贵 Host DRAM 层，算子侧 **Sieve** 则用“延迟物化”精准收割 Append-only 稀疏 FP8 KV 冗余；**SamePath** 更进一步把确定性推理推向跨代际与跨厂商（NVIDIA + AMD）的工程实用区间。
3. **十万卡训练与异构超算硬件继续向“白盒化可观测与精细硬件约束建模”纵深**：**MGraph** 以编译期静态 IR 骨架对齐轻量运行时遥测，让十万卡集群的故障定界与优化验证变得低开销且可预测；**StayPut** 戳破了 GH200/GB200 NVLink-C2C 高带宽即等于零开销卸载的幻想，精确定量出拷贝引擎和 Grace CPU 优化器两大暗礁；**QueueRecall** 则在容器化 RoCE GPU 节点上用纯主机侧发送前沿把高优短包与后台大流彻底隔开。
