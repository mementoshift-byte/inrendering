# INRENDERING: Living Roadmap

**Version:** 0.1 | **Started:** 2026-11-29 | **Status:** Active, architecture defined conceptually; implementation not yet verified

**Purpose:** The canonical, updateable record for the *inrendering* application and the accompanying JavaScript → TypeScript → React → Next.js learning journey. Keep this page current at checkpoints. Do not treat exploratory discussion as an implementation milestone.

**Operating agreement, revised 2026-12-01:** **Fresh implementation, not fresh understanding.** The current `inrendering` repository is an intentional clean start for learning and building. Do NOT retrieve, recover, or import old Figma designs, previous repositories, or unrelated research as prerequisites for development; the user explicitly does not want that. Preserve and apply the established product architecture below without asking the user to explain it again. The learner writes code and must understand why/how it works; explain exact file paths, insertion points, syntax, mechanics, and the connection to the usable product before each small change. Do not assign inference puzzles, generic React/chat tutorials, or arbitrary new top-level architectural directions. Work one concrete useful app behavior at a time; stop after each step for learner feedback. Treat architectural constructs (domains, conventions, available functions, available components, frames, layouts, chat types, notifications) as distinct, composable dimensions, not a hierarchy inferred from examples such as Gmail or LinkedIn. Keep current goal, verified implementation, and exact next action up to date. In fresh chats, read this roadmap and current repository before proposing a step; never depend on an entire past conversation surviving in context.

**Status vocabulary:** `[x] Verified` = code or behavior actually checked; `[~] Underway` = partially explored; `[ ] Planned` = not built; `[?] Hypothesis` = concept not yet validated. Mark verbal agreement separately from working software.

## 1. Product charter and order of priorities

**Product premise:** Inrendering is a self-expanding AI agent command center: a functional environment for the user's life and work that grows and adapts through use. The user can establish domains for a webshop, website, personal activity, or new project; create and evolve their own dashboards, workflows, agents, tools, and integrations from within the app. Conversational interaction is a primary control surface, but messaging is not the architectural root. The defining outcome is an operational environment that becomes more capable and personalized as the user uses it.

**Messaging roles:** The single **MAIN** conversation is a low-friction content-farming and idea-capture stream: the user can simply talk while walking or thinking; the backend captures useful material, context, relationships, and provenance for later retrieval. **Agent, workflow, and task chats** are a WhatsApp-style team/work interface for doing work: content creation, domain operations, multi-step tasks, automation supervision, and clarification. A complicated workflow or timed automation can open a dedicated temporary chat to work through an issue and that chat can later be discarded. Other conversations persist as needed. The chat is the way to direct and collaborate with agents, not the finished artifact.

**Self-building functional environments:** A domain can gain an independently usable dashboard or application composition. When that environment needs a new function, the user should be able to work with an AI agent inside Inrendering to add, wire, and authorize that capability, not merely rearrange existing visual widgets. Generative UI, generative applications, messaging, agents, tasks, workflows, and automations belong to one command center. The shared renderer, context-aware frames, layouts, components, and capability contracts are supporting mechanisms rather than separate end products. AI-assisted extension must still respect validation, permissions, and execution boundaries.

**Possible outcomes, not promises:** A personally valuable leverage tool is sufficient success; a reusable application-building architecture and a product for others are further opportunities that must be validated.

**Success criterion:** From inside Inrendering, the user can start or expand a domain, direct an agent to carry out real work, construct a persistent usable workspace/dashboard, and request missing functions that can be integrated safely. The system should become more useful through ordinary use, rather than requiring the user to repeatedly leave it to build bespoke UI and backend glue.

## 2. Non-negotiable design invariants

1. **One MAIN chat**, persistent, archive-backed, semantically useful, supporting capture and retrieval without dumping the entire archive into every prompt.

2. **Domained chats** with their own frame, history, accessible capabilities, tasks, and human-involvement modes. These do not imply a different underlying AI model.

3. **Fine-grained message addressability.** A message contains individually addressable passages/segments/anchors. A user can select noncontiguous spans and reply to multiple specific passages together. The references persist.

4. **Contextual inline interactions.** AI can ask for precise inputs at relevant points inside a message using components (forms, options, sliders, tables, charts, controls). Avoid one giant reply at the bottom that collapses distinctions.

5. **One shared component system**, usable in inline messages and durable dashboard layouts; the environment does not redefine the underlying component.

6. **Frame ≠ layout.** A frame defines operating conditions, allowed functionality, and context. A layout organizes what is visible/mounted and where.

