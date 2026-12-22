## arXiv 系统方向日报 · 2026-12-22

### 今日概览

- **抓取范围**：`cs.DC`（40 篇）、`cs.OS`（6 篇）、`cs.PF`（5 篇）及 `cs/new` 关键词补充（17 篇，源自今日 968 篇新增总表），跨分类去重后共 66 篇候选（已排除 Replacements）。
- **入选深读**：12 篇（8 篇 5 分、4 篇 4 分，重点覆盖 AI Agent 毫秒级微虚机/跨快照内存复用沙箱、Meta 全球跨地域推理集群编排、KV Cache DMA/PCIe 恢复停顿消除、突发流量 TTFT SLO 调度、投机解码持久化 MegaKernel 融合、LLM 推理优化组合负向效应实证、分布式训练周期窗口无干扰监控、OS 特化策略自省自愈与 Serverless 计量验证）。
- **今日必读**：
  1. **Sandswap**: 提出计算与磁盘解耦的 stateless tinyVM 池化架构，通过 `virtio-fs` 热插拔 SandFS 实现暖路径 P95 0.88–0.96 ms 的 AI Agent 沙箱调度，在 Claude Code 实测中将沙箱层开销压至整个 Agent 循环的 0.1% 以内。
  2. **SnapWeave**: 中科院软件所与腾讯合作，利用 Agent 内存快照只读与私有 COW 特性构建基于文件系统 extent 的跨快照页缓存路由，并发启动 64 个 VM 内存下降 9.9%–30.6% 且延迟增幅不超过 4.8%。
  3. **GSP**: Meta Platforms 公开全球无地域边界服务编排系统（Global Service Placer），生产管理超 50 万台服务器与十万级 GPU，为其托管的 ML 推理服务实现 41% 的中位 GPU 节省率。
  4. **Perry**: 韩国高丽大学剖析 LLM 推理从 CPU 恢复 KV Cache 引发 TTFT 暴涨 24 倍的三大硬件根因（CPU 提交开销、DMA 队头阻塞与 SM 争抢），通过传输隔离与合并调度将平均 TTFT 降低 15%–96% 并跑满 95% PCIe 带宽。
  5. **Caesura**: 针对突发长上下文流量下 SGLang 的队头阻塞，以多步最优控制结合“有界贪心规划 + 释放感知推演”调度 Prefill，在双 B300 部署 400B 级 MoE 时 3 秒 TTFT 达标率升至 97.1%（L-Eval）与 88.5%（Mooncake）。
  6. **Spec-MK**: 百度提出将投机解码的目标验证、KV-cache 修正与草稿生成融合入单个 GPU 持久化 MegaKernel 并利用 SM 空窗并发执行，在 B200 上较 SGLang 提速 1.24–1.33 倍、较 vLLM 提速 1.32–1.55 倍。

---

### 逐篇解读

#### [1]. Sandswap: Compute-Disk Decoupled tinyVM Pooling for Millisecond AI Agent Sandboxes
- 中文译名：Sandswap：面向毫秒级 AI Agent 沙箱的计算与磁盘解耦 tinyVM 池化架构
- 链接：https://arxiv.org/abs/2612.29884
- 作者：Chaoyi Huang, Gangyi Luo
- 单位：论文未注明
- 分类：cs.DC, cs.AI
- 方向标签：容器与运行时 / 微虚机沙箱 / AI Agent 基础设施
- 相关度：⭐⭐⭐⭐⭐ (5/5)
1. **核心贡献**
   针对 AI Agent“思考几秒钟、工具执行仅 1 毫秒”的极端 IO 突发型负载与现有 microVM 恢复耗时数百毫秒的严重错配，提出计算与磁盘解耦的 **tinyVM 池化架构 Sandswap**（开源代码：`https://github.com/ChaoyiHuang/sandswap`），将沙箱切换延迟压低至 **1–2 毫秒**级。
2. **原理解析**
   作者先在真实 Claude Code（无头模式）追踪中算了一笔账：一次 54.61 秒的完整回合里，LLM API 等待占了 54.31 秒，真正跑工具只占 0.30 秒（读写一个 Python 文件仅 1.1–1.3 ms）；而传统有状态沙箱（如 E2B 约 570 ms、Agent Substrate 约 <500 ms）每次都要恢复整台微虚机内存快照并拉起 Guest OS，等于“为了拧一颗螺丝把整栋厂房重新通电装修一遍”，超过 99% 的算力都浪费在状态倒腾上。
   Sandswap 的破局思路非常类似云原生容器里的“无状态 Pod 预热池 + 远端 PV 热挂载”：它定义了一种叫 **tinyVM** 的无状态硬件隔离执行槽——运行定制加固 Linux 内核、没有持久化本地盘、空闲时里头只躺着一个 `PID 1 Warden` 守护进程。平台常驻维护一批干净的 tinyVM 池；当某个 Agent 的工具调用到来时，调度器直接把该 Agent 自己的根文件系统（**SandFS**）通过 `virtio-fs` 热挂进一个现成 tinyVM 跑完命令，再用异步换出（swap-out）卸载并清洗槽位归还池中，实现“留住干净的算力躯壳，只换走磁盘状态”。
3. **关键结论**
   - 延迟表现：暖路径网关 **P95 为 0.88–0.96 ms**，冷路径 **P95 为 1.99–2.19 ms**，异步换出约 **3.1 ms**。
   - 复用吞吐：单个 tinyVM 在理想节拍下最高达到 **183 reuses/s**，在真实流量下稳定在 **50–100 agent reuses/s**。
   - 端到端实测：在 Claude Code 裸机对比追踪中，6 次沙箱调用在 Sandswap 层的总额外开销仅 **8.2 ms**（平均每次 **1.37 ms**），占整个 Agent 循环不到 **0.1%**。
4. **背景地位**
   随着 E2B、Firecracker/Kata 成为 Coding Agent 标准沙箱底座，业内正急需解决高并发低密度工具调用的“快照恢复税”。Sandswap 将传统 VM 快照语义彻底重构为“无状态计算槽 + virtio-fs 根盘热插拔”，给出了极简且极具工程穿透力的微虚机池化范式。
5. **落地相关性**
   极高。对于正在自建或运维多租户 Agent 代码执行器（类似 Kata Containers / Firecracker 池化平台）的基础设施团队，可直接借鉴其“PID 1 Warden 驻留 + virtio-fs 挂载只读/差分 rootfs”设计，用容器级启动速度换取硬件虚拟化级隔离。

#### [2]. SnapWeave: Cross-Snapshot Page Sharing for Agent Sandboxes
- 中文译名：SnapWeave：面向 Agent 沙箱的跨快照内存页共享机制
- 链接：https://arxiv.org/abs/2612.30388
- 作者：Zhanbo Wang, Kai Lv, Jiangyun Zhu, Chengguang Xu, Feng Jin, Mingyu Li
- 单位：中国科学院软件研究所（系统软件重点实验室【知名实验室】）、中国科学院大学、Tencent（腾讯【工业界】）
- 分类：cs.OS
- 方向标签：操作系统内核 / 页缓存共享 / Agent 沙箱快照冷启动
- 相关度：⭐⭐⭐⭐⭐ (5/5)
1. **核心贡献**
   直击 AI Agent 沙箱频繁基于同源内存快照分支/恢复时“磁盘层通过 reflink 去重了、Linux 内存 Page Cache 却因 inode 不同而反复拷贝同一批物理页”的宿主机内存放大痛点，提出内核级跨快照页共享机制 **SnapWeave**。
