<p align="center">
  <img src="assets/logo.png" width="96" alt="">
</p>

<h1 align="center">Rodex</h1>

<p align="center">The AI copilot for Roblox Studio. Describe what you want, and it scripts, builds, models in Blender, makes shop icons and effects, and playtests in your place.</p>

<p align="center">
  <a href="https://rodexai.dev/download"><img src="https://img.shields.io/badge/Download_Rodex-Windows%20%C2%B7%20macOS%20%C2%B7%20Linux-0165fd?style=for-the-badge" alt="Download Rodex"></a>
</p>

<p align="center">
  <img src="https://img.shields.io/github/v/release/imqlx/rodex-releases?label=latest&style=flat-square&color=555" alt="Latest version">
  <img src="https://img.shields.io/badge/platforms-Windows%20%7C%20macOS%20%7C%20Linux-555?style=flat-square" alt="Windows, macOS, Linux">
  <a href="https://rodexai.dev"><img src="https://img.shields.io/badge/website-rodexai.dev-555?style=flat-square" alt="rodexai.dev"></a>
</p>

---

## Download

| Platform | Download |
|---|---|
| Windows 10 / 11 (64-bit) | [Rodex-Setup.exe](https://github.com/imqlx/rodex-releases/releases/download/setup/Rodex-Setup.exe) · Installer (.exe) · 163 MB |
| macOS 12+ · Apple Silicon (M1 and newer) | [Rodex-mac-arm64.dmg](https://github.com/imqlx/rodex-releases/releases/download/setup/Rodex-mac-arm64.dmg) · Disk image (.dmg) · 177 MB |
| macOS 12+ · Intel | [Rodex-mac-x64.dmg](https://github.com/imqlx/rodex-releases/releases/download/setup/Rodex-mac-x64.dmg) · Disk image (.dmg) · 183 MB |
| Linux x64 | [Rodex-linux-x86_64.AppImage](https://github.com/imqlx/rodex-releases/releases/download/setup/Rodex-linux-x86_64.AppImage) · AppImage (any distro) · 184 MB |
| Linux x64 | [Rodex-linux-amd64.deb](https://github.com/imqlx/rodex-releases/releases/download/setup/Rodex-linux-amd64.deb) · Debian / Ubuntu (.deb) · 156 MB |

These links always give the newest version. By downloading you agree to the [Terms](https://rodexai.dev/terms) and [Privacy Policy](https://rodexai.dev/privacy).

## Install

### Windows
1. Run **Rodex-Setup.exe**. Windows may say *"Windows protected your PC"*, because the installer isn't code-signed yet. Click **More info**, then **Run anyway**.
2. Rodex installs and opens by itself.

### macOS
**Quickest:** open Terminal and paste

```bash
curl -fsSL https://rodexai.dev/install-mac.sh | bash
```

It picks the build for your Mac, checks it against the release's checksum and puts Rodex in Applications, with no security prompt.

**Or with the .dmg:**
1. Open the **.dmg** for your Mac (Apple Silicon for M1 and newer, Intel for older Macs) and drag **Rodex** into **Applications**.
2. Open Rodex from Applications. The first time, macOS says it can't check Rodex for malware, because it isn't notarized yet: click **Done**, open **System Settings → Privacy & Security**, scroll down and click **Open Anyway** next to Rodex.

When Rodex asks to see Studio's window (for playtest screenshots), allow it under **Screen Recording**.

### Linux
Roblox Studio has no Linux version; Rodex works with Studio running through [Vinegar](https://vinegarhq.org).
- **AppImage:** make it executable (`chmod +x Rodex-linux-x86_64.AppImage`) and run it.
- **Debian / Ubuntu:** `sudo apt install ./Rodex-linux-amd64.deb` (best on Ubuntu 24.04 and newer, whose AppArmor rules stop AppImages' sandbox).

Then the setup guide installs the Studio plugin and connects your AI (Claude Code, Codex, Cursor or a local model). You start with 300 free credits a month.

## Updates

You never download Rodex again. When there's a new version, Rodex shows **Update ready**. Click **Restart now** and you're on it; your chats and settings stay. To check by hand: **Help → Check for updates**.

Every update is signed. Rodex refuses anything that isn't signed with its key or doesn't match the published checksum.

## What you need

- Windows 10 or 11, macOS 12 or newer, or a 64-bit Linux desktop
- Roblox Studio (on Linux through Vinegar)
- A Claude, ChatGPT or Cursor plan, or a free local model with Ollama (Rodex walks you through it)

## Plans

Free to start with 300 credits a month. Monthly plans (Starter, Pro, Max) are on [rodexai.dev](https://rodexai.dev/#pricing).

## Help

- In the app: **Help → Report a problem** saves a report with your personal details taken out, for you to send.
- Email: contact@rodexai.dev
- Website and FAQ: [rodexai.dev](https://rodexai.dev)

## Which file do I download?

Only the one for your computer, from the table above. The other files on the [Releases](https://github.com/imqlx/rodex-releases/releases) page (`.update`, `latest.json`, `.lock.json`) are what Rodex downloads by itself when it updates.

## What's new (current version: 1.0.36)

**1.0.36** · Dec 2, 2026
- Weave works inside the code editor: see teammates' cursors, works with Team Create
- Item and pass icons are made as AI art, with your game's models as reference
- Add links to asset sites (sounds, textures) next to your asset folders
- Updates no longer restart Rodex while its window is open
- Rodex no longer opens by itself when Claude starts
- Fixes for chats that got stuck
- /replicate cleans up its files when it's done
- Better image generation
- Advisor: a second, stronger AI checks your chat's approach (/advisor)
- /compact and /clear keep long chats small
- Smarter Auto mode picks the right model for each job
- Helpers can run on another AI or model, and start helpers of their own
- Your Anthropic API key can take over when your Claude plan hits its limit
- See how fast you're using your AI plan this week, and when it runs out
- Rodex learns your taste in UI, animation and effects
- Save scripts to your own library and reuse them
- Export and import your Rodex setup
- Better VFX and PBR textures
- Game thumbnails are back: Rodex stages the shot in Studio, then ChatGPT finishes it

**1.0.35** · Nov 29, 2026
- Boss mode: give Rodex a doc or a list with /boss and it plans the update, runs teams of chats and keeps them working until it's done
- Google Docs, Sheets and Slides links in a message are read automatically
- Auto mode can now pick Grok and Gemini
- Clear steps when Roblox refuses a mesh upload because a Studio beta setting is off
- Rodex makes GIFs of what it builds (effects, animations, UI) and reviews them frame by frame
- Ask Rodex right from the Studio panel
- Policy check (/policy) looks for things Roblox's rules don't allow
- A/B tests and live configs for your game (/experiment)
- Playtest replays: scrub back to the moment a test failed
- Schedules (/schedule) run jobs on their own, like a nightly check
- Snapshot debugger in the Editor: breakpoints (F9) show values without freezing the game
- Chats on the same place take turns playtesting instead of waiting on each other
- Boss mode: better team reports and quicker testing
- Studio no longer says Rodex is not responding on big places
- Up to 12 helpers at once
- Game thumbnail making is paused while it gets better
- Tidier chat steps

**1.0.34** · Nov 22, 2026
- Editor: a full code editor tab with Explorer, Properties, Output, AI autocomplete and Rodex beside your code
- Place checkpoints: go back to how your place was before any reply (Edit → Place checkpoints or /checkpoints)
- /map builds whole maps in Blender for your game
- Add your own notes, pictures and folders to a knowledge vault and Rodex sorts them
- Only look at one knowledge vault when you want
- Write your own skills in Settings, checked and kept safe
- FigCraft support for UI designs
- Drag files anywhere onto Rodex to attach them
- Fixes for queued messages, /replicate and skills

**1.0.33** · Nov 18, 2026
- Skills: 80+ playbooks Rodex now picks on its own, with reference pictures
- Knowledge vault galaxy browser and Open in Obsidian
- Your own skill packs from a folder, zip or GitHub link
- Help improve Rodex (asked once per game, nothing of your game leaves your PC)
- Knowledge vault downloads on its own, so updates are much smaller
- Rodex brings its own Python when a skill needs one
- Buddy fixes: saved position, speech bubble no longer floats alone
- Fixed overlapping text in questions

**1.0.32** · Nov 15, 2026
- Custom themes: type /themes to pick an animated or pixel scene, or describe one and your own AI draws it
- Buddies: type /buddy for a pixel companion on the message box that tells you what Rodex is doing and cheers you on
- Feedback reaches Discord again
- Reply length: Settings → Agent lets you pick Short, Normal or Detailed replies
- the work and testing stay the same
- Reply length: Settings → Agent → Reply length for shorter or more detailed answers

**1.0.31** · Nov 11, 2026
- Asset folders: link folders of icons, vectors, models, sounds and fonts from your PC and pick them in chat with {{
- Settings → Storage shows what Rodex keeps on your PC and clears old screenshots and caches (screenshots older than 30 days go by themselves)
- Models from Blender are checked for flickering faces (z-fighting) before they're imported
- Update Countdown: the hourglass and label share one outline, shadow and glow

[All versions](https://github.com/imqlx/rodex-releases/releases)
