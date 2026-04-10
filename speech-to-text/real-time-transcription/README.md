# Real-Time Transcription — Live Speech-to-Text Streaming

**Sub-second live transcription for calls, meetings, broadcasts, and accessibility services.**

Built by **Tanveer Hussain** — [Upwork](https://www.upwork.com/freelancers/~01a14d825a9bd8689d) | [LinkedIn](https://www.linkedin.com/in/tanveer-hussain-277119196/) | [GitHub](https://github.com/tannu64)

---

## Overview

This module handles live speech-to-text conversion with streaming delivery. Audio is captured from a microphone feed, phone call, or broadcast stream, chunked into processable segments, and sent to an STT engine that returns partial and final transcripts in real time. The pipeline supports speaker diarization, custom vocabulary injection, profanity filtering, punctuation recovery, and automatic language detection.

The system is designed for latency-sensitive applications where the transcript must appear within milliseconds of the spoken word — live meeting captioning, real-time call monitoring, courtroom proceedings, broadcast subtitling, and accessibility services for hearing-impaired users.

---

## Streaming Pipeline Architecture

```
+-----------------------------------------------------------------------+
|                    REAL-TIME TRANSCRIPTION PIPELINE                    |
+-----------------------------------------------------------------------+
|                                                                       |
|  +----------+    +-----------+    +-----------+    +---------------+  |
|  | Audio    |    | Pre-      |    | STT       |    | Transcript    |  |
|  | Source   +--->+ Processing+--->+ Engine    +--->+ Assembler     |  |
|  |          |    |           |    |           |    |               |  |
|  | - Mic    |    | - VAD     |    | - Deepgram|    | - Partial     |  |
|  | - Phone  |    | - Denoise |    | - Google  |    |   merge       |  |
|  | - Stream |    | - Chunk   |    | - Assembly|    | - Final       |  |
|  |          |    | - Resample|    |   AI      |    |   confirm     |  |
|  +----------+    +-----------+    +-----------+    +-------+-------+  |
|                                                            |          |
|                       +------------------------------------+          |
|                       |                                               |
|              +--------v--------+    +----------------+                |
|              | Post-Processing |    | Output         |                |
|              |                 +--->+ Delivery       |                |
|              | - Diarization   |    |                |                |
|              | - Punctuation   |    | - WebSocket    |                |
|              | - Formatting    |    | - SSE stream   |                |
|              | - Vocab correct |    | - Webhook push |                |
|              +-----------------+    +----------------+                |
+-----------------------------------------------------------------------+
```

---

## Feature Comparison by Provider

| Feature | Deepgram | Google Cloud STT | AssemblyAI | OpenAI Whisper (API) |
|---------|----------|-------------------|------------|---------------------|
| Streaming support | WebSocket | gRPC | WebSocket | No (batch only) |
| Avg latency | ~180ms | ~250ms | ~220ms | N/A |
| Speaker diarization | Yes | Yes | Yes | No |
| Custom vocabulary | Yes | Yes | Yes | Via prompt |
| Language detection | Yes | Yes | Yes | Yes |
| Punctuation recovery | Yes | Yes | Yes | Yes |
| Profanity filtering | Yes | Yes | Yes | No |
| Word-level timestamps | Yes | Yes | Yes | Yes |
| Cost per minute | $0.0043 | $0.006 | $0.0065 | $0.006 |

---

## Processing Modes

| Mode | Latency | Use Case |
|------|---------|----------|
| **Interim results** | ~100ms | Live captions, real-time display |
| **Final results** | ~300ms | Meeting notes, official transcripts |
| **Endpointed** | ~500ms | Conversational turn detection for agents |
| **Buffered** | ~1s | High-accuracy transcription with context |

---

## Key Capabilities

- **Voice Activity Detection (VAD)** — Distinguishes speech from silence to avoid sending dead air to the STT engine, reducing both latency and cost
- **Speaker Diarization** — Identifies and labels different speakers in multi-party conversations, producing attributed transcripts (e.g., "Speaker 1: ... Speaker 2: ...")
- **Custom Vocabulary Injection** — Boosts recognition accuracy for domain-specific terms like medical terminology, product names, or technical jargon
- **Automatic Language Detection** — Identifies the spoken language within the first few seconds and routes to the appropriate model
- **Noise Suppression** — Pre-processing step that cleans audio before STT to improve accuracy in noisy environments
- **Confidence Scoring** — Each word includes a confidence value, enabling downstream systems to flag uncertain segments for human review
- **Redaction** — Automatically detect and mask PII such as credit card numbers, social security numbers, and phone numbers in the transcript

---

## Use Cases

| Application | Description |
|-------------|-------------|
| **Meeting captioning** | Live subtitles projected during video conferences and in-person meetings |
| **Call center monitoring** | Supervisors see real-time transcripts of agent-customer conversations for quality assurance |
| **Courtroom proceedings** | Official record generation with speaker attribution and timestamp precision |
| **Broadcast subtitling** | Live closed captions for TV broadcasts, webinars, and streaming events |
| **Accessibility** | Real-time text display for hearing-impaired participants in any audio environment |
| **Voice agent input** | Powers the listening layer of autonomous phone agents documented in `/voice-agents` |

---

## Latency Optimization Techniques

1. **Edge-deployed models** — Run lightweight STT models at the network edge for initial partial results
2. **Persistent WebSocket connections** — Avoid handshake overhead by maintaining long-lived connections
3. **Optimal chunk sizing** — Tuned audio chunk sizes (100-200ms) that balance latency and accuracy
4. **Regional endpoint selection** — Route audio to the geographically nearest STT endpoint
5. **Parallel provider fallback** — If primary provider latency spikes, seamlessly fail over to secondary

---

## Related Modules

- [Voice Agents](../../voice-agents/README.md) — Consumes real-time transcripts for phone agent conversations
- [Batch Processing](../batch-processing/README.md) — Offline counterpart for bulk audio
- [LLM Orchestration](../../llm-orchestration/README.md) — Processes transcripts through LLM reasoning
- [Integrations](../../integrations/README.md) — Deepgram, Google, AssemblyAI connector setup

---

## Keywords

real-time transcription, live speech-to-text, streaming STT, Deepgram WebSocket, Google Cloud Speech streaming, AssemblyAI real-time, speaker diarization, voice activity detection, meeting captioning, live captions, broadcast subtitles, accessibility transcription, low-latency STT, custom vocabulary, PII redaction, audio streaming, WebSocket transcription, call monitoring, speech recognition, real-time speech processing
