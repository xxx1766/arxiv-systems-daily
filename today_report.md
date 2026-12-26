## arXiv 系统方向日报 · 2026-12-26

### 今日概览

- **抓取范围**：`cs.DC`（27 篇）、`cs.OS`（3 篇）、`cs.PF`（6 篇）及 `cs/new` 关键词补充（14 篇，源自今日 834 篇新增总表），跨分类去重后共 44 篇候选（已排除 Replacements）。
- **入选深读**：12 篇（7 篇 5 分、5 篇 4 分，涵盖 Live Agent MicroVM 宿主机-Guest 协同内存回收、远程 CPU KV Cache 零碎片 RDMA 传输、40 万级多轮 Agent 集群在线 JIT 调度演进、Serverless Push&Pull 缓存亲和路由、Amazon 生产级 LLM 服务跨栈降本搜索、投机解码训练 PD 解耦池化、异构长上下文序列流水线并行、世界模型逐比特回滚推理及跨层 2KB 共享 KV 压缩等）。
- **今日必读**：
  1. **Rill**: 浙江大学针对 AI Agent 微虚机等待模型响应时的宿主机内存回收困境，协同 MGLRU、完整 2 MiB 大页迁移、256 KiB 顺序 SSD 压缩写回与无拆分 Guest-Host 内存交接，在 384 核 Arm 服务器实跑 768 台 MicroVM 将 OSWorld 成功率从 0/768 提升至 720/768（PSI 从 45.2% 降至 0.48%）。
  2. **Rivus**: 清华大学与无问芯穹等消除 PagedAttention 引发的 RDMA 碎片并把逐层远程 KV 传输严丝合缝塞进 Prefill 计算窗口，使全部 KV Cache 驻留远端 CPU 内存时仍跑出本地 GPU HBM 95.4%–99.7% 的性能，较 Mooncake/LMCache/FlexKV 降低 TTFT 最高 19.9 倍。
  3. **RSI-Scale**: 字节跳动 Seed 与弗吉尼亚大学面向超 40 万多轮 Agent 集群推出在线 JIT 调度策略热更新运行时与高精度 CPU 集群仿真器 Sim-Scale（误差 1.3%、提速 45–200 倍），吞吐超 ThunderAgent 最高 1.91 倍（跨卡型 3.20 倍）、超 `llm-d` 最高 29.8%。
  4. **Magnet**: 比萨大学与 ETH Zürich SPCL 提出面向 Serverless 推理与有状态 FaaS 的混合 Push&Pull 调度与可插拔缓存亲和路由，不破坏 FaaS 语义下将 LLM TTFT 降低最高 26.55%、协调服务端到端延迟削减 91.5%。
  5. **MARS**: Amazon 披露生产级 LLM 服务配置联合搜索系统，用 Roofline 代理模型结合 <0.3% 真机实测覆盖实例机型、推理框架、精度与 TP 并行度，在 8 个生产负载上中位降本 20%。
  6. **TorchSpec**: LightSeek Foundation 将投机解码草稿训练中的目标模型推理与草稿训练解耦进独立弹性 GPU 池并经有界内存流式传输，免去数十 TB 隐藏状态落盘即可在 64K 上下文完成 Kimi-K3 草稿训练。

---

### 逐篇解读

#### [1]. Rill: Reclaiming Memory from Live Agent MicroVMs
- 中文译名：Rill：面向运行中 AI Agent 微虚机的宿主机-客户机协同内存回收系统
- 链接：https://arxiv.org/abs/2612.40713
- 作者：Xinkui Zhao, Yifan Zhang, Ruixin Huang
- 单位：Zhejiang University（浙江大学）
- 分类：cs.OS
- 方向标签：容器与运行时 / MicroVM 沙箱 / Linux 内存管理与高密度混部
- 相关度：⭐⭐⭐⭐⭐ (5/5)
1. **核心贡献**
   针对交互式 AI Agent 沙箱在等待大模型返回下一条指令期间频繁陷入数秒“带状态空转”的痛点，提出了一套覆盖 Linux 宿主机与 Guest-Host 跨边界协同的实时内存管理器 **Rill**，在单机并发数百个 Live MicroVM 时高效回收内存且不误伤下一轮工具调用延迟。
2. **原理解析**
   在 K8s 宿主机上高密度混部跑桌面或浏览器的 Agent MicroVM（类似 Kata Containers / Firecracker Pod）时，传统回收机制会遇到两个两难困境：第一，工具刚执行完并不代表桌面或浏览器状态可以丢弃，不能像无状态 Serverless 那样直接“杀 Pod 重建”；第二，Linux 宿主机一旦按 2 MiB 透明大页（THP）整体换出，下一轮 Agent 只需访问其中几个 4 KiB 小页就会触发整块重读或大页拆分，引发严重的内存压力阻塞（PSI）和宿主机卡顿。
   Rill 在宿主机侧把每个微虚机的工具活跃度信号与内核 MGLRU 页面代际结合：分配大页时映射经校验的零快照 Extent，换出时整页逐出并利用批量 Arm TLB 失效降低跨核同步开销，将冷压缩对象打包成 256 KiB 顺序 SSD 写（CLW）以消灭随机小 IO，并在统一内存压力控制器下按需单页恢复 4 KiB 页面。而在 Guest-Host 边界上，它采用“布局感知、不拆分大页（no-split）”的交接协议：把每次工具调用产生的内存分配尽量聚拢进完整的 2 MiB 块以便原生上报，只把已经碎片化的块里的空闲 4 KiB 子页交还宿主机，避免像传统内存气球（Ballooning）那样把好好的大页切得支离破碎。
3. **关键结论**
   - **高密度稳定性飞跃**：在一台 384 CPU、1 TiB 内存的 Arm 服务器上并发运行 768 台微虚机，Rill 完成了 **720/768** 条 OSWorld 桌面轨迹且零步骤失败（而原版 openEuler Linux 6.6 为 **0/768**；内存 PSI 从 **45.2%** 骤降至 **0.48%**，停顿次数从 410 万次降至 **0**）；在 WebArena 浏览器任务中完成 **751/768** 条（基线 698/768，PSI 从 29.0% 降至 0.68%，Shell P99 延迟从 171.0 秒降至 78.9 秒，零超时及 502/504 报错）。
   - **无拆分交接收益**：在受控回放中实现零 THP 拆分（WebArena THP 保持率达 **94.6%**，传统气球仅 **9.9%**），OSWorld 与 WebArena 单步工具耗时分别下降 **18.2%** 和 **25.1%**；不过在 768 VM 满载下，Guest 交接使 OSWorld 等待 RSS 降 3.3%、CLW 写入降 22.7%，但后继步骤 P99 略升（12.94 秒升至 14.23 秒），而 WebArena 场景下交接本身未体现额外收益。
4. **背景地位**
   随着 Coding/GUI Agent 大规模走向云原生沙箱化（如 OSWorld/WebArena 类环境），微虚机集群的瓶颈正从 CPU 转向内存容量与 PSI 尾延迟。Rill 直接针对 Linux MGLRU、THP、zswap/CLW 与虚拟化内存气球之间的结构性冲突给出内核级系统解法，工程含金量极高。
5. **落地相关性**
   极高。对于在 Arm64（如鲲鹏/Graviton）或 x86 宿主机上运营 Kata/Firecracker Agent 沙箱池的团队，其“工具活跃度驱动 MGLRU + 256 KiB 顺序压缩日志换出 + 避开完整 2 MiB THP 拆分的 Guest 归还策略”可直接指导宿主机 cgroup/memory tiering 与 virtio-balloon 改造。

---

