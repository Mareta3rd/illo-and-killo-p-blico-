# AI HANDOFF — Arsa & Pisha Semantic Model

## Purpose
Build a deterministic semantic/evidence architecture for the **Arsa & Pisha** project. External AI providers are evidence sources or candidate generators only, according to their explicit provider contract; **Core owns canonical claims, evidence contracts, snapshots, evaluation, regression detection, audit, routing, and final decisions**.

## Working principles
- Do not invent facts, files, paths, test results, APIs, or project state.
- Never put API keys/secrets in chat, source code, commits, issues, or tests.
- Fix every failing test before advancing.
- After meaningful integration blocks, run the complete test suite.
- Prefer small, reversible architectural steps and preserve the Core boundary.
- Do not lower the canon quality bar merely to obtain more examples.
- Treat historical Illo & Killo material as reference/inspiration only unless a documented decision explicitly promotes an element into current canon.
- Provider output must never silently become canon or a Core decision.
- Record major technical and artistic decisions here so future sessions do not depend on conversation memory.

## Current branch and checkpoint
Active branch: `assistant/collaborative-work-envelope` (collaborative-protocol work).
Green consolidated branch: `feature/semantic-model` at `d06612c`.
Previous green prototype checkpoint: `assistant/local-qwen-decision-prototype` at `2d49b7c`.

### Verified closure status
The historical-corpus cleanup block is **CLOSED and GREEN**.
The semantic-context block and subsequent DecisionProvider architecture blocks are recorded below with their own verification history; the latest verified repository state is the benchmark checkpoint recorded later in this handoff.

Confirmed in the Codespace immediately before closure:
- historical corpus rename/classification completed;
- 10 historical image files are present under the intended `history/creative-corpus/` subdirectories;
- original numeric generation IDs are retained in every semantic filename;
- `git diff --check` passed with no output;
- complete test suite: **542 passed, 49 subtests passed in 19.32s**;
- commit `a222fa0` created and pushed successfully to `origin/feature/semantic-model`;
- `bash scripts/close_work_block.sh` completed successfully and reported checkpoint `a222fa0` with clean working-tree/diff checks.

The ten semantic filenames are:
- `APO-001_pesca-barca_1788957758584.png`
- `APO-002_portada-parodia-sierra-nevada_1788957758616.png`
- `APO-003_guitarra-baile_1788957758655.png`
- `APO-004_vespino-fuga_1788957758694.png`
- `APO-005_jamon-golpe_1788957758729.png`
- `APO-006_guitarra-persecucion_1788957758750.png`
- `APO-007_guitarra-confrontacion_1788957758780.png`
- `APO-008_titulo-personajes-variante_1788957758814.png`
- `KAI-001_espetos-en-barca_1788958159854.png`
- `KAI-002_jamon-mosquito_1788958159883.png`

The repository now has durable work-block guardrails in `docs/WORK_BLOCK_PROTOCOL.md` and `scripts/close_work_block.sh`. The protocol requires a coherent block to be solved, verified, inspected, committed, pushed, handed off, given one next direction, and then stopped. The closure script runs the complete suite, whitespace validation, working-tree/diff inspection and checkpoint reporting; it deliberately does not commit, push or edit the handoff automatically.

## Current creative canon
The repository currently has **Arsa & Pisha as the active creative canon**. Illo & Killo are historical development material, not current character canon. Earlier Xoxo terminology is historical/intermediate and must not be treated as the active name.

## Current canonical characters
The structured character catalog defines:
- `arsa` / **Arsa**: co-lead; white pelage; yellow-blonde flame-like crest; green scarf; black three-finger hands; black hooves; short flame tail; stylized equine hint; high-energy, impulsive, mischievous, expressive and tender behavioral grammar.
- `pisha` / **Pisha**: co-lead; red pelage; black spots; clavel; short rounded horns; black three-finger hands; black hooves; compact bovine hint; apparently calm, observant, innocent, proud, mischievous, absent-minded and tender behavioral grammar.

Important mature design decisions to preserve:
- Arms/hands and legs/hooves are distinct anatomical systems and must not collapse into the same visual treatment.
- Black three-finger hands and black hooves are deliberate recognition devices, not interchangeable anatomy.
- Animal identity remains suggestive rather than literal; Arsa is not a horse and Pisha is not a bull.
- The visual language is contemporary, high-quality and forward-looking, with a **small, controlled vintage/print-comic soul** where useful. Vintage is a seasoning, not a period imitation: never deliberately old-fashioned or viejuno.
- Anatomical comic markers are contextual and optional; their absence is not a canon failure.

Their relationship is explicitly modeled as inseparable companions with mutual trust, teasing, protection and shared mischief, with situational role switching and tenderness underneath the mischief. Neither is a permanent protagonist or helper.

## Current visual / humor canon
- One primary gag per illustration.
- Immediate first-read visual comprehension.
- Optional second-read surprise, irony, picardía or contextual detail.
- Absurd escalation from recognizable everyday logic.
- Physical, facial and gestural comedy that can work without dialogue.
- Conflict is playful rather than cruel.
- Tenderness remains protected even in acidic, obscene or black humor when context warrants it.
- Remove details that do not improve gag, reading, personality or composition.

Andalusia is layered as: structural/behavioral first, environmental second, ornamental third. Environmental and ornamental references support the gag rather than turning the universe into a tourist postcard.

## Current Gag 001
The current canonical object is the **semantic gag concept**, not the old raster image.

Current claim keys:
- `gag/001/composition/arsa_primary`
- `gag/001/composition/ham_primary`
- `gag/001/characters/pisha_reaction`

`gags/001_jamon.md` documents the current Arsa/Pisha semantic version. The former `gags/images/001_jamon.png` was removed from the active tree because it belongs to the previous visual base. A new current raster can be canonized later through deliberate review.

Gag 002 · Pesca is not current canon and its specification has been moved to historical material.

## Historical creative corpus
Previously developed material supplied during earlier creative work is intentionally preserved as **historical development corpus**, not canon.

### Arsa & Pisha Origins
Eight historical images. This is the first development stage: it is historically related to the project but is **not an early canonical version of current Arsa & Pisha**. In that stage the characters were a horse and a bull and several later decisions were discarded. Use these images only to study visual/gag mechanisms and evolution.

### Illo & Killo
Two historical images covering an espeto/fishing scene and a jamón/mosquito gag. This is the immediately previous development stage before current Arsa & Pisha. It may supply useful mechanisms and lessons, but it is not current canon.

The historical corpus is documented under `history/creative-corpus/` and is intended for extraction of successful mechanisms, lessons and reusable ideas only after revalidation against current canon. The corpus is now classified semantically while retaining each original generation ID for traceability.

Historical naming/classification rule: classify by **content + gag/mechanism**, not by guessed chronology. The current archive follows that rule through descriptive names such as fishing/pesca, parody-cover, guitar/dance, Vespino/fuga, jamón impact, guitar chase/confrontation, title variants, espeto/fishing and jamón/mosquito.

## Repository cleanup completed
Current-facing roots have been evolved to Arsa & Pisha, including:
- `model-sheets/arsa.md`
- `model-sheets/pisha.md`
- `prompts/maestro.md`
- `prompts/gag.md`
- `prompts/model-sheet.md`
- `docs/CANON_100.md`
- `docs/SEMANTIC_MODEL.md`
- `docs/INDEX.md`
- `.github/agents/semantic-boundary-engineer.agent.md`

Obsolete `model-sheets/illo.md`, `model-sheets/killo.md` and current `gags/002_pesca.md` were removed from active roots. `docs/SESSION_HANDOFF.md` is historical/superseded and points to this file as the durable source of continuity.

The GitHub repository slug itself still contains the historical name because renaming the remote repository is a separate GitHub administration action; do not rename or recreate the repository implicitly during development.

## Validated architecture
The project has tested boundaries for:

`provider → ExternalEvidenceRecord → ProviderEvidenceObservation → EvidenceSnapshot → contractual evaluation when applicable → Core pipeline/evaluator → Core decision`

Earlier gateway/registry/orchestrator, regression, semantic-audit and execution-audit layers remain part of the validated architecture.

## Gemini
Gemini is a validated external evidence provider. Its provider-specific transport and adapter enter through the common observation/snapshot path.

Previously validated live configuration included real runs against the earlier Gag 001 image, with evidence entering Core and a final Core decision of `accept`. Those experiments remain historical evidence of the provider integration; the old image is no longer the current canonical raster.

Gemini stability/composition tests and experiment scripts use the current Arsa-based claim keys.

## OpenAI
OpenAI Phase A exists as a provider-specific transport/adapter implementation, but an earlier real connectivity attempt returned `429 insufficient_quota`. Do not treat OpenAI as the next mandatory phase merely because older handoff text says so.

Any future live OpenAI work must verify the current SDK/API surface and model availability before implementation assumptions are made.

