### General description:

We create an application for AI Data Center modeling. The general aim is to build a cloud modeling tool capable of modeling a wide scope of AI scenarios, including NN training, inference, agentic workloads, tool calls, network transfers, user endpoints and other effects.
The current focus is agentic workloads: multiple user sessions from different endpoints loading the cluster, inference services and network. The simulation backend is mostly ready. We heading for a flexible and scalable microservice architecture for the cloud SaaS product.
Now we developing V1 platform version.

### Product scope and v1 decisions

* **Target Users**: AI engineers, researchers, developers, ML architects and data-center engineers who specify models and run experiments.
* **Model = file; workspace = per-user folders.** A model file is owned by one user. Like Google Drive, collaborators see shared files under "shared with me"; a user can fork a shared file into their own workspace as a new owned copy. The application is the gate to edit and launch a model. v1 has one organization and one region.
* **Main tabs/editors**:
  * **Software** - software topology, software configuration and initial deployment parameters (Blocks library is agents, tools, LLM instances, services). Each software block instance carries its own declarative deployment parameters and initial deployment list referencing one or more hardware target blocks (for example `initial_deployment: [{hardware_id, amount, <specific parameters for this software>}]`). A Deployment view/mode may visualize placement on the hardware graph; there is no separate config source.
  * **Hardware** - data-center topology, network, hardware nodes and connections. Blocks library is hardware presets (CPUs, Servers, GPUs).
  * **Workload** - workload-generator blocks describing what happens in the modeled world and when. Blocks library is workload generators.
  * **ML Model Editor** (separate optional editor, not a root in the model file) - edits reusable ML model representations in a workspace-level **ML model registry**: predefined immutable presets available to every user, plus personal versions/edits of those presets. Software blocks reference registry entries by `(ml_model_id, ml_model_version)`.
  * **Results** - post-run post-processor. Runs are listed by date; user opens a run's report/traces, and can select two runs for basic side-by-side metric comparison. Rich visual diff/heatmap/playback is later.
* **Workload model**: workload - what happens in simulation. Source of actions. On canvas this is an explicit graph of workload-generator blocks (possibly with no connections), not a separate client-authored `RunConfig`. Generators are regular catalog blocks with regular parameters: samplers, references to software/ML-registry/hardware endpoints, session/request/tool/subagent parameters, context compaction, seeds, custom Markov chains. v1 permits exactly one workload generator block placed on the canvas; the placed block is the active generator. Multiple/additive generator workloads are deferred. Workload is the last setup stage.
* **Run outputs**:
  * workload traces per workload kind (nested Perfetto-like complete events per session: LLM/TOOL/DECODE/PREFILL/CONVERSATION);
  * software traces only for software explicitly requested to be traced (LLM queue states, TTFT/TBT/E2E, worker states, KV-block usage, batched tokens; tool resource usage and latencies). Each software have pre-defined tracing policy. This policy defines what PIDs and TIDs there are in trace, and this differs from one software to another;
  * hardware node traces controlled by a universal per-node logging policy (off by default, configurable depth down the nested node tree);
  * formatted simulation report with per-software metrics, global topology and simulation time;
  * optional progress events from the backend to the frontend (~200ms cadence).
  Metrics, traces and reports must be cheap to extend without protocol redesign.
* **v1 scale**: 0-10 active users; 1 organization; up to 4 editors per room; ~1000 blocks per canvas (one composite node); unlimited blocks per model via nesting; up to ~3 edits/sec per user; ~100 runs/day; reconnect target <5s. Hosted on a server or locally on a PC for debugging. No billing. Server limits (frame sizes, history, undo, clipboards, etc.) are tuning constants, not product quotas.
* **Collaboration**: an authenticated share link lets collaborators join a model room. In v1 all collaborators have the same editor role; `viewer`/`runner` roles are deferred. Presence includes cursors, nested-system highlight and depth messages on the same tab, and tab highlighting when another collaborator is on a different tab.
* **Durability and retention**: continuous owner-only autosaved draft (not a version); draft retained 7 days then quietly deleted; model deletion moves to the recycle bin, restorable for 1 day; explicit saves create immutable versions with no per-model cap beyond storage; restore creates a new head and reloads the live room. Saved versions use a simple file-manager style list with restore/fork; visual diff is later.
* **Blocks**: v1 catalog is built-in presets only, authored by our developers. Architecture must stay friendly to a future GUI block creator for custom hardware and ML model blocks; custom software/workload blocks are not planned now. ML model presets are immutable built-in entries in the separate ML model registry; user edits/versions are personal copies.
* **Import/export**: `ModelFile` (JSON-like) only; public REST API, Python SDK and CLI are later.
* **Out of scope for v1**: AI assistant, billing, enterprise compliance/SSO, viewer/runner roles, public read-only links, custom block authoring, inbound request chunking/server-side selection references, multi-organization tenancy.
* **Priorities** (5 high to 1 low): real-time multiplayer canvas and nested editable canvases = 5; live simulation playback/heatmap = 4; shareable reports and cost/energy what-if = 2; one-click A/B comparison and AI assistant = 1. Usability goals: easy to understand, easy to specify every dimension, quick reaction, convenience and clarity.


### Runtime topology and service boundaries

The deployable system has four runtime roles plus two build/deployment concerns. Protocols and Platform are not runtime services.

1) **Frontend** (html, css, javascript, vue; static SPA served from a CDN).
The frontend is not a thin renderer. It owns the **Client Projection**: scope-local model state, optimistic operations, rollback with provenance, chunk buffering, viewport culling/LOD, geometry math, advisory validation, and rendering. It sends commands to the Session Service and applies projected events. It never owns authoritative model state.

2) **Session Service** (python).
Owns live collaborative editing rooms. A room is keyed by `model_id` and has one authoritative **Model State** (the full nested graph, up to 100k blocks), a `version`, an `epoch`, an event journal, undo stacks, clipboards, presence, and active run references. It validates commands, applies transactions, runs incremental shape inference, and fans out per-connection event projections. It is the only writer of live Model State.

3) **Simulation Workers / Backend** (python, DES).
Executes a compiled **SimulationSpec**. Workers receive work from the durable run queue, validate and run it, emit progress/warnings, write result artifacts, and return terminal events. Workers do not read live Model State and do not accept client traffic directly.

4) **Control Plane / Model Service** (python or the platform's standard service stack).
Owns authentication, users, per-user workspace folders, model ownership and CRUD/metadata, share links, shared-with-me listing, fork/copy, saved model persistence, artifact storage and ACLs, catalog serving, ML model registry, session ticket issuance, recycle bin, durable run registry, and basic operational security log. v1 is single-organization and single-region; quotas are server tuning constants, not billing tiers. It is the only owner of the HTTP API. It does not edit live Model State.

5) **Protocols** (build-time repository and generated packages, not a runtime service).
Owns JSON Schemas, AsyncAPI channels, OpenAPI documents, generated Python Pydantic models, generated TypeScript types/validators, example fixtures, and conformance fixtures. Platform pins published protocol package versions.

6) **Platform** (deployment/configuration repository).
Owns deployment manifests, service configuration, secrets wiring, migrations, CI/CD, observability stack and shared top-level logic. Prefer a monorepo with workspace tooling, or published protocol packages pinned in lockfiles; git submodules are not recommended for this tightly coupled protocol-first system.

**Three model representations, named explicitly:**

* **Model State** - authoritative in-memory graph in the Session Service.
* **Client Projection** - the frontend's scope-local copy of Model State, including optimistic pending operations.
* **SimulationSpec** - an immutable, versioned compiled snapshot sent to Simulation Workers for one run.

**Session ownership, durability and fencing**

* A live room is owned by exactly one Session Service instance through a lease keyed by `model_id` in the Control Plane store. The lease has a monotonically increasing `lease_generation` (fencing token). The owner renews it with a heartbeat.
* Every checkpoint, journal append and run-registry write is conditional on the owner's `lease_generation`. A stale generation is rejected by the store. The owner checks its fencing token before every commit and before sending any frame.
* **Write-ahead journal before visibility**: a committed version is appended to the durable journal with its `lease_generation` before the response or broadcast is sent. If the append fails, the transaction is not committed, no events are sent, and the client receives `internal_error`. If the owner crashes after the append but before the response, the new owner restores the version and clients recover it by replay/snapshot. There is no acknowledged-but-lost version.
* The owner checkpoints Model State periodically (time/bytes thresholds), on graceful drain, and on explicit save. Checkpoints are separate from the user-visible saved model. Journal entries are retained until a later checkpoint covers them; byte-budget eviction must never remove entries after the latest durable checkpoint. Eviction only removes entries below `min_replay_version` that are already covered by a durable checkpoint.
* On graceful deploy/drain, the owner stops accepting commands, appends pending journal entries, checkpoints, transfers the lease, and sends `server_shutdown {reason, reconnect_after_ms, retry_url}`. On crash or lease expiry, the next owner increments `lease_generation`, restores the latest checkpoint plus journal, assigns a new `epoch`, and clients resync. An old owner that detects a lost/fenced lease stops committing, closes connections with `lease_lost`, and must not broadcast stale events.
* **Run adoption**: the durable run registry stores `run_id`, `model_id`, `session_id`, `epoch`, `snapshot_version`, `state`, `owner_session_instance`, `owner_lease_generation`, `backend_lease`, `results_ref`, and `event_seq` watermark. A new room owner adopts runs by conditionally writing a higher `owner_lease_generation`; the worker accepts attach/ack/cancel only from the highest generation. The old owner's run messages are rejected once fenced.
* **Autosaved draft and recovery TTL**: while a room is dirty, the owner continuously autosaves a model-level draft (throttled, off the session actor). The draft is not a saved version and is visible only to the model owner. When the session TTL expires, the draft is retained for `recovery_ttl` (7 days), then quietly deleted (no email/notification in v1). On the next open, the owner is prompted with the draft timestamp to restore the draft or load the last explicit saved model; collaborators do not see the draft until it is restored. Deleting the model or restoring a saved version deletes the draft. A room with no dirty draft expires without a prompt. Explicit `save_model` creates an immutable saved version; autosave never does.
* The saved model file is the user-visible artifact. It does not store live session `version` or `epoch`; it does store `format_version`, `catalog_version`, per-block-type catalog versions, editor roots, graph data, domains, overrides, references and NameCounter.

**Session Service internal architecture**

The wire protocol is only the boundary. The Session Service is composed of:

* **Connection gateway**: WebSocket transport, auth ticket validation, heartbeat, per-connection `seq`, backpressure, chunk assembly, and presence throttling.
* **Session actor**: one serialized mailbox per live room. Commands for one room are processed in arrival order; different rooms run on different actors/workers. A slow room must not block other rooms.
* **Command pipeline**: schema validation -> existence/structural checks -> no-op detection -> conflict-tier checks -> transaction journal apply -> incremental shape inference -> event generation -> commit -> projection/fan-out.
* **Transaction manager**: a journal of mutations over the live Model State with copy-on-write entity maps. No deep copy of the whole model per batch. Rollback replays the inverse journal; committed history entries are derived from the same journal.
* **Event store / history**: append-only per-version forward and inverse event entries, bounded by count and bytes. It is the source for replay, undo/redo, and projections.
* **Projection/fan-out**: a pure function of a committed journal entry (including materialized derived events and the versioned system-tree snapshot) plus a connection's `{client_id, scope, editor_kind, presence}`. It never reads current Model State, so replay after rename, removal, reparent or `ungroup_subsystem` is deterministic. Replay uses the same projection function.
* **Block plugin registry / SDK**: block type definitions, parameter schemas, port rules, icon/size rules, graph policy, validation and shape-inference functions. The catalog is generated from this registry.
* **Incremental shape-inference engine**: dependency graph, memoization, invalidation, symbolic dimensions, cycle policy per editor.
* **Run manager**: validates cheap structural preconditions, writes durable run records, submits `spec_ref` to the queue, tracks worker events, and exposes run queries.
* **Storage abstraction**: checkpoints, event journal, artifacts and run registry access. No service stores user data on local disk only.
* **Configuration/secrets, metrics, tracing and structured logs**.

**Frontend responsibilities and limits**

The frontend must implement optimistic operations, rollback provenance, dependency tracking for optimistic removals, chunk/snapshot assembly, resync, advisory validation, geometry math and viewport culling/LOD. A 100k-block model is distributed across nested composite nodes; a single canvas is normally around 1000 blocks. The root canvas still needs viewport culling and level-of-detail rendering.

Rule semantics (`visible_when`, `count_rule`, `min/max/step`, fan-in/fan-out, graph policy) are evaluated authoritatively in Python and are advisory in TypeScript. Shared rule evaluation can be generated later; until then a conformance fixture suite must prove Python and TypeScript agree on the supported rule subset. The frontend never silently rejects a rule that the Session Service does not also enforce.

**Scale and memory budgets**

* History, undo stacks, clipboards, replay buffers and active-run snapshots are bounded by bytes as well as counts. Eviction is explicit; undo entries that fall outside the history horizon fail with `history_expired`.
* Shape inference is incremental. An edit invalidates only affected downstream nodes; results are memoized per `(node, input signature)`. Cyclic graphs are allowed only where the editor's graph policy permits them; cyclic inference uses fixed-point iteration with a bounded iteration count and explicit unknown values when it does not converge.
* Transaction application, inference and snapshot serialization run in a per-session actor with a worker pool/process isolation for CPU-heavy work. The asyncio event loop must not run heavy model work inline. Benchmark this before freezing the protocol.
* Inbound frames are size-checked before parsing. Bulk commands are capped by `max_ids_per_command`; inbound request chunking and server-side selection references are deferred from v1. A single canvas is normally ~1000 blocks, which fits these limits; 100k-block models are distributed across nested composite nodes. `frame_too_large` is returned before allocation of oversized payloads.


### Terms and definitions:

1) **Shape (type) inference** - In the ML model editor, the process of tensor shape-type propagation and translation:
   (a) from `IN` ports to `OUT` ports of arbitrary block X;
   (b) from every `OUT` port of block X to the corresponding `IN` port of connected block Y.

   **Example**: If port `out` of `MatMul1` got value (`Tensor[10x10], Float16`) and is connected to some `IN` port of another block, the shape is inherited as is (`Tensor[10x10], Float16`). If `MatMul1` has an input port connected to another output, the `OUT` port value is inherited according to the block's internal shape-type inference rules (`axb * bxc -> axc`).

2) We separate several kinds of frontend-Session Service interaction to balance user experience and architectural complexity:

   * **Pessimistic change** - do nothing until the Session Service confirms.
   * **Optimistic change** - perform the logic (or part), assuming it will comply with Session Service updates.
   * **O-P change** - perform the logic for quick response, but the action can be invalidated by the Session Service later.

3) **Parallel Domain** - a subgraph in an ML model directed graph, a node set that can be executed independently from other model parts. It represents, for example, a single parallel rank. Domains are usually connected with a collective operation or multi-processing primitive (Reduce, Scatter, Gather, Send/Recv, AllReduce, ReduceScatter, AllGather, AllToAll, AllToAllv, etc.). A single domain maps to a single device.

4) **Entity** - any addressable model object: system, block, port, connection, domain. Parameters are addressed by `(block_id, name)`, not by a separate entity ID. Every revision-bearing entity carries `rev = (version, writer_client_id)`.

5) **Model** - the user-visible file artifact with a `model_id`, a name, and three editor root graphs (hardware, software, workload). ML model representations live in a separate workspace-level ML model registry and are referenced by software blocks; the saved model file pins those references. A saved model file carries `format_version`, `catalog_version`, model metadata, graph data, domains, domain overrides, references, pinned ML registry refs and NameCounter, but not live session `version` or `epoch`.

6) **Live session / room** - the collaboration room for one model, owned by one Session Service instance through a lease. A session has a `session_id`, `version`, `epoch`, event journal, undo stacks, clipboards, presence and run references. Multiple connections share one session.

7) **Epoch** - a UUID identifying one live content instance. It changes on `reload_model`, on owner crash/restore, on server restart, or when a session is recreated after TTL. Clients use it to detect that local state belongs to different content and must resync.

8) **Client / User / Connection**:
   * `user_id` (`usr_...`) is an account.
   * `client_id` (`cli_...`) is a stable client instance (a browser tab or app instance) scoped to the session. It is assigned by the Session Service on first `welcome` and reused on reconnect through a `resume_token`. It is the writer identity in `rev`, the owner of undo stacks and clipboards, and the presence identity.
   * `connection_id` (`conn_...`) is one WebSocket transport connection. It changes on reconnect and is used for `seq`, transport diagnostics and per-connection backpressure.
   * Two tabs of the same user are two `client_id`s and conflict with each other like any two clients.

