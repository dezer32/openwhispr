# Chat, AI providers and the reasoning service

Part of the OpenWhispr technical reference. The map of all documents is in the root `CLAUDE.md`.

## Services

- **ReasoningService.ts**: AI processing for agent-addressed commands
  - Each streaming call takes the caller's `AbortSignal` and owns its controller and cloud request id, so streams run concurrently and starting or cancelling one never touches another. `cancelAllRequests()` (dictation cancel, in the dictation window's instance) aborts all of them. An aborted stream ends with `finishReason: "abort"`, which the chat engine saves as a stopped turn, never as an answer
  - Detects when user addresses their named agent and removes the agent name from final output
  - Provider implementations live in a registry at `src/services/ai/inferenceProviders/index.ts` covering 8 providers (`anthropic`, `enterprise`, `gemini`, `groq`, `lan`, `local`, `openai`, `openwhispr`), each implementing the `InferenceProvider` interface from `types.ts`; workspace-managed Anthropic routes through `enterprise` and the main-process authenticated relay (`/api/workspaces/:id/enterprise-providers/anthropic/messages`) while personal BYOK Anthropic continues through `anthropic`
  - Per-scope LLM config: 5 scopes (`dictationCleanup`, `dictationAgent`, `noteFormatting`, `chatIntelligence`, `dictationTranslation`) defined in `src/config/inferenceScopes.ts`
  - `selectResolvedLLMConfig(state, scope)` in `settingsStore.ts` resolves provider/model per scope with fallback chains

## Agent Naming System