#### [2]. Rivus: Out of HBM? Serving Infinite Remote CPU KV Cache at Local GPU Speed
- 中文译名：Rivus：显存不够了？以本地 GPU 速度服务无限远端 CPU KV Cache
- 链接：https://arxiv.org/abs/2612.40458
- 作者：Zhuoran Zhu, Hao Lin, Yida Wang, Yiming Zhou, Quanlu Zhang, ..., Yu Wang 等
- 单位：Tsinghua University（清华大学）、Infinigence AI（无问芯穹【工业界】）、Zhongguancun Academy（中关村学院）、Shanghai Jiao Tong University（上海交通大学）
- 分类：cs.DC, cs.OS, cs.LG
- 方向标签：AI Infra / 分布式 KV Cache / RDMA 与 PD 分离
- 相关度：⭐⭐⭐⭐⭐ (5/5)
1. **核心贡献**
   提出分布式 KV Cache 框架 **Rivus**，打通数据面与控制面协同优化，使得即便把全部 KV Cache 放在远端节点 CPU 内存中，也能以接近本地 GPU HBM（**95.4%–99.7%**）的速度完成推理服务，显著突破单机显存容量天花板。
2. **原理解析**
   在生产级 vLLM/SGLang 集群里做 KV Cache 远端池化（类似 Mooncake、LMCache、FlexKV），往往“纸面算带宽够用，一跑起来 TTFT 暴涨”。论文指出三个藏在系统底层的数据面杀手：第一，PagedAttention 把 KV 切成一个个分散小 Block，导致 RDMA 传输变成海量碎包，网卡吞吐根本打不满；第二，传输与 GPU 前向计算没对齐，或者相互抢占总线/SM；第三，多并发请求在单节点上同时触发 KV 加载、卸载与 P→D 搬运，瞬间把网络链路挤爆。
   Rivus 的解法好比给跨节点 KV 搬运装上了“精密节拍器与集装箱码头”：在数据面，它先消除 PagedAttention 引起的 RDMA 传输碎片（把分散页合并成连续高效的传输布局），接着把远端拉取按模型层（Layer-wise）切开并与当前层的 Prefill 计算严丝合缝地重叠，同时隔离并压低传输路径对 GPU 前向 Kernel 的干扰；在控制面，当一个节点同时面对多路 KV Load/Offload 和 PD 传输时，调度器不再放任它们“全速抢跑”，而是精准计算出“刚好能在计算重叠窗口内按时送达”所需的**最小带宽配额**，按最小必要带宽错峰调度，从而在集群高并发下维持稳定的重叠掩盖效果。
3. **关键结论**
   - **远端逼近本地 HBM 速度**：在 16K–128K 前缀和 2K–8K 续写（66.7%–98.5% 缓存命中率）下，KV Cache 全在远端 CPU 内存时，Rivus 仍可达到本地 GPU HBM 性能的 **95.4%–99.7%**。
   - **大幅领先主流开源基线**：在 GLM-5.3、DeepSeek-V4-Pro 与 Llama 4 Maverick 等前沿模型上，相比 Mooncake、LMCache、FlexKV 三大基线，Rivus 实现最高 **19.9 倍** 更低的 TTFT，并在相同 TTFT 约束下实现最高 **3.13 倍** 的 Prefill 密集型吞吐。
4. **背景地位**
   随着长上下文 Agent 与百万 Token 级别前缀复用成为常态，纯靠 HBM 或单机 Host DRAM 早已装不下海量历史 KV。Rivus 证明了在足够精巧的 RDMA 合包、逐层流水重叠与最小带宽窗口调度下，“集群级远端 CPU 内存池”完全可以无痛替代昂贵 HBM 充当大模型的外挂缓存。
5. **落地相关性**
   极高。如果平台正在基于 Mooncake/LMCache 或自研 PD 分离网关搭建跨节点 KV 池，其“去 PagedAttention RDMA 碎片化”与“按计算窗口卡死最小传输带宽以免并发互挤”的设计非常值得直接引入线上调度器。

---

#### [3]. RSI-Scale: Evolving Agentic Data Synthesis Systems at Scale in Minutes
- 中文译名：RSI-Scale：分钟级规模化演进 Agent 数据合成服务系统
- 链接：https://arxiv.org/abs/2612.40527
- 作者：Tingfeng Lan, Haoyu Zhao, Huaizheng Zhang, Qinlong Wang, Boshi Wang, ..., Yue Cheng 等
- 单位：ByteDance Seed（字节跳动 Seed【工业界】）、University of Virginia（弗吉尼亚大学）
- 分类：cs.DC
- 方向标签：AI Infra / 大规模集群编排 / 在线调度策略热更新
- 相关度：⭐⭐⭐⭐⭐ (5/5)
1. **核心贡献**
   面向规模超 40 万并发多轮 Agent 的数据合成与推理集群，提出可在几分钟内完成集群调度策略自演进（RSI）的服务编排框架 **RSI-Scale**，用高精度 CPU 仿真器搭配在线 JIT 策略热切换替代昂贵的真机 GPU 试错。
2. **原理解析**
   在 K8s/Ray 之上运营大模型 Agent 数据合成集群时，今天跑的代码生成工作流和明天跑的 BoN（Best-of-N）搜索工作流流量形态完全不同，静态写死的负载均衡和 KV 驱逐策略很快就会失效。如果想让 AI Agent 自己不断迭代改写集群调度策略，传统做法是“改一版策略 -> 拉起一批 GPU 压测几小时”，每次试错就要烧掉上千 GPU 小时，既慢又贵。
   RSI-Scale 像给生产集群装上了一套“数字孪生沙盘 + 内核级 eBPF 热补丁”：在旁路（off-path），它用基于真实 Agent 流量校准的纯 CPU 集群仿真器 **Sim-Scale** 跑策略演化搜索，零 GPU 成本且极快；在在线侧，它构建了一个可编程策略运行时，将演化出的新调度逻辑以 JIT（即时编译）策略下发，不用重启 Pod、不用中断正在生成的长请求，直接以毫秒级原子切换在线替换集群调度规则。
3. **关键结论**
   - **仿真速度与精度**：Sim-Scale 预测线上真实吞吐的平均误差仅 **1.3%**，运行速度比 Frontier 快 **45–200 倍**且 **零 GPU 成本**；每次策略迭代演化仅需 **1.5–2.2 分钟**，最终吞吐达到最强基线的 **1.11–4.64 倍**。
   - **超大规模生产实测**：在服务超过 **40 万（400K+）** 多轮 Agent 的大型生产集群上，面对流量突发和引擎降级（brownouts）可在 **4–5 秒** 内响应，**12–40 秒** 完成增量策略热更新且保持毫秒级原子切换、**零请求报错**；在 KV 显存紧张时持续吞吐超 ThunderAgent 最高 **1.91 倍**（跨 GPU 型号达 **3.20 倍**），无 KV 压力时仍超 `llm-d` 最高 **29.8%**（完成 Agent 数多出 **49.5%**）。
4. **背景地位**
   与最近刚出现的云原生推理网关（如 `llm-d`）和 Agent 调度器（如 ThunderAgent）正面交锋，首次把“大模型自我演进集群调度策略”从单机玩具真正打通到 40 万并发级别的生产级推理编排平面。
5. **落地相关性**
   极高。K8s/AI 平台团队在基于 `llm-d`、KServe 或自研推理网关做多轮 Agent 路由时，重点可借鉴其“无中断请求原子切换的 JIT 调度策略面”以及用低成本 CPU 仿真器做策略灰度预演的闭环工程架构。

---

