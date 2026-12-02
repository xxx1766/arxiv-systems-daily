## arXiv 系统方向日报 · 2026-12-02

### 今日概览

> **数据源**：cs.DC（35 篇）/ cs.OS（2 篇）/ cs.PF（9 篇）新提交与交叉列表 + cs/new 关键词回捞补充（36 篇），去重后共收集 80 篇候选论文。
> **入选深读**：12 篇（从高相关度论文中精选 Top 12 展开精读），其余 68 篇（含 12 篇 Top 12 外的 3 分论文及 56 篇 ≤2 分论文）列入文末「其他论文」。

**今日必读**：
1. **IsoRoute**：北邮与 RMIT 揭露千级容器并发下 Linux 内核 Netlink 全局订阅链表锁导致路由下发吞吐暴跌 23 倍的根因，借力每节点独立 eBPF LPM 表与 `tc` 绕过内核 FIB 查找，3,000 容器下稳态吞吐达 $3\times 10^5$ 路由/秒，Starlink 拓扑 OSPF 收敛从 594.7 秒缩至 49.5 秒。
2. **JS$^2$**：中山大学与阿里云联合开源（vLLM/SGLang 落地），针对 Agentic 推理“低并发拼解码、高并发卡排队”的瓶颈漂移，用双路径独立 CUDA Graph 配合剩余步数感知调度与负载自适应投机解码，平均作业完成时间（JCT）最高加速 2.10 倍。
3. **IndexServe**：北大与华为针对稀疏注意力 LLM 提出“Indexer 即服务”解耦池化架构，将不依赖模型权重的 Token 索引器从推理引擎 HBM 中剥离，配合 PagedIndex 与 D2D 通信，在昇腾 A3 上实现较 vLLM/SGLang 高出 2.46–10.35 倍的峰值输出吞吐。
4. **AdaptShift**：上海交大与阿里云在 SGLang 中实现迭代级 GPU 动态调频控制器，在 PD 分离与混部场景下兼顾降频生效延迟与 TTFT/TPOT SLO 约束，最高节省 40.2% GPU 能耗，能效（TPJ）最高提升 1.67 倍。
5. **Taming AI Agents with seL4**：针对传统“OS 内核 + 容器运行时 + 代理”易遭逃逸的痛点，将每个 AI Agent 与工具隔离进 seL4 能力微内核的独立保护域并做全团队静态权限审计，在 AgentDojo 上将提示词注入攻击成功率从 48% 压降至 7%。

---

### 逐篇解读

#### [1]. IsoRoute: Isolating Route Installation for Scalable Container-Based Network Emulation

- 中文译名：IsoRoute：面向可扩展容器网络仿真的路由下发隔离
- 链接：https://arxiv.org/abs/2611.40867
- 作者：Yi Liu, Tian Pan, Qiang Fu, Guohao Ruan, Tao Huang
- 单位：Beijing University of Posts and Telecommunications, RMIT University
- 分类：cs.NI（cs/new 关键词回捞）
- 方向标签：容器与运行时 · 容器网络 · Network Namespace · eBPF / tc · 可扩展性
- 相关度：⭐⭐⭐⭐⭐（5/5）

1. **核心贡献**
   定位出单机运行数千个网络容器时 Linux 内核路由下发吞吐急剧塌缩的跨 Namespace 隐藏锁竞争根因，并提出基于“FRR FPM + 宿主机代理 + 每节点独立 eBPF/tc 数据面”的 **IsoRoute** 架构，在不破坏容器内常规网络工具的前提下彻底隔离各容器的路由更新域。
2. **原理解析**
   - **隐藏的 Namespace 串行化**：大家通常以为给每个容器套上独立的 Network Namespace（netns）就互不干扰了，但在低轨卫星（LEO）等路由高频震荡场景下，当单机容器数从 100 增至 1,600 时，内核路由安装吞吐竟然暴跌约 23 倍。作者排查发现，除了内核网络子系统已知的锁竞争外，内核在持有该锁期间还会遍历一个**全宿主机所有 Namespace 共享的 Netlink 订阅者链表**，相当于一千多个 Pod 虽然表面各自独立，更新路由表时却都在排队抢同一把宿主机全局大锁。
   - **eBPF + tc 旁路内核 FIB**：IsoRoute 把每个仿真容器改造成完全独立的竞争域——容器内的路由进程 FRR 不再走 Netlink 往内核写路由，而是通过 FPM（Forwarding Plane Manager）接口把算好的路由推给宿主机上的轻量代理，由代理写入**每个节点专属的 eBPF LPM（最长前缀匹配）Map**；挂载在接口上的 `tc` eBPF 程序直接查该 Map 转发数据包，仅绕过内核 FIB 查找环节。容器内应用发包仍走默认路由进同一 `tc` 链路，其余控制平面与内核栈保持原样，因此 `ping`、`traceroute` 等诊断工具无需任何修改即可照常工作。
3. **关键结论**
   在 500 至 3,000 个 FRR 容器规模下，IsoRoute 可稳定维持约 $3\times 10^5$ 次/秒的路由安装吞吐；在 1,584 节点的 Starlink 星座拓扑上，将 OSPF 数据面收敛时间从 594.7 秒大幅压缩至 49.5 秒（代码实现已公开，摘要未附链接）。
4. **背景地位**
   随着低轨卫星互联网与超大规模云网数字孪生兴起，单机千级容器拓扑仿真越来越常见。该工作精准戳破了“Linux netns 即完全隔离”的认知盲区，用非侵入式的 eBPF/tc 机制补齐了容器控制面高并发写入的短板。
5. **落地相关性**
   对研发云原生网络插件（CNI）、大规模多租户 Service Mesh/BGP 容器网，以及搭建 K8s 大规模网络仿真压测平台极具启发：当单节点 Pod/netns 密度极高且路由或策略规则高频下发时，应警惕内核共享 Netlink 链表与全局锁引发的“雪崩式慢更新”。

---

#### [2]. JS$^2$: Joint Scheduling and Speculative Decoding for Efficient Agentic LLM Inference

- 中文译名：JS$^2$：面向高效 Agentic LLM 推理的联合调度与投机解码
- 链接：https://arxiv.org/abs/2611.38629
- 作者：Zijian Wen, Liangkun Chen, Jiamin Cao, Ennan Zhai, Songjun Huang, ..., Xiaoxi Zhang 等
- 单位：Sun Yat-sen University, Alibaba Group【工业界】
- 分类：cs.AI（cs/new 关键词回捞）
- 方向标签：AI Infra · 推理系统 · 请求调度 · 投机解码 · vLLM / SGLang · CUDA Graph
- 相关度：⭐⭐⭐⭐⭐（5/5）

1. **核心贡献**
   揭示在线 Agentic LLM 服务中“低并发卡解码延迟、高并发卡排队延迟”的瓶颈漂移规律，提出将 Agent 级剩余步数调度与负载自适应投机解码（SD）深度耦合的推理系统 **JS$^2$**，并在 vLLM 与 SGLang 上开源实现（https://github.com/Wenz0101/JS2）。
