# Marketing Video Process

> **Scope.** The standard process for an app's first set of marketing videos: one short intro plus one video per headline feature, built as motion graphics timed to a recorded voiceover, then published to YouTube with titles, descriptions, thumbnails and cross-promotion. Reference implementations: **Evident** (five videos, November 2026) and **Throttle** (six videos on a new channel, December 2026).

Written 2026-11-22 from the Evident build and revised 2026-12-10 after Throttle, the second app to follow it. Every app in the portfolio should be able to follow this and end up with a matching set. What changed on the second run is marked "Second run".

The one-line version: **the founder records the voice, the picture is a single HTML page rendered frame by frame, and nothing is rendered in full until a still-frame storyboard is approved.**

---

## 1. The principles behind every decision

1. **Voice first, picture second.** The script is recorded before any animation exists. Every on-screen beat is timed to a word in the recording, never the other way round.
2. **Stills before renders.** A full render takes minutes and hides layout problems in motion. Review a storyboard of still frames, fix layout there, then render once. Small spacing tweaks can go straight to render.
3. **Only claim what the product does today.** Trace each claim to working code before it goes in a script. No statistics unless they are ours and current. Numbers inside mock-ups are examples and should look like examples.
4. **The audience is the buyer.** For our apps that is the merchant or operator, not their customer. Open on their problem.
5. **One look across the series.** Same splash, same closing card, same fonts and palette, same music, same thumbnail system. A viewer who sees two videos should know they belong together. The look is written down per app in a video guide (section 3a), not left in the source files.
6. **Each app looks like itself.** The process is shared; the look is not. Colours, fonts and the accent style come from that app's own site. Throttle's first storyboard borrowed Evident's serif italic and was sent back.
7. **Say what was not checked.** The build agent cannot hear audio. Every audio change is reported as "made, not listened to" and a person listens before it ships.

---

## 2. What to make

| Video | Length | Job |
|---|---|---|
| **Intro** | 30 to 40 s | What the app is, in one sentence, and what it covers. Two shapes so far (section 4). |
| **One per headline feature** | 55 to 80 s | What the feature is for, how it works, who stays in control, how to migrate in. Ends by naming the other features. |

Evident's set: Intro, Reviews, Rewards, Galleries, FAQs. Throttle's set: Intro, Checkout, Subscriptions, Quotes, Payments, Imports. Pick the features a buyer would search for by name.

A "why us" video, with the argument against the alternatives, is a separate video. Keep it out of the intro.

Publish the intro first, then the features over a couple of hours on the same day.

---

## 3. The stack

| Piece | What it is |
|---|---|
| **`promo.html`** | The whole animation. One 1920x1080 page with a `render(t)` function. Elements carry their own timing as `data-in` / `data-out` seconds. |
| **`render.mjs`** | Playwright opens the page, calls `render(t)` for every frame at 30 fps, and pipes PNG screenshots into ffmpeg. Also writes single stills. |
| **`build.sh`** | Renders the picture, then mixes polished voice and music. `./build.sh mix` remixes without re-rendering. |
| **ffmpeg** | Encoding, voice polish, music edit, final mix, loudness. |
| **faster-whisper** | Word-level timestamps for the voiceover recording (`small.en`, CPU). |
| **Recording app** | Anything that produces a clean mono or dual-mono track. Evident used Ecamm. |
| **Music** | One track for the whole series. Evident generated candidates with the ElevenLabs Music API and kept one. |
| **YouTube Studio** | Publishing. Driven through a browser session signed in as the channel owner. |
| **vidIQ (optional)** | Keyword research and title scoring. Its channel connection is one channel per plan, so do not rely on it for writes to a second channel. |

Each video is a self-contained folder:

```
marketing-videos/<app>-<video>/
  promo.html  render.mjs  build.sh  README.md
  vo.wav  vo-polished.wav
  music/            the series track, edited to this video's length
  recording/        original recording, full.wav, full16k.wav, transcript.json, transcribe.py
  stills/           times.txt, sheet.html, storyboard.jpg
  renders/          <name>-no-music.mp4, <name>-final.mp4
  logo.svg  icon.svg  fonts
```

