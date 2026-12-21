# Taste profile

**This file is yours to edit.** It's the set of defaults the agent follows on every video. When a rule here and a shot list disagree, the rule here wins. Tool mechanics live in `borumi-learnings.md`; this file is about taste.

## How to make it yours
1. Either edit the worked example below (keep what fits, change the numbers, delete the rest), or start from the blank `taste-rules.template.md` and save it over this file.
2. During every edit, each time you approve or reject something, ask Claude to add a row: **the rule, and why, in your own words.** The "Why" column is what lets the agent apply a rule to situations it hasn't seen instead of copying it blindly.
3. Keep rules concrete: numbers (LUFS, seconds, scale), names of sounds and tracks, what you said.

---

# Worked example: the author's profile

These are the rules of the skill's author (Frank, Nillard Ltd), built from his feedback on two real edits in October 2026: an 11-minute talking-head video and a 22-minute screen-share tutorial. Each row records what he asked to change and why, or what he explicitly approved.

The profile has two parts. **Use the long-form part for YouTube videos and the short-form part for vertical reels and shorts.** "Working with him" at the end applies to both.

# Long-form (YouTube videos)

## 1. Sound design

| Rule | Why |
|---|---|
| A **soft, smooth whoosh on every switch to a full-screen clip**, peak on the cut, at about −33 LUFS. Nothing on the return to the face. | Approved as-is. Borumi's built-in whooshes sounded "too cartoonish". |
| A **soft whoosh on chapter cards**, peak on the cut hidden inside the card. | Approved. |
| **Detail sounds** (pops, ticks, slides) at about **−36 LUFS on the file, roughly 15 dB under the voice** (voice ≈ −21 LUFS). | At −39 LUFS and dull he couldn't hear them. At −24 to −26 LUFS: "much lower, I can't hear me speak". |
| **Photo cards landing:** **one** short card or paper slide, the same sound for every card. | Rejected soft hits with a treble boost ("some high ping sound") and a heavy paper glide ("like moving a piece of rock"). |
| **Complex animations get a layered sound design matched frame by frame**, mixed into one stereo file: a tick per element appearing (crisp tick layered with a wood tick), a sweep for arrows or paths, a rising, thinning tick ripple for crowds filling in. | "Perfect", "amazing". |
| **Balance layers by short-term loudness, not peak.** In the loudest 100 ms, ticks sit level with or 1–2 dB above the sweep (tick peak ≈ 1.6× sweep peak). | First version: "I can't hear the dots at all, only the arrows". |
| **Pan moving elements with the motion** (equal-power, about −0.8 → +0.8 across the travel). | Got "amazing". |
| **Start with a few sounds, expand once approved.** Send a 5–10 s preview export for every audio change. | "Not too many… start with a few and then add some more." He judges by ear. |
| Use sounds from his own licensed pack, with pre-levelled copies in a kit and a README. | Consistency and licensing. |
| Counters landing don't need a sound by default. | Early rule; later accepted at the quiet level. |

## 2. Music

| Rule | Why |
|---|---|
| **Intro:** his signature track (Deep Urban by Eugenio Mininni, Mixkit: warm deep-house, ~120–125 BPM, bass-forward), from the same section on every video (0:45 in). It pauses under a montage and resumes where it stopped. | "It's the exact vibe I'm looking for." Same section = a recognisable opening. |
| **Body music is sparse and chill:** few instruments, low energy, steady. Punchy deep-house only for the intro and payoff moments. | "We don't want too much going on… that distracts the viewer from me explaining." |
| **One track per chapter**, each change hidden under a chapter card, starting on the section he liked (e.g. Autofahren from 1:40). | He asked to "trim to the favourite part early" and wanted more of the part he liked. |
| Level: **−41 LUFS (≈ 20 dB under the voice)**, silent under playbacks. | "I like the music." |
| **Auditions:** reference first, then each candidate 10 s alone and 10 s under his voice at −20 dB. Candidates ranked by busyness and voice-band share. Offer 4–5. | How every track so far was picked. Under-the-voice is the real test. |
| Rejected: Lo-Fi 04 (Lily J); Hazy After Hours (replaced by more Autofahren). Liked: Autofahren, Smooth Jazz (Francisco Alvear), Focus on Yourself (Eugenio Mininni). | His feedback. |
| Free, YouTube-safe sources only, with a `CREDITS.md`. | Standing rule. |