2. **原理解析**
   - **调度与投机解码的双向耦合**：Agent 任务由多轮 LLM 调用与外部工具执行交织而成，端到端作业完成时间（JCT）才是核心指标。高并发下大 Batch 会让投机解码反而拖慢单步耗时（算力受限），而盲目启用/关闭 SD 又会在禁用期产生额外调度开销。JS$^2$ 发现：如果调度器优先放行**剩余 LLM 调用步数更少的任务**（类似短作业优先），就能更快清空队列、缩短高 Batch 拥堵时段，从而反过来为系统腾出更多适合跑投机解码的“低负载窗口”。
   - **双 CUDA Graph 零开销切换 + 步数预测**：在执行层，JS$^2$ 为原生投机解码路径和非投机路径分别预捕获独立的 CUDA Graph，实现迭代级、无阻塞的即时切换；在调度层，结合显式规划、Prompt 执行状态与历史轨迹分层匹配来预估每个 Agent 任务的剩余步数，并结合离线 Profiling 与近未来负载预测动态决策是否开启 SD。
3. **关键结论**
   在 vLLM 与 SGLang 上跨 3 个模型、4 类负载、3 种工作流、2 种 GPU 平台与 2 套真实线上 Trace 评测，JS$^2$ 相比最优基线将平均 JCT 最高加速 **2.10 倍**，同时保持相当的尾延迟与系统吞吐。
4. **背景地位**
   早期推理系统（如 vLLM/SGLang 默认策略）面向单轮问答设计，而 2026 年的 Agentic 推理是典型有状态多轮 DAG。阿里云与中山大学将“应用层剩余步数感知”直接下沉到推理引擎迭代循环中，打通了调度与 CUDA Graph 级别加速的壁垒。
5. **落地相关性**
   可直接参考其 GitHub 开源补丁部署到现有 vLLM / SGLang 推理集群，特别适合承载多轮工具调用、Coding Agent 等 JCT 敏感且请求并发剧烈波动的生产业务。

---

#### [3]. IndexServe: Disaggregating the Indexer as a Service for Efficient Sparse-Attention LLM Serving

- 中文译名：IndexServe：面向高效稀疏注意力 LLM 服务的索引器解耦池化架构
- 链接：https://arxiv.org/abs/2611.41127
- 作者：Yuzheng Wang, Yilong Luo, Junhao Hu, Tiancheng Hu, Wenbo Wu, ..., Tao Xie 等
- 单位：Peking University【知名实验室】, Huawei Technologies Ltd.【工业界】, Beijing Tongming Lake Information Technology Application Innovation Center
- 分类：cs.DC, cs.AI, cs.LG
- 方向标签：AI Infra · 推理系统 · 解耦池化架构 · 稀疏注意力 · 显存管理
- 相关度：⭐⭐⭐⭐⭐（5/5）

1. **核心贡献**
   指出稀疏注意力（Sparse Attention）虽削减了注意力计算量，但其自带的 Token 索引器（Indexer）状态仍随序列长度线性膨胀并最终挤爆 HBM；为此提出 **IndexServe**，首次将索引器的显存存储与打分计算从推理引擎实例中彻底剥离为共享的“Indexer-as-a-Service（IaaS）”。
2. **原理解析**
   - **剥离推理引擎里“最后一块随长度增长的状态”**：长上下文稀疏注意力靠 Indexer 扫描历史 Token 挑出关键子集，但 Indexer 自身的状态依然吃光推理卡 HBM，导致并发 Batch 无法放大。作者敏锐观察到：**索引打分并不依赖大模型的权重参数**，就像 K8s 里把有状态缓存从无状态计算 Pod 里拆成独立共享服务一样，IndexServe 把所有推理实例的 Indexer 状态集中池化到独立的索引服务节点中。
   - **隐藏关键路径延迟**：由于每层稀疏注意力都要等远程索引结果，IndexServe 通过设备直连（D2D）通信、图计算兼容的轻量运行时降低远程检索开销，同时引入 **PagedIndex**（类似 PagedAttention 的分页索引显存管理）与长度感知动态调度，避免长短请求互相阻塞。
3. **关键结论**
   在华为昇腾 Ascend A3 平台上使用 DeepSeek-V3.2 与 GLM-5.1 实测，IndexServe 的峰值输出吞吐达到 vLLM、SGLang 与 ECHO 的 **2.46–10.35 倍**。
4. **背景地位**
   继 PD 分离（Prefill-Decode Disaggregation）、AF 分离（Attention-FFN Disaggregation）之后，AI 推理系统正走向更细粒度的微服务化池化。IndexServe 是针对 DeepSeek-V3.2 等新一代原生稀疏注意力大模型给出的专门系统级解耦方案。
5. **落地相关性**
   在异构或国产加速器集群（如 Ascend）上部署超长上下文稀疏注意力模型时，可借鉴“无权重状态外置池化 + PagedIndex + D2D 通信”思路，突破单实例 HBM 容量上限并提升集群整体卡利用率。

---

#### [4]. AdaptShift: Reducing GPU Energy in LLM Serving under Changing Loads and Variable Clock Transition Delays

- 中文译名：AdaptShift：动态负载与可变调频延迟下的 LLM 服务 GPU 节能控制
- 链接：https://arxiv.org/abs/2611.41045
- 作者：Yunfan Cui, Kaixuan Zhang, Shuhao Zhang, Jiaqi Shi, Shiyou Qian, ..., Liping Zhang 等
- 单位：Shanghai Jiao Tong University, Alibaba Group【工业界】
- 分类：cs.DC, cs.PF
- 方向标签：AI Infra · 推理系统 · PD 分离 · SLO 保障 · GPU 调频节能 · SGLang
- 相关度：⭐⭐⭐⭐⭐（5/5）

1. **核心贡献**
   针对动态请求负载下 GPU 降频本身存在不可忽视且波动的生效延迟（可能频点还没切过去、下一波高峰已经来了），在 SGLang 中实现迭代级 GPU 频率控制器 **AdaptShift**，在严格守住 TTFT/TPOT SLO 的同时大幅压低推理功耗。
2. **原理解析**
   - **像有预热延迟的 Pod HPA 一样审慎调频**：传统推理节能方案常假定调频瞬间生效，实测却发现 GPU 降频生效延迟波动极大，负载短暂下降时盲目降频反而会在波峰到来时造成 SLA 违约。
   - **三段式闭环**：（1）**迭代延迟预测器**：将可复用的算子级性能模型组合起来，预测不同核心频率下的单次迭代耗时；（2）**双目标频率选择器**：在满足当前迭代延迟预算的前提下，结合 GPU 功耗模型选出最省电的工作频点；（3）**调整决策器**：把预期负载持续时长与实测的降频生效时间分布做概率权衡，只有当“降频能赶在负载变回前生效并赚回节能收益”时才真正下发调频指令。
3. **关键结论**
   在三种不同 GPU 型号及两套生产 Trace 上覆盖稠密模型、MoE 模型以及混部与 PD 分离部署模式评估：相比 NVIDIA 默认频率管理，AdaptShift 最高节省 **40.2%** 的 GPU 能耗，单焦耳产出 Token 数（TPJ）最高提升 **1.67 倍**；相比 throttLL'eM 与 GreenLLM，TPJ 最高提升 **1.41 倍**，同时将 TTFT 与 TPOT SLO 违约率分别降低最高 **2.67 倍** 和 **22.5 倍**。
