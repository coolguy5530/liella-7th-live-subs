# Liella! 7th LoveLive! ~Fly! MUSIC WORLD♪~ — Subtitle QC & Tracking

Private tracking repository for English subtitle QC, Whisper generation, and timing revisions for **Love Live! Superstar!! Liella! 7th LoveLive! ~Fly! MUSIC WORLD♪~** Blu-ray BOX (Disc 1 & Disc 2).

## Disc 1 — Yokohama Arena Day 1 (Feb 7, 2026)

- `liella-7th-lovelimkv-subs-tokyo.ass` — Yokohama Day 1 subtitle script (camera-cut snapped + PCM audio-synced MCs)
- `docs/qc-first-pass.md` — **MCs & Intermissions** QC notes (mirrors [Day 1 Google Doc — MCs & Intermissions](https://docs.google.com/document/d/1WTPhgmu-zmn2m3Yh1gEX9iS9bwPH27FzlkyIs_5EEsQ/edit?tab=t.0))
- `docs/mc-timing-adjustments.md` — Disc 1 MC keyframe snapping & Pass 2 audio-sync report
- `docs/songs-qc.md` — **Songs** flow-first lyric QC notes (mirrors [Day 1 Songs QC](https://docs.google.com/document/d/1WTPhgmu-zmn2m3Yh1gEX9iS9bwPH27FzlkyIs_5EEsQ/edit?tab=t.5cym90251gx4))
- `docs/glossary.md` — Official cast & character romanizations, call-and-response conventions, and canonical song/tour titles

## Disc 2 — Aichi Sky Expo Day 2 / Tour Finale (Mar 1, 2026)

- `liella-7th-lovelimkv-subs-aichi-day2.ass` — Aichi Day 2 subtitle script (**MCs & Intermissions first**, 916 cues; songs deferred to follow-up pass), generated via local `whisper-large-v3-mlx` with standardized `Clear Sans Bold` 70pt `MarginL/R = 60` styles, sample-exact synced intermissions, and per-MC camera-cut + PCM audio-sync timing commits
- `docs/aichi-day2-qc.md` — Aichi Day 2 QC overview, tour-finale notes, and 3-song setlist delta (mirrors [Aichi Day 2 Google Doc](https://docs.google.com/document/d/1jEP7gkKtq5MY1_9oCktKlSoCn2wMeZWpDLXDhDns9P0/edit))
- `docs/aichi-day2-mc-timing-adjustments.md` — Full 278-item MC timing & audio-sync log across MC1, MC2, and MC3 + Curtain Calls

## Local Video & Comparison Clips (gitignored)

Place Blu-ray rips in the repo root (ignored by `.gitignore`):

- `Liella! 7th LoveLive! -Fly! MUSIC WORLD- Blu-ray BOX DISC1_t00.mkv` (`1920×1080` H.264 @ `29.97 fps`, `pcm_s24le`, `2:58:21`)
- `Liella! 7th LoveLive! -Fly! MUSIC WORLD- Blu-ray BOX DISC2_t00.mkv` (`1920×1080` H.264 @ `29.97 fps`, `pcm_s24le`, `3:02:09`)
- Stacked before/after MP4 comparison clips with synced audio: `clips/` (Disc 1) and `clips/day2/` (Disc 2)
