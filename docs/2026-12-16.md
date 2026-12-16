## arXiv 系统方向日报 · 2026-12-16

### 今日概览

- **抓取范围**：`cs.DC`（68 篇）、`cs.OS`（12 篇）、`cs.PF`（10 篇）及 `cs/new` 关键词补充（34 篇），跨分类去重后共 117 篇候选（已排除 Replacements）。
- **入选深读**：12 篇（6 篇 5 分、6 篇 4 分，覆盖 GPU 多租户弹性隔离、MicroVM 分层存储与 CXL 内存池、Linux Agent 沙箱安全、Agent 工作流 KV Cache 回收、eBPF 集群负载观测及 RL Rollout 调度）。
- **今日必读**：
  1. **LegoMPS**: 港科大与南科大团队通过“宿主/执行器上下文解耦 + 预热 SP-MPS 档位零拷贝路由 + SASS 隔离”，让共享 GPU 在秒级弹性重分 SM 的同时彻底隔离 CUDA 错误，95.7%–98.5% 守住突发 SLO。
  2. **Shale**: 美团与清华大学联合提出 MicroVM 内存与分层根文件系统协同虚拟化架构（DAX CoW + 源感知 EPT 路由），Burst Fork 延迟最高降低 15.4 倍，沙箱并发密度提升 3.1–3.4 倍以上。
  3. **Mooring**: KAIST 与 SK hynix 利用 CXL 内存分层与跨节点池化承接等待期 AI Agent 沙箱内存，免去慢速快照恢复并支持算力均衡迁移，单机承载沙箱数翻至 3.6 倍。
  4. **WAYFARER**: KAIST 与 SK hynix 基于真实多机 CXL 内存池实现 Serverless 函数初始化状态（进程+文件）跨节点只读共享，热备实例减少 4 倍以上，尾延迟最高降低 4.3 倍。
  5. **SBX (Decide on a Copy, Act on Behalf)**: 针对 Linux `seccomp` 用户态通知的 TOCTOU 内存竞争漏洞，提出“拷贝后判定、代为执行”的无特权进程沙箱，1.62 ms 极速启动且阻断全部线程竞争逃逸。
  6. **Interlace**: 浙江大学针对工具调用型 Agent 的 Host KV Cache 回收盲区，引入工作流显式生命周期接口，在 vLLM/LMCache 上实现 48 条工作流均值 19.3s 全部准时完成（基线超 112s 且仅完成 4 条）。

---

### 逐篇解读

#### [1]. LegoMPS: Transparent Multi-Tenant GPU Sharing with CUDA-Error Isolation and Elastic Resource Reallocation
- 中文译名：LegoMPS：支持 CUDA 错误隔离与弹性资源重分配的透明多租户 GPU 共享系统
- 链接：https://arxiv.org/abs/2612.19616
- 作者：Yongkang Zhang, Hongyi Lu, Fengwei Zhang, Xiaowen Chu, Shuai Wang
- 单位：香港科技大学（HKUST）、南方科技大学（SUSTech）、香港科技大学（广州）（HKUST(GZ)）
- 分类：cs.DC
- 方向标签：GPU 共享与切分 / 多租户混部 / AI Infra
- 相关度：⭐⭐⭐⭐⭐ (5/5)
1. **核心贡献**
   提出透明 GPU 共享系统 LegoMPS，通过“拆分式 CUDA 上下文执行”打破现有 NVIDIA 共享原语在“动态弹性调整 SM”与“租户故障域隔离”之间非此即彼的僵局，支持低延迟在线推理（LS）与尽力而为批处理（BE）在单卡上安全混部。
2. **原理解析**
   在 K8s GPU 集群混部中，传统动态多路复用（如非隔离 MPS/时间片）一旦某个 BE 租户触发 CUDA 越界或非法指令，整张卡的在线推理 Pod 会一起陪葬；而静态空间切分（如 MIG/固定 SP-MPS）又把 SM 比例锁死，在线流量一突发就无法扩容。根因在于传统 CUDA 上下文把“显存/句柄所有权”和“核函数执行命运”死死绑在了一起。LegoMPS 将其解耦：每个应用保有一个私有的非 MPS **Host 上下文**来持有缓冲区与句柄，而核函数被路由进一组可随时替换、跨越预热 SP-MPS 档位（tiers）的**执行器上下文（Executor Contexts）**。需要弹性调 SM 时，用户态只需做一次零拷贝队列路由（改不到 10 行 SLO 钩子即可接入突发调度），无需修改任何 GPU Kernel，并通过共享全局堆、单份只读指令缓冲区和两阶段排空（two-phase drain）消灭跨档位重复加载开销。为防止恶意或故障租户跨上下文逃逸，LegoMPS 叠加了加载期 SASS 指令密封（sealing）、独立 DMA 拷贝队列、跨 Open-Module GPU 的 `nvidia-uvm` 扩展以及原始系统调用守卫。
3. **关键结论**
   在 NVIDIA A100 上，LegoMPS 追踪原生 CUDA Graphs 性能偏差在 1% 以内，Eager 模式 PyTorch 达到原生性能的 **0.91–1.01 倍**（传统转发方案相对旧版 cuDNN 慢 1.28–3.57 倍、相对默认原生最高慢 5.71 倍），且代码显存占用 across tiers 保持平直；未调参动态路由即可维持 **95.7%–98.5%** 的突发 SLO 达标率；在 A100、RTX 4500 Ada 与 RTX 3090 上注入 18 种 CUDA 故障与强杀测试，在线推理 **18/18 全部存活**且零输出损坏。
4. **背景地位**
   直击多租户 GPU 共享十年未决的核心矛盾——“要隔离就不能秒级弹，要秒级弹就会连坐崩溃”，为不换硬件即可落地的生产级 GPU 混部底座提供了极佳参考。
5. **落地相关性**
   极高。无需更改用户模型与 CUDA 算子代码，非常契合在 K8s Device Plugin / GPU 池化层引入“在线推理 + 离线训练/评估混部”的平台团队；不过需注意其故障隔离依赖 Open-Module GPU 驱动扩展与加载期 SASS 检查。

#### [2]. Shale: Co-Virtualizing Memory and Layered Storage for Forkable MicroVM Agent Sandboxes
- 中文译名：Shale：面向可分叉 MicroVM 智能体沙箱的内存与分层存储协同虚拟化
- 链接：https://arxiv.org/abs/2612.20824
- 作者：Lanzheng Liu, Zhihao Zhang, Feng Wang, Jiwu Shu, Youyou Lu
- 单位：美团（Meituan）【工业界】、清华大学（Tsinghua University）【知名实验室】
- 分类：cs.OS
- 方向标签：容器与运行时 / MicroVM 沙箱 / 镜像与冷启动
- 相关度：⭐⭐⭐⭐⭐ (5/5)
1. **核心贡献**
   针对 AI Agent 沙箱高频分叉（Fork）与多副本并行试错的需求，在 Linux/KVM 与 Firecracker 上提出 Shale，在不修改 Guest 内核与文件系统的前提下，首次在 VMM/Hypervisor 边界统一协同虚拟化 Guest 内存与多层容器根文件系统。
2. **原理解析**
   在 K8s 中用 Firecracker/Kata 跑编程 Agent 时，内存已经可以通过快照和写时复制（CoW）快速 Fork，但每个微虚机背后的可写多层镜像（OverlayFS）仍需各自挂块设备、维护独立的 Guest Page Cache，或者被迫提前拍平镜像，导致“内存能共享、磁盘页缓存却各自重复占一份”，写入放大和 Fork 延迟居高不下。Shale 在 Hypervisor 与 VMM 交界处打通了内存翻译与分层存储：（1）通过共享组合索引（shared composition index）直接将多层镜像懒映射进 Guest 物理地址空间，彻底取消每个沙箱独立块设备与镜像拍平；（2）提出基于文件的 **DAX 写时复制（file-backed DAX CoW）**，借助源感知的扩展页表（EPT）路由，把修改后的共享页直接重定向到私有的稀疏上层文件（sparse upper files），避免把不可回收的匿名内存锁死在宿主 RAM 中；（3）配合捕获与层重堆叠机制，用 RAM 快照直接共享已初始化的 DAX 元数据，并把私有上层直接封存为新的只读层供后续树状分叉复用。
3. **关键结论**
   基于 Linux/KVM 与 Firecracker 实现并评测真实沙箱负载：Shale 将突发分叉（burst fork）延迟最高削减 **15.4 倍**；对比分层块设备、NBD、reflink、精简配置（thin-provisioning）及传统 DAX 基线，并发沙箱驻留密度在读密集场景提升高达 **3.1 倍**，在写密集场景提升超过 **3.4 倍**。
4. **背景地位**
   来自清华存储团队与美团一线工程团队的合作，精准补齐了 MicroVM 在“多层容器镜像存储 CoW 与内存 CoW 割裂”这一关键拼图，且保持 Guest 内核零侵入。
5. **落地相关性**
   极高。直接面向基于 Firecracker/Kata 的企业级 Agent 沙箱平台（如代码执行、SWE 评测、RL 环境池），可在兼容标准 OCI 多层镜像的前提下大幅压降单机内存成本与 Fork 尾延迟。

#### [3]. Mooring: Scaling AI Agent Sandboxing with Memory Tiering and Pooling over CXL
- 中文译名：Mooring：基于 CXL 内存分层与池化的 AI Agent 沙箱高密度扩展系统
- 链接：https://arxiv.org/abs/2612.21578
- 作者：Igjae Kim, Kwanghoon Choi, Hongjin Kim, Minho Ha, Jeongseob Ahn, Jaehyuk Huh
- 单位：KAIST【知名实验室】、SK hynix Inc.【工业界】、Korea University
- 分类：cs.OS
- 方向标签：容器与运行时 / MicroVM 沙箱 / 集群调度与内存池化
- 相关度：⭐⭐⭐⭐⭐ (5/5)
1. **核心贡献**
   针对 AI Agent 沙箱绝大部分生命周期都在等待 LLM 响应或人类确认、却持续死锁本地 DRAM 的资源困局，提出基于 CXL 内存分层与跨节点池化的沙箱管理架构 Mooring，免除耗时的快照冻结/恢复即可实现高密度驻留与跨机负载均衡。
