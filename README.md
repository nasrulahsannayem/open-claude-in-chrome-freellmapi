<p align="center">
  <img src="extension/icons/icon128.png" width="96" alt="Open Claude in Chrome Free LLM api">
</p>

<h1 align="center">Open Claude in Chrome Free LLM api</h1>

<p align="center">
  <em>Clean-room reimplementation of Claude in Chrome with FreeLLMAPI integration. No domain blocklist. Any Chromium browser. 100% feature &amp; performance parity.</em>
  <br/>
  <sub>by nasrulahsannayem</sub>
</p>

<p align="center">
  <a href="#whats-different">What's different</a> ·
  <a href="#installation">Install</a> ·
  <a href="#imitation-learning-recording">Imitation learning</a> ·
  <a href="#architecture">Architecture</a> ·
  <a href="#demo">Demo</a> ·
  <a href="#how-i-built-it">How I built it</a>
</p>

<p align="center">
  <a href="https://www.youtube.com/watch?v=n4-2fjOsGhw">
    <img src="https://img.youtube.com/vi/n4-2fjOsGhw/maxresdefault.jpg" alt="Demo — Claude on Tinder, Reddit, and Robinhood" width="820"/>
  </a>
  <br/>
  <sub><em>Watch Claude navigate Tinder, Reddit, and Robinhood — sites the official extension can't reach.</em></sub>
</p>

<p align="center">
  Open Claude in Chrome Free LLM api is a clean-room reimplementation of Anthropic's Chrome extension that strips the domain restrictions while keeping all 21 MCP tools and matching performance. Narration transcription is handled via FreeLLMAPI (local gateway at http://127.0.0.1:31415/v1) instead of OpenAI, so you can run Claude on any site without blocked domains or credit limits.
</p>

## What's Different

| | Claude in Chrome | Open Claude in Chrome Free LLM api |
|---|---|---|
| **Domain blocklist** | 58 blocked domains across 11 categories | No blocklist. Navigate anywhere. |
| **Browser support** | Chrome and Edge only | Any Chromium browser (Chrome, Edge, Brave, Arc, Opera, Vivaldi, etc.) |
| **Source code** | Closed source | Open source (MIT) |
| **Tools** | 21 MCP tools | Same 21 MCP tools |
| **Performance** | Baseline | Identical |
| **Narration STT** | OpenAI Whisper API (cloud) | FreeLLMAPI (local gateway) or OpenAI |

### Blocked Domains in the Official Extension

| Category | Blocked Sites |
|----------|--------------|
| Banking | Chase, BofA, Wells Fargo, Citibank |
| Investing/Brokerage | Schwab, Fidelity, Robinhood, E-Trade, Wealthfront, Betterment |
| Payments/Transfers | PayPal, Venmo, Cash App, Zelle, Stripe, Square, Wise, Western Union, MoneyGram, Adyen, Checkout.com |
| BNPL | Klarna, Affirm, Afterpay |
| Neobanks/Fintech | SoFi, Chime, Mercury, Brex, Ramp |
| Crypto | Coinbase, Binance, Kraken, MetaMask |
| Gambling | DraftKings, FanDuel, Bet365, Bovada, PokerStars, BetMGM, Caesars |
| Dating | Tinder, Bumble, Hinge, Match, OKCupid |
| Adult | Pornhub, XVideos, XNXX |
| News/Media | NYT, WSJ, Barron's, MarketWatch, Bloomberg, Reuters, Economist, Wired, Vogue |
| Social Media | Reddit |

Open Claude in Chrome Free LLM api has **none of these restrictions**.

## Does it actually match the official extension?

Yes — and rather than assert it, here is a benchmark. **[Read the full study →](benchmark/writeup/writeup.md)**

<p align="center">
<img src="docs/img/parity.png" alt="Turns per task against suite latency: the official extension and this harness cold are ringed together as statistically indistinguishable, with an arrow to this harness's best method showing 23% fewer turns and 15% less time" width="820">
</p>

