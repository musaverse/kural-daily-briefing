# KURAL — குரல்

Tamil Nadu news as **one continuous audio flow you steer**. Press play once and the
day runs; everything else is a way of steering it without losing your place.

**Live:** https://musaverse.github.io/kural-daily-briefing/

One file, no build step, no dependencies, nothing to install. Open `index.html`.

---

## What it does

**Play works on the first tap.** Nothing stands between opening the page and hearing
the day — no account, no sign-in, no empty shelves to scroll past.

**Go deeper never interrupts.** Tap it and the story is marked; the long version plays
when the current one finishes. A counter shows what is waiting. You steer the day
while it runs instead of stopping it to make a choice.

**One dial sets the depth.** Brief, Standard or Deep — the same twelve stories every
time, with the dial showing each setting's real total length. Depth adds the question
and answer pass and the closing context; it never swaps in different news.

**A beat between stories.** Playback rests for a moment, the next headline fades up and
Go deeper pulses. It is the opening to steer, and it is deliberate: without a pause
there is nowhere to speak up.

**One fixed line of controls.** Go deeper keeps its words, Save and Less of this are
icons, and speed and Share sit up beside the waveform. Nothing scrolls out of reach,
at any screen width.

**A layout per pointer, from one set of markup.** On a phone the player is the screen;
tapping "Today's stories" sends it down and raises the day over it, with the player
docked as a bar you tap to go back. From 1000px the day's list fills the window and
the player is a bar along the bottom: now playing at the left, transport over the
waveform in the middle, depth dial over the steering row at the right, and the whole
day's progress as a hairline across the top edge.

**Read along whenever you want.** The headline lights as it is read, each line appears
as it is spoken, and the full transcript is one tap away — a side panel on a desktop,
closed by default everywhere.

**Driving mode is four buttons.** Each at least 96px tall, no scrolling, no feed, no
microphone. Usable at a glance, and usable in silence.

**Both languages, switched mid-flow.** Tamil and English, changed without losing the
story or the position in it.

**It degrades honestly.** If the browser has no voice for the current language the flow
keeps running on its own timing and a quiet line points to the transcript. No dead end,
no instruction to go and install another browser.

**It remembers.** Language, depth, speed, saved stories and muted topics persist
between visits.

## Why it is shaped this way

Every decision above comes from published work on audio news interfaces, not from taste.

| Finding | What the app does |
| --- | --- |
| Listeners prefer **interactive** news to a fixed briefing, and rate the interactive version more credible — but they **hesitate to interrupt**, and then forget what they wanted to ask.<br><sub>Oh et al., *Tell Me More*, CHI '19 LBW, n=21</sub> | **Go deeper queues; it never stops playback.** One tap marks the story, the long version follows the current one, and a counter holds the thought so you do not have to. |
| Segments written as **headline → summary → Q&A** (most important to most specific), truncated to a word budget to hit a target length. 80% would reuse it, against 63% for plain article narration.<br><sub>Laban et al., *NewsPod*, IUI '22</sub> | **The depth dial truncates rather than substitutes.** Same stories, same order; depth decides how far into each one you go. |
| Deliberate **silences and an explicit invitation** raised the share of listeners who interacted from **55% to 85%**.<br><sub>ibid.</sub> | **The beat between stories**, with every control live and nothing covering the screen. |
| **Push-to-talk, not always-listening** — continuous monitoring is a privacy problem, and the mic picks up the programme's own voice.<br><sub>ibid.</sub> | **Driving mode needs no microphone.** Four buttons, not a listening orb. |
| Voice-steered **aural flows halve the time spent looking at the screen**, at the same usability and cognitive effort.<br><sub>Olaosebikan et al., *Semi-aural Interfaces*, n=20</sub> | **The app opens on the player**, with the day's list a step away rather than the first thing you meet. |
| Hybrid **audio + synced text** lowers cognitive load. | **The lit headline, the live line and the transcript**, in sync with the voice. |
| Single glance off the road **≤ 2s**, total eyes-off-road **≤ 12s** <sub>(NHTSA visual-manual guidelines)</sub>; "limit controls and content to what's relevant in the car" <sub>(Apple CarPlay HIG)</sub> | **Driving mode: four targets, each ≥ 96px tall**, no scrolling, headline clamped to three lines. |

## Audio

The player drives speech synthesis line by line, with a distinct voice and pitch for
the questioner and the responder, so the Q&A reads as a conversation. Where the browser
has no voice for the current language, the same flow runs on estimated timings and the
transcript stays in sync.

To move to recorded narration, give a story an audio URL and play it in `startLine()`.
Timing, progress, transcript sync and the queue are all driven off line boundaries
already and need no change.

Line lengths are estimated from **characters, not words**: Tamil packs a clause into a
single long word, so a words-per-second estimate reads it as roughly four times faster
than it is.

## Content

Stories live in the `STORIES` array near the top of the `<script>`. Each is one segment:

```js
{ cat, src, art, time:{ta,en},
  h:{ta,en},                       // headline        — always spoken
  s:{ta,en},                       // summary         — always spoken
  qa:[{q:{ta,en}, a:{ta,en}}],     // Q&A             — Standard and Deep
  ctx:{ta,en} }                    // closing context — Deep only
```

Categories carry their own accent colour, set in `:root` as `--accent` per `data-cat`.
The accent drives the headline glow, the waveform, the progress bar and the ambient
field behind the player, so the screen shifts hue as the day moves between subjects.

## Keyboard

`space` play/pause · `←` `→` ∓15s · `↑` `↓` previous / next story ·
`T` transcript · `D` driving mode · `L` today's stories (phone) · `Esc` back

## Credits

Illustrations in `illustrations/` come from the KURAL / "Voice of Tamilagam" site
(https://voiceoftamilagam.vercel.app) and remain the property of its owners.
Type is Anek Tamil and Anek Latin.