2. **原理解析**
   在 K8s 宿主机上跑上百个树状分支的 Agent 沙箱时，大家常以为用了支持 `reflink`（写时复制）的文件系统就省了资源。但事实上，Linux 内核的 **Page Cache 是按文件 `inode` 索引的**——两个不同分支生成的新快照文件哪怕 90% 的磁盘 Extent 指向同一个祖先块，宿主机内核仍会老老实实把同一份 Python/Node 运行时内存页在物理 RAM 里缓存两份甚至几十份！
   历史上内核社区迟迟不敢做跨 `reflink` 文件的 Page Cache 共享，主要是怕遇到“文件被原地修改”或“偏移漂移”导致数据错乱。SnapWeave 敏锐抓住了 **Agent 内存快照“只读不可变 + Guest 内部以私有 COW（MAP_PRIVATE）映射”** 的天然安全属性：既然快照文件本身不会原地改写，它干脆用文件系统 Extent 离线编出一条“共享物理块源自哪个祖先文件及偏移”的索引，在 VM 发生缺页中断（Page Fault）时把不同快照的访问直接路由回那一个**规范源 inode（Canonical Source Inode）**。这就好比让不同 Pod 镜像层在宿主机内核里真正共享同一套 `folio` 物理页缓存，而不需要给每个共享片段拆出上千个分散的 `VMA`（虚拟内存区域）映射；同时系统还做了按源区间限界的预读（Bounded Readahead）、面向内存回收的反向映射追踪以及源快照文件的生命周期保活。
3. **关键结论**
   - 内存收益：在编码、检索、浏览器和桌面等 10 类任务中，并发运行来自 3 个不同检查点的 VM 时，平均执行期内存占用较标准按快照 `mmap` 恢复降低 **9.9%–30.6%**。
   - I/O 与缓存效率：在桌面任务顺序恢复场景下，快照磁盘读取字节数与最终缓存占用双双减少约 **40%**。
   - 并发扩展性：同时拉起 **64 个 VM** 时，SnapWeave 相比标准恢复延迟增幅不超过 **4.8%**，并比优化后的逐区间映射（per-range mapping）方案快 **2.1 倍**。
4. **背景地位**
   把文件系统 `reflink` 省磁盘的红利真正打通到了操作系统 Page Cache 省内存的最后一公里，非常契合当前大模型多分支探索（Tree-of-Thought / 并行 Coding Agent 分叉回滚）对单机高密度沙箱部署的刚需。
5. **落地相关性**
   极高。如果平台采用 Firecracker/QEMU 快照模式做 Agent 沙箱热分叉与回滚（类似于容器镜像 OverlayFS 的 Page Cache 去重诉求），SnapWeave 无需修改现有快照文件格式即可直接压低宿主机内存水位并加速冷启动。

#### [3]. Transforming the Cloud into a Planet-Scale Computer Without Regional Boundaries
- 中文译名：将云重塑为无地域边界的星球级计算机
- 链接：https://arxiv.org/abs/2612.30061
- 作者：Gerald Guo, Yaniv David, Marius Eriksen, Yubin Duan, Yatpang Cheung, ..., Chunqiang Tang 等
- 单位：Meta Platforms（【工业界】）
- 分类：cs.DC
- 方向标签：超大规模集群编排 / 跨地域调度 / AI 推理 GPU 成本优化
- 相关度：⭐⭐⭐⭐⭐ (5/5)
1. **核心贡献**
   披露 Meta 内部用于消除多 Region 运维泥潭的全球自动化服务放置系统 **Global Service Placer（GSP）**，接管全球数十个数据中心区域的副本选址、硬件/GPU 选型、容量规划与全球流量路由协同，把多地域云集群统一抽象为一台“无边界星球级计算机”。
2. **原理解析**
   在日常 Kubernetes 运维中，哪怕单集群调度已经很成熟，一旦业务跨出几十个 Region，架构师还是得人工操心一堆苦差事：选哪几个机房才能满足各地用户的延迟 SLO、每个区放多少个副本扛住潮汐吞吐、遇到机房级故障怎么容灾切换、全球 DNS/负载均衡路由怎么跟着副本走、AI 模型该配哪种代际的 GPU 最划算——人工拍脑袋不仅运维极重，而且经常为了保底而在各区堆满冗余 GPU。
   GSP 的思路相当于把 K8s Scheduler + Cluster Autoscaler + Multi-Cluster Federation + Global Traffic Manager 拧成了一个闭环控制面：业务方只需声明端到端延迟/吞吐 SLO 与容灾等级，不再关心底层 Region 边界；GSP 持续求解跨地域最优放置与异构硬件选型，让服务副本分布与全球流量路由自动对齐，动态榨干各地域闲置或性价比更高的算力池。
3. **关键结论**
   - 生产规模：GSP 目前已在 Meta 生产环境稳定托管跨全球数据中心超过 **50 万台（half a million）服务器** 及 **$O(100,000)$ 量级规模的 GPU** 集群。
   - GPU 降本效果：由 GSP 自动接管放置与硬件优化的机器学习推理模型，取得了中位数 **41%** 的 GPU 资源节省率。
4. **背景地位**
   在大模型推理与全球微服务算力成本居高不下的背景下，Meta 罕见地给出了十万卡级生产推理集群跨地域全局编排的实战答卷，证明“消除人工选 Region + 全局流量算力联合调度”依然能挖出高达四成的硬件红利。
5. **落地相关性**
   极高。多云/多 Region K8s 联邦架构师（如 Karmada / Volcano 多集群或全球推理网关团队）可重点参考其“SLO 声明式抽象 + 放置与全球路由耦合协同”的控制面设计思路。

#### [4]. Reducing KV Cache Restoration Stalls in LLM Serving
- 中文译名：消除 LLM 推理服务中的 KV Cache 恢复停顿
- 链接：https://arxiv.org/abs/2612.29939
- 作者：Hyunmok Choi, Younghun Go, Jaerim Park, Minchul Kang, Chuck Yoo, Gyeongsik Yang
- 单位：Korea University（高丽大学）
- 分类：cs.DC
- 方向标签：AI Infra / LLM 推理系统 / KV Cache 分层卸载与 PCIe DMA 调度
- 相关度：⭐⭐⭐⭐⭐ (5/5)
1. **核心贡献**
   揭示当前把“从 CPU 内存恢复 KV Cache”与 GPU 推理计算重叠时，平均 TTFT 仍会惨遭拖慢至理想值 **24 倍** 的深层硬件瓶颈，并提出协同 CPU、DMA 引擎与 GPU SM 的 KV 恢复引擎 **Perry**。
2. **原理解析**
   在 vLLM / LMCache 等支持 CPU Offload 的推理引擎里，工程界普遍认为只要开了异步 CUDA Stream 把 CPU 内存里的 KV Cache 边拷贝边计算，H2D 传输延迟就能被藏住。但作者用硬件级剖析撕开了这层幻想：看似“重叠”的背后，其实藏着三处致命堵点——第一，PagedAttention 把 KV 切成了海量细碎 Page，导致 CPU 侧疯狂提交成千上万个小拷贝指令（Copy Submission Overhead）；第二，大块 KV Cache 拷贝直接占死了唯一的 PCIe DMA 通道，把本该毫秒级送达的下一轮模型输入/元数据堵死在后面（**DMA 队头阻塞**）；第三，常规拷贝或搬运内核与推理前向计算争抢 GPU **流式多处理器（SM）**。
   **Perry** 就像给 PCIe 总线和 GPU 装上了“客货分流+集装箱转运”调度器：一方面把延迟极度敏感的模型输入（激活/控制数据）与笨重的批量 KV Cache 传输做通道隔离，杜绝队头阻塞；另一方面在 CPU 端把零碎的 KV 页拷贝聚合成大块连续 DMA 传输一次性刷过 PCIe，到达显存后再由极轻量的 GPU 本地 Scatter Kernel 原地摊开到各自 Paged 页框中，大幅削减 CPU 提交开销与 SM 抢占。
3. **关键结论**
   - 延迟改善：相比现有主流方案，Perry 将平均首字延迟（**TTFT**）降低了 **15%–96%**，端到端延迟降低了 **5%–92%**。
   - 带宽利用率：成功将可用 **PCIe 带宽利用率推高至 95%**。
4. **背景地位**
   随着长上下文与多轮 Agent 把 HBM 塞爆，CPU-GPU KV 分层存储已成标配，Perry 精准抓住了“逻辑上异步重叠、物理上却在 DMA/CPU/SM 三端互掐”的盲区，补齐了 Paged KV 卸载链路的性能短板。