## Groq/Qwen
Groq/Qwen is already validated through the provider-neutral evidence path with a real multimodal Qwen 3.8 27B experiment using the earlier Gag 001 image.

The candidate-generation path exists through:
- `core/groq_qwen_candidate_executor.py`
- `core/groq_qwen_candidate_transport.py`
- `scripts/run_groq_qwen_candidate.py`

The default candidate model is `qwen/qwen3.8-27b`, and the transport requires structured outputs for the strict candidate schema. No automatic fallback is allowed.

The candidate transport is intentionally provider-specific and returns a `Candidate`; it must not return Core decisions or evidence-contract decisions. Forbidden fields include `accept`, `decision`, `evidence`, and `claim_key`.

## Current semantic-context block — CLOSED AND GREEN
The planned next target is now being implemented: a **small, deterministic semantic context** for `CompiledPrompt` derived from authoritative current repository data and selected current documentation.

Implementation now present on the branch:
- `core/semantic_context.py` provides a bounded provider-neutral `SemanticContext` representation;
- `core/loader.py` loads the canonical `data/gag_001_claims.json` mapping;
- `core/prompt_compiler.py` attaches the semantic context while preserving the existing `context_summary` compatibility surface;
- `tests/test_prompt_compiler.py` contains focused tests for route relevance, Arsa/Pisha semantics, historical-boundary exclusion, boundedness and determinism;
- `tests/test_loader.py` verifies canonical Gag 001 claims are loaded.

The context is deliberately bounded and route-specific. Character entries are generated from the structured character catalog, including the separate hands/hooves anatomy; relationship entries come from the current relationship catalog; route-relevant decisions, objects, heritage, current gag claims and selected current documentation sections are included only where appropriate. An explicit boundary marks historical material as reference-only and excluded from active canon.

Important verification state:
- The semantic-context implementation was verified green in the Codespace: **546 passed, 49 subtests passed**.
- `bash scripts/close_work_block.sh` completed successfully, with `git diff --check` and working-tree/diff checks clean.
- Final semantic-context checkpoint: `562826c` (`record semantic context verification`).
- This block is closed. Do not reopen or modify it merely to support the next candidate experiment unless a new failing requirement is discovered.

The semantic context must remain deterministic, bounded, route/task-relevant and derived from authoritative sources. It must not invent missing semantics, mutate canonical data, or allow the provider to decide what is canonical.

### Deliberately out of scope for the closed semantic-context block
- new provider integrations;
- live OpenAI work;
- automatic provider fallback;
- new creative-canon changes;
- replacing or reinterpreting the historical corpus.

The Qwen candidate-generation experiment remains a separate creative track; it is not the next required decision-capability integration.

## Candidate-generation audit scaffold — CONTRACT REPAIR / VERIFICATION PENDING
A preparatory audit layer has now been added on top of the closed semantic-context block.

Implementation now present on the branch:
- `core/candidate_execution_artifact.py` records the exact compiled prompt, its digest, the bounded semantic-context entries, each exact provider request prompt, each returned candidate as canonical JSON, candidate digests, Core evaluation decisions/reasons, final status and stop reason;
- `core/groq_qwen_candidate_transport.py` exposes the exact request-prompt builder used by the transport so the audit record does not duplicate prompt construction logic;
- `scripts/run_groq_qwen_candidate.py` accepts `--candidate-audit-path` and writes the candidate-generation audit after a real run;
- `tests/test_candidate_execution_artifact.py` covers exact-context capture, per-iteration prompt/candidate digests, deterministic round-trip serialization, persistence and tamper/schema rejection.

Architectural boundary:
- the audit artifact is observational only;
- it records what the provider received and returned plus what Core evaluated;
- it does not create, mutate or reinterpret canon or Core decisions;
- evidence remains in the existing evidence artifact/path and candidate audit remains a separate closed record.

Verification state:
- The Codespace complete suite is now **GREEN: 552 passed, 49 subtests passed**.
- `bash scripts/close_work_block.sh` completed successfully; whitespace, working-tree and diff checks were clean.
- The new audit scaffold is therefore verified by the complete regression suite.
- No live Qwen result has yet been generated for this block.
- The earlier bare `pytest -q` failure was an invocation/environment issue: this repository's closure script correctly uses `PYTHONPATH=.`, after which the same complete suite passed.

### First live-run finding and contract repair

The first real Qwen run reached the external provider and Core successfully, then stopped at `human_review` with `canon validation requires human review`. The captured candidate used bare strings in `elements` even though Core's canonical candidate representation uses structured element objects with explicit intentions and optional structured fields.

The repair now present on the branch:
- strict Qwen schema requires element objects with `id`, `intention`, `library`, `count`, `color`, `very_small` and `role`, using `null` for non-applicable fields;
- the request prompt states that contract explicitly and forbids bare strings;
- the provider parser now mirrors the strict contract instead of accepting partial candidates;
- the schema was kept within the currently documented strict Structured Outputs subset rather than adding unnecessary constraints;
- `docs/SEMANTIC_MODEL.md` now documents the external candidate contract.

The repair is designed to stop malformed provider output at the provider boundary. It does not weaken Core validation or convert human review into acceptance.

Verification of the repair remains **pending**. The first post-repair suite run exposed four test regressions: two parser-error-message expectations and two fake-provider fixtures that still returned the old minimal `{"content": ...}` payload. The parser was adjusted to reject forbidden provider-boundary fields before completeness checks, and the fake client default was updated to emit a complete structured candidate matching the current contract. The fixes are committed in `2e1f09a` and `1f432f5` on `feature/semantic-model`.

The Codespace run that triggered this repair reported **551 passed, 4 failed, 49 subtests passed**; therefore it must not be treated as green yet. The next required action is to pull the latest branch and run the complete suite again before another live Qwen call.

Recommended first live experiment after verification:
- textual-only Qwen candidate run;
- model `qwen/qwen3.8-27b`;
- new gag idea involving Arsa, Pisha and jamón so the compiled semantic context has a concrete relevance signal for the current Gag 001 claim set;
- write both the existing evidence artifact and the new candidate audit to a local temporary/output path;
- inspect the audit before interpreting the generated candidate;
- do not commit generated run artifacts unless deliberately chosen as historical experimental evidence.

Suggested invocation after the test gate returns green:
```bash
python scripts/run_groq_qwen_candidate.py \
  "Crear un gag nuevo de Arsa y Pisha alrededor de un jamón, con un gag principal inmediato, escalada absurda desde una lógica reconocible y ternura entre ambos." \
  --run-id qwen-semantic-context-001 \
  --artifact-path /tmp/qwen-semantic-context-001.evidence.json \
  --candidate-audit-path /tmp/qwen-semantic-context-001.candidate-audit.json
```

Do not treat the resulting model text as canon. The experiment is successful only as evidence about the behavior of the provider-neutral candidate path and the auditability of the compiled semantic context. Any creative candidate remains subject to Core evaluation and human review where required.

## Creative Feedback Layer — IMPLEMENTED / VERIFICATION PENDING
The first real Qwen candidate exposed a broader architectural requirement: a system that only enforces canon can become a deterministic template generator. The project therefore now distinguishes identity reuse from mechanism reuse.

Implementation added:
- data/creative_mechanisms.json stores a deliberately small, authoritative creative-memory record for the current semantic Gag 001 mechanism;
- core/creative_feedback.py produces bounded, non-scoring feedback and high-confidence mechanism-reuse findings;
- core/prompt_compiler.py states explicitly that canon is a boundary, not a template, and that prop substitution is not meaningful novelty;
- core/orchestrator.py uses creative feedback as a soft iteration gate: a high-confidence mechanism reuse requests another candidate rather than accepting the derivative result, while hard canon validation remains separate;
- core/semantic_audit.py records creative findings, guidance and whether another creative pass was requested;
- core/candidate_execution_artifact.py reconstructs the exact iteration prompt including creative guidance so request digests remain auditable;
- docs/CREATIVE_FEEDBACK.md documents the boundary and philosophy;
- focused regression tests were added for feedback detection and iteration guidance.

This layer is deliberately not a second canon system. It does not score taste, mutate candidates, or prescribe a fixed comic recipe. Its current detector is conservative and only requests revision for high-confidence mechanism overlap with explicitly recorded creative memory.

The branch was last confirmed GREEN at **561 passed, 49 subtests passed in 17.81s** on checkpoint `b5aea86`. The Creative Feedback block is now **VERIFIED GREEN**. The first verification run exposed an overly narrow direct-jamón reuse test (560 passed, 1 failed); the detector was corrected to flag direct central-object reuse even when the prose does not contain two action keywords, and the complete suite then passed at 561/561.

The next target is a new Qwen run using the same jamón brief, primarily to observe whether the structured feedback changes the second-pass generation away from noun substitution and toward a genuinely different causal mechanism. Do not modify the Core canon rules merely to force that experiment to pass.

