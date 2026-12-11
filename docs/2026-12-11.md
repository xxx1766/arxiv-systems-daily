## arXiv 系统方向日报 · 2026-12-11

### 今日概览

- **抓取范围**：`cs.DC`（44 篇）、`cs.OS`（19 篇）、`cs.PF`（8 篇）及 `cs/new` 关键词补充（19 篇），跨分类去重后共 85 篇候选（已排除 Replacements）。
- **入选深读**：12 篇（相关度 ≥4 分，覆盖沙箱运行时与内存池化、Serverless 冷启动、K8s/微服务资源控制器与 RPC 混部、AI Agent 服务编排及 PD 分离/RL 后训练资源管理）。
- **今日必读**：
  1. **Uvac**：Stanford 提出的 AI Agent 沙箱预测调度器，按内存变化曲线做高密度装箱与动态收缩，消除 OOM Kill 并提升混部吞吐 43%。
  2. **Life in the Fast Lane (Yucca)**：UCSD 与三星基于 CXL 2.0 内存池实现 microVM 沙箱跨节点 40–90ms 极速 Fork，相比 E2B+DFS 提速高达 243.9 倍。
  3. **Poppins**：北大、清华与华为等提出的 Serverless LLM 无损压缩冷启动加速框架，覆盖存储/内存/RDMA 路径并在 HBM 解压，相比 vLLM 冷启动最高提速 42.7 倍。
  4. **ShadowSched**：上交大 IPADS 与阿里云百炼合作的千卡集群 LLM 调度器在线影子仿真系统，生产环境将平均和 P90 延迟分别降低 13% 与 27%。

---

### 逐篇解读

#### 1. Uvac: Resource-Curve-Driven Predictive Scheduler for Agentic AI Sandboxes
- 中文译名：Uvac：面向 Agentic AI 沙箱的资源曲线驱动预测调度器
- 链接：https://arxiv.org/abs/2612.13915
- 作者：Nevena Stojkovic, Audrey Cheng, Christos Kozyrakis
- 单位：Stanford University【知名实验室】
- 分类：cs.OS
- 方向标签：容器与运行时 / 编排与调度 / AI Infra
- 相关度：⭐⭐⭐⭐⭐ (5/5)
1. **核心贡献**
   针对 AI Agent 沙箱（类似带执行环境的临时 Pod/微虚机）内存需求剧烈波动的问题，提出基于时序预测内存曲线的集群调度器 Uvac，在不发生 OOM Kill 的前提下大幅提高节点装箱密度与 SLO 达标率。
2. **原理解析**
   在 Kubernetes 中跑过沙箱或 Serverless 任务的人都熟悉一个两难：按 `limits` 峰值预留（Guaranteed QoS）会造成大量内存闲置；按当前使用量超卖（Burstable QoS）又容易在某个工具调用突发时触发 cgroup OOM Kill。作者发现 AI Agent 沙箱的内存峰值通常非常短暂，且能从历史任务轨迹与即将执行的工具命令中提前预判。Uvac 在调度阶段不再只看静态标量 Request，而是用预测的“内存时间曲线”做错峰装箱；运行期动态微调内存预留、在 Agent 等待 LLM 回复的空闲轮次（turn）之间及时回收内存，同时协同管控 CPU 争抢以守住延迟 SLO。
3. **关键结论**
   在 5 类真实 Agent 工作负载上的评估显示，Uvac 在实现零 OOM Kill 的同时，将满足延迟 SLO 约束的系统吞吐量比最强基线提升了 43%，距离拥有“完美先知内存预测”的理想 Oracle 仅差 6%。
4. **背景地位**
   随着 Claude Code、SWE-bench 类编程与计算机操作 Agent 普及，云厂商需要把成千上万个隔离沙箱高密度混部到共享宿主机上。该文来自 Stanford Christos Kozyrakis 团队，直接瞄准了“Agent Sandbox 基础设施”这一新负载在传统静态资源调度模型下的核心痛点。
5. **落地相关性**
   极高。其“预测时序曲线装箱 + 轮次间内存回收”思路可直接启发 K8s 自定义调度器（Scheduler Plugin）以及结合 VPA / InPlacePodVerticalScaling 对 AI Sandbox Pod 做在线动态内存扩缩。

#### 2. Life in the Fast Lane: Scaling Agent Sandboxes with Cross-Node Fan-Out
- 中文译名：高速通道：通过跨节点扇出扩展 AI Agent 沙箱
- 链接：https://arxiv.org/abs/2612.14394
- 作者：Yanbo Zhou, Jinyoung Moon, Anisa Su, Kyumin Park, Dongjoo Seo, ..., Steven Swanson 等
- 单位：UC San Diego, Samsung Semiconductor【工业界】
- 分类：cs.OS
- 方向标签：容器与运行时 / 沙箱隔离 / AI Infra
- 相关度：⭐⭐⭐⭐⭐ (5/5)
1. **核心贡献**
   提出面向 microVM 沙箱的内存管理系统 Yucca，利用 CXL 内存池实现跨越物理节点边界的亚百毫秒级沙箱 Fork（扇出），支撑 AI Agent 进行大规模树搜索与并行轨迹探索。
2. **原理解析**
   做树搜索（Tree Search）的 AI Agent 经常需要在某个中间步骤把当前容器/沙箱“分叉”出多个平行分支继续试错（类似进程 `fork()` 或容器 Checkpoint/Restore）。单机内存装不下时，传统方案（如 E2B 搭配分布式文件系统 DFS）必须把沙箱快照和内存镜像写盘再跨网络拉取，慢得像把整个虚拟机冷迁移一遍。Yucca 把 microVM 的运行时状态直接架在机架级 CXL 2.0 共享内存池上，就像让不同节点上的微虚机直接通过高速共享总线做写时复制（CoW）挂载，无需走慢速 DFS 序列化落盘，从而把任意中间状态的“跨节点秒级 Fork”变成常态操作。
3. **关键结论**
   在真实 CXL 2.0 内存池硬件平台上实测，Yucca 可在 40–90 ms 内完成跨节点远程沙箱 Fork，比 E2B+DFS 方案快 12.1–243.9 倍，比单纯结合 CXL 的 Firecracker 基线快 2.5–257.2 倍；在 8 类 Agent 工作负载上，端到端几何平均加速比分别达到 4.69 倍（对比 E2B+DFS）和 1.74–2.11 倍（对比 Firecracker+CXL）。
4. **背景地位**
   微虚机（如 Firecracker、Kata Containers）是云原生多租户 Agent 执行的主流隔离形态，但跨机状态克隆一直受限于存储 I/O。该工作结合 CXL 硬件池化与 microVM 内存管理，给出了 Agent 并行探索时代的新型沙箱底座范式。
5. **落地相关性**
   高（尤其对自建裸金属/CXL 机架的云厂商与 Agent 平台）。对于暂未部署 CXL 2.0 的 K8s 集群，其“将中间状态按页共享、避免全量 DFS 序列化”的思想对优化容器/CRIU 远程快照拉起同样有借鉴价值。