#### [4]. Magnet: Cache-Aware Push&Pull Scheduling for Serverless Inference Services
- 中文译名：Magnet：面向 Serverless 推理服务的缓存感知推拉结合调度框架
- 链接：https://arxiv.org/abs/2612.39965
- 作者：Valerio Besozzi, Marcin Copik, Tiancheng Chen, Patrizio Dazzi, Marco Danelutto, Torsten Hoefler
- 单位：University of Pisa（比萨大学）、ETH Zürich（苏黎世联邦理工学院 SPCL 实验室【知名实验室】）
- 分类：cs.DC, cs.PF
- 方向标签：容器与运行时 / Serverless FaaS / 缓存亲和调度
- 相关度：⭐⭐⭐⭐⭐ (5/5)
1. **核心贡献**
   针对传统 FaaS/Serverless 纯事件驱动“推（Push）模型”在面对 LLM 推理等有状态、高缓存敏感负载时容易出现节点负载失衡与前缀缓存失配的问题，提出保留标准 FaaS 语义的工作负载无关调度框架 **Magnet**。
2. **原理解析**
   在 Knative / OpenWhisk 这类标准 Serverless 架构里，网关通常把请求硬“推”给某个 Pod。如果是无状态的轻函数，随便推给谁都一样；但如果是跑大模型推理的 Pod，每个副本本地装着不同的 Prefix KV Cache 或热点数据——前端调度器既很难实时掌握后端每个实例瞬息万变的显存/队列拥堵状态（信息滞后导致推偏），又容易因为固定哈希把突发流量全砸向同一台热节点。
   Magnet 引入了一套巧妙的 **Push & Pull 混合调度原语** 与 **可插拔缓存亲和路由抽象**：路由层先根据可插拔策略评估目标实例的缓存亲和性，同时不再被动“死等网关强推”，而是允许空闲或算力富余的工作节点主动向队列“拉（Pull）”任务，从而在缓存命中与连续资源利用率之间取得平衡。因为这两套原语完全与具体业务代码解耦，既能塞给 LLM 推理做 KV 亲和路由，也能直接用来加速普通有状态微服务。
3. **关键结论**
   - **LLM 推理加速**：相比专用 LLM 路由器，Magnet 将首字延迟（TTFT）降低最高 **26.55%**。
   - **通用有状态 FaaS 收益**：在 Serverless 协调服务（100 req/s）下相比纯 Push 调用将端到端延迟暴降 **91.5%**；在社交网络微服务中将缓存命中率提升 **1.6–2.7 倍**，且全程保持标准 FaaS 调用语义不变。
4. **背景地位**
   由 ETH Zürich SPCL（Torsten Hoefler 团队）与比萨大学合作，直击云原生 Serverless 从“无状态短函数”迈向“重缓存 AI 推理与有状态服务”时最底层的调度模型缺陷。
5. **落地相关性**
   高。使用 Knative、KServe 或自建 FaaS 网关承载 LLM/VLM 推理的工程师，可参考其 Push&Pull 混合队列机制解决“全局缓存亲和路由 vs 局部负载不均导致的队列长尾”顽疾。

---

#### [5]. Surrogate-Guided Measured Search for Cost-Efficient LLM Serving Configurations
- 中文译名：MARS：基于代理模型引导实测搜索的高性价比 LLM 推理配置推荐系统
- 链接：https://arxiv.org/abs/2612.40066
- 作者：Vishwanath Kumaraswamy, Rohit Saboo, Fatemeh Mansoori, Bharat Bojja, Deepak Gowda, ..., Ido Rosen 等
- 单位：Amazon（亚马逊【工业界】）
- 分类：cs.DC, cs.AI, cs.LG
- 方向标签：AI Infra / 集群资源与成本优化 / LLM 部署选型
- 相关度：⭐⭐⭐⭐⭐ (5/5)
1. **核心贡献**
   披露 Amazon 内部用于压降大模型线上部署成本的 **MARS（Model Acceleration and Recommendation Service）** 系统，首次将云实例机型、推理引擎框架、数值精度、张量并行度（TP）和引擎参数纳入同一个联合搜索空间，以极低真机评测成本找到接近全局最省钱的部署方案。
2. **原理解析**
   很多团队做推理调优时，习惯先拍脑袋定死 GPU 机型和 TP 数（比如“默认 8 卡 A100/H100 + vLLM FP16”），再去微调 batch size 等引擎参数。但 Amazon 在生产实测中发现：**选对机型、框架、精度和 TP 并行度直接决定高达 4 倍的成本差距，而在固定栈上死抠引擎参数通常只能省几个百分点！** 然而把这些维度全组合起来，单模型单精度就有 **12,480 至 66,200** 个可行配置，真机测一轮就要半个 GPU 小时，暴力穷举根本不现实。
   MARS 采取了“硬件图纸先验 + 小步真机校准”的闭环策略：先基于公开硬件参数建立 Roofline 代理性能模型，快速给数万个跨栈组合打分排序；然后每轮只挑极少一批候选上目标真实硬件跑基准测试，并用实测延迟/吞吐去修正代理模型的偏差，多轮收敛到最优解。
3. **关键结论**
   - **搜索效率极高**：跨越 5 款大模型、最多 4 代 NVIDIA GPU 家族与 2 种推理框架，MARS 只需真机实测 **不到 0.3%** 的候选配置，就能找到距离全局实测最便宜方案 **3% 以内** 的配置。
   - **跨栈选型碾压固定调参**：与人工编写给 Agent 执行的调优规范相比，MARS 在 5 个场景打平，在另外 5 个场景成本降低 **7%–55%**（其中 4 个场景的收益正是来自更换云实例或调整 TP 并行度）。
   - **Amazon 生产降本**：在 Amazon **8 个真实生产业务负载** 中，MARS 给出的推荐配置实现了 **中位数 20%** 的服务成本削减。
4. **背景地位**
   为云上 FinOps 与 AI Infra 团队敲响了“不要在错误硬件拓扑上做局部调参”的警钟，并用 Amazon 生产数据验证了 Roofline 代理模型 + 极少量硬件标定在跨芯片、跨框架选型上的工业级价值。
5. **落地相关性**
   极高。企业在 Kubernetes 上基于 Karpenter / 异构 GPU 节点池上线新模型时，完全可以照搬 MARS 的思路，把“选卡型 + 选 TP + 选引擎 + 选精度”做成上线前自动寻优流水线（只需测几十组就能省下两成 GPU 账单）。

---

#### [6]. TorchSpec: A Framework for Disaggregated Speculative Decode Training
- 中文译名：TorchSpec：面向投机解码草稿模型的解耦式训练框架
- 链接：https://arxiv.org/abs/2612.40677
- 作者：Yubo Wang, Yinghui Liu, Qingyang Wu, Doğaç Eldenk, Yineng Zhang
- 单位：LightSeek Foundation
- 分类：cs.DC, cs.LG
- 方向标签：AI Infra / 分布式训练 / 投机解码训练管线
- 相关度：⭐⭐⭐⭐⭐ (5/5)
1. **核心贡献**
   针对前沿大模型（如万亿级 Kimi-K3）训练 EAGLE-3、DFlash、DSpark 等投机解码草稿（Draft）模型时“离线落盘写入数十 TB 隐藏状态慢、在线同卡混跑又直接爆显存”的两难困境，提出目标推理与草稿训练彻底解耦的框架 **TorchSpec**。
2. **原理解析**
   现代投机解码草稿模型不是凭空训出来的，它需要拿超大目标模型前向传播产生的隐藏状态（Hidden States）当老师做蒸馏。以 Kimi-K3 的 64K 长上下文配方（30 万条样本）为例：如果先把隐藏状态离线生成再存盘，光写入存储就要几十 TB，一旦目标模型换个 Checkpoint 或改采集层，几十 TB 全得推倒重算；而如果把超大目标模型和草稿训练的优化器状态/梯度硬塞进同一批 GPU 里同置（Colocate），在 64K 长上下文和前向 KL 损失下直接 OOM，且推理与训练两端的算力配比被死死锁住，无法随负载动态调整。
   TorchSpec 的设计思路就像标准云原生微服务里的 **“读写分离 + 独立扩缩容 + 内存有界消息队列”**：它把目标模型推理和草稿模型训练拆成两个**规模各自独立配置的 GPU 资源池**，中间用一套有界内存的流式存储组件桥接——目标池边算边流式喂给草稿池消费，彻底省去几十 TB 磁盘落盘；同时针对 DSpark、DFlash 这类需要同一批数据多 Epoch 反复训练的算法，额外提供了高效的离线回放模式，并为将来直接从线上运行中的推理集群采集真实流量做在线草稿蒸馏铺平了架构道路。