Requirements: `node`, `ffmpeg`, Playwright (any local install; import it by path), Python 3.12 with `faster-whisper` and `numpy`.

**Second run: a batch of feature videos from one generator.** Throttle's five feature videos were written, recorded and built together. Instead of five hand-edited pages, one script holds the shared CSS, the engine and a few helpers (headline, scene, mock-up card, the turn, the hand-off), with one function per video that returns its beats. Running it writes each folder's `promo.html` and `stills/times.txt`. A fix to the shared look then reaches every video, and a new feature video is one new function. Edit the generator, never the generated page.

---

## 3a. The app's video guide

Each app keeps one file beside its video folders, `<app>-series.md`. It is the brand guide for that app's videos and the first thing read before making another. Start it when the look is taken from the site, before the first storyboard, and fill each part in the moment it is decided.

| Section | What it records |
|---|---|
| Channel | URL and ID, playlist, trailer, banner, channel links, the answers given to the upload questions, anything YouTube has locked and the date to try again |
| Published videos | Folder, length, video ID, title, and which video each end screen points to |
| What every video has in common | The five to seven fixed things a viewer would recognise |
| Look | Colour tokens with their use, type faces and sizes, the accent rule, the scene layouts with positions, the parts mock-ups are built from, motion timings, splash and closing card |
| Sound | Who records and how, the series music track with tempo and bar length, how to extend it |
| Words | Who the script speaks to, what the product is called, the sentences repeated word for word in every video, the claims that are easy to get wrong |
| Titles and descriptions | The title pattern, the closing block and call to action, the hashtag rule |
| Thumbnails and banner | Source, which version is live, tone rules |
| Adding a video | The numbered steps for this series: what to copy, the current end-screen chain, which older descriptions need the new link |
| Not checked | What nobody has verified |

Keep it describing the series as published. A guide that still says "nothing published yet" after a launch misleads whoever makes the next video.

---

## 4. Stage 1. Script

Write the script as short spoken lines, one idea each. A line becomes one headline on screen, so if it does not fit in about ten words it is two lines.

**Feature video shape** (each beat is one to three lines):

1. **Hook.** The buyer's problem, stated plainly. *"Every product page has a question that stops the sale."*
2. **Why it matters.** Two or three consequences.
3. **The turn.** *"That's what [App] [Feature] is for."* Use the same sentence in every video.
4. **How it works.** The main flow in order, as the user meets it.
5. **Control.** What the owner decides and approves. *"Nothing goes live until you approve it."*
6. **Fits what you have.** Integrations, placement options, performance.
7. **Migration.** *"Already have this somewhere else? Import it."*
8. **Hand-off.** *"And [feature] is just the start. [Other features]. All in one app."*
9. **End card.** Logo and the site address. No voice needed.

**Intro shape.** Two so far:

- *An app that replaces several tools* (Evident): the pile-up of separate tools, what it costs, the single answer, what it covers, platforms, migration.
- *A platform* (Throttle): say only what it is. Name, one-line definition, the modules, the ways to sell, what the customer keeps control of, integrations, who can work with it, a two-line close, the domain. No critique of other platforms and no pricing.

**Second run.** The turn and the hand-off are spoken word for word in every video of a series; write them once in the app's guide. Leave out the migration line when the app cannot import that feature's data. Expect several drafts: Throttle's intro took five, and the earlier ones became the parked "why" video.

Rules:

- Benefits get the accent colour; problem statements and questions do not (see section 7).
- No specific statistics.
- Check every claim against the product. If a feature works on one platform only, the script must not imply otherwise.
- Read it aloud before recording. Cut anything that is hard to say.

---

## 5. Stage 2. Record and transcribe

