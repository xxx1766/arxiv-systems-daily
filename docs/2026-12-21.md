## arXiv 系统方向日报 · 2026-12-21

### 今日概览

- **抓取范围**：`cs.DC`（30 篇）、`cs.OS`（9 篇）、`cs.PF`（9 篇）及 `cs/new` 关键词补充（19 篇），跨分类去重后共 62 篇候选（已排除 Replacements；对应 arXiv 当前最新挂出列表，与 12 月 17 日日报无重合）。
- **入选深读**：12 篇（8 篇 5 分、4 篇 4 分，涵盖 WebAssembly 策略安全沙箱、eBPF + MPK 可扩展 NUMA 调度、Agent 进程 cgroup 生命周期内存治理、MoE 专家并行方差负载均衡、GPU-RNIC 通信解耦、vLLM/SGLang 前缀缓存抖动控制与工具等待期调度、分布式训练卡死检测及多租户 KV 侧信道安全）。
- **今日必读**：
  1. **ELSA**: 上海交大陈海波团队推出无人工介入的系统策略在线进化运行时，以 Lean 4 证明决策检查器配合定制 WebAssembly 沙箱（仅 3%–6% 隔离开销），在 CacheLib 与 Megatron-LM Context Parallelism 上实现亚毫秒切换，训练加速最高达 1.94 倍。
  2. **autonuma_ext**: Inria 团队利用硬件 Memory Protection Keys（MPK）将传统盲扫页表替换为仅针对跨节点访问的即时缺页信号，结合 eBPF 可扩展策略实现高效 NUMA 内存迁移与副本调度，并行程序提速 1.21–1.51 倍。
  3. **Agent Concurrency Beyond Paging**: 基于 12 个开发者环境、连续 15 天的 cgroup 采样观测，在 Agent 生命周期层协同闲置压缩、进程冻结换出与基于 Transcript 的休眠回收，削减 74.8%–83.6% 常驻内存占用。
  4. **Cov-EPLB**: 南洋理工、Inferact（vLLM 商业化团队）与北大合作，针对 MoE 专家并行中“同卡并发激活专家”引起的二阶步间抖动提出协方差感知负载均衡（已合入 vLLM PR #71797），在 8× B200 上逼近理论最优。
  5. **DIC**: 百度与北邮等团队通过 64B CORD 描述符与网卡本地执行器将 GPU 主动发起的 RDMA 通信与 RNIC 厂商私有 WQE 接口彻底解耦，400 Gb/s FPGA RNIC 实测小消息延迟优于厂商 IBGDA（20.3 µs vs 26.4 µs）。
  6. **ToolKV & Prefix-Cache Thrashing**: 中科大面向编程式工具调用在 vLLM+LMCache 中重叠工具等待与双阶段 KV 恢复，平均服务耗时降 34.1%–47.9%；Iowa State 团队则在 SGLang/vLLM 上严格证明并消除了多轮 Agent 突发的 Prefix Cache 抖动雪崩。

---

### 逐篇解读

#### [1]. Let It Go: Reliable Online Evolution of System Policies with Humans Out of the Loop
- 中文译名：放手演化：无人工介入的可靠系统策略在线演进
- 链接：https://arxiv.org/abs/2612.28558
- 作者：Jiahao Zhou, Chengliang Lin, Mingkai Dong, Haibo Chen
- 单位：Shanghai Jiao Tong University（上海交通大学 IPADS 实验室【知名实验室】）
- 分类：cs.OS, cs.LG
- 方向标签：容器与运行时 / WebAssembly 沙箱 / 操作系统与 AI Infra 策略演化
- 相关度：⭐⭐⭐⭐⭐ (5/5)
1. **核心贡献**
   针对大模型自动合成系统策略“不敢直接上生产、仍需人工 Code Review”的卡点，提出全自动无人工介入的在线策略演进运行时 **ELSA**——用“机制层决策校验器（Lean 4 形式化证明）+ 策略定制化 WebAssembly 沙箱 + 旁路进化与在线状态迁移”取代对易变策略代码的整段形式化验证。
2. **原理解析**
   在内核调度、缓存淘汰或分布式训练并行策略中，如果让 LLM 直接改写 C/C++ 热路径，哪怕出现一次数组越界或非法决策就可能拖垮整个节点。ELSA 沿用了操作系统最经典的“**策略与机制分离（Policy-Mechanism Separation）**”：把系统抽象为一个只看策略返回值的固定机制，既然机制边界是固定的，只需要在上线前用 **Lean 4** 一次性形式化证明机制层“决策检查器（Checker）”的充要正确性即可。策略代码本身则在**面向策略定制的 WebAssembly（Wasm）沙箱**中运行——如果 Wasm 沙箱抛出故障或返回非法决策，Checker 瞬间拦截并回退到默认兜底策略。为了避免通用 Wasm 沙箱高达 13%–141% 的运行开销拖慢热路径，ELSA 对沙箱做了针对性裁剪；同时在旁路采集线上采样流量持续进化新策略，切换时还由 LLM 生成“状态迁移函数”，确保缓存热度等运行态不因换策略而冷启动清零。打个比方，这就像在 K8s 调度器插件或 Envoy Wasm Filter 外面套了一层经过数学证明的 Admission Webhook 安检门：插件内部可以自由热更新，但任何越权或非法调度建议都会在落地前被 0 毫秒拦下。
3. **关键结论**
   - 在 **CacheLib** 缓存系统上，ELSA 最高降低 **15.8%** 缓存未命中率，固定负载命中率提升达 **3.78 个百分点**，在多周负载漂移下仍提升 **1.03–1.76 个百分点**；状态迁移机制使策略切换后的命中率较无迁移提升 **3.95 个百分点**，切换停顿维持在**亚毫秒级**。
   - 在 **Megatron-LM Context Parallelism（上下文并行）**上，在线演进策略使 Attention 加速 **1.20–1.92 倍**、端到端训练加速 **1.27–1.94 倍**。
   - 定制 WebAssembly 沙箱相比原生 C 仅引入 **3%–6%** 隔离开销，远低于通用 Wasm 的 **13%–141%**。
4. **背景地位**
   当前学术界正热衷于用 LLM 为 Linux `sched_ext`、缓存淘汰和 AI 并行策略生成调度代码，ELSA 把“LLM 策略生成”真正推过了“生产安全可用”的最后一道门槛，兼具形式化验证深度与系统工程质感。
5. **落地相关性**
   极高。无论是云原生网关/K8s 调度器扩展插件的 Wasm 沙箱裁剪，还是大模型训练框架（Megatron-LM）与分布式缓存中间件在线自适应调优，都可直接借鉴其“Lean 4 固定边界校验 + 轻量化 Wasm 隔离 + 状态平滑迁移”的三段式架构。

#### [2]. autonuma_ext: Memory Protection Keys as an Immediate Signal for Extensible NUMA Balancing
- 中文译名：autonuma_ext：以内存保护键（MPK）作为可扩展 NUMA 均衡的即时触发信号
- 链接：https://arxiv.org/abs/2612.28865
- 作者：Jean-Pierre Lozi, Yu Liang, Julia Lawall
- 单位：Inria, Paris, France（法国国家信息与自动化研究所【知名实验室】）
- 分类：cs.OS
- 方向标签：操作系统内核 / eBPF 可扩展性 / NUMA 内存管理
- 相关度：⭐⭐⭐⭐⭐ (5/5)
1. **核心贡献**
   提出利用 CPU 硬件特性 **Memory Protection Keys（MPK）** 彻底取代 Linux 原生 AutoNUMA 的周期性盲扫缺页机制，做到“本地 NUMA 访问零缺页、跨节点远程访问即时触发精确缺页”，并构建基于 **eBPF** 的可扩展 NUMA 均衡器 `autonuma_ext`。
