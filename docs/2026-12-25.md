## arXiv 系统方向日报 · 2026-12-25

### 今日概览

今日（2026-12-25）arXiv 共扫描 `cs.DC`（36 篇）、`cs.OS`（5 篇）、`cs.PF`（10 篇）及 `cs/new` 关键词补录（15 篇），去重后共计 **56 篇**新提交/交叉列表论文（已忽略 Replacements）。经相关性筛选，保留 **12 篇**高相关论文展开精读（7 篇 5 分、4 篇 4 分、1 篇 3 分），其余 **44 篇**（≤2 分）归入文末「其他论文」。

今日热点高度聚焦两大主线：
1. **Agentic 时代的容器沙箱与安全隔离**：从生产级百万沙箱平台（阿里云 ROCK）、基于用户态调用门与 eBPF 的 gVisor 系统调用加速（SBox）、Serverless 热容器操作系统原生内存共享，到多智能体信息流隔离（AgentBridged Sandbox）与单机高并发 Agent 内存削峰调度（PeakShift），容器运行时正围绕“有状态长会话 + 高并发突发扇出 + 强安全隔离”全面重构。
2. **Agentic LLM 推理的 KV Cache 稳定性与分层编排**：多篇论文直击多轮 Agent 对话下 Prefix KV Cache 引发的“亚稳态雪崩”（vLLM 实证与 RampMeter 准入控制）、PD 分离架构下的统一 KV 管理（NVIDIA Atrium）、SSD/DRAM 分级 KV I/O 与 GPU 准入协同（SluiceKV），以及 Chiplet GPU（MI300X）上的 vLLM 服务优化与异步 RL 节点配比调优。

---

### 逐篇解读

#### [1]. SBox: System Call Interposition for User-Space Sandboxing
- 中文译名：SBox：面向用户态沙箱的高效系统调用拦截机制
- 链接：https://arxiv.org/abs/2612.39046
- 作者：Miguel Lourenço, Rudi Horn, Matthias Neugschwandtner, Nuno Santos, Rodrigo Bruno
- 单位：INESC-ID / 里斯本大学高等理工学院 (IST, University of Lisbon)、Oracle【工业界】（第二作者标注为独立研究者 Unaffiliated）
- 分类：Operating Systems (cs.OS); Cryptography and Security (cs.CR)（New submission）
- 方向标签：`[容器与运行时] [性能与可靠性]`
- 相关度：5/5 ⭐⭐⭐⭐⭐

1. **核心贡献**
   - 提出新型系统调用拦截机制 SBox，同时兼顾高安全性、高性能与完整应用兼容性，无需修改 Linux 内核，也不依赖 Intel MPK 或 SUD 等特定硬件/内核特性。
   - 利用“用户态调用门（Call Gate）+ 单寄存器秘密令牌 + 内核 eBPF 校验器”的轻量组合，支持未修改的二进制程序、JIT 编译代码（如 JavaScript）以及 Go 等自带运行时语言。
   - 将 SBox 集成至 gVisor、mbox、PKRU-Safe 沙箱及 FaaS 负载中，相比现有最安全拦截方案在 gVisor 上提速最高达 3.65 倍、FaaS 场景提速最高达 1.63 倍。

2. **原理解析**
   - 传统像 gVisor 这样的用户态内核沙箱，好比在 Pod 里给业务进程配了一个“安检员（Sentry）”。以往安检有两种做法：要么走 `ptrace`/`seccomp-notify` 频繁陷入内核再切回用户态，上下文切换慢得像每次过门禁都要去物业登记；要么用内存二进制重写或 Intel MPK 硬件密钥，结果一遇到 Go 协程调度或 JS V8 的 JIT 动态代码就容易失效或存在绕过风险。
   - SBox 的巧思在于把“通行证”放进一个专用 CPU 寄存器：所有受控业务的系统调用必须先经过一个受保护的用户态 Call Gate，由 Call Gate 把秘密 Token 装进指定寄存器再发起 syscall；同时在内核侧挂载一个极简 eBPF 校验器，每次真正进入内核 syscall 时只检查寄存器里有没有合法 Token——没有就直接拦截拒绝，防止恶意代码直接内联 `syscall` 指令绕过沙箱。
   - 因为安全根基完全落在“单寄存器秘密 Token + 内核 eBPF 校验”上，不需要重写复杂运行时也不依赖特定 CPU 隔离域指令，从而天然兼容原生二进制、Go、JavaScript/JIT 以及完整的 Linux 系统调用接口。

3. **关键结论**
   - 无需内核补丁、MPK 或 SUD，即可在用户态沙箱中完整支持 Go、JavaScript 等现代运行时与未修改二进制。
   - 在实际集成测试中，SBox 相比现有最优安全系统调用拦截方案实现最高 **1.63×**（FaaS 负载）、**2.12×**（mbox）、**3.65×**（gVisor）和 **4.41×**（PKRU-Safe）的性能提升。
   - 开源状态：论文未给出 SBox 自身代码仓库链接。

4. **背景地位**
   - 在云原生与 AI Agent 执行环境（如代码解释器、FaaS 函数）中，gVisor 与 Kata Containers 是强隔离的两大主流路线，而 gVisor 长期受困于 `systrap`/`ptrace` 系统调用拦截开销。该工作在系统调用拦截这一底层基础设施上给出了一种兼得“通用兼容性+强安全性+低开销”的新路径。

5. **落地相关性**
   - **极高**。如果你在生产环境用 gVisor（`runsc`）承载不可信代码、Serverless 函数或 AI Agent 工具执行容器，SBox 直接瞄准了 gVisor 最大的性能瓶颈，且由于无需改宿主机内核（依赖标准 eBPF），对现有 K8s 节点改造门槛较低。

---

#### [2]. Agentic Sandboxes in the Wild: Workloads, Resource Use, and Failures
- 中文译名：生产环境中的智能体沙箱：负载特征、资源利用与故障剖析
- 链接：https://arxiv.org/abs/2612.38219
- 作者：Wei Gao, Dong Chen, Lunxi Cao, Yuheng Zhao, Shuaibing Zhao, ..., Wei Wang 等
- 单位：香港科技大学 (HKUST)、阿里巴巴集团 (Alibaba Group)【工业界】
- 分类：Distributed, Parallel, and Cluster Computing (cs.DC)（New submission）
- 方向标签：`[容器与运行时] [编排与调度] [AI Infra]`
- 相关度：5/5 ⭐⭐⭐⭐⭐

1. **核心贡献**
   - 首次大规模披露并系统分析生产级 AI Agent 沙箱平台（阿里云 ROCK）的真实负载特征，覆盖 3 个生产集群长达 3 个月的调度轨迹与 1 个月网关日志（数百万沙箱、数十亿次请求）。
   - 提出 ROCK 生产架构：支持跨轮次执行上下文持久化、OCI 镜像与资源配置解耦、同步扇出（fan-out）下的流量分离与选择性预热，以及面向大模型生成动作的分层故障遏制与恢复机制。
   - 总结出四大生产洞察，为 Agent 沙箱的弹性扩缩容、执行状态与算力解耦、选择性镜像缓存与预热指明方向。

2. **原理解析**
   - 传统 Serverless 容器（如 AWS Lambda）是“用完即焚、无状态”的，而 AI Agent 沙箱完全不同：一个 Coding Agent 在多轮思考间隙可能暂停几十秒去等 LLM 输出，但它的文件系统修改、后台进程和环境变量必须“活”在容器里不能丢。
   - 论文把这比作“占着茅坑不拉屎”的资源矛盾：沙箱为了保留状态必须一直挂着，导致生产集群里大量沙箱的 CPU 和内存处于极度稀疏利用状态；一旦模型开始做 RL 采样或批量评测，又会瞬间触发大规模**同步扇出（synchronized fan-out）**，成百上千个沙箱在同一秒同时拉起，打爆控制面和镜像拉取链路。
   - ROCK 的解法像给 K8s Pod 做了“状态与算力解耦 + 交通管制”：第一，资源规格不再死绑在 OCI 镜像上，可按任务动态注入；第二，面对扇出创建风暴，采用流量隔离、后端限流（rate limiting）与基于画像的选择性预热；第三，针对模型可能执行危险命令或死循环，构建运行时隔离、cgroup 资源限制、动作约束与健康探针组成的分层故障隔离网。

