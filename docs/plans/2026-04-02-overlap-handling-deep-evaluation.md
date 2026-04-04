# Deep Evaluation: Overlap Handling in Phase 1 Improvement Plan

**Date:** 2026-04-02 (revised)
**Evaluator:** Claude (claude-opus-4.6) via OpenCode
**Scope:** Critical review of `IMPROVEMENT-PLAN-PHASE-1.md` and `2026-04-01-improvement-plan-phase1-evaluation.md`, focused on overlapping speech diarization improvement
**ASR scope:** Parakeet TDT v3 only (WhisperKit and Qwen3 excluded from all research going forward)

---

## Executive Summary

The Phase 1 plan and its evaluation correctly identify a real gap: `assignSpeakers()` discards overlap information via a "winner takes all" heuristic. The proposed fix — adding `secondarySpeaker` and `isOverlap` fields — is low-cost and worth implementing. However, **both documents overpromise the impact** by not acknowledging a fundamental limitation: tagging overlap is easy; resolving it (getting correct text per speaker) is hard. The transcribed text during overlapping speech is a garbled mix of both speakers' words, and no amount of diarization metadata fixes that.

A much bigger opportunity exists: **meeting topology awareness**. The app currently treats all meetings identically. By asking the user for minimal meeting context (how many people on mic, remote vs. in-person), the pipeline can make dramatically better decisions about diarizer selection, track handling, and speaker assignment — yielding near-perfect transcripts in the best case (remote 1-on-1) and significantly better results in all other cases.

**Verdict:** Implement overlap tagging as a small, honest improvement. But invest primarily in meeting topology awareness — the ROI is far higher.

---

## 1. The Core Problem Is Real

The `assignSpeakers()` function (`DiarizationProcess.swift:28-46`) iterates all diarization segments per transcript segment and picks the speaker with maximum temporal overlap. When two speakers talk simultaneously:

1. FluidAudio detects both speakers (segments overlap in time)
2. `assignSpeakers()` assigns only the dominant speaker
3. The secondary speaker's contribution is silently discarded

This is verifiable in the code — no dispute.

---

## 2. What the Evaluation Gets Right

### 2.1 Simplification from frame-level to segment-level

The original plan proposes Python frame-level (10ms) resolution. The evaluation correctly notes this is both irrelevant (the app is Swift) and overkill (ASR segments are sentence-level, ~5-15 seconds). The segment-level approach is the right granularity.

### 2.2 Low-cost data structure extension

Adding `secondarySpeaker: String?` and `isOverlap: Bool` to `TimestampedSegment` is non-breaking, backward-compatible, and preserves information currently thrown away.

### 2.3 Sortformer overlap capability confirmed

Research confirms that Sortformer natively produces **multi-label frame-wise predictions** for up to K speakers, with speaker output streams sorted by arrival time. Its output segments CAN overlap in time, meaning `FluidDiarizer.swift:91-99` already carries overlap data into `DiarizationResult.segments` — we just ignore it during assignment.

---

## 3. What the Evaluation Gets Wrong or Overpromises

### 3.1 The fundamental ASR limitation is ignored

**This is the biggest gap in both documents.**

When two speakers talk simultaneously on a single audio channel, the ASR (Parakeet) produces garbled text — a jumbled mix of both speakers' words. Adding `secondarySpeaker: "Bob"` to a segment doesn't fix the fact that the transcribed `text` is corrupted.

The evaluation's example implies word-level separation:

```
[00:15] Alice: I think we should— [overlap: Bob: wait, that's not right]
```

This **does not exist** in the current pipeline. Parakeet cannot attribute words to different speakers during simultaneous speech. The actual output would be:

```
[00:15] Alice (overlap: Bob): I think we should wait that's not right
```

You know Bob was talking, but you cannot disentangle which words belong to whom.

**However:** Parakeet already produces word-level timestamps via `TokenTiming` (`ParakeetEngine.swift:158-184`). The raw data exists — `groupTokensIntoSegments()` discards it by collapsing tokens into sentence-level segments. Exposing word-level timestamps to `TimestampedSegment` would enable future word-to-speaker alignment during overlap. This is a realistic path forward, not just theoretical.