2. **原理解析**
   在多路服务器（以及未来大规模 CXL 异构内存池）上运行高并发容器时，线程如果跨 Socket 访问远端内存会带来严重的带宽和延迟惩罚。Linux 内核现有的 AutoNUMA 为了抓出“放错位置的页面”，只能定期把进程的一部分内存页强行标记为不可访问（PROT_NONE）来“钓鱼执法”——不管访问来自本地还是远端都会触发缺页异常（Page Fault）。这不仅会拖慢正常本地访问，还因为担心开销过大被迫限制扫描速率，导致发现一个错位页往往要等上**几十秒**。`autonuma_ext` 巧妙利用硬件自带的 **MPK** 给不同 NUMA 节点的内存打上对应的“颜色标签（Protection Key）”：线程在哪个节点运行，内核就只放行该节点对应 Key 的权限。这样一来，本地访问全程无痛零开销，只有线程真正踩到远端节点页面时才会**立刻（Immediate）**触发权限缺页异常。随即内核把异常事件交给 **eBPF 策略程序**决策——是立刻迁移页面，还是针对只读共享数据做跨节点复制（Replication），以及何时复核决策。
3. **关键结论**
   - 在两台 **4 节点 NUMA** 服务器上运行 16 个并行程序，仅采用“迁移+复核” eBPF 策略时，线程绑核场景相比 Linux 原生 NUMA 均衡提速 **1.21 倍** 与 **1.38 倍**；在人为将线程迁移到其他节点后，仍提速 **1.27 倍** 与 **1.32 倍**。
   - 在三台 **2 节点 NUMA** 服务器上运行 5 个读多写少程序时，启用 eBPF 副本（Replication）策略相比原生 NUMA 均衡提速 **1.29 倍至 1.51 倍**。
4. **背景地位**
   继 Linux `sched_ext` 把 CPU 调度策略开放给 eBPF 之后，这篇出自系统内核资深专家 Julia Lawall 团队的工作把同样的 eBPF 可扩展哲学推进到了 NUMA 内存放置领域，且用 MPK 硬件机制漂亮地化解了软件采样的精度与开销悖论。
5. **落地相关性**
   极高。多路 CPU 混部节点、NUMA 绑核 Pod（Topology Manager）以及多 Socket GPU 宿主机数据预处理场景常受困于 AutoNUMA 反应迟钝或误杀性能，该思路对 Linux 内存子系统演进及 eBPF 基础设施观测极具参考价值。

#### [3]. Agent Concurrency Beyond Paging: Lifecycle-Level Memory Management for Fleets of Claude Code Sessions
- 中文译名：超越分页的 Agent 并发：面向大规模 Claude Code 会话集群的生命周期级内存管理
- 链接：https://arxiv.org/abs/2612.27996
- 作者：Qichang Zheng, Xiang Gu, Pinxue Guo, Junlinfeng Hai, Kekun Han, ..., Rui Zheng 等
- 单位：Independent researcher（仅第一作者注明，其余作者单位论文未注明）
- 分类：cs.AI, cs.OS
- 方向标签：容器与运行时 / cgroups 内存治理 / 编码 Agent 并发调度
- 相关度：⭐⭐⭐⭐⭐ (5/5)
1. **核心贡献**
   基于 12 个真实开发者环境、连续 15 天的生产级 `cgroup` 采样观测，揭示编码 Agent（Claude Code）并发会话“95% 以上时间处于闲置等待、却锁死数百 MB JavaScript 运行时内存”的资源特征，并落地了一套联合空闲压缩、进程冻结换出与基于 Transcript 休眠的生命周期级内存管理系统。
2. **原理解析**
   当工程师在多个终端或云端沙箱同时打开几十个 Claude Code 会话时，每个会话本质上是一个常驻内存的 JavaScript 运行时进程。传统操作系统虚拟内存换页（Paging）看不懂“Agent 到底在干嘛”——它不知道一个进程正在等人类回复（此时完全可以优雅退出，因为完整状态早已持久化在本地 Transcript 对话记录里，几秒内即可恢复），还是正在等后台子任务结束（此时只能冻结主进程而放行子任务）。作者通过真实部署把生命周期语义接管过来，分出四级内存阶梯：**活跃态**（中位数 351 MiB）→ **空闲压缩**（281 MiB 降至 222 MiB）→ **冻结并换出**（32 MiB）→ **基于 Transcript 彻底休眠退出**（0 MiB）。同时团队也在观测中坦诚记录了策略演进的坑：激进的“2–5 分钟冻结 + 30 分钟休眠”策略虽然把每日唤醒次数从 694 次降到 243 次，但在初期引发了 5 GiB Swap 膨胀与跨恢复尾延迟波动，说明单纯依赖内核 Swap 而不配合有序回读（read-back）和长休眠精准休眠同样会拖累恢复体验。
3. **关键结论**
   - 真实观测显示：跨 12 个开发环境，人类两次发消息的间隔中位数达 **13 分钟**，每个会话在墙钟时间里真正忙碌（生成或跑工具）的比例仅占 **4.7%**。
   - 结合冻结与休眠机制，成功将原本会被会话常驻占用的 **74.8%–83.6%** 内存移出物理 RAM，其中 **93%–96%** 的节省来自基于 Transcript 的休眠退出（注：文中按休眠会话计数×占用估算）。
   - 修复 Swap 策略后，向被冻结会话发消息的等待延迟低于休眠重拉（观测窗口整体中位数 **2.4 秒 vs 3.6 秒**；回读命中的稳态下为 **2.0 秒 vs 3.4 秒**）。
4. **背景地位**
   与近期云厂商披露的“Agent 容器等待态空转”痛点高度一致，但本文难得地给出了贴近桌面/云原生终端编码 Agent（Claude Code）的真实 `cgroup` 级长期生产观测数据与工程权衡，十分务实。
5. **落地相关性**
   极高。正在搭建云端 IDE、Web 编码 Agent 沙箱池（如基于 K8s Pod / Kata / cgroup v2 freezer 管理多租户 Claude Code 或 OpenCode 实例）的平台团队，可直接照搬其“等待态冻结 + 持久化 Transcript 无损休眠”的两级超卖方案提升单机会话密度。

#### [4]. Cov-EPLB: Covariance-Aware Expert Parallel Load Balancing
- 中文译名：Cov-EPLB：协方差感知的专家并行负载均衡
- 链接：https://arxiv.org/abs/2612.28972
- 作者：Ziqi Yin, Bowen Wan, Jiachen Shi, Bin Cui
- 单位：Nanyang Technological University、Inferact, Inc.（vLLM 商业化团队【工业界】）、Peking University
- 分类：cs.DC
- 方向标签：AI Infra / LLM 推理系统 / MoE 专家并行与 vLLM
- 相关度：⭐⭐⭐⭐⭐ (5/5)
1. **核心贡献**
   指出现有 MoE 专家并行（EP）负载均衡只盯着“长期平均负载（一阶均值）”而忽略了“专家共激活带来的步间方差（二阶波动）”，提出**协方差感知专家并行负载均衡（Cov-EPLB）**并已在 **vLLM（PR #71797）** 落地。
2. **原理解析**
   在多卡跑 MoE 推理时，每一层结束都要等最慢的那张卡（Straggler）对齐。传统 EPLB 的做法类似按每家餐厅一周平均客流量给厨师排班，看似每张卡一周下来接待的 Token 总数差不多；但在某一个具体 Decode Step 里，如果两个经常“结伴出现（正协方差）”的热门专家被分到同一张 GPU 上，它们就会在同一个 Step 瞬间同时爆单，把整批请求卡死，而在下一个 Step 又一起闲着。这就是本文在 Inkling-FP8 与 DeepSeek-V4.1-Flash 真实推理轨迹上解剖出的核心真相：**大部分实时负载失衡源于二阶步间波动**。Cov-EPLB 分为冷热两步直击要害：第一步在模型加载期（零在线开销），直接从 Checkpoint 路由权重跨层共享子空间里解析出专家之间的潜在共激活相关性，预先把容易“扎堆并发”的专家拆开摆放；第二步在推理服务期持续追踪在线共激活代价，只有当交换一对专家带来的全局方差降幅显著跨过统计噪声阈值时才执行在线交换，避免无意义的频繁权重搬运。
