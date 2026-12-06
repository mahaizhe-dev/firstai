---
title: 'Show HN: Webcadr, a MIT CADR Lisp Machine emulator, runs in browser'
description: 'MIT Lisp Machines were highly innovative personal workstations from 70s-80s that ran system software written in Lisp.These computers were used to pioneer early opensource work like Emacs text editor, '
pubDate: 2026-12-06T22:04:38
source: 'Hacker News'
sourceUrl: 'https://stass.github.io/webcadr/'
tags: []
---

MIT Lisp Machines were highly innovative personal workstations from 70s-80s that ran system software written in Lisp.These computers were used to pioneer early opensource work like Emacs text editor, but are largely unknown. So I wanted to bring an easy way for people to experience their magic.The machines themselves were microcoded, also in LISP. webcadr emululates the LISP machine on microcode level and runs the original system SW. Both the microcode and emulator gets compiled into WASM and runs fully in browser for speed. On macbook, it gets up to 10x of the speed of the original machine.All on-disk changes are stored into a local OPFS-backed storage, so everything you change gets preserved and the machine gets resumed from the saved state when you come back.There is also an upload/download functionality. You can upload a new .lisp file to the machine and run it there. Or download files you create.Excited for all of you Lisp Machine enthusiasts to try it! Comments URL: https://news.ycombinator.com/item?id=50788315 Points: 2 # Comments: 0
