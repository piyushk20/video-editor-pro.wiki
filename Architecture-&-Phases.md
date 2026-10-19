# Architecture & Production Pipeline

Video Editor Pro processes media through a deterministic, modular 5-phase pipeline. Each phase is self-contained and outputs structured JSON or media files.

---

## Phase 0: Ingestion, Normalization & Silence Trimming
**Scripts:** `tools/phase0_input_handler.py`, `tools/silence_remover.py`

### Capabilities:
- Ingests local media (`.mp4`, `.mov`, `.wav`, `.mp3`), audio podcasts, web URLs (YouTube / direct stream), or infographics.
- **⚡ Autonomous Silence & Pause Trimmer**:
  - Detects dead air and conversational pauses with FFmpeg `silencedetect` (threshold `-32dB`, `min_silence=0.35s`).
  - Preserves natural speech cadence with **80ms breath cushion** padding before and after vocal bursts.
  - Applies **20ms audio micro-crossfades** (`afade=t=in` / `afade=t=out`) across split boundaries to prevent digital clicks/pops.
  - Trims footage *before* transcription so that all downstream subtitle timestamps, director cues, and B-roll match the tightened timing.
- Probes media stream properties via `ffmpeg` / `ffprobe`:
  - Width, height, aspect ratio
  - Frame rate (FPS) and video codec
  - Audio channels and sample rate
- Sets up standard project folders and outputs a normalized `manifest.json`.

---

## Phase 1: Whisper Transcription & Semantic Analysis
**Script:** `tools/phase1_analyser.py`

### Capabilities:
- Extracts audio to high-quality WAV.
- Transcribes speech using **Faster-Whisper** with word-level precision timestamps.
- Generates:
  - Timestamped subtitle file (`transcript.srt`)
  - Full transcript metadata (`transcript.json`)
  - Hook detection (first 5 seconds scoring)
  - Key thematic takeaways, quotable moments, and chapter markers
  - Semantic content analysis (`content_analysis.json`)

---

## Phase 2: Creative Director & Pacing
**Script:** `tools/phase2_director.py`

### Capabilities:
- Formulates pacing, b-roll triggers, kinetic caption timing, and graphic placements.
- Enforces user rules (e.g. 9:16 vertical layout, upper safe-zone graphics).
- Outputs `edit_plans/<project_name>_edit_plan.json` containing:
  - Cut points and segment timings
  - B-Roll cue timestamps and contextual search queries
  - Motion graphics cue timestamps, text, and layout coordinates
  - Highlight reel short cut lists

---

## Phase 3: Visual Sourcing & Motion Graphics
**Scripts:** `tools/phase3_broll_sourcer.py`, `tools/scrapling_broll_provider.py`, `tools/generate_motion_graphics.py`

### Capabilities:
1. **Autonomous B-Roll Sourcing via Scrapling**:
   - Scrapes copyright-free 4K/1080p stock footage from Pexels without API keys.
   - Respects orientation filters (`portrait` for 9:16, `landscape` for 16:9).
   - Enforces unique clips per scene (`exclude_ids`).
   - Logs full provenance and licensing in `broll_sources.md`.
2. **Motion Graphics Card Suite**:
   - Generates high-contrast RGBA motion cards (Pillow) with rounded borders and drop shadows.
   - Locked to the upper safe zone (`y: 120–600`), never covering the speaker's face.

---

## Phase 3.5: Director Script, Storyboard & Approval Gate
**Scripts:** `tools/generate_script_storyboard.py`, `studio_server.py`

### Capabilities:
1. **Crisp Professional Dialogue Formatting**:
   - Parses Whisper raw transcripts into high-impact, punctuated broadcast lines.
   - Breaks the video into discrete scenes with exact timestamps (`00:00 – 00:10`).
   - Assigns conversational pacing tags (e.g. `Strong Hook Delivery`, `Pillar Concept Emphasis`, `Climactic Punchline`).
2. **Visual Snippet Storyboarding**:
   - Pairs every dialogue beat with its visual cue (Motion Card preview, 4K B-Roll clip snippet, or centered host camera).
   - Outputs both machine-readable `storyboard.json` and formatted `DIRECTOR_SCRIPT.md`.
3. **Pre-Render Confirmation Gate**:
   - When "Confirm Script Before Render" is enabled in Studio UI, the pipeline pauses after Phase 3.
   - Displays an approval banner with a direct "Approve & Render Master" button.
   - Prevents unnecessary multi-minute video rendering until the creator confirms timing and visuals.

---

## Phase 4: Master Assembly & Mastering
**Scripts:** `tools/phase4_editor.py`, `tools/render_vertical_master.py`

### Capabilities:
- **Universal Dynamic Engine**: Accepts any project name via CLI or API (`python render_vertical_master.py <project_name>`).
- **Vertical Canvas (1080×1920)**: Builds dual-layer video with ambient blurred background (`gblur=sigma=28`) and centered foreground video (`scale=1080:608`).
- **B-Roll Cutaways**: Injects smooth Ken Burns pan/zoom camera moves with alpha transitions.
- **Graphic Overlays**: Overlays RGBA graphic cards via FFmpeg `overlay` filter with fade-in/fade-out expressions.
- **Kinetic Subtitles**: Burns high-contrast captions in the lower third margin (`MarginV=180` / `y: 1740`).
- **Broadcast Audio**: Normalizes speech loudness to **-14 LUFS** standard.
- **Companion 16:9 Master**: Simultaneously renders a 1920×1080 widescreen companion video.
- **Highlight Shorts**: Extracts 15s–45s standalone shorts into `shorts/`.
- **Universal Output Folder Sync**: Automatically synchronizes all rendered deliverables to the root `output/<project_name>/` and `renders/<project_name>/`.

---

## 🕸️ Knowledge Graph Architecture (Graphify)
**Path:** `graphify-out/`

The entire codebase is indexed into a connected knowledge graph using [Graphify](https://github.com/Graphify-Labs/graphify):
- **143 Nodes & 241 Edges** mapped across 16 core Python and JavaScript modules.
- **14 Identified Communities** clustering Ingestion, Speech Analysis, Director Planning, B-Roll Sourcing, Motion Graphics, Vertical Mastering, and Studio Server.
- **Interactive D3 Visualizer**: Hosted live at `http://localhost:8090/graphify-out/graph.html` and bundled in `graphify-out/graph.html`.

---

## 📁 Dedicated Project Folder Standard

Every processed video resides in a self-contained directory under both `output/<project_name>/` and `agentic-video-studio/renders/<project_name>/`:

```
output/<project_name>/
├── full_episode_9x16_vertical.mp4      # Primary 9:16 master (1080×1920)
├── full_episode_16x9_horizontal.mp4    # 16:9 widescreen companion
├── shorts/                             # Highlight reels (9:16 & 16:9)
│   ├── Highlight_1_9x16.mp4
│   └── Highlight_2_9x16.mp4
├── storyboard.json                     # Complete timestamped storyboard
├── DIRECTOR_SCRIPT.md                  # Human-readable broadcast script
├── transcript.srt                      # Word-level timestamped captions
├── transcript.json                     # Full transcript payload
├── edit_plan.json                      # Director edit plan
├── review_score.json                   # Quality score
├── graphics/                           # Rendered motion cards
└── DELIVERY_REPORT.md                  # Comprehensive delivery report
```