2. **原理解析**
   传统方案为了腾出被空闲 Agent MicroVM 占满的内存，往往在等待期做内存快照压缩落盘，结果下一条 Shell 命令到来时，反序列化恢复沙箱比跑一条 `pytest` 还慢；就算给每台宿主机单插本地 CXL 扩展卡，等待页仍可能赖在 DRAM 里，且“A 节点内存耗尽、B 节点 CPU 空闲”的集群碎片依然无解。Mooring 基于两条直觉重构了沙箱生命周期：（1）**节点内分层（Tiering）**：在内存压力下，把等待时间最长的沙箱页面顺滑下沉到 CXL 内存，下一轮命令到来时直接按字节原地访问，零恢复开销；（2）**跨节点池化（Pooling）与轻量迁移**：将 CXL 作为多宿主机共享内存池，当原节点算力或突发命令打满时，只需把沙箱执行控制流轻量迁移到有空闲 CPU 核的邻居节点，原地直接访问池化里的原有内存状态即可继续跑——就像 K8s Pod 跨 Node 秒级飘移而无需搬运内存镜像。
3. **关键结论**
   在配备真实共享 CXL 内存设备的双节点实验平台上，Mooring 单节点承载的沙箱并发数是传统 DRAM 预留基线的 **3.6 倍**；命令执行耗时仅为纯 DRAM 的 **1.27 倍**（而传统快照恢复方案高达 **4.05 倍**）；在负载不均场景下，CXL 池化与跨节点迁移将执行慢化从 **1.44 倍**进一步压低至 **1.28 倍**。
4. **背景地位**
   由 KAIST 与 SK 海力士联合在真实 CXL 硬件原型上验证，将 CXL 内存池与“Agent 沙箱长时间等待+短时突发计算”的负载特征完美匹配，代表了下一代高密度 Agent 云底座的硬件演进方向。
5. **落地相关性**
   高（中长期架构演进与调度参考）。虽然生产 CXL 内存池尚在普及进程中，但该论文对“沙箱等待期冷页分级换出 + 跨核迁移”的调度策略在 NUMA/RDMA 远程内存或本地压缩内存池上同样有借鉴价值。

#### [4]. WAYFARER: Sharing Initialized Function State Across Hosts with CXL Pooled Memory
- 中文译名：WAYFARER：基于 CXL 池化内存实现跨宿主机共享 Serverless 函数初始化状态
- 链接：https://arxiv.org/abs/2612.21551
- 作者：Igjae Kim, Hongjin Kim, Kwanghoon Choi, Minho Ha, Jaehyuk Huh
- 单位：KAIST【知名实验室】、SK hynix Inc.【工业界】
- 分类：cs.OS
- 方向标签：Serverless / 冷启动优化 / CXL 池化内存
- 相关度：⭐⭐⭐⭐⭐ (5/5)
1. **核心贡献**
   提出面向 Serverless 平台的跨节点初始化状态共享系统 WAYFARER，依托 CXL 池化内存让任意宿主机都能零拷贝地从同一份“进程+初始化文件”完整快照中直接拉起函数实例，突破传统 Warm 实例绑定单机的调度瓶颈。
2. **原理解析**
   在传统 K8s/Knative Serverless 集群中，为了避免冷启动，平台会保留一部分初始化好的“热容器/微虚机（Warm Instances）”。但热实例的内存状态死锁在某一台宿主机上——流量来了要么全往那台机器挤造成热点，要么去别的机器重新经历漫长的冷启动。把快照放进 CXL 池化内存看似自然，却有三大拦路虎：（1）当前 CXL 池通常缺乏跨主机硬件缓存一致性（Cache Coherence），多机同时读写易踩脏数据；（2）初始化阶段在本地磁盘生成的文件不在进程内存快照里，切到新机器一打开就报错；（3）不同函数“从快照恢复”与“复用空闲沙箱”的成本差异巨大，不能一刀切。WAYFARER 对每个函数只捕获一次包含进程内存与初始化文件的完整快照，遵循**“发布一次、只读共享”**原则从而天然规避跨机一致性难题，任意主机无需文件拷贝即可直连恢复；同时按函数在线画像恢复代价与复用代价，结合该函数的延迟 SLO 动态决定每次请求该原地复用还是跨机恢复、以及哪些空闲实例值得保留。
3. **关键结论**
   在真实多主机 CXL 池化内存原型上的评测显示，相比当前最先进的 Serverless 状态管理基线，WAYFARER 保留的常驻热实例数量减少了 **4 倍以上**，本地内存占用最多节省 **27%**，并在不牺牲 SLO 达标率的前提下将尾延迟最高降低了 **4.3 倍**。
4. **背景地位**
   与同团队的 Mooring 形成姊妹篇，从面向 Agent 的长驻沙箱拓展到面向 FaaS 的无服务器函数弹性调度，首次在真实 CXL 池上把“进程态+文件态+SLO 策略”闭环打通。
5. **落地相关性**
   高。即便当前集群尚未部署 CXL 交换机，其“单次捕获不可变进程+文件快照 + 基于 SLO 收益矩阵的 Keep-Alive 驱逐策略”也可直接用于改进 Knative/OpenWhisk 等平台的局部性调度与快照缓存池。

#### [5]. Decide on a Copy, Act on Behalf: What a Process Sandbox, Can and Cannot Guarantee for Self-Evolving Agents
- 中文译名：复制后决策、代为执行：自演化智能体下进程沙箱的能力边界与安全保障
- 链接：https://arxiv.org/abs/2612.20339
- 作者：Yusheng Zheng, Wenhui Zhang, Cong Wang
- 单位：论文未注明
- 分类：cs.OS, cs.AI, cs.CR
- 方向标签：容器与运行时 / 沙箱安全隔离 / Linux 内核机制
- 相关度：⭐⭐⭐⭐⭐ (5/5)
1. **核心贡献**
   揭示当前基于 `seccomp` 用户态通知（user notification）的轻量进程沙箱存在严重 TOCTOU（检查与使用时间差）竞态漏洞，并构建面向自演化 AI Agent 的无特权 Linux 进程沙箱 SBX，在 1.62 ms 启动延迟下实现进程级强隔离与凭据防泄密。
2. **原理解析**
   当编程 Agent 在本地生成代码、访问私有数据、用 API Key 调用外部服务并将成功脚本持久化为 Skill 时，一条恶意 Prompt 注入就能让生成的多线程代码攻击宿主机：比如在调用 `connect` 或 `execve` 触发 `seccomp-unotify` 时，先传入合法路径骗过监督进程（Supervisor）检查，然后在监督进程放行、Linux 内核真正重新读取该指针参数的微秒缝隙里，用另一个并发线程把内存地址内容篡改为内网敏感目标（TOCTOU 攻击）。SBX 建立了一套严格的中介铁律（mediation discipline）：**在监督者私有副本上做决策，由监督者代为发起网络调用与文件打开（并透过代理注入真实凭据，使沙箱内进程永远碰不到明文 Key）**；仅当 Landlock 或全沙箱范围的 `ptrace` 冻结能够担保内核重读不被篡改时，才允许内核直接放行原系统调用。同时，沙箱引入分级写入（staged writes）支持无 `ptrace` 的 Skill 变更安全回滚，并通过形式化权限模型划清了进程级隔离与 Agent 层状态控制各自的边界。
3. **关键结论**
   在对抗性线程竞态压测中，传统“先检查再放行（check-then-continue）”基线在 100,000 次竞态连接中放过了 **25,108 次**非法外连、在 9,000 次竞态 `exec` 中放过了 **2,237 次**非法参数执行；而 **SBX 拦截了全部测试中的线程竞态攻击**。同时，SBX 沙箱冷启动中位耗时仅 **1.62 ms**，远低于 Docker 容器的 **191 ms**。
4. **背景地位**
   为正在兴起的轻量级“无容器/无虚机 Agent 进程沙箱”（替代笨重 Docker 的 Landlock + seccomp 路线）敲响了内核 TOCTOU 警钟，并给出了经对抗压测验证的工程规范实现。
5. **落地相关性**
   极高。如果团队正在评估用 Landlock + `seccomp` 为本机 Coding Agent 或 Serverless Worker 打造毫秒级免容器沙箱，文中“监督者拷入私有副本 + 代调 `open`/`connect` + Proxy 注入 Secret”的设计模式必须作为标配安全基线引入。

#### [6]. Interlace: Reclaiming Host KV Cache for LLM Agent Workflows
- 中文译名：Interlace：面向大模型智能体工作流的 Host KV Cache 精确回收系统
- 链接：https://arxiv.org/abs/2612.20381
- 作者：Hailiang Zhao, Wenzhuo Qian, Yufei Wang, Xinkui Zhao, Xin Du, ..., Shuiguang Deng 等
- 单位：浙江大学（Zhejiang University）
- 分类：cs.DC
- 方向标签：AI Infra / 推理系统 / KV Cache 管理
- 相关度：⭐⭐⭐⭐⭐ (5/5)
1. **核心贡献**
   指出大模型 Agent 工具调用等待期间“Host 端 KV Cache 误把暂停的工作流当成已结束请求”的痛点，提出轻量级工作流生命周期接口与回收系统 Interlace，可无缝叠加于现有 vLLM/LMCache 等缓存策略之上，精准区分“还在等工具”与“彻底跑完”的缓存页。
