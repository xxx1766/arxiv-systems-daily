## arXiv 系统方向日报 · 2026-12-14

### 今日概览

- **抓取范围**：`cs.DC`（46 篇）、`cs.OS`（5 篇）、`cs.PF`（3 篇）及 `cs/new` 关键词补充（20 篇），跨分类去重后共 72 篇候选（已排除 Replacements；本批次对应 arXiv 最新未刊发列表，与 12 月 11 日日报无任何重合）。
- **入选深读**：12 篇（6 篇 5 分、6 篇 4 分，涵盖 Agent 容器/微虚机与操作系统内核、Serverless 弹性调度、GPU 显存带宽与网络带宽 QoS 隔离、大模型训练检查点形式化验证、CXL 分层内存以及大规模 MoE/KV Cache 推理系统）。
- **今日必读**：
  1. **PicoVMs (Picobox)**：威斯康星大学麦迪逊分校 Arpaci-Dusseau 团队开源的确定性状态机微虚机，直接运行未修改 Linux 容器镜像，冷启动仅 1.58ms、空闲密度提升 178 倍、分支 Fork 快 314 倍。
  2. **AgentsOS**：清华、港科大与澳大等从零打造的裸金属 Rust 多智能体内核，抛弃传统进程/容器抽象，单机 643MB 即可承载 10,000 个并发 Agent。
  3. **Edro**：UIUC 与 Google 将网络拥塞控制思路引入共享 GPU 显存带宽隔离，微秒级抑制后台任务抢占，主任务严格满足 SLO 同时后台吞吐提升高达 4.3 倍。
  4. **Unison**：湖南大学与蚂蚁集团提出的弹性 LLM 服务 RDMA 带宽调度器，毫秒级抢占与回收扩缩容权重传输带宽，联合 TTFT/TPOT SLO 达标率提升 1.58–1.59 倍。
  5. **vCheck**：NYU 打造的首个经过 Lean 形式化验证的大模型异步检查点系统，发现 PyTorch `torch.async_save` 隐蔽一致性漏洞，每步都存 Checkpoint 性能损耗低于 2%。

---

### 逐篇解读

#### [1]. PicoVMs: Agent Environments as Deterministic State Machines
- 中文译名：PicoVMs：将 AI Agent 执行环境构建为确定性状态机
- 链接：https://arxiv.org/abs/2612.16603
- 作者：Shawn Wanxiang Zhong, Junxuan Liao, Xiangpeng Hao, Andrea C. Arpaci-Dusseau, Remzi H. Arpaci-Dusseau
- 单位：University of Wisconsin–Madison【知名实验室】、Deterministic Machines
- 分类：cs.DC, cs.AI, cs.OS
- 方向标签：容器与运行时 / 沙箱隔离 / AI Infra
- 相关度：⭐⭐⭐⭐⭐ (5/5)
1. **核心贡献**
   提出将 AI Agent 执行环境建模为“确定性状态机”的微虚机架构 PicoVMs，并基于此实现开源系统 Picobox（仅 8.5k 行代码），能够直接运行未修改的 Linux 容器镜像，实现毫秒级冷启动、高密度驻留与零序列化极速分支。
2. **原理解析**
   在 Kubernetes 中用 Kata Containers + Firecracker 跑编程 Agent 沙箱时，每个沙箱都要模拟一套虚拟 PCI/块/网卡设备，状态分散在宿主机守护进程、Guest 内核和镜像层中，导致“创建慢、空转占内存、做一次状态分支（Branch/Fork）还要序列化落盘”。Picobox 联合重构了 Guest 内核与 VMM：第一，采用**无设备接口（Deviceless Interface）**，把所有虚拟硬件砍掉，外部事件统一通过 Hypercall 窄边界收口；第二，所有运行态完全自包含在 Guest 内存中，配合宿主协调零页回收与内存直通容器文件系统（直接从内存共享镜像），宿主机直接调用 `fork()` 写时复制（CoW）就能瞬间分叉出平行沙箱；第三，执行全程保持确定性，只需记录紧凑的外部事件日志即可 100% 精确重放任意历史状态。
3. **关键结论**
   在 6 个 Agent 基准测试共计 1,067 个任务中，Picobox 成功跑通并可完全复现其中 98.7% 的参考解。对比 Kata Containers on Firecracker，Picobox 冷启动耗时仅 **1.58 ms**、任务执行快 **1.34 倍**、空闲环境可多塞 **178 倍**、状态分支速度提升高达 **314 倍**。项目已开源：https://github.com/picovm/picobox 。
4. **背景地位**
   来自操作系统圣经《OSTEP》作者 Arpaci-Dusseau 夫妇团队，精准抓住了 AI Agent 沙箱“高并发等待 + 频繁试错回滚（Tree Search）”与传统通用云虚机假设之间的代差，有望成为继 Firecracker 之后下一代 Agent 运行时的标杆设计。
5. **落地相关性**
   极高。Picobox 直接兼容未修改的 Linux 容器镜像，意味着容器平台团队有机会将其作为 CRI RuntimeClass（类似轻量 Kata/gVisor 替代品）接入 K8s，用于承载高密度代码执行、沙箱评测和 RL 环境集群。

#### [2]. AgentsOS: A Bare-Metal Rust OS Kernel for Multi-Agent Systems
- 中文译名：AgentsOS：面向多智能体系统的裸金属 Rust 操作系统内核
- 链接：https://arxiv.org/abs/2612.15688
- 作者：Huanyu Qu, Weihao Zhang, Yitong Zhou, Lukai Li, Songchen Ma
- 单位：清华大学（Tsinghua University）、香港科技大学（HKUST）、澳门大学（University of Macau）、广东省智能科学与技术研究院、AI Chip Center for Emerging Smart Systems
- 分类：cs.OS, cs.AI, cs.MA
- 方向标签：容器与运行时 / 操作系统内核 / AI Infra
- 相关度：⭐⭐⭐⭐⭐ (5/5)
1. **核心贡献**
   彻底围绕“多智能体并发协作与动态代码生成”从零重构裸金属 Rust 操作系统内核 AgentsOS，用内核原生的事件订阅、实时代码流拼接与按需环境组合替代沉重的 Linux 进程与容器栈。
2. **原理解析**
   当一台机器上同时跑几百上千个 AI Agent 时，绝大部分 Agent 都在“等 LLM 返回或等事件触发”，但传统 Linux 却要为每个 Agent 维护庞大的进程控制块、独立页表、解释器与容器沙箱，仿佛为了几个小脚本给每人都配了一整套独立的 Pod 和 Sidecar。AgentsOS 把 Agent 提升为内核一等公民，围绕三大核心原语重构执行模型：（1）**内核级全局订阅索引**：长生命周期 Agent 与短时任务通过内核事件索引异步唤醒，空闲时不占重型进程资源；（2）**实时程序流（Live Program Streams）**：Agent 动态生成的代码可以直接作为汇编片段热拼接进原生执行流，甚至在运行中途在线修改后续指令片段，免去反复起解释器与编译器的开销；（3）**运行时按需组合环境**：不提前静态配置容器，而是在任务启动时像搭积木一样动态绑定内存区与可调用接口，无需重启即可构造隔离上下文。
