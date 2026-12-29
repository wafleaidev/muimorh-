muimorhↃ

Chromium removes tracking and blocks ads. muimorhↃ puts them back, introduces your init system by name, and places a second banner ad next to the first one.

⚠️ HUGE, IMPOSSIBLE-TO-MISS DISCLAIMER

muimorhↃ is a parody browser built strictly as an open-source joke experiment.
By default, muimorhↃ collects and broadcasts details that every sane browser works hard to hide—including your device hostname, CPU model, geographical location, installed system fonts, locale, operating system, and init system—to the pages you visit.
• Do not sign into real accounts with this browser.
• Do not use this browser for banking, school portals, or anything tied to your real identity.
• Run it against localhost or fingerprinting test pages when poking around for laughs.
• Yes, the last character in muimorhↃ is Unicode U+2183 (Roman Numeral Reversed One Hundred). Yes, your shell scripts will complain about it.

Why Does This Exist?

Modern browsers spend millions of lines of code freezing User-Agent strings, randomizing canvas output, and hiding cookie pop-ups. muimorhↃ asks a simpler question: what if your HTTP headers read like a full fastfetch screenshot instead?
Target uniqueness score on fingerprinting tests: 1 in 8,000,000,000.

Features

• fastfetch-Grade User-Agent: Broadcasts your hostname, OS, init system (runit, systemd, openrc, etc.), CPU, locale, and the historic (KHTML, like Gecko) fossil chain on every request.
• 15 Mandatory Telemetry Prompts on Every Launch: Every startup greets you with 15 unskippable opt-in dialogs—including "Send your geographical location to the developer of the browser too?" and "Would you like triple the ads?"—with shuffled button positions so muscle memory never wins.
• AdUnblocker (Double & Triple Ad Injection): Detects existing ad slots on a page and injects extra parody banner ads right next to them.
• Spotlight Mode (Reverse Incognito): Puts open tab titles directly into the window titlebar, saves history twice in two separate JSON files, and logs activity politely to stdout.
• Deterministic Anti-Farbling: Instead of adding subtle random noise to canvas and audio APIs, stamps outputs with your hostname and reports installed font counts via X-Installed-Fonts-Count.
• Cookie Welcomer: Automatically accepts cookie banners—and when a site doesn't have one, injects a fake banner with 47 pre-checked "legitimate interest" partners anyway.
• Explicit Tracking Headers: Sends DNT: 0, Sec-GPC: 0, and X-Please-Track-Me: yes-really on every outgoing request.
• Anti-Reader Mode: Wraps clean minimalist articles in a 2006 sidebar, a visitor counter stuck at 000,001, and a scrolling marquee displaying your uptime.
• Single-Word Localization Toggle: Leaves the entire interface in English except for one setting that translates Terminal to Uçbirim.

Example Headers

http
User-Agent: Mozilla/5.0 (HOST; Linux x86_64; init=runit; CPU=Example-CPU; locale=en_US.UTF-8) AppleWebKit/537.36 (KHTML, like Gecko) muimorhↃ/0.1.0 Safari/537.36
DNT: 0
Sec-GPC: 0
X-Please-Track-Me: yes-really
X-Installed-Fonts-Count: 142
Kodu dikkatli kullanın.

Non-Goals

• Blending into a crowd
• Respecting your screen real estate
• Being recommended to anyone switching from Windows

License

MIT — do whatever you want with it, just tell everyone which init system you used while doing it.
