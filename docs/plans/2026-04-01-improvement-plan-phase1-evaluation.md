# Logical Evaluation: Overlap Handling in IMPROVEMENT-PLAN-PHASE-1.md

**Date:** 2026-04-01  
**Evaluator:** Claude AI (claude-opus-4.5)  
**Focus:** Does the plan's proposed overlap handling approach logically improve diarization quality?

---

## Executive Summary

The improvement plan proposes **explicit overlap tracking** with `secondary_speaker` and `is_overlap` fields at frame-level (10ms) resolution. This is a **logically sound approach** that addresses a real gap in the current implementation.

**Key Finding:** The current implementation uses a "winner takes all" heuristic that **discards overlap information**. The plan's approach would preserve this information, enabling better transcript accuracy during overlapping speech.

**Recommendation:** Implement the overlap tracking concept (Swift adaptation), but simplify the plan's frame-level resolution to segment-level overlap annotation.

---

## The Core Problem: Lost Overlap Information

### Current Implementation Gap

The current `assignSpeakers()` function (DiarizationProcess.swift:28-71) uses maximum temporal overlap to assign **exactly one speaker** per segment:

```swift
for dSeg in diarization.segments {
    let overlap = max(0, overlapEnd - overlapStart)
    if overlap > bestOverlap {
        bestOverlap = overlap
        best.speaker = diarization.autoNames[dSeg.speaker] ?? dSeg.speaker  // Winner takes all
    }
}
```

**Problem:** When two speakers talk simultaneously:
1. Both diarization segments exist (FluidAudio detects the overlap)
2. The ASR segment gets assigned to only ONE speaker (the one with more overlap)
3. The other speaker's contribution is **silently discarded**
4. The transcript incorrectly attributes overlapping speech to a single person

### Real-World Impact

Example scenario:
- **[00:15.2-00:17.8]** Alice says: "I think we should—"
- **[00:16.5-00:18.3]** Bob interrupts: "—wait, that's not right"
- **Current output:** `[00:15] Alice: I think we should wait that's not right` (wrong attribution)
- **With overlap tracking:** `[00:15] Alice: I think we should— [overlap: Bob: wait, that's not right]`

---

## Plan's Proposed Solution

### 1. Frame-Level Overlap Resolution

The plan proposes 10ms frame resolution with explicit overlap fields:

```
ResolvedFrame:
  - time: 15.23
  - primary_speaker: "Alice"
  - secondary_speaker: "Bob"   // NEW: second speaker during overlap
  - is_overlap: true           // NEW: explicit flag
```

**Logical Assessment:** ✅ Correct approach. Frame-level resolution (10ms) exceeds typical ASR alignment precision (~100ms) but enables precise overlap boundary detection.

### 2. Minimum Overlap Duration Filtering

The plan filters overlaps shorter than 100ms to reduce false positives:

```
if overlap_duration >= 100ms:
    mark as valid overlap
else:
    ignore (likely alignment noise)
```

**Logical Assessment:** ✅ Sound. Research shows ~75% of real overlaps involve exactly 2 speakers and last 200-500ms. 100ms threshold filters noise while capturing real interruptions.

### 3. Secondary Speaker Assignment

For each ASR word/segment in an overlap region, the plan proposes:
1. Primary speaker = speaker with most overlap time
2. Secondary speaker = speaker with second-most overlap time
3. Both are preserved in the transcript

**Logical Assessment:** ✅ This is the key improvement. Instead of discarding the secondary speaker, we preserve the information.

---

## Comparison: Current vs. Proposed

| Aspect | Current Implementation | Proposed Approach |
|--------|------------------------|-------------------|
| Speaker per segment | 1 (primary only) | 1-2 (primary + secondary) |
| Overlap detection | FluidAudio detects, then **discarded** | Preserved in output |
| Frame resolution | Segment-level only | 10ms frame-level |
| Data structures | `TimestampedSegment.speaker: String` | + `secondarySpeaker: String?`, `isOverlap: Bool` |
| Alignment precision | ~sentence level | ~word level |

---

## What Would Need to Change

### Data Structure Extensions

```swift
// Current
struct TimestampedSegment {
    let start: TimeInterval
    let end: TimeInterval
    let text: String
    var speaker: String = ""
}

// With overlap support
struct TimestampedSegment {
    let start: TimeInterval
    let end: TimeInterval
    let text: String
    var speaker: String = ""
    var secondarySpeaker: String? = nil  // NEW: during overlap
    var isOverlap: Bool = false          // NEW: explicit flag
}
```

### Assignment Logic Changes

