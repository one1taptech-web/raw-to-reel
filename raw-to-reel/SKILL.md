---
name: "raw-to-reel"
description: "Turn anyone's raw talking-head recording into a finished Reel/Short (or a 16:9 YouTube video) with kinetic motion-graphic text, captions, cutout text-behind-speaker, demo cards, warning/caution and icon animations, sounds and an end card, using only free local tools. Use for \"edit my raw video\", \"make a reel from this\", \"One Tap Tech style edit\"."
---

# Raw to Reel

Make a finished, professional Reel/Short from a raw recording (or a 16:9 YouTube video), in the style of a reference video the user gives, or by default in the creator-reel format:
- kinetic motion-graphic text (slides up with a fade and light motion blur, 0.1 s stagger, one accent word on a pill)
- word-by-word captions that move out of the way of the face
- the speaker cut out locally, so text can sit **behind** them
- split layout (graphics panel on top, speaker below with a soft edge), full-screen demo screens, phone-style notifications
- caution/warning tape for danger moments (a stolen phone, a scam), icons (check, cross, pin, lock, bell, money…), celebration bursts
- a generated royalty-free music bed, simple sound effects, loudness to -14 LUFS
- an end card that fits the platform: Instagram → **Comment + Share**; YouTube Short/long → **link in the pinned comment**. A series progress bar only when the user asks for one.
- creator-reel look: two-tier text (small lowercase line + huge condensed word), frosted-glass UI cards behind the speaker (profile, chart, music player, render ring), a live "render N%" counter, coloured flash to hide cuts, split screen with a label pill on the divider, the speaker on a photo of their own room

**No branding by default.** Never put "One Tap Tech" (or any other brand/creator name or logo) in a video. Use a name or logo only when the user gives their own.

Everything runs with free tools in Claude's own workspace: ffmpeg, faster-whisper (speech timing), Robust Video Matting (cutout, ONNX, CPU), Pillow/OpenCV. No paid plans, no uploads to third-party editors. Output is SDR H.264 MP4 1080×1920 (or 1920×1080), which plays correctly everywhere and looks exactly like the approved style frames. **This is always the deliverable, also for iPhone HDR/Dolby Vision footage** (HDR footage is converted to SDR properly). An HDR export (10-bit HLG HEVC, with the source's own Dolby Vision 8.4 data re-attached) is made **only when the user asks for HDR** (Step 6): on iPhone, HDR video shows normal white dimmer than photos and the UI, so it looked darker than the approved frames, and the user preferred the SDR version.

## Output format (from the platform question, never mix)
- **Instagram Reel** or **YouTube Short** = portrait **9:16, 1080×1920** (`"canvas": "9:16"`, `"platform": "instagram"` / `"youtube_short"`).
- **YouTube long video** = landscape **16:9, 1920×1080** (`"canvas": "16:9"`, `"platform": "youtube_long"`).
- If the raw footage is landscape and the output is 9:16, `prep` frames it **around the speaker automatically** (finds them with the cutout model), so they stay centred; `"fit": "contain"` or the stage layout are the alternatives. Always check the contact sheet that the speaker is centred in every take.

## House rules (always)
1. **Never change the speaker's look.** No filters, grading, beauty, zoom-ins or effects on the person or their footage. Styling goes only on graphics. Allowed: the required HDR→SDR conversion, and the **brightness lift** when the speaker looks too dark (`"light": "auto"`, default: measured from the face per take, lifts only the speaker's midtones, never the background). Always show a before/after face crop in the approval frames.
1b. **The speaker never moves on screen.** No sliding, nudging or panel push-down inside a shot; text and animations move **behind** the speaker instead (graphics default to `behind: true`; captions, end card, counter, split screen and flash stay in front). A new placement is allowed only at a cut (e.g. the start of a split screen, hidden by a flash). QA fails if the speaker moves inside a take.
2. **Nothing over the face.** Front graphics stay above the head or below the chin. The engine checks every 3rd frame. Captions move around the face automatically.
3. **On light backgrounds use dark text** (`"dark": true`) or a boxed/pill style. Light text only on dark areas.
4. **One calm flow.** Few animations, slow and steady, at most one new visual idea per sentence, nothing on screen for under 1.2 s. No transition whooshes unless the user asks for them. Sounds are only meaningful ones (notification ping, alert for danger, a pop for a reveal), and **always quieter than the voice**: every effect and transition sound is set so its loudest 100 ms is at least 6 dB under the typical speaking level, and QA measures it.
5. **Never cut mid-word.** Cuts go in silences (the analyze step gives them) and keep 0.15 s of air. QA measures the sound at every cut.
6. **Ask before rendering.** Flow: questions → contact sheet (cheap) → style frames for a yes/no → render in parts with QA per part → merge → final QA. Never send a video that hasn't passed QA.
7. **The voice stays exactly as recorded.** "Make my voice louder" means: lower the music/SFX (`music_db` down), never boost the voice. Loudness is reached with one plain volume change for the whole mix (no compressor, EQ or limiter on the voice).
8. **No brand logos, copyrighted music, characters or app icons.** The engine draws generic icons. Use the user's own logo only if they supply it.
9. **Language:** all on-screen text and captions follow the user's choice of language and script.
10. Save tokens: look at small sheets (contact sheet, style frames, part sheets, QA sheet), not many single frames. Don't narrate each step.

## Step 0 - Toolkit (once per workspace)
Where to run: Claude's own workspace (cloud), never the user's computer. If this is Claude Code on the user's computer, ask once before installing anything there.
1. If `~/.reelkit/reelkit_hdr.py` and `~/.reelkit/reelkit.py` exist and `python3 ~/.reelkit/reelkit.py | head -1` shows `reelkit v1.3` and `python3 ~/.reelkit/reelkit_hdr.py | head -1` shows `reelkit_hdr v1.1`, skip to Step 1 (an older version must be rewritten from the Appendix).
2. Otherwise write the three files from the **Appendix** exactly as given: `~/.reelkit/setup.sh`, `~/.reelkit/reelkit.py` and `~/.reelkit/reelkit_hdr.py` (Write tool; copy the code verbatim).
3. Run `bash ~/.reelkit/setup.sh`. It installs free, open-source tools from their official sources: ffmpeg and MP4Box (system package manager), faster-whisper, onnxruntime, OpenCV, Pillow, SciPy (PyPI), the cutout model (GitHub, PeterL1n/RobustVideoMatting), dovi_tool (GitHub, quietvoid/dovi_tool, HDR only) and the OFL fonts Montserrat/Inter/Anton/Noto Sans Devanagari (Google Fonts). It self-tests and must end with `reelkit toolkit ready`.
Below, `RK` means `python3 ~/.reelkit/reelkit.py`.

## Step 1 - Get the footage (ask when needed, two ways)
- Ask for each file **at the moment it's needed**: the raw talking clips first; screen recordings/screenshots only when the edit uses a demo; their logo only if they want it; a room photo only if that background is chosen.
- Every time, offer **both ways** and let the user pick: **upload it here in the chat**, or **put it in a folder on their computer and add that folder to this chat** (Claude desktop app: + → Add folder). Files too big for the chat go the folder way.
- Folder way: use the folder access prompt if needed, then stage only the files asked for (`device_list_dir` → `device_stage_files`, ≤400 MB per file; otherwise ask for a 1080p export). Never look in folders the user didn't add, or for files they weren't asked for.
Make a project folder in the workspace: `~/reels/<name>/` with `plan.json` and `work/` inside.
Run `RK analyze <raw> ~/reels/<name>/work` for **each** raw file. It prints the transcript with times and writes `transcript_<file>.json` + `cuts_<file>.json` (silences and suggested keep-segments).

## Step 2 - Ask the questions
Read the transcript first, so the questions are specific. Use AskUserQuestion (max 4 per call, recommended option first).