3. **关键结论**
   在 128 路并发 Terminal-Bench 测试中，AgentsOS 相比 Codex 与 Claude Code 峰值内存降低 **3.4–9.9 倍**、CPU 消耗降低 **1.7–5.4 倍**（剥离大模型等待延迟后内存省 5.0–14.5 倍、CPU 省 3.1–8.6 倍），相比 DeepSeek Harness (`dsh`) 内存与 CPU 分别狂降 **22 倍**与 **15 倍**；在生产轨迹回放中，单机仅用 **643 MB** 内存即可扩展支撑 **10,000 个 Agent**，CPU 开销比 Linux `asyncio` 虚拟机低 **9.5–10.6 倍**。
4. **背景地位**
   如果说 PicoVMs 是在兼容 Linux 容器生态下做极致瘦身，AgentsOS 则代表了更激进的“Clean-slate（从零设计）OS”路线，验证了抛弃 POSIX 进程包袱后多智能体系统的密度极限。
5. **落地相关性**
   中到高（前瞻架构参考）。虽然裸金属新内核短期内无法直接替换线上 Linux K8s 节点，但其“异步等待零进程常驻 + 按需绑定能力接口”的思路可直接指导用户态 Wasm/V8 Isolate 或 Serverless Agent 运行时改造。

#### [3]. FuxiElastic: Elastic Resource Management for Large-Scale Multi-Tenant Serverless Computing in Alibaba Cloud
- 中文译名：FuxiElastic：阿里云大规模多租户 Serverless 计算弹性资源管理
- 链接：https://arxiv.org/abs/2612.16813
- 作者：Yuhao Lin, Xianyang Zhao, Jiawei Shen, Zhi Li, Mingyan Shao, ..., Xiao Yan 等
- 单位：Alibaba Cloud（阿里云）【工业界】（论文未单独标注每位作者具体单位，正文明确基于阿里云 MaxCompute 生产平台研制）
- 分类：cs.DC
- 方向标签：编排与调度 / 容器与运行时 / Serverless / 性能与可靠性
- 相关度：⭐⭐⭐⭐⭐ (5/5)
1. **核心贡献**
   披露并系统总结了支撑阿里云 MaxCompute（管理超 15 万计算节点、1,700 万 CPU 核）大规模多租户 Serverless 平台弹性调度服务 FuxiElastic 的核心架构，打通动态公平配额、镜像快启弹性伸缩、SLA 感知超卖与故障实时补偿全链路。
2. **原理解析**
   用过 K8s ResourceQuota 和 Cluster Autoscaler 的同学深知静态配额的痛苦：配额给高了资源闲置，给低了突发作业被卡死；节点扩容慢半拍又会触发 SLA 违约。FuxiElastic 从三个层面化解了大规模多租户 Serverless 的调度难题：（1）**自适应配额治理**：采用基于红黑树的高性能 Max-Min 公平分配算法，毫秒级重算千万核级集群的多租户资源配额，并结合历史负载自动推荐和动态调优租户最大配额上限；（2）**面向 ECS 的快速弹性引擎**：打通镜像级极速扩容、最小存活期控制（防抖动频繁缩容）与请求平滑，既加快冷启动又避免资源潮汐冲击；（3）**SLA 感知超卖与故障兜底**：将配额满足度量化为明确 SLA 指标，在可接受风险内对空闲承诺资源做安全超卖以拉高集群利用率，并在节点或区域故障发生时动态注入实时资源补偿，确保作业按预期时间完成。
3. **关键结论**
   基于阿里云 MaxCompute 日均数千万作业、EB 级数据的超大规模生产环境与实验评估表明，FuxiElastic 显著提升了集群整体资源利用率与用户请求满足率，有效降低了运维成本，并能在集群故障场景下稳定守住作业完成时间 SLA。
4. **背景地位**
   来自国内顶尖云厂商超大规模生产系统的硬核实战总结（15 万台机器、1,700 万核规模），补齐了学术界 Serverless 调度论文往往停留在百节点仿真、缺乏“多租户配额—弹性扩容—超卖—容灾”闭环经验的短板。
5. **落地相关性**
   极高。其“红黑树快速 Max-Min 公平配额”、“最小存活期防抖”、“SLA 量化超卖 + 故障补偿”可直接迁移至自建 K8s 多租户队列（如 Volcano / Kueue / Koordinator）的弹性调度策略设计中。

#### [4]. Edro: Microsecond-Scale Memory Bandwidth Control on Shared GPUs
- 中文译名：Edro：共享 GPU 上微秒级显存带宽隔离与控制
- 链接：https://arxiv.org/abs/2612.16178
- 作者：Xiayang Jin, Yawen Wang, Francis Y. Yan
- 单位：University of Illinois Urbana-Champaign (UIUC)、Google【工业界】
- 分类：cs.DC
- 方向标签：GPU 共享与混部 / 编排与调度 / AI Infra
- 相关度：⭐⭐⭐⭐⭐ (5/5)
1. **核心贡献**
   针对共享 GPU 上混部 LLM 任务时“算力与显存容量隔离易、显存带宽（HBM Bandwidth）争抢难防”的痛点，提出微秒级 GPU 显存带宽控制与 SLO 感知混部系统 Edro。
2. **原理解析**
   在生产 GPU 上做 MPS 或 Green Contexts 混部（比如在线推理 Decode 与离线微调/批处理同卡混跑），虽然能硬切分 SM 核心与显存容量，但所有 SM 共享同一条 HBM 内存总线。一旦后台任务发出一波密集访存核函数，前台在线推理的 TPOT 就会瞬间抖动飙升——就像 K8s 里限制了 Pod 的 CPU 和内存大小，却没管住磁盘或内存带宽引起的邻里干扰（Noisy Neighbor）。Edro 把数据中心网络的**拥塞控制（Congestion Control）**理念搬进了 GPU 内部：首先，在 GPU 上驻留一个轻量级**硬件争用探测器（Contention Sensor）**，持续发射极小内存探测访问，一旦探测延迟超过阈值即判定发生带宽拥塞；其次，向后台任务的核函数中注入**软件内存闸门（Software Memory Gate）**，在探测到拥塞的微秒瞬间自动节流后台访存流量；最后，由 Host 侧 SLO 感知控制器在每个推理 Step 间动态协同微调争用阈值与 SM 算力配比。
3. **关键结论**
   在“Decode + 微调混部”、“Prefill + Decode 混部”以及“多模型混合推理”三大典型场景下的实测表明，Edro 在严格守住主任务延迟 SLO 的同时，将后台混部任务的吞吐相比动态算力切分基线提升了高达 **4.3 倍**。
4. **背景地位**
   直击当前 GPU 共享混部（MIG/MPS/Green Contexts）只能隔离算力和容量、缺乏硬件级 HBM 带宽 QoS 机制的根本短板，为 LLM 训推混部和在线/离线同卡调度提供了真正可用的微秒级隔离原语。
5. **落地相关性**
   极高。不需要依赖下一代新 GPU 硬件特性，通过内核插桩闸门 + Host 闭环调度即可实现，非常适合正在 K8s 集群上探索“夜间/闲时算力复用、推理与微调同卡混部”的 AI Infra 团队。

