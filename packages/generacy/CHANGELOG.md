# @generacy-ai/generacy

## 0.11.1

### Patch Changes

- b53241c: Gate MCP tools return a locally-built `inboxUrl` deep-link (#1235).

  `cockpit_gate_open` now returns a required `inboxUrl`
  (`${appUrl}/dashboard/inbox?gate=<gateId>`) on both `open` and `retained`
  results, and the read tools `cockpit_gate_status` / `cockpit_gate_list`
  enrich their responses with the same pointer (`inboxUrl: null` on the
  `absent` status, one per row for lists). The URL is built in the CLI from the
  tool's already-derived `gateId` with `appUrl` resolved as
  `deps.appUrl` > `GENERACY_APP_URL` > `https://app.generacy.ai` — no cloud
  round-trip and no change to the fire-and-forget orchestrator ack contract.
  This closes the `/cockpit:auto --gates=ui` "DATA GAP" where the playbook had
  no real inbox link to print. New result types are internal (not re-exported
  from `index.ts`).

- 112f69a: Resolve zero-padded `specs/NNN-…` directories by issue number (#1241).

  spec-kit names feature directories with a zero-padded leading number
  (`specs/006-foo` for issue 6), but the implement→continue tasks.md safety net
  and five sibling call sites resolved the spec dir by string-prefix matching
  `${issueNumber}-`. For any issue below 100 the prefix never matched, so the
  safety net returned `unreadable` and the phase loop failed open — a partial
  implement advanced as if complete.

  `@generacy-ai/workflow-engine` now exports a shared, pure numeric resolver
  (`matchSpecDir`, `findSpecDirName`, `SpecDirMatch`) that compares the numeric
  value of the leading `^(\d+)-` segment, prefers an exact non-padded directory,
  and reports ambiguity when more than one padded directory resolves to the same
  issue. `@generacy-ai/orchestrator` (`evaluateTasksMd`, `epic-post-tasks`,
  `clarification-poster`) and `@generacy-ai/generacy` (`cockpit context`) resolve
  spec dirs through it, as do the engine's own preflight / get-context /
  post-tasks-summary actions. Branch-name `startsWith` checks are unchanged.

- Updated dependencies [b493970]
- Updated dependencies [112596d]
- Updated dependencies [112f69a]
- Updated dependencies [02c5921]
  - @generacy-ai/workflow-engine@0.9.0
  - @generacy-ai/orchestrator@0.13.4
  - @generacy-ai/cockpit@0.10.1

## 0.11.0

### Minor Changes

- 318a7e7: Gateway-route validate warning + doctor `llm-gateway` check (#1200).

  `generacy validate` now emits a warning when a config entry explicitly sets a
  `model` that resolves to the LLM gateway route (one containing `/`) while
  `GENERACY_LLM_GATEWAY_URL` is unset in the environment — the model would not
  route anywhere at spawn time. Warnings walk the orchestrator agent tiers
  (`default`, workflow defaults, phases) plus the tolerant `cockpit.auto.agents.*`
  block, name the exact config path, and stay on the warnings-only channel
  (exit code 0).

  `generacy doctor` gains an `llm-gateway` check (category `services`, P1): it
  skips when `GENERACY_LLM_GATEWAY_URL` is unset, fails fast without fetching when
  the URL is set but `GENERACY_LLM_GATEWAY_TOKEN` is missing, and otherwise probes
  `GET /v1/models` (falling back to a single-token `POST /v1/messages` on 404/405)
  with a 2s per-request timeout to confirm the gateway is reachable and
  authenticated.

- 148534c: Add an opt-in LLM gateway (Bifrost) sidecar to scaffolded clusters (#1202). A
  `--llm-gateway` / `--no-llm-gateway` flag (or `GENERACY_LLM_GATEWAY_ENABLED=true`)
  on `launch` and `deploy` emits an `llm-gateway` compose service, a generate-once
  `sk-bf-` token in `.env`, `llm-gateway/config.example.json` + create-if-absent
  `config.json`, and a commented `.env.local`. The toggle persists as
  `llmGateway: true` in `cluster.yaml`; disabled output stays byte-identical.

### Patch Changes

- d213439: Enable Docker-in-Docker in the scaffolded compose for cluster-microservices clusters

  `scaffoldDockerCompose` never emitted `privileged: true`, `ENABLE_DIND=true`, or
  `DOCKER_CONTEXT=host`, so every cluster created by `generacy launch` (the npx/UI path)
  or `generacy deploy` ran with DinD off — including `cluster-microservices` clusters,
  where the image ships dockerd specifically to support it. `setup-docker-dind.sh` takes
  a silent early return when `ENABLE_DIND` is unset, so the only symptom was a missing
  `/var/run/docker.sock` with nothing in the logs.

  The scaffolder now mirrors the reference `cluster-microservices` devcontainer compose.
  `cluster-base` is deliberately unchanged: it ships no dockerd and reaches the host
  daemon through a baked-in `DOCKER_HOST`.

  Existing affected clusters need `docker compose down && up` — `privileged` cannot be
  changed on a live container.

- 9ad3f70: Scope cockpit doorbell gate-answer replay by epic ref set and persist the
  consumed position (#1228).

  The answers-file tailer (`AnswersFileSource`) now scopes gate answers by
  membership in the bound epic's resolved ref set (epic + children, cross-repo
  included) via a shared `EpicRefSetHolder`, replacing the owner/repo string
  compare that silently dropped legitimate cross-repo epic children (closes
  #1111). Unknown refs trigger a throttled re-resolve before being dropped.

  The tailer also persists its consumed `{ino, offset}` per epic scope in a new
  `AnswersCursorStore` (atomic tmp+rename, debounced), so a doorbell restart
  resumes from the last consumed byte instead of replaying from byte 0. A missing
  or stale cursor falls back to a byte-0 replay bounded by an `answeredAt` recency
  window (default 24 h, override `COCKPIT_ANSWERS_REPLAY_WINDOW_MS`) and the
  ref-set scope. Harness mode (no `gh`) keeps the legacy owner/repo compare.

  Review follow-ups on the same change:

  - An in-place truncation of the answers file (same inode) no longer strands the cursor at
    a stale, too-high offset: every replay branch now rewrites the cursor rather than
    relying on the monotonic-within-inode `advance()` guard.
  - If the epic ref-set oracle has never resolved (a GitHub 403 / rate limit at startup),
    the scope test fails open to the legacy owner/repo compare instead of dropping every
    answer — including the bound epic's own — as "cross-epic".
  - A ref-set miss inside a throttle window that was armed by a _failed_ resolve now defers
    the line for a later retry instead of dropping it permanently.
  - The cursor advances only past a line that was actually consumed: a rejected `onEvent`
    sink, or a `stop()` that races the emit, leaves the line for the next tick.
  - `answerLineFixture()` (`@generacy-ai/cockpit`) now defaults `answeredAt` to call time.
    A hard-coded date silently ages past the new replay recency window and made every
    harness answer disappear with no assertion naming the cause.

- ae10530: Cockpit poll path scopes events to the epic's resolved ref set: replace the free-text `gh search issues` query with an exact aliased-GraphQL `issueOrPullRequest(number:)` lookup (`GhWrapper.batchLookupIssuesOrPrs`) plus a defensive post-filter, so foreign issues no longer leak onto the epic event bus and PR refs are no longer hidden (#1229).
- f251eca: Scaffolded cluster compose now sets `ANTHROPIC_CONFIG_DIR=/home/node/.claude/anthropic-config` on the orchestrator and every worker. Claude Code keeps its OAuth credentials in `~/.config/anthropic`, which is outside `~/.claude`, so the shared `claude-config` volume no longer carried the login on its own: workers spawned an unauthenticated CLI and each phase exited "Not logged in" in <1s while the phase runner committed an empty phase. Relocating that store into the shared volume restores one login for the whole cluster.
- Updated dependencies [ea367b0]
- Updated dependencies [cd4f062]
- Updated dependencies [df3e00f]
- Updated dependencies [3f2a026]
- Updated dependencies [82543bc]
- Updated dependencies [bbd6ff6]
- Updated dependencies [9ad3f70]
- Updated dependencies [ae10530]
  - @generacy-ai/generacy-plugin-claude-code@0.7.0
  - @generacy-ai/orchestrator@0.13.3
  - @generacy-ai/workflow-engine@0.8.0
  - @generacy-ai/cockpit@0.10.0

## 0.10.3

### Patch Changes

- 8c925b4: Add `review` and `remediate` to the workflow phase machinery (#1121).

  Widens the canonical `WorkflowPhase` vocabulary with two new phases and threads them through every hand-maintained duplication site so the packages compile and existing runs stay byte-identical. This ships type/config/label plumbing plus inert stub execution only — real executors, prompts, verdict/finding logic, and concrete `remediate` triggers land in later epic issues.

  `@generacy-ai/workflow-engine` (minor) adds the `phase:`/`completed:`/`failed:`/`failed:*-repeated` label families for both `review` and `remediate` to `WORKFLOW_LABELS` (no `waiting-for:` gate labels) and widens the `CorePhase` union.

  `@generacy-ai/config` (minor) widens the public `template-schema` `phases` keys to accept optional `review` / `remediate` agent entries.

  `@generacy-ai/orchestrator` (patch) inserts `review` into `PHASE_SEQUENCE` between `implement` and `validate` (feature/bugfix inherit it; `speckit-epic` unchanged), maps both new phases to the `implementation` stage, adds a `reviewPhaseEnabled` flag (default `false`) that skips `review` before any label side effect fires, adds an inert stub executor for both phases, and adds an off-sequence `remediate` seam gated on an injectable `remediateTrigger` (undefined in production → dead by default).

  `@generacy-ai/generacy` (patch) adds `review` / `remediate` to the cockpit `resume` `KNOWN_PHASES` list.

- d6d53d7: Add `remediation-limit` (#1120) and `ci` (#1133) to the cockpit gate-type wire
  enum (`GateTypeSchema`) in both in-repo mirrors — the canonical
  `@generacy-ai/cockpit` enum (`packages/cockpit/src/gates/schema.ts`) and the
  MCP-boundary mirror (`packages/generacy/src/cli/commands/cockpit/mcp/gates/schemas.ts`).
  Both engine-raisable operator gates were previously `.strict()`-rejected as
  `invalid-args` under `/cockpit:auto --gates=ui`. The two members are appended
  after `scope-drained`; the existing 8 values are neither reordered nor renamed.
  The four exhaustive `Record<GateType, …>` fixture maps in
  `packages/cockpit/src/gates/fixtures.ts` gain plain-string generations for the
  new types (no new derivation helper). Cluster-side only; the cloud
  `cockpitGateTypeEnum` mirror is coordinated separately.
- 4e0ad87: Add an engine-side `tasks.md` safety net for the implement→continue increment (#1187, `workflow:speckit-bugfix`).

  The implement→continue increment previously fired only when the agent emitted a `SPECKIT_IMPLEMENT_PARTIAL` sentinel. When the agent stopped mid-tasklist without emitting it, `result.implementResult` was `undefined`, the re-loop was skipped, `completed:implement` was granted, and a substantially-unfinished tree advanced into review→remediate (which caps and stalls).

  The fix adds an engine-side fallback: after a `success` implement phase with **no** sentinel, the engine reads the workflow's `tasks.md`, counts unchecked `- [ ]` tasks, and — when work remains — synthesizes a `result.implementResult` so the existing increment block (WIP commit/push, fresh session, no-progress guard, `i--; continue`) drives re-entry unchanged. The sentinel stays the fast path; `tasks.md` becomes the fallback source of truth. All changes are orchestrator-internal (`worker/` surface, not re-exported at the package public boundary); no new public exports and no new label vocabulary. A fully-checked or task-less `tasks.md` advances exactly as today, and an unreadable/ambiguous fallback source logs and advances (fail-open).

  Also fixes a latent teardown hang in `@generacy-ai/generacy`'s cockpit doorbell `AnswersFileSource`: the `fs.watch` async iterator was awaited on `stop()` without an `AbortSignal`, so a pending `next()`/`return()` never settled once the watch loop was active (parent dir present), hanging teardown until the test timeout. An `AbortController` is now wired through the watcher and aborted before `stop()` awaits the iterator's `return()`.

- c77ecaa: Make deploy `runActivation` pure w.r.t. `GENERACY_PROJECT_ID` (#1190).

  `runActivation` no longer reads `process.env['GENERACY_PROJECT_ID']` directly;
  it accepts an optional `projectId` on `ActivateOptions` and the single ambient
  read now lives at the `deploy` command composition root (`index.ts`). This
  makes the activation-URL branch deterministically testable independent of the
  ambient environment. The generated URL is byte-identical to before (projectId
  is appended only when truthy). No public export change.

- Updated dependencies [8c925b4]
- Updated dependencies [cf38f6b]
- Updated dependencies [c1154f5]
- Updated dependencies [6920dc0]
- Updated dependencies [1ec9980]
- Updated dependencies [428f8c6]
- Updated dependencies [1484e11]
- Updated dependencies [9fe10bf]
- Updated dependencies [81f873b]
- Updated dependencies [d4c7f66]
- Updated dependencies [a7658b4]
- Updated dependencies [9f309be]
- Updated dependencies [109f5df]
- Updated dependencies [77e8334]
- Updated dependencies [8a5375a]
- Updated dependencies [c78d07a]
- Updated dependencies [6a5b1c3]
- Updated dependencies [c78736b]
- Updated dependencies [a1099e3]
- Updated dependencies [ea0b243]
- Updated dependencies [975156e]
- Updated dependencies [d6d53d7]
- Updated dependencies [5dfedcb]
- Updated dependencies [2ff9839]
- Updated dependencies [a56f79e]
- Updated dependencies [1adc973]
- Updated dependencies [4e0ad87]
- Updated dependencies [b7b6151]
- Updated dependencies [7be3119]
- Updated dependencies [a625c4c]
- Updated dependencies [06c6b3e]
- Updated dependencies [79672be]
  - @generacy-ai/workflow-engine@0.7.0
  - @generacy-ai/config@0.6.0
  - @generacy-ai/orchestrator@0.13.2
  - @generacy-ai/cockpit@0.9.0

## 0.10.2

### Patch Changes

- 674cc22: Cockpit doorbell + scope + queue: compare owner/repo case-insensitively (#1106).

  GitHub owner/repo names are case-insensitive, but four sites in the cockpit
  consumer path compared them with a raw `!==`, silently dropping legitimate
  work whenever operator-typed and GitHub-canonical casings differed:

  - `AnswersFileSource` repo-scope filter — dropped child-issue gate answers so
    the /cockpit:auto doorbell never fired.
  - `webhookToStreamEvent` + `SmeeDoorbellSource#buildRefSet` — every
    `issues`/`pull_request`/`check_run` webhook returned null when the epic body
    and the payload disagreed on casing, so the smee doorbell never fired at all.
  - `applyScopeMutation` (`lineMatchesRef`) — `cockpit_scope_add` produced
    duplicate task-list entries; `scope remove` was a silent no-op.
  - `cockpit queue` (`classifyRow`, phase loop, `pickTargetRepo`) — mixed-case
    refs were treated as separate repos or classified `cross-repo`, so no issue
    was ever labeled or assigned.

  All four sites now normalize owner/repo to lowercase before comparison. Issue
  numbers, gate keys, gate ids, free-text, file paths, and drop-log lines are
  unchanged. Emitted event `repo`/`url` fields still use the payload's original
  casing.

- ad5fb14: `setup auth` and `setup workspace` no longer clobber the JIT git credential helper on wizard-mode clusters. Both commands previously configured static credentials from the activation-time `GH_TOKEN` (a 1-hour GitHub App installation token) — `setup auth` wrote `credential.helper store` + `~/.git-credentials`, and `setup workspace` ran `gh auth setup-git`, replacing the `git-credential-generacy` helper wired by cluster-base's setup-credentials.sh. Workers (which run no git-helper-guard) then lost all git auth an hour after activation. When wizard mode is active and the JIT helper is present in git config, both commands now leave credential configuration untouched.
- Updated dependencies [d533b41]
- Updated dependencies [c5343ef]
  - @generacy-ai/workflow-engine@0.6.0
  - @generacy-ai/orchestrator@0.13.1
  - @generacy-ai/cockpit@0.8.1

## 0.10.1

### Patch Changes

- 753601a: `generacy setup build` now registers the agency MCP server with `--mode speckit`, scoping worker sessions to the 11 tools the speckit playbooks actually use (~6 KB of tool definitions per session instead of ~26 KB / 49 tools in agency's default coding mode). The mode and flag ship in agency ≥ the PR pairing this change; older agency CLIs ignore unknown argv, so mixed versions degrade gracefully to today's behavior.
- Updated dependencies [dcf915d]
  - @generacy-ai/cockpit@0.8.0
  - @generacy-ai/orchestrator@0.13.0

## 0.10.0

### Minor Changes

- 75ba0f7: Add optional per-phase `effort` alongside `model` on the `orchestrator.agents` block (#1095), and bring the two fixer paths that ignored agent config into parity with `pr-feedback-handler`.

  - `@generacy-ai/config`: new `EffortSchema` enum (`low | medium | high | xhigh | max`), new optional `effort` field on `AgentEntrySchema`, and `.strict()` on `AgentEntrySchema` / `WorkflowAgentEntriesSchema` (both levels) / `AgentsConfigSchema`. Typos inside `orchestrator.agents` (`defualt:`, `implment:`, `efort:`) now fail validation; typos outside the block continue to strip silently.
  - `@generacy-ai/generacy-plugin-claude-code`: new public static `ClaudeCodeLaunchPlugin.hasEffortMechanism()` — probes `claude --help` once per process (result cached) and reports whether `--effort` is a recognized flag, so a container whose CLI predates or removes `--effort` reports `false` and the drop warning fires instead of a silent unknown-option spawn failure. `--effort` is now appended by all four builders (`buildPhaseLaunch`, `buildPrFeedbackLaunch`, `buildValidateFixLaunch`, `buildMergeConflictLaunch`). `buildValidateFixLaunch` and `buildMergeConflictLaunch` also gain the `--model` push previously missing on those two paths.
  - `@generacy-ai/generacy`: new `loadConfigWithWarnings` helper + `warnings` field on `generacy validate --json` output. When `effort` is set but the resolved provider has no CLI mechanism for effort in this release, a warning naming both `effort` and the provider is surfaced on both the auto-discovery and explicit-path branches (exit code stays 0). New "Orchestrator Agent Selection" section in `docs/docs/getting-started/configuration.md` and an updated `packages/generacy/examples/config-full.yaml` demonstrate the block with `effort:`.
  - `@generacy-ai/orchestrator`: internal plumbing only — `mergeAgentEntry` and `resolveAgentForPhase` learn to walk `effort` as a fourth independent field; `CliSpawnOptions` + `PhaseIntent` / `PrFeedbackIntent` / `ValidateFixIntent` / `MergeConflictIntent` gain the field; `validate-fix-handler` and `merge-conflict-handler` now call `resolveAgentForPhase(config, workflowName, 'implement')` and forward `{ provider, model, effort }` to their intents and `LaunchRequest.provider`. `cli-spawner` and all three fixer handlers (`pr-feedback`, `validate-fix`, `merge-conflict`) emit one `agent.effort.dropped` warn line per spawn when `effort` cannot be delivered (extracted into shared `effort-mechanism-check.ts`). `MergeConflictMonitorService` now enqueues unlabeled paused issues with `workflowName: 'unknown'` (mirrors `pr-feedback-monitor-service.resolveWorkflowName`) so the handler-side Q1=B fallback is reachable in production.

  Behavior-preserving: any repo with no `agents` block, or with `agents` set but `effort` unset, produces byte-identical argv + env across all four spawn paths (SC-004).

### Patch Changes

- 5df2231: Remove the hardcoded `develop` workspace branch so `generacy setup workspace` no longer force-switches every repo. `convertTemplateConfig` now passes a new optional top-level template `branch:` key through verbatim instead of always emitting `branch: 'develop'`, and `WorkspaceConfigSchema.branch` becomes `z.string().min(1).optional()` with no default — `undefined` is a representable "no preference" (FR-001 / FR-002).

  The `setup workspace` resolution chain (`--branch` > `REPO_BRANCH` > `DEFAULT_BRANCH` > config branch) loses its terminal `?? 'develop'` fallback (FR-007). When no tier supplies a branch, setup never switches an existing checkout: it fetches and pulls the current branch, and leaves detached HEADs or branches with no matching `origin/<b>` fetched-but-untouched while still reporting success. New repos clone without `--branch`. The `Configuration` log line reports the resolved `branchSource` and renders the no-preference case as `(repo default / current branch)` (FR-006).

  Explicit-branch behavior is unchanged. Fixes #1088.

- Updated dependencies [5df2231]
- Updated dependencies [c06f16d]
- Updated dependencies [75ba0f7]
  - @generacy-ai/config@0.5.0
  - @generacy-ai/orchestrator@0.12.1
  - @generacy-ai/cockpit@0.7.1

## 0.9.1

### Patch Changes

- 41926ac: fix(cluster): give every container its own `~/.claude.json` instead of sharing the host's.

  Scaffolded clusters bound the operator's live `~/.claude.json` read-write into the orchestrator and every worker. Because that is one file per _host_, not per cluster, every cluster on a machine shared it — and `generacy setup build` writes an absolute, image-flavour-specific agency CLI path into `mcpServers.agency`. Whichever cluster bootstrapped last silently overwrote that entry for all the others, so a source-build cluster could inherit a `/shared-packages/...` path that does not exist in its containers and come up with a dead Agency MCP server.

  `claude.json` is now mounted read-only at `/seed/claude.json` and copied to `~/.claude.json` by the container entrypoint on first start (requires the matching cluster-base change; the copy is skipped when no seed is present, so an older image is unaffected). Containers write only to their private copy, which also removes orchestrator-and-N-workers concurrently writing one JSON file.

  The seed is a filtered copy rather than the host file itself, so host-specific state never reaches a container:

  - **dropped** — `mcpServers` (the flavour-specific paths above, regenerated per container by `setup build`), `projects` (per-directory history keyed by host paths, and most of the file's bulk), `machineID`, and the GrowthBook/experiment caches the CLI refetches anyway.
  - **kept** — `oauthAccount`, `userID`, `hasCompletedOnboarding`, `lastOnboardingVersion`, `installMethod`, `autoUpdates`, `theme`.

  Auth is unaffected: tokens live in `~/.claude/.credentials.json`, which is already a per-cluster named volume. An existing seed is never overwritten, so a hand-tuned one survives re-scaffolding.

## 0.9.0

### Minor Changes

- 2d1adbc: Add `cockpit_claim` + `cockpit_release` MCP tools for per-scope active-driver claim (#1015). Two concurrent `/cockpit:auto` conversations can no longer silently double-drive the same scope: the claim is stored as an `<!-- cockpit:claim v1 -->` marker comment on the scope issue (source of truth) plus a `cockpit:claimed` label (enumeration index). Claim is idempotent (acquire / refresh / takeover) with a 10-minute absolute staleness threshold. Refusal payload carries the incumbent's full `holder` claim + `commentUrl` so the calling skill can render an actionable gate without a second GitHub call. `@generacy-ai/cockpit` gains two `GhWrapper` methods — `editIssueComment` and `deleteIssueComment` — plus an `id: number` field on `IssueComment` (REST-numeric comment id extracted from the URL). Observer tools (`cockpit_status`, `cockpit_context`, `cockpit_await_events`) are structurally unable to touch the claim (verified by regression test).
- dc3ea12: feat(cockpit-mcp): add `cockpit_gate_open` and `cockpit_gate_ack` HTTP-client tools for the Cockpit Remote Gates epic (#1022).
- 54cc699: Add answers-file tailer to `generacy cockpit doorbell` (#1023). The doorbell now tails `/workspaces/.generacy/cockpit/answers.ndjson` alongside its smee subscription and poll-fallback subscriber, waits for the parent dir / file to appear (never `mkdir`s), replays existing content on start (capped at the last 10 000 lines, aligned with the in-process event-bus retention), and handles rotation + truncation via inode + size tracking. Each validated line is emitted as a new `{"type":"gate-answer",…}` variant on `CockpitStreamEvent` — surfaces on both stdout NDJSON (harness `Monitor` wake path) and the per-epic in-process bus (`cockpit_await_events` wake path). Lines from other epics are dropped with an `info` log naming the `gateId`; malformed lines are skipped with `warn`. The stream continues on errors and stdout stays event-only. Consumers dispatching on `event.type` should add a `case 'gate-answer'` arm.
- dbb0fbe: Cockpit gates — read-only status query + stable sweep generation derivation (#1038).

  Adds three additive pieces that jointly kill the sweep-duplicate bug in
  `/cockpit:auto --gates=ui`:

  1. **`@generacy-ai/cockpit`** (minor) — new pure helper
     `computeClarificationAnswerSetHash({ questions })`: canonical 12-hex hash of
     the sorted-by-`questionNumber` list of `{ questionNumber, questionText }`.
     Same round of asks → same `generation` → same `gateId`, regardless of
     whether the agency-side sweep or the live in-repo path derived it (SC-002).
     `deriveClarificationGeneration({ batchId })` signature unchanged; the new
     helper is additive.

  2. **`@generacy-ai/generacy`** (minor) — two new read-only MCP tools on the
     cockpit MCP server:

     - `cockpit_gate_status({ issueRef, gateType, generation })` →
       `{ gateId, status: 'open' | 'answered' | 'absent' }`
     - `cockpit_gate_list({ issueRef, gateType? })` →
       `{ gates: [{ gateId, gateType, generation, status }], truncated? }`
       Both are thin HTTP clients over `GET /cockpit/gates`. Adds one new
       `ErrorClass` union member (`query-unreachable`), distinct from `transport`
       so the sweep's downstream dispatch can differ (abort vs. AskUserQuestion
       fallback). Retry policy: 3 attempts, 0/1500/3500 ms (≤5s total).

  3. **`@generacy-ai/orchestrator`** (patch) — new `GET /cockpit/gates` route +
     `CloudGateQueryClient` (mirrors `packages/control-plane/src/services/cloud-pull-client.ts`).
     The route dispatches to the cloud via HTTPS + cluster API key, applies the
     seven-to-three cloud-status collapse, and the non-terminal filter for
     list-mode responses. Existing `POST /cockpit/gates` handlers untouched.

  Unblocks the agency-side sweep (generacy-ai/agency#450) and the cloud-side
  Firestore query endpoint (generacy-ai/generacy-cloud epic 850).

- 8b8ed56: Fix cross-run terminal-gate collisions by folding an optional per-run discriminator into `gateKey` (#1053). `deriveGateKey(issueRef, gateType, generation)` gains an optional fourth argument `runId?: string`; when passed, the derivation appends `:${runId}` to the pre-image so a re-run of the same natural gate (same `issueRef`, `gateType`, `generation`) produces a fresh `gateId` and stops colliding with a terminal cloud doc from a prior run. `deriveGateId`'s hash function, output length, and 24-hex encoding are unchanged; `GateOpenWireSchema` and `GateOutcomeWireSchema` field-sets are unchanged (the wire carries only the longer opaque `gateKey` string).

  MCP tool surface: `GateOpenInputSchema` and `GateAckInputSchema` accept optional `runId?: z.string().min(1).optional()`. `cockpit_gate_open` threads the explicit `runId` through the derivation; when omitted, the tool derives with the pre-#1053 3-tuple shape (byte-for-byte back-compat) and logs the source at `info` as `runIdSource: 'unset'` (event `cockpit_gate_open.runid-source`). A process-scoped fallback (`INSTANCE_NONCE`) was rejected on review — it re-introduced the same cross-run collision this fix exists to close (two `/cockpit:auto` runs in one MCP-server process share the nonce) and desynced against the cloud's positional-3-tuple `generationFromGateKey` read-side parser. `cockpit_gate_ack` accepts-and-ignores `runId` for envelope symmetry. `askedAt` is hoisted above the retry boundary via a per-`gateId` in-memory cache so within-run retries produce byte-identical wire frames — US2 correctness no longer depends on cloud `gateId`-keyed dedup.

  The end-to-end #1053 fix requires the sibling `/cockpit:auto` skill (agency repo, FR-006) to thread the auto-run id through as `runId`. Until that companion lands, the schema surface is present but the per-run discriminator is a no-op on the default path (`runIdSource: 'unset'`); a caller that passes an explicit `runId` today already gets a fresh `gateId` per run.

  Ships US1 + US2 only. FR-004 / FR-005 / FR-007 (terminal-collision detection + the new `'terminal-collision'` `ErrorClass` value + ack-path parity) and FR-006 (skill-side handler in the sibling `agency` repo) ship in a follow-up PR gated on generacy-cloud#887.

### Patch Changes

- 7c69dba: Resolver: phase-shaped `####` headings open phases; bare `#N` refs in checkboxes resolve to scope repo (#1014).
- 68c820c: Cluster-side integration harness for the Cockpit Remote Gates epic (#1024).

  Composes the four P1 siblings end-to-end against a fake relay peer — no cloud,
  no live GitHub, no smee: a light in-process orchestrator (real gate/answer
  routes + answers-file writer + retain-and-replay retainer), a real
  `ClusterRelayClient` dialed at a `ws` fake peer, and the REAL `generacy cockpit
doorbell` spawned as a child process. The eight cross-component scenarios of
  `specs/1024-part-cockpit-remote-gates/contracts/scenario-catalog.md` (S1a, S1b,
  S2, S3, S4, S5, F1, F2, F3) run with real assertions.

  Public API (`@generacy-ai/cockpit`, minor): adds wire-envelope fixture builders
  so cluster and cloud (P2) single-source the transport shapes — `gateOpenFixture`,
  `gateAckFixture`, `answerLineFixture`, `DEFAULT_WIRE_SCOPE`, `DEFAULT_WIRE_EPIC_REF`.
  The `packages/cockpit/README.md` §"Gates protocol" table is updated to match.

  Doorbell (`@generacy-ai/generacy`, patch): the `cockpit doorbell` command now
  honours `COCKPIT_ANSWERS_FILE` for its tail target, plus an env-gated hermetic
  harness mode (`COCKPIT_DOORBELL_HARNESS=1`) that tails the answers file with a
  local in-process bus and no GitHub — the seam that lets the harness exercise
  FR-005/007/013/015 against the real binary offline (FR-012 / env-seams S-5).

- 403f0c3: fix(cockpit): conform the gate wire contract to the frozen spec (#1034).

  The `packages/cockpit/src/gates/` module previously shipped an invented gate
  wire envelope (`kind`-discriminated, `scope`-wrapped, with a `gate-ack`
  sub-event and a nested-`answer` down-path) that matched **neither** the frozen
  authoritative contract in
  `tetrad-development/docs/cockpit-remote-gates-plan.md § "Wire contracts"` **nor**
  the generacy-cloud receiver (`gates-wire.md` Shapes 1/2/3), which dispatches on
  `data.type` and log-drops any unknown subtype. Net effect: the orchestrator's
  own `GateOpenSchema` rejected the plugin's `cockpit_gate_open` call, and even a
  patched frame would have been silently dropped cloud-side (`data.type ===
undefined`) — no gate ever reached the operator inbox. This supersedes the
  envelope portions of #1032/#1033 (gate-open `scope`) and the gate-ack work
  (#1035), which refined the wrong shape.

  Now conformant to the frozen contract (the cloud is the authoritative
  receiver/sender; these schemas mirror it field-for-field):

  - **Schema module** (`packages/cockpit/src/gates/`): `GateOpenSchema`
    (`type:'gate-open'`, flat — `gateKey`, `gateType` enum, `title`/`body`/
    `options`/`allowFreeText`/`sessionId`/`askedAt`, 24-hex `gateId`),
    `GateOutcomeSchema` (`type:'gate-outcome'` — THE ACK, replaces `GateAckSchema`),
    `GateAnswerSchema` (down-path `type:'gate-answer'`, flat `optionId`/`freeText`/
    `actor`, both `freeText` and `actor.email`/`actor.displayName` **nullable** to
    match what the cloud sends). Adds `deriveGateKey`/`deriveGateId`
    (`sha256(gateKey)[:24]`). Removes the dead `GateAckSchema` /
    `GateAnswerEnvelopeSchema`.
  - **Orchestrator** (`routes/cockpit-gates.ts`, `routes/cockpit-answers.ts`): the
    `/ack` route now stamps `type:'gate-outcome'` (path-authoritative `gateId`,
    defaulted `at`) instead of emitting a `gate-ack`; the emitted relay `data`
    carries `type` as the cloud sub-event discriminator; `/cockpit/answers`
    validates the frozen flat `GateAnswerSchema` (24-hex `gateId`) before append.
  - **MCP tools**: `cockpit_gate_open` now **derives** `gateKey`+`gateId` in TS
    and self-validates the assembled frozen record before POSTing (the plugin/LLM
    never hand-builds a sha256); `cockpit_gate_ack` assembles a `gate-outcome`.
  - **Doorbell**: the answers tailer parses the frozen flat down-path line
    (`type`/`gateKey`/flat `optionId`/`freeText`/`actor`); repo-scope filter keys
    on the `gateKey` issue-ref (owner/repo, child-issue numbers pass).

  Known follow-up: cross-repo child-issue answers are dropped by the tailer's
  owner/repo scope filter (documented inline; cross-repo remote gates are not yet
  exercised). Pairs with the `@generacy-ai/claude-plugin-cockpit` change that
  emits the frozen record shape.

- 82077f1: Phase B of the #1053 fix: widen `cockpit_gate_status` / `cockpit_gate_list`
  MCP schemas to accept an optional `runId` field, and thread it through the
  query client + orchestrator route + cloud gate-query client so a caller that
  supplied `runId` on `cockpit_gate_open` can then re-issue `cockpit_gate_status`
  in the same run and observe `open` (not `absent`).

  - `cockpit_gate_status`: schema widened, `runId` forwarded to the cloud as a
    `runId=<value>` query-string parameter (camelCase); post-call log line emits
    `runIdSource: 'explicit' | 'unset'` on success + failure paths (value never
    logged).
  - `cockpit_gate_list`: schema widened for surface parity; handler drops
    `runId` before calling the client (cloud route 400s any list carrying `runId`).
    No `runIdSource` log line on list.

  Byte-compat: with `runId` omitted, every derived key, id, and outbound URL is
  byte-identical to today (pinned by snapshot + structural tests).

  Requires cloud Phase A (generacy-cloud#892, merge `192fca7c`, deployed
  `2026-07-29T04:07:07Z`). On-call MUST verify Phase A is in prod at merge time.

- c4c3f96: Mint a `frameId` per outbound cockpit frame and correlate `cluster.cockpit.reply` back to it (#1077). The orchestrator's `POST /cockpit/gates` and `POST /cockpit/gates/:id/ack` handlers now mint an `frm_<24-hex>` id at request-accept time (before `tryEmitOrRetain`), so the 202 echoes the id, retained frames carry it into the retain queue, and drain emits it verbatim. A caller-supplied `frameId` on the request body overrides the route mint. `@generacy-ai/cluster-relay` gains a new public `registerPendingFrame(frameId, meta)` method and `PendingFrameMeta` export; the `cluster.cockpit.reply` receive branch settles matching pending entries (info log with `ageMs`), quiet-drops unknown ones (info log naming the `frameId`), and evicts on a 30s TTL (debug log). The map is preserved across transient WebSocket disconnects and cleared on `disconnect()`. `@generacy-ai/generacy`'s `GateOpenWireSchema` / `GateOutcomeWireSchema` gain an optional `frameId` field so callers that hand-supply one pass the tool's self-check.
- f14931b: Re-justify the handler-side `runId` drop in `cockpit_gate_list` after
  generacy-cloud#894 (documentation-and-test-only; behavior byte-identical).
- 8a579a0: fix(cockpit-mcp): cockpit_gate_open parses the real orchestrator ack (fixes "malformed gate-open response").

  Follow-up to the #1034 wire-contract reconciliation, found in the agency#450
  `--gates=ui` dogfood re-run: with the frozen up-path now correct, the gate-open
  POST succeeds — but the tool then reported `internal: orchestrator returned
malformed gate-open response` and fell back to a local `AskUserQuestion`.

  Root cause: `GateOpenResponseSchema` still asserted a fictional `{ gateId, status }`
  echo, but the orchestrator `/cockpit/gates` route is fire-and-forget — it emits the
  gate on the `cluster.cockpit` relay and replies `202 { accepted, retained,
retainQueue? }`, never echoing a gateId (the inbox URL is assigned cloud-side,
  async). The parity tests mocked the fictional shape, so the route↔tool response
  mismatch was never exercised.

  Fix: `GateOpenResponseSchema` now validates the real `{ accepted, retained }` ack,
  and the tool maps it to the caller-facing `{ gateId, status }` using the gateId it
  DERIVED (`retained` → queued/relay-down, else `open`). Adds parity pins for the
  real ack (open + retained) and a regression pin that the old `{ gateId, status }`
  echo is now rejected as malformed. Cluster-only; no wire-contract or cloud change.

- 7c1c15c: fix(cockpit-mcp): `cockpit_gate_ack` now builds the full ack envelope the orchestrator requires. It POSTed only `{ outcome, detail? }`, but the orchestrator's authoritative `GateAckSchema` (`@generacy-ai/cockpit`) requires `{ kind:'gate-ack', gateId, generation:number, outcome, ackedAt }` — so gate resolution 400'd after a gate opened. The ack tool input now takes `generation` (the answered delivery's generation, which the cloud's `upsertGate` stale-guard needs), and the tool builds `{ kind:'gate-ack', gateId, generation, outcome, ackedAt: now, detail? }`. Part of the gate wire-contract reconciliation (#1034); pairs with the agency plugin passing `generation` to the ack.
- 094e154: fix(cockpit-mcp): give `cockpit_gate_open` a real input schema so `--gates=ui` stops 401/invalid-args'ing. `GateRecordSchema` was a `z.record().and(z.object({}).passthrough())` intersection, which has no `.shape` — so the MCP SDK advertised an **empty** input schema for the tool. With no declared property types, the tool-call boundary stringified the typed `generation` (number) and `scope` (object) fields, and the orchestrator's authoritative `GateOpenSchema` rejected the envelope as `invalid-args`. Replace it with a flat `z.object({...}).passthrough()` that types the fields (mirroring `GateOpenSchema`, but leniently so it never rejects an envelope the orchestrator would accept). Adds a regression pin.
- Updated dependencies [7c69dba]
- Updated dependencies [2d1adbc]
- Updated dependencies [ff142d7]
- Updated dependencies [bcbcc6b]
- Updated dependencies [7db8ba2]
- Updated dependencies [68c820c]
- Updated dependencies [403f0c3]
- Updated dependencies [dbb0fbe]
- Updated dependencies [bdbde27]
- Updated dependencies [66cf1d6]
- Updated dependencies [00c6b54]
- Updated dependencies [349fdba]
- Updated dependencies [8b8ed56]
- Updated dependencies [afab7d5]
- Updated dependencies [1ce646f]
- Updated dependencies [fbcf85f]
- Updated dependencies [af5619f]
- Updated dependencies [82077f1]
- Updated dependencies [9bfe5af]
- Updated dependencies [63436bf]
- Updated dependencies [cd811d1]
- Updated dependencies [c4c3f96]
- Updated dependencies [751c8b9]
  - @generacy-ai/cockpit@0.7.0
  - @generacy-ai/orchestrator@0.12.0
  - @generacy-ai/workflow-engine@0.5.0

## 0.8.1

### Patch Changes

- Updated dependencies [472cea0]
  - @generacy-ai/orchestrator@0.11.0

## 0.8.0

### Minor Changes

- f7acfbc: Detect LLM-authored epics with `####` phase headers as a loud warning (#1006).

  `@generacy-ai/cockpit`: `parseEpicBody` now emits a `warnings[]` entry containing
  the stable marker substring `phase headers must be '###'` when an epic body has
  zero-populated phases, non-empty ad-hoc refs, and at least one phase-shaped
  `####` heading (e.g. `#### P1 — …` or `#### Phase 2`). Turns a silent
  `/cockpit:auto` stall into an immediate, actionable signal.

  `@generacy-ai/generacy`: `cockpit status --json` envelope and `cockpit_status`
  MCP tool `data` payload gain an additive `warnings: string[]` field, verbatim
  from `parsed.warnings` (empty array on clean bodies). Non-breaking: existing
  consumers that read only `scope` and `rows` continue to work.

### Patch Changes

- Updated dependencies [d15dba7]
- Updated dependencies [f7acfbc]
- Updated dependencies [47ba255]
  - @generacy-ai/orchestrator@0.10.1
  - @generacy-ai/cockpit@0.6.0

## 0.7.0

### Minor Changes

- 31ce4d3: `cockpit doorbell` now emits each event as a full NDJSON line instead of the bare
  event-type discriminator (#985). The wire shape mirrors `cockpit watch` and
  carries `{ type, repo, kind, number, event, to, labels, url, … }` at minimum, so
  `/cockpit:auto` can dispatch without re-querying GitHub per wake — removing the
  ~5000 pts/hr GraphQL rate-limit amplifier. The smee path also populates `to`
  locally via `classifyIssue` (zero added `gh` calls) and stamps an optional
  `checks: 'green' | 'red'` verdict on `pr-checks` / `completed:validate` events
  using the periodic poll's cached `PrSnapshot.checksRollup`.
- d8f5388: Cap smee.io SSE reconnect backoff at 30s (was 5min) and add equal jitter, sharing
  the algorithm via a new `@generacy-ai/smee-backoff` package. Reduces real-time
  recovery latency for the orchestrator webhook receiver and the cockpit doorbell
  after a transient smee.io outage.

### Patch Changes

- ca865c3: Add a `webhook-config` stage to the `/cockpit:auto` doorbell channel discovery that reads the smee.io URL directly from the registered repo webhook via `gh api /repos/{owner}/{repo}/hooks`, removing the `COCKPIT_DOORBELL_SMEE_URL` workaround for operator sessions that do not share the cluster's filesystem.
- 887242f: fix: cockpit_context now finds clarification comments after `waiting-for:clarification` label re-application

  `findClarificationComment` used to anchor on the most-recent `labeled` timeline event, which failed whenever requeue / boot-resume / cluster-restart re-applied the label without re-posting questions. It now positively identifies clarification-question comments via the shared `CLARIFICATION_QUESTION_MARKERS` registry (marker-first), falling back to the label-timeline heuristic with a deprecation warn when no marker-carrying comment exists. Resolves #995.

- 7f9abdf: Runtime demotion in the cockpit doorbell is now a non-terminal live bridge that
  keeps the sensor stdout stream open across smee.io outages and quiet windows
  (#997, `workflow:speckit-bugfix`).
- aeef996: Raise the cockpit MCP event-bus retention window and registry idle-TTL defaults
  from 10 min to 120 min, expressed as a single shared exported constant
  (`DEFAULT_QUIET_HORIZON_MS`) in
  `packages/generacy/src/cli/commands/cockpit/mcp/event-bus.ts` so the two
  horizons cannot silently desync (FR-001 / FR-002 / FR-003, #999). Fixes
  `resetFrom:"discarded"` / `"expired"` cursor recoveries during long quiet
  implementation phases of `/cockpit:auto`. Env-var override surface
  (`COCKPIT_MCP_BUS_IDLE_TTL_MS`, `COCKPIT_MCP_EVENT_RETENTION_MS`) and
  constructor/options seams unchanged; `retentionCount = 10_000` unchanged.
- Updated dependencies [e4d91d7]
- Updated dependencies [d8f5388]
- Updated dependencies [890a2e3]
  - @generacy-ai/orchestrator@0.10.0
  - @generacy-ai/smee-backoff@0.2.0

## 0.6.0

### Minor Changes

- 679d2e7: Authorship-gated clarification answer scanner, quote-safe parser, and
  reply-only resume monitor. Replaces the content-sniffing L488 branch in
  `clarification-poster.ts` (which fails both directions — bot self-answers
  its own gate; developer quote-replies get silently discarded) with
  `viewerDidAuthor`-based authorship + a new engine-written answer marker
  family. Cluster-self-authored comments are answer sources only when they
  carry `<!-- generacy-clarification-answers:<batch> -->`, stamped
  exclusively by the new `cockpit_relay_clarify_answers` MCP tool. Adds
  `ClarificationAnswerMonitorService` (mirror of `MergeConflictMonitorService`)
  so a plain reply resumes the paused gate. `hasPendingClarifications` fails
  closed on missing dir / unreadable file / parse failure. Prompt template,
  parser, write-back regex, and cockpit tool now share `PENDING_ANSWER_LITERAL`
  via `@generacy-ai/workflow-engine`, making prompt/parser drift structurally
  impossible. See #958.
- bd43b04: Add `generacy cockpit doorbell <epic-ref>` — a wake-sensor CLI verb for
  `/cockpit:auto` (agency#431). The verb spawns as a background sensor,
  constructs its own in-process refcounted `EpicEventBus` via `acquireEpicBus`,
  and emits one newline-terminated stdout line per bus event (the event `type`
  word: `issue-transition`, `phase-complete`, `epic-complete`) plus an initial
  out-of-band `armed` line. Three arming forms: `doorbell <epic-ref>`,
  `doorbell <tracking-ref> --tracking`, `doorbell --new "<title>"`. Optional
  `--exit-on-epic-complete` mirrors `cockpit watch`. Unblocks auto-drive wake
  latency, which was silently degrading to the 5-min `ScheduleWakeup` heartbeat
  because the skill's arm-command was returning `error: unknown command
'doorbell'`.
- 6770cbc: Wire the smee doorbell end-to-end for operator sessions on smee-live clusters.

  The orchestrator's `SmeeChannelResolver` now mirrors the resolved channel URL
  to a shared workspace path so operator devcontainer/tunnel sessions — which
  do not mount the cluster-internal `generacy-data` volume — can discover it,
  and the doorbell's startup `gh` calls survive transient failures via a two-
  tier retry envelope instead of `exit(2)`-ing on the first hiccup.

### Patch Changes

- c7807a3: Detect repeat-identical phase failures and escalate to artifact repair instead of retrying verbatim (#942).

  A phase failure caused by a defective generated artifact used to fail forever:
  the retry path re-ran the same phase against the same artifacts. On snappoll#8,
  `implement` failed three times with a byte-identical reason (a self-contradictory
  `tasks.md` kept tripping the `no-product-code-changes` post-exit check) and only
  cleared after a 3-hour hand-implementation. Three verbatim-identical failures are
  an unambiguous signal that retrying will not help — the inputs are wrong.

  - `@generacy-ai/workflow-engine`: adds six `failed:<phase>-repeated` label
    definitions (`specify`, `clarify`, `plan`, `tasks`, `implement`, `validate`),
    applied when the same failure fingerprint fires ≥2×.
  - `@generacy-ai/orchestrator`: fingerprints each phase failure (phase + reason)
    and tracks recurrence, so the phase loop stops retrying on the second
    identical failure and surfaces the distinct `failed:<phase>-repeated` state
    rather than looping. Non-identical failures retry as before.
  - `@generacy-ai/generacy`: `cockpit resume` understands the repeated-failure
    state, so the operator is offered the artifact-repair path (repair/regenerate
    the upstream artifact with the failure reason as context) instead of a plain
    requeue that would reproduce the same failure.

- 4c1ff4d: Add defensive content guard to `findClarificationComment` so stage-status
  tables never surface as the clarification batch (#962).

  The finder previously selected the first at-or-after `waiting-for:clarification`
  comment purely by timing, with no body check. #960's symptom (a
  `<!-- generacy-stage:planning -->` status table returned as the clarification
  batch) was only latent because #958 stopped the engine from self-answering
  inside the at-or-after window. The guard rejects candidates whose body carries
  one of six stage-status prefixes (`<!-- generacy-stage:{planning,specification,
implementation}` and the legacy `<!-- speckit-stage:*` twins) at column 0,
  unless the same body also carries a `<!-- generacy-stage:clarification*` override
  marker. Rejected candidates are skipped and scanning continues; the finder
  returns `null` only when every at-or-after candidate is rejected.

- 55844a0: Reduce cockpit's GraphQL point spend during `/cockpit:auto` runs so a single
  shared-token operator doesn't exhaust GitHub's 5k/hr GraphQL bucket. Five
  coordinated fixes at the cockpit CLI + `GhCliWrapper` layer:

  - New `GhResponseCache` — 20s TTL read-through cache with in-flight coalescing
    wired into the four hot-path GraphQL methods (`getPullRequestCheckRuns`,
    `getIssue`, `resolveIssueToPR`, `getPullRequest`). Opt-in via
    `new GhCliWrapper(runner, logger, { cache })`.
  - New `RateLimitScheduler` — probes `gh api rate_limit` and widens the poll
    interval on a hysteresis ladder (`< 20% → 2× base`, `< 5% → 4× base`,
    ceiling `5 min`). Honours `retry-after` when present.
  - New `derivePrChecksNeeded()` gate on `runOnePoll` — skips
    `getPullRequestCheckRuns` for terminal-green PRs until head-SHA changes,
    labels change, or a 20-cycle safety re-fetch fires.
  - `resolveEpic` is now refreshed only every 10th cycle in both the CLI watch
    loop and the MCP event-bus loop (was every cycle).
  - `PauseState.skipNextCycle` prevents the immediate-post-catch-up double poll
    after a paused event bus resumes.

  New public exports on `@generacy-ai/cockpit`: `createGhResponseCache`,
  `GhCacheOptions`, `GhResponseCache`, `createRateLimitScheduler`,
  `RateLimitSchedulerOptions`, `RateLimitScheduler`, `RateLimitProbeResult`,
  `GhCliWrapperOptions`, plus a new optional `headRefOid?: string` field on
  `PullRequestSummary`. Bare `new GhCliWrapper(runner)` retains pre-#970
  behavior exactly.

- ffe6d31: `cockpit doorbell` swaps its wake source to a smee.io SSE consumer when a
  cluster smee channel is configured, keeping the existing 30s event-bus poll
  loop as a safety-net fallback (#978). No CLI surface changes and no public
  schemas move (Q1=A preserved): `CockpitEventSchema` enum is unchanged and
  `armed\n` still writes immediately after argument validation. Real-time-first
  on smee-live clusters drops label-to-wake latency from ~25s to ≤ ~3s p95;
  poll-only clusters see no behavior change.
- 80cbd26: fix(cockpit): treat GitHub rate-limit errors as retriable in the doorbell startup-retry classifier

  `classifyGhError` did not recognize GitHub rate-limit errors — the GraphQL primary limit surfaces as plain text (`API rate limit already exceeded …`) with no `HTTP 429` marker, and the secondary/abuse limit arrives as `HTTP 403` — so both fell through to `permanent`, causing `generacy cockpit doorbell` to `exit(3)` instead of retrying. Because rate-limiting is the dominant transient `gh` failure on a shared token, a rate-limited `acquireEpicBus`/`resolveEpic` would kill the wake sensor mid-run and drop `/cockpit:auto` to the 5-minute heartbeat. Primary, secondary, and abuse-detection rate-limit messages are now classified retriable, matched before the permanent 401/403 rules so a 403 secondary limit is no longer mistaken for a scope error.

- Updated dependencies [cbaa48f]
- Updated dependencies [c7807a3]
- Updated dependencies [f26480e]
- Updated dependencies [9341fd1]
- Updated dependencies [bb60299]
- Updated dependencies [d0bafbc]
- Updated dependencies [d4ca687]
- Updated dependencies [1b6d362]
- Updated dependencies [679d2e7]
- Updated dependencies [520b1f1]
- Updated dependencies [405ed96]
- Updated dependencies [55844a0]
- Updated dependencies [01bbb03]
- Updated dependencies [73fe178]
- Updated dependencies [6770cbc]
  - @generacy-ai/orchestrator@0.9.0
  - @generacy-ai/workflow-engine@0.4.0
  - @generacy-ai/cockpit@0.5.0

## 0.5.0

### Minor Changes

- 92ca0b4: Agent provider/model config surface threaded to phase spawns (#814).

  Adds an `orchestrator.agents` config block so a repo's `.generacy/config.yaml`
  can select the agent `{ provider, model }` per workflow phase. Ships immediate
  value: per-phase **model** selection for Claude Code, ahead of any new provider.

  - `@generacy-ai/config`: `OrchestratorSettingsSchema` gains an `agents` block
    (`default` / `workflows.<name>.default` / `workflows.<name>.phases.<phase>`,
    each `{ provider?, model? }`).
  - `@generacy-ai/generacy`: mirrors the `agents` block in the CLI-facing config
    schema and `examples/config-*.yaml`, and wires the previously-unconsumed
    `defaults.agent` as the repo-level provider default.
  - `@generacy-ai/orchestrator`: `WorkerConfigSchema` carries the merged `agents`
    block; the repo-override merge and cluster-default env plumbing
    (`WORKER_AGENT_PROVIDER` / `WORKER_AGENT_MODEL`) are extended. New
    `resolveAgentForPhase(config, workflowName, phase)` implements precedence
    (`phases.<phase>` > `workflows.<name>.default` > `agents.default` > repo
    `defaults.agent` > cluster default > built-in `claude-code`), resolving
    provider and model independently. `{ provider, model }` is threaded through
    `CliSpawnOptions` → intent → `LaunchRequest`; provider-aware resume drops the
    session when the next phase resolves to a different provider, and an unknown
    provider fails the phase with a clear message (no silent Claude fallback).
  - `@generacy-ai/generacy-plugin-claude-code`: `ClaudeCodeLaunchPlugin` pushes
    `--model` on `phase`/`pr-feedback` intents when set, mirroring the existing
    conversation-turn path. No-config argv output is unchanged.

- 0b3d72c: Cockpit dynamic scope — live task-list membership, `scope add` verb, single-issue queue, and non-epic tracking issues as scope (#935).

  Reframes "scope" as any task-list-bearing issue, so both mid-epic ad-hoc work
  and epic-less stabilization runs drive the same file→process→merge loop.

  - `@generacy-ai/cockpit`: `resolveEpic` and the resolver accept a plain
    task-list-bearing tracking issue as the scope ref (no epic marker required).
    The per-poll re-resolution is pinned as a contract: a ref appended to the
    scope issue's task list mid-subscription joins the monitored set within one
    poll cycle and emits an observable first-sight `issue-transition` event
    (rather than a silent snapshot join); removing a ref stops monitoring and
    emits nothing retroactive. Registry isolation (distinct scope refs → distinct
    event buses, no cross-delivery) is made load-bearing with a test.
  - `@generacy-ai/generacy`: adds `cockpit scope add <scope-ref> <issue-ref>`
    (CLI verb + `cockpit_scope_add` MCP tool, with a matching `cockpit_scope_remove`)
    — a concurrency-safe task-list append (re-read + append + verify) that keeps
    body-format knowledge engine-side and returns a typed result. `cockpit queue`
    gains an issue-level form (`--issue <issue-ref>` / MCP param) that assigns the
    cluster account and applies the `process:<workflow>` label for a single issue
    with no phase membership required.

### Patch Changes

- Updated dependencies [5488c4c]
- Updated dependencies [92ca0b4]
- Updated dependencies [0b3d72c]
- Updated dependencies [23befe1]
  - @generacy-ai/orchestrator@0.8.0
  - @generacy-ai/orchestrator-types@0.2.0
  - @generacy-ai/config@0.4.0
  - @generacy-ai/cockpit@0.4.0

## 0.4.0

### Minor Changes

- 4af02da: Add `generacy cockpit watch` and `generacy cockpit status` verbs (#787).

  `watch` polls the epic's issues/PRs and emits structured cockpit events on state
  transitions; `status` renders a grouped, colorized table of the epic's current
  phase/state. Backed by shared scoping, pagination, issue-classification, and
  `gh` wrapper helpers in `@generacy-ai/cockpit`.

- Add `generacy cockpit state`, `cockpit advance`, and `cockpit clarify-context` verbs (#788).

  `state` classifies one issue and prints its curated cockpit tier; `advance`
  manually flips a waiting gate (waiting-for → completed); `clarify-context`
  gathers JSON context for the open clarification request. Also export
  `nodeChildProcessRunner` (and its `CommandRunnerOptions`/`CommandResult` types)
  from `@generacy-ai/cockpit` so CLI verbs reuse the foundation's default
  `CommandRunner` instead of importing `node:child_process` directly.

- Add `generacy cockpit merge` and `cockpit review-context` verbs (#789).

  `merge` resolves an issue to its PR and squash-merges once the required checks
  are green and the `completed:validate` gate is present; `review-context` gathers
  JSON context (PR detail + diff + failing checks) for a review. The foundation
  `@generacy-ai/cockpit` gh wrapper gains `resolveIssueToPRRef`,
  `getPullRequestDetail`, `mergePullRequest`, and `getRequiredCheckNames` (plus the
  `PullRequestRef`, `PullRequestDetail`, `MergeResult`, and `RequiredChecksResult`
  types). The richer PR-resolution verbs use distinct method names so they coexist
  with the watcher's lightweight `resolveIssueToPR`/`getPullRequest`.

- Add the `generacy cockpit manifest <init|sync>` verb (#790).

  `manifest init` parses the epic issue body into the per-epic manifest at
  `.generacy/epics/<slug>.yaml` (deriving the slug, extracting the plan, and
  laying out the phase entries); `manifest sync` reconciles an existing manifest
  against the epic body by diffing phases and applying the resulting change set.
  Both subverbs share testing seams (`runner` / `gh` / `stdout` / `stderr` /
  `cwd`) and surface error paths through `CockpitExit`.

- b2ac48d: Add the `generacy cockpit queue <phase>` verb (#791).

  `queue` resolves a phase (by tier or name) across the epic manifests in
  `.generacy/epics/*.yaml`, groups the phase's issues to a single target repo,
  classifies each issue's eligibility, and — confirm-gated — assigns every
  eligible issue to the cluster account and applies its derived
  `process:speckit-feature` / `process:speckit-bugfix` workflow label. Ineligible
  issues (closed, cross-repo, no phase, not found) are reported as skips in the
  preview.

- ae01213: Delete the dead cockpit orchestrator/journal subsystems (#805, S1).

  Removes the orchestrator API client (`packages/cockpit/src/orchestrator/**` —
  client, http, stub) and its exports (`createOrchestratorClient`, `OrchestratorClient`,
  health/jobs/workers types), journal liveness (`journal.ts`, `readJournalLiveness`,
  `StuckReason`, `JournalLivenessResult`), and the confirmed-dead `appendChildIssue`
  export from `manifest/io.ts`. Drops `stuck`/`recovered` from the watch event model
  and `CockpitEventSchema` (fixing the producer/schema drift), and removes
  `orchestrator.*` and `stuckThresholdMinutes` from the config schema.

  On the CLI side (`@generacy-ai/generacy`), `generacy cockpit status` loses the
  orchestrator footer line and `generacy cockpit watch` loses the orchestrator
  counts line, along with the now-unused orchestrator token/warn/footer helpers.

- c909706: Single-source epic discovery from the epic issue body (#806).

  Replaces the two-tier manifest + label-search discovery with one mechanism: a
  resolver in `@generacy-ai/cockpit` (`resolveEpic`) that parses the epic issue
  body — `owner/repo#N` task-list refs (`- [ ]` / `- [x]`) grouped under
  `### <phase>` headings, plus markdown-linked and plain-URL variants — and fails
  loud with the expected format when nothing parses. Refs are re-resolved every
  poll tick so children added mid-epic join automatically.

  On the CLI side (`@generacy-ai/generacy`), `generacy cockpit watch`/`status`
  scope by `--epic` only (the `--repos` flag is dropped; the repo set derives from
  the resolved refs), and `generacy cockpit queue <epic-ref> <phase>` reads its
  membership from the matching phase heading (`--label` overrides the default
  `process:speckit-feature`). Removes the manifest read path and label-search
  fallback (`resolveEpicIssues`), the `manifest init`/`sync` verbs and
  `manifest/**` subcommand files, `repos` from the cockpit config schema, and the
  `MONITORED_REPOS` coupling.

  Because the cockpit no longer configures a monitored-repo list, the
  `cockpit advance` / `state` / `clarify-context` commands no longer accept a
  bare issue number (it was resolved against the configured repo); pass a
  repo-qualified `<owner>/<repo>#<n>` ref or a full issue/PR URL instead.

- 8e08521: Collapse the cockpit CLI surface to the rev 3 catalog (#807, S3). Merges the
  `state`, `clarify-context`, and `review-context` verbs into a single
  `generacy cockpit context <issue>` verb that classifies the issue's current gate
  and emits the bundle that gate needs (clarification comment + spec/plan + code
  refs for clarification; PR metadata + diff + checks for
  implementation-review/merge preflight; artifact paths for spec/plan/tasks
  review). Folds the CLI-local `gh-ext.ts` (`CockpitGh`) into the engine's single
  `@generacy-ai/cockpit` gh wrapper and collapses the three ref/scope resolvers
  (`shared/scoping.ts`, `shared/resolve-context.ts`, `issue-ref.ts`) into one
  module. `advance` and `merge` behavior and the exit-code convention
  (0 success / 1 gh-IO / 2 usage / 3 gate refusal) are unchanged.
- 1296043: Wire the `@generacy-ai/claude-plugin-cockpit` commands into Claude Code during
  `generacy setup build` (#816). The setup build now resolves the cockpit
  commands directory using the same 4-tier lookup as speckit (local workspace →
  shared packages volume → npm global) and copies its `*.md` command files into
  `~/.claude/commands/cockpit/`, so the `/cockpit:*` commands are available
  alongside `/speckit:*`. When the plugin package is not installed, the build logs
  a warning listing the paths checked instead of failing.
- 2fb1529: Fix the cockpit CLI argument-contract drift found during the v1 integration
  smoke test (#822). `cockpit status` and `cockpit watch` now take a positional
  `<epic-ref>` argument matching `cockpit queue`, replacing the required
  `--epic <ownerRepoIssue>` flag (pre-1.0, no compat shim). All three verbs route
  their ref through `resolveIssueContext` first, so a bare issue number
  (`cockpit status 1`) now resolves its `owner/repo` from the cwd git origin — the
  natural `/cockpit:status <ref>` plugin invocation — alongside the existing
  `owner/repo#N` and full-URL forms. Invalid refs fail loud (exit 2) with a
  message enumerating every accepted form.
- de0a6bd: Replace `CLUSTER_ACTING_LOGIN` self-recognition with GraphQL `viewerDidAuthor` on the pr-feedback surface.

  The pr-feedback trust predicate now recognizes cluster-authored comments via
  GitHub GraphQL's `viewerDidAuthor` primitive instead of comparing normalized
  author logins to a provisioned `CLUSTER_ACTING_LOGIN` value. `getPRReviewThreads()`
  threads the field onto every `Comment` returned; decision 1.5 in
  `isTrustedCommentAuthor()` fires on `comment.viewerDidAuthor === true`. All
  `resolveActingIdentity()` / `normalizeLogin()`-based cluster-identity plumbing
  (orchestrator + scaffolders) is removed.

  **Breaking change (FR-004):** the `TrustReason` union entry `'cluster-identity'`
  is renamed to `'self-authored'` on the pr-feedback surface. Hard rename with
  no dual-emit; the string was two days old and preview-channel-only.

  **Operator note (FR-005):** `CLUSTER_ACTING_LOGIN` is unused and safe to remove
  from existing `.env` and `docker-compose.yml`. No auto-cleanup, no startup
  compat log — a redeploy of the orchestrator image is the only action required
  to gain the fix.

- eb1b9a2: Emit synthetic `phase-complete` / `epic-complete` events from `cockpit watch` (#885).

  `cockpit watch` now derives two NDJSON events from the snapshot diff it already
  computes: `phase-complete` fires once each time the last open issue in a phase
  transitions to closed (state-dominates-labels per #873; `not_planned` counts as
  done, and a reopen→regress→re-complete fires it again), and `epic-complete` fires
  when every phase is complete. `(no phase)` issues are excluded from
  `phase-complete` but counted toward `epic-complete`. A startup sweep emits
  already-complete phases with `initial: true`. The new `--exit-on-epic-complete`
  flag makes watch emit `epic-complete` and exit 0 — the termination edge auto mode
  needs (default behavior unchanged). The event contract is documented in the
  package README.

- 3af070c: Add the `generacy cockpit resume <issue-ref>` verb to re-arm a failed phase (#891).

  This is the engine-owned re-arm primitive the auto-mode escalation gate's
  "Requeue" action needs — without it, every `agent:error` / `failed:*` escalation
  degraded to Skip and a run with any failed issue could never reach
  `epic-complete`. `resume` performs label surgery per the protocol: it clears
  `agent:error`, `failed:<phase>`, and any stray `phase:<phase>`, then restores the
  `waiting-for:<preceding-gate>` + `completed:<preceding-gate>` + `agent:paused`
  triple of a naturally-paused-then-completed gate (the gate that _precedes_
  `<phase>` in the workflow definition), preserving prior `completed:<earlier-phase>`
  labels so the resolver restarts at `<phase>` rather than from specify. It routes
  through the unified `resolveIssueContext` grammar (bare number or full URL), is
  idempotent (clear no-op when the issue isn't failed), and exits non-zero with
  evidence when the state can't be re-armed (no preceding gate, unknown phase
  suffix, conflicting labels).

  `@generacy-ai/orchestrator` now exports its phase-resolution surface
  (`PhaseResolver`, `GATE_MAPPING`, `WORKFLOW_GATE_MAPPING`, `PHASE_SEQUENCE`,
  `WORKFLOW_PHASE_SEQUENCES`, `getPhaseSequence`, `WorkflowPhase`) so the verb can
  compute the preceding gate from the active workflow definition.

- bdbee42: Add a `generacy cockpit merge --pr <number>` escape hatch for merging a PR by
  explicit number when issue→PR resolution can't be trusted (#913). The `<ref>`
  issue still supplies `completed:validate` authorization, but the operator names
  the PR directly and the command verifies linkage from the PR side before
  merging.

  - `@generacy-ai/cockpit`: new `GhWrapper.getPullRequestGraphqlDetail(repo, pr)`
    that fetches PR `state`/`headRefName`/`isDraft`/`mergeStateStatus` and
    `closingIssuesReferences` via `gh api graphql`, plus the exported
    `PullRequestGraphqlDetail` type. Tier-1 issue→PR resolution now tolerates the
    gh 2.96.0 minimal `closedByPullRequestsReferences` shape (FR-004) so a gh
    upgrade no longer breaks the parse.
  - `@generacy-ai/generacy`: `merge` grows the `--pr` flag (`parsePrFlag`,
    positive-integer validated). The `--pr` path refuses on missing/mismatched
    closing-issue linkage (`pr-flag-linkage-refused`, sub-kinds `empty-refs` /
    `mismatch`) and on a closed-unmerged PR (`pr-flag-closed-unmerged`), emitting
    the structured failing-check JSON with exit code 3 (usage errors exit 2). The
    sanctioned resolver path keeps its existing exit-0/1 behavior; it never merges
    on red.

- 23e9612: Add a `generacy cockpit mcp` server that exposes the cockpit verbs as MCP tools
  (#917). The new stdio MCP server registers `cockpit_advance`, `cockpit_context`,
  `cockpit_merge`, `cockpit_queue`, `cockpit_resume`, `cockpit_status`, and
  `cockpit_await_events`, mirroring the CLI surface so an agent can drive an epic
  over MCP with the same ref-input parsing, schemas, and exit semantics. It ships
  an event-bus (with a per-process registry) backing `cockpit_await_events` for
  streaming state transitions, keeps stdout clean for the JSON-RPC transport, and
  refuses to start under a worker cluster role.

  Also teaches the cluster scaffolder to emit `GENERACY_CLUSTER_ROLE`
  (`orchestrator` / `worker`) into the scaffolded docker-compose so the role the
  MCP server checks is present on freshly scaffolded clusters.

- 368f133: Detect PR-number input to `cockpit merge` and make the MCP merge tool
  symmetric with the CLI verb (#928).

  - `@generacy-ai/cockpit`: `PullRequestRefResolution` gains a `{ kind:
'pr-number' }` arm, returned when the caller's `<issue>` argument is itself a
    PR node. Tier-1 resolution now runs a `__typename` classification query only
    when `gh issue view` fails with a "not an Issue"-shaped error, so the common
    input-is-an-issue path pays no extra round-trip. Only tier-1 classifies —
    tiers 2/3 never invent a `pr-number` signal.
  - `@generacy-ai/generacy`: `cockpit merge <issue>` now emits a typed exit-2
    refusal with guidance when the ref is a PR (closes #906 on the CLI), and
    `RunMergeResult` carries the operated-on `prNumber`. The MCP `cockpit_merge`
    tool takes an `issue` ref (renamed from the old inverted `pr` field, with a
    redirection message when a non-numeric `pr` key is seen) plus an optional
    `pr: <number>` escape hatch mirroring the CLI's `--pr` — resolution is
    skipped but every safety precondition (linkage, `completed:validate`, checks
    green) still holds. The `pr-number` refusal maps to the envelope
    `class: 'wrong-kind'`.

### Patch Changes

- 3823a1d: Render phase grouping in `cockpit status` (#828).

  `cockpit status <epic-ref>` previously iterated the flat deduped ref set and
  emitted every child under a single `epic owner/repo#N` header, discarding the
  phase structure that `resolveEpic` already returns. Rows are now grouped under
  their epic-body `### <phase>` headings (a `— P1 — Foundation —` separator row per
  phase), matching the command catalog and mirroring the queue-round mental model
  used when driving an epic. Phase membership is included in each `--json` envelope
  row, a child appearing under multiple phases renders once per phase, and any ref
  under no phase falls into an implicit trailing `— (no phase) —` group.

- 4bb30e1: Stop cockpit `queue`/`advance` from 403ing on App-credentialed clusters (#830).

  `cockpit queue` and `cockpit advance` resolved the GitHub identity via `gh api user`,
  which always 403s ("Resource not accessible by integration") on clusters using a
  GitHub App installation token — App tokens have no user identity. Both commands now
  route through a shared `resolveCockpitIdentity` chain that mirrors the orchestrator's
  `identity.ts` precedence: `--assignee` flag / `cockpit.assignee` config →
  `CLUSTER_GITHUB_USERNAME` / `GH_USERNAME` env → `gh api user`, with a loud error
  naming all four knobs when every tier misses. `queue` requires an identity (assignee
  is load-bearing); `advance` treats the actor as cosmetic comment attribution and
  degrades to omitting the actor line rather than failing the gate advance. Adds the
  `cockpit.assignee` config field to the cockpit config schema.

- 82e9ec9: Keep `generacy cockpit watch` alive across poll intervals (#836).

  The watch loop's `sleep()` unref'd its inter-poll timer, so once the first poll's
  async I/O settled and the loop awaited the 30s sleep, nothing referenced kept the Node
  event loop alive — the process drained and exited 0 mid-sleep, never surviving even one
  interval and never emitting a transition line. The `timer.unref?.()` is removed: the
  abort listener already guarantees prompt loop exit on SIGINT/SIGTERM/external abort, so
  nothing hangs at shutdown. An embedder that needs an unref'd timer must gate it behind an
  explicit `WatchDeps` flag the CLI never sets. A subprocess regression test spawns the real
  CLI and asserts the watcher is still alive after more than one interval.

- 1e3e773: Emit initial actionable-state lines on `generacy cockpit watch` startup (#839).

  The watch loop's first poll was a silent baseline — it recorded the current
  snapshot and emitted nothing, so any issue already sitting in an actionable state
  (`waiting-for:*`, `completed:validate`, `failed:*`, `needs:intervention`,
  `agent:error`, or a PR with failing checks) at the moment the watch started was
  never surfaced. A developer running the documented queue → watch order would start
  a watcher that stayed silent about every gate already waiting on them. The first
  poll now runs a startup sweep that emits one NDJSON line per actionable snapshot,
  each marked `initial: true`; non-actionable snapshots stay silent at baseline, and
  polls 2..N keep the existing baseline-on-absent-key behavior. Actionability is
  computed from raw `Snapshot.labels[]` rather than the classifier's tier-collapsed
  `state`, so an issue carrying both a `completed:*` and a `waiting-for:*` label is
  still surfaced. `initial` lines need no consumer-side dedupe — the plugin is
  stateless per line — so re-surfacing pending items on a watch restart is by design.

- 1832dbf: Add a `stage-complete` classifier tier so mid-pipeline `completed:*` labels no longer read as terminal (#841).

  The classifier previously mapped every `completed:*` label to the `terminal`
  state, so an issue that had finished an interim phase (e.g. `completed:plan`) but
  was still mid-workflow was ranked terminal and could silently outrank a live
  `waiting-for:*` label under tier precedence. A new `stage-complete` tier fixes
  this: only an explicit `TERMINAL_COMPLETED_LABELS` set (`completed:validate`,
  `completed:epic-approval`, `completed:children-complete`) still maps to `terminal`;
  every other `completed:*` now maps to `stage-complete`, which ranks below
  `waiting`/`error` so an actionable label always wins. Promotion of a new label to
  terminal now requires editing that explicit set, making silent demotion of
  `waiting-for:*` impossible. Within the tier, `STAGE_COMPLETE_PIPELINE_ORDER`
  gives latest-phase-wins tie-breaking for co-occurring demoted labels. The
  `generacy cockpit status` renderer gains a dim color for the new state.

- 96cf908: Fix `cockpit advance`/`context` rejecting bare issue numbers with stale error copy (#850).

  `cockpit advance <ref>` and `cockpit context <ref>` called `parseIssueRef`
  directly instead of the shared `resolveIssueContext` wrapper, so they violated
  the unified issue-ref grammar: bare numbers were rejected and the rejection
  message pointed at the removed `cockpit.repos` config. Both verbs now route
  through `resolveIssueContext`; the bare-number gate moves out of `parseIssueRef`
  (narrowed to a strict qualified-forms-only parser, marked `@internal`) into
  `resolveIssueContext`, and the error copy no longer references `cockpit.repos`.
  A new ESLint `no-restricted-imports` rule blocks direct `parseIssueRef` imports
  from cockpit command files, pointing callers at `resolveIssueContext`.

- 9143b62: Fix `cockpit merge` checking `completed:validate` on the PR instead of the issue (#853).

  Workflow protocol labels (`waiting-for:*`, `completed:*`) live on the issue,
  not the PR, so `cockpit merge` could never observe `completed:validate` and
  merge always failed. `runMerge` now reads the label from the issue's
  `IssueStateResult.labels`. The gh wrapper's issue-state query additionally
  surfaces `stateReason` (added to `IssueStateResult` and the `gh issue view`
  `--json` field set) so merge can reason about how an issue was closed.

- c65ec3c: Fix `gh pr checks` requesting nonexistent JSON fields, hard-failing merge and silently blanking every checks surface (#855).

  The gh wrapper's `getPullRequestCheckRuns` requested `--json name,state,conclusion,detailsUrl`, but `conclusion` and `detailsUrl` have never existed on `gh pr checks` (it exposes `bucket`/`link`, not the `gh run` REST vocabulary). gh validates the field list client-side before any network call, so the method failed on every invocation — hard-failing `cockpit merge` and silently degrading `status`/`watch`/`context` checks rollups to blank. The field list is now `name,state,bucket,link`, `CheckRunSummary` drops the unused `conclusion` field (threaded through `review-context-json`), the swallowed wrapper error now emits a `warn` log, and the `resolveIssueToPr` query drops its unused `timelineItems` selection. A CI-tier drift test runs the real pinned gh binary against every `--json` field list the wrapper uses to catch this class of gh-interface drift that mocked fixtures cannot.

- 591059b: Fix `cockpit merge` conflating "no checks reported" with a check failure, which
  prevented CI-less repos from ever merging.

  `gh pr checks` exits non-zero for both "checks failed" and "no checks exist", so
  the gh wrapper's fail-on-nonzero handling rejected repos with no CI configured.
  Now `getPullRequestCheckRuns` recognizes gh's no-checks case (exit 1 + stderr
  matching `no checks reported`) and returns an empty check-run list instead of
  throwing; all other non-zero exits still throw. The merge decision evaluates the
  empty list against the required-checks set: no required checks + none reported is
  vacuously green and proceeds to squash (emitting an explicit note so the
  condition is never silent), while a non-empty required set with contexts absent
  is treated as red, naming the missing required contexts. status/watch rollups
  render an empty list as the existing `none` value.

- 5cdc0bb: `cockpit merge` now deletes the head branch after a successful squash-merge, so
  stale speckit branches (one per child issue) no longer accumulate on an epic.

  The deletion is handled gracefully and never fails the verb: a branch already
  gone (repo-level auto-delete enabled) and cross-fork PRs where the head ref
  can't be deleted are both logged as info and skipped. The merge result line
  reports the outcome ("merged and branch deleted") so the deletion is visible.
  Retroactive cleanup of existing stale branches and flipping the repo-level
  auto-delete setting remain out of scope.

- cf03bb9: Stop cockpit watch/status classifying closed issues as actionable merge candidates (#873).

  The watch/status classifier was label-only: a `completed:validate` label meant terminal/merge-candidate with no check of the issue's open/closed state. Closed issues keep their label residue forever, so every closed-and-merged child kept rendering as an actionable merge candidate on every fresh watch — an operator copying the suggested `/cockpit:merge` would run a merge against an already-merged PR. An issue's `state: closed` now dominates any label-derived actionability tier: closed children render as done in their phase group (no suggestion), the watch startup sweep emits nothing actionable for them, and a live open→closed transition yields exactly one terminal "done" line with no suggested command.

- a951c1f: Provision the cluster's acting identity so the #869 cluster-identity trust rule actually fires (#874).

  The #869 trust machinery shipped correctly but was inert: it compared PR-feedback comment authors against a cluster identity that was never provisioned. On a scaffolded cluster with App credentials, `resolveClusterIdentity()` returns nothing (`gh api user` 403s on App installation tokens), so the trust predicate ran its degraded mode permanently and every first-party comment authored by the App bot was classified untrusted. This introduces a distinct **acting login** (the App bot account that authors the cluster's own comments) separate from the assignee-identity chain (whose issues the cluster works), normalizes the `[bot]` suffix so REST-form (`generacy-ai[bot]`) and GraphQL-form (`generacy-ai`) author logins compare equal, has both the local scaffolder and cloud-deploy write it, and makes the degraded mode observable — `clusterIdentity` is included in every `untrustedCommentSkips` warn and a single identity-resolution-failure error is emitted per process start when resolution fails.

- 0d15fa9: Make the shared issue→PR resolver authoritative and loud, so `merge` never targets a draft sibling or a coincidentally-mentioned PR (#904).

  Surfaced by the cockpit v1.5 auto-mode smoke test: `cockpit merge` resolved an
  issue to a **draft sibling PR** (via a `pr-body` mention scan across P3 bodies
  that cross-reference sibling issues), then failed downstream with a nameless
  `gh pr merge failed: still a draft`.

  `@generacy-ai/cockpit` replaces the old `resolveIssueToPR` shape with
  `resolveIssueToPRRef`, returning a discriminated `PullRequestRefResolution`
  (`resolved` | `ambiguous` | `pr-is-draft` | `unresolved`) and exporting the new
  `PullRequestRefResolution`, `LinkMethod`, and `PrCandidate` types. Resolution is
  deterministic precedence — `closing-refs` (GitHub's authoritative Development
  link) → `branch-name` (`NNN-*`) → `pr-body` mention scan — with drafts excluded
  from every tier and >1 surviving non-draft candidate yielding `ambiguous` rather
  than a guess. The invariants are codified in the type doc (I-1…I-5). Because the
  fix lives in the shared resolver, `PrFeedbackMonitorService` inherits the same
  guarantees and can no longer attach feedback to the wrong sibling PR.

  The `@generacy-ai/generacy` `merge`, `queue`, and `context` verbs consume the new
  result and now always print/emit `resolved PR #N via <linkMethod>` (or the
  ambiguous/draft candidate list) on both success and failure paths — an operator
  never has to reverse-engineer the target from a second run. Merge exits non-zero
  without touching GitHub on any ambiguous or draft-only outcome.

- 5d44675: Harden the `cockpit mcp` event-bus against server restarts and between-call
  teardown (#924).

  - Cursor tokens now embed a per-process nonce and a per-bus nonce. A cursor
    minted by a previous server instance (restart) or an evicted bus classifies
    as `discarded` and silently resets to head (`resetFrom: "discarded"`) instead
    of being misread as `never-issued`; on any reset the tool issues a fresh
    nonce-carrying cursor rather than echoing the stale token.
  - The bus registry decouples bus lifetime from call lifetime: `release()` at
    refcount 0 pauses the poller and arms an idle-TTL timer instead of tearing
    the bus down, and the next `acquire()` resumes it and runs a catch-up poll so
    events between calls aren't lost. A soft cap evicts the least-recently-active
    bus on overflow. Tunable via `COCKPIT_MCP_BUS_IDLE_TTL_MS` (default 600000)
    and `COCKPIT_MCP_BUS_MAX` (default 100).

- ffd6bb1: Fix `resolveEpicIssues` dropping cross-repo epic children (#801).

  `resolveEpicIssues` now returns repo-qualified child refs (`{ repo, number }[]`)
  instead of a bare `number[]`, preserving each child's repo — including cross-repo
  entries declared in the manifest (`phases[].issues` / `phases[].repos` as
  `owner/repo#n`). `cockpit status` and `cockpit watch` fetch and classify each
  child in its own repo, and the label-graph fallback searches the configured
  `cockpit.repos` for `epic-parent` references rather than only the epic's own repo.
  This makes `status`/`watch --epic` work for cross-repo epics (e.g. a
  `tetrad-development` epic whose children live in `generacy` and `agency`).

- 2c31a13: Fix `cockpit advance` stranding every issue it advances (#845).

  `advance` previously added `completed:<gate>` and then removed
  `waiting-for:<gate>`. But the orchestrator's poll-path resume detection requires
  the label _pair_: a `completed:*` label whose matching `waiting-for:*` is absent
  is treated as inconsistent and produces no resume event, so poll-only clusters
  (fresh local deploys without webhook delivery) never resume advanced issues —
  they sit at `{completed:<gate>, agent:in-progress, agent:paused}` indefinitely.

  `advance` now posts the manual-advance marker and adds `completed:<gate>` only;
  it no longer removes `waiting-for:<gate>`. Clearing `waiting-for:*`,
  `completed:*`, and `agent:paused` on resume is owned by the worker, which already
  does it. The idempotence and gate-mismatch checks are unchanged, and the
  manual-advance comment wording is updated to reflect that `waiting-for:<gate>` is
  left in place for the worker to clear on resume.

- c0753bb: Fix feature branches never syncing with their base, so validate ran on stale trees and conflicts surfaced only at merge (#864).

  Nothing in the pipeline merged the base branch into a feature branch — not at
  implement start, not before validate — so staleness and conflicts surfaced only
  at merge time, after review and validate had already passed against a tree that
  would not exist post-merge (vacuous green). The worker now performs a base-merge
  of `origin/<base>` into the workspace (committed for implement, ephemeral for
  pre-validate/validate) so validation tests the real post-merge tree; merge
  conflicts fail loud with a merge-conflict evidence block and gate label listing
  the conflicted paths. `cockpit queue` additionally warns when an implement
  phase's plan.md declares a dependency on an issue whose PR is not yet merged.

- 30c5368: Add a uniform `type` discriminator to every `cockpit watch` NDJSON line (#887).

  The stream interleaved two disjoint schemas — per-issue transitions (keyed on
  `event`, no `type`) and #885's synthetic aggregates (`type: 'phase-complete' |
'epic-complete'`, no `event`) — so any consumer keying on a field present in only
  one shape silently dropped the other (a `grep '"type"'` reader dropped 16 of 17
  lines during the auto-mode smoke test). Per-issue lines now carry
  `"type":"issue-transition"` in addition to all pre-existing fields (`event`
  untouched), the aggregates keep their `type` values, and `CockpitEventSchema`
  becomes a single `z.discriminatedUnion('type', …)`. The change is additive and
  backward-compatible; the full stream grammar is documented in one table in the
  package README.

- Updated dependencies [19e6344]
- Updated dependencies [4af02da]
- Updated dependencies
- Updated dependencies
- Updated dependencies [ae01213]
- Updated dependencies [c909706]
- Updated dependencies [8e08521]
- Updated dependencies [bfe4c87]
- Updated dependencies [b3bad08]
- Updated dependencies [b36c339]
- Updated dependencies [4bb30e1]
- Updated dependencies [1d6c1b3]
- Updated dependencies [1832dbf]
- Updated dependencies [8b5e483]
- Updated dependencies [f18ea20]
- Updated dependencies [9143b62]
- Updated dependencies [c65ec3c]
- Updated dependencies [591059b]
- Updated dependencies [5cdc0bb]
- Updated dependencies [b1fb790]
- Updated dependencies [cf03bb9]
- Updated dependencies [a951c1f]
- Updated dependencies [de0a6bd]
- Updated dependencies [3af070c]
- Updated dependencies [f5b162a]
- Updated dependencies [186a92a]
- Updated dependencies [0d15fa9]
- Updated dependencies [0ceafb2]
- Updated dependencies [4f817e0]
- Updated dependencies [a179720]
- Updated dependencies [bdbee42]
- Updated dependencies [c39e1fa]
- Updated dependencies [daec0ee]
- Updated dependencies [3d718e5]
- Updated dependencies [d27b61e]
- Updated dependencies [368f133]
- Updated dependencies [ff9da3a]
- Updated dependencies [e829db2]
- Updated dependencies [ffd6bb1]
- Updated dependencies [a7e4333]
- Updated dependencies [2d3b73f]
- Updated dependencies [780b8c8]
- Updated dependencies [121e84b]
- Updated dependencies [9d03505]
- Updated dependencies [c0753bb]
- Updated dependencies [6a817e1]
- Updated dependencies [33c9f11]
- Updated dependencies [65ce4cf]
- Updated dependencies [af34d75]
- Updated dependencies [242b950]
- Updated dependencies [38afb3a]
- Updated dependencies [747e6bc]
- Updated dependencies [59615ab]
  - @generacy-ai/cockpit@0.3.0
  - @generacy-ai/orchestrator@0.7.0
  - @generacy-ai/workflow-engine@0.3.0
  - @generacy-ai/config@0.3.0

## 0.3.4

### Patch Changes

- Updated dependencies [8d152d0]
  - @generacy-ai/workflow-engine@0.2.1

## 0.3.3

### Patch Changes

- 9e96a17: Share the `git-token-proxy` socket volume between orchestrator and workers in scaffolded clusters.

  cluster-base#61 introduced a git-token proxy: the orchestrator binds
  `/run/generacy-git-token/control.sock` and workers connect to it to mint JIT
  git installation tokens. The shared volume was added to the cluster-base
  devcontainer compose but not to the scaffolder, so generated local/cloud
  clusters left workers with their own empty `/run/generacy-git-token` —
  `CONTROL_SOCKET_UNREACHABLE`, and worker git operations (clone, commit, push)
  fail. Add `git-token-proxy:/run/generacy-git-token` (rw — Unix socket connect
  needs write) to both services and declare the named volume, mirroring the
  canonical cluster-base compose.

## 0.3.2

### Patch Changes

- Updated dependencies [223d320]
  - @generacy-ai/workflow-engine@0.2.0

## 0.3.1

### Patch Changes

- 0a0f1ac: Share the `.claude` directory volume between orchestrator and workers in scaffolded clusters.

  The generated compose mounted only `~/.claude.json` (a file) and no shared
  `/home/node/.claude` directory volume, so workers never inherited the
  orchestrator's Claude auth, speckit slash-commands, or conversation history.
  Every spec-kit phase launched an unauthenticated Claude CLI, exited "Not logged
  in" in <1s, and the phase runner committed an empty phase — producing PRs with
  phase commits but no real artifacts.

  Align the generated compose with the canonical cluster-base layout: add a shared
  `claude-config:/home/node/.claude` volume on both services, stop mounting
  `workspace` on the worker (per-job checkouts are container-local), and mount
  `shared-packages` read-only on the worker. Only the `.claude` directory is
  volume-mounted — never the `.claude.json` file path (preserving the #737 fix).

## 0.3.0

### Minor Changes

- c8bdfa0: Add pre-approved device-code activation for managed cloud clusters.

  The cloud can now bake a single-use, short-TTL RFC 8628 device code into a
  cluster's `.env` (`GENERACY_PRE_APPROVED_DEVICE_CODE`), threaded through the
  launch/deploy/cluster scaffolders via a new optional `preApprovedDeviceCode`
  config field. On first boot, the orchestrator's `activate()` redeems the
  pre-approved code directly — skipping `requestDeviceCode` — and falls back to
  the interactive device-code flow on terminal failure rather than crash-looping.

- 6f74140: feat: per-cluster tunnel name + identity for multi-cluster support (#744)

  Adds cluster/CLI/orchestrator-side support for multiple, user-named clusters
  per project.

  - `deriveTunnelName` is now keyed on the per-cluster UUID (not the projectId),
    so each cluster in a project gets a distinct, ≤20-char, lowercase,
    letter-initial tunnel name. The constraint is documented next to the helper.
  - `generacy launch --name <name>` (and the scaffolder) accept an optional human
    cluster name; when omitted, a default `<sanitized-project>-local-<n>` is
    generated. The name is fixed at creation and persisted into the scaffolded
    cluster identity.
  - The orchestrator cluster identity now carries the cluster UUID and display
    name, surfacing the name in registration so the cloud can show it, while the
    short derived tunnel name stays decoupled from the display name.
  - Deleting/stopping a cluster now unregisters/turns off its dev tunnel so the
    name is freed for reuse.

### Patch Changes

- e429d7f: Fix docker-compose scaffolding for `claudeConfigMode: 'volume'` (deploy/cloud). Previously a named volume was mounted onto the `/home/node/.claude.json` file path, which Docker rejects with "is not a directory". The scaffolder now writes a `claude.json` file next to the compose file and binds it (`./claude.json:/home/node/.claude.json`), chowning it to `1000:1000` (best-effort). `deploy` likewise ensures `claude.json` exists on the remote VM owned by `1000:1000` before `compose up`.

## 0.2.2

### Patch Changes

- 2cc3abc: Catch stable up after #727 (cluster-side `tier-limit-exceeded` handling per
  [generacy-cloud#700](https://github.com/generacy-ai/generacy-cloud/issues/700))
  and #730 (empty-tier formatter fix per #728) shipped without their own
  changesets. The latter should have been caught by the new gate from #729, but
  slipped through because the PR branch predated the gate's merge by minutes and
  was never rebased — the workflow YAML resolved from the PR's HEAD (old/permissive
  version) rather than from develop's HEAD (new/strict version).

  Per-package summary:

  - `@generacy-ai/activation-client` — **minor** (additive public-API surface):
    new `tier-limit-exceeded` variant on `PollResponseSchema` carrying
    `{ cap, requested, tier }`; new exported `formatTierLimitError` function
    shared between the resolver-side gate and the poll-time reject; empty-tier
    formatter rendering fixed.
  - `@generacy-ai/orchestrator` — **patch**: new `TIER_LIMIT_EXCEEDED`
    `ActivationError` code; activation flow throws on the new poll variant
    with the formatted message.
  - `@generacy-ai/generacy` — **patch**: deploy command's activation poll
    branches on the new variant; `worker-count-resolver` refactored to use
    the shared `formatTierLimitError` instead of an inline string (closes
    the wording-drift between resolver-side and poll-time error messages).

- Updated dependencies [2cc3abc]
  - @generacy-ai/activation-client@0.3.0

## 0.2.1

### Patch Changes

- Updated dependencies [e69ed75]
  - @generacy-ai/workflow-engine@0.1.2

## 0.2.0

### Minor Changes

- 007dc5f: Worker-scale architecture: catch `stable` up with `preview` after ~10 feature
  PRs shipped without per-PR changesets. The whole story is around treating
  worker count as host capacity rather than project intent.

  Highlights:

  - `@generacy-ai/control-plane` — Engine API client + worker-scaler refactor
    (no compose-file dependency); merged cluster.yaml / cluster.local.yaml
    read helper; app-config wired to the merged view; `enumerateWorkers`
    and `computeProjectName` exported for orchestrator use (#707, #711, #713).
  - `@generacy-ai/orchestrator` — metadata reports actual running container
    count via Engine API enumeration; Docker container-event subscription
    with reconnect+backoff for sub-10s responsiveness; CWD fix for
    workspace-relative file reads; reads `GENERACY_INITIAL_WORKERS` at boot
    (#715, #717).
  - `@generacy-ai/generacy` (CLI) — `--workers <N>` flag and interactive
    prompt at launch; tier-cap-bounded resolver (`CLI_FALLBACK_TIER_CAP=8`,
    `SUGGESTED_FROM_HOST=2`); no-TTY default with warning; reconcile path
    reads merged config and writes `.env`'s `WORKER_COUNT` ahead of compose
    (#713, #717).
  - `@generacy-ai/activation-client` — device-code poll body carries the
    host-chosen `workers` value so the cloud can set `targetWorkers` at
    activation (#717).
  - `@generacy-ai/config` — new `readMergedClusterConfig` helper providing
    shallow per-top-level-key merge of `cluster.yaml` + `cluster.local.yaml`
    (local wins); the canonical reader used by orchestrator's relay-bridge
    and control-plane's app-config / worker-scaler (#711).
  - `@generacy-ai/cluster-relay` — wire-format rename `workerCount` →
    `workers` to match the cluster.yaml schema flatten (#697 on cloud side).

  Minor across the board because the API surface is additive (new flags,
  new helpers, new fields) but substantial enough that semver-patch would
  undersell the scope.

### Patch Changes

- Updated dependencies [007dc5f]
  - @generacy-ai/activation-client@0.2.0
  - @generacy-ai/config@0.2.0

## 0.1.4

### Patch Changes

- e645ad7: Propagate `repos.primaryBranch` from the cloud LaunchConfig into the scaffolded `.generacy/.env` file. Previously the Zod schema silently stripped the field, so `generacy launch` and `generacy deploy` always wrote a `.env` without `REPO_BRANCH=`. The orchestrator container then fell back to `${REPO_BRANCH:-main}` and `git clone --branch main` aborted for any project whose default branch isn't `main`.

## 0.1.3

### Patch Changes

- Updated dependencies [6779a85]
  - @generacy-ai/activation-client@0.1.1
  - @generacy-ai/config@0.1.1
  - @generacy-ai/orchestrator@0.1.1
  - @generacy-ai/workflow-engine@0.1.1

## 0.1.2

### Patch Changes

- da4825e: Initial `stable` dist-tag release. Publishes current main under the `stable` channel so the orchestrator's `npm install @generacy-ai/<pkg>@stable` resolves.

## 0.1.1

### Patch Changes

- 28428ae: Initial `stable` dist-tag release. Publishes current main under the `stable` channel so the orchestrator's `npm install @generacy-ai/<pkg>@stable` resolves.