1. The founder records the whole script in one sitting. Restarts and second takes are fine; leave them in the file. For a batch, one recording file per video.
2. Extract audio: a full-quality WAV for the mix and a 16 kHz mono WAV for transcription.
3. Transcribe with word timestamps. Load the audio as a numpy array (passing a file path can fail inside the decoder):

```python
import json, sys, wave, numpy as np
from faster_whisper import WhisperModel
m = WhisperModel("small.en", device="cpu", compute_type="int8")
wf = wave.open(sys.argv[1])
a = np.frombuffer(wf.readframes(wf.getnframes()), np.int16).astype(np.float32) / 32768
segs, _ = m.transcribe(a, word_timestamps=True, vad_filter=False,
                       initial_prompt="<app name, feature names, platform names, domain>")
out = [{"start": s.start, "end": s.end, "text": s.text,
        "words": [{"w": w.word, "s": w.start, "e": w.end} for w in s.words]} for s in segs]
json.dump(out, open(sys.argv[2], "w"), indent=1)
```

4. Where a take was restarted, the model can repeat or invent text. Transcribe each take on its own time range and compare.
5. Choose the takes and write down the mapping in the README: recording seconds to video seconds.
6. If the founder says a line differently from the script, the picture follows the recording.

---

## 6. Stage 3. Cut and polish the voice

**Cutting.** Leave about 1.3 to 1.6 s before the first word for the splash. Cut between sentences only.

- A cut placed at the edge of detected silence can clip the tail of a word. Measure the level in 50 ms steps and cut where it has fallen to the room floor.
- When two pieces must join tightly, overlap the tail of the first under the start of the second (`amix`) instead of sliding the timeline. Picture timing then stays put.

**Polish chain** (ffmpeg audio filters, applied before cutting):

```
volume=<gain>dB,highpass=f=80,
equalizer=f=140:t=q:w=0.9:g=1.5,equalizer=f=320:t=q:w=1.0:g=-2.5,
equalizer=f=3500:t=q:w=1.2:g=2.5,highshelf=f=10000:g=1.5,
acompressor=threshold=-20dB:ratio=3:attack=8:release=120:makeup=2.5,
deesser=i=0.4:m=0.5:f=0.5:s=o
```

then, after cutting, `loudnorm=I=-16:TP=-1.5:LRA=11`.

- `<gain>` brings every recording to the same peak before the compressor, so the videos match. Evident used a peak of about -16.8 dB.
- Do not add noise reduction (`afftdn`) to a recording that is already clean. On a quiet recording it produced audible fuzz and a hollow echo.
- Produce a 30-second raw and polished pair for the founder to compare by ear.
- The voice file must be exactly as long as the picture. Pad it with silence after the loudness pass, which can return a file a few milliseconds short. Write the cut as a script so a re-cut is one command.

---

## 7. Stage 4. Build the picture

**Engine.** Elements declare when they appear and leave; one function sets every element's state for a given time. Because the page is a pure function of `t`, any frame can be rendered alone, which is what makes stills cheap.

```html
<div class="headline side" data-in="12.8" data-out="15.2">Evident puts it all into <b>one fast app.</b></div>
```

```js
const cl = x => Math.max(0, Math.min(1, x));
const p  = (t, a, d) => cl((t - a) / d);            // progress of an animation starting at a, lasting d
const eo = x => 1 - Math.pow(1 - x, 3);             // ease out
const timed = [...document.querySelectorAll('[data-in]')].map(el => ({
  el, a: +el.dataset.in, b: el.dataset.out ? +el.dataset.out : 1e9 }));

function render(t) {
  for (const o of timed) {
    const i = p(t, o.a, .5), out = p(t, o.b, .3);
    o.el.style.opacity = eo(i) * (1 - out);
    o.el.style.transform = `translateY(${(1 - eo(i)) * 26 - out * 14}px)`;
  }
  // scene-specific motion goes here, each also written as a function of t
}
render(0);
```

Evident's page adds a few more attributes on the same idea: `data-pop` (scale in), `data-dx` (slide sideways), `data-fill` (stars lighting up), `data-wire` (a line drawing itself), `data-gw` (a bar growing), `data-type` (text typing out). Add only what a video needs.