2. **原理解析**
   在多轮工具调用 Agent 工作流中，每次模型停下来等外部沙箱或 API 返回时，把超长历史 KV Cache 卸载到主机内存（Host KV Cache，如 LMCache）可以省去回来后的重算。但现有缓存引擎只看 LRU/LFU 等近期访问频次，根本分不清一条静默中的长历史到底是“正在等工具的半截工作流”，还是“已经彻底结束、再也不会回来的死对话”，结果大量本该立即释放的死历史长期霸占 Host 内存，把真正等工具的活跃工作流历史挤爆驱逐。Interlace 的洞见极为干脆：**缺少的不是更聪明的预测算法，而是一个来自调用方的结束事件信号**。它在每次生成时发布不可变的整页（whole-page）源对象，仅当没有任何活跃所有者或未完成拷贝句柄引用时才回收该页面（严格尊重多分支共享 co-owners），并在工作流唤醒返回时仅精确恢复显存中缺失的页区间（device extents）。
3. **关键结论**
   在配备 12.58 GiB 显存 KV 与 16 GiB 主机 KV 的 C550 服务上评测 48 条 Agent 工作流：Interlace 将全部 48 条工作流准时跑完，平均完成耗时 **19.3 s**，而原生 vLLM APC 与原版 LMCache 仅按时完成了 4 条（平均耗时飙升至 **112.2 s** 和 **125.1 s**）；仅将 Interlace 的完成回收规则接入 LMCache，即可把宿主查找时完整初始历史的可用率从 **11/96** 暴拉至 **96/96**、准时达标数从 4 提升到 48。该接口还成功跨平台迁移验证于 **Ascend NPU、NVIDIA H20 与 AMD GPU**。
4. **背景地位**
   浙江大学邓水光教授团队力作，用极简的“显式所有权生命周期通知”四两拨千斤地解决了 Agent 推理 Host Cache 驱逐失配问题，并完成了 NVIDIA/AMD/昇腾三端异构验证。
5. **落地相关性**
   极高。对已部署 vLLM + LMCache / Mooncake 承接多轮 Agent 业务的团队几乎零门槛接入：只需让上层 Agent 编排器（或 K8s Gateway）在会话终结/取消时向推理引擎下发一个生命周期释放回调即可立竿见影释放 Host 内存。

#### [7]. Eidolon: Accelerating OS Agent Serving with Speculative Action Execution
- 中文译名：Eidolon：基于投机动作执行的操作系统智能体服务加速系统
- 链接：https://arxiv.org/abs/2612.21689
- 作者：Zerui Wang, Qinghao Hu, Hanjing Wang, Haojie Duanmu, Haoran Xu, ..., Rong Chen 等
- 单位：上海交通大学（Shanghai Jiao Tong University）【知名实验室】、上海人工智能实验室（Shanghai AI Laboratory）、MIT【知名实验室】、复旦大学（Fudan University）、香港中文大学（CUHK）
- 分类：cs.DC, cs.AI
- 方向标签：AI Infra / OS 沙箱运行时 / 投机执行
- 相关度：⭐⭐⭐⭐ (4/5)
1. **核心贡献**
   针对 Computer-Use（OS Agent）每步必须等模型长篇大论思考完、再操作桌面、再干等桌面响应的串行延迟瓶颈，提出软硬协同服务系统 Eidolon，利用 `dfork` 桌面写时复制分叉原语实现“边思考、边提前试跑动作”。
2. **原理解析**
   在桌面自动化（如 OSWorld）任务里，LLM 往往要生成几百个思维链（Thinking）Token 后才吐出“点击某按钮”的动作，然后整个流水线又要卡住等待浏览器/桌面应用渲染响应。作者观察到：仅凭当前截图和历史记录，其实在思考刚开始时就能大致猜出下一步动作。Eidolon 由两块核心拼图构成：（1）推理侧 **DraftCore**：把轻量级激活 LoRA（activated-LoRA）草稿器直接寄生在主策略模型的冻结权重和前缀 KV Cache 上，以极低代价抢跑吐出候选 GUI 动作；（2）沙箱侧 **MirrorDesk**：设计全新 OS 原语 **`dfork`（desktop fork）**，直接复用共享 Guest 内核，仅通过写时复制（CoW）克隆桌面进程及其相关状态来隔离投机执行的桌面副作用——主模型思考完毕验证猜对了就直接切换提交，猜错了瞬间丢弃分支零污染，就像给桌面环境做了个微秒级 Git 分支。
3. **关键结论**
   在 OSWorld 基准测试中，Eidolon 在不损失任务成功率的前提下将单步执行最高加速 **1.44 倍**，逼近理想零开销重叠上限的 **89%–93%**；底层的 MirrorDesk 能在 **62 ms** 内完成整个桌面分叉，比现有沙箱克隆方案快 **8.8–48.2 倍**。
4. **背景地位**
   上海交大 IPADS 实验室与上海 AI Lab、MIT 等联手将计算机体系结构的“投机执行 + CoW 分叉”思想引入 GUI/OS Agent 服务全栈，打破了推理思考与环境执行严格串行的天花板。
5. **落地相关性**
   中高。对云桌面/浏览器自动化 Agent 平台（Computer-Use Sandbox）有直接启发：在 K8s 容器或 VM 沙箱内通过进程级 CoW 分支隔离“动作预执行”，能显著改善交互式用户的端到端响应体感。

#### [8]. Phoenix: Cooperative CPU-GPU Scheduling with Automatic Deadline Discovery for Reliable Physical AI Pipelines
- 中文译名：Phoenix：面向可靠具身智能流水线的自动截止期发现与 CPU-GPU 协同调度器
- 链接：https://arxiv.org/abs/2612.19468
- 作者：Vlad-Petru Nitu, Konstantinos Kanellopoulos, Spiros Galanopoulos, Harsh Songara, Ganesh Ananthanarayanan, ..., Onur Mutlu 等
- 单位：ETH Zürich【知名实验室】、Microsoft Research【工业界】、New York University (NYU)
- 分类：cs.OS, cs.RO
- 方向标签：编排与调度 / 异构资源混部 / 性能与可靠性
- 相关度：⭐⭐⭐⭐ (4/5)
1. **核心贡献**
   针对机器人/具身智能等异构 CPU-GPU 混部系统中“任务截止期（Deadline）全靠人工拍脑袋配置、CPU 与 GPU 调度器各自为战导致固定优先级互相饿死”的问题，提出免改内核与驱动的协同调度器 Phoenix。
2. **原理解析**
   在一台边缘服务器或机载计算节点上同时运行视觉-语言-动作模型（VLA）、实时定位建图（SLAM）和后台尽力而为（BE）任务时，如果用固定优先级死保 VLA，SLAM 帧就会大量超时丢帧；反过来死保 SLAM，VLA 任务又会失败。而且到底每条流水线能容忍几毫秒卡顿，随任务和场景动态变化，开发工程师很难手写静态 QoS 阈值。Phoenix 设计了两步走方案：（1）**离线自动发现 Deadline**：在仿真中逐个对单条流水线的进程注入可控暂停，测出不破坏任务成功率的最大容忍暂停时长；由于人为暂停的伤害必定大于等于同延迟的并发干扰，每条流水线只需单次画像即可安全导出真实松弛时间（Slack）上限；（2）**在线 Slack 驱动协同调度**：运行时不再比静态优先级，而是由统一截止期管理器按剩余 Slack 动态抬升紧急流水线的 CPU 线程调度权、节流抢内存带宽的 BE 线程，并推迟 BE 任务的 GPU 核函数下发。
3. **关键结论**
   在边缘服务器上同时混跑 VLA、SLAM 与 BE 负载的测试表明：Phoenix 将逾期或丢弃的 SLAM 帧从固定 VLA 优先级下的 **40%–44%** 骤降至 **1.8%–2.0%**，同时将任务成功率从固定 SLAM 优先级下的 **86.7%** 提升至 **95.5%**，且自动发现的截止期与专家手工调优效果持平。全套方案**无需修改 OS 内核、GPU 驱动或机器人框架**。
4. **背景地位**
   由 ETH Onur Mutlu 组与微软研究院联合推出，展示了“用户态注入延迟压测自动推导 SLA 边界 + 跨 CPU/GPU 统一 Slack 编排”的优雅范式。
5. **落地相关性**
   高。这种零内核入侵的“单次暂停画像找 Slack + 用户态节流 BE 内存/核函数”思路，完全可以平移到 K8s 边缘节点或云端多流并发混部（如多媒体处理 + 推理 Pod 混跑）的节点代理（Node Agent）中。

#### [9]. KVStripe: Load-Balanced Execution of Decode Attention in LLM Serving
- 中文译名：KVStripe：大模型推理服务中 Decode Attention 的负载均衡执行接口
- 链接：https://arxiv.org/abs/2612.20395
- 作者：Hailiang Zhao, Xianliang Chen, Zenong Ye, Qianchen Ding, Peng Chen, ..., Shuiguang Deng 等
- 单位：浙江大学（Zhejiang University）
- 分类：cs.DC
- 方向标签：AI Infra / 推理系统 / 算子调度优化
- 相关度：⭐⭐⭐⭐ (4/5)
1. **核心贡献**
   针对大模型 Decode 阶段同批请求上下文长度相差十倍以上导致 Attention 计算严重倾斜的问题，提出引擎图运行时兼容的 Worker 级区间划分执行接口 KVStripe，解决“拆分过细导致规约与布局重排开销反噬性能”的权衡难题。
2. **原理解析**
   在 Continuous Batching 推理中，每个 Decode Step 所有请求都只算 1 个新 Token，但有的请求历史 KV 只有几百 Token，有的却长达数万 Token，导致 GPU SM 负载严重不均（大长尾卡住整步）。现有 FlashDecoding 等做法会把长序列按区间切分并行计算再做规约（Reduction），但如果切片数选不好，物化中间结果、二次规约和把输出塞回引擎期望张量布局的“实现开销（realization costs）”反而会把拆分收益吃光；并且一旦涉及静态捕获的 CUDA Graph，动态改切片规划还会触发重捕获或失效。KVStripe 通过引擎图运行时对外发布一张每步统一的**区间映射表（range map）**，在每一层动态解析到引擎的 KV 物理地址映射上；理论上证明在固定合并并行度下，存在一个与后端无关的全局最优统一分页上限（可用简单二分查找秒级求解），并直接将结果写入调用方期望布局、复用物理页索引来榨干执行开销。