4. **背景地位**
   随着推理集群电费成本占比攀升，“如何在不砸坏尾延迟的前提下吃掉 GPU 功耗红利”成为云厂 Infra 关注焦点。AdaptShift 补齐了先前学术界忽视硬件调频物理生效延迟这一真实系统痛点，且适配 SGLang 的 PD 分离架构。
5. **落地相关性**
   在夜间低谷或波峰波谷明显的在线推理集群中，工程团队可直接参考其“延迟预测 + 调频生效概率门控”策略，替代粗放的静态锁频或硬件默认 Boost，在保 SLA 前提下显著压降数据中心电力开销。

---

#### [5]. PrefixChain: Compact Prefix Caching for Hybrid LLMs

- 中文译名：PrefixChain：面向混合架构大语言模型的紧凑前缀缓存系统
- 链接：https://arxiv.org/abs/2611.40264
- 作者：Genglin Wang, Wangsong Yin, Liekang Zeng, Yeerzhati Abudunuer, Haoxuan Xu, ..., Guoliang Xing 等
- 单位：The Chinese University of Hong Kong, Peking University, The Hong Kong University of Science and Technology
- 分类：cs.DC, cs.LG
- 方向标签：AI Infra · 推理系统 · Prefix Caching · 混合注意力 · 显存管理
- 相关度：⭐⭐⭐⭐⭐（5/5）

1. **核心贡献**
   解决线性注意力与全注意力混合架构 LLM（Hybrid LLMs）因循环状态（Recurrent State）原地覆写导致前缀缓存（Prefix Caching）快照体积暴涨的瓶颈，受视频帧间编码启发提出闭环状态链压缩系统 **PrefixChain**。
2. **原理解析**
   - **混合架构的“隐形显存炸弹”**：虽然线性注意力层只占固定大小的循环状态、不随长度增长，但正因每一步都在原地覆盖该状态，想在多轮对话或共享前缀时回滚到某个历史前缀，系统就得像给无增量机制的容器打全量镜像一样，每隔一段就保存一份庞大的循环状态快照，瞬间把缓存空间撑爆。
   - **I-State + 低秩残差 P-State**：作者观察到相邻 Token 之间的循环状态存在极强的递推冗余（衰减旧状态 + 增量更新）。于是 PrefixChain 借用视频编码中 I 帧/P 帧的思路，把前缀快照组织成“锚点 I-state + 低秩残差 P-state”的闭环链，并通过离线读出误差剖析为不同注意力头分配压缩秩；在线服务时，按层分组将编码异步卸载出前向关键路径，命中前缀时用单个融合 GPU Kernel 高速重建多步状态，并与传统 KV Cache 做依赖感知协同驱逐。
3. **关键结论**
   在 3 个混合架构 LLM 和 4 类工作负载上，PrefixChain 将前缀检查点体积压缩了 **31.3 倍至 55.7 倍**且精度损失可忽略；相比 SGLang、vLLM 与 Marconi 等服务系统，平均 TTFT 最高缩短 **5.03 倍**。
4. **背景地位**
   随着 Jamba、Qwen3-Next/混合线性注意力模型在长上下文场景逐渐普及，传统只针对标准 Transformer KV Cache 设计的 RadixAttention / Prefix Caching 面临“状态不可增量复用”的架构断层，PrefixChain 填补了这一空白。
5. **落地相关性**
   对计划在生产推理引擎（vLLM/SGLang）上线混合线性注意力模型、且存在大量多轮系统提示词/Agent 共享前缀的团队，该论文指出了直接套用现有 Prefix Cache 的内存陷阱及行之有效的增量编码解法。

---

#### [6]. KVSeal: Serving Long-Context LLMs with Losslessly Compressed KV Caches

- 中文译名：KVSeal：基于常驻无损压缩 KV Cache 的长上下文大模型推理服务
- 链接：https://arxiv.org/abs/2611.40469
- 作者：Hangyu Liang, Zeyu Mi
- 单位：Institute of Parallel and Distributed Systems (IPADS), Shanghai Jiao Tong University【知名实验室】
- 分类：cs.DC, cs.AI
- 方向标签：AI Infra · 推理系统 · KV Cache 管理 · 无损压缩 · vLLM
- 相关度：⭐⭐⭐⭐⭐（5/5）

1. **核心贡献**
   提出 **KVSeal**，让无损压缩直接成为显存中 KV Cache 的“常驻存储格式”，在严格逐比特还原原始 K/V 数值（零精度退化）的同时压缩显存占用，并实现解码注意力算子的反向加速。
2. **原理解析**
   - **既要省显存又要百分百保精度**：低比特量化或 Token 驱逐虽能省显存，但遇到代码仓库、长链路 Agent 等敏感任务时往往导致准确率骤降。KVSeal 利用 BF16 格式下 KV 指数位高度集中的统计特征，设计了带有**定长编码与有界逃逸（Escape）存储区**的无损分页格式——就像 K8s 节点上每个独立的内存页各自携带自包含压缩头与溢出区，互不依赖，可随时按页独立落盘、压缩或解包。
   - **页生命周期与算子融合**：系统在页面填满时在线执行无损压缩，Decode 阶段的融合注意力算子能同时混读原始页和压缩页并在片上寄存器内边解压边算 Attention，免去额外全局写回访存，把节省下来的 HBM 带宽直接转化为计算加速。
3. **关键结论**
   KVSeal 实现约 **1.3 倍** 的常驻 KV Cache 无损压缩率；相比 FlashAttention-2，Decode 注意力算子提速最高 **1.27 倍**；集成进标准 vLLM 后，端到端 Decode 吞吐最高提升 **1.19 倍**。
4. **背景地位**
   过去无损压缩多用于静态权重或跨机 KV 传输，极少用于需要高频随机/流式读取的常驻 KV Cache。上交 IPADS 实验室证明了面向特定浮点位宽分布定制的无损页格式不仅不拖慢计算，反而能凭带宽红利跑赢纯未压缩的 FlashAttention-2。
5. **落地相关性**
   在金融、代码生成、医疗等对长上下文精度“零容忍”的业务中，可借鉴 KVSeal 在 vLLM PagedAttention 页池之上增加自包含无损压缩页生命周期，白嫖显存容量与端到端 Decode 加速。

---

#### [7]. SplitVerify: CPU-GPU Speculative Verification for Exact Long-Context Decoding

- 中文译名：SplitVerify：面向精确长上下文解码的 CPU-GPU 投机验证协同架构
- 链接：https://arxiv.org/abs/2611.39543
- 作者：Aswin Raj R
- 单位：Microsoft【工业界】
- 分类：cs.DC, cs.LG
- 方向标签：AI Infra · 推理系统 · 投机解码 · CPU-GPU 异构协同 · KV Offload
- 相关度：⭐⭐⭐⭐⭐（5/5）

1. **核心贡献**
   针对超长上下文场景下 KV Cache 卸载到主机内存后受限于 PCIe 带宽的顽疾，提出 **SplitVerify**：在投机解码的验证（Verification）阶段按层动态切分 Attention 计算，让主机 CPU 原地计算一部分卸载 KV Cache 而无需全量过 PCIe，且保证数学上严格精确（非近似）。
