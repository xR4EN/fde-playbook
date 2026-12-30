---
name: fde-playbook
description: FDE（前线部署工程师）认证课 24 节蒸馏出的可执行方法论路由入口。当用户需要「判断是不是真 FDE / 做 AI 落地需求诊断 / 选飞书豆包工具 / 搭多维表格与知识库 / 配自动化与智能体 / 用豆包工作 / 妙搭 / 推上线与用起来 / 做 POC 与报价 / 算 ROI 与续费增购」时使用。基于飞书 & 火山引擎 FDE 学院认证课（第 1–24 课）蒸馏。NOT for 泛泛介绍 FDE 概念或写读后感。
metadata:
  cangjie.version: "2.5.0"
  source: "飞书 & 火山引擎 FDE 学院认证课（第 1–24 课）"
---

# FDE Playbook — 前线部署工程师可执行方法论

## 使命
把 FDE 学院认证课中的方法论，拆解为可在真实 AI 落地项目中调用的原子能力。核心信条：**对结果负责、贴身客户、让客户离得开你**；**两周见效，八周见续费**；**先问客户哪里疼，再从工具箱里拿药**；**先让场景跑起来，再让它跑得好**；**先讲最保守的数，让客户自己往上加**。

## 能力路由（按用户意图）

### 第一期 · 会搭（第 1–6 课）
| 用户意图 | 能力卡 | 源文件 |
|---|---|---|
| 判断项目是不是真 FDE / 避免 FDE-washing | `fde-positioning-check` | `capabilities/fde-positioning-check.md` |
| 中小企业 FDE 从商机到续费全流程 | `fde-sme-lifecycle-runner` | `capabilities/fde-sme-lifecycle-runner.md` |
| 按客户需求选飞书/豆包产品、讲边界 | `feishu-tool-selector` | `capabilities/feishu-tool-selector.md` |
| 排 8 周项目计划、盯健康线、写 5 行周报 | `fde-8week-project-tracker` | `capabilities/fde-8week-project-tracker.md` |
| 首次需求诊断：访谈、跟岗、选首个场景 | `fde-needs-diagnosis` | `capabilities/fde-needs-diagnosis.md` |
| 60 分钟搭建第一个 AI 场景（暴损类） | `fde-build-first-scenario` | `capabilities/fde-build-first-scenario.md` |

### 第二期 · 会落地（第 7–24 课）
| 用户意图 | 能力卡 | 源文件 |
|---|---|---|
| 建/救企业知识库、30 题评测上线 | `fde-knowledge-base-launch` | `capabilities/fde-knowledge-base-launch.md` |
| 建多维表格底座、Excel 搬家、权限视图 | `fde-bitable-modeling` | `capabilities/fde-bitable-modeling.md` |
| AI 字段做分类提取、算额度、抽检 ≥85% | `fde-ai-field-rollout` | `capabilities/fde-ai-field-rollout.md` |
| 搭自动化/工作流（暴损提醒、差评闭环） | `fde-automation-workflow-builder` | `capabilities/fde-automation-workflow-builder.md` |
| 配多维表格智能体（管家）与权限考核交接 | `fde-bitable-agent-setup` | `capabilities/fde-bitable-agent-setup.md` |
| 派活给豆包工作：任务卡、周报、调研、红线 | `fde-doubao-work-rollout` | `capabilities/fde-doubao-work-rollout.md` |
| 招团队 AI 同事（群助理）并试岗上岗 | `fde-team-ai-colleague-onboarding` | `capabilities/fde-team-ai-colleague-onboarding.md` |
| 会议纪要、待办追踪、录讲解妙记 | `fde-meeting-followthrough` | `capabilities/fde-meeting-followthrough.md` |
| 判断要不要用妙搭、搭网页应用并上线 | `fde-miaoda-app-build` | `capabilities/fde-miaoda-app-build.md` |
| L1 结业/60 分钟现场搭建/两周真实交付 | `fde-l1-capstone-delivery` | `capabilities/fde-l1-capstone-delivery.md` |
| 筛客户、老钱四问打分、写第一封消息 | `fde-client-qualification-pitch` | `capabilities/fde-client-qualification-pitch.md` |
| 现场调研、流程拆解、找 AI 落点 | `fde-field-research-flowmap` | `capabilities/fde-field-research-flowmap.md` |
| 多场景排优先级、四象限、三波路线图 | `fde-scenario-prioritization` | `capabilities/fde-scenario-prioritization.md` |
| 写方案、报三档价、回本测算 | `fde-proposal-pricing` | `capabilities/fde-proposal-pricing.md` |
| 设计 POC 卡、三级验证、达标即签 | `fde-poc-design` | `capabilities/fde-poc-design.md` |
| 上线推广、变革五台阶、老板讲话 | `fde-change-management-rollout` | `capabilities/fde-change-management-rollout.md` |
| 使用率五指标、健康度表、掉线诊断 | `fde-adoption-operations` | `capabilities/fde-adoption-operations.md` |
| ROI 三口径、QBR、续费与增购四路 | `fde-roi-qbr-expansion` | `capabilities/fde-roi-qbr-expansion.md` |

## 端到端工作流（八站闭环，第 17–24 课）
```
找对客户 [fde-client-qualification-pitch]
 → 诊断 [fde-needs-diagnosis] → 调研拆流程 [fde-field-research-flowmap]
 → 排场景 [fde-scenario-prioritization] → 写方案报价 [fde-proposal-pricing]
 → 搭建（表/知识库/AI字段/自动化/智能体/豆包工作/妙记/妙搭）
 → 战略验证 [fde-poc-design] → 上线推广 [fde-change-management-rollout]
 → 使用率运营 [fde-adoption-operations] → QBR/续费/增购 [fde-roi-qbr-expansion]
 → 转介绍 / 新场景 → 回到「找对客户」
```

## 三条红线
1. **不诊断就开药**：客户说「我要 AI」是方案不是问题，先还原成问题（第 5 课）。
2. **上线不是终点**：见效才算交付；使用率低了先查系统/规则/新员工/旧路（第 2、4、22、23 课）。
3. **不乱承诺**：100% 准确率、定向功能开通时间、单方包结果都不写；权限/额度/成熟度三条边界先核清（第 3、20 课）。

## 术语表（GLOSSARY）
- **FDE**：Forward Deployed Engineer，前线部署工程师，驻客户现场、动手交付、对结果负责。
- **基线**：上线前的老数据（如上线前 4 周暴损金额/率），客户确认，用于对比改善与 ROI。
- **健康线/健康度表**：核心数据标阈值（周活跃 ≥80% 绿 / 60–80% 黄 / <60% 红）。
- **老钱四问**：痛不痛 / 谁拍板 / 有底子 / 时间预算（0–2 分，≥6 重点跟）。
- **POC 卡**：假设 / 范围 / 成功标准 / 退出条件 / 转正条件；没有 POC 卡不开工，达标即签。
- **QBR**：季度业务回顾（成果 / 使用健康度 / 学到什么 / 下一步 / 待办）。
- **变革五台阶**：知道为什么 → 愿意换 → 知道怎么用 → 用得顺 → 坚持用。
- **增购四路**：横向复制 / 纵向加深 / 能力升级 / 转介绍。
- **FDE-washing**：只换名字不改做法（对上线不对结果、离客户远、客户离不开你）。

## 来源与覆盖
蒸馏自 24 节认证课（第 1–24 课），逐课结构化产物见 `../lessons/lesson-01.md` ~ `lesson-24.md`，原始转写见 `../../transcripts/`，24 节官方清单见 `../../lessons_catalog.json`。