### Subsequent live-run observation: Groq OTPM boundary
The next Qwen run did not reach candidate generation. Groq rejected the request before execution because the requested expected output exceeded the observed on-demand Output Tokens Per Minute limit: 1000, with the request estimated at 1047. The provider returned HTTP 429 rate_limit_exceeded. This is a transport-budget issue, not a candidate-quality or Core-validation failure.

The transport has now been changed to request `max_tokens=900` for qwen/qwen3.8-27b, with a regression test protecting that ceiling.
The transport-budget/motif block is now also **VERIFIED GREEN: 562 passed, 49 subtests passed in 29.24s**, with clean whitespace and working-tree checks at checkpoint `6f95779`.

## Visual Critique Layer — GEMINI REVIEWER IMPLEMENTED / VERIFICATION PENDING
A provider-neutral visual critique contract is now paired with a concrete Gemini multimodal reviewer adapter:
- core/visual_critique.py defines closed observations for character fidelity, gag readability, composition hierarchy, motion/pose, style coherence, cultural integration and production fit;
- observations use state (observed/uncertain/not_applicable) and independent confidence (high/medium/low), with no aesthetic score;
- core/gemini_visual_reviewer.py builds the Gemini image+text request, constructs the review prompt, parses structured findings, and requires complete coverage of the requested dimensions;
- tests/test_visual_critique.py covers the provider-neutral contract;
- tests/test_gemini_visual_reviewer.py covers prompt construction, strict dimension coverage, malformed responses, image transport, and provider-boundary failures;
- docs/VISUAL_CRITIQUE.md documents the architecture and boundary.

The reviewer is deliberately observational only. It returns VisualCritiqueReport values and has no Core decision methods. The next step after a green verification is one real controlled image review, then wiring selected high-confidence observations into the existing creative-feedback loop without turning the reviewer into a scoring or canon system.

The purpose is to let the future system say not merely whether an image obeys canon, but what it concretely observes about character treatment, gag readability, movement, hierarchy, style coherence, Andalusian integration and production suitability, while leaving taste and canon decisions in their proper layers.

The first Codespace verification failed during test collection because `core/visual_critique.py` contained a malformed module docstring. No tests executed. The complete header was subsequently corrected in `9300805`. The branch now also contains the first Gemini reviewer adapter and its tests. The first closure run exposed a transport-builder bug (`None` instead of the request callable); `cee61d8` adds the missing `return request`. Complete closure is still the required verification gate before the visual block can be marked green.

### Recurrent Andalusian ambient motifs
Experience from SinergYa product design is now recorded as soft environmental guidance: a simple Andalusian streetlamp, a small pot with carnations, and a present-but-not-dominant bougainvillea are recurring optional motifs. They are not canon invariants and should never appear together by default; selection depends on context, composition and gag.

### Naming
Arsa remains the canonical code identifier for now. Arza is a naming candidate that currently has stronger artistic resonance for the user, but no repository-wide rename has been authorized yet.

## Codex Task Contract — VERIFIED GREEN

A first controlled executor boundary is implemented for using Codex as a governed work agent rather than a Core authority.

Implementation now present:
- `core/codex_task.py` defines `CodexTask` and `CodexTaskResult` with closed deterministic JSON serialization;
- task modes cover `analysis`, `implementation`, `repair` and `improvement`;
- each task records issuer, objective/context, allowed paths, protected paths, constraints, acceptance criteria, verification commands, base ref/commit, fixed `execution_only` authority and mandatory human approval;
- `validate_codex_task_result()` verifies task identity, digest, protected-path exclusion, allowed-scope containment and the read-only nature of analysis tasks;
- `tests/test_codex_task.py` covers round-tripping, closed schemas, authority protection and execution-scope enforcement;
- `docs/CODEX_TASK_CONTRACT.md` documents the executor boundary;
- `digital_ricard` is a recognised controlled issuer, while retaining the same execution-only authority and mandatory human approval.

Verification:
- complete suite: **601 passed, 54 subtests passed in 16.60s**;
- `bash scripts/close_work_block.sh` completed successfully;
- checkpoint: `20c9e68`;
- whitespace, working-tree and diff checks were clean.
## Creative Direction — SUBVERSIÓN ELEGANTE / MAGNETISMO PUNK

A recent artistic direction has been explicitly recognised as an important part of the Arsa & Pisha identity and must be documented as a compositional/behavioral grammar rather than as a requirement to sexualise the characters.

Core idea:
- polished, friendly and commercially approachable surface;
- underneath, a controlled punk attitude: confidence, insolence, asymmetry, self-awareness and refusal to look timid or generic;
- visual magnetism may come from pose, body language, gaze, silhouette, crop, diagonals, gesture and compositional tension;
- suggestive or cheeky energy can exist without explicit sexual content;
- the effect should often reveal itself on a second read rather than announce itself immediately;
- provocative energy must remain compatible with tenderness, humour and the inseparable Arsa/Pisha relationship.

This is not a fixed gag recipe, score or mandatory visual motif. It is a search direction for generators, reviewers and human art direction. The desired balance is disciplined enough to preserve identity but open enough to allow invention.

Practical vocabulary:
- contrapposto and deliberate weight shifts;
- asymmetrical shoulders/hips and compact dynamic silhouettes;
- direct or knowingly cheeky gaze when context supports it;
- bold crops, diagonals and negative space;
- occasional rebellious line gestures or controlled deformation in the drawing;
- acid/high-contrast accents used selectively against otherwise friendly presentation;
- visual subversion hidden beneath an accessible product surface.

Important boundary: examples involving sexualised commercial imagery, adult-coded presentation or infantilisation should not be copied as content. Only the abstract visual observations that are useful to the project are retained: attention capture, pose magnetism, rhythm, gaze, silhouette, confidence and layered readability.

Creative test implication:
The previous shield-of-Andalusia gag experiment was understood as conceptually coherent but visually too restrained. Future experiments should test stronger attitude/composition before escalating explicitness.

## Ricard Digital — ARCHITECTURAL ENTRY POINT ESTABLISHED

`docs/DIGITAL_RICARD.md` establishes Ricard Digital as a provider-neutral human-facing coordination role. The current ChatGPT interaction can implement this role, but Core remains independent of any single model or interface.

Ricard Digital can interpret human intent, preserve continuity, coordinate specialised agents and formulate bounded Codex work. It cannot silently promote provider output to canon, grant Core authority to an executor, bypass protected scopes or remove human approval.

This is an architectural door for future implementations rather than a persistent autonomous runtime. Future interfaces/providers may implement the same role without changing Core.

## Codex Live Smoke — HISTORICAL ENVIRONMENT BLOCK

The live execution path was initially blocked because the Codespace did not yet have the `codex` executable installed. This section is historical: the executable was subsequently installed and authenticated, and the real smoke reached Codex CLI. The current blocker is documented in the newer `Codex CLI Live Smoke — ARGUMENT COMPATIBILITY FIX READY` section below.
- `AGENTS.md` provides project-level instructions that current Codex tooling loads from the repository root;
- `scripts/run_codex_smoke_test.py` builds a task from the current branch and HEAD and requires an explicit `--approve` flag;
- the smoke task is `analysis` mode, has no writable paths, and returns failure if repository files change;
- missing executable and timeout conditions now return structured failed task results instead of raw subprocess exceptions.
- missing executable and timeout conditions now return structured failed task results instead of raw subprocess exceptions.

Verification state: the preparation block is GREEN at **607 passed, 54 subtests passed in 16.60s** on checkpoint `bdcd16d`; the live smoke remains blocked only by missing local Codex installation. The setup-helper/docs additions are pending the next complete-suite closure.

After the next green closure, install/authenticate the Codex CLI in the Codespace, verify it with `bash scripts/check_codex_environment.sh`, and then rerun:
```bash
PYTHONPATH=. python scripts/run_codex_smoke_test.py --approve
```

## Codex CLI Transport — VERIFIED GREEN

The first concrete Codex transport now exists outside Core:
- `core/codex_cli_transport.py` invokes `codex exec` non-interactively;
- analysis tasks use a read-only sandbox; implementation/repair/improvement tasks use workspace-write;
- repository branch, base commit and clean working tree are checked before execution;
- JSONL events, final agent message, observed verification commands, changed files and a diff digest are translated into `CodexTaskResult`;
- `tests/test_codex_cli_transport.py` covers prompt construction, JSONL parsing, verification extraction and CLI invocation wiring;
- `docs/CODEX_CLI_TRANSPORT.md` documents the provider boundary.

Verification:
- complete suite: **606 passed, 54 subtests passed in 17.84s**;
- checkpoint: `9293764`;
- the initial transport tests exposed only fixture defects: a missing `CodexTask` import and an overlapping allowed/protected scope. Both were fixed without weakening the authority/scope contract.

Historical status at that stage: the transport had not yet been exercised against the live Codex installation.

## Codex CLI Live Smoke — ARGUMENT COMPATIBILITY FIX READY

