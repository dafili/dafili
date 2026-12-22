<div align="center">

<img src="https://raw.githubusercontent.com/dafili/dafili/main/assets/banner.jpg" alt="Renhua Wei — homelab desk: code, books, and the rack the tools are tested on" width="100%" />

# Renhua Wei · `dafili`

**One tool shipped and running, 16 patches merged into other people's projects, 38 postmortems with the numbers still attached.**

Independent developer · Sichuan, China

[![WIPLink](https://img.shields.io/badge/WIPLink-shop%20floor-2f6f4e?style=flat-square)](https://wiplink.com)
[![Dev.to](https://img.shields.io/badge/Dev.to-dafili-0a0a0a?style=flat-square&logo=dev.to&logoColor=white)](https://dev.to/dafili)
[![Hashnode](https://img.shields.io/badge/Hashnode-blog-2962ff?style=flat-square&logo=hashnode&logoColor=white)](https://mediaforge-studio.hashnode.dev)
[![Email](https://img.shields.io/badge/Email-support%40dafili.cn-c92a2a?style=flat-square&logo=maildotru&logoColor=white)](mailto:support@dafili.cn)

</div>

---

## What I work on

Most monitoring lies in a specific way: it reports success it never verified. A backup job exits `0` while the dump was truncated. A probe reports `timeout` and cannot say whether the target died or the probe did. A check passes because the thing it was supposed to test was never actually run.

I build tools that separate **"the command finished"** from **"the thing is actually true"**, and I write about the difference with measurements rather than assertions.

---

## Shipped and running

One tool, live, built solo. It started as a problem I hit myself and had to solve before I could sell anyone anything.

| | Project | What it does |
|---|---|---|
| 🪵 | **[WIPLink](https://wiplink.com)** | Job tracking for 3–20 person woodworking shops. Scan a QR sticker at each stage; good and scrap counts land on the office board without the phone call. |

---

## Open source

Where I can add something a maintainer would otherwise have to write themselves, I send the test and the measurement instead of an opinion.

### Merged — 16 pull requests across seven repositories

| Repository | PRs | Change |
|---|---|---|
| **[magitech-ai/animas](https://github.com/magitech-ai/animas)** | [#53](https://github.com/magitech-ai/animas/pull/53) [#56](https://github.com/magitech-ai/animas/pull/56) [#57](https://github.com/magitech-ai/animas/pull/57) [#58](https://github.com/magitech-ai/animas/pull/58) [#61](https://github.com/magitech-ai/animas/pull/61) [#83](https://github.com/magitech-ai/animas/pull/83) [#84](https://github.com/magitech-ai/animas/pull/84) [#122](https://github.com/magitech-ai/animas/pull/122) | `+724 −62` across eight — logger clipping on visible width and re-closing open SGR sequences, throttle windows driven by the monotonic clock, disposer wired before a service becomes visible, absolute and nested target paths in `Scaffold.start`, an `ERROR` level read as unset, infinite recursion when `__cause__` loops back on itself, and an HMR watch debounce flush that kept firing after the watcher stopped. |
| **[daniel-ospina/tortoise](https://github.com/daniel-ospina/tortoise)** | [#14726](https://github.com/daniel-ospina/tortoise/pull/14726) | `+652 −55` — the `#appeal` section `appeal_url()` names, plus a guard on the fragment class. |
| **[AfterShip/email-verifier](https://github.com/AfterShip/email-verifier)** | [#235](https://github.com/AfterShip/email-verifier/pull/235) [#238](https://github.com/AfterShip/email-verifier/pull/238) [#242](https://github.com/AfterShip/email-verifier/pull/242) | `+442 −0` — pins the MX-before-dial ordering in `newSMTPClient` so it is offline and deterministic; covers `GenerateRandomEmail` and `getMD5Hash`, the two pure functions with none; and classifies resolver failures from the DNS error flags rather than their wording. |
| **[openvibely/openvibely](https://github.com/openvibely/openvibely)** | [#2164](https://github.com/openvibely/openvibely/pull/2164) | `+102 −12` — when the rich-message preference is switched off mid-turn, the Telegram path returned `(false, nil)`, neither sent nor failed; it now falls back to the legacy send instead of dropping the final answer. |
| **[RobinaMirbahar/railpulse-gemma-cloudrun](https://github.com/RobinaMirbahar/railpulse-gemma-cloudrun)** | [#3](https://github.com/RobinaMirbahar/railpulse-gemma-cloudrun/pull/3) | `+167 −8` — a guardrail that read a missing sensor as "no wind" now fails closed on unknown blocks, occupied sidings and unreadable wind. Nine failing tests written first, all nineteen green after. |
| **[huggingface/legion](https://github.com/huggingface/legion)** | [#222](https://github.com/huggingface/legion/pull/222) | `+39 −4` — keyless endpoints now get the placeholder key `legion-no-key` instead of failing the auth check outright. |
| **[HeyPuter/puter](https://github.com/HeyPuter/puter)** | [#4411](https://github.com/HeyPuter/puter/pull/4411) | `+19 −1` — install documentation: the Docker path the instructions skipped, reproduced before it was written up. |

### Open — 14

| Repository | Pull requests | Change |
|---|---|---|
| **[OpenHands/extensions](https://github.com/OpenHands/extensions)** | [#1069](https://github.com/OpenHands/extensions/pull/1069) | count a merged or closed pull request as a complete dependency. |
| **[OpenHands/software-agent-sdk](https://github.com/OpenHands/software-agent-sdk)** | [#7524](https://github.com/OpenHands/software-agent-sdk/pull/7524) [#7223](https://github.com/OpenHands/software-agent-sdk/pull/7223) | keep conversation and fire-and-forget webhook tasks referenced until they finish. |
| **[VeridionLabs/veridion](https://github.com/VeridionLabs/veridion)** | [#121](https://github.com/VeridionLabs/veridion/pull/121) [#120](https://github.com/VeridionLabs/veridion/pull/120) | repair the argument-less `SorobanClient` spec that broke `format:check`, and a timestamp-dependence detection plugin. |
| **[seasonedcc/seasoned-skills](https://github.com/seasonedcc/seasoned-skills)** | [#743](https://github.com/seasonedcc/seasoned-skills/pull/743) | refuse an explicit-cd command whose first-line directory is not there. |
| **[taurheim/scrobblify](https://github.com/taurheim/scrobblify)** | [#239](https://github.com/taurheim/scrobblify/pull/239) [#238](https://github.com/taurheim/scrobblify/pull/238) [#236](https://github.com/taurheim/scrobblify/pull/236) [#223](https://github.com/taurheim/scrobblify/pull/223) | bound the chunk index and gate the job cap inside the insert, honour `UNREACHABLE_WORKER_PORT`, name the failing test files in the runner summary, and drop Spotify's Unknown Track / Unknown Artist rows at import. |
| **[tenstorrent/tt-metal](https://github.com/tenstorrent/tt-metal)** | [#63655](https://github.com/tenstorrent/tt-metal/pull/63655) | `RelWithDebugInfo` → `RelWithDebInfo`, a build-type typo that silently produced an unoptimised build. |
| **[xeprotocol/xe](https://github.com/xeprotocol/xe)** | [#1620](https://github.com/xeprotocol/xe/pull/1620) | wire `StoreReadErrors` into metrics and fail `store_readable` on new read errors. |
| **[yukkcat/chatgpt2api](https://github.com/yukkcat/chatgpt2api)** | [#54](https://github.com/yukkcat/chatgpt2api/pull/54) [#53](https://github.com/yukkcat/chatgpt2api/pull/53) | emulate function tools on `/v1/chat/completions`, and report dropped tools instead of dropping them silently. |

> Fourteen merged, fourteen open. I do not describe an open pull request as merged — that distinction is the whole subject of the writing below.

---

## Writing

Thirty-eight published postmortems in the Silent Failure series, each built around one real bug I hit, with the failing output kept in the post. Recent three:

- **[#38 The Policy Was Still There, the Webhook Wasn't](https://dev.to/dafili/silent-failure-38-the-policy-was-still-there-the-webhook-wasnt-327b)** — a Kubernetes policy autogen failure left the `continue` in place, the webhook block was never appended, and `WebhookConfigured` kept reporting `True`; the policy simply disappeared from the wire while claiming it was configured.
- **[#37 (false, nil) Is Neither Sent nor Failed](https://dev.to/dafili/silent-failure-37-false-nil-is-neither-sent-nor-failed-2nh8)** — when the rich-message preference was switched off mid-turn, `sendRichMessage` returned `(false, nil)`: neither the sent branch nor the error branch fired, and the final answer was dropped without a trace.
- **[#36 Five Failure Branches, and Only Three of Them Told the Phone Anything](https://dev.to/dafili/silent-failure-36-five-failure-branches-and-only-three-of-them-told-the-phone-anything-4j11)** — two of five failure branches in the 5G message forwarder only logged a warning and returned `nil`, so the UE never learned the message was not delivered and waited on a timer until it expired.

All thirty-eight live on [Dev.to](https://dev.to/dafili), mirrored to [Hashnode](https://mediaforge-studio.hashnode.dev).

---

## Stack

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Go](https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![Bash](https://img.shields.io/badge/Bash-4EAA25?style=flat-square&logo=gnubash&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-009639?style=flat-square&logo=nginx&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)
![systemd](https://img.shields.io/badge/systemd-000000?style=flat-square&logo=systemd&logoColor=white)
![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=flat-square&logo=playwright&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)

---

<div align="center">

**If you found a bug in something I shipped, tell me — the reproduction is worth more than the complaint.**

<sub>Every number on this page was measured, not estimated. Where it was wrong, it was corrected in public. Counts last checked 2026-12-22.</sub>

</div>
