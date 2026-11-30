# 给 Risat 的第七版邮件草稿（2026-11-30，未发）

发之前：
1. 先跟 Hamed 确认方向（在公司外独立做研究部分、只用公开数据、CI 里加 SecOC 检查）。
2. 附上英文正式版 proposal（按 `v7_draft/proposal_v7_基础版.md` 写，还没写）。
3. 在原来那串邮件里直接回复 Risat 11-28 那封，抄送 Örjan。

---

## 中文稿

主题：Re: One-person thesis? Deciding between two Volvo Cars offers

Risat 老师您好，

谢谢您对第一版的意见。您的问题让我看清了缺的是什么。我把论文重新建立在车内网络的一个系统层面安全问题上，新的说明放在附件里，这里先简单介绍。

**研究的系统**
系统是一组通过 CAN FD 总线通信的 ECU，安全相关的报文用 AUTOSAR SecOC 保护。SecOC 在每条报文后面附上截短的 MAC 防伪造，再附上截短的新鲜度值防重放。CAN 报文空间很小，这两个字段要挤在同样的几个字节里，而且都会影响报文能否赶上截止时间。MAC 越短越容易被伪造；新鲜度值越短，接收方在总线出错或 ECU 重启后漏收几帧，就推不回完整的计数器，之后会把真报文丢掉，直到下一次同步。AUTOSAR 为 CAN 推荐了一个默认值（新鲜度值 4 位、MAC 28 位），但怎样为每条报文分别确定这两个长度，我找到的指导很少。

**威胁模型、安全性质和安全机制**
- 威胁模型：攻击者控制了总线上的一个节点，例如经由信息娱乐系统攻入的 ECU，或者接在诊断口上的设备。它能监听、注入和重放报文，手里没有目标报文的密钥。攻击者或者普通故障都可能让接收方漏收报文。
- 安全性质：真实性和完整性（伪造概率有上限）、新鲜度（重放不被接受）、可用性（在给定的漏收范围内，真报文不会被丢掉）、时效性（满足截止时间）。
- 安全机制：SecOC 的截短 MAC 和新鲜度值、接收方的验证重试次数，以及新鲜度同步报文。

**研究问题**
1. 给定 SecOC 配置和报文的时序参数，能否算出接收方最多能连续漏收几帧、伪造概率是多少、最坏响应时间是多少？
2. 这些结果和真实 CAN FD 总线上的行为一致吗？
3. 在公开的车载报文集上，按每条报文分别确定两个长度，和统一使用默认值相比，在不违反截止时间和伪造概率上限的前提下，能把可容忍的漏收数提高多少？

**方法**
建立一个同时包含三个约束的分析；用 SecOC 收发逻辑的模拟器，以及 STM32 板子搭的小型 CAN FD 总线验证它；在 SAE 基准报文集和一个宝马报文集上评估。不需要 Volvo 的数据。

**为什么符合 MPCSC**
MPCSC 要求论文针对计算机系统或系统层面网络安全中的实质问题，并设计、分析或改进一个系统或机制。这篇论文在明确的攻击者模型下，分析并改进一个分布式实时嵌入式系统中已部署的安全机制的配置；评估既用安全指标（伪造概率、可容忍的漏收数、无法提供服务的时间），也用实时指标（响应时间和截止时间）。

**基于的研究**
- Xu 等 2026，Sensors：SecOC over CAN FD 的配置感知测试；
- Serag 等，NDSS 2027：CAN 安全的系统化综述；
- Rosenstatter、Sandberg、Olovsson，PRDC 2019：AUTOSAR SecOC 的新鲜度计数器；
- Xie 等 2021，IEEE TVT：CAN FD 上截止时间约束下的 MAC 长度；
- Davis 等 2007：CAN 响应时间分析。

**和 Volvo 的联系**
这些长度和时序参数都定义在 ARXML 里，所以分析可以成为 Volvo ARXML 检查工具中的一条确定性规则。规则发现问题时，由 AI 缺陷报告来解释，报告里的数字（为什么重要、修改后的配置）来自分析。这样工作对 Volvo 有直接用处，而上面的研究问题是论文的核心。