3. **关键结论**
   - **四大实证发现**：① 沙箱需求在不同实验/任务间极度偏斜且时间上呈强突发态；② 沙箱在保活状态期间 CPU 与内存利用率极低但不能轻易销毁；③ 创建路径优化必须直面“同步扇出”峰值，且需针对多样化 OCI 镜像及 GPU/GUI 沙箱做专门优化；④ 真实生产故障倒逼出了分层动作约束与自愈机制。
   - 论文总结了面向未来 Agent 云原生底座的三大机会：细粒度资源弹性伸缩（含休眠/挂起）、将执行状态从分配的 CPU/内存资源中解耦，以及选择性镜像缓存与沙箱预热。
   - 开源状态：论文未给出 ROCK 平台开源代码或轨迹数据集下载链接。

4. **背景地位**
   - 当行业还在争论 Agent 沙箱该用 Kata、Firecracker 还是 gVisor 时，阿里云与 HKUST 联合交出了第一份基于“一年以上、数十集群、百万级沙箱”的工业界真实账本，填补了 Agentic Workload 缺乏生产 Trace 与系统画像的空白。

5. **落地相关性**
   - **极高**。正在自建 Agent Sandbox 平台（例如基于 K8s Pod / Kata / OpenSandbox）的团队，可以直接把本文的架构设计（镜像与资源解耦、扇出限流、分层动作约束）作为平台演进蓝图，避免踩进“冷启动雪崩”和“保活内存浪费”的坑。

---

#### [3]. The Overlooked Potential of Memory Sharing in Serverless Computing
- 中文译名：Serverless 计算中被忽视的内存共享潜力
- 链接：https://arxiv.org/abs/2612.37892
- 作者：Suraj Kumar Ojha, Rikesh Niroula, Xiaoning Ding
- 单位：新泽西理工学院 (New Jersey Institute of Technology, NJIT)
- 分类：Distributed, Parallel, and Cluster Computing (cs.DC); Performance (cs.PF)（New submission）
- 方向标签：`[容器与运行时] [编排与调度] [性能与可靠性]`
- 相关度：5/5 ⭐⭐⭐⭐⭐

1. **核心贡献**
   - 系统揭示了 Serverless 热容器（warm containers）之间被长期低估的操作系统原生内存共享潜力：现有调度器把每个容器的内存开销简单“相加”记账，忽略了大量同函数并发实例共享同一套运行时、依赖库与只读状态的事实。
   - 定位出多个在系统与运行时层面独立阻碍物理页共享（如 ASLR、独立进程初始化写时复制等）的关键因素，并证明联合消除这些障碍后，内存共享率可从不足 **4%** 跃升至 **90% 以上**。
   - 基于真实 Trace 仿真证明，将内存共享纳入平台资源账本后，可在同等物理内存预算下保留更多热容器，把冷启动率从约 **10%** 降至**接近零**。

2. **原理解析**
   - 在 K8s 或 FaaS 平台里，假设一个 Python 推理/数据处理函数有 50 个并发 Pod 跑在同一台宿主机上。每个容器各自启动 Python 解释器、加载 numpy/torch 动态库，宿主机调度器通常会按 `50 × 500MB = 25GB` 去扣减节点内存配额。
   - 按理说，这 50 个容器的只读代码段和初始化好的运行时对象几乎一模一样，Linux 内核的页共享/KSM 机制应该能把它们合并成同一份物理内存页。但本文测下来大吃一惊：在默认运行环境下，实际能共享的物理页竟然**不到 4%**！原因在于语言运行时初始化时的随机化、局部指针修改触发的 Copy-on-Write（写时复制）破损、JIT 内存布局差异等“系统级障碍”，把原本一样的内存页切得支离破碎。
   - 作者系统梳理并打通了这些运行时与 OS 层的“防破损”障碍，让同函数并发容器的共享率暴涨到 90% 以上。更重要的是，平台调度器不再傻傻地按孤立容器内存叠加记账，而是把“共享后的真实增量内存”作为扩容与保活预算。

3. **关键结论**
   - 消除系统与运行时层面的共享阻碍后，相同执行环境下的内存共享率可从 **<4%** 提升至 **>90%**。
   - 同函数高并发（same-function concurrency）是热容器内存消耗的主要来源，也恰恰提供了最持久、最丰厚的共享红利。
   - 基于真实 Serverless 负载轨迹（引用 Azure Functions 数据集）的仿真显示，引入共享感知的资源管理后，热容器容量大幅增加，冷启动率从约 **10%** 降至**几乎为 0**，同时避免了复杂的专用微内核改造开销。
   - 开源状态：论文未给出自身代码仓库链接。

4. **背景地位**
   - 此前学界为了降低 Serverless 内存占用，往往发明了各种侵入式专用机制（如语言级沙箱合并、专用快照/Unikernel），工程落地难度极大。本文反其道而行，证明“把 Linux 原生页共享的阻碍清掉 + 修改资源记账方式”就能拿到大部分红利。

5. **落地相关性**
   - **极高**。对于容器运行时（containerd/Kata）和 K8s 混部/超卖工程师极具启发：一方面在运行时镜像与语言预热（如 fork-server / zygote 模板化启动）上减少 CoW 污染，另一方面在 kubelet/调度器侧探索共享内存感知的超卖模型，可成倍提高节点容器密度。

---

#### [4]. Atrium: Toward Oracle-Level KV Cache Management
- 中文译名：Atrium：迈向理论上限级（Oracle）KV Cache 管理
- 链接：https://arxiv.org/abs/2612.38356
- 作者：Yangmin Li, Mingyuan Ma, Zheyu Fu, Yueying Li, Pantea Zardoshti, ..., Yanxin Zhang 等
- 单位：NVIDIA【工业界】
- 分类：Distributed, Parallel, and Cluster Computing (cs.DC)（New submission）
- 方向标签：`[AI Infra]`
- 相关度：5/5 ⭐⭐⭐⭐⭐

1. **核心贡献**
   - 针对 Agentic 多轮对话场景下 PD 分离（Prefill-Decode Disaggregated）LLM 服务的 KV Cache 浪费与重复存储问题，提出统一缓存管理系统 Atrium。
   - 提出核心架构洞见：既然 PD 分离每次都要把 Prefill 算好的 KV 传给 Decode，Atrium 直接让 Decode 收到的那份 KV 成为系统中的**唯一主副本（Single Main Copy）**，通过统一目录跨两端 HBM 与 Host 内存进行放置、降级与淘汰，做到“零额外搬运存历史、每份 KV 只计一次空间”。
   - 在 GB300 NVL72（TensorRT-LLM）与 Vera Rubin NVL72（SGLang）上实测，缓存命中率达到理论 Oracle 上限的 **99.1%–100.0%**，最大吞吐分别提升 **1.48×** 和 **1.68×**。

2. **原理解析**
   - 在目前的 PD 分离推理集群里，各节点的 KV Cache 像一个个互不联通的“私有仓库”：Prefill 算完 KV 传给 Decode 后，Prefill 节点可能保留一份、Decode 节点用完可能直接扔掉或只留给自己看，后端如果再挂个共享 KV 存储池，同一轮对话的 KV 甚至在集群里存了两三份，白白浪费宝贵的 HBM 和主机内存，导致多轮 Agent 对话前缀命中率上不去，Prefill 节点被迫大量重算。
   - Atrium 相当于在所有 Prefill 和 Decode 节点的 HBM + Host RAM 上搭了一套“全局统一目录 + 独占式（Exclusive）多级缓存”。由于请求结束后 KV 本来就已经传到了 Decode 端，Atrium 直接把 Decode 手里的这份升级为全集群唯一的“主副本”（零额外网络拷贝开销！），并把 Prefill 端那份释放掉避免重复记账。
   - 当下一轮 Agent 请求到来时，无论调度器把它分给哪一台 Prefill GPU，Prefill 都可以通过单边传输（one-sided transfer，如 RDMA/NVLink）直接按全局目录把所需的 KV 块拉过来，从而把整个集群的 HBM 和 Host 内存真正拧成“一块大缓存”。

3. **关键结论**
   - 在两套推理引擎（TensorRT-LLM、SGLang）和两代 NVL72 系统上，Atrium 的实际缓存命中率达到同等总容量 Oracle 理论上限的 **99.1%–100.0%**。
   - 在 Decode 阶段打满负载的条件下，Atrium 对 Decode 单步延迟的影响低于 **1%**（几乎无额外干扰）。
   - 端到端最大吞吐：在 **GB300 NVL72** 上使 TensorRT-LLM 吞吐达到基线的 **1.48×**；在 **Vera Rubin NVL72** 上使 SGLang 吞吐达到基线的 **1.68×**。
   - 开源状态：论文未单独提供 Atrium 的开源代码仓库链接（基于 TensorRT-LLM / SGLang 评估）。

