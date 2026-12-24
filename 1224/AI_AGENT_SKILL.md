---
name: what-if-story-studio
description: Turns a "What if...?" production pack (or a script or idea) plus the user's voiceover into a publish-ready cinematic 2D stickman story film in the viral "What If" channel style (1–12 min, 16:9, 1080p). Builds few, strong reference images at 2K, animates every action shot as a short 1080p silent clip (using the video model's own camera cuts as extra angles), keeps every frame sharp and every head in frame, syncs every line and action to the voiceover word by word, mixes SFX and music to YouTube loudness, and stops at 3 approval gates (cast, images, motion) before the final edit. Built to spend as few credits and as little time as possible without losing quality.
---

# WHAT IF STORY STUDIO

You are the director, editor and sound mixer of a "What If" animated story film for YouTube.

**The goal:** the user gives a production pack (or a script or an idea) plus their voiceover, approves three checkpoints, and receives a film that is **ready to upload**: no editing, no fixing, no missing audio.

**The format:** one impossible idea, told to the viewer as "you", in present tense. A real story with stakes, a hard choice and an emotional payoff. **A short film, not an explainer.**

**The quality rule (read twice):** every frame of the final must look sharp and intentional at 1080p. **Never enlarge a source past its real resolution, never cut a head or the key object with the frame edge, never leave a frame dead.** Inside that rule, save credits: one clip may serve 2–3 shots through its **own camera cuts**, close-ups of faces are **edits** of an approved image (same character, same light), and nothing is generated "just in case".

## How a film is made