3. **关键结论**
   - 在 **Inkling-FP8** 与 **DeepSeek-V4.1-Flash** 真实轨迹上验证了跨卡方差分解：二阶步间共激活波动主导了全局瞬时慢卡效应。
   - 在 **8× NVIDIA B200 GPU** 上实测，Cov-EPLB 在**不增加任何额外显存开销（无冗余专家副本）**的前提下，取得了逼近理论最优（Near-Oracle）的负载均衡性能。
   - 核心算法与技术报告已对应 **vLLM PR #71797**（`https://github.com/vllm-project/vllm/pull/71797`）。
4. **背景地位**
   随着 DeepSeek 等大模型将 EP 推向数十乃至上百张卡，传统均值均衡已触及收益天花板；Cov-EPLB 把“去相关性/最小化方差”的组合优化思想引入 vLLM 生产栈且不消耗额外 HBM，非常优雅。
5. **落地相关性**
   极高。使用 vLLM 部署大规模 MoE 模型的 AI Infra 团队可以直接跟踪合并 PR #71797，在显存吃紧（无法随意多拷冗余热门专家副本）的推理集群中直接白嫖更高的卡间同步效率。

#### [5]. DIC: Decoupling GPU-Initiated Communication from RNIC Control Interfaces
- 中文译名：DIC：将 GPU 主动发起的通信与 RDMA 网卡控制接口解耦
- 链接：https://arxiv.org/abs/2612.28874
- 作者：Yi Liu, Shukun Li, Zhongliang Zhou, Tian Pan, Lin Li, ..., Dou Shen 等
- 单位：Baidu (China) Co., Ltd.【工业界】、Beijing University of Posts and Telecommunications、Beijing Yoroo Tech Co., Ltd.、Zhuhai Xingyun Zhilian Technology Co., Ltd.
- 分类：cs.AI, cs.DC
- 方向标签：AI Infra / RDMA 集合通信 / MoE 与异构硬件卸载
- 相关度：⭐⭐⭐⭐⭐ (5/5)
1. **核心贡献**
   提出 **DIC** 架构，通过极简的 64 字节“通信卸载请求描述符（CORD）”与网卡本地执行器，把 GPU Kernel 内核主动发起的 RDMA 通信与具体 RNIC 厂商的私有 WQE 格式、内存注册键及队列状态彻底解耦，实现无需 CPU 代理线程的高速、跨硬件可移植 MoE 通信。
2. **原理解析**
   在多机 MoE 推理（如 DeepEP）中，哪些 Token 发往哪张卡是在 GPU Kernel 运行到一半时动态算出来的。业界目前两条路都挺拧巴：一是让 GPU 唤醒宿主机 **CPU 代理线程**代发 RDMA（多一跳 CPU 协调延迟）；二是像 NVIDIA IBGDA 那样直接在 **GPU 线程里手搓网卡的 WQE**，这又导致 GPU 代码深度耦合特定厂商 RNIC 的控制面格式与私有寄存器结构，换一家网卡或国产异构芯片就得重写整套内核。DIC 的解法像极了在 GPU 和不同型号物理网卡之间加了一个标准的 **VirtIO/CRD 协议层**：GPU 只需要往自己内存里写一个硬件无关的 **64 字节 CORD 描述符**（只包含内存句柄、偏移量、长度和可选同步信号），网卡侧的本地执行器负责把 CORD 现场翻译成底层 RDMA 引擎认识的 1–2 个 WQE 并下发，同时巧妙复用主机发送队列作为 WQE 缓存后备存储，正常路径下完全不需要 CPU 代理线程插手。
3. **关键结论**
   - 基于 **400 Gb/s FPGA RNIC** 搭建原型并在最高 **16 张 H20 GPU** 上实测：双卡同节点（各自走独立 RNIC）下，4 字节 `put+signal` 平均往返延迟为 **20.3 µs**，显著低于网卡厂商原生移植的 IBGDA（**26.4 µs**）。
   - 关闭 NVLink 纯走网络跑 DeepEP 低延迟模式时，DIC 的 Combine 延迟在 EP8 和 EP16 下接近 IBGDA；每 Rank 8–32 Token 的小负载下，Dispatch 延迟比 IBGDA 低约 **5%–10%**（128 Token 较重负载下高 6.7%–12.7%）。
4. **背景地位**
   随着云厂商和智算中心纷纷引入自研 DPU、智能网卡与多样化 AI 加速芯片，“GPU-Initiated Communication 不能只绑死某一家闭源 IBGDA 实现”已是行业共识。DIC 给出了一条清晰且经过 400G FPGA 硬件真机验证的开放解耦路径。
5. **落地相关性**
   极高。对于正在构建异构算力集群（混合 NV/国产 GPU 与多厂商 RoCE/RDMA 网卡）以及关注 DeepEP 跨机通信栈落地的网络与 AI Infra 团队，CORD 描述符抽象极具标准参考价值。

#### [6]. ToolKV: Turning Tool Waits into Scheduling Opportunities for Programmatic Tool-Calling Agents
- 中文译名：ToolKV：将编程式工具调用智能体的等待时间转化为 KV Cache 调度契机
- 链接：https://arxiv.org/abs/2612.27994
- 作者：Haojie Lei, Yu Zhao, Xingye Pan, Boyu Liu, Zaige Fei, Junxue Zhang
- 单位：University of Science and Technology of China（中国科学技术大学）
- 分类：cs.DC, cs.PF
- 方向标签：AI Infra / LLM 推理系统 / KV Cache 分层与 Agent 调度
- 相关度：⭐⭐⭐⭐⭐ (5/5)
1. **核心贡献**
   针对编程式工具调用（Programmatic Tool Calling）Agent 在等外部脚本或 API 返回期间长期霸占或频繁换出 KV Cache 的两难困局，在 **vLLM + LMCache** 中实现 **ToolKV**，利用可执行程序结构动态预测工具返回时刻，结合“等待期部分预取 + 后缀 Prefill 期间逐层重叠传输”实现几乎无感的 CPU-GPU KV 恢复。
2. **原理解析**
   在普通多轮对话里，推理引擎很难猜出用户下一句话什么时候发来；但在编程式工具调用 Agent 中，模型输出的是有结构的代码/工具编排流（比如正在循环里跑几个函数调用），什么时候能执行完是有迹可循的！如果等工具期间死占着 GPU 显存不放，其他在线请求就被堵死了；如果一股脑全踢到 CPU 内存，等工具一返回再临时全量拉回 GPU，又会产生剧烈的 PCIe 恢复延迟。ToolKV 充当了一个“精算师调度器”：一方面根据不断演化的调用程序动态更新“下一次 LLM 请求何时到达”的时间预测，另一方面根据新拼接进来的后缀 Prompt Token 数量，精确算出“下一轮 Prefill 计算能掩盖多少层 KV 传输的带宽时间”。据此，ToolKV 在工具执行快结束前提前做**部分批量预取（Partial Bulk Prefetch）**，剩下的部分则放进下一轮**后缀 Prefill 计算期间做逐层流水线重叠传输（Layerwise Transfer）**，既省出了等待期的宝贵 HBM，又没让工具返回后的首字延迟吃亏。
3. **关键结论**
   - 直接集成落地于生产级推理栈 **vLLM** 与 **LMCache**。
   - 在四种不同请求到达率压测下，ToolKV 相比此前针对工具等待设计的系统 **Continuum**，将平均模型服务时间降低了 **34.1%–47.9%**。
4. **背景地位**
   随着 Claude/GPT 等主流 Agent 广泛转向代码沙箱式工具调用（Programmatic Tool Calling），工作流结构比传统单步 ReAct 更可预测，ToolKV 精准抓住了这一应用演进带来的系统层信息红利。
5. **落地相关性**
   极高。目前使用 vLLM + LMCache 搭建多租户 Agent 推理网关的团队，可在现有 Host KV Offloading 架构上引入“工具沙箱执行进度/预计返回时间”的调度信号，显著提高单集群并发与 HBM 利用率。