3. **关键结论**
   - **前沿万亿级实战落地**：团队直接使用 TorchSpec 在高达 **64K 上下文** 上零落盘（不把隐藏状态写入持久存储）完成了开源发布的 Kimi-K3 三套草稿模型（**EAGLE-3、DFlash2、DSpark**）训练；单次 DSpark 训练在 **1.1K GPU 小时** 内处理了约 **21.8 亿（2.18B）** 输入 Token。
   - **推理端收益显著**：产出的 DFlash2 草稿模型相比非投机解码，在并发 1 和并发 32 下分别将线上服务吞吐提升 **2.1 倍** 和 **1.16 倍**。
4. **背景地位**
   随着开源/闭源前沿模型纷纷把投机解码作为标配，过去只在小模型上凑合用的“离线导特征训练草稿”在 64K 长文与万亿参数规模下已完全走不通。TorchSpec 为工业界提供了标准化、可扩展的 PD 解耦式草稿蒸馏训练基础设施模板。
5. **落地相关性**
   高。任何需要为自有千亿/万亿模型持续跟随底座权重迭代微调 EAGLE/DFlash 草稿模型的团队，都可借鉴其双 GPU 池独立扩缩与有界流式特征总线架构，避免存储 IO 和显存爆炸。

---

#### [7]. PanPipe: Generalized Sequence Pipeline Parallelism across Attention Mechanisms for Long-Context LLM Training
- 中文译名：PanPipe：跨注意力机制的通用长上下文大模型训练序列流水线并行框架
- 链接：https://arxiv.org/abs/2612.40826
- 作者：Lingyun Zhang, Shixi Yang, Kaige Mao, Henghua Zhang, Shilei Gu, ..., Yanpeng Wang 等
- 单位：Baidu, Inc.（百度【工业界】）、Harbin Institute of Technology（哈尔滨工业大学）
- 分类：cs.DC
- 方向标签：AI Infra / 分布式训练 / 序列流水线并行
- 相关度：⭐⭐⭐⭐⭐ (5/5)
1. **核心贡献**
   针对混合/稀疏/线性注意力模型在百万级长上下文训练中现有序列流水线并行（SPP）因“单函数切分假设失效”导致的 1F1B 气泡膨胀与显存失衡问题，提出通用序列流水线并行框架 **PanPipe**。
2. **原理解析**
   在超长文本训练里，序列流水线并行（SPP）会把一条长序列切成多个 Chunk 当作流水线的微批次（Micro-batch）塞进 1F1B 调度。过去大家默认模型里全是常规稠密注意力，只需写一个简单计算量公式把每个 Chunk 切得看似一样重就行了。但如今主流架构越来越多地把稀疏注意力、线性注意力与稠密注意力混搭在一起，这就暴露了三重异构性：**不同注意力算子的计算成本规律不同、前向（Forward）与反向（Backward）的耗时峰值会错位到不同的 Chunk 上、不同流水线 Stage 的层组合也各不一样**——结果就是“账面上看起来均衡的切分”，跑起来反而让 1F1B 的单槽位最慢步长（slot-duration bound）被拉爆，尾端显卡还狂飙显存。
   PanPipe 不再死盯“表面工作量相等”，而是直接把最小化 **1F1B 槽位时间上界** 设为优化目标：它构建了一套由真实吞吐标定、按前反向阶段和流水线 Stage 分别建模的统一异构代价模型，并通过**预算解耦双层求解器（budget-decoupled bi-level solving）**搜出最优不等长序列切分，最后交给与具体注意力实现解耦的通用 Chunk 调度器执行。
3. **关键结论**
   - **吞吐与显存双突破**：在最高 **1M（100 万）Token** 长度的三种 LLM 架构上对比 Megatron，PanPipe 实现最高 **1.45 倍** 加速和最高 **2.15 倍** 峰值显存削减；更重要的是，在 Megatron 直接 OOM 崩溃的 **18 种配置** 中成功完成训练。
   - **全面胜出均匀切分**：在 256K–1M 长度全部 24 组可运行配置中，PanPipe 稳定跑赢均匀切分，最高加速 **1.30 倍**。
4. **背景地位**
   2026 年大模型架构全面走向稠密+线性+稀疏混合注意力（如 GDN/MLA 混搭），分布式训练框架（Megatron 等）原本基于“层同质性、前反向对称”做的静态切分假设正大规模失灵。PanPipe 给出了适配异构注意力长序列训练的下一代流水线切分标准。
5. **落地相关性**
   高。使用 Megatron 类框架训练 256K–1M 混合注意力长文本模型的训练平台团队，可直接参考其“按 Stage 与前反向分别标定系数 + 直接优化 1F1B 槽位上界”的调度器改造思路，立竿见影压降 OOM 率与流水线气泡。

---

#### [8]. Everett: Exact and Efficient State Restoration for Autoregressive World Models
- 中文译名：Everett：面向自回归世界模型的精确高效状态回滚推理系统
- 链接：https://arxiv.org/abs/2612.40198
- 作者：Jinyuan Zhang, Shan Yu, Xiukun Huang, Wei Liu, Yang Wang, ..., Junyi Shu 等
- 单位：UCLA（加州大学洛杉矶分校）、DiDi Research America / DiDi Global（滴滴【工业界】）、Intel Corporation（英特尔【工业界】）
- 分类：cs.DC
- 方向标签：AI Infra / 世界模型推理 / 状态回滚与显存分层管理
- 相关度：⭐⭐⭐⭐ (4/5)
1. **核心贡献**
   针对自动驾驶、具身机器人与游戏仿真中自回归视频世界模型需要频繁“回到任意历史帧重走不同分支”的非线性推理特征，提出首个兼具**逐比特精确（bitwise-exact）**且**恢复延迟与单块存储开销均独立于历史长度**的推理系统 **Everett**。
2. **原理解析**
   传统视频流推理只需要一路往前滚，滑动窗口淘汰掉老 KV Cache 就行了。但世界模型当成交互式模拟器用时，Agent 经常试完动作 A 觉得不行，倒回 10 秒前的同一帧改试动作 B——现有系统瞬间陷入三难：把全历史 KV Cache 全留着几秒钟就撑爆显存；靠周期性 Checkpoint 从根部重算，延迟会随着历史变长线性爆炸；搞近似压缩或重编码又会引发累计误差漂移，没法严格复现同一起点。
   Everett 挖掘出了模型内部一个非常漂亮的结构规律：虽然从 Chunk（视频块）粒度看 KV 依赖一直往回串联到起点，但把视角下沉到**模型层（Model-layer）粒度**，任意块所需的实际依赖其实是一个跨度被“模型深度 × 滑动窗口大小”死死封顶的有限依赖三角形，而三角形最底边只需要每块保存一个极小的输入张量！因此，Everett 只需为每个已提交的 Chunk 记录这份极轻量输入，再配合自适应地在内存层级（Memory Tiers）物化高频热点中间隐藏状态以加速常见回溯；上层则提供带显式生命周期管理的 `point-and-branch` 分支 API，在共享 GPU 上把可伸缩、去重后的回放计划与正常前向生成混排调度。
3. **关键结论**
   - **回滚速度与历史容量数量级跃升**：在游戏探索、自动驾驶安全测试与机器人操作三类世界模型家族上，Everett 严格保证逐比特精确复现，同时将平均首帧延迟（TTFF）降低最高 **11 倍**，单卡可保留供精确回滚的视频历史容量提升 **24–1,441 倍**。
