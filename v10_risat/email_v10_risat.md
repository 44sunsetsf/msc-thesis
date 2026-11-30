# 给 Risat 的邮件（v10，2026-11-30，未发）

发之前：
1. 先跟 Hamed 确认三件事：Volvo 的新鲜度方案是计数器还是时间戳；研究部分在公司外用公开数据做是否可以；检查工具里能否加 SecOC/CanSM 规则。
2. 附件：`MPCSC_thesis_proposal_Yunfan_Zhang_v10.pdf`。
3. 在原来那串邮件里回复 Risat 11-28 那封，抄送 Örjan。

---

## 中文稿

主题：Re: One-person thesis? Deciding between two Volvo Cars offers

Risat 老师您好，

谢谢您对第一版的意见。您问的几个问题——研究的是什么系统、做哪些系统层面的工作、威胁模型和安全性质是什么、基于哪些研究——帮我找到了更扎实的方向。新的说明放在附件里，这里简要介绍。

**题目的来源。** 论文来自 Volvo Cars 的题目 82429。上一届在 Integration and Release 团队的论文做了一个 ARXML 检查工具，在文件进入集成分支前用确定性规则检查，工具里有一个实验性的 AI 组件为每个缺陷写说明。公司的题目要求这些报告结构化、可信，说明每个缺陷为什么重要、给出修改建议，并在模型出错时平稳降级。上一届的工具是工程基础，研究问题建立在附件第 9 节的文献之上。

ARXML 里也有车载网络的安全配置，包括 SecOC 和 bus-off 恢复的参数。现有规则能检查这些参数是否齐全、一致，却不能判断某个配置在车辆运行时会带来什么后果。要让报告可信地说明"为什么重要"，并给出能被检验的修改建议，需要一个从配置推出运行时行为的分析。研究部分就是从这里延伸出来的。

**系统和问题。** 安全相关报文用 SecOC 认证。为节省 CAN 报文空间，SecOC 只发送新鲜度计数器的最低几位（AUTOSAR 的 CAN 配置是 4 位），接收方靠自己的状态重建完整值。接收方因为 bus-off、复位或睡眠漏收太多帧以后，就无法重建计数器，会一直丢弃真报文，直到下一次同步。我称这段时间为认证中断。

**威胁模型。** 攻击者控制总线上的一个节点，例如经信息娱乐系统攻入的 ECU，或者接在诊断口上的设备；它没有目标报文的密钥，但可以按 CAN 规则利用错误处理机制，把指定 ECU 推入 bus-off，并可以重复这样做。复位和普通故障的效果相同，一并处理。

**安全性质和机制。**
- 安全性质：真实性（伪造概率有上限）、新鲜度、可用性（认证中断不超过预算）、时效性，以及检查流程本身的可靠性。
- 安全机制：SecOC 的截短新鲜度值和 MAC、验证重试次数、新鲜度同步，以及 CanSM 的 bus-off 恢复。

**研究问题**
1. 接收方离线一段时间后，某个受保护报文的认证中断最坏有多长？用配置参数和 CAN 响应时间推出上界。
2. 这个上界在真实 CAN FD 总线上（模拟器和 STM32 开发板）是否安全，有多保守？
3. 在公开报文集上采用量产车式的统一配置时，哪些报文会超出预算？增加新鲜度位数、缩短同步周期、按需同步三种手段各有什么取舍？
4. 把分析做成 Volvo 流水线中的确定性检查、AI 报告里的数字全部由分析算出并验证以后，AI 出错时检查结论是否仍然正确？

**为什么符合 MPCSC。** 论文在明确的攻击者模型下，分析一个分布式实时嵌入式系统中已部署的安全机制，用系统实验验证，并同时用安全指标和实时指标评估；再把分析落实为一个在部件可能出错时仍然可靠的检查。它把最坏情况的实时分析、故障恢复和作为安全性质的可用性结合在一起。

我也在和公司导师 Hamed Kiani Savadkoohi 讨论这个方向。请问它是否适合作为 MPCSC 的论文？如果有需要调整的地方，我很愿意修改。

此致
敬礼

Yunfan

---

## English version

Subject: Re: One-person thesis? Deciding between two Volvo Cars offers

Dear Risat,

Thank you for your feedback on my first proposal. Your questions about the system, the system-level work, the threat model and the research I build on helped me find a much more solid direction. The new description is attached, and here is a short summary.

**Where the thesis comes from.** The thesis comes from Volvo Cars topic 82429. A previous thesis in the Integration and Release team built a toolkit that checks ARXML files with deterministic rules before they enter the integration branch, and the toolkit has an experimental AI component that explains each defect. The company topic asks for these reports to be structured and trustworthy, to explain why each defect matters, to propose corrective actions, and to degrade gracefully when the model fails. The previous thesis gives me the engineering base, and the research questions build on the literature in Section 9 of the attachment.

ARXML also holds the security configuration of the in-vehicle network, including the parameters of SecOC and of bus-off recovery. The existing rules can check that these parameters are present and consistent. They cannot tell what a configuration will do when the vehicle runs. A trustworthy explanation of why a setting matters, and a corrective action that can be checked, need an analysis from configuration to run-time behaviour. The research part grew out of that need.

**System and problem.** Safety-relevant messages are authenticated with SecOC. To save space on CAN, SecOC sends only the least significant bits of the freshness counter (4 bits in the AUTOSAR CAN profile), and the receiver rebuilds the full value from its own state. When a receiver misses too many frames, during bus-off recovery, after a reset or after sleep, it can no longer rebuild the counter and it rejects authentic frames until the next synchronisation. I call this period an authentication outage.

**Threat model.** The attacker controls one node on the bus, for example an ECU compromised through the infotainment system, or a device on the diagnostic port. It holds no key for the targeted messages. It can use CAN's error handling to push a chosen ECU into bus-off, repeatedly. Resets and ordinary faults have the same effect and are treated together with attacks.

**Properties and mechanisms.**
- Security properties: authenticity (a bounded forgery probability), freshness, availability (the outage stays within a budget) and timeliness, together with the dependability of the check itself.
- Security mechanisms: SecOC's truncated freshness value and MAC, the number of verification attempts, freshness synchronisation, and bus-off recovery in CanSM.

**Research questions**
1. After a receiver has been off the bus for some time, what is the worst-case authentication outage of a secured message? I derive a bound from the configuration and CAN response-time analysis.
2. Is the bound safe on a real CAN FD bus (a simulator and STM32 boards), and how pessimistic is it?
3. On public message sets with a uniform production-style configuration, which messages exceed their budget, and how do a longer freshness value, a shorter synchronisation period and synchronisation on request trade off against each other?
4. When the analysis is enforced as a deterministic check in Volvo's pipeline, and every number in the AI report is computed by the analysis and validated, does the check stay correct when the AI component fails?

**Why I think it fits MPCSC.** The thesis analyses a deployed security mechanism in a distributed real-time embedded system under an explicit attacker model, validates the analysis with system-level experiments, and evaluates it with security and real-time metrics. It then turns the analysis into a check that stays dependable while one of its components may fail. It brings worst-case real-time analysis and fault recovery together with availability as a security property.

I am also discussing this direction with my company supervisor, Hamed Kiani Savadkoohi. Could you let me know whether it works as an MPCSC thesis? I am happy to adjust anything that does not fit.

Best regards,
Yunfan