3. **关键结论**
   在 H20（SGLang/FlashInfer）、昇腾 910C（vLLM-Ascend）与 C550（vLLM）三大异构推理栈上验证：匹配轨迹回放分别将 1s/40ms 目标下的有效吞吐（Goodput）提升 **2.97%–4.24%**、**3.92%–4.19%** 与 **11.94%–12.11%**；在 C550 上，满足 90% 达标率的请求到达率区间从 `[0.325, 0.35)x` 拓宽到 `[0.475, 0.50)x`，TPOT 达标延迟从约 **42 ms** 降至 **20 ms**；甚至固定四分组（four-group）策略即可逼近在线最优选择的全部收益。
4. **背景地位**
   同样出自浙大团队（与前文 Interlace 同班底），把长短混批 Decode Attention 切分的“规划理论 + CUDA Graph 工程实现”同时在英伟达和国产昇腾生产引擎上跑通落地。
5. **落地相关性**
   高。可直接参考其“固定归并并行度 + 二分寻优页上限 + 直写目标布局”的设计，优化内部 vLLM / SGLang / vLLM-Ascend 推理引擎在长短混合业务下的 TPOT 尾延迟。

#### [10]. Coda: Efficient Long-Context LLM Serving via Lossless KV Cache Offloading
- 中文译名：Coda：基于自投机解码与无损 KV Cache 卸载的高效长上下文大模型推理系统
- 链接：https://arxiv.org/abs/2612.22688
- 作者：Yikang Yue, Yuqi Xue, Chen Wang, Alaa Youssef, Jian Huang
- 单位：UIUC【知名实验室】、IBM Research【工业界】
- 分类：cs.LG, cs.DC
- 方向标签：AI Infra / 推理系统 / 显存卸载与投机解码
- 相关度：⭐⭐⭐⭐ (4/5)
1. **核心贡献**
   打破“KV Cache 卸载到 Host 内存省显存但受限于 PCIe 带宽，做稀疏/量化省带宽又伤生成精度”的困局，在 vLLM 中提出无损卸载推理引擎 Coda，利用稀疏注意力自投机解码把全量 KV 读取频次压缩至每个验证步仅一次。
2. **原理解析**
   长上下文推理很快会撑爆单卡 HBM，把 KV Cache 卸载到主机内存（DRAM）后，每个 Decode Token 都要把海量 KV 经由 PCIe 或 NVLink-C2C 搬回 GPU，立刻撞上互联带宽墙。Coda 巧妙利用了**“生成草稿可以近似、验证必须绝对无损”**的特性：在草稿阶段（Drafting）只把一小撮稀疏核心 KV 常驻在 GPU 显存里，连续快速猜出多个候选 Token；只有在最后的验证阶段（Verification Pass）才从 Host 内存搬运一次完整 KV Cache 并一次性并行校验多个 Token——**等效把主机搬运带宽分摊了数倍，且数学上保证输出 100% 无损**！为榨干互联带宽同时保住小页草稿精度，Coda 在 GPU 上设计了日志结构 KV Cache（将小页面聚合为大块页对齐段做合并 DMA 传输），并用带宽感知调度器把“正在草稿”和“正在验证”的请求混编进同一个 Forward Batch 平衡算力与搬运时间，辅以层级流水线预取掩盖传输延迟。
3. **关键结论**
   在 vLLM 中实现并分别于 PCIe 连接的 **H100 NVL** 与 NVLink-C2C 连接的 **GH200 Superchip** 上评测：Coda 相比原生 vLLM 将 Token 生成吞吐提升 **1.30–2.79 倍**（H100 NVL）与 **2.16–3.44 倍**（GH200），并领先现有最优无损 KV 卸载系统 **23%–48%**。
4. **背景地位**
   UIUC 与 IBM Research 团队给出的长上下文推理体系结构典范——不再把“投机解码”和“层次化存储卸载”当成两件孤立的事，而是用自投机从算法-系统联合视角重塑 I/O 频率。
5. **落地相关性**
   高。针对长上下文高并发且对输出准确率零妥协（如代码生成、复杂检索）的 vLLM 部署集群，尤其在 PCIe 带宽较紧的普通 GPU 节点上能用主存换出可观的并发容量。

#### [11]. AgentTax: Understanding AI Coding Agents as an Emerged Systems Workload
- 中文译名：AgentTax：将 AI 编程智能体作为新型系统负载的实证剖析与税负治理
- 链接：https://arxiv.org/abs/2612.22614
- 作者：Bintang Dwi Marthen, Yunjia Zheng, Yiyu Liu, Raminder Singh, Manasvita Joshi, ..., Juncheng Yang 等
- 单位：Harvard University【知名实验室】、Harvard FAS Research Computing
- 分类：cs.DC
- 方向标签：集群调度与超卖 / eBPF 可观测性 / AI Infra
- 相关度：⭐⭐⭐⭐ (4/5)
1. **核心贡献**
   首次基于长达 26 天的生产集群全节点 **eBPF 追踪 + Slurm 调度日志**，全面量化 AI Coding Agent 给共享计算基础设施带来的“智能体税（Agent Tax）”，揭示其在调度器轮询、共享存储扫描、空闲内存驻留和资源超申等方面的剧烈冲击。
2. **原理解析**
   共享集群（无论是 Slurm 还是 K8s）的登录节点、API Server 与分布式存储（如 Lustre/NFS/CephFS）原本是按“人类工程师打字思考的慢节奏”设计的。如今 AI 编程 Agent 自动替人类写脚本、扫代码库、提交训练/评测 Job，把人类每几分钟点一次的操作变成了每秒数十次的自动化高频轰炸。作者关联分析了生产 HPC 集群 8 台登录节点连续 26 天的 eBPF 轨迹（期间 33% 活跃用户使用了 Agent，Agent 提交的作业占用了全集群 **41% 的 GPU-hours**），发现每名活跃用户每天：Agent 查询调度器作业状态的频率是人类的 **18 倍**，扫描共享存储的频率是人类的 **41 倍**；此外还长期挂着空闲会话死占登录机 DRAM、大幅超额申领资源、并在出错后反复提交同样已修复过的错误指令。基于“Agent 能即时读懂拒绝报错并自主调整”的特点，作者进一步设计了一种**调度器智能体（Scheduler Agent）**：根据历史运行画像与用户 Agent 协商精准 Job 资源尺寸，并在拒收作业时直接返回经规则维护者批准的修复方案。
3. **关键结论**
   定量实证了“Agent 占 41% GPU 时长却制造十倍于人类的控制面与存储元数据压力”的现实危机，指出传统基于人类交互节奏假设的集群限流与配额机制亟需重构；团队承诺开源包含 **205 万条智能体工具调用**的脱敏生产数据集。
4. **背景地位**
   来自哈佛大学生产计算集群与 Juncheng Yang（系统/缓存知名青年学者）团队的硬核一线实证研究，就像当年 Google/Alibaba 集群轨迹论文一样，为云原生与 HPC 集群应对 Agent 化用户负载树立了基准。
5. **落地相关性**
   极高。如果平台团队正在为内部研发开放连接 K8s/Slurm 集群的 Coding Agent（如自动提交测试/微调 Pod），强烈建议立刻检查 API Server `watch/list` 速率、共享 PVC 元数据压力及空闲会话回收策略，并可借鉴“拒绝即给结构化修复建议”的反馈机制。

#### [12]. When to Remember: Working-Set Scheduling for Agentic RL Rollouts
- 中文译名：何时保留记忆：面向 Agentic 强化学习 Rollout 的工作集调度（QwenKeep）
- 链接：https://arxiv.org/abs/2612.22039
- 作者：Tianqi Xu, Yi Cao, Lu Lv, Wenjie Huang, Ye Bai, ..., Mingcheng Wan 等
- 单位：阿里巴巴通义实验室（Qwen Business Unit of Alibaba）【工业界】、Carnegie Mellon University (CMU)【知名实验室】、浙江大学（Zhejiang University）
- 分类：cs.AI（cs/new 关键词补充）
- 方向标签：AI Infra / 训练与 RL 系统 / SGLang 调度
- 相关度：⭐⭐⭐⭐ (4/5)
1. **核心贡献**
   针对多轮工具交互 Agentic 强化学习（RL）中 Rollout 阶段的显存抖动问题，在 SGLang 上提出两阶段工作集调度器 QwenKeep，在“拉高并发吃满 Decode 算力”与“保住已有 KV Cache 及混合架构循环状态免重算”之间动态切换最优策略。
2. **原理解析**
   在跑 SWE-bench/Terminal-Bench 这类多轮 Agent RL 采样（Rollout）时，一条轨迹可能和代码沙箱交互几十轮，上下文越滚越长：早期序列短、工具等待多，往引擎里多放几条轨迹可以显著提高 Decode 批大小、压榨 GPU 吞吐；但到了中后期长上下文阶段，继续硬塞高并发只会让显存被撑爆，把正在工具等待的轨迹踢出显存（Eviction），等工具返回时再重新做超长 Prefill 的代价远远高于少跑几个并发的损失。更棘手的是，类似 Qwen3.5 这样的混合架构大模型同时消耗随长度增长的 KV Cache 与每条轨迹固定大小的循环状态（Recurrent State）两套预算。QwenKeep 设计了一个**两阶段工作集调度器**：早期优先保 Decode 并发度；一旦估算出的“保缓存省下的 Prefill 计算收益”超过了“降低并发带来的 Decode 损失”，就果断切换为**缓存优先准入（Cache-First Admission）**，并对 KV Cache 与循环状态实行联合配额保护，同时为即将增长的上下文预留安全垫。