**Layout that worked:**

- 1920x1080. Light canvas with a faint dot grid. Product mock-ups on white cards with soft shadows.
- One headline at a time, in a fixed column, timed to the line being spoken.
- Mock-ups are simplified drawings of the real admin and storefront screens, not screenshots. Use the app's own palette and fonts.
- Splash at the start (logo, about 1.4 s). Closing card at the end: dark background, logo, a one-line call to action with the domain, held for about five seconds.

**Accent rule.** In a headline, one phrase is emphasised. Brand colour for a benefit. Ink (black) only for a problem statement or a question. Keep this consistent; a benefit in black reads as a mistake. How the accent is set follows the app's own site: Evident uses a serif italic; Throttle keeps the headline face and changes only the colour, and leaves its opening problem lines with no accent at all.

**Per-app tokens to swap:** canvas, ink, muted, line, brand, brand-soft, success, warning, danger, dark; the fonts the app's site uses (a headline face, plus a label or accent face if the site has one); `logo.svg`, a light version for the dark closing card, and `icon.svg`; the domain on the closing card.

**Closing card spacing.** Put the call-to-action line directly under the logo and centre the pair as one block. The note on this was "tighter", twice; start tight.

**Integrations on screen.** Name only the ones the founder confirms, and check each against the app's published integration pages. Use real logo marks where you have them (Evident) or plain text chips with a coloured dot (Throttle); do not mix the two in one series.

**CSS traps met:** a short class name colliding with an existing compound selector; clearing `style.borderColor` on an element whose border was set with the inline `border` shorthand turns it dark (put the border in a class).

---

## 8. Stage 5. Storyboard review

1. List one timestamp per beat in `stills/times.txt`.
2. `node render.mjs stills <t1,t2,...>` writes one PNG per timestamp.
3. Lay them out on a numbered contact sheet and save as `storyboard.jpg`.
4. The founder reviews by board number. Fix layout, re-shoot only the boards that changed.
5. Full render only after the storyboard is approved.

Typical notes at this stage: an element fitting too tightly, an accent in the wrong colour, a mock-up image with the wrong proportions. All three are invisible in a script and obvious in a still.

---

## 9. Stage 6. Render and mix

`render.mjs`:

```js
import { chromium } from '<path to playwright>/index.mjs';
import { spawn } from 'node:child_process';
const [,, mode, arg] = process.argv;
const FPS = 30, DUR = 58.2;                       // set per video
const browser = await chromium.launch();
const page = await browser.newPage({ viewport: { width: 1920, height: 1080 } });
await page.goto(new URL('./promo.html', import.meta.url).href);
await page.evaluate(() => document.fonts.ready);
if (mode === 'stills') {
  for (const t of arg.split(',').map(Number)) {
    await page.evaluate(t => render(t), t);
    await page.screenshot({ path: `still_${t.toFixed(2)}.png` });
  }
} else {
  const ff = spawn('ffmpeg', ['-hide_banner', '-loglevel', 'error', '-y', '-f', 'image2pipe', '-framerate', String(FPS), '-i', '-',
    '-i', new URL('./vo.wav', import.meta.url).pathname,
    '-c:v', 'libx264', '-preset', 'slow', '-crf', '18', '-pix_fmt', 'yuv420p', '-c:a', 'aac', '-b:a', '192k',
    '-shortest', '-movflags', '+faststart', arg], { stdio: ['pipe', 'inherit', 'inherit'] });
  for (let f = 0; f < Math.round(DUR * FPS); f++) {
    await page.evaluate(t => render(t), f / FPS);
    const buf = await page.screenshot({ type: 'png' });
    if (!ff.stdin.write(buf)) await new Promise(r => ff.stdin.once('drain', r));
  }
  ff.stdin.end();
  await new Promise(r => ff.on('close', r));
}
await browser.close();
```

`build.sh` (mix step):