### 3.2 The dual-track architecture already solves the hardest case — BUT only in specific scenarios

The app records app audio (remote speakers) and mic audio (local speaker) separately via `DualSourceRecorder`. `assignSpeakersDualTrack()` (`DiarizationProcess.swift:165-177`) handles this. Overlapping speech between remote and local is **naturally separated by source**.

**Critical insight from user input:** The tool will also be used in:
- **In-person meetings** — all speakers on mic, no app track
- **Hybrid meetings** — multiple people in the room sharing the mic, plus remote participants
- The mic-track owner is NOT always alone on the mic track

This means dual-track separation only gives clean 1-speaker-per-track isolation in **remote 1-on-1 meetings** where the user is alone on mic and there's exactly one remote participant. All other scenarios have same-track overlap as a real problem.

### 3.3 OfflineDiarizerManager may not produce overlapping segments

The evaluation states "FluidAudio already provides the raw data needed." This is **only confirmed for `SortformerDiarizer`**.

The `OfflineDiarizerManager` uses a VBx pipeline with `TimelineReconstruction` that "enforces minimum gap/duration constraints" (FluidAudio API docs). VBx clustering typically outputs non-overlapping speaker turns after timeline reconstruction.

If `OfflineDiarizerManager` does NOT produce overlapping segments, the entire overlap feature only works in Sortformer mode — which is limited to 4 speakers.

### 3.4 The "~50 lines, low-medium complexity" estimate is misleading

The data structure change is ~5 lines, but the full scope includes:

| Change                                                       | Estimated effort    |
| ------------------------------------------------------------ | ------------------- |
| Extend `TimestampedSegment`                                  | Trivial (~5 lines)  |
| Modify `assignSpeakers()`                                    | Low (~20 lines)     |
| Modify `assignSpeakersDualTrack()`                           | Low (~10 lines)     |
| Update `mergeConsecutiveSpeakers()` (overlap-aware merging)   | Medium (edge cases) |
| Update `formattedLine` rendering                             | Low                 |
| Update protocol prompt (`diarizationNote`)                   | Low                 |
| Add test coverage for all overlap combinations               | Medium-High         |
| Verify `OfflineDiarizerManager` overlap behavior empirically | Unknown             |

### 3.5 The 75% two-speaker overlap claim is unverified

Multiple searches could not confirm the specific "75% of overlaps involve exactly 2 speakers" statistic cited in the evaluation. It's plausible for meetings but should not be treated as established fact.

---

## 4. Meeting Topology Awareness (New Section)

**This is the highest-value improvement opportunity identified.**

The app currently treats every meeting identically: same diarizer, same pipeline, same assumptions. But meeting topology varies enormously, and knowing it enables dramatically better results.

### 4.1 Meeting Scenarios

| Scenario | Mic Track | App Track | Best Strategy |
|---|---|---|---|
| **A. Remote 1-on-1** | User alone | 1 remote speaker | Two separate single-speaker pipelines, clean merge. Near-perfect transcript. |
| **B. Remote small group (2-4 remote)** | User alone | 2-4 remote speakers | Mic = single speaker (skip diarization). App = Sortformer (overlap-aware, ≤4). |
| **C. Remote large group (5+ remote)** | User alone | 5+ remote speakers | Mic = single speaker. App = OfflineDiarizerManager (no speaker limit). |
| **D. Hybrid (user alone on mic)** | User alone | Remote + in-room speakers bleeding into app | Mic = single speaker. App = diarize. In-room speakers appear on both tracks — cross-track dedup needed. |
| **E. Hybrid / in-person (shared mic)** | Multiple people | Remote (if any) | Mic = full diarization needed. App = diarize if present. Both tracks have overlap. |
| **F. In-person only** | Everyone | None | Single-source, full diarization. All overlap is same-track. |

### 4.2 Pipeline Strategy Matrix

