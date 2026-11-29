# Connecting Muse and Claude Code (SSH edition)

[日本語](README.md)

## Overview

A setup guide for connecting Muse to Claude Code on your own Windows PC over SSH. You ask Claude Code to do work from the Muse chat and get the result back in the chat. The only thing Muse's SSH key can run on the PC is a small front desk script (front.sh) that queues requests.

> **Unofficial.** Made by an individual. Not affiliated with Muse, Claude, Claude Code, or Tailscale.
> If Muse's official "gadget" mechanism (SDK) is available to you, that is the intended route (see the gadget edition: https://github.com/rehikaru/muse-gadget-guide). This guide connects over SSH instead.

## How it fits together

```
You ⇄ Muse (chat)
          │  request passed unchanged over SSH (inside Tailscale, a private network of your own devices)
          ▼
      Front desk (front.sh) … puts the request in a queue
          │
          ▼
      Worker (runs in your signed-in session) … starts Claude Code
          │  result is saved to a file
          ▼
      Muse fetches the result and replies to you
```

## Requirements

- A Windows 11 PC that can stay on
- A Muse that runs on Linux and can run SSH commands
- A paid Claude plan (needed for Claude Code)

## Setup

### Recommended: let your AI agent install it

Give Claude Code on the PC the sentence below. It follows [AGENTS.md](AGENTS.md) (installation instructions for AI agents, in Japanese). For Muse-side steps it shows you the text to paste into the Muse chat. Human steps are limited to things like installing and signing in to Tailscale, running pasted commands in an admin PowerShell, starting the worker, and relaying text between Muse and Claude Code (full list: "人の作業" in AGENTS.md).

```
Clone https://github.com/rehikaru/muse-bridge-guide into ~/muse-bridge-guide and follow its AGENTS.md to connect Muse and Claude Code on this PC over SSH. Ask me for each step that needs a human, one at a time.
```

- You need Claude Code installed and signed in first.
- Never paste tokens into the chat. Run the command the agent gives you in your own Git Bash; the input is hidden.

### Steps (same for manual setup; detailed steps are in Japanese in README.md)

| # | Task | Chapter |
|---|---|---|
| 1 | Check requirements and note your own values (PC folder name, etc.) | 3-1 |
| 2 | Install Git for Windows and Claude Code | 3-2 |
| 3 | Set up the SSH path (Tailscale, OpenSSH server, keys) | 3-3 |
| 4 | Place the front desk (front.sh) and start the worker | 3-4 |
| 5 | Round-trip test (3 checks) | 3-5 |
| 6 | Restrict Muse's key to the front desk only (required) | 3-6 |
| 7 | Give Muse its operating rules | ch. 4 |

- Move on only after each step's check ("確かめ") passes.
- Replace `<…>` with your own values. Steps marked "Muse がやる" are done by Muse: give it this guide.
- Done when: all three round-trip checks return their results in the chat.

## Notes

- Not usable if Muse cannot run SSH (use the gadget edition).
- Claude Code can read and write only one work folder.
- Requests stop while the PC is off or nobody is signed in.
- Between steps 3-3 and 3-6, Muse's key can do anything on the PC (everything, if the account is an administrator). Step 3-6 is required.
- Data flow: requests and results pass through Muse; requests are handled by Claude Code on your PC, which uses Anthropic's service. If anyone else will use it, explain this flow to them first.
- An undo procedure is in chapter 6 ("全部消す（元に戻す）").

## Repository layout

| File | Contents |
|---|---|
| `README.md` | This guide (Japanese) |
| `AGENTS.md`, `CLAUDE.md` | Installation instructions for AI agents (Claude Code reads CLAUDE.md) |
| `frontdesk/front.sh` | Front desk script (placed in `~/frontdesk/` on the PC) |
| `tests/run-tests.sh`, `tests/stub/claude` | Automated tests for front.sh (no real Claude Code needed) |

## License

MIT (`LICENSE`)
