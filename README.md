# KURAL — குரல்

Tamil Nadu news as **one continuous audio flow you steer**, rather than a feed of
cards with play buttons on them. Press play once and the day runs; everything else
is a way of steering it without losing your place.

**Live preview:** https://musaverse.github.io/kural-daily-briefing/

Single file, no build step, no dependencies. Open `index.html`.

---

## Why it is shaped this way

Every structural decision below comes from published work on audio news interfaces,
not from taste. The short version:

| Finding | What the app does |
| --- | --- |
| Listeners prefer **interactive** news to a fixed briefing, and rate the interactive version more credible — but they **hesitate to interrupt**, and then forget what they wanted to ask.<br><sub>Oh et al., *Tell Me More*, CHI '19 LBW, n=21</sub> | **"Go deeper" queues. It never stops playback.** One tap marks the story; the long version plays when the current one ends. A counter shows what is waiting. |
| Segments written as **headline → summary → Q&A** (most important to most specific), truncated to a word budget to hit a target length. 80% would reuse it, against 63% for plain article narration.<br><sub>Laban et al., *NewsPod*, IUI '22</sub> | **One depth dial — Brief / Standard / Deep.** Same twelve stories at every setting; depth adds the Q&A, not more prose. The dial shows the real total length of each. |
| Deliberate **silences and an explicit invitation** raised the share of listeners who interacted from **55% to 85%**.<br><sub>ibid.</sub> | **A beat between stories.** Playback pauses ~1.7s, the next headline fades up, and "Go deeper" pulses. Every control stays live; nothing is covered. |
| **Push-to-talk, not always-listening** — continuous monitoring is a privacy problem and the mic picks up the programme's own voice.<br><sub>ibid.</sub> | Driving mode is **fully usable without a microphone**. It is four buttons, not a listening orb. |
| Voice-steered **aural flows halve the time spent looking at the screen**, at the same usability and cognitive effort.<br><sub>Olaosebikan et al., *Semi-aural Interfaces*, n=20</sub> | **The app opens on the player.** The list of stories is secondary, below it. |
| Hybrid **audio + synced text** lowers cognitive load. | The headline lights up while it is read; each following line appears as it is spoken; a full transcript is one tap away, closed by default. |
| Single glance off the road **≤ 2s**, total eyes-off-road **≤ 12s** <sub>(NHTSA visual-manual guidelines)</sub>; "limit controls and content to what's relevant in the car" <sub>(Apple CarPlay HIG)</sub> | Driving mode: **four targets, each ≥ 96 px tall**, no scrolling, no feed, headline clamped to three lines. |

## What changed from the previous design

- **No sign-in wall.** A demo login between a listener and a 30-second bulletin is the
  single most expensive piece of friction in the product. Play works immediately.
- **Five tabs → one layout per pointer.** On a phone the player is the screen:
  tapping "Today's stories" sends it down and brings the day up over it as a
  sheet, with the player docked as a bar at the bottom; picking a story plays it
  there without closing the list, and tapping the docked bar takes the player
  back to full screen. From 1000px the same markup re-lays out the way desktop
  listening apps do — the day's list fills the window and the player is a bar
  along the bottom: now playing on the left, transport over the waveform in the
  middle, depth dial over the steering row on the right, and the segmented
  progress of the whole day as a hairline across the top of the bar. Nothing
  scrolls past the player either way, and there is no bottom tab bar or "Your
  Library" block of empty playlists.
- **The steering row is one fixed line**, never a strip that scrolls out of reach:
  the primary action keeps its words, Save and Less-of-this are icons, and playback
  speed and Share moved up beside the waveform where they belong.
- **No repeated illustrations as story covers.** The same five drawings reused across
  every card carried no information. They now drive a single blurred, duotoned ambient
  field behind the player, which changes colour with the story's category.
- **Each story appears once.** The old home repeated the same story in "In Your Orbit"
  and again in its category section.
- **One action per story**, not a Play button plus a queue button plus a card tap.
- **Audio that degrades honestly.** The old build dead-ended on "This browser has no
  Tamil voice, open Kural in Microsoft Edge". Here the flow keeps running on its own
  timing whatever the browser does, and a quiet inline line points to the transcript.

## Audio

The player drives speech synthesis line by line, with a distinct voice and pitch for
the questioner and the responder, so the Q&A reads as a conversation. If the browser
has no voice for the current language, the same flow runs on estimated timings and the
transcript stays in sync — nothing stalls.

To move to real narration, give a story an audio URL and play it in `startLine()`;
the timing, progress, transcript sync and queue logic are already driven off line
boundaries and need no change.

Line lengths are estimated from **characters, not words**: Tamil packs a clause into a
single long word, so a words-per-second estimate reads it as roughly four times faster
than it is.

## Content

Stories live in the `STORIES` array near the top of the `<script>`. Each is one segment:

```js
{ cat, src, art, time:{ta,en},
  h:{ta,en},                       // headline      — always spoken
  s:{ta,en},                       // summary       — always spoken
  qa:[{q:{ta,en}, a:{ta,en}}],     // Q&A           — Standard and Deep
  ctx:{ta,en} }                    // closing context — Deep only
```

Categories carry their own accent colour, set in `:root` as `--accent` per `data-cat`.

## Keyboard

`space` play/pause · `←` `→` ∓15s · `↑` `↓` previous / next story ·
`T` transcript (a side panel on desktop) · `D` driving mode · `L` today's stories (phone) · `Esc` back

## Credits

Illustrations in `illustrations/` come from the original KURAL / "Voice of Tamilagam"
site (https://voiceoftamilagam.vercel.app) and remain the property of its owners.
Type is Anek Tamil and Anek Latin.
