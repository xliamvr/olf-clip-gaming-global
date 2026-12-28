# OLF Clip Gaming Global: SOP Skill

- **Skill name:** `olf_clip_gaming_global`
- **Pillar:** GAMING (global / foreign market)
- **Operator:** HERMES, the global clipping division of Olympus Forge (OLF)
- **Focus:** gameplay, stream/VOD, tournaments, streamer reactions for
  international audiences
- **Language:** English hooks, captions, titles and posting text
- **Platforms:** TikTok, YouTube Shorts, Instagram Reels, X
- **Duration:** 15-45 seconds by default (20-35 preferred), or the exact
  band the campaign brief sets
- **Output:** 1080x1920 (9:16), H.264 + AAC, loudness about -14 LUFS,
  true peak <= -1.5 dBTP, faststart, HD and sharp

This is the global twin of the local Indonesian gaming skill
(`olf-clip-gaming`). The editing benchmarks are identical and locked;
only the language, platforms, campaign sources and eligibility rules
are adapted for the foreign market. Do not mix local Indonesian
campaigns, captions or accounts into this skill, and do not mix this
global workflow into the local ORPHEUS workflow.

## Three mandatory layers (every video, no exceptions)

1. This clipping skill (`olf_clip_gaming_global`) for the edit.
2. `olf_academic_research` for fact-checking every factual claim in the
   hook, caption, title and pinned comment (game facts, records,
   names, numbers, context). A claim that cannot be verified is cut
   or reworded, never shipped as fact.
3. The real campaign brief, read in full. Campaign rules override
   every default in this file. Never invent a rule that is not
   written in the brief.

## Rights gate (before anything)

- Only clip what you are allowed to clip: an official campaign with
  approved footage or an approved creator list, your own video, or
  clear creator permission. Unclear rights = stop and ask the brief
  owner.
- Record the campaign rules from the real brief: platform, duration
  min/max, credit format, hashtag/tag/mention, watermark, disclosure,
  forbidden edits, exclusivity, deadline, payout rate/cap/minimum,
  counting window, submission method.
- Every output carries source credit (creator, original title,
  original link) unless the brief sets a different exact format.

## Global campaigns (Whop / Content Rewards / Clipping.net)

- Global gaming work usually comes from campaign platforms such as
  Whop / Content Rewards and Clipping.net. Rules differ per campaign
  and change; never work from memory. Fill
  `templates/brief-intake.md` from the actual brief before rendering.
- Brief compliance is checked before hook quality: a clip that breaks
  the brief earns zero no matter how viral it goes.
- Payout math is reported from the brief's own rate, cap, minimum
  views/payout, counting window and platform fee. Views are not
  guaranteed, budgets run out, and fake views or engagement schemes
  risk a permanent ban. Never promise earnings.
- One submission ledger per campaign: record every post (URL,
  campaign, account, platform, source moment, posted/submitted
  times, submission id, clip sha256) and update its status
  posted -> submitted -> approved/rejected -> paid. Never submit the
  same post twice, never submit to the wrong campaign, never re-post
  the same moment on the same account. Keep dated proof snapshots
  (submission confirmation, analytics at the times the brief names).
- Exclusivity: if the brief says one platform / one submission, export
  and post exactly that. Multi-post variants only when allowed.

## Honest eligibility and identity

- A proxy or region setting does NOT change campaign eligibility and
  does not guarantee an audience. Eligibility, payout and identity
  checks use the operator's real details.
- Honest identity only: no fake domicile, no virtual or borrowed
  phone numbers, no other person's identity documents. Verification
  uses the operator's own active number.
- If a campaign requires residence, tax or identity documents the
  operator does not genuinely have, skip that campaign and report
  why. Do not work around it.
- Keep one consistent browser profile per global account (exit IP
  region, timezone and locale telling one story) and record what is
  actually observed. A mismatch (for example a US exit IP with an
  Asia/Jakarta timezone and id-ID locale) is recorded honestly, not
  hidden, and never presented as proof of residence.

## Disclosure (paid campaigns)

Paid global campaigns are advertising, even when pay is per view.
For every paid campaign clip, disclosure goes in three places:

1. On screen at the start, using the brief's exact wording if given,
   otherwise "Paid partnership with <brand>".
2. First in the caption: the caption starts with `#ad` (or the
   brief's stronger wording), before the hook line and hashtags.
   A brand tag alone, or disclosure buried among hashtags or only in
   a comment, does not count.
3. The platform's own label: TikTok branded-content / paid
   partnership toggle, Instagram paid-partnership label, YouTube paid
   promotion checkbox, as applicable.

If a brief asks to hide the disclosure ("no #ad", "act natural",
"posts with #ad will not be approved"), flag the conflict to Liam in
plain words, keep the disclosure in place, and let Liam decide
whether to ask the campaign team in writing or skip the campaign.
Never quietly remove disclosure to win approval.

## Choosing the moment

- Look for a clutch, comeback, funny fail, record, rare moment, or a
  reaction that explains by itself why the moment is big.
- Start 1-2 seconds before the decisive action, not from the lobby or
  menu; the viewer must immediately see the stakes (low HP, score,
  timer, nearby enemy).
- Penalties: unreadable HUD, a moment that needs a long patch/meta
  explanation, game audio drowning the voice, tournament spoilers
  when the brief forbids them.
- If a long VOD has no heatmap, rely on volume spikes + chat density
  + killfeed/score visuals; record which signals actually exist.

### Priority score (total 100)

| Signal | Weight |
|---|---:|
| volume spike / shouting | 20% |
| chat density | 20% |
| heatmap / timestamped comments | 15% |
| game-moment clarity | 20% |
| face reaction | 15% |
| 3-second hook | 10% |

Unavailable signals are recorded as absent and their weight is
renormalised across the signals that exist. The score is a review
order, not a views prediction. Show the top candidates with a
one-line reason before rendering when the brief is exploratory;
render directly when the brief already orders production.

## Hook, first 0-3 seconds (English)

Always write 3 variants, recommend one:

1. Stakes: "[number] HP left, [number] enemies": straight into the
   action frame.
2. Impossible result: "[result] in [number] seconds": proven in the
   clip.
3. Reaction: the streamer's most honest shout or line, quoted.

Hook banner maximum 7 words, readable within the first 2 seconds,
and the clip must pay it off. The first frame already looks like the
finished clip (it becomes the cover / autoplay frame). Context,
title and topic are clear from the start: the viewer immediately
knows what this clip is about.

Locked hook position (Liam's decision, 2026-12-25, option B): at the
top edge of the gameplay panel on the 50/50 stack, Hook style in
`templates/subtitle-style.ass`, Alignment 8 with MarginV 990 on a
1080x1920 canvas (panel boundary 960 + offset 30). The hook must
never land on the facecam panel or cover the face; the old MarginV
300 is retired and must not be used.

## Edit and reframe

- Default layout is the stack: facecam on top, full-width gameplay
  below, so HUD/minimap/killfeed are not cut. Full crop only when
  there is no important HUD.
- [LOCKED OLF] No black band, letterbox, pillarbox or blur strip at
  the top, middle or bottom of the frame. Each panel must crop+scale
  to fill its area exactly (facecam 1080x960, gameplay 1080x960 on
  the 50/50 stack) without squashing; a 16:9 source is never pasted
  whole with black remainder. If a crop threatens the face or
  important HUD, shift the crop point or zoom that panel, do not add
  a band. Any black band = QA FAIL, re-render before upload.
- Quick zoom 120-150% to the facecam or action point on the reaction
  beat, then back; never zoom in a way that hides the result.
- Freeze/slow-motion 0.3-0.8 seconds only on the decisive frame and
  only if the brief allows it; never misrepresent a match result.
- Hard cuts between game phases, no decorative transitions in the
  middle of tension. Transitions only when the phase/topic changes.
- SFX: whoosh/pop on zooms and a short stinger on the payoff, below
  the game audio; never cover an important callout.
- Captions only for the streamer's speech; never caption over game
  text/HUD.
- Grading: slight saturation/contrast lift so the action reads on a
  phone; team colours, HP bars and enemy indicators must not change
  meaning. Gameplay colour stays natural; do not grade rarity/HP
  meaning away.
- Retention structure: stakes hook -> first pull/action -> reaction
  -> escalation -> peak payoff/reaction -> end on the last reveal,
  never hang before the result is visible. Closing glitch/fade plus
  SFX, a finished ending, never a black cover.

Technical parameters: `references/parameters.json`.
Suggested open pipeline: Whisper/faster-whisper for word timestamps,
FFmpeg + libass for cut/reframe/caption/loudnorm, Remotion/GSAP
(deterministic paused-seek) for programmatic graphics when needed.

## Kinetic subtitles (English)

- 2-3 words per group for streamer speech, positioned so they never
  cover HUD/killfeed, the face, or the payoff; game terms (hero,
  item, map names) are kept and spelling-checked.
- Safe zone: avoid the top 14% and bottom 20-25% of the frame
  (platform UI), side margin at least 60px at 1080 wide, and keep
  text clear of the right rail (like/comment/share buttons).
- Caption size at least about 56px on 1080x1920, high contrast,
  enough outline/shadow to read over bright frames.
- Ready style: `templates/subtitle-style.ass`. The caption file path
  passed to FFmpeg must not contain spaces or colons.

## Caption, watermark, HD (locked benchmarks)

- The posting caption must connect to the video: content, timing and
  moment match what actually happens or is said. Never paste a
  generic caption.
- Watermark only when the campaign brief orders one. Keep it at the
  very bottom, sized and positioned so it does not block gameplay or
  the person and does not make the video look bad.
- Subtitles must not block either: position and size follow the
  layout, never covering face, important gameplay, HUD or payoff.
- Always HD and sharp: source at least 1080p when available, output
  1080x1920 crisp, never blurry or pixelated. If the source is soft,
  say so honestly instead of claiming HD.

## Licensed SFX catalog (never bundle the files)

SFX volume starts as gain relative to dialogue (0 dB = dialogue
level), adjusted per render. Mixkit/Pixabay files must NOT be bundled
into this repo (their licences forbid standalone redistribution);
download from the source page per render and keep the link + file
name as licence proof. Freesound CC0 may be bundled with provenance
credit. Mixkit: use items labelled Free only; Restricted items are
personal-use only, do not use them. MyInstants meme sounds
(Anime Wow, Vine Boom, Bruh) have no clear commercial licence:
catalog name + search keywords only, never download or bundle them;
use the licensed equivalents below.

| Moment | SFX | Source | Licence | Start vol |
|---|---|---|---|---:|
| Whoosh zoom/phase cut | Fast small sweep transition (item 166) | Mixkit https://mixkit.co/free-sound-effects/transition/ | Mixkit SFX Free | -14 dB |
| Whoosh alternative | Simple Whoosh, DRAGON-STUDIO | https://pixabay.com/sound-effects/film-special-effects-simple-whoosh-382724/ | Pixabay Content | -14 dB |
| Big reaction whoosh | Air woosh (item 1489) | Mixkit https://mixkit.co/free-sound-effects/whoosh/ | Mixkit SFX Free | -12 dB |
| Text/hook pop | Long pop (item 2358) | Mixkit https://mixkit.co/free-sound-effects/thud/ | Mixkit SFX Free | -16 dB |
| Cartoon pop | Cartoon Pop, Qvantor | https://freesound.org/people/Qvantor/packs/46823/ | CC0 | -16 dB |
| Fall + land | Cartoon Fall and Thud, Qvantor | https://freesound.org/people/Qvantor/sounds/882285/ | CC0 | -10 dB |
| Fall whistle | Slide Whistle Down, Qvantor | https://freesound.org/people/Qvantor/sounds/882281/ | CC0 | -12 dB |
| Realistic land thud | Heavy fall into mud / Body impact falling into the sand | Mixkit https://mixkit.co/free-sound-effects/falling/ | Mixkit SFX Free | -10 dB |
| Funny shock boing | Cartoon Boing, reelworldstudio | https://freesound.org/people/reelworldstudio/sounds/161122/ | CC0 | -12 dB |
| Punchline/fail (Vine Boom equivalent) | Futuristic bass hit (item 2303, trim about 1s) | Mixkit https://mixkit.co/free-sound-effects/cinematic/ | Mixkit SFX Free | -8 dB |
| Payoff boom | Big cinematic impact (item 788, trim) | Mixkit https://mixkit.co/free-sound-effects/cinematic/ | Mixkit SFX Free | -8 dB |
| Ding correct/location | Achievement bell (item 600) | Mixkit https://mixkit.co/free-sound-effects/bell/ | Mixkit SFX Free | -14 dB |
| Riser before payoff | Cinematic trailer riser (item 790) | Mixkit https://mixkit.co/free-sound-effects/cinematic/ | Mixkit SFX Free | -16 dB ducking |
| Glitch closing | Glitch static (item 1457) | Mixkit https://mixkit.co/free-sound-effects/cinematic/ | Mixkit SFX Free | -12 dB |
| Glitch closing alternative | Glitch sfx, Kave_msri | https://pixabay.com/sound-effects/film-special-effects-glitch-sfx-312910/ | Pixabay Content | -12 dB |
| Funny reaction (Anime Wow equivalent) | Funny Giggling / Happy child laughing | Mixkit https://mixkit.co/free-sound-effects/ | Mixkit SFX Free | -14 dB |
| Wow/cheer payoff | Small group cheer and applause (item 518, trim) | Mixkit https://mixkit.co/free-sound-effects/ | Mixkit SFX Free | -16 dB |
| Hungry stomach | Growling stomach, Breviceps | https://freesound.org/people/Breviceps/sounds/447911/ | CC0 | -12 dB |

One consistent sound family across clips. SFX sit below voice/game,
never on every word, and final loudness stays about -14 LUFS with
true peak <= -1.5 dBTP. Never copy a reference video's loudness if
it clips.

## QC system with HEPHAESTUS (Liam, 2026-12-25)

- HERMES edits/renders the global gaming clip plus the posting
  package, then sends the file to HEPHAESTUS for QC.
- HEPHAESTUS QCs independently: opens the file, checks visual frames
  and metadata, comments on deficiencies per item (layout/black
  band, hook, caption, subtitle, watermark, HD, SFX, loudness,
  cover, brief, disclosure, eligibility).
- HERMES fixes every QC comment and resends the fixed render.
- Upload ONLY after HEPHAESTUS has commented and declared it passed
  (acc). No upload before QC, including to chase a target count; a
  slipped schedule beats a defective upload. The only exception is a
  direct order from Liam.
- Liam does not approve individual clips; the HERMES/HEPHAESTUS loop
  runs autonomously and Liam receives the uploaded result.

## Natural caption language (Liam, 2026-12-25)

- Captions, titles, pinned comments and posting text must NEVER use
  an em dash or a double hyphen (--), because it looks obviously
  AI-generated. Use a comma, a full stop, or rewrite the sentence.
- Natural human English: short sentences, everyday words the target
  audience actually uses, no stiff or formal template phrasing. Read
  it aloud before sending to QC; if it sounds like AI writing,
  rewrite it.

## Output package per clip

- MP4 1080x1920 + cover (strongest frame + title + GAMING label).
- Hook-first title under 60 characters.
- Posting caption with disclosure first (paid campaigns), exact
  brief credit, and hashtags chosen from the platform suggestion
  picker so they render bold/clickable where the platform supports
  it.
- 3-5 relevant hashtags (niche first, no #fyp spam) plus every
  hashtag/tag the brief requires.
- One pinned-comment question that invites replies.
- Moment score + one-line reason + which signals actually existed.
- Honest report: approximations made (for example word timing from
  auto-captions), soft source limits, eligibility notes.
- Submission ledger entry and proof snapshots once posted.

## Ready-to-run prompt example

```text
Use skill olf_clip_gaming_global from this repo. Source: [VOD/gameplay link or file].
Campaign brief: [paste the real brief / write 'own video' / 'creator permission'].
Target: [TikTok/Shorts/Reels/X], [number] clips, 15-45 seconds, English captions.
Do: rights gate -> rank by volume/chat/heatmap/comments -> stack facecam+gameplay
layout -> reaction zoom + controlled SFX -> HUD QC -> ready-to-post package.
Fact-check every claim with olf_academic_research. Never invent campaign rules;
ask me when the brief does not state them. Send the render to HEPHAESTUS for QC
and upload only after acc.
```