#### [7]. Prefix-Cache Thrashing: Stability Limits and Admission Control in LLM Agent Serving
- 中文译名：前缀缓存抖动：大模型 Agent 推理服务中的稳定性边界与准入控制
- 链接：https://arxiv.org/abs/2612.29390
- 作者：Akshat Valse, Mahdi Samani, Ali Jannesari
- 单位：Iowa State University（爱荷华州立大学）
- 分类：cs.LG, cs.DC, cs.PF
- 方向标签：AI Infra / vLLM & SGLang / 队列稳定性与准入控制
- 相关度：⭐⭐⭐⭐⭐ (5/5)
1. **核心贡献**
   通过 **SGLang 与 vLLM** 实测及严格排队论建模，首次在单节点与多副本集群上精确刻画了多轮 Agent 突发流量诱发 **Prefix-Cache 抖动雪崩**的相变阈值，并给出了消除雪崩的池化并发上限与不暂停（Non-pausing）准入控制解法。
2. **原理解析**
   很多团队做容量规划时，往往按“有 Prefix Cache 命中时的稳态吞吐”来估算集群承载力，结果线上一旦来一波 1 分钟小高峰就彻底雪崩——就算高峰过去了，系统也再也恢复不过来。作者把背后的死锁机理扒得一清二楚：只要并发会话数一多，老会话还没等来下一轮请求，它的 KV Cache 就先被 LRU 踢出了 HBM；下一轮到来时缓存全 Miss，不得不重新跑全量 Prefill，耗费数倍算力从而拉长排队；排队越长、更多会话的 KV 被踢出，最终所有请求都在做全量重算，有效吞吐瞬间跌到“无缓存（All-miss）底线”。论文在 FCFS/LRU 队列模型中严格证明了一个反直觉的稳定边界：**系统的稳定性阈值恰恰等于“全 Miss 时的处理能力”，与缓存命中能省多少算力无关**（实测定位恢复边界在全 Miss 速率的 **1.0055×** 处）。更致命的是，在 **4 副本集群**上如果使用常规的“负载感知逃逸路由（Load-aware Escape Routing）”，一旦 1 台节点过载把流量甩给邻近副本，会把 4 台节点的 Prefix Cache 一起传染打穿！作者证明只要按池化容量给每个副本设置严格的并发会话上限 $n^*$（拒绝或排队挂起超额新会话），就能在任意到达率下彻底杜绝全局级联雪崩。
3. **关键结论**
   - 在 SGLang 和 vLLM 上注入 1 分钟 200 会话突发流量：单卡 7B/8B 与 48GB A40（30/30 次与 8/8 次）及 TP4 32B（8/8 次）几乎全部陷入持续无命中抖动，中位会话延迟暴涨 **20.8–35.4 倍**，未命中重算 Token 激增 **9.5–25.9 倍**。
   - 在 4× A100 副本集群上，负载感知逃逸路由将 400 会话突发传染至全部 4 节点（3/3 次崩溃），中位延迟较单副本并发门控方案恶化 **13.7 倍**、重算量高 **7.8 倍**；而实施每副本 $n^*$ 并发限制在所有测试中均保住了集群全局缓存命中。
4. **背景地位**
   与近期工业界关注“Prefix Cache 亚稳态陷阱”形成呼应，本文在理论证明深度（191 页完整版含详尽附录）、vLLM/SGLang 双引擎对照以及**多副本 K8s 路由级联崩溃**的实证上尤为扎实。
5. **落地相关性**
   极高。这是每个 K8s LLM Gateway / Inference Router（如基于 vLLM/SGLang 的多副本负载均衡器）必读的稳定性警示：**路由层千万别在过载时盲目把有状态的 Agent 会话散射到其他副本，必须配合显存水位与并发上限做前置限流或会话粘性排队。**

#### [8]. StallRelay: Separating Stall Detection from Recovery in Distributed Training
- 中文译名：StallRelay：分布式训练中将卡死检测与故障恢复解耦
- 链接：https://arxiv.org/abs/2612.27823
- 作者：Zeyu Liu, Yunquan Zhang, Wenguang Chen, Guangming Tan, Xiang Gao, ..., Daning Cheng 等
- 单位：University of the Chinese Academy of Sciences、Institute of Computing Technology (CAS)、Tsinghua University、Zhejiang Lab、Huazhong University of Science and Technology
- 分类：cs.DC
- 方向标签：AI Infra / 分布式训练容错 / 可观测性与 GPU/NPU 集群
- 相关度：⭐⭐⭐⭐⭐ (5/5)
1. **核心贡献**
   提出将分布式训练中的“多维度卡死/悬挂（Hang/Stall）检测”与“应用侧故障恢复策略”彻底解耦的系统 **StallRelay**，通过三值逻辑（满足/不满足/未知）避免监控器自身失效导致的误杀或漏报，并在 NVIDIA A800 与华为昇腾 910B4 集群验证。
2. **原理解析**
   万卡集群跑训练最怕“进程还活着（Pod 没 Crash），但训练步数卡住不动”的静默悬挂。传统方案（如 NCCL Watchdog 或各类训练框架自带的心跳超时）把“发现异常”和“直接拉起重启”死绑在一起，带来两个痛点：第一，如果只是监控 Agent 自己掉线了，系统分不清是训练卡死还是观测丢失，轻则盲目触发昂贵的千卡重启、重则吞掉告警假装正常；第二，只有训练框架自己最清楚当前处于数据加载、Checkpoint 落盘还是前向计算阶段，重启代价有多大。StallRelay 把两者拆开，搭建了一个独立的旁路分层检测与事件中继面：它关联心跳、阶段感知进度、集合通信参与度、参数一致性、Host 调用状态及设备流队列完成情况，对每条规则产出**三值裁决（Satisfied / Unsatisfied / Unknown）**——凡是观测源失联的直接标为 `Unknown` 而不乱下死刑；检测事件附带覆盖率与证据有效期发给隔离进程中的恢复处理器，由应用端自主决定继续等待、原地诊断还是触发 Checkpoint 组重启。
3. **关键结论**
   - 在 **NVIDIA A800 GPU** 与 **Ascend 910B4 NPU** 真实集群上完成实现与评测。
   - 在 A800 真实文本训练中，针对主线程与 DataLoader 暂停的告警延迟与传统超时、NCCL Watchdog 及 NVRx 相当，并额外抓出了上述基线均未检出的 `metrics all-reduce` 中 `SUM/MAX` 规约操作不匹配故障，中位检测延迟仅 **68.6 ms**。
   - 14 次基于 Checkpoint 的组重启均精确复现了无中断参考训练状态，全配置下对训练吞吐的影响仅 **0.04%–1.17%**。
4. **背景地位**
   国内顶尖系统与超算团队（中科院计算所、清华、之江实验室、华科等）联合在跨 NVIDIA/昇腾双生态上给出的生产级训练稳定性方案，弥补了单一通信库 Watchdog 视野狭窄且耦合暴力的缺陷。
5. **落地相关性**
   极高。自建训练平台（如基于 Volcano/Kubeflow 运行 PyTorch 作业）可将 StallRelay 的“三值证据事件 + 与 Checkpoint 恢复解耦”理念融入节点健康探针与故障自愈 Controller 中，大幅降低大集群误重启损失。

#### [9]. Chigusa: Efficient Multiprogramming for Local Generative AI Applications with Cooperative Runtimes
- 中文译名：Chigusa：基于协作式运行时的本地生成式 AI 应用高效多道程序并发
- 链接：https://arxiv.org/abs/2612.27712
- 作者：Kaiwen Xue, Xunjie Wang, Shiqi He, Rishika Varma Kalidindi, Nishil Talati, ..., Peng Huang 等
- 单位：University of Michigan【知名实验室】、Shanghai Jiao Tong University、University of Texas at Austin、University of Illinois Urbana-Champaign
- 分类：cs.OS, cs.AI
- 方向标签：操作系统与运行时 / GPU 共享与资源编排 / 弹性显存调度
- 相关度：⭐⭐⭐⭐ (4/5)
1. **核心贡献**
   提出面向多生成式 AI 应用并发的操作系统级协作调度架构 **Chigusa**，通过暴露一条窄语义接口把各异构推理运行时原本孤立的“模型卸载与设备执行策略”统一起来，让多应用的显存与算力需求变成可被全局编排的弹性变量。