4. **背景地位**
   随着物理 AI 与视频世界模型从“生成好看视频”迈向“高并发闭环仿真与规划”，树状分叉探索正在成为比线性文本更棘手的状态管理问题。Everett 的“层粒度局部依赖三角形”洞察极具通用性。
5. **落地相关性**
   较高。对于正在搭建自动驾驶世界模型闭环仿真平台或长程树搜索 Agent 推理底座的团队，其“极小输入日志 + 分层物化中间态 + 去重可伸缩混排调度”架构可直接解决显存与重算延迟矛盾。

---

#### [9]. The 2KB Token: Attending Directly to a Shared Cross-Layer KV Cache
- 中文译名：2KB Token：直接面向跨层共享 KV Cache 计算注意力的推理引擎优化
- 链接：https://arxiv.org/abs/2612.40502
- 作者：Lucian Bicsi
- 单位：Hashgrid、University of Bucharest（布加勒斯特大学）
- 分类：cs.LG, cs.CL, cs.DC
- 方向标签：AI Infra / KV Cache 极限压缩 / Triton 算子融合
- 相关度：⭐⭐⭐⭐ (4/5)
1. **核心贡献**
   提出将所有 Transformer 层的 KV Cache 联合压缩 **64–72 倍** 至每 Token 仅 **2 KB int4 共享编码** 的系统方案（开源：`https://github.com/hashgrid-labs/kvbits`），并编写了无需反量化回 bf16、直接读取压缩码计算注意力的融合 Triton 内核，在单张消费级/推理卡上解锁几十倍的并发容量。
2. **原理解析**
   常规长上下文推理中，Qwen3-4B 单个 Token 的全部层 bf16 KV Cache 就要吃掉 147 KB，一张 24 GB 显存的 NVIDIA L4 卡在 32k 上下文下跑 4 路并发就 OOM 了（Llama-3.1-8B 甚至 2 路就爆）。而传统的按层独立量化不仅压缩倍率有限，算注意力时还得先解压缩写回或占用大量寄存器带宽。
   该工作彻底打破“每层各存一份独立 KV”的惯例：冻结原模型全部权重，仅在单卡上用数小时自蒸馏 KL 恢复训练出一个极轻量的线性编解码器，把一个 Token 跨全部层的 Key 和 Value 压成同一份 **2 KB int4 共享代码**。最关键的系统工程优化在于其 **Fused Triton Kernel**：注意力算子**完全不把 K/V 解包还原成 bf16**，而是直接对着 2 KB int4 编码算点积，且每一层按深度位置只读取该共享编码的**局部循环切片（depth-local cyclic slice）**，把单层访存流量硬生生压低到 bf16 的 **1/2.67**，计算过程零近似误差。它还能与 SnapKV 稀疏淘汰叠加，进一步压到 **1 KB/token（144 倍压缩）**。
3. **关键结论**
   - **几乎无损的精度保留**：在 Qwen3-4B 和 Llama-3.1-8B-Instruct 上，2 KB/token 在 8 项 LongBench 任务上保留 **98.8%–99.3%** 的精确 bf16 得分，32k RULER 大海捞针检索追平 bf16；叠加 SnapKV 到 1 KB/token（144×）无精度下降。
   - **单卡并发与吞吐暴涨**：在单张 24 GB L4 GPU 上，同等 Batch Size 下解码速度反而超过 bf16 FlashDecoding（比逐层重建 K/V 快 **7.9–9.0 倍**），并发能力扩大 **21–32 倍**——单卡可同时常驻高达 **64 路并发 32k 序列（总缓存超 200 万 Token）**，峰值吞吐提升 **2.0–5.25 倍**。
4. **背景地位**
   把跨层 KV 冗余压缩从单纯的算法探讨推进到了“直接面向压缩码执行零解包 Triton Kernel + 局部切片访存减半”的算子-内存协同落地，极大降低了长上下文高并发推理的硬件门槛（L4/T4 等中小显存推理节点焕发新生）。
5. **落地相关性**
   较高。对成本敏感型长上下文在线推理集群（尤其是使用 L4/A10 等 24 GB 显存节点提供并发服务），可直接评估开源项目 `kvbits` 的权重冻结自蒸馏成本与 Triton 算子集成收益。

---

#### [10]. TokenBox: Reusing Vision Tokens for Fast and Efficient VLM Serving
- 中文译名：TokenBox：面向高效高速 VLM 推理服务的视觉 Token 复用系统
- 链接：https://arxiv.org/abs/2612.40534
- 作者：Jinyeong Lim, Yunheon Lee, Hwijoon Lim, Sungjae Chung, Dongsu Han, Jaehong Kim
- 单位：KAIST（韩国科学技术院）、Meta【工业界】（注：论文声明为个人身份参与）、Inha University（仁荷大学）
- 分类：cs.DC, cs.CV
- 方向标签：AI Infra / VLM 多模态推理 / vLLM 缓存协同管理
- 相关度：⭐⭐⭐⭐ (4/5)
1. **核心贡献**
   针对视频理解与多模态视频 Agent 高并发反复读取相同视频帧带来的巨大算力与缓存浪费，提出集成进 **vLLM** 的双层协同缓存系统 **TokenBox**，联合管理体积轻量且跨模型/跨 Prompt 通用的“视觉 Token”与重量级的 KV Cache。
2. **原理解析**
   当几十个用户或视频 Agent 并发追问同一段监控或长视频时，现有 VLM 推理系统要么缓存最终庞大的 KV Cache，要么孤立地缓存图像 Embedding——但 KV Cache 体积太大存不下几个用户，而且只要换了前面的 System Prompt 或换了模型就没法复用。作者抓住了一个关键特征：**经过视觉编码器提取后的 Vision Tokens 体积非常小（足以给大量并发用户长期保留），并且天生支持跨不同 Prompt 甚至跨模型复用**！
   TokenBox 在 vLLM 里把 Vision Token 缓存和 KV Cache 纳入同一套统一容量池管理：当工作负载波动时，它动态调整两者各自占用的存储配额；每来一个新请求，调度器会精确权衡计算与传输成本，按请求粒度动态决策“哪些前缀直接拉取现成 KV Cache，哪些干脆只拿极小的 Vision Token 现场快速重算 KV”。
3. **关键结论**
   - **集成 vLLM 实测收益**：在 4 类真实视频理解负载下，TokenBox 将平均首字延迟（TTFT）降低最高 **45.6%**，有效吞吐（Goodput）提升最高 **1.9 倍**。
   - **存储效率飙升**：在达到同等缓存命中率的前提下，所需存储容量最多可减少 **7 倍**。
4. **背景地位**
   随着多模态视频 Agent（如长视频检索、具身实时视觉流问答）流量占比快速攀升，传统纯文本前缀缓存（Prefix Caching）的存储爆炸矛盾日益突出。TokenBox 为 vLLM 类多模态推理底座确立了“视觉特征缓存 + 文本 KV 缓存联合按需权衡”的新范式。
5. **落地相关性**
   较高。若团队正基于 vLLM 构建多路视频流理解或图文 Agent 推理平台，且 Host DRAM / Redis 缓存经常被多模态 KV 撑爆，可借鉴 TokenBox 的“存 Vision Token 换 7 倍空间、按负载动态切分计算重算”策略。

---

#### [11]. PlateauTree: Hardware-Tile-Aligned Draft-Tree Speculative Decoding on Ascend NPUs
- 中文译名：PlateauTree：面向昇腾 NPU 的硬件 Tile 对齐树形投机解码运行时
- 链接：https://arxiv.org/abs/2612.40521
- 作者：Ahmet Emin Yetkin, Huang Zijun, Li Jinxi
- 单位：Huawei R&D / Huawei Turkiye R&D（华为研发【工业界】）
- 分类：cs.DC, cs.AR
- 方向标签：AI Infra / 投机解码系统 / 昇腾 NPU 与 vllm-ascend
- 相关度：⭐⭐⭐⭐ (4/5)
1. **核心贡献**
   面向华为昇腾（Ascend 950DT）静态计算图执行模型与混合注意力架构（含 Gated DeltaNet 循环状态 + MoE），在 **`vllm-ascend`** 中打造免训练、无损且**零修改 vLLM 调度器**的硬件对齐树形投机解码运行时 **PlateauTree**。