5. **落地相关性**
   极高。正在优化 vLLM + LMCache、SGLang HiCache 或 Mooncake 等 CPU KV Cache 卸载链路的推理引擎团队，可以直接借鉴其“小拷贝聚合为大块连续 DMA + GPU 端 Scatter + 高优先级模型输入隔离”工程范式。

#### [5]. Caesura: SLO-Aware Prefill Scheduling with Release-Aware Rollout for Bursty Traffic
- 中文译名：Caesura：面向突发流量的 SLO 感知 Prefill 调度与释放感知推演
- 链接：https://arxiv.org/abs/2612.30744
- 作者：Zhixiang Zhou, Long Sha, Ming Chen, Yong Liu
- 单位：论文未注明
- 分类：cs.DC, cs.LG
- 方向标签：AI Infra / LLM 推理调度 / Prefill SLO 与 SGLang 优化
- 相关度：⭐⭐⭐⭐⭐ (5/5)
1. **核心贡献**
   针对生产环境中长上下文 Agent 突发流量导致推理引擎 TTFT SLO 雪崩的问题，提出基于多步最优控制近似求解的 Prefill 调度器 **Caesura**（开源代码：`https://github.com/Shawnpider/caesura-serving`），协同统筹请求绕过、抢占、SLO 截止时间与前缀复用。
2. **原理解析**
   文章披露了一个极具说服力的生产画像：在真实推理流量里，**超过 90% 的请求来自 Agent，平均 Prompt 长度高达 107k tokens**！当多个 Agent 并行派出子任务时，长上下文请求瞬间扎堆涌入。像 SGLang/vLLM 默认的偏顺序调度和 Chunked Prefill 立刻在两层遭遇**队头阻塞（HOL）**：一个巨无霸 Prompt 哪怕显存暂时装不下也会堵死排在后面的短请求（准入阻塞）；好不容易进去了，它的分块 Prefill 又会连着占掉好几个 Step（块间阻塞），造成大批短请求 TTFT 违约。
   想要乱序抢占调度，难点在于每一步相当于解一个受 Token 预算和 KV 显存双约束的**多维背包问题**，且当前步吃了显存会影响后面几十步的回收。Caesura 把它建模为跨步耦合的多步动态规划，并拆成两步在引擎单 Step 时间内快速近似：先由**有界贪心规划器（Bounded Greedy Planner）**优化单步“截止时间错失代理指标”，在满足前缀复用和显存约束下让快超时的短请求绕过或抢占；紧接着通过**释放感知推演（Release-Aware Rollout）**往前“多看几步”——如果预测马上有一批 Decode 请求就要输出完并腾出大块 KV 显存，调度器就主动插播几步短 Decode 来加速腾笼换鸟，让更多长请求赶在 TTFT 死线前吃上计算。
3. **关键结论**
   - 旗舰模型实测：在 **2 张 NVIDIA B300 GPU** 部署 **400B 级开源 MoE 模型**、回放真实生产流量与两个公开负载时，Caesura 的规划器在 **3 秒 TTFT SLO** 下达标请求数达到最佳测试版 SGLang 调度器的 **1.7–4.2 倍**。
   - 完整算法达标率：加入释放感知推演后，TTFT SLO 达成率在 **L-Eval** 上提升至 **97.1%**，在 **Mooncake** 负载上提升至 **88.5%**，且在多模型与仿真实验上增益一致。
4. **背景地位**
   相比单纯改排队优先级或盲目做 PD 分离，Caesura 从“多步最优控制 + 显存释放前瞻”视角重新定义了单引擎/混部实例内的 Chunked Prefill 调度天花板，直面 100k+ 上下文 Agent 洪峰。
5. **落地相关性**
   极高。如果线上推理集群（如 SGLang / vLLM）面临长短 Prompt 混跑且存在突发 Agent 并发洪峰、频频触发 TTFT P99 告警，可重点参考其“DDL 代理函数绕过抢占 + 预判 Decode 释放腾挪显存”策略，且作者已开放 `caesura-serving` 实现供核验。

#### [6]. Spec-MK: Fusing the Draft and Target Models of Speculative Decoding in One Persistent MegaKernel
- 中文译名：Spec-MK：将投机解码的草稿模型与目标模型融合进单个持久化 MegaKernel
- 链接：https://arxiv.org/abs/2612.30452
- 作者：Wenxin Dong, Hui Xu, Mingqing Hu, Xuewu Jiao, Lin Liu
- 单位：Baidu Inc.（百度【工业界】）
- 分类：cs.DC
- 方向标签：AI Infra / 投机解码 / GPU MegaKernel 算子融合
- 相关度：⭐⭐⭐⭐⭐ (5/5)
1. **核心贡献**
   打破传统投机解码“先跑完草稿模型、再跑目标模型验证、再做接收回退与 KV 修正”的串行多 Kernel 启动模式，提出将验证、接收判断、KV-cache 修正与下一轮草稿生成全部焊进**单次持久化 MegaKernel** 并行重叠执行的 **Spec-MK**。
2. **原理解析**
   在常规引擎里跑 EAGLE3 等独立 Draft 模型的投机解码，Host 端要来回下发几十个 Kernel，且 Target 模型在验证时、Draft 模型只能干等——这就像流水线上质检员在检查前一批产品时，旁边的组装工必须停手看着。为了把 GPU 榨干，Spec-MK 让整条投机解码闭环驻留在**单个 Persistent MegaKernel** 里，彻底绕开 CPU 调度与 Kernel Launch 缝隙：
   首先，它提前在指令布局里编排好“可跳过的回退分支（Skippable Fallback Chain）”并预备每个可能停靠位置的输入张量，使得 GPU 在确认接收长度的瞬间原地完成控制流分叉和 KV-cache 修正，无需退回 Host；其次，针对 Draft 模型吃不饱 SM、Target 模型却也不一定用满全部 SM 窗口的间隙，Spec-MK 主动微调收窄 Target 模型的 SM 分配，把省出来的 SM 空窗塞进切分后的 Draft 算子并发执行，直接把草稿生成从目标模型的关键路径上踢了出去。
3. **关键结论**
   - 端到端加速：在单张 **NVIDIA B200 GPU**（`batch size = 1`、短上下文、每链 3 个草稿 Token、单层 EAGLE3 草稿模型）上横跨原始与业务微调版 **Qwen3-1.7B** 测得 **5 类负载**：Spec-MK 相比 **SGLang** 加速 **1.24–1.33 倍**，相比 **vLLM** 加速 **1.32–1.55 倍**。
   - 消融拆解：在业务微调负载消融中，纯串行版 MegaKernel 仅比 SGLang 快 **1.02 倍**，而引入验证-草稿并行融合后在此基础上再获 **1.24 倍**加速；但论文也诚实指出，提前准备候选链仅在**高命中率业务负载**下减延迟，在低命中率的 4 个公开基准上关闭候选链预备反而更快。
4. **背景地位**
   紧跟 SGLang/vLLM 近半年大力探索的 MegaKernel 路线，百度团队把“算子级持久融合 + 空窗 SM 并发切分”精准应用到了投机解码控制流上，展示了新一代大显存高算力卡（B200）低并发极致低延迟推理的新上限。
5. **落地相关性**
   较高。特别适合对端侧/高并发低 batch 场景追求极低 TPOT（如代码补全、实时语音对话）且使用了固定小模型+EAGLE3 草稿方案的推理底座团队，同时也提醒了“高/低接受率场景下候选预备策略不可一刀切”。

#### [7]. Stacking LLM Inference Optimizations: When Individual Speedups Fail to Combine
- 中文译名：叠加 LLM 推理优化：为何单项加速技术无法简单相乘
- 链接：https://arxiv.org/abs/2612.29477
- 作者：Arif Billah, Jarin Anan Jasia
- 单位：University of Dhaka、Bangladesh University of Professionals
- 分类：cs.PF, cs.LG
- 方向标签：AI Infra / 性能测评与调优 / vLLM 推理栈组合效应
- 相关度：⭐⭐⭐⭐⭐ (5/5)
1. **核心贡献**
   对“单独打开都变快的推理优化手段，一起打开到底能不能叠加提速”展开全网格实证检验，穷举测试了 5 类常见免训练技术全部 **32 种组合**，揭示了令人警醒的**条件性降速（Conditional Slowdown）**规律与工程调优陷阱。