#### 3. Poppins: Why Move So Many Bytes? Accelerating Serverless LLM Cold Starts with Lossless Compression
- 中文译名：Poppins：为何搬运这么多字节？用无损压缩加速 Serverless LLM 冷启动
- 链接：https://arxiv.org/abs/2612.15109
- 作者：Tiancheng Hu, Zijing Xu, Yilong Luo, Jin Qin, Shijiao Yu, ..., Tao Xie 等
- 单位：Peking University, Tsinghua University, ICT-CAS, Shanghai Jiao Tong University, Huawei Technologies【工业界】等
- 分类：cs.DC
- 方向标签：容器与运行时 / 编排与调度 / AI Infra
- 相关度：⭐⭐⭐⭐⭐ (5/5)
1. **核心贡献**
   提出首个全链路围绕无损压缩设计的 Serverless LLM 推理系统 Poppins，消除大模型冷启动时存储、主机内存及 RDMA 网络上的权重传输瓶颈，并配套集群级模型加载调度器。
2. **原理解析**
   在 Serverless 场景下给 LLM Pod 做缩容到零（Scale-to-Zero）再拉起时，容器镜像本身可能几秒就绪，但动辄几十 GB 的模型权重从磁盘/网络灌入 GPU 显存往往耗时数十秒，彻底卡死冷启动。作者发现现代无损压缩能大幅缩减 LLM 权重体积，而 GPU 上极高吞吐的并行解压算力恰好可以把“省下来的传输字节数”直接兑现为“启动时间缩短”。Poppins 设计了按页对齐的切分平面（split-plane）Checkpoint 格式与多级加载流水线，让权重在磁盘、Host 内存和 RDMA 传输途中全程保持压缩态，直到抵达 GPU HBM 后才高速还原为原生权重；同时在集群层协同调度器，结合快速模型切换器为实例选择最优的目标 GPU 与加载路径（本地磁盘/同机内存/跨机 RDMA）。
3. **关键结论**
   在单机冷启动上，Poppins 相比现有 Serverless 基线平均提速 1.59 倍，相比 vLLM 最高提速达 42.7 倍；在生产级 Trace 的集群规模测试下，Poppins 将 SLO 达标率提升高达 5.05 倍，集群总吞吐提升高达 3.79 倍。
4. **背景地位**
   Serverless GPU 与弹性推理是降本增效的关键，过去行业多靠预热池或 P2P 广播缓解加载慢，但受限于物理 NIC/PCIe 带宽。该论文由国内多所顶尖高校与华为合作，把“压缩传输 + GPU 端解压 + 路径感知调度”打通为完整的 Serverless 推理引擎。
5. **落地相关性**
   极高。无需修改模型精度（完全无损），Checkpoint 格式与加载流水线可与 K8s 模型缓存服务（如 Fluid/S3 CSI）或 Serverless 推理平台（Knative/KServe）中的权重预取与实例冷启动优化直接结合。

#### 4. ShadowSched: Optimizing LLM Scheduling Continually with In-Production Shadow Simulation
- 中文译名：ShadowSched：基于生产在线影子仿真的 LLM 持续调度优化系统
- 链接：https://arxiv.org/abs/2612.14428
- 作者：Jiahao Wang, Kaixi Zhang, Shitong Chen, Xingda Wei, Sijie Shen, ..., Rong Chen 等
- 单位：上海交通大学并行与分布式系统研究所（IPADS）【知名实验室】、Alibaba Group【工业界】
- 分类：cs.DC, cs.AI
- 方向标签：编排与调度 / AI Infra / 性能与可靠性
- 相关度：⭐⭐⭐⭐⭐ (5/5)
1. **核心贡献**
   首次大规模剖析了阿里云百炼（Alibaba Bailian）千卡生产集群上的 LLM 请求调度策略特征，并提出通过“离线快速搜索 + 在线 CPU 影子仿真验证”持续自动调优每套集群调度策略的系统 ShadowSched。
2. **原理解析**
   在生产环境下调优 K8s/网关层的 LLM 调度策略（比如选哪台 PD 实例、何时触发 KV 迁移、超参怎么配）非常痛苦：小规模测试床还原不出真实千卡拥塞，直接上灰度又可能把在线 SLO 炸掉。ShadowSched 抓住一个巧妙的不对称性：LLM 请求本身极度吃 GPU，但在网关旁路用纯 CPU 跑一遍控制流级全量集群仿真其实极其廉价！它先基于历史 Trace 在离线快速搜出 Top-K 候选策略（仅需约 52 分钟 CPU 时间），再把生产网关的真实流量镜像复制给线上“影子仿真集群”跑几小时做保真度验证与优胜劣汰；当模型、硬件或推理引擎迭代导致仿真器出现偏差时，模块化仿真架构还能精准定位模块误差并让 Coding Agent 自动重校准仿真器，实现一天一轮的闭环自演进。
3. **关键结论**
   ShadowSched 已在阿里云百炼多个千卡级集群（服务最高 2.4T 参数模型）连续生产部署一个月：影子仿真与真实在线平均延迟误差控制在 8% 以内；自动调优出的策略显著超越人类专家手调策略，将平均延迟降低 13%、P90 延迟降低 27%，目前已推广至同类生产集群。
4. **背景地位**
   来自上交大 IPADS 与阿里云百炼团队的硬核工业界生产实践，打破了“离线仿真失真、线上试错太贵”的调度策略迭代僵局，展示了 Coding Agent 参与系统性能模型自动校准的新范式。
5. **落地相关性**
   极高。影子流量复制（Traffic Mirroring）在云原生网关/Service Mesh 中非常成熟，用轻量 CPU 控制面仿真器配合网关旁路流量来验证路由与调度策略，是零风险调优大规模推理集群的绝佳工程实践。

#### 5. Idunn: Closing the Gap Between Resource Controllers and the Real Systems They Control
- 中文译名：Idunn：弥合资源控制器与真实底层系统之间的认知鸿沟
- 链接：https://arxiv.org/abs/2612.13934
- 作者：Qiushi Lin, Venkat Arun, Jovan Stojkovic
- 单位：The University of Texas at Austin
- 分类：cs.OS, cs.AI
- 方向标签：编排与调度 / 性能与可靠性
- 相关度：⭐⭐⭐⭐ (4/5)
1. **核心贡献**
   针对传统自动扩缩容/资源控制器因内置系统模型遗漏真实瓶颈而做出错误决策的顽疾，提出动态扩展控制器模型的框架 Idunn：在线检测真实系统偏离模型的异常，并由 AI Agent 自动定位缺失特征并修补控制器模型。
2. **原理解析**
   做过 K8s HPA/VPA 或微服务垂直伸缩的工程师一定踩过这样的坑：控制器通常假设“延迟升高 = CPU 不足”。一旦真实环境中是因为跨区网络抖动、锁竞争或磁盘 I/O 卡住了，盲目按 CPU 规则加核只会疯狂浪费钱却救不回延迟。Idunn 认为系统模型不能在设计期写死，必须随运行期暴露的问题动态生长：它把控制器底层的性能模型显式化，实时监测实际延迟与模型预期的偏差；当偏差持续扩大时，先触发 AI Agent 进行在线止血以保住 SLO，随后在离线分析监控指标定位“漏掉的关键变量”（例如网络带宽或某个隐含队列），将其补充进控制器的决策模型中，把冗余分配的资源重新回收。
