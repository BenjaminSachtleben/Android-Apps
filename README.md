# Android-Apps

Web-Apps, die sich auf Android über Chrome installieren lassen. Jede App liegt in einem eigenen Ordner.

| App | Ordner | Adresse |
| --- | --- | --- |
| Morse Trainer | `morse/` | https://benjaminsachtleben.github.io/Android-Apps/morse/ |
| Metal Detector Tycoon | `metalldetektor/` | https://benjaminsachtleben.github.io/Android-Apps/metalldetektor/ |
| Planeten in Bewegung | `planeten/` | https://benjaminsachtleben.github.io/Android-Apps/planeten/ |

## Screenshots

**Morse Trainer**

<img src="morse/screenshot-1.jpg" width="220" alt="Freies Morsen: Lichtpunkt läuft zum Buchstaben P"> <img src="morse/screenshot-2.jpg" width="220" alt="Übungsmodus mit vorgegebenem Buchstaben">

**Metal Detector Tycoon**

<img src="metalldetektor/screenshot-1.jpg" width="400" alt="Spielfigur sucht am Waldsee, Hinweis: Hier graben"> <img src="metalldetektor/screenshot-2.jpg" width="400" alt="Gefundener Haustürschlüssel">

**Planeten in Bewegung**

<img src="planeten/screenshot-1.jpg" width="220" alt="Draufsicht auf das Sonnensystem"> <img src="planeten/screenshot-2.jpg" width="220" alt="Vergrößerte Ansicht der inneren Planeten">

## Auf dem Handy installieren

1. Adresse in Chrome öffnen
2. Menü ⋮ → „Zum Startbildschirm hinzufügen“ → „Installieren“

## Neue App ergänzen

Neuen Ordner mit `index.html`, `manifest.webmanifest`, `sw.js` und Icons anlegen (`morse/` als Vorlage).
In `sw.js` einen eigenen Namen für `CACHE` vergeben und auch das Präfix beim Löschen anpassen.
Dann die App in `index.html` und in der Tabelle oben eintragen.

Keine Passwörter, Schlüssel oder privaten Daten ablegen: Alles hier ist über GitHub Pages öffentlich.

## Lizenz

Der eigene Code steht unter der [MIT-Lizenz](LICENSE). Ausgenommen sind Bestandteile Dritter mit eigener Lizenz:

- Schrift Saira Semi Condensed in `morse/`: SIL Open Font License, siehe [FONT-LICENSE.txt](morse/FONT-LICENSE.txt)
- three.js in `metalldetektor/index.html`: MIT-Lizenz, © three.js authors, Lizenztext in der Datei