The first live smoke reached the installed Codex CLI sufficiently to expose a real CLI parser incompatibility. Authentication and the installed executable are working; the failure occurs before any model execution because the installed "codex exec" path rejects both "--ask-for-approval never" and "-a never" when those options are placed after the "exec" subcommand.

The transport has now been corrected to remove the approval flag entirely. This is deliberate, not another flag-order experiment:
- `codex exec` is the non-interactive execution mode used by this transport;
- the project-level explicit human-approval gate remains in `CodexExecutionBridge`, before the provider transport is called;
- the concrete CLI transport controls execution autonomy with the explicit `--sandbox` mode selected from the task mode;
- analysis remains `read-only`; implementation/repair/improvement remains `workspace-write`;
- the exact command invocation test was updated to protect this contract.

The observed live error is preserved as historical diagnostic evidence. Upstream Codex CLI issue reports also document the same rejection of `--ask-for-approval` / `-a` after `exec`, so the previous authentication hypothesis is closed.

Repository state before this correction:
- checkpoint after pulling the previous compatibility patch: `bae971a`;
- complete closure suite: **608 passed, 54 subtests passed in 18.23s**;
- live smoke result: **failed at CLI argument parsing, no repository files changed, exit code 2**.

New verification required after pulling this correction:
```bash
git pull --ff-only origin feature/semantic-model
bash scripts/close_work_block.sh
PYTHONPATH=. python scripts/run_codex_smoke_test.py --approve
```

Do not reintroduce `-a` or `--ask-for-approval` into the post-`exec` argv unless the installed CLI contract changes and is verified directly. The next target after a green live smoke remains a tightly bounded `workspace-write` implementation mission through the same task contract and bridge.

## Codex CLI Live Smoke — VERIFIED GREEN

The first real live smoke test through `Ricard Digital → CodexTask → CodexExecutionBridge → CodexCliTransport → codex exec` is now **GREEN**.

Verified in the user's Codespace after pulling checkpoint `c0cd915`:
- complete closure suite: **608 passed, 54 subtests passed in 38.16s**;
- live smoke status: **completed**;
- blockers: none;
- changed files: none;
- diff digest: none;
- Codex reported that `AGENTS.md` and the required handoff/documentation were loaded;
- the task remained read-only and the repository stayed clean.

This closes the previous CLI-parser blocker. The corrected transport no longer emits `-a` or `--ask-for-approval` after `codex exec`; execution autonomy is bounded by the task mode's `--sandbox`, while project-level human approval remains enforced by `CodexExecutionBridge`.

The smoke's own observations confirm the intended architecture: Ricard Digital formulates bounded work, the bridge gates and validates execution, the concrete transport invokes Codex, and Core retains canon/evidence/evaluation/final authority.

## Codex First Write-Enabled Smoke — VERIFIED GREEN

The first successful read-only live Codex smoke has now been followed by the first successful write-enabled execution through the full governed path.

Verified in the user's Codespace after pulling the preparation checkpoint:
- complete closure suite: **608 passed, 54 subtests passed in 19.61s**;
- live implementation-smoke status: **completed**;
- blockers: none;
- changed files: exactly `tests/test_codex_cli_transport.py`;
- diff digest: `0da20614231d317c618b896e4109f473ee27df406d5f50788b965908b78daeed`;
- Codex reported the focused timeout regression test was added;
- focused verification: **8 passed**;
- no production files were changed.

The execution boundary therefore worked in both directions:

The smoke result is the runtime source of truth for this block. The GitHub file view may continue to show the pre-execution tree until the user's local Codespace mutation is intentionally committed and pushed; no generated or unreviewed local change is assumed canonical here.

- the bridge required explicit human approval before transport execution;
- implementation mode selected `--sandbox workspace-write`;
- the task scope restricted the mutation to one test file;
- the returned `CodexTaskResult` reported exactly that allowed mutation;
- the runner rejected any scope outside the single allowed path;
- Codex was instructed not to commit or push, and no commit/push occurred during the run.

This is the first real evidence that Codex can act as a governed execution agent rather than merely an analysis endpoint. The Core authority boundary remains unchanged: Codex did not decide canon, evidence, evaluation or final project policy.

### Immediate human review gate

Before this write-enabled block is closed, inspect the actual diff in the Codespace:

```bash
git diff -- tests/test_codex_cli_transport.py
git status --short
```

If the diff is exactly the focused timeout regression described by the smoke result, the change may be committed and pushed as a normal repository change. The Codex runner itself does not commit or push.

### Technology Evolution Layer — VERIFIED PREPARATION

The technology-evolution layer is now part of the repository architecture.

Added:
- `docs/TECHNOLOGY_RADAR.md` defines capability-oriented lifecycle management:
  OBSERVE → INVESTIGATE → PROTOTYPE → BENCHMARK → ADOPT → MAINTAIN / DEPRECATE.
- `data/capabilities.json` records current capability candidates and verified
  execution infrastructure.
- `docs/CAPABILITY_ROUTING.md` defines the provider-neutral decision seam.
- `docs/DETERMINISTIC_DECISION_PROVIDER.md` defines the reference baseline
  for future decision-provider comparisons.
- `docs/DECISION_BENCHMARK.md` defines the common benchmark protocol so future
  deterministic, Jev, model-based and human decision implementations can be
  compared under the same contract.
- `scripts/run_codex_decision_provider_mission.py` and
  `scripts/run_codex_deterministic_provider_mission.py` provide bounded,
  human-approved Codex implementation missions for these seams.

The first DecisionProvider contract has now been implemented by Codex, reviewed
in the Codespace, verified with the complete suite and committed/pushed.

Verified:
- complete suite: **615 passed, 59 subtests passed in 18.50s**;
- focused DecisionProvider suite: **6 passed, 5 subtests passed**;
- whitespace checks on both new untracked files were clean before commit;
- committed checkpoint: `0bc3088`;
- no external decision provider has been integrated yet.

The architectural principle is explicit: **capabilities are stable contracts;
providers are replaceable implementations**. Codex, Jev, Claude, OpenAI
Agents API, Gemini, Qwen and future systems are therefore evaluated at the
capability boundary rather than embedded into Core.

### Deterministic DecisionProvider — VERIFIED GREEN

The deterministic reference implementation has now been built through the governed
Codex execution path and closed as a stable checkpoint.

Execution history:
- the first mission attempt was correctly blocked before Codex execution because the
  working tree contained two pre-existing untracked target files;
- those files were preserved in `stash@{0}` as a reference implementation;
- the tree was then cleaned and the same bounded Codex mission was rerun successfully;
- Codex changed exactly the two allowed paths:
  - `core/deterministic_decision_provider.py`
  - `tests/test_deterministic_decision_provider.py`

Verification in the Codespace:
- focused deterministic-provider tests: **5 passed**;
- complete closure suite: **620 passed, 59 subtests passed**;
- `git diff --check` passed;
- commit: `d8b18d0`;
- push: `origin/feature/semantic-model` completed successfully.

The implementation remains dependency-free and provider-neutral. It maps a stable
`question_id` to a predeclared boolean, choice or score value, constructs a
`DecisionResult`, and delegates contract validation to the existing
`DecisionResult.validate_for()` boundary. It performs no actions and does not
alter Core policy.

A preserved pre-Codex implementation was compared against the Codex result before
commit. Codex produced a smaller implementation and pytest-based focused tests,
while retaining the same contract boundary and validation behavior. The reference
stash remains intentionally preserved for now.

This closes the first real provider implementation under the capability-oriented
DecisionProvider seam. No external decision provider has been integrated yet.

## Decision Execution Seam — VERIFIED GREEN

The first auditable decision vertical slice is now implemented through the governed
Codex execution path and closed as a stable checkpoint.

Implementation:
- `core/decision_execution.py` provides `execute_decision()` over an injected
  `DecisionProvider` and returns an immutable `DecisionExecutionRecord`;
- provider results must be `DecisionResult` instances and must validate against the
  original `DecisionRequest` before being accepted;
- the record contains the request, result, request digest and result digest;
- request/result digests are deterministic SHA-256 fingerprints of the existing
  canonical DecisionProvider serializations;
- the seam records the provider judgment only and never executes the represented action.

Execution through Codex:
- task: `codex-live-decision-vertical-slice-001`;
- allowed files were exactly `core/decision_execution.py` and
  `tests/test_decision_execution.py`;
- protected Core/provider/audit/Codex paths were not writable by the mission;
- Codex reported status `completed`, no blockers and exactly the two allowed files changed;
- focused verification: **5 passed**;
- complete closure suite: **625 passed, 59 subtests passed**;
- `git diff --check` passed;
- committed and pushed checkpoint: `8d713ac`.

This closes the first usable, auditable decision capability. The next step is to
integrate this seam into a Core-owned routing/execution path without choosing a
production provider. The integration must keep DecisionProvider replaceable so the
same boundary can later host the deterministic baseline, Jev, model-based providers
or human review.

## Core Decision Flow — VERIFIED GREEN

