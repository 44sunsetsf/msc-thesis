# 论文 proposal（给 Risat 的版本，v9，中文稿）

> 2026-11-30。突出系统和安全部分。和给公司的版本是**同一篇论文、同一个范围、同一个时间表**，只是侧重点不同。英文正式版等两边确认后再翻译。

---

## 暂定题目

**中文：** 车载 CAN 网络中 SecOC 认证中断的最坏情况分析，及其在可靠的 ARXML 集成检查中的应用

**英文：** Bounding SecOC Authentication Outages in In-Vehicle CAN Networks and Enforcing Them in Dependable ARXML Integration Checks

---

## 1. 问题

车内安全相关报文用 AUTOSAR SecOC 认证。为节省报文空间，SecOC 在 CAN 上只发送新鲜度计数器的最低几位，接收方依靠自己保存的状态重建完整的值。AUTOSAR 为 CAN 规定的 Profile 3 只发送 4 位新鲜度值和 28 位 MAC，公开资料显示量产车（例如丰田）的安全报文统一使用这种布局。

接收方一旦因为 bus-off、复位或睡眠漏收了足够多的帧，就无法重建计数器。此后它会把真报文当作无效帧丢弃，直到下一次同步报文到来。在这段**认证中断**期间，安全报文不可用。

引发中断不需要任何密钥：按 CAN 规则利用错误处理机制，就能把一个 ECU 推入 bus-off，这类攻击已有多篇公开研究。AUTOSAR 现行规范只有周期性的同步，接收方不能主动请求同步；bus-off 之后多久恢复，又由另一个模块（CanSM）的可配置参数决定。

目前缺少一种方法，能在设计阶段回答：**某个安全报文在最坏情况下会有多长时间无法被认证？**

## 2. 系统

- **网络：** 一条 CAN 或 CAN FD 总线，固定优先级仲裁，周期性报文，截止时间不超过周期。
- **安全机制：** 每个受保护的 PDU 各自配置：
  - 截短新鲜度位数 λ；
  - 截短 MAC 位数 ℓ；
  - 验证重试次数 R。
- **新鲜度管理：** 覆盖 AUTOSAR 附录中的两种计数器做法：(a) 单计数器；(b) 主从同步（Profile 3）。
- **故障恢复：** 控制器先按 ISO 11898-1 等待总线空闲，再按 CanSM 配置的两级等待时间重新启动。
- **集成流程：** 上述参数全部定义在 ARXML 中。Volvo Cars 的集成流水线在 ARXML 进入集成分支前，用确定性规则检查它，并由 AI 组件生成缺陷报告。

## 3. 威胁模型

- **攻击者能做的：**
  - 控制总线上的一个节点，例如经信息娱乐系统攻入的 ECU，或者接在诊断口上的设备；
  - 监听、注入、重放和延迟报文；
  - 按 CAN 规则把指定 ECU 推入 bus-off，并可以重复这样做。
- **攻击者不能做的：** 没有目标 PDU 的密钥，只能靠猜测伪造 MAC。
- **故障：** ECU 复位、睡眠唤醒和总线错误与攻击的效果相同，统一处理。
- **不在范围内：** 持有同组密钥的内部节点伪造报文、物理层攻击、密钥分发。
- **集成流程中的 AI 组件：** 不把它当作攻击者，而当作一个**可能出错的部件**：可能输出无效内容、编造数值，或者不可用。

## 4. 安全和可靠性性质

1. **真实性：** 每个 PDU 的单帧伪造概率不超过上限 ε。由于接收方最多用 R+1 个候选新鲜度值验证同一帧，这个概率约为 (R+1)·2⁻ˡ。
2. **新鲜度：** 重放的旧帧不被接受。
3. **可用性：** 接收方重新接入总线以后，到再次接受该 PDU 的真帧为止的时间（认证中断时间），不超过预算 Bᵢ。
4. **时效性：** 每条报文满足截止时间。
5. **检查流程的可靠性：** 通过还是失败，只由确定性规则决定；AI 组件出错或不可用时，检查结论和交付时间不受影响。

## 5. 研究问题

- **RQ1（分析）：** 接收方离线一段时间后，某个受保护 PDU 的认证中断最坏有多长？上界表示成以下量的函数：λ、R、同步方式与周期、CanSM 恢复参数，以及数据帧和同步帧的最坏响应时间。
- **RQ2（验证）：** 这个上界在真实的 CAN FD 总线上是否安全，有多保守？场景包括单次离线、重复 bus-off、复位和高负载。
- **RQ3（配置空间）：** 在公开车载报文集上采用量产车式的统一配置时，哪些安全报文的中断会超出预算？以下三种改进手段各自在可用性、伪造概率和总线负载之间怎样取舍？
  - 增加截短新鲜度位数；
  - 缩短同步周期；
  - 让接收方按需请求同步。
- **RQ4（集成）：** 把 RQ1 的分析做成集成流水线中的确定性检查，并让 AI 缺陷报告里的定量内容全部来自分析、经过验证，能否在 AI 组件出错或不可用时，仍然给出正确、一致的检查结论？

## 6. 方法

1. **分析（RQ1）：** 把一次离线拆成四段：
   - 离线时长；
   - 期间漏收的帧数；
   - 能否靠截短新鲜度值自行重建计数器；
   - 不能重建时等待同步的最长时间。

   用经典的 CAN 响应时间分析计算数据帧和同步帧的最坏响应时间；CanSM 两级恢复引起的重复中断单独分析。
