# Local models, semantic search and the ONNX worker

Part of the OpenWhispr technical reference. The map of all documents is in the root `CLAUDE.md`.

## ONNX utility process

- ONNX Utility Process: hosts the `onnxruntime-node` inference for text and speaker embeddings, and computes the speaker model's fbank features in JS. Lazy-spawned on first use via `src/helpers/onnxWorkerClient.js` → `src/workers/onnxWorker.js`. Native crashes (e.g., ORT `bad_alloc`) confine to the worker; main process rejects in-flight requests, waits out a backoff, and respawns the worker on the next request (never eagerly, so a crash can't leave an empty worker running). A request that times out kills the worker so it respawns the same way; the embedding clients reload their sessions on the new worker. Exits once idle with no session loaded (`releaseIfIdle`, called after semantic search releases its model and after `speakerEmbeddings.js` unloads the speaker model 5 minutes after its last extract). Each session's calls are serialized in the worker, so an unload never releases a session mid-inference. Stopped in `will-quit`.

## Local Semantic Search (Qdrant + MiniLM)

Offline semantic search that finds notes by meaning, not just keywords. Used by the AI agent's `search_notes` tool. Its resources are lazy (#2143): Qdrant and the embedding model start on the first semantic search (or the first vector write while the index is active), the embedding model downloads on that first activation if missing, and everything is released after 5 minutes idle. While asleep, keyword FTS5 serves searches and note changes are journaled in SQLite.

**Architecture**:

- **Qdrant sidecar**: Rust binary spawned as child process (`qdrantManager.js`), port 6333–6350
- **Embedding model**: `all-MiniLM-L6-v2` via ONNX Runtime (`localEmbeddings.js`), 384-dim vectors
- **Vector index**: Qdrant collection management (`vectorIndex.js`), cosine distance
- **Lifecycle owner**: `semanticSearchLifecycle.js` — the only caller that starts or stops Qdrant, the embedding model and the collection
- **Hybrid search**: FTS5 + Qdrant in parallel → Reciprocal Rank Fusion (K=60) with 0.3 cosine score threshold

**Pipeline**:

1. App launches → nothing starts. The first `db-semantic-search-notes` call activates the lifecycle: embedding model downloaded if missing (~22MB) → Qdrant binary starts → collection ensured → the journal is drained. A cold search does not wait: it answers with FTS5 results while activation runs in the background. An existing collection serves searches while the journal drains; a newly created one waits until that activation's drain finishes. A journal row whose upsert keeps failing is parked after three failed attempts, so one bad note never blocks the rest of the index
2. Note create/update/delete → SQLite write → triggers journal the note id in `pending_vector_changes` → `IPCHandlers.notifyVectorChanges()` wakes an already-active index to drain the journal; an idle index drains it on its next activation
3. Agent searches → `db-semantic-search-notes` IPC → parallel FTS5 + vector search → RRF merge → ranked results
4. 5 minutes without a search or write → Qdrant is stopped and the embedding session released; FTS5 keeps serving

**Search fallback chain** (in `searchNotesTool.ts`): cloud → local semantic → FTS5 keyword, matching main. Cloud search requires sign-in and Cloud Backup, ranks one request scoped to authorized teamspaces and owner-only Private workspace placement, and falls back on empty results or failure. Folder-pinned searches stay local; Private cloud-only results protect the conversation before exposure.

**Storage**:

- Qdrant data: `~/.cache/openwhispr/qdrant-data/` (`qdrant-data-dev/` in development)
- Qdrant binary: `resources/bin/qdrant-{platform}-{arch}` (bundled — downloaded during `prebuild` / `predev:main`)
- Embedding model: `~/.cache/openwhispr/embedding-models/all-MiniLM-L6-v2/` (downloaded on the first semantic search)
- Change journal: `pending_vector_changes` table in the notes SQLite database, maintained by triggers

**Dependencies**: `@qdrant/js-client-rest`, `onnxruntime-node`

**Dev setup**: The Qdrant binary downloads automatically via `predev`/`prestart`. The embedding model downloads on the first semantic search. To manually download: `npm run download:qdrant` and `npm run download:embedding-model`.

## Modules

- **localModelPolicyGate.js**: Main-process authorization for workspace allow lists of local models (`transcription`/`llm.allowedLocalModels`; `null` allows all, `[]` none). Every manager in `ipcHandlers.js`'s gate setup gets `localModelPolicy`; a new local engine or server must be added there, or it runs unenforced. `runLocalModelOperation` holds a lease across nested calls (`AsyncLocalStorage`), rechecked before network transfer, native load and inference, and when a result is delivered. Decisions reuse `policyRules.ts`. A held verdict answers at once and refreshes behind it, so a slow network never holds up dictation; only an identity with no verdict waits. A token change refuses new work until its verdict lands, while running work and loaded servers keep theirs (`retained`); `cancelJobs` ends work on an account switch or sign-out, and an unresolved verdict never stops anything. Under a guest or unmanaged verdict a blank model means the engine's default; only a managed policy refuses it. Refusals carry `POLICY_MODEL_BLOCKED`, `POLICY_LOCAL_MODE_BLOCKED`, `POLICY_APP_VERSION_BLOCKED` or `POLICY_UNRESOLVABLE` and are terminal: no retry, no fallback to another engine or the cloud. Transfers keep `createDownloadSignal`'s plain signal, which `bindLocalModelDownload` connects to the lease. In the renderer, `selectPolicyEffectiveSettings` leaves a blocked selection inert (`policyBlockedLocalScopes`) without touching the saved preference, and Local turned off moves the member to an allowed mode
- **qdrantManager.js**: Qdrant vector DB sidecar process lifecycle (spawn, health check, shutdown)
- **semanticSearchLifecycle.js**: Single owner of the semantic search resources — starts Qdrant and the embedding model on demand, drains the SQLite change journal, and releases both after 5 minutes idle
- **llamaServer.js**: The one shared llama-server, holding one model. A start that needs a restart (another model, a bigger context, a different drafter) never cuts off work: it waits while `/slots` reports a slot processing (a read that times out counts as busy, since the server answers between batches; a failed read doesn't), while main has an inference in flight, or for 1 s after a caller was told the server is ready, since the renderer connects to the port itself. The wait stays outside `startupPromise`, so the running model keeps serving. `busyWaitMs` is the deadline (default 60 s; dictation 2 s via `processWithReasoningModel`; pre-warm 0), also covering a wait on another model's load, and running out throws `LOCAL_MODEL_BUSY` with the server untouched, so cleanup falls back to the raw transcript. A caller that gives up ends its wait without swapping its model in (`signal`, `LOCAL_MODEL_CANCELLED`): a note action's cancel reaches it through `localReasoningBridge.cancel`, and Esc in chat through `llama-server-cancel-start`. A policy revoke ends a waiting start the same way and stops only a server that is, or is becoming, the revoked model, never the one answering. A `/slots` read that a handoff or a main-side request overtook counts as busy. Explicit `stop()` calls don't wait. Local chat turns ask main for the server before every request (`localServerFetch.ts`), since a model swapped in during a tool step usually reuses the port
- **localEmbeddings.js**: Local text embedding via ONNX Runtime + all-MiniLM-L6-v2 (384-dim vectors)
- **vectorIndex.js**: Qdrant collection management — upsert, delete, search
