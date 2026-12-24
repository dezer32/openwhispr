# Speech-to-text and the dictation audio pipeline

Part of the OpenWhispr technical reference. The map of all documents is in the root `CLAUDE.md`.

## FFmpeg Integration

FFmpeg is bundled with the app and doesn't require system installation:

```javascript
// FFmpeg is unpacked from ASAR to app.asar.unpacked/node_modules/ffmpeg-static/
```

## Audio Recording Flow

1. User presses hotkey → MediaRecorder starts
2. Audio chunks collected in array
3. User presses hotkey again → Recording stops
4. Blob created from chunks → Converted to ArrayBuffer
5. Sent via IPC
6. Main process writes to temporary file
7. whisper.cpp processes file → Result sent back
8. Temporary file deleted

For offline local engines (whisper.cpp, Parakeet/Orukeet, Cohere) the renderer also keeps a 16 kHz mono PCM copy of the same stream from the moment the mic opens (`pcmTap.js`, pre-roll included, capped at 4 minutes) and sends that WAV instead of the WebM, so no FFmpeg decode runs after stop; the WebM still goes to history and remains the fallback for cloud providers and long recordings.

The capture is stereo (`TRANSCRIPTION_AUDIO_CONSTRAINTS` asks for `channelCount: 2`, #472) and the `pcm-streaming-processor` worklet reads only its first channel, so every node running it (this tap, the local preview and online-model streaming commit, and managed streaming dictation) is created with `{ channelCount: 1, channelCountMode: "explicit" }`: Web Audio mixes both channels down, as FFmpeg's `-ac 1` does on the batch path, and a mic that carries the voice on its right channel isn't streamed as silence.

## whisper.cpp Integration

- **whisper.js**: Native binary wrapper for local transcription
  - Bundled binaries in `resources/bin/whisper-cpp-{platform}-{arch}`
  - Falls back to system installation (`brew install whisper-cpp`)
  - GGML model downloads from HuggingFace
  - Models stored in `~/.cache/openwhispr/whisper-models/`

## NVIDIA Parakeet Integration (via sherpa-onnx)

- **parakeet.js**: Model management for NVIDIA Parakeet ASR models
  - Uses sherpa-onnx runtime for cross-platform ONNX inference
  - Bundled binaries in `resources/bin/sherpa-onnx-{platform}-{arch}`
  - Windows: the bundled ONNX Runtime ships as `ow-onnxrt.dll`, not `onnxruntime.dll`. `scripts/download-sherpa-onnx.js` renames it and rewrites the import tables of every sherpa image (`scripts/lib/pe-imports.js`) because Windows 11 ships an older `onnxruntime.dll` in System32 and some loader configurations resolve the bare name to that copy (#2054). `afterPack.js` fails the Windows build if `onnxruntime.dll` is present or `ow-onnxrt.dll` is missing
  - Uses the upstream `-no-tts` archives and bundles only the three executables plus ONNX Runtime. The TTS builds statically link espeak-ng (GPL-3.0) into `sherpa-onnx-c-api`, and nothing here loads the sherpa C/C++ API libraries, so this bundle leaves them out
  - INT8 quantized models for efficient CPU inference
  - Models stored in `~/.cache/openwhispr/parakeet-models/`
  - Server pre-warming on startup when `LOCAL_TRANSCRIPTION_PROVIDER=nvidia` is set
  - Provider preference persisted to `.env` via `saveAllKeysToEnvFile()` on server start/stop

- **Available Models**:
  - `parakeet-tdt-0.6b-v3`: Multilingual (25 languages), ~680MB
  - `parakeet-unified-en-0.6b`: English-only, ~631MB, state-of-the-art EN accuracy (5.91% avg WER on Open ASR Leaderboard)
  - `parakeet-tdt-110m-en`: English-only, ~136MB, lightweight TDT transducer with punctuation for low-end machines
  - `nemotron-speech-streaming-en-0.6b`: English-only, ~632MB, cache-aware streaming FastConformer (`"runtime": "online"` in the registry)
  - `nemotron-3.5-asr-streaming-0.6b`: Multilingual (15 transcription-ready languages, auto detection), ~650MB, cache-aware streaming FastConformer (`"runtime": "online"`)
  - `cohere-transcribe-03-2026`: Multilingual (14 languages, NO auto detection — one language per server start), ~1.7GB download / ~2.7GB on disk, Conformer encoder-decoder (`"modelType": "cohere-transcribe"`), most accurate local model (5.42% avg WER). Exposed as the `"cohere"` local provider in settings/UI but served by the same ParakeetManager/sherpa-onnx offline WS server; the dictation language is part of the server identity, so changing it restarts the server. Segments long audio at 30s (model max ~35s)

- **Runtimes**: Models are `offline` (default) or `online` per their registry `runtime` field. Offline models use the bundled `sherpa-onnx-ws-{platform}-{arch}` (offline websocket server); online models use `sherpa-onnx-online-ws-{platform}-{arch}` (online websocket server). Both are downloaded by `scripts/download-sherpa-onnx.js`. Partial/final JSON results are merged by `parakeetWsResult.js`.

- **Streaming Commit (online models)**: For online-runtime models, dictation streams worklet PCM to a persistent websocket stream during capture (regardless of the preview toggle) and commits the flushed text at stop as the final transcript — no second decode of the recording. The stop flush is truncation-aware (`finish()` extends its deadline while results keep arriving and flags `truncated`); anything but a clean flush falls back to the record-then-transcribe path (`transcribe-local-parakeet`), which for online models decodes the whole recording over a single stream (no 15s segmentation; segments only bound memory for very long files).

- **Live Transcription Preview**: When the preview toggle is on and an online-runtime model is selected, the preview shares the streaming-commit websocket: partial results update the preview window live (replacing text via `showTranscriptionPreview`). Offline models keep the 1.5s buffered-chunk path (appending via `appendTranscriptionPreview`). If the stream can't start or dies mid-dictation, the preview falls back to the chunked path and the final transcript falls back to the full decode. Tests: `test/helpers/parakeetOnlineStream.test.js` (mock websocket server).

- **Download URLs**: Models from sherpa-onnx ASR models release on GitHub

## Local Whisper Models (GGML format)

Models stored in `~/.cache/openwhispr/whisper-models/`:

- tiny: ~75MB (fastest, lowest quality)
- base: ~142MB (recommended balance)
- small: ~466MB (better quality)
- medium: ~1.5GB (high quality)
- large: ~3GB (best quality)
- turbo: ~1.6GB (fast with good quality)
- large-q5 / turbo-q5: ~1.1GB / ~574MB (the same models quantized to q5_0)

## Language Support

76 languages supported, defined in `src/config/languageRegistry.json` and read through
`src/utils/languageSupport.ts`:

- Each entry has a language code (ISO 639-1, ISO 639-3 where no two-letter code exists, or a
  regional tag such as `zh-CN`), label, flag, and per-engine support flags
  (`whisper`, `parakeet`, `assemblyai`) — 68 Whisper, 26 Parakeet, 7 AssemblyAI. Eight Indian
  languages (`brx`, `doi`, `kok`, `ks`, `mai`, `mni`, `or`, `sat`) carry `sttProviders: ["sarvam"]`:
  only Sarvam transcribes them, so every other cloud provider, OpenWhispr Cloud included, leaves the
  hint out and detects the language (`getProviderLanguageHint` in batch routes, the proxied dictation
  payload, streaming dictation and Note Recording options; `getCloudTranscriptionLanguageHint` for
  Cloud). Local engines keep their own fallback: Whisper detects, Cohere falls back to English
- "auto" is a 77th entry for automatic detection
- Passed to whisper.cpp via -l parameter

## Custom Dictionary

Improve transcription accuracy for specific words, names, or technical terms:

**How it works**:

- User adds words/phrases through Settings → Custom Dictionary
- Words stored as JSON array in localStorage (`customDictionary` key)
- On transcription, words are joined and passed as `prompt` parameter to Whisper
- Works with both local whisper.cpp and cloud OpenAI Whisper API
- Local sherpa-onnx models with a measured hotword score (only Orukeet so far, `src/utils/sherpaHotwords.js`) get up to 100 dictionary words as sherpa hotwords instead, personal words first; other Parakeet and Cohere models ignore the dictionary

**Implementation**:

- `src/hooks/useSettings.ts`: Manages `customDictionary` state
- `src/components/SettingsPage.tsx`: UI for adding/removing dictionary words
- `src/helpers/audioManager.js`: Reads dictionary and adds to transcription options
- `src/helpers/whisperServer.js`: Includes dictionary as `prompt` in API request

**Whisper Prompt Parameter**:

- Whisper uses the prompt as context/hints for transcription
- Words in the prompt are more likely to be recognized correctly
- Useful for: uncommon names, technical jargon, brand names, domain-specific terms

## Modules

- **audioManager.js**: Handles audio device management
- **assemblyAiDictation.js**: AssemblyAI's Dictation API (BYOK model `dictation`), the one batch model on a realtime-only provider (`isStreamingOnlySelection` in `transcriptionRoute.ts`). `transcribeWithAssemblyAiDictation` posts a finished recording to `dictation.assemblyai.com/v1/transcribe` (raw key, the dictionary as `keyterms_prompt`, the language only when it is one of the API's 32) and returns the verbatim `text` plus `cleanedText`, the provider's own rewrite, absent when only the rewrite failed. The dictation proxy (`proxy-assemblyai-transcription`), `retry-transcription` and the voice-take file handler all call it; voice takes keep the verbatim text. All three paths require workspace permission for AssemblyAI transcription and LLM inference before upload, including verbatim voice takes. An enforced enterprise cleanup provider also blocks upload. The rewrite replaces the app's cleanup pass only under `providerCleanupStandsIn` (`dictationRouting.js`): cleanup on, no managed cleanup selected, and no custom cleanup prompt or Tone & Style that the app's own cleanup could apply. Assistant commands and translation always take the verbatim text
- **elevenLabsTranscription.js**, **elevenLabsStreaming.js**: `transcribeWithElevenLabs` posts a finished recording to ElevenLabs Scribe (`api.elevenlabs.io/v1/speech-to-text`, BYOK provider `elevenlabs`) and returns `{ text, model, acceptedKeyterms }`, plus `segments` when an upload asks for `timestamps` or `diarize`: Scribe's words grouped by `groupWordsIntoSegments` (a new segment on a new speaker, a pause over 1 s, a sentence end past 20 s, and 30 s at the latest), which `transcribe-audio-file-byok` turns into a speaker transcript when Speaker detection is on (`shouldUseByokDiarize`). Dictation and Retry never ask for either. Silence is an empty `text`: an empty or `[pause]` transcript (`SCRIBE_SILENCE_MARKER`, `src/utils/scribeSilence.js`, which Retry, the dictation result check and the OpenRouter upload compare against too), or audio under 100 ms, refused as `audio_too_short`. `transcribeElevenLabsSpeech` (`ipcHandlers.js`) turns it into `NO_SPEECH_DETECTED` for its three callers: the dictation proxy (`proxy-elevenlabs-transcription`, cancelled through `cloud-transcribe-cancel`), `retry-transcription` and `transcribe-audio-file-byok`. Only dictation sends the dictionary, as keyterms filtered to ElevenLabs' limits (`src/utils/elevenLabsKeyterms.js`); a request still refused over them goes again without them. `acceptedKeyterms` is what the accepted request carried (none after that retry), and the renderer runs `rejectOrStripElevenLabsEcho` on every proxy result. The key check (`providerConnectionTest.js`) posts to the same route without audio: a 400 or 422 passes the key unless its code is `invalid_api_key`, a 402 passes it, and a 401 rejects it unless its status is `quota_exceeded`. `ElevenLabsStreaming` is the socket client for Scribe v3 Live (`scribe_v3_live`), which is Note Recording only (`isNoteRecordingOnlyTranscriptionModel`). It queues what `sendAudio` takes and sends one message of at most 1 s every 100 ms (a replay sent frame by frame is closed as `queue_overflow`), so `audioBytesSent` counts audio taken, not written. It commits before the server's own cut, which comes about 35 s after the last commit and loses the word under it: in a 0.2 s pause once 20 s have gone out, and with the first keep-alive of a capture gap, each commit carrying 0.35 s of silence because a bare one is refused (`commit_throttled`). A pause is audio under the meeting's activity level for its stream (`MEETING_MIC_ACTIVITY_RMS`, `MEETING_SYSTEM_ACTIVITY_RMS`, picked by `streamLabel`), since the microphone has no gain control and a quiet speaker sits under dictation's speech level. A stop sends three commits and ends at the second empty committed transcript in a row, or 2 s plus 0.15 s per second flushed after them; one that flushed more than live audio queues (3 s, a replay still leaving) waits for that deadline, because the VAD's empty answers to pauses in the flushed audio can't be told from the stop's own. A `finalize` that throws still closes the socket; an open partial becomes a final then, and before a dropped socket, a fatal error or the session time limit is reported. Audio still queued when a session ends unasked is kept for the reconnect replay (`takeUnsentAudio`, read by `requeueUnsentMeetingAudio` in `ipcHandlers.js`), and exact silence handed over faster than it can leave, such as a capture gap repaired in one burst, is not queued. A capture time more than 0.5 s past the audio before it anchors the clock again, so a replay with such holes keeps its timing. Its errors are built by `providerHttpErrors.js`, and `describeMeetingSetupError` (`meetingRecordingStore.ts`) translates a start error that carries `messageParams`. The socket authenticates with the saved key whatever the mode (`SAVED_KEY_PROVIDERS`), and `elevenlabs-realtime` in `realtimeTokenProviders.js` releases it only for `purpose: "meeting"`. Keyterm limits are 100 terms of 50 characters for batch and 50 of 20 on the socket, five words in both
- **sarvamTranscription.js**: Sarvam AI's REST speech-to-text (BYOK `saaras:v4`/`saaras:v3`), used by uploads, retries and dictation's batch fallback. `transcribeWithSarvam` converts the audio to 16 kHz PCM and sends pieces of at most 30 s, cut at the quietest frame of the last two seconds, with the output mode (`codemix` by default; `transcribe`, `verbatim`, `translate`, `translit`), the language as Sarvam's `xx-IN` code (none on auto) and, on v4, up to 50 dictionary keyterms. A piece rejected on its own (400/413/422) is skipped; any other failure stops the upload, and what was transcribed is kept with `[missing audio]` marks unless more than half was lost, as the OpenRouter upload does. Dictation callers wait up to 10 s on a rate limit with a 30 s attempt timeout; uploads pass `SARVAM_UPLOAD_LIMITS` (60 s each). A timed-out attempt is not retried
- **sarvamRealtimeStreaming.js**: Sarvam's realtime WebSocket (`/speech-to-text-realtime/ws`) for dictation (`SarvamRealtimeStreaming`, 16 kHz) and Note Recording (`SarvamMeetingStreaming`, 24 kHz tracks downsampled with phase kept across frames). Audio goes in base64 frames of 8,000 bytes, a ping every 20 s keeps an idle socket open, and `end` drains the last utterance. Keyterms ride in the URL, capped by encoded size because Sarvam's gateway refuses a request line over about 8 KB. A refused key or spent budget is fatal (no reconnect, no batch fallback); a 1003 rate-limit close reads as `PROVIDER_RATE_LIMITED`. Dictation captures are bound in main to their renderer, account and key generation (`reserveSarvamCapture`); one begun signed out continues for whoever signs in during it
- **geminiLiveStreaming.js**: Google's Live API socket for dictation and Note Recording, direct with the user's key or through the OpenWhispr gateway. Google closes a session after 120 s without audio (code 1008, no `goAway`, and pings don't reset it), so a warm socket is reused for at most 90 s (`MAX_WARM_SOCKET_AGE_MS`). A dictation moves to a new socket at a pause past 8.5 minutes, at 9.5 minutes regardless, or on a `goAway`. One that drops mid-recording is never redialed, since audio already sent has no acknowledgement and a new session would leave a silent gap: the renderer keeps recording and uploads the whole recording at stop (`failsOverStreamingSession`), falling back to the text heard before the drop only if that upload fails or there is no recording
- **providerHttpErrors.js**: Pure ESM classifier for BYOK provider failures (transcription and AI models), shared by main (require(esm)) and renderer. `providerHttpError({ provider, status, body, headers, model, surface, selfHosted })` builds an Error carrying `code` (`PROVIDER_AUTH_FAILED`, `PROVIDER_QUOTA_EXHAUSTED`, …), `messageKey` (`providerErrors.*`), `messageParams`, `settingsTarget` (`speechToText`/`llms`, fixable errors only) and redacted `technicalDetails`; `asProviderError` classifies AI SDK, timeout and network errors and leaves already-keyed errors alone. Raw provider bodies never reach UI text. Rendered by `src/utils/describeProviderError.ts`
- **systemProxyWebSocket.js**, **httpProxyTunnel.js**: `withSystemProxyAgent(url, options)` makes a streaming client's `ws` connection follow the system proxy or PAC script, which Node's sockets otherwise ignore. Every streaming transcription client passes its options through it, warm-up connections included, and a new one must too; Tinfoil (its own attested socket), Enterprise (`enterpriseAudioTransport.js`, which shares only the CONNECT tunnel) and local servers don't. It dials what `resolveProxy` lists in order (HTTP, HTTPS, SOCKS4a, SOCKS5; no proxy sign-in), giving each 4 s when another follows, and always ends with a direct connection, as before these sockets followed a proxy. A candidate that timed out goes last for 5 minutes, so a dead proxy delays one connection rather than all of them. The timer is cleared once connected: a signal passed to the socket would later kill it mid-recording. Tests: `test/helpers/systemProxyWebSocket.test.js`, `streamingClientsSystemProxy.test.js`
- **whisper.js**: Local whisper.cpp integration and model management
- **parakeet.js**: NVIDIA Parakeet model management via sherpa-onnx
- **parakeetServer.js**: sherpa-onnx CLI wrapper for transcription
