<img align="center" src="https://fluentsearch.net/favicon.ico" alt="Fluent Search logo" width="36" height="36"> Fluent Search
======

A fast, keyboard-first search and productivity launcher for Windows 10 and Windows 11.

[![Latest Stable](https://img.shields.io/github/v/release/adirh3/Fluent-Search?label=Stable)](https://github.com/adirh3/Fluent-Search/releases/latest) [![Nightly Pre-releases](https://img.shields.io/badge/Nightly-Pre--releases-blue)](https://github.com/adirh3/Fluent-Search/releases?q=prerelease%3Atrue) [![Stars](https://img.shields.io/github/stars/adirh3/Fluent-Search)](https://github.com/adirh3/Fluent-Search) [![Issues](https://img.shields.io/github/issues/adirh3/Fluent-Search)](https://github.com/adirh3/Fluent-Search/issues) [![Discord](https://img.shields.io/badge/Discord-Join%20chat-5865F2?logo=discord&logoColor=white)](https://discord.gg/W2EuWvD6GD)<br>
[![C#](https://img.shields.io/badge/C%23-239120?style=for-the-badge&logo=c-sharp&logoColor=white)](https://learn.microsoft.com/en-us/dotnet/csharp/) [![.NET 11](https://img.shields.io/badge/.NET%2011-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)](https://dotnet.microsoft.com/en-us/download/dotnet/11.0) [![Avalonia UI](https://img.shields.io/badge/Avalonia%20UI-8B44AC?style=for-the-badge)](https://avaloniaui.net/) [![Windows 10/11](https://img.shields.io/badge/Windows%2010%2F11-0078D6?style=for-the-badge&logo=windows&logoColor=white)](https://www.microsoft.com/windows) [![YouTube](https://img.shields.io/badge/YouTube-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://www.youtube.com/channel/UCWzWaquwBR2cK4A4dSJ1j3Q)

![Fluent Search 1.5](fluent_search_img.png)

## :book: About

Fluent Search brings your apps, files, open windows, browser tabs, settings, commands, and workflows into one fast interface.

This is the official public repository for **releases, documentation, plugins, bug reports, and feature requests**.

### Highlights in Fluent Search 1.5

- **Home & Lenses** — Browse pinned apps, files, open tabs, and custom lenses right when you open Fluent Search, without typing.
- **Quick Menu** — Compact popup that switches between Home and contextual actions for your active app or selection.
- **Unified PC & Browser Search** — Search apps, files, open windows, browser tabs (no browser extension required), history, bookmarks, Windows settings, commands, calculator expressions, and Microsoft To Do.
- **Fast Native File Indexer & Search Tags** — Lightweight indexing across local drives and network folders, with composable Search Tags for file type, size, date, paths, and browser history.
- **On-Device AI Search & Summaries** — Semantic search and quick file or web page summaries running locally on your PC.
- **Screen Search** — Navigate and click UI elements across your screen using keyboard-only hints.
- **Tasks & Plugins** — Automate workflows in the redesigned Tasks editor (templates, F5 test runs, C#, PowerShell, and built-in Python) or extend Fluent Search with C# plugins.
- **App Launch Hotkeys & Localization** — Assign hotkeys to launch or focus apps, with complete translations across 13 languages while keeping English names searchable.

| | Useful Links | |
|---|---|---|
| [Official Website](https://fluentsearch.net/) | [Documentation](https://fluentsearch.net/docs/Getting%20started) | [Microsoft Store](https://apps.microsoft.com/detail/9nk1hlwhnp8s) |
| [Discord Community](https://discord.gg/W2EuWvD6GD) | [C# Plugins Guide](docs/Plugins/Authoring%20C%23%20plugins.md) | [Themes Guide](docs/Customization/Contributing%20themes.md) |
| [Blog](https://fluentsearch.net/blog) | [X / Twitter](https://x.com/FluentSearch) | [Support Email](mailto:support@fluentsearch.net) |

#### Built With

- [.NET 11](https://dotnet.microsoft.com/en-us/download/dotnet/11.0)
- [Avalonia UI](https://avaloniaui.net/)

## :gem: Downloads

Stable links below always point to the **latest Stable** release on GitHub. For **Nightly** (pre-release) builds, open the newest pre-release on GitHub and expand **Assets** to pick the matching file.

| Package | Latest Stable (x64) | Latest Stable (ARM64) | Latest Nightly (x64 / ARM64) |
|---|---|---|---|
| **Windows Installer** *(recommended)* | [Download](https://github.com/adirh3/Fluent-Search/releases/latest/download/Fluent-Search-x64.exe) | [Download](https://github.com/adirh3/Fluent-Search/releases/latest/download/Fluent-Search-arm64.exe) | [GitHub Pre-releases](https://github.com/adirh3/Fluent-Search/releases?q=prerelease%3Atrue) (`Fluent-Search-x64.exe` / `Fluent-Search-arm64.exe`) |
| **Windows Appx** | [Download](https://github.com/adirh3/Fluent-Search/releases/latest/download/FluentSearch-x64.appx) | [Download](https://github.com/adirh3/Fluent-Search/releases/latest/download/FluentSearch-arm64.appx) | [GitHub Pre-releases](https://github.com/adirh3/Fluent-Search/releases?q=prerelease%3Atrue) (`FluentSearch-x64.appx` / `FluentSearch-arm64.appx`) |
| **Portable (.zip)** | [Download](https://github.com/adirh3/Fluent-Search/releases/latest/download/fluent-search-portable-x64.zip) | [Download](https://github.com/adirh3/Fluent-Search/releases/latest/download/fluent-search-portable-arm64.zip) | [GitHub Pre-releases](https://github.com/adirh3/Fluent-Search/releases?q=prerelease%3Atrue) (`fluent-search-portable-x64.zip` / `fluent-search-portable-arm64.zip`) |

**Other ways to install Stable:**
- **Official Website:** [fluentsearch.net](https://fluentsearch.net/)
- **Microsoft Store:** [Get Fluent Search](https://apps.microsoft.com/detail/9nk1hlwhnp8s)
- **WinGet:** `winget install --id BlastApps.FluentSearch`

**Switching an existing install to Nightly:**
- Go to `Settings` → `System` → `Updates` → `Release feed` and select **Nightly**.
- Nightly builds are published more frequently than Stable and may contain bugs. Downgrading back to Stable via the release feed isn’t supported; reinstall a Stable build to return to Stable.

More details on package types and update settings: [docs/Installation.md](docs/Installation.md)

## :ticket: Issues

When reporting a bug, please use the issue template and include your **Fluent Search version** (`Settings → About`), **installation type**, **Windows version**, reproduction steps, and screenshots if relevant.

## :bulb: Feature Requests

When requesting a feature, describe the workflow or problem it solves. Screenshots or mockups are always welcome.

## :computer: Compatibility

| Windows 7 | Windows 8 / 8.1 | Windows 10 (x64 / ARM64) | Windows 11 (x64 / ARM64) |
|---|---|---|---|
| Not Supported | Not Supported | Supported | Supported |