```bash
ffmpeg -y -loglevel error -i renders/<name>-no-music.mp4 -i vo-polished.wav -i music/<track>.mp3 -filter_complex "
  [2:a]atrim=0:<DUR>,asetpts=N/SR/TB,volume=-14dB,afade=t=out:st=<DUR-1.6>:d=1.6[m];
  [1:a]asplit=2[vo][sc];
  [m][sc]sidechaincompress=threshold=0.05:ratio=2.5:attack=20:release=400[duck];
  [vo][duck]amix=inputs=2:duration=first:normalize=0,loudnorm=I=-16:TP=-1.5[a]" \
  -map 0:v -map "[a]" -c:v copy -c:a aac -b:a 192k -movflags +faststart renders/<name>-final.mp4
```

Music sits at -14 dB, ducks under the voice, and fades over the last 1.6 s. Final loudness is -16 LUFS.

**One music track for the series.** A freshly generated track for the third video was judged worse than the one already in use, so the first good track became the series track. To fit it to a different length: take the track from near its start, then crossfade (about 0.4 s) into its own ending so the final note lands on the closing card. Make the join on a bar line. If the track is shorter than the video, repeat a whole number of bars from its middle the same way. Record the tempo, the bar length and the bar numbers used in the app's guide.

**Second run: choosing the track for a new series.** The founder picks by ear, in two rounds, after the voice is cut and the storyboard approved so the length and scene times are fixed.

1. Generate about ten candidates around the mood the founder names, each built to the video's sections so it rises and ends with the picture. For each, also write a preview of voice plus music, audio only.
2. The founder shortlists two or three from the previews.
3. Render the picture once and mix one full video per shortlisted track.
4. The founder picks one. It becomes the series track.

**Check before handing over:** the voice file is not longer than the picture (a longer one silently extends the video); duration matches `DUR`; loudness is about -16 LUFS; pull one frame from the finished file at the point of the last fix and look at it.

---

## 10. Stage 7. Titles, descriptions, thumbnails

**Title.** Under 70 characters. Lead with what the viewer gets, end with the product name.

| Video | Evident's title |
|---|---|
| Intro | Reviews, Rewards, Galleries & FAQs in One Fast App \| Evident |
| Reviews | Collect Verified Product Reviews Automatically \| Evident Reviews |
| Rewards | A Rewards Program That Brings Customers Back \| Evident Rewards |
| Galleries | Turn Customer Photos Into Shoppable Galleries \| Evident Galleries |
| FAQs | Answer the Questions That Stop the Sale \| Evident FAQs |

Run keyword research on the platform names and the category before choosing. For Evident, search demand sat on the larger platform's name; the smaller platform's app searches were too small to measure. Title scores from a tool came back within a point of each other and did not separate candidates, so treat them as a sanity check only.

**Description template.**

```
<Two or three sentences following the video's own script: the problem, then what the feature does.>

<One paragraph on how it works.>

<Control and migration, one or two sentences.>

<Feature> is part of <App>, with <other features> in the same app.

Start a free trial: https://<domain>

More from <App>:
Overview: https://youtu.be/<id>
<Feature>: https://youtu.be/<id>
...

#<category> #<feature> #<platform> #<platform>
```