我也在和公司导师 Hamed Kiani Savadkoohi 讨论这个方向。请问它是否适合作为 MPCSC 的论文？有不合适的地方，我很愿意修改。

此致
敬礼

Yunfan

---

## English version

Subject: Re: One-person thesis? Deciding between two Volvo Cars offers

Dear Risat,

Thank you for your feedback on my first proposal. Your questions helped me see what was missing, and I have rebuilt the thesis around a system-level security problem in the in-vehicle network. The new description is attached, and here is a short summary.

**The system**
The system is a set of ECUs that communicate over a CAN FD bus and protect safety-relevant messages with AUTOSAR SecOC. SecOC appends a truncated MAC against forgery and a truncated freshness value against replay. A CAN frame has little room, so the two fields compete for the same few bytes, and both affect whether the message meets its deadline. A shorter MAC is easier to forge. With a shorter freshness value, a receiver that misses a few frames after a bus error or an ECU reset can no longer rebuild the counter, and it drops authentic messages until the next synchronisation. AUTOSAR recommends one default for CAN (a 4-bit freshness value and a 28-bit MAC), and I have found little guidance on choosing the two lengths for each message.

**Threat model, security properties and mechanisms**
- Threat model: the attacker controls one node on the bus, for example an ECU reached through the infotainment system, or a device on the diagnostic port. It can eavesdrop, inject and replay frames. It holds no key for the messages it targets. The attacker, or ordinary faults, can make a receiver miss frames.
- Security properties: authenticity and integrity (a bounded forgery probability), freshness (no replay is accepted), availability (no authentic message is dropped within a given loss budget), and timeliness (deadlines are met).
- Security mechanisms: SecOC's truncated MAC and freshness value, the receiver's verification attempts, and freshness synchronisation messages.

**Research questions**
1. For a given SecOC configuration and message timing, can we compute how many consecutive frames a receiver may miss, the forgery probability, and the worst-case response time?
2. Do these results match the behaviour of a real CAN FD bus?
3. On public automotive message sets, how much loss tolerance can be gained by sizing the two fields per message, compared with the uniform default, without violating deadlines or the forgery bound?

**Method**
I will build an analysis that combines the three constraints, validate it with a simulator of the SecOC sender and receiver and on a small CAN FD bus of STM32 boards, and evaluate it on the SAE benchmark and a BMW message set. No Volvo data is needed.

**Why I think it fits MPCSC**
The programme asks for a substantial problem in computer systems or system-level cybersecurity, and for designing, analysing or improving a system or mechanism. This thesis analyses and improves the configuration of a deployed security mechanism in a distributed real-time embedded system, under an explicit attacker model. It is evaluated with security metrics (forgery probability, tolerated frame loss, time without service) together with real-time metrics (response time and deadlines).

**Research it builds on**
- Xu et al. 2026, Sensors: configuration-aware testing of SecOC over CAN FD.
- Serag et al., NDSS 2027: a systematization of CAN security knowledge.
- Rosenstatter, Sandberg and Olovsson, PRDC 2019: freshness counters in AUTOSAR SecOC.
- Xie et al. 2021, IEEE TVT: MAC length under deadline constraints on CAN FD.
- Davis et al. 2007: CAN response-time analysis.

**Link to Volvo**
These lengths and timing parameters are defined in ARXML, so the analysis can become a deterministic check in Volvo's ARXML validation toolkit. When the check finds a problem, the AI defect report explains it, and the numbers in the report (why it matters, and a corrected configuration) come from the analysis. This keeps the work directly useful for Volvo, while the research questions above form the core of the thesis.

I am also discussing this direction with my company supervisor, Hamed Kiani Savadkoohi. Could you let me know whether it works as an MPCSC thesis? I am happy to change anything that does not fit.

Best regards,
Yunfan
