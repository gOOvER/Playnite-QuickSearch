# QuickSearchNG for Playnite

[![GitHub release (latest by date)](https://img.shields.io/github/v/release/gOOvER/Playnite-QuickSearch?style=flat-square)](https://github.com/gOOvER/Playnite-QuickSearch/releases)
[![Website](https://img.shields.io/badge/playnite.goover.dev-Showcase%20%26%20Downloads-ea8024?style=flat-square&logo=googlechrome&logoColor=white)](https://playnite.goover.dev)
[![Playnite 10+](https://img.shields.io/badge/Playnite-10%2B-blue?style=flat-square)](https://playnite.link)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=flat-square)](LICENSE)
[![Ko-fi](https://img.shields.io/badge/Ko--fi-Support-F16061?style=flat-square&logo=ko-fi&logoColor=white)](https://ko-fi.com/goover)
[![Discord](https://img.shields.io/badge/Discord-Join%20Community-5865F2?style=flat-square&logo=discord&logoColor=white)](https://dsc.gg/goover)
[![Crowdin](https://badges.crowdin.net/quicksearch-for-playnite/localized.svg)](https://crowdin.com/project/quicksearch-for-playnite)

> **QuickSearchNG** is a lightning-fast search extension for the [Playnite](https://playnite.link/ "Playnite - video game library manager") video game library manager that adds a global or in-app search window with fuzzy matching, acronym search, store deal lookups, and deep extension integration.
>
> Originally created as [QuickSearch](https://github.com/felixkmh/QuickSearch-for-Playnite) by felixkmh, now modernized, secured, and actively maintained as **QuickSearchNG** by [gOOvER](https://github.com/gOOvER).

🌐 **Official Showcase & Direct Downloads**: [https://playnite.goover.dev/](https://playnite.goover.dev/)  
[GitHub Repository](https://github.com/gOOvER/Playnite-QuickSearch) | [Issue Tracker](https://github.com/gOOvER/Playnite-QuickSearch/issues) | [Discord](https://dsc.gg/goover)

---

![QuickSearchNG Interface](https://user-images.githubusercontent.com/24227002/166332182-8fa6e28d-078c-4c31-9d56-8d55a2028081.png "QuickSearch Preview")

---

## 🌟 Key Improvements in QuickSearchNG

- **Rebranded & Modernized**: Official rebirth as **QuickSearchNG** v1.0.0 under gOOvER.
- **Modern SDK-Style Projects**: Migrated to modern .NET SDK project files targeting `.NET Framework 4.6.2`, allowing fast and clean CLI builds with `dotnet build`.
- **Updated to PlayniteSDK 6.18.0**: Fully compatible with Playnite 10 and future updates.
- **Automatic Legacy Settings Migration**: Automatically detects and migrates previous configuration files from the legacy `felixkmh_QuickSearch_Plugin` directory.
- **Clean Submodule Integration**: Directly integrated shared components, eliminating submodule friction.

---

## ✨ Features

- **Global & In-App Hotkeys**: Open via customizable keyboard shortcuts (`Ctrl+F` by default) from within Playnite or globally across Windows.
- **Fast Game Search & Launch**: Search and instantly launch or install games by title or image/ROM name (emulated games).
- **Acronym Matching**: Search games by acronyms (e.g., `csgo` for *Counter-Strike: Global Offensive*, `aoeii` for *Age of Empires II*, `re7` for *Resident Evil 7*).
- **Fuzzy Search**: Highly configurable fuzzy matching threshold to find games even with typos.
- **Store & Deal Lookups**: Search prices and discounts directly via **IsThereAnyDeal.com** (type `+` or use `itad`) and **CheapShark**.
- **Command Runner**: Execute commands directly from the search bar (e.g. type `>` to see built-in commands like opening settings, restarting/exiting Playnite, or switching to Fullscreen mode).
- **Third-Party Extension Integration**: Search items and invoke commands exposed by other extensions (such as DuplicateHiderNG, GameActivityNG, etc.).
- **Filtered Search**: Filter by library source, installation status, category, platform, or company with boolean operators (`&` and `,`).
- **Quick Views**: Type `Recently Played` or `Favorites` to instantly narrow search results.
- **Details Preview & Logos**: Rich details preview for search results, including support for ExtraMetadata logos.
- **Customizable Appearance**: Adapt font sizing, layout, opacity, and theming.

---

## 📥 Installation

1. Download the latest `goover_QuickSearchNG_Plugin_*.pext` package from [Releases](https://github.com/gOOvER/Playnite-QuickSearch/releases) or [playnite.goover.dev](https://playnite.goover.dev/).
2. In Playnite, drag and drop the `.pext` file into the main window (or use **Main Menu > Add-ons > Install from file...**).
3. Restart Playnite when prompted.

---

## ☕ Support & Donate

If you enjoy QuickSearchNG and want to support its ongoing development, feel free to support on Ko-fi:

[![Discord](https://img.shields.io/badge/Discord-Join%20Community-5865F2?style=for-the-badge&logo=discord&logoColor=white)](https://dsc.gg/goover)
[![Ko-fi](https://img.shields.io/badge/Ko--fi-Support%20gOOvER-F16061?style=for-the-badge&logo=ko-fi&logoColor=white)](https://ko-fi.com/goover)

Direct link: [https://ko-fi.com/goover](https://ko-fi.com/goover)

---

## 📄 License

This project is licensed under the **MIT License**. See [LICENSE](LICENSE) for details.
