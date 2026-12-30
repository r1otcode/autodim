# Autodim

A tiny macOS menu bar app that turns off the displays you are not using and wakes them the moment you need them.

<img src="docs/icon.png" width="320" alt="Autodim menu bar icons: active and paused">

I work on a big external monitor with a MacBook next to it. Most of the day the MacBook's screen shows nothing but the wallpaper or an inbox, yet macOS can only put *all* displays to sleep at once. Autodim gives every display its own idle timer.

## What it does

- **Dims a display after a period of inactivity on that display** (1–30 min, default 3). Working on another screen doesn't count.
- **Wakes it instantly** when the cursor enters it, or when you type in a window that sits on it.
- **Optionally wakes it when new mail arrives** in Apple Mail (if a Mail window is on that display), then dims it again after the timeout.
- **Pause** for 15 min – 2 h or until resumed, and **Dim now**.
- **Choose which displays are managed.** By default only the built-in display is.
- Windows stay where they are and the display arrangement doesn't change — nothing is disconnected, so the other screens never flicker.
- English and Polish interface (follows the system language).

### How a display is "turned off"

| Display | Method |
| --- | --- |
| Built-in (and others with software-controllable backlight) | Brightness is faded to 0, which switches the backlight off. Your previous brightness is restored on wake. |
| Everything else (external monitors, Sidecar) | A black window covers the screen. On an OLED panel black pixels are off, so this also protects against burn-in. |

Safety nets: nothing is ever dimmed when only one display is active, brightness is restored when the app quits or you log out, raising the brightness with the keyboard counts as a wake-up, and the display under the cursor is left alone while an app is preventing display sleep (video playback, calls).

## Install

Requires macOS 13 or later and the Xcode Command Line Tools (`xcode-select --install`).

```bash
git clone --depth=1 https://github.com/r1otcode/autodim.git
cd autodim
./build.sh && open ~/Applications/Autodim.app
cd ../
rm -rf ./autodim
```

`build.sh` compiles the single Swift file, assembles `Autodim.app` in `~/Applications` (pass another directory as the first argument if you prefer) and ad-hoc signs it. There is no prebuilt download on purpose: an un-notarized app downloaded from the internet would be blocked by Gatekeeper, while one you build yourself just runs.

Then open the menu bar icon and tick **Launch at login** if you want it to start automatically. This writes a LaunchAgent to `~/Library/LaunchAgents/com.patrykborysiuk.autodim.plist`, which takes effect from the next login.

## Permissions

None for the core functionality.

**Wake on new mail** is off by default. When you enable it, macOS asks once whether Autodim may control Mail — it only ever asks Mail for `unread count of inbox`, every 10 seconds, and only while a display is dimmed. You can revoke this in System Settings → Privacy & Security → Automation.

## Good to know

- Backlight control uses the private `DisplayServices` framework (the same calls the brightness keys end up in). It may break in a future macOS release; if it becomes unavailable, Autodim falls back to the black overlay.
- Developed and tested on an Apple Silicon MacBook Pro with macOS 27 and an external OLED monitor. Other setups should work but haven't been tried.
- Only Apple Mail is supported for the new-mail wake-up. Reading the Dock badge of arbitrary mail clients is no longer possible without extra permissions.
- Settings live in `defaults read com.patrykborysiuk.autodim`, the log in `~/Library/Logs/autodim.log` (also reachable from the menu).

## Uninstall

Quit Autodim from its menu, then:

```bash
rm -rf ~/Applications/Autodim.app ~/Library/LaunchAgents/com.patrykborysiuk.autodim.plist ~/Library/Logs/autodim.log
defaults delete com.patrykborysiuk.autodim
```

## License

[MIT](LICENSE)
