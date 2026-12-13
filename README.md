<p align="center">
  <img src="Artwork/READMEHero.png" alt="A friendly menu-bar robot presenting Codex usage charts" width="760">
</p>

# BotUsage

Codex, Claude Code, Grok Build, and Google Antigravity usage, one click from your Mac's menu bar.

BotUsage shows available quota windows and local token activity by model for each provider, plus Codex's official daily totals. It opens to **Combined** so you can check your providers at a glance. Click a provider’s name for details. BotUsage stays out of the Dock and refreshes while it runs.

**[Download the latest release](https://github.com/corith/bot-usage/releases/latest)** · **[Release notes](https://github.com/corith/bot-usage/releases)** · **[Report an issue](https://github.com/corith/bot-usage/issues)**

**Version 0.6.0 (build 15)** corrects local token counts, keeps allowance readings consistent across views and reduces repeat work during refreshes.

## Requirements

- **macOS 14 Sonoma or later**, on Apple silicon or Intel. One universal download supports both.
- Install and sign in to the providers you want to view: **Codex Desktop or the Codex CLI**, **Claude Code**, **Grok Build**, or **Google Antigravity**. Google plan limits require the signed-in Antigravity CLI (`agy`).

## Install

1. Download the latest universal ZIP from **[Releases](https://github.com/corith/bot-usage/releases/latest)**.
2. Unzip the download and move **BotUsage.app** to **Applications**.
3. Open the app. Click the bot icon in the menu bar to view your usage.

### First launch

macOS may ask you to confirm that you want to open an app downloaded from the internet. Choose **Open** to continue. See [Apple's guidance on opening downloaded apps](https://support.apple.com/102445).

<p align="center">
  <img src="Artwork/BotUsageScreenshot.png" alt="BotUsage showing Codex usage in the Osaka Jade theme" width="380">
</p>

## Updates

Open the **Settings** gear in the panel footer and choose **Check for Updates…**. You can also opt in to automatic update checks in Settings.

Updates use Sparkle and this public repository. **No GitHub account or access token is required.** Sparkle checks the signed update feed and verifies the downloaded update before installing and relaunching BotUsage.

**Settings crashes in 0.2.5 or 0.2.6?** Version 0.2.7 fixes this crash. Quit BotUsage, download the [latest ZIP](https://github.com/corith/bot-usage/releases/latest), and replace **BotUsage.app** in **Applications** manually before reopening it.

**Upgrading from 0.2.4 or earlier?** Download and install the latest version manually once. Earlier builds check the previous private repository; 0.2.5 and later use this public update channel.

## Reading your usage

- **Quota windows** show five-hour limits before weekly limits within each model group. Hover over a meter for the percentage and reset time. Reset countdowns round up. Balances close to empty or full show **<0.1%** or **>99.9%**.
- **Official daily totals** come from your signed-in Codex account, even when it reports no timed limits. A missing day is marked unavailable. A partial week shows the number of reported days.
- **Local raw activity** comes from provider session histories on this Mac. It includes activity by model and the most-used identified model for each provider. Unknown models stay in the total.
- **Combined** keeps each provider’s allowance separate. Click **Resets in** to switch the column to **% left**. Click again to return to countdowns. BotUsage remembers your choice.
- Expand **Agents** for totals from enabled histories. Seven days covers today and the previous six local calendar dates. The last hour uses a common cutoff. New events appear when BotUsage next reads the history.

Raw tokens are input plus output, including cached input. Repeated use of conversation context counts again. **Fresh** tokens exclude cached reads. Local activity can differ from account-wide usage and subscription limits. The footer shows the history scan time. On Combined, it shows the oldest included scan. BotUsage flags incomplete data and excludes scans from a previous day or more than ten minutes ago.

BotUsage uses each installed provider's existing sign-in to request allowance data and reads local session history. Claude and Grok requests do not send a model prompt or start a coding conversation. It contacts GitHub for update checks and downloads.

## Make it yours

- **Starting tab.** Choose a provider under **Settings → Open to** or keep **Default (Combined)**. Switching tabs leaves this preference unchanged.
- **Providers.** Uncheck services you don’t use in Settings. Hidden providers stop refreshing and disappear from tabs, totals and coverage warnings. At least one stays enabled.
- **Menu bar.** Right-click a supported meter and choose **Show in Menu Bar**. A star marks the selected allowance. **Settings → Status Bar %** offers Codex Weekly, Codex 5h when available, Claude Weekly, Claude 5h, Grok Build, Google Weekly and Google 5h. Enable **Use provider icon in menu bar** to replace the robot with the selected provider’s icon.
- **Theme.** Choose a theme from the panel or **Settings → Theme**. **macOS** and **Claude** follow system appearance. **Osaka Jade**, **Codex** and **Ox Blood** stay dark.
- **Open at Login.** Move BotUsage to Applications and enable this setting to start the app when you sign in.

## Keyboard shortcuts

With the panel open, press **⌘1** for Codex, **⌘2** for Claude, **⌘3** for Grok, **⌘4** for Google or **⌘5** for Combined. Hiding a provider disables its shortcut and keeps the other numbers in place. **⌘R** refreshes the current tab, including all enabled providers on Combined.

The panel fits the available screen height while its metrics scroll. Click the centered **cmd Q** footer button or press **Command-Q** while the app is active to quit.

## Refreshing usage

Enabled providers normally refresh about every five minutes, up to two at once. Opening a tab can refresh older data. BotUsage checks local history and plan limits separately. Repeated clicks share work, and failed checks wait longer before trying again.

The menu bar, Combined and individual tabs hide expired Codex, Grok and Google percentages and readings older than ten minutes. Claude can keep a saved observation for the signed-in account with its original age. **≈** marks a last-known reading in the menu bar.

Use the refresh button to check the selected tab or all enabled providers on Combined. If a Codex or Grok check fails, you can retry with **⌘R** 15 seconds after the last attempt. Claude and Google keep their own cooldowns.

If Google reports an incompatible response, BotUsage pauses automatic quota checks for this session. Update the Antigravity CLI (`agy`) or BotUsage, then press **⌘R** on the Google tab after at least a minute.

## Support

[Open an issue](https://github.com/corith/bot-usage/issues) with your BotUsage version, macOS version, and a description of what happened. Please remove account details and other personal information from screenshots or logs.

This repository hosts public downloads, release notes, and support. BotUsage's application source remains private. See [third-party notices](THIRD-PARTY-NOTICES.md) for the components included in the app.
