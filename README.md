# AI UGC Video Pipeline

> No code in this repository. The production codebase is proprietary. This is an architecture writeup and decision log documenting system design, technology choices, and the evaluation process behind them.

---

## What this builds

A fully automated pipeline that takes a marketing script and produces an MP4 of a photorealistic avatar speaking it directly to camera, with synchronized audio.

Target output: avatar speaking to camera, audio synced, clean background, exportable as MP4.

---

## Pipeline architecture
```
Script → TTS → Avatar API → MP4
```

**Stage 1: TTS**
Input: text script. Output: 24kHz mono audio file.
Production: Kokoro (`af_heart` voice, 24kHz mono), validated the pipeline end-to-end and cleared the quality bar.

**Stage 2: Avatar animation**
Input: audio from Stage 1 + selected avatar. Output: rendered MP4.
Production: HeyGen Avatar III at $1/min of output video.
This was the hardest stage to close. See the full evaluation below.

**Stage 3: Post-processing (planned, not in V1)**
FFmpeg for format normalization and compositing.

---

## Open-source avatar evaluation

The goal was a realism bar sufficient to pass as a real person speaking to camera. Five models were evaluated in sequence. All were eliminated.

The evaluation converged on a structural insight: open-source avatar models split into two architectural classes, and both classes have ceilings that no tuning or compute change can fix.

---

### Class 1: Mouth-region compositing

These models take a source video or image, replace only the mouth and face region with a neural-generated lip-sync patch, and composite it back onto the original frame. Everything outside the patch (body, shoulders, hands) is copied unchanged from the source.

**SadTalker**
Eliminated at architecture review before running inference. SadTalker animates only the head region of a still photo using facial keypoints. No body motion, no gesture, no shoulders. The output is a talking portrait: a face moving on a frozen frame. No parameter adjustment fixes a model not designed to animate the body.

**Wav2Lip**
The first model that ran end-to-end without crashing. Eliminated on output quality. Wav2Lip crops a roughly 96x96 pixel region around the mouth, runs a lip-sync discriminator on that crop, and composites it back. Two problems follow directly from this design: the mouth patch is visibly softer than the surrounding face and the seam is detectable; and everything outside the patch is static or copied from the driving clip. Output was functional but immediately readable as synthetic.

**MuseTalk 1.5**
Lip quality is genuinely better than Wav2Lip: tighter sync, more natural mouth region. Same architectural ceiling. MuseTalk also replaces only the face and mouth region and composites it back onto the source. A cleaner mouth patch on a static body is still a static body. This is a ceiling improvement within the class, not a class upgrade.

**LatentSync 1.6**
Never produced output. Requires approximately 18GB VRAM; the local machine has 8GB. Silent OOM kill on every inference attempt, no traceback. Additionally, LatentSync belongs to the same mouth-compositing class, so even with sufficient compute it would have hit the same body-static ceiling. Cut without further investment.

At this point the entire mouth-compositing class was eliminated as an architectural category.

---

### Class 2: Full-motion generation

These models generate full-body movement from a still photo driven by audio. No source video required, no compositing. Body motion and gestures are synthesized from scratch.

**EchoMimicV2**
The only full-motion open-source model evaluated. Cannot run locally (requires 12GB+ VRAM). A dedicated Colab notebook was built targeting the free T4 (approximately 15GB VRAM), with model weights persisted to Google Drive to avoid re-downloading each session.

Two blocking issues required fixes before inference was possible:

1. Colab's Python 3.12 removed `pkgutil.ImpImporter`, causing a crash chain through moviepy → pygame → pkg_resources. Fixed by stubbing both moviepy preview files at session start.
2. Default face detection produced a face-blob artifact in output. Fixed by switching to MTCNN for face cropping.

After both fixes, inference ran successfully. The output was eliminated on realism: face texture had characteristic synthetic smoothness, hair motion was physically wrong, and body movement had uncanny-valley quality that any viewer would clock as fake.

The obvious next step would be renting a cloud GPU to unlock open-source models larger than what Colab's T4 can handle, ones that might close the realism gap through sheer scale. But this is not a compute problem. Realism does not scale with model size here. The gap is training data volume and proprietary post-processing pipelines that commercial APIs have spent years building. No amount of additional VRAM changes that.

---

## Why HeyGen

After eliminating both model classes, the conclusion was that open-source full-motion generation is not at production realism parity with commercial APIs. HeyGen Avatar III was selected: API-accessible, photorealistic output, handles lip sync and body motion internally, $1/min of output video. It fits the pipeline as a clean drop-in for Stage 2.

---

## Current status

| Stage | Status |
|---|---|
| TTS (Kokoro POC) | Complete |
| Avatar (HeyGen integration) | In Progress |
| Post-processing (FFmpeg) | Planned, not in V1 scope |
