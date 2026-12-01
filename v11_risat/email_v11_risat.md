# 给 Risat 的邮件（v11 定稿，2026-11-30，未发）

发之前：
1. 先跟 Hamed 确认三件事：Volvo 的新鲜度方案是计数器还是时间戳；研究部分在公司外用公开数据做是否可以；检查工具里能否加 SecOC 规则。
2. 附件：`MPCSC_thesis_proposal_Yunfan_Zhang_revised.pdf`（和 v11 的 PDF 内容相同，只是文件名不带版本号）。
4. 要发的英文正文在 `email_final_EN.txt`（纯文本，可直接复制到 Outlook）。如果 Hamed 已经同意，把倒数第二段第一句换成：`My company supervisor, Hamed Kiani Savadkoohi, supports this direction.`
3. 在原来那串邮件里回复 Risat 11-28 那封，抄送 Örjan。

---

## 中文稿（2026-12-01 改成普通学生的写法；之前较正式的英文版备份在 `email_final_EN_formal_backup.txt`）

主题：Re: One-person thesis? Deciding between two Volvo Cars offers

Risat 老师您好，

谢谢您对第一版的详细意见。您的问题让我重新想了整个计划，现在论文的核心改成了一个系统层面的问题。修改后的 proposal 在附件里，这里简单介绍一下。

论文仍然基于 Volvo Cars 的题目 82429。上一届的论文做了一个工具，用固定规则检查 ARXML 文件，并有一个 AI 组件解释它发现的每个缺陷。Volvo 希望这些报告结构化、可靠，能说明缺陷为什么重要并给出修改建议。我会用上一届的工具作为工程基础。不过对于安全设置，只有知道这个设置在车辆运行时会带来什么，报告才能说清它为什么重要。研究部分就是从这里来的。

我想研究的系统是车载 CAN 或 CAN FD 网络，其中安全相关的报文用 AUTOSAR SecOC 认证。为了节省空间，SecOC 只发送新鲜度计数器的最后几位，接收方自己重建完整的值。如果接收方漏收了太多帧，比如在 bus-off 恢复期间，或者在复位、睡眠后丢失了计数器，就无法再重建这个值，然后会一直丢弃真报文，直到下一条同步报文到达。所以总线上一次短暂的中断，可能变成一段长得多的时间，期间安全相关的报文用不了。我把这段时间叫作认证中断。

威胁模型方面，我依据的是已经发表的车载网络攻击。攻击者控制总线上的一个节点，比如经信息娱乐系统攻入的 ECU，或者接在诊断口上的设备。它没有密钥，但可以监听、注入和重放报文，并能利用 CAN 的错误处理机制，把指定的 ECU 推入 bus-off，次数有限。复位和普通故障也按同样的方式处理。

我关注的安全性质是真实性、新鲜度和可用性（认证中断要在给定的预算之内），另外还有报文的时效性。相关机制是 SecOC 的截短新鲜度值和 MAC、验证重试次数、新鲜度同步，以及 CAN 协议栈里的 bus-off 恢复。

我的研究问题是：
1. 发生这样的干扰后，一条受保护报文的认证中断最坏有多长？
2. 在逐帧模拟网络并注入故障的情况下，这个上界是否成立，有多保守？如果有时间，我还会用两块开发板测试几个关键情况。
3. 在公开报文集上采用量产车式的配置时，哪些报文会超出预算？加长新鲜度值或更频繁地同步，在伪造概率和总线负载上要付出多少代价？
4. 把这个分析用来检查 Volvo 的 AI 缺陷报告时，能发现多少错误的说法，给流水线带来多少开销？

我认为这符合 MPCSC，因为论文在明确的攻击者模型下，分析一个分布式实时嵌入式系统中已部署的安全机制，并同时用安全指标和实时指标来评估。Volvo 部分再把分析做成一个检查，即使 AI 组件出错，检查也能给出正确的结果。

这项工作建立在以下研究之上：车载网络攻击和利用 CAN 错误处理的攻击（例如 Checkoway 等 2011，Cho 和 Shin 2016）、SecOC 新鲜度管理（例如 Rosenstatter 等 2019），以及 CAN 响应时间分析（Davis 等 2007）。完整列表在附件第 8 节。

我也在和公司导师 Hamed Kiani Savadkoohi 讨论这个方向。请问它是否适合作为 MPCSC 的论文？如果有不合适的地方，我很愿意修改。

此致
敬礼

Yunfan

---

## English version

Subject: Re: One-person thesis? Deciding between two Volvo Cars offers

Dear Risat,

Thank you for your detailed feedback on my first proposal. Your questions helped me rethink the plan, and I have moved the core of the thesis to a system-level question. The revised proposal is attached, and here is a short summary.

The thesis is still based on Volvo Cars topic 82429. A previous thesis built a toolkit that checks ARXML files with fixed rules, and an AI component explains each defect it finds. Volvo wants these reports to be structured and reliable, to explain why a defect matters and to suggest a fix. I will use the previous toolkit as the engineering base. For security settings, however, a report can only explain why a setting matters if we know what the setting does when the car is running. That is where the research part comes from.

The system I want to study is an in-vehicle CAN or CAN FD network where safety-relevant messages are authenticated with AUTOSAR SecOC. To save space, SecOC only sends the last few bits of the freshness counter, and the receiver rebuilds the full value itself. If a receiver misses too many frames, for example while it recovers from bus-off, or loses its counter after a reset or sleep, it can no longer rebuild the value. It then drops authentic messages until the next synchronisation message arrives. So a short disruption on the bus can turn into a much longer period in which a safety-relevant message is unavailable. I call this an authentication outage.

For the threat model, I follow the attacks that have been published on in-vehicle networks. The attacker controls one node on the bus, for example an ECU compromised through the infotainment system or a device on the diagnostic port. It does not have the keys, but it can listen to, inject and replay frames, and it can use CAN's error handling to push a chosen ECU into bus-off a limited number of times. Resets and normal faults are handled in the same way.

The security properties I look at are authenticity, freshness and availability (the outage should stay within a given budget), together with the timeliness of the messages. The mechanisms are SecOC's truncated freshness value and MAC, the number of verification attempts, freshness synchronisation, and bus-off recovery in the CAN stack.

My research questions are:
1. What is the worst-case authentication outage of a secured message after such a disruption?
2. Does this bound hold in a frame-level simulation of the network with fault injection, and how pessimistic is it? If there is time, I would also test some key cases on two boards.
3. With a production-style configuration on a public message set, which messages exceed their budget, and what do a longer freshness value or more frequent synchronisation cost in forgery probability and bus load?
4. When the analysis is used to check the AI defect reports at Volvo, how many wrong claims does it catch, and how much does this cost in the pipeline?

I think this fits MPCSC because the thesis analyses a deployed security mechanism in a distributed real-time embedded system under a clear attacker model, and evaluates it with both security and real-time metrics. The Volvo part then turns the analysis into a check that still gives the right result when the AI component fails.

The work builds on research on attacks on in-vehicle networks and through CAN error handling (for example Checkoway et al. 2011 and Cho and Shin 2016), on SecOC freshness management (for example Rosenstatter et al. 2019), and on CAN response-time analysis (Davis et al. 2007). The full list is in Section 8 of the attachment.

I am also discussing this direction with my company supervisor, Hamed Kiani Savadkoohi. Could you let me know if this works as an MPCSC thesis? I am happy to change anything that does not fit.

Best regards,
Yunfan