2. **原理解析**
   线上部署大模型时，工程师常有一种直觉：“投机解码单独测快了、KV 驱逐快了、窗口注意力快了、INT4 量化也快了，那把开关全打开肯定起飞！”作者把 **Prompt-lookup 投机解码、SnapKV 驱逐、滑动窗口注意力、Weight-only INT4 量化、静态 Batch（1 vs 8）** 摆在一起，横跨 3 个 Qwen2.5 尺寸和 10 个上下文（覆盖自研 CUDA-graph 循环与生产级 **vLLM**）跑满了全部 32 组合，结果狠狠打了“乘法直觉”的脸。
   根因在于这些技术共享硬件瓶颈且会互相改变计算形状：例如，Prompt-lookup 投机解码每条序列一次要验证 **9 个候选位置**，当配合 **Batch=8** 时，权重矩阵乘法的输入行数瞬间从 8 暴涨到 72——直接把原本靠极小 Batch 省访存带宽才能吃到的 **INT4 反量化优势抹平甚至反超**（而验证位置缩回 3 个时差距立即从 2.04 倍收敛到 1.20 倍）。作者对比了各种选参策略：靠“单项变快就启用”的朴素策略表现竟然只和同测量次数的随机搜索差不多；反而是**从全开栈出发做后向逐步剔除（Backward Elimination）**，只用 10–15 次测量就能在全部 10 个测试上下文里稳稳找到最快组合——但即便如此，加上 0.02 精度容忍度过滤后，仍有三分之一（6/18）的入选配置在留出集上守不住质量底线。
3. **关键结论**
   - 性能落差：在 7B 模型 CUDA-graph 推理循环中，最优组合解码速度比“全开单项有效技术”策略快 **2.04 倍**（并在第二张 GPU 上稳定复现）。
   - vLLM 实证：在 **vLLM** 的 13 组校准权重测试设置中，有 **11 组** 出现了多优化叠加后的条件性降速。
   - 调优建议：仅用 10–15 次测量的后向剔除即可精准锁定最快栈，但必须同步在**目标运行时、目标 Batch Size 与业务评估集**上联合校验“速度+质量”。
4. **背景地位**
   在 LLM 推理生态新特性层出不穷的今天，这篇论文给狂热堆砌“全家桶优化”的 AI Infra 团队敲响了实证警钟，用严谨的组合测量打破了线性叠加幻想。
5. **落地相关性**
   极高。K8s/AI 平台负责给模型上线打默认优化 Flag（比如同时开启 `--enable-prefix-caching`、`quantization`、`speculative` 与高并发 Batch）的工程师，应直接将“后向剔除网格标定 + 留出集质量门禁”纳入 CI/CD 推理基准流水线。

#### [8]. MINT: Online Monitoring of Model Internals During Distributed LLM Training
- 中文译名：MINT：分布式 LLM 训练期间模型内部状态的在线低开销监控
- 链接：https://arxiv.org/abs/2612.29748
- 作者：Sixian Xiong, Nengneng Yu, Yibo Zhao, Wei Wang, Zaoxing Liu
- 单位：University of Maryland, College Park
- 分类：cs.LG, cs.DC
- 方向标签：AI Infra / 分布式训练可观测性 / 隐蔽故障检测
- 相关度：⭐⭐⭐⭐⭐ (5/5)
1. **核心贡献**
   面向动辄数周、万卡级运行的大模型预训练集群，提出低开销分布式模型内部状态在线监控系统 **MINT**（开源代码：`https://github.com/ProjectDMX/DMI`），利用迭代周期中的闲置 D2H 带宽窗口实现不到 2% 的开销追踪，第一时间揪出“Loss 曲线几乎不动”的单层/单专家静默故障。
2. **原理解析**
   训练平台 SRE 最怕遇到两种“温水煮青蛙”：一种是模型其实已经陷入隐蔽坍缩但 Loss 看着还很平滑；另一种是 Checkpoint 加载或通信 Bug 导致 MoE 里的几个专家参数悄悄变成了一模一样（Expert Duplication），训练 Loss 波动居然不到 **1%**，等几周后跑完评测才发现整炉算力全废了。要实时盯住内部激活、路由和梯度张量，最大障碍是这些张量被切分在各张 GPU 上，用传统 PyTorch Hook 硬拉回 CPU 会严重阻塞通信与前反向流水线（实测开销高达 **7.53%–71.42%**）。
   **MINT** 抓住了分布式训练最本质的规律——**高度周期性**：每一个训练 Step 里，总有某些阶段 PCIe Device-to-Host（D2H）通道完全闲着、不会和前反向计算或集合通信打架。MINT 在线探测并动态学习每个迭代周期中安全无干扰窗口的可用带宽上限，按窗口容量智能“分期搬运”分片监控张量并聚合诊断信号。
3. **关键结论**
   - 极低系统开销：集成进 **Megatron-LM** 并在最多 **32 张 H100**（3 个 MoE 模型）实测，MINT 每路信号的训练开销仅 **0.002%–1.94%**（远低于 Hook 工具的 7.53%–71.42%）；文中亦报告扩展至 **8,192 张 GPU** 时开销仅 **0.12%**。
   - 诊断能力：MINT 提取的内部信号与下游任务表现的相关性（Pearson **0.809–0.861**）显著优于常规验证集 Loss（**0.670**），并在受污染注入与复现的“专家复制 Bug”发生的**首个迭代步**即精确报警（同期训练 Loss 变化不足 1%）。
4. **背景地位**
   把集群可观测性从“硬件 GPU 温度/显存/集合通信耗时”和“宏观 Loss 曲线”真正推进到了“分布式张量内部健康度实时体检”，填补了 Megatron/MoE 训练静默异常检测的工程空白。
5. **落地相关性**
   极高。负责 K8s 上分布式训练平台（Kubeflow/Volcano + Megatron-LM）稳定性的团队，可以直接调研其 `ProjectDMX/DMI` 开源实现，在不牺牲集群 MFU（算力利用率）的前提下给长周期预训练加上“专家坍缩/数值静默损坏早停”探针。

#### [9]. iMS Priority: A Resilient Scheduler for Chains of Intelligent Microservices
- 中文译名：iMS Priority：面向智能微服务调用链的弹性调度器
- 链接：https://arxiv.org/abs/2612.29803
- 作者：Sajad H. Al Hamada, Arvind Krishnamurthy, Dongfang Zhao
- 单位：University of Washington（华盛顿大学）
- 分类：cs.DC, cs.AI, cs.LG
- 方向标签：AI Infra / LLM Agent 推理调度 / vLLM 控制面
- 相关度：⭐⭐⭐⭐ (4/5)
1. **核心贡献**
   把 ReAct 循环、树搜索（LATS）和多轮对话等 LLM Agent 工作流抽象为带 KV Cache 状态与特征计算节律的“智能微服务调用链（Intelligent Microservices）”，提出旁路调度器 **iMS Priority** 并集成至 **vLLM**，打破现有推理引擎对单次调用孤立调度的局限。
2. **原理解析**
   对于推理引擎来说，普通用户一次提问就是一个孤立请求；但一个 Agent 往往会在几十秒内连续吐出一连串相互依赖的 LLM 调用（例如 ReAct 反复调工具、LATS 不断分叉搜索树），每次调用之间还依赖 KV Cache 状态。即使近期的调度器开始统计一个 Agent 已经消耗了多少服务量，它依然看不懂这个 Agent **还剩多少工作没干完**。
   **iMS** 就像给微服务集群配了一个懂业务拓扑的智能调度大脑：首先用一个元训练的图编码器读取当前运行中的调用图结构，摸清不同 Agent 模式的剩余耗时节律，据此把请求排进**多级反馈队列（MLFQ）**；为了应对实际负载波动，系统又叠加了一个有界 **TD3 强化学习残差微调器**（最多把请求上下挪动 1 个队列等级），奖励函数不仅扣减自身等待，还把“拖延其他 Agent 的外部负效应”算进惩罚里。最关键的是，所有推理图编码和学习全跑在引擎旁路的**控制面（Control Plane）**，绝不染指毫秒级的 Token 解码热路径。