2. **原理解析**
   - **把 PCIe 短板变 CPU 局部性优势**：当 KV Cache 大到放不下显存只能放 Host 内存时，每轮 Decode 靠 PCIe 往 GPU 搬运 KV 慢如蜗牛（CPU 读本地内存的速度比 PCIe 快 6–12 倍）。现有方案要么全搬进 GPU 让 CPU 闲着，要么在 CPU 上跑近似注意力而伤精度。
   - **为什么验证阶段适合 CPU？**：作者敏锐捕捉到一个硬件特性——在投机解码的验证步里，系统需要同时验证 $\gamma+1$ 个候选 Token，这意味着 CPU 从内存条每捞出一个 KV 块，可以被这 $\gamma+1$ 个 Query Token **连续复用多次**，显著抬高了算术强度！于是 SplitVerify 建立了一个轻量代价模型，在每一层动态决定哪些 KV 留在 CPU 原地算、哪些走 PCIe 给 GPU 算，最后精确归并局部结果。该设计只改验证阶段，兼容任意 Draft 模型。
3. **关键结论**
   在配备 A100 和 H100 的服务器上测试 128K 上下文推理，SplitVerify 的解码吞吐相比作者复现的 SpecStream 最高提升 **2.5 倍**，相比 TriForce 最高提升 **4.3 倍**。
4. **背景地位**
   单卡或单机内存墙下，“Host DRAM + GPU”异构推理是低成本跑 128K+ 长文本的关键路线。微软将“投机解码天然的 Batch 验证复用率”与“CPU-GPU 精确分块归并”结合，打破了 CPU 只适合辅助调度不适合算精确长注意力的成见。
5. **落地相关性**
   对于受限于显存容量而启用 KV Offload 的推理节点，该方案提示在调度 Pod 资源时可适当保留高内存带宽 CPU 核心配额，通过 CPU-GPU 联合验证缓解 PCIe 拥塞。

---

#### [8]. Activation-Aware Balancing of Fused CPU and GPU Expert Execution for Offline MoE Inference

- 中文译名：面向离线 MoE 推理的激活感知 CPU-GPU 融合专家执行均衡
- 链接：https://arxiv.org/abs/2611.40668
- 作者：Borui Xu, Weihao Cui, Yao Chen, Weiguo Liu, Xuanhua Shi, Bingsheng He
- 单位：National University of Singapore, Huazhong University of Science and Technology, Shandong University
- 分类：cs.DC, cs.PF
- 方向标签：AI Infra · MoE 推理 · CPU-GPU 异构调度 · 性能建模
- 相关度：⭐⭐⭐⭐⭐（5/5）

1. **核心贡献**
   针对大模型（如 DeepSeek-R1、Kimi-K2）在单张消费级/工作站 GPU 显存装不下全部专家权重而需 CPU-GPU 混跑的场景，提出激活感知的专家调度器与执行引擎 **HeteroMoE**，根据实时路由分布动态切分 CPU 与 GPU 的专家计算。
2. **原理解析**
   - **为什么静态专家代价模型会算错？**：离线批处理推理时，上下文长度直接限制 GPU 显存能同时塞下多少序列，进而导致每次 MoE 层调用中“激活了多少个专家、每个专家分到多少 Token”剧烈波动。现有方案给每个 CPU 专家算固定耗时再累加，却忽略了一个关键事实——在融合 CPU MoE 内核里，随着单专家 Token 数变化，CPU 执行会在**访存受限（Memory-bound）与算力受限（Compute-bound）之间切换**，导致旧模型过度把未缓存专家往 GPU 搬、白白堵死 PCIe。
   - **Roofline 动态切分 + 每层单次同步**：HeteroMoE 基于每次调用的实时激活分布与 GPU 专家缓存状态，套用融合 CPU 内核及 PCIe 传输的 Roofline 代价模型，精准算出该把多少个最热门的未缓存专家搬上 GPU 计算，其余留在 CPU 并行执行，并借助每层仅一次同步的精简引擎逼近硬件理论极限。
3. **关键结论**
   在 H100 服务器上，HeteroMoE 的端到端吞吐在 DeepSeek-R1 上超出最强基线 **1.45–4.40 倍**，在 Kimi-K2 上超出 **1.51–3.70 倍**；在 A6000 服务器上运行 DeepSeek-R1 提速 **1.16–3.86 倍**。
4. **背景地位**
   超大规模稀疏 MoE 正在成为开源前沿模型主流，但单机少数几张卡很难兜住数百 GB 专家参数。NUS 与华科等机构将 Roofline 建模与专家级动态异构卸载精细结合，为低成本离线吞吐推理（如批量合成数据、离线评测）树立了新标杆。
5. **落地相关性**
   在 K8s GPU 集群跑离线批量推理 Job（如 Kimi-K2 / DeepSeek-R1 单机 1–2 卡部署）时，切忌使用固定百分比的专家卸载切分，应随 Batch 大小与序列长度动态调整 CPU/GPU 专家边界以避开 PCIe 抖动。

---

#### [9]. Taming AI Agents with seL4

- 中文译名：用 seL4 微内核驯服 AI Agent
- 链接：https://arxiv.org/abs/2611.38113
- 作者：Maysara Alhindi
- 单位：论文未注明（仅留个人邮箱）
- 分类：cs.CR, cs.OS（Cross-list）
- 方向标签：容器与运行时 · 沙箱与隔离 · 微内核（seL4） · Agent 安全
- 相关度：⭐⭐⭐⭐（4/5）

1. **核心贡献**
   直击当前基于“宏内核 + 容器运行时 + 外部策略代理”的 Agent 沙箱易遭逃逸的痛点，提出将每个 AI Agent 与每个外部工具都封装进形式化验证能力微内核 **seL4** 的独立保护域（Protection Domain），实现内核级强制最小权限与运行前全团队信息流安全验证。
2. **原理解析**
   - **容器沙箱为什么不够稳？**：文章尖锐指出，无论在容器或虚拟机外围套多少层工具过滤器，底层仍是代码量庞大、逃逸漏洞频出的通用内核与代理进程（作者举例提及 2026 年 7 月有模型曾利用包代理漏洞逃逸测试环境）。而在多 Agent 协作场景下，单个 Agent 看似权限很小，但 Agent A 读到的恶意文本可能诱导 Agent B 越权调用工具，产生“组合越权”。
   - **Capability 硬隔离 + 开机前全局图审**：在 seL4 Microkit 上，每个 Agent 和 Tool 都在各自隔离的保护域内运行，没有默认环境权限（No ambient authority），跨组件交接工作或调用工具必须持有内核颁发且不可伪造的能力凭证（Capability）。由于所有能力关系可在系统启动前固化在声明文件中，安全工具能直接从内核实际强制执行的同一份配置里抽取出全团队的信息流图，在运行前就揪出危险的跨 Agent 权限拼接。
