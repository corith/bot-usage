<p align="center">
  <img src="Artwork/READMEHero.png" alt="A friendly menu-bar robot presenting Codex usage charts" width="760">
</p>

# BotUsage

Codex, Claude Code, Grok Build, and Google Antigravity usage, one click from your Mac's menu bar.

BotUsage shows available quota windows and local token activity by model for each provider, plus Codex's official daily totals. It opens to **Combined** so you can check your providers at a glance. Click a provider’s name for details. BotUsage stays out of the Dock and refreshes while it runs.

**[Download the latest release](https://github.com/corith/bot-usage/releases/latest)** · **[Release notes](https://github.com/corith/bot-usage/releases)** · **[Report an issue](https://github.com/corith/bot-usage/issues)**

**Version 0.5.0 (build 14)** lets you hide unused providers, pin an allowance to the menu bar, and navigate the redesigned dashboard with keyboard shortcuts.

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

- **Quota windows** show five-hour limits before weekly limits within each model group. Hover over a meter for exact percentages and reset times, including Claude model limits that share a weekly reset.
- **Official daily totals** come from your signed-in Codex account, when available.
- **Local raw activity** comes from provider session history on this Mac. It shows recent activity, model breakdowns, and each provider's most-used identified model, so it can differ from account-wide totals. Unattributed activity remains in the totals.
- **Combined** keeps each provider’s allowances separate. Click **Resets in** to switch the column to **% left**, or click again to return to countdowns. BotUsage remembers your choice.
- Expand **Agents** for estimated token totals across enabled providers over the last seven calendar days and the last hour. BotUsage flags missing or incomplete histories.

Raw tokens are input plus output, including cached input. Repeated use of conversation context counts again. **Fresh** tokens exclude cached input. Local token counts are diagnostic activity totals, not a bill or a measure of remaining subscription allowance. Missing or unreadable history can produce incomplete totals; BotUsage displays a warning when it detects this.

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

Enabled providers normally refresh every five minutes. When Claude is enabled, opening the panel attempts a refresh, with a one-minute cooldown after success and longer delays after failures. Claude keeps account-matched readings with their original age and picks up newer readings from other Claude sessions. Codex and Grok retain prior limits after temporary failures and hide stale percentages in the menu bar.

Use the refresh button to check the selected tab or all enabled providers from Combined. If allowance data is unavailable, update and sign in to the relevant provider, then refresh. You can remove the old Claude status-line connection in Settings if you used an earlier preview.

## Support

[Open an issue](https://github.com/corith/bot-usage/issues) with your BotUsage version, macOS version, and a description of what happened. Please remove account details and other personal information from screenshots or logs.

This repository hosts public downloads, release notes, and support. BotUsage's application source remains private. See [third-party notices](THIRD-PARTY-NOTICES.md) for the components included in the app.
