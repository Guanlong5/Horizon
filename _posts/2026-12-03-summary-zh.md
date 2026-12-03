---
layout: default
title: "Horizon Summary: 2026-12-03 (ZH)"
date: 2026-12-03
lang: zh
---

> 从 36 条内容中筛选出 12 条重要资讯。

---

**科技新闻**
1. [OpenSSH 后量子密码学文档：SSH 迁移参考](#item-tech-news-1) ⭐️ 8.0/10
2. [WireGuard 邮件列表提及后量子与 v2 方向](#item-tech-news-2) ⭐️ 7.0/10
3. [NSA 后量子密码顾问：迁移时间表与工程现实](#item-tech-news-3) ⭐️ 7.0/10
4. [Amber Eye：逼近顶尖水平的《杀戮尖塔》AI 引擎](#item-tech-news-4) ⭐️ 7.0/10
5. [Dwarkesh 呼吁 Anthropic 与 OpenAI 公开内部模型](#item-tech-news-5) ⭐️ 7.0/10
6. [微软：11 月 Outlook 中断或致近 5 亿美元损失](#item-tech-news-6) ⭐️ 7.0/10
7. [中科院空天院完成 1 Tbps 激光通信下行实验](#item-tech-news-7) ⭐️ 7.0/10
8. [小米发布 Xiaomi-Robotics-U1 多视角生成编辑模型](#item-tech-news-8) ⭐️ 7.0/10
9. [OpenAI 模型可经 AWS AI Factories 在客户数据中心运行](#item-tech-news-9) ⭐️ 7.0/10

**财经新闻**
1. [中国计划限制大型人形机器人及相关技术出口](#item-finance-news-1) ⭐️ 8.0/10
2. [路透：腾讯拟将至多一半英伟达芯片采购预算转向国产芯片](#item-finance-news-2) ⭐️ 8.0/10
3. [智库估计：美国 2026 年人口或现 1790 年以来首次年度下降](#item-finance-news-3) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [OpenSSH 后量子密码学文档：SSH 迁移参考](https://www.openssh.org/pq.html) ⭐️ 8.0/10

OpenSSH 官网提供了一份后量子密码学文档，供需要为 SSH 规划抗量子算法迁移的运维者和开发者参考。这不是新版本发布公告；当前条目未包含可核验的算法清单、最低版本要求或默认启用状态，实际可用性取决于具体的 OpenSSH 版本和部署环境。

hackernews · pmontra · 12月2日 19:42 · [社区讨论](https://news.ycombinator.com/item?id=50734745)

**「背景」** OpenSSH 10.4（2026 年 7 月）曾以实验性、默认关闭的复合签名方案引入 mldsa44-ed25519；10.6（2026 年 10 月 6 日）将其定为标准化的 ssh-mldsa44-ed25519，并去掉了实验名称中的 @openssh.com 后缀。因此，用 10.4 或 10.5 生成的密钥需要重新生成，而服务端也只有运行 10.6 或更新版本时才支持该密钥类型。

**「影响」** 计划启用后量子 SSH 密钥的团队，应先确认目标客户端和服务端支持的 OpenSSH 版本与密钥类型，并进行实际连接测试；仅客户端能生成密钥，并不代表对端可用。

**「社区讨论」** 有评论者报告，macOS 27 自带的 OpenSSH 10.5p1 能生成 mldsa44-ed25519 密钥，但连接运行 OpenSSH 10.6 的服务器时失败；他在本地升级到 10.6 并重新生成密钥后恢复正常，因此怀疑问题源于版本差异，并希望 Apple 更新。另一位评论者称，Tinyssh 未实现 Kyber/Dilithium，只支持 DJB 系列算法；其使用的 Reflections 和 Rocket Bluezone 终端也不支持 NTRU Prime，这说明旧环境迁移还受终端软件限制。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.ssdnodes.com/learn/post-quantum-ssh-what-changed">Post - Quantum SSH: What Changed on Ubuntu · SSD Nodes</a></li>
<li><a href="https://termique.app/blog/ssh-keygen-best-practices-2026/">ssh-keygen Best Practices for 2026: Keys , Rounds, FIDO</a></li>
<li><a href="https://tools.ch-j.eu/docs/i18n/en/openssh-10-6-upgrade.md">OpenSSH 10 . 6 for post - quantum SSH keys · CH-J Tools</a></li>

</ul>
</details>

**标签**: `#OpenSSH`, `#post-quantum cryptography`, `#SSH`, `#security`, `#compatibility`

---

<a id="item-tech-news-2"></a>
### [WireGuard 邮件列表提及后量子与 v2 方向](https://lists.zx2c4.com/pipermail/wireguard/2026-December/009817.html) ⭐️ 7.0/10

WireGuard 邮件列表上的一则帖子提到后量子 WireGuard 和“WireGuard v2”，但现有材料没有给出协议细节、版本号、发布时间或可用实现。对部署 WireGuard 的运维和开发者而言，目前只能确认这些方向被讨论，尚不足以据此安排升级或兼容性测试。

hackernews · cpach · 12月2日 21:26 · [社区讨论](https://news.ycombinator.com/item?id=50736464)

**「背景」** WireGuard 是一种免费开源的加密 VPN 协议，其设计目标是比 IPsec 和 OpenVPN 更轻量、性能更好。因此，“后量子 WireGuard”这一方向所涉及的，主要是如何让协议的密钥交换和握手环节能够抵御未来量子计算机的攻击；不过，本次邮件列表帖子没有给出具体算法、版本号或时间表，相关讨论仍停留在方向性层面。

**「当下可做的选择」** 在 WireGuard v2 的具体方案和时间表尚未公布前，希望现在就获得抗量子保护的运维者只能采用补充手段：启用 WireGuard 自带的预共享密钥，或使用 Rosenpass 这类基于预共享密钥、在 WireGuard 之上叠加 Classic McEliece 与 Kyber 的工具。这意味着需要额外生成、分发和轮换密钥，而不能只等协议升级。

**「社区讨论」** 评论中，有用户表示自己在 WireGuard 服务上启用预共享密钥，以此增强对公网开放端口的信心；另一名用户称尚未迁移 TLS，但计划采用 X25519MLKEM768，并对 PQC 算法的成熟度持保留态度。还有多条评论感谢 Jason 的持续工作并称赞 WireGuard 的配置体验，但这些属于个人看法，不构成对路线图或安全性的独立验证。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/WireGuard">WireGuard - Wikipedia</a></li>
<li><a href="https://rosenpass.eu/">Build post - quantum -secure VPNs with WireGuard !</a></li>

</ul>
</details>

**标签**: `#WireGuard`, `#post-quantum cryptography`, `#VPN`, `#network security`, `#open source`

---

<a id="item-tech-news-3"></a>
### [NSA 后量子密码顾问：迁移时间表与工程现实](https://words.filippo.io/nsa-advisory/) ⭐️ 7.0/10

这篇分析文章解读 NSA 密码顾问文件对后量子迁移的实际含义，重点不是发布新算法，而是合规时间表与现有 TLS/SSH 部署之间的落差。评论中引述的条款称，RSA 仅暂时允许且密钥至少 3072 位；2027 年起新的 NSS 产品不应内置依赖非抗量子原语的可信根，2030 年底所有可用设备应完全支持抗量子算法。评论者还指出，TLS 可用 X25519MLKEM768 做密钥交换，但 Let’s Encrypt 尚未提供后量子认证，SSH 侧也缺少支持 ML-DSA 或混合方案的商品化硬件密钥。这些时间点和限制来自评论者对顾问文件的转述，具体措辞应以原文为准。

hackernews · jvdheyden · 12月2日 19:24 · [社区讨论](https://news.ycombinator.com/item?id=50734452)

**「背景」** NSA 新发布的网络安全咨询要求国家安全系统（NSS）的所有者、运营者和供应商立即加速向抗量子密码（PQC）迁移，并警告拖延会扩大敏感信息暴露并推高改造成本。该咨询还给出迁移初期的具体基线，例如更新基础设施时根证书应使用 RSA 3K 或 P-384，并提醒 TLS 1.3 与 TLS 1.2 的算法选择机制不同。Filippo 的文章即围绕这份咨询对实际迁移路径的含义展开分析。

**「近期可做的迁移动作」** 面向互联网的服务可以先在 TLS 中启用 X25519MLKEM768 混合密钥交换；主要浏览器和操作系统已在客户端支持，服务端启用可降低“先记录、后解密”的风险。但这只覆盖密钥交换，不覆盖证书认证：Let&\#x27;s Encrypt 仍在推进 Merkle Tree 证书方案，而 ML-DSA-44 签名约 2420 字节、公钥约 1312 字节，远大于 ECDSA-P256 的约 64 字节，部署时需预留更大的证书和握手体积。

**「社区讨论」** 评论区的分歧在于这是否构成实质变化：BoppreH 指出经典算法清单自 2016 年 CNSSP 15 以来基本一致，认为文章可能过度解读；adrian\_b 则强调 2027 年和 2030 年的新约束仍然具体。ramblurr 从运维角度表示，后量子 TLS 认证和 SSH 硬件密钥支持尚未到位，当前可操作空间有限，这一经验判断不等同于顾问文件本身的结论。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://media.defense.gov/2026/Dec/01/2004039413/-1/-1/0/CSA_Immediate_Actions_Push_Toward_PQC.PDF">Immediate Actions to Push Toward Post - Quantum</a></li>
<li><a href="https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/">NSA Advises Immediate Transition to Post - Quantum Cryptography to...</a></li>
<li><a href="https://postquantum.com/security-pqc/lets-encrypt-merkle-tree-mtc-post-quantum/">Let &#x27; s Encrypt Commits to Merkle Tree Certificates</a></li>
<li><a href="https://forklog.com/en/what-are-post-quantum-certificates/">What are post - quantum certificates? | ForkLog</a></li>
<li><a href="https://www.techtimes.com/articles/317788/20260604/post-quantum-tls-certificates-lets-encrypt-plans-merkle-tree-rollout-that-shrinks-handshakes.htm">Post - Quantum TLS Certificates: Let &#x27; s Encrypt Plans Merkle Tree...</a></li>

</ul>
</details>

**标签**: `#post-quantum cryptography`, `#NSA advisory`, `#TLS`, `#SSH`, `#cryptography policy`

---

<a id="item-tech-news-4"></a>
### [Amber Eye：逼近顶尖水平的《杀戮尖塔》AI 引擎](https://8e9f.github.io/amber_eye/) ⭐️ 7.0/10

一个名为 Amber Eye 的《杀戮尖塔》AI 引擎上线了项目页面，其作者称它的对局水平已接近顶尖玩家。页面说明该模型学习的是“理想尖塔”（ideal Spire），即把随机结果当作真正随机抽取，而不是来自带种子的 RNG。由于目前没有源码、基准分数或第三方复现结果，这一“接近顶尖”的判断仍属项目方自述，无法用现有材料核实。社区讨论则提供了具体观察：模型把 Searing Blow 列为最差卡牌，而人类打法往往会围绕反复升级这张卡来规划路线。

hackernews · gcmeplz · 12月2日 18:38 · [社区讨论](https://news.ycombinator.com/item?id=50733552)

**「背景」** 《Slay the Spire》是一款围绕卡组构筑与路线规划的单人 Roguelike，玩家需要在随机抽牌、敌人行动和整局资源之间做长程取舍。其随机性通常来自带种子的 RNG；有评论指出，Amber Eye 追求的是按真正随机结果学习的“理想版 Spire”，而不是针对固定种子做逆向优化。

**「复现与扩展的算力门槛」** 对试图复现或扩展 Amber Eye 的开发者而言，需要为搜索预留更高算力预算：项目页面指出，游戏大约每 2–3 个决策就有随机判定，这会引入采样噪声并增加向前看的计算量。

**「社区讨论」** 一位评论者说，自己多年前用 SAC、PPO 及改动版本做过类似尝试，机器人只能稳定打过第一幕 Boss，并认为瓶颈在于对局数量和数据量不足。另有评论者追问“理想尖塔”与真实游戏的随机机制究竟有何差别，怀疑实体卡牌游戏常用洗牌等方式给随机性“加料”；还有人表示，据其理解，该引擎的主要优势在宏观策略，强到足以弥补微观操作的弱点。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://8e9f.github.io/amber_eye/">Amber Eye: a Slay the Spire engine approaching top-level play | 8e9f</a></li>

</ul>
</details>

**标签**: `#game AI`, `#Slay the Spire`, `#AI agents`, `#game engine`, `#Hacker News`

---

<a id="item-tech-news-5"></a>
### [Dwarkesh 呼吁 Anthropic 与 OpenAI 公开内部模型](https://www.dwarkesh.com/p/no-internal-external-gap) ⭐️ 7.0/10

Dwarkesh 发表文章主张，Anthropic 和 OpenAI 应把目前不对外公开的内部前沿模型向公众发布，而不是只让外部用户使用对外版本。文章把两家实验室内部模型与对外模型之间的差距，视为模型构建者与社会之间权力不对称的来源，并围绕透明度、安全和权力集中展开论证。这是一项发布策略主张，并非已经发生的模型发布；材料中没有两家公司回应的信息。

hackernews · jekude · 12月2日 20:28 · [社区讨论](https://news.ycombinator.com/item?id=50735572)

**「背景：内外部模型差距」** 发布在 Dwarkesh 专栏的这篇文章讨论的是前沿实验室的“内外部差距”：Anthropic、OpenAI 等公司对外发布的模型，通常并非其内部正在使用的最强模型，作者据此主张应把这些内部模型也公开。围绕该文的 Hacker News 讨论进一步引入一个类比：这类实验室可能在服务用户的同时进行递归自我改进（RSI），一旦服务用户不再必要，外部社会对这些模型的可见度和约束力会更弱。理解这一前提，才能看懂文中关于透明度、安全与权力集中的争论。

**「影响」** 若被采纳，外部研究者和开发者将能直接评估两家公司最强的模型，而不必只依赖实验室公开的安全说明；但当前材料只显示这是一项主张，尚无 Anthropic 或 OpenAI 的发布计划或承诺。

**「社区讨论」** 有评论者认为，模型构建者与社会之间的权力不对称被低估，反馈回路会让问题在变得明显前就难以逆转；也有人更希望公开架构细节而非模型权重，认为这更有助于学习和评估。另有评论指出，公开模型涉及发布成本和责任风险，若法律强制，实验室可能把相关流程自动化。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://news.ycombinator.com/">Hacker News</a></li>

</ul>
</details>

**标签**: `#AI policy`, `#model transparency`, `#OpenAI`, `#Anthropic`, `#power concentration`

---

<a id="item-tech-news-6"></a>
### [微软：11 月 Outlook 中断或致近 5 亿美元损失](https://www.cnbc.com/2026/12/01/microsoft-outlook-outage-revenue-impact.html) ⭐️ 7.0/10

微软商业业务 CEO 阿尔托夫 12 月 1 日表示，11 月 Outlook 服务中断持续近一天，预计拖累 Microsoft 365 商业云业务营收同比增速 1 至 2 个百分点。CNBC 报道称，潜在损失可能接近 5 亿美元，微软股价当天下跌 2%。阿尔托夫称，欧洲和亚洲用户受影响更重，微软将按服务级别协议承担相应代价。上述营收影响为微软给出的估计，并非已确认的实际损失。

telegram · zaihuapd · 12月2日 07:30

**「此前中断」** 这次营收影响对应的是 11 月 12 日的大范围服务中断：USA Today 报道称，中断持续约 10 小时，影响 Outlook、Microsoft 365 和 Copilot 等服务的访问。 Guardian 报道称，微软当时表示，故障可能与维持 Microsoft 365 运行的服务器设置问题有关。

**「用户影响」** 对欧洲和亚洲依赖 Outlook 的企业用户而言，邮件和日程服务近一天不可用会直接打断日常协作；微软按 SLA 承担代价，意味着相关客户可依据合约中的可用性承诺核查赔付条件。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.theguardian.com/technology/2026/nov/13/microsoft-outage-outlook-teams-word-excel-reports">Microsoft scrambles to fix global outage affecting Teams and Outlook</a></li>
<li><a href="https://www.usatoday.com/story/tech/2026/11/12/microsoft-down-outlook-365-outage-reports/92744582007/">Is Microsoft down? Users report Outlook , 365 issues Thursday</a></li>

</ul>
</details>

**标签**: `#Microsoft`, `#Outlook 中断`, `#云服务可靠性`, `#SLA`, `#科技行业`

---

<a id="item-tech-news-7"></a>
### [中科院空天院完成 1 Tbps 激光通信下行实验](https://www.ithome.com/1/035/627.htm) ⭐️ 7.0/10

中科院空天信息创新研究院联合多家单位，在中国遥感卫星地面站密云站完成超高速率激光通信实验，最高下行速率达 1 Tbps，并称刷新国内激光通信速率纪录。实验在较强大气湍流条件下实现小时级稳定零误码，传输效率保持在 95%以上。研究团队表示，该方案可为遥感卫星和 6G 卫星网络提供 Tbps 级通信技术方案；但这是机构自述的纪录，报道未提供独立验证或详细实验方法。

telegram · zaihuapd · 12月2日 10:40

**「背景」** 星地激光通信以激光为传输载体，大气湍流会造成光束起伏和误码，因此同时实现 Tbps 级高速率与长时间稳定传输并不容易。相关报道指出，Tbps 级星地激光通信目前国内外尚无成熟的工程技术方案，仍是激光通信领域的重点攻关方向。

**「影响」** 对遥感卫星地面站运营方和 6G 卫星网络研究者而言，这项实验把单链路下行能力的验证指标推到 1 Tbps，但报道未披露链路距离、光学口径、调制格式等关键参数，因此尚无法评估其与现有地面站设施的兼容性、部署条件或可复现性。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.ithome.com/1/035/627.htm">面向 6G 卫星网络，我国完成 Tbps ...</a></li>

</ul>
</details>

**标签**: `#laser communications`, `#satellite networks`, `#6G`, `#optical communications`, `#China research`

---

<a id="item-tech-news-8"></a>
### [小米发布 Xiaomi-Robotics-U1 多视角生成编辑模型](https://card.weibo.com/article/m/show/id/2309405371737000247323) ⭐️ 7.0/10

小米于 12 月 2 日发布具身智能模型 Xiaomi-Robotics-U1，将多视角生成与编辑统一在同一模型中，支持迁移、替换、添加、移除、移动五类操作。小米称，在自建评测集上，该模型的总分、指令遵循和多视角一致性三项得分最高。小米还称，在五项任务中每项仅使用 1—8 小时真实示范时，用编辑数据训练 Xiaomi-Robotics-1 后，未见环境中的平均成功率从 11.1%升至 82.2%。上述结果均来自小米自评，来源未提供独立验证或完整技术细节。

telegram · zaihuapd · 12月2日 11:42

**「背景」** 具身智能要让机器人从视觉观测中学习动作策略，训练示范的视角覆盖和场景多样性会直接影响策略在新环境中的泛化表现。多视角生成试图合成同一场景在不同相机位置下的一致画面，编辑则在此基础上改动已有示范中的物体、布局或视角，用于扩充训练样本；小米此次把这两类能力放进同一个模型。

**「影响」** 对机器人学习团队而言，这一思路的直接价值在于用生成和编辑的多视角数据补充稀缺的真实示范；但当前收益仅来自小米自建评测，且来源未说明模型权重、接口或复现条件，开发者需在自己的机器人和任务上验证后再依赖。

**标签**: `#embodied AI`, `#robotics`, `#multi-view generation`, `#model editing`, `#Xiaomi`

---

<a id="item-tech-news-9"></a>
### [OpenAI 模型可经 AWS AI Factories 在客户数据中心运行](https://x.com/OpenAI/status/2128193948124619259) ⭐️ 7.0/10

OpenAI 于 12 月 2 日宣布，客户现可借助 AWS AI Factories，通过 Amazon Bedrock 在自有数据中心运行 OpenAI 模型，模型推理在客户的安全边界内完成。亚马逊云科技负责搭建和运营专用基础设施，客户可沿用其在 AWS 区域使用的 Amazon Bedrock API。来源未披露支持的模型、定价、具体上线区域或独立验证结果，因此这目前属于厂商公布的可用性声明，而非细节完整的产品发布。

telegram · zaihuapd · 12月2日 19:49

**「背景」** Amazon Bedrock 是亚马逊云科技托管的模型调用服务，企业通常通过区域内的 Bedrock API 访问各家模型。公开报道显示，AWS AI Factories 此前已通过 Amazon Bedrock 把 Anthropic 的 Claude 模型部署到客户自有数据中心，并让推理在客户环境内完成；此次只是把同一交付方式扩展到 OpenAI 模型。

**「影响」** 对受数据驻留或安全边界约束的企业，这一方案允许把模型推理留在自有设施内，同时保留 Bedrock API 的调用方式；实际选型仍需确认支持的模型清单、容量与计费方式，以及 AWS AI Factories 的部署条件。

<details><summary>参考链接</summary>
<ul>
<li>AWS and Anthropic bring Claude on-premises via AI Factories</li>
<li>Claude On-Premises AWS: AI Factories Explained | explainx.ai Blog</li>

</ul>
</details>

**标签**: `#OpenAI`, `#AWS`, `#Amazon Bedrock`, `#enterprise AI`, `#data sovereignty`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [中国计划限制大型人形机器人及相关技术出口](https://www.cnbc.com/2026/12/01/china-humanoid-robot-export-controls.html) ⭐️ 8.0/10

中国商务部和海关总署宣布，计划自 12 月 29 日起对大型、高性能人形机器人及相关软件和技术实施出口许可管理，覆盖带电池重量至少 80 公斤（不带电池至少 65 公斤）的腿式或轮式机器人。公告以国家安全为由要求企业向商务部申请许可；Counterpoint Research 分析师指出，这不是全面出口禁令，合规申请仍会获批。

rss · CNBC Finance · 12月2日 13:11

**「背景」** 中国此前已收紧技术出口管理：9 月生效的规定可限制违反技术出口管制者出境，而官方一年前曾提示国内人形机器人企业超过 150 家。

**「影响」** Counterpoint Research 分析师预计，新规将推高中国人形机器人企业的合规成本，并可能加快供应链多元化。

**标签**: `#China export controls`, `#humanoid robots`, `#robotics industry`, `#supply chains`, `#technology policy`

---

<a id="item-finance-news-2"></a>
### [路透：腾讯拟将至多一半英伟达芯片采购预算转向国产芯片](https://www.reuters.com/business/retail-consumer/tencent-alibaba-bytedance-shift-nvidia-budgets-domestic-chips-after-us-curbs-2026-12-02/) ⭐️ 8.0/10

据路透报道，因美国收紧海外数据中心高端算力租用限制，腾讯、阿里巴巴和字节跳动正计划把部分 2027 年英伟达芯片及算力预算转向国产芯片。腾讯原计划明年投入至少 300 亿元人民币采购英伟达芯片，现拟将至多一半预算转投国内厂商，并加大对华为和燧原科技的采购。

telegram · zaihuapd · 12月2日 05:34

**「背景」** 此前中国企业常借海外数据中心的算力租赁绕开美国芯片出口限制，而这一渠道正在收紧：有分析指出，经海外数据中心获取英伟达芯片的途径已受限，英伟达也在 2026 年 11 月扩大出口管制与芯片流向追踪计划，要求非美国云服务商核验芯片身份。与此同时，国内先进制程代工与高带宽内存（HBM）供应偏紧，国产 AI 芯片产能短期内难以完全承接转移过来的需求。

**「影响」** 若预算转移落地，华为、寒武纪、燧原科技等国产芯片供应商将获得更多订单，而英伟达在中国大型云厂商采购中的份额可能相应缩小。受先进制程代工受限影响，国产产能短期内仍难满足需求，相关企业的算力扩张节奏和数据中心支出计划可能因此放缓。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.cnbc.com/2026/11/30/nvidia-ai-chip-export-controls-jensen-huang.html">Nvidia expands export controls and chip tracking with Huang in DC</a></li>
<li><a href="https://www.nytimes.com/2026/12/01/opinion/international-world/china-ai-jensen-huang-nvidia.html">Opinion | Jensen Huang’s Return Won’t Solve China ’s A.I. Problems</a></li>
<li><a href="https://shattered.io/china-ai-chip-price-hikes-hbm-shortage-2026/">China AI Chip Prices Jump 50% on HBM Shortage [ 2026 ]</a></li>

</ul>
</details>

**标签**: `#Nvidia`, `#China tech`, `#AI chips`, `#export controls`, `#data centers`

---

<a id="item-finance-news-3"></a>
### [智库估计：美国 2026 年人口或现 1790 年以来首次年度下降](https://finance.yahoo.com/economy/articles/us-population-poised-historic-decline-110000703.html) ⭐️ 7.0/10

美国企业研究所和布鲁金斯学会估计，受移民政策收紧影响，2026 年美国移民净流出将达 61.5 万人，超过同期人口自然增量，全年总人口或出现自 1790 年有统计以来首次年度下降。两家智库还估计，与每年约 100 万人净流入的基准相比，移民减少可能使 2026 年美国 GDP 增速降低 0.16 至 0.21 个百分点。

telegram · zaihuapd · 12月2日 11:59

**「背景」** 美国人口普查局 2023 年曾预测，美国人口要到 2081 年才开始下降；此次智库分析把下降时点提前，归因于特朗普政府收紧移民政策导致净移民减少。

**「影响」** 若美国企业研究所和布鲁金斯学会的估算成立，2026 年美国 GDP 增速将比每年净流入约 100 万人的基准低 0.16 至 0.21 个百分点。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.zerohedge.com/economics/us-population-may-shrink-deportations-rise-why-not-bolster-nuclear-family-instead-mass">US Population Set To Shrink As Deportations... | ZeroHedge</a></li>

</ul>
</details>

**标签**: `#US demographics`, `#immigration policy`, `#population decline`, `#GDP growth`, `#economic forecasts`

---