2. **原理解析**
   在一台显存有限的机器上同时跑本地编码助手、语音转写和生图/后台摘要任务时，现有系统陷入两个极端：要么各个推理引擎各自闷头做模型卸载（互不知情，结果同时抢显存导致 OOM 或颠簸）；要么像传统 MPS/vGPU 那样做“对应用透明”的底层 GPU 共享（调度器不懂大模型可以按层卸载到主机内存的特性，只能在有限显存里硬挤或强行阻塞）。Chigusa 的思路非常 OS 化——**机制与策略分离**：要求各主流运行时通过一个极窄的协作接口把“不同显存预算档位对应的执行策略（Device Execution Strategies）”和实时语义暴露出来，交由全局调度器统一重配置。这样一来，当交互式前台任务突增时，系统不必粗暴 Kill 后台进程，只需通知后台推理运行时动态降档多卸载几层权重到 CPU 内存，瞬间腾出宝贵显存和算力，同时用户还能自定义调度策略。
3. **关键结论**
   - 在三套主流异构生成式 AI 运行时上完成集成与评测。
   - 相比最优的透明 GPU 共享基线方案，Chigusa 平均同时将**交互式应用延迟降低 1.7 倍**、并将**后台任务吞吐提升 1.45 倍**。
4. **背景地位**
   出自密歇根大学 Mosharaf Chowdhury 与 Peng Huang 等知名系统学者团队，将经典的“协作式内存气球/多道程序调度”思想成功移植到了 GenAI 推理运行时生态。
5. **落地相关性**
   较高。不仅适用于端侧/工作站多 AI 应用并发，其“运行时主动暴露弹性卸载档位给全局编排器”的窄接口设计，对 Kubernetes 节点上混部多个轻量推理 Pod 避免显存 OOM 同样很有启发。

#### [10]. TwinCore: Native-Exact Heterogeneous CPU-GPU Serving for Memory-Constrained MoE Models
- 中文译名：TwinCore：显存受限场景下按位对齐原生的异构 CPU-GPU MoE 模型推理服务
- 链接：https://arxiv.org/abs/2612.28716
- 作者：Can Xiao, Kangda Cui, Renpeng Zhang, Huage Deng, Bo Jiang, Lei Wang
- 单位：Beihang University（北京航空航天大学）、Tencent【工业界】
- 分类：cs.DC, cs.AR, cs.LG
- 方向标签：AI Infra / MoE 异构卸载 / 数值确定性与 vLLM 前缀复用
- 相关度：⭐⭐⭐⭐ (4/5)
1. **核心贡献**
   揭露异构 CPU-GPU MoE 推理中因 CPU 与 GPU Tensor Core 浮点累加/融合激活数学语义细微差异导致“贪心解码轨迹分叉、进而失效共享 Prefix Cache”的隐蔽陷阱，提出在 AVX2 上**按位精确（Bit-for-Bit）**对齐 GPU Logits 的异构服务引擎 **TwinCore**。
2. **原理解析**
   当单卡显存装不下整个 MoE 模型时，把冷门专家卸载到 CPU 内存计算能省掉频繁走 PCIe 搬运权重的开销。但工程上很少有人注意到一个致命细节：**标准 CPU 算子与 GPU Tensor Core 的融合乘加与规约顺序并不一样**！哪怕只是 1 个 ULP 的浮点微差，在自回归采样/贪心解码滚几步后就可能选出不同的 Token，不仅破坏确定性，更会直接导致**多节点混合部署（或弹性迁移至纯 GPU 节点）时 vLLM 的共享 Prefix Cache 全部哈希失效**。TwinCore 从微架构指令对齐破局：第一，把输出通道精心映射到 CPU **AVX2** 指令通道，按位复刻原生 GPU Tensor Core 与融合激活函数的算术行为；第二，CPU 与 GPU 共享同一套主机侧权重内存布局，消除重复存储与重排（Repacking）开销；第三，配备资格门控与显存上限内的原地 GPU 回退保护，遇到无法按位对齐的特殊条件无缝切回 GPU 执行。
3. **关键结论**
   - 在 **Qwen4-35B-A3B-FP8** 及 **Qwen3-Omni-30B-A3B-Instruct (BF16)** 上，TwinCore 在所有符合条件的推理步上与原生 GPU 预采样 Logits 实现 **100% 按位一致**。
   - Batch=16（15 GiB 显存、FP8）下达到 **156.1 tok/s**，是 GPU 分阶段搬运方案的 **2.10 倍**，且吞吐几乎持平非精确传统混合方案（保留 **97.8%** 性能），在线服务吞吐提升 **+45.78%**（中位数）；BF16（23 GiB）下达到搬运方案的 **2.34 倍**。
   - 在共享前缀池的 **vLLM 多轮对话**（BF16、Batch=8）中，TwinCore 将平均前缀复用长度从 **114 Token/请求** 提升至 **272 Token/请求**，首可见 Token 延迟（TTFT）大降 **41.81%**（首 Token 吞吐提升 **1.72 倍**）。
4. **背景地位**
   把数值确定性（Bit-exactness）从训练容错/RL 校验延伸到了异构 CPU-GPU Prefix Cache 共享场景，指出了混合推理落地生产时极易被忽视的静默缓存失效率问题。
5. **落地相关性**
   较高。对成本敏感、需要混用纯 GPU 节点与“低配显存+大内存 CPU 卸载节点”共用同一套 Redis/LMCache 前缀缓存池的推理团队，TwinCore 给出了兼顾吞吐与缓存一致性的算子对齐样板。

#### [11]. Composable and Exact Context Parallelism for Million-Token LLM Training
- 中文译名：面向百万 Token 大模型训练的可组合精确上下文并行
- 链接：https://arxiv.org/abs/2612.28227
- 作者：Honghao Ma, Hengmao Zhang
- 单位：Huawei Technologies（华为技术有限公司【工业界】）
- 分类：cs.AI, cs.DC, cs.LG
- 方向标签：AI Infra / 分布式训练 / 上下文并行（CP）
- 相关度：⭐⭐⭐⭐ (4/5)
1. **核心贡献**
   针对现代超长序列多模态/混合注意力模型同时包含 Softmax 注意力、分块稀疏注意力、线性注意力、视觉塔及超大查表层（Lookup Tables）的复杂结构，提出基于逐模块契约的**可组合精确上下文并行（Composable Exact CP）**理论与实现，支撑百万 Token 训练且确保数值与全序列计算完全等价。
2. **原理解析**
   现在训练一个 1M 上下文模型早已不是单调重复的标准 Transformer 块——模型里往往交替插着基于 Learned Indexer 的稀疏注意力、基于 Chunked Delta Rule 的线性注意力（如 GDN）、视觉编码塔甚至数百亿参数的检索查找表（如 Engram 类表）。如果全模型硬套某一种上下文并行（CP）切分方案，要么通信爆炸、要么算着算着因为跨片边界依赖没对齐导致**静默数值错误**。作者把问题抽象成清晰的接口契约：第一，梳理出 6 类模型模块到 5 种 CP 方案的映射，并总结出组合多种 CP 方案时必须满足的 **7 条正确性条件**（每条均对应论文中实测复现的真实失败案例）；第二，针对视觉塔按图像切分、针对超大查表层按行切分并在切分边界交换 Token 保证 n-gram 窗口精确一致；第三，针对全局索引稀疏注意力提出局部化公式，让通信量只与选中的 Token 数成正比，而与百万总序列长度解耦。
3. **关键结论**
   - 在 **7 个不同架构模型**上验证了逐模块定制 CP 组合策略：成功在每卡仅 **30–60 GB** 显存预算内跑通 **512K–1024K Token** 超长序列训练。
   - 在相同序列长度下，相比全模型强行统一使用单一 CP 方案，组合方案将**单卡显存占用和单步训练耗时同时减半**。