3. **关键结论**
   在主流微服务基准应用上的测试表明，Idunn 相比两款最先进的资源控制器，将 SLO 违约次数减少了 27–37 倍；在对比其中 SLO 违约较少的那款控制器时，还能额外节省 46% 的 CPU 核心消耗。
4. **背景地位**
   将 Agent 的因果排查能力与经典反馈控制理论结合，解决了云原生资源控制器（Autoscaler）长期以来“模型假设简单但线上故障千奇百怪”的结构性矛盾。
5. **落地相关性**
   高。非常契合平台工程（Platform Engineering）团队维护 K8s 自定义弹性控制器或 QoS 混部控制面时，用来防止因指标盲区导致的误扩容与资源空转。

#### 6. Panorama: Unveiling Latent Dependencies for Microservice Autoscaling via Meta-learning
- 中文译名：Panorama：通过元学习揭示微服务自动扩缩容中的隐式依赖
- 链接：https://arxiv.org/abs/2612.13727
- 作者：Zhuangbin Chen, Hongjiang Feng, Yang Liu, Juzheng Zheng, Xiaoyu He, Zibin Zheng
- 单位：中山大学（Sun Yat-sen University）
- 分类：cs.DC
- 方向标签：编排与调度 / 性能与可靠性
- 相关度：⭐⭐⭐⭐ (4/5)
1. **核心贡献**
   指出微服务自动扩缩容不应只看显式的 RPC 调用链，必须同时建模“隐式依赖”，并提出基于混合注意力与元学习的自动扩缩容框架 Panorama。
2. **原理解析**
   常规微服务 Autoscaler 往往基于调用拓扑图（Service Graph）推演扩容传导效应，即“A 调 B，所以 A 扩容时 B 也要准备扩容”。但云原生混部环境下存在大量不走直接调用的暗线干扰。作者把这些隐式依赖正式抽象为两类：一类是**资源干扰依赖（RIDs）**，比如两个毫无业务关系的 Pod 混部在同一宿主机上，共享 LLC 缓存、内存带宽或磁盘而互相拖慢；另一类是**执行阻塞依赖（EBDs）**，源于业务工作流里的时序同步或并发锁等待约束。Panorama 用混合注意力机制同时捕捉显式调用与这两类隐式依赖及时间动态，并引入元学习（Meta-learning）范式，使模型在微服务拓扑或流量模式变化时无需大动干戈重新训练即可快速自适应。
3. **关键结论**
   在 4 个代表性微服务基准测试上，Panorama 全面超越现有 SOTA 自动扩缩容基线，实现了最高 68% 的资源消耗降低，同时将平均响应时间优化了 42%。
4. **背景地位**
   为基于拓扑感知的云原生微服务弹性伸缩补上了“底层共享资源干扰”和“业务流程隐式阻塞”两块长期被忽视的拼图。
5. **落地相关性**
   高。对于运行在 K8s 混部集群上、同时使用 OpenTelemetry 采集 Trace 与节点级 cgroup/PMU 指标的团队，该建模方法有助于优化多服务协同 HPA 决策。

#### 7. Lauberhorn: Bypassing kernel bypass for flexible, ultra-low-overhead RPC
- 中文译名：Lauberhorn：绕过“内核旁路”以实现灵活且超低开销的 RPC
- 链接：https://arxiv.org/abs/2612.14617
- 作者：Pengcheng Xu, Sven Glinz, Jasmin Schult, Zikai Liu, Timothy Roscoe
- 单位：ETH Zurich【知名实验室】
- 分类：cs.OS, cs.NI
- 方向标签：容器与运行时 / 编排与调度 / 性能与可靠性
- 相关度：⭐⭐⭐⭐ (4/5)
1. **核心贡献**
   针对传统内核旁路（DPDK 等）绑核僵化、难混部与专用调度核开销大的痛点，提出与操作系统调度器深度融合的缓存一致性 SmartNIC 架构 Lauberhorn，兼具微秒级请求调度灵活性与极低 RPC 分发开销。
2. **原理解析**
   微服务和 Serverless 场景下有大量小体积 RPC，如果走传统 Linux 内核网络栈，上下文切换、DMA、协议栈解析和调度“数据中心税”极高；于是大家用内核旁路加绑核（Core Pinning）硬扛，代价是核心没法在延迟敏感型服务和后台任务间灵活混部。即便像 Caladan 这类微秒级调度器，也得专门拿出一颗宝贵的 CPU 核心死循环轮询队列来做核心重分配。Lauberhorn 另辟蹊径，基于具备缓存一致性的 SmartNIC 直接把调度策略加载到网卡侧，通过 Handler Trampoline 把一次 RPC 分发压缩到仅需 3 条 CPU 指令，并在不消耗专用 CPU 调度核的前提下，在请求粒度上协同 OS 调度器动态重分配工作核心。
3. **关键结论**
   在缓存一致性 CPU-FPGA 平台原型实测中，对于小请求，Lauberhorn 取得了比内核旁路网络低一半的延迟，同时保留了请求级调度灵活性；其按需重分配核心的速度比 Caladan 快 2 倍以上，在中位数与尾延迟上均优于现有微秒级任务调度器。
4. **背景地位**
   来自 ETH Zurich Timothy Roscoe 团队（知名系统组，Barrelfish/Enzian 等作者）。该研究对“数据中心高密度混部下究竟需要什么样的软硬件协同网络/调度接口”给出了极具前瞻性的答案。
5. **落地相关性**
   中到高。虽依赖缓存一致性互联的 SmartNIC 硬件，但其“网卡侧执行 OS 下发的轻量调度策略、替代 CPU 专核轮询”的设计对理解未来 CXL/一致性网卡与云原生 CNI/混部调度器演进很有启发。

#### 8. The Agent Runs in Ring 3: An Operating System Kernel for LLM Agents (AaOS)
- 中文译名：Agent 运行在 Ring 3：面向 LLM Agent 的操作系统内核（AaOS）
- 链接：https://arxiv.org/abs/2612.14107
- 作者：Aichun Huang, Xiang Li, Kaiwen Shen, Haixin Duan, Zheli Liu
- 单位：南开大学（Nankai University）、清华大学（Tsinghua University）
- 分类：cs.CR, cs.OS, cs.AI
- 方向标签：容器与运行时 / 沙箱隔离 / AI Infra
- 相关度：⭐⭐⭐⭐ (4/5)
1. **核心贡献**
   把 LLM Agent 彻底视作不可信的用户态（Ring 3）程序，在未修改的 Linux 上构建首个参考监控型 Agent 操作系统内核架构 AaOS，以确定性规则而非大模型文本护栏来截断间接提示词注入攻击。
