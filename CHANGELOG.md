# Changelog

## Unreleased

- 全角色共同原则与口径收敛：新增 `skills/step/references/core-principles.md`，明确“问题成立性先于过度设计”、已成立正确性/安全问题不得因非机械/避免过度设计/后续优化略过、R 否决必须带可达证据、测试不做凑数覆盖与不可达防御；`skills/step`、`commands/auto` 与三个内置 agent 同步内联/引用，并清理“验收标准”残留与重复表述
- 「待确认问题」把关约束：F 仅在自身无法确定应执行方案时提出，禁止用明知不妥的方案或“维持现状”硬凑选项；主代理先判定优劣并协助定案，选项无法判定优劣或全都不妥时才向用户澄清（skills/step、commands/auto、agents/impl-agent 同步）

## 0.2.0 (2026-09-29)

- 主 skill（skills/step）：新增多任务划分路径——按模块耦合度与推进顺序划分任务清单，任务内细节分析下沉给 impl-agent
- 新增 agents/review-agent.md：配对审查代理 R，预装 code-review-skill，只读审查、返回通过 / 不通过与问题清单，复审只做增量
- 审查循环（可选、配对、严格串行）：不通过由主代理主持返工，两轮仍不通过交用户裁决；顺序定案为审查在前、测试在后
- agents/impl-agent：新增「先分析后动手」「真实实现，禁止占位」约束、返回格式「待确认问题」栏与审查返工角色
- 「待确认问题」转述协议：子代理返回含待确认问题时，主代理原样转述用户，不替答、不改选项；答复后 SendMessage 回原子代理
- skills/step/references/test-loop：新增回审兜底——测试循环中 F 的较大业务改动回原 R 增量复审，小修由测试兜底
- commands/auto：同步审查循环（实现可并行、审查严格串行）与转述协议

## 0.1.0 (2026-05-29)

- 插件初始版本
- `skills/step/`：串行模式主 skill，5 阶段工作流（方案对齐 → 串行分发 → 收集反馈 → 测试循环 → 整理文档）
- `agents/impl-agent.md`：实现代理 F，落盘 + 自跑编译，F-V 直连修复-复验
- `agents/test-agent.md`：测试代理 V，评估覆盖 + 补测 + 跨模块跑测试，直连 F
- `commands/auto.md`：auto 并行模式，TeamCreate + 冲突检查
- F-V 测试循环直连：主代理只起 V、告知 agent_id、收报告，不参与中继