#### [5]. Unison: SLO-Driven Bandwidth Scheduling for Elastic LLM Serving
- 中文译名：Unison：面向弹性大模型推理服务的 SLO 驱动带宽调度器
- 链接：https://arxiv.org/abs/2612.16457
- 作者：Junjie Chen, Yang Li, Huijun Shen, Hongyu Wang, Xiaoqian Liu, ..., Guo Chen 等
- 单位：湖南大学（Hunan University）、蚂蚁集团（Ant Group）【工业界】
- 分类：cs.DC, cs.NI
- 方向标签：编排与调度 / AI Infra / 云原生网络
- 相关度：⭐⭐⭐⭐⭐ (5/5)
1. **核心贡献**
   揭示弹性推理集群中“推理通信流量”与“新副本权重扩容传输”共用高速计算网（RDMA）时的优先级死锁问题，提出 SLO 驱动的动态网络带宽调度系统 Unison，并在 ModelExpress 上实现落地。
2. **原理解析**
   在 MaaS 平台做推理实例秒级弹性扩容时，计算网（RDMA/RoCE）比存储网快得多，因此行业常用计算网从现有实例向新拉起的 Pod 传输模型权重。但传统调度策略简单粗暴地给在线推理流量设置“绝对最高优先级”，结果一旦遭遇突发流量高峰，推理流量把网络通道占满，导致新扩容的实例权重迟迟传不过去、久久无法就绪分担压力，整个集群的 TTFT/TPOT 双双雪崩——好比救护车（扩容流量）被堵在车流里进不来，路口反而越堵越死。Unison 通过实时状态估计来权衡“把多少带宽让给权重传输”的净收益：算出权重副本早几秒就绪能救活多少并发请求、同时计算当前在线流量让出部分带宽对延迟的影响，从而动态分配最优带宽配额；并且通过严格限制在途 RDMA 字节数（in-flight bytes），保证高优推理流量需要带宽时能在**毫秒级**瞬间抢回。
3. **关键结论**
   基于 ModelExpress 实现并在四组真实生产突发流量轨迹上评估：相比严格推理优先策略，Unison 将联合 SLO（同时满足 TTFT 与 TPOT）达标率在共置部署中提升高达 **1.58 倍**，在 PD 分离部署中提升高达 **1.59 倍**；对比现有最优基线也分别取得 **1.33 倍**和 **1.17 倍**的联合 SLO 提升。
4. **背景地位**
   由湖南大学与蚂蚁集团合作完成，精准指出了 Serverless/弹性大模型推理“计算节点起得快、权重传输被推理流饿死”的系统性网络调度盲区，补全了弹性推理全栈协同的最后一块拼图。
5. **落地相关性**
   极高。如果团队正在使用 K8s + RDMA 高速网搭建弹性推理平台（如 KServe/ModelExpress/vLLM 弹性池），在权重 P2P/RDMA 分发器中引入“在途字节限流 + 联合 SLO 净收益带宽分配”即可直接见效。

#### [6]. vCheck: Formally Verified Checkpointing for LLM Training
- 中文译名：vCheck：面向大模型训练的形式化验证异步检查点系统
- 链接：https://arxiv.org/abs/2612.15803
- 作者：Qinyu Xu, Jinkun Geng, Weiyang Wang, Anirudh Sivaraman
- 单位：New York University (NYU)
- 分类：cs.DC, cs.LG, cs.LO
- 方向标签：AI Infra / 训练系统 / 性能与可靠性
- 相关度：⭐⭐⭐⭐⭐ (5/5)
1. **核心贡献**
   提出首个经过形式化机器验证的大模型异步检查点系统 vCheck，用 Lean 证明真实运行的 Go 异步检查点代码在任何并发交错与崩溃时刻下都能恢复出与无故障一致的精确状态。
2. **原理解析**
   在千卡训练中，同步存 Checkpoint 会让昂贵的 GPU 全员干等，因此生产框架普遍采用异步检查点（如 PyTorch `torch.async_save`）。但异步就意味着“一边后台落盘、一边前台改权重”。作者审计 `torch.async_save` 代码并编写针对性测试，直接抓出了 **4 个常规测试根本测不出来的 Bug**——例如存盘途中崩溃时，恢复出来的权重竟可能把第 $N$ 步和第 $N+1$ 步的状态混在一起！更可怕的是系统恢复时**完全不报错**，直接带着“精神分裂”的脏权重默默训下去，白白烧掉几十万卡时。vCheck 没有为了好验证而退回慢速同步方案，而是用窄字节级接口将检查点引擎与训练框架隔离，在 Lean 中对实际运行的异步 Go 核心代码做了全机器校验的数学证明，确保崩溃恢复后继续训练与无崩溃运行输出完全一致；形式化证明过程本身甚至帮作者抓出了手工测试遗漏的隐藏并发缺陷。
3. **关键结论**
   在最高 13B 参数的四款模型上测试，vCheck 甚至可以做到**每个训练迭代（every iteration）都保存异步检查点**，同时将稠密模型的端到端训练吞吐损耗控制在 **2% 以内**，性能持平或超越三款未经过任何形式化验证的 SOTA 异步检查点系统。作者承诺将开源 vCheck。
4. **背景地位**
   大模型万卡训练里最头疼的就是“静默损坏（Silent Data Corruption / Silent State Corruption）”。NYU 团队将分布式系统形式化验证首次真正打进高性能异步 Checkpointer 领域，兼具极高学术含金量与生产级工程启示。
5. **落地相关性**
   高。即便不直接替换现有框架，其中“暴露 PyTorch 异步存盘状态混杂风险”的实证警醒，以及“窄字节隔离接口 + 原子快照提交协议”的架构思路，对自研训练容错/Checkpoint 服务非常有参考价值。

#### [7]. NOAH: Rethinking Thrashing in CXL Tiered Memory
- 中文译名：NOAH：重新思考 CXL 分层内存中的页面颠簸问题
- 链接：https://arxiv.org/abs/2612.16915
- 作者：Chih-Hsuan Chen, Tei-Wei Kuo, Yuan-Hao Chang
- 单位：National Taiwan University（台湾大学）
- 分类：cs.OS
- 方向标签：操作系统与内存管理 / 性能与可靠性
- 相关度：⭐⭐⭐⭐ (4/5)
1. **核心贡献**
   剖析并解决 CXL 异构分层内存（本地 DRAM + 远端 CXL 内存）在热点集溢出或带宽争用反转时发生严重页面来回颠簸（Thrashing）的根因，提出去噪且计入迁移代价的 OS 页面分层系统 NOAH。
2. **原理解析**
   在服务器插上 CXL 内存扩展卡后，Linux 内存分层系统经常出现一种尴尬现象：性能不仅没提升，反而因为内核不停地在本地 DRAM 和慢速 CXL 之间反复搬运页面（Thrashing）而比不分层还要慢。作者指出现有方案犯了两个错：一是**对硬件采样噪声盲目**，直接拿稀疏的 PEBS 采样当真，误把偶然访问当成热点；二是**对迁移成本盲目**，没算清楚一个页面搬过来以后能“热”多久、回不回得了本就急着搬。NOAH 先用层级 Gamma-Poisson 模型跨页面借用统计信息来做热度去噪（把热度估计误差降到真实速率的 16%，而传统指数移动平均 EWMA 误差高达 74% 且慢 13 倍）；随后只有当页面在其持续热/冷周期内积攒的收益跨过按当前颠簸程度动态放大的迁移门槛时才触发搬运。