2. **原理解析**
   如今多数 Agent 安全机制都像把保安塞进同一个进程内部（在 Agent 框架层做文本校验或工具拦截），不仅模型自己可能被诱导绕过，一旦调用 Shell 拉起子进程就能轻易穿透，而且外部请求发出去就收不回来了。AaOS 回归经典操作系统隔离哲学——把“安全裁判（Reference Monitor）”搬到 Agent 进程外面的 Root 守护进程与内核边界里。它由四大机制构成：一是**进程级中介**，将工具、Shell 和全部子进程牢牢关进同一受控边界；二是**事务化执行**，区分可撤销与不可撤销操作（如对外发邮件/请求），将不可撤销副作用暂存在 Outbox 中待提交确认；三是**单调缩减的能力（Capabilities）**，子任务授权只减不增；四是**污点追踪门控与落盘前哈希链审计日志**。
3. **关键结论**
   作者在 Linux 上实现了 AaOS，并用 Alloy、TLA+ 形式化验证加上模糊测试检验了 5 条安全不变量。在涵盖 3 个模型家族 5 款模型的 10 类攻击及 AgentDojo 测试中，AaOS 实现了**零攻击成功**；相比之下，无保护 Agent 攻破 25/50 次，生产级工具 Claude Code 也失守 14/30 次（即便开启严格沙箱仍会在任务中途放行不可逆请求）。
4. **背景地位**
   为容器和沙箱运行时工程师提供了一个极佳的抽象：仅靠传统的 Linux Namespace/seccomp 容器沙箱防不住“被注入后合法滥用已有权限”的 Agent，需要结合事务 Outbox 与污点/能力边界的运行时架构。
5. **落地相关性**
   高。可在现有容器运行时（runc/Kata）或 Agent Sidecar 代理中借鉴其“不可逆副作用 Outbox 暂存 + 进程树统一能力收缩”的拦截模式，且基于标准 Linux 实现，无需魔改内核。

#### 9. Tandem: Keeping Every Agent Program Fast with Program-Aware KV Reuse
- 中文译名：Tandem：基于程序感知 KV 复用的全链路 Agent 服务加速系统
- 链接：https://arxiv.org/abs/2612.14344
- 作者：Karthik Namboori, Agrim Bari, Dhruv Deshmukh, Anjaly Parayil, Ankur Mallick, ..., Saravan Rajmohan 等
- 单位：Microsoft M365 Research【工业界】
- 分类：cs.DC, cs.OS
- 方向标签：编排与调度 / AI Infra
- 相关度：⭐⭐⭐⭐ (4/5)
1. **核心贡献**
   面向多轮“LLM 请求 + 工具调用”交织而成的完整 Agent 程序（Program），提出统一协调网关路由、实例调度、准入控制和共享 CPU KV 池的推理服务系统 Tandem，避免长尾任务反复挨饿并支持 SLA 分级。
2. **原理解析**
   用户用 Agent 时等的是整条工作流（Program）跑完，而不是单次 Token 响应。但在高并发下，一个多轮 Agent 上下文越滚越大，如果网关路由器、单实例调度器和 KV 缓存各自为政，经常出现局部 KV 命中率看起来很高，却总有倒霉的 Agent 程序被不断抢占或反复重算而拖成超长尾延迟。Tandem 让全局路由器和各个推理实例调度器共享同一套排序规则：**按“未命中缓存的 Prompt 长度 ÷ 服务等级权重（如 Premium/Standard）”排序**——这样路由器派单时就能预判实例侧接下来会先调度谁，既保证 VIP 优先又不会完全饿死普通任务。同时，它用程序级准入控制限制显存内卷，并感知程序状态来管理跨实例共享的写回式（write-back）CPU KV 缓存池。
3. **关键结论**
   在两套编码 Agent 轨迹和两款 LLM 上的高负载评估显示，Tandem 将最大程序完成时间缩短了 1.8–4.9 倍，将最老未完成程序的等待年龄降低了 1.7–7.7 倍，同时完成的程序总数比各指标上的最优基线多出 3%–65%。
4. **背景地位**
   来自微软 M365 Research，代表了 LLM Serving 从“单请求优化”走向“多轮 Agent 会话/程序生命周期（Program-level）端到端编排”的重要演进。
5. **落地相关性**
   高。对于正在 K8s 上搭建 LLM Gateway（如 Envoy AI Gateway / vLLM Router）并支持多租户 SLA 分级的团队，其“路由器与后端共享排序函数 + 会话级准入防显存抖动”是非常实用的架构模式。

#### 10. Clasp: Communication-Layer Address-Stable Pooling for Colocated RL Post-Training
- 中文译名：Clasp：面向共置强化学习后训练的通信层地址稳定显存池化框架
- 链接：https://arxiv.org/abs/2612.14743
- 作者：Ziqian Liu, Xuan Zhang, Zhaoyi Li, Qihang Liu, Junhao Yang, ..., Yiming Qiu 等
- 单位：香港大学（The University of Hong Kong）、腾讯（Tencent）【工业界】等
- 分类：cs.DC
- 方向标签：AI Infra / 容器与运行时
- 相关度：⭐⭐⭐⭐ (4/5)
1. **核心贡献**
   针对推理（Rollout）与训练共置同一批 GPU 的 RL 后训练场景，提出透明的通信内存虚拟化框架 Clasp，在阶段切换时卸载并回收空闲通信缓冲区显存，同时保持虚拟地址与远程访问密钥不变。
2. **原理解析**
   在 DeepSeek-R1 这类大模型的 RL 后训练（如 GRPO/PPO）里，为了省卡，通常让 Rollout 推理和策略模型训练轮流复用同一组 GPU（Colocated 模式）。但大家往往只记得卸载权重和 KV Cache，却忽略了集合通信库（NCCL/RDMA 等）预分配的缓冲区动辄占掉好几个 GB 显存，而且在另一阶段完全闲置！更麻烦的是，RDMA 和通信环路把物理显存地址与 Remote Key（rkey）死死绑在了一起，不能直接 `cudaFree` 掉，否则恢复时整个通信域都要重建。Clasp 通过底层的通信内存虚拟化破解了这一死结：阶段切换时把空闲通信缓冲区的底层物理显存释放腾出给计算用，却把虚拟地址空间和远程访问句柄原地“锁住”不动，并用批量管理降低卸载和恢复开销，对上层 RL 框架完全透明。
3. **关键结论**
   在多类 RL 后训练负载下，Clasp 成功回收了超过 95% 的空闲通信缓冲区显存，端到端 RL 后训练吞吐相比代表性基线最高提升至 2.49 倍。
4. **背景地位**
   由港大与腾讯联合提出，精准打击了当前最火的大模型 RL 后训练共置架构中“通信内存成为隐形显存黑洞”的痛点，是对 GPU 虚拟内存与 RDMA 内存注册机制的一次漂亮协同。
5. **落地相关性**
   高。如果你所在团队正在 GPU 集群上运行 veRL、OpenRLHF 等共置 RL 训练框架并受困于显存碎片和 OOM，Clasp 的思路可直接指导底层通信显存池优化。

