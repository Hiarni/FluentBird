<div align="center">

<img src="https://cdn.jsdelivr.net/gh/twitter/twemoji@14.0.2/assets/svg/1f1e9-1f1ea.svg" width="18" alt="DE"> <a href="README.md">Deutsch</a> &nbsp;·&nbsp; <img src="https://cdn.jsdelivr.net/gh/twitter/twemoji@14.0.2/assets/svg/1f1ec-1f1e7.svg" width="18" alt="GB"> <b>English</b>

<img src="Icons/mail-col.svg" width="112" alt="FluentBird">

# FluentBird

**Thunderbird with the look of Windows 11: Fluent Design and Mica transparency.**

Light and dark following Windows · coloured Fluent icons for folders, buttons and tabs · card view with unread highlight · your own tweaks in `custom.css`

![Thunderbird](https://img.shields.io/badge/Thunderbird-128%2B-0a84ff?logo=thunderbird&logoColor=white)
![Windows](https://img.shields.io/badge/Windows-11_Mica-0078d4?logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0naHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmcnIHZpZXdCb3g9JzAgMCAyNCAyNCcgZmlsbD0nd2hpdGUnPjxwYXRoIGQ9J00zIDNoMThhMSAxIDAgMCAxIDEgMXYxMmExIDEgMCAwIDEtMSAxaC03djJoM3YySDd2LTJoM3YtMkgzYTEgMSAwIDAgMS0xLTFWNGExIDEgMCAwIDEgMS0xem0xIDJ2MTBoMTZWNXonLz48L3N2Zz4%3D&logoColor=white)
![CSS](https://img.shields.io/badge/CSS-userChrome-663399?logo=css&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-f5a623)

[**Download**](../../releases/latest) · [**All versions**](../../releases) · [**Changelog**](CHANGELOG.en.md)

<sub>Thunderbird 128 or newer · looks best on Windows 11 (Mica) · plain CSS via <code>userChrome.css</code>, no add-on · English and German</sub>

</div>

![FluentBird in the light theme](docs/screenshots/en/hell.png)

<table>
<tr>
<td width="50%" align="center"><img src="docs/screenshots/en/dunkel.png" alt="FluentBird in the dark theme"><br><b>Dark</b><br><sub>follows the Windows theme by itself</sub></td>
<td width="50%" align="center"><img src="docs/screenshots/en/ordner.png" alt="Folder list and cards"><br><b>Folders and cards</b><br><sub>Fluent icons for every folder type, unread mail with an accent bar</sub></td>
</tr>
</table>

## Quick start

1. Download **`FluentBird-v….zip`** from the [releases](../../releases/latest).
2. In Thunderbird open *Settings › General › Config Editor…* (at the very bottom) and set:
   - `toolkit.legacyUserProfileCustomizations.stylesheets` to `true` (without it Thunderbird does not read the theme)
   - `widget.windows.mica` to `true` and `widget.windows.mica.popups` to `2` (Mica background, Windows 11 only)
3. Under *Tools › Add-ons and Themes › Themes* enable the **System theme (auto)**, not light, dark or any other theme.
4. *Help › Troubleshooting Information › Profile Folder › Open Folder*. Create the folder **`chrome`** in it if it does not
   exist yet, and unzip the contents of the ZIP into it (`userChrome.css`, `Icons`, `Titlebar_Icons`).
5. Restart Thunderbird.

> **Update:** unzip the new ZIP into the `chrome` folder and replace the files. Your `custom.css` stays as it is, the ZIP does not contain one.

## Features

| Area | What it does |
|---|---|
| **Window** | Mica transparency on Windows 11, rounded content area, Windows title bar with a red close button |
| **Folder list** | Fluent icons for every folder type, for accounts and tags; folder colours picked in the folder properties apply to every folder |
| **Message list** | Card view, unread mail with a light blue background and an accent bar, clean group headers ("Today", "Yesterday") |
| **Reading pane** | Coloured buttons for reply, forward, archive, junk and delete, large sender with avatar |
| **Tabs and sidebar** | Fluent icons for mail, address book, calendar, tasks, chat and settings |
| **Light and dark** | Follows the Windows theme by itself |

## Customise

Your own rules go into a file `custom.css` that you create yourself in the `chrome` folder. The file is loaded *before* the
theme, so a rule there only wins with `!important` and a more specific selector. Easiest: copy the selector from
`userChrome.css` and put `:root ` in front:

```css
:root .thread-card-subject-container { color: red !important; }
```

## What works, what does not

- **Windows 11:** fully, with Mica. The theme should work on macOS and Linux, without Mica and untested.
- **Mail area and window frame:** fully styled. Address book, calendar, tasks and chat only partly, because parts of them
  live in a "Shadow DOM" that `userChrome.css` cannot reach.
- **Compose and reply window, other pop-ups and the settings:** cannot be styled.

## License

- [MIT License](LICENSE) © 2025 Danny King ([dannyking.co.uk](https://www.dannyking.co.uk)), who created FluentBird. Maintained from 1.3.0 by Hiarni.
- The Fluent icons are by Microsoft (MIT License, © Microsoft Corporation).
- Provided without warranty. Thunderbird is a trademark of the Mozilla Foundation, Windows a trademark of Microsoft.
  FluentBird is not affiliated with either.
