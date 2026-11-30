<p align="center">
  <img src="docs/wordmark.png" alt="Fade X Code" width="360">
</p>

<h1 align="center">Fade X Code</h1>

<p align="center">
  A Windows desktop app where your AI coding accounts work together as one team.<br>
  Codex · Claude Code · Gemini CLI · Antigravity · any command-line AI
</p>

<p align="center">
  <a href="https://github.com/f4deex/Fade-X-Code/releases/latest"><b>⬇ Download the latest version</b></a>
</p>

---

## What it does

You tell **Light Yagami** what you want. He answers questions himself, and for something to build he asks
everything that matters once. Then the team takes it from there, without you, until the work passes review.

| Role | Job |
|---|---|
| **Light Yagami** | Talks with you. Answers questions alone, gathers every detail, writes the brief. The only one who needs you. |
| **Nighteye** | Studies the project, finds real bugs, researches, and closes every gap in the brief. |
| **Erwin Smith** | Compares the proposals, picks or combines the best, writes the plan, and decides anything the build gets stuck on. |
| **Sora** | Challenges the plan before any code is written: blockers, major and minor points. |
| **Rimuru** | Builds the plan step by step and fixes the bugs. |
| **Lawliet** | Strict, independent review. Runs every check. Passes only when nothing is left to change. |

When something fails, nobody just tries again: **Nighteye** finds the root cause and the best fix, **Erwin** checks
it and plans the fix, then **Rimuru** builds and **Lawliet** reviews again. You're never asked after the first talk:
anything only you can provide (API keys, licences, servers) is built ready for it, and the final message lists what
to plug in.

Small changes skip the team: Rimuru does them alone and one Lawliet checks them. Roles, their instructions,
access and number of seats can all be changed in the app.

<p align="center"><img src="docs/screenshots/talk.png" alt="Light Yagami asking what the team needs" width="820"></p>
<p align="center"><img src="docs/screenshots/team.png" alt="The team debating, building and reviewing" width="820"></p>

## Features

- **Many accounts as one.** Add several Codex, Claude, Gemini or Antigravity accounts. When one reaches its usage
  limit, the work moves to the next, and the team waits for a reset by itself if every account is out.
- **Feels like the tools themselves.** Codex runs through `codex app-server` and Claude Code through its streaming
  mode, the same way their own apps do: each task keeps its session, so follow-ups remember everything.
- **Approvals in the app.** When Codex or Claude wants to do something its access doesn't cover, you get
  **Allow**, **Allow for this task** or **Deny** right on the card.
- **Live steps and diffs.** Every command, edit and search shows up as it happens; click an edit to see the change.
- **Add to a running chat.** Type more while an account works and it's added to what it's doing.
- **Code mode.** A built-in editor with explorer, search, git changes and commits, and *Ask AI* on any file.
- **Usage page.** Tokens per day, model and account, and each account's session and weekly limits with reset times.
- **Updates itself.** New versions install from this page's releases, in place, with nothing to re-download.
- **Works through big jobs.** Milestones, parallel parts on separate accounts, a queue of briefs and an
  optional keep-improving pass. A progress strip shows every round.
- **Safe to leave running.** A checkpoint before every round with **Undo**, **Resume** after closing the app,
  and a Windows notification when it's done.
- **Crew badges or your own pictures.** Each role has a badge for its job, or set any picture you like in *Roles*.
- **Private.** Everything stays on your PC. API keys are stored encrypted for your Windows user.

<p align="center"><img src="docs/screenshots/roles.png" alt="Roles page" width="820"></p>

## Install

1. Download `FadeXCode.exe` from the [latest release](https://github.com/f4deex/Fade-X-Code/releases/latest).
2. Run it. The app isn't code-signed yet, so Windows SmartScreen may warn the first time:
   choose **More info → Run anyway**.
3. Open **Accounts → Add account**. Fade X Code installs the AI tool it needs into its own folder
   (`%APPDATA%\FadeXCode\tools`) and opens the sign-in. Nothing is installed system-wide.
4. Choose a project folder and tell Light what to build.

**Requirements:** Windows 10 or 11 (64-bit) with Microsoft Edge WebView2, which Windows already includes.
An account for at least one AI tool: ChatGPT (Codex), Claude, Google (Gemini CLI or Antigravity), or an API key.

## Updating

The app checks this repository's releases when it starts and every 6 hours. When there's a newer version, an
**Update to …** button appears in the sidebar. *Settings → Updates → Check now* checks right away.

## FAQ

**Windows says the app is from an unknown publisher.** It isn't code-signed yet. Choose *More info → Run anyway*.
The SHA-256 checksum of each release is attached as `FadeXCode.exe.sha256`.

**Does it send my code anywhere?** Only to the AI tools you sign in to, exactly as when you use them yourself.
Fade X Code has no server of its own.

**Which AI tools can I use?** Codex, Claude Code, Gemini CLI and Antigravity are built in. Any other
command-line AI can be added as a custom tool.

**Can I change the team?** Yes. In *Roles* you can rename roles, edit their instructions, set their access
(read only, edit project, full access), add more seats, turn roles off, or add your own.

## Credits

Made by **FadeX**. © 2026 FadeX. All rights reserved.

Fade X Code uses open-source components; see [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
Codex, ChatGPT, Claude, Claude Code, Gemini and Antigravity are trademarks of their owners;
Fade X Code is not affiliated with OpenAI, Anthropic or Google.
