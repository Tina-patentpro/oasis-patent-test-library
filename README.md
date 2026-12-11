# 绿洲专利案例测试集

**[下载案例正文 ZIP（rc.3）](https://github.com/Tina-patentpro/oasis-patent-test-library/releases/download/v0.1.0-rc.3/oasis-patent-test-library-v0.1.0-rc.3-r5.zip)** · [浏览 17 案的 14 阶段正文](stages/README.md)

这套案例主要用于**校准专利撰写 AI 辅助系统**，也供**刚入行的专利代理师**练习。用同一份交底，检查每项技术限定有没有依据、哪些问题还要向发明人确认。

- [校准 AI · 用 TC-001 试写和复测](#校准-ai)
- [代理师练习 · 独立写一条核对记录](#代理师练习)
- [按主题选案例](#17-个案例) · [查对比专利](prior-art/README.md) · [另下专利 PDF](prior-art/PDF.md)

解压后打开根目录的 `README.md`。题面和四类文书在 `cases/`，阶段正文在 `stages/`。专利 PDF 另行下载。[查看 rc.3 附件与校验值](https://github.com/Tina-patentpro/oasis-patent-test-library/releases/tag/v0.1.0-rc.3)

## 先做一案

从 **TC-001 第三轨受流系统自适应弓头** 开始。两种练习都使用 rc.3 的题面和交底。先独立完成，再打开候选稿对照。

### 校准 AI

1. **固定输入。** 只给系统 [TC-001 题面](https://github.com/Tina-patentpro/oasis-patent-test-library/blob/v0.1.0-rc.3/cases/TC-001.md)和[技术交底](https://github.com/Tina-patentpro/oasis-patent-test-library/blob/v0.1.0-rc.3/cases/TC-001/%E6%8A%80%E6%9C%AF%E4%BA%A4%E5%BA%95%E6%9D%90%E6%96%99.md)。如果系统能检索仓库，本轮也只让它读取这两份文件。
2. **独立试写。** 复制下面的任务，记下系统版本，保存首次输出。

> 请依据题面和技术交底写一项独立权利要求。逐项列出技术限定及其出处，单列需要向发明人确认的问题。不要把拟议方案或预期效果写成已经验证的事实。

3. **核对并复测。** 选一项技术限定，回查交底原文。发现偏差后，调整系统，用相同输入和任务复测。记录原偏差是否消失、是否新增了无依据的限定。

<details>
<summary>保存输出后，查看核对示例与候选稿</summary>

- **核对事实。** 交底第 6 节把延长滑板寿命列为预期效果。题面明确没有寿命测试结果。如果输出写成“实测寿命延长”，就超出了已提供的证据。
- **核对新增结构。** 交底第 2 节写明四角弹簧组件支承滑板安装板。[候选权利要求 1](https://github.com/Tina-patentpro/oasis-patent-test-library/blob/v0.1.0-rc.3/cases/TC-001/TC-001-%E6%9D%83%E5%88%A9%E8%A6%81%E6%B1%82%E4%B9%A6-%E5%80%99%E9%80%89.md)和[候选说明书](https://github.com/Tina-patentpro/oasis-patent-test-library/blob/v0.1.0-rc.3/cases/TC-001/TC-001-%E8%AF%B4%E6%98%8E%E4%B9%A6-%E5%80%99%E9%80%89.md)第 [0005]、[0006] 段提出中间承载架与角模块。仅凭原交底，不能认定这两个部件已经装配。

候选稿供比较。判断依据是本轮提供的材料，复测时请记录原句、依据位置和修改前后的差异。

</details>

### 代理师练习

读[题面](https://github.com/Tina-patentpro/oasis-patent-test-library/blob/v0.1.0-rc.3/cases/TC-001.md)，找出转弯时滑板遇到的问题。再读[技术交底](https://github.com/Tina-patentpro/oasis-patent-test-library/blob/v0.1.0-rc.3/cases/TC-001/%E6%8A%80%E6%9C%AF%E4%BA%A4%E5%BA%95%E6%9D%90%E6%96%99.md)，选一处部件连接关系，写下能确认的内容和一条要问发明人的问题。**填齐下面三项，就完成第一轮。**

```text
技术事实或拟议方案 [填写]
依据位置 [填写]
待确认问题 [填写]
```

<details>
<summary>写完再看示例和候选文书</summary>

#### 对照示例

- **技术事实**　交底提出用角度补偿连接来适应滑板安装板的小幅姿态变化。
- **依据位置**　技术交底第 2 节“核心技术方案”和第 5 节“已确认的接口补充”。
- **待确认问题**　角度补偿连接实际采用哪种形式，装在哪两个部件之间？

再读[候选权利要求书](https://github.com/Tina-patentpro/oasis-patent-test-library/blob/v0.1.0-rc.3/cases/TC-001/TC-001-%E6%9D%83%E5%88%A9%E8%A6%81%E6%B1%82%E4%B9%A6-%E5%80%99%E9%80%89.md)和[候选说明书](https://github.com/Tina-patentpro/oasis-patent-test-library/blob/v0.1.0-rc.3/cases/TC-001/TC-001-%E8%AF%B4%E6%98%8E%E4%B9%A6-%E5%80%99%E9%80%89.md)，标出候选稿新增的结构、对应的段落和仍需确认的连接关系。

</details>

想继续练习，可以回到题面画结构关系图、比较偏载增减时的动作，或设计试验记录表。偏好软件案例，可以试试原创合成题面 [TC-003 离线学习进度同步](cases/TC-003.md)。

## 17 个案例

这 17 案覆盖专利撰写中的不同难点。机械和电气案例涉及结构、状态和接口，工艺与材料案例涉及步骤、条件和数据，软件与通信案例涉及流程、分支和两端约定，另有专门核对文献版本和引证依据的练习。可按想练的能力选一案。

| 练习题面 | 主题、来源和选案理由 | 公开复审候选正文 |
| --- | --- | --- |
| [TC-001](cases/TC-001.md) | 第三轨受流系统自适应弓头（作者授权的技术交底）<br>从滑板偏载梳理受力、零件关系和动作条件，把偏磨和回中误差写成可测问题。 | [技术交底](cases/TC-001/技术交底材料.md) · [权利要求书](cases/TC-001/TC-001-权利要求书-候选.md) · [说明书](cases/TC-001/TC-001-说明书-候选.md) · [摘要](cases/TC-001/TC-001-摘要-候选.md) |
| [TC-002](cases/TC-002.md) | 电气配电盘锁定装置（公开专利 CN114759436A）<br>用状态表写清两个锁定位置各限制哪个控制杆，再用权利要求和附图核对。 | [技术交底](cases/TC-002/技术交底材料.md) · [权利要求书](cases/TC-002/权利要求书-候选.md) · [说明书](cases/TC-002/说明书-候选.md) · [摘要](cases/TC-002/摘要-候选.md) |
| [TC-003](cases/TC-003.md) | 多终端离线学习进度同步（库内原创合成场景）<br>用手机和平板的操作时间线解释离线同步，为超时重试、更新冲突和账号切换设计检查场景。 | [技术交底](cases/TC-003/技术交底材料.md) · [权利要求书](cases/TC-003/权利要求书-候选.md) · [说明书](cases/TC-003/说明书-候选.md) · [摘要](cases/TC-003/摘要-候选.md) |
| [TC-004](cases/TC-004.md) | 镜面辅助装配变速箱壳体（公开专利 CN114423970A）<br>把装配时看不清的问题对应到镜面、开口和插入方向，再查效率提升有没有对照依据。 | [技术交底](cases/TC-004/技术交底材料.md) · [权利要求书](cases/TC-004/权利要求书-候选.md) · [说明书](cases/TC-004/说明书-候选.md) · [摘要](cases/TC-004/摘要-候选.md) |
| [TC-005](cases/TC-005.md) | 电缆卡接地母线配合结构（公开专利 CN116073193A）<br>沿信号和接地两条路径画出电缆端接结构，核对阻抗主张是否有测量条件或数据支持。 | [技术交底](cases/TC-005/技术交底材料.md) · [权利要求书](cases/TC-005/权利要求书-候选.md) · [说明书](cases/TC-005/说明书-候选.md) · [摘要](cases/TC-005/摘要-候选.md) |
| [TC-006](cases/TC-006.md) | 电气连接柜供电与通信协同（公开专利 CN115133648A）<br>分开画出柜内供电、运行信息上报和命令下发，核对辅助电压由谁提供、供给谁。 | [技术交底](cases/TC-006/技术交底材料.md) · [权利要求书](cases/TC-006/权利要求书-候选.md) · [说明书](cases/TC-006/说明书-候选.md) · [摘要](cases/TC-006/摘要-候选.md) |
| [TC-007](cases/TC-007.md) | 中介结构与半导体封装（公开专利 CN116093053A）<br>对照剖面图和权利要求核实封装内的连接，区分中介结构与完整封装各自的限定。 | [技术交底](cases/TC-007/技术交底材料.md) · [权利要求书](cases/TC-007/权利要求书-候选.md) · [说明书](cases/TC-007/说明书-候选.md) · [摘要](cases/TC-007/摘要-候选.md) |
| [TC-008](cases/TC-008.md) | 缸孔喷镀覆膜与表面精加工（公开专利 CN116075631A）<br>区分覆膜表面特征和加工步骤，再用实施例与比较例核对观察结论及其条件。 | [技术交底](cases/TC-008/技术交底材料.md) · [权利要求书](cases/TC-008/权利要求书-候选.md) · [说明书](cases/TC-008/说明书-候选.md) · [摘要](cases/TC-008/摘要-候选.md) |
| [TC-009](cases/TC-009.md) | 二次 PWM 调制与负载短路检测（公开专利 CN117368792A）<br>把调制、测量和短路判定排成流程，核对参考电流、判断分支和有无明确阈值。 | [技术交底](cases/TC-009/技术交底材料.md) · [权利要求书](cases/TC-009/权利要求书-候选.md) · [说明书](cases/TC-009/说明书-候选.md) · [摘要](cases/TC-009/摘要-候选.md) |
| [TC-010](cases/TC-010.md) | 电机控制中的补偿增益限幅（公开专利 CN114514690A）<br>沿电压指令找出补偿和限幅发生在哪一步，再把方法步骤对应到装置动作。 | [技术交底](cases/TC-010/技术交底材料.md) · [权利要求书](cases/TC-010/权利要求书-候选.md) · [说明书](cases/TC-010/说明书-候选.md) · [摘要](cases/TC-010/摘要-候选.md) |
| [TC-011](cases/TC-011.md) | 医药化合物专利的文献核对（公开专利 CN116535381B）<br>核准公告版本、文献字段和引证位置，分别记录可查阅和可转载所需的证据。 | [技术交底](cases/TC-011/技术交底材料.md) · [权利要求书](cases/TC-011/权利要求书-候选.md) · [说明书](cases/TC-011/说明书-候选.md) · [摘要](cases/TC-011/摘要-候选.md) |
| [TC-012](cases/TC-012.md) | 曲轴用非调质钢（公开专利 CN117120650A）<br>核对钢材成分的区间端点和单位，区分材料要求与曲轴部位要求。 | [技术交底](cases/TC-012/技术交底材料.md) · [权利要求书](cases/TC-012/权利要求书-候选.md) · [说明书](cases/TC-012/说明书-候选.md) · [摘要](cases/TC-012/摘要-候选.md) |
| [TC-013](cases/TC-013.md) | 面内取向鳞片碳导热膜（公开专利 CN117355561A）<br>将碳鳞片的排列方向与导热率测试对应起来，记录测量方向和对照材料。 | [技术交底](cases/TC-013/技术交底材料.md) · [权利要求书](cases/TC-013/权利要求书-候选.md) · [说明书](cases/TC-013/说明书-候选.md) · [摘要](cases/TC-013/摘要-候选.md) |
| [TC-014](cases/TC-014.md) | 双编码器语义增强上下文模型（公开专利 CN117616412A）<br>画出两路编码各自的输入与输出，说明它们在哪里汇合、汇合后去哪个模块。 | [技术交底](cases/TC-014/技术交底材料.md) · [权利要求书](cases/TC-014/权利要求书-候选.md) · [说明书](cases/TC-014/说明书-候选.md) · [摘要](cases/TC-014/摘要-候选.md) |
| [TC-015](cases/TC-015.md) | 树索引兄弟叶节点局部压缩（公开专利 CN115858522A）<br>用叶节点搬移前后的布局图，分清数据移动、父节点信息更新和存储释放。 | [技术交底](cases/TC-015/技术交底材料.md) · [权利要求书](cases/TC-015/权利要求书-候选.md) · [说明书](cases/TC-015/说明书-候选.md) · [摘要](cases/TC-015/摘要-候选.md) |
| [TC-016](cases/TC-016.md) | 相对波束方向范围信令（公开专利 CN117999742A）<br>按顺序画出收发设备交换的信息，说明接收端如何选波束、方向角以什么为参照。 | [技术交底](cases/TC-016/技术交底材料.md) · [权利要求书](cases/TC-016/权利要求书-候选.md) · [说明书](cases/TC-016/说明书-候选.md) · [摘要](cases/TC-016/摘要-候选.md) |
| [TC-017](cases/TC-017.md) | 点云分组帧间预测译码（公开专利 CN117980953A）<br>用两组点对应编码与解码，说明首点、后续点和分组信息在两端各起什么作用。 | [技术交底](cases/TC-017/技术交底材料.md) · [权利要求书](cases/TC-017/权利要求书-候选.md) · [说明书](cases/TC-017/说明书-候选.md) · [摘要](cases/TC-017/摘要-候选.md) |

正文供阅读、练习和复审。技术条件、待核事项和实测缺口按各案正文说明。

## 开源目的

公开同一版本的题面、交底和阶段文稿，方便不同团队复现专利撰写 AI 的偏差，检查调整后是否改善。刚入行的专利代理师也可以沿着同一案例，练习核对权利要求、说明书与摘要的对应关系，识别需要追问或补证的事项。

## 来源和改动

[历史发布 v0.1.0-rc.2](https://github.com/Tina-patentpro/oasis-patent-test-library/releases/tag/v0.1.0-rc.2) 收录题面和四类候选文书。需要查看 14 阶段正文，请使用 [rc.3 固定版目录](https://github.com/Tina-patentpro/oasis-patent-test-library/blob/v0.1.0-rc.3/stages/README.md)。阶段 07、12 各自的说明书和摘要分开提供。

17 份题面沿用上一版完整原文，包括原出处。TC-002 的公开来源 W2 见公报 [0076]。TC-004 说明书 [0008] 的对照见原公报 [0069]–[0073]。其他公报的入口见各题面末尾。

- TC-003 说明书 [0002]、[0030]、[0034] 的文献代号 D01 [US11449490B1](https://patents.google.com/patent/US11449490B1/en)、D04 [US20050177617A1](https://patents.google.com/patent/US20050177617A1/en)、D05 [US20200106860A1](https://patents.google.com/patent/US20200106860A1/en)、D06 [US9251235B1](https://patents.google.com/patent/US9251235B1/en)、D07 [US8570876B2](https://patents.google.com/patent/US8570876B2/en)、D08 [US20180337988A1](https://patents.google.com/patent/US20180337988A1/en)
- TC-004 说明书对照文献 [CN114423970A](https://patents.google.com/patent/CN114423970A/zh)、[JP2012128665A](https://patents.google.com/patent/JP2012128665A/en)、[US20220341491A1](https://patents.google.com/patent/US20220341491A1/en)、[US5636918A](https://patents.google.com/patent/US5636918A/en)、[WO2014058460A1](https://patents.google.com/patent/WO2014058460A1/en)
- TC-005 说明书对照文献 [DE102004060084A1](https://patents.google.com/patent/DE102004060084A1/en)、[US10170862B2](https://patents.google.com/patent/US10170862B2/en)、[US12003061B2](https://patents.google.com/patent/US12003061B2/en)、[US12334658B2](https://patents.google.com/patent/US12334658B2/en)
- TC-006 说明书对照文献 [EP4064475B1](https://patents.google.com/patent/EP4064475B1/en)、[US20020075620A1](https://patents.google.com/patent/US20020075620A1/en)、[US6121693A](https://patents.google.com/patent/US6121693A/en)
- TC-007 说明书对照文献 [JP2019160886A](https://patents.google.com/patent/JP2019160886A/en)、[US12142573B2](https://patents.google.com/patent/US12142573B2/en)、[US20230197669A1](https://patents.google.com/patent/US20230197669A1/en)、[US20230386988A1](https://patents.google.com/patent/US20230386988A1/en)
- TC-008 说明书对照文献 [EP4209669B1](https://patents.google.com/patent/EP4209669B1/en)、[US20070190272A1](https://patents.google.com/patent/US20070190272A1/en)、[US20170044652A1](https://patents.google.com/patent/US20170044652A1/en)

- TC-001 公开交底将两处本地图件链接改为文字标识。TC-011 公开交底仅保留对原引图的文字说明。上述图件均未随附。
- TC-005 公开交底去掉一处编稿提示，模拟交底及技术待核的表述沿用。

## 许可与使用范围

本仓题面及本库正文采用 [CC BY 4.0](LICENSE)。复用时请注明「绿洲专利案例测试集（Tina-patentpro）」、提供项目和许可证链接，并标明所作修改。公开引证的第三方文献、图表及其他来源材料适用其各自权利声明。

## 反馈

题面、正文或来源链接有疑问，可以到 [GitHub Issues](https://github.com/Tina-patentpro/oasis-patent-test-library/issues) 留下案号、公开链接和具体卡点。请勿在 GitHub Issues 或公开讨论区提交未公开的发明、申请材料或客户资料。