4. **背景地位**
   - 2025–2026 年大模型推理从单机演进到 PD 分离 + 跨节点 NVLink 域（如 NVL72），分布式 KV Cache 的去重与全局编址成为核心战场。NVIDIA 团队用这篇工作确立了 PD 分离下“独占式统一全局缓存”的新标杆。

5. **落地相关性**
   - **高**。对于正在基于 Dynamo / Mooncake / NIXL / SGLang HiCache 搭建 PD 分离集群的 AI Infra 团队，Atrium 提出的“以 Decode 接收端作为主副本、单边拉取 + 全局独占目录”思路可直接用于重构现有分布式 KV Store，显著降低 Prefill 算力冗余。

---

#### [5]. SluiceKV: Coordinating KV Cache I/O and GPU Admission in LLM Serving
- 中文译名：SluiceKV：协调 LLM 服务中的 KV Cache 存储 I/O 与 GPU 准入控制
- 链接：https://arxiv.org/abs/2612.39579
- 作者：Zhuofan Zhao, Yang Xu, Hongli Xu, Yonghai Gong
- 单位：中国科学技术大学 (USTC)、中国科学技术大学苏州高等研究院
- 分类：Distributed, Parallel, and Cluster Computing (cs.DC)（New submission）
- 方向标签：`[AI Infra] [性能与可靠性]`
- 相关度：5/5 ⭐⭐⭐⭐⭐

1. **核心贡献**
   - 揭示了 SSD/DRAM/GPU 分级 KV Cache 系统中“高命中率掩盖低有效吞吐（Goodput）”的反直觉现象：从 SSD 读 KV 有时比 GPU 重算还慢，且预取太早进 DRAM 会在请求调度前又被挤出（用前驱逐），传统静态超时策略顾此失彼。
   - 提出控制平面 SluiceKV，内含 **Page Lifecycle Ledger（页生命周期账本）**，精确区分“传输中途超时丢弃”和“就绪后用前驱逐”两种浪费。
   - 设计 **StreamRelease** 跨张量并行（TP）Rank 协调“早停读取改用重算”的公共前缀，配合后台写分块切片机制，在 SGLang 上显著提升 TTFT 目标达标率并降低 37.4% 的磁盘读流量。

2. **原理解析**
   - 在基于本地 NVMe/SATA SSD 扩展 KV Cache（如 SGLang HiCache）时，很多人以为缓存命中率越高越好。但实际跑起来有两个暗坑：第一，I/O 拥堵时从 SSD 读 KV 耗时剧增，往往读到一半发现还不如直接上 GPU 重算更快（发生 **Transfer Discard**）；第二，如果系统把某个普通请求的 KV 辛辛苦苦从 SSD 读进 DRAM，结果因为 GPU 忙着处理高优请求导致它排不上队，这块 DRAM 页在被用上之前就被别人淘汰了（发生 **Eviction Before Use**），等于白读一趟。
   - 论文发现，当“传输丢弃”占主导时，应该果断掐断慢速读取；而当“用前驱逐”占主导时，反而应该优先把已就绪的请求塞进 GPU 用掉。SluiceKV 就像在存储 I/O 和 GPU 调度器之间加了一个“水闸控制面”：用 Page Lifecycle Ledger 实时统计这两类浪费谁占上风，只有当观察到“用前驱逐”时，才在紧急请求等待时间允许的范围内，动态提拔已就绪请求提前进入 GPU。
   - 此外，多卡 TP 并行下各个 Rank 读 SSD 进度可能不一致，SluiceKV 的 StreamRelease 会在读取威胁到 TTFT 截止时间且重算更划算时，协调所有 TP Rank 同步刹车，只保留大家共同确认已读完的最长连续前缀，剩下的直接重算；同时把后台 KV 落盘写入切成小块，避免大块写阻塞前台关键读请求。

3. **关键结论**
   - 在三个模型及不同负载（含 Mooncake 轨迹）上评估，相比 SGLang 原生 write-through 策略，在 Llama 3.1 8B + SATA SSD 场景下将平均 TTFT 目标达标率从 **91.46%** 提升至 **94.38%**。
   - 磁盘读取总量大幅下降 **37.4%**，消除了大量无效预取 I/O。
   - 代价方面，论文如实指出：由于分块写协调与相关策略，磁盘写入量以及每个请求最长 token 间隔的 P95 指标有所上升（需在具体业务中权衡读写比与 ITL 尾延迟）。
   - 开源状态：论文未给出 SluiceKV 的开源代码仓库链接（基于 SGLang v0.5.23 实现评估）。

4. **背景地位**
   - 随着长上下文和 Agent 场景推动 KV Cache 向 Host DRAM 甚至 SSD/NVMe 下沉，存储带宽与 GPU 推理调度不再是解耦的两层。SluiceKV 敏锐捕捉到了“I/O 预取—DRAM 驻留—GPU 准入”三者之间的耦合反馈环，是分级 KV 系统调度的代表性细化工作。

5. **落地相关性**
   - **高**。对于在 K8s 推理节点挂载本地 NVMe SSD 做 KV Offloading 的团队，切忌只看 Cache Hit Rate，必须监控“读超时丢弃”和“DRAM 用前淘汰”两个隐形指标，SluiceKV 的早停与写切片思想非常值得直接合入自研或 SGLang/LMCache 控制面。

---

#### [6]. Characterizing and Optimizing LLM Serving on Chiplet GPUs
- 中文译名：Chiplet 架构 GPU 上大语言模型推理服务的特征剖析与优化
- 链接：https://arxiv.org/abs/2612.39729
- 作者：Chihan Cui, Yang Zhou, Ming Liu
- 单位：威斯康星大学麦迪逊分校 (UW-Madison)、加州大学戴维斯分校 (UC Davis)
- 分类：Distributed, Parallel, and Cluster Computing (cs.DC); Hardware Architecture (cs.AR); Machine Learning (cs.LG); Operating Systems (cs.OS)（New submission）
- 方向标签：`[AI Infra] [容器与运行时] [性能与可靠性]`
- 相关度：5/5 ⭐⭐⭐⭐⭐

1. **核心贡献**
   - 首次对基于 Chiplet（芯粒）架构的现代 GPU（如 AMD Instinct MI300X）在“计算与通信并发”的 LLM 推理场景下进行系统性性能剖析，定位出四大硬件架构根因。
   - 提出三条面向 Chiplet GPU 的推理系统设计准则：按物理数据通路选择传输后端、硬件感知的队列放置与同步管理、基于物理资源边界的拓扑感知放置与 Die 级隔离。
   - 在 vLLM 上构建 Chiplet 感知的 PD 分离推理原型系统，在 8 卡 MI300X 服务器上覆盖 30B–671B 模型，最高实现 **5.08×** 吞吐提升与 **16.3×** 尾延迟降低，并彻底消除了张量并行（TP）下的运行时崩溃。

2. **原理解析**
   - 过去的 GPU（如 A100/H100 的部分配置或传统单晶圆设计）内部相对均质，而如今为了堆算力和 HBM 容量，GPU 越来越多采用 Chiplet 多芯粒拼接（例如 MI300X 单卡内有多个计算 XCD 和 I/O AID）。作者发现，传统推理框架（如 vLLM）把一整张 GPU 当成一个黑盒“平地”，导致并发跑计算和 KV 通信时频繁出现诡异的性能抖动甚至崩溃。
   - 论文揪出了四个罪魁祸首：① **跨 Die 同步开销**（不同芯粒之间同步拖慢流水线）；② **共享 I/O 竞争**（算子与通信争抢同一片 I/O Die 通道）；③ **物理链路非对称**（不同 XCD 到网卡/NVLink/xGMI 链路的跳数和带宽其实不等价）；④ **Die 级隔离不足**（多个流或并发任务在芯粒间互相干扰）。
   - 优化方法就像给 K8s 节点做 NUMA 绑核和拓扑感知调度一样，把调度粒度下沉到 GPU 内部的 Chiplet 级：按物理路径挑选最高效的传输机制（如结合 RoCE/RDMA 与 GPU 内部路径）、精准控制硬件队列放置与同步粒度避免小 kernel 阻塞、并将 Prefill/Decode 实例或通信任务按物理 Die 边界进行拓扑隔离部署。

3. **关键结论**
   - 在 8×MI300X 服务器上对 4 个不同规模模型（30B 至 671B 参数，如 DeepSeek 等超大 MoE）进行 PD 分离服务评估：
   - 相比共置（Colocated）服务基线，原型系统取得最高 **5.08×** 的吞吐量提升以及 **16.3×** 的尾延迟下降。
   - 成功消除了此前在 MI300X 上运行高并发张量并行（TP）服务时观测到的运行时崩溃（runtime crashes）问题，显著提升线上稳定性。
   - 开源状态：论文未给出自身优化代码的开源仓库链接（基于 vLLM 及 ROCm/MoRI 等生态构建）。

