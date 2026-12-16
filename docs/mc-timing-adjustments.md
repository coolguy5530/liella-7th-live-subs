# MC Timing Adjustments — Shot-Change Snapping & Gap Chaining

Scope: **MCs only** (`MC1`, `MC2`, `MC3` + Curtain Call). Songs, animated intermissions, dialogue text, and styles are untouched.

## Guidelines & Methodology

Synthesized from **Aegisub Timing Post-Processor (TPP)** fansubbing conventions, the **Netflix Timed Text Style Guide** (24 fps shot-change rules scaled to this Blu-ray's `30000/1001` = `29.97` fps, `33.37 ms/frame`), and `autosub/pipeline/format/timing.py`:

- **Visual shot changes (not periodic GOP IDR frames):** Detected against `DISC1_t00.mkv` via `ffmpeg scdet` and visually verified frame-by-frame. Converted using Aegisub midpoint centisecond rounding between frame `k-1` and cut frame `k` so swaps land on the exact first frame of the new shot in `mpv`, `VLC`, and `libass` with zero 1-frame bleed.
- **Close flashing gaps (`< 500 ms` / `< 15f`):** Gaps too short to read as a pause blink the subtitle box off and back on. If a camera cut falls in/near the gap, both `End` and next `Start` snap to the cut; otherwise `End` extends forward to meet next `Start` seamlessly (0-frame gap).
- **Swap chained cues on camera cuts (`±9f` / `≤ 300 ms`):** When two chained lines swap just before or after a hard camera cut (with no concurrent line straddling the cut), move the shared swap point onto the exact cut frame.
- **Standalone cut boundaries:** Pull pre-cut pop-in starts (`1–7f` before cut) forward to cut; pull late starts (`1–8f` after cut) back to cut; extend early ends (`1–10f` before cut) forward to cut; trim post-cut bleeds (`1–7f` past cut) back to cut. Minimum duration floor `≥ 500 ms` enforced; intentional multi-speaker overlaps preserved.

## MC1 — Opening & Intros (`0:10:21` – `0:22:01`) (42 adjustments)

| Line(s) & Speaker | Type | Old Timing | New Timing | Delta | Context |
|---|---|---|---|---|---|
| L247 (Kanon) | Start → Cut (Late start) | Start 0:10:37.82 | Start 0:10:37.69 | -4f (-130ms) | `Thank you so much!` |
| L251→L252 (Ren → Kanon) | Close Flash Gap | 0:10:58.37..0:10:58.78 | End 0:10:58.78 | +12f (+410ms) | `Amazing!` → `Everyone, thank you!` |
| L253 (Sumire) | End → Cut (Trim bleed) | End 0:11:02.23 | End 0:11:02.04 | -6f (-190ms) | `Thank you!` |
| L254→L255 (Kanon → Group) | Swap → Cut | Swap 0:11:08.96 | Swap 0:11:08.78 | -5f (-180ms) | `And now, we're the school idols of ` → `Liella!` |
| L257→L258 (Kanon → Margarete) | Swap → Cut | Swap 0:11:21.96 | Swap 0:11:22.03 | +2f (+70ms) | `First off, please let us introduce ` → `Okay!` |
| L262→L263 (Audience → Margarete) | Gap + Swap → Cut | 0:11:39.96..0:11:40.19 | Swap 0:11:40.02 | Gap 7f (230ms) | `Margarete-chan!` → `I'll... No, WE will teach you what ` |
| L283→L284 (Kinako → Audience) | Swap → Cut | Swap 0:12:57.91 | Swap 0:12:57.76 | -4f (-150ms) | `Good evening, everyone-ssu!` → `Good evening-ssu!` |
| L290→L291 (Kinako → Kinako) | Swap → Cut | Swap 0:13:28.91 | Swap 0:13:28.86 | -2f (-50ms) | `Thank you-ssu!` → `Today I want to have lots of fun si` |
| L297→L298 (Sumire → Sumire) | Swap → Cut | Swap 0:14:02.91 | Swap 0:14:03.16 | +7f (+250ms) | `Galaxy!` → `Ah, perfect! Totally perfect!` |
| L305 (Keke) | End → Cut (Trim bleed) | End 0:14:40.21 | End 0:14:40.16 | -1f (-50ms) | `Alright, alright, let's get right to it! Is everyone re` |
| L306 (Keke) | End → Cut (Extend to cut) | End 0:14:46.55 | End 0:14:46.60 | +2f (+50ms) | `Huh? I can't hear you! One more time, are you ready?` |
| L307 (Keke) | Start → Cut (Late start) | Start 0:14:49.11 | Start 0:14:49.00 | -3f (-110ms) | `Here we go, then` |
| L308→L309 (Keke → Keke) | Close Flash Gap | 0:14:55.63..0:14:55.97 | End 0:14:55.97 | +10f (+340ms) | `Wow, that sounds amazing!` → `Person with a wonderful voice?` |
| L310 (Keke) | Start → Cut (Pre-cut flash) | Start 0:15:00.15 | Start 0:15:00.25 | +3f (+100ms) | `Person with a wonderful voice?` |
| L313→L314 (Keke → Keke) | Close Flash Gap | 0:15:18.25..0:15:18.27 | End 0:15:18.27 | +1f (+20ms) | `The one with the wonderful voice!` → `Thank you!` |
| L332→L333 (Kanon → Kanon) | Close Flash Gap | 0:16:05.27..0:16:05.70 | End 0:16:05.70 | +13f (+430ms) | `Here we go!` → `I love it so, lu-lu-lu-lu~\NI wanna` |
| L335→L336 (Kanon → Kanon) | Swap → Cut | Swap 0:16:17.70 | Swap 0:16:17.39 | -9f (-310ms) | `Whoo!` → `Thank you!` |
| L339→L340 (Kanon → Kanon) | Swap → Cut | Swap 0:16:29.70 | Swap 0:16:29.57 | -4f (-130ms) | `It's all thanks to you. Thank you s` → `Today, let us hear lots of your che` |
| L342 (Kanon) | End → Cut (Extend to cut) | End 0:16:37.70 | End 0:16:37.78 | +2f (+80ms) | `Thanks for having me!` |
| L343 (Chisato) | Start → Cut (Late start) | Start 0:16:40.70 | Start 0:16:40.58 | -4f (-120ms) | `Okay!` |
| L352→L353 (Chisato → Chisato) | Swap → Cut | Swap 0:17:11.35 | Swap 0:17:11.31 | -1f (-40ms) | `I hope you'll all smile a whole lot` → `It might be cold outside, but` |
| L361→L362 (Audience → Ren) | Swap → Cut | Swap 0:17:43.13 | Swap 0:17:43.18 | +1f (+50ms) | `Hazuki Ren!` → `Thank you! I'm Nagisa Aoyama, a.k.a` |
| L364 (Ren) | End → Cut (Trim bleed) | End 0:17:52.13 | End 0:17:52.02 | -3f (-110ms) | `Thanks for having me!` |
| L365→L366 (Mei → Mei) | Swap → Cut | Swap 0:18:03.13 | Swap 0:18:03.40 | +8f (+270ms) | `What're you lookin' at?` → `Mei-chan, you're so cute!` |
| L366→L367 (Mei → Mei) | Swap → Cut | Swap 0:18:07.13 | Swap 0:18:07.10 | -1f (-30ms) | `Mei-chan, you're so cute!` → `Shut up, shut up, shut up!` |
| L373 (Mei) | End → Cut (Extend to cut) | End 0:18:32.13 | End 0:18:32.33 | +6f (+200ms) | `Thanks for having me!` |
| L381→L382 (Natsumi → Natsumi) | Close Flash Gap | 0:19:07.80..0:19:07.99 | End 0:19:07.99 | +6f (+190ms) | `I'm Aya Emori, a.k.a. Emorin, playi` → `Today's Liella!'s first time playin` |
| L384 (Natsumi) | End → Cut (Extend to cut) | End 0:19:19.99 | End 0:19:20.14 | +5f (+150ms) | `Stick with us till the very end!` |
| L387→L388 (Audience → Tomari) | Swap → Cut | Swap 0:19:37.26 | Swap 0:19:37.09 | -5f (-170ms) | `Agree!!!` → `Thank you!` |
| L392 (Tomari) | End → Cut (Extend to cut) | End 0:19:46.26 | End 0:19:46.34 | +2f (+80ms) | `Thanks for having me!` |
| L393 (Mei) | Start → Cut (Late start) | Start 0:19:49.26 | Start 0:19:49.20 | -2f (-60ms) | `And so, everyone,` |
| L394→L395 (Mei → Group) | Swap → Cut | Swap 0:19:55.26 | Swap 0:19:55.28 | +1f (+20ms) | `thank you for coming to Music World` → `Thank you!` |
| L395→L396 (Group → Chisato) | Close Flash Gap | 0:19:58.26..0:19:58.49 | End 0:19:58.49 | +7f (+230ms) | `Thank you!` → `I'm so happy we all got to come her` |
| L399→L400 (Mei → Mei) | Swap → Cut | Swap 0:20:06.25 | Swap 0:20:06.09 | -5f (-160ms) | `The stream` → `Where is it?` |
| L407 (Chisato) | End → Cut (Trim bleed) | End 0:20:24.73 | End 0:20:24.71 | -1f (-20ms) | `And everyone at the venue can cheer too, right?` |
| L408→L409 (Group → Kanon) | Swap → Cut | Swap 0:20:31.66 | Swap 0:20:31.85 | +6f (+190ms) | `Wonderful! That's amazing!` → `Thank you so much for letting us he` |
| L416→L417 (Group → Group) | Swap → Cut | Swap 0:20:57.16 | Swap 0:20:57.37 | +6f (+210ms) | `There sure are a lot!\NYeah!` → `And the music notes too\NYeah, yeah` |
| L420→L421 (Keke → Group) | Swap → Cut | Swap 0:21:08.16 | Swap 0:21:08.42 | +8f (+260ms) | `That's Music World for you!` → `Amazing!\NIt's Music World!` |
| L432→L433 (Group → Kanon) | Swap → Cut | Swap 0:21:53.16 | Swap 0:21:53.46 | +9f (+300ms) | `Yeah!` → `Can you still cheer?` |
| L433→L434 (Kanon → Group) | Gap + Swap → Cut | 0:21:55.16..0:21:55.31 | Swap 0:21:55.46 | Gap 4f (150ms) | `Can you still cheer?` → `Yeah!` |
| L434→L435 (Group → Kanon) | Swap → Cut | Swap 0:21:57.31 | Swap 0:21:57.10 | -6f (-210ms) | `Yeah!` → `Thank you!` |
| L435→L436 (Kanon → Kanon) | Gap + Swap → Cut | 0:21:58.31..0:21:58.45 | Swap 0:21:58.60 | Gap 4f (140ms) | `Thank you!` → `Now let's go find our next thrill t` |

## MC2 — Pre-Encore MC (`1:54:48` – `1:57:55`) (7 adjustments)

| Line(s) & Speaker | Type | Old Timing | New Timing | Delta | Context |
|---|---|---|---|---|---|
| L2445→L2446 (Kanon → Default) | Swap → Cut | Swap 1:55:32.19 | Swap 1:55:32.38 | +6f (+190ms) | `Wow, that was overwhelming. Amazing` → `Hey, everyone - wow! It's Natsumi-c` |
| L2446 (Default) | End → Cut (Trim bleed) | End 1:55:36.19 | End 1:55:36.08 | -3f (-110ms) | `Hey, everyone - wow! It's Natsumi-chan!` |
| L2447→L2448 (Natsumi → Group) | Swap → Cut | Swap 1:55:41.19 | Swap 1:55:40.88 | -9f (-310ms) | `I can hear all your voices, live an` → `It's amazing!` |
| L2459→L2460 (Kanon → Kanon) | Swap → Cut | Swap 1:56:11.97 | Swap 1:56:11.81 | -5f (-160ms) | `Thanks to all of you,` → `a new door opened just now!` |
| L2473 (Group) | Start → Cut (Late start) | Start 1:56:47.49 | Start 1:56:47.25 | -7f (-240ms) | `I won't lose!` |
| L2488→L2489 (Ren → Ren) | Swap → Cut | Swap 1:57:16.55 | Swap 1:57:16.25 | -9f (-300ms) | `Kanon-san, do your best!` → `We're rooting for you!` |
| L2495→L2496 (Group → Kanon) | Swap → Cut | Swap 1:57:25.64 | Swap 1:57:25.56 | -3f (-80ms) | `Awww!` → `Thanks, everyone. It is.` |

## MC3 — Encore MC & Curtain Call (`2:17:53` – `2:57:45`) (35 adjustments)

| Line(s) & Speaker | Type | Old Timing | New Timing | Delta | Context |
|---|---|---|---|---|---|
| L2883 (Kanon) | Start → Cut (Pre-cut flash) | Start 2:17:53.75 | Start 2:17:53.98 | +7f (+230ms) | `Thank you for the encore!` |
| L2907→L2908 (Kinako → Shiki) | Gap + Swap → Cut | 2:19:32.51..2:19:32.65 | Swap 2:19:32.48 | Gap 4f (140ms) | `What is it?` → `So Margarete-chan, we were talking ` |
| L2937 (Margarete) | Start → Cut (Late start) | Start 2:21:43.34 | Start 2:21:43.31 | -1f (-30ms) | `Well, hey there, hello` |
| L2945 (Tomari) | Sync Stacked End | End 2:22:08.92 | End 2:22:08.96 | +40ms | `Eh, really?` |
| L2952 (Tomari) | Sync Stacked End | End 2:22:29.42 | End 2:22:29.50 | +80ms | `Am I being confessed to?` |
| L2971→L2972 (Margarete → Margarete) | Swap → Cut | Swap 2:23:20.56 | Swap 2:23:20.64 | +2f (+80ms) | `Thank you` → `This was Yuina, playing Wien Margar` |
| L2979→L2980 (Shiki → Shiki) | Swap → Cut | Swap 2:23:58.50 | Swap 2:23:58.38 | -4f (-120ms) | `is impossible to picture in rehears` → `Once the actual show started, there` |
| L3007→L3008 (Shiki → Shiki) | Swap → Cut | Swap 2:25:19.13 | Swap 2:25:18.89 | -7f (-240ms) | `This was Wakana Okuma, playing Shik` → `Thank you` |
| L3049→L3050 (Sumire → Sumire) | Swap → Cut | Swap 2:28:19.83 | Swap 2:28:19.67 | -5f (-160ms) | `I love Liella!, and I love all of y` → `and I'm sure I'll never, ever forge` |
| L3056→L3057 (Keke → Keke) | Swap → Cut | Swap 2:28:51.18 | Swap 2:28:51.47 | +9f (+290ms) | `Everyone, thank you so much for joi` → `Thank you so much` |
| L3130→L3131 (Kanon → Kanon) | Swap → Cut | Swap 2:33:50.89 | Swap 2:33:51.14 | +7f (+250ms) | `Thank you!` → `Today, the distance between you and` |
| L3154→L3155 (Chisato → Chisato) | Swap → Cut | Swap 2:35:21.09 | Swap 2:35:20.93 | -5f (-160ms) | `There's just one thing I wanted to ` → `Are there people who saw a Liella! ` |
| L3155→L3156 (Chisato → Chisato) | Swap → Cut | Swap 2:35:28.29 | Swap 2:35:28.50 | +6f (+210ms) | `Are there people who saw a Liella! ` → `There are quite a few of you` |
| L3180→L3181 (Ren → Group) | Swap → Cut | Swap 2:36:49.56 | Swap 2:36:49.85 | +9f (+290ms) | `Amazing! That's a surprise!` → `Thank you` |
| L3203→L3204 (Mei → Mei) | Swap → Cut | Swap 2:38:40.20 | Swap 2:38:40.26 | +2f (+60ms) | `And I think everyone who came here,` → `and everyone watching on the stream` |
| L3215 (Mei) | End → Cut (Trim bleed) | End 2:39:25.20 | End 2:39:25.11 | -3f (-90ms) | `Did you all have fun?` |
| L3218 (Natsumi) | Start → Cut (Late start) | Start 2:39:35.20 | Start 2:39:35.08 | -4f (-120ms) | `Okay!` |
| L3219→L3220 (Natsumi → Natsumi) | Close Flash Gap | 2:39:38.63..2:39:39.00 | End 2:39:39.00 | +11f (+370ms) | `Thank you` → `Thank you for joining us today at t` |
| L3221→L3222 (Natsumi → Natsumi) | Swap → Cut | Swap 2:39:48.00 | Swap 2:39:48.13 | +4f (+130ms) | `I'm going to ask you all one questi` → `and I'm sure everyone's answer will` |
| L3231 (Natsumi) | End → Cut (Extend to cut) | End 2:40:10.00 | End 2:40:10.18 | +6f (+180ms) | `Here we go, ready, go` |
| L3232 (Group) | Start → Cut (Pre-cut flash) | Start 2:40:14.00 | Start 2:40:14.05 | +2f (+50ms) | `I can't tell!` |
| L3276 (Tomari) | Start → Cut (Late start) | Start 2:42:57.25 | Start 2:42:57.15 | -3f (-100ms) | `Really, thank you, and` |
| L3281→L3282 (Tomari → Tomari) | Swap → Cut | Swap 2:43:15.25 | Swap 2:43:15.50 | +8f (+250ms) | `No, I'm really okay, but` → `um, really, I feel like I'm usually` |
| L3293→L3294 (Tomari → Tomari) | Close Flash Gap | 2:44:08.10..2:44:08.24 | End 2:44:08.24 | +5f (+140ms) | `Thank you. Please keep supporting u` → `This was Sakura Sakakura, playing T` |
| L3303 (Kanon) | End → Cut (Trim bleed) | End 2:44:59.34 | End 2:44:59.27 | -2f (-70ms) | `Thank you so much, always` |
| L3308→L3309 (Sumire → Group) | Swap → Cut | Swap 2:45:20.72 | Swap 2:45:20.53 | -6f (-190ms) | `Music World` → `Music World` |
| L3319→L3320 (Group → Ren) | Swap → Cut | Swap 2:45:42.72 | Swap 2:45:42.98 | +8f (+260ms) | `Mei-chan` → `Mei-san` |
| L3323→L3324 (Sumire → Sumire) | Close Flash Gap | 2:45:47.72..2:45:47.80 | End 2:45:47.80 | +2f (+80ms) | `Mei-chan? Mei?` → `Mei-chan, you're a school idol, rig` |
| L3328 (Kanon) | Start → Cut (Pre-cut flash) | Start 2:46:04.60 | Start 2:46:04.74 | +4f (+140ms) | `Well, it's the encore, after all, so` |
| L3331→L3332 (Kanon → Kanon) | Swap → Cut | Swap 2:46:15.40 | Swap 2:46:15.45 | +1f (+50ms) | `this world of fun music, together,` → `we want to do it again,` |
| L3335→L3336 (Kanon → Chisato) | Swap → Cut | Swap 2:46:27.40 | Swap 2:46:27.16 | -7f (-240ms) | `Then everyone, please, please stand` → `Thank you` |
| L3501→L3502 (Kanon → Kanon) | Swap → Cut | Swap 2:55:34.06 | Swap 2:55:33.87 | -6f (-190ms) | `Thank you so much!` → `Everyone, did you have fun today?` |
| L3503→L3504 (Kanon → Kanon) | Swap → Cut | Swap 2:55:40.06 | Swap 2:55:39.88 | -5f (-180ms) | `Thank you!` → `And so, and so, today you've been w` |
| L3530→L3531 (Kanon → Kanon) | Gap + Swap → Cut | 2:57:06.33..2:57:06.63 | Swap 2:57:06.33 | Gap 9f (300ms) | `Thank you!` → `So, shall we finish with a "see you` |
| L3538→L3539 (Ren → Group) | Fix Tiny Overlap | End 2:57:36.60 vs 2:57:36.50 | Swap 2:57:36.50 | -100ms ov | `Thank you so much!` → `See you!` |

---

# Pass 2 — Audio-Sync Timing Pass (Speaker Voice Alignment)

Audited all 758 MC lines and all 84 Pass-1 cut snaps against the Blu-ray Japanese audio track (`DISC1_t00.mkv`, 16 kHz PCM + `whisper-large-v3-mlx` word-level timestamps + PCM vocal-band RMS verification).

- **Pass-1 Cut Snap Verification:** 75 of 84 cut snaps aligned cleanly with the speaker's actual voice; 9 cut-vs-audio conflicts (where snapping to a visual cut pushed text `0.6s–2.3s` off the voice) were resolved in favor of audio sync.
- **Whole-Second Grid Drift & Applause Lingers:** Fixed lines starting `0.45s–2.6s` early/late (especially baseline integer-second `+2s/+3s/+5s` rough timing blocks) and trimmed multi-second post-speech applause lingers (`1.8s–6.0s`). Hand-timed camera-cut roll call (`L3504–L3517`) preserved intact.
- **Cut & Gap Harmonization:** 10 newly audio-aligned boundaries within `±160 ms` of a hard camera cut auto-snapped onto the exact cut frame; all post-edit invariants verified (`0` flashing gaps `< 500 ms`, `0` cues `< 500 ms`, `0` unintended overlaps).

## MC1 Audio-Sync Fixes (24 lines)

| Line & Speaker | Issue | Old Timing | New Timing | Shift | Reason |
|---|---|---|---|---|---|
| L251 (Ren) | Late Start Fix | `0:10:55.47→0:10:58.78` | `0:10:55.47→0:10:58.20` | E -0.58s | Trim end so L252 starts on Kanon's みんなありがとう! (0:10:58.30) |
| L252 (Kanon) | Late Start Fix | `0:10:58.78→0:11:01.24` | `0:10:58.20→0:11:01.24` | S -0.58s | Kanon's みんなありがとう! starts at 0:10:58.30 (was 480ms late) |
| L270 (Margarete) | Trim Long Linger | `0:12:12.19→0:12:16.19` | `0:12:12.19→0:12:13.50` | E -2.69s | Margarete's よろしくお願いします! ends at 0:12:12.74 (lingered 3.45s into applause) |
| L271 (Shiki) | Early Start Fix | `0:12:16.19→0:12:20.06` | `0:12:17.12→0:12:20.06` | S +0.93s | Shiki's はーい starts at 0:12:17.40 (was 1.21s early over applause) |
| L282 (Kinako) | Late Start Fix | `0:12:53.91→0:12:55.91` | `0:12:52.95→0:12:55.91` | S -0.96s | Kinako's ありがとうございます。それでは行きますよ starts at 0:12:53.02 (was 890ms late) |
| L292 (Kinako) | Trim Long Linger | `0:13:32.91→0:13:38.91` | `0:13:32.91→0:13:35.20` | E -3.71s | Kinako's よろしくお願いしますっす! ends at 0:13:34.64 (lingered 4.27s into applause) |
| L304 (Sumire) | Early Start Fix | `0:14:24.03→0:14:28.15` | `0:14:26.20→0:14:28.15` | S +2.17s | Sumire's それでは最後までよろしく! starts at 0:14:26.32 (was 2.29s early) |
| L356 (Chisato) | Trim Long Linger | `0:17:19.35→0:17:24.35` | `0:17:19.35→0:17:22.40` | E -1.95s | Chisato's よろしくお願いしまーす! ends at 0:17:21.68 (lingered 2.67s into applause) |
| L358 (Ren) | Early Start Fix | `0:17:27.35→0:17:33.35` | `0:17:28.55→0:17:32.03` | S +1.20s, E -1.32s | Ren's 皆さん私の名前呼んでくださいますか is 0:17:28.64–31.24 (was 1.29s early & lingered 2.11s) |
| L368 (Mei) | Early Start Fix | `0:18:09.13→0:18:12.13` | `0:18:10.72→0:18:12.13` | S +1.59s | Mei's でもありがとな starts at 0:18:10.84 (was 1.71s early, spoiling the beat) |
| L385 (Tomari) | Late Start Fix | `0:19:27.26→0:19:29.26` | `0:19:26.64→0:19:29.26` | S -0.62s | Tomari's それでは皆さん行きますよ starts at 0:19:26.74 (was 520ms late) |
| L390 (Tomari) | Late Start Fix | `0:19:40.26→0:19:43.26` | `0:19:40.26→0:19:42.72` | E -0.54s | Trim end so L391 starts on Tomari's 最高の一日にしましょう (0:19:42.72) |
| L391 (Tomari) | Late Start Fix | `0:19:43.26→0:19:44.26` | `0:19:42.72→0:19:44.26` | S -0.54s | Tomari's 最高の一日にしましょう starts at 0:19:42.72 (was 540ms late) |
| L401 (Chisato) | Early Start Fix | `0:20:07.79→0:20:08.71` | `0:20:07.79→0:20:09.10` | E +0.39s | Chisato's ここです ends at 0:20:09.00 (PCM verified); precedes 1.0s silent pause |
| L402 (Chisato) | Early Start Fix | `0:20:08.71→0:20:13.59` | `0:20:10.05→0:20:13.59` | S +1.34s | Chisato's この中にギューってね starts at 0:20:10.10 (PCM verified; was 1.39s early) |
| L408 (Group) | Cut vs. Audio Fix | `0:20:29.66→0:20:31.85` | `0:20:29.66→0:20:31.05` | E -0.80s | Cut snap to 0:20:31.85 pushed L409 750ms past Kanon's voice onset (0:20:31.10) |
| L409 (Kanon) | Cut vs. Audio Fix | `0:20:31.85→0:20:36.16` | `0:20:31.05→0:20:36.16` | S -0.80s | Kanon's 皆さんね声聞かせてくれて… starts at 0:20:31.10 (reverts 750ms-late cut snap) |
| L410 (Keke) | Late Start Fix | `0:20:36.16→0:20:39.16` | `0:20:36.16→0:20:37.72` | E -1.44s | Keke's そしてさっきさ ends at 0:20:37.72; trim so L411 starts on time |
| L411 (Keke) | Late Start Fix | `0:20:39.16→0:20:41.16` | `0:20:37.72→0:20:41.16` | S -1.44s | Keke's あのユートピアマジック starts at 0:20:37.72 (was 1.44s late) |
| L416 (Group) | Cut vs. Audio Fix | `0:20:55.16→0:20:57.37` | `0:20:55.16→0:20:56.68` | E -0.69s | Cut snap to 0:20:57.37 pushed L417 630ms past 音符たちも (0:20:56.74) |
| L417 (Group) | Cut vs. Audio Fix | `0:20:57.37→0:20:59.16` | `0:20:56.68→0:20:59.16` | S -0.69s | 音符たちも starts at 0:20:56.74 (reverts 630ms-late cut snap) |
| L424 (Kanon) | Shifted Block Fix | `0:21:17.16→0:21:19.16` | `0:21:17.16→0:21:18.22` | E -0.94s | Trim end so L425 aligns with わかりやすかったありがとう (0:21:18.22) |
| L425 (Kanon) | Shifted Block Fix | `0:21:19.16→0:21:21.16` | `0:21:18.22→0:21:20.30` | S -0.94s, E -0.86s | わかりやすかったありがとう is 0:21:18.22–19.64 (was 940ms late) |
| L426 (Kanon) | Shifted Block Fix | `0:21:21.16→0:21:26.16` | `0:21:20.30→0:21:26.16` | S -0.86s | Kanon's 私たちだけじゃなくて starts at 0:21:20.34 (was 820ms late) |

## MC2 Audio-Sync Fixes (25 lines)

| Line & Speaker | Issue | Old Timing | New Timing | Shift | Reason |
|---|---|---|---|---|---|
| L2447 (Natsumi) | Late Start Fix | `1:55:38.19→1:55:40.88` | `1:55:37.16→1:55:40.88` | S -1.03s | Natsumi's みんなの生声が聞こえるなって starts at 1:55:37.26 (was 930ms late) |
| L2449 (Keke) | Late Start Fix | `1:55:46.19→1:55:48.19` | `1:55:46.19→1:55:46.98` | E -1.21s | Keke's めっちゃ聞こえる ends at 1:55:46.98; trim so L2450 lands on ね |
| L2450 (Group) | Late Start Fix | `1:55:48.19→1:55:50.46` | `1:55:46.98→1:55:48.60` | S -1.21s, E -1.86s | Group's ね is 1:55:46.98–47.60 (was 1.21s late & lingered 2.86s) |
| L2454 (Kanon) | Shifted Block Fix | `1:56:01.07→1:56:03.57` | `1:56:01.07→1:56:02.88` | E -0.69s | Kanon's たくさんの楽曲 ends at 1:56:02.88; trim so L2455 starts on time |
| L2455 (Kanon) | Shifted Block Fix | `1:56:03.57→1:56:05.73` | `1:56:02.88→1:56:05.73` | S -0.69s | Kanon's たくさん披露させてもらったんですけれども starts at 1:56:02.88 (was 690ms late) |
| L2456 (Kanon) | Shifted Block Fix | `1:56:05.73→1:56:07.93` | `1:56:05.73→1:56:07.60` | E -0.33s | Align 3-item list transition with 笑顔になってくれたりとか (1:56:07.60) |
| L2457 (Kanon) | Shifted Block Fix | `1:56:07.93→1:56:09.43` | `1:56:07.60→1:56:09.02` | S -0.33s, E -0.41s | 笑顔になってくれたりとか is 1:56:07.60–09.02 (was 330–410ms late) |
| L2458 (Kanon) | Shifted Block Fix | `1:56:09.43→1:56:10.77` | `1:56:09.02→1:56:10.38` | S -0.41s, E -0.39s | 感動してくれたりとか is 1:56:09.02–10.38 (was 410ms late) |
| L2459 (Kanon) | Shifted Block Fix | `1:56:10.77→1:56:11.81` | `1:56:10.38→1:56:11.81` | S -0.39s | 皆さんのおかげで starts at 1:56:10.38 (was 390ms late; keeps 1:56:11.81 cut snap) |
| L2464 (Kanon) | Late Start Fix | `1:56:22.43→1:56:23.79` | `1:56:21.76→1:56:23.28` | S -0.67s, E -0.51s | Kanon's みんなのおかげで is 1:56:21.66–23.28 (was 770ms late) |
| L2465 (Kanon) | Late Start Fix | `1:56:23.79→1:56:26.49` | `1:56:23.28→1:56:26.49` | S -0.51s | Kanon's 改めて素敵な思い出がまた一つ増えました starts at 1:56:23.28 (was 510ms late) |
| L2467 (Group) | Late Start Fix | `1:56:28.49→1:56:30.49` | `1:56:28.49→1:56:29.70` | E -0.79s | Trim end so L2468 starts on みんなのおかげです (1:56:29.70) |
| L2468 (Group) | Late Start Fix | `1:56:30.49→1:56:32.70` | `1:56:29.70→1:56:32.70` | S -0.79s | みんなのおかげです starts at 1:56:29.70 (was 790ms late) |
| L2487 (Natsumi) | Late Start Fix | `1:57:12.08→1:57:14.48` | `1:57:12.08→1:57:13.88` | E -0.60s | Natsumi finishes at 1:57:13.70; trim so Ren's L2488 starts on time |
| L2488 (Ren) | Late Start Fix | `1:57:14.48→1:57:16.25` | `1:57:13.88→1:57:16.25` | S -0.60s | Ren's カノンさん頑張ってください starts at 1:57:13.98 (was 500ms late) |
| L2492 (Kanon) | Shifted Block Fix | `1:57:19.32→1:57:20.14` | `1:57:19.32→1:57:19.82` | E -0.32s | Trim end so L2493 starts on で、ちょっとあれなんだけど (1:57:19.78; keeps 500ms floor) |
| L2493 (Kanon) | Shifted Block Fix | `1:57:20.14→1:57:21.64` | `1:57:19.82→1:57:21.20` | S -0.32s, E -0.44s | で、ちょっとあれなんだけど is 1:57:19.78–21.24 (was 360–440ms late) |
| L2494 (Kanon) | Shifted Block Fix | `1:57:21.64→1:57:23.25` | `1:57:21.20→1:57:23.25` | S -0.44s | 次で最後の曲で starts at 1:57:21.24 (was 400ms late) |
| L2499 (Kanon) | Shifted Block Fix | `1:57:32.86→1:57:37.14` | `1:57:32.86→1:57:35.76` | E -1.38s | Trim end so Sumire's L2500 starts on 楽しい時間があっという間よね (1:57:35.76) |
| L2500 (Sumire) | Shifted Block Fix | `1:57:37.14→1:57:40.14` | `1:57:35.76→1:57:39.74` | S -1.38s, E -0.40s | Sumire's 楽しい時間があっという間よね starts at 1:57:35.76 (was 1.38s late) |
| L2501 (Kanon) | Shifted Block Fix | `1:57:39.14→1:57:40.14` | `1:57:38.62→1:57:39.74` | S -0.52s, E -0.40s | Kanon's あっという間だね is 1:57:38.62–39.74 (was 520ms late) |
| L2502 (Kanon) | Shifted Block Fix | `1:57:40.14→1:57:41.14` | `1:57:39.74→1:57:40.38` | S -0.40s, E -0.76s | Kanon's そうなの is 1:57:39.74–40.38 (was 400ms late) |
| L2503 (Kanon) | Shifted Block Fix | `1:57:41.14→1:57:46.14` | `1:57:40.38→1:57:45.52` | S -0.76s, E -0.62s | だけどね次の曲…優しい楽曲になってるので is 1:57:40.38–45.52 (was 760ms late) |
| L2504 (Kanon) | Shifted Block Fix | `1:57:46.14→1:57:48.64` | `1:57:45.52→1:57:47.94` | S -0.62s, E -0.70s | ぜひ一緒に歌っていただけたらなと思います is 1:57:45.52–47.94 (was 620ms late) |
| L2505 (Kanon) | Shifted Block Fix | `1:57:48.64→1:57:51.64` | `1:57:47.94→1:57:49.90` | S -0.70s, E -1.74s | 皆さんいいですか? is 1:57:47.94–49.20 (was 700ms late & lingered 2.44s) |

## MC3 Audio-Sync Fixes (183 lines)

| Line & Speaker | Issue | Old Timing | New Timing | Shift | Reason |
|---|---|---|---|---|---|
| L2883 (Kanon) | Trim Long Linger | `2:17:53.98→2:17:56.32` | `2:17:53.98→2:17:55.50` | E -0.82s | PCM-verified breath at 2:17:55.20–55.50 before Group's ありがとうございます (keeps 53.98 cut start) |
| L2884 (Group) | Late Start Fix | `2:17:56.32→2:18:04.29` | `2:17:55.50→2:18:01.90` | S -0.82s, E -2.39s | Group's ありがとうございます starts at 2:17:55.60 & ends 2:18:01.34 (was 0.8s late & lingered 2.95s) |
| L2887 (Group) | Trim Long Linger | `2:18:19.51→2:18:22.51` | `2:18:19.51→2:18:20.60` | E -1.91s | ありがとうございます ends at 2:18:19.88 (3.00s grid lingered 2.63s) |
| L2888 (Keke) | Late Start Fix | `2:18:22.51→2:18:29.51` | `2:18:22.51→2:18:30.90` | E +1.39s | Trim end so L2889 lands on ありがとう (2:18:31.00) |
| L2889 (Kanon) | Late Start Fix | `2:18:31.51→2:18:32.51` | `2:18:30.90→2:18:32.51` | S -0.61s | ありがとう is 2:18:31.00–31.40 (was 510ms late, started after word finished) |
| L2891 (Keke) | Auto Gap Chain | `2:18:34.51→2:18:35.51` | `2:18:34.51→2:18:35.90` | E +0.39s | Extend end by +390ms to close flash gap after audio alignment |
| L2892 (Kanon) | Shifted Block Fix | `2:18:35.51→2:18:37.51` | `2:18:35.90→2:18:36.68` | S +0.39s, E -0.83s | 違う違う is 2:18:36.02–36.70 (2.00s grid pushed L2893 810ms late) |
| L2893 (Sumire) | Shifted Block Fix | `2:18:37.51→2:18:39.51` | `2:18:36.68→2:18:39.51` | S -0.83s | 違うよ似合ってたからオールオッケー starts at 2:18:36.70 (was 810ms late) |
| L2898 (Group) | Late Start Fix | `2:19:06.36→2:19:09.36` | `2:19:06.36→2:19:08.60` | E -0.76s | Trim 3.00s grid end so L2899 lands on ねえまるちゃん (2:19:08.66) |
| L2899 (Kanon) | Late Start Fix | `2:19:09.36→2:19:11.27` | `2:19:08.60→2:19:10.72` | S -0.76s, E -0.55s | ねえまるちゃん is 2:19:08.66–09.98 (was 700ms late & lingered 1.29s) |
| L2900 (Kanon) | Late Start Fix | `2:19:11.27→2:19:15.27` | `2:19:10.72→2:19:15.27` | S -0.55s | マルガレーテちゃんソロ一番最初だったね starts at 2:19:10.82 (was 450ms late; keeps stacked overlap with L2901) |
| L2905 (Kanon) | Late Start Fix | `2:19:28.27→2:19:30.61` | `2:19:28.27→2:19:29.56` | E -1.05s | Trim end so Shiki's L2906 starts on ちょっといいですか? (2:19:29.66) |
| L2906 (Shiki) | Late Start Fix | `2:19:30.61→2:19:32.48` | `2:19:29.56→2:19:32.48` | S -1.05s | Shiki's ちょっといいですか? starts at 2:19:29.66 (was 950ms late; keeps 2:19:32.48 3-way cut sync) |
| L2909 (Shiki) | Late Start Fix | `2:19:43.27→2:19:49.27` | `2:19:43.27→2:19:48.60` | E -0.67s | Trim 6.00s grid linger so L2910 starts on 最初の時ずっとこうやって (2:19:48.72) |
| L2910 (Shiki) | Late Start Fix | `2:19:49.27→2:19:52.80` | `2:19:48.60→2:19:52.80` | S -0.67s | 最初の時ずっとこうやって starts at 2:19:48.72 (was 550ms late) |
| L2913 (Sumire) | Late Start Fix | `2:19:54.94→2:19:57.27` | `2:19:54.94→2:19:56.72` | E -0.55s | Trim end so L2914 starts on かっこよかったよ (2:19:56.82) |
| L2914 (Chisato) | Late Start Fix | `2:19:57.27→2:19:58.27` | `2:19:56.72→2:19:58.20` | S -0.55s, E -0.07s | かっこよかったよ is 2:19:56.82–58.16 (was 450ms late) |
| L2915 (Group) | Shifted Block Fix | `2:19:58.27→2:20:00.88` | `2:19:58.20→2:19:59.65` | S -0.07s, E -1.23s | Second かっこよかったよ ends at 2:19:59.08 (lingered 1.80s, pushing L2916 past its audio) |
| L2916 (Margarete) | Shifted Block Fix | `2:20:00.88→2:20:03.09` | `2:19:59.65→2:20:02.60` | S -1.23s, E -0.49s | ありがとう is at 2:19:59.76–2:20:00.16 (was 1.12s late; keeps stacked overlap with L2917) |
| L2917 (Keke) | Shifted Block Fix | `2:20:01.71→2:20:03.09` | `2:20:01.71→2:20:02.60` | E -0.49s | Sync stacked end with L2916 before L2918 ありがとうね (2:20:02.70) |
| L2918 (Margarete) | Shifted Block Fix | `2:20:03.09→2:20:04.48` | `2:20:02.60→2:20:03.95` | S -0.49s, E -0.53s | ありがとうね is 2:20:02.30–03.10 (was 790ms late & lingered 1.38s) |
| L2920 (Group) | Shifted Block Fix | `2:20:13.29→2:20:16.76` | `2:20:13.29→2:20:16.15` | E -0.61s | Trim end so L2921 starts on すごい近かったよね (2:20:16.32) |
| L2921 (Mei) | Shifted Block Fix | `2:20:16.76→2:20:19.90` | `2:20:16.15→2:20:18.62` | S -0.61s, E -1.28s | すごい近かったよねみんなね ends at 2:20:18.62 (was 0.44–0.90s late & pushed L2922 late) |
| L2922 (Group) | Shifted Block Fix | `2:20:19.90→2:20:23.09` | `2:20:18.62→2:20:22.28` | S -1.28s, E -0.81s | 今までで一番近かった starts at 2:20:18.62 (was 1.28s late) |
| L2923 (Mei) | Shifted Block Fix | `2:20:23.09→2:20:25.17` | `2:20:22.28→2:20:25.17` | S -0.81s | すごい嬉しい / ありがとうございました starts at 2:20:22.28 (was 810ms late) |
| L2924 (Natsumi) | Trim Long Linger | `2:20:25.17→2:20:34.01` | `2:20:25.17→2:20:33.00` | E -1.01s | Speech ends at 2:20:32.26 (lingered 1.75s) |
| L2925 (Group) | Trim Long Linger | `2:20:34.01→2:20:37.11` | `2:20:34.01→2:20:36.00` | E -1.11s | ありがとうございます ends at 2:20:35.34 (lingered 1.77s) |
| L2926 (Chisato) | Late Start Fix | `2:20:37.11→2:20:38.68` | `2:20:37.11→2:20:38.05` | E -0.63s | Trim end (2:20:38.68→2:20:38.05) so L2927 starts on voice onset |
| L2927 (Natsumi) | Shifted Block Fix | `2:20:38.68→2:20:46.07` | `2:20:38.05→2:20:45.55` | S -0.63s, E -0.52s | みんなの夢の輝きを… starts at 2:20:38.12 (was 560ms late) |
| L2928 (Natsumi) | Shifted Block Fix | `2:20:46.07→2:20:54.07` | `2:20:45.55→2:20:53.42` | S -0.52s, E -0.65s | さっきあの映像にね… is 2:20:45.60–53.42 (8.00s grid was 470ms late) |
| L2929 (Natsumi) | Shifted Block Fix | `2:20:54.07→2:21:02.57` | `2:20:53.42→2:21:02.35` | S -0.65s, E -0.22s | みんなの夢がもうキラキラに輝いていて… is 2:20:53.42–2:21:02.32 (was 650ms late) |
| L2930 (Natsumi) | Trim Long Linger | `2:21:02.57→2:21:10.15` | `2:21:02.35→2:21:08.25` | S -0.22s, E -1.90s | ありがとうですの ends at 2:21:07.68 (lingered 2.47s) |
| L2933 (Kanon) | Trim Long Linger | `2:21:19.96→2:21:25.63` | `2:21:19.96→2:21:24.35` | E -1.28s | お席に座っていただければなと思います ends at 2:21:23.76 (lingered 1.87s) |
| L2934 (Kanon) | Late Start Fix | `2:21:30.10→2:21:33.57` | `2:21:29.35→2:21:33.57` | S -0.75s | じゃあまずは… starts at 2:21:29.42 (was 680ms late) |
| L2940 (Margarete) | Trim Long Linger | `2:21:51.12→2:21:56.74` | `2:21:51.12→2:21:54.80` | E -1.94s | 笑顔で駆けつけようと思って ends at 2:21:53.18; trim linger to clear with L2941 |
| L2941 (Tomari) | Trim Long Linger | `2:21:53.82→2:21:56.74` | `2:21:53.82→2:21:54.80` | E -1.94s | ありがとう ends at 2:21:54.22 (lingered 2.52s into silence) |
| L2949 (Margarete) | Trim Long Linger | `2:22:17.46→2:22:24.35` | `2:22:17.46→2:22:22.25` | E -2.10s | 大事で必要な存在だから ends at 2:22:21.62 (lingered 2.73s) |
| L2959 (Margarete) | Early Start Fix | `2:22:45.66→2:22:49.68` | `2:22:45.66→2:22:50.65` | E +0.97s | Hold stacked line cleanly with Tomari's L2960 (2:22:49.08–50.32) |
| L2960 (Tomari) | Early Start Fix | `2:22:48.50→2:22:49.68` | `2:22:48.95→2:22:50.65` | S +0.45s, E +0.97s | Tomari's ありがとう is 2:22:49.08–50.32 (was 580ms early) |
| L2961 (Tomari) | Early Start Fix | `2:22:49.68→2:22:53.78` | `2:22:50.65→2:22:53.78` | S +0.97s | 本当に結那がいてくれたから starts at 2:22:50.90 (was 1.22s early over ありがとう) |
| L2965 (Margarete) | Late Start Fix | `2:23:00.36→2:23:02.98` | `2:22:59.65→2:23:02.98` | S -0.71s | ただそれだけ伝えたかったです starts at 2:22:59.78 (hi; was 580ms late) |
| L2972 (Margarete) | Trim Long Linger | `2:23:20.64→2:23:24.75` | `2:23:20.64→2:23:23.35` | E -1.40s | ウィーン・マルガレーテ役結那でした ends at 2:23:22.72 (lingered 2.03s into applause) |
| L2975 (Shiki) | Early Start Fix | `2:23:38.50→2:23:41.50` | `2:23:39.00→2:23:41.80` | S +0.50s, E +0.30s | はい、7thライブ始まったんですけれども starts at 2:23:39.12 (3.00s grid was 620ms early) |
| L2976 (Shiki) | Late Start Fix | `2:23:42.50→2:23:47.50` | `2:23:41.80→2:23:48.00` | S -0.70s, E +0.50s | 皆さんと一緒にライブを作らないと starts at 2:23:41.90 (5.00s grid was 600ms late) |
| L2977 (Shiki) | Auto Gap Chain | `2:23:48.50→2:23:51.50` | `2:23:48.50→2:23:51.70` | E +0.20s | Extend end by +200ms to close flash gap after audio alignment |
| L2978 (Shiki) | Late Start Fix | `2:23:52.50→2:23:55.50` | `2:23:51.70→2:23:55.50` | S -0.80s | 今回は横浜アリーナだったんですけど starts at 2:23:51.78 (was 720ms late) |
| L2981 (Shiki) | Shifted Block Fix | `2:24:02.50→2:24:06.50` | `2:24:03.18→2:24:05.75` | S +0.68s, E -0.75s | 私たちが歩ける場所があるんですけど is 2:24:03.30–05.78 (was 800ms early & pushed L2982 late) |
| L2982 (Default) | Shifted Block Fix | `2:24:06.50→2:24:09.50` | `2:24:05.75→2:24:08.60` | S -0.75s, E -0.90s | 今回そこに行かせていただいて is 2:24:05.78–07.94 (was 720ms late & lingered 1.56s) |
| L2989 (Shiki) | Trim Long Linger | `2:24:32.50→2:24:35.50` | `2:24:32.50→2:24:34.10` | E -1.40s | 本当に嬉しくて ends at 2:24:33.44 (3.00s grid lingered 2.06s) |
| L2990 (Shiki) | Late Start Fix | `2:24:35.50→2:24:38.50` | `2:24:35.50→2:24:37.85` | E -0.65s | Trim end so L2991 starts on しきちゃんじゃなかったんだけど (2:24:37.88) |
| L2991 (Shiki) | Late Start Fix | `2:24:38.50→2:24:40.50` | `2:24:37.85→2:24:40.50` | S -0.65s | しきちゃんじゃなかったんだけど starts at 2:24:37.88 (was 620ms late) |
| L2993 (Shiki) | Trim Long Linger | `2:24:43.13→2:24:46.13` | `2:24:43.13→2:24:44.95` | E -1.18s | 応援してくれてて ends at 2:24:44.36 (3.00s grid lingered 1.77s) |
| L2994 (Shiki) | Shifted Block Fix | `2:24:46.13→2:24:48.13` | `2:24:46.13→2:24:47.55` | E -0.58s | Trim end so L2995 starts on リハーサルじゃわからないんですよ (2:24:47.62) |
| L2995 (Shiki) | Shifted Block Fix | `2:24:48.13→2:24:50.13` | `2:24:47.55→2:24:49.55` | S -0.58s, E -0.58s | リハーサルじゃわからないんですよ is 2:24:47.62–49.58 (was 510ms late) |
| L2996 (Shiki) | Shifted Block Fix | `2:24:50.13→2:24:53.13` | `2:24:49.55→2:24:52.60` | S -0.58s, E -0.53s | わからないというかね想像できないから is 2:24:49.58–52.62 (was 550ms late) |
| L2997 (Shiki) | Shifted Block Fix | `2:24:53.13→2:24:55.13` | `2:24:52.60→2:24:55.13` | S -0.53s | なんかそれでちょっと弱くなっちゃって starts at 2:24:52.62 (was 510ms late) |
| L2999 (Shiki) | Late Start Fix | `2:24:56.13→2:24:58.13` | `2:24:56.13→2:24:57.46` | E -0.67s | Trim end so L3000 starts on 涙流さないようにしようって (2:24:57.46) |
| L3000 (Shiki) | Late Start Fix | `2:24:58.13→2:25:00.13` | `2:24:57.46→2:24:59.75` | S -0.67s, E -0.38s | 涙流さないようにしようって思ったんですけど is 2:24:57.46–59.46 (was 670ms late) |
| L3001 (Default) | Late Start Fix | `2:25:00.13→2:25:03.13` | `2:24:59.75→2:25:03.13` | S -0.38s | Chain cleanly from L3000 |
| L3002 (Shiki) | Shifted Block Fix | `2:25:03.13→2:25:05.13` | `2:25:03.13→2:25:04.26` | E -0.87s | Trim end so L3003 starts on 私たちに伝わってます本当に (2:25:04.26) |
| L3003 (Shiki) | Shifted Block Fix | `2:25:05.13→2:25:07.13` | `2:25:04.26→2:25:06.06` | S -0.87s, E -1.07s | 私たちに伝わってます本当に is 2:25:04.26–06.06 (was 870ms late) |
| L3004 (Shiki) | Shifted Block Fix | `2:25:07.13→2:25:10.13` | `2:25:06.06→2:25:07.40` | S -1.07s, E -2.73s | ありがとう is 2:25:06.06–06.76 (was 1.07s late & lingered 3.37s) |
| L3005 (Shiki) | Shifted Block Fix | `2:25:10.13→2:25:13.13` | `2:25:09.20→2:25:12.30` | S -0.93s, E -0.83s | 7thライブはねまだまだ始まったばっかりなので is 2:25:09.32–12.28 (was 810ms late) |
| L3006 (Shiki) | Shifted Block Fix | `2:25:13.13→2:25:16.13` | `2:25:12.30→2:25:15.94` | S -0.83s, E -0.19s | これからも一緒に盛り上がっていきましょう starts at 2:25:12.28 (was 850ms late) |
| L3007 (Shiki) | Shifted Block Fix | `2:25:16.13→2:25:18.89` | `2:25:15.94→2:25:18.89` | S -0.19s | Chain cleanly from L3006 (keeps 2:25:18.89 cut snap) |
| L3008 (Shiki) | Trim Long Linger | `2:25:18.89→2:25:23.23` | `2:25:18.89→2:25:20.50` | E -2.73s | ありがとうございます ends at 2:25:19.70 (lingered 3.53s into applause) |
| L3020 (Kinako) | Early Start Fix | `2:26:10.19→2:26:13.83` | `2:26:11.20→2:26:13.83` | S +1.01s | どうすればいいんだろうみたいな starts at 2:26:11.36 (was 1.17s early) |
| L3037 (Kinako) | Trim Long Linger | `2:27:22.65→2:27:30.65` | `2:27:22.65→2:27:26.00` | E -4.65s | これからもよろしくお願いしますありがとうございました ends at 2:27:25.36 (8.00s grid lingered 5.29s) |
| L3044 (Sumire) | Late Start Fix | `2:27:53.43→2:28:00.92` | `2:27:53.43→2:28:00.35` | E -0.57s | Trim linger so L3045 aligns cleanly |
| L3045 (Default) | Late Start Fix | `2:28:00.92→2:28:04.29` | `2:28:00.35→2:28:03.30` | S -0.57s, E -0.99s | ごめんめっちゃ奈々の手でやっちゃった ends at 2:28:02.06 (lingered 2.23s, pushing L3046 910ms late) |
| L3046 (Sumire) | Late Start Fix | `2:28:04.29→2:28:10.01` | `2:28:03.30→2:28:10.01` | S -0.99s | 6年目になるから… starts at 2:28:03.38 (was 910ms late) |
| L3056 (Keke) | Cut vs. Audio Fix | `2:28:43.53→2:28:51.47` | `2:28:45.70→2:28:52.20` | S +2.17s, E +0.73s | えー皆さん… starts at 2:28:45.90 (was 2.37s early); hold end to L3057 speech onset |
| L3057 (Keke) | Cut vs. Audio Fix | `2:28:51.47→2:28:53.28` | `2:28:52.20→2:28:53.50` | S +0.73s, E +0.22s | 2nd ありがとうございました starts at 2:28:52.46 (cut snap to 51.47 was 990ms early) |
| L3060 (Keke) | Late Start Fix | `2:29:07.83→2:29:11.83` | `2:29:07.83→2:29:11.30` | E -0.53s | Trim end so L3061 starts on この位置はみたいな (2:29:11.30) |
| L3061 (Keke) | Late Start Fix | `2:29:11.83→2:29:15.83` | `2:29:11.30→2:29:15.83` | S -0.53s | この位置はみたいな starts at 2:29:11.30 (4.00s grid was 530ms late) |
| L3065 (Keke) | Early Start Fix | `2:29:28.83→2:29:36.83` | `2:29:29.95→2:29:36.83` | S +1.12s | いやーこの席でもLiellaのみんなに会えるだけで… starts at 2:29:30.08 (8.00s grid was 1.25s early) |
| L3071 (Keke) | Early Start Fix | `2:29:59.83→2:30:04.83` | `2:30:00.60→2:30:04.83` | S +0.77s | いやいやランダムだから starts at 2:30:00.72 (5.00s grid was 890ms early) |
| L3080 (Keke) | Auto Gap Chain | `2:30:46.21→2:30:48.21` | `2:30:46.21→2:30:48.55` | E +0.34s | Extend end by +340ms to close flash gap after audio alignment |
| L3081 (Keke) | Late Start Fix | `2:30:49.21→2:30:52.21` | `2:30:48.55→2:30:51.45` | S -0.66s, E -0.76s | ありがとう。嬉しい。 is 2:30:48.66–50.88 (3.00s grid was 550ms late & lingered 1.33s) |
| L3082 (Keke) | Early Start Fix | `2:30:52.82→2:31:07.42` | `2:30:54.95→2:31:07.42` | S +2.13s | ということで今日初日すごい久しぶりに… starts at 2:30:55.08 (was 2.26s early) |
| L3085 (Keke) | Early Start Fix | `2:31:23.30→2:31:30.22` | `2:31:25.00→2:31:30.22` | S +1.70s | ということで今日はこういう感じで starts at 2:31:25.12 (was 1.82s early) |
| L3086 (Keke) | Trim Long Linger | `2:31:30.22→2:31:36.07` | `2:31:30.22→2:31:34.40` | E -1.67s | 唐可可役Liyuuでした ends at 2:31:33.80 (lingered 2.27s into applause) |
| L3094 (Kanon) | Early Start Fix | `2:32:07.54→2:32:10.45` | `2:32:08.50→2:32:10.45` | S +0.96s | 気づいてくださった方いらっしゃいますけど starts at 2:32:08.64 (was 1.10s early) |
| L3113 (Kanon) | Late Start Fix | `2:32:51.73→2:32:57.02` | `2:32:51.73→2:32:56.48` | E -0.54s | Trim end so L3114 starts on だから特に今回Fly! MUSIC WORLD… (2:32:56.48) |
| L3114 (Kanon) | Late Start Fix | `2:32:57.02→2:33:01.57` | `2:32:56.48→2:33:01.57` | S -0.54s | だから特に今回… starts at 2:32:56.48 (was 540ms late) |
| L3116 (Kanon) | Auto Gap Chain | `2:33:03.55→2:33:06.05` | `2:33:03.55→2:33:06.46` | E +0.41s | Extend end by +410ms to close flash gap after audio alignment |
| L3117 (Kanon) | Shifted Block Fix | `2:33:06.05→2:33:10.43` | `2:33:06.46→2:33:09.84` | S +0.41s, E -0.59s | 音楽って本当はすごく楽しいんだよっていう is 2:33:06.58–09.84 (was 530ms early & pushed L3118 late) |
| L3118 (Kanon) | Shifted Block Fix | `2:33:10.43→2:33:12.97` | `2:33:09.84→2:33:12.97` | S -0.59s | すごくもともと楽しいものではあるんだけど starts at 2:33:09.84 (was 590ms late) |
| L3119 (Kanon) | Late Start Fix | `2:33:12.97→2:33:16.67` | `2:33:12.97→2:33:16.04` | E -0.63s | Trim end so L3120 starts on かのんは楽しいっていう気持ちを取り戻すのに (2:33:16.04) |
| L3120 (Kanon) | Late Start Fix | `2:33:16.67→2:33:19.89` | `2:33:16.04→2:33:19.89` | S -0.63s | かのんは楽しいっていう気持ちを取り戻すのに starts at 2:33:16.04 (was 630ms late) |
| L3129 (Kanon) | Trim Long Linger | `2:33:46.09→2:33:49.84` | `2:33:46.09→2:33:47.40` | E -2.44s | 楽しかったですか? ends at 2:33:46.66 (lingered 3.18s into cheers) |
| L3135 (Kanon) | Trim Long Linger | `2:33:59.39→2:34:06.12` | `2:33:59.39→2:34:02.40` | E -3.72s | 渋谷かのん役伊達さゆりでした ends at 2:34:01.74 (lingered 4.38s into applause) |
| L3143 (Chisato) | Early Start Fix | `2:34:34.83→2:34:40.13` | `2:34:35.95→2:34:40.13` | S +1.12s | 上の皆さんも私たちの体感ですけど starts at 2:34:36.08 (was 1.25s early) |
| L3147 (Chisato) | Early Start Fix | `2:34:49.65→2:34:55.19` | `2:34:50.48→2:34:55.19` | S +0.83s | 普段トロッコとかで皆さんの近くに行った時にも starts at 2:34:50.62 (was 970ms early) |
| L3158 (Chisato) | Trim Long Linger | `2:35:32.37→2:35:37.11` | `2:35:32.37→2:35:33.80` | E -3.31s | ありがとうございます ends at 2:35:33.14 (lingered 3.97s) |
| L3169 (Default) | Trim Long Linger | `2:36:18.03→2:36:25.59` | `2:36:18.03→2:36:20.30` | E -5.29s | 嵐千砂都役岬なこでした ends at 2:36:19.62 (lingered 5.97s into applause) |
| L3175 (Ren) | Late Start Fix | `2:36:36.64→2:36:39.56` | `2:36:36.64→2:36:38.98` | E -0.58s | Trim end so L3176 starts on 初めて聞いたよとか (2:36:38.98) |
| L3176 (Ren) | Late Start Fix | `2:36:39.56→2:36:41.56` | `2:36:38.98→2:36:41.56` | S -0.58s | 初めて聞いたよとか starts at 2:36:38.98 (was 580ms late) |
| L3182 (Ren) | Trim Long Linger | `2:36:51.56→2:36:54.26` | `2:36:51.56→2:36:52.90` | E -1.36s | いい曲でしょ ends at 2:36:52.28 (lingered 1.98s) |
| L3183 (Ren) | Shifted Block Fix | `2:36:54.26→2:36:59.56` | `2:36:54.26→2:36:58.36` | E -1.20s | Trim 5.30s linger so L3185 starts on ずっとねやりたいやりたいって (2:36:58.36) |
| L3184 (Keke) | Shifted Block Fix | `2:36:55.56→2:36:59.56` | `2:36:55.56→2:36:58.36` | E -1.20s | Trim 4.00s grid end so L3185 starts on time |
| L3185 (Ren) | Shifted Block Fix | `2:36:59.56→2:37:02.93` | `2:36:58.36→2:37:02.42` | S -1.20s, E -0.51s | ずっとねやりたいやりたいって思ってた楽曲だったので is 2:36:58.36–2:37:02.42 (was 1.20s late) |
| L3186 (Ren) | Shifted Block Fix | `2:37:02.93→2:37:08.14` | `2:37:02.42→2:37:08.14` | S -0.51s | これをね皆さんの近くで披露することができて… starts at 2:37:02.42 (was 510ms late) |
| L3187 (Ren) | Trim Long Linger | `2:37:08.14→2:37:16.01` | `2:37:08.14→2:37:14.80` | E -1.21s | なんだかみんな髪型が変わっちゃったりして ends at 2:37:14.20 (lingered 1.81s) |
| L3189 (Ren) | Trim Long Linger | `2:37:19.11→2:37:23.75` | `2:37:19.11→2:37:22.30` | E -1.45s | 今日ね全員揃って着ることができまして ends at 2:37:21.66 (lingered 2.09s) |
| L3193 (Ren) | Trim Long Linger | `2:37:46.47→2:37:49.91` | `2:37:46.47→2:37:48.60` | E -1.31s | 葉月恋役青山なぎさでした ends at 2:37:47.96 (lingered 1.95s into applause) |
| L3199 (Mei) | Auto Gap Chain | `2:38:19.20→2:38:22.20` | `2:38:19.20→2:38:22.64` | E +0.44s | Extend end by +440ms to close flash gap after audio alignment |
| L3200 (Mei) | Early Start Fix | `2:38:22.20→2:38:26.20` | `2:38:22.64→2:38:26.72` | S +0.44s, E +0.52s | 改めて一人一人のソロ楽曲とか… starts at 2:38:22.88 (was 680ms early) |
| L3201 (Mei) | Early Start Fix | `2:38:26.20→2:38:31.20` | `2:38:26.72→2:38:31.20` | S +0.52s | みんなやっぱり個性豊かで… starts at 2:38:26.86 (was 660ms early) |
| L3206 (Mei) | Shifted Block Fix | `2:38:49.20→2:38:56.20` | `2:38:49.20→2:38:55.35` | E -0.85s | 最高だなってすごく感じた一日でした ends at 2:38:54.88 (lingered 1.32s, pushing L3207 late) |
| L3207 (Mei) | Shifted Block Fix | `2:38:56.20→2:39:00.20` | `2:38:55.35→2:38:59.45` | S -0.85s, E -0.75s | 一人一人がその楽曲との向き合い方だったりとか is 2:38:55.44–58.94 (was 760ms late) |
| L3208 (Mei) | Shifted Block Fix | `2:39:00.20→2:39:03.20` | `2:38:59.45→2:39:02.65` | S -0.75s, E -0.55s | 自分の担当メンバーとの向き合い方だったり is 2:38:59.48–2:39:02.34 (pushed L3209 late) |
| L3209 (Mei) | Shifted Block Fix | `2:39:03.20→2:39:07.20` | `2:39:02.65→2:39:06.95` | S -0.55s, E -0.25s | そういう姿勢をずっと誰よりも近くで見てきたので starts at 2:39:02.72 (was 480ms late) |
| L3210 (Mei) | Shifted Block Fix | `2:39:07.20→2:39:12.20` | `2:39:06.95→2:39:11.48` | S -0.25s, E -0.72s | 改めて尊敬というか学ぶことも多かったですし ends at 2:39:11.48 (pushed L3211 late) |
| L3211 (Mei) | Shifted Block Fix | `2:39:12.20→2:39:16.20` | `2:39:11.48→2:39:16.20` | S -0.72s | これからもっともっとそんな色とりどりの11人で starts at 2:39:11.48 (was 720ms late) |
| L3213 (Mei) | Shifted Block Fix | `2:39:19.20→2:39:21.20` | `2:39:19.20→2:39:20.14` | E -1.06s | …と思います ends at 2:39:20.14 (pushed L3214 1.06s late) |
| L3214 (Mei) | Shifted Block Fix | `2:39:21.20→2:39:23.20` | `2:39:20.14→2:39:22.62` | S -1.06s, E -0.58s | めちゃめちゃ私は楽しかったです is 2:39:20.14–22.62 (was 1.06s late) |
| L3215 (Mei) | Shifted Block Fix | `2:39:23.20→2:39:25.11` | `2:39:22.62→2:39:25.11` | S -0.58s | 皆さん楽しかったですか? starts at 2:39:22.62 (was 580ms late; keeps 2:39:25.11 cut snap) |
| L3221 (Natsumi) | Cut vs. Audio Fix | `2:39:44.00→2:39:48.13` | `2:39:44.00→2:39:47.42` | E -0.71s | 一つ皆さんに質問をしますので ends at 2:39:47.42 (cut snap to 48.13 pushed L3222 710ms late) |
| L3222 (Natsumi) | Cut vs. Audio Fix | `2:39:48.13→2:39:51.00` | `2:39:47.42→2:39:51.00` | S -0.71s | きっと答えはおのおの違うと思うので starts at 2:39:47.42 (reverts 710ms-late cut snap) |
| L3223 (Natsumi) | Late Start Fix | `2:39:51.00→2:39:55.00` | `2:39:51.00→2:39:54.20` | E -0.80s | Trim 4.00s grid end so L3224 starts on 行きますよ (2:39:54.20) |
| L3224 (Natsumi) | Late Start Fix | `2:39:55.00→2:39:56.00` | `2:39:54.20→2:39:56.00` | S -0.80s | 行きますよ ends at 2:39:55.08 (was starting 80ms before phrase ended) |
| L3227 (Natsumi) | Late Start Fix | `2:40:02.00→2:40:04.00` | `2:40:02.00→2:40:03.00` | E -1.00s | 待って待ってフライングしないで ends at 2:40:02.86 (pushed L3228 980ms late) |
| L3228 (Natsumi) | Late Start Fix | `2:40:04.00→2:40:05.00` | `2:40:03.00→2:40:05.00` | S -1.00s | 待って待ってWait for me starts at 2:40:03.02 (was 980ms late) |
| L3230 (Natsumi) | Late Start Fix | `2:40:06.00→2:40:08.00` | `2:40:06.00→2:40:06.90` | E -1.10s | Wait for meですからね ends at 2:40:06.82 (pushed L3231 1.06s late) |
| L3231 (Natsumi) | Late Start Fix | `2:40:08.00→2:40:10.18` | `2:40:06.90→2:40:10.18` | S -1.10s | 行きますよ。せーの! starts at 2:40:06.94 (was 1.06s late; keeps 2:40:10.18 cut snap) |
| L3232 (Group) | Cut vs. Audio Fix | `2:40:14.05→2:40:15.00` | `2:40:13.30→2:40:14.42` | S -0.75s, E -0.58s | Group's わからん is 2:40:13.42–14.34 (cut snap to 14.05 was 630ms late) |
| L3233 (Natsumi) | Late Start Fix | `2:40:15.00→2:40:18.00` | `2:40:14.42→2:40:17.20` | S -0.58s, E -0.80s | まあそういうわけないよねって… is 2:40:14.42–16.64 (was 580ms late & lingered 1.36s) |
| L3235 (Natsumi) | Late Start Fix | `2:40:21.00→2:40:23.00` | `2:40:21.00→2:40:22.22` | E -0.78s | 横浜多かったね ends at 2:40:22.22 (pushed L3236 780ms late) |
| L3236 (Natsumi) | Late Start Fix | `2:40:23.00→2:40:24.00` | `2:40:22.22→2:40:24.00` | S -0.78s | 横浜多かったですけど starts at 2:40:22.22 (was 780ms late) |
| L3240 (Natsumi) | Shifted Block Fix | `2:40:33.00→2:40:36.00` | `2:40:33.00→2:40:34.85` | E -1.15s | 2時間半 ends at 2:40:34.38 (3.00s grid pushed L3241 1.04s late) |
| L3241 (Natsumi) | Shifted Block Fix | `2:40:36.00→2:40:38.00` | `2:40:34.85→2:40:37.34` | S -1.15s, E -0.66s | 2時間3時間 is 2:40:34.96–37.34 (was 1.04s late) |
| L3242 (Natsumi) | Shifted Block Fix | `2:40:38.00→2:40:43.20` | `2:40:37.34→2:40:43.20` | S -0.66s | この時間のために… starts at 2:40:37.34 (was 660ms late) |
| L3249 (Natsumi) | Early Start Fix | `2:41:12.14→2:41:16.92` | `2:41:12.85→2:41:16.92` | S +0.71s | 皆さんからいただいているこの力以上のものを starts at 2:41:12.94 (was 800ms early) |
| L3251 (Natsumi) | Shifted Block Fix | `2:41:21.28→2:41:27.34` | `2:41:21.28→2:41:29.10` | E +1.76s | 歌を届けていくということを夢に掲げているので ends at 2:41:28.74 (was cut 1.40s early!) |
| L3252 (Natsumi) | Shifted Block Fix | `2:41:27.34→2:41:34.68` | `2:41:29.10→2:41:34.68` | S +1.76s | その目標を掲げるためには… starts at 2:41:29.60 (was 2.26s early) |
| L3264 (Natsumi) | Trim Long Linger | `2:42:11.94→2:42:15.04` | `2:42:11.94→2:42:13.60` | E -1.44s | またお会いしましょう ends at 2:42:12.98 (lingered 2.06s) |
| L3265 (Natsumi) | Trim Long Linger | `2:42:15.04→2:42:17.41` | `2:42:15.04→2:42:16.10` | E -1.31s | ありがとう ends at 2:42:15.36 (lingered 2.05s) |
| L3267 (Tomari) | Trim Long Linger | `2:42:20.38→2:42:23.38` | `2:42:20.38→2:42:21.90` | E -1.48s | ありがとうございます ends at 2:42:21.30 (3.00s grid lingered 2.08s) |
| L3276 (Tomari) | Late Start Fix | `2:42:57.15→2:43:00.25` | `2:42:57.15→2:42:59.04` | E -1.21s | 本当にありがとうございます ends at 2:42:59.04 (pushed L3277 1.21s late) |
| L3277 (Tomari) | Late Start Fix | `2:43:00.25→2:43:03.25` | `2:42:59.04→2:43:03.25` | S -1.21s | もうみんながいてくれるから starts at 2:42:59.04 (was 1.21s late) |
| L3280 (Group) | Late Start Fix | `2:43:11.25→2:43:13.25` | `2:43:11.25→2:43:12.48` | E -0.77s | ゆっくりで大丈夫だよ ends at 2:43:12.48 (pushed L3281 770ms late) |
| L3281 (Tomari) | Late Start Fix | `2:43:13.25→2:43:15.50` | `2:43:12.48→2:43:15.50` | S -0.77s | いや本当に大丈夫なんですけど starts at 2:43:12.48 (was 770ms late; keeps 2:43:15.50 cut snap) |
| L3287 (Tomari) | Late Start Fix | `2:43:33.25→2:43:37.25` | `2:43:33.25→2:43:36.62` | E -0.63s | 入れて本当に良かったなって改めて思いました ends at 2:43:36.62 (pushed L3288 630ms late) |
| L3288 (Tomari) | Late Start Fix | `2:43:37.25→2:43:40.25` | `2:43:36.62→2:43:39.29` | S -0.63s, E -0.96s | 本当にだからありがとうございます is 2:43:36.62–38.62 (was 630ms late & lingered 1.63s) |
| L3294 (Tomari) | Trim Long Linger | `2:44:08.24→2:44:16.10` | `2:44:08.24→2:44:11.40` | E -4.70s | 鬼塚冬毬役坂倉花でしたありがとうございました ends at 2:44:10.70 (lingered 5.40s into applause) |
| L3297 (Group) | Early Start Fix | `2:44:22.34→2:44:27.34` | `2:44:24.85→2:44:26.70` | S +2.51s, E -0.64s | 優しい姉じゃん is 2:44:25.00–26.12 (5.00s grid was 2.66s early & lingered 1.22s) |
| L3299 (Kanon) | Early Start Fix | `2:44:33.34→2:44:38.34` | `2:44:34.35→2:44:38.34` | S +1.01s | なんかさっきもMCで言ってくれてた子もいたけど starts at 2:44:34.46 (5.00s grid was 1.12s early) |
| L3304 (Kanon) | Early Start Fix | `2:45:04.72→2:45:08.72` | `2:45:05.50→2:45:07.08` | S +0.78s, E -1.64s | ありがとうございます is 2:45:05.64–06.04 (4.00s grid was 920ms early & lingered 2.68s) |
| L3306 (Kanon) | Early Start Fix | `2:45:12.72→2:45:16.72` | `2:45:13.80→2:45:15.70` | S +1.08s, E -1.02s | ミュージックワールド is 2:45:14.04–15.02 (4.00s grid was 1.32s early) |
| L3309 (Group) | Shifted Block Fix | `2:45:20.53→2:45:22.72` | `2:45:20.53→2:45:21.05` | E -1.67s | ミュージックワールドだね ends at 2:45:21.00 (pushed L3310 1.72s late) |
| L3310 (Group) | Shifted Block Fix | `2:45:22.72→2:45:24.72` | `2:45:21.05→2:45:22.80` | S -1.67s, E -1.92s | ミュージックワールド is 2:45:21.00–22.80 (was 1.72s late) |
| L3311 (Natsumi) | Shifted Block Fix | `2:45:24.72→2:45:26.72` | `2:45:22.80→2:45:26.20` | S -1.92s, E -0.52s | ミュージックのワールドですの is 2:45:22.80–25.62 (was 1.92s late) |
| L3313 (Natsumi) | Shifted Block Fix | `2:45:28.72→2:45:30.72` | `2:45:28.72→2:45:29.32` | E -1.40s | メイ ends at 2:45:29.32 (pushed L3314 1.40s late) |
| L3314 (Natsumi) | Shifted Block Fix | `2:45:30.72→2:45:32.72` | `2:45:29.32→2:45:32.01` | S -1.40s, E -0.71s | ミュージックのワールドです is 2:45:29.32–31.42 (was 1.40s late) |
| L3315 (Natsumi) | Shifted Block Fix | `2:45:32.72→2:45:34.72` | `2:45:32.72→2:45:34.20` | E -0.52s | メイちゃん ends at 2:45:34.22 (pushed L3316 500ms late) |
| L3316 (Natsumi) | Shifted Block Fix | `2:45:34.72→2:45:38.72` | `2:45:34.20→2:45:37.18` | S -0.52s, E -1.54s | メイ心の底から笑ってますの is 2:45:34.22–36.62 (was 500ms late & lingered 2.10s) |
| L3317 (Ren) | Shifted Block Fix | `2:45:38.72→2:45:40.72` | `2:45:38.72→2:45:40.05` | E -0.67s | にこやかにしてください ends at 2:45:39.68 (pushed L3318 late) |
| L3318 (Sumire) | Shifted Block Fix | `2:45:40.72→2:45:41.72` | `2:45:40.05→2:45:41.16` | S -0.67s, E -0.56s | わーすごい笑顔 is 2:45:39.68–41.16 (was 560ms+ late) |
| L3319 (Group) | Shifted Block Fix | `2:45:41.72→2:45:42.98` | `2:45:41.16→2:45:42.98` | S -0.56s | メイちゃん starts at 2:45:41.16 (was 560ms late; keeps 2:45:42.98 cut snap) |
| L3322 (Natsumi) | Late Start Fix | `2:45:44.72→2:45:46.72` | `2:45:44.72→2:45:46.20` | E -0.52s | Trim end (2:45:46.72→2:45:46.20) so L3323 starts on voice onset |
| L3323 (Sumire) | Late Start Fix | `2:45:46.72→2:45:47.80` | `2:45:46.20→2:45:47.80` | S -0.52s | Sumire's メイちゃん?メイ? starts at 2:45:46.06–46.34 (was 660ms late) |
| L3328 (Kanon) | Cut vs. Audio Fix | `2:46:04.74→2:46:06.40` | `2:46:02.70→2:46:06.40` | S -2.04s | Kanon's いやーちょっとね改めてアンコールなんで starts at 2:46:02.70 (PCM verified; cut snap 04.74 was 2.04s late) |
| L3335 (Kanon) | Trim Long Linger | `2:46:23.40→2:46:27.16` | `2:46:23.40→2:46:26.00` | E -1.16s | お席立っていただいて ends at 2:46:25.38 (lingered 1.78s) |
| L3336 (Chisato) | Trim Long Linger | `2:46:27.16→2:46:29.06` | `2:46:27.16→2:46:28.35` | E -0.71s | ありがとう ends at 2:46:27.52 (lingered 1.54s) |
| L3340 (Default) | Early Start Fix | `2:46:38.40→2:46:41.21` | `2:46:39.10→2:46:41.21` | S +0.70s | では聴いてください starts at 2:46:39.26 (was 860ms early) |
| L3409 (Sumire) | Shifted Block Fix | `2:51:37.37→2:51:41.11` | `2:51:37.37→2:51:40.44` | E -0.67s | 本日は最高の思い出を本当にありがとう ends at 2:51:40.44 (pushed L3410 670ms late) |
| L3410 (Sumire) | Shifted Block Fix | `2:51:41.11→2:51:43.51` | `2:51:40.44→2:51:43.45` | S -0.67s, E -0.06s | 最後の曲です聴いてください is 2:51:40.44–42.86 (was 670ms late) |
| L3411 (Sumire) | Shifted Block Fix | `2:51:43.51→2:51:45.95` | `2:51:43.45→2:51:45.95` | S -0.06s | Day1! (keeps exact 2:51:45.95 cut-frame end) |
| L3501 (Kanon) | Early Start Fix | `2:55:31.06→2:55:33.87` | `2:55:32.70→2:55:33.87` | S +1.64s | ありがとうございましたー! starts at 2:55:32.88 (was 1.82s early) |
| L3518 (Group) | Trim Long Linger | `2:56:28.47→2:56:31.15` | `2:56:28.47→2:56:29.80` | E -1.35s | ありがとうございました ends at 2:56:28.78 (lingered 2.37s) |
| L3519 (Kanon) | Late Start Fix | `2:56:32.97→2:56:34.47` | `2:56:32.30→2:56:34.47` | S -0.67s | ちょっと配信 starts at 2:56:32.40 (was 570ms late) |
| L3522 (Kanon) | Late Start Fix | `2:56:37.47→2:56:40.47` | `2:56:37.47→2:56:39.55` | E -0.92s | 配信の皆さんもありがとうございました ends at 2:56:39.12 (pushed L3523 790ms–1.35s late) |
| L3523 (Kanon) | Late Start Fix | `2:56:40.47→2:56:42.47` | `2:56:39.55→2:56:41.90` | S -0.92s, E -0.57s | ありがとねー is 2:56:39.12–41.32 (was 790ms–1.35s late) |
| L3526 (Group) | Auto Gap Chain | `2:56:48.47→2:56:50.95` | `2:56:48.47→2:56:51.10` | E +0.15s | Extend end by +150ms to close flash gap after audio alignment |
| L3527 (Kanon) | Late Start Fix | `2:56:52.96→2:56:55.76` | `2:56:51.10→2:56:55.05` | S -1.86s, E -0.71s | ありがとうございましたー is 2:56:51.22–54.50 (was 1.74s late & pushed L3528 late) |
| L3528 (Chisato) | Late Start Fix | `2:56:55.76→2:56:58.96` | `2:56:55.05→2:56:58.96` | S -0.71s | 見えてるよみんなー starts at 2:56:55.18 (was 580ms late) |
| L3531 (Kanon) | Cut vs. Audio Fix | `2:57:06.33→2:57:10.40` | `2:57:07.90→2:57:10.40` | S +1.57s | Kanon's またねでいきましょうか starts at ~2:57:08.00 (PCM verified; cut snap 06.33 was 1.7s–2.3s early) |
| L3532 (Default) | Late Start Fix | `2:57:10.40→2:57:12.94` | `2:57:10.40→2:57:12.42` | E -0.52s | 皆さんまたLiella!に会いに来てください ends at 2:57:12.42 (pushed L3533 520ms late) |
| L3533 (Kanon) | Late Start Fix | `2:57:12.94→2:57:13.84` | `2:57:12.42→2:57:13.84` | S -0.52s | せーの starts at 2:57:12.42 (was 520ms late) |
| L3534 (Group) | Trim Long Linger | `2:57:13.84→2:57:20.11` | `2:57:13.84→2:57:16.20` | E -3.91s | またねー ends at 2:57:15.36 (lingered 4.75s into applause) |
| L3535 (Group) | Late Start Fix | `2:57:20.11→2:57:30.72` | `2:57:20.11→2:57:30.20` | E -0.52s | Trim end so L3536 starts on また会おうね (2:57:30.26) |
| L3536 (Chisato) | Late Start Fix | `2:57:30.72→2:57:31.98` | `2:57:30.20→2:57:31.98` | S -0.52s | また会おうね starts at 2:57:30.26 (was 460ms late) |
