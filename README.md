![Vox: talk to your Mac. It listens, looks at your screen, and does it, on your Mac or with your Claude API key.](hero.png)

**Vox is a voice assistant that uses your Mac for you.** Say what you want in plain words. It moves the pointer, types, browses, handles files, and tells you when there is something worth hearing.

### [Download Vox for Mac](https://github.com/chillstudouest/voxmose-download/releases/latest/download/Vox.dmg)

Apple silicon, macOS 15.2 or later. **Version 0.1 works with your own [Claude API key](https://platform.claude.com/settings/keys).** The local mode below already runs in our development version and is not in this download yet.

## Two ways to run it

| | **Local** (not in 0.1) | **Claude API key** |
|---|---|---|
| Who thinks | Qwen3.5 4B, on your Mac | Claude Haiku 5.5, then Sonnet 5.6 when it gets hard |
| Price | free | about $0.004 per request |
| What leaves your Mac | nothing, except web searches and the pages it opens | your words, a picture of your screen, recent exchanges |

In both modes, your voice is transcribed on your Mac and the recording never leaves it.

## Things to say

- “Circle the cheapest lamp on this page.”
- “Put the PDFs from my desktop in a folder called Invoices.”
- “In the background, compare three energy providers.”
- “Every morning at 8, tell me the weather in Lyon.”
- “Make me a small timer in the top right corner.”

Longer jobs run in the background and live in the notch.

![The Vox panel, open from the notch, with one task running and one done](notch.png)

## How it works

![Vox listens on your Mac, a model on your Mac or Claude picks the next action, Vox acts, then looks at the screen again until the job is done](how.png)

Say “Pause Vox” and it waits for “OK Vox”.

The model is instructed to stop and ask you before it sends, pays or deletes. That is an instruction, not a lock, so keep an eye on anything that matters.

## Benchmarks

Measured on a **MacBook Pro with M5 Pro and 24 GB of memory**, in December 2026.

![On the same 100 test requests, the local mode picks the right action 82 times and Claude 92 times. Median time to choose it: 1.3 seconds locally, 0.9 seconds with Claude](speed.png)

| | **Local** | **Claude API key** | Measured on |
|---|---|---|---|
| Right action chosen | 82 / 100 | **92 / 100** | the same 100 test requests, one run |
| Time to choose it, median | 1.3 s | **0.9 s** | 40 of them, one at a time |
| Whole request in real use, median | 4.8 s | **1.2 s** | 41 local and 183 Claude requests |
| Finished within 5 s in real use | 54% | **87%** | the same |
| Memory used by Vox | 7 GB, about 10 GB at peak | **about 3 GB** | hearing, voice and model together |

How to read this:

- The test requests come with a plain test picture. A busy real screen takes longer, above all locally.
- Real use is one person, mostly in French, with different requests in each mode. The local ones date from a day when that mode was still being fixed. Time starts once the sentence is understood.
- Vox tells what is meant for it from what is not 95 to 96% of the time in conversation, and 91 to 94% on a request out of the blue, in both modes and across six languages. Outside French, the test sentences were translated or written by a model, not spoken by people.

## Install

1. Open the downloaded file and drag Vox to Applications.
2. Open Vox. It walks you through the three macOS permissions and your API key, then downloads its speech models (2.8 GB).

Vox speaks English, French, Spanish, German, Italian and Portuguese. It updates itself; see [what’s new](CHANGELOG.md).
