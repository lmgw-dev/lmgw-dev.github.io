+++
title = "lmgw"
description = "A desktop app for Linux and Windows that runs models on your own GPU and serves them through local copies of the OpenAI and Anthropic APIs, with cloud providers behind the same aliases."
[extra]
kicker = "The gateway"
lockup = "lmgw"
status = "Released"
status_kind = "ok"
+++

lmgw, short for local model gateway, runs models on your graphics card, in Podman containers on
Linux and as native processes on Windows. llama.cpp handles text, audio.cpp handles speech and
stable-diffusion.cpp handles images and video. Each model starts when a request needs it and shares
the card under VRAM-aware scheduling.

Clients reach every model through one local port that speaks both the OpenAI and the Anthropic
API, so tools and SDKs built for those services only need a new base URL. Cloud providers
(OpenAI-compatible, Anthropic, Gemini) plug in behind the same aliases. Moving an alias from a local
model to a cloud one goes unnoticed by the client, and while the GPU is on hold, requests can fall
back to the cloud.

It all runs from the system tray. The dashboard opens in its own window and works from a browser
too. For a server without a desktop there is a Podman image.

{{ <flow /> }}

## Screenshots

{% <gallery> %}
{{ <shot src="overview.png" alt="Overview page" title="Overview" caption="running models and live requests" /> }}
{{ <shot src="chat.png" alt="Chat page" title="Chat" caption="any alias, with Markdown, math and Mermaid" /> }}
{{ <shot src="models.png" alt="Models page" title="Models" caption="local models, aliases and upstream catalogs" /> }}
{{ <shot src="usage.png" alt="Usage page" title="Usage" caption="tokens, latency, throughput and cost" /> }}
{{ <shot src="traffic.png" alt="Traffic page" title="Traffic" caption="every request, across both API dialects" /> }}
{{ <shot src="engines.png" alt="Engines page" title="Engines" caption="llama.cpp, audio.cpp and sd.cpp images built from git" /> }}
{{ <shot src="mcp-servers.png" alt="MCP servers page" title="MCP servers" caption="one /mcp endpoint for all tools" /> }}
{{ <shot src="api-reference.png" alt="API reference page" title="API reference" caption="live OpenAPI docs with a request tester" /> }}
{% </gallery> %}

### Voice in the Chat

{% <gallery> %}
{{ <shot src="chat-voice-panel.png" alt="Voice mode in the chat panel" title="Voice mode" caption="the panel in the composer's place" /> }}
{{ <shot src="chat-voice-focus.png" alt="Voice mode in the focus view" title="Focus view" caption="the orb while the voice speaks" /> }}
{{ <shot src="chat-voice-menu.png" alt="The composer's voice menu" title="Voice menu" caption="read-aloud and the window's audio devices" /> }}
{{ <shot src="settings-chat-voice.png" alt="The Voice group in Settings, Chat" title="Settings → Chat → Voice" caption="the defaults every thread inherits" /> }}
{% </gallery> %}

The app window, 1920×1080 at its default 125% interface scale, with the frame and shadow it draws on
Linux. Select a screenshot for the full image.

## Features

**Local models**

- **One container per model.** Chat, embedding and rerank models run on llama.cpp or
  ik_llama.cpp. audio.cpp covers text to speech, speech recognition and a dozen other audio tasks,
  and stable-diffusion.cpp generates and edits images and makes video.
- **VRAM-aware scheduling.** Admission works from measured GPU memory (NVML, or amdgpu sysfs). A
  model that doesn't fit waits, or pushes out an idle one, and idle models hand their memory back.
  A model's footprint counts llama.cpp's compute buffers and the KV cache's real layout. A
  model that fits only partly and can keep the rest in the computer's memory starts with a warning
  that it will be slower.
- **Several graphics cards.** Each NVIDIA card is measured on its own, and each model goes on one
  card with room for it, or on the cards you pin it to. A chat model with a set context that no
  single card holds is split over the fewest cards that do. AMD cards and the Windows build can't
  hand a model a single card yet.
