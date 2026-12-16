# Liella! 7th LoveLive! ~Fly! MUSIC WORLD♪~ (Aichi Day 2 — Tour Finale) — Subtitle QC

- **Show:** Aichi Sky Expo (Hall A), March 1, 2026 (Tour Finale / 千秋楽 — Blu-ray BOX Disc 2)
- **Video:** `Liella! 7th LoveLive! -Fly! MUSIC WORLD- Blu-ray BOX DISC2_t00.mkv` (`1920×1080`, `29.97 fps`, `3:02:08.92`, 41 chapters)
- **Subtitle File:** `liella-7th-lovelimkv-subs-aichi-day2.ass`
- **Google Doc:** [Liella! 7th Live (Aichi Day 2) QC](https://docs.google.com/document/d/1jEP7gkKtq5MY1_9oCktKlSoCn2wMeZWpDLXDhDns9P0/edit)

## Generation & Quality Standards Applied Upfront

- **Transcription:** Local `mlx-community/whisper-large-v3-mlx` with word-level Japanese timestamps across all 7 spoken/intermission windows (`0.00s` drift sample-exact 16 kHz mono WAVs), plus anti-loop re-transcription of Natsumi's C&R (`0:18:38–0:19:15`) and mid-show callouts (`1:01:14`, `1:35:29`).
- **Styles & Wrapping:** All 11 member styles + `Group` + `Audience` standardized on `Clear Sans Bold, 70pt, MarginL/R = 60, MarginV = 45`. Verified `0` `Default` style leaks, `0` fullwidth `～` tofu boxes (all ASCII `~`), `0` spoken cues > 105 chars (all ≤ 2 rows), Canadian English throughout, and consistent terminal periods.
- **Pre-Recorded Intermissions:** Sample-exact FFT waveform cross-correlation against Disc 1:
  - Intermission 1: `+71.744s` (`corr = 0.901`, `0.000s` drift) — Shiki `Default` leak fixed, `practise` → `practice`.
  - Intermission 2: `+62.160s` (`corr = 0.759`, `0.000s` drift) — Tomari's 152-char line split to ≤2 rows, `you lot` → `you guys`.
  - Intermission 3 Part A: `-14.230s` (`corr = 0.900`, `0.000s` drift) — incorporates approved natural rewrite (`"Oh, right! I didn't notice until we got back from that world—"`).
  - Intermission 3 Part B (`2:06:54–2:09:58`): **Brand-new Aichi Day 2 OniNuts Special** hosted by Natsumi, Wien Margarete, and Tomari (filmed via Shiki's multipurpose robot).
- **Aichi Tour Finale Highlights & Verified Facts:**
  - Nagoya/Aichi local jokes preserved: Sumire's `"Happy, happy, dera happy!!"`, Ren's kushikatsu, Natsumi's `0%` battery, Tomari's `"evidence vs. ebi-dance"`.
  - Stage-slide verified announcements in MC3:
    1. **JAXA × Love Live! Superstar!!** 2026 ISAS collaboration (Sumire).
    2. **Liella! to Musubu Project** (`Liella!と結ぶプロジェクト`, Kanon & Margarete): Mini-Album (`July 8, 2026`, 4 tracks / 5 editions), Fan Disc Vol. 2, Yuigaoka Sports Festival (`September 5–6, 2026`, Tokyo Metropolitan Gymnasium Main Arena), and special livestream (`Friday, March 6` — verified against official schedule, correcting Whisper's "March 3").
  - **Double Encore:** Ch39 audience sing-along of `Sing! Shine! Smile!` (`2:54:05–2:58:31`, synced `+3367.73s` via FFT envelope correlation, `corr = 0.680`) + Curtain Call #2 (`2:58:32–2:59:32`).
- **Setlist Delta vs. Disc 1 (3 Swaps):**
  - `M23. Jump Into the New World` (Ch27, `1:47:18–1:49:03`)
  - `EN3. UNIVERSE!!` (Ch36, `2:43:17–2:48:31`)
  - `EN4. TO BE CONTINUED` (Ch37, `2:48:31–2:51:39`)
  - All other 26 shared songs (+ M25 Reprise + Ch39 Double Encore) have pre-computed FFT envelope cross-correlation offsets (`corr = 0.49–0.79`) ready for the follow-up Songs pass; the active `.ass` currently contains **MCs & Intermissions only (916 cues)** so they can be reviewed cleanly first.