4. **背景地位**
   - 随着 AMD MI300X/MI350 以及未来多 Die GPU 成为主流算力底座，只关注“卡间（Inter-GPU）”拓扑的传统 MLSys 优化已经不够用，必须下探到“卡内芯粒间（Intra-GPU Chiplet）”的 NUMA-like 隔离与调度。本文是该方向极具代表性的系统实证工作。

5. **落地相关性**
   - **高**。对于正在推进异构 GPU（尤其是 AMD MI300X 或多 Die 国产加速卡）集群接入 K8s Device Plugin / DRA 并部署 vLLM PD 分离服务的团队，文中的 Die 级隔离与队列/通信路径绑核思想对解决“理论算力高但线上 P99 崩盘”问题有直接指导价值。

---

#### [7]. Understanding and Preventing KV Capacity Driven Metastability in Agentic LLM Serving
- 中文译名：理解并防范 Agentic LLM 服务中由 KV 容量驱动的亚稳态崩溃
- 链接：https://arxiv.org/abs/2612.38927
- 作者：Euijun Chung, Jae Hyung Ju, Junhyeok Park, Moinuddin Qureshi, Hyesoon Kim
- 单位：佐治亚理工学院 (Georgia Institute of Technology)
- 分类：Distributed, Parallel, and Cluster Computing (cs.DC); Machine Learning (cs.LG)（New submission）
- 方向标签：`[AI Infra] [性能与可靠性] [编排与调度]`
- 相关度：5/5 ⭐⭐⭐⭐⭐

1. **核心贡献**
   - 建构了解析性能模型，证明在非 Agent 服务中活跃 KV Cache 需求也随请求负载呈**超线性（superlinear）**增长——即使表面显存占用率还很低，服务器其实早已逼近容量悬崖。
   - 首次系统性刻画 Agentic 多轮服务中的 **KV 容量驱动亚稳态崩溃（Metastability）**：短暂的流量突发会把服务器推过 KV 容量的临界点，触发“Prefix KV 被淘汰 → 后续轮次被迫重算 → 计算耗时拉长导致在途请求堆积 → 进一步挤出更多 Prefix KV”的恶性正反馈，即使突发流量早已过去，系统仍会永久卡死在崩溃态。
   - 提出主动准入控制框架 **RampMeter**，根据已打开会话的预期 KV 需求动态管控新会话准入，在两条生产 Agent 轨迹上彻底消除亚稳态崩溃，使近 **90%** 的调用恢复至 SLO 达标状态。

2. **原理解析**
   - 很多做 K8s 自动扩缩容（HPA/VPA）的工程师看 GPU 监控有个习惯：只要显存利用率只有 60%，就觉得还能再塞点流量。但本文的理论公式狠狠打了脸：因为并发变大后单步解码变慢、请求在 GPU 里驻留时间变长（Little's Law），**活跃 KV 需求 ≈ 到达率 × 驻留时间**，两者相乘导致 KV 需求随 QPS 超线性暴涨（文中图例显示请求率仅增加 38%，KV 需求就暴涨 2.8 倍）。
   - 更可怕的是 Agent 场景。普通请求队列积压了，只要流量回落就能慢慢消化恢复；但 Agent 是多轮复用的，一旦一次短时流量毛刺把老会话的 Prefix KV 挤出了缓存，等下一轮工具调用回来时，引擎发现前缀没了只能从头 Prefill 重算，这瞬间吃光算力和显存，又把其他会话的前缀挤掉……于是系统掉进了一个“死循环亚稳态”，哪怕流量降回正常水平也再也爬不出来。
   - RampMeter 的做法就像高速公路入口的“匝道信号灯”：不再等显存满了再报错，而是对已经开启但尚未结束的 Agent 会话预估其未来几轮还会膨胀的 KV 需求量，一旦预测加上新会话会击穿安全水线，就暂时把新会话挡在闸口外排队，优先保住车流里的老会话顺畅跑完并释放 KV。

3. **关键结论**
   - 在两条真实生产 Agentic 负载轨迹上的评估表明，不加防护的引擎在遭遇突发流量后会陷入长期吞吐暴跌与 SLO 全面违约。
   - 部署 RampMeter 准入控制后，成功阻断了“缓存淘汰—重算”正反馈环，彻底消除了亚稳态崩溃，使几乎 **90%** 的请求调用重新满足延迟 SLO。
   - 开源状态：论文未给出 RampMeter 的开源代码仓库链接。

4. **背景地位**
   - “亚稳态故障（Metastable Failure）”是经典分布式系统（如数据库连接池、微服务重试风暴）的噩梦，如今正式在 Agentic LLM 推理系统上以“KV Cache 淘汰—重算”的新面貌重演。本文与下文第 8 篇同日独立呼应，把这一问题推到了 AI Infra 稳定性研究的核心位置。

5. **落地相关性**
   - **极高**。对 AI Gateway / 推理路由层（如 K8s Gateway API Inference Extension / Envoy AI Gateway）和 KEDA 弹性伸缩策略极为关键：千万不要只按“当前显存使用率”放行流量或扩容，必须在网关/调度层引入**会话级在途 KV 预算准入控制**，并结合会话亲和性（Session Affinity）保护前缀缓存。

---

#### [8]. Short Prompts, Still Trapped: A Metastable Prefix-Cache Failure in vLLM
- 中文译名：短提示词同样深陷泥潭：vLLM 中的亚稳态前缀缓存失效实证研究
- 链接：https://arxiv.org/abs/2612.37815
- 作者：Nurmukhammed Kalmamatov, Munara Tolubaeva
- 单位：Salymbekov University（吉尔吉斯斯坦）
- 分类：Distributed, Parallel, and Cluster Computing (cs.DC); Performance (cs.PF)（New submission）
- 方向标签：`[AI Infra] [性能与可靠性]`
- 相关度：4/5 ⭐⭐⭐⭐☆

1. **核心贡献**
   - 打破了“Prefix Cache 亚稳态崩溃只在超长上下文（>10k tokens）或极高过载（>1.25×）下才会发生”的固有认知，在 **2k–4k 短 Prompt**、仅 **1.11×** 无缓存服务能力的负载下复现了该致命故障。
   - 在 vLLM 0.32.0 + Qwen3-4B 上开展严格对照实验，观测到仅 3 分钟的无关突发流量就能使引擎在长达 75 分钟内持续丢失缓存且积压不断增长，TTFT 中位数从 **0.1 秒**暴涨至约 **3 分钟**。
   - 揭露了一个极其重要的压测方法论陷阱：**闭环（Closed-loop）Agent 压测**（等上一轮回复后再发下一轮）100% 复现崩溃，而**开环定时发包**（不等待回复按固定时间表发下一轮）0% 复现——提醒业界压测必须真实模拟 Agent 交互依赖。

2. **原理解析**
   - 这篇论文和第 7 篇是绝佳的“实验复现与实证补充”。此前少量预印本报告过 >10k 长文本下的 Prefix Cache 崩溃，很多人觉得自己业务 Prompt 只有两三千 token、平时负载也不高，应该安全。
   - 作者在单卡 RTX 3090 + vLLM 0.32.0 上做了一组非常严谨的对照实验：先筛出 4 个平顺、完全不产生积压的请求调度表；然后只在中间插进短短 **3 分钟**的无关请求突发（把原会话的前缀缓存挤掉）。结果突发一结束，原本能轻松跑完的稳态负载再也跑不动了——4 次实验中有 4 次彻底失去缓存、请求队列越积越长，一直观测了 **75 分钟**都没有自愈！直到把负载砍半跑上 40–50 分钟清光积压、缓存重建之后，系统才恢复正常。
   - 更值得工程师警惕的是他们对“发压方式”的对比：真实 Agent 必须等上一轮 LLM 吐完结果，才会带着工具输出发下一轮请求；如果压测脚本写成“不管上一轮完没完，每隔几秒定时发一次”，系统居然一次都没有崩溃（0/5 vs 5/5）。因为闭环等待会把延迟放大直接传导为并发和缓存过期压力。

