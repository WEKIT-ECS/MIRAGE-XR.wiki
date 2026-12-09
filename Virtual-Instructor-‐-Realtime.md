# Full-Duplex Realtime Voice (STT + LLM + TTS) with Barge-In — End-to-End Plan

## 1. Architectural Overview

Today, MirageXR and Folio run a **sequential 3-hop REST chain** (`POST /stt/` → `POST /llm/` → `GET /tts/`), adding 2–6 seconds of turn latency and preventing the user from interrupting a speaking Virtual Instructor.

By introducing a **unified full-duplex WebSocket relay (`/ws/realtime/`)** in **LXR** backed by OpenAI's **GA Realtime API (`gpt-realtime-2.1-mini`)**, all three components work together with sub-second response latency, live streaming STT/assistant captions, server-side RAG tool execution, automatic RethinkDB conversation logging, and true **barge-in**:

```mermaid
sequenceDiagram
    participant Client as MirageXR / Folio
    participant LXR as LXR (/ws/realtime/)
    participant RAG as LXR RAG & RethinkDB
    participant OAI as OpenAI Realtime API

    Client->>LXR: WS Connect (Keycloak auth) + session.init
    LXR->>OAI: realtime.connect(gpt-realtime-2.1-mini) + session.update (voice, VAD, RAG tool)
    LXR-->>Client: session.ready (24kHz PCM16)

    loop Full-Duplex Audio Streaming
        Client->>LXR: Binary PCM16 mic frames (20ms)
        LXR->>OAI: input_audio_buffer.append
        OAI-->>LXR: input_audio_transcription.delta
        LXR-->>Client: user.transcript.delta (live STT captions)
    end

    opt RAG Instructor Knowledge Lookup
        OAI-->>LXR: response.function_call_arguments.done (search_knowledge_base)
        LXR->>RAG: RagManager.query_chroma_db(query)
        RAG-->>LXR: Top-k document excerpts
        LXR->>OAI: function_call_output + response.create
    end

    loop Streaming Assistant Speech
        OAI-->>LXR: response.output_audio.delta + output_audio_transcript.delta
        LXR-->>Client: Binary PCM16 audio + assistant.transcript.delta
    end

    Note over Client,OAI: User speaks mid-sentence (Barge-In)
    Client->>LXR: Binary PCM16 user speech frames
    LXR->>OAI: input_audio_buffer.append
    OAI-->>LXR: input_audio_buffer.speech_started (auto-cancels response)
    LXR-->>Client: user.speech_started (immediate stop signal)
    Client->>Client: Flush playback buffer + reset lip-sync
    Client->>LXR: barge_in.truncate (item_id, audio_end_ms)
    LXR->>OAI: conversation.item.truncate (syncs AI memory)
    LXR->>RAG: Persist user turn + truncated assistant turn
```

