# AI Micro-Drama Pipeline

A free-compute production pipeline for vertical AI micro-dramas (60–90s episodes),
built and documented from a real first-episode production.

## Pipeline

1. **Script & storyboard** — one conflict, one reversal, one unanswered question per episode; 3-second hook; shot budget decided before writing.
2. **First frames (Colab, single T4 15GB)** — SDXL fp16 + IP-Adapter + ControlNet for character-consistent frames; style/character anchors reused verbatim.
3. **Image-to-video (Kaggle, dual T4)** — Wan2.2 TI2V-5B for volume, A14B GGUF Q4 + LightX2V 4-step LoRA for hero shots; two independent instances in parallel, every clip saved immediately.
4. **Narration, subtitles, editing** — CosyVoice / GPT-SoVITS narration, faster-whisper subtitle alignment, ffmpeg assembly at 1080×1920.
5. **Publishing** — AI-content labeling per platform rules, fixed schedule, retention-based iteration.

Cost discipline: hero shots only where motion matters, static push-ins elsewhere,
one retry per failed generation, hard weekly compute caps with stop rules.

## Contents

- `docs/manual.md` — full production manual (topic selection, hooks, script structure,
  shot language, image/video pipelines, editing, publishing, platform rules, scheduling)
- `docs/github-projects-review.md` — reviewed open-source projects for each pipeline stage,
  with license and hardware-fit notes
- `templates/` — episode breakdown, storyboard, character card and QC checklists
- `examples/` — a complete worked example: script, storyboard and per-shot prompts
  for episode 1 of a suspense micro-drama

## Notes

- No paid courses or paid tools required; every stage has a free/open-source route.
- License warnings are documented (e.g. non-commercial model weights to avoid).
- Parameters are starting points; calibrate single-clip timing on your own hardware
  before committing to a production cadence.
