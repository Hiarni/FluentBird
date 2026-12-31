<div align="center">

<img src="https://cdn.jsdelivr.net/gh/twitter/twemoji@14.0.2/assets/svg/1f1e9-1f1ea.svg" width="18" alt="DE"> <b>Deutsch</b> &nbsp;·&nbsp; <img src="https://cdn.jsdelivr.net/gh/twitter/twemoji@14.0.2/assets/svg/1f1ec-1f1e7.svg" width="18" alt="GB"> <a href="README.en.md">English</a>

<img src="Icons/mail-col.svg" width="112" alt="FluentBird">

# FluentBird

**Thunderbird im Look von Windows 11: Fluent Design und Mica-Transparenz.**

Hell und dunkel nach Windows · farbige Fluent-Icons für Ordner, Knöpfe und Tabs · Karten-Ansicht mit Ungelesen-Markierung · eigene Anpassungen in `custom.css`

![Version](https://img.shields.io/github/v/release/Hiarni/FluentBird?label=Version&color=5b6cff)
![Thunderbird](https://img.shields.io/badge/Thunderbird-128%2B-0a84ff?logo=thunderbird&logoColor=white)
![Windows](https://img.shields.io/badge/Windows-11_Mica-0078d4?logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0naHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmcnIHZpZXdCb3g9JzAgMCAyNCAyNCcgZmlsbD0nd2hpdGUnPjxwYXRoIGQ9J00zIDNoMThhMSAxIDAgMCAxIDEgMXYxMmExIDEgMCAwIDEtMSAxaC03djJoM3YySDd2LTJoM3YtMkgzYTEgMSAwIDAgMS0xLTFWNGExIDEgMCAwIDEgMS0xem0xIDJ2MTBoMTZWNXonLz48L3N2Zz4%3D&logoColor=white)
![CSS](https://img.shields.io/badge/CSS-userChrome-663399?logo=css&logoColor=white)
![Lizenz](https://img.shields.io/badge/Lizenz-MIT-f5a623)

[**Herunterladen**](../../releases/latest) · [**Alle Versionen**](../../releases) · [**Änderungen**](CHANGELOG.md)

<sub>Thunderbird 128 oder neuer · am schönsten unter Windows 11 (Mica) · reines CSS über <code>userChrome.css</code>, keine Erweiterung</sub>

</div>

![FluentBird im hellen Design](docs/screenshots/hell.png)

<table>
<tr>
<td width="50%" align="center"><img src="docs/screenshots/dunkel.png" alt="FluentBird im dunklen Design"><br><b>Dunkel</b><br><sub>folgt dem Windows-Design von selbst</sub></td>
<td width="50%" align="center"><img src="docs/screenshots/ordner.png" alt="Ordnerliste und Karten"><br><b>Ordner und Karten</b><br><sub>Fluent-Icons für jeden Ordnertyp, Ungelesenes farbig hinterlegt mit Akzentstrich</sub></td>
</tr>
<tr>
<td width="50%" align="center"><img src="docs/screenshots/gruppen.png" alt="Nach Datum gruppierter Posteingang"><br><b>Gruppen und eigene Ordnerfarben</b><br><sub>schlanke Überschriften, Projekte und Rechnungen in selbst gewählter Farbe</sub></td>
<td width="50%" align="center"><img src="docs/screenshots/infoleiste.png" alt="Hinweisleiste zu blockierten externen Inhalten im dunklen Design"><br><b>Hinweisleiste</b><br><sub>ruhiges Hellblau, auch im dunklen Design gut lesbar</sub></td>
</tr>
<tr>
<td width="50%" align="center"><img src="docs/screenshots/tabelle.png" alt="Tabellen-Ansicht mit ausgewählter Mail in blauer Schrift"><br><b>Tabellen-Ansicht</b><br><sub>die ausgewählte Mail in blauer Schrift</sub></td>
<td width="50%" align="center"><img src="docs/screenshots/adressbuch.png" alt="Adressbuch mit Fluent-Icons und zwei Tabs"><br><b>Adressbuch und Tabs</b><br><sub>Fluent-Icons für Adressbücher, Seitenleiste und Tabs</sub></td>
</tr>
</table>

## Schnellstart

1. Aus den [Releases](../../releases/latest) **`FluentBird-v….zip`** laden.
2. In Thunderbird *Einstellungen › Allgemein › Erweiterte Einstellungen* (ganz unten, in älteren Versionen *Konfiguration bearbeiten…*) öffnen und setzen:
   - `toolkit.legacyUserProfileCustomizations.stylesheets` auf `true` (ohne das liest Thunderbird das Theme nicht)
   - `widget.windows.mica` auf `true` und `widget.windows.mica.popups` auf `2` (Mica-Hintergrund, nur Windows 11)
3. Mit der `Alt`-Taste die Menüleiste einblenden und unter *Extras › Add-ons und Themes › Themes* das **System-Theme – automatisch** aktivieren, kein helles, dunkles oder anderes Theme.
4. *Hilfe › Informationen zur Fehlerbehebung › Profilordner › Ordner öffnen*. Darin den Ordner **`chrome`** anlegen,
   falls es ihn noch nicht gibt, und den Inhalt der ZIP hineinentpacken (`userChrome.css`, `Icons`, `Titlebar_Icons`).
5. Thunderbird neu starten.

> **Update:** neue ZIP in den `chrome`-Ordner entpacken und Dateien ersetzen. Deine `custom.css` bleibt dabei erhalten, die ZIP enthält keine.

## Funktionen

| Bereich | Was es tut |
|---|---|
| **Fenster** | Mica-Transparenz unter Windows 11, abgerundeter Inhaltsbereich, Titelleisten-Knöpfe wie in Windows (Schließen wird beim Zeigen rot) |
| **Aufgeräumt** | Blendet den Menü-Knopf ☰, die Hinweistexte in den Suchfeldern und den Antworten-Zähler an Unterhaltungen aus |
| **Ordnerliste** | Fluent-Icons für jeden Ordnertyp, für Konten und Schlagwörter |
| **Eigene Ordnerfarben** | Farben aus den Ordner-Eigenschaften gelten für jeden Ordner, auch Papierkorb, Spam, Archiv, Postausgang und gespeicherte Suchen |
| **Karten-Ansicht** | Ungelesenes hellblau hinterlegt (im dunklen Design dunkelblau), mit farbigem Akzentstrich links und fettem Absender; Farbe und Strich verschwinden, sobald die Mail gelesen ist |
| **Tabellen-Ansicht** | Ausgewählte Mails in blauer Schrift statt mit farbiger Zeile |
| **Gruppen** | „Gruppiert nach Sortierung“ mit schlanken, einzeiligen Überschriften („Heute“, „Gestern“) |
| **Lesebereich** | Farbige Icons für Antworten, Weiterleiten, Archivieren, Spam und Löschen, großer Absender mit Avatar |
| **Hinweisleiste** | Hinweise wie „externe Inhalte blockiert“ in ruhigem Hellblau, auch im dunklen Design gut lesbar |
| **Adressbuch** | Fluent-Icons für Adressbücher und das Anlegen von Listen |
| **Tabs und Seitenleiste** | Fluent-Icons für Mail, Adressbuch, Kalender, Aufgaben, Chat und Einstellungen |
| **Hell und dunkel** | Folgt dem Windows-Design von selbst |

> **Menü-Knopf ☰ weg?** Das gehört zum Theme. Die `Alt`-Taste blendet die Menüleiste ein, dort ist alles zu finden.

## Anpassen

Eigene Regeln gehören in eine Datei `custom.css`, die du selbst im `chrome`-Ordner anlegst. Die Datei wird *vor* dem Theme
geladen, darum gewinnt eine Regel dort nur mit `!important` und einem genaueren Selektor. Am einfachsten den Selektor aus
`userChrome.css` kopieren und `:root ` davorsetzen:

```css
:root .thread-card-subject-container { color: red !important; }
```

## Was geht, was nicht

- **Windows 11:** voll mit Mica. Auf macOS und Linux sollte das Theme laufen, ohne Mica und nicht getestet.
- **Mail-Bereich und Fensterrahmen:** voll gestaltet. Adressbuch, Kalender, Aufgaben und Chat nur teilweise, weil Teile
  davon in einem „Shadow DOM“ liegen, an das `userChrome.css` nicht herankommt.
- **Schreib- und Antwortfenster, andere Pop-ups und die Einstellungen:** gestaltet das Theme nicht.

## Lizenz und Rechtliches

- [MIT-Lizenz](LICENSE) © 2025 Danny King ([dannyking.co.uk](https://www.dannyking.co.uk)), der FluentBird geschaffen hat. Weiterentwicklung ab 1.3.0 von Hiarni.
- Die Fluent-Icons stammen von Microsoft (MIT-Lizenz, © Microsoft Corporation).
- Bereitgestellt ohne Gewähr. Thunderbird ist eine Marke der Mozilla Foundation, Windows eine Marke von Microsoft.
  FluentBird steht mit keinem der beiden in Verbindung.