9) **Scope / view** - the system a client is currently viewing. In v1 one connection has exactly one active scope. Multiple simultaneous views use multiple connections; multi-view subscriptions on one connection are deferred.

10) **Run** - one execution of a `SimulationSpec` on Simulation Workers. It has a server-generated `run_id`, `snapshot_version`, durable registry record, state machine, backend lease and artifact reference for results.

11) **Catalog** - the versioned definition of built-in block types (hardware, software, workload generators, ML editor blocks and boundary blocks), parameters, ports, graph policies, validation and inference behavior. `catalog_version` is independent of protocol and model versions and is pinned per model/session.

12) **Logical frame / physical frame** - a logical frame is one request, response, broadcast or snapshot section. If it exceeds the negotiated frame limit it is split into physical chunks sharing one logical frame ID. `seq` counts physical frames; `version` identifies model state.

13) **Model State / Client Projection / SimulationSpec** - authoritative server graph, frontend local copy, compiled run snapshot. These names are used consistently throughout this document.

14) **Applied version** - the highest model version contiguously applied to a client's projection. It advances only when all versions up to that version have been applied or explicitly skipped because they had no visible events for the client's scope. It never advances from `welcome.version` alone.

15) **Session ticket / resume token** - a single-use session-bound auth ticket is obtained from the Control Plane for WebSocket `hello`; a separate `resume_token` is issued in `welcome` to reattach the same `client_id` after reconnect.

16) **Workspace / folder** - per-user folder organization for owned model files. A model file is owned by one user; shared files appear under "shared with me"; another user can fork/copy it into their own workspace as a new owned file. Shared editors edit the same physical file and its global version timeline. v1 has one organization.

17) **Workload generator** - a catalog block on the Workload canvas whose block parameters define generated workload (session count/arrival, requests, steps, tools, subagents, context compaction, endpoint references, seeds, custom Markov chains). v1 places exactly one generator block on the canvas and it is the active generator; the IR compiles it into the `SimulationSpec`.

18) **Draft / saved version** - an autosaved draft is a continuous, owner-only recovery copy of a dirty room; it is not a version and expires quietly after `recovery_ttl` (7 days) or when the model is deleted or a saved version is restored. A saved version is an immutable snapshot created by explicit `save_model`; saved versions have no per-model cap beyond storage.

19) **ML model registry** - a workspace-level catalog of reusable ML model representations, separate from model files. Built-in ML presets are immutable and available to every user; a user can create personal edited versions/copies of presets. The ML Model Editor edits these registry entries. Software blocks reference pinned registry entries by `(ml_model_id, ml_model_version)`, and model files store those pinned references so a run is reproducible.


### Collaboration and versioning

Session Service contains a bounded event journal. Each committed version has forward events, inverse events (redo, if any), materialized derived ancestor events, and the versioned system-tree snapshot needed for projection. Events are reused as deltas for history and undo/redo; internal inverse metadata is not exposed on the wire.

#### Version and epoch

* **`version`** is per live session, starts at 0, and increments by exactly 1 per successful mutating batch with a net effect. It never decreases, never resets within a session, and is never reused.
* **`epoch`** is a UUID per live content instance. It changes on `reload_model`, on owner restore, on server restart, or when a session is recreated. `version` alone is not enough to identify content across these events.
* **Saved models** do not store live `version` or `epoch`. They store `format_version`, `catalog_version`, per-block-type versions and model data. On `reload_model`, the live session continues its version (the reload transaction bumps it), gets a new epoch, and clears history.
* **History horizon**: history is bounded by count and bytes. The Session Service advertises `min_replay_version` and `max_replay_bytes`. A replay older than the horizon or larger than the byte cap returns a snapshot instead.
* **No-op mutations**: a mutating batch whose normalized net effect is empty does not bump the version, does not append history, and does not create an undo entry. It returns `status: "ok"`, `mutated: false`. No-op detection runs after schema/existence checks and before conflict-tier checks, so an idempotent retry is not rejected as a conflict.
* **Empty-scope transactions**: if a committed transaction produces no events visible in a connection's scope, the Session Service still sends that connection a version-advancing frame with `mutated: true`, `events: []`, and the new `version`. This keeps `applied_version` contiguous and prevents false version-gap resyncs. Replay emits an entry for every version in the requested range, including `events: []` entries, so the client can advance contiguously to the replay's current version.
* **Model metadata is not versioned**: HTTP metadata changes (`model_renamed`, permissions, catalog pinning) do not bump `version` and are not replayed. `welcome` includes current model metadata, and every `events_replay` response includes the current `model_meta`; clients replace stale metadata from these fields.

#### Undo/Redo policy

* Per `client_id`, a byte-bounded undo stack of entries. An entry contains `{version, tier, forward_events, inverse_events, touched_entities, structural}`.
* Inverse events are complete: a `blocks_removed` inverse is a full `blocks_added` with the old snapshot and the same IDs. Inverse generation happens at apply time while the old state is available.
* `inverse_events` may contain internal fields (`previous_name`, `previous_value`) that are not part of the wire schema. Wire events never expose them.
* Undo/redo produce a new version whose events are the inverse/forward set. They are projected and broadcast like any other change. Undo/redo are mutating commands but are not undoable themselves, and must be sent as sole commands.
* **Local-delta undo with first-touch priority.** Undo/redo applies only the client's own delta and never rolls back another client's unrelated edits. If a foreign writer changed an overlapping entity/field since the entry's version, first-touch ownership applies: the earliest committed operation on that entity/field owns it; the later overlapping undo/redo fails with `state_conflict` and the client silently reconciles to server state (no confirmation dialog). Non-overlapping entities/fields apply normally. No explicit rebase/merge is performed in v1.
* **Name collisions on restore**: undo restores original IDs and names where possible. If a restored name is already taken, the Session Service assigns the next unique name via NameCounter and emits `block_renamed` for that block.
* **Cross-scope undo**: an undo entry applies globally; each connection receives the projection for its own scope, including derived ancestor events. The initiator may not see events in other scopes. If undo removes the initiator's scope, the initiator receives an ancestor snapshot.
* **Reconnect**: undo/redo stacks belong to the stable `client_id` and survive reconnect while the session lives. They are cleared on `reload_model`, session death, or when the client identity is lost (expired resume token). Redo stack is per client, cleared when that client issues a new mutating command; other clients' mutations do not clear it but redo conflict-checks touched entities.
* If the entry has fallen below `min_replay_version` or its bytes were evicted, fail with `history_expired`.
* Some commands are not undoable: `save_model`, `reload_model`, `run_model`, `cancel_run`, `get_*`, `list_runs`, `enter_system`, `switch_editor`, `resync`, `copy_selection`, `undo`, `redo`.

#### Conflict tiers and preconditions

Keep three tiers in v1, but formalize the touched sets and test them with a reference model. Three tiers plus revisions plus inverse events is a large correctness surface; if a reference model shows unnecessary complexity, the tiers can be collapsed later.

**Mutation pre-checks**: for mutation batches only, `epoch` must match the session epoch, `version - base_version <= max_lag`, and `base_version <= version`. Queries and control commands bypass these checks and handle epoch/version explicitly. A mismatch -> `stale_client`; `base_version > version` -> `protocol_error`.

**Revision granularity**: block geometry/name/structural identity; parameter revision per `(block_id, name)`; port structural membership/occupancy (not derived tensor values); connection endpoints/route; system name/parent/editor membership; domain membership/device override.

**First-touch ownership**: concurrent or overlapping operations on the same entity/field are resolved by server commit order. The first committed operation owns the entity/field; a later operation based on a stale version that would overwrite the same delta fails with `state_conflict`, and the client silently reverts to server state. No confirmation dialogs are shown (Miro-like behavior). Non-overlapping entities/fields still apply normally. This rule applies to transforms, renames, parameter updates, connection changes and undo/redo.

* **Tier 1 - creation/append-only** (`add_block`, `paste_selection` new entities): no foreign-writer check; only target container existence, permission and size limits. New entities never conflict with concurrent edits elsewhere.
* **Tier 2 - structural** (`remove_selection`, `set_block_parameter`, `add_connection`, `create_subsystem`, `ungroup_subsystem`, `move_blocks`, `detect_domains`, `merge_domains`, `split_domain`, `set_domain_device`, `undo`, `redo`): reject with `state_conflict` if any touched entity has `(rev.version > base_version and rev.writer != this client)`. For `undo`/`redo` the reference version is the undo entry's version. The touched set includes dependents the command would remove or rewrite: connections attached to removed blocks/ports, child systems of removed blocks, boundary connections, cross-editor references, and domain overrides affected by structural edits.
* **Tier 3 - first-touch geometry/name** (`transform_blocks`, `rename_block`): no broad structural revision check; overlapping stale edits are resolved by first-touch ownership: the first committed edit wins and bumps the revision; a later stale overlapping edit fails with `state_conflict` and the client silently reverts. Non-overlapping edits apply normally.
* **No-op short-circuit**: if the normalized effect on current state is empty, return `ok`, `mutated: false`, before tier conflict checks. `set_block_parameter` to the current value is a no-op, not a conflict.

#### Client identity and recovery

* `client_id` is stable across reconnect via `resume_token`; `connection_id` is transport-only. Writer identity, undo, clipboard ownership and presence use `client_id`.
* `state_conflict` carries server-side values/revisions in `details.conflicts`. A failed batch rolls back **all** optimistic operations for that request, not only the conflicting ones. The client then silently reconciles conflicting entities inline from `details.conflicts` to server state, with no confirmation dialog. A full resync is requested only when `details.resync_required: true` (for example, the entity was removed or the scope changed).
* `stale_client` (epoch mismatch, lag > `max_lag`, or replay unavailable) triggers resync.
* `protocol_error` is a client/protocol bug. Do not automatically resync in a loop; log, surface the error, and resync only on explicit user action or when `details.resync_required: true`.
* `duplicate_request` means the request was already seen; reconcile with `get_events_since` from `applied_version` rather than a full snapshot.
* `applied_version` is the highest contiguous version applied. If a frame with `mutated: true` has `version > applied_version + 1`, request replay/snapshot. `welcome.version` never advances `applied_version` by itself.
* Reconnect: send `hello` with `{resume_token, epoch, applied_version, scope_id}`. The Session Service returns the same `client_id` if the resume token is valid, or a new `client_id` with a full snapshot. In-flight pending requests are dropped; replay determines whether they were applied.
* **Operation idempotency**: every mutating or lifecycle command carries a client-generated `operation_id` unique per `(client_id, operation_id)`. The Session Service retains the original result/status for the session lifetime (and durably for lifecycle commands where required). A duplicate `operation_id` returns the original result without re-applying. `request_id` is the frame correlation ID; `operation_id` is the semantic dedup key.
* Chunked logical frames and streamed snapshots are buffered/staged until their final chunk/section, then applied atomically.


### Pipelines for every interaction:

#### **1) Block addition.**
<Frontend>
1. User double-clicks a block in the block library, or drags it onto the current canvas.
2. Immediately draw a placeholder block. Placeholder has no server ID; client may generate a `client_token`.
3. Send `add_block` (block type, position, system_id, optional angle/size/client_token), awaiting response.

<Session Service>
1. Validate command, create block in the transaction journal, set frontend parameters (position, size, direction). Create a unique name using NameCounter. Evaluate parameters, visibility, ports, icon and initial port values. Emit `blocks_added` with the full block snapshot and echo `client_token`.

<Frontend>
1. Map placeholder by `request_id`/`command_index`/`client_token`, replace with real block using server IDs and parameters.
2. On failure remove the placeholder and show the error.

No client-generated IDs and no optimistic block creation in v1.

#### **2) Selection removal** (blocks and connections).
<Frontend>
1. Optimistically remove blocks from the GUI and remove attached GUI connections.
2. Send `remove_selection` with entity IDs (connections and blocks), listening for response.

<Session Service>
1. Validate, apply to the journal, run incremental shape inference for dependent blocks. If nested systems are removed, collect children and all dependent connections/references.
2. Emit `connections_removed`, `blocks_removed`, `port_values_updated` projections. For clients whose scope was inside a removed child, send an ancestor `snapshot` with `reason: scope_removed`.
3. Undo entry stores the full inverse (blocks, connections, child systems, values, same IDs).

<Frontend>
1. Apply projected events idempotently; already-applied optimistic changes are no-ops.

#### **3) Move/Rotate/Resize selection** (blocks, single or multiple).
`transform_blocks` contains new absolute values for every changed block.

Geometry conventions: `position` is `[x, y]` in canvas units in the current system; `size` is `[sx, sy]` as scale multipliers of the block's default size (`[1.0, 1.0]` default); `angle` is degrees clockwise around the block center. Omitted fields mean unchanged; null is rejected. A transform whose values equal the current values is a no-op.

<Frontend>
1. Rotate: rotate selected blocks from common origin (center), compute new positions.
2. Resize: resize selected blocks, compute new positions and sizes.
3. Move: move selected blocks smoothly; on LMB release calculate new positions.
4. Send `transform_blocks` to the Session Service.

<Session Service>
1. Apply values under tier 3 first-touch ownership and emit `blocks_transformed`.

<Frontend>
1. Apply events idempotently; no-op if already applied.

#### **4) Change block parameter.**
<Frontend>
1. Perform advisory checks against catalog metadata.
2. Send `set_block_parameter` with the target value.

<Session Service>
1. Validate conversion from canonical JSON to native type. On failure send `validation_error`.
2. If value equals current value, return `ok`, `mutated: false` (no-op, no conflict check).
3. Update the parameter. Evaluate visibility, icon, size, port set, shape/type inference. Remove connections whose ports disappeared; keep stable IDs for surviving ports. Emit `parameters_updated` (including visibility-only updates), `connections_removed`, `ports_updated`, `blocks_transformed`, `icon_updated`, `port_values_updated` in causal order.

<Frontend>
1. Apply events. Parameters are authoritative from the Session Service; catalog validation is advisory.

#### **5) Connect ports** - hybrid (O-P) approach.
<Frontend>
1. Draw an optimistic connection. Send `add_connection` with `out_port_id` and `in_port_id`; the system is derived by the Session Service.
2. Perform cheap syntactic checks only.
3. Never silently reject on a rule the Session Service does not share; ambiguous cases go to the Session Service.

<Session Service>
1. Validate port existence, types, shapes, direction, fan-in/fan-out, occupancy, cycle policy and other rules.
2. On failure return `status: "failed"` with errors; frontend removes the optimistic connection.
3. On success run incremental shape inference and emit `connections_added` and `port_values_updated`.

<Frontend>
1. Apply events and update port values.

#### **6) Disconnect ports**
Same as selection removal: send `remove_selection` with `connection_ids`, run inference, emit `port_values_updated`.

#### **7) Save model**
<Frontend>
1. Send `save_model` (command carries `operation_id`). The room is bound to one `model_id`; saving never changes room identity.

<Session Service>
1. Create a durable save job and emit `save_started {save_id}`. Serialization of the `ModelFile` (format_version, catalog_version, block-type versions, editor roots, graph, domains, overrides, references) runs off the session actor.
2. Ask the Control Plane to persist the artifact. On success set `saved_version = version`, create an immutable saved version (`version_id`), and emit `model_saved {save_id, model_id, name, version_id, saved_version, saved_at, format_version, catalog_version, checksum}`. On failure emit `save_failed {save_id, error}`; `saved_version` is unchanged. Save does not bump version or create an undo entry.

#### **8) Reload model and open another model**
Two operations are separate:

* `reload_model {expected_version?, force?}` is a WS command on the current room. It reloads the current model from persisted storage, discarding live edits and deleting the autosaved draft. It requires editor/owner permission. If `expected_version` differs and `force` is false -> `state_conflict`. Active runs reject with `run_active` unless `force: true`, which cancels them first. Clipboards invalidated, undo/redo cleared, `epoch` replaced, version continues from the reload transaction, history starts at the new version. Delivered as a per-client streamed snapshot logical frame whose first section carries `model_reloaded`; clients commit at `snapshot_end`. Each client's scope resets to its editor root (default Software root, or last-used main editor).
* `open_model` is not a WS command on the current room. The client calls `POST /v1/models/{model_id}/session` on the Control Plane to join or create the target model's room and receives a new session ticket and `ws_url`. The old connection closes. There is no cross-room live rebinding.

<Frontend>
1. For reload, send `reload_model {expected_version?, force?}`.
2. For opening another model, leave the current room and connect to the new room using the new session ticket.