3. **关键结论**
   在热点容量溢出场景下，NOAH 迁移的页面数比 SOTA 系统减少 **11–27 倍**，同时阶段切换响应速度不输最激进策略；在带宽争抢导致快慢层延迟反转时，领先的基线 Colloid 仍在无效来回搬运，而 NOAH 迅速收敛到平衡点并比 Colloid 快高达 **32%**；在全部 10 个真实负载中，NOAH 是唯一一个全线跑赢“完全不分层”基线的系统。
4. **背景地位**
   CXL 内存池化和扩展卡正加速进入云厂商数据中心用于降低容器/大模型推理的内存采购成本。台大团队这项工作直面此前 SOTA（如 Colloid）在极端并发与容量溢出下的颠簸失效问题，为 Linux 内核内存分级子系统提供了更稳健的统计控制理论基础。
5. **落地相关性**
   高。对于在裸金属宿主机上尝试用 CXL 内存降低 K8s 容器节点内存 TCO 的基础设施团队，NOAH 的热度去噪与代价门槛算法可直接用于调优内核级或用户态内存分层守护进程。

#### [8]. RFold: Flexible ML Job placement by Co-adapting Job Shape and Cluster Topology
- 中文译名：RFold：协同自适应任务形状与集群拓扑的灵活 ML 作业调度放置
- 链接：https://arxiv.org/abs/2612.16382
- 作者：Shawn Shuoshuo Chen, Eric Ding, Ziyue Qiu, Barry Lyu, Rachee Singh, ..., Srinivasan Seshan 等
- 单位：ETH Zurich【知名实验室】、AMD【工业界】、Cornell University、CMU、University of Michigan、Harvard University
- 分类：cs.NI, cs.DC
- 方向标签：编排与调度 / AI Infra / GPU 集群
- 相关度：⭐⭐⭐⭐ (4/5)
1. **核心贡献**
   针对多租户 3D Torus/光交换（OCS）TPU/XPU 集群中“强求任务拓扑形状导致碎片化闲置、打散调度又拖慢集合通信”的两难矛盾，提出运行期协同折叠作业形状并细粒度重配光路拓扑的调度系统 RFold。
2. **原理解析**
   在类似 Google TPU 切片的 Torus 直连超算/AI 集群里，每个分布式训练作业通常要求一片规则的矩形切片（比如 4×4×4 网格）。K8s 调度器如果严格满足形状，集群碎片一多就会出现“总共还有 100 张空闲卡，但凑不出一个完整 4×4×4 方阵”的尴尬局面（Resource Stranding）；如果直接跨碎片散落放置，集合通信全绕远路又会把训练拖垮。RFold 双管齐下：一方面在作业层将任务**几何折叠（Folding）**成保持原本通信图同态（Homomorphic）的多种等效变形（就像把一张 4×4 纸折成 2×8 而不改变邻居连线关系）；另一方面在硬件层对光路交换机（OCS）做比当前生产系统更细粒度的实时拓扑重构，并用打分函数挑出“光路改动最少、且给后续作业留出最少碎片”的最优放置方案。
3. **关键结论**
   在真实硬件测试床上，“任务折叠”使训练单步迭代耗时保持在理想规则放置的 **3.5% 以内**；在 4,096 颗 XPU 的可重构 3D Torus 集群仿真下，RFold 在 FIFO 准入模式下可承受的负载吞吐比基线高 **2.2–3.3 倍**，集群有效利用率提升 **2–3 倍**，即使遭遇严重硬件故障也依然稳健。
4. **背景地位**
   由 CMU、ETH、Cornell、Harvard 及 AMD 联合提出，精准捕捉到了下一代光交换互联（OCS + Direct-Connect XPU）AI 集群编排器的核心算法问题，突破了过去“拓扑刚性”导致的资源闲置魔咒。
5. **落地相关性**
   中到高。对管理大规模 TPU Pod、光交换互联 GPU 超节点或自定义拓扑感知 K8s Scheduler（如 Volcano/Kueue 拓扑调度插件）的集群架构师极具启发意义，其“同态拓扑折叠”思想同样适用于 Clos/NVLink 域碎片整理。

#### [9]. Loom: Workflow-Aware Network Scheduling for Agentic LLM Pipelines
- 中文译名：Loom：面向 Agentic LLM 流水线的工作流感知网络调度系统
- 链接：https://arxiv.org/abs/2612.15709
- 作者：Mingyu Kang, Seoyun Yun
- 单位：Dublin（独立作者标注地点）、Stanford University
- 分类：cs.NI（`cs/new` 关键词补充）
- 方向标签：编排与调度 / AI Infra / 性能与可靠性
- 相关度：⭐⭐⭐⭐ (4/5)
1. **核心贡献**
   首次揭示多步 Agentic LLM 工作流在集群中正演变为“网络延迟敏感型微流依赖图（DAG）”，提出工作流感知的数据中心网络调度系统 Loom，将上层 Agent 编排器的依赖图语义透传给网络传输与拥塞控制层。
2. **原理解析**
   过去分布式训练是少数几条长期存在的大象流（Elephant Flows），而今天的 AI Agent 往往由几十个小模型调用、工具执行和跨节点 KV Cache 搬运组成复杂 DAG。作者在 8xH100 实验床上实测发现，在越来越普遍的小模型与跨集群 Agent 调用中，**网络耗时竟占到整个工作流总端到端时间（Makespan）的 33%–41%**！然而底层网络（TCP/RDMA 交换机）对业务语义一无所知——一条决定用户体验的关键路径报文，和一条即将被丢弃的投机探索分支报文享受着完全一样的排队待遇。Loom 设计了一层极薄的接口，把 Agent 编排器（Orchestrator）手里本就现成的 DAG 依赖图暴露给网络层，实现四项精准调度：（1）优先保障关键路径（Critical Path）流量；（2）按消费端 Decode 步的截止期限（Deadline）排期搬运 KV Cache；（3）抢占或降级探索性/投机性分支流量；（4）通过路由避开后台大象流阻塞关键路径。
3. **关键结论**
   在 8xH100 测试床和仿真实验中，Loom 在不改变任何端到端任务准确率的前提下，将工作流 **p99 完成时间**相比流公平（Flow-fair）基线降低高达 **56%**，相比最强 Coflow 调度器也降低 **36%**。
4. **背景地位**
   将经典的 Coflow / DAG 感知网络调度思想从 Hadoop/Spark 大数据时代成功迁移并重构至“Agentic LLM 编排网络”，指出了未来 CNI 与 AI 推理网关跨层协同的新方向。
5. **落地相关性**
   高。非常契合自研 Agent Orchestrator 与分布式 KV 缓存传输层的工程团队：无需推翻现有网络协议栈，通过工作流编排器给连接打标（DSCP/QoS Priority 或 Deadline 标记）即可优先护航关键路径与 KV 拉取。

#### [10]. SwiftReboot: Fast LLM Inference Engine Restart through Fine-Grained Resource Reuse
- 中文译名：SwiftReboot：基于细粒度资源复用的大模型推理引擎极速重启
- 链接：https://arxiv.org/abs/2612.16000
- 作者：Rocky Wang, Yuetao Jiang, Bin Liang, Zijie Zhou, Hao Yin, Junping Zhao
- 单位：Rank Computing【工业界】
- 分类：cs.DC
- 方向标签：容器与运行时 / 冷启动优化 / AI Infra
- 相关度：⭐⭐⭐⭐ (4/5)
1. **核心贡献**
   针对大模型推理服务因模型热更新、故障恢复及递归自优化（RSI）导致的频繁重启痛点，提出资源所有权外置与细粒度复用框架 SwiftReboot，在 SGLang 上实现配置变更下的亚秒/数秒级极速重启。