#### 11. Two Birds, One Pass: Unified Prefill and Decode Routing for PD-Disaggregated LLM Serving
- 中文译名：一石二鸟：面向 PD 分离 LLM 服务的统一 Prefill 与 Decode 路由框架
- 链接：https://arxiv.org/abs/2612.14893
- 作者：Tiancheng Zhang, Yunfeng Zhao, Cheng Zhang, Xiaofei Wang
- 单位：天津大学（Tianjin University）
- 分类：cs.DC
- 方向标签：编排与调度 / AI Infra
- 相关度：⭐⭐⭐⭐ (4/5)
1. **核心贡献**
   提出 PD 分离推理架构下的统一路由框架 Prism，仅用一次极轻量的 Prefill 侧单次前向计算，同时提取出服务于 Prefill 路由的语义表征与服务于 Decode 路由的输出长度预测信号。
2. **原理解析**
   Prefill-Decode（PD）分离已经成为大模型生产集群的标配，但网关路由非常割裂：Prefill 实例路由要在“复用已缓存前缀（KV Cache 亲和）”与“防止单点过载”之间走钢丝，而用传统前缀树匹配又慢又耗内存；Decode 实例路由更头疼，不知道请求最终会吐多少个 Token，盲目派发很容易把某台 Decode 机器的显存塞爆产生拥塞。Prism 巧妙借用了 Prefill 阶段本身要做的轻量单步前向计算，从中同时吐出两个信号：一个紧凑的语义向量用于与各 Prefill 实例摘要做匹配，兼顾前缀缓存命中与负载均衡；另一个输出长度预测值用于指导 Decode 路由器把长短生成请求合理铺排到异构 Decode 实例上，提前避开显存拥塞。
3. **关键结论**
   在两款 LLM、两类工作负载和三种主流路由基线上的实验表明，Prism 相比前缀感知基线大幅降低了网关路由自身开销，同时保持了极高的 KV Cache 复用率；在高并发服务压力下，Prism 将端到端 P99 尾延迟最高降低了 95.7%。
4. **背景地位**
   紧扣 PD 分离架构的分布式推理网关演进趋势，把原本独立的“Prefill 缓存路由”与“Decode 显存感知负载均衡”整合进了同一个轻量预测流水线。
5. **落地相关性**
   高。对基于 K8s 部署 PD 分离集群（如 Mooncake / DistServe / vLLM Disaggregated）并研发智能推理路由器的工程团队具有直接参考价值。

#### 12. UnifiedKV: Cross-Phase KV Pooling for Disaggregated Sparse LLM Serving
- 中文译名：UnifiedKV：面向分离式稀疏 LLM 服务的跨阶段 KV 池化系统
- 链接：https://arxiv.org/abs/2612.15197
- 作者：Jiazhi Mi, Zicong Hong, Jian Lin, Ye Yang, Jiawei You, ..., Song Guo 等
- 单位：香港科技大学（HKUST）、EPFL、马来西亚理科大学（USM）、中国科学技术大学（USTC）、腾讯（Tencent）【工业界】
- 分类：cs.DC
- 方向标签：AI Infra / 性能与可靠性
- 相关度：⭐⭐⭐⭐ (4/5)
1. **核心贡献**
   针对原生稀疏注意力大模型在 PD 分离下的“Decode 侧 HBM 容量墙”瓶颈，提出跨阶段 KV 内存池系统 UnifiedKV，在保持计算分离的同时，让 Decode 借用同 NVLink 域内 Prefill GPU 的空闲 HBM 存放冷 KV 页。
2. **原理解析**
   原生稀疏注意力虽然每步只挑一部分历史 KV 来算，但为了下次还能挑到任何历史位置，全量 KV 还是必须乖乖驻留着。在 PD 分离架构里，这导致 Decode 节点的 HBM 远早于算力先被塞满；而如果卸载到主机内存，慢速 PCIe 又会直接卡在 Decode 关键路径上。作者观察到 Prefill 和 Decode 节点的显存压力正好互补：Prefill GPU 处理活跃请求其实占不了多少 HBM，且前缀缓存可以异步放主机内存，手里攥着大把空闲 HBM！于是 UnifiedKV 把配对的 Prefill 与 Decode GPU 放在同一个 NVLink 域内，计算上依然保持 PD 分离互不干扰，但内存上把“热稀疏 KV 页”留在 Decode 本地 HBM，把“冷 KV 页”池化到 Prefill 节点的空闲 HBM 中，并用逐层块管理、容量感知调度以及与本地计算重叠的 NVLink Switch 拉取核，把跨卡拿 KV 的延迟掩盖在本地注意力计算背后。
3. **关键结论**
   在三款前沿稀疏注意力 MoE 模型与长上下文 Agent 负载上的评测显示，UnifiedKV 在满足 SLO 的有效吞吐（goodput）上，比纯 HBM 的 vLLM 提升 1.49–1.77 倍，比主机内存卸载方案 HiSparse 提升 1.51–1.70 倍；在更严苛的延迟 SLO 约束下，相对 HiSparse 的优势扩大至最高 5.30 倍。
4. **背景地位**
   由港科大与腾讯等合作提出，打破了传统 PD 分离“不仅计算隔离、显存池也完全割裂”的刻板设计，充分利用了超节点（NVLink Domain）内部的显存互补红利。
5. **落地相关性**
   高。随着超节点形态（如 NVL72 / 同机多卡 NVLink 全互联）成为长上下文 Agent 推理主流载体，这种“计算解耦、域内显存池化”的拓扑编排思想对 K8s GPU 拓扑调度（Topology Manager / DRA）很有指导意义。

---

### 其他论文（相关度 ≤2）

> 注：今日候选池中共有 85 篇论文；除上述 12 篇外，另有若干 AI Infra 训练/推理内核优化及虚拟化论文（如 **DModel**、**LigerMoE**、**Allotrope**、**CARTA**、**TimelyRT**、**MintZero**、**PressureCache**、**Lodger**、**CCAnest**、**C-Spinlock**、**Holt** 等）因篇幅上限（12 篇）未在正文展开精读，与其余低相关论文一并按来源分类索引如下，方便按需查阅。