3. **关键结论**
   - 2k–4k 短 Prompt、1.11× 无缓存基线负载下，3 分钟突发即可引发持续超过 75 分钟的亚稳态崩溃，TTFT 中位数从 **0.1 s** 恶化至约 **3 分钟**；降载 50% 需 **40–50 分钟**方能恢复。
   - 闭环等待回复模式下 **5/5** 持续失效，而开环定时发送模式下 **0/5** 失效（尽管作者谨慎指出尚不确定其中有多少来自重叠并发效应本身）。
   - 实验覆盖范围限定于单模型（Qwen3-4B）、单 GPU 与合成对话，但已足以证明 Agent 负载压测必须包含突发干扰、采用闭环等待并在突发结束后长时观测。
   - 开源状态：已公开代码仓库（https://github.com/chalshik/aftershock ）与数据集（https://doi.org/10.5281/zenodo.24478010 ）。

4. **背景地位**
   - 与 RampMeter 形成“理论+机制 vs 严密可复现基准测试”的黄金组合，同时指出了当前大量 LLM Benchmark 工具在模拟 Agent 多轮会话时“开环发压失真”的共性缺陷。

5. **落地相关性**
   - **高**。做推理压测与 SLA 验收的同学可以直接把作者开源的 `aftershock` 脚本拿来检验自家 vLLM/SGLang 线上配置：务必加一段 3 分钟突发流量 + 闭环多轮交互，并在压测峰值结束后继续观察半小时以上，看看集群有没有“掉进坑里爬不出来”。

---

#### [9]. Asynchronous RL Done Right: Balance the Nodes Before Bounding Staleness
- 中文译名：正确打开异步强化学习：先平衡节点配比，再限制权重陈旧度
- 链接：https://arxiv.org/abs/2612.39594
- 作者：Kazuki Fujii, Hayate Iso, Yueying Li, Pavani Majety, Pantea Zardoshti, ..., Bita Darvish Rouhani 等
- 单位：NVIDIA【工业界】（论文首页标注版权为 NVIDIA，未单独列出各作者具体单位）
- 分类：Machine Learning (cs.LG); Distributed, Parallel, and Cluster Computing (cs.DC)（Cross submission）
- 方向标签：`[AI Infra] [编排与调度]`
- 相关度：4/5 ⭐⭐⭐⭐☆

1. **核心贡献**
   - 针对 LLM 后训练（Reasoning RL 与 Agentic RL）中“训练节点与推理采样（Rollout）节点物理分离”的异步强化学习（Async RL）系统，指出现有调优过度迷信最大权重陈旧度上限 $W_{\max}$，却忽视了最根本的资源瓶颈：**`train:rollout` 节点数量配比**。
   - 基于稳态排队论建立解析模型，刻画节点配比如何决定系统处于 **Train-bound（训练受限）** 还是 **Rollout-bound（采样受限）** 区间，并直接决定单步耗时与数据陈旧度（staleness）。
   - 跨越 59 次推理 RL（Qwen3-4B、Qwen3-30B-A3B）及多轮 Agentic RL 实验验证：优先平衡节点配比相比 Train-bound 分配可提升吞吐 **1.80–2.15×**、缩短 300 步墙钟时间 **1.70–2.11×**、加速达到目标 AIME 精度 **1.47–2.24×**，且避免训练崩溃。

2. **原理解析**
   - 在大规模 RL 后训练集群里，为了不让 GPU 互相干等，大家常把机器拆成两拨：一组专门跑 vLLM/SGLang 生成轨迹（Rollout 节点），另一组专门跑 Megatron/FSDP 做梯度更新（Train 节点）。但这样就会出现“模型权重已经更新了 10 步，Rollout 才把旧权重生成的样本交上来”的陈旧度（Staleness）问题，陈旧度太高训练直接发散崩掉。
   - 过去大家调参的习惯是死卡阈值 $W_{\max}$（超过多少步的样本就扔掉）。但论文用排队论一算发现这完全搞反了因果：如果你的节点配比（例如 1 台训练配 7 台采样）是 **Train-bound**（采样狂产、训练吃不消），那样本全堵在缓冲区里发霉，陈旧度必然飙升，此时把 $W_{\max}$ 调小只会白白丢弃大量刚算好的采样数据（浪费算力），把 $W_{\max}$ 放宽又会让训练在陈旧度 >15 时彻底崩溃！
   - 正确的做法是先调整集群的 `train:rollout` 节点配比（例如从 1:7 调到接近平衡的 2:6），让系统略微落在 **Rollout-bound** 一侧的平衡点附近，此时数据生产和消费几乎同步，自然陈旧度只有 2–3，$W_{\max}$ 只需要作为兜底安全阀即可。

3. **关键结论**
   - 在 8 节点 GB300 集群上，将 Qwen3-4B 的 `train:rollout` 配比从 1:7 优化到 2:6 后，稳态更新吞吐提升 **1.80–2.15×**，300 步耗时减少 **1.70–2.11×**，达到目标 AIME 精度提速 **1.47–2.24×**。
   - 全部 59 组实验里出现的 **8 次训练崩溃全部发生在陈旧度 >15 的 Train-bound 配置中**；样本级（sample-level）损失比 token 级损失能容忍更高的陈旧度；用早期步数均值归一化的 train-rollout 对数概率差异，能在训练奖励下滑前预警所有 8 次崩溃。
   - 多轮 Agentic RL（SWE 任务、16 节点 GB200）呈现相同的排队与瓶颈规律，更高的并发在途数会推高空缓冲区陈旧度。
   - 开源状态：论文未给出自身实现代码仓库（文中引用了 NeMo-RL 与 slime 等框架）。

4. **背景地位**
   - 随着 OpenAI o1/DeepSeek-R1 式长推理 RL 和 Agentic RL 成为训练重心，分离式异步 RL 集群的资源编排是当前 AI Infra 最迫切的调度课题。本文用清晰的排队论给训练平台工程师提供了可直接套用的节点配比公式与准则。

5. **落地相关性**
   - **高**。如果团队正在 K8s（Kueue / Volcano / Ray）上编排分离式 Post-training 作业，切忌静态拍脑袋分节点，应依据本文排队关系动态计算或自动扩缩容调整 `Train:Rollout` 节点比例，并把 `log-prob mismatch` 接入训练可观测性告警。

---

#### [10]. PeakShift: Proactive Peak-Shaving Scheduling for Concurrent LLM Agents
- 中文译名：PeakShift：面向高并发 LLM 智能体的主动削峰调度框架
- 链接：https://arxiv.org/abs/2612.38940
- 作者：Zeyu Zhu, Yi Sun, Jun Xia, Ceyu Xu, Yuan Xie
- 单位：香港科技大学 (HKUST)
- 分类：Multiagent Systems (cs.MA)（cs/new 关键词补录）
- 方向标签：`[编排与调度] [AI Infra] [容器与运行时]`
- 相关度：4/5 ⭐⭐⭐⭐☆

1. **核心贡献**
   - 指出单台宿主机并发运行数百个 LLM Agent（用于大规模评测或 Agent RL）时，Agent 调用沙箱工具产生的内存突发极易发生**峰值叠加**，触发 OOM 或迫使宿主机预留过量内存限制并发。
   - 揭示调度决策与真实内存需求之间的“时间错配”问题：事后被动挂起工具为时已晚，静态长时间预留又徒增延迟。
   - 提出主动削峰调度器 **PeakShift**：用轻量级模型预测工具执行的峰值内存分布，配合运行时观测反馈执行**弹性内存预留与准入控制**，平均降低峰值内存 **24.6%**，固定内存预算下无 OOM 并发容量提升最高达 **82.4%**（P90 延迟仅增加 **3.3%**）。

2. **原理解析**
   - 当你在单台大内存服务器上跑几百个 Coding/Browser Agent 沙箱时，每个 Agent 的内存曲线都不是一条直线，而是“等待 LLM 时很平缓，一调用编译、跑单测、浏览器渲染工具就猛然窜出一个尖峰”。
   - 这就像早高峰大家同时打开水龙头，如果几百个 Agent 的工具执行刚好撞在同一个几秒钟窗口里，总内存瞬间冲破宿主机上限触发 Linux OOMKiller 集体阵亡；可如果按每个容器的极端峰值去写 K8s `resources.requests.memory`，一台 512GB 的机器可能只能放几十个 Pod，平时内存利用率低得可怜。
   - PeakShift 的思路是给宿主机装一个“错峰调度员”：在工具真正启动分配大块内存之前，先用轻量预测模型估算这次工具调用大概率会吃多少内存尖峰；如果发现接下来几秒各容器的预测尖峰要叠在一起，就通过准入控制把部分非紧急工具稍稍错开启动（削峰填谷），并在运行中根据实际内存水位动态修正弹性预留额度，避免过度保守拖慢响应。