| Scenario | Mic Diarization | App Diarization | Diarizer Choice | Overlap Handling |
|---|---|---|---|---|
| A | Skip (assign `micName`) | Skip (assign "Remote") | None needed | No same-track overlap possible |
| B | Skip (assign `micName`) | Sortformer | Sortformer (app only) | Sortformer provides overlap data for app track |
| C | Skip (assign `micName`) | OfflineDiarizerManager | Offline (app only) | Overlap data only if Offline produces it |
| D | Skip (assign `micName`) | OfflineDiarizerManager or Sortformer | Depends on remote count | Cross-track speaker dedup is new challenge |
| E | Full diarization | Diarize if app track exists | Sortformer if ≤4 total, else Offline | Hardest case — same-track overlap on mic |
| F | Full diarization | N/A | Sortformer if ≤4, else Offline | Same as E but single source |

### 4.3 Proposed UI: Meeting Setup Flow

When a recording starts (auto-detected or manual), present a lightweight popup:

**Required input:**
1. **"Who is on the microphone?"** — Picker:
   - "Just me" (default for remote meetings)
   - "Multiple people" (in-person / hybrid)

2. **"How many remote participants?"** — Stepper: 0, 1, 2, 3, 4, 5+
   - 0 = in-person only (no app track expected)

**Derived automatically:**
- Scenario classification (A-F from table above)
- Diarizer selection (Sortformer vs. Offline)
- Per-track diarization strategy (skip vs. full)
- Whether overlap tagging is useful

**Optional (future):**
- Pre-fill participant names from Teams API (`ParticipantReader`)
- Remember settings per meeting pattern (e.g., "Daily Standup" always = Scenario B with 3 remote)

### 4.4 Impact Analysis

| Scenario | Current quality | With topology awareness | Improvement |
|---|---|---|---|
| A (1-on-1) | Good (dual-track helps) | Near-perfect (skip diarization noise) | Medium |
| B (small remote) | OK (diarization works) | Better (Sortformer for app, skip mic diarization) | Medium |
| C (large remote) | OK | Same + better informed | Low |
| D (hybrid) | Poor (bleeding confusion) | Better (at least knows about bleeding) | Medium |
| E (shared mic) | Currently same as all others | Better (knows to diarize mic track) | High |
| F (in-person) | Currently dual-track strategy applied to single source | Correct single-source pipeline | High |

**Key insight:** Scenarios E and F are currently handled incorrectly because `micName` is a global setting. If `micName` is "Me", the mic track is assumed to be a single speaker — wrong for in-person meetings. This is a real bug, not just an optimization.

---

## 5. Concrete Recommendation

### Priority 1: Meeting Topology Awareness

1. **Add meeting setup UI** — Popup at recording start with "who's on mic" + "how many remote" inputs.
2. **Store topology per `PipelineJob`** — New fields: `micIsSingleSpeaker: Bool`, `remoteParticipantCount: Int`.
3. **Route pipeline based on topology** — In `PipelineQueue.processNext()`, select diarizer and per-track strategy based on topology.
4. **For Scenario A (1-on-1):** Skip diarization entirely. Assign `micName` to mic segments, "Remote" speaker name to app segments. This alone gives near-perfect transcripts for the most common case.

### Priority 2: Overlap Tagging (Smaller Scope)

1. **Add fields** — `secondarySpeaker: String?` and `isOverlap: Bool` to `TimestampedSegment`. Cheap, forward-compatible.
2. **Modify `assignSpeakers()`** — Detect when 2+ diarization segments overlap the transcript segment by >100ms. Capture the secondary speaker.
3. **Do NOT imply word-level separation in output.** Use a simple marker:
   ```
   [00:15] [overlap] Alice: I think we should wait that's not right
   ```
   This is honest — it signals "this segment had overlapping speech and the text may be unreliable."
4. **Update the protocol prompt** — Add to `diarizationNote` in `ProtocolGenerator.swift`: "Segments marked [overlap] contain simultaneous speech — the text may be garbled or misattributed. Use surrounding context to infer meaning."
5. **Prioritize Sortformer mode** for overlap-sensitive use cases.

### Priority 3: Word-Level Timestamps (Future)

Parakeet already produces `TokenTiming` with per-word start/end times (`ParakeetEngine.swift:158`). Currently `groupTokensIntoSegments()` collapses these into sentence-level segments. Exposing word-level data to `TimestampedSegment` would enable future word-to-speaker alignment during overlap. Not needed now, but the data is there.

---

## 6. Research Required Before Implementation