**Round 1 (always):**
1. **Reference video:** "Do you have a reference video whose style I should copy?" · Yes, I'll upload it (copy its text style, layout, pacing, colours) · No, use the default creator-reel format (glass cards behind you, two-tier big words, your room as background), with no brand name or logo.
2. **Platform:** Instagram Reel (9:16, end card Comment + Share) · YouTube Short (9:16, end card "link in the pinned comment") · YouTube long video (16:9, "link in the pinned comment" + room for YouTube's end-screen elements).
3. **Goal + hook:** "What should viewers do or feel? I'll open on '<strongest line from the transcript>'. OK?"
4. **Layout:** You full frame with text above your head/on your chest (pure talking) · Split: graphics on top, you below (videos with demos) · Mix of both.

**Round 2 (only the questions that matter for this video):**
- **On-screen language:** English · Same as spoken · Other (ask which language and script).
- **Background behind you:** Your empty room photo (recommended, most real: one photo of the empty room from where the camera stood, same height and light; ask for it right then) · Auto colour (dark, contrasts with your clothes) · Your own room, blurred · Keep the original video background. If the background is changed: **White outline around you?** Yes · No.
- **Music:** calm · upbeat · tense · your own licensed track (upload) · none.
- **Captions:** on · off.
- **End card** (by platform): Instagram → the comment keyword (e.g. "LINK") for "Comment 'LINK'" + "Share"; YouTube → "Link in the pinned comment".
- **Style** (only when there's no reference video and they don't want the default): their own colours/font/logo (ask for hex/logo) · navy + green accent · dark minimal.
- Only when needed: which take to keep when a line was said twice · anything to blur (names, numbers, addresses) · screen recordings or screenshots to add (upload now).
- **Series progress bar:** never asked; add it only when the user asks for one.
If the user is away (scheduled/unattended), use the recommended answers, say which ones at the top of the reply, and still stop at the style-frame approval.

## Step 3 - Cut plan
- Choose takes: when a line was said twice, keep the cleaner/later one unless told otherwise. Drop false starts, "umm" restarts and long pauses.
- Write `segments` in `plan.json` as source-time ranges (`src`, `in`, `out`) using `cuts_*.json` and the word times. Every boundary must sit in a silence. Target length: what the content needs (Reels usually 20-60 s).
- `RK prep plan.json` → `work/main_cut.mp4` + `work/voice.wav` (cuts joined, at the platform's size, HDR converted).
- `RK sheet plan.json 12` → `work/contact_sheet.jpg`. Look at it (one image). Check framing, that the speaker is centred in every take, and that no take is missing.
- `RK words plan.json` → `work/words.json` on the final timeline. Fix caption text: write one line per printed transcript line into `work/cap.txt` (correct spellings and brand/app names, written in the language and script the user chose), then `RK retext plan.json work/cap.txt`.
- `RK matte plan.json` → `work/alpha.mkv` (the cutout, at full resolution so hair and edges stay natural; needed for text-behind, split layout, stage layout and face checks). About 3 frames/s on CPU.

## Step 4 - Design the edit (plan.json)
Think like a motion designer: each element must **explain** what is being said, not decorate it. With a reference video, copy its style (text sizes, positions, pacing, colours) with these elements; without one, use the creator-reel elements and the room-photo stage.
Map meaning → element:
| What is said | Use |
|---|---|
| The hook / the main claim | `kinetic` 2 lines, 2-5 words each, one `accent` word; `behind: true` above the head for the signature look; or `twotier` |
| Danger, theft, scam, "stop doing this", warning | `caution` with a 2-4 word `label` + `alert` sfx (quiet, about -14 dB) |
| "It works / done / safe" | `icon` check (+ optional `ping`) |
| Wrong way / myth | `icon` cross |
| A notification, SMS, alert arriving | `notify` (title, text, icon) + `ping` |
| Showing the app/phone/screen | `panel` + `card` (screenshot or screen recording), `split`, or `screen` for full-screen demo with eyebrow + headline |
| Location, security, time, money | `icon` pin / lock / clock / "₹" (any short glyph works) |
| Steps / list | `steps` (numbered pills, newest highlighted) |
| Celebration, festival, result | `burst` (sparingly) |
| CTA at the end | `endcard` (text set by `platform`), or `subscribe` for YouTube |
| Names/numbers visible on screen | `blur` box (x, y, w, h in output pixels) |
Pacing: one element every 2-4 s on average, none shorter than 1.2 s, nothing overlapping in the same region. Keep panel content inside the panel's time with 0.45 s to spare at both ends (the panel slides in/out). The first 1.5 s must already show the hook text.

### plan.json reference
```json
{
 "canvas": "9:16", "fps": 30, "fit": "cover", "platform": "instagram",
 "sources": {"main": "/path/raw1.mov", "take2": "/path/raw2.mov", "shot": "/path/screenshot.png", "demo": "/path/screen.mp4"},
 "segments": [{"src": "main", "in": 0.40, "out": 6.85}, {"src": "take2", "in": 1.10, "out": 9.30}],
 "style": {"font": "Montserrat-Black", "text": "#F8F8F8", "accent": "#3DF58C", "accent_text": "#0B0B1A", "dark_text": "#141414",
           "caption_font": "Montserrat-ExtraBold", "caption_hi": "#3DF58C", "panel_bg": "#15122E", "panel_bg2": "#2A2160",
           "button": "#D9822B", "button2": "#2B2B36", "box_accent": "#E9A23B", "eyebrow": "#E9A23B"},
 "stage": {"bg_image": "/path/empty_room.jpg"},
 "elements": [
  {"type": "kinetic", "t": 0.2, "dur": 2.4, "pos": "upper", "lines": ["YOUR PHONE", "GOT STOLEN?"], "accent": "STOLEN?", "behind": true},
  {"type": "kinetic", "t": 3.0, "dur": 2.0, "pos": "chest", "boxed": true, "eyebrow": "what if", "lines": ["ONE SIMPLE SMS"], "accent": "SMS"},
  {"type": "caution", "t": 5.2, "dur": 2.0, "pos": "top", "y": 300, "gap": 130, "label": "PHONE STOLEN"},
  {"type": "panel", "t": 7.5, "dur": 6.0},
  {"type": "card", "src": "demo", "t": 7.8, "dur": 5.2, "pos": "panel", "from": 2.0},
  {"type": "kinetic", "t": 8.0, "dur": 5.0, "pos": "seam", "lines": ["IT TEXTS YOU", "ITS LOCATION"], "accent": "LOCATION"},
  {"type": "notify", "t": 14.0, "dur": 1.8, "pos": "top", "title": "Messages", "text": "Location: maps link", "icon": "pin"},
  {"type": "screen", "src": "shot", "t": 16.0, "dur": 3.0, "eyebrow": "Meanwhile, on the stolen phone", "headline": "Wi-Fi turns ON"},
  {"type": "icon", "name": "check", "t": 19.3, "dur": 1.5, "pos": "upper", "label": "Works offline"},
  {"type": "blur", "t": 7.8, "dur": 5.2, "x": 300, "y": 400, "w": 480, "h": 60},
  {"type": "endcard", "t": 26.0, "dur": 2.2, "keyword": "LINK"}
 ],
 "captions": {"on": true, "max_words": 3, "pos": "caption"},
 "audio": {"music": "auto", "mood": "calm", "bpm": 88, "music_db": -20, "loudness": -14,
           "sfx": [{"name": "alert", "t": 5.2, "db": -14}, {"name": "ping", "t": 14.0, "db": -8}]},
 "output": "out/final_reel.mp4"
}
```
- `platform` (required): `instagram` | `youtube_short` | `youtube_long`. It sets the end card and QA checks it against the canvas.
- Times in `elements` and `sfx` are on the **final** timeline (after cuts). `t` = start, `dur` = how long it stays.
- `crops` (optional): frame part of a source out, per source name, as `[x, y, w, h]` fractions of the source frame, e.g. `"crops": {"take1": [0.16, 0.05, 0.65, 0.65]}` keeps head to T-shirt and drops the shorts/legs of a wide shot. Keep w/h at the canvas shape (9:16) so nothing stretches, keep the head near the same height as the other takes, and check the contact sheet after `prep`. Only crop when the user asks.
- `pos` regions (9:16): `top`, `panel`, `seam` (just under the panel), `upper`, `center`, `chest`, `lower`, `caption`, `bottom`, `tl`, `tr`. (16:9): `left`, `right`, `top`, `center`, `chest`, `lower`, `caption`, `bottom`, `tl`, `tr`. Any element accepts `x`, `y`, `w` overrides in pixels.
- kinetic: `lines`, `accent` (word or list), `boxed` (dark box per line, accent in `box_accent` colour = chest style), `eyebrow` (small line above), `dark` (dark text for light walls), `behind` (behind the speaker), `size`, `stagger`.
- panel: `height` (0.40), `shift` (auto: drops the footage just enough that the head sits under the panel), `feather`, `bg`, `bg2`.
- card: `src` (image or video), `from` (start second inside the clip), `h`, `radius`, `border`. Video cards are streamed and HDR-converted automatically.
- endcard: text comes from `platform` - Instagram: "COMMENT" (+ `keyword` → COMMENT "LINK") and "SHARE"; YouTube Short/long: "LINK IN THE" + "PINNED COMMENT" (top of the frame on 16:9, so YouTube's end-screen elements fit below). `buttons` (list) overrides the text; `sub` adds a small line; `progress` (`["Series name", n, of]`) only when the user asked for a series bar. It blurs the video behind and stays to the last frame.
- Other types: `icon` (name: check, cross, warning, bell, pin, lock, clock, arrow, phone, wifi, star, heart, fire, or any glyph like "₹"), `notify` (title, text, icon, app_color, time), `screen` (src, eyebrow, headline), `steps` (items, at, title, all_active), `title` (text, pill, color, size), `tag` (corner pill), `image` (src, size; the user's own logo only), `subscribe` (press), `burst` (count, colors), `flash`, `blur`.
- `captions`: `max_words`, `pos`, `size`, `upper`, `fixed` (true = don't auto-move), `words_file`. Captions hide automatically during `screen`, `endcard` and chest/lower text.
- `light`: "auto" (default: brighten a dark speaker), "off", or a gamma number (0.65-1.0); `light_target` (face brightness goal, default 0.62).
- panel: the speaker no longer moves; the panel sits behind them. `"move": true` brings back the old push-down layout (only if the user asks).
- **Creator-reel elements** (default format, or to copy a reference reel's style):
  - `twotier`: `small` (lowercase line), `big` (one huge word, Anton by default, gradient fade), `small_pos` above/below, `pos` chest, `size`. Auto dark text when the area behind is light (white T-shirt). Switches hard on the spoken word, no empty frame between words; make consecutive ones touch in time.
  - `glass`: frosted card from the real background under it. `kind`: profile (title, subtitle, avatar), chart (header, label, value, bars), player (eyebrow, title, subtitle, p0→p1 progress), ring (title, subtitle, p0→p1), text (title, subtitle). `x`,`y` = top-left in px, `w`,`h`; cards may run off the frame edge (keep key text inside). Behind the speaker by default. Never use another creator's or a brand's name; use the user's own only if they give it.
  - `counter`: tiny live text, `fmt` "render %d%%", `v0`→`v1`, `finish` (fraction of dur), `x`,`y`.
  - `flash`: `color` ("#FF4FA0" pink), `strength` (245); put its middle exactly on the cut (t = cut - dur/2). It is drawn over everything.
  - `split`: `src` (screen recording/screenshot), `ratio` (0.45 top part), `focus` [x,y], `zoom` [[t,1.0],[t2,1.15]]; the speaker is placed under the divider at the cut. Keep screen text inside the frame when zooming (zoom ≤ 1.15 or give screens wide margins). Label pill on the divider: `title` with `pill`, `y` = ratio×height, end it before the end card.
  - There is no "Edited by" badge (removed).
- audio: `music` = "auto" (generated, royalty-free) | path to a licensed file | null; `mood` calm/tense/upbeat; `music_db` (-20 typical; lower it to make the voice stand out); `loudness` -14 (null = leave levels as recorded); sfx `db` is **relative to the voice's typical level** (default -10, never above -6); sfx names: ping, ding, pop, alert, click, rise, boom, whoosh (whoosh/rise/click/boom count as transition sounds; only when the user asks).
- Stage layout (speaker cut out and placed on a new background, from the background question): add `"stage": {...}` with one of:
  - `"bg_image": "/path/room.jpg"` - **most real-looking.** It fills the frame without stretching (portrait photo for 9:16, landscape for 16:9) and gets a slight depth-of-field blur (`bg_blur`, default 2.5; 0 = sharp).
  - `"bg": "auto"` - picks a dark colour that contrasts with the clothes (white/light top -> deep navy-violet, dark top -> lighter slate, strong colour -> charcoal) with a soft light behind the speaker and a gentle vignette. Or set `"bg"`/`"bg2"` hex colours yourself.
  - `"bg_from_footage": true` - the original room, blurred and tinted.
  (No `stage` = keep the original video background.)
  Other keys: `x` (0.5 = centred; the speaker is centred per take, and a side that touches the frame edge stays on the screen edge), `scale`, `outline` + `outline_px` (white rim, from the outline question: "#FFFFFF", 6 px; `"outline": false` = off), `glow` (true), `glow_color`, `glow_amount`, `clean_edge` (true: removes the old wall's colour from the soft edge pixels, keeping hair; the face and body stay exactly as recorded). A `panel` still works on a stage.
  Check the style frame for a halo around hair/shoulders before rendering.
- Parts: `part_min` / `part_max` / `part_target` (default 10 / 15 / 12 s).

## Step 5 - Approval (style frames)
- `RK frame plan.json <t> work/f1.jpg` for the 1-2 most important moments (the hook, the main demo). It prints the head position (`top`, `chin`) so you can place graphics above `top-40` or below `chin+40`, plus `WARN` if anything covers the face. Every frame made this way is logged in `work/style_frames.json` as an approval frame; QA later compares the final video against it (brightness within ±5%). If a frame is rejected, delete its entry before rendering.
- If the speaker gets a light lift (dark footage), add a small before/after face crop.
- Combine them into one small image and send it with SendUserFile, with a 2-3 line description of the plan (hook, layout, background, animations, music, end card). Ask for a yes/no plus changes. Don't render before a yes (unless the user said not to wait); also when the user is away, stop here.

## Step 6 - Render in parts → QA each part → merge → final QA
1. `RK parts plan.json` splits the video into 10-15 s parts, each split on an existing cut (else in the longest pause), and writes `work/parts.json`.
2. For each part k: `RK render-part plan.json k`, then `RK qa-part plan.json k`. Each part is rendered exactly as the full render would (state at the part start is rebuilt), so the joins are invisible.
   - `qa-part` checks **every frame** of the part and prints `PART k QA PASS` or `FAIL` with the reason, plus `LOOK` items to check by eye on `work/parts/part_kk_sheet.jpg` (each element's middle moment + start/end of the part) and `part_kk_edges.jpg` (close-ups of hair/shoulders).
   - On FAIL: fix plan.json, re-render **only that part**, QA it again. Fixes that change the timeline (segments) mean `prep` + `matte` + `parts` again.
   - Look at both sheets for each part yourself before moving on.
3. `RK merge plan.json` joins the parts without re-encoding (refuses if any part has no passing QA after its last render) and mixes the audio **once** for the whole video, so there are no sound jumps at the joins.
4. `RK qa plan.json` = the final check (joins, length, audio, hook, end card, platform). It must print `QA PASS`. Then look at `work/qa_sheet.jpg`.
5. **HDR export (only when the user asks for HDR / Dolby Vision):** otherwise deliver the SDR MP4 and skip this step. `python3 ~/.reelkit/reelkit_hdr.py check plan.json` prints `SDR`, `HDR` or `HDR+DV` for the talking footage.
   - `SDR`: footage has no HDR to keep; say so and deliver the SDR MP4.
   - `HDR` / `HDR+DV`: run `python3 ~/.reelkit/reelkit_hdr.py render plan.json` (same plan, same cutout and captions; about 2× the SDR render time). It must print `HDR QA PASS` (HLG, right size, and `Dolby Vision profile 8` when the source had it). The speaker's HDR brightness is matched automatically to the approved SDR picture (it prints `HDR speaker level matched`). Check it with `python3 ~/.reelkit/reelkit_hdr.py view <_HDR.mp4> <t> work/v.jpg work/f1.jpg` for the approved style-frame times: it decodes the frame with the exact inverse of the HDR encoding (no tone-mapper, which hides over-bright highlights) and the brightness difference must be within ±5%. Put these frames in a QA sheet (approved frame next to the final) and send the sheet to the user with the video. Brightness on the phone: `"hdr_white"` in plan.json sets the HLG level of normal white (0.75 standard; 0.82 / 0.90 = about 15% / 30% brighter on iPhone). If the user says HDR looks darker than the frames, render 2-3 levels (`render plan.json out/test_w82.mp4` with a plan copy per level) plus the SDR file and let them pick on their phone. Deliver the HDR file (`<output>_HDR.mp4`) together with the SDR MP4.

### QA test list (what the checks cover)
**Each part (`qa-part`, every frame):**
- T1 size 1080×1920 or 1920×1080 · T2 30 fps, SDR bt709 · T3 frame count matches the plan
- T4 nothing over the face · T5 speaker never moves inside a shot · T6 speaker centred in every take (or kept on the screen edge when the body touches the raw frame's side) · T7 no filter on the speaker, only the approved light lift · T8 brightness within ±5% of the approved style frame (whole frame and face) · T9 clean cutout edges (LOOK: edges sheet)
- T10 every planned element appears at its time · T11 spelling of every on-screen text (LOOK: the texts are listed) · T12 readable contrast (LOOK) · T13 no text cut at the frame edge · T14 no two elements (or captions) overlapping · T15 nothing on screen under 1.2 s · T16 captions match the words, in the chosen language (LOOK)
- T17-19 glitches on every frame: blank frames, one-frame flicker, frozen frames (flashes and still demo/end card screens excepted)
- T20 every cut sits in a silence (sound measured at the cut point in the raw take)
**Final (`qa`):**
- T21 joins between parts: every frame 0.5 s each side · T22 total length · F0 platform matches the size
- T23 loudness -14 LUFS (±1; a bit lower only when peaks would clip), true peak below -1 dBTP
- T24 every **transition sound** at least 6 dB quieter than the voice (measured) · T25 every other sound effect at least 6 dB quieter · T26 music at least 6 dB under the voice · T27 voice as recorded (no boost; one whole-mix volume change) · T28 no sound dropouts
- T29 hook text within the first 1.5 s · T30 end card right for the platform and visible to the last frame · T31 everything asked for in the questions is there (LOOK)

## Step 6b - Professional QA (independent, must APPROVE before delivery)
After `QA PASS`, hand the files to a **separate QA agent** (Agent tool, fresh context, no access to your reasoning). Give it: the final file(s), plan.json, `work/parts/*_qa.json`, `work/placement_log.json`, `work/audio_report.json`, the raw clips, the approved style frames, the part sheets and edge sheets, the `reelkit_hdr.py view` command for HDR frames (never judge HDR brightness through a tone-mapper), and the user's full requirement list for this video (reference style, platform, language, layout, background, music, end card, every rule above). Instruct it to:
1. Re-run `RK qa plan.json` and `RK qa-part plan.json k` for every part, and go through the QA test list above (T1-T31), doing every LOOK item by eye on the sheets.
2. Report PASS/FAIL per test with evidence (numbers, frame times, sheet crops).
3. Give `VERDICT: APPROVED` only if every test passes, otherwise `REJECTED` with exact fixes.
Fix every failure (re-render only the affected parts, merge, final qa) and send it back to the same QA agent to re-run the **full** list. Deliver only after `APPROVED`. If no Agent tool exists, run the same list yourself, strictly, and say so.

## Step 7 - Deliver
- SendUserFile the SDR MP4 (plus the `_HDR.mp4` only when HDR was asked for) **together with the QA sheet** (approved style frame next to the same moment of the final, plus 8 frames across the video) - and the `.srt` if captions were requested as a file.
- **File too big for the chat:** ask the user to add a folder to this chat (Claude desktop app: + → Add folder) and save the video there with `device_commit_files`; say where it is.
- Reply in 2-3 lines: length, what's in it, anything to note. Offer one next step (e.g. a YouTube Short version of an Instagram Reel, a cover frame, or the post caption).
- Changes after delivery: edit only the affected part(s), `render-part` + `qa-part`, then `merge` + `qa` and the QA agent again before sending the new version.

## Help - when something goes wrong
- **Colours look washed out / grey (iPhone video):** the footage is HDR (HLG). `prep` converts it with zscale; if setup printed "no zscale", install a full ffmpeg build (Linux: `apt install ffmpeg`; Mac: `brew install ffmpeg`).
- **Cutout has a halo or misses hair/hands:** use a plain background and good light when recording; keep the person in frame; for fast hand moves keep graphics away from the hands. Don't put `behind: true` text where the person moves a lot.
- **Captions show boxes:** a font for that script is missing (e.g. Devanagari). Re-run setup.sh (downloads Noto Sans Devanagari).
- **Garbled transcript (wrong script or nonsense words):** the language was mis-detected on short clips. Set `WHISPER_LANG` to the spoken language code (e.g. `en`, `hi`) before `RK analyze` / `RK words`, then fix the text with `retext`.
- **Wrong words in captions:** set `WHISPER_PROMPT="App names, product names"` (names to expect) and `WHISPER_MODEL=medium` before `RK words`, then fix the rest with `retext`.
- **QA: graphics over face (T4):** run `RK frame` at the listed times, move the element (`y`, `pos`) or shorten `dur`, re-render that part.
- **QA: text hidden behind speaker:** move the `behind` text higher/sideways or set `behind: false`.
- **QA: overlap (T14) / cut at the edge (T13):** move one element (`y`, `pos`, `x`) or change its time; the sheet shows where.
- **QA: cut not in a silence (T20):** move that segment's `in`/`out` into the nearest silence from `cuts_*.json`, then `prep` + `matte` + `parts` again.
- **QA: sound effect / music too loud (T24-T26):** lower that effect's `db` or `music_db`; never raise the voice.
- **QA: flicker/frozen frame (T17-19):** look at that time on the part sheet; usually an element ends/starts on the same frame as a cut - shift it by 0.1 s.
- **merge refuses:** a part has no passing QA after its last render; run `qa-part` for it.
- **Too quiet / too loud:** `loudness` -14 is standard for Reels/Shorts. Music too loud → lower `music_db` (e.g. -24).
- **HDR export says Dolby Vision tools missing:** re-run setup.sh (it fetches dovi_tool from GitHub and installs MP4Box/gpac). Without them the export is still HDR (HLG), just without Dolby Vision data.
- **HDR file looks brighter/darker than the approved frame:** the speaker is matched to the approved SDR picture in `reelkit_hdr.py` v1.1+; rewrite it from the Appendix if `render` doesn't print `HDR speaker level matched`, then check with `reelkit_hdr.py view ... <approved.jpg>` (within ±5%).
- **HDR looks washed out or too bright on a phone:** check `reelkit_hdr.py check` said HDR+DV and the QA line shows `Dolby Vision profile 8`; upload the `_HDR.mp4` file itself (don't re-export it in another app).
- **Render is slow:** use `"fps": 30`, keep video cards short, close other jobs. 60 fps doubles the render time. Parts render one after another; about 25 s of render per 5 s of 1080p video on 2 CPUs.
- **Out of memory:** long screen recordings are streamed; parts keep memory low even for long videos.
- **Upload to Instagram looks soft:** upload the MP4 as is (1080×1920, H.264); in Instagram settings turn on "Upload at highest quality".

## Appendix - toolkit files (write verbatim)

### ~/.reelkit/setup.sh
```bash
#!/usr/bin/env bash
# reelkit toolkit setup (free tools only). Safe to re-run. Default home: ~/.reelkit
set -e
K="${REELKIT_HOME:-$HOME/.reelkit}"; mkdir -p "$K/fonts"; cd "$K"
if ! command -v ffmpeg >/dev/null; then
  if command -v apt-get >/dev/null; then (apt-get update -qq && apt-get install -y -qq ffmpeg) || sudo apt-get install -y -qq ffmpeg
  elif command -v brew >/dev/null; then brew install ffmpeg
  else echo "Install ffmpeg first (https://ffmpeg.org/download.html)"; exit 1; fi
fi
ffmpeg -hide_banner -filters 2>/dev/null | grep -q zscale || echo "WARNING: this ffmpeg has no zscale; HDR iPhone footage will look washed out. Use a full ffmpeg build."
PIPX="pip install -q"; python3 -m pip --version >/dev/null 2>&1 || { echo "Python 3 + pip needed"; exit 1; }
python3 -c "import faster_whisper, onnxruntime, cv2, numpy, PIL, scipy" 2>/dev/null || \
  python3 -m pip install -q --break-system-packages faster-whisper onnxruntime opencv-python-headless numpy pillow scipy 2>/dev/null || \
  python3 -m pip install -q --user faster-whisper onnxruntime opencv-python-headless numpy pillow scipy
[ -s rvm_mobilenetv3_fp32.onnx ] || curl -sSfL -o rvm_mobilenetv3_fp32.onnx https://github.com/PeterL1n/RobustVideoMatting/releases/download/v1.0.0/rvm_mobilenetv3_fp32.onnx
# HDR / Dolby Vision tools (only used when the raw footage is HDR): dovi_tool (free, GitHub) + MP4Box (gpac)
mkdir -p bin
if ! command -v dovi_tool >/dev/null && [ ! -x bin/dovi_tool ]; then
  if [ "$(uname)" = "Darwin" ] && command -v brew >/dev/null; then brew install dovi_tool || true
  else (curl -sSfL https://github.com/quietvoid/dovi_tool/releases/download/2.3.1/dovi_tool-2.3.1-x86_64-unknown-linux-musl.tar.gz | tar xz -C bin) || echo "NOTE: dovi_tool not installed; HDR exports will have no Dolby Vision data"; fi
fi
command -v MP4Box >/dev/null || { if command -v apt-get >/dev/null; then apt-get install -y -qq gpac >/dev/null 2>&1 || sudo apt-get install -y -qq gpac >/dev/null 2>&1 || true; elif command -v brew >/dev/null; then brew install gpac || true; fi; }
for f in "ofl/montserrat/Montserrat%5Bwght%5D.ttf" "ofl/inter/Inter%5Bopsz,wght%5D.ttf" "ofl/anton/Anton-Regular.ttf" "ofl/notosansdevanagari/NotoSansDevanagari%5Bwdth,wght%5D.ttf"; do
  n="$(basename "$f" | sed 's/%5B/[/; s/%5D/]/')"; [ -s "fonts/$n" ] || curl -sSfL -o "fonts/$n" "https://raw.githubusercontent.com/google/fonts/main/$f"; done
echo "== self-test"; ffmpeg -version | head -1
python3 - <<'PY'
import os, numpy as np, onnxruntime as ort
from faster_whisper import WhisperModel
k = os.environ.get("REELKIT_HOME", os.path.expanduser("~/.reelkit"))
s = ort.InferenceSession(os.path.join(k, "rvm_mobilenetv3_fp32.onnx"), providers=["CPUExecutionProvider"])
z = np.zeros([1, 1, 1, 1], np.float32); o = s.run(None, {"src": np.zeros([1, 3, 256, 144], np.float32), "r1i": z, "r2i": z, "r3i": z, "r4i": z, "downsample_ratio": np.array([0.5], np.float32)})
print("cutout model OK", o[1].shape)
m = WhisperModel("tiny", device="cpu", compute_type="int8"); list(m.transcribe(np.zeros(16000, np.float32))[0]); print("speech timing OK")
PY
ls fonts; echo "reelkit toolkit ready in $K"
```

### ~/.reelkit/reelkit.py
```python
#!/usr/bin/env python3
"""reelkit v1.3 - free, local talking-video editor (Reels/Shorts 9:16 and YouTube 16:9).
Commands:
  analyze  <raw.mp4> <work>            transcript (word timings) + silences + suggested cuts
  prep     <plan.json>                 cut + join the talking takes, format to the canvas, extract voice
  words    <plan.json>                 word timings of the CUT voice (output timeline) -> work/words.json (edit text for captions)
  retext   <plan.json> <lines.txt>     replace caption text (fix spellings, names, chosen language/script), timings kept
  matte    <plan.json>                 person cutout (RVM, local) -> lets text sit BEHIND the speaker
  sheet    <plan.json> [n]             small contact sheet of the cut footage (cheap check)
  frame    <plan.json> <t> [out.jpg]   one fully styled frame at time t (style frame for approval)
  parts    <plan.json>                 split the timeline into 10-15 s parts at cuts/pauses -> work/parts.json
  render-part <plan.json> <k>          render part k only
  qa-part  <plan.json> <k>             QA part k (every frame): must PASS before merge
  merge    <plan.json>                 join the passed parts (no re-encode) + mix the audio once -> final file
  qa       <plan.json>                 final check: joins, length, audio (effects vs voice), hook, end card, platform
  render   <plan.json>                 one-go render (short tests only)
All times in plan "elements"/"sfx" are on the OUTPUT timeline (after cuts).
"""
import json, os, sys, math, subprocess, shutil, random
import numpy as np
from PIL import Image, ImageDraw, ImageFont, ImageFilter

VERSION = "1.3"
KIT = os.environ.get("REELKIT_HOME", os.path.expanduser("~/.reelkit"))
def sh(cmd, **k): return subprocess.run(cmd, check=True, **k)
def probe(p):
    r = subprocess.run(["ffprobe", "-v", "error", "-show_streams", "-show_format", "-of", "json", p], capture_output=True, text=True, check=True)
    return json.loads(r.stdout)
def load(p):
    pl = json.load(open(p, encoding="utf-8")); pl["_dir"] = os.path.dirname(os.path.abspath(p))
    pl.setdefault("work", os.path.join(pl["_dir"], "work")); os.makedirs(pl["work"], exist_ok=True); return pl
def P(pl, x): return x if os.path.isabs(x) else os.path.join(pl["_dir"], x)
def W(pl, x): return os.path.join(pl["work"], x)
def canvas(pl): return (1080, 1920) if pl.get("canvas", "9:16") == "9:16" else (1920, 1080)
def hexc(h, a=255):
    h = h.lstrip("#"); return (int(h[0:2], 16), int(h[2:4], 16), int(h[4:6], 16), a)

STYLE = {"font": "Montserrat-Black", "text": "#F8F8F8", "accent": "#3DF58C", "accent_text": "#0B0B1A",
         "dark_text": "#141414", "caption_font": "Montserrat-ExtraBold", "caption_hi": "#3DF58C", "ui_font": "Inter-Bold"}
_fc = {}
def font(name, size):
    """name like 'Montserrat-Black', 'Inter-Bold', 'Anton-Regular'. Looks in ~/.reelkit/fonts (static or variable files), then the system."""
    k = (name, size)
    if k in _fc: return _fc[k]
    fam, _, wt = name.partition("-"); wt = wt or "Regular"; import glob
    cands = [os.path.join(KIT, "fonts", name + e) for e in (".ttf", ".otf")] + sorted(glob.glob(os.path.join(KIT, "fonts", fam + "[[]*.ttf")))
    try:
        out = subprocess.run(["fc-match", "-f", "%{file}", "%s:style=%s" % (fam, wt)], capture_output=True, text=True).stdout
        if out and fam.lower().replace(" ", "") in os.path.basename(out).lower().replace(" ", ""): cands.append(out)
    except Exception: pass
    for c in cands:
        if c and os.path.exists(c):
            try:
                f = ImageFont.truetype(c, size)
                if "[" in os.path.basename(c):  # variable font: choose the named weight
                    for nm in (wt, wt.replace("Extra", "Extra "), "Bold"):
                        try: f.set_variation_by_name(nm); break
                        except Exception: pass
                _fc[k] = f; return f
            except Exception: pass
    _fc[k] = ImageFont.load_default(size); return _fc[k]

def for_text(f, txt):
    """Hindi (Devanagari) text needs a Devanagari font; everything else keeps the style font."""
    if any("ऀ" <= ch <= "ॿ" for ch in txt):
        return font("NotoSansDevanagari-Bold", f.size)
    return f

# ---------------------------------------------------------------- analyze
def transcribe(path):
    from faster_whisper import WhisperModel
    pcm = subprocess.run(["ffmpeg", "-v", "error", "-i", path, "-ac", "1", "-ar", "16000", "-f", "s16le", "-"], capture_output=True, check=True).stdout
    audio = np.frombuffer(pcm, np.int16).astype(np.float32) / 32768
    m = WhisperModel(os.environ.get("WHISPER_MODEL", "small"), device="cpu", compute_type="int8")
    segs, info = m.transcribe(audio, word_timestamps=True, language=os.environ.get("WHISPER_LANG") or None, vad_filter=True,
                              initial_prompt=os.environ.get("WHISPER_PROMPT") or None)
    words, lines = [], []
    for s in segs:
        lines.append({"s": round(s.start, 2), "e": round(s.end, 2), "text": s.text.strip()})
        for w in s.words or []:
            words.append({"w": w.word.strip(), "s": round(w.start, 3), "e": round(w.end, 3)})
    return audio, info, words, lines

def analyze(raw, work):
    os.makedirs(work, exist_ok=True); audio, info, words, lines = transcribe(raw)
    dur = len(audio) / 16000
    r = subprocess.run(["ffmpeg", "-v", "info", "-i", raw, "-af", "silencedetect=n=-35dB:d=0.45", "-f", "null", "-"], capture_output=True, text=True)
    sil, st = [], None
    for ln in r.stderr.splitlines():
        if "silence_start" in ln: st = float(ln.split("silence_start:")[1].split()[0])
        if "silence_end" in ln and st is not None: sil.append([max(0, st), float(ln.split("silence_end:")[1].split()[0])]); st = None
    if st is not None: sil.append([st, dur])
    keep, pos, pad = [], 0.0, 0.15
    for a, b in sil:
        if a - pos > 0.05: keep.append([round(max(0, pos - (pad if pos else 0)), 2), round(min(dur, a + pad), 2)])
        pos = b
    if dur - pos > 0.05: keep.append([round(max(0, pos - pad), 2), round(dur, 2)])
    keep = [k for k in keep if k[1] - k[0] > 0.25]
    tag = os.path.splitext(os.path.basename(raw))[0]
    json.dump({"language": info.language, "duration": round(dur, 2), "lines": lines, "words": words}, open(os.path.join(work, "transcript_%s.json" % tag), "w", encoding="utf-8"), ensure_ascii=False, indent=1)
    json.dump({"silences": sil, "suggested_segments": keep}, open(os.path.join(work, "cuts_%s.json" % tag), "w"), indent=1)
    print("language:", info.language, "| duration %.1fs | words %d | suggested segments %d" % (dur, len(words), len(keep)))
    for l in lines: print("[%6.2f-%6.2f] %s" % (l["s"], l["e"], l["text"]))

# ---------------------------------------------------------------- prep
def segments(pl, with_src=False):
    if pl.get("segments"):
        s = [(float(x["in"]), float(x["out"]), x.get("src", "main")) for x in pl["segments"]]
    else:
        s = [(0.0, float(probe(P(pl, pl["sources"]["main"]))["format"]["duration"]), "main")]
    return s if with_src else [(a, b) for a, b, _ in s]
def out_dur(pl): return sum(b - a for a, b in segments(pl))
def src_to_out(pl, t, src="main"):
    acc = 0.0
    for a, b, s in segments(pl, True):
        if s == src and a <= t <= b: return acc + t - a
        acc += b - a
    return None

def person_cx(pl, nm):
    """Where is the speaker across the frame (0..1)? Median over 6 sampled frames, found with the cutout model. Cached."""
    f = W(pl, "focus.json"); d = json.load(open(f)) if os.path.exists(f) else {}
    if nm in d: return d[nm]
    import onnxruntime as ort, cv2
    src = P(pl, pl["sources"][nm]); dur = float(probe(src)["format"]["duration"]); sess = ort.InferenceSession(os.path.join(KIT, "rvm_mobilenetv3_fp32.onnx"), providers=["CPUExecutionProvider"])
    z = np.zeros([1, 1, 1, 1], np.float32); xs = []
    for k in range(6):
        b = subprocess.run(["ffmpeg", "-v", "error", "-ss", "%.2f" % (dur * (k + .5) / 6), "-i", src, "-frames:v", "1", "-vf", "scale=512:-2", "-f", "rawvideo", "-pix_fmt", "rgb24", "-"], capture_output=True).stdout
        h = len(b) // (512 * 3)
        if h < 16: continue
        im = np.frombuffer(b[:512 * h * 3], np.uint8).reshape(h, 512, 3); im = cv2.resize(im, (512, h // 16 * 16))
        a = sess.run(None, {"src": im.astype(np.float32).transpose(2, 0, 1)[None] / 255, "r1i": z, "r2i": z, "r3i": z, "r4i": z, "downsample_ratio": np.array([.5], np.float32)})[1][0, 0]
        top = np.where((a > .5).sum(1) > 2)[0]
        if len(top): r = a[top[0]:top[0] + max(8, a.shape[0] // 6)]; c = (r > .5).sum(0); xs.append(float((c * np.arange(len(c))).sum() / max(1, c.sum()) / len(c)))  # head/upper-body centre
    d[nm] = float(np.median(xs)) if xs else .5; json.dump(d, open(f, "w")); return d[nm]

def auto_crop(pl, nm):
    """When the raw frame has a different shape than the canvas (landscape raw -> 9:16 Short), cut the frame around the speaker, not the middle."""
    if (pl.get("crops") or {}).get(nm) or pl.get("fit", "cover") != "cover": return (pl.get("crops") or {}).get(nm)
    v = next(s_ for s_ in probe(P(pl, pl["sources"][nm]))["streams"] if s_["codec_type"] == "video"); iw, ih = int(v["width"]), int(v["height"])
    for sd in v.get("side_data_list", []) or []:
        if abs(int(sd.get("rotation", 0))) == 90: iw, ih = ih, iw
    Wc, Hc = canvas(pl); want = Wc / Hc
    if iw / ih <= want * 1.05: return None
    w = ih * want / iw; cx = person_cx(pl, nm); x = min(max(cx - w / 2, 0), 1 - w)
    return [round(x, 4), 0.0, round(w, 4), 1.0]

def prep(pl):
    fps = pl.get("fps", 30); Wc, Hc = canvas(pl); segs = segments(pl, True); n = len(segs)
    names = list(dict.fromkeys(s for _, _, s in segs)); ins, kinds = [], []
    for nm in names:
        src = P(pl, pl["sources"][nm]); v = next(s for s in probe(src)["streams"] if s["codec_type"] == "video")
        ins += ["-i", src]; kinds.append("HDR" if v.get("color_transfer") in ("arib-std-b67", "smpte2084") else "SDR")
    # HDR -> SDR: format conversion only (HLG/PQ -> BT.709). No grading, no filters on the person.
    tm = "zscale=t=linear:npl=203,format=gbrpf32le,zscale=p=bt709,tonemap=mobius:desat=0,zscale=t=bt709:m=bt709:r=tv,format=yuv420p,"
    fit = pl.get("fit", "cover")  # cover = fill the frame (crop); contain = whole picture with blurred fill
    fc = []
    for i, (a, b, nm) in enumerate(segs):
        k = names.index(nm); ch = "[%d:v]trim=%.3f:%.3f,setpts=PTS-STARTPTS,%s" % (k, a, b, tm if kinds[k] == "HDR" else "")
        cr = auto_crop(pl, nm)  # [x, y, w, h] as fractions of the source frame (user crop, or auto: framed around the speaker)
        if cr: ch += "crop=trunc(iw*%f/2)*2:trunc(ih*%f/2)*2:iw*%f:ih*%f," % (cr[2], cr[3], cr[0], cr[1])
        if fit == "cover":
            ch += "scale=%d:%d:force_original_aspect_ratio=increase:flags=lanczos,crop=%d:%d,fps=%d,setsar=1,format=yuv420p[v%d]" % (Wc, Hc, Wc, Hc, fps, i)
        else:
            ch += "split[x%d][y%d];[x%d]scale=%d:%d:force_original_aspect_ratio=increase,crop=%d:%d,gblur=sigma=40[bg%d];[y%d]scale=%d:%d:force_original_aspect_ratio=decrease:flags=lanczos[fg%d];[bg%d][fg%d]overlay=(W-w)/2:(H-h)/2,fps=%d,setsar=1,format=yuv420p[v%d]" % (i, i, i, Wc, Hc, Wc, Hc, i, i, Wc, Hc, i, i, i, fps, i)
        fc.append(ch)
        fc.append("[%d:a]atrim=%.3f:%.3f,asetpts=PTS-STARTPTS,aresample=48000,aformat=channel_layouts=stereo,afade=t=in:d=0.012,afade=t=out:st=%.3f:d=0.012[a%d]" % (k, a, b, max(0, b - a - 0.012), i))
    fc.append("".join("[v%d][a%d]" % (i, i) for i in range(n)) + "concat=n=%d:v=1:a=1[vo][ac]" % n)
    sh(["ffmpeg", "-v", "error", "-y"] + ins + ["-filter_complex", ";".join(fc), "-map", "[vo]", "-c:v", "libx264", "-preset", "veryfast", "-crf", "14", "-pix_fmt", "yuv420p",
        "-color_primaries", "bt709", "-color_trc", "bt709", "-colorspace", "bt709", W(pl, "main_cut.mp4"), "-map", "[ac]", "-ar", "48000", "-ac", "2", W(pl, "voice.wav")])
    print("prep OK: %d segments from %d file(s), %.2fs, %dx%d@%d, sources %s" % (n, len(names), out_dur(pl), Wc, Hc, fps, "/".join(kinds)))

def reader(path, w, h, ch=3, fmt="rgb24", start=0, count=None, fps=30):
    """frames of a video as arrays; start/count = frame-exact range (seek lands on frame `start`)"""
    sk = ["-ss", "%.4f" % ((start - .25) / fps)] if start > 0 else []
    p = subprocess.Popen(["ffmpeg", "-v", "error"] + sk + ["-i", path] + (["-frames:v", str(count)] if count else []) + ["-f", "rawvideo", "-pix_fmt", fmt, "-"], stdout=subprocess.PIPE, bufsize=10**8)
    n = w * h * ch
    while True:
        b = p.stdout.read(n)
        if len(b) < n: break
        yield np.frombuffer(b, np.uint8).reshape(h, w, ch) if ch > 1 else np.frombuffer(b, np.uint8).reshape(h, w)
    p.wait()

# ---------------------------------------------------------------- matte (Robust Video Matting, ONNX, CPU)
def matte(pl):
    import onnxruntime as ort
    mp = os.path.join(KIT, "rvm_mobilenetv3_fp32.onnx")
    sess = ort.InferenceSession(mp, providers=["CPUExecutionProvider"])
    Wc, Hc = canvas(pl); w, h = Wc // 16 * 16, Hc // 16 * 16  # full resolution: fine hair and clean edges
    rec = [np.zeros([1, 1, 1, 1], np.float32)] * 4; ds = np.array([0.25], np.float32)
    enc = subprocess.Popen(["ffmpeg", "-v", "error", "-y", "-f", "rawvideo", "-pix_fmt", "gray", "-s", "%dx%d" % (Wc, Hc), "-r", str(pl.get("fps", 30)), "-i", "-",
                            "-c:v", "ffv1", W(pl, "alpha.mkv")], stdin=subprocess.PIPE)
    import cv2; n = 0
    for fr in reader(W(pl, "main_cut.mp4"), Wc, Hc):
        x = cv2.resize(fr, (w, h), interpolation=cv2.INTER_AREA).astype(np.float32).transpose(2, 0, 1)[None] / 255
        out = sess.run(None, {"src": x, "r1i": rec[0], "r2i": rec[1], "r3i": rec[2], "r4i": rec[3], "downsample_ratio": ds})
        rec = out[2:6]; a = cv2.resize(out[1][0, 0], (Wc, Hc), interpolation=cv2.INTER_LINEAR)
        enc.stdin.write((np.clip(a, 0, 1) * 255).astype(np.uint8).tobytes()); n += 1
        if n % 150 == 0: print("matte frames", n, flush=True)
    enc.stdin.close(); enc.wait(); print("matte OK:", n, "frames")

# ---------------------------------------------------------------- drawing helpers
def ease_out(x): x = min(max(x, 0), 1); return 1 - (1 - x) ** 3
def ease_in(x): x = min(max(x, 0), 1); return x ** 3
def env(t, t0, dur, tin=0.35, tout=0.3):
    """returns (progress_in 0..1, progress_out 0..1) for an element alive [t0, t0+dur]"""
    return ease_out((t - t0) / tin), ease_in((t - (t0 + dur - tout)) / tout)

def text_sprite(txt, fnt, fill, pill=None, pad=(26, 10), stroke=0, stroke_fill=None, radius=None):
    fnt = for_text(fnt, txt); b = fnt.getbbox(txt, stroke_width=stroke); tw, th = b[2] - b[0], b[3] - b[1]
    px, py = pad if pill else (stroke + 4, stroke + 4)
    im = Image.new("RGBA", (tw + 2 * px, th + 2 * py), (0, 0, 0, 0)); d = ImageDraw.Draw(im)
    if pill: d.rounded_rectangle([0, 0, im.width - 1, im.height - 1], radius=radius or im.height // 2, fill=pill)
    d.text((px - b[0], py - b[1]), txt, font=fnt, fill=fill, stroke_width=stroke, stroke_fill=stroke_fill)
    return im

def glow(im, color, r=18, strength=0.6):
    a = im.split()[3].filter(ImageFilter.GaussianBlur(r)); a = a.point(lambda v: int(v * strength))
    g = Image.new("RGBA", im.size, color[:3] + (0,)); g.putalpha(a)
    out = Image.new("RGBA", im.size, (0, 0, 0, 0)); out.alpha_composite(g); out.alpha_composite(im); return out

def pad_sprite(im, m): o = Image.new("RGBA", (im.width + 2 * m, im.height + 2 * m), (0, 0, 0, 0)); o.alpha_composite(im, (m, m)); return o

def paste(layer, im, x, y, alpha=1.0, scale=1.0, blur_y=0):
    if alpha <= 0.003: return
    if scale != 1.0:
        im = im.resize((max(1, int(im.width * scale)), max(1, int(im.height * scale))), Image.BICUBIC)
    if blur_y > 0.5:
        import cv2
        a = np.array(im).astype(np.float32); k = int(blur_y) * 2 + 1; al = a[..., 3:4] / 255
        pm = cv2.blur(np.concatenate([a[..., :3] * al, a[..., 3:4]], 2), (1, k)); al2 = pm[..., 3:4] / 255
        rgb = np.where(al2 > 1e-3, pm[..., :3] / np.maximum(al2, 1e-3), 0)
        im = Image.fromarray(np.clip(np.concatenate([rgb, pm[..., 3:4]], 2), 0, 255).astype(np.uint8))
    if alpha < 1: a = im.split()[3].point(lambda v: int(v * alpha)); im = im.copy(); im.putalpha(a)
    layer.alpha_composite(im, (int(x - im.width / 2), int(y - im.height / 2))) if -im.width < x < layer.width + im.width else None

# ---------------------------------------------------------------- icons (vector, drawn at runtime: no downloaded/branded art)
def icon(name, size, st):
    S = size * 4; im = Image.new("RGBA", (S, S), (0, 0, 0, 0)); d = ImageDraw.Draw(im); c = S / 2; lw = S // 14
    acc = hexc(st["accent"]); white = (255, 255, 255, 255)
    if name == "check":
        d.ellipse([lw, lw, S - lw, S - lw], fill=(46, 204, 113, 255)); d.line([(S * .28, S * .52), (S * .44, S * .68), (S * .74, S * .34)], fill=white, width=lw * 2, joint="curve")
    elif name == "cross":
        d.ellipse([lw, lw, S - lw, S - lw], fill=(235, 64, 52, 255)); d.line([(S * .32, S * .32), (S * .68, S * .68)], fill=white, width=lw * 2); d.line([(S * .68, S * .32), (S * .32, S * .68)], fill=white, width=lw * 2)
    elif name == "warning":
        pts = [(c, S * .06), (S * .96, S * .9), (S * .04, S * .9)]; d.polygon(pts, fill=(255, 196, 0, 255)); d.line(pts + [pts[0]], fill=(20, 20, 20, 255), width=lw, joint="curve")
        d.rounded_rectangle([c - lw * .9, S * .32, c + lw * .9, S * .66], radius=lw, fill=(20, 20, 20, 255)); d.ellipse([c - lw, S * .72, c + lw, S * .72 + 2 * lw], fill=(20, 20, 20, 255))
    elif name == "bell":
        d.pieslice([S * .2, S * .14, S * .8, S * .8], 180, 360, fill=acc); d.rectangle([S * .2, S * .47, S * .8, S * .7], fill=acc); d.rounded_rectangle([S * .1, S * .66, S * .9, S * .76], radius=lw, fill=acc); d.ellipse([c - S * .09, S * .74, c + S * .09, S * .9], fill=acc)
    elif name == "pin":
        d.ellipse([S * .2, S * .06, S * .8, S * .66], fill=(235, 64, 52, 255)); d.polygon([(S * .25, S * .48), (S * .75, S * .48), (c, S * .96)], fill=(235, 64, 52, 255)); d.ellipse([S * .38, S * .24, S * .62, S * .48], fill=white)
    elif name == "lock":
        d.arc([S * .27, S * .08, S * .73, S * .6], 180, 360, fill=acc, width=lw * 2); d.line([(S * .27 + lw, S * .34), (S * .27 + lw, S * .46)], fill=acc, width=lw * 2); d.line([(S * .73 - lw, S * .34), (S * .73 - lw, S * .46)], fill=acc, width=lw * 2)
        d.rounded_rectangle([S * .16, S * .44, S * .84, S * .94], radius=lw * 2, fill=acc); d.ellipse([c - lw, S * .6, c + lw, S * .6 + 2 * lw], fill=(20, 20, 20, 255))
    elif name == "clock":
        d.ellipse([lw, lw, S - lw, S - lw], fill=white, outline=acc, width=lw * 2); d.line([(c, c), (c, S * .24)], fill=(20, 20, 20, 255), width=lw); d.line([(c, c), (S * .7, S * .6)], fill=(20, 20, 20, 255), width=lw)
    elif name == "arrow":
        d.polygon([(S * .08, S * .4), (S * .58, S * .4), (S * .58, S * .2), (S * .94, c), (S * .58, S * .8), (S * .58, S * .6), (S * .08, S * .6)], fill=acc)
    elif name == "phone":
        d.rounded_rectangle([S * .28, S * .04, S * .72, S * .96], radius=lw * 2.5, fill=(30, 30, 36, 255), outline=white, width=lw // 2 + 1); d.rounded_rectangle([S * .32, S * .1, S * .68, S * .88], radius=lw * 1.5, fill=acc); d.rounded_rectangle([c - S * .06, S * .06, c + S * .06, S * .09], radius=4, fill=white)
    elif name == "wifi":
        for i, r in enumerate((.44, .31, .18)): d.arc([c - S * r, S * .82 - S * r, c + S * r, S * .82 + S * r], 225, 315, fill=acc, width=lw * 2)
        d.ellipse([c - lw * 1.3, S * .78, c + lw * 1.3, S * .78 + lw * 2.6], fill=acc)
    elif name == "star":
        pts = [(c + S * .45 * math.cos(math.radians(-90 + i * 36)) * (1 if i % 2 == 0 else .45), c + S * .45 * math.sin(math.radians(-90 + i * 36)) * (1 if i % 2 == 0 else .45)) for i in range(10)]; d.polygon(pts, fill=(255, 196, 0, 255))
    elif name == "heart":
        d.ellipse([S * .08, S * .14, S * .54, S * .58], fill=(235, 64, 52, 255)); d.ellipse([S * .46, S * .14, S * .92, S * .58], fill=(235, 64, 52, 255)); d.polygon([(S * .1, S * .44), (S * .9, S * .44), (c, S * .92)], fill=(235, 64, 52, 255))
    elif name == "fire":
        d.ellipse([S * .2, S * .4, S * .8, S * .95], fill=(255, 120, 0, 255)); d.polygon([(S * .2, S * .66), (S * .38, S * .1), (S * .5, S * .38), (S * .64, S * .02), (S * .8, S * .66)], fill=(255, 120, 0, 255)); d.ellipse([S * .34, S * .58, S * .66, S * .92], fill=(255, 210, 0, 255))
    else:  # currency or any short glyph, e.g. "₹", "$", "%", "1"
        d.ellipse([lw, lw, S - lw, S - lw], fill=acc); f = font(st["ui_font"], int(S * .55)); b = f.getbbox(name)
        d.text((c - (b[0] + b[2]) / 2, c - (b[1] + b[3]) / 2), name, font=f, fill=hexc(st["accent_text"]))
    return im.resize((size, size), Image.LANCZOS)

def hazard_band(w, h, phase):
    im = Image.new("RGBA", (w, h), (255, 196, 0, 255)); d = ImageDraw.Draw(im); s = h
    for x in range(-2 * s + int(phase) % (2 * s), w + 2 * s, 2 * s): d.polygon([(x, h), (x + s, 0), (x + 2 * s, 0), (x + s, h)], fill=(20, 20, 20, 255))
    return im

# ---------------------------------------------------------------- layout
def regions(pl):
    Wc, Hc = canvas(pl)
    if Wc < Hc:
        return {"top": (Wc / 2, Hc * .2, Wc * .9), "panel": (Wc / 2, Hc * .18, Wc * .88), "seam": (Wc / 2, Hc * .36, Wc * .9), "upper": (Wc / 2, Hc * .3, Wc * .9),
                "center": (Wc / 2, Hc * .5, Wc * .9), "chest": (Wc / 2, Hc * .64, Wc * .9), "lower": (Wc / 2, Hc * .66, Wc * .9), "caption": (Wc / 2, Hc * .74, Wc * .88),
                "bottom": (Wc / 2, Hc * .84, Wc * .9), "tl": (Wc * .2, Hc * .05, Wc * .4), "tr": (Wc * .8, Hc * .05, Wc * .4)}
    return {"left": (Wc * .18, Hc * .5, Wc * .28), "right": (Wc * .82, Hc * .45, Wc * .30), "top": (Wc / 2, Hc * .14, Wc * .8), "center": (Wc / 2, Hc * .5, Wc * .8),
            "chest": (Wc / 2, Hc * .7, Wc * .5), "lower": (Wc / 2, Hc * .72, Wc * .8), "caption": (Wc / 2, Hc * .88, Wc * .8), "bottom": (Wc / 2, Hc * .9, Wc * .8),
            "tl": (Wc * .1, Hc * .04, Wc * .3), "tr": (Wc * .9, Hc * .04, Wc * .3)}
def L_size(pl): return canvas(pl)

def where(pl, el):
    r = regions(pl).get(el.get("pos", "top"), regions(pl)["center"])
    return el.get("x", r[0]), el.get("y", r[1]), el.get("w", r[2])

BEHIND_DEFAULT = ("kinetic", "card", "icon", "caution", "notify", "burst", "steps", "title", "image", "glass")

def person_gamma(pl, base, alpha, t):
    """Brightness lift for the SPEAKER only, decided once per take from the face: dark face -> gentle midtone lift (gamma < 1).
    plan "light": "auto" (default) | "off" | a number (gamma, e.g. 0.85). Background and graphics are not touched."""
    lt = pl.get("light", "auto")
    if lt == "off" or alpha is None: return 1.0
    if isinstance(lt, (int, float)): return float(lt)
    key = "g%d" % seg_index(pl, t)
    if key not in _bgc:
        hb = head_box(alpha); g = 1.0
        if hb:
            x, top, chin = hb; hw = max(20, int((chin - top) * .35)); reg = base[top + (chin - top) // 4:chin, max(0, x - hw):x + hw]; m = alpha[top + (chin - top) // 4:chin, max(0, x - hw):x + hw] > 200
            if m.sum() > 200:
                y = (reg[m].astype(np.float32) @ np.array([.2126, .7152, .0722], np.float32)) / 255; mean = float(np.median(y))
                g = float(np.clip(np.log(pl.get("light_target", .62)) / np.log(max(mean, .05)), .65, 1.0)) if mean < pl.get("light_target", .62) else 1.0
        _bgc[key] = g; _bgc.setdefault("gammas", {})[key] = g
    return _bgc[key]

def light(img, g):
    if g >= .999: return img
    lut = (np.power(np.arange(256) / 255.0, g) * 255 + .5).astype(np.uint8); return lut[img]

PLATFORMS = ("instagram", "youtube_short", "youtube_long")
def endcard_buttons(pl, el):
    """End card text by platform: Instagram -> Comment + Share; YouTube Short/long -> link in the pinned comment."""
    if el.get("buttons"): return list(el["buttons"])
    pf = pl.get("platform")
    if pf == "instagram":
        kw = el.get("keyword"); return [("COMMENT \"%s\"" % kw.upper()) if kw else "COMMENT", "SHARE"]
    if pf in ("youtube_short", "youtube_long"): return [el.get("button", "PINNED COMMENT")]
    return [el.get("button", "FOLLOW")]

class Elem:
    def __init__(self, pl, el, st):
        if el["type"] == "badge": raise SystemExit("the 'badge' element was removed (no 'Edited by' badge); delete it from plan.json")
        self.pl, self.el, self.st = pl, el, st; self.t0 = float(el["t"]); self.dur = float(el.get("dur", 2.5)); self.cache = {}
        self.behind = bool(el.get("behind", el["type"] in BEHIND_DEFAULT))  # graphics sit BEHIND the speaker by default (needs the cutout); captions/end card stay in front
    def alive(self, t): return self.t0 <= t < self.t0 + self.dur + (1e-6 if self.el["type"] != "twotier" else 0)
    def draw(self, L, t): getattr(self, "d_" + self.el["type"])(L, t)

    def d_kinetic(self, L, t):  # lines rise from behind an invisible edge, motion blur, 0.1 s stagger, accent word on a pill
        el, st = self.el, self.st; x, y, wmax = where(self.pl, el)
        if "spr" not in self.cache:
            lines = [l.upper() for l in el["lines"]]; acc = [a.upper() for a in (el.get("accent") or [])] if isinstance(el.get("accent"), list) else ([el["accent"].upper()] if el.get("accent") else [])
            color = hexc(st["dark_text"] if el.get("dark") else st["text"]); size = el.get("size", 120 if canvas(self.pl)[0] < 1200 else 100)
            while True:
                f = font(st["font"], size); spr = []
                for l in lines:
                    parts, ws = [], l.split(" ")
                    for i, wd in enumerate(ws):
                        tok = wd + ("" if i == len(ws) - 1 else " ")
                        isacc = wd.strip(",.!?") in acc
                        if isacc and el.get("boxed"): parts.append(text_sprite(wd, f, hexc(st.get("box_accent", st["accent"]))))
                        elif isacc: parts.append(text_sprite(wd, f, hexc(st["accent_text"]), pill=hexc(st["accent"]), pad=(int(size * .2), int(size * .08)), radius=int(size * .22)))
                        else: parts.append(text_sprite(wd, f, color))
                        if i < len(ws) - 1: parts.append(Image.new("RGBA", (int(size * .25), 2), (0, 0, 0, 0)))
                    lw = sum(p.width for p in parts); lh = max(p.height for p in parts); im = Image.new("RGBA", (lw, lh), (0, 0, 0, 0)); cx = 0
                    for p in parts: im.alpha_composite(p, (cx, (lh - p.height) // 2)); cx += p.width
                    if el.get("boxed"):  # dark translucent box behind each line (chest-text style)
                        bx = Image.new("RGBA", (im.width + int(size * .5), im.height + int(size * .22)), (0, 0, 0, 0))
                        ImageDraw.Draw(bx).rounded_rectangle([0, 0, bx.width - 1, bx.height - 1], radius=int(size * .18), fill=(12, 12, 16, 175))
                        bx.alpha_composite(im, ((bx.width - im.width) // 2, (bx.height - im.height) // 2)); spr.append(pad_sprite(bx, 20))
                    else: spr.append(glow(pad_sprite(im, 30), (0, 0, 0) if not el.get("dark") else (255, 255, 255), 16, .55))
                if max(s.width for s in spr) <= wmax + 60 or size < 40: break
                size = int(size * .92)
            self.cache["spr"] = spr; self.cache["lh"] = int(size * (1.3 if el.get("boxed") else 1.12))
            if el.get("eyebrow"): self.cache["eb"] = text_sprite(el["eyebrow"].upper(), font(st["font"], int(size * .36)), hexc(st["accent"]))
        spr, lh = self.cache["spr"], self.cache["lh"]; n = len(spr); top = y - (n - 1) * lh / 2
        if "eb" in self.cache:
            pin, pout = env(t, self.t0, self.dur, .35, .3); paste(L, self.cache["eb"], x, top - lh * .62 + (1 - pin) * 10, pin * (1 - pout))
        for i, s in enumerate(spr):
            ti = t - self.t0 - i * el.get("stagger", 0.1); pin = ease_out(ti / .45); _, pout = env(t, self.t0, self.dur, .45, .3)
            if ti < 0: continue
            rise = (1 - pin) * lh * .55 + pout * lh * .35; vel = (1 - pin) * 14  # short slide up + fade + light motion blur (clean, no clipping)
            paste(L, s, x, top + i * lh + rise, (1 - pout) * min(1, pin * 1.4), 1.0, vel)

    def d_caution(self, L, t):  # warning tape top + bottom, pulsing triangle, label (e.g. "PHONE STOLEN?"). Keep it ABOVE the face.
        el, st = self.el, self.st; x, y, wmax = where(self.pl, el); pin, pout = env(t, self.t0, self.dur, .4, .3); a = pin * (1 - pout)
        bh = int(el.get("band", 42)); Wc = L.width; gap = el.get("gap", 150)
        for k, (yy, ang) in enumerate(((y - gap, -5), (y + gap, 4))):
            band = hazard_band(int(Wc * 1.5), bh, (t - self.t0) * 160 * (1 if k else -1)).rotate(ang, expand=True, resample=Image.BICUBIC)
            off = (1 - pin) * Wc * (1 if k else -1); paste(L, band, Wc / 2 + off, yy, a)
        pulse = 1 + .06 * math.sin((t - self.t0) * 9); isz = el.get("icon_size", 130); ic = self.cache.setdefault("ic", icon("warning", isz, st))
        if el.get("label"):
            sp = self.cache.setdefault("lab", text_sprite(el["label"].upper(), font(st["font"], el.get("size", 70)), (255, 255, 255, 255), pill=(20, 20, 20, 225), pad=(30, 10), radius=18))
            paste(L, ic, x, y - sp.height / 2 - 8, a, (0.6 + .4 * pin) * pulse); paste(L, sp, x, y + isz / 2 + 8, a)
        else: paste(L, ic, x, y, a, (0.6 + .4 * pin) * pulse)

    def d_icon(self, L, t):
        el, st = self.el, self.st; x, y, _ = where(self.pl, el); pin, pout = env(t, self.t0, self.dur, .35, .25)
        ic = self.cache.setdefault("ic", icon(el.get("name", "check"), el.get("size", 200), st))
        paste(L, ic, x, y + (1 - pin) * 40, pin * (1 - pout), .7 + .3 * pin)
        if el.get("label"):
            sp = self.cache.setdefault("lab", glow(pad_sprite(text_sprite(el["label"].upper(), font(st["font"], el.get("label_size", 64)), hexc(st["text"])), 16), (0, 0, 0), 12, .6))
            paste(L, sp, x, y + el.get("size", 200) * .75 + (1 - pin) * 40, pin * (1 - pout))

    def d_notify(self, L, t):  # phone-style notification banner sliding down
        el, st = self.el, self.st; Wc = L.width; x, y, wmax = where(self.pl, el); pin, pout = env(t, self.t0, self.dur, .45, .3)
        if "spr" not in self.cache:
            w = int(min(wmax, 960)); h = 190; im = Image.new("RGBA", (w, h), (0, 0, 0, 0)); d = ImageDraw.Draw(im)
            d.rounded_rectangle([0, 0, w - 1, h - 1], radius=44, fill=(245, 245, 247, 240)); d.rounded_rectangle([30, 45, 130, 145], radius=24, fill=hexc(el.get("app_color", "#34C759")))
            ic = icon(el.get("icon", "bell"), 64, dict(st, accent="#FFFFFF")); im.alpha_composite(ic, (48, 63))
            d.text((156, 40), el.get("title", "Notification"), font=font("Inter-Bold", 40), fill=(20, 20, 20)); d.text((w - 120, 44), el.get("time", "now"), font=font("Inter-Regular", 32), fill=(120, 120, 120))
            d.text((156, 98), el.get("text", ""), font=font("Inter-Regular", 38), fill=(40, 40, 40))
            self.cache["spr"] = pad_sprite(im, 30)
        paste(L, self.cache["spr"], x, y - (1 - pin) * 260 - pout * 260, min(1, pin * 1.5) * (1 - pout))

    def d_card(self, L, t):  # screenshot / demo clip in a rounded card (slides up + fades in). Video is streamed, not loaded.
        el, st = self.el, self.st; x, y, wmax = where(self.pl, el); pin, pout = env(t, self.t0, self.dur, .45, .35); C = self.cache
        if "tpl" not in C:
            src = P(self.pl, self.pl["sources"][el["src"]]); maxh = el.get("h", canvas(self.pl)[1] * (.26 if canvas(self.pl)[0] < 1200 else .62))
            C["img"] = src.lower().rsplit(".", 1)[-1] in ("png", "jpg", "jpeg", "webp")
            if C["img"]: im = Image.open(src).convert("RGB"); iw, ih = im.size
            else:
                inf = next(s_ for s_ in probe(src)["streams"] if s_["codec_type"] == "video"); iw, ih = int(inf["width"]), int(inf["height"])
                for sd in inf.get("side_data_list", []) or []:
                    if abs(int(sd.get("rotation", 0))) == 90: iw, ih = ih, iw
                C["hdr"] = inf.get("color_transfer") in ("arib-std-b67", "smpte2084")
            sc = min(wmax / iw, maxh / ih); tw, th = max(2, int(iw * sc) // 2 * 2), max(2, int(ih * sc) // 2 * 2); C["wh"] = (tw, th); C["src"] = src
            r = el.get("radius", 36); m = Image.new("L", (tw, th), 0); ImageDraw.Draw(m).rounded_rectangle([0, 0, tw - 1, th - 1], radius=r, fill=255); C["mask"] = m
            tpl = Image.new("RGBA", (tw + 80, th + 80), (0, 0, 0, 0)); sm = Image.new("L", tpl.size, 0)
            ImageDraw.Draw(sm).rounded_rectangle([40, 52, 40 + tw, 52 + th], radius=r, fill=140); tpl.putalpha(sm.filter(ImageFilter.GaussianBlur(22))); C["tpl"] = tpl
            bd = Image.new("RGBA", (tw, th), (0, 0, 0, 0))
            if el.get("border", True): ImageDraw.Draw(bd).rounded_rectangle([0, 0, tw - 1, th - 1], radius=r, outline=(255, 255, 255, 200), width=4)
            C["bd"] = bd
            if C["img"]: C["still"] = self._skin(im.resize((tw, th), Image.LANCZOS))
        if C["img"]: spr = C["still"]
        else:
            fps = self.pl.get("fps", 30); i = max(0, int((t - self.t0) * fps)); tw, th = C["wh"]
            if C.get("pos") is None or i < C["pos"] or i > C["pos"] + fps * 2:  # (re)start the stream at the right point
                if C.get("proc"): C["proc"].kill()
                tm = "zscale=t=linear:npl=203,format=gbrpf32le,zscale=p=bt709,tonemap=mobius:desat=0,zscale=t=bt709:m=bt709:r=tv,format=yuv420p," if C.get("hdr") else ""
                C["proc"] = subprocess.Popen(["ffmpeg", "-v", "error", "-ss", "%.3f" % (el.get("from", 0) + i / fps), "-i", C["src"], "-vf", "%sscale=%d:%d,fps=%d" % (tm, tw, th, fps),
                                              "-f", "rawvideo", "-pix_fmt", "rgb24", "-"], stdout=subprocess.PIPE, stderr=subprocess.DEVNULL); C["pos"] = i - 1; C["last"] = None
            while C["pos"] < i:
                b = C["proc"].stdout.read(tw * th * 3)
                if len(b) < tw * th * 3: break  # clip ended: hold the last frame
                C["last"] = Image.frombytes("RGB", (tw, th), b); C["pos"] += 1
            if C["last"] is None: return
            if C.get("sk_i") != C["pos"]: C["sk"] = self._skin(C["last"]); C["sk_i"] = C["pos"]
            spr = C["sk"]
        paste(L, spr, x, y + (1 - pin) * 90, pin * (1 - pout), .92 + .08 * pin)

    def _skin(self, fr):
        C = self.cache; c = fr.convert("RGBA"); c.putalpha(C["mask"]); c.alpha_composite(C["bd"]); out = C["tpl"].copy(); out.alpha_composite(c, (40, 40)); return out

    def d_subscribe(self, L, t):
        el, st = self.el, self.st; x, y, _ = where(self.pl, el); pin, pout = env(t, self.t0, self.dur, .35, .3); k = t - self.t0
        done = k > el.get("press", 1.1); s = 1 - .08 * math.exp(-((k - el.get("press", 1.1)) * 12) ** 2)
        key = "b%d" % done
        if key not in self.cache:
            f = font("Inter-Bold", 58); txt = "SUBSCRIBED" if done else "SUBSCRIBE"
            self.cache[key] = pad_sprite(text_sprite(txt, f, (255, 255, 255, 255), pill=(110, 110, 110, 255) if done else (230, 33, 23, 255), pad=(56, 26)), 20)
        paste(L, self.cache[key], x, y, pin * (1 - pout), (0.8 + .2 * pin) * s)

    def d_title(self, L, t):  # simple static text block (chapter titles, step labels); no fancy motion
        el, st = self.el, self.st; x, y, wmax = where(self.pl, el); pin, pout = env(t, self.t0, self.dur, .3, .3)
        if "spr" not in self.cache:
            f = font(el.get("font", st["font"]), el.get("size", 72)); pill = hexc(el["pill"]) if el.get("pill") else None
            self.cache["spr"] = glow(pad_sprite(text_sprite(el["text"].upper() if el.get("upper", True) else el["text"], f, hexc(el.get("color", st["text"])), pill=pill, pad=(36, 16)), 16), (0, 0, 0), 12, .5 if not pill else .25)
        paste(L, self.cache["spr"], x, y + (1 - pin) * 24, pin * (1 - pout))

    def d_blur(self, L, t): pass  # handled on the base frame
    def d_panel(self, L, t): pass  # handled on the base frame (moves the footage down, graphics area on top)

    def d_screen(self, L, t):  # full-screen demo: dark background + phone/screenshot card + eyebrow + headline (hides the speaker)
        el, st = self.el, self.st; Wc, Hc = L.size; pin, pout = env(t, self.t0, self.dur, .35, .3); a = pin * (1 - pout)
        if "bg" not in self.cache:
            g = np.linspace(0, 1, Hc)[:, None, None]; c1 = np.array(hexc(el.get("bg", st.get("panel_bg", "#15122E")))[:3]); c2 = np.array(hexc(el.get("bg2", st.get("panel_bg2", "#2A2160")))[:3])
            bg = (c1 * (1 - g) + c2 * g).repeat(Wc, 1).astype(np.uint8); self.cache["bg"] = Image.fromarray(bg).convert("RGBA")
            sub = dict(el, type="card", t=self.t0, dur=self.dur, pos="center", y=Hc * (.56 if Wc < Hc else .55), h=Hc * (.68 if Wc < Hc else .72), w=Wc * (.8 if Wc < Hc else .5))
            self.cache["card"] = Elem(self.pl, sub, st)
            if el.get("eyebrow"): self.cache["eb"] = text_sprite(el["eyebrow"].upper(), font(st["font"], 34), hexc(st.get("eyebrow", "#E9A23B")))
            if el.get("headline"): self.cache["hl"] = glow(pad_sprite(text_sprite(el["headline"].upper(), font(st["font"], 66), hexc(st["text"])), 14), (0, 0, 0), 10, .4)
        bg = self.cache["bg"].copy(); bg.putalpha(int(255 * a)); L.alpha_composite(bg)
        self.cache["card"].d_card(L, t)
        if "eb" in self.cache: paste(L, self.cache["eb"], Wc / 2, Hc * .09, a)
        if "hl" in self.cache: paste(L, self.cache["hl"], Wc / 2, Hc * .135, a)

    def d_endcard(self, L, t):  # blurred speaker (base) + big button + sub line + optional progress bar
        el, st = self.el, self.st; Wc, Hc = L.size; x, y, _ = where(self.pl, dict(el, pos=el.get("pos", "top" if self.pl.get("platform") == "youtube_long" else "center"))); pin, pout = env(t - .25, self.t0, self.dur - .25, .4, .2); pout = pout if el.get("fade_out") else 0  # appears once the blur has started; stays fully visible to the last frame
        if "b" not in self.cache:
            bl = endcard_buttons(self.pl, el); ims = []
            for i, txt in enumerate(bl):  # one pill per button, shrunk to fit the width; the 2nd button is a lighter outline style
                size = el.get("size", 96 if Wc < 1200 else 84)
                while True:
                    f = font(st["font"], size)
                    im = pad_sprite(text_sprite(txt.upper(), f, hexc(st.get("button_text", "#FFFFFF")), pill=hexc(st.get("button", "#D9822B")) if i == 0 else hexc(st.get("button2", "#2B2B36")), pad=(50, 20), radius=24), 20)
                    if im.width <= Wc * .86 or size < 40: break
                    size = int(size * .9)
                ims.append(im)
            gap = 22; h = sum(i_.height for i_ in ims) + gap * (len(ims) - 1); w = max(i_.width for i_ in ims); b = Image.new("RGBA", (w, h), (0, 0, 0, 0)); yy = 0
            for i_ in ims: b.alpha_composite(i_, ((w - i_.width) // 2, yy)); yy += i_.height + gap
            self.cache["b"] = b
            ab = el.get("above", "LINK IN THE" if self.pl.get("platform") in ("youtube_short", "youtube_long") and not el.get("buttons") and not el.get("button") else None)
            if ab: self.cache["ab"] = glow(pad_sprite(text_sprite(ab.upper(), font(st["font"], int(el.get("size", 96 if Wc < 1200 else 84) * .6)), hexc(st["text"])), 12), (0, 0, 0), 10, .6)
            if el.get("sub"): self.cache["s"] = glow(pad_sprite(text_sprite(el["sub"].upper(), font(st["font"], 46), hexc(st["text"])), 12), (0, 0, 0), 10, .6)
            if el.get("progress"):
                lab, n, of = el["progress"]; w = int(Wc * .62); im = Image.new("RGBA", (w, 74), (0, 0, 0, 0)); d = ImageDraw.Draw(im)
                d.rounded_rectangle([0, 0, w - 1, 73], radius=16, fill=(20, 20, 26, 220)); d.text((22, 14), lab.upper(), font=font("Inter-Bold", 26), fill=(255, 255, 255))
                tx = "%d/%d" % (n, of); d.text((w - 22 - font("Inter-Bold", 26).getlength(tx), 14), tx, font=font("Inter-Bold", 26), fill=hexc(st.get("button", "#D9822B")))
                d.rounded_rectangle([22, 52, w - 22, 60], radius=4, fill=(70, 70, 80)); d.rounded_rectangle([22, 52, 22 + max(8, (w - 44) * n / of), 60], radius=4, fill=hexc(st.get("button", "#D9822B")))
                self.cache["p"] = im
        a = pin * (1 - pout); bh = self.cache["b"].height; paste(L, self.cache["b"], x, y, a, .85 + .15 * pin)
        if "ab" in self.cache: paste(L, self.cache["ab"], x, y - bh / 2 - self.cache["ab"].height / 2 + 8, a)
        if "s" in self.cache: paste(L, self.cache["s"], x, y + bh / 2 + 50, a)
        if "p" in self.cache: paste(L, self.cache["p"], x, y + bh / 2 + 130, a)

    def d_steps(self, L, t):  # numbered list; items appear at "at" times; the newest one is highlighted
        el, st = self.el, self.st; x, y, wmax = where(self.pl, dict(el, pos=el.get("pos", "right"))); items = el["items"]
        at = el.get("at") or [self.t0 + .25 * i for i in range(len(items))]; pin, pout = env(t, self.t0, self.dur, .3, .3)
        shown = [i for i in range(len(items)) if t >= at[i]]; cur = shown[-1] if shown else -1
        if el.get("title") and "ti" not in self.cache: self.cache["ti"] = text_sprite(el["title"].upper(), font(st["font"], el.get("title_size", 52)), hexc(st["text"]))
        rh = el.get("row", 78); n = len(items); top = y - (n - 1) * rh / 2
        if "ti" in self.cache: paste(L, self.cache["ti"], x, top - rh * 1.1, pin * (1 - pout))
        for i in shown:
            k = "r%d_%d" % (i, i == cur)
            if k not in self.cache:
                w = int(wmax); im = Image.new("RGBA", (w, rh - 14), (0, 0, 0, 0)); d = ImageDraw.Draw(im); hi = i == cur or el.get("all_active")
                d.rounded_rectangle([0, 0, w - 1, rh - 15], radius=(rh - 14) // 2, fill=hexc(st["accent"]) if hi else (255, 255, 255, 38))
                d.ellipse([10, 8, rh - 22, rh - 22], fill=hexc(st["accent_text"]) if hi else (255, 255, 255, 90))
                f = font("Inter-Bold", int(rh * .36)); d.text(((rh - 12) / 2 - f.getlength(str(i + 1)) / 2 + 1, rh * .14), str(i + 1), font=f, fill=hexc(st["accent"]) if hi else (20, 20, 20))
                d.text((rh, rh * .14), items[i], font=f, fill=hexc(st["accent_text"]) if hi else (235, 235, 240, 200)); self.cache[k] = im
            k2 = min(1, (t - at[i]) / .3); paste(L, self.cache[k], x + (1 - ease_out(k2)) * 40, top + i * rh, ease_out(k2) * (1 - pout))

    def d_image(self, L, t):  # logo / sticker / any PNG
        el = self.el; x, y, _ = where(self.pl, el); pin, pout = env(t, self.t0, self.dur, .3, .3)
        if "im" not in self.cache:
            im = Image.open(P(self.pl, self.pl["sources"].get(el["src"], el["src"]))).convert("RGBA"); s = el.get("size", 160) / max(im.size)
            self.cache["im"] = im.resize((int(im.width * s), int(im.height * s)), Image.LANCZOS)
        paste(L, self.cache["im"], x, y, pin * (1 - pout))

    def d_tag(self, L, t):  # small corner pill, e.g. "IPHONE AUTOMATION 7"
        el, st = self.el, self.st; pin, pout = env(t, self.t0, self.dur, .3, .3)
        sp = self.cache.setdefault("s", text_sprite(el["text"].upper(), font("Inter-ExtraBold", el.get("size", 26)), hexc(st["accent_text"]), pill=hexc(st["accent"]), pad=(20, 8)))
        pos = el.get("pos", "tl"); m = L.width * .025
        x = el.get("x", m + sp.width / 2 if pos == "tl" else L.width - m - sp.width / 2); y = el.get("y", m + sp.height / 2)
        paste(L, sp, x, y, pin * (1 - pout))

    def d_burst(self, L, t):  # fireworks / confetti particles (celebration moments)
        el, st = self.el, self.st; x, y, wmax = where(self.pl, el); k = t - self.t0; _, pout = env(t, self.t0, self.dur, .1, .4)
        if "p" not in self.cache:
            r = random.Random(el.get("seed", 5)); cols = [hexc(c) for c in el.get("colors", ["#FFD34E", "#FF6B6B", "#6BCBFF", st["accent"], "#FFFFFF"])]
            self.cache["p"] = [(r.uniform(-wmax / 2, wmax / 2), r.uniform(-200, 120), r.uniform(0, max(.1, self.dur * .5)), r.choice(cols), r.uniform(.6, 1.4)) for _ in range(el.get("count", 7))]
        d = ImageDraw.Draw(L)
        for (bx, by, t0, c, sc) in self.cache["p"]:
            u = k - t0
            if u < 0 or u > 1.6: continue
            rad = 260 * sc * ease_out(u / 1.1); a = int(255 * max(0, 1 - u / 1.6) * (1 - pout))
            for j in range(24):
                ang = 2 * math.pi * j / 24; px, py = x + bx + rad * math.cos(ang), y + by + rad * math.sin(ang) + 60 * u * u
                rr = 9 * sc * (1 - u / 2); d.ellipse([px - rr, py - rr, px + rr, py + rr], fill=c[:3] + (a,))
    def d_flash(self, L, t):  # light flash that hides a cut (colour: "#FFFFFF" white, "#FF5FA2" pink); peaks at the middle of dur
        k = (t - self.t0) / max(self.dur, .01); a = int(self.el.get("strength", 245) * min(1, max(0, 1 - abs(k - .5) / .5) * 1.25))  # place t so the middle sits on the cut
        if a: L.alpha_composite(Image.new("RGBA", L.size, hexc(self.el.get("color", "#FFFFFF"))[:3] + (a,)))

    def d_twotier(self, L, t):  # small lowercase line + one HUGE condensed word with a white-to-grey gradient (switches on the spoken word)
        el, st = self.el, self.st; x, y, wmax = where(self.pl, dict(el, pos=el.get("pos", "chest")))
        if "spr" not in self.cache:
            size = el.get("size", 230 if canvas(self.pl)[0] < 1200 else 180)
            while True:
                f = font(el.get("font", "Anton-Regular"), size); big = text_sprite(el["big"].upper() if el.get("upper", True) else el["big"], f, (255, 255, 255, 255))
                if big.width <= wmax or size < 60: break
                size = int(size * .92)
            fr = _bgc.get("curframe"); dark = el.get("dark")
            if dark is None and fr is not None:  # auto contrast: light area behind the text (white T-shirt, light wall) -> dark text
                Hc_ = fr.shape[0]; r = fr[int(max(0, y - size * .6)):int(min(Hc_, y + size * .6)), int(max(0, x - big.width / 2)):int(x + big.width / 2)]
                dark = bool(r.size and float((r[..., :3].astype(np.float32) @ np.array([.2126, .7152, .0722], np.float32)).mean()) > 150)
            a = np.asarray(big).astype(np.float32); g = np.linspace(1, el.get("fade", .45), a.shape[0])[:, None]
            if dark: a[..., :3] = (20 + (1 - g) * 70)[..., None]  # near-black, greyer toward the bottom
            else: a[..., :3] *= (.78 + .22 * g)[..., None]
            a[..., 3] *= g; big = Image.fromarray(a.clip(0, 255).astype(np.uint8)); self.cache["dark"] = dark
            sm = text_sprite(el.get("small", ""), font(el.get("small_font", "Inter-Medium"), int(size * .3)), (24, 24, 30, 245) if dark else (255, 255, 255, 240)) if el.get("small") else None
            gap = int(size * -.02); h = big.height + (sm.height + gap if sm else 0); w = max(big.width, sm.width if sm else 0)
            im = Image.new("RGBA", (w, h), (0, 0, 0, 0)); above = el.get("small_pos", "above") == "above"
            if sm: im.alpha_composite(sm, ((w - sm.width) // 2, 0 if above else big.height + gap))
            im.alpha_composite(big, ((w - big.width) // 2, sm.height + gap if (sm and above) else 0))
            self.cache["spr"] = glow(pad_sprite(im, 40), (255, 255, 255) if dark else (0, 0, 0), 22, .5 if dark else .55)
        paste(L, self.cache["spr"], x, y, 1.0)  # hard switch on the spoken word: never a frame without text between words

    def _glass(self, w, h, ox, oy, r=36):  # frosted glass panel built from the real background under it
        bg = _bgc.get("curbg"); Wc, Hc = L_size(self.pl)
        if bg is None: base = Image.new("RGB", (w, h), (60, 30, 50))
        else:
            x0, y0 = max(0, ox), max(0, oy); x1, y1 = min(Wc, ox + w), min(Hc, oy + h); base = Image.new("RGB", (w, h), (0, 0, 0))
            if x1 > x0 and y1 > y0: base.paste(Image.fromarray(np.asarray(bg)[y0:y1, x0:x1].astype(np.uint8)), (x0 - ox, y0 - oy))
        import cv2
        b = cv2.GaussianBlur(np.asarray(base).astype(np.float32), (0, 0), 18) * .78 + 255 * .12  # blur + milky lift
        tint = np.array(hexc(self.el.get("tint", "#FFFFFF"))[:3], np.float32); b = b * .9 + tint * .1
        im = Image.fromarray(b.clip(0, 255).astype(np.uint8)).convert("RGBA"); m = Image.new("L", (w, h), 0); ImageDraw.Draw(m).rounded_rectangle([0, 0, w - 1, h - 1], radius=r, fill=232); im.putalpha(m)
        d = ImageDraw.Draw(im); d.rounded_rectangle([1, 1, w - 2, h - 2], radius=r, outline=(255, 255, 255, 90), width=3)
        hl = Image.new("RGBA", (w, h), (0, 0, 0, 0)); ImageDraw.Draw(hl).rounded_rectangle([3, 3, w - 4, h // 2], radius=r, fill=(255, 255, 255, 14)); im.alpha_composite(hl)
        return im

    def d_glass(self, L, t):  # glassmorphism UI card: kind = profile | chart | player | ring | text. x,y = top-left corner; may run off the frame edge
        el, st = self.el, self.st; w, h = el.get("w", 420), el.get("h", 200); ox, oy = int(el["x"]), int(el["y"]); kind = el.get("kind", "text")
        pin, pout = env(t, self.t0, self.dur, .35, .3); k = t - self.t0
        if "g" not in self.cache or _bgc.get("curbg_dynamic"): self.cache["g"] = self._glass(w, h, ox, oy, el.get("radius", 38))
        im = self.cache["g"].copy(); d = ImageDraw.Draw(im); W_ = (255, 255, 255, 255); mute = (255, 255, 255, 170)
        if kind == "profile":
            d.text((34, h * .22), el.get("title", ""), font=font("Inter-ExtraBold", int(h * .26)), fill=W_); d.text((34, h * .56), el.get("subtitle", ""), font=font("Inter-Regular", int(h * .17)), fill=mute)
            cx = w - h * .55; cy = h * .45; rr = h * .17; d.ellipse([cx - rr, cy - rr, cx + rr, cy + rr], outline=W_, width=6); d.line([(cx + rr * .7, cy + rr * .7), (cx + rr * 1.4, cy + rr * 1.4)], fill=W_, width=7)
            if el.get("avatar"):
                av = self.cache.get("av")
                if av is None:
                    a0 = Image.open(P(self.pl, self.pl["sources"].get(el["avatar"], el["avatar"]))).convert("RGB"); s0 = min(a0.size); a0 = a0.crop(((a0.width - s0) // 2, 0, (a0.width + s0) // 2, s0)).resize((int(h * .5), int(h * .5)))
                    mk = Image.new("L", a0.size, 0); ImageDraw.Draw(mk).ellipse([0, 0, a0.width - 1, a0.height - 1], fill=255); av = a0.convert("RGBA"); av.putalpha(mk); self.cache["av"] = av
                im.alpha_composite(av, (int(w - av.width * .6), int(h * .2)))
        elif kind == "chart":
            d.text((28, 20), el.get("header", ""), font=font("Inter-Regular", 24), fill=mute)
            px0, py0, px1, py1 = 24, 64, w - 24, h - 24; d.rounded_rectangle([px0, py0, px1, py1], radius=24, fill=(250, 248, 247, 240))
            d.text((px0 + 24, py0 + 18), el.get("label", ""), font=font("Inter-ExtraBold", 34), fill=(25, 25, 25)); d.text((px0 + 24, py0 + 60), el.get("value", ""), font=font("Anton-Regular", 64), fill=hexc(el.get("color", "#C0392B")))
            bars = el.get("bars", [1, .85, .6, .35, .2, .12]); n = len(bars); bw = (px1 - px0 - 48) / n
            for i, v in enumerate(bars):
                grow = min(1, max(0, (k - .1 * i) / .5)); bh = (py1 - py0 - 170) * v * ease_out(grow)
                d.rounded_rectangle([px0 + 24 + i * bw + 6, py1 - 20 - bh, px0 + 24 + (i + 1) * bw - 6, py1 - 20], radius=8, fill=hexc(el.get("color", "#C0392B")))
        elif kind == "player":
            ic = int(h * .36); d.rounded_rectangle([30, 30, 30 + ic, 30 + ic], radius=int(ic * .25), fill=hexc(el.get("icon_color", "#E8643A")))
            c0 = (30 + ic / 2, 30 + ic / 2)
            for a_ in (0, 60, 120): rad = math.radians(a_); dx, dy = math.cos(rad) * ic * .3, math.sin(rad) * ic * .3; d.line([(c0[0] - dx, c0[1] - dy), (c0[0] + dx, c0[1] + dy)], fill=W_, width=max(4, ic // 9))
            tx = 30 + ic + 26; d.text((tx, 34), el.get("eyebrow", "NOW EDITING"), font=font("Inter-Medium", int(h * .085)), fill=mute)
            d.text((tx, 34 + h * .11), el.get("title", ""), font=font("Inter-ExtraBold", int(h * .14)), fill=W_); d.text((tx, 34 + h * .27), el.get("subtitle", ""), font=font("Inter-Regular", int(h * .1)), fill=mute)
            py = int(h * .62); p = el.get("p0", .25) + (el.get("p1", .65) - el.get("p0", .25)) * min(1, k / max(self.dur, .1))
            d.rounded_rectangle([30, py, w - 30, py + 8], radius=4, fill=(255, 255, 255, 70)); d.rounded_rectangle([30, py, 30 + (w - 60) * p, py + 8], radius=4, fill=W_)
            cy = int(h * .8); cx = w / 2; s_ = h * .07
            d.polygon([(cx - s_ * .8, cy - s_), (cx + s_ * 1.1, cy), (cx - s_ * .8, cy + s_)], fill=W_)
            for sgn in (-1, 1):
                bx = cx + sgn * w * .28
                for o in (0, 1): ox2 = bx + sgn * o * s_ * 1.1 - (s_ * .55 if sgn < 0 else 0); d.polygon([(ox2 + (s_ if sgn < 0 else 0), cy - s_ * .7), (ox2 + (0 if sgn < 0 else s_), cy), (ox2 + (s_ if sgn < 0 else 0), cy + s_ * .7)], fill=W_)
        elif kind == "ring":
            cx, cy, rr = w / 2, h * .44, min(w, h) * .3; p = el.get("p0", .2) + (el.get("p1", 1.0) - el.get("p0", .2)) * min(1, k / max(self.dur * .9, .1))
            d.ellipse([cx - rr, cy - rr, cx + rr, cy + rr], outline=(255, 255, 255, 60), width=int(rr * .16))
            d.arc([cx - rr, cy - rr, cx + rr, cy + rr], -90, -90 + 360 * p, fill=hexc(el.get("color", "#2ECC71")), width=int(rr * .16))
            f = font("Inter-ExtraBold", int(rr * .7)); tx_ = el.get("title", "4K"); d.text((cx - f.getlength(tx_) / 2, cy - rr * .42), tx_, font=f, fill=W_)
            f2 = font("Inter-Regular", int(h * .09)); s2 = el.get("subtitle", "render"); d.text((cx - f2.getlength(s2) / 2, h * .82), s2, font=f2, fill=mute)
        else:
            if el.get("title"): d.text((30, h * .25), el["title"], font=font("Inter-ExtraBold", int(h * .25)), fill=W_)
            if el.get("subtitle"): d.text((30, h * .58), el["subtitle"], font=font("Inter-Regular", int(h * .16)), fill=mute)
        a = pin * (1 - pout); drift = el.get("drift", 0) * k  # optional slow float (px per second, vertical)
        paste(L, im, ox + w / 2, oy + h / 2 - drift, a, .96 + .04 * pin)

    def d_counter(self, L, t):  # tiny live counter, e.g. "render 12%" -> "render 100%"
        el = self.el; k = min(1, (t - self.t0) / max(self.dur * el.get("finish", .95), .1)); v = el.get("v0", 0) + (el.get("v1", 100) - el.get("v0", 0)) * k
        txt = el.get("fmt", "render %d%%") % v; f = font("Inter-Medium", el.get("size", 26)); x, y = el.get("x", 40), el.get("y", 40)
        sp = text_sprite(txt, f, (255, 255, 255, 220)); L.alpha_composite(sp, (int(x), int(y)))

    def d_split(self, L, t):  # split screen: media on the top part (cover), thin white divider; the speaker shows in the bottom part
        el = self.el; Wc, Hc = L.size; th = int(Hc * el.get("ratio", .45)); C = self.cache
        if "card" not in C: C["card"] = Elem(self.pl, dict(el, type="card", border=False, radius=0, w=Wc * 4, h=th * 4, pos="center"), self.st)
        cd = C["card"]; cd.d_card  # reuse the streamed/HDR-aware loader
        if "tpl" not in cd.cache: cd.d_card(Image.new("RGBA", L.size), t)
        top = Image.new("RGBA", (Wc, th), hexc(el.get("bg", "#0D0D12")))
        src = cd.cache.get("still") if cd.cache.get("img") else cd.cache.get("sk")
        if not cd.cache.get("img"): cd.d_card(Image.new("RGBA", L.size), t); src = cd.cache.get("sk")
        if src is not None:
            fr = src.crop((40, 40, src.width - 40, src.height - 40)); z = 1.0
            for zt, zs in el.get("zoom", []):  # [[t, scale], ...] eased between keyframes (e.g. zoom into a button)
                if t >= zt: z = zs
            zk = el.get("zoom", []); 
            if len(zk) >= 2:
                for (t0_, s0_), (t1_, s1_) in zip(zk, zk[1:]):
                    if t0_ <= t <= t1_: z = s0_ + (s1_ - s0_) * ease_out((t - t0_) / max(t1_ - t0_, .01))
            sc = max(Wc / fr.width, th / fr.height) * z; fr = fr.resize((int(fr.width * sc), int(fr.height * sc)), Image.LANCZOS)
            fx, fy = el.get("focus", [.5, .5]); l_ = int(np.clip(fr.width * fx - Wc / 2, 0, fr.width - Wc)); t_ = int(np.clip(fr.height * fy - th / 2, 0, fr.height - th))
            top.alpha_composite(fr.crop((l_, t_, l_ + Wc, t_ + th)).convert("RGBA"))
        L.alpha_composite(top, (0, 0)); ImageDraw.Draw(L).rectangle([0, th - 3, Wc, th + 3], fill=(255, 255, 255, 235))

# ---------------------------------------------------------------- captions
def words_cmd(pl):
    _, info, words, lines = transcribe(W(pl, "voice.wav"))
    json.dump({"language": info.language, "words": words, "lines": lines}, open(W(pl, "words.json"), "w", encoding="utf-8"), ensure_ascii=False, indent=1)
    print("words.json:", len(words), "words, language", info.language)
    for l in lines: print("[%6.2f-%6.2f] %s" % (l["s"], l["e"], l["text"]))

def retext(pl, txt):
    """Rewrite caption words (spelling fixes, chosen language/script, translation) and keep them in sync.
    txt: one line per transcript line in work/words.json ("lines"), same order. Words are spread over the real speaking time of that line."""
    d = json.load(open(W(pl, "words.json"), encoding="utf-8")); new_lines = [l.strip() for l in open(txt, encoding="utf-8").read().splitlines()]
    new_lines = [l for l in new_lines if l]
    if len(new_lines) != len(d["lines"]): raise SystemExit("need %d lines (one per transcript line), got %d" % (len(d["lines"]), len(new_lines)))
    out = []
    for ln, text in zip(d["lines"], new_lines):
        ow = [w for w in d["words"] if w["s"] >= ln["s"] - .05 and w["e"] <= ln["e"] + .05] or [{"s": ln["s"], "e": ln["e"]}]
        spans = [(w["s"], w["e"]) for w in ow]; tot = sum(b - a for a, b in spans) or 1e-3; nw = text.split(); L = sum(len(w) + 1 for w in nw)
        def at(x):  # x in 0..1 of speaking time -> real time
            r = x * tot
            for a, b in spans:
                if r <= b - a: return a + r
                r -= b - a
            return spans[-1][1]
        acc = 0
        for w in nw:
            s0 = at(acc / L); acc += len(w) + 1; out.append({"w": w, "s": round(s0, 3), "e": round(at(acc / L), 3)})
    d["words_original"] = d.get("words_original", d["words"]); d["words"] = out
    json.dump(d, open(W(pl, "words.json"), "w", encoding="utf-8"), ensure_ascii=False, indent=1); print("captions retexted:", len(out), "words")

def caption_words(pl):
    cp = pl.get("captions") or {}
    if not cp.get("on", True): return []
    f = P(pl, cp["words_file"]) if cp.get("words_file") else W(pl, "words.json")
    if not os.path.exists(f): return []
    d = json.load(open(f, encoding="utf-8")); d = d["words"] if isinstance(d, dict) else d
    return [{"w": w["w"].strip(), "s": float(w["s"]), "e": max(float(w["e"]), float(w["s"]) + .08)} for w in d if w["w"].strip()]
def caption_groups(words, maxw=3, maxgap=.45):
    g, cur = [], []
    for w in words:
        if cur and (len(cur) >= maxw or w["s"] - cur[-1]["e"] > maxgap or cur[-1]["w"][-1:] in ".?!,"): g.append(cur); cur = []
        cur.append(w)
    if cur: g.append(cur)
    return g

class Captions:
    def __init__(self, pl, st):
        cp = pl.get("captions") or {}; self.pl, self.st, self.cp = pl, st, cp; self.on = cp.get("on", True)
        self.groups = caption_groups(caption_words(pl), cp.get("max_words", 3)) if self.on else []; self.cache = {}
    def draw(self, L, t, hide=False, hb=None):
        if not self.on or hide: return
        g = next((g for g in self.groups if g[0]["s"] - .05 <= t <= g[-1]["e"] + .15), None)
        if not g: return
        x, y, wmax = regions(self.pl)[self.cp.get("pos", "caption")]; size = self.cp.get("size", 76 if L.width < 1200 else 60)
        upper = self.cp.get("upper", True); hi = next((i for i, w in enumerate(g) if w["s"] <= t <= w["e"] + .05), -1)
        key = (id(g), hi)
        if key not in self.cache:
            f = font(self.st["caption_font"], size); parts = []
            for i, w in enumerate(g):
                tx = w["w"].upper() if upper else w["w"]; col = hexc(self.st["caption_hi"]) if i == hi else (255, 255, 255, 255)
                parts.append(text_sprite(tx, f, col, stroke=max(4, size // 14), stroke_fill=(0, 0, 0, 255)))
            gap = int(size * .28); lw = sum(p.width for p in parts) + gap * (len(parts) - 1); lh = max(p.height for p in parts)
            im = Image.new("RGBA", (lw, lh), (0, 0, 0, 0)); cx = 0
            for p in parts: im.alpha_composite(p, (cx, 0)); cx += p.width + gap
            if im.width > wmax: im = im.resize((int(wmax), int(im.height * wmax / im.width)), Image.LANCZOS)
            self.cache[key] = im
        im = self.cache[key]
        if hb and not self.cp.get("fixed"):  # never over the face: move below the chin, else above the head
            _, top, chin = hb
            if y + im.height / 2 > top - 30 and y - im.height / 2 < chin + 30:
                if chin + 40 + im.height > L.height * .93: return  # no room below the chin: skip rather than jump above the head
                y = chin + 40 + im.height / 2
        k = min(1, (t - g[0]["s"] + .05) / .12); paste(L, im, x, y + (1 - k) * 12, 1, .96 + .04 * k)

# ---------------------------------------------------------------- compositor
def head_box(a):
    """(x_center, head_top, chin) from the person matte. Chin = the neck (narrowest row after the widest part of the head)."""
    m = a[::4, ::4] > 128; w = m.sum(1); rows = np.where(w > 2)[0]
    if len(rows) < 10: return None
    top = rows[0]; run = 0; peak_r = top
    for r in range(top, rows[-1]):
        if w[r] > run: run, peak_r = w[r], r
        elif w[r] < .85 * run: break
    win = w[peak_r:peak_r + int(run * 1.0) + 1]
    neck = peak_r + int(np.argmin(win)) if len(win) > 3 and win.min() < .9 * run else top + int(run * 1.35)
    xs = np.where(m[peak_r])[0]; xc = int(xs.mean() * 4) if len(xs) else a.shape[1] // 2
    return (xc, int(top * 4), int(neck * 4))

def shift_down(img, dy, fill=0):
    if dy <= 0: return img
    out = np.empty_like(img); out[:dy] = fill; out[dy:] = img[:img.shape[0] - dy]; return out

_bgc = {}
def stage_bg(pl, base):
    sg = pl["stage"]; Wc, Hc = canvas(pl)
    if sg.get("bg_image"):
        if "img" not in _bgc:
            im = Image.open(P(pl, sg["bg_image"])).convert("RGB"); sc = max(Wc / im.width, Hc / im.height)  # cover the frame, no stretching
            im = im.resize((round(im.width * sc), round(im.height * sc)), Image.LANCZOS); l, t_ = (im.width - Wc) // 2, (im.height - Hc) // 2
            im = im.crop((l, t_, l + Wc, t_ + Hc))
            if sg.get("bg_blur", 2.5): im = im.filter(ImageFilter.GaussianBlur(sg.get("bg_blur", 2.5)))  # slight depth of field: speaker in focus, room softer
            _bgc["img"] = np.asarray(im)
        return _bgc["img"]
    if sg.get("bg_from_footage", "bg" not in sg and "bg_image" not in sg):  # the footage's own room, heavily blurred + tinted (background only)
        import cv2; sm = cv2.resize(base, (Wc // 8, Hc // 8), interpolation=cv2.INTER_AREA); sm = cv2.GaussianBlur(sm, (0, 0), 6)
        tint = np.array(hexc(sg.get("tint", "#1E1A4A"))[:3], np.float32); k = sg.get("tint_amount", .62)
        return cv2.resize((sm * (1 - k) + tint * k).astype(np.uint8), (Wc, Hc), interpolation=cv2.INTER_LINEAR)
    if "flat" not in _bgc:
        bg1, bg2 = sg.get("bg", "auto"), sg.get("bg2")
        if bg1 == "auto":  # contrast with the clothes: light top -> deep navy/violet, dark top -> lighter slate, colourful -> deep neutral
            bg1, bg2 = auto_palette(base, _bgc.get("alpha0"))
        g = np.linspace(0, 1, Hc)[:, None, None]; c1 = np.array(hexc(bg1)[:3], np.float32); c2 = np.array(hexc(bg2 or bg1)[:3], np.float32)
        img = (c1 * (1 - g) + c2 * g).repeat(Wc, 1)
        if sg.get("glow", True):  # soft light behind the speaker so the cutout doesn't look pasted on
            yy, xx = np.mgrid[0:Hc, 0:Wc].astype(np.float32); cx, cy = Wc * sg.get("x", .5), Hc * sg.get("glow_y", .42)
            r = np.sqrt(((xx - cx) / (Wc * .55)) ** 2 + ((yy - cy) / (Hc * .45)) ** 2); k = np.clip(1 - r, 0, 1) ** 2 * sg.get("glow_amount", .35)
            gc = np.array(hexc(sg.get("glow_color", "#3D3296"))[:3], np.float32); img = img * (1 - k[..., None]) + gc * k[..., None]
            img *= (1 - .35 * np.clip(r - .6, 0, 1))[..., None]  # gentle vignette at the edges
        _bgc["flat"] = np.clip(img, 0, 255).astype(np.uint8)
    return _bgc["flat"]

def auto_palette(base, alpha):
    """pick a dark, good-looking background that contrasts with the speaker's top"""
    hb = head_box(alpha) if alpha is not None else None
    if hb is None: return "#15122E", "#2A2160"
    _, top, chin = hb; Hc = base.shape[0]; y0, y1 = min(Hc - 2, chin + 40), min(Hc, chin + 400)
    m = alpha[y0:y1] > 200; px = base[y0:y1][m]
    if len(px) < 500: return "#15122E", "#2A2160"
    c = np.median(px, 0); lum = .2126 * c[0] + .7152 * c[1] + .0722 * c[2]; sat = (c.max() - c.min()) / max(1, c.max())
    if lum > 170: return "#12102A", "#2B2266"          # white / light top: deep navy -> violet
    if lum < 70: return "#3B4A6B", "#5C6F94"           # black / dark top: lighter slate blue
    if sat > .35: return "#151518", "#2C2C34"          # strong colour: deep neutral charcoal
    return "#10233A", "#1E4466"                         # mid grey/other: deep teal-blue

def seg_index(pl, t):
    acc = 0.0
    for i, (a, b) in enumerate(segments(pl)):
        acc += b - a
        if t < acc: return i
    return len(segments(pl)) - 1

def take_edges(pl, k):
    """Does the speaker touch the left/right side of the raw frame anywhere in take k? Scanned once from the whole cutout."""
    if "edges" not in _bgc:
        f = W(pl, "edges.json")
        if os.path.exists(f) and os.path.getmtime(f) >= os.path.getmtime(W(pl, "alpha.mkv")): _bgc["edges"] = json.load(open(f))
        else:
            Wc, Hc = canvas(pl); fps = pl.get("fps", 30); w, h = Wc // 8, Hc // 8; bounds = np.cumsum([0] + [b - a for a, b in segments(pl)])
            res = [[0, 0] for _ in segments(pl)]
            p = subprocess.run(["ffmpeg", "-v", "error", "-i", W(pl, "alpha.mkv"), "-vf", "scale=%d:%d" % (w, h), "-f", "rawvideo", "-pix_fmt", "gray", "-"], capture_output=True).stdout
            for i in range(len(p) // (w * h)):
                a = np.frombuffer(p[i * w * h:(i + 1) * w * h], np.uint8).reshape(h, w); k_ = min(len(res) - 1, int(np.searchsorted(bounds, i / fps, "right")) - 1)
                res[k_][0] |= int((a[:, 0] > 128).mean() > .03); res[k_][1] |= int((a[:, -1] > 128).mean() > .03)
            _bgc["edges"] = res; json.dump(res, open(f, "w"))
    return _bgc["edges"][k]

def place_person(pl, base, alpha, t=0.0):
    """stage mode: the speaker's own pixels (no filter) scaled/moved onto the stage, optional white rim"""
    import cv2; sg = pl["stage"]; Wc, Hc = canvas(pl); s = sg.get("scale", 1.0)
    w, h = int(Wc * s), int(Hc * s); fg = cv2.resize(base, (w, h), interpolation=cv2.INTER_AREA) if s != 1 else base; fa = cv2.resize(alpha, (w, h)) if s != 1 else alpha
    ox = int(Wc * sg.get("x", .5) - w / 2); oy = int(Hc * sg.get("y_bottom", 1.0) - h)
    if sg.get("center", True):  # put the PERSON (not the frame) at stage x; measured once so he doesn't drift
        key = "cx%d" % seg_index(pl, t)  # measured once per take, so the speaker is centred but doesn't drift
        if key not in _bgc:
            hb = head_box(alpha); _bgc[key] = hb[0] if hb else Wc / 2
        ox = int(Wc * sg.get("x", .5) - _bgc[key] * s); _bgc["last_ox"] = ox
        tl, tr = take_edges(pl, seg_index(pl, t))  # decided once per take (never per frame), so the speaker never slides left/right
        if tl: ox = min(ox, 0) if w >= Wc else 0
        if tr: ox = max(ox, Wc - w)
        _bgc["last_ox"] = ox
    F = np.zeros((Hc, Wc, 3), np.uint8); A = np.zeros((Hc, Wc), np.uint8)
    x0, y0, x1, y1 = max(0, ox), max(0, oy), min(Wc, ox + w), min(Hc, oy + h)
    if x1 > x0 and y1 > y0: F[y0:y1, x0:x1] = fg[y0 - oy:y1 - oy, x0 - ox:x1 - ox]; A[y0:y1, x0:x1] = fa[y0 - oy:y1 - oy, x0 - ox:x1 - ox]
    if sg.get("outline", "#FFFFFF"):  # white rim by default so the speaker never blends into the background ("outline": false turns it off)
        k = int(sg.get("outline_px", 6)); rim = cv2.dilate((A > 110).astype(np.uint8) * 255, cv2.getStructuringElement(cv2.MORPH_ELLIPSE, (2 * k + 1, 2 * k + 1)))
        rim = cv2.GaussianBlur(rim, (0, 0), 1.2); col = np.array(hexc(sg.get("outline", "#FFFFFF"))[:3], np.uint8)
        F = np.where((A[..., None] > 0), F, col).astype(np.uint8); A = np.maximum(A, rim)
    elif sg.get("clean_edge", True):  # keep the soft edge (hair), but remove the old wall's colour from the see-through edge pixels
        F = unmix(F, A)
    return F, A

def unmix(F, A):
    """Edge decontamination: in half-transparent edge pixels, subtract the original wall colour so no halo shows on the new background.
    Fully opaque pixels (face, body) are left exactly as recorded."""
    import cv2
    a = A.astype(np.float32) / 255; edge = (a > .02) & (a < .97)
    if not edge.any(): return F
    sm = 4; Fs = cv2.resize(F, (F.shape[1] // sm, F.shape[0] // sm), interpolation=cv2.INTER_AREA).astype(np.float32)
    ms = cv2.resize((a < .05).astype(np.float32), (Fs.shape[1], Fs.shape[0]), interpolation=cv2.INTER_AREA)
    num = cv2.GaussianBlur(Fs * ms[..., None], (0, 0), 12); den = cv2.GaussianBlur(ms, (0, 0), 12)[..., None] + 1e-4
    B = cv2.resize(num / den, (F.shape[1], F.shape[0]), interpolation=cv2.INTER_LINEAR)  # estimated wall colour behind each edge pixel
    out = F.astype(np.float32); ae = np.maximum(a, .15)[..., None]
    un = np.clip((out - (1 - ae) * B) / ae, 0, 255); out[edge] = un[edge]
    return out.astype(np.uint8)

def panel_img(pl, el, Wc, ph):
    st = pl["_st"]; g = np.linspace(0, 1, ph)[:, None, None]
    c1 = np.array(hexc(el.get("bg", st.get("panel_bg", "#15122E")))[:3]); c2 = np.array(hexc(el.get("bg2", st.get("panel_bg2", "#2A2160")))[:3])
    return (c1 * (1 - g) + c2 * g).repeat(Wc, 1).astype(np.float32)

def compose(pl, base, alpha, t, elems, caps, warn=None):
    Wc, Hc = canvas(pl); st = pl["_st"]; import cv2
    act = [e for e in elems if e.alive(t)]
    for e in act:  # privacy blurs on the footage itself
        if e.el["type"] == "blur":
            x0, y0, w, h = [int(v) for v in (e.el["x"], e.el["y"], e.el["w"], e.el["h"])]
            base = base.copy(); base[y0:y0 + h, x0:x0 + w] = cv2.GaussianBlur(base[y0:y0 + h, x0:x0 + w], (0, 0), 25)
    if pl.get("stage") and alpha is not None:
        _bgc.setdefault("alpha0", alpha); bg = stage_bg(pl, base); g = person_gamma(pl, base, alpha, t); fg, fa = place_person(pl, light(base, g), alpha, t)
        pan = next((e for e in act if e.el["type"] == "panel"), None); _bgc["last_dy"] = 0
        spl = next((e for e in act if e.el["type"] == "split"), None)
        if spl is not None:  # a split is a new shot (hidden by a cut/flash): place the speaker under the divider at once, no movement
            if "dy" not in spl.cache: hb = head_box(fa); spl.cache["dy"] = int(np.clip(Hc * spl.el.get("ratio", .45) + spl.el.get("head_gap", 60) - hb[1], 0, Hc * .6)) if hb else 0
            fg = shift_down(fg, spl.cache["dy"]); fa = shift_down(fa, spl.cache["dy"]); _bgc["last_dy"] = spl.cache["dy"]
        if pan is not None and pan.el.get("move", False):  # on a stage the panel is just room on top: move the speaker down so graphics fit above the head
            pin, pout = env(t, pan.t0, pan.dur, .45, .45); k = pin * (1 - pout); ph_full = int(Hc * pan.el.get("height", .40))
            if "dy" not in pan.cache:
                hb = head_box(fa); pan.cache["dy"] = int(Hc * pan.el["shift"]) if "shift" in pan.el else (int(np.clip(ph_full + 110 - hb[1], 0, Hc * .5)) if hb else int(Hc * .3))
            dy = int(pan.cache["dy"] * k); fg = shift_down(fg, dy); fa = shift_down(fa, dy); _bgc["last_dy"] = dy
    else:
        g = person_gamma(pl, base, alpha, t); bg, fg, fa = base, (light(base, g) if g < .999 else base), alpha; _bgc["last_dy"] = 0
        pan = next((e for e in act if e.el["type"] == "panel"), None)
        if pan is not None:  # split layout: footage slides down, graphics panel on top with a soft (no hard line) edge
            pin, pout = env(t, pan.t0, pan.dur, .45, .45); k = pin * (1 - pout); el = pan.el
            ph_full = int(Hc * el.get("height", .40))
            if "dy" not in pan.cache:  # auto: drop the footage just enough that the head starts below the panel
                hb = head_box(alpha) if alpha is not None else None
                pan.cache["dy"] = (int(Hc * el["shift"]) if "shift" in el else (int(np.clip(ph_full + 110 - hb[1], 0, Hc * .5)) if hb else int(Hc * .3))) if el.get("move", False) else 0
            dy = int(pan.cache["dy"] * k); ph = int(ph_full * k); fe = int(el.get("feather", 140)); _bgc["last_dy"] = dy  # default: the speaker stays put, the panel goes BEHIND them
            fg = shift_down(fg, dy); fa = shift_down(alpha, dy) if alpha is not None else None
            if ph > 2:
                P_ = panel_img(pl, el, Wc, ph + fe); m = np.ones((ph + fe, 1, 1), np.float32); m[ph:] = np.linspace(1, 0, fe)[:, None, None]
                bg = shift_down(base, dy).copy(); region = bg[:ph + fe].astype(np.float32); bg[:ph + fe] = (region * (1 - m) + P_ * m).astype(np.uint8)
                if fa is not None and el.get("move", False): fa = fa.copy(); fa[:ph] = 0  # moved layout: panel covers the top; otherwise the speaker stays in front of it
            else: bg = shift_down(base, dy)
    back = [e for e in act if e.behind and e.el["type"] not in ("blur", "panel")] if fa is not None else []
    front = [e for e in act if e not in back and e.el["type"] not in ("blur", "panel")]
    comp = bg.astype(np.float32); _bgc["curbg"] = bg; _bgc["curbg_dynamic"] = not pl.get("stage")
    if back:
        L = Image.new("RGBA", (Wc, Hc), (0, 0, 0, 0))
        for e in back: e.draw(L, t)
        la = np.asarray(L, dtype=np.float32); a = la[..., 3:4] / 255; comp = comp * (1 - a) + la[..., :3] * a
        if warn is not None and any(e.el["type"] != "burst" for e in back):  # sparkles are meant to sit behind the speaker
            vis = la[..., 3] > 120
            if vis.sum() > 500 and (vis & (fa > 128)).sum() / vis.sum() > .35: warn.append(("hidden", round(t, 2)))
    if fa is not None and (back or fg is not bg):
        pa = fa.astype(np.float32)[..., None] / 255; comp = comp * (1 - pa) + fg.astype(np.float32) * pa
    out = comp.astype(np.uint8)
    ec = next((e for e in act if e.el["type"] == "endcard"), None)
    if ec is not None:  # front graphics (split screen, labels) go under the blur together with the speaker
        L0 = Image.new("RGBA", (Wc, Hc), (0, 0, 0, 0))
        for e in front:
            if e is not ec and e.el["type"] != "flash": e.draw(L0, t)
        o0 = Image.fromarray(out).convert("RGBA"); o0.alpha_composite(L0); out = np.asarray(o0.convert("RGB")); front = [e for e in front if e is ec or e.el["type"] == "flash"]
        k = ease_out((t - ec.t0) / .5); sm = cv2.GaussianBlur(cv2.resize(out, (Wc // 6, Hc // 6)), (0, 0), 4); sm = cv2.resize(sm, (Wc, Hc))
        out = (out * (1 - k) + (sm * .55) * k).astype(np.uint8)
    _bgc["curframe"] = out; L = Image.new("RGBA", (Wc, Hc), (0, 0, 0, 0))
    for e in front: e.draw(L, t)
    caps.draw(L, t, hide=any(e.el.get("hide_captions", e.el["type"] in ("screen", "endcard") or (e.el["type"] in ("kinetic", "title", "steps") and e.el.get("pos") in ("chest", "lower", "caption", "bottom"))) for e in act), hb=head_box(fa) if fa is not None else None)
    if warn is not None and fa is not None and ec is None and not any(e.el["type"] in ("screen", "flash", "split") for e in act):  # QA: graphics over the face?
        hb = head_box(fa)
        if hb:
            fa_ = np.asarray(L)[..., 3]; x, t0, t1 = hb; r = fa_[t0:t1, max(0, x - 160):x + 160]
            if r.size and (r > 120).mean() > .03: warn.append(("face", round(t, 2)))
    fl = Image.fromarray(out).convert("RGBA"); fl.alpha_composite(L); return np.asarray(fl.convert("RGB"))

def setup_plan(pl):
    st = dict(STYLE); st.update(pl.get("style", {})); pl["_st"] = st
    return [Elem(pl, e, st) for e in sorted(pl.get("elements", []), key=lambda e: (e["type"] == "flash", e["type"] == "endcard", e["t"]))], Captions(pl, st)

def frame_at(pl, t):
    """footage + cutout at time t, frame-exact (same frame the renderer uses at that time)"""
    Wc, Hc = canvas(pl); fps = pl.get("fps", 30); f = int(round(t * fps))
    def grab(path, fmt, ch):
        sk = ["-ss", "%.4f" % ((f - .25) / fps)] if f > 0 else []
        b = subprocess.run(["ffmpeg", "-v", "error"] + sk + ["-i", path, "-frames:v", "1", "-f", "rawvideo", "-pix_fmt", fmt, "-"], capture_output=True, check=True).stdout
        return np.frombuffer(b, np.uint8).reshape((Hc, Wc, ch) if ch > 1 else (Hc, Wc))
    base = grab(W(pl, "main_cut.mp4"), "rgb24", 3); al = grab(W(pl, "alpha.mkv"), "gray", 1) if os.path.exists(W(pl, "alpha.mkv")) else None
    return base, al

def cmd_frame(pl, t, out):
    elems, caps = setup_plan(pl); fps = pl.get("fps", 30); t = round(t * fps) / fps; prime(pl, elems, caps, t)
    base, al = frame_at(pl, t); warn = []
    img = compose(pl, base, al, t, elems, caps, warn); Image.fromarray(img).save(out, quality=92)
    hb = head_box(al) if al is not None else None
    if hb: print("speaker head: x=%d top=%d chin~%d (keep front graphics above top-40 or below chin+40)" % hb)
    sf = W(pl, "style_frames.json"); lst = json.load(open(sf)) if os.path.exists(sf) else []
    lst = [e for e in lst if e["path"] != os.path.abspath(out)] + [{"t": t, "path": os.path.abspath(out)}]; json.dump(lst, open(sf, "w"), indent=1)
    print("frame:", out, "| WARN", warn if warn else "", "| logged as an approval frame (QA compares the final against it)")

def prime(pl, elems, caps, t0):
    """Rebuild the per-take / per-element state a full render would have at t0 (speaker centre + light per take, auto background,
    panel/split placement, text colour decisions), so a part rendered from t0 is identical to the same frames of a full render."""
    if t0 <= 0: return
    fps = pl.get("fps", 30); f0 = int(round(t0 * fps)); fr = set([0])
    acc = 0.0
    for a, b in segments(pl):
        k = int(math.ceil(acc * fps - 1e-6))
        if k < f0: fr.add(k)
        acc += b - a
    for e in elems:
        if e.t0 * fps < f0 and f0 < (e.t0 + e.dur) * fps:
            k = int(math.ceil(e.t0 * fps - 1e-6)); fr.update([max(0, k - 1), k])
    for k in sorted(fr):
        if k >= f0: continue
        base, al = frame_at(pl, k / fps); compose(pl, base, al, k / fps, elems, caps, None)

def cmd_sheet(pl, n=12):
    Wc, Hc = canvas(pl); d = out_dur(pl); tiles = []
    for i in range(n):
        t = d * (i + .5) / n; base, _ = frame_at(pl, t); im = Image.fromarray(base); im.thumbnail((240, 240)); dr = ImageDraw.Draw(im)
        dr.rectangle([0, 0, 70, 26], fill=(0, 0, 0)); dr.text((4, 4), "%.1fs" % t, fill=(255, 255, 255), font=font("Inter-Bold", 18)); tiles.append(im)
    cols = 6 if Wc < Hc else 4; tw, th = tiles[0].size; rows = math.ceil(n / cols); sheet = Image.new("RGB", (cols * tw, rows * th), (0, 0, 0))
    for i, im in enumerate(tiles): sheet.paste(im, ((i % cols) * tw, (i // cols) * th))
    sheet.save(W(pl, "contact_sheet.jpg"), quality=80); print("sheet:", W(pl, "contact_sheet.jpg"))

# ---------------------------------------------------------------- audio: synth SFX + music bed (royalty-free, generated here)
SR = 48000
def _env(n, a=.005, r=.2):
    t = np.arange(n) / SR; return np.minimum(1, t / max(a, 1e-4)) * np.exp(-t / max(r, 1e-4))
def sfx(name):
    rnd = np.random.default_rng(7)
    if name == "whoosh":
        n = int(SR * .55); x = rnd.standard_normal(n); t = np.arange(n) / SR; import scipy.signal as ss
        y = np.zeros(n);
        for i in range(0, n, 2400):
            f = 300 + 3500 * (i / n); b, a = ss.butter(2, [max(50, f * .6) / (SR / 2), min(.99, f * 1.4 / (SR / 2))], "band"); y[i:i + 2400] = ss.lfilter(b, a, x[i:i + 2400])
        return y * np.sin(np.pi * t / t[-1]) ** 2 * .5
    if name == "pop": n = int(SR * .12); t = np.arange(n) / SR; return np.sin(2 * np.pi * (900 - 4000 * t) * t) * _env(n, .001, .03) * .6
    if name in ("ding", "ping"):
        n = int(SR * (1.2 if name == "ding" else .7)); t = np.arange(n) / SR; f = 1318 if name == "ding" else 1760
        return (np.sin(2 * np.pi * f * t) + .4 * np.sin(2 * np.pi * f * 2.01 * t)) * _env(n, .002, .25 if name == "ding" else .12) * .35
    if name == "alert":
        n = int(SR * .9); t = np.arange(n) / SR; f = np.where((t * 4).astype(int) % 2 == 0, 880, 660)
        return np.sign(np.sin(2 * np.pi * f * t)) * .12 * np.minimum(1, (n - np.arange(n)) / (SR * .1))
    if name == "click": n = int(SR * .03); return rnd.standard_normal(n) * _env(n, .0005, .004) * .5
    if name == "rise":
        n = int(SR * .8); t = np.arange(n) / SR; return np.sin(2 * np.pi * (200 * t + 600 * t * t)) * (t / t[-1]) ** 2 * .25
    if name == "boom":
        n = int(SR * 1.0); t = np.arange(n) / SR; return np.sin(2 * np.pi * (70 - 30 * t) * t) * _env(n, .002, .35) * .9
    raise SystemExit("unknown sfx " + name)

def music_bed(dur, bpm=88, seed=3, mood="calm"):
    rnd = np.random.default_rng(seed); n = int(SR * dur); y = np.zeros((n, 2)); beat = 60 / bpm; bar = beat * 4
    prog = {"calm": [(57, 60, 64), (53, 57, 60), (48, 52, 55), (55, 59, 62)], "tense": [(52, 55, 59), (48, 52, 55), (50, 53, 57), (47, 50, 54)],
            "upbeat": [(48, 52, 55), (55, 59, 62), (57, 60, 64), (53, 57, 60)]}[mood]
    hz = lambda m: 440 * 2 ** ((m - 69) / 12); k = 0; t0 = 0.0
    while t0 < dur:
        ch = prog[k % 4]; m = int(SR * bar); i0 = int(SR * t0); tt = np.arange(m) / SR; seg = np.zeros(m)
        for note in ch:
            for det in (-.08, .08): seg += np.sin(2 * np.pi * hz(note) * (1 + det / 100) * tt) * .05
        seg += np.sin(2 * np.pi * hz(ch[0] - 24) * tt) * .08
        seg *= np.minimum(1, tt / .4) * np.minimum(1, (bar - tt) / .3)
        e = min(n, i0 + m); y[i0:e, 0] += seg[:e - i0]; y[i0:e, 1] += seg[:e - i0]
        for b in range(4):
            j = int(SR * (t0 + b * beat))
            if j >= n: break
            kk = sfx("boom")[:int(SR * .25)] * .35 * (1 if b % 2 == 0 else .6); e2 = min(n, j + len(kk)); y[j:e2] += kk[:e2 - j, None]
            hh = rnd.standard_normal(int(SR * .04)) * _env(int(SR * .04), .0005, .01) * .05; j2 = int(SR * (t0 + b * beat + beat / 2))
            if j2 < n: e3 = min(n, j2 + len(hh)); y[j2:e3] += hh[:e3 - j2, None]
        t0 += bar; k += 1
    y *= np.minimum(1, np.minimum(np.arange(n), n - np.arange(n)) / (SR * 1.5))[:, None]; return y / (np.abs(y).max() + 1e-9) * .5

def wav(path, y):
    y = np.clip(y, -1, 1); y = y if y.ndim == 2 else np.stack([y, y], 1)
    import wave
    with wave.open(path, "wb") as f: f.setnchannels(2); f.setsampwidth(2); f.setframerate(SR); f.writeframes((y * 32767).astype(np.int16).tobytes())

def read_wav(path):
    import wave
    with wave.open(path) as wf: y = np.frombuffer(wf.readframes(wf.getnframes()), np.int16).astype(np.float32) / 32768; ch = wf.getnchannels()
    return y.reshape(-1, ch).mean(1)
def rms_db(x, win=SR // 10, hop=SR // 100):
    """short-term level (dBFS) in sliding windows (100 ms, 10 ms hop)"""
    if len(x) < win: x = np.pad(x, (0, win - len(x)))
    c = np.concatenate([[0], np.cumsum(x.astype(np.float64) ** 2)]); i = np.arange(0, len(x) - win + 1, hop)
    return 10 * np.log10((c[i + win] - c[i]) / win + 1e-12)
def voice_level_db(v):
    """typical speaking level: median 100 ms level of the frames where the person is talking"""
    r = rms_db(v); s_ = r[(r > -45) & (r > r.max() - 30)]
    return float(np.median(s_)) if len(s_) else -30.0
def measure_loudness(path):
    r = subprocess.run(["ffmpeg", "-v", "info", "-i", path, "-af", "ebur128=peak=true", "-f", "null", "-"], capture_output=True, text=True).stderr
    lufs = [l for l in r.splitlines() if l.strip().startswith("I:")]; peak = [l for l in r.splitlines() if l.strip().startswith("Peak:")]
    return (float(lufs[-1].split()[1]) if lufs else None), (float(peak[-1].split()[1]) if peak else None)
TRANSITION_SFX = ("whoosh", "rise", "click", "boom")

def mix_audio(pl):
    """voice exactly as recorded + sound effects set RELATIVE to the voice (their loudest 100 ms is >= 6 dB under the typical speaking level)
    + music under the voice; then ONE plain volume change for the whole mix to reach the loudness target (no compressor/EQ/limiter on the voice)."""
    au = pl.get("audio", {}); d = out_dur(pl); n = int(SR * d) + SR
    if float(au.get("voice_gain_db", 0)) != 0: raise SystemExit("voice_gain_db must be 0: the voice is never boosted; lower music_db / sfx db instead")
    fx = np.zeros((n, 2)); v = read_wav(W(pl, "voice.wav")); vdb = voice_level_db(v); rep = {"voice_level_db": round(vdb, 2), "sfx": []}
    for s in au.get("sfx", []):
        y = sfx(s["name"]); db = min(float(s.get("db", -10)), -6.0); y = y * 10 ** ((vdb + db - float(rms_db(y).max())) / 20)
        i = int(SR * s["t"]); e = min(n, i + len(y)); fx[i:e] += y[:e - i, None]
        rep["sfx"].append({"name": s["name"], "t": s["t"], "set_db_vs_voice": db, "transition": s["name"] in TRANSITION_SFX})
    wav(W(pl, "sfx.wav"), fx)
    m = au.get("music", "auto"); ins = ["-i", W(pl, "voice.wav"), "-i", W(pl, "sfx.wav")]; mdb = au.get("music_db", -20)
    if m:
        if m == "auto": wav(W(pl, "music.wav"), music_bed(d + .5, au.get("bpm", 88), mood=au.get("mood", "calm"))); mp = W(pl, "music.wav")
        else: mp = P(pl, m)
        ins += ["-stream_loop", "-1", "-i", mp]
        sh(["ffmpeg", "-v", "error", "-y", "-stream_loop", "-1", "-i", mp, "-af", "volume=%sdB" % mdb, "-t", "%.3f" % d, "-ar", "48000", "-ac", "2", W(pl, "music_stem.wav")])
    elif os.path.exists(W(pl, "music_stem.wav")): os.remove(W(pl, "music_stem.wav"))
    f = "[0:a]asplit[v][vs];[1:a]volume=1[fx]"
    if m: f += ";[2:a]atrim=0:%.3f,volume=%sdB[mu];[mu][vs]sidechaincompress=threshold=0.02:ratio=4:attack=20:release=400:makeup=1[md];[v][md][fx]amix=inputs=3:normalize=0:duration=first[ao]" % (d, mdb)
    else: f += ";[v][fx]amix=inputs=2:normalize=0:duration=first[ao]"
    raw = W(pl, "mix_raw.wav"); sh(["ffmpeg", "-v", "error", "-y"] + ins + ["-filter_complex", f, "-map", "[ao]", "-ar", "48000", "-t", "%.3f" % d, "-c:a", "pcm_f32le", raw])
    lt = au.get("loudness", -14); I, TP = measure_loudness(raw); g = 0.0; lim = False
    if lt is not None and I is not None:
        g = lt - I
        if TP is not None and TP + g > -1.5: g = -1.5 - TP; lim = True  # never clip: stop at -1.5 dBTP instead of squashing the voice
    sh(["ffmpeg", "-v", "error", "-y", "-i", raw, "-af", "volume=%.3fdB" % g, "-ar", "48000", "-c:a", "pcm_s16le", W(pl, "mix.wav")])
    rep.update({"gain_db": round(g, 3), "method": "one volume change for the whole mix", "peak_limited": lim, "target": lt, "I_before": I, "TP_before": TP,
                "music": None if not m else m, "music_db": mdb if m else None})
    json.dump(rep, open(W(pl, "audio_report.json"), "w"), indent=1)
    print("audio mixed: music", "off" if not m else m, "| sfx", len(au.get("sfx", [])), "| whole-mix gain %+.1f dB%s" % (g, " (stopped by peak)" if lim else ""))

ENC = lambda pl: ["-c:v", "libx264", "-preset", pl.get("preset", "veryfast"), "-crf", str(pl.get("crf", 17)), "-pix_fmt", "yuv420p",
                  "-color_primaries", "bt709", "-color_trc", "bt709", "-colorspace", "bt709"]
TEXT_TYPES = ("kinetic", "twotier", "title", "steps", "notify", "icon", "endcard", "subscribe", "tag", "counter", "screen")
EDGE_OK = ("caution", "glass", "split", "screen", "flash", "burst", "panel", "blur", "image", "counter")
NO_OVERLAP_CHECK = ("panel", "blur", "flash", "screen", "split", "endcard", "burst")

def render_range(pl, f0, f1, out, elog=None):
    """render output frames f0..f1-1 (video only) to `out`; returns face/hidden warnings and the placement log"""
    Wc, Hc = canvas(pl); fps = pl.get("fps", 30); elems, caps = setup_plan(pl); prime(pl, elems, caps, f0 / fps)
    os.makedirs(os.path.dirname(out) or ".", exist_ok=True)
    enc = subprocess.Popen(["ffmpeg", "-v", "error", "-y", "-f", "rawvideo", "-pix_fmt", "rgb24", "-s", "%dx%d" % (Wc, Hc), "-r", str(fps), "-i", "-"] + ENC(pl) + [out], stdin=subprocess.PIPE)
    has_a = os.path.exists(W(pl, "alpha.mkv")); n = f1 - f0
    al_it = reader(W(pl, "alpha.mkv"), Wc, Hc, 1, "gray", f0, n, fps) if has_a else None
    warn, plog, i = [], [], f0; step = max(1, fps // 2)
    for base in reader(W(pl, "main_cut.mp4"), Wc, Hc, 3, "rgb24", f0, n, fps):
        a = next(al_it, None) if al_it else None; t = i / fps
        img = compose(pl, base, a, t, elems, caps, warn if i % 3 == 0 else None); enc.stdin.write(img.tobytes())
        plog.append([round(t, 3), seg_index(pl, t), _bgc.get("last_ox", 0), _bgc.get("last_dy", 0), round(_bgc.get("g%d" % seg_index(pl, t), 1.0), 3)])
        if elog is not None:  # every element (and the captions) drawn alone, twice a second + at its middle: position, size, visibility
            for j, e in enumerate(elems):
                mid = int(round((e.t0 + e.dur / 2) * fps))
                if e.alive(t) and (i % step == 0 or i == mid):
                    L1 = Image.new("RGBA", (Wc, Hc), (0, 0, 0, 0)); e.draw(L1, t); al_ = np.asarray(L1)[..., 3]; ys, xs = np.where(al_ > 40)
                    elog.append({"i": j, "type": e.el["type"], "t": round(t, 3), "mid": i == mid, "px": int(len(xs)), "box": [int(xs.min()), int(ys.min()), int(xs.max()), int(ys.max())] if len(xs) else None})
            if i % step == 0 and caps.on:
                L1 = Image.new("RGBA", (Wc, Hc), (0, 0, 0, 0)); act = [e for e in elems if e.alive(t)]
                caps.draw(L1, t, hide=any(e.el.get("hide_captions", e.el["type"] in ("screen", "endcard") or (e.el["type"] in ("kinetic", "title", "steps") and e.el.get("pos") in ("chest", "lower", "caption", "bottom"))) for e in act), hb=head_box(a) if a is not None else None)
                al_ = np.asarray(L1)[..., 3]; ys, xs = np.where(al_ > 40)
                if len(xs): elog.append({"i": -1, "type": "captions", "t": round(t, 3), "mid": False, "px": int(len(xs)), "box": [int(xs.min()), int(ys.min()), int(xs.max()), int(ys.max())]})
        i += 1
        if (i - f0) % 300 == 0: print("rendered %.1fs" % t, flush=True)
    enc.stdin.close(); enc.wait()
    if i != f1: raise SystemExit("rendered %d frames, expected %d" % (i - f0, n))
    return warn, plog

def write_srt(pl, out):
    srt = os.path.splitext(out)[0] + ".srt"
    with open(srt, "w", encoding="utf-8") as f:
        ts = lambda s: "%02d:%02d:%02d,%03d" % (s // 3600, s % 3600 // 60, s % 60, (s % 1) * 1000)
        for k, g in enumerate(caption_groups(caption_words(pl), 6) if (pl.get("captions") or {}).get("on", True) else []):
            f.write("%d\n%s --> %s\n%s\n\n" % (k + 1, ts(g[0]["s"]), ts(g[-1]["e"]), " ".join(w["w"] for w in g)))

def mux(pl, video):
    out = P(pl, pl.get("output", "final.mp4")); os.makedirs(os.path.dirname(out) or ".", exist_ok=True)
    sh(["ffmpeg", "-v", "error", "-y", "-i", video, "-i", W(pl, "mix.wav"), "-map", "0:v", "-map", "1:a", "-c:v", "copy", "-c:a", "aac", "-b:a", "256k", "-shortest", "-movflags", "+faststart", out])
    write_srt(pl, out); return out

def render(pl):
    """one-go render (for short clips / tests). The normal flow is: parts -> render-part + qa-part for each -> merge -> qa."""
    fps = pl.get("fps", 30); N = int(round(out_dur(pl) * fps)); mix_audio(pl); tmp = W(pl, "video_only.mp4")
    warn, plog = render_range(pl, 0, N, tmp); out = mux(pl, tmp)
    fw = sorted(set(t for k, t in warn if k == "face")); hw = sorted(set(t for k, t in warn if k == "hidden"))
    json.dump({"face_overlap_times": fw, "text_hidden_behind_speaker_times": hw}, open(W(pl, "render_warnings.json"), "w"))
    json.dump(plog, open(W(pl, "placement_log.json"), "w"))
    if os.path.exists(W(pl, "parts.json")): os.remove(W(pl, "parts.json"))
    print("render OK:", out, "| frames", len(plog), "| graphics-over-face:", len(fw), "| behind-text mostly hidden:", len(hw))

# ---------------------------------------------------------------- part rendering: render 10-15 s parts, QA each, then merge
def cut_points(pl):
    acc, pts = 0.0, []
    for a, b in segments(pl)[:-1]: acc += b - a; pts.append(acc)
    return pts

def plan_parts(pl):
    """split the timeline into ~10-15 s parts at existing cuts (else in the longest pause between words). Writes work/parts.json."""
    fps = pl.get("fps", 30); N = int(round(out_dur(pl) * fps)); D = N / fps; lo, hi, tgt = pl.get("part_min", 10), pl.get("part_max", 15), pl.get("part_target", 12)
    cuts = cut_points(pl); words = caption_words(pl) or []
    if not words and os.path.exists(W(pl, "words.json")): words = json.load(open(W(pl, "words.json"), encoding="utf-8"))["words"]
    gaps = [((w0["e"] + w1["s"]) / 2, w1["s"] - w0["e"]) for w0, w1 in zip(words, words[1:]) if w1["s"] - w0["e"] > .12]
    bnds, s0 = [0], 0.0
    while D - s0 > hi:
        c = [p for p in cuts if s0 + lo <= p <= s0 + hi]
        if c: p = min(c, key=lambda p: abs(p - s0 - tgt))
        else:
            g = [x for x in gaps if s0 + lo <= x[0] <= s0 + hi]
            p = max(g, key=lambda x: x[1])[0] if g else s0 + tgt
        f = int(round(p * fps)); bnds.append(f); s0 = f / fps
    bnds.append(N); parts = [[a, b] for a, b in zip(bnds, bnds[1:]) if b > a]
    json.dump({"fps": fps, "frames": N, "parts": parts}, open(W(pl, "parts.json"), "w"), indent=1)
    for k, (a, b) in enumerate(parts): print("part %d: %.2f-%.2f s (%d frames)" % (k, a / fps, b / fps, b - a))
    return parts

def parts_of(pl):
    f = W(pl, "parts.json")
    if not os.path.exists(f): raise SystemExit("run: parts plan.json")
    return json.load(open(f))["parts"]
def part_path(pl, k, ext=".mp4"): return W(pl, os.path.join("parts", "part_%02d%s" % (k, ext)))

def render_part(pl, k):
    a, b = parts_of(pl)[k]; elog = []
    warn, plog = render_range(pl, a, b, part_path(pl, k), elog)
    json.dump({"warn": warn, "plog": plog, "elog": elog}, open(part_path(pl, k, "_log.json"), "w"))
    q = part_path(pl, k, "_qa.json")
    if os.path.exists(q): os.remove(q)
    print("part %d rendered: %s (%d frames). Now: qa-part plan.json %d" % (k, part_path(pl, k), b - a, k))

def decode_small(path, start=0, count=None, fps=30, w=270):
    info = next(s for s in probe(path)["streams"] if s["codec_type"] == "video"); W0, H0 = int(info["width"]), int(info["height"]); h = int(round(H0 * w / W0 / 2)) * 2
    sk = ["-ss", "%.4f" % ((start - .25) / fps)] if start > 0 else []
    b = subprocess.run(["ffmpeg", "-v", "error"] + sk + ["-i", path] + (["-frames:v", str(count)] if count else []) + ["-vf", "scale=%d:%d" % (w, h), "-f", "rawvideo", "-pix_fmt", "gray", "-"], capture_output=True, check=True).stdout
    return np.frombuffer(b, np.uint8).reshape(-1, h, w).astype(np.float32)

def glitch_scan(R, B, t0, fps, skip):
    """R = rendered frames, B = the same frames of the cut footage (both small grey). Every frame is checked.
    blank: flat frame; flicker: one frame unlike both neighbours (which agree); frozen: picture stops while the footage moves."""
    prob = []; d = lambda x, y: float(np.abs(x - y).mean())
    for j in range(len(R)):
        t = t0 + j / fps
        if any(a <= t <= b for a, b, _ in skip): continue
        if R[j].std() < 2.0: prob.append("blank frame at %.2f s" % t)
        if 0 < j < len(R) - 1:
            d01, d12, d02 = d(R[j - 1], R[j]), d(R[j], R[j + 1]), d(R[j - 1], R[j + 1])
            if d01 > 8 and d12 > 8 and d02 < .35 * min(d01, d12): prob.append("flicker (one odd frame) at %.2f s" % t)
        if j and B is not None and j < len(B) and not any(a <= t <= b for a, b, k in skip if k == "still"):
            if d(R[j - 1], R[j]) < .02 and d(B[j - 1], B[j]) > .3: prob.append("frozen frame at %.2f s" % t)
    return prob

def skip_windows(pl):
    """times the glitch scan ignores on purpose: colour flashes (a deliberate one-off frame change) and still full-screen demos"""
    w = []
    for e in pl.get("elements", []):
        if e["type"] == "flash": w.append((e["t"] - .05, e["t"] + e.get("dur", .2) + .05, "flash"))
        if e["type"] == "endcard": w.append((e["t"], e["t"] + e.get("dur", 2.5) + 1, "still"))  # blurred, deliberately calm: only blank/flicker checked
        if e["type"] == "screen" or (e["type"] == "split" and str(pl["sources"].get(e["src"], "")).lower().rsplit(".", 1)[-1] in ("png", "jpg", "jpeg", "webp")):
            w.append((e["t"], e["t"] + e.get("dur", 2.5), "still"))
    return w

def word_spans(pl):
    """transcript words per source name (from analyze) for the 'never cut mid-word' check"""
    out = {}
    for nm, src in pl["sources"].items():
        f = W(pl, "transcript_%s.json" % os.path.splitext(os.path.basename(src))[0])
        if os.path.exists(f):
            d = json.load(open(f, encoding="utf-8")); out[nm] = d["words"] if isinstance(d, dict) else d
    return out

def speaker_box(pl, hb, r):
    """head box (x, top, chin) of the raw cutout -> where it is on the final canvas (stage scale/offset + panel/split shift)"""
    x, top, chin = hb
    if pl.get("stage"):
        Wc, Hc = canvas(pl); sc = pl["stage"].get("scale", 1.0); oy = int(Hc * pl["stage"].get("y_bottom", 1.0) - int(Hc * sc))
        return int(r[2] + x * sc), int(oy + top * sc + r[3]), int(oy + chin * sc + r[3])
    return x, top + r[3], chin + r[3]

def qa_part(pl, k):
    fps = pl.get("fps", 30); Wc, Hc = canvas(pl); a, b = parts_of(pl)[k]; t0, t1 = a / fps, b / fps; pth = part_path(pl, k)
    lg = json.load(open(part_path(pl, k, "_log.json"))); prob, manual = [], []
    info = probe(pth); v = next(s for s in info["streams"] if s["codec_type"] == "video")
    # format
    if (int(v["width"]), int(v["height"])) != (Wc, Hc): prob.append("T1 size %sx%s, expected %dx%d" % (v["width"], v["height"], Wc, Hc))
    if v["r_frame_rate"] not in ("%d/1" % fps, str(fps)): prob.append("T2 frame rate %s, expected %d" % (v["r_frame_rate"], fps))
    if v.get("color_transfer", "bt709") not in ("bt709", None) or v.get("pix_fmt") != "yuv420p": prob.append("T2 not SDR bt709 yuv420p (%s %s)" % (v.get("color_transfer"), v.get("pix_fmt")))
    R = decode_small(pth, 0, None, fps); B = decode_small(W(pl, "main_cut.mp4"), a, b - a, fps)
    if len(R) != b - a: prob.append("T3 part has %d frames, expected %d" % (len(R), b - a))
    # speaker
    fw = sorted(set(t for kk, t in lg["warn"] if kk == "face")); hw = sorted(set(t for kk, t in lg["warn"] if kk == "hidden"))
    if fw: prob.append("T4 graphics over the face at %s s" % fw[:8])
    cuts = [float(e["t"]) for e in pl.get("elements", []) if e["type"] == "split"] + [float(e["t"]) + float(e.get("dur", 2.5)) for e in pl.get("elements", []) if e["type"] == "split"]
    pg = lg["plog"]; mv = sorted({r[0] for j, r in enumerate(pg) if j and pg[j - 1][1] == r[1] and (pg[j - 1][2] != r[2] or pg[j - 1][3] != r[3]) and not any(abs(r[0] - c) < .05 for c in cuts)})
    if mv: prob.append("T5 speaker moves on screen inside a take at %s s" % mv[:8])
    has_a = os.path.exists(W(pl, "alpha.mkv")); takes = sorted(set(r[1] for r in pg)); bnd = np.cumsum([0] + [y - x for x, y in segments(pl)])
    for tk in takes:
        rows = [r for r in pg if r[1] == tk]; r0 = rows[0]
        if has_a:
            al = frame_at(pl, r0[0])[1]; hb = head_box(al)
            if hb:
                x = speaker_box(pl, hb, r0)[0]; target = Wc * (pl.get("stage") or {}).get("x", .5); tol = Wc * (.06 if pl.get("stage") else .12)
                pinned = pl.get("stage") and any(take_edges(pl, tk))
                if pinned: manual.append("T6 take %d: the body touches the side of the raw frame, so it stays on the screen edge (x=%d); check it looks right" % (tk, x))
                elif abs(x - target) > tol and not any(e["type"] == "split" and e["t"] <= r0[0] < e["t"] + e.get("dur", 2.5) for e in pl.get("elements", [])):
                    prob.append("T6 speaker not centred in take %d (x=%d, centre %d)" % (tk, x, target))
        g = r0[4]; lt = pl.get("light", "auto")
        if g < .649 or g > 1.0 or (lt == "off" and g != 1.0): prob.append("T7 speaker light change %.3f not allowed" % g)
        elif g < .999: manual.append("T7 light lift on take %d (gamma %.2f): check the before/after face crop was approved" % (tk, g))
    for sf in (json.load(open(W(pl, "style_frames.json"))) if os.path.exists(W(pl, "style_frames.json")) else []):
        if t0 <= sf["t"] < t1 and os.path.exists(sf["path"]):
            j = int(round(sf["t"] * fps)) - a; fin = decode_small(pth, j, 1, fps, Wc)[0]
            ap = np.asarray(Image.open(sf["path"]).convert("L").resize((fin.shape[1], fin.shape[0])), np.float32)
            dw = abs(fin.mean() - ap.mean()) / max(ap.mean(), 1); df = None
            if has_a:
                al = frame_at(pl, sf["t"])[1]; hb = head_box(al); r = pg[min(len(pg) - 1, j)]
                if hb:
                    x, top, chin = speaker_box(pl, hb, r); hw_ = max(20, (chin - top) // 3)
                    fa, aa = fin[top:chin, max(0, x - hw_):x + hw_], ap[top:chin, max(0, x - hw_):x + hw_]
                    if fa.size: df = abs(fa.mean() - aa.mean()) / max(aa.mean(), 1)
            if dw > .05 or (df is not None and df > .05): prob.append("T8 brightness differs from the approved frame at %.2f s (frame %.1f%%, face %s)" % (sf["t"], dw * 100, "%.1f%%" % (df * 100) if df is not None else "-"))
    manual.append("T9 cutout edges: look at %s (hair/shoulders, no halo, hands not missing)" % part_path(pl, k, "_edges.jpg"))
    # text and graphics
    el = pl.get("elements", []); E = lg["elog"]
    for j, e in enumerate(sorted(el, key=lambda e: (e["type"] == "flash", e["type"] == "endcard", e["t"]))):
        if e["t"] >= t1 or e["t"] + e.get("dur", 2.5) <= t0: continue
        rows = [r for r in E if r["i"] == j]
        if e["type"] not in ("blur", "panel") and not any(r["px"] > 50 for r in rows): prob.append("T10 %s at %.2f s never appears" % (e["type"], e["t"]))
        if e["type"] not in ("flash", "twotier", "counter") and e.get("dur", 2.5) < 1.2: prob.append("T15 %s at %.2f s is on screen only %.2f s (min 1.2 s)" % (e["type"], e["t"], e.get("dur", 2.5)))
        if e["type"] not in EDGE_OK:
            for r in rows:
                bx = r["box"]
                if bx and (bx[0] <= 1 or bx[1] <= 1 or bx[2] >= Wc - 2 or bx[3] >= Hc - 2) and not (e["type"] == "endcard"):
                    prob.append("T13 %s at %.2f s is cut off at the frame edge (t=%.2f)" % (e["type"], e["t"], r["t"])); break
    tmap = {}
    for r in E:
        if r["box"] and r["type"] not in NO_OVERLAP_CHECK: tmap.setdefault(r["t"], []).append(r)
    ov = set()
    for t, rs in tmap.items():
        for x_ in range(len(rs)):
            for y_ in range(x_ + 1, len(rs)):
                p_, q_ = rs[x_]["box"], rs[y_]["box"]; iw = min(p_[2], q_[2]) - max(p_[0], q_[0]); ih = min(p_[3], q_[3]) - max(p_[1], q_[1])
                if iw > 0 and ih > 0:
                    ar = lambda z: max(1, (z[2] - z[0]) * (z[3] - z[1]))
                    if iw * ih / min(ar(p_), ar(q_)) > .15:
                        ov.add((rs[x_]["type"], rs[y_]["type"], round(t, 1)))
    for o in sorted(ov, key=lambda z: z[2])[:8]: prob.append("T14 %s and %s overlap at %.1f s" % o)
    texts = []
    for e in el:
        if t0 <= e["t"] < t1 or (e["t"] < t0 < e["t"] + e.get("dur", 2.5)):
            for key in ("lines", "small", "big", "text", "title", "subtitle", "label", "eyebrow", "headline", "items", "header", "buttons", "button", "keyword", "sub"):
                if e.get(key): texts.append("%s.%s: %s" % (e["type"], key, e[key] if not isinstance(e[key], list) else " | ".join(map(str, e[key]))))
            if e["type"] == "endcard": texts.append("endcard: %s%s" % ("LINK IN THE / " if pl.get("platform") in ("youtube_short", "youtube_long") and not e.get("buttons") and not e.get("button") else "", " | ".join(endcard_buttons(pl, e))))
    manual.append("T11 spelling: read every on-screen text in this part: %s" % ("; ".join(texts) if texts else "(none)"))
    manual.append("T12 readability (contrast) + T16 captions match the words in the chosen language: look at %s" % part_path(pl, k, "_sheet.jpg"))
    # glitches: every frame of the part
    prob += ["T17-19 " + p_ for p_ in glitch_scan(R, B, t0, fps, skip_windows(pl))][:10]
    # cuts never mid-word: the sound right at each cut point (+-30 ms in the raw take) must be near-silent vs the speaking level
    segs = segments(pl, True); acc = 0.0; lv = {}
    for i_, (sa, sb, nm) in enumerate(segs):
        if nm not in lv:
            pcm = subprocess.run(["ffmpeg", "-v", "error", "-i", P(pl, pl["sources"][nm]), "-ac", "1", "-ar", str(SR), "-f", "f32le", "-"], capture_output=True).stdout
            y = np.frombuffer(pcm, np.float32); lv[nm] = (y, voice_level_db(y))
        y, vl = lv[nm]
        for edge, tout in ((sa, acc), (sb, acc + sb - sa)):
            if t0 - .01 <= tout <= t1 + .01 and 0 < edge * SR < len(y):
                w_ = y[max(0, int((edge - .03) * SR)):int((edge + .03) * SR)]; e_db = 10 * np.log10(float((w_ ** 2).mean()) + 1e-12)
                if e_db > vl - 20: prob.append("T20 cut at %.2f s (source %s %.2f s) is not in a silence (%.0f dB vs speech %.0f dB): it may cut a word" % (tout, nm, edge, e_db, vl))
        acc += sb - sa
    # sheets for the visual checks
    mids = sorted(set([r["t"] for r in E if r["mid"]] + [t0 + .02, (t0 + t1) / 2, t1 - 1 / fps]))[:12]; tiles = []
    for t in mids:
        j = min(len(R) - 1, int(round(t * fps)) - a)
        bb = subprocess.run(["ffmpeg", "-v", "error"] + (["-ss", "%.4f" % ((j - .25) / fps)] if j > 0 else []) + ["-i", pth, "-frames:v", "1", "-vf", "scale=-2:480", "-f", "image2pipe", "-vcodec", "png", "-"], capture_output=True).stdout
        import io; im = Image.open(io.BytesIO(bb)).convert("RGB"); dr = ImageDraw.Draw(im); dr.rectangle([0, 0, 92, 30], fill=(0, 0, 0)); dr.text((6, 5), "%.2fs" % t, fill=(255, 255, 255), font=font("Inter-Bold", 20)); tiles.append(im)
    tw, th = tiles[0].size; cols = 6 if Wc < Hc else 3; rows_ = math.ceil(len(tiles) / cols); sheet = Image.new("RGB", (tw * cols, th * rows_))
    for i_, im in enumerate(tiles): sheet.paste(im, ((i_ % cols) * tw, (i_ // cols) * th))
    sheet.save(part_path(pl, k, "_sheet.jpg"), quality=82)
    if has_a:
        crops = []
        for t in [t0 + (t1 - t0) * q for q in (.1, .4, .7, .95)]:
            j = min(len(R) - 1, int(round(t * fps)) - a); al = frame_at(pl, (a + j) / fps)[1]; hb = head_box(al); r = pg[j]
            bb = subprocess.run(["ffmpeg", "-v", "error"] + (["-ss", "%.4f" % ((j - .25) / fps)] if j > 0 else []) + ["-i", pth, "-frames:v", "1", "-f", "image2pipe", "-vcodec", "png", "-"], capture_output=True).stdout
            import io; im = Image.open(io.BytesIO(bb)).convert("RGB")
            if hb:
                x, top, chin = speaker_box(pl, hb, r); s_ = int((chin - top) * 1.6)
                im = im.crop((max(0, x - s_), max(0, top - s_ // 4), min(Wc, x + s_), min(Hc, chin + s_)))
            im.thumbnail((400, 400)); crops.append(im)
        es = Image.new("RGB", (400 * len(crops), 400))
        for i_, im in enumerate(crops): es.paste(im, (i_ * 400, 0))
        es.save(part_path(pl, k, "_edges.jpg"), quality=85)
    ok = not prob
    json.dump({"pass": ok, "problems": prob, "manual": manual, "part": k, "t0": t0, "t1": t1}, open(part_path(pl, k, "_qa.json"), "w"), indent=1)
    print("PART %d QA %s | %.2f-%.2f s | %d frames" % (k, "PASS" if ok else "FAIL", t0, t1, len(R)))
    for p_ in prob: print(" FAIL", p_)
    for m_ in manual: print(" LOOK", m_)

def merge(pl):
    parts = parts_of(pl); fps = pl.get("fps", 30)
    for k in range(len(parts)):
        q = part_path(pl, k, "_qa.json")
        if not os.path.exists(q) or not json.load(open(q))["pass"] or os.path.getmtime(q) < os.path.getmtime(part_path(pl, k)):
            raise SystemExit("part %d has no passing QA after its last render: run qa-part plan.json %d (fix + render-part until PASS)" % (k, k))
    lst = W(pl, os.path.join("parts", "list.txt"))
    with open(lst, "w") as f:
        for k in range(len(parts)): f.write("file '%s'\n" % os.path.abspath(part_path(pl, k)))
    tmp = W(pl, "video_only.mp4"); sh(["ffmpeg", "-v", "error", "-y", "-f", "concat", "-safe", "0", "-i", lst, "-c", "copy", tmp])  # joined as is, no re-encode
    mix_audio(pl); out = mux(pl, tmp); warn, plog = [], []
    for k in range(len(parts)): lg = json.load(open(part_path(pl, k, "_log.json"))); warn += lg["warn"]; plog += lg["plog"]
    fw = sorted(set(t for kk, t in warn if kk == "face")); hw = sorted(set(t for kk, t in warn if kk == "hidden"))
    json.dump({"face_overlap_times": fw, "text_hidden_behind_speaker_times": hw}, open(W(pl, "render_warnings.json"), "w")); json.dump(plog, open(W(pl, "placement_log.json"), "w"))
    print("merge OK: %s | %d parts joined without re-encoding, audio mixed once | now: qa plan.json" % (out, len(parts)))

def qa(pl):
    """final check of the whole video (the parts were already checked): format, joins, audio, hook, end card, platform"""
    out = P(pl, pl.get("output", "final.mp4")); info = probe(out); v = next(s for s in info["streams"] if s["codec_type"] == "video"); fps = pl.get("fps", 30)
    a = [s for s in info["streams"] if s["codec_type"] == "audio"]; Wc, Hc = canvas(pl); d = float(info["format"]["duration"]); prob = []; notes = []
    pf = pl.get("platform")
    if pf not in PLATFORMS: prob.append("F0 plan 'platform' must be one of %s" % (PLATFORMS,))
    elif (pf == "youtube_long") != (Wc > Hc): prob.append("F0 %s needs %s" % (pf, "16:9 1920x1080" if pf == "youtube_long" else "9:16 1080x1920"))
    if (int(v["width"]), int(v["height"])) != (Wc, Hc): prob.append("F1 size %sx%s" % (v["width"], v["height"]))
    if not a: prob.append("F1 no audio")
    N = int(round(out_dur(pl) * fps)); nf = int(v.get("nb_frames", 0) or 0)
    if abs(d - out_dur(pl)) > .3 or (nf and abs(nf - N) > 1): prob.append("T22 length %.2f s / %d frames vs plan %.2f s / %d frames" % (d, nf, out_dur(pl), N))
    if os.path.exists(W(pl, "parts.json")):  # T21 joins between parts: every frame 0.5 s each side
        B = None
        for a_, _b in parts_of(pl)[1:]:
            s0 = max(0, a_ - fps // 2); n = fps
            R = decode_small(out, s0, n, fps); B = decode_small(W(pl, "main_cut.mp4"), s0, n, fps)
            prob += ["T21 join at %.2f s: %s" % (a_ / fps, p_) for p_ in glitch_scan(R, B, s0 / fps, fps, skip_windows(pl))]
    wr = json.load(open(W(pl, "render_warnings.json"))) if os.path.exists(W(pl, "render_warnings.json")) else {}
    if wr.get("face_overlap_times"): prob.append("T4 graphics over face at %s s" % wr["face_overlap_times"][:8])
    if wr.get("text_hidden_behind_speaker_times"): notes.append("text behind speaker mostly hidden at %s s (check)" % wr["text_hidden_behind_speaker_times"][:8])
    # audio
    L, pk = measure_loudness(out); rep = json.load(open(W(pl, "audio_report.json"))) if os.path.exists(W(pl, "audio_report.json")) else {}; lt = (pl.get("audio") or {}).get("loudness", -14)
    if lt is not None and L is not None and abs(L - lt) > 1.0:
        if rep.get("peak_limited") and L >= lt - 3: notes.append("T23 loudness %.1f LUFS (kept %.1f under target so peaks don't clip; voice untouched)" % (L, lt - L))
        else: prob.append("T23 loudness %.1f LUFS, target %s" % (L, lt))
    if pk is not None and pk > -1.0: prob.append("T23 true peak %.1f dBTP (must stay below -1)" % pk)
    v_ = read_wav(W(pl, "voice.wav")); vdb = voice_level_db(v_); fx = read_wav(W(pl, "sfx.wav")); worst = None
    for s in (pl.get("audio") or {}).get("sfx", []):
        y = sfx(s["name"]); i0 = int(SR * s["t"]); seg = fx[i0:i0 + len(y)]; lv = float(rms_db(seg).max()) if len(seg) else -120; rel = lv - vdb
        tag = "T24 transition sound" if s["name"] in TRANSITION_SFX else "T25 sound effect"
        worst = rel if worst is None else max(worst, rel)
        if rel > -6.0 + .05: prob.append("%s '%s' at %.2f s is %s (must be at least 6 dB quieter than the voice)" % (tag, s["name"], s["t"], ("only %.1f dB quieter than the voice" % -rel) if rel < 0 else ("%.1f dB LOUDER than the voice" % rel)))
    if worst is not None: notes.append("sound effects: loudest is %.1f dB under the voice" % -worst)
    if os.path.exists(W(pl, "music_stem.wav")):
        mu = read_wav(W(pl, "music_stem.wav")); mr = float(np.percentile(rms_db(mu, SR // 2, SR // 20), 95)) - vdb
        if mr > -6.0: prob.append("T26 music is %s (must be at least 6 dB quieter than the voice; lower music_db)" % (("only %.1f dB quieter than the voice" % -mr) if mr < 0 else ("%.1f dB LOUDER than the voice" % mr)))
        else: notes.append("music: %.1f dB under the voice" % -mr)
    if float((pl.get("audio") or {}).get("voice_gain_db", 0)) != 0 or rep.get("method") != "one volume change for the whole mix": prob.append("T27 the voice must stay as recorded (no voice boost, one whole-mix volume change only)")
    fa = subprocess.run(["ffmpeg", "-v", "error", "-i", out, "-ac", "1", "-ar", str(SR), "-f", "f32le", "-"], capture_output=True).stdout
    fm = np.frombuffer(fa, np.float32); g = rep.get("gain_db", 0); n_ = min(len(fm), len(v_)); ra, rb = rms_db(fm[:n_]), rms_db(v_[:n_]) + g
    voiced = rb > max(-45 + g, vdb + g - 20); dropped = np.where(voiced & (ra < rb - 6))[0]
    if len(dropped) > 3: prob.append("T28 sound drops out at %s s" % [float(x) for x in sorted(set(round(i * .01, 1) for i in dropped))[:8]])
    # hook + end card
    txt_el = [e for e in pl.get("elements", []) if e["type"] in ("kinetic", "twotier", "title", "screen", "glass", "caution", "notify", "steps", "split")]
    if not txt_el or min(e["t"] for e in txt_el) > 1.2: prob.append("T29 no hook text in the first 1.5 s")
    ec = [e for e in pl.get("elements", []) if e["type"] == "endcard"]
    if not ec: prob.append("T30 no end card")
    else:
        e = ec[-1]; bt = " ".join(endcard_buttons(pl, e)).upper()
        if e["t"] + e.get("dur", 2.5) < d - 1.5 / fps or e.get("fade_out"): prob.append("T30 end card must stay visible to the last frame")
        if pf == "instagram" and not ("COMMENT" in bt and "SHARE" in bt): prob.append("T30 Instagram end card needs Comment + Share (has: %s)" % bt)
        if pf in ("youtube_short", "youtube_long") and "PINNED COMMENT" not in bt: prob.append("T30 YouTube end card needs 'link in the pinned comment' (has: %s)" % bt)
        if pf == "youtube_long" and e.get("pos", "top") not in ("top", "upper"): notes.append("T30 keep the lower half clear for YouTube end-screen elements")
    tiles = []
    for k in range(8):
        t = d * (k + .5) / 8; b = subprocess.run(["ffmpeg", "-v", "error", "-ss", "%.2f" % t, "-i", out, "-frames:v", "1", "-vf", "scale=-2:360", "-f", "image2pipe", "-vcodec", "png", "-"], capture_output=True).stdout
        import io; tiles.append(Image.open(io.BytesIO(b)).convert("RGB"))
    tw, th = tiles[0].size; sheet = Image.new("RGB", (tw * 4, th * 2))
    for k, im in enumerate(tiles): sheet.paste(im, ((k % 4) * tw, (k // 4) * th))
    sheet.save(W(pl, "qa_sheet.jpg"), quality=80)
    print("QA %s | %sx%s %s fps | %.2fs | %s LUFS | peak %s dBTP | sheet %s" % ("PASS" if not prob else "FAIL", v["width"], v["height"], v["r_frame_rate"], d, L, pk, W(pl, "qa_sheet.jpg")))
    for p_ in prob: print(" FAIL", p_)
    for n_ in notes: print(" note", n_)
    print(" LOOK T31 everything asked for in the questions is in the video (reference style, layout, background, language, music, end card)")

if __name__ == "__main__":
    c = sys.argv[1] if len(sys.argv) > 1 else ""
    if c == "analyze": analyze(sys.argv[2], sys.argv[3])
    elif c == "retext": retext(load(sys.argv[2]), sys.argv[3])
    elif c in ("prep", "words", "matte", "render", "qa", "sheet", "frame", "parts", "render-part", "qa-part", "merge"):
        pl = load(sys.argv[2])
        if c == "prep": prep(pl)
        elif c == "words": words_cmd(pl)
        elif c == "matte": matte(pl)
        elif c == "render": render(pl)
        elif c == "qa": qa(pl)
        elif c == "sheet": cmd_sheet(pl, int(sys.argv[3]) if len(sys.argv) > 3 else 12)
        elif c == "frame": cmd_frame(pl, float(sys.argv[3]), sys.argv[4] if len(sys.argv) > 4 else W(pl, "style_frame.jpg"))
        elif c == "parts": plan_parts(pl)
        elif c == "render-part": render_part(pl, int(sys.argv[3]))
        elif c == "qa-part": qa_part(pl, int(sys.argv[3]))
        elif c == "merge": merge(pl)
    else: print(__doc__)
```

### ~/.reelkit/reelkit_hdr.py
```python
#!/usr/bin/env python3
"""reelkit_hdr v1.1 - HDR export for reelkit plans, used ONLY when the raw footage is HDR.
  python3 reelkit_hdr.py check  <plan.json>          -> prints SDR / HDR / HDR+DV for the plan's talking sources
  python3 reelkit_hdr.py render <plan.json> [out.mp4] -> 10-bit HLG HEVC; Dolby Vision 8.4 re-attached when every talking source has it
  python3 reelkit_hdr.py view <hdr.mp4> <t> <out.jpg> [ref.jpg] -> frame decoded with the exact inverse of the HDR encoding
                                                       (no tone-mapper); with ref.jpg prints the brightness difference per area
Run reelkit prep / words / matte / render / qa first (the SDR render is the preview and the QA reference).
Graphics/backgrounds (sRGB) are converted to HLG (SDR white = 75% HLG, ITU-R BT.2408); the speaker's brightness is matched to the approved SDR picture."""
import sys, os, json, subprocess, shutil, numpy as np, cv2
KIT = os.environ.get("REELKIT_HOME", os.path.expanduser("~/.reelkit")); sys.path.insert(0, KIT)
import reelkit as R
from PIL import Image
DV = shutil.which("dovi_tool") or os.path.join(KIT, "bin", "dovi_tool")
MP4BOX = shutil.which("MP4Box") or shutil.which("mp4box")
A_, B_, C_ = 0.17883277, 0.28466892, 0.55991073
M = np.array([[0.6274, 0.3293, 0.0433], [0.0691, 0.9195, 0.0114], [0.0164, 0.0880, 0.8956]], np.float32)
SW = [0.2649]  # scene light of SDR white; set per plan from "hdr_white" (HLG signal level of SDR white, default 0.75 = ITU-R BT.2408)
def set_white(w):
    w = float(w); SW[0] = w * w / 3 if w <= .5 else (np.exp((w - C_) / A_) + B_) / 12
def srgb_to_hlg(rgb8):
    v = np.asarray(rgb8).astype(np.float32) / 255; lin = np.where(v <= .04045, v / 12.92, ((v + .055) / 1.055) ** 2.4)
    E = np.clip(lin @ M.T, 0, None) * SW[0]
    return np.where(E <= 1 / 12, np.sqrt(3 * np.maximum(E, 0)), A_ * np.log(np.maximum(12 * E - B_, 1e-6)) + C_)

MI = np.linalg.inv(M)
def hlg_to_srgb8(x):  # inverse of srgb_to_hlg (for decisions that look at the picture, e.g. auto dark text)
    E = np.where(x <= .5, x * x / 3, (np.exp((x - C_) / A_) + B_) / 12) / SW[0]; lin = np.clip(E @ MI.T, 0, 1)
    return (np.where(lin <= .0031308, lin * 12.92, 1.055 * lin ** (1 / 2.4) - .055) * 255).clip(0, 255).astype(np.uint8)

def hdr_match(pl, base, base8, alpha, t):
    """Speaker brightness for the HDR export, decided once per take: the speaker's whole brightness range is matched to the
    approved SDR picture (incl. its light lift) placed at HDR reference white (75% HLG), so the HDR file looks like the
    approved frame. Returns a luma LUT (or None). Background and graphics are untouched."""
    key = "hm%d" % R.seg_index(pl, t)
    if key not in R._bgc:
        lut = None; g8 = R.person_gamma(pl, base8, alpha, t); m = alpha > 200
        if m.sum() > 5000:
            wl = np.array([.2627, .678, .0593], np.float32); st = max(1, int(np.sqrt(m.sum() / 200000)))
            ms = m[::st, ::st]; yh = (base[::st, ::st][ms] @ wl); yt = (srgb_to_hlg(R.light(base8[::st, ::st], g8))[ms] @ wl)
            q = np.linspace(0, 1, 257); xs = np.quantile(yh, q); ys = np.quantile(yt, q)
            xs = np.maximum.accumulate(xs + np.arange(257) * 1e-6); lut = (xs.astype(np.float32), ys.astype(np.float32))
            print("HDR speaker level matched to the approved SDR picture (lift %.3f): median %.3f -> %.3f, 99%% %.3f -> %.3f" % (g8, xs[128], ys[128], xs[252], ys[252]), flush=True)
        R._bgc[key] = lut
    return R._bgc[key]

def apply_match(base, lut):
    wl = np.array([.2627, .678, .0593], np.float32); y = base @ wl; ny = np.interp(y, lut[0], lut[1]).astype(np.float32)
    return np.clip(base * (ny / np.maximum(y, 1e-4))[..., None], 0, 1)

def talking(pl): return list(dict.fromkeys(s for _, _, s in R.segments(pl, True)))
def kind(pl, nm):
    src = R.P(pl, pl["sources"][nm]); v = next(s for s in R.probe(src)["streams"] if s["codec_type"] == "video")
    dv = any("dv_profile" in sd for sd in v.get("side_data_list", []) or [])
    tr = v.get("color_transfer")
    return "HDR+DV" if dv and v.get("codec_name") == "hevc" else ("HDR-HLG" if tr == "arib-std-b67" else ("HDR-PQ" if tr == "smpte2084" else "SDR"))
def check(pl):
    ks = {nm: kind(pl, nm) for nm in talking(pl)}
    mode = "SDR" if all(k == "SDR" for k in ks.values()) else ("HDR+DV" if all(k == "HDR+DV" for k in ks.values()) else "HDR")
    return mode, ks

def prep_hdr(pl):
    fps = pl.get("fps", 30); Wc, Hc = R.canvas(pl); segs = R.segments(pl, True); names = talking(pl); ins, fc = [], []
    for nm in names: ins += ["-i", R.P(pl, pl["sources"][nm])]
    for i, (a, b, nm) in enumerate(segs):
        k = names.index(nm); kd = kind(pl, nm); ch = "[%d:v]trim=%.3f:%.3f,setpts=PTS-STARTPTS," % (k, a, b)
        if kd == "HDR-PQ": ch += "zscale=t=linear:npl=1000,format=gbrpf32le,zscale=t=arib-std-b67:p=bt2020:m=2020_ncl:npl=1000,"
        elif kd == "SDR": ch += "zscale=tin=bt709:pin=bt709:min=bt709:t=linear:npl=100,format=gbrpf32le,zscale=p=bt2020:t=arib-std-b67:m=2020_ncl:npl=203,"
        cr = R.auto_crop(pl, nm)
        if cr: ch += "crop=trunc(iw*%f/2)*2:trunc(ih*%f/2)*2:iw*%f:ih*%f," % (cr[2], cr[3], cr[0], cr[1])
        if pl.get("fit", "cover") == "cover": ch += "scale=%d:%d:force_original_aspect_ratio=increase:flags=lanczos,crop=%d:%d," % (Wc, Hc, Wc, Hc)
        else: ch += "scale=%d:%d:force_original_aspect_ratio=decrease:flags=lanczos,pad=%d:%d:(ow-iw)/2:(oh-ih)/2," % (Wc, Hc, Wc, Hc)
        fc.append(ch + "fps=%d,setsar=1,format=yuv420p10le[v%d]" % (fps, i))
    fc.append("".join("[v%d]" % i for i in range(len(segs))) + "concat=n=%d:v=1:a=0[vo]" % len(segs))
    R.sh(["ffmpeg", "-v", "error", "-y"] + ins + ["-filter_complex", ";".join(fc), "-map", "[vo]", "-c:v", "ffv1", "-color_primaries", "bt2020", "-color_trc", "arib-std-b67", "-colorspace", "bt2020nc", R.W(pl, "main_hdr.mkv")])

def read16(path, w, h):
    p = subprocess.Popen(["ffmpeg", "-v", "error", "-i", path, "-vf", "zscale=matrixin=2020_ncl:rangein=limited:range=full,format=gbrp16le", "-f", "rawvideo", "-pix_fmt", "rgb48le", "-"], stdout=subprocess.PIPE, bufsize=10**8)
    n = w * h * 6
    while True:
        b = p.stdout.read(n)
        if len(b) < n: break
        yield np.frombuffer(b, np.uint16).reshape(h, w, 3).astype(np.float32) / 65535

def unmix16(F, a):
    edge = (a > .02) & (a < .97)
    if not edge.any(): return F
    sm = 4; Fs = cv2.resize(F, (F.shape[1] // sm, F.shape[0] // sm), interpolation=cv2.INTER_AREA)
    ms = cv2.resize((a < .05).astype(np.float32), (Fs.shape[1], Fs.shape[0]), interpolation=cv2.INTER_AREA)
    B = cv2.resize(cv2.GaussianBlur(Fs * ms[..., None], (0, 0), 12) / (cv2.GaussianBlur(ms, (0, 0), 12)[..., None] + 1e-4), (F.shape[1], F.shape[0]))
    ae = np.maximum(a, .15)[..., None]; out = F.copy(); un = np.clip((F - (1 - ae) * B) / ae, 0, 1); out[edge] = un[edge]; return out

_c = {}
def compose16(pl, base, base8, alpha, t, elems, caps):
    """Same layering as reelkit.compose, in 16-bit HLG."""
    Wc, Hc = R.canvas(pl); act = [e for e in elems if e.alive(t)]; sg = pl.get("stage")
    for e in act:
        if e.el["type"] == "blur":
            x0, y0, w, h = [int(v) for v in (e.el["x"], e.el["y"], e.el["w"], e.el["h"])]; base = base.copy(); base[y0:y0 + h, x0:x0 + w] = cv2.GaussianBlur(base[y0:y0 + h, x0:x0 + w], (0, 0), 25)
    AA = alpha.astype(np.float32) / 255 if alpha is not None else None
    pan = next((e for e in act if e.el["type"] == "panel"), None)
    lut_ = hdr_match(pl, base, base8, alpha, t) if alpha is not None else None
    if lut_ is not None: base = apply_match(base, lut_)
    if sg and AA is not None:
        if "bg" not in _c: R._bgc.setdefault("alpha0", alpha); _c["bg"] = srgb_to_hlg(R.stage_bg(pl, base8))
        bg = _c["bg"]; s = sg.get("scale", 1.0)
        if s != 1: base = cv2.resize(base, (int(Wc * s), int(Hc * s)), interpolation=cv2.INTER_AREA); AA = cv2.resize(AA, (int(Wc * s), int(Hc * s)))
        w, h = AA.shape[1], AA.shape[0]; ox = int(Wc * sg.get("x", .5) - w / 2); oy = int(Hc * sg.get("y_bottom", 1.0) - h)
        if sg.get("center", True):
            key = "cx%d" % R.seg_index(pl, t)
            if key not in _c: hb = R.head_box(alpha); _c[key] = hb[0] if hb else Wc / 2
            ox = int(Wc * sg.get("x", .5) - _c[key] * s); tl, tr = R.take_edges(pl, R.seg_index(pl, t))
            if tl: ox = min(ox, 0) if w >= Wc else 0
            if tr: ox = max(ox, Wc - w)
        src = unmix16(base, AA) if not sg.get("outline", "#FFFFFF") and sg.get("clean_edge", True) else base
        F = np.zeros((Hc, Wc, 3), np.float32); A2 = np.zeros((Hc, Wc), np.float32)
        x0, y0, x1, y1 = max(0, ox), max(0, oy), min(Wc, ox + w), min(Hc, oy + h)
        if x1 > x0 and y1 > y0: F[y0:y1, x0:x1] = src[y0 - oy:y1 - oy, x0 - ox:x1 - ox]; A2[y0:y1, x0:x1] = AA[y0 - oy:y1 - oy, x0 - ox:x1 - ox]
        AA = A2
        if sg.get("outline", "#FFFFFF"):
            F = unmix16(F, AA) if sg.get("clean_edge", True) else F
            k = int(sg.get("outline_px", 6)); rim = cv2.dilate((AA > .43).astype(np.uint8) * 255, cv2.getStructuringElement(cv2.MORPH_ELLIPSE, (2 * k + 1, 2 * k + 1)))
            rim = cv2.GaussianBlur(rim, (0, 0), 1.2).astype(np.float32) / 255; col = srgb_to_hlg(np.array([[R.hexc(sg.get("outline", "#FFFFFF"))[:3]]], np.uint8))[0, 0]
            F = F * AA[..., None] + col * (1 - AA[..., None]); AA = np.maximum(AA, rim)
        spl = next((e for e in act if e.el["type"] == "split"), None)
        if spl is not None:  # same instant placement as reelkit: head under the divider, no movement
            if "dy" not in spl.cache: hb = R.head_box((AA * 255).astype(np.uint8)); spl.cache["dy"] = int(np.clip(Hc * spl.el.get("ratio", .45) + spl.el.get("head_gap", 60) - hb[1], 0, Hc * .6)) if hb else 0
            F = R.shift_down(F, spl.cache["dy"]); AA = R.shift_down(AA, spl.cache["dy"])
        if pan is not None and pan.el.get("move", False):
            pin, pout = R.env(t, pan.t0, pan.dur, .45, .45); k = pin * (1 - pout); ph = int(Hc * pan.el.get("height", .40))
            if "dy" not in pan.cache: hb = R.head_box((AA * 255).astype(np.uint8)); pan.cache["dy"] = int(Hc * pan.el["shift"]) if "shift" in pan.el else (int(np.clip(ph + 110 - hb[1], 0, Hc * .5)) if hb else int(Hc * .3))
            dy = int(pan.cache["dy"] * k); F = R.shift_down(F, dy); AA = R.shift_down(AA, dy)
        need_person = True
    else:
        bg, F = base, base; need_person = False
        if pan is not None:  # split layout: footage slides down, graphics panel on top with a soft edge
            pin, pout = R.env(t, pan.t0, pan.dur, .45, .45); k = pin * (1 - pout); ph_full = int(Hc * pan.el.get("height", .40))
            if "dy" not in pan.cache:
                hb = R.head_box(alpha) if alpha is not None else None
                pan.cache["dy"] = int(Hc * pan.el["shift"]) if "shift" in pan.el else (int(np.clip(ph_full + 110 - hb[1], 0, Hc * .5)) if hb else int(Hc * .3))
            dy = int(pan.cache["dy"] * k); ph = int(ph_full * k); fe = int(pan.el.get("feather", 140))
            F = R.shift_down(base, dy); AA = R.shift_down(AA, dy) if AA is not None else None
            if ph > 2:
                P_ = srgb_to_hlg(R.panel_img(pl, pan.el, Wc, ph + fe)); m = np.ones((ph + fe, 1, 1), np.float32); m[ph:] = np.linspace(1, 0, fe)[:, None, None]
                bg = F.copy(); bg[:ph + fe] = bg[:ph + fe] * (1 - m) + P_ * m
                if AA is not None: AA = AA.copy(); AA[:ph] = 0
                need_person = AA is not None
            else: bg = F
    comp = bg.copy(); R._bgc["curbg"] = R.stage_bg(pl, base8) if (sg and AA is not None) else base8; R._bgc["curbg_dynamic"] = not sg
    back = [e for e in act if e.behind and e.el["type"] not in ("blur", "panel")] if AA is not None else []
    front = [e for e in act if e not in back and e.el["type"] not in ("blur", "panel")]
    hb_now = R.head_box((AA * 255).astype(np.uint8)) if AA is not None else None
    def layer(es, with_caps=False):
        L = Image.new("RGBA", (Wc, Hc), (0, 0, 0, 0))
        for e in es: e.draw(L, t)
        if with_caps:
            caps.draw(L, t, hide=any(e.el.get("hide_captions", e.el["type"] in ("screen", "endcard") or (e.el["type"] in ("kinetic", "title", "steps") and e.el.get("pos") in ("chest", "lower", "caption", "bottom"))) for e in act), hb=hb_now)
        la = np.asarray(L); return srgb_to_hlg(la[..., :3]), la[..., 3:4].astype(np.float32) / 255
    if back: c, a = layer(back); comp = comp * (1 - a) + c * a
    if AA is not None and (back or need_person): comp = comp * (1 - AA[..., None]) + F * AA[..., None]
    ec = next((e for e in act if e.el["type"] == "endcard"), None)
    if ec is not None:  # front graphics go under the end-card blur too (same as reelkit)
        c0, a0 = layer([e for e in front if e is not ec and e.el["type"] != "flash"]); comp = comp * (1 - a0) + c0 * a0; front = [e for e in front if e is ec or e.el["type"] == "flash"]
        k = R.ease_out((t - ec.t0) / .5); sm = cv2.resize(cv2.GaussianBlur(cv2.resize(comp, (Wc // 6, Hc // 6)), (0, 0), 4), (Wc, Hc)); comp = comp * (1 - k) + sm * .6 * k
    if any(e.el["type"] == "twotier" and "spr" not in e.cache for e in front): R._bgc["curframe"] = hlg_to_srgb8(comp)
    c, a = layer(front, True); comp = comp * (1 - a) + c * a
    return np.clip(comp, 0, 1)

def rpu_for(pl, n_out):
    fps = pl.get("fps", 30); seqs = []; segs = R.segments(pl, True)
    for k_, (a, b, nm) in enumerate(segs):
        src = R.P(pl, pl["sources"][nm]); hv = R.W(pl, "dv_%s.hevc" % nm); rp = R.W(pl, "dv_%s.bin" % nm)
        if not os.path.exists(rp):
            R.sh(["ffmpeg", "-v", "error", "-y", "-i", src, "-c:v", "copy", "-bsf:v", "hevc_mp4toannexb", "-f", "hevc", hv]); R.sh([DV, "extract-rpu", hv, "-o", rp], stdout=subprocess.DEVNULL); os.remove(hv)
        total = int(subprocess.run([DV, "info", "-i", rp, "-s"], capture_output=True, text=True).stdout.split("Frames: ")[1].split()[0])
        num, den = next(s_ for s_ in R.probe(src)["streams"] if s_["codec_type"] == "video")["r_frame_rate"].split("/"); sfps = float(num) / float(den)
        cnt = int(round((b - a) * fps)) if k_ < len(segs) - 1 else n_out - sum(int(round((y - x) * fps)) for x, y, _ in segs[:-1])
        seqs.append((rp, total, [min(total - 1, int(round((a + i / fps) * sfps))) for i in range(cnt)]))
    parts = []
    for j, (rp, total, idx) in enumerate(seqs):
        keep = sorted(set(idx)); rm, prev = [], -1
        for kk in keep + [total]:
            if kk - prev > 1: rm.append("%d-%d" % (prev + 1, kk - 1))
            prev = kk
        js = R.W(pl, "dv_edit_%d.json" % j); out = R.W(pl, "dv_part_%d.bin" % j); ed = {"remove": rm} if rm else {}
        dup = len(idx) - len(keep)
        if dup > 0: ed["duplicate"] = [{"source": len(keep) - 1, "offset": len(keep), "length": dup}]
        json.dump(ed, open(js, "w")); R.sh([DV, "editor", "-i", rp, "-j", js, "-o", out], stdout=subprocess.DEVNULL); parts.append(out)
    allb = R.W(pl, "dv_all.bin")
    with open(allb, "wb") as f:
        for p_ in parts: f.write(open(p_, "rb").read())
    return allb

def render(pl, out):
    set_white(pl.get("hdr_white", .75))
    mode, ks = check(pl)
    if mode == "SDR": print("SDR footage (%s): keep the normal SDR render, no HDR export." % ks); return
    if mode == "HDR+DV" and not (os.path.exists(DV) and MP4BOX): print("Dolby Vision tools missing (dovi_tool / MP4Box): run setup.sh with HDR=1. Exporting HLG HDR without Dolby Vision."); mode = "HDR"
    Wc, Hc = R.canvas(pl); fps = pl.get("fps", 30); elems, caps = R.setup_plan(pl)
    prep_hdr(pl); R.mix_audio(pl); hv = R.W(pl, "hdr.hevc"); i = 0
    enc = subprocess.Popen(["ffmpeg", "-v", "error", "-y", "-f", "rawvideo", "-pix_fmt", "rgb48le", "-s", "%dx%d" % (Wc, Hc), "-r", str(fps), "-i", "-",
                            "-vf", "zscale=matrix=2020_ncl:range=limited:rangein=full,format=yuv420p10le", "-c:v", "libx265", "-preset", "medium", "-crf", "16",
                            "-x265-params", "colorprim=bt2020:transfer=arib-std-b67:colormatrix=bt2020nc:range=limited:repeat-headers=1:log-level=error", "-f", "hevc", hv], stdin=subprocess.PIPE)
    has_a = os.path.exists(R.W(pl, "alpha.mkv")); al = R.reader(R.W(pl, "alpha.mkv"), Wc, Hc, 1, "gray") if has_a else None; sdr = R.reader(R.W(pl, "main_cut.mp4"), Wc, Hc)
    for base in read16(R.W(pl, "main_hdr.mkv"), Wc, Hc):
        a = next(al, None) if al else None; b8 = next(sdr, None)
        if b8 is None: break
        enc.stdin.write((compose16(pl, base, b8, a, i / fps, elems, caps) * 65535).astype("<u2").tobytes()); i += 1
        if i % 300 == 0: print("HDR rendered %.1fs" % (i / fps), flush=True)
    enc.stdin.close(); enc.wait(); vid = hv
    if mode == "HDR+DV":
        R.sh([DV, "inject-rpu", "-i", hv, "--rpu-in", rpu_for(pl, i), "-o", R.W(pl, "hdr_dv.hevc")], stdout=subprocess.DEVNULL)
        tmp = R.W(pl, "hdr_dv_video.mp4")
        if os.path.exists(tmp): os.remove(tmp)
        R.sh([MP4BOX, "-quiet", "-add", R.W(pl, "hdr_dv.hevc") + ":dvp=8.4:fps=%d" % fps, "-new", tmp], stdout=subprocess.DEVNULL, stderr=subprocess.DEVNULL); vid = tmp
    R.sh(["ffmpeg", "-v", "error", "-y", "-i", vid, "-i", R.W(pl, "mix.wav"), "-map", "0:v", "-map", "1:a", "-c:v", "copy", "-c:a", "aac", "-b:a", "256k", "-tag:v", "hvc1", "-strict", "unofficial", "-movflags", "+faststart", out])
    v = next(s for s in R.probe(out)["streams"] if s["codec_type"] == "video"); dvp = [sd.get("dv_profile") for sd in v.get("side_data_list", []) or [] if "dv_profile" in sd]
    ok = v.get("color_transfer") == "arib-std-b67" and (mode != "HDR+DV" or dvp == [8]) and (int(v["width"]), int(v["height"])) == (Wc, Hc)
    print("HDR QA %s | %s | %sx%s | HLG %s | Dolby Vision %s | %d frames" % ("PASS" if ok else "CHECK", out, v["width"], v["height"], v.get("color_transfer") == "arib-std-b67", "profile %s" % dvp[0] if dvp else "none", i))

def view(src, t, out, ref=None):
    W_, H_ = [int(R.probe(src)["streams"][0][k]) for k in ("width", "height")]
    raw = subprocess.run(["ffmpeg", "-v", "error", "-ss", str(t), "-i", src, "-frames:v", "1", "-vf", "zscale=m=2020_ncl:r=tv:t=arib-std-b67:p=bt2020,format=gbrpf32le",
                          "-f", "rawvideo", "-pix_fmt", "gbrpf32le", "-"], capture_output=True).stdout
    g, b, r = np.frombuffer(raw, np.float32)[:3 * W_ * H_].reshape(3, H_, W_); im = hlg_to_srgb8(np.clip(np.stack([r, g, b], -1), 0, 1))
    Image.fromarray(im).save(out, quality=90); print("view:", out)
    if ref:
        rf = np.asarray(Image.open(ref).convert("RGB").resize((W_, H_))).astype(np.float32); wl = np.array([.2126, .7152, .0722], np.float32)
        a, bb = im.astype(np.float32) @ wl, rf @ wl; print("brightness vs %s: whole frame %+.1f%%" % (ref, 100 * (a.mean() / max(bb.mean(), 1) - 1)))
        for nm, (y0, y1) in (("top third", (0, H_ // 3)), ("middle third", (H_ // 3, 2 * H_ // 3)), ("bottom third", (2 * H_ // 3, H_))):
            print("  %-13s %+.1f%%" % (nm, 100 * (a[y0:y1].mean() / max(bb[y0:y1].mean(), 1) - 1)))

if __name__ == "__main__":
    c = sys.argv[1] if len(sys.argv) > 1 else ""
    if c in ("check", "render"):
        pl = R.load(sys.argv[2])
        if c == "check": m, ks = check(pl); print(m, ks)
        else: render(pl, sys.argv[3] if len(sys.argv) > 3 else os.path.splitext(R.P(pl, pl.get("output", "final.mp4")))[0] + "_HDR.mp4")
    elif c == "view": view(*sys.argv[2:6])
    else: print(__doc__)
```