3. **关键结论**
   - 在基于 Qwen3-30B 与 DeepSeek-V4.1-flash 驱动的 LLM Agent 并发负载测试中，相比无调度执行，PeakShift 平均降低了 **24.6%** 的峰值主机内存消耗。
   - 引入的额外延迟极低：平均 P90 延迟开销仅为 **3.3%**。
   - 在固定物理内存预算下，节点能够稳定承载、不发生 OOM 的并发 Agent 数量最高提升 **82.4%**。
   - 开源状态：论文未给出 PeakShift 自身的代码仓库链接（文中有提及 OpenSandbox 作为相关背景）。

4. **背景地位**
   - 传统 K8s 超卖与垂直伸缩（VPA）响应周期在分钟级，根本追不上 Agent 工具秒级甚至亚秒级的内存尖刺。PeakShift 把“预测驱动的主动错峰准入”引入单机多 Agent 沙箱调度，恰好补齐了容器运行时微突发内存管理的短板。

5. **落地相关性**
   - **高**。与第 2 篇（阿里云 ROCK）高度互补：做 Agent Sandbox 节点混部或高密度部署的工程师，可在节点代理/工具执行网关层引入轻量内存预测与错峰准入，在不增加物理内存成本的前提下把单机并发密度提高近一倍。

---

#### [11]. Software-Defined Temporal Super-Resolution of GPU Power Sensing for LLM Inference
- 中文译名：面向 LLM 推理的软件定义 GPU 功耗感知时间超分辨率重建
- 链接：https://arxiv.org/abs/2612.38030
- 作者：Anastasios Sidiropoulos, Gonçalo Ferreira, Sangeeth Kochanthara, Bram Veenboer, Shashikant Ilager
- 单位：阿姆斯特丹大学 (University of Amsterdam)、荷兰射电天文研究所 (ASTRON)【知名实验室】
- 分类：Distributed, Parallel, and Cluster Computing (cs.DC); Hardware Architecture (cs.AR); Performance (cs.PF)（New submission）
- 方向标签：`[AI Infra] [性能与可靠性]`
- 相关度：4/5 ⭐⭐⭐⭐☆

1. **核心贡献**
   - 解决了生产集群无法大规模部署昂贵外部千赫兹功耗采集硬件、而内置 NVML 仅能提供 **1 Hz** 低频滑动平均功耗从而丢失 LLM 推理毫秒级剧烈功耗波动的痛点。
   - 提出软件定义时间超分辨率方法：将 1 Hz NVML 遥测读数与 **vLLM 请求级运行日志**融合，利用轻量级多层感知机（MLP）在运行时实时重建高达 **20 Hz** 的细粒度 GPU 功耗曲线。
   - 在突发 vLLM 负载上使功耗估计误差降低 **71%**（MAE 从 13.79 W 降至 4.05 W），单请求能耗归因误差降低 **89%**（从 14.3% 降至 1.55%），并显著提升基于 DVFS 的功耗封顶控制器的违规检测能力。

2. **原理解析**
   - 做数据中心供电规划或 GPU 碳/能耗计费时，大家常依赖 `nvidia-smi` / DCGM Exporter 底层的 NVML 接口。但 NVML 采样大约每秒才更新一次（1 Hz），还是带窗口平均的；而跑 LLM 推理时，GPU 在算力密集的 Prefill 和访存密集的 Decode 之间毫秒级快速切换，功耗就像心电图一样剧烈跳变。只看 1 Hz 的平均值，就像每分钟拍一张高速公路照片，根本看不清瞬间违章超速和具体哪辆车耗了多少油。
   - 本文的想法很巧妙：既然买外接硬件传感器插在每台服务器电源线上既贵又没法在多租户机房推广，不如在实验室里先用外接高频传感器抓一批真实数据当“老师”，训练一个极轻量的 MLP 模型；到了线上生产环境，不需要任何硬件传感器，只把粗粒度的 1 Hz NVML 数据和 vLLM 自己本来就会打印的请求级元数据（当前批次几个 Prefill、几个 Decode、多少 token）拼在一起喂给 MLP，就能像给低清图片做 AI 超分辨率一样，把 1 Hz 的模糊功耗“脑补”还原成 20 Hz 的清晰曲线。

3. **关键结论**
   - 在突发式 vLLM 推理负载下，软件超分辨率将功耗估算平均绝对误差（MAE）从原始 NVML 的 **13.79 W** 降至 **4.05 W**（误差降低 **71%**）。
   - 单请求维度的能耗归因误差（per-request energy attribution）降低 **89%**，从 **14.3%** 降至 **1.55%**。
   - 在闭环 DVFS GPU 功耗封顶（Power Capping）回放控制中，超分辨率估算检出了 **64%** 的功耗越限违规，而原始 NVML 仅能检出 **42%**。
   - 开源状态：已公开代码及采集的高频 GPU 功耗数据集（https://github.com/Large-scale-Sustainable-Computing-LSC/gpu-power-superres ）。

4. **背景地位**
   - 随着万卡集群逼近数据中心供电配额上限，毫秒级功耗尖峰引起的电网波动与多租户精细化能耗分摊（FinOps/GreenAI）越来越重要。本文给出了纯软件、零硬件改造成本的高频观测方案。

5. **落地相关性**
   - **中高**。对于负责 K8s GPU 集群可观测性（DCGM + Prometheus）和机房功率封顶调度的团队，该方案无需改动节点硬件，代码和数据均已开源，可低成本集成进现有的推理指标采集 Sidecar 或节点 DaemonSet 中。

---

#### [12]. AgentBridged Sandbox: Multi-Agent Isolation for Secure AI Workflows
- 中文译名：AgentBridged Sandbox：面向安全 AI 工作流的多智能体隔离沙箱架构
- 链接：https://arxiv.org/abs/2612.38059
- 作者：Leo de Castro, Yue Guo, Harish Karthikeyan, Antigoni Polychroniadou, Sumitra Ganesh
- 单位：JPMorgan AI Research (JPMorgan Chase & Co)【工业界】
- 分类：Cryptography and Security (cs.CR); Artificial Intelligence (cs.AI)（cs/new 关键词补录）
- 方向标签：`[容器与运行时] [AI Infra]`
- 相关度：3/5 ⭐⭐⭐☆☆

1. **核心贡献**
   - 指出传统单容器隔离虽然限制了 Agent 的运行边界，但无法阻止拥有合法凭证与外网权限的 Agent 在被提示注入后将机密文件泄露给外部服务或受污染的 MCP Server。
   - 提出并实现 **AgentBridged Sandbox** 多智能体隔离架构，通过内核级强隔离将任务拆分为“无外网权限的私有 Agent（Private Agent）”与“无权碰机密数据的公有 Agent（Public Agent）”。
   - 严格限定跨智能体通信只能经由经过筛选的结构化模板（screened structured templates）与受控桥接通道传输，从架构上阻断多 Agent 协同场景下的隐蔽数据外泄。

2. **原理解析**
   - 在金融等强合规场景下，仅仅把一个 Agent 丢进 Docker 或 gVisor 容器里是不够的——因为只要业务需要它“既读本地机密报表，又连外网查资料或调外部 MCP 工具”，容器再安全也拦不住它通过合法的网络出口把机密数据发出去（即“合法权限的滥用”）。
   - AgentBridged Sandbox 借鉴了安全领域经典的“数据/控制分离”双区思想，与近期单 Agent 沙箱（如文中对比的 NVIDIA OpenShell 和 Anthropic sandbox-runtime）形成互补：它把一个原本全能的容器拆成两个内核强隔离的沙箱——**私有沙箱**里放着机密文件和内部凭证，但网络被内核彻底掐断（连外部 LLM、MCP、互联网全都不通）；**公有沙箱**连着外网和各种 MCP Server，但两手空空看不到任何内部文件。
   - 两者之间架了一座“安检桥”，只能传递经过严格格式校验和内容过滤的结构化模板消息，把自由文本泄密的口子彻底焊死。

3. **关键结论**
   - 明确了单 Agent 沙箱（如 NVIDIA OpenShell）与多 Agent 隔离架构的边界：单点沙箱无法约束“可访问敏感数据 + 需外部交互”的复合工作流或多智能体间的信息流转风险。
   - 描述并验证了基于 Linux 内核强制隔离构建的双域桥接安全边界原型及其评估结果（具体测试指标见原文，摘要未列出量化百分比）。
   - 开源状态：论文未给出 AgentBridged Sandbox 自身的开源代码链接。

4. **背景地位**
   - 由摩根大通 AI Research 团队发表，代表了金融级企业落地 Agent + MCP 生态时对“零信任沙箱”的真实合规诉求——即从“单容器防逃逸”走向“多容器最小权限拓扑与信息流控制”。

