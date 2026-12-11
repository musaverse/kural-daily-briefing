# KURAL — Tamil Voice News (advanced edition)

A research-backed, audio-first redesign of a Tamil Nadu news app. The centrepiece is a
continuous news **flow** — press play once and stories run one after another — steered by
light-touch voice-UI controls, typeset in **Anek Tamil** for easy on-screen reading.

**Live preview:** https://musaverse.github.io/kural-daily-briefing/

## Why it's built this way (research)
Studies of smart-speaker and voice news find that a fixed, passive *briefing* is the weak
model: people prefer **interactive, steerable** audio, and interactivity even raises the
assistant's perceived credibility ("Tell Me More", CHI 2019, n=21). Continuous audio "flows"
plus light steering cut the time users spend looking at the screen by roughly half at no
added cognitive load (semi-aural interfaces, *Interacting with Computers* 2016, n=20).
Hybrid audio **+ synced visual** text lowers cognitive load, and bigger type with high
contrast and simple layouts helps mobile reading. The player below applies all of this.

## The advanced player
- **Flow by default** — one play starts a continuous queue that auto-advances
- **Interactive waveform scrubber** — drag anywhere to seek; the bars fill as it plays
- **Skip ±15s**, previous / next, and a **playback-speed** control (0.75×–2×)
- **Live synced transcript** — each line highlights and auto-scrolls as it is read (hybrid audio+visual)
- **Chapters** across the top + a **queue sheet** to jump to any story
- **Steering chips** — *Tell me more* (opens the full report), *Skip topic*, Like, Save, Share
- Always-visible "**N / 12 · X min left**" so you never lose your place

## Five sections
- **Home** — greeting, the one-tap *flow* hero, topic filters, top story and "In your orbit"
- **Newspaper** — the day's edition as a browsable card grid, filterable by topic
- **Audio** — a numbered playlist with "Play all" and per-item play
- **Saved** — bookmarked stories (with a real empty state)
- **Profile** — stats, language and a Night / Paper theme toggle

## Look & feel
- **Paper** (default) and **Night** themes, using the warm cream / brick-red / teal / gold palette of the original KURAL site, with the indigo + orange of its illustrations
- The original site's five **illustrations** (`illustrations/` — rain, election, cricket, train, farm) appear as story covers, audio-row thumbnails, the hero collage, the reader header, the player's art panel and the Saved empty state
- Each category keeps its own accent colour (politics = indigo, government = teal, crime = brick, weather = blue, education = gold, transport = orange, local = green)

## Throughout
- **Tamil ⟷ English** with real translations for every headline, summary and article
- **Anek Tamil / Anek Latin** type, Space Mono for technical readouts; a living accent per category
- A persistent **mini-player** across tabs; a quiet **reader** view
- Graceful audio: uses the browser voice when present, always keeps the visual flow running
- Remembers language, theme, speed and saves (localStorage); mobile, tablet and desktop
- Keyboard: space = play, ← / → = ∓15s, ↑ / ↓ = prev / next, Esc = close

## Run locally
Open `index.html` in any modern browser. No build step, no dependencies.

## Credits
The illustrations in `illustrations/` are taken from the original KURAL / "Voice of Tamilagam" site
(https://voiceoftamilagam.vercel.app) and remain the property of its owners.