#### cs.DC（Distributed, Parallel, and Cluster Computing）
- [2612.15224](https://arxiv.org/abs/2612.15224) **DModel: Scheduling Communication-Computation Overlap for Hybrid-Parallel Foundation Model Training**（Shanghai Innovation Institute）：面向 FSDP2+EP+CP 混合并行的通信-计算重叠调度框架，千卡扩展率达 94.8%，比 Megatron-LM 提速 2.58–2.64 倍（高价值 AI Infra 候补）。
- [2612.13720](https://arxiv.org/abs/2612.13720) **LigerMoE: Efficient Expert Parallelism via Warp-Specialized Communication-Compute Fusion**（LinkedIn【工业界】）：基于 Warp 专业化与 RDMA 的前向/反向融合 MoE 内核，支持 CUDA Graph，8xH100 端到端训练步时缩短 57%（高价值 AI Infra 候补）。
- [2612.14381](https://arxiv.org/abs/2612.14381) **CARTA: Coordinating Session Admission, Context Compaction, and Cache Eviction for Memory-Constrained LLM Agent Serving**（Stony Brook / NYU）：在 vLLM 中协同会话准入、上下文压缩与 KV 驱逐，内存受限下吞吐提升 14–32%（高价值 AI Infra 候补）。
- [2612.14413](https://arxiv.org/abs/2612.14413) **TimelyRT: Compiling LLM Serving Engines with Explicit Time**（北京大学）：用显式逻辑时间消除 Host 调度器与 Runner 割裂的推理引擎编译器，吞吐比 vLLM/SGLang 最高高出 1.85 倍（高价值 AI Infra 候补）。
- [2612.13943](https://arxiv.org/abs/2612.13943) **Understanding the Effectiveness and Limitations of Resource-Aware Routing in LLM Serving**（Kennesaw State Univ.）：通过 PressureCache 实验评估外部 CPU 争抢下的资源感知路由效果与 P95 延迟波动陷阱（高价值候补）。
- [2612.15016](https://arxiv.org/abs/2612.15016) **Multi-LoRA Training: Synchronization Is All Devices Don't Need**（Mind Lab）：MintZero 无跨卡集合同步的多租户并发 LoRA 微调系统，异步卸载梯度至 Host 内存（高价值 AI Infra 候补）。
- [2612.15270](https://arxiv.org/abs/2612.15270) **Verifying Distributed Systems with Self-Checking Workloads**（MIT CSAIL【知名实验室】/ NYU）：Holt 框架利用 AI Agent 为 Go 分布式系统（含 etcd 生产 Raft 库）自动构造可机检线性一致性证明。
- [2612.14951](https://arxiv.org/abs/2612.14951) **SmartNIC-Accelerated Object Access for Distributed NVMe Storage**：CONVA 在 FPGA SmartNIC 上绕过 Host CPU 直通 NVMe 对象存储，MoE 推理耗时降高达 26%。
- [2612.14635](https://arxiv.org/abs/2612.14635) **WattDelta: Power-Aware Speedup Prediction for GPU Kernels and Schedules**：建模 GPU 板卡功耗墙与固件动态调频对算子组合与调度排序的影响，预测误差低至 0.4%。
- [2612.15211](https://arxiv.org/abs/2612.15211) **Dynamic-USP: Breaking the EP-Aware Compute-Memory-Communication Impossibility in Variable-Length Multimodal DiT Training**：面向变长多模态 DiT 训练的确定性 2D 序列并行与 EP 联合调度器。
- [2612.13730](https://arxiv.org/abs/2612.13730) **KTransformers-FineTune: Beyond Offload with Layout-Aware and Schedule-Optimized Heterogeneous MoE Fine-Tuning**：CPU-GPU 协同计算微调框架，仅用 10 GB 显存即可微调 671B DeepSeek 模型。
- [2612.13719](https://arxiv.org/abs/2612.13719) **MoEWeaver: Efficient and Accurate MoE Inference on Resource-Constrained Devices**：将 MoE 拆分为 GPU 共享基底与 CPU 稀疏增量以优化边缘端推理。
- [2612.14885](https://arxiv.org/abs/2612.14885) **Ferry: Coordinated Expert Movement in Lossless Batched MoE Offloading**：协同预取缓存与压缩传输的批处理无损 MoE 卸载系统。
- [2612.15161](https://arxiv.org/abs/2612.15161) **Expert Tiering on Unified Memory: Running a 188 GB Mixture-of-Experts Model on a 128 GB GPU Workstation**：在 128 GB DGX Spark 统一内存加 SSD 上运行 188 GB MoE 模型的单副本分级缓存。
- [2612.14411](https://arxiv.org/abs/2612.14411) **StateCake: Compiling Versioned Recurrent State for Branched LLM Inference**：针对循环状态模型分支推理的树形版本化显存管理与编译器。
- [2612.14422](https://arxiv.org/abs/2612.14422) **Rhapsody: Efficient LLM Decoding at Scale via GPU-CSD Orchestration**：GPU 与计算存储设备（CSD）协同加速百万上下文稀疏注意力解码。
- [2612.15144](https://arxiv.org/abs/2612.15144) **Stochastic selection and memory-aware decomposition for optimization-based workflow placement in serverless computing**：边缘 Serverless 工作流的随机路由与内存感知分解放置优化。
- [2612.14019](https://arxiv.org/abs/2612.14019) **KVBytePack: Diagnosing Byte-Level Prompt-Cache Breaks and Modeling Byte-Exact KV-Cache Compression**：诊断并修复多轮 Agent 序列化细节破坏 Prefix Cache 的工具及 KV 压缩编码。
- [2612.13901](https://arxiv.org/abs/2612.13901) **ELIAS: Efficient LLM Inference via Adaptive Speculative Decoding in the Collaborative Edge-Cloud Continuum**：边云协同自适应投机解码优化系统。
- [2612.14517](https://arxiv.org/abs/2612.14517) **Armint: Efficient INT8 Transformer Training on LineShine's Many-Core Armv9 CPUs**：面向 Armv9 LX2 CPU（SME 扩展与 HBM/DDR 分层内存）的 INT8 Transformer 训练系统。
- [2612.14014](https://arxiv.org/abs/2612.14014) **BitExact LLM: Cross-Hardware Bit-Identical BF16 Inference with Cryptographic Execution Receipts**：利用定点数分解与密码学回执实现跨 GPU/CPU 比特级一致推理。
- [2612.13771](https://arxiv.org/abs/2612.13771) **Async Attention**：将长上下文解码的注意力计算异步延迟至后续步骤，降低关键路径延迟。
- [2612.14823](https://arxiv.org/abs/2612.14823) **Pylon: Exploiting Video Codec Structure for Efficient Agentic Video Analytics**：利用视频编解码关键帧与残差结构共享并发 VLM Agent 视频分析计算。
- [2612.15467](https://arxiv.org/abs/2612.15467) **MixLoop: Mixed-Depth Serving of Looped Language Models via Model-System Co-Design**：面向异构计算预算的循环语言模型混深服务与循环级调度系统。
- [2612.13716](https://arxiv.org/abs/2612.13716) **SCRIBE: A Source-Cumulative Retrospective Incident-Briefing Engine for Automated Postmortem Generation**：基于多源故障证据（会议转录、聊天记录）自动生成云运维复盘报告的 Agent 流水线。
- [2612.13717](https://arxiv.org/abs/2612.13717) **Pokee-Isaac 28B: A 10M-Token Context Efficient Agentic Model**：支持 10M 上下文、可在单卡 B200 本地部署的 28B Agent 模型。
- [2612.13714](https://arxiv.org/abs/2612.13714) **Distributed Runtime Monitoring with Aggregate Computing on Mobile Devices**：基于智能手机蓝牙聚合计算的分布式时空运行时监控。
- [2612.13860](https://arxiv.org/abs/2612.13860) **Balancing Performance and Memory: Investigating Compression Trade-offs for Stream Aggregates**：流处理窗口聚合状态的自适应内存压缩权衡研究。
- [2612.14582](https://arxiv.org/abs/2612.14582) **QUEST: Quantum-inspired Energy- and AoI-Aware Task Scheduling in Edge-Cloud Continuum**：边云协同中基于量子启发 NSGA-III 与 DVFS 的能耗及信息年龄感知调度。
- [2612.14660](https://arxiv.org/abs/2612.14660) **Dynamic Barriers with Idle Time: Coordinating Explicit Phase Transitions under Dynamic Membership**：支持长空闲期与动态成员并发 GC 安全点的动态屏障同步原语。
- [2612.14720](https://arxiv.org/abs/2612.14720) **NAFU: A Principled Difficulty-Calibrated Framework for Adaptive Federated Unlearning**：难度校准的自适应联邦遗忘学习框架。
- [2612.13770](https://arxiv.org/abs/2612.13770) **GPU-Accelerated Linear Solvers for Implicit Multibody Dynamics**：Project Chrono 中 GPU 稀疏直接求解器 cuDSS 与 CPU Pardiso 性能对比。
- [2612.14070](https://arxiv.org/abs/2612.14070) **CoINA: Bridging Privacy and Performance in Multi-Domain Service Function Chain Partitioning with Communication-Native Attention**：多域 6G 网络服务功能链划分中的隐私保护分布式注意力框架。
- [2612.14117](https://arxiv.org/abs/2612.14117) **NETSTOP: Network-Aware Test-Time Scaling for LLM Reasoning at the Edge**：边缘端推理基于带宽与信息流速动态决定何时上送云端大模型的最优停机框架。
- [2612.14667](https://arxiv.org/abs/2612.14667) **Enhancing Multimodal Emotion Recognition with Swin Transformers and Dynamic Weighted Gating for Federated Learning on Edge Devices**：边缘设备多模态情感识别联邦学习框架。
- [2612.14697](https://arxiv.org/abs/2612.14697) **Performance Analysis and Optimization for a Multi-tasking Federated Learning Framework**：多任务联邦学习框架 FedSAP 在异构边缘设备上的性能分析与优化。
- [2612.14826](https://arxiv.org/abs/2612.14826) **A Morton-Freudenthal-Kuhn space-filling curve for hybrid adaptive mesh refinement**：面向超算混合自适应网格加密的通用空间填充曲线实现。

#### cs.OS（Operating Systems）
- [2612.14202](https://arxiv.org/abs/2612.14202) **Unifying Mixed-Precision KV Cache Policies for LLM Serving with Allotrope**（HKU / SYSU）：面向 vLLM 与 SGLang 的混合精度 KV Cache 统一虚拟页表与 Slab 存储层，吞吐比 FP8 基线高 3.81 倍（高价值候补）。
- [2612.14113](https://arxiv.org/abs/2612.14113) **Lodger: Cutting the Memory Management Overhead of Shared Virtual Addressing**（UT Austin）：通过 IOMMU 追踪设备实际使用的页减少 GPU/加速器共享虚拟寻址（SVA）的页表失效与换出开销（高价值 OS/GPU 候补）。
- [2612.14153](https://arxiv.org/abs/2612.14153) **Nested Virtualization for Arm CCA**：CCAnest 通过嵌套虚拟化在 Arm CCA Realm 内透明运行 pKVM/KVM 等传统机密虚机管理程序。
- [2612.14544](https://arxiv.org/abs/2612.14544) **Efficient Spinlocks for Confidential Virtual Machines**：C-Spinlock 利用安全 TSC 在不信任宿主机的多租户 CVM 内缓解锁抢占开销，性能提升高达 15.6 倍。
- [2612.14219](https://arxiv.org/abs/2612.14219) **TMerge: Serializable Execution for Concurrent AI Agents at Parallel Speed**（UCSD）：隔离虚拟化工作区并发运行多 Agent 任务并通过“重放工具调用+复用未变模型输出”实现可串行化合并。
- [2612.15274](https://arxiv.org/abs/2612.15274) **Authorizing Agent Tool Calls on Clean Model State**：Escrow 在 SGLang/vLLM 服务层利用未接触不可信数据前的干净状态分叉校验工具调用目标以防御提示词注入。
- [2612.14674](https://arxiv.org/abs/2612.14674) **FTCertQOS - A verified operating system for fault-tolerant quantum computers**：基于 Lean 形式化验证的容错量子计算机微内核操作系统。
- [2612.15415](https://arxiv.org/abs/2612.15415) **Gluttony: Safely Feeding the Hubris Embedded Kernel a Second Core**：在不破坏同步阻塞 IPC 语义的前提下将单核嵌入式微内核 Hubris 演进为多核架构。
- [2612.14015](https://arxiv.org/abs/2612.14015) **A Historical Evaluation of Main Memory Acquisition across Two Generations of Hardware and Software**：跨越 DDR3/Win7 与 DDR4/Win10 两代软硬件的易失性内存取证对比研究。
- [2612.14171](https://arxiv.org/abs/2612.14171) **A Runtime Multiprogramming Approach for Neutral Atom Quantum Computers**：面向中性原子量子计算器的运行时多道程序比特放置与路由系统。
- [2612.14534](https://arxiv.org/abs/2612.14534) **Mentaid OS: a declarative architecture for wearable embedded systems**：面向可穿戴健康实验设备的声明式嵌入式固件生成框架。

#### cs.PF（Performance）
- [2612.14168](https://arxiv.org/abs/2612.14168) **LePallas: Lean-Assisted Formal Verification of TPU Pallas Kernels**：使用 Lean 4 在 Mosaic MLIR 层对 TPU Pallas 算子的分块安全、DMA 竞争与 JAX 功能等价性做形式化验证，在开源算子中发现几十例真实缺陷。
- [2612.13725](https://arxiv.org/abs/2612.13725) **EdgeEnergyBench Technical Report: Power-Trace Alignment and Energy-Efficiency Analysis for Heterogeneous Mobile SoCs**：异构移动 SoC 端侧 AI 能耗基准与功耗轨迹对齐剖析工具 EEProfiler。
- [2612.13748](https://arxiv.org/abs/2612.13748) **Performance Evaluation of Multiple-Precision Floating-Point Basic Linear Algebra Computations Optimized for Arm CPUs**：基于 Arm Neon 与 SVE2 指令集加速多精度线性代数计算的性能评测。
- [2612.13986](https://arxiv.org/abs/2612.13986) **MaxSim Is Not One Function: LIRK-Bench, a Benchmark of CPU Late-Interaction Kernels for ColBERT-Style Reranking**：针对 ColBERT 重排算子各 CPU 内核实现差异与正确性缺陷的基准评测 LIRK-Bench。
- [2612.14076](https://arxiv.org/abs/2612.14076) **Evaluating Vector Search at Fixed Retrieval Quality: A Cross-Architecture CPU Benchmark of ANN Libraries**：在固定端到端检索质量下跨 x86/ARM 对比 FAISS、hnswlib、DiskANN 等向量检索引擎。
- [2612.14123](https://arxiv.org/abs/2612.14123) **Physics-based Analytical+Neural Model of Current-based CiM Arrays for Rapid DNN Accuracy Evaluation and Design Space Exploration**：用于存内计算（CiM）阵列非理想特性快速评估与设计空间探索的物理混合神经网络模型 PHASE。

#### cs/new 关键词补充（非 cs.DC/OS/PF 主类）
- [2612.15049](https://arxiv.org/abs/2612.15049) **KFC: A Language and Compiler for Overlapping Compute and I/O on Hybrid HBM-HBF GPUs**（cs.PL / cs.AR）：针对高带宽闪存（HBF）与 HBM 混合 GPU 封装的编译器与调度器，通过逻辑 I/O 调度与页-Bank 映射解耦，显著缓解 KV 写入阻塞权重读取导致的 p99 TPOT 恶化。
- [2612.13790](https://arxiv.org/abs/2612.13790) **BiTonic: Unlocking NVFP4 KV Cache for Long-Context LLM Decoding on FP8 Tensor Cores**（cs.AR）：面向 Hopper FP8 Tensor Core 的 NVFP4 KV Cache 在线分页打包与寄存器直连反量化流水线，集成至 vLLM 后峰值的输出吞吐提升 1.83–2.07 倍。
- [2612.15332](https://arxiv.org/abs/2612.15332) **Minute-Scale Forecasting of AI Data-Center Power and Cooling Load Using GPU-Level Telemetry**（cs.LG）：利用 MIT Supercloud GPU 级遥测数据做分钟级 AI 数据中心电力与制冷负载自下而上预测。
- [2612.13965](https://arxiv.org/abs/2612.13965) **Aldebaran: Algorithm-system Co-design via Micro-cluster Balancing and Adaptive Query Searching for Retrieval-Augmented Generation**（cs.AI）：通过微聚类均衡分区消除 RAG 分布式向量库长尾等待并自适应调整查询深度。
- [2612.14035](https://arxiv.org/abs/2612.14035) **Mutation Testing and Fuzzing at Scale: Growing the WebGPU Conformance Test Suite**（cs.SE）：结合变异测试与模糊测试大规模补全 WebGPU 一致性测试集。
- [2612.14209](https://arxiv.org/abs/2612.14209) **Budget-Conditioned Operator Scheduling for Language Model Program Search**（cs.AI）：受 Token 与请求预算约束的语言模型程序搜索算子调度策略。
- [2612.14237](https://arxiv.org/abs/2612.14237) **Rolling KV Caches for Efficient Streaming Inference of Time-Series Foundation Models**（cs.AI）：用于时序基础模型流式推理的环形缓冲区滑动 KV Cache，降低延迟 5.2–6.6 倍。
- [2612.14343](https://arxiv.org/abs/2612.14343) **FreshDebt: Freshness-Aware Scheduling for Shared Feature Pipelines**（cs.LG）：面向共享特征流水线的数据新鲜度感知任务调度器。
- [2612.14433](https://arxiv.org/abs/2612.14433) **Same Checkpoint, Different Verdict: An Audit of How Forgetting Is Evaluated**（cs.LG）：审计现有机器遗忘评测基准因样本量偏差导致的误判问题。
- [2612.14434](https://arxiv.org/abs/2612.14434) **SATO: A Scheduling Harness for Turning SOPs into Single-Worker Work Orders**（cs.AI）：将标准操作规程转化为单工人批处理工单的 LLM 调度框架。
- [2612.14477](https://arxiv.org/abs/2612.14477) **HeteroGS : Heterogeneous GPU-DLA Acceleration for Real-Time 3D Gaussian Splatting on Edge Devices**（cs.AI）：利用 Jetson 异构 GPU+DLA 流水线加速边缘端实时 3D 高斯泼溅渲染。
- [2612.14478](https://arxiv.org/abs/2612.14478) **MatNova: Asymptotically Efficient Matrix Triple PCGs with GPU Acceleration**（cs.CR）：GPU 加速的矩阵三元组伪相关生成器（PCG）以优化安全两方计算。
- [2612.14916](https://arxiv.org/abs/2612.14916) **GEM: Revisiting GPU-Accelerated Edge-Centric Subgraph Matching on Large Graphs**（cs.DB）：基于掩码位图与前缀扫描优化的 GPU 大图子图匹配框架。
- [2612.14925](https://arxiv.org/abs/2612.14925) **DIFFSCHED: Closed-Loop Semantic Computation Scheduling for Efficient Compositional Text-to-Image Generation**（cs.CV）：面向组合式文生图扩散模型的闭环语义计算调度框架。
- [2612.15163](https://arxiv.org/abs/2612.15163) **fpsketch: GPU-friendly min-max Tanimoto similarity for count fingerprints**（cs.LG）：将分子计数指纹映射为 GPU 矩阵乘友好的稠密草图向量以加速相似度计算。
- [2612.15355](https://arxiv.org/abs/2612.15355) **GASS: Graph-Aware Sensor Scheduling for Heterogeneous Sensor Networks**（cs.LG）：面向能耗受限异构传感器网络的图感知采样调度算法。
- [2612.13784](https://arxiv.org/abs/2612.13784) **Observation Scheduling and Physical Correction for Partial Differential Equations with Sparse Data**（physics.flu-dyn）：稀疏观测下偏微分方程反演的观测调度与物理修正。
- [2612.14865](https://arxiv.org/abs/2612.14865) **VFA: Variance-Feedback Accelerator**（stat.ML）：利用层间权重方差演化自适应调整学习率的即插即用训练加速器。
- [2612.15283](https://arxiv.org/abs/2612.15283) **AI agents write the fastest GPU molecular dynamics engine**（physics.comp-ph）：多智能体并行开发出超越 OpenMM 与 cuPotential 的开源 GPU 分子动力学引擎 acemd-engine。

---

### 今日趋势小结

1. **“AI Agent 沙箱运行时”成为系统与容器领域最炙手可热的新战场**：今天单日同时出现多篇直击 Agent 执行底座的顶级工作——**Uvac** 用资源时间曲线解决沙箱高密度混部与 OOM 问题，**Yucca** 用 CXL 2.0 内存池实现 microVM 跨节点 40–90ms 分叉以支撑树搜索，**AaOS**（以及 **Escrow**、**TMerge**）则指出传统容器/沙箱边界防不住提示词注入后的合法工具滥用，推动操作系统安全原语向“进程边界 + 不可逆事务暂存 + 工作区可串行化合并”演进。对 K8s 与容器运行时工程师而言，“Agent Sandbox”正快速取代常规无状态微服务，成为推动调度器与微虚机技术革新的核心负载。
2. **资源控制器与集群调度开始引入“在线影子仿真”和“Agent 自修复模型”**：无论是阿里云百炼落地的 **ShadowSched**（旁路 CPU 影子仿真持续调优千卡调度策略），还是 UT Austin 的 **Idunn**（用 Agent 在线修补控制器漏掉的网络/锁瓶颈模型），抑或 **Panorama** 建模非调用链的资源干扰依赖，都说明传统静态规则和黑盒阈值已无法应对云原生与 AI 混部系统的复杂耦合。
3. **LLM 推理与 RL 后训练的显存池化步入“跨域借用与通信虚拟化”深水区**：单机单卡内存早已被长上下文、稀疏注意力和 Agent 多轮状态榨干。**UnifiedKV** 打破 PD 显存隔离，让 Decode 借用同 NVLink 域内 Prefill GPU 的空闲 HBM；**Clasp** 把魔爪伸向一直被忽视的“通信缓冲区显存”，实现跨阶段虚拟化腾挪；**Poppins** 则把无损压缩直接打通到 RDMA 传输与 GPU HBM 解压端以消灭 Serverless 冷启动瓶颈。底层系统工程师的发力点已全面转向跨设备内存语义打通与全链路零冗余搬运。
