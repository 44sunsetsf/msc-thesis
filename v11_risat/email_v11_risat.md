# 给 Risat 的邮件（v11，2026-11-30，未发）

发之前：
1. 先跟 Hamed 确认三件事：Volvo 的新鲜度方案是计数器还是时间戳；研究部分在公司外用公开数据做是否可以；检查工具里能否加 SecOC 规则。
2. 附件：`MPCSC_thesis_proposal_Yunfan_Zhang_v11.pdf`。
3. 在原来那串邮件里回复 Risat 11-28 那封，抄送 Örjan。

---

## 中文稿

主题：Re: One-person thesis? Deciding between two Volvo Cars offers

Risat 老师您好，

谢谢您对第一版的意见。您问的几个问题——研究的是什么系统、做哪些系统层面的工作、威胁模型和安全性质是什么、基于哪些研究——帮我找到了更扎实的方向。新的说明放在附件里，这里简要介绍。

**题目的来源。** 论文来自 Volvo Cars 的题目 82429。上一届在 Integration and Release 团队的论文做了一个 ARXML 检查工具，用确定性规则检查文件，并有一个实验性的 AI 组件为每个缺陷写说明。公司希望这些报告结构化、可信，能说明缺陷为什么重要、给出修改建议，并在模型出错时平稳降级。上一届的工具是工程基础，研究问题建立在附件第 8 节的文献之上。

ARXML 里也有车载网络的安全配置，比如 SecOC 的参数。报告要说清某个设置为什么重要、给出能被检验的修改建议，就得知道这个设置在车辆运行时会带来什么。所以论文沿着一条线展开：从配置，到它在网络上的运行时行为，再到工程师可以信任的检查和报告。

**系统和问题。** 安全相关报文用 SecOC 认证。为节省 CAN 报文空间，SecOC 只发送新鲜度值的低几位，接收方靠自己的状态重建完整值。接收方漏收的帧超出这几位能弥补的范围时，比如控制器从 bus-off 恢复期间、复位或睡眠以后，就无法重建，会一直丢弃真报文，直到下一次同步。这样，总线上一次短暂的中断就可能变成长得多的认证中断。

**威胁模型。** 攻击者控制总线上的一个节点，例如经信息娱乐系统攻入的 ECU，或者接在诊断口上的设备。它没有目标报文的密钥，但可以按 CAN 规则利用错误处理机制，把指定的接收方 ECU（它自己也在总线上发报文）推入 bus-off，次数有限。故障也一并处理，并区分两类干扰：接收方保留流水号状态的（bus-off、瞬时故障）和丢失状态的（复位、不保留内存的睡眠）。

**安全性质和安全机制。**
- 安全性质：真实性、新鲜度、可用性（认证中断不超过预算）、时效性，以及检查流程本身的可靠性。
- 安全机制：SecOC 的截短新鲜度值和 MAC、验证重试次数、新鲜度同步，以及 bus-off 恢复。

**研究问题**
1. 接收方受到一次有限的干扰后（保留或丢失流水号状态），某个受保护报文的认证中断最坏有多长？
2. 在逐帧模拟整个网络的模拟器里做故障注入，观测到的中断是否都在上界之内，上界有多保守？（时间允许的话，再用两块开发板在真实 CAN FD 总线上补测。）
3. 在公开报文集上采用量产车式的统一配置、预算取一组值时，分别在保留和丢失流水号状态的干扰下，哪些报文会超出预算？加长截短新鲜度值和更频繁地同步这两种对策，在可用性、伪造概率和总线负载之间怎样取舍？
4. 用分析结果做校验器，检查结构化 AI 缺陷报告里的数字和修改建议时，有多大比例的 AI 输出会被拒绝？有多大比例的缺陷仍能得到有效、有用的报告，而不必退回只有规则结果的报告？给流水线带来多少开销？

