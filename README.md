<picture>
  <source media="(min-width: 640px) and (prefers-color-scheme: dark)" srcset=".github/readme/banner-dark.svg">
  <source media="(min-width: 640px) and (prefers-color-scheme: light)" srcset=".github/readme/banner-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset=".github/readme/banner-dark-phone.svg">
  <source media="(prefers-color-scheme: light)" srcset=".github/readme/banner-light-phone.svg">
  <img alt="PC-Automation: Hands for your AI. One Python file that lets an AI agent, or you, control a Mac from the terminal." src=".github/readme/banner-light.svg" width="100%">
</picture>

<img alt="macOS only" src=".github/readme/pill-macos-only.svg" height="26"> <img alt="Python 3.9+" src=".github/readme/pill-python-3-9.svg" height="26"> <img alt="Nothing to install" src=".github/readme/pill-nothing-to-install.svg" height="26"> <img alt="20 commands" src=".github/readme/pill-20-commands.svg" height="26">

## Start

```bash
git clone --depth 1 https://github.com/AnubhavChaturvedi-GitHub/PC-Automation.git
cd PC-Automation
python3 scripts/pc.py doctor
```

`doctor` changes nothing. It tells you what works on your Mac and which permission is missing.

<picture>
  <source media="(min-width: 640px)" srcset=".github/readme/demo.svg">
  <img alt="Terminal: $ python3 scripts/pc.py battery / percent: 90 / state: charging / $ python3 scripts/pc.py app front / frontmost: Claude / $ python3 scripts/pc.py keys cmd+shift+t --dry-run / dry_run: True / applescript: tell application &quot;System Events&quot; to keystroke &quot;t&quot; using {command down, shift down} / $ python3 scripts/pc.py volume set 150 / error: volume must be 0-100" src=".github/readme/demo-phone.svg" width="100%">
</picture>

<sub>Real answers from a Mac on 26 December 2026, shortened.</sub>

## See it before it happens

Add `--dry-run` to any command that presses keys. The tool prints the exact AppleScript and presses nothing. So an agent can show you its hand first, and act after your yes.

## How it works

<picture>
  <source media="(min-width: 640px) and (prefers-color-scheme: dark)" srcset=".github/readme/how-dark.svg">
  <source media="(min-width: 640px) and (prefers-color-scheme: light)" srcset=".github/readme/how-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset=".github/readme/how-dark-phone.svg">
  <source media="(prefers-color-scheme: light)" srcset=".github/readme/how-light-phone.svg">
  <img alt="How it works: 1. You ask: In words, to your agent. Or you type the command yourself. 2. One command: The agent picks one of 20 commands and runs it once. 3. The Mac acts: It calls what macOS already has: osascript, open, say, pmset. 4. A clear answer: Plain lines or JSON, and exit code 0, 1 or 2." src=".github/readme/how-light.svg" width="100%">
</picture>

## What it can do

| Group | Commands |
|:--|:--|
| Look | `battery` · `ip` · `apps` · `doctor` |
| Sound and screen | `volume` · `brightness` · `say` · `screenshot` |
| Apps | `app open` · `app quit` · `app activate` · `app front` |
| Browser | `web NAME` · `browser new-tab` and 19 more |
| YouTube | `youtube play` · `yt captions` and 21 more |
| Media | `media play-pause` · `media next` |
| Keyboard | `keys cmd+shift+t` · `type "hello"` · `clipboard` |
| Tests | `mic-test` · `speaker-test` |

Every command with every option is in [SKILL.md](SKILL.md).

## Use it with Claude Code

```bash
git clone --depth 1 https://github.com/AnubhavChaturvedi-GitHub/PC-Automation.git ~/.claude/skills/pc-control
```

Then type `/pc-control`, or just ask for what you want. Any agent that can run a terminal command can use it.

## Good to know

- **It is powerful.** It can type, read the clipboard and take a screenshot. Give it only to an agent you watch.
- **Keys need a permission.** System Settings > Privacy & Security > Accessibility. Screenshots need Screen Recording, the mic test needs Microphone.
- **Keys go to the app in front.** Browser shortcuts follow Chrome.
- **Brightness goes up and down only.** On the Mac I tested (macOS 27.3) an exact value can no longer be read or set.
- `mic-test` needs `ffmpeg` (`brew install ffmpeg`). Everything else is plain Python.
- `--depth 1` keeps the download small. The old history is large.

There is no licence file yet. If you want to use the code in your own work, please ask in an issue.

---

<sub>The disc on top is a row of still drawings and one line of CSS. <a href="https://github.com/AnubhavChaturvedi-GitHub">See how it moves</a>. Made by Anubhav Chaturvedi in Bengaluru, India · <a href="https://www.youtube.com/@NetHyTech">YouTube</a> · <a href="https://www.linkedin.com/in/anubhav-chaturvedi-/">LinkedIn</a></sub>