3. **关键结论**
   - 原型验证：在 **4 GPU + vLLM（Qwen3-4B）** 上混合运行 Chat、ReAct 与 LATS 负载，相对原生 vLLM 与 Autellix 多级队列在延迟方面取得收益。
   - 泛化韧性：实验同时覆盖了“不显式声明 Agent 类型时的盲推理”、向更大规模模型的策略迁移能力，以及对比“全知 Oracle 调度器”的理论剩余空间分析。
4. **背景地位**
   延续了经典分布式系统“基于调用链临界路径/剩余时间调度微服务”的思想，将其巧妙移植到了“以 KV Cache 为状态、以 Agent Call Graph 为拓扑”的新型推理网关调度上（注：本文基于第一作者华盛顿大学博士资格考报告整理）。
5. **落地相关性**
   较高。做 AI Gateway / LLM Router 或在 vLLM 之上构建 Agent 专用排队层的团队，可重点借鉴其“旁路控制面异步打分 + 有界 MLFQ 升降级兜底”设计，既能利用图拓扑先验又确保不引入数据面抖动。

#### [10]. Runtime Performance Introspection for Specialized OS Policies
- 中文译名：面向特化操作系统策略的运行时性能自省与纠偏
- 链接：https://arxiv.org/abs/2612.29785
- 作者：Divyanshu Saxena, Eric Hayden Campbell, Sujay Yadalam, Shruti Narwaney, Diego Wearden, ..., Aditya Akella 等
- 单位：University of California, Berkeley（UC Berkeley【知名实验室】）、University of Texas at Austin（UT Austin）
- 分类：cs.OS, cs.AI
- 方向标签：操作系统内核 / 自适应策略 / 运行时可观测性与自愈
- 相关度：⭐⭐⭐⭐ (4/5)
1. **核心贡献**
   针对 LLM 自动生成或人工高度定制的“特化 OS 策略”一旦遇到负载漂移就会遭遇雪崩式性能退化的致命隐患，提出基于**目标不变量内核信号**的运行时性能自省与自动修复框架，并在 Linux 上落地轻量运行时与声明式规范语言。
2. **原理解析**
   这两年用 AI 给 Linux `sched_ext` 调度器、页替换或 IO 调度自动写特化策略特别火——针对某一种基准往往能跑出惊人加速，但运维人员始终不敢轻易上生产，原因很简单：**特化策略越激进，在未见过的混合负载或突发干扰下退化得越惨**。
   UC Berkeley 与 UT Austin 团队发现了一个极其优雅的对称规律：**特化策略的代码实现虽然千变万化，但它要守住的性能目标却往往是不变的（Invariant）**（比如公平性不饿死、缓存命中/尾延迟不能离谱）。于是他们设计了一套声明式规范语言，让内核在运行时直接采集与具体策略实现解耦的**核心可观测信号（Kernel-Observable Signals）**，实时审视特化策略有没有“跑偏”。文章从理论上推导了“精准抓出异常且修复过程不会反向降级（Non-degrading Repair）”的充分条件，一旦检测到严重偏离就自动介入修正或安全降级。
3. **关键结论**
   - 退化兜底：在多个 Linux OS 子系统的评测中，该运行时在完整保留特化策略原有加速收益的同时，成功缓解了最高达 **三个数量级（3 orders of magnitude）** 的性能退化。
   - 额外价值：同一套内核信号自省机制不仅能管住 AI 生成的特化策略，还能反过来揪出并修复**传统通用 OS 策略**在特定工况下的隐藏性能缺陷。
4. **背景地位**
   与近日多篇聚焦 `sched_ext`/eBPF 策略安全演化的工作形成呼应——前人重在“保证代码不崩溃（内存安全/Wasm/形式化校验）”，本文则补上了同样关键的另一半：“**保证策略不跑偏（性能安全/防退化自愈）**”。
5. **落地相关性**
   较高。在混部集群宿主机上尝试部署定制化 `sched_ext` 调度策略、eBPF 内存/网络调优插件的内核团队，急需此类“目标不变量监控 + 自动退避”安全气囊机制才能放心灰度放量。

#### [11]. Settlement-Safe Serverless Compute: Verifying Exactly-Once Metering in Dyson, and Where It Still Over-Bills
- 中文译名：结算安全的 Serverless 计算：验证 Dyson 的精确一次计量及其仍存在过度计费的根因
- 链接：https://arxiv.org/abs/2612.29598
- 作者：Nripesh Niketan, Vaatsalya Shrivastva, Bhushan Srivastava, Sushant Mishra
- 单位：CrossGL
- 分类：cs.DC, cs.AI
- 方向标签：Serverless 运行时 / 控制面形式化验证 / 云资源计量可靠性
- 相关度：⭐⭐⭐⭐ (4/5)
1. **核心贡献**
   以运行在 Google Cloud Run Jobs（固定 CPU 与 NVIDIA L4 GPU 规格）上的真实生产级 Serverless 服务 **Dyson** 为解剖样本，结合 **TLA+ 形式化验证**与生产账单实测，揭示“即使实现了严格精确一次（Exactly-once）结算，Serverless 计量层本身仍会悄悄多收 1/3 到 2/3 费用”的实战陷阱。
2. **原理解析**
   按需计费的 Serverless（包括无服务器 GPU 作业）最怕两件事：控制器崩溃或 RPC 超时重试导致“干一次活扣两次钱”，或者云商 API 最终一致性导致账单对不上。Dyson 的做法很扎实：启动作业前先预留信用额度上限、用私有身份标识把单次 Job 死死绑定到唯一一条云商执行记录、再基于云商计时冻结不可变结算意图后才真正扣费。
   作者直接从上线代码中抽取出控制面协议模型，塞进 **TLA+** 穷举全部 **7,333 个可达状态**，验证了 9 组安全不变量和活性——这一验果然抓出了 **600 个单元测试完全没测出来的 2 个控制面竞态漏洞**！但更扎心的是对生产执行日志的联合测量：虽然控制面每笔结算只花 **0.35 秒**，团队却发现了第三个藏在**计量锚点**里的坑——Dyson 把计费起点锚定在了云商记录的“任务被调度时间（Scheduled）”，而不是容器真正“开始运行时间（Started）”，导致每个作业平白包含了 **60–88 秒** 的云平台资源准备/拉起期费用（比 1 分钟最低计费足足多出 1/3 到 2/3），连中途取消根本没跑起来的作业也照单全收。
3. **关键结论**
   - 形式化成果：TLA+ 遍历 **7,333 个可达状态** 暴露出 2 个深层控制面状态漏洞，并证明全部 5 条核心假设缺一不可（每移除一条均可构造反例）。
   - 生产实测偏差：控制面结算本身开销约 **0.35 s/笔**；但因计费锚点错位，单作业多付 **60–88 秒** 基础设施准备时间费用（超出 1 分钟最小账单 **33%–67%**）。
4. **背景地位**
   少见地将“TLA+ 控制面状态机验证 + 真实云 Serverless GPU（L4）生产计费日志审计”结合在一起，并提炼出基于“至少一次（At-least-once）云原语”构建严格计量作业系统的通用设计铁律。
5. **落地相关性**
   较高。正在自研 Serverless GPU 调度平台、AI 算力计量计费系统或基于 K8s Job/Cloud Run 封装按秒计费托管服务的工程师，务必立刻核对自家计量起点到底是 `Pod Scheduled`、`Image Pulled` 还是 `Container Started`。