The first Core-owned decision-flow integration is now implemented and closed.

Implementation:
- `core/decision_flow.py` resolves a provider through an explicit injected callable;
- the flow delegates the actual provider execution and result validation to
  `execute_decision()`;
- it exposes the unchanged auditable `DecisionExecutionRecord` through an
  immutable Core-owned result;
- malformed provider objects are rejected;
- provider-result validation failures propagate through the existing seam;
- no action is executed and no concrete provider is selected by the flow.

Execution through Codex:
- task: `codex-live-decision-flow-001`;
- allowed files were exactly `core/decision_flow.py` and
  `tests/test_decision_flow.py`;
- protected Core/provider/audit/Codex paths were not writable by the mission;
- Codex reported status `completed`, no blockers and exactly the two allowed files changed;
- focused verification: **5 passed**;
- complete closure suite: **630 passed, 59 subtests passed**;
- whitespace checks passed;
- commit: `08eac8a`;
- pushed successfully to `origin/feature/semantic-model`.

This closes the first usable Core decision flow: the provider-neutral contract,
deterministic reference provider, auditable execution seam and Core flow now form
a connected decision capability without coupling Core to a production provider.

## Current block — Application Decision Integration / VERIFIED GREEN

The first application-boundary DecisionProvider integration is now closed.

Codex execution:
- task: `codex-live-application-decision-integration-001`;
- allowed files: `core/application.py` and `tests/test_application.py`;
- status: `completed`;
- blockers: none;
- focused verification: **12 passed, 2 subtests**;
- the injected provider is passed unchanged from `ApplicationRequest` to `run_vertical_slice()`;
- the application exposes no duplicate decision record; callers inspect the same immutable advisory record through `result.core`;
- no commit or push was made by Codex.

Human consolidation:
- the application-boundary change was committed and pushed on `feature/semantic-model`;
- current remote checkpoint: `fbfe982c8af7be092860b6ccbaef8189d595ec29`;- complete regression suite in the Codespace: **638 passed, 59 subtests passed**;
- the branch is green and the application-boundary block is closed;
- the remote handoff was deliberately updated after the application commit so repository state and continuity documentation remain aligned.

Architectural boundary preserved:
`ApplicationRequest.decision_provider` → `run_vertical_slice()` → `VerticalSliceResult.advisory_decision` / `ExecutionAudit`.

Application remains an orchestration/aggregation boundary. It does not select a concrete provider, create a second decision record, authorize an action, or execute an action.

## Current block — Decision Capability E2E / VERIFIED GREEN

The first end-to-end decision capability exercise is now closed and green.

Experiment:
- ApplicationRequest carried an injected `DeterministicDecisionProvider` through Application → Core.
- Provider answer was deliberately `False` for `core.route.advisory`.
- Core independently reached `accept`.
- The exact immutable `DecisionExecutionRecord` was exposed both through `VerticalSliceResult.advisory_decision` and `ExecutionAudit.advisory_decision`.
- The execution fixture ran exactly once and no action side effect occurred.
- The first experiment stopped before DecisionProvider because the fixture omitted the existing required checks; this was diagnosed without changing production code, then the fixture was corrected to satisfy the established pipeline contract.
- Final E2E output:
  - route: `gag`;
  - Core evaluation: `accept`;
  - advisory value: `False`;
  - provider: `deterministic-e2e`;
  - same record in ExecutionAudit: `True`;
  - executor calls: `[1]`;
  - action side effects: none.

Final Codespace verification:
- complete suite: **638 passed, 59 subtests passed in 18.98s**;
- `git diff --check` passed;
- working tree/diff checks reported clean;
- current remote checkpoint before this handoff update: `aed2682`.

This closes the first complete provider-neutral Decision capability path:
`Application → Core → DecisionProvider → DecisionExecutionRecord → ExecutionAudit`.

No external provider was added, Core authority was unchanged, and the deterministic provider remains a fixture/reference implementation rather than a production provider selection.

## Current block — DecisionProvider Benchmark / VERIFIED GREEN

The first reusable local DecisionProvider benchmark harness is now implemented and closed.

Codex execution:
- task: `codex-live-decision-benchmark-001`;
- allowed files: `core/decision_benchmark.py` and `tests/test_decision_benchmark.py`;
- status: `completed`;
- focused verification during execution: **6 passed**;
- `git diff --check` passed;
- diff digest: `ebdaa2b4428ad31512d043f36e298656f770cc4ad7ed1d05805a6f6e775a45fe`;
- Codex changed exactly the two allowed files.

Human verification and consolidation:
- complete suite before commit: **644 passed, 59 subtests passed in 19.87s**;
- closure script repeated the full suite: **644 passed, 59 subtests passed in 15.35s**;
- working-tree/diff checks showed only the two intended new files;
- committed and pushed checkpoint: `ba5412dab9568b4b821789d1ea335426845d0a29`.

Benchmark boundary:
- valid cases execute through the existing `execute_decision()` seam;
- boolean, constrained choice, numeric score and failure/invalid-result behavior are represented;
- expected-vs-observed values remain explicit;
- repeatability, monotonic latency, provider/model metadata, confidence and failure/abstention are recorded separately;
- results remain deterministic/serializable without a universal quality score;
- no provider is selected for production and no action is executed.

The benchmark is therefore an engineering instrument for future provider comparison, not a leaderboard or authority layer.

## Decision Capability Digestion — ZERO-COST PATH / NEXT TARGET

The Jev external execution path is deliberately deferred: the adapter and benchmark
integration remain prepared for future API access, but the project is not spending money
to activate Jev now.

The useful decision semantics have been digested into the provider-neutral contract rather
than tied to Jev:
- bounded boolean judgement;
- constrained choice;
- explicit-rubric score;
- provider incompatibility distinguished from execution failure;
- provider-specific probability detail remains outside Core until multiple providers justify
  a common extension.

A new internal `RuleDecisionProvider` provides a zero-external-service implementation of
the same `DecisionProvider` contract. It can derive boolean, choice and score outputs from
caller-supplied request context, while Core still validates the resulting `DecisionResult`
and retains action authority.

Technology strategy has also been widened: future decision providers may come from local
rules, open-weight/local models, existing no-cost product access where permitted, or paid
APIs when the budget permits. Provider adapters remain replaceable and the benchmark uses
the same fixed input contract for all candidates.

Verification for this block is now CLOSED AND GREEN:
- the synchronized Codespace run first fast-forwarded the local branch from `c3acd7d` to `a0a67d4`;
- the initially requested focused command could not start because that Codespace environment did not have `pytest` available as a standalone module invocation;
- `bash scripts/close_work_block.sh` then ran its repository-configured test command successfully with `PYTHONPATH=.`;
- complete suite: **688 passed, 59 subtests passed in 18.98s**;
- synchronization before and after verification: **SYNC: GREEN** at `a0a67d4`;
- `git diff --check`: clean;
- working tree: clean;
- no generated files or secrets were introduced by this block.

This closes the zero-cost decision-capability digestion block, which has been consolidated into
`feature/semantic-model` at `181aa573` via PR #3.

The internal `RuleDecisionProvider` is verified against the fixed v1 objective fixtures and the
existing Core validation boundary. Jev remains prepared as an optional future adapter but is
deliberately outside the current zero-budget execution path.

The architecture remains open to future no-cost/open-weight providers through the same
`DecisionProvider` seam and fixed benchmark fixtures. Public model weights are not assumed to
be cost-free because local compute still consumes hardware/resources.

Next implementation direction: refresh the technology radar against current no-cost/open-weight
capabilities and evaluate one concrete candidate through the same fixed DecisionProvider
benchmark, without coupling Core to that provider.


## Codex Execution Bridge — VERIFIED GREEN

The first runtime bridge is implemented:
- `core/codex_execution_bridge.py` provides a provider-neutral `CodexTransport` protocol and `CodexExecutionBridge`;
- `docs/CODEX_EXECUTION_BRIDGE.md` defines the bridge boundary;
- `tests/test_codex_execution_bridge.py` covers approval gating, transport invocation, malformed results, digest mismatch and scope violations.

Bridge behavior:
- no human approval → return `blocked` without invoking the transport;
- approved task → call the transport;
- returned result must be a `CodexTaskResult` matching task identity/digest and staying inside allowed scope;
- the bridge does not know how a concrete Codex environment is invoked.

Verification:
- complete suite: **601 passed, 54 subtests passed in 16.60s**;
- checkpoint: `20c9e68`;
- bridge and task authority changes are green together.

### Historical next-target note

The Codex bridge's original benchmark-execution wording is superseded by the current benchmark comparison-preparation block above. The fixture-loader mission has been executed and verified; only commit/push consolidation remains for that block.

## Continuity rule
If the original ChatGPT conversation becomes unavailable, open a new chat and tell the assistant:

“Work on repository `Mareta3rd/illo-and-killo-p-blico-`, branch `feature/semantic-model`. Read `docs/AI_HANDOFF.md` first. Treat it as the durable project state and continue from its current checkpoint. Arsa & Pisha are current canon; Illo & Killo and earlier Xoxo material are historical only. Verify repository state and tests before changing anything. Do not discard historical creative material: use it as an explicitly non-canonical development corpus for learning and comparison.”

This handoff is the durable continuity document. It must be updated whenever a major architectural, experimental, or canon-level state change is made.

## Current block — Local Qwen Decision Provider / PROTOTYPE

A provider-runtime-agnostic local decision adapter has been added as a prototype.
The first target runtime is Qwen3.8-27B in GGUF form served locally through an
OpenAI-compatible llama.cpp endpoint.

Implementation:
- `core/local_structured_decision_provider.py` implements the existing `DecisionProvider` contract;
- `scripts/run_local_decision_benchmark.py` runs the fixed v1 benchmark against the local endpoint;
- `tests/test_local_structured_decision_provider.py` covers boolean, choice, score, Core validation, malformed output, confidence and deterministic prompt construction;
- `docs/LOCAL_DECISION_PROVIDER.md` records the prototype boundary and runtime assumptions;
- `data/capabilities.json` and `docs/TECHNOLOGY_RADAR.md` register Qwen local as `prototype`, not adopted.

Architectural boundary:
- Core still owns `DecisionRequest`, `DecisionResult`, validation, audit and action authority;
- the local adapter maps the runtime response into `DecisionResult` and cannot return Core decisions, canon mutations or actions;
- the adapter accepts an injected OpenAI-compatible client so Qwen, llama.cpp and a future compatible local runtime remain replaceable;
- structured output is constrained by a request-derived JSON Schema; choice values are taken from the request's allowed set.

Verification state:
- implementation is prepared but has not yet been through the Codespace closure gate;
- no real model call has been performed in this block;
- no quality, latency or hardware conclusion is implied yet.

First execution gate:
```bash
git fetch origin
git checkout assistant/local-qwen-decision-prototype
git pull --ff-only
PYTHONPATH=. python -m pytest tests/test_local_structured_decision_provider.py -q
bash scripts/close_work_block.sh
```

After a green gate, the first live experiment is:
```bash
PYTHONPATH=. python scripts/run_local_decision_benchmark.py
```
The live result must be recorded as benchmark evidence only. Do not promote the model to
an adopted provider from one run, and do not modify the fixed benchmark fixtures to suit it.

Technology context checked 27 September 2026:
- Qwen3.8-27B is published as an open-weight 27B native multimodal model;
- GGUF local inference is available;
- llama.cpp supports JSON Schema-constrained generation through its server interface;
- DeepSeek V4.1-Flash and GLM-5.3-Flash remain interesting future candidates, but their current model scales make Qwen3.8-27B the more practical first local experiment for this project.


## Process Improvement — Shared-State Remote Write Receipt / VERIFIED GREEN

A real stale-checkpoint incident during the local DecisionProvider prototype exposed a gap in the previous shared-branch synchronization process. No code was lost, but the Codespace had verified an older checkpoint while GitHub had already advanced.

The shared-branch protocol is now hardened and verified in the Codespace.

Implemented:
- `scripts/sync_work_block.sh` directly probes the authoritative remote branch HEAD instead of relying only on a local tracking ref;
- synchronization performs a second authoritative probe after an automatic fast-forward and stops on `SYNC: REMOTE_MOVED_DURING_SYNC`;
- `scripts/close_work_block.sh` performs authoritative synchronization before and after the full suite;
- `docs/WORK_BLOCK_PROTOCOL.md` defines the remote-write handshake and exact-SHA remote-write receipt;
- GitHub-backed writes must return the exact post-write commit SHA, and the Codespace must consume that receipt before further tests or edits.

Real verification:
- the Codespace synchronized from `cb30170` to remote-write receipt `ca12749`;
- synchronization reported `SYNC: PROBE` with local and remote both at `ca12749`;
- complete suite: **698 passed, 59 subtests passed in 18.31s**;
- whitespace check: clean;
- working tree: clean;
- final authoritative remote probe: local and remote both `ca12749`.

The process-improvement block is therefore **CLOSED AND GREEN**. This procedure is now part of the repository's durable working protocol.

## Current block — Local Qwen Decision Provider / PROTOTYPE — IMPLEMENTATION VERIFIED

A provider-runtime-agnostic local decision adapter has been added as a prototype.
The first target runtime is Qwen3.8-27B in GGUF form served locally through an
OpenAI-compatible llama.cpp endpoint.

Implementation:
- `core/local_structured_decision_provider.py` implements the existing `DecisionProvider` contract;
- `scripts/run_local_decision_benchmark.py` runs the fixed v1 benchmark against the local endpoint;
- `tests/test_local_structured_decision_provider.py` covers boolean, choice, score, Core validation, malformed output, confidence and deterministic prompt construction;
- `docs/LOCAL_DECISION_PROVIDER.md` records the prototype boundary and runtime assumptions;
- `data/capabilities.json` and `docs/TECHNOLOGY_RADAR.md` register Qwen local as `prototype`, not adopted.

Architectural boundary:
- Core still owns `DecisionRequest`, `DecisionResult`, validation, audit and action authority;
- the local adapter maps the runtime response into `DecisionResult` and cannot return Core decisions, canon mutations or actions;
- the adapter accepts an injected OpenAI-compatible client so Qwen, llama.cpp and a future compatible local runtime remain replaceable;
- structured output is constrained by a request-derived JSON Schema; choice values are taken from the request's allowed set.

Implementation verification:
- complete suite: **698 passed, 59 subtests passed**;
- the initial failure was a stale capability-registry expectation after adding `decision.qwen_local`; the repository test was corrected;
- the implementation is now green on the synchronized prototype branch;
- no real model call has yet been performed;
- no quality, latency or hardware conclusion is implied yet.

Next implementation target: execute the first live local benchmark against an OpenAI-compatible runtime. The live result remains benchmark evidence only and does not constitute provider adoption.


## Current block — Collaborative Work Envelope + Local Collaboration Adapter + Experiment Runner / VERIFIED GREEN

The collaborative protocol has now advanced from a data-only envelope to a provider-neutral
execution seam, a local structured collaboration adapter, and a bounded experiment runner,
while preserving Core authority.

Implementation on branch `assistant/collaborative-work-envelope`:
- `core/work_envelope.py` defines immutable, bounded `WorkEnvelope` and `CollaborationUpdate`;
- `core/collaboration_execution.py` defines `CollaborationProvider`,
  `execute_collaboration()` and immutable `CollaborationExecutionRecord`;
- the execution seam validates the returned update, preserves envelope identity, invokes
  the provider once, and records deterministic envelope/update digests plus provider/model metadata;
- `core/local_collaboration_provider.py` implements a local OpenAI-compatible structured
  collaboration adapter with deterministic prompt construction and strict JSON-schema output;
- `scripts/run_local_collaboration.py` builds a bounded work envelope from the authoritative
  loader/semantic-context path and performs one local collaboration pass, persisting the exact
  `CollaborationExecutionRecord` JSON;
- the runner is observational/experimental only: it does not execute tools, mutate canon, or make
  Core decisions;
- `data/capabilities.json` registers `collaboration.qwen_local` as a prototype capability;
- `docs/COLLABORATIVE_WORK_ENVELOPE.md`, `docs/LOCAL_COLLABORATIVE_PROVIDER.md` and
  `docs/CAPABILITY_ROUTING.md` document the protocol, adapter boundary and routing semantics;
- dedicated tests cover the envelope, execution seam, local provider contract, capability registry
  and the new collaboration runner.

The runner's work envelope is populated from the current semantic context and carries the active
Arsa & Pisha canon boundary plus explicit prior-work/known-failure context. Its default target is
the local OpenAI-compatible Qwen runtime (`qwen3.8-27b` at `http://127.0.0.1:8080/v1`).
The runtime is not assumed to be available in Codespace; the intended real inference environment is
the local machine when the new equipment/runtime is available.

Verification:
- after consuming runner checkpoint `468a86a`, the repository-configured closure gate completed
  successfully with **739 passed, 59 subtests passed in 19.95s**;
- authoritative pre- and post-suite synchronization both reported `SYNC: GREEN` at `468a86a`;
- whitespace checks passed;
- working tree and diff checks were clean at the end of the gate;
- no generated artifacts or secrets were introduced by the runner block;
- the separate focused invocation `PYTHONPATH=. python -m pytest tests/test_local_collaboration_runner.py -q`
  could not start because that Codespace session has no `pytest` module installed. This is an environment
  limitation of the focused command, not a test-suite failure; the configured complete closure suite is
  the verification gate used for this repository.

The runner was therefore **VERIFIED GREEN** at `468a86a`. No live Qwen model call has been made as part
of this block, so there is still no model-quality, latency or hardware conclusion.

### Update — ASUS hardware check and cloud-first direction (2026-10-13)

