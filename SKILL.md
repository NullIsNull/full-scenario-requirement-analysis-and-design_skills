---
name: full-scenario-requirement-design
description: Create, complete, restructure, or review Chinese full-scenario requirement and technical design documents for complex product, backend, integration, workflow, or cross-system changes. Use when the user asks for demand/requirement design, technical solution design, full-scenario analysis, domain modeling, lifecycle/state design, API/table design, idempotency/recovery design, rollout/risk review, or asks to turn fragmented facts into one coherent design document.
---

# Full Scenario Requirement Design

## Purpose

Use this skill to produce or review one complete Chinese requirement design document that moves from facts and boundaries to domain modeling, scenario derivation, feature scope, solution choice, detailed function design, implementation boundaries, launch gates, and risks.

The preferred output is a single coherent document. Do not split facts, decisions, scenarios, and implementation constraints into separate documents unless the user explicitly asks.

## Core Workflow

Use this sequence:

1. Establish background, facts, constraints, goals, and early conclusions.
2. Separate source facts, verified facts, design inferences, and assumptions that must be verified before launch.
3. Define domain boundary and non-boundary; do not start from service ownership.
4. Model stable core objects, object relationships, ownership, numbering authority, and external/internal object mappings.
5. Define lifecycle states for each major object, including terminal, retryable, unknown, and risk-review states.
6. Derive scenarios from use cases, actors, lifecycles, abnormal branches, recovery paths, queries, notifications, and admin operations.
7. Classify features into current must-have, cautiously opened/internal-only, not-open, and future/deferred scopes.
8. Compare solution options and record explicit decisions, rejected options, and conditions for reconsideration.
9. Design data tables, APIs, events, idempotency, concurrency, recovery, raw evidence, sensitive data handling, and ownership of side effects.
10. For every detailed function, include sequence view, rules, idempotency, state transitions, abnormal branches, side effects, and data landing.
11. Close with implementation boundaries, launch gates, risks, operational metrics, and a first-version checklist.

## Design Principles

- Facts first: distinguish verified evidence, documentation claims, local test results, design inference, and unverified assumptions.
- Domain first: service responsibility splitting belongs in the landing chapter, not as the main analysis method.
- Stable kernel: identify the smallest set of domain objects that stays valid when external systems or implementation modes change.
- Ownership clarity: state who creates every ID, who owns every object, and which IDs are hidden from external users.
- External evidence discipline: external returns, redirects, external notifications, and events are usually clues. Use readback or authoritative records before advancing irreversible or terminal states.
- Idempotency by object: prefer stable business object numbers or target objects for public API retry semantics; use internal operation keys for side effects.
- No silent rebinding: when an external ID already belongs to another internal object, enter risk review or manual recovery instead of overwriting mappings.
- Unknown is a state: timeouts, 5xx responses, missing external returns, and ambiguous external results should enter recoverable unknown/risk states, not blind retry or false failure.
- Transactions before side effects: do not hold DB transactions while calling external HTTP. Persist operations, commit local intent, call external systems, then persist results.
- Raw evidence without secrets: keep sanitized payloads, hashes, and snapshots needed for audit and recovery; never store full secrets, credentials, or sensitive raw values.
- Single-use intent control: when an external page/link/session is meant for one business intent, design expiry, nonce/state validation, success count, disable/close behavior, and duplicate-success handling.
- Launch gates are decisions: unresolved external-system behavior, external-return authenticity, idempotency, rollback behavior, and production connectivity must become explicit gates, not hidden TODOs.

## Document Style

Use Chinese formal design-document numbering:

```markdown
## 一、需求背景
### 1.1 问题背景
### 1.2 事实依据
```

Use Chinese numerals for first-level chapters (`一、二、三...`) and numeric hierarchical numbering below (`1.1`, `2.4.1`, etc.).

Recommended top-level structure:

1. `一、需求背景`
2. `二、领域分析`
3. `三、场景分析`
4. `四、详细功能列表`
5. `五、总体方案设计`
6. `六、功能列表的详细设计`
7. `七、代码改造原则` or `七、落地边界和改造原则`
8. `八、上线门禁和风险`
9. `九、附录：被否决或暂缓方案`

For the full template and review checklist, read `references/design-doc-template.md` when creating a new document, restructuring a document, or performing a deep review.

## Detailed Function Rule

Every function in `六、功能列表的详细设计` must include:

1. 功能目标
2. 接口设计 or 调用边界, if applicable
3. 时序视图，使用清晰的图表语法或结构化步骤
4. 关键规则
5. 幂等和并发控制
6. 状态推进
7. 异常分支和恢复
8. 事件/通知/副作用, if applicable
9. 数据落点, if applicable
10. 安全、审计、脱敏 or raw evidence rules, if applicable

If a function has no sequence view, call that out as a review finding.

## Review Stance

When reviewing an existing document, lead with concrete findings:

1. Missing fact/assumption separation.
2. Undefined domain boundary or object ownership.
3. Missing external/internal object mapping.
4. Missing state model, terminal states, or unknown/risk states.
5. Missing idempotency, uniqueness, locking, or recovery rules.
6. Missing abnormal, duplicate, out-of-sequence, lost-return, or manual recovery branches.
7. Missing sequence view or data landing for detailed functions.
8. Hidden launch blockers, unverified provider assumptions, or missing operational metrics.

Then provide a concise change plan or rewritten section.