<Session Service>
1. On reload, load the persisted `ModelFile`, restore blocks, connections, NameCounter, domains, overrides, editor roots and catalog versions. Broadcast `model_reloaded` and per-client snapshots.

<Frontend>
1. On `model_reloaded`, clear local model state and apply the snapshot.

#### **9) Run model**
`run_model` executes on an immutable `SimulationSpec` compiled from a snapshot at version V; there is no edit lock in multi-user mode. Full run protocol is in "Run and backend protocol".

<Frontend>
1. Show "running model" banner; no lock.
2. Send `run_model {config: execution settings, operation_id}`. Workload is part of the model graph and is compiled by the Session Service.
3. Listen for `run_queued`, `run_compiling`, `run_validating`, `run_started`, `run_progress`, `run_warning`, and exactly one of `run_completed` / `run_failed` / `run_cancelled` / `run_rejected`.
4. Fetch large results by `results_ref` over HTTP.

<Session Service>
1. Cheap structural validation on the request path (shape/type, graph policy, connectivity, limits). Deep validation is performed by the worker in `validating` state.
2. Assign server-generated `run_id`, persist a durable run record, enqueue a background compile job. Do not compile/serialize the `SimulationSpec` on the session actor.
3. Emit `run_queued {run_id, run_seq: 0, snapshot_version, started_by, queued_at}` to all session clients. Do not emit `run_started` yet.
4. The background compiler builds and stores a versioned `SimulationSpec` artifact, passes `spec_ref` (never inline specs), emits `run_compiling`, then hands off to a worker.
5. When the worker confirms it has started, emit `run_started {run_id, run_seq, snapshot_version, started_at}`.
6. Coalesce progress; emit warnings; on terminal event store results reference/summary and emit exactly one terminal event with `run_seq`.

<Simulation Worker>
1. Accept or reject from the durable queue; duplicate submit by `run_id` is idempotent. A hard rejection emits `run_rejected`.
2. Enter `validating`; validate deeply; on failure emit `run_failed {code: model_invalid, details.errors}`.
3. Enter `running`; emit `run_started`; send progress/warnings with per-run monotonic `event_seq`/`run_seq`.
4. On completion write a result artifact and emit `run_completed {results_ref, summary}`; retry terminal event until `run_terminal_ack` is received.
5. On cancellation emit `run_cancelled`; exactly one terminal event per run wins.

#### **10) Cancel run**
<Frontend>
1. Send `cancel_run {run_id}`.

<Session Service>
1. Look up durable run record. Unknown -> `run_not_found`. Already terminal -> return current `run_status` (idempotent). If `queued`, remove from the queue and emit `run_cancelled` (queued -> cancelled). If `compiling`/`validating`/`running`, request cancellation from the compiler/worker and mark `cancelling`.

<Simulation Worker>
1. Terminate safely, clean up, emit `run_cancelled` (or `run_failed` if cleanup failed). Late completion/cancel messages are ignored after terminal state.

<Session Service>
1. Emit the terminal event once; update durable registry.

<Frontend>
1. Display terminal event and any results reference.

#### **11) Copy**
Clipboard is per `client_id` (per user session), server-generated ID, bounded TTL and bytes (e.g. 10 minutes, max 10 clipboards). Copy is read-only and not versioned.
<Frontend>
1. Send `copy_selection {block_ids, connection_ids?}`. If `connection_ids` is omitted, include internal connections between selected blocks. Wait for `clipboard_created` before paste.

<Session Service>
1. Validate selected entities belong to the client's current system. Register a deep snapshot with relative geometry and parameters; connections to unselected blocks are dropped; subsystem blocks are copied deeply with new IDs on paste, subject to size caps. Assign `clipboard_id`, `owner_client_id`, and expiry. Emit `clipboard_created {clipboard_id, block_count, connection_count, bounding_box, expires_at}` only to the requester.

#### **12) Paste**
<Frontend>
1. Send `paste_selection {clipboard_id, target_system_id, position, client_token?}`. `position` is `[x, y]` and anchors the top-left of the clipboard bounding box at the cursor.

<Session Service>
1. Validate clipboard existence/expiry, `owner_client_id == client_id` (otherwise `clipboard_forbidden`), target system, editor compatibility and size limits.
2. Create objects from scratch: new names via NameCounter, new IDs, restored connections and parameters, deep-copied nested subsystems with new IDs. Place blocks using cursor position and original relative positions.
3. Run fresh incremental shape inference. Emit `blocks_added`, `connections_added`, `port_values_updated`.

<Frontend>
1. Spawn new objects; select newly pasted blocks using IDs from `blocks_added`.

#### **13) Resync**
<Frontend>
1. Keep the Client Projection consistent with Model State.
2. Recovery by error class:
   * `stale_client` -> `resync {scope_id?, from_version: applied_version, epoch?}`.
   * `state_conflict` -> reconcile from `details.conflicts` inline; full resync only if `details.resync_required`.
   * `protocol_error` -> log and surface; no automatic resync loop.
   * `duplicate_request` -> `get_events_since {from_version: applied_version}`.
   * version gap (`version > applied_version + 1`) -> replay/snapshot.
   * scope removed -> `resync` or `enter_system` to nearest surviving ancestor.
   Never use `reload_model` as a resync command.

<Session Service>
1. If epoch mismatch, `from_version < min_replay_version`, replay bytes exceed `max_replay_bytes`, or scope was removed -> send `snapshot` with the appropriate `reason`.
2. Otherwise send `events_replay` projected to the client's scope, or a snapshot if the scope was removed in the replayed range.

<Frontend>
1. Apply replay entries in ascending version order, events in array order, idempotently; make a smooth transition from current projection to received state.

### **Planned features:**

#### **14) Switch to/from hardware/software/model editor.**
<Frontend>
1. Switch to the dedicated canvas and block library for that editor. Send `switch_editor {editor_kind}` control command to the Session Service (v1 stores last-used system per editor per client).

<Session Service>
1. Prepare the last-used nested system snapshot for that editor, or the editor root, and send `snapshot` with `editor_kind`. Does not bump version; not undoable.

<Frontend>
1. Render the corresponding library panels and objects.

#### **15-17) Parameter change, connect/disconnect for hardware/software editors**
Same as the model editor; catalog, graph policy and inference are per editor.

#### **18) Create nested block** (subsystem).
<Frontend>
1. Collect selected blocks to be inside the nested system, or create an empty subsystem block. Send `create_subsystem {parent_system_id, block_ids, name?, position?, client_token?}`.

<Session Service>
1. Validate, detect boundary connections, and add selected blocks, boundary connections, parent system and new child system to the touched set.
2. For every boundary connection create nested subsystem ports. Example: bl_A, bl_B, bl_C with [bl_A.a -> bl_B.b, bl_B.out -> bl_C.in], with bl_B and bl_C selected. After creating Sys1, the parent has bl_A and Sys1 connected as bl_A.a -> Sys1.b. Inside Sys1 are bl_B and bl_C connected as before, plus a boundary IN block named `a` with connection a -> bl_B.b.
3. Create the child system record with `parent_system_id`, `parent_block_id` (the subsystem block), `editor_kind`, and a `boundary` mapping from parent subsystem ports to internal `SystemInput`/`SystemOutput` blocks and their ports. The subsystem block in the parent carries `subsystem_id`.
4. Emit parent-scope events: `connections_removed` (boundary), `blocks_removed` (selected), `blocks_added` (subsystem block with ports), `connections_added` (reconnected boundary), `port_values_updated`. Child internals are delivered on `enter_system` snapshot. Emit derived summaries to ancestor scopes.

<Frontend>
1. Display the new subsystem block; selected blocks are assumed inside.

#### **19) Undo**
Send `undo` as a sole command. Receive inverse events projected to the client's scope. Version bumps. Local-delta and first-touch conflict policy as above; overlapping conflicts are silently reconciled, no confirmation dialog.

#### **20) Redo**
Send `redo` as a sole command. Receive forward events. Version bumps.

#### **21) Show domains**
Run a graph procedure in the Session Service that assigns every node a domain ID. Nodes in a common domain share `domain_id`; transition nodes (communications) carry source and destination domain IDs. Emit `domains_detected`; every domain's nodes are colored. Detected domains are derived state with user overrides: structural edits update/invalidate membership and emit `domains_updated`/`domains_invalidated`; re-detection preserves IDs for identical block sets via fingerprint matching, and device assignments are retained only for preserved domain identities. `detect_domains` is mutating, undoable, tier 2.

#### **22) Domain set device**
User switches to device placement mode, clicks a domain, and chooses a device (GPU/NPU/CPU). `set_domain_device {domain_id, device_id}` is sent to the Session Service. `device_id` references a hardware-editor device block; cross-editor reference integrity is validated. Events: `domain_device_updated`.

#### **23) Ungroup subsystem**
`ungroup_subsystem {subsystem_block_id}` is the inverse of `create_subsystem`: restore inner blocks/connections to the parent, remove the subsystem block and child system, reconnect boundary connections according to the boundary mapping. Mutating, undoable, tier 2. Clients inside the removed child receive an ancestor snapshot. Cross-editor references and domain overrides are updated or reported as conflicts.


-----------------------------

### Protocol Layer

#### Transport, auth and connection lifecycle

* Client <-> Session Service: WebSocket, JSON UTF-8 frames, `wss://.../ws/models/{model_id}`. TLS is required. Per-message deflate is enabled when negotiated.
* Auth: the client obtains a single-use, session-bound `session_ticket` from the Control Plane with `POST /v1/models/{model_id}/session` (or equivalent join endpoint). The ticket is sent in `hello`, never in a URL query string and never in a WebSocket subprotocol header. Tokens are not accepted from proxy logs.
* The Control Plane issues the ticket after checking auth, role and model existence. The Session Service redeems the ticket atomically with the Control Plane during `hello`: a ticket has a `jti`, is bound to `{user_id, model_id, session_id}` and is consumed exactly once. Two concurrent connections using the same ticket have exactly one winner. If a connection fails before `hello` is accepted, the ticket remains unused until its short expiry. Ticket expiry during a long-lived connection is handled by a `reauth_required` control message; the client refreshes and sends `reauth {session_ticket}` or the connection closes with `unauthorized`.
* `resume_token` is issued in `welcome`. It is scoped to `{session_id, client_id, user_id}`, rotated on every successful reconnect, and expires with the session. The old token is invalidated on rotation. It is not an auth credential; every new WebSocket connection must present a fresh `session_ticket`. If the resume token is missing, expired, reused, or the session epoch changed, the client gets a new `client_id` and a full snapshot.
* **Reconnect routing**: `POST /v1/models/{model_id}/session` returns the current room owner's `ws_url` and a fresh single-use `session_ticket` (direct owner URL, or a stable routing gateway if deployed). On `server_shutdown`, `lease_lost` or connection loss, the client closes, re-queries that endpoint for a fresh ticket and current `ws_url`, and reconnects with its resume token; product target is <5s. If the endpoint is unavailable, the UI shows an error and the user reloads/retries. `server_shutdown` carries `reconnect_after_ms` and optional `retry_url`.
* One connection has one active scope. Multiple simultaneous views use multiple connections. The room is keyed by `model_id`; one room has one owner Session Service instance (lease).
* Session Service <-> Simulation Workers: versioned service protocol, transport-agnostic schemas (gRPC bidirectional streaming or WebSocket binding), service auth (mTLS/token). Workers never accept client traffic.
* Control Plane <-> Session Service: control-plane event channel for model metadata changes (`model_renamed`, `model_deleted`, `permissions_changed`, `catalog_updated`) and session lease/ticket validation. The Control Plane is the only writer of model metadata. Events carry a monotonic `meta_version` and are applied idempotently in order; the Session Service reconciles the full metadata/permissions/catalog pin from the store on lease acquisition. Per-command authorization uses a cached ACL keyed by `meta_version`; revocation/role change propagates within 30s (control-plane push or cache expiry). If the authoritative store is unavailable, the session continues on last-known ACL for a 60s grace window, then fails closed with `service_unavailable`/`permission_denied` rather than allowing commands.
* HTTP API: auth, organizations, model management, permissions, artifacts, catalog, session tickets, run listing, readiness/liveness. See "HTTP API".
* Limits (negotiated in `welcome`): `max_frame_bytes` (default 1 MiB), `max_event_bytes` (default 256 KiB), `max_commands_per_batch`, `max_ids_per_command`, `max_lag`, `max_replay_bytes`, `max_history_bytes`, `max_undo_bytes`, `max_clipboards`, `clipboard_ttl_ms`, `max_clipboard_bytes`, `max_runs`, `recovery_ttl_ms`, rate limits. No inbound request chunking in v1.
* Capabilities (negotiated in `welcome`): `hardware_editor`, `software_editor`, `workload_editor`, `ml_editor`, `domains`, `run`, `results`, `presence`, `chunking` (outbound only in v1).
* Heartbeat: WebSocket ping/pong and/or application `ping`/`pong`; idle timeout closes the connection. The server may send `server_shutdown {reason, reconnect_after_ms}` before a rolling restart or drain. Close codes use standard WS codes plus application codes for unauthorized (4401), protocol error (4400), rate limited (4429), slow consumer (4408), server shutdown (1012/1013). The close frame carries `reason` and `retryable`.

**Handshake**

Client -> Session Service `hello`:
```json
{
  "type": "hello",
  "protocol_version": "1.0",
  "supported_versions": ["1.0"],
  "client_info": {"name": "web-ui", "app_version": "0.3.0"},
  "session_ticket": "tkt_...",
  "model_id": "mdl_...",
  "resume": {
    "resume_token": "rst_...",
    "epoch": "ep_...",
    "applied_version": 42,
    "scope_id": "sys_..."
  },
  "known_catalog_version": "1.5.2"
}
```
`session_ticket` is required on every new connection. `resume` is optional and only selects the existing `client_id` after ticket validation.

Session Service -> client `welcome`:
```json
{
  "type": "welcome",
  "protocol_version": "1.0",
  "client_id": "cli_...",
  "connection_id": "conn_...",
  "resume_token": "rst_...",
  "user": {"user_id": "usr_...", "display_name": "Alice", "color": "#4c9aff"},
  "session_id": "ses_...",
  "model_id": "mdl_...",
  "epoch": "ep_...",
  "version": 43,
  "seq": 1,
  "permissions": {"role": "editor", "can_edit": true, "can_run": true, "can_save": true, "can_reload": true},
  "model": {
    "model_id": "mdl_...",
    "name": "MyModel",
    "editor_roots": {"hardware": "sys_hw", "software": "sys_sw", "workload": "sys_wl"},
    "saved_version": 40,
    "dirty": true,
    "format_version": 1,
    "catalog_version": "1.5.2"
  },
  "limits": {
    "max_frame_bytes": 1048576,
    "max_event_bytes": 262144,
    "max_commands_per_batch": 256,
    "max_ids_per_command": 5000,
    "max_lag": 200,
    "max_replay_bytes": 4194304,
    "max_history_bytes": 67108864,
    "max_undo_bytes": 16777216,
    "max_clipboards": 10,
    "clipboard_ttl_ms": 600000,
    "max_clipboard_bytes": 16777216,
    "max_runs": 2,
    "recovery_ttl_ms": 604800000
  },
  "capabilities": ["hardware_editor", "software_editor", "workload_editor", "ml_editor", "domains", "run", "results", "presence", "chunking"],
  "catalog_version": "1.5.2",
  "model_catalog_version": "1.5.2",
  "min_replay_version": 0,
  "client_state": {"scope": {"system_id": "sys_...", "editor_kind": "ml"}, "can_undo": false, "can_redo": false},
  "presence": [{"client_id": "cli_...", "user": {"user_id": "usr_...", "display_name": "Bob"}, "scope": {"system_id": "sys_...", "editor_kind": "ml", "breadcrumb": []}, "selection": {"block_ids": [], "connection_ids": []}}],
  "active_runs": [],
  "recent_runs": [],
  "server_time": "2026-12-22T10:00:00Z"
}
```
`min_replay_version` is top-level, not part of `limits`. `catalog_version` is the deployment catalog; `model_catalog_version` is the catalog version pinned to this model. `client_id` is stable across reconnect; `connection_id` changes on reconnect.

After `welcome`, the Session Service sends the initial snapshot or replay as the next logical frame(s). If resume epoch matches and `applied_version >= min_replay_version` and replay bytes fit `max_replay_bytes`, replay; otherwise stream a snapshot.

#### Frame envelopes

