<div align="center">

<img src="https://cdn.jsdelivr.net/gh/twitter/twemoji@14.0.2/assets/svg/1f1e9-1f1ea.svg" width="18" alt="DE"> <a href="README.md">Deutsch</a> &nbsp;·&nbsp; <img src="https://cdn.jsdelivr.net/gh/twitter/twemoji@14.0.2/assets/svg/1f1ec-1f1e7.svg" width="18" alt="GB"> <b>English</b>

<img src="Icons/mail-col.svg" width="112" alt="FluentBird">

# FluentBird

**Thunderbird with the look of Windows 11: Fluent Design and Mica transparency.**

Light and dark following Windows · coloured Fluent icons for folders, buttons and tabs · card view with unread highlight · your own tweaks in `custom.css`

[Download](../../releases/latest) · [Setup](#setup) · [Customise](#customise) · [Limits](#limits) · [Changes](CHANGELOG.en.md)

<sub>Thunderbird 128 or newer · looks best on Windows 11 (Mica) · plain CSS via <code>userChrome.css</code>, no add-on</sub>

</div>

![FluentBird in the light theme](docs/screenshots/en/hell.png)

<table>
<tr>
<td width="50%" align="center"><img src="docs/screenshots/en/dunkel.png" alt="FluentBird in the dark theme"><br><b>Dark</b><br><sub>follows the Windows theme by itself</sub></td>
<td width="50%" align="center"><img src="docs/screenshots/en/ordner.png" alt="Folder list and cards"><br><b>Folders and cards</b><br><sub>Fluent icons for every folder type, unread mail with an accent bar</sub></td>
</tr>
</table>

## Setup

1. Download **`FluentBird-v….zip`** from the [releases](../../releases/latest).
2. In Thunderbird open *Settings › General › Config Editor…* (at the very bottom) and set:
   - `toolkit.legacyUserProfileCustomizations.stylesheets` to `true` (without it Thunderbird does not read the theme)
   - `widget.windows.mica` to `true` and `widget.windows.mica.popups` to `2` (Mica background, Windows 11 only)
3. Under *Tools › Add-ons and Themes › Themes* enable the **System theme (auto)**, not light, dark or any other theme.
4. *Help › Troubleshooting Information › Profile Folder › Open Folder*. Create the folder **`chrome`** in it if it does not
   exist yet, and unzip the contents of the ZIP into it (`userChrome.css`, `custom.css`, `Icons`, `Titlebar_Icons`).
5. Restart Thunderbird.

**Update:** unzip the new ZIP into the `chrome` folder and replace the files. Back up your `custom.css` first, otherwise
the ZIP overwrites it with the empty template.

## Customise

Your own rules go into `custom.css` in the same folder. The file is loaded *before* the theme, so a rule there only wins
with `!important` and a more specific selector. Easiest: copy the selector from `userChrome.css` and put `:root ` in front:

```css
:root .thread-card-subject-container { color: red !important; }
```

Folder colours picked in Thunderbird's folder properties apply to every folder and take priority over the theme colours.

## Limits

- Mica only exists on Windows 11. The theme should work on macOS and Linux, but is untested there.
- Parts of Thunderbird live in a "Shadow DOM" that `userChrome.css` cannot reach. The mail area and the window frame are
  fully styled, the address book, calendar, tasks and chat only partly.
- The compose and reply window, other pop-up windows and the settings cannot be styled.
- Please report bugs with the [issue templates](../../issues/new/choose), including your operating system, Thunderbird
  version and the related settings (e.g. card view and density).

## License

- [MIT License](LICENSE) © 2025 Danny King ([dannyking.co.uk](https://www.dannyking.co.uk)), who created FluentBird. Maintained from 1.3.0 by Hiarni.
- The Fluent icons are by Microsoft (MIT License, © Microsoft Corporation).
- Provided without warranty. Thunderbird is a trademark of the Mozilla Foundation, Windows a trademark of Microsoft.
  FluentBird is not affiliated with either.