2. **原理解析**
   在 K8s 中滚动更新或修改参数重启一个 vLLM/SGLang 推理 Pod 时，哪怕只改了一个调度超参或只换了一小部分组件，整个推理引擎进程退出时都会把 GPU 上缓存的模型权重、CUDA Context、算子编译缓存和运行时内存对象全部销毁，新进程再花几十秒到几分钟重新初始化一遍。SwiftReboot 指出这是典型的“资源生命周期与引擎进程强绑定”导致的架构错配。它通过虚拟化资源接口把资源所有权从单次引擎进程中剥离（外置驻留），按资源属性之间的依赖图进行精细化独立管理：重启或变更配置时，未受影响的权重数据、活跃执行上下文、CUDA Graph/算子编译与调优产物全部保留复用，只精准修复或重建真正受配置变更影响的那一小部分资源，并配合预初始化的 Standby 进程抹平 Host 端启动开销。
3. **关键结论**
   集成到 SGLang 后的实测表明，在需要变更配置的重启场景下，SwiftReboot 相比现有最佳基线实现了高达 **7.1–8.3 倍**的重启加速，首字响应时间提前了 **6.8–8.3 倍**，且对稳态服务吞吐和计算正确性零损失。
4. **背景地位**
   与传统从磁盘/网络加速加载权重的“冷启动”方案不同，SwiftReboot 瞄准的是同机容器原地热重启/故障快恢/配置调优高频重启场景，填补了推理引擎生命周期管理细粒度化的一块空白。
5. **落地相关性**
   极高。如果推理集群经常需要做 LoRA/权重切换、故障自愈拉起或自动化参数调优（如结合 FleetRSI），这种“同机共享守护进程/外置资源池 + 增量重建”的模式非常容易在 K8s Pod（通过节点级 DaemonSet 资源池）中落地。

#### [11]. KVCC: Compiling KV Cache Optimizations into Production Inference Engines
- 中文译名：KVCC：将 KV Cache 优化编译集成至生产级推理引擎
- 链接：https://arxiv.org/abs/2612.16243
- 作者：Yuyang Huang, Yuhan Liu, Rui Zhang, Junchen Jiang
- 单位：University of Chicago、UC Santa Cruz、Tensormesh Inc.【工业界】
- 分类：cs.LG, cs.DC, cs.PL
- 方向标签：AI Infra / 推理系统 / 编译与算子优化
- 相关度：⭐⭐⭐⭐ (4/5)
1. **核心贡献**
   解决学术界层出不穷的 KV Cache 优化算法“难合入生产级推理引擎、合入后维护成本爆炸”的工程鸿沟，提出完整的 DSL、编译器与运行时系统 KVCC，支持在不修改 vLLM 与 SGLang 源码的情况下直接运行各类复杂 KV 优化。
2. **原理解析**
   生产上维护 vLLM/SGLang 分支的工程师都很清楚：每次想接一个新 KV Cache 压缩、驱逐或稀疏化算法，都得深入引擎极其复杂的 PagedAttention、调度器和 CUDA 内存管理内部硬改代码，既慢又把主干代码改得面目全非。KVCC（出自 CacheGen/LMCache 作者 Junchen Jiang 团队）敏锐发现：尽管各类 KV 优化算法五花八门，底层动作无非都由一小套“修改形状、数据类型或内容”的基础原语组合而成。于是 KVCC 把这组基础原语作为一次性插件注册到未修改的 vLLM/SGLang 中，允许算法开发者用类似 PyTorch 的高级 DSL 编写 KV 优化逻辑，再由 KVCC 编译器自动编译并下发给引擎插件高效执行，彻底实现“引擎极致优化 vs KV 算法快速迭代”的解耦。
3. **关键结论**
   在 vLLM 和 SGLang 上覆盖 **14 种**主流 KV Cache 优化方法的广泛评测显示，KVCC 在达到甚至超越手工硬编码集成吞吐的同时，代码量减少了 **22–631 倍**；对于此前缺乏官方手工集成的新优化算法，KVCC 帮助它们直接获得了高达 **3.3 倍**的输出吞吐提升。
4. **背景地位**
   由芝加哥大学与商业化团队 Tensormesh（LMCache 核心团队）推出，有望成为生产级 LLM 推理引擎标准化的 KV 优化“编译器与插件 ABI 层”，终结“一算法一魔改分支”的碎片化时代。
5. **落地相关性**
   极高。对于在生产环境中维护统一推理底座、同时又要面向不同业务线快速灰度多种 KV Cache 压缩/卸载策略的 AI Infra 平台团队，KVCC 提供了极佳的插件化抽象范式。

#### [12]. GC-ECO: Breaking the Latency Wall in Large-Scale MoE Decoding
- 中文译名：GC-ECO：突破大规模 MoE 模型解码延迟墙
- 链接：https://arxiv.org/abs/2612.16465
- 作者：Peng Chen, Yong Li, Jiarui Liu, Ling Tang, Hailiang Zhao, ..., Shuiguang Deng 等
- 单位：浙江大学（Zhejiang University）、阿里巴巴集团（Alibaba Group）【工业界】
- 分类：cs.DC, cs.OS
- 方向标签：AI Infra / 推理系统 / GPU 硬件协同
- 相关度：⭐⭐⭐⭐ (4/5)
1. **核心贡献**
   针对大规模专家并行（EP）MoE 解码阶段中“SM 共享通信抢占 HBM 带宽”与“热点专家复制（EPLB）导致额外权重读取和硬件 Tile 填充浪费”的矛盾，提出基于空间 SM 切分的执行协议 GC-ECO（GC-MoE + ECO）。
2. **原理解析**
   在 DeepSeek-V3/V4 等超大规模 MoE 模型的 EP 解码过程中，把通信和矩阵乘塞进同一批 GPU SM 上跑（如 MegaMoE）会互相卡死 HBM 带宽；而用 EPLB 复制热点专家虽然均摊了负载，却让硬件白白多读好几份权重，还为了凑齐 Tensor Core 的固定 Tile 尺寸产生大量计算填充。GC-ECO 在 GC-MoE 空间 SM 硬切分（划出专门的通信 SM 与计算 SM）的基础上，用更轻量的两步式 **Push-then-Pull 协议**替代原有的三步握手：先广播紧凑的路由元数据，再按需拉取激活张量。更巧妙的是，当计算 SM 在专心执行本地共享专家和单副本专家时，专门的通信 SM 在旁路同步把发往多副本热点专家的 Token 实时打包成刚好对齐硬件尺寸的整块 Tile，没用到的副本直接跳过保持空闲，实现了零关键路径开销的负载均衡。
3. **关键结论**
   在 8–32 张 NVIDIA **GB200** GPU 上运行 DeepSeek-V4.1-Flash 和 GLM-5.3 生产轨迹，GC-ECO 将 MoE 层延迟相比 MegaMoE + EPLB 最高降低 **29.1%**，在绝大多数配置下与理想离线 Oracle 差距不到 **1 μs**；在 32 卡 **SGLang** 在线服务中，高达 32K 上下文下端到端 TPOT 降低 **10.8%–11.7%**（总吞吐达 **516.7k tok/s**）。
