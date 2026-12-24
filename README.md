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
| Windows 10 / 11 (64-bit) | [Rodex-Setup.exe](https://github.com/imqlx/rodex-releases/releases/download/setup/Rodex-Setup.exe) · Installer (.exe) · 166 MB |
| macOS 12+ · Apple Silicon (M1 and newer) | [Rodex-mac-arm64.dmg](https://github.com/imqlx/rodex-releases/releases/download/setup/Rodex-mac-arm64.dmg) · Disk image (.dmg) · 182 MB |
| macOS 12+ · Intel | [Rodex-mac-x64.dmg](https://github.com/imqlx/rodex-releases/releases/download/setup/Rodex-mac-x64.dmg) · Disk image (.dmg) · 187 MB |
| Linux x64 | [Rodex-linux-x86_64.AppImage](https://github.com/imqlx/rodex-releases/releases/download/setup/Rodex-linux-x86_64.AppImage) · AppImage (any distro) · 188 MB |
| Linux x64 | [Rodex-linux-amd64.deb](https://github.com/imqlx/rodex-releases/releases/download/setup/Rodex-linux-amd64.deb) · Debian / Ubuntu (.deb) · 159 MB |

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

## What's new (current version: 1.0.41)

**1.0.41** · Dec 24, 2026
- A new look: one sidebar, a simpler message box and calmer pages
- New model menu with every AI's icon, search and an effort slider
- Claude Opus 5.6 and Sonnet 5.6 are in, and new Claude models show up even when your Claude login has expired
- Prompt library, Schedules and Checkpoints are full pages now
- Finished steps fold away under "Worked for", so replies are easier to read
- Drag the sidebar's edge to make it wider, and pick which pages it shows
- Rodex asks before it opens files outside your projects instead of failing, and Settings has a File access choice
- Fixed Roblox uploads after Studio's December update: Rodex names the Studio setting to turn on
- Upload your own sounds (mp3, ogg, wav, flac)
- Every kind of PNG can be uploaded
- All links in chats open now, file links too
- Messages you steer in reach the reply even while it is only writing or thinking
- Pictures shown in a reply stay in the chat
- A ChatGPT usage limit now says which plan you are signed in to, with a Switch account button
- Fixed screenshots failing with "datamodel_type is required"
- The Studio panel matches the new look
- This update downloads the full installer once, later ones are small again

**1.0.40** · Dec 15, 2026
- Fixed Claude chats failing with "Invalid API key" after signing in
- Rodex skips an API key Claude refuses and uses your Claude login instead
- /newplayer no longer gets stuck walking into walls and follows arrows and tutorial text
- /newplayer only blames your code when it finds the broken line
- ChatGPT: Astra is now the strongest pick and Sol the everyday one, also in Auto mode and for images
- Fixed the mention and slash command popup sliding in from the side
- Fixed /compact: it works in every chat, keeps what you asked for and shows its summary
- New /autocompact: type /autocompact 40 and Rodex compacts your chats by itself at 40% context
- New /trailers: Rodex makes a trailer video for your game
- Rodex reads GIFs and other animated pictures frame by frame
- Add your own skill packs, from Settings or by asking in a chat
- Queued prompts and half-typed messages come back after a crash, restart or update
- Required updates can wait until your chat is finished
- Replies are no longer cut off while the AI is still thinking
- Playtests that can't connect stop by themselves and say why
- Right-click a day in the chat list to delete its chats
- ChatGPT: the new GPT-6.3 Astra and GPT-6.2 Sol are the picks in Auto mode, for images and in Thumbnail Studio

**1.0.39** · Dec 8, 2026
- Rodex fetches a missing renderer file by itself
- starts when its Studio port is busy
- Boss mode gets a full board with teams, a timeline and limits
- Cutscene Lab and Security tools
- a prompt library with /prompts
- change your keyboard shortcuts in Settings
- run several slash commands side by side
- your own slash commands
- translate your game with /localize
- anti-exploit kit with /antiexploit
- a new player playtester with /newplayer
- place optimizer with /optimizebuild
- experience subscriptions in Passes, Products & Badges
- helpers can start helpers, and Rodex can make agents for you
- faster startup and a reworked model menu
- uses less of your AI plan
- Studio keeps answering during long scripts and says why it timed out
- shared projects keep syncing when they get full
- Update Countdown keeps going with your PC off
- an easy switch to Weave from Rojo or Argon
- fewer antivirus false alarms
- local models and Grok are off for now

**1.0.38** · Dec 5, 2026
- Lighter Studio plugin and Blender tools
- Security improvements

**1.0.37** · Dec 5, 2026
- Smaller, faster app files
- Studio stays connected more reliably
- Phone fixes
- Add your own MCP servers in Settings
- Gemini runs on Google's Antigravity CLI when installed
- New AI models show up by themselves for Gemini and Cursor
- Security fixes and updated packages
- Updates are checked for Rodex's signature before they install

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

[All versions](https://github.com/imqlx/rodex-releases/releases)