### Why Proxy Through LXR Instead of Direct Client → OpenAI?
1. **Credential security:** `OPENAI_API_KEY` stays strictly on LXR (never shipped to browsers or XR headsets).
2. **Existing RBAC & governance:** Reuses `KeycloakWebSocketAuthMiddleware` (`wekit-user` role) and server-side idle/concurrency limits.
3. **Server-side RAG integration:** Exposes LXR's existing ChromaDB `RagManager` as a Realtime function tool (`search_knowledge_base`) so RAG-backed Virtual Instructors work natively in voice mode.
4. **Unified conversation history & debrief:** Persists user and assistant transcripts (including truncated barge-in text) directly to RethinkDB via `llm/conversation_store.py`, keeping Folio's History & Debrief views intact.
5. **Single protocol across clients:** Both MirageXR (C#/Unity) and Folio (JS/React) speak the exact same `/ws/realtime/` protocol.

---

## 2. Audit of Existing LXR WebSocket Endpoints (`/ws/llm/`, `/ws/stt/`, `/ws/tts/`)

We audited all repositories across `WEKIT-ECS` (`lxr`, `MIRAGE-XR`, `lib-lee`, and `folio`) for usage of the legacy WebSocket endpoints:

| Endpoint | Consumer | Used by MirageXR? | Used by Folio? | Only Current References |
| :--- | :--- | :--- | :--- | :--- |
| `/ws/llm/` | [llm/views/consumers.py](file:///Users/fridolin/Documents/werkstatt/web/lxr/llm/views/consumers.py) | **No** (uses `POST /llm/`) | **No** (uses `POST /llm/`) | `cfehome/routing.py`, `cfehome/asgi.py`, `tests/test_LLMConsumerEndToEnd.py` |
| `/ws/stt/` | [stt/views/consumers.py](file:///Users/fridolin/Documents/werkstatt/web/lxr/stt/views/consumers.py) | **No** (uses `POST /stt/`) | **No** | `cfehome/routing.py`, `cfehome/asgi.py`, `tests/test_STTConsumerEndToEnd.py` |
| `/ws/tts/` | [tts/views/consumers.py](file:///Users/fridolin/Documents/werkstatt/web/lxr/tts/views/consumers.py) | **No** (uses `GET /tts/`) | **No** (uses `GET /tts/`) | `cfehome/routing.py`, `cfehome/asgi.py`, `tests/test_TTSConsumerEndToEnd.py` |
| `/ws/activities/<id>/` | `activity/consumers.py` | Active (collab) | Active | **Keep untouched** |

### Decision: Dedicated `/ws/realtime/` + Immediate Retirement of `/ws/llm/`, `/ws/stt/`, `/ws/tts/`
- **Do NOT reuse `/ws/llm/`** (`LLMConsumer` is a text-only token streamer with no binary audio framing, no `thread_id`/`assistant_id` history persistence, and no VAD/barge-in support).
- **Retire `/ws/llm/`, `/ws/stt/`, and `/ws/tts/` immediately in Phase 1** (no deprecation warning phase):
  - Remove routes from [cfehome/routing.py](file:///Users/fridolin/Documents/werkstatt/web/lxr/cfehome/routing.py) and role entries from [cfehome/asgi.py](file:///Users/fridolin/Documents/werkstatt/web/lxr/cfehome/asgi.py).
  - Delete unused consumer files: [llm/views/consumers.py](file:///Users/fridolin/Documents/werkstatt/web/lxr/llm/views/consumers.py), [stt/views/consumers.py](file:///Users/fridolin/Documents/werkstatt/web/lxr/stt/views/consumers.py), and [tts/views/consumers.py](file:///Users/fridolin/Documents/werkstatt/web/lxr/tts/views/consumers.py).
  - Delete legacy WS E2E tests: [tests/test_LLMConsumerEndToEnd.py](file:///Users/fridolin/Documents/werkstatt/web/lxr/tests/test_LLMConsumerEndToEnd.py), [tests/test_STTConsumerEndToEnd.py](file:///Users/fridolin/Documents/werkstatt/web/lxr/tests/test_STTConsumerEndToEnd.py), and [tests/test_TTSConsumerEndToEnd.py](file:///Users/fridolin/Documents/werkstatt/web/lxr/tests/test_TTSConsumerEndToEnd.py) — replaced by the new `/ws/realtime/` test suite.
  - **Keep intact:** All active HTTP REST endpoints (`POST /llm/`, `POST /stt/`, `GET /tts/`) for fallback/non-OpenAI models, plus `/ws/activities/<id>/`.

---

## 3. Unified Client ↔ LXR Protocol (`/ws/realtime/`)

- **Audio Wire Format:** Raw **24 kHz, 16-bit signed little-endian (`pcm16`), mono** — matching OpenAI Realtime's native format directly so **zero `ffmpeg` transcoding** is needed in Realtime mode!
- **Framing:**
  - **Binary WebSocket frames** for raw PCM16 audio chunks (20 ms = 480 samples = 960 bytes) — avoids base64 overhead between Client ↔ LXR.
  - **Text (JSON) WebSocket frames** for control events, transcripts, tool status, and barge-in sync.

### Client → LXR Events
| Event | Payload | Purpose |
| :--- | :--- | :--- |
| `session.init` | `{ activity_id, step_id, thread_id, assistant_id, model, voice, instructions, voice_instructions, language, rag_model, turn_detection, barge_in }` | Configures persona, voice (with legacy alias resolution), RAG tool binding, VAD mode (`semantic_vad` / `server_vad`), and `interrupt_response`. |
| *(Binary frame)* | Raw 24 kHz mono PCM16 bytes | Continuous mic audio → relayed as `input_audio_buffer.append`. |
| `audio.commit` | `{ type: "audio.commit" }` | Manual turn commit for push-to-talk mode (when VAD is off). |
| `text.send` | `{ type: "text.send", text: "..." }` | Injects typed text (Folio test chat) or XR step/vision context into the live voice session. |
| `barge_in.truncate` | `{ type: "barge_in.truncate", item_id, audio_end_ms }` | Reports exact milliseconds played before interruption → sends `response.cancel` (if active) + `conversation.item.truncate` to OpenAI. |
| `session.close` | `{ type: "session.close" }` | Cleanly flushes history and closes upstream OpenAI session. |

### LXR → Client Events
| Event | Payload | Purpose |
| :--- | :--- | :--- |
| `session.ready` | `{ session_id, thread_id, sample_rate: 24000, channels: 1, voice }` | Confirms upstream Realtime session is live. |
| `user.speech_started` | `{ item_id }` | Server VAD detected user speech → **triggers instant local speaker flush (barge-in)**. |
| `user.speech_stopped` | `{ item_id }` | Server VAD detected end of user utterance. |
| `user.transcript.delta` / `.completed` | `{ item_id, delta / transcript }` | Live streaming STT captions of the user's speech (`gpt-4o-mini-transcribe` / `gpt-live-transcribe`). |
| *(Binary frame)* | Raw 24 kHz mono PCM16 bytes | Assistant speech audio streamed directly into client ring buffer. |
| `assistant.audio.start` | `{ item_id, response_id }` | Associates incoming binary audio frames with an `item_id` for accurate `audio_end_ms` barge-in tracking. |
| `assistant.transcript.delta` / `.completed` | `{ item_id, delta / transcript }` | Live captions of what the Virtual Instructor is saying. |
| `assistant.interrupted` | `{ item_id, audio_end_ms }` | Confirms server-side cancellation & truncation. |
| `assistant.turn_done` | `{ item_id, response_id }` | Marks end of assistant turn. |
| `tool.status` | `{ tool, status: "running" \| "done" }` | Optional UI indicator while ChromaDB RAG retrieval runs. |
| `error` | `{ code, message, recoverable }` | Structured error reporting. |

---

## 4. Critical Infrastructure Prerequisites (Caught During Code Audit)

> [!IMPORTANT]
> **Browser WebSocket Authentication Fix (`utility/auth/websocket_middleware.py`):**
> Currently [KeycloakWebSocketAuthMiddleware.get_token()](file:///Users/fridolin/Documents/werkstatt/web/lxr/utility/auth/websocket_middleware.py#L127-L133) only accepts `subprotocols[0]` containing `"Bearer <jwt>"` (with a literal space). **Browsers reject spaces in `Sec-WebSocket-Protocol` with a `SyntaxError` (RFC 6455)**, and Unity's `ClientWebSocket` naturally sends `Authorization: Bearer <jwt>` headers!
>
> **Fix in Phase 1:** Extend `KeycloakWebSocketAuthMiddleware.get_token()` (backward-compatibly) to accept:
> 1. `Authorization: Bearer <jwt>` HTTP upgrade header (MirageXR `ClientWebSocket`).
> 2. RFC-6455-safe subprotocol pair `["lxr.bearer", "<jwt>"]` (or short-lived opaque ticket via `POST /ws/ticket/` so JWTs never appear in URLs/logs) and echo `"lxr.bearer"` in `accept(subprotocol=...)` for Folio browsers.
> 3. Legacy `"Bearer <jwt>"` subprotocol (preserves existing LXR WebSocket tests).

> [!WARNING]
> **Nginx WebSocket Idle Timeout:**
> Nginx's default `proxy_read_timeout` is `60s`, which will drop an active Realtime voice session during 60 seconds of listening/silence. Ensure `location /ws/` on the server has `proxy_read_timeout 3600s;` and `proxy_send_timeout 3600s;` (plus periodic JSON ping/pong heartbeat every 25s in LXR).

---

## 5. Phased Implementation Plan

### Phase 1 — LXR Backend (`WEKIT-ECS/lxr`)
*Goal: Deliver a fully tested, authenticated, RAG- & history-integrated `/ws/realtime/` endpoint without breaking existing REST `/tts/`, `/stt/`, or `/llm/` endpoints.*

1. **Auth, Routing & Legacy WS Cleanup:**
   - **[utility/auth/websocket_middleware.py](file:///Users/fridolin/Documents/werkstatt/web/lxr/utility/auth/websocket_middleware.py):** Support `Authorization: Bearer <jwt>` header + RFC-6455 subprotocol `["lxr.bearer", "<jwt>"]` alongside legacy `"Bearer <jwt>"`.
   - **[cfehome/routing.py](file:///Users/fridolin/Documents/werkstatt/web/lxr/cfehome/routing.py)** & **[cfehome/asgi.py](file:///Users/fridolin/Documents/werkstatt/web/lxr/cfehome/asgi.py):** Remove `/ws/llm/`, `/ws/stt/`, and `/ws/tts/`, and register `path(r"ws/realtime/", RealtimeVoiceConsumer.as_asgi())` with role `["wekit-user"]` (keeping `/ws/activities/<activity_id>/`).
   - **Remove unused legacy WS consumers & tests:** Delete `llm/views/consumers.py`, `stt/views/consumers.py`, `tts/views/consumers.py`, `tests/test_LLMConsumerEndToEnd.py`, `tests/test_STTConsumerEndToEnd.py`, and `tests/test_TTSConsumerEndToEnd.py`.
   - **[cfehome/settings/base.py](file:///Users/fridolin/Documents/werkstatt/web/lxr/cfehome/settings/base.py):** Add configurable `OPENAI_REALTIME_MODEL` (default `"gpt-realtime-2.1-mini"`), `OPENAI_REALTIME_TRANSCRIBE_MODEL` (default `"gpt-4o-mini-transcribe"`), and `REALTIME_SESSION_IDLE_TIMEOUT` (default `300` seconds to cap idle OpenAI billing).
2. **Realtime Bridge & Orchestrator (`llm/realtime/`):**
   - **`llm/realtime/session_bridge.py`:** Manages the upstream `AsyncOpenAI().realtime.connect(model=...)` lifecycle:
     - Sends `session.update` with instructor `instructions` + `voice_instructions`, resolved voice (reusing `openAITTS.resolve_voice()` for legacy `fable`/`nova`/`onyx` aliases), `input_audio_format: 24kHz pcm16`, `output_audio_format: 24kHz pcm16`, `input_audio_transcription`, and `turn_detection` (`semantic_vad` or `server_vad` with `interrupt_response: true`).
     - If `rag_model` is a ChromaDB RAG model (`RagManager.is_rag_model(rag_model)`), registers a `search_knowledge_base(query: str)` Realtime function tool. On `response.function_call_arguments.done`, runs `RagManager.query_chroma_db(query)`, emits `tool.status`, submits `function_call_output`, and triggers `response.create`.
     - Runs two concurrent tasks: Client → OpenAI forwarding and OpenAI → Client streaming (with clean cancellation on disconnect or idle timeout).
     - Handles `barge_in.truncate`: cancels in-flight response if active and forwards `conversation.item.truncate(item_id, content_index=0, audio_end_ms)`.
   - **`llm/realtime/history_sync.py`:** Hooks into [llm/conversation_store.py](file:///Users/fridolin/Documents/werkstatt/web/lxr/llm/conversation_store.py) to create/reuse the RethinkDB conversation record (`thread_id`, `activity_id`, `step_id`, `user_id`) and append finalized user & assistant turns (annotating interrupted/truncated assistant turns cleanly).
   - **`llm/views/realtime_consumer.py`:** Thin `AsyncWebsocketConsumer` handling auth subprotocol negotiation, binary/JSON dispatch, idle watchdog, and structured error handling.
3. **Tests (`tests/test_realtime_voice.py`):**
   - Mocked `AsyncOpenAI().realtime.connect` via Channels `WebsocketCommunicator`:
     - Auth header + RFC-6455 subprotocol negotiation.
     - Binary PCM16 round-trip (mic append → audio delta).
     - Live user & assistant transcript deltas.
     - Barge-in flow (`speech_started` → `barge_in.truncate` → `conversation.item.truncate` + history persistence).
     - RAG tool invocation (`search_knowledge_base` → `RagManager` → `function_call_output`).
     - Idle timeout & clean teardown.

---

### Phase 2 — Folio Web Client (`WEKIT-ECS/folio`)
*Goal: Build and verify end-to-end full-duplex voice + barge-in in the browser first (leveraging Chrome/Safari's built-in hardware-grade WebRTC AEC).*

1. **Realtime WebSocket Client (`src/api/realtimeVoice.js`):**
   - Derives `ws://` / `wss://` URL from `getBaseUrl()` in [src/api/client.js](file:///Users/fridolin/Documents/werkstatt/web/folio/src/api/client.js) → `/ws/realtime/`.
   - Connects with `["lxr.bearer", keycloak.token]` subprotocol and exposes a clean event emitter (`onSessionReady`, `onUserSpeechStarted`, `onUserTranscript`, `onAssistantAudio`, `onAssistantTranscript`, `onToolStatus`, `onError`, `sendAudioPcm16`, `sendText`, `sendTruncate`, `close`).
2. **Audio Capture, Playback & Live Lip-Sync (`src/utils/audio/realtimeAudio.js` + `public/audio/pcm-capture-worklet.js`):**
   - **Capture:** `getUserMedia({ audio: { echoCancellation: true, noiseSuppression: true, autoGainControl: true, channelCount: 1 } })` → `AudioWorkletProcessor` downsampling to 24 kHz mono PCM16 in 20 ms chunks.
   - **Streaming Playback + Barge-In:** Web Audio `AudioContext` (24 kHz) gapless chunk scheduler tracking exact played duration (`audioEndMs = (ctx.currentTime - itemStartTime) * 1000`). On `user.speech_started`, immediately `.stop()`s all queued `AudioBufferSourceNode`s and returns `audioEndMs` for `barge_in.truncate`.
   - **Live 3D Avatar Lip-Sync:** Routes streaming playback through a Web Audio `AnalyserNode` feeding real-time energy/formant viseme weights to the Ready Player Me avatar preview (eliminating wait time for full-file MFCC precomputation).
3. **UI Integration ([src/pages/ActivityDetail.jsx](file:///Users/fridolin/Documents/werkstatt/web/folio/src/pages/ActivityDetail.jsx)):**
   - Inside the Virtual Instructor Test Chat modal, add a **"Live Voice"** toggle button alongside the existing text input.
   - Display real-time state pills (`Connecting`, `Listening`, `Speaking`, `Interrupted`, `Searching KB...`) and live streaming transcript bubbles for both learner and instructor.
   - Keep existing text chat + REST `/tts/` intact when Live Voice is off or if WebSocket/mic is unavailable.
4. **Tests (`src/api/realtimeVoice.test.js`, `src/utils/audio/realtimeAudio.test.js`, `ActivityDetail.test.jsx`):**
   - Mock WebSocket + AudioContext verifying binary PCM16 streaming, `user.speech_started` buffer flush + `barge_in.truncate`, and live transcript rendering.

---

### Phase 3 — MirageXR & `lib-lee` (`WEKIT-ECS/MIRAGE-XR`)
*Goal: Bring sub-second hands-free voice conversation and barge-in into XR headsets & mobile devices while reusing `SharedMicrophone`, `ClientWebSocket`, and `uLipSync`.*

1. **Core Realtime Session in `lib-lee` (`Packages/com.wekit-ecs.lib-lee/Runtime/Managers/ArtificialIntelligenceManager/`):**
   - **`RealtimeVoiceSession.cs`:**
     - Connects to `wss://<address>:<port>/ws/realtime/` using `System.Net.WebSockets.ClientWebSocket` with `Authorization: Bearer <token>` header.
     - Subscribes to existing [MicrophoneManager.Subscribe(onAudioFrame)](file:///Users/fridolin/Documents/werkstatt/unity/MIRAGE-XR/Packages/com.wekit-ecs.lib-lee/Runtime/Managers/MicrophoneManager/MicrophoneManager.cs#L187-L190), resamples incoming Unity `float[]` frames to **24 kHz mono PCM16** (linear/polyphase resampler into 20 ms chunks), and sends binary WS frames on a background send queue.
     - Raises C# events (`OnUserSpeechStarted`, `OnUserTranscriptDelta`, `OnAssistantAudioChunk`, `OnAssistantTranscriptDelta`, `OnAssistantInterrupted`, `OnDisconnected`).
   - **`StreamingAudioPlayer.cs`:**
     - Lock-free circular float ring buffer attached to the instructor's `AudioSource` via `OnAudioFilterRead` (or streaming `AudioClip` callback) resampling 24 kHz PCM16 → Unity's `AudioSettings.outputSampleRate`.
     - Automatically drives existing `com.hecomi.ulipsync` ([LipSyncBinder.cs](file:///Users/fridolin/Documents/werkstatt/unity/MIRAGE-XR/Assets/MirageXR/Avatars/Scripts/LipSyncBinder.cs)) with real-time avatar lip movement as audio arrives!
     - Tracks exact samples drained for the active `item_id` → exposes `FlushAndGetPlayedMs()` for instant silence + accurate `barge_in.truncate` on barge-in.
   - **XR Echo Cancellation & Barge-In Policy (`RealtimeBargeInPolicy`):**
     - **`HandsFreeFullDuplex` (default with headphones / OS AEC):** Streams mic continuously during playback; enables Android `VOICE_COMMUNICATION` / iOS `VoiceChat` audio mode where supported so headset AEC suppresses speaker bleed.
     - **`EchoProtectedBargeIn` (fallback for open-speaker headsets without hardware AEC):** Computes a lightweight mic-vs-playback RMS ratio gate during assistant playback (preventing speaker self-interruption while allowing loud direct speech or a tap/pinch barge-in button to flush playback immediately and send `barge_in.truncate`).
   - **Interface & Manager wiring:** Add `StartRealtimeVoiceSessionAsync(...)` to [IArtificialIntelligenceManager.cs](file:///Users/fridolin/Documents/werkstatt/unity/MIRAGE-XR/Packages/com.wekit-ecs.lib-lee/Runtime/Managers/ArtificialIntelligenceManager/IArtificialIntelligenceManager.cs) and [ArtificialIntelligenceManager.cs](file:///Users/fridolin/Documents/werkstatt/unity/MIRAGE-XR/Packages/com.wekit-ecs.lib-lee/Runtime/Managers/ArtificialIntelligenceManager/ArtificialIntelligenceManager.cs).
2. **MirageXR Instructor & Recorder UI Integration:**
   - **[Instructor.cs](file:///Users/fridolin/Documents/werkstatt/unity/MIRAGE-XR/Assets/MirageXR/View/Content/InstructorContent/Instructor.cs)** & **[VirtualInstructor.cs](file:///Users/fridolin/Documents/werkstatt/unity/MIRAGE-XR/Assets/MirageXR/ContentTypes/VirtualInstructor/VirtualInstructor.cs):**
     - Add Realtime Voice mode (behind a feature toggle / instructor setting) that attaches `StreamingAudioPlayer` to the instructor's `AudioSource`, streams live captions to the spatial/mobile UI, and supports barge-in.
     - **Automatic graceful fallback:** Automatically stays on the existing REST `ConvertSpeechToTextAsync` → `SendMessageToAssistantAsync` → `ConvertTextToSpeechAsync` path whenever:
       - Realtime mode is disabled,
       - A non-OpenAI voice/STT model is selected (`Greek`, `Norwegian`, `openailocal`), or
       - `/ws/realtime/` fails to connect.
   - **Instructor Recorder UI (`AbstractInstructorRecorder.cs`, `InstructorRecorderMobile.cs`, `VirtualInstructorRecorderSpatial.cs`) — Replace Record/Send with a Mic Mute/Unmute Toggle in Realtime Mode:**
     - **Do NOT suppress/hide the recorder container**, and **do NOT auto-stream an unmuted mic** the moment an instructor spawns (prevents accidental background workshop noise triggering replies and avoids unnecessary OpenAI audio-input token spend).
     - Instead, make the recorder **mode-aware** (`IsRealtimeModeActive`), keeping the exact existing prefab slot (`_Record` / `_SendRecord` / `_Loading` + mobile `_btnCancelRecording`) so Mobile, Tablet overlay, and Spatial layouts stay intact with zero broken prefab references:
       - **In Realtime Mode — Mic Mute/Unmute Toggle:**
         - **Muted / Standby** (initial state when instructor appears): shows the Mic / Unmute button (reusing `_Record` or optional `_btnUnmute` prefab slot). Tap once to open `/ws/realtime/` (briefly showing `_Loading` until `session.ready`) and start live full-duplex streaming.
         - **Live / Unmuted** (active conversation & hands-free barge-in): shows the active **Mute** button (reusing `_SendRecord` or optional `_btnMute` with mic-active/mute icon). Tapping **Mute** stops sending mic PCM16 frames (silencing background noise while keeping the session warm until idle timeout); tapping again immediately unmutes. On Mobile, `_btnCancelRecording` (if present) disconnects the session completely.
         - **In `EchoProtectedBargeIn` mode (open speakers without AEC):** while the instructor is speaking, tapping the button can optionally act as an instant "Interrupt" trigger when muted, or speaking loudly / tapping triggers immediate `FlushAndGetPlayedMs()` + `barge_in.truncate`.
       - **In Legacy REST Mode** (`Greek`, `Norwegian`, `openailocal`, or Realtime disabled): preserves the exact existing `Record` → `Send` → `Loading` workflow unchanged.
3. **Unity Editor/PlayMode Tests:**
   - Unit tests for PCM16 24 kHz resampling, `StreamingAudioPlayer` ring-buffer wraparound + `FlushAndGetPlayedMs()`, and mocked WebSocket barge-in state transitions.

---

## 6. Non-OpenAI Fallbacks, Cost Guardrails & Rollout

- **Non-OpenAI models (`Greek`, `Norwegian`, local Whisper):** Keep the existing REST STT/LLM/TTS pipeline untouched as automatic fallback when non-OpenAI voices or local STT models are configured.
- **Cost & Session Safety:**
  - Server-side idle timeout (`REALTIME_SESSION_IDLE_TIMEOUT = 300s`) auto-closes forgotten open mic sessions.
  - Default model `gpt-realtime-2.1-mini` (audio input \$10/1M tokens, audio output \$20/1M tokens — ~1/3 the cost of flagship `gpt-realtime-2.1`).
  - Client UI clearly indicates when the mic is live and automatically disconnects when closing the Test Chat modal (Folio) or leaving a step/activity (MirageXR).
- **Recommended Delivery Order:**
  1. **Phase 1 (LXR)** — merge PR to `development` and verify with automated WebSocket tests + staging server.
  2. **Phase 2 (Folio)** — merge PR to `develop` and live-test full-duplex speech + barge-in + RAG + history in Chrome/Safari.
  3. **Phase 3 (MirageXR / `lib-lee`)** — implement and test on Unity Editor + headset (headphones + open-speaker echo-gate).

---

## Ready to Proceed?

Please confirm:
1. Would you like me to proceed with this **3-phase plan** (starting with **Phase 1: LXR `/ws/realtime/` + immediate retirement of `/ws/llm/`, `/ws/stt/`, `/ws/tts/`**)?
2. Should I open a **separate branch/PR per repo** and **pause after each phase** for review/testing, or execute through all 3 phases continuously?
3. For Phase 3 on open-speaker XR headsets without headphones, are you happy with supporting both `HandsFreeFullDuplex` (OS AEC / headphones) and an `EchoProtectedBargeIn` toggle?