4. **背景地位**
   浙江大学与阿里巴巴团队继 GC-MoE 之后的又一力作，把空间 SM 切分（CUDA Green Contexts 思路）与细粒度两步通信协议推向 GB200 规模的 MoE 解码实战，几乎触及理论最优延迟边界。
5. **落地相关性**
   高。直接基于生产级 SGLang 与新一代 Blackwell (GB200) 架构验证，对正在部署超大规模 MoE 模型并冲击极致 TPOT 指标的大厂推理底座团队具有极强参考价值。

---

### 其他论文（相关度 ≤2）

> 注：今日候选池共 72 篇论文。受正文精读篇幅上限（12 篇）限制，另有部分相关度 3–4 分的优质 AI Infra/系统论文（如 **BraidKV**、**CoRE/APP**、**CoRoll**、**AMMO**、**Refit**、**Alcor**、**ServiceDebt**、**torchguard**、**HeteroLLM**、**QuettaSim**、**FuseFlow**、**CanonSparse**、**FleetRSI**、**DualCol TP**、**HBFetch**、**FerroLens**、**Verified nano-vLLM** 等）因排序取舍未在正文展开，一并在下方按来源分类索引，供按需查阅。

#### cs.DC（Distributed, Parallel, and Cluster Computing）
- [2612.16196](https://arxiv.org/abs/2612.16196) **BraidKV: Bandwidth-Demand-Aware KV Cache Placement for Agentic LLM Serving**（HKUST / 北大 / 腾讯 / Meta）：按请求层间重叠加载时间预算而非简单复用概率在 HBM/DRAM/SSD 间切分放置 KV，GPU 停顿降 90.7%、TTFT 提速 1.1–5.9 倍（高价值候补）。
- [2612.16206](https://arxiv.org/abs/2612.16206) **Coordinated KV Cache Residency and Adaptive Prefix Eviction for Agentic LLM Serving**（大数据研究院 SRIBD）：提出 CoRE 与 APP 协调多实例与 Host KV 池并优先驱逐改写失效后缀，在 vLLM+Mooncake 上降低 TTFT 38%–52%（高价值候补）。
- [2612.16393](https://arxiv.org/abs/2612.16393) **CoRoll: Fast and Memory-Efficient Mixed-Version Rollout for Asynchronous RL Post-Training**（哈工大深圳）：异步 RL 中利用连续版本权重差异 <1% 做共享内存锚点稀疏重建与 KV 迁移，实现多策略版本混批推理，吞吐提升最高 2.90 倍（高价值候补）。
- [2612.15505](https://arxiv.org/abs/2612.15505) **A Fast Kernel Is Not a Ship: Field Lessons from Agentic Optimization in vLLM**（AWS【工业界】）：AMMO 工程智能体打通 GPU 算子生成到 Hopper/Blackwell 生产 vLLM 合入（4 个公开 PR），端到端延迟降 1.7%–35.4%（高价值候补）。
- [2612.15982](https://arxiv.org/abs/2612.15982) **Refit: Model- and Workload-Driven Reconfiguration of Cross-Vendor Clusters for Cost-Efficient LLM Serving**（剑桥 / UC Berkeley / Meta / HKUST / 上交 / Stanford）：联合调整 NVIDIA+AMD 跨厂商芯片配比与互联链路提升集群性价比，平均提升 45%（高价值候补）。
- [2612.16088](https://arxiv.org/abs/2612.16088) **Alcor: CPU-Assisted Hot-Expert Load Balancing for Distributed MoE Inference**（百度 / 北邮 / Intel）：利用闲置 CPU 与 Host 内存分流 MoE 热点专家分支并保持单一可重放 GPU 执行图，32 卡吞吐提升 4.2%–13.7%（高价值候补）。
- [2612.15521](https://arxiv.org/abs/2612.15521) **ServiceDebt:Request-Shape-Aware Routing for Prefix-Cached Distributed LLM Serving**：揭示前缀缓存路由中的负载状态混淆问题，分离基础代价与在途请求形状债务，p95/p99 TTFT 降 8.7%/8.6%（高价值候补）。
- [2612.15542](https://arxiv.org/abs/2612.15542) **Verdicts, Not Traces: Cross-Layer Profiling of Language-Model Training with an In-Process Rules Engine**：开源 `torchguard` + `stallscope` + `nccl-doctor` 跨层无感规则剖析栈，零显著开销定位 RoCE/TCP 通信降速与卡顿 GPU Rank（高价值候补）。
- [2612.15515](https://arxiv.org/abs/2612.15515) **Workload-Dependent Latency Benefits of Heterogeneous E/PD Disaggregation in Dynamo for Multimodal Inference**：量化 NVIDIA Dynamo 中视觉编码器与 PD 分离（E/PD）在 TCP/RDMA 下的真实延迟拐点与异构降本收益（高价值候补）。
- [2612.15731](https://arxiv.org/abs/2612.15731) **HeteroLLM: Efficient Deployment Framework for Fine-grained Disaggregated LLM Inference**：Jason Cong 团队提出自动化 GPU+FPGA/Trainium 细粒度解耦部署与 MPP 编程抽象，加速 1.66–2.5 倍。
- [2612.15798](https://arxiv.org/abs/2612.15798) **Beyond the Homogeneity Wall: A System-Level Perspective on Emerging Accelerators for Heterogeneous Agent Serving Clusters**：QuettaSim 集群服务仿真器跨 100+ 加速器模型验证“同构墙”，揭示异构阶段分配的突破空间。
- [2612.16414](https://arxiv.org/abs/2612.16414) **FuseFlow: Mega Kernel system for General and Efficient Computation and Communication Overlapping**：融合 GEMM、Chunk 级通信与归一化算子的通用 Mega Kernel，端到端推理吞吐提升 1.31 倍。
- [2612.16055](https://arxiv.org/abs/2612.16055) **CanonSparse: Replaying Sparse Computation Patterns for Efficient Long-Context Reinforcement Learning**：UCSD 团队在长上下文 RL Rollout 与训练间回放稀疏注意力与 MoE 路由模式，加速高达 2.64 倍。
- [2612.16214](https://arxiv.org/abs/2612.16214) **FleetRSI: Scaling Recursive Self-Improvement for LLM Serving via Agent-GPU Disaggregation**：将 Agent 探索与有状态 GPU 推理引擎池解耦，128 Agent / 64 GPU 下维持 86% GPU 占用率并在 1 小时内超越原生 SGLang 35.9%。
- [2612.16928](https://arxiv.org/abs/2612.16928) **Dual-Column Tensor Parallelism for MoE Inference**：DualCol TP 双列切分 MoE 权重保持收缩维度完整与天然均衡，FP4 解码吞吐最高达 EP 基线 1.11 倍。
- [2612.16987](https://arxiv.org/abs/2612.16987) **DAM: Accelerating Out-of-Core GNN Training by Co-Optimizing Feature Access Shaping and NVMe Command Formation**：协同优化图特征放置采样与 NVMe 读取命令形态，核外 GNN SSD 带宽最高提升 152.7%。
- [2612.17020](https://arxiv.org/abs/2612.17020) **When Does Periodic Synchronization Improve Time to Accuracy? A Characterization of Data-Parallel Deep Learning over Physical and Emulated Wide-Area Networks**：跨广域网 A100 实测 DDP、LocalSGD 与 CPDP，指出 ping RTT 与单流带宽无法预测多进程 NCCL 耗时。
- [2612.17260](https://arxiv.org/abs/2612.17260) **PipeTempo: Stagewise Accumulation for Asynchronous Pipeline-Parallel Training**：按流水线阶段局部延迟设置差异化梯度累积步数的异步流水线训练方法。
- [2612.15529](https://arxiv.org/abs/2612.15529) **Capacity-Law Serving of a 235B Mixture-of-Experts Model on 32 GB Host Memory: Routing Traces and Union Demand on a Consumer SSD**：消费级 32GB 内存 + NVMe O_DIRECT 运行 235B MoE 模型的 94 层路由轨迹实测与分析。
- [2612.15534](https://arxiv.org/abs/2612.15534) **ML-Based Preemptive Restarts: Process-Level Orchestration as a Lightweight Alternative to Containers for Node.js**：针对轻量 Node.js 服务用 Kotlin 进程级编排与孤立森林预测重启替代容器的原型研究。
- [2612.15895](https://arxiv.org/abs/2612.15895) **Beyond Speedups: Capability, Correctness, and Coverage in Agentic Kernel Generation**：提出面向生产部署的 Agentic GPU 算子生成三维评估体系（硬件上限占比、生产契约正确性、形状覆盖度）。
- [2612.16421](https://arxiv.org/abs/2612.16421) **Beyond the Headers: Execution-Tested Hardware Documentation for Coding Agents**：Torsten Hoefler 团队发布 HAB 基准与经过执行验证的硬件原语目录 Alloy，助力 Coding Agent 编写冷门加速器算子。
- [2612.15494](https://arxiv.org/abs/2612.15494) **Silent Degeneracy in Agent-Based Models: How Compensating Defects Produce Plausible Simulation Results**：分析基于主体的经济仿真中相互补偿的代码缺陷如何制造“看似合理但实际退化”的假象。
- [2612.15496](https://arxiv.org/abs/2612.15496) **KADI: Knowledge & Ability Deployment Infrastructure**：面向科研场景的分布式 AI Agent 知识与能力复用及可见性管理基础设施。
- [2612.15500](https://arxiv.org/abs/2612.15500) **SSTO: Secure and Stable Task Offloading Scheme for Blockchain-Enabled Vehicular Edge Computing**：基于区块链与 Lyapunov/DRL 的车联网边缘安全任务卸载方案。
- [2612.15532](https://arxiv.org/abs/2612.15532) **Accelerating Fast Fourier Transforms with the RISC-V Vector Extension**：基于 RISC-V Vector 1.0 (RVV) 的多样化 FFT 向量化路径设计与 juFFTe 自动调优库。
- [2612.15536](https://arxiv.org/abs/2612.15536) **Scaling Enterprise Cloud Agents to Thousands of APIs: An Empirical Study of Agent Architecture and MCP Tool Boundaries**：面向约 8,000 个企业云 API 的 MCP 工具边界与 Operation-Resolver 架构实证研究。
- [2612.15549](https://arxiv.org/abs/2612.15549) **Forge-LLM: A Self-Remediating Harness for Log Data Preparation**：围绕用户/主机/进程等持久化实体的自修复日志数据清洗与预处理 LLM 框架。
- [2612.15577](https://arxiv.org/abs/2612.15577) **Classification of Five-Dimensional Reflexive Polytopes Arising from Single Weight Systems**：跨分布式节点处理 4.7TB 数据完成五维单权重自反多胞形分类并做 Lean 4 验证。
- [2612.15580](https://arxiv.org/abs/2612.15580) **Sampling or Coordination? Cost-Accuracy Frontiers for Homogeneous Small-Model LLM Agent Workflows**：对比同质小模型下多智能体辩论协作与多数投票采样的 Token/能耗成本前沿。
- [2612.15860](https://arxiv.org/abs/2612.15860) **POQitA: A Scalable Parallel Branch-and-Bound for SWAP-Optimal Qubit Mapping**：面向 NISQ 量子处理器最小 SWAP 映射的 256 核并行分支定界精确求解器。
- [2612.16070](https://arxiv.org/abs/2612.16070) **FedVLA: Resource-Aware Sparse Attention for VLA Inference over Distributed Networks**：面向分布式具身智能视觉-语言-动作模型的资源感知跨客户端稀疏 KV 交换方法。
- [2612.16637](https://arxiv.org/abs/2612.16637) **Discovering Efficient Byzantine Agreement Protocols through Nash-Pareto Equilibria**：通过有限时域贝叶斯博弈 Nash-Pareto 均衡自动搜索消息更少的拜占庭协议。
- [2612.16739](https://arxiv.org/abs/2612.16739) **QEdgeChainDB: Efficient Post-Quantum Edge Ledgers for Resilient IoT Telemetry Through Signed Batching and Asynchronous Finalization**：融合抗量子签名批量打包与异步定稿的弹性物联网边缘账本。
- [2612.16803](https://arxiv.org/abs/2612.16803) **VIGIL: Variance-Informed Latent Guidance for Private Time Series Generation**：面向隐私保护的隐空间方差引导时间序列扩散生成框架。
- [2612.16925](https://arxiv.org/abs/2612.16925) **Accessible History, Execution Strategy, and Training Energy of Recurrent Attention**：在 V100 与 A100 上通过物理功率计实测循环注意力窗口长度与执行模式对训练能耗的影响。
- [2612.17046](https://arxiv.org/abs/2612.17046) **Self-Stabilizing Ranking and Leader Election with Distributed Dual Bases**：利用分布式双基降低匿名群体中自稳定排序与选主协议空间与并行收敛复杂度。

#### cs.OS（Operating Systems）
- [2612.15912](https://arxiv.org/abs/2612.15912) **FerroLens: Detecting Flawed Safety Comments and Resulting Soundness Bugs in Rust-for-Linux**：针对 Linux 内核 Rust-for-Linux (R4L) `unsafe` 代码的安全注释自动化审查工具，已检出 391 条有缺陷的注释和 26 个真实内核健全性漏洞（高价值 OS 安全候补）。

#### cs.PF（Performance）
- [2612.16993](https://arxiv.org/abs/2612.16993) **From Vibe-Coding to Verified-Coding: A Case Study in Human-Architected, AI-Assisted, Human-Audited Verification of MoE-Inference Support in nano-vLLM**：人工架构 + AI 起草 Verus 契约证明 + 人工审计组合定理，为 nano-vLLM 端到端集成经过验证的 Qwen3-30B-A3B MoE 推理（高价值形式化验证候补）。
- [2612.15495](https://arxiv.org/abs/2612.15495) **A Consolidated Cost-Latency Decision Framework for LLM Deployments**：将归一化成本与加权分位延迟融合成单一决策指标，用于权衡按需付费与预留吞吐部署方案。
- [2612.16565](https://arxiv.org/abs/2612.16565) **Age of Processed Information in Age-Threshold Edge/Cloud Offloading with Task Buffering: A Fredholm Integral Equation Approach**：利用 Fredholm 积分方程建模带单任务缓冲的边云信息年龄阈值卸载策略。

#### cs/new 关键词补充（非 cs.DC/OS/PF 主类）
- [2612.17137](https://arxiv.org/abs/2612.17137) **Latency Tolerant Integration of High-Bandwidth Flash for Capacity-Intensive LLM Inference on a Single GPU**（cs.AR）：HBFetch 架构利用 MoE 解码层间空闲 HBM 带宽并通过 GPU 自主 copy list 提前将下层专家从 HBF 迁入 HBM，单卡跑大 5.8 倍模型且比 PCIe 卸载快 7.96 倍（高价值硬件候补）。
- [2612.15740](https://arxiv.org/abs/2612.15740) **SuBitKV: Sub-Bit KV Cache Compression for Autoregressive Video Generation**（cs.CV）：基于残差向量量化的免训练视频生成亚比特 KV Cache 压缩框架（最高压缩 30.09 倍）。
- [2612.15818](https://arxiv.org/abs/2612.15818) **Healing Unlocks Deep Cross-Layer KV Cache Compression**（cs.LG）：跨 16 个连续层共享紧凑隐向量的 KV 压缩与离线蒸馏“治愈”方案（最高 47 倍压缩）。
- [2612.16389](https://arxiv.org/abs/2612.16389) **Trans-KV: Geometry-Decoupled Dual-Regime Streaming Quantization for Heterogeneous Long-Context KV Caches**（cs.LG）：面向稠密与稀疏 MoE 模型不同旋转几何特性的流式 KV 量化器。
- [2612.16402](https://arxiv.org/abs/2612.16402) **Joint KV Cache Scheduling and Resource Allocation for Collaborative LLM Inference in Wireless Edge Networks**（cs.LG）：无线边缘多客户端 KV 缓存协同推理与带宽功率联合调度。
- [2612.17039](https://arxiv.org/abs/2612.17039) **A Ray-Tracing GPU Simulator Calibrated Through LLM Agents**（cs.AR）：利用 LLM Agent 辅助微基准测试诊断并校准光线追踪 GPU 周期级仿真器 ArcoSim。
- [2612.15555](https://arxiv.org/abs/2612.15555) **AQUACOD: Agentic Quantum Optimization via Coordinate Descent for Scalable Drone Scheduling**（cs.ET）：LLM 智能体辅助自动设计无人机调度 QUBO 惩罚函数。
- [2612.15763](https://arxiv.org/abs/2612.15763) **Clustering Analysis for Error Detection in Named Entity Recognition Datasets**（cs.CL）：两阶段降维聚类识别命名实体识别数据集标注错误。
- [2612.15795](https://arxiv.org/abs/2612.15795) **Integrated EV Charging Infrastructure Planning and Scheduling via Priority-Based Control and Improved Column Generation**（eess.SY）：车队电动卡车充电基础设施规划与列生成调度优化。
- [2612.15992](https://arxiv.org/abs/2612.15992) **Integrated Space-Ground Computing Networks: Capacity Limits and Throughput-Optimal Scheduling**（cs.NI）：天地一体化计算网络容量域刻画与相位感知 Max-Weight 调度。
- [2612.16129](https://arxiv.org/abs/2612.16129) **Generative Clustering of Irregularly Sampled Time Series with Latent ODEs**（cs.LG）：基于隐式常微分方程与高斯混合先验的不规则采样时序聚类。
- [2612.16315](https://arxiv.org/abs/2612.16315) **A Hybrid Discrete Differential Evolution Algorithm with Tardiness-Guided Destroy-and-Repair Local Search for the Customer Order Scheduling Problem with Missing Operations**（cs.NE）：针对缺失工序客户订单调度问题的混合离散差分进化算法。
- [2612.16544](https://arxiv.org/abs/2612.16544) **Windows Malware Analysis with Incomplete Evidence: Classifier Transfer Across Binaries, Sandbox Reports and Network Captures**（cs.CR）：跨二进制文件、沙箱行为报告与网络抓包的多视图恶意软件共享嵌入检测。
- [2612.16773](https://arxiv.org/abs/2612.16773) **CogScheduler: Agentic LLM-in-the-Loop Multi-UAV Scheduling for Critical Infrastructure Protection in Wildfires**（cs.RO）：面向森林火灾基础设施防护的 LLM 闭环多无人机调度框架。
- [2612.16946](https://arxiv.org/abs/2612.16946) **Learning When to Stiffen: Online Spine Impedance Scheduling for Quadrupedal Bounding**（cs.RO）：四足机器人奔跑步态中在线调节柔性脊柱刚度阻尼的控制策略。
- [2612.16981](https://arxiv.org/abs/2612.16981) **Concordia Island: A Sandbox World for Evaluating Psychology with Generative Agents**（cs.MA）：用于评测数百个生成式智能体长期心理行为演化的大规模沙箱世界。
- [2612.17018](https://arxiv.org/abs/2612.17018) **Verifying Feedback Before Scheduling: Zero-Trust Link Adaptation under Adversarial CSI**（cs.NI）：对抗信道反馈下先验真后调度的蜂窝链路零信任自适应框架。
- [2612.17331](https://arxiv.org/abs/2612.17331) **DexReach: GPU-Accelerated, Task-Driven Whole-Body Grasp and Contact-Aware Motion Generation with Online Safety Filtering**（cs.RO）：GPU 加速的全手任务驱动抓取与在线安全滤波运动生成。
- [2612.17345](https://arxiv.org/abs/2612.17345) **VITRO: Extracting Objects Sealed in Refractive Containers with Gaussian Ray Tracing**（cs.CV）：基于高斯光线追踪的折射密封容器内物体三维重建与去雾。

---

### 今日趋势小结

1. **Agent 运行时正在倒逼“容器与 OS 抽象”发生十年来最彻底的瘦身与重构**：传统 Linux 容器与微虚机（Kata/Firecracker）为通用服务器设计，设备模拟与 POSIX 进程开销在面对“成千上万只、大部分时间在等 LLM、需要高频分叉试错”的 Agent 时显得极为笨重。今天同时出现两个标杆方向——兼容现有容器生态的确定性微虚机 **PicoVMs/Picobox**（1.58ms 启动、314 倍 Fork 提速）与激进重写的裸金属 Rust 内核 **AgentsOS**（643MB 跑万级 Agent），证明“状态自包含 + 无设备窄接口 + 确定性重放”正成为下一代 Agent Sandbox 基础设施的标准基因。
2. **集群隔离与调度正从“静态算力/容量切分”下沉到“微秒级显存带宽与跨层网络带宽博弈”**：GPU 共享不再止步于 MIG/MPS 的 SM 与显存容量划分，**Edro** 用片上探针+软件闸门把隔离粒度打进微秒级 HBM 总线带宽；网络调度则同时向两个维度演进——**Unison** 协调推理流量与权重扩容的毫秒级 RDMA 抢占，**Loom** 让数据中心网络直接感知上层 Agent DAG 的关键路径与 KV 期限，而 **RFold** 协同光路拓扑与作业形状消灭碎片。
3. **形式化验证与无侵入编译插件正在把 AI Infra 从“玄学调参/魔改分支”拉回可信工程体系**：随着万卡训练与生产推理复杂度暴增，人工测试已无法覆盖异步并发角落和版本碎片化。**vCheck** 用 Lean 证出了异步检查点的严格崩溃一致性（直接揪出 PyTorch `torch.async_save` 的 4 个隐蔽 Bug），**FerroLens** 与 **Verus/nano-vLLM** 也用形式化或静态分析加固内核与 MoE 推理；而在引擎扩展侧，**KVCC** 与 **SwiftReboot** 分别通过编译器插件化和资源所有权外置，让生产推理引擎既能快速吸收新优化又不必每次大动干戈重启重编。
