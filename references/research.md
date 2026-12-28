# Methodology research notes: GAMING GLOBAL

This skill adapts the proven local OLF gaming benchmarks to the
global market. The editing method comes from the local
`olf-clip-gaming` skill (reference audits of gaming/gacha reaction
clips, 2026-12-24, and Liam's locked decisions of 2026-12-25); the
global campaign, disclosure and eligibility rules come from the
earlier `olf-global-clipping-skill` research. Concepts were rewritten
as an original Olympus Forge SOP; no vendor code, templates, assets
or promotional text were copied.

## Locked editing benchmarks carried over unchanged

- 50/50 seamless stack, facecam top and gameplay bottom, each panel
  crop+scale to exactly 1080x960. Black band, letterbox, pillarbox
  or blur strip anywhere = QA fail, re-render before upload.
- Hook maximum 7 words at the top edge of the gameplay panel,
  MarginV 990 on 1080x1920, readable in the first 2 seconds, paid
  off by the clip. The old MarginV 300 position is retired.
- Captions connected to the video, kinetic 2-3 word groups, never
  covering face, HUD, killfeed or payoff.
- Watermark only when the brief orders one, at the very bottom.
- HD and sharp output 1080x1920; soft sources stated honestly.
- Licensed SFX catalog with per-item sources; Mixkit/Pixabay/
  MyInstants files are never bundled into the repo.
- Loudness about -14 LUFS, true peak <= -1.5 dBTP, even when a
  reference video is louder and clipping.
- HEPHAESTUS QC gate: render is sent for independent QC, upload only
  after acc.
- No em dash or double hyphen in captions, titles or pinned
  comments; natural human language.
- Three layers on every video: clipping skill, academic fact-check,
  real brief.

## What changed for the global market

- English hooks, captions, titles and posting text, written for the
  target audience rather than translated word for word.
- Platforms TikTok, YouTube Shorts, Instagram Reels and X from one
  1080x1920 master, with per-platform safe zones and labels.
- Campaign sources Whop / Content Rewards and Clipping.net, with a
  per-campaign brief intake, submission ledger and proof snapshots.
- Paid-campaign disclosure in three places by default: on screen,
  first in the caption, and the platform label. A brief asking to
  hide disclosure is flagged, never quietly obeyed.
- Honest eligibility: a proxy or region setting does not change
  eligibility and never proves residence; identity, domicile and
  phone verification stay real, with no fake domicile or borrowed
  numbers. Campaigns the operator is not genuinely eligible for are
  skipped and reported.

## Tooling lessons kept from the local research

- Multimodal moment detection (speech + visual + audio + emotion)
  beats transcript-only ranking for low-dialogue gaming; scores
  prioritise human review and never promise views.
- Separate moment selection from finishing; do not hide a weak
  moment under busy effects.
- Open pipeline (Whisper/faster-whisper, FFmpeg + libass,
  Remotion/GSAP deterministic paused-seek) keeps every decision
  auditable and repeatable.
