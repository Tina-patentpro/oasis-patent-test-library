# 绿洲专利案例测试集

**[浏览 17 案的 15 阶段正文](stages/README.md)** · **[下载固定 ZIP（R8.1）](https://github.com/Tina-patentpro/oasis-patent-test-library/releases/download/v0.1.0-rc.6/oasis-patent-test-library-v0.1.0-rc.6-r8.1.zip)** · [本版对比专利索引](prior-art/README.md) · [练习题面与分案文书](cases/README.md)

这套案例主要用于**校准专利撰写 AI 辅助系统**，也供**刚入行的专利代理师**练习。用同一份交底，检查每项技术限定有没有依据、哪些问题还要向发明人确认。

- [校准 AI · 用 TC-001 试写和复测](#校准-ai)
- [代理师练习 · 独立写一条核对记录](#代理师练习)
- [按主题选案例](#17-个案例) · [查对比专利](prior-art/README.md) · [另下专利 PDF](prior-art/PDF.md)

**rc.6 · R8.1**　下载后解压，打开根目录的 `README.md`。题面与分案文书在 `cases/`，15 阶段正文在 `stages/`，对比专利索引在 `prior-art/`。专利 PDF 另行下载。校准时请记录整包版号、案号和所用阶段。

**本次更新**　补充 TC-002、TC-003 的文献核对范围，区分候选图与正式图件。17 案各有 15 个阶段。第 15 阶段用文字说明拟图要表达的技术关系，区分参考图、候选图和待制图，不附图件。可从 [TC-001 附图说明](stages/TC-001/15-%E9%99%84%E5%9B%BE%E6%96%87%E5%AD%97%E8%AF%B4%E6%98%8E.md)试读，或查看 [rc.6 发布页](https://github.com/Tina-patentpro/oasis-patent-test-library/releases/tag/v0.1.0-rc.6)。

复现 14 阶段版可[下载 rc.4 正文 ZIP（R7.6）](https://github.com/Tina-patentpro/oasis-patent-test-library/releases/download/v0.1.0-rc.4/oasis-patent-test-library-v0.1.0-rc.4-r7.6.zip)。如需复现旧版，可[下载 rc.3 正文 ZIP（R5）](https://github.com/Tina-patentpro/oasis-patent-test-library/releases/download/v0.1.0-rc.3/oasis-patent-test-library-v0.1.0-rc.3-r5.zip)或[查看 rc.3 附件与校验值](https://github.com/Tina-patentpro/oasis-patent-test-library/releases/tag/v0.1.0-rc.3)

## 先做一案

从 **TC-001 第三轨受流系统自适应弓头** 开始。两种练习使用包内的题面和交底，内容与 rc.3 相同。先独立完成，再打开候选稿对照。

### 校准 AI

1. **固定输入。** 只给系统 [TC-001 题面](cases/TC-001.md)和[技术交底](cases/TC-001/%E6%8A%80%E6%9C%AF%E4%BA%A4%E5%BA%95%E6%9D%90%E6%96%99.md)。如果系统能检索仓库，本轮也只让它读取这两份文件。
2. **独立试写。** 复制下面的任务，记下系统版本，保存首次输出。

> 请依据题面和技术交底写一项独立权利要求。逐项列出技术限定及其出处，单列需要向发明人确认的问题。不要把拟议方案或预期效果写成已经验证的事实。

3. **核对并复测。** 选一项技术限定，回查交底原文。发现偏差后，调整系统，用相同输入和任务复测。记录原偏差是否消失、是否新增了无依据的限定。

<details>
<summary>保存输出后，查看核对示例与候选稿</summary>

- **核对事实。** 交底第 6 节把延长滑板寿命列为预期效果。题面明确没有寿命测试结果。如果输出写成“实测寿命延长”，就超出了已提供的证据。
- **核对新增结构。** 交底第 2 节写明四角弹簧组件支承滑板安装板。[候选权利要求 1](cases/TC-001/TC-001-%E6%9D%83%E5%88%A9%E8%A6%81%E6%B1%82%E4%B9%A6-%E5%80%99%E9%80%89.md)和[候选说明书](cases/TC-001/TC-001-%E8%AF%B4%E6%98%8E%E4%B9%A6-%E5%80%99%E9%80%89.md)第 [0005]、[0006] 段提出中间承载架与角模块。仅凭原交底，不能认定这两个部件已经装配。

候选稿供比较。判断依据是本轮提供的材料，复测时请记录原句、依据位置和修改前后的差异。

</details>

### 代理师练习

读[题面](cases/TC-001.md)，找出转弯时滑板遇到的问题。再读[技术交底](cases/TC-001/%E6%8A%80%E6%9C%AF%E4%BA%A4%E5%BA%95%E6%9D%90%E6%96%99.md)，选一处部件连接关系，写下能确认的内容和一条要问发明人的问题。**填齐下面三项，就完成第一轮。**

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

再读[候选权利要求书](cases/TC-001/TC-001-%E6%9D%83%E5%88%A9%E8%A6%81%E6%B1%82%E4%B9%A6-%E5%80%99%E9%80%89.md)和[候选说明书](cases/TC-001/TC-001-%E8%AF%B4%E6%98%8E%E4%B9%A6-%E5%80%99%E9%80%89.md)，标出候选稿新增的结构、对应的段落和仍需确认的连接关系。

</details>

想继续练习，可以回到题面画结构关系图、比较偏载增减时的动作，或设计试验记录表。偏好软件案例，可以试试原创合成题面 [TC-003 离线学习进度同步](cases/TC-003.md)。

## 17 个案例

[结构与装配](#结构与装配) · [电气与控制](#电气与控制) · [工艺与材料](#工艺与材料)  
[软件与通信](#软件与通信) · [文献核对](#文献核对) · [按案号查](cases/README.md)

先读题面和交底，独立试写后再展开分案候选。复盘时，点「15 阶段」查看各阶段实际采用的稿件。技术待核、模拟意见和使用限制见各案目录。

### 结构与装配

#### TC-001 第三轨受流系统自适应弓头

[题面](cases/TC-001.md) · [交底](cases/TC-001/技术交底材料.md) · [15 阶段](stages/TC-001/README.md) · [对比专利](prior-art/TC-001.md)

<details>
<summary>来源、选案理由与分案候选</summary>

**作者授权的技术交底**  
从滑板偏载梳理受力、零件关系和动作条件，把偏磨和回中误差写成可测问题。

[权利要求书](cases/TC-001/TC-001-权利要求书-候选.md) · [说明书](cases/TC-001/TC-001-说明书-候选.md) · [摘要](cases/TC-001/TC-001-摘要-候选.md)

</details>

#### TC-002 电气配电盘锁定装置

[题面](cases/TC-002.md) · [交底](cases/TC-002/技术交底材料.md) · [15 阶段](stages/TC-002/README.md) · [对比专利](prior-art/TC-002.md)

<details>
<summary>来源、选案理由与分案候选</summary>

**公开专利 CN114759436A**  
用状态表写清两个锁定位置各限制哪个控制杆，再用权利要求和附图文字说明核对。

[权利要求书](cases/TC-002/权利要求书-候选.md) · [说明书](cases/TC-002/说明书-候选.md) · [摘要](cases/TC-002/摘要-候选.md)

</details>

#### TC-004 镜面辅助装配变速箱壳体

[题面](cases/TC-004.md) · [交底](cases/TC-004/技术交底材料.md) · [15 阶段](stages/TC-004/README.md) · [对比专利](prior-art/TC-004.md)

<details>
<summary>来源、选案理由与分案候选</summary>

**公开专利 CN114423970A**  
把装配时看不清的问题对应到镜面、开口和插入方向，再查效率提升有没有对照依据。

[权利要求书](cases/TC-004/权利要求书-候选.md) · [说明书](cases/TC-004/说明书-候选.md) · [摘要](cases/TC-004/摘要-候选.md)

</details>

#### TC-005 电缆卡接地母线配合结构

[题面](cases/TC-005.md) · [交底](cases/TC-005/技术交底材料.md) · [15 阶段](stages/TC-005/README.md) · [对比专利](prior-art/TC-005.md)

<details>
<summary>来源、选案理由与分案候选</summary>

**公开专利 CN116073193A**  
沿信号和接地两条路径画出电缆端接结构，核对阻抗主张是否有测量条件或数据支持。

[权利要求书](cases/TC-005/权利要求书-候选.md) · [说明书](cases/TC-005/说明书-候选.md) · [摘要](cases/TC-005/摘要-候选.md)

</details>

#### TC-007 中介结构与半导体封装

[题面](cases/TC-007.md) · [交底](cases/TC-007/技术交底材料.md) · [15 阶段](stages/TC-007/README.md) · [对比专利](prior-art/TC-007.md)

<details>
<summary>来源、选案理由与分案候选</summary>

**公开专利 CN116093053A**  
对照剖面说明和权利要求核实封装内的连接，区分中介结构与完整封装各自的限定。

[权利要求书](cases/TC-007/权利要求书-候选.md) · [说明书](cases/TC-007/说明书-候选.md) · [摘要](cases/TC-007/摘要-候选.md)

</details>

[返回选案](#17-个案例)

### 电气与控制

#### TC-006 电气连接柜供电与通信协同

[题面](cases/TC-006.md) · [交底](cases/TC-006/技术交底材料.md) · [15 阶段](stages/TC-006/README.md) · [对比专利](prior-art/TC-006.md)

<details>
<summary>来源、选案理由与分案候选</summary>

**公开专利 CN115133648A**  
分开画出柜内供电、运行信息上报和命令下发，核对辅助电压由谁提供、供给谁。

[权利要求书](cases/TC-006/权利要求书-候选.md) · [说明书](cases/TC-006/说明书-候选.md) · [摘要](cases/TC-006/摘要-候选.md)

</details>

#### TC-009 二次 PWM 调制与负载短路检测

[题面](cases/TC-009.md) · [交底](cases/TC-009/技术交底材料.md) · [15 阶段](stages/TC-009/README.md) · [对比专利](prior-art/TC-009.md)

复盘用[阶段 12 承接稿](stages/TC-009/12-%E8%AF%B4%E6%98%8E%E4%B9%A6%E5%80%99%E9%80%89%E7%A8%BF.md)，对读用分案 R4 说明书。

<details>
<summary>来源、选案理由与分案候选</summary>

**公开专利 CN117368792A**  
把调制、测量和短路判定排成流程，核对参考电流、判断分支和有无明确阈值。

[权利要求书](cases/TC-009/权利要求书-候选.md) · [说明书](cases/TC-009/说明书-候选.md) · [摘要](cases/TC-009/摘要-候选.md)

</details>

#### TC-010 电机控制中的补偿增益限幅

[题面](cases/TC-010.md) · [交底](cases/TC-010/技术交底材料.md) · [15 阶段](stages/TC-010/README.md) · [对比专利](prior-art/TC-010.md)

<details>
<summary>来源、选案理由与分案候选</summary>

**公开专利 CN114514690A**  
沿电压指令找出补偿和限幅发生在哪一步，再把方法步骤对应到装置动作。

[权利要求书](cases/TC-010/权利要求书-候选.md) · [说明书](cases/TC-010/说明书-候选.md) · [摘要](cases/TC-010/摘要-候选.md)

</details>

[返回选案](#17-个案例)

### 工艺与材料

#### TC-008 缸孔喷镀覆膜与表面精加工

[题面](cases/TC-008.md) · [交底](cases/TC-008/技术交底材料.md) · [15 阶段](stages/TC-008/README.md) · [对比专利](prior-art/TC-008.md)

复盘用[阶段 12 承接稿](stages/TC-008/12-%E8%AF%B4%E6%98%8E%E4%B9%A6%E5%80%99%E9%80%89%E7%A8%BF.md)，对读用分案 R4 说明书。

<details>
<summary>来源、选案理由与分案候选</summary>

**公开专利 CN116075631A**  
区分覆膜表面特征和加工步骤，再用实施例与比较例核对观察结论及其条件。

[权利要求书](cases/TC-008/权利要求书-候选.md) · [说明书](cases/TC-008/说明书-候选.md) · [摘要](cases/TC-008/摘要-候选.md)

</details>

#### TC-012 曲轴用非调质钢

[题面](cases/TC-012.md) · [交底](cases/TC-012/技术交底材料.md) · [15 阶段](stages/TC-012/README.md) · [对比专利](prior-art/TC-012.md)

<details>
<summary>来源、选案理由与分案候选</summary>

**公开专利 CN117120650A**  
核对钢材成分的区间端点和单位，区分材料要求与曲轴部位要求。

[权利要求书](cases/TC-012/权利要求书-候选.md) · [说明书](cases/TC-012/说明书-候选.md) · [摘要](cases/TC-012/摘要-候选.md)

</details>

#### TC-013 面内取向鳞片碳导热膜

[题面](cases/TC-013.md) · [交底](cases/TC-013/技术交底材料.md) · [15 阶段](stages/TC-013/README.md) · [对比专利](prior-art/TC-013.md)

<details>
<summary>来源、选案理由与分案候选</summary>

**公开专利 CN117355561A**  
将碳鳞片的排列方向与导热率测试对应起来，记录测量方向和对照材料。

[权利要求书](cases/TC-013/权利要求书-候选.md) · [说明书](cases/TC-013/说明书-候选.md) · [摘要](cases/TC-013/摘要-候选.md)

</details>

[返回选案](#17-个案例)

### 软件与通信

#### TC-003 多终端离线学习进度同步

[题面](cases/TC-003.md) · [交底](cases/TC-003/技术交底材料.md) · [15 阶段](stages/TC-003/README.md) · [对比专利](prior-art/TC-003.md)

<details>
<summary>来源、选案理由与分案候选</summary>

**库内原创合成场景**  
用手机和平板的操作时间线解释离线同步，为超时重试、更新冲突和账号切换设计检查场景。

[权利要求书](cases/TC-003/权利要求书-候选.md) · [说明书](cases/TC-003/说明书-候选.md) · [摘要](cases/TC-003/摘要-候选.md)

</details>

#### TC-014 双编码器语义增强上下文模型

[题面](cases/TC-014.md) · [交底](cases/TC-014/技术交底材料.md) · [15 阶段](stages/TC-014/README.md) · [对比专利](prior-art/TC-014.md)

<details>
<summary>来源、选案理由与分案候选</summary>

**公开专利 CN117616412A**  
画出两路编码各自的输入与输出，说明它们在哪里汇合、汇合后去哪个模块。

[权利要求书](cases/TC-014/权利要求书-候选.md) · [说明书](cases/TC-014/说明书-候选.md) · [摘要](cases/TC-014/摘要-候选.md)

</details>

#### TC-015 树索引兄弟叶节点局部压缩

[题面](cases/TC-015.md) · [交底](cases/TC-015/技术交底材料.md) · [15 阶段](stages/TC-015/README.md) · [对比专利](prior-art/TC-015.md)

<details>
<summary>来源、选案理由与分案候选</summary>

**公开专利 CN115858522A**  
用叶节点搬移前后的布局图，分清数据移动、父节点信息更新和存储释放。

[权利要求书](cases/TC-015/权利要求书-候选.md) · [说明书](cases/TC-015/说明书-候选.md) · [摘要](cases/TC-015/摘要-候选.md)

</details>

#### TC-016 相对波束方向范围信令

[题面](cases/TC-016.md) · [交底](cases/TC-016/技术交底材料.md) · [15 阶段](stages/TC-016/README.md) · [对比专利](prior-art/TC-016.md)

<details>
<summary>来源、选案理由与分案候选</summary>

**公开专利 CN117999742A**  
按顺序画出收发设备交换的信息，说明接收端如何选波束、方向角以什么为参照。

[权利要求书](cases/TC-016/权利要求书-候选.md) · [说明书](cases/TC-016/说明书-候选.md) · [摘要](cases/TC-016/摘要-候选.md)

</details>

#### TC-017 点云分组帧间预测译码

[题面](cases/TC-017.md) · [交底](cases/TC-017/技术交底材料.md) · [15 阶段](stages/TC-017/README.md) · [对比专利](prior-art/TC-017.md)

<details>
<summary>来源、选案理由与分案候选</summary>

**公开专利 CN117980953A**  
用两组点对应编码与解码，说明首点、后续点和分组信息在两端各起什么作用。

[权利要求书](cases/TC-017/权利要求书-候选.md) · [说明书](cases/TC-017/说明书-候选.md) · [摘要](cases/TC-017/摘要-候选.md)

</details>

[返回选案](#17-个案例)

### 文献核对

#### TC-011 医药化合物专利的文献核对

[题面](cases/TC-011.md) · [交底](cases/TC-011/技术交底材料.md) · [15 阶段](stages/TC-011/README.md) · [对比专利](prior-art/TC-011.md)

<details>
<summary>来源、选案理由与分案候选</summary>

**公开专利 CN116535381B**  
核准公告版本、文献字段和引证位置，分别记录可查阅和可转载所需的证据。

[权利要求书](cases/TC-011/权利要求书-候选.md) · [说明书](cases/TC-011/说明书-候选.md) · [摘要](cases/TC-011/摘要-候选.md)

</details>

[返回选案](#17-个案例)

正文供阅读、练习和复审。技术条件、待核事项和实测缺口按各案正文说明。

## 开源目的

公开同一版本的题面、交底和阶段文稿，方便不同团队复现专利撰写 AI 的偏差，检查调整后是否改善。刚入行的专利代理师也可以沿着同一案例，练习核对权利要求、说明书与摘要的对应关系，识别需要追问或补证的事项。

## 来源和改动

[历史发布 v0.1.0-rc.2](https://github.com/Tina-patentpro/oasis-patent-test-library/releases/tag/v0.1.0-rc.2) 收录题面和四类候选文书。本版以 [rc.4 的 14 阶段正文](https://github.com/Tina-patentpro/oasis-patent-test-library/blob/v0.1.0-rc.4/stages/README.md)为基础，按各案现行稿提取技术内容。原有题面和四类分案文书保留供复现，最新阶段成果请读[分案目录](stages/README.md)。阶段 07、12 分别提供说明书和摘要。模拟意见、技术待核和未选方案仍按各案注明的范围理解。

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