The user set the ASUS Vivobook as a lightweight control station. Keep code review and routine
verification in GitHub's free standard runners wherever possible; do not run local models by default.
Local inference is an optional, bounded fallback and must not become a background service.

Repository and scheduling check:
- active branch: `assistant/collaborative-work-envelope`;
- local HEAD and authoritative `origin` HEAD both matched `98dcc3d899b9af36dbd7a0143751634f17e16376`;
- repository visibility is public;
- at the inspected checkpoint there was no `.github/workflows` directory, and no Arsa & Pisha / Sinergya weekly automation;
- the unrelated MusicStudio weekly task was left untouched.

Local CPU probe, evidence only:
- model: `Qwen3-4B-Instruct-2507` Q4_K_M, pinned for later reproduction to Hugging Face revision
  `ec85e0c4ae5c1d1e467dd98a0af99983358b4680`;
- runtime: llama.cpp `b11583`, CPU-only, bound to `127.0.0.1`, authenticated with a local placeholder;
- limits: 2 CPU threads, one request, 8,192 context, no GPU layers;
- process working set was about 5.6 GB; generation speed was about 6 tokens/s;
- two attempts (384-token and 768-token output ceilings) ran for 96.71 s and 168.29 s; both reached their
  output ceiling and the adapter rejected the response as invalid JSON, so no valid
  `CollaborationExecutionRecord` was written;
- the llama.cpp process stopped after each attempt. Do not increase local limits or repeat the test on
  this laptop. This is not a provider adoption, quality result, or canon proposal.