2. **原理解析**
   树形草稿投机解码虽然能大幅提升单步接受的 Token 数量，但在真实静态图 NPU 上往往“加速了个寂寞”，甚至跑得比线性草稿更慢。论文精准定位了三个系统层卡点：第一，盲目扩充树节点会一脚踩穿矩阵乘硬件 Tile 的计算平台期（Tile Cliff），触发额外算力开销和 MoE 专家扇出爆炸；第二，多分支并行验证跟静态 Paged-KV 及循环状态（如 GDN）原位更新打架；第三，粗暴做整树状态快照动辄吞掉几十 GB 宝贵 HBM。
   PlateauTree 在 `vllm-ascend` 里打出一套全栈软硬协同组合拳：用置信度门控的梳状树（Comb Tree）把节点预算死死卡在实测标定好的**硬件 Tile 平台期边界**内；用只读的 **Split-KV FAV3** 注意力加“单次发射 KV 提交”彻底消灭被拒分支的无效 KV 写入；把通用不规则 GDN 树验证整个塞进**片上 Unified Buffer（UB）** 内部消化；用单条融合 Triton 内核完成动态马尔可夫树构建；同时原生支持零开销贪心（T=0）与无损随机（T>0）采样，甚至贴心提供 `TREE_MODE=auto` 在收益区外零损耗自动回退。
3. **关键结论**
   - **显存与核内速度大捷**：在 Ascend 950DT 上跨越稠密、MoE 与滑动窗口混合多模态模型测试，PlateauTree 将 GDN 重放 HBM 占用削减最高 **63.8 倍**（对比状态快照），运行速度比同期 RecoverSSM-Tree 快 **1.16–1.31 倍**。
   - **超越强线性基线**：在已经很强的线性投机基线之上，在无 GDN 的 Muse Glimmer 1.5 30B（c=1–16）上再拉升端到端吞吐最高 **+15.7%**（c=16 时 **+14.9%**），在 75%-GDN 的混合模型 Qwen3.8-27B 上提升最高 **+6.0%**。
4. **背景地位**
   为国产昇腾 NPU 推理生态（`vllm-ascend`）补齐了混合循环-注意力大模型树形投机解码的工程深水区拼图，其“紧贴硬件 Tile 平台期定价树宽度 + 片上 UB 消化循环状态验证”的方法论对其他 NPU/TPU 静态图加速器同样具有启发意义。
5. **落地相关性**
   较高。国内正在使用 `vllm-ascend` 部署混合注意力或 MoE 大模型的 AI Infra 工程师，可直接跟进其零侵入 vLLM 调度器的 Split-KV FAV3 与 `TREE_MODE=auto` 设计。

---

#### [12]. Fusing Zero-Shot Foundation Model Forecasts with Arrival Hazards for Serverless Keep-Alive Decisions
- 中文译名：融合零样本基础模型预测与到达风险率的 Serverless 实例保活决策机制
- 链接：https://arxiv.org/abs/2612.40401
- 作者：Ziyan Sui, Yunqing Ma, Chenhao Liu, Leyi Du, Tong Xia
- 单位：University of California, San Diego（UCSD）、University of Southern California（USC）、Rice University（莱斯大学）、University of Wisconsin-Madison（威斯康星大学麦迪逊分校）（注：arXiv 元数据所列 Chenhao Liu 单位未在 PDF 首页注明）
- 分类：cs.LG（keyword_fallback）
- 方向标签：容器与运行时 / Serverless 冷启动 / 资源成本决策
- 相关度：⭐⭐⭐⭐ (4/5)
1. **核心贡献**
   针对 Serverless 平台用通用时序基础模型做免训练冷启动保活（Keep-Alive）预测精度惨不忍睹的问题，提出 **FM-Warm** 决策框架——不再盲目追求预测曲线误差最小，而是直接针对“内存占用成本 vs 冷启动惩罚”的下游决策成本推导最优保活规则。
2. **原理解析**
   在 Knative / OpenFaaS 等 Serverless 平台中，Pod 缩容到零（Scale-to-Zero）省了内存，但下次请求一来就要挨一记冷启动延迟；留着 Pod 不杀（Keep-Alive）又一直在烧内存账单。很多人尝试把现成的时序大模型（Foundation Models）拿来做零样本负载预测以省去平台专属训练，结果发现时序指标（如 MASE）烂得一塌糊涂。
   论文转换了思路：做容器保活并不需要精确预测“下一小时到底来 17 次还是 23 次”，真正决定几分钱成本的是**“接下来这一分钟会不会来至少一次请求”**。于是 **FM-Warm** 在分钟级代价模型下推导出最优保活法则：由零样本时序基础模型提供宏观的**小时级分位数预测**，再融合从每个函数近期调用历史中实时估算的**分钟级到达风险率（Arrival Hazard）**，最后通过一个极轻量的校准决策层（全平台仅需拟合 3 个全局标量 + 每个应用 1 个在线偏置）直接输出“是否保活”的开关动作。论文还指出一个关键反常识结论：决定保活省不省钱的指标是调用概率的 Brier 分数，而不是常规的预测误差 MASE。
3. **关键结论**
   - **大幅压降冷启动与内存综合成本**：在 **2,000 个 Azure 应用** 和 **1,000 个华为云函数** 的真实生产轨迹上，跨 8 种不同冷启动惩罚权重评估，FM-Warm 将几何平均决策成本相比调优后的混合直方图基线分别降低 **47%** 和 **64%**，相比单纯使用到达风险率也降低 **17%**。
   - **免平台重训追平专用模型**：其决策效果与针对平台数据专门训练的梯度提升树（GBM）融合方案旗鼓相当，同时彻底省去重型平台级历史训练开销。
4. **背景地位**
   为业界纠偏了“拿通用时序大模型做云资源预测到底该看什么指标”的误区，用极简的三参数校准证明了零样本预测模型在 Kubernetes/FaaS 自动扩缩容（Scale-to-Zero 冷却窗口）中的实用化落地路径。
5. **落地相关性**
   较高。运营 Serverless 平台或为 K8s HPA/KEDA 设计智能缩容冷却窗口（`cooldownPeriod` / `keep-alive` TTL）的工程师，只需增加极少线上统计状态即可复现这一融合决策层，显著节省闲置容器内存。

---

### 其他论文（相关度 ≤2）

> 注：因日报深读篇幅上限为 12 篇，另有部分得分 3–4 分的高价值系统/AI Infra 候补论文一并按分类收录于下并标注分数，方便按需查阅。