7. **Global catalogue, local projection.** Full functional/API and UI capability registries can live globally. Agents and renderers receive only the scoped subset relevant and permitted for their locality.

8. **Conventions + identity-path resolution.** Stable IDs, context paths, dependency contracts, frame inheritance/narrowing and naming conventions reduce repeated configuration.

9. **Visibility ≠ authorization.** An agent seeing only local tools is not a security guarantee. Backend execution must independently enforce identity, permissions and validated inputs.

10. **State continuity with selective mounting.** Unmounting a component should not accidentally erase work that must survive; decide ownership, persistence, invalidation and cache lifecycle explicitly.

11. **Dynamic externally, stable internally.** Deterministic backend functions can be fixed implementations while being discoverable and composable dynamically.

12. **No speculative generality without a test.** Introduce abstractions in response to a concrete function or failing case.

## 3. Conceptual architecture (not yet implemented)

```text
User intent / MAIN or domained conversation
  ├─ Messaging model: messages → addressable segments → anchored interactions
  ├─ Context identity path + conventions resolver
  │    ├─ frame: local environment, inherited/allowed capabilities
  │    ├─ functional projection: scoped backend actions/data operations
  │    └─ UI projection: scoped components and interaction affordances
  ├─ Composition / layout resolver: what to instantiate and how to arrange it
  ├─ Shared renderer: component definitions + instance configuration + bindings
  ├─ Execution gateway: validation, auth, operation dispatch, audit
  └─ Independent lifecycle/state/cache/persistence
       ├─ main chat / domained chats
       └─ independently created persistent dashboards
```

**Conceptual responsibilities, not mandatory services:** identity resolver, conventions handler, capability registry, dependency resolver, frame resolver, layout resolver, UI renderer, function/operation adapters, execution authorization, state/cache manager, semantic archive/capture manager. Starting as ordinary TypeScript modules in one application is preferred until splitting them is justified.

**Identity design candidate:** Path-like IDs (e.g. `global.chat.main`, `global.workspace.pokemon.orders`) may imply locality and conventions. Separate **definition identity**, **instance identity**, **parent scope**, **version**, **owner/permission scope**, and **message anchor identity**. Path prefixes alone are not authorization.

**Typical capabilities:** `orders.read`, `orders.filter`, `chart.render`, `form.requestInput`, `agent.invoke`. A capability definition declares its ID, input/output contract, relevant dependencies, execution side, and policy requirements. A UI component definition declares props, output events, and supported bindings. The binding layer connects them with validation.

**Resolution question to test:** May a frame only narrow capabilities, or may it explicitly grant/extensions within an authorized parent policy? Keep unresolved until prototyped.

**Caching:** Distinguish active/mounted instance, unmounted but recoverable state, data cache, and durable saved definition. Never confuse React component lifetime with durable application data.

## 4. Messaging model: product's defining interaction

### MAIN

- Exactly one primary thinking/chat environment.

- Connected to archive and user's semantic research findings by **selective retrieval**, not indiscriminate context injection.

- Extract/capture ideas, decisions, content, and potentially related knowledge graph links with provenance and user control.

- Preserve scroll, draft, selections, reply targets, and work-in-progress when navigating away.

### Domained/agent/workflow chats

- Domain-specific messages, history, tool projections, frame conventions and agent tasks.

- Different degrees of human effort: ongoing exploration, active co-working, periodic approval, or minimal recurrent interaction.

- Different interaction layouts, but the same message/anchor/interaction primitives.

### Addressable interaction structure

- `Message`: one conversational communication event, author, timestamps, version.

- `Segment`: addressable content region (stable ID) and kind, without forcing every sentence into separate messages.

- `Anchor`: exact target (segment or text range/version) for a selection/reply, including discontiguous selections.

- `Interaction`: user reply/annotation/selection/structured form answer associated with one or several anchors.

- `ComponentInstance`: a separately identified rendered control or visualization inside content.

- `ReplyDraft`: can collect multiple anchor references and drafted answers before submission.

**Critical acceptance scenario:** The assistant produces five independently relevant observations. The user highlights portions 1 and 4 (including two noncontiguous text selections), answers an inline request near observation 3, and sends a structured reply. The data model retains each reference independently. Returning later does not flatten them into one ambiguous paragraph.

**Edge cases to design for:** revised message text (anchor versions), deleted segments, component edits, replies referencing multiple anchors, agent-produced message variants, quotes, and reconnects. Decide whether segment IDs, offsets, and content hashes are sufficient; test rather than assume.

