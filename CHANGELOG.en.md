<div align="center">

<img src="https://cdn.jsdelivr.net/gh/twitter/twemoji@14.0.2/assets/svg/1f1e9-1f1ea.svg" width="18" alt="DE"> <a href="CHANGELOG.md">Deutsch</a> &nbsp;·&nbsp; <img src="https://cdn.jsdelivr.net/gh/twitter/twemoji@14.0.2/assets/svg/1f1ec-1f1e7.svg" width="18" alt="GB"> <b>English</b>

<img src="Icons/mail-col.svg" width="72" alt="FluentBird">

# Changes

**Everything new in FluentBird, newest version first.**

[Download](../../releases/latest) · [README](README.en.md)

</div>

## 1.3.2

- Unread mail in card view now has its coloured background in Thunderbird 162 too: light blue in the light theme, dark blue in the dark theme. Until now Thunderbird overrode the colour
- README complete: all features with pictures, menu names as in Thunderbird 162 and a tip on reaching the menu without the menu button ☰

## 1.3.1

- Updates leave your `custom.css` alone: the ZIP no longer contains one, you create `custom.css` yourself for your own rules

<details>
<summary><picture><img align="absmiddle" src="https://cdn.jsdelivr.net/gh/Hiarni/FluentBird@main/docs/badges/fix-en-1.svg" alt="1 bug fix – Show list"></picture></summary>

<br>

| Area | What is better now |
|:--|:--|
| <picture><img src="https://img.shields.io/badge/Dark_mode-3B82F6?style=flat-square" alt="Dark mode"></picture> | The info bar text (e.g. “remote content blocked”) was light on a light blue background and hard to read |

</details>

## 1.3.0

- Ready-made ZIP to unpack into the `chrome` folder with every release, README and changes now in German and English
- Folder colours picked in the folder properties now apply to every folder, including trash, junk, archive, outbox and saved searches
- `custom.css` explains how your own rules safely override the theme (`:root ` in front and `!important`)
- Leaner: about 190 fewer lines of CSS with the same look

<details>
<summary><picture><img align="absmiddle" src="https://cdn.jsdelivr.net/gh/Hiarni/FluentBird@main/docs/badges/fix-en-5.svg" alt="5 bug fixes – Show list"></picture></summary>

<br>

| Area | What is better now |
|:--|:--|
| <picture><img src="https://img.shields.io/badge/Folders-8B5CF6?style=flat-square" alt="Folders"></picture> | A custom folder colour was ignored for trash, junk, archive, outbox and saved searches |
| <picture><img src="https://img.shields.io/badge/Message_list-F59E0B?style=flat-square" alt="Message list"></picture> | Table view: with several mails selected, all of them look the same, not only the focused one |
| <picture><img src="https://img.shields.io/badge/Dark_mode-3B82F6?style=flat-square" alt="Dark mode"></picture> | The second view button (<code>#displayButton</code>) shows the light list icon in dark mode instead of an almost black one |
| <picture><img src="https://img.shields.io/badge/Customise-10B981?style=flat-square" alt="Customise"></picture> | Rules in <code>custom.css</code> had no effect because the file is loaded before the theme |
| <picture><img src="https://img.shields.io/badge/Small_fixes-64748B?style=flat-square" alt="Small fixes"></picture> | Removed rules that never applied (broken comments, old twisty fix) and two unused icons |

</details>

## 1.2.0

- Unread mails get a light blue background. It stays after a restart or folder change and disappears once the mail is read
- Unread mails have a new coloured accent bar on the left

<details>
<summary><picture><img align="absmiddle" src="https://cdn.jsdelivr.net/gh/Hiarni/FluentBird@main/docs/badges/fix-en-5.svg" alt="5 bug fixes – Show list"></picture></summary>

<br>

| Area | What is better now |
|:--|:--|
| <picture><img src="https://img.shields.io/badge/Groups-EC4899?style=flat-square" alt="Groups"></picture> | No more stray line between two collapsed groups (e.g. “Today” and “Past 7 days”) |
| <picture><img src="https://img.shields.io/badge/Groups-EC4899?style=flat-square" alt="Groups"></picture> | Collapsing a group no longer leaves extra space under the next one |
| <picture><img src="https://img.shields.io/badge/Groups-EC4899?style=flat-square" alt="Groups"></picture> | A group header no longer grows taller than its 30 px band and is no longer covered by other rows |
| <picture><img src="https://img.shields.io/badge/Groups-EC4899?style=flat-square" alt="Groups"></picture> | Group headers are excluded from the indent for replies, so a recycled row no longer indents the header |
| <picture><img src="https://img.shields.io/badge/Unread-0EA5E9?style=flat-square" alt="Unread"></picture> | Senders of unread mails appear bold on the card |

</details>