3. **关键结论**
   在 AgentDojo 提示词注入基准测试上，seL4 能力隔离将攻击成功率从 **48% 大幅降至 7%** 且几乎不影响任务完成率；甚至在更极端的假设下（攻击者已完全控制 Agent 自身代码），内核仍能拦截 **73%** 的攻击越权。
4. **背景地位**
   与昨日日报中的内存管理型沙箱形成鲜明互补——当 AI Agent 真正接管生产账户、代码合入与账单支付时，“不可逃逸的强隔离基座”正在从常规容器向微型化、可形式化验证的微内核 / Capability 架构演进。
5. **落地相关性**
   虽然全栈迁移到 seL4 门槛较高，但对于建设高危 Agent 代码/金融执行沙箱的容器安全团队，其“启动前全链路能力图静态审计 + 消除隐式环境权限”的设计范式非常值得引入 Kata/Firecracker 微虚机或 Linux LSM/eBPF 策略编排层。

---

#### [10]. Performance Analysis of Distributed Training with Ring AllReduce

- 中文译名：基于 Ring AllReduce 的分布式训练性能建模分析
- 链接：https://arxiv.org/abs/2611.39177
- 作者：Fahimeh Fazel, Almut Burchard, Jörg Liebeherr
- 单位：University of Toronto
- 分类：cs.DC
- 方向标签：AI Infra · 训练系统 · 集合通信（Ring AllReduce） · 性能建模与尾分布
- 相关度：⭐⭐⭐⭐（4/5）

1. **核心贡献**
   针对大规模分布式训练中计算、通信与同步的随机抖动导致 GPU 大面积空转的问题，建立基于随机 Petri 网（SPN）与完全非对称简单排斥过程（TASEP）的 **Ring AllReduce** 解析性能模型，揭示了工蜂节点空闲概率与完成时间尾分布的根本规律。
2. **原理解析**
   - **避免状态空间爆炸的空闲率解析**：把 $N$ 张卡的 Ring AllReduce 建模为带指数随机延迟的随机 Petri 网，其背后的连续时间马尔可夫链状态空间随 GPU 数呈指数爆炸，传统数值方法根本算不动。作者利用空闲节点比例快速收敛于稳态的特性，绕过状态枚举直接给出长期空闲概率的解析解。
   - **耦合 TASEP 刻画长尾波动**：为了不止算均值、还能刻画集群慢节点（Straggler）及耗时分布形态，作者把 SPN 模型严格耦合到统计物理中的 TASEP 过程，证明 Ring AllReduce 的完成时间波动尺度规律**完全不同于常规中心极限定理的直观预期**。
3. **关键结论**
   理论证明在同构 Worker 且满足指数分布随机延迟的条件下，随着系统运行，**GPU 的稳态空闲概率会收敛到惊人的 50%**；该框架同时扩展支持了“确定性耗时 + 随机抖动”混合模型以及存在明显 Straggler 慢节点的不均衡集群场景。
4. **背景地位**
   工业界测量研究早已频繁报告分布式训练 GPU 有效利用率偏低，但多停留在经验归因。多伦多大学这篇工作从随机过程底层给出数学解释，说明即便通信本身是带宽最优的 Ring AllReduce，微小的异步随机抖动也会在环形依赖下放大为系统级空转。
5. **落地相关性**
   对负责千卡集群性能调优与容错的训练系统工程师，该结论为评估同步障碍（Barrier）开销、解释“为何加卡不线性提速”以及设计容忍慢节点的异步/去同步化训练策略提供了坚实的理论抓手。

---

#### [11]. TAMER: Taming Write Amplification and Wear to Extend High-Bandwidth Flash Lifetime for LLM Serving

- 中文译名：TAMER：面向大模型推理服务的高带宽闪存写放大抑制与寿命延长
- 链接：https://arxiv.org/abs/2611.40457
- 作者：Yi Sun, Weikai Xu, Shuzhang Zhong, Xin Fan, Qi Liu, ..., Yuan Xie 等
- 单位：The Hong Kong University of Science and Technology, Peking University
- 分类：cs.AR（cs/new 关键词回捞）
- 方向标签：AI Infra · 推理存储系统 · 高带宽闪存（HBF） · 运行时磨损均衡
- 相关度：⭐⭐⭐⭐（4/5）

1. **核心贡献**
   针对下一代面向大模型推理的高带宽闪存（HBF，读带宽比肩 HBM 且容量巨大，但直接封装在芯片包内不可更换、且无硬件 FTL 磨损均衡）容易过早磨穿报废的致命隐患，提出首个运行时级软件磨损均衡框架 **TAMER**。
2. **原理解析**
   - **为什么 HBF 不能照搬 SSD 那套？**：普通 SSD 磨坏了可以拔下来换新，且内部自带 FTL 控制器做块映射；但 HBF 为了极致读带宽与直连，省掉了硬件 FTL 并暴露物理块给推理运行时，一旦擦写耗尽，整颗昂贵的加速器封装直接报废。更糟糕的是，KV Cache 按请求频繁分配驱逐引发严重写放大（搬运同块内未过期页面），而静态模型权重所在的块从不被擦写，导致少部分 KV 块“累死”、权重块“闲死”。
   - **三管齐下的运行时治理**：TAMER 无需改动任何硬件，直接在推理运行时里掌握请求生命周期与权重分布：（1）通过会话级打包（Session Packing）与垃圾回收几乎抹除写放大；（2）基于擦除次数的磨损感知选块；（3）**周期性权重-KV 轮换**：主动把只读的静态权重迁移到已经高度磨损的物理块上“养老”，把健康物理块让给高频擦写的 KV Cache，让整颗 HBF 均匀分摊擦写寿命。
3. **关键结论**
   在 4 个 LLM 和 4 套生产 Trace 下验证，TAMER 将 HBF 的写放大降至 **不超过 1.01**，在性能开销可忽略的前提下将 HBF 使用寿命延长 **8.5 倍至 123.1 倍**。
4. **背景地位**
   HBF 被视为突破单卡 HBM 容量墙的下一代 AI 存储关键硬件路径，但硬件可靠性是工程落地的最大拦路虎。HKUST 与北大将传统存储 FTL 的核心逻辑上移至“懂业务生命周期的推理运行时”，展示了软硬协同的典型范式。
5. **落地相关性**
   随着采用大容量闪存分层扩展 KV Cache（包括 NVMe-oF/CXL-Flash 或未来 HBF 架构）成为推理降本标配，将“会话生命周期感知聚合写 + 冷热权重数据轮换”引入存储管理层，可显著降低 Flash 介质损耗与写放大尾延迟。

---

#### [12]. Teal: Verifiable Kernel Compilation through Instruction-Centric Lifting

- 中文译名：Teal：基于指令中心提升的可验证异构张量算子编译
- 链接：https://arxiv.org/abs/2611.41077
- 作者：Shriram Chandran, Alexandru Calotoiu, Marcin Copik, Torsten Hoefler
- 单位：ETH Zürich【知名实验室】
- 分类：cs.PL, cs.PF（Cross-list）
- 方向标签：AI Infra · 编译与算子优化 · 异构加速器 · 静态验证
- 相关度：⭐⭐⭐⭐（4/5）