Write it from the script so every claim is one the video already makes. Leave out anything the site states inconsistently (Evident's trial length differed between pages, so the description says "free trial" with no number).

**Thumbnails.** 1280x720 PNG, built from an HTML template with the video's fonts and palette. Two per video, testing different hooks:

- **A, light.** Light canvas. Two-line headline with the second line accented. A small stack of tilted cards on the right that illustrates it. Logo and a one-line answer bottom left.
- **B, dark.** Dark background. App icon tile on the left, the benefit headline, four checked feature pills.

**Second run: both versions state the benefit.** A was first written as the problem ("Subscriptions mean another app"). Out of context a viewer can read that as our claim, so it became "Subscriptions without another app". Softer is also better than fully negative: "Switching doesn't mean starting over", not "Switching feels like starting over". Which version goes live is the founder's choice (Evident: A; Throttle: B); the other waits for the A/B test.

Keep the bottom-right corner clear; YouTube puts the duration stamp there. Fit headline lines by shrinking the font until the line fits its column, measuring each line by itself.

---

## 11. Stage 8. Publish on YouTube

**Channel setup, once.** These gate later steps, so do them before the first upload:

- **Phone verification.** Required before any custom thumbnail can be uploaded.
- **Advanced features.** Thumbnail A/B testing ("Test & compare") needs this, and the review can take about a day.
- **External link verification.** The site link in descriptions is not clickable until it is done.
- **Second run: a brand-new channel waits about two months for both.** YouTube told Throttle's day-old channel it needed about two months of history. Launch without A/B tests, upload the preferred thumbnail, and note the date to try again.
- **Third run: advanced features can be switched off after the fact.** Throttle's channel had them, then YouTube switched them off during its second batch, after an ID check was tried with an identity already used to verify another channel (the founder's reading). With the flag on, custom thumbnails are refused; titles, descriptions, playlists, scheduling and end screens still save. Studio offers an appeal for about two weeks, or a fresh application a month later. Upload each video's custom thumbnail as early as possible, and verify each channel with an identity not already used on another.
- **Channel page.** Description, links, keywords and a banner (2560x1440, with everything that matters inside the centre 1546x423). Switch the Home tab on so the intro can be set as the channel trailer.
- **Site and social links.** Add the channel to the app's site footer and its Organization schema, and make sure every profile uses the same company URLs.
- **Upload defaults.** Set audience (not made for kids), category and language as channel defaults so every upload inherits them.

**Per video.** The founder uploads the file. Then, in Studio:

1. Title and description.
2. Thumbnail A.
3. Audience, category (Science & Technology for our apps), language.
4. AI disclosure. The question covers realistic altered footage, real people, and music as the main focus. Motion graphics with a real voice and background music answers "No".
5. Paid promotion: leave off unless the video carries someone else's promotion.
6. Visibility: schedule. Evident published the intro first, then the four features 30 minutes apart.

**Third run: a second batch goes out on a schedule.** Throttle's sixteen follow-up videos were scheduled in one sitting to go public one at a time, Monday, Wednesday and Friday at 10:00 AM Pacific, over six weeks, so the channel gets a steady stream instead of one burst. YouTube publishes each by itself. Keep the review copies only until the upload is done: the masters stay in each video's `renders/` folder (YouTube keeps only a compressed copy), and the duplicates handed over for upload can be deleted after checking they match.

**Cross-promotion, after all videos exist:**

| Piece | Setting |
|---|---|
| **Playlist** | One public playlist, intro first, ordered oldest-published first so the publish order is the watch order. |
| **End screens** | "1 video, 1 subscribe" template on the closing card. Each video points to the next in the series; the last points back to the intro. |
| **Cards** | A playlist card at the "just the start" line (features) or at the one-sentence answer (intro). |
| **Description links** | The "More from" block in section 10. YouTube links are clickable without the external-link verification. |

End-screen timing: keep the elements on the closing card. Started earlier, the subscribe button covered the final tagline. Five seconds is the minimum YouTube allows, which is why the closing card is held for five seconds.

Not available: a clickable end-screen link to the site (needs the Partner Program). The channel-trailer option only appears once the Home tab is switched on (Customization, Home tab); it looked missing on Evident's channel until then.

**Second run.** Cards were skipped on Throttle: its videos are under a minute and the end screen already carries the next link. When a video is added later, it goes on the end of the end-screen chain and takes over pointing at the intro, and every earlier description gets its link.

**Third run: end screens on a scheduled batch.** A scheduled video is private, and end screens don't show while a video is private, so a chain of "next video" links would point at videos nobody can open yet. Throttle's batch used playlist + Subscribe + a "Best for viewer" video instead, built by hand on one video and copied to the other fifteen with the end-screen editor's **Import from video**, which puts the elements on each target's last five seconds by itself. Reopen each one afterwards to check it saved. Once the batch is public, each can be switched to point at the next video.