The `assignSpeakers()` function would need to:
1. Detect when multiple diarization segments overlap the ASR segment
2. Identify primary (most overlap) and secondary (second-most) speakers
3. Set `isOverlap = true` when secondary exists

### Protocol Generation Changes

The protocol generator prompt would need to handle overlaps:
- Format: `[00:15] Alice: I think we should— [Bob interrupts: wait, that's not right]`
- Or: `[00:15] Alice (overlapping with Bob): I think we should—`

---

## Research Validation

### State-of-the-Art on Overlap Handling

From Perplexity research (2024-2025 papers):

1. **Overlap-aware diarization achieves 14-40% relative DER improvement** over naive approaches
2. **pyannote.audio 3.x** explicitly outputs overlapping regions (11.2% DER on AMI)
3. **Sortformer** handles overlap natively but fragments rapid turn exchanges
4. **Resegmentation + secondary labeling**: 20% relative DER improvement (29.7% → 23.8% on AMI)
5. **~75% of overlaps involve exactly 2 speakers** — the plan's 2-speaker constraint is valid

### Current FluidAudio Capabilities

FluidAudio already provides the raw data needed:
- `OfflineDiarizerManager` outputs overlapping `DiarizationResult.segments`
- `SortformerDiarizer` is explicitly overlap-aware
- The segments CAN overlap in time — we just discard this during assignment

**Key Insight:** We have the data; we're throwing it away.

---

## Simplified Implementation Recommendation

The plan's frame-level (10ms) resolution is overkill. A simpler segment-level approach:

### Step 1: Detect Overlapping Diarization Segments

```swift
func findOverlappingSpeakers(
    for segment: TimestampedSegment,
    in diarization: DiarizationResult
) -> [(speaker: String, overlap: TimeInterval)] {
    diarization.segments.compactMap { dSeg in
        let overlapStart = max(segment.start, dSeg.start)
        let overlapEnd = min(segment.end, dSeg.end)
        let overlap = max(0, overlapEnd - overlapStart)
        return overlap > 0.1 ? (dSeg.speaker, overlap) : nil  // 100ms threshold
    }.sorted { $0.overlap > $1.overlap }
}
```

### Step 2: Assign Primary + Secondary

```swift
let overlaps = findOverlappingSpeakers(for: segment, in: diarization)
segment.speaker = overlaps.first?.speaker ?? "UNKNOWN"
if overlaps.count >= 2 {
    segment.secondarySpeaker = overlaps[1].speaker
    segment.isOverlap = true
}
```

### Step 3: Update Protocol Format

```
[00:15] Alice: I think we should—
  ↳ [overlapping] Bob: wait, that's not right

[00:18] Alice: Okay, let me rephrase...
```

---

## Risks and Mitigations

| Risk | Mitigation |
|------|------------|
| False positive overlaps (alignment jitter) | 100ms minimum duration threshold |
| Three-way overlaps | Limit to 2 speakers (covers 75% of cases) |
| ASR confusion during overlap | Primary speaker heuristic (most overlap wins) |
| Protocol readability | Clear formatting (indented overlap notation) |

---

## Conclusion

The improvement plan's overlap handling approach is **logically sound** and addresses a real gap in the current implementation. The key insight is correct: we have overlap data from FluidAudio but discard it during speaker assignment.

**Recommended Next Steps:**

1. **Extend `TimestampedSegment`** with `secondarySpeaker: String?` and `isOverlap: Bool`
2. **Modify `assignSpeakers()`** to detect and preserve secondary speakers
3. **Update protocol generator prompt** to format overlaps clearly
4. **Add test cases** for overlapping speech scenarios (2 speakers talking simultaneously)

**Complexity:** Low-medium. Core logic change is ~50 lines; most work is in test coverage and protocol formatting.

---

## Appendix: Evidence Sources

### Codebase Files
- `DiarizationProcess.swift:28-71` — Current "winner takes all" assignment
- `WhisperKitEngine.swift:6-11` — `TimestampedSegment` definition (no overlap fields)
- `FluidDiarizer.swift` — Uses `OfflineDiarizerManager` / `SortformerDiarizer`
- `ProtocolGenerator.swift` — Prompt template for protocol generation

### Research
- Perplexity deep research on overlap-aware diarization (2024-2025)
- FluidAudio documentation via Context7 (v0.13.4)
- pyannote.audio 3.x overlap handling documentation

### Current Behavior Test
The dual-track pipeline (`assignSpeakersDualTrack`) already handles app/mic separation, but single-track overlap within app audio or mic audio is still lost.
