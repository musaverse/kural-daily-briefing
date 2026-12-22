# KURAL — குரல்

**Tamil Nadu news as one continuous audio flow you steer.**

Press play once and the day runs. Everything else is a way of steering it without
losing your place.

**Live:** https://musaverse.github.io/kural-daily-briefing/

---

## The idea

A news app usually asks you to choose before it gives you anything: a grid of cards,
each with its own play button, each choice a small cost paid before the first word is
heard. That works when you are looking at a screen. It fails in the moments people
actually want audio news — walking, cooking, driving — when choosing is the one thing
you cannot spare attention for.

So the default here is motion, not choice. The day plays. You steer it while it runs,
and every control is built so that using it never costs you your place.

## What it does

**Play works on the first tap.** Nothing stands between opening the page and hearing
the day — no account, no sign-in, no empty shelves to scroll past.

**Go deeper never interrupts.** Tap it and the story is marked; the long version plays
when the current one finishes. A counter shows what is waiting. You register interest
without stopping to act on it, which is the only way interest survives a flow.

**One dial sets the depth.** Brief, Standard or Deep — the same twelve stories every
time, with the dial showing each setting's real total length. Depth decides how far
into a story you go; it never swaps in different news. You are changing your appetite,
not the edition.

**A beat between stories.** Playback rests for a moment, the next headline fades up and
Go deeper pulses. It is the opening to steer, and it is deliberate: with no pause there
is nowhere to speak up, and the moment passes.

**One fixed line of controls.** Go deeper keeps its words, Save and Less of this are
icons, and speed and Share sit up beside the waveform. Nothing scrolls sideways out of
reach, at any width. A control you have to hunt for is a control you will not use at
a red light.

**A layout per pointer.** On a phone the player is the screen; tapping "Today's stories"
sends it down and raises the day over it, with the player docked as a bar you tap to
come back. On a desktop the day's list fills the window and the player is a bar along
the bottom — now playing at the left, transport over the waveform in the middle, depth
dial over the steering row at the right, and the whole day's progress as a hairline
along the top edge. Two habits, one piece of furniture.

**Choosing never closes anything.** Pick a story from the list and it starts playing in
the docked bar while the list stays exactly where it was. Browsing and listening are
not modes you switch between.

**What you keep, you can find and play.** Saving a story says where it went, and a
Saved chip appears at the head of the list with a count. Tap it and the list shows
only what you kept — and plays it as its own flow, because a shelf you can only look
at is a shelf you stop using.

**Nothing you do is a trap.** Less of this takes a topic out of the day and offers Undo
in the same breath. Miss that moment and the topic is still there in the filter row,
struck through, one tap from coming back. No setting is reachable only by clearing your
browser.

**Read along whenever you want.** The headline lights as it is read, each line appears
as it is spoken, and the full transcript is one tap away — a side panel on a desktop,
closed by default everywhere, because text offered unasked becomes text to dismiss.

**Driving mode is four buttons.** Each at least 96px tall, no scrolling, no feed, no
microphone. Usable at a glance, and usable in silence.

**Both languages, switched mid-flow.** Tamil and English, changed without losing the
story or your position inside it.

**It degrades honestly.** Where a device has no voice for the current language the flow
keeps running and a quiet line points to the transcript. No dead end, and no instruction
to go and install a different browser.

**It remembers.** Language, depth, speed, saved stories and quietened topics persist
between visits, so the app you return to is the one you left.

## Why it is shaped this way

Every decision above answers to published work on audio news interfaces, not to taste.

| Finding | What the design does |
| --- | --- |
| Listeners prefer **interactive** news to a fixed briefing, and rate the interactive version more credible — but they **hesitate to interrupt**, and then forget what they wanted to ask.<br><sub>Oh et al., *Tell Me More*, CHI '19 LBW, n=21</sub> | **Go deeper queues; it never stops playback.** One tap marks the story, the long version follows the current one, and a counter holds the thought so you do not have to. |
| Segments written as **headline → summary → Q&A** (most important to most specific), truncated to a word budget to hit a target length. 80% would reuse it, against 63% for plain article narration.<br><sub>Laban et al., *NewsPod*, IUI '22</sub> | **The depth dial truncates rather than substitutes.** Same stories, same order; depth decides how far into each one you go. |
| Deliberate **silences and an explicit invitation** raised the share of listeners who interacted from **55% to 85%**.<br><sub>ibid.</sub> | **The beat between stories**, with every control live and nothing covering the screen. |
| **Push-to-talk, not always-listening** — continuous monitoring is a privacy problem, and a microphone picks up the programme's own voice.<br><sub>ibid.</sub> | **Driving mode needs no microphone.** Four buttons, not a listening orb. |
| Voice-steered **aural flows halve the time spent looking at the screen**, at the same usability and cognitive effort.<br><sub>Olaosebikan et al., *Semi-aural Interfaces*, n=20</sub> | **The app opens on the player**, with the day's list a step away rather than the first thing you meet. |
| An action with **no visible state and no way back** is the classic destructive-by-accident case; undo belongs with the action, not in a settings screen.<br><sub>Nielsen heuristics: user control and freedom; visibility of system status</sub> | **Muting offers Undo in the toast**, and the muted topic keeps a struck-through chip that restores it. **Saving surfaces a counted chip** at the head of the list. |
| Hybrid **audio + synced text** lowers cognitive load. | **The lit headline, the live line and the transcript**, in sync with the voice. |
| Single glance off the road **≤ 2s**, total eyes-off-road **≤ 12s** <sub>(NHTSA visual-manual guidelines)</sub>; "limit controls and content to what's relevant in the car" <sub>(Apple CarPlay HIG)</sub> | **Driving mode: four targets, each ≥ 96px tall**, no scrolling, headline clamped to three lines. |

## Visual language

**Dark to listen, light to browse.** The player is a deep, near-black field; the day's
list is warm paper. The two states are told apart by temperature before you read a word
of either.

**Colour carries the subject.** Every category has its own accent — weather, education,
government, crime, politics, transport, local. It lights the headline, the waveform,
the progress bar and the wash of colour behind the player, so the screen shifts hue as
the day moves between subjects. It is the one thing that changes without being asked.

**The waveform is the pulse.** It fills as the story is read, flattens when you pause,
and sits directly under the transport on a desktop, where a seek bar would normally go.

**Illustration stays in the background.** The drawings are not story covers claiming to
depict the news; they are blurred and tinted into the ambient field behind the player,
and shown at thumbnail size on the docked bar. Decoration that does not pretend to be
information.

**Type does the hierarchy.** Anek Tamil and Anek Latin throughout, with a monospaced
face reserved for durations, counts and positions, so numbers never read as prose.

## Keyboard

`space` play/pause · `←` `→` ∓15s · `↑` `↓` previous / next story ·
`T` transcript · `D` driving mode · `L` today's stories (phone) · `Esc` back

## Credits

Illustrations come from the KURAL / "Voice of Tamilagam" site
(https://voiceoftamilagam.vercel.app) and remain the property of its owners.
Type is Anek Tamil and Anek Latin.
