---
title: 'Show HN: SrcWranglr v1.8 – Reliable/Fast Vuln Discovery'
description: 'In the age of AI; Finding vulnerabilities and bugs seems to have become much easier, however many findings are relatively minor or rely on ridiculous configurations you would never find in the wild.So'
pubDate: 2026-12-15T10:57:50
source: 'Hacker News'
sourceUrl: 'https://github.com/jdefrancesco/SrcWranglr'
tags: []
---

In the age of AI; Finding vulnerabilities and bugs seems to have become much easier, however many findings are relatively minor or rely on ridiculous configurations you would never find in the wild.So, I developed SrcWranglr. It is a Visual C/C++ code auditor (for now) that complements agentic bug finding. SrcWranglr itself does a ton of useful stuff:1. Can generate Fuzz harnesses for functions it deems worthy. A Fuzz campaign that triggers a bug means you found a viable issue.2. Enumerates attack vectors ie IPC/networking etc.3. It makes use of static analysis tools. Logs the findings for further triage by either agent or manual. It also has minimal emulation to help trace logic within a function.4. Navigation is simple with modern Ctrl+P commands and so fourth5. Visualize code and data-structs like SourceTrail or Understand.6. My AAVR skills help GLM 5.3 work effectively if you choose to use an agent, I recommend that one.and more..NOTE: I have privately disclosed vulnerabilities to the maintainers of said projects. Please do not ask for the 0day etc.It has successfully found several 0days. One I am willing to mention was found in MiniUpnp (OpenWRT uses it) in minimal time. I was able to develop a full Pre-Auth RCE exploit.You have support for:1. Semgrep + custom rule generation based on project you are auditing 2. flawfinder, cppcheck 3. CodeQL SARIF imports.https://github.com/jdefrancesco/SrcWranglr Comments URL: https://news.ycombinator.com/item?id=50903346 Points: 1 # Comments: 0