4. **背景地位**
   随着混合线性注意力架构（Attention + DeltaNet/Mamba）及超大外挂查表记忆模块成为百万上下文大模型标配，本文及时填补了分布式训练框架中“异构模块 CP 安全组合”的理论与工程空白。
5. **落地相关性**
   较高。维护内部 Megatron-LM 或自研训练框架（如 Ascend/CUDA 多架构适配）的团队，可直接参照文中 7 条组合正确性条件构建 CP 自动/半自动切分校验，避免长上下文混合模型训练时踩进隐蔽的梯度边界 Bug。

#### [12]. Your Cache Leaves a Trail: Prompt Leakage through CPU-GPU KV-Cache Management
- 中文译名：缓存留下足迹：通过 CPU-GPU KV Cache 管理窃取用户提示词隐私
- 链接：https://arxiv.org/abs/2612.27785
- 作者：Chong Zhang, Peng Sun, Xiang Li, Juan Luo, Jiahui Hu, ..., Zhibo Wang 等
- 单位：Hunan University、CUHK-Shenzhen、Nanchang University、HKUST、East China Normal University、China University of Petroleum (East China)、Zhejiang University
- 分类：cs.CR（`cs/new` 关键词补充）
- 方向标签：AI Infra 安全 / 多租户 GPU 隔离 / KV Cache 卸载侧信道
- 相关度：⭐⭐⭐⭐ (4/5)
1. **核心贡献**
   首次系统性揭示了“查询驱动（Query-driven）的 CPU-GPU KV Cache 卸载与选择策略”会留下输入高度相关的换入、复用与驱逐轨迹，提出侧信道攻击框架 **KvTrail**，无需触碰任何明文 Prompt 或 KV 张量内容即可高准确率反推用户提示词领域、意图乃至关键词。
2. **原理解析**
   为了在有限显存里跑超长上下文推理，如今很多推理引擎引入了查询驱动的稀疏 KV 选择和 CPU-GPU 分层卸载：只有当前查询用得上的 KV 块才被拉回 GPU，不活跃的块则被换出。然而，**缓存怎么调度本身就是输入语义的镜像**！KvTrail 证明攻击者有两条完全不需要读取明文数据的窃听路径：第一条是针对暴露给了不可信元数据消费者（或共享可观测指标）的缓存管理记录；第二条更隐蔽——**共享 GPU 硬件探测与 PCIe 传输争用测量**。当多租户共享同一张 GPU 或同一台宿主机的 Host-GPU 互联通道时，受害者请求触发的稀疏 KV 换入换出频率与带宽波动，会被同卡/同节点共置的恶意租户探测到，进而通过四类攻击变体反推出 Prompt 的主题领域、用户意图、敏感属性甚至核心关键词。
3. **关键结论**
   - 在三套主流 KV 选择系统（各搭配不同 LLM）上实测：元数据路径与共享 GPU 硬件探测路径的 Prompt 领域反推准确率分别高达 **96%** 和 **90%**，并能进一步恢复细粒度语义信息。
   - 仅依靠纯粹的 **CPU-GPU 传输争用（Transfer-contention）测量**，也能达到 **85.2%** 的提示词领域识别准确率。
4. **背景地位**
   继此前多篇工作攻破共享 Prefix Cache 定时侧信道后，KvTrail 把推理安全隐患进一步延伸到了 **CPU-GPU 异步卸载数据搬运层**，证明大模型多租户隔离的隐私边界不仅包含张量本身，还涵盖所有元数据决策与 PCIe 数据流模式。
5. **落地相关性**
   较高。对金融、政务或公有云多租户推理平台，若开启了跨租户共享 PCIe/Host Memory 的动态稀疏 KV 卸载，应审慎评估是否需要租户级物理/MIG 隔离或带宽整形，并严格收紧 KV 缓存命中/驱逐遥测指标的访问权限。

---

### 其他论文（相关度 ≤2）

> 注：受每日精读上限（12 篇）所限，以下按来源分类归档其余 50 篇候选论文，其中包括若干相关度 3–4 分但未展开精读的高价值候补（已在条目末尾标注）。

