# Balanced Path Maturity Model (BPMM) 需求总结

## 一、产品定位
面向 **早期 B2B SaaS 公司** 的结构化成熟度评估框架，由 Golden Section (GS) 使用，用于：
- 评估公司与 Balanced Path 原则的对齐程度
- 识别价值创造机会
- 指导创始人明确改进方向
- 跟踪资本高效、目标一致的成长进度

---

## 二、核心模型结构

### 1. 成熟度五级（BPMM Levels）
| 级别 | 名称 | 特征 |
|------|------|------|
| 1 | Survivalist（求生者）| 被动决策、缺乏战略、混乱、无结构 |
| 2 | Builder（建造者）| 产品雏形、创始人驱动、流程初现 |
| 3 | Balancer（平衡者）| 战略萌芽、深度客户洞察、系统基本运行 |
| 4 | Integrator（整合者）| 跨职能协作、领导力成熟、主动使用指标 |
| 5 | Multiplier（倍增者）| 系统优化、高资本效率、可扩展、可持续、一致 |

### 2. 十大评估维度（每项 1-5 分）
| # | 维度 | 关键度量 (Measures) | 主要证据 (Evidence) |
|---|------|--------------------|--------------------|
| 1 | Capital Efficiency 资本效率 | SROC、Burn Multiple、ARR/Burn | 预算纪律、投资回报逻辑、资金使用 |
| 2 | Product Rigor 产品严谨性 | 功能采纳率、客户满意度、产品债务率 | Roadmap 纪律、Proper Product Razor 应用 |
| 3 | Customer Centricity 客户中心度 | NPS、Gross Retention、Net Retention | 反馈闭环、细分策略、Onboarding 体验 |
| 4 | People Leverage 人员杠杆 | ARR/FTE、编制 vs 角色清晰度 | 组织架构、招聘流程、Onboarding |
| 5 | Strategic Clarity 战略清晰度 | 使命/愿景/Rocks/KPI 对齐 | 战略规划节奏、决策连贯性 |
| 6 | Margin of Safety 安全边际 | 现金月数、创始人余量 | 烧钱管理、应急计划、恢复周期 |
| 7 | Metrics Hygiene 指标卫生 | 指标新鲜度、董事会级报告 | KPI 仪表盘、方差追踪、SaaS 指标素养 |
| 8 | Mistake Avoidance 错误规避 | Playbook 遵循度、复盘频率 | 历史教训沉淀、错误避免 |
| 9 | Growth Quality 增长质量 | CAC Payback、Sales Efficiency、扩展营收比 | GTM 可复制性、健康漏斗、低流失 |
| 10 | Meaningful Exit Readiness 有意义退出准备 | 退出策略逻辑、Data Room 准备度 | 退出愿景、投资人对齐、交易卫生 |

每个维度都需按 5 级 Rubric（评分标准）打分，Rubric 已在原文档中明确定义。

---

## 三、应用与评分流程（6 步）

1. **准备 (Preparation)**：收集财务、Pro Forma、KPI、基准数据；安排 GS 联络人与创始人会话
2. **评分 (Scoring)**：10 维度按证据 1-5 打分，取平均得总体成熟度；使用 Coach Diagnostic Form/Guide；可选雷达图可视化
3. **解读 (Interpretation)**：识别最高/最低维度；对比基准与 Pro Forma；评估与资本效率及 Balanced Path 的契合
4. **行动步骤推导 (Action Step Derivation)**：定义 3-5 项可执行下一步；如需引入工具培训；按影响与紧迫度排序；指定负责人、截止日、成功标准
5. **过滤 (Filtering)**：与 GS Playbooks（Agentic Playbook）及 B2B SaaS Mistakes List 交叉验证；复用已有资源
6. **跟进 (Follow-up)**：纳入 Portfolio Benchmark & Action Canvas；下次战略会议复盘；季度重评

---

## 四、使用规范

- **周期**：每季度使用一次，用于创始人辅导、里程碑规划、GS 组合复盘
- **组合**：与财务基准结合，形成完整绩效画像
- **原则**：坦诚、基于证据评分，而非愿望或潜力
- **协作**：与创始人共同讨论评分，以促进认同

---

## 五、预期成果

- 创始人获得自我认知与阶段匹配的战略方向
- GS 提升精准增值能力
- 建立跨团队共享语言，用于诊断和解决挑战

---

## 六、关键需求点提炼（实施要点）

1. **数据模型**：需支持"公司 × 10 维度 × 5 级评分"的结构化存储
2. **评分机制**：每维度需绑定 Rubric 描述，评分需附证据字段
3. **计算**：自动计算维度均分与总体成熟度层级
4. **可视化**：需支持雷达图（Radar Chart）与基准对比
5. **工作流**：贯穿 Preparation → Scoring → Interpretation → Action → Filtering → Follow-up 全流程
6. **行动跟踪**：3-5 条行动项管理（Owner / Due Date / Success Criteria）
7. **知识联动**：与 Coach Diagnostic Form、GS Playbooks、B2B SaaS Mistakes List、Portfolio Benchmark & Action Canvas 集成
8. **季度复评**：具备历史版本与进度追踪能力
9. **协作**：GS 与创始人可共同查看和讨论评分
10. **输入源**：需支持导入财务、Pro Forma、KPI、基准数据