## 5. App-building and dashboard composition

An agent/chat request such as 'Build an orders dashboard with filters and trend chart' should:

1. Resolve the current user's scope and discover permitted functional/UI capabilities.

2. Assemble a **validated composition specification** (not arbitrary executable generated code).

3. Bind data operations to declared component inputs and events, with authorization checked on execution.

4. Produce a layout specification with stable instance identities.

5. Preview, accept, save, reopen, edit, and retire an independently persistent dashboard.

**Separation:** The chat initiates/edits a dashboard. The resulting dashboard is its own artifact. Nothing requires copying the chat itself into dashboard form.

**Future test:** the same chart component appears as a temporary inline response and as a durable dashboard chart, but with different lifecycle/state policy and without duplicated rendering implementation.

## 6. Learning methodology and skills checkpoint

**Teaching contract:** Show a small *application behavior* first; uncover the language mechanics and constraints through it. The learner writes the critical implementation. Use predictions, narrow hints, debugging, and architecture connections. Stop after feedback; wait for explicit 'next' before adding an exercise.

**JavaScript topics in learning order:** values vs variable bindings; object/array identity and shallow copies; `const` vs `let`; mutation vs reassignment; function parameters, scope, return values and side effects; object access with computed keys; closures; array transforms; asynchronous operations/errors; module boundaries.

**TypeScript:** structural typing, interfaces/types, unions and discriminants, narrowing, generics, inference, `unknown`, schema validation at runtime vs compile-time guarantees, capability contracts and safely typed composition specs.

**React:** rendering from data, props, state and events, component identity, keys, controlled input, hooks, state location, context, dynamic registry, lazy loading, unmounting and state restoration.

**Next.js:** app organization, server/client boundary, data fetching, server actions or route handlers, authentication/authorization boundary, serialization, persistence and production testing.

**Evidence from prior exercises (not production code):**

- [x] Can distinguish array/object reference identity from contents and predict shallow-copy/shared-array effects after guided correction.

- [x] Understands `const` protects binding reassignment, not object properties, after correction.

- [x] Correctly reasons about local parameter reassignment vs object mutation, function return vs side effect, and `return` ending execution after guided repetition.

- [~] Scope and variable visibility introduced but **not yet assessed**.

- [~] Computed property access `actions[mode]` understood in the context of chat modes.

- [ ] Independent code authoring exercises not yet verified.

- [ ] No TypeScript/React/Next.js working implementation verified yet.

**Rule:** Conceptual reasoning accomplishments are not evidence of production capability. Record actual code artifacts and tests separately.

## 7. Build roadmap with acceptance criteria

### Stage 0 — Repo, toolchain, and tiny executable experiments [ ] 

Output: working Next.js + TypeScript repository, simple JS/TS exercises and test runner; sensible directory structure without premature framework abstractions.
Verify: user runs a small function and test, edits it independently, and can explain why it works.
Learning: JavaScript scope/objects/functions, modules, TypeScript basics.
Note: user previously reported a repository named `inrendering`, but its current contents are **not verified here**.

### Stage 1 — Addressable messaging data model [ ] **PLANNED, NOT THE DEFAULT NEXT BUILD**

Output: plain JavaScript model for a message with several stable-ID segments and a reply referencing two distinct segments without duplicating source text.
Verify: console output or small tests demonstrate identity, references, missing-segment behavior, and separate authored reply content. The learner writes the core.
Learning: arrays/objects, functions, parameters, lookup, IDs, return values.

### Stage 2 — Minimal interactive chat UI [ ]

Output: React interface that displays segment-bearing messages, selects multiple noncontiguous reply targets, composes a response, and displays linked references.
Verify: selecting passage A and C, leaving B untouched, still preserves A/C through submission and navigation. Draft and scroll survive switching workspaces.
Learning: React components/props/state/events, stable keys, controlled inputs.

### Stage 3 — Context paths and conventions resolver [ ]

Output: ordinary TS resolver that derives local scope/frame from a supplied path/context and returns structured decisions.
Verify: two domains resolve different local capabilities; invalid or missing context gives a safe, explainable result. No agent gets full catalogue by default.
Learning: TypeScript unions, discriminated types, generic functions, pure functions, modules.

### Stage 4 — Functional capabilities and shared UI catalogue [ ]

