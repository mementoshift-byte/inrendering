# Inrendering: Mechanism Contracts

**Purpose:** Preserve previously articulated *behavioral mechanisms and constraints*, not just feature names, technology topics, or a proposed build order. The starting implementation is intentionally fresh. This document does not instruct anyone to reuse old Figma assets or old code.

**Status:** Recovered architecture claims from discussions through 2026-12-01; not all relationships are formally settled or implemented. Do not equate this specification with code already written. Preserve uncertainty instead of filling gaps with familiar framework conventions.

## Core operating principle

Inrendering is a self-expanding AI agent command center: an adaptive functional environment for the user's life and work. A MAIN low-friction capture conversation contributes to a semantic knowledge environment. Agent, workflow, and task conversations are collaborative working surfaces. Domains, dashboards, automation, notifications, and generative application spaces have separate identities and lifecycles. None of these surfaces is the architectural root by itself.

**Do not turn this premise into “build a messaging app first,” “build a renderer first,” “learn a generic TypeScript curriculum first,” or “recover legacy implementation first.”** The user's need is to learn to implement the precise mechanisms already contemplated, incrementally and through usable code.

## M01. Invocation position determines local possibilities

- The application has a global integration environment containing shared rendering and capabilities.
- One renderer can be invoked in different localities. The position/context of invocation determines relevant implications and the geometry of permitted interactions.
- A path such as `A.B.C` may convey relative identity, locality, and constrained possibilities. Naming conventions/identity paths reduce repeated configuration but must not be mistaken for authorization.
- **Preserve:** local composition is not equivalent to a global component lookup with no context.
- **Unknown:** exact namespace grammar and collision/version rules.

## M02. Context, domain, frame, layout, and components are distinct

- **Context/locale:** locally meaningful environment in which intent and options are interpreted.
- **Domain:** a contextual identity/separation boundary, with domain conventions and constraints; not simply a conversation folder or a synonym for frame.
- **Frame:** an integration/operating layer with richer local context than an agent necessarily sees; influences accessible tools, component options, interaction modes, and lifecycle.
- **Layout:** arrangement, mounting, navigation and visible structure, distinct from available functions and context.
- **Component:** reusable implementation of an interface primitive that may appear in multiple frames/domains/surfaces without needing multiple definitions.
- Each layer/context constrains downstream choices; decisions should remain compatible across adjacent layers and should not silently mutate upstream definitions.
- These are distinct responsibilities. Earlier discussions considered a global → frame → domain → content layering, and layout as another integration layer; **do not hardcode a fixed implementation hierarchy until the exact relation is tested**. Domain conventions, function availability and component availability remain separate mechanisms from a chat frame.
- **Unknown:** exact evaluation order for overlapping domain/frame/context inheritance.

## M03. Agent intent is not the final component specification

- Agents can express intent; a local interpreter resolves that intent against context, conventions, available components/functions and applicable constraints.
- The frame/context can carry more information than the agent should need to hold or select explicitly.
- Example: an agent requesting a way to confirm a simple action does not need to know the complete global UI component catalogue or choose a specific runtime component implementation.
- **Preserve:** the semantic/local resolution stage between intent and UI composition; do not make every agent generate unconstrained component trees.

## M04. Global registries and local projections

- Globally available operations/APIs and renderable UI components have discoverable contracts and stable identities.
- A domain/frame/context determines which operations and UI possibilities are locally relevant and exposed; an agent should not be given the entire global registry by default.
- A capability or component may be visible through multiple frames intentionally; scope and integration conditions can differ by invocation.
- A function/component being globally registered is **not** permission to execute it. Runtime validation, authentication and authorization independently guard operations.
- **Unknown:** inheritance, explicit extensions, dependency resolution, priority and precedence rules.

## M05. Generative composition produces independent environments

- AI interaction may request a dashboard or application composition based on appropriate available UI/functional building blocks.
- The created dashboard/application is not a chat converted in place: it has independent identity, layout, state, permissions and lifecycle.
- Components can be shared across chat, dashboards and apps. A new functional need may be added/integrated from within Inrendering with the AI as collaborator, not only visually rearranged.
- **Preserve:** the ability to expand functional capability, not just generate static UI.
- **Unknown:** exact safe extension pipeline and definition/version migration mechanics.

## M06. Messaging is a working surface, not the domain itself

- **MAIN:** a single low-friction content-farming/concept capture stream; capture and selectively retrieve meaningful material without requiring manual organization.
- **Agent/workflow/task chats:** WhatsApp-like working surfaces for interacting with agents, workflows, automation decisions and content creation.
- **Workflow chats:** can receive concise inline controls for simple decisions.
- **Temporary task chats:** may be opened by a timed or conditional task for complex work and removed once finished. Other chats persist where appropriate.
- Message content may contain independently addressable passages, anchors, and inline components; multiple noncontiguous references must survive replies.
- **Preserve:** domain context, conventions, capabilities and component choices must not be conflated with a chat's frame.

## M07. Domains are endpoints for coordinated work

- A domain can exist for Gmail, LinkedIn post creation, a webshop, or another activity; these are illustrative, not hardcoded domain types.
- Domain conventions and locally relevant operations/components influence how agents, workflows, and user interfaces behave within it.
- A scheduled/watcher event may post a notice to a channel, insert a compact inline action into an established workflow conversation, or create a dedicated task/agent chat if a complicated issue needs to be worked through.
- **Preserve:** watcher, scheduler, automation, notification channel, agent conversation, and domain are separate concepts connected by context, not one “chat feature.”

## M08. State, identity, and lifecycles are separate from visibility

- Distinguish durable definitions, runtime component instances, mounted visible elements, unmounted-but-recoverable local state, data caches, conversations, dashboards, and automations.
- React state alone does not satisfy persistence.
- State, draft, selections, anchors and work-in-progress may need to survive switching context or UI unmount.
- **Unknown:** storage strategy, versioned anchors, cache invalidation, authorization policy format.

## M09. How to preserve the mechanisms while learning

A mechanism is not “documented” merely because its name appears in the roadmap. For each mechanism added to code:
1. Preserve the user-articulated **inputs/context**.
2. Record **resolution/decision rules**, including who/what performs the decision.
3. Record **outputs and side effects**.
4. Record **scope, authorization and lifetime** separately.
5. Express at least one **observable behavior or test** that distinguishes it from a generic simplified alternative.
6. Mark genuine unknowns explicitly; do not “solve” them through assistant guesses.
7. Implement one small usable slice, with user-authored code and explicit TypeScript explanations; progress is verified by working behavior, not architectural restatement.

**Anti-loss check:** Before suggesting a coding step, identify exactly which known mechanism it implements or tests and what it leaves deliberately unresolved. If it is just a generic TypeScript or React exercise, it is not automatically an Inrendering milestone.

## Current implementation evidence (2026-12-01)

User reports that the **local** fresh Next.js/TypeScript application runs, including `app/layout.tsx`, `app/page.tsx`, a controlled React input, and corrected ESM package configuration. React input state updates visibly. GitHub does **not** yet contain those local files; do not assert they are committed or independently inspected. No renderer, domain resolver or dynamic capability system is verified.

**Important:** This file preserves causal constraints but is not a complete formal specification. When needed, recover *specific original distinctions* from earlier conversations rather than treating assistant-written paraphrases as infallible. Avoid making the user reconstruct foundational decisions.
