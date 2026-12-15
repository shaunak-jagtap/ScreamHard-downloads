<div align="center">

<a href="https://crddnzdffuchthohwbpc.supabase.co/functions/v1/screamhard-download?from=readme"><img src="assets/hero.svg" width="100%" alt="Scream Hard: a meeting alert that escalates from five minutes out, to one minute, to start time"></a>

<br>

<a href="https://crddnzdffuchthohwbpc.supabase.co/functions/v1/screamhard-download?from=readme"><img src="assets/download.svg" width="360" alt="Download Scream Hard for Mac"></a>

**Free for life if you download it by 25 December.** After that it's $19.

<sub>Version 1.0.0 · macOS 14 Sonoma or later · Apple silicon and Intel · no account · no telemetry</sub>

<sub><a href="https://claude.ai/artifact/KXmPjXzRk462LFfEhhLZ5m">Visit the website</a></sub>

</div>

<br>

<div align="center">

<a href="https://github.com/shaunak-jagtap/ScreamHard-downloads/blob/main/docs/reel.mp4"><img src="assets/reel.svg" width="300" alt="Play the 56-second Scream Hard reel: one morning at the desk"></a>

<sub>One morning at the desk, a minute long. Tap to play.</sub>

</div>

<br>

## You were going to get organised. Starting Monday.

You have a calendar. You have reminders. You have 412 unread notifications, and you missed the standup anyway.

Scream Hard doesn't ask you to become a better person. It lives in your menu bar, stays quiet while things are fine, and gets louder the longer you ignore it. Meetings, battery, Slack, builds and your own wandering attention, all from one small icon.

<br>

<img src="assets/battery.svg" width="100%" alt="Battery alerts escalate from 15 percent to a 1 percent lockdown and clear when you plug in">

Nothing above 15%. A calm warning you can snooze at 15%. A louder one at 10%. At 5%, a looping siren with no snooze. At 1%, the whole screen. Plug in and everything clears at once.

<br>

<img src="assets/focus.svg" width="100%" alt="Focus Sprint roasts escalate through four levels, then a Receipt of Shame prints">

Start a Focus Sprint and pick who keeps you honest: a fiery chef, a disappointed parent, a corporate consultant or a desktop gremlin. Wander off to YouTube and the roasts escalate through four levels. When the sprint ends, you get a receipt with your score and a verdict you'll want to screenshot.

<br>

<img src="assets/terminal.svg" width="100%" alt="A failed deploy command raises an alert, with the token in the command redacted">

```sh
scream -- swift test        # go make coffee, Scream Hard calls you back
```

Wrap any long command and walk away. Pass or fail, you hear about it the moment it finishes, and coding agents can ping you when they need approval. Tokens, passwords and API keys in the command are replaced with `[REDACTED]` before they ever reach an alert.

<br>

<img src="assets/themes.svg" width="100%" alt="Eight themes, from Afterglow to Zen Paper">

<br>

## Everything it watches

| | |
|---|---|
| **Meetings** | A prep card at T−5 that hides itself, a countdown at T−1, a prompt you can't miss at T−0. One-click Join for Zoom, Meet, Teams, Webex, FaceTime, Whereby and Slack. |
| **Battery** | Four stages from a gentle nudge to a full-screen lockdown, cleared the instant you plug in. |
| **Slack** | Mentions, DMs, VIPs and urgent keywords, matched as whole words. Everything else stays quiet. |
| **Terminal** | Finished builds, failed deploys and coding agents waiting on you, with secrets redacted. |
| **Focus** | Sprints with four roasters, four escalation levels and a Receipt of Shame at the end. |
| **Calls** | Offline and headset warnings before a meeting starts. |
| **Audio Doctor** | Fixes stuck low sample rates and checks left and right channels. |
| **Disk** | Clears only allowlisted caches: Xcode DerivedData, package caches, Trash and logs. |

Silence or snooze anything with <kbd>⌥</kbd> <kbd>⌘</kbd> <kbd>S</kbd>, from any app.

<br>

## Private by design

- **No telemetry.** Nothing about you leaves your Mac. The download link only counts downloads, by time, and keeps nothing about who downloaded.
- **Read-only calendar.** It looks 48 hours ahead and never changes an event. Titles, notes, attendees and links are never written to disk.
- **Your Slack tokens stay in the macOS Keychain**, and Slack is optional.
- **No Accessibility permission.** The global hotkey uses a public system API instead.
- **Alerts never steal your keyboard.** Panels don't take focus, so you keep typing.