The following must be answered **by the human** before implementation can start. All items are scoped to Parakeet only.

### 6.1 Does OfflineDiarizerManager produce overlapping segments? (BLOCKING)

**Question:** After VBx clustering and `TimelineReconstruction`, does the `OfflineDiarizerManager` output `DiarizationResult.segments` where two segments from different speakers overlap in time?

**Why it blocks:** If offline mode doesn't produce overlapping segments, overlap tagging only works in Sortformer mode (≤4 speakers). This changes the architecture: either we make Sortformer the default, or overlap tagging is a Sortformer-only feature.

**How to verify:**
- Record or use a test audio file with clear overlapping speech (two speakers talking simultaneously for 3+ seconds)
- Add temporary logging to `FluidDiarizer.runOffline()` after line 65 that prints all segment start/end/speaker
- Run the app, process the audio, inspect logs
- Check if any pair of segments from different speakers has `seg1.start < seg2.end && seg2.start < seg1.end`
- Repeat with `runSortformer()` on the same audio for comparison

### 6.2 Parakeet ASR quality during overlapping speech (BLOCKING)

**Question:** What does Parakeet produce when two speakers talk simultaneously on a single channel? Is the text usable or completely garbled?

**Why it blocks:** If Parakeet output during overlap is ~0% usable, then overlap tagging is ONLY useful as a "low confidence" marker for the LLM. If it's partly usable (e.g., dominant speaker's words are mostly correct), then overlap tagging has more value.

**How to verify:**
- Create a test audio (~30s) with a segment of clear overlapping speech and known ground truth text for each speaker
- The existing `scripts/generate_test_audio.sh` can be adapted (it uses `sox` to generate multi-speaker audio)
- Transcribe with Parakeet via the app or a test
- Compare Parakeet's text output during the overlap region against ground truth
- Note: also check if Parakeet's `TokenTiming` gives any useful word boundaries during overlap

### 6.3 Categorize your actual meeting types (BLOCKING for topology feature)

**Question:** What meeting scenarios do you actually encounter, and how often?

**Why it blocks:** The meeting topology UI (Section 4.3) needs to be designed around real usage patterns, not theoretical scenarios. If 90% of meetings are remote 1-on-1, the UI should default to that and make other options secondary.

**What to provide:**
- List your typical meeting types (e.g., "daily standup — 4 remote participants, I'm alone on mic")
- Rough frequency for each type (e.g., "80% remote group, 10% 1-on-1, 10% hybrid")
- For each type: who is on the mic? How many remote participants?
- Do you ever use the tool in pure in-person meetings (no app track)?

### 6.4 Does Sortformer fragment rapid turn exchanges? (NON-BLOCKING)

**Question:** Does Sortformer produce many short, fragmented segments during rapid speaker turns (no actual overlap, just quick back-and-forth)?

**Why it matters:** If yes, overlap detection will generate false positives. But this doesn't block implementation — it just affects the overlap time threshold (>100ms vs. higher).

**How to verify:**
- Run Sortformer on meeting audio with rapid speaker turns
- Compare segment boundaries with OfflineDiarizerManager output on same audio
- Check if `minDurationOn: 0.25` in `SortformerPostProcessingConfig` sufficiently filters fragments

### 6.5 Does the LLM benefit from overlap markers? (NON-BLOCKING)

**Question:** If you annotate overlapping segments in the transcript, does the LLM produce better meeting protocols?

**How to verify:**
- Take a real meeting transcript
- Manually add `[overlap]` markers to segments where you know speakers talked over each other
- Run protocol generation with and without the markers
- Compare output quality

---

## 7. Blocking Checklist for Human

Everything below must be completed before implementation can begin. Items are in priority order.

### Must-do before ANY implementation:

- [ ] **TODO 1:** Create a test audio file with controlled overlapping speech (~30s, two speakers clearly talking over each other for at least one 5-second segment, with known ground truth text). Either adapt `scripts/generate_test_audio.sh` with `sox`, or record a real conversation snippet. Save to `app/MeetingTranscriber/Tests/Fixtures/`.
- [ ] **TODO 2:** Run OfflineDiarizerManager on the test audio and log whether segments overlap (see 6.1 for exact steps). Report result: "yes, segments overlap" or "no, segments are non-overlapping".
- [ ] **TODO 3:** Run SortformerDiarizer on the same test audio. Report if/how segments differ from OfflineDiarizerManager output.
- [ ] **TODO 4:** Transcribe the overlapping section with Parakeet. Compare output text against ground truth. Report: rough WER estimate, and whether the dominant speaker's words are mostly preserved.