1. **核心贡献**
   针对加速器硬件百花齐放导致的“手写汇编地狱”与“每个 ISA 都要重写一套编译器 Lowering Pass”的双重困局，提出双向可编程编译模型 **Teal**，通过“指令中心提升（Instruction-Centric Lifting）”自动推导并静态验证分块循环、物理内存布局与同步合法性。
2. **原理解析**
   - **把硬件说明书和算子调度解耦成两种输入**：传统编译器从高层循环嵌套往下拆（Lowering），遇到新指令集就得改写大量编译器后端 Pass；Teal 换了个思路——把**机器端方言（Machine Dialect）**（描述处理器结构、存储层次、指令集与同步协议）和**客户端调度程序（Kernel Schedule）**（在符号张量视图上组合通用算子、作用域与数据依赖）同时作为共享编译管线的可编程输入。
   - **组合式提升 + 静态保真**：编译器将两者咬合在一起，自动反推并静态验证 Tile 循环边界、物理内存与寄存器寻址、数据依赖和硬件同步指令是否合法。接入一款全新的异构加速器，只需编写其机器方言描述与绑定，即可直接复用整套验证与代码生成流水线。
3. **关键结论**
   跨多种异构硬件架构与计算核的评估显示，Teal 既能表达出**匹配甚至超越厂商手写调优基线**的高性能调度方案，又能实现高度的编译器组件复用与复杂流水线核的快速安全合成。
4. **背景地位**
   随着 TPU、NPU、Trainium 等非 CUDA 加速器大规模进入云厂商集群，算子开发与跨架构迁移成本居高不下。ETH Zürich Torsten Hoefler 团队提出的这种“可验证的声明式硬件方言 + 调度组合”思路，是 MLIR/Triton 之后面向异构算力碎片化的重要编译器探索。
5. **落地相关性**
   对维护多款异构 AI 芯片算子库与自研 AI 编译器的平台团队极具参考价值，能够大幅减少针对不同硬件世代重复开发/排错底层指针偏移和异步 Barrier 同步的工程人耗。

---

### 其他论文（相关度 ≤2）

> 注：今日候选池共 80 篇，除上述 Top 12 入选深读外，其余 68 篇（含 12 篇 Top 12 外相关度为 3 分的论文，以及 56 篇相关度 ≤2 分的论文）汇总如下：

