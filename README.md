![Vox: talk to your Mac. It listens, looks at your screen, and does it.](hero.png)

**Vox is a voice assistant that uses your Mac for you.** Say what you want in plain words. It moves the pointer, types, browses, handles files, and tells you when there is something worth hearing.

### [Download Vox for Mac](https://github.com/chillstudouest/voxmose-download/releases/latest/download/Vox.dmg)

Apple silicon, macOS 15.2 or later. You need your own [Anthropic API key](https://platform.claude.com/settings/keys).

## Things to say

- “Circle the cheapest lamp on this page.”
- “Put the PDFs from my desktop in a folder called Invoices.”
- “In the background, compare three energy providers.”
- “Every morning at 8, tell me the weather in Lyon.”
- “Make me a small timer in the top right corner.”

Longer jobs run in the background and live in the notch.

![The Vox panel, open from the notch, with one task running and one done](notch.png)

## How it works

![Vox listens on your Mac, Claude decides the next action, Vox acts on your Mac, then looks at the screen again until the job is done](how.png)

Your voice is transcribed on your Mac and the recording never leaves it. Once Vox decides a sentence is meant for it, your words, a picture of your screen and your recent exchanges go to Anthropic. Say “Pause Vox” and it waits for “OK Vox”.

Claude is instructed to stop and ask you before it sends, pays or deletes. That is an instruction, not a lock, so keep an eye on anything that matters.

## Benchmarks

![Share of 183 real requests by time to finish: 32% under 1 second, 38% in 1 to 2 seconds, 10% in 2 to 3, 8% in 3 to 5, 8% in 5 to 10, 5% over 10 seconds](speed.png)

| | Result | Measured on |
|---|---|---|
| Time to finish a request | **1.2 s** median, 87% within 5 s | 183 real requests, once the sentence is understood |
| Picks the right action | **91 out of 100** | 100 test requests, one run |
| Knows when you are talking to it | **95 to 96%** in conversation, **91 to 94%** on a request out of the blue | 528 and 154 to 217 test sentences per language, kept out of training |
| Claude cost per request | about **$0.004** | the same 183 requests; widgets and background research cost more |

Measured in December 2026 with version 0.1 or the days just before it, on one MacBook with an M5 Pro and 24 GB of memory. The real requests come from one person, speaking mostly French. The other languages were tested with translated sentences.

## Install

1. Open the downloaded file and drag Vox to Applications.
2. Open Vox. It walks you through the three macOS permissions and your API key, then downloads its speech models (2.8 GB).

Vox speaks English, French, Spanish, German, Italian and Portuguese. It updates itself; see [what’s new](CHANGELOG.md).