### Must-do before meeting topology feature:

- [ ] **TODO 5:** Write down your meeting type breakdown. For each type: (a) name/description, (b) how many people on mic, (c) how many remote, (d) approximate frequency. This directly shapes the UI design.
- [ ] **TODO 6:** Decide on the meeting setup UX: Should it be a popup at recording start? A pre-configured per-app default? Editable during recording? Sketch the flow (even rough notes suffice).

### Nice-to-have (can do in parallel, not blocking):

- [ ] **TODO 7:** Run Sortformer on a real meeting with rapid turn exchanges (no overlap, just fast back-and-forth). Note whether segment boundaries look fragmented.
- [ ] **TODO 8:** Take a real transcript, manually add `[overlap]` markers, run protocol generation with and without. Compare output quality.

---

## 8. What I (the AI) Will Implement Once Todos Are Complete

Based on the todo results, the implementation plan will be:

**Phase A — Meeting Topology (after TODOs 5-6):**
1. Add `MeetingTopology` model (mic speaker count, remote participant count, derived scenario)
2. Add meeting setup UI (popup or inline in MenuBarView)
3. Store topology in `PipelineJob`
4. Route `PipelineQueue.processNext()` based on topology
5. For Scenario A (1-on-1): skip diarization, direct speaker assignment

**Phase B — Overlap Tagging (after TODOs 1-4):**
1. Extend `TimestampedSegment` with `secondarySpeaker` and `isOverlap`
2. Modify `assignSpeakers()` to detect and capture overlap
3. Add `[overlap]` markers to `formattedLine`
4. Update `diarizationNote` in protocol prompt
5. Tests for all overlap scenarios

**Phase C — Word-Level Timestamps (future, no blocking todos):**
1. Expose Parakeet's `TokenTiming` through `TimestampedSegment`
2. Enable word-to-speaker alignment during overlap
3. This is a larger refactor — only after Phases A and B are validated

---

## Appendix: Sources Consulted

### Codebase

- `DiarizationProcess.swift` — Current assignment logic and dual-track handling
- `FluidDiarizer.swift` — OfflineDiarizerManager and SortformerDiarizer usage
- `WhisperKitEngine.swift:6-11` — `TimestampedSegment` definition
- `ParakeetEngine.swift:158-184` — `TokenTiming` → sentence-level grouping (word-level data exists but is collapsed)
- `TranscribingEngine.swift` — `mergeDualSourceSegments` protocol extension
- `PipelineQueue.swift` — Full pipeline flow (transcription → diarization → protocol)
- `ProtocolGenerator.swift` — Protocol prompt and `diarizationNote`
- `SpeakerMatcher.swift` — Speaker embedding matching
- `AppSettings.swift` — Current settings including `micName`, `diarizerMode`, `numSpeakers`
- `SettingsView.swift` — Current settings UI layout

### FluidAudio Documentation (via Context7)

- `OfflineDiarizerManager` API: powerset segmentation + VBx clustering + TimelineReconstruction
- `SortformerDiarizer` API: multi-label frame-wise predictions, sorted by arrival time
- `SortformerPostProcessingConfig`: onset/offset thresholds, min duration constraints
- Benchmark results: 17.7% DER on AMI (offline), 15.07% DER (VBx with StepRatio=0.2)

### Research (via Perplexity)

- Sortformer produces native multi-label overlap output (NVIDIA, 2024)
- Sortformer limited to 4 speakers; "solid performance on 5+ speaker subsets" in streaming variant
- Meeting overlap prevalence: 10-20% of speech in typical meetings, up to 50% in informal settings
- Production DER: 15-30% with overlapping speech, vs. 9% on clean benchmarks
- Overlap-aware approach reduced WER on overlapping segments from 68.0% to 35.78% (one study)
