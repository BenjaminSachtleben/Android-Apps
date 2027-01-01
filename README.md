# Android-Apps

Web-Apps, die sich auf Android über Chrome installieren lassen. Jede App liegt in einem eigenen Ordner.

| App | Ordner | Adresse |
| --- | --- | --- |
| Morse Trainer | `morse/` | https://benjaminsachtleben.github.io/Android-Apps/morse/ |
| Metal Detector Tycoon | `metalldetektor/` | https://benjaminsachtleben.github.io/Android-Apps/metalldetektor/ |
| Planeten in Bewegung | `planeten/` | https://benjaminsachtleben.github.io/Android-Apps/planeten/ |

## Auf dem Handy installieren

1. Adresse in Chrome öffnen
2. Menü ⋮ → „Zum Startbildschirm hinzufügen“ → „Installieren“

## Neue App ergänzen

Neuen Ordner mit `index.html`, `manifest.webmanifest`, `sw.js` und Icons anlegen (`morse/` als Vorlage).
In `sw.js` einen eigenen Namen für `CACHE` vergeben und auch das Präfix beim Löschen anpassen.
Dann die App in `index.html` und in der Tabelle oben eintragen.

Keine Passwörter, Schlüssel oder privaten Daten ablegen: Alles hier ist über GitHub Pages öffentlich.