- User names their agent during onboarding
- Name stored in localStorage and database
- ReasoningService detects "Hey [AgentName]" patterns
- Standalone wake-word commands go to the agent window (the address is stripped first, `stripAgentAddress`); a highlighted selection is edited in place by the dictation agent
- Supports multiple AI providers (all models defined in `src/models/modelRegistryData.json`):
  - **OpenAI** (Responses API):
    - GPT-6.3 Astra (`gpt-6.3-astra`) - Latest Astra model for complex coding, visual design, and research, 1M context
    - GPT-6.2 Astra (`gpt-6.2-astra`) - Astra model for coding, computer use, and research, 1M context
    - GPT-6 Astra (`gpt-6-astra`) - Previous Astra flagship for coding, computer use, and research, 1M context
    - GPT-6.1 Sol (`gpt-6.1-sol`) - Near-Astra capability at lower cost, 1M context
    - GPT-6 Luna (`gpt-6-luna`) - Fastest, lowest-cost GPT-6, 1M context
    - GPT-5.6 Series (`gpt-5.6-sol`, `gpt-5.6-terra`, `gpt-5.6-luna`) - Flagship, balanced, and fastest tiers
    - GPT-5.5 (`gpt-5.5`) - Frontier model for complex reasoning, 1M context
    - GPT-5.2 (`gpt-5.2`) - Strong reasoning model
    - GPT-5 Mini (`gpt-5-mini`), GPT-5 Nano (`gpt-5-nano`), GPT-4.1 and GPT-4.1 Mini (`gpt-4.1`, `gpt-4.1-mini`) - legacy. GPT-4.1 Nano was shut down on 2026-10-23; `retiredCloudModels.ts` moves it to GPT-6 Luna
    - GPT-5 and newer reject `temperature`, so their registry entries carry `supportsTemperature: false`
  - **Anthropic** (Via IPC bridge to avoid CORS):
    - Claude Fable 5.1 (`claude-fable-5-1`) - Most capable Claude model, Mythos-class, 1M context
    - Claude Fable 5 (`claude-fable-5`) - Previous Mythos-class flagship, 1M context
    - Claude Opus 5.6 (`claude-opus-5-6`) - Latest Opus model for complex reasoning, 1M context
    - Claude Opus 5.5 (`claude-opus-5-5`) - Opus model for complex reasoning, 1M context
    - Claude Sonnet 5.6 (`claude-sonnet-5-6`) - Latest Sonnet: fast and capable for everyday work, 1M context
    - Claude Sonnet 5.5 (`claude-sonnet-5-5`) - Fast and capable for everyday work, 1M context
    - Claude Haiku 5.5 (`claude-haiku-5-5`) - Fastest, lowest-cost Claude model, 1M context
    - Claude Sonnet 5 (`claude-sonnet-5`) - Fast, capable agentic model at lower cost
    - Claude Sonnet 4.6 (`claude-sonnet-4-6`) - Balanced performance
    - Claude Haiku 4.5 (`claude-haiku-4-5`) - Fast with near-frontier intelligence
    - Claude Opus 5 (`claude-opus-5`) - Previous Opus flagship, 1M context
    - Claude Opus 4.8 (`claude-opus-4-8`) - Powerful Opus model tuned for honesty and reliability, 1M context
    - Claude Opus 4.7 (`claude-opus-4-7`) - Powerful Opus model, 1M context
    - Claude Opus 4.6 (`claude-opus-4-6`) - Previous Opus generation, 1M context
    - Claude Sonnet 4.5 (`claude-sonnet-4-5`) - Previous Sonnet generation (legacy)
    - Claude Opus 4.5 (`claude-opus-4-5`) - Earlier Opus model
    - Models from Opus 4.7 onward (including the 5.5 generation) reject `temperature` (`supportsTemperature: false`). The Anthropic IPC bridge sends `thinking` only to turn it off when `disableThinking` is true, taking the value from the model's catalog entry (`thinkingOff`, read in main; models without it, which can't turn thinking off or don't think unasked, get no field), and then strips from the reply a leading `<thinking>` block the model leaks (a reply that is only that block fails as empty). Settings shows the thinking toggle for a model with `thinkingOff` (`offersThinkingToggle`). Anthropic entries never carry `supportsThinking`, which a 1.12.0 reader would keep without a bridge to honor it. The AI SDK chat path doesn't send `thinking`, so Chat shows no toggle for Anthropic, and in Voice Assistant it reaches selection edits only, not conversations
  - **Google Gemini** (Direct API integration):
    - Gemini 3.6 Flash (`gemini-3.6-flash`) - Fast, high-capability Gemini model
    - Gemini 3.8 Flash (`gemini-3.8-flash`) - Most capable Flash model
    - Gemini 4 Argon (`gemini-4-argon`) - Google's frontier reasoning model
    - Gemini 3.5 Flash (`gemini-3.5-flash`) - legacy; Google now routes it to 3.6 Flash
    - Gemini 3.5 Flash Lite (`gemini-3.5-flash-lite`) - Fastest, most cost-effective 3.5 model
    - Gemini 3.1 Pro (`gemini-3.1-pro-preview`) - Next-gen flagship model for complex reasoning
    - 3.8 Flash, 4 Argon and 3.1 Pro reject the `minimal` thinking level, so suppressed thinking sends `low` (`gemini-no-minimal` in `modelFamilyConstraints.ts`, plus the native provider's per-model table)
    - Gemini 3.1 Flash Lite (`gemini-3.1-flash-lite`) - Frontier-class performance at low cost. It thinks, and requests that aren't streamed pin it to `minimal` unless a reasoning effort is picked; it has no `supportsThinking` flag, so Settings shows the effort picker rather than the thinking toggle
    - Gemini 3 Flash (`gemini-3-flash-preview`) - Ultra-fast, high-capability next-gen model
    - Gemini 2.5 Flash Lite (`gemini-2.5-flash-lite`) - Lowest latency and cost (retired for new API keys; kept for existing ones)
    - Gemma 4 (`gemma-4-31b-it`, `gemma-4-26b-a4b-it`) - Google's open Gemma 4 models served through the Gemini API
  - **Local**: GGUF models via llama.cpp (Qwen, Llama, Mistral, GPT-OSS)

## API Integrations and Updates

**OpenAI Responses API**:

- Migrated from Chat Completions to new Responses API
- Endpoint: `https://api.openai.com/v1/responses`
- Simplified request format with `input` array instead of `messages`
- New response format with `output` array containing typed items
- Automatic handling of GPT-5 and o-series model requirements
- No temperature parameter for newer models (GPT-5, o-series)

**Anthropic Integration**:

- Routes through IPC handler to avoid CORS issues in renderer process
- Uses main process for API calls with proper error handling
- Model IDs use alias format (e.g., `claude-sonnet-4-6` not date-suffixed versions)

**Gemini Integration**:

- Direct API calls from renderer process
- Increased token limits for Gemini 3.1 Pro (2000 minimum)
- Proper handling of thinking process in responses
- Error handling for MAX_TOKENS finish reason

**API Key Persistence**:

- All API keys now properly persist to `.env` file
- Keys stored in environment variables and reloaded on app start
- Centralized `saveAllKeysToEnvFile()` method ensures consistency

## Main Chat Background Turns

Control Panel → Chat answers outlive the view: leaving it, switching conversation or pressing New chat doesn't stop a turn, and conversations answer at the same time. Note, container and agent window chats still cancel when left. Turns don't survive quitting, a reload or a renderer crash.

- **Engine**: `components/chat/chatTurnEngine.ts` is the turn without React (context, tools, streaming, persistence, errors). `useChatStreaming` wraps one engine per surface and cancels on unmount, and replaces it on an account or credential change (`subscribeAuthBoundary`), so a turn from before writes nothing after it; the store creates one per send
- **Store**: `stores/chatTurnStore.ts` keeps one entry per live or unseen turn (`conversation:<id>`, or `submission:<id>` until its row exists), the selection, the drafts and New chat's skills. `startChatSend` reserves the entry synchronously, creates the row (`createAgentConversation`, never moving a newer selection) and writes through the bound id. Only the composer clears a draft; a starter card or skill draft leaves typed text alone, and a refused send adds its text back (`returnChatDraft`). New chat keeps its draft and clears its skill
- **Stop**: applies to the conversation on screen. The partial answer (text not yet flushed included) and its tool steps stay on screen (`settling` until the engine finishes, so the view takes them whole), are saved as a stopped reply (the store's engine runs the agent chat, `allowInteractions`, which saves the reply when its turn starts, so a turn stopped before it said anything keeps an empty stopped reply), and reach the next turn's history; a tool still running ends `stopped` and reads "outcome not recorded". A card that commits after the view took the turn still marks its call there (`takeCompletedChatTurn` hands that chat the turn's later writes), so a retry from that chat says it was sent earlier; after a newer turn in the same chat, or leaving and coming back first, the mark is only in the database until the conversation is opened again. Stop during creation returns the question to the composer and deletes the empty row. Deleting a conversation cancels its turn; archiving doesn't
- **View**: `useMainChatSession` validates every open through the conversation's claim (`claimAgentConversation`, else `getAgentConversation`): a deleted row picked from the list takes the user back to the chat they were in ("This chat is no longer available"), a restored deleted row lands on New chat, either cancels its turn, and a restored archived row lands on New chat and leaves it running. A row the store just created validates in the background (`createdSelectionToken`), so its message and the composer's focus stay. The composer is never disabled, only `sendDisabled`. A finished entry stays until its conversation opens, which keeps message ids (approval cards) and unsaved errors; clicking the open conversation does nothing. The hook selects only what its conversation shows, so another turn's chunks don't re-render the view
- **Other windows**: main lets one renderer at a time run a conversation's turn or answer its question (`claim-agent-conversation`; the agent window, a note's chat and the main chat each claim). The main chat claims for each turn (`claimChatConversation`, released when it ends) and while a restored question waits. A conversation another window holds opens as saved, its question answerable only there, and reloads once that window lets go (`agent-conversation-released`); a send to it is refused ("This chat is busy"), its text back in the composer. A send also takes the conversation as it is saved now, so turns another window ran meanwhile are in its history
- **Sidebar**: `ConversationItem` swaps the timestamp for a spinner while a turn runs. Chat shows a dot while one of its turns waits on the user's answer to a card and another view is open (`useChatNeedsAttention`). `listRevision` refreshes `ConversationList` silently once it has been shown
- **Notes**: a turn keeps the `openNote` of the render it was sent from (`useSourceNote`), so switching chats right after sending still sends the note. A conversation opened in a note's docked chat while answering shows live there (`useEmbeddedChat`) and can be stopped but can't start a second turn; once it ends, the docked chat takes its outcome from the store
- **Accounts and policy**: `resetForAccountChange` clears everything and fences late callbacks. It runs through `prepareChatAccountScope` before `setActiveAccountScope`, at the start of sign-out, account deletion, an invitation's account switch and Reset app data, and when main clears the scope (`subscribeChatAccountScope`; a guest's null scope is ignored). Chats are read per account (see `database.js`), so `ConversationList` also reloads on every scope broadcast: a launch that restored no scope learns its first one with no account generation change. The agent window stays open across an account or credential change (`subscribeAuthBoundary`) on a new chat, with its take, draft, picked skill and chat switcher list dropped. `subscribeChatPolicy` cancels every turn whenever `isAgentAllowed` is false, which includes `loading` and `error`
- **Local models**: chat talks to llama-server's port directly, so only `/slots` shows it's generating. A restart for another model or a bigger window waits while the server is busy, up to the caller's `busyWaitMs` (see `llamaServer.js`), and then throws `LOCAL_MODEL_BUSY`, leaving the answer running. A settings-driven stop waits with no limit (`stopWhenIdle`), and a later need cancels it

## Modules

- **llmRequestTimeout.js**: Deadlines for AI requests. OpenWhispr Cloud (`cloud-reason`) has its own by `purpose` (`getCloudReasonTimeoutSeconds`): 30 s for dictation cleanup, 100 s for the assistant and translation, 250 s for note summaries, just past the API's own 240 s limit. A caller overrides it with `timeoutSeconds` (rewrites 100 s, note titles 30 s). A deadline under the API's limit is sent as `X-OpenWhispr-Client-Timeout-Ms`, so the API leaves its fallback model part of it