Output: registry of backend operations with input/output contracts; separate registry of renderable components; explicit binding/adapter layer.
Verify: one data-producing capability can feed two presentation components and one UI control can bind to two appropriate operations without hardcoded domain logic.
Learning: typed contracts, validation, async, error handling, API boundaries.

### Stage 5 — Frame and layout composition + inline UI [ ]

Output: a frame restricts capability exposure; layout mounts only needed components; inline chat chart/form/card renders through same registry used elsewhere.
Verify: locally allowed component renders and functions; forbidden action fails at actual execution boundary; unseen components are not mounted.
Learning: composition, React renderer, context, lazy imports, state ownership.

### Stage 6 — Distinct chat modes and agent supervision [ ]

Output: MAIN chat plus one domained agent/task chat and one workflow-type interaction, differing in capability availability and required human interaction.
Verify: switching contexts does not leak tools or irrelevant state; structured approval/inputs occur precisely where required.
Learning: application architecture, event flows, permissions.

### Stage 7 — Identity, persistence, cache and lifecycle [ ]

Output: independent durable message/content records, draft persistence, instance state storage, data caching, invalidation and restoration.
Verify: chat/workspace switches and unmounts preserve intended drafts/anchors/state; stale data invalidates correctly; dashboard instances don't collide.
Learning: storage, IDs, lifecycle, React reconciliation, cache design.

### Stage 8 — Chat-directed dashboard builder [ ]

Output: agent proposes a composition from permitted available components/functions; saved dashboard exists independently of its source conversation.
Verify: build, preview, confirm, save, reopen, modify and delete one working dashboard. Reuse shared renderer; enforce operation authorization.
Learning: declarative schemas, validation, persistence, execution boundaries.

### Stage 9 — Semantic archive and adaptive behavior [ ]

Output: selective MAIN archive retrieval and traceable capture of user-approved valuable ideas/decisions; scoped recommendations for compositions based on actual usage.
Verify: relevant history recovered with provenance; no irrelevant whole-archive injection; user can inspect/correct captured items.
Learning: indexing, retrieval, model orchestration, summarization, consent.

### Stage 10 — Reliability and productization [ ]

Output: test suite, security review, performance budgets, instrumentation, documentation, onboarding and optional reusable framework surface.
Verify: measurable correctness, responsiveness, restricted tool exposure, recoverability and use by someone other than original designer.
Learning: performance, testing, threat modeling, deployment.

## 8. Proofs that could falsify the architecture

- [ ] **Granular replying:** Can anchored, multi-target replies remain reliable after edits/reflows, or is a richer document model needed?

- [ ] **Resolver complexity:** Can conventions reduce configuration while remaining transparent and testable, or does implicit behavior become a debugging burden?

- [ ] **Scope containment:** Can agents be supplied with genuinely minimal manifests without losing necessary task functionality?

- [ ] **Capability bindings:** Can backend contracts and UI components be composed without a brittle explosion of special-case adapters?

- [ ] **Frame boundary:** Can frame, layout, component and state responsibilities remain separable in real UI workflows?

- [ ] **Lifecycle:** Can virtualized/unmounted UI retain intended state efficiently with explicit ownership?

- [ ] **Dashboard builder:** Can the agent create and revise validated compositions safely without generating arbitrary runtime code?

- [ ] **Learning pace:** Can user explain and independently change the function after each lesson?

For each proof: record hypothesis, prototype, test, actual observation, decision. Failed assumptions are useful results, not reasons to silently rewrite project history.

## 9. Decision register

| ID | Decision | Status | Rationale |
|---|---|---|---|
| D-001 | One persistent MAIN chat is the primary interaction environment | Agreed / unbuilt | Personal semantic research and archive-backed thinking |
| D-002 | Distinct domained/agent/workflow chats | Agreed / unbuilt | Different complexity, context and human effort |
| D-003 | Addressable internal passages and noncontiguous multi-target replies | Agreed / unbuilt | Preserve distinctions lost by linear message replies |
| D-004 | Inline interactive components in chat | Agreed / unbuilt | Sharper information acquisition and clearer outputs |
| D-005 | Frame sets functional conditions; layout sets presence/arrangement | Agreed / unbuilt | Separate capability from presentation |
| D-006 | Local capability projections from global registries | Agreed / unbuilt | Restrict tool context; minimize irrelevant exposure |
| D-007 | Backend authorization independent of tool visibility | Architecture guardrail | Security boundary |
| D-008 | Dashboards are separate artifacts created/configured from chat | Agreed / unbuilt | Correct distinction between builder and artifact |
| D-009 | Single shared renderer/components across surfaces | Agreed / unbuilt | Reuse without per-domain duplication |
| D-010 | Application-first, learner-authored coding exercises with pauses | Agreed / active | Internalize language constraints by implementation |
| D-011 | Start with messaging data model before sophisticated renderer | Superseded as mandatory next step | Must not treat chat as the root of the self-expanding agent command center |

