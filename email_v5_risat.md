# 给 Risat（中文稿，第五版）

Risat 您好，

谢谢您对我上一版题目提的问题。我重新想了题目，新的说明在附件里。简单说：

**背景：** 现在越来越多的车用 AUTOSAR SecOC 给 CAN 报文做认证，让接入总线的攻击者没法伪造或重放报文。2023 年，有小偷从一辆车的车灯线路接入 CAN 总线，注入伪造的钥匙报文，把车开走了。但 CAN 是一条共享、带宽很小的总线。加了认证，每条报文都变长，收发两端的 ECU 每条报文都要算一次 MAC，而车上很多报文有严格的截止时间，比如刹车和转向相关的报文。Volvo 的集成团队在 CI 关口里检查 ARXML 系统描述，这些描述里也包括 SecOC 的设置。关口检查的是配置文件，判断不了一个 SecOC 改动会不会让总线上的报文迟到。

**要解决的问题：** 一个 SecOC 配置会不会让 CAN 或 CAN FD 总线上的某条报文错过截止时间？在所有报文仍然准时的前提下，MAC 最长能用多长？

**研究什么：** 我会用四块单片机开发板搭一条小的 CAN 和 CAN FD 总线，作为实验台，研究加了认证的报文最坏要多久才能送到：这段时间里 ECU 算 MAC、在 ECU 里排队和在总线上传输各占多少，什么时候 ECU 这部分会让一条按总线分析是准时的报文迟到，以及把 ECU 这部分算进去以后，响应时间分析能不能准确预测。攻击者可以读取和发送总线上的任意帧。在同一个实验台上，我会验证我实现的 SecOC 式认证能拒绝伪造和重放的帧，并测量不同 MAC 长度在安全和时间余量之间怎么取舍。分析方法在实验台上检验过以后，会做成 Volvo CI 关口里的一项 SecOC 检查，用 Volvo 自己网络和 ECU 的参数来算；检查结果也会写进公司 AI 组件生成的 SecOC 缺陷报告里。

**价值：** 加了认证却让关键报文迟到的改动，在进到车里之前就能被发现，这既关系网络安全，也关系功能安全。工程师在选 SecOC 设置之前，就能看到每种设置在时间上的代价。CI 关口也能按一个改动对总线时序的影响来判断它。

如果您方便，能否约 15 到 20 分钟当面聊一下？我想听听您觉得这个方向是否符合 MPCSC，以及您会怎么调整。

此致
云帆

---

# English (send this one)

**Subject:** Re: MPCSC thesis topic (Volvo Cars), revised proposal

Dear Risat,

Thank you for your questions on my first proposal. I have reworked the topic, and the revised description is attached. In short:

**Background.** Cars increasingly authenticate their CAN messages with AUTOSAR SecOC, so that an attacker who reaches the bus cannot forge or replay them. In 2023, thieves reached the CAN bus of a car through its headlight wiring and injected a fake key message to drive it away. CAN, however, is a shared bus with little bandwidth. Authentication makes every message longer, the sending and receiving ECUs compute a MAC for every message, and many messages, such as those of braking and steering functions, have hard deadlines. Volvo's Integration and Release team checks ARXML system descriptions in a CI gate, and these descriptions include the SecOC settings. The gate checks the configuration file, but it cannot tell whether a SecOC change will make messages on the bus arrive too late.

**Problem.** Will a SecOC configuration make any message on a CAN or CAN FD bus miss its deadline, and how long can the MAC be while every message stays on time?

**What I will study.** I will build a small CAN and CAN FD bus from four microcontroller boards and use it as a testbed for the worst-case delivery time of authenticated messages: how the delay divides between computing the MAC in the ECU, queuing in the ECU and transmission on the bus, when the ECU's part makes a message late that bus-only analysis says is on time, and whether response-time analysis predicts the delay once the ECU's part is included. The attacker can read and send any frame on the bus. On the same testbed, I check that my SecOC-style authentication rejects forged and replayed frames, and I measure how each MAC length trades security against timing margin. After the analysis has been checked on the testbed, it goes into Volvo's CI gate as a SecOC check that uses the parameters of Volvo's own network and ECUs, and its results fill the SecOC defect reports from the company's AI component.

**Value.** A change that adds authentication but makes a critical message late is caught before it reaches a car, which matters for both security and safety. Engineers can see what each SecOC setting costs in timing before they choose it. The gate can then judge a change by its effect on the timing of the bus.

If it suits you, could we meet for 15 to 20 minutes? I would like to hear your view on whether this direction fits MPCSC and what you would change.

Best regards,
Yunfan Zhang
