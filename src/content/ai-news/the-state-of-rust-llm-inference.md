---
title: 'The state of Rust LLM inference'
description: 'A long time ago I wanted to use my two 3090''s to run LLMs locally for coding projects, and couldn''t get speed parity with https://github.com/EricLBuehler/mistral.rs. Opened an issue about it but they '
pubDate: 2026-12-31T03:48:26
source: 'Hacker News'
sourceUrl: 'https://news.ycombinator.com/item?id=51128386'
tags: []
---

A long time ago I wanted to use my two 3090's to run LLMs locally for coding projects, and couldn't get speed parity with https://github.com/EricLBuehler/mistral.rs. Opened an issue about it but they couldn't reproduce, and so I ended up building a wrapper for llama.cpp so I could use it from Rust.I've been dreading updating after so long (seriously I had like \~2k lines of code for a simple request with comments) so I started with benchmarking mistral.rs to see if I should just use it instead. And.... happy surprise: mistral.rs is now as fast or faster than llama.cpp in most cases across linux, windows, and mac. That's awesome and I just wanted everyone to know they don't need to depend on external dependencies anymore.I ended updating lmcpp wrapper any ways for two reasons 1) I did have some issues with mistral.rs on my windows pc with my 4080. The fixes are pending in the next release though. 2) llama.cpp still has wider model support. Also, I had all these tokens to use for codex and claude over the holidays and why not? I know people have feelings about AI, but it turned what would of been a torture of a project (updating a large API) into something rather simple. It also found some bugs I missed in my initial design (cross platform file locks are hard).I have what I benchmarked on this dioxus landing page: https://shelbyjenkins.github.io/llm_client/speed. Limited coverage to just the hardware I have, but feel free to run the benchmarks and make a PR if you'd like. Comments URL: https://news.ycombinator.com/item?id=51128386 Points: 1 # Comments: 0