**Open decisions:** Exact anchor persistence representation; frame inheritance/extension semantics; event versus snapshot state persistence; canonical identity namespace; API capability schema and validation library; archive capture and review controls; local vs global cache invalidation; storage design. Choose via experiments, not from speculative elegance.

## 10. Current progress snapshot

**Date:** 2026-11-29
**Product definition:** Strong conceptual alignment on MAIN chat, domained chats, inline components, anchored replies, frame/layout distinction, context locality, dynamic functional/UI registries, chat-directed persistent dashboards. **No implementation validation yet.**

**Learning:** Guided JS reference, binding, mutation, function and return exercises explored. Scope exercise awaits consolidation. User requested an application-first approach and time to comment after feedback.

**Code/repo:** [mementoshift-byte/inrendering](https://github.com/mementoshift-byte/inrendering) verified on GitHub (default branch `main`). As of 2026-11-29 its root contains `README.md`, `AGENTS.md`, and `docs/`, with no Next.js scaffold at root. User states all existing repository contents (README.md, AGENTS.md, docs/) are obsolete and must not be used as current architecture or implementation instructions. Repository remains the intended GitHub remote, but begin a fresh application implementation after cloning; do not delete legacy files without an explicit decision. Local clone, toolchain and application execution not yet verified.

**Active milestone:** Fresh local Next.js/TypeScript project runs, including root layout, page, corrected ESM configuration and React controlled input (reported and browser-verified by user, not yet committed to GitHub). No mandatory message-first step. Preserve the precise user-designed mechanisms in [MECHANISMS.md](MECHANISMS.md); actual next implementation must be chosen against those mechanisms, not inferred from generic tutorial ordering.

**Current blockers:** Local working Next.js files are not visible in the GitHub remote; do not claim remote verification or ask the user to repeat the architecture. Need a verified repository-backed implementation checkpoint before the next durable technical milestone.

**Next session opening:** Read [MECHANISMS.md](MECHANISMS.md) before deriving any next steps; it records causal rules and separations that were repeatedly lost in summary. Reconcile this with the latest working code; never resurrect a superseded chat-first lesson sequence.

## 11. Context preservation and deliberate decay policy

**Tier A: Preserve long-term (always reload).** Product charter, non-negotiable invariants, core architecture, decision register, critical UX constraints, learning method.

**Tier B: Rolling active window.** Current stage, implementation evidence, last exercise, active bug, immediate next step, current risks. Update this after each meaningful coding session; replace superseded details rather than accumulating noise.

**Tier C: Decision/archive record.** Important alternatives rejected, discoveries, experiments, evidence, and rationale. Keep for audit without putting all of it into daily working context.

**Tier D: Exploratory parking lot.** Speculative designs, aspirational features, possible future abstractions and examples. Keep only when they may materially affect future choices; otherwise let them drop from the working summary.

**Promotion rule:** Move something from exploration into core only when the user explicitly endorses it as a principle or an experiment establishes it. Otherwise label it provisional.

**Truth rule:** Never claim automatic deletion/forgetting of past chats or memory. 'Decay' here means *stop feeding low-priority detail into the active working summary*, not erasing stored conversations.

**Session update rule:** After a significant lesson, coding checkpoint, architectural decision, or tested prototype, update the snapshot, relevant phase checklist, decision log, and next step. Do not mark anything verified without evidence.

## 12. Checkpoint template (append/update on each actual session)

**Date / session:** [YYYY-MM-DD]
**Focus:** [one sentence]
**Code changed:** [file(s), functions, commits if available]
**What works, with evidence:** [manual run/test/output]
**What failed or changed:** [diagnosis]
**Language constraints learned:** [mechanism, not syntax memorization]
**Architecture decisions:** [accepted / provisional / rejected]
**Active next action:** [ONE concrete implementation step]
**Questions on hold:** [parking-lot links or brief items]

### Initial checkpoint — 2026-11-29

Focus: Define canonical roadmap and decide on message-data-model-first teaching. Code changed: none inspected. Evidence: conceptual agreement and guided JS exercises only. Next action: user-authored message-segment and two-target reply data model.
