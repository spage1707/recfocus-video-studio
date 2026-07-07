<div align="center">

# RecFocus Video Studio

**Programmatic short form video kit.**

![Status](https://img.shields.io/badge/Status-Active-653DF4?style=for-the-badge)
![Type](https://img.shields.io/badge/Type-Internal%20product-2D2D2D?style=for-the-badge)
![Source](https://img.shields.io/badge/Source-Private-E8222C?style=for-the-badge)

</div>

---

### What it is

Video Studio turns video production into code. Reels are defined as a timeline of motion graphics, narrated with local text to speech, captioned from automated transcription, and rendered through an ffmpeg pipeline. It produces finished vertical videos with no manual editor in the loop.

### Key capabilities

- **Timeline driven motion graphics.** All animation lives in a single scrubable timeline so every frame is deterministic.
- **Local narration.** Text to speech runs locally, so there is no per render API spend.
- **Automated captions.** Transcription drives synced subtitles automatically.
- **Reusable recipes.** A template and recipe system for repeatable formats, with a self review pass that catches weak hooks and pacing.
- **Render pipeline.** ffmpeg based export tuned for the vertical short form spec.

### Architecture

<div align="center">

![Node.js](https://img.shields.io/badge/Node.js-2D2D2D?style=flat-square&logo=nodedotjs&logoColor=FFFFFF)
![FFmpeg](https://img.shields.io/badge/FFmpeg-2D2D2D?style=flat-square&logo=ffmpeg&logoColor=FFFFFF)
![Local TTS](https://img.shields.io/badge/Local%20TTS-2D2D2D?style=flat-square)

</div>

Node based render kit driving a timeline animation engine, local text to speech, local transcription, and an ffmpeg export stage. Designed for zero API cost at render time.

---

<div align="center">

Source is private. This is an internal production tool.

[Back to profile](https://github.com/spage1707) · [recfocus.com](https://recfocus.com)

</div>
