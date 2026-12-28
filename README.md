# OLF Clip Gaming Global

Global (English) gaming clipping skill for HERMES, the foreign-market
clipping division of Olympus Forge (OLF): gameplay highlights,
streamer reactions, fast zooms and controlled SFX for TikTok,
YouTube Shorts, Instagram Reels and X.

This repo stands alone. It is the global twin of the local Indonesian
`olf-clip-gaming` skill: the locked editing benchmarks are identical
(50/50 seamless stack with no black band, hook MarginV 990 on the
gameplay panel, captions connected to the video, watermark only when
the brief orders it at the very bottom, HD and sharp, licensed SFX
catalog, -14 LUFS, HEPHAESTUS QC before upload, no em dash in
captions). Language, platforms, campaign sources (Whop / Content
Rewards / Clipping.net) and honest eligibility/disclosure rules are
adapted for the foreign market.

## How a Muse loads and uses this skill

1. Clone this repo (public, no token):
   `git clone https://github.com/xliamvr/olf-clip-gaming-global.git`
2. Read `skill.md` as the main SOP, then `references/parameters.json`
   for technical parameters and `workflow/workflow.md` for the flow.
3. Use the templates in `templates/` for brief intake, hook, caption,
   subtitles and the QC checklist.
4. Execute only after the rights gate passes: official campaign, own
   video, or creator permission. The real campaign brief overrides
   every default in this repo.
5. Every video uses three layers: this skill, `olf_academic_research`
   fact-checking, and the real brief. Send the render to HEPHAESTUS
   for QC and upload only after acc.

## Ready-to-use prompt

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

## Structure

```text
olf-clip-gaming-global/
├── README.md                  how to load and use this skill
├── skill.md                   practical SOP + parameters + prompt example
├── skill.yaml                 skill metadata
├── templates/
│   ├── brief-intake.md        brief form, rights gate, eligibility
│   ├── hook.md                3-variant hook template (English)
│   ├── caption.md             posting caption + disclosure + credit
│   ├── subtitle-style.ass     kinetic subtitle style 1080x1920
│   └── qc-checklist.md        QC checklist before sending to HEPHAESTUS
├── workflow/
│   └── workflow.md            brief -> moment -> edit -> QC -> output
├── references/
│   ├── research.md            methodology research notes
│   └── parameters.json        technical parameters for this pillar
└── LICENSE                    MIT, xliamvr - Olympus Forge
```

## Honest limits

This skill is an SOP and templates, not a viral promise and not a
substitute for the campaign brief. Moment scores only prioritise
review. A proxy or region setting does not change campaign
eligibility; identity stays honest, with no fake domicile or
borrowed numbers. Never invent platform/campaign rules, claims,
facts or numbers that are not in the source or brief.
