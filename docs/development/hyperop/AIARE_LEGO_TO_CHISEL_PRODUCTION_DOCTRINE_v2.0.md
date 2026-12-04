# RECKLESS ELEMENTS — AIARE LEGO-to-Chisel Production Doctrine

**Version:** 2.0 — Approved Consolidated Edition  
**Approved:** 4 December 2026  
**Status:** Approved studio production method  
**Governing philosophy:** HYPEROP — Master Development Philosophy v1.2  
**Scope:** New game concepts and authorized game-production work across RECKLESS ELEMENTS.  
**Authority:** This is a companion production method. It does not replace HYPEROP v1.2, override a project constitution, reopen an approved engine decision, or establish narrative canon.

---

## 1. Mission

Develop original, commercially viable games through the fastest practical route from creative vision to a complete, recognizable, playable experience.

The method prioritizes:

- Maximum reuse of suitable, proven functionality.
- Minimum necessary original engineering.
- Codex-led technical implementation and integration.
- The earliest possible playable proof of the intended game.
- Original creative development concentrated where it creates the identity and value of the IP.
- Evidence-based verification rather than assumptions about automation, compatibility, or productivity.

The creator supplies the vision, makes consequential creative decisions, and accepts the experience. Codex and other approved tools perform as much of the programming, configuration, assembly, debugging, testing, and repetitive technical work as their verified capabilities allow.

## 2. Governing principle

> **Start with the original vision. Find the closest complete working foundation. Assemble the playable game. Prove the experience. Chisel the original creation.**

We do not invent a game around whatever assets happen to be available.

The original concept determines which systems, frameworks, templates, modules, and tools are worth selecting. Existing technology supplies the structure; original development supplies what that structure cannot adequately deliver.

The objective is not the largest amount of reused code or the smallest possible amount of code. It is the **lowest total remaining effort required to produce the intended, accepted player experience**.

## 3. Relationship to HYPEROP

HYPEROP v1.2 remains the approved studio-wide philosophy:

**Preserve the experience. Minimize the machinery.**

The LEGO-to-Chisel doctrine translates that philosophy into a practical game-production method.

It retains HYPEROP's governing priorities:

- Fun before optimization.
- A complete playable experience before broad infrastructure.
- Concrete implementation before generalization.
- Reuse before unnecessary original engineering.
- Complexity only where it creates player-facing or production-facing value.
- Measurement on the actual target rather than theoretical claims.

The method also respects the approved principle of **Minimum Necessary Development**: define enough of an IP to make its foundations coherent and usable without prematurely completing every detail. Any first-game-only principle such as Perceptual Completeness applies only within its separately approved scope; it is not a blanket reduction in the rigor of an IP's underlying creative foundations.

Project-specific constitutions, creator-approved specifications, existing engine decisions, and explicit production constraints remain authoritative within their scope.

## 4. The production sequence

### Stage 0 — Preserve and establish the original vision

Capture the original idea and supplied material before refining it. Preserve the creator's original wording, references, sketches, variants, and distinctive details.

Establish, as far as currently known:

- The central player fantasy and intended experience.
- The main player activity or core verb.
- The signature mechanic or interaction.
- The intended gameplay loop and session experience.
- Genre, perspective, platform, and relevant target hardware.
- The identity-defining qualities that must survive implementation.
- Known constraints and the assumptions most capable of changing the direction.

An incomplete idea may proceed with unresolved fields. Do not invent answers merely to complete a template. Separate original source material, working interpretation, proposals, creator-approved decisions, and implemented results.

### Stage 1 — Define the experience to be proven

Translate the vision into observable gameplay requirements.

Identify:

- The signature interaction.
- The smallest enjoyable expression of that interaction.
- The shortest meaningful gameplay loop.
- The complete loop the player must eventually be able to start and finish.
- The feedback, consequences, rewards, and motivation to continue.
- The minimum evidence that would justify proceeding, revising, or stopping.

The signature mechanic must influence the choice of foundation. A framework that supplies many systems but cannot support the defining interaction is not a suitable foundation.

Where a small, inexpensive proof can resolve a consequential design uncertainty, perform that proof before committing to extensive assembly.

### Stage 2 — AIARE functional discovery

Analyze reference games and existing implementations to understand the behaviors required by the intended experience.

Convert relevant observations into a functional requirements inventory. Examine what a system does, how the player interacts with it, what state it changes, what other systems it depends on, and what constitutes successful behavior.

Search in this order of evidence:

1. Existing studio and project documentation.
2. Official engine documentation and native functionality.
3. Complete project templates, samples, and source-available implementations.
4. Commercial frameworks and marketplace packages with suitable licenses.
5. Observed gameplay behavior and focused technical investigation.
6. Specialized reverse engineering only when a material question remains unanswered and the investigation is authorized.

AIARE is a supporting research and verification method, not a mandatory prerequisite for every task. Use the least expensive investigation that can answer the question. Stop when the evidence is sufficient to make the production decision or when the remaining uncertainty is clearly stated.

Reference analysis is for understanding and reproducing functional principles in an original implementation. It does not grant permission to copy protected code, assets, music, writing, or distinctive expression.