## 3. Captions

| Rule | Why |
|---|---|
| **Style:** yellow text (#FFE200), Helvetica Neue, size 48, sentence case, no word highlighting, on a **dark translucent box** (black at alpha 190, padding 0.5 / 0.3, radius 14, no stroke). | He asked for "professional, minimalist, old VHS tape yellow captions". An outline-only version became unreadable over white pages; the box fixed it. |
| **Split per layout** on screen shares: centred under the screen on screen views, bottom on face views. | Keeps them clear of the face bubble. |
| **No captions over playbacks, montages or external clips** where someone talks. | They have captions burned in; doubled captions look broken. |
| **Proofread before captions go live.** His usual mishearings: Cloud/Clone/Cloco → Claude (Code); Burumi/Burubi/Forumi → Borumi; Tela → Tella; CapCon → CapCut; "scale" → skill; "police" → polished. | Wrong product names on screen look careless. |
| Nothing else sits in the caption band (pills, labels, CTAs stay above ~y 880 at 1080p). | A link pill collided with captions. |

## 4. Cuts, transitions, timing

| Rule | Why |
|---|---|
| **Every content cut gets the join check:** read the two sentences together, 300–600 ms pause, no clipped word, send him the join. | "This is the most important." The first trial caught a cut that dropped "So the" because transcript timing drifted. |
| **Fillers:** cut uh/um, his tag "right?", quick repeats and hidden held "uhh"s. Keep "very very", "super super" (emphasis) and real short words ("edited **a** YouTube video"). | He flagged a hidden "uhh" himself, and a cut "a" that broke the sentence. |
| **Long pauses:** trim pauses ≥ 0.75 s to ~0.4 s, mid-sentence ones first; he picks from a numbered list. | Approved the recommended set from a 28-item scan. |
| **A full-screen clip near a cut must end at least 50 ms after the cut.** | Ending 60–140 ms before left a flash of the old shot ("the cut was a bit loose"). |
| **Chapter cards readable for about 2 s.** | "Doesn't give the user the time to read." |
| **Every graphic fades fully out before it ends.** | 11 clips were popping off while still visible. |
| **Zooms:** slow pure-scale into the screen centre, one continuous move; end only on a hard cut or under a full-screen clip. | "I just want a simple zoom… doesn't change the XY axis." |
| **Punch-ins (1.4×, instant) on funny or cheeky lines**, 2–3 per section max. | He chose the top of the 1.2–1.4× range; a softer punch looked too weak at 1080p. |
| When a bug shows up in one place, **audit the whole video** for it. | He appreciated the sweep. |

## 5. What goes on screen

| Rule | Why |
|---|---|
| **Real material over motion graphics:** real pages scrolled to the line with a highlight, real clips, real people. | "Less motion graphics… more real examples." |
| **Highlight exactly what he names** on a screen share ("base layer", "sound effects row" lights up as he says it). | Called it the best part ("you are the goats"). |
| **Explain with his real material:** take a real frame apart into its layers (exploded view, each layer tagged as he names it), then put it back together. | Same praise. Generic diagrams read as filler. |
| **"You can see / over here / right here" means the screen**, even if his cut had his face there. | He flagged a "you can see the result over here" shown on his face. |
| **Show the dictation:** when he dictates a prompt, the recording indicator and the input are zoomed and highlighted until the dictation really ends. | Viewers should see his words turn into the prompt. |
| **Source pills carry no dates.** | He wants videos to stay timeless. |
| **When the line describes a behaviour or feeling, show a person doing it**, with a light UI layer on top. | Words or abstract cards read as filler there. |
| **Lists hold parallel items only.** A result is an outcome line with a connector, not one more card. | "It seems like an extra option." |
| **Show cause before effect**, even when he says the effect first. | "Show 'enjoy it' first, and then 'get good faster'." |
| **Track record:** his channel → Popular tab → top view counts highlighted → him in a top video with its real view count. | "Emphasise the videos that perform really well." |
| **Objects look like the real thing; lines visibly attach** to what they connect. | A flat "TV" was rejected; "make the lines actually touch the phone". |
| **Never invent numbers or earnings.** Only numbers he says or live ones on screen. | An untrue claim had to be cut. |
| **No redundant labels.** Don't tag an image with what he's saying at that moment. | The voice already says it. |
| **No spinners, blank loads or app-switch flashes** on screen; cover them with a still from the same recording. | The reviewer pass flags these every time. |
| Real-world footage gets a documentary grade (faded warm, grain, vignette, 2.39 bars, slow push). | "Professional documentaries" look. |
| **Opener:** his face in the normal background for the first words, then a **full-screen** graphic, then a **hard cut** back to him. | Chosen over keeping the cutout on a white backdrop for the whole opener: the full-screen gives the scene change and room for bigger cards. |
| **CTA proof:** after the logo reveal, a live recording of the real landing page with a slow push to the headline and a ring on the signup button. | "So viewers see it is legit and clickable" (his idea). |
| **Comparisons as countable icons** ($ coins popping in one by one) rather than bars. | "Instead of a bar… dollar icons appearing one after another." |
| **Screenshots with private data get redacted** (dates, times, reference and invoice numbers), keeping the company name and amount. Confirm with him. | Proof without leaking details. |

## 6. Visual style
- House style: **Apple-clean** (light ground, Geist, one accent highlight, fade + rise + blur). On the tutorial a **sketch** style (cream tags, mono labels, drawn ink, orange accent) for tags and rings.
- His real taste is **Vox paper collage**, used as an intro cold open; Apple-clean after. Build one sample beat first for anything new.

# Short-form (reels and shorts)

Vertical 9:16 reels for Instagram (first series: @getdollyyy, Dolly product reels, December 2026). When the project is a reel, use this part instead of the long-form part. Rules marked *(tentative)* have not been tested on a finished reel yet.

## Format

| Rule | Why |
|---|---|
| **Copy a proven reel format 1:1 and change only the content.** Match the source's level of polish. | Polished AI art on a crude format was rejected. The format is what is proven, not the art. |
| **Canvas 1080×1920, 9:16.** Export vertical, not the 3840×2160 `best` preset. *(tentative: check that Borumi can set a vertical canvas through MCP, else set it in the app)* | Instagram reels are vertical. A 16:9 export gets letterboxed. |
| **Length 45 to 60 s.** One hook, three steps, one call to action. | The model reels (@mr.pynk, Pozy, PlugKit) hit at 27 to 74 s with this skeleton. |
| **Split screen:** screen recording on top, graphic or product UI below. | The format that works for tool demos. Cartoon or avatar only as an optional 2 s hook. |
| **No face by default.** Ask before adding him. | Voiceover series by decision. |

## Layout

| Rule | Why |
|---|---|
| **Title and icons above the head zone, eyes on the upper third, captions under the chin.** | Keeps the reading order top to bottom and clear of the subject. |
| **Everything that matters sits inside the safe zone** (see the safe-zone table below). | Instagram draws its own buttons and text over the edges of every reel. |
| **On-screen title on frame 1, a different title for each hook.** | The same body is reposted with new hooks. Frame 1 is what the feed shows. |

### Safe zone (dead areas at 1080×1920)

Sizes are a starting point. *(tentative: confirm against a screenshot of a real reel on a phone, then fix the numbers here)*

| Dead area | Where | Size (px) | What has to stay out |
|---|---|---|---|
| Top bar | full width, top edge | top 220 | titles, logos, the hook text |
| Engagement column | right edge: likes, comments, share, save, audio | right 140, from y 900 to the bottom | logos, step badges, UI being highlighted, captions |
| Caption and username bar | full width, bottom edge: username, follow, caption text, audio name | bottom 420 | captions, the "DOLLY" call to action, the comment UI graphic |
| Comments sheet | bottom half when a viewer opens comments | lower 50% | nothing critical in the last 3 s, keep the keyword visible above y 960 too |

- **Working area:** x 60 to 940, y 220 to 1500. Captions sit at the bottom of it (about y 1300 to 1500), above the caption bar.
- **Frame-1 title** sits just below the top bar (y 240 to 520), so it is also inside the 4:5 crop the profile grid shows.
- **Check every reel** with a transparent safe-zone overlay PNG on top of the export before posting. Anything important under a dead area gets moved, not shrunk.

## Visuals

| Rule | Why |
|---|---|
| **Something moves in every frame. Text stays still.** | A still frame loses the scroll. Moving text is hard to read. |
| **Explain with real UI and visuals, not labels. One short label per beat at most.** | Same as section 5: real material over graphics. |
| **Real brand logos for partners and platforms, never typed names.** | Logos read in a fraction of a second. Typed names look cheap. |
| **A visual change every 1 to 3 s.** *(tentative)* | Long-form pacing (6 to 10 s) is too slow for a reel. |
| **UI zooms 1.8 to 2.4×, highlight exactly what the voiceover names.** | Text has to be readable on a phone. Same rule as `tutorial-mode.md`. |
| **Numbered badges for the steps (1, 2, 3).** | The numbered payoff is part of the proven format (Pozy step counter). |
| **Graphics follow the Dolly brand guideline.** | One world for the whole series. |

## Captions

| Rule | Why |
|---|---|
| **Captions always on, except where a graphic already shows the same words.** | Most reels are watched muted. Doubled words look broken. |
| **The keyword always in quotes: "DOLLY".** | Tells the viewer exactly what to comment. |
| **Fix product names before captions go live** (Claude, Dolly). | Same as section 3. |

## Sound

| Rule | Why |
|---|---|
| **Ready-made realistic voiceover.** No voice cloning. | Decision for this series. Move to a local open-source voice only if the series proves out. |
| **Lo-fi music under the voice.** Level set by ear on a preview. *(tentative: the −41 LUFS body level is likely too quiet for a reel)* | The model reels use voiceover plus lo-fi music. |
| **Sound effects match the material: light clicks, ticks, swishes. No bass thumps.** | Same family as section 1 detail sounds. Thumps were rejected. |
| **Layered tick ripple for icons appearing** (for example 8 platform logos lighting up). | Section 1 layered design, which got "amazing". |
| **Export normalised to −14 LUFS.** | Same target as long-form. |

## Copy

| Rule | Why |
|---|---|
| **Plain and direct. State the capability and move on.** No quips, no metaphors, no "no more X", no em dashes. | His voice for this series. |
| **Never claim a feature works until a real run is recorded.** No "I tested it" line before that. | Honesty. The "I'm building a connector" reels also flopped (about 150 plays). |

## Skip on reels
Section map, join check, filler and pause pass (generated voice has no fillers), face layouts, punch-ins, behind-the-speaker graphics, chapter cards, the Deep Urban intro track.

# Both formats

## Working with him
- He dictates by voice: ask in plain prose, not multiple-choice prompts.
- Say "intro", not "hook", on long-form. On reels the brief says "hook" for the first 3 s.
- Timestamps he sends are exact; find the cause at frame level before fixing.
- He edits in Borumi himself between sessions. Re-read the live timeline every session, keep his edits, and only flag big deletions.
- After each section, run the reviewer-agent pass before showing him, and send short clips for anything he has to hear.