Every request from frontend to Session Service:
```json
{
  "protocol_version": "1.0",
  "request_id": "req_01J...",
  "epoch": "ep_...",
  "base_version": 42,
  "commands": [
    {"type": "transform_blocks", "operation_id": "op_...", "payload": {}}
  ]
}
```
Rules:
* `request_id` is generated by the client, unique per request, never reused except an explicit retry. The Session Service retains seen request IDs for the session lifetime; a duplicate does not re-apply and returns `duplicate_request`.
* `operation_id` is the semantic idempotency key for a mutating or lifecycle command, unique per `(client_id, operation_id)` for the session lifetime (durable for lifecycle commands where required). A duplicate returns the original result without re-applying. `request_id` is frame correlation; `operation_id` is command dedup.
* `base_version` and `epoch` are required for mutation batches. Queries and control commands omit them or include them for observability, but are never rejected as stale.
* `commands` is non-empty, bounded by `max_commands_per_batch`. Only mutation commands may be batched; query/control/lifecycle commands must be sole commands. Empty or mixed frames -> `protocol_error`.
* An unknown command type -> `unsupported_command`.
* Inbound frames are size-checked before parsing. Commands are capped by `max_frame_bytes` and `max_ids_per_command`. There is no inbound request chunking or server-side selection reference in v1; a single canvas is normally ~1000 blocks, which fits these limits, and 100k-block models are distributed across nested composite nodes. Oversized frames -> `frame_too_large` before allocation.

Every response or broadcast from Session Service to frontend:
```json
{
  "seq": 1187,
  "protocol_version": "1.0",
  "model_id": "mdl_...",
  "session_id": "ses_...",
  "epoch": "ep_...",
  "version": 43,
  "mutated": true,
  "status": "ok",
  "parent_request_id": "req_01J...",
  "origin": {"kind": "user", "client_id": "cli_...", "user_id": "usr_..."},
  "events": [
    {"type": "blocks_added", "system_id": "sys_...", "command_index": 0, "payload": {}}
  ],
  "errors": [],
  "chunk": {"index": 0, "count": 1, "final": true}
}
```
Rules:
* `status` is `"ok" | "failed" | null`. `null` on broadcasts, server-originated events, presence, run events and intermediate chunks.
* `parent_request_id` is the initiating `request_id` on a response; `null` on broadcasts.
* `origin` describes the source: `user`, `system`, `backend`, or `control_plane`. `origin.client_id` is the stable client instance ID. `origin_client_id` is not a separate field.
* `seq` is per connection, starts at 1, increments for every physical frame (including `welcome`, errors, presence, run events and chunks), and resets on reconnect. It is for gap detection and debugging; `version` is the replay key.
* `mutated` is true only when this logical frame committed a new model version. A committed transaction with no visible events for this connection still produces `mutated: true`, `events: []`, and the new `version`.
* Event envelope: `{"type", "system_id", "command_index", "payload"}`. `command_index` is the 0-based index into `request.commands`, or `null` for server-originated/undo/redo events. `system_id` is the visibility scope of the event, or `null` for global events.
* `chunk` is present on every server frame; default is `{"index": 0, "count": 1, "final": true}`.
* Every request gets exactly one logical response, even if `events` is empty.
* Responses and broadcasts are per-connection projections of one committed transaction. The initiator receives a response; other connections receive broadcasts. A connection never receives both for the same transaction. Different connections may receive different event sets (scope-filtered and derived ancestor summaries), but the same `version`.

**Chunking and large payloads**

