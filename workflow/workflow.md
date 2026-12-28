# Workflow: OLF Clip Gaming Global

## 1. Brief research
Fill `templates/brief-intake.md` from the real brief (Whop / Content
Rewards / Clipping.net campaign page or text Liam provides). Rights
gate first; campaign rules are never invented. Record platform,
duration, credit, disclosure, exclusivity, payout, deadline,
submission method and honest eligibility.

## 2. Prepare source and transcript
Download/receive the source file without altering the original. Use
official subtitles when available; otherwise transcribe with
Whisper/faster-whisper with word timestamps. Flag names and game
terms for manual spelling checks. Fact-check claims with
`olf_academic_research`.

## 3. Choose moments
Collect candidates from the signals that actually exist, score with
the weights in `skill.md`, drop near-duplicates. Write a one-line
reason per candidate. Check the anti-duplicate archive and submission
ledger so the same moment is never clipped or submitted twice for
the same account/campaign.

## 4. Hook and edit plan
Write 3 English hook variants (`templates/hook.md`), pick one, set
the layout (50/50 seamless stack by default), zoom/SFX points and
caption style. Hook position is locked at MarginV 990 on the
gameplay panel.

## 5. Edit and render
Frame-accurate cut with re-encode (FFmpeg), reframe 9:16 with each
panel filling its area exactly (no black band, letterbox or blur
strip), burn word-synced ASS captions, licensed SFX from the catalog
below the voice, loudnorm about -14 LUFS, export 1080x1920 H.264/AAC
faststart. Programmatic graphics use Remotion/GSAP paused-seek when
needed.

## 6. QC
Run `templates/qc-checklist.md`; view first/middle/last frames,
listen to word boundaries, probe resolution/duration/audio, match
credit, disclosure and campaign rules character by character. Then
send the render plus posting package to HEPHAESTUS. Fix every QC
comment and resend. Upload only after HEPHAESTUS declares acc.

## 7. Output and submission
Deliver MP4 + cover + posting package (`templates/caption.md`) +
moment score/reason + honest report of signals and approximations.
After posting, record the post in the submission ledger, keep proof
snapshots, submit inside the brief's window, and report the link and
submission status. Archive the used moment against duplicates.
