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
