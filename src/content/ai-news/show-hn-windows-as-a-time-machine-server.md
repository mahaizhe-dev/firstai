---
title: 'Show HN: Windows as a Time Machine Server'
description: 'For the last few years I''ve been working on developing a custom SMB server which works with Time Machine on the Mac. It is not a Fuse FS nor uses Samba. You do not need to manually create a sparse bun'
pubDate: 2026-12-24T21:51:19
source: 'Hacker News'
sourceUrl: 'https://apps.microsoft.com/detail/9n57sjns06nz?hl=en-US&gl=US'
tags: []
---

For the last few years I've been working on developing a custom SMB server which works with Time Machine on the Mac. It is not a Fuse FS nor uses Samba. You do not need to manually create a sparse bundle...Being unemployed for a year has given me the time to actually get it done.Development is on Debian and Mac with VSCode. Engine is C++20 using Boost ASIO and coroutines. Lots of gtest and Python testing for mounts.I've released the Windows version (30 day free trial) and a Mac version is in TestFlight (will also be 30 day free trial).The Windows version provides two shares, one that is straight to disk and another that uses Rabin deduplication to compress a backup on the fly. Macs on the Lan can connect to it using Windows credentials (including AD). The compressing share can also be mounted as a network drive on Windows to create a compressing "network" drive. Works with a couple of C++ services and a C# UI to manage the services.The Mac version is similar though doesn't do direct storage (no point) and is localhost only. So, TM sees it as a SMB server and it gives you the same Rabin deduplication and compression as the Windows version. UI is Obj-C++ with the C++ engine.You can get some more info here if it interests you: https://www.objective-apps.comI'm the author. Let me know what you think of it. Comments URL: https://news.ycombinator.com/item?id=51043226 Points: 2 # Comments: 0