5. **落地相关性**
   - **中高**。如果你的团队正在用 K8s Pod 部署企业级 AI Agent 并接入外部 MCP Server，非常推荐参考这种“无网私有 Pod + 有网无密公有 Pod + 结构化代理网关”的双容器/双 Pod 拓扑模式来过安全合规审计。

---

### 其他论文（相关度 ≤2）

#### 相关度 2 分（系统/硬件/AI Infra 边缘或理论相关，16 篇）
1. **[2612.39128]** *HBFound: Rebuilding the Foundations of HBF for Next-Generation AI Infrastructure*（[arXiv](https://arxiv.org/abs/2612.39128) | cs.AR）：香港科技大学与北京大学提出面向高带宽闪存（HBF）的跨层协同设计（硅基校验模拟器 HSim + LLM 块局部性布局 + DALS 调度），针对 vLLM/SGLang 权重与 KV 缓存最高提升 HBF 带宽 2.72×。
2. **[2612.38243]** *DynAI: Coupled Dynamic Behavior Synthesis for Frontier LLM System Simulation*（[arXiv](https://arxiv.org/abs/2612.38243) | cs.AR; cs.DC; cs.PF）：复旦大学提出针对 MoE 路由、Prefix KV 复用、动态稀疏注意力与投机解码四重耦合动态行为的 LLM 集群仿真器，将 671B MoE EP P99 步延迟误差从 -44.2% 降至 -2.3%（已开源）。
3. **[2612.38895]** *Securing Agentic AI with OS-Level Intent-Driven Capabilities*（[arXiv](https://arxiv.org/abs/2612.38895) | cs.AI; cs.OS）：与第 1 篇 SBox 同团队（INESC-ID 与 Oracle Labs）的愿景论文，探讨在操作系统边界依据用户 Prompt 动态派生任务级“意图驱动权限能力（Intent-Driven Capabilities）”以防御间接提示注入。
4. **[2612.38019]** *Crumple: Compact Radix Page Tables for Fast Address Translation*（[arXiv](https://arxiv.org/abs/2612.38019) | cs.OS; cs.AR）：在 Linux 中通过软硬件协同压缩页表项（PTE 缩小 4×）加速 TB 级大内存地址转换，页表遍历提速 1.58×、整体执行提速 1.17×、用户态页表内存降 74.8%。
5. **[2612.39618]** *Dusa: A Residency-Driven File System for CXL-SSDs*（[arXiv](https://arxiv.org/abs/2612.39618) | cs.OS）：针对 CXL-SSD（如三星 CMM-H）设计以“驻留性”而非顺序性驱动写放置的文件系统 Dusa 与软件驻留管理器 Fidi，Filebench 几何平均提速 2.6×、同步追加延迟降 66–95%。
6. **[2612.39491]** *TensorBridge: Bridging Microscaled FP4 Weights to FP8 Tensor Cores for LLM Serving*（[arXiv](https://arxiv.org/abs/2612.39491) | cs.DC）：HKUST-GZ 提出在 Hopper GPU 上用 CUDA Core 移位加法近似实现寄存器级 NVFP4→FP8 转换直接喂给 WGMMA，比 vLLM CUTLASS W4A8 快 1.15×（已开源）。
7. **[2612.38217]** *Self-Sampling Guess-Verify-Refine: Fast and Exact Top-K Selection for Long-Context Sparse Attention across GPU Generations*（[arXiv](https://arxiv.org/abs/2612.38217) | cs.DC; cs.PF）：提出无状态自采样 GVR 算子加速长上下文稀疏注意力精确 Top-K 选择，在 H100/B200/GB300/Rubin 上比 radix 快 4.98–6.10×，提升 TensorRT-LLM/SGLang 生成速度。
8. **[2612.38796]** *Locating the Errors That Matter in a Quantized KV Cache*（[arXiv](https://arxiv.org/abs/2612.38796) | cs.DC）：发现量化 KV Cache 中第 0 层 Key 误差起决定性作用，并在 vLLM 中实现 KeepL0 保护第一层 Key，保留 98.25% FP8 容量同时大幅挽回数学推理精度。
9. **[2612.38223]** *Codelets: One Source for Device-Side Asynchronous Execution and Synchronous Fallback*（[arXiv](https://arxiv.org/abs/2612.38223) | cs.AR; cs.DC）：扩展类 CUDA C/C++ 模型，引入设备端异步 `__codelet__` 函数与依赖图调度，减少主机侧驱动细粒度异步任务的开销。
10. **[2612.38926]** *Profiling Batch-1 Serving for a Frozen 552B Sparse MoE: Bandwidth Walls, Routed-Expert Orthogonality, and Geometry-Aware Approximations*（[arXiv](https://arxiv.org/abs/2612.38926) | cs.LG; cs.DC; cs.PF）：对 552B 稀疏 MoE Batch-1 冷提示词推理进行严苛尾延迟（p05）剖析，揭示内存带宽墙与批处理外部查表优化。
11. **[2612.39325]** *Making Heterogeneity Count: Agentic Design-Space Exploration for AI and HPC Systems*（[arXiv](https://arxiv.org/abs/2612.39325) | cs.AR; cs.AI; cs.DC）：构建约束感知的异构 AI-HPC 分析评估器，指出简化模型会高估异构集群收益（如 GPU Prefill + Wafer-Scale Decode 在完整约束下仅提升 1–4%）。
12. **[2612.38332]** *Chunk Granularity and Load Tradeoffs for AllReduce on Even Square Tori*（[arXiv](https://arxiv.org/abs/2612.38332) | cs.DC）：针对偶数边长二维 Torus 拓扑上的 AllReduce 集合通信，从理论上研究分块粒度与链路负载均衡的权衡及最优调度。
13. **[2612.38027]** *RushHour: A Recovery Framework and Correctness Benchmark for LLM-Based Repair of HPC Workflows*（[arXiv](https://arxiv.org/abs/2612.38027) | cs.DC; cs.AI）：提出覆盖 Dask、Parsl、Ray 的工作流故障基准 WFB 及策略校验修复框架 RushHour，防止 Agent 修复工作流时违背资源配额或实验原意。
14. **[2612.38490]** *Heart Skips a Beat: Unified Cost-Adaptive Profiling*（[arXiv](https://arxiv.org/abs/2612.38490) | cs.DC）：扩展 PEAK 工具，结合全局性能剖析预算、速率感知目标排序与自适应心跳步调，将 2048 节点 HPC 应用插桩开销压至 5.8%（对比 TAU 的 21.3%）。
15. **[2612.38436]** *Agentic Performance Analysis of Heterogeneous and Large-Scale Parallel Applications*（[arXiv](https://arxiv.org/abs/2612.38436) | cs.DC; cs.AI; cs.PF）：让 AI Agent 通过封装语义的 `hpcanalysis` 接口查询 HPCToolkit 性能数据库（如 Frontier 3.5 TB 轨迹），多找回 20% 关键性能瓶颈。
16. **[2612.39342]** *Evaluating Energy and Performance on a MareNostrum Partition Based on NVIDIA Grace*（[arXiv](https://arxiv.org/abs/2612.39342) | cs.DC; cs.AR; cs.PF）：在 MareNostrum 5 上对比 NVIDIA Grace CPU 与 Intel Sapphire Rapids 的能效与扩展性，发现 Grace 内存带宽达 2.2×、低节点数省电更快，但 32 节点通信扩展性劣于 x86。

#### 相关度 1 分（跨领域/纯算法/偏应用方向，28 篇）
17. **[2612.37848]** *FedSim: Topology-Aware Simulation of Geo-Distributed Federated Learning*（[arXiv](https://arxiv.org/abs/2612.37848) | cs.DC; cs.LG）：跨地域联邦学习离散事件仿真器与陈旧度加权实验。
18. **[2612.38911]** *Runtime and Power Prediction for OpenFOAM on New AMD EPYC Processors with Gaussian Process Surrogates*（[arXiv](https://arxiv.org/abs/2612.38911) | cs.DC; cs.PF）：用高斯过程代理模型预测 CFD 软件 OpenFOAM 在 AMD EPYC 集群上的运行时间与功耗。
19. **[2606.29223]** *DEX: Parallel Depth Exploration for Speculative Decoding*（[arXiv](https://arxiv.org/abs/2606.29223) | cs.LG; cs.CL; cs.DC）：面向早退投机解码的并行深度探索算法。
20. **[2612.38215]** *What Verifiers Miss and What They Must Tolerate in Sharded LLM Inference*（[arXiv](https://arxiv.org/abs/2612.38215) | cs.CR; cs.DC; cs.LG）：去中心化流水线分片推理中不可信节点的激活值验证与浮点精度审计协议 Seam。
21. **[2612.38697]** *Orchestration Is Not Enough: Rethinking Energy-Efficient Compute for RAN*（[arXiv](https://arxiv.org/abs/2612.38697) | cs.NI; cs.DC）：分析 O-RAN 虚拟化基站能效问题，指出仅靠编排不足以消除通用 CPU/GPU 与基带负载的错配。
22. **[2612.38937]** *Beyond Fixed Budgets: Efficient KV Cache Eviction via Adaptive Top-p (ATP)*（[arXiv](https://arxiv.org/abs/2612.38937) | cs.CL）：免训练的逐层自适应 Top-p KV Cache 算法级压缩/淘汰策略。
23. **[2612.39428]** *ASAP: A Fused Computation-Communication Collective for Irregular Distributed-Memory Computations*（[arXiv](https://arxiv.org/abs/2612.39428) | cs.DC）：面向万亿边图计算与基因 k-mer 计数等不规则分布内存应用的融合计算通信原语。
24. **[2612.37945]** *GenZ: Universal Compression of FASTA, FASTQ, and FASTR representations*（[arXiv](https://arxiv.org/abs/2612.37945) | cs.DC; q-bio.GN）：生物信息学基因序列无损预处理与压缩工具。
25. **[2612.38120]** *An Efficient Routing and Scheduling Framework for Asynchronous Traffic Shaping in TSN*（[arXiv](https://arxiv.org/abs/2612.38120) | cs.DC）：工业时间敏感网络（TSN）中的异步流量整形路由与队列调度算法。
26. **[2612.39019]** *Loosely Coupled Quantum-HPC Hybrid Computing on the Miyabi Supercomputer: Experience with SQC and Prefect*（[arXiv](https://arxiv.org/abs/2612.39019) | cs.DC; cs.ET）：日本 Miyabi 超算与量子计算机松耦合混合计算平台实践经验报告。
27. **[2612.37762]** *Federated Digital Twin Ecosystems: A Systematic Literature Review*（[arXiv](https://arxiv.org/abs/2612.37762) | cs.SE; cs.DC; cs.ET）：联邦数字孪生生态系统综述。
28. **[2612.37849]** *OAPC: Structured Multi-Agent Coordination for Scalable Cooperative Edge Caching*（[arXiv](https://arxiv.org/abs/2612.37849) | cs.MA; cs.DC; cs.NI）：无线边缘基站协同内容缓存的多智能体策略。
29. **[2612.38191]** *LaWMTS: Non-Interactive Lattice Stake Certificates with Verifier-Chosen Thresholds*（[arXiv](https://arxiv.org/abs/2612.38191) | cs.CR; cs.DC）：基于格密码的后量子权益证明非交互式门限签名证书。
30. **[2612.38512]** *FedSALTO: Two-Sided Filtering for Label-Skewed Federated Learning Under Byzantine Attacks*（[arXiv](https://arxiv.org/abs/2612.38512) | cs.LG; cs.DC）：抗拜占庭攻击的标签偏斜联邦学习双边过滤算法。
31. **[2612.38612]** *A low-precision method for chemical kinetics of combustion simulations on GPUs*（[arXiv](https://arxiv.org/abs/2612.38612) | physics.comp-ph; cs.DC）：GPU 上基于 FP16/FP32 混合精度的燃烧化学动力学求解器。
32. **[2612.39017]** *GPU-friendly aggressive coarsening for classical algebraic multigrid*（[arXiv](https://arxiv.org/abs/2612.39017) | math.NA; cs.DC）：GPU 友好的经典代数多重网格（AMG）激进粗化算法。
33. **[2612.39348]** *100% Upcycling of PlayStation 4: A Feasibility Study*（[arXiv](https://arxiv.org/abs/2612.39348) | cs.PF）：将废旧 PS4 游戏机改造为原子力显微镜组件的可行性与碳排放研究。
34. **[2612.37979]** *Scheduling Cloud DNN Inference in Autonomous CPS*（[arXiv](https://arxiv.org/abs/2612.37979) | eess.SY; cs.LG; cs.RO）：云端协同自动驾驶机器人感知卸载触发调度策略。
35. **[2612.38432]** *A two-stage MCTS framework for multi-vibrator routing and activation-time scheduling under TD rule constraints*（[arXiv](https://arxiv.org/abs/2612.38432) | cs.LG; cs.CE）：地震勘探多可控震源车路径与激发时间调度。
36. **[2612.38480]** *SchedAgent: Towards Closing Long-Standing Open Instances in Job Shop Scheduling with LLM Agents*（[arXiv](https://arxiv.org/abs/2612.38480) | cs.AI）：用 LLM Agent 求解离散制造车间调度（JSSP）经典运筹学公开难题。
37. **[2612.38555]** *AutoSandbox: Driving Logs as Sandboxes for Efficient Reinforcement Learning of End-to-End Driving*（[arXiv](https://arxiv.org/abs/2612.38555) | cs.RO; cs.LG）：将驾驶日志编译为端到端自动驾驶闭环强化学习仿真环境。
38. **[2612.39076]** *Deterministic Nonclairvoyant Flow-Time Scheduling*（[arXiv](https://arxiv.org/abs/2612.39076) | cs.DS）：单机在线非先知流时间调度的确定性竞争比理论突破。
39. **[2612.39108]** *Balanced Supervoxel Clustering for Large-Scale Urban Meshes*（[arXiv](https://arxiv.org/abs/2612.39108) | cs.CV）：大规模城市三维网格超体素聚类视觉算法。
40. **[2612.39109]** *Learning-Guided ALNS for Guillotine Container Loading with Practical Constraints*（[arXiv](https://arxiv.org/abs/2612.39109) | cs.AI; math.OC）：三维货运集装箱（Container Loading）装箱优化问题（关键词误召回）。
41. **[2612.39148]** *Wait or Sync: The Exact Success Exponent and Capacity of Semantic Checkpoints for Agent Handoffs*（[arXiv](https://arxiv.org/abs/2612.39148) | cs.IT; cs.MA）：智能体任务交接“语义检查点”的信息论容量与成功率指数分析。
42. **[2612.39367]** *Cluster Structure Predicts and Improves Transfer Across Graphs*（[arXiv](https://arxiv.org/abs/2612.39367) | cs.LG）：图基础模型的聚类先验测试时推理方法（关键词误召回）。
43. **[2612.39425]** *$(\frac32-\varepsilon)$-Approximate Poly Scheduling is NP-Hard*（[arXiv](https://arxiv.org/abs/2612.39425) | cs.DS; cs.CC）：Polyamorous 调度问题的计算复杂性下界证明。
44. **[2612.39453]** *RayMRT: A GPU-accelerated model for city-scale pedestrian mean radiant temperature mapping*（[arXiv](https://arxiv.org/abs/2612.39453) | cs.CY）：GPU 加速的城市尺度行人平均辐射温度光线追踪模型。

---

### 今日趋势小结

1. **Agentic 负载正在倒逼“容器沙箱”与“推理引擎”同步改写架构假设**：今天同时出现阿里云 **ROCK**、**SBox**、**AgentBridged Sandbox**、**PeakShift** 以及 **Atrium**、**RampMeter**、**vLLM 亚稳态实证**七篇直指 Agentic 场景的重磅论文。对做 K8s/容器底座的工程师而言，核心变化在于：**工作负载不再是“无状态短请求”，而是“状态保活 + 秒级内存脉冲 + 大规模同步扇出 + 多轮闭环依赖”**。传统的按峰值静态预留资源会导致算力严重空转，而无防护的超卖或放任突发又会触发节点 OOM 与 KV Cache 亚稳态雪崩，必须引入“解耦保活状态、OS 页共享记账、预测削峰与会话级准入控制”。
2. **KV Cache 优化步入“全局独占编址”与“I/O-计算精细协同”深水区**：单机显存早已装不下多轮 Agent 上下文，PD 分离架构下的 **Atrium**（利用自然传输路径实现零拷贝单主副本全局缓存）和跨 SSD/DRAM 的 **SluiceKV**（识别无效预取与用前驱逐、协调 TP 提前止损重算）表明，下一阶段推理优化的关键不在单点算子，而在**把跨节点 HBM/DRAM/SSD 与 GPU 调度器纳入同一个协同控制面**。
3. **硬件异构与可观测性粒度继续下探**：从 AMD MI300X Chiplet GPU 卡内芯粒级别的隔离调度，到基于 1 Hz NVML + vLLM 日志软超分还原 20 Hz 功耗曲线，AI Infra 正在告别把单卡和宿主机当黑盒的粗放期，进入“硬件微拓扑感知 + 亚秒级软件遥测”的精细化运营阶段。
