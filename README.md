# Limited-Drop Automation — Anti-Detection Browser Bots Case Study (2020–2022)

A two-generation case study of browser automation systems built for limited-release sneaker drops (SNKRS / Nike).

**Source code is intentionally withheld.** This repository documents the engineering decisions, demonstrates working operation via video, and explains the operational model. If working code review is needed under NDA for a specific role, that can be arranged.

> Author's other repo: [`cross-exchange-arbitrage`](https://github.com/kdkkh/cross-exchange-arbitrage) — cryptocurrency exchange arbitrage systems (2017–2020).

---

## Live Demonstrations

### Generation 1 — Queue Bot (CefSharp-based, 2020)

[![Queue bot demo — first-click race automation](https://img.youtube.com/vi/kWBQKNRhnfg/maxresdefault.jpg)](https://www.youtube.com/watch?v=kWBQKNRhnfg)

*The video is titled as part of the "raffle" series for platform-takedown risk reduction at the time. The actual content shows the queue bot performing automatic purchase.*

### Generation 2 — Raffle Bot SaaS (Selenium + custom DSL, 2021)

[![Raffle bot complete build — final demonstration](https://img.youtube.com/vi/6HVMYAzkJCE/maxresdefault.jpg)](https://www.youtube.com/watch?v=6HVMYAzkJCE)

*The completed raffle bot used by paid Discord subscribers from August 2021 through late 2022. Multiple earlier videos in the same channel show the build progression across several iterations.*

Korean narration on both videos. YouTube auto-translate to English available (CC → Settings → Auto-translate). What matters is what's on the screen, not the voice-over.

---

## What This Repository Documents

Two browser automation systems built for the same domain (limited-release sneaker drops) but with different technical philosophies, separated by ~1 year of operational learning:

| | **Gen 1: Queue Bot** | **Gen 2: Raffle Bot SaaS** |
|---|---|---|
| Codename(s) | `NICE_ONE`, `NICE_CONTROL`, `나이키선착` | `NICE_DRAW_PRO_v2` |
| Year | 2020 | 2021–2022 |
| Target action | First-click race ("queue") on instant-buy drops | Raffle entry automation across many drops |
| Browser stack | **CefSharp** (embedded Chromium) | **Selenium + ChromeDriver** |
| Key challenge | Millisecond-level multi-instance coordination | Anti-detection at scale + non-developer scenario authoring |
| Distribution | Internal use / public demo for technical visibility | **Paid Discord-based SaaS** (Aug 2021 – late 2022) |
| Status | Multiple iterative versions; not commercialized | Operated commercially with <100 paid subscribers |

---

## Why Two Different Browser Stacks (CefSharp vs Selenium)

A naive engineer reaches for Selenium for both. These two tasks have genuinely different requirements:

**Queue bots** need:
- Sub-second consistency across many browser instances firing simultaneously
- Direct OS-level window control (positioning, focus, message injection) to coordinate 16+ instances
- **Avoidance of `navigator.webdriver` flag** that Selenium injects (Nike's anti-bot detection looks for this)
- → **CefSharp** (embedded Chromium with no automation flag injection)

**Raffle bots** need:
- Flexible scenario authoring (multiple drop pages with different DOM structures over time)
- Long-running session management with proxy auth
- Anti-detection that survives WebDriver-based automation
- → **Selenium** with `--disable-blink-features=AutomationControlled` and authenticated proxy plumbing

Using one tool for both would have meant fighting one of the two problems with the wrong abstraction. The cost of maintaining two stacks was acceptable; the cost of forcing the wrong tool was not.

---

## Engineering Decisions Worth Noting

### Gen 1 — Queue Bot (`NICE_ONE` family)

**Multi-instance synchronization to millisecond precision.**
A master process distributed launch timestamps to up to 16 worker instances via a shared `_info.txt` file with millisecond-resolution start times. All workers polled for that timestamp and fired at the same instant.

**Win32 API direct window control via P/Invoke.**
`SendMessage`, `FindWindowEx`, `SetWindowPos` imported through `DllImport` — used to position, focus, and send simulated input to the embedded Chromium instances. This is below the level of automation that Selenium exposes; it works because CefSharp is a real .NET-embedded browser, not an external process being puppeted.

**Anti-detection through tool choice, not patching.**
The path of least friction was to avoid `navigator.webdriver` entirely rather than try to spoof it. CefSharp doesn't set it. Selenium does. So Gen 1 used CefSharp.

### Gen 2 — Raffle Bot SaaS (`NICE_DRAW_PRO_v2`)

**Custom scenario DSL — engine/script separation.**
A small text-based mini-language let non-developer team members author site automation flows. Example syntax:

```
[ACTION][ELEM]☞CLASSNAME|btn_mobile_menu◇[CLICK]
[ACTION][ELEM]☞ID|email_input◇[TYPE]☞user@example.com
[ACTION][WAIT]☞2000
```

The engine parsed these scripts and executed them against any Selenium-driven Chrome session. When Nike changed a class name or workflow, the engine code didn't need to change — just the scenario file.

**Authenticated proxy support via runtime-generated Chrome Extension.**
HTTP/HTTPS proxies with username/password authentication don't work directly with Chrome (you can't pass credentials via the command line in a way that survives CDP). Workaround: generate a minimal Chrome Extension on disk per session — `manifest.json` + `background.js` — package it as a `.zip`, and load it into the Chrome instance. The extension's `background.js` registered a `chrome.webRequest.onAuthRequired` handler that returned the credentials. Each session got its own freshly-built extension.

**Anti-WebDriver flag.**
`--disable-blink-features=AutomationControlled` plus other hardening passed to Chrome on launch.

**Multi-user profile isolation.**
`--user-data-dir=<unique-per-account>` ensured each subscriber's Chrome sessions, cookies, and login state were isolated. No cross-contamination, no shared fingerprint.

### SaaS Infrastructure (Gen 2)

**Firebase Realtime Database** — authentication, subscription expiry tracking, duplicate-instance detection across machines (one account couldn't run on two PCs at once).

**Discord bot** — operator-side remote command channel. Used for pushing scenario updates to subscribers, broadcasting drop notifications, and handling support without requiring users to install anything beyond the bot itself.

**Operational separation of public vs paid channels** — the public Discord channel (~200 members) became a target for flood-style harassment; service operations were consolidated to the paid channel so that paying subscribers received reliable updates regardless of public-channel noise.

---

## Operations Summary

| Metric | Value |
|---|---|
| Discord community launch | 2020 |
| Paid SaaS operational period | **August 2021 – late 2022** (~1.5 years) |
| Paid subscribers at peak | Sub-100 |
| Public channel size | ~200 |
| Pricing | Kept private by member consensus |
| Wind-down | Voluntary, late 2022 |
| Pre-launch legal contact | Nike Korea, written response: bot operation not contested, only NIKE trademark usage restricted |

The combination of (1) paid-channel-only operations focus, (2) member-driven pricing privacy, and (3) voluntary windup is the operational signature this case study most wants to convey. The systems worked; the operating decisions around them were the larger learning.

---

## Why Source Is Withheld

Open-sourcing a working raffle/queue bot creates asymmetric harm:

- Once published, the operator (the author) no longer controls who runs it or against whom.
- Subscribers in the paid-SaaS model were known parties with whom an operating policy could be enforced. The public is not.
- Nike Korea's pre-launch correspondence cleared bot operation but explicitly restricted NIKE trademark usage; the trademark restriction is a per-operator obligation, not a per-codebase one. Redistributable source would shift this obligation to downstream operators who may not honor it.
- The raffle bot's value to a paid subscriber lies in being one of a few; freely-available code collapses that value and incentivizes its abuse by larger and less accountable operators.

The engineering itself, however, is portfolio-relevant — and that's what this repository documents.

---

## What This Codebase (Withheld) Demonstrates

Engineering signals visible from the documentation and videos alone:

- **Two distinct browser-automation stacks** chosen by problem requirement, not by habit.
- **Sub-second multi-instance coordination** using Win32-level primitives, not language-level threading abstractions.
- **DSL design** to separate the long-lived engine from the short-lived site-specific scenarios.
- **Runtime artifact generation** (Chrome Extension built on disk per session) to bridge a real platform limitation (proxy auth in headless Chrome).
- **SaaS infrastructure** (Firebase + Discord + per-user data dirs) operated commercially for ~1.5 years.
- **Operator-side judgment** about abuse, pricing transparency, legal verification, and voluntary windup — all of which separate a one-off project from a sustained business.

---

## About the Author

Senior backend engineer based in Korea, ~18 years of engineering experience across systems trading, browser automation, real-time backends, and custodial cryptocurrency payment systems. Currently operating a production crypto payment platform (under NDA) with BSC HD wallets, idempotent transaction handling, and row-level concurrency control.

Prefers asynchronous, text-first collaboration. Comfortable with AI-augmented engineering workflow.

Other portfolio repository:
- [`cross-exchange-arbitrage`](https://github.com/kdkkh/cross-exchange-arbitrage) — cryptocurrency exchange arbitrage systems (2017–2020)

---

## Verifiable Evidence

The narrative is corroborated by:

- **YouTube video series** documenting the build progression of the raffle bot over multiple iterations (linked above are the queue-bot demo and the final raffle-bot demo; intermediate iterations are visible on the same channel).
- **Build timestamps** on the YouTube uploads are independent of any local file metadata, establishing the development timeline.
- **Operational period** documented by paid Discord-channel creation/closure dates, available for verification under NDA on request.
- **Nike Korea pre-launch correspondence** retained; available for verification under NDA on request (subject to email-retention policy at the time).

If a hiring decision needs primary evidence beyond what's published here, reach out and a verification path can be agreed under NDA.