#### [12]. QHub : A Cost-Efficient Model Hub for Quantized Models
- 中文译名：QHub：面向多精度量化模型的高性价比模型仓库
- 链接：https://arxiv.org/abs/2612.29813
- 作者：Haoran Ni, Yunjia Zheng, Tingfeng Lan, Zirui Wang, Zhaoyuan Su, ..., Juncheng Yang 等
- 单位：Harvard University、University of Virginia、Snowflake AI Research（【工业界】）
- 分类：cs.DC
- 方向标签：AI Infra / 模型分发与存储 / 跨精度去重与按需重建
- 相关度：⭐⭐⭐⭐ (4/5)
1. **核心贡献**
   针对大模型仓库里同一个模型动辄存放十几个不同精度 GGUF 量化版本造成海量存储浪费、而传统分块去重又彻底失效的问题，提出支持字节级精确按需重建的低成本量化模型仓库 **QHub**。
2. **原理解析**
   在公司内部 AI 模型仓库或 Hugging Face 上，同一套基础权重常常衍生出 `Q4_K_M`、`Q5_K_S`、`Q8_0` 等一大串 GGUF 变体——它们其实占了 Hugging Face **61%** 的存储总字节（其中 GGUF 独占量化模型字节的 **87%**），而且 **85%** 的 GGUF 文件每天下载不到 1 次。按理说就像容器镜像仓库（OCI Registry）做分层去重一样把它们合并就好了，可尴尬的是：不同量化精度因为量化网格和 bit-packing 排布完全错位，传统的块级（Chunk-level）和张量级哈希去重一到这就全瞎了；而如果只存一份 FP16 再按需现算量化，在下载路径上搜索最优 Scale 又实在太慢。
   **QHub** 想出了一个类似“基础镜像层 + 极小增量补丁”的巧招：仓库只保留**一个共享的量化基座版本**，其余所有精度变体只存两样轻量东西——**它原有的量化 Scale（仅占原变体约 10% 字节）**和一段紧凑的**整数舍入残差**。保留 Scale 彻底省去了最耗时的 Scale 搜索，拿着基座加残差就能**不依赖 FP16 原权重实现字节级精确（Byte-exact）重建**！热门或重建昂贵的变体放缓存直出，85% 的冷变体只在被拉取时按需流式重建。
3. **关键结论**
   - 成本与碳排：基于 Hugging Face 全站流量轨迹模型估算，QHub 相比全量存储可削减 **63%** 的 GGUF 月度存储成本（全量化模型总体降 **54%**），并将年度碳排放压低 **55%**。
   - 分发性能：在云端原型上回放 1 小时真实 Hub GGUF 流量，按需重建依然维持了 **10 Gbps** 的中位下载吞吐量。
4. **背景地位**
   把容器镜像分发领域经典的“内容去重 + 按需懒重建（如 eStargz/Nydus 思想）”精准搬进了“跨量化精度 AI 权重仓库”，解决了以往模型仓库只能靠冷热分层压缩而无法跨精度合并的痛点。
5. **落地相关性**
   较高。管理企业级私有模型 Registry（如 Harbor AI 模型扩展、Ollama/HuggingFace 内网镜像站）的平台团队，可直接借鉴“单基座 + 原 Scale + 残差”思想压缩海量多精度微调与量化权重存储预算。

---

### 其他论文（相关度 ≤2）

> 注：受每日精读上限（12 篇）所限，以下按来源分类归档其余 54 篇候选论文，其中包括若干相关度 3–4 分但未展开精读的高价值候补（已在条目末尾标注）。

