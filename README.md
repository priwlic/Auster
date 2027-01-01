<div align="center">

<img src="images/banner.png" alt="Auster: a clean, simple web browser with a glass look, for Windows" width="100%">

<br><br>

<a href="https://github.com/priwlic/Auster/releases/latest/download/AusterSetup.exe"><img src="images/download-button.png" alt="Download for Windows" width="298"></a>

Windows 10 and 11 (64-bit) · Free

[Sidebar](#sidebar) · [Memory](#saving-memory) · [Features](#features) · [Technology](#technology) · [Installation](#installation) · [Privacy](#privacy) · [FAQ](#faq) · [License](#license)

</div>

> [!IMPORTANT]
> **Auster is not open source. All rights reserved.** You may download it for free and use it
> on your own computer. Copying, modifying, selling or redistributing it is not allowed.
> See the [license](LICENSE).

<br>

## Saving memory

<img src="images/memory-numbers.png" alt="Lowest of 3 runs with version 0.27.1: 140 MB just opened; 930 MB with 10 GitHub tabs after 3 minutes with default settings; 748 MB with low-memory drawing on" width="100%">

| Lowest of 3 runs (range) | Default settings | Low-memory drawing on |
|---|---|---|
| Just opened, no pages | **140 MB** (140 to 295) | **107 MB** (107 to 113) |
| 10 GitHub tabs, right after opening them | **1132 MB** (1132 to 1236) | **797 MB** (797 to 859) |
| The same, 3 minutes later | **930 MB** (930 to 1008) | **748 MB** (748 to 882) |
| Highest moment while loading | **1801 MB** (1801 to 2036) | **871 MB** (871 to 922) |

<sub>Version 0.27.1, an empty profile, Balanced mode, 10 tabs of github.com, memory of all Auster processes added up.
These are the lowest results, not averages. Your results will differ. Low-memory drawing is off by default
because it makes the processor work harder on video.</sub>

**Auster does not hold on to memory for tabs you are not using.**

- A tab you have not looked at for 2 minutes is put to sleep.
- After 30 minutes it is unloaded; it stays in the tab bar and reloads when you click it.
- Tabs from the same site share memory.
- The RAM gauge shows what Auster is using, and you can change the sleep times there.

<img src="images/home.webp" alt="Auster's home page: clock, weather card, search box and shortcuts" width="100%">
<p align="center"><sub>The home page.</sub></p>

<img src="images/sidebar.webp" alt="Animation: the sidebar appears next to an article and a playlist opens in the side panel" width="100%">
<p align="center"><sub>The sidebar opens and an added site sits next to the page you are reading. The pages shown are made-up samples.</sub></p>

## Sidebar

**Your music, streaming or AI site, next to the page you are on.** Use **Add site** (+) to add
any site you like (up to eight), then click it to open it in a side panel. While you type a name,
Auster suggests addresses from a built-in list, your bookmarks and your history, all on your
computer. You decide which sites go there.

| In the sidebar | What it is for |
|---|---|
| **Your sites** | Open in a side panel that you can resize, reload or move into a tab. |
| **Home and open tabs** | Go back to the home page or see a list of your open tabs. |
| **History, downloads, bookmarks** | Reach them with one click. |
| **Memory** | Opens RAM cleanup and tab sleep settings. |
| **Settings and appearance** | Open settings, or switch between light and dark. |

Keep the sidebar pinned, let it hide itself (move the mouse to the left edge or press
**Ctrl+Shift+Y** to bring it back), or turn it off. Drag the buttons to reorder them and hide
the ones you do not use.

## Features

| Feature | What it is for |
|---|---|
| **Ask AI** (new in 0.27) | Select text and right-click to put it into the AI site you added to the sidebar; nothing is sent until you send it. Not yet tried on real AI services. |
| **Error page** | Tells you plainly why a page could not be opened. |
| **Languages** (new in 0.27) | Menus and settings in English, Turkish, German, French or Spanish. |
| **Ad and tracker blocking** | Stops known ad and tracking addresses while a page loads. |
| **On-device translation** | Translates foreign pages into Turkish without sending the text anywhere. |
| **Tab groups** | Drop one tab onto another to keep related pages together. |
| **Sleeping tabs** | Puts tabs you are not looking at to sleep to free memory. |
| **Private window** | Deletes its history and cookies when you close it. |
| **Tor window** | Routes your connection through the Tor network. |
| **Focus mode** | Keeps the sites you choose closed and silences notifications. |
| **Game mode** | Puts background tabs to sleep while you play. |
| **Send to phone** | Moves the open page to your phone with a QR code. |
| **RAM gauge** | Shows how much memory Auster is using. |
| **Split view** | Shows two pages side by side. |
| **Live home page** | Adds rain and evening colors to the home page. |
| **Address bar calculator** | Shows sums, unit and currency conversions as you type. |
| **Cookies and tracking** | Tries to reject cookie banners and removes tracking codes from links. |
| **Link preview** | **Shift**-click to peek at a link without leaving the page. |
| **Mini video window** | Keeps a video in a small window while you do other things. |
| **Tab sound** | Mutes a tab that is playing or turns it down. |
| **Extensions** | Adds extensions from the Chrome Web Store; most work, not all. |
| **Easy switching** | Imports bookmarks and history from Edge, Chrome and Brave. |

<table>
<tr>
<td width="33%" valign="top">

### Focus mode
No time limit, 25 or 45 minutes. The sites you pick stay closed and notifications stay quiet.
**F9** turns it on and off.

<img src="images/focus-mode.webp" alt="Focus mode panel: switches for the sites in your open tabs" width="100%">

</td>
<td width="33%" valign="top">

### Send to phone
Scan the QR code of the open page with your phone. The code is generated on your own
computer.

<img src="images/send-to-phone.webp" alt="Send to phone panel with a QR code" width="100%">

</td>
<td width="33%" valign="top">

### RAM gauge
See how much memory Auster uses. The RAM cleanup button puts tabs to sleep without closing
them; the gain is usually small.

<img src="images/ram.webp" alt="Memory panel: gauge, cleanup button and the amount freed" width="100%">

</td>
</tr>
</table>

### A quick tour

<img src="images/tour.webp" alt="Animation: split view, tab groups, game mode, focus mode and send to phone" width="100%">
<p align="center"><sub>Split view, tab groups, game mode, focus mode and send to phone.</sub></p>

### Keep your tabs in order

<img src="images/tab-groups.webp" alt="An Auster window with two tab groups" width="100%">

### See what the shield stopped

<table>
<tr>
<td width="42%"><img src="images/shield.webp" alt="Shield panel: 6 requests blocked on a sample page, with their addresses" width="100%"></td>
<td valign="middle">

Click the shield icon to see how many requests were blocked on the page and where they were
going. If a site does not work properly, you can turn protection off for that site only.

<sub>The page and addresses in the picture are test samples.</sub>

</td>
</tr>
</table>

### Tune the glass to your taste

Dark or light theme, any color, and the transparency, blur and shine of the glass. All on one
settings screen.

<p align="center"><img src="images/appearance-settings.webp" alt="Theme, color and glass options in settings" width="85%"></p>

## Technology

Auster's core is written in Rust. The interface is built with HTML, CSS and JavaScript,
without a UI library.

<img src="images/languages.png" alt="Code by language: Rust 66%, JavaScript 23%, CSS 8%, HTML 3%" width="100%">

| Part | What we use |
|---|---|
| Core | **Rust** (2024 edition): tabs, windows, data, downloads and security |
| Interface | **HTML, CSS, JavaScript**: toolbar, home page, settings and the glass look |
| Page engine | **Microsoft Edge WebView2** (Chromium based), with wry and tao |
| Ad blocking | Brave's open source **adblock-rust** engine and EasyList filters |
| Translation | Mozilla's translation models and the **Bergamot** engine running as **WebAssembly** |
| Tor window | The official **Tor** package from the Tor Project, with its signature checked |
| Windows integration | The **Windows API** directly: taskbar, media keys, default browser |

<sub>Shares are approximate, by file size, not counting third-party parts.</sub>

The open source components named above are used under their own licenses. Auster's own code is
closed and is not shared here.

## Installation

1. Download [**AusterSetup.exe**](https://github.com/priwlic/Auster/releases/latest/download/AusterSetup.exe).
2. Open it, read and accept the license, then install. If Microsoft WebView2 is missing, the setup downloads it.
3. Open **Auster** from the Start menu, pick your color and import your bookmarks.

> [!NOTE]
> **If Windows says "Windows protected your PC":** Auster is a new program without a paid
> signing certificate yet, so this warning can appear. If you downloaded the file from this
> page, choose **More info**, then **Run anyway**. If you got it anywhere else, do not open it.

**Check your download.** The SHA-256 of `AusterSetup.exe` 0.27.2 is:

```
b5fae9f902a8eb54ecec1af562f70c71ccdc0c5d2bc13bffea002e26f3917b60
```

In PowerShell: `Get-FileHash AusterSetup.exe`

The installer is not code signed, so some antivirus programs may flag it. See the current result in
[the VirusTotal report](https://www.virustotal.com/gui/file/b5fae9f902a8eb54ecec1af562f70c71ccdc0c5d2bc13bffea002e26f3917b60).

Auster tells you when a new version is out. Older versions and changes are on the
[releases page](https://github.com/priwlic/Auster/releases).

## Privacy

**Auster does not collect data.** Your history, bookmarks and settings stay on your computer,
in `%LOCALAPPDATA%\Auster`. Some features need the internet to work:

<details>
<summary><b>What connects where?</b></summary>
<br>

| Feature | Where it connects |
|---|---|
| Search suggestions | What you type goes to the search engine you chose. Can be turned off. |
| Ad blocking | Filter lists are downloaded from easylist.to. The sites you visit are not sent. |
| Weather | Only if you pick a province, its approximate coordinates go to MET Norway (data: CC BY 4.0). |
| Currency rates | Converting a currency downloads the rate list from the European Central Bank. What you type is not sent. |
| News | Off by default. If you turn it on, headlines come from NTV and BBC News Turkish. |
| Translation | The language pack is downloaded from Mozilla's servers. |
| Tor window | The Tor package is downloaded from the Tor Project and its signature is checked. |
| Update check | Once a day, checks this GitHub page for a new version. |
| Harmful site protection | Microsoft's protection; it may send information to Microsoft to check a site. |

</details>

The Tor window does not fully hide your identity. If you need strong anonymity, use
[Tor Browser](https://www.torproject.org).

## Schools and organizations

Auster needs no account and collects no usage data. Installing it on school, public body or
company computers requires the developer's **written permission**. To ask, write to
[austerbrowser@gmail.com](mailto:austerbrowser@gmail.com).

## FAQ

<details>
<summary><b>Is the source code open?</b></summary>
<br>

No. Auster is closed source; this page holds only the program and its presentation. Being on
GitHub does not make it open source.

</details>

<details>
<summary><b>Auster does not start. What should I do?</b></summary>
<br>

Auster shows pages with Microsoft's WebView2 component. It comes with Windows 11. If it is
missing on Windows 10, you can install it from
[Microsoft's page](https://developer.microsoft.com/microsoft-edge/webview2/).

</details>

<details>
<summary><b>Which systems does it run on?</b></summary>
<br>

Windows 10 and 11. There is no version for other systems or for phones.

</details>

<details>
<summary><b>What are the known limitations?</b></summary>
<br>

- Some lines in the non-Turkish interface may still appear in Turkish.
- Not every ad can be blocked. YouTube videos may start a few seconds late.
- Extensions do not update themselves.

</details>

Found a bug or have a request? [Open an issue](https://github.com/priwlic/Auster/issues) or
e-mail [austerbrowser@gmail.com](mailto:austerbrowser@gmail.com).

## License

**Copyright © 2026 Auster. All rights reserved.**

| Allowed | Not allowed without written permission |
|---|---|
| Downloading it free from the official page | Selling or renting it |
| Personal use on your own computer | Distributing it on another site, store or program |
| Sharing the link to this page | Installing it on school or company computers |
| | Modifying or reverse engineering it |
| | Using its name, logo or design |


These terms apply to **every copy, wherever it was obtained**, not only on GitHub. Legal rights
against unauthorized use are reserved. Full text: [LICENSE](LICENSE).

<details>
<summary>Third-party components and trademarks</summary>
<br>

The open source components inside Auster remain under their own licenses; they are listed in
`UCUNCU-TARAF-LISANSLAR.txt` installed with the program. Auster is not affiliated with Microsoft, Google,
Mozilla, the Tor Project or the sites you add to the sidebar; names and logos belong to their
owners. Tor is a trademark of The Tor Project, which has not approved or endorsed Auster.
Landscape photos are CC0.

</details>
