# 给 Risat 的第六版邮件草稿（2026-11-30，未发；先跟 Hamed 确认方向，附件 proposal 还要按这个方向重写）

## 中文稿

主题：Re: MPCSC thesis topic – revised direction

Risat 老师您好，

谢谢您的详细意见。您指出上一版的重心在工具链上，系统层面的工作和安全机制都不够明确，我很认同。我按您的问题重新确定了方向，修改后的说明放在附件里，这里先逐条回答。

**研究的系统**
研究对象是车内网络中使用 AUTOSAR SecOC 的 ECU 和 CAN FD 总线。SecOC 给每条报文加上 MAC 和新鲜度值，用来防止伪造和重放，但它带来两个问题：
- 发送 ECU 要先算出 MAC，报文也会变长，安全关键报文可能因此错过截止时间；
- 常见的配置是一组接收方共用一把密钥，组里任何一个 ECU 被攻陷，都能冒充发送方。

论文研究的是：在所有报文仍然准时的前提下，SecOC 能提供多强的保护，又应该怎样配置。

**具体的系统层面工作**
- 用 4 块 STM32 开发板和 CAN FD 收发器搭一条总线，在板子上实现 SecOC 的发送端和接收端（CMAC 和新鲜度计数器），测量算 MAC 的时间和报文的端到端延迟。
- 把 ECU 计算 MAC 的时间加进 CAN 的响应时间分析，再用实测结果检验分析给出的上界。
- 在此基础上，比较不同的接收方分组和 MAC 长度：每种配置下，哪些 ECU 能冒充哪些报文，报文是否仍然准时。报文数据使用公开的汽车数据集。

**威胁模型、安全性质和安全机制**
- 威胁模型：攻击者通过一个被攻陷的 ECU（例如经由信息娱乐系统等对外接口，已有公开的实车攻击案例），或者通过接在总线上的设备，能够监听、注入和重放报文。被攻陷的 ECU 持有它原本就有的密钥。至于供应商文件被恶意篡改的假设，我同意它缺少证据，这一版不再采用。
- 安全性质：报文的真实性和完整性、新鲜度（防重放），以及安全关键报文按时送达。
- 安全机制：SecOC 的 MAC 和新鲜度值，加上密钥和接收方的分组方式，以及 MAC 长度。

这项工作同时涉及嵌入式实时系统和网络安全：在真实硬件上实现和测量一种安全机制，并在明确的攻击者模型下评估它。

**基于的近期研究**
这一版不以之前那篇论文为基础，主要建立在以下工作上：
- Xu 等 2026（Sensors），SecOC over CAN FD 的配置测试，以及在真实 ECU 上测量的 MAC 计算时间；
- Serag 等的 CAN 安全系统化综述（NDSS 2027），其中指出共享密钥下的内部攻击者是主要的未解决问题；
- Lin 等 2015（IEEE ESL），接收方分组与直接、间接攻击风险的建模；
- Davis 等 2007 的 CAN 响应时间分析，以及 Xie 等 2021 关于 CAN FD 上 MAC 长度与截止时间的工作。

**研究问题**
1. ECU 计算 MAC 的时间对端到端延迟的影响有多大？只看总线的分析会低估多少？
2. 加入 ECU 部分以后，分析给出的上界与板子上测到的最坏情况相比是否安全、有多保守？
3. 在所有报文仍然准时的前提下，通过接收方分组和 MAC 长度，最多能把可被内部攻击者冒充的报文减少到多少？

**和公司题目的关系**
分析结果会做成 Volvo 集成流程中的一项 SecOC 配置检查，结果写进现有的 AI 缺陷报告，对公司也有直接用处。我会把同样的内容发给 Hamed。

请问这个方向是否符合 MPCSC 的要求？如果有需要调整的地方，我很愿意修改。

此致
敬礼

Yunfan

## English version

Subject: Re: MPCSC thesis topic – revised direction

Dear Risat,

Thank you for the detailed feedback. I agree that my previous plan was centred on the toolchain, and that the system-level work and the security mechanisms were not clear. I have reworked the direction around your questions. The revised description is attached, and I answer your points briefly below.

**The system**
The system is the in-vehicle network: ECUs using AUTOSAR SecOC on a CAN FD bus. SecOC adds a MAC and a freshness value to each message to prevent forgery and replay. This has two costs:
- The sending ECU must compute the MAC first, and the frame becomes longer, so safety-critical messages may miss their deadlines.
- A common configuration lets a group of receivers share one key, so any compromised ECU in that group can impersonate the sender.

The thesis studies how much protection SecOC can give while every message still meets its deadline, and how it should be configured to achieve that.

**System-level work**
- Build a CAN FD bus from four STM32 boards and transceivers. Implement the SecOC sender and receiver on the boards (CMAC and freshness counter), and measure MAC computation time and end-to-end message latency.
- Add the ECU's MAC computation time to CAN response-time analysis, and check the resulting bounds against the measurements.
- On this basis, compare receiver groupings and MAC lengths: for each configuration, which ECUs can impersonate which messages, and whether all messages still meet their deadlines. I will use public automotive message sets.

**Threat model, security properties and mechanisms**
- Threat model: The attacker controls a compromised ECU, for example one reached through an external interface such as infotainment (there are published attacks on real vehicles), or a device attached to the bus. The attacker can eavesdrop, inject and replay messages. A compromised ECU holds the keys it was given. I agree that the assumption of malicious supplier files lacks evidence, and I no longer use it.
- Security properties: Authenticity and integrity of messages, freshness (no replay), and timely delivery of safety-critical messages.
- Security mechanisms: SecOC MACs and freshness values, together with how keys and receivers are grouped, and the MAC length.

The work therefore covers both embedded real-time systems and cybersecurity: a security mechanism implemented and measured on real hardware, and evaluated under an explicit attacker model.

**Research it builds on**
This version is not based on the previous thesis. It mainly builds on:
- Xu et al. 2026 (Sensors): configuration testing of SecOC over CAN FD, with MAC timing measured on a real ECU.
- Serag et al. (NDSS 2027): a systematization of CAN security, which names insider attackers under shared keys as a main open problem.
- Lin et al. 2015 (IEEE ESL): receiver grouping, and the risk of direct and indirect attacks.
- Davis et al. 2007 for CAN response-time analysis, and Xie et al. 2021 on MAC length and deadlines on CAN FD.

**Research questions**
1. How much does the ECU's MAC computation add to end-to-end latency, and how much does a bus-only analysis underestimate it?
2. With the ECU part included, are the analytical bounds safe compared with the worst case measured on the boards, and how pessimistic are they?
3. While all messages still meet their deadlines, how far can receiver grouping and MAC length reduce the number of messages an insider can forge?

**Link to the company topic**
The analysis will become a SecOC configuration check in Volvo's integration flow, and its results will feed into the existing AI defect reports, so the work is directly useful to the company. I will share the same description with Hamed.

Could you let me know whether this direction fits MPCSC? I'm happy to adjust anything that doesn't.

Best regards,
Yunfan