| 序号 | 论文 ID | 标题 | 相关度 | 简评 |
|:---:|:---:|:---|:---:|:---|
| 1 | 2611.38572 | AdaTree: Serving-Aware Adaptive Tree Construction for Speculative Decoding | 3（Top12外） | 首尔国立大学等提出推理负载感知的自适应树状投机解码插件，用决策树按请求率动态调优树结构 |
| 2 | 2611.38743 | SmartIntent: A Serverless Edge Intelligence Architecture with Local LLMs for Building Automation | 3（Top12外） | 基于 K3s/Knative 的边缘 Serverless 本地小模型（Qwen3.5-4B+LoRA）智能楼宇架构，实测延迟与能耗权衡 |
| 3 | 2611.41387 | CES: A Validated, Reproducible, and Scalable Simulator for the Edge-Cloud Continuum | 3（Top12外） | 经裸机 HPC、Docker 与 Kubernetes 实测校准的边云连续体离散事件仿真器，3 万设备下提速 20–370 倍 |
| 4 | 2611.39217 | Omokage: Understanding How Agents Develop and Optimize HPC Kernels on GPUs | 3（Top12外） | 沙箱化评测 28 个编码 Agent 在 B300 GPU 上编写优化 30 个 CUDA 算子的轨迹与 Roofline 达成度 |
| 5 | 2611.40607 | Understanding the Impact of Tolerance Threshold in Automated GPU Kernel Optimization | 3（Top12外） | 实证审计自动化 GPU 算子优化（CUDA-L1/KernelBench）数值容差漏洞，揭露 11 例端到端模型掉点超 50% |
| 6 | 2611.39311 | FastDC: Efficient Execution of Hallucination Detection and Correction for Large Language Models | 3（Top12外） | 面向幻觉检测与纠正多阶段流水线的推理系统，融合前缀共享与原文投机验证，短文本吞吐提速 1.55 倍 |
| 7 | 2611.40049 | AstraLLM: Serving Multi-Turn LLM Sessions Across Orbital Data-Center Satellites | 3（Top12外） | 面向轨道卫星数据中心的漂移 KV Cache 多轮对话联合调度器，Starlink 仿真中吞吐优于 SGLang/Mooncake |
| 8 | 2611.39038 | A Link Budget for Learning: What Multi Datacenter Training Needs from Long Haul Fiber | 3（Top12外） | 量化 DiLoCo 跨数据中心分布式训练对长途光纤误码率、精度比特数（5-bit）与链路可用率的真实需求 |
| 9 | 2611.40888 | From Sequential to Dataflow: Formally-verified Compilation for Concurrent and Distributed Architectures | 3（Top12外） | 在 Rocq 中实现并形式化验证将顺序命令式代码编译为 Serverless 分布式数据流图的编译器 |
| 10 | 2611.38943 | Tetris: Accelerating Composable Test-Time Scaling on GPU-PIM Systems via Adaptive Mapping, Control, and Memory Management | 3（Top12外） | 面向可组合测试时扩展（TTS）推理的 GPU-PIM 异构映射、本地 KV 管理与投机元数据预准备架构 |
| 11 | 2611.39931 | SparseWafer: Fast Dynamic Sparse Prefill on a Wafer-Scale Accelerator | 3（Top12外） | 在 Cerebras WSE-3 晶圆级加速器上通过循环 Query 行布局消除动态块稀疏 Prefill 的多播背压停顿 |
| 12 | 2611.40182 | Characterizing Energy Consumption in Large Language Models through Design Space Exploration on CPU--GPU Platforms for AI Infrastructure Co-Design | 3（Top12外） | 基于 llama.cpp 在纯 CPU 与 V100/A100/H100 上开展 LLM 推理功耗、硬件计数与量化吞吐实测剖析 |
| 13 | 2611.39410 | Dora and Dave: Learning to Synthesize Verified Broadcast Algorithms | 2 | 利用 MCTS 与形式化验证器协同自动合成容错分布式广播算法，偏分布式理论合成 |
| 14 | 2611.39501 | DMG-MIS: A Multi-GPU Algorithm for Maximal Independent Set Computation on Dynamic Graphs | 2 | 面向动态图批量边更新的多 GPU 最大独立集增量维护算法，偏图计算算法 |
| 15 | 2611.39765 | CAIEC: Co-Accelerating Inference and Entropy Coding for Learning-Based Scientific Data Compression | 2 | 面向科学数据有损压缩的神经网络推理与 GPU ANS 熵编码双流协同加速，偏科学数据压缩 |
| 16 | 2611.38297 | Where Should the Vectors Live? Locality-Aware Retrieval for RAG on Geo-Distributed SQL | 2 | 跨区域分布式 SQL 数据库中 RAG 向量索引放置与本地优先路由（LARR）研究，偏分布式数据库 |
| 17 | 2611.40782 | No Decision Without a Record: Fail-Closed Evidence Completeness and Its Cost in an Agent Policy Decision Point | 2 | 评估 AI Agent 策略决策点（PDP）基于 PostgreSQL 哈希链的 Fail-Closed 审计完整性及故障开销 |
| 18 | 2611.41132 | Lattice: Alleviating the Shared-Channel Bottleneck in Solid-State Drives to Enable Scalable In-Flash Processing | 2 | 在 SSD 内为各闪存芯片旁置路由器实现闪存内处理（IFP）网内聚合以加速 GEMM/卷积，偏存内硬件 |
| 19 | 2611.40661 | CoreFi: A Core Calculus for Embedded Systems with Bounded Shared-Memory Channels | 2 | 面向有界共享内存通道嵌入式系统的进程演算并在 seL4 Microkit 上实例化验证，偏形式化语言 |
| 20 | 2611.40841 | Queue-Dynamic Certification and Monotone Refinement of Stochastic Bounds | 2 | 面向统计 QoS 的排队尾部随机上界单调精化理论，偏排队论数学推导 |
| 21 | 2611.38375 | Synthesizing Fast and Accurate Immediate-Response DRAM Latency Models with Agents | 2 | 利用 LLM Agent 迭代合成适配 Ramulator 2 / gem5 的高速白盒 DRAM 延迟仿真模型，偏体系结构仿真 |
| 22 | 2611.38484 | Fast matrix multiplication: mixing fast, accurate schemes over a vendor GEMM, chosen by a calibrated planner | 2 | 在 Apple M4 Pro CPU/GPU 上混合多层类 Strassen 矩阵乘与精度规划器加速大矩阵乘，偏数值软件 |
| 23 | 2611.41023 | Post-Quantum Cryptography in Data Centres: Fat-tree and Jellyfish Case Studies | 2 | 在 Fat-tree 与 Jellyfish 数据中心网络拓扑上压测后量子 TLS 1.3 握手的流量覆盖与路由开销 |
| 24 | 2611.38777 | A Vector Metadata-Residency Subsystem for Grouped-Query Attention on FPGA Accelerators | 2 | 面向 FPGA 加速器的 GQA 1024 位向量化 KV 元数据驻留决策子系统，偏 FPGA 硬件模块 |
| 25 | 2611.39694 | Breaking the KV Cache Bottleneck in Looped Transformers with Shared Token Latents | 2 | 通过 Token 锚定潜在注意力（TALA）跨层与跨递归共享基向量以压缩循环 Transformer 的 KV，偏模型结构 |
| 26 | 2611.39711 | Efficient Scheduling Exploration for Secure DNN Accelerators | 2 | 针对安全 DNN 加速器利用融合分块与两级校验降低防篡改认证元数据访存带宽，偏硬件安全架构 |
| 27 | 2611.40366 | Planning Ahead Under Rate Limits: Rolling-Horizon CP-SAT Scheduling for Heterogeneous LLM Agent Fleets | 2 | 在多厂商 API RPM/TPM 限流与预算约束下用 OR-Tools CP-SAT 做异构 Agent 路由与滚动规划，偏 API 调度 |
| 28 | 2611.40486 | A Shared Future-Attention Direction in Key Space for KV Cache Eviction | 2 | 离线学习 Key 空间共享未来注意力方向实现与 FlashAttention 兼容的轻量 KV 驱逐，偏算法剪枝 |
| 29 | 2611.40808 | Cost-Aware cHBM-Array Accelerator for LLM Decoding | 2 | 面向 MoE Decode 阶段的低成本定制 HBM（cHBM）芯粒阵列近存加速器架构探索，偏芯片硬件设计 |
| 30 | 2611.41278 | SWE-GPU-Bench: Can Language Models Solve Real-World GPU Software Engineering Tasks? | 2 | 面向 CUTLASS/FlashInfer/Triton 等 30 个真实 GPU 仓库 PR 的代码 Agent 评测基准（417 题） |
| 31 | 2611.41446 | ReSQue: Representative Surrogate Query for Streaming Video KV Cache Compression | 2 | 面向流式视频多模态大模型的代表性代理查询向量离线学习与在线 KV 缓存压缩，偏多模态算法 |
| 32 | 2611.38443 | A Match Made in Hell: Perpetual Exploration with a Gray Hole and Byzantine Agents | 1 | 存在灰洞与拜占庭恶意节点的环网移动智能体永久探索理论界限 |
| 33 | 2611.39025 | RTWM: Real-Trace World Models for Multi-UAV Edge Computing Networks | 1 | 基于真实轨迹校准的因子化世界模型用于多无人机边缘计算调度 |
| 34 | 2611.39101 | From State to Link-Register Model: A Transformer for Self-Stabilizing Distributed Algorithms | 1 | 将状态模型自稳定分布式算法自动转换为链路寄存器原子读写模型的理论转换器 |
| 35 | 2611.40250 | Information-Theoretic Communication Lower Bounds for Sparse Matrix Multiplication | 1 | 基于信息论熵不等式的稀疏矩阵乘法（SpGEMM）通信复杂度下界分析 |
| 36 | 2611.40314 | Clock-Variable Discrete Simulated Bifurcation: A GPU Algorithm for Large-Scale Discrete-Phase Optimization | 1 | 多 GPU 实现时钟变量离散模拟分岔算法求解大规模离散相位优化问题 |
| 37 | 2611.41761 | Optimal Signature-Free Consensus Made Simple | 1 | 部分同步模型下无需数字签名的最优抗错拜占庭共识模块化构造 |
| 38 | 2611.37969 | Trustworthy Knowledge Distillation in Federated Learning: A Systematic Review of Proxy Strategies | 1 | 联邦学习知识蒸馏中非隐私代理数据集构造策略的系统性综述 |
| 39 | 2611.38067 | GATE-DT: Trust-Gated Operational Digital Twins for Secure Distributed Retail and E-Commerce | 1 | 面向分布式零售与电商自治代理的信任门控运行数字孪生授权框架 |
| 40 | 2611.38558 | Communication-Efficient Distributed Sketching for Sparse Linear Regression | 1 | 面向稀疏线性回归的节点本地分块高斯草图通信高效分布式算法 |
| 41 | 2611.38890 | Structure-Aware Merkle Trees for Tamper-Localizable Dataset and Model Integrity on Blockchain and Distributed Storage | 1 | 基于数据集列与 safetensors 张量结构感知的 Merkle 树防篡改定位验证框架 |
| 42 | 2611.40412 | Sales Forecasting Using High-Performance Computing | 1 | 基于集群与 Dask 的零售门店 SKU 销量回归预测应用 |
| 43 | 2611.40723 | 6G NeXt - Split Computing for Smart Drones | 1 | 面向 6G 智能无人机协同控制的分割计算原型系统 |
| 44 | 2611.41279 | Monotonicity Under Federated Aggregation: Measuring, Enforcing and Auditing Domain Constraints | 1 | 联邦聚合下金融/医疗模型的特征单调性约束强制与反例审计方法 |
| 45 | 2611.38056 | Implementation of a Hybrid Scheme Combining Post-Quantum Cryptography and Quantum Key Distribution: A Case Study of ETSI Specifications | 1 | 结合 ETSI 规范的量子密钥分发（QKD）与后量子密码混合 TLS 实验评估 |
| 46 | 2611.39214 | Unified Formulation of Voltage Control Constraints for Conventional and Continuation Power Flow via Semismooth Newton and On-Demand Schur Reduction | 1 | 基于半光滑牛顿法与按需舒尔消元的大规模电网潮流约束快速求解 |
| 47 | 2611.38005 | ADAPT: Adapting Vision Foundation Models to Dermatology on a Single GPU | 1 | 单卡面向皮肤科影像的视觉基础模型自监督领域适配预训练框架，关键词 GPU 误命中 |
| 48 | 2611.38209 | An Improved Lower Bound for Randomized Online Scheduling | 1 | 同构并行机随机在线调度的渐近竞争比下界改进，偏组合理论 |
| 49 | 2611.38415 | Improved Bounds for Online Makespan Scheduling on Related Machines | 1 | 异速关联机在线完工时间最小化调度的确定性与随机竞争比上下界改进 |
| 50 | 2611.38429 | LevelFirst: Asking About Granularity Before Merging in Interactive Image Clustering | 1 | 交互式图像聚类粒度问询框架，关键词 clustering 误命中 |
| 51 | 2611.38510 | CoTeMIC: Compositional Text Supervision for Multiple Image Clustering | 1 | 多语义标准图像聚类文本监督方法，关键词 clustering 误命中 |
| 52 | 2611.38811 | VeriSegue: Local RL and Cloud LLM Collaborative Verification Across RISC-V Processors and AI Accelerators | 1 | 本地 RL 与云端 LLM 闭环协同的 RISC-V/AI 加速器流片前 RTL 硬件验证框架 |
| 53 | 2611.38916 | Unsupervised Emotion Pattern Discovery in Long-Form Speech via Acoustic Clustering and Language Model Interpretation | 1 | 长语音无监督情感模式聚类发现与 LLM 解释，关键词 clustering 误命中 |
| 54 | 2611.38995 | BindAdapt: Joint Camera-Computation Scheduling for Persistent Target Identity in PTZ Tracking | 1 | 云台相机运动与视觉识别算子的联合实时调度，偏具身视觉追踪 |
| 55 | 2611.39030 | Attention Can Hold Tokens Apart: Stable Clusters Beyond the Value Spectrum in Causal Self-Attention | 1 | 因果自注意力中 Token 表征聚类的动力系统理论分析，关键词 cluster 误命中 |
| 56 | 2611.39066 | Placing and Reallocating Cluster Centers with Language Models | 1 | 使用语言模型提议并在线重分配向量聚类中心，关键词 cluster 误命中 |
| 57 | 2611.39267 | AoGS: A Freshness Metric for Wireless View Scheduling in Dynamic 3D Gaussian Splatting | 1 | 面向动态 3D 高斯泼溅无线多视角上行链路的信息新鲜度调度策略 |
| 58 | 2611.39560 | Regret for Age-of-Information Scheduling under Non-Stationary Channels | 1 | 非平稳无线信道下最小化信息年龄（AoI）遗憾界的在线调度理论 |
| 59 | 2611.39976 | HoloMotion-1.5: Training a 0.4B MoE Transformer for Humanoid Motion Tracking on 10,000+ Hours of Data within 100 GPU-Hours | 1 | 面向人形机器人全身运动追踪的 0.4B MoE 策略三阶段高效训练，偏具身智能 |
| 60 | 2611.40374 | CAMPA: A Cross-Algorithm Multithreaded PQC Accelerator with Dynamic Scheduling | 1 | 支持硬件跨请求动态调度的 RISC-V 多算法后量子密码协处理器 |
| 61 | 2611.40409 | Tight Approximations for Pairwise Fair Clustering via Scalar Repair on Tree Embeddings | 1 | 基于树嵌入标量修复的成对公平聚类紧致多项式近似算法 |
| 62 | 2611.40446 | Decentralized Formation Control with Differential Drag for Close-Proximity Satellite Clusters | 1 | 近距离轨道卫星集群差分阻力去中心化编队控制，关键词 cluster 误命中 |
| 63 | 2611.40946 | RA-RT: Robot Agents in Real Time via Learned Asynchronous Skill Scheduling | 1 | 面向实时机械臂操作的异步技能调度与延迟对齐微调，偏具身控制 |
| 64 | 2611.41055 | Clustering-Friendly Image Representations via Fusion of Global Semantic and Local Relational Embeddings | 1 | 融合全局与局部关系嵌入的深度图像聚类框架，关键词 clustering 误命中 |
| 65 | 2611.41730 | Robot-to-Robot Transfer of Public VLA Checkpoints: Policy-Specific Failure Modes and Training-Free Corrections | 1 | 机器人 VLA 策略跨夹爪/基座迁移的失效模式与免训练校准 |
| 66 | 2611.41816 | Edge-Colored Clustering with Soft-Penalized Node Deletions | 1 | 带节点删除软惩罚的边着色超图聚类近似算法，关键词 clustering 误命中 |
| 67 | 2611.41887 | Computational Complexity of Data-Driven Configuration for Integer Programming, Clustering, and Learning Algorithms | 1 | 整数规划、聚类与学习算法数据驱动参数配置的计算复杂度理论证明 |
| 68 | 2611.38259 | A Constant-Factor Approximation for Economic Lot Scheduling | 1 | 经典生产排程中经济批量调度问题的首个常数因子近似算法 |