17 arms, each run over the same 12 held-out tasks from the [REAL](https://github.com/agi-inc/REAL) web-agent benchmark, same model and effort throughout (Sonnet, medium). What it found:

- **Parity, out of the box.** The official extension and this harness, both cold, are statistically indistinguishable: 2.04 vs 1.95 min/task and 31.4 vs 32.6 turns, at p=0.44 and p=0.67 on a paired permutation test, with identical accuracy. They differ only in per-action overhead — **0.31s vs 0.12s** per browser action, 2.7× less.
- **A higher ceiling.** The best method in the study lands **23% fewer turns and 15% less time** than the official extension, at 11/12 tasks passed against 8/12. Distil prior runs into a short per-site recipe, put it in the task prompt, and start from a warmed-up session.
- **What actually helps.** Mounting raw prior experience on disk costs more than it returns (the agent spends 3.5× longer before its first browser action); compressing it into the prompt is what pays. Context is the dominant latency term at **+1.9s per turn per 100k tokens**, so more context is not free.
- **Recordings.** This harness records raw, four-track browser traces and defers the analysis; Claude Cowork analyses each recording at capture time and keeps only the result. Distilled the same way by the same model, the raw recordings win both regimes — **6.6 fewer turns and 6.4 fewer minutes** when the material has to fit in a prompt (p=0.012, p=0.008).

Caveats are in the writeup, not hidden: the task set saturates, one task's grading is ambiguous, and repeat runs of an identical configuration vary by 10–20%, so treat single-digit differences as noise.

## Features

- **No domain blocklist** — navigate anywhere on any Chromium browser
- **FreeLLMAPI integration** — narration transcription via local gateway (http://127.0.0.1:31415/v1) or OpenAI Whisper API
- **21 MCP tools** — same toolset as the official extension
- **Imitation learning** — record browser rollouts (behavior + cursor + images + narration) for Claude Code to replay
- **Four-track recording** — behavior, cursor, images, and narration on one shared clock
- **Schema v0** — field reference in `SCHEMA_v0.md`, images in `images/`
- **MIT license** — free to fork and modify
- **Benchmark-proven** — statistically indistinguishable from official extension on 12/12 tasks

## Quick Start

1. Load the extension in Chrome: `chrome://extensions → Load unpacked → select extension/`
2. Open Options (puzzle piece `Aa` in popup) and:
   - Enter your OpenAI API key **OR** configure FreeLLMAPI (URL: `http://127.0.0.1:31415/v1`, optional key)
   - Select STT engine: OpenAI or FreeLLMAPI
   - Enable microphone access
3. Click the toolbar icon to start/stop recording
4. Stop → transcript is saved, reference is copied to clipboard
5. Paste into Claude Code to replay the expert browser rollout

## Architecture

The extension consists of:

- **Manifest V3** — `manifest.json` declares permissions, content scripts, side panel, and background service worker
- **Background script** — `background.js` handles native messaging, CDP via `chrome.debugger`, tool dispatch, and tab group management
- **Content scripts** — `content.js` provides accessibility tree generation, element ref mapping, form input handling, and page text extraction
- **Offscreen document** — `recorder/offscreen.html/js` owns the microphone buffer, segment rotation, and transcription pipeline
- **Options page** — `recorder/options.html/js` provides UI for API key management, engine selection (OpenAI vs FreeLLMAPI), microphone grant, and session viewer
- **Native messaging host** — `com.anthropic.claude_browser_extension` registered under Chrome/Edge HKCU registry, bridges Chrome ↔ Node host
- **Native host** — `%LOCALAPPDATA%\Claude\native-host\chrome-native-host.exe` processes recordings, saves to disk, and provides the `/v1/audio/transcriptions` endpoint via FreeLLMAPI

## Recording Pipeline

1. Operator clicks toolbar icon → `startRecording` in background.js
2. Offscreen document requests `navigator.mediaDevices.getUserMedia({audio: true})`
3. Audio chunks → IndexedDB (stored per-segment with epoch anchors)
4. Segments rotated every ~6s to keep audio durable
5. On stop → `runTranscription` → `transcribe()` in `recorder/transcribe.js`
6. Each segment sent to FreeLLMAPI `/audio/transcriptions` or OpenAI `/v1/audio/transcriptions`
7. Results merged onto shared clock → `trace.json` with 4 tracks: behavior, cursor, images, narration
8. `saveBundleToDisk` → native host writes `trace.json`, `SCHEMA_v0.md`, and `images/` to `~/.config/open-claude-in-chrome/recordings/<id>/`

## Configuration

### OpenAI Key (cloud STT)

Add in Options → "OpenAI Whisper API (cloud)" field. Used when STT engine is set to "OpenAI". Key is stored in `chrome.storage.local` as `openai_api_key`.

### FreeLLMAPI (local STT)

Configure in Options:

| Field | Value |
|-------|-------|
| **Engine** | FreeLLMAPI (local) |
| **URL** | `http://127.0.0.1:31415/v1` (must end in `/v1`) |
| **Key** | Optional — gateway may have no auth |

The recorder appends `/audio/transcriptions` to the base URL. When the engine is FreeLLMAPI, the OpenAI key above is ignored.

### Microphone

Grant access once in Options → "Enable microphone". The permission persists for the extension origin; the offscreen document doesn't show permission prompts.

## Recordings Viewer

Open the extension popup → "Recorded sessions" list shows all saved recordings with:

- Session ID, host, duration, event count, utterance count
- Transcript status (`ok` or reason — e.g. "Transcript pending — transcription did not finish")
- Audio playback button (if audio was captured)
- Raw trace JSON viewer
- Per-track visibility (behavior, cursor, narration)
- "Copy reference" button — produces a paste-able block describing the recording

Each session's reference text follows this contract:

```
Read the browser recording at <path> — an imitation-learning rollout of an expert doing a task.
trace.json holds four tracks on one shared clock (behavior, cursor, images, narration);
SCHEMA_v0.md in that folder is the field reference, and images/ holds the frames.
```

If the transcript failed, a prominent WARNING appears:

```
WARNING — TRANSCRIPT FAILED: <reason>. The narration track is empty or incomplete, so do NOT read a short/absent cognitive[] as the operator having stayed silent. The raw audio is in audio/ and trace.json records per-segment status in transcript_segments. Please tell me this happened.
```

## License

MIT. Free to fork, modify, and redistribute.