* Live frames are JSON UTF-8. Chunking is event-boundary based, not arbitrary byte splitting.
* A single event must fit `max_event_bytes`. If a list event would exceed it (for example `blocks_added` for a large paste, `port_values_updated` with many updates), the server splits the list into multiple events/chunks sharing the same logical frame ID.
* All chunks share the logical frame ID (first chunk's `seq`), `version`, `parent_request_id`, `origin`; only the final chunk has `status`/`mutated` and `final: true`. The client buffers chunks until final and applies the logical frame atomically. `seq` still increments per physical frame.
* Chunks are not interleaved with other logical frames on the same connection.
* Snapshots are streamed as `snapshot_begin`, `snapshot_chunk` sections and `snapshot_end`; the client stages sections and commits the snapshot at `snapshot_end`. See "Snapshot". Snapshot streams are exclusive on a connection: while a snapshot stream is open, all other outbound frames (broadcasts, run events, presence) are queued and sent after `snapshot_end`. Snapshot sections use the normal frame envelope; they share `parent_request_id` and `origin` with the request that triggered the snapshot, `system_id` is the snapshot scope system ID (or `null` for meta), `command_index` is `null`, and `status`/`mutated` appear only on the final `snapshot_end` frame. `chunk` counts the snapshot stream's physical frames.
* `model_reloaded` is the first section of the same streamed snapshot logical frame (not a separate pre-snapshot frame). Clients stage it and defer clearing local state until `snapshot_end`; a stream failure leaves the previous projection intact.
* Replay is capped by `max_replay_bytes`; if replay would exceed the cap, the server sends a snapshot instead.
* Binary encoding (MessagePack/CBOR/protobuf) is not used in v1; the schema remains JSON-based. Large artifacts and specs use HTTP/object storage references, not WS frames.

#### Command classes

| Class | Commands | Rules |
|---|---|---|
| Query | `get_block_catalog`, `get_events_since`, `get_run_status`, `list_runs` | Sole command, no version bump, no undo, never stale-rejected |
| Control/navigation | `enter_system`, `switch_editor`, `resync` | Sole command, per-client scope change, no version bump, not undoable |
| Lifecycle/side-effect | `save_model`, `reload_model`, `run_model`, `cancel_run`, `copy_selection` | Sole command; `reload_model` is mutating and bumps version; the rest do not bump model version (run state changes separately) |
| Mutation | `add_block`, `remove_selection`, `transform_blocks`, `rename_block`, `set_block_parameter`, `add_connection`, `paste_selection`, `create_subsystem`, `ungroup_subsystem`, `move_blocks`, `detect_domains`, `merge_domains`, `split_domain`, `set_domain_device` | Batchable, atomic, version bump on net effect, undoable |
| Undo/redo | `undo`, `redo` | Sole command, mutating, not undoable themselves |

#### Event delivery and per-connection projections

A committed transaction produces a canonical journal entry with forward events, materialized derived ancestor events per scope and the versioned system-tree snapshot. Delivery to a connection is a pure projection:

`project(journal_entry, connection) -> {events, derived_ancestor_events}`

* `system_id` is the visibility scope of an event, or `null` for global events.
* Events with `system_id == connection.scope.system_id` are delivered.
* Descendant internal events are not delivered to parent viewers. For every ancestor scope of the edited system, the projection uses the journal entry's materialized derived events for the ancestor's subsystem block: port values, icon, name, port set and boundary connections. This applies at every nesting depth, not just the immediate parent. Replay never reads current Model State, so replay after rename, removal, reparent or `ungroup_subsystem` returns historical values.
* Ancestor metadata events (`system_renamed`) are delivered to clients whose scope is that system or a descendant. Breadcrumb contains ancestors excluding the current system.
* Global events (`model_reloaded`, `model_restored`, `model_saved`, `model_renamed`, `model_deleted`, `message`, presence, run events, `block_catalog`, `catalog_updated`) have `system_id: null` and go to all clients. `permissions_changed` is targeted to the affected user's connections.
* If a connection's scope is removed, it receives a snapshot with `reason: scope_removed` for the nearest surviving ancestor.
* The initiator receives a response frame; all other connections receive broadcast frames. A connection never receives both for the same transaction.

Commands apply in request order. Events are emitted in command order; within one command use this causal order:
1. `parameters_updated`
2. `connections_removed`
3. `ports_updated` (removals/updates)
4. `blocks_removed`
5. `blocks_added`
6. `blocks_transformed`
7. `block_renamed`
8. `icon_updated`
9. `connections_added`
10. `port_values_updated`
11. `domains_updated` / `domains_invalidated`
12. `snapshot` / `model_reloaded` / other terminal events
13. `message`

Array order is authoritative. There is no global event-type sort across commands. Replay preserves the original event order per version and projects it for the connection's scope.

Replay whitelist: only model-mutating events are stored in the journal and replayed. `message`, `clipboard_created`, presence, run events, `block_catalog`, snapshots and `model_reloaded` are not replayed. `model_reloaded` is a history boundary.

Replay entries:
```json
{
  "type": "events_replay",
  "payload": {
    "model_meta": {
      "model_id": "mdl_...",
      "name": "MyModel",
      "editor_roots": {"hardware": "sys_hw", "software": "sys_sw", "workload": "sys_wl"},
      "saved_version": 40,
      "dirty": true,
      "format_version": 1,
      "catalog_version": "1.5.2"
    },
    "entries": [
      {"version": 43, "origin": {"kind": "user", "client_id": "cli_...", "user_id": "usr_..."}, "request_id": "req_...", "events": []}
    ]
  }
}
```
`origin` in entries is needed for UI attribution and suppressing own-change animations. Entries are ascending by version and include an entry with `events: []` for every version in the requested range, including versions with no visible events for this scope. Applying all entries lets the client advance `applied_version` contiguously to the replay's current version. `model_meta` replaces stale model metadata, since metadata changes are not versioned/replayed.

#### Error model

Error codes are stable snake_case strings, not numbers. Every error object:
```json
{
  "command_index": 0,
  "code": "state_conflict",
  "message": "Parameter was modified by another client",
  "retryable": false,
  "retry_after_ms": null,
  "details": {
    "entity_kind": "parameter",
    "block_id": "blk_...",
    "parameter_name": "kernel_size",
    "server_version": 47,
    "server_writer": "cli_...",
    "base_version": 42,
    "resync_required": false,
    "conflicts": [
      {"entity_kind": "parameter", "block_id": "blk_...", "parameter_name": "kernel_size", "server_version": 47, "server_writer": "cli_...", "server_value": 5}
    ]
  }
}
```
`command_index` is `null` for frame-level errors.

| Code | Retryable | Meaning / details |
|---|---|---|
| `state_conflict` | no | Overlapping first-touch/revision conflict; client silently reconciles from `details.conflicts` (no confirmation dialog); includes server values and `resync_required` |
| `stale_client` | no (resync) | Epoch mismatch, lag > max_lag, or client behind; details: current_version, current_epoch, max_lag |
| `protocol_error` | no | Malformed envelope/schema, mixed command classes, base_version > version, unknown frame shape; no automatic resync loop |
| `unsupported_protocol_version` | no | Protocol version outside server range; details: supported_versions |
| `unsupported_command` | no | Unknown command type |
| `frame_too_large` | no | Frame or command exceeds limits; also returned when a command exceeds `max_ids_per_command` |
| `too_many_commands` | no | Batch exceeds max_commands_per_batch |
| `rate_limited` | yes | Details: retry_after_ms, limit |
| `duplicate_request` | no | request_id already seen; reconcile with get_events_since, do not re-apply |
| `duplicate_operation` | no | operation_id already applied; returns original result without re-applying |
| `not_found` | no | Entity missing; details: entity_kind, entity_id or block_id/name |
| `model_not_found` | no | Model ID does not exist or is not visible to the user |
| `unknown_block_type` | no | Block type is not present in the pinned catalog version; details: block_type, catalog_version |
| `session_unavailable` | yes | Room owner unavailable/draining; details: retry_after_ms, retry_url |
| `lease_lost` | no | Room ownership fenced; connection closes and client re-queries `POST /v1/models/{model_id}/session` for a fresh ticket/current `ws_url` |
| `service_unavailable` | yes | Authoritative store/auth dependency unavailable; fail-closed; details: retry_after_ms |
| `clipboard_forbidden` | no | Clipboard belongs to another client; details: clipboard_id |
| `validation_error` | no | Invalid value; details: field, reason, expected?, got? |
| `shape_mismatch` | no | Details: port_id, expected_shape, actual_shape |
| `type_mismatch` | no | Details: out_port_id, in_port_id, expected_dtype, actual_dtype |
| `port_occupied` | no | Details: in_port_id, existing_connection_id |
| `cycle` | no | Graph policy forbids cycle; details: path |
| `already_exists` | no | Name/entity collision; details: entity_kind, name/id |
| `nothing_to_undo` | no | Undo stack empty |
| `nothing_to_redo` | no | Redo stack empty |
| `history_expired` | no | Undo/redo entry below history horizon or evicted by bytes |
| `clipboard_expired` | no | Details: clipboard_id, expired_at |
| `permission_denied` | no | Details: action, required_role |
| `unauthorized` | no | Missing/invalid auth or expired session ticket |
| `invalid_state` | no | Command not valid in current state (for example reload while run active without force) |
| `reference_conflict` | no | Deleting/moving an entity referenced across editors or domains without cascade/force; details: references |
| `model_invalid` | no | Deep run validation failed; details: errors per block/port |
| `run_not_found` | no | Details: run_id |
| `run_active` | no | Reload rejected while runs active; details: run_ids |
| `run_conflict` | no | Run limit exceeded or conflicting run request |
| `quota_exceeded` | no | Server/session quota exceeded; details: quota, limit, current |
| `backend_unavailable` | yes | Details: retry_after_ms |
| `backend_busy` | yes | Backend/scheduler protocol; work remains queued or retried |
| `cancel_timeout` | no | Worker did not confirm cancellation |
| `domain_not_found` | no | Details: domain_id |
| `device_not_found` | no | Details: device_id |
| `unsupported_catalog_version` | no | Model pinned to a catalog version not available on this deployment; details: required, available |
| `unsupported_block_type_version` | no | A pinned block type version is unavailable in the catalog; details: block_type, required_version, available_versions |
| `migration_failed` | no | Automatic lazy migration failed or has no path; details: from/to versions, failure report; model is not opened |
| `ml_model_not_found` | no | Referenced ML registry model/version is unavailable; details: ml_model_id, ml_model_version |
| `unsupported_ml_model_version` | no | Model is pinned to an ML registry version this deployment cannot load; details: required, available |
| `unsupported_sim_spec_version` | no | Worker cannot read the `SimulationSpec` schema version; details: required, supported |
| `unsupported_format_version` | no | Saved model/artifact format not supported |
| `model_deleted` | no | Model was deleted/recycled while connected; connection closes after drain |
| `internal_error` | yes | Transaction rolled back; retry with the same operation_id is safe; no commit was made |

Validation order: schema check (`protocol_error` for envelope/schema violation, `validation_error` for semantically invalid values) -> existence/structural checks -> no-op detection -> conflict-tier checks -> apply. Fail-fast on the first failing command. Any failure rolls back the transaction journal completely and leaves version, history, NameCounter and clipboards unchanged. `internal_error` also rolls back; no response or broadcast is sent until the durable journal append succeeds. A no-op mutation short-circuits before conflict checks.

**Run error codes** (used in `run_failed.error.code`/`run_rejected.error.code`): `model_invalid` (with `details.errors` per block/port), `backend_lost`, `cancel_timeout`, `quota_exceeded`, `unsupported_sim_spec_version`, `worker_rejected`, `internal_worker_error`. Worker-side `run_rejected` uses `worker_rejected` or `model_invalid`.

#### Version, history, resync and model identity

* `get_events_since`:
```json
{"from_version": 42, "epoch": "ep_...", "scope_id": "sys_..."}
```
Semantics: the client has applied up to and including `from_version`; return versions `from_version + 1 .. current` projected to the client's scope. If `epoch` differs, `from_version < min_replay_version`, replay bytes exceed `max_replay_bytes`, or `scope_id` was removed in the range -> stream a snapshot with `reason: replay_unavailable` or `scope_removed`. If `from_version > current` -> `protocol_error`. If equal -> `events_replay` with empty `entries`.
* `resync {scope_id?, from_version?, epoch?}`: recovery command. If `scope_id` is omitted or missing, the Session Service uses the client's last known scope or nearest surviving ancestor. Returns `events_replay` or a streamed snapshot.
* `reload_model` is never a resync command. `open_model` is a Control Plane HTTP operation that joins another room.
* Session TTL and autosaved draft: when all clients leave, the live session stays for a configured grace period. The owner continuously autosaves a dirty room as a model-level draft (throttled, off-actor; not a saved version). The draft is visible only to the model owner, retained for `recovery_ttl` (7 days), then quietly deleted (no notification in v1). On the next open, the owner is prompted with the draft timestamp to restore the draft or load the last explicit saved model; collaborators do not see the draft until restored. Deleting the model or restoring a saved version deletes the draft. Live version and undo history are not persisted in the saved model.
* `reload_model` policy: requires editor/owner; optional `expected_version`/`force`; active runs rejected with `run_active` unless `force: true` cancels them; deletes the autosaved draft; clipboards invalidated; undo/redo cleared; epoch replaced; version continues from the reload transaction; history starts at the new version; model/catalog migration runs automatically on load; `model_reloaded` is the first section of the per-client streamed snapshot logical frame.
* `open_model` policy: `POST /v1/models/{model_id}/session` returns a session ticket and current owner `ws_url` for the target room. If the target model is already live, the client joins that room; otherwise the Control Plane allocates an owner Session Service instance. On reconnect/owner change, the client re-queries this endpoint. Room identity is always `model_id`.
* `save_model` never changes room identity. Forking is `POST /v1/models/{model_id}/fork` on the Control Plane; the fork gets a new `model_id` and a new room when opened. There is no `save_as` in the WS protocol.
* Model metadata writes (rename, delete, permissions, catalog pinning) go through the Control Plane HTTP API. The Control Plane publishes metadata changes to the live room; the Session Service emits `model_renamed`, `model_deleted`, `permissions_changed`, `catalog_updated` to clients. There is no WS `rename_model` command, so metadata has one write path.

#### Snapshot

A snapshot is the complete state of one scope at a version. It is not replayed and not stored in history. A snapshot stream is a single logical frame on one connection, exclusive: while it is open, other outbound frames are queued until `snapshot_end`. Sections use the normal frame envelope and correlate with the triggering `enter_system`/`resync`/`reload_model` request via `parent_request_id`; `status`/`mutated` appear only on the final section.

1. `snapshot_begin` with `snapshot_id`, `reason`, `version`, `epoch`, `model` metadata, `system` metadata. For `reload_model`, the first section also carries `model_reloaded`.
2. Zero or more `snapshot_chunk` frames with `snapshot_id`, `section` (`blocks`, `connections`, `domains`, `domain_overrides`, `references`, `runs`), `items`, `index`, and `final_section`.
3. `snapshot_end` with `snapshot_id`, counts, and checksum. The client commits the staged snapshot at this point; `model_reloaded` is applied in the same commit, so a failed stream leaves the previous projection intact.

Small snapshots may be sent as a single `snapshot_begin`/`snapshot_end` pair. `snapshot` in command tables means this streamed logical frame.

Snapshot content:
```json
{
  "reason": "initial | replay_unavailable | scope_removed | model_reloaded | resync",
  "snapshot_id": "snp_...",
  "version": 43,
  "epoch": "ep_...",
  "model": {
    "model_id": "mdl_...",
    "name": "MyModel",
    "editor_roots": {"hardware": "sys_hw", "software": "sys_sw", "workload": "sys_wl"},
    "saved_version": 40,
    "dirty": true,
    "format_version": 1,
    "catalog_version": "1.5.2"
  },
  "system": {
    "system_id": "sys_...",
    "name": "Encoder",
    "editor_kind": "ml",
    "parent_system_id": "sys_parent_or_null",
    "parent_block_id": "blk_parent_or_null",
    "breadcrumb": [{"system_id": "sys_sw", "name": "MyModel"}]
  },
  "blocks": [],
  "connections": [],
  "domains": [],
  "domain_overrides": [],
  "references": [],
  "active_runs": []
}
```
* Root system has `parent_system_id: null`, `parent_block_id: null`, and `breadcrumb: []`. The model name is in `model.name`.
* Snapshot includes only blocks/connections/domains inside the scope. Subsystem blocks include `subsystem_id`; internals are not included until entered.
* Snapshot is a wire projection, not the persistence format. Persistence uses a separate `ModelFile` schema.
* Client state (scope, undo availability, clipboard references, recent runs) is in `welcome`/`client_state`, not in the model snapshot.

#### Presence

Presence is ephemeral: not persisted, not replayed, not versioned, no history entry. It is delivered in frames with `status: null`, `mutated: false`, current `version`, and `system_id: null`; `seq` still increments. Presence is throttled/coalesced (e.g. 20-30 Hz); stale updates may be dropped. Model events are never dropped; a client that cannot keep up is closed with a slow-consumer code and resyncs on reconnect.

Reliable presence events:
* `client_joined {client_id, user, scope, selection}`
* `client_left {client_id}`
* `client_scope_changed {client_id, scope}`
* `client_selection_changed {client_id, selection}`

Ephemeral updates:
* `presence_update {client_id, cursor?: {x, y}, viewport?: {...}, selection?: {...}}`

Routing: clients in the same scope receive cursors/selection; ancestor viewers receive roster scope paths so they can highlight subsystem blocks containing active users and show which tab a collaborator is on. When a collaborator works deeper in a nested system: ancestors see the subsystem block highlighted and the collaborator's tab; descendants see "<user> is N layers above you" when on the same tab, and only a tab highlight when the collaborator is on another tab. In v1 all collaborators are editors via authenticated share link; no read-only clients. `welcome` includes the initial roster. `client_id` is stable across reconnect; `connection_id` is transport-only.

#### Entity and value schemas

**IDs** are opaque strings with typed prefixes: `mdl_`, `ses_`, `sys_`, `blk_`, `prt_`, `con_`, `dom_`, `run_`, `clp_`, `req_`, `op_`, `cli_`, `conn_`, `usr_`, `ep_`, `snp_`, `art_`, `tkt_`, `rst_`, `ref_`, `msg_`, `sav_`, `ver_`, `mlm_`, `mlv_`. Clients never parse IDs. Parameters have no separate ID; they are addressed by `(block_id, name)`.

**System**:
```json
{
  "system_id": "sys_...",
  "name": "Encoder",
  "editor_kind": "ml",
  "parent_system_id": "sys_... | null",
  "parent_block_id": "blk_... | null",
  "created_by": "usr_...",
  "boundary": {
    "ports": [
      {"parent_port_id": "prt_...", "direction": "in", "internal_block_id": "blk_in_a", "internal_port_id": "prt_in_a"}
    ]
  },
  "rev": {"version": 42, "writer_client_id": "cli_..."}
}
```
`boundary` exists for nested systems and maps each parent subsystem port to an internal `SystemInput` or `SystemOutput` block/port. `SystemInput`/`SystemOutput` are reserved catalog block types (`core.system_input`, `core.system_output`) with exactly one port whose `name` matches the boundary port name; they are created and managed by `create_subsystem`/`ungroup_subsystem`/`move_blocks`, cannot be added or removed by users, and cannot be renamed independently of the boundary mapping. Root systems have an empty boundary.

**Block** (in `blocks_added` and snapshot):
```json
{
  "block_id": "blk_...",
  "block_type": "ml.conv2d",
  "name": "Conv2D 3",
  "system_id": "sys_...",
  "subsystem_id": "sys_... | null",
  "position": [100, 200],
  "size": [1.0, 1.0],
  "angle": 0,
  "icon": "icons/blocks/conv2d_32x32.svg",
  "ports": [],
  "parameters": [],
  "references": [],
  "client_token": "optional-echo-only",
  "rev": {"version": 42, "writer_client_id": "cli_..."}
}
```
`client_token` is echoed only in the `blocks_added` response and is not persisted. `references` contains cross-editor references declared by this block (for example a domain device reference or a software-to-ML registry reference).

**Software block config (declarative deployment)**:
A software block instance owns both its software configuration and its initial deployment declaration. There is no separate deployment entity. A software config is a normal block parameter object plus an `initial_deployment` list referencing hardware target blocks:
```json
{
  "config": {
    "max_request_size": 100,
    "rows": 10,
    "columns": 20,
    "initial_deployment": [
      {"hardware_id": "blk_...", "amount": 1, "max_users": 2},
      {"hardware_id": "blk_...", "amount": 1, "max_users": 100}
    ]
  }
}
```
`initial_deployment` entries reference hardware-editor device blocks; IR validates those references and cross-editor integrity. Changing deployment parameters is a normal `set_block_parameter`/software-config mutation. The Deployment view/mode only visualizes placement on the hardware graph.

**Parameter**:
```json
{
  "name": "kernel_size",
  "value": 3,
  "visible": true
}
```
`value` is the canonical JSON encoding of the catalog type. Display metadata (`display_name`, `type`, `options`, `min`, `max`, `description`, `group`) is derived from the catalog.

**Parameter type system** (catalog `type.kind`):

* `int` - JSON integer in safe range; `int64` values are encoded as decimal strings to avoid precision loss between Python and JS.
* `float` - JSON number; `NaN`/`Infinity` are rejected unless the catalog type explicitly allows them and they are encoded as `{"$number": "NaN" | "Infinity" | "-Infinity"}`.
* `bool`, `string` - JSON boolean/string.
* `enum` - string from `options`.
* `list` - JSON array of a declared item type.
* `map` - JSON object with string keys and a declared value type.
* `shape` - array of `int | "?"`.
* `tuple` - array of typed items.
* `tensor_spec` - `{"shape": [...], "dtype": "..."}`.
* `blob_ref` - `{"artifact_id": "art_...", "size": 123, "checksum": "sha256:..."}` for large values (prompts, datasets, weights). Blob refs are validated against artifact ACLs and are not inlined into JSON.
* `expression` - only if the block SDK declares an expression evaluator; otherwise rejected.

Large inline values are rejected with `validation_error` and must use `blob_ref`.

**Port**:
```json
{
  "port_id": "prt_...",
  "name": "input",
  "template_name": "input",
  "causality": "in",
  "kind": "tensor",
  "multi": false,
  "optional": false,
  "position": {"x": 1.0, "y": 0.7},
  "size": {"width": 4.0, "height": 4.0},
  "value": {"type": "tensor", "shape": [10, "?"], "dtype": "float16"},
  "rev": {"version": 42, "writer_client_id": "cli_..."}
}
```
`port_id` is stable across parameter changes. Surviving ports keep IDs; removed ports are listed in `ports_updated.removed`; new ports get new IDs. `value` is derived and updated by `port_values_updated`; uninferred values are exactly `{"type": "unknown"}` (not `null`).

**Value union**:
```json
[
  {"type": "tensor", "shape": [10, "?"], "dtype": "float16"},
  {"type": "tuple", "items": [{"type": "tensor", "shape": [10, 10], "dtype": "float32"}]},
  {"type": "scalar", "value": 1.0, "dtype": "float32"},
  {"type": "unknown"}
]
```
Dimensions are integers or the string `"?"`. Dtype is an enum (`float16`, `bfloat16`, `float32`, `int8`, `int32`, `int64`, `bool`, ...).

**Connection**:
```json
{
  "connection_id": "con_...",
  "out_port_id": "prt_...",
  "in_port_id": "prt_...",
  "system_id": "sys_...",
  "kind": "data",
  "route": null,
  "rev": {"version": 42, "writer_client_id": "cli_..."}
}
```
`route`/`waypoints` is reserved for future connection geometry; not used in v1.

**Domain**:
```json
{
  "domain_id": "dom_...",
  "block_ids": ["blk_..."],
  "device_id": null,
  "color": "#4c9aff",
  "fingerprint": "sha256:...",
  "derived": true,
  "rev": {"version": 42, "writer_client_id": "cli_..."}
}
```
Domains are derived state with user overrides. `fingerprint` is computed from the sorted member block IDs and boundary signature; re-detection preserves IDs for identical fingerprints. `domain_overrides` store `{domain_id, fingerprint, device_id}`. If structural edits change membership, the Session Service emits `domains_updated` or `domains_invalidated`; device assignments are retained only for preserved fingerprints. `set_domain_device` stores an override.

**Cross-editor references**:
```json
{
  "reference_id": "ref_...",
  "kind": "domain_device | software_model | software_tool | ...",
  "source": {"system_id": "sys_...", "block_id": "blk_...", "port_id": "prt_... | null"},
  "target": {"editor_kind": "hardware", "system_id": "sys_...", "block_id": "blk_...", "port_id": "prt_... | null"},
  "created_by": "usr_...",
  "rev": {"version": 42, "writer_client_id": "cli_..."}
}
```
For a `software_model` reference, `target` instead points at an ML model registry entry: `{"registry": "ml_models", "ml_model_id": "mlm_...", "ml_model_version": 3}`. The target is immutable for a given version; changing the selected model/version updates the reference and creates a new model version. Deleting or moving a referenced target returns `reference_conflict` unless the command explicitly cascades or the reference is removed first. `reload_model` and `ungroup_subsystem` validate all references and emit `reference_conflict` details instead of silently dangling them. References have an explicit mutation surface: `add_reference {kind, source, target}` -> `reference_added {reference}` and `remove_reference {reference_id}` -> `reference_removed {reference_id}`. Both are tier 2, mutating, undoable commands; their touched set includes source and target. Snapshot and `ModelFile` include `references` and pinned `ml_model_refs`.

**Geometry**: `position` is `[x, y]` in canvas units; `size` is `[sx, sy]` scale multipliers; `angle` is degrees clockwise around block center. Port position is normalized relative to the block box; port size is in the block's local unrotated units. The frontend contract documents the rendering transform.

**Graph policy**: catalog per block type/editor defines whether cycles are allowed, allowed port kinds, fan-in/fan-out, and connection multiplicity. `cycle` is only an error where policy forbids it (ML graph is typically acyclic; hardware/software/network graphs may be cyclic).

**Persistence format (`ModelFile`)**

Persistence is a separate versioned schema, not the wire snapshot:
```json
{
  "format_version": 1,
  "model_id": "mdl_...",
  "name": "MyModel",
  "catalog_version": "1.5.2",
  "block_type_versions": {"ml.conv2d": "1.2.0"},
  "editor_roots": {"hardware": "sys_hw", "software": "sys_sw", "workload": "sys_wl"},
  "systems": [],
  "blocks": [],
  "connections": [],
  "domains": [],
  "domain_overrides": [],
  "references": [],
  "ml_model_refs": [{"ml_model_id": "mlm_...", "ml_model_version": 3}],
  "name_counter": {},
  "created_by": "usr_...",
  "created_at": "2026-12-22T10:00:00Z",
  "saved_at": "2026-12-22T10:00:00Z"
}
```
`format_version` is migrated on load. `catalog_version`, `block_type_versions` and `ml_model_refs` are pinned to the model. Loading a model pinned to an ML registry version requires that immutable registry version to remain available, or an explicit registered migration; unavailable registry entries fail with `ml_model_not_found`/`unsupported_ml_model_version`. Lazy migration is the v1 baseline:
* **Automatic lazy migration**: on `reload_model`/open/import, run model-level migrators first (`v1 -> v2 -> ...`), then catalog migrators, then block-type migrators keyed by `(block_type, from_version, to_version)`. Migration runs automatically without a confirmation dialog and produces a new model state; the editor/owner permission covers it. No bulk migration on deployment in v1.
* **Visible migration report**: every automatic migration records/emits a summary of what changed (logged and shown as a non-blocking message). If any migration path is missing or a migrator fails, loading fails with `unsupported_catalog_version`, `unsupported_block_type_version` or `migration_failed` and a report; the model is not opened read-only. A missing catalog version or block-type version is a hard failure, not a silent fallback.
* Migration is never implicit at raw read time; it runs during `reload_model`/open/import only.

#### Block catalog and block SDK

`get_block_catalog {editor_kind, catalog_version?, known_version?}` returns `block_catalog` or `block_catalog_unchanged` for the requested pinned catalog version (default: the session's pinned `model_catalog_version`). Catalog is deployment-wide per editor, immutable per version, independent of model version, and pinned per model/session. The Session Service is authoritative for final visibility, ports, icon and size; catalog metadata is used for rendering and advisory client-side pre-checks.

```json
{
  "type": "block_catalog",
  "payload": {
    "catalog_version": "1.5.2",
    "editor_kind": "ml",
    "block_types": [
      {
        "block_type": "ml.conv2d",
        "display_name": "Conv2D",
        "category": "layers",
        "default_size": [1.0, 1.0],
        "icon": "icons/blocks/conv2d_32x32.svg",
        "graph_policy": {"acyclic": true, "multi_in": false, "multi_out": true},
        "parameters": [
          {
            "name": "kernel_size",
            "display_name": "Kernel",
            "type": {"kind": "int", "min": 1, "max": 7, "step": 2},
            "default": 3,
            "group": "geometry",
            "order": 1,
            "visible_when": [{"param": "padding", "op": "eq", "value": "same"}],
            "description": "Convolution kernel size"
          }
        ],
        "port_templates": [
          {
            "name": "input",
            "display_name": "A",
            "causality": "in",
            "kind": "tensor",
            "multi": false,
            "optional": false,
            "count_rule": null,
            "description": "Input tensor"
          }
        ]
      }
    ]
  }
}
```
* Block types are namespaced by editor (`ml.*`, `hw.*`, `sw.*`, `wl.*` for workload generators, plus reserved `core.*` boundary blocks).
* `visible_when`/`count_rule` are advisory; the Session Service sends authoritative `visible` and port diffs in events.
* **Built-in presets only in v1**: all block types are authored by our developers. The catalog/plugin boundary must remain architecture-friendly to a future GUI block creator for custom hardware and ML model blocks (workspace-scoped custom types, sandboxing, signing and per-workspace catalog versions are future work). Custom software and workload blocks are not planned now.
* **Immutable catalog versions and retained executable behavior**: a catalog version is an immutable manifest of block-type versions and their plugin bundles (parameter/port/visibility/validation/inference code). The Session Service loads plugin bundles by `catalog_version` and `block_type_version`, and retains every catalog version still referenced by a live session or saved model. A deployment drops a catalog version only when zero live sessions and zero saved models reference it; drop only when all referencing models are migrated or deleted.
* The catalog is generated from the Session Service block plugin registry. A block plugin defines parameter schema, port templates/rules, graph policy, icon/size rules, validation and incremental inference. Adding or changing a block plugin requires a new immutable catalog version and conformance fixture updates. Workload generators are plugin blocks whose parameters use the same parameter type system as other blocks (samplers, endpoint/reference IDs, seeds, custom Markov-chain parameters).
* Ownership: the Session Service builds and registers catalog manifests/artifacts at release time; the Control Plane stores and serves them. `GET /v1/catalog?editor_kind=ml&catalog_version=1.5.2` and `get_block_catalog {editor_kind, catalog_version}` serve a specific pinned version. A missing version returns `unsupported_catalog_version`.
* Catalog updates are published by the Control Plane; live sessions remain on their pinned `model_catalog_version` until reloaded/migrated. `catalog_updated` tells clients that a newer deployment catalog exists, but the session continues serving the pinned version.
* Catalog is served over WS for convenience and over HTTP with ETag/version for caching. The frontend's advisory rule evaluator must pass the same conformance fixtures as the Python implementation for the supported rule subset.

#### ML model registry

* ML model representations are not stored as a root inside a model file. They live in a separate workspace-level registry (`mlm_` entries with immutable versions `mlv_`), edited by the optional ML Model Editor.
* Built-in ML presets are immutable and available to every user. A user can create personal versions/edits by forking a preset or another registry entry; personal entries are owned by that user/workspace and versioned like saved models.
* Software blocks reference pinned registry entries by `(ml_model_id, ml_model_version)`. Referenced versions are immutable; changing the selected model/version updates the reference and creates a new model version. `ModelFile` persists `ml_model_refs` so runs are reproducible.
* Registry versions referenced by any saved model are retained and cannot be dropped until zero references remain; same retention rule as catalog versions. Missing/unavailable versions fail load with `ml_model_not_found`/`unsupported_ml_model_version`.
* Registry access follows model ownership: working on a model requires read access to its referenced registry entries; copying/forking a model copies its pinned references (and the user can fork referenced personal entries if needed).

#### Commands reference

| Command | Class | Mutating | Undoable | Conflict tier | Events |
|---|---|---|---|---|---|
| `get_block_catalog` | query | no | - | - | `block_catalog` \| `block_catalog_unchanged` |
| `enter_system` | control | no | - | - | `snapshot` |
| `switch_editor` | control | no | - | - | `snapshot` |
| `resync` | control | no | - | - | `events_replay` \| `snapshot` |
| `get_events_since` | query | no | - | - | `events_replay` \| `snapshot` |
| `get_run_status` | query | no | - | - | `run_status` |
| `list_runs` | query | no | - | - | `run_list` |
| `add_block` | mutation | yes | yes | 1 | `blocks_added`, `port_values_updated?` |
| `remove_selection` | mutation | yes | yes | 2 | `connections_removed`, `blocks_removed`, `port_values_updated` |
| `transform_blocks` | mutation | yes | yes | 3 | `blocks_transformed` |
| `rename_block` | mutation | yes | yes | 3 | `block_renamed` (+ `system_renamed` to child clients) |
| `set_block_parameter` | mutation | yes | yes | 2 | `parameters_updated`, `connections_removed?`, `ports_updated?`, `blocks_transformed?`, `icon_updated?`, `port_values_updated?` |
| `add_connection` | mutation | yes | yes | 2 | `connections_added`, `port_values_updated?` |
| `copy_selection` | lifecycle | no | - | - | `clipboard_created` |
| `paste_selection` | mutation | yes | yes | 1 | `blocks_added`, `connections_added`, `port_values_updated?` |
| `undo` | undo/redo | yes | no | 2 | inverse events of target entry |
| `redo` | undo/redo | yes | no | 2 | forward events of target entry |
| `save_model` | lifecycle | no | - | - | `save_started`, `model_saved` \| `save_failed` |
| `reload_model` | lifecycle | yes | no | - | `model_reloaded`, `snapshot` |
| `create_subsystem` | mutation | yes | yes | 2 | `connections_removed`, `blocks_removed`, `blocks_added`, `connections_added`, `port_values_updated?` |
| `ungroup_subsystem` | mutation | yes | yes | 2 | inverse of create |
| `move_blocks` | mutation | yes | yes | 2 | `connections_removed`, `blocks_removed`, `blocks_added`, `connections_added`, `port_values_updated?` |
| `detect_domains` | mutation | yes | yes | 2 | `domains_detected` |
| `merge_domains` | mutation | yes | yes | 2 | `domains_updated` |
| `split_domain` | mutation | yes | yes | 2 | `domains_updated` |
| `set_domain_device` | mutation | yes | yes | 2 | `domain_device_updated` |
| `add_reference` | mutation | yes | yes | 2 | `reference_added` |
| `remove_reference` | mutation | yes | yes | 2 | `reference_removed` |
| `run_model` | lifecycle | no (run state) | - | - | `run_queued` |
| `cancel_run` | lifecycle | no (run state) | - | - | `run_status` (if already terminal) or no event (terminal event follows) |

Model metadata writes are Control Plane HTTP operations; opening another model is `POST /v1/models/{model_id}/session`; forking is `POST /v1/models/{model_id}/fork`; no WS command changes model identity.

**Command payloads:**

`get_block_catalog`:
```json
{"editor_kind": "ml", "catalog_version": "1.5.2", "known_version": "1.5.2"}
```

`enter_system`:
```json
{"system_id": "sys_..."}
```

`switch_editor`:
```json
{"editor_kind": "hardware"}
```

`resync`:
```json
{"scope_id": "sys_...", "from_version": 42, "epoch": "ep_..."}
```

`get_events_since`:
```json
{"from_version": 42, "epoch": "ep_...", "scope_id": "sys_..."}
```

`get_run_status`:
```json
{"run_id": "run_..."}
```

`list_runs`:
```json
{"limit": 20, "cursor": null, "state": null}
```

`add_block`:
```json
{
  "block_type": "ml.conv2d",
  "system_id": "sys_...",
  "position": [100, 200],
  "angle": 0,
  "size": [1.0, 1.0],
  "client_token": "tmp-1"
}
```

`remove_selection`:
```json
{"block_ids": ["blk_..."], "connection_ids": ["con_..."]}
```

`transform_blocks`:
```json
{
  "blocks": [
    {"block_id": "blk_...", "position": [10, 20], "size": [1.5, 2.0], "angle": 90}
  ]
}
```

`rename_block`:
```json
{"block_id": "blk_...", "name": "CausalMaskApply"}
```

`set_block_parameter`:
```json
{"block_id": "blk_...", "name": "kernel_size", "value": 5}
```

`add_connection`:
```json
{"out_port_id": "prt_...", "in_port_id": "prt_...", "client_token": "tmp-2"}
```

`copy_selection`:
```json
{"block_ids": ["blk_..."], "connection_ids": ["con_..."]}
```

`paste_selection`:
```json
{
  "clipboard_id": "clp_...",
  "target_system_id": "sys_...",
  "position": [320.0, 200.0],
  "client_token": "tmp-3"
}
```

`undo` / `redo`:
```json
{}
```

`save_model`:
```json
{}
```
Saves the current room's `model_id`. Forking is a Control Plane HTTP operation.

`reload_model`:
```json
{"expected_version": 123, "force": false}
```

`create_subsystem`:
```json
{
  "parent_system_id": "sys_...",
  "block_ids": ["blk_..."],
  "name": "Optional name",
  "position": [100, 200],
  "client_token": "tmp-4"
}
```

`ungroup_subsystem`:
```json
{"subsystem_block_id": "blk_..."}
```

`move_blocks`:
```json
{
  "block_ids": ["blk_..."],
  "target_system_id": "sys_...",
  "position": [100, 200]
}
```
Moves blocks between systems within the same editor. Rules:
* Moving a subsystem block moves its child system and updates `parent_system_id`/`parent_block_id`; clients inside the moved child receive `scope_removed`/new ancestor snapshots as appropriate.
* Connections crossing the old/new system boundary are removed and rebuilt as boundary connections through `SystemInput`/`SystemOutput` blocks; connections internal to the moved set are preserved.
* Cross-editor moves are rejected with `validation_error`.
* References and domain overrides touched by the move are revalidated; unresolved references return `reference_conflict` unless explicitly removed/cascaded. `move_blocks` is tier 2 and atomic over the whole selection; v1 expects selections within one canvas (~1000 blocks) and capped by `max_ids_per_command`; inbound chunking and selection references are deferred.

`detect_domains`:
```json
{"system_id": "sys_..."}
```

`merge_domains`:
```json
{"domain_ids": ["dom_...", "dom_..."]}
```

`split_domain`:
```json
{"domain_id": "dom_...", "block_ids": ["blk_..."]}
```

`set_domain_device`:
```json
{"domain_id": "dom_...", "device_id": "blk_..."}
```

`add_reference`:
```json
{
  "kind": "software_model",
  "source": {"system_id": "sys_...", "block_id": "blk_...", "port_id": null},
  "target": {"registry": "ml_models", "ml_model_id": "mlm_...", "ml_model_version": 3}
}
```

`remove_reference`:
```json
{"reference_id": "ref_..."}
```

`run_model`:
```json
{
  "config": {
    "schema_version": "1.0",
    "execution": {"timeout_ms": 600000, "priority": "normal"},
    "trace": {"enabled": true, "progress_interval_ms": 200},
    "extensions": {}
  },
  "client_token": "run-1"
}
```
`config` contains execution and trace options only; the workload is part of the model graph and is compiled by the Session Service into the backend-facing `SimulationSpec` (also referred to as `RunConfig` in backend terms). It is never supplied by the client. `extensions` is reserved for experimental options only. `execution.timeout_ms` and `execution.priority` are advisory from the client; the server clamps them to server/session limits. `run_id` is server-generated.

`cancel_run`:
```json
{"run_id": "run_..."}
```

#### Events reference

**`model_reloaded`**:
```json
{
  "model_id": "mdl_...",
  "name": "MyModel",
  "epoch": "ep_...",
  "editor_roots": {"hardware": "sys_hw", "software": "sys_sw", "workload": "sys_wl"},
  "loaded_from": "mdl_...",
  "version": 124,
  "format_version": 1,
  "catalog_version": "1.5.2"
}
```

**`save_started`**:
```json
{"save_id": "sav_...", "started_at": "2026-12-22T10:00:00Z"}
```

**`model_saved`**:
```json
{
  "save_id": "sav_...",
  "model_id": "mdl_...",
  "name": "MyModel",
  "version_id": "ver_...",
  "saved_version": 123,
  "saved_at": "2026-12-22T10:00:00Z",
  "format_version": 1,
  "catalog_version": "1.5.2",
  "checksum": "sha256:..."
}
```

**`save_failed`**:
```json
{"save_id": "sav_...", "error": {"code": "internal_error", "message": "Persistence failed", "retryable": true, "details": {}}}
```

**`model_renamed`** (server-originated from Control Plane):
```json
{"model_id": "mdl_...", "name": "New name"}
```
`previous_name` is internal-only for audit/undo and omitted on the wire.

**`model_deleted`**:
```json
{"model_id": "mdl_...", "reason": "moved_to_recycle_bin", "deleted_at": "2026-12-22T10:00:00Z"}
```
The model moves to the recycle bin (restorable for 1 day). The Session Service drains active runs, sends `model_deleted`, and closes the room.

**`model_restored`** (server-originated from Control Plane):
```json
{"model_id": "mdl_...", "restored_from_version_id": "ver_...", "new_head_version_id": "ver_...", "epoch": "ep_..."}
```
Restoring a saved version deletes any autosaved draft, notifies collaborators, and applies the same reload flow as `reload_model` (`run_active` unless forced), with `model_reloaded` as the first snapshot section.

**`permissions_changed`**:
```json
{"user_id": "usr_...", "role": "editor", "can_edit": true, "can_run": true, "can_save": true, "can_reload": true}
```
`role: null` means access was revoked. The Session Service re-checks authorization per command against the authoritative store; revocation propagates within 30s and then closes the connection with `unauthorized` if the user no longer has access.

**`catalog_updated`**:
```json
{"deployment_catalog_version": "1.6.0", "model_catalog_version": "1.5.2"}
```
Live sessions stay on the pinned `model_catalog_version` until reload/migration.

**`system_renamed`**:
```json
{"system_id": "sys_...", "name": "New subsystem name"}
```

**`block_catalog`** / **`block_catalog_unchanged`**:
```json
{"catalog_version": "1.5.2", "editor_kind": "ml", "block_types": []}
```
```json
{"catalog_version": "1.5.2", "editor_kind": "ml"}
```

**`events_replay`**:
```json
{
  "model_meta": {
    "model_id": "mdl_...",
    "name": "MyModel",
    "editor_roots": {"hardware": "sys_hw", "software": "sys_sw", "workload": "sys_wl"},
    "saved_version": 40,
    "dirty": true,
    "format_version": 1,
    "catalog_version": "1.5.2"
  },
  "entries": [
    {"version": 43, "origin": {"kind": "user", "client_id": "cli_...", "user_id": "usr_..."}, "request_id": "req_...", "events": []}
  ]
}
```
Ascending by version, with an entry for every version in the requested range (including empty projections), projected to the client's scope. `model_meta` replaces stale model metadata.

**`snapshot_begin` / `snapshot_chunk` / `snapshot_end`**:
```json
{"snapshot_id": "snp_...", "reason": "initial", "version": 43, "epoch": "ep_...", "model": {}, "system": {}}
```
```json
{"snapshot_id": "snp_...", "section": "blocks", "items": [], "index": 0, "final_section": true}
```
```json
{"snapshot_id": "snp_...", "counts": {"blocks": 0, "connections": 0, "domains": 0}, "checksum": "sha256:..."}
```

**`blocks_added`**:
```json
{
  "blocks": [
    {
      "block_id": "blk_...",
      "block_type": "ml.conv2d",
      "name": "Conv2D 3",
      "system_id": "sys_...",
      "subsystem_id": null,
      "position": [100, 200],
      "size": [1.0, 1.0],
      "angle": 0,
      "icon": "icons/blocks/conv2d_32x32.svg",
      "ports": [],
      "parameters": [],
      "references": [],
      "client_token": "tmp-1",
      "rev": {"version": 43, "writer_client_id": "cli_..."}
    }
  ]
}
```

**`blocks_removed`**:
```json
{"block_ids": ["blk_..."]}
```
Includes all removed blocks in this scope (selected blocks and subsystem blocks); child systems are implicit; connections are listed in `connections_removed`.

**`connections_added`**:
```json
{
  "connections": [
    {"connection_id": "con_...", "out_port_id": "prt_...", "in_port_id": "prt_...", "system_id": "sys_...", "kind": "data", "route": null}
  ]
}
```

**`connections_removed`**:
```json
{"connection_ids": ["con_..."]}
```

**`port_values_updated`**:
```json
{
  "updates": [
    {"port_id": "prt_...", "value": {"type": "tensor", "shape": [10, "?"], "dtype": "float16"}}
  ]
}
```

**`parameters_updated`**:
```json
{
  "block_id": "blk_...",
  "updates": [
    {"name": "apply_bias", "value": false, "visible": false}
  ]
}
```
Each update may carry `value`, `visible`, or both; visibility-only changes omit `value`. `previous_value`/`previous_visible` are internal-only inverse data and not on the wire.

**`icon_updated`**:
```json
{"block_id": "blk_...", "icon": "icons/blocks/conv2d_2_port.svg"}
```

**`ports_updated`**:
```json
{
  "block_id": "blk_...",
  "added": [],
  "removed": ["prt_..."],
  "updated": []
}
```
Explicit diff with stable port IDs. Connections to removed ports are reported in `connections_removed`.

**`blocks_transformed`**:
```json
{
  "blocks": [
    {"block_id": "blk_...", "position": [10, 20], "size": [1.5, 2.0], "angle": 90}
  ]
}
```

**`block_renamed`**:
```json
{"block_id": "blk_...", "name": "CausalMaskApply"}
```
`previous_name` is internal-only and omitted on the wire.

**`clipboard_created`**:
```json
{
  "clipboard_id": "clp_...",
  "block_count": 3,
  "connection_count": 2,
  "bounding_box": {"x": 0, "y": 0, "width": 300, "height": 200},
  "expires_at": "2026-12-22T10:10:00Z"
}
```

**`domains_detected`**:
```json
{
  "domains": [
    {"domain_id": "dom_...", "block_ids": ["blk_..."], "device_id": null, "color": "#4c9aff", "fingerprint": "sha256:...", "derived": true}
  ],
  "transitions": [
    {"block_id": "blk_...", "src_domain_id": "dom_...", "dst_domain_id": "dom_..."}
  ]
}
```

**`domains_updated`**:
```json
{
  "domains": [{"domain_id": "dom_...", "block_ids": ["blk_..."], "device_id": null, "color": "#4c9aff", "fingerprint": "sha256:...", "derived": true}],
  "transitions": [{"block_id": "blk_...", "src_domain_id": "dom_...", "dst_domain_id": "dom_..."}]
}
```

**`domains_invalidated`**:
```json
{"domain_ids": ["dom_..."], "reason": "membership_changed"}
```

**`domain_device_updated`**:
```json
{"domain_id": "dom_...", "device_id": "blk_...", "fingerprint": "sha256:..."}
```

**`reference_added`**:
```json
{"reference": {"reference_id": "ref_...", "kind": "software_model", "source": {"system_id": "sys_...", "block_id": "blk_...", "port_id": null}, "target": {"registry": "ml_models", "ml_model_id": "mlm_...", "ml_model_version": 3}, "rev": {"version": 43, "writer_client_id": "cli_..."}}}
```

**`reference_removed`**:
```json
{"reference_id": "ref_..."}
```

**`run_queued`**:
```json
{
  "run_id": "run_...",
  "run_seq": 0,
  "snapshot_version": 42,
  "started_by": {"client_id": "cli_...", "user_id": "usr_..."},
  "queued_at": "2026-12-22T10:00:00Z"
}
```

**`run_compiling`**:
```json
{"run_id": "run_...", "run_seq": 1, "started_at": "2026-12-22T10:00:00Z"}
```

**`run_validating`**:
```json
{"run_id": "run_...", "run_seq": 2, "started_at": "2026-12-22T10:00:01Z"}
```

**`run_started`**:
```json
{
  "run_id": "run_...",
  "run_seq": 3,
  "snapshot_version": 42,
  "started_at": "2026-12-22T10:00:02Z"
}
```

**`run_progress`**:
```json
{
  "run_id": "run_...",
  "run_seq": 17,
  "progress": 0.42,
  "stage": "training",
  "metrics": {},
  "eta_ms": 30000
}
```

**`run_warning`**:
```json
{"run_id": "run_...", "run_seq": 18, "code": "low_utilization", "message": "...", "block_id": "blk_..."}
```

**`run_completed`**:
```json
{
  "run_id": "run_...",
  "run_seq": 42,
  "results_ref": {"artifact_id": "art_...", "schema_version": 1, "size": 12345, "checksum": "sha256:..."},
  "summary": {"duration_ms": 120000, "status": "ok"}
}
```

**`run_failed`**:
```json
{
  "run_id": "run_...",
  "run_seq": 42,
  "error": {
    "code": "model_invalid",
    "message": "Deep validation failed",
    "retryable": false,
    "details": {"errors": [{"block_id": "blk_...", "port_id": "prt_...", "code": "shape_mismatch", "message": "..."}]}
  }
}
```

**`run_cancelled`**:
```json
{"run_id": "run_...", "run_seq": 42, "results_ref": null}
```

**`run_rejected`**:
```json
{"run_id": "run_...", "run_seq": 1, "error": {"code": "worker_rejected", "message": "...", "retryable": false, "details": {}}}
```

**`run_status`**:
```json
{
  "run_id": "run_...",
  "run_seq": 17,
  "state": "queued | compiling | validating | running | cancelling | completed | failed | cancelled | rejected",
  "snapshot_version": 42,
  "started_by": {"client_id": "cli_...", "user_id": "usr_..."},
  "progress": 0.42,
  "results_ref": null,
  "error": null
}
```

**`run_list`**:
```json
{
  "entries": [
    {"run_id": "run_...", "state": "completed", "snapshot_version": 42, "started_by": {"client_id": "cli_...", "user_id": "usr_..."}, "created_at": "2026-12-22T10:00:00Z", "results_ref": {"artifact_id": "art_...", "schema_version": 1, "size": 12345, "checksum": "sha256:..."}}
  ],
  "next_cursor": null
}
```

**`message`**:
```json
{
  "message_id": "msg_...",
  "severity": "INFO | WARNING | ERROR",
  "code": "saved | validation_notice | ...",
  "source": "session | backend | system | control_plane",
  "text": "Model saved",
  "block_id": null,
  "run_id": null,
  "request_id": "req_...",
  "command_index": 0,
  "dismissible": true
}
```

**Presence events**:
```json
[
  {"type": "client_joined", "payload": {"client_id": "cli_...", "user": {"user_id": "usr_...", "display_name": "Bob"}, "scope": {"system_id": "sys_...", "editor_kind": "ml", "breadcrumb": []}, "selection": {"block_ids": [], "connection_ids": []}}},
  {"type": "client_left", "payload": {"client_id": "cli_..."}},
  {"type": "client_scope_changed", "payload": {"client_id": "cli_...", "scope": {"system_id": "sys_...", "editor_kind": "ml", "breadcrumb": []}}},
  {"type": "client_selection_changed", "payload": {"client_id": "cli_...", "selection": {"block_ids": [], "connection_ids": []}}},
  {"type": "presence_update", "payload": {"client_id": "cli_...", "cursor": {"x": 10, "y": 20}, "viewport": {"x": 0, "y": 0, "zoom": 1.0}, "selection": {"block_ids": [], "connection_ids": []}}}
]
```

#### Run and backend protocol

**Run state machine**: `queued -> compiling -> validating -> running -> completed | failed | cancelled | rejected`. `cancelling` is optional from `compiling`, `validating` or `running`. `cancel_run` on a `queued` run removes it from the queue and transitions directly to `cancelled`. Exactly one terminal event per run. First terminal event wins; late cancel/complete messages are ignored. Progress events may be dropped/coalesced; terminal events are reliable and retained.

**Client-facing rules**:
* `run_model` performs only cheap structural validation synchronously, creates a durable run record, enqueues a compile job, and returns `run_queued`. It does not compile/serialize a 100k-block `SimulationSpec` on the session actor and does not emit `run_started` until the worker confirms it has started.
* A background compiler builds and stores the `SimulationSpec` artifact, emits `run_compiling` while working, then hands off to a worker in `validating`.
* Deep validation happens in the worker in `validating` state; a validation failure is terminal `run_failed {code: model_invalid}` with `details.errors` per block/port.
* `run_id` is server-generated. `snapshot_version` is the model version at snapshot time.
* Every run event carries `run_seq`, a per-run monotonic sequence starting at 0 for `run_queued`. In the worker protocol, `event_seq` is the same counter; `run_seq` is the client-facing name.
* Run events are broadcast to all session clients; `version` stays at the current model version, `mutated: false`, `seq` increments.
* `welcome`, snapshots and `list_runs` expose active and recent runs. `get_run_status {run_id}` returns `run_status` for reconnect recovery.
* Results are delivered by `results_ref` (artifact ID + schema version + size + checksum) and downloaded over HTTP with auth. The canonical download path is `/artifacts/{artifact_id}`; there are no per-run URIs in `results_ref`.
* `reload_model` rejects while runs are active (`run_active`) unless `force: true`, which cancels active runs first.
* Concurrent runs are allowed up to session and server capacity limits; exceeding -> `run_conflict` or `quota_exceeded`.
* `cancel_run {run_id}` is idempotent: unknown -> `run_not_found`; already terminal -> return current `run_status`; queued -> remove from queue and emit `run_cancelled`; otherwise request cancellation and emit exactly one terminal event.

**Workload graph, RunConfig and SimulationSpec**

Workload is not a separate client-authored typed `WorkloadSpec` document. It is modeled explicitly as the `workload` editor root: a graph of workload-generator blocks from the catalog, with regular block parameters. A workload-generator block's parameters define what happens in the modeled world and when (for example an agent-session generator: `llm_id_sampler`, `llm_token_sampler`, `root_agent_id_sampler`, `sub_agent_id_sampler`, `tool_state_args`, `user_id_sampler`, `time_increment_sampler`, `time_gap_sampler`, `user_tokens_sampler`, `requests_per_session_sampler`, `steps_per_request_sampler`, `substeps_per_step_sampler`, `tools_per_substep_sampler`, `tool_id_sampler`, `spawns_per_step_sampler`, `handoff_sampler`, `inherit_fraction`, `return_sampler`, `max_context_size`, `compaction_threshold`, `context_keep_sampler`, `context_bias_sampler`, `max_spawn_depth`, `seed`). Samplers are catalog parameter types; endpoint/service/software references point by ID to blocks in other editor roots and ML references point to ML registry entries `(ml_model_id, ml_model_version)`; custom Markov chains are parameters of a workload-generator block.

v1 permits exactly one workload generator block placed on the workload canvas; that placed block is the active generator. Multiple/additive compatible generators are deferred. Run validation performs cheap pre-validation; deep validation happens in worker `validating`. Workload block parameters are validated against the pinned catalog and exported to the worker in the compiled spec.

In backend terms, `RunConfig` is the full structure sent from the IR to the backend containing the snapshot in all dimensions: hardware, software, workload, ML models, device placement and simulation settings. This document calls that versioned compiled artifact `SimulationSpec`; the client never supplies it directly.

**Run outputs and traces**

* Workload traces per workload kind: nested Perfetto-like trace of every session with complete events (LLM/TOOL/DECODE/PREFILL/CONVERSATION).
* Software traces only for software explicitly requested to be traced: LLM queue states, TTFT/TBT/E2E, worker states, KV-block/memory usage, batched tokens; tools resource usage and latency complete events.
* Hardware traces per hardware node under a universal logging policy (off by default): enabling it covers level-0 resource pools (memory, bandwidth, concurrency, etc.); depth controls how many levels of child nodes are logged.
* Formatted simulation report: short summary with per-software metrics, global topology, simulation time and run metadata.
* Optional progress events from backend through IR to frontend, around every 200ms (coalesced; progress may be dropped).
* Results are stored as versioned artifacts referenced by `results_ref`; the Results tab lists runs ordered by date, opens a single run's report/traces, and supports selecting two runs for basic side-by-side metric comparison. Rich visual diff/heatmap/playback is later. Metrics/traces/report sections must be cheap to add without changing the run protocol.

**Durable run registry and ownership**:
* The Control Plane stores the run registry: `run_id`, `model_id`, `session_id`, `epoch`, `snapshot_version`, `state`, `owner_session_instance`, `owner_lease_generation`, `backend_lease`, `results_ref`, `event_seq`/`run_seq` watermark, timestamps.
* A worker holds a lease for a run. If the owning Session Service disappears, the lease expires; the worker cancels the run unless another Session Service instance adopts the registry record with a higher `owner_lease_generation` and attaches. The worker rejects attach/ack/cancel from a lower generation.
* A restarted Session Service reconciles with the registry, adopts runs by conditional write of a higher `owner_lease_generation`, and attaches to workers. Terminal events are durable and can be replayed from the registry.
* `spec_ref` is always an artifact reference, never an inline `SimulationSpec`; gRPC/message size limits make inline specs unsafe. Specs are stored in object storage with a size cap.

**Global scheduling**:
* Session Service submits to a durable queue/broker (or a scheduler API backed by one). Workers pull from the queue.
* Capacity is global and per session in the single-org v1 deployment: `max_runs` per session, concurrent-run capacity, storage capacity, fairness/priority classes. Client-supplied `priority` and `timeout_ms` are advisory and clamped by the server. Quotas are server tuning constants in v1, not billing tiers.
* `backend_busy` means the scheduler/worker is saturated; work remains queued or is retried with backoff. `quota_exceeded` is terminal for the request. A worker may emit `run_rejected` for unsupported specs or a hard rejection; that is terminal.

**Session Service <-> Simulation Worker protocol** (versioned separately):

Envelope:
```json
{
  "protocol_version": "1.0",
  "run_id": "run_...",
  "event_seq": 17,
  "type": "run_progress",
  "payload": {},
  "sent_at": "2026-12-22T10:00:00Z",
  "trace_id": "..."
}
```

Channels:
* Session Service -> Worker: `run_submit {run_id, spec_ref, config, snapshot_version, model_id, epoch, deadline_ms, org_id, owner_lease_generation}`, `run_cancel {run_id, reason, owner_lease_generation}`, `run_terminal_ack {run_id, terminal_event_seq, owner_lease_generation}`, `run_attach {run_id, from_event_seq, owner_lease_generation}`, `run_query {run_id, from_event_seq}`, `ping`.
* Worker -> Session Service: `run_accepted {run_id}`, `run_compiling {run_id}`, `run_validating {run_id}`, `run_started {run_id}`, `run_progress`, `run_warning`, `run_completed {results_ref, summary}`, `run_failed {error}`, `run_cancelled`, `run_rejected {error}`, `run_attach_ack {run_id, state, event_seq}`, `run_query_result {run_id, state, events, event_seq}`, `pong`.

Rules:
* Transport binding: gRPC bidirectional streaming or WebSocket with service auth (mTLS/token). Schemas are transport-agnostic.
* Idempotent submit by `run_id`: duplicate submit returns the same accepted run.
* Delivery is at-least-once with dedup by `(run_id, event_seq)`. Terminal events are retried until `run_terminal_ack` is received; the Session Service dedups and broadcasts once. `event_seq` and client `run_seq` are the same counter.
* `run_attach` subscribes the current owner to future events from `from_event_seq`; `run_attach_ack` returns the current state and watermark. `run_query` is a one-shot snapshot for recovery and diagnostics.
* Heartbeat every few seconds; heartbeat timeout marks the run `run_failed {code: backend_lost}` unless the registry can reattach. Cancellation timeout -> terminal `run_failed`/`run_cancelled` per state machine.
* Workers enforce resource limits on untrusted user graphs/config: CPU, memory, wall-clock, output size, artifact size. They never trust client-provided timeout/priority.
* `SimulationSpec` is a versioned schema containing the compiled model: hardware, software, workload graph/generator plan, ML model representations, blocks, parameters, connections, port values/shapes, domains/device placement, simulation settings and limits. It is stored as an artifact and referenced by `spec_ref`.
* Results: the worker writes result/trace/report artifacts to object storage and returns `results_ref {artifact_id, schema_version, size, checksum}`; the Control Plane enforces ACLs, retention and deletion cascade. Downloads use short-lived signed URLs or an authenticated proxy, never public buckets. Artifact schemas are extensible so new metrics/traces can be added without protocol changes.

#### HTTP API

The Control Plane owns an OpenAPI 3.1 document generated from the same schema registry. HTTP is used for everything that is not live editing; WS is used for the live session. The API is versioned under `/v1`.

* `POST /v1/auth/login`, `POST /v1/auth/refresh`, `POST /v1/auth/logout`, `POST /v1/auth/revoke` - token lifecycle.
* `GET /v1/workspace`, `GET /v1/workspace/folders` - v1 single-organization/single-workspace folders (per-user). Multi-organization hierarchy is deferred.
* `GET /v1/models?limit=&cursor=&filter=owned|shared_with_me`, `POST /v1/models`, `GET /v1/models/{model_id}`, `PATCH /v1/models/{model_id}` (rename/metadata), `DELETE /v1/models/{model_id}` (moves to recycle bin). Owned files live in the user's workspace folders; shared files appear under `shared_with_me`.
* `GET /v1/ml-models?limit=&cursor=&filter=presets|owned|shared`, `GET /v1/ml-models/{ml_model_id}`, `GET /v1/ml-models/{ml_model_id}/versions/{ml_model_version}`, `POST /v1/ml-models/{ml_model_id}/fork`, `POST /v1/ml-models/{ml_model_id}/versions` - workspace-level ML model registry; built-in presets are immutable, personal edits/versions are owned copies.
* `GET /v1/recycle`, `POST /v1/recycle/{model_id}/restore`, `DELETE /v1/recycle/{model_id}` - recycle bin; deleted models restorable for 1 day, then purged.
* `POST /v1/models/{model_id}/import`, `GET /v1/models/{model_id}/export` - import/export `ModelFile` documents.
* `GET /v1/models/{model_id}/versions?limit=&cursor=`, `GET /v1/models/{model_id}/versions/{version_id}`, `POST /v1/models/{model_id}/versions/{version_id}/restore` - each successful explicit `save_model` creates an immutable saved version; autosave drafts never create versions. There is no per-model version cap beyond storage capacity; manual prune/soft-delete is available. Restore creates a new head, deletes any autosaved draft, notifies collaborators and reloads the live room (`model_restored`), applying the same rules as `reload_model` (`run_active` unless forced).
* `POST /v1/models/{model_id}/fork` - creates a new owned copy (`model_id`) in the caller's workspace, like copying a Google Drive file; does not rebind live rooms.
* `POST /v1/models/{model_id}/session` - join/create the live room; returns `session_id`, current owner `ws_url` (direct or stable gateway), single-use `session_ticket`, session metadata. Reconnect/owner change re-queries this endpoint for a fresh ticket and current `ws_url`.
* `GET /v1/models/{model_id}/runs?limit=&cursor=`, `GET /v1/runs/{run_id}`, `GET /v1/runs/{run_id}/results` - run listing/status/result download.
* `GET /v1/artifacts/{artifact_id}` - authorized/signed artifact download (exports, specs, results).
* `GET /v1/catalog?editor_kind=ml&catalog_version=1.5.2` - immutable catalog version with ETag / `catalog_version`; omitted version returns the current deployment catalog, while sessions serve their pinned `model_catalog_version`.
* `GET /v1/models/{model_id}/permissions`, `PUT /v1/models/{model_id}/permissions/{user_id}` - ACL management.
* `GET /health/live`, `GET /health/ready` - liveness and readiness.
* `POST` endpoints accept `Idempotency-Key`; list endpoints use `limit` + `cursor` pagination. Errors use RFC 7807 style with stable `code` matching the error taxonomy.
* Model delete while live: Control Plane moves the model to the recycle bin, publishes `model_deleted` to the owner Session Service; the room stops accepting mutations, cancels active runs, drains, and closes connections. The delete response returns `202` with a drain status if the room is still draining. Restore from recycle bin is possible for 1 day; after that the model, its saved versions, artifacts, drafts and related run data are purged.
* WS endpoint: `wss://.../ws/models/{model_id}`; auth via `session_ticket` in `hello` (not a subprotocol token).

#### Permissions, sharing and security

* v1 has two practical roles: model `owner` (the single owning user: share, delete/recycle, restore, fork) and `editor` (all collaborators joining through an authenticated share link; shared models appear under the collaborator's "shared with me"). Editors can mutate, save, reload, copy/paste, run and cancel; they can also fork their own copy into their workspace. `viewer` and `runner` roles are deferred. All collaborators are editors in v1; saved versions belong to the model file's global timeline, not per user.
* Permissions in `welcome` are a snapshot. The Session Service re-checks authorization for every command against a cached authoritative ACL keyed by `meta_version`; Control Plane push or cache refresh propagates revocation/role changes within 30s. If the authoritative store is unavailable, the session continues on the last-known ACL for a 60s grace window, then fails closed with `service_unavailable`/`permission_denied`.
* v1 tenancy: single organization, single region, no billing, no enterprise compliance/SSO; workspace = user folders. Server limits are tuning constants, not product quotas.
* No enterprise audit/compliance log in v1; keep basic operational security logs with credential redaction. The only sensitive data is user login credentials and private workfiles.
* Backend workers treat user graphs/config as untrusted input and enforce resource limits. Artifacts are isolated per model/user with ACLs, retention and deletion cascade. Downloads use short-lived signed URLs or an authenticated proxy.
* `permission_denied` details include `{action, required_role}`. `unauthorized` closes the connection after the error frame.

#### Observability

* Propagate a `trace_id` and correlation context across HTTP -> WS -> Session Service -> queue -> worker -> artifact download. Include `trace_id` in backend envelopes and logs.
* Per-session metrics: command rate, version rate, transaction journal size, projection fan-out size, snapshot bytes, replay bytes, queue depth, active connections, run states, shape-inference latency, evictions, autosave draft size, migration failures.
* Structured logs with redaction of auth tickets, resume tokens, artifact URLs and user secrets. Operational security logs are separate from debug logs; no enterprise audit/compliance retention in v1.

#### Schema repository and code generation

Protocols is a build-time repository/package, not a runtime service. Prefer a monorepo with workspace tooling or published protocol packages pinned in lockfiles; git submodules are not recommended.

Repository layout:
```
protocols/
  schemas/
    common.json
    frame.json
    commands/*.json
    events/*.json
    payloads/*.json
    snapshot.json
    catalog.json
    model_file.json
    simulation_spec.json
    results.json
    backend/*.json
  asyncapi.yaml
  openapi.yaml
  generated/python/
  generated/ts/
  examples/
  tests/
  conformance/
```
* Use JSON Schema 2020-12 with `$id` per schema and shared `$defs` for IDs, geometry, values, errors, envelopes, blocks/ports/connections, snapshot, catalog, `ModelFile`, run events and backend messages.
* Discriminated unions use `oneOf` with `const type`; add `discriminator` extension for OpenAPI/AsyncAPI tooling.
* Bundle schemas with `redocly bundle` or `json-schema-ref-parser` into one artifact for code generation.
* Generate Python Pydantic v2 models (`datamodel-code-generator`) and TypeScript types plus runtime validators (`json-schema-to-typescript` + `ajv` or `zod`). Do not hand-write both sides.
* Document WS channels, correlation (`request_id`, `parent_request_id`), direction and examples with AsyncAPI 3.0; document HTTP with OpenAPI 3.1. Both reference the same JSON Schema messages.
* CI: validate schemas, bundle, regenerate, `git diff --exit-code`, validate golden examples, roundtrip Python<->TS, fuzz malformed frames, and run the rule-semantics conformance fixtures against Python and TypeScript evaluators.
* Compatibility policy: `protocol_version` is semver negotiated in `hello`. Additive fields are minor and ignored by old readers; unknown event types are ignored; unknown command types return `unsupported_command`; breaking changes bump major and live under `v1/`, `v2/`. The server advertises its supported range and rejects unsupported clients with `unsupported_protocol_version`.
* Do not set `additionalProperties: false` on inbound commands/events if forward-compatible rolling deploys are required; strict validation can be a dev/test profile.
* Version axes are independent: `protocol_version`, `catalog_version`/`model_catalog_version`, block-type versions, `ModelFile.format_version`, `SimulationSpec.schema_version`, backend `protocol_version`, results `schema_version`.

#### Implementation strategy and ADRs

* Build a vertical slice first: one editor, a handful of block types, add/remove/transform/set-parameter/connect, two clients with optimistic UI, replay and snapshot, one backend run. Use it to validate semantics before freezing the protocol.
* Build a reference model of the command pipeline, transaction journal, projection function and conflict tiers. Add property-based tests for event application under permuted broadcast/optimistic orderings, randomized multi-client interleavings, crash/partition/lease-fencing/reconnect/replay, replay after rename/removal/reparent/ungroup, snapshot stream interruption, run attach/adoption, autosave draft/recovery/expiry/deletion, catalog lazy migration/failure, recycle-bin retention, clipboard ownership and 100k-block nested-model load tests. Schema roundtrip CI is necessary but not sufficient.
* Prototype the 100k-block snapshot/inference path with the real JSON encoding, outbound chunking and streaming algorithm before committing to the wire format. Inbound request chunking is intentionally out of v1; reconsider only if real large-selection edits exceed `max_frame_bytes`/`max_ids_per_command`.
* Record unresolved decisions as ADRs: session ownership/durability, conflict tiers, undo policy, client identity, catalog versioning/migration, reload/open model semantics, artifact access and tenancy. The decisions in this document are the current baseline; ADRs should supersede them explicitly when changed.
* Do a gap analysis and build an adapter/conformance suite against the existing simulation backend before assuming it matches the new worker protocol (idempotent submit, event dedup, heartbeats, cancellation, terminal acknowledgements, leases).

#### Confirmed product decisions (v1)

These replace the previous open assumptions:

* **Workload model**: workload is an explicit graph of workload-generator blocks on its own canvas, not a typed `WorkloadSpec` in `run_model`. v1 permits exactly one placed workload generator and it is active; additive/multiple generators are deferred. `RunConfig` in backend terms is the IR-compiled full `SimulationSpec`, never client-authored.
* **ML model registry**: ML models live in a separate workspace-level registry (not as a model-file root). Built-in ML presets are immutable and global; users create personal edited versions/copies. Software blocks reference pinned `(ml_model_id, ml_model_version)` entries, persisted in `ModelFile.ml_model_refs`.
* **Deployment**: deployment parameters are part of each software block instance; its config includes a declarative `initial_deployment` list referencing hardware blocks with `hardware_id`, `amount`, `max_users`, etc. No separate deployment entity; a Deployment view/mode may visualize placement.
* **Results**: v1 supports per-run results plus selecting two runs for basic side-by-side metric comparison; rich visual diff/heatmap/playback is later.
* **Draft recovery**: continuous owner-only autosave draft (not a version), retained 7 days and quietly deleted; explicit prompt on next owner open; deleted on model deletion or version restore. Option A (explicit-save-only recovery) remains a fallback only if autosave proves disproportionately expensive.
* **Catalog**: built-in presets only in v1, immutable retained executable catalog versions dropped only at zero references, automatic lazy migration on open/import with a migration report; migration failure aborts opening with an error. Future GUI block creator for custom hardware/ML model blocks only.
* **Large selections**: no inbound request chunking and no server-side selection reference in v1; ~1000 blocks per canvas, 100k blocks per model via nested composite nodes.
* **Saved versions**: every explicit `save_model` creates an immutable version (autosave does not); restore creates a new head and reloads the room; no per-model version cap beyond storage and no automatic pruning in v1. UI is file-manager style: versions list, restore, fork; visual diff later.
* **Conflict/undo UX**: no conflict panel and no confirmation dialogs. `state_conflict` is reconciled silently inline (a toast/report is enough); overlapping edits use first-touch ownership (first committed edit wins, later stale overlapping operation silently reverts); undo touches only the client's own delta.
* **Workspace/sharing**: like Google Drive: model file owned by one user; shared files appear under "shared with me"; another user can fork/copy into their own workspace; shared editors see one file and one global saved-version timeline.
* **Snapshot streams**: exclusive on a connection; other outbound frames queue until `snapshot_end`; loading state/skeleton is enough, no progress indicator required.
* **Reconnect**: client re-queries `POST /v1/models/{model_id}/session` for fresh ticket and current owner `ws_url` (stable gateway optional); target <5s; endpoint failure shows an error and user reloads/retries.
* **Authorization availability**: revocation/role change within 30s; 60s last-known-ACL grace window during authoritative-store outage, then fail closed.
* **Collaboration/roles**: authenticated share link grants editor access; all collaborators are editors in v1; `viewer`/`runner` deferred.
* **Tenancy/retention**: single organization/region, no billing; recycled models restorable for 1 day; no enterprise compliance/SSO/audit log in v1.

#### Protocol decisions made in this revision

* Runtime roles: Frontend (CDN SPA), Session Service (live editing), Simulation Workers (DES), Control Plane/Model Service (HTTP, metadata, auth, persistence, artifacts, catalog, sharing, recycle bin, run registry), Protocols (build-time schemas), Platform (deployment).
* Session Service owns live Model State; Client Projection is the frontend copy; SimulationSpec is the compiled run snapshot.
* Rooms are keyed by `model_id`, owned by one Session Service lease, checkpointed/journaled, and drained gracefully.
* Transactions are journals over live Model State with copy-on-write, not deep copies.
* Delivery is per-connection projection of committed transactions, including derived ancestor summaries and empty-scope version-advancing frames.
* `applied_version` is contiguous; `welcome.version` never advances it.
* `client_id` is stable across reconnect; `connection_id` is transport-only; two tabs are distinct clients.
* Catalog is executable behavior from a built-in block SDK, pinned per model/session and saved in `ModelFile`; v1 is built-in presets only, with architecture reserved for a future GUI block creator for custom hardware/ML model blocks.
* `reload_model` reloads the current room; `open_model` is a Control Plane HTTP operation; `save_model` never changes room identity; forking is HTTP.
* Model metadata writes go through the Control Plane; the live room receives metadata events.
* `state_conflict` is reconciled inline from `details.conflicts`; `protocol_error` does not auto-resync; `duplicate_request` uses `get_events_since`.
* Undo is local-delta; overlapping conflicts use first-touch ownership (first committed edit owns the entity/field, later stale overlapping operation silently reconciles to server state; no confirmation dialogs); restores IDs/names with collision handling and survives reconnect while the session lives.
* Run flow is `queued -> compiling -> validating -> running -> completed | failed | cancelled | rejected`; compilation is off the session actor; `run_started` is emitted only when the worker starts; terminal events carry `run_seq` and require `run_terminal_ack`; run registry, backend leases and `owner_lease_generation` fencing are durable; specs and results are artifact references.
* Durability is WAL-before-ack with lease-generation fencing; dirty rooms continuously autosave an owner-only draft, retained for `recovery_ttl` (7 days), quietly deleted, and removed on model deletion or saved-version restore. Explicit saves create immutable versions; autosave does not.
* Catalog versions are immutable manifests with retained executable plugin bundles; retained until zero live/saved references; automatic lazy migration on open/import with a report; migration failure aborts opening with an error.
* Product editors/roots: model files have three roots (software, hardware, workload); the optional ML Model Editor edits the separate workspace-level ML model registry, not a model-file root; deployment config is part of software block instances; Results is the post-run view. Workload is an explicit graph with exactly one placed generator block in v1, not a `WorkloadSpec` in `run_model`.
* ML model registry: immutable built-in presets plus personal edited/versioned copies; software blocks reference pinned `(ml_model_id, ml_model_version)`; `ModelFile.ml_model_refs` pins them for reproducibility; unavailable registry versions fail load.
* Workspace/sharing follows Google Drive: file owned by one user; shared files appear under `shared_with_me`; fork creates a new owned copy; saved versions belong to the model file.
* Results tab supports per-run inspection and basic two-run metric comparison; rich visual diff/heatmap/playback deferred.
* Conflict/undo: first-touch ownership resolves overlapping edits; `state_conflict` is silently reconciled inline with no confirmation dialogs; undo touches only the client's own delta.
* Mutating/lifecycle commands use client `operation_id` idempotency keys retained for the session lifetime; `save_model` is asynchronous (`save_started`/`model_saved`/`save_failed`); clipboards enforce owner `client_id`.
* Snapshot streams are exclusive on a connection and use the normal frame envelope; `model_reloaded` is the first section of the same streamed logical frame; replay emits an entry for every version including empty projections and carries current `model_meta`.
* References have `add_reference`/`remove_reference` commands and events; `move_blocks` rebuilds subsystem boundaries and validates references; `SystemInput`/`SystemOutput` are reserved boundary block types.
* Snapshots are exclusive streamed sections using the normal envelope; replay is byte-capped and emits an entry per version; history/undo/clipboard are byte-bounded; inbound frames are capped, with no inbound request chunking or server-side selection reference in v1.
* Domains are derived state with overrides and stable fingerprints; cross-editor references have integrity validation; `move_blocks` is a first-class command.
* Persistence uses a separate `ModelFile` schema, not the wire snapshot.
* Auth uses a single-use session-bound ticket in `hello`; `resume_token` reattaches `client_id`.
* Permissions are re-checked per command; v1 collaborators are all editors via authenticated share link (owner/editor split, viewer/runner deferred); revocation propagates within 30s with a 60s last-known-ACL grace, then fail closed; single org/region, no billing, no enterprise audit log; observability remains first-class.
* Reconnect uses Control Plane re-query of `POST /v1/models/{model_id}/session` for a fresh ticket/current owner `ws_url` (stable gateway optional), target <5s; failure shows an error and user reloads.
* Model deletion moves to recycle bin for 1 day; versions have no per-model cap beyond storage and no automatic pruning in v1.
* Protocols is build-time; generated packages are versioned and drift-checked in CI.