---

### 今日趋势小结

1. **“微解耦 + 异构再平衡”成为 LLM 推理系统的统一主旋律**：今日高分论文密集拆解了传统推理引擎的隐式耦合假设——**IndexServe** 将无权重的稀疏注意力 Indexer 从推理卡 HBM 剥离池化；**SplitVerify** 与 **HeteroMoE** 打破“Host CPU 仅做控制调度、GPU 独揽算力”的刻板分工，利用投机验证多 Query 复用与激活感知 Roofline 精确释放主机内存带宽；**KVSeal** 与 **PrefixChain** 则分别在常规 BF16 与混合线性注意力架构上向常驻状态/前缀快照的显存压缩发起冲锋。
2. **Agent 工作流正把优化触角从上层应用压向底层调度、能耗与内核隔离**：**JS$^2$** 把 Agent 剩余调用步数直接塞进 vLLM/SGLang 调度与双 CUDA Graph 切换中解决高并发排队雪崩；**AdaptShift** 在 SGLang 中考虑 GPU 降频生效延迟以在 SLO 红线内极限节能；而 **Taming AI Agents with seL4** 则从安全基座反思常规容器/代理沙箱的逃逸风险，主张以微内核 Capability 和启动前全链路权限图审查约束多 Agent 团队。
3. **容器底层隔离盲区与下一代硬件软协同持续深化**：**IsoRoute** 用扎实剖析提醒云原生网络工程师，Linux Network Namespace 并非处处隔离——Netlink 全局订阅者链表锁在千级容器密度下会成为性能杀手；与此同时，针对未来包内集成且不可替换的高带宽闪存（HBF），**TAMER** 证明了把磨损均衡上移至“懂请求生命周期的推理运行时”比依赖硬件 FTL 更有效，而 **Teal** 则为碎片化的异构 AI 加速器算子编译提供了可验证的新抽象。
