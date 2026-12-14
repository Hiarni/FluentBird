<div align="center">

<img src="https://cdn.jsdelivr.net/gh/twitter/twemoji@14.0.2/assets/svg/1f1e9-1f1ea.svg" width="18" alt="DE"> <b>Deutsch</b> &nbsp;·&nbsp; <img src="https://cdn.jsdelivr.net/gh/twitter/twemoji@14.0.2/assets/svg/1f1ec-1f1e7.svg" width="18" alt="GB"> <a href="README.en.md">English</a>

<img src="Icons/mail-col.svg" width="112" alt="FluentBird">

# FluentBird

**Thunderbird im Look von Windows 11: Fluent Design und Mica-Transparenz.**

Hell und dunkel nach Windows · farbige Fluent-Icons für Ordner, Knöpfe und Tabs · Karten-Ansicht mit Ungelesen-Markierung · eigene Anpassungen in `custom.css`

[Download](../../releases/latest) · [Einrichten](#einrichten) · [Anpassen](#anpassen) · [Grenzen](#grenzen) · [Änderungen](CHANGELOG.md)

<sub>Thunderbird 128 oder neuer · am schönsten unter Windows 11 (Mica) · reines CSS über <code>userChrome.css</code>, keine Erweiterung</sub>

</div>

![FluentBird im hellen Design](docs/screenshots/hell.png)

<table>
<tr>
<td width="50%" align="center"><img src="docs/screenshots/dunkel.png" alt="FluentBird im dunklen Design"><br><b>Dunkel</b><br><sub>folgt dem Windows-Design von selbst</sub></td>
<td width="50%" align="center"><img src="docs/screenshots/ordner.png" alt="Ordnerliste und Karten"><br><b>Ordner und Karten</b><br><sub>Fluent-Icons für jeden Ordnertyp, Ungelesenes mit Akzentstrich</sub></td>
</tr>
</table>

## Einrichten

1. Aus den [Releases](../../releases/latest) **`FluentBird-v….zip`** laden.
2. In Thunderbird *Einstellungen › Allgemein › Konfiguration bearbeiten…* (ganz unten) öffnen und setzen:
   - `toolkit.legacyUserProfileCustomizations.stylesheets` auf `true` (ohne das liest Thunderbird das Theme nicht)
   - `widget.windows.mica` auf `true` und `widget.windows.mica.popups` auf `2` (Mica-Hintergrund, nur Windows 11)
3. Unter *Extras › Add-ons und Themes › Themes* das **System-Theme (automatisch)** aktivieren, kein helles, dunkles oder anderes Theme.
4. *Hilfe › Informationen zur Fehlerbehebung › Profilordner › Ordner öffnen*. Darin den Ordner **`chrome`** anlegen,
   falls es ihn noch nicht gibt, und den Inhalt der ZIP hineinentpacken (`userChrome.css`, `custom.css`, `Icons`, `Titlebar_Icons`).
5. Thunderbird neu starten.

**Update:** neue ZIP in den `chrome`-Ordner entpacken und Dateien ersetzen. Deine `custom.css` vorher sichern, sonst
überschreibt die ZIP sie mit der leeren Vorlage.

## Anpassen

Eigene Regeln gehören in `custom.css` im selben Ordner. Die Datei wird *vor* dem Theme geladen, darum gewinnt eine Regel
dort nur mit `!important` und einem genaueren Selektor. Am einfachsten den Selektor aus `userChrome.css` kopieren und
`:root ` davorsetzen:

```css
:root .thread-card-subject-container { color: red !important; }
```

Eigene Ordnerfarben aus den Ordner-Eigenschaften von Thunderbird gelten für jeden Ordner und gehen den Theme-Farben vor.

## Grenzen

- Mica gibt es nur unter Windows 11. Auf macOS und Linux sollte das Theme laufen, ist dort aber nicht getestet.
- Teile von Thunderbird liegen in einem „Shadow DOM“, an das `userChrome.css` nicht herankommt. Der Mail-Bereich und der
  Fensterrahmen sind voll gestaltet, Adressbuch, Kalender, Aufgaben und Chat nur teilweise.
- Das Fenster zum Schreiben und Antworten, andere Pop-up-Fenster und die Einstellungen lassen sich nicht gestalten.
- Fehler bitte über die [Issue-Vorlagen](../../issues/new/choose) melden, mit Betriebssystem, Thunderbird-Version und den
  passenden Einstellungen (z. B. Karten-Ansicht und Dichte).

## Lizenz und Rechtliches

- [MIT-Lizenz](LICENSE) © 2025 Danny King ([dannyking.co.uk](https://www.dannyking.co.uk)), der FluentBird geschaffen hat. Weiterentwicklung ab 1.3.0 von Hiarni.
- Die Fluent-Icons stammen von Microsoft (MIT-Lizenz, © Microsoft Corporation).
- Bereitgestellt ohne Gewähr. Thunderbird ist eine Marke der Mozilla Foundation, Windows eine Marke von Microsoft.
  FluentBird steht mit keinem der beiden in Verbindung.