3. **关键结论**
   基于 **SGLang** 实现并在混合架构模型 **Qwen3.5-397B** 与全注意力模型 **Qwen3-235B** 上评测四项智能体基准：在 Qwen3.5-397B 上，相比 SGLang Model Gateway 基线，QwenKeep 在 Qwen-DeskWork-Bench、SWE-bench、Terminal-Bench 与 $\tau^2$-bench 上分别实现 **1.76 倍**、**3.71 倍**、**2.02 倍**与 **1.08 倍**的端到端加速。
4. **背景地位**
   阿里巴巴通义核心团队结合 CMU 与浙大力量，首次针对“Hybrid Attention+RNN 混合架构超大模型 + 多轮工具调用 RL Rollout”场景给出了双预算工作集准入控制方案。
5. **落地相关性**
   高。对正在自建 Post-Training / RLVR 训练集群、基于 SGLang/vLLM 跑 SWE-bench 或多轮代码沙箱 Rollout 的团队，文中“按重算代价阈值从并发优先切换至工作集保护”的调度逻辑可直接合入网关或推理调度层，立竿见影消解显存驱逐雪崩。

---

### 其他论文（相关度 ≤2）

> 注：今日候选池共 117 篇论文。受正文精读篇幅上限（12 篇）限制，部分相关度 3–4 分的高价值 AI Infra / 系统论文（如 **NexTron**、**PinBeat**、**BigRabbit**、**vHarness**、**LoopServe**、**ChronoServe**、**BOLT-KV**、**ConServe**、**Slurmtainer**、**TierSim**、**IterSim**、**ScaleShift**、**ST-DAG**、**Palette**、**Kustodian**、**EcoCodes**、**CARL**、**Dédale** 等）因排序取舍未在正文展开，一并在下方按来源分类索引，供按需查阅。