<br>

<img src="assets/architecture.svg" width="100%" alt="Signals from the calendar, power, Slack, the active app and terminal hooks flow into a pure Swift core that drives native panels, the menu bar, chimes and a hotkey">

Every rule about what to show and when lives in a pure, Foundation-only Swift core that runs the same way in tests as on your Mac, so the alert you get at 9:59 is the one the tests already saw.

<br>

## Install

1. [Download ScreamHard.dmg](https://crddnzdffuchthohwbpc.supabase.co/functions/v1/screamhard-download?from=readme) and drag **Scream Hard** into **Applications**.
2. Open it. It's signed with a Developer ID and notarized by Apple, so it opens like any other Mac app.
3. Look for the new icon in your menu bar. A 60-second demo plays every kind of alert before you connect anything.

Want to check the download first? Run `shasum -a 256 ~/Downloads/ScreamHard.dmg` in Terminal. The result should match [ScreamHard.dmg.sha256](ScreamHard.dmg.sha256).

<br>

## Set up

The welcome flow takes about two minutes. Everything after step 2 is optional, and all of it lives in **Settings** (the gear in the menu bar, or <kbd>⌘</kbd> <kbd>,</kbd>).

1. **Calendar:** press **Connect calendars**, choose **Allow Full Access** when macOS asks, then pick the calendars that count. Battery, Focus and Health alerts need no permission at all.
2. **Extra guards:** leave the battery siren and call checks on, or switch them off, then press **Finish & activate Scream Hard**.
3. **Terminal and coding agents:** in **Settings › Terminal**, turn on the local `screamhard://` hook. Press **Copy** next to the snippet you want and paste it where it says: `~/.zshrc` for zsh, `~/.claude/settings.json` for Claude Code, `~/.cursor/hooks.json` for Cursor. Open a new terminal tab, then run any command as `scream <your command>`.
4. **Slack:** in **Settings › Slack**, paste your Slack app's token (`xapp-…`) and press **Connect Slack**. The steps for making that Slack app are right there on the screen. Tokens stay in your macOS Keychain.
5. **Focus Sprints:** in **Settings › Focus**, press **Start 25m Sprint**. Drift off and the roasts begin, and finishing gets you the receipt.
6. **Launch at login:** turn it on in **Settings › Privacy**. It's off by default.

<br>

## Uninstall

1. Quit it from the menu bar with **Quit** (<kbd>⌘</kbd> <kbd>Q</kbd>).
2. Drag **Scream Hard** from **Applications** to the Trash.
3. If you pasted a terminal snippet, delete it from `~/.zshrc`, `~/.claude/settings.json` or `~/.cursor/hooks.json`.

<br>

## Coming soon

**iPhone · Android · Windows.** They're being built now and aren't available yet. The Mac comes first.

<br>

<details>
<summary><b>Does it work when my Mac is asleep or the app is closed?</b></summary>
<br>
No. Like any Mac app, it can only alert you while it's running and the Mac is awake and unlocked. When you wake or unlock, it catches up and shows only what still matters.
</details>

<details>
<summary><b>Will alerts show up when I share my screen?</b></summary>
<br>
They can, because they're normal windows. Meeting titles are hidden by default, and Presentation pause in the menu bar silences everything while you present.
</details>

<details>
<summary><b>Will it get past Focus mode or mute?</b></summary>
<br>
No. It uses normal system sound, which is off by default, and it respects macOS Focus and mute.
</details>

<details>
<summary><b>Do I have to connect Slack?</b></summary>
<br>
No, Slack is optional. If you connect it, your tokens stay in the macOS Keychain and the connection goes straight from your Mac to Slack.
</details>

<details>
<summary><b>Is it really free?</b></summary>
<br>
Yes, until Christmas. Download it by 25 December and it's yours for life, with every feature. After that it costs $19.
</details>

<br>

<div align="center">

<sub>Every animation on this page is hand-written SVG. No GIFs, no video, no JavaScript.<br>Curious how? <a href="https://www.linkedin.com/in/shaunak-jagtap-ios">Ask me on LinkedIn</a>.</sub>

<br><br>

<sub>Made by <a href="https://github.com/shaunak-jagtap">Shaunak Jagtap</a> · <a href="https://www.linkedin.com/in/shaunak-jagtap-ios">Connect on LinkedIn</a> · © 2026 · All rights reserved</sub>

</div>
