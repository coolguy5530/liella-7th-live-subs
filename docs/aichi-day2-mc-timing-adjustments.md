# Aichi Day 2 — MC Timing Adjustments (Camera-Cut Snapping, Gap Chaining & PCM Audio Sync)

Applied above baseline commit `9a83535` in dedicated per-MC commits:
- **MC1 (`74ee6cd`):** 107 fixes
- **MC2 (`aa02179`):** 13 fixes
- **MC3 & Curtain Calls (`6825791`):** 158 fixes
- **Total:** **278 timing & audio-sync fixes** (`0` remaining flash gaps `< 500 ms`, `0` cues `< 500 ms`, `0` overlaps).

Stacked before/after comparison clips with synced audio (`960×1080`, H.264 + AAC) are generated in `clips/day2/` (gitignored).

## MC1 (107 fixes)

| Line(s) & Speaker | Type | Old | New | Delta | Context |
|---|---|---|---|---|---|
| L244 (Kanon) | Audio-Sync (Onset) | Start 0:10:47.24 | Start 0:10:47.62 | +11f (+380ms) | "Come on over here, everyone in Liella!!" — trim Whisper leading silence to PCM voice onset. |
| L248 (Kanon) | Audio-Sync (Onset) | Start 0:10:58.88 | Start 0:10:59.06 | +5f (+180ms) | "Alright! Here we go, here we go!" — trim Whisper leading silence to PCM voice onset. |
| L250 (Group) | Audio-Sync (Onset) | Start 0:11:05.66 | Start 0:11:06.04 | +11f (+380ms) | "Liella!!" — trim Whisper leading silence to PCM voice onset. |
| L256 (Margarete) | Audio-Sync (Onset) | Start 0:11:27.62 | Start 0:11:27.96 | +10f (+340ms) | "Everyone in Aichi, and you watching on the stream!" — trim Whisper leading silence to PCM voice onset. |
| L257 (Margarete) | Audio-Sync (Onset) | Start 0:11:32.96 | Start 0:11:33.34 | +11f (+380ms) | "Call out my name nice and loud!" — trim Whisper leading silence to PCM voice onset. |
| L260 (Margarete) | Audio-Sync (Onset) | Start 0:11:42.96 | Start 0:11:43.36 | +12f (+400ms) | "No, WE will show you what real singing is!" — trim Whisper leading silence to PCM voice onset. |
| L271 (Shiki) | Audio-Sync (Onset) | Start 0:12:30.46 | Start 0:12:30.90 | +13f (+440ms) | "Did you see that? Did you see what she just did?" — trim Whisper leading silence to PCM voice onset. |
| L273 (Shiki) | Audio-Sync (Onset) | Start 0:12:45.48 | Start 0:12:45.58 | +3f (+100ms) | "Since this is the finale, forget about tomorrow and jus" — trim Whisper leading silence to PCM voice onset. |
| L274 (Kinako) | Audio-Sync (Onset) | Start 0:12:54.02 | Start 0:12:54.40 | +11f (+380ms) | "Alright!" — trim Whisper leading silence to PCM voice onset. |
| L277 (Audience) | Audio-Sync (Onset) | Start 0:13:07.54 | Start 0:13:07.70 | +5f (+160ms) | "Good evening-ssu!" — trim Whisper leading silence to PCM voice onset. |
| L279 (Audience) | Audio-Sync (Onset) | Start 0:13:14.44 | Start 0:13:14.84 | +12f (+400ms) | "Aichi Sky Expo!" — trim Whisper leading silence to PCM voice onset. |
| L283 (Kinako) | Audio-Sync (Onset) | Start 0:13:29.66 | Start 0:13:30.12 | +14f (+460ms) | "I'm going to give it my all as Super Ultimate Kinako!" — trim Whisper leading silence to PCM voice onset. |
| L287 (Sumire) | Audio-Sync (Onset) | Start 0:13:43.10 | Start 0:13:43.36 | +8f (+260ms) | "Everyone at Aichi Sky Expo..." — trim Whisper leading silence to PCM voice onset. |
| L289 (Sumire) | Audio-Sync (Onset) | Start 0:13:55.04 | Start 0:13:55.42 | +11f (+380ms) | "Galaxy!!" — trim Whisper leading silence to PCM voice onset. |
| L292 (Sumire) | Audio-Sync (Onset) | Start 0:14:07.64 | Start 0:14:07.80 | +5f (+160ms) | "Hi! I'm Naomi Payton, aka Pei-chan, the voice of Sumire" — trim Whisper leading silence to PCM voice onset. |
| L293 (Sumire) | Audio-Sync (Onset) | Start 0:14:11.58 | Start 0:14:11.98 | +12f (+400ms) | "I want to make tons of wonderful memories with you toda" — trim Whisper leading silence to PCM voice onset. |
| L298 (Keke) | Audio-Sync (Onset) | Start 0:14:30.82 | Start 0:14:31.16 | +10f (+340ms) | "Here we go!" — trim Whisper leading silence to PCM voice onset. |
| L299 (Keke) | Audio-Sync (Onset) | Start 0:14:33.44 | Start 0:14:33.56 | +4f (+120ms) | "Taihao de ichiban!" — trim Whisper leading silence to PCM voice onset. |
| L300 (Keke) | Audio-Sync (Onset) | Start 0:14:36.80 | Start 0:14:37.30 | +15f (+500ms) | "Anyone with a wonderful voice?" — trim Whisper leading silence to PCM voice onset. |
| L303 (Keke) | Audio-Sync (Onset) | Start 0:14:47.94 | Start 0:14:48.22 | +8f (+280ms) | "Anyone with a wonderful voice?" — trim Whisper leading silence to PCM voice onset. |
| L307 (Keke) | Audio-Sync (Onset) | Start 0:15:11.24 | Start 0:15:11.74 | +15f (+500ms) | "Anyone with a wonderful voice?" — trim Whisper leading silence to PCM voice onset. |
| L313 (Audience) | Audio-Sync (Onset) | Start 0:15:29.64 | Start 0:15:29.82 | +5f (+180ms) | "Yeah!!" — trim Whisper leading silence to PCM voice onset. |
| L323 (Kanon) | Audio-Sync (Onset) | Start 0:16:17.66 | Start 0:16:17.76 | +3f (+100ms) | "I want to run right alongside all of you until the very" — trim Whisper leading silence to PCM voice onset. |
| L328 (Chisato) | Audio-Sync (Onset) | Start 0:16:38.46 | Start 0:16:38.70 | +7f (+240ms) | "Here we go!" — trim Whisper leading silence to PCM voice onset. |
| L329 (Chisato) | Audio-Sync (Onset) | Start 0:16:40.44 | Start 0:16:40.82 | +11f (+380ms) | "Everyone in the venue..." — trim Whisper leading silence to PCM voice onset. |
| L333 (Chisato) | Audio-Sync (Onset) | Start 0:16:50.28 | Start 0:16:50.54 | +8f (+260ms) | "Uissu, uissu, uissu!" — trim Whisper leading silence to PCM voice onset. |
| L337 (Chisato) | Audio-Sync (Onset) | Start 0:17:00.92 | Start 0:17:01.12 | +6f (+200ms) | "Today too—well, especially today—" — trim Whisper leading silence to PCM voice onset. |
| L339 (Chisato) | Audio-Sync (Onset) | Start 0:17:08.92 | Start 0:17:09.32 | +12f (+400ms) | "and make this the best day ever!" — trim Whisper leading silence to PCM voice onset. |
| L341 (Ren) | Audio-Sync (Onset) | Start 0:17:16.72 | Start 0:17:17.14 | +13f (+420ms) | "Yes, thank you so much!" — trim Whisper leading silence to PCM voice onset. |
| L342 (Ren) | Audio-Sync (Onset) | Start 0:17:20.52 | Start 0:17:21.06 | +16f (+540ms) | "Everyone, would you call my name—oops, wait..." — trim Whisper leading silence to PCM voice onset. |
| L343 (Ren) | Audio-Sync (Onset) | Start 0:17:25.54 | Start 0:17:25.92 | +11f (+380ms) | "Will you call out my name for me?" — trim Whisper leading silence to PCM voice onset. |
| L345 (Ren) | Audio-Sync (Onset) | Start 0:17:32.22 | Start 0:17:32.68 | +14f (+460ms) | "Hazuki Ren!" — trim Whisper leading silence to PCM voice onset. |
| L356 (Mei) | Audio-Sync (Onset) | Start 0:18:07.82 | Start 0:18:08.20 | +11f (+380ms) | "What're you staring at?!" — trim Whisper leading silence to PCM voice onset. |
| L365 (Natsumi) | Audio-Sync (Onset) | Start 0:18:39.66 | Start 0:18:39.98 | +10f (+320ms) | "All you OniNuts Inc. employees gathered here at Aichi S" — trim Whisper leading silence to PCM voice onset. |
| L385 (Group) | Audio-Sync (Onset) | Start 0:20:06.46 | Start 0:20:06.78 | +10f (+320ms) | "Once again, all eleven of us are Liella!! Great to be h" — trim Whisper leading silence to PCM voice onset. |
| L386 (Ren) | Audio-Sync (Onset) | Start 0:20:15.66 | Start 0:20:15.78 | +4f (+120ms) | "Liella! 7th LoveLive! ~Fly! MUSIC WORLD♪~!" — trim Whisper leading silence to PCM voice onset. |
| L387 (Ren) | Audio-Sync (Onset) | Start 0:20:19.66 | Start 0:20:19.78 | +4f (+120ms) | "Today is already the final day of the tour, everyone!" — trim Whisper leading silence to PCM voice onset. |
| L394 (Group) | Audio-Sync (Onset) | Start 0:20:39.38 | Start 0:20:39.58 | +6f (+200ms) | "Yoo-hoo!!" — trim Whisper leading silence to PCM voice onset. |
| L399 (Kanon) | Audio-Sync (Onset) | Start 0:20:53.80 | Start 0:20:53.90 | +3f (+100ms) | "It's Music World!" — trim Whisper leading silence to PCM voice onset. |
| L401 (Kinako) | Audio-Sync (Onset) | Start 0:20:57.16 | Start 0:20:57.32 | +5f (+160ms) | "It's Music World, alright!" — trim Whisper leading silence to PCM voice onset. |
| L403 (Group) | Audio-Sync (Onset) | Start 0:21:00.78 | Start 0:21:00.94 | +5f (+160ms) | "It really was! Amazing!" — trim Whisper leading silence to PCM voice onset. |
| L405 (Kanon) | Audio-Sync (Onset) | Start 0:21:06.38 | Start 0:21:06.78 | +12f (+400ms) | "Wait a second, I'm getting embarrassed!" — trim Whisper leading silence to PCM voice onset. |
| L411 (Kanon) | Audio-Sync (Onset) | Start 0:21:20.32 | Start 0:21:20.68 | +11f (+360ms) | "Such a huge cheer went up—it was lovely!" — trim Whisper leading silence to PCM voice onset. |
| L412 (Kinako) | Audio-Sync (Onset) | Start 0:21:24.08 | Start 0:21:24.22 | +4f (+140ms) | "It felt like climax-level hype right from the very begi" — trim Whisper leading silence to PCM voice onset. |
| L420 (Kinako) | Audio-Sync (Onset) | Start 0:22:00.58 | Start 0:22:00.90 | +10f (+320ms) | "Man, Kanon-senpai..." — trim Whisper leading silence to PCM voice onset. |
| L421 (Kinako) | Audio-Sync (Onset) | Start 0:22:03.76 | Start 0:22:03.96 | +6f (+200ms) | "Music World really is amazing-ssu!" — trim Whisper leading silence to PCM voice onset. |
| L423 (Chisato) | Audio-Sync (Onset) | Start 0:22:09.30 | Start 0:22:09.62 | +10f (+320ms) | "Can everyone do the "Utopia Magic" heart?" — trim Whisper leading silence to PCM voice onset. |
| L425 (Chisato) | Audio-Sync (Onset) | Start 0:22:13.44 | Start 0:22:13.78 | +10f (+340ms) | "Yeah, I used to be pretty bad at it myself!" — trim Whisper leading silence to PCM voice onset. |
| L426 (Chisato) | Audio-Sync (Onset) | Start 0:22:16.38 | Start 0:22:16.70 | +10f (+320ms) | "You make a heart with your thumb, index, and middle fin" — trim Whisper leading silence to PCM voice onset. |
| L438 (Chisato) | Audio-Sync (Onset) | Start 0:22:46.28 | Start 0:22:46.48 | +6f (+200ms) | "We're only two songs in!" — trim Whisper leading silence to PCM voice onset. |
| L439 (Kanon) | Audio-Sync (Onset) | Start 0:22:47.86 | Start 0:22:48.18 | +10f (+320ms) | "Don't cramp up on us already!" — trim Whisper leading silence to PCM voice onset. |
| L440 (Tomari) | Audio-Sync (Onset) | Start 0:22:50.52 | Start 0:22:50.62 | +3f (+100ms) | "Is cramping up allowed today?" — trim Whisper leading silence to PCM voice onset. |
| L443 (Kanon) | Audio-Sync (Onset) | Start 0:22:57.98 | Start 0:22:58.22 | +7f (+240ms) | "We want everyone to have fun safely!" — trim Whisper leading silence to PCM voice onset. |
| L447 (Kanon) | Audio-Sync (Onset) | Start 0:23:09.98 | Start 0:23:10.50 | +16f (+520ms) | "We're heading into our next song—are you ready?" — trim Whisper leading silence to PCM voice onset. |
| L450 (Kanon) | Audio-Sync (Onset) | Start 0:23:15.34 | Start 0:23:15.68 | +10f (+340ms) | "Then let's go search for our next thrill together!" — trim Whisper leading silence to PCM voice onset. |
| L257→L258 (Margarete → Audience) | Close Gap | End 0:11:35.94 (260ms gap) | End 0:11:36.20 (0ms) | +8f (+260ms) | "Call out my name nice and loud!" → "Wien Margarete!!" — close 260ms flashing gap. |
| L268→L269 (Shiki → Audience) | Close Gap | End 0:12:20.30 (260ms gap) | End 0:12:20.56 (0ms) | +8f (+260ms) | "And you?" → "Liella!!" — close 260ms flashing gap. |
| L289→L290 (Sumire → Audience) | Close Gap | End 0:13:56.16 (440ms gap) | End 0:13:56.60 (0ms) | +13f (+440ms) | "Galaxy!!" → "Galaxy!!" — close 440ms flashing gap. |
| L334→L335 (Audience → Chisato) | Close Gap | End 0:16:55.12 (480ms gap) | End 0:16:55.60 (0ms) | +14f (+480ms) | "Uissu, uissu, uissu!" → "Thank you!" — close 480ms flashing gap. |
| L367→L368 (Natsumi → Audience) | Close Gap | End 0:18:51.38 (120ms gap) | End 0:18:51.50 (0ms) | +4f (+120ms) | "OniNuts!" → "OniNuts!" — close 120ms flashing gap. |
| L368→L369 (Audience → Natsumi) | Close Gap | End 0:18:53.40 (440ms gap) | End 0:18:53.84 (0ms) | +13f (+440ms) | "OniNuts!" → "Thank you!" — close 440ms flashing gap. |
| L382→L383 (Tomari → Tomari) | Close Gap | End 0:19:53.70 (80ms gap) | End 0:19:53.78 (0ms) | +2f (+80ms) | "Asking you to do that and then s" → "Still, I just love you all way t" — close 80ms flashing gap. |
| L389→L390 (Group → Kanon) | Gap → Cut | End 0:20:26.40 / Start 0:20:26.88 (480ms gap) | Swap 0:20:26.64 | +0f (+0ms) | "Not yet!" → "Right—we've only performed two s" — snap swap cleanly onto camera cut (0:20:26.64). |
| L392→L393 (Ren → Ren) | Swap → Cut | Swap 0:20:33.82 | Swap 0:20:33.78 | -1f (-40ms) | "We have indeed barely started!" → "And it sounds like lots of peopl" — snap swap cleanly onto camera cut (0:20:33.78). |
| L393→L394 (Ren → Group) | Gap → Cut | End 0:20:39.38 / Start 0:20:39.58 (200ms gap) | Swap 0:20:39.25 | -7f (-230ms) | "And it sounds like lots of peopl" → "Yoo-hoo!!" — snap swap cleanly onto camera cut (0:20:39.25). |
| L394→L395 (Group → Kanon) | Close Gap | End 0:20:40.62 (340ms gap) | End 0:20:40.96 (0ms) | +10f (+340ms) | "Yoo-hoo!!" → "Can you see us? Thank you so muc" — close 340ms flashing gap. |
| L400→L401 (Ren → Kinako) | Close Gap | End 0:20:57.16 (160ms gap) | End 0:20:57.32 (0ms) | +5f (+160ms) | "How gorgeous is this?" → "It's Music World, alright!" — close 160ms flashing gap. |
| L402→L403 (Tomari → Group) | Gap → Cut | End 0:21:00.78 / Start 0:21:00.94 (160ms gap) | Swap 0:21:00.78 | -2f (-80ms) | "Kanon-senpai's singing voice was" → "It really was! Amazing!" — snap swap cleanly onto camera cut (0:21:00.78). |
| L424→L425 (Kanon → Chisato) | Close Gap | End 0:22:13.44 (340ms gap) | End 0:22:13.78 (0ms) | +10f (+340ms) | "This one's tricky!" → "Yeah, I used to be pretty bad at" — close 340ms flashing gap. |
| L425→L426 (Chisato → Chisato) | Close Gap | End 0:22:16.38 (320ms gap) | End 0:22:16.70 (0ms) | +10f (+320ms) | "Yeah, I used to be pretty bad at" → "You make a heart with your thumb" — close 320ms flashing gap. |
| L437→L438 (Chisato → Chisato) | Gap → Cut | End 0:22:46.28 / Start 0:22:46.48 (200ms gap) | Swap 0:22:46.21 | -5f (-170ms) | "Anyone feeling a cramp, go ahead" → "We're only two songs in!" — snap swap cleanly onto camera cut (0:22:46.21). |
| L444→L445 (Chisato → Kanon) | Close Gap | End 0:23:00.94 (480ms gap) | End 0:23:01.42 (0ms) | +14f (+480ms) | "Because this is Music World!" → "Right! Thank you all for cheerin" — close 480ms flashing gap. |
| L447→L448 (Kanon → Audience) | Close Gap | End 0:23:12.46 (440ms gap) | End 0:23:12.90 (0ms) | +13f (+440ms) | "We're heading into our next song" → "Yeah!!" — close 440ms flashing gap. |
| L243 (Group) | Start → Cut (Pop-in) | Start 0:10:41.38 | Start 0:10:41.52 | +4f (+140ms) | "Thank you! Thank you!" — align standalone start with camera cut (0:10:41.52). |
| L243 (Group) | End → Cut (Bleed) | End 0:10:43.80 | End 0:10:43.66 | -4f (-140ms) | "Thank you! Thank you!" — trim post-cut bleed (0:10:43.66). |
| L245 (Group) | End → Cut (Bleed) | End 0:10:50.20 | End 0:10:50.10 | -3f (-100ms) | "Coming!" — trim post-cut bleed (0:10:50.10). |
| L250 (Group) | Start → Cut (Late) | Start 0:11:06.04 | Start 0:11:05.95 | -3f (-90ms) | "Liella!!" — align standalone start with camera cut (0:11:05.95). |
| L251 (Group) | End → Cut (Bleed) | End 0:11:11.00 | End 0:11:10.85 | -4f (-150ms) | "Great to see you today!" — trim post-cut bleed (0:11:10.85). |
| L253 (Kanon) | Start → Cut (Late) | Start 0:11:20.38 | Start 0:11:20.30 | -2f (-80ms) | "First up, let us introduce ourselves!" — align standalone start with camera cut (0:11:20.30). |
| L255 (Margarete) | End → Cut (Early) | End 0:11:26.88 | End 0:11:26.90 | +1f (+20ms) | "Here we go!" — extend to cut (0:11:26.90). |
| L257 (Margarete) | Start → Cut (Late) | Start 0:11:33.34 | Start 0:11:33.08 | -8f (-260ms) | "Call out my name nice and loud!" — align standalone start with camera cut (0:11:33.08). |
| L270 (Shiki) | End → Cut (Early) | End 0:12:27.32 | End 0:12:27.53 | +6f (+210ms) | "Thank you. I'm Wakana Ookuma, the voice of Shiki Wak" — extend to cut (0:12:27.53). |
| L272 (Shiki) | End → Cut (Bleed) | End 0:12:44.82 | End 0:12:44.71 | -3f (-110ms) | "You got that on camera, right? Properly? I'm going t" — trim post-cut bleed (0:12:44.71). |
| L274 (Kinako) | Start → Cut (Late) | Start 0:12:54.40 | Start 0:12:54.36 | -1f (-40ms) | "Alright!" — align standalone start with camera cut (0:12:54.36). |
| L278 (Kinako) | Start → Cut (Late) | Start 0:13:10.00 | Start 0:13:09.77 | -7f (-230ms) | "Where on earth am I right now-ssu?" — align standalone start with camera cut (0:13:09.77). |
| L285 (Sumire) | Start → Cut (Pop-in) | Start 0:13:38.44 | Start 0:13:38.47 | +1f (+30ms) | "Alright!" — align standalone start with camera cut (0:13:38.47). |
| L292 (Sumire) | Start → Cut (Late) | Start 0:14:07.80 | Start 0:14:07.66 | -4f (-140ms) | "Hi! I'm Naomi Payton, aka Pei-chan, the voice of Sum" — align standalone start with camera cut (0:14:07.66). |
| L304 (Keke) | Start → Cut (Pop-in) | Start 0:14:54.80 | Start 0:14:54.81 | +0f (+10ms) | "Anyone in the back with a wonderful voice?" — align standalone start with camera cut (0:14:54.81). |
| L306 (Keke) | Start → Cut (Pop-in) | Start 0:15:04.44 | Start 0:15:04.49 | +1f (+50ms) | "Whoa, hey! Don't laugh!" — align standalone start with camera cut (0:15:04.49). |
| L308 (Keke) | End → Cut (Bleed) | End 0:15:15.70 | End 0:15:15.60 | -3f (-100ms) | "Thank you!" — trim post-cut bleed (0:15:15.60). |
| L313 (Audience) | Start → Cut (Pop-in) | Start 0:15:29.82 | Start 0:15:29.91 | +3f (+90ms) | "Yeah!!" — align standalone start with camera cut (0:15:29.91). |
| L321 (Kanon) | Start → Cut (Late) | Start 0:16:10.20 | Start 0:16:10.05 | -4f (-150ms) | "Thank you so much!" — align standalone start with camera cut (0:16:10.05). |
| L326 (Kanon) | Start → Cut (Late) | Start 0:16:27.96 | Start 0:16:27.84 | -4f (-120ms) | "I'm Sayuri Date, aka Sayurin, the voice of Kanon Shi" — align standalone start with camera cut (0:16:27.84). |
| L330 (Chisato) | Start → Cut (Pop-in) | Start 0:16:43.30 | Start 0:16:43.49 | +6f (+190ms) | "And..." — align standalone start with camera cut (0:16:43.49). |
| L335 (Chisato) | End → Cut (Early) | End 0:16:56.40 | End 0:16:56.53 | +4f (+130ms) | "Thank you!" — extend to cut (0:16:56.53). |
| L341 (Ren) | End → Cut (Early) | End 0:17:18.86 | End 0:17:19.19 | +10f (+330ms) | "Yes, thank you so much!" — extend to cut (0:17:19.19). |
| L369 (Natsumi) | End → Cut (Early) | End 0:18:54.80 | End 0:18:54.95 | +4f (+150ms) | "Thank you!" — extend to cut (0:18:54.95). |
| L373 (Natsumi) | End → Cut (Early) | End 0:19:11.88 | End 0:19:11.90 | +1f (+20ms) | "Let's give it our all!" — extend to cut (0:19:11.90). |
| L388 (Audience) | Start → Cut (Late) | Start 0:20:23.80 | Start 0:20:23.64 | -5f (-160ms) | "Aww!!" — align standalone start with camera cut (0:20:23.64). |
| L400 (Ren) | Start → Cut (Pop-in) | Start 0:20:55.64 | Start 0:20:55.87 | +7f (+230ms) | "How gorgeous is this?" — align standalone start with camera cut (0:20:55.87). |
| L403 (Group) | End → Cut (Bleed) | End 0:21:02.16 | End 0:21:02.08 | -2f (-80ms) | "It really was! Amazing!" — trim post-cut bleed (0:21:02.08). |
| L423 (Chisato) | Start → Cut (Late) | Start 0:22:09.62 | Start 0:22:09.51 | -3f (-110ms) | "Can everyone do the "Utopia Magic" heart?" — align standalone start with camera cut (0:22:09.51). |
| L432 (Margarete) | Start → Cut (Pop-in) | Start 0:22:34.14 | Start 0:22:34.30 | +5f (+160ms) | "Pretty impressive!" — align standalone start with camera cut (0:22:34.30). |
| L440 (Tomari) | Start → Cut (Late) | Start 0:22:50.62 | Start 0:22:50.52 | -3f (-100ms) | "Is cramping up allowed today?" — align standalone start with camera cut (0:22:50.52). |
| L446 (Group) | Start → Cut (Late) | Start 0:23:07.18 | Start 0:23:07.17 | 0f (-10ms) | "Thank you!" — align standalone start with camera cut (0:23:07.17). |
| L447 (Kanon) | Start → Cut (Late) | Start 0:23:10.50 | Start 0:23:10.47 | -1f (-30ms) | "We're heading into our next song—are you ready?" — align standalone start with camera cut (0:23:10.47). |
| L450 (Kanon) | Start → Cut (Late) | Start 0:23:15.68 | Start 0:23:15.61 | -2f (-70ms) | "Then let's go search for our next thrill together!" — align standalone start with camera cut (0:23:15.61). |