The public repository can use standard GitHub-hosted runners for free. The current GitHub runner
reference lists `ubuntu-latest` at 4 CPUs and 16 GB RAM for public repositories; standard runner usage
is free there. Sources: [runner specifications](https://docs.github.com/en/actions/reference/runners/github-hosted-runners)
and [Actions billing](https://docs.github.com/en/billing/concepts/product-billing/github-actions).

The working copy includes Windows-compatible test-fixture repairs in
`tests/test_groq_qwen_candidate_executor.py` and `tests/test_groq_qwen_real_experiment.py`.
The latest complete Windows suite run passed: **739 tests and 59 subtests in 14.90s**;
`git diff --check` was clean.

### First cloud Qwen pass (2026-10-13)

The active branch's `.github/workflows/ci.yml` runs the complete suite on pushes and pull requests.
Its Qwen job remains manual-only with an explicit `run_qwen` opt-in. An isolated branch,
`experiment/qwen-cpu-once-20261013` at `e8db23782f3c55b8c947d436fae1593a6fbfa64d`, was used to make
one authorized cloud run possible without merging or changing the active PR.

The cloud suite passed (**739 tests, 59 subtests**). The pinned Qwen 4B CPU runtime and model downloaded
successfully, but the collaboration adapter correctly rejected the model's response because at least
one `progress` item exceeded the protocol's 600-character limit. No valid
`CollaborationExecutionRecord` was produced. GitHub retained the small public artifact
`arsa-pisha-qwen-38443320769-1` until 2026-10-20; workflow run:
https://github.com/Mareta3rd/illo-and-killo-p-blico-/actions/runs/38443320769.

The protocol limits remain strict. The active-branch prompt now tells collaborators to keep each
`progress`/`blocker` item below 450 characters, with tests for that instruction and the 600-character
rejection boundary. The local full suite after this fix passed: **740 tests, 59 subtests in 14.51s**.

A second run from isolated branch `experiment/qwen-cpu-retry-20261013` at
`a470efe46b35e31daa0ac5133479b65707378e05` passed the cloud suite, downloaded the same pinned model,
and passed the progress-length check. The adapter then correctly rejected the response because
`needs_input` status had an empty `needs_input` message. Again, no invalid record was written. Run:
https://github.com/Mareta3rd/illo-and-killo-p-blico-/actions/runs/38444745562.

The third run used isolated branch `experiment/qwen-cpu-final-20261013` at
`639d9586b065e72b7c13fd55517f505daee52456`. The cloud suite and progress-length validation passed,
but the model contradicted itself between `status` and `needs_input`; the adapter correctly rejected
the response. No valid record was produced. Run:
https://github.com/Mareta3rd/illo-and-killo-p-blico-/actions/runs/38446315932.

The active-branch correction removes those redundant decisions from the model response. The model now
returns only `status`, `summary`, `progress`, `blockers` and `output`; the adapter derives
`needs_input` from the first non-empty output question when status is `needs_input`, and derives
`attention_required` from the status. It rejects `needs_input` without a valid question. Regression
tests cover the reduced response schema, derived fields, malformed question shape and protocol limits.
The latest local full suite passed: **745 tests and 59 subtests in 13.45s**; the focused provider and
runner checks passed **19 tests in 1.62s**.

### First structurally valid cloud Qwen collaboration record (2026-10-13)

After active-branch commit `60a83e8c4a9686e8a222cf183a4deb7899f6abe7` passed its ordinary cloud suite,
one isolated branch, `experiment/qwen-cpu-final2-20261013`, enabled the Qwen job only on that branch's
creation event. Run `38451805911` completed successfully: the cloud suite passed **745 tests and 59
subtests in 9.67s**, and the bounded CPU Qwen job downloaded the pinned model and produced a valid
`CollaborationExecutionRecord`. Run:
https://github.com/Mareta3rd/illo-and-killo-p-blico-/actions/runs/38451805911.

The record reports provider `local-qwen-collaboration`, model `qwen3-4b-cloud`, status
`ready_for_review`, no blockers, and `attention_required: true`. Its public artifact is
`arsa-pisha-qwen-38451805911-1` (7,127 bytes; SHA-256
`35ac4c7def92f4774838091a3f8393d385d16580811daa0a05a062b113d6203e`), available until **2026-10-20**.
The result proves the CPU cloud runtime, structured response adapter and audit-record path can work
together. It does not establish creative quality: the bounded request asked for a gag around a
jamón, but the model centered its answer on a botijo and a colored wave in the air. That is a clear
task-adherence miss. Keep this record as experimental evidence only; it is not accepted creative
material, canon or a Core decision.

The one-time trigger has since been removed from the experiment branch in commit
`4b2bb5e6aa2bda04386de7b4c3eb2cc8045d0971`; its workflow is back to manual opt-in, so subsequent
pushes will not run Qwen. At the time of this cloud run, the active branch's code checkpoint was
`60a83e8c4a9686e8a222cf183a4deb7899f6abe7`; its cloud suite passed, and PR #5 remains open. The
latest local full suite also passed: **745 tests and 59 subtests in 13.45s**. The ASUS remains the
control station and was not used for model inference. No weekly Arsa & Pisha model run is configured.

### Update — Explicit brief propagation and lightweight default (2026-11-17)

Review of the successful-but-misaligned cloud record found that `run_local_collaboration.py`
used the requested idea only to retrieve semantic context; the original idea itself was not
serialized into the `WorkEnvelope`. The provider therefore saw the retrieved context without an
explicit copy of the user's concrete brief. The runner now includes `requested_idea` verbatim in the
bounded envelope, and its instructions state that explicitly requested subjects and outcomes remain
central while semantic context may enrich them. The known-failure list now captures the observed
failure mode: replacing the requested object with an object from context. This preserves canon as a
boundary and does not make any generated output canonical.

The collaboration runner's model default changed from `qwen3.8-27b` to `qwen3-4b`; an explicit
`LOCAL_QWEN_MODEL` or `--model` still overrides it for a runtime that exposes a different model ID.
The local adapter does not install runtimes or download models. On the new ASUS, no Ollama/LM Studio
CLI or model cache was found in the standard install/cache locations checked. Do not repeat the
earlier local CPU probe: it used about 5.6 GB working set, generated about 6 tokens/s, and failed
structured-output validation twice. No local model was launched or downloaded in this block.

The project's free GitHub-hosted CPU workflow remains the practical execution path: it already
produced a structurally valid record using pinned Qwen3-4B, though that result missed the requested
jamón. The next model run should remain manual and should use the corrected brief propagation only
after the ordinary test gate passes. No weekly Arsa & Pisha schedule is defined in repository
workflows; the unrelated MusicStudio schedule remains outside this project and untouched.

Changes in this block: `scripts/run_local_collaboration.py`,
`core/local_collaboration_provider.py`, their regression tests, and
`docs/LOCAL_COLLABORATIVE_PROVIDER.md`.

Verification in the Windows workspace:
- complete suite: **746 passed, 59 subtests passed in 16.99s**;
- `git diff --check`: clean;
- regression coverage includes a custom brief reaching the provider and persisted record verbatim,
  plus the 4B model default and both explicit override paths;
- the run used the existing `.venv` and writable workspace scratch space for test temporaries.

Base checkpoint: `9436de4e5cc65330e7bb710ec913c4880ee30b83`. Its GitHub gate was green before
this update. Use the [checks on PR #5](https://github.com/Mareta3rd/illo-and-killo-p-blico-/pull/5/checks)
to verify the current change. The Windows shell has no Bash executable, so the full pytest suite
and whitespace check were run directly.

Next validation: after the new cloud test gate is green, generate one Qwen3-4B record in GitHub
using the public jamón brief. Compare the recorded brief and proposal for concrete adherence and
distinct comic causality. Preserve the result as experimental evidence for human review.

### Corrected brief verified with Qwen3-4B in GitHub (2026-11-17)

Code checkpoint `94b36c0a164432acf76f5835a22624d7322fa5d1` passed the [GitHub test gate](https://github.com/Mareta3rd/illo-and-killo-p-blico-/actions/runs/44158696259):
**746 tests and 59 subtests**. A branch dedicated to one cloud trial ran the same application code
at experiment commit `f837b318eb1059e4c4ae262bb77dc17354bb2ab9`. Its workflow was triggered on that branch's
creation and used the standard Ubuntu CPU runner and the same pinned model. The active branch keeps
the explicit opt-in; the experiment did not require a change to `main`.

[Cloud experiment 44158941986](https://github.com/Mareta3rd/illo-and-killo-p-blico-/actions/runs/44158941986)
produced a valid `CollaborationExecutionRecord` with `ready_for_review`, no blockers, and no
questions. The envelope SHA-256 recorded by GitHub,
`56dae3fda309cfcfe10fa9ca3c94e2c730a8aff1ff3c9024b3ca196349294ce5`, matches the independently rebuilt
envelope containing the original jamón brief. The result artifact `arsa-pisha-qwen-44158941986-1`
is available until **2026-11-24**. Its archive SHA-256 is
`245a156277c12c8271264b30e8bf43e43371868e7a9f8ffe80432ad7a465e396`.

Creative review: the jamón now drives the main action and both proposals. The output replaces the
training setup with a cutting action, but the jump from light to movement to a small horse does
not establish a clear visual cause. The alternate leans on dialogue and the response gives only
one clearly labeled alternate where two were requested. Keep this as evidence that brief propagation
works for this trial and that proposal quality still needs human review. No candidate was adopted
into canon.

Next implementation block: provide a lightweight review view for a downloaded collaboration
record. Show the original brief alongside the proposal and its provenance. Let a reviewer
assess visual clarity and whether the escalation follows from the requested object. Start with
the existing record format and an offline sample. Generation remains in GitHub and review on
the ASUS, with no model runtime needed for review. This is the first usable control flow toward
the lightweight suite.

### Offline review desk (2026-11-17)

The first control surface is [`tools/revision-colaboracion.html`](../tools/revision-colaboracion.html).
Open the single file in a desktop browser to see the built-in example or select a downloaded
`collaboration-record.json` from GitHub. The view shows the original brief alongside the
proposal, alternatives, and any questions or blockers. Its provenance section shows the
provider, model, declared digests, and the indicated GitHub run when the identifier fits the
repository's workflow convention. Older version 1 records fall back to their recorded objective.

The reviewer can assess brief adherence, visual clarity and causal escalation and save those
judgments and notes in a separate JSON. The app can restore them when the review points to the
same record ID and both declared digests. The app is offline, keeps unsaved drafts only until the
page closes, and leaves the source record and canon intact. No inference runs on the ASUS.

Verification: Windows Chromium browser checks passed offline, including file selection,
the real record from run `44158941986` after verifying its artifact archive SHA-256, legacy
records, malformed input, rendering input as plain text, the review download, and the narrow
layout. Review restoration checks covered a matching record and rejection of a mismatched record.
The full Python suite passed locally (**746 tests and 59 subtests**). The ordinary
GitHub checks are recorded on [PR #5](https://github.com/Mareta3rd/illo-and-killo-p-blico-/pull/5/checks).

Next block: complete a human review of the existing Qwen result and turn the feedback into a
revised public brief for a later cloud pilot. Keep the review independent of Core and compare
the two trial records without promoting either proposal to canon.

### Visual causality pilot and review checkpoint (2026-12-08)

The preliminary Codex review of [the November result](https://github.com/Mareta3rd/illo-and-killo-p-blico-/actions/runs/44158941986)
identified three gaps: the main answer explained a transformation instead of describing a frame,
the alternate depended on dialogue, and only one alternate was distinguishable from the main proposal.
The [revised public brief](../prompts/piloto-jamon-visual.txt) asks for one silent panel, a visible
link from an ordinary action with the ham to the payoff, and two alternatives with distinct mechanisms.

[Pilot 47965429251](https://github.com/Mareta3rd/illo-and-killo-p-blico-/actions/runs/47965429251) ran once on standard GitHub CPU
with the same pinned Qwen3-4B model and runtime. It used the active code at `c85d90d`, plus the brief
and a one-time trigger on the experiment branch at `7c2b3b7`.
The full suite passed (**746 tests and 59 subtests**). The trial returned `ready_for_review`.
The downloaded archive matched GitHub's SHA-256 `8fb2fb019162d3103a519a46266fb597a4d133102cf69ff50ae66b8e12189152`. The two record
digests were independently verified and the recorded brief matched the published text verbatim.
Envelope: `d148e8c4a2a621064e0523a22624ac4a15ea37d5c56314ce7513fba2b282678e`.
Update: `28a263ae4a54c60bc33bb29f1bd37d8f5e8e639c61e78712167ccdc96139fc17`.

The result improved the deliverable format: it provides a main answer with visible scene details and
two separate alternatives. Creative causality remains unresolved. In the main proposal, putting the
ham into a pitcher does not show why it becomes a streetlamp. The alternatives again rely on unexplained
changes into a piano or a wheel. In the preliminary Codex review, both runs received partial marks
for brief adherence and visual clarity, and a negative mark for causal escalation. This is a judgment
about two outputs and leaves the art decision to the user.

Both preliminary reviews were exported and restored with their own records in the offline review desk.
The reusable handoff is already present in the format: a record ID and two digests identify the public
output and a separate review carries the observations. This follows the separation used in the
transversal work. No private records or notes from other projects were copied here.

Next block: review a silent comparator alongside the two model results before spending another run.
Working comparator by Codex for review, outside canon: **La loncha infinita**. Arsa keeps slicing as
Pisha turns the plate to catch a single absurdly long slice. The same slice is visibly connected to
the ham at one end and wound into a tower on the plate at the other. Pisha steadies the leaning tower
with one finger while Arsa offers another turn with a grin. In the first thumbnail check, hide the
caption and see whether the continuous strip, the turning gesture, and the tower communicate the
cause and the payoff. If the scene relies on the explanation, simplify the composition first.

### La loncha infinita · composition checkpoint (2026-12-08)

Started from synchronized `b350e93` and independently verified the envelope and update
SHA-256 digests of both earlier Qwen records and their saved review references.
[Three silent composition studies](../gags/experiments/loncha-infinita.svg) now compare a
stack, a top-down spill and a descending fold. The [comparison note](../gags/experiments/loncha-infinita.md)
records the thumbnail review and compares technical quality, brief adherence and artistic quality
separately. A is the working candidate because the strip shows the cause and Pisha's finger and
turning gesture carry the payoff. Independent art review is pending. No new generation was needed.

The existing offline review desk now includes a short visual review guide. The creative feedback
documentation adds the comparison procedure: show unlabeled studies, collect the first reading,
change one visible variable and retain both versions. This adapts the visual workshop method without
moving any project data or adding software layers. Browser checks rendered all three studies and
verified the guide and the existing import, export and restore path.

Next action: run the blind thumbnail comparison. If A reads as a spring, widen just the exposed
strip at the start of the tower and compare at the same size before a polished drawing or a model retry.

### Creative generalization · controlled tower and new gags (2026-12-08)

Started at synchronized `f9f3b40`. Intermediate checkpoint `25635ce` preserves the first
comparison and graphic study. The original three-panel sheet remains byte-for-byte unchanged.
The [silent tower pair](../gags/experiments/loncha-torre-comparacion.svg) changes only the
visible strip into the tower. The [separate graphic study](../gags/experiments/loncha-torre-estudio-grafico.svg)
uses the current model sheets and palette for the color and line pass.

[Two new silent sketches and a third written idea](../gags/experiments/generalizacion-creativa.md)
reuse role distribution, contrast and changes of reading seen in four archived pieces. The
characters use the current references. The earlier Qwen records remain evidence of delivery
and adherence, with creative judgment recorded separately. No fresh model call was needed.

The existing review guide now asks for an observable clue appropriate to the mechanism. A
physical gag needs its cause, a reveal needs a detail that changes the reading, and a character
gag can turn on a pose or contrast. A central object is a check when the brief calls for one.
The editable SVGs and the review guide were checked in Chrome.

Next action: show the unlabeled tower pair at the same size to a reader without the brief,
record their first description for each version, and choose whether to keep the widened strip.
The new gags and the graphic study are still drafts and await independent art direction.