2. **验证（RQ2）：**
   - **模拟器：** 用 Python 按 AUTOSAR 规范实现两种新鲜度做法，配一个帧级的总线模型。
   - **硬件：** 4 块带 FDCAN 的 STM32 开发板组成的 CAN FD 总线。离线通过停止控制器或软件复位来模拟；用逻辑分析仪测量从重新接入到第一次接受真帧的时间。
3. **评估（RQ3）：**
   - 报文集用 SAE 基准，以及其他公开的车载报文集；
   - 中断预算没有公开数据，按"周期的倍数"做参数扫描；
   - 指标：超预算的报文数、最坏中断时间、伪造概率、总线负载、最坏响应时间。
4. **集成（RQ4）：**
   - 在 Volvo 现有的 ARXML 检查工具里加入 SecOC 和 CanSM 规则；
   - AI 报告采用固定结构，每个字段在发布前都做验证；
   - 建议的配置修改先用分析和规则重新检查，再写进报告；
   - 模型输出无效或不可用时，退回只含规则结果的报告。
   - 评估：用人为植入缺陷的样例和真实缺陷案例，测量检出率、字段正确率、多次运行的一致性，以及出错时能否平稳退回。

## 7. 为什么符合 MPCSC

MPCSC 要求论文针对计算机系统或系统层面网络安全中的实质问题，并设计、分析或改进一个系统或机制。本论文：
- 在明确的攻击者模型下，对一个分布式实时嵌入式系统中已部署的安全机制做最坏情况分析，并通过系统实验验证；
- 评估同时使用安全指标（伪造概率、认证中断时间）和实时指标（响应时间、截止时间）；
- 把分析落实为集成流程中的一个可靠检查机制，在其中一个部件（AI）可能出错的前提下，保证检查结论正确。

它把实时系统的最坏情况分析、容错恢复与网络安全中的可用性结合在一起。

## 8. 基于的研究

- AUTOSAR SecOC 规范（R24-11）中的新鲜度管理；
- 关于 SecOC 计数器同步的研究（Rosenstatter 等，PRDC 2019；Zelle 和 Gürgens，2021）；
- 利用 CAN 错误处理机制发动攻击的研究（Cho 和 Shin，CCS 2016；Serag 等，NDSS 2027）；
- CAN 响应时间分析（Davis 等，2007）；
- SecOC 在 CAN FD 上的配置与测试（Xu 等，2026）。

## 9. 交付物

1. 认证中断上界的分析和开源计算工具；
2. 模拟器和硬件测量结果；
3. 公开报文集上的配置评估；
4. 集成进 Volvo 检查工具的 SecOC/CanSM 规则，以及结构化、可验证、能平稳降级的 AI 缺陷报告（不公开，只在 Volvo 内部使用）。

## 10. 时间计划（2027 年 1–5 月，20 周）

| 周 | 研究部分 | 集成部分（Volvo） |
|---|---|---|
| 1–3 | RQ1 模型和推导 | 熟悉检查工具，收集缺陷案例，设计报告结构 |
| 4–8 | 模拟器、硬件验证（RQ2） | 结构化生成、字段验证、降级机制 |
| 9–11 | 报文集评估（RQ3） | 修改建议的验证，CI 集成 |
| 12–14 | 把分析做成检查规则 | SecOC/CanSM 规则接入，评估（RQ4） |
| 15–16 | 余量 | 稳健性评估，工程师反馈 |
| 17–20 | 写论文 | 写论文 |

2026 年 12 月：先用两块开发板做两周试验，并读完相关规范和文献。

## 11. 主要风险

- **新鲜度管理由各车企自己实现。** 按 AUTOSAR 附录的两种做法建模，实现相关的部分当作参数。
- **中断预算没有公开数据。** 做参数扫描，并在论文中说明依据。
- **硬件进度。** 模拟器验证是主线，硬件验证作为补充。

## 参考文献

- AUTOSAR. Specification of Secure Onboard Communication, CP R24-11; Specification of Secure Onboard Communication Protocol, FO R24-11; Specification of CAN State Manager, CP R24-11.
- T. Rosenstatter, C. Sandberg, T. Olovsson. Extending AUTOSAR's Counter-based Solution for Freshness of Authenticated Messages in Vehicles. PRDC 2019.
- D. Zelle, S. Gürgens. BusCount: A Provable Replay Protection Solution for Automotive CAN Networks. Security and Communication Networks, 2021.
- K.-T. Cho, K. G. Shin. Error Handling of In-vehicle Networks Makes Them Vulnerable. ACM CCS 2016.
- S. Serag et al. SoK: Kicking CAN Down the Road. Systematizing CAN Security Knowledge. NDSS 2027.
- R. Davis, A. Burns, R. Bril, J. Lukkien. Controller Area Network (CAN) Schedulability Analysis: Refuted, Revisited and Revised. Real-Time Systems, 2007.
- Y. Xu, C. Wang, M. Ma. CAST-SecOC: A Configuration-Aware Multidimensional Testing Method for AUTOSAR SecOC over CAN FD. Sensors, 2026.
- A. Nasser, D. Ma, P. Muralidharan. An Approach for Building Security Resilience in AUTOSAR Based Safety Critical Systems. Journal of Cyber Security and Mobility, 2017.
