---
name: Civitai to LoRA Manager
years: 2026
kind: extension
blurb: A Chrome extension for civitai.com that shows which models are already in a local ComfyUI library, and downloads the rest into the right folder in one click.
tags: TypeScript, React, MobX, Chrome Extensions, Bun
topics: developer-tools, ai-pipeline, networking
slug: lora-loader
accent: #f07a2a
link-github: https://github.com/rvion/lora-loader-free-extension
link-live: https://chromewebstore.google.com/detail/lndbjdcfheikiaohmfdhninonebdjegl
---

Civitai to LoRA Manager is a Chrome extension for people who run image models
on their own machine with ComfyUI. On every civitai.com model page and model
card, it shows whether that model is already in the user's LoRA Manager library
(a ComfyUI plugin), and it downloads the missing ones into a chosen folder in
one click. It talks only to LoRA Manager's HTTP API, on the address the user
gives. It is open source (MIT) and published on the Chrome Web Store.

## Interesting technical things

- **The service worker makes every call to the local server.** A fetch from a
  content script carries civitai.com's origin, so CORS and Chrome's Private
  Network Access block it from reaching `127.0.0.1`. The background worker
  holds host access to `localhost` from install, and any other address is an
  optional permission asked once per host. This keeps the store listing off
  the broad "read and change all your data on all websites" warning.
- **One header removed, for one sender.** Recent ComfyUI answers 403 to a
  loopback request whose `Origin` differs from its `Host`. A
  `declarativeNetRequest` session rule strips `Origin` only from requests the
  extension itself sends (tab id -1) to the configured host, and it is
  installed again whenever the address changes.
- **Downloads that outlive the worker.** LoRA Manager's download call answers
  only when the file is complete, and a Manifest V3 worker can be stopped at
  any time. So the worker waits 3 seconds for a fast failure, then reports
  "started"; the card polls progress every second, with active downloads kept
  in session storage. "Download all" starts every marked file at once and lets
  the server's own queue of 5 run them, instead of a client side runner that
  would die with the worker.
- **One observer for every card on the site.** A single debounced
  `MutationObserver` finds each link to a model that holds an image or a
  video, asks the server about unknown ids in batches of 100, and draws one
  badge per card. A badge is rewritten only when its text changes, so the
  extension's own DOM writes never wake the observer again.
- **Rules that choose the folder.** A rule maps conditions (tags, name, base
  model, type) to a root and a subfolder, and the first match wins. `{base}` in
  a path becomes a folder safe slug of the base model (`Flux.1 D` becomes
  `flux1d`), and base model names match without case, spaces or punctuation.
  The folder choice is one pure function, covered by tests.
- **Typing inside a shadow root on someone else's site.** The extension's UI
  lives in shadow roots, so civitai's document level hotkeys see the shadow
  host as the target and fire while the user types ("/" jumps to search). Each
  host stops key events whose real target, `composedPath()[0]`, is one of its
  own fields.

## Status

Version 2.22.0 (November 2026), on GitHub releases and the Chrome Web Store.
Store assets and screenshots are built by scripts: the screenshots come from
the built extension running in a real Chromium on civitai.com.
