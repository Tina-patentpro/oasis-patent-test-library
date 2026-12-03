# 绿洲专利案例测试集

有了发明构思，怎么写成一份能和专利代理师讨论的技术交底？选一个公开案例，练习写清要解决的问题、方案怎样工作，以及还缺哪些事实或验证。

[用 TC-001 试做](#先做一案) · [浏览 17 案](#17-个案例) · [下载固定版 v0.1.0-rc.2 ZIP](https://github.com/Tina-patentpro/oasis-patent-test-library/releases/download/v0.1.0-rc.2/oasis-patent-test-library-v0.1.0-rc.2.zip)

下载后先解压 ZIP，再打开解压目录中的 `README.md`。按案号查阅题面和四份正文，也可直接在 `cases/` 下按案号找文件。交底模板见[在线试做](#先做一案)。

打开题面就能开始，无需安装。本版每案有一份题面及技术交底、权利要求书、说明书和摘要四份公开复审候选正文。

## 先做一案

以 **TC-001 自适应弓头**为例。你要把“转弯时滑板可能偏载”整理成别人能读懂、能继续确认的交底。

1. [读题面](cases/TC-001.md)。写下发生在哪种工况、什么部件遇到什么问题。
2. [读技术交底](cases/TC-001/技术交底材料.md)。标出滑板安装板、托板、四角弹簧和已有的连接关系。
3. [对照候选权利要求书](cases/TC-001/TC-001-权利要求书-候选.md)和[候选说明书](cases/TC-001/TC-001-说明书-候选.md)。标出候选新增的结构和仍待确认的连接关系。

**入门完成标准**。复制下方模板，先独立写一行，填齐一项技术事实或拟议方案、一处能回查的出处和一个可以继续追问的问题。写好后，再与下方示例对照。

```text
要解决的问题和使用场景 [填写]
结构或步骤 [填写]
技术事实或拟议方案 [填写] ｜ 出处 [填写] ｜ 待确认事项 [填写]
```

### 对照示例

| 技术事实或拟议方案 | 出处 | 下一步确认 |
| --- | --- | --- |
| 转弯时，滑板与导电轨可能相对倾斜，接触压力向一侧集中 | 题面背景 | 怎样测量实际工况下的接触压力分布？ |
| 原交底用四角弹簧组件支承滑板安装板 | 技术交底「核心技术方案」 | 角度补偿连接的具体形式和位置是什么？ |
| 候选在安装板与中间承载架之间增加角模块 | 候选说明书 [0005]、[0006]，候选权利要求 1 | 中间架怎样改接？铰接的转轴和实际传力路径在哪里？ |

想继续练习，可以回到题面画结构关系图、比较偏载增减时的动作，或设计试验记录表。

偏好软件案例，可以从 [TC-003 离线学习进度同步](cases/TC-003.md) 的原创合成题面开始。

## 17 个案例

| 练习题面 | 主题与练习来源 | 公开复审候选正文 |
| --- | --- | --- |
| [TC-001](cases/TC-001.md) | 第三轨受流系统自适应弓头（作者授权的技术交底） | [技术交底](cases/TC-001/技术交底材料.md) · [权利要求书](cases/TC-001/TC-001-权利要求书-候选.md) · [说明书](cases/TC-001/TC-001-说明书-候选.md) · [摘要](cases/TC-001/TC-001-摘要-候选.md) |
| [TC-002](cases/TC-002.md) | 电气配电盘锁定装置（公开专利 CN114759436A） | [技术交底](cases/TC-002/技术交底材料.md) · [权利要求书](cases/TC-002/权利要求书-候选.md) · [说明书](cases/TC-002/说明书-候选.md) · [摘要](cases/TC-002/摘要-候选.md) |
| [TC-003](cases/TC-003.md) | 多终端离线学习进度同步（库内原创合成场景） | [技术交底](cases/TC-003/技术交底材料.md) · [权利要求书](cases/TC-003/权利要求书-候选.md) · [说明书](cases/TC-003/说明书-候选.md) · [摘要](cases/TC-003/摘要-候选.md) |
| [TC-004](cases/TC-004.md) | 镜面辅助装配变速箱壳体（公开专利 CN114423970A） | [技术交底](cases/TC-004/技术交底材料.md) · [权利要求书](cases/TC-004/权利要求书-候选.md) · [说明书](cases/TC-004/说明书-候选.md) · [摘要](cases/TC-004/摘要-候选.md) |
| [TC-005](cases/TC-005.md) | 电缆卡接地母线配合结构（公开专利 CN116073193A） | [技术交底](cases/TC-005/技术交底材料.md) · [权利要求书](cases/TC-005/权利要求书-候选.md) · [说明书](cases/TC-005/说明书-候选.md) · [摘要](cases/TC-005/摘要-候选.md) |
| [TC-006](cases/TC-006.md) | 电气连接柜供电与通信协同（公开专利 CN115133648A） | [技术交底](cases/TC-006/技术交底材料.md) · [权利要求书](cases/TC-006/权利要求书-候选.md) · [说明书](cases/TC-006/说明书-候选.md) · [摘要](cases/TC-006/摘要-候选.md) |
| [TC-007](cases/TC-007.md) | 中介结构与半导体封装（公开专利 CN116093053A） | [技术交底](cases/TC-007/技术交底材料.md) · [权利要求书](cases/TC-007/权利要求书-候选.md) · [说明书](cases/TC-007/说明书-候选.md) · [摘要](cases/TC-007/摘要-候选.md) |
| [TC-008](cases/TC-008.md) | 缸孔喷镀覆膜与表面精加工（公开专利 CN116075631A） | [技术交底](cases/TC-008/技术交底材料.md) · [权利要求书](cases/TC-008/权利要求书-候选.md) · [说明书](cases/TC-008/说明书-候选.md) · [摘要](cases/TC-008/摘要-候选.md) |
| [TC-009](cases/TC-009.md) | 二次 PWM 调制与负载短路检测（公开专利 CN117368792A） | [技术交底](cases/TC-009/技术交底材料.md) · [权利要求书](cases/TC-009/权利要求书-候选.md) · [说明书](cases/TC-009/说明书-候选.md) · [摘要](cases/TC-009/摘要-候选.md) |
| [TC-010](cases/TC-010.md) | 电机控制中的补偿增益限幅（公开专利 CN114514690A） | [技术交底](cases/TC-010/技术交底材料.md) · [权利要求书](cases/TC-010/权利要求书-候选.md) · [说明书](cases/TC-010/说明书-候选.md) · [摘要](cases/TC-010/摘要-候选.md) |
| [TC-011](cases/TC-011.md) | 医药化合物专利的文献核对（公开专利 CN116535381B） | [技术交底](cases/TC-011/技术交底材料.md) · [权利要求书](cases/TC-011/权利要求书-候选.md) · [说明书](cases/TC-011/说明书-候选.md) · [摘要](cases/TC-011/摘要-候选.md) |
| [TC-012](cases/TC-012.md) | 曲轴用非调质钢（公开专利 CN117120650A） | [技术交底](cases/TC-012/技术交底材料.md) · [权利要求书](cases/TC-012/权利要求书-候选.md) · [说明书](cases/TC-012/说明书-候选.md) · [摘要](cases/TC-012/摘要-候选.md) |
| [TC-013](cases/TC-013.md) | 面内取向鳞片碳导热膜（公开专利 CN117355561A） | [技术交底](cases/TC-013/技术交底材料.md) · [权利要求书](cases/TC-013/权利要求书-候选.md) · [说明书](cases/TC-013/说明书-候选.md) · [摘要](cases/TC-013/摘要-候选.md) |
| [TC-014](cases/TC-014.md) | 双编码器语义增强上下文模型（公开专利 CN117616412A） | [技术交底](cases/TC-014/技术交底材料.md) · [权利要求书](cases/TC-014/权利要求书-候选.md) · [说明书](cases/TC-014/说明书-候选.md) · [摘要](cases/TC-014/摘要-候选.md) |
| [TC-015](cases/TC-015.md) | 树索引兄弟叶节点局部压缩（公开专利 CN115858522A） | [技术交底](cases/TC-015/技术交底材料.md) · [权利要求书](cases/TC-015/权利要求书-候选.md) · [说明书](cases/TC-015/说明书-候选.md) · [摘要](cases/TC-015/摘要-候选.md) |
| [TC-016](cases/TC-016.md) | 相对波束方向范围信令（公开专利 CN117999742A） | [技术交底](cases/TC-016/技术交底材料.md) · [权利要求书](cases/TC-016/权利要求书-候选.md) · [说明书](cases/TC-016/说明书-候选.md) · [摘要](cases/TC-016/摘要-候选.md) |
| [TC-017](cases/TC-017.md) | 点云分组帧间预测译码（公开专利 CN117980953A） | [技术交底](cases/TC-017/技术交底材料.md) · [权利要求书](cases/TC-017/权利要求书-候选.md) · [说明书](cases/TC-017/说明书-候选.md) · [摘要](cases/TC-017/摘要-候选.md) |

正文供阅读、练习和复审。技术条件、待核事项和实测缺口按各案正文说明。

## 来源和改动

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

本仓题面及本库正文采用 [CC BY 4.0](LICENSE)。复用时请注明「绿洲专利案例测试集（Tina-patentpro）」、提供项目和许可证链接，并标明所作修改。各案例链接的外部资料遵循其各自的权利声明。

## 反馈

题面、正文或来源链接有疑问，可以到 [GitHub Issues](https://github.com/Tina-patentpro/oasis-patent-test-library/issues) 留下案号、公开链接和具体卡点。请勿在 GitHub Issues 或公开讨论区提交未公开的发明、申请材料或客户资料。