- **A machine check.** At start lmgw checks whether the computer can run local models: the
  graphics card and its driver, NVIDIA's container toolkit, Podman, free space and the engine
  downloads. It says what is missing in plain words, on the Settings → GPU page and the Overview.
  With the RPM it can install the toolkit through a fixed root helper after your confirmation and
  one password prompt; elsewhere it lists the commands to type.
- **Find a model.** Type a model's name as you would say it, or paste a Hugging Face link. lmgw
  searches the hub live and answers one card: the original, the upload and the file that fits your
  card, judged before anything downloads. **Get it** downloads the file with its companions,
  fits its context to the card and creates the model without starting it. Where only a split over
  several cards or a part in memory would hold the file, it lists the ways and asks first.
- **From Hugging Face to a running model.** Download a GGUF together with its projector and draft
  model, and lmgw proposes llama.cpp settings from the file's metadata. Downloads resume after a
  restart and are checked by length and hash.
- **Engine builds and benchmarks.** Build engine images from any git ref, with pull requests merged
  in. Benchmarks measure prefill, decode, VRAM and tokens per joule.

**API and routing**

- **OpenAI and Anthropic APIs on one port.** `/v1/chat/completions`, `/v1/responses`,
  `/v1/embeddings`, `/v1/rerank`, `/v1/messages` and more. A client in either dialect reaches any
  chat model.
- **The OpenAI platform, natively.** An upstream of type `openai` is api.openai.com itself:
  `/v1/responses` goes there as sent, with hosted tools, encrypted reasoning carried across turns,
  service tiers priced as reported and budgets that never undercount. Other OpenAI-shaped providers
  are `openai_compatible`.
- **Anthropic, natively.** Between a Messages client and an Anthropic upstream, lmgw carries thinking
  blocks with their signatures, blocks it doesn't model, cache marks, citations, compaction and
  context management, and Files API sources whole. Other routes get the nearest equivalent, and
  `x-lmgw-params-ignored` names what was left out.
- **Structured output everywhere.** `response_format`, `text.format` and `output_config.format` are
  one field that each egress writes in its upstream's form. A model that can't produce it is refused
  early with a clear error.
- **Local or cloud behind one alias.** Streaming, tool calls and reasoning are translated in both
  directions, so switching an alias changes nothing for the client.