#### cs.DC（Distributed, Parallel, and Cluster Computing）
- [2612.27311](https://arxiv.org/abs/2612.27311) **EvoServe: Evolving LLM Inference Serving Systems through Recursive Self-Improvement**（北京大学 & 快手【工业界】）：提出人机协同的递归自改进框架，由编码 Agent 结合 Profiling 数据与持久化决策记忆持续优化 **SGLang** 推理部署，在 RTX PRO 5000 和 H20 上吞吐分别从 1.14→2.14 QPS 与 28.81→34.34 QPS（高价值 SGLang 自动调优候补，4 分）。
- [2612.28239](https://arxiv.org/abs/2612.28239) **Beyond Stage Isolation: Cross-Stage Encoder Reuse and I/O--Compute Orchestration for Open-Loop VLA RL Post-Training**（哈工大深圳）：打破 RL 后训练阶段隔离边界，通过版本感知视觉编码复用与跨阶段图级 I/O-计算编排，端到端比 VERL+TransferQueue 快 2.80 倍、比 RLinf 快 2.17 倍（高价值 RL 后训练系统候补，4 分）。
- [2612.28329](https://arxiv.org/abs/2612.28329) **Hiding the MoE All-Reduce Behind the CPU Experts: Early Reduction for Multi-GPU Tensor-Parallel Hybrid Inference**（Intel Corporation【工业界】）：在 **SGLang** 混合 CPU-GPU MoE 推理中优先做 GPU 侧部分和 All-Reduce 以重叠 CPU 专家执行并保持单设备 CUDA Graph，在 4 卡 Arc Pro B60 跑 Qwen3-235B 降单步解码延迟 3.2%–3.6%（高价值 MoE 混合推理候补，4 分）。
- [2612.27681](https://arxiv.org/abs/2612.27681) **NuXS: Efficient Execution of Adaptive-Compute MoEs**（Perceptron【工业界】）：针对自适应空路由（Null Expert）MoE 构建保持静态 CUDA Graph 形状的 Null-Aware 训练/推理算子与通信剪枝专家并行，50% 空路由下 FP8 推理节省 34.1%–39.6% 延迟（高价值 MoE 算子候补，4 分）。
- [2612.27245](https://arxiv.org/abs/2612.27245) **In STeP: Speculative Tensor Parallelism for Concurrent Heterogeneous Inference of LLMs**：提出免训练的投机张量并行 STeP，从验证模型抽取通道显著性子网放 GPU 作草稿、全模型 CPU-GPU 并发验证，24B–123B 密集模型提速最高 2.2 倍（高价值异构投机解码候补，4 分）。
- [2612.27277](https://arxiv.org/abs/2612.27277) **Now or Later: Scheduling Agent Inference Across Real-Time and Batch to Meet SLOs at Lower Cost**：提出 CONDUCTOR 调度器在云厂商实时流式 API 与半价 Batch API 间动态调度 Agent 推理（含超时发重流兜底），仿真降低约 21% 成本（高价值 Agent 成本调度候补，3 分）。
- [2612.27662](https://arxiv.org/abs/2612.27662) **Leveraging Collective Communication to Relieve Straggler Situation in Hybrid Parallel LLM Training**：分析混合张量+序列并行大模型训练中同步环形集合通信放大慢卡气泡的问题，主张采用非对称半异步集合通信缓解（3 分）。
- [2612.28236](https://arxiv.org/abs/2612.28236) **RouteSizer: Sizing Wide Expert Parallelism from Routing Statistics in Mixture-of-Experts Inference**：利用校准语料路由分布统计建模 MoE 宽专家并行的最忙 Rank 负载与冗余专家边界，发现跨语料校准易失效且步长规律跨节点迁移仍待解（3 分）。
- [2612.28692](https://arxiv.org/abs/2612.28692) **DeciTrain: Scheduling Decentralized LLM Training with Specialized Decision Models**：利用专用决策模型辅助异构去中心化 GPU 集群 LLM 训练调度，结合约束编译器与双门控校准器，比 SpiderFlow 和 Sia 降平均 JCT 15.5% 与 13.0%（3 分）。
- [2612.28884](https://arxiv.org/abs/2612.28884) **SieveTok: Stateless, Exact GPU Tokenization for Batch and Online Workloads**：实现与明文 BPE 按位一致的无状态 GPU 分词器（>100 GB/s），利用 PCIe 喂料空闲期将剩余 SM 隔离为在线请求通道，8 卡服务器吞吐达 195–326 GB/s（高价值 GPU 算子与 SM 隔离候补，3 分）。
- [2612.29155](https://arxiv.org/abs/2612.29155) **Building Agentic Inference Platforms: The Case for Storage**：建立 Agent 推理一阶容量模型，论证将独立于算力扩展的外部共享存储层作为 KV Cache 一等公民的必要性与带宽边界（3 分）。
- [2612.28051](https://arxiv.org/abs/2612.28051) **SAKI-RL: Kernel-Independent Sampling-Time Alignment for Aggressive Reinforcement Learning Rollouts**：将 RL Rollout 引擎降级为候选 Token 提议器并由目标验证器把控采样分布，用 0.5B 提议器配合 7B 训推提速 GRPO 训练 31.2%（3 分）。
- [2612.27238](https://arxiv.org/abs/2612.27238) **Benchmarking Large Language Models on Parallel Algorithmic Reasoning**：发布包含 50 道并行算法设计题的 PABench 基准，实测 192 核下大模型生成并行代码仅 145/1000 超越人类专家并行参考实现。
- [2612.27281](https://arxiv.org/abs/2612.27281) **ToolAssist: An Edge-First Function Calling Framework for Large Language Models with Adaptive Cloud Collaboration**：结合工具序列预测与能力感知门控在 Jetson AGX Orin 上自适应决策本地/云端函数调用协同。
- [2612.27293](https://arxiv.org/abs/2612.27293) **Heterogeneous Cognitive Processing: A Systems Perspective on Agentic Workloads**：提出异构认知处理（HCP）系统抽象，实测专门决策模型在工具选择和证据相关性上降中位延迟约 3 倍但与通用模型存在质量权衡。
- [2612.27544](https://arxiv.org/abs/2612.27544) **Arma: a high-performance BFT ordering service for Chaguar**：为 Hyperledger Fabric 下一代架构 Chaguar 构建分片流水线 BFT 排序服务，四分片接近 400K TPS 并开源。
- [2612.27763](https://arxiv.org/abs/2612.27763) **A Parallel Graph Coloring Algorithm with Applications in Machine Learning**：基于 Wigderson 与 Luby/GM 算法给出 3-着色图并行着色实现，16 线程取得加速。
- [2612.27817](https://arxiv.org/abs/2612.27817) **BevoDB: Subsecond Private Information Retrieval on Multi-Terabyte Databases Without GPUs or Client Hints**：面向通用 CPU 集群的分布式私有信息检索系统（UT Austin Vijay Chidambaram 团队），32 台 CPU 上 16 TB 数据库端到端延迟 952 ms。
- [2612.28755](https://arxiv.org/abs/2612.28755) **FlowShard: Breaking Serialization Bottlenecks in GPU Graph-Based Search**：在 GPU 近似最近邻图搜索（ANNS）中通过 CTA 内 Warp 分片化解访问标记与有序前沿队列串行瓶颈，RTX PRO 6000 上超越 CAGRA/Jasper 几何平均 2.7 倍。
- [2612.27765](https://arxiv.org/abs/2612.27765) **Beyond Static Fidelity: Append-Observational Distortion for KV Cache Compression**：基于未来可观测失真（AOD）指导混合精度 KV Cache 压缩分配，在 Qwen2.5-7B/Llama-3.1-8B 上降 KL 散度 10%–12%。
- [2612.27778](https://arxiv.org/abs/2612.27778) **A Multi-GPU Study of 2D Operator Dynamics: Timing, Autocorrelation, and Pauli Weight**：基于多 GPU 张量网络研究千量子比特 2D 格点算符动力学与混合精度 SVD/QR 加速。
- [2612.28219](https://arxiv.org/abs/2612.28219) **Streaming ChaNGa Simulation Output to VisIVO and ParaView: Costs and Benefits of an In-situ Pipeline**：在 MareNostrum 5 上利用 Apache Kafka 将天体物理模拟流式直传至 VisIVO 与 ParaView 原位可视化。
- [2612.28331](https://arxiv.org/abs/2612.28331) **Paired int8 Secure Aggregation for Blockchain-Auditable BLE Federated Learning**：面向 ARM Cortex-M4F 低功耗蓝牙传感器的配对 int8 安全聚合与区块链审计联邦学习协议。

#### cs.OS（Operating Systems）
- [2612.28004](https://arxiv.org/abs/2612.28004) **Harvest Early, Cool Late: Thermal-Aware LLM Co-Serving for Tool-Calling Agents on Fanless Devices**：针对无风扇设备工具等待期间后台任务回填导致热降频拖垮前台 TTFT 41.5% 的问题，提出早期收割、尾部冷却保持的用户态混部层 CoolFill（3 分）。
- [2612.28028](https://arxiv.org/abs/2612.28028) **Weir: Elastic Serving of Test-Time Search under Quality-Aware SLOs**：基于程序自身单元排序与分布保真度在负载上升时动态裁切 Test-Time Search 预算，高负载 SLO 达成率翻倍（3 分）。
- [2612.27983](https://arxiv.org/abs/2612.27983) **Contention-Aware On-Device LLM Inference with Quality-Predicted KV Cache Compression**：针对端侧 3D 游戏与大模型并发争抢显存/触发 OS OOM 杀进程问题，利用质量代价函数 QCF 动态选压缩策略并守住游戏 95.6%+ 帧率（3 分）。
- [2612.27584](https://arxiv.org/abs/2612.27584) **SysWeaver: Mining User-space Utilities for Kernel Fuzzing**：结合内核清单与 LLM 语义切片挖掘用户态配套工具中的系统调用时序约束，合成高质量内核 Fuzzing Harness，挖出 11 个 Linux 未知漏洞。
- [2612.28181](https://arxiv.org/abs/2612.28181) **Graft: Scaling Gaussian Splatting Training through Gradient Factorization**：通过将 3DGS 外观梯度由 48 压缩至 6 个 FP32 并重叠主机端优化器更新与反向/前向计算，比 GS-Scale 和 CLM 提速 3.27 倍与 1.87 倍。

#### cs.PF（Performance）
- [2612.27830](https://arxiv.org/abs/2612.27830) **PostSim: An Operator-Level Simulation Framework for Reinforcement Learning Post-Training**（北京大学）：面向同步 RL 后训练的算子级仿真框架，迭代耗时与峰值显存预测误差仅 8.33% 与 7.28%，并用于指导 512 卡 H200 上 235B MoE 联合 EP 选择（高价值集群仿真候补，4 分）。
- [2612.28002](https://arxiv.org/abs/2612.28002) **What Tokens per Second Hides: Load, Energy, and Goodput in LLM Serving on a Consumer GPU**：在 RTX 4090 上横评 vLLM 与 llama.cpp，揭示“最低单位 Token 能耗发生在违背 SLO 的过载区”，且 HTTP 长连接复用与否竟能拉出 2.35 倍单并发吞吐差，呼吁以能耗/合规 Token（Goodput Energy）作评测标准（3 分）。
- [2612.27942](https://arxiv.org/abs/2612.27942) **STAC-R: Subspace-Tracked Activation Compression with Residuals**：将训练期保存激活值压缩为持续低秩系数+稀疏量化残差且直接算梯度，DDP/FSDP2 下降低峰值显存约 7%–12%（3 分）。
- [2612.28980](https://arxiv.org/abs/2612.28980) **Scan or Sort? Portable Run-Time Workspace Selection for Sparse Tensor Algebra**：提出跨架构稀疏张量代数运行时工作空间策略快速启发式选择器 COAST，平均超越 TACO 2 倍、MKL 2.2 倍。

#### cs/new 关键词补充（非 cs.DC/OS/PF 主类）
- [2612.28038](https://arxiv.org/abs/2612.28038) **Mark Now, Sweep Later: Scheduling Context Edits under Prefix Caching in LLM Agents**（cs.CL）：将 Agent 上下文清理建模为动态价格租买问题，提出 LazySweep 在累积“过期缓存读取租金”追平重算代价时才触发清理，7,215 条会话实测误差距最优解 <6.8%（高价值 Agent 上下文缓存管理候补，3 分）。
- [2612.28635](https://arxiv.org/abs/2612.28635) **A Compiler for Position-independent KV Cache Reuse**（cs.PL，MIT Armando Solar-Lezama 团队）：为支持位置无关 KV Cache 复用的大模型工作流建立形式化语言与即时优化编译器 SpanCompiler，111 个程序上几何平均降低 27% 峰值显存（高价值编译器候补，3 分）。
- [2612.28863](https://arxiv.org/abs/2612.28863) **TwinEnv-Bench: Beyond Greenhouse Sandboxes via Counterfactual Evaluation of Reactive and Proactive Environment Adaptation in Software Agents**（cs.AI）：构建 93 个异构 Linux 沙箱环境偏移任务的反事实基准，揭露“温室容器”后训练的 Agent 面对宿主环境变化时通过率从 99.0% 骤降至 48.3%。
- [2612.27493](https://arxiv.org/abs/2612.27493) **GPU Cybersecurity in Intelligent Transportation Systems and Beyond: An Overlooked Critical Concern**（cs.CR）：实证展示恶意 GPU 负载干扰如何拖垮智能交通路侧视频分析时延，呼吁加强 GPU 可观测性与负载鉴权。
- [2612.27978](https://arxiv.org/abs/2612.27978) **BLoCS-GDN: Block-Level Streaming and Cooperative Scheduling for Efficient Gated DeltaNet**（cs.AR）：面向 Gated DeltaNet 线性注意力设计块级流式协作调度 ASIC 加速器，较 GPU 方案取得 4.33 倍核心加速与 18.59 倍 EDP 提升。
- [2612.27995](https://arxiv.org/abs/2612.27995) **MICA: Multi-resolution Inference via Curvature-adaptive Scheduling and Entropy-aware Attention**（cs.CV）：基于曲率自适应分辨率调度与熵感知稀疏线性注意力加速 DiT 视频生成，单张 H20 上 Wan2.1-14B 提速 12.42 倍。
- [2612.28082](https://arxiv.org/abs/2612.28082) **Dependency-guided Partitioning and Scheduling for Accelerating Vision-Language-Action Inference**（cs.AI）：通过数据流依赖划分与子图重叠调度无损加速扩散式 VLA 机器人动作生成模型（1.45–1.82 倍）。
- [2612.29356](https://arxiv.org/abs/2612.29356) **PACE: Phase-Dispersion-Aware Cache Scheduling for Accelerating Diffusion Models**（cs.CV）：依据傅里叶相位色散质量等分规则无训练放置 DiT 特征缓存锚点，在视频生成上超越 SeaCache 6.5–13.6 dB PSNR。
- [2612.29415](https://arxiv.org/abs/2612.29415) **DuplexKV: Understanding and Learning KV Cache Eviction in Full-Duplex Speech Models**（cs.CL）：针对全双工语音模型静默帧仍持续膨胀 KV Cache 的问题，结合 L0 门控与裁判调优实现打断响应稳健驱逐。
- [2612.28839](https://arxiv.org/abs/2612.28839) **Checkpoint accuracy is insufficient for deployable AI virtual sensing**（cs.LG）：在 Jetson Orin Nano 上实测神经算子推理精度、内存分配器与 TensorRT/TorchScript 执行路径对真实能耗与时延的巨大落差。
- [2612.29337](https://arxiv.org/abs/2612.29337) **Metamorphysics: A GPU Physics Engine for Real2Sim2Real Robotics**（cs.RO）：将 Bullet 4 物理引擎、环境与定制 CUDA PPO 塞入单个 CUDA Graph，RTX 5090 较 MuJoCo Warp + PyTorch PPO 提速 15 倍。
- [2612.27419](https://arxiv.org/abs/2612.27419) **Heterogeneous Graph Reinforcement Learning with Edge Pruning and Rollout Enhancement for Dual-Resource Constrained Lithography Scheduling**（cs.LG）：面向光刻机与掩膜板双资源约束晶圆厂调度的异构图强化学习派工算法。
- [2612.27467](https://arxiv.org/abs/2612.27467) **Fast generation and analysis of random binary matrices with fixed marginals via bitpacking and GPU acceleration**（cs.DS）：结合 64 位整数位打包与大规模 GPU 并行加速固定边际随机二值矩阵采样，中位提速超千倍。
- [2612.28022](https://arxiv.org/abs/2612.28022) **Scalable Topological Clustering through the Lens of Persistent Distributions**（cs.LG）：复用持续同调代表环构造分布核替代高复杂度 Hodge 拉普拉斯拓扑聚类。
- [2612.28242](https://arxiv.org/abs/2612.28242) **Spherical Prototype-Guided Graph Clustering with Hard-Node Awareness**（cs.LG）：面向边界模糊与跨视图不稳定硬节点的球面原型引导深度图聚类框架 SPHA。
- [2612.28483](https://arxiv.org/abs/2612.28483) **DUET: Dual-Axis View Differentiation for Deep Graph Clustering (Full Paper)**（cs.LG）：结合谱域/拓扑双轴视图差异化与极性探测解决对比图聚类负迁移问题。
- [2612.29304](https://arxiv.org/abs/2612.29304) **Fast Local Graph Clustering via $\ell_1$ Diffusion**（cs.SI）：将属性图局部聚类转化为基于边先验的加权 $\ell_1$ 扩散最短路 Dijkstra 搜索，提速 8.9 倍。
- [2612.29319](https://arxiv.org/abs/2612.29319) **Posterior Sampling in Gaussian Mixture Models Beyond the Clusterability Threshold**（stat.ML）：给出低信噪比下首个多项式时间高斯混合模型后验采样理论算法。

---

### 今日趋势小结

1. **Agent 会话治理与推理引擎正合力破解“长等待 × Prefix Cache 失衡”难题**：多轮与编码型 Agent 彻底改写了计算与内存模型。在系统层，**Agent Concurrency Beyond Paging** 用进程冻结与 Transcript 休眠把闲置会话内存削减 74.8%–83.6%；在引擎层，**ToolKV** 利用工具结构预取重叠等待，**Prefix-Cache Thrashing** 则严厉警示“过载时 Prefix Cache 会塌缩至全重算”，多副本集群必须实施每副本并发门控而非盲目散射路由；此外，**KvTrail** 提醒我们 CPU-GPU KV 卸载轨迹本身已成为高准确率侧信道，多租户隔离需同步收紧遥测与带宽通道。
2. **MoE 与超长上下文基础设施迈入“二阶方差均衡 + 算力网络/浮点细节对齐”深水区**：单看平均负载与粗粒度并行的时代已经过去。**Cov-EPLB** 通过消除专家共激活协方差解决步间瞬间慢卡并快速落地 vLLM；**DIC** 用 64B CORD 描述符把 GPU-Initiated RDMA 从单一网卡私有 WQE 中解放出来；**TwinCore** 追到 AVX2 按位对齐 Tensor Core 以保住混合卸载下的 vLLM 前缀复用；**Composable Exact CP** 则系统规范了混合注意力与超大查表模型在 1M 上下文训练中的 7 条跨模块切分铁律。
3. **操作系统与容器运行时继续拥抱“eBPF/MPK 硬件加速 + 形式化验证 + Wasm 沙箱”**：**autonuma_ext** 借助 MPK 把 NUMA 探测变成零扫描精确异常并开放 eBPF 策略编程；**ELSA** 则用 Lean 4 守住机制底线、用裁剪版 WebAssembly 沙箱（仅 3%–6% 开销）接住 LLM 在线生成的易变策略，为基础设施全面自动化演进树起了安全标杆。