#### cs.DC（Distributed, Parallel, and Cluster Computing）
- [2612.40290](https://arxiv.org/abs/2612.40290) **Faster Inference and Training of Large Language Models using Strassen-like Matrix Multiplication Algorithms**（Microsoft Research【知名实验室】/【工业界】）：提出首个基于类 Strassen 亚立方矩阵乘法的大模型训推系统 **SubCubic-LLM**，融合低比特量化误差抑制、非线性激活算子融合、通信重叠及与 KV Cache 联管的权重求和缓存，在 H200 上训练比 PyTorch FSDP 提速最高 12%，推理较 vLLM 降 Prefill P90 延迟最高 28%、Decode 最高 10%（高价值算子与引擎优化候补，4 分）。
- [2612.39911](https://arxiv.org/abs/2612.39911) **Scalable Decentralized Training on Heterogeneous GPU Clusters**（AMD【工业界】、University of Toronto）：将低通信分布式训练 DiLoCo 扩展至异构、GPU 数量不等的集群（如 AMD Instinct MI250 与 NVIDIA V100 混训及 8:1/8:2/8:4 非对称规模），把 Prime 框架移植至 AMD GPU 并结合吞吐加权梯度与前瞻外更新实现稳定收敛（高价值异构去中心化训练候补，4 分）。
- [2612.39967](https://arxiv.org/abs/2612.39967) **The Cost of Going Wide: LLM Training across Geo-Distributed GPU Networks**（跨 cs.PF）：扩展 vTrain 为 vTrainNet，量化评估 Megatron-Turing NLG 530B 跨地域多站点 TCP 同步 3D 并行训练的时间代价与跨云 Egress 流量账单，证明 17 个多云站点因出口流量增费 226% 永远无法回本，3 个全球跨洲站点即使调优传输仍需 42% 算力折扣才能打平单数据中心成本（高价值跨地域训练经济性建模候补，4 分）。
- [2612.39831](https://arxiv.org/abs/2612.39831) **RIO: Recursively Self-Improving Cloud Operations Agent via Evolving Its Ontology**（HKUST(GZ)、Huawei Cloud【工业界】）：面向华为云管理面跨 CMDB、告警和指标库的根因排查，构建通过可证伪探针持续验证并演进可执行本体（Ontology）的自改进运维 Agent（开源：`https://github.com/yinwu01/RIO`），在 6 轮生产使用中将准确率从 58.1% 提至 83.9%、错误回答压低 7 倍至 5.4%（3 分）。
- [2612.39834](https://arxiv.org/abs/2612.39834) **RuleDiag: Multi-Agent Microservice Alert Diagnosis Guided by Executable Rules**（南开大学、ByteDance【工业界】）：把告警规则自身蕴含的可执行知识与运行时指标锚定，结合拓扑感知异构指标关联（THMA）实现微服务告警根因定位，在 318 条真实生产告警上达到 0.855 Acc@1 并在生产环境帮值班工程师将排障耗时减半（3 分）。
- [2612.39925](https://arxiv.org/abs/2612.39925) **From Pragmas to Tensix: Compiling OpenMP and OpenACC HPC codes for Tenstorrent accelerators**：设计从 OpenMP/OpenACC 标注的 C/Fortran 循环到 Tenstorrent Wormhole/Blackhole 空间数据流架构的分层编译管线（张量/分片/数据搬运/硬件四级抽象），矩阵原生算子无需改写即可追平 A100 cuBLAS（3 分）。
- [2612.39995](https://arxiv.org/abs/2612.39995) **The Price of Control: An Empirical Study of Programming Representations and Profiling for LLM-Driven GPU Kernel Optimization**（University of Toronto，cs.PL cross-list，跨 cs.PF）：在 RTX 4090 KernelBench 上系统评测 5 个大模型在 Triton、CuTe、CUDA、PTX 四种抽象与不同 Profiling 反馈时机下的 Kernel 优化表现，揭示强模型偏好 CuTe 显式控制、即时 Profiling 让 PTX 提速 26.6% 却让 Triton 降速 8.7%（开源：`https://github.com/taratt/kernelscape.git`，3 分）。
- [2612.40040](https://arxiv.org/abs/2612.40040) **Error Bounds Choose the Representation in Scientific Data Compression**（跨 cs.PF）：揭示科学计算有界有损压缩（cuSZp3/cuSZ/FSZ）误差界限在连续重启中的累积偏差机理，提出 GPU 上决策中位耗时 <15 µs 的元压缩器 BloomBound 将特定物理量误差降低 11–10,500 倍。
- [2612.40870](https://arxiv.org/abs/2612.40870) **TEMPO: Bridging Signal Temporal Logic and Stream Processing for Scalable Monitoring**：将信号时序逻辑（STL）监测规范编译为 Apache Flink 基础流处理算子并支持乱序事件时间处理，吞吐与 CPU 效率超越 RTAMT 与 TeSSLa。
- [2612.40873](https://arxiv.org/abs/2612.40873) **A Queue-Theoretic Framework for High-Throughput Computed Tomography**：面向 3D CT 滤波反投影重建提出排队论感知异构调度框架 QRECON（CPU/GPU 动态卸载 + cuFFTDx 融合 + Tensor Core 反投影），在 A100/H100 上加速 1.82–1.84 倍。
- [2612.41088](https://arxiv.org/abs/2612.41088) **FlowStencil: Accelerating Stencil Computation on Arm SME**：针对 Arm SME 矩阵扩展单元提出面向输出生命周期的滚动累加布局重构与时间融合方法，支持一维 Stencil 并较自动向量化提速最高 12.98 倍。
- [2612.39836](https://arxiv.org/abs/2612.39836) **Can Scalability Laws Extrapolate? A Cross-Domain Benchmark of Retrograde Performance Curves**（cs.AI cross-list，跨 cs.PF）：构建跨十个学科的“先升后降”退化扩展曲线基准库，实证仅靠历史区间拟合良好的经验公式无法可靠外推最优并发规模点。
- [2612.40039](https://arxiv.org/abs/2612.40039) **Marrying Delay-Doppler Waveforms and Parallel Computing: Zak-OTFS on GPUs**（eess.SP cross-list）：面向虚拟化无线接入网（vRAN）实时性约束，对比分析 OFDM 与 OTFS 接收管线的计算强度与 CPU/GPU 硬件亲和性。
- [2612.40014](https://arxiv.org/abs/2612.40014) **Spikes as Needed: Energy-Efficient and Noise-Robust Distributed Neuromorphic Encoding**（cs.NE cross-list）：在 Intel Loihi 2 神经拟态芯片上部署脉冲神经网络替代边缘传感器节点上的 CNN 编码器，以 8.5% 脉冲发放率将动态能耗压低至树莓派 5 的 1/31。
- [2612.40541](https://arxiv.org/abs/2612.40541) **From One Bit to Logarithmic Messages: Efficient Computation in Anonymous Dynamic Networks**：研究链路每轮任意变化的匿名动态网络中带领导者节点与 1-bit 消息计数及多集函数计算的确定性同步轮次界。
- [2612.40918](https://arxiv.org/abs/2612.40918) **Optimal Distributed Exact Sampling of Colorings of Trees**（cs.DS cross-list）：给出无根树上基于 CONGEST 模型的渐近最优 $O(\log_q n)$ 轮次精确均匀随机 $q$-着色分布式采样拉斯维加斯算法。
- [2612.41375](https://arxiv.org/abs/2612.41375) **Compressed Planning for In-Place Interval Relocation: Unit Write Amplification and Bounded-Scratch Parallelism**（cs.DS cross-list）：面向重叠区间原地内存搬移提出写放大严格为 1.0 的压缩并行依赖规划器，消除与搬运体量成正比的元数据膨胀。

#### cs.OS（Operating Systems）
- [2612.40988](https://arxiv.org/abs/2612.40988) **REFORGE: Rethinking KV Management for Efficient Generative Recommendation Serving**（Shanghai Jiao Tong University、Huawei Technologies Co., Ltd.【工业界】）：针对长历史生成式推荐推理，区分小动作空间（action-KV 窗口内复用）与大物品空间（基于用户活跃度分层放置 + 代价引导选择性 item-KV 重算），并协同搜索面积/功耗受限的 NPU 架构配置，平均吞吐较全量 KV 缓存提升 **3.035 倍**（高价值推理 KV 分层管理候补，4 分）。

#### cs.PF（Performance）
- [2612.40065](https://arxiv.org/abs/2612.40065) **Post-Quantum OpenID Connect: Measuring the Performance Overhead of ML-DSA Token Signatures and Hybrid TLS in Authorization Code Flows**（cs.CR cross-list）：全链路实测后量子密码迁移（ML-DSA 签名与混合 TLS 1.3）在 OpenID Connect 登录中的性能开销，指出真正致命的瓶颈不是 CPU 算力而是证书链膨胀撑爆 TCP 初始拥塞窗口（多一次 RTT 增约 150 ms）以及 ID Token 突破浏览器 4 KB Cookie 上限。

#### cs/new 关键词补充（非 cs.DC/OS/PF 主类）
- [2612.41334](https://arxiv.org/abs/2612.41334) **NumericBridge: Mitigating Numerical Discrepancies in Existing GPU and NPU Stacks at Scale**（深圳河套学院、香港中文大学（深圳）、中山大学、华为【工业界】等，cs.AI）：开源面向推理、SFT 与 RL 跨 GPU/NPU 软件栈迁移数值偏差的 Agent 诊断与自动修复框架，截至 2026 年 12 月社区已沉淀 1,109 个案例与 279 个验证修复，向上游 21 个项目提交 45 个 PR（高价值跨芯片栈可靠性候补，4 分）。
- [2612.40182](https://arxiv.org/abs/2612.40182) **Godwit: Burning Model Weights for KV Cache During a Single Generation**（cs.LG）：提出在单次生成过程中单向“烧毁（裁剪）”嵌套子配置权重把空闲显存无缝让渡给 KV Cache 的有限时域控制策略（在 Qwen3-8B 单并发下将上下文延长 36,864 tokens，Gemma 3n E4B 16 并发下延长 19,455 tokens）（3 分）。
- [2612.41143](https://arxiv.org/abs/2612.41143) **Good Readers Can Be Poor Writers: KV Cache Reuse in Looped Language Models**（cs.LG）：针对循环深度 Transformer 揭示读写策略耦合问题并推导精确预填充关键路径，在 vLLM 中实现按类分键前缀复用与只读终端复用（RTR-RO），在 12 轮循环下预填充提速 2.97 倍、显存从 72 GiB 降至 24 GiB（开源：`https://github.com/ElementQi/looped-kv`，3 分）。
- [2612.40477](https://arxiv.org/abs/2612.40477) **KVSteer: Configuration-Aware Mixed-Precision KV Cache Allocation for Sparse MoE Models**（cs.AI）：面向稀疏 MoE 模型提出基于真实执行功能反馈的跨层混合精度 KV Cache 分配搜索算法（在 5-bit 下降 KL 散度 7.2% 并加速搜索前向 3.31 倍）。
- [2612.40324](https://arxiv.org/abs/2612.40324) **SIEVE: Estimate-Aware Clustering in the Query-Induced Space for Sparse Attention**（cs.LG）：在查询诱导得分空间中对 KV 键聚类以降低稀疏注意力估计误差与关键键漏检率（开源：`https://github.com/nguyenngocbaocmt02/SIEVE`）。
- [2612.41054](https://arxiv.org/abs/2612.41054) **DualGate: Early Stopping for Reasoning Language Models via Selective KV Cache Probing**（cs.CL）：通过双门控选择性探测全注意力层 KV Cache 判断推理模型何时可提前停止思考，在离线回放上最高节省 72.1% Token 且几乎无损精度。
- [2612.40742](https://arxiv.org/abs/2612.40742) **SpectraSim: Characterizing and Modeling Modern GPU Ray-Tracing Architectures**（cs.AR）：通过模型引导成对微基准探针逆向解析 NVIDIA L40 光线追踪硬件微架构细节并构建周期级模拟器 SpectraSim（较 Vulkan-Sim 2.0 提速 6–20 倍且 MAPE 显著降低）。
- [2612.40932](https://arxiv.org/abs/2612.40932) **SherryOmni: How Far Can One GPU Take You? Parameter-Efficient Adaptation of Qwen4 for Spoken Dialogue**（cs.LG）：在单张 RTX PRO 6000 Blackwell 上对冻结的 Qwen4-35B-A3B 进行 1,495 万语音接口参数适配，并在原生 vLLM-Omni 下验证 BF16/FP8/NVFP4 部署。
- [2612.40553](https://arxiv.org/abs/2612.40553) **Maximum Interference Degree and Maximal Scheduling Under Cumulative Interference**（cs.NI）：解决平面等功率站点累积干扰模型下贪心分布式极大调度完成时间与干涉度上界的两个开放数学问题。
- [2612.39826](https://arxiv.org/abs/2612.39826) **Incremental Observation Opportunity Generation for Rolling Satellite Scheduling of Moving Vessels**（cs.AI）：提出依赖感知增量维护算法 DAIM，加速移动船只卫星滚动观测窗口生成 86.03%–97.78%。
- [2612.40007](https://arxiv.org/abs/2612.40007) **Correlation Clustering Beyond the Integrality Gap of the Cluster LP**（cs.DS）：证明 Cluster LP 在关联聚类上的整性间隙精确为 4/3，并借助符号 SDP 实现 $(4/3-10^{-63})$-近似。
- [2612.40024](https://arxiv.org/abs/2612.40024) **Shared State Hierarchical Hidden Markov Mixtures for Clustering Full Opera Audio Data**（cs.SD）：提出三层共享状态分层隐马尔可夫混合模型用于大规模歌剧音频片段聚类。
- [2612.40096](https://arxiv.org/abs/2612.40096) **Monotonicity in Sensor Scheduling for Remote State Estimation over Hidden Markov Channels**（eess.SY）：引入状态空间折叠恢复隐马尔可夫信道下远程状态估计传感器调度的结构单调性。

---

### 今日趋势小结

1. **AI Agent 沙箱与集群编排正从“冷起停孤岛”全面转向“内存精细外科 + 策略秒级在线演进”**：Agent 运行时“长时等大模型思考、短时脉冲调用工具”的特质正在重塑两层基础设施。底层内核上，**Rill** 证明了在 MicroVM 空闲等待期做内存回收不能一刀切或拆碎 2 MiB THP，必须协同 MGLRU、顺序压缩日志落盘与无拆分 Guest 归还才能稳住数百并发下的 PSI 尾延迟；集群编排上，**RSI-Scale** 面对 40 万级多轮 Agent 的流式负载漂移，用 CPU 仿真器搭配在线毫秒级原子热切换策略运行时替代昂贵的真机试错，把集群调优周期压进了分钟级。
2. **KV Cache 治理打响“立体空间突围战”：向上压缩进核、向外无损吃远端内存**：面对动辄数十 K 乃至百万级的上下文，单纯加显存已经彻底无解。今日出现了三条极其互补的系统突围路线：**Rivus** 通过合并 PagedAttention 碎片、逐层计算重叠与最小带宽限流，让全远端 CPU KV Cache 跑出 95% 以上本地 HBM 速度；**The 2KB Token** 通过跨层 int4 联合编码与免解包 Triton 内核让单张 24 GB L4 扛起 64 路 32k 并发；**TokenBox** 则在多模态视频 Agent 中用更轻量的 Vision Token 替代笨重的 KV Cache 驻留，以小幅重算换取 7 倍存储压缩。
3. **LLM 训推基础设施进入“异构适配 + 全栈联合寻优”深水区**：一方面，混合注意力（GDN/稀疏/稠密混搭）和异构加速器（Ascend NPU、AMD+NVIDIA 混训）迫使底层系统推翻过去的同质假设——**PanPipe** 为此重写了 1F1B 槽位上界求解器，**PlateauTree** 把投机树预算死死卡进昇腾 Tile 平台期与片上 UB，**TorchSpec** 则把万亿级投机草稿训练拆成独立扩缩容的 PD 池；另一方面，Amazon 的 **MARS** 与 **FM-Warm** 等工作再次印证：相比在固定硬件上苦抠微参数，跨实例机型、并行度、框架或紧贴业务代价指标做联合全局决策，才是真正能省下 20%–60% 真金白银的杠杆点。