**为什么符合 MPCSC。** 论文在明确的攻击者模型下，分析一个分布式实时嵌入式系统中已部署的安全机制，通过在故障下模拟整个网络来验证，并同时用安全指标和实时指标评估对策；再把分析落实为集成流水线中的检查，在 AI 组件出错时仍然可靠。它把最坏情况的实时分析、故障恢复和作为安全性质的可用性结合在一起。

我也在和公司导师 Hamed Kiani Savadkoohi 讨论这个方向。请问它是否适合作为 MPCSC 的论文？如果有需要调整的地方，我很愿意修改。

此致
敬礼

Yunfan

---

## English version

Subject: Re: One-person thesis? Deciding between two Volvo Cars offers

Dear Risat,

Thank you for your feedback on my first proposal. Your questions about the system, the system-level work, the threat model and the research I build on helped me find a much more solid direction. The new description is attached, and here is a short summary.

**Where the thesis comes from.** The thesis comes from Volvo Cars topic 82429. A previous thesis in the Integration and Release team built a toolkit that checks ARXML files with deterministic rules, with an experimental AI component that explains each defect. The company wants these reports to be structured and trustworthy, to explain why each defect matters, to propose corrective actions, and to degrade gracefully when the model fails. The previous thesis gives me the engineering base, and the research questions build on the literature in Section 8 of the attachment.

ARXML also holds the security configuration of the in-vehicle network, such as the SecOC parameters. A report can only explain why such a setting matters, and propose a change that can be checked, if it knows what the setting does when the vehicle runs. The thesis therefore follows one thread: from the configuration, to its run-time behaviour on the network, to a check and a report that engineers can trust.

**System and problem.** Safety-relevant messages are authenticated with SecOC. To save space on CAN, SecOC sends only a few low-order bits of the freshness value, and the receiver rebuilds the full value from its own state. When a receiver misses more frames than these bits can bridge, for example while its controller recovers from bus-off, after a reset or after sleep, it can no longer rebuild the value and rejects authentic frames until the next synchronisation. A short disruption on the bus can thus turn into a much longer authentication outage.

**Threat model.** The attacker controls one node on the bus, for example an ECU compromised through the infotainment system, or a device on the diagnostic port. It holds no key for the targeted messages. It can use CAN's error handling to push a chosen receiver ECU, which also transmits on the bus, into bus-off a bounded number of times. Faults are treated together with attacks, distinguishing disruptions after which the receiver keeps its freshness state (bus-off, transient faults) from those after which it loses it (reset, sleep without retained memory).

**Properties and mechanisms.**
- Security properties: authenticity, freshness, availability (the outage stays within a budget) and timeliness, together with the dependability of the check itself.
- Security mechanisms: SecOC's truncated freshness value and MAC, the number of verification attempts, freshness synchronisation, and bus-off recovery.

**Research questions**
1. What is the worst-case authentication outage of a secured message after a bounded disruption of the receiver, with or without loss of freshness state?
2. Do outages observed under fault injection in a frame-level simulation of the network stay within the bound, and how pessimistic is it? (If time allows, two boards on a real CAN FD bus add measurements.)
3. Under a uniform production-style configuration on a public message set and a range of outage budgets, which messages exceed their budget after disruptions with and without loss of freshness state, and how do a longer truncated freshness value and more frequent synchronisation trade availability against forgery probability and bus load?
4. When a validator backed by the analysis checks the numbers and suggested configuration changes in structured AI defect reports, what share of the AI output is rejected, what share of defects still receive a valid and useful report without falling back to bare rule output, and at what cost to the pipeline?

**Why I think it fits MPCSC.** The thesis analyses a deployed security mechanism in a distributed real-time embedded system under an explicit attacker model, validates the analysis by simulating the network under faults, and evaluates countermeasures with security and real-time metrics. It then turns the analysis into a check in the integration pipeline that stays dependable when its AI component fails. It brings worst-case real-time analysis and fault recovery together with availability as a security property.

I am also discussing this direction with my company supervisor, Hamed Kiani Savadkoohi. Could you let me know whether it works as an MPCSC thesis? I am happy to adjust anything that does not fit.

Best regards,
Yunfan
