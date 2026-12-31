<div align="center">

<img src="https://cdn.jsdelivr.net/gh/twitter/twemoji@14.0.2/assets/svg/1f1e9-1f1ea.svg" width="18" alt="DE"> <b>Deutsch</b> &nbsp;·&nbsp; <img src="https://cdn.jsdelivr.net/gh/twitter/twemoji@14.0.2/assets/svg/1f1ec-1f1e7.svg" width="18" alt="GB"> <a href="CHANGELOG.en.md">English</a>

<img src="Icons/mail-col.svg" width="72" alt="FluentBird">

# Änderungen

**Alle Neuerungen in FluentBird, die neueste Version zuerst.**

[Download](../../releases/latest) · [README](README.md)

</div>

## 1.3.2

- Ungelesene Mails sind in der Karten-Ansicht jetzt auch in Thunderbird 162 farbig hinterlegt: hellblau im hellen, dunkelblau im dunklen Design. Bisher überschrieb Thunderbird die Farbe
- README vollständig: alle Funktionen mit Bildern, Menünamen wie in Thunderbird 162 und ein Tipp, wie du ohne den Menü-Knopf ☰ ans Menü kommst

## 1.3.1

- Updates lassen deine `custom.css` in Ruhe: Die ZIP enthält keine mehr, für eigene Regeln legst du `custom.css` selbst an

<details>
<summary><picture><img align="absmiddle" src="https://cdn.jsdelivr.net/gh/Hiarni/FluentBird@main/docs/badges/fix-de-1.svg" alt="1 Fehlerbehebung – Liste anzeigen"></picture></summary>

<br>

| Bereich | Was jetzt besser ist |
|:--|:--|
| <picture><img src="https://img.shields.io/badge/Dunkelmodus-3B82F6?style=flat-square" alt="Dunkelmodus"></picture> | Der Text der Infoleiste (z. B. „Externe Inhalte blockiert“) war hell auf hellblauem Grund und kaum lesbar |

</details>

## 1.3.0

- Fertige ZIP zum Entpacken in den `chrome`-Ordner bei jedem Release, README und Änderungen jetzt auf Deutsch und Englisch
- Eigene Ordnerfarben aus den Ordner-Eigenschaften gelten jetzt für jeden Ordner, auch Papierkorb, Spam, Archiv, Postausgang und gespeicherte Suchen
- `custom.css` erklärt, wie eigene Regeln das Theme sicher überschreiben (`:root ` davor und `!important`)
- Schlanker: rund 190 Zeilen CSS weniger bei gleichem Aussehen

<details>
<summary><picture><img align="absmiddle" src="https://cdn.jsdelivr.net/gh/Hiarni/FluentBird@main/docs/badges/fix-de-5.svg" alt="5 Fehlerbehebungen – Liste anzeigen"></picture></summary>

<br>

| Bereich | Was jetzt besser ist |
|:--|:--|
| <picture><img src="https://img.shields.io/badge/Ordner-8B5CF6?style=flat-square" alt="Ordner"></picture> | Eine eigene Ordnerfarbe wurde bei Papierkorb, Spam, Archiv, Postausgang und gespeicherten Suchen ignoriert |
| <picture><img src="https://img.shields.io/badge/Nachrichtenliste-F59E0B?style=flat-square" alt="Nachrichtenliste"></picture> | Tabellenansicht: Bei Mehrfachauswahl sehen alle markierten Mails gleich aus, nicht nur die mit dem Fokus |
| <picture><img src="https://img.shields.io/badge/Dunkelmodus-3B82F6?style=flat-square" alt="Dunkelmodus"></picture> | Der zweite Ansicht-Knopf (<code>#displayButton</code>) zeigt im Dunkelmodus das helle Listen-Icon statt eines fast schwarzen |
| <picture><img src="https://img.shields.io/badge/Anpassen-10B981?style=flat-square" alt="Anpassen"></picture> | Regeln in <code>custom.css</code> griffen nicht, weil die Datei vor dem Theme geladen wird |
| <picture><img src="https://img.shields.io/badge/Kleinigkeiten-64748B?style=flat-square" alt="Kleinigkeiten"></picture> | Wirkungslose Regeln (kaputte Kommentare, alter Twisty-Fix) und zwei ungenutzte Icons entfernt |

</details>

## 1.2.0

- Ungelesene Mails bekommen einen hellblauen Hintergrund. Er bleibt nach Neustart und Ordnerwechsel und verschwindet, sobald die Mail gelesen ist
- Ungelesene Mails haben links einen neuen farbigen Akzentstrich

<details>
<summary><picture><img align="absmiddle" src="https://cdn.jsdelivr.net/gh/Hiarni/FluentBird@main/docs/badges/fix-de-5.svg" alt="5 Fehlerbehebungen – Liste anzeigen"></picture></summary>

<br>

| Bereich | Was jetzt besser ist |
|:--|:--|
| <picture><img src="https://img.shields.io/badge/Gruppen-EC4899?style=flat-square" alt="Gruppen"></picture> | Keine verirrte Linie mehr zwischen zwei zugeklappten Gruppen (z. B. „Heute“ und „Letzte 7 Tage“) |
| <picture><img src="https://img.shields.io/badge/Gruppen-EC4899?style=flat-square" alt="Gruppen"></picture> | Nach dem Zuklappen einer Gruppe erscheint unter der nächsten kein zusätzlicher Abstand mehr |
| <picture><img src="https://img.shields.io/badge/Gruppen-EC4899?style=flat-square" alt="Gruppen"></picture> | Die Kopfzeile einer Gruppe wird nicht mehr höher als ihre 30 px und nicht mehr von anderen Zeilen überdeckt |
| <picture><img src="https://img.shields.io/badge/Gruppen-EC4899?style=flat-square" alt="Gruppen"></picture> | Gruppen-Kopfzeilen sind von der Einrückung für Antworten ausgenommen, eine wiederverwendete Zeile rückt die Überschrift nicht mehr ein |
| <picture><img src="https://img.shields.io/badge/Ungelesen-0EA5E9?style=flat-square" alt="Ungelesen"></picture> | Absender ungelesener Mails erscheinen auf der Karte fett |

</details>