#### cs.DC（Distributed, Parallel, and Cluster Computing）
- [2612.30793](https://arxiv.org/abs/2612.30793) **Obligo: Serving Hybrid LLM Agents via Recovery Obligations**（Baidu Inc.【工业界】）：面向混合注意力+循环状态（Qwen3.5 / Nemotron-H）多轮 Agent 提出基于“恢复义务”的准入控制、非对称保护屏蔽与分叉检查点裁剪，在线有效吞吐较 FlashStates 提升 14%–31%、Session-SLO 提升 11.8–29.3 个百分点（高价值混合架构推理候补，4 分）。
- [2612.31105](https://arxiv.org/abs/2612.31105) **Padding-Aware Adaptive Speculative Decoding for Efficient Deterministic LLM Serving**（Kyungpook National University）：在可复现的固定形状（Fixed-shape）确定性 LLM 推理中，利用小 Batch 留下的 Padding 空位自适应塞入投机解码验证并严格保障逐比特复现，在 H200 跑 Qwen3-32B 降平均端到端延迟 37.9%–59.6%（高价值确定性推理候补，4 分）。
- [2612.29465](https://arxiv.org/abs/2612.29465) **VeriOps: Evidence-First Evaluation of Cloud Operations Agents via Immutable Contracts and Fenced Distributed Control**：审计十款 Agent 评测平台在 159 例云运维工单上的 OTLP 埋点失效与预算失控问题，提出带双通道投影、re2-wasm 混合验证器与双快照付费围栏的 VeriOps 并使发布准确率从 84.3% 升至 96.2%（高价值云运维 Agent 可观测候补，3 分）。
- [2612.29590](https://arxiv.org/abs/2612.29590) **SCHEMA: Hierarchical Reinforcement Learning for Scheduling Under Communication Contention**：把大数据/算子图调度建模为通信分层竞争环境下的层次化 MDP（指针网络+PPO），在最高 16,208 节点的任务图上比最强基线降低 makespan 达 18%（3 分）。
- [2612.30126](https://arxiv.org/abs/2612.30126) **SOCR: Applying CPU and Cluster Scheduling Strategies to Recursive Self-Improvement Workflow**：将 Agent 递归自改进（RSI）混合 CPU/GPU 工作流拆为 $\mu$Tasks 依赖图，应用关键路径、阶段租约与推理引擎缓存复用策略，在 8 卡多租户仿真中降 makespan 9.7%（3 分）。
- [2612.30404](https://arxiv.org/abs/2612.30404) **CueKernel: Ahead-of-Time Scheduling for Real-Time Action-Conditioned World Models**：面向因果视频世界模型提出静态规划全前向过程的 GPU 持久化 Megakernel 及 SM 预算回放选择器，H100 上较 `torch.compile` 提速 1.30–1.37 倍且仅需少 42% 的 SM 即可维持 15 FPS（3 分）。
- [2612.30721](https://arxiv.org/abs/2612.30721) **Breaking the Dependency Wall: Scaling Agent Swarms via Speculative Execution**：针对多 Agent 集群等待上游定稿的“依赖墙”，提出基于未完成草稿投机执行与增量 Delta 合并的去中心化框架 SpecLM，4 个 Agent 在科学/编码/Lean 证明上较单 Agent 提速 1.75–2.50 倍（3 分）。
- [2612.31103](https://arxiv.org/abs/2612.31103) **Joint Runtime Optimization of Expert Count and Precision for Efficient On-Device MoE Inference**：面向端侧 MoE 专家卸载存储 I/O 瓶颈，在比特预算下联合动态优化每层激活专家数与精度，Jetson Orin Nano 与 Pixel 11 上比均匀 4-bit 解码提速 2.45–4.15 倍（3 分）。
- [2612.29679](https://arxiv.org/abs/2612.29679) **RYA: Doubly Oblivious Distributed Data Analytics**（cs.CR cross-list）：为 TEE 上的分布式数据分析构建同时隐藏内存访问模式与网络通信/时序侧信道的双盲算法并集成进 Apache Spark，十亿条记录下相对非安全基线仅增 1.3–2.6 倍开销（3 分）。
- [2612.30497](https://arxiv.org/abs/2612.30497) **FlashAttention Backward Pass on a NoC-Connected Core Grid**（cs.LG cross-list）：设计无原子累加的因果 FlashAttention-2 反向传播映射至片上网络核心网格（Tenstorrent Blackhole），将 K/V 驻留核内 SRAM 并沿邻接核传递 Q，数据搬运低至主存带宽下界的六分之一（3 分）。
- [2612.29474](https://arxiv.org/abs/2612.29474) **The Predicate-Based Formulation for Large-Scale Discrete Quadratic Optimization**：用基于规则的谓词即时求值取代 QUBO/DQM $O(N^2)$ 交互矩阵表，在单张 80GB H100 装下 32.2 亿状态 TSP 模型并扩展至 ABCI-Q 1,024 卡。
- [2612.29707](https://arxiv.org/abs/2612.29707) **Rethinking Communication in HPX: Hierarchical Collectives at Scale**（跨 cs.PF）：在异步多任务运行时 HPX 中引入可配置 k 叉树分层集合通信（支持 MPI/LCI/TCP），512 节点小消息下较扁平通信加速 8–198 倍。
- [2612.30896](https://arxiv.org/abs/2612.30896) **AIEHalide: Compiling Halide to Spatial NPU Dataflow with Constrained Autoscheduling**：首个将 Halide 映射至 AMD XDNA 空间数据流 NPU 并通过 `mlir-aie` 输出的编译器，XDNA 2 INT8 GEMM 达 25.46 TOPS（峰值 62%）。
- [2612.30573](https://arxiv.org/abs/2612.30573) **DYNAMO: An Elastic Architecture for Acceleration of Emerging AI Workloads**（cs.AR cross-list，Onur Mutlu 团队）：提出基于 3D DRAM 混合键合动态切换存储与计算 Bank 角色的弹性计算-带宽硬件架构（ECBA），平均吞吐较 GPU 提升 4.5 倍。
- [2612.29874](https://arxiv.org/abs/2612.29874) **Orchelio: Priority-Aware, Prompt-Blind Routing across Local and Commercial LLMs**（cs.LG cross-list）：在不把 Prompt 发往云端的前提下按质量/成本/速度偏好在 30 个开源与 10 个商业模型间动态路由，平衡模式保住 95%–98% 精度并省去 80%–98% 费用。
- [2612.30287](https://arxiv.org/abs/2612.30287) **ML-Supported Graphical Continuous Monitoring System for Split Cloud Computing Infrastructure**：面向 6G 拆分云基础设施的指标采集与 ML 辅助图形化持续监控系统。
- [2612.30482](https://arxiv.org/abs/2612.30482) **Managing Per-Thread State in C++ Across Threading APIs and Implementations: An Experimental Study and Guidelines**：实验梳理 Linux 下 OpenMP/C++ threads/POSIX threads/oneTBB 与 C++ 每线程状态管理的兼容性规范及编码 Agent 指导文件。
- [2612.29677](https://arxiv.org/abs/2612.29677) **Detecting Short Induced Paths and Cycles in CONGEST**：给出 CONGEST 模型下短诱导环与诱导路径检测及重构的紧致轮次界与去随机化算法。
- [2612.30928](https://arxiv.org/abs/2612.30928) **Universally Optimal CONGEST Broadcast**（EPFL Rachid Guerraoui 等）：给出任意网络拓扑上达到 $O(\mathrm{OPT}\cdot\log^3 n)$ 轮次的普遍最优 CONGEST 多包广播随机算法。
- [2612.31074](https://arxiv.org/abs/2612.31074) **Silent Self-Stabilizing Low Treedepth Coloring**：面向有界扩展图设计对抗最严苛非公平异步调度器的静默自稳定低树深着色算法（$O(\log n)$ 轮次）。
- [2612.31162](https://arxiv.org/abs/2612.31162) **State Lower Bounds for Population Protocols**：建立弱公平调度器下群体协议状态复杂度通用下界技术并首次分离两类公平调度器。
- [2612.29706](https://arxiv.org/abs/2612.29706) **Sublinear Maximal Matching under Node-Congestion**（cs.DS cross-list）：在近正则图的节点容量团（NCC）模型下给出平均每边通信量低于 1 比特的极大匹配算法。
- [2612.31242](https://arxiv.org/abs/2612.31242) **A near-linear $(1+\varepsilon)$-approximation for MVC in Congest**（cs.DS cross-list）：给出 Congest 模型中在 $O(n\log(n)/\varepsilon)$ 轮次内完成最小点覆盖确定性 $(1+\varepsilon)$-近似的近线性算法。
- [2612.30080](https://arxiv.org/abs/2612.30080) **Atomic Authorization for Liquidity Optimization in Cross-Border Mobile Financial Services**：提出面向跨境移动金融流动性优化的集中授权走廊模型与 .NET 内存仿真引擎。
- [2612.30131](https://arxiv.org/abs/2612.30131) **Turning Compact Finite Differences into Tensor-Core Matrix Products**：将高阶紧致有限差分隐式带状求解转为预计算逆算子的 FP16 Tensor-Core GEMM，在 H200/MI350X 上比厂商三对角求解器快 4–5 倍。
- [2612.31001](https://arxiv.org/abs/2612.31001) **Performance- and Memory-Aware GPU Acceleration of HEALPix Spherical Convolution**：构建 HEALPix 球面卷积算术强度模型与显存上限感知的动态后端分发器。
- [2612.29767](https://arxiv.org/abs/2612.29767) **New Grids Need New Computing to Maintain Reliability and Resiliency**（eess.SY cross-list）：在超算与笔记本间可移植扩展求解万节点电网 13 万场景随机经济调度。
- [2612.30057](https://arxiv.org/abs/2612.30057) **Accelerating multiple-precision complex LU decomposition with the 2M method on Ozaki scheme II**（math.NA cross-list）：基于 Ozaki scheme II 与 2M 方法在 H100 和 GB10 GPU 上加速多精度复数 LU 分解（1.9–2.9 倍）。
- [2612.30132](https://arxiv.org/abs/2612.30132) **FedQuota: Budgeted Private Selective Voting for Heterogeneous Federated Distillation**（cs.CR cross-list）：提出异构骨干网络间基于定长安全聚合与 Skellam 噪声的客户端级差分隐私联邦蒸馏协议。
- [2612.30648](https://arxiv.org/abs/2612.30648) **Teaching Concurrent Algorithms with Lincheck and IntelliJ IDEA**（cs.SE cross-list）：分享结合 Lincheck 与 IntelliJ IDEA 并发调试器向 52 名工程师教授无锁并发编程的课程实践。
- [2612.30702](https://arxiv.org/abs/2612.30702) **Layer-wise Client Geometry for Personalized Federated Learning**（cs.AI cross-list）：利用共享探针集上的逐层激活几何差异构造个性化联邦学习逐层聚合权重。

#### cs.OS（Operating Systems）
- [2612.30076](https://arxiv.org/abs/2612.30076) **Loaded but Not Fixed: An Empirical Study of Livepatch Fidelity in Linux**：对 6 个发行版 681 个热补丁与 680 个 Oracle Ksplice 更新做静态保真度检查（LPFid），曝光 4 个“系统显示已加载成功但因编译器克隆函数未注册导致漏洞压根没修上”的真实安全热补丁（其中一个在生产潜伏 19 个月，高价值宿主机内核运维安全候补，4 分）。
- [2612.30048](https://arxiv.org/abs/2612.30048) **bpfix-adversarial: scoring eBPF verifier diagnostics against developers' fixes**：构建对抗性评估工具对照开发者真实补丁行评分 eBPF 验证器报错定位工具，实测 `bpfix` 附加标签在 74 例中命中 50 例真实修复点（高价值 eBPF 工具链候补，4 分）。
- [2612.29818](https://arxiv.org/abs/2612.29818) **Limits of Architecture-Level Metrics for Characterizing OS Behavior in SPEC CPU2026 and CPU2017**（跨 cs.PF）：在生产集群 Intel Skylake 上用非特权 `perf` 联合采集 52 个 CPU2026 与 43 个 CPU2017 基准，证明微架构指标（Cache/TLB/分支）几乎无法预测 OS 缺页中断强度（微架构近邻程序每指令缺页差可达 101 倍，3 分）。
- [2612.29463](https://arxiv.org/abs/2612.29463) **Android Automotive for Software-Defined Vehicles: An Assessment of Capabilities, Limitations, and Future Directions**（cs.SE cross-list）：从 HAL 架构与智能座舱实机评估 Android Automotive OS 向全车软件定义汽车演进的实时性与安全隔离局限。

#### cs.PF（Performance）
- [2612.30823](https://arxiv.org/abs/2612.30823) **Quantifying the Divergence Between Operation-Based Complexity Metrics and Measured Energy Consumption in Edge Inference**：在树莓派 4 与 ESP32-S3 上实测 43 个模型硬件功耗，揭露深度可分离卷积虽 MACs 相近但 INT8 实测能耗反而比标准卷积高出 44.8%–88.9%。
- [2612.30449](https://arxiv.org/abs/2612.30449) **Enrichment of the HEPscore Benchmark by Energy Consumption Assessment**（cs.ET cross-list）：为高能物理算力基准 HEPscore 增加基于 RAPL 与自适应备选路径的免 root 能耗评估模块并经外接硬件功率计校验。

#### cs/new 关键词补充（非 cs.DC/OS/PF 主类）
- [2612.30841](https://arxiv.org/abs/2612.30841) **EmbedKV: Scalable KV Cache Compression via Embedded Transform Coding**（cs.LG，Aarhus University）：受 JPEG 2000 启发设计只编码一次即可按链路带宽截取任意前缀解码的可伸缩 KV Cache 编码器（KLT 去相关 + 死区位平面），0.5 bpe（32× 压缩）无损追平 BF16，31.5k 上下文 10 Gbit/s 下首字仅 0.09 s（高价值分布式 KV 传输候补，4 分）。
- [2612.29913](https://arxiv.org/abs/2612.29913) **AGEN-Compiler: An Agent-Assisted Meta-Compiler for Neural Network Accelerators**（cs.AR/cs.PL）：提出由 Agent 编写硬件专用组件与性能模型、共享分析核心自动派生新算子映射的元编译器，Trainium2 上免调优编译 28 个新形状并跑出官方库 0.90–1.13 倍速度（3 分）。
- [2612.30101](https://arxiv.org/abs/2612.30101) **LLM-Codec: Energy-Aware Hardware IP for High-Throughput LLM KV Cache Quantization**（cs.AR）：设计结合随机 Hadamard 变换与异构主残差量化的 KV Cache 硬件压缩 IP，在 H100 SXM 与 TPU v4 仿真下提升解码速度 3.23 倍与 2.46 倍。
- [2612.30179](https://arxiv.org/abs/2612.30179) **CyberStudio: From GPU to PPU -- A Software and Infrastructure Architecture for Physical Intelligence**（cs.RO）：定义具身智能“物理处理单元（PPU）”与 CyberStudio 全栈软硬件集群框架。
- [2612.31117](https://arxiv.org/abs/2612.31117) **Hardware-Aware Language Model Quantization for a Many-Core AI Inference Accelerator**（cs.AI）：面向千核 RISC-V 边缘推理加速器协同设计块量化格式与编译器运行时约束，相比同存储 `llama.cpp` K-quant 提速 24%–67%。
- [2612.29878](https://arxiv.org/abs/2612.29878) **SPX: Shared-Pole Exponential Operators for GPU-Native Full-Chip Dynamic IR Drop and ECO**（cs.CE）：用共享极点指数算子取代稀疏三角求解在单 GPU 上加速全芯片动态 IR 压降与 ECO 分析 5–71 倍。
- [2612.29888](https://arxiv.org/abs/2612.29888) **Clustering based Pseudo Labeling Strategy for Class Incremental Unsupervised Domain Adaptation**（cs.CV）：面向类增量无监督域适应提出基于高斯混合模型聚类的伪标签策略 CPL-GMM。
- [2612.30146](https://arxiv.org/abs/2612.30146) **Fast, Cheap, and Faithful: A Regional Sandbox for Autonomous RecSys Research**（cs.IR）：面向大规模推荐系统提出按地域全量流量切分的“区域沙箱”以取代随机降采样评估，在短视频排序实验上训练提速 1–2 个数量级。
- [2612.30154](https://arxiv.org/abs/2612.30154) **Exact Multi-Robot Patrol Scheduling on Trees via a Linear-Time Feasibility Algorithm**（cs.DS）：给出树状图上多机器人最小化最大巡逻延迟的线性时间可行性判定与精确最优调度算法。
- [2612.30317](https://arxiv.org/abs/2612.30317) **Accounting for Seed Noise in Language Model Pretraining: From Checkpoint Spread to Proxy Recipe Rankings**（cs.LG）：从方差分解与统计检验角度剖析小规模 LLM 预训练代理实验中的随机种子噪声偏差。
- [2612.30426](https://arxiv.org/abs/2612.30426) **The Illusion of Visual Erasure: An Empirical Security Analysis of Image, Document, and Container Redaction Failures, and a Formal Framework for Safe Redaction**（cs.CR）：实证揭示桌面工具、PDF 与 PNG/WebP 容器在模糊/马赛克/覆盖打码中的信息恢复漏洞并发布预检审计器。
- [2612.30503](https://arxiv.org/abs/2612.30503) **JevSched: Empowering Pre-trained System One Models to Solve Shop Scheduling Problems**（cs.LG）：将析取图转为结构化提示词驱动预训练直觉模型配合局部 MCTS 求解柔性车间调度问题。
- [2612.30729](https://arxiv.org/abs/2612.30729) **Map-Consistent $k$-Clustering**（cs.DS）：提出允许中心点通过映射函数平滑迁移的动态迭代 $k$-聚类一致性模型与常数近似算法。
- [2612.30845](https://arxiv.org/abs/2612.30845) **The Cluster Count Conundrum: A Systematic Benchmark and Best Practices Guide for Determining the Number of Clusters**（cs.LG）：系统评测事后指标与自动聚类两大流派在合成及真实数据集上估计簇数 $k$ 的表现。
- [2612.31135](https://arxiv.org/abs/2612.31135) **CLASP: Elastic Shape Clustering of Closed Curves**（cs.LG）：针对闭环曲线函数型数据提出兼具几何-相位不变性与 FFT 起点搜索的弹性聚类框架。
- [2612.31181](https://arxiv.org/abs/2612.31181) **Scheduling Independent Tasks on a Platform only Supplied by Solar Panels and a Battery**（cs.DS）：研究仅依赖太阳能板与有损/无损电池供电平台上的非抢占任务调度复杂性与近似比。
- [2612.31236](https://arxiv.org/abs/2612.31236) **SURE-AI: Single-pass Uncertainty Estimation for Reliable Edge AI Accelerators**（cs.AR）：面向自旋轨道矩 MRAM 存内计算边缘加速器提出量化感知的 KFAC 拉普拉斯单次前向不确定性估计。

---

### 今日趋势小结

1. **AI Agent 运行时正在经历从“重状态 MicroVM 恢复”向“计算-磁盘解耦 + 跨快照内核共享”的体系重构**：Agent 思考几十秒、工具运行几毫秒的极端不对称特性彻底淘汰了每次冷拉完整 VM 的模式。**Sandswap** 把计算槽抽象成无状态 `tinyVM` 并热插拔 `virtio-fs` 实现 1 ms 内就绪；**SnapWeave** 则从 Linux `inode` 页缓存内部打通了同源 `reflink` 内存快照的零冗余共享，双双直指云原生 Agent 沙箱池的密度与冷启动极限。
2. **LLM 推理进入“硬件通路深水区 + 多优化互搏避坑”阶段**：推理系统调优不再停留在单纯的调度队列算法层面。**Perry** 深入到 CPU 提交、PCIe DMA 队头阻塞与 SM 争抢的硬件微观协作；**Spec-MK** 将整个投机解码环焊进单次 GPU Persistent MegaKernel 吃掉 SM 缝隙；**Caesura** 用释放感知多步推演扛住 100k+ 长上下文突发 SLO；而 **Stacking LLM Inference Optimizations** 更是用 32 组合网格实验警醒工程师——单独有效的技术叠在一起时极易在矩阵维度与带宽上彼此拆台。
3. **基础设施可靠性与成本治理迈向“形式化兜底 + 周期无干扰观测”**：**MINT** 利用分布式训练天然周期性以 <2% 开销捕获 Loss 曲线发现不了的静默专家损坏；**Runtime Performance Introspection** 为容易因负载漂移雪崩的特化 OS 策略装上目标不变量安全气囊；**Dyson**（TLA+ 抓漏与冷启动计费偏差曝光）和 **LPFid**（Linux Livepatch 未注册克隆漏洞排查）则提醒平台团队：控制面状态机验证与生产真实执行语义审计同样不可或缺。
