# FDE Playbook

飞书 & 火山引擎 FDE 学院认证课（24 节）蒸馏出的可执行方法论 Skill 包：**1 个路由入口 `SKILL.md` + 24 张 RIA++ 能力卡**。

## 这是什么

- **FDE** = Forward Deployed Engineer（前线部署工程师）：走到客户身边，把产品能做的和客户需要的接起来，并对结果负责。
- 24 节课分两期：**第 1–6 课「会搭」**（认知 / 闭环 / 工具 / 节奏 / 诊断 / 动手搭）；**第 7–24 课「会落地」**（搭进业务 → 推上线 → 用起来 → 算清账 → 续下去）。
- 每节课被提炼成一张能力卡，按 **R（触发）/ I（机制）/ A1（步骤）/ A2（边界）/ E（示例）/ B（红线）** 六段组织，可用作 AI 助手的可调用技能。

## 目录

```
SKILL.md                  # 路由入口：按用户意图路由到 24 张能力卡
capabilities/
  fde-positioning-check.md            # 第1课  判断是不是真 FDE
  fde-sme-lifecycle-runner.md         # 第2课  中小企业 FDE 全流程闭环
  feishu-tool-selector.md             # 第3课  飞书/豆包产品地图与选型
  fde-8week-project-tracker.md        # 第4课  8 周节奏与健康线
  fde-needs-diagnosis.md              # 第5课  需求诊断
  fde-build-first-scenario.md         # 第6课  60 分钟搭第一个场景
  fde-knowledge-base-launch.md        # 第7课  知识库与知识问答
  fde-bitable-modeling.md             # 第8课  多维表格建模
  fde-ai-field-rollout.md             # 第9课  多维表格 AI 字段
  fde-automation-workflow-builder.md  # 第10课 自动化与工作流
  fde-bitable-agent-setup.md          # 第11课 多维表格智能体
  fde-doubao-work-rollout.md          # 第12课 豆包工作
  fde-team-ai-colleague-onboarding.md # 第13课 豆包工作伙伴
  fde-meeting-followthrough.md        # 第14课 妙记与会议 AI
  fde-miaoda-app-build.md             # 第15课 妙搭
  fde-l1-capstone-delivery.md         # 第16课 L1 结业项目
  fde-client-qualification-pitch.md   # 第17课 客户识别与切入
  fde-field-research-flowmap.md       # 第18课 业务调研与流程拆解
  fde-scenario-prioritization.md      # 第19课 场景优先级矩阵
  fde-proposal-pricing.md             # 第20课 方案设计与报价
  fde-poc-design.md                   # 第21课 POC 设计
  fde-change-management-rollout.md    # 第22课 上线与变革管理
  fde-adoption-operations.md          # 第23课 使用率运营
  fde-roi-qbr-expansion.md            # 第24课 ROI 与续费增购
```

## 怎么用

### 在 WorkBuddy / Claude Code 等 Agent 里

把整个目录放到 skills 目录即可：

```bash
git clone https://github.com/xR4EN/fde-playbook.git
cp -R fde-playbook ~/.workbuddy/skills/
```

新会话自动加载后，直接用自然语言提问，它会按意图路由到对应能力卡，例如：

- 「给我判断一下这个项目是不是真 FDE」
- 「客户说想做 AI，先问哪里疼——怎么做需求诊断？」
- 「帮我设计一个 60 分钟能搭出来的第一个场景」
- 「这个客户要续费了，帮我做 QBR 和 ROI 测算」
- 「给我一堆客户，怎么排场景优先级？」

### 能力卡怎么读

每张卡都是同一结构：

- **R**：什么时候触发这张卡
- **I**：核心机制一句话（标注来源课次）
- **A1**：可执行步骤（带检查点 / 验收数）
- **A2**：适用边界、关联卡片
- **E**：案例（如卖相记暴损场景）
- **B**：红线（不能做什么）

## 说明

- 内容蒸馏自飞书 & 火山引擎「FDE 学院」认证课（主讲：雷克弥），仅作个人学习与工作参考。
- 蒸馏工具：`distill-video`（视频转写 + 结构化）+ `cangjie-skill`（RIA-TV++ 能力卡方法论）。
