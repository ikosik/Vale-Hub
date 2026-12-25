<p align="center"><img src="vale.svg" width="100%" alt="Vale Hub — Parties, voice and mini-games"></p>

<p align="center"><strong>Warcraft III Classic · The Frozen Throne 1.26a &nbsp; / &nbsp; Vale Hub 3.06</strong></p>
<p align="center">Invite friends, vote on your next map and talk to your party without leaving the game.</p>

<p align="center"><a href="https://github.com/ikosik/Vale-Hub/releases/latest/download/ValeSetup.exe"><img src="download.svg" width="460" alt="Download Vale Hub for Windows"></a></p>
<p align="center"><a href="https://github.com/ikosik/Vale-Hub/releases/latest/download/ValeSetup.exe"><strong>ValeSetup.exe</strong></a> &nbsp; · &nbsp; <a href="https://github.com/ikosik/Vale-Hub/releases/latest">Release notes &amp; SHA-256</a> &nbsp; · &nbsp; <a href="#quick-start">Quick start</a></p>

> **Requires your own copy of Warcraft III TFT 1.26a (build 6401).** The installer creates a separate game folder and leaves your original installation intact.

## Quick start

1. **Install.** Close Warcraft III, run **ValeSetup.exe** (installer 3.06.1) and choose **Install**. If prompted, select the original `war3.exe`.
2. **Connect.** Ask everyone to install the same version of Vale Hub and join the same trusted [Tailscale network](https://tailscale.com/download/windows).
3. **Play.** Start **Vale Hub 3.06** from the desktop shortcut. Open **Party** from the main menu, invite your friends and pick a map.

## Inside the hub

| Feature | What you can do |
| --- | --- |
| **Friends & parties** | Invite players, check who's ready and choose a host. Vale can recommend a host based on performance and connection quality. |
| **Mini-games** | Search maps, save favorites, build a queue, vote, veto a map or let the group pick at random. |
| **Voice chat** | Use push-to-talk or voice activation and adjust each player's volume. |
| **Teams** | Shuffle teams and keep score across matches. Assign the suggested teams to slots in the game lobby. |
| **Camera & controls** | Zoom with the mouse wheel, change hotkeys and switch between windowed, borderless and fullscreen modes. |
| **Performance** | Track FPS, frame times, ping and packet loss. Reduce visual effects during large battles. |

## What's new in 3.06

**One-file setup.** The installer detects compatible game folders, creates a separate copy and adds a desktop shortcut.

**Five interface languages.** Use the globe in the upper-right corner to switch between English, Russian, Ukrainian, Kazakh and Spanish. Vale remembers your choice. The game and maps keep their original text.

### Fixes included in this build

- **Multi-monitor support.** Borderless mode keeps the cursor inside the game and releases it on Alt+Tab.
- **Menu animation.** The hub moves with the main menu from the first frame. A cached preview speeds up repeat launches.
- **Audio balance.** Menu sounds are quieter by default. Adjust their volume separately under **Controls**.

## Keyboard shortcuts

| Shortcut | Action |
| --- | --- |
| <kbd>Ctrl</kbd> + <kbd>F8</kbd> | Open or close Vale Hub |
| <kbd>F8</kbd> | Hold to talk when push-to-talk is enabled |
| <kbd>Ctrl</kbd> + <kbd>Home</kbd> | Reset camera distance |
| <kbd>Ctrl</kbd> + <kbd>F11</kbd> | Return to windowed mode |

<details>
<summary><b>Requirements, installation folder and removal</b></summary>

- Windows x64, .NET Framework 4.8, Windows Script Host and space for a second game folder.
- Your own legally installed Warcraft III TFT 1.26a, build 6401. Use only where your license permits local modifications.
- Install Tailscale separately for private network play. Use trusted devices. Avoid competitive matchmaking and anti-cheat services.
- The mod uses a separate copy in `%LOCALAPPDATA%\ValeHubMini`. Saves and replays are not imported. Back up your progress from this copy before removing the folder and shortcut.
- FPSUnlocker and the legacy graphics pack are excluded. The detached signature is separate from Windows publisher verification.

</details>

---

**Binary distribution only.** GitHub’s source archives contain this page, artwork and notices. No game files or application source code are included. [Usage terms](LICENSE.txt) · [Third-party notices](NOTICES.md) · [Verification key](release-public.xml)

Unofficial community mod. Not affiliated with or endorsed by Blizzard Entertainment or Tailscale.