# User Profile Context -- career-ops

<!-- ============================================================
     THIS FILE IS YOURS. It will NEVER be auto-updated.
     
     Customize everything here: your archetypes, narrative,
     proof points, negotiation scripts, location policy.
     
     The system reads _shared.md (updatable) first, then this
     file (your overrides). Your customizations always win.
     ============================================================ -->

## Your Target Roles

目标岗位：机器视觉工程师 / 视觉算法工程师（武汉，薪资 1w-2w/月）

| Archetype | Thematic axes | What they buy |
|-----------|---------------|---------------|
| **机器视觉工程师（工业视觉）** | 工业相机、PLC 联机、检测算法、现场部署 | 能从 0 到 1 落地产线级视觉检测系统的人 |
| **视觉算法工程师** | 目标检测、分割、模板匹配、模型部署 | 能把算法真正部署到生产环境、保证稳定运行的人 |
| **品质工程师（汽车零部件）** | 新车型 QAVⅡ-2~QAVⅡ-5 开发（类似 APQP）、TS16949、CPK/FMEA、客户对应 | 能主导新车型开发、又懂制造现场品质、还会用自动化工具放大的复合型工程师 |

## Your Adaptive Framing

<!-- Map YOUR projects to each archetype. -->

| If the role is... | Emphasize about you... | Proof point sources |
|-------------------|------------------------|---------------------|
| 机器视觉 / 视觉算法 | 独立开发的产线级系统：dora-rs 数据流架构 + 海康机器人工业相机（面阵/线阵，MVS 客户端）+ PLC 联机（三菱 MC 协议）+ 参考 Ultralytics 实现的多格式推理后端（ONNX/OpenVINO/Paddle）+ PySide6 界面，覆盖部品有无/异品/方向/装配质量、润滑油涂覆区域、焊道缺陷及尺寸检测 | cv.md 机器视觉项目 |
| 工业自动化 / 视觉软件 | PLC 通信与触发、机种自动切换、设备联锁防错、上位机/桌面软件开发 | cv.md 设备联锁防错 + 机器视觉项目 |
| 品质工程师 | 以东风本田 CRV、思域、哥瑞、杰德、灵悉等车型座椅滑轨、升降支架的 QAVⅡ-2~QAVⅡ-5 开发为主线（本田向 QAVⅡ 类似 APQP 产品质量先期策划）：制造管理计划、作业指导书、品质检查表、FMEA、全尺寸 CPK、3000 台检证；TS16949 体系与客诉对策为支撑；自动化工具（成绩书归档、不良品采集、数据看板、视觉检测）作为差异化优势收尾 | cv.md 工作经历"新车型对应" + 项目经验 QAVⅡ 项目 |

**品质工程师简历专用顺序（target role 为品质工程师时）：**
1. 自我评价：以 QAVⅡ 新车型开发与 14 年品质体系经验开场，自动化能力作为补充
2. 核心竞争力：QAVⅡ/APQP、TS16949、CPK/FMEA、客户对应、制程与不良管理在前；自动化／视觉在后
3. 工作经历：动词开头、成果导向的 bullet，不带内部部门／业务标签
4. 项目经验：QAVⅡ 车型开发置顶，工具型／IT 项目后置
5. 专业技能：品质体系／品质工程／客户对应／制程不良在前，"品质自动化工具"收尾

## Your Exit Narrative

<!-- Replace with YOUR story. This frames everything. -->

从品质工程师起步 14 年，在负责产线品质管理的同时自学并独立开发了产线级机器视觉检测系统——从相机选型、PLC 联机、模型训练到现场部署全程独立完成。这证明了：制造业的痛点我最懂，软件落地我做得出来。现在希望把这份能力专注投入机器视觉/工业视觉方向。

- **In PDF Summaries:** 品质管理背景 → 视觉检测系统落地 → 专职视觉工程师
- **In STAR stories:** 参考 cv.md 的机器视觉项目（产线部署、防错、效率提升）
- **In Draft Answers:** 转型叙事出现在第一段回答中

## Your Cross-cutting Advantage

**"懂生产线的视觉工程师"**：既懂汽车零部件制造的品质管理（TS16949/CPK/FMEA），又能独立完成视觉系统的软硬件全栈落地。别人要么只懂算法、要么只懂工艺，两者都懂且能自己写代码部署的是稀缺能力。

## Your Portfolio / Demo

机器视觉检测系统源码（本地项目，未公开）：
- 本地路径：`E:/programing/pathon/vision-inspect/app`
- 如需要可整理开源后放入简历
- 面试时可现场演示系统架构（数据流图、节点设计、推理后端）

## Your Comp Targets

<!-- Research comp ranges for YOUR target roles -->

**机器视觉工程师（武汉/华中市场，2026 市场行情参考）：**
- 初级：6k-9k/月
- 中级（3-5 年）：10k-15k/月
- 高级（5 年以上）：15k-25k/月
- 目标：10k-20k/月（profile.yml compensation.target_range）

**谈判框架：** 按岗位职责谈，不按技能堆砌谈。强调"从 0 到 1 独立落地 + 品质管理复合背景"的稀缺性。

## Your Negotiation Scripts

<!-- Adapt to YOUR situation, currency, location -->

**Salary expectations:**
> "结合我对这个岗位的职责理解，我期望薪资在 1w-2w/月之间，具体取决于公司规模和职责范围。我更看重的是能持续深入机器视觉方向的机会和成长空间。"

**当对方压价时：**
> "我能独立完成从相机选型、算法训练到现场部署的全流程，而且是 14 年汽车行业品质背景 + 软件落地的复合能力。如果职责包含视觉系统的完整落地，我希望能在这个区间内谈。"

**当对方质疑转型/背景时：**
> "我做的这套产线视觉系统就是从你们这个行业的真实场景里做出来的——工位、相机、PLC、现场节拍、误判率，这些是我每天面对的东西。我不是从零转行，是把已经在产线上跑起来的系统继续做大。"

## Your Location Policy

**In forms:**
- 常驻武汉，**仅接受武汉 onsite 岗位**
- 远程/居家岗位可接受

**In evaluations (scoring):**
- 武汉 onsite 岗位：正常工作，不做区位扣分
- 非武汉（其他城市必须 onsite）岗位：直接判定为不匹配（**硬性限制，不适用**，无需打高分）
- 远程岗位：不扣分

## Your Signature Story

**机器视觉系统的完整落地**是贯穿所有申请材料的核心叙事（headline → PDF 摘要 → STAR 故事 → 面试自我介绍）：

1. **背景：** 在产线品质管理中发现人工检测的痛点（部品有无、异品、方向、装配质量、润滑油涂覆区域、焊道缺陷、尺寸检测靠人眼）
2. **行动：** 从零独立完成——相机选型（海康机器人工业相机面阵/线阵，MVS 客户端）、dora-rs 数据流架构（UI/PLC/相机/推理四节点）、PLC 联机（三菱 MC 协议，机种自动切换 + 结果实时上报）、参考 Ultralytics 实现的多格式推理后端 nnBackend（ONNX/OpenVINO/Paddle，无 PyTorch 依赖）、多种算法（目标检测/实例分割/语义分割/少样本细粒度分类/异常检测/关键点检测/OCR/模板匹配/6D 位姿）、PySide6 产线界面、相机标定与模型训练
3. **结果：** 产线级部署，覆盖汽车座椅零件自动化生产线的部品/润滑油涂覆/焊道/尺寸检测，显著提升检测准确率与自动化水平

所有材料中这个故事都要放在最前面、讲得最完整。