- **Fallbacks.** Every model and alias has one fallback, used for every reason it can't answer: the
  GPU hold, a benchmark, memory taken by another program, a card that isn't set up, an exhausted
  quota (read from OpenAI's own API so far) or an unreachable upstream. It works on every route:
  chat, embeddings, rerank, audio, images and the rest. A fallback can hand on to its own. The
  `x-lmgw-fallback` response header names the alias that answered.
- **Model capabilities in `/v1/models`.** Context length, output limit, modalities and reasoning
  controls, per model.
- **Voice conversations.** `/v1/realtime` speaks OpenAI's Realtime protocol over a WebSocket, and
  `/v1/realtime/calls` over WebRTC (Opus over UDP, with no STUN or TURN, so the client must reach
  lmgw directly on the LAN or through a VPN). Either answers with a cascade of your own models:
  turn detection inside lmgw, speech to text, a chat model with tools, and text to speech.
- **MCP gateway.** Stdio servers (isolated in Podman by default) and HTTP servers sit behind one
  `/mcp` endpoint, each under its own tool prefix, with their resources and MCP Apps views passed
  through.
- **Approvals for MCP tools.** A thread or folder can make tools wait for an approval. The turn
  stops at the call, and you approve or decline it on the call's card in the Chat, or from a paired
  device.
- **Late tool results.** A tool that its MCP server runs as a task (MCP Tasks) no longer holds the
  turn: its result enters the thread when it arrives, and a voice session speaks it.

**Documents and knowledge**

- **Document conversion.** `POST /v1/documents/convert` turns files into Markdown, plain text or
  JSON: PDFs, Word, PowerPoint, Excel and OpenDocument files, web pages, EPUB books, e-mail and
  Outlook messages. Optional programs add more, such as tesseract for scans. Models that read
  scanned pages, describe pictures or transcribe sound are off until you pick them. Tools that call
  docling-serve can call lmgw instead; its chunk routes are not there yet. On Windows, PDFs and
  several other formats are not read yet.
- **Library docs for small models.** lmgw ingests the documentation of the libraries you use, one
  corpus per library version, and serves it to any agent as MCP tools. Search fuses BM25 with
  embeddings and can rerank, and every chunk is the original text word for word.
- **Knowledge bases for your own files.** PDFs, office documents, spreadsheets, EPUB books
  and Outlook messages go into named collections. In the Chat, answers cite numbered excerpts that open the passage in its file.

**Operations and the desktop**

- **Decision models.** `/v1/systemone` relays typed questions to a local llama.cpp decision model,
  or to an OpenAI-compatible upstream, and gets calibrated probabilities back.
- **Labs.** The Image and Audio labs try the image and speech routes, and the Documents lab the
  document conversion. The Video lab makes clips with Wan, LTX-2.3, HunyuanVideo 1.5 and other video
  models, from text, pictures, control frames or audio, depending on the model; no `/v1` route makes
  video yet. The Decision lab compares and perturbs inputs and runs a question set over a CSV or
  JSONL file, and the Voices lab collects candidate voice samples for the voice library. The labs
  keep their history until you delete it.
- **Usage and cost.** Every request is logged with its tokens, latency and price, with charts by
  alias and key.
- **API keys with policy.** A key can carry alias and tool scopes, a budget, rate limits and a
  concurrency cap. A key limited to some models lists only those.
- **Accounts.** Several people can sign in to the dashboard with their own passwords, and an audit
  log records what they change. The server image always has accounts; on the desktop they are a
  switch, off at first.
- **GPU hold.** A tray switch pauses local models while you need the card for something else.
  Speech models switched to the CPU keep serving.
- **Chat, with voice.** Chat with any alias, with attachments, knowledge bases and MCP tools.
  Built-in image and audio tools let a model generate, edit and upscale pictures and speak or
  transcribe audio, with a card for re-rolling, varying and editing a result.
  Dictate, have replies read aloud, or talk in voice mode, all on your own speech models.
  Regenerating a reply keeps the earlier answers to page through, and a local model that answered
  gives the conversation its title.
- **Personality profiles.** A profile bundles a system prompt, reasoning settings and a voice.
  Give one to a thread or a folder, and try a draft out loud before you save it.
- **Paired client apps over the device link.** A desktop or phone app pairs through a link or QR
  code and enrols a key it made itself with lmgw's own certificate authority. You confirm a short
  code in lmgw, and from then on the app connects to a separate TLS listener with its
  certificate (mutual TLS, no bearer key). The listener is off until the first pairing turns it on.
  The app shares the Chat with the dashboard, follows a feed that also works as a push channel for a
  phone, and can host MCP tools of its own that the Chat, agents and other clients use.
  A paired device can also offer a file to another device of the same app, relayed through lmgw.
  [Kai](@/kai.md), [Kai mobile](@/kai-mobile.md) and [Kai for Firefox](@/kai-firefox.md) (through
  Kai) are the apps built this way.
- **A native window, a browser too.** The dashboard is written in Rust (Leptos, compiled to
  WebAssembly). On Linux the window draws its own frame, with the buttons in the desktop's order; on
  Windows it keeps the native one. The theme follows the desktop's light or dark mode. Bind lmgw to
  your network and the same dashboard works in a browser.
- **A server image.** `lmgw-server` is the gateway and dashboard without the tray app, in a rootless
  Podman image with accounts, TLS and a mode for a trusted reverse proxy.

## Requirements

- **Linux or Windows, x86_64.** Linux is the main platform: developed and used daily on Fedora, and
  packaged as an RPM, an Arch Linux package or an AppImage. Windows has a native build with its own
  installer. There is no macOS build yet.
- **Podman** runs local models and stdio MCP servers on Linux. The Windows build runs the engines as
  native processes instead. Cloud-only use needs no GPU.
- **An NVIDIA GPU** is the tested path. On Linux it needs the driver and the NVIDIA Container
  Toolkit, which the machine check can install. AMD works on a Ryzen APU with Vulkan images, as
  [docs/amd-arch.md](https://github.com/lmgw-dev/lmgw/blob/main/docs/amd-arch.md) describes. On
  Windows, cards that CUDA doesn't cover, AMD and Intel ones included, use the engines' Vulkan
  builds.

## Install

### Linux

Download the RPM from the [latest release](https://github.com/lmgw-dev/lmgw/releases/latest) and
install it:

```sh
sudo dnf install ./lmgw-*.x86_64.rpm
```

From then on the app checks for new releases and offers to install them. On Arch Linux, take the
`.pkg.tar.zst` from the same release instead. The app doesn't update that package yet, so you
install each release yourself:

```sh
sudo pacman -Syu && sudo pacman -U ./lmgw-*-x86_64.pkg.tar.zst
```

Some releases also carry an AppImage, built on current Fedora, so it needs a glibc at least that
recent. The [README](https://github.com/lmgw-dev/lmgw#building-from-source) explains how to build
from source.

### Windows

Download `lmgw_<version>_x64-setup.exe` from the same release and run it. It installs for the
current user, without administrator rights, and the app offers later releases by itself. The
installer is not signed yet, so SmartScreen warns about an unknown publisher. lmgw downloads the
engines on first use and picks the CUDA, Vulkan or CPU build for your card. Agents, engine builds
from git and text from PDFs are not on Windows yet.

### Server

The Podman image runs under a rootless Quadlet unit.
[docs/server.md](https://github.com/lmgw-dev/lmgw/blob/main/docs/server.md) covers building,
installing and running it. The releases don't carry the image yet.

## Quick start

1. Start **lmgw** from the application menu. It lands in the tray, and **Open dashboard** opens the
   dashboard, already signed in.
2. Add a model. For a local one, use **Models → Find a model**, or pick a file yourself with
   **Models → Add from Hugging Face**. For a cloud model, add a provider under **Upstreams**.
3. Call it in either dialect, by the name **Models** lists for it. An alias is optional and gives a
   model a name of your own:

```sh
# OpenAI style
curl http://127.0.0.1:8787/v1/chat/completions \
  -H 'content-type: application/json' \
  -d '{"model": "my-model", "messages": [{"role": "user", "content": "Hello!"}]}'

# Anthropic style, same model
curl http://127.0.0.1:8787/v1/messages \
  -H 'content-type: application/json' -H 'anthropic-version: 2023-06-01' \
  -d '{"model": "my-model", "max_tokens": 512, "messages": [{"role": "user", "content": "Hello!"}]}'
```

The gateway listens on `127.0.0.1:8787`, loopback only, and accepts `/v1` requests without a key
until you turn on **Require a client key on /v1**. Turn it on before you bind lmgw to anything but
loopback. [Build on lmgw](@/docs/clients.md) covers clients in more depth.

## Learn more

- The [README](https://github.com/lmgw-dev/lmgw#readme) has the full feature list, voice setup and
  development notes.
- [docs/agents.md](https://github.com/lmgw-dev/lmgw/blob/main/docs/agents.md) explains agents:
  chat presets, batch pipelines and container agents.
- [docs/backends.md](https://github.com/lmgw-dev/lmgw/blob/main/docs/backends.md) covers building
  and pinning engine images.
- [docs/documents.md](https://github.com/lmgw-dev/lmgw/blob/main/docs/documents.md) is the guide to
  document conversion: formats, options, the optional programs and the docling-serve routes.
- [docs/server.md](https://github.com/lmgw-dev/lmgw/blob/main/docs/server.md) covers running lmgw on
  a server, and [docs/accounts.md](https://github.com/lmgw-dev/lmgw/blob/main/docs/accounts.md)
  sign-in accounts on the desktop.
- [docs/design/](https://github.com/lmgw-dev/lmgw/tree/main/docs/design) holds a design record for
  each major feature.
- The [API compatibility](@/docs/compat.md) page shows how the OpenAI and Anthropic routes fare
  against the official SDKs, model by model, from a live check.
- The [releases](@/releases.md) page lists what changed in each version.