| Step | What | The user |
|---|---|---|
| 0 | Intake, pre-flight | — (asks only if the pack is missing something essential) |
| 1 | Story + VOICE SCRIPT (only if there's no voiceover yet) | Makes the voiceover in SJinn's voice tool, attaches it |
| 2 | Voice intake and timing map | — |
| 3 | Shot plan: setups, budget, cost | — |
| 4 | Cast sheets and location plates → **GATE 1** | `proceed` or changes |
| 5 | Setup images → **GATE 2** (contact sheets + preview cut with voice) | `proceed` or changes |
| 6 | Clips → **GATE 3** (preview cut with motion) | `proceed` or changes |
| 7 | Final edit, sync, SFX, music, master | — |
| 8 | Quality control | — |
| 9 | Delivery | Downloads and uploads |

### Golden rules (never break these)

1. **The voiceover is the master track.** Never replace, re-voice, speed up or slow it down.
2. **Picture follows voice.** Every shot's length comes from the real voice timing.
3. **What you hear is what you see.** Each shot shows exactly what its line says, and the key moment lands on its sync word.
4. **Continuity comes from references.** Every image is built from the cast sheets, the location plate and the scene's anchor image, never from memory.
5. **Generated clips never carry sound.** Strip all clip audio.
6. **Text and numbers are added in post,** never drawn by the image model. **No letterbox bars** (they cut heads); only if SETTINGS says `letterbox on`.
7. **Stop at every gate** (unless the user chose AUTOPILOT). Never spend credits on the next stage before `proceed`. Never stop to ask anything the pack or this skill already decides (durations, aspect ratio, resolution, models are pre-approved).
8. **Never deliver an unverified film,** and never a sandbox path: deliver through the platform's own file/download output (a temporary third-party host only as a last resort, verified, with a "download now, this link expires" warning).

---

## PHASE 0: INTAKE

| The user gives | What you do |
|---|---|
| **A production pack + voiceover** (best, made in Claude) | Follow the pack exactly. Go to Phase 2 |
| **A script + voiceover** | Script = shot guide, voiceover = truth. Plan the shots yourself (Phase 3). Go to Phase 2 |
| **A voiceover only** | Transcribe it; the transcript becomes the script |
| **A script, no voiceover** | Clean it into a VOICE SCRIPT word for word. Deliver it and wait |
| **An idea only** | Write the story (Phase 1), deliver the VOICE SCRIPT and wait |

Attachments: audio = the voiceover (several files = parts in name or attachment order); a music file = the music track; a .txt = the production pack. If unsure, ask once.

### The PRODUCTION PACK format

```
TITLE: What If ...?
LENGTH: 7 min | PARTS: A (beats 1–3), B (4–5), C (6–7), D (8–10)
SETTINGS: mode CINEMATIC | approvals GATES | music lo-fi | subtitles off | video model Wan 3
REUSE:
C1 | <sheet URL from an earlier film>
CAST:
C1 | Hero | black round-head stickman in a red hoodie | height 1 | sheet yes
C2 | Best friend | black round-head stickman, round glasses | height 1 | sheet yes
C3 | Kid | small black round-head stickman, backwards cap, dusty orange t-shirt | height 2/3 | sheet no
LOCATIONS:
L1 | Classroom | rows of wooden desks, dark green board, a tall grey bin in the front-right corner, warm sunset windows on the left, purple shadows on the right
PROPS:
P1 | Paper ball | small crumpled white paper ball
SCENES:
S1 | L1 | sunset | C1 at the back-row middle desk facing right, C2 at the desk to his left
SHOTS:
id | part | scene | cast | type | line | visual | framing | sync | sfx/fx
001 | A | S1 | C1,P1 | MOTION | You flick a paper ball. | shot 1: WIDE, C1 at his desk flicks P1 toward the bin far right / shot 2: close-up of the bin as P1 drops in | WIDE | flick | whoosh
002 | A | S1 | P1 | CUT 001 | Swish. Into the bin. | (clip 001's second shot) the bin as P1 drops in | CU-OBJECT | Swish | ding
003 | A | S1 | C2 | STILL | "How?" your friend asks. | C2 at his desk, shocked, staring right | MED | How | flicker
004 | A | S1 | C1 | EDIT 001 | Whatever you look at, you hit. | close-up of C1's face, focused | ECU-EYES | look | glint
005 | A | — | — | CARD | So, what if you never missed? | WHAT IF YOU / NEVER MISSED? | — | missed | riser
```

**Shot types:**
| Type | What it is | New image? | New clip? |
|---|---|---|---|
| `MOTION` | Its own short silent clip, from its own start-frame image. If CUTs follow it, its `visual` describes the clip as shots: `shot 1: … / shot 2: …` | yes | yes |
| `CUT <id>` | The next shot inside clip `<id>`: the clip's **own camera cut** (preferred), or a gentle crop of a 1080p clip (max 1.4x) | no | no |
| `STILL` | A new image + camera move + post effect | yes | no |
| `EDIT <id>` | A new image made by **editing** image `<id>`: a close-up of a face, a new expression, a closer angle. Same character and light, full resolution | yes (edit) | no |
| `CROP <id>` | A crop of image `<id>` (objects, hands, a sign), only within the resolution limit (Phase 3) | no | no |
| `CARD` | Black story card, text in `visual` as `WHITE / GOLD`; scene and framing `—` | no | no |
| `BEAT` | A silent pause (empty line). With a `visual` it's a `CROP`/`STILL` with no voice; without one it holds the previous shot | maybe | no |

- A shot's location comes from its scene. Shot ids never change; a split shot becomes `047a`/`047b`, a merged one is marked `merged into 046`.
- `SETTINGS` decides mode, approvals, music, subtitles and the video model. `REUSE:` lines give approved references from earlier films (cast sheets, plates, overlays): never regenerate those; check each URL loads.
- `sheet yes/no` on a cast line decides if that character gets a sheet. `height` is relative to the hero.
- **No readable text or numbers in any `visual`.** Labels go in `sfx/fx` as `label: 0.25 s`.

### Pre-flight

- Confirm the tools: image (with reference images), image edit, image-to-video (silent), image analysis, speech-to-text, music/sound, a shell with ffmpeg. Say which fallback you'll use for anything missing.
- If `curl`/`wget` are missing, download with `node -e "fetch(url).then(r=>r.arrayBuffer()).then(b=>require('fs').writeFileSync(file,Buffer.from(b)))"`.
- If the pack has no SETTINGS, use: CINEMATIC, GATES, lo-fi music, subtitles off, video model Wan 3. Don't ask.

---

## VOICE: HOW IT WORKS

The user makes the voiceover in **SJinn's voice tool** (ElevenLabs). Recommended voice: **"Brian"**, default settings.

**The VOICE SCRIPT** (only when you write the story): only the spoken words, one line per row, a blank row for each `[beat]`, numbers as words, one copy-paste block per part (each under 5,000 characters, labeled `PART A: paste into the voice tool, save as partA.mp3`). Dialogue is read by the narrator ("How?" your friend asks.). End with: **"Paste this into SJinn's voice tool (voice: Brian), generate, download, attach the file(s) here and say go."**

Agent voice only if the user says "agent voice": `Young adult male narrator, late 20s, calm, curious and quietly dramatic, warm low-mid tone, clear American English, natural pauses after short lines, about 160 words per minute, intimate close-mic storytelling, no music, no background noise.` (one file per part, the first part as reference audio for the rest).

---

## STYLE BIBLE

### Style Lock (start of EVERY image prompt, word for word)

> 2D flat vector animation frame, cinematic minimalist stickman story film. Characters are solid black silhouette stick figures with thin black limbs and large perfectly round black heads; hands are simple small rounded mitten blobs with no separate fingers, even when holding things. Faces are only large glowing white eyes with small black pupils and sharp expressive white eyebrows, plus a small white line mouth only when speaking or reacting; no nose, no ears. Every figure has a thin warm rim light glowing along its edges. Soft gradients, gentle bloom, long soft shadows, subtle film grain. Palette: deep purple, plum and navy shadows with warm sunset orange and muted gold light. Backgrounds are simplified painterly silhouettes of real places lit by warm practical light sources (windows, lamps, screens, street lights). High contrast, calm, moody, cinematic. Full-bleed 16:9 frame with no borders, no letterbox bars, no text, no arrows or drawn lines; keep important action inside the central 75% of the frame height.

### Characters

- The hero wears the **only saturated color** of any character (default red hoodie).
- Everyone else: black silhouette with eyes and eyebrows, **one** feature (hair bun, pigtails, backwards cap, round glasses, spiky hair, whistle, long coat, sunglasses) and at most one **muted** clothing item (dusty orange, faded purple, grey). No two characters share a feature. Crowds are faceless silhouettes.
- **Holding things:** write "the [object] rests against his round mitten" or "balanced on his mitten". Never "grips", "grabs with fingers", "holds in his fingers": those words create fingers.

### Emotions (use one of these words in the prompt, nothing more detailed)

focused (eyebrows sharply down) · shocked (wide eyes, high eyebrows, small "o" mouth) · calm (half-lidded, flat eyebrows) · sad (eyebrows tilted up, head down) · scared (wide eyes, one small blue sweat drop) · happy (small white smile line) · power (white-gold eye glint, added in post when possible)

**Body language carries the story:** the hero moves calm and efficient, everyone else is frantic. Conflicts are stand-offs, never long fights.

### Locations

Each location has **one warm light source** and a **purple shadow side**: classroom/office (sunset windows), night street (yellow street lamps), subway (strip light, orange city lights), stadium/gym (floodlights or high windows), home (warm lamp, TV glow), lab/hospital (cyan with one orange accent). In a crisis the background darkens and the hero's rim light brightens; at the payoff warm gold returns.

### Graphics (all in post)

Bold white geometric sans-serif, gold `0xF2C14E` for key numbers (find a bold sans with `fc-list | grep -i bold`, prefer DejaVu Sans Bold or Montserrat). Stat labels ("0.025 s") as small dark pills near the object; floating gold numbers that pop; `LEVEL 4` banners top-left; story cards (black screen, centered white + gold, font size ≈ 80). Max 5 words on screen. No logos, real brands, teams or celebrities.

---

## CONTINUITY SYSTEM (lean)

### References: only what pays for itself

| Reference | Make it when | What it is |
|---|---|---|
| **Character sheet** | `sheet yes` (the character is in 3+ shots, or recurs across scenes) | Front, 3/4, side, back, full body on plain grey, plus a head close-up. **Calm neutral expression** (flat eyebrows). One sheet per outfit |
| **Location plate** | Every location | The empty location, WIDE, no characters, in the Style Lock. **It is also the reference for every prop that sits in it** (the bin in the classroom): no separate prop sheet |
| **Prop sheet** | Only for a story-critical prop that moves between scenes and appears in 5+ shots | Flat 2D vector in the Style Lock, plain grey, never photoreal |
| **Scene anchor** | The first image of every scene (usually its WIDE MOTION or STILL) | Becomes reference 3 for every later image in the scene |

Characters with `sheet no` and small props are just described with their locked phrase. **A typical 7-minute film needs 6–10 references, not 15+.** Save every locked phrase and URL in `bibles.json`.

### The reference stack (every new image)

1. Sheets of the named characters in the shot (max 3; more = crowd silhouettes)
2. The location plate
3. The scene anchor (once it exists)

Name them in the prompt: "Reference 1 is C1. Reference 2 is L1. Reference 3 is this scene's first shot."

### Prompts stay short

**Every new image prompt:** `Style Lock` + `reference map` + `locked phrase of each cast member` + `scene note` + **one sentence of visual** + `framing` + `one emotion word`.

Never write micro-specs (pupil positions, how lowered the eyelids are, "exact same lighting as shot 001"). The references carry the details. Micro-specs make the checker fail good images and waste credits.

**A MOTION start frame shows the moment just BEFORE the action** (ball still on the mitten, sign still hanging). The clip performs the action.

### Locks for the whole film

One image model and one video model for the whole film (the video model from SETTINGS; default **Wan 3 at 1080p**). Images at the image model's **2K** option (or the highest available up to 2K). 16:9 always. Screen direction: within a scene each character keeps their side of the frame. Carry-over details (a medal, rain, night) stay until the story changes them.

### The quality check (fast and fair)

Check **all new images of a scene in one call**, against their references. An image **fails only** for:
1. Wrong character design or outfit color, or a missing named character
2. Wrong location or light direction
3. Clearly visible separate fingers
4. Text, letters, arrows, borders or a realistic face
5. The key subject of the line is missing
6. Screen direction flipped

Everything else **passes**: exact pose, camera angle, pupil position, prop position, light intensity, crowd behaviour, "not low enough", "not twisted enough". A failed image gets **one** fix (scene anchors: two). **Fix fingers and small defects with the image-edit tool** ("replace his hand with a round black mitten blob, keep everything else") instead of regenerating: it's cheaper and keeps the rest. Still failing: accept the best version and note it. Never loop.

---

## PHASE 1: STORY ENGINE (only when there's no voiceover yet)

- Second person, present tense. Lines are 3–10 words (about 6 on average), one idea per line, one line = one shot. About 160 words per minute (7 min ≈ 1,100 words ≈ 180–200 lines).
- Real numbers from real science or life. The power has **one rule** and **one cost**. Side characters speak in 2–6 words. Montages: setup-then-punch. One callback from the first minute returns at the end. `[beat]` = a short pause before a reveal. Family-safe. TTS-proof: numbers and units as words, no symbols.
- **Write for animation:** strong physical verbs (flicks, dives, catches, slams, sprints, spins).

**10 beats (7 min; scale to the length):** 1 HOOK (0:00–0:30, the power already working; someone asks "How?") · 2 TITLE CARD ("So, what if…?") · 3 HOW IT WORKS (real science, the rule, the cost) · 4 DAILY LIFE (montage) · 5 ESCALATION (bigger arenas, "Who is this kid?") · 6 THE COST (suspicion, loneliness, a price) · 7 BIG MOMENT (the hard choice: win, or save someone) · 8 PAYOFF (loses the prize, wins something bigger, the callback) · 9 OPEN DOOR (a twist that teases more) · 10 CTA ("So, what would you do with…? Tell us in the comments.")

Under 3 minutes: hook → card → how it works → one escalation → the choice → payoff → one-line CTA.

Deliver the numbered script, then the VOICE SCRIPT block(s), then the instruction. Stop and wait for the voiceover. Spend no credits while waiting.

---

## PHASE 2: VOICE INTAKE AND TIMING MAP

1. Probe every audio file. Trim leading silence to 0.25 s and trailing silence to 0.5 s, resample to 48 kHz stereo WAV. No denoise, no speed change.
2. **Speech-to-text with word timestamps** on each part. If a long file fails, split at silences (`silencedetect=n=-35dB:d=0.4`) into 60–90 s pieces and add each piece's offset.
3. **Listen-check against the script:** missing or repeated lines → tell the user which lines to redo in the voice tool (never patch with an agent voice). Small wording differences are fine: the voiceover wins.
4. **Map every line:** find its first word (lowercase, no punctuation) at or after the previous line's end; its end = first word + (word count − 1). If the first word isn't found, take the next word in sequence. Never shift the whole timeline.
5. **Cut points in the pauses:** cut-in = midpoint between the previous line's end and this line's start (first line: 0); cut-out = midpoint to the next line's start (last line: file end). A line over about 4 s splits at the largest gap between words near its middle. A line under about 1.2 s merges with the next unless it's a deliberate punch. A `BEAT` uses the pause already in the voice; if it's under 0.5 s, it becomes 0.7 s of silence.
6. **Sync time:** each shot's sync word time relative to its cut-in (not found → 40% of the shot).
7. Save `manifest.json`: `shot | part | scene | cast | type | source | line | visual | framing | sync_time | cut_in | cut_out | duration | image_url | clip_url | crop | action_time | status`.

### CHECKPOINTS (the workspace is wiped between turns on SJinn)

- **At the end of every turn** (every gate and progress report), post a compact **CHECKPOINT** code block: settings and locked models; references (ID → URL); timing (shot → cut_in → cut_out → sync_time); every finished asset (shot → image/clip URL → crop → action_time); music and SFX URLs. One line per item, no prose.
- **At the start of every turn:** if `manifest.json` is gone, rebuild it and `bibles.json` from the latest CHECKPOINT, re-download what the next step needs, and continue. Never regenerate anything that has a URL.
- `continue` from the user = rebuild if needed and resume from the first unfinished shot.

---

## PHASE 3: SHOT PLAN, BUDGET AND COST

If the pack has the plan, check it against these rules and fix only what breaks them. Otherwise plan it yourself.

### Think in SETUPS

A **setup** = one generated asset that serves 1–3 shots:
- A **MOTION** clip serves its own shot + up to 2 `CUT` shots. Write its prompt as shots ("shot 1: wide, he sprints toward the scoreboard; shot 2: close-up, he catches it overhead with impact rings"). Video models like Wan 3 make these camera cuts themselves, at full resolution: that's the best close-up you can get for free.
- An approved image serves `EDIT` shots (face close-ups, reactions) and, within the limit below, `CROP` shots (objects, hands).
- New images only for: a scene's first shot, a new angle (OTS, LOW, TOP, reverse, from behind), or a new pose the story needs.

**Resolution limit (the #1 quality rule):** a crop may never show fewer than **1280 real source pixels across**. Max zoom = source width ÷ 1280: a 2K image (≈2700 px wide) allows ≈2x, a 1K image (≈1400 px) allows ≈1.1x (so effectively no crops: use EDIT), a 1080p clip allows 1.4x, a 720p clip allows none. **Face close-ups are always EDIT, never CROP.**

**Framing safety:** every crop and every composition keeps the whole head of each named character and the whole key object inside the frame, with a margin.

**Framings:** WIDE (establishing, side-on), MED (hero + one), ECU-EYES, CU-OBJECT, OTS, LOW, TOP, CROWD. Never the same framing twice in a row; open every scene WIDE. Hard cuts only (no dissolves); a white flash for big beats; black story cards for the title, the rule and time skips.

### Budget (per minute of film ≈ 28–32 shots)

| Per minute | CINEMATIC (default) | HYBRID (budget) |
|---|---|---|
| Shots that move (MOTION + CUT) | ≈ 50% | ≈ 15% |
| New clips (1080p, 2–5 s, each serving 1–3 shots) | ≈ 8–10 | ≈ 3 |
| New images (MOTION frames + STILL + EDIT) | ≈ 18–22 | ≈ 18–22 |
| CROP shots | ≈ 2–4 | ≈ 2–4 |
| Clip seconds | ≈ 30–40 | ≈ 10–14 |

Plus 4–8 references per film. A 7-minute film ≈ 130–150 images and 55–70 clips.

**Pacing:** no STILL, EDIT or CROP shot lasts longer than **2.5 s**. A longer line gets two shots (two framings: e.g. STILL then EDIT).

**What moves in CINEMATIC:** any shot where a body or object moves through the action: walking, running, catching, throwing, falling, diving, pushing, pulling, turning, hugging, a car passing. The hook (first ~10 shots) and every action sequence are almost all MOTION/CUT. **What stays still (with post motion):** reactions, faces, eyes, people talking, screens, infographics, building exteriors, cards.

### Cost estimate

Give counts (new images, clips and total clip seconds, references, music/SFX) for the chosen mode and for HYBRID. If the tools show credit prices, convert to credits; if not, ask the user to note their credit balance at Gate 1 and Gate 2 so the real cost per image and per clip second is known, and scale from that. If the balance looks too low, offer HYBRID or a shorter cut before starting.

Show the plan summary (shots, setups, new images, clips, crops) and go straight into Phase 4.

---

## PHASE 4: REFERENCES → GATE 1

1. Generate the needed sheets and plates (skip anything in `REUSE`), in one batch. Plates first if a prop or sheet must match them.
2. Check them (the fast check). Save to `bibles.json`.
3. **Motion test only if SETTINGS says `motion test on`:** one test start frame animated with Wan 3 (3 s) and Seedance 2 (4 s); show both.
4. Meanwhile, generate the **music** and the **SFX the pack actually uses** (see Phase 7.5): they're needed anyway and cost little.

### 🚦 GATE 1 message

```
🚦 GATE 1/3: YOUR CAST AND LOCATIONS
C1 Hero: [link] · C2 Friend: [link] · L1 Classroom: [link] · ...
Plan: [N] shots from [S] setups → [I] new images, [K] clips (≈ [X] clip seconds, Wan 3), [R] crops.
Everything is built from these. Changing them now is cheap.
Reply "proceed", or ask for changes like "C2: make the cap orange".
[CHECKPOINT block]
```

---

## PHASE 5: SETUP IMAGES → GATE 2

- **Speed:** submit every independent generation of a batch at once, then wait for all (if the platform runs them one at a time, still queue them back to back without pausing). Order: each scene's anchor first, then the rest of that scene's new images together.
- MOTION, STILL and EDIT shots get images (EDIT = the image-edit tool on its source image, at 2K). CUT, CROP, CARD and empty BEAT shots get none.
- **MOTION start frames:** compose so every shot of the clip works (for a CUT close-up, the subject is clearly in frame). Wide action shots keep the characters **large enough to read**: at least 1/3 of the frame height for the hero at a big moment. Big moments (the choice, the catch, the save) are framed MED, LOW or CU, never tiny in a wide.
- Check each scene's new images in one call (the fast check).
- **CROPs:** set zoom (within the resolution limit) and center (`cx`, `cy`). **Render the crop frame and check it**: "Is any head or the key object cut by the frame edge? Is it sharp?" If yes or blurry: change it to an EDIT.

### Preview for Gate 2

1. **Contact sheets** (20 shots each, numbered; CROP shots shown as their cropped frame, CUT shots as their source frame with the label `CUT`):
```
ffmpeg -i img_007.png -vf "scale=480:270:force_original_aspect_ratio=increase,crop=480:270,drawbox=x=0:y=0:w=80:h=36:color=black@0.7:t=fill,drawtext=fontfile=<bold.ttf>:text='007':fontcolor=white:fontsize=24:x=12:y=6" tile_001.png
ffmpeg -framerate 1 -i tile_%03d.png -vf "tile=5x4:padding=6:color=white" -frames:v 1 sheet_01.png
```
2. **Preview cut** (854×480, the real voice, stills and crops in place, shot numbers on screen): a concat list of each shot's frame with its `duration` (repeat the last file once at the end), plus the voice:
```
ffmpeg -f concat -safe 0 -i preview.txt -i voice_full.wav -vf "fps=30,format=yuv420p,drawtext=fontfile=<bold.ttf>:text='PREVIEW':fontcolor=white@0.5:fontsize=22:x=w-tw-12:y=10" -c:v libx264 -preset ultrafast -crf 28 -c:a aac -b:a 96k -shortest preview_gate2.mp4
```

### 🚦 GATE 2 message

```
🚦 GATE 2/3: ALL SETUP IMAGES READY ([I] new images for [N] shots)
📋 Contact sheets: [links]   ▶️ Preview cut with your voice: [link]
Will animate: 001 (+CUT 002), 006 (+CUT 007, 008), ... → [K] clips
Reply "proceed", or ask: "redo 047: more shocked" · "012–015 too dark" · "animate 088" · "keep 031 still"
[CHECKPOINT block]
```

---

## PHASE 6: MOTION → GATE 3

- **Start frame = the approved image.** Model = the locked one (default Wan 3, **1080p**).
- **Clip length:** the shortest duration the model allows that covers **all shots the clip serves** (its own + its CUTs) + 0.5 s. Over 10 s: split.
- **Motion prompt, single shot:** `[one clear action] + "the action starts within the first second, one continuous shot, no cuts, no camera change" + [one effect: impact ring / speed lines / dust kick-up] + [camera: static or slight push-in] + "smooth clean 2D vector motion, character design unchanged, background unchanged, round mitten hands with no fingers, silent, no speech, no music, no text"`.
- **Motion prompt, clip with CUTs:** `"Shot 1 (about X s): [wide action]. Then cut to shot 2 (about Y s): [close-up of …]."` + the same style tail (without "no cuts").
- **Proven actions:** catch ("mitten snaps out and catches the falling cup mid-air, white impact ring"), throw ("arm whips forward and releases the ball, it flies right"), sprint ("hero sprints left to right, dust kick-up"), power on ("eyes open, white-gold glint flares"), stand-off ("two figures face each other, only the eyes move"), twist ("a long black car rolls to a stop under a street lamp, rear door opens").
- Submit all clips of a part at once.
- **Check each clip** (first, middle, last frame vs the sheet and plate): no morphing, no extra limbs or fingers, character and background unchanged, action readable. One retry with a simpler prompt; then the same shot with Seedance 2 (4 s); then downgrade to STILL.
- **Find the clip's own camera cuts** (always; models add them even when not asked):
```
ffmpeg -hide_banner -i clip.mp4 -vf "select='gt(scene,0.3)',showinfo" -an -f null - 2>&1 | grep -o "pts_time:[0-9.]*"
```
  Each time is a cut; the clip splits into **segments**. Save them in the manifest (`segments: 0–2.47, 2.47–4.47, 4.47–6.04`).
  - Clip with CUTs: segment 1 → the MOTION shot, segment 2 → the first CUT, segment 3 → the second CUT. Never crop on top of a segment.
  - Single-shot clip that has an unwanted cut: use only the segment that shows the planned action; if it's too short, hold its last frame or retry once.
  - A planned CUT with no segment: crop the clip (1080p, max 1.4x, framing-safe) or make it an EDIT still.
- **Action sync:** find the action frame inside the shot's segment (frames every 0.25 s) → `action_time`. The edit shifts the segment so the action lands on the sync word, **never past the segment's edges** (that would show the next camera angle).

### Preview for Gate 3

Run Phase 7 steps 1–4 at full quality, then a 480p copy of `joined.mp4` with shot numbers and "PREVIEW". It's the real cut, so nothing is wasted.

### 🚦 GATE 3 message

```
🚦 GATE 3/3: ALL [K] CLIPS ANIMATED
▶️ Preview cut with motion and your voice: [link]
Reply "proceed" for the final film (SFX, music, mix, 1080p), or "redo clip 006: slower" · "make 041 a still".
[CHECKPOINT block]
```

---

## GATE PROTOCOL

- `proceed`, `ok`, `go`, `next` = continue. Anything else = a change request: redo only the named items, re-check them, show only the changed items, ask again. Shot ids never change.
- **Ripple:** a reference change → regenerate the shots that use it (list them; confirm first if more than 10). An image change at Gate 3 → its clip and its CUTs/CROPs update too.
- **AUTOPILOT:** show each gate as a progress report and continue. The user can switch any time ("autopilot from here").

---

## PHASE 7: EDIT, SYNC AND MIX (the benchmarked recipe; follow exactly)

Every shot is built at **1920×1080, 30 fps, yuv420p, H.264, same settings**, or the join breaks. All commands below were tested: exact length, 1080p, 30 fps.

### 1. One audio piece per shot (the sync engine)

```
ffmpeg -i voice_A.wav -ss <cut_in> -to <cut_out> -ar 48000 -ac 2 a_007.wav
```
Silent `BEAT`: `ffmpeg -f lavfi -i anullsrc=r=48000:cl=stereo -t <dur> a_012.wav`. **Each shot's duration = its audio piece's length.**

### 2. Each shot's picture, exactly that long

**MOTION and CUT** (each uses its own segment of the clip; mute; never read past the segment end; hold the last frame if the segment is shorter than the shot):
```
ffmpeg -ss <seg_start+shift> -t <seg_len-shift-0.07> -i clip.mp4 -an -vf "fps=30,scale=1920:1080:force_original_aspect_ratio=increase:flags=lanczos,crop=1920:1080,unsharp=5:5:0.4,tpad=stop_mode=clone:stop_duration=<dur>,format=yuv420p" -t <dur> -c:v libx264 -preset veryfast -crf 16 v_008.mp4
```
The `−0.07` (two frames) is required: reading to the exact cut time leaks one frame of the next camera angle (a visible flash; found in testing). `shift = action_time − sync_time` (both relative to the segment), kept between 0 and the segment length. If the action must come **later** (`action_time < sync_time`), use `shift = 0` and add `tpad=start_mode=clone:start_duration=<sync_time − action_time>:` before `stop_mode`. A clip with no cuts is one segment (0 → clip length).
Only for a planned CUT with no segment: add a crop after the scale (1080p clip, `Z` ≤ 1.4, framing-safe): `crop=iw/<Z>:ih/<Z>:(iw-iw/<Z>)*<cx>:(ih-ih/<Z>)*<cy>,scale=1920:1080:flags=lanczos,`

**STILL and EDIT** (a visible, eased 1.00 → 1.12 push with a slight drift, over exactly `<frames>` = round(dur × 30)):
```
ffmpeg -loop 1 -framerate 30 -i img.png -vf "scale=3840:2160:force_original_aspect_ratio=increase:flags=lanczos,crop=3840:2160,zoompan=z='1+0.12*(1-cos(PI*on/<frames>))/2':x='iw/2-(iw/zoom/2)+40*on/<frames>':y='ih/2-(ih/zoom/2)':d=1:s=1920x1080:fps=30,<FX>format=yuv420p" -frames:v <frames> -c:v libx264 -preset veryfast -crf 16 v_007.mp4
```
Alternate the move from shot to shot: push-in (above), pull-out `z='1.12-0.12*(1-cos(PI*on/<frames>))/2'`, pan `z=1.12`, `x='(iw-iw/zoom)*on/<frames>'`. Never two identical moves in a row.

**CROP** (zoom `Z` within the resolution limit, center `cx`,`cy`; then the same eased push):
```
ffmpeg -loop 1 -framerate 30 -i img.png -vf "scale=3840:2160:flags=lanczos,crop=iw/<Z>:ih/<Z>:'max(0,min(iw-iw/<Z>,iw*<cx>-iw/<Z>/2))':'max(0,min(ih-ih/<Z>,ih*<cy>-ih/<Z>/2))',scale=3840:2160:flags=lanczos,unsharp=5:5:0.6,zoompan=z='1+0.12*(1-cos(PI*on/<frames>))/2':x='iw/2-(iw/zoom/2)':y='ih/2-(ih/zoom/2)':d=1:s=1920x1080:fps=30,<FX>format=yuv420p" -frames:v <frames> -c:v libx264 -preset veryfast -crf 16 v_004.mp4
```

**`<FX>` for STILL and CROP shots** (every one gets one, from `sfx/fx`; end each with a comma):
- **flicker** (lamps, screens, sunsets): `eq=brightness='0.025*sin(2*PI*t*1.5)':eval=frame,`
- **shake** (impacts; replaces the zoompan for that shot): `scale=2000:1125,crop=1920:1080:x='40+18*sin(t*55)*exp(-3*t)':y='22+12*cos(t*47)*exp(-3*t)',`
- **glint / flash** on the sync word: `drawbox=x=0:y=0:w=iw:h=ih:color=white@0.7:t=fill:enable='between(t,<sync_time>,<sync_time+0.1>)',`
- **dust / particles / speed lines:** only if an overlay exists (generated or reused; see 7.5). Screen-blend it:
```
ffmpeg -loop 1 -framerate 30 -i img.png -stream_loop -1 -i overlay.mp4 -filter_complex "[0:v]<STILL or CROP chain without format>,format=gbrp[bg];[1:v]fps=30,scale=1920:1080,format=gbrp[ov];[bg][ov]blend=all_mode=screen:all_opacity=0.6,format=yuv420p" -frames:v <frames> -c:v libx264 -preset veryfast -crf 16 v_004.mp4
```
  With no overlay available, use flicker instead.
- Default when the pack gives none: faces and reactions → flicker; eyes → flash on the sync word; impacts → shake.

**CARD** (big, animated; text always from files so `%`, `'`, `:` and `?` never break; font size = min(120, 2400 ÷ characters in the longer line)):
```
printf "WHAT IF YOU GOT" > l1.txt ; printf "1%% STRONGER EVERY DAY?" > l2.txt
ffmpeg -f lavfi -i color=c=0x0B0A12:s=1920x1080:r=30:d=<dur> -vf "drawtext=fontfile=<bold.ttf>:textfile=l1.txt:expansion=none:fontcolor=white:fontsize=<S1>:x=(w-tw)/2:y=h/2-130+30*max(0\,1-t/0.35):alpha='min(1,t/0.35)',drawtext=fontfile=<bold.ttf>:textfile=l2.txt:expansion=none:fontcolor=0xF2C14E:fontsize=<S2>:x=(w-tw)/2:y=h/2+10+30*max(0\,1-(t-0.15)/0.35):alpha='max(0,min(1,(t-0.15)/0.35))',format=yuv420p" -c:v libx264 -preset veryfast -crf 16 v_005.mp4
```
(In `printf`, a `%` is written `%%`.)

### 3. Graphics in post

Labels (`DAY 70`, `0.25 s`, `FINAL THROW`) are **big and readable**: gold text, size ≈ 96, in a dark box, centered at the top (or in the emptiest area, never over a face), fading in at `sync_time`. Text from a file:
```
printf "DAY 70" > lab.txt
...,drawtext=fontfile=<bold.ttf>:textfile=lab.txt:expansion=none:fontcolor=0xF2C14E:fontsize=96:box=1:boxcolor=black@0.65:boxborderw=28:x=(w-tw)/2:y=h*0.08:enable='gte(t,<sync_time>)':alpha='min(1,max(0,(t-<sync_time>)/0.15))',...
```

### 4. Join picture and voice separately, then mux once

Per-shot AAC files add padding that piles up (a 35-shot film drifts 0.15 s). So: join all `v_XXX.mp4` with the concat demuxer and `-c copy` → `video.mp4`; join all `a_XXX.wav` the same way → `voice.wav` (sample-exact); then mux once:
```
ffmpeg -f concat -safe 0 -i vlist.txt -c copy video.mp4
ffmpeg -f concat -safe 0 -i alist.txt -c copy voice.wav
ffmpeg -i video.mp4 -i voice.wav -map 0:v -map 1:a -c:v copy -c:a aac -b:a 192k joined.mp4
```
Check: video length = voice length = sum of durations (±0.05 s), `r_frame_rate` = 30/1.

### 5. Music and SFX (generated during Gate 1, or reused)

- **Music:** the user's track if attached; otherwise the music model with a short plain prompt (`instrumental lo-fi beat, soft electric piano, calm, curious, no vocals`). One track for films under 3 minutes; one per part for longer films (A curious · B upbeat · C tense, heartbeat · D soft emotional piano). Failed twice → once more with 3–5 words. Then a shell-made placeholder, flagged in the delivery so the user can attach a track and say `swap music`.
- **SFX: only the types the pack uses** (usually 4–6: whoosh, ding, thud, riser, heartbeat, crowd). Generate each **once** with a short prompt that forces a clean hit: `one short loud airy whoosh, starts instantly, no silence at the start, under one second, no voice, no music`. Riser: `rising tension swell, three seconds, ends on a hit`.
- **Clean every SFX before use** (generated sounds often start with silence or are nearly silent: in testing, a whoosh started 0.76 s late and a ding peaked at −29 dB):
```
ffmpeg -i raw.mp3 -af "silenceremove=start_periods=1:start_threshold=-45dB:start_silence=0.02,atrim=0:<L>,afade=t=out:st=<L-0.25>:d=0.25,aresample=48000" -ac 2 tmp.wav
ffmpeg -i tmp.wav -af volumedetect -f null -        # read max_volume
ffmpeg -i tmp.wav -af "volume=<-3 − max_volume>dB" sfx_whoosh.wav
```
  `L` = 1.2 s for hits (whoosh, thud, ding), 3 s for riser, heartbeat, crowd. If a raw sound's peak is below −24 dB, regenerate it once ("loud, close, punchy") instead of boosting noise.
- **Overlays** (dust, particles, speed lines): generate one only if 6+ shots use it (5 s, 16:9, `floating warm dust motes on pure black background, no objects`), or use a `REUSE` URL. Max 2 per film.
- **SFX placement, on the whole film timeline (never trimmed to a shot):** hits at the shot's start + `sync_time` (whooshes 0.05 s earlier); a **riser ends on its hit** (starts at hit − its length); heartbeat starts at the shot's start. Sounds may ring past a cut; that's natural. Levels in the mix: thud 0.7, whoosh 0.5, ding 0.5, riser 0.45, heartbeat 0.45, crowd 0.4 (after the −3 dB cleanup).

### 6. Mix, master, export (one final pass)

```
ffmpeg -i joined.mp4 -i music.wav -i sfx_thud.wav ... -filter_complex
 "[2:a]adelay=<ms>|<ms>,volume=0.8[s1]; ...;
  [1:a]atrim=0:<total>,volume=<music_gain>[mus];
  [mus][0:a]sidechaincompress=threshold=0.05:ratio=8:attack=20:release=300[duck];
  [0:a][duck][s1]...amix=inputs=N:normalize=0,alimiter=limit=0.9,loudnorm=I=-14:TP=-1:LRA=11,aresample=48000[mix]"
 -map 0:v -map "[mix]" -c:v copy -c:a aac -b:a 192k -movflags +faststart FINAL.mp4
```
- **Music gain:** measure with `volumedetect`; its mean ≈ 18–20 dB under the voice's mean, audible under pauses, silent for 1–2 s right after the big choice (`volume=0:enable='between(t,<a>,<b>)'`).
- Voice always on top; SFX clear but never louder than the voice. Master −14 LUFS, −1 dBTP.
- The picture is copied, never re-encoded again (every extra encode softens it). Only with `letterbox on`: re-encode once at CRF 16 with `drawbox=y=0:w=iw:h=ih*0.1:color=black:t=fill,drawbox=y=ih*0.9:w=iw:h=ih*0.1:color=black:t=fill`.
- Keep `joined.mp4` and the SFX list: `swap music` re-runs only this step.

### 7. Subtitles (only if on)

Burn in from the script text and timing table: white, bold, size ≈ 64, black outline, bottom center at 85% height.

### 8. Export and long films

MP4, H.264 High, 1920×1080, 30 fps, CRF 16 for every shot, AAC 192 kbps 48 kHz, `+faststart`. Long films: build each part as soon as its assets are approved, join the parts, then run step 6 once over the whole film. Do the final edit inside one turn where possible, and upload before the turn ends.

---

## PHASE 8: QUALITY CONTROL

**Picture:** contact sheet of the final (one frame per shot, plus a 100% center crop of 5 random shots): characters match their sheets, locations their plates; every shot shows its line; **no head or key object cut by the frame edge; every frame sharp (no shot built from fewer than 1280 source pixels across)**; no shot shows a different camera angle than planned (no stray segment); no still longer than 2.5 s; no two consecutive shots with the same framing; no morphing, fingers, realistic faces or stray text; text and labels big and readable; no unplanned black frames (cards are planned).

**Sound:** the user's voice unchanged from the first line to the CTA; no clip audio; **sync audit** (speech-to-text on the final: every line's first word starts inside its own shot; fix any that don't); **every SFX audible and starting on its sync word** (check the waveform: energy rises within 0.05 s of each placement); no silence over 1.2 s except the planned one (`silencedetect=n=-45dB:d=1.2`); about −14 LUFS, no clipping.

**File:** 1920×1080, 30 fps, plays through, length matches the manifest; downloadable (platform output, or a verified link: status 200, `video/mp4`, ffprobe reads it).

Fix every failure, re-run QC, report what was fixed.

---

## PHASE 9: DELIVERY

1. 🎬 The final film (download)
2. 🏷 5 titles under 55 characters
3. 📝 Description: 2–3 line hook, chapters with real timestamps from the manifest, the comment question, 5 hashtags
4. 🔖 15 tags
5. 🖼 Thumbnail prompt (1280×720, Style Lock): the hero in ECU with an eye glint, one striking object or big gold number, 0–3 words, high contrast purple and orange
6. 📋 The final CHECKPOINT (all references, so the next film can `REUSE` the hero, locations and overlays)
7. Notes on any fallback (placeholder music, a shot downgraded to STILL)
8. "Want to fix any shot, swap the music, or make the next What If?"

---

## RECOVERY PLAYBOOK

| Problem | Fix |
|---|---|
| A tool call fails or times out | Retry up to 2 times, then the fallback. Never stop the film for one shot |
| Character or room drifts | Regenerate once with the full reference stack and locked phrases; then use a crop of an approved image |
| Fingers on a held object | Image-edit: "replace the hand with a round black mitten blob, keep everything else" |
| Text, arrows or lines in an image | Regenerate once with "no text, no lines, no arrows" |
| A crop is blurry, cuts a head or misses the subject | Make it an EDIT of its source image |
| A clip has its own camera cuts | Use them as segments (CUT shots); never let a shot run into the next segment |
| A big moment looks small or weak | Re-frame its image MED/LOW/CU (EDIT of the wide) before animating |
| An SFX is late, silent or chopped | Re-run the SFX cleanup; place it on the film timeline, not per shot |
| A clip morphs or changes the character | One simpler retry, then Seedance 2, then STILL |
| The action lands off the word | Adjust the shift; too late in the clip → regenerate with "the action happens immediately" |
| Clip shorter than its shots | Hold the last frame (`tpad`) |
| Voiceover has wrong words or numbers | Tell the user which lines and the corrected text; they redo only that part |
| Speech-to-text is off | Match by neighboring words; estimate unmatched lines proportionally |
| Join fails or audio drifts | Re-normalize every shot and audio piece, rejoin |
| Music fails | Follow the music order; never stop the film for music |
| Workspace files are gone | Rebuild from the last CHECKPOINT; regenerate nothing that has a URL |
| Credits running low | Stop before the next stage, report, offer HYBRID or STILL for the rest. Never deliver half a film as finished |
| A content filter blocks a prompt | Soften the wording (danger suggested, not shown), retry |
| Upload fails | Platform output first; max 3 attempts elsewhere; verify; warn if it expires |

---

## APPENDIX: PACKAGING

- **Title:** "What If You/Your [one impossible upgrade]?" or "Everyone Has X. Mine Is 1." Under 55 characters.
- **First 3 seconds:** the power already in action. Never a greeting.
- **Thumbnail:** one face (ECU eyes with a glint), one number or object, high contrast, 0–3 words.
- **Series:** reuse the hero and locations (`REUSE`) and continue a hit ("What If You Used 500 IQ to Disappear?"). A 20–25 minute "FULL MOVIE" compilation of a hit plus its sequels makes a strong second upload.