## MC2 (13 fixes)

| Line(s) & Speaker | Type | Old | New | Delta | Context |
|---|---|---|---|---|---|
| L2425→L2426 (Kanon → Kanon) | Close Gap | End 1:56:44.12 (480ms gap) | End 1:56:44.60 (0ms) | +14f (+480ms) | "not just for this song, your pow" → "that just now, right over there " — close 480ms flashing gap. |
| L2440→L2441 (Kanon → Group) | Close Gap | End 1:57:30.24 (440ms gap) | End 1:57:30.68 (0ms) | +13f (+440ms) | "Everyone in Liella!, can you sin" → "We can! Let's sing it!" — close 440ms flashing gap. |
| L2442→L2443 (Kanon → Audience) | Close Gap | End 1:57:35.70 (100ms gap) | End 1:57:35.80 (0ms) | +3f (+100ms) | "Can all of you sing with us too?" → "Yeah!!" — close 100ms flashing gap. |
| L2411 (Chisato) | Start → Cut (Pop-in) | Start 1:56:03.68 | Start 1:56:03.74 | +2f (+60ms) | "We're so close!" — align standalone start with camera cut (1:56:03.74). |
| L2413 (Ren) | Start → Cut (Late) | Start 1:56:07.98 | Start 1:56:07.94 | -1f (-40ms) | "So close, so close!" — align standalone start with camera cut (1:56:07.94). |
| L2413 (Ren) | End → Cut (Early) | End 1:56:09.22 | End 1:56:09.35 | +4f (+130ms) | "So close, so close!" — extend to cut (1:56:09.35). |
| L2414 (Group) | Start → Cut (Pop-in) | Start 1:56:10.90 | Start 1:56:11.05 | +4f (+150ms) | "The heat's intense!" — align standalone start with camera cut (1:56:11.05). |
| L2417 (Kanon) | Start → Cut (Late) | Start 1:56:19.80 | Start 1:56:19.59 | -6f (-210ms) | "Everyone, we just performed "OPEN THE G☆TE!!!" a sec" — align standalone start with camera cut (1:56:19.59). |
| L2419 (Kanon) | Start → Cut (Late) | Start 1:56:27.84 | Start 1:56:27.73 | -3f (-110ms) | "Whoa, the heat in here is incredible!" — align standalone start with camera cut (1:56:27.73). |
| L2431 (Kanon) | Start → Cut (Late) | Start 1:56:58.86 | Start 1:56:58.73 | -4f (-130ms) | "Everyone doing okay? Hanging in there?" — align standalone start with camera cut (1:56:58.73). |
| L2437 (Kanon) | End → Cut (Early) | End 1:57:21.32 | End 1:57:21.42 | +3f (+100ms) | "the next song is actually our final song!" — extend to cut (1:57:21.42). |
| L2443 (Audience) | End → Cut (Early) | End 1:57:36.60 | End 1:57:36.90 | +9f (+300ms) | "Yeah!!" — extend to cut (1:57:36.90). |
| L2446 (Kanon) | Start → Cut (Pop-in) | Start 1:57:42.98 | Start 1:57:43.17 | +6f (+190ms) | "Then let's go! "Sing! Shine! Smile!"" — align standalone start with camera cut (1:57:43.17). |