**Driving Studio through a browser session.** No API or OAuth setup is needed, and it handles uploads of thumbnails. Things that went wrong and how to avoid them:

- Hashtag autocomplete can silently replace the last hashtag typed with a longer suggestion. Read the saved description back and compare.
- Pressing Escape inside the upload wizard closes the wizard.
- A browser extension that injects panels into Studio can interrupt typing and block page scripts for the first seconds after load. Wait for the page to settle, type long text in paragraphs, and verify each field after writing.
- Studio remembers the last end-screen layout, including the chosen video. On the next video it will be pointing at the wrong one, sometimes the video itself. Always re-pick.
- The time field format changes with video length: `seconds:frames` under a minute, `minutes:seconds:frames` above.
- Studio must be open in a browser signed in to the Google account that owns the channel; any other account gets "you don't have permission to view this page".
- Typing a long description key by key can hang the tab when an extension is injecting panels. Insert the whole text in one step, then read it back.
- The browser can drift to another channel on the same Google account, and Studio then answers "you don't have permission". Switch back from the avatar menu (Switch account), not by signing in again.
- Keep each browser batch to two or three videos. Long runs time out, and a heavily loaded machine can drop the browser connection mid-run; check what was saved before carrying on.
- Saving and publishing are public actions. Confirm final values with the founder before the first save, and confirm the schedule before scheduling.

Other routes considered: the YouTube Data API works and is free but needs a Google Cloud project and OAuth consent screen, and videos uploaded through an unaudited project may be locked to private. A third-party tool's connector is the least effort if the channel is the one connected to it.

---

## 12. Per-app checklist

**Before recording**
- [ ] Features chosen; one video each plus the intro
- [ ] Scripts written to the shape in section 4, every claim traced to the product
- [ ] Brand tokens, fonts, logo and icon collected from the app's own site
- [ ] The app's video guide started (section 3a)
- [ ] Channel created; phone verified; advanced features requested; upload defaults set

**Per video**
- [ ] Recording transcribed with word timestamps; takes chosen; mapping written in the README
- [ ] Voice cut and polished; raw and polished samples compared by ear
- [ ] `promo.html` built; storyboard approved
- [ ] Full render; duration and loudness checked; one frame inspected at each late fix
- [ ] A person has listened to the final mix
- [ ] Title, description, two thumbnails

**Publishing**
- [ ] Title, description and thumbnail A saved and read back
- [ ] Audience, category, language, AI disclosure set
- [ ] Scheduled; status shows Scheduled with the right time
- [ ] Playlist, end screens, cards and description links added
- [ ] Thumbnail A/B test started once the video is public and advanced features are approved
- [ ] The app's video guide brought up to date: video IDs, titles, end-screen chain, what was not checked

---

## 13. Status of the reference implementations

| Item | Evident, 2026-11-22 | Throttle, 2026-12-10 | Throttle second batch, 2026-12-15 |
|---|---|---|---|
| Videos rendered and approved | Five | Six | Sixteen |
| Published with title, description, thumbnail | Done, thumbnail A | Done, thumbnail B | Scheduled 2026-12-16 to 2027-01-25; thumbnail B on four, twelve wait on the advanced-features flag |
| Playlist, end screens, description links | Done | Done | Done; end screens are playlist + Subscribe + Best for viewer |
| Cards | Done | Skipped on purpose | Skipped on purpose |
| Channel trailer | Set | Set | n/a |
| Thumbnail A/B tests | Waiting on YouTube's advanced-features review | Locked until the channel is about two months old | Blocked: advanced features switched off |
| Clickable site link in descriptions | | Locked for the same reason | Locked |
| Watched on YouTube to confirm end screens play | Not yet | Not yet | Not yet (they show once each goes public) |
| App video guide | Written in full (2026-12-10) | Written in full | Updated with the schedule |
