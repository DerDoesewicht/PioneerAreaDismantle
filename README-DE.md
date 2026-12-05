# Pioneer Area Dismantle

**Bereich auswählen. Vorschau prüfen. Behalten, was bleiben soll.**

Eine Satisfactory-Mod von **Doesewicht**: Wähle zwei Eckpunkte und die Höhe einer Box,
schütze gewünschte Gebäudekategorien und bestätige den Abbau mit einem erneuten Mausklick,
den du eine Sekunde hältst.

[English](README.md) · [Screenshots](docs/SCREENSHOTS.md) · [Änderungen](CHANGELOG-DE-EN.md)

![Auswahlbox und markierte Gebäude in Version 1.2.0](docs/images/selection-preview-1.2.0.png)

*Originaler Ingame-Screenshot der Version 1.2.0, bereitgestellt von Doesewicht.*

## Neues UI in 1.2.0

Drei Reiter — **Bereich**, **Schutzfilter**, **Details** — machen das Menü übersichtlicher.
Halbtransparente Flächen lassen mehr von der Fabrik sichtbar. Das kompakte HUD zeigt den
aktuellen Schritt, lange Texte werden umbrochen. Geschützte Kategorien sind farbig markiert;
Navigation und Rückkehr-Knopf bleiben beim Scrollen sichtbar.


## So funktioniert die Auswahl

1. **F**, danach **H** drücken.
2. Erste Ecke **kurz links anklicken und loslassen**.
3. Zweite Ecke gegenüber **kurz links anklicken und loslassen**.
4. Höhe einstellen und die orange markierten Gebäude prüfen.
5. **Erneut** links drücken und **eine Sekunde halten**, um abzubauen.

Beim Setzen der Ecken **nicht ziehen oder halten**. Cyan zeigt den wirksamen Bereich;
Orange zeigt die Auswahl. Nur vollständig enthaltene, freigegebene Gebäude werden abgebaut.

## Behalten und ausrichten

**F2 oder Mausrad drücken** öffnet das Menü. Unter **Schutzfilter** gilt:
**Haken = behalten.** Kategorien umfassen Fundamente, Wände, Maschinen, Bänder, Rohre,
Stromanlagen, Lager, Transportbauten, Dekoration und sonstige Modbauten. Die Auswahl wird gespeichert.

Die Box folgt dem Weltgrid oder der horizontalen Drehung der beim ersten Klick anvisierten
Fundamentplatte. Die optionale **Randzugabe von 1 m pro Seite** gilt auch oben und unten.
Die cyanfarbene Box zeigt den vergrößerten Bereich; Schutzfilter bleiben wirksam.

Unter **Details** stehen Name, Anzahl und Grund ausgeschlossener Gebäude. Eine geschützte
oder außerhalb liegende Leitung kann auch eine verbundene Maschine blockieren.
Fahrzeuge werden separat als nicht unterstützt angezeigt und bleiben stehen.

## Steuerung

| Eingabe | Funktion |
| --- | --- |
| **F → H** | Bereichsmodus starten |
| Zwei kurze **Linksklicks**, nach jedem loslassen | Eckpunkte setzen |
| Danach **erneut links eine Sekunde halten** | Abbau bestätigen |
| **Mausrad** | Höhe in 1-m-Schritten ändern |
| **Alt + Mausrad** | Unterkante verschieben |
| **Shift + Mausrad** | 10-m-Schritte; auch mit Alt |
| **F2 / Mausrad drücken** | Menü öffnen oder schließen |
| **O** | Ausrichtung wechseln; Ecken zurücksetzen |
| **T** | Anvisierten Gebäudetyp filtern / Filter löschen |
| **P** | Vorschau erneuern |
| **R** | Neue Box |
| **Rechtsklick** | Weitere Abbaupakete stoppen / neue Box |
| **Esc / H** | Bereichsmodus verlassen; offenes Menü zunächst schließen |

## Grenzen und Material

- Bis zu **5000 Gebäude**, bis zu **1000 × 1000 m** Grundfläche und **500 m** Höhe.
- Maximal **1000 Konturen** sichtbar; bei größeren Auswahlen weist das HUD darauf hin.
- Materialrückgabe über den normalen Spielabbau. Keine eigene Materialvorschau, kein Rückgängig.
- Abbrechen stoppt weitere Pakete; bereits gesendete Pakete können noch abgeschlossen werden.
- Ausschlussliste: vollständig enthaltene Gebäude und Fahrzeuge mit Position in der Box.
  Nicht geladene und über die Grenze ragende Objekte werden nicht einzeln aufgeführt.
- Oberfläche Deutsch bei deutscher Spielsprache, ansonsten Englisch.
- Multiplayer und Dedicated Server sind **noch nicht bestätigt**.

## Installation

**Pioneer Area Dismantle** über den **Satisfactory Mod Manager** installieren und
aktualisieren. Nach dem Modnamen suchen. Mod-Referenz: `PioneerAreaDismantle`.

Dieses GitHub-Repository enthält Dokumentation und Screenshots. Die Modpakete bleiben
im Mod Manager; hier werden keine Mod-Downloads als GitHub-Release angeboten.

## Das Menü im Überblick

### Bereich — Auswahl, Ausrichtung und Randzugabe

![Bereich-Reiter in Version 1.2.0](docs/images/area-menu-1.2.0.png)

### Schutzfilter — angehakte Kategorien bleiben stehen

![Schutzfilter in Version 1.2.0](docs/images/keep-filters-1.2.0.png)

### Details — ausgeschlossene Gebäude verstehen

![Benannte Ausschlüsse und blockierende Verbindungen in Version 1.2.0](docs/images/exclusions-1.2.0.png)

[Alle sieben Screenshots ansehen](docs/SCREENSHOTS.md).

Bei Problemen bitte Mod-/Spielversion, Sprache, Auflösung/UI-Skalierung, Schritte und
Screenshots angeben. Bei Buildfehlern ist die **erste eigentliche Compilerfehlermeldung** wichtig.