## MC3 (158 fixes)

| Line(s) & Speaker | Type | Old | New | Delta | Context |
|---|---|---|---|---|---|
| L2820 (Sumire) | Audio-Sync (Onset) | Start 2:18:14.18 | Start 2:18:14.52 | +10f (+340ms) | "There are almost too many highlights in this show to ev" — trim Whisper leading silence to PCM voice onset. |
| L2821 (Sumire) | Audio-Sync (Onset) | Start 2:18:19.22 | Start 2:18:19.34 | +4f (+120ms) | "everyone's solo songs," — trim Whisper leading silence to PCM voice onset. |
| L2823 (Sumire) | Audio-Sync (Onset) | Start 2:18:25.72 | Start 2:18:26.04 | +10f (+320ms) | "and the songs performed by each year group..." — trim Whisper leading silence to PCM voice onset. |
| L2837 (Kanon) | Audio-Sync (Onset) | Start 2:19:15.16 | Start 2:19:15.66 | +15f (+500ms) | "And with that, we actually have some announcements for " — trim Whisper leading silence to PCM voice onset. |
| L2858 (Kanon) | Audio-Sync (Onset) | Start 2:21:40.52 | Start 2:21:40.72 | +6f (+200ms) | "Ever since Season 1 of the TV anime, Kanon and the rest" — trim Whisper leading silence to PCM voice onset. |
| L2860 (Kanon) | Audio-Sync (Onset) | Start 2:21:51.16 | Start 2:21:51.40 | +7f (+240ms) | "Thinking back on it, both we and Liella!" — trim Whisper leading silence to PCM voice onset. |
| L2861 (Kanon) | Audio-Sync (Onset) | Start 2:21:54.82 | Start 2:21:55.18 | +11f (+360ms) | "have been able to make our dreams come true one by one," — trim Whisper leading silence to PCM voice onset. |
| L2865 (Kanon) | Audio-Sync (Onset) | Start 2:22:11.66 | Start 2:22:11.94 | +8f (+280ms) | "And even during this 7th Live tour," — trim Whisper leading silence to PCM voice onset. |
| L2871 (Kanon) | Audio-Sync (Onset) | Start 2:22:38.74 | Start 2:22:38.94 | +6f (+200ms) | "and give every single challenge everything we've got to" — trim Whisper leading silence to PCM voice onset. |
| L2873 (Kanon) | Audio-Sync (Onset) | Start 2:22:46.28 | Start 2:22:46.54 | +8f (+260ms) | "With that fresh resolve, we're launching this brand-new" — trim Whisper leading silence to PCM voice onset. |
| L2874 (Kanon) | Audio-Sync (Onset) | Start 2:22:52.44 | Start 2:22:52.74 | +9f (+300ms) | "It's all thanks to you! Thank you so much!" — trim Whisper leading silence to PCM voice onset. |
| L2876 (Kanon) | Audio-Sync (Onset) | Start 2:22:58.36 | Start 2:22:58.74 | +11f (+380ms) | "Now for the details you're all curious about—Margarete-" — trim Whisper leading silence to PCM voice onset. |
| L2884 (Margarete) | Audio-Sync (Onset) | Start 2:23:37.74 | Start 2:23:38.04 | +9f (+300ms) | "And third: on Saturday, September 5 and Sunday, Septemb" — trim Whisper leading silence to PCM voice onset. |
| L2888 (Kinako) | Audio-Sync (Onset) | Start 2:23:53.88 | Start 2:23:54.24 | +11f (+360ms) | "What are we gonna do there?" — trim Whisper leading silence to PCM voice onset. |
| L2889 (Margarete) | Audio-Sync (Onset) | Start 2:23:55.48 | Start 2:23:56.00 | +16f (+520ms) | "We're nervous about what we'll be doing too, but we can" — trim Whisper leading silence to PCM voice onset. |
| L2892 (Group) | Audio-Sync (Onset) | Start 2:24:03.20 | Start 2:24:03.60 | +12f (+400ms) | "Let's do our best! It'll be fun, you'll be fine!" — trim Whisper leading silence to PCM voice onset. |
| L2899 (Kanon) | Audio-Sync (Onset) | Start 2:24:34.16 | Start 2:24:34.42 | +8f (+260ms) | "Now, we'd each like to share our thoughts on today, so " — trim Whisper leading silence to PCM voice onset. |
| L2902 (Kanon) | Audio-Sync (Onset) | Start 2:24:51.12 | Start 2:24:51.64 | +16f (+520ms) | "Thank you! Is everyone ready?" — trim Whisper leading silence to PCM voice onset. |
| L2906 (Tomari) | Audio-Sync (Onset) | Start 2:25:02.34 | Start 2:25:02.80 | +14f (+460ms) | "Since this is the 7th Live finale, I'd like to talk abo" — trim Whisper leading silence to PCM voice onset. |
| L2914 (Tomari) | Audio-Sync (Onset) | Start 2:25:38.44 | Start 2:25:38.70 | +8f (+260ms) | "Thank you so much for everything, always." — trim Whisper leading silence to PCM voice onset. |
| L2916 (Tomari) | Audio-Sync (Onset) | Start 2:25:41.72 | Start 2:25:41.84 | +4f (+120ms) | "And to the 2nd-gen members—" — trim Whisper leading silence to PCM voice onset. |
| L2917 (Tomari) | Audio-Sync (Onset) | Start 2:25:45.88 | Start 2:25:46.40 | +16f (+520ms) | "the reason 3rd-gen was welcomed so warmly right from da" — trim Whisper leading silence to PCM voice onset. |
| L2922 (Tomari) | Audio-Sync (Onset) | Start 2:26:15.46 | Start 2:26:15.80 | +10f (+340ms) | "And then, my fellow 3rd-gen, Yuina..." — trim Whisper leading silence to PCM voice onset. |
| L2923 (Tomari) | Audio-Sync (Onset) | Start 2:26:17.62 | Start 2:26:17.80 | +5f (+180ms) | "Yuina spoke about me on Kanagawa Day 1 and it made me s" — trim Whisper leading silence to PCM voice onset. |
| L2924 (Tomari) | Audio-Sync (Onset) | Start 2:26:23.64 | Start 2:26:24.12 | +14f (+480ms) | "I ended up putting Yuina through so much loneliness and" — trim Whisper leading silence to PCM voice onset. |
| L2926 (Tomari) | Audio-Sync (Onset) | Start 2:26:33.06 | Start 2:26:33.16 | +3f (+100ms) | "when I came back, I made a promise to myself to stay by" — trim Whisper leading silence to PCM voice onset. |
| L2929 (Tomari) | Audio-Sync (Onset) | Start 2:26:48.36 | Start 2:26:48.46 | +3f (+100ms) | "I'll keep doing my best to bring even more smiles to Li" — trim Whisper leading silence to PCM voice onset. |
| L2949 (Natsumi) | Audio-Sync (Onset) | Start 2:28:26.34 | Start 2:28:26.48 | +4f (+140ms) | "People often tell us how brightly Liella! and school id" — trim Whisper leading silence to PCM voice onset. |
| L2950 (Natsumi) | Audio-Sync (Onset) | Start 2:28:35.30 | Start 2:28:35.56 | +8f (+260ms) | "but we could never shine just by standing up on stage b" — trim Whisper leading silence to PCM voice onset. |
| L2952 (Natsumi) | Audio-Sync (Onset) | Start 2:28:46.34 | Start 2:28:46.48 | +4f (+140ms) | "is because you come out to the venue like this and chee" — trim Whisper leading silence to PCM voice onset. |
| L2955 (Natsumi) | Audio-Sync (Onset) | Start 2:29:03.76 | Start 2:29:04.08 | +10f (+320ms) | "Earlier, we announced the launch of the "Liella! to Mus" — trim Whisper leading silence to PCM voice onset. |
| L2957 (Natsumi) | Audio-Sync (Onset) | Start 2:29:13.18 | Start 2:29:13.60 | +13f (+420ms) | "It's because you make us shine as school idols that we'" — trim Whisper leading silence to PCM voice onset. |
| L2958 (Natsumi) | Audio-Sync (Onset) | Start 2:29:20.96 | Start 2:29:21.24 | +8f (+280ms) | "This isn't a story we weave alone—when you and Liella! " — trim Whisper leading silence to PCM voice onset. |
| L2959 (Natsumi) | Audio-Sync (Onset) | Start 2:29:27.50 | Start 2:29:27.86 | +11f (+360ms) | "I believe this story can spread its wings and soar even" — trim Whisper leading silence to PCM voice onset. |
| L2961 (Natsumi) | Audio-Sync (Onset) | Start 2:29:37.14 | Start 2:29:37.50 | +11f (+360ms) | "May we stay connected with Liella! forever and ever." — trim Whisper leading silence to PCM voice onset. |
| L2969 (Shiki) | Audio-Sync (Onset) | Start 2:30:21.88 | Start 2:30:22.20 | +10f (+320ms) | "Connecting through song together with Liella! really is" — trim Whisper leading silence to PCM voice onset. |
| L2970 (Shiki) | Audio-Sync (Onset) | Start 2:30:28.76 | Start 2:30:29.06 | +9f (+300ms) | "so this felt like a live that truly hit the heart of wh" — trim Whisper leading silence to PCM voice onset. |
| L2972 (Shiki) | Audio-Sync (Onset) | Start 2:30:39.34 | Start 2:30:39.46 | +4f (+120ms) | "It's a bit of a shame that 7th Live is already ending, " — trim Whisper leading silence to PCM voice onset. |
| L2982 (Mei) | Audio-Sync (Onset) | Start 2:31:22.00 | Start 2:31:22.36 | +11f (+360ms) | "Whenever I've been hurting or going through a tough tim" — trim Whisper leading silence to PCM voice onset. |
| L2983 (Mei) | Audio-Sync (Onset) | Start 2:31:28.98 | Start 2:31:29.50 | +16f (+520ms) | "I was reminded all over again that it's always been Lie" — trim Whisper leading silence to PCM voice onset. |
| L2990 (Mei) | Audio-Sync (Onset) | Start 2:32:06.50 | Start 2:32:06.90 | +12f (+400ms) | "Liella! is where you belong!" — trim Whisper leading silence to PCM voice onset. |
| L3001 (Kinako) | Audio-Sync (Onset) | Start 2:33:09.96 | Start 2:33:10.36 | +12f (+400ms) | "it hit me: the song is great, but singing together with" — trim Whisper leading silence to PCM voice onset. |
| L3005 (Kinako) | Audio-Sync (Onset) | Start 2:33:34.94 | Start 2:33:35.26 | +10f (+320ms) | "and every single combination feels so wonderful and bri" — trim Whisper leading silence to PCM voice onset. |
| L3006 (Kinako) | Audio-Sync (Onset) | Start 2:33:44.04 | Start 2:33:44.32 | +8f (+280ms) | "It really made me want to keep carrying Liella!'s music" — trim Whisper leading silence to PCM voice onset. |
| L3009 (Kinako) | Audio-Sync (Onset) | Start 2:33:58.26 | Start 2:33:58.52 | +8f (+260ms) | "so I'd be so happy if you keep lending us your strength" — trim Whisper leading silence to PCM voice onset. |
| L3012 (Ren) | Audio-Sync (Onset) | Start 2:34:15.72 | Start 2:34:16.10 | +11f (+380ms) | "who's glad they came to Liella!'s live today?!" — trim Whisper leading silence to PCM voice onset. |
| L3016 (Ren) | Audio-Sync (Onset) | Start 2:34:43.24 | Start 2:34:43.72 | +14f (+480ms) | "Today is Sunday, so if you're feeling even a little glo" — trim Whisper leading silence to PCM voice onset. |
| L3017 (Ren) | Audio-Sync (Onset) | Start 2:34:47.22 | Start 2:34:47.76 | +16f (+540ms) | "I hope you can think, "Yesterday's Liella! live was so " — trim Whisper leading silence to PCM voice onset. |
| L3018 (Ren) | Audio-Sync (Onset) | Start 2:34:50.50 | Start 2:34:50.96 | +14f (+460ms) | "I'll listen to Liella! and do my best tomorrow too!"" — trim Whisper leading silence to PCM voice onset. |
| L3019 (Ren) | Audio-Sync (Onset) | Start 2:34:54.56 | Start 2:34:54.96 | +12f (+400ms) | "To be that kind of presence for you, all twenty-two of " — trim Whisper leading silence to PCM voice onset. |
| L3028 (Sumire) | Audio-Sync (Onset) | Start 2:35:46.86 | Start 2:35:47.12 | +8f (+260ms) | "So for a Sumire who's learned to love herself," — trim Whisper leading silence to PCM voice onset. |
| L3029 (Sumire) | Audio-Sync (Onset) | Start 2:35:51.78 | Start 2:35:52.22 | +13f (+440ms) | "I want to be a cast member who can gently have her back" — trim Whisper leading silence to PCM voice onset. |
| L3032 (Sumire) | Min Duration | End 2:36:04.45 | End 2:36:04.52 | +2f (+70ms) | "Thank you!" — enforce ≥500ms readability floor. |
| L3034 (Sumire) | Audio-Sync (Onset) | Start 2:36:10.36 | Start 2:36:10.60 | +7f (+240ms) | "so I want to use this voice of mine to support Sumire a" — trim Whisper leading silence to PCM voice onset. |
| L3035 (Sumire) | Audio-Sync (Onset) | Start 2:36:19.44 | Start 2:36:19.76 | +10f (+320ms) | "and keep working even harder!" — trim Whisper leading silence to PCM voice onset. |
| L3036 (Sumire) | Audio-Sync (Onset) | Start 2:36:24.02 | Start 2:36:24.24 | +7f (+220ms) | "Everyone's solo songs and year-group songs were truly w" — trim Whisper leading silence to PCM voice onset. |
| L3038 (Sumire) | Audio-Sync (Onset) | Start 2:36:36.38 | Start 2:36:36.74 | +11f (+360ms) | "7th Live was so much fun! Thank you so much!" — trim Whisper leading silence to PCM voice onset. |
| L3043 (Chisato) | Audio-Sync (Onset) | Start 2:36:57.72 | Start 2:36:58.00 | +8f (+280ms) | "For yourself—for coming to this live today and showing " — trim Whisper leading silence to PCM voice onset. |
| L3052 (Chisato) | Audio-Sync (Onset) | Start 2:37:38.60 | Start 2:37:38.88 | +8f (+280ms) | "and support you in even the smallest ways—this live rem" — trim Whisper leading silence to PCM voice onset. |
| L3058 (Chisato) | Audio-Sync (Onset) | Start 2:38:05.94 | Start 2:38:06.16 | +7f (+220ms) | "Please be careful on your way home—the live isn't over " — trim Whisper leading silence to PCM voice onset. |
| L3062 (Keke) | Audio-Sync (Onset) | Start 2:38:28.04 | Start 2:38:28.28 | +7f (+240ms) | "I wanted to talk just a little bit about "Fundamental" " — trim Whisper leading silence to PCM voice onset. |
| L3065 (Keke) | Audio-Sync (Onset) | Start 2:38:44.58 | Start 2:38:45.12 | +16f (+540ms) | "After three whole years, it brings everything together " — trim Whisper leading silence to PCM voice onset. |
| L3067 (Keke) | Audio-Sync (Onset) | Start 2:39:06.24 | Start 2:39:06.44 | +6f (+200ms) | "Being able to sing it on that gorgeous piano stage at 7" — trim Whisper leading silence to PCM voice onset. |
| L3072 (Keke) | Audio-Sync (Onset) | Start 2:39:49.50 | Start 2:39:49.94 | +13f (+440ms) | "as long as you all stay right by our side," — trim Whisper leading silence to PCM voice onset. |
| L3077 (Keke) | Audio-Sync (Onset) | Start 2:40:25.80 | Start 2:40:26.00 | +6f (+200ms) | "Going straight from "Fundamental" into "Sagashite! Futu" — trim Whisper leading silence to PCM voice onset. |
| L3080 (Keke) | Audio-Sync (Onset) | Start 2:40:46.72 | Start 2:40:47.22 | +15f (+500ms) | "so please keep cheering us on! Thank you!" — trim Whisper leading silence to PCM voice onset. |
| L3082 (Kanon) | Audio-Sync (Onset) | Start 2:40:56.30 | Start 2:40:56.42 | +4f (+120ms) | "Alright! Thank you all so much!" — trim Whisper leading silence to PCM voice onset. |
| L3083 (Kanon) | Audio-Sync (Onset) | Start 2:41:00.52 | Start 2:41:00.74 | +7f (+220ms) | "7th Live—we really made it all the way to our 7th!" — trim Whisper leading silence to PCM voice onset. |
| L3086 (Kanon) | Audio-Sync (Onset) | Start 2:41:14.66 | Start 2:41:15.02 | +11f (+360ms) | "Did you have a "Happy Now"?!" — trim Whisper leading silence to PCM voice onset. |
| L3089 (Kanon) | Audio-Sync (Onset) | Start 2:41:30.42 | Start 2:41:30.60 | +5f (+180ms) | "Keke-chan once said, "Is there really an end to giving " — trim Whisper leading silence to PCM voice onset. |
| L3092 (Kanon) | Audio-Sync (Onset) | Start 2:41:50.30 | Start 2:41:50.40 | +3f (+100ms) | "And here at the tour finale, getting to see so many smi" — trim Whisper leading silence to PCM voice onset. |
| L3094 (Kanon) | Audio-Sync (Onset) | Start 2:42:01.44 | Start 2:42:01.58 | +4f (+140ms) | "Did today become a wonderful memory for you too?" — trim Whisper leading silence to PCM voice onset. |
| L3107 (Kanon) | Audio-Sync (Onset) | Start 2:42:58.36 | Start 2:42:58.64 | +8f (+280ms) | "Everyone ready? Everyone on the stream, are you ready?!" — trim Whisper leading silence to PCM voice onset. |
| L3108 (Audience) | Audio-Sync (Onset) | Start 2:43:02.06 | Start 2:43:02.34 | +8f (+280ms) | "Yeah!!" — trim Whisper leading silence to PCM voice onset. |
| L3115 (Kanon) | Audio-Sync (Onset) | Start 2:48:33.24 | Start 2:48:33.60 | +11f (+360ms) | "It's the final song of 7th Live!" — trim Whisper leading silence to PCM voice onset. |
| L3116 (Kanon) | Audio-Sync (Onset) | Start 2:48:37.24 | Start 2:48:37.38 | +4f (+140ms) | "Everyone, sing along!" — trim Whisper leading silence to PCM voice onset. |
| L2821→L2822 (Sumire → Sumire) | Close Gap | End 2:18:22.24 (440ms gap) | End 2:18:22.68 (0ms) | +13f (+440ms) | "everyone's solo songs," → "the sheer power when all of us c" — close 440ms flashing gap. |
| L2833→L2834 (Kanon → Group) | Swap → Cut | Swap 2:19:06.44 | Swap 2:19:06.25 | -6f (-190ms) | "Sumire-chan!" → "Thank you!" — snap swap cleanly onto camera cut (2:19:06.25). |
| L2848→L2849 (Group → Sumire) | Close Gap | End 2:19:57.32 (200ms gap) | End 2:19:57.52 (0ms) | +6f (+200ms) | "Woohoo!" → "Galaxy!!" — close 200ms flashing gap. |
| L2854→L2855 (Kanon → Kanon) | Close Gap | End 2:21:26.64 (440ms gap) | End 2:21:27.08 (0ms) | +13f (+440ms) | "Yes, we've got lots of big news " → "First, the "Liella! to Musubu Pr" — close 440ms flashing gap. |
| L2874→L2875 (Kanon → Group) | Close Gap | End 2:22:54.50 (440ms gap) | End 2:22:54.94 (0ms) | +13f (+440ms) | "It's all thanks to you! Thank yo" → "Thank you!" — close 440ms flashing gap. |
| L2878→L2879 (Margarete → Margarete) | Close Gap | End 2:23:09.76 (400ms gap) | End 2:23:10.16 (0ms) | +12f (+400ms) | "A "Liella! to Musubu Project" mi" → "It'll feature four tracks across" — close 400ms flashing gap. |
| L2894→L2895 (Margarete → Margarete) | Swap → Cut | Swap 2:24:14.86 | Swap 2:24:14.60 | -8f (-260ms) | "will be shared on the Liella! li" → "so please be sure to tune in!" — snap swap cleanly onto camera cut (2:24:14.60). |
| L2908→L2909 (Tomari → Tomari) | Swap → Cut | Swap 2:25:13.76 | Swap 2:25:13.89 | +4f (+130ms) | "You guys really are incredible." → "I see you goofing around so much" — snap swap cleanly onto camera cut (2:25:13.89). |
| L2911→L2912 (Tomari → Tomari) | Swap → Cut | Swap 2:25:27.42 | Swap 2:25:27.54 | +4f (+120ms) | "Yet whenever I see you standing " → "We've been able to bring everyon" — snap swap cleanly onto camera cut (2:25:27.54). |
| L2912→L2913 (Tomari → Tomari) | Close Gap | End 2:25:34.28 (460ms gap) | End 2:25:34.74 (0ms) | +14f (+460ms) | "We've been able to bring everyon" → "I really want to work hard so we" — close 460ms flashing gap. |
| L2913→L2914 (Tomari → Tomari) | Close Gap | End 2:25:38.44 (260ms gap) | End 2:25:38.70 (0ms) | +8f (+260ms) | "I really want to work hard so we" → "Thank you so much for everything" — close 260ms flashing gap. |
| L2920→L2921 (Tomari → Tomari) | Swap → Cut | Swap 2:26:07.36 | Swap 2:26:07.54 | +5f (+180ms) | "Yuina and I were able to join as" → "Thank you so much, always, for s" — snap swap cleanly onto camera cut (2:26:07.54). |
| L2922→L2923 (Tomari → Tomari) | Close Gap | End 2:26:17.62 (180ms gap) | End 2:26:17.80 (0ms) | +5f (+180ms) | "And then, my fellow 3rd-gen, Yui" → "Yuina spoke about me on Kanagawa" — close 180ms flashing gap. |
| L2923→L2924 (Tomari → Tomari) | Close Gap | End 2:26:23.64 (480ms gap) | End 2:26:24.12 (0ms) | +14f (+480ms) | "Yuina spoke about me on Kanagawa" → "I ended up putting Yuina through" — close 480ms flashing gap. |
| L2924→L2925 (Tomari → Tomari) | Close Gap | End 2:26:29.78 (380ms gap) | End 2:26:30.16 (0ms) | +11f (+380ms) | "I ended up putting Yuina through" → "Um, well..." — close 380ms flashing gap. |
| L2951→L2952 (Natsumi → Natsumi) | Close Gap | End 2:28:46.34 (140ms gap) | End 2:28:46.48 (0ms) | +4f (+140ms) | "The reason we can shine as schoo" → "is because you come out to the v" — close 140ms flashing gap. |
| L2956→L2957 (Natsumi → Natsumi) | Close Gap | End 2:29:13.18 (420ms gap) | End 2:29:13.60 (0ms) | +13f (+420ms) | "and being able to share new anno" → "It's because you make us shine a" — close 420ms flashing gap. |
| L2973→L2974 (Shiki → Audience) | Close Gap | End 2:30:46.82 (260ms gap) | End 2:30:47.08 (0ms) | +8f (+260ms) | "Did you have fun today?" → "Yeah!!" — close 260ms flashing gap. |
| L2974→L2975 (Audience → Shiki) | Close Gap | End 2:30:48.34 (40ms gap) | End 2:30:48.38 (0ms) | +1f (+40ms) | "Yeah!!" → "Thank you!" — close 40ms flashing gap. |
| L2977→L2978 (Shiki → Shiki) | Close Gap | End 2:31:00.26 (460ms gap) | End 2:31:00.72 (0ms) | +14f (+460ms) | "since I think of Shiki-chan like" → "so I'll save that for the livest" — close 460ms flashing gap. |
| L2994→L2995 (Kinako → Kinako) | Close Gap | End 2:32:32.38 (380ms gap) | End 2:32:32.76 (0ms) | +11f (+380ms) | "In the second half of "Tekuteku " → "to sing a section with me, and r" — close 380ms flashing gap. |
| L3009→L3010 (Kinako → Kinako) | Close Gap | End 2:34:01.96 (460ms gap) | End 2:34:02.42 (0ms) | +14f (+460ms) | "so I'd be so happy if you keep l" → "I've been Nozomi Suzuhara, the v" — close 460ms flashing gap. |
| L3017→L3018 (Ren → Ren) | Close Gap | End 2:34:50.50 (460ms gap) | End 2:34:50.96 (0ms) | +14f (+460ms) | "I hope you can think, "Yesterday" → "I'll listen to Liella! and do my" — close 460ms flashing gap. |
| L3018→L3019 (Ren → Ren) | Gap → Cut | End 2:34:54.56 / Start 2:34:54.96 (400ms gap) | Swap 2:34:54.90 | +4f (+140ms) | "I'll listen to Liella! and do my" → "To be that kind of presence for " — snap swap cleanly onto camera cut (2:34:54.90). |
| L3021→L3022 (Ren → Ren) | Close Gap | End 2:35:11.02 (360ms gap) | End 2:35:11.38 (0ms) | +11f (+360ms) | "Thank you all so much for today!" → "I've been Nagisa Aoyama, the voi" — close 360ms flashing gap. |
| L3025→L3026 (Sumire → Sumire) | Close Gap | End 2:35:34.02 (380ms gap) | End 2:35:34.40 (0ms) | +11f (+380ms) | "I want to talk about my solo son" → "Sumire has grown into someone wh" — close 380ms flashing gap. |
| L3028→L3029 (Sumire → Sumire) | Close Gap | End 2:35:51.78 (440ms gap) | End 2:35:52.22 (0ms) | +13f (+440ms) | "So for a Sumire who's learned to" → "I want to be a cast member who c" — close 440ms flashing gap. |
| L3030→L3031 (Sumire → Group) | Close Gap | End 2:36:00.60 (480ms gap) | End 2:36:01.08 (0ms) | +14f (+480ms) | "I mean, I never in my life imagi" → "Whoa, that surprised us! It was " — close 480ms flashing gap. |
| L3043→L3044 (Chisato → Chisato) | Close Gap | End 2:37:03.66 (360ms gap) | End 2:37:04.02 (0ms) | +11f (+360ms) | "For yourself—for coming to this " → "and cheering your heart out righ" — close 360ms flashing gap. |
| L3051→L3052 (Chisato → Chisato) | Close Gap | End 2:37:38.60 (280ms gap) | End 2:37:38.88 (0ms) | +8f (+280ms) | "and we want to make you smile ev" → "and support you in even the smal" — close 280ms flashing gap. |
| L3057→L3058 (Chisato → Chisato) | Close Gap | End 2:38:05.94 (220ms gap) | End 2:38:06.16 (0ms) | +7f (+220ms) | "Thank you! That alone is more th" → "Please be careful on your way ho" — close 220ms flashing gap. |
| L3080→L3081 (Keke → Keke) | Close Gap | End 2:40:49.38 (260ms gap) | End 2:40:49.64 (0ms) | +8f (+260ms) | "so please keep cheering us on! T" → "I've been Liyuu, the voice of Ke" — close 260ms flashing gap. |
| L3083→L3084 (Kanon → Kanon) | Close Gap | End 2:41:03.88 (80ms gap) | End 2:41:03.96 (0ms) | +2f (+80ms) | "7th Live—we really made it all t" → "It's truly all thanks to you. Le" — close 80ms flashing gap. |
| L3099→L3100 (Kanon → Kanon) | Close Gap | End 2:42:29.86 (440ms gap) | End 2:42:30.30 (0ms) | +13f (+440ms) | "Right! I'm sure everyone else ha" → "So please tune in to the livestr" — close 440ms flashing gap. |
| L3109→L3110 (Kanon → Audience) | Close Gap | End 2:43:06.48 (440ms gap) | End 2:43:06.92 (0ms) | +13f (+440ms) | "Everyone here in the venue, are " → "Yeah!!" — close 440ms flashing gap. |
| L3111→L3112 (Kanon → Group) | Close Gap | End 2:43:11.84 (300ms gap) | End 2:43:12.14 (0ms) | +9f (+300ms) | "Everyone in Liella!, are you all" → "Yeah!!" — close 300ms flashing gap. |
| L3113→L3114 (Kanon → Kanon) | Close Gap | End 2:43:16.12 (400ms gap) | End 2:43:16.52 (0ms) | +12f (+400ms) | "Then let's go into our final spu" → ""UNIVERSE!!"" — close 400ms flashing gap. |
| L3138→L3139 (Group → Group) | Swap → Cut | Swap 2:53:10.12 | Swap 2:53:10.40 | +8f (+280ms) | "See you! Thank you!" → "See you! Thank you so much!" — snap swap cleanly onto camera cut (2:53:10.40). |
| L3244→L3245 (Kanon → Group) | Gap → Cut | End 2:58:55.90 / Start 2:58:56.32 (420ms gap) | Swap 2:58:56.11 | +0f (+0ms) | "We have been..." → "Liella!!" — snap swap cleanly onto camera cut (2:58:56.11). |
| L2817 (Group) | Start → Cut (Late) | Start 2:17:58.88 | Start 2:17:58.72 | -5f (-160ms) | "Thank you! I'm so happy! Thank you!" — align standalone start with camera cut (2:17:58.72). |
| L2819 (Group) | End → Cut (Bleed) | End 2:18:11.60 | End 2:18:11.43 | -5f (-170ms) | "Thank you so much!" — trim post-cut bleed (2:18:11.43). |
| L2841 (Sumire) | End → Cut (Bleed) | End 2:19:35.48 | End 2:19:35.25 | -7f (-230ms) | "Hey, everyone went quiet! Let me tell you all about " — trim post-cut bleed (2:19:35.25). |
| L2850 (Sumire) | Start → Cut (Late) | Start 2:20:00.92 | Start 2:20:00.88 | -1f (-40ms) | "More details will be announced at a later date, so s" — align standalone start with camera cut (2:20:00.88). |
| L2866 (Kanon) | Start → Cut (Pop-in) | Start 2:22:15.84 | Start 2:22:16.04 | +6f (+200ms) | "there were so many first-time attendees too, right?" — align standalone start with camera cut (2:22:16.04). |
| L2879 (Margarete) | End → Cut (Early) | End 2:23:14.10 | End 2:23:14.34 | +7f (+240ms) | "It'll feature four tracks across five different edit" — extend to cut (2:23:14.34). |
| L2881 (Margarete) | Start → Cut (Pop-in) | Start 2:23:20.22 | Start 2:23:20.38 | +5f (+160ms) | "And second: Fan Disc Vol. 2 has been officially anno" — align standalone start with camera cut (2:23:20.38). |
| L2895 (Margarete) | End → Cut (Bleed) | End 2:24:17.00 | End 2:24:16.83 | -5f (-170ms) | "so please be sure to tune in!" — trim post-cut bleed (2:24:16.83). |
| L2899 (Kanon) | Start → Cut (Pop-in) | Start 2:24:34.42 | Start 2:24:34.58 | +5f (+160ms) | "Now, we'd each like to share our thoughts on today, " — align standalone start with camera cut (2:24:34.58). |
| L2905 (Tomari) | End → Cut (Bleed) | End 2:25:00.90 | End 2:25:00.84 | -2f (-60ms) | "Thank you all so much!" — trim post-cut bleed (2:25:00.84). |
| L2909 (Tomari) | End → Cut (Bleed) | End 2:25:17.56 | End 2:25:17.53 | -1f (-30ms) | "I see you goofing around so much backstage and durin" — trim post-cut bleed (2:25:17.53). |
| L2928 (Tomari) | End → Cut (Early) | End 2:26:47.56 | End 2:26:47.85 | +9f (+290ms) | "Thank you, always." — extend to cut (2:26:47.85). |
| L2930 (Tomari) | End → Cut (Early) | End 2:26:57.12 | End 2:26:57.19 | +2f (+70ms) | "so please keep supporting us! Thank you so much!" — extend to cut (2:26:57.19). |
| L2931 (Margarete) | Start → Cut (Pop-in) | Start 2:27:02.22 | Start 2:27:02.36 | +4f (+140ms) | "Alright!" — align standalone start with camera cut (2:27:02.36). |
| L2950 (Natsumi) | Start → Cut (Late) | Start 2:28:35.56 | Start 2:28:35.39 | -5f (-170ms) | "but we could never shine just by standing up on stag" — align standalone start with camera cut (2:28:35.39). |
| L2954 (Natsumi) | End → Cut (Early) | End 2:28:59.70 | End 2:28:59.75 | +1f (+50ms) | "Thank you all so much for always supporting us!" — extend to cut (2:28:59.75). |
| L2965 (Shiki) | Start → Cut (Pop-in) | Start 2:29:57.76 | Start 2:29:57.87 | +3f (+110ms) | "Thank you all so much for joining us today." — align standalone start with camera cut (2:29:57.87). |
| L2966 (Shiki) | Start → Cut (Pop-in) | Start 2:30:05.32 | Start 2:30:05.48 | +5f (+160ms) | "With every single show on this tour, more and more o" — align standalone start with camera cut (2:30:05.48). |
| L2980 (Shiki) | Start → Cut (Late) | Start 2:31:11.50 | Start 2:31:11.48 | -1f (-20ms) | "I've been Wakana Ookuma, the voice of Shiki Wakana." — align standalone start with camera cut (2:31:11.48). |
| L2990 (Mei) | Start → Cut (Late) | Start 2:32:06.90 | Start 2:32:06.73 | -5f (-170ms) | "Liella! is where you belong!" — align standalone start with camera cut (2:32:06.73). |
| L2997 (Kinako) | Start → Cut (Pop-in) | Start 2:32:45.10 | Start 2:32:45.21 | +3f (+110ms) | ""Fighting Call" really blew me away—it became a memo" — align standalone start with camera cut (2:32:45.21). |
| L3024 (Sumire) | Start → Cut (Pop-in) | Start 2:35:20.28 | Start 2:35:20.36 | +2f (+80ms) | "Thank you so much for the most Galaxy memories today" — align standalone start with camera cut (2:35:20.36). |
| L3041 (Chisato) | Start → Cut (Pop-in) | Start 2:36:50.24 | Start 2:36:50.38 | +4f (+140ms) | "Thank you! I know you're lighting up the venue for u" — align standalone start with camera cut (2:36:50.38). |
| L3042 (Chisato) | Start → Cut (Late) | Start 2:36:56.34 | Start 2:36:56.19 | -4f (-150ms) | "Thank you!" — align standalone start with camera cut (2:36:56.19). |
| L3045 (Chisato) | End → Cut (Early) | End 2:37:11.56 | End 2:37:11.57 | +0f (+10ms) | "and for everyone around you, give yourselves a huge " — extend to cut (2:37:11.57). |
| L3082 (Kanon) | End → Cut (Bleed) | End 2:40:59.36 | End 2:40:59.27 | -3f (-90ms) | "Alright! Thank you all so much!" — trim post-cut bleed (2:40:59.27). |
| L3090 (Kanon) | End → Cut (Early) | End 2:41:43.74 | End 2:41:43.78 | +1f (+40ms) | "And not just with Keke-chan, but step by step with a" — extend to cut (2:41:43.78). |
| L3111 (Kanon) | Start → Cut (Pop-in) | Start 2:43:09.12 | Start 2:43:09.26 | +4f (+140ms) | "Everyone in Liella!, are you all ready?!" — align standalone start with camera cut (2:43:09.26). |
| L3113 (Kanon) | Start → Cut (Late) | Start 2:43:14.64 | Start 2:43:14.63 | 0f (-10ms) | "Then let's go into our final spurt!" — align standalone start with camera cut (2:43:14.63). |
| L3116 (Kanon) | Start → Cut (Pop-in) | Start 2:48:37.38 | Start 2:48:37.42 | +1f (+40ms) | "Everyone, sing along!" — align standalone start with camera cut (2:48:37.42). |
| L3116 (Kanon) | End → Cut (Bleed) | End 2:48:39.38 | End 2:48:39.19 | -6f (-190ms) | "Everyone, sing along!" — trim post-cut bleed (2:48:39.19). |
| L3120 (Sumire) | Start → Cut (Pop-in) | Start 2:52:07.62 | Start 2:52:07.77 | +4f (+150ms) | "Naomi Payton as Sumire Heanna," — align standalone start with camera cut (2:52:07.77). |
| L3121 (Keke) | Start → Cut (Late) | Start 2:52:11.28 | Start 2:52:11.17 | -3f (-110ms) | "Liyuu as Keke Tang," — align standalone start with camera cut (2:52:11.17). |
| L3122 (Kanon) | Start → Cut (Late) | Start 2:52:14.74 | Start 2:52:14.71 | -1f (-30ms) | "Sayuri Date as Kanon Shibuya," — align standalone start with camera cut (2:52:14.71). |
| L3123 (Chisato) | Start → Cut (Pop-in) | Start 2:52:17.70 | Start 2:52:17.84 | +4f (+140ms) | "Nako Misaki as Chisato Arashi," — align standalone start with camera cut (2:52:17.84). |
| L3125 (Mei) | Start → Cut (Pop-in) | Start 2:52:24.14 | Start 2:52:24.18 | +1f (+40ms) | "Akane Yabushima as Mei Yoneme," — align standalone start with camera cut (2:52:24.18). |
| L3126 (Natsumi) | Start → Cut (Late) | Start 2:52:27.76 | Start 2:52:27.62 | -4f (-140ms) | "Aya Emori as Natsumi Onitsuka," — align standalone start with camera cut (2:52:27.62). |
| L3129 (Group) | Start → Cut (Pop-in) | Start 2:52:36.90 | Start 2:52:37.03 | +4f (+130ms) | "Liella!!" — align standalone start with camera cut (2:52:37.03). |
| L3129 (Group) | End → Cut (Bleed) | End 2:52:37.94 | End 2:52:37.73 | -6f (-210ms) | "Liella!!" — trim post-cut bleed (2:52:37.73). |
| L3132 (Kanon) | Start → Cut (Late) | Start 2:52:49.70 | Start 2:52:49.58 | -4f (-120ms) | "Thank you to everyone in the back too!" — align standalone start with camera cut (2:52:49.58). |
| L3134 (Kanon) | End → Cut (Early) | End 2:52:57.24 | End 2:52:57.28 | +1f (+40ms) | "We can hear you! Thank you!" — extend to cut (2:52:57.28). |
| L3136 (Kanon) | End → Cut (Early) | End 2:53:03.22 | End 2:53:03.52 | +9f (+300ms) | "Ready, set—" — extend to cut (2:53:03.52). |
| L3241 (Kanon) | Start → Cut (Pop-in) | Start 2:58:38.48 | Start 2:58:38.49 | +0f (+10ms) | "Once again, thanks to all of you, we were able to ru" — align standalone start with camera cut (2:58:38.49). |