#### cs.DC（Distributed, Parallel, and Cluster Computing）
- [2612.19820](https://arxiv.org/abs/2612.19820) **SpecSched: A Coordinated Speculative Decoding Control Plane for Multi-Agent Workflows on Edge GPUs**：面向边缘端多智能体 DAG 工作流反向评估每个验证 Token 对整体完成时间的边际收益来分配投机解码预算，相比 EAGLE-3 缩短均值完工时间 1.22–1.24 倍（高价值端侧推理调度候补）。
- [2612.20313](https://arxiv.org/abs/2612.20313) **NexTron: Next-Generation Training Engine for Frontier Models**（Physion Labs【工业界】）：提出以 Host RAM 为持久化模型状态核心、GPU HBM 仅保留工作集的 RAM-centric 训练引擎，论文报告在 224 张 H100 上训练 2.8T 参数 MoE（百万上下文）、BF16 MFU 达 54.9%，并在 MI325X 与在线 GRPO 上取得显著加速（高价值训推候补）。
- [2612.20682](https://arxiv.org/abs/2612.20682) **PinBeat: Optimizing AI Kernel Performance with Power-Centric Execution Planning**（密歇根大学 & NVIDIA【工业界】& 康奈尔）：针对现代 GPU 先撞功耗墙降频的现象，提出联合周期与瞬时功耗的算子规划与运行时核内动态调度器，在 NVIDIA GB200 与 Rubin 上算子平均提速 1.28 倍、Prefill 降延迟 1.17 倍（高价值算子候补）。
- [2612.21600](https://arxiv.org/abs/2612.21600) **ChronoServe: High-Throughput Serving for Block-Diffusion Large Language Models**（上交大 & Stevens & 清华 & HKUST）：面向块扩散大模型将块切换移出主机调度循环，在单一 CUDA Graph 中完成块间原地转换与 GPU 状态表管理，平均峰值吞吐超 LMDeploy/vLLM 2.23 倍（高价值推理候补）。
- [2612.21776](https://arxiv.org/abs/2612.21776) **Slurmtainer: Safer Agentic Supercomputer Use in Userland**（HZDR / 特拉华大学等）：无需管理员权限即可把 AI Agent 关进无 Slurm 凭证的容器沙箱，通过节点本地代理与限额令牌安全驱动 Slurm（含嵌套作业）提交与监控（高价值沙箱/超算候补）。
- [2612.21875](https://arxiv.org/abs/2612.21875) **IterSim: Rethinking Training Simulation in the Agent Era**（WILL & 清华大学）：面向 Coding Agent 自动优化内核的训练仿真器，单卡即可仿真 32–256 卡 H200 训练步长（误差 1.75%），算力消耗比传统仿真器降 126 倍（高价值 AI Infra 候补）。
- [2612.22271](https://arxiv.org/abs/2612.22271) **Plan Before You Deploy: Simulating KV-Cache Management in LLM Serving**（同济大学 & 阿里巴巴【工业界】& 浙江工商大学）：开源面向 CUDA Graph 与 HBM/DRAM/SSD 跨层 KV 迁移的 KV 原生服务仿真器 TierSim，支持连续批处理、EP 与 PD 分离配置寻优（高价值候补）。
- [2612.22447](https://arxiv.org/abs/2612.22447) **BOLT-KV: Rethinking KV Movement in Confidential LLM Serving**（Acompany）：揭露机密计算（H100 CC）下后台 KV 迁移阻塞默认流与前台小传输的机理，通过分块传输与流解耦将 SGLang 吞吐从 78.5% 恢复至 99.7%、p99 从 101ms 降至 8ms（高价值机密计算推理候补）。
- [2612.20134](https://arxiv.org/abs/2612.20134) **ScaleShift: Shifting Block Scales to Accelerate Decode Attention on NVFP4 KV Caches**（首尔大学）：针对 Blackwell B200 上 NVFP4 KV Decode 反量化与 Softmax 瓶颈重构 MMA 块缩放计算并集成进 vLLM，Decode 算子提速 1.50 倍、端到端吞吐提升 1.15 倍（高价值算子候补）。
- [2612.21735](https://arxiv.org/abs/2612.21735) **Virtualizing Long-Context KV Caches with Multipole Far-Field Approximations: Zero-Sync GPU-LRU Offloading Beyond VRAM Limits**：MethodOff 基于多极远场近似与零同步 Triton GPU-LRU + 零拷贝 UVA，在单卡 RTX 5090 / H100 NVL 上支撑百万上下文并削减 KV 显存 3.5–11.7 倍（高价值推理候补）。
- [2612.20562](https://arxiv.org/abs/2612.20562) **Continuous Formal Verification of Control Planes in Reinforcement Learning Systems**（北航 & 无问芯穹 & 清华）：从声明式规范生成可执行控制面与 Lean 4 形式化模型，在 verl、slime、RLinf 中检出 103 个未报告 Bug，控制面开销低于 0.001%（高价值 RL 系统候补）。
- [2612.21412](https://arxiv.org/abs/2612.21412) **ST-DAG: Verified State-Transition DAG for Efficient Agentic Reinforcement Learning Rollouts**：将同源多路 Agentic RL Rollout 组织为经隔离校验的状态转移有向无环图以复用有状态工具执行，工具服务加速最高 3.958 倍（高价值 RL 候补）。
- [2612.20271](https://arxiv.org/abs/2612.20271) **Learning Libraries of Scheduling Heuristics with Verifiable Rewards**：RuleForge 用 Shapley 值奖励训练大模型自动编写并组合微秒级调度启发式规则库，在过载 LLM 推理调度与集群轨迹回放上击败八种生产调度策略（高价值调度候补）。
- [2612.20183](https://arxiv.org/abs/2612.20183) **Generating Representative Microservice Benchmarks with Palette**：Palette 从生产分布式链路追踪（如 Uber 轨迹）自动推断拓扑与延迟传播，编译生成可缩放至 14 容器的可运行微服务基准系统（高价值微服务评测候补）。
- [2612.20169](https://arxiv.org/abs/2612.20169) **Kustodian: Discovering Cloud Telemetry Semantics for Agentic Querying**：为云服务监控表提前挖掘并构建语义 Schema 知识图谱供运维 Agent 查询，将回答准确率从 27.5% 升至 82.8% 并降低数据库 CPU 负载 11.3 倍（高价值可观测性候补）。
- [2612.22465](https://arxiv.org/abs/2612.22465) **StreamPart: Fine-Grained and Dynamic Pipeline Partitioning for Multi-GPU Streaming Video Diffusion**：面向流式视频扩散模型提出考虑 VAE 开销与启动气泡的细粒度动态流水线切分，吞吐最高提升 2.9 倍、无卡顿启动时间降 72%–95%。
- [2612.20495](https://arxiv.org/abs/2612.20495) **What It Costs to Remember: The Energy of Cached Context in LLM Agents**：在双卡 H100 vLLM 上实测 16k–240k 缓存上下文的真实能耗，指出读取缓存仅占新读 0–3%，但每千 Token 缓存会给输出阶段恒定增加约 6 J 能耗。
- [2612.20491](https://arxiv.org/abs/2612.20491) **MORE-MoE: Memory-Optimized Route Expansion for Collaborative MoE Inference at the Edge**：通过角色感知混合量化与候选专家扩宽优化边缘协作 MoE 预测卸载，24GB 消费级 GPU 即可运行 Qwen3.6-35B-A3B 影子预测器并翻倍解码吞吐。
- [2612.19411](https://arxiv.org/abs/2612.19411) **Beyond the Reward Curve: Profiling and Predicting the Systems Cost of RL Post-Training**：基于 243 次 Qwen3 实验对比 PPO/GRPO/DAPO 与多种 Rollout 调度器的真实系统开销与跨尺寸代价建模，指出应预算“尝试生成 Token 量”而非仅看空闲率。
- [2612.21308](https://arxiv.org/abs/2612.21308) **LatentJoin: Subspace RoPE-Phase Repair and Spectral Anomaly Governance for Fork-Join KV Reuse in Autonomous Network Agent Systems**：直接在 MLA 压缩 512 维空间修复分叉-汇聚多智能体 KV 缓存并加入频谱守卫防 HijackKV 投毒。
- [2612.20425](https://arxiv.org/abs/2612.20425) **Clearline: Multi-Host Dynamic Vector Search on Non-Coherent CXL Memory**：利用 ANNS 对遍历中间态容错特性在无缓存一致性共享 CXL 2.0 内存上构建多机动态向量检索，吞吐超分片基线 4.1–8.0 倍。
- [2612.22735](https://arxiv.org/abs/2612.22735) **EmuSpMM: Emulating FP64 Sparse Matrix-Matrix Multiplication on AI-Centric Accelerators**：在 RTX 4090/5090 与昇腾 910B3 上利用 INT8 矩阵引擎仿真 FP64 SpMM，计算受限矩阵相比原生 FP64 加速 1.70–2.27 倍。
- [2612.20123](https://arxiv.org/abs/2612.20123) **An Ontology Extension for Reproducible Workflow Energy and Carbon Accounting**：扩展 VIVO 本体并集成 Kubernetes 与 Slurm 采集器，构建可复现的工作流能耗与碳足迹知识图谱。
- [2612.19040](https://arxiv.org/abs/2612.19040) **Carbon-Aware Multi-Tier Quality Adaptation in LLM Routing on Heterogeneous Data Centres**：基于 MILP 结合电网碳强度波动与异构硬件跨质量等级路由 LLM 请求，最多额外减排 25%。
- [2612.19471](https://arxiv.org/abs/2612.19471) **The Commitment Tail: Do In-Flight LLM Requests Need Rescue When an Edge Digital Twin Goes Stale?**：研究边缘 GPU 降速时已承诺在途解码请求迁移到云端救援的收益边界，基于 Azure LLM 轨迹验证数字孪生准入与重算机制。
- [2612.19087](https://arxiv.org/abs/2612.19087) **Tokenomics 1: The Arithmetic of Large Language Model Inference -- Roofline Limits, KV-Cache Economics, and What API Prices Reveal about Model Size**：从 Roofline 推导大模型推理成本、MoE 临界批大小及 KV 容量上限，并据此反推闭源 API 模型参数规模区间。
- [2612.20311](https://arxiv.org/abs/2612.20311) **ByzPy: A Scalable Multi-Backend Actor System for Byzantine-Robust Learning**：面向拜占庭容错分布式训练的异构多后端 Actor 系统，结合共享内存张量交换将鲁棒聚合最高加速 17.6 倍。
- [2612.22330](https://arxiv.org/abs/2612.22330) **Efficient Multi-modal Verification of Distributed Protocols**：结合动态验证、SMT 自动化与 Lean 交互式定理证明器构建分布式协议（含活性 liveness）多模态验证器。
- [2612.21036](https://arxiv.org/abs/2612.21036) **Dragstrip: Measuring GPU Optimization by Coding Agents as Pass Rates Approach Saturation**：发布 258 道 OpenMP 转 CUDA 基准评测编程 Agent 的真实 H100 端到端加速比覆盖率，揭示高通过率下高达两倍的性能差距。
- [2612.21630](https://arxiv.org/abs/2612.21630) **SWE-KERNEL-BENCH: A Live Benchmark for GPU Kernel Generation**：从 10 个生产仓库合并 PR 自动提取 160 道 CUDA/Triton 算子优化任务，评测发现最佳 Agent 正确率达 92% 但达标性能仅 58%。
- [2612.21127](https://arxiv.org/abs/2612.21127) **vkdispatch: Cross-Platform GPU Code Generation and Fused FFTs in Python**：通过追踪 Python 运行时生成可读 GLSL/CUDA/OpenCL 核函数并与 Vulkan 异步引擎结合，在 Apple 与 NVIDIA GPU 上实现融合 FFT。
- [2612.19065](https://arxiv.org/abs/2612.19065) **Minara Agent: A Finance-Native Runtime with Outcome-Gated Self-Improvement**：面向金融场景整合分层策略授权、易变性排序上下文前缀缓存与结果门控规则自改进的 Agent 运行时。
- [2612.19071](https://arxiv.org/abs/2612.19071) **Signed but Stale: Selective-Rollback Attacks on Benign Distributed Agent Teams**：针对多智能体中间转发层扣留新配置导致的“签名合法但状态过期”选择性回滚攻击，提出轻量新鲜度查询协议 FreshCheck。
- [2612.19717](https://arxiv.org/abs/2612.19717) **KeyTree: Efficient RL Post-Training for Interactive Robot World Models with Adaptive Prefix Trees**：将机器人世界模型 RL Rollout 组织为物理关键点分支的自适应前缀树并共享 KV Cache，单步更新提速 9.0 倍。
- [2612.19758](https://arxiv.org/abs/2612.19758) **LightWeave: A Unified Physics-to-Workload Infrastructure for Photonics-Empowered AI Systems at Scale**：跨物理器件到 1,024 封装规模分布式 AI 推理（MoE/Dense）的光电混合系统建模与协同分析基础设施。
- [2612.20552](https://arxiv.org/abs/2612.20552) **Stage-Wise Deterministic Inference for Vision-Language-Action Models**：通过为视觉、语言和动作阶段分别设定固定批次宽度来消除批大小变化引发的浮点累加非确定性，确保 VLA 推理逐字节一致。
- [2612.20654](https://arxiv.org/abs/2612.20654) **ProSwiftSNNI: Memory-Aware Scheduling for Distributed Secure Neural Network Inference under Network Constraints**：针对分布式函数秘密共享（FSS）安全神经网络推理，统筹密码资产预生成、跨节点交付与在线推理的内存感知调度器。
- [2612.22080](https://arxiv.org/abs/2612.22080) **Scaling Electronic Structure Prediction via Chemistry-Aware Graph Parallelism**：提出化学感知图并行 ChemP 均衡跨 GPU 异构度数计算负载，将 14.5B DFT Fock 矩阵模型训练时间缩短 60.1%。
- [2612.19045](https://arxiv.org/abs/2612.19045) **SLA-Aware Cloud Integration in Software-Defined Vehicle E/E Architectures**：面向软件定义汽车车云协同架构，基于实测尾部网络延迟设计强制请求截止期与本地兜底的 Cloud Adapter。
- [2612.19375](https://arxiv.org/abs/2612.19375) **WAFFLE: Expressive Loop Control for Distributed Visual Dataflows**：在 Apache Texera 中实现支持跨机变量分发与流水线/物化执行的分布式可视化数据流循环控制原语。
- [2612.19561](https://arxiv.org/abs/2612.19561) **Share the Indicators, Not the Victim: Revocably Anonymous CTI Sharing with DACTIE**：结合 GossipSub、MLS 与门限群签名实现支持可撤销匿名的去中心化网络威胁情报共享网络。
- [2612.19843](https://arxiv.org/abs/2612.19843) **Compact Buffers for Population Protocols: Phase Clocks, Ranking, Leader Election, and More**：利用每智能体 $O(\log\log n)$ 状态的紧凑缓冲区构建自稳定选主与相位时钟协议并证明紧下界。
- [2612.20158](https://arxiv.org/abs/2612.20158) **Arc-Sensitive Gossiping in Directed Radio Networks**：在无碰撞检测的有向无线网络中给出边敏感确定性 Gossip 协议及其轮数上界。
- [2612.20743](https://arxiv.org/abs/2612.20743) **A Nearly Logarithmic Lower Bound for Triangle Detection in CONGEST**：证明 CONGEST 分布式模型下三角形检测需要 $\Omega(\log n/\log\log n)$ 轮，指数级改进原有下界。
- [2612.21181](https://arxiv.org/abs/2612.21181) **A Lower Bound for Distributed Vertex Coloring**：给出分布式 $(\Delta+1)$-顶点着色自 Linial/Naor 以来首个非平凡轮数下界。
- [2612.21141](https://arxiv.org/abs/2612.21141) **Distributed Color Reduction Beyond Iterated One-Round Algorithms**：刻画 LOCAL 模型中两轮 $(2\Delta+1)$-to-$(\Delta+1)$ 颜色归约的精确可行与不可行度阈值。
- [2612.21384](https://arxiv.org/abs/2612.21384) **PDCC: Deterministic Concurrency Control Without Prior Knowledge of Transaction Read-Write Sets**：无需预知读写集的确定性并发控制协议，在 ChainMaker 中相比 Aria 提升吞吐最高 14.4 倍。
- [2612.21773](https://arxiv.org/abs/2612.21773) **Stochastic Threshold Clocks: Quorum Quantiles and Critical Retry Timeouts**：建立 BFT 共识中 Quorum 形成时间分位数与拥塞重试临界超时边界的随机阈值时钟模型。
- [2612.22123](https://arxiv.org/abs/2612.22123) **Pass the Torch: Committee Handoff for Fast-HotStuff (Extended Version)**：为链式 BFT 协议 Fast-HotStuff 设计无需共享成员或先终结选委区块的无额外轮次委员会交接协议 Torch。
- [2612.22346](https://arxiv.org/abs/2612.22346) **Formal Modeling and Verification of BEEFY, a Protocol for Supporting Light Clients**：使用 TLA+ 与 TLAPS 对 Polkadot 轻客户端证明协议 BEEFY 进行形式化建模与安全性/活性机检证明。
- [2612.22078](https://arxiv.org/abs/2612.22078) **How Local Proposal Policies Affect Block Admission, Throughput, and Replica Agreement in a Simulated Ledger**：分析分布式账本中强化学习本地提议策略在提高出块准入率的同时如何降低单块交易吞吐并加剧分叉不一致。
- [2612.20458](https://arxiv.org/abs/2612.20458) **Who Selects? Covert Policy Steering through Rollout Selection in Decentralized GRPO**：揭示去中心化 GRPO 中恶意工作节点仅通过挑选提交合法 Rollout 子集即可隐蔽操控模型写作偏好的攻击及防御。
- [2612.21114](https://arxiv.org/abs/2612.21114) **Auditable QoS Adaptation for IoT Publish/Subscribe**：在 DDS 发布/订阅协议中嵌入策略指纹与每样本处理审计，零误报检测策略不一致与执行违规。
- [2612.22477](https://arxiv.org/abs/2612.22477) **Attribute-Based Zero Trust Authorization With Per-Message Policies for MQTT-Based Aircraft Cabin IoT**：面向航空客舱 MQTT 物联网提出免改 Broker 的每消息策略零信任 ABAC 授权方案。
- [2612.21385](https://arxiv.org/abs/2612.21385) **Semantic Feature Transferability for Federated Intrusion Detection in Heterogeneous IoMT Environments**：通过 SHAP 排名一致性与特征相关图相似度筛选跨异构医疗物联网域可迁移的联邦入侵检测特征。
- [2612.21835](https://arxiv.org/abs/2612.21835) **ADE: A Validation-Free Method for Evaluating Generalizability in Vertical Federated Learning**：提出基于嵌入对齐度、类间散度与均匀度的免验证集纵向联邦学习泛化评估指标 ADE。
- [2612.21166](https://arxiv.org/abs/2612.21166) **MAGIA: An Open-Source Mesh-of-Tiles Platform for Edge Physical AI**：开源面向边缘具身智能的异构 RISC-V 向量/张量片上网络（NoC）Mesh-of-Tiles 架构探索平台及 `mgc` DSL。
- [2612.22502](https://arxiv.org/abs/2612.22502) **AMISim: A Circuit-to-System Modeling Framework for Precise and Scalable Analog Matrix Inversion Architectures**：融合电路非理想性与系统级延时能耗的模拟矩阵求逆（INV）全栈建模框架。
- [2612.20673](https://arxiv.org/abs/2612.20673) **Scalable Environment for Parallel Population-Based Optimization**：结合 CPU 多线程/分布式进程与 GPU 异步块的混合并行种群单目标优化编程环境。
- [2612.19757](https://arxiv.org/abs/2612.19757) **Combining multiple and maximal firing strategies to speed-up simulation of place-transition nets in computing and AI**：提出线性时间增量式 Sleptsov-Salwicki 变迁网仿真算法并结合 OpenMP/CUDA 加速。
- [2612.22825](https://arxiv.org/abs/2612.22825) **The FIFO Queue Is in Common2**：构造仅用寄存器和 test-and-set 位实现最优 $O(n)$ 步长无等待可线性化 FIFO 队列，正面解决 1993 年以来的并发理论公开问题。
- [2612.21520](https://arxiv.org/abs/2612.21520) **When Stable Explanations Disagree: Disentangling Within-Model an Cross-Model Shap Feature Ranking Stability in Tabular Classification**：实证剖析表格分类任务中单个模型内 SHAP 排名的稳定性并不蕴含跨模型解释一致性。

#### cs.OS（Operating Systems）
- [2612.22935](https://arxiv.org/abs/2612.22935) **BigRabbit: Concurrent Local MoE Serving with Dynamic Right-Sized Batching**（马里兰大学 & UCLA）：基于 CUDA 虚拟内存池在专家缓存与请求状态间零拷贝弹性腾挪显存，配合双参数专家缺失模型与在线学习动态锁住最优批大小，开源实现较 Strata 提升本地 MoE 吞吐 1.75 倍（高价值 MoE 推理/显存管理候补）。
- [2612.20556](https://arxiv.org/abs/2612.20556) **vHarness: Formally Verifying AI Agent Harnesses via a Microkernel Architecture**（上海交大 IPADS & 华为 Fields Lab）：将 Agent Harness 拆分为非验证宿主 I/O 服务与 Verus 形式化验证微内核，约 1ms 开销即可防住 52.0% 历史异步安全 Bug（高价值 OS/形式化验证候补）。
- [2612.20507](https://arxiv.org/abs/2612.20507) **LoopServe: Efficient Serving of Looped Language Models at Loop-Step Granularity**（KAIST）：在 Token 层之下引入步粒度（Step Layer）调度与声明式 LoopSpec，解决循环大模型动态深度批处理气泡，吞吐超固定深度 vLLM 1.69 倍、超 loop-sglang 2.0 倍（高价值推理系统候补）。
- [2612.20049](https://arxiv.org/abs/2612.20049) **Marlin: Adaptive Sampling for Systems Optimization**：提出应对系统性能评测高噪声与机器异质性的自适应重采样与进化搜索策略 FINCH，在 5 个开源生产系统上取得 1.9–5.8 倍性能改进（高价值系统优化候补）。
- [2612.21299](https://arxiv.org/abs/2612.21299) **Compact Models for One-Second Forecasts of Linux Writeback Dynamics**：在 ext4 本地 SSD 上评测轻量 GRU/SSM 模型提前 1 秒预测 Linux 内核脏页回写动态，95 分位推理耗时低于 1.75 ms。
- [2612.20815](https://arxiv.org/abs/2612.20815) **PATRONUS: Decoupling RISC-V Confidential VMs from the Hypervisor via Secure Domain Resource Management**：通过域切换表与隔离中断控制器将 RISC-V 机密虚机（CVM）运行时资源管理从不可信 Hypervisor 解耦，开销约 8% 且阻断十类攻击原语。
- [2612.20312](https://arxiv.org/abs/2612.20312) **PPE: Pragmatic proofs of execution integrity**：利用现有云平台 vTPM 与 OS 安全机制在可信云假设下生成低开销整机计算执行完整性证明。

#### cs.PF（Performance）
- [2612.20837](https://arxiv.org/abs/2612.20837) **EcoCodes: Phase-Aware, Per-Process Energy and Carbon Measurement for Machine Learning Workloads**：开源跨平台逐进程及子进程能耗与碳排放剖析工具，提供 PyTorch/vLLM 等 SDK 阶段回调（Prefill/Decode）与 Prometheus 导出器（高价值可观测性候补）。
- [2612.19911](https://arxiv.org/abs/2612.19911) **CG-DIS: Confidence-Gated Dynamic Inference for Energy-Efficient Large Language Models on Consumer Laptops**：在笔记本 RTX 5060 上用小模型先行回答并按置信度门控升级到大模型，结合热/电量滞后控制器省电 40.8%、提速 45%。
- [2612.21880](https://arxiv.org/abs/2612.21880) **Improving Global SIMD Packing for Static Kernels with Irregular Memory Accesses**：在 MLIR 中扩展全局 SLP 向量化打包框架 Autovesk+idiom，相比 LLVM SLP 向量化器取得 1.08–1.14 倍加速。

#### cs/new 关键词补充（非 cs.DC/OS/PF 主类）
- [2612.21567](https://arxiv.org/abs/2612.21567) **ConServe: Decoupled Prefill-Decode Power Management as Load-Adaptive Orchestrator for High Throughput LLM Serving**（cs.AI）：针对 PD 分离架构下访存受限的 Decode 实例持续满功耗空烧问题，结合保形预测与 MPC 动态调节 Decode 功耗，系统能耗降低 22% 且 SLO 提升 27%（高价值 PD 编排候补）。
- [2612.20194](https://arxiv.org/abs/2612.20194) **CARL: Flow-Progress-Aware Coordinated Congestion Control for Cross-Datacenter RDMA**（cs.NI）：面向跨数据中心广域 RDMA 提出流进度感知与共享信用准入拥塞控制，短流 P99 完成时间较 DCQCN 降 38.7%–70.8%（高价值 RDMA 网络候补）。
- [2612.19598](https://arxiv.org/abs/2612.19598) **Dédale: Exploring Spatiotemporal DVFS for Concurrent Workloads on Power-Limited GPUs**（cs.AR）：事件驱动 GPU 时空 DVFS 仿真器，揭示按 GPC 粒度独立调频调压可在不拖慢关键路径前提下为多租户推理与 Chunked Prefill 节省 9.8%–17.6% 能耗（高价值 GPU 功耗管理候补）。
- [2612.20499](https://arxiv.org/abs/2612.20499) **Remote Procedure Call Accelerator Scheduling for Hyperscale Workloads**（cs.AR）：发布代表 Google 流量的 HyperRPCBench，并提出 CPU 与硬件 RPC 加速器间的工作窃取调度策略，大数据载荷 P99 延迟改善超 5 倍（高价值 RPC 调度候补）。
- [2612.22714](https://arxiv.org/abs/2612.22714) **DEFECT: Query-Calibrated Mixed-Precision KV Cache Compression for Long-Context LLM Serving**（cs.CL）：以 RoPE 坐标对为单元做查询能量校准的混合精度 KV 压缩与融合 Triton 解码内核，在 2.13 BPE 下压缩显存 7.33 倍、A800 大批次提速 1.59 倍（高价值 KV 压缩候补）。
- [2612.19709](https://arxiv.org/abs/2612.19709) **Your KV Cache Quantizer Forgot to Subtract the Mean: Pre-RoPE Offset Removal with PRO-KV**（cs.LG）：发现全层 KV 量化崩溃源于 Token 共享的大均值偏移，提出免训练的 RoPE 前置减均值方案挽救 vLLM TurboQuant 与 llama.cpp q4_0 精度（高价值推理量化候补）。
- [2612.22237](https://arxiv.org/abs/2612.22237) **VitaKernels: Unlocking Hidden Speedups in Scientific AI via Agentic GPU Kernel Optimization**（cs.CE）：推出覆盖 54 个生命科学 AI 模型的双层 GPU 算子优化基准（H100 上超越 torch.compile 中位 4.42 倍）。
- [2612.20437](https://arxiv.org/abs/2612.20437) **InfraMaint: Can Coding Agents Maintain Low-Resource AI Infrastructure?**（cs.AI）：发布覆盖昇腾 NPU 生态 9 个仓库 4 层软件栈的 157 道仓储级维护基准，实测当前 Agent 解决率仅 29.0%–34.4%（高价值 NPU 生态候补）。
- [2612.22348](https://arxiv.org/abs/2612.22348) **ALCHEMY: Modular Auto-Parallel GPU Compilation for Lattice-Based Cryptography**（cs.PL）：基于 MLIR 构建后量子格密码自动并行 GPU 编译器，Kyber 与 Dilithium 性能超越 NVIDIA cuPQC。
- [2612.22383](https://arxiv.org/abs/2612.22383) **MOCHA: Modeling and Optimization of Carbon for Hybrid-Bonded LLM Accelerators**（cs.AR）：面向混合键合 3D 芯粒 LLM 加速器的全生命周期碳足迹（制造成本+Prefill/Decode 运行功耗）建模框架。
- [2612.21286](https://arxiv.org/abs/2612.21286) **CC-GS: Low-Memory 3D Gaussian Splatting Training via CPU-GPU Block-Wise Context Compositing**（cs.CV）：通过 CPU-GPU 异步流水与分块上下文合成，将 3DGS 训练显存峰值压到 2GB 以下。
- [2612.19665](https://arxiv.org/abs/2612.19665) **Delay-Aware Online Distillation Scheduling for Continual Adaptation of Edge LLMs**（cs.LG）：针对云边协作 LLM 在线蒸馏中的延迟过期与遗忘问题，导出闭式最优蒸馏步长与预算调度器。
- [2612.19823](https://arxiv.org/abs/2612.19823) **Approximation Algorithms for Scheduling Task Graphs on CPU/GPU Platforms: Sharper Bounds for Sequential Tasks and First Bounds for Moldable Tasks**（cs.DS）：改进混合 CPU/GPU 平台上带依赖任务图（含可塑 CPU 任务）最小完工时间的近似比理论界。
- [2612.22435](https://arxiv.org/abs/2612.22435) **Approximating Fair Repetitive Scheduling on Heterogeneous Machines**（cs.DS）：研究多周期异构并行机上最小化智能体加权总完成时间最大值的公平重复调度近似算法。
- [2612.19903](https://arxiv.org/abs/2612.19903) **NaCo: Visual Context Compression for Native MLLMs via Atomic Cluster--Singleton Coverage**（cs.CV）：面向原生多模态大模型的原子簇-孤点视觉上下文压缩。
- [2612.20549](https://arxiv.org/abs/2612.20549) **ClusterEncoder: Structured Latent Representation Learning for Memory-Centric and Compute-in-Memory AI Architectures**（nlin.PS）：面向存算一体与内存中心架构的原型聚类隐表征学习与硬件存储开销分析。
- [2612.20707](https://arxiv.org/abs/2612.20707) **REDS: Renewable Energy-Aware Distributed Scheduling with Battery Safety in LEO Networks**（cs.NI）：万星级低轨卫星星座上保障电池放电深度安全的多智能体强化学习分布式调度。
- [2612.21017](https://arxiv.org/abs/2612.21017) **Radiation-Aware Green Satellite Edge Computing via Perturbed Lyapunov Control and Analytical Checkpointing**（cs.NI）：结合轨道辐射区软错误率与解析检查点间隔优化的低轨卫星边缘计算控制器。
- [2612.21982](https://arxiv.org/abs/2612.21982) **GPUScope: High-Frequency GPU Side Channels in the Browser via Command Queue Contention**（cs.CR）：利用浏览器标准 JS API 探测共享 GPU 命令队列争用实现高达 39.1 kHz 侧信道网站与视频指纹攻击。
- [2612.20884](https://arxiv.org/abs/2612.20884) **When Controls Collide: Conflict-Aware Timestep Scheduling for Multi-Condition Text-to-Image Generation**（cs.CV）：免训练优化多条件文生图去噪时间步各控制分支权重以消除结构冲突。
- [2612.22140](https://arxiv.org/abs/2612.22140) **GPU-Accelerated Differentiable Wake Modeling and Reinforcement Learning-Guided Multi-Objective Layout Optimization for Floating Offshore Wind Farms**（cs.LG）：基于 GPU 加速可微尾流求解器 WakeX 与混合优化器的海上风电布局优化。
- [2612.21450](https://arxiv.org/abs/2612.21450) **Constellations of Clusters: Coupling Random Walks for Multi-Query Monte Carlo PDE Solvers**（cs.GR）：通过聚类耦合随机游走降低多查询蒙特卡洛 PDE 求解计算量与方差。
- [2612.19111](https://arxiv.org/abs/2612.19111) **GACHA: Adaptive Randomized Neighborhood Search for Clustering Noisy DNA Storage Reads**（q-bio.GN）：面向含噪 DNA 存储测序读段的 GPU 并行自适应随机近邻聚类算法。
- [2612.19174](https://arxiv.org/abs/2612.19174) **Checkpoint-selection strategies can strongly impact generalization and hyperparameter selection in molecular machine learning**（cs.LG）：分析十万余条分子机器学习训练轨迹揭示检查点选择策略对泛化性的影响。
- [2612.19978](https://arxiv.org/abs/2612.19978) **A Novel Node-based Modulo-K Clustering Tree for Automatic Traffic Incident Classification**（cs.LG）：用于交通异常事件分类的节点取模 K 聚类树异常检测方法。
- [2612.20030](https://arxiv.org/abs/2612.20030) **Sharp bounds for cluster robustness of randomized small-block Lanczos methods**（math.NA）：证明紧致聚集特征值下小块随机 Lanczos 方法子空间收敛的紧致概率界。
- [2612.20409](https://arxiv.org/abs/2612.20409) **Harnessing VLM for Enhanced Face Clustering on Connection Discovery**（cs.CV）：评估 Qwen3VL 等视觉大模型识别并修复社交照片人脸聚类错误聚簇的能力。
- [2612.20872](https://arxiv.org/abs/2612.20872) **Topology-Guided Soft Assignment to Perturbed ETF Reference Vectors for Multi-View Clustering**（cs.CV）：基于局部结构一致性的多视角聚类拓扑引导软分配框架 TSA-MVC。
- [2612.21832](https://arxiv.org/abs/2612.21832) **Learning Sample-Specific View Reliability for Multi-View Clustering under View Imbalance**（cs.LG）：通过视角间可验证性与视角内特异性估计样本级视角可靠度的深度聚类框架。
- [2612.22471](https://arxiv.org/abs/2612.22471) **Opposites Attract: Deep Graph Anticlustering for Fair Student Group Formation**（cs.LG）：面向高校分组教学公平性与技能多样性的深度图反聚类算法。
- [2612.22585](https://arxiv.org/abs/2612.22585) **Optimal and Suboptimal Scheduling of the Dual Resource Job Shop Problem with Multi-Skilled Workforce**（eess.SY）：对比 MILP、Z3、OR-Tools CP-SAT 与遗传算法求解多技能工人双资源柔性作业车间调度。
- [2612.21111](https://arxiv.org/abs/2612.21111) **Clustering in Hybrid Self-Attention Dynamics with Recurrent Memory**（stat.ML）：分析引入循环记忆规则如何改变 Transformer 混合自注意力动力系统的Token聚簇平衡态。
- [2612.22799](https://arxiv.org/abs/2612.22799) **Synthetic Outcome-Augmented Recursive Learning as a Checkpoint Ensemble: Optimal Weight Selection and Oracle Prediction**（stat.ML）：证明自合成数据递归训练等价于历史训练路径检查点的隐式集成并提出最优权重选择。

---

### 今日趋势小结

1. **Agent 沙箱底座的“内存墙与存储墙”同时开打硬仗**：过去一年大家集中在加速 Agent 容器冷启动，而今天可以看到战场正迅速向“高并发驻留密度 + 毫秒级状态分叉 + 跨机无缝漂移”纵深推进。**Shale**（美团/清华）直接在 KVM/Hypervisor 边界统一内存与多层容器镜像 DAX CoW；**Mooring** 与 **WAYFARER**（KAIST/SK 海力士）借助真实 CXL 内存池彻底打破单机 DRAM 绑架，把等工具的沙箱和热函数直接丢进跨机共享内存池；**Eidolon**（上交/上海 AI Lab）则用 `dfork` 把桌面写时复制分叉引入 OS Agent 投机执行，而 **SBX** 补齐了无特权 Linux 进程沙箱对抗 TOCTOU 内核竞争的安全最后一公里。
2. **GPU 共享与推理引擎全面进入“亚毫秒级确定性控制与生命周期协同”深水区**：单靠粗粒度切卡和盲目 LRU 已经接不住混合负载与长程 Agent 流量。**LegoMPS** 通过解耦宿主上下文与执行器上下文，首次实现不重启不崩溃的秒级 SM 弹性混部；**Interlace** 与 **QwenKeep** 揭示了同一个底层规律——传统缓存置换不知道上层工作流究竟是“死了”还是“在等工具”，由编排面显式传递生命周期与工作集阈值即可成倍拉高有效吞吐；**KVStripe** 与 **Coda** 则分别在 CUDA Graph 区间均衡和“自投机+合并 DMA 无损卸载”上把推理引擎的硬件效率再推一步。
3. **Coding Agent 反噬共享基础设施：集群控制面需要“防 Agent 洪峰”与“主动协商”**：**AgentTax** 基于 26 天生产集群 eBPF 追踪给出了一记清醒的警示——当 Coding Agent 消费了 41% 的 GPU 时长时，它同时以人类 18 倍的频率轮询调度器、41 倍的频率猛扫共享存储，而 **Slurmtainer**、**vHarness** 与 **IterSim** 也都在围绕“如何给自主写代码、提任务的 Agent 套上可信沙箱笼子、形式化验证异步安全并提供低成本性能反馈”快速收敛。未来的 K8s/Slurm 调度器不再只是被动执行 YAML，而是需要学会直接跟用户的 Agent 进行资源配额协商与错误自愈引导。