### Stage 3 — Complete chassis discovery and selection

Search for a complete, coherent gameplay foundation before collecting individual modules.

A suitable chassis may be a complete game template, starter project, gameplay framework, sample game, or an existing project foundation. Prefer one that already supplies the largest useful portion of the intended experience.

Evaluate candidates by:

- Fit with the original vision and signature interaction.
- Completeness of the required gameplay systems.
- Compatibility with the selected engine and project version.
- Ownership of shared state and integration boundaries.
- Quality, maintainability, documentation, and demonstrated functionality.
- Codex accessibility and verified editor/tool integration.
- Commercial licensing, redistribution rights, and provenance.
- Dependency count, version stability, support, and future maintenance.
- Purchase, integration, testing, adaptation, and removal costs.
- Total remaining work to reach the first playable greybox.

Choose the foundation with the best overall fit and lowest total remaining effort—not the most features, the most plugins, or the largest advertised toolset.

Prefer one primary gameplay framework. Add only the smallest number of compatible supporting modules needed to satisfy requirements. Do not assemble unrelated systems before establishing that they can coexist.

### Stage 4 — LEGO macro assembly

Use the following implementation hierarchy:

1. Reuse working functionality already present in the project.
2. Use the selected chassis and its existing systems.
3. Configure existing features, data, prefabs, editor tools, and native engine functionality.
4. Add compatible prebuilt modules or plugins only where a real gap remains.
5. Connect systems through their existing interfaces, events, data structures, or visual scripting.
6. Have Codex create the smallest necessary integration bridge.
7. Adapt an existing implementation when configuration and bridging are insufficient.
8. Build an original system only when the preceding options cannot adequately deliver the requirement.

Codex is responsible for technical inspection, setup, configuration, integration, adaptation, debugging, testing, and build operations wherever the available tools support those actions.

The creator should not be required to write routine gameplay code. Manual creator programming is not the intended production model. Creative direction, consequential decisions, playtesting, and acceptance remain creator responsibilities.

Use editor automation only when the specific integration has been verified in the actual development environment. A documented or advertised capability is not proof of local operation. If direct editor control is unavailable, use the best verified alternative and report any necessary manual operation honestly.

### Stage 5 — First playable greybox and complete-loop proof

The first major production milestone is a standalone, playable approximation of the intended game.

Use placeholder art, temporary UI, simplified effects, and basic environments where appropriate. Prioritize complete behavior over graphical fidelity.

The greybox must:

- Demonstrate the signature interaction in playable form.
- Connect the necessary systems into the intended core loop.
- Allow the player to start, act, receive feedback, experience consequences, and complete the prototype objective.
- Produce the expected reward or state change.
- Be testable in a reproducible build or the appropriate playable environment.
- Preserve the intended identity rather than merely resembling the chosen template.

Test every major integration. A successful compile, editor screenshot, or isolated animation is not proof of a complete playable experience.

If the signature mechanic, system ownership, or core loop fails, correct the foundation before scaling content or investing in polish. Do not continue building on a chassis that has proved unsuitable.

Preserve working checkpoints and recoverable versions throughout assembly.

### Stage 6 — Chisel and sculpt the original IP

Once the assembled game proves its overall shape, progressively refine it into the intended original creation.

Develop or replace what is necessary to establish:

- Original mechanics and distinctive interactions.
- Character identity, behavior, and animation.
- Art direction, environments, objects, and visual language.
- Narrative, dialogue, worldbuilding, and presentation.
- Sound, music, effects, camera, feedback, and game feel.
- Progression, balance, encounter design, and content.
- The visual and experiential qualities that distinguish the IP.

Preserve reliable existing components unless changing them is necessary to realize the original vision. Do not rewrite working systems merely to make them proprietary.

This is where original development is concentrated: in the details that create the game's identity and player-perceived value.

### Stage 7 — Production, polish, and release readiness

Expand the proven foundation into the required game.

Develop content and production pipelines only as actual repetition justifies them. Validate representative gameplay, target hardware, performance, accessibility, onboarding, reliability, and quality.

Optimize measured bottlenecks. Do not promise a percentage of time or engineering savings without a relevant baseline and actual results.

### Stage 8 — Capture proven production knowledge

Extract reusable components from successful production only after they have demonstrated reliability in an actual game.

Record what is reusable, what remains project-specific, its dependencies, limitations, interfaces, and verified test coverage. Do not build a large universal studio framework in anticipation of hypothetical future projects.

Each completed project should make the next project easier where genuine reusable patterns exist.

## 5. Non-negotiable integration discipline

### One primary owner for shared state

Where practical, one primary framework owns each shared gameplay responsibility. Define clear ownership for input, character state, movement, combat, inventory, progression, saving, and other shared systems.

Supporting modules must connect through documented interfaces. Do not permit competing frameworks to independently control the same state without an explicit integration design.

### Compatibility and licensing

Before importing a framework, module, asset, or plugin:

- Confirm engine and version compatibility.
- Inspect dependencies and known conflicts.
- Identify the authoritative owner of shared systems.
- Verify the commercial license and permitted use.
- Preserve source and version provenance.
- Pin dependency versions during prototype development.
- Establish how the component can be tested, updated, or removed.

A purchased or publicly available asset is not automatically suitable for every commercial use.

### Project and engine selection

Choose the engine and technical foundation for each new concept according to the best available fit, existing functional systems, development constraints, and verified AI-tool compatibility.

Unity, Unreal, and Godot are options, not studio-wide mandates. Do not migrate an existing project merely to obtain a different visual scripting system or automation tool. An approved project engine decision remains in force unless explicitly reconsidered.

### Proportionate automation

Prefer existing, reliable tools over custom orchestration infrastructure. Do not install multiple overlapping agent harnesses, automation bridges, or optimization layers without a demonstrated need.

The current operating constraint is to use the existing ChatGPT/Codex subscription, without API keys, pay-as-you-go API inference, or additional model subscriptions unless the creator changes that requirement. Proposed tools such as T3 Code, PStack-T3, Promptfoo, or editor MCP integrations remain optional until their actual compatibility and value are verified.

### Checkpoints and change control

Maintain recoverable project states, isolated changes where appropriate, and clear acceptance conditions. Report completed, failed, blocked, and untested work accurately. Do not claim an operation, editor action, test, or build succeeded unless it was actually verified.

## 6. Evidence and success measurement

Evaluate four separate outcomes:

1. **Functional correctness:** Do the integrated systems work?
2. **Player experience:** Is the intended interaction enjoyable, understandable, and responsive?
3. **Technical performance:** Does the build meet measured requirements on its intended target?
4. **Creative fidelity:** Does the result express the approved identity and direction of the IP?

For a representative assembly experiment, record:

- Existing functionality reused.
- New code and integration work required.
- Manual editor intervention.
- Time to first playable build.
- Integration failures, defects, and rework.
- Completion of the intended gameplay loop.
- Playtest findings and acceptance results.
- Resource or usage information where reliably available.

Use evidence labels when they materially clarify a decision: source-documented, source-reported, independently corroborated, locally tested, inferred, proposed, or unknown/not tested.

Do not claim that the method eliminates a fixed percentage of development time, code, or labor. Its effectiveness must be established through actual projects and comparable measurements.

Commercial demand is a separate question from creative merit and technical feasibility. Conduct market or buyer validation when making a consequential commercial decision; do not turn every early creative idea into a market-research exercise or treat AI-generated market analysis as proof of demand.

## 7. New concept intake

Every new game idea enters through a lightweight concept record. Preserve the original idea and allow unknown fields to remain open. Do not force premature engine, framework, feature, or production decisions.

### Concept intake card

- **Working title:**
- **Original idea / source material:** Preserve the creator's wording and references.
- **Player fantasy:** What should the player feel they are doing?
- **Core verb:** What does the player primarily do?
- **Signature interaction:** What makes this game distinct?
- **Short gameplay loop:** What does the player repeatedly do, decide, and experience?
- **Session experience:** What constitutes a satisfying play session?
- **Identity requirements:** What must not be lost during simplification or assembly?
- **Reference works:** Which specific behaviors or design principles are worth studying?
- **Platform and constraints:** Target platform, hardware, engine constraints, team, and relevant production limits.
- **Highest-consequence unknowns:** Which unanswered questions could materially change the design or foundation?
- **Minimum fun proof:** What is the smallest playable test that could demonstrate the central activity?
- **Current disposition:** Captured, clarifying, research, proof, chassis selection, assembly, chisel, production, or parked.

### Intake rules

- Capture first; analyze second. Never overwrite the raw idea with its first interpretation.
- Preserve distinctive details, alternatives, and unresolved creative material.
- Separate established creator direction from assistant proposals and technical assumptions.
- Assess creative value, technical feasibility, and commercial readiness separately.
- Identify only the uncertainties capable of changing a consequential decision.
- Select one useful next action rather than automatically launching every research or production phase.
- An idea may remain archived or dormant without being rejected or discarded.

## 8. What this doctrine does not require

This method does not require:

- Zero programming or zero technical work.
- A guarantee that Codex can autonomously operate every editor.
- A specific engine, visual scripting language, marketplace, or orchestration product.
- A collection of unrelated modules when one coherent foundation is better.
- Deep reverse engineering for ordinary development tasks.
- A universal production framework before a playable game exists.
- A market study for every creative concept.
- A promised 90% or 95% reduction in production effort.
- Replacing existing approved project architecture without evidence and authorization.

It does require the studio to search seriously for existing solutions, minimize unnecessary original engineering, test the actual result, and reserve original development for what the intended experience genuinely needs.

## 9. Success criterion

A RECKLESS ELEMENTS concept should progress from its original creative vision to a recognizable, complete playable game primarily through the discovery, selection, configuration, assembly, and adaptation of suitable existing technology, with Codex performing the technical work wherever its verified capabilities allow.

The assembled foundation is then refined into a distinct, polished original product.

**Final directive: Find the right chassis. Assemble the functional game. Prove the experience. Chisel the original creation.**
